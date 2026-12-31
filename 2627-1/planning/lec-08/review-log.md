# Nhật ký rà soát Bài 08

## Kiểm kê

Nguồn có 36 trang, không có tài liệu bài tập hoặc code demo đi kèm. Bản đích có 34 trang chính, ba trang bài tập dọc và tám SVG vẽ lại. Tuyến cốt lõi dài 110 phút; phần optimizer chi tiết là 10 phút linh hoạt. Không dùng ảnh raster hay tài nguyên mạng.

## Phản biện nguồn và quyết định ban đầu

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa / quyết định |
|---|---|---|---|---|
| chặn bàn giao | `L08-06` | Cận mẫu dạng bảng được gắn với GLIE chung nhưng thiếu mô hình lấy mẫu, chuẩn sai số và xác suất thành công. | Nguồn tr. 8–9. | Bỏ công thức khỏi phần chính; chỉ giữ nhận xét quy mô. |
| chặn bàn giao | `L08-06` | Cận theo $d$ không suy ra từ giả thiết riêng $Q^*$ biểu diễn tuyến tính. | Nguồn tr. 10–11. | Bỏ công thức; ghi cần cấu trúc MDP tuyến tính, bao phủ và thuật toán cụ thể. |
| nghiêm trọng | `L08-04`, `L08-12`, `L08-17` | Chỉ số chuyển tiếp và phần thưởng không nhất quán. | Nguồn tr. 4–5, 19–21. | Dùng duy nhất $(O_t,A_t,R_{t+1},O_{t+1},Z_{t+1},U_{t+1})$. |
| nghiêm trọng | `L08-10`, `L08-17`, `L08-19` | Nguồn không nói rõ dừng gradient qua đích bootstrap. | Nguồn tr. 16, 20–22, 34. | Dùng $\operatorname{sg}(y)$ và detach/no-grad trong giả mã. |
| nghiêm trọng | `L08-09`, `L08-12`, `L08-17` | Nguồn không phân biệt kết thúc MDP với cắt ngắn. | Nguồn tr. 21, 34. | Dùng hai cờ; chỉ $Z$ che bootstrap theo quy ước nhiệm vụ tiếp diễn. |
| nghiêm trọng | `L08-07`, `L08-20` | Giao diện mạng lúc nhận $(s,a)$, lúc xuất vector hành động. | Nguồn tr. 14–17, 35. | Chốt đầu vào quan sát, đầu ra $\mathbb R^{|\mathcal A|}$ và phép gather. |
| nghiêm trọng | `L08-27`–`L08-30` | Replay và target network dễ bị hiểu là giải quyết hội tụ. | Nguồn tr. 12–13, 29–34. | Nói rõ hai kỹ thuật giảm bất ổn thực nghiệm, không loại bỏ deadly triad. |
| trung bình | `L08-13`–`L08-14`, `L08-28` | “Phá vỡ tương quan” và ngụ ý i.i.d. quá mạnh. | Nguồn tr. 19, 30, 32. | Đổi thành giảm tương quan ngắn hạn; nêu phân phối buffer vẫn thay đổi. |
| trung bình | `L08-16` | “Cập nhật thường xuyên” mâu thuẫn với mục tiêu giữ mạng cố định. | Nguồn tr. 19, 33. | Giữ $\theta^-$ cố định trong $C$ bước rồi sao chép. |
| trung bình | `L08-22`–`L08-26` | Phần optimizer quá dài và có khẳng định thắng chung. | Nguồn tr. 23–28. | Gộp còn năm trang ngắn; so sánh có điều kiện. |
| trung bình | `L08-24`–`L08-25` | RMSprop/Adam thiếu quy ước tọa độ; mẫu số Adam sai chuẩn đã chọn. | Nguồn tr. 25–26. | Nêu khởi tạo, phép toán tọa độ và dùng $\sqrt{\hat v}+\epsilon_{\mathrm{opt}}$. |
| trung bình | `L08-31`–`L08-32` | Bốn khung được gọi là trạng thái như thể chắc chắn Markov. | Nguồn tr. 35. | Gọi là lịch sử quan sát ngắn; không bảo đảm Markov. |

## Sai khác có chủ ý so với nguồn

1. Bỏ hai công thức độ phức tạp mẫu ở tr. 9 và 11 khỏi phần chính vì thiếu thiết lập định lý và có nguy cơ bị hiểu như kết quả chung.
2. Chuẩn hóa giao diện DQN thành mạng nhận quan sát và xuất vector cho hành động rời rạc hữu hạn.
3. Bổ sung mặt nạ kết thúc, cờ cắt ngắn và dừng gradient.
4. Tách replay khỏi mạng mục tiêu; dùng “giảm tương quan” và “làm chậm đích”, không dùng “loại bỏ” hay “bảo đảm”.
5. Gộp phần optimizer, sửa công thức và hạ mức các nhận xét thực nghiệm.
6. Gọi bốn khung Atari là lịch sử quan sát ngắn, không phải trạng thái Markov được bảo đảm.
7. Thêm ba bài tập dọc từ chính công thức và giả mã nguồn; không tạo code demo.

## Kiểm tra số

Với $|B|=2$, $\gamma=0{,}9$:

$$
y=(4{,}6,-2),\qquad \delta=(1{,}5,-0{,}5).
$$

$$
L=\frac{1{,}5^2+(-0{,}5)^2}{2}=1{,}25,
\qquad \frac{\partial L}{\partial(q_1,q_2)}=(-1{,}5,0{,}5).
$$

Mẫu kết thúc có giá trị bootstrap 100 nhưng giá trị này bị mặt nạ loại bỏ.

## Trạng thái

Bản nháp đã qua kiểm định storyboard, bốn vòng rà soát độc lập và vòng chỉnh sửa hợp nhất. Bản này còn cần rà lại toán học phần đã đổi và kiểm định cuối trước khi bàn giao.

## Kiểm định storyboard và quyết định chỉnh sửa

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa / quyết định |
|---|---|---|---|---|
| nghiêm trọng | `L08-07`–`L08-08` | $\theta^-$ xuất hiện trong đích trước khi hai mạng và phép khởi tạo được thiết lập. | Bản nháp chỉ gọi $Q_{\theta^-}$ là mạng mục tiêu tại `L08-08`; vai trò đầy đủ đến `L08-15` mới xuất hiện. | Đã đưa giao diện hai mạng và $\theta^-\leftarrow\theta$ vào `L08-07`; `L08-08` chỉ dùng ký hiệu sau bước này. `L08-15` trở thành cầu nối hai đường tính trước loss hoàn chỉnh. |
| nghiêm trọng | `L08-10`, `L08-17`, `L08-19`, `L08-20`, `L08-29` | Chỉ số thời gian và chỉ số batch bị trộn, nên $R_{i+1}$ và $O_{i+1}$ có thể bị hiểu là mẫu kế tiếp trong batch. | Schema thời gian dùng $t+1$, nhưng batch không có thứ tự thời gian theo chỉ số $i$. | Đã chốt batch $\{(O_i,A_i,R_i,O'_i,Z_i,U_i)\}_{i=1}^b$ và cập nhật loss, giả mã, tensor, ví dụ mục tiêu di động, outline và ghi chú tác giả. |
| nghiêm trọng | `L08-27`–`L08-29` | Mạch cũ có thể khiến người học hiểu đồng bộ mạng mục tiêu tạo ra mục tiêu di động. | Nguyên nhân là bootstrap từ hàm giá trị đang được học; mạng mục tiêu chỉ giữ tham số tạo đích cố định theo đoạn. | Đã sửa quan hệ nhân quả ở tiêu đề, nội dung và notes; công thức `L08-29` chỉ minh họa độ nhảy tại mốc đồng bộ. |
| trung bình | `storyboard.md` | Chu trình trọng tâm chưa nêu đủ sáu bước, dữ kiện truyền, sản phẩm học tập và lý do gộp/không áp dụng. | Bảng cũ chỉ gắn một vài nhãn chu trình cho cả cụm. | Đã thêm năm bảng chu trình sáu bước; mỗi hàng có mã, đầu vào, sản phẩm và quyết định gộp. Optimizer có chu trình rút gọn với lý do rõ. |
| trung bình | `L08-20`–`L08-21` | Hợp đồng tensor còn chung chung và chưa áp dụng vào Atari trước bước kiểm tra. | Bản nháp dùng $[b,c,h,w]$, trong khi ứng dụng nguồn dùng lịch sử bốn khung. | Đã đổi `L08-20` thành batch Atari $[b,4,h,w]$, sửa SVG và giữ `L08-21` làm kiểm tra dấu gradient ngay sau đó. |
| trung bình | `L08-22`–`L08-26` | Phần optimizer chiếm 17 phút dù chỉ là công cụ phụ. | Mục tiêu bài là DQN, replay, mạng mục tiêu và bất ổn. | Đã phân tuyến 7 phút cốt lõi cộng 10 phút linh hoạt; `L08-23`–`L08-25` là phần có thể rút. Tổng phần cốt lõi còn 110 phút. |
| trung bình | `L08-25` | Công thức Adam chứa chuỗi `,quad` thay vì lệnh khoảng trắng KaTeX. | Biểu thức đầu của Adam trong bản nháp. | Đã sửa thành `,\quad`. |
| trung bình | `X03` | Câu hỏi yêu cầu “số seed” cụ thể dù nguồn và ngân sách thí nghiệm không xác định. | Bài chỉ yêu cầu thiết kế ablation, không chạy code. | Đã đổi thành cách tổng hợp qua các lần chạy độc lập và báo độ phân tán; không ép một con số. |

Sau các thay đổi, đã rà lại từng trang bị sửa và hai trang lân cận theo mạch: `L08-03`–`L08-10`, `L08-13`–`L08-21`, `L08-22`–`L08-31`, `X01`–`X03`. Số trang và thứ tự vật lý không đổi: 34 trang chính và ba trang dọc.

## Kiểm tra kỹ thuật của bản nháp đầu

- 34 mã trang chính và ba mã bài tập duy nhất; 37 khối ghi chú và 37 mục storyboard; độ sâu `<section>` lớn nhất là 2.
- KaTeX chế độ nghiêm ngặt đọc 132 biểu thức, không có lỗi phân tích.
- Tám SVG hợp lệ khi đọc bằng trình phân tích XML, có `role="img"`, `title`, `desc`; nhãn nhỏ nhất là 30 px.
- HTML và tám SVG trả HTTP 200 tại cổng 8765; mọi tài nguyên cốt lõi là cục bộ.
- Không có ảnh raster, URL mạng trong HTML, mã trang, nhãn phân tuyến hoặc thời lượng lộ trên mặt trang và ghi chú.
- Cỡ chữ hiệu dụng của bảng, giả mã và khối code ít nhất khoảng 0,76 em theo CSS; cần xác nhận tràn trang bằng vòng rà trực quan sau chỉnh sửa.
- `xmllint` không có trong môi trường; kiểm tra cú pháp SVG dùng `xml.etree.ElementTree` thay thế.

## Kiểm tra kỹ thuật sau chỉnh sửa storyboard

- Giữ nguyên 34 mã trang chính và ba mã bài tập; cả 37 mã đều duy nhất, có 37 khối ghi chú, độ sâu `<section>` lớn nhất là 2.
- KaTeX chế độ nghiêm ngặt đọc 136 biểu thức sau chỉnh sửa, không có lỗi phân tích; công thức Adam dùng `\quad` hợp lệ.
- Tám SVG đọc được bằng `xml.etree.ElementTree`, có `role="img"`, `title`, `desc`; `tensor-contract.svg` đã đổi sang batch Atari $[b,4,h,w]$.
- HTML và tám SVG trả HTTP 200 tại cổng 8765; không có tài sản raster hoặc URL mạng trong HTML.
- Quét phần hiển thị và notes sau khi bỏ thuộc tính `data-slide-id`: không có mã trang, thời lượng hay nhãn phân tuyến bị lộ.
- Các tệp Markdown chỉ dùng dấu đô-la cho công thức nội dòng và công thức khối.

## Hợp nhất bốn báo cáo độc lập

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa / quyết định |
|---|---|---|---|---|
| nghiêm trọng | `L08-12`, `L08-18`, `X02` | Môi trường tự reset có thể làm replay lưu quan sát đầu của episode mới thay cho quan sát cuối của chuyển tiếp. | Schema cũ chỉ nói reset, không xử lý `final_observation`. | Đã yêu cầu lấy final observation trước reset; `X02` nêu rõ giả thiết và kiểm riêng lỗi này. |
| nghiêm trọng | `L08-12`, `L08-17`, `X02` | Mặt nạ không thể suy ra máy móc từ tên cờ API; nó phải theo kết thúc của MDP đang mô hình hóa. | `terminated` và `truncated` phụ thuộc semantics của wrapper và nhiệm vụ. | Đã định nghĩa $Z$ là kết thúc của MDP mô hình hóa, $U$ là cắt ngắn ngoài mô hình; chỉ $Z$ che bootstrap trong quy ước đã chọn. |
| nghiêm trọng | `L08-18`–`L08-19` | Giả mã thiếu warmup replay, tần suất tối ưu và hai đồng hồ môi trường/tối ưu. | Điều kiện cũ chỉ là $|\mathcal D|\ge b$. | Đã thêm $N_{\mathrm{start}}$, $F$, $t$, $k_{\mathrm{opt}}$; bản đơn giản có thể chọn $F=1$ nhưng vẫn phải warmup. |
| nghiêm trọng | `L08-16`, `L08-19` | Thời điểm đồng bộ cứng chưa xác định rõ trước hay sau bước cập nhật. | Câu “sau mỗi $C$ bước” còn mơ hồ. | Đã chốt thứ tự: cập nhật $\theta$, tăng $k_{\mathrm{opt}}$, rồi kiểm tra $k_{\mathrm{opt}}\bmod C=0$. |
| nghiêm trọng | `L08-10`, `dqn-computation-graph.svg` | Đồ thị cũ ghi mạng online “chọn a”, dễ lẫn với hành động lưu trong batch. | Loss phải dùng $A_i$ của chuyển tiếp replay. | Đã vẽ batch $A_i$ đi vào nút gather; gradient chỉ qua $q_i=Q_\theta(O_i,A_i)$. |
| nghiêm trọng | `L08-20`, `tensor-contract.svg` | Hợp đồng tensor thiếu $O'$, mạng mục tiêu, max, $U$, kiểu dữ liệu và thiết bị. | Bản cũ chỉ có nhánh online và gather. | Đã vẽ hai nhánh online/target, gather/max, $R,Z,U$; mặt trang ghi shape, dtype, device và quy tắc một hành động mỗi hàng. |
| nghiêm trọng | `L08-07`, `L08-27`–`L08-30` | Nguyên nhân mục tiêu di động xuất hiện sau giải pháp, còn cầu nối tới deadly triad chưa rõ. | Mạch cũ giải thích target network trước phản ví dụ một mạng. | Đã đưa phản ví dụ vào `L08-07`; `L08-27` ánh xạ hai biểu hiện bất ổn sang xấp xỉ hàm, bootstrap và dữ liệu khác chính sách. |
| trung bình | `L08-04`–`L08-05`, `L08-13` | Giải thích khác chính sách chưa nêu vì sao Q-learning không cần importance sampling và chưa tách hai nguồn lệch hành vi. | Có cả khám phá hiện tại và dữ liệu từ hành vi cũ trong replay. | Đã gọi đúng phép tối ưu Bellman; giải thích phép cực đại không phải kỳ vọng hành động, và nêu hai nguồn mismatch. |
| trung bình | `L08-04`, `L08-13`, `L08-16`, `L08-18`, `L08-22`–`L08-25` | Miền, kiểu và ý nghĩa của nhiều siêu tham số chưa được khai báo trước khi dùng. | Thiếu miền của $\gamma,\eta,\rho,\beta$, epsilon và kiểu của $b,N,C,F,t,k_{\mathrm{opt}}$. | Đã khai báo tại lần dùng đầu và bổ sung bảng ký hiệu trong outline; tách $t$, $k_{\mathrm{opt}}$, $j$. |
| trung bình | `L08-10`, `L08-14`, `L08-20`, `X03` | MSE, i.i.d., detach, gather và ablation xuất hiện bằng tiếng Anh trước khi giải nghĩa. | Các thuật ngữ hiện trên mặt trang hoặc notes. | Đã viết đầy đủ tiếng Việt ở lần đầu, giữ dạng tiếng Anh trong ngoặc khi cần nối với code. |
| trung bình | `L08-10`, `L08-17` | MSE bị diễn đạt như yêu cầu của nguồn hoặc DQN. | DQN có thể dùng Huber trong thực hành. | Đã ghi MSE là lựa chọn của bài để thống nhất phép tính; Huber chỉ nằm trong notes như lựa chọn khác. |
| trung bình | `L08-22`–`L08-26` | Điều hướng optimizer chưa thể hiện nhánh ngang cốt lõi và nhánh dọc tùy chọn. | Cả năm trang nằm trong cùng một cột dọc. | Đã tách `L08-26` sang section ngang mới; `L08-23`–`L08-25` vẫn là nhánh dọc dưới `L08-22`. Số mã không đổi. |
| trung bình | `L08-31` | Pipeline Atari thiếu hành động/phần thưởng và dễ bị hiểu là đặc tả tái lập. | Nguồn chỉ cho mô tả kiến trúc mức cao. | Đã thêm $A_t$, $R_{t+1}$ và tuyên bố rõ đây chỉ là giao diện tối thiểu. |
| trung bình | `X02`, `X03` | Bài sửa code mới có hai lỗi; bài ablation chưa nói cách giữ số lần chạy công bằng. | Hai bài chưa đủ kiểm semantics và nhiễu thực nghiệm. | `X02` nay có bốn lỗi; `X03` yêu cầu định trước cùng số lần chạy hoặc kế hoạch seed cho mọi nhánh nhưng không ép một con số khi thiếu ngân sách. |
| trung bình | tám SVG | Nhãn 30 px còn nhỏ và một số sơ đồ dùng nhiều khoảng trống. | Kiểm kê SVG sau bản nháp. | Đã tăng nhãn lên tối thiểu 34 px, tiêu đề nhóm lên 36 px; hai đồ thị tính toán được bố trí lại gọn hơn. |
| nhẹ | `note-for-author.md` | Overestimation liên quan DQN nhưng không đủ thời lượng và nguồn để mở thành cụm mới. | Phạm vi hiện tại dừng ở DQN cơ bản và bất ổn. | Chỉ ghi lưu ý cho tác giả; không thêm lên slide. |

Sau thay đổi cấu trúc optimizer, đã rà `L08-20`–`L08-28` và các trang lân cận. Sau thay đổi mục tiêu di động, đã rà `L08-04`–`L08-10` và `L08-27`–`L08-31`. Số mã vẫn là 34 trang chính và ba bài tập.

## Kiểm tra kỹ thuật sau vòng hợp nhất

- 37 mã duy nhất, 37 khối notes và 37 hàng storyboard theo cùng thứ tự; độ sâu section lớn nhất là 2.
- Điều hướng optimizer tạo một cột dọc `L08-22`–`L08-25`, sau đó `L08-26` ở vị trí ngang kế tiếp. Tổng số trang không đổi.
- KaTeX nghiêm ngặt đọc 166 biểu thức sau rà toán học, không có lỗi phân tích.
- Tám SVG hợp lệ, có `role="img"`, `title`, `desc`; cỡ nhãn khai báo nhỏ nhất là 34 px.
- Pseudocode dùng cỡ hiệu dụng khoảng $0{,}82\times0{,}94=0{,}7708$ em; bảng khoảng $0{,}82\times0{,}93=0{,}7626$ em.
- HTML và tám SVG trả HTTP 200 tại cổng 8765; không có raster hoặc URL mạng trong HTML.
- Quét phần hiển thị và notes không thấy mã trang, thời lượng, nhãn tuyến hoặc chỉ dẫn điều phối. Markdown chỉ dùng dấu đô-la cho công thức.
- Chưa xác nhận tràn trang bằng trình duyệt đồ họa trong vòng sửa này; kiểm định trực quan cuối vẫn bắt buộc.

## Rà lại toán học sau chỉnh sửa

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa / quyết định |
|---|---|---|---|---|
| trung bình | `L08-04` | Quy tắc cập nhật dùng $\alpha_t$ nhưng chưa khai báo miền; ghi chú hội tụ chưa gắn Robbins–Monro theo từng cặp. | Công thức cập nhật Q-learning dạng bảng. | Đã thêm $\alpha_t>0$ trên mặt trang; notes giới hạn phát biểu hội tụ bằng điều kiện Robbins–Monro theo từng cặp trạng thái–hành động và giả thiết thăm. |
| trung bình | `L08-04`, `L08-18` | Miền $\gamma\in[0,1]$ thiếu điều kiện cho trường hợp $\gamma=1$. | Với nhiệm vụ tiếp diễn, return có thể không hữu hạn khi không chiết khấu. | Giữ $\gamma\in[0,1]$ nhưng nêu rõ $\gamma=1$ chỉ dùng khi episode kết thúc thích hợp và return hữu hạn; nhiệm vụ tiếp diễn dùng $\gamma<1$. |

Tác tử rà toán xác nhận PASS sau hai sửa cuối; không còn lỗi từ mức trung bình trở lên.

## Vòng rà soát độc lập hiện tại và lượt writer

- Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider OpenRouter.
- Phạm vi thực thi: chỉ sửa ba tệp planning (`outline.md`, `storyboard.md`, `review-log.md`); không sửa HTML hay tệp khác.
- Năm báo cáo độc lập đều chạy bằng `openrouter-mcp-reviewer`, không có worker ghi tệp:
  1. Góc nhìn sinh viên: yêu cầu khởi tạo $O_0$, tách bước dừng khỏi điều kiện tối ưu, làm rõ final observation và hai đồng hồ.
  2. Chuyên gia Học tăng cường: xác nhận phạm vi DQN; yêu cầu nối giả mã với vòng huấn luyện, làm rõ autoreset và ký hiệu $j/k_{\mathrm{opt}}$.
  3. Độ chính xác toán học và thuật toán: kiểm lại đích $y$, MSE, gradient, mặt nạ, giả mã và optimizer; không phát hiện lỗi từ mức trung bình trở lên.
  4. Phản biện học thuật và giảng dạy: yêu cầu báo trước nguồn batch tại `L08-10`, thêm đáp án ví dụ `L08-09`, và nói rõ thời điểm kiểm $t\bmod F$.
  5. Kết nối và mạch viết: xác nhận bảy mạch sau khi gộp hai section đầu; yêu cầu bổ sung câu nối tại các ranh giới và ghi đúng vai trò vào–ra trong storyboard.
- Writer HTML và writer planning chạy tuần tự, có phạm vi tệp không trùng nhau. Cả hai dùng `requested_model=observed_model=z-ai/glm-5.3-flash`, provider OpenRouter.
- Quyết định chấp nhận/từ chối:
  - Chấp nhận: gộp hai section đầu thành M1; ghi X01–X03 là 30 phút chữa bài ngoài 120 phút chính.
  - Chấp nhận: thêm truy nguyên bốn trang bổ sung và lý do bỏ câu hỏi tr.36 vào outline.
  - Chấp nhận: bản đồ bảy mạch và ghi chú trang dùng chung trong storyboard.
  - Từ chối: tách `L08-18`/`L08-19`/`L08-20` (chưa có bằng chứng tràn từ render); đổi vị trí `X03`; thêm câu hỏi mới lên mặt trang.
- Hai dương tính giả cần ghi nhận:
  1. "120 phút chính + 30 phút chữa bài" là đúng yêu cầu, không phải vượt giờ; 30 phút chữa bài nằm ngoài 120 phút chính.
  2. `L08-20`/`L08-21` và `X01`/`X03` không phải trang mồ côi; chúng là bổ sung truy nguyên từ công thức/tensor/kiểm tra, nhưng outline cần ghi rõ truy nguyên này (đã ghi).
- Chưa tuyên bố render, HTTP hoặc Codex Slides ở lượt writer này; các kiểm tra đó thuộc vòng sau.

## Kiểm định cuối của điều phối viên

- 37 mã trang duy nhất, 37 khối ghi chú và 37 mục storyboard; đúng bảy `<section>` ngoài, độ sâu lớn nhất là 2. Các range vật lý khớp outline và storyboard.
- RevealMath/KaTeX dựng toàn bộ công thức ở cả hai lượt render, không có lỗi console hoặc lỗi trang.
- Tám SVG hợp lệ về XML, có `role="img"`, `title`, `desc`; nhãn nhỏ nhất là 34 px.
- Máy chủ tối thiểu chỉ chứa Bài 08 và thư viện cục bộ trả HTTP 200 cho HTML, CSS, RevealJS, KaTeX, phông cục bộ và tám SVG tại `127.0.0.1:8765`. Lệnh `python3 -m reloadserver 8765` không chạy được vì mô-đun `reloadserver` không có trong môi trường; dùng `python3 -m http.server 8765 --bind 127.0.0.1` thay thế.
- Chromium headless duyệt đủ 37 trang ở $1280\times720$ và $800\times600$, tạo 74 ảnh chụp; không có lỗi tài nguyên. Điều hướng bàn phím xuống, lên và sang phải đi đúng `L08-02`, `L08-01`, `L08-07`.
- Bộ dò hình học báo mười dương tính giả ở H1 và hộp KaTeX; đối chiếu montage và ảnh gốc xác nhận không có chữ, công thức hoặc hình bị cắt. Đã kiểm riêng `L08-18`–`L08-20`, `X02`, `L08-33`, `X03`.
- Không có ảnh raster, tài nguyên mạng cốt lõi, mã trang, nhãn phân tuyến hoặc thời lượng lộ trên mặt trang và ghi chú.
- Cỡ chữ hiệu dụng của giả mã là khoảng 0,77 em và của bảng là khoảng 0,76 em.
- Nhánh optimizer có độ sâu dọc một cấp và có thể bỏ qua bằng điều hướng ngang sau trang tổng quan.
- Tự kiểm theo `no-ai-slop/eval.md`: giữ nội dung nguồn, không thêm số liệu hoặc mệnh đề mới; không còn từ cấm, lời dẫn rỗng, câu hỏi tu từ, phô trương, kết giả hoặc nhịp câu máy móc trong nội dung hiển thị và notes.
- Rà mạch theo Quill khi không có `quill.json`: bảy mạch tiến từ bảng Q đến hợp đồng DQN; thuật ngữ, ký hiệu $O,A,R,Z,U,\theta,\theta^-$ và hai đồng hồ được truyền liên tục; không tạo `quill.json`.
- Ba lần yêu cầu tái kiểm định OpenRouter sau chỉnh sửa giả mã/mạch đều dừng ở `api_transport_error` trước khi model nhận prompt. Không ghi các lượt này là PASS; điều phối viên đã tự kiểm lại thứ tự bước 1–10, mặt nạ, autoreset, fallback `final_observation=None`, $t\bmod F$ và phạm vi bước dừng.

Codex Slides không thể đồng bộ bản hiện tại. Runtime đi kèm đang chạy Node.js 18.19.1 trong khi skill yêu cầu Node.js 20 trở lên; API Design Files lỗi `ReferenceError: File is not defined`. Vì vậy không tuyên bố năm Design Files khớp bản hiện tại và không tuyên bố đã duyệt bằng Codex Browser. Kiểm định trực quan RevealJS cục bộ ở hai khung đã hoàn tất như trên.

## Giai đoạn I — lecture note độc lập

- Writer bản đầu dùng `requested_model=observed_model=z-ai/glm-5.3-flash`,
  provider OpenRouter, profile `write/20/900/32000`. Worker ghi 43.217 byte ở
  vòng 3 và hoàn tất vòng 4 sau 303,643 giây. Lượt trước đó với sáu tệp đầu vào
  và timeout 600 giây đã dừng đúng ngưỡng; bản chạy lại chỉ nhận ba tệp đã cô lập.
- Năm reviewer chỉ đọc chạy song song bằng `review/8/600/12000`. Hai vai sinh
  viên và mạch viết dùng GLM; ba vai chuyên gia Học tăng cường, toán–thuật toán
  và phản biện sư phạm dùng DeepSeek. Tất cả trả đúng model yêu cầu, model quan
  sát và provider OpenRouter; không có lỗi chặn bàn giao hoặc nghiêm trọng.
- Đã xử lý các góp ý có căn cứ: sửa câu về phép sao lưu lệch chính sách; thống
  nhất bộ sáu thành phần và ký hiệu quan sát; đưa hợp đồng tensor về đúng mạch;
  tách thời lượng để bảy mạch cộng đúng 120 phút mà không tính đôi; nối đích hồi
  quy với mặt nạ kết thúc; làm rõ đạo hàm theo đầu ra và gradient theo tham số;
  mô tả điều kiện dùng `final_observation`; sửa mở–kết thành sáu điểm kiểm tra.
- Không áp dụng gợi ý thêm kết quả CartPole, giả thiết hội tụ mới hoặc khẳng định
  thực nghiệm ngoài nguồn. Công thức cận mẫu thiếu thiết lập đã được bỏ hoàn
  toàn; chỉ giữ cảnh báo về phạm vi giả thiết.
- Tự kiểm theo `no-ai-slop/eval.md`: bỏ lời dẫn quy trình, tiêu đề thừa, nhịp câu
  quảng bá và các công thức không đủ căn cứ. Rà mạch theo Quill mà không tạo
  `quill.json`: 15 chủ đề thuộc đủ bốn nhóm, bảy mạch tiến từ Q-learning dạng
  bảng đến giao diện DQN, vòng huấn luyện, bất ổn và Atari.
- Material viewer được kiểm trên bản sao tối thiểu không chứa `.env`: 15 mã chủ
  đề duy nhất và không hiển thị, 278 biểu thức KaTeX, ba bài tập, ba gợi ý, ba
  lời giải, không lỗi console và không tràn ngang ở 1280×720 hay 390×844.
- Cổng 8765 đang bị tiến trình khác chiếm; lượt viewer riêng dùng cổng 18765.
  Kiểm định deck Bài 08 tại cổng 8765 đã được ghi ở mục trên. Codex Slides vẫn
  không khả dụng do giới hạn Node.js đã nêu.
- Tái kiểm toán–thuật toán bằng DeepSeek trả PASS. Tái kiểm mạch bằng GLM phát
  hiện topic-05 ở mạch 3 phụ thuộc topic-04 từng bị xếp ở mạch 4; đã chuyển
  topic-04 về mạch 3 và cân lại mạch 3/4 thành 29/24 phút, tổng vẫn là 120 phút.
- Tái kiểm hẹp lần cuối bằng GLM xác nhận PASS: 15 chủ đề xuất hiện đúng một mạch,
  quan hệ topic-04 → topic-05 → topic-06 đúng thứ tự và tổng thời lượng là 120 phút.

## Đồng bộ lecture note → deck

- Reader kế hoạch dùng `requested_model=observed_model=deepseek/deepseek-v3.2`,
  provider OpenRouter, profile `plan/12/600/16000`; hoàn tất vòng 8 sau 264,68 giây.
- Writer HTML dùng `requested_model=observed_model=z-ai/glm-5.3-flash`, provider
  OpenRouter, profile `write/20/900/32000`; ghi 42.620 byte ở vòng 3 và hoàn tất
  vòng 4 sau 329,885 giây. Worker chỉ sửa tệp HTML đã giao.
- Đã gắn đúng một `data-note-topic-id` cho cả 37 trang có `data-slide-id`; đủ 15
  chủ đề của note. Bổ sung notes về giới hạn replay, giới hạn bộ tối ưu, đối chiếu
  giả mã nguồn và ba hướng thảo luận; không đổi mặt trang, thứ tự, SVG hoặc CSS.
- Outline và storyboard ghi bảng ánh xạ hai chiều. Bài tập được gắn với chủ đề
  chi phối trực tiếp: `X01` → topic-09, `X02` → topic-05, `X03` → topic-15.
- Reviewer mạch phát hiện hai lỗi trung bình: cầu nối topic-13 đứng sau vấn đề
  topic-01 và `L08-02` bị gắn nhầm topic-15. Đã chuyển `L08-04`–`L08-05` lên
  trước `L08-03`, gắn `L08-02` vào topic-01 và sửa câu nối ở notes.
- Lượt writer sắp xếp cấu trúc nhận một phản hồi `finish_reason=error`, sau đó
  kết thúc mà không gọi công cụ ghi và tuyên bố sai rằng thứ tự đã đạt. Điều phối
  viên không chấp nhận kết quả này; kiểm tra chuỗi ID cho thấy M2/M3 vẫn sai.
- Điều phối viên sắp lại M2/M3 theo đặc tả đã duyệt. Phép di chuyển theo dòng làm
  lộ `X02` là khối nhiều dòng; kiểm định tĩnh phát hiện thiếu một notes và số
  section ngoài giảm. `X02` được khôi phục nguyên vẹn từ `HEAD`, giữ thêm thuộc
  tính ánh xạ. Sau sửa: 37 ID duy nhất, 37 notes, 7 section ngoài.
- Lượt rà mạch tiếp theo yêu cầu đưa toàn bộ bất ổn trước bộ tối ưu vì giả định
  mã topic phải tăng tuần tự. Không áp dụng: note và deck đều chủ ý dùng mạch
  “bộ tối ưu phụ trợ → quay lại bất ổn cấu trúc”, đã có câu nối ở `L08-26`.
  Đề xuất cục bộ hợp lệ được áp dụng: chuyển `L08-28` (tương quan/replay,
  topic-07) lên trước `L08-27`–`L08-30` (tổng hợp topic-12).
- Tái rà toàn mạch phát hiện `L08-15` quay lại topic-08 sau `X01` và `L08-21`
  quay lại topic-09 sau topic-11. Đã nhóm lại M3 thành hai đường tính → loss →
  bài tính/kiểm tra → vòng DQN → tensor → đồng bộ → bài sửa lỗi. Không đổi nội
  dung hay mã trang.
- Tái kiểm mạch cuối bằng GLM trả PASS sau khi nhóm lại M3. Kiểm định tĩnh xác
  nhận 37 ID duy nhất, 37 ánh xạ, đủ 15 topic, 37 notes, 7 section ngoài, không
  thiếu tài sản, không raster và không URL tài sản ngoài.
- `python3 -m reloadserver 8765` tiếp tục không khả dụng vì thiếu mô-đun. Fallback
  `python3 -m http.server 8765 --bind 127.0.0.1` chạy trên bản sao tối thiểu không
  chứa `.env`; mọi tài sản trả HTTP 200. Chromium duyệt đủ 37 trang ở 1280×720
  và 800×600: không lỗi console, lỗi tài nguyên hoặc tràn hình học.

## Đợt sửa 2026-10-22 — rà từng trang, trang tiêu đề mạch, giảm chữ

Phạm vi: deck `lecture-08-deep-q-learning.html`, tám SVG trong `img/lec-08/`, ghi chú bài giảng `materials/lec-08/lecture-note.md`, `outline.md`, `storyboard.md`, thẻ Bài 8 trong `index.html`. Quy trình: ba rà soát chỉ đọc trên bản đóng băng (37 trang, 7 section ngoài, không trang tiêu đề mạch) → kế hoạch sửa của điều phối viên → biên tập theo bước C0, C1…Cn (mỗi trang một bước) → rà lại sau mỗi mạch → rà toàn deck và kiểm định cuối.

### Vai và mô hình

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà cấu trúc–mạch (kèm `no-ai-slop` Detect, `quill` làm danh sách kiểm) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Rà sinh viên–mật độ (kèm kiểm trực quan Playwright) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Rà RL–toán (kèm đối chiếu ghi chú bài giảng) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập (tác tử duy nhất ghi tệp; `no-ai-slop` Edit) | Agent `general-purpose` | `claude-opus-5-5` | high | có |
| Điều phối viên (lập kế hoạch, duyệt, commit) | phiên chính | `claude-opus-5-5` | — | commit |

Điều phối viên chạy `claude-opus-5-5` theo quy định mới ngày 2026-10-22 (`AGENTS.md`, mục "Điều phối mô hình trong dự án"; commit `c3c98f8`). Mô hình và mức suy luận của các tác tử con ghi theo lời gọi công cụ của điều phối viên.

### Kết luận của ba rà soát

- Cấu trúc–mạch: thiếu toàn bộ trang tiêu đề mạch, trang Tiên quyết, Nội dung, Vấn đề trung tâm và mạch tổng kết chuẩn; mạch 5 cũ chỉ có một trang; trang vấn đề của bộ nhớ phát lại (`L08-28`) đứng sau cơ chế bốn mạch; Q-learning bảng và bộ ba bất ổn được dạy lại như nội dung mới; thuật ngữ lệch Bài 06–07. Đề xuất bảy mạch mới với nội dung trang tiêu đề mạch, trang mở bài và kết bài.
- Sinh viên–mật độ: `L08-10` tràn khung (chặn bàn giao); sáu trang vượt trần 60 âm tiết, `X03` vượt 1,5 lần trần; nhiều ký hiệu (sg, phép chọn theo hành động, $\mathcal D$, $\odot$, $\oslash$, CNN) chỉ được định nghĩa trong ghi chú diễn giả; SVG có nhãn chồng nét; ghi chú diễn giả chứa chỉ dẫn giảng viên, mã trang và "Đáp án".
- RL–toán: mọi ví dụ số đúng; bốn lỗi nghiêm trọng về lập luận: lý do không cần tỉ số lấy mẫu quan trọng, dấu cập nhật khi $\theta$ dùng chung, tương quan bị xếp vào bộ ba bất ổn, giả thiết hội tụ của Q-learning bảng; các lỗi trung bình về $Z$ trước định nghĩa, bán gradient, cài đặt `X02`, quan sát cuối khi tự đặt lại, vòng lặp ngoài của giả mã.

Quyết định của điều phối viên: kế hoạch sửa ngày 2026-10-22 (bảy mạch 10/25/15/30/10/15/15 phút; thuật ngữ theo Bài 06–07; ví dụ xuyên suốt "mini-batch hai mẫu chuyển"; thứ tự commit C0, C1…Cn). Khi báo cáo và kế hoạch khác nhau, theo kế hoạch.

### Bảng phát hiện gộp

Nguồn phát hiện: CT = rà cấu trúc–mạch, SV = rà sinh viên–mật độ, TH = rà RL–toán. Mức độ lấy mức cao nhất trong các báo cáo. Trạng thái "đã sửa ở C0" còn chờ điều phối viên duyệt.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|---|
| chặn bàn giao | `L08-10` | Tràn khung 16:9: công thức gradient ra ngoài khung, $L_B$ đè chân trang (SV). Sau C0 đáy nội dung ở 972 px trong khung 720 vì hình theo `max-height` 390 px của hệ chung. | Ảnh `shots-before/13-L08-10-wide.png`; kiểm C0 ở 1280×720 | `L08-17` định nghĩa $q_i,y_i,L_B$ trước; `L08-10` giữ hình, định nghĩa $\operatorname{sg}$ và gradient; gộp `L08-15`; vẽ lại SVG | đã sửa ở S24 (tách `L08-10`, `L08-10b`; đáy 664 px và 625 px; hình vẽ lại) | chấp nhận (kế hoạch, mạch 4) |
| nghiêm trọng | mạch 2–7 | Không mạch nào có trang tiêu đề mạch (CT, SV) | `grep strand-title` = 0 | Thêm `L08-M2T`…`L08-M7T`, `id="mach-N"` | `L08-M2T` đã thêm ở S7, `L08-M3T` ở S17, `L08-M4T` ở S22; mạch 5–7 mở | chấp nhận |
| nghiêm trọng | mở bài | Thiếu Tiên quyết và quy ước, Nội dung, Vấn đề trung tâm; bìa không có câu luận đề, phụ đề "Từ…đến…" (CT, SV) | `L08-01`, `L08-02` | Thêm `L08-01b`, `L08-01c`, `L08-02b`, `L08-02c`; sửa `L08-01` | bìa `L08-01` (S1), Tiên quyết `L08-01b`, `L08-01b2`, `L08-01c` (S2–S3), Nội dung `L08-02b` (S5), Vấn đề trung tâm `L08-02c` (S6) đã có; mạch mở đầu đủ | chấp nhận |
| nghiêm trọng | kết bài | Thiếu bảng tổng kết chuẩn, trả lời vấn đề trung tâm, bài tổng hợp có lời giải, bài tập về nhà và tài liệu đọc, dòng nối Bài 09 (CT, SV) | `L08-33`, `L08-34` | `L08-34` thành bảng; thêm `L08-K1`–`L08-K5` | mở | chấp nhận |
| nghiêm trọng | `L08-26` (mạch 5 cũ) | Mạch chỉ có một trang, dựng để điều hướng (CT; SV nhẹ) | Bản đồ mạch cũ | Gộp mạch 4 và 5 cũ thành mạch 5 "Bộ tối ưu theo gradient" | đã sửa ở C0 | chấp nhận |
| nghiêm trọng | `L08-28`, `L08-13` | Vấn đề tương quan đứng sau cơ chế bộ nhớ phát lại bốn mạch (CT) | Thứ tự cũ: `L08-13` ở mạch 2, `L08-28` ở mạch 6 | Chuyển `L08-28` lên đầu mạch 3 | vị trí đã sửa ở C0; nội dung trang (vấn đề, ví dụ, hình) sửa ở S18 | chấp nhận |
| nghiêm trọng | `L08-03`–`L08-06`, `L08-30` | Dạy lại Q-learning bảng và bộ ba bất ổn như mới, không có "Nhắc lại:"; thiếu cầu nối từ Q-learning bán gradient tuyến tính của Bài 07 (CT, SV) | Bài 07 `L07-32`, `L07-36f` | Gộp `L08-04`, `L08-05` vào `L08-01b`; `L08-30` mở bằng "Nhắc lại:" | `L08-04`, `L08-05` gộp vào `L08-01b`, `L08-01b2` ở S2; phần còn lại mở | chấp nhận |
| nghiêm trọng | toàn deck | Thuật ngữ lệch Bài 06–07: "bộ ba nguy hiểm", khám phá, greedy, chuyển tiếp, episode, return, TD error; tiếng Anh trần optimizer, loss, replay, gather (CT, SV, TH) | Deck 06, deck 07, ghi chú Bài 07 | Bảng thuật ngữ trong `outline.md`; sửa khi sửa từng trang, cả SVG và ghi chú bài giảng | bảng thuật ngữ có ở C0; câu chữ mở | chấp nhận |
| nghiêm trọng | (thiếu) | Không nhắc lại mạng nơ-ron, lan truyền ngược, mạng tích chập (SV) | `L08-07`, `L08-31` | Thêm trang "Nhắc lại: mạng nơ-ron" | dòng Nhắc lại có ở `L08-01b2` (S2); `L08-31` mở | chấp nhận một phần: một dòng "Nhắc lại:" trong `L08-01b` và tên đầy đủ "mạng tích chập (CNN)" ở `L08-31`; không thêm trang riêng vì mạch 1 có 10 phút và nguồn (tr. 17) chỉ dùng mạng như công cụ |
| nghiêm trọng | `X03` | 91 âm tiết, vượt 1,5 lần trần 60 (CT, SV) | Đo mặt trang | Tách `X03` (câu hỏi) và `X03b` (lời giải) | mở | chấp nhận |
| nghiêm trọng | `L08-34` (ghi chú) | Mã trang "L08-02" trong ghi chú diễn giả (CT, SV) | Ghi chú `L08-34` | Xóa mã trang | mở | chấp nhận |
| nghiêm trọng | `L08-33` | Lời chỉ đường trên mặt trang "Bài tập kế là một ablation…" (CT; SV trung bình) | Mặt trang | Xóa hộp | mở | chấp nhận |
| nghiêm trọng | `L08-05`; ghi chú `L08-13`; ghi chú bài giảng dòng 106–112, 297–305 | Lý do không cần tỉ số lấy mẫu quan trọng nêu sai: với chính sách đích tham lam, $\max_{a'}Q$ chính là kỳ vọng theo chính sách đích (TH) | Sutton và Barto (2018), §6.6, §7.3 | Lý do đúng: $A_t$ là đối số điều kiện của $Q(S_t,A_t)$; hành động kế tiếp được tính trọn bằng phép cực đại, không lấy mẫu từ hành vi | `L08-01b` và ghi chú bài giảng (tiên quyết, mục bộ nhớ phát lại) đã sửa ở S2; ghi chú diễn giả `L08-13` đã sửa ở S19 (bỏ lý do sai; ý khác chính sách để cho `L08-05r`); trang `L08-05r` thêm ở S20 (lý do đúng trên mặt trang, ghi chú diễn giả và Mệnh đề 08.8 của ghi chú bài giảng); `note-for-author.md` dòng 15 sửa ở S20 | chấp nhận (sửa mọi chỗ) |
| nghiêm trọng | `L08-21`; ghi chú bài giảng dòng 389–391, 655–656 | "Gradient theo $q_1$ âm nên $q_1$ tăng" chỉ đúng khi bỏ qua giao thoa qua $\theta$ dùng chung (TH) | $\Delta q_1\approx\eta(1{,}5\lVert\nabla q_1\rVert^2-0{,}5\nabla q_1^\top\nabla q_2)$ | Thêm giả thiết "xét $q_1,q_2$ như hai biến riêng" vào câu hỏi; ghi chú nêu công thức | đã sửa ở S26 (giả thiết trong Câu hỏi; công thức $\Delta q_1$ trong ghi chú diễn giả và lời giải Bài tập 08.1); đoạn đọc gradient ở mục topic-09 đã nêu "nếu chỉ xét riêng $q_i$" (S23) | chấp nhận |
| nghiêm trọng | `L08-27`; ghi chú bài giảng dòng 502–504 | Tương quan giữa các mẫu liền nhau bị xếp vào bộ ba bất ổn (TH) | Nguồn tr. 29; Sutton và Barto (2018), §11.3; Bài 07 | Bảng `Nguồn bất ổn \| Cơ chế giảm \| Điều còn lại`; tương quan nằm ngoài bộ ba | mở | chấp nhận |
| nghiêm trọng | ghi chú `L08-04`; ghi chú bài giảng dòng 114–117 | Hội tụ của Q-learning bảng thiếu giả thiết: MDP hữu hạn, phần thưởng bị chặn, $\gamma<1$ (TH) | Ghi chú Bài 07 dòng 30 | Dòng "Nhắc lại:" đủ giả thiết ở `L08-01b` và ghi chú bài giảng; $Q^*$ thành $q_*$ | đã sửa ở S2 (`L08-01b2`, mục Kiến thức tiên quyết) | chấp nhận |
| trung bình | `L08-07` | Ba luận điểm trên một trang; phản ví dụ không có số; tiêu đề ẩn dụ; $o$, $\mathcal O$ chưa định nghĩa; giả thiết Markov chỉ ở ghi chú (CT, SV, TH) | Mặt trang và ghi chú | Tách `L08-07`, `L08-07b`, `L08-07c`; dòng "Giả thiết:" về Markov | $\mathcal O$, $O_t$ và điều kiện viết $S_t$ đã có ở `L08-01c` (S3); `L08-07` đã sửa ở S10 (chỉ giữ giao diện, tiêu đề "Mạng giá trị hành động", dòng "Nhắc lại:" $\hat q(s,a,w)$, dòng "Giả thiết:" Markov, hình vector đầu ra); phản ví dụ có số ở `L08-07b` (S12), hai bản sao ở `L08-07c` (S13) | chấp nhận; ví dụ số theo kế hoạch ($\theta_0=0\to0{,}5$, đích $1\to1{,}45$), không dùng ví dụ "đích tăng 0,72" của SV |
| trung bình | `L08-05` | "replay" dùng trước khi giới thiệu; 82 âm tiết; "sao lưu" là thuật ngữ mới (CT, SV) | Mặt trang | Phần khác chính sách sang `L08-05r` ở mạch 3; bỏ trang | trang đã bỏ ở S2; `L08-05r` thêm ở S20 (59 âm tiết, không dùng "replay", "sao lưu") | chấp nhận |
| trung bình | `L08-20`, `L08-31` | $[b,4,h,w]$ dùng trước khi có bốn khung; $h,w$ chưa định nghĩa (CT, SV, TH) | Thứ tự cũ | `L08-31` lên mạch 2; dòng "Nhắc lại:" bốn khung và định nghĩa $h,w$ ở `L08-20` | vị trí đã sửa ở C0; `L08-31` định nghĩa $4\times H\times W$ ở S9; dòng Nhắc lại ở `L08-20` mở | chấp nhận |
| trung bình | `L08-10`, `L08-15`, `L08-17` | Ba trang lặp hàm mất mát và hai đường tính; $L_B$ ở `L08-10` dùng $q_i,y_i$ trước định nghĩa (CT, SV, TH) | Mặt trang | `L08-17` lên đầu mạch 4; gộp `L08-15` vào `L08-10` | vị trí đã sửa ở C0; `L08-15` gộp vào `L08-10` (nhãn hình) và xóa ở S24; $L_B$ dạng định nghĩa ở `L08-17`, dạng cài đặt ở `L08-10b` | chấp nhận |
| trung bình | `L08-10` | $\operatorname{sg}$ và phép chọn theo hành động chưa định nghĩa trên mặt trang; chưa nối bán gradient Bài 07; ghi chú dẫn chiếu "đã giải thích ở phần trước" (CT, SV, TH) | Mặt trang và ghi chú | Dòng định nghĩa $\operatorname{sg}$; "Nhắc lại:" bán gradient | đã sửa ở S24 ("Nhắc lại:" bán gradient; "Định nghĩa." $\operatorname{sg}$; dòng phép chọn theo hành động; ghi chú không dẫn chiếu trang trước) | chấp nhận |
| trung bình | `L08-16` | Trùng bước 9 của giả mã; trục SVG không nhãn; $\theta^-$ không vẽ dạng bậc thang (CT, SV, TH) | Mặt trang, ảnh SVG | Bỏ trang; hình vẽ lại sang `L08-07c`; thứ tự đồng bộ vào ghi chú `L08-19` | hình vẽ lại và dùng ở `L08-07c` (S13); bỏ trang và thứ tự đồng bộ ở ghi chú `L08-19` mở | chấp nhận |
| trung bình | `L08-12` | Tự đặt lại và quan sát cuối chỉ có trong ghi chú; "thường vẫn bootstrap" mơ hồ; không có ví dụ (CT, SV, TH) | Mặt trang | $U=1,Z=0$ vẫn bootstrap; đặt lại khi $Z\lor U$, mặt nạ chỉ $1-Z$; hình dòng thời gian; dòng tự đặt lại sang `L08-13` | đã sửa ở S16 (điều kiện $U=1,Z=0$, mặt nạ $1-Z$, đặt lại khi $Z\lor U$, hình `termination-truncation.svg`, ví dụ $4{,}6$ so với $1$); dòng tự đặt lại chuyển sang `L08-13` (đã thêm ở S19, dòng "Lưu ý:") | chấp nhận |
| trung bình | `L08-18` | 87 âm tiết; dòng Đầu vào > 20 âm tiết; $N_{\mathrm{start}}$, $F$ chưa có nghĩa; "optimizer" trước mạch 5; $O_{t+1}$ hai nghĩa ở ranh giới lượt; văn xuôi trong phông Courier (CT, SV, TH) | Đo mặt trang; ảnh | Tách `L08-18a`; mỗi siêu tham số một dòng nghĩa; dòng "Lưu ý:" về quan sát cuối | phông Courier bỏ ở C0 (giả mã thành `ol`); phần còn lại mở | chấp nhận |
| trung bình | `L08-19` | Thiếu vòng lặp ngoài và ngân sách dừng; bước 10 ngoài khối; "Gather", "no-grad", "MSE" dạng mã (CT, SV, TH) | Mặt trang | "quay lại bước 1"; $T_{\max}$; viết bằng lời | mở | chấp nhận |
| trung bình | `L08-18`, `X02` | Quy tắc dự phòng `final_observation` sai với Gymnasium 1.x (trường `final_obs`); lưu nhầm quan sát sau đặt lại (TH) | TH ghi cần kiểm lại tên trường | Không gắn tên trường cố định trên mặt trang; ghi chú nói tên trường phụ thuộc phiên bản API; không lưu mẫu chuyển nối hai lượt | mở | chấp nhận |
| trung bình | `X02` | Trộn mã thu thập với mã batch; lỗi thứ năm `.max()` không chiều; `terminated.float()` với bool Python; không ngữ cảnh API; dấu tiếng Việt lệch trong khối mã; thiếu nhãn Lời giải (CT, SV, TH) | Mã; ảnh `shots-before/23-X02-wide.png` | Mã nhất quán theo batch; bỏ chú thích tiếng Việt khỏi mã; tách `X02b` nếu cần | nhãn "Lời giải:" thêm ở C0; phần còn lại mở | chấp nhận |
| trung bình | `L08-22` | Dẫn chiếu "bước 8 giả mã"; khai báo $\rho,\beta$ trước khi dùng; tiêu đề tiếng Anh; $L_{B_j}$ còn phụ thuộc $\theta^-$ (CT, SV, TH) | Mặt trang | Hình chuỗi $B_j\to L_{B_j}\to g_j\to\theta_j$; dời miền tham số sang `L08-24`, `L08-25` | mở | chấp nhận |
| trung bình | `L08-29` | Không có số; ghi chú dẫn chiếu trang trước; $\theta$ và $\theta^-$ tại mốc đồng bộ dễ nhầm (CT, SV, TH) | Mặt trang | Mẫu 1: $4{,}6\to5{,}5$, $\Delta y=0{,}9$; ký hiệu $\theta^-$ cũ và mới; hình bậc thang | mở | chấp nhận |
| trung bình | mật độ | Vượt trần 60 không có ngoại lệ: `L08-05` 82, `L08-18` 87, `L08-27` 70, `L08-28` 64, `L08-32` 68; `L08-33` 73 (CT, SV) | `measure.json` của SV | Tách hoặc chuyển sang ghi chú; ghi số trước và sau vào storyboard | mở | chấp nhận |
| trung bình | toàn deck | Khối `<style>` cục bộ thu nhỏ mọi trang `.82em`, định nghĩa lại `.box`, `.card`, `.grid2`, …; `div.reveal` thiếu `lecture-deck` (CT, SV) | Dòng 12–22 bản cũ | Bỏ khối style; thêm `lecture-deck`; thay lớp riêng bằng cấu trúc chung | đã sửa ở C0 | chấp nhận |
| trung bình | `L08-09`, `X01`, `L08-21`, `X02`, `L08-32`, `X03` | Lời giải không có nhãn "Lời giải:", không theo từng bước; ghi chú thiếu "Gợi ý:" (CT, SV) | Mặt trang | Nhãn "Lời giải:", mỗi bước một dòng; "Gợi ý:" trong ghi chú | nhãn thêm ở C0; `X01` sửa ở S25 (lời giải chuyển sang `L08-21`, "Gợi ý:" trong ghi chú); `L08-21` sửa ở S26 (bảng từng bước, "Lời giải:" trong `.fragment`); `X02`, `X03` mở | chấp nhận |
| trung bình | ghi chú diễn giả nhiều trang | Mở bằng "Trang này", lời chuyển "Trang kế…", chỉ dẫn giảng viên ("Nhấn mạnh:", "Mời người học", "Yêu cầu người học", "khi giảng"), siêu dữ liệu biên soạn, "Đáp án" (CT, SV) | `L08-03`, `L08-06`, `L08-11`, `L08-14`, `L08-15`, `L08-18`, `L08-26`, `L08-27`, `L08-30`, `L08-33`, `X01` | Viết lại thành giải thích học thuật; "Lời giải" | đã sửa hoặc bỏ cùng trang: `L08-03`, `L08-06` (bỏ ở S2), `L08-14` (S21), `L08-15` (xóa ở S24), `X01` (S25); kiểm bằng tìm chuỗi sau S25, còn `L08-11`, `L08-18`, `L08-26`, `L08-27`, `L08-30`, `L08-33`, `L08-34` mở | chấp nhận |
| trung bình | `L08-02` | Bốn thẻ lệch sáu mục tiêu; tên "Kết quả học tập"; thẻ "Mục tiêu" mơ hồ; ghi chú có siêu dữ liệu (CT, SV, TH) | Mặt trang; `outline.md` | "Mục tiêu học tập", sáu mục ứng mạch 2–7 | đã sửa ở S4 (trang và ghi chú bài giảng) | chấp nhận |
| trung bình | `L08-06` | Cảnh báo phủ định một cận mẫu chưa từng nêu (CT, SV) | Mặt trang | Bỏ trang; ý quy mô vào `L08-02c` và `L08-03` | đã sửa ở S6 (trang bỏ; ý chuyển sang `L08-03`, `L08-30`) | chấp nhận |
| trung bình | ví dụ | Không có ví dụ xuyên suốt; số của `L08-09` lặp ngầm ở `X01` (CT) | Mặt trang | "Mini-batch hai mẫu chuyển" với bảng cùng khuôn ở mỗi lần dùng | mẫu 2 dùng ở `L08-09` (S15) với chỉ số $t$, bảng một hàng cùng cột; `X01` dùng hai mẫu với chỉ số $i$ và bảng cùng khuôn (S25); `L08-21` đặt lại dữ liệu trên trang (S26); `L08-29` mở | chấp nhận |
| trung bình | `L08-04`, `L08-08`, `L08-09` | $Z_{t+1}$ dùng trên mặt trang trước khi định nghĩa (TH, SV) | Mặt trang | Định nghĩa $Z$ ở `L08-08`; dòng Nhắc lại ở `L08-01b` không dùng $Z$ | `L08-04` đã bỏ ở S2, `L08-01b` không dùng $Z$; $Z_{t+1}$ định nghĩa bằng dòng "Ký hiệu:" ở `L08-08` (S14), `L08-09` dùng sau định nghĩa (S15) | chấp nhận |
| trung bình | `L08-08` | "Đồng bộ" dùng trước định nghĩa; câu mở kể tiến trình; ghi chú "đích không đổi ở mọi bước tối ưu" mâu thuẫn câu sau (CT, SV, TH) | Mặt trang và ghi chú | `L08-07c` định nghĩa đồng bộ trước `L08-08` | đồng bộ định nghĩa ở `L08-07c` (S13); câu mở kể tiến trình bỏ và ghi chú viết lại ở S14 | chấp nhận |
| trung bình | `L08-11` | Thiếu dòng Nhu cầu; SVG ghi $s'$, thiếu $\epsilon_{\mathrm{exp}}$-tham lam, cạnh không nhãn, chữ tràn hộp; ghi chú chỉ dẫn giảng viên (CT, SV, TH) | Ảnh SVG | "Nhu cầu:"; vẽ lại SVG | mở | chấp nhận |
| trung bình | `L08-11` | Đề xuất đưa vòng huấn luyện lên đầu mạch 2 làm bản đồ (SV) | Thứ tự cũ | — | đóng | bác bỏ: hình dùng bộ nhớ phát lại, mini-batch và mạng mục tiêu, các khái niệm chỉ có sau mạch 2–3; kế hoạch giữ `L08-11` mở cụm thuật toán ở mạch 4 với dòng "Nhu cầu:" |
| trung bình | `L08-14`, `L08-28` | Lặp nội dung tương quan; đề xuất gộp `L08-28` vào `L08-14` (SV) | Mặt trang | — | đóng | bác bỏ phần gộp: `L08-28` là trang vấn đề mở mạch 3, `L08-14` là trang giới hạn có Câu hỏi; phần lặp được cắt khi sửa từng trang |
| trung bình | `L08-23`, `L08-24`, `L08-25` | SGD chưa viết đầy đủ; $\odot,\oslash$ chưa định nghĩa; Adam không có câu giải thích (CT, SV, TH) | Mặt trang | "Ký hiệu:", "Ý nghĩa:" | mở | chấp nhận |
| trung bình | `L08-26` | Thiếu Ký hiệu $m_j,v_j$; câu giới hạn bộ tối ưu chỉ ở ghi chú; ghi chú có "Trang kế…", "Nhấn mạnh:" (CT, TH) | Mặt trang và ghi chú | Dòng Ký hiệu; câu kết bộ tối ưu không sửa đích, dữ liệu, xấp xỉ hàm | mở | chấp nhận |
| trung bình | ký hiệu | $m_j,v_j,\rho$ trùng $v_\pi$, $m=\lvert\mathcal A\rvert$, $\rho_t$ của Bài 07; $q_t,q_i$ trùng $q_\pi,q_*$; đề xuất đổi tên hoặc thêm Ký hiệu (TH) | Ghi chú Bài 07 | — | mở | chấp nhận dòng "Ký hiệu:" ($q_i$ ở mở bài và `L08-17`; $m_j,v_j,\rho$ ở mạch 5); bác bỏ đổi tên: $m_j,v_j,\rho$ là tên chuẩn của RMSprop và Adam (nguồn tr. 25–26), $q_i$ giữ theo `note-for-author.md` |
| trung bình | ghi chú bài giảng dòng 300 | "phá vỡ tương quan theo thời gian" mâu thuẫn dòng 324, 329 và `note-for-author.md` (TH, CT) | Ghi chú bài giảng | "giảm tương quan ngắn hạn" | đã sửa ở S19 (mục topic-06 viết lại, không còn câu "phá vỡ"; phát biểu phạm vi ở mục topic-07 sửa ở S21, viết "giảm" kèm xác suất $2/N>0$) | chấp nhận |
| trung bình | ghi chú bài giảng dòng 586 | "Đầu vào trạng thái: chồng bốn khung" (TH) | Ghi chú bài giảng | "quan sát; xấp xỉ trạng thái" | mở | chấp nhận |
| trung bình | ghi chú bài giảng, mục bảy mạch | Thứ tự chủ đề và thời lượng của bảy mạch trong ghi chú lệch deck (TH) | Ghi chú dòng 52–60 | Đồng bộ khi tới trang tiêu đề mạch tương ứng | `## 1.`, `## 2.` (S7), `## 3.` (S17), `## 4.` (S22) đã đồng bộ; phần 5–7 mở | chấp nhận |
| trung bình | SVG | Nhãn chồng nét, mũi tên che chữ, chữ tràn hộp; phông serif; cỡ nhãn khoảng 0,71 em ở bốn hình (SV, CT, TH) | Ảnh, `svgsize.py` | Vẽ lại theo mục A.8 của kế hoạch | mở | chấp nhận |
| trung bình | `L08-32` | 68 âm tiết; thẻ chung chung (SV, CT) | Đo mặt trang | Rút mỗi thẻ ≤ 15 âm tiết; Lời giải | nhãn "Lời giải:" thêm ở C0; đã sửa ở S11 (hai thẻ thay bằng hình `frame-stack-markov.svg`, 44 âm tiết) | chấp nhận |
| trung bình | `L08-28` | 64 âm tiết; "cỡ mẫu hiệu dụng" chưa định nghĩa; không có ví dụ; "mini-batch liên tiếp" mơ hồ (SV, CT, TH) | Đo mặt trang | Dòng "Muốn…"; ví dụ bốn mẫu liền nhau; hình dải quỹ đạo | đã sửa ở S18 (dòng "Nhu cầu:", Ví dụ cỡ mẫu hiệu dụng $\approx1{,}1$, hình `correlated-minibatch.svg`, 44 âm tiết) | chấp nhận |
| trung bình | `L08-13` | Mở bằng ký hiệu; $\mathcal D$ chưa định nghĩa; $\tau_k$ chưa giải thích; không nêu ghi đè; không có ví dụ (CT, SV, TH) | Mặt trang, SVG | "Nhu cầu:"; ví dụ $N=6$ | đã sửa ở S19 ("Nhu cầu:"; "Định nghĩa." $\mathcal D$; ghi đè mẫu cũ nhất; $b$ lần rút đều; ví dụ $N=6$ sau $8$ bước, xác suất $1/6$; hình vẽ lại không dùng $\tau_k$) | chấp nhận |
| trung bình | `L08-03` | Không có Nhu cầu và ví dụ số; SVG ghi "o hoặc s", $Q(s,a)$; ghi chú "trang này chốt…" (CT, SV, TH) | Mặt trang, SVG | Lunar Lander $9\,216$/$1\,896$ ô; sửa nhãn SVG | đã sửa ở S8 | chấp nhận |
| trung bình | `L08-17` | Hộp $Z/U$ lặp lần thứ ba; "$U_i$ điều khiển reset" sai trong batch (SV, CT, TH) | Mặt trang | Bỏ hộp; "Ký hiệu:" $q_i$ | đã sửa ở S23 (hộp bỏ; câu đúng về $U_i$ trong ghi chú diễn giả; "Ký hiệu:" $q_i$ khác $q_*$) | chấp nhận |
| nhẹ | tiêu đề | Tiêu đề ẩn dụ hoặc dạng câu (CT) | Mục 3 báo cáo CT | Tiêu đề mới theo `storyboard.md` | mở | chấp nhận |
| nhẹ | `no-ai-slop` | Tương phản nhị phân, colon reveal, siêu văn bản diễn giải, lời dẫn tiến trình, kết lặp lại (CT, SV) | `L08-05`, `L08-14`, `L08-31`, ghi chú `L08-07`, `L08-26`, `L08-27` | Viết thành mệnh đề khẳng định có điều kiện | `L08-05` bỏ ở S2; `L08-31` sửa ở S9; ghi chú `L08-07` sửa ở S10; còn lại mở | chấp nhận |
| nhẹ | nhiều trang | Dòng > 20 âm tiết; trang > 6 dòng (SV) | Bảng mật độ SV | Tách câu, gộp mục | mở | chấp nhận |
| nhẹ | 12 trang | Ghi chú diễn giả dưới 40 âm tiết (SV) | `notes.json` | Bổ sung giả thiết hoặc chỗ dễ nhầm | mở | chấp nhận |
| nhẹ | `L08-14` | Mẫu lấy đều có hoàn lại là i.i.d. theo phân phối của bộ đệm hiện tại; cái thiếu là một phân phối cố định (TH) | — | Dòng "Lưu ý:" | đã sửa ở S21: mục "Độc lập, cùng phân phối cố định." trên mặt trang (dòng "Lưu ý:" không còn chỗ); câu đầy đủ trong ghi chú diễn giả và Nhận xét 08.9 | chấp nhận |
| nhẹ | `L08-31` | SVG vẽ tiền xử lý sau bốn khung; đầu ra thiếu $\theta$, $o$; hai dòng chú thích đè nhau; CNN chưa viết đầy đủ; tương phản nhị phân (TH, SV, CT) | Ảnh SVG | Khung thô → tiền xử lý → xếp chồng bốn khung → mạng tích chập → $Q_\theta(O_t,a_k)$ | đã sửa ở S9 | chấp nhận |
| nhẹ | `X03` | Nhánh loại bỏ chưa định nghĩa đủ để so sánh công bằng (TH) | — | Bỏ mạng mục tiêu: $C=1$, vẫn dừng gradient; bỏ bộ nhớ: $N=b$; giữ số bước | mở | chấp nhận |
| nhẹ | `L08-30` | $\epsilon$ thiếu chỉ số exp; "lệch chính sách" và "khác chính sách" (TH, SV) | Mặt trang, SVG | Thống nhất $\epsilon_{\mathrm{exp}}$ và "khác chính sách" | mở | chấp nhận |
| nhẹ | ghi chú bài giảng dòng 75–83, 376–379, 467–468, 554–555, 571 | Trực giác $q_*$ viết sai; $Q_k$ lệch $Q_t$; $L_B$ thiếu $\operatorname{sg}$; câu broadcast của phép chọn sai chỗ; khẳng định về Adam và hai cơ chế chưa ghi nguồn (TH) | Ghi chú bài giảng | Sửa khi tới mục tương ứng | mở | chấp nhận |
| nhẹ | ghi chú `L08-10`, `L08-18`, `L08-19` | Có thể dẫn Mnih và cộng sự (2015), Extended Data Table 1 cho $N_{\mathrm{start}}$, $F$, $C$ đếm theo bước cập nhật (TH) | — | Ghi vào dòng "Nguồn:" của ghi chú diễn giả | `L08-10` không còn nói về $N_{\mathrm{start}}$, $F$, $C$ sau S24; còn `L08-18`, `L08-19` | chấp nhận |
| nhẹ (gợi ý) | `L08-08` hoặc `L08-17` | "Ý nghĩa:" của đích theo lặp Q có khớp (fitted Q-iteration), Riedmiller (2005) (TH) | — | Dòng "Ý nghĩa:" với giả thiết $O$ Markov và $\theta^-$ cố định | mở | chờ điều phối viên: kế hoạch không nêu; cần nguồn ngoài và giả thiết Markov |
| nhẹ | ghi chú bài giảng | Khoảng 6 400 từ, dưới 8 000 từ của chuẩn giáo trình; chưa có bảng ký hiệu (CT, ngoài phạm vi) | Đếm từ | — | mở | chờ điều phối viên: ngoài phạm vi kế hoạch (mục A.7 chỉ đồng bộ ghi chú với trang) |
| trung bình | `L08-20` | Phát hiện ở C0: sau khi bỏ CSS cục bộ, đáy nội dung ở 729 px trong khung 720 vì hình theo `max-height` 390 px của hệ chung (bản cũ 330 px) | Kiểm C0 ở 1280×720; ảnh `c0/shots/25-L08-20-1600.png` | Sửa ở bước `L08-20`; không thu nhỏ chữ | mở | chờ điều phối viên |
| trung bình | `X02` | Phát hiện ở C0: đáy nội dung ở 755 px sau khi thêm dòng "Lời giải:"; khối `pre` mang `style` nội dòng `font-size:.94em;width:100%` vì `lecture-slide.css` không có quy tắc cho `pre` (theme đặt `.55em`) | Kiểm C0; ảnh `c0/shots/26-X02-1600.png` | Tách `X02b` ở bước `X02`; quyết định thêm quy tắc `pre` vào CSS chung hoặc giữ kiểu nội dòng | mở | chờ điều phối viên |
| nhẹ | `L08-25` | Phát hiện ở C0: sau khi bỏ `.smallmath` (`.94em`), dòng công thức thứ hai rộng tới 1 285 px, vượt mép phải vùng nội dung (1 256 px) và chạm vùng nút điều hướng | Kiểm C0 ở 1280×720; ảnh `c0/shots/30-L08-25-1280.png` | Tách $\theta_j$ thành dòng riêng ở bước `L08-25` | mở | chờ điều phối viên |

### Bước C0 — sắp lại bảy mạch, bỏ CSS cục bộ (biên tập viên)

- Deck: bảy section ngoài theo `storyboard.md`, mục "Danh sách trang theo mạch", chỉ bằng di chuyển trang. Các trang sẽ gộp hoặc bỏ (`L08-04`, `L08-05`, `L08-06` ở mạch 1; `L08-15`, `L08-16` ở mạch 4) nằm tạm sát vị trí đích. Mạch 5 cũ (`L08-26`) gộp vào mạch bộ tối ưu; `L08-28` lên đầu mạch 3; `L08-31`, `L08-32` lên mạch 2; `X03` sang mạch 6; `L08-33` sang mạch 7.
- CSS: bỏ khối `<style>`; `div.reveal` thêm lớp `lecture-deck`. Thay lớp riêng: `.codebox` thành `p` + `ol` (bước 1–4) và `ol.substeps` (bước 5–9) như deck 05; `.answer` thành đoạn `.fragment` mở bằng "**Lời giải:**"; `.warn` thành đoạn mở bằng "**Lưu ý:**"; bỏ `.smallmath`, `.compact`. Hai khối `pre` của `X02` mang `style` nội dòng (xem phát hiện cuối bảng).
- Khai báo Reveal theo deck 06: bỏ `plugin/markdown/markdown.js` và `RevealMarkdown` (deck không dùng Markdown); thêm `scrollActivationWidth:null`; plugin `RevealHighlight`, `RevealNotes`, `RevealMath.KaTeX` cục bộ.
- Nội dung từng trang giữ nguyên, trừ nhãn "Lời giải:" và "Lưu ý:" thay cho lớp `.answer` và `.warn`.
- `outline.md`: phạm vi, sáu mục tiêu ứng mạch 2–7, danh sách bảy mạch, bảng thuật ngữ Việt–Anh, bảng ký hiệu và thời lượng mới; mục cũ đánh dấu "bản cũ".
- `storyboard.md`: bản đồ bảy mạch, danh sách trang theo mạch (quyết định, lý do, vị trí sau C0), lệch khỏi trật tự nguồn, số âm tiết trước sửa; phần cũ chuyển xuống mục "Bản trước đợt sửa 2026-10-22".
- `index.html`: thẻ Bài 8 (Bài giảng, Ghi chú bài giảng có liên kết viewer; Bài tập và Thực hành ở trạng thái "Chưa có").
- `no-ai-slop` (Edit, tự kiểm theo `eval.md`): phạm vi là câu mới trong `outline.md`, `storyboard.md`, mục này của nhật ký và mô tả thẻ Bài 8; hai nhãn "Lời giải:", "Lưu ý:" trên mặt trang. Câu chữ cũ của từng trang chưa sửa ở C0.

- Kiểm C0 (Playwright Chromium, `http://localhost:8799`): 37 `data-slide-id` duy nhất, 7 section ngoài, độ sâu `<section>` tối đa 2, mỗi trang có `aside.notes`, không còn `<style>` và không có URL mạng trong deck. Ở 1280×720, 1600×900 và 390×844: không lỗi console hoặc trang, không `.katex-error`, không yêu cầu ra ngoài máy chủ cục bộ, không cuộn ngang. `#/1`…`#/7` mở đúng trang đầu mỗi mạch; phím mũi tên đổi đúng chỉ số. Tràn đáy (> 702 px trong khung 720): `L08-10` 972 px (chặn bàn giao có từ trước), `L08-20` 729 px, `X02` 755 px; tràn phải: `L08-25` 1 285 px. Cỡ chữ thân nhỏ nhất 0,752 em (ô bảng, mã). Thẻ Bài 8 trong `index.html` và hai liên kết trả HTTP 200; viewer ghi chú Bài 08 hiển thị, 278 biểu thức KaTeX, không `.katex-error`, không khối `:::` sót. Ảnh trong thư mục `c0/` của scratchpad phiên.

### Quyết định của điều phối viên về C0 (2026-10-22)

- C0: **chấp nhận**. Đã đọc diff deck, `index.html`, planning; tự chạy Playwright (1600×900, 390×844, tắt hiệu ứng chuyển trang): 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài; tràn đáy `L08-10` (972 px, có từ trước), `L08-20` (729), `X02` (755); tràn phải `L08-25` (1 285). Bốn trang này sửa ở bước của chính trang đó.
- Kiểu nội tuyến `pre` ở `X02`: **giữ** (nhu cầu một trang; `lecture-slide.css` không đổi), xét lại ở bước `X02`.
- Liên kết ghi chú trên thẻ Bài 8 của `index.html`: **giữ** theo yêu cầu rõ của người dùng ("gắn chúng lên 2627-1/index.html"); ghi chú được sửa song song từng trang trong đợt này.
- Dòng "Ý nghĩa:" lặp Q có khớp (Riedmiller 2005): **bác bỏ** — ngoài nguồn và ngoài phạm vi đợt; không thêm nguồn ngoài khi không cần sửa sai.
- Độ dài ghi chú: cập nhật ở F2, ghi chú hiện có 36 812 từ theo `wc -w` (gồm công thức và bảng), 30 125 từ thân văn khi bỏ công thức, bảng, khối mã; giới hạn cũ "~6 400 từ" không còn đúng.
- Bước S1 (`L08-01`, biên tập viên): bìa theo khuôn deck 06 (tên bài, "Bài 08 · Học tăng cường", câu luận đề một câu trong hộp, đơn vị, năm học); bỏ phụ đề "Từ … đến …"; ghi chú diễn giả viết lại (Bài 07 → các thành phần của DQN → phạm vi kết luận), 141 âm tiết; đoạn mở đầu của ghi chú bài giảng khớp câu luận đề, bỏ dòng giảng viên–thời lượng và đoạn mô tả tài liệu nguồn. Mặt trang 58 âm tiết. Điều phối viên yêu cầu luận đề một câu; đã sửa. Chờ điều phối viên duyệt.

### Quyết định của điều phối viên theo từng bước

| bước | trang | quyết định | căn cứ kiểm |
|---|---|---|---|
| S1 | `L08-01` | yêu cầu sửa (luận đề hai câu → một câu), rồi chấp nhận | diff; `check.py` 1600×900, 390×844; xem ảnh |
- Bước S2 (`L08-01b`, `L08-01b2`, biên tập viên): hai trang "Tiên quyết và quy ước" thay `L08-04`, `L08-05` (đã xóa); mỗi nhóm mở bằng "Nhắc lại:"; lý do không cần tỉ số lấy mẫu quan trọng và giả thiết hội tụ sửa theo Bài 06; mặt trang 55 và 59 âm tiết. Ghi chú bài giảng: mục "Kiến thức tiên quyết" thay Phần 1; câu lý do sai trong mục bộ nhớ phát lại đã sửa. Chờ điều phối viên duyệt.
| S2 | `L08-01b`, `L08-01b2` (thay `L08-04`, `L08-05`) | chấp nhận; "đích hồi quy (còn gọi là mục tiêu cập nhật)" ở `L08-08`; ghi chú `L08-13` sửa ở bước của trang | diff; tính lại lý do không cần tỉ số lấy mẫu quan trọng; `check.py`; xem ảnh 1600 |
- Bước S3 (`L08-01c`, biên tập viên): trang "Tiên quyết và quy ước", phần Ký hiệu, đặt sau `L08-01b2`: dòng "Ký hiệu:" và bảng bốn hàng; 58 âm tiết. Ghi chú bài giảng thêm mục "Bảng ký hiệu" 22 hàng với quy ước đọc; `outline.md` bổ sung bảng ký hiệu, $\gamma\in[0,1)$. Đề xuất: khai báo $q_i$ ở `L08-17` thay vì ở mở bài (lệch dòng quyết định "$q_i$ ở mở bài và `L08-17`"), chờ điều phối viên. Chờ điều phối viên duyệt.
| S3 | `L08-01c` | chấp nhận; $q_i$ khai báo ở `L08-17`; $\gamma\in[0,1)$ đồng bộ ở `L08-18`; kích thước ảnh dùng $H\times W$ ở `L08-20` | diff; `check.py`; xem ảnh 1600 |
- Bước S4 (`L08-02`, biên tập viên): tiêu đề "Mục tiêu học tập"; sáu mục đánh số ứng mạch 2–7, mặt trang 79 âm tiết (trần 80), ghi chú diễn giả 150 âm tiết, bỏ siêu dữ liệu biên soạn. `L08-01c` thêm "(optimizer)" ở lần dùng đầu "bộ tối ưu". Ghi chú bài giảng: mục "Mục tiêu học tập" thay đoạn "Sau bài này…". Chờ điều phối viên duyệt.
| S4 | `L08-02` | chấp nhận | diff; xem ảnh 1600 |
- Bước S5 (`L08-02b`, biên tập viên): trang "Nội dung" sau `L08-02`: bảy mục trùng tên các mạch, mỗi mục liên kết `#/N` (đã thử bấm), dòng "Đọc trước:" Sutton và Barto (2018), §11.3, §16.5; Mnih và cộng sự (2015). 54 âm tiết, 8 dòng (ngoại lệ số dòng ghi trong storyboard). Ghi chú bài giảng: "Bảy phần của chương" thay danh sách mạch có thời lượng. Chờ điều phối viên duyệt.
| S5 | `L08-02b` | chấp nhận (ngoại lệ 8 dòng của trang Nội dung ghi trong storyboard) | diff; `check.py` |
- Bước S6 (`L08-02c`, biên tập viên): trang "Vấn đề trung tâm" sau `L08-02b`, xóa `L08-06`; hộp bài toán và năm dòng trả lời có điều kiện; 70 âm tiết (ngoại lệ ghi trong storyboard). Ghi chú diễn giả nêu bốn khó khăn của nguồn tr. 12 và lý do không trình bày hai cận độ phức tạp mẫu. Ghi chú bài giảng: mục "Bài toán trung tâm của chương" ở đầu Phần 2; đoạn độ phức tạp mẫu viết lại. Chờ điều phối viên duyệt.
| S6 | `L08-02c` (thay `L08-06`) | chấp nhận (ngoại lệ 70 âm tiết ghi trong storyboard); đã đối chiếu hai cận với nguồn tr. 9, 11 bằng `pdftotext` | diff; xem ảnh 1600 |
- Bước S7 (`L08-M2T`, biên tập viên): trang tiêu đề mạch 2 ở đầu section ngoài thứ 2, `id="mach-2"`; `#/2` và mục 2 của trang Nội dung mở đúng trang này. Ghi chú bài giảng: `## 1. Mở đầu` (bài toán trung tâm) và `## 2. Mạng giá trị hành động và đích hồi quy` với các mục con xếp theo thứ tự trang của mạch 2; hai mục Atari tách khỏi topic-15 thành `lec-08-topic-16` (trình xem từ chối mã chủ đề lặp), `L08-31`, `L08-32` đổi `data-note-topic-id` theo. Chờ điều phối viên duyệt.
| S7 | `L08-M2T` | chấp nhận; chấp nhận mã chủ đề mới `lec-08-topic-16` cho `L08-31`, `L08-32` (viewer không cho trùng mã) | diff; xem ảnh 1600; `#/2` mở đúng trang |
- Bước S8 (`L08-03`, biên tập viên): tiêu đề "Giới hạn của bảng giá trị hành động"; dòng "Muốn …", ví dụ Lunar Lander có số trên trang, $\lvert\mathcal S\rvert\lvert\mathcal A\rvert=9\,216\cdot4=36\,864$, trực giác; `table-vs-dqn.svg` vẽ lại. 51 âm tiết. Ghi chú bài giảng: mục cùng tên với Ví dụ 08.1 và hình. Chờ điều phối viên duyệt.
| S8 | `L08-03`, `table-vs-dqn.svg` | chấp nhận; chấp nhận cách tách $9\,216$ ô trạng thái và $36\,864$ ô bảng $Q$ (bốn hành động) | diff; tính lại số; xem ảnh 1600 |
- Bước S9 (`L08-31`, biên tập viên): tiêu đề "Ví dụ: đầu vào bốn khung Atari"; ba dòng theo nguồn tr. 35, $H\times W$ trên mặt trang, số của Mnih và cộng sự (2015) chỉ ở ghi chú có trích dẫn; `atari-pipeline.svg` vẽ lại đúng thứ tự tiền xử lý → xếp chồng, đầu ra $Q_\theta(O_t,a_k)$. 37 âm tiết. Ghi chú bài giảng: Ví dụ 08.2 và hình. Chờ điều phối viên duyệt.
| S9 | `L08-31`, `atari-pipeline.svg` | chấp nhận | diff; đối chiếu nguồn tr. 35; xem ảnh 1600 |

### Rà lại mạch 1 (bước R1)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 1 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R1 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 5 trung bình, 9 nhẹ; điều phối viên chấp nhận toàn bộ và thêm mục 15 (dòng 2 của `L08-02c`), đã kiểm định nghĩa $\epsilon$-tối ưu ở nguồn tr. 8 bằng `pdftotext`. Bảng dưới ghi quyết định đã duyệt (tệp `recheck/R1-decisions.md` trong scratchpad phiên) và trạng thái sau bước R1.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|---|
| trung bình | `L08-02c`, `L08-03`, ghi chú bài giảng §1 | "Quan sát là ảnh" quá hẹp: Lunar Lander, CartPole có quan sát là vector | Ví dụ 08.1; notebook Bài 04, 06 | "vector liên tục hoặc ảnh" ở hộp bài toán, dòng mở `L08-03` và §1 | đã sửa ở R1 | chấp nhận |
| trung bình | `L08-02c` dòng 5, ghi chú `L08-02`, ghi chú bài giảng §1 mục 5 và mục tiêu 4 | "Bộ tối ưu không sửa đích hay dữ liệu" sai: bộ tối ưu đổi quỹ đạo $\theta$, do đó đổi dữ liệu và $\theta^-$ | Vòng DQN: hành vi và đồng bộ dùng $\theta$ | "Bộ tối ưu không loại được nguồn bất ổn ở đích, dữ liệu, lớp hàm"; công thức đích, cơ chế thu thập dữ liệu và lớp hàm không phụ thuộc lựa chọn bộ tối ưu | đã sửa ở R1; áp dụng tiếp cho `L08-22`, `L08-26` | chấp nhận |
| trung bình | ghi chú `L08-02c`, ghi chú bài giảng §1, `note-for-author.md` | Lý do bác hai cận tr. 9, 11 sai một phần: nguồn có chuẩn sai số (tr. 8) và có thuật toán cho cận thứ nhất (tr. 9) | Nguồn tr. 8–11 | Lý do: thiếu mô hình lấy mẫu và xác suất thành công, chỉ nêu định tính điều kiện khám phá; cận thứ hai không gắn thuật toán cụ thể | đã sửa ở R1 (cả câu tương ứng trong `note-for-author.md`) | chấp nhận |
| trung bình | `L08-01b2` | Thiếu giả thiết "mẫu sinh từ chính MDP" của Định lý 06.21 | Ghi chú Bài 06, Nhận xét 06.20, Định lý 06.21 | Thêm vào dòng giả thiết; viết Robbins–Monro bằng hai tổng | đã sửa ở R1 | chấp nhận |
| trung bình | ghi chú `L08-02c` → `L08-17` | Ghi chú hứa phần 4–5 xử lý khó khăn không lồi nhưng chưa trang nào nói | Ghi chú `L08-02c` | Thêm dòng "Lưu ý: $L_B$ vẫn không lồi theo $\theta$…" ở `L08-17` | đã sửa ở S23 (dòng "Lưu ý:" trên mặt trang; Nhận xét 08.11 và phản ví dụ điểm yên ngựa trong ghi chú bài giảng) | chấp nhận |
| nhẹ | ghi chú bài giảng, ghi chú `L08-01b2`, `L08-01c` | Tài liệu làm chủ ngữ ("Chương này…", "Bài dùng…", "Bài 08 chỉ dùng…") | Các câu đã trích trong quyết định | Viết lại với "chúng ta", "ta" hoặc chủ ngữ là đối tượng | đã sửa ở R1 (thêm "chương này gọi là quan sát" ở mục Atari) | chấp nhận |
| nhẹ | `L08-01b` | Công thức dùng $\leftarrow$ trong khi mặt trang Bài 06 dùng chỉ số $Q_t$, $Q_{t+1}$ | Định nghĩa 06.15 | $Q_{t+1}(S_t,A_t)=Q_t(S_t,A_t)+\alpha_t[\dots]$ | đã sửa ở R1 (vừa khung 16:9) | chấp nhận |
| nhẹ | `L08-01b` | Thiếu tên tiếng Anh "off-policy", "importance sampling ratio"; dòng lý do chưa nói "đối số của ô cập nhật" | Mặt trang | Câu đã duyệt | đã sửa ở R1 (bỏ "dữ liệu theo" ở dòng trên để giữ ≤ 60) | chấp nhận |
| nhẹ | `L08-01b2` | Dòng mạng chưa nói "khả vi" | Mặt trang | "mạng nhiều tầng, mạng tích chập (CNN) khả vi theo $\theta$; lan truyền ngược tính gradient" nếu trang ≤ 60 | sửa một phần: câu đề xuất làm trang vượt 60 nên giữ câu cũ (bỏ "(MLP)"), ý khả vi nằm trong ghi chú diễn giả | chấp nhận |
| nhẹ | ghi chú `L08-01b2` | Vai của $\gamma<1$ và phần thưởng bị chặn chưa tách | Ghi chú | "$\gamma<1$ làm toán tử Bellman tối ưu co theo chuẩn cực đại; phần thưởng bị chặn giữ mọi giá trị hữu hạn" | đã sửa ở R1 (thêm vai của "mẫu từ chính MDP") | chấp nhận |
| nhẹ | ghi chú `L08-01`, ghi chú bài giảng §1 mục 6 | "Mọi kết luận… dựa trên thí nghiệm" quá tuyệt đối | — | "các kết luận về hiệu quả của DQN gốc chủ yếu dựa trên thí nghiệm" | đã sửa ở R1 | chấp nhận |
| nhẹ | `L08-01c` | $b$ chưa được gọi tên | Mặt trang | "mini-batch cỡ $b$" | đã sửa ở R1 | chấp nhận |
| nhẹ | `L08-02`, ghi chú `L08-02`, ghi chú bài giảng | "Độ nhảy" là từ khẩu ngữ; ghi chú dùng "mạch" (nhãn quy trình) | Mặt trang và ghi chú | "độ thay đổi"; "các phần 2 đến 7" | đã sửa ở R1; áp dụng cho `L08-29` | chấp nhận |
| nhẹ | `L08-01`, `L08-02`, `L08-02b`, `L08-02c` | Bốn trang mở bài gắn `lec-08-topic-01` (chủ đề "Giới hạn của bảng") | `data-note-topic-id` | Chủ đề mới `lec-08-topic-17` cho phần mở đầu; topic-01 giữ cho `L08-M2T`, `L08-03` | đã sửa ở R1 (deck, ghi chú bài giảng, bản đồ chủ đề, `outline.md`) | chấp nhận |
| nhẹ | `L08-02c` | Dòng 2 "bản sao mạng cố định" bỏ qua việc đồng bộ; các dòng "X: Y" chưa là câu điều kiện | Mặt trang | "đích từ bản sao đồng bộ định kỳ"; dòng 3, 4, 6 mở bằng "Khi …" | đã sửa ở R1 (ngoại lệ mật độ 85 âm tiết ghi trong storyboard) | chấp nhận (mục do điều phối viên thêm) |

- Bước R1 (biên tập viên): áp dụng 15 mục; mục 5 chỉ ghi kế hoạch; mục 9 sửa một phần (lý do ở bảng). Số đo mật độ mới và ngoại lệ (`L08-01` hộp luận đề một câu; `L08-02b` 8 dòng; `L08-02c` 85 âm tiết) ghi trong `storyboard.md`, mục "Rà lại mạch 1 (bước R1)" và "Ngoại lệ mật độ". Chờ điều phối viên duyệt.
| R1 | mạch 1 (rà lại) | chấp nhận; `L08-02c` 84–85 âm tiết (< 1,5 × trần) giữ với ngoại lệ ghi trong storyboard vì sáu dòng đều là câu trả lời có điều kiện | diff; `check.py` mạch 1; xem ảnh |
- Bước S10 (`L08-07`, biên tập viên): tiêu đề "Mạng giá trị hành động"; chỉ giữ giao diện: dòng "Nhắc lại:" $\hat q(s,a,w)=x(s,a)^\top w$, "Định nghĩa." $\mathbf q_\theta:\mathcal O\to\mathbb R^{\lvert\mathcal A\rvert}$, $Q_\theta(o,a)=[\mathbf q_\theta(o)]_a$, hình mới `q-vector.svg` (ô lớn nhất đánh dấu bằng viền kép và tam giác), dòng "$\max_a$ cho mục tiêu; $\arg\max_a$ cho hành động tham lam", dòng "Giả thiết:" $O_t$ đủ Markov. Hai thẻ "Phản ví dụ một mạng", "Tách hai bản sao" bỏ khỏi trang, chuyển sang `L08-07b`, `L08-07c`. 51 âm tiết, 4 dòng, đáy 666 px. Theo yêu cầu sửa của điều phối viên: dòng 3 rút còn "$\max_a$ cho mục tiêu; $\arg\max_a$ cho hành động tham lam." (bỏ ý một lần tính lặp nhãn hình và chữ "lam." lẻ dòng). Ghi chú bài giảng: mục "Mạng giá trị hành động" với Định nghĩa 08.1, Nhận xét 08.2, Ví dụ 08.3 và hình; phần hai mạng chuyển thành mục tạm "Đích di động và mạng mục tiêu" sau "Bốn khung và tính Markov". `no-ai-slop` Edit trên mặt trang, ghi chú diễn giả và mục ghi chú bài giảng mới, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S10 | `L08-07`, `q-vector.svg` (mới) | yêu cầu sửa (dòng 3 lặp nhãn hình, chữ lẻ dòng), rồi chấp nhận | diff; tính lại xác suất $\epsilon$-tham lam trong note; xem ảnh 1600 |
- Bước S11 (`L08-32`, biên tập viên): tiêu đề "Bốn khung và tính Markov"; hai thẻ chữ thay bằng hình mới `frame-stack-markov.svg` (một khung: biết vị trí, hai hướng có dấu hỏi; bốn khung: bốn vị trí cách đều, ba vòng rỗng nét đứt và một chấm đặc, mũi tên hướng); một dòng tự đủ nghĩa nêu điều kiện Markov của $O_t$; "Câu hỏi:" và "Lời giải:" (`.fragment`). 44 âm tiết (trước 68), 3 dòng, đáy 647 px. Ghi chú bài giảng: mục "Bốn khung và tính Markov" viết lại với Ví dụ 08.4 (tọa độ quả bóng, vận tốc $(4,-3)$, vị trí dự đoán $(26,28)$), hình và đoạn đọc hình, ba loại thông tin bốn khung có thể thiếu, "Trong thực hành.", kiểm tra nhanh; bỏ câu về đặc tả tái lập (trùng mục Atari) và câu lấy tài liệu làm chủ ngữ. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S11 | `L08-32`, `frame-stack-markov.svg` (mới) | chấp nhận; còn mở (nhẹ): nhãn $t-3$, $t-1$ chạm vòng tròn trong hình, sửa ở lượt rà cuối | diff; xem ảnh 1600; kiểm số Ví dụ 08.4 |
- Bước S12 (`L08-07b`, biên tập viên): trang mới "Ví dụ: một tham số tạo cả dự đoán lẫn đích" sau `L08-32` (topic-02): $Q_\theta=\theta$, $R_{t+1}=1$, $\gamma=0{,}9$, $\theta_0=0$, $\alpha=0{,}5$; $q=0$, $y=1$; $\theta_1=0{,}5$; đích mới $1{,}45$; "Diễn giải:" sai số $0{,}95$ so với $0{,}5$ khi đích đứng yên. Hình mới `moving-target-step.svg`. 27 âm tiết, 6 dòng, 1 công thức hiển thị, đáy 698 px. Đóng một phần phát hiện `L08-07` (phản ví dụ có số); `L08-07c` còn mở. Ghi chú bài giảng: Ví dụ 08.5, hình, đoạn dãy lặp và Mệnh đề 07.37 trong mục tạm "Đích di động và mạng mục tiêu". `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S12 | `L08-07b` (mới), `moving-target-step.svg` (mới) | chấp nhận; đáy 698 px giữ; quy tắc chung `min-width: 900px` của `material-viewer.css` làm hình nhỏ bị phóng trong viewer — hạ tầng dùng chung, không sửa trong đợt này, báo người dùng | diff; tính lại dãy $\theta_{n+1}=0{,}95\theta_n+0{,}5$; xem ảnh 1600 |
- Bước S13 (`L08-07c`, biên tập viên): trang mới "Mạng mục tiêu" sau `L08-07b` (topic-02): "Nhu cầu:" đích tính bằng $\theta$ đổi $1\to1{,}45$; "Định nghĩa." $Q_{\theta^-}$ cùng kiến trúc với mạng trực tuyến (online network), chỉ tính đích, không nhận gradient; khởi tạo $\theta^-\leftarrow\theta$, đồng bộ khi $k_{\mathrm{opt}}\bmod C=0$ sau bước tối ưu; hình `target-network-timeline.svg` vẽ lại (trục $k_{\mathrm{opt}}$, $\theta^-$ bậc thang); "Diễn giải:" đích $1$ trong $C$ bước khi $\theta^-=0$. 51 âm tiết, 4 dòng, đáy 687 px. Ghi chú diễn giả: không bảo đảm hội tụ. Ghi chú bài giảng: mục tạm tách thành "Một tham số tạo cả dự đoán lẫn đích" và "Mạng mục tiêu" (Định nghĩa 08.3, vai của từng điều kiện, Ví dụ 08.6, so sánh tốc độ cho thấy mạng mục tiêu không làm ví dụ một tham số nhanh hơn, "Trong thực hành." với nguồn Mnih và cộng sự 2015 và Lillicrap và cộng sự 2016). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S13 | `L08-07c` (mới), `target-network-timeline.svg` (vẽ lại) | chấp nhận; giữ đoạn so sánh tốc độ trung thực trong note (đã tính lại hệ số $0{,}9+0{,}1\cdot0{,}5^C$, $C=3$: $0{,}9125$ so với $0{,}95^3$); hình là sơ đồ hai làn, mũi tên nét đứt chỉ phép sao chép | diff; tính lại Ví dụ 08.6; xem ảnh 1600 |
- Bước S14 (`L08-08`, biên tập viên): tiêu đề "Đích hồi quy"; dòng "Ký hiệu:" định nghĩa $Z_{t+1}\in\{0,1\}$ trước khi dùng; "Định nghĩa." đích hồi quy (còn gọi là mục tiêu cập nhật) của mẫu chuyển $(O_t,A_t,R_{t+1},O_{t+1},Z_{t+1})$; công thức $y_t$ hiển thị; dự đoán $q_t$, sai số sai phân thời gian (sai số TD) $\delta_t$; dòng hồi quy $q_t$ về $y_t$ khi $\theta^-$ cố định. Bỏ câu kể tiến trình "Sau khi khởi tạo hai mạng…" và "mạng online". 53 âm tiết (trước 28), 4 dòng, đáy 619 px. Ghi chú diễn giả: đích là ước lượng, cố định trong $C$ bước; $Z$ khác cờ cắt ngắn. Ghi chú bài giảng: mục topic-03 viết lại thành "Đích hồi quy" (Định nghĩa 08.4, đoạn đọc, vai của từng điều kiện, nối với hồi quy có giám sát và bước hạ gradient của dạng bảng, Nhận xét 08.5 về kỳ vọng có điều kiện $\mathcal TQ_{\theta^-}$, "Trong thực hành."); bỏ "Kiểm tra nhanh" trùng. Nhận xét 08.5 đáp một phần gợi ý "lặp Q có khớp" (hàng nhẹ ở trên) mà không dẫn Riedmiller (2005); chờ điều phối viên quyết. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S14 | `L08-08` | chấp nhận; giữ Nhận xét 08.5 (kỳ vọng có điều kiện cực tiểu sai số bình phương, có giả thiết, không suy ra hội tụ), không cần trích Riedmiller | diff; xem ảnh 1600 |
- Bước S15 (`L08-09`, biên tập viên): tiêu đề "Ví dụ: đích tại mẫu chuyển kết thúc"; mẫu 2 của ví dụ xuyên suốt "mini-batch hai mẫu chuyển" viết theo chỉ số thời gian $t$ (chỉ số mẫu $i$ giới thiệu ở mạch 4) trong bảng một hàng `R_{t+1} | Z_{t+1} | max_{a'} Q_{θ⁻}(O_{t+1},a') | q_t` ($-2$, $1$, $100$, $-1{,}5$); tính $y_t=-2$, $\delta_t=-0{,}5$; "Câu hỏi:" bỏ mặt nạ; "Lời giải:" $y_t=88$, $\delta_t=89{,}5$; "Diễn giải:" lệch $90$, $\delta_t$ đổi dấu. 41 âm tiết (trước 8 + hộp, trang cũ không có $q_t$, $\delta_t$), 6 dòng và bảng một hàng, đáy 691 px. Ghi chú bài giảng: mục topic-04 viết lại với Ví dụ 08.7 (bảng, tính có và không có mặt nạ, diễn giải), đoạn quy ước $Q(s,\cdot)=0$, đoạn lỗi lan ngược và cờ gộp, "Trong thực hành."; bỏ khối Vấn đề/Trực giác/Hình thức/Kiểm tra nhanh cũ và chữ `done`. Sửa thêm ở mục topic-03 (bước S14): công thức của Nhận xét 08.5 tràn khung trong viewer, chuyển sang `aligned` hai dòng. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S15 | `L08-09` | chấp nhận; hàng bảng tính là dòng dữ liệu (trang 6 dòng chữ + 1 hàng bảng, 41 âm tiết, vừa khung) — ghi ngoại lệ dòng ở storyboard trong bước kế; "Diễn giải:" là fragment: chấp nhận | diff; tính lại $-2$, $-0{,}5$, $88$, $89{,}5$; xem ảnh 1600 |
- Bước S16 (`L08-12`, biên tập viên): tiêu đề "Kết thúc và cắt ngắn" (trang cuối mạch 2); "Ký hiệu:" $U_{t+1}$; bộ sáu thành phần; hình mới `termination-truncation.svg` (hai nhánh $Z=1$ và $U=1,Z=0$ với đích tương ứng, phân biệt bằng viền liền và nét đứt); dòng mặt nạ chỉ $1-Z$, đặt lại khi $Z\lor U$; "Ví dụ." mẫu 1 của ví dụ xuyên suốt bị cắt ngắn: $y_t=4{,}6$, mặt nạ gộp cho sai $y_t=1$. 36 âm tiết (trước 31), 5 dòng, đáy 693 px. Dòng tự đặt lại bỏ khỏi trang, chuyển sang `L08-13`; trong ghi chú bài giảng đoạn tự đặt lại chuyển lên đầu mục bộ nhớ phát lại (topic-06), bỏ tên trường API. Ghi chú bài giảng: mục topic-05 viết lại thành "Kết thúc và cắt ngắn" (Định nghĩa 08.6, đoạn vai hai cờ, hình, Ví dụ 08.8, giả thiết giới hạn không thuộc nhiệm vụ theo Pardo và cộng sự 2018, "Trong thực hành."), đoạn kết phần 2 bằng văn xuôi. Ngoại lệ mật độ `L08-09` ghi vào storyboard. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S16 | `L08-12`, `termination-truncation.svg` (mới) | chấp nhận; Pardo và cộng sự (2018) vào tài liệu tham khảo ở mạch 7 | diff; xem ảnh 1600 |
- Bước S17 (`L08-M3T`, biên tập viên): trang tiêu đề mạch 3 ở đầu section ngoài thứ 3, `id="mach-3"`, khuôn `L08-M2T`: "3. Bộ nhớ phát lại"; dòng dẫn "Muốn mini-batch ít tương quan, phải lưu mẫu chuyển rồi lấy mẫu đều từ bộ nhớ." (17 âm tiết); bốn cụm từ khóa; ghi chú diễn giả 83 âm tiết. `#/3` và mục 3 của `L08-02b` mở đúng trang (hash `#/mach-3`). Chủ đề mới `lec-08-topic-18` cho `L08-M3T` và `L08-28` (tương quan giữa các mẫu chuyển), vì `L08-28` và `L08-14` trước đây cùng topic-07 nên không xếp được mục ghi chú theo thứ tự trang (viewer không cho trùng mã). Ghi chú bài giảng: `## 3. Bộ nhớ phát lại` với bốn mục theo thứ tự trang (topic-18 tách từ đoạn Vấn đề/Trực giác của topic-07; topic-06; mục "Dữ liệu khác chính sách trong bộ nhớ" tách từ topic-06; topic-07 đổi tên "Giới hạn của bộ nhớ phát lại"), nội dung chưa viết lại; phần còn lại dưới tiêu đề tạm "## Hàm mất mát, vòng huấn luyện và bất ổn". `outline.md`: bảng ánh xạ thêm topic-18, sửa topic-02 (`L08-07`, `L08-07b`, `L08-07c`) và topic-07. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S17 | `L08-M3T` | chấp nhận; chấp nhận mã chủ đề `lec-08-topic-18` và bổ sung ánh xạ `L08-07b`, `L08-07c` trong outline | diff; `check.py` |
- Bước S18 (`L08-28`, biên tập viên): tiêu đề "Tương quan giữa các mẫu chuyển liên tiếp"; "Nhu cầu:" $b$ mẫu gần độc lập để gradient mini-batch giảm phương sai; hình mới `correlated-minibatch.svg` (bốn mẫu liên tiếp, hình vuông đặc, so với bốn mẫu rải, tam giác đặc); "Ví dụ." bốn gradient mẫu, phương sai $\sigma^2$, tương quan $0{,}9^k$ (giả thiết minh họa): $\operatorname{Var}\bar g\approx0{,}881\,\sigma^2$ so với $0{,}25\,\sigma^2$, cỡ mẫu hiệu dụng $\approx1{,}1$; dòng gradient dao động theo đoạn quỹ đạo gần nhất. 44 âm tiết (trước 64), 4 dòng, đáy 656 px. Ghi chú diễn giả: phép tính phương sai, giả thiết minh họa, tương quan không nhất thiết làm chệch, ý quá khớp/quên của nguồn tr. 30. Ghi chú bài giảng: mục topic-18 viết lại (nhu cầu nối SGD và giả thiết i.i.d., trực giác, Ví dụ 08.9, hình và đoạn đọc hình, không i.i.d. ngay cả khi lấy rải, "Trong thực hành.", đoạn nối sang bộ nhớ). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S18 | `L08-28`, `correlated-minibatch.svg` (mới) | chấp nhận; mô hình tương quan $0{,}9^k$ là dữ liệu của ví dụ, ghi rõ là giả thiết minh họa trong ghi chú và note | diff; tính lại $14{,}098/16\approx0{,}881$; `check.py` |
- Bước S19 (`L08-13`, biên tập viên): tiêu đề "Bộ nhớ phát lại"; "Nhu cầu:" mẫu rải trên dòng thời gian; "Định nghĩa." $\mathcal D$ là bộ đệm vòng chứa $N$ mẫu chuyển; đầy thì ghi đè mẫu cũ nhất, mini-batch gồm $b$ lần rút đều; hình `replay-buffer.svg` vẽ lại ($N=6$ sau $8$ bước: mẫu $7,8,3,4,5,6$, con trỏ ghi ở mẫu $3$, hai vị trí được rút); "Ví dụ." mỗi lần rút chọn mỗi mẫu $3,\dots,8$ với xác suất $1/6$; "Lưu ý:" lưu quan sát cuối lượt làm $O_{t+1}$ khi môi trường tự đặt lại, không nêu tên trường API. 60 âm tiết (trước 35), 5 dòng, đáy 699 px. Ghi chú diễn giả: vị trí $((k-1)\bmod N)+1$, rút có hoặc không hoàn lại, $N=10^6$, $b=32$ (Mnih và cộng sự, 2015), tên trường phụ thuộc phiên bản API, hệ quả lưu nhầm với mẫu bị cắt ngắn; bỏ lý do sai về tỉ số lấy mẫu quan trọng. Ghi chú bài giảng: mục topic-06 viết lại (Định nghĩa 08.7, vai của ba quy tắc có phản ví dụ, Ví dụ 08.10, hình, môi trường tự đặt lại, "Trong thực hành.", kiểm tra nhanh, đoạn kết). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.

### Rà lại mạch 2 (bước R2)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 2 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R2 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 5 trung bình, 16 nhẹ; điều phối viên chấp nhận toàn bộ (tệp `recheck/R2-decisions.md` trong scratchpad phiên). Bảng dưới ghi trạng thái sau bước R2.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| trung bình (TB1) | `L08-07b`, ghi chú `L08-07c`, ghi chú bài giảng | Ví dụ một tham số ngụ ý đích đứng yên "tốt hơn"; thực tế mạng mục tiêu không đưa $\theta$ tới $10$ nhanh hơn | Nói trung thực tốc độ ($0{,}9125$ so với $0{,}95^3\approx0{,}857$); "Diễn giải:" trung tính; câu nhu cầu "tách tham số tạo đích khỏi tham số được cập nhật" | đã sửa ở R2 (cả câu "đích di động chỉ làm chậm" trong ghi chú bài giảng) | chấp nhận |
| trung bình (TB2) | `L08-07`, `L08-32` | Dòng "Giả thiết:" Markov đặt ở `L08-07` trước khi có ví dụ; `L08-32` định nghĩa lại | Bỏ khỏi `L08-07`; `L08-32` dùng câu "Giả thiết:" đầy đủ | đã sửa ở R2 | chấp nhận |
| trung bình (TB3) | `L08-07b`, `L08-07`, `L08-08` | "Đích" dùng ở `L08-07b` trước cụm "còn gọi là mục tiêu cập nhật" ở `L08-08`; dễ lẫn với "chính sách đích" | Cụm "còn gọi là" ở lần dùng đầu (`L08-07b`); bỏ ở `L08-08`; ghi chú `L08-08` phân biệt với chính sách đích | đã sửa ở R2 (bỏ "Bài 06" trong ngoặc trên mặt trang `L08-07b` để không xuống dòng) | chấp nhận |
| trung bình (TB4) | `L08-12` | Một trang chứa định nghĩa, hình và ví dụ; ví dụ cắt ngắn không có câu hỏi kiểm tra | Tách `L08-12` (Nhu cầu, Ký hiệu, hình, quy tắc mặt nạ) và trang mới `L08-12b` (ví dụ, Câu hỏi, Lời giải, Diễn giải) | đã sửa ở R2 (dòng "Nhu cầu:" rút "cho phép", "khác nhau" để ≤ 20 âm tiết; bộ sáu gộp vào dòng "Ký hiệu:") | chấp nhận |
| trung bình (TB5) | `L08-08` | Dòng "Ký hiệu:" $Z$ không nêu nhu cầu; dòng cuối dài | "Nhu cầu:" mạng không có ô $Q(s,\cdot)=0$; cờ $Z_{t+1}$; dòng cuối rút gọn | đã sửa ở R2 (tách thành hai dòng để mỗi dòng ≤ 20 âm tiết) | chấp nhận |
| nhẹ (1) | `L08-03` và các trang khác | Nhãn "Trực giác." không có trong danh sách nhãn | "Trực quan." | đã sửa ở R2 (deck và ghi chú bài giảng) | chấp nhận |
| nhẹ (2) | `L08-03` | Ví dụ thiếu nguồn bài và số hành động | "Lunar Lander rời rạc hóa (Bài 07)"; "Bảng $Q$ với $4$ hành động" | đã sửa ở R2 ("sau $2\,000$ lượt" chuyển vào ghi chú diễn giả để dòng không xuống dòng) | chấp nhận |
| nhẹ (3) | `L08-31` | Ví dụ thiếu số cụ thể | $H=W=84$, $28\,224$ số; $4$ đến $18$ hành động; nguồn trong ghi chú | đã sửa ở R2 (hình giữ $4\times H\times W$) | chấp nhận |
| nhẹ (4) | `L08-20` | Ký hiệu kích thước | Dùng $[b,4,H,W]$ | ghi nhớ trong storyboard (hàng `L08-20`); làm ở bước `L08-20` | chấp nhận |
| nhẹ (5) | `L08-32` | Định nghĩa Markov không gắn nhãn "Giả thiết:" | Gộp vào TB2 | đã sửa ở R2 | chấp nhận |
| nhẹ (6) | `frame-stack-markov.svg` | Nhãn $t-3$, $t-1$ chạm vòng tròn | Dời nhãn | đã sửa ở R2 (nhãn đặt phía trên vòng tròn) | chấp nhận |
| nhẹ (7) | `target-network-timeline.svg` | Đoạn $\theta^-$ không bằng $\theta$ tại mốc đồng bộ | Vẽ $\theta^-$ bằng giá trị $\theta$ tại $0$, $C$, $2C$ | đã sửa ở R2 (vẽ lại trên một trục giá trị; chú giải vòng tròn rỗng; alt và đoạn đọc hình trong ghi chú bài giảng cập nhật; `L08-16` dùng cùng hình, vẫn hiển thị đúng) | chấp nhận |
| nhẹ (8) | `L08-07c` | $C$ chưa có miền; thiếu câu về $C=1$ | "($C\in\mathbb N_+$)"; ghi chú thêm $C=1$ | đã sửa ở R2 | chấp nhận |
| nhẹ (9) | `L08-07b`, bảng ký hiệu ghi chú bài giảng | Hai dòng tính có thể gộp; $\alpha$ và $\eta$ | Gộp dòng; câu $\alpha$/$\eta$ | câu $\alpha$/$\eta$ đã thêm; gộp dòng thử rồi bỏ vì cột hẹp làm ngắt giữa công thức (đáy vẫn 698 px) | chấp nhận một phần |
| nhẹ (10) | `L08-12` | Ví dụ cắt ngắn | Xử lý trong TB4 | đã sửa ở R2 | chấp nhận |
| nhẹ (11) | ghi chú `L08-08` | "$y_t$ là ước lượng của $q_*$" không chính xác | Mẫu có kỳ vọng $(\mathcal TQ_{\theta^-})(O_t,A_t)$; $q_t$ khác $q_*$ | đã sửa ở R2 | chấp nhận |
| nhẹ (12) | ghi chú bài giảng, Định nghĩa 08.4 | Vai của $\gamma<1$ | "cùng phần thưởng bị chặn giữ $q_*$ hữu hạn" | đã sửa ở R2 | chấp nhận |
| nhẹ (13) | ghi chú bài giảng, đoạn hồi quy | Đạo hàm chưa nêu $y_t$ coi là hằng | "khi coi $y_t$ là hằng" | đã sửa ở R2 | chấp nhận |
| nhẹ (14) | ghi chú `L08-07` | Thiếu xác suất $\epsilon_{\mathrm{exp}}$-tham lam | $0{,}925$, $0{,}025$ | đã sửa ở R2 | chấp nhận |
| nhẹ (15) | ghi chú bài giảng, Ví dụ 08.1 | "lượt huấn luyện" sai bản chất dữ liệu | "lượt của một chính sách cố định" | đã sửa ở R2 (cả ghi chú diễn giả `L08-03`) | chấp nhận |
| nhẹ (16) | ghi chú bài giảng, ghi chú `L08-M2T`, `L08-M3T` | "Phần N" làm chủ ngữ | Viết lại với "chúng ta" hoặc bị động | đã sửa ở R2 (thêm "Mục tiếp theo …", "mục kế tiếp tính …", "Ví dụ 08.7 dưới đây tính …"); ghi chú `L08-02b` (mạch 1) còn "Phần 2 thay bảng…", ngoài phạm vi R2 | chấp nhận |

- Bước R2 (biên tập viên): áp dụng TB1–TB5 và nhẹ 1–16; trang mới `L08-12b` (topic-05; `outline.md` cập nhật ánh xạ). Hai hình vẽ lại hoặc sửa: `target-network-timeline.svg` (một trục giá trị, $\theta^-$ bằng $\theta$ tại mốc đồng bộ), `frame-stack-markov.svg` (nhãn thời điểm). Nhẹ 9 chấp nhận một phần (lý do ở bảng). Số đo trước/sau trong `storyboard.md`, mục "Rà lại mạch 2 (bước R2)"; ngoại lệ `L08-12b` và dòng "Giả thiết:" của `L08-32` ghi ở mục "Ngoại lệ mật độ". `check.py` mạch 2 và `L08-M3T` ở 1600×900, 390×844: không tràn, không lỗi; viewer 826 KaTeX, 0 lỗi. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R2 | mạch 2 (rà lại), `L08-12b` (mới) | chấp nhận; câu duyệt bị rút vài chữ để vừa dòng: chấp nhận; nút điều hướng trên đè tiêu đề dài là hành vi chung của Reveal, không sửa; ghi chú `L08-02b` ("Phần 2 …" làm chủ ngữ) sửa ở lượt rà cuối | diff; `check.py`; xem ảnh `L08-07c`, `L08-12b` |
| S19 | `L08-13`, `replay-buffer.svg` (vẽ lại) | chấp nhận cả năm đề xuất (vế "không lưu quan sát đầu lượt mới" ở ghi chú; "Nhu cầu:" ngắn; bỏ "tối đa"; `note-for-author.md` dòng 15 sửa ở bước `L08-05r`; độ rộng hình trong viewer là quy tắc CSS dùng chung, báo người dùng) | diff; tính lại $56\,448$ số/mẫu; xem ảnh 1600 |
- Bước S20 (`L08-05r`, biên tập viên): trang mới "Dữ liệu khác chính sách trong bộ nhớ" sau `L08-13`, topic mới `lec-08-topic-19`; hai nguồn khác chính sách (hành vi $\epsilon_{\mathrm{exp}}$-tham lam; $\mathcal D$ giữ mẫu của các phiên bản $\theta$ cũ); hình mới `offpolicy-replay.svg`; lý do không cần tỉ số lấy mẫu quan trọng: $A_i$ là đối số điều kiện của $Q_\theta(O_i,A_i)$, tại $O'_i$ phép cực đại được tính trọn; dòng kết: phân phối mẫu của $\mathcal D$ do các hành vi cũ và hiện tại quyết định. 59 âm tiết, đáy 686 px, ghi chú diễn giả 143 âm tiết. Ghi chú bài giảng: mục viết lại với Mệnh đề 08.8 (và chứng minh), Ví dụ 08.11, "Trong thực hành.", kiểm tra nhanh, đoạn kết. `note-for-author.md` dòng 15 sửa lý do. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S20 | `L08-05r` (mới), `offpolicy-replay.svg` (mới) | chấp nhận cả ba đề xuất (dòng dẫn thay "Nhu cầu:"; bước 2 chứng minh giữ ngắn; giữ Mệnh đề 08.8); đã đọc sửa `note-for-author.md` dòng 15 | diff; kiểm $2{,}5\cdot10^5$ bước tối ưu (Mnih 2015: $N=10^6$, cập nhật mỗi 4 bước); xem ảnh 1600 |
- Bước S21 (`L08-14`, biên tập viên): tiêu đề "Giới hạn của bộ nhớ phát lại" (trang cuối mạch 3); hai cột gọn "Làm được" (giảm tương quan ngắn hạn, tái sử dụng mẫu, trộn nhiều đoạn quỹ đạo) / "Không bảo đảm" (độc lập, cùng phân phối cố định; phân phối $\mathcal D$ đứng yên; hội tụ); "Câu hỏi:" $N=6$, $\mathcal D$ chứa mẫu $3,\dots,8$, rút không hoàn lại $b=2$; "Lời giải:" $1/15$ và cặp liền nhau $5/15=1/3$. 59 âm tiết, 7 dòng hiển thị (ngoại lệ hai cột ghi trong storyboard), đáy 653 px. Ghi chú diễn giả viết lại (bỏ "Vì vậy dùng từ…", "Kết luận chốt:"). Ghi chú bài giảng: mục topic-07 viết lại (Nhận xét 08.9, Ví dụ 08.12, "Trong thực hành.", kiểm tra nhanh) và đoạn kết phần 3. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S21 | `L08-14` | chấp nhận; ngoại lệ 7 dòng hiển thị (hai cột so sánh) ghi trong storyboard; câu hỏi hai phần ($1/15$, $1/3$) chấp nhận | diff; tính lại $\binom62$, 5 cặp liền nhau, trung bình 8 lần dùng mỗi mẫu; `check.py` |
- Bước S22 (`L08-M4T`, biên tập viên): trang tiêu đề mạch 4 ở đầu section ngoài thứ 4, `id="mach-4"`, khuôn `L08-M3T`: "4. Hàm mất mát và thuật toán DQN"; dòng dẫn "Muốn cập nhật $\theta$ từ mini-batch, phải lấy gradient chỉ qua dự đoán của mạng trực tuyến." (17 âm tiết); năm cụm từ khóa; ghi chú diễn giả 90 âm tiết; topic-09. `#/4` và mục 4 của `L08-02b` mở đúng trang (hash `#/mach-4`). Ghi chú bài giảng: `## 4. Hàm mất mát và thuật toán DQN` với topic-09, 08, 10, 11 theo thứ tự trang; topic-12 dưới tiêu đề tạm "## Mạng mục tiêu và bất ổn" (mạch 6); nội dung chưa viết lại. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S22 | `L08-M4T` | chấp nhận; bài tập trong note giữ ở mục bài tập cuối chương (đánh số 08.k ở bước `X01`/`X02`); mục topic-12 dời ở bước `L08-M6T` | diff; `#/4` mở đúng trang |
- Bước S23 (`L08-17`, biên tập viên): tiêu đề "Hàm mất mát trên mini-batch"; "Nhu cầu:" gộp $b$ cặp $(q_i,y_i)$ thành một hàm vô hướng của $\theta$; "Ký hiệu:" mẫu $i$ không theo thời gian, $q_i$ khác $q_*$; công thức $q_i$, $y_i$; "Định nghĩa." $L_B$ là sai số bình phương trung bình (MSE) với $y_i$ là hằng theo $\theta$, không viết $\operatorname{sg}$ (giới thiệu ở `L08-10`); hộp $Z/U$ bỏ; "Lưu ý:" $L_B$ không lồi theo $\theta$ (lời hứa R1 mục 5). 57 âm tiết, đáy 683 px, ghi chú diễn giả 134 âm tiết (MSE là lựa chọn của bài, Huber là lựa chọn khác). Ghi chú bài giảng: mục topic-09 viết lại (Định nghĩa 08.10, đạo hàm, vai của ba lựa chọn, Nhận xét 08.11 với phản ví dụ điểm yên ngựa, "Trong thực hành.", kiểm tra nhanh, đoạn kết). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S23 | `L08-17` | chấp nhận cả năm điểm; `L08-10` sẽ trình bày $\operatorname{sg}(y_i)$ như dạng mã cho cùng gradient; nguồn §11.5 và Mnih 2015 Methods vào tài liệu tham khảo | diff; tính lại $-0{,}2$/$-2$ và Hessian $\pm2$; xem ảnh 1600 |

### Rà lại mạch 3 (bước R3)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 3 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R3 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 5 trung bình, 13 nhẹ; điều phối viên chấp nhận toàn bộ 18 mục (tệp `recheck/R3-decisions.md` trong scratchpad phiên). Bảng dưới ghi trạng thái sau bước R3.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| trung bình (TB1) | ghi chú bài giảng, Mệnh đề 08.8 | Giả thiết về hành vi chưa nêu hành vi được phép dùng cả tham số $\theta_t$ học từ lịch sử và nguồn ngẫu nhiên phải độc lập với môi trường | Câu giả thiết đầy đủ (lịch sử tới bước $t$, kể cả $\theta_t$; nguồn ngẫu nhiên độc lập với môi trường) | đã sửa ở R3 | chấp nhận |
| trung bình (TB2) | `L08-05r` | Dòng kết không nêu giả thiết của lý do không cần tỉ số lấy mẫu quan trọng | Dòng dẫn "Hai nguồn khác chính sách đích:"; dòng "Giả thiết:" Markov, động lực không đổi, hành vi chỉ quyết định tần suất $(O_i,A_i)$ | đã sửa ở R3 | chấp nhận |
| trung bình (TB3) | ghi chú bài giảng, Ví dụ 08.11 | Ký hiệu $b$ dùng cho chính sách hành vi trùng cỡ mini-batch | $\mu$ là chính sách hành vi (ký hiệu $b$ của Bài 06) | đã sửa ở R3 | chấp nhận |
| trung bình (TB4) | `L08-28`, ghi chú diễn giả, ghi chú bài giảng | "Cỡ mẫu hiệu dụng" không có công thức trên mặt trang và thiếu tên tiếng Anh | $\sigma^2/\operatorname{Var}\bar g\approx1{,}1$; "cỡ mẫu hiệu dụng (effective sample size), tức số mẫu độc lập cho cùng phương sai" | đã sửa ở R3 (công thức $\sigma^2/\operatorname{Var}\bar g$ ở ghi chú diễn giả và ghi chú bài giảng; mặt trang giữ "cỡ mẫu hiệu dụng ${\approx1{,}1}$" trong dòng "Diễn giải:") | chấp nhận |
| trung bình (TB5) | `storyboard.md` | Bảng hành trình khái niệm còn mô tả bản trước đợt sửa | Bảng hành trình mới cho cụm bộ nhớ phát lại và hai cụm của mạch 2 | đã sửa ở R3 (mục "Hành trình khái niệm (đợt sửa 2026-10-22)") | chấp nhận |
| nhẹ (6) | ghi chú bài giảng, Mệnh đề 08.8 | Kết luận phát biểu "với mọi $(o,a)$ có xác suất dương" chỉ đúng cho quan sát rời rạc | "hầu chắc chắn"; trường hợp rời rạc trong ngoặc | đã sửa ở R3 (định nghĩa $(\mathcal TQ_{\theta^-})(o,a)$ giữ ở công thức hiển thị) | chấp nhận |
| nhẹ (7) | ghi chú bài giảng, Mệnh đề 08.8 | Phạm vi không nêu $\theta^-$ học từ chính dữ liệu của $\mathcal D$ | Câu thêm vào "Phạm vi." | đã sửa ở R3 | chấp nhận |
| nhẹ (8) | ghi chú bài giảng, Nhận xét 08.9 | Xác suất cặp liền nhau với rút có hoàn lại là $2(N-1)/N^2$; câu "lấy mẫu đều" chưa nêu "có hoàn lại" | $2(N-1)/N^2\approx2/N>0$; "Lấy mẫu đều có hoàn lại…" | đã sửa ở R3 | chấp nhận |
| nhẹ (9) | ghi chú bài giảng, ghi chú `L08-14` | "một số ít quỹ đạo" không chính xác | "các đoạn liền của những quỹ đạo do chính tác tử thu thập" | đã sửa ở R3 | chấp nhận |
| nhẹ (10) | ghi chú bài giảng, mục giới hạn | Câu bình luận về chữ "phá vỡ" của nguồn | Câu thay của điều phối viên | đã sửa ở R3 | chấp nhận |
| nhẹ (11) | ghi chú bài giảng, mục tương quan | "Hàm mất mát dao động theo từng đoạn của lượt" chưa có căn cứ | "mức tương quan thật cần đo trên dữ liệu của từng môi trường" | đã sửa ở R3 | chấp nhận |
| nhẹ (12) | ghi chú bài giảng, mục bộ nhớ phát lại | Lý do dùng chung khung chưa đúng (hai chồng trong một mẫu, và giữa hai mẫu liên tiếp) | Câu thay của điều phối viên | đã sửa ở R3 | chấp nhận |
| nhẹ (13) | ghi chú bài giảng, Ví dụ 08.11 | Chưa nêu $Q_{\theta^-}(o,\cdot)$ cũng cực đại tại $a_2$ | Thêm giả sử vào Dữ kiện | đã sửa ở R3 | chấp nhận |
| nhẹ (14) | ghi chú bài giảng, mục tương quan | "nhãn hồi quy" lệch thuật ngữ | "đích hồi quy $y_t$" | đã sửa ở R3 | chấp nhận |
| nhẹ (15) | `L08-28` | Ví dụ chưa nói xét một tọa độ; dòng cuối không phải kết luận có số | "Một tọa độ của…"; "Diễn giải:" bốn mẫu liền nhau giảm phương sai gần bằng một mẫu độc lập | đã sửa ở R3; sau yêu cầu bớt chữ của điều phối viên, ví dụ rút thành ba dòng ngắn (dữ kiện, công thức $\operatorname{Var}\bar g$, "Diễn giải:" cỡ mẫu hiệu dụng ${\approx1{,}1}$), "một tọa độ" và định nghĩa $\sigma^2/\operatorname{Var}\bar g$ ở ghi chú diễn giả và ghi chú bài giảng; không còn ngoại lệ mật độ | chấp nhận |
| nhẹ (16) | `L08-13`, ghi chú diễn giả, ghi chú bài giảng | "chứa $N$" không nói dung lượng; thiếu tên tiếng Anh của bộ đệm vòng | "dung lượng $N$ mẫu chuyển"; "bộ đệm vòng (ring buffer)" | đã sửa ở R3 ("Nhu cầu:" rút thành "mẫu rải theo thời gian" để giữ 60 âm tiết) | chấp nhận |
| nhẹ (17) | `L08-05r` | Mục 1 chưa nói chính sách đích tham lam theo mạng nào | "khác chính sách đích tham lam theo $Q_{\theta^-}$" | đã sửa ở R3 | chấp nhận |
| nhẹ (18) | `L08-14`, ghi chú `L08-M3T` | "Phân phối $\mathcal D$" thiếu "của"; hộp câu hỏi dính hai thẻ; ghi chú tiêu đề mạch chưa nêu giới hạn | "Phân phối của $\mathcal D$ đứng yên."; câu ghi chú `L08-M3T` | đã sửa ở R3; tách hộp câu hỏi không làm: `lecture-slide.css` không có lớp khoảng cách dùng được, không thêm CSS | chấp nhận |

- Bước R3 (biên tập viên): áp dụng 18 mục. Trang đổi: `L08-28`, `L08-13`, `L08-05r`, `L08-14` (mặt trang và ghi chú diễn giả), ghi chú `L08-M3T`. Ghi chú bài giảng: Mệnh đề 08.8 (giả thiết, kết luận hầu chắc chắn, phạm vi), Ví dụ 08.11 ($\mu$, giả sử về $Q_{\theta^-}$), Nhận xét 08.9, các mục tương quan, bộ nhớ phát lại và giới hạn. `storyboard.md`: mục "Hành trình khái niệm (đợt sửa 2026-10-22)" (mạch 2 hai cụm, mạch 3) và bảng số đo "Rà lại mạch 3 (bước R3)". `check.py` `L08-M3T`, `L08-28`, `L08-13`, `L08-05r`, `L08-14`, `L08-M4T` ở 1600×900, 390×844: không tràn, không lỗi; viewer 1231 KaTeX, 0 lỗi, không công thức tràn. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R3 | mạch 3 (rà lại) | yêu cầu sửa (khối ví dụ `L08-28` quá dày, công thức ngắt xấu), rồi chấp nhận; không tách hộp Câu hỏi `L08-14` (không thêm CSS) | diff; `check.py` mạch 3; xem ảnh |
- Bước S24 (`L08-10`, `L08-10b`, biên tập viên): `L08-10` "Dừng gradient ở đích": "Nhắc lại:" bán gradient Bài 07; "Định nghĩa." $\operatorname{sg}$ (stop-gradient; `detach`, `no_grad`); phép chọn theo hành động (gather) $q_i=[\mathbf q_\theta(O_i)]_{A_i}$; hình `dqn-computation-graph.svg` vẽ lại (hai đường tính, nhãn của `L08-15`). Trang mới `L08-10b` cùng tiêu đề: dạng cài đặt $L_B$ với $\operatorname{sg}$ và gradient chỉ qua đường dự đoán; $\nabla_\theta y_i=0$ khi $\theta^-$ riêng, $\operatorname{sg}$ cần khi đích tính bằng chính $\theta$; Câu hỏi một tham số ($-2$ so với $-0{,}2$). `L08-15` xóa. Đáy 664 px và 625 px (trước 972 px, chặn bàn giao); 44 và 44 âm tiết. Ghi chú bài giảng: mục topic-08 viết lại (Định nghĩa 08.12, gradient qua phép chọn, Ví dụ 08.13). `outline.md`: topic-08 gồm `L08-10`, `L08-10b`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S24 | `L08-10`, `L08-10b` (mới), bỏ `L08-15`, `dqn-computation-graph.svg` (vẽ lại) | chấp nhận; phát hiện chặn bàn giao (tràn 972 px) đã đóng; giữ tên hàm của ba thư viện trong note; §9.3, §11.5 vào tài liệu tham khảo | diff; tính lại $-2$/$-0{,}2$; xem ảnh 1600 hai trang |
- Bước S25 (`X01`, biên tập viên): đề bài "Bài tập: một mini-batch" với bảng cùng khuôn ví dụ xuyên suốt (hai mẫu, $\gamma=0{,}9$, $b=2$) và "Câu hỏi:" tính $y_i$, $\delta_i$, $L_B$, $\partial L_B/\partial q_i$; lời giải bỏ khỏi trang (sang `L08-21`); ghi chú diễn giả với "Gợi ý:" thay chỉ dẫn lớp và câu "mồi kiểm tra". 12 âm tiết, đáy 576 px, ghi chú 53 âm tiết. Ghi chú bài giảng: "## Ba bài tập" (bỏ thời lượng); Bài tập 08.1 (cột theo khuôn chung, giả thiết hai biến riêng, gợi ý viết lại, lời giải giữ số). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S25 | `X01` | chấp nhận; đánh số tạm lẫn (08.1 cạnh "Bài tập 2 —") chấp nhận đến bước `X02`, `X03` | diff; tính lại đáp số; `check.py` |
- Bước S26 (`L08-21`, biên tập viên): tiêu đề "Bài tập: một mini-batch" (trang lời giải của `X01`); dòng "Lời giải:" đặt lại $\gamma$, $b$ và dữ liệu hai mẫu; bảng từng bước (đích có mặt nạ $4{,}6$ và $-2$; sai số $1{,}5$, $-0{,}5$; đạo hàm $-1{,}5$, $0{,}5$); $L_B=1{,}25$; "Câu hỏi:" dấu cập nhật với giả thiết hai biến riêng, "Lời giải:" $q_1$ tăng, $q_2$ giảm. 38 âm tiết, đáy 678 px, ghi chú 84 âm tiết (giới hạn khi dùng chung $\theta$). Ghi chú bài giảng: lời giải Bài tập 08.1 thêm giới hạn dùng chung $\theta$ và "Kiểm tra lại.". `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S26 | `L08-21` | chấp nhận; dòng "Lời giải:" của câu kiểm dấu làm câu kết | diff; tính lại; xem ảnh 1600 |
- Bước S27 (`L08-11`, biên tập viên): "Vòng huấn luyện DQN" mở bằng "Nhu cầu:" (mỗi bước môi trường sinh một mẫu chuyển; mỗi bước tối ưu cần một mini-batch) và dòng hai nhịp với $t$, $k_{\mathrm{opt}}$; hộp cũ bỏ. `dqn-training-loop.svg` vẽ lại (script `gen/loop.py`): hai vòng thu thập/tối ưu có chú thích bộ đếm, mọi cạnh có nhãn ($A$ và $\epsilon_{\mathrm{exp}}$-tham lam, $O'$, lưu $(O,A,R,O',Z,U)$, rút đều $b$ mẫu, $y_i$, $\nabla_\theta L_B$), nét đứt $\theta^-\leftarrow\theta$ mỗi $C$ bước tối ưu, phông sans, không nhãn chạm nét; đóng các phát hiện SVG của `review-math.md` (trung bình) và `review-student.md` (trung bình, nhẹ) cho trang này. Ghi chú diễn giả viết lại (bỏ "Tách hai luồng khi giảng", "chuyển tiếp", "mạng online"), thêm ví dụ $F=4$, $C=10\,000$ của Mnih và cộng sự (2015). 31 âm tiết, đáy 684 px, ghi chú 128 âm tiết. Ghi chú bài giảng: phần mở mục topic-10 viết lại, Ví dụ 08.14. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S27 | `L08-11`, `dqn-training-loop.svg` (vẽ lại) | chấp nhận; ví dụ nhịp $F=4$, $C=10\,000$ đặt ở `L08-18a`; giữ ký hiệu 𝒟 và nhãn $O'$ | diff; tính lại $40\,000$, $b/F=8$; xem ảnh 1600 |
- Bước S28 (`L08-18a`, trang mới, biên tập viên): "Thuật toán DQN: đầu vào và khởi tạo" tách từ `L08-18`. "Đầu vào:" $\gamma\in[0,1)$ (sửa miền $[0,1]$ cũ), $\epsilon_{\mathrm{exp}}\in[0,1]$, bộ tối ưu và tốc độ học $\eta>0$, ngân sách $T$ bước môi trường; bảng năm số nguyên dương mỗi số một dòng nghĩa ($N$, $b$, $N_{\mathrm{start}}$ với $b\le N_{\mathrm{start}}\le N$, $F$, $C$); "Đầu ra:"; "Khởi tạo:". `L08-18` bỏ đầu vào và khởi tạo, giữ bước 1–4 cho S29. 60 âm tiết, đáy 686 px, ghi chú diễn giả 123 âm tiết (ví dụ nhịp Mnih và cộng sự 2015 trong ghi chú vì mặt trang đã ở trần); ngoại lệ số dòng (8 dòng hiển thị) ghi trong storyboard. Ghi chú bài giảng: Thuật toán 08.13 (khối `algorithm`; đầu vào, đầu ra, khởi tạo viết lại; các bước lặp cũ giữ chờ S29, S30), vai của từng điều kiện có phản ví dụ, bảng giá trị Mnih và cộng sự (2015, Extended Data Table 1), kiểm tra nhanh. `outline.md`: topic-10 thêm `L08-18a`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S28 | `L08-18a` (mới) | chấp nhận; ngoại lệ 8 dòng hiển thị (bảng định nghĩa năm siêu tham số); trích số của Mnih và cộng sự (2015) theo đúng đơn vị của bảng nguồn, không diễn giải thêm; phản ví dụ $\gamma=1$ trong note chấp nhận | diff; xem ảnh 1600 |
- Bước S29 (`L08-18`, biên tập viên): tiêu đề "Thuật toán DQN: tương tác và lưu"; dòng "Lặp khi $t<T$:"; bốn bước bằng `ol` thường (chọn $A_t$ theo $\epsilon_{\mathrm{exp}}$-tham lam; thực hiện, nhận $R_{t+1}$, $Z_{t+1}$, $U_{t+1}$; lưu mẫu chuyển với quan sát cuối lấy trước khi đặt lại, không nêu tên trường API; đặt lại khi $Z_{t+1}\lor U_{t+1}$, tăng $t$). Ghi chú diễn giả viết lại, bỏ "Mời người học đối chiếu…" và "note bổ sung…" (đóng phát hiện chỉ dẫn giảng viên của trang này). 39 âm tiết, đáy 586 px, ghi chú 135 âm tiết. Ghi chú bài giảng: bước 1–4 của Thuật toán 08.13 khớp trang; đoạn đọc bốn bước (quan sát cuối, lỗi chỉ lộ ở mẫu bị cắt ngắn, Pardo và cộng sự 2018, thứ tự tăng $t$). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
- Bước S29, sửa theo yêu cầu của điều phối viên: bước 4 của `L08-18` không gán lại ký hiệu $O_{t+1}$ ("đặt lại; bước kế bắt đầu từ quan sát đầu lượt mới"); ghi chú diễn giả và Thuật toán 08.13 dùng "quan sát hiện hành" ($O_t$ ở bước 1), nêu rõ $O_{t+1}$ trong mẫu đã lưu là quan sát cuối (đóng lỗi hai nghĩa ở ranh giới lượt của `review-math.md` cho cụm này). Chờ điều phối viên duyệt.
| S29 | `L08-18` | yêu cầu sửa (bước 4 gán lại ký hiệu $O_{t+1}$ cho quan sát đầu lượt mới), rồi chấp nhận | diff; `check.py`; xem ảnh 1600 |
- Bước S30 (`L08-19`, xóa `L08-16`, biên tập viên): tiêu đề "Thuật toán DQN: tối ưu và đồng bộ"; dòng điều kiện tối ưu; bước 5–9 bằng `ol start="5"` (rút đều $b$ mẫu, phép chọn theo hành động, đích trong $\operatorname{sg}$, bộ tối ưu cập nhật rồi tăng $k_{\mathrm{opt}}$, kiểm $C$); dòng "Quay lại bước 1…; khi $t=T$, dừng và trả $\theta$". Bỏ "Gather", "no-grad", "MSE" trần và hộp bước 10. `L08-16` xóa (hình đã ở `L08-07c`, thứ tự đồng bộ và ý đích đổi tại mốc chuyển vào ghi chú diễn giả `L08-19`); `outline.md` bỏ `L08-16` khỏi topic-12. 33 âm tiết, 7 dòng (ngoại lệ ghi trong storyboard), đáy 629 px, ghi chú 129 âm tiết. `L08-20` vẫn tràn 729 px như trước (xử lý ở bước `L08-20`). Ghi chú bài giảng: bước 5–9 của Thuật toán 08.13 khớp trang; đoạn đọc bước 5–9; Ví dụ 08.15 (truy dấu hai bộ đếm); "Trong thực hành." (đánh giá trên lượt riêng; Mnih và cộng sự 2015, $\epsilon=0{,}05$); kiểm tra nhanh; đoạn kết dẫn sang kích thước tensor. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S30 | `L08-19`, bỏ `L08-16` | chấp nhận; ngoại lệ 7 dòng giả mã (≤ 8 dòng theo CLAUDE.md); giữ cả hai câu kiểm tra nhanh trong note | diff; truy dấu lại Ví dụ 08.15 ($t=4,6,8,10$; đồng bộ ở $t=6,10$); `check.py` |
- Bước S31 (`L08-20`, biên tập viên): tiêu đề "Kích thước tensor của mini-batch Atari" (bỏ ẩn dụ "hợp đồng"); "Nhắc lại:" bốn khung xám $H\times W$, $H=W=84$; `tensor-contract.svg` vẽ lại (script `gen/tensor.py`): $[b,4,H,W]$, $[b,\lvert\mathcal A\rvert]$, phép chọn theo $A$ $[b]$, cực đại theo $a'$, $q$, $y$ $[b]$, $L_B$ vô hướng, $U$ không vào $L_B$; dòng kiểu và dòng thiết bị tính (CPU hoặc GPU). Đóng phát hiện tràn khung (729 px → 678 px), $h,w$ lệch $H,W$ (R2 nhẹ 4) và nhãn SVG của `review-student.md` cho trang này. 27 âm tiết, ghi chú 134 âm tiết. Ghi chú bài giảng: mục topic-11 viết lại (Nhận xét 08.14, Ví dụ 08.16, 08.17, "Trong thực hành.", kiểm tra nhanh, đoạn kết phần 4). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S31 | `L08-20`, `tensor-contract.svg` (vẽ lại) | chấp nhận; giữ tên tệp SVG; nhãn "max theo $a'$" chấp nhận | diff; tính lại $903\,168$, $16{,}43$; xem ảnh 1600 |
- Bước S32 (`X02`, `X02b` mới, biên tập viên): tiêu đề "Bài tập: lỗi cài đặt đích DQN"; tách đề (`X02`) và lời giải (`X02b`, cùng tiêu đề). Đề: dòng ngữ cảnh của `step` và `final_obs` (tên giả định; tên trường phụ thuộc phiên bản, ghi trong ghi chú); mã lỗi hai phần (thu thập, mini-batch) không có chú thích trong khối mã (đóng lỗi hiển thị dấu tiếng Việt trong phông máy); "Câu hỏi:" năm lỗi, thêm lỗi `.max()` không chiều. Lời giải: dòng "Lời giải:" tóm năm sửa; mã đã sửa (`final_obs`, `1 - z.float()`, `torch.no_grad()`, `gather`, `max(1).values`). `pre` giữ `style` nội tuyến (lý do trong storyboard). Đóng phát hiện tràn khung (755 px → 674 và 608 px) và các phát hiện `X02` của ba rà soát. Ghi chú bài giảng: Bài tập 08.2 với câu (a)–(e), gợi ý, lời giải từng câu và "Kiểm tra lại.". `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S32 | `X02`, `X02b` (mới) | chấp nhận; ngoại lệ khối mã 9 dòng ở trang lời giải; giữ `style` nội tuyến của `pre` (nhu cầu một trang, chữ mã ≈ 0,75 em); giữ topic-05 | diff; đọc từng dòng hai khối mã; `check.py` |
- Bước S33 (`L08-M5T`, trang mới, biên tập viên): trang tiêu đề mạch 5 "Bộ tối ưu theo gradient" (`id="mach-5"`, đầu section ngoài thứ 5); dòng dẫn 19 âm tiết, năm từ khóa tiếng Việt và tên riêng; ghi chú 86 âm tiết theo nguyên tắc R1-2. `#/5` và mục 5 của `L08-02b` mở `L08-M5T` (hash `#/mach-5`). Ghi chú bài giảng: `## 5. Bộ tối ưu theo gradient` đặt sau phần 4, mục tạm topic-12 dời xuống sau phần 5; câu "không sửa đích hay dữ liệu sai" sửa theo R1-2. `outline.md`: topic-14 thêm `L08-M5T`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S33 | `L08-M5T` | chấp nhận; phần còn lại của mục 5 trong note sửa ở bước `L08-22`–`L08-26` | diff; `#/5` mở đúng trang |
- Bước S34 (`L08-22`, biên tập viên): tiêu đề "Vai trò của bộ tối ưu"; "Nhu cầu:"; hình mới `optimizer-step.svg` thay hộp dẫn chiếu "bước 8 giả mã"; công thức $g_j$, $\theta_j=\operatorname{Update}(\theta_{j-1},g_j)$; "Ký hiệu:" $j=k_{\mathrm{opt}}$, $\eta$, $\epsilon_{\mathrm{opt}}$ khác $\epsilon_{\mathrm{exp}}$; dòng kết theo R1-2. Bỏ "Optimizer", "loss" trần và miền $\rho,\beta_1,\beta_2$ (sang `L08-24`, `L08-25`). 39 âm tiết, đáy 653 px, ghi chú 131 âm tiết. Ghi chú bài giảng: phần mở topic-14 viết lại (Định nghĩa 08.15, hình, giới hạn R1-2, Ví dụ 08.18, "Trong thực hành."); hai câu trái R1-2 ở cuối mục sửa. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S34 | `L08-22`, `optimizer-step.svg` (mới) | chấp nhận; dòng "Nhu cầu:" dạng cụm danh từ giữ; "Update" là tên toán tử trong công thức | diff; tính lại Ví dụ 08.18 ($\theta_1=0{,}5$ với $\eta=0{,}25$); xem ảnh 1600 |
- Bước S35 (`L08-23`, biên tập viên): tiêu đề "Hạ gradient ngẫu nhiên (SGD)"; "Nhu cầu:"; công thức $\theta_j=\theta_{j-1}-\eta g_j$; hai thẻ (không trạng thái phụ; mọi tọa độ cùng $\eta$); "Ví dụ." $\eta=0{,}1$, $g_j=(2;\,0{,}02)$, bước $(-0{,}2;\,-0{,}002)$. 38 âm tiết, đáy 600 px, ghi chú 109 âm tiết. Ghi chú bài giảng: tiểu mục SGD (Định nghĩa 08.16, Ví dụ 08.19, "Trong thực hành."). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S35 | `L08-23` | chấp nhận | diff; tính lại $(-0{,}18;0{,}018)$, hệ số $-9$, $0{,}9$, ngưỡng $\eta<0{,}02$, $0{,}98^{100}\approx0{,}13$ |

### Rà lại mạch 4 (bước R4)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 4 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R4 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 6 trung bình, 14 nhẹ; điều phối viên chấp nhận toàn bộ 20 mục (tệp `recheck/R4-decisions.md` trong scratchpad phiên). Bảng dưới ghi trạng thái sau bước R4.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| trung bình (1) | `L08-17` | "Lưu ý:" quy tính không lồi cho mọi $Q_\theta$ phi tuyến; phản ví dụ $Q_\theta=\theta^2$, $y<0$ cho hàm lồi | "với $Q_\theta$ là mạng nhiều tầng, $L_B$ nói chung không lồi theo $\theta$" | đã sửa ở R4; ghi chú bài giảng thêm phản ví dụ | chấp nhận |
| trung bình (2) | ghi chú `X02b` | "Đường gradient" chỉ nói `no_grad` tương đương $\operatorname{sg}$, không phân biệt hai trường hợp tham số riêng và cùng đối tượng | Câu đề xuất của điều phối viên | đã sửa ở R4 | chấp nhận |
| trung bình (3) | `X02`, `X02b`, ghi chú bài giảng Bài tập 08.2 | Biến mini-batch ghi đè biến bước môi trường (`o`, `a`, `r`) | Đổi thành `ob, ab, rb, ob2, zb, ub` | đã sửa ở R4; hai trang vẫn vừa khung (674, 608 px) | chấp nhận |
| trung bình (4) | `storyboard.md` | Chưa có bảng hành trình cho mạch 4 | Hai bảng cụm "Hàm mất mát và dừng gradient", "Thuật toán DQN"; 30 phút; bảng cũ ghi "bản trước" | đã sửa ở R4 | chấp nhận |
| trung bình (5) | mạch 4 | Cụm thuật toán chưa có ví dụ số trên trang chiếu | Trang mới `L08-19b` "Ví dụ: truy dấu hai bộ đếm" | đã sửa ở R4 (đáy 683 px, không tách) | chấp nhận |
| trung bình (6) | ghi chú bài giảng §4 | Chưa có ví dụ dẫn nhập trước Định nghĩa 08.10 | Đoạn hai mẫu: sai số $1{,}5$, $-0{,}5$; tổng $1$ che sai lệch; trung bình bình phương $1{,}25$ | đã sửa ở R4 (Ví dụ 08.8 không có $q$, nên ghi "mẫu thứ nhất của ví dụ xuyên suốt, cùng số liệu với Ví dụ 08.8") | chấp nhận |
| nhẹ (7) | ghi chú `L08-M4T` | "gradient bị chặn qua đích" | "gradient không đi qua đích" | đã sửa ở R4 | chấp nhận |
| nhẹ (8) | `L08-10` | "một phần tử mỗi hàng" chưa nói phần tử nào | "giá trị của hành động đã lưu" | đã sửa ở R4 | chấp nhận |
| nhẹ (9) | `L08-10` | "trong mã" không nêu thư viện | "trong PyTorch" | đã sửa ở R4 | chấp nhận |
| nhẹ (10) | `L08-17` | "$i$ không theo thời gian" | "$i$ đánh số mẫu …, không phải thời điểm" | đã sửa ở R4 (câu sắp lại để giữ một dòng, đáy 683 px) | chấp nhận |
| nhẹ (11) | `L08-21` | Ký hiệu "$\max$" trong bộ bốn chưa định nghĩa | $m_i=\max_{a'}Q_{\theta^-}(O'_i,a')$ | đã sửa ở R4; dòng $L_B$ thành hàng cuối của bảng để vừa khung | chấp nhận |
| nhẹ (12) | `L08-18` | $O_t$ ở bước 1 chưa nói là quan sát hiện hành | "$O_t$ là quan sát hiện hành" | đã sửa ở R4 | chấp nhận |
| nhẹ (13) | `X02b`, ghi chú `X02b`, ghi chú `L08-20` | `max(1)` thiếu `.values` | `max(1).values` | đã sửa ở R4 | chấp nhận |
| nhẹ (14) | ghi chú `L08-18a`, ghi chú bài giảng | "có đủ $b$ mẫu khác nhau" không nói khi nào bắt buộc | "có thể gồm $b$ mẫu khác nhau (bắt buộc khi rút không hoàn lại)" | đã sửa ở R4 | chấp nhận |
| nhẹ (15) | ghi chú `L08-18a` | "phần 5 viết các quy tắc cụ thể" (phần làm chủ ngữ) | "Quy tắc cập nhật cụ thể của bộ tối ưu nằm ở phần 5." | đã sửa ở R4 | chấp nhận |
| nhẹ (16) | ghi chú `X02` | Câu năng lực chung chung | "Năm lỗi nằm ở ba khâu …" | đã sửa ở R4 | chấp nhận |
| nhẹ (17) | ghi chú bài giảng, Bài tập 08.2 Câu (e) | "dòng mã không báo lỗi" chưa tách riêng `.max()` | "…; riêng phép `.max()` không báo lỗi" | đã sửa ở R4 | chấp nhận |
| nhẹ (18) | ghi chú bài giảng, mục topic-08 | Câu dẫn Bài tập 08.2 chưa nêu hai lỗi | Câu đề xuất | đã sửa ở R4 | chấp nhận |
| nhẹ (19) | ghi chú bài giảng §4 | Bốn câu mở cùng khuôn "… có vai trò riêng." | Bốn câu mở khác nhau | đã sửa ở R4 | chấp nhận |
| nhẹ (20) | `dqn-training-loop.svg`, `X02`, `X02b`, `outline.md` | Glyph ε khác $\epsilon_{\mathrm{exp}}$; topic của hai trang bài tập | ϵ (U+03F5); topic-10 | đã sửa ở R4 | chấp nhận |

- Bước R4 (biên tập viên): áp dụng 20 mục. Trang đổi: `L08-17`, `L08-10`, `L08-21`, `L08-18`, `X02`, `X02b` (mặt trang), ghi chú `L08-M4T`, `L08-18a`, `L08-20`, `X02`, `X02b`; trang mới `L08-19b`; hình `dqn-training-loop.svg`. Ghi chú bài giảng: đoạn hai mẫu trước Định nghĩa 08.10, phản ví dụ $Q_\theta=\theta^2$, bốn câu mở, Bài tập 08.2 đổi tên biến. `storyboard.md`: bảng hành trình mạch 4, mục `L08-19b`, bảng số đo "Rà lại mạch 4 (bước R4)". `check.py` mọi trang mạch 4 và `L08-M5T` ở 1600×900, 390×844: không tràn, không lỗi; viewer 0 lỗi KaTeX. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R4 | mạch 4 (rà lại), `L08-19b` (mới) | chấp nhận; ngoại lệ dòng của `L08-19b` (dòng dữ liệu + bảng 4 hàng + câu hỏi + lời giải, ~45 âm tiết) chấp nhận, ghi vào storyboard ở bước kế | diff; truy dấu lại bảng $t=4,6,8,10$; đọc mã `X02b` với tên biến mới; xem ảnh `L08-19b`, `X02b` |
- Bước S36 (`L08-24`, biên tập viên): "RMSprop"; "Nhu cầu:" giới hạn của SGD với $g_j=(2;\,0{,}02)$ đặt trên trang; "Ký hiệu:" $\odot$, $\oslash$, căn theo từng tọa độ, $v_0=0$, $\rho\in[0,1)$; hai công thức; "Ví dụ." $\rho=0{,}9$: $v_1=(0{,}4;\,0{,}00004)$, bước $\approx-\eta(3{,}16;\,3{,}16)$; "Ý nghĩa:". 48 âm tiết, đáy 602 px, ghi chú 96 âm tiết. Ghi chú bài giảng: tiểu mục RMSprop (Định nghĩa 08.17, Ví dụ 08.20, "Trong thực hành."). Storyboard: ngoại lệ dòng `L08-19b` (R4) ghi vào "Ngoại lệ mật độ". `L08-25` vẫn tràn phải 1285 px như trước (bước sau). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S36 | `L08-24` | chấp nhận; giữ trích Mnih 2015 (RMSProp, tốc độ học $0{,}00025$, mini-batch 32) như hiện tại | diff; tính lại $v_1$, $\sqrt{10}$, Ví dụ 08.20 (0,5% so với 79%); `check.py` |
- Bước S37 (`L08-25`, biên tập viên): "Adam"; "Nhu cầu:" từ RMSprop; "Ký hiệu:" $m_0=v_0=0$, $\beta_1,\beta_2\in[0,1)$; công thức chia hai dòng; "Ý nghĩa:" hiệu chỉnh lệch, $\hat m_1=g_1$, $\hat v_1=g_1\odot g_1$, bước đầu $\approx\eta$ theo dấu gradient. Đóng phát hiện tràn phải (1285 px → 1256 px). 38 âm tiết, đáy 627 px, ghi chú 85 âm tiết. Ghi chú bài giảng: tiểu mục Adam (Định nghĩa 08.18, Ví dụ 08.21, "Trong thực hành."). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S37 | `L08-25` | chấp nhận; hết tràn phải | diff; tính lại Ví dụ 08.21 ($\theta_1=(0{,}015;0{,}015)$, hệ số $3{,}16$ khi bỏ hiệu chỉnh); `check.py` |
- Bước S38 (`L08-26`, biên tập viên): "So sánh ba bộ tối ưu"; "Ký hiệu:" $m_j,v_j$ (trung bình trượt của $g_j$, $g_j\odot g_j$), $\hat m_j,\hat v_j$; bảng `phương pháp | trạng thái phụ | siêu tham số cần chỉnh | lượng trừ khỏi θ_{j-1}`; dòng thí nghiệm có kiểm soát; câu kết R1-2. Ghi chú diễn giả viết lại, bỏ "Trang kế…", "Nhấn mạnh:" và câu "Adam phổ biến…" không nguồn (đóng phát hiện chỉ dẫn giảng viên của trang này). 68 âm tiết (trần 80), đáy 643 px, ghi chú 128 âm tiết. Ghi chú bài giảng: tiểu mục so sánh, "Giới hạn." R1-2, đoạn kết phần 5. Storyboard: bảng hành trình mạch 5. Mạch 5 xong. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S38 | `L08-26` | chấp nhận; bỏ câu "Adam phổ biến" không nguồn; mạch 5 xong | diff; `check.py` mạch 5; xem ảnh 1600 |
- Bước S39 (`L08-M6T`, trang mới, biên tập viên): trang tiêu đề mạch 6 "Bất ổn và phạm vi bảo đảm của DQN" (`id="mach-6"`, đầu section ngoài thứ 6); dòng dẫn 25 âm tiết gọi tên bộ nhớ phát lại và mạng mục tiêu, năm từ khóa (tương quan ngắn hạn, đích di động, mốc đồng bộ, bộ ba bất ổn, thí nghiệm loại bỏ); ghi chú 99 âm tiết theo nguyên tắc R1-2, "độ thay đổi của đích". `#/6` và mục 6 của `L08-02b` mở `L08-M6T` (hash `#/mach-6`). Ghi chú bài giảng: `## 6. Bất ổn và phạm vi bảo đảm của DQN` thay tiêu đề tạm; topic-12 tách thành hai tiểu mục theo thứ tự `L08-27`, `L08-29` (chỉ di chuyển). `outline.md`: topic-12 thêm `L08-M6T`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S39 | `L08-M6T` | chấp nhận cả ba điểm (dòng dẫn gọi tên hai cơ chế; `&nbsp;` trong h2; tên topic-12 sửa ở bước `L08-27`) | diff; `#/6` mở đúng trang |
- Bước S40 (`L08-27`, biên tập viên): "Hai nguồn bất ổn và hai cơ chế giảm"; "Nhu cầu:" (Q-learning bảng hội tụ dưới giả thiết chuẩn; với mạng nơ-ron có thể phân kỳ, tr. 29); bảng `Nguồn bất ổn | Ví dụ | Cơ chế giảm | Điều còn lại` hai hàng, cột ví dụ nhắc lại $\approx1{,}1$ mẫu độc lập và đích $1\to1{,}45$ ngay trên trang. Đóng phát hiện nghiêm trọng của `review-math.md` (tương quan không thuộc bộ ba bất ổn; "bộ ba bất ổn" không còn trên mặt trang) và phát hiện "Trang này" của trang này. Khoảng 73 âm tiết (ngoại lệ bảng so sánh, trần 80), đáy 593 px, ghi chú 148 âm tiết. Ghi chú bài giảng: Nhận xét 08.19, phản ví dụ Mệnh đề 07.37 tách tương quan khỏi bộ ba, Mnih và cộng sự (2015) Extended Data Table 3; dòng topic-12 của bản đồ chủ đề. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S40 | `L08-27` | chấp nhận; lỗi nghiêm trọng "tương quan thuộc bộ ba" đã đóng; ngoại lệ ~73 âm tiết (bảng so sánh, trần 80); câu về Mnih và cộng sự (2015) Extended Data Table 3 (năm trò chơi, cả hai cơ chế cho điểm cao nhất) đối chiếu theo hiểu biết của điều phối viên: giữ | diff; tính lại $0{,}881$, $1{,}45$; `check.py` |

### Rà lại mạch 5 (bước R5)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 5 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R5 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 7 trung bình, 14 nhẹ; điều phối viên chấp nhận toàn bộ 21 mục và tính lại ví dụ hai bước Adam/RMSprop (tệp `recheck/R5-decisions.md` trong scratchpad phiên). Bảng dưới ghi trạng thái sau bước R5.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| trung bình (1) | `L08-22`, ghi chú `L08-22`, `optimizer-step.svg`, Định nghĩa 08.15 | $j$ và $k_{\mathrm{opt}}$ lệch một bước | $j$ bằng $k_{\mathrm{opt}}$ sau khi tăng; $k_{\mathrm{opt}}=j-1$ khi bộ tối ưu chạy; $j\ge1$ | đã sửa ở R5 (dòng "Ký hiệu:", ghi chú, nhãn SVG, Định nghĩa 08.15) | chấp nhận |
| trung bình (2) | `L08-23`, `L08-24` | Ví dụ SGD thiếu hàm và hệ số mỗi bước; "Nhu cầu:" của RMSprop chỉ nêu bước chênh $100$ lần | Dòng ví dụ có $L$, $\theta_{j-1}$; dòng hệ số $1-100\eta$, $1-\eta$, $\eta<0{,}02$; "Nhu cầu:" mới của `L08-24` | đã sửa ở R5; hai thẻ của `L08-23` gộp thành một dòng để giữ ≤ 6 dòng; `<br>` tránh dòng mồ côi | chấp nhận |
| trung bình (3) | `L08-25`, ghi chú `L08-25`, ghi chú bài giảng | "Nhu cầu:" của Adam không có số | $g_1=2$, $g_2=-1$; RMSprop $-3{,}16\eta$, $+1{,}47\eta$; Adam $-\eta$, $-0{,}27\eta$ | đã sửa ở R5; Ví dụ 08.21 mới trước Định nghĩa 08.18, ví dụ Adam cũ đổi số thành 08.22 | chấp nhận |
| trung bình (4) | `L08-26` | "Ký hiệu:" thiếu $\odot,\oslash$ và hệ số của trung bình trượt | Câu đề xuất | đã sửa ở R5; khoảng 73 âm tiết (trần 80), giữ "qua nhiều lần chạy độc lập" | chấp nhận |
| trung bình (5) | `L08-24`, Định nghĩa 08.17, bảng ký hiệu | $\odot,\oslash$ chưa được gọi tên | Câu đề xuất; hàng bảng ký hiệu | đã sửa ở R5 | chấp nhận |
| trung bình (6) | ghi chú bài giảng §5 | Chữ $m$, $k$, $s_j$ trùng nghĩa khác | Chỉ số tổng $\ell$; $e$ cho mẫu trong $\mathcal D$; $\psi_j$ | đã sửa ở R5 | chấp nhận |
| trung bình (7) | ghi chú bài giảng, đoạn kết §5 | "lớp hàm phi tuyến" không phải yếu tố của bộ ba | "việc dùng xấp xỉ hàm" | đã sửa ở R5 | chấp nhận |
| nhẹ (8) | ghi chú `L08-23`, Ví dụ 08.19 | "không phân kỳ" thay cho "hội tụ" | "chỉ hội tụ khi $\eta<0{,}02$"; "$0<\eta<0{,}02$" | đã sửa ở R5 | chấp nhận |
| nhẹ (9) | dòng Nguồn `L08-23`, `L08-24`, `L08-25` | Câu ngụ ý nguồn sai mẫu số | "(đổi chỉ số $t$ của nguồn thành $j$ vì $t$ đếm bước môi trường)" | đã sửa ở R5 | chấp nhận |
| nhẹ (10) | dòng Nguồn `L08-24` | Quy ước $\epsilon_{\mathrm{opt}}$ trong hay ngoài căn | Câu đề xuất | đã sửa ở R5 | chấp nhận |
| nhẹ (11) | `L08-24` | "Ý nghĩa:" chưa có công thức hệ số bước | Câu đề xuất | đã sửa ở R5 | chấp nhận |
| nhẹ (12) | ghi chú `L08-22` | Trạng thái phụ chưa giải nghĩa | Câu đề xuất | đã sửa ở R5 (ghi chú rút câu khác để giữ 150 âm tiết) | chấp nhận |
| nhẹ (13) | ghi chú `L08-23` | Thiếu nối SGD với bán gradient Bài 07 | Câu đề xuất | đã sửa ở R5 | chấp nhận |
| nhẹ (14) | Ví dụ 08.18 | Gradient nêu chưa nói "trên một mẫu"; vị trí trước khi định nghĩa SGD | "trên một mẫu"; dời xuống sau Định nghĩa 08.16 | đã sửa ở R5 (đã dời) | chấp nhận |
| nhẹ (15) | Định nghĩa 08.15 | Update có thể phụ thuộc $j$ | Câu đề xuất | đã sửa ở R5 | chấp nhận |
| nhẹ (16) | ghi chú bài giảng §5 | "Trên trang chiếu…"; câu nối giới hạn | Hai câu đề xuất | đã sửa ở R5 | chấp nhận |
| nhẹ (17) | `optimizer-step.svg` | Mũi tên vòng về mini-batch; thiếu nhánh $\theta_{j-1}$ vào $L_{B_j}$ | Mũi tên vòng kết thúc ở nhãn $\theta_{j-1}$; nhánh vào $L_{B_j}$ | đã sửa ở R5 (script `gen/optchain.py`, viewBox $1250\times250$; alt ở deck và note) | chấp nhận |
| nhẹ (18) | `L08-26` | "lịch giảm" chỉ ở hàng SGD | Ghi một lần trong ghi chú diễn giả | đã sửa ở R5 (ô SGD còn $\eta$) | chấp nhận |
| nhẹ (19) | ghi chú bài giảng, "Kiểm tra nhanh." §5 | Câu hỏi trùng "Giới hạn." | Câu $\beta_1=0$ | đã sửa ở R5 | chấp nhận |
| nhẹ (20) | ghi chú bài giảng §5 | Câu khuôn "Mỗi thành phần … có một việc."; câu R1-2 lặp | Bỏ khuôn; câu R1-2 chỉ ở đoạn sau hình, "Giới hạn", đoạn kết | đã sửa ở R5 (bỏ ở "Trong thực hành." RMSprop và Adam) | chấp nhận |
| nhẹ (21) | ghi chú bài giảng §5 | Đoạn kết lấy "Phần 5" làm chủ ngữ; "được dùng rộng rãi" thiếu nguồn | "Chúng ta đã có…"; "(bài giảng gốc, trang 28)" | đã sửa ở R5 | chấp nhận |

- Bước R5 (biên tập viên): áp dụng 21 mục. Trang đổi: `L08-22`, `L08-23`, `L08-24`, `L08-25`, `L08-26` (mặt trang và ghi chú); hình `optimizer-step.svg`. Ghi chú bài giảng: Định nghĩa 08.15 ($\psi_j$, $j$ sau khi tăng, Update phụ thuộc $j$), đọc hình mới, Ví dụ 08.18 dời sau Định nghĩa 08.16, Ví dụ 08.21 mới (hai bước ngược chiều), ví dụ Adam cũ thành 08.22, chỉ số $\ell$, $e$, "Kiểm tra nhanh." $\beta_1=0$, đoạn kết; bảng ký hiệu thêm $\odot$, $\oslash$. `storyboard.md`: bảng số đo "Rà lại mạch 5 (bước R5)", ngoại lệ `L08-26`, chuỗi Ví dụ mạch 5. `check.py` `L08-M5T`, `L08-22`…`L08-26`, `L08-M6T` ở 1600×900, 390×844: không tràn, không lỗi; viewer 0 lỗi KaTeX, không `.katex-display` tràn ở 1280. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R5 | mạch 5 (rà lại) | chấp nhận; gộp hai thẻ `L08-23` thành một dòng, ba chỗ `<br>` chống dòng mồ côi; tràn ngang 390 px của công thức Q-learning trong mục tiên quyết của note để lượt rà cuối | diff; tính lại ví dụ hai bước RMSprop/Adam; xem ảnh `L08-22`, `L08-25` |
- Bước S41 (`L08-29`, biên tập viên): "Ví dụ: đích của một mẫu chuyển qua mốc đồng bộ"; dòng dữ kiện mẫu 1; hình mới `target-sync-step.svg` (bậc thang $4{,}6\to5{,}5$ tại mốc $C$, $\Delta y_1=0{,}9$); dòng "Tính:"; công thức $\Delta y_i$ (thay $y^{\text{mới}}-y^{\text{cũ}}$ vì KaTeX không nhận "ớ" trong `\text{}`); "Diễn giải:". Ghi chú diễn giả bỏ câu dẫn chiếu và "độ nhảy". 25 âm tiết, đáy 691 px, ghi chú 119 âm tiết. Ghi chú bài giảng: Nhận xét 08.20, Ví dụ 08.23 (mẫu 1 và mẫu 2), đánh đổi $C$, "Trong thực hành.", đoạn kết. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S41 | `L08-29`, `target-sync-step.svg` (mới) | chấp nhận; ký hiệu $\Delta y_i$ thay hiệu mới/cũ; hình bị cắt mép phải trong viewer là quy tắc CSS dùng chung, xét ở lượt rà cuối | diff; tính lại $4{,}6\to5{,}5$, $\Delta y_1=0{,}9$; `check.py` |
- Bước S42 (`L08-30`, biên tập viên): "Bộ ba bất ổn trong DQN"; "Nhắc lại:" định nghĩa; `deadly-triad.svg` vẽ lại (ba hộp yếu tố với dạng trong DQN, $\epsilon_{\mathrm{exp}}$-tham lam, "Học khác chính sách", không nhãn đè nét); dòng giả thiết cấu trúc (ý của `L08-06` cũ); "Kết luận:". Ghi chú diễn giả bỏ "Trang kế…", "ở các trang trước", nêu không kết luận DQN luôn phân kỳ. 59 âm tiết, đáy 662 px, ghi chú 150 âm tiết. Ghi chú bài giảng: tiểu mục "Bộ ba bất ổn trong DQN" (Định nghĩa 07.38 nhắc lại, Mệnh đề 07.37, bảng ánh xạ, Nhận xét 08.21 bốn phần); "bộ ba nguy hiểm" → "bộ ba bất ổn" ở mọi chỗ còn lại trong note. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S42 | `L08-30`, `deadly-triad.svg` (vẽ lại) | chấp nhận (ánh xạ trên hình; bỏ "(Bài 07)" trên mặt trang); còn mở (nhẹ): dòng "Kết luận:" có hai dấu hai chấm liên tiếp, sửa ở lượt rà lại mạch 6 | diff; xem ảnh 1600 |
- Bước S43 (`L08-30b`, trang mới, biên tập viên): "Ví dụ: hai trạng thái với mạng mục tiêu" (tiêu đề rút gọn để một dòng); hình mới `two-state-shared.svg`; dòng dữ kiện TD(0) dự đoán; $w_{n+1}=1{,}08\,w_n$; $w_C=(1{,}8-0{,}8\cdot0{,}9^C)\,w^-$; $C=10$: $1{,}521$ so với $1{,}08^{10}\approx2{,}159$; "Diễn giải:" hệ số $\ge1{,}08>1$ với mọi $C\ge1$ (kiểm $C=1$: $1{,}08$). 37 âm tiết, đáy 641 px, ghi chú 92 âm tiết. Ghi chú bài giảng: Ví dụ 08.24 với phép suy ra $w_C$ và bảng $C=1,5,10,100$, đoạn kết phần 6. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S43 | `L08-30b` (mới), `two-state-shared.svg` (mới) | chấp nhận (tiêu đề rút gọn; bảng giá trị $C$ chỉ trong note) | diff; tính lại $1{,}08$, $1{,}521$, $2{,}159$, $1{,}328$, $1{,}152$; xem ảnh 1600 |
- Bước S44 (`X03`, `X03b`, biên tập viên): `X03` hai thẻ (bỏ bộ nhớ phát lại; bỏ mạng mục tiêu, $C=1$) và "Câu hỏi:", 59 âm tiết (trước khoảng 91, phát hiện nghiêm trọng về mật độ đã đóng), đáy 576 px; `X03b` mới, "Lời giải:" sáu dòng, 60 âm tiết, đáy 582 px, ghi chú 195 âm tiết. Thuật ngữ: sai số TD, lợi tức, bộ nhớ phát lại, bộ tối ưu, thăm dò. Ghi chú bài giảng: Bài tập 08.3 với bốn câu, lời giải "**Câu (a).**"…"**Câu (d).**", "**Kiểm tra lại.**". `X03`, `X03b` chuyển sang topic-12 (`outline.md`). `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S44 | `X03`, `X03b` (mới) | chấp nhận cả ba điểm (sáu dòng văn bản không đánh số; topic-12; bỏ dòng ngữ cảnh); phát hiện nghiêm trọng mật độ `X03` đã đóng; mạch 6 xong | diff; `check.py` |
- Bước S45 (`L08-M7T`, trang mới, biên tập viên): trang tiêu đề mạch 7 "Tổng kết và chuyển tiếp" (`id="mach-7"`, đầu section ngoài thứ 7); dòng dẫn 17 âm tiết, bốn từ khóa; ghi chú 97 âm tiết, nối Bài 09 chỉ nêu tên độ chệch của phép cực đại và Double DQN. `#/7` và mục 7 của `L08-02b` mở `L08-M7T` (hash `#/mach-7`). Ghi chú bài giảng: `## 7. Tổng kết và chuyển tiếp` sau phần 6, gom "Kết luận" và "Kiểm tra tổng hợp và đọc thêm" cũ thành hai tiểu mục (chỉ di chuyển); "Ba bài tập" giữ riêng. `outline.md`: topic-15 thêm `L08-M7T`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S45 | `L08-M7T` | chấp nhận (dòng dẫn rút gọn) | diff; `#/7` mở đúng trang |
- Bước S46 (`L08-34`, `L08-34b` mới, biên tập viên): "Kết quả và giả thiết của bài", bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán` tách hai trang cùng tiêu đề (bốn và ba hàng; thêm hàng mạng giá trị hành động và bộ tối ưu); dòng kết hai cơ chế không bỏ yếu tố nào. Ghi chú diễn giả bỏ mã trang "L08-02" (phát hiện nghiêm trọng đã đóng), "Trang kết dùng như…", "Hợp đồng". 69 và 68 âm tiết (trần 80), đáy 683 và 654 px. Ghi chú bài giảng: bảng mười hàng, tóm tắt chương tám câu có số, công thức cần nhớ, giả thiết hay bị quên. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S46 | `L08-34`, `L08-34b` (mới) | chấp nhận (hai hàng thêm; dạng gọn của $\Delta y_i$; ngoại lệ dòng của bảng tổng kết); mã trang "L08-02" trong ghi chú đã bỏ | diff; xem ảnh 1600 `L08-34` |

### Rà lại mạch 6 (bước R6)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 6 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R6 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 1 nghiêm trọng, 5 trung bình, 12 nhẹ; điều phối viên chấp nhận toàn bộ 18 mục (tệp `recheck/R6-decisions.md` trong scratchpad phiên). Bảng dưới ghi trạng thái sau bước R6.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| nghiêm trọng (1) | `L08-30`, ghi chú `L08-30`, note Nhận xét 08.21 (Phạm vi), note mục 1 (tr. 9–11), storyboard | "$q_*$ thuộc lớp hàm và dữ liệu bao phủ" được nêu như giả thiết đủ cho bảo đảm; ví dụ của Baird có cả hai mà vẫn phân kỳ | Câu đề xuất cho mặt trang, ghi chú, note | đã sửa ở R6; mặt trang "và" thành dấu phẩy để giữ 60 âm tiết; `L08-34b` và tóm tắt chương không có câu cùng lỗi | chấp nhận |
| trung bình (2) | `L08-29`, `target-sync-step.svg` | Dữ kiện chưa nói $\theta^-$, $\theta$ là của thời điểm nào; nhãn phải ghi $Q_{\theta^-}$ | Dòng dữ kiện mới; nhãn $\max_{a'}Q_\theta(O'_1,a')=5$ | đã sửa ở R6 (`gen/sync.py`; `desc`, alt ở deck và note) | chấp nhận |
| trung bình (3) | `L08-30` | "Kết luận:" có hai dấu hai chấm | Câu đề xuất | đã sửa ở R6 | chấp nhận |
| trung bình (4) | `X03b` | Lời giải không nêu dự đoán của hai nhánh; dòng kết chung chung | Sáu dòng đề xuất | đã sửa ở R6, rút chữ để giữ 60 âm tiết | chấp nhận |
| trung bình (5) | note §6, đoạn Mệnh đề 07.37 | Lập luận "không có tương quan" chưa nói cập nhật tất định và trùng cập nhật kỳ vọng | Câu đề xuất | đã sửa ở R6 | chấp nhận |
| trung bình (6) | note Bài tập 08.3 Câu (b) | Dự đoán $C=1$ chỉ nêu dao động | Câu đề xuất (Ví dụ 08.5 hội tụ, Ví dụ 08.24 tăng $1{,}08$) | đã sửa ở R6 | chấp nhận |
| nhẹ (7) | `L08-27` hàng 2, ghi chú | Nguồn thứ hai chưa gọi tên bootstrap | "Đích bootstrap theo tham số đang học"; câu ghi chú | đã sửa ở R6 | chấp nhận |
| nhẹ (8) | `L08-27` "Nhu cầu:" | "Nhu cầu:" là một khẳng định, không nêu nhu cầu | Câu đề xuất | đã sửa ở R6 | chấp nhận |
| nhẹ (9) | `L08-27` ô Ví dụ | "4 mẫu" chưa nói liền nhau | Câu đề xuất | đã sửa ở R6, bỏ "tương đương" để giữ trần 80 | chấp nhận |
| nhẹ (10) | `L08-29` "Diễn giải:" | "sáu thành phần đã lưu" chưa ghi ký hiệu | Ghi bộ sáu thành phần | đã sửa ở R6 dạng $(O_1,\dots,U_1)$ đã lưu (dạng đầy đủ tràn đáy 725 px) | chấp nhận |
| nhẹ (11) | `L08-30b` dòng 1 | Chưa nói khác chính sách | Câu đề xuất | đã sửa ở R6 | chấp nhận |
| nhẹ (12) | `L08-30b` "Diễn giải:" | Thiếu điều kiện $w^-\ne0$ | Câu đề xuất | đã sửa ở R6 | chấp nhận |
| nhẹ (13) | `deadly-triad.svg` | Hộp phải thiếu "hành vi" | "hành vi $\epsilon_{\mathrm{exp}}$-tham lam; mẫu cũ trong $\mathcal D$" | đã sửa ở R6 (vừa hộp) | chấp nhận |
| nhẹ (14) | note Bài tập 08.3 Câu (a) | "Mỗi mẫu chỉ được dùng một lần" chưa chính xác | Câu đề xuất ($b/F$ bước tối ưu) | đã sửa ở R6 | chấp nhận |
| nhẹ (15) | note §6 | Bốn đoạn cùng mở bằng "Một nhầm lẫn thường gặp là" | Đổi cách mở hai đoạn | đã sửa ở R6 (đoạn mốc đồng bộ và đoạn hai trạng thái) | chấp nhận |
| nhẹ (16) | ghi chú `L08-30b` | Chưa nói mục đích của ví dụ | Câu mở đề xuất | đã sửa ở R6; bỏ câu "Phân phối cập nhật chỉ gồm một chuyển…" trùng dòng 1 | chấp nhận |
| nhẹ (17) | `X03` "Câu hỏi:" | "các đại lượng trong thẻ" chỉ vào bố cục | "các đại lượng của mỗi nhánh" | đã sửa ở R6 | chấp nhận |
| nhẹ (18) | `outline.md` tr. 12–13, tr. 29 | Còn "bộ ba nguy hiểm", "nối bất ổn với deadly triad" | "Hai nguồn bất ổn; bộ ba bất ổn xét riêng ở `L08-30`." | đã sửa ở R6 | chấp nhận |

- Bước R6 (biên tập viên): áp dụng 18 mục. Trang đổi: `L08-27`, `L08-29`, `L08-30`, `L08-30b`, `X03`, `X03b` (mặt trang và ghi chú); hình `target-sync-step.svg`, `deadly-triad.svg`. Ghi chú bài giảng: Phạm vi của Nhận xét 08.21 và đoạn tr. 9–11 (lỗi nghiêm trọng đã đóng), đoạn Mệnh đề 07.37, Bài tập 08.3 Câu (a), (b), hai đoạn đổi cách mở, alt hình. `outline.md`: hai dòng ánh xạ nguồn. `storyboard.md`: bảng hành trình mạch 6, bảng số đo "Rà lại mạch 6 (bước R6)", sửa câu giả thiết cấu trúc ở mục `L08-30`. Kiểm: `L08-34b` và tóm tắt chương không có câu cùng lỗi. `check.py` mọi trang mạch 6 và `L08-34b` ở 1600×900, 390×844: không tràn, không lỗi; viewer 0 lỗi KaTeX. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R6 | mạch 6 (rà lại) | chấp nhận; phát hiện nghiêm trọng về giả thiết cấu trúc (ví dụ của Baird) đã đóng; sáu chỗ rút chữ để giữ trần chấp nhận | diff; `check.py` mạch 6; xem ảnh `L08-30` |
- Bước S47 (`L08-K1`, `L08-K1b` mới, biên tập viên): "So sánh Q-learning bảng, tuyến tính và DQN", hai trang cùng tiêu đề. `L08-K1`: dòng "Nhắc lại:" đích chung $y=R+\gamma(1-Z)\max_{a'}\hat Q(O',a')$ với $\hat Q$ lần lượt là $Q$, $x^\top w$, $Q_{\theta^-}$; bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng` (Q-learning bảng, Q-learning bán gradient tuyến tính, DQN); dòng kết hành vi $\epsilon_{\mathrm{exp}}$-tham lam ($\varepsilon$ của Bài 06), không điều kiện dừng nào là tiêu chuẩn hội tụ. `L08-K1b`: bảng `Phương pháp | Giả thiết không được bỏ | Kết luận` (hội tụ hầu chắc chắn tới $q_*$; không bảo đảm chung, có thể phân kỳ; không bảo đảm hội tụ tổng quát). 76 và 79 âm tiết (trần 80), đáy 699 và 622 px, ghi chú diễn giả 136 và 150 âm tiết. Tính lại: $1+0{,}1(0{,}9\cdot2-1)=1{,}08$; $1{,}8-0{,}8\cdot0{,}9^{10}=1{,}521$, $1{,}521^{1/10}\approx1{,}043$; $b/F=32/4=8$; $N=b=F=C=1$ với SGD và mạng tuyến tính cho $\theta\leftarrow\theta+2\eta(y-q)x$, tức $\alpha=2\eta$. Ghi chú bài giảng: tiểu mục mới trong mục 7 (hai bảng đầy đủ, đoạn đọc theo cột, vai từng giả thiết với phản ví dụ, "Trong thực hành." hai trường hợp riêng, đoạn kết); không thêm số hiệu mới. `outline.md`: topic-15 thêm `L08-K1`, `L08-K1b`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt (đổi bốn câu mở bằng "Cột …" thành câu có chủ ngữ là phương pháp; bỏ dạng "…, không phải định lý"). Chờ điều phối viên duyệt.
| S47 | `L08-K1`, `L08-K1b` (mới) | chấp nhận cả năm điểm (giữ "hoặc lợi tức đánh giá đạt ngưỡng" vì ghi chú nói rõ không chứng nhận hội tụ; dời Tóm tắt chương xuống cuối mục 7 ở bước `L08-K4`) | diff; tính lại $1{,}08$, $1{,}521$, $b/F=8$, $\alpha=2\eta$; xem ảnh 1600 |
- Bước S48 (`L08-K2` mới, biên tập viên): "Bài tập: một bước DQN trên CartPole" (đề). Dòng bối cảnh CartPole-v1 ($R=1$ mỗi bước; $Z=1$ khi cột đổ hay xe ra ngoài; $U=1$ ở bước $500$), đã kiểm trong notebook thực hành Bài 04, phần 2 (`max_episode_steps` $=500$, ngưỡng $12^\circ$ và $2{,}4$); dữ kiện $\gamma=0{,}9$, $b=2$, $C=1000$, $k_{\mathrm{opt}}=999$; bảng cùng khuôn `X01` thêm cột $U_i$; "Câu hỏi:" (a)–(d) ba dòng. 41 âm tiết, 8 dòng hiển thị (ngoại lệ ghi storyboard), đáy 683 px, ghi chú diễn giả 91 âm tiết có "Gợi ý:" và nguồn Gymnasium, notebook Bài 04. Đáp số tính trước cho bước `L08-K3`: $y=(10;\,1)$, $\delta=(1;\,-1)$, $L_B=1$, $\partial L_B/\partial q=(-1;\,1)$; mặt nạ gộp $y_1=1$, $\delta_1=-8$; $k_{\mathrm{opt}}=1000$, $1000\bmod1000=0$ nên đồng bộ. Ghi chú bài giảng: "## Bốn bài tập", Bài tập 08.4 (đề, gợi ý; lời giải ở bước `L08-K3`). `outline.md`: topic-15 thêm `L08-K2`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S48 | `L08-K2` (mới) | chấp nhận cả bốn điểm; ngoại lệ 8 dòng (dữ kiện + bảng + câu hỏi) theo khuôn `X01`; dữ kiện CartPole-v1 đối chiếu notebook Bài 04 | diff; tính trước đáp số $y=(10;1)$, $L_B=1$, $\delta_1=-8$, đồng bộ tại $k_{\mathrm{opt}}=1000$ |
- Bước S49 (`L08-K3` mới, biên tập viên): "Bài tập: một bước DQN trên CartPole" (lời giải, cùng tiêu đề với `L08-K2`). Dòng "Lời giải:" đặt lại dữ kiện $(R_i,Z_i,U_i,m_i,q_i)=(1;0;1;10;9)$, $(1;1;0;10;2)$, $\gamma=0{,}9$, $b=2$; bảng `câu | mẫu 1 | mẫu 2` theo khuôn `L08-21`: (a) $y=(10;\,1)$; (b) $\delta=(1;\,-1)$, $\partial L_B/\partial q=(-1;\,1)$, $L_B=1$; (c) mặt nạ gộp $y_1=1$, $\delta_1=-8$, sai vì cắt ngắn không kết thúc MDP; dòng (d) $k_{\mathrm{opt}}=1000$, $1000\bmod1000=0$ nên $\theta^-\leftarrow\theta$; "Kết luận:" chỉ $Z$ che bootstrap, đồng bộ xét sau khi tăng $k_{\mathrm{opt}}$. 43 âm tiết, 8 dòng hiển thị (ngoại lệ ghi storyboard), đáy 681 px, ghi chú diễn giả 193 âm tiết với bốn lỗi thường gặp. Tính lại: $1+0{,}9\cdot10=10$; $(1+1)/2=1$; $1-9=-8$; quên mặt nạ mẫu 2: $y_2=10$, $\delta_2=8$, $L_B=(1+64)/2=32{,}5$; dùng tổng: $L_B=2$, đạo hàm $(-2;\,2)$. Ghi chú bài giảng: lời giải Bài tập 08.4 (Câu (a)–(d) cùng số với trang; mở rộng chiều lệch và thứ tự kiểm $C$; "Kiểm tra lại."). `outline.md`: topic-15 thêm `L08-K3`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S49 | `L08-K3` (mới) | chấp nhận (lý do câu (c) trong ô bảng; ngoại lệ 8 dòng theo khuôn `L08-21`) | diff; tính lại đáp số và $L_B=32{,}5$ khi quên mặt nạ; `check.py` |
- Bước S50 (`L08-K4` mới, biên tập viên): "Trả lời vấn đề trung tâm". Hộp bài toán chép đúng `L08-02c`; năm dòng đánh số 2–6, mỗi dòng một kết luận có điều kiện (nhãn hồi quy cố định với $\theta^-$ cố định; tương quan ngắn hạn giảm, mẫu chưa độc lập với rút đều; gradient chỉ đi qua $Q_\theta(O_i,A_i)$ với $\operatorname{sg}(y_i)$ và chọn theo $A_i$; không bộ tối ưu nào loại được nguồn bất ổn; đủ bộ ba bất ổn thì không bảo đảm hội tụ tổng quát, đánh giá qua nhiều lần chạy); dòng "Nguồn:" bài giảng gốc tr. 12–34, Sutton và Barto (2018) §11.3, §16.5, Mnih và cộng sự (2015). 98 âm tiết (81 không kể dòng nguồn; ngoại lệ ghi storyboard như `L08-02c`), đáy 669 px, ghi chú diễn giả 147 âm tiết với số liệu của từng phần. Dòng 4 viết "đi qua" thay "cập nhật" (gradient đổi mọi thành phần của $\theta$). Ghi chú bài giảng: tiểu mục "Trả lời vấn đề trung tâm" (năm đoạn văn xuôi khớp dòng 2–6, số liệu phát biểu lại, đoạn kết nối Bài 09); "Tóm tắt chương", "Công thức cần nhớ", "Giả thiết hay bị quên" dời xuống cuối mục 7 thành tiểu mục `### Tóm tắt chương`. `outline.md`: topic-15 thêm `L08-K4`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S50 | `L08-K4` (mới) | chấp nhận cả ba điểm; ngoại lệ 98 âm tiết (81 không kể dòng "Nguồn:" bắt buộc, < 1,5 × trần) | diff; `check.py` |

### Trạng thái khi tạm dừng (2026-10-22)

(Bản ghi khi tạm dừng, giữ để đối chiếu; trạng thái hiện hành ở mục "Trạng thái bàn giao" cuối tệp, mọi việc dưới đây đã làm ở S51, S52, R7, F, F2, trừ CSS viewer dùng chung.) Đã xong và đã đẩy: C0, mạch 1–6 (từng trang và lượt rà lại R1–R6), mạch 7 tới `L08-K4`. Còn lại: `L08-33` (câu hỏi tự kiểm tra; còn "bộ ba nguy hiểm", "Đáp án"), `L08-K5` (bài tập về nhà, tài liệu đọc, nối Bài 09), tiểu mục "Kiểm tra tổng hợp…" và mục tài liệu tham khảo của note, lượt rà lại mạch 7, lượt rà toàn deck từ góc nhìn sinh viên, kiểm định cuối. Việc mở: CSS viewer dùng chung (`min-width: 900px`) cắt mép phải hình trong ghi chú; tràn ngang 390 px của công thức Q-learning ở mục tiên quyết; độ dài note dưới chuẩn 8 000 từ.
- Bước S51 (`L08-33`, biên tập viên): "Kiểm tra tổng hợp" thành "Câu hỏi tự kiểm tra": hộp "Câu hỏi: trả lời và nêu kết quả đã dùng." với bốn câu (bộ nhớ phát lại; mạng mục tiêu; mẫu bị cắt ngắn; bộ tối ưu thích nghi); bỏ hộp chỉ đường, "replay", "optimizer", "bộ ba nguy hiểm". Ghi chú diễn giả "Lời giải:" ngắn cho từng câu kèm Định nghĩa 08.6, 08.15, Nhận xét 08.9, 08.19–08.21, và ba hướng thảo luận của nguồn tr. 36; bỏ "Đáp án", "iid", "khám phá". 65 âm tiết (trước 73; trần 80), đáy 586 px, ghi chú 178 âm tiết (lời giải, ≤ 250). Ghi chú bài giảng: `### Câu hỏi tự kiểm tra` (bốn câu, lời giải ngắn, ba hướng thảo luận) và `### Đọc thêm` (đối chiếu giả mã nguồn tr. 21, đã kiểm bằng `pdftotext`, với Thuật toán 08.13) thay tiểu mục cũ; mục 7 không còn "Hợp đồng", "replay", "nhảy", "Đáp án", "bộ ba nguy hiểm", "i.i.d.", "Optimizer", "terminal", "autoreset"; bản đồ chủ đề hàng topic-15 cập nhật. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S51 | `L08-33` | chấp nhận (ghi chú lời giải 178 âm tiết, trần 250; note dạng câu hỏi có lời giải ngay; "Đọc thêm" hoàn thiện ở `L08-K5`) | diff; `check.py`; grep "nguy hiểm", "Đáp án" = 0 |
- Bước S52 (`L08-K5` mới, trang cuối deck, biên tập viên): "Bài tập về nhà và tài liệu đọc" theo khuôn `L06-G04`: bảng `Mạch | Bài tập` (4: 08.1, 08.2; 6: 08.3; 7: 08.4); "Tài liệu đọc:" Sutton và Barto (2018) §11.3, §16.5, Mnih và cộng sự (2015); liên kết "Ghi chú bài giảng" tới viewer, "Bài tập: chưa có" (không liên kết giả tới `exercises.md`); dòng nối Bài 09 có liên kết (chỉ nêu tên độ chệch của phép cực đại trong đích và Double DQN). Hai liên kết trả 200 trên server tĩnh. 62 âm tiết (trần 80), đáy 556 px, ghi chú diễn giả 149 âm tiết. Ghi chú bài giảng: `### Bài tập về nhà và tài liệu đọc` thay "Đọc thêm" ở mục 7; "## Bốn bài tập" thành `## Bài tập củng cố` với ba mức (nhận biết trỏ tới câu hỏi tự kiểm tra; tính toán: 08.1; vận dụng: 08.2–08.4; không thêm bài); `## Tài liệu tham khảo` mới (danh sách kiểm bằng grep trong ghi chú và deck). `outline.md`: topic-15 thêm `L08-K5`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| S52 | `L08-K5` (mới) | chấp nhận cả bốn điểm (mức nhận biết trỏ tới câu hỏi tự kiểm tra; 08.4 ở mức vận dụng; Gymnasium không cần URL); mọi trang đã qua một lượt sửa | diff; hai liên kết trả 200; `check.py` |

### Rà lại mạch 7 (bước R7)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà lại mạch 7 (toán, mạch, mật độ, `no-ai-slop` Detect) | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập R7 | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 1 nghiêm trọng, 9 trung bình, 13 nhẹ; điều phối viên chấp nhận toàn bộ (tệp `recheck/R7-decisions.md` trong scratchpad phiên), mục 4 sửa chỉ dẫn S47. Bảng dưới ghi trạng thái sau bước R7.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| nghiêm trọng (1) | note | Thiếu mục tình huống áp dụng; tóm tắt chương không là mục riêng | `## Tình huống áp dụng và ứng dụng` (Tình huống 08.1, 08.2, Ứng dụng); `## Tóm tắt chương` riêng; thứ tự theo note Bài 07 | đã sửa ở R7; khối `application` được viewer nhận (2 khối); Tình huống 08.1 không nêu số liệu chạy vì không có lần chạy đi kèm | chấp nhận |
| trung bình (2) | ghi chú `L08-33` (4) | Câu (4) chưa nói lựa chọn bộ tối ưu không đổi đích, dữ liệu, lớp hàm | Câu đề xuất | đã sửa ở R7; note câu 4 đồng bộ | chấp nhận |
| trung bình (3) | ghi chú `L08-33` (1), note §7 | $2/N$ thiếu điều kiện mini-batch hai mẫu | "với mini-batch hai mẫu, xác suất hai mẫu rút được liền nhau chỉ khoảng $2/N$" | đã sửa ở R7 (ba chỗ) | chấp nhận |
| trung bình (4) | `L08-K1`, note bảng 1 | Hàng DQN có điều kiện dừng ngoài Thuật toán 08.13 | Chỉ "$t=T$"; dừng sớm ở ghi chú và note | đã sửa ở R7 | chấp nhận |
| trung bình (5) | `L08-K1` | Ô phương pháp ba dòng, đáy sát | "Q-learning tuyến tính" | đã sửa ở R7; áp dụng cả `L08-K1b` để thống nhất; đáy `L08-K1` vẫn 699 px vì ô điều kiện dừng mới ba dòng | chấp nhận |
| trung bình (6) | `L08-34b` | Thiếu hàng Mệnh đề 08.8; dòng kết trên mặt trang | Thêm hàng; dòng kết vào ghi chú | đã sửa ở R7; hàng phạm vi viết "đủ bộ ba bất ổn" và hai công thức chia khối để vừa đáy (664 px) | chấp nhận |
| trung bình (7) | `L08-34b` hàng "Đồng bộ" | Thiếu "$\theta^-$ trước mốc"; công thức gọn | Ô giả thiết đề xuất; công thức đầy đủ nếu vừa | ô giả thiết đã sửa; công thức đầy đủ làm đáy 825–1284 px nên giữ dạng gọn $[\max Q_\theta-\max Q_{\theta^-}](O'_i)$ | chấp nhận |
| trung bình (8) | note | Nguồn trong danh sách chưa được trích trong thân | Trích dẫn 08.16, 08.17, 08.18, §4.3, §6.5–6.6, §9.3; thêm 06.14 | đã sửa ở R7; đối chiếu hai chiều bằng script | chấp nhận |
| trung bình (9) | note §7, ghi chú `L08-K1b` | Phản ví dụ TD(0) chưa nối với Q-learning | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| trung bình (10) | note "Bài tập củng cố", `L08-K5` | Mạch 5 không có bài tập; câu "Mỗi bài có gợi ý…" sai ở mức nhận biết | Bài tập 08.5 (a) SGD $\eta=0{,}03$, (b) $\Delta y_1=0{,}45$; sửa câu; bảng `L08-K5` | đã sửa ở R7; 08.5 đặt ở mức tính toán sau 08.1 (số bài không theo thứ tự xuất hiện) | chấp nhận |
| nhẹ (11) | `L08-K1`, note | $H$, $K$ không định nghĩa | "sau số cập nhật định trước", "sau số lượt định trước" | đã sửa ở R7; note bỏ $H=\infty$ | chấp nhận |
| nhẹ (12) | `L08-M7T` | Từ khóa không khớp trang | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| nhẹ (13) | `L08-K4` | Dòng 2, dòng 5 | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| nhẹ (14) | `L08-34` | "(bốn khung)" thiếu ngữ cảnh Atari | "(Atari: bốn khung)" | đã sửa ở R7 | chấp nhận |
| nhẹ (15) | `L08-K5`, note §7 | Dòng nối Bài 09 | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| nhẹ (16) | note §7, ghi chú `L08-K5` | Câu tệp bài tập riêng chưa có | Bỏ | đã sửa ở R7; mặt trang giữ "Bài tập: chưa có" | chấp nhận |
| nhẹ (17) | note §7 | Đoạn dài | Tách hai đoạn | đã sửa ở R7 | chấp nhận |
| nhẹ (18) | note §7 | Đoạn kết chung chung | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| nhẹ (19) | note Tóm tắt chương | Câu 3 dùng dấu hai chấm | Câu đề xuất | đã sửa ở R7 | chấp nhận |
| nhẹ (20) | `L08-33` | Câu 1, câu 4 dài | Rút | đã sửa ở R7 (58 âm tiết) | chấp nhận |
| nhẹ (21) | ghi chú `L08-K1b`, `L08-K4` | Quá 150 âm tiết | Rút | đã sửa ở R7 (142, 120 theo `notes_count.py`) | chấp nhận |
| nhẹ (22) | note Bài tập 08.4 | Dùng $x$ trùng ký hiệu | Câu đề xuất | đã sửa ở R7 (cũng dùng trong Tình huống 08.1) | chấp nhận |
| nhẹ (23) | note tài liệu tham khảo | Trang phần 7; tên mục | "phần 7 trên trang 12–36"; "## Hướng dẫn đọc thêm và tài liệu tham khảo" | đã sửa ở R7 | chấp nhận |
| nhẹ (24) | `L08-02`, note, `outline.md` | Mục tiêu 5 | Câu đề xuất | đã sửa ở R7; `L08-02` 79 âm tiết sau khi rút mục tiêu 3, 4, 6 | chấp nhận |

- Bước R7 (biên tập viên): áp dụng 24 mục. Trang đổi: `L08-02`, `L08-M7T`, `L08-34`, `L08-34b`, `L08-K1`, `L08-K1b`, `L08-K4`, `L08-33`, `L08-K5` (mặt trang và ghi chú). Ghi chú bài giảng: mục tình huống mới, tóm tắt chương thành mục riêng, Bài tập 08.5, trích dẫn trong thân, tên mục tham khảo. `outline.md`: mục tiêu 5. `storyboard.md`: bảng hành trình mạch 7, bảng số đo "Rà lại mạch 7 (bước R7)". Kiểm: `check.py` 11 trang mạch 7 và `L08-02` ở 1600 và 390 px (không lỗi, không tràn); `viewer_check.py` (2 623 khối KaTeX, 0 lỗi; khối `application` được nhận); `git diff --check`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| R7 | mạch 7 (rà lại), `L08-02` | chấp nhận; phát hiện nghiêm trọng (mục Tình huống áp dụng của note) đã đóng; chấp nhận cả bốn điểm của biên tập viên — dòng 2 `L08-K4` sửa thành "Với $\theta^-$ cố định giữa hai lần đồng bộ, nhãn hồi quy đứng yên." ở bước F | diff; tính lại Bài tập 08.5; `check.py` |

### Rà cuối từ góc nhìn sinh viên (bước F)

| vai | loại tác tử | mô hình | mức suy luận | ghi tệp |
|---|---|---|---|---|
| Rà cuối toàn deck từ góc nhìn sinh viên | Agent `general-purpose` | `claude-opus-5-5` | high | không |
| Biên tập F | Agent `general-purpose` (biên tập viên của đợt sửa) | `claude-opus-5-5` | high | có |

Kết quả rà: 0 chặn bàn giao, 0 nghiêm trọng, 8 trung bình, 9 nhẹ; điều phối viên chấp nhận 16 mục, bác mục 17 (tệp `recheck/F-student-decisions.md` trong scratchpad phiên).

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái | quyết định |
|---|---|---|---|---|---|
| trung bình (1) | `L08-08` | Chưa gọi tên "mặt nạ" lần đầu | Câu đề xuất | đã sửa ở F; note đồng bộ | chấp nhận |
| trung bình (2) | `L08-05r` | Chỉ số $i$ trước khi mini-batch được định nghĩa | Chỉ số thời gian $t$ | đã sửa ở F, cả ghi chú | chấp nhận |
| trung bình (3) | `L08-07c` | "Nhu cầu:" dẫn chiếu ví dụ trước | Đặt lại dữ kiện | đã sửa ở F; "$C\in\mathbb N_+$" chuyển vào ghi chú để giữ đáy | chấp nhận |
| trung bình (4) | `L08-27` | "Nhu cầu:" không nêu nhu cầu; ô Ví dụ thiếu dữ kiện | Phương án A | đã sửa ở F (71 âm tiết) | chấp nhận |
| trung bình (5) | `L08-23` | Hệ số mỗi bước chưa ghi số | Câu đề xuất | đã sửa ở F | chấp nhận |
| trung bình (6) | `L08-25` | "Nhu cầu:" nêu hai bước ngược chiều nhưng trang không có số của Adam | Thêm "Ví dụ.", rút "Ý nghĩa:" | đã sửa ở F (đáy 693 px) | chấp nhận |
| trung bình (7) | `L08-30` | Câu phạm vi bảo đảm khó đọc | Câu đề xuất | đã sửa ở F; vế "hai cơ chế không loại yếu tố nào" của dòng kết chuyển vào ghi chú để giữ 60 | chấp nhận |
| trung bình (8) | `L08-K1` | $H$, $K$ không định nghĩa | Câu đề xuất | đã làm ở R7; kiểm lại ở F | chấp nhận |
| nhẹ (9) | `L08-29` | Dòng dữ kiện, "Diễn giải:" | Câu đề xuất | đã sửa ở F | chấp nhận |
| nhẹ (10) | `L08-19b` | Tiêu đề cột dẫn số bước giả mã | Câu đề xuất | đã sửa ở F; note Ví dụ 08.15 đồng bộ | chấp nhận |
| nhẹ (11) | `L08-13` | Dòng "Lưu ý:" chi tiết cài đặt | Chuyển vào ghi chú | đã sửa ở F | chấp nhận |
| nhẹ (12) | `L08-01b`, `L08-05r` | Dòng tỉ số lấy mẫu quan trọng lặp lại | Chuyển vào ghi chú; thuật ngữ tiếng Anh ở `L08-05r` | đã sửa ở F; ghi chú `L08-01b` giữ thuật ngữ tiếng Anh ở lần dùng đầu của ghi chú | chấp nhận |
| nhẹ (13) | `L08-10` | "mục tiêu" thay vì "đích" | Câu đề xuất | đã sửa ở F | chấp nhận |
| nhẹ (14) | `L08-10b` | Lời giải thiếu bước $y-q$ | Câu đề xuất | đã sửa ở F; công thức cuối giữ liền | chấp nhận |
| nhẹ (15) | `L08-26` | Hai dòng kết | Gộp | đã sửa ở F (60 âm tiết) | chấp nhận |
| nhẹ (16) | ghi chú `L08-M5T`–`L08-M7T` | Giọng "chúng ta" khác M2T–M4T | Giọng khách quan | đã sửa ở F | chấp nhận |
| nhẹ (17) | mọi trang dài | Mũi tên điều hướng đè tiêu đề dài | Sửa CSS chung | bác (hành vi chung của `lecture-slide.css`/Reveal; báo người dùng) | bác |

- Bước F (biên tập viên): áp dụng mục 1–16 và ba việc thêm của điều phối viên: `L08-K4` dòng 2 "Với $\theta^-$ cố định giữa hai lần đồng bộ, nhãn hồi quy đứng yên."; ghi chú `L08-02b` bỏ "Phần N" làm chủ ngữ; note mục Kiến thức tiên quyết, công thức cập nhật Q-learning viết `aligned` bốn hàng với $\delta_t$ (vừa khung 277 px ở viewport 390). Kiểm: `check.py` toàn deck (60 trang, 1600×900 và 390×844): không lỗi console, không tài nguyên hỏng, không cờ tràn đáy; `viewer_check.py` (0 `katex-error`); grep mặt trang và ghi chú không còn "như ví dụ trước", "phần trước", "Trang này", "Đáp án", "bộ ba nguy hiểm", mã trang (một kết quả "ở trang 9 và 11 của bài giảng gốc" là trang nguồn, giữ); `git diff --check`. `no-ai-slop` Edit, tự kiểm theo `eval.md`: đạt. Chờ điều phối viên duyệt.
| F | toàn deck (rà cuối từ góc nhìn sinh viên) | chấp nhận 16 mục + dòng 2 `L08-K4` + ghi chú `L08-02b` + công thức tiên quyết ở 390 px; mục 17 (mũi tên điều hướng) bác, báo người dùng; 21 công thức hiển thị khác cuộn ngang trong hộp ở 390 px (không bị cắt) — hạ tầng viewer, báo người dùng | điều phối viên chạy `check.py` toàn deck (60 trang, hai cỡ): 0 lỗi, 0 tràn; 60 mã trang, 6 trang tiêu đề mạch; xem ảnh `L08-25` |

### Bước F2 (sửa sau kiểm định cuối)

| mục | nội dung | trạng thái |
|---|---|---|
| 1 | `L08-K4` 98 âm tiết > 1,5 × 60 | đã sửa: 90 âm tiết (bỏ "ngắn hạn" ở dòng 3, bỏ "đánh giá qua nhiều lần chạy" ở dòng 6, vế này còn ở ghi chú diễn giả; giữ dòng "Nguồn:" 17 âm tiết); ngoại lệ storyboard cập nhật |
| 2 | `L08-K5` chưa có trong "Ngoại lệ mật độ" | đã thêm (80 âm tiết, 8 dòng hiển thị, lý do bảng ánh xạ của mạch tổng kết) |
| 3 | Khối chữ > 20 âm tiết hiển thị hai dòng | đã ghi một dòng ngoại lệ chung (`L08-02`, `L08-05r`, `L08-17`, `L08-30`, `X02`, `L08-K2`) |
| 4 | Ghi chú `L08-M6T` > 100; lead `L08-M4T` có công thức | đã sửa: ghi chú 95 âm tiết; lead "Muốn cập nhật tham số mạng từ mini-batch, …" 20 âm tiết |
| 5 | `outline.md` "Ánh xạ nguồn" dùng ID cũ | đã cập nhật sang ID hiện hành (`L08-01b`, `L08-01b2`, `L08-05r`, `L08-02c`, `L08-07b`, `L08-07c`, `L08-10b`, `L08-18a`, `L08-19b`); tiêu đề mục bỏ "bản cũ" |
| 6 | Note `\text{mới}` gây cảnh báo KaTeX strict | đã thay bằng $\theta^-_{\mathrm{new}}$ kèm câu giải nghĩa; viewer 1280 và 390 px: 0 cảnh báo, 0 lỗi console |
| 7 | `review-log.md` độ dài note, trạng thái | đã cập nhật dòng độ dài, ghi chú cho mục "Trạng thái khi tạm dừng", thêm "Trạng thái bàn giao" |

- Bước F2 (biên tập viên): kiểm `check.py` toàn deck (60 trang, hai cỡ: không lỗi, không tràn), viewer (2 626 KaTeX, 0 `katex-error`, 0 cảnh báo console, 64 khối nhận dạng), `git diff --check`. Chờ điều phối viên duyệt.

### Trạng thái bàn giao (2026-10-22)

- **Đã xong:** deck Bài 08 bảy mạch, 60 trang (mạch 1 mở đầu đến mạch 7 tổng kết, gồm `L08-K1`–`L08-K5` và `L08-33`); mọi trang qua một lượt sửa theo quy trình sáu mục, bảy lượt rà lại mạch (R1–R7), lượt rà toàn deck từ góc nhìn sinh viên (F) và kiểm định cuối (F2). Ghi chú bài giảng đồng bộ với deck: bảy mục, tình huống áp dụng (Tình huống 08.1, 08.2), tóm tắt chương, năm bài tập củng cố ba mức (Bài tập 08.1–08.5), hướng dẫn đọc thêm và tài liệu tham khảo. `outline.md`, `storyboard.md` (bản đồ mạch, hành trình khái niệm mạch 2–7, mục từng trang, ngoại lệ mật độ) khớp deck.
- **Giới hạn còn lại:**
  - CSS viewer dùng chung (`material-viewer.css`): hình có `min-width: 900px` bị cắt hoặc phải cuộn trong cột hẹp; ở viewport 390 px, 21 công thức hiển thị cuộn ngang trong hộp của chúng (công thức ở mục Kiến thức tiên quyết đã viết lại vừa khung). Sửa cần đổi hạ tầng viewer chung cho mọi bài.
  - Mũi tên điều hướng của Reveal đè tiêu đề dài trên trang đầy: hành vi chung của `lecture-slide.css`/Reveal ở mọi bộ trang; không sửa trong đợt này.
  - Chưa có `materials/lec-08/exercises.md` và notebook thực hành cho Bài 08; thẻ Bài 8 trong `index.html` ghi "Chưa có" cho hai mục này.
| F2 | `L08-K4`, `L08-M4T`, `L08-M6T`, note, outline | chấp nhận; `L08-K4` 90 âm tiết (= 1,5 × trần, có ngoại lệ), phát hiện trung bình của kiểm định cuối đã đóng; điều phối viên ký duyệt bàn giao đợt sửa 2026-10-22 | báo cáo kiểm định cuối (9/9 đạt); `check.py`; diff |

### Sửa hạ tầng viewer sau bàn giao (2026-10-22)

Lượt kiểm sau bàn giao phát hiện trang viewer ghi chú cuộn ngang toàn trang ở 390 px (Bài 08: 441 px). Nguyên nhân: `span.katex-mathml` định vị tuyệt đối trong bảng thoát khỏi vùng cuộn của bảng. Sửa một dòng `position: relative` cho `.markdown-body table` trong `material-viewer.css` (Agent `general-purpose`, `claude-opus-5-5`, high; điều phối viên duyệt). Đo 19 tệp ghi chú/bài tập Bài 01–12: trước có 6 tệp cuộn ngang (note 03, 05, 06, 08, 10; exercises 05), sau cả 19 tệp `scrollWidth` 375 ≤ 390; 1280 px không đổi; 0 `.katex-error`, 0 lỗi console. Hình `img/lec-*` và công thức hiển thị rộng vẫn cuộn trong khung riêng (thiết kế có chủ ý của viewer: hình giữ tối thiểu 900 px để nhãn đọc được), không bị cắt. Điều phối viên đã đo lại: 16/16 hình và 21/21 công thức rộng ở 390 px nằm trong vùng `overflow-x: auto`.

### Sửa CSS chung: mũi tên điều hướng lên (2026-10-22)

Mũi tên lên của Reveal (`controlsLayout:"edges"`, giữa mép trên) đè tiêu đề trên 10 trang đầy của deck 08 (và 4–13 trang ở các deck khác). Thêm quy tắc trong `lecture-slide.css` (media ≥ 500 px, cùng điều kiện với `reveal.css`) chuyển mũi tên lên xuống mép dưới, cạnh mũi tên xuống; chức năng, hướng và mũi tên trái/phải giữ nguyên (Agent `general-purpose`, `claude-opus-5-5`, high; điều phối viên duyệt). Đo 12 deck và template: trang mũi tên lên đè tiêu đề về 0 ở mọi deck; tập trang có mũi tên chạm nội dung sau sửa là tập con của trước sửa; không lỗi console; nhấp chuột và phím mũi tên chuyển đúng hướng. Điều phối viên chạy lại `navoverlap.py` cho deck 08: 0 trang đè; xem ảnh `L08-K1`.

### Ký duyệt cuối của điều phối viên (2026-10-22)

Điều phối viên tự chạy kiểm toàn deck sau mọi commit: `check.py` 60/60 trang ở 1600×900 và 390×844 — 0 lỗi console/trang, 0 tài nguyên hỏng hay ngoài mạng, 0 `.katex-error`, 0 tràn; `navoverlap.py` 0 trang mũi tên đè tiêu đề; 60 `data-slide-id` duy nhất, 60 khối ghi chú, 6 trang tiêu đề mạch (`mach-2`…`mach-7`), không `<style>` cục bộ; 0 lần "Trang này", "Đáp án", "bộ ba nguy hiểm", "như ví dụ trước", "phần trước", "Nhấn mạnh", "Mời", 0 mã trang trong ghi chú; đã xem ảnh `L08-M4T`, `L08-K4`, `X03b`. HEAD = origin/main = `504532b` trước commit này. Kết luận: đợt sửa Bài 08 hoàn tất.

### Rà từng trang của điều phối viên (2026-10-22, sau mọi commit)

Điều phối viên tự đọc mặt trang của cả 60 trang (trích văn bản `faces.txt` trong scratchpad, kèm ảnh 1600 đã xem trong đợt) và đối chiếu với yêu cầu của người dùng: tiêu đề ngắn gọn, học thuật; trang phục vụ chủ đề mạch; khái niệm không đột ngột; chữ vừa phải; không dẫn chiếu ví dụ trang trước; văn phong học thuật.

| mạch | trang | kết luận của điều phối viên |
|---|---|---|
| 1 | `L08-01`, `01b`, `01b2`, `01c`, `02`, `02b`, `02c` | đạt: bìa có luận đề một câu; tiên quyết dạng "Nhắc lại:"/"Ký hiệu:"; sáu mục tiêu theo mạch; nội dung 7 mục khớp `#/N`; vấn đề trung tâm có năm câu trả lời có điều kiện |
| 2 | `M2T`, `03`, `31`, `07`, `32`, `07b`, `07c`, `08`, `09`, `12`, `12b` | đạt: đi đúng vấn đề → ví dụ → định nghĩa → kiểm tra; ví dụ một tham số và mẫu xuyên suốt có dữ kiện ngay trên trang; $Z$, "mặt nạ", $U$ định nghĩa trước khi dùng |
| 3 | `M3T`, `28`, `13`, `05r`, `14` | đạt: tương quan là vấn đề đứng trước cơ chế; lý do không cần tỉ số lấy mẫu quan trọng đúng, có giả thiết trên mặt trang |
| 4 | `M4T`, `17`, `10`, `10b`, `X01`, `21`, `11`, `18a`, `18`, `19`, `19b`, `20`, `X02`, `X02b` | đạt: hàm mất mát → dừng gradient → bài tập có lời giải → vòng hai nhịp → giả mã → truy dấu → tensor → bài tập mã; mã sửa đúng ngữ nghĩa |
| 5 | `M5T`, `22`, `23`, `24`, `25`, `26` | đạt: mỗi quy tắc mở bằng giới hạn có số của quy tắc trước; trang so sánh tự đọc được |
| 6 | `M6T`, `27`, `29`, `30`, `30b`, `X03`, `X03b` | đạt sau một sửa câu chữ ở `L08-30` (hai dấu hai chấm liên tiếp ở dòng "Nhắc lại:") |
| 7 | `M7T`, `34`, `34b`, `K1`, `K1b`, `K2`, `K3`, `K4`, `33`, `K5` | đạt: đủ các trang kết bài theo CLAUDE.md; không khái niệm mới; lời giải trên mặt trang |

## Rà ghi chú diễn giả của điều phối viên (2026-10-22)

Phạm vi: đọc trực tiếp 60 ghi chú diễn giả (Opus 5.5, phiên chính, theo yêu cầu của người dùng sửa trực tiếp), tính lại mọi con số (ε-tham lam 0,925; phương sai 0,881σ² và cỡ mẫu hiệu dụng 1,1; xác suất cặp liền nhau 5/15 = 2/N; vòng đệm; dãy 0,95θ+0,5 và hệ số 0,9125; mini-batch y=(4,6; −2), δ=(1,5; −0,5); RMSprop −3,16η/+1,47η với v₂=0,46; Adam −η/−0,27η; hệ số 1,8−0,8·0,9^C; lịch t=4,6,8,10 và đồng bộ t=6,10; CartPole 10/1/−8). Không phát hiện sai số học. Đối chiếu số hiệu trong ghi chú `L08-33` (Nhận xét 08.9, 08.19–08.21; Định nghĩa 08.6, 08.15) và `L08-K5` (Bài tập 08.1–08.5) với `lecture-note.md`: khớp. Đối chiếu dòng chuyển tiếp sang Bài 09 với `lecture-09-double-dqn-va-gradient-chinh-sach.html`: khớp. `no-ai-slop` Detect trên ghi chú: không có mở đầu "Trang này", không lấy tài liệu làm chủ ngữ, không câu hỏi tu từ.

| mức độ | trang chiếu | vấn đề | đề xuất sửa | trạng thái |
|---|---|---|---|---|
| trung bình | `L08-08` | "Nó cố định trong $C$ bước" đứng sau câu về $q_t$ nên đọc thành dự đoán cố định | gắn câu với $y_t$ và đặt trước câu về $q_t$ | đã sửa |
| nhẹ | `L08-31` | hai câu liền nhau cùng nêu $84\times84$ và $4$ đến $18$ hành động | bỏ mệnh đề lặp, giữ câu có nguồn | đã sửa |
| nhẹ | `L08-30b` | "hệ số tăng theo $C$, nhỏ nhất $1{,}08$" lẫn hệ số chu kỳ với hệ số mỗi bước | nêu hệ số chu kỳ $1{,}521$ và tương đương $1{,}043$ mỗi bước, so với $1{,}08$ | đã sửa |

Ghi chú bài giảng (dòng 1151, 1209, 1229) đã viết đúng hai hệ số nên không đổi. Kiểm trình duyệt `check.py` trên ba trang ở 1600×900 và 390×844: không lỗi, không `.katex-error` trong ghi chú, nội dung trong khung; mặt trang không đổi.

## Đổi thuật ngữ "đích" thành "mục tiêu" (2026-10-22)

Yêu cầu người dùng: "từ đích dùng nhiều nhưng có vẻ là văn nói, có thể dùng 'mục tiêu' hoặc từ học thuật hơn". Quyết định của điều phối viên: target hồi quy/bootstrap ($y$, $y_i$, $y_t$) gọi là "mục tiêu" ("mục tiêu hồi quy", "mục tiêu bootstrap", "mục tiêu di động"), khớp "mục tiêu TD", "mục tiêu bootstrap" của Bài 05–07; giữ "chính sách đích" (target policy) vì đây là thuật ngữ đã dùng ở Bài 06–07; "mạng mục tiêu" giữ nguyên.

- Tác tử biên tập: Agent `general-purpose`, `model: opus` (claude-opus-5-5), `effort: high`; `no-ai-slop` Edit cho câu viết lại. Phạm vi: deck 08 (mặt trang, ghi chú, alt), 7 SVG (`deadly-triad`, `tensor-contract`, `dqn-computation-graph`, `dqn-training-loop`, `moving-target-step`, `termination-truncation`, `target-sync-step`), `lecture-note.md`, `outline.md`, `storyboard.md`, `note-for-author.md`. Khoảng 148 thay thế trong deck, 303 trong ghi chú bài giảng; 12 câu deck viết lại cục bộ để giữ trần mật độ hoặc tránh trùng nghĩa với "mục tiêu học tập" (`L08-02`, `L08-02c`, `L08-07b`, `L08-07c`, `L08-08`, `L08-29`, `X03b`, `L08-K5`, `L08-22`).
- Quyết định của điều phối viên: **chấp nhận**, kèm một yêu cầu sửa (gửi lại cùng tác tử): ghi chú `L08-33` lặp "mục tiêu: mục tiêu" → "$y_i$ đứng yên…"; tác tử sửa thêm bốn câu lặp tương tự trong ghi chú bài giảng (dòng 1018, 1022, 1060, 1238). Kiểm lại: **chấp nhận**.
- Mật độ: không trang nào vượt trần mới. `L08-02c` (vấn đề trung tâm) 86 → 88 âm tiết, dưới 1,5× trần; điều phối viên duyệt ngoại lệ đã cập nhật trong `storyboard.md`.
- Còn lại: 22 lần "đích" trong deck và ghi chú bài giảng, tất cả là "chính sách đích" (điều phối viên kiểm bằng grep).
- Kiểm của điều phối viên: `check.py` 60 trang ở 1600×900 và 390×844, không lỗi, không `.katex-error`, mọi `bottom` ≤ 702; đã xem ảnh chụp `L08-07b`, `L08-10`, `L08-12`, `L08-29`, `L08-30`: nhãn SVG nằm trong khung. Trình xem ghi chú bài giảng: 0 `.katex-error`, 0 khối `:::` lạc, 64 khối nhận dạng, không cuộn ngang ở 390 px, không yêu cầu mạng ngoài (điều phối viên tự chạy).
- Ngoài phạm vi: Bài 09 còn dùng "đích" (deck và ghi chú), chưa đổi.

## Giai đoạn III: bài tập `exercises.md` (2026-10-22 → 2026-10-23)

Yêu cầu người dùng (/goal): "làm phần bài tập và phần thực hành (dùng deep q learning cho Cartpole, Lunar Lander, Flappy bird trong cùng một notebook, có visualize hiệu quả và visualize video, giống các notebook trước)".

| vai trò | loại tác tử | mô hình | effort | đầu ra | quyết định của điều phối viên |
|---|---|---|---|---|---|
| soạn bài tập (ghi tệp) | `general-purpose` | opus (claude-opus-5-5) | high | `materials/lec-08/exercises.md`, Bài tập 08.6–08.19 (3 nhận biết, 6 tính toán hoặc chứng minh, 5 vận dụng); `no-ai-slop` Edit + `eval.md` | yêu cầu sửa (16 mục), rồi yêu cầu sửa (4 mục), rồi chấp nhận |
| rà soát RL và toán (chỉ đọc) | `general-purpose` | opus | high | tính lại mọi số bằng script riêng; đối chiếu số hiệu ghi chú, trang nguồn 21, 28, 32, 36, liên kết `#/h/v` | chấp nhận báo cáo: 0 chặn, 0 nghiêm trọng, 1 trung bình (08.18 khoảng lợi tức $[1,100]$), 7 nhẹ |
| rà soát sinh viên + sư phạm + `no-ai-slop` Detect (chỉ đọc) | `general-purpose` | opus | high | trình xem ở 1600×900 và 390×844, ảnh chụp | chấp nhận báo cáo: 0 chặn, 0 nghiêm trọng, 7 trung bình ($\rho$ hai nghĩa; 08.9(c) chỉ đúng với SGD; tên PyTorch chưa nêu ở 08.15; $r_0$ trùng cột phần thưởng; gợi ý 08.18(d) lộ lời giải; công thức hai cột bị cắt), 11 nhẹ |
| kiểm lại phần đã sửa (chỉ đọc) | cùng tác tử rà soát RL và toán | opus | high | 1 trung bình (đoạn PyTorch dính vào mục (b) của danh sách), 3 nhẹ | chấp nhận; cả 4 mục đã sửa |

Nguồn: không có bài tập tuần 8 trong `RL-hk2-2025-2026/resources/`; bài tập dựa trên ghi chú bài giảng, bài giảng gốc `lecture8-dqn.pdf` và tài liệu ngoài được trích cụ thể; số liệu tự xây dựng được ghi rõ. Không lặp Bài tập 08.1–08.5 của ghi chú; bảng `Mạch | Mở phần | Bài tập` trỏ tới chúng và các trang bài tập trên deck.

Kiểm của điều phối viên: tự tính lại $c(C)$, xác suất cặp liền nhau, khoảng tin cậy 08.19 và giá trị $22{,}2$ ở 08.18; trình xem ở 1600×900 và 390×844 với mọi khối mở: 0 `.katex-error`, 14/14/14 khối, 0 `:::` lạc, không cuộn ngang toàn trang, không lỗi console, không yêu cầu mạng ngoài; cấu trúc khối 08.15 sau sửa là P, UL(a–b), P, PRE, P, UL(c–d); 0 "đích", "hãy", "Đáp án". Ở 390 px còn 25 phần tử cuộn trong khung riêng (bảng nhiều cột, vài công thức dài), không cuộn toàn trang.

Ngoài phạm vi, để xử lý sau: phần "Bài tập củng cố" của ghi chú bài giảng xếp Bài tập 08.5 trước 08.2 và mục "Mức nhận biết" rỗng; phông chữ đơn cách của trình xem đặt sai dấu tiếng Việt trong khối mã (vấn đề chung của `material-viewer.css`).

### Đồng bộ sau bài tập: `L08-K5`, `index.html`, ghi chú bài giảng (2026-10-23)

Tác tử biên tập (Agent `general-purpose`, opus, high; `no-ai-slop` Edit): `L08-K5` có bảng `Mạch | Bài tập` cho phần 2–7 (Bài tập 08.6–08.19 và "ghi chú: 08.1–08.5"), dòng "Tài liệu đọc:", cặp liên kết "Ghi chú bài giảng · Bài tập", dòng chuyển sang Bài 09; ghi chú diễn giả viết lại (148 âm tiết). Mật độ 48 âm tiết; cột bảng 9 dòng hiển thị vượt trần 6 dòng, ngoại lệ kiểu bảng tổng kết ghi trong `storyboard.md` (bản một cột bị loại vì chạm chân trang). `index.html` thẻ Bài 8: liên kết "Mở bài tập"; mô tả "đích hồi quy" → "mục tiêu hồi quy". Ghi chú bài giảng, mục "Bài tập về nhà và tài liệu đọc": thêm một đoạn trỏ tới `exercises.md` với ánh xạ theo phần khớp bảng `L08-K5`.

Quyết định của điều phối viên: **chấp nhận**. Điều phối viên đã xem ảnh chụp `L08-K5` ở 1600×900 (bảng và cột phải trong khung, đáy 639 px) và thẻ Bài 8 ở 1600 px; đối chiếu bảng `L08-K5` với bảng mở đầu của `exercises.md`.

## Thực hành: `thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb` (2026-10-23)

Yêu cầu người dùng: DQN cho CartPole, Lunar Lander, Flappy Bird trong cùng một notebook, có trực quan hóa hiệu quả và "video", giống các notebook trước (yêu cầu thường trực trong bộ nhớ: standalone, `%pip` ở ô đầu, Markdown trước mỗi ô chính, trình phát `<canvas>` từ mảng trạng thái, dải ảnh, bước tính tay có `assert`, công bố mọi thử nghiệm sơ bộ).

| vai trò | loại tác tử | mô hình | effort | đầu ra | quyết định của điều phối viên |
|---|---|---|---|---|---|
| soạn notebook, giai đoạn 1 (thử nghiệm, chỉ ghi scratchpad) | `general-purpose` | opus (claude-opus-5-5) | high | dữ kiện môi trường, chính sách tham chiếu, 36 cấu hình / 153 lần chạy, thí nghiệm loại bỏ; chạy lại toàn bộ sau khi máy khởi động lại xóa `/tmp` | chấp nhận; điều phối viên kiểm `score_limit` của Flappy Bird trả cờ `truncated`, `dqn.py` chỉ dùng $1-Z$, vết Ví dụ 08.15 |
| soạn notebook, giai đoạn 2 (ghi tệp) | cùng tác tử | opus | high | notebook 61 ô, chạy trong venv sạch 11 min 54 s, 0 lỗi | chuyển rà soát |
| rà soát RL và toán (chỉ đọc) | `general-purpose` | opus | high | 0 chặn, 0 nghiêm trọng, 6 trung bình (dừng sớm và mốc tốt nhất; bảng loại bỏ mâu thuẫn, chưa ghép cặp; luật tay Flappy chưa công bố phép quét ngưỡng; giả thiết của Mệnh đề 08.8; khác biệt với RL Zoo; kết luận §10 vượt dữ liệu), 10 nhẹ | chấp nhận |
| rà soát sinh viên + kiểm thử standalone (chỉ đọc) | `general-purpose` | opus | high | venv rỗng mới, 791 s, 0 lỗi, đầu ra trùng khớp; 5 trung bình (trình phát Lunar cắt thân tàu ở các bước đầu; trình phát Flappy giới hạn 1000 khung che va chạm; lời đọc §11 trái với số chạy trực tiếp; mốc tốt nhất trùng mốc cuối; thiếu đồ thị giá trị ước lượng so với lợi tức), 7 nhẹ | chấp nhận; điều phối viên xem ảnh `wide-5-t0.png` xác nhận lỗi cắt |
| rà soát sư phạm + `no-ai-slop` Detect (chỉ đọc) | `general-purpose` | opus | high | 6 trung bình (trích sai Ví dụ 08.7–08.8; hai khẳng định vượt dữ liệu; mâu thuẫn trong ô 54; số in ra trái lời đọc; ký hiệu $N$, $T$, $A$/$B$ đa nghĩa), 14 nhẹ | chấp nhận |
| sửa (30 mục gộp) | tác tử soạn | opus | high | 70 ô, chạy lại trong venv sạch 10 min 44 s, 0 lỗi; xác minh SB3 2.9.0 dùng Huber và `max_grad_norm=10` trong mã nguồn | chuyển kiểm lại |
| kiểm lại phần đã sửa (chỉ đọc) | tác tử rà soát RL và toán | opus | high | 1 trung bình (Lunar Lander không Markov: trọng số trung bình trên trạng thái ẩn phụ thuộc hành vi), 5 nhẹ | chấp nhận; điều phối viên tự tính phần cắt ngắn $\approx 2{,}95$; tác tử soạn sửa cả 6 mục (chỉ Markdown) |
| đồng bộ `index.html` và Tình huống 08.1 | `general-purpose` (tác tử biên tập trước) | opus | high | nút "Mở trên Colab" và "Tải notebook (.ipynb)"; Tình huống 08.1 trích bảng nhiều hạt giống của notebook, ghi rõ số một hạt giống và hiệu chỉnh Bonferroni | chấp nhận |

Kiểm cuối của điều phối viên: 70 ô, 30 ô mã đều đã chạy, 0 đầu ra lỗi, 0 stderr; ô mã đầu là `%pip install`; không tham chiếu tệp trong repo; 0 "đích", 0 "hãy"; 1,94 MB; tệp thuộc danh sách cho phép của `.gitignore`. Đã xem ảnh trình phát CartPole, Lunar Lander (bước 0, thấy đủ tàu), Flappy Bird (bước cuối 1755, va chạm) và đồ thị quỹ đạo Lunar Lander. Không có `assert` trên số thực phụ thuộc phiên bản gói.

Giới hạn còn lại: thời gian chạy trên Colab chưa đo (ước lượng 10 phút tính toán trên CPU hai luồng); Flappy Bird nhạy với hạt giống (chính sách cuối 4,3–46,6 ống), notebook diễn giải theo bảng nhiều hạt giống; cấu hình chọn trên `TEST_SEED` nên số liệu DQN lạc quan (đã ghi trong notebook).

### Thực hành, mục 15: biến thể của DQN trên Lunar Lander và Flappy Bird (2026-10-23)

Yêu cầu người dùng (/goal): "research for good solution for Lunar Lander and Flappy Bird in github (change model, double dqn, ...) and append to the notebook". Mục 15 được thêm sau mục 14 "Gợi mở", trước "Tài liệu tham khảo"; mục 1–14 giữ nguyên làm mốc so sánh (chỉ ô 2 đổi dòng thời gian chạy).

| vai trò | loại tác tử | mô hình | effort | đầu ra | quyết định của điều phối viên |
|---|---|---|---|---|---|
| nghiên cứu nguồn (chỉ đọc, scratchpad) | `general-purpose` | opus (claude-opus-5-5) | high | `research/notes.md`: RL Zoo `dqn.yml` L58–71 và `benchmark.md`, thẻ mô hình HF (sb3, araffin, OpenDILab), DI-engine, CleanRL, SB3, `flappy-bird-gymnasium`, các bài báo Double/Dueling/PER/Rainbow; xếp hạng kỳ vọng cho từng môi trường | chấp nhận; điều phối viên kiểm `zoo_dqn.yml` dòng 58–71 và `benchmark.md` dòng 79 |
| thí nghiệm biến thể, giai đoạn A (chỉ scratchpad) | `general-purpose` (tác tử soạn notebook) | opus | high | `dqn.py` mở rộng (Double DQN, dueling, Huber + cắt chuẩn, cập nhật mềm, lợi tức $n$ bước, phát lại ưu tiên, $\eta$ giảm dần), nhánh mặc định trùng bit với bản gốc; 140 lần chạy; chọn trên `SEL_SEED`, đánh giá `TEST_SEED` | chấp nhận; điều phối viên tính lại từ `results2/`: Lunar SEL $261{,}1\pm3{,}5$, hiệu ghép cặp $+76{,}9$ ($t=3{,}51$); TEST $258{,}1\pm3{,}6$ vs $187{,}3$, $t=2{,}97$; Flappy TEST $37{,}0\pm5{,}1$ vs $26{,}3$, $t=1{,}53$; đọc mã Double DQN, `NStepBuffer` (xả cửa sổ khi $Z\lor U$, lưu $\gamma^k$), trọng số PER |
| soạn mục 15, giai đoạn B (ghi tệp) | cùng tác tử | opus | high | 27 ô (69–95) + tài liệu tham khảo; chạy lại trong venv sạch, 0 lỗi | chuyển rà soát; điều phối viên kiểm ô 0–68 trùng HEAD trừ ô 2 |
| rà soát RL và toán (chỉ đọc) | `general-purpose` | opus | high | chạy lại: `train_dqn_ext` không biến thể trùng bit với `train_dqn`; PER và $n$ bước đúng; 140 JSON khớp. 2 nghiêm trọng (khẳng định từng hạt giống so với bộ điều khiển viết tay sai; "tốc độ học giảm dần là thay đổi quyết định" so 3 với 5 hạt giống), 4 trung bình, 16 nhẹ | chấp nhận |
| rà soát sinh viên + kiểm thử standalone (chỉ đọc) | `general-purpose` | opus | high | venv rỗng mới, 826 s, 0 lỗi, số liệu mục 15 trùng khớp; nhánh `RUN_LUNAR_LONG=True` chạy thử với $T=5000$; trình phát Flappy hoạt động. 2 nghiêm trọng (bảng ký hiệu ô 71 không dựng vì `|` trong mã nội dòng; khẳng định từng hạt giống), 5 trung bình, 14 nhẹ | chấp nhận; điều phối viên xem ảnh `cell71.png` xác nhận bảng vỡ |
| rà soát sư phạm + `no-ai-slop` Detect (chỉ đọc) | `general-purpose` | opus | high | 3 nghiêm trọng (khẳng định từng hạt giống; "256 nút như mọi cấu hình SB3" sai, mặc định là [64, 64]; bảy biến thể mở đầu bằng công thức, thiếu giới hạn cần khắc phục), 12 trung bình, 14 nhẹ | chấp nhận; một phát hiện ("14,3 trên tập chọn" vs "trên `TEST_SEED`") được điều phối viên kiểm bằng cách đánh giá lại mạng đã lưu: cả hai đúng, trùng hợp 14,29 trên hai tập lượt khác nhau, chỉ cần ghi rõ |
| sửa vòng 1 (gộp 5 nghiêm trọng, 12 trung bình, các mục nhẹ) | tác tử soạn | opus | high | venv sạch 13 min 43 s, 0 lỗi; ô 0–68 trùng HEAD trừ ô 2 | chuyển kiểm lại; điều phối viên kiểm ngưỡng Bonferroni 19,96 / 6,76 / 4,59 bằng scipy và tệp nhật ký TEST hạt giống 1–5 (14:22:33) |
| kiểm lại (chỉ đọc) | `general-purpose` | opus | high | 4 nghiêm trọng: kiểm định $t=5{,}89$ bỏ qua nhiễu theo lượt của bộ điều khiển (theo lượt $t=2{,}02$); `TEST_SEED` đã được xem hai lần, câu "một phép so duy nhất đặt trước" sai; "Huber ≈ $\eta/2$" sai với Adam; quy tắc thêm hạt giống không khớp 3/4 nhóm. 4 trung bình, 9 nhẹ; đoạn có giờ nhật ký không hợp với sinh viên | chấp nhận; điều phối viên tính lại $+21{,}16$, SE $10{,}49$, $t=2{,}02$ và TEST hạt giống 1–5 (Lunar $+47{,}4$, $t=2{,}08$; Flappy $+14{,}1$, $t=2{,}14$) |
| sửa vòng 2 | tác tử soạn | opus | high | ngưỡng hai lần xem $2{,}84$ (df 7); bảng thêm hạt giống theo nhóm, ghi rõ chỗ "chọn theo phán đoán khi soạn"; venv sạch 13 min 45 s, 0 lỗi | chuyển kiểm cuối |
| kiểm cuối (chỉ đọc) | cùng tác tử kiểm lại | opus | high | mọi phát hiện cũ đã giải quyết; còn 1 trung bình: $t=2{,}02$ vượt ngưỡng $1{,}984$ (df 99), văn bản ghi "dưới ngưỡng" | chấp nhận; tác tử soạn sửa Markdown ô 83, 94 (không chạy lại, giữ đầu ra) |

Bác bỏ (ghi nhận, không sửa): vị trí chú giải trong `plot_learning` dùng chung và dấu chấm thập phân trong trình phát dùng chung, vì hai hàm thuộc mục 1–14, giữ nguyên.

Kiểm cuối của điều phối viên: 97 ô, 42/42 ô mã đã chạy, 0 đầu ra lỗi, 0 stderr; JSON hợp lệ; ô 0–68 trùng HEAD trừ ô 2; "đích" chỉ còn trong trích dẫn nguyên văn tên mục của ghi chú Bài 09 (ô 71, 73, 96); 0 "hãy", 0 "chúng ta" ở mục 15; 2,40 MB; `git diff --check` sạch; tệp thuộc danh sách cho phép của `.gitignore`. Thời gian chạy mặc định thêm khoảng 3,5 phút (huấn luyện Flappy Bird một hạt giống); Lunar Lander $3\cdot10^5$ bước chỉ chạy khi `RUN_LUNAR_LONG = True`. `no-ai-slop`: tác tử soạn dùng Edit + `eval.md` ở mỗi vòng; rà soát sư phạm và kiểm lại dùng Detect.

Giới hạn còn lại: kết luận trên tối đa tám hạt giống; Flappy Bird chưa có hiệu phân biệt được ($t=1{,}53$) và chưa vượt luật tay ngưỡng 0,04; lần chạy trực tiếp minh họa chính sách cuối sụt (14,3 ống) trong khi mốc tốt nhất đạt 47,6 ống. Ghi chú Bài 09 vẫn dùng "đích"; đồng bộ thuật ngữ là việc riêng.

## Bỏ mục "Bản đồ chủ đề" khỏi ghi chú (2026-11-08)

Yêu cầu của người dùng (2026-11-08): bỏ mục "Bản đồ chủ đề" khỏi mọi ghi chú và ghi vào nguyên tắc. Quy tắc đã ghi ở `AGENTS.md` §"Cấu trúc bắt buộc của một chương" điểm 6, `CLAUDE.md`, `prompt_lecture_note_deck.md` và mẫu ghi chú (commit `87b8295`).

- **Tác tử:** một tác tử ghi tệp, `general-purpose`, opus (Opus 5.5), effort `high`, ghi ghi chú và outline của Bài 08, 09, 11, 12. Điều phối viên kiểm diff, viewer và ghi nhật ký.
- **Ghi chú:** xóa đúng mục "## Bản đồ chủ đề" (57 dòng; diff chỉ có dòng xóa). Không sửa câu nào khác; không câu nào trong thân bài dẫn tới mục này. Giữ 19 chú thích `note-topic-id`. Danh sách tiêu đề khối có số hiệu không đổi. Số từ prose: 33 477 → 32 471.
- **Outline:** thêm mục "## Phân loại chủ đề (chuyển từ ghi chú, 2026-11-08)", 19 hàng chép từ bản đồ ở HEAD `f86f4a0` (script đối chiếu: 0 sai lệch). Số trang nguồn và các phần chỉ có trong bản đồ (danh sách phần, thời lượng nếu có) nằm ở đó.
- **Kiểm tra trình duyệt (điều phối viên):** viewer tại máy chủ tĩnh cổng 8782, 1600×900 và 390×844: 0 `.katex-error`, 0 lỗi console, 0 request lỗi hoặc ra ngoài, không tràn ngang trang, không còn `:::` sót. `git diff --check`: sạch.
- Đợt này không siết câu chữ của ghi chú; việc đó nằm ngoài goal 01–07.

## Siết và rà soát ghi chú theo chuẩn 2026-11 (2026-11-08)

**Tác tử** (lấy từ lời gọi công cụ): mọi vai đều là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Ba rà soát chỉ đọc, song song: văn phong (`no-ai-slop` Detect); chuẩn giáo trình; toán/RL.
- Một biên tập viên (`no-ai-slop` Edit, tự kiểm theo `eval.md`).
- Hai kiểm tra lại chỉ đọc: độ chính xác; mạch viết và kết nối.

Goal của người dùng: "rà soát ghi chú các bài của rl-plan 01–10 về nội dung, bố cục, văn phong theo các nguyên tắc đã thiết lập". Người dùng chọn đi đủ vòng, commit và push từng bài. Trần độ dài của học phần là 30 000 từ prose (người dùng nới 2026-11-08, thay mốc 8 000–20 000 của `AGENTS.md`).

Đây là vòng siết đầu tiên của Bài 08. Bản đồ chủ đề đã được bỏ khỏi ghi chú từ trước (commit `7544774`).

**Rà soát:**

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| Văn phong | 0 | 0 | 48 | 79 |
| Chuẩn giáo trình | 0 | 1 | 27 | 32 |
| Toán/RL | 0 | 1 | 1 | 7 |

**Quyết định của điều phối viên:**
- **G0 (nghiêm trọng), chấp nhận:** prose 32 471 vượt trần 30 000. Mục tiêu đặt ra là ≤ 29 500, đạt bằng cách cắt câu lặp, không cắt kết quả.
- **M1 (nghiêm trọng), chấp nhận:** Ví dụ 08.1 ghi "1 896 ô trên 2 000 lượt". Con số 1 896 chỉ tính trên 1 958 lượt kết thúc thật; trên đủ 2 000 lượt là 1 935 ô (0,210), còn 7 281 ô chưa được ghé. Chỗ lệch này đã ghi từ nhật ký Bài 07; đã sửa ở cả bốn chỗ.
- **M2, chấp nhận:** "$2/N$" chỉ đúng cho một cặp cho trước. Số cặp liền nhau có kỳ vọng $b(b-1)/N\approx10^{-3}$.
- **M4–M8, chấp nhận:** điều kiện Markov cho $(R_{t+1},O_{t+1},Z_{t+1})$; $F=1$; lỗi `bool` trong PyTorch.
- **M9, chấp nhận:** chữ $k$ mang bốn nghĩa. Đổi cục bộ trong Ví dụ 08.9 và 08.24 thành $h_i$, $\ell$, $(i,i')$, $w_n$; thêm $\epsilon_{\mathrm{eval}}$. Các bài sau không dùng ký hiệu cũ (tác tử mạch viết đã kiểm).
- **Lặp ý, chấp nhận cắt:**
  - Mệnh đề 07.37 trước được phát biểu lại năm lần; nay phát biểu đầy đủ một lần ở Kiến thức tiên quyết, các chỗ khác dẫn số hiệu.
  - Trường hợp $C=1$, phép tính 56 GB, gradient dư, đoạn tự đặt lại môi trường: mỗi thứ còn một lần.
  - Bảy đoạn "Kiểm tra nhanh" và mười lăm đoạn đọc hình lặp lại alt.
  - Chuyển tiếp kép ở 13 ranh giới.
- **Bước 8 (bài tập ngay sau mục), bác bỏ:** người dùng quyết định 2026-11-08 giữ "Bài tập củng cố" ở cuối chương cho Bài 08–10, ghi ngoại lệ.
- **Chỉ ghi lệch chuẩn:**
  - G8: không có hình cấu trúc chương.
  - G47: giữ `####` ở phần 5.
  - G53, G56, G58, G59.

**Kiểm tra lại:**
- Độ chính xác: 0 chặn, 0 nghiêm trọng, 1 trung bình, 6 nhẹ.
  - A5: $\hat v$ dùng trước khi được định nghĩa, vì câu định nghĩa bị cắt.
  - A3: nguồn của số 1 935 là phần 5 của notebook.
- Mạch viết: 0 chặn, 0 nghiêm trọng, 1 trung bình, 8 nhẹ.
  - F4: trùng A5.
  - Câu hứa ở L19.
  - Câu mồ côi.
  - Kết phần 5–6 dài.
  - Hai lần báo trước Bài 09.
- Tất cả 16 phát hiện được chấp nhận và đã sửa.
- Các số hiệu Bài 08 mà ghi chú 09–12 dẫn tới vẫn trỏ đúng.

**Số liệu:**
- Prose 32 471 → 27 256.
- 99 dòng tiêu đề khối và mục trùng khít trước và sau.
- 19 `note-topic-id` giữ nguyên. `git diff --check`: sạch.

**Lệch cần đồng bộ (không sửa trong đợt này):**
- Deck: 1 896 / 0,206 / 7 320; $\bar g$ và $0{,}9^k$; kỳ vọng $b(b-1)/N$ chưa có.
- `exercises.md` còn dùng $w_k$.
- Chi tiết: báo cáo biên tập trong scratchpad của phiên.

**Kiểm tra trình duyệt (điều phối viên):** máy chủ tĩnh cổng 8783, Playwright, viewer của ghi chú, 1600×900, 390×844 (cuộn đến cuối) và chế độ in.
- 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang.
- Console có một lỗi CSP chặn script nội tuyến. Lỗi này cũng xuất hiện ở ghi chú Bài 11, vốn không bị sửa, nên đến từ môi trường kiểm tra, không đến từ ghi chú.
- Điều phối viên đã xem ảnh chụp. Ở 390 px, 21 công thức hiển thị cuộn trong khung.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-08)`.


## Rà câu rào đón và diễn giải (2026-11-09)

Yêu cầu của người dùng: "Duyệt xem còn câu rào đón nào không trong các ghi chú", "Hãy sửa", rồi "Đọc lại các phần diễn giải, ví dụ, xem có những giải thích lòng vòng, dài dòng, câu phủ định kép, … thì sửa luôn"; "Commit và push 1 lần thôi" (một commit chung cho mười bài, thay quy tắc mỗi bài một commit). Các nguyên tắc rà soát được ghi vào `../CLAUDE.md` mục "The author's voice" (2026-11-09); `AGENTS.md` dòng 410 sửa theo: đoạn quy ước đọc không ghi câu miễn trừ về nguồn số liệu.

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Rà rào đón chỉ đọc (`no-ai-slop` Detect), một tác tử cho hai bài.
- Rà diễn giải chỉ đọc (Detect), một tác tử cho mỗi bài.
- Biên tập viên (Edit): một tác tử cho câu rào đón của mọi bài, một tác tử cho diễn giải của mỗi bài.
- Kiểm tra lại chỉ đọc (độ chính xác, mạch, KaTeX), một tác tử cho mỗi bài.

**Câu rào đón đã sửa:** 5 (L1208 "câu trả lời của chương là có điều kiện"; L1255 "nên không dùng để kết luận"; L1401 "tên giả định"; L1431 "giả thuyết cần đo"; L1437 số hạt giống).

**Diễn giải và ví dụ** (lòng vòng, dài dòng, phủ định kép, cấu trúc khó theo, lời thay công thức): 40 (15 trung bình, 25 nhẹ). Điều phối viên chấp nhận mặc định câu thay; biên tập viên được điều chỉnh khi câu thay làm mất con số, điều kiện hay dẫn chiếu, hoặc thêm khẳng định.

**Kiểm tra lại:** 0 chặn bàn giao, 0 nghiêm trọng; 10 (1 trung bình: khôi phục "có thể" trong "các số này có thể đổi theo máy và phiên bản gói", đây là điều kiện thật; 9 nhẹ), đã sửa; thêm dòng trống trước "### Câu hỏi tự kiểm tra".

**Nguồn số liệu tự xây dựng** (chuyển từ thân bài vào đây theo quy tắc mới): các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook là do người soạn xây dựng để tính tay.

**Số liệu:** prose 27 256 → 27 123. Khối có số hiệu và tiêu đề mục trùng khít HEAD; `note-topic-id` giữ nguyên; `git diff --check` sạch.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in: 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang; lỗi CSP script nội tuyến đến từ máy chủ xem trước.

Quyết định của điều phối viên: **chấp nhận**; commit chung `fix(materials): …`.


## Rà nhẹ theo quy tắc 2026-11-09 và làm lại tệp bài tập từ giáo trình (2026-11-12)

Yêu cầu của người dùng: "rà math-4-AI 10–14 và rl-plan 01–10: chỉ cần một lượt nhẹ, gồm rà theo quy tắc 09/11 và làm lại exercises.md từ giáo trình", rồi "chỉ làm lecture note và exercise" (không sửa deck).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Người rà chỉ đọc (`no-ai-slop` Detect), sau đó cũng tác tử đó làm biên tập viên (`no-ai-slop` Edit), tiếp tục bằng `SendMessage` để giữ ngữ cảnh.
- Người kiểm tra độc lập chỉ đọc (tác tử mới): đối chiếu đề với PDF, giải lại mọi bài trước khi đọc lời giải, rà các hunk đã đổi của ghi chú; sau đó kiểm lại phần đã sửa.

**Rà ghi chú:** 39 phát hiện (0 chặn bàn giao, 0 nghiêm trọng, 6 trung bình, 33 nhẹ): câu nói về vị thế văn bản ("mỗi câu kèm một điều kiện", "Ví dụ 08.4 chỉ xét…"), khẳng định không có trong dữ kiện ("dù ô bên cạnh đã được ghé nhiều lần"), "đúng tự nhiên", chỉ đường "dòng thứ nhất trong bảng", câu nguồn gốc "khi soạn" (dòng 92, 115, 222, 606, 996, 1250); "thường" không định lượng, câu nói lại kết quả. Điều phối viên chấp nhận: 38 trên 39; thứ tự khối bài tập 08.1, 08.5, 08.2–08.4 giữ nguyên số vì deck dẫn tới.

**Nguồn bài tập:** Sutton và Barto (2018), ấn bản 2 (PDF, SHA-256 2dd0d71d…). Bài 08 dựa chủ yếu trên bài báo DQN (Mnih và cộng sự), không có bài tập; phần lớn bài SB phù hợp đã thuộc bài khác theo phân bổ chung (6.11, 6.12 Bài 06; 9.1, 9.7 Bài 07; 3.5, 3.6 Bài 02; 2.4 Bài 05), SB 11.3 bị bỏ vì sách không cho đặc trưng hành động. Hai bài 08.8–08.9: SB 2.7 (tr. 35), SB 11.1 (tr. 259, rút gọn về trường hợp theo lượt; chính sách hành vi ký hiệu $\mu$). Hai bài tự dựng cũ chuyển về ghi chú: 08.10 → 08.6, 08.12 → 08.7; mười hai bài cũ khác bị bỏ. Tệp chỉ có mức tính toán hoặc chứng minh; mức nhận biết và vận dụng nằm trong ghi chú.

**Kiểm tra độc lập:** 0 chặn bàn giao, 0 nghiêm trọng, 1 trung bình (08.8: $\beta_1$ hai nghĩa, đoạn liên hệ Adam viết lại theo $\alpha$), 13 nhẹ; không lời giải sai (08.6(c) $9{,}9154\cdot10^{-4}\approx9{,}92\cdot10^{-4}$); $\alpha\in(0,1]$ ở 08.8 khớp (2.5) của sách. Điều phối viên chấp nhận mọi phát hiện; biên tập viên sửa; kiểm lại: đạt, không phát hiện mới.

**Mục tiêu chỉ có bài trong ghi chú:** MT6 toàn bộ; một phần MT1–MT5 (cắt ngắn, bộ nhớ phát lại, hai bộ đếm, RMSprop/Adam theo tọa độ, Δy). **Ngoài phạm vi:** deck trang `L08-K5` (dòng 626–637) và `storyboard.md` còn số cũ 08.6–08.19.

### Bảng số hiệu cũ → mới

| cũ | mới | nơi | xử lý |
|---|---|---|---|
| 08.1 | 08.1 | ghi chú | giữ |
| 08.2 | 08.2 | ghi chú | giữ |
| 08.3 | 08.3 | ghi chú | giữ |
| 08.4 | 08.4 | ghi chú | giữ |
| 08.5 | 08.5 | ghi chú | giữ (khối vẫn đứng trước 08.2 theo thứ tự hiện có) |
| 08.6 (exercises.md) | — | | bỏ (tự dựng) |
| 08.7 (exercises.md) | — | | bỏ (tự dựng) |
| 08.8 (exercises.md) | — | | bỏ (tự dựng) |
| 08.9 (exercises.md) | — | | bỏ (tự dựng) |
| 08.10 (exercises.md) | 08.6 | ghi chú, Bài tập củng cố, mức tính toán hoặc chứng minh, sau 08.5 | chuyển về ghi chú; bỏ dòng "Mức độ", "Nguồn" (có "số liệu sư phạm tự xây dựng"); sửa câu (c) và thêm căn cứ cho dòng thứ hai của (d) |
| 08.11 (exercises.md) | — | | bỏ (tự dựng) |
| 08.12 (exercises.md) | 08.7 | ghi chú, ngay sau 08.6 | chuyển về ghi chú; bỏ "Mức độ", "Nguồn"; bỏ câu cuối (c) nhắc lại Ví dụ 08.14 |
| 08.13–08.19 (exercises.md) | — | | bỏ (tự dựng) |
| — | 08.8 | exercises.md | mới: Sutton–Barto Bài tập 2.7, §2.6, tr. 35 |
| — | 08.9 | exercises.md | mới: Sutton–Barto Bài tập 11.1, §11.1, tr. 259, rút gọn: bỏ phần lợi tức của bài toán liên tục (ghi chú Bài 08 không có phần thưởng trung bình) |

Thứ tự đọc của các khối bài tập trong ghi chú: 08.1, 08.5, 08.6, 08.7 (mức tính toán hoặc chứng minh), 08.2, 08.3, 08.4 (mức vận dụng). Không đánh lại 08.1–08.5 theo quyết định của điều phối viên.

Lưu ý cho số hiệu trùng: số 08.8 và 08.9 mới khác hoàn toàn nội dung với 08.8, 08.9 cũ.

### Dẫn chiếu đã cập nhật trong phạm vi

- `lecture-note.md`, mục "Bài tập về nhà và tài liệu đọc": đoạn liệt kê (08.1–08.7 trong ghi chú; 08.8, 08.9 trong tệp bài tập, có liên kết) và bảng `Phần | Bài tập`.
- `exercises.md`: viết lại toàn bộ; bảng `Mạch | Mở phần | Bài tập` dùng số mới.

### Dẫn chiếu ngoài phạm vi còn dùng số cũ (không sửa, để ghi nhật ký)

- `2627-1/lecture-08-deep-q-learning.html`:
  - dòng 626–630, bảng `Mạch | Bài tập` của trang "Bài tập về nhà và tài liệu đọc": "08.6, 08.7, 08.9"; "08.8, 08.10, 08.16"; "08.9, 08.11, 08.12, 08.15, 08.16, 08.17; ghi chú: 08.1, 08.2"; "08.8, 08.13, 08.19; ghi chú: 08.5 (a)"; "08.8, 08.14, 08.17, 08.18, 08.19; ghi chú: 08.3, 08.5 (b)". Theo số mới: phần 2 "ghi chú: 08.1, 08.4"; phần 3 "08.9; ghi chú: 08.6"; phần 4 "ghi chú: 08.1, 08.2, 08.7"; phần 5 "08.8; ghi chú: 08.5 (a)"; phần 6 "ghi chú: 08.3, 08.5 (b)".
  - dòng 637, ghi chú diễn giả: "Tệp bài tập gồm mười bốn bài 08.6–08.19 ở ba mức: nhận biết (08.6–08.8), tính toán hoặc chứng minh (08.9–08.14), vận dụng … (08.15–08.19)".
  - Trang bài tập 08.1–08.4 trên deck (`#/4/5–6`, `#/4/13–14`, `#/6/6–7`, `#/7/6–7`) không đổi số.
- `2627-1/planning/lec-08/storyboard.md` (08.6 ba lần) và `2627-1/planning/lec-08/review-log.md` (08.6 hai lần): số cũ.
- Notebook `thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb`: chỉ dẫn 08.1, 08.3; không đổi.
- Ghi chú và tệp bài tập của các bài khác: không có dẫn chiếu tới `Bài tập 08.k`.

### Ghi nhật ký khác

- Bài tập 08.8: đề sách ghi $\alpha>0$; tệp giới hạn $\alpha\in(0,1]$ như (2.5), để $\bar o_n>0$ và các trọng số dương. Lời giải có đoạn liên hệ với hiệu chỉnh lệch của Adam ($\alpha=1-\beta_1$, $\bar o_n=1-\beta_1^n$, $Q_{n+1}=\hat m_n$); đây là diễn giải trong lời giải, không phải câu hỏi phụ.
- Bài tập 08.9: ký hiệu chính sách hành vi đổi từ $b$ (sách) thành $\mu$ để tránh trùng cỡ mini-batch $b$ của ghi chú.
- Mục tiêu không có bài sách (dựa vào bài trong ghi chú): MT1 (cắt ngắn, phép chọn theo hành động: 08.2, 08.4), MT2 phần bộ nhớ phát lại (08.6), MT3 phần hai bộ đếm (08.4 (d), 08.7), MT4 phần tính bước RMSprop/Adam theo tọa độ (chỉ có 08.5 (a) cho SGD và 08.8 cho cơ chế vô hướng), MT5 phần $\Delta y$ và phạm vi bảo đảm (08.3, 08.5 (b)), MT6 (08.4, 08.1).
- Tệp bài tập chỉ có mức tính toán hoặc chứng minh; mức nhận biết là Câu hỏi tự kiểm tra, mức vận dụng là 08.2–08.4 của ghi chú (nêu trong đoạn mở của tệp).
- Kiểm tra trình duyệt (viewer, cổng 8799, 1600×900 và 390×844): ghi chú và tệp bài tập không có lỗi console, yêu cầu hỏng hay `.katex-error`; mọi khối `:::` được nhận; không tràn ngang trang. Ở 390 px, mọi công thức hiển thị của tệp bài tập và của 08.6, 08.7 vừa khung; còn 21 công thức hiển thị cũ trong thân ghi chú tràn khung và cuộn ngang trong khối (có từ trước, ngoài lượt nhẹ).

### Sửa theo báo cáo kiểm tra `check/rl-08.md` (2026-11-12)

- Áp 14 phát hiện (1 trung bình, 13 nhẹ). Đoạn liên hệ Adam của 08.8 chỉ dùng $\alpha$; $\beta_1$ chỉ còn nghĩa bước học (2.8). Bảng mạch 4 của tệp bài tập thêm 08.4 cho khớp ghi chú.
- Đề 08.6 (d): ngắt trước "$+2\sum$" như đề xuất, bỏ `\quad` ở dòng hai vì trong mục danh sách (rộng 231 px) dòng đó tràn 14 px.
- Diễn giải Ví dụ 08.1: đưa $79\%$ vào dòng Tính; Diễn giải nêu "ít nhất $7\,281\cdot4=29\,124$ trong $36\,864$ ô giá trị hành động chưa có mẫu".
- `overflow.py 8812`: exercises.md 0/21; lecture-note.md 21/34, đều là công thức có từ trước; 08.6, 08.7 và các câu đã đổi: 0.
- Ngoài phạm vi: deck L630–637, storyboard L90, L209 vẫn dùng số cũ; mục tiêu 4 không có bài tính một bước RMSprop/Adam theo tọa độ.

**Số liệu:** ghi chú 32511 âm tiết (`wc -w`); `git diff --check` sạch; mỗi `exercise` có đúng một `hint` và một `solution`.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8812, 1600×900 và 390×844, mở mọi khối khi đo: 0 `.katex-error`, 0 `:::` sót, 0 lỗi console (trừ CSP của reloadserver), 0 request lỗi, không tràn ngang trang. Tệp bài tập: 0/21 công thức tràn khung ở 390 px. Ghi chú: 21 công thức có sẵn từ trước tràn khung (ngoài lượt nhẹ).

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-08): rà theo quy tắc 2026-11-09, làm lại bài tập từ Sutton–Barto`.


## Rà soát deck theo quy tắc deck hiện hành và đối chiếu ghi chú bài giảng (2026-11-13)

**Bối cảnh.** Yêu cầu người dùng (2026-11-13): kiểm deck 01–10 xem deck nào chưa tuân thủ nguyên tắc deck mới và chưa khớp ghi chú bài giảng, ghi bảng phát hiện đầy đủ vào `review-log.md` của từng bài. Deck 08 sửa nội dung lần cuối trước 2026-10-29 (ngày đó chỉ tách CSS); ghi chú được rà theo quy tắc 2026-11-09 và `exercises.md` được làm lại, đánh số lại ngày 2026-11-12. Đợt này chỉ đọc: kiểm deck theo `AGENTS.md` §"Mẫu RevealJS bắt buộc" đến §"Tiêu chuẩn trang chiếu và ghi chú", các mục "Course-specific rules", "Writing" và "Deck structure and content" của `CLAUDE.md` học phần, mục "The author's voice" của `../CLAUDE.md`, rồi đối chiếu với `materials/lec-08/`. Deck chưa được sửa.

**Tác tử (theo lời gọi công cụ).** Vai trò: rà soát chỉ đọc, gộp năm góc nhìn (sinh viên và mật độ, chuyên gia Học tăng cường, độ chính xác toán/thuật toán, phê bình học thuật–sư phạm với `no-ai-slop` chế độ Detect, mạch và liên kết); một tác tử cho Bài 08; loại `general-purpose`, mô hình `opus` (Opus 5.5), effort `high`. Không ghi tệp, không commit. Điều phối viên chạy trước một lượt quét cơ học (`deck_check.py`: mật độ, console, KaTeX, tràn khung ở 1600×900 và 390×844; script quét cấu trúc: số mạch, trang tiêu đề mạch, `<style>`, `style=""`, ghi chú diễn giả, dải số bài tập) và giao kết quả cho tác tử kiểm lại.

**Quét cơ học.** 60 trang, 7 mạch, mỗi mạch 2–7 có một trang tiêu đề mạch; 60/60 trang có ghi chú diễn giả; 0 `<style>`; 2 `style=""` trên hai `pre` của X02, X02b (có ngoại lệ ghi lý do); 0 lỗi console, 0 request lỗi, 0 `.katex-error`; cỡ chữ nhỏ nhất 0,94. Vượt trần âm tiết: L08-02c (88), L08-K4 (85) có ngoại lệ; L08-27, L08-34, L08-34b, L08-K1, L08-K1b là bảng (≤ 80). Cờ OVERFLOW/NARROW-H ở L08-24, L08-25, L08-26 (đuôi `\sqrt`): dương tính giả. Khoảng trống 08.5–08.7 của dải số là ba bài trong mục bài tập của ghi chú; ghi chú có 08.1–08.7, tệp có 08.8–08.9.

**Kết luận:** cần sửa. Bảng và ghi chú diễn giả của L08-K5 dùng bộ số 08.6–08.19 cũ; L08-03 vẫn ghi $1\,896$ ô "có mẫu" trên $2\,000$ lượt, trong khi ghi chú đã sửa thành $1\,935$ ô (M1 nghiêm trọng của bảng 2026-11-08); ghi chú diễn giả còn câu xuất xứ "ví dụ số tự xây dựng" ở 16 trang, câu tự nói trạng thái, câu điều hướng.

**Điều phối viên kiểm lại:** html:626–630 bảng "08.6, 08.7, 08.9" … "08.8, 08.14, 08.17, 08.18, 08.19; ghi chú: 08.3, 08.5 (b)" trong khi ex:3 ghi tệp chỉ có 08.8 và 08.9; html:104 "$1\,896$ ô có mẫu" so với note:109–111 "$1\,935$ ô … $\approx0{,}210$ … $7\,281$ ô"; `grep -c 'tự xây dựng'` trên deck cho 16. Đúng như báo cáo.

**Ghi chú của điều phối viên (liên bài).** Ghi chú 08 dẫn Ví dụ 07.1 làm nguồn cho $1\,935$, nhưng Ví dụ 07.1 ghi $1\,896$ ô trên $1\,958$ lượt kết thúc thật. Hai ghi chú cần thống nhất con số và nguồn (notebook Bài 05, phần 5) trước khi sửa L08-03 và L07-04.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | L08-K5 | Quy tắc (mạch kết luận; dẫn chiếu): bảng `Mạch \| Bài tập` dẫn tới bài không còn (08.10–08.19) hoặc nay mang đề khác (08.6, 08.7 là bài của ghi chú). | html:626–630 "08.6, 08.7, 08.9", "08.8, 08.10, 08.16", "08.9, 08.11, 08.12, 08.15, 08.16, 08.17; ghi chú: 08.1, 08.2", "08.8, 08.13, 08.19; ghi chú: 08.5 (a)", "08.8, 08.14, 08.17, 08.18, 08.19; ghi chú: 08.3, 08.5 (b)"; ex:8–13; review-log:1033–1041 | Chép theo ex:8–13. Mạch 2: "ghi chú: 08.1, 08.4"; 3: "08.9; ghi chú: 08.6"; 4: "ghi chú: 08.1, 08.2, 08.4, 08.7"; 5: "08.8; ghi chú: 08.5 (a)"; 6: "ghi chú: 08.3, 08.5 (b)"; 7: "ghi chú: 08.4 (bài tổng hợp)" |
| nghiêm trọng | L08-K5 (ghi chú diễn giả) | Quy tắc (dẫn chiếu): mô tả tệp bài tập cũ. | html:637 "Tệp bài tập gồm mười bốn bài 08.6–08.19 ở ba mức: nhận biết (08.6–08.8), tính toán hoặc chứng minh (08.9–08.14), vận dụng … (08.15–08.19)"; ex:3 | Theo ex:3: tệp gồm 08.8 (trung bình trượt không lệch, liên hệ hiệu chỉnh lệch của Adam) và 08.9 (TD $n$ bước khác chính sách dạng bán gradient), lấy từ Sutton và Barto (2018); ghi chú có 08.1–08.7, trong đó 08.1–08.4 có trang đề và trang lời giải |
| nghiêm trọng | L08-03 | Lệch ghi chú (số liệu ví dụ dẫn nhập): ghi chú đã sửa thành $1\,935$ ô trên $2\,000$ lượt (M1 nghiêm trọng, review-log:917), deck chưa sửa. | html:104 "$9\,216$ ô trạng thái, $1\,896$ ô có mẫu"; html:108 "trên $2\,000$ lượt … $1\,896/9\,216\approx0{,}206$, nên $7\,320$ ô"; note:109–111 "$1\,935$ ô … $\approx0{,}210$ … $7\,281$ ô" | Mặt trang "$1\,935$ ô có mẫu"; ghi chú diễn giả $1\,935/9\,216\approx0{,}210$, còn $7\,281$ ô (khoảng $79\%$), nguồn notebook Lunar Lander Bài 05, phần 5; sửa storyboard:37, :115, :290 (sau khi thống nhất với ghi chú 07) |
| trung bình | (kế hoạch) L08-K5, L08-03 | Quy tắc (đồng bộ kế hoạch): storyboard chưa đồng bộ bài tập và số liệu. | storyboard:209 (mục L08-K5 "2: 08.6, 08.7, 08.9; …"); storyboard:203 "Bài tập 08.1–08.5 của ghi chú; Bài tập 08.6–08.19 của `exercises.md`"; storyboard:37, :115, :290 ($1\,896$) | Cập nhật cùng lần sửa deck |
| trung bình | L08-07b | Quy tắc (mật độ): 7 dòng, quá trần 6, không có ngoại lệ; storyboard còn số đo cũ. | 33 âm tiết, 7 dòng; storyboard:353 "27 âm tiết, 6 dòng" | Gộp "$q=0$; $y=1$" với "$\theta_1=0{,}5$" thành một dòng, hoặc ghi ngoại lệ |
| trung bình | X03, L08-14 | Quy tắc (mật độ: ≤ 1 khung chữ): ba khung trên một trang (hai `.card` và hộp "Câu hỏi:"); ngoại lệ của L08-14 chỉ nói về số dòng, X03 không có ngoại lệ. | html:511–512; html:243–246; storyboard:103 | X03: hai thẻ thành hai dòng "Bỏ bộ nhớ phát lại: …", "Bỏ mạng mục tiêu ($C=1$): …"; L08-14: ghi ngoại lệ số khung kèm lý do |
| trung bình | X03b | Quy tắc (dòng kết; văn phong tác giả): dòng kết không phải kết quả có điều kiện hay con số, và là câu tự nói trạng thái mà `../CLAUDE.md` liệt kê ("dự đoán này là giả thuyết cần đo"). | html:522 "Dự đoán cần đo; không suy ra hội tụ."; html:523 "hai dự đoán này cần được kiểm bằng số đo" | Bỏ dòng, hoặc "Kết luận dựa trên hiệu ghép cặp qua các hạt giống; không nhánh nào có định lý hội tụ." |
| nhẹ | L08-07b, 09, 12b, 28, 13, 14, 10b, X01, 21, 19b, 23, 24, 29, 30b, K2, K3 (ghi chú diễn giả, dòng nguồn) | Quy tắc (văn phong tác giả: câu xuất xứ). | html:149, 179, 197, 217, 226, 248, 286, 293, 306, 364, 430, 439, 489, 507 "ví dụ số tự xây dựng" / "phép tính … tự xây dựng"; html:584, 597 "số liệu tự xây dựng" | Xóa các vế này, giữ nguồn thật (trang bài giảng gốc, mục sách) |
| nhẹ | L08-28 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: rào đón "minh họa"). | html:217 "Tương quan $0{,}9^k$ là giả thiết minh họa." | Xóa (giả thiết đã nằm trong dòng "Ví dụ.") |
| nhẹ | L08-31, L08-23, X03 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu tự nói phạm vi văn bản). | html:118 "Ví dụ chỉ cố định giao diện vào và ra; tái lập …"; html:430 "Ví dụ này không cho phép suy ra SGD luôn kém hơn các phương pháp thích nghi."; html:513 "Đề không cho ngân sách tính toán, nên lời giải không ấn định số hạt giống …" | Xóa, hoặc nêu nội dung trực tiếp; L08-31: "Tái lập kết quả Atari cần thêm lặp khung, cách bắt đầu lượt, kiến trúc, siêu tham số và giao thức đánh giá." |
| nhẹ | L08-34b, L08-K1b (ghi chú diễn giả) | Quy tắc (văn phong tác giả: nêu nghĩa dương). | html:554 "Hàng cuối chỉ nói không có định lý hội tụ chung, chưa nói DQN phân kỳ."; html:574 "Hai hàng sau chỉ khẳng định không có định lý hội tụ chung." | "Hàng cuối: trong lớp phương pháp có đủ ba yếu tố có ví dụ phân kỳ; một lần chạy cụ thể vẫn có thể hội tụ." |
| nhẹ | L08-02c, L08-K4 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: điều hướng; nhận xét bên lề không dùng lại). | html:88 "Dòng số $N$ là câu trả lời có điều kiện của phần $N$." và "Hai cận độ phức tạp mẫu ở trang 9 và 11 … không dùng được như định lý."; html:610 | Xóa câu điều hướng; nhận xét về hai cận để trong storyboard (mục lệch nguồn 2) |
| nhẹ | L08-01, L08-23, L08-26 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: từ giảm nhẹ; câu khẩu hiệu). | html:23 "chủ yếu dựa trên thí nghiệm"; html:430 "tốc độ học thường giảm theo một lịch định trước"; html:460 "Không có lựa chọn thắng tuyệt đối." | "dựa trên thí nghiệm (Mnih và cộng sự, 2015, Extended Data Table 3)"; "có thể giảm theo một lịch định trước"; xóa câu cuối |
| nhẹ | L08-14 | Quy tắc (không treo danh sách trên một phủ định): thẻ "Không bảo đảm" mở danh sách ba mục. | html:244 "\<h3\>Không bảo đảm\</h3\>\<ul\>\<li\>Độc lập, cùng phân phối cố định.…" | Thẻ "Còn lại" với dạng dương: "Mẫu cùng quỹ đạo vẫn tương quan"; "Phân phối của $\mathcal D$ trôi theo hành vi"; "Đủ bộ ba bất ổn" |
| nhẹ | L08-27 | Quy tắc (nhãn "Nhu cầu:" phải nêu nhu cầu). | html:475 "Nhu cầu: với mạng nơ‑ron, Q-learning có thể phân kỳ." | "Muốn biết hai cơ chế giảm nguồn bất ổn nào, phải đặt chúng cạnh hai nguồn: …", hoặc nhãn "Nhắc lại:" |
| nhẹ | L08-28, L08-27 | Lệch ghi chú (ký hiệu): ghi chú dùng $\ell$ cho độ trễ và $h_i$ cho gradient mẫu để tránh trùng $k_{\mathrm{opt}}$, $g_j$. | html:214 "tương quan $0{,}9^k$ khi cách $k$ bước", html:215 "$\bar g$"; html:477; note:402 "$0{,}9^\ell$", "$h_1,\dots,h_4$"; note:986 | $0{,}9^\ell$ và $\bar h$ |
| nhẹ | L08-32 | Lệch ghi chú (`note-topic-id`): trang gắn `lec-08-topic-16`, nhưng tiểu mục "Bốn khung và tính Markov" của ghi chú nằm sau mốc topic-02, không có mốc topic-16. | html:128; note:153, note:204 | Thêm mốc `lec-08-topic-16` trước note:204, hoặc đổi trang sang topic-02 và sửa outline:121–145 |
| nhẹ | Mạch 5 (L08-22–L08-26) | Quy tắc (mỗi cụm lớn có bài tập với "Lời giải:" trên mặt trang): cụm "Bộ tối ưu" chỉ có lời giải trong ghi chú diễn giả L08-33. | storyboard:180; html:619–621 | Thêm fragment "Câu hỏi: … / Lời giải: …" ở L08-26 dùng Ví dụ 08.21 hoặc 08.22 (Adam không hiệu chỉnh lệch: bước đầu gấp $3{,}16$ lần), hoặc ghi lý do miễn |
| nhẹ | L08-01, 01b2, 01c, 07, 32, 07b, 07c, 08, 13, 05r, 17, 11, 18a, 18, 19, 20, 22, 23, 24, 25, 27, 29, 30, 30b, K1, K1b, 34b; L08-M3T (ghi chú diễn giả) | Quy tắc (độ dài ghi chú diễn giả): trang thường > 150 âm tiết; trang tiêu đề mạch > 100. | deck_check cột notes: 160, 176, 158, 185, 155, 157, 171, 180, 193, 196, 179, 192, 208, 199, 201, 169, 180, 187, 169, 165, 190, 155, 170, 160, 168, 172, 156; M3T 102 | Rút ở lượt sửa văn phong, ưu tiên các trang trên 190 âm tiết (05r, 13, 18a, 18, 19, 11) |
| nhẹ | (ghi chú) | Đề nghị sửa ghi chú: Ví dụ 08.1 dẫn "ghi chú Bài 07, Ví dụ 07.1" làm nguồn cho $1\,935$, trong khi Ví dụ 07.1 ghi $1\,896$ ô trên $1\,958$ lượt kết thúc thật; $1\,935$ chỉ có ở notebook Bài 05, phần 5. | note:109; ghi chú 07, note:104 | Bỏ dẫn Ví dụ 07.1 khỏi dòng nguồn, hoặc nêu rõ $1\,896$ ứng với $1\,958$ lượt kết thúc thật |
| nhẹ | (ghi chú) | Đề nghị sửa ghi chú: bảng `Phần \| Bài tập` của ghi chú thiếu hàng 7, `exercises.md` có hàng 7 "ghi chú: 08.4". | note:1215–1221; ex:13 | Thêm hàng "7 \| 08.4" |
| nhẹ | (ghi chú) | Đề nghị sửa ghi chú: mục tiêu 4 (RMSprop, Adam theo từng tọa độ) chưa có bài tập tính một bước (đã ghi ở mục "ngoài phạm vi"). | review-log:1057; note:12 | Thêm một câu vào Bài tập 08.5 hoặc một bài mới: một bước RMSprop và Adam trên $g_1=(2;\,0{,}02)$ |

**Đã kiểm, không lỗi (theo báo cáo, điều phối viên kiểm mẫu).** Cấu hình RevealJS, plugin cục bộ, footer, thứ tự CSS. Mở đầu đủ, đúng thứ tự (bìa, ba trang "Tiên quyết và quy ước", mục tiêu, Nội dung, Vấn đề trung tâm). Sáu trang tiêu đề mạch: markup, số, `id` đúng, dòng dẫn ≤ 25 âm tiết, ≤ 5 từ khóa. Mạch kết luận đủ thành phần. Mỗi `data-slide-id` có đúng một mục storyboard. Liên kết trang chiếu trong `exercises.md` (`#/4/5`, `#/4/6`, `#/4/13`, `#/4/14`, `#/6/6`, `#/6/7`, `#/7/6`, `#/7/7`) đúng; Bài tập 08.1–08.4 trên deck và ghi chú cùng kết quả. Dẫn chiếu khác đúng (Định nghĩa 08.4, 08.6, 08.10, 08.15; Thuật toán 08.13; Nhận xét 08.9, 08.19–08.21; các khối 06.x, 07.x được dẫn). Tính lại: $4\cdot84\cdot84=28\,224$; $\epsilon$-tham lam $0{,}925$; $\theta_{n+1}=0{,}95\theta_n+0{,}5\to10$; mẫu kết thúc $y=-2$, $\delta=-0{,}5$; cỡ mẫu hiệu dụng $n_{\mathrm{eff}}=1{,}135$; bộ đệm vòng $2/N$; mini-batch $L_B=1{,}25$; SGD điều kiện $\eta<0{,}02$; RMSprop bước $3{,}162$; Adam $-0{,}266\eta$; hai trạng thái $1{,}5211$ so với $1{,}08^{10}=2{,}1589$; CartPole $L_B=1$, đồng bộ tại $k_{\mathrm{opt}}=1000$; trong ghi chú $1935/9216=0{,}2100$, Bài tập 08.6(c) $9{,}92\cdot10^{-4}$, Bài tập 08.7 $123$ lần đồng bộ. Ảnh chụp L08-24, L08-25, L08-26 (rộng, hẹp), L08-07b, X03, L08-K5: không tràn.

**Quyết định của điều phối viên:** **chấp nhận** báo cáo làm danh sách việc cần sửa, sau khi kiểm lại trên tệp gốc các phát hiện ghi ở mục "Điều phối viên kiểm lại". Mọi phát hiện ở trạng thái **mở**; các dòng "Đề nghị sửa ghi chú" chờ người dùng quyết định, không phải lỗi deck.

## Sửa deck theo bảng phát hiện 2026-11-13

**Vai trò.** Người sửa (editor) deck Bài 08 theo lời giao chung `editor-brief.md` và quyết định G1–G11, D08 của điều phối viên (2026-11-13). Không commit.

**Phạm vi ghi.** `2627-1/lecture-08-deep-q-learning.html`; `planning/lec-08/storyboard.md`, `outline.md`, `review-log.md`. Không sửa SVG, `materials/`, CSS, `index.html`.

**Kết quả.** 60 trang trước, 61 trang sau. Thêm `X04` "Bài tập: bước đầu của Adam" ở mạch 5, sau `L08-25`, trước `L08-26` (`L08-26` chuyển từ `#/5/6` sang `#/5/7`; mạch 5 không có liên kết sâu nào ngoài `#/5/1`). Không bỏ, không tách, không gộp trang. Bảy mạch, sáu trang tiêu đề mạch và các liên kết sâu của `exercises.md` giữ nguyên: kiểm bằng Playwright, `#/4/5` = `X01`, `#/4/6` = `L08-21`, `#/4/13` = `X02`, `#/4/14` = `X02b`, `#/6/6` = `X03`, `#/6/7` = `X03b`, `#/7/6` = `L08-K2`, `#/7/7` = `L08-K3`. Trang có mặt trang đổi: `L08-03`, `L08-07b`, `L08-28`, `L08-14`, `X04`, `L08-27`, `X03`, `X03b`, `L08-K5`; `L08-32` đổi `data-note-topic-id`; các trang còn lại chỉ đổi ghi chú diễn giả.

**Xuất xứ số liệu tự dựng (ghi một lần ở đây, đã bỏ khỏi ghi chú diễn giả).** Các số của ví dụ một tham số ($R=1$, $\gamma=0{,}9$, $\theta_0=0$, $\alpha=0{,}5$), mẫu kết thúc và mẫu cắt ngắn, mini-batch hai mẫu chuyển, tương quan $0{,}9^\ell$, bộ đệm vòng $N=6$, câu hỏi dừng gradient ($-2$ so với $-0{,}2$), truy dấu hai bộ đếm, hàm $\tfrac12(100\theta_1^2+\theta_2^2)$ với $g_1=(2;\,0{,}02)$, hai bước $g_1=2$, $g_2=-1$, mẫu 1 qua mốc đồng bộ ($4\to5$), hai trạng thái với mạng mục tiêu và một bước DQN trên CartPole là ví dụ sư phạm do học phần dựng; chúng trùng các khối của ghi chú (Ví dụ 08.5, 08.7–08.10, 08.12, 08.15, 08.18–08.24; Bài tập 08.1–08.4; đoạn sau Định nghĩa 08.10), nên dòng nguồn của ghi chú diễn giả nay dẫn các khối đó. Số Lunar Lander lấy từ notebook Lunar Lander của Bài 05, phần 5 (Ví dụ 08.1). Cấu hình Atari theo Mnih và cộng sự (2015), Extended Data Table 1.

**Tính lại các số mới hoặc đổi.** `L08-03`: $3\cdot4^5=3\,072$, $3\,072\cdot3=9\,216$; $1\,935/9\,216=0{,}20996\approx0{,}210$; $9\,216-1\,935=7\,281$, $7\,281/9\,216=0{,}790$ (khoảng $79\%$); $9\,216\cdot4=36\,864$. `L08-07b`: $\theta_1=0+0{,}5\cdot1=0{,}5$. `L08-07c` (ghi chú diễn giả): với $\theta^-=0$, $C=3$, $\theta$: $0\to0{,}5\to0{,}75\to0{,}875$, khoảng cách tới $10$ nhân $9{,}125/10=0{,}9125$; $0{,}95^3=0{,}857$. `L08-23` (ghi chú diễn giả): $0{,}98^{100}=0{,}1326\approx13\%$. `L08-25` (ghi chú diễn giả): $\hat m_2=0{,}08/0{,}19=0{,}421$, $\hat v_2=0{,}004996/0{,}001999=2{,}499$, $0{,}421/\sqrt{2{,}499}=0{,}266\approx0{,}27$. `X04`: $m_1=0{,}1\cdot(2;\,0{,}02)=(0{,}2;\,0{,}002)$; $v_1=0{,}001\cdot(4;\,0{,}0004)=(0{,}004;\,4\cdot10^{-7})$; $\hat m_1=g_1$, $\hat v_1=g_1\odot g_1$, $\hat m_1\oslash\sqrt{\hat v_1}=(1;\,1)$, bước $(-0{,}005;\,-0{,}005)$, $\theta_1=(0{,}015;\,0{,}015)$; $0{,}2/\sqrt{0{,}004}=0{,}2/0{,}063246=3{,}1623$ và $0{,}002/\sqrt{4\cdot10^{-7}}=3{,}1623$; bước không hiệu chỉnh $0{,}005\cdot3{,}1623=0{,}0158$, $\theta_1=0{,}0042$; $(1-\beta_1)/\sqrt{1-\beta_2}=0{,}1/0{,}031623=3{,}1623$. Khớp Ví dụ 08.22 của ghi chú.

**Kiểm tra.** `deck_check.py` (toàn deck, 61 trang): 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`. Cờ OVERFLOW/NARROW-H ở `L08-24`, `L08-25`, `X04`, `L08-26` là đuôi SVG của `\sqrt`; ảnh 1600×900 và 390×844 không tràn. Ghi chú diễn giả: mọi trang thường ≤ 150 âm tiết; trang lời giải `X02b` 202, `X03b` 203, `L08-K3` 242, `L08-33` 197 (≤ 250); trang tiêu đề mạch 84–96. Ảnh đã xem (1600×900 và 390×844): `L08-03`, `L08-07b`, `L08-28`, `L08-14`, `X04`, `L08-27`, `X03`, `X03b`, `L08-K5`; thêm 1600×900 của `L08-26`. `git diff --check` sạch.

**`no-ai-slop`.** Chế độ Edit trên mọi ghi chú diễn giả đã sửa và chữ mới trên mặt trang (`L08-03`, `L08-14`, `L08-27`, `X03`, `X03b`, `X04`); tự kiểm theo `eval.md`: bỏ câu xuất xứ, câu tự nói trạng thái ("Ví dụ chỉ cố định…", "Ví dụ này không cho phép suy ra…", "Đề không cho ngân sách…", "Dự đoán cần đo"), câu điều hướng, câu khẩu hiệu ("Không có lựa chọn thắng tuyệt đối."), nhận xét bên lề không dùng lại (hàm mất mát Huber ở `L08-17`, tên trường API ở `L08-13`); câu phủ định về phạm vi bảo đảm viết lại ở dạng dương ("lớp phương pháp có đủ ba yếu tố có ví dụ phân kỳ"). Giữ nhãn, định nghĩa, câu hỏi kiểm tra và mọi số.

| phát hiện | xử lý | trang | ghi chú |
|---|---|---|---|
| nghiêm trọng: bảng `Mạch \| Bài tập` dẫn bài không còn (08.10–08.19) | sửa | `L08-K5` | Chép đúng ex:8–13: 2: ghi chú 08.1, 08.4; 3: 08.9, ghi chú 08.6; 4: ghi chú 08.1, 08.2, 08.4, 08.7; 5: 08.8, ghi chú 08.5 (a); 6: ghi chú 08.3, 08.5 (b); 7: ghi chú 08.4 (bỏ "(bài tổng hợp)" để chép đúng tệp). |
| nghiêm trọng: ghi chú diễn giả mô tả tệp bài tập cũ (08.6–08.19) | sửa | `L08-K5` | Theo đoạn mở của `exercises.md`: tệp gồm 08.8, 08.9 lấy từ Sutton và Barto (2018); ghi chú có 08.1–08.7, 08.1–08.4 có trang đề và lời giải. |
| nghiêm trọng: `L08-03` ghi $1\,896$ ô | sửa | `L08-03` | Theo D08 và Ví dụ 08.1: mặt trang $1\,935$ ô có mẫu sau $2\,000$ lượt, "(Bài 05)"; ghi chú diễn giả $\approx0{,}210$, $7\,281$ ô, khoảng $79\%$; nguồn notebook Bài 05, phần 5 và Ví dụ 08.1 (bỏ Ví dụ 07.1). |
| trung bình: storyboard chưa đồng bộ bài tập và số liệu | sửa | kế hoạch | `storyboard.md`: hàng `L08-03`, `L08-K5` của bảng trang, bảng cụm mạch 2 và mạch 7, mục từng trang; thêm mục `X04`. Các mục lịch sử (bước S8, R7) giữ nguyên làm hồ sơ. |
| trung bình: `L08-07b` 7 dòng | sửa | `L08-07b` | Gộp hai dòng thành "$q=0$, $y=1$; $\theta_1=0+0{,}5\cdot1=0{,}5$"; 6 dòng, dòng gộp vừa một dòng của cột trái. |
| trung bình: `X03`, `L08-14` ba khung | sửa | `X03`, `L08-14` | `X03`: hai thẻ thành hai dòng chữ, còn một khung. `L08-14`: hai thẻ thành bảng hai cột, còn một khung; không cần ngoại lệ số khung. |
| trung bình: dòng kết `X03b` là câu tự nói trạng thái | sửa | `X03b` | Bỏ dòng "Dự đoán cần đo; không suy ra hội tụ."; ghi chú diễn giả: "Thí nghiệm kiểm hai dự đoán rút từ Nhận xét 08.19: …". Không thay bằng dòng kết mới vì trang ở 60 âm tiết. |
| nhẹ: câu xuất xứ "tự xây dựng" ở 16 ghi chú diễn giả | sửa | `L08-07b`, `09`, `12b`, `28`, `13`, `14`, `10b`, `X01`, `21`, `19b`, `23`, `24`, `29`, `30b`, `K2`, `K3` | `grep -c 'tự xây dựng'` = 0; dòng nguồn dẫn khối có thật của ghi chú; xuất xứ ghi ở mục này. |
| nhẹ: "giả thiết minh họa" ở `L08-28` | sửa | `L08-28` | Xóa; thêm "giá trị minh họa" trong alt của `q-vector.svg` ở `L08-07` cũng bỏ chữ "minh họa". |
| nhẹ: câu tự nói phạm vi văn bản | sửa | `L08-31`, `L08-23`, `X03` | `L08-31`: "Tái lập kết quả Atari cần thêm …"; `L08-23`: xóa; `X03`: "Số hạt giống chọn theo ngân sách tính toán." (theo Bài tập 08.3 (d)). |
| nhẹ: nêu nghĩa dương | sửa | `L08-34b`, `L08-K1b` | `L08-34b`: "Hàng cuối nói về bảo đảm cho mọi bài toán: lớp phương pháp có đủ ba yếu tố có ví dụ phân kỳ."; `L08-K1b`: "Ở hai hàng sau, bằng chứng là một phản ví dụ: …". |
| nhẹ: câu điều hướng, nhận xét bên lề | sửa | `L08-02c`, `L08-K4` | Bỏ "Dòng số $N$ …" ở cả hai; bỏ "(phần 4–5)" v.v.; nhận xét hai cận độ phức tạp mẫu chuyển sang `storyboard.md`, "Lệch khỏi trật tự nguồn" ý 2. |
| nhẹ: từ giảm nhẹ, câu khẩu hiệu | sửa | `L08-01`, `L08-23`, `L08-26` | `L08-01`: "hiệu quả của DQN gốc được đánh giá bằng thí nghiệm" và nguồn Extended Data Table 3; `L08-23`: "có thể giảm theo một lịch định trước"; `L08-26`: xóa "Không có lựa chọn thắng tuyệt đối." |
| nhẹ: danh sách treo trên phủ định "Không bảo đảm" | sửa | `L08-14` | Bảng "Làm được / Còn lại": "Mẫu cùng quỹ đạo vẫn tương quan"; "Phân phối của $\mathcal D$ trôi theo hành vi"; "Đủ bộ ba bất ổn". |
| nhẹ: nhãn "Nhu cầu:" không nêu nhu cầu | sửa | `L08-27` | "Nhu cầu: biết bộ nhớ phát lại và mạng mục tiêu giảm nguồn bất ổn nào, còn lại gì."; 76 âm tiết (trần 80 của bảng so sánh). |
| nhẹ: ký hiệu $k$, $\bar g$ lệch ghi chú | sửa | `L08-28`, `L08-27` | $h_1,\dots,h_4$, $\bar h$, $0{,}9^\ell$ theo Ví dụ 08.9 và Nhận xét 08.19 (mặt trang và ghi chú diễn giả). |
| nhẹ: `data-note-topic-id` của `L08-32` | sửa | `L08-32` | Theo D08: `lec-08-topic-02`; `outline.md` sửa bảng chủ đề (topic-16 chỉ còn "Đầu vào bốn khung Atari"; topic-02 thêm bốn khung và tính Markov) và bảng ánh xạ. |
| nhẹ: cụm "Bộ tối ưu" thiếu bài có "Lời giải:" trên mặt trang | sửa | `X04` (mới) | Bài "bước đầu của Adam" theo Ví dụ 08.22 của ghi chú, lời giải bốn dòng fragment; 39 âm tiết, 7 dòng hiển thị (ngoại lệ ghi trong storyboard); 3 phút lấy từ 30 phút chữa bài. Chọn trang riêng thay vì fragment trên `L08-26` vì `L08-26` đã 57 âm tiết và dòng kết phải đứng cuối. |
| nhẹ: ghi chú diễn giả > 150 âm tiết (27 trang), `L08-M3T` > 100 | sửa | các trang được liệt kê | Rút ở cùng lượt văn phong; nay mọi trang thường ≤ 150 (lớn nhất `L08-01b` 150), `L08-M3T` 91; trang lời giải `X02b`, `X03b`, `L08-K3`, `L08-33` 197–242 (≤ 250). |
| nhẹ: đề nghị sửa ghi chú, Ví dụ 08.1 dẫn Ví dụ 07.1 | không sửa ghi chú | — | Chuyển điều phối viên ("Đề nghị sửa ghi chú"); deck không dẫn Ví dụ 07.1 nữa. |
| nhẹ: đề nghị sửa ghi chú, bảng `Phần \| Bài tập` thiếu hàng 7 | không sửa ghi chú | — | Chuyển điều phối viên; deck chép bảng của `exercises.md` (có hàng 7). |
| nhẹ: đề nghị sửa ghi chú, mục tiêu 4 chưa có bài tính một bước RMSprop, Adam | không sửa ghi chú | — | Chuyển điều phối viên; trên deck, `X04` phục vụ mục tiêu 4 bằng Ví dụ 08.22. |

### Sửa sau kiểm lại

Điều phối viên kiểm lại và kết luận "đạt", kèm sáu phát hiện nhẹ; người sửa xử lý cả sáu (cùng phạm vi ghi, không commit). `deck_check` trên `X04`, `X03b`, `L08-03`, `L08-K4`: 0 lỗi console, request, KaTeX; ảnh `X04` (1600×900, 390×844), `L08-03`, `X03b` (1600×900) đã xem. Liên kết sâu G7 không đổi (không thêm, bớt trang).

| phát hiện | xử lý | trang |
|---|---|---|
| Dòng dữ kiện của `X04` để mồ côi "$\epsilon_{\mathrm{opt}}$." | "bỏ qua $\epsilon_{\mathrm{opt}}$" chuyển vào câu hỏi, câu hỏi rút "khi" để vừa một dòng; trang còn 6 dòng hiển thị, 37 âm tiết; xóa ngoại lệ `X04` ở storyboard ("Cập nhật mật độ" và mục `X04`) | `X04` |
| Ghi chú diễn giả `X04` thiếu "Gợi ý:" và câu nêu năng lực | Thêm "Bài kiểm tra việc viết Adam theo từng tọa độ và vai của phép hiệu chỉnh lệch. Gợi ý: viết $m_1$, $v_1$ theo $g_1$ trước khi chia cho $1-\beta^{\,1}$."; 157 âm tiết (trang lời giải) | `X04` |
| Ghi chú diễn giả `L08-K4` còn $0{,}9^k$ | Đổi thành $0{,}9^\ell$ | `L08-K4` |
| `X03b` không có dòng kết | Thêm "**Kết luận:** so hiệu theo từng hạt giống."; bỏ "kèm" ở dòng trước để giữ 60 âm tiết, 6 dòng | `X03b` |
| Storyboard (bảng cụm mạch 3) còn $0{,}9^k$, $\operatorname{Var}\bar g$ | Đổi thành $0{,}9^\ell$, $\operatorname{Var}\bar h$ | `L08-28` (kế hoạch) |
| Dòng "Ví dụ." của `L08-03` để mồ côi "lượt." | Bỏ "(Bài 05)" khỏi mặt trang (nguồn ở ghi chú diễn giả); dòng vừa một dòng hiển thị, 58 âm tiết | `L08-03` |

### Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)

**Tác tử (theo lời gọi công cụ).**

| vai trò | loại | mô hình | effort | ghi tệp |
|---|---|---|---|---|
| rà soát chỉ đọc (bảng phát hiện) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |
| người sửa (deck, kế hoạch; tiếp tục bằng SendMessage cho vòng sửa sau kiểm lại) | `general-purpose` | `opus` (Opus 5.5) | `high` | có |
| kiểm lại chỉ đọc (vai trò A: độ chính xác toán và Học tăng cường; vai trò B: mạch, quy tắc deck, `no-ai-slop` Detect) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |

Quyết định chung của đợt: G1–G11, D01–D10 (tệp quyết định của điều phối viên trong thư mục nháp của phiên, chép tóm tắt ở mục sửa phía trên).

**Kiểm lại.** Kết luận "đạt": 22/22 phát hiện xử lý đúng (kiểm kỹ: X04 mới khớp Ví dụ 08.22, tính lại bước $(-0{,}005;-0{,}005)$ và tỉ số $3{,}16$; tám liên kết sâu `#/4/5`, `#/4/6`, `#/4/13`, `#/4/14`, `#/6/6`, `#/6/7`, `#/7/6`, `#/7/7` mở bằng Playwright vẫn trỏ đúng trang đề/lời giải; L08-03 theo Ví dụ 08.1); 6 nhẹ mới (X04 dòng mồ côi và ngoại lệ 7 dòng không cần; X04 thiếu "Gợi ý:"; L08-K4 ký hiệu $\ell$; X03b thiếu dòng kết; storyboard L08-28; L08-03 dòng mồ côi), đã sửa ở "Sửa sau kiểm lại".

**Kiểm định cuối của điều phối viên.** `deck_check` toàn deck: 61 trang (60 → 61, thêm X04 ở mạch 5, sau L08-25; mạch 5 không có liên kết sâu nào ngoài `#/5/1`), 0 lỗi console, lỗi trang, request lỗi, `.katex-error`; cờ OVERFLOW ở L08-24, L08-25, X04, L08-26 là đuôi `\sqrt`; các cờ LINE20 (L08-32, 05r, 17, 30, X02, K2, 26) có từ trước, số đo không đổi so với HEAD, mỗi khối hiển thị thành hai dòng dưới 20 âm tiết (ngoại lệ F2 trong storyboard). 51 trang đổi, 10 đổi mặt trang; điều phối viên tự xem bảng ảnh hai cỡ: không tràn. `git diff --check` sạch.

**Đề nghị sửa ghi chú (chờ người dùng quyết định; không sửa `materials/` trong đợt này).** Ví dụ 08.1 dẫn Ví dụ 07.1 làm nguồn cho $1\,935$ ô, trong khi Ví dụ 07.1 ghi $1\,896$ ô trên $1\,958$ lượt; thống nhất hai ghi chú, nguồn là notebook Bài 05 phần 5. Bảng `Phần | Bài tập` của ghi chú thiếu hàng 7 ("08.4"). Mục tiêu 4 (RMSprop, Adam) chưa có bài tập tính một bước trong ghi chú; X04 trên deck dùng Ví dụ 08.22.

**Quyết định của điều phối viên:** **chấp nhận** deck và các tệp kế hoạch; mọi phát hiện `nghiêm trọng` và `trung bình` của bảng 2026-11-13 và của lượt kiểm lại đã xử lý; phát hiện không sửa có lý do ghi ở bảng xử lý.

## Dựng lại 2026-12-31 (NT-RL-17, ngân sách 12 giờ, bắt đầu 10:19)

| Giai đoạn / vai | Loại | Mô hình | Effort | Kết quả / quyết định |
|---|---|---|---|---|
| G1 người lập kế hoạch (a31c…) | general-purpose | opus | high | viết lại outline.md |
| G1 người phân tích nguồn (acc4…) | general-purpose | opus | high | scratchpad/lec08/phan-tich-nguon.md |
| G1 phân tích nguồn (acc4…) | — | — | — | 9 mục; ví dụ chung: xe đua, q̂ tuyến tính đặc trưng cặp, α=¼, γ=½ (nối Ví dụ 07.17): trực tuyến δ=2 lặp, w_nh không chặn; w⁻ cố định δ 2, 3/2, 9/8; Huber/cắt sai số. Mảnh w→2w với mạng đích: hệ số 1+½(1−(3/4)^C)>1 → vẫn phân kỳ, chỉ dùng ở bước giới hạn. Lỗi nguồn tr. 19, 35; ghi chú cũ dẫn "Bài 11 (DDPG)" sai. Số hiệu Bài 07 trong brief lệch → đính chính cho người lập kế hoạch (07.27 listing Q-learning, 07.29 bộ ba). |
| G1 outline v1 (a31c…) | — | — | — | 8 mục, 70 trang (10/14/18/12/9/7); ví dụ chung xe đua, mạng không tầng ẩn (trùng Ví dụ 07.17), DQN lượt 1 (3/8; −129/64); cắt 28 052 → thân ≈12 800, Đọc thêm ≈2 800. Điều phối viên chốt: KN 1–5, 7–10, 13–20 chấp nhận; KN 6 giữ k_opt, ϵ_opt theo note-for-author, đổi ε_exp→ε, η→α (khớp Bài 06–07); KN 11 không sửa notebook; KN 12(a) giữ quyết định tác giả (bình phương, Huber chỉ nhắc) → phương án 66 trang. Phương án đủ → đề xuất tác giả. |
| G1c kiểm số độc lập (adaa…) | general-purpose | opus | high | dựng lại mục 3, 7 trong scratchpad/lec08/g1c/ |
| G1c kiểm số (adaa…) | — | — | — | 43 đại lượng mục 3, 7 khớp outline và hai bộ script; dữ kiện xe đua trùng Ví dụ 06.1, 07.2, 07.17. Cần viết rõ: B10 công thức đúng tới n=6, giới hạn thật 4; D01 11/32 chỉ khi cắt ở t=4 (cắt mọi bước: (3/8;1/8)) → người lập kế hoạch. |
| G1 outline v2 (a31c…) | — | — | — | áp KN chốt: 66 trang (10/14/18/8/9/7), mạch 4 "Bộ tối ưu thích nghi", bình phương; cắt sai số một câu có nguồn; Huber ở Đọc thêm; B10 n≤6, giới hạn 4. Chấp nhận; G1c kiểm lần 2 (08.5, 08.6, D06, B10). |
| G2 người viết ghi chú (ab2c…) | general-purpose | opus | high | lecture-note.md |
| G2 người vẽ hình (adc7…) | general-purpose | opus | high | img/lec-08/ |
| G2 người viết mã (a6db…) | general-purpose | opus | high | scratchpad/lec08/code/ |
| G1c lần 2 (adaa…) | — | — | — | 17 số mới khớp; sửa câu "(3/8;1/8) chỉ cho DQN Ví dụ 08.11", Q-learning trực tuyến cắt mọi bước (1/2;0) → người lập kế hoạch sửa 3 chỗ. Outline chấp nhận, commit. |
| G2 người viết mã (a6db…) | — | — | — | 17 hàm + xe_dua8.py; điều phối viên chạy lại cả 18 tệp: mọi assert qua. Lệch outline: C02 chuyển ghi đè τ0 là chuyển cuối lượt 2 (7 chuyển); KN 13 với D02 Adam(β1=0, bỏ hiệu chỉnh) ≡ RMSProp. Chốt: dqn → train_dqn (khớp notebook), giữ Replay. Báo người viết ghi chú. |
| G2 người vẽ hình (adc7…) | — | — | — | 22 SVG (14 mới, 3 vẽ lại, anchor-chain-l2…l6 cho deck); cỡ chữ ≥ 15,3 px ở 800 px. Chốt: đường dẫn img/lec-08/ như Bài 07 (./img cho hình hẹp); replay-batches giữ, ghi chú tả khớp; optimizer-steps tách hai mũi tên chồng; target-network-timeline bỏ số không nguồn; 14 SVG cũ xóa ở G6. |
| G2 người vẽ hình lần 2 (adc7…) | — | — | — | optimizer-steps: điều phối viên tính lại g=(−1;10), SGD (1/4;−5/2), RMSProp (1/2;−1/2), Adam bước đầu (1/4;−1/4) đúng; mũi tên tách. target-network-timeline định tính. Đã xem ảnh 800 px. Chấp nhận. |
| G2 ghi chú v1 (ab2c…) | — | — | — | thân 13 039, Đọc thêm 1 079, mã 1 431; note_checks không cờ chặn; viewer 0 lỗi; 15 khối mã từ code/. Lệch outline: tiêu đề §1 (VP7), §3 bốn ###, ĐN 08.18 trước VD 08.13, VD 08.16 ở Đọc thêm. Đóng băng frozen/lecture-note-v1.md. |
| G2 rà ghi chú: sinh-vien (a664…), chuyen-gia (a7e6…), do-chinh-xac (a804…), phe-binh (a7b0…, no-ai-slop Detect), mach-lien-ket (a986…) | general-purpose | opus | high | trên bản v1, báo cáo scratchpad/lec08/ra/ |
| G2 rà ghi chú v1, năm báo cáo | — | — | — | sinh-vien 0/0/19/19; chuyen-gia 0/3/6/9; do-chinh-xac 0/0/5/15; phe-binh 0/1/28/24; mach-lien-ket 0/0/9/10. Điều phối viên phân loại: scratchpad/lec08/phan-loai-ra-v1.md (19 chốt; đơn vị Mnih: 50·10⁶ bước quyết định → 12,5·10⁶ bước tối ưu, 1 250 đồng bộ, đã kiểm 38,6 ngày; hằng 0,01 cộng ở mẫu số; bộ tối ưu đổi cả hướng; hội tụ viết có điều kiện). Bác bỏ: hình 900 px (thiết kế CSS chung của khóa). |
| G2 ghi chú v2 (ab2c…, biên tập) | — | — | — | thân 12 788, Đọc thêm 973; GC27 5/5; viewer 390 px hết tràn. Đóng băng frozen/lecture-note-v2.md (347 dòng diff). Chấp nhận: 6 mục tiêu (gộp 6+7); câu GC-RL-6 giữ. Còn nhẹ: VP15 nhãn bước, GC25 hai khối. Kiểm lại độ chính xác (a804…), hình replay-batches/anchor-chain (adc7…), đồng bộ code (a6db…). |
| G2 hình lần 3 (adc7…) + đồng bộ mã (a6db…) | — | — | — | replay-batches "cùng θ = (5/8; 33/32)"; anchor-chain bỏ "mạch 1–6" (đã xem ảnh 800 px); code: 15 khối trùng nguyên văn, assert qua. Chấp nhận. |
| G2 kiểm lại độ chính xác v2 (a804…) | — | — | — | 19 chốt áp đúng nguồn; mới: 1 nghiêm trọng (d. 1067 lợi tức chiết khấu vs 188,7 tổng thưởng không chiết khấu), 1 trung bình (d. 69 dẫn 07.28 là TD dự đoán), 6 nhẹ → người biên tập. Mục nhãn θ⁻ hình đã sửa trước (điều phối viên kiểm SVG). |
| G2 ghi chú v3 (ab2c…) | — | — | — | sửa d. 1067, d. 69 và 6 mục nhẹ; main 12 821, Đọc thêm 973, prose 13 794. Điều phối viên: đọc diff v2→v3, kiểm số mạng hai nơ-ron ẩn (q(1)=(11/4;7/2), q(2)=(5/2;−10) → π*), viewer 1280/390: 0 katex-error, 17/17 hình, sw 375; lỗi CSP script nội dòng có cả ở Bài 07 (hạ tầng viewer). Chấp nhận, commit ghi chú + 20 SVG. |
| G3 người viết bài tập (ac7f…) | general-purpose | opus | high | exercises.md 08.7–08.10 |
| G4 người viết storyboard (a33c…) | general-purpose | opus | high | storyboard.md, 66 trang |
| G3 bài tập v1 (ac7f…) | — | — | — | 08.7–08.10 (S–B 9.7, 9.8, 2.7, 11.1), ~4 100 từ; viewer sạch (CSP có từ trước). Lệch: 08.10 thêm trường hợp liên tục (đề sách đòi), 08.9 α∈(0,1] (BT8, chờ rà). Đóng băng frozen/exercises-v1.md. Rà: do-chinh-xac, sinh-vien (general-purpose, opus, high). |
| G3 rà bài tập v1: do-chinh-xac (afe3…) 0/0/4/5, 40/40 số đúng; sinh-vien (a966…) 0/0/5/8 | — | — | — | Chấp nhận tất cả. Chốt: 08.8 giữ ½ (khớp ghi chú), nối mạch 2; 08.9 giữ α∈(0,1] có lý do (α=2 không xác định, α=3/2 trọng số âm), dẫn 05.8; 08.10(c) trường hợp liên tục là phần đề sách đòi (BT8 ghi lệch). Ký hiệu moment bậc hai Adam/RMSProp v→r (trùng v̂(s,w), GC-RL-6; theo Goodfellow) → ghi chú (ab2c…), code (a6db…), bài tập (ac7f…). |
| Ký hiệu moment bậc hai | — | — | — | r đã là phần thưởng (người biên tập báo) → điều phối viên chốt ν, ν̂ (`nu`), đính chính cho ghi chú, code, bài tập, storyboard. |
| G3 bài tập v2 (ac7f…) | — | — | — | sửa theo 4 chốt; 08.10 giữ nhãn "vận dụng" (theo outline: chuyển TD n bước khác chính sách sang dạng bán gradient là dùng thuật toán vào dạng xấp xỉ hàm của DQN — điều phối viên chấp nhận). Nghi vấn 08.8 tỉ số 28,3 vs 56,6 → do-chinh-xac kiểm lại. |
| G3 bài tập v3 (ac7f…) | — | — | — | sửa câu ½ (giữ theo đề; bỏ ½ → 56,6), 08.7 câu dẫn, 08.9 V_n=Q_{n+1}. do-chinh-xac v2 (afe3…) xác nhận 28,3 đúng với (9.4) giữ ½ (điều phối viên bác nghi vấn của mình). Viewer 1280/390: 0 katex-error, sw 375. Outline 7.2 và F05: 08.7–08.10 → mạch 2, 2, 4, 3 (đồng bộ outline ở G6). Commit bài tập + ghi chú (ν). |
| G4 storyboard v1 (a33c…) | — | — | — | 72 trang (10/16/22/8/9/7), 120 phút, trung vị 35 (tự đo); 12 lệch outline (mục 7), 7 điểm chưa chắc. Đóng băng frozen/storyboard-v1.md. Cổng NT (aa4b…, general-purpose, opus, high) ∥ chấm vòng 1 (run_review.sh "all 1–6", tổng kết = 6). |
| G4 cổng NT v1 (aa4b…) | 1 | 3 | 9 | 9 | L08-4-03 67/40 khi đếm nhãn hình (chặn); trung vị 38 có nhãn, 8 trang vượt trần; L08-3-03 bỏ giả thiết hành vi của MĐ 08.9; L08-5-00/05 khẳng định chồng khung đổi bài toán (ghi chú không nói); L08-5-04 chạy tay không theo listing; 194 phép kiểm số, 2 lệch (lý do phương án nhiễu L08-4-06). Script dem_mat_do_l08.py (port). Chấp nhận hết; gộp với chấm vòng 1. |
| G4 chấm storyboard vòng 1 | run_review.sh (codex cả 7 phần) | — | — | — | toàn bài 8/7,5/7,5/8/8/7,5/8; m1 8/7/7/8/7,5/7,5/7; m2 8/7,5/7,5/8/7,5/8/8; m3 8/8/7,5/8/8/8/8; m4 8/7,5/8/8/7,5/7,5/8; m5 8/7,5/7,5/8/7,5/8/7,5; m6 8/7/7/7. Phân loại: scratchpad/lec08/xu-ly-sb-v1.md (13 chốt; mật độ trước tiên; mục tiêu deck 5 dòng NT-RL-13; bác bỏ thêm tính tay tầng ẩn). |
| G4 storyboard v2 (a33c…) | — | — | — | 72 trang (10/16/22/8/9/7); trung vị 35, 0 vượt trần với nhãn đã sửa (H1–H8); với SVG hiện có trung vị 39 → người vẽ (adc7…) vẽ H2/H4/H5/H7/H8, sửa nhãn 15 hình. Không áp 16 góp ý có lý do (mục 7). Đóng băng storyboard-v2; chấm vòng 2 (prev 1). |
| G4→G5 hình H1–H8 (adc7…) | — | — | — | 5 hình mới, 15 hình sửa nhãn, lớp hiện dần -base/-l1; chữ ≥ 15,1 px; trung vị 35, 0 vượt trần theo nhãn SVG thật. Điều phối viên xem two-state-target, markov-observation (800 px): đạt. Chấp nhận. |
| G4 chấm storyboard vòng 2 | run_review.sh (m1 codex; còn lại claude CLI) | — | — | — | toàn bài 8,5/8/7,5/8,5/8,5/8/8; m1 8,5/7,5/8/8,5/8/8,5/8; m2 8,5/8/8/8/8,5/8/8,5; m3 8,5/8,5/7,5/8/8/8/8; m4 8/8/7,5/8/8/8/8; m5 8/8/7,5/8/8/8/8; m6 8/8/7,5/7/7,5. Đứng điểm lần 1: toàn bài, m3–m6. Phân loại xu-ly-sb-v2.md: đổi chiến lược (lấp chỗ hổng trong lời kể lại); sau lượt sửa chốt storyboard, không chấm vòng 3, chấm tiếp trên deck. |
| G4 storyboard v3 (a33c…) | — | — | — | lấp 54 chỗ hổng lời kể lại (7/11/14/7/9/6); mạch 3 đánh lại mã 3-03…3-07; 6-01 thêm cột Cập nhật, bảo đảm/giới hạn định tính. Điều phối viên đo: 66 trang nội dung, trung vị 35 (chữ + nhãn), 0 vượt trần. Hình H9 (5 hình) → người vẽ song song G5. Chốt storyboard, commit. |
| G5 người viết deck A m1+m6 (a058…), B m2 (aed1…), C m3 (a1fe…), D m4+m5 (a2d0…) | general-purpose | opus | high | tệp tạm _lec08-phan-*.html, ghép bằng scratchpad/lec08/ghep.py |
| G5 người vẽ H9 (adc7…) | — | — | — | 5 hình sửa song song |
| G5 hình H9 (adc7…) | — | — | — | 5 hình sửa, stack-shift cao 316→486 (báo người viết D). Chấp nhận; xem lại trong kiểm trình duyệt deck. |
| G5 người viết A (a058…) | — | — | — | m1 10 + m6 7 trang; lint ≤ trần (NOTECOPY Nội dung, LINE20 hộp câu hỏi trung tâm chép ghi chú — như Bài 07); 1600/390 sạch; footer 0, formula 0. Lưu ý: anchor-chain-deck 790 px chạm chân trang (kiểm khi ghép). |
| G5 người viết D (a2d0…) | — | — | — | m4 8 + m5 9 trang; trung vị 35; lint ≤ trần; 1600/390 sạch; footer 0, formula 0; stack-shift 820 px vừa khung. Sửa 4-03: storyboard ghi "bước đầu bị kéo về 0" sai; điều phối viên kiểm lại: không hiệu chỉnh, m₁=(1−β₁)g, ν₁=(1−β₂)g², bước = α(1−β₁)/√(1−β₂)·sign g ≈ 3,16α > α, nên ước lượng moment lệch về 0 còn bước dài hơn (khớp BT 08.5(c)). Chấp nhận. 4-01/4-06/5-05 > 4 ký hiệu nội dòng: để vai độ chính xác + vòng chấm xem. |
| G5 người viết C (a1fe…) | — | — | — | m3 22 trang; lint không chặn; 3-07/3-19 49 ≤ trần 50 (ý tưởng chứng minh); trung vị mạch 40 (> 35) — đo lại trên deck ghép; 1600/390 sạch; footer 0, formula 0. Lệch: 3-15 theo ghi chú (chấp nhận), 3-06 thêm giả thiết Markov (chấp nhận, khớp ghi chú), 3-09 bỏ bảng ký hiệu. |
| G5 người viết B (aed1…) | — | — | — | m2 16 trang; trung vị mạch 35; lint ≤ trần; 1600/390 sạch; footer 0, formula 0. Chấp nhận. |
| G5 ghép deck (điều phối viên, ghep.py) | — | — | — | 72 trang; order 14/14; lint 0 chặn, 4 nghiêm trọng (NOTECOPY Nội dung ×2 như Bài 07; SYLL40 3-07, 3-19 = 49), DECKMED 38,5 > 35 (30/66 trang ≤ 35). Yêu cầu sửa: giam-mat-do.md, 22 trang gửi bốn người viết trên tệp phần của mình. |
| G5 giảm mật độ D | — | — | — | 4-02 25, 4-06 31, 5-06 34; điều phối viên đọc mặt trang 4-06/5-06: lời giải còn trên mặt trang; 4-06 kiểm lại: m̂=g, ν̂=g², bước = −¼·sign g = (¼; −¼) = C. Chấp nhận. |
| G5 ghép deck v2 sau giảm mật độ | — | — | — | 72 trang; order 14/14; lint 0 chặn, 2 nghiêm trọng (NOTECOPY Nội dung, như Bài 07), trung vị 35; Playwright 1600/390: 72 trang, 0 katex-error, 0 tràn, 0 yêu cầu hỏng (ERR_FAILED là reloadserver chặn); footer_check: 4-01, 5-05 sát chân (869 > 863); formula_overflow 0. Điều phối viên xem 8 tờ ảnh tổng (72 trang): bố cục đạt. Đóng băng frozen/deck-v1.html; chấm vòng 1 mạch 1–6 (run_review.sh) ∥ kiểm độ chính xác (acd3…, general-purpose, opus, high). |
| G5 kiểm độ chính xác deck v1 (acd3…) | 0 | 0 | 5 | 18 | 25 nhóm số, 65 phép Fraction, 0 sai số học; listing khớp Thuật toán 08.6, 08.12, Định nghĩa 08.18; Mệnh đề 08.9 đủ giả thiết. TB: frame-stack-deck hàng dưới là cùng đường bay xuống vẽ ngược (điều phối viên xem ảnh: đúng) → người vẽ sửa; 4-04 "bước gấp đôi" chỉ với ρ=¾ (kiểm: RMSProp/Adam β₁=0 hiệu chỉnh = 1/√(1−ρ) = 2); 6-02 thiếu α∈(0;1); 5-07/08 nhãn (a)–(d) lệch (a)–(e) của 08.6; 2-11 "tăng một nửa". Chấp nhận cả 23 mục; gộp vào lượt sửa sau chấm vòng 1. |
| G5 hình sửa sau kiểm độ chính xác (adc7…) | — | — | — | frame-stack-deck: hai hàng theo thời gian, bay xuống / bay lên, ≠ giữa hai chồng, = giữa hai ảnh trung bình (điều phối viên xem 1000 px: đúng); dqn-training-loop: O′ vào mạng mục tiêu, (R, Z) vào mục tiêu. Chấp nhận. |
| G5 phân loại vòng 1 (một phần: m1–m3 + kiểm độ chính xác) | — | — | — | m1 8/7,5/7,5/8/7,5/8/8. Phân loại xu-ly-deck-v1.md: chấp nhận điểm trừ + ưu tiên; bác bỏ đổi cấu trúc, luận điểm bìa, ô số trang reveal (không phải huy hiệu); L08-1-05 giữ số theo ghi chú. Giao A (m1), B (m2), C (m3) ngay; D sửa trước mục độ chính xác + chân trang 4-01/5-05. |
| G5 chấm deck vòng 1 (m1–m4) | run_review.sh (Claude CLI thay Codex, tên tệp codex) | — | — | — | m1 8/7,5/7,5/8/7,5/8/8; m2 8,5/8/7,5/8/8,5/8,5/8 (dòng Điểm: trong log đọc nhầm bảng Điểm trừ thành 2,0 — điểm thật lấy từ Bảng điểm); m3 8/8/7,5/8/8,5/8/8; m4 6,5/7/7/7,5/7,5/7,5/7. m4 G1: ví dụ bác bỏ giới hạn "lệch mười lần" (điều phối viên kiểm: Hessian diag(2;2), cực tiểu (½;−5), SGD đi nửa đường) → đổi giới hạn sang "bước SGD tỉ lệ thang gradient"; ghi đề xuất sửa ghi chú nếu ghi chú dùng lập luận cũ. |
| G5 người vẽ 2 (aa7f…) | general-purpose | opus | high | hình vòng 1 mạch 2: sg-two-paths-deck, online-step-deck, two-sources-deck (mới), correlated-drift-deck (nhãn); song song với người vẽ 1 (mạch 1: rays-vs-qstar-deck mới + 4 hình sửa nhãn). |
| G5 chấm deck vòng 1 m5 | run_review.sh (Claude CLI) | — | — | — | m5 7,5/7,5/7/7,5/8/7,5/7,5. Phân loại xu-ly-deck-v1.md mục Mạch 5: chấp nhận góp ý theo trang; giữ đề 08.6 (không đổi câu c), phương án 5-06 chỉ theo ghi chú, không đổi tên mạch; điều phối viên kiểm y(τ₀) cắt = 47/32. |
| G5 hình vòng 1 đợt m1+m4 (adc7…) | — | — | — | rays-vs-qstar-deck (mới; điều phối viên xem: hai tia giữ thứ tự, q* cắt tại o≈1,06 = 1+3/53), w-steps-deck (mới; số khớp, Adam kiểm lại 1,25/1,5/1,75/2,0), nhãn optimizer-steps-l3, anchor-chain-deck, representation-three, markov-observation, atari-pipeline. Chấp nhận. Giao tiếp: frame-stack bỏ vòng "vị trí cũ", stack-shift khung thô nhấp nháy. |
| G5 hình vòng 1 đợt m5 (adc7…) | — | — | — | frame-stack bỏ vòng "vị trí cũ"; stack-shift khung thô nhấp nháy, cực đại còn bóng (điều phối viên xem 1000 px: đúng); frame-ambiguity thêm vợt. Chấp nhận. |
| G5 sửa vòng 1 m2 (aed1…), phần chữ | — | — | — | 4 mục độ chính xác + ưu tiên 1–3; phi ví dụ bảng Q ở 2-11 (τ₀ chỉ đổi ô (M,nh), mục tiêu dùng ô (N,·) → y giữ 2): điều phối viên kiểm, đúng, suy trực tiếp; để vai độ chính xác kiểm lại. Không làm: câu ε-tham lam, câu Atari (ghi chú không có). Trung vị 35, max 39. Chờ hình H1–H4 (aa7f…). |
| G5 chấm deck vòng 1 m6 | run_review.sh (Claude CLI) | — | — | — | m6 8/7,5/7,5/7,5/7,5/7,5/8,5 (tiêu chí Tổng kết). Phân loại: Phương án A (tối thiểu) + nhận xét từng trang; bác bỏ Phương án B (gộp bài tập về nhà với tài liệu, trái CLAUDE.md) và sơ đồ hai nhánh (TB32 chuỗi thẳng). Báo cáo vòng 1 đã đổi tên nhan-xet-claude-* (Claude CLI thay Codex). |
| G5 hình vòng 1 người vẽ 2 (aa7f…) | — | — | — | sg-two-paths-deck, online-step-deck, two-sources-deck, old-sample-target (mới); correlated-drift-deck, target-network-timeline, two-state-target-deck (sửa nhãn); chữ ≥ 15,1 px. Điều phối viên xem sg-two-paths, old-sample-target, two-sources: đúng ý ghi chú. Chấp nhận. |
| G5 sửa vòng 1 m3 (a1fe…) | — | — | — | V1–V12 bản chấm + 8 mục độ chính xác; thứ tự mới 3-05↔3-04, 3-06/3-07 trước 3-17 (order_check đạt); 3 hình mới/sửa đã đặt. Không làm: số 193/32, lý do Montezuma, "bản sao" (ghi chú không có). Trung vị 35, max 40. Chấp nhận, chờ kiểm độ chính xác lại. Hình anchor-chain-deck/-l6 nhãn "bước tỉ lệ gradient" (adc7…): chấp nhận. |
| G5 hình special-case-stairs-deck (aa7f…) | — | — | — | bậc thang DQN → Q-learning trực tuyến với mạng → hàm tuyến tính → bảng Q, điều kiện đúng Hệ quả 08.13, 08.3; chữ ≥ 17,2 px. Yêu cầu sửa nhẹ: viền trái khối DQN bị cắt. |
| G5 sửa vòng 1 m2 (aed1…), hình | — | — | — | 4 hình đặt ở 2-05, 2-08, 2-12, 2-13 (bảng thay bằng hình + hai dòng định nghĩa); trung vị 34, max 38; 1600/390 sạch; footer 0. Chấp nhận. |
| G5 sửa vòng 1 m4, m5 (a2d0…) | — | — | — | m4 G1–G7: giới hạn mới "bước SGD tỉ lệ thang gradient" (g=(−2;20)), BƯỚC-ADAM, hình w-steps; m5: mục độ chính xác, 47/32, 79/32, phép hòa. Không làm các mục ghi chú không có (ghi đề xuất tác giả). Trung vị 35; 1600/390 sạch; footer 0 (4-02, 5-05 hở 14 px). Ghi chú §4 dùng lập luận "lệch mười lần" → đề xuất tác giả. Nhãn optimizer-steps-l1 → người vẽ. |
| G5 sửa vòng 1 m1, m6 (a058…) | — | — | — | m1 ưu tiên 1–5 (hình rays-vs-qstar ở 1-08, ký hiệu θ), m6 Phương án A (bậc thang 6-02, chữ giới hạn đã chốt); trung vị m1 35. |
| G5 ghép deck v2 (sau sửa vòng 1) | — | — | — | 72 trang; order 14/14; lint 0 chặn, 2 nghiêm trọng NOTECOPY (như Bài 07), trung vị 35; Playwright 1600/390: 0 katex-error, 0 tràn; formula_overflow 0; footer_check: 4-02, 5-03, 5-05 chạm (→ D sửa). Đóng băng frozen/deck-v2-pre.html; kiểm độ chính xác lại (acd3…). |
| G5 kiểm độ chính xác deck v2 (acd3…) | 0 | 0 | 2 | 11 | 23 mục v1: 21 sửa đúng, 2 một phần; 27 phép Fraction số mới, 0 lệch; giới hạn mới m4 đúng toán; thứ tự m3 không dùng kết quả trước khi có. TB: 6-03 gán sai giả thiết cho rút đều; 3-11 suy "chọn chậm" sai (lý do đúng: θ_ch > θ_nh ở cả hai). Chấp nhận cả 13; giao A, C, D, hai người vẽ sửa nhanh. |
| G5 ghép deck v3 (sau sửa độ chính xác lần 2) | — | — | — | 72 trang; order 14/14; lint 0 chặn, 2 nghiêm trọng NOTECOPY (Nội dung, như Bài 07), trung vị 35; Playwright 1600/390: 72 trang, 0 katex-error, 0 tràn; footer 0; formula_overflow 0. Điều phối viên xem tờ ảnh 1, 6, 8 (mạch 1, 3–4, 5–6): đạt. Commit + push chu kỳ 1 (sửa vòng 1). |
| G5 chấm deck vòng 2 (khởi chạy) | run_review.sh, prev 1 | — | — | — | trên fe37b43 (frozen/deck-v2.html). |
| G5 chấm deck vòng 2 (m1, m2) | run_review.sh | — | — | — | m1 8,5/8/8/8,5/8/8,5/8,5 (từ 8/7,5/7,5/8/7,5/8/8, không đứng điểm); m2 8,5/8,5/8/8,5/8,5/8,5/9 (từ 8,5/8/7,5/8/8,5/8,5/8; +1 ở "Từ lý thuyết", không đứng điểm). Phân loại xu-ly-deck-v2.md; giao A, B. |
| G5 chấm deck vòng 2 (m3) | run_review.sh (Claude CLI) | — | — | — | m3 8,5/8,5/8/8/8,5/8,5/8,5 (từ 8/8/7,5/8/8,5/8/8): tăng TB 0,36, không tiêu chí +1 → đứng điểm lần 1. Đổi chiến lược: lấp các chỗ hổng trong phần "Kể lại như sinh viên" và đóng điểm trừ của "Mạch dẫn dắt", "Trực quan hóa". Giao C. |
| G5 sửa vòng 2 m1 (a058…) | — | — | — | Ưu tiên 1–5 của bản chấm: 1-07 hộp lý do phi ví dụ, "mạng không tầng ẩn" là trường hợp riêng trùng Bài 07; 1-08 lời giải thành kết luận (hiệu cùng dấu, π* cần trái dấu; kiểm: q* Mát +3/4, Nóng −25/2); 1-09 đặt trước 1-08; 1-06 định nghĩa có chủ ngữ; 6-01 "hướng bay". Trung vị 35. Không làm: dòng Ví dụ ở 1-06 (vượt trung vị). Chấp nhận; chờ ba hình của người vẽ 1. |
| G5 chấm deck vòng 2 (m4) | run_review.sh (Claude CLI) | — | — | — | m4 8/8/7,5/8/8/8/8 (từ 6,5/7/7/7,5/7,5/7,5/7; +1,5 và +1): không đứng điểm. Giao D. |
| G5 hình vòng 2 m1 (người vẽ 1, adc7…) | — | — | — | rays-vs-qstar (ngoặc hiệu q*, Δ trên tia), anchor-chain-deck/-l6, markov-observation. Lệch nhỏ: "Atari; tính tay: xe đua" hai dòng; l6 không có nhãn dưới khối. Chấp nhận sau khi điều phối viên xem ảnh. |
| G5 đề xuất hình vòng 2 m3 (C) | — | — | — | Chấp nhận: old-sample-target điền τ₀ (kiểm y = 79/32), replay-batches "có từ trước", hình mới w-chase-target-deck cho 3-19. Điều phối viên tính lại: w₃ (C = 2) = 351/256, không phải 87/64 như đề xuất; C tự đính chính cùng lúc. Giao người vẽ 2. 3-17 chuyển sau 3-19 (điều kiện order_check). |
| G5 hình m1 vòng 2: điều phối viên xem 1-08, 1-04 | — | — | — | 1-04 đạt. 1-08: nhãn Mát/Nóng bị ngoặc cắt, hai ngoặc ở Nóng sát nhau → yêu cầu người vẽ 1 chỉnh. |
| G5 sửa vòng 2 m2 (aed1…) | — | — | — | 2-01, 2-03 "Dạng khác", 2-04 hình lồng mới, 2-06, 2-10, 2-11/12 nhãn "Định nghĩa." (ghi chú không đánh số; ghi vào đề xuất tác giả), 2-13; bỏ chữ trùng hình. Không làm: câu Atari, "một lần tính" (không có hoặc trái ghi chú), trục 2-11. Trung vị 34, max 37; order 14/14; footer mạch 2 sạch. Chấp nhận. |
| G5 đề xuất hình vòng 2 m4 (D) | — | — | — | Chạy lại m4_v2.py, số khớp. Chấp nhận lớp optimizer-steps-deck-l1x2 (g gấp đôi, cắt ở mép trục), w-steps-deck kéo tới k = 20 (SGD vượt Adam ở k = 12, RMSProp ở k = 16). Giao người vẽ 1, cùng việc sửa chạm chân trang 1-04. |
| G5 chấm deck vòng 2 (m5) | run_review.sh (Claude CLI) | — | — | — | m5 8/8/7,5/8/8,5/8/8 (từ 7,5/7,5/7/7,5/8/7,5/7,5; +0,5 mọi tiêu chí, TB 0,5): không đứng điểm. Giao D sau m4. |
| G5 chấm deck vòng 2 (m6) | run_review.sh (Claude CLI) | — | — | — | m6 8,5/8,5/8/8/8,5/8,5/8,5 (từ 8/7,5/7,5/7,5/7,5/7,5/8,5; ba tiêu chí +1): không đứng điểm. Giao A. |
| G5 hình vòng 2 (người vẽ 1) | — | — | — | anchor-chain-deck thấp 26 px (1-04 hết chạm); lớp optimizer-steps-deck-l1x2; w-steps-deck k = 0…20. Chấp nhận; footer 3-11, 4-01, 4-03 giao C, D. |
| G5 sửa vòng 2 m3 (a1fe…, chiến lược lấp chỗ hổng kể lại) | — | — | — | Lấp chỗ hổng ở 3-01, 02, 04, 06, 07, 11, 14, 16, 19; 3-17 thành trạm "đã xử lý / còn mở", đặt sau 3-19; 3-19 dùng hình w-chase-target. 3-20 đổi sang C = 4, vì hình 3-19 đã lộ đáp số cũ. Điều phối viên kiểm: κ₄ = 3/2 − ½·(3/4)⁴ = 687/512 ✓; các phương án nhiễu là (9/8)⁴ (không mạng mục tiêu), (39/32)² (nhầm C = 2), 3/2 (giá trị mục tiêu). Không làm: các mục ghi chú không có. Trung vị 35, order đạt, footer 0. Chấp nhận. |
| G5 sửa vòng 2 m6 (a058…) | — | — | — | 6-01 bảng khớp nhãn mạch 1–5; 6-02 lý do hai hàng; 6-03 kết luận có lý do; 6-04 câu tự kiểm 3, 4 mới; 6-06 "ba môi trường". Không làm: lý do "nhiễu" cho chệch dương (ghi chú không có). Mật độ 79/79/80/75/35/80 (trần 80); order 15/15; footer 0. Chấp nhận; chờ hình anchor-chain-l6, stairs. |
| G5 hình vòng 2 m6 (người vẽ 1) | — | — | — | anchor-chain-l6 (DQN hai ô, hai giới hạn treo từ DQN, ô "cực đại chệch lên"/giới hạn mở; bỏ nhãn vai trò vì chạm chân trang), special-case-stairs (ba dòng điều kiện bằng lời, tên thuật toán). Điều phối viên xem 6-01, 6-02, 3-19 ở 1600: đạt; 3-19 kiểm κ_C = 1 khi γ = ½. |
| G5 đề xuất hình vòng 2 m5 (D) | — | — | — | Chấp nhận: frame-ambiguity thêm vợt, nhãn "bóng còn"/"vợt đỡ" (Ví dụ 08.14); frame-stack nhãn ví dụ/phi ví dụ; stack-shift-l1 khung 4 nhấp nháy mất bóng, cực đại giữ (Nhận xét 08.21). Giao người vẽ 2. |
| G5 sửa vòng 2 m4, m5 (a2d0…) | — | — | — | m4: 4-04 −α·sign g, cột g gấp đôi; 4-01 fragment l1x2; 4-03 nghĩa m, β; 4-05 thứ hạng dài hạn. m5: 5-01 công thức kỳ vọng trộn; 5-03/5-04 dùng chung lô t = 4, δ (2; −175/16) → (1; −31/16) sau cắt (số mới, cần kiểm độ chính xác); 5-05 lý do Mát hòa; 5-06 làm lại. Không làm: các mục ghi chú không có. Trung vị 35, order đạt, footer sạch. Chấp nhận, chờ kiểm độ chính xác v3. |
| G5 ghép deck v3 (sau sửa vòng 2) | — | — | — | 72 trang; order 14/14; lint 0 chặn, 2 nghiêm trọng NOTECOPY (như cũ), trung vị 35, 32 trang có hình; Playwright 1600/390: 0 katex-error, 0 tràn; footer 0; formula_overflow 0. Đóng băng frozen/deck-v3-pre.html; kiểm độ chính xác v3 (acd3…). |
| G5 kiểm độ chính xác v3 (acd3…) | 0 | 0 | 1 | 7 | 13/13 số mới đúng (Fraction); thứ hạng k = 12, 16 xác nhận bằng mô phỏng; thứ tự mới m1, m3 không dùng kết quả trước khi có. TB: 5-04 dùng θ⁻ của mạch 3 (học từ thưởng chưa cắt) trong khi DQN(T) cắt khi lưu → thêm giả định "chỉ cắt ở lô này", ghi chú trình bày nêu số khi cắt từ đầu. Nhẹ: 2-11/12 nhãn Định nghĩa, 2-04 "chỉ thị", 3-04 ngoặc, 3-19 câu xe đua, ghi chú trình bày 3-07/3-17, 6-02 (o,a) xác suất dương. Chấp nhận cả 8; giao A, B, C, D. |
| G5 ghép deck v3 cuối (sau sửa độ chính xác v3) | — | — | — | 72 trang; order 14/14; lint 0 chặn, trung vị 35; Playwright 1600/390: 0 katex-error, 0 tràn; footer 0; formula 0. Commit + push hết chu kỳ 1 (vòng 2 + sửa). Mở vòng chấm 3 trên frozen/deck-v3.html. |
| G5 chấm deck vòng 3 (khởi chạy) | run_review.sh, prev 2 | — | — | — | trên 556c5e4 (frozen/deck-v3.html). |
| G5 chấm deck vòng 3 (m1) | run_review.sh | — | — | — | m1 8,5/8,5/8,5/8,5/8,5/9/8,5 (từ 8,5/8/8/8,5/8/8,5/8,5; TB +0,29, không +1) → đứng điểm lần 1. Đổi chiến lược: lấp chỗ hổng phần kể lại. Giao A. |
| G5 chấm deck vòng 3 (m2) | run_review.sh | — | — | — | m2 8,5/8,5/8,5/8,5/9/9/9 (từ 8,5/8,5/8/8,5/8,5/8,5/9; TB +0,21) → đứng điểm lần 1. Đổi chiến lược: lấp chỗ hổng phần kể lại cho bốn tiêu chí 8,5. Giao B. |
| G5 hình vòng 3 m1 (người vẽ 1) | — | — | — | anchor-chain-deck/-l6 "bước tỉ lệ thang gradient"; rays-vs-qstar nguồn θ "Bài 07, sau lượt 1" (kiểm ghi chú dòng 115, Ví dụ 07.17), vòng q* lớn hơn; atari-pipeline "bộ lọc trượt trên ảnh". Footer 0. Chấp nhận. |
| G5 chấm deck vòng 3 (m4) | run_review.sh | — | — | — | m4 8,5/8/8/8/8,5/8/8 (từ 8/8/7,5/8/8/8/8; TB +0,21) → đứng điểm lần 1. Đổi chiến lược: lấp chỗ hổng phần kể lại. Giao D. |
| G5 sửa vòng 3 m1 (a058…, chiến lược lấp chỗ hổng kể lại) | — | — | — | 1-07 tiêu đề và hộp (phi ví dụ đủ nhỏ để tính tay; mạng không tầng ẩn là trường hợp riêng); 1-08 lời giải nối sang 1-10; 1-06 thêm Ví dụ Atari; 1-02; 1-03 mục tiêu 4. Không làm: chú giải τ_k, "trò chơi điện tử", "điểm kiểm định" (vượt trần/trung vị). Trung vị 35; order 15/15. Chấp nhận. Footer 2-05 (mạch 2) giao B. |
| G5 chấm deck vòng 3 (m3) | run_review.sh | — | — | — | m3 8,5/8,5/8,5/8,5/9/9/8,5 (từ 8,5/8,5/8/8/8,5/8,5/8,5; TB +0,29, không +1) sau khi đã đổi chiến lược → đứng điểm lần 2: DỪNG mạch 3. Mục còn lại trong nhan-xet-codex-mach3-2026-12-31-vong3.md chuyển vào đề xuất tác giả. |
| G5 đề xuất hình vòng 3 m4 (D) | — | — | — | Kiểm số: SGD g gấp đôi (½; −5), RMSProp (½; −½), Adam (¼; −¼), √ν = (½; 5). Chấp nhận: nhóm optimizer-steps thu trục θ_nh ½ (l1x2 không còn cắt), lớp l4, hình rmsprop-bars-deck ở 4-02 (bỏ dòng thay số ν, giữ công thức có chú giải và dòng thay số bước). Giao người vẽ 2. |
| G5 sửa vòng 3 m4 (a2d0…, chiến lược lấp chỗ hổng kể lại) | — | — | — | 4-01: 1/|B|, giới hạn "nhân mọi phần thưởng với 2" (kiểm: θ = θ⁻ = 0 nên δ = R, g tỉ lệ R); 4-02 √ν = ½|g|; 4-04 √ν̂ = |g|; 4-05 C = 1; 4-06 bước 2 RMSProp = 4/√7·α ≈ 1,51α (kiểm), giảm dần về α. Không làm: các mục ghi chú không có. Trung vị 35. Chấp nhận; chờ hình. |
| G5 sửa vòng 3 m2 (aed1…, chiến lược lấp chỗ hổng kể lại) | — | — | — | 2-13 hai câu nguồn bất ổn khớp 2-11/2-12; 2-12 điểm xuất phát θ = (5/8; −5) sau lượt 1; 2-14 lý do phương án B; 2-06 dạng "Nếu… thì", ∇q = x(O_i); 2-03; sửa nhẹ 2-02/09/11. Không làm: "một lần tính" (trái ghi chú), lý do cần lô ở 2-05 (chạm chân trang). Trung vị 35, footer 0, order 14/14. Chấp nhận. 5 đề xuất hình (two-sources, moving-target, correlated-drift, nested-classes, q-network): kiểm dãy θ_nh 0 → ½ → ½ → 33/32 → −5 khớp Ví dụ 08.5; giao người vẽ 1. |
| G5 chấm deck vòng 3 (m5) | run_review.sh | — | — | — | m5 8/8/8/8/8,5/8/8 (từ 8/8/7,5/8/8,5/8/8; TB +0,07) → đứng điểm lần 1. Đổi chiến lược: lấp chỗ hổng phần kể lại. Giao D. |
| G5 hình vòng 3 m4 (người vẽ 2) | — | — | — | Nhóm optimizer-steps thu trục θ_nh ½ (l1x2 tới đúng (½; −5)); lớp l4; hình rmsprop-bars-deck (600 px). Chữ nhỏ nhất ban đầu 15,2 px → yêu cầu nâng: nay 16,6 / 16,1 px; nhãn Adam "bằng nửa RMSProp". Chấp nhận. |
| G5 chấm deck vòng 3 (m6) | run_review.sh | — | — | — | m6 8,5/8,5/8,5/8,5/9/8,5/9 (từ 8,5/8,5/8/8/8,5/8,5/8,5; TB +0,29) → đứng điểm lần 1. Đổi chiến lược: lấp chỗ hổng phần kể lại. Giao A. Báo cáo vòng 3 đã đổi tên nhan-xet-claude-*. |
| G5 hình vòng 3 m2 (người vẽ 1) | — | — | — | Năm hình: two-sources (giữ 2: δ giảm; xen τ₃; lần cập nhật), moving-target, correlated-drift (phi ví dụ lượt 1, dải M N M N, xen Nóng), nested-classes, q-network (Atari: tích chập). Điều phối viên xem 2-12, 2-13 ở 1600: đạt; kiểm y = 2 + ½·5/8 = 37/16. Footer 5-03/04/05 đang do D sửa. |
| G5 đề xuất hình vòng 3 m6 (A) | — | — | — | Chấp nhận: anchor-chain-l6 (mũi tên "thưởng khác thang" tới Tiền xử lý theo ghi chú §5.2; ngoặc "cả bốn lấy cực đại" tới ô giới hạn mở; gỡ rối đường vào/ra khối DQN), stairs tách "cập nhật mỗi bước"/"đồng bộ mỗi bước". Giao người vẽ 1. |
| G5 đề xuất hình vòng 3 m5 (D) | — | — | — | frame-ambiguity: đề xuất "mất bóng" ở hàng bay xuống trái Ví dụ 08.14 ("vợt chỉ đỡ được bóng bay xuống") → chấp nhận có sửa: "chưa cần đỡ" / "phải đỡ ngay". stack-shift-base "= hàng bay xuống": chấp nhận có điều kiện. Giao người vẽ 2. |
| G5 sửa vòng 3 m4, m5 (a2d0…, chiến lược lấp chỗ hổng kể lại) | — | — | — | 4-02 hình rmsprop-bars, bỏ dòng thay số ν; 4-04 lớp l4. 5-01 định nghĩa ȳ↓, ȳ↑; 5-03 lý do RMSProp/Adam không cân lại; 5-04 175/32 ≈ 5,5; 5-05 v_* sau cắt; 5-06 lời giải theo cặp; 5-08 θ_nh không cắt = 33/32 − 177/64 = −111/64 (kiểm). Trung vị 35, footer sạch. Chấp nhận; chờ hình m5, m6 rồi kiểm độ chính xác v4. |
| G5 sửa vòng 3 m6 (a058…, chiến lược lấp chỗ hổng kể lại) | — | — | — | 6-01 ô giới hạn DQN "bước tỉ lệ thang gradient và thưởng"; 6-02 lý do "vì 2γ > 1"; 6-03 kết luận hai chiều (ủng hộ hai cơ chế; bộ ba còn đủ, không bảo đảm hội tụ); 6-04 câu 3. Mật độ 80/78/80/74; order 15/15; footer 0. Chấp nhận; chờ anchor-chain-l6, stairs. |
| G5 ghép deck v4 (sau sửa vòng 3) | — | — | — | 72 trang; order 14/14; lint 0 chặn, trung vị 35, 33 trang có hình; Playwright 1600/390: 0 katex-error, 0 tràn; footer 0; formula 0. Đóng băng frozen/deck-v4-pre.html; kiểm độ chính xác v4 (acd3…). |
| G5 kiểm độ chính xác v4 (acd3…) | 0 | 0 | 0 | 5 | 8/8 mục v3 sửa đúng; mọi số mới đúng (Fraction); toạ độ hình khớp; nhãn mới khớp ghi chú. Nhẹ: vị trí bóng ở frame-ambiguity (6;3), 4-04 lại mất "ε_opt ≈ 0", stack-shift nhãn → "bóng đang rơi", 5-01 "kỳ vọng mục tiêu", 6-03 "trong chu kỳ". Chấp nhận cả 5; giao người vẽ 2, D, A. |
| G5 ghép deck v4 cuối (sau sửa độ chính xác v4) | — | — | — | 72 trang; order 14/14; lint 0 chặn; Playwright 0 lỗi; footer 0; formula 0. 6-03: điều phối viên bác "không chắc" (rào đón) và "Phát lại" (lệch thuật ngữ), A dùng lại "không bảo đảm", "Bộ nhớ phát lại" (79 từ). Commit + push (chu kỳ 2, vòng 3), mở vòng 4. |
| G5 chấm deck vòng 4 (khởi chạy, m1 2 4 5 6; m3 đã dừng) | run_review.sh, prev 3 | — | — | — | trên ea05aec (frozen/deck-v4.html). |
| G6 sửa tham chiếu chéo 08.k trong Bài 09–13 | general-purpose, opus, high (a61c…) | — | — | — | Chạy song song với chấm vòng 4; chỉ ghi tệp Bài 09–13, không đụng planning/lec-11. |
| G6 tham chiếu chéo (a61c…) | — | — | — | 49 tham chiếu 08.k trong Bài 09–13 kiểm và sửa (đối chiếu bản cũ 45bf4c8); 7 tệp (ghi chú 09/10/11, hai notebook lec-09, deck 09, 11). Điều phối viên kiểm số mới trong ghi chú: Định nghĩa 08.4/08.8/08.10/08.11/08.18, Nhận xét 08.7/08.17/08.21, Thuật toán 08.12 đúng tên. Lệch ký hiệu Bài 09 (1/b, η, b) → đề xuất tác giả. Chấp nhận. |
| G5 chấm deck vòng 4 (m1) | run_review.sh | — | — | — | m1 9/8,5/9/8,5/9/9/8,5: STOP passed (mạch mở đầu, điều kiện dừng không xét hiểu trực quan thuật toán, trực quan hóa, từ lý thuyết đến thuật toán). Mạch 1 xong. |
| G5 chấm deck vòng 4 (m2) | run_review.sh | — | — | — | m2 8,5/8,5/8,5/9/9/9/9 (từ 8,5/8,5/8,5/8,5/9/9/9; TB +0,07) sau khi đã đổi chiến lược → đứng điểm lần 2: DỪNG mạch 2; mục còn lại chuyển đề xuất tác giả. |
| G5 chấm deck vòng 4 (m4) | run_review.sh | — | — | — | m4 8,5/8/8,5/8,5/8,5/8/8 (từ 8,5/8/8/8/8,5/8/8; TB +0,14) → đứng điểm lần 2: DỪNG mạch 4; mục còn lại chuyển đề xuất tác giả. |
| G5 chấm deck vòng 4 (m5) | run_review.sh | — | — | — | m5 8,5/8/8/8,5/8,5/8/8 (từ 8/8/8/8/8,5/8/8; TB +0,14) → đứng điểm lần 2: DỪNG mạch 5; mục còn lại chuyển đề xuất tác giả. |
| G5 chấm deck vòng 4 (m6) | run_review.sh (Codex) | — | — | — | m6 8,5/9/8,5/8/8/8,5/8,5 (từ 8,5/8,5/8,5/8,5/9/8,5/9) → đứng điểm lần 2: DỪNG mạch 6. **Kết thúc G5:** m1 STOP passed (vòng 4); m2, m4, m5, m6 dừng vì đứng điểm lần 2 ở vòng 4; m3 dừng ở vòng 3. Deck cuối = ea05aec. Mục còn lại chuyển đề xuất tác giả. |
| G6 dọn hình | điều phối viên | — | — | — | git rm 14 SVG lec-08 không còn trang nào dùng (grep toàn repo trừ planning); giữ termination-truncation.svg vì ghi chú Bài 10 dùng. |
| G6 thẻ trang chủ (a61c…), đồng bộ outline + storyboard (a33c…) | — | — | — | giao. |
| G6 thẻ trang chủ (a61c…) | — | — | — | Tiêu đề "Mạng Q sâu (DQN)"; mô tả liệt kê bốn đối tượng của ghi chú. Chấp nhận. Xóa tệp phần _lec08-phan-*.html. Tệp đề xuất de-xuat-tac-gia-2026-12-31.md (điều phối viên tổng hợp). |
| G6 commit dẫn chiếu | điều phối viên | — | — | — | 81fb5ef (Bài 09), 1844459 (Bài 10), 3c4d44c (Bài 11). Sơ suất: 14 SVG lec-08 đã git rm từ trước bị gộp vào 81fb5ef (Bài 09). Không sửa lịch sử (luật repo); ghi lại ở đây và báo tác giả. |
| G6 đồng bộ outline + storyboard (a33c…) | — | — | — | storyboard: mục "Đồng bộ với deck cuối", 72 trang theo ea05aec, hình và lớp cập nhật; outline: 72 trang (10/16/22/8/9/7), bảng bài tập khớp 6-05. Chấp nhận. **G6 xong.** |
