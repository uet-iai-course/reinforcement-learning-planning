# Nhật ký rà soát — Bài 03

## Trạng thái bản viết lại theo Sutton–Barto — 20-09-2026

- 47 slide trong 7 phần, 47 ghi chú diễn giả; 23 lượt dùng hình, gồm 22 SVG riêng. Không dùng ảnh raster trên slide.
- Phần 1 giữ thứ tự: tiêu đề bài giảng → Nội dung bài học → Từ tương tác đến mô hình xác suất → các slide tiếp theo của phần 1. Hai slide đầu cùng nằm trong section ngoài của phần 1.
- Tuyến chính 120 phút; 30 phút chữa bài tập. Mỗi phần có slide mở và slide câu hỏi đánh số. Dùng chung `lecture-slide.css`.
- Bản viết lại giữ 47 slide, bổ sung nguồn công thức theo Sutton và Barto. Kết quả mới nhất ở mục “Lượt đánh giá kế hoạch và viết lại” cuối tệp; các lượt trước là lịch sử. Mỗi phần được lưu một commit, không push.
- Các mục ngay dưới đây là lịch sử của bản cũ; số lượng và trạng thái cũ không mô tả bản hoàn tất.

## Bản cũ trước khi triển khai lại bảy phần

- 35 trang tuyến chính, 4 trang bài tập dọc; 4 SVG cục bộ; không dùng tài sản raster.
- Tác tử chỉnh sửa đã hợp nhất kiểm định storyboard và bốn báo cáo độc lập. Mọi mục `chặn bàn giao` và `nghiêm trọng` trong các báo cáo đã có sửa tương ứng; cần tác tử độc lập tái rà phần toán học và trình tự đã đổi.
- Không sửa `index.html`, CSS dùng chung, không commit hoặc push.

## Bốn báo cáo độc lập — đầu vào cho vòng chỉnh sửa

### Góc nhìn sinh viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| nghiêm trọng | B06–B07, C01–C05 cũ | Nghiệm xuất hiện trước khi người học có phương trình và ví dụ sao lưu. | Người học phải chấp nhận véc-tơ nghiệm chưa có cách sinh. | Đưa một backup Student trước Bellman; chuyển cả hai nghiệm sau công thức. | Đã sửa tại C00–C05. |
| nghiêm trọng | D03–D06 cũ | Cụm $P^\pi,r^\pi,v_\pi,q_\pi$ dồn công thức, thiếu phép tính trung gian. | Không có hàng $P^\pi,r^\pi$ hoặc giá trị $q_\pi$ cụ thể. | Thêm ví dụ trước hình thức và cầu nối giữa các giá trị. | Đã sửa tại D03–D08. |
| trung bình | toàn bài | 38 trang chính làm giảm thời gian suy luận Bellman và MDP. | Các trang B05–B08, C05 lặp đồ thị hoặc nghiệm. | Gộp trang lặp, giữ khoảng 34–35 trang. | Còn 35 trang; tăng thời lượng Bellman và MDP. |

### Chuyên gia Học tăng cường

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| chặn bàn giao | A02, D01 cũ | Hai SVG Student không khớp động lực nguồn. | MRP thiếu hoặc gán sai cạnh; MDP bỏ nút ngẫu nhiên Pub và một số cạnh Sleep. | Vẽ lại đúng topology và xác suất nguồn. | Đã vẽ lại `student-mrp.svg`, `student-mdp.svg`. |
| chặn bàn giao | D08–D09 cũ | Racing Car không biểu diễn đủ sáu kết quả theo $(s,a)$. | Nhãn đồ thị không cho truy ra đầy đủ hạt nhân và thưởng. | Ghi rõ từng kết quả, xác suất, thưởng. | Đã vẽ lại `racing-car.svg`; D09 chỉ đọc mô hình. |
| nghiêm trọng | D01 cũ | Student MRP và Student MDP bị trình bày như cùng một đặc tả. | MRP có Pass, Pub; MDP dùng Pub làm hành động và không có Pass. | Nêu rõ đây là hai đặc tả khác nhau. | Đã sửa D01 và ghi trong note-for-author. |
| trung bình | P02, D11–D13 cũ | Thiếu định vị bài biết mô hình và quan hệ với các bài sau. | Nối sang Bài 04 còn chung chung. | Nêu quy hoạch động khi biết mô hình; phi mô hình về sau. | Đã sửa P02, D11, D13. |

### Độ chính xác toán học và thuật toán

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| nghiêm trọng | C04 cũ | Điều kiện $\gamma=1$ chỉ nói đặt biên, chưa đủ để bảo đảm nghiệm hữu hạn. | Trạng thái kết thúc không tự bảo đảm thời gian kết thúc kỳ vọng hữu hạn. | Nêu $Q$ quá độ, $\rho(Q)<1$ và điều kiện đủ về thời gian kết thúc, thưởng bị chặn. | Đã sửa C04, C06 và notes. |
| nghiêm trọng | D00–D04 cũ | Miền thưởng, quy tắc tổng/tích phân và tính dừng của chính sách chưa rõ. | Công thức dùng tổng nhưng không nêu miền rời rạc; $\pi$ có thể bị hiểu phụ thuộc $t$. | Nêu miền hữu hạn/rời rạc, thay tổng bằng tích phân khi liên tục, chính sách Markov dừng. | Đã sửa D00, D02, D04. |
| nghiêm trọng | D04–D06 cũ | Thiếu quan hệ $v_\pi=\sum_a\pi q_\pi$ và ví dụ số cho $q_\pi$. | Tự kiểm yêu cầu phân biệt nhưng không có bước tính. | Thêm quan hệ trước kiểm tra và tính một cặp $q_\pi$. | Đã sửa D05–D06. |
| trung bình | A05 cũ | Quy ước véc-tơ phân phối không nhất quán giữa mặt slide và notes. | Dùng véc-tơ hàng rồi nói thêm véc-tơ cột. | Chọn một quy ước duy nhất. | Dùng véc-tơ cột tại A05 và outline. |

### Phản biện học thuật và giảng dạy Học tăng cường–lập kế hoạch

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| nghiêm trọng | B06–C05 cũ | Công thức và nghiệm đúng riêng lẻ nhưng đặt sai trình tự sư phạm. | Nghiệm Bellman có trước định nghĩa Bellman; C05 lặp lại hai nghiệm. | Ví dụ sao lưu → phân rã → Bellman → dạng ma trận → điều kiện → nghiệm. | Đã sắp lại C00–C05; bỏ trang lặp. |
| nghiêm trọng | D03–D06 cũ | MRP cảm sinh chưa làm cầu nối từ Bellman MRP sang đánh giá chính sách. | Hai công thức $P^\pi,r^\pi$ đứng riêng, không dẫn tới $v_\pi$. | Tạo một hàng cụ thể rồi thêm $v_\pi=r^\pi+\gamma P^\pi v_\pi$. | Đã sửa D03–D04. |
| trung bình | D09–D10 cũ | Trang Racing Car quá tải, trang kế tiếp chủ yếu cảnh báo thay vì cho người học áp dụng. | Hệ phương trình, nghiệm và điều kiện hữu hạn dồn một trang. | D09 chỉ đọc mô hình; D10 thành câu hỏi lập hệ và kiểm hữu hạn. | Đã sửa D09–D10. |
| trung bình | D12 cũ | Tự kiểm chưa phủ đủ $v_\pi$, $q_\pi$ và Bellman kỳ vọng. | Chỉ yêu cầu biến MDP thành MRP. | Thêm quan hệ, điều kiện hóa và công thức Bellman. | Đã sửa D12. |

## Sai khác và sửa nguồn

| Mức độ | Trang nguồn | Vấn đề / quyết định | Lý do |
|---|---:|---|---|
| chặn bàn giao | 31,33 | Vẽ lại toàn bộ Student MRP theo đúng $P$. | Bản nháp có cạnh sai; SVG mới biểu diễn đầy đủ 13 cạnh kể cả Sleep tự lặp. |
| chặn bàn giao | 50 | Khôi phục topology Student MDP và nút ngẫu nhiên Pub. | Bản nháp bỏ nút ngẫu nhiên và làm sai quan hệ C2/C3 với Sleep. |
| chặn bàn giao | 51 | Warm–Fast nhận $-10$, tới Overheated rồi kết thúc. | Nguồn đồng thời gắn Fast với $+2$ và Overheated với $-10$; chọn một thưởng chuyển tiếp nhất quán để giải ví dụ. |
| nghiêm trọng | 36 | Không gọi $\gamma$ nhỏ là hành động tham lam. | $G_t$ không tự chọn hành động. |
| nghiêm trọng | 39 | Giá trị MRP do $P,r,\gamma$ quyết định. | MRP không có hành động. |
| nghiêm trọng | 47–48 | Bỏ phát biểu ánh xạ co chưa được định nghĩa; bổ sung điều kiện $\gamma=1$. | Tránh dùng định lý như khẩu quyết và tránh suy ra nghịch đảo toàn cục. |
| nghiêm trọng | 49,56–57 | Dùng hạt nhân chung $p(s',r\mid s,a)$. | Giữ điều kiện hóa và phần thưởng nhất quán. |
| trung bình | 58 | Chuyển nguồn đọc thiếu thư mục sang `note-for-author.md`. | Không đưa chỉ dẫn chưa kiểm chứng lên slide. |

## Quyết định không áp dụng

- Không thêm Bellman tối ưu, lặp giá trị, lặp chính sách hoặc thuật toán phi mô hình. Các nội dung này vượt phạm vi trang 28–58 và được nối sang Bài 04 hoặc các bài sau.
- Không thêm chứng minh phổ bán kính hoặc định lý nghịch đảo. Bản trình chiếu chỉ nêu điều kiện cần dùng; phần chứng minh không có trong nguồn và không phù hợp thời lượng.
- Không tạo code demo vì nguồn không có nội dung mã tương ứng.

## Kiểm tra toán học sau chỉnh sửa

- Student MRP dùng thứ tự C1, C2, C3, Pass, Pub, Facebook, Sleep; mọi hàng $P$ tổng bằng 1.
- Hai phần thưởng tích lũy với $\gamma=1/2$ là $-9/4$ và $-25/8$.
- $\gamma=0{,}9$: $(-5{,}012729,0{,}942655,4{,}087021,10,1{,}908392,-7{,}637608,0)$.
- $\gamma=1$, $v(\text{Sleep})=0$: $(-1016/81,118/81,350/81,10,65/81,-1826/81,0)$.
- Student MDP, chính sách đều, thứ tự Facebook, C1, C2, C3, Sleep: $(-30/13,-17/13,35/13,96/13,0)$.
- Tại C1: $q_\pi(\text{C1,Facebook})=-43/13$, $q_\pi(\text{C1,Study})=9/13$; trung bình là $v_\pi(\text{C1})=-17/13$.
- Racing Car dưới chính sách đều: thế $v(C)=0$, $v(W)=-6$ thỏa hai phương trình ở D10.

## Tự kiểm `no-ai-slop/eval.md`

- Câu trực tiếp; không dùng câu hỏi tu từ, khẩu hiệu, lời quảng bá hoặc kết luận lặp.
- Thuật ngữ trạng thái, chuyển tiếp, phần thưởng, phần thưởng tích lũy, giá trị, chính sách và hạt nhân nhất quán.
- Tiêu đề gọi đúng khái niệm; mã trang, phân tuyến và thời lượng không xuất hiện trên mặt trang chiếu hoặc notes.
- Mọi câu mời tương tác trên mặt trang chiếu dùng nhãn “Câu hỏi:”.

## Rà mạch theo Quill

- Chuỗi Markov → MRP → $G_t$ → $v$ → sao lưu số → Bellman → điều kiện giải → MDP → $P^\pi,r^\pi$ → $v_\pi,q_\pi$ → Bellman kỳ vọng.
- Mỗi hình thức hóa mới có ví dụ, trực giác hoặc tiên quyết ngay trước; không còn nghiệm trước định nghĩa.
- Đã rà hai trang lân cận mỗi phía sau khi gộp B06/B07/C05 cũ và sắp lại D03–D10.
- Không tạo `quill.json`; đây không phải dự án sách.

## Giới hạn và bước tiếp theo

- Cần tác tử độc lập tái rà chính xác toán học và trình tự sau các thay đổi đáng kể.
- Cần điều phối viên rà trực quan bằng Codex Slides và RevealJS ở khung 16:9 và màn hình hẹp.

## Kiểm tĩnh của tác tử chỉnh sửa

- HTML có 39 `data-slide-id` duy nhất: 35 trang chính và 4 trang dọc; cả 39 trang có ghi chú diễn giả và nằm ở độ sâu section đúng mẫu.
- Mọi ID có mục tương ứng trong storyboard; không có mã nội bộ xuất hiện trong nội dung hoặc ghi chú diễn giả.
- 14 đường dẫn CSS, script và hình đều là đường dẫn cục bộ tồn tại; không có tham chiếu raster hoặc URL cốt lõi bên ngoài.
- Bốn SVG phân tích XML được, có `role="img"`, `title`, `desc`; cỡ chữ nhỏ nhất trong SVG là 30 px. Đã kết xuất thử ba đồ thị chính sang PNG tạm để kiểm nhãn và topology; PNG không được đưa vào kho.
- KaTeX phân tích 136 công thức mà không có lỗi; có cảnh báo phông cho chữ tiếng Việt bên trong `\text{...}`, không làm hỏng công thức.
- `git diff --check` không phát hiện lỗi khoảng trắng.

## Sửa sau tái rà độc lập

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Sửa đã áp dụng |
|---|---|---|---|---|
| chặn bàn giao | D09–D10 | Hai cạnh có nhãn Fast→Cool và Slow→Warm không phải self-loop đúng nút. | SVG cũ vẽ hai đường cong sang nút khác dù nhãn mô tả tự lặp. | Vẽ lại hai self-loop; giữ Cool–Fast→Warm, Warm–Slow→Cool và Warm–Fast→Overheated. Sáu kết quả hiện khớp topology, xác suất, thưởng và hai phương trình D10. |
| nghiêm trọng | A00–A02, B00–B01, D00–D01 | Ba cụm trọng tâm đặt hình thức trước ví dụ. | Định nghĩa chuỗi Markov, MRP và MDP xuất hiện trước hình Student tương ứng. | Sắp lại A02→A00→A01, B01→B00 và D01→D00; rà hai trang lân cận và cập nhật storyboard. |
| trung bình | D13, X03, X04, X07, X08 | Notes chứa chỉ dẫn phân bổ hoặc phân tuyến cho người soạn. | Có các cụm “ưu tiên chữa”, “tự luyện” và mô tả nơi lưu phân bổ. | Xóa khỏi notes; giữ talk track và đáp án. Phân bổ chỉ còn trong `note-for-author.md` và planning. |
| trung bình | D06 | Nguồn của hai giá trị tiếp tục được gọi mơ hồ là “đã kiểm”. | Người học không biết $-30/13$ và $35/13$ đến từ đâu. | Nêu trực tiếp $v_\pi(\text{Facebook})$, $v_\pi(\text{C2})$ là dữ kiện đã giải từ Student MDP; notes dẫn trang nguồn 54–55. |
| nhẹ | P02 | Quan hệ ba lớp chưa diễn đạt rõ tính kế thừa thông tin. | Cụm “giữ cấu phần trước” có thể bị hiểu là giữ nguyên tham số hóa. | Đổi thành “kế thừa thông tin của lớp trước và bổ sung phần thưởng hoặc hành động”. |

Sau các sửa trên, số trang và phân bổ tuyến chính giữ nguyên: 35 trang, 120 phút. Không đổi nghiệm số hoặc phạm vi thuật toán.

## Tái rà cuối

- Tác tử toán học–thuật toán xác nhận `racing-car.svg` có đúng hai vòng tự lặp và đủ sáu kết quả; các phương trình D03–D10 vẫn đúng sau khi sắp lại. Không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng`.
- Tác tử học thuật–giảng dạy xác nhận ba cụm đã theo thứ tự ví dụ → hình thức, storyboard và hai trang lân cận đã đồng bộ, ghi chú diễn giả không còn chỉ dẫn nội bộ, và tổng tuyến chính vẫn là 120 phút. Không còn lỗi `chặn bàn giao` hoặc `nghiêm trọng`.

## Kiểm định cuối của điều phối viên

- `python3 -m reloadserver 8765` đang phục vụ kho tại cổng 8765; trang bài giảng và trang chỉ mục trả HTTP 200.
- HTML có 39 mã trang duy nhất, 39 ghi chú diễn giả và đúng cấu trúc section lồng; mọi mã đều có mục trong storyboard.
- KaTeX dựng được 29 công thức khối và 107 công thức nội dòng, không có lỗi phân tích.
- Bốn SVG hợp lệ về XML, có `role="img"`, `title`, `desc`; cỡ chữ nhỏ nhất là 30 px. Không có tham chiếu ảnh raster hoặc tài nguyên cốt lõi qua mạng.
- Năm tệp HTML/planning đã được tải vào Design Files của dự án Codex Slides `20260824143212-chuy-n-lecture-3-quy-tr-nh-quy-t-nh-mark-w2vu` và đối chiếu trùng từng byte với tệp trong kho.
- Codex Browser không khả dụng trong phiên này. Vì vậy chưa thể xác nhận trực quan từng trang ở khung 1280 × 720, màn hình hẹp, chồng lấn, tràn chữ hoặc thao tác bàn phím trong Codex Slides. Các kiểm tra RevealJS cục bộ và kiểm tra tĩnh vẫn được thực hiện đầy đủ; không tuyên bố đã rà trực quan bằng Codex Slides.

## Hậu kiểm toàn học phần

- Đổi `\text{với mọi }i` thành `\forall i` tại `A01`. Hai biểu thức tương đương; ký hiệu chuẩn loại cảnh báo thiếu metric ký tự tiếng Việt bên trong `\text{...}` của KaTeX và không đổi nội dung toán học.

## Vòng chỉnh sửa 2026-08-30

### Bằng chứng runtime của các lượt hoàn tất

Mọi lượt hoàn tất dưới đây có `requested_model=z-ai/glm-5.3-flash`, `observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`:

| Vai | Task profile | Ghi chú lượt lỗi |
|---|---|---|
| planner | plan | — |
| source reader | source | — |
| storyboard reviewer | storyboard | Lượt đầu chạm giới hạn tool-call; lượt hoàn tất dùng `max_rounds=14`. |
| reviewer 1 | góc nhìn sinh viên | — |
| reviewer 2 | chuyên gia Học tăng cường | — |
| reviewer 3 | toán học và thuật toán | — |
| reviewer 4 | phản biện học thuật và giảng dạy | Hai lượt chưa hoàn tất vì giới hạn đầu ra; lượt hoàn tất dùng `max_tokens=16000`. |
| reviewer 5 | kết nối và mạch viết | — |

Các lượt lỗi do giới hạn không được tính là báo cáo độc lập.

### Sáu báo cáo rà soát — vòng 2026-08-30

#### Kiểm định storyboard

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| trung bình | toàn bài | Storyboard mô tả 7 mạch nhưng HTML chỉ có 5 `<section>` ngoài. | Đếm section ngoài trong HTML là 5; storyboard liệt kê 7 mạch. | Tách thành 7 section ngoài. | Đã tách: P; A; B; C; D01–D08; D09–D10; D11–D13 cùng nhánh X. Không đổi mã hay thứ tự trang. |
| nhẹ | B02 | Lý do bỏ hình trang nguồn 37 chưa được ghi. | Outline và storyboard không nêu hình suy giảm mũ. | Ghi lý do bỏ hình. | Đã ghi ở outline, storyboard và notes B02: công thức và ba trường hợp gamma phủ đủ nội dung. |
| nhẹ | A02 | Caption nhắc sớm thưởng và giá trị. | Caption cũ: “Đồ thị, ma trận, thưởng và giá trị dùng cùng thứ tự trạng thái.” | Sửa caption chỉ nói đồ thị và ma trận. | Đã sửa caption A02. |
| nhẹ | D06 | Dữ kiện chưa có cách truy nguyên. | Hai giá trị $-30/13$, $35/13$ xuất hiện không rõ nguồn. | Sửa notes/storyboard chỉ nguồn và cách kiểm. | Đã sửa: notes D06 dẫn trang 54–55, véc-tơ nghiệm đầy đủ và một phương trình Bellman kiểm tại C1. |

#### Góc nhìn sinh viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| trung bình | C05 | Cỡ hiệu dụng khoảng 0,67em do style lồng `.82em`; số quá dài. | `font-size:.82em` nhân với `.82em` toàn bài. | Bỏ style lồng, rút số trên mặt trang. | Đã bỏ hai `style="font-size:.82em"`; rút nghiệm gamma 0,9 còn 3 chữ số thập phân, số đầy đủ chuyển vào notes. |
| trung bình | D06 | Dữ kiện chưa có cách tái lập. | Người học không sinh được $-30/13$, $35/13$. | Nêu nguồn, nghiệm đầy đủ trong notes và một phép kiểm. | Đã sửa D06 như trên. |
| trung bình | C04 | `$Q$`, `$\rho(Q)$` chưa được định nghĩa. | Ký hiệu xuất hiện lần đầu không có giải thích. | Bổ sung định nghĩa. | Đã bổ sung trong notes C04: $Q$ là ma trận chuyển giới hạn, $\rho$ là bán kính phổ. |
| trung bình | B03, D06, D10 | Đổi $\gamma$ giữa các ví dụ dễ nhầm. | B03 dùng $\gamma=1/2$; D06, D10 dùng $\gamma=1$. | Thêm tín hiệu trong notes nếu không làm mặt trang nặng. | Đã áp dụng: mỗi trang đã nêu giá trị $\gamma$ trên mặt trang; notes B03 nhắc đây là phần thưởng tích lũy từng quỹ đạo, notes D06 và D10 nêu rõ $\gamma=1$. |
| nhẹ | D11 | Bảng nhỏ trên màn hình hẹp. | Bảng ba cột với công thức. | Chờ kiểm render, sửa cục bộ nếu cần. | Chưa sửa; chờ điều phối viên kiểm render hẹp theo quyết định 13 của brief. |
| nhẹ | toàn bài | Viewport và lưới theo template. | Không đổi viewport hay CSS dùng chung. | Kiểm bằng trình duyệt trước khi quyết định. | Không áp dụng ở lượt writer; điều phối viên kiểm tra render hẹp thực tế. |
| nhẹ | D09 | Nhãn Racing Car sát mép. | Nhãn “Slow: p=1; r=+1” và “Fast: p=1; r=−10” gần mép viewBox. | Sửa SVG. | Đã dịch hai nhãn vào trong (`x` 130→185 và 780→770), không đổi sáu kết quả. |

#### Chuyên gia Học tăng cường

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| nghiêm trọng | A00 | Thiếu phát biểu giả thiết Markov từ nguồn trang 29. | Trang chỉ định nghĩa bộ $\langle\mathcal S,P\rangle$. | Bổ sung phát biểu trên mặt trang. | Đã bổ sung box tính Markov tại A00, dẫn trang 29. |
| trung bình | D06 | Dữ kiện xuất hiện đột ngột. | Không có cầu nối trước hai giá trị. | Xử lý như báo cáo sinh viên. | Đã xử lý: nêu nguồn, chính sách đều ở mọi trạng thái hai hành động, $\gamma=1$, và phép kiểm. |
| trung bình | C04 | Thiếu định nghĩa ký hiệu. | Như báo cáo sinh viên. | Bổ sung. | Đã bổ sung. |
| nhẹ | B02 | Thiếu ý chiết khấu ưu tiên thưởng sớm. | Chỉ nói trọng số giảm. | Bổ sung. | Đã bổ sung trên mặt trang B02 cùng điều kiện hữu hạn khi $\gamma<1$ dưới thưởng bị chặn. |
| nhẹ | student-mdp.svg | `desc` thiếu hành động Quit và tự lặp Facebook. | `desc` cũ không nêu hai hành động từ C1. | Bổ sung. | Đã bổ sung `desc`: Facebook tự lặp thưởng âm một, Quit trở về C1 thưởng không. |

#### Độ chính xác toán học và thuật toán

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| trung bình | D06 | Cách gọi dữ kiện chưa truy nguyên được. | “Dữ kiện đã giải” mơ hồ. | Sửa cách gọi thành dữ kiện nguồn và chỉ cách kiểm; không đổi số. | Đã sửa; nghiệm nguồn trang 54 exact $(-30,-17,35,96,0)/13$ theo thứ tự Facebook, C1, C2, C3, Sleep được giữ nguyên. |
| nhẹ | D09 | Quy ước Warm–Fast quyết định nghiệm nhưng nằm trong notes. | Nghiệm D10 phụ thuộc việc chọn $-10$. | Đưa quy ước lên mặt trang. | Đã đưa box quy ước lên D09 và nhắc lại trong notes D10. |
| nhẹ | C04 | Lý do khả nghịch chưa chặt. | “Nghịch đảo tồn tại với $P$ hữu hạn” không đủ. | Sửa bằng bán kính phổ. | Đã sửa: $\rho(\gamma P)\le\gamma<1$ trên mặt trang; giữ điều kiện đủ thực hành trong notes. |
| nhẹ | student-mdp.svg | `desc` thiếu. | Như báo cáo chuyên gia RL. | Bổ sung. | Đã bổ sung. |

#### Phản biện học thuật và giảng dạy

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| nghiêm trọng | D06 | Thiếu cầu nối dữ kiện. | Hai giá trị tiếp tục xuất hiện không có nguồn và cách kiểm. | Xử lý bằng nguồn + nghiệm đầy đủ + một phương trình kiểm, không thêm trang. | Đã xử lý đúng phương án; không thêm trang. |
| trung bình | D09, D10 | Quy ước thưởng nằm sai chỗ. | Quy ước quyết định nghiệm chỉ có trong notes D09. | Đưa lên slide D09 và notes D10. | Đã thực hiện. |
| trung bình | C04 | Ký hiệu chưa định nghĩa. | Như hai báo cáo trước. | Bổ sung. | Đã bổ sung. |
| trung bình | C05 | Chưa nêu biên trên mặt trang. | Nghiệm gamma 1 cần biên $v(\text{Sleep})=0$. | Bổ sung. | Đã nêu “$v(\text{Sleep})=0$ ở cả hai trường hợp” trên mặt trang C05. |
| trung bình | A05 | Dùng $\mu_t$ trước định nghĩa. | Câu hỏi dùng $\mu_t$ chưa giải thích. | Bổ sung định nghĩa trước câu hỏi. | Đã bổ sung: $\mu_t$ là phân phối trạng thái dạng véc-tơ cột, phần tử thứ $i$ là $\Pr(S_t=s_i)$. |
| trung bình | C06→D01 | Thiếu vấn đề cần hành động. | C06 kết thúc MRP; D01 vào MDP không nêu giới hạn của MRP. | Bổ sung D01. | Đã bổ sung câu mở D01: MRP không biểu diễn lựa chọn hành động. |

#### Kết nối và mạch viết

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa | Xử lý |
|---|---|---|---|---|---|
| trung bình | toàn bài | 7 mạch storyboard không khớp 5 section HTML. | Đếm section ngoài. | Tách 7 section. | Đã tách; vai trò này cần tái rà các trang bị ảnh hưởng, hai trang lân cận mỗi phía và mọi ranh giới phần. |
| trung bình | D06 | Bước nhảy dữ kiện. | Như các báo cáo trước. | Xử lý. | Đã xử lý. |
| nhẹ | D09–D10 | Thiếu tín hiệu đây là mạch ứng dụng mới. | Không có câu nối từ D08 sang D09. | Thêm câu nối notes/storyboard. | Đã thêm câu nối trong notes D09 và storyboard. |
| nhẹ | D12 | Chưa thu hồi đủ mục tiêu. | Tự kiểm thiếu kiểm ma trận và MRP cảm sinh. | Bổ sung. | Đã bổ sung hai mục 5–6 vào D12 bằng lưới hai cột, giữ trang đọc được. |

### Quyết định của điều phối viên — áp dụng

1. Tách 7 section ngoài: đã thực hiện, giữ 39 mã trang và thứ tự.
2. Phát biểu Markov ở A00: đã bổ sung; giữ A02 trước A00.
3. Caption A02: đã sửa.
4. Định nghĩa $\mu_t$ ở A05: đã bổ sung trước câu hỏi.
5. B02: đã bổ sung ý ưu tiên thưởng sớm và điều kiện hữu hạn; lý do bỏ hình trang 37 đã ghi ở outline, storyboard, notes.
6. C04: đã định nghĩa $Q$, $\rho$; sửa lý do khả nghịch thành $\rho(\gamma P)\le\gamma<1$; điều kiện đủ thực hành giữ trong notes.
7. C05: đã bỏ cỡ chữ lồng, rút 3 chữ số thập phân, nêu $v(\text{Sleep})=0$ và giải hệ con khi $\gamma=1$.
8. D01: đã bổ sung vấn đề lựa chọn hành động; `desc` student-mdp.svg đã bổ sung tự lặp Facebook và Quit.
9. D06: không thêm trang; đã sửa thành dữ kiện nguồn trang 54, chính sách đều mọi trạng thái hai hành động, $\gamma=1$; véc-tơ nghiệm đầy đủ và phép kiểm Bellman trong notes. Storyboard ghi bước giải hệ đầy đủ được lược nhưng dữ kiện truy nguyên và kiểm được.
10. D09: quy ước thưởng đã lên mặt trang; notes D10 nhắc lại; nhãn SVG đã dịch khỏi mép, không đổi sáu kết quả.
11. D12: đã bổ sung kiểm ma trận/hấp thụ và MRP cảm sinh bằng lưới hai cột.
12. Không thêm nhãn “Tự luyện” lên X07; phân bổ chỉ giữ trong planning. Notes X07 chỉ chứa gợi ý lời giải và nguồn.
13. Không đổi viewport hay CSS dùng chung ở lượt writer.
14. Đã bỏ script `plugin/markdown/markdown.js` và `RevealMarkdown` khỏi danh sách tiện ích.
15. Giữ toàn bộ phép tính hiện có, gồm nghiệm nguồn trang 54 exact $(-30,-17,35,96,0)/13$.

### Đề xuất không áp dụng

- Không thêm nhãn “Tự luyện” hiển thị trên X07: AGENTS cấm hiển thị nhãn phân tuyến trên slide hoặc notes.
- Không đổi viewport, `lecture-style.css` hay template: theo quyết định 13 của brief; điều phối viên kiểm render hẹp rồi quyết định.
- Không sửa bảng D11 cho màn hình hẹp ở lượt này: chờ kết quả kiểm render thực tế.

### Nhu cầu tái rà sau sửa

- Vai kết nối và mạch viết cần rà lại các trang bị ảnh hưởng, hai trang lân cận mỗi phía và mọi ranh giới phần sau khi tách 7 section ngoài: ranh giới C→D01, D08→D09, D10→D11.
- Vai toán học–thuật toán cần tái rà C04, C05, D06 vì nội dung toán học hiển thị đã đổi đáng kể (bán kính phổ, rút số, phép kiểm mới).
- Điều phối viên cần kiểm render hẹp cho D11 và toàn trang ở khung 1280 × 720 trước khi quyết định sửa cục bộ tiếp theo.

### Sửa từ kiểm định hiển thị của điều phối viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Sửa đã áp dụng |
|---|---|---|---|---|
| nghiêm trọng | C05 | Véc-tơ phân số của nghiệm $\gamma=1$ bị cắt trong thẻ bên phải. | Ảnh chụp Chromium ở cả 1280 × 720 và 800 × 600 cho thấy phần cuối véc-tơ nằm ngoài vùng nhìn thấy của thẻ; phép kiểm overflow theo phần tử con không bắt được tràn nội bộ này. | Mặt trang hiển thị cả hai nghiệm với ba chữ số thập phân; véc-tơ $\gamma=1$ ngắt thành hai dòng, còn nghiệm phân số chính xác chuyển vào notes. Không đổi giá trị toán học. Yêu cầu render và tái rà toán lại C05. |

Nguyên nhân CSS là cột `1fr` nhận chiều rộng tối thiểu từ công thức dài và đẩy cột kế tiếp ra khỏi khung. Sửa cục bộ `.grid2` của riêng bài thành `repeat(2,minmax(0,1fr))`; không sửa `lecture-style.css` dùng chung.

### Tái rà toán học và mạch viết sau sửa

Các lượt hoàn tất dưới đây đều có `requested_model=z-ai/glm-5.3-flash`, `observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`.

- Lượt toán đầu nêu lỗi nghiêm trọng D06 vì bỏ sót nhánh Study $+10$ tại C3. Điều phối viên bác bỏ bằng phép thế đầy đủ; lượt xác nhận độc lập thứ hai kiểm cả bốn phương trình Bellman và kết luận véc-tơ $(-30,-17,35,96,0)/13$ đúng. Cụ thể tại C3: $96/13=\tfrac12(10)+\tfrac12(1+49/13)$.
- Lượt mạch viết xác nhận đúng 7 section ngoài; các ranh giới C06→D01, D08→D09, D10→D11 và việc D12–D13 thu hồi mục tiêu đều đạt.
- Báo cáo mạch nêu D10 sai do giả định Warm–Fast còn một nhánh tiếp diễn xác suất 0,5. Đối chiếu nguồn trang 51 và `racing-car.svg` cho thấy Warm–Fast có đúng một kết quả xác suất 1 đi Overheated; Warm–Slow mới có hai kết quả xác suất 0,5. Vì vậy giữ $v(W)=-4{,}5+0{,}25v(C)+0{,}25v(W)$ và nghiệm $(0,-6)$.
- Báo cáo mạch phát hiện đúng notes D01 gán Facebook/Quit cho C1. Đã sửa: C1 có Facebook/Study; trạng thái Facebook có Facebook/Quit. Đồng bộ `student-mdp.svg` và làm rõ D06 là chính sách đều trên các hành động khả dụng tại mỗi trạng thái.

Các lượt không hoàn tất không được tính: ba lượt sandbox lỗi vận chuyển API; một lượt nạp nhật ký quá dài bị hủy; một lượt phạm vi hẹp bị cắt ở 7.000 token. Tiến độ JSONL cho phép điều phối viên phát hiện và điều chỉnh phạm vi, `max_tokens` và quyền mạng trước khi chạy lại.

### Kiểm định cuối 2026-08-30

- `python3 -m reloadserver 8765` không chạy vì môi trường thiếu mô-đun `reloadserver`. Phương án thay thế dùng `python3 -m http.server 8765` trên webroot tạm chỉ chứa HTML Bài 03, CSS, 4 SVG và thư viện RevealJS/KaTeX cục bộ; `.env` không được sao chép hoặc phục vụ.
- Chromium headless duyệt đủ 39 trang ở 1280 × 720 và 800 × 600. Cả hai khung: 0 lỗi console, 0 request hỏng, 0 trang bị bộ đo tràn đánh dấu. Điều hướng bàn phím kiểm được P00 ↓ P01, ↑ P00, → A02.
- Kiểm ảnh trực tiếp phát hiện C05 bị cắt dù bộ đo tràn không báo. Sau khi làm tròn mặt trang, ngắt hai véc-tơ thành hai dòng và đổi lưới cục bộ thành `repeat(2,minmax(0,1fr))`, ảnh cuối ở cả hai khung không còn cắt hoặc chồng lấn. Nghiệm đầy đủ và phân số chính xác giữ trong notes.
- Kiểm tĩnh cuối: 7 section ngoài; 39 `data-slide-id` duy nhất; 39 notes; mọi ID có trong storyboard; 4 SVG hợp lệ XML, có `role="img"`, `title`, `desc`; không ảnh raster, URL cốt lõi ngoài, tài nguyên hỏng hoặc `RevealMarkdown`; `git diff --check` sạch. `index.html` có đúng liên kết tới bài giảng.
- Tự kiểm theo `no-ai-slop/eval.md`: nội dung hiển thị và notes không có câu hỏi tu từ, lời ca tụng/quảng bá, lời dẫn rỗng, kết luận lặp hoặc nhãn phân tuyến. Rà theo Quill xác nhận 7 mạch có điểm vào–ra, thứ tự ví dụ → hình thức và kết luận thu hồi mục tiêu; không tạo `quill.json`.
- Codex Slides: `get_project` xác nhận dự án `20260824143212-chuy-n-lecture-3-quy-tr-nh-quy-t-nh-mark-w2vu` vẫn ở trạng thái `draft`, checkpoint `clarify`, 0 slide. Bốn Design Files HTML/outline/storyboard/review-log đã được ghi lại và đọc lại khớp chính xác với tệp trong kho tại thời điểm đồng bộ. Codex in-editor Browser không khả dụng trong phiên, nên không tuyên bố đã kiểm trực quan bằng Codex Slides; kiểm trực quan RevealJS cục bộ bằng Chromium là bằng chứng hiển thị cuối.

## Giai đoạn I — lecture note, 2026-09-03

### Phạm vi và bằng chứng runtime

- Tệp nguồn chính: `lecture2-3-MDPswithKeyConcepts.pptx`, trang 28–58; bài tập: `hw02.pdf`, Bài 3, 4, 7, 8. Bài 9 chuyển sang Bài 04.
- Writer bản đầu: `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`, profile `write`, `max_rounds=12`, timeout 600 giây, 28.000 token; hoàn tất ở vòng 3.
- Hai reviewer sinh viên và mạch viết: `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`.
- Ba reviewer chuyên gia Học tăng cường, toán học–thuật toán và học thuật–giảng dạy: `requested_model=observed_model=deepseek/deepseek-v3.2`, `provider=OpenRouter`.
- Reviewer toán hợp lệ đọc toàn bộ note trong một tool call, profile `review`, `max_rounds=4`, timeout 600 giây, 12.000 token; hoàn tất ở vòng 2. Các lượt nhiều tệp chạm giới hạn 5, 8, 12 vòng hoặc timeout 300 giây không được tính là báo cáo.
- Writer vá cục bộ và bổ sung bản đồ chủ đề đều dùng đúng `z-ai/glm-5.3-flash`/OpenRouter; các lượt hoàn tất dùng 4–5 vòng. Liên kết `.env` chỉ tồn tại trong lúc cầu nối nạp khóa, bị MCP chặn đọc và được gỡ ngay sau mỗi đợt.

### Năm báo cáo độc lập

| Vai | Mức độ | Vị trí | Vấn đề và bằng chứng | Đề xuất / quyết định |
|---|---|---|---|---|
| Góc nhìn sinh viên | nghiêm trọng | `lec-03-topic-01`, `lec-03-topic-03` | Hàng C3 và quỹ đạo không khớp đồ thị; quỹ đạo Facebook tính $G_0=-3{,}875$ trái véc-tơ thưởng. | Thêm toàn bộ $P$, sửa C3 sang Pass/Pub, sửa $G_0=-3{,}125$. Đã áp dụng. |
| Chuyên gia Học tăng cường | trung bình | `lec-03-topic-07`, `lec-03-topic-09`, deck D01–D10 | Báo cáo chủ yếu xác nhận note đã bổ sung các công thức bị ẩn trong ảnh nguồn: hạt nhân chung, MRP cảm sinh và Bellman kỳ vọng. | Giữ note; chuyển các đề xuất chỉ dành cho deck sang Giai đoạn II. Không tính là lỗi note. |
| Toán học–thuật toán | nghiêm trọng | `lec-03-topic-03`, `lec-03-topic-05` | Tính lại xác nhận $G_0=-3{,}125$; recheck phát hiện phép nhìn trước dùng hàng C2 nhưng ghi C3. | Sửa số và nhãn thành C2; recheck cuối xác nhận phép tính $0{,}88$ đúng và hết lỗi nghiêm trọng. |
| Học thuật–giảng dạy | trung bình | `lec-03-topic-07`, `lec-03-topic-11` | Ví dụ số $q_\pi$ thiếu cách truy nguyên; hạt nhân chung cần trực giác trước công thức. | Dùng dữ kiện phân số từ nguồn/deck và đặt Student MDP trước định nghĩa hạt nhân. Đã áp dụng. |
| Kết nối và mạch viết | chặn bàn giao | `lec-03-topic-03`, `lec-03-topic-05` | Số $G_0$ sai lan sang topic 04; ví dụ nhìn trước đặt sau công thức; bản đồ nguồn thiếu tín hiệu bốn nhóm. | Sửa số, đưa ví dụ trước Bellman, thêm bản đồ đủ `cốt lõi`, `cầu nối`, `bổ sung`, `đọc thêm`. Recheck toàn note xác nhận 13 mã khớp 13 marker và không còn lỗi bắt buộc. |

### Quyết định chỉnh sửa và sai khác có chủ ý

- Student MRP dùng đúng thứ tự C1, C2, C3, Pass, Pub, Facebook, Sleep và ma trận trong `student-mrp.svg`. Nghiệm $\gamma=0{,}9$ được tính lại thành $(-5{,}013,0{,}943,4{,}087,10,1{,}908,-7{,}638,0)$.
- Student MDP là đặc tả khác Student MRP. Tại C3, hành động Study đi tới Sleep và nhận $+10$; Pub nhận $+1$ rồi qua nút ngẫu nhiên. Không áp dụng đề xuất đổi C3–Study sang Pass vì trái `student-mdp.svg` và deck đã kiểm định.
- Dữ kiện chính sách đều, $\gamma=1$: $v_\pi(\text{Facebook})=-30/13$, $v_\pi(\text{C2})=35/13$, $q_\pi(\text{C1,Facebook})=-43/13$, $q_\pi(\text{C1,Study})=9/13$, $v_\pi(\text{C1})=-17/13$.
- Racing Car giữ sáu kết quả trong `racing-car.svg`; chuyển vào Overheated nhận $-10$ thay cho $+2$ và kết thúc. Dưới chính sách đều ở Cool: $P^\pi_{C,W}=0{,}25$, $P^\pi_{C,C}=0{,}75$, $r^\pi(C)=1{,}5$.
- Không thêm Bellman tối ưu, lặp giá trị, lặp chính sách, code demo hoặc ví dụ ngoài nguồn.
- Thẻ Bài 03 trên `index.html` có hai liên kết Bài giảng/Ghi chú. Đây là ngoại lệ có chủ ý thay quy tắc một liên kết duy nhất trong `AGENTS.md`, do `prompt_lecture_note_deck.md` yêu cầu trực tiếp.

### Recheck và biên tập

- Recheck toán toàn note xác nhận ma trận, hai $G_0$, nghiệm Student, điều kiện $\gamma=1$, Racing Car, $P^\pi/r^\pi$, các phân số $q_\pi/v_\pi$ và Bellman kỳ vọng. Recheck hẹp cuối xác nhận lỗi C2/C3 đã hết.
- Recheck mạch toàn note xác nhận đủ bốn nhóm, 13 mã trong bản đồ khớp 13 marker, trình tự chuỗi Markov → MRP → $G_t$ → $v$ → Bellman → MDP → chính sách → MRP cảm sinh → $v_\pi,q_\pi$ → Bellman kỳ vọng, và mở–kết nhất quán.
- Tự kiểm theo `no-ai-slop/eval.md`: bỏ lặp ý, nhịp “là hợp lý”, từ mang phán xét và thuật ngữ mơ hồ. Rà theo Quill giữ vai trò, kết nối vào–ra và thứ tự trực giác → hình thức; không tạo `quill.json`.

### Kiểm định công bố Giai đoạn I

- Lệnh bắt buộc `python3 -m reloadserver 8765` đã được thử và thất bại với `/usr/bin/python3: No module named reloadserver`.
- Phương án thay thế dùng `python3 -m http.server 8765 --bind 127.0.0.1` trên webroot tạm cô lập. Webroot chỉ chứa index, viewer, note/deck Bài 03, CSS, SVG và thư viện cục bộ cần thiết; không chứa `.env`, planning hoặc nguồn.
- Chromium headless chụp material-viewer ở 1280 × 720 và 800 × 600; note hiển thị đúng, bố cục hẹp chuyển thành một cột. Cảnh báo thiếu phông DejaVu của Chromium không làm mất chữ hoặc công thức.
- DOM sau render: tiêu đề đúng; layout hiển thị; trạng thái lỗi ẩn; 342 phần tử KaTeX; 0 `katex-error`; 26 khối `details`; marker `note-topic-id` không lộ; liên kết deck và Markdown đúng.
- `index.html` có đúng liên kết deck và viewer của Bài 03, không có liên kết planning. Viewer chặn cặp doc/deck lệch số bài và ẩn layout nội dung.
- Kiểm bàn phím qua Chrome DevTools Protocol: sáu lần Tab lần lượt đặt tiêu điểm vào liên kết bỏ qua điều hướng, danh mục học phần, bộ trang chiếu, Markdown gốc và hai liên kết mục lục đầu. Viewer dùng được không cần chuột.
- Playwright không chạy vì gói hiện có yêu cầu Node ≥20 còn môi trường là Node 18.19.1; kiểm Chromium trực tiếp và DevTools Protocol thay thế. Codex Slides/Browser vẫn không khả dụng, nên không tuyên bố đã rà bằng Codex Slides.

## Giai đoạn II — slide deck, 2026-09-03

### Kế hoạch, ánh xạ và runtime

- Reader lập kế hoạch trên gói bốn tệp cô lập: `requested_model=observed_model=deepseek/deepseek-v3.2`, `provider=OpenRouter`, profile `plan`, `max_rounds=8`, timeout 600 giây, 12.000 token. Điều phối viên sửa hai sai số trong báo cáo: deck có 39, không phải 40 mã; X03 ánh xạ cả topic01 và topic06.
- Outline và storyboard chứa ánh xạ nhiều–nhiều đủ 13 `note-topic-id` và 39 `data-slide-id`; P00–P01 tạo khung cho cả bài, P02 nối topic01, topic02, topic07 và topic13.
- Writer đồng bộ ban đầu: `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`, profile `write`, `max_rounds=10`, timeout 600 giây, 16.000 token. Writer chỉnh sửa sau review chạm `model exceeded the tool-call limit (12)` sau khi ghi bán phần; điều phối viên kiểm diff và chạy writer vá hai chuỗi với cùng model, `max_rounds=6`, timeout 300 giây, 6.000 token. Không đổi model.

### Năm báo cáo độc lập

| Vai | Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa / quyết định |
|---|---|---|---|---|---|
| Góc nhìn sinh viên | trung bình | B01 | Quy ước thưởng diễn đạt là “rời” trạng thái, trái $R_{t+1}=r(S_t)$. | B01 nói “Rời C1”; B00 và lecture note gắn thưởng với trạng thái hiện tại. | Đổi thành “Ở C1/Pass/Sleep”; notes dùng đúng quy ước. Đã áp dụng. |
| Góc nhìn sinh viên | trung bình | C04–C06 | Bán kính phổ trên mặt trang tạo tải nhận thức sớm. | C04 đặt cả $\rho(\gamma P)$ và $\rho(Q)$ trên hai thẻ. | Mặt trang giữ điều kiện thực hành; chứng minh phổ và $Q$ giữ trong notes. Đã áp dụng. |
| Chuyên gia Học tăng cường | trung bình | D06 | Báo cáo cho rằng thiếu giải thích $q_\pi$. | Bản được rà đã có notes: thưởng đầu cộng giá trị kế tiếp vì $\gamma=1$ và chuyển đầu tất định. | Không áp dụng; đề xuất đã được đáp ứng trước lượt rà. |
| Chuyên gia Học tăng cường | trung bình | D10 | Cần nêu điều kiện hữu hạn khi $\gamma=1$. | Notes đã nói chính sách kết thúc gần như chắc chắn và kỳ vọng thời gian hữu hạn. | Giữ điều kiện; bổ sung cách tạo hai hệ số và phản ví dụ chính sách Slow đầy đủ. |
| Toán học–thuật toán | nghiêm trọng | A05 | Báo cáo đầu cho rằng $\mu_{t+1}=P^{\mathsf T}\mu_t$ sai. | A00 định nghĩa $P_{ij}=\Pr(S_{t+1}=s_j\mid S_t=s_i)$ theo hàng; A05 định nghĩa $\mu_t$ là véc-tơ cột. | Bác đề xuất: với hai quy ước này, $P^{\mathsf T}\mu_t$ là đúng. Recheck DeepSeek xác nhận. |
| Toán học–thuật toán | trung bình | D10 | Hệ số $1{,}5$ và $-4{,}5$ chưa được khai triển. | Mặt trang chỉ có hệ Bellman. | Notes thêm $0{,}5\times1+0{,}5\times2$ và $0{,}5\times1+0{,}5\times(-10)$; nêu số hạng Overheated có giá trị tiếp tục 0. |
| Học thuật–giảng dạy | trung bình | C05 | Cần nói rõ biên và hệ con khi $\gamma=1$. | Notes hiện có $v(\text{Sleep})=0$, giải hệ con và nói $I-P$ toàn cục suy biến. | Không áp dụng thêm; đề xuất đã được đáp ứng. |
| Học thuật–giảng dạy | nhẹ | P01 | Mục tiêu “đúng điều kiện” chưa gọi tên hai trường hợp. | P01 chưa nêu $\gamma<1$ và $\gamma=1$. | Gọi rõ hai trường hợp; notes nhắc tiên quyết. Đã áp dụng. |
| Kết nối và mạch viết | trung bình | B01 | Cùng lỗi quy ước thưởng với vai sinh viên. | B01 trái B00 và note. | Đã sửa. |
| Kết nối và mạch viết | nhẹ | outline, X07–X08 | Ánh xạ nguồn chồng dải; nhánh bài tập có thể trông lặp chức năng. | C00 ghi nguồn 44–46; X07/X08 yêu cầu lại quan hệ đã học. | Chuyển C00 sang hàng 44–48; notes nêu yêu cầu tự suy diễn trước khi đối chiếu. |

Ba lượt DeepSeek đầu với `max_rounds=8` và lượt toán bốn tệp với `max_rounds=12` không được tính vì dừng ở `model exceeded the tool-call limit`. Báo cáo hợp lệ đều có `requested_model=observed_model=deepseek/deepseek-v3.2` hoặc `z-ai/glm-5.3-flash` đúng phân vai, `provider=OpenRouter`.

### Chỉnh sửa, đề xuất không áp dụng và tái rà

- B01, P01, P02, C04, D04, D10, X07–X08, bảng ánh xạ nguồn và câu điều kiện $\gamma=1$ trong lecture note đã được sửa tuần tự. Không đổi số trang, thứ tự, SVG, công thức hoặc số liệu cốt lõi.
- Giữ hai nghiệm C05 làm tròn ba chữ số trên mặt trang; notes giữ số đầy đủ và phân số chính xác. Không tăng số chữ số vì làm giảm khả năng đọc mà không tăng ý nghĩa sư phạm.
- Không thêm Bài tập 5–6 và không đánh lại số X03, X04, X07, X08: số bài truy nguyên trực tiếp `hw02.pdf`; Bài 9 đã chuyển sang Bài 04.
- Giữ B01 trước B00, A02 trước A00 và D03 trước D04: đây là chủ ý ví dụ trước định nghĩa, đã ghi trong storyboard.
- Recheck toán: `requested_model=observed_model=deepseek/deepseek-v3.2`, `provider=OpenRouter`, profile `recheck`, `max_rounds=6`, timeout 600 giây, 9.000 token. Kết luận không còn lỗi chặn/nghiêm trọng; xác nhận A05, C04–C06, D04–D06 và D09–D10 đúng.
- Recheck mạch: `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`, cùng cấu hình. Kết luận đúng 7 section ngoài; các ranh giới A05→B01, B04→C00, C06→D01, D10→D11, D13→X03 liền mạch; không còn lỗi chặn/nghiêm trọng.
- Tự kiểm theo `no-ai-slop/eval.md`: bỏ câu quy trình bị lộ trong notes X07, giữ câu ngắn và không dùng khẩu hiệu, câu hỏi tu từ hoặc nhãn phân tuyến. Rà theo Quill xác nhận tuyến chuỗi Markov → MRP → Bellman → MDP → đánh giá chính sách → ứng dụng → tổng kết; không tạo `quill.json`.

### Kiểm định cuối Giai đoạn II

- Kiểm tĩnh: 7 `<section>` ngoài; 39 `data-slide-id` duy nhất; 35 trang tuyến chính và 4 trang dọc; 39 notes; mọi ID và 13 topic có trong outline/storyboard. Bốn SVG hợp lệ XML, có `role="img"`, `title`, `desc`; không có ảnh raster, URL cốt lõi ngoài, tài nguyên thiếu, `.env` hoặc `quill.json`. `git diff --check` sạch.
- Lệnh bắt buộc `python3 -m reloadserver 8765` thất bại với `/usr/bin/python3: No module named reloadserver`. Máy chủ thay thế dùng `python3 -m http.server 8765 --bind 127.0.0.1` trên webroot tạm cô lập, không chứa `.env`, planning hoặc nguồn.
- Chromium headless duyệt đủ 39 trang ở 1280 × 720 và 800 × 600. DOM cuối có 171 phần tử KaTeX, 0 `katex-error`, 0 request hỏng và 0 lỗi trang. Lỗi 404 duy nhất ở lượt đầu là yêu cầu tự động `/favicon.ico`, không phải tài nguyên được deck tham chiếu.
- Điều hướng bàn phím cuối: P00 ↓ P01, ↑ P00, → A02. Cả bốn nhánh dọc được duyệt trong danh sách 39 trang.
- Kiểm ảnh trực tiếp phát hiện D04 bị cắt ngang sau khi thêm ngoặc. Writer GLM ngắt $r^\pi(s)$ thành hai dòng, không giảm cỡ chữ; render lại ở hai khung cho thấy công thức nằm trọn trong thẻ. Phép đo biên ở 1280 × 720: thẻ phải từ 651,6 đến 1254,4 px, công thức từ 672,4 đến 1233,6 px; ở 800 × 600, công thức từ 420,2 đến 771,0 px trong thẻ từ 407,2 đến 784,0 px.
- Recheck D04 cuối: `requested_model=observed_model=deepseek/deepseek-v3.2`, `provider=OpenRouter`, profile `recheck`, `max_rounds=4`, timeout 300 giây, 5.000 token. Xác nhận $r^\pi(s)=\sum_a\sum_{s'}\sum_r\pi(a\mid s)p(s',r\mid s,a)r$, $P^\pi$ và Bellman MRP cảm sinh đều đúng.
- Codex Slides/Browser không khả dụng trong phiên do môi trường Node 18 không đáp ứng gói yêu cầu Node ≥20. Không tuyên bố đã rà trực quan bằng Codex Slides; kiểm trực quan RevealJS cục bộ bằng Chromium là bằng chứng cuối.

## Chuẩn hóa mã ánh xạ — 04-09-2026

- Hai bảng ánh xạ trong outline/storyboard đã đổi nhãn `topic01`–`topic13` thành đúng 13 mã `lec-03-topic-01`–`lec-03-topic-13` của lecture note. Không đổi bất kỳ quan hệ topic–slide nào.
- Lượt recheck GLM đầu xác nhận 13 mã khớp nhưng phát hiện câu cũ nói bảng phủ 39 trang trong khi bảng trực tiếp chứa 36 mã. Đã sửa thành 36/39 trang ánh xạ trực tiếp; P00–P02 được ánh xạ ở mức khung toàn bài như hai tệp vốn mô tả.
- Lượt recheck cuối dùng `recheck/5/300/3500`, reasoning `minimal`, hoàn tất ở vòng 2 và PASS. Runtime trả `requested_model=observed_model=z-ai/glm-5.3-flash`, provider `OpenRouter`; hai bảng giống nhau, số 36/39 đúng và 13 mã khớp lecture note.


## Kế hoạch viết lại Bài 03 — 19-09-2026

### Phạm vi và quyết định

- Tạo `detailed-slide-plan.md`: 47 slide, 7 phần, 120 phút và 30 phút chữa bài tập nguồn. Chỉ lập kế hoạch Markdown; HTML, SVG và storyboard hiện hành chưa thay đổi. Outline có liên kết và phân biệt rõ hai phiên bản.
- Theo yêu cầu mới nhất, phần 1 chứa lần lượt tiêu đề bài, nội dung bài học, tiêu đề phần “Từ tương tác đến mô hình xác suất”, rồi các slide còn lại. Giữ slide mở đầu và câu hỏi kiểm tra cho từng phần.
- Mỗi slide ghi đầu vào, vai trò, nội dung, cách thể hiện, giải thích hình thức, kết nối, đáp án và nguồn. Bellman được tách thành các bước: tách tổng thưởng, lấy kỳ vọng, điều kiện hóa, dùng tính Markov và khai triển xác suất.
- Nguồn chính là PPTX Bài 2–3, trang 28–58 và bài tập 3, 4, 7, 8 trong `hw02.pdf`; nguồn Silver, Berkeley và ghi chú Stanford bổ sung cách thể hiện và kiểm chứng. Bellman tối ưu và các thuật toán tối ưu để sang Bài 04.
- Áp dụng Quill để rà thứ tự khái niệm và chuyển phần; áp dụng no-ai-slop và tự kiểm theo `eval.md`. Không tạo `quill.json`. Hướng dẫn dựng slide chỉ nằm trong kế hoạch, không phải nội dung dự kiến hiển thị.

### Bằng chứng worker và năm lượt rà độc lập

Reader lập kế hoạch có `requested_model=observed_model=deepseek/deepseek-v4-flash-0731`, `provider=OpenRouter`. Writer và các reviewer có `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`, được xác nhận từ JSON cầu nối. Các reviewer dùng `review-full`, `--no-tools`, nhận toàn văn kế hoạch. Năm lượt đầu rà bản 45 slide; lượt mạch viết cuối rà toàn bản 47 slide sau khi thêm tiêu đề và nội dung bài học.

| Vai | Mức độ | Slide/cụm | Vấn đề và bằng chứng | Quyết định |
|---|---|---|---|---|
| Sinh viên | trung bình | Toàn bài; 06-08 | Cần chỉ rõ tiên quyết từng slide và dành thời gian đủ cho xe đua. | Thêm trường đầu vào cho cả 47 slide; dành 5 phút cho xe đua. |
| Chuyên gia Học tăng cường | trung bình | 05-04–06 | Chính sách ví dụ cần được xác định ở mọi trạng thái để mô hình cảm sinh có nghĩa trên toàn đồ thị. | Bổ sung xác suất chọn hành động ở C1, C2, C3 và Facebook; Sleep kết thúc. |
| Toán học–thuật toán | nhẹ | 04-06–08; 06-08 | Kiểm tra hệ ba trạng thái, điều kiện hữu hạn và xe đua. | Tính lại nghiệm chính xác, phân biệt trường hợp có chiết khấu với kết thúc hữu hạn; giữ điều kiện kỳ vọng thời gian kết thúc hữu hạn. |
| Học thuật–giảng dạy | trung bình | 05-02; 06-08 | Cần cầu nối giữa hai đồ thị sinh viên và cách kiểm tra giá trị xe đua đã cho. | Nêu rõ MRP có 7 trạng thái, MDP có 5; Pass gộp vào hành động Study, Pub trở thành hành động. Ghi hệ kiểm tra các giá trị xe đua trong phần giải thích. |
| Kết nối và mạch viết | trung bình | Ranh giới phần 4–5; phần 6 | Vai trò phần 5 là đưa lựa chọn hành động vào mô hình; kết nối vào từ MRP đã biết giá trị, kết nối ra là MRP cảm sinh và giá trị theo chính sách. Hai đồ thị khác tập trạng thái cần được báo trước. | Thêm cầu nối tại 05-02; giữ tuyến trực quan → định nghĩa → gộp theo chính sách → Bellman. Rà lại toàn tuyến sau mọi thay đổi. |

- Điều phối viên không chấp nhận nguyên trạng bản nháp suy diễn của writer: đã sửa nghiệm hệ tuyến tính, biểu thức trọng số chính sách và phân biệt đẳng thức tổng thưởng theo quỹ đạo với bước dùng giả thiết Markov.
- Không áp dụng đề xuất xác suất kết thúc trong hai bước ít nhất 1/4: đề xuất bỏ sót xác suất chọn hành động đầu. Cận đúng dùng trong kế hoạch là 1/8. Không áp dụng biểu thức `1 + 0 × v(Cool)`; biểu thức đúng là `1 + v(Cool)` với giá trị đang xét bằng 0.
- Kết quả các lượt rà lưu trong phiên tại `/tmp/rl02-rebuild/lec03-detail-{student,rl,math,academic,flow}.json`. Lượt cuối `lec03-detail-finalflow.json` kết luận PASS cho toàn bản 47 slide: thứ tự mở bài đúng, mỗi slide có đầu vào và kết nối, đủ suy diễn Bellman, không còn lỗi thực chất. Các kết quả này là rà kế hoạch, không phải rà HTML.

### Kiểm định cuối kế hoạch

- 47 ID duy nhất; 7 trang mở phần, 7 trang câu hỏi kiểm tra; 47 trường đầu vào. Số slide từng phần là 6/6/6/9/7/9/4; thời lượng 8/18/18/24/20/24/8 phút, tổng 120 phút.
- Tính lại tổng thưởng hai quỹ đạo sinh viên: -2,25 và -3,125. Nghiệm hệ ba trạng thái là $(560/641,-740/641,0)$. Kiểm tra hệ Bellman xe đua và các giá trị hành động bằng thế trực tiếp.
- 83 biểu thức toán được phân tích thành công bằng KaTeX cục bộ. Đây là kiểm tra cú pháp, không phải kiểm tra trực quan; bộ máy có cảnh báo metric cho một số ký tự tiếng Việt trong văn bản công thức.
- Kiểm tra ký tự điều khiển và quy ước toán Markdown; không dùng dấu phân cách toán kiểu LaTeX ngoài quy ước của kho. Không chạy duyệt trang hoặc tuyên bố đã rà bằng Codex Slides vì lần này chỉ sửa kế hoạch Markdown.


## Triển khai bản viết lại 47 slide — 19-09-2026

### Tiếp nhận và kế hoạch được chấp nhận

- Phạm vi: triển khai đủ 7 phần trong `detailed-slide-plan.md`, giữ 120 phút trình bày và 30 phút chữa bài tập nguồn; commit từng phần, chưa push. Bản gốc có 39 slide và 4 SVG. Đã đọc lại PPTX28–58, template, CSS chung, HTML và mục Bài03 trong index.
- Reader lập kế hoạch và reader ánh xạ nguồn chạy riêng; runtime cả hai `requested_model=observed_model=deepseek/deepseek-v4-flash-0731`, `provider=OpenRouter`. Bằng chứng phiên: `/tmp/rl02-rebuild/lec03-implementation-plan.json`, `lec03-source-map.json`.
- Chấp nhận trình tự phần1→7, writer ghi từng sản phẩm cô lập, hình cụ thể trước ký hiệu, suy diễn Bellman từng bước, năm vai rà độc lập. Không áp dụng đề xuất reader trì hoãn đồng bộ planning đến cuối: outline/storyboard được cập nhật theo từng phần. Câu hỏi nằm trên mặt slide; chỉ đáp án nằm trong notes, sửa diễn đạt nhầm trong báo cáo reader.
- Báo cáo reader có nhiều từ lẫn tiếng Romania; không dùng nguyên văn vào tài liệu hoặc slide. Đã kiểm lại ánh xạ: PPTX58 chứa bài tập/tài liệu đọc, không chứa Bellman tối ưu; nội dung tối ưu được dành cho Bài04 theo kế hoạch, không phải lược từ trang58.
- Codex Slides đã tạo hồ sơ `20260919162357-b-i-03-qu-tr-nh-quy-t-nh-markov-h-s-ki-m-4hzc`. Phiên không có công cụ Browser trong giao diện; kiểm tra Chromium và Design Files sẽ được ghi đúng phạm vi, không đồng nhất hồ sơ với deck đã render.
- Lệnh `python3 -m reloadserver 8765` được thử: sandbox chặn socket; lần chạy nâng quyền báo cổng đã được dùng. Sẽ xác minh máy chủ đang chạy phục vụ đúng bản workspace trước khi kiểm hình.

### Nguyên tắc thể hiện đã chốt

1. Phần1: sơ đồ phân nhánh, hai quỹ đạo, ba lớp mô hình; chưa đưa bộ ký hiệu chính thức.
2. Phần2: đồ thị sinh viên trước hàng ma trận, rồi phân phối sau một bước.
3. Phần3: thưởng trên bước chuyển trước tổng thưởng và kỳ vọng; giữ quy ước thưởng theo trạng thái hiện tại.
4. Phần4: phần thưởng đầu + phần còn lại, sau đó tách tổng, kỳ vọng lặp, tính Markov và hệ tuyến tính.
5. Phần5: lựa chọn ở C2, phân biệt đồ thị MRP7 trạng thái với MDP5 trạng thái, cố định chính sách và gộp xác suất.
6. Phần6: ấn định hành động đầu rồi theo chính sách; cây trạng thái–hành động–phản hồi đi cùng từng bước Bellman; xe đua vận dụng.
7. Phần7: tổng hợp quan hệ mô hình–phương trình giá trị, bài tập3/4/7/8 và kiểm tra.

### Phần 1 — lượt rà bản nháp

Writer `lec03-write-01.json`: `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`. Writer ban đầu gọi đường dẫn tuyệt đối bị cầu nối từ chối, sau đó ghi bằng đường dẫn tương đối; không đổi mô hình. Năm reviewer chạy riêng đồng thời, profile `review-section`, `--no-tools`, bao phủ 6 slide phần1, ba SVG và hai slide kế hoạch đầu phần2. Chuyên môn/toán dùng DeepSeek V4 Flash; sinh viên/học thuật/mạch dùng GLM5.3Flash; cả năm JSON xác nhận requested=observed, providerOpenRouter.

| Vai | Mức độ sau đối chiếu | Slide | Vấn đề, bằng chứng | Quyết định |
|---|---|---|---|---|
| Sinh viên | nghiêm trọng | 01-04 | Đường cam vẽ đè đường xanh; nhãn nói C2→Sleep nhưng hình thiếu cạnh này. | Vẽ lại hai dòng quỹ đạo, nhãn Đường1/2, không dùng riêng màu để phân biệt. |
| Chuyên gia Học tăng cường | — | Toàn phần1 | Báo cáo PASS nhưng nhận xét hình đúng không khớp tọa độ SVG và ảnh render. | Không dùng PASS này để bỏ qua lỗi hình; đối chiếu với reviewer sinh viên và kiểm trực quan. |
| Toán học | — | Toàn phần1 | Báo cáo PASS; tương tự bỏ sót cạnh vẽ sai. | Giữ các phân biệt khái niệm đã được xác nhận, vẫn sửa hình theo bằng chứng trực tiếp. |
| Học thuật–giảng dạy | nghiêm trọng/nhẹ | 01-04/05 | Xác nhận cạnh chồng. Hình ba lớp không giữ cùng trạng thái, nhãn thưởng không gắn rõ đối tượng. | Sửa hình; bác đề xuất cho rằng nguồn không có cạnh C2→Sleep, vì ma trận nguồn có xác suất0,2. |
| Kết nối và mạch viết | trung bình | 01-04→05 | Vai trò: phân biệt mẫu/quy luật; vào từ phản hồi ngẫu nhiên; ra là nhu cầu mô hình. Hình sai làm yếu bằng chứng; thiết kế nói hai kết thúc dù cả hai là Sleep. | Sửa hình và mô tả thành hai diễn tiến cùng điểm đầu/cuối, giữ ranh giới phần2. |

Điều phối viên phát hiện thêm hướng dẫn tác giả trong notes dù reviewer bỏ sót: “Nhắc lại”, “Ở bước này chỉ cần”, “Chưa yêu cầu ghi nhớ”, “Đầu ra cần đạt”, “Hai câu chỉ kiểm tra”. Giao writer chỉnh sửa riêng `lec03-fix-01` sau khi đủ năm báo cáo; chỉ trường phân tích thiết kế trong storyboard được chứa hướng dẫn. Đồng thời sửa câu agenda nhầm xe đua ở phần7 thành đúng phần6 và chuẩn hóa nhãn Câu hỏi: cùng danh sách đánh số.

Kiểm tra Chromium bản nháp: 12 lượt (6slide × 1280×720/390×844), không tràn biên, lỗi KaTeX, ảnh hỏng, HTTP lỗi hoặc lỗi JavaScript. Ảnh trực tiếp phát hiện chữ Facebook tràn nút và các cạnh chồng dù phép kiểm biên trang không phát hiện; đây là lý do phải kiểm hình thủ công. Điều hướng bàn phím hoạt động: màn rộng Down tới01-02, Right sangphần2; màn hẹp Right tiến theo thứ tự tuyến tính tới01-03.

### Phần 1 — kiểm định sau chỉnh sửa và bàn giao từng phần

- Writer chỉnh sửa riêng hoàn tất (`lec03-fix-01.json`, requested=observedGLM5.3Flash, OpenRouter). Ghi chú đã bỏ chỉ dẫn tác giả. Ảnh render và hai reviewer tái rà phát hiện thêm caption quỹ đạo chồng nhau, nút b vượt viewBox và nhãn hàng3 đè nút; điều phối viên sửa tọa độ SVG, bỏ caption lặp và tách nhãn dài.
- Tái rà cuối `lec03-geometry-01-student.json` xác nhận không còn lỗi; `lec03-geometry-01-flow.json` xác nhận mạch title→agenda→mởphần→quỹđạo→ba lớp→quiz và các hình đã đúng. Hai lượt requested=observedGLM5.3Flash, providerOpenRouter, profile review-section, không công cụ. Gợi ý nhẹ dời nhãn thưởng không áp dụng vì ảnh ở1280×720 cho thấy nhãn đọc được, không che chữ hoặc nét. Không thay thứ tự/mệnh đề sau lượt rà này.
- Đã xem trực tiếp đủ6ảnh ở1280×720 và ảnh hình ba lớp ở390×844; 12lượt render cuối không tràn biên, lỗiKaTeX, ảnhhỏng, HTTP hoặcJavaScript. Điện thoại dùng khung16:9 thu nhỏ, cần xoayngang/phóngto để đọc nội dung dài; không tuyên bố chữ ở390px lớn như mànchiếu. Điều hướng bànphím đã kiểm ở cảhaikhung.
- Tự kiểm no-ai-slop: body/notes là nội dung học thuật và đápán; không có lời ca tụng, câu tu từ hoặc chỉ dẫn người viết. Phân tích cách thể hiện, tiên quyết và cầu nối nằm trong storyboard. Quill rà tuyến phần1 và ranhgiới sangchuỗiMarkov; không tạoquill.json.
- Phần1 có6slide, 3SVG mới, được tíchhợp vàoHTML; phần2–7 chưa được tính hoàn tất. Outline/storyboard và trạngthái kếhoạch đã đồngbộ. Dùng CSS chung lecture-slide.css, không sửaCSS.

### Phần 2 — triển khai và năm báo cáo độc lập

- Writer soạn `lec03-write-02.json`, requested=observedGLM5.3Flash, providerOpenRouter. Sáu slide đi từ đồ thị sinh viên tới xác suất chuyển, ma trận, phân phối sau một bước và kiểm tra. Vẽ mới baSVG; không tái dùng nguyên SVG cũ vì vòng tự lặp củaFB/Sleep có đầu mút sai.
- Năm reviewer độc lập `lec03-part-02-{student,rl,math,academic,flow}.json`, profile review-section, no-tools: sinh viên/học thuật/mạch dùngGLM5.3Flash; chuyên môn/toán dùngDeepSeekV4Flash; runtime cả năm requested=observed, providerOpenRouter. Gói gồm sáu slide, hai trang trước và hai trang kế hoạch sau.

| Vai | Mức độ sau đối chiếu | Slide | Bằng chứng và quyết định |
|---|---|---|---|
| Sinh viên | nghiêm trọng | 02-05 | Hình cộng0,5+0,5 thiếu trọng số nguồn và không khớp ma trận. Thay bằng phân phối hiện tại C1/FB mỗi nơi0,5; xác suấtFB bước tới bằng0,7. |
| Chuyên môn | không áp dụng | 02-03 | Báo cáo coi ngoặc vuông củaPr là lỗi nghiêm trọng. Bác nhận định: ngoặc vuông/tròn đều là ký hiệu chấp nhận được. Giữ phát biểu Markov có điều kiện, mọi thời điểm; không đồng nhất Markov với đồng nhất thời gian. |
| Toán học | nghiêm trọng | 02-05 | Xác nhận thiếu trọng số ở hình; sửa như trên. Các mục báo “nghiêm trọng” cho từng hàng ma trận tự kết luận PASS ngay trong bằng chứng; không coi là lỗi số liệu. |
| Học thuật | trung bình | 02-05 | Ký hiệu phân phối xuất hiện trước định nghĩa. Dùng ví dụ số bằng lời trước; định nghĩa mu đi cùng công thức sau. |
| Mạch viết | trung bình | 02-02/05 | Vai trò02-02: đọc quỹ đạo, vào từ sơ đồ ngẫu nhiên, ra hai cạnhC1 để lập hàng ma trận. Hình chưa làm nổi cạnh như storyboard; đã tăng độ dày. Vai trò02-05: chuyển hàng điều kiện thành phân phối, vào từP, ra kỳ vọng ởphần3; sửa ví dụ giữ cùng ma trận và cầu nối. |

- Điều phối viên phát hiện cạnhPub→C1 trong bản nháp lại kết thúc tạiFB; đã vẽ lại đúng biênC1 và đối chiếu đủ13cạnh với ma trận. Dời đườngC2→Sleep ra ngoài nútPass để không gợi bước trung gian sai.
- Writer chỉnh sửa riêng `lec03-fix-02` chạy sau đủ năm báo cáo, profilepatch: sửa hai khối notes02-01 và02-05; requested=observedGLM5.3Flash, providerOpenRouter. Điều phối viên tiếp tục sửa tuần tự bố cục, SVG và lời giảng còn lại, không có hai writer ghi đồng thời.
- Ma trận7×7 ban đầu tràn cuối trang. Bản cuối bỏ véc-tơC1 lặp với hàng bảng, tô nền hàngC1 và giữ điều kiện ở chú thích. Sai khác có chủ ý: không hiện thêm toàn ma trận sau một fragment, vì cả bảng đã vừa khung và hàngC1 vẫn là điểm vào. Ví dụ chắc chắnC1 đã hiện ở02-03 và được nhắc trong notes02-05; hình02-05 dành cho phân phối trộn để thể hiện phép cộng xác suất.
- Tái rà `lec03-final-02-math.json` xác nhận ma trận, các công thức và ví dụ0,7 đúng; `lec03-final-02-flow.json` xác nhận mạch và notes sạch, chỉ yêu cầu đồng bộ mô tảFB trong analysis. Đã sửa analysis02-02/04 theo đúng hình và bố cục thực tế. Tái rà toán dùngDeepSeekV4Flash, mạch dùngGLM5.3Flash; runtime requested=observed, providerOpenRouter. Không sao chép các câu lẫn ngoại ngữ trong báo cáo vào sản phẩm.
- Kiểm tra cuối: xem trực tiếp đủ6slide rộng, render12lượt ở1280×720 và390×844, không tràn biên, lỗiKaTeX, ảnhhỏng, HTTP hoặcJavaScript; kiểm bànphím ởhaikhung. Xác suất hàng ma trận và0,5×0,5+0,5×0,9 được tính lại. Tự kiểm no-ai-slop loại câu hỏi tu từ, lời điều hành và “occurrence/stays”; Quill xác nhận đồ thị→định nghĩa→ma trận→phân phối→kiểmtra→thêmthưởng.

### Phần 3 — quá trình phần thưởng Markov, 20-09-2026

- Writer `lec03-write-03`: requested=observedGLM5.3Flash, providerOpenRouter. Sáu slide, nămSVG: đồ thị có thưởng, dải thưởng, hai quỹ đạo, cây tổng thưởng và bài kiểm tra.
- Năm vai độc lập dùng profile review-section/no-tools; GLM cho sinh viên/học thuật/mạch, DeepSeekV4Flash cho chuyên môn/toán. Lượt toán đầu bịfinish_reason=length rồi vượtngânsách lịch sử32704>32000, không được tính. Đã thu hẹp gói còn body/notes, SVGMRP và ma trận chuẩn rồi thử lại đúng một lần cùngmôhình (`lec03-part-03-math-retry`), hoàn tất. Bốn vai còn lại hoàn tất; các runtime requested=observed, providerOpenRouter.

| Vai | Mức độ sau đối chiếu | Slide | Bằng chứng và quyết định |
|---|---|---|---|
| Sinh viên | nghiêm trọng | 03-01/06 | Đồ thị thưởng thiếu cạnh và có xác suất sai; đáp án viết dấu trừ trước thưởng âm. Dựng lại đủ đồ thị chuẩn, sửa tổng thành−2+(1/2)(−2)=−3. |
| Chuyên môn | không áp dụng | 03-01/04 | Đề nghị đưa định nghĩa lên trước ví dụ trái yêu cầu ví dụ→formalism; đề nghị thêm số hạnggamma^5 vào quỹ đạo kết thúc là không cần vì mọi thưởng sauSleep bằng0. Giữ trình tự đã duyệt, nêu rõ điều kiện hữu hạn trong notes. |
| Toán học, retry | nghiêm trọng | 03-01 | Xác nhận thiếuPub và các cạnh; sửa từ ma trận phần2. Bác đề xuất thưởngPub=−2, vì nguồn choPub=+1; không chấp nhận nhận xét coi−2−(1/2)(−2)=−3 là đúng. Điều phối viên tự tính cả ba tổng. |
| Học thuật | nghiêm trọng/trung bình | 03-01/04 | Đồ thị không khớp nguồn; thưởngC1→FB phải−2. Sửa cả hình và quy ước, dùng hai chỉ số mẫu(1)/(2). Báo cáo nhầm cạnhC2→FB0,2; cạnh chuẩn làC2→Sleep0,2. |
| Mạch viết | nghiêm trọng | 03-01→06 | Vai trò: thêm thưởng vào chuỗi, vào từP đã có, ra giá trị để lậpBellman. Đồ thị thiếu vòngFB vàPub làm các quỹ đạo sau mất căn cứ. Đã giữ nguyên đủ7nút/13cạnh và bổ sung thưởng theo trạng thái hiện tại. |

- Writer chỉnh sửa riêng `lec03-fix-03`, profilepatch, GLM5.3Flash: vá notes03-04/06 sau đủ năm báo cáo. Điều phối viên sửa tuần tự hình và bố cục; không có hai writer ghi đồng thời. Hình mở phần ghi thưởng trong nút để tránh lặp trên nhiều cạnh; lời giảng xác định đó là thưởng của bước rời trạng thái.
- Sai khác thể hiện: bỏ số mũchiếtkhấu và công thức khỏiSVG, giữ dữ liệu thưởng; công thứcKaTeX nằm trongHTML. Trang hai quỹ đạo giữ hai dòng tính rút gọn trên mặt; các tích chiếtkhấu đầy đủ ởnotes, tránh tràn trang. Định nghĩaGamma[0,1] đi cùng điều kiện đủ hữu hạn trongnotes, được phát triển ởphần4. TổngGt đã có ởBài02 nên được nhắc ngắn, không phải khái niệm mới đột ngột.
- Tái rà `lec03-final-03-math` (DeepSeekV4Flash) và `lec03-final-03-flow` (GLM5.3Flash) đềuPASS: ma trận/13cạnh, thưởng−2/−1/+1/+10/0, tổng−2,25/−3,125, quiz−3, phân biệt r/R/G/v, điều kiệnGamma1 và mạch vào–ra. Runtime requested=observed, providerOpenRouter.
- Kiểm định: 12lượt render không tràn biên, lỗiKaTeX, ảnhhỏng, HTTP/JavaScript; xem trực tiếp đủ6ảnh rộng. Phân tích57biểu thứcKaTeX trong cả mặt vànotes của phần1–3 đều thành công. Tự kiểm no-ai-slop bỏ câu tu từ, điều hành, chỉ dẫn tác giả; Quill xác nhận ví dụ thưởng→định nghĩa→hai mẫu→kỳ vọng→kiểmtra→Bellman.

### Phần 4 — Bellman cho quá trình phần thưởng Markov, 20-09-2026

- Bản nháp gồm 9 slide và 2 SVG. Chuỗi suy diễn giữ riêng: tách tổng trên từng quỹ đạo → tuyến tính và kỳ vọng lặp → dùng Markov và quy luật không đổi theo thời gian → hệ phương trình → nghiệm. Phân tích cách thể hiện từng slide nằm trong storyboard.
- Năm vai độc lập: `lec03-part-04-{student,rl,math,academic,flow}`. Sinh viên, học thuật, mạch dùng GLM5.3Flash; chuyên môn và toán dùng DeepSeekV4Flash. Lượt toán đầu dừng do API vượt 120 giây; đã bỏ SVG và phân tích thiết kế, giữ đủ body/notes/giả thiết rồi thử lại một lần cùng mô hình (`lec03-part-04-math-retry`), hoàn tất. Các kết quả hợp lệ có requested_model=observed_model, provider=OpenRouter.

| Vai | Mức độ sau đối chiếu | Slide | Bằng chứng và quyết định |
|---|---|---|---|
| Sinh viên | trung bình | 04-02 | Notes chứa chỉ dẫn “không được gán”; thay bằng lời giải thích phân biệt thưởng một bước và giá trị trạng thái. |
| Chuyên môn | trung bình | 04-04/05 | Đưa giả thiết Markov và quy luật không đổi lên mặt slide; nói rõ khả tích trong bước kỳ vọng lặp. Bác hai nhận định “nghiêm trọng”: điều kiện đủ không cần là điều kiện cần; ví dụ trạng thái hấp thụ có thưởng khác 0 không mâu thuẫn với ví dụ riêng có thưởng 0. Bản cuối giải thích rõ trường hợp s3 và điều kiện biên. |
| Toán, lượt thử lại | không có lỗi | 04-03–09 | Xác nhận tách tổng, kỳ vọng lặp, Bellman, hệ ba trạng thái, nghiệm và điều kiện đủ hữu hạn. |
| Học thuật | nhẹ | 04-02/08 | Giữ nhãn thưởng dưới C3 cho nhất quán với phần 3, cập nhật mô tả thực tế; mở rộng chứng minh khả nghịch trong notes bằng bất đẳng thức từng thành phần. |
| Mạch viết | nhẹ | 04-01/02 | Vai trò mở: gom tương lai; vào từ định nghĩa giá trị, ra ví dụ C3 và suy diễn. Điều phối viên tách hộp tương lai thành hai hộp riêng để tránh gợi ý hai trạng thái chung giá trị. Không thêm công thức ở slide mở. |

- Writer chỉnh sửa riêng `lec03-fix-04` (GLM5.3Flash, requested=observed, OpenRouter) vá notes04-01/02 sau năm báo cáo. Điều phối viên sửa tuần tự hình, tham chiếu nhầm “Bài02” thành “phần2”, nhãn Câu hỏi và thẻ đóng HTML ở04-07. Không sửa CSS chung.
- Tái rà `lec03-final-04-math` và `lec03-final-04-flow` xác nhận suy diễn, nghiệm, điều kiện và hai hộp tương lai đúng; không còn lỗi bắt buộc. Các đề xuất đổi tiếng Việt thành từ tiếng Slovakia trong báo cáo toán là sai, không áp dụng. Vai mạch ghi thiếu bằng chứng về phần sau trong gói tái rà; phần5 mở bằng lựa chọn hành động từ C2 và được rà cùng hai slide cuối phần4.
- Đã tự tính nghiệm $(560/641,-740/641,0)$ và thay lại hệ; 117 biểu thức KaTeX của phần1–4 ở thời điểm kiểm tra đều phân tích thành công. Bản cuối diễn đạt $0\le\gamma<1$ là điều kiện bảo đảm nghiệm, không khẳng định đây là điều kiện cần.
- Kiểm định hiển thị: 18 lượt cho đủ 9 ID, mỗi ID ở1280×720 và390×844; không tràn, lỗi KaTeX, ảnh hỏng, HTTP hay JavaScript. Xem ảnh toàn phần và ảnh lớn của các trang hình/công thức; kiểm bàn phím cả hai kích thước. Đã sửa phép kiểm tra: màn hình hẹp dùng chế độ cuộn của RevealJS, cuộn tới phần tử và xác nhận ID trước khi chụp, thay vì tin chỉ số chuyển trang. Báo cáo ban đầu có ID lặp không được dùng làm bằng chứng đủ trang.
- Tự kiểm no-ai-slop: nội dung và notes là giải thích học thuật, không lời ca tụng, câu hỏi tu từ hoặc chỉ dẫn tác giả. Rà theo Quill giữ mạch từ kỳ vọng tới phương trình, không đưa thuật toán tối ưu vào phần này. Sai khác thể hiện nằm ở hai hộp tương lai, nhãn thưởng dưới nút và giả thiết hiển thị; không thay đổi các số liệu nguồn.

### Phần 5 — MDP và chính sách cố định, 20-09-2026

- Writer `lec03-write-05` tạo 7 slide. Năm reviewer độc lập `lec03-part-05-{student,rl,math,academic,flow}` hoàn tất: GLM5.3Flash cho sinh viên/học thuật/mạch; DeepSeekV4Flash cho chuyên môn/toán, requested=observed, provider=OpenRouter, review-section/no-tools.

| Vai | Mức độ sau đối chiếu | Slide | Bằng chứng và quyết định |
|---|---|---|---|
| Sinh viên | trung bình | 05-02/05 | Caption “nút vuông tròn” mơ hồ; hình gộp có mũi tên không tới nút đích. Sửa caption và vẽ đủ các nút đích ở cả hai đồ thị. Không kéo nhánh trái sang C2 phải như một gợi ý của reviewer, vì đó sẽ là chuyển tiếp sai. |
| Chuyên môn | không áp dụng/trung bình | 05-02/06 | Bác nhận định thiếu nút ngẫu nhiên là chặn bàn giao: các hành động ngoài Pub có kết quả tất định. Bổ sung điều này trong notes. Bác nhận định thưởng Pub không hiển thị vì nhãn +1 đã ở SVG trên mặt slide. Làm rõ phân phối chung dưới chính sách. |
| Toán | không áp dụng | 05-02 | Bác yêu cầu đổi thưởng Pub: nguồn dùng +1 cho hành động Pub, không yêu cầu bằng thưởng của trạng thái đích. Báo cáo còn nhầm đường C3→Sleep thành cạnh Pub; đã đối chiếu đầu mút SVG và dữ liệu nguồn. |
| Học thuật | trung bình | 05-01/04 | Thưởng đặt nhầm tầng chọn hành động. Dời thưởng sang cạnh hành động→trạng thái kế tiếp; xác suất chính sách đặt trước hành động. |
| Mạch viết | đạt | 05-01–07 | Vai trò: thêm lựa chọn rồi cố định chính sách để thu MRP. Vào từ Bellman phần4, ra việc đánh giá từng hành động ởphần6. Ví dụ gộp bằng số đi trước công thức tổng quát. |

- Writer chỉnh sửa riêng `lec03-fix-05` vá notes05-03/05 sau đủ năm báo cáo; requested=observedGLM5.3Flash, OpenRouter. Điều phối viên sửa tuần tự bốn hình: hai lựa chọn, đồ thị MDP năm trạng thái, chính sách tạiC2 và phép gộp. Bỏ hình nhánh phụ ở trang định nghĩa để công thức và miền xác định đủ chỗ; không giảm cỡ chữ. Giữ toàn bộ quan hệ nguồn và ghi rõ MRP cảm sinh khác ví dụ MRP bảy trạng thái ởphần3.
- Tái rà `lec03-final-05-math` và `lec03-final-05-flow` xác nhận công thức xác suất chung, lấy biên, kỳ vọng thưởng, số−1,5, đồ thị năm trạng thái và mạch vào–ra đúng; không còn lỗi bắt buộc. Runtime requested=observed, providerOpenRouter. Không áp dụng gợi ý thêm thưởng vào cạnh MRP cảm sinh: công thức kỳ vọng thưởng đã có ngay dưới hình, thêm nhãn dễ lẫn thưởng kỳ vọng với từng kết quả. Không sao chép các đoạn lẫn ngoại ngữ của reviewer vào sản phẩm.
- Kiểm tra trực tiếp phát hiện ba trang tràn trong bản nháp; bản cuối đã tách dòng định nghĩa và giảm nội dung lặp, dùng hình ngắn cho trang chính sách/phép gộp. 14 lượt cuối kiểm đúng 7 ID ở1280×720 và390×844, không tràn, lỗi KaTeX, ảnh hỏng, HTTP/JavaScript; kiểm cả hộp con của KaTeX để phát hiện công thức dài vượt hộp bao. Xem trực tiếp đủ7ảnh rộng; nét tự lặp Facebook đã dời khỏi nhãn. 158 biểu thức của phần1–5 phân tích thành công.
- Notes cuối bổ sung quy ước Sleep tự lặp xác suất1, thưởng0 khi mở rộng ma trận; tác tử không ra quyết định mới sau kết thúc. Ranh giới này được đưa vào gói rà phần6. Tự kiểm no-ai-slop bỏ lời dẫn về cách soạn, giữ mạch nói học thuật; rà theoQuill duy trì ví dụ→định nghĩa→chính sách→gộp bằng số→công thức→kiểmtra. Chỉ hình SVG và HTML/KaTeX, không sửaCSS chung.

### Phần 6 — giá trị trạng thái và giá trị hành động, 20-09-2026

- Writer `lec03-write-06` soạn9slide. Năm vai `lec03-part-06-{student,rl,math,academic,flow}` hoàn tất theo review-section/no-tools; GLM5.3Flash cho sinh viên/học thuật/mạch, DeepSeekV4Flash cho chuyên môn/toán. Runtime requested=observed, providerOpenRouter.

| Vai | Mức độ sau đối chiếu | Slide | Bằng chứng và quyết định |
|---|---|---|---|
| Sinh viên | trung bình | 06-08 | Gói đầu thiếu nội dungSVG xeđua cũ nên không xác minh đượcCool–Slow; bản cuối vẽ mới và nêu đầy đủ trongnotes. Không thay hệ số0,75 bằng suy đoán từWarm–Slow. Bỏ câu “không yêu cầu giải cả hệ”. |
| Chuyên môn | đạt | 06-03…09 | Xác nhận q với hành động đầu ấn định, kỳ vọng theo chính sách/môi trường và phép thế. Điều phối viên vẫn kiểm thêm notes và hình vì báo cáo bỏ sót chỉ dẫn tác giả. |
| Toán | đạt | 06-04…09 | Xác nhận ba quan hệ, giá trị q=(1,−1,−2,−10), v=(0,−6,0) và quy ước quá nhiệt. |
| Học thuật | trung bình/nhẹ | 06-02/08 | Bỏ chỉ dẫn soạn và nhãn “theo pi” sauSleep; kết thúc không còn hành động. |
| Mạch viết | nhẹ | 06-09 | Vai trò: đánh giá từng hành động rồi ghép lại giá trị trạng thái. Vào từMRP cảm sinh, ra tổng hợp môhình→giátrị. Sửa câu cuối thành kết quả học thuật thu hồi quan hệ này; thống nhất nguồn notes. |

- Writer chỉnh sửa riêng `lec03-fix-06` vá notes06-05/08 sau đủ năm báo cáo; GLM5.3Flash, requested=observed, OpenRouter. Điều phối viên sửa tuần tự: định nghĩa v/q dùng hai hàng toàn chiều ngang, bỏ chữ dài khỏi công thức nhưng giữ quy ước trongnotes, bỏID và chỉ dẫn trênnotes, sửa hình hành động đầu, vẽ mới đồ thị xeđua đủ sáu kết quả.
- Tái rà `lec03-final-06-math/flow` xác nhận suy diễn và số liệu; báo cáo lại đếm chọn hành động thành bước chuyển riêng và đề xuất xác suất1/4. Bác đề xuất: hai bước là Cool→Warm→Overheated, xác suất $(1/2)(1/2)(1/2)=1/8$. Notes được viết tách rõ quyết định và phản hồi của từng bước, không thay số đúng.
- Lượt `lec03-recheck-06-math/flow` xác nhận diễn đạt hai bước và1/8. Báo cáo toán kiểm đúng tổng hàng của bình phương ma trận chuyển trên trạng thái chưa kết thúc. Báo cáo mạch vẫn tính sai tổng hàng bằng một phần tử; không áp dụng phép tính đó. Điều phối viên dùng phân số chính xác: với $Q=((3/4,1/4),(1/4,1/4))$, tổng hàng $Q^2$ là7/8 và3/8, nên xác suất hấp thụ tronghai bước là1/8 và5/8. Nội dung deck chưa từng đổi thành1/4 hay3/8.
- Kiểm định cuối:18lượt đúng9ID ở1280×720 và390×844, không tràn, lỗiKaTeX, ảnhhỏng, HTTP/JavaScript; xem đủ9ảnh rộng và riêng hình xeđua sau nới khoảng trống chântrang. NhãnSVG xeđua tăng lên28đơn vị, hình giới hạncao320px riêng trang này để công thức không sát điều hướng; không sửaCSS chung. 229biểu thức phần1–6 phân tích thành công; số liệu được tính lại bằng phân số.
- Sai khác có chủ ý: thay bố cục hai cột của định nghĩa bằng hai hàng; hai phép tínhq(Cool) tách dòng, phép kiểmv(Cool) chuyển notes; hình xeđua vẽ mới thaySVG cũ có nhãn dài; chỉ dẫn và mã nội bộ bị bỏ khỏi nội dung/notes. Tự kiểm no-ai-slop và ràQuill giữ trực giác hành động đầu→định nghĩa→ba quan hệ→vận dụng→kiểmtra.

### Phần 7 — Tổng hợp và vận dụng, 20-09-2026

- Bốn slide, hai SVG: tổng hợp tuyến đánh giá chính sách; quan hệ giữa ba lớp mô hình; bài tập; câu hỏi kiểm tra. Phần kết thu hồi vấn đề tính giá trị dài hạn khi biết mô hình và cố định chính sách, rồi nối sang Bellman tối ưu ở Bài 04.
- Năm báo cáo độc lập: `lec03-part-07-student`, `rl`, `math`, `academic`, `flow-retry`. Sinh viên, học thuật và mạch viết dùng `z-ai/glm-5.3-flash`; chuyên môn và toán dùng `deepseek/deepseek-v4-flash-0731`. Kết quả hoàn tất có `requested_model=observed_model`, `provider=OpenRouter`. Lượt mạch đầu quá hạn; đã thu hẹp gói rồi thử lại một lần cùng mô hình.

| Vai | Mức độ sau đối chiếu | Trang | Vấn đề, bằng chứng và xử lý |
|---|---|---|---|
| Sinh viên | trung bình | 07-02 | Ký hiệu mới trong công thức tổng hợp gây đứt mạch. Dùng lại hạt nhân chuyển–thưởng và các ký hiệu đã định nghĩa. |
| Chuyên môn | trung bình | 07-01/02 | Phân biệt mô hình với giá trị; tách nút MRP cảm sinh khỏi MDP và giữ bước cố định chính sách. Nhận định nghiêm trọng về chỉ dẫn trong phân tích thiết kế không áp dụng cho mặt slide/notes. |
| Toán | trung bình | 07-02/04 | Bỏ các ký hiệu thưởng/chuyển theo hành động chưa định nghĩa. Câu hỏi cuối không khẳng định tăng một xác suất hành động luôn tăng giá trị. |
| Học thuật | trung bình | 07-01 | Bỏ mũi tên thừa, làm rõ mô hình + chính sách → Bellman → giá trị; chuyển cách tổ chức thời lượng ra khỏi notes. |
| Mạch viết | trung bình | 07-02 | Vai trò tổng hợp, vào từ v/q, ra bài toán tối ưu: dùng lại ký hiệu cũ để không mở tuyến mới. Không áp dụng đề xuất đưa C1 vào ví dụ xe đua vì đó là hai ví dụ khác nhau. |

- Writer chỉnh sửa riêng `lec03-fix-07` vá notes sau đủ năm báo cáo; GLM, runtime đúng mô hình yêu cầu qua OpenRouter. Điều phối viên chỉnh tuần tự bốn slide, hai SVG, nhãn sơ đồ và ký hiệu giá trị ở phần 5 cho nhất quán. Không có hai tác tử ghi đồng thời.
- `lec03-final-07-math` hoàn tất bằng DeepSeek, xác nhận các định nghĩa và đáp án. Tái rà mạch cuối được thực hiện trên toàn tuyến 47 slide, bao gồm ranh giới 6→7 và kết bài.
- Tám lượt kiểm tra bốn slide ở 1280×720 và 390×844 đều đạt; hình cuối đã xem lại sau khi chuyển nhãn sang cạnh mũi tên. Không sửa CSS chung.

### Kiểm định toàn bài và quyết định cuối

- `lec03-whole-storyboard`: GLM, review-full, toàn bộ 47 slide, phân tích thiết kế, bản đồ chu trình và ánh xạ nguồn. Xác nhận 7 phần, 120 phút, mạch ví dụ → hình thức. Bác nhận định tổng 120+30 phút sai: thời lượng người dùng yêu cầu là 150 phút. Bác nhận định hai số hạng −0,25 trong quỹ đạo thứ hai bị lặp: một số là $(-1)(1/2)^2$, số còn lại là $(-2)(1/2)^3$; tổng đúng là −3,125.
- `lec03-whole-flow-retry`: GLM, review-full, toàn bộ mặt 47 slide và bản đồ chu trình, notes phần kết; không coi đây là rà toàn bộ notes hoặc layout. Lượt đầu hết ngân sách đầu ra; gói thử lại được thu hẹp, giữ toàn tuyến. Một cấu hình tắt reasoning bị API từ chối trước suy luận; đã dùng lại cấu hình mặc định, cùng mô hình và ngân sách. Bản hoàn tất không có lỗi nghiêm trọng hay chặn bàn giao.
- Ba đề xuất trong lượt mạch cuối được đối chiếu: (1) điều kiện $0\le\gamma<1$ đã có nguyên vẹn ở 04-08; bản trích văn bản mất đoạn sau dấu `<`, nên không sửa công thức đúng; (2) nhánh Study nhận −2 tới C3 có trong SVG 06-01/02 và notes, nên không thêm chữ lặp; (3) tổng thưởng ở Bài 02 đã được nhắc trong bản đồ/notes, không cần thêm câu chuyển lên mặt 03-03. Các ranh giới phần và kết bài được giữ sau đối chiếu.
- Sơ đồ C2 được dùng lại ở phần 5 và 6 có chủ ý: phần 5 lấy trung bình theo chính sách để tạo MRP; phần 6 ấn định hành động đầu để định nghĩa giá trị hành động. Hai lần dùng có chức năng khác nhau trong tuyến lập luận.
- Tự kiểm theo `no-ai-slop/eval.md`: văn phong học thuật trực tiếp; bỏ lời ca tụng, câu cảm thán, câu hỏi tu từ và chỉ dẫn cho người viết khỏi mặt slide/notes; giữ câu hỏi học tập và lời giải có nội dung. Rà theo Quill: mỗi khái niệm có tiên quyết, ví dụ và cầu nối; không tạo `quill.json`.
- Kiểm tra cấu trúc: 47 ID duy nhất, khớp storyboard; số slide theo phần là 6/6/6/9/7/9/4; đủ 47 notes, đường dẫn hợp lệ, SVG có title/desc và role, hình có alt. Cấu hình RevealJS đúng 1280×720, số trang, hash, controls edges và các plugin cục bộ. 260 biểu thức KaTeX ở mặt slide/notes phân tích thành công; Markdown dùng dấu đô la.
- Tính lại bằng phân số: tổng hai quỹ đạo −9/4 và −25/8; nghiệm ba trạng thái 560/641, −740/641, 0; thưởng cảm sinh tại C2 −3/2; giá trị xe đua 0, −6, 0; các giá trị hành động 1, −1, −2, −10; cận xác suất hấp thụ trong hai bước từ Cool là 1/8.
- Kiểm tra trình duyệt toàn bài: 94 lượt, đúng 47 ID ở hai khung 1280×720 và 390×844; không tràn nội dung, lỗi công thức, ảnh hỏng, lỗi JavaScript hoặc HTTP. Sau chỉnh nhãn/chữ phần 7 đã chạy lại tám lượt tương ứng. Đã duyệt ảnh toàn bộ các phần và kiểm tra bàn phím. Trên màn hình hẹp, RevealJS dùng chế độ cuộn và thu nhỏ slide.
- URL: `http://localhost:8765/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html`. Lệnh reloadserver với cổng là đối số vị trí gặp cổng đã được dùng; xác minh máy chủ hiện có phục vụ đúng thư mục kho rồi dùng máy chủ đó để kiểm tra.
- `index.html` cập nhật mô tả Bài 03 và chỉ giữ liên kết đến deck; không đặt liên kết planning. Giữ nguyên thẻ các bài khác.
- Hồ sơ Codex Slides: `20260919162357-b-i-03-qu-tr-nh-quy-t-nh-markov-h-s-ki-m-4hzc`. Đã lưu HTML, outline, storyboard, kế hoạch chi tiết và bảy ảnh tổng hợp. Đối chiếu byte xác nhận HTML/tài liệu đã lưu khớp bản cục bộ. Giới hạn: môi trường không có Codex in-editor Browser; hồ sơ dùng Design Files của bản RevealJS, không phải 47 trang dựng lại trong chế độ Play của Codex Slides. Kiểm tra tương tác trực tiếp thực hiện trên RevealJS cục bộ.

- Thử mở Design Files bằng Chromium: giao diện vẫn hiện một tệp tham chiếu cũ và hộp chọn độ phân giải, không hiện các ảnh đã được MCP liệt kê. Vì trạng thái giao diện không đồng bộ, chưa xác nhận được ảnh trong giao diện Codex Slides; không tuyên bố đã rà trực quan bằng Codex Slides. Bản RevealJS và toàn bộ ảnh được rà cục bộ như mô tả trên.

## Lượt đánh giá kế hoạch và viết lại — 20-09-2026

- Reader `lec03-v2-plan`: requested/observed `deepseek/deepseek-v4-flash-0731`, provider OpenRouter. Không chấp nhận báo cáo đầu làm kế hoạch triển khai: phần lớn sai ngôn ngữ, viện dẫn nhật ký thay cho kiểm tra thực tế.
- Đã thu hẹp gốc đọc còn một gói toàn tuyến và gọi lại `lec03-v2-plan-recheck` cùng mô hình. Báo cáo chỉ ra r/v_pi xuất hiện sớm, điều kiện kỳ vọng, dữ kiện quiz và câu hỏi cuối. Không áp dụng đề xuất thêm nhãn “định nghĩa sau”; không đảo ví dụ và định nghĩa. Điều phối viên sửa kế hoạch bằng việc gọi tên trước khi dùng và giữ ví dụ số trước công thức. Nhận xét mọi phần đều “giữ” mâu thuẫn với bảng sửa của reader đã được hợp nhất thành các quyết định cụ thể trong detailed-slide-plan.
- Đối chiếu trực tiếp 47 mặt slide và 47 notes; thông tin chỉ có trong notes không được coi là đã hiện trên mặt slide. Giữ nguồn PPTX28–58, bài tập hw02 số3/4/7/8, tất cả xác suất và phần thưởng.
- Kiểm tra giá GLM trước loạt writer theo README: [trang mô hình OpenRouter](https://openrouter.ai/z-ai/glm-5.3-flash), ngày 20-09-2026.

### Viết lại bảy phần và chọn nguồn công thức

- Người dùng yêu cầu công thức lấy từ giáo trình “Reinforcement Learning (Barton)”. Đã giải thích và dùng Richard S. Sutton và Andrew G. Barto, *Reinforcement Learning: An Introduction*, ấn bản 2, chương 3. Đọc bản đầy đủ 548 trang do [DTU lưu](https://www2.imm.dtu.dk/courses/02465/pensum/sutton2018.pdf), kiểm tra trang tên sách và trực tiếp xem các trang in 55, 58, 59. Không dùng bản nháp 2014–2015 tìm thấy ở Stanford làm nguồn chuẩn.
- Bảng truy nguyên ở outline và kế hoạch chi tiết ghi các phương trình (3.2)–(3.5), (3.8)–(3.9), (3.11)–(3.14), cùng các bài tập 3.12, 3.13, 3.17–3.19. Các dạng MRP, MRP cảm sinh và ma trận được gọi là trường hợp riêng hoặc hệ quả, không tự gán số phương trình trong sách. Đổi chỉ số thời gian của (3.2) thêm một đơn vị để thống nhất vòng tương tác. Dùng $p$ cho hạt nhân chung và $P$ cho ma trận; giải thích quan hệ với ký hiệu Bài 02 và quy ước tập trạng thái có kết thúc.
- Các hình sinh viên và xe đua vẫn theo PPTX, David Silver và Berkeley CS188. Bài tập theo hw02. Không gán những ví dụ này cho Sutton–Barto; không thêm thuật toán tối ưu hoặc code demo.
- Bảy writer `lec03-v2-write-01` đến `lec03-v2-write-07` chạy tuần tự trên bảy gói riêng, sau khi điều phối viên đánh giá và chỉnh plan của từng phần. Mỗi gói trả nội dung, notes và phân tích cách thể hiện cho từng slide. Đã tích hợp đủ 47 mục phân tích vào storyboard.

| Phần | Quyết định sau đánh giá plan | Kết quả triển khai và kiểm tra |
|---|---|---|
| 1 | Giữ tiêu đề bài và agenda trong phần 1; hình quỹ đạo trước mô hình xác suất. | Khôi phục nguồn bị writer bỏ; giữ sáu slide và mở phần ở vị trí thứ ba. |
| 2 | Từ cạnh chuyển tới ma trận, rồi cộng xác suất bằng số trước công thức phân phối. | Làm rõ phân phối đầu 0,5 tại C1 và 0,5 tại FB; kết quả FB bằng 0,7. Giữ nhãn Pub là giải trí; plan và hình dùng cùng ví dụ. |
| 3 | Thưởng từng bước trước $r(s)$; hai tổng thưởng trước $v(s)$. | Bỏ ký hiệu xuất hiện sớm và lời lặp. Giữ phân biệt thưởng ngẫu nhiên, thưởng trung bình, tổng thưởng và giá trị. |
| 4 | Tách tổng → tuyến tính → kỳ vọng lặp → dùng Markov → hệ → nghiệm. | Sửa giải thích khả tích thành kỳ vọng trị tuyệt đối hữu hạn, giữ đầy đủ suy diễn. Chứng minh khả nghịch nêu rõ $D=\max_i\lvert d_i\rvert$ và $\gamma<1$. |
| 5 | Ví dụ hai hành động trước hạt nhân, chính sách và phép gộp thành MRP. | Phân biệt MDP năm trạng thái với MRP bảy trạng thái. Thêm $r(s,a)$ từ (3.5) trước phép lấy trung bình theo chính sách. Chuẩn hóa $p/P$; rút caption để slide 05-06 không tràn. |
| 6 | Ấn định hành động đầu trước $q_\pi$; suy ra lần lượt ba quan hệ và Bellman. | Chuẩn hóa dấu nháy trong công thức/notes. Sửa tham chiếu của Bellman cho $q$ thành bài tập 3.17, tr.61, mục 3.5. Giữ đủ bước tính và quy ước thưởng xe đua. |
| 7 | Thu hồi bài toán tính giá trị từ mô hình và chính sách; bài tập và tự kiểm cuối. | Bỏ chỉ dẫn cho người viết khỏi notes. Câu hỏi cuối dùng lại điều kiện $\gamma=1$, không thêm khái niệm mới. |

### Bằng chứng chạy các worker của lượt viết lại

Đã kiểm tra 21 kết quả cầu nối hoàn tất, tất cả có `requested_model=observed_model`, `provider=OpenRouter`; không dùng lời tự khai trong báo cáo làm bằng chứng mô hình. Các worker đọc và rà đều chỉ đọc; writer chỉ ghi trong gói được giới hạn. Không có hai writer ghi đồng thời.

| Worker | requested_model = observed_model | Hồ sơ / phạm vi |
|---|---|---|
| `lec03-v2-plan`, `plan-recheck` | `deepseek/deepseek-v4-flash-0731` | Reader; toàn tuyến và gói thu hẹp để làm lại kế hoạch. |
| `lec03-v2-write-01`…`07` | `z-ai/glm-5.3-flash` | Writer; một phần mỗi tiến trình, chạy tuần tự. |
| `lec03-v2-fix-quality` | `z-ai/glm-5.3-flash` | Writer; sửa giải thích khả tích và chỉ dẫn còn lọt trong notes. |
| `lec03-v2-review-student`, `review-academic`, `review-flow` | `z-ai/glm-5.3-flash` | Ba reviewer độc lập, `review-full`, `--no-tools`. |
| `lec03-v2-review-rl`, `review-math` | `deepseek/deepseek-v4-flash-0731` | Hai reviewer độc lập, `review-full`, `--no-tools`. |
| `lec03-v2-revise-reviews-retry` | `z-ai/glm-5.3-flash` | Writer chỉnh sửa riêng sau năm báo cáo; hai tệp notes HTML. |
| `lec03-v2-final-math`, `final-rl` | `deepseek/deepseek-v4-flash-0731` | Tái rà cụm công thức, giả thiết và nguồn đã sửa. |
| `lec03-v2-final-flow` | `z-ai/glm-5.3-flash` | Tái rà mạch tại các cụm và ranh giới bị ảnh hưởng. |
| `lec03-v2-storyboard-retry`, `storyboard-final` | `z-ai/glm-5.3-flash` | Rà storyboard toàn tuyến, rồi rà lại các mục vừa đồng bộ. |

Năm báo cáo toàn bài nhận cùng 47 mặt slide và 47 notes, kèm giả thiết, số liệu và bảng nguồn. Chỉ bỏ các đoạn nguồn lặp để giữ gói trong ngân sách; không gọi đó là kiểm tra hình ảnh. Ba reviewer GLM và hai reviewer DeepSeek chạy ở năm tiến trình riêng.

Writer chỉnh sửa đầu `lec03-v2-revise-reviews` thất bại do sửa JSON có chuỗi LaTeX escape sai; không dùng kết quả đó. Khôi phục dữ liệu từ bản HTML hợp lệ, thu hẹp đầu ra thành hai tệp HTML notes rồi gọi lại cùng mô hình. Một lần xét duyệt lệnh hết hạn trước khi thực thi; lần thử lại được chấp nhận và hoàn tất. Gói storyboard đầu vượt giới hạn ký tự trước khi gọi API; đã thu hẹp một lần từ hơn 60 nghìn xuống khoảng 50 nghìn ký tự, giữ đủ 47 slide. Không tăng timeout mặc định hoặc đổi mô hình ngầm.

### Năm báo cáo độc lập và quyết định sau đối chiếu

#### Góc nhìn sinh viên

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa và quyết định |
|---|---|---|---|---|
| trung bình | 05-03 | Cầu nối thưởng trung bình theo hành động chưa hiện rõ. | Có hạt nhân chung và sau đó có $r^\pi$, thiếu dòng $r(s,a)$. | Đã thêm công thức từ (3.5) lên mặt slide và giải thích bằng ví dụ C2 trong notes. |
| nhẹ | 02-05 | Phân phối đầu dễ bị đọc thành kết quả bước tới. | Câu dẫn cũ chỉ ghi “Ví dụ: 50%…”. | Đã gọi rõ “Phân phối ban đầu”. |
| nhẹ | 04-03/09, 05-07, 06-09, 07-04 | Một số nhãn notes, chỉ dẫn viết và cách gọi thời gian còn thừa. | “sai sót thường gặp khi viết lại dòng 3”, nhãn “Đáp án.”. | Bỏ lời biên tập, đi thẳng vào phép giải và câu trả lời; dùng kỳ vọng số bước đến kết thúc khi cần chính xác. |
| nhẹ | 05-03 | Dấu prime không nhất quán. | Chuỗi LaTeX dùng `s\prime`. | Chuẩn hóa thành `s'`; không chấp nhận giải thích của reviewer rằng nó làm ký hiệu $P$ thành $P'$. |

#### Chuyên gia Học tăng cường

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa và quyết định |
|---|---|---|---|---|
| nghiêm trọng | 06-06 | Sai tham chiếu mục sách cho Bellman của $q$. | Writer tự thêm “mục 3.6”; công thức thuộc bài tập 3.17 trong mục 3.5. | Đã sửa thành bài tập 3.17, tr.61; không gán nhãn phương trình (3.17). |
| không áp dụng | 06-07 | Reviewer cho rằng nguồn Bellman trạng thái sai. | Dòng giữa đúng (3.14); dòng cuối là dạng MRP cảm sinh, đã ghi là hệ quả. | Giữ công thức đúng và bảng truy nguyên; không đổi dòng cuối thành số phương trình của sách. |
| trung bình | 05-03 | Cần nêu rõ miền hữu hạn và bộ ký hiệu. | Miền thưởng trước đó chỉ có trong notes. | Mặt slide nêu $\mathcal R$ hữu hạn, bộ MDP dùng $p$; giải thích tập trạng thái kết thúc trong notes. |
| không áp dụng | 03-03, 04-05 | Reviewer nói điều kiện thưởng bị chặn không có trong sách và MRP thiếu nguồn trường hợp riêng. | Trang in 55, ngay sau (3.8), có điều kiện bị chặn; notes MRP đã ghi chuyên biệt từ (3.14). | Giữ các phát biểu đúng; đối chiếu trực tiếp trang sách thay vì thêm cảnh báo nguồn sai. |

#### Độ chính xác toán học

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa và quyết định |
|---|---|---|---|---|
| không áp dụng / trung bình | 04-08 | Reviewer gọi phép lấy max là sai; phần nhắc điều kiện có thể rõ hơn. | Với mọi $i$, $\lvert d_i\rvert\le\gamma D$ thì lấy max vẫn đúng. | Bác kết luận sai logic; viết rõ $D=\max_i\lvert d_i\rvert$, $D\le\gamma D$, và $\gamma<1$ để kết luận $D=0$. |
| nhẹ | 04-08 | Cần giải thích hàng hấp thụ trong $I-P$. | Hàng đó bằng 0 khi trạng thái tự lặp xác suất 1. | Đã bổ sung trong notes, phân biệt với $I-\gamma P$ khi $\gamma<1$. |
| không áp dụng | 05-06 | Reviewer nêu “thiếu gamma” trong $r^\pi$ nhưng cũng xác nhận công thức đúng. | $r^\pi$ là thưởng trung bình một bước; gamma chỉ đặt trước giá trị tương lai. | Không thêm hệ số sai. Ví dụ −1,5 và lời giải thích một bước đã đủ. |
| nhẹ, không áp dụng | 06-08 | Đề nghị thêm phép giải đầy đủ hệ xe đua. | Hệ và nghiệm đã có trong notes; mặt slide ghi rõ giá trị là dữ kiện. | Giữ nhiệm vụ áp dụng công thức $q$; điều phối viên tính lại hệ và nghiệm bằng phân số. |

#### Phản biện học thuật và giảng dạy

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa và quyết định |
|---|---|---|---|---|
| trung bình | 05-03 | Thiếu cầu nối từ thưởng MRP sang MDP. | $r(s,a)$ chưa hiện trước $r^\pi$. | Đã thêm như quyết định của vai sinh viên. |
| trung bình, không áp dụng | 05-02/05 | Có thể nhầm thưởng của hai đặc tả sinh viên. | Reviewer đề nghị thêm câu giải thích trên mặt slide. | Caption đã nói rõ MDP 5 trạng thái khác MRP 7 trạng thái; hình ghi thưởng trên cạnh, notes nêu các khác biệt. Không thêm câu lặp. |
| trung bình, không áp dụng | 06-08 | Đưa nghiệm cho sẵn trước phép tính có thể bị hiểu là thiếu derivation. | Mặt slide ghi “Đã cho”; nhiệm vụ là tính giá trị hành động, hệ Bellman ở notes. | Giữ đúng nhiệm vụ vận dụng sau các slide derivation 06-04…07; không dồn thêm hệ lên trang xe đua. |
| nhẹ | 02-04, 04-07, 07-03 | Kiểm tra bảng, nghiệm và truy nguyên nguồn. | Reviewer chỉ có văn bản, không thấy bố cục bảng. | Đã kiểm tra bảng qua ảnh; tính lại nghiệm; nguồn công thức có trong từng nhóm notes và bảng Markdown, không chỉ ở cuối bài. |
| không áp dụng | 06-03/06 | Đề nghị nhắc lại quy ước $q$; đồng thời nhận xét mục 3.6 đúng. | Quy ước hành động đầu có trên mặt và notes; mục 3.6 là tham chiếu sai. | Giữ quy ước, sửa nguồn như trên; không chấp nhận lời xác nhận nguồn thiếu kiểm chứng. |

#### Kết nối và mạch viết

| Mức độ | Trang chiếu | Vấn đề | Bằng chứng | Đề xuất sửa và quyết định |
|---|---|---|---|---|
| trung bình, không áp dụng | 02-06 | Ma trận mới ở quiz bị coi là khái niệm mới. | Vai trò: vận dụng đọc ma trận; vào từ ma trận 7 trạng thái; ra ma trận nhỏ dùng giải hệ ở 04-06. | Đây là dữ kiện mới của cùng khái niệm, không phải kiến thức mới. Notes có câu nối; giữ nhiệm vụ kiểm tra. |
| trung bình, không áp dụng | 06-08 | Cận 1/8 chỉ nằm trong notes. | Vai trò: áp dụng $q$; vào từ quan hệ Bellman; ra câu hỏi tính tại Warm. | Giữ chứng minh điều kiện hữu hạn trong notes để không tranh luận điểm với phép tính $q$ trên mặt slide. Điều kiện chung đã có ở 04-08. |
| nhẹ | 05-03, 06-06 | Ký hiệu và dấu nháy không thống nhất. | Vai trò: định nghĩa mô hình rồi thế quan hệ $v/q$; lỗi dấu gây nhiễu kết nối. | Đã chuẩn hóa $p/P$, `s'`, `a'`; không thay thứ tự lập luận. |
| nhẹ, không áp dụng | 05-03 | Miền gamma gồm 1 trong khi phép nghịch đảo đòi nhỏ hơn 1. | Vai trò: xác định mô hình; vào từ điều kiện giá trị hữu hạn; ra chính sách. | Đây là hai phạm vi khác nhau, đã được phân biệt ở 04-08 và notes05-03; không thu hẹp sai định nghĩa MDP. |

### Tái rà và kiểm định storyboard

- `lec03-v2-final-math`, `final-rl`, `final-flow` rà lại các cụm 02-03…06, 04-06…09, 05-01…07, 06-04…08 và bản đồ ranh giới. Đã xác nhận các công thức, chứng minh với $D$, nguồn bài tập 3.17, miền ký hiệu và các cầu nối. Không còn lỗi bắt buộc sau đối chiếu.
- `lec03-v2-storyboard-retry` rà đủ 47 mục plan, mặt slide và phân tích. Xác nhận bảy phần, thứ tự tiêu đề–agenda–mở phần, thời lượng 120 phút và chu trình học tập. Phát hiện đúng: mô tả phân phối đầu ở 02-05 chưa khớp mặt slide; analysis05-03 dùng $P$ trong bộ MDP; analysis06-08 gọi nhầm C2. Đã đồng bộ lần lượt về phân phối 0,5/0,5, hạt nhân $p$ và trạng thái Cool.
- Không áp dụng gợi ý đổi “tổng thưởng khả tích” tại04-04: đây là thuật ngữ đúng và notes đã định nghĩa bằng kỳ vọng trị tuyệt đối hữu hạn. Không coi lời xác nhận mục3.6 của reviewer là bằng chứng; nguồn đã kiểm trực tiếp. Nhận xét SVG chưa xem được chỉ là giới hạn của gói, được bù bằng kiểm tra trực quan của điều phối viên.
- `lec03-v2-storyboard-final` rà lại các mục vừa đồng bộ, hai slide lân cận mỗi phía còn có trong phần và ranh giới liên quan. Xác nhận ba điểm khớp, không có lỗi cao/trung bình. Bỏ dấu ngoặc thừa trong analysis. Không chấp nhận câu bên lề của reviewer gọi Pass là hấp thụ: ma trận thực tế có Pass→Sleep; chỉ Sleep tự lặp. Không sửa ma trận đúng.

### Kiểm định cuối của bản viết lại theo Sutton–Barto

- Cấu trúc: 47 ID duy nhất, 47 notes, bảy section ngoài với 6/6/6/9/7/9/4 slide; outline, storyboard và kế hoạch khớp từng ID. Có bảy slide mở phần và bảy quiz đánh số. Toàn bộ công thức Markdown dùng dấu đô la.
- 475 biểu thức ở mặt slide và notes qua bộ phân tích KaTeX nghiêm ngặt, không lỗi. Kiểm tra các phép tính bằng phân số: hai tổng −9/4 và −25/8; nghiệm ba trạng thái 560/641, −740/641, 0; thưởng cảm sinh tại C2 −3/2; giá trị xe đua 0, −6, 0; bốn giá trị hành động 1, −1, −2, −10; cận kết thúc trong hai bước 1/8.
- Kiểm tra trình duyệt bao phủ 94 cặp slide/khung nhìn ở 1280×720 và 390×844, đúng từng ID. Lượt đầu phát hiện tràn ở05-06; đã rút caption và kiểm lại toàn phần5. Phần2 được kiểm lại sau chỉnh câu dẫn. Bản cuối không có tràn, lỗi công thức, ảnh hỏng, lỗi HTTP hoặc JavaScript; bàn phím hoạt động. Đã xem bảy ảnh tổng hợp bao phủ cả47slide, cùng ảnh riêng các trang vừa sửa. Không coi kiểm tra văn bản của reviewer là kiểm tra pixel.
- Giữ 23 lượt dùng hình từ22SVG đã vẽ lại, mọi đường dẫn hợp lệ, có mô tả thay thế. Không có raster hoặc ngoại lệ mới; không sửa CSS chung. Dùng máy chủ hiện có tại `http://localhost:8765/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html`; cấu hình và plugin RevealJS cục bộ đúng mẫu. Thẻ Bài03 trong index vẫn liên kết duy nhất tới HTML, không liên kết planning.
- Tự kiểm theo `no-ai-slop/eval.md`: giữ thuật ngữ và giọng học thuật trực tiếp; cắt câu dẫn rỗng, câu lặp, nhãn biên tập và chỉ dẫn cho người viết trên mặt/notes. Giữ các cảnh báo toán học có nội dung và câu hỏi học tập. Không thay chúng bằng khẩu hiệu hoặc câu hỏi tu từ. Các bước kiểm về giữ nghĩa, từ vựng, nhịp câu, độ cắt, chủ thể, dẫn nguồn và đọc thành lời đều đạt; kết quả chỉnh được lưu trực tiếp trong deck.
- Rà theo Quill: tuyến tương tác → quy luật chuyển → thưởng và giá trị → Bellman → thêm hành động và chính sách → đánh giá hành động → tổng hợp. Từng phần nhận tiên quyết từ phần trước và tạo đầu ra cho phần sau; không tạo `quill.json`.
- Codex Slides: đã tải bản HTML mới và bảy ảnh kiểm định mới vào hồ sơ `20260919162357-b-i-03-qu-tr-nh-quy-t-nh-markov-h-s-ki-m-4hzc`. Đọc lại `uploaded/lecture-03-qua-trinh-quyet-dinh-markov-2.html` xác nhận khớp toàn bộ 59.548 ký tự với bản cục bộ. Công cụ upload trả trường `file` cũ dù danh sách `files` có bản mới; đã chọn đúng đường dẫn mới khi đọc lại.
- Giới hạn Codex Slides còn tồn tại: không có Codex in-editor Browser trong phiên. Thử lại bằng Chromium, giao diện vẫn chỉ hiện một tệp tham chiếu cũ và hộp chọn độ phân giải, không hiện ảnh mới mặc dù MCP đã lưu. Vì vậy không tuyên bố đã rà trực quan trong Codex Slides; kiểm tra hình, công thức, layout và tương tác hoàn tất trên RevealJS cục bộ. Các tài liệu lập kế hoạch được lưu cùng hồ sơ sau khi đồng bộ cuối.
- Lưu mỗi phần vào một commit riêng; không push. Các thay đổi chỉ thuộc Lecture03 và tài liệu quy trình của bài.

## Lập lại storyboard trực tiếp, không dùng sub-agent — 20-09-2026

- Yêu cầu mới: lập lại các phần chính của Lecture 03 theo Sutton–Barto, ưu tiên mạch sư phạm cho sinh viên năm 3; nêu thứ tự mạch trước chi tiết từng slide; ví dụ cụ thể trước hình thức hóa; tiêu đề mở từng phần, riêng phần 1 là tiêu đề bài; lưu storyboard Markdown mới. Đã thực hiện trực tiếp trong phiên chính. Yêu cầu không dùng sub-agent của lượt này được ưu tiên hơn quy trình nhiều worker mặc định; không gọi OpenRouter hoặc tác tử con.
- Sản phẩm: [storyboard-mdp-replanned.md](storyboard-mdp-replanned.md). Tệp gồm bảy phần, 50 slide dự kiến, bản đồ tiên quyết, nguồn công thức, đặc tả ví dụ, mạch trước chi tiết của từng phần, kế hoạch hình, câu nối, câu hỏi và đáp án, ánh xạ nguồn, ghi chú chứng minh và kết quả tự rà. Bản HTML hiện tại và storyboard triển khai của nó không được sửa trong lượt lập kế hoạch.
- Thay đổi cấu trúc: robot thu gom lon của SB ví dụ 3.3 là ví dụ xuyên suốt; giới thiệu MDP trực tiếp từ bài toán có quyết định; chuyển chuỗi Markov/MRP về sau phép cố định chính sách. Dùng một mô hình hai trạng thái để xây bảng xác suất, tổng thưởng, chính sách, v/q, Bellman và hệ giá trị. Phần 1 chỉ có tiêu đề bài, agenda rồi vào ví dụ; không thêm một trang tiêu đề phần 1 riêng.
- Nguồn đã đọc: SB bản 2, chương 3, các phương trình (3.1)–(3.5), (3.7)–(3.14), ví dụ 3.3, bài tập 3.12/13/17/18/19; xem trực tiếp trang in 52 để xác minh robot, các nhánh và thưởng cứu hộ. Đã trích đọc PPTX28–58 và hw02. Dùng lại PDF bản đầy đủ tại DTU đã xác minh trong lượt trước; không dựa vào lời tự khai của worker.
- Các tham số số học và giả thiết thưởng cố định trên nhánh được ghi rõ là lựa chọn của người soạn. Bản gốc cho thưởng kỳ vọng; không suy ra toàn bộ phân phối thưởng chỉ từ kỳ vọng. Hết pin khi Tìm nhận −3 rồi được cứu về H; không cộng thưởng Tìm, không kết thúc nhiệm vụ. Chính sách minh họa: H luôn Tìm, L chọn Chờ/Sạc mỗi 1/2, gamma=1/2; không giả định tối ưu.
- Tính lại bằng phân số: ma trận cảm sinh có hai hàng (1/2,1/2), thưởng trung bình (2,1/2); giá trị H=13/4, L=7/4. Các q theo thứ tự H–Tìm, H–Chờ, L–Tìm, L–Chờ, L–Sạc là 13/4, 21/8, 3/4, 15/8, 13/8. Trung bình tổng của hai bước đầu từ H là 21/8, không phải giá trị toàn tương lai. Hai đoạn ba bước có tổng chiết khấu 3/2 và 7/4. Đã kiểm tra lại từng phương trình bằng thế nghiệm.
- Rà theo Quill: từng phần có chức năng và đầu ra cho phần sau; các khái niệm có dữ kiện hoặc thí nghiệm chuẩn bị trước. Bellman tách thành đại số trên quỹ đạo, kỳ vọng theo hành động, kỳ vọng theo phản hồi, điểm dùng Markov, quan hệ v/q và phép thế. Không tạo quill.json. Tự biên tập theo no-ai-slop và eval.md; chỉ dẫn thiết kế nằm trong trường quy trình, không coi là lời giảng.
- Kiểm tra cấu trúc: số trang 7/7/6/8/10/8/4, tổng 50 ID duy nhất. Thời lượng 12/18/14/17/26/25/8, tổng 120 phút; 30 phút chữa hw02 tách riêng. Bảy phần có mạch trước slide chi tiết, tiêu đề mở đúng và câu hỏi đánh số cuối phần. 451 biểu thức toán Markdown qua KaTeX nghiêm ngặt, không lỗi hoặc dấu đô la chưa đóng; git diff --check đạt.
- Giới hạn kiểm định: đây là kế hoạch, không phải một deck mới đã render. Chưa tạo 12 SVG dự kiến, chưa chạy kiểm tra hiển thị hoặc Codex Slides cho tuyến mới; không lấy kết quả của deck 47 slide cũ làm bằng chứng. Khi triển khai cần cập nhật đồng bộ HTML, outline và storyboard triển khai, rồi kiểm tra toàn bộ hiển thị.
- Đã commit riêng bảy phần: 55b272d, ea026b2, b965a06, cd00e52, ed80378, fd73660, de9ecda. Các bổ sung ánh xạ nguồn, ghi chú và kiểm định cuối được lưu ở commit kế tiếp. Không push.


## Viết lại deck theo robot — quyết định trước triển khai (20/09/2026)


- Đã đọc báo cáo reader lập kế hoạch và yêu cầu làm lại vì sai ngôn ngữ, chia vai rà soát theo phần. Lượt hai vẫn pha tiếng Romania; không đưa nguyên văn vào planning. Chỉ tiếp nhận các phân tích có thể tự kiểm, điều phối viên viết lại quyết định tiếng Việt.
- Giữ 7 phần và 50 slide. Giữ Bellman q ở cuối phần 5 để hoàn tất phép thế từ hai quan hệ v–q; không chuyển sang phần 6.
- Chuyển 4 phút từ phần 6 sang phần 5. Phần 5: 1/3/3/3/4/4/2/3/4/3 = 30 phút; phần 6: 1/2/3/3/3/3/3/3 = 21 phút. Tổng bài 120 phút. Phần 6 chỉ giải hệ bằng trừ/thế, không dạy thuật toán khử hoặc lặp.
- Phần 1: gắn chỉ số vào một phản hồi đã xảy ra trước định nghĩa lịch sử/Markov. Hai lịch sử hội tụ về L; pin đủ là giả thiết, nêu phản ví dụ vị trí trong đáp án.
- Phần 2: cây phản hồi trước bảng; bảng trước ký hiệu p. Bảng chỉ bảy hàng, không đặt cạnh đồ thị tổng thể. Thưởng trung bình −1/2 khác các điểm có thể nhận 2 và −3.
- Phần 3: dải thưởng cùng trục thời gian trước hai công thức tổng; phân biệt đoạn ba bước và lượt kết thúc. Cận hữu hạn bảo đảm các phép kỳ vọng phần 5.
- Phần 4: bảng lựa chọn trước pi, cây hai bước trước v, thí nghiệm hành động đầu trước q. Trung bình hai bước21/8 chưa là giá trị13/4.
- Phần 5: tách đại số, hai tầng kỳ vọng, rồi mới dùng Markov. Công thức dài xuống dòng; không thu nhỏ cả trang. Gắn rõ từng hệ số1/2 là xác suất hay chiết khấu.
- Phần 6: giải hệ cụ thể trước MRP và ma trận. q của hành động không được chính sách chọn vẫn có nghĩa theo thí nghiệm đã định nghĩa.
- Phần 7: thu hồi bài toán robot, xác định đầu vào/đầu ra và giới hạn đánh giá chính sách; bài tập nối nguồn hw02, không thêm demo.
- Quy trình: reader ánh xạ nguồn; một writer cho mỗi phần, chạy tuần tự; reader kiểm định storyboard riêng; năm reviewer độc lập theo góc nhìn sinh viên/RL/toán/phản biện giảng dạy/mạch viết, mỗi vai có bảng bao phủ toàn 50 slide; correction writer riêng sau khi đủ năm báo cáo; rà toán/mạch lại theo vùng thay đổi. Kiểm tra cuối bằng KaTeX và RevealJS ở1280×720 và390×844.

Reader lập kế hoạch và reader nguồn đều trả `requested_model=observed_model=deepseek/deepseek-v4-flash-0731`, `provider=OpenRouter`. Lượt lập kế hoạch thứ hai sửa phân công nhưng vẫn sai ngôn ngữ; không dùng nguyên văn báo cáo. Reader nguồn xác nhận ánh xạ và vị trí công thức, song cũng pha ngôn ngữ và nhận nhầm ma trận vào danh mục hình; điều phối viên giữ ma trận bằng KaTeX. Đã tự đối chiếu bản trích PPTX 28–58 và giáo trình, kể cả hình robot tr.52 đã kiểm ở lượt lập storyboard. Kết quả rà nguồn này không phải kiểm định HTML/SVG mới.

Phạm vi ánh xạ: PPTX28→01-01;29→01-05/06;30,34→06-05/06;36–38,40–43→03-02…05 (đổi ví dụ);39,53→04-04…07;44–46,56–57→05-01…09 (tách suy diễn);47–48→06-02…07;49→02-02…06;52→04-02/03;58→07-03. Ví dụ sinh viên/xe ở31–33,35,50–51,54–55 được thay bằng robot xuyên suốt theo yêu cầu viết lại. Các trang kiểm tra và cầu nối được thêm theo storyboard. Số thưởng/xác suất và chính sách robot là lựa chọn minh họa; thưởng cố định trên từng nhánh là giả thiết bổ sung.

Đã kiểm tra trang mô hình GLM hiện hành tại [OpenRouter](https://openrouter.ai/z-ai/glm-5.3-flash) trước lượt writer/reviewer; bằng chứng chọn mô hình thực thi sẽ lấy từ JSON cầu nối, không từ lời tự khai của worker.

### Phần 1 — triển khai và kiểm tra cục bộ

Đã thay deck cũ bằng phần đầu của deck robot; các phần còn lại đang được viết, không giữ xen kẽ slide cũ. Bảy slide L03R-01-01…07 có tiêu đề, nội dung bài học, ví dụ robot, một bước tương tác, hai lịch sử, định nghĩa Markov và kiểm tra. Ba SVG mới mô tả lựa chọn, phản hồi một bước và hai lịch sử; công thức giữ bằng KaTeX.

Writer: hai lượt `z-ai/glm-5.3-flash`, requested=observed, provider OpenRouter. Bản đầu bị loại: Chờ H→L sai mô hình, LaTeX trong SVG không render, thiếu nguồn và nhiều chữ trên trang đầu. Đã yêu cầu worker sửa; điều phối viên tiếp tục chuyển nguồn vào notes, dựng lại cặp phản hồi trong cùng hộp, vẽ đúng mức pin thấp, xuống dòng công thức Markov và biên tập no-ai-slop. Không đưa lời chỉ dẫn soạn vào notes.

Kiểm tra: đủ7ID/7notes/3SVG; 19 biểu thức KaTeX hợp lệ; Chromium14 lượt (7slide×1280×720/390×844), không tràn, lỗi toán, ảnh hỏng, lỗiJS/HTTP. Đã xem ảnh ghép cả7slide. Đây là kiểm tra phần1; năm lượt rà độc lập toàn bài sẽ thực hiện khi đủ bản nháp50slide.

### Kiểm định storyboard độc lập

Reader `deepseek/deepseek-v4-flash-0731` (requested=observed, provider OpenRouter) đã đọc đủ 50 mục của storyboard. Báo cáo xác nhận thứ tự ký hiệu, thí nghiệm q khi xác suất hành động bằng0, hai tầng kỳ vọng trước bước Markov, MRP sau chính sách và các phép tính số. Không có lỗi chặn. Mức trung bình: bảng tự kiểm cuối còn thời lượng26/25 cũ; đã đổi30/21 cho khớp từng slide. Mức nhẹ: reviewer không tự xác minh được451biểu thức của lượt kiểm Markdown cũ; đây là bằng chứng lịch sử của lượt lập kế hoạch, không thay cho kiểm KaTeX HTML hiện tại. Báo cáo này chưa kiểm bản HTML/SVG, được tách với năm vai rà bản nháp sau cùng.

### Phần 2 — triển khai và kiểm tra cục bộ

Đã thêm7slide L03R-02-01…07: mở phần, cây phản hồi, bảng7nhánh, định nghĩa hạt nhân chung, xác suất chuyển/thưởng trung bình, thành phần MDP, câu hỏi kiểm tra. HaiSVG mới; bảng và công thức làHTML/KaTeX. Writer `z-ai/glm-5.3-flash` (hai lượt, requested=observed, OpenRouter). Bản đầu bị loại vì cộng nhầm trọng số của các trạng thái đích khác nhau, gọi sai “quy trình”, mở đầu nhắc sai mẫu trước và đặt công thức rộng trong nửa trang. Đã gọi sửa; điều phối viên tự kiểm lại7nhánh, dựng lại hình hai cây, làm rõ hành động H–Sạc không hợp lệ, chuẩn hóa tên phần, nguồn trong notes và biên tập câu văn.

Kiểm tra lũy kế14ID/14notes/5SVG;62biểu thức KaTeX hợp lệ. Phần2:14lượt Chromium ở1280×720 và390×844, không tràn, lỗi toán, hình hỏng, JS/HTTP. Đã xem ảnh ghép7slide và trang câu hỏi riêng. Năm rà soát độc lập chưa thực hiện vì bản nháp toàn bài đang được soạn.

### Phần 3 — triển khai và kiểm tra cục bộ

Đã thêm6slide L03R-03-01…06 về thưởng từng bước, nhiệm vụ có kết thúc/tiếp diễn, hai đoạn thưởng, tổng hữu hạn/vô hạn, cận tổng và câu hỏi kiểm tra;4SVG mới. Hai lượt writer `z-ai/glm-5.3-flash`, requested=observed, OpenRouter. Bản đầu bị loại vì nói thưởng0đệm thuộc lượt sau và mô tả dãy0,2,2 như kết quả tất yếu của hành động. Sau lượt sửa, điều phối viên dựng lại hình để lượt đi đến đích tách khỏi robot tiếp diễn; sửa chỉ số các số hạng đệm thành k≥T−t, giải thích cứu hộ là phản hồi môi trường, đưa giả thiết bị chặn lên mặt slide và giữ ví dụ hình học trước cận tổng quát.

L03R-03-04 từng tràn ở1280×720: chuyển hai trường hợp sang hai cột, hiện lần lượt, giữ nguyên cỡ chữ và đủ công thức. Ghi chú giải thích quy ước kết thúc; dãy ba thưởng chỉ là đoạn minh họa, không kết luận chính sách tối ưu.

Kiểm tra lũy kế20ID/20notes/9SVG;132biểu thức KaTeX hợp lệ. Rà lại12lượt Chromium của cả phần3 sau sửa, không tràn/lỗi toán/ảnh hỏng/JS/HTTP. Đã xem ảnh ghép6slide. Các thay đổi toán và ranh giới phần sẽ nằm trong gói rà độc lập toàn bài.


### Phần 4 — triển khai và kiểm tra cục bộ

Đã thêm8slide L03R-04-01…08: lựa chọn hành động, bảng chính sách, phân phối chính sách, trung bình hai bước, giá trị trạng thái, thí nghiệm hành động đầu, giá trị hành động, câu hỏi kiểm tra. NămSVG mới. Writer GLM hai lượt, `requested_model=observed_model=z-ai/glm-5.3-flash`, `provider=OpenRouter`. Bản đầu có lỗi xác suất nhánh và cây không đúng chính sách; đã gọi sửa. Điều phối viên dựng lại cây hai tầng và cây hai bước: H chỉ Tìm, L chọn Chờ/Sạc mỗi1/2, kết quả môi trường giữ đúng bảng. Ba nhóm tổng hai bước có xác suất1/2,1/4,1/4 và kỳ vọng21/8; chưa phải giá trị toàn tương lai. Thí nghiệm q chỉ ép hành động đầu, kể cả khi chính sách cho hành động đó xác suất0.

Kiểm tra lũy kế28ID/28notes/14SVG,194biểu thức KaTeX hợp lệ; mọi nhãn SVG nằm trong viewBox. Phần4 qua16lượt Chromium ở1280×720/390×844, không tràn, lỗi toán, ảnh hỏng hoặc lỗiJS/HTTP. Rà ảnh phát hiện hai nhãn tiêu đề cây chồng lấn; đã rút gọn/bỏ nhãn lặp và kiểm tra lại. Năm lượt rà độc lập phần4–7 sẽ thực hiện trên góiB khi có đủ bản nháp.

### Năm báo cáo độc lập — gói A (phần 1–3)

Phạm vi: toàn bộ nội dung, notes và nhãn/mô tả9SVG của20slide L03R-01-01…L03R-03-06; kèm bản đồ cả50slide, dữ kiện robot và bảng nguồn. Mỗi vai chạy tiến trình reviewer riêng, `review-full --no-tools`; chỉ góiA đã được rà, chưa coi là rà toàn deck. Bằng chứng runtime: requested=observed, provider OpenRouter; sinh viên/mạch viết dùng `z-ai/glm-5.3-flash`, RL/toán/phản biện giảng dạy dùng `deepseek/deepseek-v4-flash-0731`.

| Vai | Mức độ và slide | Vấn đề / bằng chứng | Quyết định |
|---|---|---|---|
| Sinh viên | Nhẹ,02-04 | Cho rằng số thời gian trong nguồn (3.2) không khớp notes. | Không sửa: đã xem trực tiếp trang in48/PDF70; sách dùng t−1,t, bài dùng t,t+1, là đổi chỉ số hợp lệ. Reviewer GLM đã rút nhận xét sau lượt `recheck` với trang gốc. |
| Sinh viên | Nhẹ,02-03 và các câu hỏi | Bản trích tuyến tính không thể hiện rowspan; đáp án chỉ trong notes. | Bảng HTML thực tế đã xem và đúng; đáp án trong notes đúng yêu cầu. Không có yêu cầu xuất PDF kèm đáp án. |
| RL | Nghiêm trọng theo reviewer,02-03 | H–Sạc không có hàng; giới hạn hành động mới giải thích trong notes. | Bổ sung nhãn ngắn trên mặt slide; đây là làm rõ miền hợp lệ, không đổi mô hình. |
| RL | Nghiêm trọng theo reviewer,03-04 | Có thể nhầm G_T=0 với thưởng cuối bằng0. | Công thức và notes đã đúng: G_t bắt đầu sau t, R_T có thể khác0. Rút gọn câu giải thích để nhìn rõ hơn; không sửa chỉ số đã kiểm. |
| RL | Trung bình,03-03/05 | Hai dãy thưởng dễ bị hiểu thành kết quả chắc chắn; M=3 chưa gắn rõ với trị tuyệt đối. | Gắn nhãn đoạn mẫu và viết M=max trị tuyệt đối của thưởng. |
| RL | Trung bình/nhẹ,01-04,02-02/04,03-02 | Ký hiệu hành động, tính dừng, giả thiết thưởng cố định, robot tiếp diễn. | Bổ sung ký hiệu hành động trong notes. Tính dừng đã nêu ở02-06, thưởng cố định đã có caption02-02: giữ, tránh lặp. Làm rõ robot tiếp diễn trong câu hiện có. |
| Toán | Không có lỗi cần sửa,01-01…03-06 | Kiểm xác suất, kỳ vọng−1/2, hai tổng3/2 và7/4, cận6, chỉ số đệm k≥T−t và điều kiện khả tích. | Chấp nhận kết quả kiểm; các mục “nhẹ” của báo cáo đều kết luận công thức đúng, không biến thành lỗi giả. |
| Phản biện giảng dạy | Nghiêm trọng theo reviewer,03-03 | Đoạn0,2,2 chỉ là một kết quả có thể xảy ra; so sánh đoạn không suy ra so sánh chính sách. | Gộp với nhận xét RL, bổ sung nhãn đoạn mẫu. Không coi các hành động Tìm cho thưởng2 chắc chắn tại L. |
| Phản biện giảng dạy | Trung bình,01-05,02-03,03-04 | Cùng phân phối khác cùng mẫu; H–Sạc; cách đếm các số hạng hữu hạn/vô hạn. | H–Sạc bổ sung như trên. Phân phối đã nói rõ và chỉ số đã đúng; giữ công thức. |
| Mạch viết | Trung bình,03-03 | Vai trò trong mạch: ví dụ trước tổng quát; kết nối vào từ dải thưởng; kết nối ra sang công thức. Gamma được dùng trước khi có tên tiếng Việt. | Ghi “hệ số chiết khấu” ngay ví dụ gamma=1/2. |
| Mạch viết | Trung bình,03-06 | Vai trò trong mạch: kết phần tổng thưởng; kết nối vào từ kiểm tra tổng; kết nối ra sang chính sách còn gián tiếp. | Sửa câu nối thành nhu cầu xác định cách chọn hành động để lấy kỳ vọng, không thêm chỉ dẫn người giảng. |
| Mạch viết | Nhẹ,01-04,03-02,03-06 | Một mẫu xuất hiện trước mô hình; ví dụ lượt kết thúc tách khỏi robot; câu hỏi tính−1/2 lặp. | Giữ có lý do: ví dụ trước formalism; cần đối chiếu episodic/continuing; tính lại là luyện tập truy hồi. Không phát sinh mạch riêng ngoài7phần. |

Các sửa biên tập góiA sẽ do correction writer riêng thực hiện sau khi đủ năm báo cáo góiB; sau đó rà lại toán và mạch viết theo vùng thay đổi cùng hai slide lân cận và ranh giới phần. Không tự động chấp nhận mức độ reviewer khi bằng chứng cho thấy nội dung toán đã đúng.


### Phần 5 — triển khai và kiểm tra cục bộ

Đã thêm10slide L03R-05-01…10 về Bellman, giữ nguyên các bước: ví dụ L → tách đại số của tổng → kỳ vọng theo hành động → kỳ vọng theo cặp phản hồi với đủ điều kiện → dùng Markov và tính không đổi theo thời gian → q theo v → v theo q → phép thế để có Bellman q → câu hỏi kiểm tra. HaiSVG mới. Dùng công thức lớn toàn chiều rộng làm nội dung chính của các trang suy diễn; bỏ hình lặp không mang thông tin mới. Đây là điều chỉnh bố cục, không lược bước toán.

Writer GLM hai lượt, requested=observed, OpenRouter. Bản đầu bị loại vì công thức dài trong nửa trang, nguồn gọi nhầm bài tập3.18/19 thành phương trình. Lượt sửa đã đổi bố cục nhưng còn cây ASCII, câu chỉ dẫn và đồng nhất sai phần thưởng tương lai với kỳ vọng của nó; điều phối viên sửa trực tiếp, dựng SVG hai nhánh, giữ phân biệt G và v, xóa lời hướng dẫn và chuẩn hóa nguồn. Một lần CLI sai tên tham số dừng trước request mạng; đã sửa tên tham số, không đổi mô hình. Không coi lời worker tự nhận “không tràn” là bằng chứng.

Hai trang05-02/07 tràn chiều cao ở lần render đầu; đã rút gọn cây và trình bày phép tính ví dụ gọn hơn, giữ cỡ chữ. Kiểm lại20lượt Chromium: không tràn/lỗi toán/ảnh hỏng/JS/HTTP; đã xem ảnh ghép cả10slide và ảnh riêng hai trang sửa. Lũy kế38slide/38notes/16SVG,299biểu thức KaTeX hợp lệ. Đồng thời rút câu dẫn04-04 để công thức cách xa nút điều hướng. Năm rà soát độc lập phần4–7 vẫn chờ bản nháp đầy đủ.


### Phần 6 — triển khai và kiểm tra cục bộ

Đã thêm8slide L03R-06-01…08: đặt bài toán, lập hệ, giải bằng trừ/thế, kiểm q/v, gộp chính sách, định nghĩa MRP, ma trận và câu hỏi. MộtSVG mở phần. 06-05 dùng bảng số sau diễn giải từng nhánh thay cho đồ thị nhiều tầng để tránh chen nhãn; 06-06 hình thức hóa bảng ấy. Các phép giải cụ thể vẫn xuất hiện trước ma trận.

Writer GLM hai lượt, requested=observed, OpenRouter. Bản đầu bị loại: giải thích hệ số của phương trình H áp nhầm sang L; cây gộp H đi Chờ và thiếu vòng tự chuyển; trung gian tính q sai dù kết quả cuối đúng. Worker sửa theo phản hồi. Điều phối viên sửa tiếp chứng minh tính duy nhất: P chỉ không làm tăng chuẩn, gamma<1 mới tạo tính co; chuyển toàn bộ toán notes sang KaTeX, bổ sung dữ kiện Chờ/Sạc trên câu hỏi, bố trí phép giải đủ bước trong một khối, sửa nhãn hình chồng và bỏ câu lặp sát chân trang. Nghiệm13/4,7/4 và q(L,Tìm)=3/4 được tự tính lại bằng phân số.

Lũy kế46slide/46notes/17SVG,411biểu thức KaTeX hợp lệ. Hai lượt kiểm16màn hình của phần6 sau sửa đều không tràn/lỗi toán/ảnh hỏng/JS/HTTP; đã xem ảnh ghép8slide. Rà độc lập toán/mạch của góiB sẽ xét cả chứng minh và kết nối từ Bellman sang MRP.


### Phần 7 — triển khai và kiểm tra cục bộ

Đã thêm4slide L03R-07-01…04: trở lại robot ở L với ba giá trị hành động, đọc lại nhánh Chờ từ mô hình tới giá trị, bài tập hw02 và câu hỏi tổng hợp. HaiSVG mới. Writer GLM hai lượt, requested=observed, OpenRouter. Bản đầu bị loại vì hình gắn q(L,Tìm) vào H như một trạng thái đích chắc chắn; đã yêu cầu đổi thành ba hộp hành động mang giá trị, giữ phân biệt q với v. Điều phối viên bỏ các nhãn thừa, thống nhất ký hiệu hành động, sửa nguồn và không tự đặt thêm nghĩa vụ bài tập ngoài phạm vi nguồn.

Lũy kế50slide/50notes/19SVG,446biểu thức KaTeX hợp lệ. Phần7 qua8lượt Chromium ở1280×720 và390×844, không tràn/lỗi toán/ảnh hỏng/JS/HTTP; đã xem ảnh ghép4slide. Năm reviewer độc lập đang rà góiB gồm30slide phần4–7 với toàn bộ notes, nhãn SVG và bản đồ cả bài; chỉ khi hoàn tất và chỉnh sửa mới bàn giao toàn bộ.


### Năm báo cáo độc lập — gói B (phần 4–7)

Phạm vi:30slide L03R-04-01…L03R-07-04, toàn bộ mặt slide/notes, mô tả và nhãn SVG; kèm bản đồ50slide và dữ kiện/tiên quyết phần1–3. Năm tiến trình riêng `review-full --no-tools`; requested=observed, OpenRouter. Sinh viên/mạch viết: GLM; RL/toán/phản biện giảng dạy: DeepSeek như góiA. Mỗi vai có hai góiA20+B30, bao phủ50slide. Báo cáo sinh viên ghi nhầm19slide trong dòng tổng, nhưng input chứa đủ30ID và nhận xét xuyên cả4phần; số lượng được điều phối viên đối chiếu từ input, không dựa vào lời tự khai. Báo cáo toán và giảng dạy có một số nhận xét tự mâu thuẫn hoặc đề xuất sai; đã lọc bằng kiểm toán độc lập, không đưa vào deck.

| Vai | Mức độ / slide | Vấn đề và bằng chứng | Quyết định |
|---|---|---|---|
| Sinh viên | Nhẹ,05-04;04-01;04-04 | Cụm “đã ấn định đã định nghĩa” lặp; p gọi chuyển tiếp chưa rõ là phản hồi chung; chưa gắn nguồn cho hai hệ số1/2 của nhánh Chờ. | Bỏ từ lặp; gọi xác suất phản hồi; ghi rõ hệ số môi trường ở bước1, chính sách ở bước2 trong notes. |
| RL | Trung bình,04-04 | Nhóm điểm3 gộp hai trạng thái cuối nhưng nhãn chưa nói gộp. | Nhãn kết quả “3; gộp1/2”; tiêu đề cột “Nhóm tổng; xác suất”; notes giải thích hai đường1/4. Không vẽ thêm nhánh gây quá tải. |
| RL | Nhẹ,04-07;05-05 | Quy ước hành động đầu khi pi=0 và cách viết tắt điều kiện mới ở notes. | Thêm một câu ngắn trên04-07; bổ sung điều kiện viết đầy đủ vào notes05-05. |
| RL | Nhẹ,06-07;07-03 | Muốn ghi điều kiện ma trận như hệ quả tự động; muốn thêm bài10vào bảng. | Giữ điều kiện toán để sinh viên kiểm mô hình; chỉnh cụm hữu hạn trạng thái. Bài10là tự luyện, giữ trong notes, không thêm nghĩa vụ. |
| Toán | Không có lỗi công thức deck; nhẹ,04-04 | Đã kiểm nghiệm, ma trận, chỉ số, phép thế; nghi nhãn1trên cây là xác suất môi trường. | Nhãn1là xác suất CHỌN Tìm tại H, không phải hệ số thưởng như reviewer đề nghị. Làm rõ trong notes, giữ số1. |
| Toán | Lỗi trong chính báo cáo, không phải slide | Cuối báo cáo nhầm q(H,Tìm)=21/8 và bán kính phổ I−gammaP<1, trái phép kiểm trước đó. | Bác bỏ: q(H,Tìm)=13/4;21/8là q(H,Chờ) và trùng trung bình hai bước. Bán kính phổ gammaP<1; I−gammaPkhả nghịch. Sẽ gửi rà lại có số liệu và phương trình đầy đủ. |
| Phản biện giảng dạy | Trung bình,04-04 | Cần thấy gộp hai kết quả cùng thưởng và nguồn các trọng số. | Gộp vào sửa cây/notes đã chấp nhận, không thêm câu dài vào slide đã có cây và phép tính. |
| Phản biện giảng dạy | Trung bình theo reviewer,05-05→07 | Cho rằng thiếu bước bỏ điều kiện r,a. | Không sửa:05-06nằm ngay giữa và viết đầy đủ chính bước ấy. Reviewer đã bỏ qua trang trung gian. |
| Phản biện giảng dạy | Nhẹ theo reviewer,06-02/03 | Đề xuất kiểm xác suất bằng1/4+1/4=1/2. | Bác bỏ: đó là hệ số đã nhân gamma, không phải hàng xác suất. Hàng P=(1/2,1/2)đã có06-05/06. |
| Phản biện giảng dạy | Nghiêm trọng đã tự rút,06-03 | Nghi phép trừ hệ sai rồi tự tính lại và kết luận đúng ngay trong báo cáo. | Không có lỗi cần sửa. Điều phối viên đã tự tính lại bằng phân số. |
| Phản biện giảng dạy | Trung bình/nhẹ,06-07;07-03/04 | Cụm hữu hạn; số bài tập; phân phối ban đầu. | Sửa thành hữu hạn trạng thái; cột đã ghi “Bài(hw02)”, không sửa. Câu hỏi cuối chỉ rõ giá trị trạng thái v(s), không thêm khái niệm phân phối khởi đầu. |
| Mạch viết | Nhẹ,05-04 | Vai trò: tách kỳ vọng theo hành động; kết nối vào từ tách tổng; kết nối ra tới phản hồi. Cụm từ notes lặp. | Bỏ từ lặp, giữ nguyên phép suy diễn. |
| Mạch viết | Nhẹ,07-01 | Vai trò: thu hồi bài toán; kết nối vào từ giá trị đã giải; kết nối ra sang kiểm lại nhánh Chờ. Câu đọc ngược có thể bị hiểu là suy ra mô hình duy nhất từ giá trị. | Viết chiều mô hình→giá trị:15/8được tính từ xác suất, thưởng và giá trị kế tiếp. |
| Mạch viết | Nhẹ,07-04 | Vai trò: kiểm tra tổng hợp; kết nối vào từ bài tập; kết nối ra Bài04. Câu về dữ kiện thưởng chưa gọn. | Viết rõ mô hình chuyển đã cho cần thêm thưởng kỳ vọng để tính v(s). |
| Mạch viết | Nhẹ,06-07;06-04;04-03;04-02 | Cụm hữu hạn; nguồn chỉ3.12/13; nhãn thưởng dính chữ; bảng bị dính trong trích văn bản. | Sửa cụm hữu hạn và khoảng trắng. Giữ nguồn3.12/13p58vì slide dùng cả hai quan hệ. Bảng HTML/ảnh thực tế có ô đúng, không phải lỗi deck. |

Mạch toàn bài: bảy phần nhận đầu ra của nhau theo robot→mô hình→tổng→chính sách/giá trị→Bellman→nghiệm→vận dụng. Reviewer mạch xác nhận mở phần, câu hỏi cuối phần, cầu nối04→05→06→07và kết bài thu hồi bài toán đánh giá chính sách. Không có lỗi chặn; các lỗi nghiêm trọng nghi ngờ đã được tự rút hoặc bác bỏ bằng tính toán. Correction writer riêng bắt đầu sau khi đủ cả năm báo cáoA+B; chỉ nhận16slide có sửa đã chấp nhận và tạo tệp thay thế để điều phối viên kiểm trước khi áp dụng.


### Chỉnh sửa riêng và rà lại sau báo cáo

Correction writer GLM hai lượt (requested=observed, OpenRouter) tạo25phép thay thế có phạm vi trên16slide. Lượt đầu bị loại vì tự đổi nhãn1của chính sách H–Tìm thành1/2và bỏ sót một số sửa mặt slide; đã gọi lại. Điều phối viên đọc từng thay thế, xác nhận chuỗi nguồn xuất hiện đúng một lần trong slide đích rồi mới áp dụng. Không thay số liệu mô hình, nghiệm hoặc thứ tự50slide.

Đã làm rõ các đoạn thưởng mẫu, tên hệ số chiết khấu, hành động H–Sạc không hợp lệ, cận trị tuyệt đối, nhóm tổng hai bước và ý nghĩa hành động đầu khi xác suất chính sách bằng0. Bỏ từ lặp và cách diễn đạt có thể suy ngược mô hình từ một giá trị. Nguồn3.12/13và bước Markov05-06đã đúng nên không thêm giải thích trùng.

Rà lại toán DeepSeek: xác nhận các sửa và toàn bộ phép tính trong30slide được cung cấp, rút nhầm lẫn q(H,Tìm) và nhãn1. Reviewer vẫn thêm một câu riêng sai về véc-tơ riêng của I−Pởgamma1; không dùng câu này làm chứng cứ. Điều phối viên kiểm trực tiếp: P có trị riêng1,0; gammaP ởgamma1/2có1/2,0; I−gammaP có1/2,1. Vì vậy dùng cận chuẩn gammaP<1, không dùng khẳng định bán kính phổ I−gammaP<1. Chứng minh trong deck đã đúng và không đổi.

Rà lại phản biện giảng dạy DeepSeek trên05-04…07,06-02…06và07-03: đã rút các góp ý sai về bước Markov bị thiếu, chuẩn hóa bằng hệ số đã chiết khấu và nhãn bài hw02. Kết luận trình tự và công thức đúng, không cần sửa thêm.

Rà lại mạch viết GLM: request toàn văn57.1nghìn ký tự hết hạn180giây. Theo ngân sách reviewer, chỉ thử lại một lần cùng mô hình, thu hẹp còn37.7nghìn ký tự: mặt cả50slide và nhãnSVG đầy đủ, notes điểm vào–ra của mọi slide và notes cầu nối đã sửa. Không tăng timeout. Lượt này hoàn tất62.8giây; xác nhận bảy phần, mọi ranh giới, mở/kết bài và hai trang lân cận các vùng sửa. Một phát hiện nhẹ về mảnh “59) cho hệ hai ẩn” là lỗi cắt câu của gói trích, không phải deck: notes06-01thực tế có câu đầy đủ “Phương trình Bellman trạng thái (Sutton và Barto, ấn bản2, phương trình3.14, tr.59) cho hệ hai ẩn.” Đã đối chiếu trực tiếp, không sửa câu đúng. Gói thử lại kiểm mạch toàn tuyến, không được gọi là một lần rà toán toàn văn mới.

Sau rà nội dung, kiểm hình phát hiện một số nội dung/hộp nền sát footer. Đã bỏ hai câu dẫn lặp ở04-03và05-09, rút câu03-03/04-05và điều chỉnh khoảng trắng cục bộ; không giảm cỡ chữ, không sửa CSS chung. 04-02vẫn là ví dụ trước định nghĩa04-03;05-09vẫn giữ nguyên quan hệ tại s′ và phép thế đầy đủ. Lượt rà mạch thu hẹp đã nhận đúng các thay đổi này.


### Kiểm định và bàn giao bản robot

- Deck cuối có **50 slide trong 7 phần**, phân bố7/7/6/8/10/8/4. Có50IDduy nhất,50notes và19SVG mới; không có ảnh raster, ngoại lệ raster hoặc code demo mới. Outline và storyboard bao phủ đủ mọi ID; index có đúng một liên kết tới bài03và không liên kết tới planning. CSS chung không đổi.
- **453 biểu thức KaTeX** trong HTML/notes hợp lệ. Markdown: outline65,storyboard418,kế hoạch gốc451biểu thức đều hợp lệ, không có dấu đô la chưa đóng. Nhật ký cũng được kiểm KaTeX. Tự tính bằng phân số cho toàn bộ bảng phản hồi, các tổng, nghiệm, năm q và phần dư hệ bằng0.
- **100 lượt mở slide** (50×hai khung1280×720 và390×844): không tràn khung, lỗi toán, ảnh hỏng, lỗiJS hoặc HTTP. Sau chỉnh khoảng trắng, kiểm lại đúng8slide bị ảnh hưởng ở cả hai khung; không lỗi. Đã xem ảnh ghép của từng phần và ảnh riêng các trang sửa. Kiểm riêng vị trí nhãn SVG không vượt viewBox, nội dung/chữ không đè chân trang; các hộp nền cũng đã thu khoảng trắng để nằm trên footer. URL hash1-based và bốn hướng bàn phím hoạt động đúng.
- Rà văn phong theo no-ai-slop: lời giảng trình bày đối tượng, giả thiết, phép tính và đáp án; đã bỏ câu chỉ dẫn soạn, nhãn nội bộ, lời dẫn rỗng và những câu kể quy trình. Rà mạch theo Quill: các phần dùng kết quả của phần trước, ví dụ đi trước định nghĩa, không có khái niệm trọng tâm mới ở phần kết. Không tạo quill.json.
- Sai khác có chủ ý với PPTX28–58: dùng robot Sutton–Barto thay sinh viên/xe; đi từ bài toán có hành động đến MDP rồi mới rút về MRP; tách Bellman thành các bước suy diễn; giải hệ số trước ma trận. Tham số số và thưởng cố định trên nhánh là giả thiết lớp học đã công bố, không gán cho dữ liệu sách. Đã xóa26SVG cũ không còn tham chiếu.
- Codex Slides: đã lưu HTML,19SVG,7ảnh ghép kiểm định và4tệp kế hoạch trong Design Files;31tệp được so sánh byte với workspace, khớp hoàn toàn. HTML mới là `uploaded/lecture-03-qua-trinh-quyet-dinh-markov-3.html`, đã đọc lại qua MCP và so sánh chuỗi nguyên văn. Nhật ký cuối được đồng bộ riêng sau kiểm tra.
- **Giới hạn Codex Slides:** phiên này không có công cụ Browser nội bộ. Khi mở web app bằng Chromium tại dự án `20260919162357-b-i-03-qu-tr-nh-quy-t-nh-markov-h-s-ki-m-4hzc`, giao diện vẫn chỉ hiện một tệp tham khảo cũ và màn hình hỏi cấu hình, không hiện ảnh bản robot vừa lưu; không tuyên bố đã rà trực quan deck trong Codex Slides. Việc rà hình được thực hiện trực tiếp trên RevealJS cục bộ, còn lưu trữ MCP đã kiểm nội dung khớp. Không có giới hạn còn lại về chạy deck cục bộ.
- Bảy commit phần:1=`e5ec357`,2=`f504356`,3=`380ad02`,4=`05dfd59`,5=`1a11144`,6=`1c7d6af`,7=`dba2bc4`. Các chỉnh sửa sau rà, hồ sơ và dọn tài sản được commit tiếp; **không push**.

Tệp bàn giao: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html`. URL: http://localhost:8765/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html. Nguồn: `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx` (28–58), hw02 và Sutton–Barto, Reinforcement Learning: An Introduction, ấn bản2, chương3.


## Đồng bộ ghi chú Lecture 03 — 20/09/2026

Phạm vi: ghi chú Markdown, liên kết Bài 3 trong index và ba tệp planning. Đã đọc đủ 50 slide L03R cùng notes trong lecture-03-qua-trinh-quyet-dinh-markov.html. Đối chiếu Sutton và Barto ấn bản 2 chương 3 qua PDF cục bộ /tmp/lec03-v2/sutton2018.pdf: ví dụ 3.3 tr. 52–53, phương trình (3.2)–(3.5), (3.7)–(3.14), bài tập 3.12–3.13 và 3.17–3.19; đọc lại resources/hw02.pdf. Công cụ web không mở được PDF 73 MB từ DTU; việc kiểm chứng dùng PDF cục bộ. Không thay deck/PDF/CSS, không thêm code demo.

Áp dụng Quill để kiểm quan hệ tiên quyết và đầu vào–đầu ra giữa bảy phần; không tạo dự án sách. Áp dụng no-ai-slop và tự đối chiếu eval: bỏ hướng dẫn tác giả, các trường phân loại/vai trò/kết nối hiển thị, mạch 13 chủ đề cũ, câu lặp, mô tả hình không nhúng và dấu gạch dài trang trí. Giữ nội dung học thuật, ví dụ, giả thiết và suy diễn chi tiết.

Reader lập kế hoạch và reader phân tích chạy trước writer. Báo cáo reader đầu lẫn ngôn ngữ và thiếu một phần đặc tả; điều phối chỉ chấp nhận nhận định có bằng chứng trực tiếp từ tệp. Lượt ánh xạ gói cố định xác nhận bảy nhóm ID nhưng đề xuất bỏ SVG, bỏ số trang nguồn và đưa MDP formal sang phần 1 không có căn cứ; không áp dụng. Đặc tả cuối do điều phối đối chiếu 50 slide và kiểm số trước khi giao writer. Ba writer soạn tuần tự phần 1–3, 4–5, 6–7 trong thư mục tạm cô lập. Hai writer chỉnh sửa sau năm báo cáo đã ghi các patch nhưng dừng do giới hạn tool-call (8 và 10); điều phối đọc diff, hoàn tất chỉnh còn thiếu và sửa lỗi escape/dấu đóng công thức do patch gây ra, rồi chạy lại renderer và reviewer. Không coi worker dừng lỗi là hoàn tất thành công.

### Bằng chứng mô hình từ cầu nối

| Lượt | requested_model | observed_model | provider |
|---|---|---|---|
| plan | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| source | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| source-retry | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| write-a | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| write-b | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| write-c | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| storyboard | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| review-student | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| review-rl | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| review-math | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| review-pedagogy | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| review-flow | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| recheck-math | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| recheck-pedagogy | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| recheck-flow | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |
| math-final | deepseek/deepseek-v4-flash-0731 | deepseek/deepseek-v4-flash-0731 | OpenRouter |
| flow-final | z-ai/glm-5.3-flash | z-ai/glm-5.3-flash | OpenRouter |

Reviewer chỉ đọc bằng chứng trong prompt với no-tools: toàn ghi chú cùng bản kiểm soát nguồn do điều phối lập; storyboard còn có ánh xạ đủ 50 slide. Không coi lời tự khai đã mở HTML/PDF là bằng chứng đọc trực tiếp của reviewer. Điều phối đọc các nguồn đó độc lập. Năm vai dùng năm tiến trình riêng, JSON và review-full; các lượt rà lại dùng phạm vi ghi dưới đây. Dưới đây là bản chép các báo cáo ban đầu; quyết định điều phối ở mục kế tiếp có ưu tiên khi báo cáo sai.


### Kiểm định storyboard — báo cáo độc lập ban đầu

> # Báo cáo kiểm định ghi chú Bài 03 (ánh xạ 50 slide → 7 phần)
>
> **Phạm vi:** chỉ đánh giá tệp `/tmp/rl03-note-sync/lecture-note.md` và bảng ánh xạ slide; không kiểm visual, không sửa tệp, không đọc HTML.
>
> ## Kết luận tổng thể: ĐẠT (không lỗi nghiêm trọng)
>
> **1. Đủ phạm vi ánh xạ — Thông qua**
> - Vị trí: toàn bộ 7 phần ghi chú vs. bảng 50 slide.
> - Bằng chứng: mỗi phần ghi chú khớp nhóm slide tương ứng: phần 1 ↔ L03R-01-01..07 (mục tiêu, tiên quyết, mục lục, robot, một bước, hai lịch sử, tính Markov); phần 2 ↔ L03R-02 (bảng 7 hàng, p, chuẩn hóa, thành phần MDP); phần 3 ↔ L03R-03 (episode/tiếp diễn, 3/2 và 7/4, G_t, điều kiện hữu hạn); phần 4 ↔ L03R-04 (bảng chính sách, 21/8, v_π, q_π); phần 5 ↔ L03R-05 (Bellman); phần 6 ↔ L03R-06 (giải hệ, MRP, ma trận); phần 7 ↔ L03R-07 (tổng hợp, hw02). Ghi chú tự học, không bắt buộc 50 đề mục — các slide tiêu đề ("Nội dung bài học", "Câu hỏi kiểm tra") được gộp hợp lệ vào phần tương ứng.
>
> **2. Kiến thức truyền giữa cụm — Thông qua**
> - Vị trí: ranh giới phần 1→2, 2→3, 3→4, 4→5, 5→6.
> - Bằng chứng: phần 1 nêu "biết trạng thái chưa nghĩa là biết xác suất", phần 2 mở đầu nối tiếp đúng; phần 2 không đưa π/γ vào bộ M=(S,{A(s)},R,p), γ và π chỉ xuất hiện từ phần 3/4; phần 3 nêu rõ cận hữu hạn "cần cho phần Bellman sau"; phần 4 kết thúc bằng "quan hệ sẽ hiện rõ ở phần 5"; phần 5 kết thúc "cần giải đồng thời", phần 6 giải. Chuỗi Markov/MRP chỉ xuất hiện ở phần 6, đúng kiểm soát.
>
> **3. Logic ví dụ robot nhất quán — Thông qua**
> - Bảng phản hồi 7 hàng khớp kiểm soát (H–Sạc không hợp lệ; −3 không cộng +2; r(L,tim)=−1/2); số liệu 21/8, v_H=13/4, v_L=7/4, q(L,tim)=3/4, q(L,cho)=15/8, q(L,sac)=13/8 đều kiểm lại đúng arithmetic; ma trận (I−γP^π)v=r^π với [[3/4,−1/4],[−1/4,3/4]] đúng; Bellman cho q ghi rõ là bài tập 3.17, không phải phương trình 3.17.
>
> **4. Vị trí Bellman và thời lượng — Thông qua**
> - Bellman nằm đúng phần 5 (slide L03R-05-01..10), dẫn dắt "ví dụ trước chứng minh" (v_L từ cây L trước tách đại số) đúng trình tự kiểm soát. Ghi chú chỉ là lớp Markdown ngoài HTML, deck 120 phút giữ nguyên.
>
> ## Đề xuất (mức độ: Thấp, tùy chọn)
> - **T1 (Thấp)** — Phần 7, bảng hw02: hàng "7–8" gộp hai bài; kiểm soát liệt kê Bài 7 (quan hệ v–q) và Bài 8 (Bellman) riêng. Bằng chứng: dòng "| 7–8 | Nối q với v, giải thích Bellman |". Đề xuất: tách thành hai hàng để truy nguyên hw02 rõ hơn; không bắt buộc.
> - **T2 (Thấp)** — Phần 6, mục "Kiểm tra giá trị bằng các hành động": công thức q_π(s,a)=r(s,a)+γΣp·v dùng dạng biên; nhất quán với phần 2 nhưng có thể thêm một mệnh đề nhắc rằng nó suy từ hạt nhân p(s′,r|s,a). Tùy chọn.
>
> Không phát hiện sai số học, sai ánh xạ phần, hay rò rỉ nguồn/planning vào nội dung hiển thị. Không tuyên bố đã kiểm visual/SVG.


### Góc nhìn sinh viên — báo cáo độc lập ban đầu

> # Báo cáo kiểm định bản ghi chú Bài 03 — MDP (hoàn tất)
>
> **Kết luận: không có lỗi chặn bàn giao, nghiêm trọng hay trung bình.** Bản ghi chú khớp bản đồ nguồn đã xác minh trên cả 7 phần. Hai nhận xét mức **nhẹ** nêu cuối báo cáo.
>
> ## Điểm đã đối chiếu và đạt
>
> 1. **Phần 1:** Mẫu đơn (H, tim, 2, L) đúng; quy ước $R_{t+1}$ đúng; nêu đủ "mức pin là giả thiết lý tưởng hóa" và "quan sát S ≠ biết p"; đẳng thức Markov joint đúng, có lưu ý điều kiện xác suất dương.
> 2. **Phần 2:** Bảng 7 hàng khớp nguồn (H–Sạc không hợp lệ; nhánh −3 không cộng +2; cứu hộ không kết thúc); chuẩn hóa theo từng $(s,a)$; $r(\mathrm L,\mathrm{tim})=-1/2$; $\mathcal M$ không thêm $\pi/\gamma$; ghi chú lệch chỉ số (3.2) đúng.
> 3. **Phần 3:** $3/2$, $7/4$ đúng; không kết luận $\pi$ từ tiền tố 3 bước; hai công thức $G_t$, đệm 0 sau $T$, $G_T=0$ dù $R_T\ne0$; $\mathcal S^+$; $M=3$, $|G_t|\le6$; điều kiện $\gamma=1$ (thưởng bị chặn + $E[T-t]$ hữu hạn là ĐỦ) đúng, không dạy sâu case $\gamma=1$.
> 4. **Phần 4:** Bảng chính sách đúng (H luôn Tìm; L Chờ/Sạc mỗi 1/2); cây hai bước cho $21/8$ với trọng số $1/2,1/4,1/4$ đúng; $v_\pi$ toàn tương lai; $q$ ấn định hành động đầu, không chia cho $\pi(a\mid s)=0$; $q(\mathrm L,\mathrm{tim})$ có nghĩa dù $\pi=0$.
> 5. **Phần 5:** Ví dụ L trước chứng minh đúng thứ tự; tách $G_t$ thuần đại số, chưa cần Markov; hai tầng trung bình đúng; Markov + dừng dùng đúng tại bước $\mathbb E[G_{t+1}\mid s,a,s',r]=v_\pi(s')$; Bellman $v$ và $q$ đúng; Bellman $q$ gắn đúng bài tập 3.17 (không nhầm phương trình 3.17); nhánh $p=0$ và terminal xử lý đúng.
> 6. **Phần 6:** Hệ và nghiệm $v_H=13/4$, $v_L=7/4$ đúng; $q(\mathrm L,\mathrm{cho})=15/8$, $q(\mathrm L,\mathrm{sac})=13/8$, trung bình $7/4$, $q(\mathrm L,\mathrm{tim})=3/4$ — tất cả khớp số nguồn; $P^\pi$, $r^\pi=(2,1/2)^T$ đúng; định nghĩa Chuỗi Markov/MRP sau gộp; lưu ý $r^\pi$ chỉ kỳ vọng; ma trận $(I-\gamma P^\pi)v=r^\pi$ đúng; chứng minh tồn tại (Neumann) và duy nhất (sup-norm, $\gamma<1$), $O(n^3)$; không thêm định lý/ thuật toán ngoài phạm vi.
> 7. **Phần 7:** Ba giá trị $q$ tại L đúng; phân biệt $p=1$ với $\pi=1/2$ đúng; bảng hw02 (bài 3, 4, 7–8, 10 tùy chọn) khớp; Bài 04 tìm chính sách tốt hơn, không yêu cầu code/tối ưu.
>
> **Điểm mạnh về góc nhìn sinh viên:** ví dụ trước formalism ở mọi phần; giải thích "không nhảy ký hiệu" ($a$ vs $a'$, hai dạng chỉ số của $G_t$); câu hỏi/đáp án đủ dữ kiện, đáp án khớp số đã tính; tiên quyết nêu rõ ở phần 1.
>
> ## Nhận xét mức nhẹ (không bắt buộc sửa)
>
> - **(Nhẹ, phần 6, khối proof):** câu "chuẩn vô cùng của ma trận $\|P^\pi\|_\infty=1$" viết lặp ý trong ngoặc, câu văn hơi dài; có thể tách gọn.
> - **(Nhẹ, phần 3):** câu "Robot có $M=\max...=3$ và $\gamma=1/2$, nên $|G_t|\le 6$..." kết thúc bằng khoảng trắng thừa trước xuống dòng — lỗi trình bày thuần túy.
>
> Không sửa tệp. Bàn giao được chấp nhận.


### Chuyên gia Học tăng cường — báo cáo độc lập ban đầu

> ## Báo cáo kiểm định bản ghi chú Bài 03 — MDP
>
> **Phạm vi kiểm tra:** Toàn bộ bản ghi chú Markdown (7 phần), đối chiếu với slide 2627-1/lecture-03 và Sutton & Barto 2e chương 3.
>
> ---
>
> ### Kết luận chung
>
> **Không phát hiện lỗi chặn bàn giao hoặc lỗi nghiêm trọng.** Bản ghi chú bám sát deck nguồn, các phép tính số đều chính xác, phân biệt rõ các khái niệm R/r/G/v/q, và không có sai lệch so với sách giáo khoa. Chỉ có 2 lỗi nhẹ về trình bày.
>
> ---
>
> ### Các điểm chính đã kiểm tra (không có lỗi)
>
> 1. **Phần 1 — Markov:** Định nghĩa $H_t$, đẳng thức Markov, phân biệt "quan sát S không đồng nghĩa biết p" — đúng slide L03R-01.
> 2. **Phần 2 — Mô hình MDP:** Bảng 7 hàng khớp chính xác; $r(L,tim)=-1/2$; chuẩn hóa theo từng $(s,a)$; H–Sạc không hợp lệ; thưởng −3 không cộng +2 — đúng L03R-02.
> 3. **Phần 3 — Tổng thưởng:** $(0,2,2)$ cho $3/2$; $(1,1,1)$ cho $7/4$; $|G_t|\le 6$ với $M=3,\gamma=1/2$; $G_T=0$ dù $R_T\neq 0$; điều kiện đủ cho $\gamma=1$ — đúng L03R-03.
> 4. **Phần 4 — Chính sách/giá trị:** $21/8$ tính đúng từ cây 2 bước; $q_\pi(L,tim)$ có nghĩa dù $\pi(tim|L)=0$; phân biệt $v$ (pi chọn) và $q$ (ấn định) — đúng L03R-04.
> 5. **Phần 5 — Bellman:** Tách $G_t=R_{t+1}+\gamma G_{t+1}$ thuần đại số; Markov dùng đúng ở bước $\mathbb E[G_{t+1}|s,a,s',r]=v_\pi(s')$; Bellman q là Bài tập 3.17 — đúng L03R-05.
> 6. **Phần 6 — Giải hệ:** $v_L=7/4$, $v_H=13/4$; $q(L,cho)=15/8$, $q(L,sac)=13/8$; ma trận $P^\pi, r^\pi$ đúng; chứng minh tồn tại/duy nhất bằng chuẩn sup — đúng L03R-06.
> 7. **Phần 7 — Tổng hợp:** Ba $q$ tại L đúng; phân biệt $\pi=1/2$ (chính sách) với $p=1$ (môi trường); không kết luận tối ưu — đúng L03R-07.
>
> ---
>
> ### Lỗi nhẹ
>
> **Lỗi 1 — Mức độ: nhẹ**
> - **Vị trí:** Phần 5, mục "Lấy trung bình theo phản hồi môi trường", đoạn cuối.
> - **Vấn đề:** Có một khoảng trắng thừa đầu dòng trước chữ "Lưu ý" (dòng bắt đầu bằng khoảng trắng rồi mới "Lưu ý:"), gây lỗi định dạng Markdown nhỏ.
> - **Bằng chứng:** Trong nguyên văn: ` Lưu ý: chưa bỏ điều kiện $s,a,r$...` (có khoảng trắng đầu dòng).
> - **Đề xuất sửa:** Xóa khoảng trắng thừa đầu dòng.
>
> **Lỗi 2 — Mức độ: nhẹ**
> - **Vị trí:** Phần 6, mục "Bellman dưới dạng ma trận", khối `::: proof`.
> - **Vấn đề:** Trong khối proof có một dòng trống thừa sau "Với ma trận xác suất..." (xuống dòng hai lần liên tiếp), tạo khoảng trắng không cần thiết giữa câu giới thiệu và nội dung chứng minh.
> - **Bằng chứng:** Nguyên văn có dòng trống giữa "từng hàng tổng bằng 1 (chuẩn vô cùng của ma trận $\|P^\pi\|_\infty=1$) — và $0\le\gamma<1$:" và "*Tồn tại:*".
> - **Đề xuất sửa:** Bỏ dòng trống thừa để khối proof liền mạch.
>
> ---
>
> ### Ghi chú bổ sung
>
> - 7 comment `note-topic-id` hiện diện đúng, không báo lỗi (theo chỉ đạo).
> - Không kiểm tra nội dung ảnh SVG (chưa được xem), chỉ xác nhận đường dẫn tồn tại.
> - Các câu hỏi kiểm tra 1–3 mỗi phần đều có lời giải khớp slide.


### Độ chính xác toán học — báo cáo độc lập ban đầu

> ## Báo cáo kiểm định bản ghi chú Bài 03 — MDP
>
> **Phạm vi kiểm tra:** Toàn bộ bản ghi chú Markdown (7 phần), đối chiếu với slide 2627-1/lecture-03 và Sutton & Barto 2e chương 3 (ví dụ 3.3, tr. 52–53; (3.2)–(3.5), (3.7)–(3.14); bài tập 3.12–3.13, 3.17–3.19).
>
> ---
>
> ### Kết quả kiểm tra số liệu và giả thiết
>
> **1. Mô hình xác suất (Phần 2) — ĐÚNG.**
> Bảng 7 hàng khớp hoàn toàn với slide: H–Tìm→(H,2)/(L,2) mỗi 1/2; H–Chờ→(H,1) xác suất 1; L–Tìm→(L,2)/(H,−3) mỗi 1/2; L–Chờ→(L,1) xác suất 1; L–Sạc→(H,0) xác suất 1. H–Sạc không hợp lệ (không có hàng). Thưởng −3 không cộng thêm +2 (cứu hộ tính trọn một bước). Chuẩn hóa theo từng (s,a): L–Tìm có 1/2+1/2=1. Tính lại: r(L,tim) = (1/2)·2 + (1/2)·(−3) = −1/2. **Đúng.**
>
> **2. Tổng thưởng (Phần 3) — ĐÚNG.**
> Dãy (0,2,2): 0 + (1/2)·2 + (1/4)·2 = 3/2. Dãy (1,1,1): 1 + 1/2 + 1/4 = 7/4. Cận: M = max|r| = 3, γ = 1/2 → |G_t| ≤ 3/(1−1/2) = 6. **Đúng.** Công thức G_t hữu hạn/vô hạn, đệm 0 sau T, G_T = 0 dù R_T ≠ 0 — khớp sách.
>
> **3. Kỳ vọng hai bước từ H (Phần 4) — ĐÚNG.**
> Ba nhóm: (1/2)·3 + (1/4)·(5/2) + (1/4)·2 = 3/2 + 5/8 + 1/2 = 12/8 + 5/8 + 4/8 = 21/8. **Đúng.** Ghi chú đúng khi phân biệt 21/8 (hai bước) với v_π(H) (toàn tương lai).
>
> **4. Hệ Bellman (Phần 6) — ĐÚNG.**
> Hệ: v_H = 2 + (1/4)v_H + (1/4)v_L; v_L = 1/2 + (1/4)v_H + (1/4)v_L. Trừ: v_H − v_L = 3/2. Thế: v_L = 1/2 + (1/4)(v_L + 3/2) + (1/4)v_L = 7/8 + (1/2)v_L → v_L = 7/4, v_H = 13/4. **Đúng.** Kiểm tra lại: 13/4 = 2 + (1/4)(13/4 + 7/4) = 2 + 20/16 = 2 + 5/4 = 13/4 ✓; 7/4 = 1/2 + 5/4 = 7/4 ✓.
>
> **5. Giá trị hành động (Phần 6–7) — ĐÚNG.**
> q(L,cho) = 1 + (1/2)(7/4) = 15/8 ✓. q(L,sac) = 0 + (1/2)(13/4) = 13/8 ✓. Trung bình: (1/2)(15/8) + (1/2)(13/8) = 28/16 = 7/4 ✓. q(L,tim) = (1/2)(2 + (1/2)(7/4)) + (1/2)(−3 + (1/2)(13/4)) = (1/2)(23/8) + (1/2)(−11/8) = 12/16 = 3/4 ✓. **Đúng.**
>
> **6. Ma trận (Phần 6) — ĐÚNG.**
> P^π = [[1/2, 1/2],[1/2, 1/2]] (hàng H: Tìm→H/L mỗi 1/2; hàng L: Chờ→L (1/2), Sạc→H (1/2)). r^π = (2, 1/2)ᵀ. Ma trận hệ số (I − γP^π) = [[3/4, −1/4],[−1/4, 3/4]]. **Đúng.**
>
> **7. Tồn tại và duy nhất — ĐÚNG.**
> ‖P^π‖∞ = 1 (ma trận xác suất hàng chuẩn hóa); ‖γP^π‖∞ = γ < 1 → khai triển Neumann hội tụ (tồn tại); bất đẳng thức co ‖v−w‖∞ ≤ γ‖v−w‖∞ với γ<1 → duy nhất. **Đúng.** Ghi chú đúng khi không kết luận cho γ=1.
>
> **8. Bellman cho q là Bài tập 3.17 — ĐÚNG.**
> Ghi chú ghi rõ "Bellman cho q là bài tập 3.17", không gán nhầm là phương trình (3.17). Khớp sách.
>
> **9. q(L,tim) khi π(tim|L)=0 — ĐÚNG.**
> Ghi chú giải thích đúng: kỳ vọng điều kiện là quy ước thí nghiệm, không phải phép chia cho xác suất 0; định nghĩa vẫn có nghĩa. Không chia cho 0.
>
> **10. Cấu trúc và ánh xạ — ĐÚNG.**
> 7 phần khớp 7 slide; mỗi phần có 3 câu hỏi + 3 lời giải đúng slide kiểm tra. 7 comment note-topic-id ẩn (không hiển thị, không báo lỗi). Phân biệt đúng: p (môi trường) vs π (chính sách); r^π chỉ kỳ vọng không đủ phân phối; γ nằm ngoài r^π; chuỗi Markov/MRP xuất hiện đúng ở Phần 6 (sau khi gộp).
>
> ---
>
> ### Kết luận
>
> **Không phát hiện lỗi toán học, sai số, hay mâu thuẫn với nguồn chuẩn.** Toàn bộ kết quả số được tính lại độc lập và khớp: 3/2, 7/4, 21/8, 7/4, 13/4, 15/8, 13/8, 3/4, −1/2, cận 6, ma trận P^π và (I−γP^π). Các giả thiết (thưởng cố định trên nhánh, Markov, dừng, γ=1/2) được nêu rõ và nhất quán. Điều kiện hóa Bellman đúng thứ tự: tách đại số G_t (chưa cần Markov) → trung bình theo π → trung bình theo p → dùng Markov + dừng để thay bằng v(s'). Không có yêu cầu hình thức hóa thừa.
>
> **Các điểm chính đã kiểm:** (1) bảng 7 hàng và chuẩn hóa; (2) r(L,tim) = −1/2; (3) tổng chiết khấu 3/2, 7/4 và cận 6; (4) kỳ vọng 21/8; (5) hệ Bellman và nghiệm 7/4, 13/4; (6) ba giá trị q 15/8, 13/8, 3/4; (7) ma trận P^π, r^π, (I−γP^π); (8) chứng minh tồn tại–duy nhất bằng chuẩn ∞ và γ<1; (9) gán đúng Bellman q là Bài tập 3.17; (10) q(L,tim) có nghĩa khi π=0.


### Phản biện học thuật và giảng dạy — báo cáo độc lập ban đầu

> ## Báo cáo phản biện học thuật — Bài 03: Quá trình quyết định Markov
>
> ### Tổng quan
>
> Bản ghi chú có cấu trúc logic chặt chẽ, bám sát nguồn chuẩn Sutton & Barto (2e, chương 3) và slide deck. Các con số tính toán đều chính xác. Tuy nhiên, có một số vấn đề về trình tự trình bày và thiếu ví dụ cầu nối cần khắc phục.
>
> ---
>
> ### Lỗi 1 — Mức độ: Nghiêm trọng
> **Vị trí:** Phần 4, mục "Trung bình trên các nhánh quỹ đạo" (trước khi định nghĩa $v_\pi$)
>
> **Vấn đề:** Công thức đặt sai trình tự. Tác giả tính $\mathbb E_\pi[G_0^{[2]}\mid S_0=\mathrm H]=21/8$ **trước khi** định nghĩa $v_\pi(s)$ và $q_\pi(s,a)$. Sinh viên năm 3 chưa được giới thiệu ký hiệu $\mathbb E_\pi$ (chỉ xuất hiện ở mục "Giá trị trạng thái" ngay sau đó) nhưng đã phải đọc công thức kỳ vọng có điều kiện phức tạp.
>
> **Bằng chứng:** "Ký hiệu $\mathbb E_\pi$ lấy trung bình theo cả chính sách và môi trường" — ký hiệu này chưa được định nghĩa trước đó; mục "Giá trị trạng thái" mới định nghĩa $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$.
>
> **Đề xuất:** Định nghĩa $\mathbb E_\pi$ ngay đầu phần 4 (sau bảng chính sách), hoặc chuyển mục "Giá trị trạng thái" lên trước mục "Trung bình trên các nhánh quỹ đạo".
>
> ---
>
> ### Lỗi 2 — Mức độ: Trung bình
> **Vị trí:** Phần 5, mục "Giá trị hành động từ phản hồi một bước"
>
> **Vấn đề:** Thiếu cầu nối giải thích vì sao $q_\pi(s,a)$ có thể viết dưới dạng chỉ phụ thuộc $v_\pi(s')$ mà không cần trung bình theo hành động tiếp theo. Sinh viên có thể thắc mắc: tại sao $q_\pi$ không cần $\sum_{a'}\pi(a'\mid s')$ ngay từ công thức đầu tiên?
>
> **Bằng chứng:** Công thức $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)[r+\gamma v_\pi(s')]$ xuất hiện trước, nhưng phải đến mục "Bellman kỳ vọng cho giá trị hành động" mới giải thích rõ $v_\pi(s')=\sum_{a'}\pi(a'\mid s')q_\pi(s',a')$.
>
> **Đề xuất:** Thêm một câu giải thích ngay sau công thức $q_\pi$: "Vì $v_\pi(s')$ đã bao gồm trung bình theo chính sách tại $s'$, nên $q_\pi(s,a)$ không cần nhân thêm $\pi(a'\mid s')$ ở bước này."
>
> ---
>
> ### Lỗi 3 — Mức độ: Trung bình
> **Vị trí:** Phần 6, mục "Gộp các nhánh dưới chính sách"
>
> **Vấn đề:** Bảng gộp xuất hiện đột ngột. Sinh viên chưa được giải thích vì sao cần gộp nhánh, và mối liên hệ giữa bảng này với hệ Bellman đã giải ở mục trước chưa được làm rõ trước khi đưa ra bảng.
>
> **Bằng chứng:** Bảng "Hiện tại | Kế tiếp H | Kế tiếp L | Thưởng trung bình" được đưa ra với câu dẫn ngắn "có thể gộp luôn các nhánh hành động", nhưng không có ví dụ minh họa từng bước gộp cho hàng L (từ hai hành động Chờ và Sạc).
>
> **Đề xuất:** Thêm một đoạn tính mẫu: "Tại L, Chờ về L với xác suất $1/2$ và thưởng 1, Sạc về H với xác suất $1/2$ và thưởng 0, nên $P^\pi_{LL}=1/2$, $P^\pi_{LH}=1/2$, $r^\pi(L)=1/2$" — trước khi đưa bảng tổng hợp.
>
> ---
>
> ### Lỗi 4 — Mức độ: Nhẹ
> **Vị trí:** Phần 3, mục "Điều kiện để tổng thưởng hữu hạn"
>
> **Vấn đề:** Câu "chỉ gắn nhãn kết thúc cho một trạng thái chưa bảo đảm tác tử sẽ tới đó" hơi khó hiểu và thiếu ví dụ. Sinh viên có thể không hình dung được tình huống trạng thái kết thúc không đạt tới.
>
> **Bằng chứng:** Đoạn văn kết thúc mục này không có ví dụ minh họa, trong khi các mục khác đều có ví dụ robot.
>
> **Đề xuất:** Thêm ví dụ ngắn: "Chẳng hạn, nếu đánh dấu trạng thái 'hết pin hoàn toàn' là kết thúc nhưng chính sách không bao giờ dẫn tới đó, thì kỳ vọng thời gian kết thúc là vô hạn."
>
> ---
>
> ### Lỗi 5 — Mức độ: Nhẹ
> **Vị trí:** Phần 7, mục "Bài tập và bước tiếp theo"
>
> **Vấn đề:** Bảng bài tập thiếu cột "kiến thức liên quan" để sinh viên biết cần ôn phần nào trước khi làm. Bài 3, 4, 7–8 được mô tả nhưng không chỉ rõ tương ứng với phần nào của bài giảng.
>
> **Bằng chứng:** Bảng chỉ có 3 cột (Bài, Nhiệm vụ, Kết quả cần viết), không có cột ánh xạ tới phần lý thuyết.
>
> **Đề xuất:** Thêm cột "Phần liên quan" — ví dụ: Bài 3 → Phần 2 (mô hình xác suất), Bài 4 → Phần 6 (gộp MRP), Bài 7–8 → Phần 5 (Bellman).
>
> ---
>
> ### Các điểm chính đã kiểm và đạt yêu cầu
>
> 1. **Số liệu chính xác:** $v_H=13/4$, $v_L=7/4$, $q_\pi(\mathrm L,\mathrm{tim})=3/4$, $q_\pi(\mathrm L,\mathrm{cho})=15/8$, $q_\pi(\mathrm L,\mathrm{sac})=13/8$, $21/8$ — tất cả đều đúng.
> 2. **Phân biệt rõ:** $p$ (môi trường) vs $\pi$ (chính sách); $r(s,a)$ (thưởng tức thời) vs $q_\pi$ (giá trị dài hạn); $G_t$ vs $v_\pi(s)$.
> 3. **Trình tự suy diễn Bellman** từ đại số → kỳ vọng hành động → kỳ vọng phản hồi → Markov/dừng là hợp lý và đầy đủ.
> 4. **Bài tập 3.17** được gán đúng cho Bellman $q$, không nhầm với phương trình 3.17.
> 5. **Điều kiện hội tụ** $\gamma<1$ và cận $|G_t|\le 6$ được trình bày đúng, không đưa thêm nội dung ngoài phạm vi.
> 6. **Các câu hỏi kiểm tra** (3 câu/phần × 7 phần) đều bám sát nội dung và có lời giải chính xác.


### Kết nối và mạch viết — báo cáo độc lập ban đầu

> # Báo cáo kiểm định bản ghi chú Bài 03
>
> Đã đối chiếu toàn tuyến 7 phần với bản đồ nguồn đã xác minh (deck 50 slide; Sutton–Barto ch.3, ví dụ 3.3, (3.2)–(3.5), (3.7)–(3.14), bài tập 3.12–3.13/3.17–3.19). Toàn bộ số liệu đã tính lại và đúng: 21/8; v_H=13/4, v_L=7/4; q(L,cho)=15/8, q(L,sac)=13/8, q(L,tim)=3/4; r(L,tim)=−1/2; cận |G|≤6; ma trận (I−γP^π) và P^π, r^π khớp. Ví dụ robot đi trước formalism ở cả 7 phần; các giả thiết bắt buộc (pin chỉ là giả thiết, quan sát ≠ biết p, −3 không cộng 2, cứu hộ không kết thúc, H–Sạc không hợp lệ, thưởng cố định trên nhánh là giả thiết thêm so với sách, G_T=0 dù R_T có thể khác 0, q có nghĩa khi π=0, Bellman-q là bài tập 3.17 trong danh mục đọc) đều hiện diện. Không thấy chỉ dẫn người viết hay metadata hiển thị; note-topic-id là comment ẩn, không báo.
>
> ## Lỗi
>
> **1. (Nhẹ) Phần 3, cuối phần — thiếu câu nối ra sang phần 4.**
> - Vấn đề: phần 3 chỉ có nối tới trước ("Giả thiết này cần cho phần Bellman sau") nhưng không dẫn sang phần 4; phần 4 mở đầu bằng "Từ phần này, các phép tính của robot dùng γ=1/2 và chính sách cố định" — người đọc chưa được báo rằng tổng thưởng G_t phụ thuộc cách chọn hành động, đối tượng trung bình hóa sẽ xuất hiện ở phần sau.
> - Bằng chứng: đoạn cuối phần 3 kết thúc ở điều kiện γ=1; câu đầu phần 4 nhảy thẳng vào bảng chính sách.
> - Sửa: thêm một câu cuối phần 3, ví dụ: "Tổng G_t tính trên quỹ đạo cụ thể; để lấy trung bình trên nhiều quỹ đạo cần cố định cách chọn hành động — đối tượng đó là chính sách ở phần 4."
>
> **2. (Trung bình) Phần 5, mục "Bellman kỳ vọng cho giá trị hành động" — phương trình Bellman cho q không được gắn nguồn là bài tập 3.17 ngay tại chỗ.**
> - Vấn đề: bản đồ yêu cầu ghi rõ đây là bài tập 3.17, không phải phương trình đánh số của sách; bản ghi chú chỉ nói ở mục "Tài liệu đọc" cuối phần 7 ("Bellman cho q là bài tập 3.17"), tách khỏi vị trí công thức.
> - Bằng chứng: khối công thức q_π(s,a)=Σ_{s',r}p(s',r|s,a)[r+γΣ_{a'}π(a'|s')q_π(s',a')] ở phần 5 không có chú thích nguồn; chỉ mục đọc ở phần 7 mới nêu.
> - Sửa: thêm một câu ngay sau công thức trong phần 5: "Phương trình này là nội dung bài tập 3.17 của sách, không phải một phương trình đánh số (3.17)."
>
> **3. (Nhẹ) Phần 6, khối proof "Tồn tại và duy nhất" — câu diễn đạt thừa từ.**
> - Vấn đề: "ma trận xác suất trên tập trạng thái hữu hạn — phần tử không âm, từng hàng tổng bằng 1 (chuẩn vô cùng của ma trận ||P^π||_∞=1)" lặp khái niệm "chuẩn vô cùng của ma trận" ngay trước ký hiệu chuẩn, gây đọc vấp.
> - Bằng chứng: câu mở đầu đoạn *Tồn tại* trong khối proof.
> - Sửa: viết gọn: "P^π là ma trận xác suất (phần tử không âm, từng hàng tổng bằng 1), nên ||P^π||_∞=1; với 0≤γ<1:"
>
> **4. (Nhẹ) Phần 7, bảng hw02 — gộp Bài 7 và Bài 8 thành một hàng "7–8" trong khi nguồn tách vai: Bài 7 là quan hệ v–q, Bài 8 là Bellman.**
> - Vấn đề: hàng gộp làm mất phân biệt nhiệm vụ giữa hai bài; phần văn dưới cũng chỉ mô tả chung "nối q với v".
> - Bằng chứng: hàng "7–8 | Nối q với v, giải thích Bellman".
> - Sửa: tách thành hai hàng: "7 | Quan hệ v–q | Công thức trung bình và ý nghĩa"; "8 | Bellman cho v và q | Ý nghĩa từng thành phần".
>
> ## Đã kiểm, không có lỗi
> Mạch ví dụ robot xuyên suốt 7 phần với các giá trị nhất quán; các cặp nối vào/ra phần 1→2, 2→3, 4→5, 5→6, 6→7 rõ ràng; không có AI-slop (không câu rỗng, không lặp khuôn mẫu); không có chỉ dẫn người viết hiển thị; không thêm π/γ vào bộ mô hình phần 2; không kết luận chính sách tối ưu từ so sánh q; phân biệt p=1 với π=1/2 đúng ở phần 7.


### Hợp nhất và quyết định sau rà soát

| Mức độ báo cáo | Phần | Vấn đề và bằng chứng kiểm lại | Quyết định |
|---|---|---|---|
| Nghiêm trọng (phản biện) | 4 | Nhận định dùng $\mathbb E_\pi$ trước giải thích không đúng: bản gửi đã giải thích trước công thức $21/8$. | Không đảo định nghĩa $v/q$ lên trước ví dụ. Đưa giải thích $\mathbb E_\pi$ lên ngay sau chính sách để dễ đọc; lượt rà lại xác nhận đủ tiên quyết. |
| Trung bình | 5 | Giá trị tương lai đã lấy trung bình theo cùng chính sách. | Thêm một câu sau công thức $q$ theo $v$; giữ thứ tự suy diễn. |
| Trung bình (phản biện) | 6 | Reviewer nói thiếu ví dụ gộp L, nhưng đoạn trước bảng đã tính Chờ/Sạc và thưởng trung bình. | Giữ đoạn tính; thêm câu nêu mục đích viết gọn hệ Bellman. Không thêm ký hiệu $P^\pi$ trước khi định nghĩa. |
| Trung bình (mạch) | 5 | Nguồn bài tập 3.17 vốn ở cuối bài. | Thêm dẫn nguồn ngay sau Bellman cho $q$. |
| Nhẹ | 3–6 | Câu cố định $\gamma$ ngắt giải thích bảng; phạm vi tổng đứng trước ví dụ; câu về chuẩn dài; khoảng trắng thừa. | Chuyển câu về $\gamma$ xuống sau lời giải thích bảng, phạm vi tổng đến ngay trước suy diễn; rút câu về chuẩn và sửa khoảng trắng. |
| Nhẹ | 7 | Bài 7–8 gộp chung. | Tách hàng. Bài 8 chỉ yêu cầu Bellman cho $v$ theo hw02; bác đề xuất thêm $q$ vào yêu cầu Bài 8. Thêm tham chiếu phần 5/6 bằng văn ngắn, không tăng cột bảng. |
| Nhẹ | 3 | Đề nghị thêm ví dụ trạng thái hết pin làm terminal. | Không thêm: dễ xung đột robot tiếp diễn. Điều kiện đủ cho kỳ vọng hữu hạn đã được nêu trực tiếp. |
| Nhẹ | 4, 6 | Diễn đạt nhánh con cùng điểm; “hai cách đọc cùng phép trung bình”; nhiều số $1/2$ trong bảng. | Làm rõ hai nhánh con; nêu $v$ là trung bình $q$ theo chính sách; chỉ rõ cột Thưởng trung bình của hàng L. |

### Đánh giá các lượt rà lại

- Rà sư phạm phần 4 cùng đoạn liên quan phần 5/6 xác nhận không có lỗi nghiêm trọng; giữ ví dụ trước định nghĩa và ví dụ gộp trước bảng. Ba chỉnh nhẹ về nhánh con, quan hệ $v/q$ và cột thưởng đã được áp dụng. Không thêm câu nhắc “theo quy ước phần 4” vì quy ước ép hành động đã rõ trong chính đoạn đó.
- Rà mạch toàn văn nhầm thuật ngữ “episode” (lượt) với $\mathbb E_\pi$ và đòi dời định nghĩa lượt sang sau chính sách; bác vì hai khái niệm không liên quan về ký hiệu. Giữ bài có lượt ở phần 3. Không cắt ví dụ gộp chỉ vì bảng nhắc lại kết quả: ví dụ giải thích cách thu được bảng. Hai câu nối phần 4/5 được chuyển vị trí như bảng quyết định trên.
- Rà toán phần 6 sau patch đưa ra các nhận định tự mâu thuẫn: cho rằng cách viết phân số bằng LaTeX khác $15/8$, lệnh tfrac là chuỗi vô nghĩa, dấu ngoặc đã đóng là thiếu, phép nhân ma trận bắt buộc có dấu chấm, và đề nghị đổi $\gamma$ thành $\gamma^k$ trong bất đẳng thức một bước. Bác toàn bộ các nhận định này bằng tệp thực tế, renderer KaTeX không lỗi, phép tính phân số chính xác và phép trừ hai phương trình. Không sửa công thức đúng để đáp ứng báo cáo sai.
- math-final: gọi lại cùng mô hình với gói toán thu hẹp, giữ nguyên giả thiết và đủ bước chứng minh, reasoning effort low. Xác nhận Neumann, tính duy nhất, nghiệm hệ và ba giá trị hành động đều đúng. Đây là rà toán cụ thể, không thay cho rà toàn bài ban đầu.
- flow-final: rà lại phần 4, đầu phần 5 và ví dụ gộp phần 6, kèm ranh giới phần 3 và bản đồ toàn tuyến. Xác nhận mạch vào–ra, vị trí kỳ vọng và ví dụ trước định nghĩa; không có lỗi chặn. Lượt này không thay cho báo cáo toàn văn trước đó.


### Rà lại toán cụ thể — bằng chứng sau chỉnh

> **Kết luận: Toán đúng, không có lỗi.**
>
> Đã tự kiểm 3 bước chính:
>
> 1. **Chuỗi Neumann và tính duy nhất:**
>    $v = \sum_{k\ge0} \gamma^k P_\pi^k r_\pi$ đúng vì $\| \gamma P_\pi \|_\infty = \gamma \cdot 1 < 1$. Với hai nghiệm $v,w$, đặt $d=v-w$:
>    $d = \gamma P_\pi d \Rightarrow \|d\|_\infty \le \gamma \|d\|_\infty \Rightarrow d=0$. Đúng.
>
> 2. **Giải hệ robot:**
>    $v_H = 2 + (v_H+v_L)/4$, $v_L = 1/2 + (v_H+v_L)/4$.
>    Trừ: $v_H - v_L = 3/2$. Thay vào phương trình $v_L$:
>    $v_L = 1/2 + (2v_L + 3/2)/4 = 7/8 + v_L/2 \Rightarrow v_L = 7/4$, $v_H = 13/4$. Đúng.
>
> 3. **Các giá trị q và tổng theo π:**
>    $q_L^{\text{cho}} = 1 + \frac12 \cdot \frac74 = \frac{15}{8}$.
>    $q_L^{\text{sac}} = \frac12 \cdot \frac{13}{4} = \frac{13}{8}$.
>    $q_L^{\text{tim}} = \frac12(2 + \frac12\cdot\frac74) + \frac12(-3 + \frac12\cdot\frac{13}{4}) = \frac12(\frac{23}{8}) + \frac12(-\frac{11}{8}) = \frac{12}{16} = \frac34$.
>    Tổng $\sum_a \pi q = \frac12(\frac{15}{8}+\frac{13}{8}) = \frac{14}{8} = \frac74$. Đúng.
>
> Không có lỗi về vế hay bước nào. Các phép tính số học và đại số đều chính xác.


### Rà lại các câu nối — bằng chứng sau chỉnh

> ## Báo cáo rà soát (phần 4, đầu phần 5, đoạn gộp phần 6)
>
> **Kết luận chung: không có lỗi chặn. Các mạch nối đúng, thuật ngữ nhất quán theo quy ước đã chốt.**
>
> **Lỗi 0 — kiểm tra thuật ngữ (thấp):**
> - Vai trò: xác nhận sửa của full review trước.
> - Bằng chứng: trong toàn bộ phạm vi trích, không xuất hiện "episode" lẫn lộn với $\mathbb E_\pi$; "$\mathbb E_\pi$" được định nghĩa **sau** khi π ra đời ở mục "Chính sách là phân phối trên hành động" (phần 4) và dùng ngay ở công thức 21/8 — đúng thứ tự đã thống nhất. Không cần chỉnh gì.
>
> **Kiểm tra kết nối:**
> - 3→4: phần 4 mở bằng "Bảng xác suất phản hồi $p$ ở phần trước", nối vào phần 3 đúng.
> - 4 nội bộ: bảng chính sách → π → cây hai bước (21/8 = 3·½ + 5/2·¼ + 2·¼ ✓) → $v_\pi$ → ấn định hành động đầu → $q_\pi$; lối ra "Phần 5 sẽ biểu diễn $v_\pi$ bằng trung bình $q_\pi$" đúng trỏ Bellman.
> - 5→6: đoạn gộp mở "Cùng hệ Bellman đã giải có thể viết gọn…" nối đúng vào hệ ở đầu phần 5; phép tính bảng: hàng H (1/2, 1/2, thưởng 2), hàng L (1/2, 1/2, thưởng 1/2) đều khớp nhánh Chờ/Sạc ở phần 5 ✓.
> - Quy ước phạm vi tổng thưởng (phần 3, sau mẫu $L$) và câu cố định γ vào π sau lời giải thích bảng đã đúng vị trí.
>
> **Yêu cầu giữ đã đáp ứng:** lời giải thích gộp tại L trước bảng ở phần 6 **còn nguyên**, bảng chỉ nhắc lại số ✓.
>
> **Lưu ý phạm vi (không phải lỗi):** đoạn trích phần 5 chỉ đến phương trình tại L, chưa có phần giải hệ; các phần 1–3 và 6–7 còn lại được xác nhận không đổi mạch theo điều phối, ngoài phạm vi trích này nên không kiểm lại.

### Kiểm định cuối trên tệp thực tế

- Bảy phần ghi chú, 21 câu hỏi và 21 lời giải; bảy ID comment duy nhất; ánh xạ đủ 50 slide. Không còn Student/Racing Car, mã topic cũ hay trường chỉ dẫn tác giả trên nội dung người học.
- Tự tính bằng phân số chính xác: mô hình chuẩn hóa, thưởng L–Tìm bằng $-1/2$, hai tiền tố ba thưởng cho $3/2$ và $7/4$, kỳ vọng hai bước $21/8$, nghiệm $v_H=13/4$, $v_L=7/4$, ba giá trị hành động tại L bằng $3/4$, $15/8$, $13/8$; thế vào hệ cho sai số bằng 0. Ma trận chuyển và thưởng trung bình khớp bảng.
- Material viewer qua reloadserver cổng 8765: 1280×720 và 390×844, 438 công thức KaTeX, 7 SVG, 45 liên kết mục lục, 7 khối lời giải. Không lỗi JavaScript, HTTP hay KaTeX; không tràn toàn trang. Hình rộng và công thức dài cuộn ngang trong vùng nội dung theo CSS sẵn có. Mở/đóng lời giải bằng bàn phím và sự kiện in hoạt động.
- Nội dung Markdown qua HTTP khớp tệp trong worktree. Đã bấm “Mở ghi chú” từ thẻ Bài 3 của index ở cả hai kích thước và xác nhận mở đúng bản bảy phần mới.
- Đã xem trực tiếp các SVG dùng lại và bố cục ghi chú. Không thêm hình, ngoại lệ raster hay phụ thuộc mạng. Phạm vi là tài liệu trong material-viewer; không sửa hoặc tuyên bố rà deck bằng Codex Slides.
- SHA-256 của bản ghi chú đã kiểm: 0e62f470b3adba08a2c35e667b7d6458ab25d375570951b80087048e1031e9e6.
- Sau hợp nhất, không còn lỗi chặn bàn giao hoặc nghiêm trọng chưa xử lý. Các báo cáo sai đã có quyết định kèm bằng chứng và kết quả rà lại.

## Đợt sửa 2026-10-12 — Giai đoạn I: ghi chú bài giảng

### Tác tử và phạm vi

- Vai: tác tử soạn ghi chú bài giảng (viết tệp), theo `brief_note_writer.md` của điều phối viên. Loại tác tử ghi theo brief: `general-purpose`; mô hình Claude Opus 5.5 (`claude-opus-5-5`), mức `high`. Không commit, không push.
- Tệp đã ghi: `2627-1/materials/lec-03/lecture-note.md` (viết lại toàn bộ); ba SVG mới `2627-1/img/lec-03/chapter-structure.svg`, `backup-diagrams.svg`, `gridworld-5x5.svg` (mỗi tệp có `<title>`, `<desc>`, `role="img"`; tín hiệu không dựa vào màu: vòng tròn rỗng/chấm đặc, viền đứt, nhãn chữ). Không sửa deck, outline, storyboard, index, CSS, viewer, notebook, SVG cũ.
- Đầu vào đã đọc: `quyet-dinh-chuan-2026-10-12.md`; `revision-plan-2026-10-12.md` (mục A, B, C, D); `AGENTS.md` các mục brief chỉ định; mẫu `materials/_templates/lecture-note.md`; ghi chú mẫu math-4-AI Bài 07 (chỉ cách trình bày); ghi chú cũ và deck hiện tại của Bài 03; ghi chú cũ Bài 02 (để phát biểu lại tiên quyết); `hw02.pdf`; ô Markdown và output đã nhúng của notebook CartPole Bài 04; `no-ai-slop` (`SKILL.md`, `eval.md`); `quill/references/workflows.md` (Outline, Threads, Concept, Revise); Sutton và Barto (2018) chương 3 và §4.1 trên bản PDF (trang in = trang PDF − 22); giáo trình *Học máy thống kê* chương 06 (`sec_mdp_introduction.tex`, `sec_dynamic_progamming.tex`); Bài giảng gốc PPTX trang 26–60.

### Giáo trình đã tham khảo theo mục

Chỉ tham khảo cách dẫn dắt, ví dụ và diễn giải; không dịch, không chép đoạn văn.

| Mục ghi chú | Giáo trình, mục và trang | Điều lấy sang |
|---|---|---|
| Mở chương, Mục 1 | Sutton và Barto (2018) §3.1, tr. 47–53: (3.1)–(3.6), tính Markov là hạn chế đặt lên trạng thái (tr. 49), ví dụ 3.3 robot thu gom lon (tr. 52–53); SML `sec_mdp_introduction.tex` (tính chất Markov, bộ $\langle S,A,T,R,\gamma\rangle$); Bài giảng gốc tr. 29, 49 | Thứ tự Markov → $p$ → MDP; quy ước $R_{t+1}$; lạm dụng ký hiệu $p$ ba đối số; câu đối chiếu SML ở Bảng ký hiệu và sau Định nghĩa 03.7 |
| Mục 2 | Sutton và Barto (2018) §3.3–3.4, tr. 54–58: (3.7)–(3.11), mục tiêu cận thị khi $\gamma=0$ (tr. 55), trạng thái hấp thụ; SML "Giá trị của quỹ đạo" $U(\tau)$; Bài giảng gốc tr. 36–38 | Mệnh đề 03.10 (quy ước đệm), Nhận xét 03.12, đối chiếu $U(\tau)=G_0$ |
| Mục 3 | Sutton và Barto (2018) §3.5, tr. 58: (3.12)–(3.13); SML chính sách đơn định và ngẫu nhiên; Bài giảng gốc tr. 39, 52–53 | Định nghĩa 03.13, 03.15, 03.16; thí nghiệm ấn định hành động đầu |
| Mục 4 | Sutton và Barto (2018) tr. 59–62: (3.14), sơ đồ dự phòng của $v_\pi$ và $q_\pi$, bài tập 3.12, 3.13, 3.17–3.19; SML `sec_dynamic_progamming.tex` ($V^\pi$ đệ quy, $Q^\pi$); Bài giảng gốc tr. 44–46, 56–57 | Định lý 03.21, Mệnh đề 03.22–03.23, Hệ quả 03.24; hình `backup-diagrams.svg` vẽ lại |
| Mục 5 | Sutton và Barto (2018) tr. 60 (giá trị là nghiệm duy nhất của phương trình Bellman), §4.1 tr. 74 (tồn tại và duy nhất khi $\gamma<1$ hoặc bảo đảm kết thúc); Puterman (1994) §6.1 (dẫn mục, không ghi trang); Bài giảng gốc tr. 30, 34, 47–48; Bài tập tuần 2 bài 3–4 | Định nghĩa 03.26, Định lý 03.28 (Neumann), Nhận xét 03.30 |
| Tình huống | Sutton và Barto (2018) ví dụ 3.5 và hình 3.2 tr. 60, bài tập 3.14; ví dụ 3.4 tr. 56; notebook CartPole Bài 04 (phần 5, 6.2, 8.1, 8.3) | Tình huống 03.1 (vẽ lại `gridworld-5x5.svg`), Tình huống 03.2, Bài tập 03.15 |

### Số hiệu cuối cùng

- Bộ đếm chung: Định nghĩa 03.1 (quỹ đạo, lịch sử), 03.2 (tính Markov), Nhận xét 03.3, Định nghĩa 03.4 (hàm động lực), Nhận xét 03.5, Mệnh đề 03.6, Định nghĩa 03.7 (MDP hữu hạn), 03.8 (lượt, hai loại nhiệm vụ), 03.9 (lợi tức), Mệnh đề 03.10, 03.11 (cận), Nhận xét 03.12, Định nghĩa 03.13 (chính sách Markov dừng), Mệnh đề 03.14 (xác suất đoạn quỹ đạo), Định nghĩa 03.15 ($v_\pi$), 03.16 ($q_\pi$), Nhận xét 03.17, Bổ đề 03.18, 03.19, 03.20, Định lý 03.21 (Bellman cho $v_\pi$), Mệnh đề 03.22, 03.23, Hệ quả 03.24 (Bellman cho $q_\pi$), Nhận xét 03.25, Định nghĩa 03.26 (chuỗi Markov, MRP cảm sinh), Mệnh đề 03.27 (dạng ma trận), Định lý 03.28 (nghiệm duy nhất, Neumann), Thuật toán 03.29, Nhận xét 03.30, 03.31.
- Ví dụ 03.1–03.18: robot; một bước; hai lịch sử; phản ví dụ hai phòng; bảng phản hồi; L–Tìm; bộ MDP; hai dãy thưởng; cận 6; chính sách chia đều; kỳ vọng hai bước từ H ($21/8$); ba thí nghiệm từ L ($1/8$, $5/4$, $1$); phương trình tại L; hai nhánh L–Tìm; hệ và nghiệm $(13/4,\,7/4)$; kiểm bằng $q$ ($15/8$, $13/8$); gộp nhánh, $P^\pi$, $r^\pi$; nghịch đảo và chuỗi Neumann.
- Bài tập 03.1–03.9 trong các mục; 03.10–03.15 củng cố (nhận biết 03.10, 03.11; tính toán 03.12, 03.13; vận dụng 03.14, 03.15). Số 03.16 trở đi để dành cho `exercises.md`. Tình huống 03.1 (lưới 5×5), 03.2 (CartPole rời rạc hóa).
- `note-topic-id`: `lec-03-part-01` (§1.1–1.2), `-02` (§1.3–1.5), `-03` (§2), `-04` (§3), `-05` (§4), `-06` (§5), `-07` (Tình huống; thay chủ đề cũ "Tổng hợp và vận dụng"), `-08` (Tóm tắt, bài tập củng cố; mới), `-09` (cầu nối xác suất, đặt trước Kiến thức tiên quyết; mới), `-10` (đọc thêm; mới).

### Số liệu đã tính lại (phân số chính xác bằng Python `fractions`)

$p$ chuẩn hóa; $r(\mathrm L,\mathrm{tim})=-1/2$; $(0,2,2)\to3/2$, $(1,1,1)\to7/4$; kỳ vọng hai bước từ H $21/8$, từ L $9/8$; ba thí nghiệm từ L $1/8$, $5/4$, $1$; $v_\pi=(13/4,\,7/4)$ bằng khử thế, nghịch đảo $(I-\gamma P^\pi)^{-1}=\bigl(\begin{smallmatrix}3/2&1/2\\1/2&3/2\end{smallmatrix}\bigr)$ và chuỗi Neumann ($(P^\pi)^2=P^\pi$); $q_\pi(\mathrm L,\cdot)=(3/4,\,15/8,\,13/8)$; $q_\pi(\mathrm H,\mathrm{tim})=13/4$, $q_\pi(\mathrm H,\mathrm{cho})=21/8$; luôn Chờ tại L $v=(10/3,\,2)$; robot $\beta=3/4$: $r(\mathrm L,\mathrm{tim})=3/4$, $q_\pi(\mathrm L,\mathrm{tim})=29/16$; lượt $T=3$, $R=(1,-1,2)$, $\gamma=0{,}9$: $G=(1{,}72;\,0{,}8;\,2;\,0)$; cận $v_\pi(\mathrm H)\in[9/8,\,33/8]$. Lưới 5×5: giải hệ 25 ẩn bằng khử Gauss trên số hữu tỉ, khớp hình 3.2 của Sutton và Barto sau làm tròn; $v(\mathrm A)=8{,}789=10+0{,}9\cdot(-1{,}345)$, $v(\mathrm B)=5{,}322$, góc trên trái $3{,}309$, ô giữa $0{,}673$, ô cạnh trái hàng 3 $0{,}051$ đều thỏa (4.5) với giá trị ba chữ số. CartPole: $(1-0{,}99^9)/0{,}01\approx8{,}65$. Số liệu notebook chỉ lấy từ output đã nhúng (324 ô, $M=200$, entropy $1{,}815$ và $1{,}052$ nat, phần dư $2{,}1\cdot10^{-14}$, $v_{\pi_0}\in[6{,}335;\,31{,}080]$, $84{,}473$ so với $95{,}377\pm0{,}370$, chênh $10{,}904$, cắt ngắn $\le0{,}657$, năm hạt giống mô hình $219{,}2$–$500{,}0$).

### Sai khác so với kế hoạch B và lý do

- Thêm Ví dụ 03.18 (nghịch đảo và chuỗi Neumann cho robot) để có bước tính tay của phần (c) Định lý 03.28 trước Thuật toán 03.29; B2 dừng ở Ví dụ 03.17.
- Mệnh đề 03.14 có chứng minh đầy đủ (B2 không ghi `proof`). Bổ đề 03.20 chứng minh bằng quy nạp theo số bước rồi qua giới hạn với cận phần đuôi; Bước 1 lặp lại lập luận của Mệnh đề 03.14 để chỉ rõ chỗ dùng giả thiết, theo yêu cầu "chứng minh quy nạp" của điều phối viên. Bổ đề 03.20 thêm phần (c) trả lại tham chiếu tiến của Định nghĩa 03.15 (kỳ vọng không phụ thuộc $t$).
- Định nghĩa 03.16 nêu rõ $q_\pi(s,a)$ khi $\pi(a\mid s)=0$ bằng quá trình ấn định hành động; Mệnh đề 03.22 chứng minh trên quá trình đó.
- Định lý 03.21 và 03.28 phát biểu cho phần thưởng bị chặn và $\gamma<1$; nhiệm vụ có kết thúc với $\gamma=1$ chỉ nêu ở Phạm vi, dẫn Sutton và Barto (2018, §4.1, tr. 74), không chứng minh.
- Định lý 03.28 chứng minh khả nghịch bằng hạt nhân tầm thường (chuẩn cực đại) và chuỗi Neumann bằng khai triển lặp quy nạp; không dùng chuẩn ma trận cảm sinh.
- Mục 7 cũ giải thể: ba giá trị $q_\pi(\mathrm L,\cdot)$ thành Bài tập 03.9 và đoạn "Trở lại bài toán mở đầu" trong Tóm tắt chương (dùng `robot-p07-three-actions-values.svg`); bảng hw02 bỏ khỏi thân bài, hw02 dẫn ở Hướng dẫn đọc thêm.
- Bài tập 03.15 thay "mô hình hóa theo hw02 bài 10" của B4 bằng kiểm phương trình Bellman trên lưới 5×5 (theo Sutton và Barto bài tập 3.14), vì bài mô hình hóa mở đã có ở `exercises.md` (kế hoạch C, 03.18) và cần dữ kiện kiểm được trong ghi chú. Bài tập 03.10 dùng cờ ca-rô $3\times3$ để tránh khẳng định về luật hòa cờ vua.
- Ví dụ 03.4 (phản ví dụ) dùng robot luân phiên hai phòng, số liệu sư phạm tự xây dựng; Bài tập 03.1(b) dùng robot đặt cố định ở một trong hai vị trí để lịch sử tiết lộ vị trí.
- Thuật ngữ "Bài giảng gốc (2025–2026), trang N" ứng với số trang PPTX `lecture2-3-MDPswithKeyConcepts.pptx`.
- Độ dài: khoảng 24 000 từ (âm tiết) văn xuôi không kể công thức và `alt` (28 750 theo `wc -w`), vượt đích 13 000–15 000 của B4 và mức "thường" 8 000–20 000 của `AGENTS.md`. Lý do: 31 kết quả đánh số với chứng minh theo bước, 18 ví dụ có kiểm tra lại, 15 bài tập có lời giải đầy đủ, hai tình huống. Các chỗ có thể rút nếu rà soát yêu cầu: Nhận xét 03.5, đoạn "Trong thực hành" sau Mệnh đề 03.6 (trùng một phần với đoạn sau Định nghĩa 03.4), Bước 1 của Bổ đề 03.20 (trùng Mệnh đề 03.14), Bài tập 03.7.
- SVG cũ không dùng trong ghi chú (để giai đoạn deck quyết định): `robot-p02-uncertain-feedback.svg`, `robot-p03-reward-timeline.svg`, `robot-p04-continuing-branches.svg`, `robot-p04-policy-choices.svg`, `robot-p05-one-step-lookahead.svg`, `robot-p07-branch-wait.svg`. `alt` trong ghi chú được viết lại theo nội dung hình thật; `aria-label` dính chữ trong SVG cũ (ví dụ "thưởng2") chưa sửa, thuộc giai đoạn deck.

### Giới hạn còn lại

- Kết quả Bài 02 dẫn bằng "ghi chú Bài 02, Mục k" theo cấu trúc mới trong kế hoạch Bài 02 (Mục 1 vòng tương tác, Mục 2 tính Markov, Mục 3 chính sách, Mục 4 lợi tức, giá trị, mô hình), kèm phát biểu lại; Bài 04–08 dẫn bằng tên, chưa có số hiệu. Đợt đồng bộ sau thay bằng số hiệu `0N.k`.
- Puterman (1994) §6.1 và Bertsekas (2019) "chương về bài toán vô hạn chiết khấu" dẫn theo mục, chưa đối chiếu trên bản sách.
- Số liệu CartPole là một lần chạy đã nhúng trong notebook; con số chênh $10{,}904$ phụ thuộc cách chia ô và hạt giống.
- Chỗ đề nghị tác tử rà toán soi kỹ: điều kiện xác suất dương và quá trình xuất phát tại $s$ trong Bổ đề 03.20; định nghĩa $q_\pi$ khi $\pi(a\mid s)=0$ và Bước 1–2 của chứng minh Mệnh đề 03.22; Bước 1 của Định lý 03.28 với $P^\pi$ dưới ngẫu nhiên (có trạng thái kết thúc); câu đọc $(P^\pi)^kr^\pi(s)=\mathbb E_\pi[R_{k+1}\mid S_0=s]$ sau Định lý 03.28; khẳng định ở Bỏ giả thiết của Định lý 03.28 rằng với $\gamma=1$ hệ của robot vô nghiệm (cộng hai phương trình cho $0=5/2$); lập luận vật lý của Bài tập 03.11.

### Tự kiểm `no-ai-slop` (chế độ Edit) và `quill`

- Phạm vi: toàn bộ `lecture-note.md`. Đối chiếu `eval.md`: giữ ý nguồn, không thêm số liệu không căn cứ (mọi bộ số tự xây dựng có nhãn); không từ cấm; không câu hỏi tu từ; không câu cảm thán; gạch dài chỉ ở tiêu đề `#` và một ô bảng; không chữ đậm trang trí ngoài nhãn giai đoạn và nhãn giả thiết theo `AGENTS.md`.
- Đã sửa trong lượt tự kiểm: ba câu "Mục này …" làm chủ ngữ tài liệu và một đoạn "Mục 1 mô tả …, Mục 2 gộp …" đổi sang giọng "chúng ta"; một câu hỏi ở 1.2 đổi thành câu trần thuật; bỏ khẳng định không có căn cứ "giải trực tiếp nhanh hơn mọi phương pháp lặp" và "không khả thi", thay bằng số phép tính; bỏ câu tham chiếu tới tệp bài tập chưa có; sửa phép kiểm xác suất trong lời giải Bài tập 03.1.
- Còn chấp nhận: năm đoạn kết mục cùng mở "Như vậy" và có "Tuy nhiên", vì `AGENTS.md` quy định cấu trúc ba ý của đoạn kết; các cặp "X, không phải Y" giữ lại khi chúng là phân biệt toán học cần thiết (kỳ vọng với giá trị thực nhận, cận với giá trị, xác suất chính sách với xác suất phản hồi).
- `quill` (Outline, Threads, Concept, Revise dùng làm bảng kiểm, không tạo `quill.json`): thứ tự khái niệm trạng thái Markov → $p$ → MDP → lợi tức → chính sách → $v_\pi$, $q_\pi$ → Bellman → MRP → dạng ma trận → thuật toán; mỗi ký hiệu xuất hiện sau định nghĩa hoặc dòng nhắc lại. Các "mạch mở" đều đóng: tính không phụ thuộc $t$ của $v_\pi$ (mở ở Định nghĩa 03.15, đóng ở Bổ đề 03.20(c)); $q_\pi$ khi $\pi(a\mid s)=0$ (mở ở Định nghĩa 03.16, đóng ở Mệnh đề 03.22); tính duy nhất (mở ở Định lý 03.21, đóng ở Định lý 03.28); câu hỏi tối ưu (mở ở Ví dụ 03.16, chuyển rõ sang Bài 04 ở Nhận xét 03.31, Bài tập 03.8–03.9, Tóm tắt).

### Kết quả hai script

- `note_check.py`: 31 môi trường bộ đếm chung (03.1–03.31), 18 ví dụ, 15 bài tập, không khoảng trống, không trùng; 15 `hint`, 15 `solution`, 13 `proof`, 2 `application`; không khối lạ, không khối lồng, không khối thiếu số hiệu; không mẫu câu cấm; 0 dấu `\(`, `\[`.
- `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html` (server cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 109 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn ngang trang (lần chạy đầu có một công thức nội dòng dài ở Bổ đề 03.20(a) gây tràn ở 390 px; đã tách). Kiểm thêm bằng script riêng: không công thức khối nào tràn khung ở 1600 px sau khi tách mười công thức dài thành `aligned` nhiều dòng; đã xem ảnh chụp Định lý 03.21, chứng minh Bổ đề 03.20, Mệnh đề 03.27, Định lý 03.28 (390 px), Bảng ký hiệu (390 px), Tình huống (1600 px) và ba SVG mới.

## Đợt sửa 2026-10-12 — Giai đoạn I: chỉnh sửa theo hai báo cáo rà soát

Tác tử soạn ghi chú (cùng tác tử của mục trên; Claude Opus 5.5, mức `high`) sửa theo `review-03-A.md` (vai toán: 1 nghiêm trọng, 6 trung bình, 10 nhẹ) và `review-03-B.md` (vai mạch viết: 2 nghiêm trọng, 11 trung bình, 17 nhẹ) cùng quyết định của điều phối viên. Tệp sửa: `materials/lec-03/lecture-note.md` (viết lại theo từng mục), mục này của review-log. Không sửa SVG; không commit. Số dòng trong cột "Dòng mới" là của tệp sau sửa.

### Số từ

- Trước: 28 750 từ theo `wc -w` (khoảng 24 000 âm tiết văn xuôi).
- Sau: 23 000 từ theo `wc -w`. Vượt đích khoảng 22 000 của điều phối viên khoảng 1 000 từ và vượt mức "thường" 20 000 của `AGENTS.md` khoảng 3 000 từ. Lý do: các khối bắt buộc (31 kết quả đánh số với chứng minh theo bước, 17 ví dụ có kiểm tra lại, 14 bài tập có lời giải, 2 tình huống) chiếm khoảng 14 000 từ theo ước tính của vai B; phần tăng thêm so với dự tính của vai B đến từ các bổ sung bắt buộc của vai A (Bổ đề 03.20(c)(d) và phân phối đầu, quy ước trạng thái hấp thụ, kiểm tra đầu vào của thuật toán, câu đổi thứ tự kỳ vọng và chuỗi) và bước trực giác $v_\pi$ (N2). Đã làm toàn bộ nhóm A, nhóm B, nhóm C và ba mục được duyệt của nhóm D.

### Bốn gợi ý cắt của tác tử soạn (theo đánh giá của vai B)

1. Nhận xét 03.5: giữ ý tính dừng khác tính Markov, gộp ý phản hồi đồng thời và giả thiết thưởng cố định thành một đoạn (dòng 292).
2. "Trong thực hành" sau Mệnh đề 03.6: bỏ; ý mảng thưởng bằng $1$ gộp vào đoạn "Trong thực hành" sau Định nghĩa 03.4 (dòng 298).
3. Bước 1 của Bổ đề 03.20: thay bằng dẫn (3.2); lập luận quy nạp chuyển vào chứng minh Mệnh đề 03.14, viết lại thành quy nạp theo $K$ (dòng 625–640, 950).
4. Bài tập 03.7: bỏ câu (a); giữ câu chỗ dùng tính Markov và thêm câu chỗ dùng tính dừng (dòng 1180).

### Phát hiện và xử lý

| Mã | Mức | Xử lý | Trạng thái | Dòng mới |
|---|---|---|---|---|
| A1 | nghiêm trọng | Bỏ câu "lợi tức trung bình … 219,2 tới 500,0"; các số còn lại của Tình huống 03.2 đều là lợi tức chiết khấu ($\le100$) | đã sửa | 1564 |
| A2 | trung bình | Thêm bước 1 kiểm tra đầu vào và kiểm tra tổng hàng $P^\pi\le1$ ở bước 3; bước 6 chỉ còn kiểm sai số số học | đã sửa | 1443–1452 |
| A3 | trung bình | Định nghĩa 03.16 thống nhất bằng quá trình ấn định $(s,a)$; thêm Bổ đề 03.20(d); Điều kiện áp dụng ghi "chính sách chỉ cần được tuân theo từ thời điểm đang xét"; Mệnh đề 03.22, 03.23 chứng minh qua (b), (d) | đã sửa | 724–735, 909–951, 1090, 1112 |
| A4 | trung bình | Quy ước trạng thái hấp thụ (hành động giả, phần thưởng $0$) ghi ở Nhận xét 03.10 và nhắc một lần ngay trước Mệnh đề 03.14; Mệnh đề 03.14, Bổ đề 03.20 dẫn quy ước này | đã sửa | 460, 610 |
| A5 | trung bình | Định nghĩa 03.13 nêu phân phối đầu $\mu$; Định nghĩa 03.15 định nghĩa $v_\pi(s)=\mathbb E_\pi[G_0\mid S_0=s]$ trên quá trình xuất phát tại $s$ và giải thích ký hiệu; Bổ đề 03.20(c) chứng minh trùng $\mathbb E_\pi[G_t\mid S_t=s]$ với mọi $t$, mọi phân phối đầu | đã sửa | 589–604, 678–690, 909 |
| A6 | trung bình | Bỏ Bài tập 03.11 khỏi ghi chú (điều phối viên chọn bỏ); bản sửa theo đề xuất của vai A chuyển cho `exercises.md` (dưới) | đã xử lý | — |
| A7 | trung bình | Số mẫu mỗi ô viết $N_{\text{mẫu}}=200$; $M$ chỉ còn nghĩa cận phần thưởng | đã sửa | 298, 1554 |
| A8 | nhẹ | "kỳ vọng của hai số hạng đầu của lợi tức trong ba thí nghiệm định nghĩa $q_\pi(\mathrm L,\cdot)$" | đã sửa | 735 |
| A9 | nhẹ | "Mọi lợi tức của robot với $\gamma=1/2$" | đã sửa | 522 |
| A10 | nhẹ | Bổ đề 03.20 ghi $s\in\mathcal S$; Bước 1 nhắc quy ước tích bằng $0$ | đã sửa | 913, 950 |
| A11 | nhẹ | Chuỗi Markov là $(\mathcal S,P^\pi)$ dưới ngẫu nhiên, nêu phần xác suất còn thiếu là xác suất tới trạng thái kết thúc; MRP là $(\mathcal S,P^\pi,r^\pi,\gamma)$ | đã sửa | 1290 |
| A12 | nhẹ | Câu diễn giải $(P^\pi)^kr^\pi$ thêm quy ước $R_{k+1}=0$ sau kết thúc và căn cứ đổi thứ tự kỳ vọng với chuỗi (đuôi chặn bởi $\gamma^KM/(1-\gamma)$) | đã sửa | 1399 |
| A13 | nhẹ | "Bước 2 và Bước 5 của chứng minh dùng $\gamma<1$" | đã sửa | 1406 |
| A14 | nhẹ | Bỏ câu "tổng được thay bằng tích phân mà không đổi lập luận"; còn "mọi kỳ vọng một bước là tổng hữu hạn" | đã sửa | 152 |
| A15 | nhẹ | Bỏ $\alpha$, viết "hai tham số xác suất của ví dụ gốc đều được chọn bằng $1/2$"; bỏ câu "quỹ đạo $L$ bước" (cùng câu đối chiếu SML ở Mục 2) | đã sửa | 108 |
| A16 | nhẹ | Bài tập 03.1(b) đưa chính sách "ở mọi bước Tìm hoặc Chờ, mỗi hành động $1/2$" vào Dữ kiện | đã sửa | 210 |
| A17 | nhẹ | Định nghĩa 03.4 viết $p$ là đối tượng gốc thỏa chuẩn hóa (1.3); (1.4) đúng mỗi khi sự kiện điều kiện có xác suất dương; đổi thứ tự hai nhãn (1.3), (1.4) | đã sửa | 266–282 |
| N1 | nghiêm trọng | Như A1 | đã sửa | 1564 |
| N2 | nghiêm trọng | Thêm đoạn trực giác trước Định nghĩa 03.15: kéo cây hai bước xuống mọi tầng, lấy trung bình lợi tức đầy đủ, nói rõ chưa phải định nghĩa | đã sửa | 676 |
| T1 | trung bình | Tách hoặc rút các đoạn dài (mở chương, Bảng ký hiệu, mở và kết các mục, 722, 741, 1149, 1540) | đã sửa | 78–86, 49–53, 576–582, 1397–1399 |
| T2 | trung bình | Đưa ra `$$` các công thức nội dòng dài ở Bổ đề 03.20 (1071, 1081), Bổ đề 03.19 (1035), Định lý 03.28 Bước 4 (1535); 1312 nằm trong câu (a) đã bỏ của Bài tập 03.7 | đã sửa | 875, 955–974, 1380 |
| T3 | trung bình | $N_{\text{mẫu}}$; dung sai $\delta$ thay $\tau$; bỏ "quỹ đạo $L$ bước"; bỏ câu đối chiếu SML ở 579, 1159; câu SML ở Bảng ký hiệu nói rõ $T$ của giáo trình khác $T$ của chương | đã sửa | 53, 1441 |
| T4 | trung bình | Định nghĩa 03.1 nêu $\mathcal S$, $\mathcal S^+$ | đã sửa | 133 |
| T5 | trung bình | Ví dụ 03.7 cũ bỏ (bộ MDP robot thành một câu); Ví dụ 03.15, 03.16, 03.17 (mới) và Bài tập 03.13 (mới) chép lại dữ kiện | đã sửa | 370, 1244, 1266, 1408, 1705 |
| T6 | trung bình | Bài tập 03.7(b) hỏi chỗ dùng tính dừng; mục tiêu 2 nhận Bài tập 03.10, 03.12 | đã sửa | 8–12, 1180 |
| T7 | trung bình | Như A14 | đã sửa | 152 |
| T8 | trung bình | Bỏ câu khoảng $6{,}335$–$31{,}080$ và thuật ngữ "tầm nhìn hiệu dụng" ở Mục 2; luật theo dấu góc chỉ xuất hiện ở Tình huống 03.2, sau định nghĩa | đã sửa | 533, 1554 |
| T9 | trung bình | Bỏ tham chiếu tiến MRP ở Mục 1.5 | đã sửa | 370–372 |
| T10 | trung bình | "Hậu quả quan sát được" nói rõ đổi sang chính sách khác và điều tạm chấp nhận (chính sách Markov dừng cố định trên ô; cách tìm thuộc Bài 04) | đã sửa | 1564 |
| T11 | trung bình | Bỏ các lần lặp "so sánh $q$ chưa chứng minh tối ưu" (giữ Nhận xét 03.31, Bài tập 03.9, Tóm tắt), "trung bình khác cực đại" (giữ Nhận xét 03.25), đối chiếu SML (giữ Bảng ký hiệu và Hướng dẫn đọc thêm) | đã sửa | — |
| nhẹ 741–743 | nhẹ | Không thêm khối Nhận xét mới để giữ bộ đếm chung; viết thành câu "Nhầm lẫn thường gặp là nghĩ đổi chính sách thì đổi mô hình …" | sửa một phần | 606 |
| nhẹ 1544 | nhẹ | Thêm "cộng hai phương trình được $0=5/2$, nên hệ vô nghiệm" | đã sửa | 1403 |
| nhẹ tài liệu làm chủ ngữ (379, 484, 1444, 1670, 1962) | nhẹ | Viết lại với "ta", "chúng ta" hoặc đối tượng làm chủ ngữ | đã sửa | — |
| nhẹ "ta" cho kế hoạch (391, 827, 835, 1403) | nhẹ | Đổi sang "chúng ta" | đã sửa | — |
| nhẹ ngoặc lồng (379, 443, 871, 1097, 1115, 1466) | nhẹ | Viết lại các câu liên quan | đã sửa | — |
| nhẹ hai công thức liền nhau (418–426, 1768–1784) | nhẹ | Mệnh đề 03.6 gộp câu dẫn; Công thức cần nhớ có câu dẫn trước mỗi công thức | đã sửa | 318–330, 1600–1625 |
| nhẹ Ví dụ 03.3, 03.4 thiếu kiểm tra lại | nhẹ | Thêm "Kiểm tra lại" | đã sửa | 160, 183 |
| nhẹ dòng trống trước `###` (548, 780, 1003) | nhẹ | Viết lại toàn bộ; mọi `###` có dòng trống trước | đã sửa | — |
| nhẹ TD(0) chưa đầy đủ (1161, 1736) | nhẹ | Viết đầy đủ cập nhật với bước học $\alpha$ | đã sửa | 1040, 1574 |
| nhẹ đổi từ đồng nghĩa (49/1432/1442, 835/914) | nhẹ | Thống nhất "thưởng kỳ vọng" cho $r(s,a)$, $r^\pi$; "thí nghiệm" cho ấn định hành động | đã sửa | — |
| nhẹ mẫu no-ai-slop (167, 171, 1097, 1099, 1724) | nhẹ | Bỏ "trả món nợ", "Ba bước đã đủ.", câu kết kịch tính của Tình huống 03.2, cặp "X, không phải Y" ở đoạn đọc hình mở chương | đã sửa | — |
| nhẹ 540 câu khó hiểu | nhẹ | Viết lại phần Diễn giải của Ví dụ 03.7 (mới) | đã sửa | 405–425 |
| nhẹ 1005 "hình trong Ví dụ 03.10" | nhẹ | "hình ở tiểu mục 3.1" | đã sửa | 862 |
| nhẹ 1607 $\pi(s)$, $s_{\mathrm{term}}$ chưa định nghĩa | nhẹ | Đoạn "Trong thực hành" sau Nhận xét 03.30 viết lại không dùng hai ký hiệu này | đã sửa | 1463 |
| nhẹ 667 "tham lam" | nhẹ | Nhận xét 03.12 dùng "cận thị" và phân biệt với chính sách tham lam theo giá trị của Bài 04 | đã sửa | 527–531 |
| nhẹ 289 câu chưa rõ | nhẹ | Viết lại gạch thứ hai của Nhận xét 03.3 (hai cách sửa, ví dụ tóm tắt lịch sử) | đã sửa | 200 |
| nhẹ 135 nguồn yếu | nhẹ | Ghi rõ trang 58 dẫn tài liệu xác suất nào | đã sửa | 72 |
| Phép thử đọc | — | 239 (A14), 289, 391 (giải thích $325$ cột), 484 (T9), 540, 670 (T8), 959 ($r^\pi$ không còn dùng trước định nghĩa: câu "Hiệu bằng hiệu thưởng kỳ vọng" ở Ví dụ 03.14 nằm sau (5.1)), 1544, 1607, 1717 (entropy "của các phân phối $\hat p(\cdot\mid s,a)$"), 1722 (A1) | đã sửa | 298, 1559 |

Bác bỏ: không có phát hiện nào bị bác bỏ. Một phát hiện sửa một phần (741–743, không thêm khối Nhận xét để giữ số hiệu bộ đếm chung theo quyết định 4 của điều phối viên). Bản đồ chủ đề chuyển sang dạng bảng đủ trường (Nhóm, Chủ đề và mã, Vai trò, Kết nối vào, Kết nối ra, Mục, Nguồn; khoảng trống của mục cầu nối và bổ sung ghi trong cột Vai trò); đây là sai khác với dạng danh sách của mẫu `materials/_templates/lecture-note.md`, được điều phối viên cho phép.

### Danh sách cắt đã thực hiện

- Nhóm A: lộ trình năm mục còn một câu; đoạn bài toán robot ở mở chương rút; đối chiếu SML chỉ giữ ở Bảng ký hiệu và Hướng dẫn đọc thêm; thứ tự Bài giảng gốc chỉ giữ ở Hướng dẫn đọc thêm và một câu ở Mục 5.2; câu thiếu hụt lặp ở bốn ranh giới mục; đoạn đọc hình chỉ chép ví dụ; "Trong thực hành" sau Mệnh đề 03.6; Nhận xét 03.5; nhầm lẫn nhắc lại; Nhận xét 03.25 còn hai gạch; Nhận xét 03.30 còn hai gạch; Bước 1 Bổ đề 03.20; Bài tập 03.7(a); Bài tập 03.9 thu về câu (c), Ví dụ 03.15 thêm $q_\pi(\mathrm L,\mathrm{tim})=3/4$; kiểm ô góc của Tình huống 03.1; trang nguồn ở Hướng dẫn đọc thêm; Bài tập 03.2(a)(c); Bài tập 03.3 thay dữ kiện mới $(2,-3,1)$; Bài tập 03.5(b)(c); rút chứng minh Mệnh đề 03.6, 03.22; "Lập hệ" của Ví dụ 03.14; câu cuối của Tình huống 03.2.
- Nhóm B: bỏ mười hình `robot-p01-timestep-axis`, `robot-p01-two-histories`, `robot-p03-discounted-bands`, `robot-p05-low-battery-branches`, `robot-p06-policy-evaluation-setup`, `robot-p04-forced-first-action`, `robot-p07-three-actions-values`, `robot-p03-episodic-continuing`, `robot-p03-geometric-series`, `robot-p02-search-outcomes` cùng đoạn đọc hình; giữ sáu hình `chapter-structure`, `robot-p01-recycling-robot-low`, `robot-p04-two-layers`, `robot-p04-two-step-tree`, `backup-diagrams`, `gridworld-5x5`. Bỏ Bài tập 03.11 cũ và 03.12(c) cũ; Mệnh đề 03.10 hạ thành Nhận xét 03.10 giữ số; Tình huống 03.2 rút; bản đồ chủ đề thành bảng; rút bốn gạch tiên quyết Bài 02, Bài tập 03.10, câu (c) của Bài tập 03.4.
- Nhóm C: biên tập một ý một đoạn ở các đoạn đã liệt kê.
- Nhóm D (được duyệt): bỏ Ví dụ 03.7 cũ (bộ MDP robot thành một câu ở Mục 1.5); rút "Trở lại bài toán mở đầu" thành một câu trong đoạn Tóm tắt (bỏ hình ba giá trị hành động); bỏ chuỗi Neumann khỏi Ví dụ 03.17 (mới), giữ nghịch đảo. Không gộp Bổ đề 03.19, giữ Bài tập 03.14 (cũ 03.15), giữ chứng minh 03.28(c).

### Số hiệu mới

- Bộ đếm chung giữ nguyên 03.1–03.31; Mệnh đề 03.10 cũ thành Nhận xét 03.10 (Quy ước trạng thái hấp thụ). Thay đổi nội dung cần rà lại: Định nghĩa 03.4 (thứ tự nhãn (1.3) chuẩn hóa, (1.4) xác suất có điều kiện), Định nghĩa 03.13 (phân phối đầu), Mệnh đề 03.14 (chứng minh quy nạp), Định nghĩa 03.15 ($v_\pi$ trên quá trình xuất phát tại $s$; bước trực giác mới trước định nghĩa), Định nghĩa 03.16 (quá trình ấn định), Bổ đề 03.20 (giả thiết mới, phần (c), (d), chứng minh mới), Mệnh đề 03.22, 03.23 (chứng minh qua Bổ đề 03.20(b), (d)), Định nghĩa 03.26 ($(\mathcal S,P^\pi)$), Thuật toán 03.29 (bước kiểm tra, $\delta$, bảy bước).
- Ví dụ (17), ánh xạ cũ → mới: 03.1–03.6 giữ; 03.7 cũ bỏ; 03.8→03.7, 03.9→03.8, 03.10→03.9, 03.11→03.10, 03.12→03.11, 03.13→03.12, 03.14→03.13, 03.15→03.14, 03.16→03.15, 03.17→03.16, 03.18→03.17.
- Bài tập (14), ánh xạ cũ → mới: 03.1–03.10 giữ số (03.2, 03.3, 03.4, 03.5, 03.7, 03.9, 03.10 đổi nội dung như trên); 03.11 cũ bỏ; 03.12→03.11, 03.13→03.12, 03.14→03.13, 03.15→03.14.
- Tình huống 03.1, 03.2 giữ số. `note-topic-id` giữ nguyên mười mã.
- Lưu ý cho giai đoạn deck và `exercises.md`: các số hiệu Ví dụ và Bài tập ở kế hoạch C (03.16 trở đi cho `exercises.md`) không đổi; số Bài tập 03.15 trở đi bỏ trống trong ghi chú, nên `exercises.md` có thể bắt đầu từ 03.15 hoặc giữ 03.16 theo kế hoạch.

### Bài tập chuyển cho `exercises.md` (đề và lời giải)

1. **Bài tập 03.11 cũ (vận dụng), sửa theo phát hiện A6.** Dữ kiện: trong CartPole, bộ mô phỏng cập nhật theo phương pháp Euler với bước $\tau=0{,}02$ giây: $x_{t+1}=x_t+\tau\dot x_t$ và $\dot x_{t+1}=\dot x_t+\tau\ddot x_t$, trong đó gia tốc $\ddot x_t$ phụ thuộc trạng thái và hành động tại $t$; suy ra $x_{t+1}=2x_t-x_{t-1}+\tau^2\ddot x_{t-1}$. Một tác tử chỉ quan sát $x$ và dùng nó làm trạng thái. Yêu cầu: (a) xét hai lịch sử kết thúc ở $x_t=0{,}10$ với $x_{t-1}=0{,}09$ và $x_{t-1}=0{,}11$, giải thích vì sao dự báo $x_{t+1}$ khác nhau; (b) kết luận về tính Markov của $x$, hiểu (1.2) theo phân phối có điều kiện (hoặc sau khi rời rạc hóa $x$); (c) nêu cách sửa. Lời giải: (a) theo công thức, $x_{t+1}\approx2x_t-x_{t-1}$ sai khác một số hạng cỡ $\tau^2=4\cdot10^{-4}$ nhân gia tốc, nên $x_{t+1}\approx0{,}11$ ở lịch sử thứ nhất và $\approx0{,}09$ ở lịch sử thứ hai; hai lịch sử cho biết vận tốc ở bước trước $\dot x_{t-1}=(x_t-x_{t-1})/\tau=\pm0{,}5$ m/s có dấu ngược nhau; (b) hai lịch sử kết thúc ở cùng $x_t$ cho hai phân phối khác nhau của $x_{t+1}$, nên $x$ không có tính Markov; (c) dùng đủ $(x,\dot x,\theta,\dot\theta)$, hoặc cặp $(x_{t-1},x_t)$ để suy ra vận tốc ở bước trước (vẫn cần $\theta,\dot\theta$ để dự báo kết thúc).
2. **Bài tập 03.12(c) cũ (nhận biết).** Dữ kiện: robot của Ví dụ 03.1, chính sách chia đều tại pin thấp, $\gamma=1/2$, $v_\pi=(13/4,\,7/4)$; kỳ vọng hai bước từ pin cao là $21/8$. Yêu cầu: giải thích vì sao $q_\pi(\mathrm H,\mathrm{cho})=21/8$ trùng kỳ vọng hai bước từ pin cao là trùng hợp số học. Lời giải: $21/8$ của kỳ vọng hai bước là $\mathbb E_\pi[R_1+\gamma R_2\mid S_0=\mathrm H]$ với hành động đầu Tìm; $q_\pi(\mathrm H,\mathrm{cho})=1+\tfrac12\cdot\tfrac{13}4$ là toàn bộ lợi tức kỳ vọng khi ấn định Chờ. Đổi phần thưởng của Chờ ở pin cao thành $\tfrac12$ làm $q_\pi(\mathrm H,\mathrm{cho})=\tfrac{17}8$ nhưng không đổi $21/8$, vì chính sách không chọn Chờ ở pin cao.
3. **Bài tập 03.2(a)(c) cũ (nhận biết).** Dữ kiện: bảng phản hồi của Ví dụ 03.5. Yêu cầu: (a) đọc $p(\mathrm H,0\mid\mathrm L,\mathrm{sac})$ và kiểm tra chuẩn hóa của cặp $(\mathrm L,\mathrm{sac})$; (c) biết phần thưởng sau $(\mathrm L,\mathrm{tim})$ là $-3$, xác định trạng thái kế tiếp và giải thích vì sao trạng thái kế tiếp và phần thưởng không độc lập. Lời giải: (a) hàng duy nhất $(\mathrm H,0)$ nên $p=1$, tổng nhóm bằng $1$; (c) trạng thái kế tiếp là $\mathrm H$; nếu độc lập thì $\Pr(S_{t+1}=\mathrm H,R_{t+1}=-3)=\tfrac12\cdot\tfrac12=\tfrac14$, nhưng giá trị thật là $\tfrac12$.
4. **Bài tập 03.3(b)(c) cũ (tính toán).** Dữ kiện: robot bắt đầu ở $\mathrm L$, ba phần thưởng đầu $(0,2,2)$, $\mathcal R=\{-3,0,1,2\}$. Yêu cầu: (b) tính $R_1+\gamma R_2+\gamma^2R_3$ với $\gamma=1/2$ và $\gamma=0$; (c) với $\gamma=1/2$, khoảng chứa $G_0$ trên mọi quỹ đạo và vì sao $G_0\ne6$ không mâu thuẫn với cận. Lời giải: (b) $\tfrac32$ và $0$; (c) $M=3$ nên $-6\le G_0\le6$; đây là cận trị tuyệt đối, không phải giá trị; phần đuôi sau bước ba có trị tuyệt đối không quá $\tfrac34$, nên $G_0$ của đường này nằm trong $[\tfrac34,\tfrac94]$.
5. **Bài tập 03.5(b)(c) cũ (nhận biết).** Dữ kiện: robot với chính sách chia đều tại pin thấp. Yêu cầu: (b) thí nghiệm tính $q_\pi(\mathrm L,\mathrm{tim})$ buộc robot Tìm bao nhiêu lần, từ bước nào trở lại chính sách; (c) vì sao $q_\pi(\mathrm L,\mathrm{tim})$ có nghĩa dù $\pi(\mathrm{tim}\mid\mathrm L)=0$. Lời giải: (b) đúng một lần tại $t$, từ $t+1$ theo $\pi$; (c) Định nghĩa 03.16 dùng quá trình ấn định hành động, không chia cho $\pi(\mathrm{tim}\mid\mathrm L)$; Ví dụ 03.11 tính hai số hạng đầu bằng $\tfrac18$, Ví dụ 03.15 cho $q_\pi(\mathrm L,\mathrm{tim})=\tfrac34$.

### Kết quả kiểm tra sau sửa

- `note_check.py`: 31 môi trường bộ đếm chung (03.1–03.31), 17 ví dụ, 14 bài tập, không khoảng trống, không trùng; 14 `hint`, 14 `solution`, 12 `proof`, 2 `application`; không khối lạ, lồng hoặc thiếu số hiệu; không mẫu câu cấm; 0 dấu `\(`, `\[`.
- `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html`: 1600×900 và 390×844 đều 0 lỗi KaTeX, 104 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn ngang trang. Kiểm thêm: không công thức khối nào tràn khung ở 1600 px (đã tách công thức Bước 1 của Mệnh đề 03.14). Ở 390 px, `scrollWidth` của tài liệu đo được $482$ do bảng và MathML ẩn nằm trong vùng cuộn riêng; trang không cuộn ngang được (`scrollX` giữ $0$). Đã xem ảnh chụp Bản đồ chủ đề (1600 px) và Bổ đề 03.20 (390 px).
- Tự kiểm `no-ai-slop` (Edit) trên toàn tệp sau sửa: không từ cấm, không câu hỏi, không câu dẫn rỗng; các mẫu vai B nêu đã bỏ.

## Rà lại vòng 2 — ghi chú Bài 03 (2026-10-12)

Hai tác tử rà lại chỉ đọc, Claude Opus 5.5 mức `high`: vai toán (`recheck-03-A.md`: 17 phát hiện cũ đều đạt; 0 trung bình, 4 nhẹ mới) và vai mạch viết (`recheck-03-B.md`: N1, N2, T2–T11 đạt, T1 đạt một phần; 0 trung bình, 12 nhẹ trong ghi chú, 1 lưu ý cho `exercises.md`). Tác tử soạn sửa toàn bộ theo đề xuất; chỉ sửa `lecture-note.md` và mục này; không commit. Số từ: 23 003 trước, 23 098 sau (`wc -w`, trong giới hạn 23 100).

| Mã | Mức | Vị trí cũ | Xử lý | Trạng thái | Dòng mới |
|---|---|---|---|---|---|
| A-1 | nhẹ | 689 | Căn cứ "theo (3.2) và Bổ đề 03.20(b) với $t=0$, $h_0=(s)$" | đã sửa | 695 |
| A-2 | nhẹ | 1088 | Mệnh đề 03.22 Bước 1 thêm trường hợp $s'$ kết thúc: $G_1=0=v_\pi(s')$ (Nhận xét 03.10) | đã sửa | 1094 |
| A-3 | nhẹ | 603 | Định nghĩa 03.13 thêm câu: ký hiệu $\Pr_\pi$, $\mathbb E_\pi$ cũng dùng cho quá trình chỉ theo $\pi$ từ một thời điểm, như quá trình ấn định | đã sửa | 609 |
| A-4 | nhẹ | 1443, 1445 | Thuật toán 03.29: "tổng $1$ trong dung sai $\delta$"; "tổng không quá $1+\delta$" | đã sửa | 1449, 1451 |
| B-1 | nhẹ | 82, 1582, 1765 | Bỏ tài liệu làm chủ ngữ: "Chúng ta xây dựng…", "Câu hỏi xuất phát là…", "ở ghi chú này, MDP được trình bày trước…" | đã sửa | 83, 1588, 1771 |
| B-2 | nhẹ | 398/403, 555/560, 791/796 | Đoạn kết mục chỉ giữ một mệnh đề thiếu hụt khái quát; số liệu cụ thể để ở đoạn mở mục sau (đoạn mở Mục 4 dẫn Ví dụ 03.10, Bài tập 03.4) | đã sửa | 402, 561, 797, 802 |
| B-3 | nhẹ | 298, 472, 293 | Tách đoạn 298 sau "Muốn có bảng, phải ước lượng."; tách 472 trước "Lập luận này dùng hai điều"; Nhận xét 03.5 thành hai gạch | đã sửa | 302, 478, 294–295 |
| B-4 | nhẹ | 80 | "Chờ cho ngay $1$" | đã sửa | 81 |
| B-5 | nhẹ | 179 | Thêm "Ví dụ 03.3 là một trường hợp của (1.2) …" | đã sửa | 180 |
| B-6 | nhẹ | 942 | Bổ đề 03.20 Bước 1 ghi cả tính Markov (qua Định nghĩa 03.7 và (3.1) trong Mệnh đề 03.14) và tính dừng | đã sửa | 948 |
| B-7 | nhẹ | 1181 | Bài tập 03.7 chép dữ kiện của Ví dụ 03.4 (hai lịch sử, phần thưởng bước sau $0$ và $1$) | đã sửa | 1187 |
| B-8 | nhẹ | 7, 8, 78 | "quá trình quyết định Markov (Markov decision process, MDP)" ở dòng 7; "lợi tức (return)" ở dòng 8; "quỹ đạo (trajectory)" ở mở Mục 1 | đã sửa | 7, 8, 79 |
| B-9 | nhẹ | 819, 705 | "thưởng kỳ vọng một bước dưới chính sách"; "ấn định hành động $a$ ở bước đầu" | đã sửa | 825, 711 |
| B-10 | nhẹ | bảng ký hiệu | Thêm dòng $\mu$ (phân phối của $S_0$) | đã sửa | 46 |
| B-11 | nhẹ | 1574 | Bỏ lặp công thức TD(0); dẫn tới đoạn "Trong thực hành" sau Định lý 03.21 | đã sửa | 1580 |
| B-12 | nhẹ | 72 | Ghi tác giả: D. P. Bertsekas và J. N. Tsitsiklis, *Introduction to Probability*, chương 7. Trang 58 của Bài giảng gốc chỉ ghi tên sách và chương; tác giả xác định theo tên sách và tên chương ("Markov Chains"), cần điều phối viên xác nhận nếu muốn trích chặt | đã sửa | 73 |
| B-13 | nhẹ (ngoài ghi chú) | review-log, bài chuyển 1 | Khi soạn `exercises.md` (giai đoạn III), đổi bước thời gian Euler $\tau=0{,}02$ giây thành $\Delta t=0{,}02$ giây để không trùng chữ với $U(\tau)$ của giáo trình; ghi chú không đổi | ghi nhận cho giai đoạn III | — |

Kiểm tra sau sửa: `note_check.py` cho 31 môi trường bộ đếm chung, 17 ví dụ, 14 bài tập, liên tục, không trùng, không khối lạ, không mẫu câu cấm. `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html` cho 0 lỗi KaTeX, 104 khối, 0 lỗi console, 0 yêu cầu ra ngoài, không tràn ở 1600×900 và 390×844. Không công thức khối nào tràn khung ở 1600 px. `git diff --check` sạch.

Tự kiểm `no-ai-slop` (Edit) trên các câu đã sửa: hết tài liệu làm chủ ngữ; các câu kết mục bỏ phần nhắc lại số liệu; không câu hỏi, không từ cấm, không câu kết kịch tính.

## Đợt sửa 2026-10-12 — Giai đoạn II: bộ trang chiếu

### Tác tử và phạm vi

- Vai: tác tử soạn deck (viết tệp), theo `brief_deck_writer.md` của điều phối viên với NN = 03. Loại tác tử ghi theo brief: `general-purpose`; mô hình Claude Opus 5.5 (`claude-opus-5-5`), mức `high`. Không commit, không push.
- Tệp đã ghi: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` (viết lại theo bảy mạch), `planning/lec-03/outline.md` và `storyboard.md` (viết lại), mục này của `review-log.md`, mười SVG cũ trong `img/lec-03/` (sửa nhãn và mô tả). Không sửa ghi chú bài giảng, `lecture-slide.css`, `index.html`, viewer, notebook, tệp của bài khác.
- Đầu vào đã đọc: `quyet-dinh-chuan-2026-10-12.md`; `revision-plan-2026-10-12.md` mục A và D; `AGENTS.md` các mục brief chỉ định; `CLAUDE.md` mục "Deck structure and content"; ghi chú bài giảng đã commit (toàn bộ); mục "Đợt sửa 2026-10-12 — Giai đoạn I" của nhật ký này; deck, outline, storyboard cũ; `lecture-slide.css`; deck mẫu math-4-AI Bài 07 (chỉ cấu trúc mở đầu, trang tiêu đề mạch, mạch kết luận); `no-ai-slop` (`SKILL.md`, `eval.md`); `quill/references/workflows.md` (Outline, Threads, Concept, Revise; không tạo `quill.json`).

### Kết quả

- 7 mạch, 71 trang (trước: 7 mạch, 50 trang, chưa có trang tiêu đề mạch). Sáu trang tiêu đề mạch `L03R-0N-00`, `id="mach-N"`, N = 2…7; số trên mặt trang trùng trang "Nội dung" và chỉ số ngang RevealJS.
- Mạch mở đầu: bìa có luận đề "Giá trị của một chính sách là nghiệm của phương trình Bellman do mô hình Markov sinh ra."; "Tiên quyết và quy ước"; "Mục tiêu học tập" (năm mục tiêu theo ghi chú); "Nội dung"; "Vấn đề trung tâm".
- Mạch kết luận: hai trang "Tổng kết" (bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`, sáu hàng); bài tập tổng hợp có lời giải trên mặt trang; "Kết luận về vấn đề trung tâm" có dòng "Nguồn:"; "Câu hỏi tự kiểm tra"; "Bài tập về nhà và tài liệu đọc" với bảng `Mạch | Bài tập`, dòng "Tài liệu đọc:", liên kết viewer ghi chú và dòng nối Bài 04. Bài có một thuật toán nên không có bảng khung chung nhiều phương pháp.
- Số liệu trên mặt trang tính lại bằng `fractions`: $v_\pi=(13/4,\,7/4)$; $\det(I-\gamma P^\pi)=1/2$, nghịch đảo $(3/2,1/2;1/2,3/2)$; $q_\pi(\mathrm L,\cdot)=(3/4,\,15/8,\,13/8)$; $q_\pi(\mathrm H,\mathrm{tim})=13/4$, $q_\pi(\mathrm H,\mathrm{cho})=21/8$; kỳ vọng hai bước $21/8$ (H), $9/8$ (L); ba thí nghiệm $1/8$, $5/4$, $1$; khoảng $[9/8,\,33/8]$; Bài tập 03.3: $3/4$, $2$, $[0,\,3/2]$; luôn Chờ $(10/3,\,2)$; rủi ro cứu hộ thấp hơn $r(\mathrm L,\mathrm{tim})=3/4$, $q_\pi(\mathrm L,\mathrm{tim})=29/16<30/16$; lưới 5×5 $10+0{,}9\cdot(-1{,}345)=8{,}7895$.

### Bảng mã trang cũ → mới

| Cũ | Mới | Quyết định |
|---|---|---|
| `01-01`, `01-02` | `01-01`, `01-02` | sửa |
| — | `01-01b`, `01-01c`, `01-02b` | thêm |
| — | `02-00`, `03-00`, `04-00`, `05-00`, `06-00`, `07-00` | thêm (trang tiêu đề mạch) |
| `01-03`…`01-07` | giữ mã, chuyển sang mạch 2 | sửa |
| — | `01-06b` | thêm |
| `02-01` | — | bỏ (gộp vào `02-02`) |
| `02-02`…`02-06` | giữ mã | sửa |
| `02-07` | `02-07`, `02-07b` | tách |
| `03-01`…`03-05` | giữ mã (thứ tự `03-01`, `03-03`, `03-02`, `03-04`, `03-05`) | sửa |
| `03-06` | `03-06`, `03-06b` | tách |
| `04-01` | — | bỏ (gộp vào `04-02`) |
| `04-02`…`04-07` | giữ mã | sửa |
| — | `04-03b` | thêm |
| `04-08` | `04-08`, `04-08b` | tách |
| `05-01`…`05-04` | giữ mã | sửa |
| `05-05` | — | bỏ (gộp vào `05-04`) |
| `05-06` | `05-06`, `05-06b` | tách |
| `05-07`…`05-09` | giữ mã | sửa |
| `05-10` | `05-10`, `05-10b` | tách |
| `06-01`…`06-06` | giữ mã | sửa |
| `06-07` | `06-07`, `06-07b`, `06-07c`, `06-07d` | tách |
| — | `06-07e` | thêm |
| `06-08` | `06-08`, `06-08b` | tách |
| `07-01`, `07-02` | giữ mã, nội dung mới (bài tập tổng hợp) | sửa |
| — | `07-01a`, `07-01b`, `07-02b` | thêm |
| `07-03`, `07-04` | giữ mã | sửa |

Không trang nào có `id` được học liệu liên kết tới (đã kiểm `grep` trong ghi chú, `index.html`, deck Bài 04); `index.html` chỉ liên kết tệp deck và viewer.

### Sai khác so với kế hoạch A và lý do

1. 71 trang thay vì khoảng 67: thêm `01-06b` (bước ứng dụng của tính Markov theo A4), `04-03b` (Mệnh đề 03.14), `06-07e` (ứng dụng thuật toán trên lưới 5×5, theo Tình huống 03.1), `07-01b` (bảng tổng kết sáu hàng tràn khung 16:9 nên tách hai trang); bớt bằng gộp `02-01`, `04-01`, `05-05` và gộp đề hai bài tập ở `04-08`. Thời lượng vẫn 120 phút (storyboard mục 4). Quyết định chung mục 5 chấp nhận 60–70 trang; vượt một trang, ghi ở đây để điều phối viên quyết định.
2. Bài tập tổng hợp `07-01`/`07-02` là Bài tập 03.13 của ghi chú thay "ba hành động tại pin thấp" (A2), vì ba giá trị $q_\pi(\mathrm L,\cdot)$ đã ở `06-04` (Ví dụ 03.15); đây là rủi ro D của kế hoạch.
3. `03-06` dùng dãy $(2,-3,1)$ theo Bài tập 03.3 đã commit, thay $(0,2,2)$ của A3; `03-03` đặt trước `03-02` theo thứ tự Mục 2 của ghi chú.
4. Tiêu đề "Bổ đề: …", "Định lý: …" của A3 đổi thành cụm danh từ (tiền tố không có trong danh sách cho phép). Tiêu đề chứa công thức ($v_\pi$, $q_\pi$) đổi thành chữ vì `h2` của chủ đề viết hoa toàn bộ, kể cả chữ trong KaTeX ($v_\pi$ hiện thành $V_\Pi$).
5. Mục tiêu học tập dùng năm mục tiêu của ghi chú thay bốn mục tiêu của A2.
6. Hình `robot-p06-policy-evaluation-setup.svg` dự kiến cho `01-02b` chuyển sang `06-01` (ở `01-02b` làm tràn khung). Sơ đồ dự phòng không đặt trên deck (nhãn quá nhỏ ở cỡ trang), ghi chú diễn giả `05-09` dẫn tới hình trong ghi chú.
7. Thêm `scrollActivationWidth:null` vào cấu hình RevealJS như deck Bài 01, Bài 02: không có tham số này, ở 390 px RevealJS chuyển sang chế độ cuộn và mã băm không cập nhật.
8. Bảng `Mạch | Bài tập` ở `07-03` ánh xạ Bài tập 03.1–03.14 của ghi chú; `exercises.md` chưa có, mặt trang ghi "Bài tập: chưa có" thay vì liên kết hỏng, ghi chú diễn giả nêu số hiệu dự kiến từ 03.15.

### Mật độ

`density.py` trước sửa: 22 trang bị đánh dấu trên 50 trang (5 trang trên 60 âm tiết, các trang khác vượt dòng 20 âm tiết hoặc 6 dòng). Sau sửa: 9 dòng bị đánh dấu, đều là ngoại lệ ghi trong storyboard mục 5 (`01-01c` trang mục tiêu trần 80; `01-02` tám dòng; năm trang tiêu đề mạch với dòng dẫn 21–25 âm tiết, trần 25; `06-07d` giả mã bảy bước; `07-03` bảng bài tập về nhà). Không trang nội dung nào trên 60 âm tiết; trung bình 45 âm tiết, 45 trang trên mức đích 40 (cao nhất 59). Bảng trước/sau từng trang ở storyboard mục 5. Đã bỏ mọi `style` cục bộ (bảng `font-size:32px`, `margin`, `padding`); không thêm CSS.

### SVG

Không thêm SVG. Sửa mười SVG cũ: `aria-label` dính chữ hoặc quá chung được viết lại cụ thể (`robot-p02-search-outcomes`, `robot-p03-discounted-bands`, `robot-p03-episodic-continuing`, `robot-p04-two-layers`, `robot-p04-two-step-tree`, `robot-p05-low-battery-branches`, `robot-p05-one-step-lookahead`); nhãn trong hình sửa khoảng trắng ("thưởng1" → "thưởng 1" ở `robot-p05-low-battery-branches`, `robot-p05-one-step-lookahead`, `robot-p07-branch-wait`; "Tìm : 3/4" → "Tìm: 3/4" ở `robot-p07-three-actions-values`; "gamma bằng 1/2" → "γ = 1/2" ở `robot-p03-geometric-series`). Không đổi dữ liệu, mũi tên hay bố cục. Hai SVG ghi chú đang dùng (`robot-p04-two-layers`, `robot-p04-two-step-tree`) chỉ đổi `aria-label`.

SVG không còn được deck hay ghi chú dùng: `robot-p02-uncertain-feedback`, `robot-p03-discounted-bands`, `robot-p03-geometric-series`, `robot-p04-continuing-branches`, `robot-p04-policy-choices`, `robot-p07-branch-wait`, `robot-p07-three-actions-values`. Chưa xóa; đề nghị điều phối viên quyết định xóa hay giữ.

### Đề nghị sửa ghi chú

Không phát hiện chỗ ghi chú sai. Deck dùng đúng số liệu, ký hiệu và số hiệu của ghi chú. Một chỗ cần thống nhất khi soạn `exercises.md`: ghi chú xếp Bài tập 03.12 (tính lùi $G_t$ theo Bổ đề 03.18) vào mục tiêu 2; bảng `07-03` theo đó đặt bài này ở mạch 3.

### Đề nghị cho `lecture-slide.css`

1. Tiêu đề `h2` viết hoa toàn bộ làm sai chữ trong công thức KaTeX ($v_\pi$ hiện thành $V_\Pi$). Đề nghị thêm `.reveal h1 .katex, .reveal h2 .katex { text-transform: none; }` để tiêu đề được chứa ký hiệu.
2. `ol type="a"` bị chủ đề ghi đè thành số; đề nghị `.reveal ol[type="a"] { list-style-type: lower-alpha; }`. Deck hiện viết "(a)", "(b)" bằng chữ nên không phụ thuộc đề nghị này.

### Việc ngoài phạm vi brief

Quyết định chung mục 5 yêu cầu thêm dòng đầu "Hồ sơ lịch sử trước đợt sửa 2026-10-12; không còn phản ánh deck hiện tại." vào `detailed-slide-plan.md`, `note-for-author.md`, `storyboard-mdp-replanned.md`; brief giới hạn tệp planning được ghi ở `outline.md`, `storyboard.md`, `review-log.md`, nên chưa làm.

### Tự kiểm `no-ai-slop` (chế độ Edit) và `quill`

- Phạm vi: toàn bộ mặt trang và ghi chú diễn giả của deck, alt và `aria-label` của SVG đã sửa, `outline.md`, `storyboard.md`.
- Đối chiếu `eval.md`: không thêm số liệu hay nguồn không có căn cứ (bộ số tự xây dựng được ghi "số liệu sư phạm tự xây dựng" trong ghi chú diễn giả); không từ cấm, không câu hỏi tu từ, không câu cảm thán; không "ta thấy", "chúng ta", "rõ ràng", "hãy", "Đáp án", "tổng thưởng", "điểm thưởng" trên deck; không ghi chú mở bằng "Trang này"; không lời chỉ đường (đã bỏ "Lời giải ở trang kế tiếp"); gạch dài chỉ còn là ký hiệu ô không hợp lệ trong bảng chính sách. Sửa trong lượt tự kiểm: hai cặp "X, không phải Y" không cần thiết trong ghi chú `02-02`, `05-04`; giữ các cặp mang phân biệt toán học ("kỳ vọng" với giá trị nhận được; kiểm tra số học với tiêu chuẩn hội tụ).
- `quill` (Outline, Threads, Concept, Revise dùng làm bảng kiểm): mọi ký hiệu xuất hiện sau định nghĩa hoặc dòng nhắc lại (bảng thứ tự ở `outline.md` mục 6; đã thêm định nghĩa $v_H$, $v_L$ trên mặt `05-10b`, "(agent)" ở `04-03`); các mạch mở đều đóng: tính duy nhất (mở ở `05-06b`, đóng ở `06-07b`), so sánh $q$ chưa chứng minh tối ưu (mở ở `06-04`, đóng ở `06-08b`, `07-04`), giới hạn cần $p$ và chi phí $n^3$ (mở ở `06-07c`, đóng ở `07-02b` với dẫn Bài 04–06).

### Kiểm tra trình duyệt

Server `reloadserver` cổng 8766. Script Playwright Chromium (scratchpad `deck03/check_deck.py`) duyệt cả 71 trang ngang và dọc bằng `Reveal.slide(h,v,99)` ở 1600×900 và 390×844, chặn yêu cầu tải lại của reloadserver để trang không bị nạp lại giữa chừng:

- 0 lỗi console và lỗi trang (chỉ còn lỗi `ERR_FAILED` do chính script chặn yêu cầu `api-reloadserver`), 0 `.katex-error`, 0 yêu cầu ra ngoài localhost, 0 tài nguyên lỗi, 0 mã trang trùng.
- Không phần tử nào ra ngoài khung trang chiếu, không chồng lên chân trang, không tràn ngang trang, ở cả hai cỡ. Lượt đầu phát hiện và đã sửa: `01-02b`, `03-03`, `04-03`, `05-09`, `07-01a` tràn đáy; `01-04`, `03-04` chồng chân trang; công thức `05-06`, `06-06` tràn ngang; `$t<T$` ở `03-04` bị trình duyệt đọc thành thẻ HTML (đổi thành `\lt`).
- Số trên sáu trang tiêu đề mạch trùng chỉ số ngang và trùng mục tương ứng của trang "Nội dung". Phím mũi tên chuyển trang đúng (từ mạch 2 sang mạch 3, xuống trang dọc, quay lại).
- Cỡ chữ thân bài nhỏ nhất 30,24 px (bảng) và 33,6 px (đoạn văn) trên khung 1280×720; chú thích `.caption` 27,6 px.
- Ảnh chụp trong scratchpad `deck03/shots/` (mọi trang ở 1600×900; trang tiêu đề mạch, `07-01a`, `07-01b`, `05-06b`, `02-05`, `06-07d`, `02-03` ở 390×844) và tấm ghép `deck03/sheets/s00.png`…`s11.png`; đã xem toàn bộ tấm ghép và các ảnh 390 px của trang tiêu đề mạch và bảng tổng kết.
- `git diff --check` sạch trên deck, `img/lec-03/`, `planning/lec-03/`.

## Rà soát năm vai và biên tập (giai đoạn II)

### Tác tử

- Năm vai rà soát chỉ đọc trên bản 71 trang: góc nhìn sinh viên (SV), chuyên gia Học tăng cường (RL), toán và thuật toán (TOAN), phản biện sư phạm kèm `no-ai-slop` Detect (PB), kết nối và mạch (MACH). Loại, mô hình và mức do điều phối viên tạo và ghi theo lời gọi công cụ (Claude Opus 5.5, `high`); báo cáo ở scratchpad `deckrev-03-{SV,RL,TOAN,PB,MACH}.md`.
- Biên tập viên (viết tệp): tác tử `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high`, theo `brief_deck_writer.md`, `brief_deck_editor.md` và quyết định của điều phối viên cho Bài 03. Không sửa ghi chú bài giảng, `lecture-slide.css`, `index.html`; không commit.
- Tổng hợp mức: 0 chặn bàn giao; 1 nghiêm trọng (MACH F1, trùng PB 1); trung bình: MACH 3, PB 10, TOAN 2, RL 2, SV 6; nhẹ: các mục còn lại.

### Trang đổi, thêm, bỏ (71 → 72 trang)

- Thêm: `01-01d` (Tiên quyết và quy ước, phần ký hiệu; tách từ `01-01b`), `01-07b` (lời giải Bài tập 03.1 trên mặt trang).
- Gộp: `03-03` vào `03-01` (nay "Lợi tức của robot": Nhắc lại Bài 02, Nhu cầu, hai dãy ba bước); bỏ hình `robot-p03-reward-timeline.svg` khỏi trang vì trang gộp tràn khung 75 px.
- Sửa mặt trang: `01-01`, `01-01b`, `01-01c`, `01-02b`, `02-00`, `01-03`, `01-04` (tiêu đề "Quỹ đạo và lịch sử"), `01-06`, `01-06b`, `02-02`, `02-04`, `02-05`, `02-06`, `03-01`, `03-05`, `04-02`, `04-03`, `04-03b`, `04-04`, `04-05`, `04-06`, `05-00`, `05-01`, `05-03`, `05-04`, `05-06`, `05-06b`, `05-07`, `05-08`, `05-09`, `05-10`, `05-10b`, `06-01`, `06-03`, `06-05`, `06-06`, `06-07`, `06-07b`, `06-07c`, `06-07d`, `06-07e`, `06-08`, `06-08b`, `07-00`, `07-01a`, `07-01b`, `07-01`, `07-02`, `07-02b`, `07-04`, `07-03`.
- Chỉ sửa ghi chú diễn giả: `01-02`, `01-07`, `03-00`, `03-02`, `03-04`, `04-00`, `04-07`, `04-08`, `06-00`. Các số hiệu kết quả trong ngoặc trên mặt trang dùng khoảng trắng không ngắt dòng.
- SVG thêm (bản riêng của deck, hai hình gốc giữ nguyên vì ghi chú dùng và trích nhãn): `img/lec-03/robot-p04-two-step-tree-deck.svg` (cột "$G_0^{[2]}$; xác suất", ô "3; 1/2 (gộp H, L)"); `img/lec-03/gridworld-5x5-deck.svg` (bỏ ba dòng chú thích lặp, cắt khung, giá trị cỡ 28, nhãn cỡ 26, "+10" có viền trắng). Không xóa SVG nào.

### Bảng phát hiện và trạng thái

| Mã | Trang | Mức | Trạng thái |
|---|---|---|---|
| MACH F1 / PB 1 | `01-01b`, mạch 2–4, ghi chú `02-00`, `03-00`, `04-00`, `03-05`, `05-03` | nghiêm trọng | đã sửa theo quyết định (i)–(iv): "Nhắc lại (Bài 02):" ở `01-01b`; `01-03`, `03-01`, `04-02` mở bằng "Nhắc lại:" rồi "Nhu cầu:"; gộp `03-01`/`03-03`; ghi chú tiêu đề mạch nêu phần kế thừa và phần mới; ghi chú `03-05`, `05-03` ghi "đã có ở Bài 02 (Mệnh đề 02.13)" |
| MACH F2 | `01-03`, `02-02` | trung bình | đã sửa: câu "bảng theo trạng thái chỉ đủ khi trạng thái giữ đủ thông tin" ở ghi chú `01-03`; mặt `02-02` "Nhờ tính Markov, phản hồi được liệt kê theo cặp $(s,a)$" |
| MACH F3 | `06-05` | trung bình | đã sửa (cách 1): dòng "Nhu cầu:" gộp $\pi$ với $p$ |
| MACH F4 | `07-01a` | trung bình | đã sửa: hàng "Giá trị $v_\pi$, $q_\pi$" |
| MACH F5 | `03-02` | nhẹ | đã sửa (ghi chú) |
| MACH F6 | `04-04` | nhẹ | đã sửa: ghi chú dẫn công thức tích; mặt trang dùng "Nhu cầu:" thay câu "Muốn…" để không thêm khuôn câu PB 12 chê |
| MACH F7 / PB 5 | `05-07` | nhẹ / trung bình | đã sửa |
| MACH F8 / PB 14 | `07-00` | nhẹ | đã sửa: dòng dẫn mới; từ khóa "Tính Markov · Tính dừng · Chiết khấu · Bốn giới hạn" |
| MACH F9 | `07-04` | nhẹ | đã sửa: câu 2 thành $\gamma=0$, câu 3 thành trạng thái không ghi vị trí |
| MACH F10 | toàn deck | nhẹ | đã sửa: "trạng thái thiếu phòng làm việc" |
| MACH F11, F12, F13 | `06-03`, `01-02b`, `06-07c` | nhẹ | đã sửa |
| PB 2 | `01-04` | trung bình | đã sửa |
| PB 3 / SV 1 | `01-01d` | trung bình | đã sửa: dòng "Ký hiệu:" có $\mathcal A(s)$, $\mathcal R$, $\Pr_\pi$, $\mathbb E_\pi$, $\mathrm H$, $\mathrm L$, $\mathrm{tim},\mathrm{cho},\mathrm{sac}$; tách thành trang riêng vì một trang vượt 60 âm tiết |
| PB 4 | `01-07b` | trung bình | đã sửa (thêm trang) |
| PB 6 | `05-06` | trung bình | đã sửa: "Trực quan." trước Bổ đề, bỏ "Ý nghĩa:" |
| PB 7 / SV nhẹ 1 | `05-07`, `05-09`, `05-10` | trung bình | đã sửa: hai dòng "Chứng minh."; đề `05-10` nêu chuỗi bằng lời (tính Markov của phần tương lai, $q$ theo $v$, $v$ theo $q$); số hiệu 03.20, 03.22, 03.23 để trong ghi chú diễn giả vì quyết định chung mục 6 cho tối đa một số hiệu trên mặt trang |
| PB 8 | ghi chú `05-06`, `05-10`, lời giải câu 3 `07-04` | trung bình | đã sửa trên deck; đề nghị sửa ghi chú (dưới) |
| PB 9 | `07-04` câu 4 | trung bình | đã sửa |
| PB 10 | `06-07c` | trung bình | đã sửa (cách 2): "hệ hàng chục ẩn", chi phí không nhắc bước 5 |
| PB 11 / SV 2 | `04-06` | trung bình | đã sửa: dòng thưởng kỳ vọng bước sau, Tìm viết đủ |
| PB 12 | `03-01`, `04-02`, `01-03`, `02-02`, `04-06` | nhẹ | đã sửa: câu "Muốn…" chỉ còn trên sáu trang tiêu đề mạch |
| PB 13 / SV 9 / TOAN | `05-00` | nhẹ | đã sửa |
| PB 15 | `01-02b` | nhẹ | đã sửa |
| PB 16 | `05-06b` | nhẹ | đã sửa (mặt trang và ghi chú) |
| PB 17 | `03-05` | nhẹ | đã sửa |
| PB 18 | `04-04`, `06-07e` | nhẹ | đã sửa |
| PB 19 | ghi chú `06-06` | nhẹ | đã sửa (giải thích $\gamma$ trong bộ MRP); đề nghị sửa ghi chú |
| PB 20 / RL nhẹ | ghi chú `05-09`, outline | nhẹ | đã sửa: "sơ đồ cập nhật (backup diagram)" |
| PB 21–23 | ghi chú `01-02b`, `01-06`, `03-04`, `04-07`, `01-02`, `06-06` | nhẹ | đã sửa |
| PB 24 | ghi chú `04-08` | nhẹ | đã sửa |
| PB 25, 26, 27, 28 | `06-08b`, `07-02b`, `03-02`, `07-01b` | nhẹ | đã sửa |
| TOAN 1 | `06-07b` | trung bình | đã sửa |
| TOAN 2 / RL nhẹ | `07-02b`, `07-01b`, `01-02b` | trung bình | đã sửa |
| TOAN 3 | `05-06`, `05-04`, `04-03`, `04-03b` | nhẹ | đã sửa |
| TOAN 4 | `05-07`, `05-08`, `05-09`, `06-07` | nhẹ | đã sửa: "Giả thiết như Định lý 03.21"; số hiệu riêng của bốn kết quả rời khỏi mặt trang (vẫn ở dòng nguồn) để giữ một số hiệu mỗi mặt trang |
| TOAN 5, 6, 7, 8, 9, 10 | `06-07c`/`06-07d`, `06-07e`, `07-01b`, `06-06`, `05-01`, ghi chú `03-05` | nhẹ | đã sửa |
| TOAN 11 | $v_H$, $v_L$ | nhẹ | hoãn theo quyết định điều phối viên: giữ, ghi vào danh sách đồng bộ chéo |
| RL trung bình 1 | phạm vi $\gamma=1$ | trung bình | đã sửa: "Lưu ý:" ở `06-07b`; ghi chú `05-06b`, `06-07b`; vế "hoặc lượt chắc chắn kết thúc" ở `07-02b` |
| RL trung bình 2 | `07-02b`, `06-07e` | trung bình | đã sửa: dòng "Giới hạn:" bốn giới hạn; ghi chú `06-07e` nêu Tình huống 03.2 (324 ô; 84,5 so với 95,4), ghi chú `07-02b` nêu TD(0) dùng mẫu vế phải phương trình Bellman |
| RL nhẹ | `02-00`, `06-01`, `06-07c`, thuật ngữ `01-01b`, "phần thưởng", "mô hình là $p$" (`02-06`), bìa, storyboard §6, cột `07-03` | nhẹ | đã sửa |
| RL nhẹ $\delta$ | `06-07c` | nhẹ | hoãn: giữ $\delta$, ghi vào danh sách đồng bộ chéo |
| SV 3, 4, 5 | `04-05`, `05-04`, `01-06b` | trung bình | đã sửa |
| SV 6 | thời lượng | trung bình | đã sửa: storyboard §4 (trang sinh viên tự làm 3 phút, khối 30 phút, trang có thể bỏ, sửa đếm trùng 03.7/03.8) |
| SV nhẹ 2–8, 10 | nhiều trang | nhẹ | đã sửa; ngắt dòng KaTeX xử lý bằng nhóm `{…}` |
| SV nhẹ 11 | `02-05`, `03-05`, `04-03b`, `05-04` | nhẹ | đã sửa: mỗi trang bỏ một thành phần (Lưu ý, Trực quan, Ký hiệu chuyển đi, Ví dụ thay bằng Ký hiệu) |

Từ chối hoặc áp dụng một phần (lý do):

1. Ghi chú diễn giả `01-01c` giữ Bài tập 03.12 ở mục tiêu 2 vì đó là ánh xạ mục tiêu của ghi chú; bảng `07-03` xếp 03.12 ở mạch 5 theo SV nhẹ 10.
2. "Chuỗi Bổ đề 03.20 → 03.22 → 03.23" trên đề `05-10` viết bằng lời; số hiệu ở ghi chú diễn giả (quyết định chung mục 6).
3. Hình trục thời gian ở `03-01` bị bỏ khỏi trang gộp (tràn khung); dữ kiện $(0,2,2)$ vẫn trên mặt trang.
4. `07-02b` 7 dòng, 75 âm tiết: ngoại lệ ghi trong storyboard mục 5 (năm dòng song song với `01-02b`, dòng giới hạn, dòng nguồn).

### Lệch tạm thời deck–ghi chú

- Deck nêu bốn giới hạn (thêm "trạng thái phải Markov"); Tóm tắt chương của ghi chú nêu ba.
- Deck dùng "sơ đồ cập nhật"; ghi chú còn "sơ đồ dự phòng".
- `06-07e` ghi $-1{,}3452$; Tình huống 03.1 ghi $-1{,}345$ với kết quả $8{,}789$.

### Đề nghị sửa ghi chú (sau giai đoạn II)

| Vị trí trong ghi chú | Nội dung sửa | Nguồn |
|---|---|---|
| Mệnh đề 03.11, Bổ đề 03.18 | Thêm câu: đã phát biểu ở ghi chú Bài 02 (Mệnh đề 02.13(a)(b)); ở đây dùng cho MDP hữu hạn | MACH đề nghị 1, PB đề nghị 4 |
| Kiến thức tiên quyết, dòng "Trạng thái và tính Markov trực quan" | Bỏ chữ "trực quan"; dẫn Định nghĩa 02.5 | MACH đề nghị 2 |
| Nhận xét 03.25; lời giải Bài tập 03.7(a) | "Bổ đề 03.19 dùng tính Markov một bước qua quy tắc sinh; Bổ đề 03.20 dùng tính Markov cho toàn bộ phần tương lai và tính dừng của $\pi$" | PB đề nghị 1 |
| Dòng 1036–1038 và `outline.md` | "sơ đồ dự phòng" → "sơ đồ cập nhật (backup diagram)" | PB đề nghị 2, RL đề nghị 1 |
| Định nghĩa 03.26 | Một câu vì sao bộ MRP chứa $\gamma$ còn MDP để $\gamma$ ngoài bộ | PB đề nghị 3 |
| Tình huống 03.1 | $10+0{,}9\cdot(-1{,}3452)\approx8{,}789$ (hoặc $\approx8{,}79$) | TOAN đề nghị 1 |
| Thuật toán 03.29, bước 1 | Kiểm $p(\cdot,\cdot\mid s,a)$ khi đầu vào là hàm động lực đầy đủ | TOAN đề nghị 2 |
| Phần mở Mục 4 | "sai số tới $3/2$" → "cận sai số $3/2$" (sai số thật $5/8$) | TOAN 9 |
| Tóm tắt chương | Thêm giới hạn thứ tư: trạng thái phải có tính Markov (Tình huống 03.2) | RL trung bình 2 (biên tập viên) |
| Mục tiêu 2 | Cân nhắc xếp Bài tập 03.12 (tính lùi theo Bổ đề 03.18) vào mục tiêu 4 | SV nhẹ 10 |

### Danh sách đồng bộ chéo

- $v_H$, $v_L$ → $v_{\mathrm H}$, $v_{\mathrm L}$ (deck và ghi chú; TOAN 11).
- Dung sai $\delta$ của Thuật toán 03.29 trùng chữ với sai số TD $\delta_t$ của Bài 05 (RL nhẹ).
- $P^\pi$, $r^\pi$ → $P_\pi$, $r_\pi$ (quyết định chung mục 1, có từ trước).

### Số dự kiến của `exercises.md` (cho giai đoạn III)

Bảng `07-03` chỉ ghi Bài tập 03.1–03.14 của ghi chú và dòng "Tệp bài tập: chưa có". Bài tập bổ sung của `exercises.md` dự kiến đánh số từ 03.15 (chung bộ đếm với ghi chú). Trang có đề và lời giải để `exercises.md` liên kết "Trùng trang chiếu": `01-07`/`01-07b` (03.1), `02-07`/`02-07b` (03.2), `03-06`/`03-06b` (03.3), `04-08`/`04-08b` ((a) 03.5; (b) 03.4(a)(b); (c) 03.4(c)), `05-10b` (03.6), `05-10` (03.7, lời giải trong ghi chú diễn giả), `06-08`/`06-08b` (03.8), `07-01`/`07-02` (03.13).

### Mật độ

`density.py` trước vòng biên tập: 71 trang, trung bình 45,0 âm tiết, 9 dòng bị đánh dấu (đều ngoại lệ). Sau: 72 trang, trung bình 46,7, 11 dòng bị đánh dấu, đều là ngoại lệ ghi trong storyboard mục 5: `01-01` (luận đề 22 âm tiết), `01-01c` (67, trang mục tiêu), `01-02` (8 dòng), năm trang tiêu đề mạch (dòng dẫn 21–25), `06-07d` (giả mã 7 bước), `07-02b` (75 âm tiết, 7 dòng; mới), `07-03` (62, 10 dòng). Không trang nội dung nào trên 60 âm tiết ngoài ngoại lệ.

### Tự kiểm `no-ai-slop` (Edit)

Phạm vi: mặt trang và ghi chú diễn giả của mọi trang đã đổi, storyboard và outline phần đã đổi. Đối chiếu `eval.md`: không thêm số liệu không có căn cứ (số mới đều tính lại: $\tfrac12(2+\tfrac14)+\tfrac12(-2)=\tfrac18$; $\mathbb E_\pi[R_2]=\tfrac54$; $\gamma^2M/(1-\gamma)=\tfrac32$; $\gamma=0$ cho $v_\pi=r^\pi=(2,\tfrac12)$; $10-0{,}9\cdot1{,}3452=8{,}7893$; sai số thật hai bước $5/8$; xác suất $1/2$, $1/4$ của Bài tập 03.1; số CartPole lấy từ Tình huống 03.2); không "ta thấy", "chúng ta", "rõ ràng", "hãy", "đáp án", "tổng thưởng"; không ghi chú mở bằng "Trang này" hay lấy "Mạch/Phần/Bài này" làm chủ ngữ; câu "Muốn…" chỉ còn trên trang tiêu đề mạch; "thưởng" đứng riêng chỉ còn trong "thưởng kỳ vọng"; ghi chú diễn giả 50–150 âm tiết (đếm công thức là một từ), riêng `05-06b` đã rút còn khoảng 150. Lời dẫn theo vị trí ("trang trước", "ví dụ trước") đã thay bằng tên đối tượng.

### Kiểm tra trình duyệt

- `deck_check.py` của điều phối viên (cổng 8799), 1600×900 và 390×844: 72 trang, 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ra ngoài, 0 tài nguyên lỗi, không cuộn ngang; sáu trang tiêu đề mạch `02-00`…`07-00`. Cờ tràn (30 trang) là báo giả đã được vai SV xác định (phần tử MathML ẩn của KaTeX).
- Script đo riêng (bỏ `.katex-mathml`, tắt chuyển cảnh, so với khung `.slides`, chặn yêu cầu `api-reloadserver`): 0 trang tràn ở hai cỡ sau khi sửa `03-01`, `04-06`, `05-07`, `06-07e`; chữ thân nhỏ nhất 0,80em, bảng 0,752em, `.caption` 0,656em, `.strand-keys` 0,72em. Số trên trang tiêu đề mạch trùng chỉ số ngang (ảnh 390 px).
- Ảnh trong scratchpad `ed03/shots/` (mọi trang ở 1600×900 và các trang đổi ở 390×844; tấm ghép `sheet-*.png`); đã tự xem.
- `git diff --check` sạch trên deck, `img/lec-03/`, `planning/lec-03/`.

## Rà lại vòng 2 và sửa (giai đoạn II)

### Tác tử

- Hai tác tử rà lại, chỉ đọc, trên bản 72 trang sau vòng biên tập: toán và thuật toán (`deckrecheck-03-TOAN.md`) và kết nối và mạch (`deckrecheck-03-MACH.md`). Loại, mô hình và mức do điều phối viên tạo (Claude Opus 5.5, `high`). Kết quả: 0 chặn, 0 nghiêm trọng; trung bình MACH R1–R3; nhẹ TOAN 1–5 cùng một mục ngoài vai, MACH R4–R10.
- Biên tập viên: cùng tác tử `general-purpose`, Claude Opus 5.5, mức `high`, theo quyết định vòng 2 của điều phối viên; `no-ai-slop` chế độ Edit; không sửa ghi chú bài giảng và CSS chung; không commit.

### Bảng mã và trạng thái

| Mã | Trang | Mức | Trạng thái |
|---|---|---|---|
| MACH R1 | `03-01` | trung bình | đã sửa: "Nhu cầu: Chờ mãi cho $1+1+\cdots=\infty$; cần quy ước chung cho chuỗi hữu hạn và vô hạn, và cận cho robot."; vế "phần thưởng sớm có trọng số lớn hơn" chuyển vào ghi chú diễn giả; storyboard K3 cập nhật. 51 âm tiết |
| MACH R2 = TOAN 1 | `01-02b` dòng 6; `07-02b` dòng 4–6 | trung bình | đã sửa: "Cùng giả thiết, $\gamma<1$ làm $I-\gamma P^\pi$ khả nghịch: …"; bỏ vế "hoặc lượt chắc chắn kết thúc" khỏi mặt `07-02b` (giữ trong ghi chú `07-02b` và dòng "Lưu ý:" của `06-07b`); dòng 4 của `07-02b` thêm $v_\pi$, $q_\pi$ hữu hạn |
| MACH R3 | `05-07`, `05-08`, `05-09`, `06-07` | trung bình | đã sửa: "Giả thiết như phương trình Bellman cho $v_\pi$" và số hiệu riêng 03.22, 03.23, 03.24, 03.27 sau phát biểu; mỗi mặt trang một số hiệu. `05-09`: câu "tổng trong bằng $0$…" tách thành dòng sau công thức để dòng giả thiết không quá 20 âm tiết |
| TOAN 2 = MACH R4 | `07-02b`, ghi chú `07-00`, `07-02b` | nhẹ | đã sửa: thứ tự giới hạn trên mặt trang theo outline (cần biết $p$; chi phí $n^3$; chọn chính sách; trạng thái Markov); ghi chú `07-00` gọi tên giới hạn Bài 04 xử lý; ghi chú `07-02b` nêu Bài 07 gặp lại giới hạn Markov |
| TOAN 3 | ghi chú `06-07e` | nhẹ | đã sửa: "Bước có thể hỏng…; định lý nghiệm duy nhất vẫn đúng cho MDP thay thế dựng từ các ô" |
| TOAN 4 | `05-04` | nhẹ | đã sửa: mặt trang thêm "MDP hữu hạn"; ghi chú thêm điều kiện $\pi(a\mid s)>0$ cho đẳng thức thứ hai |
| TOAN 5 | ghi chú `05-10` | nhẹ | đã sửa: "hai kỳ vọng phần tương lai không thể cùng bằng $v_\pi(\mathrm L)$" |
| TOAN ngoài vai | `07-04` câu 3 | nhẹ | đã sửa: "Vị trí gần hoặc xa cửa cố định, không ghi vào trạng thái: …"; bù mật độ bằng rút gọn câu 1, 2; ghi chú câu 3 dẫn Bài tập 03.1 |
| MACH R5 | `06-07b` | nhẹ | đã sửa: "…; với $\gamma=1$, định lý cần thêm: mọi lượt chắc chắn kết thúc." |
| MACH R6 | `04-02`, `04-06` | nhẹ | đã sửa: `04-02` "Nhu cầu: quy tắc chọn hành động theo xác suất, dùng chung ở mọi thời điểm."; `04-06` "…; $v_\pi(\mathrm L)$ trộn các hành động theo $\pi$." |
| MACH R7 | `01-01b`, `01-01c`, `01-03`, `01-04`, `01-06`, `02-04`, `03-04`, `04-05`; outline mục 7 | nhẹ | đã sửa theo cách (i): tiếng Anh ở lần dùng đầu (`01-01b`: Markov property, dynamics function, return, discount factor, state-value function; `01-03`: trajectory), bỏ lặp ở trang định nghĩa; `01-01b` thay "lịch sử" bằng "quá khứ" để "lịch sử (history)" vẫn ở lần dùng đầu `01-04`; outline mục 7 sửa cột lần đầu, dòng "policy" ghi rõ deck chỉ có "stationary policy". Quét lại: mỗi cụm tiếng Anh xuất hiện một lần |
| MACH R8 | ghi chú `01-01b`, `07-00` | nhẹ | đã sửa: không lấy tài liệu làm chủ ngữ, không kể cấu trúc trang |
| MACH R9 | ghi chú `06-07c` | nhẹ | đã sửa: "dừng sau khi trả $v$" |
| MACH R10 | `img/lec-03/robot-p03-reward-timeline.svg`, `robot-p03-discounted-bands.svg` | nhẹ | quyết định: cả hai không được deck lẫn ghi chú bài giảng tham chiếu (`grep` trên deck và `materials/`). `robot-p03-discounted-bands.svg` khôi phục về bản HEAD bằng `git checkout --` (không xóa tệp); `robot-p03-reward-timeline.svg` không có thay đổi so với HEAD, giữ nguyên |

Không từ chối mục nào. Lưu ý cho điều phối viên: ba SVG khác không còn được dùng vẫn mang thay đổi chưa commit từ lượt soạn đầu (`robot-p03-geometric-series.svg`, `robot-p07-branch-wait.svg`, `robot-p07-three-actions-values.svg`, chỉ sửa nhãn và `aria-label`); vòng này không động tới.

### Đề nghị sửa ghi chú (bổ sung)

| Vị trí trong ghi chú | Nội dung sửa | Nguồn |
|---|---|---|
| Tóm tắt chương | Nói rõ tính duy nhất không cần giả thiết mới ngoài các giả thiết của Định lý 03.21; $\gamma<1$ vừa cho kỳ vọng hữu hạn vừa làm $I-\gamma P^\pi$ khả nghịch | MACH R2, TOAN đề nghị 1 |
| Tóm tắt chương | Khi thêm giới hạn thứ tư (trạng thái phải Markov), giữ câu "Bài 04 xử lý hai giới hạn sau" đúng: gọi tên giới hạn hoặc tách giới hạn Markov thành câu riêng | TOAN đề nghị 1, TOAN 2 |
| Sau Định lý 03.21, gạch "Bỏ tính Markov" (tùy chọn) | Một câu: ở ví dụ một trạng thái, phương trình lập từ bảng trung bình có thể tình cờ vẫn đúng; ví dụ chỉ làm hỏng lập luận, phản ví dụ cho kết luận là Tình huống 03.2 | TOAN đề nghị 2, TOAN 5 |

### Kiểm tra sau sửa

- `density.py`: 72 trang; dòng bị đánh dấu chỉ còn các ngoại lệ đã ghi trong storyboard mục 5 (`01-01`, `01-01c`, `01-02`, năm trang tiêu đề mạch, `06-07d`, `07-02b` 73 âm tiết 7 dòng, `07-03`). Trang đổi: `01-01b` 60, `01-01c` 66 (trang mục tiêu), `01-02b` 60, `01-03` 60, `01-04` 30, `01-06` 39, `02-04` 49, `03-01` 51, `03-04` 37, `04-02` 46, `04-05` 57, `04-06` 39, `05-04` 40, `05-07` 57, `05-08` 41, `05-09` 37, `06-07` 33, `06-07b` 52, `07-02b` 73, `07-04` 59.
- `deck_check.py` (cổng 8799), 1600×900 và 390×844: 72 trang, 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ra ngoài, 0 tài nguyên lỗi, không cuộn ngang; sáu trang tiêu đề mạch. Script đo riêng (bỏ `.katex-mathml`): 0 trang tràn ở hai cỡ.
- Đã tự xem ảnh 1600×900 của mọi trang đổi (scratchpad `ed03/shots/sheet-1600-*.png`).
- `git diff --check` sạch trên deck, `img/lec-03/`, `planning/lec-03/`.

### Quyết định của điều phối viên (2026-10-14, giai đoạn II, deck)

- Tác tử: tác tử soạn kiêm biên tập (general-purpose, claude-opus-5-5, high) hai vòng, bị dừng một lần theo yêu cầu người dùng và nối lại sau khi rà trạng thái đĩa; rà lại toán và rà lại mạch (general-purpose, claude-opus-5-5, high, chỉ đọc); điều phối viên Claude Fable 5.1 (medium).
- Kiểm độc lập sau vòng 2: `density.py` chỉ gắn cờ các trang có ngoại lệ trong `storyboard.md`; Playwright 1600×900 và 390×844: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang, đủ trang tiêu đề mạch; ảnh các trang đổi chính xem trực tiếp; `git diff --check` sạch.
- Ba SVG không được deck lẫn ghi chú dùng (`robot-p03-geometric-series.svg`, `robot-p07-branch-wait.svg`, `robot-p07-three-actions-values.svg`) được khôi phục về bản HEAD, không đưa vào commit.
- Quyết định: **chấp nhận**; commit `fix(lecture-03)`.

## Đợt sửa 2026-10-14 — Sửa ghi chú sau giai đoạn II

### Tác tử và phạm vi

- Vai: tác tử biên tập ghi chú bài giảng (viết tệp), theo `brief_note_revision.md` của điều phối viên. Loại `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high` (theo brief; điều phối viên xác nhận bằng lệnh gọi tác tử). `no-ai-slop` chế độ Edit. Không commit, không push.
- Tệp sửa: `materials/lec-03/lecture-note.md`; `img/lec-03/backup-diagrams.svg` (chỉ ghi chú dùng; deck không tham chiếu); mục này của review-log. Không sửa deck, `outline.md`, `storyboard.md`, `index.html`, CSS.
- Danh sách việc: mười dòng "Đề nghị sửa ghi chú (sau giai đoạn II)", ba dòng "Đề nghị sửa ghi chú (bổ sung)" của vòng 2, và mục "Lệch tạm thời deck–ghi chú". Đối chiếu với deck đã commit (`01-01c`, `05-06`, `05-06b`, `05-09`, `05-10`, `06-06`, `06-07b`, `06-07e`, `07-00`, `07-02b`, `07-04`) và ghi chú Bài 02 (Định nghĩa 02.5, Mệnh đề 02.13).

### Bảng đề nghị và trạng thái

Số dòng là của tệp sau sửa.

| Đề nghị | Nguồn | Xử lý | Trạng thái | Dòng mới |
|---|---|---|---|---|
| Mệnh đề 03.11, Bổ đề 03.18 dẫn Bài 02 | MACH 1, PB 4 | Câu dẫn trước Mệnh đề 03.11: đã có ở Mệnh đề 02.13(b) với $R_{\max}$ thay $M$; ở đây dùng cho MDP hữu hạn, chứng minh viết lại vì Bổ đề 03.20 dùng lại lập luận chuỗi trội. Câu dẫn trước Bổ đề 03.18: đã có ở Mệnh đề 02.13(a) | đã sửa | 478, 832 |
| Tiên quyết "tính Markov trực quan" | MACH 2 | Bỏ "trực quan", dẫn Định nghĩa 02.5. Sửa kéo theo: câu mở mục Kiến thức tiên quyết ("Ghi chú Bài 02 đang được đánh số lại…") không còn đúng, thay bằng quy ước dẫn `02.k`; câu sau Nhận xét 03.3 dẫn "Định nghĩa 02.5" thay "Mục 2" | đã sửa | 16, 19, 208 |
| Nhận xét 03.25; lời giải Bài tập 03.7(a) | PB 1 | Nhận xét 03.25: Bổ đề 03.19 dùng tính Markov một bước qua quy tắc sinh (không cần tính dừng vì chỉ xét một thời điểm); Bổ đề 03.20 dùng tính Markov cho toàn bộ phần tương lai và tính dừng của $\pi$, $p$; Bổ đề 03.18 không dùng cả hai. Lời giải 03.7(a): thêm câu về tính Markov một bước trong quy tắc sinh (trọng số $p$ của tầng phản hồi và thừa số $p$ của (3.2)), ở Ví dụ 03.4 quy tắc này cũng hỏng; câu cũ "không bằng một số $v_\pi(\mathrm L)$ chung" đổi thành "hai kỳ vọng … không thể cùng bằng $v_\pi(\mathrm L)$" theo TOAN 5 vòng 2. "Kiểm tra lại" của 03.7 ghi rõ (4.3) dùng tại $t=0$, $h_0=(s)$ | đã sửa | 1157, 1197, 1201 |
| "sơ đồ dự phòng" → "sơ đồ cập nhật (backup diagram)" | PB 2, RL 1 | Đổi ở `alt`, đoạn đọc hình và câu sau Hệ quả 03.24; SVG `backup-diagrams.svg` đổi `<title>` và hai nhãn tiêu đề trong hình (chỉ chữ, không đổi bố cục; đã xem ảnh chụp 1100×470). `outline.md` dòng 130 còn ghi "ghi chú bài giảng còn viết 'sơ đồ dự phòng'": ngoài phạm vi tệp của đợt này, chuyển điều phối viên | đã sửa (ghi chú, SVG); outline hoãn | 1036, 1038, 1152 |
| Định nghĩa 03.26: $\gamma$ trong bộ MRP | PB 3 | Một câu sau định nghĩa: MRP lập ra để tính giá trị của một chính sách cố định, hệ của nó chứa $\gamma$ trong mọi hệ số (hệ số $\tfrac14=\gamma\cdot\tfrac12$ của (5.1)); bộ $\mathcal M$ chỉ mô tả môi trường nên $\gamma$ đứng ngoài (tiểu mục 1.5). Khớp ghi chú diễn giả `06-06` | đã sửa | 1299 |
| Tình huống 03.1: $-1{,}3452$ | TOAN 1 | $10+0{,}9\cdot(-1{,}3452)\approx8{,}789$; "giá trị ba chữ số" → "giá trị thập phân". Tính lại bằng khử Gauss trên số hữu tỉ: $v_\pi(\mathrm A')=-1{,}345231\ldots$, $v_\pi(\mathrm A)=8{,}789292\ldots$, $v_\pi(\mathrm B')=0{,}358186\ldots$, $v_\pi(\mathrm B)=5{,}322368\ldots$. Bản cũ $10+0{,}9\cdot(-1{,}345)=8{,}7895$ không làm tròn chắc về $8{,}789$; $5+0{,}9\cdot0{,}358=5{,}3222\approx5{,}322$ giữ nguyên | đã sửa | 1536, 1541 |
| Thuật toán 03.29, bước 1 | TOAN 2 | Tách ba trường hợp: $\pi(\cdot\mid s)$; hàm động lực đầy đủ thì kiểm $p(\cdot,\cdot\mid s,a)$ trên $\mathcal S^+\times\mathcal R$ theo (1.3); hai mảng thì kiểm $p(\cdot\mid s,a)$ trên $\mathcal S^+$. Ký hiệu dung sai $\delta$ giữ nguyên (đồng bộ chéo hoãn) | đã sửa | 1449 |
| Mở Mục 4: "sai số tới $3/2$" | TOAN 9 | "cận sai số $3/2$", kèm sai số thật $\tfrac{13}4-\tfrac{21}8=\tfrac58$ (pin cao, Ví dụ 03.10) và $\tfrac74-\tfrac98=\tfrac58$ (pin thấp, Bài tập 03.4) | đã sửa | 802 |
| Tóm tắt chương: giới hạn thứ tư | RL trung bình 2 | "Bốn giới hạn còn lại": thêm "trạng thái phải có tính Markov (Tình huống 03.2)" | đã sửa | 1588 |
| Mục tiêu 2: xếp Bài tập 03.12 vào mục tiêu 4 | SV nhẹ 10 | Từ chối chuyển. Bài tập 03.12 tính $G_3,\dots,G_0$ rồi kiểm theo Định nghĩa 03.9, tức kỹ năng "tính lợi tức chiết khấu của một dãy phần thưởng" của mục tiêu 2; mục tiêu 4 là chứng minh phương trình Bellman và định vị giả thiết, bài này không dùng kỳ vọng hay tính Markov. Ghi chú diễn giả `01-01c` của deck đã commit cũng ghép 03.12 với mục tiêu 2. Thay vào đó, mục tiêu 2 dẫn thêm Bổ đề 03.18 để lý do có mặt của 03.12 hiện rõ. Bảng `07-03` xếp 03.12 theo mạch (vị trí của Bổ đề 03.18), là cách ánh xạ khác, không mâu thuẫn | từ chối (sửa thay thế) | 8 |
| Tóm tắt: tính duy nhất không cần giả thiết mới | MACH R2, TOAN 1 (vòng 2) | "Hai giả thiết của Định lý 03.21, MDP hữu hạn và $\gamma<1$, vừa cho lợi tức có kỳ vọng hữu hạn vừa làm $I-\gamma P^\pi$ khả nghịch, nên không cần giả thiết mới…". Sửa kéo theo cùng ý ở hai chỗ khác: đoạn sau Ví dụ 03.17 ("với cái giá là hai giả thiết thêm vào" sai vì Định lý 03.21 đã có cả hai) và câu kết Mục 4 | đã sửa | 1588, 1432, 1204 |
| Tóm tắt: câu "Bài 04 xử lý hai giới hạn sau" | TOAN 1, TOAN 2 (vòng 2) | Gọi tên giới hạn: Bài 04 xử lý chi phí giải hệ và việc chọn chính sách khi vẫn biết mô hình; Bài 05–06 bỏ giả thiết biết $p$; giới hạn Markov xuất hiện lại ở Bài 07 (câu riêng). Khớp ghi chú diễn giả `07-00`, `07-02b` | đã sửa | 1588 |
| Sau Định lý 03.21, gạch "Bỏ tính Markov" (tùy chọn) | TOAN 2, TOAN 5 (vòng 2) | Đã làm: với $\gamma=1/2$ và phòng đầu chọn đều, hai kỳ vọng phần tương lai sau $h$, $h'$ là $\tfrac23$, $\tfrac43$, còn $v_\pi(\mathrm L)=1$; phương trình lập từ bảng trung bình $p(\mathrm L,1\mid\mathrm L,\mathrm{cho})=p(\mathrm L,0\mid\mathrm L,\mathrm{cho})=\tfrac12$ tình cờ đúng ($v=\tfrac1{2(1-\gamma)}$ thỏa $v=\tfrac12+\gamma v$); phản ví dụ cho kết luận là Tình huống 03.2 | đã sửa | 1042 |

Số liệu tính lại cho chỗ sửa: sau $h=(\mathrm L,\mathrm{cho},1,\mathrm L)$ robot ở phòng 2 nên $G_1=\gamma/(1-\gamma^2)=\tfrac23$; sau $h'$, $G_1=1/(1-\gamma^2)=\tfrac43$; trung bình $1=\tfrac1{2(1-\gamma)}$. Lưới 5×5 như trên (khử Gauss trên `fractions.Fraction`).

Kiểm tra chéo không đổi: đoạn kết Mục 5 (dòng 1517) vẫn nêu ba giới hạn vì giới hạn Markov chỉ xuất hiện ở Tình huống 03.2 ngay sau đó; Tóm tắt chương nêu bốn. Số hiệu kết quả, ví dụ, bài tập, tình huống và `note-topic-id` giữ nguyên.

### Hoãn (đồng bộ chéo, không làm ở đợt này)

- $P^\pi$, $r^\pi$ → $P_\pi$, $r_\pi$.
- $v_H$, $v_L$ → $v_{\mathrm H}$, $v_{\mathrm L}$.
- Ký hiệu dung sai $\delta$ của Thuật toán 03.29 (trùng $\delta_t$ của Bài 05).
- `outline.md` dòng 130: bỏ vế "ghi chú bài giảng còn viết 'sơ đồ dự phòng'" sau khi đợt này được chấp nhận.

### Tự kiểm `no-ai-slop` (Edit) và kết quả kiểm tra

- Phạm vi: mọi câu thêm hoặc sửa ở các dòng trong bảng trên. Đối chiếu `eval.md`: không thêm số liệu không có căn cứ (mọi số mới đã tính lại); không từ cấm, không câu hỏi, không "hãy", "ta thấy", "rõ ràng"; tài liệu không làm chủ ngữ; không câu kết kịch tính; dấu hai chấm chỉ dùng cho danh sách hoặc trước công thức. Câu "Ví dụ này làm hỏng lập luận nhưng không bác bỏ kết luận" giữ dạng đối lập vì đó là nội dung toán học cần phân biệt.
- `note_check.py`: 31 môi trường bộ đếm chung, 17 ví dụ, 14 bài tập, không khoảng trống, không trùng; 104 khối; 0 dấu `\(`, `\[`. Số từ `wc -w`: 23 098 trước, 23 660 sau (+562, do mười ba mục thêm câu; vượt mức 23 100 của vòng trước, chờ điều phối viên quyết định có rút chỗ khác hay không).
- `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 104 khối, 0 lỗi console, 0 yêu cầu ra ngoài, không tràn (`overflow: false`; `scrollWidth` 482 ở 390 px như vòng trước, do bảng và MathML ẩn trong vùng cuộn riêng).
- `git diff --check` sạch trên `materials/lec-03/`, `img/lec-03/backup-diagrams.svg`, `planning/lec-03/review-log.md`. SVG phân tích được bằng `xml.dom.minidom`.
- Ghi chú Bài 02 có thay đổi chưa commit của luồng việc khác (không do tác tử này); đã kiểm trên bản làm việc: Định nghĩa 02.5 (Tính Markov) và Mệnh đề 02.13(a)(b) giữ số hiệu và nội dung mà ghi chú Bài 03 dẫn.

### Rà lại sau đợt sửa và sửa bổ sung

- Tác tử rà lại: vai toán và nhất quán, `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high`, chỉ đọc (`noterecheck-03.md`): 0 chặn, 0 nghiêm trọng, 1 trung bình, 10 nhẹ. Biên tập viên: cùng tác tử của đợt sửa trên, theo quyết định của điều phối viên; `no-ai-slop` chế độ Edit; không cắt số từ theo chỉ đạo; không commit.

| Mức | Vị trí | Xử lý | Trạng thái | Dòng mới |
|---|---|---|---|---|
| trung bình | gạch "Bỏ tính Markov" sau Định lý 03.21; câu dẫn | "Phản ví dụ cho chính kết luận" hạ thành "Một trường hợp quan sát được là Tình huống 03.2 …, chênh lệch gộp cả khả năng ô mất tính Markov lẫn cách dựng $\hat p$"; câu dẫn đổi thành "mỗi giả thiết bị bỏ đều làm hỏng một bước của chứng minh" (đúng cho cả ba gạch) | đã sửa | 1040, 1042 |
| nhẹ | cùng gạch | Thêm điều kiện "và phân phối phòng như nhau ở mọi bước"; bỏ "tình cờ", dùng "vẫn đúng do cấu trúc này"; ghi rõ $v_\pi(\mathrm L)=1$ là kỳ vọng của $G_0$ khi $S_0=\mathrm L$ trên quá trình thật | đã sửa | 1042 |
| nhẹ | Nhận xét 03.25 | Bổ đề 03.19 chỉ dùng quy tắc sinh tại một thời điểm, không dùng phần "cùng hàm $p$ cho mọi $t$" (tính dừng); (4.4) vẫn đúng với hàm động lực riêng của thời điểm $t$ | đã sửa | 1157 |
| nhẹ | lời giải Bài tập 03.7(a) | Bỏ "còn"; bỏ vế lý do lặp; dẫn Bước 1 của Mệnh đề 03.22 (như Bổ đề 03.19(b)) | đã sửa | 1197 |
| nhẹ | sau Ví dụ 03.17 | Thêm mắt xích "(tập $\mathcal R$ hữu hạn cho $\lvert R_k\rvert\le M$)" | đã sửa | 1432 |
| nhẹ | Tóm tắt chương | "Hai trong các giả thiết của Định lý 03.21" | đã sửa | 1588 |
| nhẹ | sau Nhận xét 03.3 | "khớp Định nghĩa 02.5 … trong trường hợp các tập hữu hạn; định nghĩa ấy còn đòi đẳng thức với mọi chính sách của tác tử" | đã sửa | 208 |
| nhẹ | trước Mệnh đề 03.11, trước Bổ đề 03.18 | Bỏ tài liệu làm chủ ngữ: "Cận này đã có ở Mệnh đề 02.13(b) …", "Hệ thức này đã có ở Mệnh đề 02.13(a) …"; dòng 832 bỏ "cho MDP hữu hạn" | đã sửa | 478, 832 |
| nhẹ | Mục tiêu 2 | Thêm kỹ năng "tính lùi lợi tức theo $G_t=R_{t+1}+\gamma G_{t+1}$" | đã sửa | 8 |
| nhẹ | "Kiểm tra lại" của Bài tập 03.7 | Điều phối viên không yêu cầu; giữ nguyên (người rà cho phép giữ) | giữ | 1201 |
| — | `outline.md` dòng 130 | Theo cho phép của điều phối viên: bỏ vế "ghi chú bài giảng còn viết 'sơ đồ dự phòng', đề nghị sửa ghi chú", ghi "ghi chú bài giảng đã khớp 2026-10-14" | đã sửa | outline 130 |

Kiểm tra sau sửa: `note_check.py` 31/17/14, liên tục, không trùng, 104 khối, 0 `\(`/`\[`; số từ `wc -w` 23 759 (không cắt theo chỉ đạo). `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, 0 yêu cầu ra ngoài, không tràn. `git diff --check` sạch trên `materials/lec-03/`, `planning/lec-03/`, `img/lec-03/`. Tự kiểm `no-ai-slop` (Edit) trên các câu đổi: không từ cấm, không câu hỏi, tài liệu không làm chủ ngữ, không "tình cờ" hay câu khẳng định vượt bằng chứng.

### Quyết định của điều phối viên (2026-10-14, sửa ghi chú sau giai đoạn II)

- Kiểm độc lập: `note_check.py` sạch; viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 0 lỗi console, không tải ngoài; `backup-diagrams.svg` là XML hợp lệ, deck không dùng; `git diff --check` sạch. Rà lại toán (Opus 5.5 high, chỉ đọc): 1 trung bình, 10 nhẹ, đã sửa (một mục nhẹ giữ nguyên có lý do).
- Quyết định: **chấp nhận**; commit `fix(materials-03)`.

## Đợt sửa 2026-10-12 — Giai đoạn III: bài tập

### Tác tử và phạm vi

- Vai: tác tử soạn `exercises.md` (viết tệp), theo `brief_exercises_writer.md` của điều phối viên, kể cả mục "Bổ sung 2026-10-14". Loại `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high` (theo brief; điều phối viên xác nhận bằng lệnh gọi tác tử). `no-ai-slop` chế độ Edit. Không commit, không push.
- Tệp viết: `materials/lec-03/exercises.md` (tạo mới, 590 dòng, 7 861 từ) và mục này. Không tạo SVG. Không sửa ghi chú, deck, `outline.md`, `storyboard.md`, `index.html`.
- Đầu vào: ghi chú và deck ở HEAD (commit `8aeeb31`, `ab84df8`); kế hoạch C và D của `revision-plan-2026-10-12.md`; danh sách "Bài tập chuyển cho `exercises.md`" và mục "Số dự kiến của `exercises.md`" của tệp này; phiếu Bài tập tuần 2 (`hw02.pdf`) và Bài tập tuần 3 (`hw3.pdf`); Sutton và Barto (2018), bản PDF (trang in bằng trang PDF trừ 22); notebook CartPole của Bài 04.

### Đánh số và quan hệ với ghi chú

- Theo brief bổ sung 2026-10-14, tệp chỉ chứa bài mới, đánh số nối tiếp bài cuối của ghi chú: Bài tập 03.15–03.24. Bài tập 03.1–03.14 của ghi chú không chép lại; đoạn mở và bảng `Mạch | Mở phần | Bài tập` liệt kê chúng theo mạch ("ghi chú: …") và dẫn tới ghi chú.
- Sai khác với kế hoạch C: kế hoạch ghi "03.1–03.9 giữ số hiệu và lời giải của ghi chú" trong tệp này; brief bổ sung yêu cầu bộ đếm nối tiếp, nên tác tử không chép. Lưu ý cho điều phối viên: các tệp `exercises.md` chưa commit của Bài 01, 04, 06, 07 trong cây làm việc có chép lại bài tập trong mục của ghi chú, còn Bài 02, 05 thì không; cần một quyết định chung.
- Ánh xạ số dự kiến của kế hoạch C sang số mới: 03.16 → 03.20, 03.17 → 03.21, 03.18 → 03.24, 03.19 → 03.23. Năm bài chuyển từ ghi chú cũ: 03.2(a)(c) cũ → 03.15, 03.5(b)(c) cũ → 03.16, 03.12(c) cũ → 03.17, 03.3(b)(c) cũ → 03.18, 03.11 cũ → 03.22. Bài mới ngoài danh sách: 03.19 (phương trình Bellman cho $q_\pi$ của robot), để mạch 5 có bài tính toán trong tệp.

### Danh sách bài

| Số | Mức | Mạch | Mục tiêu | Nguồn | Ghi chú |
|---|---|---|---|---|---|
| 03.15 | nhận biết | 2 | 1 | 03.2(a)(c) cũ; S&B bài tập 3.4, tr. 53 | thêm câu (c): bảng $(\mathrm L,-\tfrac12)$, $(\mathrm H,-\tfrac12)$ cùng $p(s'\mid s,a)$, $r(s,a)$ với robot (Mệnh đề 03.6, Phạm vi) |
| 03.16 | nhận biết | 4 | 3 | hw3 bài 1; 03.5(b)(c) cũ | thêm câu (c): $\Pr_\pi(S_t=\mathrm L,A_t=\mathrm{tim})=0$ nên kỳ vọng có điều kiện không xác định |
| 03.17 | nhận biết | 5 | 3, 4 | 03.12(c) cũ | $q_\pi(\mathrm H,\mathrm{cho})=\tfrac{21}8$ cho làm dữ kiện (Bài tập 03.11 là bài củng cố, không giải lại) |
| 03.18 | tính toán | 3 | 2 | 03.3(b)(c) cũ; S&B bài tập 3.8–3.9, tr. 56 | thêm $\gamma=0{,}9$, cận một phía $[-3,2]$, số $K$ của cận phần đuôi |
| 03.19 | tính toán | 5 | 4 | S&B bài tập 3.17, tr. 61; hw02 bài 7–8; Hệ quả 03.24 | mới; hệ con ba ẩn của các cặp có $\pi>0$ |
| 03.20 | tính toán | 6 | 5 | hw02 bài 3 | thêm (c) nghiệm chính xác, (d) $\gamma=1$: vô số nghiệm khi giữ $\mathrm s_3$, nghiệm duy nhất khi coi $\mathrm s_3$ là trạng thái kết thúc (S&B §4.1, tr. 74) |
| 03.21 | chứng minh | 6 | 5 | hw02 bài 4; câu sau Định nghĩa 03.26 | (d) hai MDP cùng MRP, khác $q_\pi(\mathrm L,\mathrm{tim})$ |
| 03.22 | vận dụng | 2 | 1 | 03.11 cũ (bản sửa A6); notebook Bài 04 phần 2, mục 3.1, 7.1 | $\tau$ đổi thành $\Delta t$ theo B-13; thêm giả thiết $\lvert\ddot x\rvert\le10$ m/s² |
| 03.23 | vận dụng | 6 | 2, 5 | đoạn "Bỏ $\gamma<1$" sau Định lý 03.28; S&B §10.3, tr. 249 | thêm công thức $v_\pi$ theo $\gamma$ và phần thưởng trung bình $\tfrac54$ |
| 03.24 | vận dụng | 7 (tổng hợp 2–6) | 1, 4, 5 | hw02 bài 10; S&B ví dụ 3.3, bài tập 3.4 | số liệu sư phạm; kế hoạch C xếp mạch 2, chuyển sang mạch 7 vì bài đi hết chuỗi mô hình → hệ → nghiệm → giả thiết |

Độ phủ: mỗi mức 3–4 bài; mục tiêu 1 (03.15, 03.22, 03.24), 2 (03.18, 03.23), 3 (03.16, 03.17), 4 (03.17, 03.19, 03.24), 5 (03.20, 03.21, 03.23, 03.24); mạch 2–7 đều có bài. hw3 chỉ dùng bài 1, vì quyết định chung mục 8 dành bài 3–9 của hw3 cho Bài 04 (kế hoạch C của Bài 04 dùng bài 6, 7, 9). Ba bài chữa trong 30 phút theo kế hoạch C ứng với 03.20, 03.21 và Bài tập 03.7 của ghi chú.

### Trùng trang chiếu

Không bài nào trùng: mọi trang "Bài tập: …" của deck là Bài tập 03.1–03.8, 03.13 của ghi chú, không chép lại. Dòng "Nguồn" của mỗi bài dẫn trang chiếu chứa dữ kiện hoặc kết quả được dùng; chỉ số lấy bằng `Reveal.getIndices()` trên cổng 8799 (ví dụ `02-03` = `#/2/10`, `06-07c` = `#/6/10`). Trang tiêu đề mạch `02-00`…`07-00` là `#/2/1`…`#/7/1`.

### Số liệu tính lại (script `scratchpad/ex03/`, `fractions.Fraction`)

- 03.18: $\tfrac32$, $0$, $3{,}42$; cận phần đuôi $\tfrac34$ ($M=3$), $[-\tfrac34,\tfrac12]$ với $R\in[-3,2]$; $K=6$ ($0{,}09375$) và $K=55$ ($0{,}0913$; $K=54$ cho $0{,}1014$); khoảng $[-18{,}45;\,25{,}29]$.
- 03.19: hệ ba ẩn cho $q=(\tfrac{13}4,\tfrac{15}8,\tfrac{13}8)$; $q_\pi(\mathrm H,\mathrm{cho})=\tfrac{21}8$, $q_\pi(\mathrm L,\mathrm{tim})=\tfrac34$; khớp Ví dụ 03.15, Bài tập 03.11.
- 03.20: $v=(\tfrac{560}{641};\,-\tfrac{740}{641};\,0)\approx(0{,}874;\,-1{,}154;\,0)$, khớp kế hoạch C; $\gamma=1$: nghiệm $(0{,}8;-1{,}2;0)+c\mathbf 1$, hệ con định thức $0{,}25$, ma trận số lần ghé $\begin{pmatrix}2{,}8&2\\0{,}8&2\end{pmatrix}$.
- 03.22: $\max\lvert\ddot x\rvert$ trên $\lvert\theta\rvert\le12^\circ$ là $9{,}87$ ($\lvert\dot\theta\rvert\le4$), $9{,}94$ ($\le6$), $10{,}23$ ($\le8$) với tham số mặc định của Gymnasium ($m_c=1$, $m_p=0{,}1$, nửa chiều dài $0{,}5$, lực $10$); khoảng $x_{t+1}$: $[0{,}106;0{,}114]$ và $[0{,}086;0{,}094]$. Bước $\tau=0{,}02$ giây và bộ Euler lấy từ notebook Bài 04 (ô in `core.tau`, mục 7.1).
- 03.23: $(P^\pi)^k=P^\pi$; $\mathbb E_\pi[R_{k+1}]=\tfrac54$ với $k\ge1$; tổng $K$ bước $\tfrac{5K\pm3}4$; $v_\pi=r^\pi+\tfrac{5\gamma}{4(1-\gamma)}\mathbf 1$, tại $\gamma=\tfrac12$ cho $(\tfrac{13}4,\tfrac74)$.
- 03.24: $P^\pi$, $r^\pi=(2,2,\tfrac12)$; $v_\pi=(\tfrac{15}4;\,\tfrac{13}4;\,\tfrac74)$; mười một hàng của $p$, tám cặp.
- Tìm kiếm tham số cho 03.24 (Sạc từ $\mathrm L$ về $\mathrm H$ hoặc $\mathrm V$; chính sách ở $\mathrm V$, $\mathrm L$) cho phương án được chọn là phương án duy nhất có nghiệm mẫu số $4$ và nối lại robot hai mức.

### Chỗ cần rà toán soi

- 03.21(b): lập luận lấy trung bình theo lịch sử $h_t$ có cùng dãy trạng thái (hợp rời sai khác tập xác suất $0$).
- 03.20(d) và 03.23(b): phát biểu về $\gamma=1$ dựa vào Sutton và Barto §4.1 và §10.3, ghi chú không chứng minh; tệp chỉ tính trực tiếp, không phát biểu định lý mới.
- 03.22: giả thiết $\lvert\ddot x\rvert\le10$ m/s² là dữ kiện của đề, kèm điều kiện $\lvert\dot\theta\rvert\le6$ rad/s do tác tử tính.
- 03.24(e): ví dụ hai lịch sử chỉ có xác suất dương dưới chính sách Tìm ở $\mathrm L$; đề đã nêu chính sách đó, và "Kiểm tra lại" ghi rằng với $\pi$ của đề bộ đếm luôn bằng $0$.

### Đề nghị sửa deck

- `07-03` (Bài tập về nhà): bảng `Mạch | Bài tập` thêm 03.15, 03.22 (mạch 2); 03.18 (3); 03.16 (4); 03.17, 03.19 (5); 03.20, 03.21, 03.23 (6); 03.24 (7). Thay "Tệp bài tập: chưa có" bằng liên kết viewer `material-viewer.html?doc=materials/lec-03/exercises.md&deck=lecture-03-qua-trinh-quyet-dinh-markov.html`. Ghi chú diễn giả của `07-03` và `01-01c` thêm số hiệu theo mục tiêu như bảng độ phủ ở trên.

### Đề nghị sửa ghi chú

- Câu mở "Bài tập củng cố": thêm rằng `exercises.md` có Bài tập 03.15–03.24.
- Hướng dẫn đọc thêm, dòng Bài tập tuần 2: bài 3 → Bài tập 03.20, bài 4 → 03.21, bài 10 → 03.24; thêm Bài tập tuần 3, bài 1 → 03.16.
- Đồng bộ chéo: tệp bài tập dùng $v_{\mathrm H}$, $v_{\mathrm L}$ (đích của danh sách đồng bộ chéo) và giữ $P^\pi$, $r^\pi$ như ghi chú; khi đổi sang $P_\pi$, $r_\pi$ thì đổi cả tệp này.

### Tự kiểm `no-ai-slop` (Edit) và kết quả kiểm tra

- Phạm vi: toàn bộ `exercises.md`. Đối chiếu `eval.md`: không số liệu, nguồn hay khẳng định không có căn cứ (mọi số đã tính lại; trang S&B xác minh trên bản PDF; mục notebook xác minh trên tệp); không "hãy" ngoài đề, không "ta thấy", "rõ ràng", "Đáp án", "tổng thưởng", "tác nhân"; không câu hỏi tu từ (dấu "?" duy nhất nằm trong URL); đã bỏ một cấu trúc đối lập ("$2$, không phải $3$" → "$2<M=3$"); dấu phân cách thập phân trong dãy số đổi sang dấu chấm phẩy ở 03.20(a). Các câu "không phải" còn lại là phân biệt toán học cần thiết.
- `note_check.py`: 10 `exercise`, 10 `hint`, 10 `solution`; Bài tập 03.15–03.24 liên tục, không trùng (khoảng trống 1–14 là bài của ghi chú); không khối lạ, không lồng; 0 dấu `\(`, `\[`; mẫu "trang chiếu" chỉ khớp các dòng dẫn trang hợp lệ.
- `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html exercises` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 30 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn. 21 liên kết trong tệp đều trỏ tới chỉ số đã đối chiếu. Đã xem ảnh chụp (đầu trang, bảng của 03.20, lời giải 03.20 ở 390 px).
- `git diff --check` sạch; tệp mới không có khoảng trắng cuối dòng.

### Bổ sung theo quyết định chung của điều phối viên (2026-10-14): bài trùng trang chiếu

- Quyết định (áp dụng mọi bài): `exercises.md` là bộ bài tập chính thức, gồm các bài tập trong thân chương của ghi chú có trang "Bài tập: …" trên deck (giữ số hiệu, phát biểu lại tự chứa dữ kiện, dòng "Trùng trang chiếu" tới trang câu hỏi và trang lời giải, kết quả giống hệt deck) và các bài mới nối tiếp bộ đếm; không chép mục "Bài tập củng cố". Lý do: thống nhất cách làm giữa các bài (mục "Đánh số" ở trên ghi Bài 01, 04, 06, 07 đã chép, Bài 02, 05, 03 chưa) và theo `AGENTS.md` ("tệp bài tập chứa bộ bài giao chính thức", "bài nào giữ số hiệu và lời giải của ghi chú"). Mục "Đánh số và quan hệ với ghi chú" và "Trùng trang chiếu" ở trên được thay bằng mục này.
- Thêm vào tệp: Bài tập 03.1 (nhận biết, mạch 2), 03.2 (tính toán, 2), 03.3 (tính toán, 3), 03.4 (tính toán, 4), 03.5 (nhận biết, 4), 03.6 (chứng minh, 5), 03.7 (chứng minh, 5), 03.8 (vận dụng, 6), 03.13 (vận dụng, 7). Mức theo kế hoạch C; 03.5 không có trong kế hoạch C, xếp nhận biết. Bài 03.13 thuộc mục "Bài tập củng cố" của ghi chú nhưng được đưa vào theo chỉ định của điều phối viên, vì deck dùng nó làm bài tổng hợp có lời giải (`07-01`/`07-02`); dòng "Nguồn" ghi rõ. Bài 03.9 không có trang deck nên không chép.
- Cách chép: lấy nguyên khối `exercise`/`hint`/`solution` của ghi chú bằng script (`scratchpad/ex03/extract.py`, `build.py`), chỉ đổi: tiêu đề khối có tên bài; "**(a)**" thành "**Câu (a).**"; "Robot của Ví dụ 03.1" thành "Robot thu gom lon hai mức pin" kèm phản hồi cần dùng (03.1(a), 03.5); thêm lỗi thường gặp vào "Kiểm tra lại" (lấy từ ghi chú diễn giả của trang tương ứng hoặc từ ghi chú: Nhận xét 03.25, câu sau Định nghĩa 03.13). Kết quả không đổi so với ghi chú, và ghi chú trùng deck: 03.1 ($\tfrac12$, $\tfrac14$), 03.2 (bảng năm cặp, $r(\mathrm L,\mathrm{tim})=-\tfrac12$), 03.3 ($\tfrac34$, $2$, $[0,\tfrac32]$), 03.4 ($\tfrac98$), 03.6 ($v_H=2+\tfrac14v_H+\tfrac14v_L$), 03.8 ($(\tfrac{10}3,2)$), 03.13 ($\tfrac{29}{16}$, $\tfrac{30}{16}$); 03.5, 03.7 khớp lời giải trên trang và trong ghi chú diễn giả `05-10`.
- Liên kết "Trùng trang chiếu": 03.1 `#/2/7`, `#/2/8`; 03.2 `#/2/14`, `#/2/15`; 03.3 `#/3/6`, `#/3/7`; 03.4 và 03.5 `#/4/9`, `#/4/10` (ghi rõ câu nào của trang); 03.6 `#/5/12` (đề và lời giải cùng trang); 03.7 `#/5/11` (lời giải trong ghi chú diễn giả); 03.8 `#/6/13`, `#/6/14`; 03.13 `#/7/4`, `#/7/5`. Script đối chiếu nhãn liên kết với tiêu đề trang theo `Reveal.getIndices()`: 36 liên kết, 0 sai.
- Sửa kèm: đoạn mở viết lại (19 bài, danh sách theo mức, bài nào giữ số hiệu, bài nào chỉ ở ghi chú); bảng `Mạch | Mở phần | Bài tập` liệt kê bài của tệp và "chỉ trong ghi chú: 03.9, 03.10, 03.11, 03.12, 03.14"; Bài tập 03.15 đổi tên thành "Phản hồi đồng thời trong bảng hàm động lực" để không trùng tên với 03.2. Trong mỗi mức, các bài xếp theo mạch.
- Đề nghị sửa deck `07-03` cập nhật theo: mạch 2: 03.1, 03.2, 03.15, 03.22; 3: 03.3, 03.10, 03.18; 4: 03.4, 03.5, 03.16; 5: 03.6, 03.7, 03.11, 03.12, 03.17, 03.19; 6: 03.8, 03.9, 03.14, 03.20, 03.21, 03.23; 7: 03.13, 03.24; kèm liên kết viewer của `exercises.md`.
- Kiểm tra lại: `note_check.py` 19 `exercise`, 19 `hint`, 19 `solution`, không trùng số, khoảng trống 9–12, 14 đúng các bài chỉ ở ghi chú, không khối lạ hay lồng, 0 `\(`/`\[`. `check_note.py 03 … exercises` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 57 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn. `git diff --check` sạch. `no-ai-slop` (Edit) trên phần thêm: không "hãy" ngoài đề, không "ta thấy", "rõ ràng", "Đáp án"; câu lỗi thường gặp thêm vào đều nêu đối tượng và hậu quả cụ thể.

### Rà soát ba vai và sửa `exercises.md` (2026-10-14)

- Tác tử rà soát (chỉ đọc, không commit): TOAN (toán và thuật toán, `exrev-03-TOAN.md`), SV (góc nhìn sinh viên và trình duyệt, `exrev-03-SV.md`), PB (sư phạm, văn phong, `no-ai-slop` Detect, `exrev-03-PB.md`); cả ba là `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high`. Tổng: 0 chặn bàn giao, 0 nghiêm trọng; trung bình TOAN 2, SV 4, PB 5; nhẹ TOAN 8, SV 10, PB 11.
- Biên tập viên: cùng tác tử soạn (`general-purpose`, Claude Opus 5.5, `high`), `no-ai-slop` chế độ Edit, sửa theo quyết định của điều phối viên; không commit. Bản trước khi sửa lưu ở `scratchpad/ex03/exercises-before-rev.md`; script sửa `rev1.py`–`rev6.py`.

**Sửa quyết định chung về 03.13.** Điều phối viên rút lại quyết định tạm đưa Bài tập 03.13 vào tệp: `AGENTS.md` cấm lặp đề của mục "Bài tập củng cố" và có hiệu lực cao hơn. Bài 03.13 bị bỏ khỏi tệp. Bảng `Mạch | Mở phần | Bài tập`, hàng 7, ghi "chỉ trong ghi chú: 03.13" kèm liên kết tới trang `#/7/4` và tới ghi chú. Thay vào đó có bài mới 03.25 (vận dụng, mạch 7, theo gợi ý PB). Bài này cho xác suất cứu hộ $\rho$ và tính $q_\pi(\mathrm L,\mathrm{tim})=\tfrac{23}8-\tfrac{17}4\rho$, bằng $q_\pi(\mathrm L,\mathrm{cho})=\tfrac{15}8$ tại $\rho^*=\tfrac4{17}$. Câu (d) đánh giá chính sách "luôn Tìm ở $\mathrm L$" với $\rho=\tfrac1{10}$ và được $v=(\tfrac{59}{16},\tfrac{49}{16})$. Mọi số đều tính lại bằng `fractions`: $\rho=\tfrac12\Rightarrow\tfrac34$, $\rho=\tfrac14\Rightarrow\tfrac{29}{16}$, $\rho=\tfrac1{10}\Rightarrow\tfrac{49}{20}$; nếu dùng nhầm $v_\pi(\mathrm L)$ ở nhánh cứu hộ thì được $\rho^*=\tfrac15$. Mục "Bổ sung theo quyết định chung" ở trên được thay bởi mục này đối với 03.13.

| Mã | Mức | Vị trí | Xử lý | Trạng thái |
|---|---|---|---|---|
| TOAN-1 | trung bình | 03.24(e) | Cố định $\pi'$ (Tìm, Chờ, Sạc mỗi $\tfrac13$ tại $\mathrm L$); thêm giả thiết xác suất cạn pin luôn nhỏ hơn $1$; lịch sử thứ hai là "vừa từ $\mathrm V$ xuống $\mathrm L$" | đã sửa |
| TOAN-2 | trung bình | 03.18 Kiểm tra lại | Tách khẳng định cho $\gamma=\tfrac12$ (trong $[-6,6]$) và $\gamma=0{,}9$ (chứa $3{,}42$, trong $[-30,30]$) | đã sửa |
| TOAN-3 | nhẹ | 03.20 Kiểm tra lại | Lỗi "$\gamma=1$ thì vô nghiệm" viết lại, phân biệt ba hệ (03.20 vô số nghiệm, 03.23 vô nghiệm, hệ hai ẩn nghiệm duy nhất) | đã sửa |
| TOAN-4 | nhẹ | 03.20 Kiểm tra lại | "trong hai bước tới $\mathrm s_3$ với xác suất ít nhất $0{,}25$, nên xác suất chưa tới sau $2k$ bước không quá $0{,}75^k$" | đã sửa |
| TOAN-5 | nhẹ | 03.20(c) | "làm tròn tới ba chữ số thập phân" | đã sửa |
| TOAN-6 | nhẹ | 03.22(b) | Đổi thứ tự: vận tốc rồi khoảng của $x_{t+1}$ | đã sửa |
| TOAN-7 | nhẹ | 03.23(b) | Phần thưởng thuộc $\{0,1,2\}$, không âm, tổng có nghĩa trong $[0,+\infty]$ | đã sửa |
| TOAN-8 | nhẹ | 03.1(b) | "công thức xác suất toàn phần"; đề nghị sửa cùng chỗ trong ghi chú (dưới) | đã sửa trong tệp |
| TOAN-9 | nhẹ | 03.21(b) | "chuỗi Markov thuần nhất theo thời gian" (đề và lời giải) | đã sửa |
| TOAN-10 | nhẹ | 03.2 | Bỏ "Robot của Ví dụ 03.1 … Ví dụ 03.5" | đã sửa |
| SV-1 | trung bình | 03.7 Dữ kiện | Nêu lại đủ Ví dụ 03.4 (hai phòng luân phiên, thưởng $1$/$0$, phòng đầu chọn đều, trạng thái chỉ ghi mức pin) | đã sửa |
| SV-2 | trung bình | 03.7 Yêu cầu, Lời giải | Thêm ba dòng tóm tắt chuỗi Bổ đề 03.20(b) → Mệnh đề 03.22, 03.23 → Hệ quả 03.24; tách câu bốn tham chiếu trong lời giải (a) | đã sửa |
| SV-3 | trung bình | công thức tràn ở 390 px | Tách `aligned` một quan hệ mỗi dòng, bỏ mọi `\text{…}` chú thích trong công thức (chuyển ra câu sau): 03.1, 03.4, 03.6, 03.8, 03.16, 03.18, 03.19, 03.20, 03.21, 03.22, 03.23, 03.24, 03.25. Đo lại: 1600 px 0 khối tràn; 390 px còn 6 công thức rộng 273–290 px trong khung 271 px (một quan hệ không tách được) và 2 bảng (03.2, 03.24) cuộn trong khung riêng | đã sửa (còn 8 khối cuộn nhẹ, chấp nhận) |
| SV-4 | trung bình | 03.18 Kiểm tra lại | Như TOAN-2 | đã sửa |
| SV-5 | nhẹ | Hướng dẫn | Định nghĩa $H_t$ (nghiêng, khác $\mathrm H$ đứng) | đã sửa |
| SV-6 | nhẹ | 03.6, 03.8 | Thống nhất $v_{\mathrm H}$, $v_{\mathrm L}$ (kết quả không đổi) | đã sửa |
| SV-7 | nhẹ | 03.3(c) | Định nghĩa $M=\max\lvert r\rvert=3$ | đã sửa |
| SV-8 | nhẹ | 03.23(c) | Mở câu bằng "Đặt $m=\dots$" | đã sửa |
| SV-9 | nhẹ | 03.6 | Nêu lại (4.5) trong Dữ kiện | đã sửa |
| SV-10 | nhẹ | 03.17 mức | Giữ nhận biết; đề cho sẵn (4.6), Mức độ ghi lý do | đã sửa |
| SV-11 | nhẹ | 03.8 vị trí | Giữ vận dụng; Mức độ ghi lý do (đánh giá và so sánh chính sách mới; xếp theo mạch) | đã sửa |
| SV-12 | nhẹ | 03.22 Kiểm tra lại | "bán kính $0{,}004$ m của mỗi khoảng" | đã sửa |
| SV-13 | nhẹ | 03.24 Dữ kiện | Viết lại gạch $\mathrm L$ thành các câu ngắn | đã sửa |
| SV-14 | nhẹ | 03.21(a) ở 1600 px | Bỏ chú thích trong công thức | đã sửa |
| PB-1 | trung bình | 03.13 | Bỏ khỏi tệp, thêm 03.25 (quyết định trên) | đã xử lý |
| PB-2 | trung bình | dòng Nguồn 03.15–03.18, 03.22 | Bỏ "bản ghi chú trước đợt sửa 2026-10-12" và mã "A6"; thay bằng nguồn sinh viên mở được (S&B, ghi chú, phiếu, notebook, mã nguồn Gymnasium). Xuất xứ giữ trong bảng "Danh sách bài" của mục Giai đoạn III | đã sửa |
| PB-3 | trung bình | 03.7 | Như SV-1 | đã sửa |
| PB-4 | trung bình | mục tiêu 2 | 03.20(e): lượt $\mathrm s_1\to\mathrm s_1\to\mathrm s_2\to\mathrm s_3$, thưởng $1,1,-1$, $G_2=-1$, $G_1=0{,}1$, $G_0=1{,}09$ (kiểm trực tiếp $1+0{,}9-0{,}81$), xác suất $0{,}125$, so với $v_1\approx0{,}874$; Mức độ 03.20 thêm mục tiêu 2 | đã sửa |
| PB-5 | trung bình | 03.21 tiêu đề | "Quá trình phần thưởng Markov cảm sinh bởi một chính sách cố định" | đã sửa |
| PB-6 | nhẹ | 03.13 Kiểm tra lại | Không còn áp dụng (03.13 bỏ khỏi tệp) | không áp dụng |
| PB-7 | nhẹ | Hướng dẫn | "hệ số chiết khấu (discount factor) $\gamma$"; tên tiếng Anh lần đầu: MDP, tính Markov, hàm động lực, chính sách, hàm giá trị, nhiệm vụ tiếp diễn | đã sửa |
| PB-8 | nhẹ | MDP lần đầu | Viết đầy đủ ở Hướng dẫn; 03.21 dùng "MDP" | đã sửa |
| PB-9 | nhẹ | 03.22 Nguồn | Thêm `CartPoleEnv.step` của Gymnasium (tham số mặc định) và S&B ví dụ 3.4, tr. 56; thêm vào Tài liệu tham khảo | đã sửa |
| PB-10 | nhẹ | lặp ý "hành động không được chọn" | Giải một lần ở 03.17(b); 03.21(d) và 03.25(a) dẫn "cùng lập luận như lời giải Bài tập 03.17(b)" | đã sửa |
| PB-11 | nhẹ | 03.3 và 03.18 | Mức độ 03.18 ghi "(a), (b) luyện lại dạng của Bài tập 03.3 trên một dãy khác; (c), (d) mở rộng" | đã sửa |
| PB-12 | nhẹ | mức 03.1, thứ tự mức vận dụng | Giữ theo kế hoạch C; lý do thứ tự ghi ở Mức độ 03.8 | giữ, có lý do |
| PB-13 | nhẹ | Hướng dẫn lộ kết quả 03.19 | Bỏ ba giá trị $q_\pi(\mathrm L,\cdot)$ khỏi Hướng dẫn (03.16 vẫn cho làm dữ kiện) | đã sửa |
| PB-14 | nhẹ | bảng hàng 7 | "03.24 (câu (a), (b) làm được sau mạch 2)" | đã sửa |
| PB-15 | nhẹ | tài liệu làm chủ ngữ | 03.16, 03.17, 03.23 và Hướng dẫn: "(ghi chú, Ví dụ …)", "Theo ghi chú …" | đã sửa |
| PB-16 | nhẹ | lỗi thường gặp không kèm kết quả sai | Mọi "Kiểm tra lại" nêu kết quả sai của từng lỗi, ví dụ 03.4 ($\tfrac9{16}$, $\tfrac78$), 03.6 (phương trình $\gamma=1$; $\tfrac32+\tfrac38v_{\mathrm H}+\tfrac18v_{\mathrm L}$), 03.24 (Sạc về $\mathrm H$ cho $(\tfrac{49}{13};\tfrac{43}{13};\tfrac{25}{13})$), 03.20(e) (bắt đầu từ $G_2=0$ cho $1{,}9$) | đã sửa |

Số liệu mới đã tính lại: 03.3 ($[-\tfrac{21}4,\tfrac{27}4]$ khi quên $\gamma^3$), 03.18 ($[-\tfrac92,\tfrac{15}2]$; $\tfrac54$ khi trọng số lệch), 03.4 ($\tfrac9{16}$; $\tfrac78$), 03.6 ($\tfrac32+\tfrac38v_{\mathrm H}+\tfrac18v_{\mathrm L}$), 03.20(e), 03.24 ($\tfrac{49}{13}$, $\tfrac{43}{13}$, $\tfrac{25}{13}$ từ lần tìm tham số trước), 03.25 (như trên).

Cảnh báo KaTeX về ký tự tiếng Việt trong chế độ toán (chữ Việt trong `\text{…}`): chấp nhận theo điều phối viên; sau đợt sửa, tệp không còn `\text`.

Đề nghị sửa ghi chú (bổ sung): Bài tập 03.1(b) trong ghi chú đổi "Theo kỳ vọng toàn phần theo vị trí" thành "Theo công thức xác suất toàn phần theo vị trí", để hai bản giữ trùng nhau (TOAN-8). Đề nghị sửa deck `07-03` (cập nhật): mạch 7 ghi 03.13 (ghi chú), 03.24, 03.25.

Kiểm tra sau sửa: `note_check.py` 19 `exercise`/`hint`/`solution`, số hiệu 03.1–03.8, 03.15–03.25 không trùng (khoảng trống 9–14 là bài chỉ ở ghi chú), không khối lạ, 0 `\(`/`\[`; `check_note.py 03 … exercises` (cổng 8766) ở 1600×900 và 390×844: 0 lỗi KaTeX, 57 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn trang; 36 liên kết tới deck khớp tiêu đề trang (0 sai), 2 liên kết viewer ghi chú; `git diff --check` sạch, 0 khoảng trắng cuối dòng. Đã xem ảnh chụp lời giải 03.25 và đề 03.7 ở 1600 px, đề 03.25 ở 390 px. `no-ai-slop` (Edit) trên mọi câu thêm hoặc sửa: không "hãy" ngoài đề, không "ta thấy", "rõ ràng", "Đáp án"; tài liệu không làm chủ ngữ; các cấu trúc "thay vì" còn lại là phân biệt toán học trong danh sách lỗi.

### Quyết định của điều phối viên (2026-10-14, giai đoạn III, bài tập)

- Kiểm độc lập: `note_check.py` sạch (19 bài); viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 57 khối, 0 lỗi console, không tải ngoài; tính lại 03.25 ($\tfrac34$, $\tfrac{29}{16}$, $\rho^*=\tfrac4{17}$) và 03.20(e) ($-1$; 0,1; 1,09) đúng; `git diff --check` sạch. Ba vai rà soát chỉ đọc (Opus 5.5 high): 0 chặn, 0 nghiêm trọng; mọi mục trung bình đã sửa. Quyết định về 03.13: không chép bài "Bài tập củng cố" vào tệp (AGENTS.md), bảng dẫn tới ghi chú và trang deck.
- Quyết định: **chấp nhận**; commit `feat(materials-03)`. Trang 07-03 của deck và nhóm "Bài tập" trên `index.html` cập nhật ở đợt sau; đề nghị sửa ghi chú (03.1(b) "công thức xác suất toàn phần") để đợt đồng bộ chéo.

## Đợt sửa 2026-10-14 — Đồng bộ trang bài tập về nhà

### Tác tử và phạm vi

- Vai: biên tập deck (viết tệp), theo `brief_deck_homework_sync.md` của điều phối viên. Loại `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high` (theo brief; điều phối viên xác nhận bằng lệnh gọi tác tử). `no-ai-slop` chế độ Edit. Không commit, không push.
- Tệp sửa: deck (trang `L03R-07-03`; ghi chú diễn giả `L03R-01-01c`), `storyboard.md` (hàng `07-03` của bảng trang, hàng `07-03` của bảng ngoại lệ), `outline.md` (đoạn sau danh sách mục tiêu, đoạn sau bảng mục 9), mục này. Không sửa ghi chú, `exercises.md`, CSS, `index.html`, SVG. Bản deck trước khi sửa: `scratchpad/lecture-03.before-hwsync.html`; script `scratchpad/hw03/edit.py`.
- Đầu vào: `exercises.md` đã commit (bảng `Mạch | Mở phần | Bài tập`, dòng "Mức độ" của từng bài), các mục "Đề nghị sửa deck" của Giai đoạn III ở trên.

### Đề nghị và trạng thái

| Đề nghị | Nguồn | Xử lý | Trạng thái |
|---|---|---|---|
| `07-03`: bảng `Mạch \| Bài tập` theo số hiệu của `exercises.md` | Giai đoạn III, "Đề nghị sửa deck" và các bản cập nhật | Bảng ba cột `Mạch \| Bài tập \| Chỉ trong ghi chú`, sáu hàng (mạch 2–7), chép đúng bảng mạch của tệp: 2: 03.1, 03.2, 03.15, 03.22; 3: 03.3, 03.18 (ghi chú 03.10); 4: 03.4, 03.5, 03.16; 5: 03.6, 03.7, 03.17, 03.19 (ghi chú 03.11, 03.12); 6: 03.8, 03.20, 03.21, 03.23 (ghi chú 03.9, 03.14); 7: 03.24, 03.25 (ghi chú 03.13). Đề nghị cũ xếp 03.13 vào cột bài tập; theo quyết định 03.13 không có trong tệp nên nằm ở cột "Chỉ trong ghi chú" | đã sửa |
| `07-03`: thay "Tệp bài tập: chưa có" bằng liên kết viewer | như trên | "Ghi chú bài giảng · Bài tập", liên kết thứ hai `material-viewer.html?doc=materials/lec-03/exercises.md&deck=lecture-03-qua-trinh-quyet-dinh-markov.html` | đã sửa |
| Ghi chú diễn giả `07-03` | như trên | Viết lại câu đầu: tệp có mười chín bài ở ba mức, 03.1–03.8 trùng trang "Bài tập" và cho cùng kết quả, 03.15–03.25 chỉ có trong tệp; câu (a), (b) của 03.24 làm được sau mạch 2; 03.9–03.14 chỉ trong ghi chú, 03.13 là bài tổng hợp đã giải ở mạch 7, lý do xếp 03.12 ở mạch 5 giữ nguyên. Dòng Nguồn thêm tệp bài tập và Bài tập tuần 3 (2025–2026), bài 1 (nguồn của 03.16). 124 âm tiết | đã sửa |
| Ghi chú diễn giả `01-01c`: số hiệu theo mục tiêu | như trên | Theo dòng "Mức độ" của tệp: mục tiêu 1: 03.1, 03.2, 03.15, 03.22, 03.24; 2: 03.3, 03.18, 03.20, 03.23 (03.10, 03.12); 3: 03.4, 03.5, 03.16, 03.17; 4: 03.6, 03.7, 03.17, 03.19, 03.24, 03.25 (03.11); 5: 03.8, 03.20, 03.21, 03.23, 03.24, 03.25 (03.9, 03.13, 03.14); số trong ngoặc là bài chỉ trong ghi chú. Bảng độ phủ của Giai đoạn III lập trước khi thêm 03.1–03.8 và 03.25 nên không dùng. 104 âm tiết; dòng Nguồn thêm dòng "Mức độ" của tệp | đã sửa |
| Đồng bộ chéo đã hoãn ($P^\pi\to P_\pi$, $v_H\to v_{\mathrm H}$, ký hiệu $\delta$) | mục "Hoãn" của đợt sửa ghi chú | Không thuộc "Đề nghị sửa deck"; đổi ký hiệu kéo theo ghi chú và tệp bài tập, ngoài phạm vi tệp của đợt này | không làm (ngoài phạm vi) |
| Ghi chú 03.1(b) "công thức xác suất toàn phần" (TOAN-8) | Rà soát ba vai bài tập | Sửa ghi chú, không phải deck; mặt trang và ghi chú diễn giả của deck không có cụm "kỳ vọng toàn phần theo vị trí" | không áp dụng cho deck |

### Mật độ

`density.py`: `07-03` 62 → 76 âm tiết, 10 dòng, dòng dài nhất 16 (trần 80 của trang kết luận); 33 trong 76 là số hiệu bài trong bảng, không tính chúng thì còn 43. Ngoại lệ 10 dòng giữ như cũ, cập nhật số đo trong `storyboard.md`. `01-01c` không đổi mặt trang (66).

### Tự kiểm `no-ai-slop` (Edit) và kết quả kiểm tra

- Phạm vi: mặt trang và hai ghi chú diễn giả `07-03`, ghi chú diễn giả `01-01c`, hai đoạn thêm của `outline.md`. Đối chiếu `eval.md`: không số liệu hay nguồn thiếu căn cứ (mọi số hiệu đối chiếu bảng mạch và dòng "Mức độ" của `exercises.md`); không câu hỏi, không "hãy", "ta thấy", "rõ ràng", "Đáp án"; ghi chú diễn giả không mở bằng "Trang này", không mô tả quy trình; tài liệu không làm chủ ngữ trong câu giảng giải.
- `deck_check.py` (cổng 8799) ở 1600×900 và 390×844: 72 trang, 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, 0 tải hỏng, không cuộn ngang; `07-03` không tràn khung. Danh sách "tràn" và "chữ nhỏ" của script gồm các trang khác không bị sửa (cảnh báo heuristic đã có trước, so với `dk03.json`); `07-03` bị đánh dấu chữ nhỏ ở 1600 như mọi trang 1600 khác, không ở 390. Đã xem ảnh `scratchpad/hw03/shots/L03R-07-03-1600.png`, `L03R-07-03-390.png`: bảng sáu hàng và ba dòng dưới vừa khung, không chồng chân trang.
- Liên kết: `scratchpad/hw03/link_check.py` mở deck ở cổng 8766, nhảy tới `07-03`, bấm "Bài tập": viewer tải `exercises.md` (tiêu đề "Bài tập Bài 03 — Quá trình quyết định Markov"), 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang ở 1600 và 390; lỗi console duy nhất là CSP chặn đoạn script nội tuyến do `reloadserver` chèn vào trang viewer (tệp `material-viewer.html` không có script nội tuyến). `check_note.py 03 … exercises`: 0 lỗi KaTeX, 57 khối, 0 lỗi console, 0 yêu cầu ngoài, không tràn. Đã xem `scratchpad/hw03/shots/viewer-ex-1600.png`.
- `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ trang bài tập về nhà)

- Tác tử biên tập deck (general-purpose, claude-opus-5-5, high). Kiểm độc lập: trang L03R-07-03 76 âm tiết (trần 80 của trang tổng kết, ngoại lệ ghi storyboard); Playwright 1600×900 và 390×844 toàn deck: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang; ảnh trang xem trực tiếp; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-03)`.

## Đợt sửa 2026-10-14 — Đồng bộ chéo ghi chú

### Tác tử và phạm vi

- Vai: biên tập ghi chú (sửa nhỏ, viết tệp), theo `brief_note_crosssync.md` của điều phối viên. Loại `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high` (theo brief; điều phối viên xác nhận bằng lệnh gọi tác tử). `no-ai-slop` chế độ Edit. Không commit, không push.
- Tệp sửa: `materials/lec-03/lecture-note.md` và mục này. Không sửa deck, `exercises.md`, `outline.md`, `storyboard.md`, SVG, CSS. Bản trước khi sửa: `scratchpad/cs03/lecture-note.before.md`; script `scratchpad/cs03/sub.py`, `ins.py`.
- Đầu vào: `planning/quyet-dinh-chuan-2026-10-12.md` (mục 1, 2); mục "Hoãn" của "Đợt sửa 2026-10-14 — Sửa ghi chú sau giai đoạn II"; mục "Đề nghị sửa ghi chú" và "Đề nghị sửa ghi chú (bổ sung)" của Giai đoạn III; mục "Đồng bộ trang bài tập về nhà"; `exercises.md` đã commit (dòng "Mức độ", "Nguồn", tài liệu tham khảo).

### Đề nghị và trạng thái

Số dòng là của tệp sau sửa.

| Đề nghị | Nguồn | Xử lý | Trạng thái | Dòng mới |
|---|---|---|---|---|
| $P^\pi$, $r^\pi$ → $P_\pi$, $r_\pi$ | quyết định chung mục 1; mục "Hoãn" | Toàn ghi chú: 82 chỗ $P^\pi$, 44 chỗ $r^\pi$. Phần tử ma trận $P^\pi_{ss'}$, $P^\pi_{ij}$, $P^\pi_{\mathrm A\mathrm A'}$ viết thành $(P_\pi)_{ss'}$, $(P_\pi)_{ij}$, $(P_\pi)_{\mathrm A\mathrm A'}$ (11 chỗ) để hai chỉ số dưới không chồng nhau; lũy thừa giữ dạng $(P_\pi)^k$. Bảng ký hiệu, Định nghĩa 03.26, Mệnh đề 03.27, Định lý 03.28, Thuật toán 03.29, Ví dụ 03.14–03.17, Tình huống 03.1, Tóm tắt, Bài tập 03.9, 03.13, 03.14 và chuỗi `alt` của hình cấu trúc chương ("(I − γP_π) v = r_π"). Dòng tương ứng của giáo trình *Học máy thống kê* ($V^\pi$ ứng với $v_\pi$, dòng 60 và 1780) giữ nguyên vì đó là ký hiệu của giáo trình | đã sửa | 11, 50, 87, 1294–1301, 1331–1337, 1375–1377, 1438–1456, 1538 và các dòng khác |
| $v_H$, $v_L$ → $v_{\mathrm H}$, $v_{\mathrm L}$ | quyết định chung mục 2; TOAN 11 (giai đoạn II) | 28 + 30 chỗ, trong Bài tập 03.6, 03.7, Ví dụ 03.14–03.16, tiểu mục 5.1, 5.3; câu định nghĩa tại chỗ "Viết $v_{\mathrm H}=v_\pi(\mathrm H)$" (dòng 1164, 1218) đổi theo | đã sửa | 1164–1200, 1218–1270 và các dòng khác |
| Ký hiệu dung sai $\delta$ của Thuật toán 03.29 | mục "Hoãn"; RL nhẹ (giai đoạn II) | Đổi thành $\eta$ (5 chỗ, dòng 1449–1456; không còn $\delta$ nào trong ghi chú). Không dùng $\theta$: Tình huống 03.2 (dòng 1560–1562) và Bài tập 03.22 của `exercises.md` dùng $\theta$, $\dot\theta$ cho góc cột CartPole, theo notebook Bài 04 và Gymnasium, nên $\theta$ sẽ mang hai nghĩa trong cùng chương. Dung sai ở đây là dung sai làm tròn của một thuật toán trực tiếp, không phải ngưỡng dừng của phép lặp, nên quy ước "$\theta$ cho ngưỡng dừng" của quyết định chung mục 2 không ràng buộc; notebook CartPole của Bài 04 cũng viết $\eta$ cho ngưỡng dừng (ghi chú Bài 04, đoạn sau bảng ký hiệu). $\eta$ không xuất hiện ở ghi chú, bài tập hay deck Bài 03. Phương án khác (dung sai $\theta$, góc cột đổi sang $\phi$ như ghi chú Bài 04) kéo theo sửa Tình huống 03.2 và Bài tập 03.22; chờ điều phối viên nếu muốn chọn phương án đó | đã sửa ($\eta$) | 1449, 1451, 1453, 1456 |
| Bài tập 03.1(b): "Theo kỳ vọng toàn phần theo vị trí" → "Theo công thức xác suất toàn phần theo vị trí" | TOAN-8 (rà soát bài tập) | Sửa đúng câu; hai bản ghi chú và `exercises.md` giờ trùng chữ | đã sửa | 231 |
| Câu mở "Bài tập củng cố" dẫn `exercises.md` | Giai đoạn III, "Đề nghị sửa ghi chú"; brief đợt này | Theo mẫu đã duyệt của ghi chú Bài 02: năm bài 03.10–03.14 dưới đây là bài tập của ghi chú; bộ chính thức nằm trong tệp bài tập (liên kết viewer), mười chín bài đánh số chung: 03.1–03.8 phát biểu lại với đủ dữ kiện và cùng kết quả, mười một bài 03.15–03.25 chỉ ở tệp, 03.9–03.14 chỉ ở ghi chú. Bản đề nghị cũ ghi "03.15–03.24"; tệp đã commit có 03.25 nên dùng 03.15–03.25 | đã sửa | 1640 |
| Mục tiêu học tập dẫn `exercises.md` | brief đợt này | Một đoạn sau danh sách mục tiêu: liên kết viewer và phân bổ mười một bài mới theo mục tiêu (1: 03.15, 03.22, 03.24; 2: 03.18, 03.20, 03.23; 3: 03.16, 03.17; 4: 03.17, 03.19, 03.24, 03.25; 5: 03.20, 03.21, 03.23–03.25). Phân bổ lấy từ dòng "Mức độ" của `exercises.md` và khớp ghi chú diễn giả `01-01c` của deck đã commit. Năm dòng mục tiêu giữ nguyên danh sách bài của ghi chú | đã sửa | 13 |
| Hướng dẫn đọc thêm: dòng Bài tập tuần 2 và Bài tập tuần 3 | Giai đoạn III, "Đề nghị sửa ghi chú" | Bài tập tuần 2: bài 4 → Bài tập 03.21, bài 7, 8 → 03.7, 03.19 (theo dòng "Nguồn" và tài liệu tham khảo của `exercises.md`), bài 3 → 03.20, bài 10 → 03.24. Thêm dòng Bài tập tuần 3 (Tạ Việt Cường, 8/5/2026), bài 1 → 03.16; thêm dòng "Bài tập Bài 03" với liên kết viewer | đã sửa | 1774–1776 |
| Đồng bộ chéo phía `exercises.md` ($v_{\mathrm H}$; $P^\pi$ khi ghi chú đổi) | Giai đoạn III, "Đề nghị sửa ghi chú", gạch 3 | Ghi chú đã đổi; phần của `exercises.md` chuyển thành "Đề nghị sửa bài tập" dưới đây | chuyển |

Số hiệu kết quả, ví dụ, bài tập, tình huống và `note-topic-id` không đổi. Không có đề nghị nào khác còn mở cho ghi chú: các mục của "Đề nghị sửa ghi chú (sau giai đoạn II)", "(bổ sung)" và "Lệch tạm thời deck–ghi chú" đã làm ở đợt sửa ghi chú sau giai đoạn II; mục "Đồng bộ trang bài tập về nhà" không có đề nghị cho ghi chú ngoài 03.1(b).

### Đề nghị sửa deck

Deck `lecture-03-qua-trinh-quyet-dinh-markov.html` (đã commit) còn ký hiệu cũ. Đếm bằng script trên `data-slide-id`; "mặt" là mặt trang, "ghi chú" là ghi chú diễn giả. Phần tử ma trận `P^\pi_{…}` (5 chỗ trong deck) viết thành `(P_\pi)_{…}` như ghi chú.

| Trang | $P^\pi$ → $P_\pi$ | $r^\pi$ → $r_\pi$ | $v_H$, $v_L$ → $v_{\mathrm H}$, $v_{\mathrm L}$ | $\delta$ → $\eta$ |
|---|---|---|---|---|
| `L03R-01-01c` | mặt 1 | mặt 1 | — | — |
| `L03R-01-02b` | mặt 1 | — | — | — |
| `L03R-05-10b` | — | — | mặt 6 + 4, ghi chú 1 + 1 | — |
| `L03R-06-02` | — | — | mặt 7 + 6, ghi chú 1 + 2 | — |
| `L03R-06-03` | — | — | mặt 3 + 7, ghi chú 1 + 1 | — |
| `L03R-06-06` | mặt 3, ghi chú 3 | mặt 2, ghi chú 1 | — | — |
| `L03R-06-07` | mặt 3, ghi chú 2 | mặt 3 | mặt 1 + 1, ghi chú 2 + 1 | — |
| `L03R-06-07b` | mặt 5, ghi chú 4 | mặt 2, ghi chú 1 | — | — |
| `L03R-06-07c` | ghi chú 3 | ghi chú 2 | — | mặt 1, ghi chú 1 |
| `L03R-06-07d` | mặt 3, ghi chú 2 | mặt 4, ghi chú 1 | — | mặt 3 |
| `L03R-06-07e` | — | ghi chú 1 | — | — |
| `L03R-06-08` | mặt 2 | mặt 2 | ghi chú 0 + 1 | — |
| `L03R-06-08b` | mặt 1 | mặt 1 | mặt 2 + 3 | — |
| `L03R-07-01` | ghi chú 2 | ghi chú 2 | — | — |
| `L03R-07-01b` | mặt 1 | mặt 1 | — | — |
| `L03R-07-02` | mặt 1, ghi chú 1 | mặt 1, ghi chú 1 | — | — |
| `L03R-07-02b` | mặt 1 | — | mặt 2 + 1 | — |
| `L03R-07-04` | — | ghi chú 1 | — | — |

- SVG: `img/lec-03/chapter-structure.svg` (chỉ ghi chú dùng, deck không tham chiếu) còn nhãn chỉ số trên `P<tspan baseline-shift="super">π</tspan>` và `r<tspan baseline-shift="super">π</tspan>` (dòng 28) và "(I − γP^π) v = r^π" trong `<desc>` (dòng 3); đề nghị đổi sang chỉ số dưới (`baseline-shift="sub"`) và "P_π", "r_π" để khớp `alt` đã sửa. Không SVG nào deck dùng mang $P^\pi$, $v_H$ hay $\delta$.
- Tệp planning: `outline.md` (6 dòng) và `storyboard.md` (5 dòng) còn $P^\pi$, $r^\pi$, $v_H$ hoặc $\delta$; đồng bộ cùng lượt sửa deck.

### Đề nghị sửa bài tập

`materials/lec-03/exercises.md` (đã commit):

- "Hướng dẫn và ký hiệu" (dòng 33): bỏ vế "ghi chú viết $v_H$, $v_L$" (ghi chú nay viết $v_{\mathrm H}$, $v_{\mathrm L}$); đoạn ký hiệu đổi 1 chỗ $P^\pi$, 1 chỗ $r^\pi$.
- $P^\pi$ → $P_\pi$, $r^\pi$ → $r_\pi$ (8 chỗ phần tử `P^\pi_{…}` viết `(P_\pi)_{…}`): Bài tập 03.8 (3 + 3), 03.17 (2 + 2), 03.20 (1 + 1), 03.21 (17 + 7), 03.23 (17 + 7), 03.24 (5 + 3), 03.25 (1 + 1).
- Bài tập 03.22 dùng $\theta$ cho góc cột (11 chỗ): giữ nguyên nếu điều phối viên chấp nhận $\eta$ cho dung sai; chỉ đổi sang $\phi$ nếu chọn phương án dung sai $\theta$.

### Tự kiểm `no-ai-slop` (Edit) và kết quả kiểm tra

- Phạm vi: ba đoạn thêm hoặc viết lại (dòng 13, 1640, 1774–1776), câu sửa ở dòng 231 và dòng "Tham số" của Thuật toán 03.29. Đối chiếu `eval.md`: không số liệu hay nguồn không có căn cứ (số hiệu bài, mức và mục tiêu đối chiếu dòng "Mức độ", "Nguồn" và mục tài liệu tham khảo của `exercises.md`); không câu hỏi, không "hãy", "ta thấy", "rõ ràng", "Đáp án"; tài liệu không làm chủ ngữ của câu giảng giải; câu theo mẫu đã duyệt của ghi chú Bài 02.
- `note_check.py`: 31 môi trường bộ đếm chung, 17 ví dụ, 14 bài tập, liên tục, không trùng; 104 khối; 0 dấu `\(`, `\[`. Số từ `wc -w` 23 759 → 24 026 (+267: ba đoạn dẫn tệp bài tập và một token thêm cho mỗi `v_{\mathrm H}`, `v_{\mathrm L}`).
- `check_note.py 03 lecture-03-qua-trinh-quyet-dinh-markov.html` (cổng 8766, server cwd `/data/tqlong/rl-plan`): 1600×900 và 390×844 đều 0 lỗi KaTeX, 104 khối, 0 lỗi console, 0 yêu cầu ra ngoài, không tràn (`scrollWidth` 482 ở 390 px như các đợt trước). Đã xem ảnh chụp 1600 px của mục tiêu học tập và Thuật toán 03.29 ($P_\pi$, $r_\pi$, $(P_\pi)_{ss'}$, $\eta$ hiển thị đúng).
- `git diff --check` sạch trên `materials/lec-03/`, `planning/lec-03/`.

### Quyết định của điều phối viên (2026-10-14, đồng bộ chéo ghi chú)

- Kiểm độc lập: `note_check.py` sạch; viewer 1600×900 và 390×844: 0 lỗi KaTeX, 0 lỗi console; không còn $P^\pi$, $r^\pi$, $v_H$, $v_L$; `git diff --check` sạch. Chấp thuận dùng $\eta$ cho dung sai của Thuật toán 03.29 (tránh trùng $\theta$ là góc cột CartPole trong Tình huống 03.2 và Bài tập 03.22). Quyết định: **chấp nhận**; commit `fix(materials-03)`. Deck 03, `exercises.md`, `chapter-structure.svg`, outline và storyboard đổi ký hiệu theo ở lượt khép đợt.

## Đợt sửa 2026-10-14 — Khép đợt: ký hiệu P_π, r_π, v_H, η

### Tác tử và phạm vi

- Vai: biên tập Bài 03 (viết tệp), theo brief của điều phối viên. Loại `general-purpose`, Claude Opus 5.5 (`claude-opus-5-5`), mức `high` (theo brief; điều phối viên xác nhận bằng lệnh gọi tác tử). `no-ai-slop` chế độ Edit: chỉ đổi ký hiệu và bỏ một vế câu, không viết câu mới. Không commit, không push.
- Tệp sửa: deck `lecture-03-qua-trinh-quyet-dinh-markov.html`, `materials/lec-03/exercises.md`, `img/lec-03/chapter-structure.svg`, `planning/lec-03/outline.md`, `storyboard.md` và mục này. Không sửa `lecture-note.md` (đã commit với ký hiệu mới), CSS hay tệp bài khác. Bản trước khi sửa và script thay thế: `scratchpad/kd03/`.
- Đầu vào: mục "Đề nghị sửa deck" và "Đề nghị sửa bài tập" của "Đợt sửa 2026-10-14 — Đồng bộ chéo ghi chú"; quyết định của điều phối viên chấp thuận $\eta$ cho dung sai.

### Thay đổi

Quy tắc thay theo thứ tự: `P^\pi_{…}` → `(P_\pi)_{…}`; `(P^\pi)^k` → `(P_\pi)^k`; `P^\pi` → `P_\pi`; `r^\pi` → `r_\pi`; `v_H`, `v_L` → `v_{\mathrm H}`, `v_{\mathrm L}`; trong deck và outline thêm `\delta` → `\eta`.

| Tệp | Số chỗ | Ghi chú |
|---|---|---|
| Deck | 125 chỗ trên 47 dòng, đúng 18 trang của bảng đề nghị: $P_\pi$ 39 (6 phần tử ma trận viết $(P_\pi)_{…}$, 2 lũy thừa $(P_\pi)^k$), $r_\pi$ 27, $v_{\mathrm H}$ 26, $v_{\mathrm L}$ 28, $\eta$ 5 (`06-07c` mặt 1, ghi chú 1; `06-07d` mặt 3) | Số chỗ từng trang, phần mặt và ghi chú, khớp bảng đề nghị. Bảng đề nghị ghi 5 phần tử ma trận; đếm lại được 6 vì ghi chú `06-06` có hai phần tử $(P_\pi)_{\mathrm L\mathrm H}$, $(P_\pi)_{\mathrm L\mathrm L}$ trên cùng dòng |
| `exercises.md` | 72 chỗ trên 38 dòng: $P_\pi$ 47 (9 phần tử ma trận, 4 lũy thừa), $r_\pi$ 25; dòng 33 bỏ vế "; ghi chú viết $v_H$, $v_L$" | Đề nghị ghi 8 phần tử ma trận; đếm lại được 9 trên 8 dòng (Bài tập 03.21 có $(P_\pi)_{ss'}$ hai lần trên dòng 612). Bài tập 03.22 giữ $\theta$, $\dot\theta$ cho góc cột |
| `chapter-structure.svg` | 2 dòng | Dòng 28: hai `tspan` chỉ số trên đổi thành `baseline-shift="sub"`; `<desc>`: "(I − γP_π) v = r_π", khớp `alt` của ghi chú |
| `outline.md` | 6 dòng | Mục tiêu 5, đối tượng và ký hiệu chung, chính sách chia đều, ba dòng bảng thuật ngữ ($v_{\mathrm H}$, $v_{\mathrm L}$; $P_\pi$, $r_\pi$; $\eta$, $\rho$) |
| `storyboard.md` | 5 dòng | Hàng K7, K9, K10 của bảng cụm; mục `07-01`, `07-02b` |

Không đổi chữ, số liệu, thứ tự hay mã trang nào khác.

### Kết quả kiểm tra

- `grep` sáu tệp (deck, `exercises.md`, SVG, outline, storyboard; review-log chỉ còn ký hiệu cũ trong các mục lịch sử): không còn `P^\pi`, `r^\pi`, `v_H`, `v_L`, `\delta`, "P^π", "r^π" hay `tspan` chỉ số trên cho $\pi$; không có chỉ số dưới chồng `P_\pi_`, `r_\pi_`.
- `density.py`: kết quả trước và sau trùng từng dòng trên cả 72 trang (thay đổi chỉ nằm trong KaTeX). Các trang vượt ngưỡng của script giữ nguyên như trước đợt này.
- `deck_check.py` (cổng 8799, server cwd `/data/tqlong/rl-plan`), 1600×900 và 390×844: 72 trang, 0 lỗi console, 0 yêu cầu ra ngoài, 0 yêu cầu lỗi, 0 `.katex-error`, không cuộn ngang, 6 trang tiêu đề mạch. Cờ tràn khung của script là báo giả do MathML ẩn (như các đợt trước); đo lại 18 trang đổi, bỏ qua `.katex-mathml` và ghi chú diễn giả: tràn 0 px ở cả hai cỡ; cỡ chữ thân nhỏ nhất 0,80em, trừ bảng `07-01b` 0,752em và dòng "Nguồn:" của `07-02b` 0,656em, cả hai như trước. Đã xem ảnh `06-07d` (1600 và 390 px) và `07-02b`, `06-06` (1600 px): $(P_\pi)_{ss'}$, $r_\pi$, $\eta$, $v_{\mathrm H}$, $v_{\mathrm L}$ hiển thị đúng, không chồng chữ.
- `note_check.py exercises.md`: 19 bài tập, 57 khối (19 exercise, 19 hint, 19 solution), không trùng; khoảng trống 03.9–03.14 là các bài chỉ ở ghi chú; 0 dấu `\(`, `\[`.
- `check_note.py 03 … exercises` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 57 khối, 0 lỗi console, 0 yêu cầu ra ngoài, không tràn.
- SVG: XML hợp lệ (`xml.dom.minidom`); đã xem ảnh SVG ở cỡ gốc và trong viewer ghi chú (0 lỗi console): nhãn "(I − γP_π) v = r_π" với $\pi$ là chỉ số dưới, cùng cỡ chữ như $v_\pi$ ở các khối khác.
- `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, khép đợt Bài 03)

- Kiểm độc lập: deck và `exercises.md` không còn $P^\pi$, $r^\pi$, $v_H$, $v_L$; Playwright hai cỡ 0 lỗi; viewer bài tập 0 lỗi KaTeX; SVG hợp lệ; ảnh 06-07d xem trực tiếp; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(lecture-03)`.

## Đợt sửa 2026-10-14 — Khép đợt: từ khóa mạch 5

- Vai: biên tập nhỏ deck (agent `general-purpose`, Opus 5.5, effort high; `no-ai-slop` Edit). Không commit.
- Vấn đề: ở 1600×900, dòng `p.strand-keys` của `L03R-05-00` ngắt giữa cụm "Quan hệ giữa hai hàm | giá trị".
- Sửa (chỉ `p.strand-keys` của `L03R-05-00`): rút "Quan hệ giữa hai hàm giá trị" thành "Quan hệ hai hàm giá trị"; nối các chữ trong mỗi cụm bằng `&nbsp;` và gắn dấu "·" vào cụm đứng trước (`&nbsp;· `), nên dòng chỉ ngắt sau "·" và dấu "·" không mở đầu dòng mới. Giữ 4 từ khóa, không KaTeX. Dòng dẫn, ghi chú diễn giả và các trang khác không đổi.
- `storyboard.md`: không đổi (mục `05-00` không ghi nguyên văn dòng từ khóa).
- Kiểm tra: `deck_check.py … L03R-05-00` (cổng 8799, cwd server `/data/tqlong/rl-plan`), 1600×900 và 390×844: 72 trang, 0 lỗi console, 0 yêu cầu ra ngoài, 0 yêu cầu lỗi, 0 `.katex-error`, không cuộn ngang; `L03R-05-00` không bị cờ tràn. Đã xem ảnh hai cỡ: dòng 1 "Hệ thức đệ quy · Hai tầng kỳ vọng · Tính Markov của phần tương lai ·", dòng 2 "Quan hệ hai hàm giá trị"; không chồng chữ. `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, khép đợt: từ khóa mạch 5)

- Kiểm độc lập: Playwright hai cỡ 0 lỗi, trang L03R-05-00 không tràn; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(lecture-03)`.

## Siết ghi chú theo chuẩn 2026-11 (2026-11-08)

Quy trình: `prompt_tighten_lecture_notes.md`. Chuẩn: `AGENTS.md`, `CLAUDE.md` học phần, `../CLAUDE.md` mục "The author's voice", `no-ai-slop` (Edit cho biên tập, Detect cho rà soát). Phạm vi ghi: `materials/lec-03/lecture-note.md`, `planning/lec-03/outline.md`, tệp này.

**Quyết định của người dùng ghi nhận ở đợt này:**

- Bỏ mục "Bản đồ chủ đề" khỏi ghi chú (2026-11-04). Phân loại bốn nhóm chuyển sang `outline.md`, mục "Phân loại chủ đề (chuyển từ ghi chú, 2026-11-08)", 10 hàng. Quyết định này thay yêu cầu bản đồ chủ đề trong `AGENTS.md` và `prompt_lecture_note_deck.md`.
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

**Rà toán:** 0 chặn bàn giao, 0 nghiêm trọng, 2 trung bình, 8 nhẹ. Không lỗi số. Đã giải lại chính xác bằng phân số: hệ robot ($\det(I-\gamma P_\pi)=1/2$, $v_\pi=(13/4,7/4)$), năm $q_\pi$, lưới $5\times5$ (25 ô), các bài tập và tình huống; trường hợp $\gamma=1$ vô nghiệm. Tất cả **chấp nhận**:

- **M2** (trung bình): Định nghĩa 03.2 không nói xác suất tính dưới chính sách nào, nên $p$ của Định nghĩa 03.4 không xác định rõ. Đã thêm "với mọi cách chọn hành động của tác tử chỉ dựa trên lịch sử (có thể ngẫu nhiên)", khớp Định nghĩa 02.5.
- **M5** (trung bình): gạch "bỏ tập trạng thái hữu hạn" thiếu phản ví dụ. Đã thêm phản ví dụ $s\to s+1$, phần thưởng $0$, $\gamma=\tfrac12$: mọi $v(s)=c\,2^s$ đều là nghiệm, trong khi $v_\pi=0$. Điều phối viên đã kiểm.
- **Tám mục nhẹ:**
  - tách bước đầu là phép đại số, không cần tính Markov;
  - "hai phần thưởng gần nhất" thành "phần thưởng gần nhất";
  - mục tiêu TD(0) giữ $V$ cố định;
  - danh sách bước dùng $\gamma<1$ thiếu Bước 3;
  - Thuật toán 03.29 bước 1 kiểm $\gamma$;
  - "phần dư 0" chỉ đúng với phân số;
  - lặp Neumann chỉ khi bắt đầu từ $v=0$;
  - lời giải Bài tập 03.10(b) viết $\gamma<1$ là "cần", thực ra là đủ.

**Rà văn phong:** 87 phát hiện; 0 chặn bàn giao, 9 nghiêm trọng, 18 trung bình, 60 nhẹ.

- Nghiêm trọng: câu về vị thế đoạn văn ở 161, 413, 684, 713, 808; năm kết mục "Như vậy …" kèm "Trong Mục N+1".
- Mẫu khác:
  - Bài 02 được dẫn bằng "Mục k" thay vì số hiệu;
  - $\gamma$ ngoài bộ MDP được giải thích ba lần;
  - "số liệu sư phạm tự xây dựng" lặp năm lần;
  - ánh xạ mục tiêu → bài tập lặp ba lần.

Tất cả **chấp nhận**. Các quyết định riêng:

- Giữ một câu quy ước số liệu, đặt sau bảng ký hiệu.
- Dẫn Bài 02 bằng số hiệu.
- Giữ hai đoạn "Trong thực hành" về TD(0) và Sarsa, vì chúng giải thích đối tượng cài đặt.
- Câu "Bài 04 xử lý …" chỉ giữ ở tóm tắt.

**Rà chuẩn giáo trình:** 43 phát hiện; 0 chặn bàn giao, 0 nghiêm trọng, 21 trung bình, 22 nhẹ. Các điểm chính:

- G19: câu nói Bài 02 định nghĩa $v_\pi=\mathbb E_\pi[G_t\mid S_t=s]$ sai, vì Định nghĩa 02.14 dùng $G_0\mid S_0$. Đã sửa.
- G7: Định nghĩa 03.1 (quỹ đạo vô hạn) cần nối với Định nghĩa 02.3. Đã thêm câu nối.
- Câu nối ở hai phía ranh giới mục.
- Tóm tắt 9 câu (vượt 5–8), kết quả theo mục chỉ ghi tên.
- Ánh xạ nguồn theo mục chỉ có trong bản đồ chủ đề; đã chép sang tài liệu tham khảo.

Tất cả **chấp nhận**, kể cả các phần thêm G7, G10(a)(b), G11, G17, G25, G36, G43; vòng kiểm tra lại độ chính xác đã xác nhận các phần này. Quyết định riêng:

- **G24:** giữ câu "tạm chấp nhận" ở 808, vì câu nói về một giả thiết toán học và AGENTS yêu cầu nêu điều được tạm chấp nhận.
- **G38, G39:** **bác bỏ** việc thêm năm, ấn bản *Introduction to Probability*, ghi chú CS229, chương và trang của Bertsekas (2019), vì trong kho không có căn cứ. Khoảng trống còn mở.
- **$M$ và $R_{\max}$:** ghi tương ứng một lần, không đổi tên.

**Kiểm tra lại, mạch viết:** 0 chặn, 0 nghiêm trọng, 1 trung bình, 7 nhẹ, tất cả **chấp nhận** và đã sửa:

- câu giới hạn trong tóm tắt khó đọc;
- "Bài giảng gốc" thiếu năm ở lần đầu;
- sót câu Puterman;
- câu "vì" lồng nhau;
- trật tự từ;
- tham chiếu tiến về Tình huống 03.2;
- câu nối Định nghĩa 03.2 ↔ 02.5 đặt cách xa định nghĩa.

**Kiểm tra lại, độ chính xác:** 0 chặn, 0 nghiêm trọng, 1 trung bình, 4 nhẹ, tất cả **chấp nhận** và đã sửa:

- **A1:** câu mới nói định lý cải thiện chính sách "giải bài toán điều khiển", trái Định lý 04.13. Đã sửa thành "lặp chính sách dựa trên định lý này giải bài toán điều khiển khi biết mô hình".
- **A2:** "chỉ bằng $v_\pi(s)$ khi $V=v_\pi$" sai theo nghĩa "chỉ khi".
- **A3:** "phần còn lại của chương giữ cố định quy tắc này" nói rộng hơn nội dung.
- **A4:** hàm động lực sinh chuỗi phần thưởng "cùng cách chọn hành động".
- **A5:** Định nghĩa 03.2 giới hạn cách chọn hành động vào những cách chỉ dựa trên lịch sử.

Không còn phát hiện chặn bàn giao hay nghiêm trọng nào mở.

**Độ lệch và ánh xạ nguồn, chuyển từ thân bài vào đây:**

- Sutton và Barto (2018, (3.2)) viết hàm động lực với chỉ số $t-1$ và $t$; ghi chú dịch sang $t$ và $t+1$ cho khớp quy ước $R_{t+1}$.
- Bài giảng gốc (2025–2026, trang 30, 34, 49) dựng MDP như MRP có thêm quyết định. Ghi chú đi theo chiều ngược lại: cố định chính sách để từ MDP thu về MRP, đúng nội dung bài 4 của Bài tập tuần 2 (2025–2026).
- Bài giảng gốc (trang 48) nêu hạn chế chi phí $n^3$ và chuyển sang phương pháp lặp. Trang 52 là nguồn của đoạn mở Mục 3.
- Các trang 29, 30, 34, 36–39, 44–58 đã được chép vào mục tài liệu tham khảo.

### Số liệu và đối chiếu

- Số từ (`count_note_words.py 03`, cột prose): **19 950 → 19 022** (raw 24 026 → 23 280).
- Khối có số hiệu: 76 dòng tiêu đề trùng khít trước và sau. 10 chú thích `note-topic-id` giữ nguyên. Số hiệu mục `## 1.`–`## 5.` không đổi, vì Bài 04 dẫn "Bài 03, Mục 1–5"; tác tử mạch viết đã kiểm mọi dẫn chiếu của Bài 04 vào Bài 03.
- Grep "chưa phải", "đây mới là", "Bản đồ chủ đề": còn một chỗ, Bài tập 03.4(c) "chưa phải $v_\pi(\mathrm L)$", mang nghĩa toán học nên giữ. `git diff --check`: sạch.

### Lệch cần đồng bộ (không sửa trong đợt này)

- **Deck**, trang L03R-01-06 (dòng 148–150 của `lecture-03-qua-trinh-quyet-dinh-markov.html`): định nghĩa tính Markov thiếu "với mọi cách chọn hành động dựa trên lịch sử" (M2, A5).
- **Deck**, trang L03R-07-02b, ghi chú diễn giả (dòng 952): nói tính Markov cho phép tách bước đầu. Phép tách là đại số (M1).
- **Deck**, trang L03R-06-07d, ghi chú diễn giả (dòng 823): "phần dư 0" chỉ đúng với phân số; dấu phẩy động cho khoảng $2{,}2\cdot10^{-16}$ (M8).
- **`exercises.md`:**
  - dòng 48, 50, 81 (Bài tập 03.1) còn viết "bản ghi"; ghi chú nay dùng "mẫu chuyển";
  - dòng 133 (Kiểm tra lại của Bài tập 03.5) còn dẫn "các phương trình của Mục 4";
  - kết quả không đổi.
- **`outline.md`**, dòng 7: lặp lỗi G19 ($v_\pi=\mathbb E_\pi[G_t\mid S_t=s]$ cho Bài 02). §9 của outline chưa ghi part-07 phủ cả Tình huống 03.2.
- **`img/lec-03/chapter-structure.svg`** và văn bản thay thế của nó ghi nhãn "Mục 1"–"Mục 5".

### Kiểm tra trình duyệt (điều phối viên)

Máy chủ tĩnh cổng 8782, Playwright, viewer `material-viewer.html?doc=materials/lec-03/lecture-note.md&deck=lecture-03-qua-trinh-quyet-dinh-markov.html`:

- 1600×900, 390×844 và chế độ in: 0 lỗi console hoặc trang, 0 request lỗi hoặc ra ngoài, 0 `.katex-error`, không tràn ngang trang, không còn `:::` sót.
- Ở 390 px, 46 công thức hiển thị cuộn ngang trong khung (trước sửa: 60). Đó là quan hệ đơn, dòng của khối `aligned` không còn chỗ ngắt ở cấp ngoài cùng, hoặc tràn ≤ 5 %.
- **Lỗi có sẵn của viewer:** ở 390 px, nhãn `\tag` của các phương trình đánh số rộng đè lên công thức; 20 công thức bị như vậy, ví dụ (1.3). Điều phối viên đã đối chiếu với viewer ở HEAD (bản xuất bằng `git archive`, cổng 8783): cũng 20 công thức. Lỗi do CSS viewer, không do ghi chú hay các thay đổi chưa commit của `material-viewer.*`; nằm ngoài phạm vi đợt này.
- Điều phối viên đã xem ảnh chụp.

`no-ai-slop`: biên tập viên tự kiểm `eval.md` (Edit) trên mọi câu sửa; tác tử mạch viết kiểm Detect trên câu mới.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-03)`.

## Rà soát ghi chú vòng hai (2026-11-08)

**Tác tử** (lấy từ lời gọi công cụ): mọi vai đều là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Ba rà soát chỉ đọc, song song: văn phong (`no-ai-slop` Detect); chuẩn giáo trình; toán/RL.
- Một biên tập viên (`no-ai-slop` Edit, tự kiểm theo `eval.md`).
- Hai kiểm tra lại chỉ đọc: độ chính xác; mạch viết và kết nối.

Goal của người dùng: "rà soát ghi chú các bài của rl-plan 01–10 về nội dung, bố cục, văn phong theo các nguyên tắc đã thiết lập". Người dùng chọn đi đủ vòng, commit và push từng bài. Trần độ dài của học phần là 30 000 từ prose (người dùng nới 2026-11-08, thay mốc 8 000–20 000 của `AGENTS.md`).

**Rà soát:**

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| Văn phong | 0 | 0 | 9 | 38 |
| Chuẩn giáo trình | 0 | 0 | 2 | 24 |
| Toán/RL | 0 | 0 | 0 | 4 |

**Quyết định của điều phối viên:**
- **Chấp nhận mặc định** mọi phát hiện, trừ các mục dưới đây.
- **S30, chấp nhận:** L840 viết "Hai bước còn thiếu" trong khi các mục 4.2–4.4 có ba bước; đã đổi thành danh sách ba bước.
- **G22, theo `AGENTS.md`:** kết mục viết bằng văn xuôi. `AGENTS.md` xếp trên quy tắc "ba ý song song thành danh sách" của mục "The author's voice". Năm kết mục nay đều 1–3 câu và dẫn số hiệu (G11).
- **G25, bác bỏ:** "Bài tập củng cố không phủ mục tiêu 1, 3". Sửa sẽ phải thêm khối có số hiệu mới.
- **Lặp ý:** "γ đứng ngoài MDP" và "nghiệm đúng cho MDP thay thế" chỉ giữ một lần. Câu hỏi về nghiệm duy nhất còn ba chỗ có chức năng: kết Mục 4, câu mở Mục 5, câu nhu cầu trước Định lý 03.28. Điều phối viên chấp nhận.
- **M4, chỉ ghi lệch:** $\rho$ dùng cho phần dư trùng với Bài tập 03.25 trong `exercises.md`; giữ ký hiệu vì deck dòng 819 cũng dùng $\rho$ cho phần dư.

**Kiểm tra lại:**
- Độ chính xác: 0 chặn, 0 nghiêm trọng, 0 trung bình, 2 nhẹ.
  - A1: câu "Mọi kết quả của các mục sau…" nói quá rộng.
  - A2: $K$ mất nghĩa sau khi cắt câu.
- Mạch viết: 0 chặn, 0 nghiêm trọng, 2 trung bình, 8 nhẹ.
  - F6: câu nhu cầu mở Mục 5.
  - F3: câu đọc (2.2) nêu hệ quả.
- Tất cả được chấp nhận và đã sửa, trừ F10: ghi chú 07 L25 lệch nhẹ với Định nghĩa 03.26; chỉ ghi lại, không sửa Bài 07 trong vòng này.

**Số liệu:**
- Prose 19 022 → 18 896.
- 111 dòng tiêu đề khối và mục trùng khít trước và sau.
- 10 `note-topic-id` giữ nguyên. `git diff --check`: sạch.

**Lệch cần đồng bộ:** ba lệch deck từ vòng trước vẫn mở (dòng 145–150, 823, 952), cộng M4.

**Kiểm tra trình duyệt (điều phối viên):** máy chủ tĩnh cổng 8783, Playwright, viewer của ghi chú, 1600×900, 390×844 (cuộn đến cuối) và chế độ in.
- 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang.
- Console có một lỗi CSP chặn script nội tuyến. Lỗi này cũng xuất hiện ở ghi chú Bài 11, vốn không bị sửa, nên đến từ môi trường kiểm tra, không đến từ ghi chú.
- Điều phối viên đã xem ảnh chụp. Ở 390 px, 46 công thức hiển thị cuộn trong khung.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-03)`.


## Rà câu rào đón và diễn giải (2026-11-09)

Yêu cầu của người dùng: "Duyệt xem còn câu rào đón nào không trong các ghi chú", "Hãy sửa", rồi "Đọc lại các phần diễn giải, ví dụ, xem có những giải thích lòng vòng, dài dòng, câu phủ định kép, … thì sửa luôn"; "Commit và push 1 lần thôi" (một commit chung cho mười bài, thay quy tắc mỗi bài một commit). Các nguyên tắc rà soát được ghi vào `../CLAUDE.md` mục "The author's voice" (2026-11-09); `AGENTS.md` dòng 410 sửa theo: đoạn quy ước đọc không ghi câu miễn trừ về nguồn số liệu.

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Rà rào đón chỉ đọc (`no-ai-slop` Detect), một tác tử cho hai bài.
- Rà diễn giải chỉ đọc (Detect), một tác tử cho mỗi bài.
- Biên tập viên (Edit): một tác tử cho câu rào đón của mọi bài, một tác tử cho diễn giải của mỗi bài.
- Kiểm tra lại chỉ đọc (độ chính xác, mạch, KaTeX), một tác tử cho mỗi bài.

**Câu rào đón đã sửa:** 2 (L70 câu "số liệu sư phạm tự xây dựng"; L1648 "thường đi ra ngoài lưới" → "với xác suất $1/4$ ở mỗi bước (hướng nam)", điều phối viên đã kiểm $\mathrm A'$ là ô cạnh).

**Diễn giải và ví dụ** (lòng vòng, dài dòng, phủ định kép, cấu trúc khó theo, lời thay công thức): 40 (11 trung bình, 29 nhẹ); C03-40 đã kiểm: tính Markov là điều kiện đủ, khớp đoạn quanh L1089. Điều phối viên chấp nhận mặc định câu thay; biên tập viên được điều chỉnh khi câu thay làm mất con số, điều kiện hay dẫn chiếu, hoặc thêm khẳng định.

**Kiểm tra lại:** 0 chặn bàn giao, 0 nghiêm trọng; 5 nhẹ, đã sửa.

**Nguồn số liệu tự xây dựng** (chuyển từ thân bài vào đây theo quy tắc mới): các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook là do người soạn xây dựng để tính tay.

**Số liệu:** prose 18 896 → 18 789. Khối có số hiệu và tiêu đề mục trùng khít HEAD; `note-topic-id` giữ nguyên; `git diff --check` sạch.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in: 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang; lỗi CSP script nội tuyến đến từ máy chủ xem trước.

Quyết định của điều phối viên: **chấp nhận**; commit chung `fix(materials): …`.


## Rà nhẹ theo quy tắc 2026-11-09 và làm lại tệp bài tập từ giáo trình (2026-11-12)

Yêu cầu của người dùng: "rà math-4-AI 10–14 và rl-plan 01–10: chỉ cần một lượt nhẹ, gồm rà theo quy tắc 09/11 và làm lại exercises.md từ giáo trình", rồi "chỉ làm lecture note và exercise" (không sửa deck).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Người rà chỉ đọc (`no-ai-slop` Detect), sau đó cũng tác tử đó làm biên tập viên (`no-ai-slop` Edit), tiếp tục bằng `SendMessage` để giữ ngữ cảnh.
- Người kiểm tra độc lập chỉ đọc (tác tử mới): đối chiếu đề với PDF, giải lại mọi bài trước khi đọc lời giải, rà các hunk đã đổi của ghi chú; sau đó kiểm lại phần đã sửa.

**Rà ghi chú:** 21 phát hiện (0 chặn bàn giao, 0 nghiêm trọng, 6 trung bình, 15 nhẹ): dẫn chiếu bài tập ở mục tiêu và L13; đoạn nhồi ý L1267; L1484 nói lại định lý bằng lời; câu nguồn gốc số liệu L1670; tài liệu tham khảo trỏ tới bài sẽ bỏ; câu chỉ đường về Bài 02, tham chiếu tiến, "có thể sai". Điều phối viên chấp nhận: cả 21. Danh sách bài sách đề xuất được thu hẹp theo phân bổ chung: SB 3.4–3.11, 3.15, 3.16 thuộc Bài 02; SB 3.22, 4.1, 4.2 thuộc Bài 04 vì $v_*$, $q_*$ được định nghĩa ở Bài 04. Bài tùy chọn SB 3.1 bị bác.

**Nguồn bài tập:** Sutton và Barto (2018), ấn bản 2 (PDF, SHA-256 2dd0d71d…), đề đối chiếu với trang PDF 58–62. Năm bài 03.15–03.19 (SB 3.12, 3.13, 3.18+3.19, 3.17, 3.14). SB 3.17–3.19 gần Mệnh đề 03.22–03.24: được giữ, đề yêu cầu tự suy ra và lời giải dẫn số hiệu ở bước trùng. Mọi bài cũ 03.15–03.25 bị bỏ; 03.1–03.8 rút khỏi tệp (vẫn ở ghi chú).

**Kiểm tra độc lập:** 0 chặn bàn giao, 0 nghiêm trọng, 2 trung bình (03.17(b) lập luận ngoài quá trình đề cho; 03.19(a) trùng phép tính 0,675 ở Kiểm tra lại của Bài tập 03.14), 8 nhẹ; không lời giải sai; 25 số của Hình 3.2 đúng. Kiểm tra lại của 03.14 đổi sang $r_\pi=-1/4$. Điều phối viên chấp nhận mọi phát hiện; biên tập viên sửa; kiểm lại: đạt, không phát hiện mới. Sau đó ngắt 8 công thức tràn khung của tệp bài tập theo quy tắc D3.

### Cũ → mới

| Cũ | Vị trí cũ | Mới | Ghi chú |
|---|---|---|---|
| 03.1–03.14 | ghi chú | 03.1–03.14 | không đổi số, không đổi đề |
| 03.1–03.8 (bản chép) | `exercises.md` | bỏ | chỉ còn trong ghi chú |
| 03.15 (SB 3.4 trên số liệu robot) | `exercises.md` | bỏ | SB 3.4 thuộc Bài 02 |
| 03.16 (Bài tập tuần 3, bài 1) | `exercises.md` | bỏ | bài của học phần |
| 03.17 (tự dựng, hai số 21/8) | `exercises.md` | bỏ | tự dựng |
| 03.18 (SB 3.8–3.9 trên dãy robot) | `exercises.md` | bỏ | SB 3.8–3.9 thuộc Bài 02 |
| 03.19 (SB 3.17 áp vào robot) | `exercises.md` | bỏ | thay bằng 03.18 mới (SB 3.17, dữ kiện gốc) |
| 03.20 (Bài tập tuần 2, bài 3) | `exercises.md` | bỏ | bài của học phần |
| 03.21 (Bài tập tuần 2, bài 4) | `exercises.md` | bỏ | bài của học phần |
| 03.22 (tự dựng, CartPole) | `exercises.md` | bỏ | tự dựng |
| 03.23 (tự dựng, γ = 1) | `exercises.md` | bỏ | tự dựng |
| 03.24 (Bài tập tuần 2, bài 10) | `exercises.md` | bỏ | bài của học phần |
| 03.25 (tự dựng, tham số ρ) | `exercises.md` | bỏ | tự dựng |
| — | — | 03.15 | SB Bài tập 3.12, §3.5, tr. 58 (nhận biết) |
| — | — | 03.16 | SB Bài tập 3.13, §3.5, tr. 58 (nhận biết) |
| — | — | 03.17 | SB Bài tập 3.18 + 3.19, §3.5, tr. 62 (chứng minh) |
| — | — | 03.18 | SB Bài tập 3.17, §3.5, tr. 61 (chứng minh) |
| — | — | 03.19 | SB Bài tập 3.14, §3.5, tr. 60, dữ kiện Ví dụ 3.5 và Hình 3.2 (vận dụng) |

Không bài nào chuyển về ghi chú. Các số 03.15–03.19 giờ mang đề khác; mọi dẫn chiếu cũ tới 03.15–03.25 phải viết lại theo nội dung, không thay số.

### Dẫn chiếu đã cập nhật trong phạm vi

- `lecture-note.md` L7–L11 (mục tiêu), L13 (câu liên kết tệp bài tập), mục Tài liệu tham khảo (Bài tập tuần 2: chỉ còn bài 4, 7, 8 và nguồn của 03.7; bỏ dòng Bài tập tuần 3; dòng Sutton–Barto thêm nguồn của 03.15–03.19).
- `exercises.md`: viết lại toàn bộ.

### Dẫn chiếu ngoài phạm vi còn dùng số cũ (không sửa)

- Deck `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html`:
  - L56 (ghi chú diễn giả trang mục tiêu): "Mục tiêu 1 ứng với Bài tập 03.1, 03.2, 03.15, 03.22, 03.24; …; mục tiêu 5 với 03.8, 03.20, 03.21, 03.23, 03.24, 03.25 (03.9, 03.13, 03.14)."
  - L977–L982: bảng `Mạch | Bài tập` dẫn 03.15–03.25.
  - L989: "Tệp bài tập có mười chín bài … 03.1–03.8 trùng các trang "Bài tập" … 03.15–03.25 chỉ có trong tệp. Câu (a), (b) của Bài tập 03.24 …"
  - Các dẫn chiếu 03.1–03.8, 03.13 trên trang bài tập (L179, 191, 277, 297, 375, 387, 507–521, 658, 673, 850, 862, 923, 936, 967) vẫn đúng.
  - L756 dẫn "Bài tập tuần 2 (2025–2026), bài 4" làm nguồn trang; ghi chú vẫn giữ bài 4 trong tài liệu tham khảo.
- `planning/lec-03/outline.md` L9–L13: chỉ dẫn 03.1–03.8, vẫn đúng.
- `planning/lec-03/review-log.md` L1249–L1369: nhắc số cũ theo lịch sử, giữ nguyên.
- Không có dẫn chiếu `Bài tập 03.k` trong ghi chú, tệp bài tập hay notebook của bài khác.

**Số liệu:** ghi chú 22 900 âm tiết (`wc -w`); `git diff --check` sạch; mỗi `exercise` có đúng một `hint` và một `solution` (ghi chú 14, tệp 5).

**Kiểm tra trình duyệt (điều phối viên):** cổng 8812, 1600×900 và 390×844: 0 `.katex-error`, 0 `:::` sót, 0 lỗi console (trừ CSP của reloadserver), 0 request lỗi, không tràn ngang trang. Tệp bài tập: 0 công thức tràn khung ở 390 px sau khi ngắt. Ghi chú: 46 công thức có sẵn từ trước tràn khung ở 390 px (ngoài lượt nhẹ, quy tắc D3).

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-03): rà theo quy tắc 2026-11-09, làm lại bài tập từ Sutton–Barto`.


## Rà soát deck theo quy tắc deck hiện hành và đối chiếu ghi chú bài giảng (2026-11-13)

**Bối cảnh.** Yêu cầu người dùng (2026-11-13): kiểm deck 01–10 xem deck nào chưa tuân thủ nguyên tắc deck mới và chưa khớp ghi chú bài giảng, ghi bảng phát hiện đầy đủ vào `review-log.md` của từng bài. Deck 03 sửa nội dung lần cuối trước 2026-10-29 (ngày đó chỉ tách CSS); ghi chú được rà theo quy tắc 2026-11-09 và `exercises.md` được làm lại, đánh số lại ngày 2026-11-12. Đợt này chỉ đọc: kiểm deck theo `AGENTS.md` §"Mẫu RevealJS bắt buộc" đến §"Tiêu chuẩn trang chiếu và ghi chú", các mục "Course-specific rules", "Writing" và "Deck structure and content" của `CLAUDE.md` học phần, mục "The author's voice" của `../CLAUDE.md`, rồi đối chiếu với `materials/lec-03/`. Deck chưa được sửa.

**Tác tử (theo lời gọi công cụ).** Vai trò: rà soát chỉ đọc, gộp năm góc nhìn (sinh viên và mật độ, chuyên gia Học tăng cường, độ chính xác toán/thuật toán, phê bình học thuật–sư phạm với `no-ai-slop` chế độ Detect, mạch và liên kết); một tác tử cho Bài 03; loại `general-purpose`, mô hình `opus` (Opus 5.5), effort `high`. Không ghi tệp, không commit. Điều phối viên chạy trước một lượt quét cơ học (`deck_check.py`: mật độ, console, KaTeX, tràn khung ở 1600×900 và 390×844; script quét cấu trúc: số mạch, trang tiêu đề mạch, `<style>`, `style=""`, ghi chú diễn giả, dải số bài tập) và giao kết quả cho tác tử kiểm lại.

**Quét cơ học.** 72 trang, 7 mạch, mỗi mạch 2–7 có một trang tiêu đề mạch; 72/72 trang có ghi chú diễn giả; 0 `<style>`, 0 `style=""`; 0 lỗi console, 0 request lỗi, 0 `.katex-error`, 0 tràn khung; cỡ chữ nhỏ nhất 0,82. Cờ số dòng: 01-02 (8 dòng), 06-07d (7), 07-02b (7), đều có ngoại lệ trong storyboard.

**Kết luận:** cần sửa. Bảng `Mạch | Bài tập` của 07-03 và hai ghi chú diễn giả dẫn tới Bài tập 03.20–03.25 không còn; ba lệch toán–ghi chú ghi từ 2026-11-08 (lượng từ của tính Markov, "tính Markov cho phép tách bước đầu", "phần dư 0") và lỗi G19 ($v_\pi=\mathbb E_\pi[G_t\mid S_t=s]$ gán cho Bài 02) chưa sửa trên deck; ghi chú diễn giả còn câu xuất xứ và câu tự nói trạng thái.

**Điều phối viên kiểm lại:** html:977–982 bảng "03.1, 03.2, 03.15, 03.22" … "03.24, 03.25", trong khi `exercises.md` chỉ có 03.15–03.19; html:407 "**Nhắc lại (Bài 02):** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$", còn note:24 và ghi chú Bài 02 dòng 769 dùng $\mathbb E_\pi[G_0\mid S_0=s]$; html:952 "Tính Markov cho phép tách bước đầu" so với note:884 "Đây là đẳng thức đại số; nó không dùng … tính Markov". Đúng như báo cáo.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | L03R-07-03 | Quy tắc (mạch kết luận; dẫn chiếu): bảng `Mạch \| Bài tập` không khớp `exercises.md` hiện tại; bốn số không còn tồn tại, 03.15–03.19 nằm sai mạch. | html:977 "03.1, 03.2, 03.15, 03.22"; html:978 "03.3, 03.18"; html:979 "03.4, 03.5, 03.16"; html:980 "03.6, 03.7, 03.17, 03.19"; html:981 "03.8, 03.20, 03.21, 03.23"; html:982 "03.24, 03.25"; ex:3 "Tệp gồm năm bài, Bài tập 03.15–03.19"; ex:11 mạch 5 "03.15–03.18; ghi chú: 03.6, 03.7, 03.11, 03.12"; ex:12 mạch 6 "03.19; ghi chú: 03.8, 03.9, 03.14" | Chép bảng ex:7–13. Cột tệp bài tập: mạch 5 "03.15–03.18", mạch 6 "03.19", các mạch khác "—". Cột ghi chú: 2: 03.1, 03.2; 3: 03.3, 03.10; 4: 03.4, 03.5; 5: 03.6, 03.7, 03.11, 03.12; 6: 03.8, 03.9, 03.14; 7: 03.13 |
| nghiêm trọng | L03R-07-03 (ghi chú diễn giả) | Quy tắc (dẫn chiếu): mô tả tệp bài tập sai số bài, sai dải số, dẫn tới bài không còn; dòng nguồn lỗi thời. | html:989 "Tệp bài tập có mười chín bài … 03.1–03.8 trùng các trang "Bài tập" … 03.15–03.25 chỉ có trong tệp. Câu (a), (b) của Bài tập 03.24 làm được ngay sau mạch 2"; html:990 "Bài tập tuần 2 (2025–2026), bài 3, 4, 7, 8, 10; Bài tập tuần 3 (2025–2026), bài 1"; note:13 "tệp bài tập gồm Bài tập 03.15–03.19, lấy từ bài tập chương 3 của Sutton và Barto"; note:1938 | Viết lại: tệp có năm bài 03.15–03.19 lấy từ Sutton và Barto (2018), chương 3; 03.1–03.14 nằm trong ghi chú, trong đó 03.1–03.8 và 03.13 trùng các trang "Bài tập" của deck. Bỏ câu về 03.24; sửa dòng nguồn |
| nghiêm trọng | L03R-01-01c (ghi chú diễn giả) | Quy tắc (dẫn chiếu): ánh xạ mục tiêu → bài tập dẫn tới 03.20–03.25; quy ước "số trong ngoặc là bài chỉ có trong ghi chú" sai vì 03.1–03.8 cũng chỉ có trong ghi chú. | html:56 "Mục tiêu 1 ứng với Bài tập 03.1, 03.2, 03.15, 03.22, 03.24; mục tiêu 2 với 03.3, 03.18, 03.20, 03.23 (03.10, 03.12); … mục tiêu 5 với 03.8, 03.20, 03.21, 03.23, 03.24, 03.25 (03.9, 03.13, 03.14)"; note:7–11 | Chép ánh xạ của note:7–11, bỏ quy ước "số trong ngoặc" |
| trung bình | L03R-01-06, L03R-02-04 | Lệch ghi chú: định nghĩa tính Markov và giả thiết của hàm động lực thiếu lượng từ theo cách chọn hành động (M2, A5 của bảng 2026-11-08, vẫn mở). | html:150 "với mọi $t$, mọi lịch sử $h_t$ kết thúc ở $s$ và mọi $a$ có ${\Pr(H_t=h_t,A_t=a)>0}$"; html:233 "**Giả thiết:** các tập hữu hạn; trạng thái có tính Markov; $p$ không đổi theo $t$"; note:170 "với mọi cách chọn hành động của tác tử chỉ dựa trên lịch sử (có thể ngẫu nhiên), với các xác suất tính theo cách chọn đó"; note:268 "không phụ thuộc cách chọn hành động" | html:150: thêm "với mọi cách chọn hành động dựa trên lịch sử" (dòng riêng để giữ ≤ 20 âm tiết); html:233: thêm "$p$ không phụ thuộc cách chọn hành động" |
| trung bình | L03R-01-01b, L03R-04-00, L03R-04-02, L03R-04-05 | Lệch ghi chú (lỗi G19, đã sửa trong ghi chú và outline ngày 2026-11-08): deck gán cho Bài 02 cách viết $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và coi "định nghĩa trên quá trình xuất phát tại $s$" là điều mới của Bài 03. | html:26 "$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$" (dưới "Nhắc lại (Bài 02)"); html:407 "**Nhắc lại (Bài 02):** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$"; html:400 "phần mới gồm … $v_\pi$ định nghĩa trên quá trình xuất phát tại $s$"; html:468 "Bài 02 và Sutton và Barto viết $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ với $t$ bất kỳ"; note:24 "$v_\pi(s)=\mathbb E_\pi[G_0\mid S_0=s]$ (Định nghĩa 02.14)"; ghi chú Bài 02 dòng 769 | Hai dòng nhắc lại đổi thành $\mathbb E_\pi[G_0\mid S_0=s]$; html:400 bỏ vế "định nghĩa trên quá trình xuất phát tại $s$"; html:468: "Sutton và Barto viết $\mathbb E_\pi[G_t\mid S_t=s]$; khi $\Pr(S_t=s)>0$ hai cách viết cho cùng một số (Bổ đề 03.20(c))" |
| trung bình | L03R-07-02b (ghi chú diễn giả) | Lệch ghi chú (M1 của bảng 2026-11-08, vẫn mở): phép tách bước đầu là đẳng thức đại số; tính Markov dùng ở bước thay kỳ vọng của phần còn lại bằng $v_\pi(s')$. | html:952 "Tính Markov cho phép tách bước đầu, tính dừng cho phép dùng cùng hàm giá trị ở mọi thời điểm"; note:884 "Đây là đẳng thức đại số; nó không dùng chính sách, hàm động lực hay tính Markov"; note:1221 | "Tính Markov cho phép thay kỳ vọng của phần còn lại sau bước đầu bằng $v_\pi(s')$, tính dừng cho phép …" |
| trung bình | L03R-01-04, L03R-02-02 (ghi chú diễn giả) | Lệch ghi chú (thuật ngữ): deck gọi $(S_t,A_t,R_{t+1},S_{t+1})$ là "bản ghi"; ghi chú dùng "mẫu chuyển (transition)". | html:129 "bản ghi tiếp theo là … hai bản ghi nối nhau … Bản ghi là một mẫu đã xảy ra"; html:201 "Một bản ghi như … Một bản ghi là một mẫu"; note:114 "mẫu chuyển (transition) gồm bốn thành phần" | Thay "bản ghi" bằng "mẫu chuyển"; ghi "(transition)" ở lần đầu (01-04) |
| trung bình | L03R-06-03 (ghi chú diễn giả) | Quy tắc (chuẩn nội dung RL, độ chính xác): câu không có trong ghi chú và không chính xác; phép khử thế trên chính trang đã cho thấy hệ hai ẩn có đúng một nghiệm. Câu còn là chỉ dẫn tiến. | html:725 "Lời giải này chỉ hợp lệ khi hệ có nghiệm duy nhất; định lý nghiệm duy nhất ở phần sau của mạch bảo đảm điều đó"; Ví dụ 03.14 (note:1283–1312) không có câu này | Cắt; nếu giữ ý: "Phép khử cho thấy hệ (5.1) có đúng một nghiệm; với $n$ ẩn, tính duy nhất cần một lập luận chung." |
| trung bình | L03R-06-06 | Lệch ghi chú (phát biểu định nghĩa): deck định nghĩa chuỗi Markov cảm sinh là cặp $(\mathcal S,P_\pi)$; ghi chú định nghĩa là dãy trạng thái trên $\mathcal S^+$ với trạng thái kết thúc hấp thụ, $P_\pi$ là khối ứng với $\mathcal S$. | html:764 "Chuỗi Markov (Markov chain) cảm sinh bởi $\pi$ là $(\mathcal S,P_\pi)$"; note:1371 | "Chuỗi Markov cảm sinh bởi $\pi$ là dãy $S_0,S_1,\dots$ khi tác tử theo $\pi$; $P_\pi$ là khối chuyển trên $\mathcal S$." |
| trung bình | L03R-01-03, L03R-01-06b, L03R-04-02 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu xuất xứ số liệu); ghi chú đã xóa loại câu này ngày 2026-11-09. | html:117 "Các mức phần thưởng Tìm $2$, Chờ $1$ là số liệu sư phạm tự xây dựng; hai tham số xác suất của ví dụ gốc được chọn bằng $1/2$"; html:166 "Số liệu sư phạm tự xây dựng."; html:418 "Đây là số liệu sư phạm tự xây dựng; … và chưa có khẳng định nào rằng nó tốt" | Cắt ba câu; ở html:418 giữ "Quy tắc này cùng $\gamma=1/2$ được giữ cố định trong phần còn lại của bài." |
| trung bình | L03R-05-02 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu tự nói trạng thái) và Lệch ghi chú: ghi chú liệt kê ba bước còn thiếu, deck nói hai. | html:559 "Phương trình chưa phải kết quả: hai bước còn thiếu là tách lợi tức và chứng minh giả định ở dòng cuối."; note:862–866 | "Để phương trình thành kết quả, cần ba bước: tách lợi tức; lấy hai tầng kỳ vọng; chứng minh kỳ vọng của phần còn lại bằng giá trị trạng thái kế tiếp." |
| trung bình | (kế hoạch) storyboard 07-03, outline | Quy tắc (đồng bộ kế hoạch): dải bài tập cũ và lỗi G19 còn trong kế hoạch. | storyboard:148 "(03.1–03.8, 03.15–03.25; …)"; outline:7 "$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (ghi chú Bài 02, Mục 2–4)"; outline:15 "mục tiêu 1: 03.1, 03.2, 03.15, 03.22, 03.24; …"; outline:184 "(mười chín bài: 03.1–03.8, 03.15–03.25)" | Cập nhật cùng lần sửa 07-03, 01-01c và các trang nhắc lại $v_\pi$ |
| nhẹ | L03R-06-07d | Lệch ghi chú (M8 của bảng 2026-11-08, vẫn mở): "phần dư 0" chỉ đúng khi tính bằng phân số; bước 1 của giả mã thiếu kiểm tra $0\le\gamma<1$ của Thuật toán 03.29. | html:823 "bước 6 cho phần dư $0$"; html:814 "Kiểm tra $\pi(\cdot\mid s)$ và $p(\cdot,\cdot\mid s,a)$ … không âm, tổng $1$"; note:1553 "phần dư $0$ khi tính bằng phân số (cỡ $10^{-16}$ khi tính bằng số dấu phẩy động)"; note:1535 | Ghi chú diễn giả: "phần dư $0$ khi tính bằng phân số, cỡ $10^{-16}$ với số dấu phẩy động"; bước 1 thêm "$0\le\gamma<1$;" |
| nhẹ | L03R-05-06b, L03R-06-07b, L03R-07-02b (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu tự nói phạm vi "bài không chứng minh"). | html:607 "phương trình vẫn đúng khi lợi tức khả tích, bài không chứng minh"; html:793 "bài không chứng minh trường hợp này"; html:952 "điều bài không chứng minh" | "Chứng minh nằm ngoài phạm vi học phần (Sutton và Barto, 2018, §4.1)", hoặc cắt |
| nhẹ | L03R-01-04, L03R-03-01, L03R-06-08, L03R-06-08b | Quy tắc (văn phong tác giả: nói điều văn bản "chưa"/"chỉ" làm). | html:129 "Bản ghi là một mẫu đã xảy ra, chưa phải quy luật xác suất."; html:323 "Hai con số chỉ so sánh hai đoạn ba bước, chưa cho biết cách hành động nào tốt hơn về lâu dài."; html:849 "Câu (c) chỉ so sánh hai chính sách cụ thể."; html:859 (mặt trang) "luôn Chờ tốt hơn ở cả hai trạng thái; chưa chứng minh là tối ưu" | html:129: "Mẫu chuyển là một lần rút; quy luật sinh ra nó là hàm $p$."; cắt html:323, html:849; html:859 kết ở "luôn Chờ tốt hơn ở cả hai trạng thái" |
| nhẹ | L03R-01-01b, L03R-02-07b, L03R-04-05, L03R-05-09, L03R-06-01 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: chỉ dẫn điều hướng, tham chiếu tiến; dẫn Bài 02 bằng "Mục"). | html:28 "ở Bài 02 (ghi chú, Mục 2–4)"; html:296 "Số hạng tự do $2$ của hàng đầu sẽ xuất hiện lại trong phương trình Bellman tại pin cao."; html:468 "bổ đề tính Markov của phần tương lai ở mạch sau chứng minh …; mạch 6 sẽ cho $v_\pi(\mathrm H)=13/4$"; html:645 "Sơ đồ cập nhật (backup diagram) trong ghi chú bài giảng vẽ hai thứ tự này"; html:699 "bài toán phi mô hình thuộc Bài 05." | Dẫn Bài 02 bằng số hiệu (Định nghĩa 02.5, 02.12, 02.14, 02.16, Mệnh đề 02.13); cắt html:296; html:468: "Nghiệm $v_\pi(\mathrm H)=13/4$ nằm trong khoảng này"; html:699: "Bài toán dùng $p$ trực tiếp, nên là bài toán có mô hình." |
| nhẹ | L03R-06-07e, L03R-01-05, L03R-01-03, L03R-01-01d (ghi chú diễn giả) | Quy tắc (văn phong tác giả: từ giảm nhẹ, nhận xét bên lề, quy nguồn mơ hồ). | html:835 "nơi chính sách chọn đều thường đi ra ngoài" (note:1656 "với xác suất $1/4$ ở mỗi bước"); html:141 "Một robot thật có thể cần thêm thông tin, chẳng hạn vị trí, …"; html:117 "Một bước là một chu kỳ quyết định, không nhất thiết bằng nhau theo thời gian thực."; html:41 "một số tài liệu viết $R_t$" | html:835 theo note:1656; cắt html:141, html:117; html:41 nêu tên tài liệu hoặc cắt |
| nhẹ | L03R-06-07b (ghi chú diễn giả) | Lệch ghi chú: ghi chú cho phản ví dụ khi bỏ tập hữu hạn; deck thay bằng khẳng định không có trong ghi chú. | html:793 "Bỏ tập hữu hạn thì cần lập luận toán tử co của Bài 04."; note:1491 | "Bỏ tập hữu hạn: với $s\to s+1$, phần thưởng $0$, $\gamma=\tfrac12$, mọi $v(s)=c\,2^s$ thỏa hệ; tính duy nhất chỉ còn trong lớp hàm bị chặn." |
| nhẹ | L03R-03-02 (ghi chú diễn giả) | Quy tắc (không khẳng định quá giả thiết): với $T=\infty$, tổng có thể hữu hạn khi $\gamma=1$; $\gamma<1$ chỉ đủ khi phần thưởng bị chặn. | html:336 "với $T=\infty$, tổng chỉ hữu hạn khi $\gamma<1$"; note:472 "trường hợp $T=\infty$ chỉ dùng với $\gamma<1$" | "với $T=\infty$, định nghĩa chỉ dùng $\gamma<1$; khi đó phần thưởng bị chặn bảo đảm tổng hữu hạn" |
| nhẹ | L03R-01-01c | Lệch ghi chú (mục tiêu): deck rút gọn bỏ một phần năng lực của ghi chú. | html:50 so với note:8 "Phân loại nhiệm vụ có kết thúc … và nhiệm vụ tiếp diễn …, tính lùi lợi tức"; html:52 so với note:10 "bước dùng tính Markov và bước dùng tính dừng"; html:53 so với note:11 "nêu điều kiện để hệ có nghiệm duy nhất" | Thêm các vế còn thiếu, giữ trong trần 80 (hiện 63) |
| nhẹ | L03R-03-04, L03R-04-03, L03R-06-07b, L03R-06-07d | Quy tắc (tên tiếng Anh ở lần đầu). | html:346 "(trạng thái hấp thụ)"; html:427 "Chính sách Markov dừng"; html:790 $\lVert\cdot\rVert_\infty$ không tên; html:818 "khử Gauss"; note:479 "(absorbing state)", note:618 "(stationary Markov policy)", note:1419 "(max norm)", note:27 "(Gaussian elimination)" | Thêm bốn tên tiếng Anh |
| nhẹ | L03R-06-07c, L03R-07-02b | Quy tắc (nhãn được phép): "Tham số:" và "Giới hạn:" ngoài danh sách; "Khởi tạo" chỉ nằm trong ghi chú diễn giả. | html:804 "Tham số: dung sai $\eta>0$. Không lặp; …"; html:949 "Giới hạn: cần biết $p$; …" | html:804 chuyển vào "**Đầu vào:**", thêm "Khởi tạo $P_\pi,r_\pi\leftarrow0$" nếu còn chỗ; html:949 viết thành câu "Phương pháp cần biết $p$, …" |
| nhẹ | L03R-07-02 | Quy tắc (tối đa một dòng kết). | html:932 "nên Tìm vẫn kém Chờ $\tfrac1{16}$."; html:933 "Đổi phản hồi của hành động mà chính sách không dùng chỉ đổi giá trị của chính hành động đó." | Chuyển html:933 sang ghi chú diễn giả |
| nhẹ | L03R-03-01 | Quy tắc (mật độ): dấu chấm phẩy đặt trong KaTeX để bộ đếm không đếm 21 âm tiết; storyboard ghi rõ là mẹo cho bộ đếm. | html:318 "$1+1+\cdots=\infty;$"; storyboard:196 | Đưa dấu chấm phẩy ra ngoài, rút dòng còn ≤ 20 âm tiết (ví dụ bỏ "cho robot") |
| nhẹ | L03R-05-06b, L03R-06-07e, L03R-07-02b, L03R-06-00, L03R-07-00 (ghi chú diễn giả) | Quy tắc (độ dài ghi chú diễn giả): ba trang thường vượt 150 âm tiết, hai trang tiêu đề mạch vượt 100. | deck_check: 169, 175, 154; 102, 109 | Cắt các câu đã nêu ở các dòng trên |

**Đã kiểm, không lỗi (theo báo cáo, điều phối viên kiểm mẫu).** Cấu hình RevealJS, plugin cục bộ, footer, thứ tự CSS. Mở đầu đúng thứ tự (bìa có luận đề, hai trang "Tiên quyết và quy ước", mục tiêu, Nội dung 7 mục, Vấn đề trung tâm 5 dòng có điều kiện). Trang tiêu đề mạch: markup đúng, dòng dẫn 18–24 âm tiết "Muốn …, phải …", 4–5 từ khóa. Mạch kết luận đủ thành phần trừ bảng bài tập. Hành trình K1–K10 đủ bước; thuật toán có tính tay trước giả mã. Không trang nội dung nào vượt 60 âm tiết; các ngoại lệ dòng có trong storyboard. Storyboard đủ 72 mục. Mọi số hiệu khác trỏ đúng khối hiện tại (Định nghĩa 03.1–03.26, Nhận xét, Mệnh đề, Bổ đề 03.18–03.20, Định lý 03.21, 03.28, Hệ quả 03.24, Thuật toán 03.29, Ví dụ 03.1–03.17, Tình huống 03.1–03.2, Bài tập 03.1–03.8, 03.13). Bài trên lớp cho cùng kết quả với Bài tập 03.1–03.8, 03.13 của ghi chú; `exercises.md` không có bài trùng trang chiếu. Tính lại: lợi tức $\tfrac32$, $\tfrac74$; cận $6$; Bài tập 03.3 $\tfrac34$, $G_0\in[0,\tfrac32]$; kỳ vọng hai bước $\tfrac{21}8$; $v_\pi(\mathrm H)\in[\tfrac98,\tfrac{33}8]$; Tìm/Chờ/Sạc $\tfrac18,\tfrac54,1$; hệ Bellman $v_{\mathrm L}=\tfrac74$, $v_{\mathrm H}=\tfrac{13}4$; $q_\pi(\mathrm L,\cdot)=(\tfrac34,\tfrac{15}8,\tfrac{13}8)$, trung bình $\tfrac74$; $(I-\gamma P_\pi)^{-1}$ có $\det=\tfrac12$; $\gamma=1$ cho hệ vô nghiệm; Bài tập 03.8 $v_{\mathrm H}=\tfrac{10}3$; Bài tập 03.13 $q_\pi(\mathrm L,\mathrm{tim})=\tfrac{29}{16}$; lưới 5×5 tại A $8{,}789$. Ảnh chụp 07-03, 05-06b (rộng), 07-02b (hẹp): không tràn.

**Quyết định của điều phối viên:** **chấp nhận** báo cáo làm danh sách việc cần sửa, sau khi kiểm lại trên tệp gốc các phát hiện ghi ở mục "Điều phối viên kiểm lại". Mọi phát hiện ở trạng thái **mở**; các dòng "Đề nghị sửa ghi chú" chờ người dùng quyết định, không phải lỗi deck.

## Sửa deck theo bảng phát hiện 2026-11-13

**Vai trò.** Người sửa (editor) deck Bài 03 theo bảng phát hiện 2026-11-13 và quyết định của điều phối viên (`edit-decisions-2026-11-13.md`, G1–G11); `no-ai-slop` chế độ Edit, tự kiểm theo `eval.md`. Ghi tác tử (loại, mô hình, effort) do điều phối viên ghi từ lời gọi công cụ. Không commit.

**Phạm vi ghi.** `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html`; `planning/lec-03/{storyboard.md, outline.md, review-log.md}`. Không sửa `materials/`, CSS, SVG hay `index.html`.

**Kết quả.** 72 trang trước và sau, 7 mạch; không thêm, bỏ, tách hay gộp trang; mọi `data-slide-id` và chỉ số trang giữ nguyên, nên các liên kết `#/N/1` của `exercises.md` vẫn đúng. 37 trang có thay đổi (16 trang đổi mặt trang, còn lại chỉ đổi ghi chú diễn giả). `deck_check.py` sau sửa: 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`, 0 tràn khung; trang mục tiêu `01-01c` 79 âm tiết (trần 80); các trang gần trần: `07-02b` 61 (ngoại lệ trần 80 đã có trong storyboard), `06-07c` 55, `04-05` 53, `06-07b` 51. Bảng mật độ trước → sau ở `storyboard.md` mục 7. Lần sửa đầu của `06-06` làm trang tràn 34 px; đã rút dòng chuỗi Markov về một dòng và chuyển câu "$P_\pi$ là khối ứng với $\mathcal S$" sang ghi chú diễn giả, đo lại không tràn.

**Xuất xứ số liệu (chuyển từ ghi chú diễn giả, G6).** Robot thu gom lon theo Sutton và Barto (2018), ví dụ 3.3; các mức phần thưởng Tìm $2$, Chờ $1$, cứu hộ $-3$, Sạc $0$ do học phần chọn, hai tham số xác suất của ví dụ gốc chọn bằng $1/2$. Ví dụ phòng làm việc (Ví dụ 03.4, trang `01-06b`) và chính sách chia đều tại pin thấp (Ví dụ 03.9, trang `04-02`) do học phần dựng. Lưới 5×5 theo Sutton và Barto (2018), ví dụ 3.5 và hình 3.2. Số liệu CartPole ($324$ ô, $84{,}473$, $95{,}377$) lấy từ Tình huống 03.2 của ghi chú (notebook Bài 04).

**Tính lại các số mới hoặc đổi.**
- `06-07b` (ghi chú diễn giả): với $s\to s+1$, phần thưởng $0$, $\gamma=\tfrac12$: $v(s)=\tfrac12v(s+1)$, và $v(s)=c\,2^s$ cho $\tfrac12c\,2^{s+1}=c\,2^s$. Phần dư chuỗi Neumann: $v_\pi-\sum_{k<K}\gamma^kP_\pi^kr_\pi=\gamma^KP_\pi^Kv_\pi$, chuẩn cực đại $\le\gamma^K\lVert v_\pi\rVert_\infty$. $\det(I-\gamma P_\pi)=\tfrac9{16}-\tfrac1{16}=\tfrac12$; nghịch đảo $2\begin{pmatrix}3/4&1/4\\1/4&3/4\end{pmatrix}$ có hàng $(3/2,1/2)$, $(1/2,3/2)$; nhân với $(2,\tfrac12)$ được $(\tfrac{13}4,\tfrac74)$.
- `06-07d` (ghi chú diễn giả): phần dư bằng phân số: $r_\pi+\gamma P_\pi v=(2+\tfrac14\cdot5,\ \tfrac12+\tfrac14\cdot5)=(\tfrac{13}4,\tfrac74)=v$, phần dư $0$.
- `06-07e` (ghi chú diễn giả): ô góc có hai hướng ra ngoài, $r_\pi=2\cdot\tfrac14\cdot(-1)=-\tfrac12$; ô cạnh $-\tfrac14$; $\mathrm A'$ (hàng 5, cột 2) đi ra ngoài khi chọn hướng nam, xác suất $\tfrac14$. CartPole $84{,}473\approx84{,}5$, $95{,}377\approx95{,}4$.
- Các số khác trên các trang đã sửa không đổi; bảng `07-03` kiểm từng ô với bảng mạch ở đầu `exercises.md` (dòng 7–13).

**`no-ai-slop`.** Chế độ Edit trên mọi câu mặt trang và ghi chú diễn giả đã đổi; tự kiểm theo `eval.md`: không thêm khẳng định, không còn câu xuất xứ, câu tự nói trạng thái, chỉ dẫn điều hướng hay từ giảm nhẹ trong phần đã sửa (quét lại cả deck bằng `grep` các mẫu "sư phạm", "tự xây dựng", "bài không chứng minh", "chưa phải", "bản ghi", "Mục" của Bài 02, "Tham số:", "Giới hạn:"). Kết quả: đạt.

| phát hiện | xử lý | trang | ghi chú |
|---|---|---|---|
| nghiêm trọng: bảng `Mạch \| Bài tập` không khớp `exercises.md` | sửa | `07-03` | Bảng `Mạch \| Bài tập` chép đúng bảng mạch của `exercises.md`: "03.15–03.18; ghi chú: 03.6, 03.7, 03.11, 03.12" (mạch 5), "03.19; ghi chú: 03.8, 03.9, 03.14" (mạch 6), các mạch khác chỉ có bài của ghi chú. Bỏ cột thứ ba để giữ đúng dạng bảng của `exercises.md` |
| nghiêm trọng: ghi chú diễn giả mô tả tệp bài tập sai | sửa | `07-03` | Tệp gồm năm bài 03.15–03.19 lấy từ Sutton và Barto (2018), chương 3; 03.1–03.14 trong ghi chú, 03.1–03.8 và 03.13 trùng trang "Bài tập"; bỏ câu về 03.24; dòng nguồn trỏ tới tệp bài tập và ghi chú, bỏ "Bài tập tuần" |
| nghiêm trọng: ánh xạ mục tiêu → bài tập dẫn tới 03.20–03.25 | sửa | `01-01c` | Chép ánh xạ của ghi chú (dòng 7–11), tách "ghi chú" và "tệp bài tập"; bỏ quy ước "số trong ngoặc" |
| trung bình: thiếu lượng từ theo cách chọn hành động (M2, A5) | sửa | `01-06`, `02-04` | `01-06`: "nếu, với mọi cách chọn hành động chỉ dựa trên lịch sử," trong câu mở định nghĩa (không tách câu); `02-04`: "$p$ không đổi theo $t$ và theo cách chọn hành động" (dòng 20 âm tiết) |
| trung bình: lỗi G19, $v_\pi=\mathbb E_\pi[G_t\mid S_t=s]$ gán cho Bài 02 | sửa | `01-01b`, `04-00`, `04-02`, `04-05` | Hai dòng nhắc lại dùng $\mathbb E_\pi[G_0\mid S_0=s]$; `04-00` bỏ vế "định nghĩa trên quá trình xuất phát tại $s$"; `04-05`: "Sutton và Barto viết $\mathbb E_\pi[G_t\mid S_t=s]$…; khi $\Pr_\pi(S_t=s)>0$, hai cách viết cho cùng một số (Bổ đề 03.20(c))". `05-06` thêm điều kiện $\Pr_\pi(S_t=s)>0$ vào câu cuối |
| trung bình: "Tính Markov cho phép tách bước đầu" (M1) | sửa | `07-02b` | "Tính Markov cho phép thay kỳ vọng của phần còn lại sau bước đầu bằng $v_\pi(s')$" |
| trung bình: "bản ghi" thay cho "mẫu chuyển (transition)" | sửa | `01-04`, `02-02` | Thêm câu "Bộ bốn … là một mẫu chuyển (transition)" ở `01-04`; thay mọi "bản ghi" |
| trung bình: câu "chỉ hợp lệ khi hệ có nghiệm duy nhất" | sửa | `06-03` | "Phép khử cho thấy hệ hai ẩn này có đúng một nghiệm; với $n$ ẩn, tính duy nhất cần một lập luận chung." |
| trung bình: chuỗi Markov cảm sinh là $(\mathcal S,P_\pi)$ | sửa | `06-06` | Mặt trang: "dãy $S_0,S_1,\dots$ trên $\mathcal S^+$ khi tác tử theo $\pi$"; câu khối ma trận và trạng thái kết thúc hấp thụ ở ghi chú diễn giả (đặt trên mặt trang làm tràn khung) |
| trung bình: câu xuất xứ số liệu | sửa | `01-03`, `01-06b`, `04-02` | Cắt ba câu; `04-02` giữ "Quy tắc này cùng $\gamma=1/2$ được giữ cố định trong phần còn lại của bài."; xuất xứ ghi ở mục này |
| trung bình: "Phương trình chưa phải kết quả", hai bước thay vì ba | sửa | `05-02` | Ba bước theo ghi chú: tách lợi tức; lấy hai tầng kỳ vọng; chứng minh kỳ vọng phần còn lại bằng giá trị trạng thái kế tiếp |
| trung bình: kế hoạch còn dải bài tập cũ và lỗi G19 | sửa | storyboard `07-03`, outline | Outline mục 1 (G19, mục tiêu, ánh xạ), mục 9 (tệp bài tập), bảng thuật ngữ; storyboard: hàng mạch 4, các trang đã sửa, ngoại lệ mật độ, mục 7 mới |
| nhẹ: "phần dư 0"; bước 1 thiếu $0\le\gamma<1$ (M8) | sửa | `06-07d` | Bước 1 "Kiểm tra $0\le\gamma<1$; …"; ghi chú diễn giả "phần dư $0$ khi tính bằng phân số, cỡ $10^{-16}$ với số dấu phẩy động" |
| nhẹ: "bài không chứng minh" | sửa | `05-06b`, `06-07b`, `07-02b` | `05-06b`: dẫn Sutton và Barto cho trường hợp $\gamma=1$; `06-07b`: cắt vế, giữ nguồn §4.1; `07-02b`: cắt cả câu $\gamma=1$ (đã có ở `06-07b`) |
| nhẹ: nói điều văn bản "chưa"/"chỉ" làm | sửa | `01-04`, `03-01`, `06-08`, `06-08b` | `01-04`: "Mẫu chuyển là một lần rút; quy luật sinh ra nó là hàm $p$."; cắt câu ở `03-01`, `06-08`; `06-08b` kết ở "luôn Chờ tốt hơn ở cả hai trạng thái" |
| nhẹ: chỉ dẫn điều hướng, dẫn Bài 02 bằng "Mục" | sửa | `01-01b`, `02-07b`, `04-05`, `05-09`, `06-01` | `01-01b`, `03-01`: dẫn Định nghĩa 02.5, 02.8, 02.12, 02.14, 02.16, Mệnh đề 02.13; cắt câu tiến ở `02-07b`; `04-05`: "Nghiệm $v_\pi(\mathrm H)=13/4$ của hệ Bellman nằm trong khoảng này"; `05-09` bỏ "trong ghi chú bài giảng"; `06-01` cắt câu "phi mô hình thuộc Bài 05" (vế có mô hình đã có ở câu đầu), bỏ "thuộc Bài 04". Thêm: `04-08b` "Mạch 6 cho" → "Nghiệm của hệ Bellman cho"; `01-01c` bỏ "thuộc Bài 04" |
| nhẹ: từ giảm nhẹ, nhận xét bên lề, quy nguồn mơ hồ | sửa | `06-07e`, `01-05`, `01-03`, `01-01d` | `06-07e` theo ghi chú: "đi ra ngoài lưới với xác suất $1/4$ ở mỗi bước và nhận $-1$"; cắt câu ở `01-05`, `01-03`; `01-01d` cắt "một số tài liệu viết $R_t$" |
| nhẹ: thiếu phản ví dụ khi bỏ tập hữu hạn | sửa | `06-07b` | Phản ví dụ $s\to s+1$, $v(s)=c\,2^s$ theo ghi chú |
| nhẹ: "với $T=\infty$, tổng chỉ hữu hạn khi $\gamma<1$" | sửa | `03-02` | "định nghĩa chỉ dùng $\gamma<1$, và khi đó phần thưởng bị chặn bảo đảm tổng hữu hạn" |
| nhẹ: mục tiêu rút gọn bỏ phần năng lực của ghi chú | sửa | `01-01c` | Thêm phân loại nhiệm vụ, tính lùi lợi tức, $p(s'\mid s,a)$, $r(s,a)$, bước dùng tính dừng, điều kiện nghiệm duy nhất; 63 → 79 âm tiết, mỗi dòng ≤ 19 |
| nhẹ: thiếu tên tiếng Anh ở lần đầu | sửa | `03-04`, `04-03`, `06-07b`, `06-07d` | absorbing state, stationary Markov policy, max norm (mặt trang "Chứng minh."), Gaussian elimination; thêm "(control)" ở `06-01`, "(tolerance)" ở `06-07c`; bảng thuật ngữ của outline cập nhật |
| nhẹ: nhãn "Tham số:", "Giới hạn:" ngoài danh sách | sửa | `06-07c`, `07-02b` | `06-07c`: dung sai vào "Đầu vào:", dòng cuối "Khởi tạo $P_\pi\leftarrow0$, $r_\pi\leftarrow0$; không lặp, …"; `07-02b`: câu "Phương pháp cần biết $p$, tốn cỡ $n^3$ phép tính, …" |
| nhẹ: hai dòng kết | sửa | `07-02` | Câu "Đổi phản hồi của hành động mà chính sách không dùng…" chuyển sang ghi chú diễn giả |
| nhẹ: dấu chấm phẩy trong KaTeX để lách bộ đếm | sửa | `03-01` | Dấu chấm phẩy ra ngoài; "… cần quy ước chung cho chuỗi hữu hạn, vô hạn và cận của $G_t$." (18 âm tiết); storyboard bỏ mô tả mẹo |
| nhẹ: ghi chú diễn giả quá dài | sửa | `05-06b`, `06-07e`, `07-02b`, `06-00`, `07-00` | 169 → 137, 175 → 132, 154 → 133, 102 → 80, 109 → 88 âm tiết |

**Đề nghị sửa ghi chú.** Không có đề nghị mới từ đợt sửa này.

### Sửa sau kiểm lại

Theo bốn phát hiện nhẹ của điều phối viên; chỉ sửa ghi chú diễn giả. `deck_check` sau sửa: 0 lỗi console, trang, request, KaTeX, 0 tràn khung; ghi chú diễn giả `06-00` 80, `06-07b` 150, `06-07e` 147, `07-03` 125 âm tiết.

| phát hiện | xử lý | trang |
|---|---|---|
| nhẹ: "với nhiệm vụ có kết thúc, nghiệm tồn tại…" thiếu điều kiện $\gamma=1$ | sửa: "với nhiệm vụ có kết thúc và $\gamma=1$, nghiệm tồn tại và duy nhất khi …" | `06-07b` |
| nhẹ: mẫu dấu hai chấm ở câu CartPole; thiếu chính sách và nguồn chênh lệch (note:1681) | sửa: tách câu; "Với một chính sách cố định trên ô (tìm bằng phương pháp của Bài 04), trên $100$ lượt, …"; "Chênh lệch đến từ khoảng cách giữa MDP thay thế và quá trình thật, ở bước dùng bổ đề tính Markov của phần tương lai." Để giữ ≤ 150 âm tiết, câu bước 3 chỉ giữ $r_\pi$ ở ô cạnh và ô góc, "Giả thiết của định lý … thỏa với" rút thành "Định lý nghiệm duy nhất áp dụng với" | `06-07e` |
| nhẹ: câu ba vế nối bằng dấu chấm phẩy | sửa: tách thành ba câu, giữ nội dung | `06-00` |
| nhẹ: "Mục tiêu học tập và Hướng dẫn đọc thêm và tài liệu tham khảo" | sửa: "Mục tiêu học tập, Hướng dẫn đọc thêm và tài liệu tham khảo" | `07-03` |

### Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)

**Tác tử (theo lời gọi công cụ).**

| vai trò | loại | mô hình | effort | ghi tệp |
|---|---|---|---|---|
| rà soát chỉ đọc (bảng phát hiện) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |
| người sửa (deck, kế hoạch; tiếp tục bằng SendMessage cho vòng sửa sau kiểm lại) | `general-purpose` | `opus` (Opus 5.5) | `high` | có |
| kiểm lại chỉ đọc (vai trò A: độ chính xác toán và Học tăng cường; vai trò B: mạch, quy tắc deck, `no-ai-slop` Detect) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |

Quyết định chung của đợt: G1–G11, D01–D10 (tệp quyết định của điều phối viên trong thư mục nháp của phiên, chép tóm tắt ở mục sửa phía trên).

**Kiểm lại.** Kết luận "đạt": 25/25 phát hiện xử lý đúng; 4 phát hiện nhẹ mới trong ghi chú diễn giả (06-07b điều kiện $\gamma=1$, 06-07e mẫu dấu hai chấm, 06-00 câu ba vế, 07-03 dòng nguồn), đã sửa ở "Sửa sau kiểm lại". Cờ LINE20 của bìa 01-01 (22 âm tiết) không đổi trong đợt, ngoại lệ có ở storyboard:202.

**Kiểm định cuối của điều phối viên.** `deck_check` toàn deck: 72 trang, 0 lỗi console, lỗi trang, request lỗi, `.katex-error`, 0 tràn khung; cờ còn lại đều có ngoại lệ (01-01 bìa, 01-02 Nội dung 8 dòng, 06-07d 7 dòng, 07-02b 61 âm tiết, 7 dòng). 37 trang đổi, 16 đổi mặt trang; điều phối viên tự xem bảng ảnh hai cỡ: không tràn. Bảng 07-03 đối chiếu `exercises.md`. `git diff --check` sạch.

**Đề nghị sửa ghi chú (chờ người dùng quyết định; không sửa `materials/` trong đợt này).** Không có.

**Quyết định của điều phối viên:** **chấp nhận** deck và các tệp kế hoạch; mọi phát hiện `nghiêm trọng` và `trung bình` của bảng 2026-11-13 và của lượt kiểm lại đã xử lý; phát hiện không sửa có lý do ghi ở bảng xử lý.

---

# Dựng lại Bài 03 (2026-12-24, quy trình `planning/quy-trinh-dung-bai.md`, NT-RL-17)

Bài 03 chạy tự động hoàn toàn. Điều phối viên chốt mọi câu hỏi. Ranh giới với Bài 02 đã chốt: các khái niệm MDP hữu hạn, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02, nên Bài 03 chỉ nhắc lại rồi đi vào phương trình Bellman. Ví dụ chung là xe đua ba trạng thái (Ví dụ 02.1, CS188).

## G1: kế hoạch và phân tích nguồn

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 06:45 | người lập kế hoạch | general-purpose | opus | high | `planning/lec-03/outline.md` |
| 06:45 | người phân tích nguồn | general-purpose | opus | high | `scratchpad/lec03/phan-tich-nguon.md` |

**Phân tích nguồn** (bàn giao 06:50): Bài 03 dùng các trang pptx 28, 30–35, 41–48, 50, 54–58. Ba lỗi của nguồn:
- trang 47: ma trận sai hàng cuối;
- trang 44: chứng minh nhảy bước;
- trang 55: thiếu số, giá trị đúng là (0; −6).

Phương trình Bellman tối ưu không có trong pptx, chỉ có ở PDF Bài 04 cũ.

Xe đua: $\pi_1$ tối ưu với mọi $\gamma<1$, và $q_*=q_{\pi_1}$ khi $\gamma=\tfrac12$.

Kết luận: **chấp nhận**; đã chuyển cho người lập kế hoạch.

**Outline** (bàn giao 06:59): 681 dòng, đủ 8 mục.
- Kế hoạch: 7 mạch, 69 trang.
- Ghi chú: hiện có 18 549 từ `prose`; mục tiêu ≈ 12 600 từ cho phần chính và ≈ 1 950 từ cho Đọc thêm. Bỏ khoảng 7 700 từ trùng với Bài 02.
- Thêm phần tối ưu, lấy từ Sutton–Barto §3.6.
- Bổ đề 03.2 giữ nguyên các mục (a)–(d), vì có 90 chỗ ở Bài 04–11 dẫn tới nó.

Điều phối viên chấp nhận mọi KN của rủi ro 1–19; phần chốt ghi ở cuối outline. Kết luận: **chấp nhận**. Commit G1.

**Số liệu** (bàn giao 07:10): mọi con số của dàn ý đều khớp khi tính lại bằng `Fraction`. Có bốn điểm về cách viết: 0,673 thay 0,675; $6{,}7\cdot10^8$ thay $10^9$; ba chính sách suy biến khi $\gamma=1$; viết "miền" thay "đoạn". Bốn điểm này đã ghi vào bản giao việc cho người viết ghi chú. Kết luận: **chấp nhận**.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 07:02 | số liệu | general-purpose | opus | high | `scratchpad/lec03/so-lieu/` |
| 07:11 | người viết ghi chú | general-purpose | opus | high | `materials/lec-03/lecture-note.md` |
| 07:11 | người vẽ hình | general-purpose | opus | high | `img/lec-03/*.svg` |

**Hình** (bàn giao 07:14): 15 tệp trong `img/lec-03/`, cỡ chữ ≥ 16 px. Điều phối viên đã xem ảnh tổng hợp của 8 hình mới và tính lại các số trên hình:
- `policy-square`: bốn góc, điểm chọn đều (1,41; −4,94);
- `matrix-graph-pi1`: $P_{\pi_1}$, $r_{\pi_1}$;
- `gamma0-values`: giá trị khi $\gamma=0$;
- `one-step-tree`: 3,5 và 2,5.

Mọi số đều khớp. Hai hình ngoài dàn ý (`one-step-tree-slow`, `backup-mean-max`) được giữ. Các tệp `robot-*` cũ để G6 quyết. Kết luận: **chấp nhận**.

**Ghi chú v1** (bàn giao 07:28): 1 351 dòng. Phần chính 12 376 từ, Đọc thêm 1 095 từ, mã 294 từ. GC-RL-4 đạt.
- note_checks còn báo hai mục, đều chấp nhận:
  - GC28: các cụm danh từ thuật ngữ lặp lại;
  - GC25: 11 trích dẫn, thuộc các loại được phép.
- Người viết lệch dàn ý ở bốn chỗ, đều chấp nhận:
  - đường dẫn hình viết `img/lec-03/`;
  - Đọc thêm đặt trước tài liệu tham khảo, theo mẫu Bài 02;
  - không dùng `\tA` trong ghi chú;
  - viết $6{,}7\cdot10^8$.
- Số thứ tự bài tập củng cố không liền: chuyển cho vai mạch–liên kết xét.

Đóng băng ghi chú tại `frozen/lecture-note-v1.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 07:30 | sinh-vien, chuyen-gia, do-chinh-xac, phe-binh, mach-lien-ket (5 tác tử) | general-purpose | opus | high | `scratchpad/lec03/ra/<vai>.md` |

**Năm báo cáo rà** (bàn giao 07:36–07:42). Tổng số phát hiện, theo mức độ:

| Vai | Nghiêm trọng | Trung bình | Nhẹ |
|---|---|---|---|
| phe-binh | 3 | 11 | 17 |
| mach-lien-ket | 2 | 7 | 13 |
| chuyen-gia | 1 | 4 | 10 |
| do-chinh-xac | 1 | 2 | 13 |
| sinh-vien | 2 | 4 + 3 viewer | 15 + 2 viewer |

Không có phát hiện nào ở mức chặn bàn giao. Điều phối viên kiểm lại trên bản đóng băng các dòng 134, 500, 555, 712, 759, 810, 843, 908 và 1153; cả chín phát hiện đều đúng.

Quyết định: **chấp nhận** mọi phát hiện nội dung ở mức nghiêm trọng và trung bình (25 mục, ghi trong `scratchpad/lec03/quyet-dinh-ra-v1.md`). Có hai phát hiện về viewer được **chuyển sang đề xuất cho tác giả**, không sửa trong ghi chú:
- hình rộng tối thiểu 900 px và cuộn ngang: đây là lựa chọn có chủ ý của học phần, đặt từ commit adb055e;
- số phương trình đè lên công thức ở bề rộng 390 px: đây là lỗi của viewer.

Người viết ghi chú (cùng tác tử, tiếp tục bằng SendMessage) nhận vai biên tập lúc 07:45.

**Điều phối viên đo lỗi số hiệu phương trình đè lên công thức** (`.tag` chồng `.base`). Kết quả ở hai bề rộng:

| Bài | 390 px | 1280 px |
|---|---|---|
| 01 | 5/5 | 0 |
| 02 | 7/9 | 1 |
| 03 | 9/11 | 1 |

Lỗi xuất hiện ở cả ba bài, nên nguyên nhân nằm ở viewer chung chứ không ở ghi chú Bài 03. Việc sửa CSS cho toàn học phần ghi thành đề xuất trong de-xuat-tac-gia ở G6. Trường hợp đè ở 1280 px của Bài 03 được kiểm lại ở lần kiểm cuối.

**Ghi chú v2** (07:58).
- Lượt kiểm lại `do-chinh-xac`: cả 25 mục sửa đúng; 3 lỗi nhẹ mới, người biên tập đã sửa.
- Điều phối viên đọc ba dòng đã sửa (542, 983, 1286).
- Viewer ở 1280 px và 390 px: 0 `.katex-error`, 0 lỗi trang, 0 request lỗi, tải đủ 13/13 hình, không tràn ngang.
- Độ dài: phần chính 11 663, Đọc thêm 1 049, mã 353.
- Ý robot $q_*$ chuyển sang G3 (`chuyen-g3.md`).
- Kết luận: **chấp nhận**. Commit G2.

## G3 và G4 (chạy song song, mỗi vai ghi tệp riêng)

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 07:59 | người viết bài tập | general-purpose | opus | high | `materials/lec-03/exercises.md` |
| 08:00 | người viết storyboard | general-purpose | opus | high | `planning/lec-03/storyboard.md` |

**Bài tập v1** (bàn giao 08:11): 614 dòng, tám bài 03.7–03.14. Số liệu khớp, viewer sạch.

Điều phối viên chốt:
- **Đánh số lại theo mức:** chấp nhận; số tăng dần theo mức. Đã báo số mới cho người viết storyboard. Mục 7 của outline sửa ở G6 cho khớp.
- **Câu tự thêm trên xe đua** ở 03.9(b)(c), 03.10(b), 03.13(c): chấp nhận, theo tiền lệ 02.15(b). BT-RL-1 cho phép câu phụ trên ví dụ chung.
- **Ký hiệu robot:** dùng chữ đứng $\mathrm H,\mathrm L$ (VP-RL-5). Đoạn Đọc thêm của ghi chú sửa theo, gộp vào commit G3.
- **390 px, 35 công thức cuộn ngang:** chấp nhận, đây là giới hạn đã chấp nhận của học phần.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 08:14 | do-chinh-xac (bài tập) | general-purpose | opus | high | `ra/bt-do-chinh-xac.md` |
| 08:14 | sinh-vien (bài tập) | general-purpose | opus | high | `ra/bt-sinh-vien.md` |

**Hai báo cáo rà bài tập** (bàn giao 08:20 và 08:22):
- `sinh-vien`: 1 nghiêm trọng, 5 trung bình, 10 nhẹ.
- `do-chinh-xac`: 1 nghiêm trọng, 1 trung bình, 4 nhẹ.

Phát hiện nghiêm trọng chung của hai vai: lời giải 03.11 giải thích sai phần chênh 0,025. Phần chênh có hai nguồn: làm tròn chính ô giữa (0,673 → 0,7) góp khoảng +0,027, làm tròn các ô kề góp khoảng −0,002. Điều phối viên tính lại: $0{,}9\cdot(2{,}3+0{,}4-0{,}4+0{,}7)/4=0{,}675$; kết quả đúng.

Quyết định: **chấp nhận** mọi phát hiện nghiêm trọng và trung bình, kèm hai việc thêm:
- thêm một câu về tính dừng vào 03.7 (mục tiêu 2);
- mục tiêu 3 (giải hệ bằng tay và bằng mã) đã có Bài tập củng cố 03.2–03.4 của ghi chú, nên `exercises.md` không cần thêm bài riêng.

Người viết bài tập sửa (SendMessage, 08:23).

**Bài tập v2** (08:28). Kiểm lại vai `do-chinh-xac`: các đoạn đã đổi đều đúng. Cả 7 phát hiện cũ ở mức nghiêm trọng và trung bình đã sửa đúng. Còn 1 điểm nhẹ ở 03.13: phép kiểm lỗi thứ hai chỉ có tác dụng khi $\gamma>0$. Điểm này chấp nhận, không sửa.

Điều phối viên mở viewer:
- 1280 px: 0 `.katex-error`, 0 công thức tràn, 0 lỗi trang, 0 request lỗi.
- 390 px: 35 công thức cuộn ngang; đây là giới hạn đã chấp nhận.

Ký hiệu robot trong Đọc thêm của ghi chú đã chuyển sang chữ đứng; đã đọc diff, nội dung không đổi.

Kết luận: **chấp nhận**. Commit G3, gồm `exercises.md` và đoạn ký hiệu trong ghi chú.

**Storyboard v1** (bàn giao 08:41): 1 375 dòng, 69 trang. Số trang theo mạch: 9 / 11 / 10 / 10 / 7 / 12 / 10; tổng 120 phút. Người viết ghi 9 chỗ lệch dàn ý ở mục 7 của storyboard.

Điều phối viên chốt:
- **03.14:** chuyển về cuối mạch 6 (mạch nội dung cuối), theo luật cố định, NT-RL-14 bước 10 và TB32, giống Bài 02 (02.21 đặt ở cuối mạch 6). Sửa sau vòng 1.
- **`L03-4-07` (Hội tụ) 42/50:** chấp nhận. Cờ SYLL40 là dương tính giả, vì deck_lint thiếu nhóm trang này.
- **Ba trang có 5 ký hiệu inline:** sửa về ≤ 4 (TB11).
- **`L03-6-11` gộp các câu (c)–(e):** chấp nhận.

Đóng băng storyboard tại `frozen/storyboard-v1.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 08:43 | chấm storyboard vòng 1 (toàn bài + 7 mạch; run_review.sh, claude -p, MAXJ=2) | Claude CLI | opus | high | `nhan-xet-*-storyboard-*-vong1.md` |
| 08:44 | cổng NT storyboard (chỉ đọc) | general-purpose | opus | high | `ra/cong-nt-v1.md` |

**G5b, hình cho deck** (bàn giao 08:53): 7 hình mới cho deck, 5 hình sửa màu (cạnh "nhanh" không còn dùng màu gạch). Điều phối viên đã xem ảnh tổng hợp 6 hình và tính lại các số trên hình:
- $q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$;
- lưới 5×5 khớp Sutton–Barto Hình 3.2.

Hình lưới là số liệu chép từ sách, nên trên trang chiếu phải ghi nguồn (GC25). Điểm này đưa vào bản giao việc cho người viết deck. Kết luận: **chấp nhận**.

**Cổng NT v1** (bàn giao 09:00): **không qua**. Có 5 lỗi nghiêm trọng:
- N1: 11 trang vượt trần;
- N2: trung vị 34;
- N3: `1-09` viết sai rằng chính sách luôn nhanh không dùng được chuỗi hình học; điều phối viên tính lại ra $-\tfrac23$;
- N4: `6-02` thiếu các thành phần NT31;
- N5: tiêu đề trang bảng không khớp trần 60.

Có thêm 11 lỗi trung bình. Kết luận: **yêu cầu sửa**; quyết định ghi trong `scratchpad/lec03/quyet-dinh-cong-nt-v1.md`.

Người viết storyboard sửa trên bản sao `scratchpad/lec03/sb-work/storyboard.md`, để vòng 1 tiếp tục đọc bản repo không đổi. Các phát hiện của vòng 1 sẽ gộp vào lượt sửa này khi vòng 1 xong.

**Vòng chấm storyboard 1** (xong 09:16; bảng dưới ghi điểm thấp nhất / cao nhất của mỗi phần):

| Phần | Thấp nhất | Cao nhất |
|---|---|---|
| toàn bài | 7,5 | 8,0 |
| mạch 1 | 7,0 | 8,0 |
| mạch 2 | 7,0 | 8,0 |
| mạch 3 | 7,0 | 8,0 |
| mạch 4 | 7,0 | 8,0 |
| mạch 5 | 7,0 | 7,5 |
| mạch 6 | 7,0 | 8,0 |
| mạch 7 | 7,5 | 8,0 |

Chưa phần nào đạt điều kiện dừng. Tiêu chí thấp nhất là "Mạch dẫn dắt".

Điều phối viên chốt cách xử lý trong `scratchpad/lec03/quyet-dinh-sb-v1.md` và giao người viết storyboard, gộp với lượt sửa theo cổng NT đang chạy trên bản sao. Điều phối viên kiểm bảng xử lý, nhất là các mục bị bác bỏ.

**Storyboard v2** (bàn giao 09:38). Người viết sửa theo cổng NT và vòng chấm 1, trên bản sao, rồi điều phối viên chép vào repo.
- Mật độ: trung vị 30; 0 trang vượt trần; mọi trang ≤ 4 ký hiệu nội dòng; 0 DUPNOTE.
- Bảng xử lý (`sb-xu-ly-v1.md`, `sb-xu-ly-vong1.md`): 95 điểm trừ, gồm 55 sửa trọn, 23 sửa một phần, 16 bác bỏ, 1 không cần sửa.
- Điều phối viên đọc 20 dòng bác bỏ. Lý do bác bỏ đều nằm trong ba nhóm: trần mật độ (thêm hình thì trần hạ xuống 30), không thêm trang khi không có trang cắt bù, ghi chú không phát biểu.
- Câu "Lưu ý: $\gamma=1$, hệ vẫn có nghiệm duy nhất khi lượt chắc chắn kết thúc" khớp ghi chú dòng 482 (phạm vi của Định lý 03.10, có nguồn), không mở rộng giả thiết.
- Thứ tự trong mạch 3, 4, 6 thay đổi. Mạch 3 còn 9 trang, mạch 4 lên 11 trang; tổng vẫn 69 trang.
- Các câu hỏi cho tác giả T1–T10 chuyển sang de-xuat-tac-gia ở G6.

Kết luận: **chấp nhận**. Chạy vòng chấm 2.

## Dừng theo yêu cầu của tác giả (09:50)

Tác giả yêu cầu: "Ý tôi là ko chấm gì nữa cả, sửa chữa nào commit được thì commit rồi dừng". Điều phối viên đã làm như sau:
- **Dừng vòng chấm 2.** Hai báo cáo đã xong (toàn bài 8,0–8,5; mạch 1 7,5–8,5) được giữ lại. Các báo cáo mạch 2–7 đang chạy dở bị hủy.
- **Commit những gì đã kiểm và chấp nhận:**
  - storyboard v2 (69 trang);
  - 23 hình trong `img/lec-03/`. Ghi chú 48a762f đã dẫn tới các hình này nhưng hình chưa được commit;
  - các báo cáo vòng 1, vòng 2 và review-log.
- **Chưa làm:** deck HTML (G5) và G6. Deck Bài 03 cũ giữ nguyên.

## Tiếp tục không chấm điểm (09:58)

Tác giả viết: "Hãy tiếp tục làm". Yêu cầu này đến sau yêu cầu "ko chấm gì nữa cả" (nhật ký yêu cầu, hàng 77–78).

Từ đây đợt dựng lại chạy tiếp nhưng không còn vòng chấm storyboard hay deck nào. Các kiểm sau vẫn giữ:
- rà độ chính xác;
- kiểm máy;
- kiểm bằng trình duyệt.

## G5: deck

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 09:59 | người viết deck | general-purpose | opus | high | `lecture-03-qua-trinh-quyet-dinh-markov.html` |

## Tiếp tục với đầy đủ quy trình chấm (10:03)

Tác giả viết: "Không vẫn thực hiện đầy đủ quy trình chấm" (nhật ký yêu cầu, hàng 79). Từ đây chạy lại đầy đủ quy trình chấm theo runbook.

- Người viết deck vừa khởi động lúc 09:59 đã được dừng; tệp deck chưa đổi.
- Vòng chấm storyboard 2 chạy tiếp cho mạch 2–7. Phần toàn bài và mạch 1 đã có báo cáo vòng 2 trên cùng bản v2 (`cmp` khớp với `frozen/storyboard-v2.md`).

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 10:03 | chấm storyboard vòng 2, mạch 2–7 (run_review.sh, claude -p, MAXJ=2) | Claude CLI | opus | high | `nhan-xet-*-storyboard-mach{2..7}-*-vong2.md` |

**Vòng chấm storyboard 2** (xong lúc 10:20).

| Phần | Điểm |
|---|---|
| Toàn bài | 8,0–8,5 (đứng điểm lần 1) |
| Mạch 1 | 7,5–8,5 |
| Mạch 2 | 7,5–8,5 |
| Mạch 3 | 7,5–8,5 |
| Mạch 4 | 7,0–8,5 (đứng điểm lần 1) |
| Mạch 5 | 8,0–8,5 |
| Mạch 6 | 8,0–8,5 |
| Mạch 7 | 7,5–9,0 |

Quyết định xử lý ghi trong `scratchpad/lec03/quyet-dinh-sb-v2.md`. Mạch 4 và phần toàn bài phải đổi chiến lược. Người viết storyboard sửa thẳng trên bản repo, vì không còn vòng chấm nào đang chạy.

**Storyboard v3** (bàn giao 10:44). Người viết sửa theo vòng 2:
- Mật độ: trung vị 30, 0 trang vượt trần, mọi trang ≤ 4 ký hiệu nội dòng, tổng 69 trang.
- Mạch 4 dựng lại quanh bảng vết khử ẩn cho $\pi_1$, mỗi bước là một fragment.
- 95 điểm trừ: 63 sửa, 26 bác bỏ, 2 chuyển thành câu hỏi cho tác giả. Các câu hỏi cho tác giả mới là T11–T15.

Điều phối viên đọc các dòng bác bỏ vì trung vị. Mỗi dòng đều có số âm tiết cụ thể và cho thấy trang sẽ vượt 30; lý do hợp lệ. Kết luận: **chấp nhận**.

Việc tiếp theo:
- Chạy vòng chấm 3 từ 10:45.
- Người vẽ hình vẽ 7 hình mới song song (tiếp tục bằng SendMessage).

**Hình cho storyboard v3** (bàn giao 10:58): 7 hình mới, 5 bản deck, 6 bộ lớp hiện dần. Điều phối viên xem ảnh tổng hợp và tính lại các số trên hình:
- `state-dist-steps`: phân phối 5/8, 1/4, 1/8; phần thưởng −0,19.
- `bellman-max-kink`: nghiệm 3,5; giá trị 2,75; điểm gãy 6,5.
- `value-plane-gamma0`: bốn đỉnh.
- `matrix-graph-pinh`: tổng các hàng là 1 và 0.

Mọi số đều đúng. Kết luận: **chấp nhận**.

**Vòng chấm storyboard 3** (xong 11:20):

| Phần | Điểm | Ghi chú |
|---|---|---|
| Toàn bài | 8,5–9,0 | đứng điểm |
| Mạch 1 | 8,0–8,5 | đứng điểm |
| Mạch 2 | 8,0–8,5 | đứng điểm |
| Mạch 3 | 8,0–9,0 | |
| Mạch 4 | 8,0–9,0 | |
| Mạch 5 | 8,5–9,0 | |
| Mạch 6 | 8,5 | đứng điểm |
| Mạch 7 | 8,5–9,0 | |

Mỗi phần đã chấm đủ 3 vòng, là số vòng tối đa của storyboard theo runbook. Vì vậy làm một lượt sửa gọn theo vòng 3, rồi commit G4 và sang G5. Quyết định ghi trong `scratchpad/lec03/quyet-dinh-sb-v3.md`.

**Storyboard v4, lượt sửa gọn sau vòng 3** (bàn giao 11:33):
- Mật độ: trung vị 30, 0 trang vượt trần, 0 trang quá 4 ký hiệu nội dòng, tổng 69 trang.
- Điểm trừ: 70 mục. Đã sửa 36, bác bỏ 18 (phần lớn vì mật độ), chờ sửa nhãn hình ở G5 9 mục, chuyển tác giả 6 mục (T16–T18), ngoài phạm vi 1 mục.

Kết luận: **chấp nhận**. **G4 xong.** Các tiêu chí chưa đạt 9 được ghi vào de-xuat-tac-gia ở G6. Commit G4: storyboard v4, các báo cáo vòng 2–3, các hình mới của bản 3.

Người vẽ hình sửa 9 nhãn hình song song với người viết deck. Hai tác tử ghi hai nhóm tệp khác nhau.

## G5: deck (đầy đủ quy trình chấm)

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 11:36 | người viết deck | general-purpose | opus | high | `lecture-03-qua-trinh-quyet-dinh-markov.html` |
| 11:36 | người vẽ hình: sửa 9 nhãn theo vòng 3 (tiếp tục) | general-purpose | opus | high | `img/lec-03/` |

**Nhãn hình theo vòng 3** (bàn giao 11:44; sửa ba chỗ chồng lúc 11:49): đã sửa 11 hình, giữ nguyên tên tệp. Điều phối viên xem ảnh tổng hợp 4 hình và yêu cầu sửa ba chỗ chồng chữ; người vẽ hình đã sửa. Kết luận: **chấp nhận**.

**Bản nháp deck v1** (bàn giao 12:02):
- 69 trang; số trang của 7 mạch: 9/11/9/11/7/14/8.
- Kiểm máy (người viết đã chạy): order_check đạt 9/9; deck_lint trung vị 30; trình duyệt cả 69 trang ở hai cỡ: 0 lỗi; footer_check và formula_overflow rỗng.

Điều phối viên xét lỗi NOTECOPY ở `L03-1-04`. Dòng bị báo là tên mạch 5 trên trang Nội dung. Trang Nội dung bắt buộc ghi đúng tên mạch; đây không phải câu chép từ ghi diễn giả. Kết luận: **bác bỏ**, coi là báo sai.

Hai lệch so với storyboard: bỏ cột "tổng hàng" ở `L03-4-04` vì hình đã thể hiện (theo NT30), và xếp lại hai cột ở 3 trang. Kết luận: **chấp nhận**.

Việc giao tiếp:
- Hình `chapter-structure-summary`: nhãn mũi tên đè lên huy hiệu. Giao người vẽ hình sửa.
- Mạch của bài 03.14 trong `exercises.md`: xử lý ở G6.

Việc chạy song song trên bản đông cứng `frozen/deck-v1.html`:

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 12:04 | chấm deck vòng 1, mạch 1–7 (run_review.sh, claude -p, MAXJ=2) | Claude CLI | opus | high | `nhan-xet-*-mach{1..7}-*-vong1.md` |
| 12:04 | rà độ chính xác toán và thuật toán của deck | general-purpose | opus | high | `scratchpad/lec03/ra/deck-chinh-xac-v1.md` |

**Hình `chapter-structure-summary`** (12:06): đã dời các nhãn đè lên huy hiệu. Người vẽ hình đã chụp ảnh kiểm lại. Kết luận: **chấp nhận**.

**Rà độ chính xác deck v1** (bàn giao 12:12). Báo cáo: `scratchpad/lec03/ra/deck-chinh-xac-v1.md`. Kết quả: 0 chặn bàn giao, 0 nghiêm trọng, 1 trung bình, 9 nhẹ. Không có lỗi số; mọi số đã kiểm lại bằng phân số đúng.

- Mục trung bình ở `L03-6-02`: trang thiếu giả định. Ghi chú bài giảng, dòng 858, ghi rõ giả định có một chính sách đạt $v_*$ ở mọi trạng thái kế. Kết luận: **chấp nhận**.
- 9 mục nhẹ: **chấp nhận**. Riêng 03.14 nằm ở mạch 6 hay mạch 7: giữ mạch 6 theo storyboard và sửa `exercises.md` ở G6.

Các mục này gộp với kết quả chấm vòng 1 rồi giao cho người biên tập.

**Chấm deck vòng 1** (xong lúc 12:35):

| Mạch | Điểm |
|---|---|
| 1 | 7,5–8,0 |
| 2 | 8,0–8,5 |
| 3 | 7,5–8,5 |
| 4 | 7,5–8,0 |
| 5 | 7,0–8,0 |
| 6 | 7,5–8,5 |
| 7 | 7,5–8,5 |

Quyết định ghi trong `scratchpad/lec03/quyet-dinh-deck-v1.md`. Tên thủ tục viết hoa nối gạch là quy ước của ghi chú bài giảng (LẬP-HỆ 11 lần, GIẢI-TUYẾN-TÍNH 10 lần, ĐÁNH-GIÁ-GIẢI-HỆ 6 lần) nên giữ nguyên.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 12:39 | người biên tập deck: người viết deck, tiếp tục bằng SendMessage | general-purpose | opus | high | deck, storyboard |

**Hình theo vòng chấm deck 1** (bàn giao 12:58): 9 hình mới (A1–A9) và 12 hình sửa (B1–B12). Điều phối viên xem ảnh tổng hợp 6 hình và tính lại các số:
- Neumann: 2 + 0,75 + 0,375 + … = 3,5.
- Co rút: $Px = 0{,}2$, $\gamma Px = 0{,}1$.
- $\gamma = 1$, luôn nhanh: $v = (-6;\,-10)$.
- Cây $q$: 2,75 và 3,5.

Các số này đều đúng. Riêng tổng ≈ 2,09 của `loss-per-step` giao cho vòng rà độ chính xác lại. Kết luận: **chấp nhận**.

**Deck v2, sửa theo vòng chấm 1** (bàn giao 13:11).
- Đề xuất: sửa 61 mục cùng 10 mục của báo cáo rà độ chính xác; bác 12 mục, có lý do (luật P1, VP10, tràn khung, NT15).
- Trang đã đổi: 52.
- Kiểm máy, điều phối viên chạy lại: deck_lint trung vị 30, chỉ còn mục NOTECOPY đã bác ở vòng trước; deck có 69 trang; mọi hình được dẫn đều có tệp.
- Kết luận: **chấp nhận** để chấm vòng 2.

Chạy song song trên `frozen/deck-v2.html`:

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 13:11 | chấm deck vòng 2, mạch 1–7 | Claude CLI | opus | high | `nhan-xet-claude-mach*-vong2.md` |
| 13:11 | rà lại độ chính xác 52 trang đã đổi (tiếp tục) | general-purpose | opus | high | `ra/deck-chinh-xac-v2.md` |

**Rà lại độ chính xác deck v2** (bàn giao 13:16): 0 chặn bàn giao, 0 nghiêm trọng, 0 trung bình, 5 nhẹ. Hình `loss-per-step` đúng: tổng 71/34 ≈ 2,09.

Kết luận: **chấp nhận**. Bốn mục nhẹ được gộp vào lượt sửa sau vòng 2:
- ghi chú diễn giả ở 2-03;
- văn bản thay thế (alt) ở 3-05 thiếu dấu "…";
- ngưỡng ở 4-05;
- $h_1$ trên hình two-histories.

Mục 03.14 ở mạch 6 hay mạch 7 đã quyết từ trước: sửa `exercises.md` ở G6.

**Chấm deck vòng 2** (xong 13:35):

| Mạch | Điểm |
|---|---|
| 1 | 8,5–9,0 |
| 2 | 8,5–9,0 |
| 3 | 8,5 |
| 4 | 8,0–8,5 |
| 5 | 8,0–8,5 |
| 6 | 8,5 |
| 7 | 8,0–9,0 |

Mạch 7 đứng điểm lần 1 nên đổi chiến lược (xem bổ sung trong tệp quyết định). Quyết định ghi trong `scratchpad/lec03/quyet-dinh-deck-v2.md`. Người biên tập sửa cả theo vòng 2 lẫn 4 mục nhẹ của lượt rà độ chính xác v2 (tiếp tục bằng SendMessage, 13:38).

**Hình theo vòng chấm deck 2** (13:51): 4 hình mới (A10–A13) và 16 hình sửa (B13–B28). Điều phối viên tính lại các số:
- gauss-uniform: $I-\tfrac12P$ = (5/8, −1/8; −1/8, 7/8); vế phải (1,5; −4,5); sau khử 17/20 và −4,2; nghiệm 24/17 và −84/17.
- q-vs-v: $q(\mathrm M,\cdot)$ = (2/3; −2/3), $q(\mathrm N,\cdot)$ = (−5/3; −10).

Các số đều đúng. Kết luận: **chấp nhận**. Riêng `q-vs-v-bars` còn 3 chỗ chồng nhãn; giao người vẽ hình sửa.

**`q-vs-v-bars`** (13:51): đã sửa 3 chỗ chồng nhãn. Kết luận: **chấp nhận**.

**Rà lại độ chính xác deck v3** (bàn giao 14:03): không có lỗi số; còn 4 mục nhẹ. Cả 4 mục của vòng 2 đã sửa đúng; mạch 7 khớp ghi chú bài giảng. Kết luận: **chấp nhận** cả 4 mục mới, giao người biên tập sửa trước khi commit chu kỳ 1.

Điều phối viên kiểm thêm trên trình duyệt:
- Cả 69 trang ở 1600×900 và 390×844: 0 lỗi console, 0 request hỏng, 0 `.katex-error`, không tràn khung.
- Chữ trong hình: hai trang dưới 15 px trong khung 1280×720 (3-06 khoảng 13,9 px; 4-06 khoảng 14,9 px). Đã sửa bằng cách nới hình: 3-06 rộng 451 px, chữ khoảng 16,5 px; 4-06 rộng 564 px. Đo lại không còn hình nào dưới 15 px.
- Trang 7-05: đổi câu dẫn theo mẫu của khoá, "Câu hỏi: trả lời và nêu kết quả đã dùng."

**Chu kỳ 1 của deck xong** (14:05): commit deck v4, gồm v3 cộng 3 chỗ sửa theo kiểm trình duyệt và 4 mục nhẹ của lượt rà độ chính xác v3. Commit gồm cả các hình và các báo cáo chấm vòng 1–2. Chu kỳ 2 bắt đầu bằng vòng chấm 3 trên bản v4.

| 14:05 | chấm deck vòng 3, mạch 1–7 (chu kỳ 2) | Claude CLI | opus | high | `nhan-xet-claude-mach*-vong3.md` |

**Chấm deck vòng 3** (xong 14:35). Mạch 1–6 được 8,5–9,0, trừ mạch 4 được 8,0–8,5. Mạch 1–6 đứng điểm lần 1. Mạch 7 tăng lên 8,5–9,0, không đứng điểm.

Đổi chiến lược: mỗi tiêu chí dưới 9 sửa đúng chỗ hổng trong phần kể lại của người chấm. Quyết định ghi trong `scratchpad/lec03/quyet-dinh-deck-v3.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:38 | người biên tập deck theo vòng 3 (tiếp tục) | general-purpose | opus | high | deck, storyboard |

**Hình theo vòng chấm deck 3** (14:48): hình mới A14 và các hình sửa B29–B39. Điều phối viên xem ảnh tổng hợp 4 hình.
- Số đều khớp: $v(\mathrm M)=2+1{,}5(\tfrac12+\tfrac14+\dots)=3{,}5$; các cột mất mát tách theo Mát/Nóng, tổng ≈ 2,09.
- Màu cam #D35400 dùng cho chỗ còn hở, có chú giải trên hình. Màu này khác màu gạch #B15A2B của phần thưởng.
- Kết luận: **chấp nhận**.

**Deck v5, sửa theo vòng 3 với chiến lược mới** (bàn giao 14:55).
- Mỗi tiêu chí dưới 9 được sửa đúng một chỗ hổng.
- Mạch 4 gắn phần dư với sai số qua đồng nhất $v-r-\gamma Pv=A(v-v_\pi)$. Điều phối viên kiểm lại: đúng, vì $A=I-\gamma P$ và $Av_\pi=r$.
- Thêm trang L03-3-09 "Ý tưởng chứng minh: chuỗi Neumann"; deck nay 70 trang.

Kiểm máy, do điều phối viên chạy:
- deck_lint: trung vị 30, chỉ còn mục NOTECOPY đã bác.
- Trình duyệt: 70/70 trang ở cả hai cỡ, 0 lỗi, không tràn.

Kết luận: **chấp nhận**.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 14:55 | chấm deck vòng 4, mạch 1–7 | Claude CLI | opus | high | `nhan-xet-claude-mach*-vong4.md` |
| 14:55 | rà lại độ chính xác deck v5 (tiếp tục) | general-purpose | opus | high | `ra/deck-chinh-xac-v5.md` |

**Rà độ chính xác deck v5** (bàn giao 14:57):
- Mọi số đúng.
- Còn 1 mục nhẹ: trang 3-07 thiếu "đường chéo khác 0".
- Kết luận: **chấp nhận**. Mục này gộp vào lượt sửa sau vòng 4.

**Chấm deck vòng 4** (xong 15:20):
- Mạch 1, 2, 5: **đạt điều kiện dừng**, mọi tiêu chí 9,0.
- Mạch 3, 4, 6, 7: 8,5–9,0, đứng điểm lần 2.

Theo runbook: làm một lượt sửa gọn rồi dừng. Quyết định ghi trong `scratchpad/lec03/quyet-dinh-deck-v4.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 15:22 | người biên tập: lượt sửa gọn mạch 3, 4, 6, 7 (tiếp tục) | general-purpose | opus | high | deck, storyboard |
| 15:23 | đồng bộ G6: exercises.md, outline §7, câu ở ghi chú Bài 02, tham chiếu 03.k ở Bài 04–11 | general-purpose | opus | high | các tệp tài liệu (không đụng deck) |

**Rà độ chính xác deck v6** (bàn giao 15:36): 0 phát hiện. Kiểm lại ví dụ $K=3$ ở 3-09 (3,125 + ⅛·3 = 3,5, chặn 0,4375) và $u=(0{,}375;\,6{,}25)$ ở 6-06. Điều phối viên kiểm trình duyệt: 70/70 trang ở hai cỡ, 0 lỗi.

**G5 xong.**
- Mạch 1, 2, 5 đạt điều kiện dừng.
- Mạch 3, 4, 6, 7 dừng sau hai lần đứng điểm và một lượt sửa gọn.

**G6 xong.**
- Tài liệu đã đồng bộ ở 9 commit, từ 503401d đến f473fa7.
- Thẻ trang chỉ mục đổi tên thành "Phương trình Bellman".
- Đề xuất cho tác giả ghi ở `de-xuat-tac-gia-2026-12-24.md`.

**Bài 03 XONG.**
