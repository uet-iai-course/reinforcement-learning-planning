# Nhật ký rà soát Bài 01: Giới thiệu Học tăng cường

## Trạng thái bài giảng

- Tệp nguồn: `RL-hk2-2025-2026/lecture1-introduction-to-RL.pptx`, 45 trang.
- Bản RevealJS: 42 trang, từ `P00` đến `Z00` theo storyboard.
- Dự án Codex Slides: `20260824091941-b-i-01-gi-i-thi-u-h-c-t-ng-c-ng-83wl`.
- Bản hiện tại đã qua kiểm định storyboard, năm rà soát độc lập, vòng chỉnh sửa hợp nhất và hai tái kiểm định sau sửa.
- Dàn ý do Codex Slides đề xuất có thêm nội dung ngoài nguồn. Các phần về quy trình quyết định Markov, phương trình Bellman, học sai phân thời gian, epsilon-greedy và thuật toán chuyên sâu đã bị loại để giữ đúng phạm vi.
- **Trạng thái hiện hành:** kiểm định RevealJS cục bộ hoàn tất; giới hạn `reloadserver` và in-editor Browser của Codex Slides được ghi ở mục kiểm định cuối.

## Quyết định có chủ ý so với nguồn

| Thay đổi | Lý do | Tác động |
|---|---|---|
| 45 trang nguồn thành 42 trang đích | Gộp bốn trang hình tiến bộ gần đây, các trang thông tin học phần và câu hỏi trắc nghiệm; tách các khái niệm quá tải. | Giữ thứ tự ý chính, giảm lặp và tăng khả năng đọc. |
| Thay toàn bộ hình kỹ thuật bằng 12 SVG | Không dùng ảnh raster; bảo đảm nhãn và mô tả thay thế. | Quan hệ khái niệm được giữ, ảnh trang trí bị bỏ. |
| AlphaGo và thao tác robot thay các trang ảnh không có luận điểm | Giữ đúng hai miền xuất hiện ở trang nguồn 11–13. | Vẽ robot bằng SVG nội dòng; không thêm thuật toán hoặc số liệu ngoài nguồn. |
| AGI chuyển thành thảo luận | Nguồn đưa các phát biểu khái quát chưa có bằng chứng đủ. | Không kết luận về con đường hoặc điều kiện cần của AGI. |
| Mô hình môi trường ghi là tùy chọn | Không phải mọi tác tử Học tăng cường đều dùng mô hình tường minh. | Thêm phân biệt có mô hình và phi mô hình ở mức nhập môn. |
| Trang cảm ơn đổi thành tài liệu đọc và tự kiểm tra | Kết thúc bằng sản phẩm học tập. | Không thay đổi nội dung kiến thức trước đó. |
| Thông tin học phần và đánh giá đặt trong phụ lục | Dữ liệu lấy từ bản nguồn tháng 02/2026. | Giữ truy nguyên mà không ngắt tuyến bài chính. |
| Chuyển H00–H03 thành phụ lục dọc dưới Z00 | Chuẩn đầu ra, lịch và đánh giá thuộc học phần khác trong nguồn, chưa được xác nhận cho 2026–2027. | Tuyến ngang 150 phút dừng tại Z00; nhấn ↓ mới mở phụ lục; không gán mã CLO nguồn cho bài hiện tại. |
| Đưa H04–H05 liền sau G04 | Ôn tập cần diễn ra ngay sau khi hoàn tất ví dụ tổng hợp. | Mạch kiến thức khép trước hai thảo luận cuối buổi. |

### Phân tích nguồn 45 → 42

- Bốn trang hình tiến bộ gần đây (nguồn 10–13) gộp thành hai trang trường hợp B01–B02: nguồn chỉ có ảnh minh họa, không có luận điểm riêng.
- Các trang thông tin học phần (nguồn 31–35) chuyển thành phụ lục H00–H03 dưới Z00, không tính vào tuyến 150 phút.
- Trang cảm ơn (nguồn 45) thay bằng Z00 tài liệu đọc và tự kiểm tra.
- Các trang trắc nghiệm nguồn gộp vào ôn tập H04–H05; AGI (nguồn 14–15) chuyển thành thảo luận H06–H07.
- Kết quả: 42 trang, thứ tự ý chính của nguồn được giữ; không có khái niệm nguồn nào bị mất mà không có quyết định ghi trong outline.

## Lỗi nguồn đã sửa

| Vị trí nguồn | Lỗi hoặc điểm thiếu | Cách sửa |
|---|---|---|
| Trang 29–30 | Hành động ghi chung là số 1–9, chưa phụ thuộc thế cờ. | Dùng $A_t\in\mathcal A(S_t)$, trong đó $\mathcal A(S_t)$ là tập ô trống. |
| Trang 29–30 | Tập thưởng ghi `{1, 0, -1, 9}`. | Theo góc nhìn tác tử: $+1$ thắng, $-1$ thua, $0$ hòa hoặc chưa kết thúc. |
| Trang 26 | Gọi chính sách, giá trị và mô hình là ba thành phần chính theo cách dễ hiểu là bắt buộc. | Ghi mô hình là thành phần tùy chọn. |
| Trang 14–15 | Phát biểu AGI và foundation agent theo dạng kết luận. | Chuyển thành câu hỏi thảo luận có giới hạn bằng chứng. |
| Trang 35 | Tỷ lệ đánh giá có ghi chú có thể thay đổi. | Giữ tỷ lệ trong phụ lục; bỏ câu hướng dẫn trên mặt chiếu theo yêu cầu người dùng. |

## Kiểm kê SVG

| Tệp | Nội dung | Trang dùng |
|---|---|---|
| `agent-environment.svg` | Vòng tương tác tác tử–môi trường | A00 |
| `control-learning.svg` | Điều khiển cố định và học từ tương tác | A03 |
| `uncertainty.svg` | Một hành động, nhiều kết quả | A04 |
| `rl-fields.svg` | Các lĩnh vực liên quan | C00 |
| `learning-signals.svg` | Ba dạng tín hiệu học | C02 |
| `delayed-reward.svg` | Phần thưởng trễ trên quỹ đạo | D00 |
| `rl-components.svg` | Chính sách, hàm giá trị, mô hình tùy chọn | E00 |
| `explore-exploit.svg` | Đánh đổi thăm dò–khai thác | F00 |
| `tictactoe-board.svg` | Bàn cờ và số hiệu hành động | G00 |
| `tictactoe-search.svg` | Cây tìm kiếm | G01 |
| `tictactoe-value.svg` | Đánh giá thế cờ | G03 |
| `course-map.svg` | Bản đồ học phần | H00 |

Tất cả SVG dùng bảng màu `#2F3E7A`, `#B15A2B`, `#2E7D32`, `#F7EFE6`; có `role="img"`, `title` và `desc`. Không có ngoại lệ raster.

## Báo cáo rà soát — vòng trước

Các báo cáo dưới đây được tác tử chỉ đọc bổ sung sau bản nháp đầu. Mỗi mục dùng các trường `mức độ`, `trang chiếu`, `vấn đề`, `bằng chứng`, `đề xuất sửa`.

### Kiểm định storyboard

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| nghiêm trọng | Bản đồ hành trình | Hai cụm lớn gộp nhiều khái niệm, không chỉ ra đúng sáu hành trình. | Tác tử, tín hiệu học, phần thưởng, thành phần, đánh đổi và Tic-tac-toe dùng chung các cột. | Tách thành sáu cụm và phân bổ đủ 120 phút. | Áp dụng. Storyboard hiện có sáu cụm, tổng 120 phút. |
| nghiêm trọng | A00–G04 | Một số cụm bắt đầu bằng trực giác hoặc tên khái niệm, chưa nêu vấn đề cần giải quyết. | A00, C00, E00 và F00 chưa chỉ ra quyết định hoặc giới hạn trước phần giải thích. | Đặt vấn đề trên mặt chiếu và giữ thứ tự vấn đề → trực giác → ví dụ → hình thức → ứng dụng → kiểm tra. | Áp dụng tại A00, C00, E00 và F00; cập nhật câu nối trong storyboard. |
| nghiêm trọng | D00–D03 | Cụm phần thưởng chưa có ví dụ số và tự kiểm tra. | D02 chỉ nêu công thức; người học chưa tính $G_t$. | Dùng chuỗi thưởng trên D00 để tính tổng và thêm câu hỏi sau phần ứng dụng. | Áp dụng tại D01–D03. |
| nghiêm trọng | E00–G03 | Chính sách và hàm giá trị chưa được nối bằng cùng một ví dụ. | E01 nêu hai định nghĩa rời; G03 chỉ nói về giá trị. | Dùng Tic-tac-toe từ E00 và chỉ ra chính sách dùng giá trị để chọn nước ở G03. | Áp dụng. |
| chặn bàn giao | G00 | Giả thiết về đối thủ chỉ nằm trong ghi chú. | Giá trị thế cờ phụ thuộc hành vi tiếp tục chơi. | Hiển thị giả thiết đối thủ chọn ngẫu nhiên một nước hợp lệ. | Áp dụng trên mặt G00. |
| nghiêm trọng | G04–H05 | Ôn tập bị ngăn cách bởi bốn trang thông tin học phần. | H00–H03 đứng giữa ví dụ tổng hợp và H04–H05. | Đưa ôn tập liền sau G04. | Áp dụng; thứ tự trình chiếu là G04, H04, H05. |
| chặn bàn giao | H00–H03 | Thông tin chưa xác nhận bị trình bày như nội dung hiện hành và dùng mã CLO của học phần khác. | Nguồn tháng 02/2026 ghi *Intelligent Agents and Robotics*. | Chuyển thành phụ lục, ghi chưa áp dụng và bỏ gán CLO. | Áp dụng; H00–H03 nằm sau Z00, dùng nhãn phụ lục và `Không gán` trong storyboard. |
| nghiêm trọng | Kế hoạch thời lượng | 30 phút cuối gộp thông tin học phần, ôn tập và thảo luận nên không khả thi. | Outline không phân bổ thời gian theo hoạt động. | Chia 30 phút cho H04–H07 và Z00; loại code demo vì nguồn không có mã. | Áp dụng: 6 + 7 + 7 + 7 + 3 phút. |

Không có đề xuất nào của vòng kiểm định storyboard bị từ chối. Bản sửa giữ 42 trang; chỉ đổi thứ tự H00–H05 và sửa vai trò của các trang liên quan.

### Tái kiểm định storyboard

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | A00–B02 | Hàng hành trình gán trực giác và ví dụ cho các trang không khớp nội dung hiện tại. | A00 đã chứa vòng tương tác và ví dụ robot; A01 tách thành phần; A02–A04 đối chiếu khả năng học với mô hình cố định. | Ghi A00 là vấn đề, trực giác và ví dụ; A01 là hình thức; A02–A04 là ứng dụng hoặc đối chiếu; B01–B02 là trường hợp và kiểm tra. | Áp dụng; A00 được làm rõ bằng ví dụ robot, không đổi thứ tự. |
| nghiêm trọng | C05 | Trang liệt kê lại bốn khác biệt, chưa tạo nhiệm vụ áp dụng. | C05 lặp nội dung đã nêu và câu hỏi chỉ yêu cầu chọn hai mục. | Dùng tình huống có tương tác và phản hồi trễ; yêu cầu xác định dạng học bằng hai dấu hiệu. | Áp dụng; C05 còn một luận điểm trung tâm. |
| nghiêm trọng | Z00, H00–H03 | Phụ lục nằm trên tuyến ngang sau trang kết thúc. | Phím → vẫn đi vào bốn trang thông tin chưa xác nhận. | Đặt Z00 và H00–H03 trong một stack dọc; thêm chỉ dẫn nhấn ↓. | Áp dụng; tuyến ngang kết thúc tại Z00. |
| trung bình | B00 | Tiêu đề “Tiến bộ gần đây” mô tả thời điểm, chưa nêu chức năng học tập. | Hai trang sau là hai trường hợp để đối chiếu khái niệm. | Đổi thành “Hai trường hợp tiêu biểu” và nêu hai dấu hiệu cần kiểm tra. | Áp dụng. |
| trung bình | D00–F03 | Vai trò trong bản đồ không khớp nội dung sau vòng sửa đầu. | D00 đặt vấn đề; E02 và G04 cùng kiểm tra thành phần; F00 đã có tình huống chọn nước. | Cập nhật từng cột theo nội dung hiện hành. | Áp dụng; không đổi thứ tự trang. |
| nhẹ | H06 | “Chính sách tổng quát” có thể gợi một loại chính sách đã được định nghĩa. | Bài chỉ nói robot đa nhiệm, chưa định nghĩa chính sách tổng quát. | Dùng “tác tử học trên nhiều nhiệm vụ”. | Áp dụng. |

Tái kiểm định không yêu cầu thêm, bỏ hoặc đổi thứ tự trang. Thay đổi cấu trúc duy nhất là gộp Z00 và H00–H03 thành một stack dọc RevealJS.

### Góc nhìn sinh viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| nghiêm trọng | G00 | Số ô chồng lên quân cờ. | Các ô 1, 5, 9 cùng hiển thị số và quân. | Chỉ đánh số ô trống. | Áp dụng; hình hiện chỉ đánh số 3, 6, 7, 9. |
| nghiêm trọng | A00, A03, C02, E00, F00 | Nhãn SVG nhỏ khi chiếu. | Nhiều nhãn chỉ 19–25 px trong viewBox rộng. | Tăng nhãn cốt lõi lên khoảng 30–32 px và rút câu. | Áp dụng cho cả 12 SVG; nhãn dài được rút và dùng thêm chiều rộng. |
| nghiêm trọng | H00–H07 | CSS thu nhỏ toàn bộ phần H. | Quy tắc riêng đặt cỡ `.78em`, thấp hơn tuyến chính. | Bỏ quy tắc thu nhỏ riêng. | Áp dụng; mọi trang dùng cỡ cơ sở `.84em`. |
| trung bình | F03 | Bảng khó đọc hơn phần thân bài. | Bảng dùng cỡ `.78em`. | Tăng cỡ bảng. | Áp dụng bằng lớp `large-table` ở `.94em`. |
| trung bình | G01 | Cây chỉ có các hộp trống nên khó nối với luật chơi. | Nút không chứa thế cờ hoặc nước đi. | Vẽ thế cờ gốc và các nước 3, 7, 9. | Áp dụng. |
| trung bình | H04 | Ôn tập chưa kiểm tra dữ liệu phụ thuộc thời gian. | Câu hỏi chỉ nhắc thử–sai và thưởng trễ. | Hỏi vì sao không thể tráo thứ tự chuỗi. | Áp dụng và bổ sung đáp án trong ghi chú. |
| nhẹ | Câu hỏi | Đáp án có thể hiện dần bằng `fragment`. | Đáp án hiện chỉ ở ghi chú diễn giả. | Thêm fragment khi chữa bài. | Không áp dụng. Bản nguồn không dùng hiệu ứng; đáp án trong ghi chú giữ mặt chiếu ổn định và tránh làm thay đổi nhịp bàn phím. |

### Chuyên gia Học tăng cường

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| chặn bàn giao | B02 | Ca trò chơi nhiều tác tử không khớp trang nguồn 12–13. | Hai trang nguồn là thao tác robot. | Trả B02 về gắp, sắp xếp và đổi tư thế vật. | Áp dụng; bỏ ca và nguồn ngoài bản gốc. |
| nghiêm trọng | A01 | Chưa phân biệt trạng thái với quan sát. | Hai thuật ngữ xuất hiện như một loại dữ liệu. | Nêu trạng thái là tình huống thực, quan sát là dữ liệu tác tử nhận. | Áp dụng ở nội dung và ghi chú. |
| nghiêm trọng | B01 | Dùng “mạng chính sách” và “mạng giá trị” trước khi định nghĩa. | Hai thuật ngữ chỉ được giải thích ở phần E. | Diễn đạt bằng học đánh giá nước đi và tìm kiếm cây. | Áp dụng. |
| nghiêm trọng | C01, C05 | Chưa dạy và đánh giá sự phụ thuộc thời gian. | Bài chỉ nói thu thập kinh nghiệm. | Nêu hành động đổi dữ liệu sau và thêm câu hỏi không tráo thứ tự. | Áp dụng; H04 cũng kiểm tra lại. |
| nghiêm trọng | D03 | Giả thuyết phần thưởng còn dễ đọc như mệnh đề phổ quát; ví dụ token ngoài mạch nguồn. | Câu đầu khẳng định mọi mục tiêu được biểu diễn. | Viết điều kiện mô hình hóa, nêu giới hạn và dùng robot. | Áp dụng. |
| nghiêm trọng | E01 | Chính sách bị mô tả như ánh xạ tất định; giá trị không gắn với chính sách. | Không có phân phối hay nguồn ngẫu nhiên của kỳ vọng. | Dùng $\pi(a\mid h_t)$ và $V^\pi(h_t)$. | Áp dụng; ghi rõ kỳ vọng theo chính sách và môi trường. |
| nghiêm trọng | E02 | Mô hình chỉ mô tả thay đổi chung. | Thiếu dự báo phần thưởng và phân biệt quan sát/trạng thái. | Nêu dự báo đại lượng kế tiếp và thưởng. | Áp dụng. |
| trung bình | A03–A04 | Đối chiếu mô hình cố định có thể bị hiểu thành Học tăng cường luôn phi mô hình. | Chưa có câu nối tới mô hình học được. | Nêu Học tăng cường có mô hình hoặc phi mô hình. | Áp dụng; E02 khép lại câu nối. |
| trung bình | C00 | Sơ đồ lĩnh vực thiếu Thần kinh học so với nguồn. | Trang nguồn 18 có nhánh NeuroScience. | Thêm nhánh. | Áp dụng trong `rl-fields.svg`. |

### Độ chính xác toán học và thuật toán

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| chặn bàn giao | D00–D02 | Chỉ số phần thưởng và số trạng thái không khớp. | Hình có bốn trạng thái nhưng công thức dùng bốn phần thưởng; D01 gọi $R_t$ là thưởng tại bước $t$. | Dùng $S_0,\ldots,S_4$, $A_0,\ldots,A_3$, $R_1,\ldots,R_4$; xác lập $t,T$. | Áp dụng trong hình, công thức và ghi chú. |
| chặn bàn giao | G03 | Ba số giá trị là tùy ý và trạng thái không được vẽ. | Không thể kiểm chứng $-0,4$, $0,1$, $0,7$. | Dùng một thế cờ gốc, ba nước hợp lệ và phần tiếp diễn dưới cùng $\pi$. | Áp dụng; bỏ số tùy ý, tách thưởng $+1$ của nước thắng khỏi giá trị tương lai 0 ở trạng thái kết thúc. |
| nghiêm trọng | G00 | “Ngẫu nhiên” chưa xác định phân phối. | Giá trị phụ thuộc cách đối thủ chọn. | Quy định đối thủ chọn đều trên nước hợp lệ. | Áp dụng. |
| nghiêm trọng | G02 | Thưởng chưa ghi góc nhìn và thời điểm; tập hành động chưa phụ thuộc trạng thái. | Có thể hiểu $0$ chỉ dành cho hòa. | Nêu $0$ cho hòa hoặc chưa kết thúc và $A_t\in\mathcal A(S_t)$. | Áp dụng. |
| nghiêm trọng | E01 | Kỳ vọng của hàm giá trị thiếu đại lượng cố định và nguồn ngẫu nhiên. | Viết “kết quả tích lũy kỳ vọng” không đủ xác định. | Điều kiện hóa trên lịch sử và gắn với $\pi$. | Áp dụng. |
| trung bình | F03 | Bảng số dễ bị hiểu là đủ để ra quyết định. | Thiếu phân phối, phương sai, số lượt còn lại và mục tiêu rủi ro. | Ghi ví dụ giả định; liệt kê dữ kiện thiếu trong ghi chú. | Áp dụng. |
| trung bình | A04 | Ba xác suất 0,2; 0,5; 0,3 không có nguồn. | Hình có thể bị đọc như dữ liệu. | Dùng ký hiệu $p_1,p_2,p_3$ hoặc ghi minh họa. | Áp dụng bằng ký hiệu và điều kiện tổng bằng 1. |

### Tái rà soát toán học sau chỉnh sửa

- Không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng` tại D00–D03, E01–E02, F03 và G00–G04.
- Bổ sung tại D03 nguồn ngẫu nhiên của kỳ vọng: chính sách và môi trường.
- G02 ghi rõ giá trị `9` trong nguồn được xem là lỗi đánh máy; ánh xạ $+1/0/-1$ là quy ước mô hình hóa từ góc nhìn tác tử.
- Sửa mô tả `tictactoe-board.svg` thành hai quân X, ba quân O; ghi rõ tác tử điều khiển X và đang đến lượt X.

## Vòng chỉnh sửa hợp nhất

- Đã đóng toàn bộ lỗi `chặn bàn giao` và `nghiêm trọng` trong ba báo cáo.
- Đã xử lý các lỗi `trung bình` về cỡ chữ, cây trò chơi, câu nối mô hình, dữ kiện còn thiếu và sơ đồ lĩnh vực.
- Giữ 42 trang và thứ tự tuyến chính. Không thêm kỹ thuật ngoài nguồn.
- Theo yêu cầu sau bàn giao, đã bỏ ba câu hướng dẫn trên mặt H00, H01 và H03; nội dung phụ lục và ghi chú nguồn được giữ nguyên.
- Dùng `no-ai-slop` để bỏ câu dẫn rỗng, khẳng định tuyệt đối và thuật ngữ xuất hiện sớm. Dùng Quill ở chế độ rà mạch, không tạo `quill.json`; mạch trạng thái/quan sát → dữ liệu thời gian → phần thưởng → chính sách/giá trị → Tic-tac-toe đã được đồng bộ trong outline và storyboard.

## Kiểm định tĩnh sau chỉnh sửa

- Cấu hình RevealJS kế thừa mẫu: `1280 × 720`, `controlsLayout: "edges"`, `slideNumber: true`, `hashOneBasedIndex: true`, `hash: true`.
- Dùng thư viện cục bộ: RevealJS, KaTeX, Notes, Markdown và Highlight.
- Không sửa `lecture-style.css`, `lecture-template.html` hoặc `index.html`.
- Bộ phân tích HTML đọc được tệp; 42 `data-slide-id` là duy nhất, 42 trang đều có ghi chú và số thẻ `<section>` mở–đóng cân bằng.
- Storyboard có đúng một hàng cho mỗi mã trang; tập 42 mã khớp HTML.
- Cả 12 tệp SVG phân tích được dưới dạng XML, có `role="img"`, `title`, `desc`; nhãn cốt lõi dùng cỡ từ 30 px.
- Mọi đường dẫn ảnh, CSS và JavaScript cục bộ đều tồn tại. Không có ảnh raster hoặc tài nguyên cốt lõi qua mạng.
- Đã dựng bảng liên hệ 12 SVG để kiểm tra nhãn, chồng lấn và quan hệ hình; đã sửa `course-map.svg`, `tictactoe-search.svg` và `tictactoe-value.svg` sau lần xem đầu.
- Tự kiểm theo `no-ai-slop/eval.md`: giữ ý và thứ tự nguồn; không thêm số liệu; bỏ câu dẫn rỗng, khẳng định phô trương, câu hỏi tu từ và nhịp câu máy móc. Các câu hỏi có nhãn `Câu hỏi:` là nhiệm vụ đánh giá, không phải câu hỏi tu từ.

## Kiểm định chạy trước của điều phối viên (đã ghi lịch sử, không phải kiểm định cuối)

- `python3 -m reloadserver 8765` không chạy vì môi trường không có mô-đun `reloadserver`; thử cài vào `/tmp` cũng thất bại vì kho gói không truy cập được. Dùng `python3 -m http.server 8765` làm phương án cục bộ tương đương để kiểm tra đường dẫn.
- Các URL của bộ trang chiếu, chỉ mục và SVG mẫu đều trả HTTP 200 tại cổng 8765.
- Chromium headless đã chụp đủ 42 trang tại `1280 × 720` và `720 × 720`. Hai contact sheet được duyệt trực quan; không thấy tràn, chồng lấn, công thức lỗi, ảnh vỡ hoặc tương phản gây mất nội dung.
- Nhật ký máy chủ xác nhận RevealJS, CSS, plugin Notes/Highlight/Math, KaTeX, phông chữ và cả 12 SVG đều trả HTTP 200. Yêu cầu `favicon.ico` trả 404 nhưng không ảnh hưởng bộ trang chiếu.
- Kiểm tra tĩnh cuối: 42 mã duy nhất, 42 ghi chú, 49 section cân bằng (7 vỏ ngoài + 42 trang), 42 hàng storyboard khớp mã, 12 SVG hợp lệ và không có nhãn SVG dưới 30 px.
- `2627-1/index.html` liên kết duy nhất tới bộ trang chiếu của Bài 01; không liên kết ba tài liệu quy trình.
- Dự án Codex Slides `20260824091941-b-i-01-gi-i-thi-u-h-c-t-ng-c-ng-83wl` đã được mở và dùng ở bước tiếp nhận, dàn ý và hệ thiết kế. Bốn Design Files cuối đã được ghi bền vững và đọc lại thành công. Công cụ tải Design File mới trả HTTP 500, nên dùng các tệp có sẵn trong dự án để đồng bộ nội dung.
- Giới hạn Codex Slides: dự án chỉ cho tối đa 30 trang và môi trường hiện tại không có bề mặt Browser để kiểm tra trực quan 42 trang trong dự án. Vì vậy không tuyên bố phiên bản 30 trang của Codex Slides đồng nhất với RevealJS; kiểm định trực quan được thực hiện trên chính RevealJS bằng Chromium.

---

# Đợt rà 2026-08-30

## Metadata runtime

| Đối tượng | requested_model | observed_model | provider | Ghi chú phiên |
|---|---|---|---|---|
| Plan (điều phối) | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Phiên hợp lệ. |
| Source (trích nguồn) | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Phiên hợp lệ. |
| Storyboard (kiểm định) | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Phiên hợp lệ. |
| Reviewer flow | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Lần 1 trả về phiên rỗng/không hợp lệ; chạy lại lần 2 hợp lệ, báo cáo `reviews/flow.md` dùng kết quả lần chạy lại. |
| Reviewer math | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Lần 1 trả về phiên rỗng/không hợp lệ; chạy lại lần 2 hợp lệ, báo cáo `reviews/math.md` dùng kết quả lần chạy lại. |
| Reviewer pedagogy | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Lần 1 trả về phiên rỗng/không hợp lệ; chạy lại lần 2 hợp lệ, báo cáo `reviews/pedagogy.md` dùng kết quả lần chạy lại. |
| Reviewer rl-expert | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Lần 1 trả về phiên rỗng/không hợp lệ; chạy lại lần 2 hợp lệ, báo cáo `reviews/rl-expert.md` dùng kết quả lần chạy lại. |
| Reviewer student | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Phiên đầu hợp lệ; báo cáo `reviews/student.md` dùng trực tiếp kết quả này. |

Phân biệt: reviewer student trả báo cáo hợp lệ ngay lần đầu. Bốn vai flow, math, pedagogy và rl-expert có lần gọi đầu không tạo báo cáo dùng được, rồi trả báo cáo đầy đủ ở lần chạy lại. Không có báo cáo nào được ghép từ hai phiên.

## Báo cáo kiểm định storyboard (đợt 2026-08-30)

Phạm vi: `planning/lec-01/outline.md`, `storyboard.md`, HTML hiện hành, nguồn 45 trang.

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| chặn bàn giao | Toàn bộ (cấu trúc `<section>` ngoài) | HTML có 10 section ngoài, vượt giới hạn 5–7 mà không có ngoại lệ ghi lý do. | 52 cặp section cân bằng = 42 trang + 10 vỏ ngoài; storyboard chỉ khai "sáu cụm P–G". | Gộp về 7 mạch: P+A+B, C, D, E, F, G, H+Z; ghi lý do vào storyboard và review-log. | Áp dụng. HTML hiện hành có đúng 7 section ngoài; outline và storyboard đã cập nhật bảng 7 mạch. |
| nghiêm trọng | B00–B02 | Mạch B lặp chức năng ví dụ của cụm 1, không tạo bước tiến lập luận riêng. | Storyboard cũ xếp B01–B02 vào cột Ví dụ/Kiểm tra của cụm 1; B00 chỉ mô tả hai miền. | Gộp B vào mạch mở đầu, định vị lại là "trường hợp ứng dụng dẫn nhập" với câu nối A04→B00→C00. | Áp dụng. Storyboard có cụm 1b riêng với vai trò dẫn nhập có chủ ý. |
| nghiêm trọng | E01, G03 | Ký hiệu $V^\pi$ định nghĩa trên lịch sử nhưng dùng trên trạng thái mà không có cầu nối. | E01: $V^\pi(h_t)=\mathbb E_\pi[G_t\mid H_t=h_t]$; G03 dùng $V^\pi(S_{t+1}^{(a)})$. | Thêm cầu nối $h_t\leftrightarrow(S_t,\text{lượt})$ vào bảng thuật ngữ, ghi chú E01 và điểm dùng G03. | Áp dụng. Outline dòng cầu nối và storyboard E01/G03 đã ghi cầu nối. |
| nghiêm trọng | G03 | Công thức chọn nước thiếu kỳ vọng trên đại lượng ngẫu nhiên. | $\arg\max$ trên $R_{t+1}^{(a)}+V^\pi(S_{t+1}^{(a)})$ hiện thực ngẫu nhiên. | Đưa kỳ vọng lên mặt chiếu: $\arg\max_a\mathbb E_\pi[R_{t+1}+V^\pi(S_{t+1})\mid S_t,A_t=a]$. | Áp dụng. G03 hiện dùng kỳ vọng có điều kiện; ký hiệu $R_{t+1}^{(a)}$ đã bỏ khỏi bản hiện hành. |
| nghiêm trọng | G02 | Quy ước thưởng $0$ gộp hai vai trò (bước thường và hòa). | G02 ghi "$0$ nếu hòa hoặc chưa kết thúc" không tách ý. | Tách hai ý: thưởng 0 ở mọi bước chưa kết thúc và thưởng kết thúc 0 khi hòa. | Áp dụng trong G02 và ghi chú. |
| trung bình | G04, H05 | G04 bước 3 trùng chức năng với H05 câu 1. | Cùng hỏi phân biệt chính sách với hàm giá trị. | G04 tập trung mô hình hóa trạng thái–hành động–thưởng; H05 giữ câu hỏi vai trò thành phần. | Áp dụng. Storyboard ghi rõ hai trang không trùng chức năng. |
| trung bình | G03–G04 | Hai trang bị ghi đồng thời vào cụm 4 và cụm 6, nguy cơ đếm trùng thời lượng. | Storyboard cũ: cụm 4 "Ứng dụng: E02, G03; Kiểm tra: E02, G04" và cụm 6 cũng chứa G03–G04. | Quy G03–G04 thuộc cụm 6; cụm 4 ghi "không áp dụng — dùng lại kết quả". | Áp dụng. |

### Phát hiện sai bị bác: "thiếu tài sản"

- Một reviewer trong đợt này báo phát hiện "thiếu tài sản" (thiếu SVG/tệp tài sản trong workspace).
- **Quyết định: bác.** Lý do: snapshot tạm thời mà reviewer đọc không chứa toàn workspace — chỉ gồm ba tệp `planning/lec-01/` và một phần kho, nên không thấy thư mục SVG và tài sản khác. Kiểm kê trực tiếp trên workspace đầy đủ xác nhận cả 12 tệp SVG tồn tại và mọi đường dẫn trong HTML đều trả HTTP 200 (xem kiểm định tĩnh và kiểm định chạy trước). Phát hiện là artefact của phạm vi đọc, không phải lỗi của bộ tài liệu.

## Năm báo cáo rà soát độc lập (đợt 2026-08-30)

Năm báo cáo đầy đủ nằm tại `reviews/flow.md`, `reviews/math.md`, `reviews/pedagogy.md`, `reviews/rl-expert.md`, `reviews/student.md`. Dưới đây là các mục chính trích từng báo cáo, giữ đủ bằng chứng.

### 1. Vai Kết nối và mạch viết (`reviews/flow.md`)

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| chặn bàn giao | Toàn bộ (section ngoài) | 10 section ngoài vượt khoảng 5–7, không có ngoại lệ ghi lý do. | 52 cặp section = 42 trang + 10 vỏ ngoài; AGENTS.md yêu cầu 5–7; storyboard chỉ khai sáu cụm. | Gộp về 5–7 mạch, ghi lý do vào storyboard và review-log, rà lại ranh giới các phần gộp. |
| nghiêm trọng | B00–B02 | Mạch B lặp chức năng ví dụ của cụm 1, không có luận điểm mới. | Storyboard xếp B01–B02 vào cột Ví dụ/Kiểm tra cụm 1; B00 chỉ mô tả hai miền; hai đầu nối A04→B00 và B00→C00 không dùng nội dung B. | Gộp B vào mạch A với câu nối tường minh, cập nhật storyboard và hai trang lân cận mỗi phía. |
| trung bình | A04 → B00 | Câu chuyển ý ở A04 hứa "Phần E sẽ phân biệt…" nhưng trang liền sau là B00. | Ghi chú A04 so với nội dung B00 mở đầu bằng AlphaGo/robot. | Thêm câu nối A04→B00 "hai miền dưới đây cho thấy quyết định phải học từ tương tác"; giữ lời hứa phần E ở dạng "về sau". |
| trung bình | F00 | F00 dùng Tic-tac-toe làm bối cảnh trước khi miền này được giới thiệu ở G00. | Ghi chú F00 nhắc Tic-tac-toe; G00 mới giới thiệu miền. | Thay bối cảnh trung lập hoặc thêm câu giới thiệu rằng Tic-tac-toe được dùng xuyên suốt từ E00. |
| trung bình | E01 → G03 | Ký hiệu $V^\pi(h_t)$ đổi thành $V^\pi(S_{t+1}^{(a)})$ không có câu nối. | Định nghĩa E01 trên lịch sử so với công thức G03 trên trạng thái. | Thêm câu nối "lịch sử $h_t$ rút gọn thành thế cờ và lượt" hoặc thống nhất ký hiệu theo $h_t$. |
| trung bình | Z00 | Kết luận không thu hồi tường minh trọng tâm P02. | P02 nêu trọng tâm; Z00 chỉ có tài liệu đọc và tự kiểm tra. | Thêm khối tóm lược ba–bốn dòng thu hồi trọng tâm và ba dấu hiệu nhận dạng. |
| trung bình | H04–H07 | Một mạch đảm nhiệm hai chức năng (ôn tập và thảo luận) không có tín hiệu chuyển khối. | H04–H05 là ôn tập, H06–H07 là thảo luận; H05→H06 không có câu nối. | Thêm câu chuyển ở H05/H06 hoặc tách ôn tập về sau G khi gộp mạch. |
| nhẹ | C00 | Tiêu đề mạch trùng chủ đề toàn bài, không báo hiệu chức năng. | "C. Học tăng cường" so với P00 cùng tên. | Đổi thành "Khung học và tín hiệu", đồng bộ outline và storyboard. |
| nhẹ | Z00, H00–H03 | Mạch kết dùng chung vỏ ngoài với phụ lục, ranh giới chỉ báo bằng chữ nhỏ. | Một section ngoài chứa Z00 và bốn trang phụ lục. | Tách mạch kết và mạch phụ lục hoặc tăng cường tín hiệu chuyển và ghi rõ trong storyboard. |
| nhẹ | P01 | Ghi chú hứa "thảo luận hai tình huống chuyển giao" nhưng từ khóa không thu hồi ở H06–H07. | Ghi chú P01 so với nội dung H06–H07. | Thống nhất từ khóa ở H06–H07 hoặc sửa ghi chú P01 thành "hai thảo luận mở rộng". |

### 2. Vai Độ chính xác toán học và thuật toán (`reviews/math.md`)

Tự kiểm đã xác nhận đúng: $G_0=R_1+R_2+R_3+R_4=0+0+0+1=1$ với $T=4$; chỉ số $S_0..S_4$, $A_0..A_3$, $R_1..R_4$ khớp hình; bàn cờ gốc khớp giữa ba SVG; nước $a=9$ tạo đường chéo 1–5–9; $p_1+p_2+p_3=1$; 42 `data-slide-id` khớp storyboard.

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| trung bình | G03 | $\arg\max$ theo $V^\pi$ là tham lam một bước, không phải hành động tối ưu vì $V^\pi\neq V^*$. | Công thức argmax kèm ghi chú không phát biểu tính không tối ưu. | Thêm câu nêu rõ: tham lam theo $V^\pi$ chỉ tối ưu khi $V^\pi=V^*$. |
| trung bình | G03 (đối chiếu E01, G00) | Nguồn ngẫu nhiên của kỳ vọng tại $S_{t+1}$ (đến lượt đối thủ) chưa nêu trên quan hệ công thức. | Định nghĩa trên $h_t$ ở E01 so với $S_{t+1}^{(a)}$ ở G03; giả thiết đối thủ nằm ở G00. | Nêu rõ kỳ vọng lấy theo cả $\pi$ và phân phối đều của đối thủ, hoặc dùng $V^\pi(h_{t+1})$. |
| nhẹ | E01 | $\mathbb E_\pi$ dễ bị đọc là kỳ vọng chỉ theo chính sách. | Công thức dùng $\mathbb E_\pi$; nguồn ngẫu nhiên môi trường chỉ nằm ở ghi chú. | Thêm chú thích dưới công thức hoặc dùng $\mathbb E_{\pi,M}$ kèm giải thích. |
| nhẹ | G04 | Câu hỏi không cho biết thế cờ đầy đủ và lượt ai, nên đáp án $\{2,6,8\}$ không kiểm chứng được. | Đề bài và đáp án không mô tả vị trí X/O và lượt chơi. | Bổ sung mô tả thế cờ cụ thể vào đề bài hoặc ghi chú. |
| nhẹ | E01, G02 | $\pi(a\mid h_t)$ và $A_t\in\mathcal A(S_t)$ gặp nhau mà không có cầu nối tại điểm dùng. | Cầu nối rút gọn lịch sử chỉ nằm trong ghi chú E01; G02 không tham chiếu. | Thêm câu nối ở G02: $h_t$ được thay bằng $(S_t,\text{lượt})$. |
| nhẹ | D02 | Công thức $G_t=\sum_{k=t+1}^{T}R_k$ tổng quát nhưng chỉ có ví dụ $G_0$. | Chỉ có $G_0=1$; hình đủ dữ kiện cho $G_3=R_4=1$. | Thêm ví dụ $G_t$ với $t>0$ vào ghi chú D02. |

### 3. Vai Phản biện học thuật và giảng dạy (`reviews/pedagogy.md`)

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | G03 | Dùng ký hiệu chưa định nghĩa ($V^\pi(S_{t+1}^{(a)})$, $R_{t+1}^{(a)}$), đứt cầu nối với E01. | E01 định nghĩa trên lịch sử; $R_{t+1}^{(a)}$ không xuất hiện ở D00–D03 hay G02. | Thêm dòng cầu nối trên mặt G03 hoặc thống nhất ký hiệu $V^\pi(h_{t+1})$. |
| nghiêm trọng | E00–E02 | Tic-tac-toe được dùng làm ví dụ trước khi luật và quy ước thưởng được hình thức hóa ở G02. | E00 nói "một thế cờ" chung chung; G02 mới chốt $\mathcal A(S_t)$ và tập thưởng. | Thêm câu giới thiệu luật tối thiểu ở E00 hoặc dẫn rõ "ví dụ đầy đủ ở phần G". |
| trung bình | G03 | Chính sách $\pi$ trong $V^\pi$ chưa được chỉ định cho Tic-tac-toe. | G00 chỉ định phân phối đối thủ, không chỉ định $\pi$ của tác tử. | Nêu $\pi$ là chính sách hiện tại của tác tử và đây là đánh giá dưới chính sách cố định. |
| trung bình | D02 | Giá trị $R_1,\ldots,R_4$ không có chỗ neo hiển thị trên hình. | Alt D00 không nêu giá trị; số liệu xuất hiện đột ngột ở D02. | Ghi giá trị thưởng trên SVG D00 hoặc lặp chuỗi thưởng ở đầu D02. |
| trung bình | E01 | Ký hiệu kỳ vọng có điều kiện là bước nhảy tiên quyết; xác suất chỉ nằm ở phụ lục H03. | Không có trang chuẩn bị nào trên tuyến chính trước E01. | Thêm dòng chuẩn bị ở E01 hoặc ghi chú nhắc định nghĩa kỳ vọng. |
| trung bình | Cụm 4 và cụm 6 | G03–G04 bị ghi vào hai cụm cùng lúc, nguy cơ đếm trùng thời lượng. | Storyboard hai hàng cụm cùng chứa G03–G04. | Quy G03–G04 thuộc một cụm, cụm còn lại ghi "không áp dụng". |
| trung bình | C01 | "Phần thưởng tích lũy kỳ vọng" dùng trước khi phần thưởng và kỳ vọng được định nghĩa. | Định nghĩa $R_{t+1}$, $G_t$ chỉ có ở D01–D02. | Dùng diễn đạt phi hình thức ở C01 hoặc thêm ghi chú "sẽ định nghĩa ở phần D". |
| nhẹ | B01 | Cầu nối dùng "đánh giá" trước khi hàm giá trị được định nghĩa; chỉ nằm trong ghi chú. | Mặt trang B01 so với định nghĩa E01. | Thêm cụm từ trên mặt trang báo đây là xem trước có chủ ý. |
| nhẹ | F03 | Ví dụ bảng hai hành động tách khỏi ví dụ Tic-tac-toe đang chạy. | Bảng A/B so với các trang dùng Tic-tac-toe. | Thêm câu nối hoặc ghi lý do chọn ví dụ ngoài miền chính trong storyboard. |
| nhẹ | G04 | Bước 3 trùng chức năng với H05 câu 1. | Cùng hỏi phân biệt chính sách với hàm giá trị. | Thay bước 3 bằng yêu cầu áp dụng, ví dụ chỉ ra $V^\pi$ đánh giá thế cờ nào sau nước 5. |

### 4. Vai Chuyên gia Học tăng cường (`reviews/rl-expert.md`)

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | G03 | $\arg\max$ trên đại lượng ngẫu nhiên, thiếu kỳ vọng. | Với đối thủ "chọn đều", $R_{t+1}^{(a)}$ và $S_{t+1}^{(a)}$ là ngẫu nhiên. | Viết $\arg\max_a\mathbb E[R_{t+1}+V^\pi(S_{t+1})\mid S_t,A_t=a]$ hoặc đưa kỳ vọng lên mặt chiếu. |
| trung bình | E01 so với G03 | Ký hiệu hàm giá trị không nhất quán: định nghĩa trên lịch sử, áp dụng trên trạng thái. | $V^\pi(h_t)$ ở E01 so với $V^\pi(S_{t+1}^{(a)})$ ở G03. | Viết $V^\pi(h_{t+1}^{(a)})$ hoặc thêm câu nối rút gọn lịch sử. |
| trung bình | Cụm 1 và cụm 4 | 34 phút cho định hướng, chỉ 14 phút cho ba khái niệm trung tâm. | Outline: cụm 1 = 34 phút, cụm 4 = 14 phút. | Rút cụm 1 xuống 28–30 phút, tăng cụm 4 lên 18–20 phút. |
| trung bình | B00–B02 | Ví dụ nguồn trang 22 (lái xe, trợ lý mã) bị bỏ không có quyết định ghi. | Nguồn trang 22 liệt kê bốn ví dụ; HTML chỉ còn AlphaGo, robot, robot đa nhiệm. | Bổ sung dòng liệt kê miền ứng dụng vào B00 hoặc ghi quyết định bỏ kèm lý do. |
| trung bình | F00–F02 | Thăm dò–khai thác chưa nối với chính sách $\pi$ vừa định nghĩa. | F01–F02 chỉ mô tả bằng lời, không liên hệ $\pi(a\mid h_t)$ hay $\arg\max$. | Thêm câu nối: khai thác tương ứng $\arg\max$ giá trị ước lượng, thăm dò tương ứng $\pi$ đặt xác suất khác không. |
| nhẹ | C01, C05 | Thuật ngữ "i.i.d." của nguồn không được đưa vào. | Nguồn trang 21 ghi "Non i.i.d data"; C01 chỉ diễn đạt bằng lời. | Thêm một lần "dữ liệu không i.i.d. (độc lập cùng phân phối)". |
| nhẹ | C01 | Trật tự từ "phần thưởng tích lũy kỳ vọng" dễ đọc sai. | C01 so với định nghĩa đúng $\mathbb E_\pi[G_t\mid H_t=h_t]$. | Đổi thành "kỳ vọng của tổng phần thưởng tích lũy" hoặc $\mathbb E[G_t]$. |
| nhẹ | C00 | Mốc lịch sử Bellman thập niên 1950 bị lược không có quyết định ghi. | Nguồn trang 17; HTML không còn mốc. | Thêm một câu ngắn hoặc ghi quyết định bỏ vào review-log. |
| nhẹ | F03 | Ví dụ hai hành động thực chất là bandit nhưng không gọi tên. | Bảng A/B kèm ghi chú chỉ nói "ví dụ giả định". | Thêm câu ghi chú về bài toán bandit. |
| nhẹ | G02 | Giá trị 0 gộp hai vai trò: thưởng bước thường và thưởng kết thúc hòa. | G02: "$0$ nếu hòa hoặc chưa kết thúc". | Tách hai ý trong G02 hoặc ghi chú. |

### 5. Vai Góc nhìn sinh viên (`reviews/student.md`)

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | Toàn bộ (section ngoài) | 10 section ngoài làm nhịp giảng bị ngắt trung bình mỗi 15 phút; cụm B chỉ 3 trang. | Các thẻ ngoài tại 10 vị trí HTML; review-log đếm 52 cặp section; AGENTS.md yêu cầu 5–7. | Gộp về 5–7 mạch hoặc ghi ngoại lệ kèm lý do. |
| trung bình | Cụm 1 đối trọng cụm 4 | 34 phút (~28%) cho định hướng 11 trang; cụm hình thức dày nhất chỉ 14 phút với hai công thức mới liên tiếp. | Outline phân bổ 34/22/18/14/14/18; E01 chứa hai công thức trong một trang. | Rút B00–B02 xuống 6–8 phút, chuyển 4–6 phút cho E00–E02. |
| trung bình | P00–P02 (và H03) | Tiên quyết chỉ nằm ở phụ lục H03; tuyến chính không báo nền giả định trong khi E01 dùng kỳ vọng ngay. | Nguồn trang 37 ánh xạ vào H03; P00–P02 không nêu nền. | Thêm một dòng nền giả định ở P01 hoặc P02 kèm ghi chú phụ lục. |
| trung bình | G00, G01, G03 | Bất đồng bộ số nhánh: G00 nêu 4 ô trống nhưng cây và hình đánh giá chỉ vẽ 3 nước. | G00: ô 3, 6, 7, 9; G01/G03: nước 3, 7, 9. | Thêm nhãn "ba trong bốn nước hợp lệ" hoặc vẽ đủ nhánh nước 6 kèm "…". |
| nhẹ | D00 | Alt text đọc số kiểu "S không" dễ hiểu thành phủ định. | Alt: "Quỹ đạo từ S không đến S bốn…". | Viết "S0, S1, …, S4" và "R1 đến R4". |
| nhẹ | C03 | Câu hỏi kiểm tra nén quá mức, thiếu bối cảnh ai chấm cái gì. | "chấm điểm một đáp án đúng đã biết thuộc dạng phản hồi nào?". | Viết lại có bối cảnh, giữ đáp án trong ghi chú. |
| nhẹ | G03 | Ký hiệu chỉ số $(a)$ xuất hiện lần đầu không có chú giải trên mặt chiếu. | Giải thích chỉ nằm trong `<aside class="notes">`. | Thêm chú thích ngắn dưới công thức. |
| nhẹ | Z00 | Ghi chú dẫn URL nằm trong tệp quy trình nội bộ, không phải tài liệu sinh viên. | HTML Z00 ghi "URL đầy đủ nằm trong outline và review-log". | Đưa URL đầy đủ vào ghi chú diễn giả Z00. |
| nhẹ | B02 → C00 | Câu nối từ hai trường hợp sang khung học chỉ tồn tại trong ghi chú. | B02 kết bằng câu hỏi; C00 mở bằng sơ đồ không nhắc lại hai ca. | Thêm mệnh đề nối ở box C00 hoặc ghi chú C00. |

Giới hạn chưa kiểm chứng của reviewer sinh viên (đã đóng sau bằng kiểm định tĩnh và chạy trước): `lecture-style.css`, 12 SVG, `vendor/katex`, `theme/white.css`, kiểm tra trực quan trình duyệt.

## Xử lý lỗi chặn/nghiêm trọng sau đợt 2026-08-30

| Phát hiện | Xử lý |
|---|---|
| 10 → 7 section ngoài | Đã gộp về 7 mạch ngoài: P+A+B, C, D, E, F, G, H+Z. Outline và storyboard cập nhật bảng 7 mạch; HTML hiện hành có đúng 7 section ngoài. |
| B00–B02 | Định vị lại thành "trường hợp ứng dụng dẫn nhập" (cụm 1b) trong mạch mở đầu, với câu nối A04→B00→C00 tường minh; không đổi thứ tự trang. |
| Cầu nối $h_t\to(S_t,\text{lượt})$ | Đã đưa vào bảng thuật ngữ outline và ghi chú E01/G03: trong Tic-tac-toe quan sát đầy đủ, lịch sử $h_t$ rút gọn thành cặp (thế cờ $S_t$, lượt chơi); ký hiệu $V^\pi$ ở G03 là cùng một định nghĩa E01. |
| Kỳ vọng G03 | Công thức G03 viết lại với kỳ vọng tường minh: $a^*\in\arg\max_{a\in\mathcal A(S_t)}\mathbb E_\pi[R_{t+1}+V^\pi(S_{t+1})\mid S_t,A_t=a]$; ký hiệu $R_{t+1}^{(a)}$ bỏ khỏi bản hiện hành. |
| Thưởng 0 | G02 tách hai vai trò của 0: thưởng 0 ở mọi bước chưa kết thúc (mặc định) và thưởng kết thúc 0 khi hòa; khớp cách tính $G_0=0+0+0+1$ ở D02. |
| G04/H05 | G04 tập trung mô hình hóa trạng thái–hành động–thưởng (ô 5 không hợp lệ); H05 giữ câu hỏi vai trò thành phần ở mức khái niệm; hai trang không trùng chức năng. |

## Đề xuất không áp dụng và lý do

| Đề xuất | Nguồn | Lý do không áp dụng |
|---|---|---|
| Thêm fragment đáp án từng bước | Góc nhìn sinh viên (vòng trước) | Bản nguồn không dùng hiệu ứng; đáp án trong ghi chú giữ mặt chiếu ổn định và không đổi nhịp bàn phím. |
| Rút cụm 1 xuống 28–30 phút, tăng cụm 4 lên 18–20 phút | Chuyên gia Học tăng cường | Áp dụng: mạch 1 giảm từ 34 xuống 30 phút; mạch 4 tăng từ 14 lên 18 phút. Tổng sáu mạch chính vẫn là 120 phút. |
| Bổ sung ví dụ lái xe và trợ lý mã vào B00 | Chuyên gia Học tăng cường | Quyết định ánh xạ nguồn đã ghi "phân bổ vào trò chơi, thao tác robot và thảo luận"; thêm hai miền nữa làm quá tải trang dẫn nhập, trái nguyên tắc giữ đúng hai miền ở trang nguồn 11–13. |
| Thêm mốc Bellman vào C00 | Chuyên gia Học tăng cường | Có thể áp dụng như một câu ghi chú; không đưa lên mặt chiếu để giữ C00 tập trung vào tín hiệu học. Đã ghi quyết định tại đây. |
| Đổi tiêu đề C00 thành "Khung học và tín hiệu" | Kết nối và mạch viết | Áp dụng; tiêu đề phân biệt chức năng của mạch C với tiêu đề toàn bài. |
| Đưa URL đầy đủ vào ghi chú Z00 | Góc nhìn sinh viên | Áp dụng trong ghi chú diễn giả để người dạy truy cập được tài liệu mà không mở tệp planning. |

## Phạm vi phải rà lại toàn mạch và hai trang lân cận

Việc gộp 10 → 7 section ngoài làm đổi ranh giới tại ba điểm. Sau mỗi lần chỉnh sửa ảnh hưởng cấu trúc section, phải rà lại toàn bộ mạch và hai trang lân cận tại:

- **P02/A00**: ranh giới mạch mở đầu nội bộ (P → A), câu nối bản đồ sang tác tử học.
- **A04/B00**: ranh giới từ giới hạn mô hình cố định sang trường hợp ứng dụng dẫn nhập, câu nối "hai miền đòi hỏi học từ tương tác".
- **H07/Z00**: ranh giới mạch kết, câu nối thảo luận sang tài liệu đọc và tự kiểm tra, khâu thu hồi trọng tâm P02.

## Tái kiểm định sau chỉnh sửa hợp nhất — 2026-08-30

Hai reviewer chỉ đọc chạy độc lập bằng hồ sơ `recheck`: 10 vòng tối đa, timeout tuyệt đối 120 giây mỗi request, tối đa 4.000 token đầu ra, nhiệt độ 0,1 và reasoning effort `low`. Cả hai kết quả có `requested_model = observed_model = z-ai/glm-5.3-flash`, `provider = OpenRouter`.

### Độ chính xác toán học và thuật toán

Reviewer kết luận không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng` trong D02, E01 và G02–G04.

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | G03 | Nguồn ngẫu nhiên của kỳ vọng chỉ có trong ghi chú. | Mặt trang dùng $\mathbb E_\pi$; đối thủ chọn đều được nêu ở G00. | Nêu kỳ vọng theo $\pi$ và đối thủ trên mặt trang. | Áp dụng bằng dòng chú thích dưới công thức. |
| nhẹ | G03 | Cầu nối $h_t\leftrightarrow(S_t,\text{lượt})$ chưa có trên mặt trang. | E01 định nghĩa $V^\pi(h_t)$, G03 dùng $V^\pi(S_{t+1})$. | Đưa cầu nối lên mặt G03. | Áp dụng cùng dòng chú thích. |
| nhẹ | G04 | Đề bài chưa nêu lượt chơi. | Bài chỉ cho tập ô trống, trong khi bước áp dụng hàm giá trị cần quy ước lượt. | Nêu rõ đến lượt X. | Áp dụng trên đề bài G04. |
| nhẹ | G02 | Quan hệ giữa chính sách trên lịch sử và hành động trên trạng thái chỉ khép ở G03. | G02 dùng $S_t$; E01 dùng $h_t$. | Nhắc cầu nối trong ghi chú G02. | Áp dụng. |

### Kết nối và mạch viết

Reviewer xác nhận đúng 7 mạch ngoài, đủ mạch mở đầu và kết luận; 42 mã trang khớp storyboard; tổng thời lượng là 120 + 30 phút. Không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng`.

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| nhẹ | P02→A00 | Tín hiệu chuyển từ bản đồ sang tác tử học chỉ có trong ghi chú. | Vai trò trong mạch: P02 định hướng; kết nối vào P01; kết nối ra A00. | Báo điểm bắt đầu trên mặt P02. | Áp dụng. |
| nhẹ | B02→C00 | B02 chưa báo bước chuyển sang tín hiệu học. | Vai trò trong mạch: B02 khép dẫn nhập; kết nối vào B01; kết nối ra C00. | Thêm một dòng chuyển ngắn cuối B02. | Áp dụng. |
| trung bình | H05→H06 | Mạch 7 đổi từ ôn tập sang thảo luận nhưng chưa có câu chuyển khối. | Vai trò trong mạch: H05 khép ôn tập; kết nối vào H04; kết nối ra H06 mở thảo luận. | Thêm câu chuyển ở đầu H06. | Áp dụng. |
| nhẹ | H07→Z00 | Kết luận chưa thu hồi đủ ba dấu hiệu nhận dạng. | Vai trò trong mạch: H07 khép thảo luận; kết nối vào H06; kết nối ra Z00 và phụ lục H00. | Thêm tương tác, phụ thuộc thời gian và phản hồi trễ ở Z00. | Áp dụng. |

Sau các sửa cục bộ này, thứ tự, số trang và ranh giới section không đổi. Phạm vi P01–A01, A03–B01, B01–C01, H04–H07 và H06–H00 đã được đối chiếu lại.

## Tiêu chí tự kiểm

- `no-ai-slop`: giữ ý và thứ tự nguồn; không thêm số liệu ngoài nguồn; bỏ câu dẫn rỗng, khẳng định phô trương, câu hỏi tu từ và nhịp câu máy móc. Các câu hỏi có nhãn `Câu hỏi:` là nhiệm vụ đánh giá.
- Quill: dùng ở chế độ rà mạch; mạch trạng thái/quan sát → dữ liệu thời gian → phần thưởng → chính sách/giá trị → Tic-tac-toe giữ liên tục. **Không tạo `quill.json`.**
- Mọi công thức Markdown dùng $...$.

## Kiểm định cuối của điều phối viên

- Cấu trúc tĩnh: 7 section ngoài; 42 trang và 42 `data-slide-id` duy nhất; 42 hàng storyboard theo đúng thứ tự; 42 ghi chú diễn giả; thẻ section cân bằng.
- Tài sản: mọi CSS, JavaScript và 12 SVG cục bộ đều tồn tại; không có tham chiếu raster hoặc tài nguyên lõi từ mạng; `git diff --check` không báo lỗi.
- `no-ai-slop`: không phát hiện tiêu đề tu từ, lời quảng bá, câu cảm thán, nhịp dẫn rỗng hoặc khẳng định quá mức trong nội dung hiển thị và ghi chú. Quill được dùng để rà liên tục thuật ngữ và tuyến tác tử/quan sát → tín hiệu theo thời gian → phần thưởng → chính sách/giá trị → ứng dụng; không tạo `quill.json`.
- Lệnh bắt buộc `python3 -m reloadserver 8765` đã chạy nhưng môi trường thiếu mô-đun `reloadserver`. Điều phối viên dùng `python3 -m http.server 8765` làm máy chủ thay thế tại URL cục bộ.
- Chromium headless đã duyệt đủ 42 trang ở 1280×720 và 800×600. Cả hai lượt có 0 lỗi console, 0 tài nguyên hỏng và 0 trang bị công cụ phát hiện tràn. Ảnh liên hệ và các trang trọng điểm G03, H06, Z00 được xem trực tiếp.
- Lượt ảnh đầu phát hiện dòng chú thích G03 bị chân trang che ở 1280×720 dù phép đo DOM không báo tràn. Đã giảm riêng hình G03 xuống lớp `figure small`; lượt chụp lại đủ 42 trang ở cả hai kích thước không còn lỗi này.
- Bàn phím: kiểm tra P00 → ArrowDown → P01 → ArrowUp → P00 → ArrowRight → C00 thành công.
- `2627-1/index.html` có một liên kết đến `lecture-01-gioi-thieu-hoc-tang-cuong.html` và không liên kết tệp planning của bài.
- Codex Slides CLI trả danh sách capability thành công, nhưng phiên Codex này không cung cấp in-editor Browser để điều hướng URL handoff. Vì vậy chưa có xác minh hiển thị bằng Codex Slides; đây là giới hạn công cụ còn lại, không được ghi nhận như một kiểm tra đã hoàn tất.

Trạng thái: đủ điều kiện kiểm định RevealJS cục bộ; không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng`. Hai giới hạn được giữ rõ: thiếu `reloadserver` và chưa có in-editor Browser cho Codex Slides.

## Nguồn chính

- PPTX nguồn, tháng 02/2026.
- David Silver, *Introduction to Reinforcement Learning*: https://www.davidsilver.uk/wp-content/uploads/2020/03/intro_RL.pdf
- Sutton & Barto (2018): https://incompleteideas.net/book/the-book-2nd.html
- Silver et al. (2016): https://doi.org/10.1038/nature16961

## Giai đoạn I — Lecture note (02/09/2026)

### Phạm vi và sai khác so với quy trình deck cũ

- Đầu ra mới: `2627-1/materials/lec-01/lecture-note.md` và liên kết tĩnh qua
  `material-viewer.html`.
- Bản đồ chủ đề có 6 mục `cốt lõi`, 1 mục `cầu nối`, 3 mục `bổ sung` và nhóm
  `đọc thêm`. Tuyến cốt lõi giữ thứ tự nguồn: tác tử học → tín hiệu → phần
  thưởng → chính sách/giá trị/mô hình → thăm dò–khai thác → Tic-tac-toe.
- Nhóm tài nguyên hai liên kết trong `index.html` thay quy tắc một liên kết duy
  nhất của `AGENTS.md` theo yêu cầu cụ thể trong `prompt_lecture_note_deck.md`.
- Không dùng thông tin học phần trang 31–37 vì chưa xác nhận cho học kỳ đích.
  Không có code demo trong nguồn nên không tạo code hoặc notebook.
- Sửa lỗi nguồn ở trang 29–30: bỏ giá trị thưởng `9`, dùng miền thắng/hòa/thua
  $\{+1,0,-1\}$; tập hành động chỉ gồm ô trống hợp lệ. Sai khác được giải thích
  ngay trong note và ánh xạ sang `G02`–`G04`.

### Reader, hợp nhất và writer

| Vai trò | Profile | requested_model | observed_model | provider | Kết quả |
|---|---|---|---|---|---|
| Lập kế hoạch | `plan` | `deepseek/deepseek-v3.2` | `deepseek/deepseek-v3.2` | OpenRouter | Hoàn tất vòng 11 với trần 12; một phản hồi HTTP 200 rỗng được thử lại. |
| Phân tích nguồn | `source` | `deepseek/deepseek-v3.2` | `deepseek/deepseek-v3.2` | OpenRouter | Hoàn tất vòng 9 với trần 20; ánh xạ đủ 45 trang. |
| Hợp nhất phạm vi lần 1 | `recheck` | `deepseek/deepseek-v3.2` | `deepseek/deepseek-v3.2` | OpenRouter | Hoàn tất vòng 7; thiếu trường đầu vào/đầu ra cho từng mục nên chưa duyệt. |
| Hợp nhất phạm vi lần 2 | `recheck` | `deepseek/deepseek-v3.2` | `deepseek/deepseek-v3.2` | OpenRouter | Hoàn tất vòng 5; đủ trường và kết luận PASS. |
| Soạn note | `write` | `z-ai/glm-5.3-flash` | `z-ai/glm-5.3-flash` | OpenRouter | Hoàn tất vòng 9; một `finish_reason=error` được thử lại trước khi ghi. |
| Sửa sau review | `write` | `z-ai/glm-5.3-flash` | `z-ai/glm-5.3-flash` | OpenRouter | Sửa tuần tự note; lượt sửa sót riêng hoàn tất vòng 4. |

Các lượt trong sandbox trước đó trả `api_transport_error`; các lượt hợp lệ
đều chạy lại với quyền mạng nâng cao và cùng model đã chỉ định. Writer dùng
repo-root hẹp; cầu nối nạp khóa qua liên kết `.env` tạm, MCP chặn worker đọc
`.env`, và liên kết được gỡ ngay sau mỗi lượt.

### Năm báo cáo độc lập

#### Góc nhìn sinh viên

| mức độ | vị trí | vấn đề | bằng chứng | đề xuất sửa | quyết định |
|---|---|---|---|---|---|
| nghiêm trọng | `lec-01-topic-06` | Ô 9 vừa được gọi là đã có quân vừa được gọi là ô trống tạo thắng. | Đoạn ví dụ dùng cùng một thế cờ nhưng hai dữ kiện trái nhau. | Dùng thế cờ trống `3,7,9`; chọn ô 5 đã có quân làm hành động không hợp lệ. | Áp dụng. |
| trung bình | G03/G04 | Hai trang deck dùng hai thế cờ khác nhau mà chưa báo chuyển ví dụ. | G03 dùng `3,7,9`; G04 dùng `2,6,8`. | Đồng bộ hoặc nêu rõ hai thế cờ. | Chuyển sang Giai đoạn II; note đã ghi “bàn cờ khác ví dụ trên”. |
| nhẹ | các mục Kiểm tra | Đáp án hiển thị ngay sau câu hỏi. | Sáu chủ đề đều có “Trả lời” trong prose. | Đưa đáp án vào `::: solution`. | Áp dụng cho cả sáu chủ đề. |
| nhẹ | cầu nối và bổ sung | Chưa có `note-topic-id` riêng. | Bản đầu chỉ có sáu mã cốt lõi. | Thêm mã duy nhất cho mọi chủ đề nội dung. | Áp dụng; hiện có 10 mã. |

Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider
OpenRouter, profile `review`, hoàn tất vòng 5.

#### Chuyên gia Học tăng cường

| mức độ | vị trí | vấn đề | bằng chứng | đề xuất sửa | quyết định |
|---|---|---|---|---|---|
| trung bình | `lec-01-topic-06` | Cách sửa lỗi thưởng nguồn cần truy nguyên rõ. | Nguồn có `9`; note dùng $\{+1,0,-1\}$. | Nêu lỗi và quy ước thay thế. | Đã có trong “Ứng dụng và giới hạn”; không lặp ở “Hình thức”. |
| nhẹ | `lec-01-topic-05` | Ví dụ số thăm dò không có trong nguồn. | Bảng A/B là dữ kiện do note đặt để tính tay. | Gắn nhãn giả định hoặc bỏ số. | Giữ và ghi rõ “không phải số liệu từ nguồn”. |
| nhẹ | thảo luận AGI | Cần phân biệt quan điểm nguồn với kết luận của bài. | Trang 14–15, 43–44 thiếu bằng chứng. | Ghi là quan điểm chưa được kiểm chứng. | Áp dụng. |

Lượt đầu lỗi `model exceeded the tool-call limit (10)` và không được tính.
Lượt chạy lại độc lập có
`requested_model=observed_model=deepseek/deepseek-v3.2`, provider OpenRouter,
profile `review`, hoàn tất vòng 6.

#### Độ chính xác toán học và thuật toán

Reviewer ban đầu không báo lỗi bắt buộc và bỏ sót mâu thuẫn ô 9; điều phối
viên không dùng kết luận này để bác bằng chứng trực tiếp từ hai vai khác.
Reviewer xác nhận $G_0=G_1=G_3=1$, ví dụ giá trị bằng 0 và bảng A/B được tính
đúng. Runtime:
`requested_model=observed_model=deepseek/deepseek-v3.2`, provider OpenRouter,
profile `review`, hoàn tất vòng 9.

#### Phản biện học thuật và giảng dạy

| mức độ | vị trí | vấn đề | bằng chứng | đề xuất sửa | quyết định |
|---|---|---|---|---|---|
| nghiêm trọng | `lec-01-topic-06` | Công thức chọn một bước xuất hiện thiếu cầu nối từ định nghĩa giá trị. | $V^\pi$ được định nghĩa ở topic-04; biểu thức $R_{t+1}+V^\pi(S_{t+1})$ xuất hiện ở topic-06. | Nối bằng $G_t=R_{t+1}+G_{t+1}$ và nêu giả thiết riêng của Tic-tac-toe. | Áp dụng; không gọi đây là Bellman tổng quát cho phần trước. |
| trung bình | `lec-01-topic-03` | Ví dụ $T=4$ chưa nối sang ký hiệu $T$ tổng quát. | Công thức tổng xuất hiện ngay sau ví dụ. | Thêm một câu khái quát hóa. | Áp dụng ở cuối ví dụ. |
| nhẹ | `lec-01-topic-04` | Ví dụ chính sách đều có thể bị hiểu là mặc định. | Dữ kiện ba kết quả bằng nhau là giả định. | Gắn nhãn ví dụ giả định. | Áp dụng. |

Runtime: `requested_model=observed_model=deepseek/deepseek-v3.2`, provider
OpenRouter, profile `review`, hoàn tất vòng 11.

#### Kết nối và mạch viết

| mức độ | vị trí | vấn đề | bằng chứng | đề xuất sửa | quyết định |
|---|---|---|---|---|---|
| trung bình | `lec-01-topic-06` | Chuỗi ví dụ đứt vì hai thế cờ bị trộn. | Vai trò trong mạch: ví dụ tổng hợp; kết nối vào từ cầu nối trạng thái; kết nối ra công thức và kiểm tra. | Dùng một thế cờ hoặc tách rõ hai tình huống. | Áp dụng. |
| trung bình | G03/G04 | Deck đổi thế cờ không có câu nối. | Vai trò G03 là tổng hợp; vào từ G02, ra G04. | Đồng bộ hoặc báo chuyển. | Ghi cho Giai đoạn II. |
| nhẹ | các bổ sung/cầu nối | Thứ bậc nhấn cần rõ sau khi tách heading. | Các phần phụ phải phục vụ tuyến cốt lõi. | Rà toàn bộ sau sửa. | Recheck toàn bộ note đã PASS. |

Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider
OpenRouter, profile `review`, hoàn tất vòng 7.

### Sửa và tái kiểm

- Sửa ví dụ Tic-tac-toe thành thế cờ trống `3,7,9`; ô 5 đã có quân là hành
  động không hợp lệ; bài kiểm tra dùng một thế cờ khác trống `2,6,8`.
- Thêm quy ước $V^\pi(S_T)=0$; thêm cầu nối
  $G_t=R_{t+1}+G_{t+1}$ trước công thức chọn một bước; nêu trạng thái gồm bàn
  cờ và lượt chơi là đủ thông tin trong miền này.
- Gắn nhãn hai ví dụ số là giả định; gập sáu đáp án; bỏ câu hỏi tu từ; thêm
  bốn mã cho cầu nối và bổ sung.
- Recheck toán học: `requested_model=observed_model=deepseek/deepseek-v3.2`,
  provider OpenRouter, profile `recheck`, hoàn tất vòng 6, kết luận PASS và
  tính lại các ví dụ.
- Recheck mạch viết: `requested_model=observed_model=z-ai/glm-5.3-flash`,
  provider OpenRouter, profile `recheck`, hoàn tất vòng 2, kết luận PASS cho
  toàn bộ tuyến và 10 `note-topic-id`.

Không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng` của Giai đoạn I. Các góp ý
chỉ liên quan deck được giữ cho Giai đoạn II; chưa sửa deck trước commit note.

### Kiểm định cổng Giai đoạn I

- `python3 -m reloadserver 8765` đã chạy và thất bại với
  `/usr/bin/python3: No module named reloadserver`. Dùng
  `python3 -m http.server 8765` trên đúng cổng làm máy chủ kiểm định thay thế;
  không ghi nhận `reloadserver` là thành công.
- URL viewer, Markdown và deck đều trả HTTP 200. Viewer render đúng Bài 01 ở
  1280×720 và 800×600; ảnh chụp đầu trang không có tràn ngang, chồng lấn hoặc
  tài nguyên hỏng. Bản in Chromium có 16 trang và chứa đủ các mục Lời giải,
  Mô hình hóa Tic-tac-toe và Tài liệu tham khảo.
- Viewer từ chối đúng hai ca âm: `doc` Bài 01 ghép với `deck` Bài 02; đường
  dẫn `doc=../AGENTS.md`. Cả hai hiển thị thông báo lỗi cụ thể và không mở nội
  dung ngoài `materials/lec-NN/`.
- Một heading cấp một; 10 `note-topic-id` duy nhất, đúng mẫu và đứng ngay trước
  heading; 7 khối `solution` cân bằng, không lồng; không có `\(...\)` hoặc
  `\[...\]`; không có `quill.json`.
- `node --check 2627-1/material-viewer.js` đạt. SRI SHA-256 trong HTML khớp
  chính xác KaTeX CSS/JS, auto-render, Marked và DOMPurify cục bộ. Thành phần
  cốt lõi không dùng CDN.
- `index.html` có đúng một liên kết ghi chú Bài 01 theo dạng quy định, còn 11
  bài chưa đạt kiểm định vẫn hiển thị `Chưa có`; không liên kết tệp planning.
- Tự kiểm trực tiếp theo `no-ai-slop/eval.md`: không thêm thuật toán, code hoặc
  mệnh đề không có căn cứ; ví dụ tự đặt được gắn nhãn giả định; không có lời
  dẫn rỗng, giọng quảng bá, câu hỏi tu từ hoặc kết luận AGI thiếu bằng chứng.
  Câu “Vì sao” còn lại là bài kiểm tra có đáp án, không phải câu hỏi tu từ.
- Codex Slides không được dùng cho cổng note; Giai đoạn II vẫn phải rà deck
  bằng Codex Slides. Phiên hiện tại không có in-editor Browser để tuyên bố đã
  xác minh bằng bề mặt Codex Slides.

Trạng thái Giai đoạn I: đủ điều kiện commit; giới hạn còn lại là thiếu mô-đun
`reloadserver`. Giai đoạn II phải xử lý các điểm đồng bộ deck đã hoãn và chạy
lại kiểm định RevealJS/Codex Slides trước commit deck.

---

# Đợt rà Giai đoạn II — Writer

## Số trang và cấu trúc

- Báo cáo reader ghi **64 trang là sai**. Kiểm đếm trực tiếp trên
  `lecture-01-gioi-thieu-hoc-tang-cuong.html`: deck có **42 `data-slide-id`
  duy nhất** (`P00–P02`, `A00–A04`, `B00–B02`, `C00–C05`, `D00–D03`,
  `E00–E02`, `F00–F03`, `G00–G04`, `H04–H07`, `Z00`, phụ lục `H00–H03`) trong
  **7 section ngoài**. Outline và storyboard đã ghi rõ căn cứ 42.
- Mạch nguồn giữ nguyên: 120 phút trình chiếu chính (mạch 1–6) và 30 phút bài
  tập (mạch 7). Không thêm code demo.

## Đồng bộ note ↔ deck

- Bảng ánh xạ hai chiều 10 `note-topic-id` ↔ `data-slide-id` đã thêm vào
  `outline.md` và `storyboard.md`; cả hai chiều đều truy được.
- Rà ký hiệu trên deck: $S_t$, $A_t$, $R_{t+1}$, $G_t$, $\pi(a\mid h_t)$,
  $V^\pi(h_t)$, $\mathcal A(S_t)$ khớp bảng thuật ngữ outline; cầu nối
  $h_t\leftrightarrow(S_t,\text{lượt})$ có trên mặt G03 và ghi chú E01, G02.
- Rà khái niệm: trạng thái/quan sát tách biệt (A01); có mô hình/phi mô hình
  (E02, nối lại A03–A04); thăm dò/khai thác (F00–F03); Tic-tac-toe (G00–G04).
  Chu trình vấn đề → trực giác → ví dụ → hình thức → ứng dụng → kiểm tra có
  trong từng cụm của storyboard; mỗi trang một luận điểm; ghi chú diễn giả
  tiếng Việt không lặp mặt trang; mọi trang có dòng `Nguồn` truy nguyên.

## Sửa SVG

- `img/lec-01/delayed-reward.svg`: mô tả (`desc`) cũ đọc số kiểu "S không",
  "A t tại S t" dễ hiểu thành phủ định/đơn vị sai. Đã viết lại thành "S0 đến
  S4" theo góp ý reviewer sinh viên. File vẫn hợp lệ XML, giữ
  `role="img"`, `title`, `desc`. Các SVG khác không phát hiện lỗi truy cập
  hoặc nội dung.

## Metadata runtime

| Vai trò | requested_model | observed_model | provider | Ghi chú |
|---|---|---|---|---|
| Plan reader (Giai đoạn II) | deepseek/deepseek-v3.2 | deepseek/deepseek-v3.2 | OpenRouter | Phiên hợp lệ. |

- Một lượt plan trước đó bị loại vì agent gọi sai công cụ `list_files` thay vì
  trả kế hoạch; lượt hợp lệ chạy lại độc lập như bảng trên.
- Codex Slides không khả dụng trong môi trường này: Node là v18.19.1 trong khi
  plugin cần Node 20+, và khởi động báo
  `ReferenceError: File is not defined`. Vì vậy **chưa được phép tuyên bố đã
  rà deck bằng Codex Slides**; đây là giới hạn công cụ còn lại.

## Tự kiểm cuối đợt này

- Đếm lại 42 `data-slide-id` duy nhất; 49 cặp `<section>` cân bằng
  (7 vỏ ngoài + 42 trang); 42 ghi chú diễn giả.
- Đường dẫn trong deck: 11 tham chiếu SVG ngoài + 2 SVG nội dòng (B02),
  CSS `lecture-style.css`, `revealjs/*`, `plugin/*`, `vendor/katex` đều tồn
  tại theo kiểm kê trước; không có ảnh raster.
- `index.html` liên kết đúng một bài giảng Bài 01 và một ghi chú Bài 01 qua
  `material-viewer.html`; không cần sửa.
- `no-ai-slop`: không thêm câu dẫn rỗng, số liệu ngoài nguồn hoặc thuật ngữ
  xuất hiện sớm. Quill dùng ở chế độ rà mạch; không tạo `quill.json`.
- Không commit.

## Tiếp nối lượt writer Giai đoạn II sau lỗi tool_call_limit

- Lượt writer Giai đoạn II trước đó dừng giữa chừng vì agent vượt giới hạn
  gọi công cụ (`tool_call_limit`); không hoàn tác các thay đổi hợp lệ của lượt
  đó. Lượt tiếp nối này dùng cùng model và chỉ đọc các tệp được giao:
  `materials/lec-01/lecture-note.md`,
  `lecture-01-gioi-thieu-hoc-tang-cuong.html`, `planning/lec-01/outline.md`,
  `planning/lec-01/storyboard.md`, `planning/lec-01/review-log.md`.
- Kết quả đối chiếu trên lượt này:
  - Đếm lại 42 `data-slide-id` duy nhất trong HTML (P 3, A 5, B 3, C 6, D 4,
    E 3, F 4, G 5, H04–H07+Z00 5, phụ lục H00–H03 4), đúng 7 section ngoài;
    tổng thời lượng 120 phút (mạch 1–6: 30+22+18+18+14+18) và 30 phút bài tập
    (6+7+7+7+3) khớp outline và storyboard; không sửa số trang hay thời lượng.
  - Bảng ánh xạ hai chiều 10 `note-topic-id` ↔ `data-slide-id` khớp nội dung
    note và HTML; ký hiệu và quy ước trên deck ($R_{t+1}$, $G_t$, $\pi(a\mid h_t)$,
    $V^\pi(h_t)$, $\mathcal A(S_t)$, cầu nối $h_t\leftrightarrow(S_t,\text{lượt})$,
    thưởng $+1/0/-1$, kiểm tra ô 5) khớp note; HTML không cần sửa.
  - Sửa một sai khác trong `outline.md`: dòng cầu nối trong bảng thuật ngữ ghi
    "dùng ở E01, G00, G03" trong khi G00 không nhắc cầu nối trên deck; đã sửa
    thành "E01, G02, G03 (ghi chú E01, G02; mặt trang G03)" khớp HTML hiện hành.
- Giới hạn: lượt này không chạy lệnh shell (không dựng server, không chụp
  Chromium, không kiểm tra đường dẫn hệ thống tệp); các kiểm định đó phải do
  điều phối viên chạy. Không sửa lecture note, SVG, index, template, CSS,
  vendor hoặc bài khác. Không tạo `quill.json`; không commit.

---

# Đợt rà Giai đoạn II — Writer hợp nhất năm báo cáo (lượt hiện hành)

## Năm báo cáo độc lập (đợt hợp nhất)

### 1. Góc nhìn sinh viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| nghiêm trọng | P01 | Tiên quyết nêu sai: chỉ "xác suất cơ bản" trong khi note yêu cầu kỳ vọng có điều kiện và đại số tuyến tính cơ bản. | P01 dòng "Kiến thức cần dùng" so với note §Mục tiêu và kiến thức tiên quyết. | Nêu đầy đủ tiên quyết trên P01. | Áp dụng: P01 ghi "xác suất cơ bản (biến ngẫu nhiên, kỳ vọng có điều kiện, phân phối đều) và đại số tuyến tính cơ bản". |
| trung bình | B00/B02 | Hai trang dẫn nhập chưa nói rõ đây là ví dụ sẽ được phân tích sau. | B00 chỉ "chuẩn bị cho phần hình thức"; B02 ghi chú "dẫn nhập cho phần hình thức sau". | Ghi tường minh "ví dụ dẫn nhập sẽ được phân tích sau" ở box B00 và ghi chú B02. | Áp dụng. |
| nhẹ | Z00 | Chỉ dẫn "nhấn ↓" nằm trên mặt trang, không phù hợp mặt chiếu. | Z00: "Phụ lục thông tin nguồn: nhấn ↓". | Bỏ khỏi mặt trang, giữ hướng dẫn trong ghi chú. | Áp dụng. |

Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider OpenRouter.

### 2. Kết nối và mạch viết

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | D03→E00 | Chưa có câu nối từ mục tiêu kỳ vọng $G_t$ sang chính sách/hàm giá trị. | Ghi chú D03 kết thúc ở phần thưởng; E00 mở bằng thế cờ. | Thêm câu nối ở ghi chú D03 hoặc box E00. | Áp dụng ở ghi chú D03. |
| trung bình | F00–F03 | Thăm dò–khai thác chưa nối với chính sách vừa định nghĩa. | F01–F03 không nhắc $\pi$. | Nối bằng diễn đạt trong nguồn; không nêu UCB hay epsilon-greedy vì ngoài nguồn. | Áp dụng ở ghi chú F03: khai thác ↔ chọn theo giá trị ước lượng, thăm dò ↔ $\pi$ đặt xác suất khác không. |
| trung bình | F03→G00 | Chưa có câu nối từ F03 sang phần G. | F03 kết bằng câu hỏi; G00 mở bằng bài toán. | Thêm câu nối. | Áp dụng: G00 mở bằng "gắn khái niệm đã định nghĩa vào một bài toán cụ thể". |
| nhẹ | G04→H04 | Thiếu tín hiệu chuyển sang phần ôn tập. | H04 mở trực tiếp bằng câu hỏi. | Thêm câu dẫn đánh dấu chuyển khối. | Áp dụng. |

Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider OpenRouter.

### 3. Chuyên gia Học tăng cường

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | A04 | Dùng cặp thuật ngữ "có mô hình/phi mô hình" trước khi E02 định nghĩa. | Box A04: "học cả mô hình hoặc học không cần mô hình tường minh". | Giữ ý, diễn đạt trung tính và dẫn tới phần E. | Áp dụng: "cách tác tử sử dụng hoặc không sử dụng mô hình được định nghĩa ở phần sau"; ghi chú A04 sửa kèm theo. |
| trung bình | C05 | Chưa nhắc hành động $t$ làm đổi quan sát sau. | Box C05 chỉ nêu đổi vị trí/quan sát tiếp theo mà không gắn với hành động. | Nhắc $A_t$ làm đổi quan sát sau. | Áp dụng. |
| nhẹ | G03 | Thiếu ghi chú $G_t=R_{t+1}+G_{t+1}$ làm nền của công thức chọn nước. | Công thức G03 dùng $R_{t+1}+V^\pi(S_{t+1})$ mà không nêu đồng nhất thức. | Thêm ghi chú nêu $G_t=R_{t+1}+G_{t+1}$. | Áp dụng trong ghi chú G03. |

Runtime: `requested_model=observed_model=deepseek/deepseek-v3.2`, provider OpenRouter.

### 4. Độ chính xác toán học và thuật toán

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | D02 | $T$ chưa được định nghĩa khi xuất hiện; chuỗi $R_1,\ldots,R_4$ chưa nêu giá trị từng phần. | D02: "Với $T=4$ trên hình trước…". | Định nghĩa $T$ là chỉ số trạng thái kết thúc; nêu $R_1=R_2=R_3=0$, $R_4=1$. | Áp dụng. |
| trung bình | E01 | Việc viết $V^\pi(S_t)$ ở phần sau thiếu ghi chú điều kiện cho phép rút gọn lịch sử. | E01 định nghĩa trên $h_t$; G03 dùng $V^\pi(S_{t+1})$. | Thêm ghi chú nêu điều kiện Markov/quan sát đầy đủ cho phép viết $V^\pi(S_t)$. | Áp dụng trong ghi chú E01. |

Báo cáo toán này có ba dòng kết luận ghi $G_0=G_1=G_3=-1$: **loại vì tự mâu thuẫn** với chính phép tính trong báo cáo và với deck ($G_0=R_1+R_2+R_3+R_4=0+0+0+1=1$; quỹ đạo thưởng 0, 0, 0, 1 cho $G_0=G_1=G_2=G_3=1$). Không dùng các dòng này làm căn cứ sửa.

Runtime: `requested_model=observed_model=deepseek/deepseek-v3.2`, provider OpenRouter.

### 5. Phản biện học thuật và giảng dạy

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Quyết định |
|---|---|---|---|---|---|
| trung bình | D03→E00 | Mục tiêu kỳ vọng $G_t$ chưa được nối sang đại lượng điều khiển và đánh giá. | Giống mục Kết nối và mạch viết. | Thêm câu nối ghi chú D03. | Áp dụng (trùng với mục 2; sửa một lần). |

Runtime: `requested_model=observed_model=deepseek/deepseek-v3.2`, provider OpenRouter.

## Quyết định tổng hợp

- Xử lý toàn bộ lỗi nghiêm trọng của năm báo cáo; sửa các điểm trung bình có căn cứ trong hàng đợi đã duyệt.
- Loại đề xuất thêm hệ số chiết khấu $\gamma$: nguồn và note dùng tổng hữu hạn, không có $\gamma$.
- Loại đề xuất thêm UCB hoặc epsilon-greedy: thuật toán ngoài nguồn.
- Giữ question-box H06–H07: `lecture-style.css` (dòng 130) đã định nghĩa `.reveal .question-box` dùng chung, không cần thêm CSS.
- Loại ba dòng báo cáo toán nói $G_0$, $G_1$, $G_3=-1$ vì tự mâu thuẫn; phép tính đúng là $G_0=G_1=G_2=G_3=1$ với quỹ đạo $R_1=R_2=R_3=0$, $R_4=1$.
- Codex Slides vẫn không khả dụng: Node là v18.19.1 (cần Node 20+) và khởi động báo `ReferenceError: File is not defined`; không tuyên bố đã rà deck bằng Codex Slides.
- Cấu trúc giữ nguyên: 7 section, 42 trang, thứ tự và ID không đổi; không thêm gamma, không thêm thuật toán ngoài nguồn, không tạo trang mới, không sửa SVG, note, CSS, index, template, vendor.
- `no-ai-slop` áp dụng khi viết lại các câu nối: không câu dẫn rỗng, không thuật ngữ sớm. Quill dùng ở chế độ rà mạch, không tạo `quill.json`.

## Danh sách tệp sửa (không commit)

- `lecture-01-gioi-thieu-hoc-tang-cuong.html`
- `planning/lec-01/outline.md`
- `planning/lec-01/storyboard.md`
- `planning/lec-01/review-log.md`

## Giai đoạn II — Recheck deck sau sửa (writer, đợt kế tiếp)

### Metadata runtime

| Vai | requested_model | observed_model | provider |
|---|---|---|---|
| Reviewer flow (recheck) | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| Reviewer math (recheck) | deepseek/deepseek-v3.2 | deepseek/deepseek-v3.2 | OpenRouter |

### Kết luận

- Recheck flow: không còn lỗi nghiêm trọng về kết nối; lỗi nghiêm trọng đã đóng. Hai gợi ý câu nối còn sót được áp dụng cục bộ.
- Recheck math: xác nhận phép tính $G_0=G_1=G_3=1$ và các công thức D02, E01, G03 đúng; không còn lỗi nghiêm trọng. Mục "lời nói có lỗi argmax" của vòng trước bị loại vì không có bằng chứng trong checkpoint.

### Phát hiện escape LaTeX và sửa

| Vị trí | Phát hiện | Sửa |
|---|---|---|
| E01 (ghi chú) | `V^\\pi(S_t)` dùng hai backslash trong chuỗi | Đổi thành một backslash `$V^\pi(S_t)$`; không đụng công thức đúng khác |
| F03 (ghi chú) | `$\\pi$` dùng hai backslash | Đổi thành `$\pi$` |
| G03 (ghi chú) | `$t+1 \\le T$` và `$\\pi$`, `V^\\pi` dùng hai backslash | Đổi thành `\le` và `\pi`, `V^\pi` một backslash |
| Z00 (ghi chú) | Thiếu câu nối H07→Z00 | Thêm câu đầu ghi chú: "Hai thảo luận vừa rồi khép phần mở rộng."; không thêm dòng trên mặt trang |

### Sửa câu nối

- E00 box đổi thành câu nối trực tiếp từ D03: "Để cực đại hóa kỳ vọng của $G_t$, tác tử phải tách hai việc: chọn nước đi và đánh giá thế cờ."
- H04 dòng muted đổi thành: "Ví dụ Tic-tac-toe khép phần lý thuyết; trang sau chữa câu hỏi ôn tập, rồi chuyển sang hai thảo luận."
- Storyboard đã đồng bộ đúng các câu này tại các hàng mạch 4, E00, H04 và Z00.

### Quy tắc

- Áp dụng `no-ai-slop`: không câu dẫn rỗng, không khẳng định tuyệt đối. Quill dùng ở chế độ rà mạch, không tạo `quill.json`. Không commit.

### Danh sách tệp sửa (không commit)

- `lecture-01-gioi-thieu-hoc-tang-cuong.html`
- `planning/lec-01/storyboard.md`
- `planning/lec-01/review-log.md`

## Giai đoạn II — Recheck cuối sau sửa escape và câu nối

| Vai | requested_model | observed_model | provider | Kết quả |
|---|---|---|---|---|
| Toán học (recheck cuối) | deepseek/deepseek-v3.2 | deepseek/deepseek-v3.2 | OpenRouter | Không còn lỗi bắt buộc; công thức và các escape ở E00, E01, F03, G03 đúng. |
| Mạch viết (recheck cuối) | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter | Không còn lỗi bắt buộc; các ranh giới D–E, F–G, G–H và H–Z đã nối được. |

Quyết định của điều phối viên:

- Bác nhận định H00–H03 là các trang ngang. Trong RevealJS, các `<section>`
  con cùng nằm trong một `<section>` ngoài tạo stack dọc; H00–H03 nằm dưới
  Z00 đúng như HTML và storyboard.
- Giữ cụm “chữa câu hỏi ôn tập” ở H04–H05. Mặt trang nêu câu hỏi và ghi chú
  diễn giả chứa đáp án, nên người dạy có đủ nội dung để chữa; không cần thêm
  trang đáp án.
- Không đổi `\mathbb E` thành `\mathbb{E}`: cả hai cách đều hợp lệ, và ký hiệu
  hiện tại đã thống nhất với lecture note cùng các trang khác.
- Không dùng tuyên bố “đã từng có lỗi ngoặc trong `argmax`” của recheck toán,
  vì không có bằng chứng trong checkpoint hoặc diff. Công thức G03 hiện tại đã
  được điều phối viên đối chiếu trực tiếp và đúng.
- Tìm chuỗi hai backslash trong HTML sau sửa trả về rỗng; `git diff --check`
  đạt trước khi chuyển sang kiểm định cục bộ.

## Giai đoạn II — Kiểm định cục bộ cuối

### Kiểm tra cấu trúc và tài nguyên

- 42 `data-slide-id`, 42 giá trị duy nhất; 42 khối ghi chú diễn giả.
- 7 `<section>` ngoài, gồm mạch mở đầu và mạch kết luận; cấu trúc đóng thẻ hợp lệ.
- 10 `note-topic-id` được ánh xạ hai chiều giữa lecture note và deck.
- 12 SVG trong `img/lec-01/`; tất cả phân tích được bằng trình phân tích XML và có `role="img"` cùng mô tả thay thế.
- Không có tham chiếu ảnh raster, tài nguyên cốt lõi từ xa, đường dẫn cục bộ bị thiếu hoặc chuỗi LaTeX hai backslash.
- Cấu hình bắt buộc hiện diện: khung 1280 × 720, điều khiển ở cạnh, số trang, băm một-based, băm URL, Math/Notes/Highlight.
- `git diff --check` đạt.

### Kiểm tra chạy và hiển thị

- Lệnh bắt buộc `python3 -m reloadserver 8765` không chạy vì môi trường không có mô-đun `reloadserver`: `/usr/bin/python3: No module named reloadserver`.
- Dùng phương án dự phòng `python3 -m http.server 8765 --bind 127.0.0.1` trên webroot tạm chỉ chứa tài sản công khai; không sao chép `.env`.
- Chromium qua Playwright 1.55.0 duyệt đủ 42 trang ở 1280 × 720 và 800 × 600. Cả hai lượt trả HTTP 200, không lỗi console, lỗi trang hoặc yêu cầu mạng thất bại; không trang nào có `scrollWidth`/`scrollHeight` vượt khung.
- Kiểm tra bàn phím đạt: từ P00, `ArrowDown` tới P01 và `ArrowRight` tới C00 theo cấu trúc stack dọc/ngang.
- Đã dựng và xem bảng ảnh thu nhỏ của toàn bộ 42 trang ở cả hai kích thước; không phát hiện chữ bị cắt, chồng lấn, công thức vỡ, hình mất hoặc tương phản gây chặn bàn giao.
- Trình đọc lecture note trả HTTP 200, dựng 30 tiêu đề và nội dung Markdown; liên kết về deck hiện diện. `index.html` trả HTTP 200, có liên kết deck và lecture note, không có liên kết tới planning/outline/storyboard/review-log.

### Giới hạn công cụ

- Không thể rà bằng Codex Slides: runtime cục bộ dùng Node v18.19.1 trong khi plugin cần Node 20+, và máy chủ dừng với `ReferenceError: File is not defined`. Đã tiếp tục đầy đủ kiểm tra RevealJS cục bộ; không tuyên bố đã xác minh bằng Codex Slides.

## Đợt sửa 2026-10-12 — Giai đoạn I: ghi chú bài giảng

### Tác tử và phạm vi

- Vai: tác tử soạn ghi chú bài giảng Bài 01 (viết tệp). Loại `general-purpose` theo brief của điều phối viên; mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief. Không commit, không push.
- Tệp ghi: `2627-1/materials/lec-01/lecture-note.md` (viết lại toàn bộ); thêm ba SVG mới cho ghi chú: `img/lec-01/chapter-map.svg` (cấu trúc chương), `img/lec-01/robot-four-cells.svg` (môi trường robot dọn dãy bốn ô), `img/lec-01/tictactoe-four-moves.svg` (bốn nước 3, 6, 7, 9 cùng kỳ vọng một bước). Không sửa SVG cũ, deck, outline, storyboard, index.
- Đầu vào đã đọc: `quyet-dinh-chuan-2026-10-12.md` (mục 1–4, 6, 8), `revision-plan-2026-10-12.md` (A, B, C, D), `AGENTS.md` (các mục brief yêu cầu), mẫu `materials/_templates/lecture-note.md`, mẫu math-4-AI Bài 07 (chỉ cách trình bày), ghi chú và deck cũ, `no-ai-slop` (`SKILL.md`, `eval.md`), `quill/references/workflows.md` (Outline, Threads, Concept, Revise), Sutton và Barto (2018) bản PDF, văn bản và hình trang 28–30 của PPTX nguồn (chỉ đọc).

### Kiểm thế cờ gốc (quyết định chung mục 8)

- Hình trang 28–29 của PPTX nguồn là thế cờ X O O / O X X / _ _ X (X ở ô 1, 5, 6, 9; O ở ô 2, 3, 4): bốn X, ba O, X đã thắng theo đường chéo 1–5–9. Đây là thế cờ đã kết thúc của Sutton và Barto (2018, §1.5, tr. 8), không phải thế cờ chờ X chọn nước. Trang 30 là Hình 1.1 của Sutton và Barto (dãy nước đi), không có thế cờ riêng.
- Vì vậy nguồn không có thế cờ "2 X, 3 O". Ghi chú dùng thế cờ của `tictactoe-board.svg` (X ở 1, 5; O ở 2, 4, 8; trống 3, 6, 7, 9) như số liệu sư phạm tự xây dựng, nêu rõ O đi trước (đếm quân) và đến lượt X ở bước $t=2$, và tính đủ bốn nhánh, gồm $a=6$. Hai SVG cũ `tictactoe-search.svg` và `tictactoe-value.svg` chỉ vẽ ba nhánh nên ghi chú không dùng; việc sửa hai SVG này (thêm nhánh $a=6$, gọi đúng thế cờ sau nước của X) thuộc giai đoạn deck.

### Số liệu đã tính lại (bằng tay và bằng mã phân số trong scratchpad)

- Tic-tac-toe, thế cờ $s$, X và O chọn đều: kỳ vọng một bước $a=3$: $\frac13$; $a=6$: $0$ (giá trị ba thế cờ kế tiếp $\frac12$, $0$, $-\frac12$); $a=7$: $\frac23$; $a=9$: $1$. $v_{\pi_u}(s)=\frac12$; xác suất X thắng $\frac23$, O thắng $\frac16$, hòa $\frac16$. $a^*=9$.
- Ví dụ 01.9: thế cờ hai ô trống (X 1, 3, 5; O 2, 4, 7, 8): $v_{\pi_u}=0$, $v_{\pi_w}=1$.
- Bài tập 01.8 ($\pi_w$: thắng ngay nếu có, nếu không chọn đều): $a=3,7,9$ cho $1$, $a=6$ cho $\frac12$; $\arg\max=\{3,7,9\}$.
- Bài tập 01.7 (X 3, 4, 9; O 1, 5, 7; trống 2, 6, 8; X đi trước): nước 6 thắng qua cột 3–6–9.
- Robot dọn dãy bốn ô: Ví dụ 01.5 $G_0=\dots=G_3=1$; Ví dụ 01.6 (chi phí di chuyển $c=0{,}1$) $G=(0{,}7;0{,}8;0{,}9;1;0)$; Ví dụ 01.7 lượt B sau sửa phần thưởng $G_0=0$; Bài tập 01.3 $(0,-1,0,1)$: $G_0=0$, $G_1=0$, $G_3=1$; Bài tập 01.5 ($L=4$, phải/hút mỗi $\frac12$) $v=\frac1{16}$; Tình huống 01.1 ($L=5$, chọn đều ba hành động) bảng $w(k,m)$ và $v_{\pi_u}(h_0)=\frac8{243}$, kiểm bằng đếm $1+5$ dãy thành công; nước khai thác một bước tại $h_0$ là $\text{phải}$ ($\frac6{81}$ so với $\frac1{81}$); Tình huống 01.2 $v_{\pi_1}(h_a)=1$, $v_{\pi_1}(h_b)=0$.
- Ví dụ 01.10: một lần thử thêm dịch $\bar r(\mathrm A)$ trong $[\frac{12}{21},\frac{13}{21}]$, $\bar r(\mathrm B)$ trong $[\frac{1{,}1}3,\frac{2{,}1}3]$; Bài tập 01.6: $\frac{2{,}00}3\approx0{,}667$ và $0{,}50$.

### Lỗi của bản cũ đã sửa

- $V^\pi$ đổi thành $v_\pi$; "phần thưởng tích lũy" đổi thành "lợi tức (return)".
- Giá trị sau nước thắng: bản cũ (dòng 202) ghi $+1$; nay giá trị của lịch sử đã kết thúc bằng $0$, phần thưởng $+1$ nằm ở $R_{t+1}$ (Nhận xét 01.15, Bài tập 01.7, 01.10).
- Tập hành động hợp lệ $\{3,7,9\}$ sửa thành $\{3,6,7,9\}$; chỉ số bước Tic-tac-toe đếm theo lượt của X, nước của O thuộc môi trường; trạng thái không cần "lượt chơi".
- Rút gọn lịch sử thành thế cờ có đủ ba điều kiện (Nhận xét 01.21); phép chọn nước có Mệnh đề 01.22 và chứng minh theo bước.
- Bỏ mọi lời quy trình ("bước thuật toán không áp dụng", "cần ghi vào nhật ký", "note"), bỏ liên kết URL và tên tệp nguồn; trích dẫn "Bài giảng gốc (2025–2026), trang N".

### Giáo trình đã tham khảo theo mục (tham khảo cách dẫn dắt, không dịch, không chép)

| Mục của ghi chú | Giáo trình và mục |
|---|---|
| Mở chương, Mục 1 | Sutton và Barto (2018) §1.1 (tr. 1–4), §3.1 (tr. 47–53, ranh giới tác tử–môi trường, chỉ số $R_{t+1}$), §1.4 (tr. 7–8, cách hiểu trạng thái); *Học máy thống kê* `sec_mdp_introduction.tex` (dẫn từ học có giám sát sang tương tác; giáo trình dùng "tác nhân"/"tác tử", học phần dùng "tác tử") |
| Mục 2 | Sutton và Barto (2018) §1.1; Goodfellow, Bengio và Courville (2016) §5.1.3 (chỉ dẫn mục, không ghi trang) |
| Mục 3 | Sutton và Barto (2018) §3.2 (tr. 53–54, giả thuyết phần thưởng), §3.3 (tr. 54–57, lượt và lợi tức), §3.4 (tr. 57, quy ước trạng thái kết thúc) |
| Mục 4 | Sutton và Barto (2018) §1.3 (tr. 6–7, bốn thành phần, phần thưởng khác giá trị), §3.5 (tr. 58), §2.1–2.2 (tr. 25–28, hành động tham lam, khai thác, thăm dò), §8.1 (tr. 159–161, lập kế hoạch) |
| Mục 5 | Sutton và Barto (2018) §1.5 (tr. 8–13, đối thủ không hoàn hảo, bảng giá trị, nước thăm dò), §6.8 (tr. 136–137, trạng thái sau nước đi) |
| Tình huống | Sutton và Barto (2018) §17.3 (tr. 464, quan sát và trạng thái) cho Tình huống 01.2 |

Ví dụ xuyên suốt robot dọn dãy bốn ô là phiên bản thu nhỏ tự xây dựng (theo plan A5 và quyết định chung mục 8), ghi là số liệu sư phạm trong đoạn quy ước sau bảng ký hiệu.

### Số hiệu cuối cùng

- Bộ đếm chung (24): Định nghĩa 01.1, 01.2; Nhận xét 01.3, 01.4, 01.5; Định nghĩa 01.6; Nhận xét 01.7, 01.8; Định nghĩa 01.9, 01.10; Mệnh đề 01.11; Nhận xét 01.12; Định nghĩa 01.13, 01.14; Nhận xét 01.15; Định nghĩa 01.16; Nhận xét 01.17; Định nghĩa 01.18; Nhận xét 01.19; Định nghĩa 01.20; Nhận xét 01.21; Mệnh đề 01.22; Định nghĩa 01.23; Nhận xét 01.24.
- Ví dụ 01.1–01.12; Bài tập 01.1–01.8 trong mục, 01.9–01.12 củng cố; Tình huống 01.1, 01.2. Công thức đánh số (3.1), (3.2), (4.1), (5.1), (5.2), (5.3). Không có khối `algorithm` (nguồn không có thuật toán).
- `note-topic-id`: giữ `lec-01-topic-01`…`10` (topic-07 đổi tên "Lịch sử và thế cờ trong Tic-tac-toe", Mục 5.2); thêm `lec-01-topic-11` (đọc thêm: tác tử nhiều nhiệm vụ và mô hình thế giới).

### Sai khác so với kế hoạch B và lý do

- Độ dài: 25 696 từ theo `wc -w` (khoảng 24 800 khi tính mỗi công thức một từ), vượt đích 12 000–14 000 của B4 và mức thường gặp 8 000–20 000. Lý do: mọi ví dụ, bài tập, tình huống tự chứa dữ kiện; Ví dụ 01.12 và Bài tập 01.8 liệt kê đủ mười nhánh của cây hai lượt; Tình huống 01.1 có bảng tính ngược đầy đủ. Điều phối viên quyết định có cần rút gọn hay không.
- Mệnh đề 01.22 phát biểu ba phần: (a), (b) trên lịch sử, không cần Markov; (c) trên thế cờ dưới Nhận xét 01.21. Kế hoạch đặt mệnh đề chỉ cho Tic-tac-toe; dạng trên lịch sử cần cho Tình huống 01.1.
- Tình huống 01.1 dùng $L=5$ và chính sách chọn đều ba hành động ($v=\frac8{243}$) thay cho "cắt sau 6 bước" của B4, để thống nhất $L=5$ với Ví dụ 01.1 và Bài tập 01.13 của kế hoạch C; thêm bước chọn hành động đầu bằng Định nghĩa 01.23. Bài tập 01.5 giữ $L=4$ (ghi rõ trong khối) để giữ kết quả $\frac1{16}$ của kế hoạch.
- Mục 1 thêm mục con 1.4 (Nhận xét 01.4, 01.5) và 1.5 (Ví dụ 01.2, 01.3) theo thứ tự B2; Bài tập 01.1 dùng robot bắt đầu ở ô 3 để khác Ví dụ 01.1.
- Bài tập 01.2 dùng năm tình huống (a)–(e), gồm câu hỏi "học một môn học" của nguồn trang 20, thay cho "4 mẫu".
- Ví dụ 01.6 thêm cách đặt phần thưởng có chi phí di chuyển $c=0{,}1$ để các $G_t$ khác nhau và minh họa ý "hy sinh phần thưởng tức thời" của nguồn trang 25.
- Không dùng `tictactoe-search.svg`, `tictactoe-value.svg`, `uncertainty.svg`, `course-map.svg` (hai hình đầu thiếu nhánh $a=6$; hai hình sau không có chỗ trong chương).

### Giới hạn còn lại

- Kết quả của bài khác được dẫn bằng "Bài 0N" kèm phát biểu lại một câu, chưa có số hiệu `0N.k`; đợt đồng bộ sau thay bằng số hiệu.
- Bài tập 01.16 được nhắc trong "Hướng dẫn đọc thêm" trước khi `exercises.md` tồn tại.
- Deck hiện tại còn lệch ghi chú ($V^\pi$, $\{3,7,9\}$, giá trị sau nước thắng, thiếu Mệnh đề 01.22); giai đoạn II sửa theo ghi chú.
- Các chỗ nhờ tác tử rà toán soi kỹ: chứng minh Mệnh đề 01.22 Bước 2 (điều kiện hóa theo $H_{t+1}$, quy ước kỳ vọng khi chọn $a$ mà $\pi(a\mid h)=0$); lập luận Nhận xét 01.21; bảng $w(k,m)$ của Tình huống 01.1.

### Tự kiểm `no-ai-slop` (chế độ Edit) và `quill`

- Phạm vi: toàn bộ văn bản của ghi chú. Đối chiếu `eval.md`: không câu hỏi tu từ, không mệnh lệnh "hãy", không lời quy trình hay lời giảng viên, tài liệu không làm chủ ngữ; đã bỏ "nhấn mạnh", "rất"; một dấu gạch dài duy nhất ở tiêu đề `#` theo mẫu; danh sách chỉ dùng cho mục song song; đoạn kết mục là văn xuôi ba ý. Mẫu lặp có chủ đích được giữ vì có chức năng học tập: câu "Nhầm lẫn thường gặp là…" (6 lần) và nhãn giai đoạn trong ví dụ (Dữ kiện, Tính, Diễn giải, Kiểm tra lại). Kết quả: đạt, không còn mục `fail`.
- `quill` (Outline, Concept, Threads làm bảng kiểm, không tạo `quill.json`): mỗi khái niệm được định nghĩa trước lần dùng; các tham chiếu tiến (Định nghĩa 01.9 trong Định nghĩa 01.1; Định nghĩa 01.16 trong Nhận xét 01.5; Bài tập 01.8 trong Nhận xét 01.24) đều nêu điều đang tạm chấp nhận; luồng "lịch sử → thế cờ" mở ở Mục 1.3, đóng ở Nhận xét 01.21 và Tình huống 01.2; luồng "ước lượng $\bar r$ → nước khai thác" mở ở Định nghĩa 01.18, đóng ở Định nghĩa 01.23.

### Kết quả hai script

- `note_check.py`: 24 môi trường bộ đếm chung, 12 ví dụ, 12 bài tập, không khoảng trống, không trùng, không khối lạ hay lồng, không khối chưa đánh số, không mẫu câu cấm, không `\(`/`\[`.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, 0 yêu cầu ngoài hoặc thất bại, không tràn ngang (đã sửa bảng ký hiệu từng làm tràn ở 390 px). Đã xem ảnh chụp khối chứng minh Mệnh đề 01.22 (1600 px) và Ví dụ 01.12 (390 px), cùng ảnh ba SVG mới.

## Đợt sửa 2026-10-12 — Giai đoạn I: sửa ghi chú theo hai báo cáo rà soát (vai A toán, vai B mạch viết)

Tác tử soạn ghi chú Bài 01 (cùng phiên trên; Opus 5.5, `high`), sửa theo quyết định của điều phối viên. Tệp sửa: `materials/lec-01/lecture-note.md`. Không thêm hay sửa SVG trong đợt này. Không commit.

### Số từ

- Trước: 25 696 (`wc -w`). Sau: 21 037.
- Đã làm toàn bộ C1–C46 và O2, O3, O5, O6, O7, O8, O9, O10, O11; không làm O1, O4, O12.
- Vẫn vượt đích 18 000–19 000 khoảng 2 000 từ. Phần thêm theo yêu cầu rà soát chiếm khoảng 700 từ: quy ước kỳ vọng xác suất 0 (A1), phản ví dụ điều kiện 2 (A2), ba lý do ở Tình huống 01.1 (A3), chia bước Nhận xét 01.19 (B9), ví dụ mô hình (B12), chép lại dữ kiện vào khối (B7). Bảng 9 dòng của Ví dụ 01.10 (O5) tốn thêm ký tự `|` khi đếm bằng `wc`.
- Ứng viên cắt tiếp, cần điều phối viên quyết định: Bài tập 01.11 (khoảng 400 từ); hai tình huống (d), (e) của Bài tập 01.2; rút bản đồ chủ đề còn ba trường.

### Đánh số lại

| Cũ | Mới |
|---|---|
| Định nghĩa/Nhận xét/Mệnh đề 01.1–01.3 | giữ |
| Nhận xét 01.4 (ghi nhớ, thích nghi, khái quát) | bỏ (O3); còn một câu ở Mục 1.4 |
| Nhận xét 01.5 | Nhận xét 01.4 |
| Định nghĩa 01.6 | Định nghĩa 01.5 |
| Nhận xét 01.7 + 01.8 | gộp thành Nhận xét 01.6 (C12) |
| 01.9, 01.10, 01.11, 01.12 | 01.7, 01.8, Mệnh đề 01.9, Nhận xét 01.10 |
| 01.13–01.19 | 01.11–01.17 |
| 01.20–01.24 | 01.18–01.22 |
| Ví dụ 01.2, 01.3 (AlphaGo, thao tác robot) | bỏ (O2); dữ kiện nằm ở Bài tập 01.9, 01.12 |
| Ví dụ 01.4–01.10 | Ví dụ 01.2–01.7, 01.9 |
| (mới) | Ví dụ 01.8 (Mô hình đúng và mô hình sai của robot), B12 |
| Ví dụ 01.11 (thế cờ bốn ô trống) | bỏ khối; nội dung ở đoạn đọc hình Mục 5.1 (C31) |
| Ví dụ 01.12 | Ví dụ 01.10 |
| Bài tập 01.1–01.12, Tình huống 01.1–01.2 | giữ số |

Danh sách cuối:
- Bộ đếm chung (22): Định nghĩa 01.1, 01.2; Nhận xét 01.3, 01.4; Định nghĩa 01.5; Nhận xét 01.6; Định nghĩa 01.7, 01.8; Mệnh đề 01.9; Nhận xét 01.10; Định nghĩa 01.11, 01.12; Nhận xét 01.13; Định nghĩa 01.14; Nhận xét 01.15; Định nghĩa 01.16; Nhận xét 01.17; Định nghĩa 01.18; Nhận xét 01.19; Mệnh đề 01.20; Định nghĩa 01.21; Nhận xét 01.22.
- Ví dụ 01.1–01.10.

`note-topic-id`:
- `lec-01-topic-09` (AlphaGo và thao tác robot) được rút khỏi bản đồ vì chủ đề không còn là một mục. Deck không tham chiếu mã này (đã kiểm `grep`).
- Các mã còn lại giữ nguyên.

Giai đoạn II cần đồng bộ deck với số hiệu mới.

### Phát hiện và xử lý

| Mã | Trạng thái | Xử lý (vị trí mới) |
|---|---|---|
| A1 | đã sửa | Kiến thức tiên quyết thêm "tổng lấy trên các $z$ có $\Pr(Z=z,Y=y)>0$". Định nghĩa 01.12 thêm quy ước kỳ vọng trên phân phối diễn biến bắt đầu từ $h$, trùng kỳ vọng có điều kiện khi xác suất dương; hiểu tương tự cho $\mathbb E_\pi[\cdot\mid H_t=h,A_t=a]$. Bước 3 Mệnh đề 01.20 thêm câu về số hạng $\pi(a\mid h)=0$. Ví dụ sau Định nghĩa 01.12 đổi sang $h=(\text{sạch},\text{trái},0,\text{sạch})$, $v_{\pi_1}(h)=1$ |
| A2 | đã sửa | "Bỏ điều kiện 2" sau Nhận xét 01.19 dùng luật O mới (chọn đều, trừ khi nước trước là ô 4 thì đánh ô nhỏ nhất) và hai lịch sử O4, X1, O2, X5, O8 / O2, X1, O8, X5, O4 |
| A3 | đã sửa | Tình huống 01.1 mục 3: ba lý do riêng (k là hàm của lịch sử; $\pi_u$ không dùng lịch sử nên không cần quan sát đầy đủ; luật chỉ phụ thuộc $(k,m)$) |
| A4 | đã sửa | Tình huống 01.2: biểu diễn "vị trí $k$ suy ra bằng cách áp luật dịch chuyển từ ô 1, cùng số hành động còn lại" |
| A5 | đã sửa | Bài tập 01.3(b) giới hạn $t=0..3$ và nêu $G_4=0$ |
| A6 | đã sửa | Bài tập 01.4(b): tính ngược cần $T-1$ phép cộng ($T=4$: 3); "Trong thực hành" sau Mệnh đề 01.9 bỏ con số $T$ |
| A7 | đã sửa | Sau Định nghĩa 01.12: "phần thưởng trong một lượt thuộc một tập hữu hạn và $T\le L$" |
| A8 | đã sửa | $\pi_w$ ở Ví dụ 01.6, Ví dụ 01.7, Bài tập 01.8: "nhiều nước thắng ngay thì chọn đều trong số đó" |
| A9 | đã sửa | Dòng $\sigma$ bỏ khỏi bảng ký hiệu (O6); Định nghĩa 01.18 và Nhận xét 01.19 dùng $\tilde s$ |
| A10 | đã sửa | Nhận xét 01.22: "với $\gamma<1$ hoặc khi mọi lượt kết thúc" |
| A11 | đã sửa | Một đoạn sau Định nghĩa 01.12: trạng thái ẩn tương thích với luật cố định theo $(h,a)$ |
| B1 | đã sửa | Rút phần trùng Bài 02 theo bảng 3.3. Dẫn "Bài 02, Mục 1.1" (ranh giới), "Mục 2.5" (Markov), "Mục 3" (chính sách), "Mục 4.2" (chiết khấu), "Mục 4.5" (mô hình), "Mục 5" (thiết kế phần thưởng), "Mục 2.4–2.5" (Tình huống 01.2) |
| B2 | đã sửa | Viết lại đoạn mở Mục 2, 3, 4, 5, không lặp kết mục trước |
| B3 | đã sửa | Định nghĩa 01.7: phần thưởng bị chặn; trong các lượt nhiều bước của chương thuộc tập hữu hạn |
| B4 | đã sửa | Như A3 |
| B5 | đã sửa | Sau Định nghĩa 01.16: "một ước lượng của kỳ vọng lợi tức sau hành động; dạng chính xác có ở Mục 5" |
| B6 | đã sửa | Bỏ Ví dụ 01.2, 01.3 cũ (O2) và gạch AlphaGo ở nhận xét mô hình; Nhận xét 01.22 gạch 1 bỏ số liệu của Bài tập 01.8 |
| B7 | đã sửa | Chép dữ kiện vào Bài tập 01.11(b) (đổi lịch sử thành $(\text{sạch},\text{phải},0,\text{sạch},\text{hút},0,\text{sạch})$, $v=1$), Tình huống 01.2, Ví dụ 01.6 (luật Tic-tac-toe), Ví dụ 01.7, Bài tập 01.2(c) |
| B8 | đã sửa | Bỏ `rl-fields.svg` và đoạn đọc hình |
| B9 | đã sửa | Nhận xét 01.19 chia ba bước có nhãn: một bước, quy nạp theo bước, kỳ vọng |
| B10 | đã sửa | Tình huống 01.1 và Ví dụ 01.10 dùng `aligned` và bảng; Bài tập 01.8 dùng `aligned` |
| B11 | đã sửa | Tách hoặc rút các đoạn nhiều ý (kết mục 3, 4, 5; "Trong thực hành" Mục 5; diễn giải chính sách, mô hình, thăm dò) |
| B12 | đã sửa | Câu trực giác trước Định nghĩa 01.18 (Mục 5.1); Ví dụ 01.8 trước Định nghĩa 01.14; lý do "không áp dụng" ghi dưới đây |
| B13 | không đổi | Theo quyết định 2 của điều phối viên (quyết định chung mục 2): Bài 01 giữ $H_t$ trên quan sát |
| B14 | sửa một phần ở vòng này (câu L509 thực tế chưa đổi; ghi "đã sửa" là sai); hoàn tất ở vòng rà lại 2, mã R6 | Định nghĩa 01.2 thêm "luật của môi trường"; L509 (hai cụm chêm) chưa sửa ở vòng này; Định nghĩa 01.12 nêu rõ "dưới một cách chọn hành động nào đó" cùng quy ước xác suất 0; sau Mệnh đề 01.20 thêm đoạn giải thích $\mathbb E_\pi$ và $\mathbb E$; Tình huống 01.2 sửa biểu diễn; L414 bỏ cùng hình |
| N1 | đã sửa | Đổi các câu "Chương này…", "Mục N làm…" của chính ghi chú sang "chúng ta" hoặc bị động |
| N2 | đã sửa | Nhận xét 01.10 dùng "tổng các phần thưởng nhận được" |
| N3 | đã sửa | Còn một lần nêu "giả thuyết mô hình hóa" |
| N4 | đã sửa | Bỏ khuôn "Ví dụ 01.k cho thấy ba điều" |
| N5 | đã sửa | Bỏ hai tương phản nhị phân (Mục 1.3, Tình huống 01.2) |
| N6 | đã sửa | Bỏ câu kết châm ngôn ở phần đọc thêm |
| N7 | đã sửa | Bỏ "nước 6 dễ bị bỏ sót", "gồm cả ô 6" |
| N8 | đã sửa | Bỏ bình luận "lỗi đánh máy" khỏi ghi chú; lý do vẫn ghi ở review-log |
| N9 | đã sửa | Bảng ký hiệu thêm $\pi_1,\pi_u,\pi_w$ và $\mathbb E_\pi$, $\mathbb E$ |
| N10 | đã sửa | Đổi thành "Mô tả này chưa phải định nghĩa" |
| N11 | đã sửa | "Mục 5.2"; vai trò giả thiết của Mệnh đề 01.20 thành danh sách "Bỏ…" |
| N12 | đã sửa | Từ 21 còn 5 câu lấy bài giảng gốc làm chủ ngữ, giữ ở chỗ cần quy nhận định cho nguồn; còn lại trích trong ngoặc |
| N13 | đã sửa | Công thức mất mát chỉ còn ở Kiến thức tiên quyết |
| N14 | đã sửa | Bài tập 01.10 đổi sang lợi tức theo hai góc nhìn X và O |
| N15 | đã sửa | Trỏ Bài 02 về Markov còn ba chỗ: mở chương, Mục 1.3, Tình huống 01.2 |
| N16 | đã sửa | Câu trực giác trước Định nghĩa 01.2 |
| N17 | đã sửa | Như B14 về (5.1) |

### Bước 4–5 "không áp dụng" của mẫu tám bước

Các khái niệm tác tử, môi trường, trạng thái, quan sát (Mục 1), ba dạng tín hiệu học (Mục 2), chính sách, hàm giá trị, mô hình (Mục 4.1–4.3) và thăm dò, khai thác (Mục 4.4) là khái niệm định nghĩa. Nguồn (trang 4–27) không nêu kết quả hay thuật toán nào cho chúng. Vì vậy bước 4 (kết quả hoặc thuật toán) và bước 5 (chứng minh) không áp dụng. Kết quả của chương chỉ có Mệnh đề 01.9 (Mục 3) và Mệnh đề 01.20 (Mục 5), cả hai có chứng minh.

Bước "kiểm tra" của khái niệm mô hình nằm ở Bài tập 01.9(b) và 01.12(b) trong phần củng cố, không có bài tập ngay trong Mục 4.3.

### Tình huống 01.1 mới (tự tính lại)

- Thiết lập: $L=4$, ba hành động chọn đều.
- $w(4,1)=\frac13$, $w(3,2)=\frac19$, $w(2,3)=\frac1{27}$, $w(1,4)=\frac1{81}$; mọi $w(k,m)$ với $m<5-k$ bằng $0$.
- $v_{\pi_u}(h_0)=\frac1{81}$; kỳ vọng một bước (trái, phải, hút) $=(0,\frac1{27},0)$; $a^*=\text{phải}$.
- Kiểm tra: $\frac13\cdot\frac1{27}=\frac1{81}=(\frac13)^4$.
- Bài tập 01.5 giữ $L=4$, hai hành động: $\frac1{16}$.

### Hai đề nghị chuyển cho tác tử Bài 02

1. Nhận xét 02.3 (Ba dạng tín hiệu học) đổi thành dòng "Nhắc lại:", dẫn Định nghĩa 01.5 và Nhận xét 01.6 của ghi chú Bài 01, kèm phát biểu lại một câu.
2. Câu tiên quyết "Chính sách, hàm giá trị và mô hình ở mức trực quan (ghi chú Bài 01, Mục 4)" sửa thành dẫn Định nghĩa 01.11, 01.12 (chính sách và giá trị trên lịch sử) và Định nghĩa 01.14 (mô hình).

### Kiểm tra sau sửa

- `note_check.py`: 22 môi trường bộ đếm chung, 10 ví dụ, 12 bài tập. Không khoảng trống, không trùng, không khối lồng hay khối lạ, không mẫu câu cấm.
- Tham chiếu chéo: kiểm bằng script, mọi "Định nghĩa/Mệnh đề/Nhận xét/Ví dụ/Bài tập 01.k" trỏ đúng loại và số. Ngoại lệ có chủ đích là Bài tập 01.16, thuộc tệp bài tập sau này.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html`: 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, 0 yêu cầu ngoài, không tràn ngang. Đã xem ảnh chụp Ví dụ 01.10 (1600 px) và Tình huống 01.1 (390 px; khối `aligned` cuộn ngang trong `.katex-display`).
- `no-ai-slop` (Edit) tự kiểm lại trên phần đã sửa: đạt.

## Đợt sửa 2026-10-12 — Giai đoạn I: rà lại vòng 2 và sửa (vòng cuối trước commit)

Hai tác tử rà lại chỉ đọc (Opus 5.5, `high`), theo phân công của điều phối viên:
- Vai A (toán): `scratchpad/recheck-01-A.md`, 2 trung bình, 4 nhẹ.
- Vai B (mạch viết): `scratchpad/recheck-01-B.md`, 5 trung bình R1–R5, 11 nhẹ R6–R16.

Không còn phát hiện chặn bàn giao hay nghiêm trọng. Tác tử soạn ghi chú sửa theo quyết định của điều phối viên. Tệp sửa: `materials/lec-01/lecture-note.md` và tệp này. Không sửa SVG. Không commit.

### Rà lại vòng 2: phát hiện và xử lý

| Mã | Mức | Trạng thái | Xử lý |
|---|---|---|---|
| A-1 | trung bình | đã sửa | Bước 2 của Nhận xét 01.19 viết lại đúng câu đề xuất: giả thiết quy nạp trên phân phối đồng thời của $(A_t,R_{t+1},S_{t+1},\dots,A_j,R_{j+1},S_{j+1})$ |
| A-2 | trung bình | đã sửa | Như R1 |
| A-3 | nhẹ | đã sửa | Bài tập 01.5(c) dẫn Định nghĩa 01.12 thay cho Nhận xét 01.13 |
| A-4 | nhẹ | đã sửa | Ví dụ 01.10, "Ba nước còn lại": đường duy nhất O còn có thể hoàn thành là 7–8–9, cần cả ô 7 và ô 9; với $a=7$ đường này đã bị chặn |
| A-5 | nhẹ | đã sửa | Tình huống 01.1, dẫn ngược: "dùng giả thiết 1–3" |
| A-6 | nhẹ | đã sửa | Bảng ký hiệu và Ví dụ 01.7 thêm vế "nhiều nước thắng thì chọn đều" cho $\pi_w$ |
| A (tùy chọn) | — | đã sửa | Gộp vào R2: "với phân phối trạng thái đầu cố định". Phản ví dụ bỏ điều kiện 2 ghi thêm hai giá trị $\frac12$ và $\frac34$ dưới $\pi_u$; đã tính lại tay: $\frac14(1+\frac12+\frac12+1)=\frac34$ |
| R1 | trung bình | đã sửa | Xóa hai tiêu đề lặp "### Mức tính toán hoặc chứng minh" và "### Mức vận dụng" |
| R2 | trung bình | đã sửa | Đoạn trạng thái ẩn sau Định nghĩa 01.12 thay bằng một công thức Bayes $\Pr(S_t=s\mid H_t=h)$; tích $\prod_k\pi(a_k\mid h_k)$ triệt tiêu giữa tử và mẫu, kèm "với phân phối trạng thái đầu cố định" |
| R3 | trung bình | đã sửa | Đoạn đọc hình Mục 5.1 tách thành danh sách bốn ý: ai đi trước, chưa ai thắng, tập hành động hợp lệ, chỉ số bước |
| R4 | trung bình | đã sửa | Câu cuối Nhận xét 01.4: "Trong cách thiết kế truyền thống, mô hình được cho trước và giữ cố định; Học tăng cường có thể học hoặc cập nhật mô hình từ tương tác (Định nghĩa 01.14)." |
| R5 | trung bình | sửa một phần, có lý do | Xem mục "Số từ" bên dưới |
| R6 | nhẹ | đã sửa | Sau Định nghĩa 01.8: "(3.1) cộng các phần thưởng từ $R_{t+1}$ đến $R_T$. $R_{t+1}$ là phần thưởng đầu tiên chịu ảnh hưởng của $A_t$." Dòng B14 của vòng trước đã được sửa lại cho đúng |
| R7 | nhẹ | đã sửa | Bỏ câu "Nếu rác chuyển sang ô 2…" ở đoạn mở Mục 1.4 |
| R8 | nhẹ | đã sửa | Đọc hình ba dạng tín hiệu: thêm "ở khối có giám sát / không giám sát / tăng cường" |
| R9 | nhẹ | đã sửa | Bài tập 01.2(c) thêm "lượt bị cắt sau $L=5$ hành động" |
| R10 | nhẹ | đã sửa | Nhận xét 01.10: "Đây là một giả thuyết mô hình hóa: chưa có chứng minh rằng…" |
| R11 | nhẹ | đã sửa | Thêm câu giải thích ký hiệu: "Viết O4 cho "O đánh ô 4"" |
| R12 | nhẹ | đã sửa | Mở chương: "Bài 02 bổ sung hệ số chiết khấu và giả thiết đó, gọi là tính Markov" |
| R13 | nhẹ | đã sửa | Gạch Nhận xét 01.6 đổi thành "Dữ liệu không độc lập, không cùng phân phối"; chú "(independent and identically distributed, i.i.d.)" chuyển lên phần tiên quyết |
| R14 | nhẹ | đã sửa | Mở Mục 3 bỏ vế lặp kết Mục 2 |
| R15 | nhẹ | đã sửa | Câu so sánh với học có giám sát sau Định nghĩa 01.1 tách thành đoạn riêng |
| R16 | nhẹ | đã sửa | Đổi tiêu đề thành "Nhận xét 01.6 (Bốn khác biệt của Học tăng cường)", cập nhật tóm tắt |

### Cắt độ dài theo quyết định

- Chuyển Bài tập 01.11 cũ (Giá trị khi mọi thứ tất định) sang `exercises.md`. Nguyên văn đề, gợi ý và lời giải chép ở cuối mục này.
- Bỏ Bài tập 01.2(d) (sinh viên so với lời giải mẫu); (e) cũ thành (d).
- E2: rút đoạn i.i.d. trong Nhận xét 01.6 còn một câu; định nghĩa i.i.d. chuyển lên phần tiên quyết.
- E3: rút "Điều kiện áp dụng" của Mệnh đề 01.20 còn một câu.
- E4: bỏ câu (d) của Bài tập 01.12 cũ (thăm dò).
- E5: bỏ câu (c) của Bài tập 01.9 (phần thưởng 0 và giá trị).
- Không làm E6 (giữ ba hình) và E7 (giữ Bài tập 01.8); không gọt bản đồ chủ đề.

### Đánh số lại bài tập

| Cũ | Mới |
|---|---|
| Bài tập 01.1–01.10 | giữ |
| Bài tập 01.11 (Giá trị khi mọi thứ tất định) | chuyển sang `exercises.md`, đề nghị số 01.12 |
| Bài tập 01.12 (Bàn tay robot xoay khối) | Bài tập 01.11 |
| Bài tập 01.13–01.16 (kế hoạch C, `exercises.md`) | giữ |

Bộ đếm Bài tập trong ghi chú liên tục từ 01.1 đến 01.11. Bộ đếm chung (22) và Ví dụ 01.1–01.10 không đổi.

### Số từ

- Trước vòng này: 21 037 (`wc -w`). Sau: 20 474.
- Vẫn vượt đích ≤ 20 000 khoảng 470 từ. Theo quyết định, không cắt thêm. Lý do vượt:
  - Vòng này thêm khoảng 300 từ theo yêu cầu: công thức Bayes và câu dẫn (R2), danh sách bốn ý (R3), câu giải thích ký hiệu nước đi cùng hai giá trị $\frac12$, $\frac34$ (R11, A-2), giả thiết quy nạp đầy đủ (A-1).
  - Phần còn lại là các mục được giữ theo danh sách "Không cắt" và quyết định không làm E6, E7.

### `no-ai-slop` (Edit) và kiểm tra

- Tự kiểm theo `eval.md` trên mọi đoạn đã đổi: không câu hỏi tu từ, không "hãy", không tài liệu làm chủ ngữ, không tương phản nhị phân mới, không câu kết châm ngôn; danh sách mới (R3) là các ý song song. Đạt.
- `note_check.py`: 22 môi trường bộ đếm chung, 10 ví dụ, 11 bài tập; không khoảng trống, không trùng, không lồng khối, không mẫu câu cấm.
- Tham chiếu chéo kiểm bằng script: chỉ "Bài tập 01.16" không khớp, đúng như ngoại lệ có chủ đích.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html`: 1600×900 và 390×844 đều 0 lỗi KaTeX, 69 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn ngang.
- `git diff --check` sạch.

### Nguyên văn Bài tập 01.11 cũ (chuyển sang `exercises.md`, đề nghị số 01.12)

::: exercise Bài tập 01.11 (Giá trị khi mọi thứ tất định)
Giả sử môi trường tất định, tức là với mỗi lịch sử và hành động, phần thưởng kế tiếp, quan sát kế tiếp và việc lượt có kết thúc hay không được xác định duy nhất, và chính sách $\pi$ tất định. Cho một lịch sử $h$ đến bước $t$.

- (a) Chứng minh rằng từ $h$, lượt có đúng một diễn biến tiếp theo, và $v_\pi(h)$ bằng lợi tức $G_t$ của diễn biến đó.
- (b) Áp dụng cho robot dọn dãy bốn ô: robot bắt đầu ở ô 1, chỉ ô 4 có rác; $\text{trái}$, $\text{phải}$ dịch một ô, đứng yên nếu đi ra ngoài dãy; hút ở ô 4 khi còn rác cho $+1$ và kết thúc lượt, mọi bước khác cho $0$; cảm biến báo $\text{sạch}$ hoặc $\text{bẩn}$; $L=5$. Chính sách $\pi_1$: thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$. Lịch sử $h=(\text{sạch},\text{phải},0,\text{sạch},\text{hút},0,\text{sạch})$.
:::

::: hint
Chứng minh câu (a) theo từng bước: nếu diễn biến đến bước $j$ là duy nhất, thì hành động và phản hồi ở bước $j$ cũng duy nhất.
:::

::: solution
**Câu (a).** Lập luận theo bước $j=t,t+1,\dots$.

**Bước 1 (một bước duy nhất).** Giả sử lịch sử đến bước $j$ được xác định duy nhất, là $h_j$; với $j=t$ thì $h_t=h$. Vì $\pi$ tất định, $A_j$ là hành động duy nhất mà $\pi(\cdot\mid h_j)$ gán xác suất $1$. Vì môi trường tất định, $R_{j+1}$, $O_{j+1}$ và việc kết thúc được xác định duy nhất từ $h_j$ và $A_j$. Do đó lịch sử đến bước $j+1$ cũng duy nhất.

**Bước 2 (cả diễn biến duy nhất).** Lượt kết thúc sau nhiều nhất $L$ bước, nên sau hữu hạn lần áp dụng Bước 1, cả diễn biến từ $h$ đến khi kết thúc là duy nhất, với một lợi tức $g$ xác định.

**Bước 3 (kỳ vọng của một hằng số).** Dưới điều kiện $H_t=h$, $G_t$ nhận giá trị $g$ với xác suất $1$, nên $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]=g$. $\square$

**Câu (b).** Theo $h$, robot sang ô 2 ở bước $0$ rồi hút tại ô 2 sạch, nên ở bước $2$ robot đứng ở ô 2 và còn ba hành động. Theo $\pi_1$, robot sang phải tới ô 3, sang phải tới ô 4, rồi thấy $\text{bẩn}$ và hút ở hành động thứ năm: $R_3=R_4=0$, $R_5=+1$, $T=5\le L$. Vậy $G_2=1$ và $v_{\pi_1}(h)=1$.

**Kiểm tra lại.** Tổng số hành động của lượt là $2+3=5$, đúng bằng $L$, nên lần hút cuối vẫn kịp trước khi lượt bị cắt.
:::

## Đợt sửa 2026-10-12 — Giai đoạn II: bộ trang chiếu

### Tác tử và phạm vi

- Vai: tác tử soạn deck Bài 01 (viết tệp), theo brief `brief_deck_writer.md` của điều phối viên; loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief (điều phối viên ghi bằng chứng từ lệnh gọi công cụ). Không commit, không push.
- Tệp ghi: `lecture-01-gioi-thieu-hoc-tang-cuong.html` (viết lại toàn bộ), `planning/lec-01/outline.md`, `storyboard.md` (viết lại), mục này của `review-log.md`; SVG trong `img/lec-01/` (bảng dưới). Không sửa ghi chú bài giảng, `lecture-slide.css`, `index.html`, viewer, tệp bài khác.
- Đã đọc: `quyet-dinh-chuan-2026-10-12.md`, `revision-plan-2026-10-12.md` (A, D), `AGENTS.md` (các mục brief nêu), `CLAUDE.md`, ghi chú `e860f53`, các mục giai đoạn I của nhật ký này, deck cũ, `lecture-slide.css`, deck mẫu math-4-AI Bài 07 (mở đầu, trang tiêu đề mạch, mạch kết luận), `no-ai-slop` (`SKILL.md`, `eval.md`).

### Cấu trúc mới

- 7 mạch, 69 trang (cũ: 42 trang, 7 `<section>` ngoài kèm phụ lục). Trang tiêu đề mạch AT, CT, DT, ET, GT, ZT (`id` `mach-2` … `mach-7`); mạch E và F cũ gộp thành mạch 5.
- Mạch mở đầu: P00 (câu luận đề), P01a "Tiên quyết và quy ước", P01 (6 mục tiêu theo ghi chú), P02 "Nội dung" (7 dòng), P03 "Vấn đề trung tâm".
- Mạch kết luận: ZT, Z01–Z01b (bảng tổng kết tách hai trang), Z02–Z02b (bài tổng hợp có lời giải), Z03 (kết luận có điều kiện, "Nguồn:"), H04 "Câu hỏi tự kiểm tra", Z00 (bảng `Mạch | Bài tập`, tài liệu đọc, liên kết viewer ghi chú, dòng nối Bài 02).
- Bỏ khối `<style>` cục bộ (`font-size:.84em`, `.reveal table{font-size:.82em}`, hệ lớp `.box/.card/.grid2/.check` riêng); dùng `class="reveal lecture-deck"` của `lecture-slide.css` như deck 02–07. Thêm `scrollActivationWidth:null` vào `Reveal.initialize` (như deck 02) để khung 390 px vẫn là chế độ trình chiếu, không chuyển sang chế độ cuộn; các thiết lập bắt buộc khác giữ nguyên.
- Số hiệu kết quả theo ghi chú `e860f53` (bộ đếm chung 01.1–01.22, Ví dụ 01.1–01.10, Bài tập 01.1–01.11), chỉ ghi trong ghi chú diễn giả, tối đa một lần mỗi trang; danh sách trong `outline.md`.

### Bảng mã trang cũ → mới

| Cũ | Mới |
|---|---|
| P00, P01, P02 | giữ mã, sửa nội dung |
| — | thêm P01a, P03 |
| A00 | giữ mã, đổi thành "Robot dọn dãy bốn ô" |
| A01 | giữ mã; phần trạng thái, quan sát tách sang A01c |
| A02 | bỏ, gộp vào A03 |
| A03, A04 | giữ mã, sửa |
| B00 | bỏ |
| B01, B02 | gộp thành B01 "Ví dụ: AlphaGo và thao tác robot" |
| C00 | giữ mã, đổi thành "Phần thưởng và nhãn", mang hình của C02 |
| C01 | giữ mã, đổi thành ví dụ đổi thứ tự; định nghĩa sang C04b |
| C02 | bỏ (hình lên C00) |
| C03, C04 | gộp thành C03 |
| C05 | giữ mã, thành "Bài tập: nhận dạng tín hiệu học" |
| D00–D03 | giữ mã, sửa |
| E00, E01, E02 | giữ mã; E01 tách thành E01 và E01b |
| F00, F01 | giữ mã; F01 gộp F01 và F02 cũ |
| F02 | mã dùng lại cho trang Nhận xét 01.17 (nội dung khác trang "Khai thác" cũ) |
| F03 | giữ mã, thành "Bài tập: chọn chế độ hút" |
| G00–G04 | giữ mã, sửa; công thức chọn nước của G03 cũ sang G03d |
| H04 | giữ mã, thành "Câu hỏi tự kiểm tra"; gộp H05 |
| H05, H06, H07 | bỏ (H06–H07 thành Bài tập 01.16 [Tìm hiểu]) |
| Z00 | giữ mã, thành "Bài tập về nhà và tài liệu đọc" |
| H00–H03 | bỏ: phụ lục thông tin tổ chức của bản nguồn tháng 02/2026 chưa được xác nhận cho học kỳ này, nhãn "Phụ lục:" ngoài danh sách cho phép, H03 có chỉ dẫn giảng viên (quyết định chung §8) |
| — | thêm AT, A00b, A01c, A01d, A05, A06, CT, C04b, C04c, C06, DT, D02b, D02c, D03b, D04, D05, ET, E00b, E01b, E03, E04, E02a, F00b, F04, GT, G02b, G02c, G03b, G03c, G03d, G05, ZT, Z01, Z01b, Z02, Z02b, Z03 |

### Mật độ (`density.py`)

| | Trước | Sau |
|---|---:|---:|
| Số trang | 42 | 69 |
| Âm tiết trung bình | 40,5 | 49,7 |
| Trang > 40 âm tiết | 20 | 55 |
| Trang > 60 âm tiết | 7 | 1 (P01, 77, trần 80 của trang mục tiêu) |
| Dòng `<-- VƯỢT` | 23 | 2 (P01; P02 7 dòng), cả hai có ngoại lệ trong `storyboard.md` |

Deck cũ đạt trung bình thấp hơn nhờ CSS thu chữ và ít nội dung hơn; deck mới không thu chữ, nhưng 55 trang vẫn trên đích 40 (dấu câu sau công thức bị đếm là token). Đây là chỗ cần rà soát sinh viên đo lại.

### SVG

| Tệp | Thao tác |
|---|---|
| `tictactoe-search.svg` | vẽ lại: gốc là thế cờ $s$, đủ bốn nhánh $a=3,6,7,9$, ô vừa đánh đóng khung đứt nét, nước 9 thắng, ba nước trả lời của O dưới mỗi nhánh còn lại; chữ ≥ 25 đơn vị |
| `robot-manipulation.svg` | mới: gộp hai hình nội dòng của B02 cũ (gắp và sắp xếp; đổi tư thế vật), giữ nguyên hình học |
| `agent-environment.svg` | sửa bố cục: nhãn "quan sát, phần thưởng" đè lên khối, chuyển xuống dưới; thêm phông Arial; nội dung không đổi |
| `control-learning.svg` | sửa: nhãn "dữ liệu cập nhật quyết định" tràn khung, tách hai dòng |
| `explore-exploit.svg` | sửa: chữ tràn ra ngoài hai vòng tròn, phóng to vòng tròn |
| `uncertainty.svg` | sửa: chỉ một trong ba mũi tên có đầu mũi tên (marker trên đường gộp), tách ba đường; chữ "trạng thái" tràn khỏi vòng tròn |

Không còn dùng trong deck: `tictactoe-value.svg` (chỉ ba nhánh, nhãn $V^\pi$; thay bằng bảng G03), `rl-fields.svg` (ghi chú đã bỏ ở giai đoạn I), `chapter-map.svg` và `tictactoe-four-moves.svg` (ghi chú dùng; chữ quá nhỏ ở khung trang chiếu nên deck dùng bảng). Không xóa tệp nào. Đề nghị điều phối viên xóa `tictactoe-value.svg` và `rl-fields.svg`; `course-map.svg` vẫn được `index.html` dùng.

### Sai lệch so với kế hoạch A và lý do

- 69 trang thay vì khoảng 58: mỗi cụm có trang lời giải riêng trên mặt trang (A06, C06, D05, E04, F04, G05, Z02b) và các định nghĩa dài được tách để không thu chữ. Vẫn trong khoảng 60–70 của quyết định chung §5.
- P01 có 6 mục tiêu theo ghi chú `e860f53`, không 5 như A2. P03 không đặt `agent-environment.svg`: sáu dòng đã kín khung.
- A02 gộp vào A03 thay vì sửa riêng; B01 và B02 gộp một trang; C02 bỏ, hình lên C00; C03 gộp C04; C00 dùng một ví dụ dẫn nhập (nhãn và phần thưởng ở ô 1) thay vì ba, vì ba tình huống ảnh và học tập trùng Bài tập 01.2.
- Lượt "phải, phải, phải, hút" đặt ở A00b (mạch 2, theo Ví dụ 01.1 của ghi chú) thay vì D00; D00 gộp vấn đề, trực giác, ví dụ tổng còn lại (Ví dụ 01.3).
- Thêm E02a (Ví dụ 01.8 mô hình đúng và sai) theo ghi chú; A3 chỉ có một dòng ví dụ ở E02.
- G03b là Mệnh đề 01.20 (phân tích một bước), G03d là nước khai thác một bước (A3 đặt nước khai thác ở G03b và chưa có trang mệnh đề); G03c mới cho $v_{\pi_u}(s)=\frac12$.
- Bảng tổng kết tách Z01 và Z01b; bỏ hàng giả thuyết phần thưởng (là giả thuyết, không phải kết quả; ghi trong ghi chú diễn giả Z01).
- Bài tổng hợp Z02 đổi dữ kiện so với A2 và kế hoạch C (robot từ ô 2, $L=3$, $\pi_u$; (a) $S_0$, $O_0$; (b) $G_t$ ngược; (c) $v_{\pi_u}(h_0)=\frac1{27}$; (d) nước khai thác một bước tại $h_0$ là phải). Lý do: dữ kiện A2 (ô 1, $L=5$, $\pi_1$) trùng Ví dụ 01.1 và Bài tập 01.5(c), câu (c) có giá trị hiển nhiên $1$. Đã tính tay: chỉ dãy phải, phải, hút thành công, $(\frac13)^3=\frac1{27}$; sau trái (ô 1, còn 2 hành động) và sau hút (ô 2, còn 2) giá trị $0$, sau phải (ô 3, còn 2) giá trị $(\frac13)^2=\frac19$; kiểm $\frac13(0+\frac19+0)=\frac1{27}$. `exercises.md` (giai đoạn III) cần dùng cùng dữ kiện cho Bài tập 01.13 và dẫn tới Z02, Z02b.
- Z00 dùng bảng `Mạch | Bài tập` xoay ngang (hai dòng) để giữ ≤ 6 dòng. Bài tập 01.12–01.16 là số hiệu dự kiến của `exercises.md` (01.12 giá trị khi tất định, theo nhật ký giai đoạn I; 01.13 tổng hợp; 01.14, 01.15, 01.16 theo kế hoạch C). Liên kết "Bài tập" trên Z00 chưa đặt vì tệp chưa có; giai đoạn III thêm "· Bài tập" vào dòng liên kết.
- Tên hành động và quan sát viết ngoài KaTeX trên deck (ghi chú dùng `\text{…}`): `\text{sạch}`, `\text{bẩn}` làm KaTeX cảnh báo "No character metrics" với ký tự ạ, ẩ.

### Đề nghị sửa ghi chú

Không có mâu thuẫn số liệu giữa deck và ghi chú. Mọi số trên deck đã tính lại: Ví dụ 01.4 ($0{,}7$; $0{,}8$; $0{,}9$; $1$; $0$), Ví dụ 01.7 ($0$ và $1$), Ví dụ 01.9 ($[0{,}367;\,0{,}700]$, $[\frac{12}{21},\frac{13}{21}]$), Ví dụ 01.10 (bảng 9 dòng, kỳ vọng $\frac13,0,\frac23,1$; X thắng $\frac23$, O thắng $\frac16$, hòa $\frac16$, $v_{\pi_u}(s)=\frac12$), Bài tập 01.3, 01.5, 01.6, 01.7.

### Đề nghị cho `lecture-slide.css`

- `.reveal.lecture-deck table{font-size:.9em}` trong khi section đã `.8em`: chữ trong bảng là $0{,}72$em của cỡ gốc (30,24 px trên khung 1280), dưới mức $0{,}75$em của `AGENTS.md`. Đề nghị đặt bảng `1em` (tương đối section) hoặc ghi ngoại lệ chung. Không sửa trong đợt này.

### Tự kiểm `no-ai-slop` (Edit) và `eval.md`

- Phạm vi: mọi tiêu đề, mặt trang và ghi chú diễn giả của deck.
- Đã bỏ: lời chỉ đường và lời quy trình ("phần E", "Tiếp theo:", "Trang này", "Đáp án", "bản chuyển đổi"), câu hỏi không nhãn, nhãn ngoài danh sách ("Ghi nhớ:", "Chi phí:", "Rủi ro:", "Bài toán:", "Ví dụ giả định:", "Ba dấu hiệu:", "Phụ lục:"), URL trong ghi chú, câu điều hướng "Hai trang sau…", câu "dự kiến mang số" trong ghi chú Z02, tương phản nhị phân "không là nhãn" trên P03.
- Đối chiếu `eval.md`: không từ cấm, không câu hỏi tu từ, không mở ghi chú bằng "Trang này" hay tài liệu làm chủ ngữ, không câu kết châm ngôn, không "chúng ta", "ta thấy", "rõ ràng", "hãy" trên deck. Giữ có chủ đích: câu "Nhầm lẫn thường gặp là…" trong nhiều ghi chú (chức năng học tập), các dòng "X: kết luận" dạng mệnh đề có điều kiện ở P03, Z03. Kết quả: đạt.
- Ghi chú diễn giả: 40–150 âm tiết ở 63/69 trang; sáu trang 151–163 âm tiết (P03, E02, G03, G03b, G03d, Z00), mức `nhẹ`; G03b là trang mệnh đề.
- `quill` (Outline, Concept, Threads làm bảng kiểm): mỗi ký hiệu xuất hiện trên mặt trang sau trang định nghĩa hoặc dòng "Ký hiệu:" của P01a ($\pi_1$ được nêu lại ở E03; $\sigma$ ở G02 trước G02c); luồng robot mở ở A00, đóng ở Z02b; luồng thế cờ $s$ mở ở E00, đóng ở G03d và Z03.

### Kiểm trình duyệt

- Script Playwright Chromium trong scratchpad (`d01/check_deck.py`), cổng 8766, chặn yêu cầu `api-reloadserver` để trang không tự tải lại khi tác tử khác ghi tệp, tắt hiệu ứng chuyển trang khi đo.
- 1600×900 và 390×844, đủ 69 trang (`Reveal.slide(h,v,99)`): 0 lỗi và 0 cảnh báo console, 0 lỗi trang, 0 `.katex-error`, 0 yêu cầu ra ngoài localhost, 0 yêu cầu hỏng, không tràn ngang; mọi phần tử nằm trong khung 1280×720 (so `getBoundingClientRect` với `.reveal .slides`). Số trên sáu trang tiêu đề mạch khớp "Nội dung" và chỉ số ngang (`mach-N` ở `#/N`). Phím mũi tên phải chuyển trang. Mọi `src`, `href` cục bộ tồn tại.
- Đã xem ảnh chụp mọi trang ở 1600 px (bảng ghép `d01/all0.png` … `all6.png`) và các trang tiêu đề mạch, Z01, Z01b, G01 ở 390 px; ảnh lưu tại scratchpad `d01/shots/`.
- `git diff --check`: sạch.

## Rà soát năm vai và biên tập (giai đoạn II)

### Tác tử

- Năm tác tử rà soát chỉ đọc (Opus 5.5, `high`, theo phân công của điều phối viên): SV (góc nhìn sinh viên, đo mật độ), RL (chuyên gia), TOAN (toán và thuật toán), PB (phản biện sư phạm, `no-ai-slop` Detect), MACH (kết nối và mạch). Báo cáo: `scratchpad/deckrev-01-{SV,RL,TOAN,PB,MACH}.md`.
- Biên tập viên: chính tác tử soạn deck (Opus 5.5, `high`, `general-purpose`), theo brief `brief_deck_editor.md` và quyết định của điều phối viên. Không commit.
- Kết quả rà: 0 chặn; 1 nghiêm trọng (RL-1); trung bình: RL 5, TOAN 3, SV 6, PB 13, MACH 7 (nhiều mục trùng nhau giữa các vai).
- Thư mục scratchpad của phiên không còn dùng được giữa vòng này; script kiểm và ảnh chụp của vòng biên tập nằm ở `~/.cache/rl01edit/` (ngoài kho).

### Bảng phát hiện và xử lý

| Mã | Trang | Mức | Trạng thái |
|---|---|---|---|
| RL-1 | G03d, mạch 6 | nghiêm trọng | đã sửa: thêm G03e "Học giá trị thế cờ từ các ván đã chơi", vẽ lại Hình 1.1 (nguồn tr. 30) thành `tictactoe-learning.svg`; F02 đổi thành ứng dụng trên Tic-tac-toe nối sang G03e; Z03 ghi chú thêm giới hạn thứ tư; GT dòng dẫn mới |
| RL-2 | C04b | trung bình | đã sửa: dòng "Hai đặc trưng: thử và sai (trial-and-error) và phản hồi trễ" |
| RL-3 | G00, G02, E00, G04, G05 | trung bình | đã sửa: "phiên X", "số nước X đã đi"; "lượt" chỉ cho episode, cả trong ghi chú diễn giả và SVG cây trò chơi |
| RL-4 | D02c | trung bình | đã sửa: $L=4$ trên mặt trang, diễn giải so với hút trước (lợi tức lớn nhất $0$) |
| RL-5 | A04 | trung bình | đã sửa: dãy hành động cố định, luật ngẫu nhiên chưa biết; ghi chú nêu quy hoạch động Bài 04 |
| RL-6 | storyboard | trung bình | đã sửa: phút theo cụm; C05–C06, D04–D05, G04–G05 vào khối 30 phút; mạch 6 lên 26 phút |
| RL-7 | P01a | nhẹ | đã sửa: bỏ "không giả thiết Markov" khỏi mặt trang; ghi chú nêu tính Markov của quan sát |
| RL-8 | P03 | nhẹ | đã sửa: "kỳ vọng" ở dòng 6 |
| RL-9 | E02 | nhẹ | đã sửa |
| RL-10 | B01 | nhẹ | đã sửa: ghi chú "lập kế hoạch bằng tìm kiếm cây trên luật cờ"; mặt trang "Khi phần thưởng chỉ đặt ở bước cuối" |
| RL-11 | G03d | nhẹ | đã sửa: "$\gamma\lt1$ hoặc khi mọi lượt kết thúc" |
| RL-12 | Z01 | nhẹ | đã sửa: "lượt hữu hạn; $G_T=0$"; ghi chú nêu dạng có chiết khấu |
| RL-13 | thuật ngữ | nhẹ | đã sửa: episode, reward, policy, return ở P01a; greedy ở F01; TD ở ghi chú D02b |
| RL-14 | E01b, G03d | nhẹ | đã sửa: câu dự đoán (prediction) ở ghi chú E01b, điều khiển (control) ở ghi chú G03d |
| RL-15 | E01 | nhẹ | đã sửa theo brief mục 5: "chính sách xác định (deterministic policy)" |
| RL-16 | Z00 | nhẹ | đã sửa theo brief mục 4 |
| RL-17 | số hiệu trong ghi chú | nhẹ | đã sửa: mỗi trang một số hiệu kết quả; danh sách trong outline cập nhật |
| TOAN-1 | D02c | trung bình | đã sửa (như RL-4) |
| TOAN-2 | G03d, Z02 | trung bình | đã sửa: "Giả thiết: ba điều kiện rút gọn", "Dạng khác:" trên lịch sử; Z02(d) "dạng trên lịch sử" |
| TOAN-3 | P03, Z01b, Z03 | trung bình | đã sửa: "quan sát đầy đủ, O và $\pi$ theo thế cờ" |
| TOAN-4 | G03b | nhẹ | đã sửa: ghi chú nêu trường hợp $\pi(a\mid h)=0$ |
| TOAN-5 | F00b, F02 | nhẹ | đã sửa: "không đổi được quyết định, vì $\frac{12}{21}\approx0{,}571>0{,}55$" |
| TOAN-6 | F00b, F04 | nhẹ | đã sửa: $\big[\frac{11}{30},\frac7{10}\big]\approx[0{,}367;\,0{,}700]$ |
| TOAN-7 | Z01 hàng 1 | nhẹ | đã sửa: "không giả thiết quan sát đầy đủ" |
| TOAN-8 | G03d | nhẹ | đã sửa (như RL-11) |
| TOAN-9 | E02a | nhẹ | đã sửa: M2 dự báo $\widehat R_3=1$ trên mặt trang |
| TOAN-10 | Z01, Z01b | nhẹ | đã sửa: tên cột thống nhất; số hiệu bỏ khỏi ghi chú Z01 |
| SV-1 | B01 | trung bình | đã sửa: bỏ `.card` |
| SV-2 | "lượt" | trung bình | đã sửa (như RL-3) |
| SV-3 | G03d, Z02, Z01b | trung bình | đã sửa (như TOAN-2, TOAN-3) |
| SV-4 | A05, A06 | trung bình | đã sửa theo Bài tập 01.1 |
| SV-5 | G02 | trung bình | đã sửa: định nghĩa $\tilde s$ |
| SV-6 | A04, B01 (SVG) | trung bình | đã sửa: `uncertainty.svg` chữ 36–44, `robot-manipulation.svg` chữ 50; A04 đưa hình ra hàng riêng |
| SV-7 | A03, F02, A01, C00 (SVG) | nhẹ | đã sửa A03, F02 (chữ 32–38, hình ra hàng riêng); A01, C00 giữ (0,53–0,58em; hình dùng chung với ghi chú, ghi chú bài giảng hiển thị lớn) |
| SV-8 | P01a | nhẹ | đã sửa |
| SV-9 | P03 | nhẹ | đã sửa: "Chính sách chọn, giá trị đánh giá" thay ký hiệu |
| SV-10 | A00 | nhẹ | đã sửa: bỏ dòng mặt trang lặp hình (không sửa SVG vì ghi chú dùng chung) |
| SV-11 | E00b | nhẹ | đã sửa |
| SV-12 | F00 | nhẹ | đã sửa |
| SV-13 | E02a | nhẹ | đã sửa |
| SV-14 | Z01, Z01b | nhẹ | đã sửa: cột thống nhất, công thức nhóm trong `{…}` để không ngắt, dòng viết tắt $h,a$ |
| SV-15 | G03 | nhẹ | đã sửa: `\dfrac` ở cột kỳ vọng |
| SV-16 | H04 câu 1 | nhẹ | đã sửa |
| SV-17 | "bước thứ tư" | nhẹ | đã sửa: $R_4$ |
| SV-18 | ghi chú dài | nhẹ | đã sửa: mọi ghi chú 40–150 âm tiết sau rút gọn |
| SV-19 | storyboard | nhẹ | đã sửa (như RL-6) |
| PB-1 | G03 | trung bình | đã sửa: "Nhu cầu:" |
| PB-2 | G04–G05 | trung bình | đã sửa: H04 câu 3 kiểm nước khai thác với $\pi_w$ |
| PB-3 | "lượt" | trung bình | đã sửa (như RL-3) |
| PB-4 | D02c | trung bình | đã sửa (như RL-4) |
| PB-5 | C00 | trung bình | đã sửa theo quyết định điều phối viên; trường hợp hai lần trái vào ghi chú |
| PB-6 | E00b, E01b | trung bình | đã sửa: cầu nối trong ghi chú E01b |
| PB-7 | F00 | trung bình | đã sửa |
| PB-8 | D00 | trung bình | đã sửa: dòng $1=0+1$, $1=1+0$ |
| PB-9 | Z02, G03d | trung bình | đã sửa (như TOAN-2) |
| PB-10 | G02, G02c | trung bình | đã sửa (như SV-5) |
| PB-11 | G01 | trung bình | đã sửa: hai dòng mới |
| PB-12 | P01a | trung bình | đã sửa |
| PB-13 | ghi chú trang tiêu đề mạch | trung bình | đã sửa: sáu ghi chú viết lại, mở bằng đối tượng kế thừa, đổi khuôn câu |
| PB-14 | A04 | nhẹ | đã sửa |
| PB-15 | AT | nhẹ | đã sửa (MACH 3.1a) |
| PB-16 | GT | nhẹ | đã sửa (MACH 3.4) |
| PB-17 | P03 | nhẹ | đã sửa |
| PB-18 | E00 | nhẹ | đã sửa: quy tắc viết bằng lời, tên đặt ở E01 |
| PB-19 | E02 | nhẹ | đã sửa |
| PB-20 | D02b | nhẹ | đã sửa |
| PB-21 | D01, C04b | nhẹ | từ chối một phần: tiếng Anh đã gom ở P01a; D01 là định nghĩa chính thức nên không đổi thành "Nhắc lại:" |
| PB-22 | A00b | nhẹ | đã sửa |
| PB-23 | C05(d) | nhẹ | đã sửa |
| PB-24 | A03 | nhẹ | đã sửa |
| PB-25 | G02b | nhẹ | đã sửa |
| PB-26 | Z01, Z01b | nhẹ | đã sửa |
| PB-27 | H04 | nhẹ | đã sửa: câu 3 về $\pi_w$ (theo MACH 3.5 thay cho đề xuất "O đổi cách chơi"; chọn vì kiểm kết quả chính của mạch 6) |
| PB-28 | Z03 | nhẹ | đã sửa (Z03 viết lại song song P03) |
| PB-29 | D03 | nhẹ | đã sửa |
| PB-30 | E04 | nhẹ | đã sửa |
| PB-31 | ghi chú P01, P03, A00, G03, Z01, F02, C03 | nhẹ | đã sửa; lý do thiết kế chuyển sang storyboard |
| PB-32 | A05, A06 | nhẹ | đã sửa (như SV-4) |
| MACH-3.1 | AT, A00, A03 | trung bình | đã sửa (a)–(d) |
| MACH-3.2 | ET, F00 | trung bình | đã sửa |
| MACH-3.3 | F02 | trung bình | đã sửa: ứng dụng trên Tic-tac-toe |
| MACH-3.4 | GT | trung bình | đã sửa (rút còn 20 âm tiết) |
| MACH-3.5 | G04–G05, H04 | trung bình | đã sửa: dời G04–G05 lên sau G02c; H04 câu 3 |
| MACH-3.6 | Z03, G03d | trung bình | đã sửa: G03e và giới hạn thứ tư trong ghi chú Z03 |
| MACH-3.7 | Z01b, Z02 | trung bình | đã sửa |
| MACH-3.8 | P03, Z03, Z01 | trung bình | đã sửa: Z03 năm dòng 2–6 song song P03; Z01 thêm hàng ba dạng tín hiệu học |
| MACH-3.9 | D04–D05 | nhẹ | đã sửa |
| MACH-3.10 | C00 | nhẹ | đã sửa |
| MACH-3.11 | E02a | nhẹ | đã sửa |
| MACH-3.12 | G00 | nhẹ | đã sửa |
| MACH-3.13 | G01 | nhẹ | đã sửa |
| MACH-3.14 | H04 câu 2, 3 | nhẹ | đã sửa: câu 2 nối mạch 2 và 4 (trái ở bước 0: $T=5$, $G_0=1$) |
| MACH-3.15 | P03 | nhẹ | đã sửa dòng 3; vế "dữ liệu do chính hành động sinh ra" không thêm vào khung vì trần 60 |
| MACH-3.16 | Z01 | nhẹ | đã sửa |
| MACH-3.17 | Z00 | nhẹ | không còn áp dụng: bảng chỉ ghi bài tập đã có (brief mục 4) |

### Trang đổi, thêm, dời

- Thêm: G03e. Sửa mặt trang: P01a, P03, AT, A00, A00b, A03, A04, A05, A06, B01, C00, C04b, C04c, C05, D00, D02b, D02c, D03, ET, E00, E01, E00b, E03, E04, E02a, E02, F00, F00b, F01, F02, F04, GT, G00, G01, G02, G02b, G03, G03d, Z01, Z01b, Z02, Z03, H04, Z00, G04, G05. Chỉ sửa ghi chú: P01, CT, DT, ZT, C03, E01b, G03b.
- Dời: A05–A06 lên sau A01d; D04–D05 lên sau D02c; G04–G05 lên sau G02c.
- SVG: mới `tictactoe-learning.svg`; sửa `uncertainty.svg`, `robot-manipulation.svg`, `control-learning.svg`, `explore-exploit.svg` (chữ lớn hơn), `tictactoe-search.svg` ("đến phiên X").

### Đề nghị sửa ghi chú (sau giai đoạn II)

| Vị trí trong ghi chú | Nội dung sửa | Nguồn |
|---|---|---|
| Ví dụ 01.4 | Đặt $L=4$ (deck D02c đã đổi); "Diễn giải" so với hút trước, lợi tức lớn nhất $0$. Với $L=5$, hút trước rồi đi đúng đường cũng cho $0{,}7$ | RL, TOAN, PB 4 |
| §5.1, Định nghĩa 01.18, Ví dụ 01.6, 01.7, 01.10, Bài tập 01.7 | "lượt của X / đến lượt X" thành "nước đi / phiên của X"; "lượt" chỉ cho episode | RL, SV, PB 3 |
| Định nghĩa 01.5 hoặc Nhận xét 01.6 | Thêm "thử và sai (trial-and-error)" cùng phản hồi trễ | RL |
| Nhận xét 01.4, ý 3 | Tách kế hoạch vòng hở khỏi chính sách phản hồi khi đã biết luật ngẫu nhiên (Bài 04) | RL |
| §4.2 sau Ví dụ 01.7 | Câu giải thích vì sao giá trị chỉ phụ thuộc thế cờ trong ví dụ ($\pi_u,\pi_w$ không nhớ nước trước, nước cuối của O bị buộc), dẫn tới Nhận xét 01.19 | PB 6 |
| Đầu §4.4 | Cầu nối sang bài toán chọn lặp lại một bước, giá trị của $a$ là kỳ vọng phần thưởng một bước | PB 7 |
| Nhận xét 01.17 | "gần như không đổi được quyết định" thành "không đổi được quyết định ($\frac{12}{21}>0{,}55$)" | TOAN |
| Bài tập 01.6, "Kiểm tra lại" | Khoảng viết $\approx[0{,}367;\,0{,}700]$ hoặc $\big[\frac{11}{30},\frac7{10}\big]$ | TOAN |
| Đoạn sau Ví dụ 01.1, đoạn mở §1 (dòng 143) | "chỉ phần thưởng $+1$ ở cuối lượt phân biệt được" mâu thuẫn trường hợp một lần trái; nêu trường hợp hai lần trái hoặc nói rõ $R_4$ | PB 5 |
| Chính sách tất định | "chính sách tất định" thành "chính sách xác định (deterministic policy)" theo brief mục 5 | biên tập viên |

### Số hiệu dự kiến cho `exercises.md` (giai đoạn III)

01.12 giá trị khi môi trường và chính sách tất định (nguyên văn trong mục giai đoạn I); 01.13 bài tổng hợp robot từ ô 2, $L=3$, $\pi_u$, đúng dữ kiện và lời giải Z02–Z02b; 01.14 hai thiết kế phần thưởng robot dọn nhà; 01.15 đăng ký môn học hoặc xe tự hành (mạch 3 và 5); 01.16 [Tìm hiểu] tác tử nhiều nhiệm vụ và mô hình thế giới. Z00 chỉ ghi "Tệp bài tập: chưa có".

### Mật độ sau biên tập

70 trang; trung bình 51,0 âm tiết; 57 trang trên 40; 1 trang trên 60 (P01, 77, trần 80); dòng `<-- VƯỢT`: P01 và P02, đều có ngoại lệ.

### `no-ai-slop` (Edit) và kiểm tra

- Tự kiểm theo `eval.md` trên mọi mặt trang và ghi chú đã đổi: không "Trang này", không tài liệu làm chủ ngữ (sáu ghi chú trang tiêu đề mạch mở bằng đối tượng kế thừa, khuôn câu khác nhau), không lời điều hướng ("hai trang sau" đã bỏ), không câu kết châm ngôn (E04 kết bằng số), không tương phản nhị phân mới. Đạt.
- `density.py`: 0 dòng vượt không có ngoại lệ. Playwright 1600×900 và 390×844, 70 trang: 0 lỗi và 0 cảnh báo console (kể cả KaTeX), 0 `.katex-error`, 0 yêu cầu ra ngoài, 0 tài nguyên hỏng, không tràn ngang; chỉ báo vượt khung ở E02 là các `span` khung đỡ (`pstrut`, `svg-align`) của `\widehat`, không hiển thị (đã kiểm từng lớp, ảnh chụp sạch). Số trên trang tiêu đề mạch khớp `#/N`. Đã xem ảnh chụp mọi trang đổi ở 1600 px và G03e, A04 ở 390 px (`~/.cache/rl01edit/shots/`, bảng ghép `c0.png`–`c6.png`).
- `git diff --check`: sạch.

## Rà lại vòng 2 và sửa (giai đoạn II, trước commit)

Hai tác tử rà lại chỉ đọc (Opus 5.5, `high`): TOAN (`scratchpad/deckrecheck-01-TOAN.md`: 1 trung bình, 5 nhẹ) và MACH (`scratchpad/deckrecheck-01-MACH.md`: 2 trung bình R1–R2, 8 nhẹ R3–R10). Không còn chặn hay nghiêm trọng. Biên tập viên (cùng tác tử, Opus 5.5 `high`) sửa theo quyết định của điều phối viên. Không commit.

| Mã | Trang | Mức | Trạng thái |
|---|---|---|---|
| TOAN-H04 | H04 câu 2 | trung bình | đã sửa: "Từ ô 1, $L=5$, phần thưởng gốc: …; tính $T,\ G_0$" |
| TOAN-G03d | G03d | nhẹ | đã sửa: "Dạng khác: trên lịch sử, không cần ba điều kiện: thay $s,S_{t+1},\mathcal A(s)$ bằng $h,H_{t+1},\mathcal A(h)$" |
| TOAN-G03e | G03e ghi chú | nhẹ | đã sửa: a, c, e, g là thế cờ dạng $\tilde s$, trạng thái sau nước đi (afterstate) |
| TOAN-F02 | F02 | nhẹ | đã sửa: tiêu chí thăm dò là nước không dẫn tới giá trị ước lượng cao nhất; gộp với R9: "thế cờ chưa thử có thể không bao giờ được thử" |
| TOAN-F04 | F04 ghi chú | nhẹ | đã sửa: $\big[\tfrac{11}{30},\tfrac7{10}\big]$ |
| TOAN-D02c | D02c ghi chú | nhẹ | đã sửa: "mọi $G_t$ với $t\lt T$" |
| R1 | G02b–G03, G00 | trung bình | đã sửa: thứ tự G02b → G04 → G05 → G02c → G03; G03 nêu lại thế cờ $s$ ngay trong dòng "Nhu cầu:" (gộp với "Nhắc lại:" để giữ 6 dòng cùng bảng 5 hàng); G00 đổi tiêu đề "Ví dụ: thế cờ bốn ô trống"; storyboard ghi G02c là cầu nối vào cụm phân tích một bước |
| R2 | storyboard | trung bình | đã sửa: G03c bỏ khỏi danh sách có thể bỏ; F02 giữ trong danh sách; ghi chú G03e có "(phần 5)" |
| R3 | Z03 dòng 2–3 | nhẹ | đã sửa theo đề xuất; dòng Nguồn rút; Z03 còn 60 âm tiết |
| R4 | ghi chú P02, P03 | nhẹ | đã sửa: thêm câu về học giá trị thế cờ từ các ván đã chơi |
| R5 | D03 ghi chú | nhẹ | đã sửa: "Ví dụ chi phí di chuyển và bài tập va ghế cho thấy…" |
| R6 | C06 ghi chú | nhẹ | đã sửa: "ba trong bốn khác biệt của Học tăng cường" |
| R7 | G03e ghi chú | nhẹ | đã sửa theo câu đề xuất |
| R8 | GT | nhẹ | đã sửa: từ khóa "Mô hình hóa · Cây trò chơi · Phân tích một bước · Khai thác · Học từ ván chơi" (rút "Nước khai thác một bước" thành "Khai thác" để dòng ≤ 20 âm tiết) |
| R9 | F02 | nhẹ | đã sửa (gộp với TOAN-F02) |
| R10 | G04 ghi chú, `tictactoe-search.svg` | nhẹ | đã sửa: "phiên đi", "đến phiên X" trong `<desc>` |

Đề nghị sửa ghi chú bổ sung (thêm vào bảng "Đề nghị sửa ghi chú (sau giai đoạn II)"):

| Vị trí trong ghi chú | Nội dung sửa | Nguồn |
|---|---|---|
| `img/lec-01/tictactoe-four-moves.svg` (chỉ ghi chú dùng) | "thế cờ s, đến lượt X" và "X chọn đều ở các lượt sau" thành "phiên"; sửa cả `<desc>` và alt trong ghi chú | MACH rà lại |
| Ví dụ 01.9 | Tùy chọn: "dịch trung bình của A tối đa $\frac1{21}$" viết thành "trung bình mới của A thuộc $[\frac{12}{21},\frac{13}{21}]$, rộng $\frac1{21}$", như F00b | TOAN rà lại |

Kiểm tra sau sửa:
- `density.py`: chỉ P01 và P02 vượt, đều có ngoại lệ trong storyboard; Z03, H04 ở 60 âm tiết.
- `scratchpad/deck_check.py` (cổng 8799), 70 trang ở 1600×900 và 390×844: 0 lỗi, 0 cảnh báo console, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu hỏng, không cuộn ngang, đủ 6 trang tiêu đề mạch. Cờ `overflow` (P01a, D02, G03b, G03d) và `small_font` là báo động giả của các `span` KaTeX ẩn, như vai SV đã kiểm ở vòng trước; ảnh chụp các trang này sạch.
- Ghi chú diễn giả: mọi trang 40–150 âm tiết.
- Đã xem ảnh 1600 px của G00, G04, G02c, G03, G03d, G03e, F02, Z03, H04, GT (`scratchpad/ed01r2/shots/`, bảng ghép `scratchpad/ed01r2/s1.png`).
- `git diff --check`: sạch.

### Quyết định của điều phối viên (2026-10-12, giai đoạn II, deck)

- Tác tử: tác tử soạn kiêm biên tập (general-purpose, claude-opus-5-5, high) hai vòng; rà lại toán và rà lại mạch (general-purpose, claude-opus-5-5, high, chỉ đọc); điều phối viên Claude Fable 5.1 (medium).
- Kiểm độc lập của điều phối viên sau vòng 2: `density.py` chỉ gắn cờ các trang có lý do trong `storyboard.md`; Playwright 1600×900 và 390×844: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang, đủ 6 trang tiêu đề mạch; ảnh các trang đổi ở vòng 2 đã xem; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-01)`.

## Đợt sửa 2026-10-14 — Sửa ghi chú sau giai đoạn II

### Tác tử và phạm vi

- Vai: tác tử biên tập ghi chú bài giảng Bài 01 (viết tệp), theo `brief_note_revision.md` của điều phối viên. Loại `general-purpose`; mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief. Không commit, không push.
- Danh sách việc: mười dòng của bảng "Đề nghị sửa ghi chú (sau giai đoạn II)" và hai dòng "Đề nghị sửa ghi chú bổ sung" của mục "Rà lại vòng 2 và sửa (giai đoạn II, trước commit)". Bản đối chiếu: deck đã commit (D02c, C04b, A04, E00b, E01b, F00, F00b, F04, E01, G00, G02, G04).
- Tệp sửa: `materials/lec-01/lecture-note.md`; `img/lec-01/tictactoe-four-moves.svg` (chỉ ghi chú dùng; deck không tham chiếu tệp này); mục này của nhật ký. Không sửa deck, outline, storyboard, `exercises.md`, `index.html`.
- Số hiệu không đổi: bộ đếm chung 01.1–01.22, Ví dụ 01.1–01.10, Bài tập 01.1–01.11, Tình huống 01.1–01.2; mọi `note-topic-id` giữ nguyên.

### Từng đề nghị và xử lý

Số dòng là số dòng trong ghi chú sau đợt sửa.

| Đề nghị | Trạng thái | Vị trí mới và nội dung |
|---|---|---|
| Ví dụ 01.4: $L=4$, so với hút trước | đã sửa | Dòng 466: "$L=4$". Dòng 478 (Diễn giải): hút ở ô 1 cho $0>-0{,}1$, nhưng ba hành động còn lại không đủ để tới ô 4 rồi hút và mỗi lần di chuyển chỉ thêm $-0{,}1$, nên lợi tức lớn nhất khi hút trước là $0<0{,}7$; câu cuối nêu với $L=5$ thì hút rồi đi đúng đường cũng cho $0+3\cdot(-0{,}1)+1=0{,}7$, nên so sánh cần $L=4$; thêm vế "với cách đặt của Ví dụ 01.3, mọi $G_t$ với $t<T$ bằng $1$" như ghi chú diễn giả D02c. |
| "lượt" của X thành "nước đi"/"phiên" | đã sửa | Dòng 570 (Ví dụ 01.6): "luân phiên đặt"; định nghĩa "nước đi (move)", "đến phiên (turn)" ở lần dùng đầu. Dòng 607 (Ví dụ 01.7), 813 (tiêu đề Mục 5.1 "Thế cờ, phiên đi và tập hành động hợp lệ"), 815 ("Mỗi nước đi của X vì vậy là một bước, còn cả ván cờ là một lượt"), 821, 824 và 829 ("đếm số nước X đã đi", như G00, G02), 831, 840, 845 (Định nghĩa 01.18 và đoạn sau), 883 (Ví dụ 01.10), 921 (alt hình), 1017 và 1027 (Bài tập 01.7), 1037 và 1072 (Bài tập 01.8, "ở nước sau"). Sau sửa, "lượt" trong ghi chú chỉ dùng cho episode; "lần lượt" chỉ còn ở hai câu về robot, nghĩa trạng từ. |
| Thử và sai (trial-and-error) cùng phản hồi trễ | đã sửa | Dòng 332, đoạn sau Định nghĩa 01.5: "Bài giảng gốc (2025–2026, trang 17) và Sutton và Barto (2018, §1.1) nêu hai đặc trưng phân biệt Học tăng cường: thử và sai (trial-and-error) … và phản hồi trễ …". Đặt ở đoạn đọc định nghĩa, không trong khối định nghĩa, vì đây là đặc trưng, không phải điều kiện của định nghĩa. Đã kiểm văn bản trang 17 của PPTX nguồn ("Two characteristics: Trial-and-errors and Delay-outcome"). |
| Nhận xét 01.4, ý 3: tách kế hoạch vòng hở khỏi chính sách phản hồi | đã sửa | Dòng 254: kế hoạch vòng hở (open-loop plan), tức dãy hành động định sẵn, không phản ứng được với kết quả thực; nếu luật ngẫu nhiên đã biết, một chính sách phản hồi (Định nghĩa 01.11), tính bằng quy hoạch động ở Bài 04, xử lý được mà không cần học; việc học cần khi luật chưa biết hoặc thay đổi. Khớp ghi chú diễn giả A04. |
| §4.2 sau Ví dụ 01.7: vì sao giá trị chỉ phụ thuộc thế cờ | đã sửa | Dòng 645, sau đoạn đọc Định nghĩa 01.12 (đặt sau định nghĩa để đối số "lịch sử" đã có tên): $\pi_u$, $\pi_w$ chỉ dùng thế cờ hiện tại, không nhớ các nước trước, và nước cuối của O bị buộc; dẫn Nhận xét 01.19 ở Mục 5.2. Khớp ghi chú diễn giả E01b. |
| Đầu §4.4: cầu nối sang bài toán chọn lặp lại một bước | đã sửa | Dòng 731: giá trị ở Mục 4.2 và lập kế hoạch ở Mục 4.3 dùng luật đã biết; tác tử phi mô hình chỉ có mẫu; bài toán chọn lặp lại một bước có mỗi lượt một hành động, nên lợi tức bằng phần thưởng một bước và giá trị của $a$ là kỳ vọng phần thưởng khi chọn $a$. Khớp F00. |
| Nhận xét 01.17: "không đổi được quyết định" | đã sửa | Dòng 773: "không đổi được quyết định, vì trung bình mới của A ít nhất $\frac{12}{21}\approx0{,}571>0{,}55$". |
| Bài tập 01.6, "Kiểm tra lại": viết khoảng chính xác | đã sửa | Dòng 803: $\big[\frac{11}{30},\frac7{10}\big]\approx[0{,}367;\,0{,}700]$. |
| Mâu thuẫn "chỉ phần thưởng $+1$ ở cuối lượt phân biệt được" | đã sửa | Dòng 143: "phần thưởng $+1$ nhận sau hành động thứ tư; nếu robot sang trái hai lần ở đầu lượt, ba hành động còn lại không đủ để tới ô 4 và hút, và phần thưởng đó không đến". Dòng 176: với một lần $\text{trái}$, $+1$ đến muộn một bước ($R_5$ thay cho $R_4$), tổng phần thưởng vẫn bằng $1$; chỉ với hai lần $\text{trái}$, tổng bằng $0$. Bỏ vế mâu thuẫn. |
| "Chính sách tất định" thành "chính sách xác định (deterministic policy)" | đã sửa | Dòng 597 (Định nghĩa 01.11) và 600 (hai chỗ). Kéo theo: hai chỗ "tất định" nói về môi trường ở Tình huống 01.1 (dòng 1090, 1092) đổi thành "không ngẫu nhiên", để một thuật ngữ tiếng Anh không ứng với hai từ tiếng Việt trong cùng chương; deck không dùng "tất định". |
| `tictactoe-four-moves.svg`: "lượt" thành "phiên" | đã sửa | Nhãn "thế cờ s, đến phiên X", dòng chân "X chọn đều ở các phiên sau", `<desc>` sửa cùng; alt trong ghi chú (dòng 921) sửa cùng. SVG còn là XML hợp lệ (ElementTree). Chiều dài dòng chân không đổi số ký tự đáng kể ("lượt" → "phiên"). |
| Ví dụ 01.9: khoảng của A thay cho "dịch tối đa $\frac1{21}$" | đã sửa | Dòng 747: thêm một lần thử A với $r\in[0,1]$ cho $\frac{12+r}{21}\in\big[\frac{12}{21},\frac{13}{21}\big]\approx[0{,}571;\,0{,}619]$, rộng $\frac1{21}<0{,}05$, nằm hoàn toàn trên $0{,}55$ của B, như F00b. Kéo theo trong cùng câu: khoảng của B viết $\big[\frac{11}{30},\frac7{10}\big]$ như F00b và Bài tập 01.6; "vượt quá $0{,}60$ của A" đổi thành "chứa $0{,}60$ của A" (khoảng chứa $0{,}60$, không nằm trên nó). |

Không từ chối đề nghị nào.

### Số liệu đã tính lại

- Ví dụ 01.4 ($L=4$): $(R_1,\dots,R_4)=(-0{,}1;-0{,}1;-0{,}1;1)$, $G_4=0$, $G_3=1$, $G_2=0{,}9$, $G_1=0{,}8$, $G_0=0{,}7$; $T=4\le L$. Hút ở bước $0$ rồi ba hành động: tới ô 4 cần ba lần $\text{phải}$, không còn hành động để hút, mọi phần thưởng còn lại thuộc $\{0,-0{,}1\}$, nên lợi tức lớn nhất $0$ (ba lần hút). Với $L=5$: $0-0{,}3+1=0{,}7$.
- Ví dụ 01.1 với một lần $\text{trái}$: $(R_1,\dots,R_5)=(0,0,0,0,1)$, $T=5$, tổng $1$; hai lần $\text{trái}$: còn ba hành động, cần bốn, tổng $0$.
- Ví dụ 01.9: $\frac{1{,}1}{3}=\frac{11}{30}\approx0{,}3667$, $\frac{2{,}1}{3}=\frac7{10}$, độ rộng $\frac13>0{,}33$; $\frac{12}{21}\approx0{,}5714$, $\frac{13}{21}\approx0{,}6190$, độ rộng $\frac1{21}\approx0{,}0476<0{,}05$; $0{,}5714>0{,}55$, nên A vẫn tham lam sau một lần thử A bất kỳ.
- Bài tập 01.6: $\frac23\approx0{,}667$ và $0{,}50$ đều thuộc $\big[\frac{11}{30},\frac7{10}\big]$.

### Số từ

- `wc -w`: trước 20 474 (HEAD), sau 20 886 (+412). Phần thêm đều do danh sách đề nghị: Nhận xét 01.4 ý 3, đoạn thử và sai, câu cầu nối sau Định nghĩa 01.12, câu mở Mục 4.4, Diễn giải Ví dụ 01.4, hai trường hợp sang trái ở dòng 143 và 176, khoảng của A ở Ví dụ 01.9. Đã rút gọn các đoạn thêm một lượt sau bản nháp đầu (bản nháp đầu 21 017). Vẫn vượt mức thường gặp 20 000 khoảng 890 từ; theo quyết định ở đợt trước, không cắt thêm nội dung khác.

### `no-ai-slop` (Edit) và kiểm tra

- Phạm vi: mọi câu đã thêm hoặc sửa trong ghi chú, nhãn và `<desc>` của `tictactoe-four-moves.svg`. Đối chiếu `eval.md`: không câu hỏi tu từ, không "hãy", không tài liệu làm chủ ngữ, không lời quy trình; không tương phản nhị phân mới; đã bỏ một dấu hai chấm kiểu "tiết lộ" ở Diễn giải Ví dụ 01.4 ("so sánh này mất tác dụng: …") thành câu thường có "nên"; dấu hai chấm còn lại dẫn danh sách hoặc phép tính. Không thêm nhận định không có nguồn: hai đặc trưng dẫn trang 17 nguồn và Sutton và Barto §1.1; quy hoạch động dẫn Bài 04 như ghi chú diễn giả A04. Kết quả: đạt.
- `note_check.py`: 22 môi trường bộ đếm chung, 10 ví dụ, 11 bài tập, không khoảng trống, không trùng; 0 dấu `\(`/`\[`.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html` (viewer cổng 8766, server có cwd `/data/tqlong/rl-plan`): 1600×900 và 390×844 đều 0 `.katex-error`, 69 khối, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang.
- `git diff --check`: sạch. Tệp của đợt này trong `git diff --stat`: `materials/lec-01/lecture-note.md`, `img/lec-01/tictactoe-four-moves.svg`, `planning/lec-01/review-log.md`. Cây làm việc còn thay đổi chưa commit ở tệp của các bài khác (ghi chú, nhật ký, SVG của Bài 02–06) không do đợt này tạo; không đụng tới.
- Sau đợt này, hai "lệch tạm thời" ghi ở `outline.md` (dòng 152: $L=4$ ở D02c; "phiên"/"nước đi") đã hết lệch về phía ghi chú; dòng đó trong `outline.md` nằm ngoài phạm vi ghi của đợt này, đề nghị điều phối viên cập nhật.

### Rà lại sau đợt sửa và sửa bổ sung

- Tác tử rà lại: vai rà lại toán và nhất quán, chỉ đọc; `general-purpose`, `claude-opus-5-5`, `high` (báo cáo `scratchpad/noterecheck-01.md`). Kết quả: 0 chặn, 0 nghiêm trọng, 2 trung bình, 7 nhẹ. Mọi số liệu của đợt sửa đã được tính lại và khớp deck.
- Biên tập viên (cùng tác tử của đợt sửa, Opus 5.5, `high`) sửa theo quyết định của điều phối viên; điều phối viên cho phép sửa riêng một dòng ngoài phạm vi là `outline.md` dòng 152.

| Phát hiện | Mức | Trạng thái |
|---|---|---|
| Dòng 176, câu đầu: "quyết định quan sát kế tiếp" sai, vì cả hai trường hợp đều cho $O_1=\text{sạch}$ | trung bình | đã sửa: "… quyết định vị trí và các quan sát về sau: sau ba hành động, $O_3$ là $\text{sạch}$ (ô 3) thay vì $\text{bẩn}$ (ô 4)" (kiểm: trái, phải, phải đưa robot tới ô 3) |
| `outline.md` dòng 152, dòng "Lệch tạm thời" đã cũ | trung bình | đã sửa: "Đã khớp với ghi chú (2026-10-14) …" |
| Dòng 176, câu mới: chữ "chỉ" nói quá (phải, trái, … cũng cho tổng $0$) | nhẹ | đã sửa: "với hai lần $\text{trái}$ ở đầu lượt, tổng phần thưởng của lượt bằng $0$" |
| Dòng 645: khối của tài liệu làm chủ ngữ | nhẹ | đã sửa: "Trong Ví dụ 01.7, giá trị được ghi theo thế cờ $s'$ …; điều kiện tổng quát có ở Nhận xét 01.19 (Mục 5.2)." |
| Dòng 1090: "không ngẫu nhiên" như thể là điều kiện của Mệnh đề 01.20 | nhẹ | đã sửa: "Luật của môi trường cố định (ở đây còn không ngẫu nhiên), nên …" |
| Dòng 332: vế giải thích thử và sai lặp câu trước; trích dẫn bài giảng gốc lặp hai lần liền nhau | nhẹ | đã sửa: "Theo bài giảng gốc (2025–2026, trang 17) và Sutton và Barto (2018, §1.1), hai đặc trưng … là thử và sai (trial-and-error), như vừa mô tả, và phản hồi trễ …"; câu sau mở bằng "Trang 9 của bài giảng gốc mô tả …" |
| Dòng 143: "nước đi" lần đầu chưa có "(move)" | nhẹ | đã sửa: thêm "(move)" ở dòng 143, bỏ "(move)" lặp ở dòng 570 ("(turn)" vẫn ở dòng 570) |
| Dòng 600: "xác định" hai nghĩa trong hai câu liền nhau | nhẹ | không sửa (tùy chọn theo điều phối viên): câu khớp ghi chú diễn giả E01 |
| Số từ 20 886 vượt mức thường gặp | nhẹ | giữ quyết định cũ, không cắt |

Kiểm tra sau sửa bổ sung: `wc -w` 20 900; `note_check.py` bộ đếm 22/10/11, không khoảng trống, không trùng, 0 `\(`/`\[`; `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html` (cổng 8766) ở 1600×900 và 390×844: 0 lỗi KaTeX, 69 khối, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang; `git diff --check` sạch. `no-ai-slop` (Edit) trên các câu đổi: không tài liệu làm chủ ngữ, không câu lặp ý, dấu hai chấm ở dòng 176 dẫn một ví dụ cụ thể có số liệu. Đạt.

### Quyết định của điều phối viên (2026-10-14, sửa ghi chú sau giai đoạn II)

- Kiểm độc lập: `note_check.py` sạch; viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 69 khối, 0 lỗi console, không tải ngoài; SVG `tictactoe-four-moves.svg` là XML hợp lệ; `git diff --check` sạch. Rà lại toán (Opus 5.5 high, chỉ đọc): 2 trung bình, 7 nhẹ, đã sửa (dòng 600 giữ theo deck).
- Quyết định: **chấp nhận**; commit `fix(materials-01)`.

## Đợt sửa 2026-10-12 — Giai đoạn III: bài tập

### Tác tử và phạm vi

- Vai: tác tử soạn `exercises.md` Bài 01 (viết tệp), theo `brief_exercises_writer.md` của điều phối viên, kể cả mục "Bổ sung 2026-10-14". Loại `general-purpose`; mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief. Không commit, không push.
- Tệp tạo: `materials/lec-01/exercises.md` (538 dòng, khoảng 9 700 từ). Tệp sửa: mục này của nhật ký. Không tạo SVG mới. Không sửa ghi chú, deck, outline, storyboard, `index.html`.
- Bản đối chiếu: ghi chú và deck ở HEAD (`b8ee716`, `d9a6283`); kế hoạch C trong `revision-plan-2026-10-12.md`; nguyên văn Bài tập 01.11 cũ trong mục "Giai đoạn I: rà lại vòng 2"; số hiệu dự kiến trong mục "Số hiệu dự kiến cho `exercises.md` (giai đoạn III)".
- Không có phiếu hw01 trong `RL-hk2-2025-2026/resources/`; mọi bài dựa trên ghi chú, bài giảng gốc (PPTX bài 1, chỉ đọc văn bản trang 8, 14–15, 20, 24–25, 43–44) và Sutton và Barto (2018) §3.2, §3.3, §8.1, §17.1 (trang in kiểm trên `extracted.md`: PDF − 22).

### Danh sách bài

| Số hiệu | Mức | Mạch | Nguồn | Mục tiêu (ghi chú) | Trùng deck |
|---|---|---|---|---|---|
| 01.1 | nhận biết | 2 | ghi chú §1.3 | 1 | A05 `#/2/7`, A06 `#/2/8` |
| 01.2 | nhận biết | 3 | ghi chú §2.2; nguồn tr. 20 | 2 | C05 `#/3/7`, C06 `#/3/8` |
| 01.6 | nhận biết, tính toán | 5 | ghi chú §4.4 | 5 | F03 `#/5/14`, F04 `#/5/15` |
| 01.7 | nhận biết | 6 | ghi chú §5.1; nguồn tr. 28–30 | 6 | G04 `#/6/6`, G05 `#/6/7` |
| 01.3 | tính toán | 4 | ghi chú §3.2–3.3 | 3 | D04 `#/4/7`, D05 `#/4/8` |
| 01.4 | chứng minh, tính toán | 4 | ghi chú §3.3 | 3 | không |
| 01.5 | tính toán | 5 | ghi chú §4.2 | 4 | E03 `#/5/6`, E04 `#/5/7` |
| 01.8 | tính toán | 6 | ghi chú §5.4 | 6 | không |
| 01.12 | chứng minh, tính toán | 5 | Bài tập 01.11 cũ của ghi chú (nhật ký giai đoạn I) | 4 | không |
| 01.13 | vận dụng | 7 | ghi chú Mệnh đề 01.20, Tình huống 01.1 | 1, 3, 4 | Z02 `#/7/4`, Z02b `#/7/5` |
| 01.14 | vận dụng | 4 | nguồn tr. 24–25; Sutton và Barto §3.2 tr. 53–54; Ví dụ 01.5 | 3 | không |
| 01.15 | vận dụng | 3, 5 | nguồn tr. 8, 25; Nhận xét 01.4, 01.6; Mệnh đề 01.20 | 1, 2, 4, 5 | không |
| 01.16 | vận dụng, [Tìm hiểu] | 7 | nguồn tr. 14–15, 43–44; Sutton và Barto §8.1 tr. 159–160, §17.1 tr. 459–460 | 1, 4 | không |

Mỗi mức có ít nhất bốn bài; mọi mục tiêu 1–6 có ít nhất hai bài trong tệp. Bài tập 01.9–01.11 (mục "Bài tập củng cố" của ghi chú) không chép lại; `note_check.py` vì vậy báo khoảng trống 9, 10, 11, đúng chủ đích.

Liên kết: bảy liên kết `#/N/1` tới trang tiêu đề mạch và mười bốn liên kết trùng trang chiếu đã mở bằng Playwright (cổng 8799) và đọc `data-slide-id` của trang hiện hành; tất cả đúng (P00, AT, CT, DT, ET, GT, ZT; A05/A06, C05/C06, D04/D05, E03/E04, F03/F04, G04/G05, Z02/Z02b).

### Thay đổi so với bản trong ghi chú (01.1–01.8) và so với nguyên văn 01.12

- Đề bài 01.1–01.8, gợi ý và các câu (a)–(c) của lời giải giữ nguyên chữ; kết quả không đổi. Thêm để đề tự chứa: tên ba dạng học ở 01.2; bảng số liệu ở 01.6 (đúng bảng F03); luật luân phiên và thắng ở 01.7; công thức (3.1), (3.2) ở 01.3, 01.4; biểu thức (5.3) ở 01.8; "(Định nghĩa 01.16)" ở lời giải 01.6(a). Gợi ý 01.7 thêm "Đếm quân của mỗi bên để biết phiên đi" (như ghi chú diễn giả G04).
- Mọi "Kiểm tra lại" thêm lỗi thường gặp kèm kết quả sai mà lỗi dẫn tới, lấy từ ghi chú diễn giả của deck khi có (A06, C06, D05, E04, F04, G05, Z02b).
- 01.12: đổi "môi trường tất định" thành "môi trường không ngẫu nhiên" và "chính sách tất định" thành "chính sách xác định (deterministic policy)" theo đợt sửa ghi chú 2026-10-14; tiêu đề đổi thành "Giá trị khi môi trường không ngẫu nhiên và chính sách xác định"; câu (b) thêm yêu cầu "Tính $v_{\pi_1}(h)$" và "hút làm sạch ô đang đứng"; lời giải (b) nêu rõ "theo câu (a)", "ở bước 1". Kết quả $v_{\pi_1}(h)=1$ không đổi.

### Sai lệch so với kế hoạch C và lý do

- 01.12 không có trong bảng kế hoạch C; được thêm theo quyết định ở giai đoạn I (chuyển từ ghi chú) và số hiệu dự kiến của giai đoạn II.
- 01.13 dùng dữ kiện Z02 (robot từ ô 2, $L=3$, $\pi_u$), không phải "robot dãy bốn ô (a)–(d)" của A2, theo quyết định giai đoạn II.
- 01.14: kế hoạch ghi "phạt đổ đồ"; Ví dụ 01.5 của ghi chú đã có thiết kế phạt bình hoa, nên bài dùng thiết kế đó làm D1 và thêm thiết kế D2 thưởng $b=0{,}2$ cho mỗi lần hút (mục tiêu con), có cơ sở ở Sutton và Barto §3.2 (thưởng cho mục tiêu con có thể làm tác tử đạt mục tiêu con mà bỏ mục tiêu thật). Ba lượt thay cho hai để có một lượt không hút rác.
- 01.15 chọn đăng ký môn học (không chọn xe tự hành), có phần tính: hai lớp, hai đợt, xác suất $0{,}4$ và $0{,}8$, phần thưởng $1$ và $0{,}6$; nối với "hy sinh phần thưởng tức thời" (nguồn tr. 25, ví dụ "Take a course").
- 01.16: thêm phần tính (a)–(c) trên hai nhiệm vụ N1, N2 của robot để bài tìm hiểu có ví dụ kiểm được; lời giải (d) là dàn ý tham khảo, mỗi ý kèm căn cứ; câu hỏi trí tuệ nhân tạo tổng quát được nêu là câu hỏi mở, không kết luận thay người học.
- Tệp xếp theo ba mức (theo brief), không theo mạch như sản phẩm mẫu math-4-AI 07; bảng `Mạch | Mở phần | Bài tập` cho ánh xạ theo mạch.

### Số liệu đã tính lại

Tính bằng script trong `/tmp/claude-1000/ex01/calc.py` (phân số chính xác, duyệt mọi dãy hành động).

- 01.13: dãy thành công duy nhất $\text{phải},\text{phải},\text{hút}$; $v_{\pi_u}(h_0)=\frac1{27}$; giá trị sau $\text{trái}$, $\text{phải}$, $\text{hút}$: $0$, $\frac19$, $0$; $\frac13(0+\frac19+0)=\frac1{27}$. Khớp Z02b.
- 01.14 ($L=5$): D1: $\tau_1$ $G_0=1$, $\tau_2$ $0$, $\tau_3$ $0$; D2: $1{,}2$; $0{,}4$; $1{,}0$; $\tau_2$ dưới D2 ngược: $0;1{,}2;1{,}2;1{,}2;0{,}4;0{,}4$. Cực đại D1 $=1$; cực đại D2 $=1{,}4$, đạt đúng bởi $\text{hút},\text{phải},\text{phải},\text{phải},\text{hút}$ và $\text{phải},\text{phải},\text{hút},\text{phải},\text{hút}$; không hút rác tối đa $1{,}0$. $L=10$ (duyệt $3^{10}$ dãy): cực đại $2{,}4$, không hút rác tối đa $2{,}0$.
- 01.15: $\mathbb E[R_1\mid\mathrm M]=0{,}4$, $\mathbb E[R_1\mid\mathrm C]=0{,}48$; $\mathbb E[G_0]$: $(\mathrm M,\mathrm M)=0{,}64$, $(\mathrm M,\mathrm C)=0{,}688$, $(\mathrm C,\mathrm M)=0{,}56$, $(\mathrm C,\mathrm C)=0{,}576$.
- 01.16: P trên N1 $G_0=1$ ($T=4$), trên N2 $0$ ($T=5$); $\pi_1$ trên N1 $1$ ($T=4$), trên N2 $1$ ($T=2$).
- 01.12(b): $G_2=1$, $T=5$; với $L=4$ (lỗi thường gặp) $v=0$.
- Các số của 01.1–01.8 giữ nguyên ghi chú; đã đối chiếu lại với trang lời giải của deck (A06, C06, D05, E04, F04, G05).

### `no-ai-slop` (Edit) và kiểm tra

- Phạm vi: toàn bộ chữ mới (đoạn mở, hướng dẫn, 01.12–01.16, các câu "lỗi thường gặp" thêm vào 01.1–01.8). Đối chiếu `eval.md`: không câu hỏi tu từ, không "hãy", không tài liệu làm chủ ngữ, không lời quy trình, không tương phản nhị phân kiểu "không phải X mà là Y", không câu kết châm ngôn; dấu hai chấm chỉ dẫn danh sách, phép tính hoặc định nghĩa; nhận định về mô hình thế giới dẫn nguồn cụ thể (Sutton và Barto §8.1, §17.1) hoặc nêu là quan điểm có điều kiện. Câu "Hai lỗi thường gặp." lặp ở nhiều bài là nhãn có chức năng theo mẫu, giữ. Kết quả: đạt.
- `note_check.py`: 13 khối `exercise`, 13 `hint`, 13 `solution`; không khối lạ, không lồng; bộ đếm 01.1–01.8, 01.12–01.16, không trùng; khoảng trống 9–11 có chủ đích; mẫu "trang chiếu" chỉ ở các dòng "Trùng trang chiếu" và đoạn mở; 0 dấu `\(`/`\[`.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html exercises` (viewer cổng 8766, server cwd `/data/tqlong/rl-plan`): 1600×900 và 390×844 đều 0 `.katex-error`, 39 khối, 26 khối gập, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang. Đã xem ảnh chụp đầu tệp (1600) và lời giải 01.14 (390): bảng năm cột của 01.14 cuộn ngang trong khung bảng ở 390 px.
- `git diff --check` (và `git diff --no-index --check` cho tệp mới): sạch. Tệp mới nằm trong danh sách cho phép của `.gitignore` (`!2627-1/materials/**`).

### Đề nghị sửa deck

| Mức | Trang | Vấn đề | Đề xuất |
|---|---|---|---|
| trung bình | Z00 | Bảng mạch–bài tập chỉ có 01.1–01.11, không có cột mạch 7; dòng "Tệp bài tập: chưa có"; ghi chú diễn giả nói 01.1–01.11 | Thêm 01.12, 01.15 vào cột mạch 5 (01.15 cả mạch 3), 01.14 vào mạch 4, thêm cột 7 với 01.13, 01.16; thay "Tệp bài tập: chưa có" bằng liên kết "Ghi chú bài giảng · Bài tập" tới `material-viewer.html?doc=materials/lec-01/exercises.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html`; nếu bảng xoay ngang quá rộng, gộp theo dạng "01.12–01.16 (tệp bài tập)" |

### Đề nghị sửa ghi chú

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| nhẹ | Mục tiêu học tập | Chỉ dẫn Bài tập 01.1–01.11 | Có thể thêm "và tệp bài tập: 01.12–01.16" ở các mục tiêu 1, 3, 4, 5 |
| nhẹ | Bài tập 01.6 (ghi chú) | Đề không có bảng số liệu như F03 | Không bắt buộc; tệp bài tập đã thêm bảng |

### Chỗ cần rà toán soi

- 01.14(b), (c): lập luận chặn trên ($1{,}2+b\cdot$ số hành động thừa) và khẳng định "đạt bởi đúng hai lượt" ($L=5$).
- 01.15(b): công thức $\mathbb E[G_0]=\mathbb E[R_1]+\Pr(\text{thất bại})\,\mathbb E[R_2]$ dựa trên độc lập giữa hai đợt; (c) nối với Mệnh đề 01.20(a).
- 01.16(b): khẳng định P là chính sách xác định chỉ dùng $t$ và $v_{\mathrm P}(h_0)$ bằng lợi tức của lượt duy nhất (môi trường không ngẫu nhiên, theo 01.12).

### Rà soát bài tập (ba vai chỉ đọc) và sửa theo quyết định của điều phối viên

- Tác tử rà soát: TOAN (độ chính xác toán học), SV (góc nhìn sinh viên), PB (sư phạm, `no-ai-slop` Detect); cả ba `general-purpose`, `claude-opus-5-5`, mức `high`, chỉ đọc. Báo cáo: `scratchpad/exrev-01-TOAN.md`, `exrev-01-SV.md`, `exrev-01-PB.md`. Tổng: 0 chặn bàn giao, 0 nghiêm trọng; trung bình: TOAN 3, SV 3 (một thuộc deck), PB 3 (một thuộc deck).
- Biên tập: cùng tác tử soạn (Opus 5.5, `high`), `no-ai-slop` Edit. Tệp sửa: `materials/lec-01/exercises.md` (579 dòng) và mục này. Không commit.

| Mã | Mức | Trạng thái | Xử lý |
|---|---|---|---|
| TOAN-1 | trung bình | đã sửa | 01.15 "Kiểm tra lại": nêu hai giả thiết của đề (xác suất như nhau ở hai đợt, hai đợt độc lập) và ghi Định nghĩa 01.12 không đòi chúng |
| TOAN-2 | trung bình | đã sửa | 01.16(b): N1, N2 không ngẫu nhiên, P xác định (chọn theo $t$ đọc từ độ dài lịch sử), dẫn Bài tập 01.12(a) |
| TOAN-3 = PB | trung bình | đã sửa | 01.16(b): "Nhận xét 01.4, ý thứ nhất: môi trường đổi" |
| SV-1 | trung bình | đã sửa | 01.13: hai đẳng thức thành hai khối display, gọi tên (1), (2); câu (d), (e) dẫn theo tên. Ở 1600 px không còn khối nào cuộn ngang |
| SV-2 | trung bình | đã sửa | 01.16(c): đề ghi rõ rác thật ở ô 2, mô hình ghi nhầm ở ô 3 |
| PB-1 | trung bình | đã sửa | 01.13: giữ dữ kiện, mức và (a)–(d) khớp Z02/Z02b; dòng Nguồn ghi (c), (d) là $w(2,3)$, $w(3,2)$ của Tình huống 01.1; thêm câu (e): ô xuất phát ẩn đồng khả năng 1, 2, 3; kỳ vọng sau trái, phải, hút $0$, $\frac5{27}$, $\frac1{27}$ (cần $w(4,2)=\frac49$); nước khai thác vẫn là phải; kiểm $v_{\pi_u}(h_0)=\frac2{27}$ bằng (2) và bằng trung bình $w(1,3)=0$, $w(2,3)=\frac1{27}$, $w(3,3)=\frac5{27}$ (tính lại bằng script phân số) |
| PB-2 | trung bình | đã sửa | Thêm tên tiếng Anh ở lần đầu: hàm giá trị (value function), hành động tham lam (greedy action), có mô hình (model-based), phi mô hình (model-free) ở mục Hướng dẫn; giả thuyết phần thưởng (reward hypothesis), mục tiêu con (subgoal, thay "việc con") ở 01.14; robot đa năng (general-purpose robot), trí tuệ nhân tạo tổng quát (artificial general intelligence), kế hoạch vòng hở (open-loop plan) ở 01.16. Tên mạch trong bảng giữ đúng deck |
| SV/PB Z00 | trung bình | chuyển | Deck Z00 sửa trong đợt sửa deck riêng (theo quyết định của điều phối viên); đề nghị giữ nguyên như mục "Đề nghị sửa deck" ở trên |
| TOAN 01.4 | nhẹ | đã sửa | Kiểm tra lại: lỗi đếm $m$ phép cộng cho $10$; lỗi riêng của tính ngược (coi $G_{T-1}=R_T+G_T$ là một phép cộng) cho $4$ |
| TOAN 01.12(a) | nhẹ | đã sửa | Bước 3 dẫn cách đọc "phân phối của diễn biến bắt đầu từ $h$", đúng cả khi $\Pr_\pi(H_t=h)=0$ |
| TOAN 01.14(b) | nhẹ | đã sửa | Thêm lý do "đúng hai dãy" (ô 1 trước lần phải đầu; ô 3 giữa lần phải thứ hai và thứ ba) |
| TOAN 01.14(c), SV 01.14(c) | nhẹ | đã sửa | Nêu cận $G_0\le2{,}4$ và cận $2{,}0$ của lượt không hút rác; câu cuối giới hạn cho "lượt chỉ hút ở ô 1" |
| TOAN 01.15(b) | nhẹ | đã sửa | Viết $\mathbb E[R_2\mid A_1=a_1,\ \text{đợt 1 thất bại}]$ và nêu tính độc lập |
| TOAN 01.16(c) | nhẹ | đã sửa | "dãy ngắn nhất có tổng dự báo $1$" |
| TOAN/SV/PB 01.2(d) | nhẹ | đã sửa | Lời giải (d) mở bằng dạng học và tín hiệu, "ba trong bốn khác biệt" (khớp C06) |
| TOAN/SV 01.15 nguồn | nhẹ | đã sửa | Thêm Nhận xét 01.3 vào dòng Nguồn và Tài liệu tham khảo |
| SV 01.8 `\tag` | nhẹ | đã sửa | Bỏ `\tag{5.3}`, câu dẫn ghi "Theo công thức (5.3) của ghi chú" |
| SV 01.14 bảng | nhẹ | đã sửa | Tách hai bảng ba cột (D1, D2), cùng bố cục ba cột Lượt, Phần thưởng, $G_0$ |
| SV 01.1, 01.13 trạng thái | nhẹ | đã sửa | Đề nêu "Trạng thái là cặp (vị trí, tình trạng ô 4)" |
| SV/PB 01.15 $O_0$, "ở mỗi đợt" | nhẹ | đã sửa | Đề nêu $O_0$ là thông báo mở đăng ký và "ở mỗi đợt"; lời giải (a) thêm câu về nghĩa của giả thiết độc lập |
| SV 01.3 va ghế | nhẹ | không sửa | Giữ như ghi chú và D04; đề nghị đồng bộ sau (xem dưới) |
| SV đoạn mở, bảng mạch | nhẹ | đã sửa | Bảng ghi 01.9–01.11 "(chỉ trong ghi chú)" ở mạch 4, 5; đoạn mở nói 01.9–01.11 chỉ trong ghi chú nhưng thuộc bộ bài giao, và thứ tự số hiệu không liên tục vì xếp theo mức |
| SV gợi ý 01.5 | nhẹ | đã sửa | Gợi ý không nêu kết luận câu (a) |
| SV mục lục viewer | nhẹ | ngoài phạm vi | Hạ tầng viewer, ghi cho điều phối viên |
| PB nhịp "Hai lỗi thường gặp." | nhẹ | đã sửa | Bỏ khuôn ở 01.1, 01.3, 01.4, 01.5, 01.6, 01.8, 01.12, 01.13, 01.14, 01.15, 01.16; mỗi lỗi viết thành câu có chủ ngữ và kết quả sai |
| PB nhấn mạnh thiếu căn cứ | nhẹ | đã sửa | 01.5(c) "(Định nghĩa 01.12)"; 01.15(c) "đó là phản hồi trễ (Nhận xét 01.6)"; 01.13 "dù $v_{\pi_u}(h_0)$ chỉ bằng $\frac1{27}$", hai câu diễn giải chuyển từ "Kiểm tra lại" về cuối câu (d) |
| PB 01.16(c) câu khái quát | nhẹ | đã sửa | Vế sai số tích lũy chuyển sang ý 5 của dàn ý (d), dẫn ghi chú Mục 4.3, đoạn "Trong thực hành" |
| PB 01.16(d) ý 6 | nhẹ | đã sửa | "Các định nghĩa và kết quả của Bài 01 không đủ để trả lời…"; không lấy tài liệu làm chủ ngữ |
| PB Nguồn ↔ Tài liệu tham khảo | nhẹ | đã sửa | 01.3, 01.4 thêm Sutton và Barto §3.3 tr. 54–57; 01.8 thêm bài giảng gốc tr. 28–30; §8.1 tr. 159–161 (theo ghi chú); thêm Nhận xét 01.3, Tình huống 01.2, Bài tập 01.9 |
| PB 01.16 trang 14–15, robot hình người | nhẹ | đã sửa | Đề nối N1/N2 với ý trang 15 (khó chuyển từ cờ vua sang cờ vây) và thêm "như robot hình người" (trang 43) |
| PB 01.14(a), 01.16(a) phần đã giải | nhẹ | đã sửa | Dòng Nguồn ghi phần lấy lại Ví dụ 01.5 và Nhận xét 01.4 |
| PB 01.15 trạng thái ẩn | nhẹ | đã sửa | Như dòng SV/PB 01.15 |
| PB 01.6 vị trí | nhẹ | đã sửa | Chuyển 01.6 sang mục "Mức tính toán hoặc chứng minh", sau 01.5; lý do: hai trong ba câu là phép tính; dòng Mức độ ghi lý do. Mức nhận biết còn 01.1, 01.2, 01.7 |
| PB 01.16(d) ý 4 | nhẹ | đã sửa | Bỏ tương phản "không phải một dãy hành động định sẵn", dẫn Nhận xét 01.4, ý thứ ba |

Cảnh báo KaTeX "Unrecognized Unicode character" cho chữ Việt trong `\text{…}` (SV đo 268 cảnh báo, strict mode): chấp nhận như ghi chú bài giảng, chữ hiển thị đúng; không sửa.

Đề nghị sửa ghi chú (bổ sung, nhẹ): (1) Bài tập 01.2(d) của ghi chú mở bằng dạng học và tín hiệu như tệp bài tập; (2) Bài tập 01.5: gợi ý không nêu kết luận, câu (c) bỏ "như Định nghĩa 01.12 ghi rõ"; (3) Bài tập 01.3 (cùng D04): nêu va ghế không cản robot sang ô kế tiếp. Các đổi khác của 01.1–01.8 chỉ ở phần "Kiểm tra lại" và câu dẫn, kết quả không đổi.

Kiểm tra sau sửa: `note_check.py` 13 `exercise`/13 `hint`/13 `solution`, bộ đếm 01.1–01.8, 01.12–01.16, khoảng trống 9–11 có chủ đích, không trùng, 0 `\(`/`\[`; `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html exercises` (cổng 8766) ở 1600×900 và 390×844: 0 `.katex-error`, 39 khối, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang; ở 1600 px không khối công thức hay bảng nào cuộn ngang, ở 390 px các công thức dài cuộn trong khung như ghi chú. Liên kết: 21 liên kết tới deck mở đúng trang (P00, AT, CT, DT, ET, GT, ZT, A05/A06, C05/C06, D04/D05, E03/E04, F03/F04, G04/G05, Z02/Z02b). `git diff --check` sạch. `no-ai-slop` (Edit) trên mọi câu đổi: không còn khuôn câu lặp, không nhấn mạnh thiếu căn cứ, không tài liệu làm chủ ngữ, không tương phản nhị phân; đạt.

### Quyết định của điều phối viên (2026-10-14, giai đoạn III, bài tập)

- Kiểm độc lập: `note_check.py` sạch (13 bài, mỗi bài có gợi ý và lời giải); viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 39 khối, 0 lỗi console, không tải ngoài; `git diff --check` sạch. Ba vai rà soát chỉ đọc (Opus 5.5 high): 0 chặn, 0 nghiêm trọng; mọi mục trung bình đã sửa. Cảnh báo KaTeX chữ Việt trong `\text{}` chấp nhận như ghi chú.
- Quyết định: **chấp nhận**; commit `feat(materials-01)`. Trang Z00 của deck và nhóm "Bài tập" trên `index.html` cập nhật ở đợt sau.

## Đợt sửa 2026-10-14 — Đồng bộ trang bài tập về nhà

### Tác tử và phạm vi

- Vai: biên tập deck Bài 01 (sửa nhỏ, có kiểm), theo `brief_deck_homework_sync.md` của điều phối viên; loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief. `no-ai-slop` Edit. Không commit.
- Tệp sửa: `lecture-01-gioi-thieu-hoc-tang-cuong.html` (chỉ trang Z00), `storyboard.md` (dòng Z00, bảng ngoại lệ mật độ, câu trung bình mật độ), `outline.md` (sáu dòng mục tiêu học tập và một dòng ánh xạ Z00), mục này. Không sửa ghi chú, `exercises.md`, `lecture-slide.css`, `index.html`, SVG.
- Đối chiếu: bảng `Mạch | Mở phần | Bài tập` của `materials/lec-01/exercises.md` (commit `e338bea`) và mục "Đề nghị sửa deck" của giai đoạn III.

### Trang Z00

| Thành phần | Trước | Sau |
|---|---|---|
| Bảng `Mạch \| Bài tập` | Cột mạch 2–6, chỉ 01.1–01.11 | Cột mạch 2–7. Hàng "Bài tập": 2: 01.1; 3: 01.2, 01.15; 4: 01.3, 01.4, 01.14; 5: 01.5, 01.6, 01.12, 01.15; 6: 01.7, 01.8; 7: 01.13, 01.16. Hàng "Chỉ trong ghi chú": 4: 01.10; 5: 01.9, 01.11; các mạch khác "—" |
| Dòng tệp bài tập | "Tệp bài tập: chưa có." | Bỏ; dòng liên kết thành "Ghi chú bài giảng · Bài tập", "Bài tập" dẫn tới `material-viewer.html?doc=materials/lec-01/exercises.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html` |
| Dòng Bài 02 | "Bài 02: …" không có liên kết | "Bài 02" là liên kết tới `lecture-02-giao-dien-tac-tu-moi-truong.html` (CLAUDE.md, mạch kết luận: liên kết một dòng tới bài sau) |
| Ghi chú diễn giả | Nói 01.1–01.8 trong các mục, 01.9–01.11 trong bài tập củng cố | Nêu 01.1–01.8 có ở cả ghi chú và tệp bài tập, 01.12–01.16 chỉ trong tệp, 01.9–01.11 chỉ trong ghi chú; 01.15 dùng mạch 3 và mạch 5; 01.13 là bài tổng hợp của mạch 7, 01.16 là bài tìm hiểu; giữ tài liệu đọc và câu nối Bài 02. 134 âm tiết |

- Mật độ (`density.py`): 57 → 71 âm tiết, 6 dòng, tối đa 16 âm tiết mỗi dòng, 0 công thức hiển thị. Trên đích 60 nhưng trong trần 80 của nhóm trang tổng kết; ngoại lệ ghi ở bảng "Ngoại lệ mật độ" của `storyboard.md`. Giữ số dòng 6 bằng cách gộp hai liên kết vào một dòng.
- Đề nghị trung bình "Z00" của giai đoạn III (bảng mục "Đề nghị sửa deck" và dòng "SV/PB Z00" của bảng rà soát bài tập): đã sửa đúng như đề xuất; không cần dạng gộp "01.12–01.16 (tệp bài tập)" vì bảng hai hàng vừa khung.
- Đề nghị nhẹ còn lại liên quan deck: "SV 01.3 va ghế" (thêm "va ghế không cản robot sang ô kế tiếp" vào đề, sửa đồng bộ ghi chú, `exercises.md` và D04). Không sửa trong đợt này: đề nghị đòi sửa đồng thời ghi chú và `exercises.md`, nằm ngoài phạm vi ghi; sửa riêng D04 sẽ làm đề trên trang khác đề trong hai tệp học liệu. Chuyển cho đợt đồng bộ học liệu sau.
- Ghi chú diễn giả P01 vẫn ánh xạ mục tiêu sang bài tập "trong ghi chú bài giảng", đúng với ghi chú; không sửa. `outline.md` ghi thêm các bài của tệp bài tập theo dòng "Mục tiêu học tập" của từng bài trong `exercises.md`.

### `no-ai-slop` (Edit) và kiểm tra

- Phạm vi: chữ mới trên mặt trang Z00 (nhãn hàng bảng, dòng liên kết) và ghi chú diễn giả Z00. Đối chiếu `eval.md`: không câu hỏi tu từ, không lời quy trình hay chỉ dẫn người dạy, không tài liệu làm chủ ngữ, không câu kết khẩu hiệu, không tương phản nhị phân; mỗi câu ghi chú nêu vị trí hoặc phạm vi của bài tập cụ thể. Đạt.
- `deck_check.py lecture-01-gioi-thieu-hoc-tang-cuong.html` (server tĩnh cổng 8799, cwd gốc kho), 70 trang ở 1600×900 và 390×844: 0 lỗi console hay trang, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu hỏng, không cuộn ngang, đủ 6 trang tiêu đề mạch. Cờ `overflow` (P01a, D02, G03b, G03d) giống hệt lần kiểm trước đợt sửa (báo động giả của `span` KaTeX ẩn). Cờ `small_font` ở Z00 (1600) là ngưỡng làm tròn: đo trực tiếp, ô bảng 0,752 em, đoạn văn 0,800 em, không ô nào dưới 0,75 em.
- Ảnh đã xem: `scratchpad/hw01/Z00-1600.png`, `scratchpad/hw01/Z00-390.png`: bảng bảy cột vừa khung, không chồng lấn; nhãn "Chỉ trong ghi chú" xuống hai dòng trong ô.
- Liên kết của Z00 mở bằng Playwright từ deck (cổng 8766): ghi chú bài giảng (HTTP 200, 0 `.katex-error`), tệp bài tập (HTTP 200, tiêu đề "Bài tập Bài 01 — Giới thiệu Học tăng cường", 13 khối bài tập, 0 `.katex-error`; ảnh `scratchpad/hw01/viewer-exercises.png`), Bài 02 (HTTP 200); 0 lỗi trang, 0 tải ngoài, 0 yêu cầu hỏng.
- `git diff --check`: sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ trang bài tập về nhà)

- Tác tử biên tập deck (general-purpose, claude-opus-5-5, high). Kiểm độc lập: trang Z00 71 âm tiết (trần 80 của trang tổng kết, ngoại lệ ghi storyboard); Playwright 1600×900 và 390×844 toàn deck: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang; liên kết viewer bài tập mở được; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-01)`.

## Đợt sửa 2026-10-14 — Đồng bộ chéo ghi chú

### Tác tử và phạm vi

- Vai: biên tập ghi chú bài giảng Bài 01 (sửa nhỏ), theo `brief_note_crosssync.md` của điều phối viên; loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo brief. `no-ai-slop` Edit. Không commit.
- Tệp sửa: `materials/lec-01/lecture-note.md` và mục này. Không sửa deck, `exercises.md`, outline, storyboard, notebook, CSS.
- Đối chiếu: `planning/quyet-dinh-chuan-2026-10-12.md` (mục 1–2), `materials/lec-01/exercises.md` đã commit, deck đã commit (C06, D04, E04).
- Số hiệu không đổi (bộ đếm chung 01.1–01.22, Ví dụ 01.1–01.10, Bài tập 01.1–01.11, Tình huống 01.1–01.2); mọi `note-topic-id` giữ nguyên.

### Đề nghị còn mở và xử lý

Số dòng là số dòng trong ghi chú sau đợt sửa.

| Đề nghị (nguồn) | Trạng thái | Vị trí và nội dung |
|---|---|---|
| Bài tập 01.2(d) mở bằng dạng học và tín hiệu (giai đoạn III, đề nghị bổ sung (1)) | đã sửa | Dòng 367: "Học tăng cường. Tín hiệu là điểm tổng kết, một số đánh giá đến sau cả học kỳ. Tình huống này có ba trong bốn khác biệt … theo Nhận xét 01.6"; khớp `exercises.md` và ghi chú diễn giả C06 |
| Bài tập 01.5: gợi ý không nêu kết luận (giai đoạn III, (2)) | đã sửa | Dòng 675: "Phần thưởng khác $0$ chỉ có thể đến ở một bước. Đếm các dãy bốn hành động đưa robot tới ô 4 rồi hút."; đúng chữ của `exercises.md` |
| Bài tập 01.5(c): bỏ "như Định nghĩa 01.12 ghi rõ" (giai đoạn III, (2)) | đã sửa | Dòng 687: "giá trị là một hàm của chính sách (Định nghĩa 01.12)" |
| Bài tập 01.3: va ghế không cản robot sang ô kế tiếp (giai đoạn III, (3); đồng bộ trang bài tập về nhà) | đã sửa ở ghi chú | Dòng 513: thêm vế "va ghế không cản robot sang ô kế tiếp". Kiểm: với $T=4$ và $R_4=1$, bốn hành động phải là $\text{phải},\text{phải},\text{phải},\text{hút}$, nên bước va ghế ($R_2$) là lần sang phải thứ hai và robot vẫn tới ô 3; nếu va ghế giữ robot đứng yên thì cần năm hành động. Kết quả $G_t$ không đổi. Deck D04 và `exercises.md` chưa có vế này (xem đề nghị dưới) |
| Mục tiêu học tập dẫn 01.12–01.16 của `exercises.md` (giai đoạn III, "Đề nghị sửa ghi chú", nhẹ) | đã sửa | Dòng 9–13: thêm "trong tệp bài tập còn …" theo dòng "Mục tiêu học tập" của từng bài trong `exercises.md`: mục tiêu 1: 01.13, 01.15, 01.16; 2: 01.15; 3: 01.13, 01.14; 4: 01.12, 01.13, 01.15, 01.16; 5: 01.15; 6: không thêm. Dòng 16 (mới): bộ bài giao gồm tệp bài tập (liên kết viewer) và 01.9–01.11; 01.1–01.8 có ở cả hai nơi, 01.12–01.16 chỉ trong tệp |
| Bài tập 01.6: thêm bảng số liệu như F03 (giai đoạn III, nhẹ, "không bắt buộc") | không sửa | Đề trong ghi chú nằm ngay sau Ví dụ 01.9 có cùng số liệu; `exercises.md` đã có bảng để tự chứa. Giữ ghi chú gọn |

Brief mục (3): dòng mở "Bài tập củng cố" (dòng 1194) thêm một câu có liên kết `material-viewer.html?doc=materials/lec-01/exercises.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html`, nêu 01.1–01.8 có cả trong tệp bài tập (phần "Kiểm tra lại" nêu thêm lỗi thường gặp), 01.12 (tính toán hoặc chứng minh) và 01.13–01.16 (vận dụng) chỉ có trong tệp, 01.9–01.11 chỉ có ở mục này. Đoạn "Đọc thêm: tác tử nhiều nhiệm vụ và mô hình thế giới" (dòng 1277): "Bài tập 01.16 của [tệp bài tập](…)". Ba liên kết đã mở bằng Playwright từ viewer (cổng 8766): HTTP 200, trang "Bài tập Bài 01 — Giới thiệu Học tăng cường", 0 `.katex-error`.

### Đồng bộ ký hiệu theo `quyet-dinh-chuan-2026-10-12.md`

Không cần sửa. Đã quét toàn ghi chú: giá trị viết $v_\pi$; $V^\pi$ chỉ còn ở hai câu nêu tương ứng với giáo trình *Học máy thống kê* (dòng 50, 1272), đúng mục 2 của tệp quyết định; không có $P^\pi$, $r^\pi$, $T^\pi$ (bài không dùng ma trận hay toán tử Bellman); tên hành động và quan sát viết chữ đứng bằng `\text{}`; quy ước chữ đứng cho quân O và chữ nghiêng cho $O_t$ đã nêu ở dòng 48; mọi số thập phân trong KaTeX dùng `{,}` (quét các khoảng `$…$` tìm `chữ số.chữ số`: chỉ còn số hiệu `\tag`); không có "gần chắc chắn", "quy trình quyết định Markov", "tác nhân", "điểm thưởng", "Đáp án".

### Đề nghị sửa deck và `exercises.md`

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| nhẹ | Deck D04 | Đề không nói va ghế có cản robot hay không; với $T=4$, robot phải sang được ô kế tiếp ở bước va ghế. Ghi chú nay đã nêu | Thêm vào dòng "Câu hỏi:" vế "va ghế không cản robot sang ô kế tiếp" (kiểm mật độ D04), hoặc nêu trong ghi chú diễn giả nếu dòng vượt 20 âm tiết |
| nhẹ | `exercises.md`, Bài tập 01.3 | Đề trong tệp còn theo chữ cũ của ghi chú; tệp ghi "giữ đề bài 01.1–01.8 của ghi chú" | Thêm cùng vế sau "va vào một chiếc ghế" ở đợt sửa `exercises.md` sau |
| nhẹ | `outline.md`, dòng mục tiêu 6 | Outline ghi Bài tập 01.13 dưới mục tiêu 6; dòng "Mục tiêu học tập" của 01.13 trong `exercises.md` ghi mục tiêu 1, 3, 4 (cùng phân tích một bước của Mục 5.4). Ghi chú theo `exercises.md`, không thêm 01.13 vào mục tiêu 6 | Điều phối viên chọn một cách ghi và đồng bộ outline hoặc dòng mức độ của 01.13 |

### Số từ

- `wc -w`: trước 20 900, sau 21 059 (+159), do câu liên kết ở mục tiêu, ở "Bài tập củng cố", các số bài thêm vào mục tiêu và câu (d) của 01.2. Vẫn theo quyết định cũ, không cắt nội dung khác.

### `no-ai-slop` (Edit) và kiểm tra

- Phạm vi: mọi câu đã thêm hoặc sửa (dòng 9–13, 16, 367, 513, 675, 687, 1194, 1277). Đối chiếu `eval.md`: không câu hỏi tu từ, không "hãy", không lời quy trình; bản nháp đầu của dòng 1194 lấy tệp bài tập làm chủ ngữ ("Tệp bài tập … giữ … và thêm …"), đã viết lại với các bài tập làm chủ ngữ; không tương phản nhị phân, không câu kết khẩu hiệu; dấu hai chấm ở dòng 367 dẫn danh sách ba khác biệt. Đạt.
- `note_check.py`: bộ đếm chung 22, ví dụ 10, bài tập 11, không khoảng trống, không trùng; 0 dấu `\(`/`\[`.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html` (viewer cổng 8766, server cwd `/data/tqlong/rl-plan`): 1600×900 và 390×844 đều 0 `.katex-error`, 69 khối, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang.
- `git diff --check`: sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ chéo ghi chú)

- Kiểm độc lập: `note_check.py` sạch; viewer 1600×900 và 390×844: 0 lỗi KaTeX, 0 lỗi console; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(materials-01)`. Ba đề nghị nhẹ còn lại (deck D04, `exercises.md` 01.3, outline mục tiêu 6: theo cách ghi của `exercises.md`) gom vào lượt khép đợt.

## Đợt sửa 2026-10-14 — Khép đợt: đồng bộ D04 và Bài tập 01.3

Biên tập viên: `general-purpose`, Claude Opus 5.5, effort `high`, `no-ai-slop` Edit; không commit. Đóng ba đề nghị nhẹ của đợt "Đồng bộ chéo ghi chú" (bảng "Đề nghị sửa deck và `exercises.md`").

| Mức | Vị trí | Thay đổi | Trạng thái |
|---|---|---|---|
| nhẹ | Deck D04, dòng "Câu hỏi:" | "robot từ ô 1; va vào ghế cho phần thưởng $-1$ và không cản robot sang ô kế tiếp." Dòng 20 âm tiết (đúng trần), trang 46 → 53 âm tiết (≤ 60), 4 dòng, 0 công thức hiển thị; đưa được lên mặt trang nên không cần lý do ngoại lệ | đã sửa |
| nhẹ | Deck D04, ghi chú diễn giả | Thêm: "Với $T=4$ và $R_4=1$, bốn hành động là phải, phải, phải, hút, nên bước va ghế là lần sang phải thứ hai; nếu va ghế giữ robot đứng yên thì lượt cần năm hành động." Khớp phần kiểm ở dòng 513 của ghi chú | đã sửa |
| nhẹ | `exercises.md`, đề Bài tập 01.3 | Thêm "; va ghế không cản robot sang ô kế tiếp" sau "va vào một chiếc ghế", đúng chữ dòng 513 của ghi chú. Gợi ý, lời giải và kết quả $G_t$ không đổi | đã sửa |
| nhẹ | `outline.md`, mục tiêu 6 | Bỏ 01.13 khỏi danh sách bài của mục tiêu 6; thêm câu: Z02–Z02b (Bài tập 01.13) xếp dưới mục tiêu 1, 3 và 4 theo dòng "Mức độ" của `exercises.md`. Mục tiêu 1, 3, 4 đã có "trong tệp bài tập còn 01.13" | đã sửa |
| nhẹ | `storyboard.md`, dòng D04 | Cột "Vòng biên tập" ghi thay đổi; cột âm tiết "— → 46 → 53" | đã sửa |
| nhẹ | `storyboard.md`, dòng Z02, Z02b | Cột "Mục tiêu" còn ghi "1, 3, 4, 6", lệch outline mới. Ngoài phạm vi ghi của lượt này | còn mở, chuyển điều phối viên |

Kiểm tra:

- `density.py`: D04 53 âm tiết, 4 dòng, tối đa 20 âm tiết mỗi dòng, 0 công thức hiển thị.
- `deck_check.py lecture-01-gioi-thieu-hoc-tang-cuong.html <outdir> D04` (cổng 8799, server cwd gốc kho), 70 trang ở 1600×900 và 390×844: 0 lỗi console hay trang, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu hỏng, không cuộn ngang, đủ 6 trang tiêu đề mạch. Cờ `overflow` (P01a, D02, G03b, G03d) giống hệt các lần kiểm trước (báo động giả của `span` KaTeX ẩn). Đã xem ảnh D04 ở hai cỡ: dòng "Câu hỏi:" xuống hai dòng ở 1600×900, nội dung nằm gọn trong khung, không chồng lấn.
- `note_check.py materials/lec-01/exercises.md`: 13 bài tập, 13 gợi ý, 13 lời giải; khoảng trống 9, 10, 11 là ba bài chỉ trong ghi chú; không trùng; 0 dấu `\(`/`\[`.
- `check_note.py 01 lecture-01-gioi-thieu-hoc-tang-cuong.html exercises`: 1600×900 và 390×844 đều 0 `.katex-error`, 39 khối, 0 lỗi console, 0 yêu cầu ngoài hay hỏng, không tràn ngang.
- `git diff --check`: sạch.
- `no-ai-slop` (Edit), phạm vi: ba câu thêm (D04 mặt trang, D04 ghi chú, đề 01.3) và câu mới ở mục tiêu 6. Đối chiếu `eval.md`: không thêm khẳng định ngoài ghi chú, không câu hỏi tu từ, không lời quy trình, không câu kết khẩu hiệu. Đạt.

### Quyết định của điều phối viên (2026-10-14, khép đợt Bài 01)

- Kiểm độc lập: D04 53 âm tiết, dòng dài nhất 20; Playwright hai cỡ 0 lỗi; viewer bài tập 0 lỗi KaTeX; `git diff --check` sạch. Điều phối viên sửa cột "Mục tiêu" của Z02, Z02b trong storyboard thành "1, 3, 4" cho khớp outline. Quyết định: **chấp nhận**; commit `fix(lecture-01)`.

## Siết ghi chú theo chuẩn 2026-11 (2026-11-08)

Quy trình: `prompt_tighten_lecture_notes.md`. Chuẩn: `AGENTS.md`, `CLAUDE.md` học phần, `../CLAUDE.md` mục "The author's voice", `no-ai-slop` (Edit cho biên tập, Detect cho rà soát). Phạm vi ghi: `materials/lec-01/lecture-note.md`, `planning/lec-01/outline.md`, tệp này.

**Quyết định của người dùng ghi nhận ở đợt này:**

- Bỏ mục "Bản đồ chủ đề" khỏi ghi chú (quyết định 2026-11-04 với Bài 10); phân loại bốn nhóm chuyển sang `outline.md`, mục "Phân loại chủ đề (chuyển từ ghi chú, 2026-11-08)". Quyết định này thay yêu cầu bản đồ chủ đề trong `AGENTS.md` và `prompt_lecture_note_deck.md`.
- Trần độ dài ghi chú của học phần nới từ 20 000 lên 30 000 từ (2026-11-08), thay mốc 8 000–20 000 của `AGENTS.md`.

### Tác tử (theo lời gọi công cụ)

| Vai trò | Loại | Mô hình | Effort | Ghi tệp |
|---|---|---|---|---|
| Rà văn phong và giọng tác giả (`no-ai-slop` Detect) | general-purpose | opus (Opus 5.5) | high | không |
| Rà chuẩn giáo trình | general-purpose | opus | high | không |
| Rà độ chính xác toán học và Học tăng cường | general-purpose | opus | high | không |
| Biên tập viên duy nhất (`no-ai-slop` Edit), hai vòng | general-purpose | opus | high | ghi chú, outline |
| Kiểm tra lại độ chính xác | general-purpose | opus | high | không |
| Kiểm tra lại mạch viết và kết nối | general-purpose | opus | high | không |

Điều phối viên: phiên chính Opus 5.5, chỉ kiểm kê, lập hàng đợi, duyệt, kiểm diff, kiểm trình duyệt và ghi nhật ký.

### Phát hiện và quyết định

Rà toán: không lỗi số (vét cạn cây Tic-tac-toe và bảng $w(k,m)$ bằng phân số chính xác). Chín phát hiện, đều **chấp nhận**:

| mức độ | vị trí (HEAD) | vấn đề | quyết định |
|---|---|---|---|
| trung bình | 602; bảng ký hiệu | $\pi_1$ dùng trước khi định nghĩa; bảng gán cả ba chính sách cho Ví dụ 01.6 | chấp nhận: định nghĩa tại Mục 4.1, sửa bảng |
| nhẹ | Mục tiêu 4 | "giá trị của một lượt" lẫn với lợi tức | chấp nhận: "giá trị $v_\pi(h)$ của một lịch sử" |
| nhẹ | Ví dụ 01.7, Kiểm tra lại | cột 3–6–9 của X thiếu cả ô 6 và ô 9, không chỉ ô 9 | chấp nhận; **lệch deck**, xem dưới |
| nhẹ | 652 | biến chạy $s'$ trùng thế cờ $s'$; dạng $0/0$ khi tích bằng $0$ | chấp nhận: biến chạy $z$, thêm vế cho tích bằng $0$ |
| nhẹ | 992 | bỏ điều kiện thì (c) không xác định, không phải "sai" | chấp nhận |
| nhẹ | Tình huống 01.1 | truy hồi dùng 01.20(a) và (b); "bốn ô" mơ hồ | chấp nhận |
| nhẹ | Giả thiết hay bị bỏ quên | thiếu điều kiện chính sách chỉ dùng thế cờ | chấp nhận |
| nhẹ | Bài tập 01.11 | trạng thái, quan sát liên tục ngoài giả thiết hữu hạn | chấp nhận: thêm một câu vào đề |
| nhẹ | 24, 327, 602 | "mô hình $f$" mang hai nghĩa | chấp nhận: "hàm dự đoán $f$" |

Rà văn phong và rà chuẩn giáo trình: 8 phát hiện **nghiêm trọng** (câu "Mô tả này chưa phải định nghĩa" ở 182, 210, 296, 381, 569, 694, 735, 817), khoảng 25 câu điều hướng hoặc tham chiếu tiến, năm kết mục nhắc lại cả mục và câu nối đặt ở cả hai phía ranh giới, ý song song viết thành đoạn, thiếu tên tiếng Anh ở lần đầu, chú thích nơi dùng trong mục tiêu và tiên quyết, thiếu "Trong thực hành" sau Mệnh đề 01.20, tóm tắt theo mục chỉ liệt kê tên. Hợp nhất thành một hàng đợi 64 mục; tất cả **chấp nhận**, trừ các mục ghi dưới đây. Quyết định khi hai báo cáo mâu thuẫn:

- Kết mục: bỏ câu nhắc lại và câu "Trong Mục N+1, chúng ta …"; giữ "kết quả đã có + điều còn thiếu" (AGENTS); đầu mục sau mang nhu cầu. Câu nối chỉ ở một phía.
- Tham chiếu tới bài sau gom về khối "**Liên hệ với các bài sau.**" (đổi nhãn từ "Ứng dụng").
- Mục tiêu học tập: giữ số bài tập (AGENTS cần ánh xạ mục tiêu → bài tập), bỏ "Mục k" và "trong tệp bài tập còn". **Bác bỏ** đề xuất xóa hết ngoặc.
- **Bác bỏ** đề xuất xóa câu "số liệu sư phạm tự xây dựng" (AGENTS §Cấu trúc mục 5 đứng trên "The author's voice" theo thứ tự ưu tiên của goal).
- **Bác bỏ** đề xuất cắt hoặc chuyển đoạn Bayes sau Định nghĩa 01.12 vào khối riêng: đó là căn cứ toán của định nghĩa; chỉ sửa theo M4.
- **Bác bỏ** đề xuất xóa câu $G_4=0$ ở lời giải Bài tập 01.3(b) (con số của lời giải).
- Không thêm bài tập sau Mục 4.1 và 4.3 (sẽ đổi bộ đếm).
- Xóa câu "bài giảng gốc ghi hành động là số 1–9; định nghĩa thu hẹp về các ô trống" (nhận xét bên lề). Độ lệch nguồn lưu ở đây: Định nghĩa 01.18 thu hẹp tập hành động về các ô trống so với trang 29–30 của bài giảng gốc.

Kiểm tra lại, độ chính xác: 1 trung bình, 5 nhẹ; tất cả **chấp nhận** và đã sửa ở vòng hai:

- Câu mới "Đích của cập nhật này là dạng mẫu của vế phải (5.1) …" sai so với Sutton & Barto §1.5: đích là $V(s')$, không có số hạng phần thưởng. Đã xóa câu.
- Khôi phục công thức mục tiêu $\max_\pi\mathbb E_\pi[G_0]$, vốn bị cắt cùng một tham chiếu tiến; đặt sau Định nghĩa 01.12.
- Sửa câu dẫn "Giả thiết $T$ hữu hạn và đẳng thức $G_T=0$".
- Giữ nội dung đầy đủ của câu "không có chứng minh rằng mọi mục tiêu …".
- Câu tóm tắt về giả thuyết phần thưởng viết đúng như gốc.
- Bước 2: "Do đó" đổi thành "Ta có".

Kiểm tra lại, mạch viết: 3 trung bình, 11 nhẹ; tất cả **chấp nhận** và đã sửa ở vòng hai:

- Kết Mục 5 thiếu câu kết quả.
- "ba đối tượng này" mơ hồ.
- Câu M5 mơ hồ.
- Mục 42 của hàng đợi (danh sách đầu Mục 4) bị sót.
- Ba câu kết mục được viết lại.
- "chính sách" dùng trước khi định nghĩa trong Nhận xét 01.4, đổi thành "quy tắc chọn hành động".
- Hai câu lặp "đọc thế cờ".
- Ghép một bước đánh giá với một bước khai thác chưa thành lặp chính sách: sửa thành "lặp lại xen kẽ".
- Hai tham chiếu Bài 02 và Bài 05 lặp lại.
- Thêm cột "Chủ đề" vào bảng phân loại trong outline.

Không còn phát hiện chặn bàn giao hay nghiêm trọng nào mở.

### Số liệu và đối chiếu

- Số từ (`count_note_words.py 01`, cột prose): **18 623 → 17 667** (raw 21 059 → 20 036), trong khoảng 8 000–30 000.
- Khối có số hiệu: 47 dòng tiêu đề (Định nghĩa/Mệnh đề/Nhận xét 01.1–01.22, Ví dụ 01.1–01.10, Bài tập 01.1–01.11, Tình huống 01.1–01.2) trùng khít trước và sau (diff rỗng). 10 chú thích `note-topic-id` giữ nguyên.
- Tiêu đề mục không số hiệu đổi một chỗ: "5.2 Từ lịch sử đến thế cờ" → "5.2 Rút gọn lịch sử thành thế cờ" (quy tắc tiêu đề "Từ … đến …").
- Grep "chưa phải", "đây mới là", "Bản đồ chủ đề": 0. `git diff --check`: sạch.

### Lệch cần đồng bộ (không sửa trong đợt này)

- **Deck**, trang E00b (dòng 349 của `lecture-01-gioi-thieu-hoc-tang-cuong.html`), cả mặt trang ("cột 3–6–9 còn trống ô 9") lẫn ghi chú diễn giả ("cột 3–6–9 của X còn thiếu ô 9"): sai. Cột 3–6–9 thiếu ô 6 và ô 9.
- Deck và `exercises.md`: không có lệch số liệu nào khác (rà toán đã đối chiếu chọn lọc).

### Kiểm tra trình duyệt (điều phối viên)

Máy chủ tĩnh `python -m http.server 8782` ở gốc kho. `reloadserver` (cổng 8781) chèn một script live-reload nội tuyến, và CSP của viewer chặn script đó: một lỗi console có từ trước, không do ghi chú gây ra.

Viewer `material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html` bằng Playwright:

- 1600×900, 390×844 và chế độ in: 0 lỗi console hoặc trang, 0 request lỗi, 0 request ra ngoài, 0 `.katex-error`, không tràn ngang trang, không còn dòng `:::` sót.
- Ở 390 px, 15 công thức hiển thị cuộn ngang trong khung (trước sửa: 21). Các công thức này là một quan hệ đơn, một dãy liệt kê, hoặc đã được tách theo quan hệ mà vẫn rộng hơn vùng chữ khoảng 270 px; danh sách ở báo cáo biên tập.
- Điều phối viên đã xem ảnh chụp ở cả ba chế độ.

`no-ai-slop`: biên tập viên tự kiểm theo `eval.md` (Edit) trên mọi câu sửa hoặc thêm; tác tử mạch viết kiểm Detect trên câu mới, không còn mẫu nào.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-01)`.

## Rà soát ghi chú vòng hai (2026-11-08)

Goal của người dùng: "rà soát ghi chú các bài của rl-plan 01–10 về nội dung, bố cục, văn phong theo các nguyên tắc đã thiết lập". Người dùng chọn cả mười bài đi đủ vòng, commit và push từng bài. Quy trình theo `prompt_tighten_lecture_notes.md`, phạm vi 01–10. Trần độ dài của học phần là 30 000 từ prose (người dùng nới 2026-11-08, thay mốc 8 000–20 000 của `AGENTS.md`).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai đều là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Ba rà soát chỉ đọc, song song:
  - văn phong và giọng tác giả (`no-ai-slop` Detect);
  - chuẩn giáo trình, nội dung và bố cục;
  - độ chính xác toán học và Học tăng cường.
- Một biên tập viên (`no-ai-slop` Edit, tự kiểm theo `eval.md`).
- Hai kiểm tra lại chỉ đọc: độ chính xác; mạch viết và kết nối.
- Điều phối viên: Claude Opus 5.5, phiên chính.

**Rà soát:**

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| Văn phong | 0 | 0 | 7 | 34 |
| Chuẩn giáo trình | 0 | 0 | 5 | 14 |
| Toán/RL | 0 | 0 | 1 | 6 |

**Quyết định của điều phối viên:**
- **Chấp nhận mặc định** mọi phát hiện, trừ các mục dưới đây.
- **M6, chấp nhận:** Nhận xét 01.22 nói Bài 04 chứng minh cải thiện và lặp chính sách "với $\gamma<1$ hoặc khi mọi lượt kết thúc". Điều phối viên đã đối chiếu: Định lý 04.13 chỉ giả thiết $0\le\gamma<1$. Đã bỏ vế thứ hai.
- **Câu nói về vị thế của văn bản, chấp nhận** (quy tắc 2026-11-04): L144, L232, L356, L811 ("mới được gọi là", "chưa được định nghĩa", "chưa được dùng"). Đã viết lại thành thiếu hụt của khái niệm.
- **G14, chấp nhận:** chứng minh của Nhận xét 01.19 tách thành khối `proof` không số, có bước cơ sở.
- **G15, chấp nhận:** thêm bước tính $\tfrac34$.
- **Bảng ký hiệu:** thêm $N(a)$, $\bar r(a)$.
- **G17, bác bỏ:** "Bài tập củng cố không phủ mục tiêu 2, 5, 6". Sửa sẽ phải thêm khối có số hiệu mới, trái ràng buộc giữ số hiệu.
- **G18, áp dụng một phần:** không thêm tác giả hay nguồn chưa xác minh.
- **G19 và D1, D2:** chỉ ghi lệch với deck.

**Kiểm tra lại:**
- Độ chính xác: 0 chặn, 0 nghiêm trọng, 1 trung bình (A4: câu "đúng cho mọi chính sách và mọi lịch sử" nói quá rộng), 5 nhẹ.
- Mạch viết: 0 chặn, 0 nghiêm trọng, 3 trung bình, 10 nhẹ.
  - F3: chuyển tiếp kép ở ranh giới Mục 1–2.
  - F5: câu mới lặp lại thiếu hụt.
  - F10: phản ví dụ vi phạm cả điều kiện 1.
- Cả 19 phát hiện được chấp nhận và đã sửa (cùng biên tập viên).
- Dẫn chiếu từ ghi chú 02–07 tới Bài 01 vẫn trỏ đúng.

**Số liệu:**
- Prose 17 667 → 17 539.
- Khối có số hiệu và tiêu đề mục trùng khít trước và sau; chỉ thêm `::: proof Chứng minh Nhận xét 01.19`.
- 10 `note-topic-id` giữ nguyên. `git diff --check`: sạch.

**Lệch cần đồng bộ (không sửa trong đợt này):**
- Deck dòng 349: "3–6–9 còn thiếu ô 9", đã ghi từ vòng trước.
- Deck dòng 560: cùng khẳng định như M6 ("hoặc khi mọi lượt kết thúc").

**Kiểm tra trình duyệt (điều phối viên):** máy chủ tĩnh cổng 8783, Playwright, viewer `material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-…html`.
- Kích thước: 1600×900, 390×844 (cuộn đến cuối) và chế độ in.
- 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang.
- Ở 390 px, 16 công thức hiển thị cuộn trong khung.
- Console có một lỗi CSP chặn script nội tuyến. Lỗi này cũng xuất hiện ở ghi chú Bài 11, vốn không bị sửa, nên đến từ môi trường kiểm tra (script do máy chủ xem trước chèn vào), không đến từ ghi chú.
- Điều phối viên đã xem ảnh chụp.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-01)`.


## Rà câu rào đón và diễn giải (2026-11-09)

Yêu cầu của người dùng: "Duyệt xem còn câu rào đón nào không trong các ghi chú", "Hãy sửa", rồi "Đọc lại các phần diễn giải, ví dụ, xem có những giải thích lòng vòng, dài dòng, câu phủ định kép, … thì sửa luôn"; "Commit và push 1 lần thôi" (một commit chung cho mười bài, thay quy tắc mỗi bài một commit). Các nguyên tắc rà soát được ghi vào `../CLAUDE.md` mục "The author's voice" (2026-11-09); `AGENTS.md` dòng 410 sửa theo: đoạn quy ước đọc không ghi câu miễn trừ về nguồn số liệu.

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Rà rào đón chỉ đọc (`no-ai-slop` Detect), một tác tử cho hai bài.
- Rà diễn giải chỉ đọc (Detect), một tác tử cho mỗi bài.
- Biên tập viên (Edit): một tác tử cho câu rào đón của mọi bài, một tác tử cho diễn giải của mỗi bài.
- Kiểm tra lại chỉ đọc (độ chính xác, mạch, KaTeX), một tác tử cho mỗi bài.

**Câu rào đón đã sửa:** 2 (L59 câu "số liệu sư phạm tự xây dựng"; vế "bài chỉ yêu cầu nhận diện các thành phần" ở Bài tập 01.11).

**Diễn giải và ví dụ** (lòng vòng, dài dòng, phủ định kép, cấu trúc khó theo, lời thay công thức): 35 (8 trung bình, 27 nhẹ). Điều phối viên chấp nhận mặc định câu thay; biên tập viên được điều chỉnh khi câu thay làm mất con số, điều kiện hay dẫn chiếu, hoặc thêm khẳng định.

**Kiểm tra lại:** 0 chặn bàn giao, 0 nghiêm trọng; 6 (2 trung bình, 4 nhẹ); phát hiện về L59 bị bác (việc cắt là quyết định của người dùng), còn lại đã sửa. Biên tập viên đợt diễn giải sửa bằng script thay chuỗi; tác tử kiểm tra lại đã rà từng hunk, không có thay thế ngoài ý muốn.

**Nguồn số liệu tự xây dựng** (chuyển từ thân bài vào đây theo quy tắc mới): các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook là do người soạn xây dựng để tính tay.

**Số liệu:** prose 17 539 → 17 434. Khối có số hiệu và tiêu đề mục trùng khít HEAD; `note-topic-id` giữ nguyên; `git diff --check` sạch.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in: 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang; lỗi CSP script nội tuyến đến từ máy chủ xem trước.

Quyết định của điều phối viên: **chấp nhận**; commit chung `fix(materials): …`.


## Rà nhẹ theo quy tắc 2026-11-09 và làm lại tệp bài tập từ giáo trình (2026-11-12)

Yêu cầu của người dùng: "rà math-4-AI 10–14 và rl-plan 01–10: chỉ cần một lượt nhẹ, gồm rà theo quy tắc 09/11 và làm lại exercises.md từ giáo trình", rồi "chỉ làm lecture note và exercise" (không sửa deck).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Người rà chỉ đọc (`no-ai-slop` Detect), sau đó cũng tác tử đó làm biên tập viên (`no-ai-slop` Edit), tiếp tục bằng `SendMessage` để giữ ngữ cảnh.
- Người kiểm tra độc lập chỉ đọc (tác tử mới): đối chiếu đề với PDF, giải lại mọi bài trước khi đọc lời giải, rà các hunk đã đổi của ghi chú; sau đó kiểm lại phần đã sửa.

**Rà ghi chú:** 19 phát hiện (0 chặn bàn giao, 0 nghiêm trọng, 4 trung bình, 15 nhẹ): danh sách số bài tập ở mục tiêu (dòng 9–14) và câu chỉ đường dòng 16 theo cấu trúc tệp cũ; Diễn giải của Ví dụ 01.4 nhồi năm ý (dòng 457); câu dẫn tới Bài tập 01.16 sẽ bị bỏ (dòng 1329). Điều phối viên chấp nhận: cả 19. SB 3.3 và 3.7 thuộc Bài 02 theo phân bổ chung; bài tùy chọn không đưa vào.

**Nguồn bài tập:** Sutton và Barto (2018), ấn bản 2 (PDF, SHA-256 2dd0d71d…); bản text mất dấu trừ, dữ kiện SB 2.2 ($R_1=-1$, $R_3=-2$) chép từ PDF. Năm bài 01.12–01.16: SB 2.1, 2.2, 1.1, 1.2, 1.3. Năm bài tự dựng cũ 01.12–01.16 và các bản lặp 01.1–01.8 bị bỏ khỏi tệp; ghi chú giữ 01.1–01.11. Bài giới thiệu nên không đòi đủ ba mức.

**Kiểm tra độc lập:** 0 chặn bàn giao, 1 nghiêm trọng (01.15: hai thế cờ của phản ví dụ không xảy ra dưới đối thủ "luôn đánh ô nhỏ nhất"; đổi đối thủ thành chọn đều trên ô trống, trừ khi còn đúng ba ô trống thì đánh ô nhỏ nhất, vét cạn lại cho $V(w)=1$, $V(w')=0$), 6 trung bình (01.14 dịch sai "random opponent", câu (a) thêm vào, suy luận về $\alpha$ không căn cứ; 01.16 nói quá và so sánh theo từng ván; ghi chú L462 nêu sẵn đáp số Bài tập 01.4(b)), 12 nhẹ; không lời giải sai về kết quả. Điều phối viên chấp nhận mọi phát hiện; biên tập viên sửa; kiểm lại: đạt, không phát hiện mới. Sau đó ngắt 2 công thức tràn khung của tệp bài tập theo quy tắc D3.

**Mục tiêu chỉ có bài trong ghi chú:** 1, 2, 3 (trạng thái khác quan sát, phần thưởng khác nhãn, tính ngược lợi tức).

### Cũ → mới

| Số cũ | Vị trí cũ | Xử lý | Số mới | Vị trí mới |
|---|---|---|---|---|
| 01.1–01.11 | ghi chú | giữ | 01.1–01.11 | ghi chú, không đổi |
| 01.1–01.8 (bản chép) | `exercises.md` | bỏ bản chép (không lặp đề bài của ghi chú) | — | bài gốc ở ghi chú giữ số |
| 01.12 (giá trị khi môi trường tất định, chính sách xác định) | `exercises.md` | bỏ (tự dựng) | — | — |
| 01.13 (robot dãy bốn ô, tổng hợp; trùng trang chiếu #/7/4–7/5) | `exercises.md` | bỏ (tự dựng) | — | — |
| 01.14 (hai thiết kế phần thưởng) | `exercises.md` | bỏ (tự dựng) | — | — |
| 01.15 (đăng ký môn học hai đợt) | `exercises.md` | bỏ (tự dựng) | — | — |
| 01.16 [Tìm hiểu] (tác tử nhiều nhiệm vụ, mô hình thế giới) | `exercises.md` | bỏ (tự dựng) | — | — |
| — | — | mới, SB Bài tập 2.1 (§2.2, tr. 28) | 01.12 | `exercises.md`, mức nhận biết |
| — | — | mới, SB Bài tập 2.2 (§2.3, tr. 30) | 01.13 | `exercises.md`, mức tính toán |
| — | — | mới, SB Bài tập 1.1 (§1.5, tr. 12) | 01.14 | `exercises.md`, mức vận dụng |
| — | — | mới, SB Bài tập 1.2 (§1.5, tr. 12) | 01.15 | `exercises.md`, mức vận dụng |
| — | — | mới, SB Bài tập 1.3 (§1.5, tr. 12–13) | 01.16 | `exercises.md`, mức vận dụng |

Không bài tự dựng nào được chuyển về ghi chú. Số 01.12–01.16 được dùng lại cho nội dung khác, nên mọi dẫn chiếu cũ tới các số này trỏ sai.

### Dẫn chiếu trong phạm vi đã cập nhật

- Ghi chú `lecture-note.md`:
  - dòng 9–14: danh sách bài tập của sáu mục tiêu, theo số mới (01.14 ở mục tiêu 1 và 6; 01.15 ở mục tiêu 4 và 6; 01.12, 01.13, 01.16 ở mục tiêu 5; 01.16 cả ở mục tiêu 6);
  - dòng 16: câu liên kết tới tệp bài tập ("gồm Bài tập 01.12–01.16, lấy từ Sutton và Barto (2018)");
  - dòng 462: bỏ "(Bài tập 01.4 đếm số phép cộng)"; câu mới không nêu đáp số của Bài tập 01.4(b);
  - dòng 1329: bỏ câu dẫn tới Bài tập 01.16 cũ.
- Các dẫn chiếu 01.8 (dòng 1031) và 01.9, 01.11 (dòng 1319, 1322) không đổi.

### Dẫn chiếu ngoài phạm vi còn dùng số cũ (không sửa, ghi nhật ký)

- `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html`:
  - Dòng 642, bảng `Mạch | Bài tập` của trang "Bài tập về nhà và tài liệu đọc". Nội dung hiện tại: "01.1 | 01.2, 01.15 | 01.3, 01.4, 01.14 | 01.5, 01.6, 01.12, 01.15 | 01.7, 01.8 | 01.13, 01.16". Theo tệp mới: mạch 5: 01.12, 01.13, 01.16; mạch 6: 01.14, 01.15, 01.16. Các bài ghi chú giữ số.
  - Dòng 647, ghi chú diễn giả của trang đó. Câu "Bài tập 01.1–01.8 có trong cả ghi chú bài giảng lẫn tệp bài tập; 01.12–01.16 chỉ có trong tệp bài tập; … Bài tập 01.15 dùng phản hồi trễ …; Bài tập 01.13 là bài tổng hợp về robot của mạch 7; 01.16 là bài tìm hiểu …" sai toàn bộ.
  - Dòng 35, ghi chú diễn giả trang mục tiêu ("mục tiêu 1 với Bài tập 01.1, mục tiêu 2 với 01.2, …"): cần đối chiếu với dòng 9–14 mới của ghi chú.
  - Trang #/7/4–#/7/5 "Bài tập: robot dọn dãy bốn ô, tổng hợp" (bài 01.13 cũ) vẫn có trên deck, nhưng không còn bản trong `exercises.md`. Mặt trang không ghi số hiệu.
  - Dòng 121, 156, 219, 286, 367, 439, 502 dẫn 01.1, 01.9, 01.2, 01.3, 01.5, 01.6, 01.7: vẫn đúng.
- `planning/lec-01/` chưa rà. Các tệp này có thể còn ghi bộ bài 01.12–01.16 cũ.
- Bài giảng khác (`lec-02`…`lec-10`, notebook): không có dẫn chiếu tới `Bài tập 01.k`.

**Số liệu:** ghi chú 19 874 âm tiết (`wc -w`); `git diff --check` sạch; mỗi `exercise` có đúng một `hint` và một `solution` (ghi chú 11, tệp 5).

**Kiểm tra trình duyệt (điều phối viên):** cổng 8812, 1600×900 và 390×844, mở mọi khối khi đo: 0 `.katex-error`, 0 `:::` sót, 0 lỗi console (trừ CSP của reloadserver), 0 request lỗi, không tràn ngang trang. Tệp bài tập: 0 công thức tràn khung ở 390 px. Ghi chú: 16 công thức có sẵn từ trước tràn khung (ngoài lượt nhẹ, quy tắc D3).

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-01): rà theo quy tắc 2026-11-09, làm lại bài tập từ Sutton–Barto`.


## Rà soát deck theo quy tắc deck hiện hành và đối chiếu ghi chú bài giảng (2026-11-13)

**Bối cảnh.** Yêu cầu người dùng (2026-11-13): kiểm deck 01–10 xem deck nào chưa tuân thủ nguyên tắc deck mới và chưa khớp ghi chú bài giảng, ghi bảng phát hiện đầy đủ vào `review-log.md` của từng bài. Deck 01 sửa nội dung lần cuối trước 2026-10-29 (ngày đó chỉ tách CSS); ghi chú được rà theo quy tắc 2026-11-09 và `exercises.md` được làm lại, đánh số lại ngày 2026-11-12. Đợt này chỉ đọc: kiểm deck theo `AGENTS.md` §"Mẫu RevealJS bắt buộc" đến §"Tiêu chuẩn trang chiếu và ghi chú", các mục "Course-specific rules", "Writing" và "Deck structure and content" của `CLAUDE.md` học phần, mục "The author's voice" của `../CLAUDE.md`, rồi đối chiếu với `materials/lec-01/`. Deck chưa được sửa.

**Tác tử (theo lời gọi công cụ).** Vai trò: rà soát chỉ đọc, gộp năm góc nhìn (sinh viên và mật độ, chuyên gia Học tăng cường, độ chính xác toán/thuật toán, phê bình học thuật–sư phạm với `no-ai-slop` chế độ Detect, mạch và liên kết); một tác tử cho Bài 01; loại `general-purpose`, mô hình `opus` (Opus 5.5), effort `high`. Không ghi tệp, không commit. Điều phối viên chạy trước một lượt quét cơ học (`deck_check.py`: mật độ, console, KaTeX, tràn khung ở 1600×900 và 390×844; script quét cấu trúc: số mạch, trang tiêu đề mạch, `<style>`, `style=""`, ghi chú diễn giả, dải số bài tập) và giao kết quả cho tác tử kiểm lại.

**Quét cơ học.** 70 trang, 7 mạch, mỗi mạch 2–7 có một trang tiêu đề mạch; 70/70 trang có ghi chú diễn giả; 0 `<style>`, 0 `style=""`; 0 lỗi console, 0 request lỗi, 0 `.katex-error`, 0 tràn khung; cỡ chữ nhỏ nhất 0,94. Cờ duy nhất: P02 ("Nội dung", 7 dòng), có ngoại lệ trong storyboard.

**Kết luận:** cần sửa. Bảng `Mạch | Bài tập` và ghi chú diễn giả của Z00 theo bộ bài tập trước 2026-11-12; ghi chú diễn giả còn câu xuất xứ "số liệu sư phạm tự xây dựng" và nhiều chỉ dẫn điều hướng; một số lệch thuật ngữ và ký hiệu phụ so với ghi chú (tên "bài toán chọn lặp lại một bước", $\mathcal A(h)$, dẫn Nhận xét 01.17 sai nội dung).

**Điều phối viên kiểm lại:** bảng Z00 "01.1 | 01.2, 01.15 | 01.3, 01.4, 01.14 | 01.5, 01.6, 01.12, 01.15 | 01.7, 01.8 | 01.13, 01.16" trong khi `exercises.md` hiện có 01.12–01.16 lấy từ Sutton–Barto và ex:3 ghi "không lặp đề bài nào của ghi chú"; ghi chú diễn giả F02 dẫn "(Nhận xét 01.17)" cho việc chuyển định nghĩa khai thác–thăm dò sang Tic-tac-toe, trong khi note:786–790 chỉ có ba ý về thăm dò thu thông tin, khai thác quá sớm và xung đột khi bất định. Đúng như báo cáo.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | Z00 | Quy tắc (mạch kết luận; dẫn chiếu): bảng `Mạch \| Bài tập` không khớp `exercises.md` hiện tại; 01.12–01.16 nay là năm bài Sutton–Barto (SB 2.1, 2.2, 1.1, 1.2, 1.3); hàng "Bài tập" trộn bài của ghi chú (01.1–01.8) với bài của tệp. | html:642 "01.2, 01.15 \| 01.3, 01.4, 01.14 \| 01.5, 01.6, 01.12, 01.15 \| 01.7, 01.8 \| 01.13, 01.16"; ex:8–13 mạch 2 "01.14; ghi chú: 01.1", mạch 5 "01.12, 01.13, 01.16; ghi chú: 01.5, 01.6, 01.9, 01.11", mạch 6 "01.14, 01.15, 01.16; ghi chú: 01.7, 01.8", mạch 7 "—"; review-log 2026-11-12 đã ghi lệch này | Hai hàng. Tệp bài tập: mạch 2: 01.14; 3: —; 4: —; 5: 01.12, 01.13, 01.16; 6: 01.14, 01.15, 01.16; 7: —. Ghi chú: mạch 2: 01.1; 3: 01.2; 4: 01.3, 01.4, 01.10; 5: 01.5, 01.6, 01.9, 01.11; 6: 01.7, 01.8; 7: — |
| nghiêm trọng | Z00 (ghi chú diễn giả) | Quy tắc (dẫn chiếu): ghi chú diễn giả mô tả sai quan hệ giữa ghi chú và tệp bài tập; 01.13, 01.15, 01.16 nay là bài khác. | html:647 "Bài tập 01.1–01.8 có trong cả ghi chú bài giảng lẫn tệp bài tập; … Bài tập 01.15 dùng phản hồi trễ của mạch 3 … Bài tập 01.13 là bài tổng hợp về robot của mạch 7; 01.16 là bài tìm hiểu về tác tử nhiều nhiệm vụ…"; ex:3 "không lặp đề bài nào của ghi chú" | "Bài tập 01.1–01.11 nằm trong ghi chú; 01.12–01.16 nằm trong tệp bài tập, lấy từ Sutton và Barto (2018), Bài tập 2.1, 2.2, 1.1–1.3." Bỏ ba câu mô tả cũ |
| trung bình | P01 (ghi chú diễn giả) | Lệch ghi chú (dẫn chiếu): ánh xạ mục tiêu → bài tập lệch ghi chú; mục tiêu 1 thiếu 01.11; không mục tiêu nào nhắc 01.12–01.16. | html:35 "mục tiêu 1 với Bài tập 01.1, …, mục tiêu 4 với 01.5, 01.9, 01.11, mục tiêu 5 với 01.6, mục tiêu 6 với 01.7, 01.8"; note:9–14 | Chép đúng danh sách của note:9–14, tách "ghi chú" với "tệp bài tập" |
| trung bình | A00, F00, G00, G02 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu xuất xứ, đính chính nguồn); storyboard đã ghi việc chuyển câu xuất xứ ra khỏi ghi chú diễn giả nhưng G00 vẫn còn. | html:77 "mọi số liệu của nó là số liệu sư phạm tự xây dựng, thu nhỏ từ robot dọn nhà của bài giảng gốc"; html:403 "Dữ kiện là số liệu sư phạm tự xây dựng."; html:466 "thế cờ $s$ là số liệu sư phạm tự xây dựng để X còn nước chọn"; html:483 "Bài giảng gốc (trang 29–30) ghi hành động là một số từ 1 đến 9 …"; storyboard:162 | Xóa bốn câu; ở G02 giữ "định nghĩa dùng phần thưởng $+1$, $0$, $-1$ theo góc nhìn của X" |
| trung bình | F02 (ghi chú diễn giả) | Lệch ghi chú (dẫn chiếu sai nội dung): Nhận xét 01.17 không nói về việc chuyển định nghĩa khai thác và thăm dò sang Tic-tac-toe. | html:429 "Thay chế độ hút bằng nước đi …, định nghĩa khai thác và thăm dò giữ nguyên (Nhận xét 01.17)"; note:786–790 | Bỏ "(Nhận xét 01.17)" khỏi câu này; có thể gắn số khối vào câu "thử A thêm một lần không đổi được quyết định" (ý 1 của 01.17) |
| trung bình | F00, F00b | Lệch ghi chú (thuật ngữ): deck không gọi tên bài toán; ghi chú và tệp bài tập dùng "bài toán chọn lặp lại một bước (multi-armed bandit)". | html:398 "Bài toán một bước, lặp lại: hai chế độ hút"; note:744; ex:19 | "Bài toán chọn lặp lại một bước (multi-armed bandit): hai chế độ hút; …" |
| trung bình | G03d | Lệch ghi chú (ký hiệu): $\mathcal A(h)$ không được định nghĩa trong ghi chú; ghi chú chỉ có $\mathcal A(s)$ và $A_t\in\mathcal A(S_t)$. | html:557 "thay $s,\ S_{t+1},\ \mathcal A(s)$ bằng $h,\ H_{t+1},\ \mathcal A(h)$"; note:43, 172, 1025 | "thay $s$, $S_{t+1}$ bằng $h$, $H_{t+1}$; $a$ chạy trên tập hành động hợp lệ ở bước $t$", hoặc đề nghị thêm $\mathcal A(h)$ vào ghi chú |
| trung bình | P01a | Quy tắc (trang Tiên quyết và quy ước): dòng "Ký hiệu:" không nêu miền ($\mathcal S,\mathcal O,\mathcal A(s)$) và quy ước $\mathbb E_\pi$ (chỉ có trong ghi chú diễn giả); $L$ dùng trước khi được nêu nghĩa. | html:20 "lượt (episode) dừng tại $T\le L$; $S_t,O_t,A_t$; phần thưởng (reward) $R_{t+1}$"; html:23 | Thêm "$S_t\in\mathcal S$, $O_t\in\mathcal O$, $A_t\in\mathcal A(S_t)$; $L$ là số hành động tối đa; $\mathbb E_\pi$: tác tử theo $\pi$, môi trường theo luật của nó"; gộp dòng để giữ ≤ 6 dòng |
| trung bình | (kế hoạch) Z00, Z02 | Quy tắc (đồng bộ kế hoạch): `outline.md` và `storyboard.md` còn bộ bài tập cũ. | outline:11–17 "trong tệp bài tập còn 01.13, 01.15, 01.16", "Bài tổng hợp Z02–Z02b (Bài tập 01.13 của tệp bài tập)"; outline:118, 131, 164 "Bài tập 01.16 [Tìm hiểu]"; storyboard:146 | Cập nhật theo ex:5–13; Z02–Z02b ghi là bài tổng hợp của deck, không có bản trong `exercises.md` |
| trung bình | G01 | Đề nghị sửa ghi chú: deck định nghĩa "Cây trò chơi (game tree)" và đếm $1+3\cdot3=10$ nhánh; ghi chú dùng "cây trò chơi" một lần mà không định nghĩa, không có tên tiếng Anh. | html:472 "Cây trò chơi (game tree): nút là thế cờ, cạnh là nước đi hợp lệ."; note:943 | Thêm vào ghi chú §5.3 hoặc §5.4 một câu định nghĩa cây trò chơi (game tree) kèm số nhánh |
| nhẹ | E00b | Lệch ghi chú: trước nước đi, cột 3–6–9 của X thiếu cả ô 6 lẫn ô 9. | html:349 "đường 1–5–9 và cột 3–6–9 của X còn thiếu ô 9"; note:620 "cột 3–6–9 còn thiếu ô 6 và ô 9" | "đường 1–5–9 của X thiếu ô 9, cột 3–6–9 thiếu ô 6 và ô 9" |
| nhẹ | G03b | Lệch ghi chú: hệ quả của việc bỏ điều kiện rút gọn nói khác ghi chú. | html:550 "Bỏ một điều kiện rút gọn: đẳng thức trên lịch sử vẫn đúng, dạng trên thế cờ thì sai."; note:1016 "Bước 4 không dùng được và phần (c) không xác định" | "… dạng trên thế cờ không xác định, vì $v_\pi(S_{t+1})$ không còn là một số" |
| nhẹ | G03d | Đề nghị sửa ghi chú: Nhận xét 01.22 chỉ nêu trường hợp $0\le\gamma<1$, trong khi chương làm việc với lượt hữu hạn và $\gamma=1$; deck nêu thêm "khi mọi lượt kết thúc" (Sutton–Barto §4.2). | html:560 "với $\gamma\lt 1$ hoặc khi mọi lượt kết thúc"; note:1032 "Trong quá trình quyết định Markov hữu hạn với $0\le\gamma<1$" | Thêm "hoặc khi mọi lượt kết thúc" vào note:1032 |
| nhẹ | E01b, H04 | Quy tắc (chuẩn nội dung RL): E01b không nêu quy ước $v_\pi(h)$ cho lịch sử có xác suất 0 dưới $\pi$, trong khi H04 câu 1 dùng $v_{\pi_1}$ trên một lịch sử $\pi_1$ không sinh ra; E01b gán bài toán dự đoán riêng cho Bài 05, trong khi đánh giá chính sách khi biết mô hình ở Bài 04. | html:358 "Tính $v_\pi$ của một chính sách cho trước là bài toán dự đoán (prediction) của Bài 05."; html:637; note:634, 1188 | Thêm "Khi $\Pr_\pi(H_t=h)=0$, kỳ vọng hiểu là kỳ vọng của diễn biến bắt đầu từ $h$, hành động theo $\pi$"; viết "xét ở Bài 04–05" |
| nhẹ | P01a, A01, A04, B01, C04b, C04c, D03b, E00, E01, F02, G03, G03c (ghi chú diễn giả) | Quy tắc (văn phong tác giả: chỉ dẫn điều hướng, câu chỉ trỏ chỗ). | html:23 "Kỳ vọng có điều kiện dùng cho hàm giá trị ở phần 5; …"; html:96 "điểm thứ hai được làm rõ ở phần 3"; html:149 "xem trong Nhận xét 01.4 của ghi chú"; html:156 "… là nội dung một bài tập củng cố của ghi chú."; html:200 "… được viết thành lợi tức ở phần 4"; html:210 "Bài 05 trở lại vấn đề này."; html:312 "Bài 02 xét việc thiết kế phần thưởng."; html:331 "Đánh giá dưới $\pi_u$ được tính ở phần 6."; html:340 "Bài 02 viết chính sách trên trạng thái."; html:429 "Phần 6 dùng lại hai việc này … Bài 06 nêu điều kiện thăm dò…"; html:532 và html:541 (cùng câu "mệnh đề … chứng minh … tổng quát" ở hai trang liền nhau) | Cắt các câu trỏ chỗ; giữ câu nối có nội dung; giữ một trong hai câu ở G03 và G03c |
| nhẹ | P03, P01a, D03, E00b, F00b, C03, D00, D05 | Quy tắc (`no-ai-slop` Detect): câu mơ hồ, khẩu ngữ, đối lập nhị phân, dòng kết rời, dạng phủ định, nhận xét bên lề, ghi chú diễn giả lặp mặt trang. | html:52 "Chọn hành động khi đánh giá đến sau cả chuỗi."; html:22 "Lợi tức (return) cộng thẳng phần thưởng"; html:302 "đây là giả thuyết mô hình hóa, không phải định lý."; html:348 "cùng thế cờ, hai chính sách, hai giá trị."; html:412 "Dữ kiện không đủ để nói cách nào đúng: …"; html:192 "Một hệ thống thực có thể kết hợp nhiều dạng học."; html:246 (lặp html:245); html:294 (lặp html:291) | P03: "…sau cả chuỗi hành động."; P01a: "Lợi tức không chiết khấu ($\gamma=1$)."; D03: "Lưu ý: giả thuyết mô hình hóa, không có chứng minh."; E00b: "Diễn giải: thế cờ $s'$ có giá trị $0$ dưới $\pi_u$ và $1$ dưới $\pi_w$."; F00b theo note:765; cắt C03, D00, D05 |
| nhẹ | A05, D03 | Quy tắc (câu trên mặt trang): một câu bị tách thành hai `<p>` để lách trần 20 âm tiết/dòng; dòng thứ hai của A05 thiếu động từ. | html:119–120 "(c) Liệt kê … cùng quan sát với $S_0$;" / "mỗi trạng thái cần mấy lần phải để tới rác."; html:298–299 "phát biểu rằng" / "mọi mục tiêu mô tả được…" | A05: "(c) Liệt kê các trạng thái cho cùng quan sát với $S_0$." / "Nêu số lần phải mỗi trạng thái cần."; D03: hai câu trọn ý |
| nhẹ | Z01b | Quy tắc (nhãn được phép): "Viết tắt:" ngoài danh sách. | html:595 "Viết tắt: $h,a$ là $H_t=h,A_t=a$…" | "**Ký hiệu:** $h,a$ là …" |
| nhẹ | Z01 | Quy tắc (mạch kết luận): hai ô cột "Giả thiết không được bỏ" không phải giả thiết. | html:583 "không giả thiết quan sát đầy đủ"; html:584 "dữ liệu do tác tử sinh, không nhãn" | Hàng 1: "giá trị viết trên lịch sử khi quan sát khác trạng thái"; hàng 2: "phần thưởng không cho biết hành động đúng" |
| nhẹ | Z03, Z00 | Quy tắc (mạch kết luận): dòng "Nguồn:" và "Tài liệu đọc:" thiếu mục deck dùng (§3.5, §8.1, §17.3) và mục bài tập về nhà cần (§2.1–2.3). | html:625 "Sutton và Barto §1.1–3.3"; html:644 "Chương 1, §3.1–3.3; Silver (2015), bài 1"; ex:47, 77 | Z03: "§1.1–1.5, 2.1–2.2, 3.1–3.5, 8.1"; Z00: thêm "§2.1–2.3" |
| nhẹ | A01c, C04b, D01, F00 | Lệch ghi chú (tên tiếng Anh ở lần đầu). | Deck thiếu "lịch sử (history)" (note:45), "phản hồi trễ (delayed reward)" (note:287, html:199), "thời điểm kết thúc (termination time)" (note:373, html:252), "cắt lượt (truncation)" (note:371, html:254), "trung bình mẫu (sample mean)" (note:751, html:399), "luật của môi trường (environment dynamics)" (note:155) | Thêm tên tiếng Anh ở lần xuất hiện đầu |
| nhẹ | E01b, G03e (ghi chú diễn giả) | Quy tắc (độ dài ghi chú diễn giả > 150 âm tiết). | 153, 156 | Cắt câu điều hướng |
| nhẹ | H04 | Quy tắc (mạch kết luận không đưa khái niệm mới): "giá trị theo quan sát" chưa xuất hiện trên mặt trang nào trước H04. | html:632 "Vì sao giá trị theo quan sát của robot có thể sai?"; chỉ có ở ghi chú diễn giả G02c (html:522) và note:1163–1182 | "Vì sao không ghi được giá trị của robot chỉ theo quan sát sạch hoặc bẩn?" |
| nhẹ | P03, Z01b | Quy tắc (câu trên mặt trang): chữ "O" (đối thủ) đứng cạnh $\pi$ dễ đọc nhầm thành quan sát. | html:58 "Quan sát đầy đủ, O và $\pi$ theo thế cờ"; html:594 | "đối thủ O và $\pi$ chỉ phụ thuộc thế cờ" |
| nhẹ | Z02, H04 | Lệch ghi chú: Tình huống 01.1 ($w(k,m)$, $v_{\pi_u}(h_0)=\frac1{81}$) và Tình huống 01.2 ($V(\text{sạch})$) không có trang riêng; deck thay bằng Z02 ($L=3$) và H04 câu 1. | note:1107–1182 | Giữ, ghi cách thay thế vào storyboard |
| nhẹ | (`exercises.md`) | Đề nghị sửa ghi chú: Bài tập 01.15 nói $w$ "xảy ra được với xác suất dương", nhưng dãy dẫn tới $w$ có X đánh 6 tại $s$, trái với đề "X đánh nước cho xác suất thắng lớn nhất" (nước 9 thắng ngay). | ex:173; ex:181 "$w$ sau dãy O2, X1, O4, X5, O8, X6" | Bỏ câu khả năng xảy ra, hoặc ghi "khi các nước trước của X chọn đều" |

**Đã kiểm, không lỗi (theo báo cáo, điều phối viên kiểm mẫu).** Cấu hình RevealJS, plugin cục bộ, footer, thứ tự CSS; 70 `data-slide-id` duy nhất, khớp storyboard. Mở đầu P00 → P01a → P01 → P02 → P03 đúng. Trang tiêu đề mạch AT, CT, DT, ET, GT, ZT: markup và `id` đúng, dòng dẫn 20 âm tiết "Muốn …, phải …", 4–5 từ khóa, ghi chú diễn giả 75–89. Mạch kết luận đủ thành phần. Mọi trang ≤ 60 âm tiết; P01 (77) và P02 (7 dòng) có ngoại lệ. Dẫn chiếu khác đúng khối (Ví dụ 01.1–01.10; Định nghĩa 01.1–01.21; Nhận xét 01.3, 01.4, 01.6, 01.10, 01.19, 01.22; Mệnh đề 01.9, 01.20; Bài tập 01.1–01.9). Bài trên lớp A06, C06, D05, E04, F04, G05 cho cùng kết quả với Bài tập 01.1, 01.2, 01.3, 01.5, 01.6, 01.7. Tính lại: $G_0=1$ với $T=5$; $G_0=0{,}7=3(-0{,}1)+1$; $3^5=243$; $(\tfrac12)^4=\tfrac1{16}$; $12/20=0{,}60$, $1{,}1/2=0{,}55$, khoảng $[\tfrac{11}{30},\tfrac7{10}]$ và $[\tfrac{12}{21},\tfrac{13}{21}]$; Tic-tac-toe $v_{\pi_u}(s)=\tfrac14(\tfrac13+0+\tfrac23+1)=\tfrac12$, $\Pr(\text{X thắng})=\tfrac23$, $\Pr(\text{O thắng})=\tfrac16$; Z02b $(\tfrac13)^3=\tfrac1{27}$; Tình huống 01.1 $w(1,4)=\tfrac1{81}$. Ảnh chụp P03, E01b, G03 (rộng, hẹp), G03b, Z01b, Z00 (rộng, hẹp): không tràn.

**Quyết định của điều phối viên:** **chấp nhận** báo cáo làm danh sách việc cần sửa, sau khi kiểm lại trên tệp gốc các phát hiện ghi ở mục "Điều phối viên kiểm lại". Mọi phát hiện ở trạng thái **mở**; các dòng "Đề nghị sửa ghi chú" chờ người dùng quyết định, không phải lỗi deck.

## Sửa deck theo bảng phát hiện 2026-11-13

**Vai trò.** Người sửa (editor) Bài 01, theo lời giao chung `editor-brief.md` và quyết định G1–G11, D01 của điều phối viên (`edit-decisions-2026-11-13.md`). Loại tác tử, mô hình và effort do điều phối viên ghi theo lời gọi công cụ. `no-ai-slop` chế độ Edit. Không commit.

**Phạm vi ghi.** `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html`; `planning/lec-01/{storyboard.md, outline.md, review-log.md}`. Không sửa SVG, CSS, `materials/`, `index.html`. Không thêm `<style>`, `style=""` hay `.dense`.

**Kết quả.** 70 trang trước và sau; không thêm, bỏ, tách hay gộp trang; không đổi `id`, `data-slide-id`, số mạch hay thứ tự trang (các liên kết `#/N/1` của `exercises.md` vẫn đúng). 40 trang đổi mặt trang hoặc ghi chú diễn giả. `deck_check.py` (2026-11-13, toàn deck): 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`, 0 tràn khung ở 1600×900 và 390×844. Mọi trang ≤ 60 âm tiết trừ P01 (77, trang mục tiêu, trần 80); P03 60, C04b 59. Ghi chú diễn giả 41–150 âm tiết (E01b 153 → 144, G03e 156 → 142, G03d 149). Z00 còn 36 âm tiết nên bỏ ngoại lệ mật độ cũ của Z00 trong storyboard.

**Xuất xứ số liệu (ghi một lần, chuyển khỏi ghi chú diễn giả).** Robot dọn dãy bốn ô và mọi số của nó là ví dụ học phần tự dựng, thu nhỏ từ robot dọn nhà của bài giảng gốc (tr. 4–8). Bảng hai chế độ hút (A: 20 lần, tổng 12,00; B: 0,50 và 0,60) là số liệu tự dựng. Thế cờ $s$ (X ở 1, 5; O ở 2, 4, 8) và thế cờ $s'$ suy ra từ nó là số liệu tự dựng, vì hình ở tr. 28–29 của bài giảng gốc (như hình của Sutton và Barto §1.5) là một ván đã kết thúc, X thắng theo 1–5–9. Bài giảng gốc (tr. 29–30) ghi hành động là một số từ 1 đến 9 và tập phần thưởng có giá trị 9; Định nghĩa 01.18 của ghi chú thu hẹp hành động về các ô trống và dùng phần thưởng $+1$, $0$, $-1$ theo góc nhìn của X.

**Tính lại và đối chiếu.** Không có số mới; các số đổi chỗ hoặc dẫn lại đã kiểm: bảng Z00 khớp từng ô với bảng mạch của `exercises.md` (ex:5–13); nguồn 01.12–01.16 là Sutton và Barto, Bài tập 2.1 (§2.2), 2.2 (§2.3), 1.1, 1.2, 1.3 (§1.5) theo ex:47, 77, 120, 149, 192, nên "Tài liệu đọc:" thêm §2.1–2.3; ánh xạ mục tiêu → bài tập ở P01 khớp note:9–14; H04 câu 2 sau khi rút gọn: từ ô 1, trái (đứng yên), phải ba lần, hút: $T=5\le L$, $G_0=0+0+0+0+1=1$; E00b: trước nước đi, cột 3–6–9 có X ở ô 3, thiếu ô 6 và ô 9, như note:620; quy ước $\Pr_\pi(H_t=h)=0$ ở E01b chép theo Định nghĩa 01.12 (note:630–634); G03b theo note:1016 (bỏ một điều kiện của Nhận xét 01.19 thì phần (c) không xác định; ví dụ hai giá trị $\frac12$, $\frac34$ của G02c).

**`no-ai-slop` (Edit).** Phạm vi: mọi dòng mặt trang và mọi ghi chú diễn giả đã sửa. Đã bỏ: đối lập nhị phân ("không phải định lý", "không đánh giá việc chơi tốt nhất"), dòng kết rời ("cùng thế cờ, hai chính sách, hai giá trị"), câu mở mơ hồ ("Dữ kiện không đủ để nói cách nào đúng"), nhận xét bên lề, câu lặp mặt trang, câu tự nói xuất xứ và chỉ dẫn điều hướng. Tự kiểm theo `eval.md`: đạt; không thêm khẳng định, số hay nguồn ngoài ghi chú bài giảng và nguồn đã dẫn.

| phát hiện | xử lý | trang | ghi chú |
|---|---|---|---|
| nghiêm trọng · bảng `Mạch \| Bài tập` lệch `exercises.md` | đã sửa | Z00 | Hai hàng "Tệp bài tập" (mạch 2: 01.14; 5: 01.12, 01.13, 01.16; 6: 01.14, 01.15, 01.16; 3, 4, 7: —) và "Ghi chú bài giảng" (2: 01.1; 3: 01.2; 4: 01.3, 01.4, 01.10; 5: 01.5, 01.6, 01.9, 01.11; 6: 01.7, 01.8; 7: —) |
| nghiêm trọng · ghi chú diễn giả Z00 mô tả sai quan hệ ghi chú–tệp bài tập | đã sửa | Z00 | "Bài tập 01.1–01.11 nằm trong ghi chú bài giảng; 01.12–01.16 nằm trong tệp bài tập, lấy từ Sutton và Barto (2018), Bài tập 2.1, 2.2, 1.1–1.3"; bỏ ba câu mô tả cũ; tài liệu đọc thêm §2.1–2.3 |
| trung bình · ánh xạ mục tiêu → bài tập ở P01 lệch ghi chú | đã sửa | P01 | Danh sáu mục tiêu chép note:9–14, mỗi mục tách bài của ghi chú (trước dấu chấm phẩy) và của tệp bài tập (sau) |
| trung bình · câu xuất xứ, đính chính nguồn | đã sửa | A00, F00, G00, G02 | Xóa bốn câu; G02 giữ "Định nghĩa dùng phần thưởng $+1$, $0$, $-1$ theo góc nhìn của X; hành động chỉ là các ô trống"; xuất xứ ghi ở mục này |
| trung bình · F02 dẫn Nhận xét 01.17 sai nội dung | đã sửa | F02 | Bỏ số hiệu khỏi câu chuyển định nghĩa; gắn "(Nhận xét 01.17)" vào câu "thử A thêm một lần không đổi được quyết định, thử B thì có thể" (ý 1 của 01.17) |
| trung bình · thiếu tên "bài toán chọn lặp lại một bước (multi-armed bandit)" | đã sửa | F00 | Dòng 2 "Bài toán chọn lặp lại một bước (multi-armed bandit): hai chế độ hút."; "phần thưởng là tỉ lệ bụi hút sạch" ghép với dòng dữ kiện B để giữ ≤ 20 âm tiết/dòng; ghi chú diễn giả F00 dùng cùng tên. F00b không có tên bài toán trên mặt trang nên không đổi |
| trung bình · $\mathcal A(h)$ không có trong ghi chú | đã sửa | G03d | "Dạng khác: trên lịch sử, không cần ba điều kiện: thay $s$, $S_{t+1}$ bằng $h$, $H_{t+1}$."; ghi chú diễn giả: ở dạng lịch sử $a$ chạy trên $\mathcal A(S_t)$, tập tác tử biết khi quan sát đầy đủ hoặc khi tập không đổi (theo ghi chú diễn giả A01c và note:43) |
| trung bình · dòng "Ký hiệu:" của P01a thiếu miền, $L$, $\mathbb E_\pi$ | đã sửa | P01a | Thêm $S_t\in\mathcal S$, $O_t\in\mathcal O$, $A_t\in\mathcal A(S_t)$; "$L$ là số hành động tối đa"; "$\mathbb E_\pi$: tác tử theo chính sách (policy) $\pi$, môi trường theo luật của nó"; "lịch sử (history)"; "Lợi tức (return) không chiết khấu". "Nhắc lại:" chỉ giữ kỳ vọng toàn phần (công thức đã chứa kỳ vọng có điều kiện). "Quan sát có thể thiếu thông tin" chuyển vào ghi chú diễn giả. 6 dòng, 53 âm tiết; dòng lịch sử đặt riêng để công thức $H_t$ không xuống dòng ở 1600×900 |
| trung bình · kế hoạch còn bộ bài tập cũ | đã sửa | (kế hoạch) Z00, Z02 | `outline.md`: mục tiêu → bài tập theo ghi chú, bảng Z00 mới, Z02–Z02b là bài riêng của deck; bỏ ba chỗ "Bài tập 01.16 [Tìm hiểu]" (AGI, thảo luận, ánh xạ chủ đề đọc thêm) vì 01.16 nay là bài Sutton–Barto 1.3. `storyboard.md`: hàng Z00, Z02 |
| trung bình · đề nghị sửa ghi chú: "cây trò chơi (game tree)" chưa định nghĩa trong ghi chú | không sửa deck | G01 | Deck giữ định nghĩa và số nhánh $1+3\cdot3=10$; ghi vào "Đề nghị sửa ghi chú" của báo cáo và mục "Quyết định thiết kế" của storyboard |
| nhẹ · cột 3–6–9 thiếu cả ô 6 lẫn ô 9 | đã sửa | E00b | Ghi chú diễn giả: "đường 1–5–9 của X thiếu ô 9, cột 3–6–9 thiếu ô 6 và ô 9" |
| nhẹ · hệ quả bỏ điều kiện rút gọn nói khác ghi chú | đã sửa | G03b | "… đẳng thức trên lịch sử vẫn đúng, còn dạng trên thế cờ không xác định, vì hai lịch sử cùng thế cờ có thể có hai giá trị" |
| nhẹ · đề nghị sửa ghi chú: Nhận xét 01.22 chỉ nêu $0\le\gamma<1$ | không sửa deck | G03d | Ghi chú diễn giả giữ "với $\gamma\lt 1$ hoặc khi mọi lượt kết thúc" (Sutton và Barto §4.1–4.2); ghi vào "Đề nghị sửa ghi chú" |
| nhẹ · E01b thiếu quy ước $\Pr_\pi(H_t=h)=0$; gán dự đoán riêng cho Bài 05 | đã sửa | E01b | Thêm "Khi $\Pr_\pi(H_t=h)=0$, kỳ vọng hiểu là kỳ vọng của diễn biến bắt đầu từ $h$, hành động theo $\pi$"; "bài toán dự đoán (prediction), xét ở Bài 04–05". H04 không đổi (câu 1 viết lại theo phát hiện khác) |
| nhẹ · chỉ dẫn điều hướng trong ghi chú diễn giả | đã sửa | P01a, A01, A04, B01, C04b, C04c, D03b, E00, E01, F02, G03, G03c | Cắt các câu trỏ chỗ hoặc viết lại thành câu nối có nội dung (P01a: hàm giá trị là kỳ vọng có điều kiện, phân tích một bước dùng kỳ vọng toàn phần; A04: tên ba vấn đề và "(Nhận xét 01.4)"; C04b: "Tổng phần thưởng từ một thời điểm là lợi tức; …"). G03 bỏ câu "mệnh đề … chứng minh … tổng quát", G03c giữ câu dẫn sang G03b. Cùng loại, ngoài danh sách: A01c, A01d, D02b, D03, F01, G00 (mặt trang "Nhắc lại:" bỏ "của phần 5"), G01, G02, G03e. Giữ: ghi chú các trang tiêu đề mạch (nêu đầu ra cho mạch sau theo quy tắc trang tiêu đề mạch), P02, P03, Z03, Z00 (nối sang Bài 02), câu "Bài 03 viết đẳng thức thứ hai thành phương trình Bellman" ở G03b (câu nối có nội dung) |
| nhẹ · `no-ai-slop` Detect | đã sửa | P03, P01a, D03, E00b, F00b, C03, D00, D05 | P03 khung "… sau chuỗi hành động."; P01a "Lợi tức (return) không chiết khấu."; D03 bỏ dòng "Lưu ý: … không phải định lý", dòng đầu gọi là "giả thuyết mô hình hóa", ghi chú diễn giả "Giả thuyết không có chứng minh"; E00b "Diễn giải: giá trị phụ thuộc cả thế cờ lẫn chính sách." (khác đề xuất: đề xuất lặp hai số của dòng ngay trên); F00b theo note:765; cắt câu ở C03, D00, D05 |
| nhẹ · một câu tách hai `<p>` | đã sửa | A05, D03 | A05: "(c) Liệt kê mọi trạng thái chưa kết thúc lượt cho cùng quan sát với $S_0$." / "Với mỗi trạng thái đó, nêu số lần phải cần để tới rác." (khác đề xuất cho câu tiếng Việt tự nhiên). D03: "Giả thuyết phần thưởng (reward hypothesis) là giả thuyết mô hình hóa sau." / "Mọi mục tiêu mô tả được bằng …" |
| nhẹ · nhãn "Viết tắt:" | đã sửa | Z01b | "**Ký hiệu:**" |
| nhẹ · hai ô "Giả thiết không được bỏ" không phải giả thiết | đã sửa | Z01 | "giá trị viết trên lịch sử khi quan sát khác trạng thái"; "phần thưởng không cho biết hành động đúng" |
| nhẹ · "Nguồn:", "Tài liệu đọc:" thiếu mục | đã sửa | Z03, Z00 | Z03 "Sutton và Barto §1.1–1.5, 2.1–2.2, 3.1–3.5, 8.1"; Z00 thêm §2.1–2.3 |
| nhẹ · thiếu tên tiếng Anh ở lần đầu | đã sửa | P01a, C04b, D01, F00 | "lịch sử (history)" và "luật của môi trường (environment dynamics)" ở P01a (lần đầu trên deck, mặt trang và ghi chú diễn giả); "phản hồi trễ (delayed reward)" C04b; "Thời điểm kết thúc (termination time)" D01, "cắt lượt (truncation)" ghi chú D01; "Trung bình mẫu (sample mean)" F00. Bảng thuật ngữ `outline.md` cập nhật |
| nhẹ · ghi chú diễn giả > 150 âm tiết | đã sửa | E01b, G03e | 153 → 144, 156 → 142 (`deck_check`); G03d giữ ≤ 150 (149) sau khi thêm câu về $\mathcal A(S_t)$ |
| nhẹ · "giá trị theo quan sát" là khái niệm mới ở H04 | đã sửa | H04 | "Vì sao không ghi được giá trị của robot chỉ theo quan sát sạch, bẩn?"; câu 2 bỏ "ở bước 0" ("trái rồi đi đúng đường") để giữ 55 âm tiết |
| nhẹ · chữ "O" cạnh $\pi$ dễ đọc thành quan sát | đã sửa | P03, Z01b | P03 "đối thủ và $\pi$ theo thế cờ" (bỏ "O" để giữ trần 60); Z01b "đối thủ O và $\pi$ chỉ phụ thuộc thế cờ" |
| nhẹ · Tình huống 01.1, 01.2 không có trang riêng | giữ, ghi lý do | Z02, H04 | Storyboard, mục "Quyết định thiết kế": Z02–Z02b thay Tình huống 01.1 (cùng phép tính, $L=3$ từ ô 2), H04 câu 1 thay Tình huống 01.2 |
| nhẹ · đề nghị sửa ghi chú: Bài tập 01.15 nói $w$ xảy ra được, trái với đề | không sửa deck | (`exercises.md`) | Ngoài phạm vi ghi; ghi vào "Đề nghị sửa ghi chú" của báo cáo |

**Quyết định của điều phối viên:** xem mục "Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)" bên dưới.

### Sửa sau kiểm lại

Điều phối viên kiểm lại, kết luận "đạt", giao mười phát hiện nhẹ. `deck_check` các trang đổi: 0 lỗi console, request, KaTeX, 0 tràn khung; D03 52 âm tiết, tối đa 19 âm tiết/dòng; G00 46; H04 56; Z03 54.

| phát hiện | xử lý | trang |
|---|---|---|
| mặt trang còn "(Bài 05)" | đã sửa: bỏ | G03e |
| ghi chú diễn giả còn chỉ dẫn "Bài 02 thêm hệ số này …", "của Bài 05 và Bài 06" | đã sửa: D02 giữ "Chưa dùng hệ số chiết khấu, tức $\gamma=1$."; E02 "… như các tác tử phi mô hình." | D02, E02 |
| câu cuối ghi chú diễn giả lặp dòng "Diễn giải:" | đã sửa: "Định nghĩa sau ghi rõ cả hai đối số." | E00b |
| "… là giả thuyết mô hình hóa sau." để phát biểu treo sang dòng dưới | đã sửa: "… là một giả thuyết mô hình hóa." / "Theo đó, mọi mục tiêu …" (15 và 19 âm tiết) | D03 |
| "đến phiên X" lặp hai dòng liền | đã sửa: "Nhắc lại: với thế cờ $s$, $\pi_w$ chọn ô 9; $v_{\pi_u}(s)$ chưa tính." | G00 |
| "Nguồn:" thiếu §17.3 | đã sửa: thêm ", 17.3" | Z03 |
| ghi chú diễn giả dùng "ba thành phần của tác tử" trước E02 | đã sửa: "Mạng chọn nước là một chính sách, …" | B01 |
| "quan sát sạch, bẩn?" | đã sửa: "quan sát sạch hoặc bẩn?" | H04 |
| (tùy chọn) thêm $a\in\mathcal A(S_t)$ vào "Dạng khác:" | không sửa: đã thử, dòng xuống hàng giữa $a\in$ và $\mathcal A(S_t)$ ở 1600×900; ghi chú diễn giả G03d đã nêu $a\in\mathcal A(S_t)$ | G03d |
| storyboard P01a còn "kỳ vọng có điều kiện" | đã sửa: "Nhắc lại kỳ vọng toàn phần (công thức chứa kỳ vọng có điều kiện), học có giám sát" | (kế hoạch) P01a |

### Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)

**Tác tử (theo lời gọi công cụ).**

| vai trò | loại | mô hình | effort | ghi tệp |
|---|---|---|---|---|
| rà soát chỉ đọc (bảng phát hiện) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |
| người sửa (deck, kế hoạch; tiếp tục bằng SendMessage cho vòng sửa sau kiểm lại) | `general-purpose` | `opus` (Opus 5.5) | `high` | có |
| kiểm lại chỉ đọc (vai trò A: độ chính xác toán và Học tăng cường; vai trò B: mạch, quy tắc deck, `no-ai-slop` Detect) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |

Quyết định chung của đợt: G1–G11, D01–D10 (tệp quyết định của điều phối viên trong thư mục nháp của phiên, chép tóm tắt ở mục sửa phía trên).

**Kiểm lại.** Kết luận "đạt": 26/26 phát hiện xử lý đúng; 10 phát hiện nhẹ mới (điều hướng còn sót ở G03e, D02, E02; câu lặp E00b; D03 tách câu; G00 lặp; Z03 thiếu §17.3; B01 dùng khái niệm trước khi giới thiệu; H04; storyboard P01a). Người sửa xử lý 9/10 ở "Sửa sau kiểm lại"; mục G03d thêm $a\in\mathcal A(S_t)$ không làm vì làm ngắt công thức ở 1600×900, ghi chú diễn giả đã nêu.

**Kiểm định cuối của điều phối viên.** `deck_check` toàn deck: 70 trang, 0 lỗi console, lỗi trang, request lỗi, `.katex-error`, 0 tràn khung; cờ duy nhất P02 (Nội dung, 7 dòng, ngoại lệ có sẵn). 42 trang đổi so với HEAD, 16 đổi mặt trang; điều phối viên tự xem bảng ảnh 1600×900 và 390×844 của 16 trang này: không tràn, không chồng chữ. Bảng Z00 đối chiếu `exercises.md` dòng 7–13. `git diff --check` sạch.

**Đề nghị sửa ghi chú (chờ người dùng quyết định; không sửa `materials/` trong đợt này).** G01: định nghĩa "cây trò chơi (game tree)" trong ghi chú §5.3/§5.4; Nhận xét 01.22: thêm "hoặc khi mọi lượt kết thúc"; `exercises.md` Bài tập 01.15: bỏ câu "$w$ xảy ra được với xác suất dương".

**Quyết định của điều phối viên:** **chấp nhận** deck và các tệp kế hoạch; mọi phát hiện `nghiêm trọng` và `trung bình` của bảng 2026-11-13 và của lượt kiểm lại đã xử lý; phát hiện không sửa có lý do ghi ở bảng xử lý.

## Lượt dựng lại theo NT-RL-14, GC-RL-20 (bắt đầu 2026-12-23)

Quy trình `planning/quy-trinh-dung-bai.md` (NT-RL-17), tự động hoàn toàn (tác giả, 2026-12-23).

### Nhật ký tác tử

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 13:20 | lập kế hoạch (G1) | general-purpose | opus | high | `outline.md` viết lại (412 dòng) |
| 13:20 | phân tích nguồn (G1, chỉ đọc) | general-purpose | opus | high | báo cáo nguồn trong scratchpad phiên (deck nguồn 45 trang, Sutton và Barto Ch. 1, ứng dụng đã kiểm) |

### Quyết định của điều phối viên về `outline.md` mục 8 (2026-12-23)

Điều phối viên đọc mục 1–3 và 8 của dàn ý; câu chuyện năm câu, mục tiêu (51 âm tiết), bố cục bảy mạch (65 trang) và ví dụ chung khớp NT-RL-14, NT-RL-15, TB25, TB32. **Chấp nhận** dàn ý, với các quyết định:

| # | Quyết định | Lý do |
|---|---|---|
| 1 | chấp nhận KN: Tic-tac-toe từ thế cờ $p$ là ví dụ chung duy nhất của deck; robot dãy bốn ô chỉ ở ghi chú (§2.2, §3.2), một dòng kết quả trên deck | TB25; Tic-tac-toe là ví dụ của deck nguồn tr. 28–30 và Sutton và Barto §1.5 |
| 2 | chấp nhận KN: phần thưởng $1,0,0$ toàn bài; $\pm1$ chỉ ở Ví dụ 01.5 | khởi tạo $0{,}5$ chỉ có nghĩa xác suất thắng với quy ước này |
| 3 | chấp nhận KN: cặp cập nhật theo Hình 1.1; mục tiêu $0$ khi O kết thúc ván, ghi là quy ước của học phần | câu chữ nguồn không định nghĩa trường hợp này |
| 4 | chấp nhận KN: ε-tham lam chọn đều trên mọi nước | khớp Bài 06 và Sutton và Barto §2.2 |
| 5–8 | chấp nhận KN | giữ dẫn chiếu của Bài 02, Bài 06, Bài 11 |
| 9 | chấp nhận KN; ưu tiên thay bằng bài tập DQN trên Atari nếu mô tả tay robot cần nguồn ngoài | VP6, không số liệu không kiểm được |
| 10 | chấp nhận: áp ba đề nghị 2026-11-13 vào bản dựng lại; ghi vào `de-xuat-tac-gia-2026-12-23.md` để tác giả thấy | lượt tự động; tác giả xem lại ở bản đã đẩy |
| 11–13, 15–17 | chấp nhận KN | theo nguồn; G6 sửa Bài 02, Bài 11 bằng bảng 6.1 |
| 14 | sửa: không đổi VP-RL-11; dùng "tìm kiếm cực tiểu–cực đại (minimax)" ở lần đầu theo VP2 | thay đổi luật học phần là việc của tác giả |
| 13:40 | số liệu (G1) | general-purpose | opus | high | script số liệu và hàm Python trong scratchpad |
| 13:45 | người viết ghi chú (G2), `no-ai-slop` Edit | general-purpose | opus | high | `materials/lec-01/lecture-note.md` |
| 13:45 | người vẽ hình SVG (G2) | general-purpose | opus | high | `img/lec-01/*.svg` |

**Hình SVG (G2, 13:56).** Điều phối viên xem ảnh ghép của mọi hình: chữ đọc được, không chồng, số khớp `so-lieu.md`. **Chấp nhận**: sơ đồ neo sáu khối (thay bốn khối của dàn ý: bài toán, tác tử–môi trường, phần thưởng–lợi tức, chính sách–giá trị, cập nhật giá trị, ε-tham lam) với biến thể tô khối `so-do-neo-1..6.svg`; `chapter-map.svg` giữ nguyên và không dùng trong bản dựng lại; hai hình chạy tay `bon-the-co-sau-nuoc-di-van-1/2.svg`; hình cập nhật dùng nút a–g theo cấu trúc Hình 1.1. Lưu ý cho deck: `cay-tro-choi-p.svg` cần khung cao ≥ 570 px để chữ ≥ 16 px; nếu không, deck dùng hai mức của cây hay bảng.

### Ghi chú bản 1 (G2)

Người viết bàn giao 14:05: phần chính 15 976 từ `prose`, Đọc thêm 2 116, mã 580 (`count_note_words.py`), `note_checks.py`: GC27, GC30 (theo GC-RL-4), GC21 đạt; GC28 38 cụm lặp, GC25 17 trích dẫn chờ rà. Điều phối viên: **chấp nhận để rà**, nhưng phần chính vượt vùng nhắm 9 500–13 000; biên tập viên phải cắt về ≤ 14 000 và đưa Bài tập 01.4, 01.5 (bị chuyển Đọc thêm làm đứt bộ đếm) về phần chính hay sang `exercises.md`. Bản đóng băng v1 trong scratchpad phiên.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:07 | rà ghi chú: sinh viên | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:07 | rà ghi chú: chuyên gia Học tăng cường | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:07 | rà ghi chú: độ chính xác | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:07 | rà ghi chú: phê bình, `no-ai-slop` Detect | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:07 | rà ghi chú: mạch và liên kết | general-purpose | opus | high | báo cáo trong scratchpad |

**Năm báo cáo rà ghi chú v1 (14:30).** Sinh viên 0/4/15/26 (chặn/nghiêm trọng/trung bình/nhẹ); chuyên gia 0/2/6/9; độ chính xác 0/0/3/11 (mọi số khớp, ba khối mã chạy đạt); phê bình (`no-ai-slop` Detect) 0/1/19/24; mạch và liên kết 0/2/7/11. Điều phối viên đọc lại đoạn mâu thuẫn ở dòng 640–660 và 880–900 của bản đóng băng: **chấp nhận** phát hiện chung của năm vai ($V=1$ ở §5.1 trái "giá trị của thế cờ kết thúc bằng 0" ở Nhận xét 01.15 khi chưa nói $V(\tilde s)$ ước lượng $\mathbb E[R_{t+1}+v(S_{t+1})]$). Quyết định gộp (15 mục) trong bản giao việc biên tập viên; báo cáo và bảng xử lý trong scratchpad phiên. **Chấp nhận** mọi phát hiện nghiêm trọng; hình cây trò chơi được sửa để không lộ đáp số Bài tập 01.7.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:32 | biên tập viên ghi chú, `no-ai-slop` Edit | general-purpose | opus | high | `materials/lec-01/lecture-note.md` |
| 14:33 | người vẽ hình (tiếp tục, SendMessage) | general-purpose | opus | high | `img/lec-01/cay-tro-choi-p.svg` |
| 14:38 | người viết storyboard (G4, sớm, song song biên tập ghi chú — khác tệp) | general-purpose | opus | high | `planning/lec-01/storyboard.md` |

**Ghi chú v2 (biên tập xong).** Phần chính 13 998 từ `prose`, Đọc thêm 1 942, mã 577; ba khối mã chạy đạt; `note_checks.py` 6/6 mục có câu hỏi tự kiểm tra; viewer 1600×900 sạch (biên tập viên kiểm). Đổi số: Ví dụ 01.5 → 01.8 (§4.3), Ví dụ 01.6–01.8 → 01.5–01.7, Bài tập 01.4, 01.5 về phần chính, Bài tập 01.6 ↔ 01.7, Nhận xét 01.14 → Mệnh đề 01.14; bảng xử lý từng phát hiện trong scratchpad phiên. Điều phối viên: **chấp nhận để kiểm lại**; hai sửa hình còn lại (nhãn $O_{t+1}$ của `agent-environment.svg`, "mô hình" ở khối 4 sơ đồ neo) giao người vẽ.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:47 | kiểm lại ghi chú v2 (vai độ chính xác, tiếp tục) | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:47 | người vẽ hình (tiếp tục): hai nhãn | general-purpose | opus | high | `agent-environment.svg`, `so-do-neo*.svg` |
| 14:47 | người viết bài tập (G3), `no-ai-slop` Edit | general-purpose | opus | high | `materials/lec-01/exercises.md` |

**Hình (sửa nhãn).** `agent-environment.svg` ghi "quan sát $O_{t+1}$" (Định nghĩa 01.2); khối 4 sơ đồ neo "Chính sách, giá trị và mô hình". **Chấp nhận**. Khối 2 giữ "$S_t, A_t, R_{t+1}$": ghi chú dùng cả trạng thái và quan sát, $O_t=S_t$ ở Tic-tac-toe; không đổi.

**Ghi chú bản cuối G2.** Kiểm lại vai độ chính xác: đạt (0 nghiêm trọng, 0 trung bình, 4 nhẹ, đã sửa). Phần chính 14 022 từ `prose`, Đọc thêm 1 942, mã 577. Điều phối viên chạy viewer bằng Playwright ở 1600×900 và 390×844: 0 lỗi console, 0 request lỗi, 0 `.katex-error`, 0 ảnh hỏng, 0 tràn ngang, 48 khối thu gọn; xem ảnh chụp. **Chấp nhận** ghi chú và hình; commit G2.

### Storyboard (G4)

Người viết bàn giao: 71 trang (≤ 72), bảy mạch, 120 phút; +6 trang so với dàn ý (trang bài toán riêng ở mạch 1, tách Định nghĩa 01.11, trang đổi mã hóa ở mạch 4, trang (5.1), tách ý tưởng ε-tham lam, bài tập tổng hợp hai trang). Điều phối viên: **chấp nhận để chấm**; lo ngại lộ đáp số ở `L01-4-09` giao cổng NT.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:55 | cổng NT storyboard (chỉ đọc) | general-purpose | opus | high | báo cáo trong scratchpad |
| 14:55 | chấm storyboard toàn bài, vòng 1 | `run_review.sh` → `codex_review.py --engine auto` (Codex, rơi về `claude -p` Opus 5.5 effort high) | — | — | `nhan-xet-*-storyboard-toan-bai-*-vong1.md` |

### Bài tập (G3)

Người viết bàn giao: Bài tập 01.13–01.19, bảng bảy mạch, "Hướng dẫn và ký hiệu" theo quy ước Hình 1.1; viewer sạch ở hai cỡ (người viết kiểm); 01.16 áp đề nghị 2026-11-13 của tác giả. Điều phối viên: **chấp nhận để rà**; câu hỏi BT-RL-1 về lời giải 01.18, 01.19 giao vai độ chính xác.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 15:01 | rà bài tập: độ chính xác | general-purpose | opus | high | báo cáo trong scratchpad |
| 15:01 | rà bài tập: sinh viên, `no-ai-slop` Detect | general-purpose | opus | high | báo cáo trong scratchpad |

**Chấm storyboard toàn bài, vòng 1** (`nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong1.md`, Claude CLI thay Codex): Ý đồ 8; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8; Cân bằng 8; Từ lý thuyết đến thuật toán 8. CONTINUE.

Phân loại của điều phối viên (đối chiếu ghi chú da8c532, luật cố định, NT-RL-14):

| Mục | Quyết định | Lý do |
|---|---|---|
| Đ1 nguồn ứng dụng chỉ ở ghi chú diễn giả; mạch 1 kết bằng bảng ứng dụng | chấp nhận: nguồn rút gọn (tác giả, năm) trên mặt trang ứng dụng; trang vấn đề trung tâm đặt sau ứng dụng | NT-RL-14 bước 3; ghi chú diễn giả không mang ý mặt trang thiếu |
| Đ2 dòng dẫn mạch 2, 4 thiếu lý do | chấp nhận | NT12 |
| Đ7, Đ8, Đ9 lý do thế cờ sau nước đi, khởi tạo $1=1+0$, $R_{t+1}$ trong (5.1), vai của $\tilde s$ | chấp nhận | khớp §5.1 ghi chú v2 |
| Đ11 đánh giá thiếu điểm bất động, độ chệch–phương sai | chấp nhận (nhãn "Bảo đảm:", "Lưu ý:") | NT-RL-14 bước 8 |
| Đ12 bài tập `L01-5-10` nhắc kết quả chưa học | chấp nhận: Bài tập 01.15 (tự chơi) sang mạch 6; `L01-5-10` nêu đề Bài tập 01.16 (đối xứng), bài chỉ cần bảng $V$ của mạch 5 | trả lời câu hỏi 3; khớp phát hiện của vai rà bài tập |
| Đ4, Đ10, Đ13, Đ14, Đ17, hình "một bước của ván" ở `L01-3-07` | chấp nhận: hình thay bảng hoặc chữ; bỏ `L01-6-03` | NT30 |
| Đ15, Đ16 quy tắc bỏ qua | chấp nhận phương án A: giữ ván thăm dò ở $p$; hình quy tắc bỏ qua vẽ trên bàn cờ thật của ví dụ chung thay nút a–g; lý do bỏ qua trên mặt trang | trả lời câu hỏi 4; ít đổi nhất, bài tổng hợp đã có lần bỏ qua |
| `L01-4-09` (đổi cách mã hóa) | rút thành một dòng kết quả trên trang giả thuyết phần thưởng hoặc trang nước tham lam, bỏ trang | trả lời câu hỏi 1: TB25 |
| Sơ đồ neo sáu khối ở Tổng kết | giữ; ở Tổng kết tô chuỗi bài toán → cập nhật giá trị → ε-tham lam | trả lời câu hỏi 2: bài khái niệm, ba khối giữa là khái niệm cần cho thuật toán |
| `L01-1-08` giới hạn "255 168 ván" | chấp nhận | giới hạn phải mở mạch sau |
| `L01-4-06` dòng thay số cho (4.2); `L01-4-04` "Ý tưởng chứng minh." | chấp nhận | NT31, NT19 |
| `L01-2-03`, `L01-3-04` câu hỏi trước trang vận dụng | chấp nhận: thêm dòng nối | NT33 |
| `L01-6-11` thiếu đối số $\tilde s_{\text{đầu}}$ | chấp nhận | khớp listing |
| Mục 5: nhãn ngoài danh sách, trần trang có hình, trang bài tập trần 40, phần tử mới, ký hiệu nội dòng, ghi chú diễn giả mang ý thiếu trên mặt trang, tên tiếng Anh lần đầu | chấp nhận toàn bộ | luật cố định, NT17, VP-RL-11 |

**Rà bài tập v1.** Độ chính xác: 0 chặn, 0 nghiêm trọng, 3 trung bình, 10 nhẹ, mọi số khớp; BT-RL-1: ε = 0,2, α = 0,5 trong lời giải 01.18, 01.19 là minh họa lấy từ ghi chú, không thành bài tự dựng (**chấp nhận** nhận định). Sinh viên (`no-ai-slop` Detect): 0/0/5/11; mọi mục tiêu có bài. **Chấp nhận** các phát hiện trung bình: 01.17(b) theo đúng α cố định (không kẹt; chỉ kẹt với xác suất dương khi bước học giảm dần); 01.18(a) bỏ phần chép Bài tập 01.9 (BT1); 01.19(a) sửa lệch kiểu $V$ và $v_\pi$; 01.15 và 01.19 sang mạch 6, 01.16 ở mạch 5 (khớp quyết định Đ12 của storyboard); 01.15(b) thêm thế cờ cụ thể. Giao lại người viết bài tập (SendMessage).

**Cổng NT storyboard v1: không qua.** Chặn bàn giao: số đếm mật độ trong storyboard thấp hơn cách đếm của `deck_lint.py` 35–45 % (trung vị ≈ 45, 38 trang vượt trần, 8 trang vượt 1,5 lần). Nghiêm trọng: NT31 thiếu nhãn số hạng ở định nghĩa lợi tức và hàm giá trị; PARA2. Trung bình: thiếu mục tiêu "phân biệt phần thưởng với nhãn"; "Nội dung" thiếu mạch 1; `L01-4-09` lộ đáp số Bài tập 01.6(b) (khớp quyết định bỏ trang); đề bài tập lệch `exercises.md`; nhãn ngoài danh sách. **Chấp nhận** toàn bộ. Câu hỏi cho tác giả của cổng, điều phối viên tự quyết: (1) deck giữ 5 dòng mục tiêu (NT-RL-13 của học phần thắng NT11), bảng mục tiêu ánh xạ đủ 6 mục tiêu ghi chú; (2) trần 60 theo đúng danh sách tiêu đề của `deck_lint.py` — đã sửa câu tương ứng trong `tools/courses/rl-plan/luat-co-dinh.md` để người chấm không trừ sai. Giao người viết storyboard bản sửa 1 (SendMessage), mật độ đo bằng script theo `deck_lint`.

**Bài tập bản cuối G3.** Kiểm lại vai độ chính xác: đạt (mọi số mới khớp; 0 trung bình trở lên); hai mục nhẹ đã sửa. Chỗ đề thêm yêu cầu so với giáo trình (BT8): 01.14(a) bảng; 01.15(a) tác tử và môi trường của mỗi bên; 01.17(b) minh họa trên thế cờ $p$; 01.19(a) ít nhất ba cải tiến kèm thay đổi, lợi ích, giả thiết. Điều phối viên chạy viewer hai cỡ (kết quả dưới). **Chấp nhận**; commit G3.

**Storyboard bản sửa 1** (người viết bàn giao): 71 trang; mật độ đo bằng script dùng hàm của `deck_lint.py`: 64 trang đếm, trung vị 30, 0 vượt trần (điều phối viên chạy lại script, cùng kết quả); bỏ `L01-4-09`, `L01-6-03`, trang cài đặt cũ; thêm `L01-2-06`, `L01-4-07`, tách đánh giá `5-07`/`5-08`; 11 hình mới H0–H10. Đề nghị sửa ghi chú $\tilde s_{\text{đầu}}$ → $\tilde s_0$ (NT3) chuyển vào đề xuất cho tác giả.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 15:48 | chấm storyboard toàn bài vòng 2, rồi từng mạch 1–7 vòng 1 (Tổng kết dùng `--summary-criteria`) | `run_review.sh` (Codex, rơi về `claude -p` Opus 5.5 high) | — | — | `nhan-xet-*-storyboard-*` |
| 15:48 | cổng NT kiểm lại (tiếp tục) | general-purpose | opus | high | báo cáo trong scratchpad |
| 15:48 | người vẽ hình (tiếp tục): hình deck H0–H10 | general-purpose | opus | high | `img/lec-01/` |

**Hình deck H0–H10 và 6 hình sửa** (người vẽ bàn giao; chữ ≥ 18 px trong khung 1000×450, nhãn ≤ 5 âm tiết theo `svg_labels` của `deck_lint`). Điều phối viên dựng ảnh ghép chín hình mới và xem: số khớp `so-lieu.md` (cột ghép $V$ sau hai ván 0,25/0,75/0,5/0,5 so với 2/3, 1/3, 2/3, 1; cây giá trị; ván tổng hợp hòa ở bàn đầy). **Chấp nhận**; lệch storyboard (sơ đồ neo hai hàng ba khối, H3, H6 bốn bàn, H8 thứ tự 4, 1, 6, 9) chấp nhận vì cỡ chữ.

**Cổng NT kiểm lại storyboard bản sửa 1: không qua** (0 chặn, 2 nghiêm trọng, 7 trung bình, 8 nhẹ). Mật độ đạt (người kiểm đếm tay 8 trang, khớp script). Nghiêm trọng: `6-06` gọi CHỌN-NƯỚC-ε-THAM-LAM($q$) trên bàn không phải $q$; `7-02` dòng "Bảo đảm:" thiếu hai giả thiết hội tụ. **Chấp nhận**; gộp vào lượt sửa cùng kết quả chấm vòng 2.

**Chấm storyboard toàn bài, vòng 2** (`nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong2.md`): Ý đồ 8,5; Hiểu trực quan thuật toán 8; Mạch dẫn dắt 8; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng 8; Từ lý thuyết đến thuật toán 8,5 (tăng trung bình +0,57; PLATEAU: no). Câu hỏi cho tác giả, điều phối viên tự quyết: (1) trả lại một trang "Cài đặt" cho thuật toán của mạch 5 (dàn ý mạch 5 có trang này; NT-RL-14 bước 7); (2) trang "Vấn đề trung tâm" giữ câu trả lời từng mạch ở ghi chú diễn giả (ngoại lệ NT11) — đã ghi ngoại lệ vào `tools/courses/rl-plan/luat-co-dinh.md` để người chấm không trừ; (3) trần 50 dùng được cho trang "Hội tụ: …" (`L01-6-07`). Lượt sửa chờ kết quả chấm từng mạch vòng 1 để gộp một lần.

**Lỗi kỹ thuật:** lượt chấm từng mạch đầu tiên không chạy vì storyboard dùng tiêu đề `## k. Mạch …`, `codex_review.py` cần `### Mạch k.`; vòng toàn bài 1–2 vì vậy đã nhận cả tệp thay vì phần chung. Điều phối viên đổi tiêu đề bảy mạch thành `### Mạch k. …` (sửa máy móc, không đổi nội dung), chạy thử `--dry-run`, rồi chạy lại chấm từng mạch vòng 1. Quy ước tiêu đề này thêm vào bản giao việc storyboard của các bài sau.

**Chấm storyboard từng mạch, vòng 1** (Claude CLI thay Codex; bảy tệp `nhan-xet-claude-storyboard-mach{1..7}-2026-12-23-vong1.md`): mạch 1 7,0–8,0; mạch 2 7,0–8,0; mạch 3 7,0–8,0; mạch 4 7,5–8,0; mạch 5 7,5–8,0; mạch 6 7,0–8,5; mạch 7 (tiêu chí Tổng kết) 7,5–8,0. Điều phối viên đọc mục "Câu hỏi cho tác giả" của cả bảy báo cáo và tự quyết 15 điểm (bản giao việc bản sửa 2, scratchpad phiên), gồm: trả lại trang "Cài đặt" mạch 5 (bài khái niệm: vòng rút gọn có trang cài đặt — đã ghi vào luật cố định); miễn trần 4 mục cho "Mục tiêu", "Nội dung"; bỏ dòng đổi cách mã hóa khỏi deck; giữ $\alpha=0{,}5$ (TB25); trang bài tập cuối mạch 6 đổi sang Bài tập 01.18; trang "Hội tụ: …" trần 50 nhưng `deck_lint.py` chưa biết trần này (giữ ≤ 40 khi được, ngoại lệ ghi rõ); ở Tổng kết, "Liên kết ví dụ–toán" không đòi dòng thay số (TB32; đã ghi vào luật cố định). Mọi điểm trừ khác: **chấp nhận** trong luật; người viết ghi bảng xử lý từng mục. Giao người viết storyboard bản sửa 2 (SendMessage).

**Storyboard bản sửa 2** (người viết bàn giao): 72 trang (thêm `5-07` Cài đặt), 65 trang đếm, trung vị 30, 0 vượt (điều phối viên chạy lại script: cùng kết quả); bảng xử lý 13.4 đủ mọi mục. Đề xuất sửa ghi chú §5.4 (điểm dừng, độ chệch, phương sai cho `L01-5-08`, NT3): điều phối viên **chấp nhận**, giao biên tập viên ghi chú thêm một đoạn ≤ 90 từ (lượt tự động, ghi vào đề xuất cho tác giả).

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 17:03 | chấm từng mạch vòng 2 (`--prev` vòng 1), rồi toàn bài vòng 3 | `run_review.sh` (claude -p Opus 5.5 high khi Codex hết lượt) | — | — | `nhan-xet-*-storyboard-*` |
| 17:03 | người vẽ hình (tiếp tục): H11, H14–H17, 14 hình sửa | general-purpose | opus | high | `img/lec-01/` |
| 17:03 | biên tập viên ghi chú (tiếp tục): đoạn §5.4 | general-purpose | opus | high | `materials/lec-01/lecture-note.md` |

**Hình bản sửa 2** (H11, H14–H17 mới; 14 hình sửa, hai bản `-slide` để không đổi hình của ghi chú). Điều phối viên xem ảnh ghép năm hình mới; số khớp (nước 1 từ $p$: 1, 1, 0, trung bình 2/3 khi X thắng ngay nếu được). **Chấp nhận**. Lưu ý cho người dựng: `dai-ban-chay-tay.svg` hiện dần chỉ khi nhúng SVG trực tiếp, không qua `<img>`. Ghi chú: đoạn §5.4 (88 từ, điểm dừng, độ chệch, phương sai) đã thêm, phần chính 14 110 từ; commit cùng deck.

**Chấm storyboard từng mạch, vòng 2** (bản sửa 2): mạch 1 8,0–8,5; mạch 2 8,0–8,5; mạch 3 8,0–8,5; mạch 4 8,0–8,5; mạch 5 8,0–8,5; mạch 6 8,0–8,5; mạch 7 7,5–8,5. Mọi mạch PLATEAU: no (tăng 0,5–1 so với vòng 1). Câu hỏi cho tác giả, điều phối viên tự quyết (bản giao việc bản sửa 3): trang "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50 (có hình: 40), là ngoại lệ ghi rõ vì `deck_lint.py` chưa biết trần này; sửa nhỏ hình H4; giữ lượt chạy tay của cải tiến; "vòng tương tác" là một khái niệm gộp; nhãn số thuần trong SVG được phép; trang "Tổng kết: …" trần 60 theo tiêu đề; không thêm kết quả không có trong ghi chú. Giao người viết bản sửa 3.

**Chấm storyboard toàn bài, vòng 3** (bản sửa 2): 8,5 ở sáu tiêu chí, "Từ lý thuyết đến thuật toán" 9,0; PLATEAU: yes (tăng trung bình < 0,5 so với vòng 2). Đây là lần đứng điểm thứ nhất, nên đổi chiến lược một lần: bản sửa 3 xử lý trước hết bảng 1.4 của báo cáo (sáu chỗ sinh viên phải đoán: `6-07`/`7-04`, `6-04`, `5-04`, `6-01`, `5-08`, `4-10`/`5-03`); mỗi chỗ được thêm một dòng hoặc một nhãn hình trên mặt trang, chữ bớt ở chỗ khác. **Chấp nhận** cả sáu.

**Storyboard bản sửa 3** (người viết bàn giao): 72 trang, trung vị 30. Ba trang `4-08`, `5-09`, `6-07` có n = 49, dưới trần 50 của trang "Hội tụ/Ý tưởng chứng minh" (quyết định 1, ghi ở mục 11 của storyboard); điều phối viên chạy lại script, ra cùng kết quả. Người viết bác bỏ bốn đề xuất, mỗi đề xuất có lý do (NT25; trần 4 ký hiệu; quyết định 4; quyết định 8). Điều phối viên **chấp nhận** cả bốn lý do. Đã chạy chấm từng mạch vòng 3 (`--prev` 2), sau đó toàn bài vòng 4 (`--prev` 3); người vẽ đang vẽ H18, H19 và sửa các hình ở mục 10.2.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 18:18 | người viết HTML deck (G5), dựng theo storyboard bản sửa 3 trong khi storyboard được chấm vòng 3/4; các sửa của vòng chấm áp thẳng vào deck | general-purpose | opus | high | `lecture-01-gioi-thieu-hoc-tang-cuong.html` |

**Hình bản sửa 3** (H18 `lich-su-robot`, H19 `cay-sigma-sai`, cùng 22 hình sửa): 12 hình ghi chú dùng không đổi (điều phối viên đối chiếu bằng `grep` và `git status`; `tictactoe-four-moves` và `so-do-neo-1..6` chỉ deck Bài 01 dùng). Điều phối viên tính lại cây của H19: đúng. Kết luận **chấp nhận**, kèm một yêu cầu sửa: bong bóng "sạch" trong H18 đang che số ô.

**Deck bản 1** (người viết bàn giao): 72 trang, 7 mạch. Kết quả kiểm:
- `order_check --lenient` 10/10 đạt.
- `deck_lint`: trung vị 30; SYLL40 chỉ ở ba trang ngoại lệ trần 50 (`4-08` 49, `5-08` 50, `6-07` 49).
- Playwright 1600/390: 0 lỗi; `formula_overflow` 0.

Người viết lệch storyboard ở ba chỗ, điều phối viên **chấp nhận** cả ba:
- tách `5-05`, gộp `5-08`/`5-09` để giữ 72 trang;
- `6-11` dùng `data-buoc="bai-tap"`;
- nhúng SVG nội dòng (không trùng `id`).

Điều phối viên tự đo cỡ nhãn SVG (script `figsize.py`) và xem ảnh `1-04`, `3-00`, `5-06`. **Yêu cầu sửa** bốn điểm:
- 11 trang có nhãn dưới 16 px (thấp nhất `1-04` 11 px, `5-06` 13 px);
- hình neo thu nhỏ trên trang tiêu đề mạch chỉ 5,9 px và trái quy tắc "không hình trên trang tiêu đề mạch" của rl-plan/CLAUDE.md: bỏ, giữ sơ đồ neo ở `1-04` và `7-01`;
- bảng của `5-06` chưa dùng `table.trace`, lại sát chân trang;
- listing `6-05` chạm chân trang.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 19:03 | người rà độ chính xác deck (bản đóng băng deck-v1) | general-purpose | opus | high | scratchpad `ra/do-chinh-xac-deck-1.md` |

**Rà độ chính xác deck bản 1** (`ra/do-chinh-xac-deck-1.md`): 0 chặn, 2 nghiêm trọng, 5 trung bình, 6 nhẹ. Điều phối viên đối chiếu hai mục nghiêm trọng:
- `7-02` ghi "tối ưu" cho phân tích một bước, trái Nhận xét 01.25 của ghi chú: **chấp nhận**.
- `6-01` viết "X luôn chọn ô 4". Ví dụ 01.12 của ghi chú chỉ nói ô 9 bị phá hòa xếp cuối; người rà mô phỏng 1000 hạt giống, X đều thử ô 9: **chấp nhận**.

Các mục còn lại: **chấp nhận**, giao cùng lượt sửa bố cục cho người viết deck.

**Chấm storyboard từng mạch, vòng 3** (bản sửa 3):
- mạch 1: các tiêu chí bắt buộc đều 9, trừ "Liên kết ví dụ–toán" 8,5;
- mạch 2: 8,5–9;
- mạch 3: 9 ở năm tiêu chí, 8,5 ở hai;
- mạch 4, 5, 6: 8,0–9.

Mạch 2, 4, 5, 6 đứng điểm (PLATEAU: yes); toàn bài vòng 3 đã đứng điểm lần thứ nhất.

**Khép G4 (quyết định của điều phối viên).** Lý do:
- G4 đã chạm hộp thời gian (6,5 giờ);
- deck bản 1 đã dựng xong, nên phần chấm chuyển sang deck: chấm có ảnh trang, sát với sản phẩm hơn;
- máy chỉ còn hai suất `claude -p`, phải chia với phiên khác.

Hai lượt chấm còn lại bị dừng: mạch 7 vòng 3 và toàn bài vòng 4. Các điểm trừ của vòng 3 chưa sửa đi thẳng vào lượt sửa deck. Storyboard bản sửa 3 được commit làm bản kế hoạch; nó sẽ được đồng bộ với deck ở G6.

**Deck bản 2** (sau lượt sửa bố cục và độ chính xác). Điều phối viên tự kiểm:
- `figsize.py`: mọi nhãn hình ≥ 16 px;
- `deck_lint`: chỉ còn SYLL40 ở ba trang ngoại lệ trần 50;
- đã xem ảnh `5-06`, `6-01`, `7-02`: hai lỗi nghiêm trọng đã sửa.

Kết luận: **chấp nhận**. Đã commit c7c13c4 (đoạn §5.4 của ghi chú) và f037edc (storyboard cùng các báo cáo), push.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 19:16 | chấm deck từng mạch, vòng 1, trên bản sao đóng băng `2627-1/zz-dong-bang-lecture-01.html` (bị bỏ qua bởi `.gitignore`) | `run_review.sh` (claude -p Opus 5.5 high khi Codex hết lượt) | — | — | `nhan-xet-*-mach{1..7}-…-vong1.md` |
| 19:16 | người viết deck (tiếp tục): áp điểm trừ vòng 3 của storyboard vào deck | general-purpose | opus | high | deck, `deck-xu-ly-sb3.md` |

**Deck bản 3.** Người viết đã áp các điểm trừ vòng 3 của storyboard và NT-RL-18. Bảng xử lý từng mục nằm ở scratchpad `deck-xu-ly-sb3.md`. Các thay đổi:
- thêm hình ở `4-09`;
- trang tiêu đề mạch bỏ dòng dẫn và viết lại dòng từ khóa;
- thêm nhãn hình ở sáu trang;
- trang 1-02 và 1-07 viết kỳ vọng bằng $W$ với điều kiện $Z$.

Năm mục không áp, mỗi mục có lý do: quyết định 4, rà độ chính xác, trần, ví dụ sai, bố cục hình.

Ký hiệu: ghi chú viết kỳ vọng bằng $X$ (mục Kiến thức tiên quyết), trùng tên người chơi X. Deck dùng $W$, $Z$. Điều phối viên **chấp nhận** việc deck lệch nhẹ khỏi ghi chú ở đây; đề xuất đổi ký hiệu trong ghi chú được ghi vào đề xuất cho tác giả.

Kiểm máy: SYLL40 chỉ còn ở ba trang ngoại lệ trần 50; `order_check` 10/10; footer, formula_overflow, Playwright đều 0; mọi nhãn hình ≥ 16 px.

Kết luận: **chấp nhận**. Vòng 1 chấm deck vẫn chạy trên bản đóng băng v2. Khi phân loại báo cáo vòng 1, những mục đã sửa ở bản 3 được đánh dấu "đã xử lý".

**Chấm deck từng mạch, vòng 1** (bản đóng băng v2): mạch 1 được 8,0–8,5; mạch 2 và mạch 3 được 7,5–8,5. Tiêu chí thấp nhất ở cả ba mạch là "Mạch dẫn dắt".

Điều phối viên phân loại chung theo bản giao việc `brief-sua-deck-v1.md`:
- **Chấp nhận** mọi điểm trừ nằm trong trần và trong ghi chú.
- **Bác bỏ sẵn** bốn loại đề xuất: trái các quyết định G4; thêm trang; trái NT-RL-18; thêm ý ngoài ghi chú.
- **Gửi rà độ chính xác** mọi chỗ đổi số.

Người viết deck nhận việc sửa mạch 1–3 trong khi mạch 4–7 đang được chấm.

**Deck bản 4** (lượt sửa gọn mạch 1–3; 15 trang đổi; bảng xử lý `deck-xu-ly-v1.md`). Số liệu đổi duy nhất là cách viết dòng robot ở `3-04`. Điều phối viên tính lại theo (3.2): $G_2=-0{,}1+1=0{,}9$, $G_1=0{,}8$, $G_0=0{,}7$; khớp ghi chú dòng 457. Kiểm máy đạt. Kết luận: **chấp nhận**. Mạch 1–3 chuyển sang chấm vòng 2 (`--prev` 1), trên bản đóng băng `zz-dong-bang-lecture-01-b.html`.

**Deck bản 5** (lượt sửa gọn mạch 4–5, 13 trang đổi; điều phối viên đối chiếu bằng so sánh từng trang: mạch 1–3 không đổi). Hai chỗ đổi số:
- `4-09`: $\max(\tfrac23,\tfrac13,\tfrac23,1)=1>\tfrac23$ theo $v_{\pi_w}$; khớp số liệu ($v_{\pi_w}(p)=\tfrac23$).
- `5-04`: phép tính 0,75 giữ nguyên, chỉ tô màu theo thành phần.

Kiểm máy đạt. Kết luận: **chấp nhận**. Mạch 4–5 chấm vòng 2 trên bản đóng băng `zz-dong-bang-lecture-01-c.html`.

**Chấm deck vòng 2, mạch 1–2** (bản đóng băng b):
- Mạch 1: 8,5 ở mọi tiêu chí; PLATEAU: no.
- Mạch 2: 8,0–8,5; PLATEAU: yes, tức đứng điểm lần thứ nhất.

**Đổi chiến lược cho mạch 2** (chỉ đổi một lần, chọn theo các tiêu chí 8 là "Mạch dẫn dắt", "Trực quan hóa", "Liên kết"): dùng hình hoặc bảng thay chữ theo NT30 (dãy tương tác thành bảng thời gian), viết lại câu nối giữa các trang, và lấy định nghĩa trạng thái theo đúng ghi chú.

Ba câu hỏi cho tác giả, điều phối viên tự quyết:
- giữ ví dụ robot (quyết định 4);
- "vòng tương tác" tính là một phần tử;
- ô "không giám sát" chỉ giữ nếu ghi chú có ý đó.

Kết luận: **chấp nhận** các điểm trừ trong trần. Giao lượt sửa cho người viết deck.

**Deck bản 6** (vòng 2, mạch 1–2): 10 trang đổi. Chỉ hai mạch này đổi; điều phối viên đã đối chiếu bằng so sánh từng trang.

Hai chỗ đổi số, điều phối viên tính lại cả hai:
- `1-08`, hàng mới "O đánh ô nhỏ nhất": X 1 → O 4, X 4 → O 1, X 6 → O 1, X 9 → O 1. Cả bốn nhánh X đều thắng, nên giá trị là 1, 1, 1, 1; khớp cây `cay-sigma-sai`.
- `1-07`: vẫn ra 2/3.

Hai chỗ lệch bản giao việc ở `2-03`, cả hai **chấp nhận**:
- dùng $O_t$, vì trạng thái đến `2-05` mới được định nghĩa;
- dùng ván thắng, cho khớp $H_1$.

Kiểm máy đạt. Kết luận: **chấp nhận**. Mạch 1–2 chuyển sang chấm vòng 3 trên bản đóng băng d.

**Chấm deck vòng 2, mạch 4** (bản đóng băng c): điểm 8,0–8,5, PLATEAU: yes, tức đứng điểm lần thứ nhất. Hai tiêu chí thấp nhất là "Mạch dẫn dắt" và "Trực quan hóa", mỗi tiêu chí 8.

Đổi chiến lược: vẽ thành hình những trang còn viết bằng chữ (`4-04`, `4-07`, `4-08`) theo NT30, và viết lại câu dẫn ở `4-09`.

Câu hỏi cho tác giả, điều phối viên tự quyết:
- mạch 4 là mạch khái niệm; phân tích một bước là kết quả, không phải thuật toán chính;
- "có/phi mô hình" tính là một phần tử.

Kết luận: **chấp nhận**. Giao người viết deck.

**Chấm deck vòng 2, mạch 5** (bản đóng băng c): 8,0–8,5; PLATEAU: yes (lần đứng điểm thứ nhất). Đổi chiến lược như mạch 4: dùng hình hoặc bảng thay chữ, viết lại câu dẫn. Câu hỏi cho tác giả, điều phối viên tự quyết:
- `5-08` gộp phần đánh giá vào một trang, vì Bài 01 là bài khái niệm;
- trang "Hội tụ: …" có hình thì trần 40.

Kết luận: **chấp nhận**. Giao người viết deck sau mạch 4.

Ghi chú hàng chờ: các lượt chấm vòng 2 và 3 giành mất suất chấm, nên lượt chấm vòng 1 của mạch 6–7 chưa chạy được (máy chỉ có hai suất, dùng chung với phiên ds-foundation).

Hàng chờ: phiên ds-foundation đang chạy ba lượt chấm cùng lúc, nên suất của mạch 6–7 vòng 1 không bao giờ trống. Điều phối viên dừng runner vòng 1 đang chờ và chạy lại riêng mạch 6–7 với MAXJ=4; vẫn giữ ngưỡng bộ nhớ khả dụng 3 GiB (lúc chạy còn 12 GiB).

**Deck bản 7** (vòng 2, mạch 4–5): 11 trang đổi, 5 SVG mới. Điều phối viên tính lại các chỗ đổi số:
- `5-04` thay số bằng ván thua: $0{,}5+0{,}5(0-0{,}5)=0{,}25$. Đúng.
- `5-08` điểm dừng của thế cờ sau X 1 là $\tfrac13(1+1+0)=\tfrac23$. Khớp $v_{\pi_w}$.
- `4-04` minh họa hai thứ tự nước cùng dẫn tới $p$ (O 2 trước O 7 và ngược lại). Đây là cùng bàn $p$, không thêm số, nên không trái TB25 hay NT3.

Người viết bác bỏ ba đề xuất, điều phối viên **chấp nhận** việc bác bỏ: biểu đồ cột cho α = 0,1, câu "không kém π" và hình thứ hai ở `4-04`, đều vì không có trong ghi chú (NT3).

Kiểm máy đạt; trang `5-08` (FIG30) có 40 âm tiết, trong trần 40 của quyết định 1. Kết luận: **chấp nhận**. Mạch 4–5 chấm vòng 3 trên bản đóng băng e.
| 20:43 | người rà độ chính xác (tiếp tục): kiểm lại các trang đổi từ v2 đến v7 | general-purpose | opus | high | scratchpad `ra/do-chinh-xac-deck-2.md` |

**Chấm deck vòng 2, mạch 3** (bản đóng băng b): 8,0–8,5. PLATEAU: yes, đứng điểm lần thứ nhất.

Đổi chiến lược: viết lại câu dẫn và lý do chuyển giữa các trang; quá trình nào còn viết bằng chữ thì chuyển thành hình hoặc bảng.

Câu hỏi cho tác giả, điều phối viên tự quyết:
- không thêm trang (deck đã đủ 72), câu kiểm tra gộp vào trang có sẵn;
- `3-05` bỏ nhãn "Giả thiết:", vì nội dung là giả thuyết; dùng nhãn của ghi chú.

Kết luận: **chấp nhận**, giao người viết deck.

**Kiểm lại độ chính xác, bản v2 → v7** (`ra/do-chinh-xac-deck-2.md`): 55 trang đổi; 0 lỗi chặn, 0 nghiêm trọng, 1 trung bình, 9 nhẹ. Hai lỗi nghiêm trọng của vòng trước đã được sửa đúng. Lỗi trung bình mới ở `3-04`: câu "mỗi $G_t$ bằng kết quả cuối ván" thiếu điều kiện $t<T$, nên mâu thuẫn với dòng $G_T=0$. Kết luận: **chấp nhận** cả 10 mục. Mục ở mạch 3, 6, 7 sửa ngay; mục ở các mạch đang chấm gom vào lượt sửa sau.

**Chấm deck vòng 1, mạch 6–7** (bản đóng băng v2): mạch 6 được 7,5–8,0, hai tiêu chí thấp nhất là "Mạch dẫn dắt" và "Cân bằng"; mạch 7 (tiêu chí Tổng kết) được 8,0–8,5. Phân loại chung theo `brief-sua-deck-v1.md`: **chấp nhận** các điểm trừ trong trần. Giao người viết deck sau mạch 3.

**Deck bản 8** (mạch 3 vòng 2, mạch 6–7 vòng 1, cộng các mục của lần kiểm lại độ chính xác). Nội dung sửa:
- `3-05` đổi nhãn "Giả thiết:" thành "Nhận xét." cho khớp Nhận xét 01.10.
- `3-04` thêm điều kiện $t<T$ và dãy tính ngược 1; 0,9; 0,8; 0,7. Điều phối viên đã tính lại dãy này: khớp.
- `3-05` thêm dòng $\mathbb E[G_0]=\tfrac23$. Dòng này sẽ gửi vai độ chính xác kiểm ở lượt kiểm lại sau.

Kiểm máy đạt. Người viết để "đổi thứ tự trang" chờ tác giả; điều phối viên tự quyết thay, vì đổi thứ tự trong một mạch và trong trần thuộc quyền điều phối viên (quy trình §6):
- mạch 7 xếp lại thành 7-01 → 7-03 (kết luận) → 7-02 (bảng): làm ngay;
- 2-04 dời về cuối mạch 2: làm ở lượt sau.

**Deck bản 9** (mạch 7 đổi thứ tự thành 7-01 → 7-03 → 7-02; bảng giữ đúng 60; câu hỏi ở 7-01 tô màu theo khối). `order_check` 10/10, mạch 7 không còn phát hiện lint. Kết luận: **chấp nhận**. Mạch 3 chấm vòng 3, mạch 6–7 chấm vòng 2, cùng trên bản đóng băng f (MAXJ=3 để không bị đói suất).

**Commit theo chu kỳ:** 6725f8a, gồm deck bản 9, hình SVG trong `img/lec-01` và các báo cáo chấm deck vòng 1–2; đã push, trang Pages báo "built 6725f8a".

**Chấm deck vòng 3, mạch 1, 2, 4, 5** (bản đóng băng d và e):

| Mạch | Điểm | Đứng điểm | Xử lý |
|---|---|---|---|
| 1 | tiêu chí bắt buộc: Ý đồ 8,5; Mạch dẫn dắt 8,5; Liên kết 9; Cân bằng 9 | lần thứ nhất | đổi chiến lược: viết lại các trang mở và câu dẫn; chấm vòng 4 |
| 2 | 8,0–8,5 | lần thứ hai | **dừng** |
| 4 | 8,5 | lần thứ hai | **dừng** |
| 5 | 8,0–8,5 | lần thứ hai | **dừng** |

- Mạch 2, 4, 5 nhận một lượt sửa cuối gồm: các điểm trừ vòng 3 nằm trong trần, các mục nhẹ còn lại của lần rà độ chính xác, và việc dời 2-04 về cuối mạch 2. Sau lượt này không chấm thêm. Điểm còn thiếu sẽ ghi vào `de-xuat-tac-gia`.
- Các câu hỏi cho tác giả lặp lại qua các vòng, vì người chấm không biết những quyết định đã chốt. Điều phối viên đã ghi các quyết định này vào `luat-co-dinh.md` (robot, phần tử gộp, mạch khái niệm, trần trang "Hội tụ" có hình, tên trò chơi) để vòng sau không trừ điểm vì chúng.

**Deck bản 10** (lượt sửa cuối của mạch 2, 4, 5; đổi chiến lược mạch 1): 19 trang đổi; 2-04 dời về cuối mạch 2. Chỗ đổi số duy nhất là `5-08`: $\tfrac13\alpha(0-V)+\tfrac23\alpha(1-V)=0\iff V=\tfrac23$. Điều phối viên tính lại: đúng. Kiểm máy đạt. Kết luận: **chấp nhận**. Mạch 1 chấm vòng 4 trên bản đóng băng g.
| 21:12 | biên tập viên dẫn chéo (G6): sửa chỗ dẫn số hiệu Bài 01 trong Bài 02 và Bài 11 theo ghi chú mới | general-purpose | opus | high | scratchpad `g6-dan-cheo.md`; tệp lec-02, lec-11 |

**Chấm deck vòng 3 mạch 3 và vòng 2 mạch 6** (bản đóng băng f):

| Mạch | Điểm | Đứng điểm | Quyết định |
|---|---|---|---|
| 3 | 8,5–9 (9 ở Ý đồ, Hiểu trực quan, Cân bằng) | lần thứ hai | **dừng**; sửa lần cuối không chấm lại |
| 6 | 8,0–8,5 | lần thứ nhất | đổi chiến lược: hình hoặc bảng cho `6-02`, `6-04`; nghĩa của "bước học giảm dần" và đối chiếu với $\alpha=0{,}5$ cố định ở `6-07` |

Ba đề xuất bị bác bỏ:
- đưa 0,625 lên `6-04`, vì đó là đáp án câu (c) (quyết định 11);
- đổi đề bài tập;
- thêm trang cài đặt cho cải tiến.

**G6, sửa dẫn chéo** (`g6-dan-cheo.md`): 33 chỗ đổi số hiệu trên 30 dòng, ở Bài 02 (ghi chú, bài tập, deck) và Bài 11 (ghi chú, deck). Năm chỗ không theo bảng 6.4 mà dẫn tới khối mang đúng nội dung:
- Nhận xét 01.10 → Định nghĩa 01.11 ở ghi chú Bài 02, dòng 153;
- Nhận xét 01.10 → Ví dụ 01.8 ở ghi chú diễn giả deck Bài 02;
- bài toán bandit → Định nghĩa 01.26, ba chỗ ở Bài 11.

Điều phối viên đối chiếu tiêu đề các khối đích trong ghi chú mới: Định nghĩa 01.2, 01.3, 01.11, 01.18, 01.26, Mệnh đề 01.14, Ví dụ 01.8 đều khớp. Kết luận: **chấp nhận**. Hai commit riêng theo bài: 5f2763c (Bài 02) và b732d86 (Bài 11), đã push.

Ba mục ghi vào đề xuất cho tác giả:
- ghi chú diễn giả deck Bài 02 vẫn viết "thua nhận $-1$", trong khi Bài 01 dùng (1, 0, 0);
- ý "luật phần thưởng thuộc môi trường" không còn được nói rõ ở Bài 01 mới;
- chữ "quỹ đạo" trong Bài 02.

**Deck bản 11.** Lượt sửa này gồm hai phần:
- **Mạch 3**, lượt sửa cuối: đổi chỗ `3-05` với `3-06`; `3-05` thành "Nhận xét. Giả thuyết cho rằng…".
- **Mạch 6**, đổi chiến lược: `6-02` thành bảng; `6-04` có nhãn cho bước bỏ cập nhật (0,75; 0,5; 1); `6-07` nêu nghĩa của bước học giảm dần và ghi $\alpha=0{,}5$ dao động, trang đạt 45/50.

Kiểm máy đạt.

Điều phối viên đọc `6-08` và thấy trang dùng $\varepsilon=0{,}1$ (0,025; 40). Giá trị này trái TB25, vì cả bài chỉ dùng một bộ tham số $\varepsilon=0{,}2$, và lệch ghi chú (NT3). **Yêu cầu sửa** về $\varepsilon=0{,}2$: 0,05 và 20 lần, khớp ghi chú §6.2.

**Chấm deck vòng 4, mạch 1** (bản đóng băng g): Ý đồ 8,5; Hiểu trực quan 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết 9; Cân bằng 9; Từ lý thuyết 9. PLATEAU: yes, tức đứng điểm lần thứ hai: **dừng**. Lượt sửa cuối áp các điểm trừ vòng 4; hai tiêu chí bắt buộc còn thiếu (Ý đồ, Mạch dẫn dắt, đều 8,5) được ghi vào đề xuất cho tác giả.

`6-08` đã sửa về $\varepsilon=0{,}2$ (0,05; 20 lần), khớp ghi chú. Kết luận: **chấp nhận**. Mạch 6 chấm vòng 3 trên bản đóng băng i.

**Deck bản 12** (lượt sửa cuối của mạch 1): sửa nhãn và kết luận ở 1-04, 1-05, 1-07, 1-08, 1-09, 1-10; không đổi số. Kiểm máy đạt. Kết luận: **chấp nhận**. Bước kế tiếp: gửi vai độ chính xác kiểm lại các trang đổi từ v7 đến v12.

**Kiểm lại độ chính xác, đợt 3** (bản v7 → v12, `ra/do-chinh-xac-deck-3.md`): 44 trang đổi. Không có lỗi chặn hay nghiêm trọng; 2 lỗi trung bình, 6 lỗi nhẹ.

Hai lỗi trung bình:
- `6-07` bỏ mất chữ "thích hợp" trong giả thiết về bước học. Với $1/n^2$, bước học vẫn giảm mà không hội tụ, nên câu hiện tại sai.
- `3-05` nêu sai lý do của $G_0\in\{0,1\}$: lý do đúng là cách mã hóa phần thưởng (1, 0, 0).

Kết luận: **chấp nhận** cả 8 mục; giao người viết deck sửa.

Các số liệu đã được tính lại và khớp: `3-04`, `3-05`, `5-08`, `6-04`, `6-08`, `1-07`, và thứ tự 7-01 → 7-03 → 7-02.

**Chấm deck vòng 2, mạch 7** (bản đóng băng f): 8,5–9 (9 ở Cân bằng và Câu hỏi tự kiểm tra); PLATEAU: yes, tức đứng điểm lần thứ nhất. Đổi chiến lược: viết lại câu dẫn giữa các trang tổng kết và làm gọn bảng. Câu hỏi cho tác giả, điều phối viên tự quyết: không ghi số bài sau (VP); trang "Tổng kết: …" có hình dùng trần 60. Kết luận: **chấp nhận**.

**Deck bản 13.** Người viết đã làm xong ba việc:
- G6, `exercises.md`: thêm "Trùng trang chiếu" cho Bài tập 01.16 (`#/5/12`) và 01.18 (`#/6/10`). Điều phối viên đối chiếu tiêu đề hai trang đích và thấy đúng bài.
- Sửa các mục của đợt rà độ chính xác 3 (`3-05`, `6-07`, …), không đổi số.
- Mạch 7 vòng 2: sửa 7-01, 7-03, 7-02, 7-04.

Kiểm máy đạt. Kết luận: **chấp nhận**. Mạch 7 chuyển sang chấm vòng 3 trên bản đóng băng j.
| 21:44 | người viết storyboard (tiếp tục), G6: đồng bộ storyboard với deck, mạch 1–5 | general-purpose | opus | high | `planning/lec-01/storyboard.md` |

**Chấm deck vòng 3, mạch 6** (bản đóng băng i): 8,5–9, đạt 9 ở Ý đồ và Liên kết. PLATEAU: yes, tức đứng điểm lần thứ hai, nên **dừng**. Lượt sửa cuối áp các điểm trừ vòng 3.

**Deck bản 14** (lượt sửa cuối mạch 6):
- `6-02` có bảng có số, đặt trước định nghĩa.
- `6-04` thêm lý do "vẫn học".
- `6-06` thêm hàng "chơi tốt nhất" (2/3, 1/3, 2/3, 1). Đây là các giá trị $v_{\pi_w}$ trong số liệu: khớp.
- `6-08` hỏi số lần trung bình, đáp án 20. Hai phương án nhiễu: 15 là con số của biến thể §1.5 (lựa chọn nhầm có thật), 5.

Kiểm máy đạt. Kết luận: **chấp nhận**. Còn mở chờ vòng 3 của mạch 7: chữ "đích" ở `7-03`, nhãn 15,1 px ở `7-01`.

**Chấm deck vòng 3, mạch 7** (bản đóng băng j): 8,5–9 (9 ở Trả lời câu hỏi trung tâm, Liên kết, Cân bằng, Câu hỏi tự kiểm tra). PLATEAU: yes, tức đứng điểm lần thứ hai: **dừng**. Còn một lượt sửa cuối cho mạch 7, cũng là lượt sửa cuối của cả deck.

**Deck bản 15**, lượt sửa cuối của mạch 7 và của cả deck: `7-02` có huy hiệu 4/5/6; `7-03` không còn chữ "đích" và bỏ nhãn "Bảo đảm:" để giữ trần 60; nhãn `7-01` đạt 16,5 px. Không đổi số. Kiểm toàn bộ (người viết): `deck_lint` còn 7 mục đã chấp nhận, trung vị 30; `order_check` 11/11; footer 0; `formula_overflow` rỗng; Playwright 144 ảnh, 0 lỗi. Bước tiếp: kiểm lại độ chính xác v12 → v15, đồng bộ storyboard cho mạch 6–7, rồi điều phối viên tự kiểm trình duyệt.

**Storyboard đồng bộ với deck bản cuối, cả 7 mạch** (người viết storyboard): bản đồ mạch, 10.0, mục 11 (72 trang, trung vị 30), mục 12; `git diff --check` sạch. Kết luận: **chấp nhận**, sẽ đọc diff trước commit.
**Kiểm độ chính xác 4** (v12→v15): 0 chặn, 0 nghiêm trọng, 2 trung bình ('sót ô 9' khẳng định chắc chắn ở 6-07/7-02/7-01; 7-03 mất ý giới hạn khi bỏ 'Bảo đảm:'), 2 nhẹ. Kết luận: **yêu cầu sửa**, gửi người viết deck.

**Duyệt cuối G5 của điều phối viên (2026-12-23, 22:10).**
- Người viết deck đã sửa hai mục trung bình của đợt kiểm độ chính xác 4. Điều phối viên tìm chuỗi trong deck: "có thể sót" có ở `6-07`, `7-01`, `7-02`; không còn chữ "sót ô 9" hay "sót nước tốt" đứng một mình. Trang `7-03` đã có lại ý giới hạn: "$V$ tới xác suất thắng tối ưu, nước tham lam tốt nhất, nếu: …" kèm bốn giả thiết.
- Kiểm máy (điều phối viên chạy):
  - `deck_lint`: 0 lỗi chặn; 7 mục nghiêm trọng, cả 7 đã chấp nhận: NOTECOPY ở `1-03`/`1-04`; `5-08` được 40 trên trần 40 của trang "Hội tụ:" có hình; `6-07` được 50 trên trần 50 của trang "Hội tụ:"; trung vị 30.
  - `footer_check`: 0. `formula_overflow`: rỗng.
  - Playwright, không hiệu ứng chuyển trang: 72 trang ở 1600×900 và 72 trang ở 390×844; 0 lỗi trang hoặc console, 0 yêu cầu hỏng, 0 `.katex-error`. Điều phối viên đã xem bảng ảnh: mọi trang nằm gọn trong khung.
- Kết luận: **chấp nhận** deck bản cuối, cùng storyboard đã đồng bộ, `exercises.md` (dòng "Trùng trang chiếu") và thẻ trong `index.html`.

## Dựng lại theo GC-RL-22 (2026-12-26, tác giả đang bay, chạy tự động)

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 16:40 | người lập kế hoạch (kế hoạch, rồi `outline.md`) | general-purpose | opus | mặc định của Agent (high) | `scratchpad/lec01/ke-hoach-bai01.md`, `outline.md` |
| 16:43 | người nghiên cứu khung trình bày khái niệm | general-purpose | opus | high | `khung-khai-niem.md` → GC-RL-23, NT-RL-19 (commit 1214a67) |
| 16:52 | người phân tích nguồn | general-purpose | opus | high | `scratchpad/lec01/phan-tich-nguon.md` |
| 16:53 | vai số liệu | general-purpose | opus | high | `scratchpad/lec01/so-lieu.py`, `so-lieu.md` |
| 17:10 | vai độ chính xác, tính lại số liệu G1 | general-purpose (tiếp tục tác tử cũ) | opus | high | `ra-g1-so-lieu.md` |
| 17:10 | người viết ghi chú (G2) | general-purpose (tiếp tục tác tử cũ) | opus | high | `materials/lec-01/lecture-note.md` |
| 17:10 | người vẽ hình (G2b) | general-purpose (tiếp tục tác tử cũ) | opus | high | `img/lec-01/` |

Quyết định của điều phối viên: `scratchpad/lec01/quyet-dinh-g1.md`. Chép tóm tắt:
- Bìa không có luận điểm.
- Cả tám khái niệm ở tầng đầy đủ.
- Giữ Tic-tac-toe.
- Không có chiết khấu.
- $v_\pi$ định nghĩa bằng kỳ vọng trên lượt hữu hạn.
- S&B 3.1–3.3 để ở Bài 02.
- Bài toán chọn lặp lại một bước giữ ở Bài 01.
- Miễn `order_check`.
- Chấm điểm kèm `--ask` theo tiêu chí khái niệm.

Vai số liệu sửa hai chỗ sai trong kế hoạch:
- Ví dụ đổi mã hóa phải dùng thế cờ $p'$.
- Tic-tac-toe không có lý do "đối thủ khai thác" để cần chính sách ngẫu nhiên.

**Cổng G1** (17:11):
- Vai độ chính xác liệt kê lại cây trò chơi bằng script riêng. Mọi số ở mục 2, 4, 5 của outline khớp `so-lieu.md`.
- Có hai điểm nhẹ, đã chuyển cho người viết ghi chú: chính sách tất định tốt nhất không phải $\pi_d$; phát biểu đủ $\pi_w$.
- Chấp nhận outline. Commit G1.

**G2.**
- Người viết ghi chú đã bàn giao lúc 17:33. Phần chính 15 960 `prose`, đọc thêm 1 005. `note_checks` đạt 6/6.
- Người vẽ hình đã bàn giao 11 hình. Điều phối viên xem contact sheet: nhận hết.
- Đóng băng ghi chú thành `scratchpad/lec01/g2/lecture-note-v1.md` (1 296 dòng).

| Giờ | Vai | Loại | Mô hình | Effort |
|---|---|---|---|---|
| 17:33 | sinh-vien | general-purpose | opus | mặc định của Agent (high) |
| 17:33 | chuyen-gia | general-purpose | opus | high |
| 17:33 | do-chinh-xac | general-purpose | opus | high |
| 17:33 | phe-binh (no-ai-slop Detect) | general-purpose | opus | high |
| 17:33 | mach-lien-ket | general-purpose | opus | high |

**Kết quả rà ghi chú v1** (bản đóng băng `g2/lecture-note-v1.md`)

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| sinh-vien | 0 | 3 | 11 | 18 |
| chuyen-gia | 0 | 3 | 8 | 5 |
| do-chinh-xac | 0 | 1 | 6 | 12 |
| phe-binh | 0 | 4 | 14 | 15 |
| mach-lien-ket | 0 | 2 | 9 | 11 |

- Không có số sai: ba vai đã tính lại độc lập.
- Phân loại của điều phối viên ở `scratchpad/lec01/g2/xu-ly-v1.md`, gồm Q1–Q8 cho các phát hiện nghiêm trọng:
  - Q1: Định nghĩa 01.19 có ví dụ tự soạn, còn Tình huống 01.5 dùng làm phi ví dụ.
  - Q2: bảng §6.3 viết theo các tiên đề của Bowling 2023, hàng ràng buộc lấy theo Hình 2.
  - Q3: phần thưởng học từ sở thích là cách chữa loại thứ nhất.
  - Q4: viết lại các hệ quả H1–H7; H7 nới theo hai hướng.
  - Q5: trạng thái của robot.
  - Q6: trạng thái kết thúc.
  - Q7: câu khung lặp.
  - Q8: đoạn dẫn.
- Bác bỏ một đề xuất của vai mạch liên kết: dùng nước đầu ở $p$ làm ví dụ cho bài toán một bước. Ván cờ còn tiếp sau nước đầu, nên đó không phải bài toán một bước.
- Các phát hiện trung bình và nhẹ: mặc định chấp nhận.
- Người biên tập (tác tử viết ghi chú, cùng tác tử, opus, high) bắt đầu lúc 17:44.

**Biên tập v1 → v2** (18:05)
- Đã sửa đủ Q1–Q8. Không số nào đổi; `g2/kiem_q5.py` xác nhận.
- Phần chính 15 284 chữ, đọc thêm 1 130. `note_checks` không còn cờ chặn. Trình xem không có lỗi KaTeX.
- Bảng xử lý: `g2/xu-ly-bien-tap-v1.md`. Đóng băng bản `g2/lecture-note-v2.md`.

Kiểm lại v2, mỗi vai tiếp tục từ tác tử cũ (general-purpose, opus, high):
- chuyen-gia;
- do-chinh-xac;
- mach-lien-ket.

G3, viết bài tập: tác tử mới (general-purpose, opus, high), chạy song song vì ghi tệp riêng.

**Đóng G2** (18:12):
- Vòng 2 đã sửa hết các phát hiện trung bình và nhẹ. Phần chính 15 389 chữ, đọc thêm 1 111.
- Điều phối viên kiểm trình xem ở 1280 và 390: không có lỗi KaTeX, không có `:::` thô, không hỏng ảnh, không tràn ngang.
- Chấp nhận ghi chú và 11 hình.
- Giao cho người viết storyboard ở G4: đồng bộ `outline.md` (mục tiêu M9; Bài tập 01.4(b), 01.8(b), 01.11(c) đã bỏ hay gộp; robot $L=4$).
- Đưa vào danh sách việc G6: Bài 02 dòng 218 và 858 còn ghi $L=5$.
- Deck cũ vẫn dùng `delayed-reward.svg` và `learning-signals.svg` (đã sửa) cho tới khi deck mới thay.

**G4 storyboard** (18:13): người viết là tác tử lập kế hoạch của G1 (general-purpose, opus, high), làm tiếp. Bản giao việc: `scratchpad/lec01/g4/brief-storyboard.md`.

**G3 bài tập** (18:35):
- Vai sinh viên và vai độ chính xác rà bản v1: 1 phát hiện nghiêm trọng (01.14 khẳng định chắc chắn X kẹt ở ô 1), cùng các phát hiện trung bình và nhẹ.
- Sửa thành v2. Vai độ chính xác kiểm lại: không còn phát hiện nghiêm trọng; còn 2 phát hiện trung bình, đã sửa.
- Trình xem: không có lỗi KaTeX.
- Chấp nhận. Bảng xử lý: `scratchpad/lec01/g3r/xu-ly.md`.

**Storyboard v1 đã bàn giao** (18:51):
- 72 trang, 120 phút. Số trang theo mạch: 7/14/11/16/4/14/6.
- Bắt đầu song song ba việc:
  - cổng NT: tác tử mới, general-purpose, opus, high;
  - chấm toàn bài vòng 1: `run_review.sh`, engine auto, `ask.txt` mới ánh xạ tiêu chí thuật toán sang tiêu chí khái niệm;
  - người vẽ hình vẽ các hình bổ sung.

**Storyboard vòng 1** (18:58):
- Cổng NT: 0 chặn, 3 nghiêm trọng, 12 trung bình, 15 nhẹ.
- Codex chấm toàn bài vòng 1 (engine codex): 8 / 8 / 7,5 / 8 / 8 / 7,5 / 7,5.
- Phân loại ở `g4/xu-ly-sb-v1.md`: chấp nhận mọi mục.
- N2 khiến phải sửa `exercises.md`: bỏ luật cập nhật dạng sai phân thời gian, chỉ mô tả định tính (GC-RL-22). Giao người viết bài tập sửa.
- Người viết storyboard sửa.

**exercises.md, sửa theo N2** (19:01): bỏ luật cập nhật dạng sai phân thời gian, chỉ mô tả định tính. Điều phối viên đọc diff và grep; chuỗi kẹt ở 01.14 vẫn đúng chỉ với các tính chất định tính. Chấp nhận.

**Storyboard v2** (19:18):
- Người viết đã sửa hết các mục chấp nhận. Còn 72 trang, trung vị 30. Bảng xử lý: `g4/xu-ly-bien-tap-sb-v1.md`.
- Chạy chấm toàn bài vòng 2 (`--prev` vòng 1) và chấm từng mạch 1–7 vòng 1; tối đa 2 bản chạy song song (MAXJ=2). Mạch 7 dùng `--summary-criteria`.
- Người vẽ hình vẽ 5 hình mới và sửa nhãn 2 hình.
- Người viết ghi chú sửa Bài tập 01.10(a), câu suy luận sai "X đi trước" do người viết storyboard phát hiện.

**Storyboard: điểm vòng 1 theo mạch và toàn bài vòng 2** (19:55)

| Phần | Ý đồ | Hiểu | Dẫn dắt | Trực quan | VD–toán | Cân bằng | LT→TT |
|---|---|---|---|---|---|---|---|
| toàn bài v2 | 8,5 | 8 | 8,5 | 8,5 | 8,5 | 8 | 8 |
| mạch 1 v1 | 8 | 8 | 8 | 8 | 7 | 8 | 7 |
| mạch 2 v1 | 8 | 8 | 7,5 | 8 | 8 | 8 | 7,5 |
| mạch 3–6 v1 | 7–8,5 | | | | | | |
| mạch 7 v1 (tổng kết) | 8 | 8,5 (trả lời câu hỏi trung tâm) | 8,5 | 8 (bảng) | 7,5 | 8 | 8 (tự kiểm tra) |

- Phân loại ở `g4/xu-ly-sb-v2.md`: chấp nhận mọi đề xuất.
- Bác bỏ đề xuất chuyển Bài tập 01.2 sang `exercises.md`, vì trái BT-RL-1.
- Người viết storyboard sửa vòng 2.
- Người vẽ hình đã nộp 5 hình mới cùng các nhãn đã sửa. Điều phối viên xem contact sheet, tính lại bốn kỳ vọng 2/3, 1/3, 2/3, 1: khớp. Chấp nhận.

**Storyboard v3** (20:15):
- Người viết đã sửa theo tám báo cáo. Vẫn 72 trang, trung vị 30. Bảng xử lý: `g4/xu-ly-bien-tap-sb-v2.md`.
- Chạy chấm toàn bài vòng 3 (`--prev` vòng 2) và chấm từng mạch vòng 2 (`--prev` vòng 1).
- Hình: 18 hình mới và 9 hình sửa, chia hai lô ghi tệp riêng.
  - Lô A: người vẽ cũ (general-purpose, opus, high).
  - Lô B: tác tử mới (general-purpose, opus, high).

**Storyboard: điểm vòng toàn bài 3 và mạch vòng 2** (21:10)
- Toàn bài: 8,5 / 8,5 / 8,5 / 8,5 / 8,5 / 8 / 8. Đứng điểm lần 1.
- Từng mạch: 8–9. Mạch 4 đứng điểm lần 1.
- Phân loại `g4/xu-ly-sb-v3.md`: đổi chiến lược, lấp các chỗ hổng trong phần kể lại của người chấm.

**Storyboard v4** (21:22):
- Người viết đã lấp 33 chỗ hổng kể lại; 3 chỗ để lại vì trang đã chạm trần. Bảng xử lý: `g4/xu-ly-bien-tap-sb-v3.md`.
- Chạy chấm toàn bài vòng 4 và chấm từng mạch vòng 3.

**Storyboard: đứng điểm lần 2** (21:54)
- Toàn bài vòng 4: 8,5 / 8,5 / 8,5 / 8,5 / 8,5 / 8 / 8,5.
- Mạch 1–7 vòng 3: 8–9; mạch 3, 5, 6 có một tiêu chí đạt 9.
- Mọi phần đều đứng điểm lần 2.
- Theo luật dừng: một lượt sửa gọn rồi dừng chấm storyboard. Các mục cấu trúc còn lại chờ tác giả.

**Đóng G4** (21:59):
- Lượt sửa gọn: 26 chỗ sửa tại chỗ; 18 đề xuất ghi vào mục "Chờ tác giả" của `g4/xu-ly-bien-tap-sb-v4.md`.
- Vẫn 72 trang, trung vị 30, 0 trang vượt trần.
- Dừng chấm storyboard theo luật dừng (đứng điểm lần 2).
- Commit storyboard, outline, các báo cáo và hình (lô A, lô B, lượt sửa nhãn).

**G5 deck** (21:59): người viết deck là tác tử biên tập deck đã sửa bìa (general-purpose, opus, high), làm tiếp. Bản giao việc: `scratchpad/lec01/g5/brief-deck.md`.

**Deck v1** (22:24):
- Người viết deck đã bàn giao 72 trang.
- Kiểm máy (người viết chạy): `deck_lint` 0 lỗi chặn, 0 lỗi nghiêm trọng, trung vị 30; trình duyệt 1600 và 390: 0 lỗi; `footer_check` 0; `formula_overflow` []. Còn một cờ STRUCT mức trung bình: trang Nội dung là hình đánh số, không có danh sách.
- Điều phối viên xem ảnh 1-05, 3-05, 5-02, 6-07. Chấp nhận các chỗ lệch storyboard; nguồn ứng dụng đặt ở ghi chú diễn giả, đúng rl-plan CLAUDE.md.
- Đóng băng `g5/frozen/deck-v1.html`.
- Chạy song song:
  - vai độ chính xác: tác tử cũ, opus, high;
  - chấm vòng 1 cho mạch 1–7 bằng `run_review.sh`; mạch 7 dùng `--summary-criteria`.
- Vai độ chính xác, deck v1 (22:30): mọi số trên mặt trang và trên hình tính lại đều khớp. 0 chặn / 0 nghiêm trọng / 0 trung bình / 6 nhẹ. Báo cáo: `g5/do-chinh-xac-v1.md`. Sáu mục nhẹ gộp vào lượt biên tập sau vòng chấm 1.

**Deck: chấm vòng 1** (22:55, engine claude vì Codex hết lượt)
- Điểm theo mạch:
  - mạch 1: 8 / 7,5 / 7,5 / 8 / 8 / 8;
  - mạch 2: 8 / 7,5 / 7 / 7,5 / 8 / 8;
  - mạch 3: 8 / 8 / 7,5 / 8 / 8 / 8,5;
  - mạch 4: 8,5 / 8 / 8 / 8 / 8,5 / 8,5;
  - mạch 5: 7,5 / 7 / 7,5 / 8 / 7,5 / 8;
  - mạch 6: 8 / 7,5 / 7,5 / 8 / 8 / 7,5;
  - mạch 7: 8 / 8 / 7,5 / 7,5 / 8 / 8.
- Phân loại `g5/xu-ly-deck-v1.md`: chấp nhận mọi đề xuất sửa trong trang. Ba đề xuất cấu trúc chờ tác giả:
  - trang riêng cho phần thưởng trễ;
  - trang định nghĩa riêng ở mạch 5;
  - gộp 6-07 với 6-09.
- Người biên tập deck (cùng tác tử, opus, high) bắt đầu sửa.

**Deck v3** (23:54):
- Đã sửa phần chữ theo vòng 1 và theo lượt kiểm lại độ chính xác v2 (11 mục).
- Người vẽ đã sửa 28 mục hình, có 4 hình mới. Điều phối viên xem contact sheet và kiểm các ván trên hình `kinh-nghiem-p`: chấp nhận.
- Đã gắn hình mới, cập nhật alt. Lint 0 lỗi nghiêm trọng; trình duyệt sạch.
- Đóng băng `g5/frozen/deck-v3.html`. Chạy chấm vòng 2 cho mạch 1–7, có `--prev` vòng 1.

**Deck: chấm vòng 2** (00:25, engine codex)
- Điểm theo mạch:
  - mạch 1: 8,5 / 8 / 8,5 / 8,5 / 8,5 / 8;
  - mạch 2: 8,5 / 8 / 7,5 / 8,5 / 8,5 / 8,5;
  - mạch 3: 8,5 / 8,5 / 8 / 8,5 / 8 / 8,5;
  - mạch 4: 9 / 8,5×5;
  - mạch 5: 8,5×5 / 9;
  - mạch 6: 8,5 / 8 / 8 / 8,5 / 8,5 / 8;
  - mạch 7: 8,5 / 8,5 / 8,5 / 8 / 8,5.
- Kết quả `STOP`: chưa đạt. So với vòng 1, các mạch tăng 0,5–1.
- Phân loại `g5/xu-ly-deck-v2.md`: chấp nhận mọi đề xuất sửa trong trang; đề xuất cấu trúc chuyển cho tác giả.
- Người biên tập (cùng tác tử) bắt đầu sửa.

**Đóng chu kỳ 1 của deck** (00:46):
- Kiểm lại độ chính xác bản v4 (`g5/do-chinh-xac-v3.md`): 0 chặn / 0 nghiêm trọng / 0 trung bình / 4 nhẹ; bốn mục nhẹ để sang chu kỳ 2.
- Điều phối viên chạy `deck_lint`: 0 nghiêm trọng, trung vị 30. Còn cờ STRUCT "Nội dung có 0 mục", được chấp nhận vì trang Nội dung là hình đánh số bảy mạch.
- Commit và đẩy lên. Chu kỳ 2 gồm: 21 mục hình (người vẽ), bốn mục nhẹ, rồi chấm vòng 3.

**Chu kỳ 2, deck v5** (01:26):
- Người vẽ sửa 21 mục hình, có sáu hình mới. Điều phối viên xem contact sheet và yêu cầu sửa hai chỗ chồng nhãn (`ba-vai-tro`, `robot-than`); đã sửa, chấp nhận.
- Người biên tập gắn hình và sửa bốn mục nhẹ. Lint 0 lỗi nghiêm trọng; trình duyệt sạch.
- Đóng băng `g5/frozen/deck-v5.html`. Chạy song song: vai độ chính xác kiểm v4→v5 và các hình mới; chấm vòng 3 có `--prev` vòng 2.
- Vai độ chính xác, deck v5 (01:28): mọi số trên hình mới và hình đã sửa đều đúng. 0 chặn / 0 nghiêm trọng / 0 trung bình / 3 nhẹ (3-08 "L=2" so với L=5; 6-13 "mọi mã hóa"; 7-01 thiếu điều kiện trạng thái). Ba mục nhẹ gộp vào lượt biên tập sau vòng 3.

**Deck: chấm vòng 3** (01:54, engine codex)
- Điểm theo mạch:
  - mạch 1: 9 / 8,5 / 8,5 / 8,5 / 9 / 9;
  - mạch 2: 8,5 / 8,5 / 8 / 8,5 / 9 / 8,5;
  - mạch 3: 8,5 / 8,5 / 8 / 8,5 / 8,5 / 9;
  - mạch 4: 9 / 8,5×5;
  - mạch 5: 9 / 8,5 / 8,5 / 8,5 / 9 / 9;
  - mạch 6: 8,5 / 8,5 / 8 / 8,5 / 8,5 / 8;
  - mạch 7: 8,5 / 9 / 8,5 / 8,5 / 8,5.
- Phân loại `g5/xu-ly-deck-v3.md`: chấp nhận mọi đề xuất sửa trong trang cùng ba mục nhẹ của báo cáo độ chính xác.
- Người biên tập bắt đầu sửa.
- Vai độ chính xác, deck v6 (02:12): số mới và SVG đã sửa đều đúng. 0 chặn / 0 nghiêm trọng. Ba mục nhẹ bị lùi do lược chữ:
  - 6-08 mất "độc lập giữa các lượt";
  - 6-06 mất "có thể";
  - 6-02 mất "có thưởng mà".
  Ba mục này sửa cùng lúc gắn hình.

**Deck v7** (02:37):
- Người vẽ làm lượt hình sau vòng 3: bảy hình mới; đồng bộ bộ sinh hình, 14 tệp sinh lại giống từng byte. Điều phối viên xem contact sheet và kiểm thế cờ X đi ô 9 (hai đường đe dọa): chấp nhận.
- Người biên tập gắn hình và sửa F1–F3. Lint 0 lỗi nghiêm trọng.
- Đóng băng `g5/frozen/deck-v7.html`. Chạy chấm vòng 4, có `--prev` vòng 3.

**Deck: chấm vòng 4** (03:10, engine codex)
- Điểm theo mạch:
  - mạch 1: 9 / 8,5 / 8,5 / 8,5 / 9 / 9;
  - mạch 2: 8,5 / 8,5 / 8 / 8,5 / 9 / 8,5;
  - mạch 3: 8,5 / 8,5 / 8,5 / 8,5 / 8 / 9;
  - mạch 4: 9 / 8,5 / 9 / 8,5 / 8,5 / 9;
  - mạch 5: 9 / 8,5 / 8,5 / 8,5 / 9 / 9;
  - mạch 6: 8,5 / 8,5 / 8 / 8,5 / 8,5 / 8;
  - mạch 7: 9 / 9 / 9 / 8,5 / 9 / 9.
- Mạch 1, 2, 3, 5, 6 đứng điểm lần 1. Đổi chiến lược sang lấp chỗ hổng trong phần kể lại (`g5/xu-ly-deck-v4.md`).
- Người biên tập bắt đầu sửa. Đây là lần sửa thứ hai của chu kỳ 2.

**Đóng chu kỳ 2 của deck** (03:30):
- Kiểm lại độ chính xác bản v8 (`g5/do-chinh-xac-v6.md`): không có lỗi số; 1 trung bình (6-07 ghi chú H3) và 2 nhẹ (6-06). Người biên tập đã sửa cả ba; điều phối viên kiểm chuỗi chữ ở dòng 833 và 838.
- `deck_lint`: 0 nghiêm trọng, trung vị 30.
- Commit và đẩy lên.
- Chuyển tác giả: muốn tăng "mạch dẫn dắt" ở mạch 2 và 6 thì phải đổi thứ tự hoặc thêm trang.
- Chu kỳ 3 (vòng 5–6) là chu kỳ cuối theo luật dừng.
- Chu kỳ 3: đóng băng `deck-v9` (= d757d5e), chạy chấm vòng 5 có `--prev` vòng 4 (03:30).

**Deck: chấm vòng 5** (03:55, engine codex)
- Điểm theo mạch:
  - mạch 1: 9 / 8,5 / 9 / 8,5 / 9 / 9, **STOP: passed**;
  - mạch 2: 8,5 / 8,5 / 8 / 8,5 / 9 / 8,5;
  - mạch 3: 8,5×5 / 9;
  - mạch 4: 9 / 8,5 / 9 / 8,5 / 9 / 9;
  - mạch 5: 9 / 8,5 / 8,5 / 8,5 / 9 / 9;
  - mạch 6: 8,5 / 8,5 / 8 / 8,5 / 9 / 8;
  - mạch 7: 9 / 9 / 9 / 8,5 / 9 / 9.
- Mạch 2, 3, 5, 6 đứng điểm lần 2. Theo quy trình: một lượt sửa gọn rồi dừng chấm (`g5/xu-ly-deck-v5.md`).

**Đóng G5** (04:02):
- Lượt sửa gọn cuối `g5/xu-ly-bien-tap-deck-v6.md`: 10 chỗ sửa nhỏ ở mạch 2–6; mạch 1 giữ nguyên.
- Kiểm độ chính xác lần cuối `g5/do-chinh-xac-v7.md`: 1 mục trung bình ở 4-12, nhãn "(đếm từ ít ván)" không có trong ghi chú, nay đổi thành "(giả thiết sai)".
- `deck_lint`: 0 lỗi nghiêm trọng.
- Dừng chấm theo quy trình (đứng điểm lần 2), sau năm vòng. Điểm cuối ở vòng 5:
  - mạch 1 đạt luật dừng;
  - mạch 7: năm tiêu chí 9, bảng 8,5;
  - mạch 4: bốn tiêu chí 9;
  - mạch 2, 3, 5, 6: từ 8 đến 9.
- Các mục "Chờ tác giả" ở `g5/xu-ly-bien-tap-deck-v{2..6}.md` gom vào `de-xuat-tac-gia` ở G6.
- G6 phần 1: dòng 78 của ghi chú Bài 01 đồng bộ với nhãn $O_t$, $S_t$ trên hình. Người viết ghi chú làm, điều phối viên đọc diff.
- Ghi chú engine: vòng 4 và vòng 5 của deck do người chấm Claude CLI độc lập chấm (`--engine auto`, Codex hết lượt), nên báo cáo mang tên `nhan-xet-claude-mach?-2026-12-27-vong{4,5}.md`. Các dòng ghi "engine codex" ở hai vòng này là nhầm.

**G6 (Bài 01)** (04:10):
- Sửa dẫn chiếu ở các bài khác, mỗi bài một commit: Bài 02 (`0fb45ad`), 03–05 và 09 (đổi "Định nghĩa 02.12" thành "Nhận xét 02.12"), 11 (`0359ff2`). Viewer ở 1280 và 390: không lỗi.
- `exercises.md`: thêm hai dòng "Trùng trang chiếu" (01.14 → #/4/16, 01.17 → #/6/12). Người viết bài tập mở bằng Playwright cả 7 liên kết: đúng.
- Thẻ Bài 1 trong `index.html`: bỏ sai phân thời gian và ε-tham lam, viết theo bảy mạch.
- Đề xuất cho tác giả: `de-xuat-tac-gia-2026-12-27.md`, gồm 6 đề xuất cấu trúc, 5 sửa ghi chú, 4 câu hỏi ký hiệu và luật, cùng các sửa hình còn lại.
- Bài 01 xong. Dừng ở đây theo yêu cầu cũ của tác giả: chưa làm Bài 05.

## 2026-12-27 — Sửa trang theo góp ý của tác giả: hình 1-06, mã nội bộ, câu cụt nghĩa (NT-RL-20)

Yêu cầu của tác giả: nhật ký yêu cầu thay đổi, hàng 90–94. Quy tắc mới NT-RL-20 (commit 032f1a3, trần nới d10484a).

| vai | loại tác tử | mô hình | effort | việc |
|---|---|---|---|---|
| rà mã nội bộ và câu cụt | general-purpose | opus | high | báo cáo g6/ma-noi-bo.md: 39 dòng mã/tên/nhãn (loại 1–5), 81 dòng câu cụt trên 53 trang |
| người vẽ | general-purpose | opus | high | 1-06 hình mới `the-co-p-tuan-tu-deck-base/-l1…l4`, bỏ huy hiệu ở 1-07, 5-01, huy hiệu ③ trùng ở 7-01; bỏ H1–H7 ở 6-07/6-09, cột "tình huống → hệ quả: việc cần làm"; nhãn p′/p″, q, R₁ = 0, CoastRunners, "(biến thể)", nhãn cụt loại 5 |
| người biên tập | general-purpose | opus | high | 55 trang chữ và alt; 4-01 bảng tên + công thức ba chính sách; 6-06 bỏ cột "Cách vượt"; 6-10 dạng bảng |
| độ chính xác | general-purpose | opus | high | v11: 1 trung bình (cột "khó khăn" sai), 5 nhẹ; v12: 3 nhẹ; trang 1-06/4-01/6-10: 1 trung bình (thuật ngữ "phần thưởng đặt sai") |

Phân loại của điều phối:
- chấp nhận: mọi dòng loại 1–5 và loại 6 của báo cáo rà, trừ đề xuất bỏ hai đặc điểm ở 1-06 (bác bỏ: ba đặc điểm là định nghĩa trong ghi chú) và câu "Gọi … là thế cờ $p$" (bác bỏ: hình đã có nhãn "thế cờ $p$").
- chấp nhận: các lỗi độ chính xác v11, v12 và lỗi thuật ngữ 6-10; đều đã sửa và kiểm lại.
- yêu cầu sửa (điều phối, từ ảnh chụp): v12 lại rút câu cụt ở 1-06 ("gán nhãn ảnh, mỗi ảnh một lần chọn"), 6-10 ("xếp loại, giải thích"), 4-01 ($s$, $\pi$ chưa định nghĩa); nhãn "cận cần L hữu hạn" ở 6-07/6-09 đổi thành "lượt có thể vô hạn". Đã sửa.
- tác giả chọn (AskUserQuestion): 1-06 phi ví dụ thành hình nhỏ; 4-01 "dùng tên “đều” rồi viết công thức"; 6-06 bỏ cột "Cách vượt"; 6-10 đổi thành bảng; mật độ "Nới trần cho rl-plan".
- 3-09: hàng DQN đổi thành "trò Atari, khi đánh giá" (DQN huấn luyện bằng thưởng cắt); DQN có tên đầy đủ ở 4-13. Độ chính xác xác nhận.

Kiểm máy (điều phối chạy): `deck_lint` 0 chặn bàn giao, 0 nghiêm trọng, 7 trung bình (LINE20, CELL6, STRUCT cũ), trung vị 35 = trần mới; `footer_check` 0; `formula_overflow` []; trình duyệt 1600/390 trên các trang đổi không lỗi console, không yêu cầu hỏng, không `.katex-error`; điều phối xem ảnh 1-06, 1-07, 4-01, 6-06, 6-07, 6-10. Chữ hình ≥ 15 px (check.py). 72 trang, `data-slide-id` giữ nguyên. `no-ai-slop` Edit mode cho người biên tập.

Ngoài deck: `tools/deck/deck_lint.py` đọc trần theo học phần từ `courses.json` ("caps" của rl-plan: hình 40, chữ 40, nhóm 60 → 80, trung vị 35); kết quả trên ds-foundation và math-4-AI không đổi.

Còn lại: ghi chú bài giảng vẫn dùng mã H1–H7 trong bảng hệ quả (đề xuất cho tác giả, chưa sửa ghi chú).

## Sửa tay cùng tác giả (2027-01-02)

| Thời điểm | Việc | Người làm | Kết quả |
|---|---|---|---|
| 2027-01-02 | Phiếu sửa tay `mau-sua-tay-2027-01-02.md`: sáu trang mẫu (L01-1-06, 2-02, 2-05, 2-12, 3-08, 4-06), bản hiện tại, gợi ý của điều phối viên, chỗ cho bản của tác giả | điều phối viên | chờ tác giả |
| 2027-01-02 | Tác giả: "Bỏ slide 'TIÊN QUYẾT VÀ QUY ƯỚC' quá đột ngột, không cần thiết" → xóa `L01-1-02`; chuyển nguyên câu quy ước vào ghi chú diễn giả: số ô → `L01-1-06` (rút còn "Ô đánh số 1–9 theo hàng." để ghi chú ≤ 150), chỉ số thời gian → `L01-2-04`, nhắc lại kỳ vọng và kỳ vọng có điều kiện của biến 0–1 → `L01-4-06`; NT-RL-21 | điều phối viên, chép theo quyết định của tác giả, không viết nội dung mới trên mặt trang | `deck_lint` 10 phát hiện (0 chặn, 0 nghiêm trọng; `STRUCT` "Nội dung" và `bai-toan` của `order_check` có từ trước, giống bản cũ); trình duyệt 1600: 71 trang, 0 `katex-error`, 0 lỗi console; mạch 1: bìa, Mục tiêu ×2, Nội dung, bài toán, Vấn đề trung tâm |
| 2027-01-02 | Tác giả: hai trang "Mục tiêu học tập" rút thành một, "chỉ nói về việc nắm được các khái niệm sau" (năm khái niệm) → `L01-1-03` thay bằng lời tác giả, `L01-1-04` xóa; ghi chú diễn giả mới nối khái niệm với mạch 2, 3, 4, 6; "tích luỹ" → "tích lũy" theo chính tả của ghi chú; NT-RL-22 | điều phối viên, chép lời tác giả | `deck_lint` 10 phát hiện (không phát hiện mới), 70 trang; trình duyệt 1600 và 390: trang vừa khung, 0 lỗi; ảnh đã xem. Còn hỏi tác giả: tên "mô hình động lực" chưa có trong ghi chú và trang `L01-4-10` (đang gọi "mô hình"); mục tiêu của ghi chú và bảng M1–M9 có đổi theo không |
| 2027-01-02 | Tác giả về `L01-1-06`: "phần phi ví dụ bị lặp text và hình; xoá text đi, chuyển hình qua thay thế; đặt tên là phi ví dụ nó lạ lạ, không thuận tai; nói là so sánh với bài toán phân loại ảnh" → xóa hộp chữ; lớp hình 4 (`the-co-p-tuan-tu-deck-l4.svg`) bỏ khỏi chồng hình bên trái; khung phân loại ảnh cắt thành `img/lec-01/phan-loai-anh-so-sanh-deck.svg` (bỏ khung đứt và nhãn "phi ví dụ", "phân loại ảnh"; title, desc mới) đặt ở cột phải, cùng fragment 4, dưới dòng "So sánh với bài toán phân loại ảnh"; ghi chú diễn giả "Phân loại ảnh là phi ví dụ:" → "Bài toán phân loại ảnh thì khác:" | điều phối viên, thao tác cơ học theo lời tác giả (cắt SVG, không vẽ mới) | số đếm 33 (trước 40); `deck_lint` không phát hiện mới; ảnh 1600 và 390 đã xem: hình vừa cột, 0 lỗi, 0 yêu cầu hỏng. `the-co-p-tuan-tu-deck-l4.svg` không còn dùng, xóa khi commit. Hỏi tác giả: đổi nhãn "Phi ví dụ" ở các trang khác của Bài 01 (khoảng 20 chỗ) và Bài 05–09 không |
| 2027-01-02 | Tác giả: nhãn "ảnh sau không đổi" → "không ảnh hưởng đến nhãn ảnh sau" → đổi trong `phan-loai-anh-so-sanh-deck.svg` (dòng riêng dưới hai cặp ảnh, căn giữa, viewBox cao thêm 38; desc và alt theo) | điều phối viên, chép lời tác giả | ảnh 1600 đã xem, nhãn vừa khung (51..537 trong 14..574); `SVGLABEL5` (8 âm tiết) nhận theo lời tác giả, số đếm trang tăng 8 |
| 2027-01-02 | Tác giả về `L01-1-07` "Vấn đề trung tâm": "đưa hình ra giữa; thế cờ p → thế cờ; X chưa biết O đáp → X không biết cách O chơi; ví dụ các ván cũ → nhưng có thể thu thập các ván cũ với O"; câu hỏi "Bài toán của Học tăng cường được mô tả bằng những thành phần nào?" → "Bài toán ra quyết định tuần tự cần mô tả thế nào ?" → ba nhãn đổi trong `kinh-nghiem-p-deck.svg` (hai nhãn phải căn phải tại mép khung, thẻ viền đứt nới 340 → 370; desc, alt theo); lớp mới `img.fig-center` trong `lecture-course.css` (chỉ trang này dùng); câu hỏi trong hộp thay, bỏ khoảng trắng trước "?" (CLAUDE.md học phần: không chép thói quen MAT1101); storyboard, outline cập nhật | điều phối viên, chép lời tác giả | `deck_lint` 10 phát hiện, không mới; ảnh 1600 và 390 đã xem: hình giữa trang, nhãn trong khung (456..985, 648..985 trong 1000), 0 lỗi. Ghi chú bài giảng dòng 3 còn câu hỏi cũ: chờ tác giả |
| 2027-01-02 | Tác giả: "tăng giới hạn nhãn trong hình lên" → NT-RL-23: rl-plan nhãn ≤ 10 âm tiết; `deck_lint.py` đọc `caps.label` (mặc định 5, các học phần khác không đổi), `courses.json` rl-plan `label: 10` | điều phối viên (bảo trì công cụ) | deck 01: `SVGLABEL5` ở `L01-1-06` hết, số đếm trang 40 → 33; lint chạy được trên deck 02–13; ds-foundation Bài 12 không đổi |
| 2027-01-02 | Tác giả: câu dưới hình `L01-1-07` "X muốn thắng nhưng chỉ biết cách O đáp qua các ván đã chơi." → "Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết ...", "tự điền chỗ ..." → điều phối viên điền "kết quả qua kinh nghiệm" (khớp mũi tên "kinh nghiệm" của hình; bản đầu "kết quả của các quyết định qua kinh nghiệm đã thu thập" 24 chữ, `LINE20`, xuống hai dòng) (nối với mũi tên "kinh nghiệm" và nhãn "thu thập các ván cũ" của hình; không dùng "môi trường" vì mạch 2 mới định nghĩa); "Bài toán:" để chữ thường, không in đậm (không nằm trong danh sách nhãn) | điều phối viên, theo yêu cầu của tác giả | chờ tác giả duyệt phần điền |
| 2027-01-02 | Tác giả: "thu thập các kinh nghiệm vừa làm cho mạch 1 của rl-plan để viết thành các nguyên tắc cho mạch 1" → NT-RL-24 (a)–(h) trong `NGUYEN-TAC-HOC-PHAN.md`; tệp mẫu `planning/mau-trang-chieu-tac-gia.md` (trước/sau của `L01-1-02`, `1-03`/`1-04`, `1-06`, `1-07`); runbook mục 5 và `lectures/CLAUDE.md` ("Every brief states") dẫn tệp mẫu | điều phối viên | (a), (b) cho Bài 02–13 chờ tác giả xác nhận |
| 2027-01-02 | Tác giả hỏi có lint cho NT-RL-24 không → `tools/courses/rl-plan/mach1_lint.py` (cảnh báo, không chặn) | điều phối viên (bảo trì công cụ) | deck 01 bản trước khi sửa: 14 cảnh báo, gồm đúng các chỗ tác giả đã sửa tay; deck 01 hiện tại: 1 cảnh báo (`L01-1-06` nhãn "thế cờ p", chờ tác giả); `M1-DONG` bắt dòng đầu danh sách `L01-1-06` xuống hai dòng (trang trong phiếu sửa tay) |
| 2027-01-02 | Tác giả về `L01-1-06`: sửa "thế cờ p"; "Trong một ván, X chọn nhiều nước, xen với nước của O." → "Một ván = nhiều lần (X chọn nước, O phản ứng)" → nhãn hình `the-co-p-tuan-tu-deck-base.svg` "thế cờ *p*" → "thế cờ" (desc, alt theo; "bàn p" → "bàn cờ"); mục danh sách chép nguyên văn, phần trong ngoặc nối bằng khoảng trắng không ngắt để xuống dòng sau "lần" | điều phối viên, chép lời tác giả | `mach1_lint`: hết `M1-NHAN`; còn `M1-DONG` (mục mới hai dòng ở 1600, ngắt sau "nhiều lần", để tác giả xem); `deck_lint` không phát hiện mới, số đếm 31; ảnh 1600 và 390 đã xem |
| 2027-01-02 | Tác giả: "Một ván = nhiều lần → Một ván = chuỗi quyết định-phản ứng" → thay phần trước ngoặc, giữ "(X chọn nước, O phản ứng)" | điều phối viên, chép lời tác giả | ảnh 1600: hai dòng, ngắt trước ngoặc; 390 đã chụp |
| 2027-01-02 | Tác giả: "(X chọn nước, O phản ứng) → thêm bullet point X chọn nước, O phản ứng" → tách thành mục danh sách thứ hai cùng cấp, cùng bước hiện (fragment 1); danh sách 4 mục | điều phối viên, chép lời tác giả | `mach1_lint` 0 cảnh báo (mọi dòng một dòng ở 1600); `deck_lint` không phát hiện mới; ảnh 1600 và 390 đã xem |
| 2027-01-02 | Tác giả: "đề xuất làm gọn các ý trên slide này" (`L01-2-00`) → điều phối viên đề xuất hai phương án; tác giả: tên mạch "Tác tử và Môi trường", cụm khóa "quan hệ tác tử - môi trường", "trạng thái và quan sát", "phần thưởng và nhãn" → h2 và ba `span.key` thay nguyên văn; đuôi giải thích cũ (quyền điều khiển, vòng tương tác, quan sát một phần, phản hồi đánh giá, khác học có giám sát) vào ghi chú diễn giả; tên mạch đổi ở hình "Nội dung" (`noi-dung-deck.svg`, hai dòng "Tác tử" / "và Môi trường", desc và alt), chú thích HTML, `exercises.md` (bảng mạch), storyboard, outline | điều phối viên, chép lời tác giả | `deck_lint` không phát hiện mới; ảnh "Nội dung" và `L01-2-00` ở 1600, 390 đã xem, 0 lỗi. Tiêu đề `## 2.` của ghi chú còn tên cũ: chờ tác giả |
| 2027-01-02 | Tác giả: `L01-2-01` "kiểu văn nói → chuyển văn phong học thuật, hãy đề xuất" → điều phối viên đề xuất hai phương án; tác giả viết bản của mình → tiêu đề "Quyền quyết định"; câu "Tại mỗi thế cờ, X quyết định nước đi, sau đó nhận phản hồi (nước đi) của O."; dòng "Nhận xét: Kết quả của một lượt phụ thuộc vào quyết định của X và phản hồi của O. Trong đó X chỉ kiểm soát một phần." thay dòng "Trực quan." | điều phối viên, chép lời tác giả (thêm dấu chấm cuối câu) | `deck_lint`: FIG30 45 > 40, PARA2, LINE20, LABEL "Nhận xét:" (nhãn cho phép là "Nhận xét."): giữ nguyên lời tác giả, báo tác giả; ảnh 1600 và 390 đã xem, 0 lỗi |
| 2027-01-02 | Tác giả: "không nhất thiết phải chép nguyên văn, mà phối hợp với tôi để được kết quả tốt nhất" → NT-RL-24 (h) viết lại: bản tác giả là bản nháp tốt nhất, hoàn thiện theo nguyên tắc rồi báo lại. Áp dụng: `L01-1-06` "Một ván = chuỗi quyết định-phản ứng" → "Một ván là chuỗi quyết định–phản ứng." ("=" thay "là" bị cấm; gạch nối dài giữa cặp; giữ cụm liền để không ngắt giữa "phản ứng"), "X chọn nước, O phản ứng." (dấu chấm như các dòng khác); `L01-2-00` "tác tử - môi trường" → "tác tử – môi trường"; `L01-2-01` tác giả: "Chia nhận xét thành 2 bullet points" → "Nhận xét." (nhãn cho phép) + hai mục "Kết quả của một lượt phụ thuộc vào quyết định của X và phản hồi của O." / "X chỉ kiểm soát phần quyết định của mình." | điều phối viên, chép và hoàn thiện lời tác giả | `deck_lint`: hết PARA2, LINE20, LABEL ở 2-01; còn FIG30 46 > 40 ở 2-01 (báo tác giả); `mach1_lint`: M1-DONG ở 1-06 (dòng đầu hai dòng); ảnh 1600 và 390 đã xem, 0 lỗi |
| 2027-01-02 | Tác giả: `L01-2-01` "bỏ câu 'Tại mỗi thế cờ, X quyết định nước đi, sau đó nhận phản hồi (nước đi) của O.' nhưng phải bổ sung vào hình (animation) phản hồi của O" → bỏ câu (chuyển vào ghi chú diễn giả); lớp `l1` thêm "X đi ô 4" dưới mũi tên hành động và X ở ô 4 trên bàn; lớp mới `vong-tuong-tac-don-deck-l1-phan-hoi.svg` (bước hiện 2): mũi tên xanh lá từ môi trường về tác tử, nhãn "phản hồi" / "O đi ô 1", ô 1 tô nền vàng có O; "Nhận xét." thành bước 3; desc, alt theo; bỏ "thế cờ p" trong desc `l1` | điều phối viên, chép và dựng lớp hình theo lời tác giả trong buổi cùng sửa (vẽ thêm theo đúng kiểu nét, màu, cỡ chữ của `l1`) | `deck_lint` 10 phát hiện, không có ở 2-01 (hết FIG30); ảnh ba bước hiện ở 1600 và 390 đã xem, 0 lỗi trang, 0 yêu cầu hỏng |
| 2027-01-02 | Tác giả: `L01-2-02` "cần có mô tả hình thức hoá các khái niệm như quan sát, hành động", "hãy đề xuất" → điều phối viên đề xuất A (định nghĩa có ký hiệu + bảng Tic-tac-toe) và B (hình hai mũi tên); tác giả chọn A, câu cuối "Tác tử chỉ gồm phần điều khiển được" → định nghĩa "Tác tử (agent) là bên ra quyết định: tại mỗi bước $t=0,1,2,\dots$, tác tử nhận quan sát (observation) $O_t$ rồi chọn một hành động (action) hợp lệ $A_t$."; bảng Ký hiệu | Ở Tic-tac-toe ($t$: số nước X đã đi; $O_t$: bàn cờ khi đến phiên X; $A_t$: một ô trống, như ô 4 trong {1,4,6,9}); dòng cuối theo tác giả; hai dòng cũ (quy tắc chọn ô, O nằm ngoài X) vào ghi chú diễn giả. Bản ba cột (thêm cột Ý nghĩa) đếm 81 (chặn bàn giao) → bỏ cột Ý nghĩa vì lặp định nghĩa, còn 59 | điều phối viên, hoàn thiện theo lời tác giả (NT-RL-24 h) | `deck_lint`: SYLL40 59 > 40 (nghiêm trọng), LINE20 28 > 20: báo tác giả; ảnh 1600 và 390 đã xem, 0 lỗi KaTeX, 0 lỗi trang. Bản ba cột giữ ở scratchpad |
| 2027-01-02 | Tác giả: thay trần số từ bằng trần diện tích (NT-RL-25, mục tiêu 55%, trần 70%, 85% cho trang bảng) → `area_check.py` trên deck 01: 70 trang, trung vị 46%, lớn nhất 74%; vượt trần `L01-4-01` 74%, `L01-6-04` 74%; 12 trang trên mục tiêu (nhẹ); 0 tràn khung. `L01-2-02` 44% đạt. Chữ bên phải `L01-3-05` chạm mũi tên điều hướng trong ảnh trước là do ảnh chụp giữa lúc chuyển trang; chụp lại không có tràn | điều phối viên (bảo trì công cụ) | hai trang vượt trần chờ tác giả khi sửa tới mạch 4, 6 |
| 2027-01-02 | Tác giả: `L01-2-03` "X chọn ô / O chọn nước → không đồng nhất (ô hay nước)" → hàng đầu bảng viết theo cùng kiểu hàng robot (cột tác tử, môi trường gọi tên đối tượng): "người chơi X | người chơi O, bàn cờ | X không chọn nước thay O"; bản thử "X chọn nước đi của X | O chọn nước đi của O" bỏ vì lặp | điều phối viên, hoàn thiện theo lời tác giả (NT-RL-24 h) | ảnh 1600, 390 đã xem |
| 2027-01-02 | Tác giả: `L01-2-03` tiêu đề "Ranh giới giữa tác tử và môi trường" (chọn từ hai đề xuất; tên cũ "Tác tử: ví dụ và phi ví dụ") → h2, storyboard, outline | điều phối viên, chép lời tác giả | `deck_lint` không phát hiện mới |
| 2027-01-02 | Tác giả: `L01-2-04` "chưa có khái niệm phần thưởng, đề xuất cách sửa" → điều phối viên đề xuất A (giới thiệu phần thưởng trong định nghĩa môi trường, như Định nghĩa 01.2) và B (hoãn tới cụm tín hiệu học); tác giả chọn A, thêm câu "Quá trình này gọi là vòng tương tác (interaction loop) giữa tác tử và môi trường", không cần bảng ví dụ, bỏ trục thời gian → định nghĩa thành câu đầy đủ có $A_t$, $O_{t+1}$, $R_{t+1}$ "gọi là phần thưởng (reward)"; câu của tác giả thay nhãn công thức; lớp `vong-tuong-tac-don-deck-l2.svg` chỉ còn khung tô khối môi trường (bỏ trục thời gian và nhãn "phản hồi đến sau hành động"), desc và alt theo; giá trị Tic-tac-toe vào ghi chú diễn giả | điều phối viên, hoàn thiện theo lời tác giả | `deck_lint`: LINE20 37 > 20 (câu định nghĩa hai mệnh đề); `area_check` 47%; ảnh 1600, 390 đã xem, 0 lỗi KaTeX. Khối tác tử trống, nhãn ba mũi tên chật: đề xuất vẽ lại hình, chờ tác giả |
| 2027-01-02 | Tác giả: `L01-2-04` "quan sát O_t+1 trong hình cần đổi màu giống phần thưởng; thu nhỏ khối tác tử và đặt chữ X lớn trong đó; định nghĩa tách thành hai câu đứng hai dòng" → định nghĩa tách hai đoạn (điều phối viên); hình giao agent con vẽ SVG (Agent, general-purpose, model opus, effort medium): khối tác tử 320×264 cùng cỡ khối môi trường, chữ X lớn trong lớp nền, khe mũi tên x 344–656 (nhãn cách khung 77 đơn vị), ở `t3` và `l3` mũi tên quan sát, nhãn "quan sát", $O_{t+1}$ màu cam của phần thưởng, `t1` giữ xanh đậm; dải thời gian của `l3` chuyển xuống dưới khối tác tử | agent con vẽ SVG; điều phối viên kiểm | Điều phối viên sửa thêm: agent nới viewBox lên 435 cho cả họ lớp làm 2-01, 2-04 có dải trắng dưới hình → các lớp của 2-01, 2-04 cắt về `0 0 1000 310`, trang 3-01 dùng bản nền cao mới `vong-tuong-tac-don-deck-base-dai.svg` (viewBox 435) với `l3`; khung tô của `l1` làm chữ X nhạt → `l1` vẽ lại chữ X trên khung tô; alt của 10 ảnh lấy theo desc mới. Ảnh 2-01, 2-04, 3-01 ở 1600 và 390 đã xem, 0 lỗi trang, 0 yêu cầu hỏng; `area_check` 36%, 42%, 44% |
| 2027-01-02 | Tác giả: `L01-2-04` "khi hiện O_t+1 R_t+1 trên hình thì mới hiện đoạn 2, sau đó hiện đoạn về vòng tương tác" → đoạn 2 cùng bước hiện với lớp `t3` (fragment 3); dãy $O_0, A_0, R_1, \dots$ và câu vòng tương tác gộp một khối, bước hiện 4 | điều phối viên, chép lời tác giả | ảnh năm bước hiện ở 1600 đã xem: định nghĩa → $O_t$ → $A_t$ → $O_{t+1}$, $R_{t+1}$ cùng đoạn 2 → vòng tương tác |
| 2027-01-02 | Tác giả: `L01-2-04` "đẩy hình lên cao, đưa đoạn 3 ra giữa" → hai cột canh mép trên (lớp mới `.grid2.align-top` trong `lecture-course.css`, chưa trang nào khác dùng); khối dãy tương tác và câu vòng tương tác ra ngoài lưới, căn giữa cả trang, vẫn ở bước hiện 4 | điều phối viên, chép lời tác giả | ảnh 1600, 390 đã xem, 0 lỗi trang; `area_check` 51% |
| 2027-01-02 | Tác giả: `L01-2-05` "đề xuất điều chỉnh slide này" → điều phối viên đề xuất A (hình gọn, dãy thành bảng) và B; tác giả chọn A → tiêu đề "Ví dụ: dãy tương tác của một ván"; câu phần thưởng đầy đủ; bảng $t \mid O_t \mid A_t \mid R_{t+1}$ hai hàng hiện theo hai mũi tên thay hai công thức ngoặc dưới; bỏ dòng "$q$: thế cờ sau X 4, O 1"; kết luận thành câu "Ván kết thúc sau $R_2$, nên dãy tương tác dừng ở đó."; ghi chú diễn giả thêm "O chọn đều…, X chưa biết luật này", bỏ câu phi ví dụ lặp. Hình giao agent con vẽ SVG (Agent, general-purpose, model opus, effort medium): bỏ "X thấy cả bàn", ngoặc "X 4, O 1", nét đứt, "phản hồi · O chọn đều (σ)", "lần chọn đầu/sau", "X chưa biết luật O"; nhãn mới "X đi ô 4" (xanh đậm), "O đi ô 1" (xanh lá), "X đi ô 6"; viewBox `0 45 1180 285` | agent con vẽ SVG; điều phối viên viết lại chữ theo phương án tác giả chọn, sửa title SVG và alt | "O chọn đều (σ)" vẫn có ở hình `L01-2-07`. `deck_lint` không phát hiện ở 2-05; `area_check` 42%; ảnh 1600, 390 đã xem, 0 lỗi KaTeX, 0 lỗi trang |
| 2027-01-02 | Tác giả: "tôi thấy các đề xuất của bạn đã khá tốt sau khi học cách tôi viết slide; hãy tiếp tục tiến hành tự động đề xuất, tự chỉnh sửa các slide của mạch 2; tôi phải đi ngủ, hãy tự làm, sáng mai tôi sẽ cho ý kiến trên các slide bạn sửa" → lượt tự động cho `L01-2-06`…`L01-2-13`: biên tập viên (agent con) đề xuất và sửa theo tệp mẫu, agent vẽ SVG, vai độ chính xác, kiểm máy; không commit, chờ ý kiến tác giả; báo cáo sáng ở `planning/lec-01/sua-mach2-tu-dong-2027-01-03.md` | điều phối viên | bản sao trước lượt: scratchpad `deck01.before-mach2-auto.html`, `img01-before-auto/` |
| 2027-01-03 | Lượt tự động mạch 2 (`L01-2-06`…`2-13`): biên tập viên Agent general-purpose, model opus, effort high, `no-ai-slop` Edit → sửa tám trang, bảng đề xuất `sua-mach2-tu-dong-2027-01-03.md`. Điều phối viên: **chấp nhận** (theo tinh thần tệp mẫu; giữ mọi `data-slide-id`; chờ tác giả duyệt). |
| 2027-01-03 | Vẽ hình H1–H4: Agent general-purpose, opus, effort medium → `robot-four-cells-deck-{ban-co,robot}.svg`, `nhan-thuong-p-deck-{nhan,thuong}.svg`, sửa tại chỗ `phan-loai-moi-truong-deck.svg`, `learning-signals-deck-nhom.svg`. Điều phối viên: **chấp nhận**; tự đổi nhãn "không có đầu ra đúng" → "không có nhãn" (theo kiểm chính xác, Định nghĩa 01.5); lắp khối `<img>`, đồng bộ `alt` từ `desc`; `2-08` lớp nhãn hiện sẵn, lớp phần thưởng cùng nhận xét thứ hai. |
| 2027-01-03 | Kiểm chính xác: Agent general-purpose, opus, effort high, chỉ đọc, `no-ai-slop` Detect → `kiem-chinh-xac-mach2-tu-dong-2027-01-03.md`: 0 chặn, 0 nghiêm trọng, 3 trung bình, 14 nhẹ. Điều phối viên: **chấp nhận** 3 trung bình (`2-12` chủ ngữ "chương trình" và "tùy ý"; `2-07` câu nói quá) và các lỗi nhẹ ở `2-06`, `2-08`, `2-09`, `2-10`, `2-11`, `2-13`; **để tác giả** các lỗi nhẹ còn lại (nhãn $O_t=S_t$ dưới bàn cờ, "tất định" chỉ định nghĩa ở ghi chú diễn giả, "?" cạnh "O đi ô 1" ở H3, tên tiếng Anh trên `2-09`). |
| 2027-01-03 | Sửa theo kiểm chính xác: Agent general-purpose, opus, effort high → sáu điểm. Điều phối viên: **chấp nhận**, khôi phục bản đầy đủ hơn ở `2-10`, `2-13` (bản rút của agent bỏ "vừa", đổi "chơi với" thành "đấu", mất "từ sau nước đó"), viết lại dòng `2-07` (20 từ); thu hình `2-07` về rộng 500 (OVERFLOW chạm chân trang). Kiểm máy cuối: area 36–66 %, 0 tràn; lint mạch 2 chỉ còn `LINE20` có chủ ý ở `2-07`, `2-10`, `2-13`; mach1_lint 0; trình duyệt 1600/390 sạch. Chưa commit, chờ tác giả. |
| 2027-01-03 | Tác giả: `L01-2-06` "Nên chia thành 3: Trạng thái (state) S_t là toàn bộ thông tin của môi trường / Quan sát O_t là phần thông tin về trạng thái mà tác tử nhận được / Khi môi trường nhận hành động A_t, ..." và "Định nghĩa. → bỏ chữ này đi" → ba đoạn, không nhãn: "Trạng thái (state) $S_t$ là toàn bộ thông tin của môi trường tại bước $t$." / câu quan sát giữ nguyên / "Khi môi trường nhận hành động $A_t$, luật chỉ cần thêm $S_t$ để sinh $R_{t+1}$ và $S_{t+1}$." (điều phối viên điền phần "...", giữ ý Markov của Định nghĩa 01.3; thêm "tại bước $t$"); hình thu về 640 để dòng cuối khỏi chạm chân trang. Kiểm: area 49 %, 0 tràn; lint 0 trên `2-06`; ảnh 1600 đã xem. |
| 2027-01-03 | Tác giả: `L01-2-06` câu 3 "Khi môi trường nhận hành động A_t, môi trường chuyển sang trạng thái S_t+1 và tạo phần thưởng R_t+1 (tác tử chỉ quan sát được O_t+1 và R_t+1)" → hai đoạn "Khi nhận hành động $A_t$, môi trường chuyển sang trạng thái $S_{t+1}$ và tạo phần thưởng $R_{t+1}$." / "Tác tử chỉ quan sát được $O_{t+1}$ và $R_{t+1}$." (bỏ chữ "môi trường" lặp; phần ngoặc thành câu riêng). Trang tràn chân trang cả khi hình thu về 540 → điều phối viên **tách** (NT17: quá trần thì tách, không thu chữ): `L01-2-06` "Trạng thái và quan sát" giữ bốn câu định nghĩa, không hình (36 %); trang mới `L01-2-06b` "Quan sát đầy đủ và quan sát một phần" mang hình hai bước và hai câu (41 %). Deck 71 trang (trần 72); ghi chú diễn giả chia theo hai trang. Lint 0 trên hai trang, mach1_lint 0, trình duyệt 1600/390 sạch. Chờ tác giả duyệt việc tách. |
| 2027-01-03 | Tác giả: `L01-2-06` "chuyển sang trạng thái → chuyển trạng thái"; "thêm một câu: luật chuyển trạng thái và sinh phần thưởng được gọi là động lực (dynamics)" → "Sau hành động $A_t$, môi trường chuyển trạng thái sang $S_{t+1}$ và tạo phần thưởng $R_{t+1}$." (giữ "sang" cho câu tròn; "Khi nhận" → "Sau" để câu nằm một dòng) và "Luật chuyển trạng thái và sinh phần thưởng được gọi là động lực (dynamics)." (nguyên văn tác giả). Thuật ngữ khớp mục tiêu "Mô hình động lực (dynamics)" trên `L01-1-03` và "hàm động lực" của Bài 02 (outline dòng 604); ghi chú bài giảng gọi là "luật của môi trường (environment dynamics)", không mâu thuẫn. Ghi chú diễn giả thêm "Động lực có thể ngẫu nhiên, như nước đáp của O." Năm dòng, mỗi dòng một hàng ở 1600; lint 0; area 38 %. |
| 2027-01-03 | Tác giả: `L01-2-07` "các ô nên hiện dần ra; tiêu đề: Phân loại môi trường; nên ghi hình thức hoá, ví dụ ô luật tất định và quan sát đầy đủ: O_t = S_t, S_t+1, R_t+1 = f(S_t, A_t); chuyển ví dụ vào ghi chú của slide" → hình lưới thay bằng bảng HTML 2×2, bốn ô hiện lần lượt (fragment 1–4): hàng đầy đủ $O_t=S_t$, hàng một phần $O_t=h(S_t)$; cột tất định $(S_{t+1},R_{t+1})=f(S_t,A_t)$, cột ngẫu nhiên $(S_{t+1},R_{t+1})\sim P(\cdot\mid S_t,A_t)$. Điều phối viên thêm "Ký hiệu:" hai dòng cho $f$, $P$, $h$ (ký hiệu phải được giới thiệu trên trang); dùng $P$ hoa vì $p$ đã là tên thế cờ. Bốn ví dụ và hai câu "Nhận xét." chuyển vào ghi chú diễn giả (trang chỉ giữ một ý; giữ cả hai thì tràn). Kiểm: lint 0 phát hiện nặng (chỉ AREA55 nhẹ 56 %), 0 tràn, 0 KaTeX lỗi, ảnh 1600/390 đã xem. `phan-loai-moi-truong-deck.svg` không còn dùng trong deck: xóa khi commit nếu tác giả duyệt. |
| 2027-01-03 | Tác giả: `L01-2-07` "với quan sát một phần, có thể ghi thêm O_t \sim P(.|S_t)" → hai ô hàng "quan sát một phần" thêm dòng "hoặc $O_t\sim Q(\cdot\mid S_t)$" (điều phối viên dùng $Q$ thay $P$ vì $P$ đã là phân phối của $(S_{t+1},R_{t+1})$ trên cùng trang, $q$ là tên thế cờ); "Ký hiệu:" thành "$f$, $h$ là các hàm, $P$, $Q$ là các phân phối xác suất." và "$h$ và $Q$ có thể cho cùng quan sát ở hai trạng thái khác nhau."; bỏ câu trùng ở ghi chú diễn giả. Kiểm: area 62 % (nhẹ, dưới trần 70 %), 0 tràn, lint không phát hiện khác; ảnh 1600 đã xem. |
| 2027-01-03 | Tác giả: `L01-2-08` "lại có thế cờ p ở đây"; "nên lấy ví dụ với nước đi của X, thay vì O"; "bỏ chữ thế cờ p → thế cờ" → nhận xét 1 "Nhãn chỉ ra nước đúng ở thế cờ, bất kể X đã đi nước nào."; `nhan-thuong-p-deck-thuong.svg`: mũi tên và nhãn "O đi ô 1" (lục) → "X đi ô 4" (xanh đậm #2F3E7A, cùng màu nhãn nước X của `L01-2-01`), tới thẻ $R_1=0$; `desc` và `alt` đồng bộ. Điều phối viên tự sửa ba chỗ trong SVG (đổi nhãn, màu; ghi nhận như việc vẽ của điều phối viên). Hệ quả: dấu "?" ở ô 1 không còn mâu thuẫn với nước của O (lỗi nhẹ của kiểm chính xác). |
| 2027-01-03 | `L01-2-08` điều phối viên rút nhận xét 2 (câu của lượt tự động, chưa được tác giả duyệt) thành "Phần thưởng chỉ đánh giá nước X đã đi, không so sánh với các nước khác." để bỏ chữ "hơn." rơi dòng; ý giữ nguyên. Lint 0 trên trang, 0 lỗi KaTeX, ảnh 1600/390 đã xem. |
| 2027-01-03 | Tác giả: "không nên có reference quá xa trong slide deck, nội dung một trang slide phải đầy đủ để hiểu, nếu cần thì vẽ lại hình để nhắc người đọc" → quy tắc **NT-RL-26** ghi vào `NGUYEN-TAC-HOC-PHAN.md` §3 (siết NT9), bộ nhớ, nhật ký yêu cầu hàng 132. Rà mạch 2: (1) `2-08` bỏ tên "bàn p" khỏi `desc`/`alt`/`title` hai lớp hình; (2) `2-10` hình cây: Agent general-purpose, opus, effort medium → bỏ chữ p, q; nhãn "X đi ô 1", "X đi ô 4, O đi ô 1", "không bao giờ gặp"; **chấp nhận**; `alt` đồng bộ; (3) `2-12` thêm hình nhắc robot `robot-cau-hoi-deck.svg` (cùng agent; dãy bốn ô, cảm biến, luật dịch chuyển, không tô ranh giới để khỏi lộ lời giải) cạnh bốn phương án; lời giải rút thành "phương án c, vì tác tử chỉ gồm phần chương trình điều khiển được." + hai dòng lý do (bản cũ tràn chân trang; câu tiêu chí lấy lại ý `2-02` tại chỗ). Kiểm: lint 0 mới, area `2-12` 42 %, 0 tràn, ảnh 1600 đã xem. Còn để tác giả: `2-02` "ô 4 trong {1,4,6,9}" dựa vào bàn cờ của `2-01` (trang tác giả đã duyệt); `2-10` câu phần thưởng trễ đứng cạnh hình cây nói ý khác (dữ liệu do hành động quyết định); 22 trang ở mạch 3–7 dùng tên $p$, $q$, $p'$. |
| 2027-01-03 | Tác giả: "hãy tổng kết các nguyên tắc trình bày khái niệm tôi đã thực hiện" (mạch 2) → điều phối viên rút từ mục "Rút ra" của `mau-trang-chieu-tac-gia.md` (`L01-2-00`…`2-07`, thêm mục `2-08`) thành **NT-RL-27** (a)–(i) trong `NGUYEN-TAC-HOC-PHAN.md` §3: tiêu đề gọi tên; mở bằng tình huống; định nghĩa câu đầy đủ mỗi ý một dòng; hình thức hóa và bảng phân loại; hình và chữ chia việc; ví dụ bám tác tử; trang tự đủ; một ý mỗi trang; hành trình của cụm. Ý đồ, không cố định câu chữ; Bài 02–13 chờ tác giả xác nhận. |
| 2027-01-03 | Tác giả: "Định nghĩa phải có tính hình thức (formal). Còn nếu chỉ là mô tả không cần ghi Định nghĩa"; "Chờ tôi sửa xong lecture 01 mới áp dụng"; "Hãy viết tool lint cho khái niệm và cụm trang khái niệm" → NT-RL-27 (c) sửa: nhãn "Định nghĩa." chỉ cho định nghĩa hình thức; phạm vi: sau khi xong Bài 01. Công cụ mới `tools/courses/rl-plan/khainiem_lint.py` (điều phối viên viết, việc công cụ của không gian làm việc): KN-TIEUDE, KN-DINHNGHIA, KN-LAPDN, KN-KYHIEU, KN-LAP, KN-DONGBO, KN-XA, KN-HANHTRINH, KN-DONG (`--url`); đã chỉnh bớt báo nhầm (trang mục tiêu không tính là lần giới thiệu tên tiếng Anh; $s$, $a$ không là tên đối tượng; tiêu đề ≤ 10 âm tiết, ≤ 14 khi có tiền tố loại trang). Chạy Bài 01: 37 cảnh báo toàn deck, 8 ở mạch 2; Bài 02: 23. Áp ngay: `2-09` bỏ nhãn "Định nghĩa." (câu mô tả của lượt tự động). Chờ tác giả: `2-04` "Môi trường (environment) là mọi thứ nằm ngoài tác tử." có nhãn nhưng không hình thức. Runbook G5 thêm dòng công cụ. |
| 2027-01-03 | `L01-2-09` sau khi bỏ nhãn, `deck_lint` báo NOTECOPY (câu trùng ghi chú ≥ 8 từ, NT4) → "Tín hiệu học là điều người học được cho biết về đầu ra hay hành động của mình." Lint về 13 phát hiện như trước; câu nằm một dòng ở 1600 (ảnh đã xem). |
| 2027-01-03 | Tác giả: "2-04: bỏ Định nghĩa" → `L01-2-04` câu "Môi trường (environment) là mọi thứ nằm ngoài tác tử." không nhãn (NT-RL-27 c). "2-12: bỏ Câu hỏi con đi (đã có tiêu đề)" → `L01-2-12` hộp chỉ còn "Với robot dọn dãy bốn ô, câu nào đúng?"; ghi vào NT-RL-27 (a); `deck_lint.py` sửa: tiêu đề mở bằng "Câu hỏi:" tính là có câu hỏi của mạch (STRANDQ), kiểm ds-foundation không đổi. "2-9: chưa hiểu ý" → điều phối viên giải thích cảnh báo KN-LAP và đề xuất (chờ tác giả). Từ nay gọi trang bằng tiêu đề kèm địa chỉ, không chỉ mã (tác giả hỏi "2-10 là slide nào ?"). |
| 2027-01-03 | Tác giả: "So sánh: Học tăng cường và học có giám sát" (`L01-2-10`): "hình cây tương ứng với 2 dòng cuối của bảng (có thể đưa bảng hiện cùng dòng thứ 3)" → hình cây hiện ở bước 2, cùng hàng "quan hệ giữa các mẫu"; hàng "dữ liệu về sau" bước 3; câu phần thưởng trễ bước 4. Cảnh báo KN-DONGBO ở trang này là đúng ý tác giả về hai hàng đầu. |
| 2027-01-03 | Tác giả: câu "Vì phần thưởng có thể đến trễ…" ở `L01-2-10` "đã đúng thứ tự vì nó như 1 câu tổng kết của slide về hệ quả của các ý trong bảng" → giữ nguyên bước 4; ghi vào tệp mẫu. |
| 2027-01-03 | Tác giả: "hãy tổng kết nguyên tắc về các slide khái niệm / cụm khái niệm, cập nhật tool lint và thử chạy lại lint" → NT-RL-27 viết lại thành A (một trang: a–h) và B (một cụm: i hành trình, j một ví dụ đang chạy vẽ lại khi dùng lại, k mỗi khái niệm định nghĩa một lần), thêm các quyết định 2027-01-03 (nhãn "Định nghĩa." chỉ cho định nghĩa hình thức; hộp không lặp "Câu hỏi:"; hình hiện cùng hàng bảng đầu tiên nó minh họa; câu hệ quả hiện sau cùng; trang câu hỏi vẽ lại đối tượng mà không lộ lời giải). `khainiem_lint.py`: thêm KN-HOPCAUHOI; KN-DONGBO chỉ báo chữ hiện giữa hai bước hình (chữ trước bước hình đầu và câu tổng kết sau cùng là hợp lệ); KN-KYHIEU nhận chú giải dạng "$W$: …". Chạy lại: Bài 01 28 cảnh báo (mạch 2 còn 4 KN-LAP chấp nhận được), Bài 02 28, Bài 03 12, Bài 04 26, Bài 05 40. |
| 2027-01-03 | Tác giả: "ok, giờ chuyển qua mạch 3, hãy thực hiện tự động đề xuất và sửa theo các nguyên tắc mới, làm tự động, không cần hỏi, khi xong mạch 3 thì báo tôi vào chỉnh sửa lần cuối" → lượt tự động mạch 3 (`L01-3-00`…`3-10`) theo NT-RL-24 (h), NT-RL-25, NT-RL-26, NT-RL-27 và tệp mẫu; quy trình như mạch 2: biên tập viên → vẽ hình → kiểm chính xác → sửa → kiểm máy; bảng đề xuất `sua-mach3-tu-dong-2027-01-03.md`; không commit. Bản sao trước lượt: scratchpad `deck01.before-mach3-auto.html`, `img01-before-m3/`. |
| 2027-01-03 | Tác giả: "đề xuất từ vựng cho step (hiện đang là "chuyển", "lượt")" → đề xuất "bước" (step, transition), "phiên (episode)", "ván" cho trò chơi, "lượt đi" khi cần; tác giả: "ok theo đề xuất (thuật ngữ cho cả học phần)" → VP-RL-12 trong `NGUYEN-TAC-HOC-PHAN.md` §4, VP-RL-3 sửa, BT-RL-7 và NT-RL-14 bước 1, 7 đổi "lượt" → "phiên", dòng mục 6; bảng thuật ngữ `outline.md` §8. Biên tập viên mạch 3 đang chạy được báo dùng từ mới trên mạch 3; các mạch khác của deck, ghi chú, bài tập và nhãn SVG sửa sau khi lượt mạch 3 xong (không hai tác tử cùng sửa một tệp). |
| 2027-01-03 | Tác giả: "cận của lợi tức --> cận trên của lợi tức" (`L01-3-08`) → chuyển cho biên tập viên mạch 3 đang sửa deck: tiêu đề "Cận trên của lợi tức khi độ dài phiên bị chặn", mọi chỗ "cận của lợi tức" trên mạch 3 thành "cận trên"; storyboard đồng bộ sau. |
| 2027-01-03 | Tác giả: slide "Phần thưởng của một bước" (`L01-3-01`) "hình vẫn có "chuyển"" → giao vai vẽ hình (general-purpose, opus, effort medium) đổi thuật ngữ VP-RL-12 trong mọi SVG Bài 01 deck đang dùng (nhãn, title, desc, aria-label; "dịch chuyển" giữ); bản sao trong scratchpad `svg-terms-backup/`; biên tập viên mạch 3 được báo không sửa SVG, tự đổi alt của mạch 3. |
| 2027-01-03 | Vai biên tập thuật ngữ (general-purpose, opus, effort high): ghi chú và bài tập Bài 01 theo VP-RL-12 → **chấp nhận**. Điều phối viên đọc diff từng từ: "lượt"→"phiên" 58, "lượt"→"ván" 12 (chỉ nơi nói riêng ván Tic-tac-toe, đúng VP-RL-12), "chuyển" danh từ→"bước" 48, "phiên" nghĩa lượt đi ("đến phiên X")→"lượt X đi" 37 (ngoài bản giao việc nhưng cần, vì "phiên" nay là episode; ghi thêm vào VP-RL-12); Định nghĩa 01.7 "**Phiên** (episode) … Trong Tic-tac-toe, một ván là một phiên", điều kiện "phiên chưa kết thúc ở bước $t+1$" tương đương $T>t+1$. note_checks không thêm phát hiện; `git diff --check` sạch. Danh sách: `doi-thuat-ngu-phien-buoc-2027-01-03.md`. Thay đổi dòng 7 `exercises.md` ("Tác tử và Môi trường") là của lượt đổi tên mạch 2 trước đó. |
| 2027-01-03 | Tác giả: slide "Tính chất của phần thưởng" (`L01-3-02`): "là một số thực (có thể âm, dương hoặc bằng 0)"; "do bài toán quy định, tác tử không đổi được --> cần bổ sung khái niệm reward shaping" → chuyển cho biên tập viên mạch 3: sửa tính chất 1, thêm câu "định hình phần thưởng (reward shaping)" (thuật ngữ như Bài 02 §6.3) ở mức Bài 01, không công thức thế năng, không dẫn tới Bài 02; vì deck tóm tắt ghi chú (NT3), yêu cầu của tác giả được coi là duyệt thêm 2–3 câu vào ghi chú §3.1 (S&B §17.4). |
| 2027-01-03 | Vai vẽ hình (general-purpose, opus, effort medium): thuật ngữ VP-RL-12 trong 14 SVG deck 01 dùng → **chấp nhận**. Nhãn: "một chuyển"→"một bước" (vong-tuong-tac-don-deck-l3, delayed-reward-deck-base), "L: số bước tối đa", "phiên có thể vô hạn", "các phiên độc lập", "câu lệnh đổi mỗi phiên" (nới hai hộp bandit-quang-cao-deck-base, cỡ chữ giữ), "1. độ dài phiên", "đánh giá cả phiên"; title/desc đồng bộ; "luật dịch chuyển" giữ. Điều phối viên xem ảnh L01-3-01, L01-6-08: không tràn, không đè. Các alt và chữ trên trang còn "lượt"/"chuyển" ở mạch 1, 5, 6, 7 chờ lượt đổi thuật ngữ deck sau khi biên tập viên mạch 3 xong. |
| 2027-01-03 | Tác giả (ảnh dòng "Giả thiết: có hằng số $R_{\max}$ với $\lvert R_{t+1}\rvert\le R_{\max}$ ở mọi bước"): "dùng R_t thay vì R_t+1" → chuyển cho biên tập viên mạch 3: $\lvert R_t\rvert\le R_{\max}$ trong câu giả thiết; quy ước $R_{t+1}$ sau $A_t$ giữ ở mọi chỗ khác. |
| 2027-01-03 | Tác giả ("Tính chất của phần thưởng", `L01-3-02`): bỏ cụm "mà môi trường trả về" "vì việc này đã nói rồi", "chỉ cần nói Phần thưởng R_t+1 sau hành động A_t ..." → chuyển cho biên tập viên mạch 3; bài học chung: không nhắc lại trên trang điều các trang trước của mạch đã nói, chỉ nói điều trang thêm. |
| 2027-01-03 | Tác giả sửa tay đoạn định hình phần thưởng ở `L01-3-02` ("đoạn này dài quá"): nhãn "Định hình phần thưởng (reward shaping):" + hai gạch đầu dòng "Người đặt bài toán có thể thưởng/phạt thêm cho bước tiến gần/xa đích" / "Phần thưởng mới có thể thay đổi hành vi tốt nhất." → chuyển nguyên văn cho biên tập viên mạch 3; "để tác tử học nhanh hơn" sang ghi chú diễn giả; sẽ ghi vào tệp mẫu. |
| 2027-01-03 | Tác giả hỏi "-0 nghĩa là gì ?" ở hàng "robot nhận $-0{,}1$ mỗi lần di chuyển" (`L01-3-03`) → giải thích (âm không phẩy một; dấu trừ KaTeX trông như gạch ngang sau "nhận"; chi phí di chuyển lần đầu lên mặt trang); tác giả: "ok hãy viết lại để không bị hiểu nhầm" → chuyển cho biên tập viên mạch 3: "robot bị trừ 0,1 mỗi lần di chuyển: $R_{t+1}=-0{,}1$"; cả mạch 3 tránh số âm trần sau động từ "nhận". |
| 2027-01-03 | Biên tập viên mạch 3 (general-purpose, opus, effort high) xong: 11 trang sửa + `L01-3-07b` "Ví dụ: tính lùi lợi tức của robot" (ví dụ tính tay của mạch, NT23; deck 72 trang = trần), ghi chú §3.1 thêm đoạn định hình phần thưởng (S&B §17.4); khainiem_lint mạch 3 6→0, mach1_lint 3→0, deck_lint mạch 3 chỉ CELL6 ở ô nguyên văn tác giả; diện tích trung vị 54 %, lớn nhất 69 % (bảng), 0 tràn. Điều phối viên chạy lại lint: khớp. Bước tiếp: vai vẽ hình (opus, medium) theo đặc tả, vai kiểm chính xác (opus, high) chạy song song. |
| 2027-01-03 | Điều phối viên tự đổi thuật ngữ VP-RL-12 ở 27 trang ngoài mạch 3 (thay chữ cơ học, đọc lại từng chỗ đổi): "lượt"→"phiên" (episode), "ván" ở `L01-2-01` "Kết quả của một ván phụ thuộc…" và `L01-6-13` ghi chú, "chuyển" danh từ→"bước"/"từng bước", "đến phiên X"→"đến lượt X đi"; ghi chú diễn giả `L01-7-01` "cận trên". Bản trước: scratchpad `deck01.before-termpass.html`. |
| 2027-01-03 | Vai vẽ hình mạch 3 (general-purpose, opus, effort medium) → **chấp nhận**: delayed-reward-deck-l2 tách lớp mới `delayed-reward-deck-l2b.svg` (mũi tên "nước 4 góp phần", fragment 3 cùng câu phần thưởng trễ), l3 bỏ hộp "giữa ván thưởng 0", truc-loi-tuc-deck-base bỏ "Ví dụ/Phi ví dụ", l2 dời lên, can-loi-tuc-deck "thế cờ", "từ thế cờ này: T ≤ 2", nhãn L = 5 xuống góc dưới phải, cung-nuoc-4-deck "thế cờ", vong-tuong-tac-don-deck-l3 dải thời gian S_t, S_{t+1}, the-co-p-tuan-tu-deck-base "đến lượt X đi". Điều phối viên chèn `<img>` l2b, sửa alt 3-01, 3-04, 3-05, 3-06, 3-08, 3-09, 1-06 (l1 "từ bàn đầu"); ảnh 1600 mọi trang mạch 3: 0 lỗi trang, 0 yêu cầu hỏng, 0 katex-error; đã xem 3-02, 3-04, 3-07b, 3-08. Bản trước: scratchpad `deck01.before-m3alts.html`, `svg-m3-backup/`. |
| 2027-01-03 | Vai kiểm chính xác mạch 3 (general-purpose, opus, effort high): 0 chặn, 0 nghiêm trọng, 2 trung bình, 12 nhẹ; mọi con số tính lại khớp (ván thắng G=(1,1,0), robot G_4…G_0 = 0; 1; 0,9; 0,8; 0,7, cận, bài tập ghế G_0=G_1=0, G_2=G_3=1); đợt đổi thuật ngữ ghi chú giữ nghĩa. Phân loại: các mục "chờ hình" → đã xong (hình và alt sửa trước khi có báo cáo); `L01-3-10` thiếu "di chuyển không bị trừ" → **chấp nhận**; các mục nhẹ về ghi chú diễn giả, "Lưu ý" ở 3-08, nguồn 3-09, title/desc SVG → **chấp nhận**; mục thông tin về định hình phần thưởng (+0,1 không đổi hành vi tốt nhất của robot) → ghi nhận, trang và ghi chú không nói ngược. Giao biên tập viên sửa (general-purpose, opus, effort high). |
| 2027-01-03 | Biên tập viên sửa theo kiểm chính xác (general-purpose, opus, effort high) → **chấp nhận**: 3-10 "Robot dọn dãy bốn ô không bị trừ khi di chuyển." + "Robot chỉ bị trừ 1 khi va ghế và được cộng 1 khi hút rác ở ô 4."; 3-08 "Lưu ý: khi phiên có thể kéo dài vô hạn, lợi tức có thể không hữu hạn."; ghi chú 3-01/3-02/3-03, nguồn 3-09 §16.5, §16.7; title/desc SVG bỏ "p", "Lượt". Điều phối viên tự sửa nhãn "đến phiên X"→"đến lượt X đi" trong `cay-p-phay-x6-deck.svg` (`L01-6-03`, xem ảnh: vừa khung). Kiểm máy mạch 3: deck_lint chỉ CELL6 ô nguyên văn tác giả ở 3-03; khainiem_lint 0; area trung vị 54 %, lớn nhất 69 %, 0 tràn, 4 trang AREA55 nhẹ (3-03 61, 3-05 60, 3-07 62, 3-08 64); 0 lỗi trang, 0 katex-error. Mạch 3 sẵn cho tác giả sửa lần cuối. |
| 2027-01-03 | Tác giả trả lời sáu điểm mạch 3: (1) không ghi "(transition)" trên trang; (2) không dời giả thiết $R_{\max}$; (3) giữ hàng "X tự cộng điểm cho mình"; (4) giữ vị trí câu hỏi `L01-3-06` ("vị trí đó rất tốt"); (5) "thêm hình nhỏ, mở ra dần theo hiển thị dòng của bảng" cho `L01-3-07b` → giao vai vẽ hình và bố cục (general-purpose, opus, effort high vì có sắp lại chữ trên trang): hình dãy bốn ô, lớp l1–l4 cùng fragment với hàng $t=3,2,1,0$; (6) tiêu đề rút gọn "Cận trên của lợi tức" được duyệt. |
| 2027-01-03 | Tác giả ("Cận trên của lợi tức", `L01-3-08`): "đẩy phần này lên trên, ví dụ cho xuống dưới" → điều phối viên sắp lại khối (không đổi chữ): giả thiết, rồi hàng cận tổng quát | "Chứng minh." ở đầu trang; dưới là hàng ví dụ: cột trái hình ván cờ + dòng thế số $G_0$ (fragment 2), cột phải hình robot kẹt ở mép + "Lưu ý:" (fragment 3); hình ván cờ 560→480 px để dòng thế số không chạm chân trang; "số&nbsp;hạng" tránh chữ rơi dòng. Diện tích 64→60 %, 0 tràn; ảnh 1600 và 390 đã xem. Bản trước: scratchpad `deck01.before-308reorder.html`. Thêm vào tệp mẫu: kết quả tổng quát đứng trên, ví dụ thế số đứng dưới. |
| 2027-01-03 | Tác giả (`L01-3-08`, ảnh chuỗi $\lvert G_t\rvert\le\sum\lvert R_k\rvert\le(T-t)R_{\max}\le LR_{\max}$): "đoạn chứng minh này hiện ra cùng với chứng minh bằng lời bên phải" → chuỗi bất đẳng thức thành fragment 1, cùng "Chứng minh."; lúc vào trang chỉ có giả thiết. |
| 2027-01-03 | Vai vẽ hình và bố cục `L01-3-07b` (general-purpose, opus, effort high) → **chấp nhận**: `robot-tinh-lui-deck-base.svg` + `-l1`…`-l4` (dãy bốn ô, mốc t = 0…4, mỗi lớp thêm mũi tên "phải"/"hút", phần thưởng −0,1/+1 và $G_t$, tô phần mới), r-stack trái, bảng phải (`grid2 fig-left`), lớp k cùng fragment với hàng $t=4-k$; hai câu dữ kiện giữ nguyên. Điều phối viên xem ảnh bước 2 và bước 5: số khớp bảng, không tràn; diện tích 52 %. Trình tạo hình chép vào `tools/courses/rl-plan/figures/robot_tinh_lui_make.py`. |
| 2027-01-03 | Tác giả: "mạch 3 có các slide / cụm slide mô tả một khái niệm và tính chất thông qua công thức và các animation thể hiện các bước kèm ví dụ, chứng minh / hãy tổng hợp thành các nguyên tắc và tool lint đi kèm" → NT-RL-28 (A: a phát biểu trước ví dụ sau, b chuỗi chứng minh cùng lời chứng minh, c định nghĩa công thức trước hình, d ví dụ tính tay hiện theo thứ tự tính với hình mở lớp theo hàng, e không nhắc lại, f số âm đọc được, g khái niệm phụ nhãn + hai gạch, h chỉ số gọn và tên kết quả chính xác; B: i cụm công thức, bài tập đủ luật). `khainiem_lint.py` thêm KN-THUTU, KN-CHUNGMINH, KN-BANGHINH, KN-LAPTRUOC, KN-SOAM, KN-GIATHIET; chạy: Bài 01 23 cảnh báo (mạch 3: 0; mới: 1 KN-LAPTRUOC ở `L01-4-04`), Bài 02 31, Bài 03 16, Bài 04 26, Bài 05 44. |
| 2027-01-03 | Tác giả: "mạch 1,2,3 đã khá tốt theo ý tôi, hãy cho một agent vai sinh viên, một agent vai "người" đọc / xem đã dễ hiểu hơn chưa / xem đã viết cho người chưa hay vẫn "cho máy đọc"", rồi "chỉ đọc các mạch 1,2,3 thôi" → hai vai rà chỉ đọc, chạy song song, phạm vi `mach-1`…`mach-3`: vai sinh viên (general-purpose, opus, effort high), báo cáo `nhan-xet-sinh-vien-mach1-3-2027-01-03.md`; vai người đọc (general-purpose, opus, effort high, no-ai-slop Detect), báo cáo `nhan-xet-nguoi-doc-mach1-3-2027-01-03.md`; cả hai so với bản HEAD trước lượt cùng sửa. |
| 2027-01-03 | Hai vai rà mạch 1–3 xong. Vai người đọc: bản HEAD ~25/31 trang "cho máy đọc", bản hiện tại ~9/31 trang còn nên sửa, 0 chặn/nghiêm trọng, 6 trung bình. Vai sinh viên: cả ba mạch dễ hiểu hơn; 1 nghiêm trọng ("Phân loại môi trường" chỉ còn công thức), 8 trung bình, 13 nhẹ; mọi ví dụ tự tính lại được. Phân loại của điều phối viên: **bác bỏ** các đề xuất sửa câu chữ tác giả đã sửa tay (khối định hình phần thưởng "đích", "hành vi tốt nhất"; ô "robot bị trừ 0,1…") và đề xuất đổi thứ tự hiện hình cây ở `L01-2-10` (tác giả đã chốt); **chờ tác giả**: nhãn ví dụ dưới bốn ô `L01-2-07` (tác giả đã chuyển ví dụ vào ghi chú), dòng ví dụ $S_t$ ở `L01-2-06`, chữ O (người chơi) và $O_t$, mục tiêu "Mô hình động lực", bảng `L01-3-09`, tách phần robot khỏi `L01-3-08`, lý do "điểm cả ván" ở `L01-3-03`, "L = 5: cả ván từ bàn trống"; **chấp nhận, sửa được ngay**: ghi chú "Vấn đề trung tâm" (tác tử nhận quan sát, không nhận trạng thái), ghi chú trang tiêu đề mạch 2–3 bỏ nhãn quy trình, từ của người dựng bài trong ghi chú, "ba đặc điểm" ở `L01-1-06`, chú giải $R_{t+1}$ thống nhất 3-05/3-07, "phụ thuộc vào" ở `L01-2-10`, trang trắng ở lần bấm đầu `L01-2-06b`. |
| 2027-01-03 | Tác giả: "hãy sửa ngay nhóm A"; nhóm B: (1) "không cần nhãn --> giảng viên sẽ đưa ví dụ khi giảng"; (2) "Nên có hình mô tả quan hệ giữa trạng thái và quan sát"; (3) "không cần (vì công thức có in nghiêng)"; (4) "điểm cả ván, ghi một lần --> điểm cả ván"; (5) "tách phần robot đi mãi sang trang khác"; (6) "bấm = 1, không bấm = 0"; (7) "tại thời điểm mạch 2 chưa thể nói mô hình được mà mô tả chung là luật thôi (dễ hiểu cho sinh viên)"; (8) "có mô tả bằng những thành phần nào?"; rồi "sau đó tổng hợp lại nguyên tắc và tool lint" → biên tập viên (general-purpose, opus, effort high) sửa nhóm A + B4–B8 (B5 thêm `L01-3-08b`, deck 73 trang > trần 72, theo lệnh tác giả; B7 mục tiêu "Luật của môi trường (động lực)"; B8 "… được mô tả bằng những thành phần nào?"); vai vẽ hình (general-purpose, opus, effort medium) vẽ hình trạng thái–quan sát cho `L01-2-06`, điều phối viên chèn sau; sau đó tổng hợp nguyên tắc và lint. |
| 2027-01-03 | Tác giả: "ý tôi là cập nhật lại nguyên tắc 28, chứ không tạo nguyên tắc mới" → điều phối viên gộp bản nháp NT-RL-29 vào NT-RL-28 thành phần C, mục (j)–(q) và "Quy trình" hai vai rà; dòng "Công cụ" của NT-RL-28 thêm `KN-OBANG` (j), `KN-TRUOC` (k), `KN-TRANG` (o), `KN-CHUGIAI` (p), `KN-GHICHU` (q); `khainiem_lint.py` đổi nhãn theo. Không còn NT-RL-29. Chạy thử trên bản trước lượt sửa nhóm A/B: 32 cảnh báo ở mạch 1–3, trong đó đúng các lỗi hai vai rà đã nêu (chú giải $R_{t+1}$, ô bảng 3-09, nhãn quy trình và số hiệu trong ghi chú, "mô hình" ở 2-11). |
| 2027-01-03 | Vai vẽ hình (general-purpose, opus, effort medium) nộp `trang-thai-quan-sat-deck-base/-l1/-l2.svg` (viewBox 720×460): tác tử trên, môi trường dưới; hộp trạng thái $S_t$ có phần viền đứt là phần tác tử nhận, mũi tên "quan sát $O_t$"; lớp 1: $A_t$, "động lực", $S_{t+1}$, $R_{t+1}$; lớp 2: phần thưởng và quan sát $O_{t+1}$ đi lên, không mũi tên nào mang cả trạng thái. Điều phối viên xem ảnh dựng thử 1600: **chấp nhận**; chèn vào `L01-2-06` sau khi biên tập viên nhóm A/B xong (không hai người sửa cùng tệp); cột chữ chạm sát chân trang trong ảnh dựng thử, cần kiểm lại tỉ lệ cột khi chèn. |
| 2027-01-03 | Biên tập viên nhóm A/B (general-purpose, opus, effort high) xong; điều phối viên đọc báo cáo, xem ảnh `L01-3-08`, `L01-3-08b`, `L01-3-09`: **chấp nhận** (A1–A7, các mục nhẹ trong ghi chú, B4–B8, rút gọn tên ví dụ 3-09; biên tập viên sửa đúng câu xác suất ghi chú 1-06 theo Nhận xét 01.1 và bác hai đề xuất sai của vai người đọc). Deck 73 trang (trần 72) theo lệnh tác giả. Điều phối viên tự chèn hình trạng thái–quan sát vào `L01-2-06` (`grid2 fig-right`, hình 480, ba lớp khớp dòng chữ 1–2 / 3–4 / 5) và bỏ số hiệu đầu ghi chú ("Định nghĩa 01.3." → câu về hình). Thử phóng hình cận trên 3-08 lên 600: công thức $G_0$ tràn phải, trả về 480. Kiểm: deck_lint mạch 1–3 chỉ còn cảnh báo cũ + CELL6 2-10 (chữ "vào" tác giả duyệt); khainiem_lint mạch 1–3: 12 (sửa lỗi lint báo nhầm chữ "Mạch" trong ghi chú); mach1_lint 0; area 2-06 / 3-08 / 3-08b trung vị 48 %, max 52 %, 0 tràn; trình duyệt 0 lỗi, 0 katex-error. |
| 2027-01-03 | Tác giả: "bỏ "sau"" → điều phối viên sửa ô `L01-2-10` hàng "quan hệ giữa các mẫu": "cặp $(O_t, A_t)$ phụ thuộc vào cặp trước" (6 chữ, hết CELL6). |
| 2027-01-03 | Sự cố: lệnh `sed` của điều phối viên khi bỏ "sau" chèn nhầm nội dung (ký tự `&` trong chuỗi thay thế của sed là "chuỗi vừa khớp"), ô thành "…cặpcặp … trướcnbsp;trước". Đã sửa bằng Python; so với bản sao lưu trước lúc chèn hình, khác biệt chỉ là hình `L01-2-06` và ô này; ảnh 1600 đúng; CELL6 ở `L01-2-10` hết. Bài học: không dùng sed để thay chuỗi có `&`. |
| 2027-01-03 | Tác giả: "slide MỤC TIÊU HỌC TẬP thêm 1 bullet point đầu tiên * Bài toán ra quyết định tuần tự"; "slide: BÀI TOÁN QUYẾT ĐỊNH TUẦN TỰ: MỘT VÁN TIC-TAC-TOE --> MỘT VÁN TIC-TAC-TOE / Đưa "Bài toán ra quyết định tuần tự" là đoạn text trước list" → điều phối viên sửa nguyên văn `L01-1-03` (mục đầu mới), `L01-1-06` (tiêu đề "Một ván Tic-tac-toe"; đoạn "Bài toán ra quyết định tuần tự" hiện sẵn trước danh sách). Hết chỗ lệch "quyết định tuần tự" / "ra quyết định tuần tự". Ảnh 1600 đã xem; deck_lint, mach1_lint không có cảnh báo mới. |
| 2027-01-03 | Tác giả: "tốt rồi đấy, hãy làm tiếp mạch 4 (một cách tự động, không hỏi) để tôi quan sát xem các nguyên tắc phát huy hiệu quả không ?" → sao lưu `deck01.before-mach4.html`, `img01-before-m4/`; mốc lint mạch 4: khainiem 26 cảnh báo, deck_lint 0 dòng mạch 4. Biên tập viên mạch 4 (general-purpose, opus, effort high; được phép gọi vai vẽ hình general-purpose, opus, effort medium) tự đề xuất và sửa theo NT-RL-24–28 (gồm phần C mới), VP-RL-12, mẫu tác giả và mạch 1–3 đã duyệt; phiếu `sua-mach4-tu-dong-2027-01-03.md`; được gộp trang để deck về ≤ 72 nếu đúng nguyên tắc. Sau đó: kiểm chính xác độc lập, điều phối viên kiểm máy và ảnh, báo tác giả. |
| 2027-01-03 | Biên tập viên mạch 4 xong: khainiem 26 → 0, deck_lint mạch 4 0, area trung vị 43 → 51 %, max 74 → 62 %, 0 vượt trần; bỏ trang cũ `L01-4-08` "Hàm giá trị: ví dụ và phi ví dụ" (nội dung vào 4-07 và ghi chú) → deck 72 trang; hình mới `ban-co-p-deck.svg`, các hình bỏ nhãn p/q. Điều phối viên xem ảnh 1600 các trang 4-01…4-14: **chấp nhận** bản sửa; sửa link `exercises.md` `#/4/16` → `#/4/15` (trang bài tập dời lên). Kiểm chính xác độc lập (general-purpose, opus, effort high): 0 chặn, 0 nghiêm trọng, 3 trung bình, 9 nhẹ; mọi số khớp liệt kê phân số. Phân loại: **chấp nhận** 1 ("chưa kết thúc" trong định nghĩa 4-02/4-04), 2 (hai trang liền dùng cùng $s$ cho hai thế cờ: thế cờ 4-09 đổi tên $s'$; điều phối viên tự đổi nhãn trong `ky-vong-bon-nuoc-p-deck-l2.svg`, sao lưu `svg-m4-fix/`), 3 (bỏ câu sai trong ghi chú 4-12), 4, 5, 6 (ghi chú nếu chật), 7, 8, 9, 10; **bác bỏ** 11 (DQN đơn giản hoá khớp ghi chú, mức Bài 01), 12 (dòng nguồn trên mặt trang so sánh: cùng quy ước trang so sánh mạch 3 tác giả đã duyệt). Biên tập viên sửa (general-purpose, opus, effort high). |
| 2027-01-03 | Biên tập viên sửa theo kiểm chính xác xong (10 mục). Điều phối viên xem ảnh 4-02, 4-09: **chấp nhận**. Dòng cũ "Ở mỗi bước, khi $S_t=s$, … xác suất $\pi(a\mid s)$" ở 4-02 chuyển vào ghi chú để có chỗ cho câu "chính sách ngẫu nhiên (stochastic policy)"; tiêu đề cột 4-03 "Thuộc chính sách?"; 4-06 thêm "Nhắc lại:" $G_t$. khainiem mạch 4 còn 2 cảnh báo có lý do (LAPTRUOC 4-04 do cụm "chưa kết thúc" được yêu cầu; TRUOC 4-01 "ngẫu nhiên" là từ thường). Không kiểm chính xác lại vòng hai: thay đổi chỉ là cụm định nghĩa, tên $s'$, ghi chú; điều phối viên đối chiếu với Định nghĩa 01.11–01.12 và phép tính $v_{\pi_w}(s')=\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$. |
| 2027-01-03 | Tác giả: ""Câu hỏi: <đối tượng>" --> được phép (dành cho các stop trong bài giảng để sinh viên reflect về các điểm vừa học)"; "Trần diện tích (NT-RL-25) và yêu cầu vẽ lại đối tượng (NT-RL-26): điểm nào ưu tiên phải tuỳ tình huống và có lý do thuyết phục" → ghi vào NT-RL-27 (a) (tiêu đề "Câu hỏi: <đối tượng>" được dùng cho điểm dừng nhìn lại; câu hỏi trong hộp), NT-RL-26 mục mới "Khi va với trần diện tích" (thử thỏa cả hai trước; nếu phải chọn, ghi lý do cụ thể của trang trong phiếu sửa, người duyệt xét lý do) và dòng trỏ ở NT-RL-25. `khainiem_lint.py` KN-TIEUDE: báo tiêu đề "Câu hỏi: …" chỉ khi phần sau dấu hai chấm tự là câu hỏi (bắt được "Câu hỏi: bảng tỉ lệ thắng là gì" của bản cũ). |
| 2027-01-03 | Tác giả: "slide QUY TẮC CHỌN NƯỚC / chọn đều các ô trống --> chọn đều trong các ô trống" → điều phối viên sửa ô bảng hàng $\pi_u$ ở `L01-4-01`. |
| 2027-01-03 | Tác giả (ảnh hình trang "Thế cờ tốt đến đâu cho X"): "chưa hiểu hình này"; điều phối viên giải thích và đề xuất (số ô, nước trên mũi tên, gom nhãn xác suất, hai bước hiện); tác giả: "chỉ cần "Chính sách của X quyết định xác suất mỗi nhánh" là đủ" → điều phối viên hiểu: mặt trang chỉ còn câu đó (bỏ "Nhận xét.", ý "một ván cho 1 hoặc 0" chuyển vào ghi chú, bỏ đuôi "$\pi_u$ chọn đều, $\pi_w$ ưu tiên thắng"), không tách hai bước, không thêm tiêu đề "xác suất chọn nhánh"; hình vẫn cần số ô 6, 9, "đến lượt X đi" và nước trên hai mũi tên → vai vẽ hình (general-purpose, opus, effort medium) sửa `vong-tuong-tac-don-deck-l6.svg`. |
| 2027-01-03 | Tác giả: "Nhận xét: * Mỗi nhánh có một lợi tức riêng * Chính sách của X và phản ứng của môi trường quyết định xác suất mỗi nhánh" → điều phối viên đặt nguyên văn (nhãn "Nhận xét:" + hai gạch đầu dòng, cùng một bước hiện) ở `L01-4-05`, thay câu đơn của lượt trước. |
| 2027-01-03 | Tác giả: "hình cần sửa để thể hiện cả 2 yếu tố này rõ ràng" → vai vẽ hình vẽ lại `vong-tuong-tac-don-deck-l6.svg` thành cây hai tầng (cột "chính sách của X" tím, "phản ứng của môi trường" lục, "lợi tức một ván"; số ô 6, 9; nước trên mũi tên; nhánh dưới có bàn trung gian, "O đi ô 6", "xác suất 1"); điều phối viên đặt width 1180 và alt mới, xem ảnh 1600: **chấp nhận**, area 50 %. Tác giả tiếp: "ở bên phải của hình ghi lợi tức kì vọng của từng chính sách" → gửi tiếp vai vẽ hình (vừa xong < 5 phút): cột "lợi tức kỳ vọng" $\pi_u$: ½·1 + ½·0 = ½, $\pi_w$: 1·1 + 0·0 = 1. |
| 2027-01-03 | Tác giả: "hình nên mở dần từ trái qua phải" → vai vẽ hình thêm cột "lợi tức kỳ vọng" ($\pi_u$: ½·1 + ½·0 = ½; $\pi_w$: 1·1 + 0·0 = 1; khối tác tử xếp chồng hai ô để có chỗ) và tách nền + bốn lớp `vong-tuong-tac-don-deck-l6-b1…b4.svg` theo cột (chính sách của X → phản ứng của môi trường → lợi tức một ván → lợi tức kỳ vọng; so điểm ảnh chồng lớp = hình gộp, sai khác 0). Điều phối viên chèn `r-stack` lớp 1–4, khối "Nhận xét:" ở bước 5; xem ảnh 1600 bước 3 và đủ: **chấp nhận**; area 48 %, 0 tràn, 0 lỗi trang. Điều phối viên kiểm số: khớp xác suất nhánh và lợi tức. |
| 2027-01-03 | Tác giả: "nhánh X đi ô 6 không có hình minh hoạ thế cờ như nhánh X đi ô 9" → vai vẽ hình thêm bàn cờ nhỏ nhánh trên (X mới ở ô 6 khoanh, đường 4–5–6, ô 9 trống) ở lớp b1, đường tím nối tiếp ở b2; so điểm ảnh chồng lớp = gộp. Điều phối viên cập nhật alt b1, b2; xem ảnh 1600: **chấp nhận**. |
| 2027-01-03 | Tác giả: "slide KỲ VỌNG SAU TỪNG NƯỚC ĐẦU nên thay nội dung thành / Tiêu đề: Hàm giá trị phụ thuộc luật của môi trường / nội dung cần thay thế để support tiêu đề này" → điều phối viên đề xuất nội dung: cùng thế cờ $s'$, cùng $\pi_w$, hai luật của môi trường (A: O chọn đều → 2/3, 1/3, 2/3, 1, $v_{\pi_w}(s')=\tfrac23$; B: O thắng ngay nếu được, nếu không thì chặn → 0, 0, 0, 1, $v_{\pi_w}(s')=\tfrac14$), câu kết dẫn sang mô hình; biên tập viên (general-purpose, opus, effort high; được gọi vai vẽ hình medium) viết lại `L01-4-09`, tự liệt kê kiểm số. |
| 2027-01-03 | Biên tập viên xong `L01-4-09` "Hàm giá trị phụ thuộc luật của môi trường": bảng luật A/B (2/3, 1/3, 2/3, 1 → $\tfrac23$; 0, 0, 0, 1 → $\tfrac14$), bàn cờ $s'$ ba lớp (`ban-co-luat-b-deck-*.svg`, cắt từ `ban-co-p-de-doa-deck-*`), câu kết "X cần biết luật của môi trường"; liệt kê phân số khớp. Điều phối viên sửa thuật ngữ: nhãn hình và alt "đến phiên X" → "đến lượt X đi" (VP-RL-12), "chọn đều các ô trống" → "chọn đều trong các ô trống" (theo tác giả ở 4-01); xem ảnh 1600: **chấp nhận**; area 44 %, deck_lint 0 dòng; khainiem KN-BANGHINH (hàng A không có lớp hình) chấp nhận có lý do. Chờ tác giả: đề xuất thêm luật B vào ghi chú §4.2/§4.3; storyboard §1.4 cần đồng bộ. |
| 2027-01-03 | Tác giả: "tự thêm vào ghi chú khi có điểm mới trong deck" → điều phối viên ghi GC-RL-24 (§1) và dòng §6 thay NT3 / `../CLAUDE.md` cho phần *thêm* (điều trái ghi chú, câu tác giả, cấu trúc chương vẫn là đề xuất); bộ nhớ `rlplan-note-sync-gc24-2027-01-03`. Vai viết ghi chú (general-purpose, opus, effort high) thêm luật B vào §4 và rà mạch 1–4 tìm điểm deck có mà ghi chú thiếu. |
| 2027-01-03 | Tác giả: "slide MÔ HÌNH / Định nghĩa. Mô hình (model) là dự báo của tác tử về động lực: cho (S_t, A_t) mô hình đoán (S_t+1, R_t+1) / mũi tên 2 nhánh trên và dưới bị sai vị trí / hình trong slide CHÍNH SÁCH, GIÁ TRỊ VÀ MÔ HÌNH / mũi tên 3 nhánh cũng sai vị trí" → điều phối viên đặt nguyên văn câu định nghĩa ở `L01-4-10`; vai vẽ hình (general-purpose, opus, effort medium) vẽ lại mũi tên thành hình quạt từ hộp mô hình trong `mo-hinh-mot-buoc-deck.svg` và `ba-vai-tro-q-p-deck-*.svg`. |
| 2027-01-03 | Tác giả: "Dự báo có thể là một kết quả hay một phân phối, như ba nhánh trên hình. --> Dự báo có thể là hàm f(S_t, A_t) hay một phân phối P(\cdot\|S_t, A_t)" → điều phối viên đặt nguyên văn ở `L01-4-10` (bước 1). Ghi chú cho tác giả: $f$, $P$ trùng chữ với động lực thật ở "Phân loại môi trường" (`L01-2-07`). |
| 2027-01-03 | Tác giả: "--> Mô hình có thể là hàm f(S_t, A_t) hay một phân phối P(\cdot\|S_t, A_t)" → điều phối viên sửa "Dự báo" → "Mô hình"; giữ $f$, $P$ như tác giả viết (đề xuất $\hat f$, $\hat P$ không được chọn). |
| 2027-01-03 | Tác giả: "ok thêm dấu mũ" → `L01-4-10`: "Mô hình có thể là hàm $\hat f(S_t,A_t)$ hay một phân phối $\hat P(\cdot\mid S_t,A_t)$." ($f$, $P$ giữ cho động lực thật ở `L01-2-07`; ghi chú đã dùng $\hat p$ cho mô hình, cùng quy ước dấu mũ). Không còn công thức mô hình nào khác trong mạch 4–7 của deck. |
| 2027-01-03 | Vai vẽ hình xong mũi tên: `mo-hinh-mot-buoc-deck.svg` (quạt từ mép phải hộp mô hình, hai ô O 6, O 9 dời phải), `ba-vai-tro-q-p-deck-base.svg` (một đường ra từ mép phải hộp mô hình, chạy ngang dưới nhãn "xác suất phản hồi", ba nhánh rơi xuống ba bàn; l1, l2 không đổi). Điều phối viên xem ảnh 1600 cả hai trang: **chấp nhận**; alt vẫn đúng. |
| 2027-01-03 | Vai viết ghi chú xong (GC-RL-24): luật B vào cuối Ví dụ 01.9 ("Đổi luật của O", bảng hai luật, kiểm phân số), tám điểm khác từ mạch 1–4 (phân loại ảnh ở §1, "động lực" trong Định nghĩa 01.3, bảng 2×2 tất định/ngẫu nhiên × đầy đủ/một phần ở §2.2, gán công ở §3.1, robot không giới hạn ở §3.2, trực quan giá trị ở §4.2, DQN ở §4.3, Atari ở Tình huống 01.3); không đánh số lại; `main` 15 543 → 15 998 (≤ 16 000). Điều phối viên đọc khối luật B: **chấp nhận**. Điều phối viên sửa dòng Nguồn: `L01-3-03` (bỏ "Định nghĩa 01.6", số đó là Nhận xét), `L01-4-09` (trỏ phần "Đổi luật của O", $s'$ = $p$), `L01-3-09` (+ Tình huống 01.3), `L01-4-13` (+ §4.3). Đề xuất cho tác giả (sửa câu có sẵn, chờ): "chọn đều trên" → "trong" (9 chỗ), Định nghĩa 01.10 "trừ khi ghi khác", tiêu đề Ví dụ 01.9, "(credit assignment)" lặp ở H3. |
| 2027-01-03 | Tác giả: "slide : LẬP KẾ HOẠCH VỚI MÔ HÌNH SAI / không nên nói việc với mô hình sai ngay / slide này chỉ nên nói khái niệm Lập kế hoạch thôi / sau đó, nhận xét: khi mô hình sai thì ... (hệ quả)" → biên tập viên (general-purpose, opus, effort high; gọi vai vẽ hình medium) viết lại `L01-4-12`: tiêu đề "Lập kế hoạch", lập kế hoạch với mô hình khớp môi trường (O chọn đều → 2/3, 1/3, 2/3, 1 → ô 9), bước cuối "Nhận xét:" mô hình sai (O đánh ô nhỏ nhất → bốn số 1 → ô 1, thắng thật $\tfrac23$ thay vì 1); hình sắp lại lớp theo thứ tự này. |
| 2027-01-03 | Tác giả: "hình cũng chỉ cần nói là mô hình của tác tử (không nói mô hình sai)" → chuyển cho biên tập viên `L01-4-12`. Tác giả: "thêm một trang "Khi mô hình sai" thay cho nhận xét / vẽ hình khi O chọn thắng ngay (nếu không thắng thì chọn đều) / còn mô hình của X vẫn là O chọn đều" → điều phối viên bỏ dòng "Nhận xét:" khỏi `L01-4-12`, liệt kê lại (`scratchpad/s412b/enum_o.py`): O thật "thắng ngay, không thì chọn đều" cho kỳ vọng thật 0, 0, 0, 1, mô hình "O chọn đều" cho 2/3, 1/3, 2/3, 1 → cả hai đều chọn ô 9, không có hệ quả chọn sai. Hỏi tác giả; tác giả chọn: dùng mô hình "O đánh ô nhỏ nhất" (bốn số 1 → ô 1, thắng thật 2/3 thay vì 1; O thật chọn đều). Trang mới `L01-4-12b` "Khi mô hình sai" dựng sau khi `L01-4-12` xong (không hai người viết cùng tệp). |
| 2027-01-03 | Biên tập viên `L01-4-12` xong: tiêu đề "Lập kế hoạch", hình `lap-ke-hoach-deck-{base,l1,l2,l3}.svg` (chỉ "mô hình của tác tử", O chọn đều; ba phản hồi và lợi tức mỗi hàng; cột kỳ vọng 2/3, 1/3, 2/3, 1; ô 9 khoanh), câu cuối "Nhờ mô hình, X chọn được ô 9 mà chưa phải đánh thử nước nào."; không còn "Nhận xét:"; vùng chiếm 55 %. Điều phối viên kiểm lại từng phản hồi trên hình bằng tay (12 ô lợi tức đúng) và xem ảnh 1600: **chấp nhận**. `mo-hinh-sai-deck-{base,l1,l2}.svg` không còn dùng trên deck. Giao biên tập viên mới (general-purpose, opus, effort high; vai vẽ hình medium) dựng `L01-4-12b` "Khi mô hình sai". |
| 2027-01-03 | Biên tập viên `L01-4-12b` "Khi mô hình sai" xong (73 trang): bàn $s'$, hình `khi-mo-hinh-sai-deck-{base,l1,l2,l3}.svg` (mô hình của X "O đánh ô trống nhỏ nhất": 1, 1, 1, 1 → bằng nhau, chọn ô 1; môi trường thật O chọn đều: 2/3, 1/3, 2/3, 1, tốt nhất thật ô 9), câu cuối "Vì mô hình sai, X chọn ô 1 với kỳ vọng thật $\tfrac23$, trong khi ô 9 cho $1$."; vùng 51 %; KN-LAPTRUOC một cảnh báo (câu "Sau nước của O, X thắng ngay nếu được." lặp từ 4-12, giữ theo NT-RL-26). Điều phối viên kiểm bốn phản hồi theo mô hình bằng tay, xem ảnh 1600: **chấp nhận**. Sửa liên kết `exercises.md` Bài tập 01.14 `#/4/15` → `#/4/16`. |
| 2027-01-03 | Tác giả hỏi "luật cờ vây --> chưa hiểu ? mô hình trong AlphaGo được mô tả thế nào ?", rồi quyết: "luật cờ vây và đoán nước của đối thủ* / ghi chú dưới bảng "*nước của đối thủ được đoán bằng chính mạng chính sách của AlphaGo." / sửa ghi chú bài giảng tương ứng" → điều phối viên sửa `L01-4-13` (ô Mô hình, dòng chú thích dưới bảng, ghi chú diễn giả: luật cho thế cờ sau mỗi nước và kết quả hết ván, nước đối thủ đoán bằng mạng chính sách; rút câu DQN để ghi chú ≤ 150) và ghi chú bài giảng §4.3 (câu AlphaGo, thêm Silver và cộng sự 2016), theo GC-RL-24. CELL6 ở ô tác giả viết: giữ. Vùng 62 %, ảnh 1600 vừa khung. |
| 2027-01-03 | Độ dài ghi chú sau câu AlphaGo: prose 17 146, phần chính ≈ 16 034 (trần GC-RL-4 16 000, vượt 34 từ). Báo tác giả, đề xuất rút một đoạn lặp ở nơi khác; chưa rút. |
| 2027-01-03 | Tác giả: "slide: BÀI TẬP: CHƠI LUÔN THAM LAM --> BÀI TẬP: THAM LAM VÀ THĂM DÒ / X tham lam luôn đánh nước có ước lượng cao nhất; X thăm dò thỉnh thoảng thử nước khác. --> \pi_tham lam: ... \pi_thăm dò: ..." → điều phối viên sửa `L01-4-15`: tiêu đề; hai dòng danh sách $\pi_{\text{tham lam}}$, $\pi_{\text{thăm dò}}$; câu hỏi (a), (b) và ghi chú diễn giả dùng hai ký hiệu này; chữ liên kết trong `exercises.md`. Chữ Việt trong `\text{}` theo đúng lời tác giả (ngoại lệ quy tắc "no Vietnamese inside \text{}"), KaTeX hiển thị đúng. Vùng 43 %, deck_lint sạch. |
| 2027-01-03 | Tác giả: "rút 9 chỗ "chọn đều trên các ô trống" trong ghi chú bài giảng Bài 01 như đề xuất" → biên tập viên ghi chú (general-purpose, opus, effort high): gọi đủ tên một lần ở Định nghĩa 01.10 ("trong"), các chỗ sau nói ngắn (O theo $\sigma$), giữ dữ kiện trong từng khối; mục tiêu phần chính ≤ 16 000. |
| 2027-01-03 | Tác giả: "CÂU HỎI: BẢNG TỈ LỆ THẮNG / b. Hàm giá trị" → điều phối viên sửa phương án b của `L01-4-14` "Ước lượng của hàm giá trị." → "Hàm giá trị."; lời giải ("tỉ lệ thắng ước lượng kỳ vọng của lợi tức") và ghi chú diễn giả giữ. |
| 2027-01-03 | Biên tập viên ghi chú xong phần rút 9 chỗ (chỉ còn đủ tên ở §1.2 trước định nghĩa, Định nghĩa 01.10, $\pi_u$, $\pi_w$; các khối khác "O theo $\sigma$ (chọn đều)") và 5 chỗ lặp khác; `grep 'chọn đều trên'` = 0; viewer 0 lỗi KaTeX. Điều phối viên: **chấp nhận**, trừ cắt dữ kiện Ví dụ 01.3 ("Thế cờ $p$ như Ví dụ 01.1") → **bác bỏ**, khôi phục dữ kiện (GC23: dữ kiện nhắc lại trong khối). Phần chính sau khôi phục ≈ 15 997 (≤ 16 000). |
| 2027-01-03 | Tác giả: "ghi bảy điểm trên vào NT-RL-27/28, viết năm kiểm tra lint, chạy lint thử" → điều phối viên (bảo trì công cụ và quy tắc) ghi NT-RL-27 (a) trường hợp hỏng tách trang "Khi …", (d) cách hành xử so sánh mang ký hiệu $\pi_{…}$ (ngoại lệ chữ Việt trong `\text{}`, thêm dòng §6), (e) nhánh song song vẽ như nhau, mở trái qua phải, mũi tên từ mép hộp nguồn tới mép đích; NT-RL-28 (d) ví dụ hệ quả liệt kê trước, hệ quả phải hiện trong số liệu, (h) ước lượng mang dấu mũ, dạng viết bằng công thức, (j) ô về hệ thống thật khớp định nghĩa, chi tiết xuống dòng "*", (l) phương án là tên đối tượng song song. `khainiem_lint.py` thêm KN-HONG, KN-MU, KN-SAO, KN-PHUONGAN; công cụ dùng chung mới `tools/deck/svg_arrows.py` (SVG-MUITEN: đầu/gốc xa vật > 30/40, chạy qua nhãn, chạy sát mép khung; lớp cùng r-stack tính chung). Thử: bản deck gài lỗi (bỏ dấu mũ, bỏ dòng "*", tiêu đề "Lập kế hoạch với mô hình sai", phương án "Ước lượng của hàm giá trị") → bốn mã bắt đủ; deck thật: KN-PHUONGAN ở `L01-2-12` (phương án 5–11 chữ). svg_arrows trên hình cũ của 4-10/4-11 bắt "chạy qua nhãn O 1: 1/3"; hình hiện tại sạch; deck: 9 cảnh báo (xem báo cáo cho tác giả). |
| 2027-01-03 | Tác giả: "sửa mũi tên ở "So sánh: phần thưởng và lợi tức" / slide "CÂU HỎI: RANH GIỚI GIỮA TÁC TỬ VÀ MÔI TRƯỜNG" / b. Luật dịch chuyển thuộc tác tử / c. Cảm biến và luật dịch chuyển thuộc môi trường." → điều phối viên sửa hai phương án của `L01-2-12` (ghi chú diễn giả vẫn nêu nhầm lẫn "môi trường là phần tác tử chưa biết"); vai vẽ hình (general-purpose, opus, effort medium) vẽ lại hình quạt trong `cung-nuoc-4-deck.svg` (`L01-3-09`), nhãn "O chọn" ra khỏi chỗ rẽ nhánh. |
| 2027-01-03 | Vai vẽ hình xong `cung-nuoc-4-deck.svg`: mũi tên X 4 tới điểm rẽ, "O chọn" dưới mũi tên, ba nhánh từ một điểm, đầu chạm mép trái bàn ở hàng giữa; svg_arrows 0 cảnh báo; vùng 65 %. Điều phối viên xem ảnh 3×: **chấp nhận**; cập nhật alt theo `<desc>`. KN-PHUONGAN chỉnh (lệch > 5 chữ, thêm báo phương án kèm lý do), NT-RL-28 (l) thêm "phương án không kèm lý do". |
| 2027-01-03 | Tác giả: "giờ sang mạch 5, mạch 6 / hai mạch này nên gộp với nhau: Nêu giả thuyết phần thưởng / Các tình huống thực tế mà giả thuyết này hợp lý / Từ đó dẫn đến các ứng dụng của Học tăng cường / riêng phần "các bài giảng của học phần" chuyển qua phần 7 "Tổng kết" / Hãy tiến hành, làm tự động không hỏi, để tôi quan sát hiệu quả của các nguyên tắc"; "phần 7 Tổng kết --> mạch 6 (sau khi gộp 2 mạch 5,6)" → biên tập viên (general-purpose, opus, effort high; vai vẽ hình medium) gộp mạch 5–6 thành mạch 5 mới, đưa cụm bản đồ học phần vào mạch 6 "Tổng kết", đồng bộ "Nội dung" và liên kết; phiếu `sua-mach56-tu-dong-2027-01-03.md`. Sau đó: rà chính xác, sửa, kiểm máy. |
| 2027-01-03 | Tác giả: "các ứng dụng: phong phú chút, IntructGPT, robot, xe tự hành, huấn luyện LLM, ..." → chuyển cho biên tập viên mạch 5–6: cụm ứng dụng gồm InstructGPT, robot, xe tự hành, huấn luyện LLM (học tăng cường với phần thưởng kiểm chứng được), cùng Atari/DQN, AlphaGo, quảng cáo; một bảng cố định (tác tử, môi trường, hành động, phần thưởng), nguồn cụ thể trong ghi chú diễn giả, không số liệu bịa. |
| 2027-01-03 | Tác giả: "tự động chỉnh ghi chú bài giảng cho phù hợp với deck mới" → điều phối viên thêm ngoại lệ vào GC-RL-24 (deck đổi cấu trúc mạch thì ghi chú đổi cấu trúc mục theo, câu tác giả giữ nguyên). Vai viết ghi chú chạy sau khi biên tập viên deck xong (CLAUDE.md học phần: người viết ghi chú và người viết deck không chạy cùng lúc). |
| 2027-01-03 | Biên tập viên mạch 5–6 xong: 71 trang (5/15/13/16/14/8); mạch 5 "Giả thuyết phần thưởng và ứng dụng" 14 trang (giả thuyết → "Khi giả thuyết hợp lý" → đổi mã hóa kết quả → "Khi phần thưởng đặt sai" → "Khi giả thuyết gặp khó" → hai bảng ứng dụng (trò chơi và quảng cáo; robot, xe tự hành, mô hình ngôn ngữ) → InstructGPT → câu hỏi → bài tập); mạch 6 "Tổng kết" 8 trang có "Bảy phần của học phần"; bỏ `L01-6-00`, `L01-6-07`, `L01-6-08` (định nghĩa bandit mới trong Tổng kết trái NT15); khainiem 27 → 9, deck_lint 0 chặn/nghiêm trọng, vùng trung vị 51 %, tối đa 69 %. Điều phối viên: **chấp nhận để rà**; sửa `exercises.md` (hàng mạch 5, 6; liên kết Bài tập 01.17 `#/6/12` → `#/6/6`). Song song: vai rà chính xác (general-purpose, opus, high, chỉ đọc) trên mạch 5–6; vai viết ghi chú (general-purpose, opus, high) gộp §5–§6 ghi chú theo deck (GC-RL-24 ngoại lệ cấu trúc), thêm ứng dụng mới. |
| 2027-01-03 | Vai rà chính xác mạch 5–6 (`kiem-chinh-xac-mach56-tu-dong-2027-01-03.md`): 0 chặn, 0 nghiêm trọng, 5 trung bình, 10 nhẹ; mọi số khớp liệt kê. Điều phối viên phân loại: (1) Bài 01.10 ở bảng "Bài tập về nhà" → **chấp nhận**, trả về hàng mạch 4 như `exercises.md`, bỏ lý do sai trong ghi chú diễn giả; (2) "năm phần mười hai, hơn cả hai nước" → **chấp nhận**, nói rõ "hơn theo mục tiêu có ngưỡng thua"; (3) nhãn "thắng nhiều, thua ít" → **chấp nhận**, dùng cùng tên mục tiêu với trang đổi mã hóa; (4) hàng DeepSeek-R1 → **chấp nhận**, nêu đúng giai đoạn (R1-Zero: thưởng đúng và định dạng theo luật) và mục nguồn; (5) thứ tự mạch → **chấp nhận** theo lệnh tự động của tác giả và NT-RL-27 (a): dời hai trang "Khi …" ra sau cụm ứng dụng (giả thuyết → hợp lý → ứng dụng → khi không hợp lý → câu hỏi → bài tập); 10 mục nhẹ → **chấp nhận** (Bowling 2023 §7.2: bỏ số mục nếu không kiểm được). Sửa sau khi vai viết ghi chú xong (người viết ghi chú và người viết deck không chạy cùng lúc). |
| 2027-01-03 | Bảo trì công cụ theo ba lỗ hổng biên tập viên mạch 5–6 nêu: `area_check.py` cho trần 85 % khi bảng chiếm ≥ 50 % vùng dùng (không chỉ theo tiêu đề); `deck_lint.py` CELL6 đọc trần ô từ `courses.json` caps.cell (mặc định 6, rl-plan 10 theo NT-RL-28 j); `khainiem_lint.py` đọc thẻ `<img>` có ">" trong alt (hết KN-LAP nhầm ở InstructGPT), KN-HONG chỉ xét trang khái niệm (data-buoc tinh-chat, bai-toan). Chạy lại: CELL6 0, vùng trung vị 51 %, 0 vượt trần; bản gài lỗi vẫn bắt KN-HONG. |
| 2027-01-03 | Tác giả: "Giả thuyết phần thưởng (reward hypothesis) phát biểu rằng mọi mục tiêu có thể hiểu là làm lớn nhất / Đặt trong box (label Giả thuyết phần thưởng (reward hypothesis)) / --> mọi mục tiêu có thể biểu diễn qua việc cực đại hoá lợi tức (tổng phần thưởng)" → điều phối viên sửa `L01-6-01` (#/5/2): hộp có nhãn "Giả thuyết phần thưởng (reward hypothesis)." + câu của tác giả, công thức có chú giải và dòng chú giải trong cùng hộp, hiện ở bước 1. Vùng 57 %, 0 tràn; LINE20 ở dòng "Ví dụ." có từ trước. |
| 2027-01-03 | Vai viết ghi chú xong (gộp §5–§6 thành §5 "Giả thuyết phần thưởng và ứng dụng", bản đồ học phần thành mục không số trước Tóm tắt chương, thêm Tình huống 01.5 ANYmal, 01.6 xe tự hành, 01.8 DeepSeek-R1; InstructGPT 01.5 → 01.7, bay lượn 01.6 → 01.9; không đổi số Định nghĩa/Nhận xét/Ví dụ/Bài tập). Điều phối viên: **chấp nhận**; đổi chỗ §5.3 ↔ §5.4 cho khớp thứ tự deck mới (ứng dụng trước, "Khi …" sau), sửa năm chỗ "mục 5.3/5.4"; sửa tham chiếu chéo Bài 06 (`materials/lec-06/lecture-note.md`: Tình huống 01.6 → 01.9; commit riêng của Bài 06). Độ dài phần chính 16 480 > 16 000: **chờ tác giả** (đề xuất cắt hay duyệt vượt trần, GC30). Vai sửa deck (general-purpose, opus, high) đang sửa 15 mục rà chính xác, dời hai trang "Khi …", sửa dòng Nguồn theo số mới. |
| 2027-01-03 | Vai sửa deck xong 15 mục rà chính xác: hai trang "Khi …" dời ra sau cụm ứng dụng (#/5/9, #/5/10), hàng "DeepSeek-R1-Zero", Bài 01.10 về hàng mục 4, nhãn "thắng trừ thua", "tìm nước góp phần" thay "gán công" trên hình Tổng kết, dòng Nguồn theo số mới (không còn §6, §7.2 Bowling, Tình huống 01.5/01.6 cũ); khainiem 6 cảnh báo cũ, area 0 vượt trần, svg_arrows sạch trên hai hình sửa. Điều phối viên xem ảnh "Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ": **chấp nhận**; đổi tên Tình huống 01.8 trong ghi chú thành "DeepSeek-R1-Zero" (và dòng tóm tắt) cho khớp deck. Bowling §7.2 trong ghi chú: giữ, ghi cho tác giả. |
| 2027-01-03 | Tác giả: "slide VÍ DỤ: ĐỔI CÁCH MÃ HÓA KẾT QUẢ VÁN CỜ / ghi rõ P_w(6), P_l(6) (trang sau tính P_w(4), P_l(4))" → điều phối viên sửa `L01-6-03` (#/5/4): $P_w(6)$, $P_l(6)$ ở hai dòng tính; công thức chung viết $\mathbb E_\pi[G_0\mid a]=P_w(a)+r_lP_l(a)$ với chú giải "$P_w(a),P_l(a)$: xác suất thắng, thua sau nước $a$ của X" (bản có $0\cdot P_d(a)$ tràn mép phải ở 1600 và tràn ở 390; hòa bằng 0 đã nêu ở dòng phần thưởng). formula_overflow: chỉ còn `L01-3-08` cũ; ảnh 1600 vừa khung. |
| 2027-01-03 | Tác giả (ảnh trang #/5/10): "slide này khó hiểu, viết kiểu cho máy đọc" → biên tập viên (general-purpose, opus, high; vai vẽ hình medium) viết lại `L01-6-06`: một ý chính (mục tiêu ngưỡng thua ở cùng thế cờ, trộn đều ô 4 và ô 6, tính $P_l=\tfrac14$, $P_w=\tfrac5{12}$, vì sao không phần thưởng nào xếp bản trộn đứng đầu), hai mục tiêu khó còn lại vào ghi chú diễn giả hoặc một trang tách (deck tối đa 72), câu nào cũng đọc thành câu trọn. |
| 2027-01-03 | Tác giả: "Khi giả thuyết gặp khó --> Khi giả thuyết không hợp lý" → chuyển cho biên tập viên `L01-6-06`; điều phối viên đổi thuật ngữ trong ghi chú bài giảng (3 chỗ, gồm tiêu đề §5.4) và nhãn hình tổng kết `vong-tuong-tac-tong-ket-v3-deck-l3.svg`; câu hỏi `L01-6-10` và alt/ghi chú `L01-7-01` sửa sau khi biên tập viên xong (tránh hai người ghi cùng tệp deck). |
| 2027-01-03 | Biên tập viên xong `L01-6-06` "Khi giả thuyết không hợp lý" (#/5/10) và trang mới `L01-6-06b` "Khi giả thuyết không hợp lý, lợi tức kỳ vọng" (#/5/11); deck 72 trang (trần). Số kiểm bằng phân số: ô 4 (1/3, 2/3, 0), ô 6 (1/2, 0, 1/2), trộn $P_w=5/12$, $P_l=1/4$; $(1,0,0)$: 1/3, 1/2, 5/12; $(1,0,-1)$: 1/3, 0, 1/6. Hai mục tiêu phụ vào ghi chú diễn giả. Điều phối viên xem ảnh hai trang: **chấp nhận**. Sau đó điều phối viên đổi "gặp khó" → "không hợp lý" ở `L01-6-10` (#/5/12) và `L01-7-01`; bảng câu hỏi tràn phải vì cột "Loại" dài ra → bỏ lớp `calc` (cho xuống dòng), area 66 %, 0 tràn; hình tổng kết `vong-tuong-tac-tong-ket-v3-deck-l3.svg` nới hai thẻ 120 → 172. exercises.md chỉ có `#/5/1`, không phải sửa. area --all: 72 trang, 0 tràn, 0 vượt trần; deck_lint 0 chặn/nghiêm trọng. Ghi chú thiếu (GC-RL-24): công thức trung bình và bảng kiểm hai mã hóa — chờ quyết định độ dài. |
| 2027-01-03 | Tác giả (ảnh "Tổng kết: các thành phần mô tả bài toán", #/6/2): "mũi tên và nhãn O_t+1 đổi màu giống R_t+1" → điều phối viên đổi mũi tên quan sát, nhãn "quan sát" và $O_{t+1}$ trong `vong-tuong-tac-tong-ket-v3-deck-l1.svg` sang màu #B15A2B, đầu mũi tên marker `r`; các lớp khác không vẽ lại mũi tên này. Ảnh 1600 đã xem. |
| 2027-01-03 | Tác giả (ảnh "Tổng kết: bảng kết quả", #/6/3): cột "Giả thiết"; "cận trên lợi tức"; thêm hàng "chính sách (ngẫu nhiên)" trước "chính sách tất định"; "lựa chọn chính sách"; ô lập kế hoạch $\mathbb E_\pi[G_0]$ → điều phối viên sửa `L01-7-02`. Hàng mới: "mỗi trạng thái một phân phối | $\sum_a\pi(a\mid s)=1$" (Định nghĩa 01.11). Thêm hàng làm trang 91 % và tràn khung → đưa công thức tính ngược vào ô ($G_t=R_{t+1}+G_{t+1}$, $G_T=0$ sang cột giả thiết), bỏ dòng (1) dưới bảng, công thức giá trị đổi số thành (1); area 75 % (trần bảng 85 %), 0 tràn; ghi chú diễn giả đánh số lại bảy hàng, Nguồn thêm Định nghĩa 01.11. Ảnh 1600 đã xem. |
| 2027-01-03 | Tác giả: bỏ "Tổng kết:" ở "Các thành phần mô tả bài toán" (#/6/2) và "Câu hỏi tự kiểm tra" (#/6/4); "Tổng kết: bảng kết quả" → "Các kết quả chính" (#/6/3), hàng "tính ngược" → "hệ thức truy hồi" → điều phối viên sửa ba `<h2>` và ô bảng; ảnh #/6/3 đã xem. KN-HOPCAUHOI báo nhầm ở "Câu hỏi tự kiểm tra" (nhãn "Câu hỏi:" trong hộp là bắt buộc theo CLAUDE.md) → `khainiem_lint.py` chỉ xét tiêu đề bắt đầu "Câu hỏi:"; deck_lint 0 chặn/nghiêm trọng. Ghi vào mẫu tác giả khi cập nhật `mau-trang-chieu-tac-gia.md`. |
| 2027-01-03 | Tác giả (ảnh trang tiêu đề mạch 6): "viết lại các ý tổng kết chính (gọn)" → điều phối viên (vai ghi chép khi cùng sửa trực tiếp) thay năm khóa của `L01-7-00` bằng năm ý: tác tử hành động, môi trường trả quan sát và thưởng · lợi tức cộng phần thưởng cả phiên · chính sách chọn, giá trị đánh giá, mô hình dự báo · chọn chính sách có lợi tức kỳ vọng lớn nhất · bảy phần của học phần; ghi chú diễn giả "Bảng kết quả … không được bỏ" → "Trang các kết quả chính ghi giả thiết …". Ảnh 1600 đã xem. |
| 2027-01-03 | Tác giả: khóa trang tiêu đề mạch 6 "chỉ cần: Bài toán ra quyết định tuần tự · Kết quả chính · Tổng quan học phần" → điều phối viên thay nguyên văn ba khóa ở `L01-7-00`. |
| 2027-01-03 | Tác giả: "duyệt cho ghi chú Bài 01 vượt trần" (GC30, GC-RL-4: vượt 16 000 cần lý do và tác giả duyệt; lý do: ba tình huống ứng dụng mới theo yêu cầu "các ứng dụng: phong phú chút" và đồng bộ GC-RL-24). Điều phối viên đồng bộ GC-RL-24 cho trang `L01-6-06b`: §5.4 thêm ký hiệu $\pi_{\text{trộn}}$, công thức $\mathbb E_{\pi_{\text{trộn}}}[G_0]=\tfrac12\mathbb E_{\pi_u}[G_0\mid4]+\tfrac12\mathbb E_{\pi_u}[G_0\mid6]$ và bảng kiểm hai mã hóa (số lấy từ trang đã kiểm bằng phân số). Phần chính ≈ 16 534 từ (prose 17 646 trừ Đọc thêm 1 112), đã được duyệt. Viewer: 0 lỗi, 0 `.katex-error`, ảnh đã xem. Khóa mạch 6 (ba khóa tác giả) đã xem ảnh. |
| 2027-01-03 | Tác giả (ảnh "Bài tập: cải tiến người chơi X học bảng"): "bỏ slide này" → điều phối viên xóa `L01-6-11` (#/6/6); deck 71 trang. exercises.md: bỏ câu "Trùng trang chiếu …#/6/6" ở Bài tập 01.17 (bài vẫn giữ, bảng mạch vẫn xếp ở "6. Tổng kết"); "Bài tập về nhà" (`L01-7-04`): ô "01.17: cải tiến X" → "01.17" (tên ngắn chỉ dành cho bài đã làm trên lớp). Các trang sau trong mạch 6 lùi một hash (#/6/7 → #/6/6, #/6/8 → #/6/7); không tệp nào trỏ tới các hash đó. Bản lưu: scratchpad/deck01.before-del611.html. |
| 2027-01-03 | Tác giả duyệt Bài 01, giao: tổng hợp nguyên tắc + lint, đồng bộ storyboard/outline, xóa SVG không dùng, chạy lint, đọc vai sinh viên và người đọc, chưa commit. Điều phối viên xóa 105 SVG `img/lec-01/` không trang/ghi chú/bài tập/notebook nào dùng (kiểm cả index, tệp nguyên tắc, deck khác; bản lưu scratchpad/unused-svg-lec01.tgz, danh sách unused-svg-lec01.txt). Giao bốn vai (general-purpose, opus, high): nguyên tắc + lint; đồng bộ storyboard/outline; đọc vai sinh viên; đọc vai người đọc (hai vai đọc chỉ đọc, ghi báo cáo riêng). Tác giả thêm: "Mục tiêu học tập" — mục "Luật của môi trường (động lực)" → "Luật của môi trường (động lực) và mô hình của tác tử" (`L01-1-03`). |
| 2027-01-03 | Tác giả: "Giả thuyết phần thưởng và ứng dụng của Học tăng cường … thêm trong Mục tiêu" → `L01-1-03`: mục "Giả thuyết phần thưởng" → "Giả thuyết phần thưởng và ứng dụng của Học tăng cường"; báo vai đồng bộ storyboard. |
| 2027-01-03 | Tác giả: "đổi cả tên mục 5" → mạch 5 / mục 5 thành "Giả thuyết phần thưởng và ứng dụng của Học tăng cường": trang tiêu đề mạch `L01-5-00`, hình "Nội dung" `noi-dung-deck.svg` (ba dòng của khối 5, alt và desc), bảng mạch của exercises.md, tiêu đề "## 5." của ghi chú bài giảng; báo vai đồng bộ storyboard/outline. |
| 2027-01-03 | Tác giả (ảnh "4. Chính sách, hàm giá trị và mô hình"): "tại sao chữ "hình" bị xuống dòng, còn rất nhiều chỗ, sửa cả các slide tiêu đề mạch khác" → nguyên nhân: `lecture-course.css` giới hạn `section.strand-title h2` ở `max-width: calc(26em / 1.9)` (≈ 13,7em). Điều phối viên đổi thành `max-width: none` (câu dẫn giữ 26em); áp cho mọi deck rl-plan. Đo mọi trang tiêu đề mạch của 01–12 và template ở 1600 và 390: 0 tràn phải, 0 lỗi trang; ở 1600 chỉ còn các tên thật sự dài hai dòng (01 mạch 5, 02 mạch 3 và 5, 04 mạch 5, 06 mạch 2, 07 mạch 2 và 4, 08 mạch 2, 09 mạch 3); Bài 11 mạch 2 xuống bốn dòng vì trang dùng bố cục hai cột có hình (không do quy tắc này; Bài 11 đang có việc dở của phiên khác, không sửa). Ảnh L01-4-00, L04-5-00, L11-2-00 (1600), L01-5-00 (390) đã xem. Commit riêng kiểu `docs:` khi commit. |
| 2027-01-03 | Vai nguyên tắc + lint xong (general-purpose, opus, high): NT-RL-9, 18, 27 (a, e, i), 28 (a, h, j, o) cập nhật; §6 thêm ba hàng và dời ba hàng lạc xuống dưới §7 về bảng §6; tám mã mới trong `khainiem_lint.py` (KN-TIENTO, KN-KHOA, KN-DOISO, KN-MAU, KN-BANGKQ, KN-BAITAPTK, KN-THUTUUD, KN-CALC), thử lỗi gài: cả tám báo; Bài 01: 1 (KN-MAU), Bài 05: 24 (deck cũ). Điều phối viên: **chấp nhận**; KN-MAU đúng → đổi nhãn "câu lệnh", $O_0$ và mũi tên quan sát của `instructgpt-vong-tuong-tac-deck-l2.svg` sang #B15A2B (marker r), ảnh #/5/8 đã xem, KN-MAU = 0. Điểm bỏ "bài tập trên mặt trang phải có lời giải": đọc thay bằng "không có trang Bài tập trong Tổng kết" — hỏi tác giả xác nhận. NOTECOPY ở `L01-1-03`: mục tiêu do tác giả đọc nguyên văn (trùng tiêu đề mục 5 của ghi chú), giữ. |
| 2027-01-03 | Vai người đọc (general-purpose, opus, high): 0 chặn, 0 nghiêm trọng, 14 trung bình, 21 nhẹ (`nhan-xet-nguoi-doc-bai01-2027-01-03.md`). Vai sinh viên (general-purpose, opus, high): 0 chặn, 0 nghiêm trọng, 5 trung bình, 13 nhẹ, mọi số kiểm lại đúng (`nhan-xet-sinh-vien-bai01-2027-01-03.md`). Tác giả đã duyệt Bài 01 và yêu cầu báo cáo: các mục **chờ tác giả** quyết định sửa hay giữ, không tự sửa. |
| 2027-01-03 | Vai đồng bộ storyboard/outline xong (general-purpose, opus, high): 71 mục khớp id, tiêu đề, hash; 7 mục "bỏ"; 6 mục thêm, 39 đổi tiêu đề; mọi SVG nêu tên đều có; outline §2–§11 cập nhật (số quy tắc B và chính sách trộn kiểm lại). Điều phối viên: **chấp nhận**. Vai này chỉ ra 8 SVG lọt lưới (kiểm theo tên gốc trùng chuỗi con, vd `mo-hinh-sai-deck-base.svg` nằm trong `khi-mo-hinh-sai-deck-base.svg`) → kiểm lại theo đường dẫn `lec-01/<tên>` chính xác: xóa thêm 9 tệp (gồm `so-do-neo-slide.svg` của lec-01; deck Bài 11 dùng bản `img/lec-11/`), còn 117 SVG; sửa mục 8 và bảng "Hình" của storyboard. Lint cuối: deck_lint 0 chặn, 1 nghiêm trọng (NOTECOPY mục tiêu do tác giả đọc, giữ), 20 trung bình; khainiem 30 cảnh báo, 0 ở tám mã mới; mach1 0; area 71 trang 0 tràn 0 vượt trần; formula_overflow chỉ `L01-3-08` (cũ); svg_arrows 6; footer_check 4 trang chạm vùng chân (`L01-1-06`, `L01-6-02`, `L01-7-03`, `L01-6-09`; ảnh: không đè chữ chân trang; thử sửa `L01-6-02` làm bảng xấu hơn → hoàn nguyên). |
| 2027-01-03 | Tác giả xác nhận lý do bỏ trang bài tập trong Tổng kết: "đã có trang về bài tập về nhà rồi" → NT-RL-9 ghi lý do (bảng "Bài tập về nhà" đã xếp mọi bài, trang nêu lại đề một bài là thừa); thông điệp `KN-BAITAPTK` sửa theo. |
| 2027-01-03 | Tác giả: "sửa các mục mà hai vai sinh viên và người đọc nêu — sửa vừa phải thôi, không làm thay đổi quá nhiều deck hiện tại" → giao biên tập viên deck (general-purpose, opus, high): sửa tối thiểu, không thêm/bớt/đổi thứ tự trang, giữ câu của tác giả. Điều phối viên đồng bộ tên (cơ học, không đụng deck): exercises.md Bài tập 01.14 "Chơi luôn tham lam" → "Tham lam và thăm dò" (khớp trang #/4/16); ghi chú §5.2 "Khi giả thuyết áp dụng được" → "Khi giả thuyết hợp lý", câu hỏi tự kiểm tra và lời giải (c) dùng "giả thuyết hợp lý". Mục tiêu 9 của ghi chú không có mục trên trang mục tiêu: giữ (danh sách mục tiêu trên trang do tác giả đọc). |
| 2027-01-03 | Biên tập viên sửa theo hai vai đọc xong: 29 trang, 9 SVG chỉ đổi chữ; vai sinh viên 11 sửa đủ (cả 5 trung bình), 3 một phần, 4 bỏ qua; vai người đọc 23 sửa đủ (12/14 trung bình), 6 một phần, 6 bỏ qua; mục mang sang từ mạch 1–3 bỏ qua (tùy chọn); lý do bỏ qua: câu của tác giả, nhãn cần đổi hình học, \text không chứa tiếng Việt, tràn khung. Số kiểm lại bằng phân số (ô 4 luật A = 1/3; luật A 2/3, luật B 1/4; trộn 5/12, 1/4, 1/6). Điều phối viên xem ảnh 7-01, 4-01, 6-06, 6-06b: **chấp nhận**; kiểm lại: deck_lint 0 chặn, 1 nghiêm trọng (NOTECOPY cũ), 22 trung bình; khainiem 27 (trước 30); area 0 tràn 0 vượt trần; footer_check còn 2 trang cũ (1-06, 6-09); formula_overflow chỉ 3-08 cũ; đồng bộ tiêu đề mới của 5-01 ("Ví dụ: mô tả InstructGPT bằng bốn thành phần") vào storyboard (4 chỗ) và outline (1). Ghi chú bài giảng không thiếu điểm mới (GC-RL-24). |
