# Nhật ký xây dựng lại Bài 04

## Lịch sử giai đoạn lập kế hoạch — 2026-09-28

Người dùng yêu cầu bỏ toàn bộ dàn bài cũ, lập lại từ đầu theo Sutton–Barto chương 4 rồi viết lại bộ trang chiếu; tiêu đề, nội dung và ghi chú phải học thuật, thống nhất ký hiệu. Điều phối viên đã chấp nhận kế hoạch tác nghiệp 7 mạch, 45 trang, 120 phút. Lượt này thay toàn bộ `analysis.md`, `outline.md`, `storyboard.md`, `review-log.md` và loại `note-for-author.md` cũ không còn hiệu lực. Không đọc/dùng outline hoặc storyboard cũ làm khung. Tại thời điểm kết thúc giai đoạn lập kế hoạch, HTML, SVG, index và ghi chú công khai chưa được sửa; các giai đoạn triển khai và rà tiếp theo được ghi bên dưới.

Các tệp quy trình của kho đã được sửa trước lượt này được giữ nguyên: `AGENTS.md`, `prompt_lecture_note_deck.md`, `.codex/README.md`, `.codex/config.toml`, `.codex/workflow-smoke-test-prompt.md`, `openrouter-mcp/README.md`. Không dùng OpenRouter, không đọc `.env`/bí mật, không gọi mô hình qua API hoặc CLI.

## Điều phối và bằng chứng mô hình

| Tác tử | Vai trò | Cấu hình được chỉ định từ lời gọi gốc | Trạng thái ở lượt này |
|---|---|---|---|
| lec04_planner | Lập kế hoạch và kiểm chứng số chỉ đọc | `model: gpt-6-astra`, `reasoning_effort: xhigh`, `fork_turns: none` | Kế hoạch và numeric-report được điều phối viên chấp nhận |
| lec04_source_map | Ánh xạ nguồn, tài sản, bài tập, ký hiệu chỉ đọc | Cùng cấu hình trên | source-report được điều phối viên chấp nhận; đủ 38 trang |
| lec04_research | Sutton–Barto và hai bộ đại học chỉ đọc | Cùng cấu hình trên | research được điều phối viên chấp nhận |
| lec04_outline_writer | Soạn mới bốn tệp kế hoạch | Cùng cấu hình trên theo phân công của điều phối viên | Đã tự biên tập; trạng thái lịch sử trước gate chấp nhận và triển khai HTML |

Cấu hình trên là cấu hình đã chỉ định trong công cụ tác tử gốc theo hồ sơ điều phối; chưa có bằng chứng công cụ xác minh riêng mô hình thực chạy hoặc tuyến xác thực subscription. Không dùng lời tự khai của tác tử để xác nhận hai điểm đó. Không tạo tác tử con trong lượt soạn.

Codex Slides đã mở dự án bền vững `20260928103306-b-i-04-gi-i-mdp-b-ng-quy-ho-ch-ng-h-s-vi-ukmg` theo session-context. Đây là shell dự án, chưa phải bằng chứng bài mới đã dựng hoặc rà bằng Codex Slides. URL: `http://127.0.0.1:4311/?resume=20260928103306-b-i-04-gi-i-mdp-b-ng-quy-ho-ch-ng-h-s-vi-ukmg`. Không chạy tạo nội dung bằng mô hình của plugin. Việc kiểm định RevealJS và tải hiện vật vào dự án chưa diễn ra ở giai đoạn lập kế hoạch này.

## Tiếp nhận nguồn và quyết định cấu trúc

- Đã đọc đầy đủ bản trích PDF nguồn 38 trang, dữ kiện và báo cáo số. Đã đọc chương 4 bản sách hoàn chỉnh; báo cáo nguồn đại học và hình nguồn được đọc độc lập, điều phối viên chấp nhận trước khi chốt kế hoạch.
- Mạch mới: A mở đầu 5 trang/10 phút; B đánh giá 8/22; C cải thiện 7/20; D lặp chính sách 6/18; E lặp giá trị 8/22; F quy hoạch động thực hành 6/16; G tổng hợp 5/12. Tổng 45/120. Mỗi mạch có kiểm tra riêng; 30 phút chữa bài ngoài tuyến chính, không tạo code demo.
- Mở bài theo thứ tự giới thiệu → nội dung/mục tiêu → bài toán → mô hình cụ thể → kiểm tra. Bellman tối ưu được đưa sau ví dụ cải thiện và chính sách ổn định. Đây là thay thứ tự theo chỉ dẫn người dùng, không tự nhận là giữ nguyên thứ tự PDF.
- Bỏ các trang mục lục lặp 11,16,22; thay mục lục đầu tr. 3. Các ý học thuật của toàn bộ 38 trang vẫn có đích, ghi chú hoặc sửa có lý do trong ánh xạ.

## Sửa nội dung và ký hiệu

| Vấn đề nguồn | Quyết định | Bằng chứng/đích |
|---|---|---|
| $G_t$ bị gọi là hàm phần thưởng | Dùng “tổng thưởng chiết khấu”, thưởng là $R_{t+1}$ | NG1 tr. 5; L04-A05 |
| Ký hiệu giá trị không thống nhất | $v_\pi,q_\pi$ chính xác; $V_k$ ước lượng; $i,k,t$ khác vai trò; $Q_V$ được định nghĩa rõ | Ledger outline; toàn bài |
| Tr. 19 bỏ đánh giá chính sách giữa | Khôi phục $(10,30)$ trước đổi $s_0$ sang b | L04-C06–C07,D02; số hữu tỉ kiểm chứng |
| Bảo đảm PI thiếu điều kiện | Đánh giá chính xác, giữ hành động cũ khi hòa; nếu đổi chọn cực đại theo thứ tự cố định; đầu ra cùng chính sách | L04-D03–D06; SB §4.3, Ex. 4.4 |
| Delta và sai số bị lẫn | Phần dư đo trên bảng được trả; sai số bị chặn bởi phần dư chia $1-\gamma$ | L04-B05–B06,E04,E07; hệ quả tự suy đã kiểm |
| Tại chỗ và bất đồng bộ bị đồng nhất | Tách ví dụ tại chỗ và quy trình bất đồng bộ; mọi trạng thái được cập nhật vô hạn lần trong bảo đảm | L04-F02–F03; SB §4.5 |
| Lưới thiếu biên/kết thúc | Đi trái c1 ở lại, thưởng -1; nhận 10 trên chuyển vào c5, giữ giá trị c5 bằng 0 | L04-E06,E08; ghi rõ bổ sung |
| Chi phí so sánh thiếu đơn vị | Đếm chi phí mỗi lượt với mô hình đặc/thưa; không khẳng định luôn nhanh hơn | L04-F01,G02 |
| CartPole rời rạc bị xem là MDP có sẵn | 324 tổ hợp là biểu diễn; còn cần p và điều kiện Markov, có thể cần terminal riêng | L04-F05–F06 |
| hw04 thiếu yêu cầu/biên | Câu hỏi xây dựng từ dữ kiện nguồn, nêu bổ sung biên, thưởng theo chuyển thực tế | L04-G03; đáp án $V_1=(-1,-1,-1,7.8,0)$, $V_2(c_3)=4.436$ |

Hệ quả phần dư và chi phí phép tính do nhóm suy từ công thức đã kiểm, không gán nguyên văn cho một trang sách. Không thêm chặn tổn thất chính sách. Không dùng lưới sách $\gamma=1$ làm ví dụ trung tâm; chỉ đọc thêm với điều kiện kết thúc thích hợp. GPI thêm theo chương 4 để tổng hợp cơ chế, không tuyên bố mọi xấp xỉ đều hội tụ.

## Tự kiểm no-ai-slop — Edit

Đã đọc `/home/tqlong/.codex/skills/no-ai-slop/SKILL.md` và `eval.md`. Phạm vi: tiêu đề 45 trang, luận điểm, ý chính, câu hỏi, đáp án và ghi chú học thuật dự kiến; văn bản phân tích và storyboard. Đặc trưng giữ: thuật ngữ Học tăng cường, cấu trúc giả thiết–suy luận–kết luận, ký hiệu chuẩn, các phân biệt chính xác/gần đúng và đồng bộ/tại chỗ, chức năng đánh giá học tập. Văn phong học thuật theo chỉ dẫn dự án có ưu tiên hơn gợi ý giữ giọng nói của skill.

Kết quả tự đối chiếu trực tiếp eval.md:

| Nhóm kiểm | Kết quả và bằng chứng hành động |
|---|---|
| Giữ ý, chi tiết và mức chính xác | Đạt: giữ bốn chuyển tiếp, gamma, các bảng nguồn; ghi riêng mọi bổ sung; không cắt giả thiết cần cho bảo đảm. |
| Câu có chức năng và động từ cụ thể | Đạt: tiêu đề gọi khái niệm hoặc kết quả; các nhiệm vụ dùng Tính/Xác định/Giải thích; bỏ tiêu đề tu từ và câu ca ngợi nguồn tr. 30,37. |
| Lời dẫn, nhấn mạnh rỗng, metadiscourse | Đạt sau sửa: loại “ngay bây giờ” khỏi dẫn nhập; không dùng “chúng ta”, “hãy quan sát”, “điểm mấu chốt” hay lời điều hành trong ghi chú dự kiến. |
| Nhịp câu khuôn mẫu và thay từ tùy tiện | Đạt: tên đánh giá/cải thiện/chính sách/bảng giá trị được dùng cố định; giữ cấu trúc trường trong hồ sơ vì chức năng kiểm định, không chuyển các nhãn đó ra mặt trang. |
| Khẩu hiệu, kết luận kịch tính, định dạng trang trí | Đạt: kết luận bằng nghiệm có giả thiết và nhiệm vụ đọc/tính; không emoji, khẩu hiệu hoặc câu kết ẩn dụ. Tổng kết và câu hỏi được giữ vì chức năng học tập rõ. |
| Mức biên tập và tự đọc cuối | Đạt trong phạm vi kế hoạch: không suy đoán tác giả, không dùng điểm phát hiện AI; câu toán học giữ nội dung và tính điều kiện. Bản đầy đủ nằm trong bốn tệp, thay đổi được ghi ở các mục trên. |

Đây là tự kiểm của tác tử soạn, chưa thay báo cáo Detect độc lập cho bài hoàn chỉnh. Những từ như “kết nối”, “thời lượng”, “quyết định” ở tệp quy trình là metadata được phép; không đưa chúng vào notes hoặc mặt trang.

## Rà tính liên tục theo Quill

Đã đọc `/home/tqlong/.codex/skills/quill/SKILL.md` và mục Outline/Threads trong `references/workflows.md`. Chỉ áp dụng việc theo dõi khái niệm, tiên quyết và quan hệ đầu vào–đầu ra; theo yêu cầu cụ thể, không khởi tạo `quill.json`, không tạo dự án sách.

Các mạch mở được đóng theo thứ tự: giá trị dài hạn của chính sách được giải ở B; hành động tốt hơn được giải ở C; lặp tới ổn định được giải ở D; chi phí đánh giá đầy đủ được xử lý ở E; lịch và mô hình được xét ở F; nghiệm và điều kiện được kiểm ở G. Dữ kiện không đổi giữa B–E: thưởng $(1,0,2,3)$ và $\gamma=0.9$. Lưới xác định và lưới ngẫu nhiên có nhãn dữ kiện riêng. Ký hiệu $Q_V$ chỉ xuất hiện sau định nghĩa, phần dư/chuẩn trước khi được dùng trong tiêu chuẩn dừng. Kết luận không thêm thuật toán trọng tâm. Không có cờ liên tục chưa giải quyết trong kế hoạch; mối nối D04→E05 cần giữ cách phát biểu định lý và chứng minh như storyboard đã ghi.

## Kiểm định cấu trúc lượt 1

- Đếm bằng script nội bộ: 45 mã duy nhất, 7 mạch, 120 phút; đúng số trang/thời lượng từng mạch. Đủ 38 hàng ánh xạ và 7 kiểm tra riêng có đáp án; bài tập G03 là mục thứ tám có yêu cầu.
- Công thức Markdown chỉ dùng `$...$` và `$$...$$`. Chuẩn hóa prime thành chỉ số trên ký tự apostrophe trong biểu thức KaTeX; không để ký tự điều khiển sinh do xử lý chuỗi.
- Các số chính được nhận từ báo cáo tính hữu tỉ đã chấp nhận. Không tạo bài demo hay notebook. Không có tài sản raster/ngoại lệ cần người dùng duyệt.
- Chưa xác nhận HTML, KaTeX render, SVG, phông chữ, đường dẫn, tràn trang, bàn phím, màn hình hẹp hoặc trạng thái Codex Slides vì lượt này chỉ lập kế hoạch. Các báo cáo rà độc lập còn chờ; không gắn trạng thái hoàn tất cho deck.

## Các bước phụ thuộc đã dự kiến ở giai đoạn lập kế hoạch

Điều phối viên kiểm tra kế hoạch và tác tử storyboard rà chỉ đọc. Sau khi được chấp nhận, tác tử soạn mới triển khai HTML/SVG theo kế hoạch, rồi thực hiện các lượt rà nội dung, kết nối, văn phong và góc nhìn sinh viên. Ghi chú công khai được đồng bộ ký hiệu và dẫn chiếu riêng, giữ chứng minh chuyên sâu và các ví dụ bổ sung khác dữ kiện deck. Nhật ký này sẽ tiếp tục được cập nhật bằng phát hiện, quyết định sửa và kiểm định thực tế.

## Triển khai RevealJS sau gate — 2026-09-28

Tác tử lec04_deck_writer nhận thông điệp PLAN_ACCEPTED sau khi tác tử dàn bài nhả quyền ghi. Vai trò: soạn HTML/SVG và cập nhật mô tả chỉ mục; cấu hình được điều phối viên chỉ định là model gpt-6-astra, reasoning_effort xhigh, fork_turns none. Đây là bằng chứng cấu hình lời gọi, không phải tự xác nhận mô hình thực chạy. Không tạo tác tử con, không dùng OpenRouter, API/CLI mô hình hoặc .env.

Đã thay toàn bộ lecture-04-giai-mdp-bang-quy-hoach-dong.html bằng 45 trang theo 45 mã đã duyệt, chia 7 mạch. Mỗi trang có ghi chú diễn giải học thuật và nguồn theo trang/mục cụ thể. Nội dung hiển thị có 8 mục “Câu hỏi:”, gồm 7 kiểm tra mạch và bài tập lưới ngẫu nhiên. Đáp án nằm trong ghi chú; dữ kiện hai trạng thái và lưới được giữ theo báo cáo số đã chấp nhận.

Tạo 10 SVG dp04-*: chín hình dự kiến cùng dp04-roadmap.svg biểu diễn bản đồ nội dung của A02. Storyboard đã bổ sung dòng tài sản cho hình bản đồ, không đổi số trang, thứ tự hoặc thời lượng. Mỗi SVG có role="img", title, desc; mọi ảnh nhúng có mô tả thay thế. Giữ nguyên năm SVG của ghi chú chuyên sâu. Không tạo tài sản raster.

Các quyết định triển khai:

- Chỉ dùng lớp giao diện trong lecture-slide.css; không có thẻ CSS cục bộ, không sửa CSS chung, RevealJS hay tiện ích.
- B05 định nghĩa chuẩn vô cùng và phần dư trước quy trình. Giả mã B05/D03/E04/F03 dùng danh sách HTML, giữ cỡ chữ thân bài, có đầu vào, dừng/ngân sách và đầu ra nhất quán.
- E06 đặt sơ đồ/quy ước cạnh bảng 0–4; G03 tách sơ đồ nhánh khỏi dữ kiện và câu hỏi. Công thức dài của lưới ngẫu nhiên nằm trong ghi chú, không giảm chữ để nhét trang.
- F03 ghi rõ điều kiện cập nhật vô hạn lần cho các trạng thái chưa kết thúc; giá trị kết thúc giữ bằng 0. Ghi chú áp dụng quy trình vào lịch ngược của lưới và kiểm phần dư toàn bảng bằng 0.
- Meta viewport cho phép phóng to trên điện thoại; giữ khung RevealJS 1280 × 720 và các cấu hình bắt buộc.
- G05 chỉ liên kết toàn bộ “Ghi chú chuyên sâu”; không ánh xạ bảy mạch sang bảy phần ghi chú theo số thứ tự.
- Mô tả Bài 4 ở index.html được sửa theo mạch đánh giá → cải thiện → lặp chính sách/lặp giá trị → bất đồng bộ và giới hạn mô hình.

### Tự biên tập no-ai-slop và rà Quill của HTML

Đã áp dụng Edit và đối chiếu trực tiếp no-ai-slop/eval.md cho toàn bộ tiêu đề, nội dung hiển thị, chú thích SVG, ghi chú diễn giả và mô tả chỉ mục. Giữ ký hiệu, điều kiện toán học, bốn chuyển tiếp nguồn và các lời giải. Loại metadata lập kế hoạch, lời điều hành, diễn giải về công việc người soạn và phần lặp lời giải không cần thiết. Không dùng lời ca ngợi, câu hỏi tu từ, kết luận kịch tính, từ đồng nghĩa thay tùy tiện hoặc suy đoán tác giả. Các câu có chức năng định nghĩa, lập luận, điều kiện, kết luận toán học hoặc đánh giá học tập. Tự kiểm các nhóm giữ ý, câu cụ thể, mẫu diễn đạt, định dạng và tự đọc cuối: đạt trong phạm vi bản soạn. Đây chưa thay thế Detect độc lập.

Rà tính liên tục theo Quill trên tuyến HTML: A thiết lập mô hình và nhu cầu tính tổng thưởng; B tính giá trị; C dùng đúng giá trị đó để so sánh hành động; D đánh giá lại chính sách mới; E cắt ngắn đánh giá và kiểm phần dư; F thay lịch, tổng hợp GPI và xem giới hạn mô hình; G kiểm lại nghiệm và chuyển sang bài tập từ nguồn. $Q_V$ chỉ dùng sau định nghĩa E03; chỉ số $i,k,t$ được phân biệt; lưới xác định và ngẫu nhiên có quy ước riêng. Không tạo quill.json.

### Kiểm tra của tác tử soạn

- Kiểm tra cấu trúc: 45 mã duy nhất khớp thứ tự kế hoạch; 7 phần ngoài; 45 khối notes; 8 nhãn “Câu hỏi:”; footer và thư viện cục bộ đúng.
- Kiểm tra đường dẫn: không có tài nguyên cục bộ bị thiếu; không tham chiếu raster; không có mã nội bộ ngoài thuộc tính HTML.
- Phân tích XML: cả 10 SVG hợp lệ, đủ vai trò và mô tả.
- KaTeX cục bộ: phân tích 578 biểu thức từ toàn bộ HTML, kể cả notes; không có lỗi cú pháp. KaTeX có cảnh báo bảng metric cho một số ký tự tiếng Việt trong hàm text, cần kiểm hiển thị ở lượt trình duyệt toàn bài.
- Kiểm tra trực quan cục bộ ở 1280 × 720: B05, D03, E04, E06, F03, G03. Cả sáu trang không tràn đáy; đã xem ảnh để kiểm chữ và đồ thị. Đã sửa đường dẫn mũi tên lưới và dời nhãn xác suất khỏi đường nối của hình ngẫu nhiên, rồi kiểm lại.
- Không sửa ghi chú công khai hoặc năm SVG gắn với ghi chú; đối chiếu git diff xác nhận các tệp đó và CSS/thư viện không đổi trong lượt này.
- Ảnh kiểm cục bộ ở /tmp/rl04-rebuild/writer-preview/. Chưa chạy thay lượt kiểm toàn bộ 45 trang/màn hình hẹp của điều phối viên; chưa tuyên bố hoàn tất năm báo cáo độc lập hoặc kiểm Codex Slides.

## Đồng bộ ghi chú chuyên sâu — 2026-09-28

Tác tử `lec04_note_sync` nhận `WRITE_NOTE` sau khi tác tử HTML nhả quyền ghi. Vai trò: đồng bộ ghi chú công khai; cấu hình do điều phối viên chỉ định là `gpt-6-astra`, mức suy luận `xhigh`, qua cơ chế tác tử gốc. Cấu hình lời gọi không được dùng để tự xác nhận mô hình thực chạy. Không tạo tác tử con, không dùng OpenRouter, API/CLI mô hình hoặc `.env`.

Phạm vi nội dung là `materials/lec-04/lecture-note.md`. Giữ bảy phần riêng, bảy câu kiểm tra kèm gợi ý/lời giải, 50 công thức khối và các chứng minh về khả nghịch, cải thiện chính sách, tính co, Banach, tối ưu trên lớp chính sách phụ thuộc lịch sử và chặn phần dư. Giữ nguyên bộ số bổ sung: thưởng $(2,-1,5,10)$, $\gamma=0{,}5$, lưới có thưởng vào đích $24$, ví dụ chặn sai số đầu $64$. Năm SVG `two-state.svg`, `policy-evaluation.svg`, `gridworld.svg`, `convergence.svg`, `cartpole.svg` giữ nguyên nội dung và SHA-256.

Đầu ghi chú xác định đây là học liệu chuyên sâu với bộ dữ kiện độc lập với deck. Đồng bộ $v_\pi,q_\pi,T_\pi,P_\pi,r_\pi$, bảng $V,U,W$, dãy $V_k$, điểm nhìn trước $Q_V$, chính sách $\pi_V$, phần dư $b_\pi(V),b_*(V)$ và ngưỡng $\eta$. Giữ $\theta$ là góc CartPole và $\varepsilon$ là sai số yêu cầu. Phép đánh giá vẫn trả $W$ với chặn $\gamma b_\pi(V)/(1-\gamma)$; lặp giá trị vẫn trả đúng $V$ đã đo phần dư và trích $\pi_V$. Ở giai đoạn đồng bộ ban đầu chưa đổi quy tắc bảng trả; quyết định M02/P01 ở lượt sửa cuối bên dưới thay thế quy ước này.

Loại 14 dẫn số trang chiếu cũ; thay bằng tên khái niệm, mục Sutton–Barto đã được kiểm chứng, hoặc bỏ dòng dẫn trùng ý. Bổ sung tham khảo chương 3–4 của Sutton–Barto, sửa quan hệ giữa ghi chú và deck, xác định phạm vi Bài 3, 6, 7, 9 của `hw3.pdf` ở tr. 1–2 trong tài liệu bốn trang. Các ví dụ điều chỉnh không được gán là dữ kiện của Sutton–Barto hoặc của deck mới.

### Quy ước trạng thái kết thúc

Điều phối viên chấp nhận $\mathcal S$ chỉ gồm trạng thái chưa kết thúc, $n=|\mathcal S|$, còn $\mathcal S^+$ bổ sung trạng thái kết thúc khi có. Bảng giá trị mở rộng bằng $0$ tại kết thúc; hạng tiếp diễn ở đó bằng $0$ và không lấy cực đại trên tập hành động kết thúc. Phần thưởng về sau được quy ước bằng $0$ trong tổng vô hạn.

Ma trận $P_\pi$ vẫn có cỡ $n\times n$ trên $\mathcal S$, tổng hàng không vượt $1$. Chứng minh khả nghịch thay bước tổng hàng bằng $1$ thành không vượt $1$. Công thức $r_\pi$ lấy tổng trên $\mathcal S^+$ để giữ phần thưởng chuyển vào trạng thái kết thúc. Chứng minh theo lịch sử xác định khai triển hành động tại trạng thái chưa kết thúc; tại kết thúc phần thưởng và phần tiếp diễn bằng $0$. Không mở rộng kích thước ma trận hoặc thêm hành động hình thức. Đây là sửa giả thiết của ghi chú; không thay số, quỹ đạo trước kết thúc hay ý của chứng minh.

### Biên tập no-ai-slop và rà Quill

Đã đọc `no-ai-slop/SKILL.md`, `eval.md`, `quill/SKILL.md` và mục Revise/Outline trong tài liệu quy trình của Quill. Áp dụng Edit và tự đối chiếu `eval.md` cho toàn bộ tiêu đề, thân bài, gợi ý, lời giải và nguồn của ghi chú. Các mẫu đã sửa có bằng chứng gồm “hãy theo đúng trạng thái kế”, “Hai điểm thực hiện quan trọng”, “tuyệt đối không trả”, “đã có trong tay”, “Tính duy nhất quan trọng vì...” và lời dẫn lặp “Kiểm lại...”. Bản sửa nêu trực tiếp đối số, phép tính, quy tắc đầu ra hoặc hệ quả toán học. Giữ định nghĩa, nhãn định lý, câu hỏi và tổng hợp vì chức năng học tập. Các nhóm giữ ý, câu cụ thể, mẫu diễn đạt, định dạng và tự đọc cuối đều đạt trong phạm vi tự kiểm; không dùng điểm phát hiện AI hoặc suy đoán tác giả. Kết quả này không thay thế Detect độc lập.

Quill được dùng để đối chiếu mạch mô hình → điểm nhìn trước/Bellman → đánh giá → cải thiện/lặp chính sách → lặp giá trị → chứng minh/sai số → chứng nhận và bài tập. Ghi chú giữ cấu trúc riêng; bảy ID chủ đề được bảo toàn, không coi thứ tự các phần là ánh xạ một–một với bảy mạch của deck. Không tạo `quill.json` hoặc cấu trúc dự án sách.

### Kiểm tra bản đã chuẩn bị

- KaTeX cục bộ: 1.071 biểu thức trong bản đồng bộ trước bổ sung terminal dựng được với `throwOnError=true`, `strict='error'`; không lỗi. Sau sửa terminal, kiểm riêng 42 biểu thức trong các đoạn thay đổi, không lỗi; tổng bản cuối là 1.084 biểu thức, trong đó 50 công thức khối.
- So sánh theo thứ tự: 49 trong 50 công thức khối giữ nguyên nội dung qua ánh xạ ký hiệu; công thức duy nhất sửa nội dung là miền tổng của $r_\pi$ để bao gồm thưởng vào trạng thái kết thúc. Các bước chứng minh vẫn được giữ.
- Giữ đủ 7 ID duy nhất, 7 câu kiểm tra và cùng số khối gợi ý, lời giải, chứng minh; công thức Markdown chỉ dùng `$...$` và `$$...$$`.
- Tính lại bằng phân số chính xác: ba lượt đánh giá $(2,5),(3,6),(3{,}5,6{,}5)$; ba bảng cải thiện; lưới đến $V_5=V_4=(1{,}25,4{,}5,11,24,0)$; $b_*(V_3)=3$; các chặn sai số $0{,}3$ và $0{,}2$ đều khớp.
- Danh sách đường dẫn và SHA-256 của năm SVG không đổi. Không còn tham chiếu số trang chiếu cũ hoặc ký hiệu thuộc phạm vi đồng bộ.

Ngoài phạm vi ghi chú, sửa đúng một lỗi tên tệp trong `prompt_lecture_note_deck.md`: `lecture-style.css` thành `lecture-slide.css`, theo yêu cầu điều phối. Không sửa phần khác của tài liệu quy trình. Bản chuẩn bị và báo cáo chi tiết nằm trong `/tmp/rl04-rebuild/lecture-note-synced.md` và `note-sync-plan.md`; không đưa tệp tạm vào kho. Lượt này không chạy lại rà nội dung hoặc viết lại bản đã duyệt; kiểm trình duyệt và năm báo cáo độc lập thực hiện trên bản đã cố định ở giai đoạn tiếp theo.

## Sửa ký hiệu sau kiểm tra toàn bài — 2026-09-28

Điều phối viên và tác tử kiểm định storyboard phát hiện lỗi nghiêm trọng ở mặt trang L04-A03, L04-A04, L04-A05, L04-B01, L04-B02: 15 biểu thức mất tổng cộng 16 dấu gạch chéo trước lệnh TeX. Ví dụ mathcal, gamma, pi, cdot vẫn được KaTeX đọc như tích các chữ cái, nên kiểm cú pháp trước đó không phát hiện lỗi ngữ nghĩa này. Nguyên nhân là chuỗi JavaScript không giữ nguyên ký tự khi ghi khối đầu của tiện ích sinh HTML; khai báo raw ở Python không khôi phục được ký tự đã mất trước đó.

Sau gate FIX_ESCAPE, tác tử lec04_deck_writer sửa trực tiếp năm trang và các literal tương ứng trong tiện ích sinh. Các ghi chú gốc bị hỏng trong tiện ích cũng được khôi phục; bỏ lớp vá ghi chú sau khi sinh. Không chạy lại bước ghi HTML của tiện ích để tránh ghi đè các sửa đổi hiện có. Đã bổ sung kiểm lệnh TeX bị mất dấu và ký tự điều khiển trước bước xuất; chạy riêng phần tạo chuỗi trong bộ nhớ xác nhận 45 chuỗi trang khớp HTML hiện tại, không ghi tệp đầu ra.

Quét toàn bộ 578 biểu thức trên mặt trang và trong ghi chú không còn tên lệnh TeX bị viết trần; ba nhóm báo nhầm đã đối chiếu là tích jR, môi trường aligned và tích nmd trong chi phí. KaTeX vẫn kiểm cú pháp 578 biểu thức thành công. Kiểm này bổ sung cho việc đọc công thức, không thay thế rà chính xác toán học.

Điều phối viên đồng thời phát hiện CSS viết hoa tiêu đề làm đổi ký hiệu chữ thường trong bốn tiêu đề thẻ ở L04-C02 và L04-D02. Đã thay tiêu đề thẻ bằng nhãn tiếng Việt “Hành động thứ nhất/thứ hai” và “Trạng thái thứ nhất/thứ hai”, đưa $a,b,s_0,s_1,(b,b)$ xuống thân thẻ. Không sửa CSS chung, cỡ chữ, công thức, mã hoặc thứ tự trang. Các tiêu đề toán còn lại ở B02/E07 chỉ có chữ hoa $V$ và chỉ số số học, không chịu thay đổi ý nghĩa.

Kiểm lại trình duyệt 1280 × 720 trên A01–A05, B01–B04 và C02/D02; không thấy phần tử nội dung tràn khung. A03 hết tràn chú thích sau khi khôi phục lệnh TeX, không cần giảm chữ hoặc thay nội dung. Đã xem trực tiếp ảnh A03, A05, B02, C02, D02 để xác nhận ký hiệu. Ảnh tại /tmp/rl04-rebuild/writer-escape-preview/. Giữ 45 mã, 7 mạch và 45 notes. Phạm vi trang thay đổi của lượt sửa là A03, A04, A05, B01, B02, C02, D02.


## Bản cố định cho năm vai độc lập — 2026-09-28

Năm tác tử chỉ đọc rà cùng bản đã sửa lỗi escape và ký hiệu tiêu đề. Điều phối viên kiểm đủ 18 SHA-256 trước khi giao `WRITE_FINAL`; không có thay đổi giữa các lượt rà. Bảng dưới là hồ sơ bền vững của manifest, không phụ thuộc tệp tạm. Những phát hiện và trích đoạn của các báo cáo ở sau phản ánh bản này, trước lượt sửa cuối.

| Tệp | SHA-256 |
|---|---|
| `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` | `9047c8619836c14ca7ed015925095c0d98da73eee1ed25c5e4b13f63cc8a387d` |
| `2627-1/materials/lec-04/lecture-note.md` | `0fe241676026a5b227f705e4e28958e496f2841482673e8c3b4e3af38682ad5d` |
| `2627-1/index.html` | `088dbcc1c7e2f00288e20f63214fe804ab60ed69a94619306a0eb9088738b9fc` |
| `2627-1/lecture-slide.css` | `fb3bfe620eb6d17722da108b1917e824a69b31f0d5806de57c62394e9f2bd217` |
| `2627-1/planning/lec-04/outline.md` | `da0fdcec579ec3df79256b72a688c4e3e784b35385cc6f1a3b2d50a8baf64877` |
| `2627-1/planning/lec-04/analysis.md` | `a2a1683dab2a090d270e6d47b6eac694aba94a2e87a841b39044e7a2ac27cd68` |
| `2627-1/planning/lec-04/review-log.md` | `4190419ebe128bddc032d0309494558250d7cf8c9ab00e3705dd9f3d6fa8c0ae` |
| `2627-1/planning/lec-04/storyboard.md` | `6b9aad86d221ddd8e35927b19b8358921843c545f5a595db340a64b917850417` |
| `2627-1/img/lec-04/dp04-expectation-backup.svg` | `7dc0c92728324ed9afce8db62d28e2210ac31b5c8e481db65e08a291d5689fbd` |
| `2627-1/img/lec-04/dp04-update-order.svg` | `ba59d8a8895bf18a34fc2bb292263a12828afbfed33c3cb53b0a44c76e7b4aa3` |
| `2627-1/img/lec-04/dp04-one-step-choice.svg` | `8f3b36be2a5ccf8958568cb675d60baa496301bdf10244216563846f13f268cc` |
| `2627-1/img/lec-04/dp04-cartpole-bins.svg` | `0f87a28bb86e2317b1acfa85455c1cdd68d0c6d3682347fe7fdb242a93b62fc8` |
| `2627-1/img/lec-04/dp04-gpi.svg` | `343207c414848903d1ed70220f56c27173fded153b22a136440d444bc5750762` |
| `2627-1/img/lec-04/dp04-policy-iteration.svg` | `17f43bcd86db0cbc29cb5d464a290700fe52cc21656253dca4a208ea0687ef4f` |
| `2627-1/img/lec-04/dp04-five-cell.svg` | `60329df8d04718cf4ee92c3b5c2bbe93854beb4da93cb648e1d314fed623f12f` |
| `2627-1/img/lec-04/dp04-roadmap.svg` | `e921df255702aec40eba65ea4cf6e4b3412494aef012a1f6ae59e4a2dd056285` |
| `2627-1/img/lec-04/dp04-two-state.svg` | `ab048bef8a45d93ce3b9b68a1bdd528d7ba0ae87a4b8a96897d8caa37ac16488` |
| `2627-1/img/lec-04/dp04-stochastic-grid.svg` | `172ec346fa11cec0b21c703b0970fb8da940b5aa7aa03f5a8330b797821b8d6a` |

### Vai trò và cấu hình tác tử

| Tác tử | Vai trò | Cấu hình được chỉ định trong hồ sơ điều phối |
|---|---|---|
| lec04_review_student | Góc nhìn sinh viên, đọc hiểu và ảnh trình chiếu | gpt-6-astra; xhigh; fork_turns: none |
| lec04_review_rl | Chuyên gia Học tăng cường | gpt-6-astra; xhigh; fork_turns: none |
| lec04_review_math | Độ chính xác toán học và thuật toán | gpt-6-astra; xhigh; fork_turns: none |
| lec04_review_pedagogy | Phản biện học thuật và giảng dạy Học tăng cường–lập kế hoạch | gpt-6-astra; xhigh; fork_turns: none |
| lec04_review_flow | Kết nối và mạch viết | gpt-6-astra; xhigh; fork_turns: none |
| lec04_final_editor | Chỉnh sửa riêng sau năm báo cáo; một tác tử ghi tại một thời điểm | gpt-6-astra; xhigh; fork_turns: none |

Cấu hình chỉ định không được coi là bằng chứng độc lập về mô hình thực chạy hoặc tuyến xác thực. Tác tử chỉnh sửa không tạo tác tử con, không dùng OpenRouter, API/CLI mô hình hoặc đọc tệp bí mật. Hai báo cáo sư phạm và mạch viết hoàn tất trước thông điệp `WRITE_FINAL`; trước thông điệp đó tác tử chỉnh sửa chỉ đọc và chuẩn bị.

### Trạng thái các phát hiện trước bản cố định

| Mã | Mức độ | Trang | Vấn đề/bằng chứng | Quyết định và trạng thái |
|---|---|---|---|---|
| R01 / storyboard escape | nghiêm trọng | A03, A04, A05, B01, B02 | 15 biểu thức mất 16 dấu gạch chéo; KaTeX đọc thành tích ký tự, kiểm cú pháp vẫn qua | Đã khôi phục trực tiếp trước bản cố định; rà mẫu lệnh và ảnh bị ảnh hưởng/lân cận, tổng 14 ảnh của lượt kiểm lại theo hồ sơ điều phối. Không chạy lại generator. |
| R02 | trung bình | A03 | Chú thích Markov vượt mép dưới khi công thức còn hỏng | Đã hết tràn sau khôi phục công thức, trước bản cố định; không giảm cỡ chữ. |
| R03 | nghiêm trọng về ký hiệu hiển thị | C02, D02 | CSS tiêu đề viết hoa biến hành động/trạng thái | Đã đổi bốn tiêu đề thẻ sang nhãn tiếng Việt, ký hiệu ở thân thẻ; kiểm ảnh trước bản cố định. |
| R04 | trung bình | D01; dp04-policy-iteration.svg | Nhãn `vπᵢ` đặt π cùng dòng cơ sở | Lượt sửa cuối dùng `tspan` chỉ số dưới cho πᵢ, giữ các quan hệ và chiều mũi tên; cần kiểm ảnh D01 sau sửa. |
| R05 | nhẹ | G03 | Caption mô tả công việc bổ sung điều kiện nguồn | Gộp với SV-05/N01; giữ nguồn ngắn, bỏ siêu diễn ngôn, giữ các quy ước mô hình. |

Kiểm định storyboard trước triển khai đã đóng các mục metadata trong notes, chuẩn/phần dư trước giả mã, tải E06 và ứng dụng sau quy trình F03. Báo cáo đối chiếu bản triển khai phát hiện R01/R02 ở hash HTML `c024d32edd0bf9c1f665fe8e10bd5ce8a81bc7d4891aa27ce688e03ea0bf14bf`; hash này là lịch sử, không phải bản cố định mà năm vai rà. Các sửa sau năm báo cáo cần rà lại riêng, không kế thừa tự động kết quả ảnh cũ.

## Hồ sơ năm báo cáo độc lập

Các báo cáo dưới được lưu đầy đủ để giữ mức độ, trang, vấn đề, bằng chứng và đề xuất của từng vai. Chúng là hồ sơ lịch sử trên bản cố định, không phải mô tả hiện trạng sau sửa. Quyết định điều phối đối với từng phát hiện nằm sau năm báo cáo; sự khác nhau giữa nhận định của các vai được giữ nguyên.


### Báo cáo 1/5 — Góc nhìn sinh viên

### Rà soát độc lập — Góc nhìn sinh viên

#### Phạm vi và bản được rà

- Tác tử: `lec04_review_student`; vai trò chỉ đọc, độc lập với bốn vai rà soát còn lại. Không đọc báo cáo của các vai khác hoặc báo cáo root-review; không sửa tệp trong kho.
- Bản cố định: `/tmp/rl04-rebuild/frozen-review.json`.
- HTML: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`.
- SHA-256 HTML đã kiểm trước và cuối lượt: `9047c8619836c14ca7ed015925095c0d98da73eee1ed25c5e4b13f63cc8a387d`.
- Đã đọc toàn bộ 45 trang và 45 ghi chú diễn giả; đối chiếu bản đồ, ký hiệu, nội dung và thời lượng từng trang trong `outline.md`, cùng toàn bộ `storyboard.md`. Hai tệp đều có 45 mục theo đúng thứ tự HTML; tổng thời lượng từng trang là 120 phút. Đã kiểm hash của HTML, hai tệp quy trình và 10 SVG `dp04-*` so với bản cố định; không có sai khác.
- Đã kiểm nội dung nhãn, mô tả thay thế và cấu trúc của 10 SVG mới. Tham khảo mở đầu, các quy trình đánh giá/lặp giá trị, phần dư và tổng hợp của `materials/lec-04/lecture-note.md`; không coi bộ số riêng với $\gamma=0{,}5$ là lỗi so với bộ trang chiếu có $\gamma=0{,}9$.
- Đã đọc `AGENTS.md`, `$no-ai-slop/SKILL.md` và `eval.md`; áp dụng Detect. Đã đọc `$quill/SKILL.md` và Outline Workflow để đối chiếu thứ tự khái niệm, thuật ngữ và đầu vào–đầu ra; không tạo dự án sách.

#### Kết luận theo vai

Không phát hiện lỗi **chặn bàn giao** hoặc **nghiêm trọng** trong phạm vi góc nhìn sinh viên. Có hai đề xuất mức trung bình và ba đề xuất mức nhẹ. Mạch chính có đủ tiên quyết đối với sinh viên đã học MDP, xác suất, đại số tuyến tính và thuật toán; các phép tính cụ thể xuất hiện trước công thức tổng quát của đánh giá, cải thiện, lặp chính sách và lặp giá trị.

Ví dụ hai trạng thái giảm việc phải học lại dữ kiện qua các phần. Sự phân biệt giữa $q_{\pi_0}(s_1,b)=12{,}9$ và giá trị sau khi đổi chính sách là $30$ được giải thích rõ ở C02/C06. D06 kiểm tra được một lỗi suy luận thực tế về chính sách ổn định theo bảng gần đúng. Các câu kiểm tra có dữ kiện và lời giải trong notes; G04 thu hồi cả việc tính và căn cứ chứng nhận nghiệm. Bảy phần phân bổ 120 phút hợp lý ở mức dự kiến; 30 phút chữa bài phù hợp với việc không có code trong nguồn.

#### Nhận xét cần xem xét

##### SV-01 — Đổi qua lại giữa hai mô hình nhưng nhãn trên mặt trang chưa đủ rõ

- **Mức độ:** trung bình.
- **Trang chiếu:** L04-E06 → L04-E07 → L04-E08.
- **Vấn đề:** E07 quay lại ví dụ hai trạng thái ngay sau lưới năm ô rồi E08 trở lại lưới. Mặt trang E07 không gọi tên mô hình đang dùng. Sinh viên phải tự nhận ra việc đổi dữ kiện từ kích thước vector và tên hành động, trong khi đang học phân biệt phần dư với sai số.
- **Bằng chứng:** E06 hiển thị bảng năm cột trạng thái với $V_1=(-1,-1,-1,10,0)$. Thẻ bên phải E07 chỉ mang tên “Bảng $V_1=(1,3)$”, tiếp theo là “Chính sách tham lam là $(b,b)$” và “Phần dư $2{,}7$; sai số giá trị $27$”. E08 lại cho $V_2=(-1{,}9;-1{,}9;8;10;0)$. Notes E07 nói “Trong mô hình hai trạng thái”, nhưng tín hiệu đó chưa có trên mặt trang. Ảnh `L04-E07-1280.png` xác nhận đây là vấn đề nhãn ngữ cảnh, không phải mất chữ.
- **Đề xuất sửa:** Gọi rõ “Mô hình hai trạng thái” ở thẻ E07 và “Lưới năm ô” trong dòng dữ kiện E08. Có thể nhắc $v_*=(27,30)$ trong notes hoặc cùng thẻ nếu còn chỗ để phép so sai số tự truy nguyên được. Không cần đổi thứ tự trang hoặc đổi ví dụ.

##### SV-02 — Cầu nối từ cập nhật tại chỗ theo chính sách sang cập nhật tối ưu còn ngắn

- **Mức độ:** trung bình.
- **Trang chiếu:** L04-F02 → L04-F03.
- **Vấn đề:** Ví dụ tính tay lớn ở F02 dùng đánh giá chính sách cố định, trong khi quy trình F03 dùng toán tử tối ưu. Cơ chế lưu một bảng được giữ nguyên nhưng bài toán và toán tử đổi. Sinh viên lần theo ví dụ vào giả mã có thể tưởng kết quả $2{,}9$ vẫn là kết quả của bước F03.
- **Bằng chứng:** F02 ghi “Đánh giá $\pi_0=(a,a)$” và $V(s_1)\leftarrow2+0{,}9\cdot1=2{,}9$. F03 chuyển sang $V(s)\leftarrow(T_*V)(s)$ và kết luận $V\to v_*$. Trên cùng mô hình, từ bảng $(1,0)$, toán tử tối ưu ở $s_1$ cho $\max\{2{,}9;3\}=3$, khác $2{,}9$. Câu cuối F02 nhắc lịch ngược trên lưới nhưng chưa nói rõ việc đổi từ đánh giá sang điều khiển. Storyboard mô tả đầu vào F03 là “Ví dụ tại chỗ được mở rộng thành lịch cập nhật không cần lượt quét đầy đủ”, nên cần nêu thêm thành phần thay đổi.
- **Đề xuất sửa:** Thêm nhãn ngắn ở F03 xác định đây là lặp giá trị bất đồng bộ, hoặc câu nối rằng cùng cách dùng bảng hiện có được áp dụng cho $T_*$ thay $T_\pi$. Notes có thể đối chiếu một phép tính $\max\{2{,}9;3\}=3$ để tách rõ thay lịch cập nhật với thay toán tử. Giữ nguyên ví dụ F02 vì nó đối chiếu tại chỗ với đồng bộ tốt.

##### SV-03 — Phần dư xuất hiện đồng thời với nhiều chi tiết của thuật toán

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-B04–L04-B06, trọng tâm L04-B05.
- **Vấn đề:** B05 đưa chuẩn vô cùng, phần dư, kiểm ngưỡng, bảng trả về và ngân sách vào cùng trang trong 3 phút. Chữ đủ lớn và giả mã rõ, nhưng lần gặp đầu tiên của phần dư chưa có một phép tính số ngắn ngay cạnh định nghĩa. Sinh viên có thể thực hiện cập nhật mà chưa gắn được đại lượng này với bảng cụ thể.
- **Bằng chứng:** Trang mở bằng “Chuẩn vô cùng: $\|U-V\|_\infty=\max_s|U(s)-V(s)|$” rồi “Phần dư: $b_\pi(V)=\|T_\pi V-V\|_\infty$”, tiếp theo bốn bước thuật toán. B02 đã có sẵn $V_1=(1,2)$ và $V_2=(1{,}9;2{,}9)$; phép tính phần dư số đầu tiên được yêu cầu ở B08.
- **Đề xuất sửa:** Bổ sung vào notes B05 hoặc phần cuối B04 một phép đối chiếu từ dữ kiện đã có: $b_{\pi_0}(V_1)=\max\{|1{,}9-1|,|2{,}9-2|\}=0{,}9$. Nêu đây là độ lệch của chính $V_1$ so với một cập nhật Bellman của nó. Không nhồi thêm một khối chữ vào mặt trang B05.

##### SV-04 — Bài lưới nên nêu tường minh tập hành động và phép lặp cần thực hiện

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-E06, L04-E08, L04-G03.
- **Vấn đề:** Dữ kiện đầy đủ có trong notes và mô tả thay thế, nhưng mặt trang chưa ghi trực tiếp rằng mỗi ô chưa kết thúc có cả hành động trái và phải. Bài tập G03 cũng chỉ yêu cầu tính $V_1,V_2$ mà chưa gọi tên lặp giá trị đồng bộ. Trong toàn bài có cả đánh giá theo chính sách và lặp giá trị, nên một nhãn sẽ giúp tự học mà không cần suy từ ngữ cảnh.
- **Bằng chứng:** Hình E06 chỉ vẽ mũi tên phải, đã ghi đúng “Mũi tên: chính sách tối ưu”; bullet có “Trái ở $c_1$: ở lại” nhưng chưa có tập hành động. Notes giải thích “Các mũi tên ... không loại bỏ hành động trái khỏi mô hình”. G03 vẽ một nhánh minh họa với “Hành động chọn: phải”, còn yêu cầu là “Từ $V_0=0$, tính $V_1$, rồi tính $V_2(c_3)$”. Notes dùng cực đại của cả hai hành động.
- **Đề xuất sửa:** Nêu ngắn “Hành động: trái hoặc phải” tại E06; tại G03 xác định yêu cầu là một lượt lặp giá trị đồng bộ và giữ cùng tập hành động của lưới. Không cần vẽ thêm toàn bộ mũi tên trái vào hình chính sách.

##### SV-05 — Chú thích bài tập còn thông tin về quá trình biên soạn

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-G03.
- **Vấn đề:** Một phần chú thích không giúp giải bài mà mô tả quyết định của người soạn. Đây là mẫu siêu diễn ngôn về biên soạn trong chế độ Detect của `$no-ai-slop`, đồng thời không phù hợp yêu cầu chỉ đưa nội dung học thuật và yêu cầu học tập lên mặt trang.
- **Bằng chứng:** “Dữ kiện: bài tập tuần 4. Quy ước biên, thưởng theo chuyển thực tế và yêu cầu tính được bổ sung.” Ảnh `L04-G03-1280.png` cho thấy câu này hiển thị công khai dưới bài tập. Phần “Dữ kiện: bài tập tuần 4” có chức năng ghi nguồn; phần sau mô tả việc bổ sung của tác giả.
- **Đề xuất sửa:** Giữ nguồn bài tập, chuyển câu về quyết định bổ sung sang storyboard/review-log. Các quy ước toán học đang có ở bullet và notes vẫn cần được giữ nguyên.

#### Kiểm tra hình ảnh và khả năng đọc

Đã thực sự mở bằng `view_image`:

- Năm contact sheet `/tmp/rl04-rebuild/contact-1.png` đến `contact-5.png`, bao phủ toàn bộ 45 trang ở ảnh 1280 × 720.
- Ảnh riêng 1280 × 720: A03, B01, B05, C02, D02, D03, E04, E06, E07, F02, F03, F05, G02, G03; đường dẫn theo mẫu `/tmp/rl04-rebuild/screens/L04-<mã>-1280.png`.
- Ảnh riêng chiều rộng 390 px: A03, B05, C02, D02, D03, E04, E06, F03, G03; đường dẫn theo mẫu `/tmp/rl04-rebuild/screens/L04-<mã>-390.png`.

Ở ảnh 1280 × 720 đã mở riêng, chữ thân bài, công thức trung tâm và số trong bảng đọc được. Các trang giả mã B05/D03/E04/F03 không chồng chữ và không có dấu hiệu thu chữ quá nhỏ; nhận xét SV-03 là về số khái niệm đồng thời, không phải kích thước chữ. Hình C02 phân biệt hành động bằng nhãn, hướng mũi tên và giá trị, không chỉ bằng màu. Bảng E06 đủ đọc ở kích thước trình chiếu và có cả chỉ số lượt lẫn trạng thái. Chú thích nhỏ hơn thân bài vẫn đọc được trong các ảnh desktop đã mở, nhưng không thể suy từ ảnh rằng hàng cuối lớp trong mọi phòng đều đọc được.

Ở 390 px, bộ trang chiếu giữ khung 16:9 nên chữ thân bài và bảng nhỏ rõ rệt khi xem toàn khung; không xác nhận rằng đọc lâu ở tỷ lệ mặc định là thoải mái. Theo phạm vi đã giao, đây là giới hạn của chế độ trình chiếu cố định và cần phóng to hoặc xem ngang. Lượt này không thử thao tác phóng to trên thiết bị thật, nên không dùng khả năng zoom trong metadata như bằng chứng đã kiểm trải nghiệm.

#### Văn phong, tự học và giới hạn của lượt rà

Ngoài SV-05, không phát hiện trong toàn bộ tiêu đề, mặt trang và notes mẫu lời dẫn rỗng, khẩu hiệu, câu hỏi tu từ, lời điều phối giảng viên hoặc nhận định khoa trương cần ghi thành finding. Các nhãn định lý, định nghĩa, câu hỏi kiểm tra và phần kết luận có chức năng học tập nên được giữ. Không chấm điểm văn bản bằng bộ phát hiện AI và không suy đoán tác giả.

Ghi chú chuyên sâu khai báo ngay đầu tệp rằng ví dụ có bộ số riêng; đó là thông tin có ích cho sinh viên tự học. Quy trình đánh giá trong ghi chú trả $W$ và có chặn tương ứng, trong khi bộ trang chiếu trả $V$ cùng phần dư của $V$; ghi chú đã nêu riêng quy ước này. Không yêu cầu ép hai tài liệu thành bản sao.

Đây là kiểm tra đọc hiểu và khả năng đọc từ nội dung cùng ảnh cố định; không thay thế rà toán độc lập, đối chiếu toàn bộ PDF nguồn, đo tương phản tự động, kiểm trình duyệt trực tiếp, kiểm bàn phím, kiểm màn chiếu thật hoặc Codex Slides. Không đọc hay dựa vào báo cáo của vai khác. Báo cáo hình học do điều phối viên nêu không được dùng thay cho việc xem ảnh trong lượt này.


### Báo cáo 2/5 — Chuyên gia Học tăng cường

### Rà soát độc lập Bài 04 — Chuyên gia Học tăng cường

Tác tử: `lec04_review_rl`. Phạm vi: toàn bộ bản bài giảng mới; rà độ bao phủ, chiều sâu, các phân biệt trong Học tăng cường, trình tự kiến thức và thời lượng. Đây là báo cáo chỉ đọc; không sửa tệp trong kho và không đọc báo cáo của bốn vai rà soát khác.

#### Bản được rà và phạm vi kiểm chứng

- Đối chiếu danh sách cố định `/tmp/rl04-rebuild/frozen-review.json`: **18/18 tệp khớp SHA-256** tại thời điểm rà.
- HTML: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`; SHA-256 `9047c8619836c14ca7ed015925095c0d98da73eee1ed25c5e4b13f63cc8a387d`. Đã đọc **45/45 trang, 45/45 khối ghi chú**, đủ bảy mạch A–G.
- Đã đọc nội dung và nhãn của cả **10 SVG `dp04-*`**, toàn bộ `analysis.md`, `outline.md`, `storyboard.md` và ghi chú chuyên sâu `materials/lec-04/lecture-note.md` (683 dòng).
- Nguồn đối chiếu: bản trích đủ 38 trang của `lecture04-solving-MDP.pdf`; `hw04.txt`; các báo cáo nguồn, nghiên cứu và số được điều phối viên cung cấp. Đọc trực tiếp các đoạn liên quan trong bản sách cục bộ `book.txt`: Sutton–Barto §4.1, §4.2–4.4, §4.5–4.8, trang in 74–89. Văn bản trích sách mất một số ký tự toán; không lấy phần ký tự lỗi làm căn cứ sửa công thức.
- Tính lại bằng phân số hữu tỉ: ba chính sách trong chuỗi PI ở cả bộ số của deck và note; các lượt VI 0–4 và lượt 55; bảng lưới xác định 0–5 ở cả hai bộ số; hai hành động tại $c_3$ trong lưới nhiễu. Kết quả khớp học liệu.
- Đã đọc và áp dụng `no-ai-slop/SKILL.md` ở chế độ Detect. Áp dụng Quill vào quan hệ tiên quyết, tính liên tục và thuật ngữ; không tạo `quill.json` hay dự án sách.

#### Kết luận

**Không phát hiện lỗi chặn bàn giao hoặc nghiêm trọng trong phạm vi chuyên môn đã rà.** Có hai vấn đề trung bình và ba vấn đề nhẹ dưới đây. Các vấn đề đều sửa được tại chỗ; không cần đổi số mạch hoặc đưa chứng minh chuyên sâu lên mặt trang chiếu.

Tuyến đánh giá → cải thiện → lặp chính sách → lặp giá trị → bất đồng bộ/GPI/giới hạn phù hợp yêu cầu viết mới theo Chương 4. Việc giữ cùng MDP hai trạng thái qua bốn cơ chế làm rõ sự thay đổi của đối tượng được giữ cố định. Dữ kiện và lời giải được dùng nhất quán.

#### Các vấn đề

##### RL-01 — Quy ước trạng thái kết thúc chưa được khai báo trong HTML

- **Mức độ:** trung bình.
- **Trang chiếu:** L04-A03, B04, B07, D05, E03, E06.
- **Vấn đề:** HTML chưa xác định $\mathcal S$ có bao gồm trạng thái kết thúc hay không và chưa khai báo $\mathcal S^+$. Điều này làm miền của bảng giá trị, miền tổng theo $s'$ và số chính sách chưa thống nhất tường minh với Sutton–Barto, outline và note. Các ví dụ hiện tại vẫn cho kết quả đúng; đây là khoảng trống về miền/ký hiệu.
- **Bằng chứng:** A03, HTML dòng 34, chỉ ghi “Tập trạng thái $\mathcal S$”; B04, dòng 75, ghi $V:\mathcal S\to\mathbb R$; D05, dòng 190, đếm $\prod_{s\in\mathcal S}|\mathcal A(s)|$. E06 lại có $V(c_5)=0$ và trạng thái kết thúc không có hành động. Trong khi đó outline dòng 40–42 và note dòng 19–21 xác định $\mathcal S$ là các trạng thái chưa kết thúc, $s'$ chạy trên $\mathcal S^+$, bảng được mở rộng bằng 0. Quy ước này chưa có trong HTML, kể cả notes.
- **Đề xuất sửa:** Bổ sung tại notes A03 một đoạn ngắn đồng bộ với note: $\mathcal S$ gồm trạng thái chưa kết thúc, $\mathcal A(s)$ hữu hạn khác rỗng; nếu có kết thúc dùng $\mathcal S^+$ trong tổng theo $s'$, mở rộng mọi bảng bằng 0 tại đích. Nhắc ở B04 hoặc B07 rằng các bảng/ma trận có $|\mathcal S|$ thành phần chưa kết thúc. Không cần đưa cả bảng ký hiệu lên mặt trang.

##### RL-02 — Ví dụ theo chính sách ngẫu nhiên của kế hoạch chưa có trong HTML

- **Mức độ:** trung bình.
- **Trang chiếu:** L04-B01–B08; liên quan C03 và G03.
- **Vấn đề:** Toàn bộ phép tính trong mạch đánh giá chỉ dùng chính sách xác định và động lực xác định. Tổng theo $\pi(a\mid s)$ được phát biểu nhưng chưa được thực hiện bằng số. Lưới nhiễu G03 minh họa ngẫu nhiên của môi trường trong điều khiển, không thay thế việc minh họa trung bình theo chính sách. Đây cũng là phần cụ thể của kế hoạch đã không đi vào sản phẩm.
- **Bằng chứng:** Outline dòng 174 dự kiến rõ: “Ví dụ phụ cho chính sách ngẫu nhiên đều: từ bảng không, $V_1(s_0)=0.5(1)+0.5(0)=0.5$, $V_1(s_1)=0.5(2)+0.5(3)=2.5$.” Notes B03 chỉ nói “Kỳ vọng bao gồm ngẫu nhiên của chính sách và môi trường” rồi quay lại hai phương trình xác định. B08 tiếp tục kiểm tra $\pi_0=(a,a)$; G03 dùng phép cực đại trên hành động.
- **Đề xuất sửa:** Khôi phục ví dụ phụ đã duyệt trong notes B03 hoặc B04, ghi rõ chính sách mới có xác suất $1/2$ cho mỗi hành động và vẫn giữ nguyên mô hình, $\gamma=0{,}9$. Có thể thay một ý của câu kiểm tra B08 bằng việc giải thích hoặc tính trung bình này. Không cần thêm MDP hay trang mới; điều chỉnh vài chục giây trong mạch B nếu dùng trên lớp.

##### RL-03 — Cơ chế bootstrapping có nhưng chưa được nhận diện bằng thuật ngữ

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-B01–B04, G01/G05; ghi chú chuyên sâu phần 3 và 7.
- **Vấn đề:** Học liệu giải thích dùng giá trị tiếp nối, nhưng không gọi tên bootstrapping hoặc phân biệt đặc điểm này với yêu cầu có mô hình. Vì vậy cầu nối từ quy hoạch động sang các phương pháp học từ trải nghiệm còn thiếu một thuật ngữ có sẵn trong nguồn.
- **Bằng chứng:** B01 ghi “Một bảng giá trị hiện có ước lượng phần thưởng về sau”. Nguồn tr. 12 ghi “backup và bootstrapping”; Sutton–Barto §4.8, tr. 89, tách việc cập nhật từ ước lượng khác với việc cần mô hình chính xác. `bootstrap` không xuất hiện trong nội dung công khai của deck hoặc note; outline dòng 729 vẫn ánh xạ nội dung này sang A03/B01/F05.
- **Đề xuất sửa:** Thêm tên thuật ngữ vào đúng cơ chế đã có ở B04: cập nhật xây mục tiêu từ ước lượng giá trị của trạng thái kế tiếp là bootstrapping. Trong notes G01 hoặc G05, nêu rằng đây là một đặc điểm riêng với yêu cầu biết mô hình. Không cần dạy trước Monte Carlo hoặc học sai phân thời gian, cũng không thêm công thức của bài sau.

##### RL-04 — Mục tiêu lựa chọn cách tính chưa có tình huống đánh giá trực tiếp

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-A02, F01–F06, G02–G04.
- **Vấn đề:** A02 yêu cầu “Chọn cách tổ chức tính toán phù hợp”, nhưng các câu kiểm tra phần cuối chủ yếu phát hiện dữ kiện/điều kiện thiếu hoặc kiểm chứng một bảng đã cho. G02 mô tả ba cơ chế và cách kiểm đầu ra, chưa yêu cầu chọn một cách dựa trên chi phí hoặc nhu cầu tính toán.
- **Bằng chứng:** F06 hỏi về lịch bỏ $s_1$ và mô hình CartPole còn thiếu; G04 yêu cầu tính $Q_V$, phần dư và nhận diện giới hạn của bộ mô phỏng. G02 có tiêu đề “Lựa chọn phương pháp và điều kiện áp dụng”, nhưng bảng chỉ có “Tổ chức cập nhật” và “Kiểm tra đầu ra”.
- **Đề xuất sửa:** Thêm một tình huống ngắn vào câu kiểm tra sẵn có hoặc 30 phút chữa bài: một lượt quét toàn bảng quá tốn nhưng vẫn có mô hình đầy đủ; yêu cầu chọn lịch cập nhật và nêu điều kiện bao phủ cùng cách kiểm phần dư. Câu trả lời dựa trực tiếp F01–F03. Nếu không muốn thêm câu, thu hẹp mục tiêu A02 thành “So sánh các cách tổ chức tính toán”. Không gán một phương pháp luôn nhanh hơn.

##### RL-05 — Thuật ngữ còn đổi từ đồng nghĩa giữa deck và note

- **Mức độ:** nhẹ.
- **Trang chiếu:** L04-A01, F01; ghi chú chuyên sâu mở đầu, phần 1, 2 và 5.
- **Vấn đề:** Detect của no-ai-slop ghi nhận mẫu **Synonym cycling — đổi từ đồng nghĩa không cần thiết** ở các tên đối tượng chuyên môn. Điều này chưa làm sai công thức nhưng không khớp câu khẳng định “Ký hiệu và thuật ngữ thống nhất với bộ trang chiếu”.
- **Bằng chứng:** A01 dùng “Quá trình quyết định Markov”, còn note dòng 5, 13, 202 dùng “quy trình quyết định Markov”. Deck F01 dùng “mô hình đặc”; note dòng 441 dùng “mô hình dày”. Note dòng 44, 109 dùng “tất định”, còn cùng note và deck dùng “xác định” ở các đoạn khác.
- **Đề xuất sửa:** Chọn một thuật ngữ cho mỗi đối tượng theo bảng thuật ngữ của học phần rồi đồng bộ deck, note và planning; giữ phân biệt giữa chính sách xác định với động lực chuyển xác định. Đây là sửa thuật ngữ, không phải lý do đổi cấu trúc hoặc giản lược chứng minh.

#### Bao phủ chuyên môn và chiều sâu

| Cụm | Phạm vi đã rà | Kết quả |
|---|---|---|
| Mô hình và vấn đề | A01–A05 | Có mô hình chung chuyển–thưởng, Markov, quan sát đầy đủ trong notes, thưởng bị chặn và chiết khấu; dữ kiện hai trạng thái khớp nguồn. Bổ sung miền theo RL-01. |
| Đánh giá | B01–B08 | Đủ vấn đề, hai lượt tay, Bellman, toán tử, thuật toán, co, phần dư và kiểm tra. Trả đúng bảng đã đo phần dư. Thiếu ví dụ chính sách ngẫu nhiên theo RL-02. |
| Cải thiện | C01–C07 | Phân biệt chọn một hành động rồi theo chính sách cũ với đổi chính sách lâu dài; giá trị 12,9 không bị gọi nhầm là 30. Định lý và phác thảo đơn điệu/co có giả thiết. |
| Lặp chính sách | D01–D06 | Có đủ chuỗi $(a,a)\to(a,b)\to(b,b)$, đánh giá chính xác, giữ hòa, ngân sách và cặp đầu ra nhất quán. Phản ví dụ ổn định theo $V=0$ bác đúng kết luận tối ưu thiếu căn cứ. |
| Lặp giá trị | E01–E08 | Ví dụ trước toán tử; $Q_V$ khác $q_\pi$; cực đại ngoài kỳ vọng; kiểm phần dư đúng bảng; giá trị đích 0; bảng lưới và chứng nhận $V_5=V_4$ đúng. |
| Bất đồng bộ, GPI, giới hạn | F01–F06 | Phân biệt tại chỗ với lịch tổng quát; bảo đảm mọi trạng thái được cập nhật vô hạn lần có giới hạn “giá trị mới nhất”; GPI không bị coi là bảo đảm cho mọi xen kẽ. Chi phí và giới hạn gộp CartPole phù hợp. |
| Kết luận và luyện tập | G01–G05 | Thu hồi nghiệm và điều kiện, bài nhiễu đúng trọng số/thưởng thực tế, phân biệt mô hình đầy đủ với bộ mô phỏng sinh mẫu. Tài liệu đọc đúng chức năng. |
| Ghi chú chuyên sâu | Phần 1–7 | Bộ số riêng đã khai báo; $(4,7)\to(4,20)\to(9,20)$ và lưới thưởng 24 đúng. Chứng minh khả nghịch, cải thiện, co/Banach và tối ưu trên lớp chính sách có lịch sử được giữ; không cần chuyển lên mặt slide. |

Mô hình đầy đủ được phân biệt với mẫu ở B01 và G04. Dự đoán/điều khiển, $v_\pi/q_\pi$, giá trị thật/bảng ước lượng, vòng chính sách/lượt cập nhật/bước tương tác đều được phân biệt đúng. Không cần đưa phân loại theo chính sách/khác chính sách vào đây vì thuật toán đang dùng kỳ vọng trực tiếp từ mô hình, không có chính sách hành vi sinh tập mẫu cần hiệu chỉnh. Các nội dung mạng mục tiêu, bộ nhớ phát lại hoặc học sâu không thuộc phạm vi nguồn.

Quan hệ với nền tảng học máy được thể hiện ở sự khác nhau giữa dự đoán giá trị và tối ưu quyết định, cùng phân biệt dữ liệu mẫu với mô hình. Bài chưa mở một thuật toán học từ dữ liệu mới; điều đó phù hợp phạm vi. RL-03 làm rõ thêm cơ chế ước lượng nối sang các bài sau mà không tăng phạm vi thuật toán.

#### Thời lượng, văn phong và giới hạn của báo cáo

Phân bổ $10+22+20+18+22+16+12=120$ phút phù hợp 45 trang có ví dụ tính tay và kiểm tra theo cụm. Tổng 150 phút giữ 30 phút chữa bài; không có căn cứ tạo code demo từ nguồn. G03 chỉ dành ba phút cho lập kỳ vọng tại ô sát đích và dành lời giải toàn bài cho phần chữa bài, như outline ghi; không nên diễn giải ba phút là đủ chữa toàn bộ lưới. Đây là đánh giá kế hoạch, chưa phải dữ liệu đo từ một buổi dạy thử.

Detect không phát hiện lời dẫn rỗng, lời ca tụng, câu hỏi tu từ hoặc chỉ dẫn điều phối cần coi là lỗi nghiêm trọng trong HTML/notes đã đọc. Câu hỏi tính toán và phần tổng hợp có chức năng học tập nên được giữ. Vấn đề thuật ngữ được ghi riêng tại RL-05; không dùng điểm phát hiện AI hay suy đoán tác giả.

Đây là rà nội dung từ mã HTML, văn bản và ngữ nghĩa SVG. Chưa duyệt toàn bộ ảnh render ở 16:9 hoặc màn hình hẹp; không chứng nhận khả năng đọc, tràn trang, KaTeX hay Codex Slides. Năm hình cũ chỉ phục vụ ghi chú chuyên sâu nằm ngoài bộ 18 tệp cố định; báo cáo không nhận là đã kiểm lại hình học/render của chúng. Không đọc báo cáo của các reviewer khác hoặc `root-review` để duy trì tính độc lập.


### Báo cáo 3/5 — Độ chính xác toán học và thuật toán

### Rà độc lập độ chính xác toán học và thuật toán — Bài 04

Tác tử: `/root/lec04_review_math`. Vai trò: chỉ đọc, rà định nghĩa, giả thiết, ký hiệu, chứng minh, thuật toán, số liệu và nhãn hình. Ngày rà: 28-09-2026. Không chỉnh tệp sản phẩm, không đọc báo cáo của bốn reviewer khác hoặc báo cáo rà của điều phối viên, không tạo tác tử, không dùng OpenRouter/API hoặc tệp môi trường.

#### Phạm vi và bản đã rà

- Đọc toàn bộ 45 trang và 45 ghi chú của `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`; đọc toàn bộ `2627-1/materials/lec-04/lecture-note.md`.
- Đọc nhãn, mô tả và kiểm tra quan hệ mũi tên liên quan của 10 SVG `dp04-*.svg`. Đối chiếu bảng thuật ngữ, các mô tả toán học/thuật toán và ánh xạ liên quan trong `outline.md`, `storyboard.md`, `analysis.md`.
- Đối chiếu bản trích nguồn tại `/tmp/rl04-rebuild/source.txt`, các đoạn chương 4 trong `book.txt`, cùng hồ sơ `research.md`, `source-report.md`, `numeric-report.md`. Tự tính lại bằng `fractions.Fraction`; báo cáo số trước đó chỉ dùng để đối chiếu sau phép tính độc lập.
- Đã đọc `AGENTS.md` và `/home/tqlong/.codex/skills/no-ai-slop/SKILL.md`; áp dụng Detect cho cách diễn đạt các mệnh đề toán học. Không dùng điểm phát hiện AI hoặc suy đoán tác giả.
- SHA-256 HTML: `9047c8619836c14ca7ed015925095c0d98da73eee1ed25c5e4b13f63cc8a387d`.
- SHA-256 ghi chú: `0fe241676026a5b227f705e4e28958e496f2841482673e8c3b4e3af38682ad5d`.
- Kiểm tra đủ 18 mục trong `/tmp/rl04-rebuild/frozen-review.json` trước và sau lượt rà: không mục nào đổi hash.

Đọc bổ sung năm SVG được chính ghi chú nhúng: `two-state.svg`, `policy-evaluation.svg`, `gridworld.svg`, `convergence.svg`, `cartpole.svg`. Chúng không nằm trong danh sách đóng băng 18 tệp; chỉ xác nhận nhãn toán học tại thời điểm đọc, không coi là đã được kiểm chứng bất biến bởi manifest đó.

#### Kết luận

Không phát hiện lỗi **chặn bàn giao** hoặc **nghiêm trọng** về toán học/thuật toán. Công thức Bellman, chứng minh cải thiện, tính co, tồn tại chính sách tối ưu, phần dư, giả mã chính trên trang chiếu và toàn bộ kết quả số đã kiểm đều đúng dưới các giả thiết được trình bày.

Có **2 điểm trung bình** về tính tường minh/nhất quán giữa các học liệu và **1 điểm nhẹ** về cách phát biểu điều kiện đủ. Các điểm này không phủ nhận tính đúng của ví dụ, chứng minh hoặc từng biến thể thuật toán riêng.

#### Phát hiện

##### M01 — Miền trạng thái kế tiếp chưa được khai báo trong HTML

- **Mức độ:** trung bình.
- **Trang chiếu/vị trí:** L04-A03, HTML dòng 33–36; L04-B04 dòng 75–76; L04-B07 ghi chú dòng 99; liên quan L04-D05 dòng 190 và các bài lưới có kết thúc. Đối chiếu `outline.md` dòng 40–45 và `lecture-note.md` dòng 19–21, 202–214.
- **Vấn đề:** HTML chưa xác định rõ $\mathcal S$ chỉ gồm trạng thái chưa kết thúc và miền của tổng theo $s'$ là $\mathcal S^+$. Ghi chú bài giảng và bảng ký hiệu trong outline đã làm đúng điều này, nhưng quy ước chưa được đưa vào deck. Nếu người học dùng $s'\in\mathcal S$ theo miền của bảng $V:\mathcal S\to\mathbb R$ mà HTML đã viết, phần thưởng của chuyển vào đích có thể bị bỏ khỏi tổng. Nếu hiểu $\mathcal S$ gồm đích có tập hành động rỗng, tích đếm chính sách ở D05 lại không còn có nghĩa như dự định.
- **Bằng chứng:** A03 chỉ viết “Tập trạng thái $\mathcal S$ và tập hành động $\mathcal A(s)$ hữu hạn” và “$S_t\in\mathcal S$”; B04 định nghĩa $V:\mathcal S\to\mathbb R$ rồi dùng $\sum_{s',r}$ không chỉ miền. B07 dùng $n=|\mathcal S|$, ma trận $n\times n$ và tổng phần thưởng theo $s',r$ nhưng chưa nói hàng ma trận có tổng không vượt 1 khi loại đích. Ngược lại, ghi chú dòng 21 đã định nghĩa $\mathcal S^+$ và mở rộng $V$ bằng 0; dòng 208 tính thưởng trên $\mathcal S^+$, dòng 214 dùng tổng hàng $P_\pi\le1$.
- **Phân biệt mặt trang/ghi chú:** HTML đã giải thích đúng $V(s_{\mathrm{term}})=0$, vẫn tính thưởng khi đi vào đích, và không cực đại trên tập hành động rỗng tại B03/E03. Vì vậy đây là thiếu khai báo miền, không phải sai quy ước thưởng kết thúc trong lời giải.
- **Đề xuất sửa:** thêm ngắn vào ghi chú A03 quy ước $\mathcal S$ chưa kết thúc, $\mathcal A(s)$ hữu hạn khác rỗng, $\mathcal S^+$ có thêm đích và miền các tổng; tại B04 nhắc mở rộng $V(s_{\mathrm{term}})=0$. Ghi chú B07 có thể bổ sung $P_\pi$ chỉ chuyển giữa trạng thái chưa kết thúc, còn $r_\pi$ tính cả chuyển vào đích. Không cần thay công thức hoặc các bảng số.

##### M02 — Cùng ký hiệu ngân sách nhưng hai học liệu trả bảng ở các thời điểm khác nhau

- **Mức độ:** trung bình.
- **Trang chiếu/vị trí:** L04-B05, HTML dòng 82–85; L04-E04 dòng 228–232; `lecture-note.md` dòng 237–242 và 414–421.
- **Vấn đề:** Deck định nghĩa $K$ là số lần nhận bảng mới; ghi chú đánh giá trả $W$, còn ghi chú lặp giá trị tính $W$ nhưng có thể trả $V$ trước khi nhận nó. Những quy trình này đều có chặn đúng riêng, nhưng người đọc chưa được báo rõ rằng ghi chú đang trình bày biến thể có quy ước đếm và trả bảng khác deck. Cùng $K$ có thể cho số cập nhật đã nhận khác nhau.
- **Bằng chứng:** B05 ghi “tối đa $K$ lượt nhận bảng mới” và nếu đạt ngưỡng thì “trả $(V,b)$”; khi hết ngân sách tính lại phần dư của bảng cuối. Ghi chú dòng 240 ghi “nếu $b_\pi(V)\le\eta$, trả $W$” và dòng 242 nêu đúng chặn $\gamma b_\pi(V)/(1-\gamma)$. E04 nhận tối đa $K$ bảng rồi kiểm bảng cuối; ghi chú dòng 419 khi hết $K$ lượt lại trả “chính bảng $V$ đã kiểm”, chưa nhận $W$. Với $K=1$ và ngưỡng chưa đạt ở $V_0$, E04 trả $V_1$, còn quy trình ghi chú trả $V_0$ sau lần tính đầu.
- **Phân biệt sai toán với khác quy ước:** Không có chặn sai số sai ở dòng 242/597: chặn cho $W$ đã được chứng minh đúng. Deck cũng đo phần dư trên đúng bảng trả. Điểm cần sửa là sự khác nhau chưa được đặt tên và quy ước đếm lượt trong ghi chú chưa đủ tường minh khi đọc cùng deck.
- **Đề xuất sửa:** ưu tiên dùng chung quy ước ngân sách của deck trong các thủ tục chính. Có thể giữ nguyên chứng minh cho $W=T_\pi V$ như một biến thể trả bảng mới. Nếu giữ hai thủ tục khác nhau, thêm câu xác định rõ ở ghi chú: $K$ đếm phép áp dụng toán tử hay số lần nhận bảng, số lần cập nhật tối đa và bảng được trả khác thủ tục trên trang chiếu như thế nào. Không cần đổi bộ số $\gamma=0{,}5$.

##### M03 — Dùng “cần” ở điều kiện vốn chỉ đủ để bảo đảm sai số

- **Mức độ:** nhẹ.
- **Trang chiếu/vị trí:** `lecture-note.md` dòng 622, lời giải phần 6(b); cùng cách viết trong `outline.md` dòng 519.
- **Vấn đề:** Câu về ngưỡng có thể được đọc thành điều kiện cần của sai số thực, trong khi lập luận chỉ cho một điều kiện đủ qua chặn phần dư.
- **Bằng chứng:** “Muốn bảo đảm $e\le0{,}2$ cần $b_*(V)\le\cdots=0{,}1$, tức phải lặp thêm…” Trong chính ví dụ hai trạng thái của ghi chú, bảng $V=(9{,}15;19{,}85)$ có $e=0{,}15\le0{,}2$ nhưng $b_*(V)=0{,}225>0{,}1$; do đó không thể suy ngược từ sai số nhỏ sang ngưỡng phần dư này. Đoạn trước đã nhận xét đúng rằng sai số thực có thể nhỏ hơn chặn.
- **Đề xuất sửa:** dùng “Một điều kiện đủ để bảo đảm bằng chặn này là…”; nếu giữ yêu cầu tiếp tục lặp, ghi rõ mục đích là đạt chứng nhận theo chặn đang dùng. Không cần đưa phản ví dụ trên vào học liệu.

#### Những kiểm tra đã đạt

| Cụm | Kết quả kiểm độc lập |
|---|---|
| Mô hình và kỳ vọng | $p(s',r\mid s,a)$ là phân phối chung; công thức không tính thưởng hai lần. $R_{t+1}$ và $G_t$ nhất quán. Chính sách dừng, miền hành động và cách hiểu hành động đầu được ấn định đã có trong ghi chú. |
| $q_\pi$ và $Q_V$ | Phân biệt rõ giá trị theo chính sách với điểm nhìn trước từ bảng tùy ý. Quan hệ $Q_{v_\pi}=q_\pi$ được dùng đúng; bảng trung gian của VI không bị gọi là giá trị chính sách. |
| Đánh giá | Nghiệm chính xác $(10,11)$ và $(4,7)$; các lượt đồng bộ, tại chỗ và phần dư đều đúng. Dạng ma trận trong ghi chú xử lý đúng xác suất chuyển vào đích và tổng hàng không vượt 1. |
| Cải thiện và PI | Giá trị cũ được giữ cố định trong toàn bước cải thiện. Chứng minh đơn điệu, tăng nghiêm tại trạng thái đổi và lập luận hữu hạn có giữ hòa đều đúng. Phân biệt đánh giá chính xác với đánh giá gần đúng, và trả cặp chính sách–giá trị cùng chính sách. |
| Hai chuỗi PI | Deck: $(10,11)\to(10,30)\to(27,30)$; ghi chú: $(4,7)\to(4,20)\to(9,20)$. Đã giải cả bốn chính sách xác định của mỗi bộ số bằng khử Gauss hữu tỉ và đối chiếu các điểm hành động. |
| VI và phần dư | Deck: $V_1=(1,3)$, $V_2=(2{,}7;5{,}7)$, phần dư tại $V_1$ bằng $2{,}7$, sai số bằng $27$. $V_{55}\approx(26{,}9087024183;29{,}9087024183)$, phần dư $0{,}00912975817$, sai số $0{,}0912975817$. |
| Lưới xác định | Deck: các bảng $k=0\ldots5$, nghiệm $(4{,}58;6{,}2;8;10;0)$ và bốn điểm đi trái đều đúng. Ghi chú: các bảng $k=0\ldots5$, nghiệm $(1{,}25;4{,}5;11;24;0)$, phần dư của $V_3$ bằng 3 đều đúng. Hai lịch ngược tại chỗ đạt đúng nghiệm trong một lượt từ bảng 0 của từng ví dụ. |
| Lưới ngẫu nhiên | Xác suất mỗi hành động cộng bằng 1; thưởng gắn chuyển thực tế. $V_1=(-1;-1;-1;7{,}8;0)$; hai điểm tại $c_3$ ở lượt hai là $-1{,}108$ và $4{,}436$. Các nhãn SVG khớp ba kết quả tại $c_4$. |
| Chứng minh hội tụ | Bất đẳng thức giữa hai cực đại, tính co và chặn phần dư đúng. Ghi chú chứng minh điểm bất động chặn cả chính sách phụ thuộc lịch sử bằng kỳ vọng theo $H_t$, rồi xây chính sách Markov dừng đạt cận; không gán $T_\pi$ dừng cho một chính sách phụ thuộc lịch sử. |
| Bất đồng bộ và GPI | Điều kiện mỗi trạng thái chưa kết thúc được cập nhật vô hạn lần, bảng mới nhất và $\gamma<1$ được nêu. Phần dư cuối đo khi cố định toàn bảng. GPI không bị dùng như bảo đảm cho mọi lịch xen kẽ gần đúng. |
| Chi phí và CartPole | $O(n^2m)$, $O(nmd)$, $O(n^2)$ đánh giá xác định và $O(n^3)$ giải hệ đặc đều gắn với biểu diễn và thao tác thích hợp. Ghi chú tính thêm $O(nm)$ nếu lưu toàn bảng $Q_V$. $3\times3\times6\times6=324$ đúng; có phân biệt trạng thái gộp, tính Markov và mô hình còn thiếu. |
| Hình và nguồn | Không thấy nhãn thưởng, chiều chuyển, nhãn xác suất hoặc giá trị toán học sai trong các SVG đã đọc. Các mục đánh giá/cải thiện/PI/VI/bất đồng bộ/GPI đối chiếu được với Sutton–Barto chương 4; giữ hòa phù hợp vấn đề của Bài tập 4.4. |

#### Detect và giới hạn

Trong phạm vi các mệnh đề toán học và giải thích thuật toán, không phát hiện lời ca ngợi, khẳng định hội tụ/tối ưu thiếu điều kiện, suy đoán nguồn hoặc lời dẫn rỗng làm thay đổi nghĩa toán học. M03 là vấn đề độ chính xác của quan hệ điều kiện đủ, không phải bằng chứng về nguồn gốc văn bản.

Lượt rà này không thay kiểm tra trình duyệt, tràn trang, kích thước chữ, khả năng đọc công thức sau KaTeX hoặc rà sư phạm toàn tuyến. Không tuyên bố đã rà bằng Codex Slides. Các SVG được kiểm nhãn và cấu trúc quan hệ, chưa được duyệt trực quan ở mọi kích thước màn hình bởi vai này. Đã đọc toàn văn deck/note; không coi việc đối chiếu phần toán học của outline/storyboard là một lượt rà đầy đủ mạch viết của các hồ sơ đó.


### Báo cáo 4/5 — Phản biện học thuật và giảng dạy

### Rà độc lập: học thuật, giảng dạy và văn phong Bài 04

Vai: phản biện học thuật và giảng dạy Học tăng cường–lập kế hoạch, kết hợp `$no-ai-slop` Detect. Tác tử: `lec04_review_pedagogy`. Ngày rà: 2026-09-28.

#### Bản rà và phạm vi

- Bản cố định: `/tmp/rl04-rebuild/frozen-review.json`, 18 SHA-256. Kiểm đầu lượt khớp **18/18**. Chỉ băm byte của `review-log.md`, không đọc nội dung tệp này.
- Đã đọc toàn bộ **45 trang và 45 khối ghi chú diễn giả** trong `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`, từ L04-A01 đến L04-G05; toàn bộ `2627-1/materials/lec-04/lecture-note.md`; nhãn, mô tả và nội dung văn bản của **10 SVG `dp04-*`**. Đối chiếu bản đồ khái niệm, danh mục hình thức hóa, chu trình và quyết định trong `analysis.md`, `outline.md`, `storyboard.md`.
- Đọc `AGENTS.md`, `no-ai-slop/SKILL.md`, `no-ai-slop/eval.md`, `quill/SKILL.md` và phần quy trình dàn ý/khái niệm liên quan. Áp dụng Quill để theo dõi tiên quyết, khái niệm được truyền và điểm khép lại; không khởi tạo dự án sách.
- Không đọc báo cáo của vai khác, `review-log.md` hoặc `root-review`. Không sửa sản phẩm. Báo cáo này không thay thế kiểm định bố cục trong trình duyệt.

#### Kết luận

**Không phát hiện lỗi chặn bàn giao hoặc nghiêm trọng trong phạm vi vai này.** Tuyến chính đi từ mô hình đã biết đến đánh giá, cải thiện, lặp chính sách, lặp giá trị, lịch cập nhật và kiểm chứng nghiệm. Các thuật toán chủ đạo có vấn đề, trực giác và bước tính tay trước quy trình. Những điểm còn lại là **3 mục trung bình, 3 mục nhẹ**, có thể sửa cục bộ mà không đổi sườn 45 trang.

Các phương trình được kiểm tra không có lỗi toán học đủ căn cứ để kết luận sai. Tuy nhiên, việc công thức đúng riêng lẻ không giải quyết ba vấn đề sư phạm dưới đây: hai học liệu dùng quy ước ngân sách khác nhau; bước chuyển từ đánh giá tại chỗ sang điều khiển bất đồng bộ còn ngầm; phần dư được hình thức hóa trước ví dụ định lượng của chính đại lượng đó.

#### Bảng phát hiện

Trong bảng, `HTML` là tệp trang chiếu, `note` là `materials/lec-04/lecture-note.md`; số dòng xác định vị trí trong bản cố định.

| Mã | Mức độ | Trang chiếu hoặc học liệu | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|---|
| P01 | trung bình | L04-E04; note §5, dòng 414–421; liên quan L04-B05 và note §3, dòng 237–242 | Cùng ký hiệu ngân sách $K$ nhưng số lần nhận bảng và bảng trả khác nhau giữa slide và ghi chú. Hai quy trình có thể đều đúng; người học hiện phải tự phát hiện rằng chúng là hai biến thể. Đây là khác biệt có thể kiểm chứng khi thực hiện thuật toán. | E04: “tối đa $K$ lượt nhận bảng mới”; notes: “Nếu đã nhận đủ $K$ bảng mới, tính lại phần dư trên bảng cuối trước khi trả.” Note §5: “Một lượt gồm các bước sau” rồi “Nếu hết $K$ lượt: trả chính bảng $V$ đã kiểm”. Với $K=1$, ngưỡng chưa đạt và cùng bảng khởi tạo, note trả $V_0$ sau lần tính kiểm đầu; slide nhận $V_1$ rồi đo phần dư của $V_1$. Tương tự, B05 trả $V$ khi đạt ngưỡng, còn note §3 trả $W$ và sử dụng chặn có thêm hệ số $\gamma$. Note dòng 5 lại nói “Ký hiệu và thuật ngữ thống nhất với bộ trang chiếu.” | Ưu tiên thống nhất cách đếm $K$ và bảng trả với slide. Nếu giữ biến thể, nêu rõ ngay trước quy trình note rằng $K$ đếm phép tính kiểm thay vì số lần nhận bảng; phân biệt tên ngân sách và chỉ rõ biến thể trả $W$ của đánh giá. Giữ chặn tương ứng với đúng bảng; không chỉ thay tên $V/W$. |
| P02 | trung bình | L04-F02 → L04-F03; HTML dòng 270–285 | Cầu nối từ bài toán dự đoán sang điều khiển bị để ngầm. Bước tính tay được triển khai tại F02 dùng chính sách cố định, còn quy trình ở F03 dùng cực đại. Công thức F03 đúng, nhưng không phải phép tổng quát hóa trực tiếp của phép tính hai trạng thái vừa làm. | F02: “Đánh giá $\pi_0=(a,a)$ từ bảng $0$” và $V(s_1)\leftarrow2+0{,}9\cdot1=2{,}9$. F03: “Nhận $V(s)\leftarrow(T_*V)(s)$”. Câu về lưới ở cuối F02 chỉ nêu kết quả truyền trong một lượt; notes F02 chỉ cho bảng cuối $(4.58,6.2,8,10,0)$, chưa viết bước cực đại tại chỗ. | Gọi rõ ví dụ lưới ở F02 là **lặp giá trị tại chỗ**, rồi thêm một bước tay ngắn từ dữ kiện có sẵn, chẳng hạn cập nhật $c_4$ thành $10$ rồi $c_3$ thành $\max\{-1,8\}=8$. Nêu rằng lịch cập nhật là thành phần thay đổi, còn F03 chọn toán tử tối ưu để giải điều khiển. Không cần thêm trang hoặc mô hình mới. |
| P03 | trung bình | L04-B04 → L04-B06; kiểm tra L04-B08 | Phần dư và chặn sai số có công thức đúng nhưng thiếu ví dụ định lượng trước lần hình thức hóa đầu. B02 chuẩn bị hai bảng, song chưa chuyển chênh lệch giữa chúng thành đại lượng kiểm tra dừng. B05 đưa đồng thời chuẩn vô cùng, phần dư, ngưỡng và quy trình; phép tính phần dư cụ thể đầu tiên nằm trong câu kiểm tra B08. | B05: “Chuẩn vô cùng: $\|U-V\|_\infty=\max_s|U(s)-V(s)|$. Phần dư: $b_\pi(V)=\|T_\pi V-V\|_\infty$.” B06 nêu ngay chặn $b_\pi(V)/(1-\gamma)$. B02 chỉ có $V_1=(1,2)$, $V_2=(1{,}9;2{,}9)$; B08 mới yêu cầu “Tính $b_{\pi_0}(V_2)$ và chặn sai số của $V_2$.” | Dùng chính hai bảng B02 để dẫn vào B05: sau một phép cập nhật, độ lệch lớn nhất của $V_1$ là $0{,}9$; đây là độ không khớp với phương trình Bellman của bảng đang xét. Sau đó mới đặt tên chuẩn/phần dư. Nêu nhu cầu chuyển độ không khớp đo được thành sai số so với nghiệm chưa biết trước chặn B06. Có thể thay một câu hiện có; không cần đổi thứ tự toàn mạch. |
| N01 | nhẹ | L04-G03, caption HTML dòng 320; L04-E06, notes dòng 247 | **Interpretive metadiscourse / authorial metacommentary:** còn thông tin về công việc biên soạn trên sản phẩm học tập. Đây không phải chỉ dẫn điều hành lớp, nhưng không giải thích thêm mô hình cho người học. | G03: “Quy ước biên, thưởng theo chuyển thực tế và yêu cầu tính được bổ sung.” E06: “Quy ước đi trái ở $c_1$ giữ nguyên trạng thái hoàn thiện điều kiện biên chưa nêu trong nguồn.” | Giữ nguồn dẫn và quy ước toán học; đưa lời giải thích rằng người soạn đã bổ sung điều kiện vào hồ sơ quy trình. Trong notes chỉ cần giải thích tác dụng của điều kiện biên đối với chuyển tiếp. |
| N02 | nhẹ | L04-A01; note dòng 5, 13, 202, 305; các tệp kế hoạch | **Synonym cycling:** tên tiếng Việt của cùng khái niệm MDP chưa thống nhất giữa slide và học liệu. | A01: “Quá trình quyết định Markov (MDP)”; note: “quy trình quyết định Markov (MDP)”; outline và storyboard cũng dùng “quy trình”. | Chọn một tên đầy đủ theo bảng thuật ngữ học phần và dùng nhất quán. Không thay MDP hoặc ý nghĩa mô hình. |
| N03 | nhẹ | note §3, dòng 235 | **Throat-clearing opener / lời dẫn rỗng:** câu chỉ thông báo rằng danh sách sau sẽ xuất hiện, ngay dưới tiêu đề đã nêu quy trình. | “Quy trình đầy đủ gồm các thành phần sau.” | Bỏ câu; giữ nguyên danh sách đầu vào, khởi tạo, cập nhật và dừng. |

#### Kiểm tra toàn tuyến học thuật

| Phạm vi đã rà | Tiên quyết và bước chuẩn bị | Hình thức, thuật toán và kiểm tra | Kết luận của vai rà |
|---|---|---|---|
| A01–A05, 5 trang | Mô hình đã biết, mục tiêu điều khiển, trạng thái/hành động/thưởng; mô hình hai trạng thái và chính sách ban đầu; tổng thưởng là tiên quyết đã nhắc | A05 tính ba phần thưởng và phân biệt bảng thưởng với mô hình chuyển | Đầu vào đủ cho B. Không yêu cầu người học suy ra tối ưu từ phần thưởng tức thời. |
| B01–B08, 8 trang | B01 thiết lập tổng thưởng vô hạn và giá trị tiếp nối; B02 tính hai lượt trước $v_\pi,T_\pi$ | B03–B05 định nghĩa và quy trình; B06 nêu giả thiết co; B07 giải hệ; B08 kiểm cập nhật và phần dư | Đánh giá chính sách đặt đúng chỗ. Cần cầu nối riêng của phần dư theo P03; không cần đổi thuật toán. |
| C01–C07, 7 trang | Giá trị chính xác $(10,11)$ từ B; C01 phân biệt hành động đầu với chính sách tiếp nối; C02 tính $11$ và $12{,}9$ | C03 định nghĩa $q_\pi$; C04 quy tắc/định lý; C05 dùng đơn điệu và tính co đã có; C06 đánh giá lại; C07 kiểm lần chọn tiếp | Không nhầm $12{,}9$ với giá trị $30$ của chính sách mới. Chứng minh không dùng kết quả tối ưu chưa được thiết lập. |
| D01–D06, 6 trang | Chu kỳ đánh giá–cải thiện và chuỗi đủ ba chính sách xuất hiện trước giả mã | D03 có đầu vào, cặp đầu ra, giữ hòa, ngân sách; D04 chứng nhận ổn định; D05 hữu hạn có điều kiện; D06 phản ví dụ đánh giá gần đúng | Bellman tối ưu tại D04 xuất hiện để giải thích một chính sách đã ổn định, vì vậy có nhu cầu và ví dụ trước đó. Định lý được phát biểu ở đây, tính co tối ưu được chứng minh ở E05; notes đã chỉ rõ phần chứng minh sau, không giả làm chứng minh hoàn tất. |
| E01–E08, 8 trang | Giới hạn chi phí đánh giá đầy đủ; E02 thực hiện hai lượt cực đại trước $Q_V,T_*$ | E03 phân biệt $Q_V,q_\pi$; E04 quy trình; E05 co; E06 lưới; E07 phần dư; E08 terminal và bảng cũ | Cực đại đặt ngoài kỳ vọng. Quy ước giá trị terminal bằng 0 và thưởng khi vào đích nhất quán. Slide không dùng chính sách sớm ổn định làm bằng chứng bảng giá trị đã hội tụ. |
| F01–F06, 6 trang | Chi phí quét toàn mô hình, ví dụ tại chỗ, kết quả lưới ngược thứ tự | F03 quy trình từng trạng thái và điều kiện bao phủ; F04 GPI; F05 CartPole; F06 kiểm lịch/mô hình | Điều kiện dùng giá trị mới nhất và cập nhật mọi trạng thái vô hạn lần được nêu. GPI là khái niệm tổng hợp, không được dùng để bảo đảm mọi cách xen kẽ. Cần làm rõ đổi toán tử theo P02. |
| G01–G05, 5 trang | Trở lại đúng MDP mở đầu; so sánh các quy trình theo giả thiết; dùng lưới ngẫu nhiên có dữ kiện | G03 bài tập kỳ vọng; G04 kiểm bốn điểm nhìn trước, phần dư và mô hình; G05 đọc/bài tập | Kết luận thu hồi được bài toán mở đầu. Không đưa thuật toán trọng tâm mới. Ví dụ không chiết khấu được giữ ở đọc thêm với giới hạn giả thiết. |

Đếm độc lập xác nhận 45 mã duy nhất, 45 notes và 45 thời lượng trong outline khớp thứ tự HTML; tổng là **120 phút**. Khoảng 30 phút chữa bài được giữ ngoài tổng đó. Không thấy lý do học thuật phải thêm code demo.

Các phép tính đối chiếu trực tiếp gồm ba nghiệm đánh giá $(10,11)$, $(10,30)$, $(27,30)$; các lượt đầu lặp giá trị $(1,3)$, $(2{,}7;5{,}7)$, $(5{,}13;8{,}13)$; phần dư của $V_{55}$ khoảng $0{,}009129758$; và giá trị lưới nhiễu $V_2(c_3)=4{,}436$. Những kết quả này khớp nội dung đang rà. Đây là kiểm tra hỗ trợ lập luận sư phạm, không thay báo cáo toán độc lập.

#### Bao phủ ghi chú chuyên sâu và Detect

Ghi chú chuyên sâu đã được đọc đủ bảy phần, gồm các bài tập, gợi ý, lời giải và tài liệu tham khảo. Bộ số $\gamma=0{,}5$ khác bộ slide được khai báo rõ, nên không coi đó là sai số hoặc đổi nguồn ngầm. Phần 1 cho hai quỹ đạo và phép nhìn trước; phần 2 dùng kết quả ấy để giới thiệu $Q_V$ và mục tiêu tối ưu; phần 3 đánh giá; phần 4 cải thiện/lặp chính sách; phần 5 dùng bước tính lưới trước quy tắc lặp; phần 6 có ví dụ hai bảng trước chứng minh co và sau đó chứng minh điểm bất động là giá trị tối ưu; phần 7 thu hồi mô hình mở đầu. Chứng minh cải thiện trong note dùng đơn điệu và phần đuôi chiết khấu, nên không lệ thuộc vòng vào định lý Banach đặt sau. Điểm cần thống nhất với slide là P01.

Phạm vi Detect gồm tiêu đề, nội dung mặt trang, nhãn/mô tả của 10 SVG mới, 45 notes và toàn bộ ghi chú chuyên sâu. Các mẫu có bằng chứng được ghi tại N01–N03; không phát hiện khẩu hiệu, lời ca tụng, kết luận kịch tính hoặc lời hướng dẫn giảng viên kiểu “nhấn mạnh với sinh viên”. Các nhãn “Câu hỏi:”, câu lệnh tính/chứng minh và bước giả mã được giữ vì có chức năng học tập. Những câu phân biệt $V$ với $v_\pi$, thưởng terminal với giá trị terminal, chính sách với mô hình, hoặc chứng nhận chính xác với dừng gần đúng không bị coi là “binary contrasts” cần xóa: chúng bảo vệ phân biệt toán học của bài.

Tự đối chiếu yêu cầu Detect trong `eval.md`: mỗi mẫu phát hiện có tên, trích dẫn và đề xuất ngắn; không viết lại sản phẩm, không cho điểm phát hiện AI, không suy đoán tác giả. Không loại định nghĩa, giả thiết, kết quả hoặc phần tổng hợp chỉ vì cấu trúc của chúng lặp lại.

#### Tình trạng bàn giao của vai rà

Đề nghị điều phối viên quyết định xử lý P01–P03 và biên tập N01–N03. Các đề xuất dùng dữ kiện hiện có, không yêu cầu mở rộng sườn nguồn. Nếu sửa quy ước bảng trả/ngân sách, cần kiểm lại chặn sai số tương ứng; nếu sửa F02–F03 hoặc B04–B06, rà lại cụm và hai trang lân cận theo quy trình. Báo cáo này không tự chứng nhận đã hoàn tất các vai khác hoặc kiểm tra trực quan cuối.

Kiểm SHA-256 cuối lượt: **18/18 tệp khớp bản cố định**, không tệp sản phẩm nào thay đổi trong lượt rà. Chỉ tạo báo cáo `/tmp/rl04-rebuild/review-pedagogy.md`.


### Báo cáo 5/5 — Kết nối và mạch viết

### Rà độc lập 5/5 — Kết nối và mạch viết Bài 04

#### Phạm vi và phương pháp

- Tác tử: `lec04_review_flow`; vai chỉ đọc, không sửa học liệu.
- Bản rà: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`, đủ 45 trang từ L04-A01 đến L04-G05, cả nội dung hiển thị và ghi chú diễn giả. Đối chiếu `planning/lec-04/analysis.md`, `outline.md`, `storyboard.md` và quan hệ khái niệm với `materials/lec-04/lecture-note.md`.
- Đã đọc AGENTS.md, Quill SKILL.md và hai phần Outline/Threads của workflows.md; áp dụng vào chức năng phần, tuyến khái niệm, thuật ngữ và đầu vào–đầu ra. Không khởi tạo dự án sách hoặc `quill.json`.
- Đã đọc no-ai-slop SKILL.md; dùng chế độ Detect. Nhận xét dựa trên câu chữ cụ thể, không dùng điểm phát hiện AI hoặc suy đoán tác giả.
- Không đọc nội dung review-log, root-review hoặc báo cáo của các vai rà khác; không gọi mô hình ngoài, không tạo tác tử con, không đọc bí mật. Không chứng minh lại toàn bộ ghi chú, chạy trình duyệt hoặc rà bố cục thay vai sinh viên.
- SHA-256 đầu lượt: 18/18 tệp khớp `/tmp/rl04-rebuild/frozen-review.json`.

#### Kết luận

Tuyến chính xác định được và tiến triển: **mô hình đã biết → đánh giá → cải thiện → lặp chính sách → lặp giá trị → tổ chức cập nhật và giới hạn mô hình → kiểm chứng nghiệm**. Bảy mạch có chức năng khác nhau; mở đầu thiết lập bài toán, kết luận thu hồi nghiệm và các điều kiện chứng nhận. Không có phát hiện `chặn bàn giao` hoặc `nghiêm trọng` trong phạm vi mạch viết.

Có **2 phát hiện trung bình và 2 phát hiện nhẹ**. Hai điểm trung bình là tín hiệu đổi ví dụ tại E06–E07 và tín hiệu đổi toán tử tại F02–F03. Có thể sửa cục bộ, không cần thêm hoặc đổi thứ tự trang. Số trang theo mạch là 5, 8, 7, 6, 8, 6, 5; có 45 mã duy nhất; 45 mục thời lượng trong storyboard cộng đúng 120 phút.

#### Bản đồ A–G và ranh giới

| Mạch | Chức năng riêng | Đầu vào | Đầu ra cho mạch sau | Kết luận |
|---|---|---|---|---|
| A — mở đầu | Xác định bài toán điều khiển và dữ kiện dùng xuyên suốt | MDP, kỳ vọng, tổng chiết khấu | Bốn chuyển tiếp, $\pi_0=(a,a)$, $\gamma=0{,}9$; tổng hữu hạn chưa tính hết tương lai | Đủ: A03 nêu mục tiêu tối ưu; A04–A05 tạo nhu cầu đánh giá |
| B — đánh giá | Tính giá trị khi chính sách giữ cố định | Mô hình và chính sách từ A | $v_{\pi_0}=(10,11)$; phân biệt bảng lặp, nghiệm và phần dư | Đủ: giá trị này được dùng trực tiếp ở C01–C03 |
| C — cải thiện | Nối so sánh một hành động với thay đổi chính sách lâu dài | Giá trị chính xác từ B | $\pi_1=(a,b)$, $v_{\pi_1}=(10,30)$; việc đổi tiếp tại $s_0$ | Đủ: C06–C07 tạo nhu cầu lặp lại đánh giá và cải thiện |
| D — lặp chính sách | Ghép hai thao tác thành thuật toán điều khiển có điều kiện dừng | Đánh giá, cải thiện, co theo chính sách | Chuỗi chính sách, cặp tối ưu $(b,b),(27,30)$; giới hạn đánh giá gần đúng | Đủ: E01 nhận trực tiếp chi phí hoàn tất đánh giá |
| E — lặp giá trị | Gộp chọn hành động và cập nhật từ bảng bất kỳ | Cơ chế nhìn trước và giới hạn lặp chính sách | Toán tử tối ưu, phần dư, chính sách trích và lưới lan truyền | Đủ về tuyến; tín hiệu đổi mô hình ở E07 còn thiếu, xem F-01 |
| F — thực hành | Thay lịch tính, nhận diện điều kiện bao phủ và giới hạn biểu diễn | Các phép cập nhật đã học | Phân biệt đồng bộ/tại chỗ/bất đồng bộ; GPI; yêu cầu mô hình hữu hạn phù hợp | Đủ về chức năng; cần làm rõ đổi toán tử và nối tới CartPole, xem F-02/F-03 |
| G — kết luận và vận dụng | Thu hồi bài toán, đối chiếu cách kiểm chứng, vận dụng kỳ vọng | Nghiệm và các điều kiện từ B–F | Chứng nhận Bellman, bài tập lưới nhiễu, tài liệu tự học | Đủ: không mở thuật toán trọng tâm mới |

| Ranh giới | Bằng chứng đầu ra → đầu vào | Đủ/thiếu và tác động |
|---|---|---|
| A→B | A05 phân biệt tổng ba bước với tổng vô hạn; B01 mở bằng “tổng thưởng gồm vô hạn hạng” và phần tiếp nối | **Đủ.** Nhu cầu đánh giá có căn cứ từ chính quỹ đạo vừa tính |
| B→C | B07 cho $(10,11)$ và nêu dùng làm giá trị tiếp nối; C01 ghi lại đúng bảng này | **Đủ.** B08 kiểm cơ chế trước khi chuyển từ dự đoán sang điều khiển |
| C→D | C06 đánh giá chính sách mới; C07 tìm lựa chọn tiếp tại $s_0$; D01 nêu chính sách thay đổi thì giá trị tiếp nối thay đổi | **Đủ.** Chu trình lặp là nhu cầu phát sinh từ kết quả đã có |
| D→E | D03 yêu cầu đánh giá chính xác; D05–D06 giới hạn của dừng gần đúng; E01 nêu chi phí hoàn tất đánh giá rồi xây cập nhật cực đại | **Đủ.** E không dùng phản ví dụ D06 để suy ra hội tụ; E05 cung cấp bảo đảm riêng |
| E→F | E06–E08 cho phép quét đồng bộ trên lưới; F01 đếm chi phí một lượt và nêu khả năng phân bổ theo trạng thái | **Đủ.** F02 dùng lại lưới để giải thích thứ tự; thiếu tín hiệu bên trong F, không đứt ranh giới E→F |
| F→G | F06 kiểm lịch và mô hình; G01 thu hồi kết quả lập kế hoạch, G02 đặt lại các điều kiện cho từng phương pháp | **Đủ.** Giới hạn thực hành được giữ khi kết luận tối ưu |
| Mở bài→kết bài | A03 yêu cầu tối đa tổng thưởng tại mọi trạng thái; G01 trả $(b,b),(27,30)$; G04 yêu cầu kiểm $T_*V=V$ và giả thiết | **Đủ.** Kết luận trả lời bài toán mở đầu và đo khả năng kiểm chứng, không chỉ lặp mục lục |

#### Bảng phát hiện

| Mức độ | Trang chiếu/phạm vi | Vấn đề | Bằng chứng | Đề xuất sửa |
|---|---|---|---|---|
| Trung bình — F-01 | L04-E06→E07→E08; storyboard E06–E07 | Đổi từ lưới năm ô sang mô hình hai trạng thái nhưng thẻ ví dụ của E07 chỉ ghi $V_1$, làm mất tín hiệu về miền của bảng. Storyboard còn gọi đầu ra E06 là “bảng gần tối ưu” dù ghi chú E06 đã xác nhận điểm bất động. | HTML dòng 245–247 dùng $c_1,\ldots,c_5$, xác nhận $T_*V_4=V_4$ trong notes. Dòng 252 ghi “Bảng $V_1=(1,3)$” mà không nhắc mô hình; E08 quay lại bảng năm ô. Storyboard dòng 357/364: “Bảng gần tối ưu cần được kiểm chứng…”. **Vai trò:** E06 áp dụng lặp giá trị; E07 định lượng sai số. **Vào:** lưới đã đạt điểm bất động. **Ra:** bảng hai trạng thái còn sai số dù chính sách đã tối ưu. Quan hệ so sánh hai tình huống chưa hiện rõ. | Ghi rõ “Mô hình hai trạng thái: $V_1=(1,3)$” trên E07. Sửa câu nối storyboard để phân biệt lưới đạt điểm bất động với bảng xấp xỉ trong mô hình tiếp diễn. Có thể thêm một câu học thuật ngắn trong notes E07 nêu lại phép so sánh này; không cần đổi số hoặc thứ tự. **Ảnh hưởng lân cận:** giữ ví dụ lưới ở E06/E08, giữ nhu cầu phần dư từ E05; rà lại E05–E08 và F01. |
| Trung bình — F-02 | L04-F02→F03; storyboard đoạn sau bảng chu trình | Bước tính chính trên F02 là đánh giá tại chỗ theo $T_{\pi_0}$, còn quy trình F03 dùng $T_*$. Chưa nói rõ yếu tố được giữ là lịch dùng giá trị mới, còn toán tử đã đổi sang lặp giá trị. | F02 dòng 272 ghi “Đánh giá $\pi_0=(a,a)$” và kết quả $(1;2{,}9)$. F03 dòng 279 chuyển sang $V(s)\leftarrow(T_*V)(s)$. F02 có câu về lưới quét ngược nhưng không gọi đó là lặp giá trị. Storyboard dòng 39 ghi “Dữ kiện $(0,0)$, $(1,2)$ và thứ tự trạng thái được giữ trong quy trình F03”, chưa phân biệt hai toán tử. **Vai trò:** F02 tạo trực giác dùng bảng hiện có; F03 hình thức hóa thuật toán bất đồng bộ. **Vào:** cập nhật theo chính sách cố định. **Ra:** cập nhật tối ưu từng trạng thái. Thiếu cầu nối nêu chính xác thành phần thay đổi. | Gọi rõ ví dụ lưới cuối F02 là “lặp giá trị tại chỗ”; tại F03 nêu quy trình đang áp dụng cập nhật tối ưu $T_*$, còn thay bằng $T_\pi$ là đánh giá một chính sách cố định. Sửa câu về dữ kiện trong storyboard: ví dụ hai trạng thái truyền cơ chế đọc bảng mới; ví dụ lưới truyền quy tắc tối ưu và lịch $c_4,c_3,c_2,c_1$. Không đồng nhất đầu ra hai toán tử. **Ảnh hưởng lân cận:** bảo toàn F01→F02 về chi phí và F03→F04 về cách tổ chức; rà E08–F05. |
| Nhẹ — F-03 | L04-F04→F05 | Câu nối từ tổ chức cập nhật/GPI sang giới hạn mô hình CartPole có trong storyboard nhưng chưa xuất hiện trong nội dung học thuật của hai trang. | Storyboard dòng 411/418: “Khung thuật toán vẫn phụ thuộc một biểu diễn trạng thái và mô hình phù hợp.” F04 kết bằng điều kiện điểm ổn định và giới hạn GPI; F05 mở ngay với bốn biến liên tục. **Vai trò:** F04 tổng hợp thuật toán; F05 kiểm miền áp dụng. **Vào:** mọi lịch trên đã giả định mô hình hữu hạn. **Ra:** 324 ô chưa cung cấp mô hình Markov. Quan hệ vẫn suy ra được từ A03/F01, nhưng tín hiệu chuyển cấp từ thuật toán sang biểu diễn còn mờ. | Đưa quan hệ đã có trong storyboard vào câu mở F05 hoặc notes cuối F04: các cách tổ chức trên vẫn cần mô hình hữu hạn, trong khi CartPole có trạng thái liên tục. Giữ nguyên nội dung gộp trạng thái, không thêm lý thuyết rời rạc hóa. **Ảnh hưởng lân cận:** F06 tiếp tục kiểm đúng hai điều kiện độc lập; rà F02–F06/G01 và ranh giới F→G nếu sửa câu nối. |
| Nhẹ — F-04 | L04-A01/F01 và lecture-note, outline | Tên tiếng Việt của cùng đối tượng và cùng kiểu biểu diễn chưa thống nhất giữa deck và ghi chú. Đây là đổi từ đồng nghĩa không có chức năng toán học. | HTML dòng 20: “Quá trình quyết định Markov”; note dòng 5, 13, 202, 305: “quy trình quyết định Markov”. F01: “Đặc: xét mọi trạng thái kế tiếp”; note dòng 441: “mô hình dày”; outline dùng “mô hình đặc”. Note mở đầu tuyên bố “Ký hiệu và thuật ngữ thống nhất với bộ trang chiếu.” | Chọn một cách gọi xuyên bộ học liệu, chẳng hạn “quá trình quyết định Markov” và “mô hình đặc”; giữ “quy trình” cho các bước thuật toán. Không sửa dữ kiện hoặc chứng minh của ghi chú. **Ảnh hưởng lân cận:** chỉ đối chiếu các lần xuất hiện tương ứng, không cần thay cấu trúc. |

#### Chu trình học tập và các quan hệ được giữ

| Cụm | Vấn đề/trực giác | Ví dụ trước hình thức | Hình thức/quy trình | Ứng dụng và kiểm tra | Kết luận |
|---|---|---|---|---|---|
| Đánh giá | B01 từ tổng vô hạn ở A05 | B02 tính hai lượt với cùng bảng cũ | B03–B06; B05 đủ vòng lặp và phần dư | B07 giải hệ đối chiếu; B08 tính lượt tiếp và sai số | Đủ, không mở bằng toán tử |
| Cải thiện | C01 tách hành động đầu và chính sách tiếp nối | C02 so 11 với 12,9 | C03 định nghĩa; C04 quy tắc; C05 lập luận | C06 đánh giá chính sách mới; C07 cải thiện tiếp | Đủ; phân biệt 12,9 với 30 được giữ |
| Lặp chính sách | D01 cần đánh giá lại sau thay chính sách | D02 lần theo toàn chuỗi | D03 quy trình; D04–D05 dừng và tối ưu | D04 áp dụng chứng nhận; D06 phản ví dụ ổn định theo bảng sai | Đủ; D02 thêm đoạn cuối của chuỗi, không chỉ chép C06 |
| Lặp giá trị | E01 chi phí hoàn tất đánh giá | E02 hai lượt trên cùng mô hình | E03–E05; E04 quy trình | E06 lưới; E07 sai số; E08 cập nhật và kết thúc | Đủ; sửa tín hiệu mô hình theo F-01 |
| Bất đồng bộ | F01 chi phí toàn bảng; F02 cơ chế đọc giá trị mới | F02 ví dụ tại chỗ và lưới quét ngược | F03 một trạng thái, lịch, phần dư, điều kiện hội tụ | F03 notes áp dụng lịch ngược; F06 phát hiện lịch bỏ trạng thái | Các bước có mặt; cầu nối toán tử cần F-02 |
| GPI | F04 dùng các thuật toán đã thực hiện làm ví dụ | PI/VI/bất đồng bộ đã có dữ kiện ở D–F | F04 định nghĩa khuôn tương tác | Phân loại ba cách tổ chức và điểm ổn định chung | Chu trình rút gọn hợp lệ vì là khái niệm hỗ trợ, không mở thuật toán mới |
| Mô hình gộp | F05 xét biểu diễn hữu hạn cho trạng thái liên tục | Bốn biến và 324 tổ hợp | Ánh xạ chỉ số khoảng trong notes | F06 chỉ ra mô hình còn thiếu | Chu trình rút gọn có lý do; cần tín hiệu vào theo F-03 |
| Mở đầu/kết luận | A thiết lập dữ kiện; G thu hồi bài toán | A04 và G03 là ví dụ có dữ kiện | A nhắc tiên quyết; G không thêm định nghĩa trọng tâm | A05 và G04 kiểm đúng năng lực đã chuẩn bị | Đủ; bài tập ngẫu nhiên dùng kỳ vọng đã được học |

D04 dùng kết quả Bellman tối ưu trước chứng minh co tối ưu E05, nhưng ghi chú D04 nêu rõ căn cứ sẽ được thiết lập khi xét lặp giá trị; C05 chỉ sử dụng tính co theo chính sách đã có ở B06. Đây là phát biểu định lý rồi bổ sung chứng minh, không phải suy luận vòng. A03 nhắc MDP trước A04 là khôi phục tiên quyết, không phải mở khái niệm trọng tâm mới bằng ký hiệu. F02 là ví dụ dẫn nhập được AGENTS.md cho phép; phát hiện F-02 liên quan phép nối ví dụ với đúng toán tử, không phản đối thứ tự ví dụ–trực giác.

#### Bao phủ từng trang

| Trang | Bước tiến trong mạch và quan hệ lân cận | Kết luận |
|---|---|---|
| A01 | Xác định chủ đề và mô hình đã biết để A02 nêu năng lực | Đủ |
| A02 | Nối các năng lực, đặt tiên quyết cho dữ kiện A03 | Đủ |
| A03 | Từ chủ đề đến bài toán tối ưu có giả thiết; A04 cụ thể hóa | Đủ |
| A04 | Cung cấp mô hình xuyên suốt và chính sách khởi đầu cho A05 | Đủ |
| A05 | Tính tổng cắt ngắn, để lại phần thưởng về sau cho B01 | Đủ |
| B01 | Tạo cơ chế thưởng một bước và giá trị tiếp nối trước B02 | Đủ |
| B02 | Hai lượt cụ thể chuẩn bị $v_\pi$ và toán tử | Đủ |
| B03 | Phân biệt nghiệm kỳ vọng với bảng lặp trước B04 | Đủ |
| B04 | Chuyển phương trình thành phép cập nhật; B05 tổ chức vòng lặp | Đủ |
| B05 | Nêu bảng đọc/ghi và phần dư; B06 giải thích ý nghĩa sai số | Đủ |
| B06 | Bảo đảm hội tụ có điều kiện, sau đó đối chiếu nghiệm nhỏ | Đủ |
| B07 | Tính $(10,11)$ làm chuẩn kiểm B08 và đầu vào C | Đủ |
| B08 | Kiểm thao tác và phần dư trước khi cho thay chính sách | Đủ |
| C01 | Dùng giá trị đã có để định nghĩa tình huống hành động đầu | Đủ |
| C02 | Hai lựa chọn trên cùng phần tiếp nối, tạo đối tượng $q_\pi$ | Đủ |
| C03 | Định nghĩa $q_\pi$ và trung bình $v_\pi$, làm căn cứ chọn | Đủ |
| C04 | Quy tắc chọn và định lý có giả thiết; C05 giải thích bảo đảm | Đủ |
| C05 | Đơn điệu cộng co truyền cải thiện một bước sang giá trị mới | Đủ |
| C06 | Áp dụng trên hai trạng thái, đánh giá lại để C07 dùng | Đủ |
| C07 | Lựa chọn đổi vì giá trị mới, tạo nhu cầu chu trình D | Đủ |
| D01 | Ghép đúng hai thao tác vừa học, phân biệt chỉ số | Đủ |
| D02 | Hoàn tất chuỗi và kiểm ổn định; thêm bước chưa có ở C | Đủ |
| D03 | Quy trình đầy đủ và cặp đầu ra nhất quán | Đủ |
| D04 | Nối ổn định chính xác với Bellman tối ưu và nghiệm ví dụ | Đủ |
| D05 | Giải thích dừng hữu hạn và giới hạn đánh giá gần đúng | Đủ |
| D06 | Phản ví dụ kiểm điều kiện dừng; E01 đề xuất quy tắc cắt ngắn có bảo đảm riêng | Đủ |
| E01 | Chỉ ra chi phí đánh giá và cơ chế cập nhật cực đại | Đủ |
| E02 | Tính trước công thức, đối chiếu cập nhật cố định chính sách | Đủ |
| E03 | Định nghĩa $Q_V,T_*$, phân biệt với $q_\pi$ | Đủ |
| E04 | Quy trình trả đúng bảng, chính sách và phần dư | Đủ |
| E05 | Cung cấp tính co tối ưu, đặt nhu cầu tiêu chuẩn đo được | Đủ |
| E06 | Mô hình có kết thúc thể hiện đường lan truyền | Đủ chức năng; F-01 ở câu nối ra |
| E07 | Chuyển chặn thành ngưỡng, tách giá trị và chính sách | F-01: cần gọi lại mô hình hai trạng thái |
| E08 | Kiểm đồng bộ và thưởng tại kết thúc, chuẩn bị bàn chi phí | Đủ |
| F01 | Đếm công việc của một lượt, tạo nhu cầu thay lịch | Đủ |
| F02 | Minh họa giá trị mới được dùng ngay và lợi ích của thứ tự | F-02: cần phân biệt toán tử của hai ví dụ |
| F03 | Khái quát lịch từng trạng thái và điều kiện bao phủ | F-02: cần nói rõ quy trình dùng $T_*$ |
| F04 | Tổng hợp cách tổ chức dưới GPI, không trùng D01 | Đủ; F-03 ở câu nối ra |
| F05 | Thử điều kiện mô hình trên CartPole và giới hạn gộp | F-03: thiếu tín hiệu nối vào |
| F06 | Kiểm lịch và mô hình, thu hồi hai giới hạn thực hành | Đủ |
| G01 | Trả lời bài toán mở đầu bằng nghiệm và cách kiểm | Đủ; tổng kết có chức năng học tập |
| G02 | Đối chiếu cách cập nhật và chứng nhận dưới cùng giả thiết | Đủ; khác F04 ở mục tiêu lựa chọn/kiểm đầu ra |
| G03 | Dùng kỳ vọng đã học cho chuyển tiếp ngẫu nhiên | Đủ; không thêm thuật toán |
| G04 | Kiểm chứng nghiệm gắn với giả thiết và phân biệt mô hình/mẫu | Đủ; khác D02 ở yêu cầu lập luận và giới hạn mô phỏng |
| G05 | Giao tài liệu và bài tập đã có tiên quyết, đóng tuyến | Đủ |

Không thấy trang chỉ có trang trí hoặc hai phần tranh cùng chức năng. Việc lặp dữ kiện $(27,30)$ ở D, G01 và G04 có ba vai trò khác nhau: tìm nghiệm, thu hồi mục tiêu, kiểm chứng chủ động.

#### Liên kết với ghi chú chuyên sâu

Đối chiếu theo khái niệm, không ép số hoặc số phần trùng slide:

| Nội dung deck | Vị trí trong ghi chú | Quan hệ |
|---|---|---|
| Mô hình, tổng thưởng, tiên quyết A | Phần 1 | Cùng đối tượng; note khai báo rõ bộ thưởng và $\gamma=0{,}5$ riêng |
| Đánh giá B | Phần 3; bảo đảm ở phần 6 | Cùng phương trình, bảng cũ/mới và ý nghĩa phần dư |
| Giá trị hành động/cải thiện C | Phần 2 và phần 4 | Cùng phân biệt hành động đầu với chính sách tiếp nối |
| Lặp chính sách D | Phần 4; tối ưu toàn cục ở phần 6 | Cùng đánh giá chính xác, giữ hòa, cặp chính sách–giá trị |
| Lặp giá trị E | Phần 5–6 | Cùng toán tử, terminal, trích chính sách và phần dư |
| Lịch/chi phí/CartPole F | Phần 3, 5, 6 | Note bổ sung tại chỗ, chi phí và sai số mô hình; không phải bản chép đủ phần GPI/bất đồng bộ của deck |
| Kết luận G | Phần 7 | Cùng phân biệt dự đoán/điều khiển và chứng nhận trên mô hình đã cho |

G05 liên kết đúng tên tài liệu; đầu ghi chú và mục tài liệu tham khảo đều công khai cấu trúc/bộ số độc lập. Note dùng $\sup$ trước khi chứng minh cực đại đạt được, trong khi deck phát biểu $\max$ với giả thiết hữu hạn chiết khấu; hai cách trình bày tương thích. Quy trình đánh giá trong note trả $W$ và nêu chặn $\gamma b_\pi(V)/(1-\gamma)$, khác quy ước deck trả $V$ và phần dư của $V$; note đã nêu rõ sự khác nhau và chứng minh chặn tương ứng. Không coi đây là lỗi đổi dữ kiện hoặc yêu cầu đồng bộ lại thuật toán. Điểm cần sửa liên kết chỉ là thuật ngữ F-04.

#### Detect no-ai-slop

Không phát hiện lời ca tụng, kết luận kịch tính, lời dẫn điều phối kiểu “tiếp theo chúng ta”, câu hỏi tu từ thay vấn đề học tập hoặc chuỗi trang tổng kết rỗng trong 45 trang và notes. Các đối chiếu toán học như $V_k$ với $v_\pi$, mẫu với mô hình, chính sách ổn định với tối ưu là phân biệt cần thiết; không đề xuất xóa theo quy tắc chống đối lập tu từ. Các nhãn “Câu hỏi:” và phần tổng hợp có chức năng đánh giá rõ.

Mẫu phát hiện cụ thể thuộc no-ai-slop là **Synonym cycling** tại F-04: “quá trình/quy trình quyết định Markov”, “mô hình đặc/dày”. Cách sửa là thống nhất tên, không làm mất phân biệt toán học. Hai phát hiện F-01/F-02 là thiếu tín hiệu nối khái niệm, không dùng chúng làm bằng chứng về tác giả hoặc nguồn gốc văn bản.

#### Tính toàn vẹn cuối lượt

Chỉ tạo báo cáo này trong `/tmp/rl04-rebuild/`; không chỉnh tệp được rà. Kết quả SHA-256 cuối lượt được ghi sau phép kiểm độc lập bên dưới.

Kiểm cuối lượt: **18/18 SHA-256 không đổi**, khớp toàn bộ danh mục cố định; không có tệp sai khác.


## Quyết định hợp nhất và sửa cục bộ — 2026-09-28

Điều phối viên chấp nhận cả năm báo cáo và giao `WRITE_FINAL` sau khi kiểm đủ 18 hash. Không vai nào phát hiện lỗi chặn bàn giao hoặc nghiêm trọng trong bản cố định; các mức trung bình và nhẹ dưới đây được sửa hoặc gộp. Giữ 45 mã và thứ tự, bảy mạch, 120 phút; không sửa CSS hoặc thư viện, không tạo raster/code demo, không đổi bộ số riêng hay năm SVG của ghi chú.

| Phát hiện | Mức độ | Quyết định | Vị trí và bằng chứng sửa |
|---|---|---|---|
| M01; RL-01 | trung bình | Chấp nhận, gộp | Notes A03 khai báo $\mathcal S$ chưa kết thúc, $\mathcal A(s)$ hữu hạn khác rỗng, $\mathcal S^+$ và giá trị đích 0. B04 nêu miền bảng/tổng; B07 nêu ma trận trên trạng thái chưa kết thúc, tổng hàng không vượt 1, thưởng tính cả chuyển vào đích. Không thay dữ kiện hay kết quả số. |
| M02; P01 | trung bình | Chấp nhận thống nhất quy trình chính theo deck | Note §3/§5: $K\ge0$ đếm số lần nhận bảng mới; bộ đếm $k$ tăng chỉ khi nhận $V\leftarrow W$; kiểm phần dư trên bảng cuối, kể cả $K=0$. Trả $V$ đã kiểm, và VI trích $\pi_V$ từ cùng bảng. Giữ chứng minh cho $W$ ở §6 như hệ quả/biến thể riêng; PI dùng $I_{\max}$ đồng nhất D03. Bảng ký hiệu và dẫn nội bộ đã đổi. |
| M03 | nhẹ | Chấp nhận | Note câu hỏi/lời giải §6(b), outline E07 và mặt E07 dùng “điều kiện đủ”; tiếp tục lặp nhằm đạt chứng nhận theo chặn, không khẳng định ngưỡng phần dư là điều kiện cần của sai số thật. |
| RL-02 | trung bình | Chấp nhận, đặt ở notes B04 | Sau toán tử, chính sách ngẫu nhiên đều trên cùng mô hình cho $(0.5,2.5)$ từ bảng không. Outline chuyển phép tính phụ từ dự kiến B03 sang B04 để không lẫn bảng một lượt với $v_\pi$. Không thêm trang/thời lượng. |
| RL-03 | nhẹ | Chấp nhận | Notes B04 gọi tên bootstrapping tại cơ chế dùng ước lượng tiếp nối; notes G01 và note §3/§7 phân biệt đặc điểm này với yêu cầu có mô hình để tính kỳ vọng. Không thêm thuật toán bài sau. |
| RL-04 | nhẹ | Chọn thu hẹp mục tiêu | A02 dùng “So sánh các cách tổ chức tính toán”, khớp MT6 và các câu kiểm tra hiện có; không thêm tình huống lựa chọn lên trang. Đồng bộ outline và đầu ra tổng hợp trong planning. |
| RL-05; N02; F-04 | nhẹ | Chấp nhận, gộp | Dùng “quá trình quyết định Markov”, “mô hình đặc”, “xác định”; note và planning đã đồng bộ. “Quy trình” vẫn dùng cho các bước thuật toán; không thay tên nguồn trích nguyên văn. |
| SV-01; F-01 | trung bình | Chấp nhận, gộp | E07 ghi “Mô hình hai trạng thái”, đưa $V_1$ vào thân; E08 ghi “Lưới năm ô”. Notes E07 và câu nối E06–E07 trong planning phân biệt lưới $V_4$ đã là điểm bất động với $V_1=(1,3)$ còn sai số. |
| SV-02; P02; F-02 | trung bình | Chấp nhận, gộp | F02 gọi rõ lặp giá trị tại chỗ, notes tính $c_4\leftarrow10$, $c_3\leftarrow\max\{-1,8\}=8$. F03 có tiêu đề “Lặp giá trị bất đồng bộ”, notes tách $T_*$ với $T_\pi$, đối chiếu $3$ với $2.9$ từ bảng $(1,0)$. Storyboard không còn nói đầu ra đánh giá truyền nguyên sang $T_*$. |
| SV-03; P03 | nhẹ / trung bình theo từng vai | Chấp nhận, gộp; ưu tiên ví dụ trước định nghĩa | Cuối notes B04 tính độ lệch lớn nhất $0.9$ từ $V_1=(1,2)$ và $V_2=(1.9,2.9)$, trước phần dư B05. Nêu nhu cầu liên hệ độ không khớp đo được với sai số; B05 nối tới tính co B06. Không lặp ví dụ trên mặt B05. |
| SV-04 | nhẹ | Chấp nhận | E06 và G03 ghi trái/phải; câu hỏi G03 xác định lặp giá trị đồng bộ từ $V_0=0$. Giữ thưởng theo chuyển thực tế, quy ước biên và mọi đáp án. |
| SV-05; N01; R05 | nhẹ | Chấp nhận, gộp | Caption G03 chỉ giữ “Dữ kiện: bài tập tuần 4”. Notes E06 nêu chuyển trái ở $c_1$ và thưởng $-1$, bỏ bình luận hoàn thiện nguồn. Quyết định bổ sung biên/yêu cầu đã nằm trong ánh xạ và storyboard. |
| N03 | nhẹ | Chấp nhận | Bỏ “Quy trình đầy đủ gồm các thành phần sau.” khi sửa note §3; danh sách thuật toán bắt đầu bằng dữ kiện cụ thể. |
| F-03 | nhẹ | Chấp nhận | Cuối notes F04 nêu các lịch vẫn cần biểu diễn hữu hạn và mô hình đã biết; CartPole có trạng thái liên tục nên còn cần xét gộp trạng thái. Outline/storyboard F04→F05 dùng cùng quan hệ. |

Vai sinh viên và vai mạch viết không coi biến thể trả $W$ trong note là lỗi toán; điều phối viên vẫn chọn thống nhất hai quy trình chính theo M02/P01 để người học không phải tự phân biệt cách đếm cùng ký hiệu $K$. Chứng minh đúng cho $W$ được giữ nguyên. Đây là quyết định đồng bộ học liệu, không ghi lại nhận xét của hai vai đó thành phát hiện toán học.

### Tự biên tập no-ai-slop — Edit của lượt sửa cuối

Tác tử chỉnh sửa đã đọc trực tiếp `SKILL.md` và `eval.md`, đọc tiêu đề, nội dung và notes của toàn bộ deck cùng ghi chú chuyên sâu trước khi sửa. Phạm vi biên tập là các đoạn được quyết định ở bảng trên, các câu liên quan trong outline/storyboard/analysis và nhãn SVG D01. Các mẫu có bằng chứng đã loại: bình luận biên soạn ở E06/G03 (N01/SV-05), câu dẫn rỗng trước danh sách note §3 (N03), đổi từ đồng nghĩa trong thuật ngữ (RL-05/N02/F-04). Không đổi giả thiết, dữ kiện, chứng minh đúng hoặc các phân biệt có chức năng toán học.

Tự đối chiếu trực tiếp toàn bộ nhóm kiểm trong `eval.md`:

| Nhóm kiểm | Kết quả của lượt sửa |
|---|---|
| 11 nguyên tắc biên tập: giữ ý, chi tiết, cấu trúc, mức cắt và câu cụ thể | Đạt: mọi thay đổi có finding/quyết định; dữ kiện hai bộ số được giữ; chỉ đổi quy tắc trả bảng ở hai quy trình đã duyệt. Câu trực tiếp dùng đối tượng, phép tính và điều kiện. Không ép cấu trúc câu đồng dạng. |
| Từ ngữ rỗng, nhấn mạnh thiếu căn cứ | Đạt: bỏ câu chỉ báo danh sách và bình luận biên soạn; không thêm khẩu hiệu, lời ca ngợi hoặc khẳng định hội tụ vượt giả thiết. |
| 9 mẫu diễn đạt và định dạng | Đạt: thuật ngữ ổn định, không lời dẫn tu từ/kết luận kịch tính, không bình luận cách đọc hay điều phối. Giữ đối chiếu $V/W$, $T_\pi/T_*$, chính sách/mô hình vì chức năng toán học; giữ nhãn định nghĩa, kết quả và Câu hỏi vì chức năng học tập. |
| Tự đọc cuối và sản phẩm bàn giao | Đạt trong phạm vi sửa: câu học thuật ngắn, có dữ kiện kiểm chứng; các bản sửa đầy đủ được ghi trực tiếp vào tệp, thay đổi được liệt kê trong bảng quyết định. Không dùng điểm bộ phát hiện AI hoặc suy đoán tác giả. |

Kết quả là tự kiểm của tác tử sửa, không thay báo cáo độc lập hoặc lượt kiểm ảnh sau sửa. Các trích đoạn chưa biên tập ở hồ sơ năm báo cáo được giữ như bằng chứng lịch sử, không phải nội dung công khai của bài.

### Rà Quill của lượt sửa cuối

Đã đọc Quill `SKILL.md`, Outline Workflow và Threads Workflow; chỉ áp dụng kiểm tiên quyết, khái niệm, thuật ngữ và quan hệ đầu vào–đầu ra, không tạo `quill.json`. Chuỗi A→B→C→D→E→F→G và các mục tiêu vẫn giữ nguyên. Những mối nối được làm rõ: B04 độ lệch số → B05 phần dư → B06 chặn sai số; E06 điểm bất động trên lưới → E07 sai số của mô hình tiếp diễn → E08 kiểm lưới; F02 cơ chế tại chỗ và ví dụ tối ưu → F03 lặp giá trị bất đồng bộ; F04 tổ chức tính toán → F05 điều kiện mô hình. Mô hình hai trạng thái, lưới xác định, lưới ngẫu nhiên và bộ số riêng của note đều có nhãn; không truyền lẫn bảng giữa các ví dụ.

### Phạm vi cần rà lại sau sửa

- Toán/thuật toán: notes A03/B04/B07 và lân cận; hai quy trình note §3/§5, ledger $K/I_{\max}$, chứng minh và câu hỏi/lời giải §6; đối chiếu B05/E04/D03. Kiểm $K=0$, $K=1$, dừng sớm và hết ngân sách để xác nhận đúng bảng trả.
- Mạch viết/sư phạm: B02–B08; E04–E08/F01; E08–F06/G01–G02, cùng bản đồ A–G. Số trang, thứ tự và thời lượng không đổi; câu nối và nhãn mô hình/toán tử có thay đổi nên cần rà lại ranh giới tương ứng.
- Trực quan: các mặt trang A02, E06, E07, E08, F02, F03, G03; D01 do nhãn SVG; các công thức mới trong notes và ghi chú cần kiểm KaTeX.
- Codex Slides: tác tử chỉnh sửa chưa thực hiện kiểm định. Browser tích hợp Codex không có trong phiên theo điều phối viên; việc kiểm trạng thái dự án, ảnh lưu và ứng dụng bằng Chromium cục bộ thuộc lượt điều phối tiếp theo, phải được ghi đúng phạm vi khi có bằng chứng.

Danh sách tệp sửa của lượt này: HTML Bài 04; `img/lec-04/dp04-policy-iteration.svg`; `materials/lec-04/lecture-note.md`; bốn tệp `planning/lec-04/{analysis,outline,storyboard,review-log}.md`. HTML đổi trực tiếp tại A02, A03, B04, B05, B07, E06, E07, E08, F02, F03, F04, G01, G03; D01 đổi tài sản hình. Không chạy lại tiện ích sinh HTML.


### Kiểm cơ bản trước nhả quyền ghi — 2026-09-28

- Đối chiếu bản trước sửa: đúng bảy tệp thay đổi trong manifest 18 tệp, gồm HTML, note, một SVG và bốn tệp planning. Index/CSS giữ nguyên hash; năm SVG cũ của note giữ nguyên hash. Các thư viện không thuộc phạm vi ghi của tác tử.
- HTML có 45 mã duy nhất, đúng thứ tự bản cố định, bảy section ngoài, 45 notes; không có đường dẫn cục bộ thiếu. Outline và storyboard khớp đủ 45 ID/thứ tự, mỗi tệp có 45 thời lượng cộng 120 phút. Mười SVG mới phân tích XML được và có role img.
- KaTeX cục bộ dựng 626 biểu thức HTML và 1.108 biểu thức note, không lỗi cú pháp. Có cảnh báo metric chữ Việt trong hàm text như lượt trước; việc duyệt hình/render thuộc lượt điều phối. Phép kiểm cú pháp không thay kiểm ngữ nghĩa toán học.
- Note giữ nguyên toàn bộ 50 công thức khối của bản cố định; bảy topic ID và số khối câu hỏi/gợi ý/lời giải/chứng minh không đổi. Chỉ các mô tả thuật toán, ký hiệu ngân sách và công thức nội dòng liên quan đã thay theo quyết định. Markdown dùng đúng dấu dollar cho công thức.
- Rà diff không thấy thay đổi ngoài phạm vi đã duyệt. Một lần viết hoa “Mô hình chuyển dày” còn sót được sửa thành “Mô hình chuyển đặc” sau thông báo PRODUCT_FROZEN và báo trước cho điều phối viên; không đổi toán. `git diff --check` không báo lỗi khoảng trắng.
- Sản phẩm đã cố định cho các lượt đọc sau sửa; chưa tự kết luận các báo cáo rà lại hoặc kiểm định trực quan cuối đã hoàn tất.

HTML SHA-256 sau sửa: `d9ebe94b97e63530e6b8cae8ae63102458f4392b217b621885f1ed9e00aff5b3`. Note SHA-256 cuối: `ff2077f17aa9ea3d081640f56de6422f08273abaef39a012f24d228806762838`. SVG chu trình lặp chính sách SHA-256: `2dba0580245918311cf12df6d32aa5edd2e7fbccee2d0341a6344f7ce92ec41c`.


### Sửa bố cục E06 sau kiểm ảnh — 2026-09-28

Điều phối viên phát hiện caption E06 ở khoảng y=669–700 trên ảnh 1280 × 720, chạm chân trang và mũi tên xuống dù còn nằm trong viewport. Theo `WRITE_LOCAL_LAYOUT`, tác tử chỉnh sửa chuyển nguyên đoạn caption từ cuối section vào cột phải, ngay sau bảng. Giữ nguyên chữ, công thức, notes, cỡ chữ, CSS, 45 ID/thứ tự và thời lượng; storyboard chỉ bổ sung vị trí caption. Kiểm so sánh xác nhận chuỗi nội dung sau bỏ thẻ/khoảng trắng và toàn bộ notes E06 không đổi; `git diff --check` sạch. Điều phối viên kiểm lại E06 ở hai viewport sau khi nhả quyền; tác tử sửa không tự ghi kết quả ảnh chưa thực hiện.


## Kết quả rà lại và kiểm định cuối — 2026-09-28

Điều phối viên đã chấp nhận năm báo cáo độc lập và bản sửa của tác tử chỉnh sửa riêng. Sau khi tác tử nhả quyền ghi, hai lượt chỉ đọc kiểm lại phần bị ảnh hưởng. Không coi các lượt có phạm vi này là một lượt rà mới toàn bộ bài.

| Tác tử | Cấu hình được chỉ định | Phạm vi và bằng chứng | Kết luận |
|---|---|---|---|
| lec04_recheck_math | gpt-6-astra, xhigh, fork_turns: none; công cụ tác tử gốc | A01–A05, B01–B08; B05/D03/E03–E04 đối chiếu note §3–§6; F01–F05 và lưới E06–E08; SVG D01. Kiểm bằng phân số hữu tỉ 140 trường hợp ngân sách/ngưỡng, hai trường hợp $\gamma=0$, sáu trường hợp ngân sách lặp chính sách. | Đóng M01–M03, P01–P03 trong phạm vi toán học; không phát hiện vấn đề toán mới còn mở. |
| lec04_review_flow — lượt rà lại | Cấu hình Astra/xhigh của lượt gốc được giữ khi tiếp tục nhiệm vụ | A01–A04, B01–B07 và ranh giới B08/C01, E04–G05; đối chiếu chức năng, đầu vào–đầu ra, câu nối trong outline/storyboard và quan hệ khái niệm với note. | Đóng F-01–F-04; không phát hiện lỗi mạch viết mới. 45 mã, 7 mạch, 120 phút và thứ tự không đổi. |

Bằng chứng đóng các điểm chính:

- Miền $\mathcal S$ chưa kết thúc, $\mathcal S^+$ gồm đích và giá trị đích bằng 0 đã nhất quán giữa deck, note và ma trận đánh giá. Thưởng chuyển vào đích vẫn được tính.
- Đánh giá và lặp giá trị trả $V$ đã đo phần dư. Với $K=0$, trả bảng khởi tạo; với $K=1$, nhận tối đa một bảng rồi kiểm bảng đó. Chính sách trích dùng cùng bảng trả. Kiểm đạt ngưỡng được ưu tiên khi phần dư bằng ngưỡng, kể cả ở lần nhận bảng cuối.
- Với bộ số deck và $K=1$, đánh giá trả $(1,2)$ với phần dư $0{,}9$; lặp giá trị trả $(1,3)$ với phần dư $2{,}7$ và chính sách $(b,b)$ khi ngưỡng là $0{,}01$. Hệ quả có hệ số $\gamma$ cho $W=T_\pi V$ được giữ riêng, không gán cho bảng $V$ của quy trình chính.
- Ví dụ chính sách ngẫu nhiên đều nằm tại notes B04, đúng vị trí đã đồng bộ trong kế hoạch. Ví dụ độ lệch $0{,}9$ xuất hiện trước định nghĩa phần dư B05. F02 phân biệt đánh giá hai trạng thái với lặp giá trị tại chỗ trên lưới; F03 kế thừa đúng toán tử tối ưu.
- E07 gọi lại mô hình hai trạng thái; E08 gọi lại lưới. F04 nối tới F05 bằng điều kiện biểu diễn hữu hạn và mô hình đã biết. Các câu nối nêu quan hệ học thuật, không điều phối trình chiếu.

Hai báo cáo rà lại tại thời điểm kiểm là /tmp/rl04-rebuild/recheck-math.md và recheck-flow.md; kết luận, phạm vi và bằng chứng quyết định đã được lưu bền vững ở đây. Không có đề xuất bắt buộc còn mở.

### RevealJS, học liệu và tài sản

| Kiểm tra thực tế | Kết quả |
|---|---|
| Cấu trúc và kế hoạch | 45 trang, 7 section ngoài, 45 notes, mã duy nhất, đúng thứ tự outline/storyboard, tổng 120 phút. |
| KaTeX | 626 biểu thức HTML gồm notes không lỗi cú pháp; trình đọc note dựng 1.108 biểu thức không báo lỗi. Lỗi ngữ nghĩa do mất dấu gạch chéo trước bản cố định đã được rà riêng; không suy độ đúng từ kiểm cú pháp. |
| Hai kích thước | Duyệt 45 trang ở 1280 × 720 và 390 × 844: 90 lượt đúng trang, không tràn ngoài viewport, không ảnh hỏng, không lỗi JavaScript/HTTP. Bàn phím hoạt động theo các trục/chế độ cuộn tương ứng. |
| Rà ảnh sau biên tập | Xem trực tiếp A02, D01, E06–E08, F02–F03, G03. Caption E06 được chuyển xuống dưới bảng ở cột phải; kiểm lại hai kích thước và xem ảnh xác nhận không còn chạm chân trang. Không giảm chữ hoặc đổi nội dung. |
| Học liệu | Trình đọc note chạy ở hai kích thước, không tràn ngang, không ảnh hoặc liên kết mục lục hỏng; liên kết về deck đúng. Sửa thuật ngữ “dày” thành “đặc” sau lượt kiểm không đổi công thức/cấu trúc. |
| SVG và phụ thuộc | 10 SVG mới hợp lệ, có vai trò/mô tả thay thế; không raster hoặc tài nguyên mạng cốt lõi trong deck. Năm SVG cũ của note không đổi. |
| CSS và phạm vi | Cả 13 tệp bài giảng/mẫu liên kết lecture-slide.css. CSS chung, RevealJS, tiện ích và các bài khác không bị sửa. git diff --check đạt. |

Ở chiều rộng 390 px, toàn khung 16:9 có chữ nhỏ; cần phóng to hoặc xem ngang để đọc lâu. Chưa kiểm màn chiếu trong phòng học hoặc thao tác zoom trên thiết bị thật. Học liệu dạng trang văn bản phù hợp hơn để đọc trên màn hình hẹp.

### Codex Slides và tính bền vững

Dự án 20260928103306-b-i-04-gi-i-mdp-b-ng-quy-ho-ch-ng-h-s-vi-ukmg, tên **Bài 04 — Giải MDP bằng quy hoạch động**. Đã lưu dàn ý 45 trang bằng danh sách tường minh, tải 45 ảnh PNG chụp từ RevealJS đã kiểm và ghi đúng 45 notes. PNG chỉ là ảnh xem trước/kiểm định trong dự án Codex Slides, không phải tài sản nhúng thay SVG của bài giảng.

Kiểm trạng thái và các điểm truy cập ảnh đã lưu: 45/45 trang có trạng thái rendered; cả 45 ảnh khớp SHA-256 với ảnh đã kiểm; tiêu đề và notes khớp HTML. Phiên bản cuối tại lượt kiểm là **48**, mã 19eaff44-0c03-4324-955f-fa340863ef8e. Không chạy tạo hoặc vẽ lại nội dung bằng mô hình của plugin.

Thao tác tải ảnh không tự đổi checkpoint outline. Đã đọc tuyến lưu của ứng dụng rồi cập nhật riêng trạng thái giao diện sang deck/canvas qua API cục bộ của Codex Slides; thao tác này không gọi mô hình. Sau đó mở đúng liên kết bàn giao [Play tại trang 32](http://127.0.0.1:4311/project/20260928103306-b-i-04-gi-i-mdp-b-ng-quy-ho-ch-ng-h-s-vi-ukmg?slide=32&mode=play&checkpoint=deck), xem ảnh E06 bằng Chromium và xác nhận tải lại vẫn giữ trang 32/45, ảnh tải đủ, không lỗi JavaScript.

Browser tích hợp trong Codex không có công cụ khả dụng ở phiên này. Kết quả trên là kiểm trạng thái lưu, ảnh lưu và ứng dụng bằng Chromium cục bộ; **chưa kiểm trực quan trong Browser tích hợp**.

Các tệp phân tích, outline, storyboard, nhật ký, HTML và lecture note được đồng bộ vào Design Files sau khi đóng kiểm định. Bản chính để giảng vẫn là HTML/SVG trong kho.

### Trạng thái bàn giao

Đạt phạm vi nội dung và kiểm định cục bộ đã yêu cầu, với giới hạn Browser tích hợp và màn hình hẹp nêu trên. Đủ năm báo cáo độc lập; các sửa toán và mạch viết đã được kiểm lại. Đã tự biên tập theo no-ai-slop/Edit và kiểm bằng eval.md; Detect độc lập đã có bằng chứng và quyết định. Không còn văn nói mô phỏng, chỉ dẫn biên soạn/điều phối hoặc thuật ngữ thay tùy tiện được ghi nhận là vấn đề mở trong sản phẩm.

Điều phối viên sửa 13 lần thiếu dấu gạch chéo trong công thức của bảng quyết định ở nhật ký sau hợp nhất; đây chỉ là sửa ký hiệu trong hồ sơ, không đổi HTML, note, SVG, lập luận hoặc quyết định.

Hash sản phẩm cuối: HTML 7955b78ca08d9efab4965b8ffa1b0ade3a392d491092dc67dac034f0cda82aba; note ff2077f17aa9ea3d081640f56de6422f08273abaef39a012f24d228806762838; SVG chu trình 2dba0580245918311cf12df6d32aa5edd2e7fbccee2d0341a6344f7ce92ec41c.

## Rà soát từng trang theo yêu cầu ngày 2026-10-01

Yêu cầu của người dùng: duyệt lần lượt từng trang, xác định trang muốn nói gì, vấn đề còn tồn tại và đề xuất sửa; chỉnh sửa để tiêu đề ngắn gọn, học thuật, mạch lập luận chặt chẽ và khái niệm không xuất hiện đột ngột; commit và push sau mỗi trang.

Tác tử: điều phối viên là phiên Claude Code chính. Bốn tác tử rà soát chỉ đọc (dải A01–B08, dải C01–D06, dải E01–G05, kết nối và mạch viết toàn bài) và các tác tử chỉnh sửa tuần tự đều tạo bằng công cụ `Agent` loại `fork`, kế thừa mô hình Claude Opus 5.5 của phiên điều phối. Mô hình ghi theo lời gọi công cụ, không theo lời tự khai của tác tử. Các tác tử rà dùng `no-ai-slop` chế độ Detect; tác tử chỉnh sửa dùng chế độ Edit và tự kiểm theo `eval.md`; tác tử mạch viết dùng `quill` làm danh mục kiểm tra, không tạo `quill.json`.

Kiểm tra trực quan: Playwright Chromium ở 1600 × 900 và 390 × 844, máy chủ `python3 -m reloadserver 8766` tại thư mục gốc. Cổng 8765 đang do một phiên khác chiếm để phục vụ kho `ds-foundation-algorithms`; tiến trình đó không bị dừng. Mỗi trang được kiểm tràn dọc ở khung 1280 × 720, tràn ngang, lỗi KaTeX, ảnh hỏng, cỡ chữ nhỏ nhất, lỗi JavaScript và yêu cầu thất bại.

### Quyết định chung

- Ký hiệu phần dư đổi từ $b_\pi(V)$, $b_*(V)$ thành $\Delta_\pi(V)$, $\Delta_*(V)$; biến cục bộ trong giả mã đổi thành $\Delta$. Lý do: chữ $b$ trùng tên hành động $b$ của MDP hai trạng thái, ví dụ câu hỏi G04 đặt “chính sách tham lam” $(b,b)$ cạnh $b_*(V)$. Đồng bộ trong HTML, outline, storyboard và ghi chú bài giảng; các mục nhật ký cũ giữ nguyên ký hiệu lịch sử.
- Thuật ngữ “giá trị nhìn trước” thay “điểm nhìn trước” và “điểm” cho đại lượng $\sum_{s',r}p(s',r\mid s,a)[r+\gamma V(s')]$; “lượt” chỉ một lần cập nhật mọi trạng thái chưa kết thúc, “vòng” chỉ vòng ngoài của lặp chính sách.
- Đề xuất đổi thứ tự E05→E07→E06 bị bác: giữ thứ tự nguồn đã duyệt; câu nêu nhu cầu đại lượng dừng tính được chuyển lên đầu E07.
- Kiểm trực quan sau đổi ký hiệu: B05, B06, B08, E04, E07, F03, G04 đạt ở hai kích thước, không lỗi.

### L04-A01 — Giải MDP bằng quy hoạch động

- Trang muốn nói: bài 04 tính giá trị và chọn chính sách từ mô hình môi trường đã biết.
- Vấn đề: nhẹ, dòng “Quá trình quyết định Markov (MDP)” đứng như phụ đề rời; dòng này viết đầy đủ chữ viết tắt của tiêu đề nên vẫn có chức năng.
- Quyết định: giữ nguyên. Không có vấn đề vượt mức nhẹ.
- Kiểm tra: không đổi nội dung; trang đạt ở lượt kiểm toàn bài trước đó.

### L04-A02 — Nội dung và mục tiêu

- Trang muốn nói: bản đồ năm thành phần của bài, các mục tiêu học tập và kiến thức tiên quyết.
- Vấn đề: trung bình, mục tiêu không đo được: “Thực hiện cập nhật và cải thiện chính sách.” không nói cập nhật đại lượng nào; “Kiểm tra hội tụ, sai số và điều kiện dừng.” không gắn với phép tính cụ thể. Nhẹ, câu đầu notes “Các thuật toán sau dùng lại…” là lời dẫn rỗng.
- Quyết định: sửa. Bốn mục tiêu một dòng: đánh giá và cải thiện chính sách; thực hiện lặp chính sách, lặp giá trị; chặn sai số bằng phần dư; so sánh cập nhật đồng bộ và bất đồng bộ. Bản đề xuất ba mục dài làm trang cao 705/720 nên được tách thành bốn mục ngắn. Notes nêu ánh xạ mục tiêu sang các mạch. Đồng bộ outline.
- Kiểm tra: 665/720 ở 16:9; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-A03 — Lập kế hoạch với mô hình đã biết

- Trang muốn nói: dữ kiện của MDP hữu hạn có mô hình đã biết và bài toán tìm chính sách tối ưu tại mọi trạng thái.
- Vấn đề: trung bình, thuật ngữ “quy hoạch động” trong tên bài chưa được định nghĩa trên mặt trang nào. Nhẹ, tiêu đề có từ thừa “Bài toán”. Nhẹ, “Đánh giá chính sách hiện tại cung cấp căn cứ để thay đổi lựa chọn.” dùng động từ mạnh giả tạo.
- Quyết định: sửa. Tiêu đề “Lập kế hoạch với mô hình đã biết”. Thay câu trên bằng định nghĩa “Quy hoạch động: nhóm thuật toán tính chính sách tối ưu từ mô hình MDP đầy đủ.” theo Sutton–Barto chương 4, tr. 73, nguồn đã có trong notes. Ý “giá trị của chính sách là căn cứ để đổi lựa chọn” chuyển xuống notes. Đồng bộ tiêu đề và ý chính ở outline, storyboard.
- Kiểm tra: 665/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-A04 — MDP hai trạng thái

- Trang muốn nói: bốn chuyển tiếp xác định và chính sách ban đầu $\pi_0$ là dữ kiện dùng xuyên suốt bài.
- Vấn đề: trung bình, tiêu đề “Mô hình hai trạng thái” trùng nghĩa với “mô hình $p$”. Trung bình, $\pi_0=(a,a)$ chưa được nói là chính sách xác định, nên $\pi(a\mid s)$ ở B03 xuất hiện đột ngột. Trung bình, lý do cần ví dụ (thưởng trước mắt chưa đủ để chọn) chỉ có trong notes.
- Quyết định: sửa. Tiêu đề “MDP hai trạng thái”. Box nêu “Chính sách xác định $\pi_0=(a,a)$: chọn $a$ tại $s_0$ và tại $s_1$, tức $\pi_0(a\mid s)=1$.” Thêm chú thích nêu vấn đề: tại $s_0$, $a$ cho thưởng tức thời lớn hơn, nhưng chỉ $b$ dẫn tới $s_1$ có thưởng $2$ và $3$; dữ kiện đã kiểm theo bảng. Notes giữ thứ tự $(s_0,s_1)$ và giải thích vì sao cần tính phần thưởng sau bước đầu. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 665/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-A05 — Kiểm tra tổng thưởng chiết khấu

- Trang muốn nói: tính tổng chiết khấu cắt ngắn ba bước theo $\pi_0$ và chỉ ra rằng chỉ biết phần thưởng của từng hành động thì chưa đủ.
- Vấn đề: trung bình, công thức $G_t$ đặt sau câu hỏi, dữ kiện đứng sau yêu cầu. Nhẹ, tiêu đề tám từ. Nhẹ, notes dùng dấu chấm thập phân. Lời giải đã kiểm: thưởng $2$, $1$, $1$; tổng $3{,}71$.
- Quyết định: sửa. Tiêu đề “Kiểm tra tổng thưởng chiết khấu”. Công thức $G_t$ đặt trước câu hỏi, dạng nội dòng trong khối công thức lớn; dạng hiển thị làm trang cao 713/720 và tiêu đề chạm nút điều hướng. Sửa dấu phẩy thập phân trong notes và alt hình. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 602/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B01 — Bài toán đánh giá chính sách

- Trang muốn nói: đánh giá chính sách là tính tổng thưởng kỳ vọng của một chính sách cố định; phần tiếp nối của tổng lại là cùng bài toán, xuất phát từ trạng thái kế tiếp.
- Vấn đề: nghiêm trọng, thuật ngữ “đánh giá chính sách” chưa được gọi tên dù B04 dùng ngay trong tiêu đề. Nghiêm trọng, ý thay phần tiếp nối bằng bảng hiện có chỉ được nói mờ (“Một bảng giá trị hiện có ước lượng phần thưởng về sau.”). Trung bình, hệ thức $G_t=R_{t+1}+\gamma G_{t+1}$ chỉ có trong notes B03. Trung bình, “giá trị tiếp nối” là thuật ngữ xương sống nhưng chưa có định nghĩa trên mặt trang. Trung bình, tiêu đề dùng “Dự đoán” trong khi cả mạch dùng “đánh giá”.
- Quyết định: sửa. Tiêu đề “Bài toán đánh giá chính sách”. Mặt trang gọi tên “Đánh giá chính sách (bài toán dự đoán)”, đưa hệ thức $G_t=R_{t+1}+\gamma G_{t+1}$ lên và định nghĩa giá trị tiếp nối $V(s')$ trong box. Câu “chính sách được giữ cố định” và cách suy hệ thức chuyển xuống notes. Hình dùng lớp có sẵn `figure short` để không tràn; nhãn hình vẫn đọc được. Đồng bộ tiêu đề ở outline, storyboard và mục hình thức hóa trong outline.
- Kiểm tra: lần đầu 726/720 (tràn), sau khi rút câu và dùng `figure short` còn 692/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B02 — Hai lượt đánh giá đồng bộ

- Trang muốn nói: một lượt đồng bộ tính mọi ô từ cùng bảng cũ theo quy tắc thưởng một bước cộng giá trị cũ chiết khấu của trạng thái kế tiếp.
- Vấn đề: trung bình, phép tính không ghi ô nào của bảng cũ được đọc (“$V_1(s_1)=2+0{,}9\cdot0=2$”), nên ký hiệu $V_k(s')$ không truyền sang công thức ở B03–B04. Trung bình, chưa có câu trực giác cho quy tắc tính. Nhẹ, “cập nhật đồng bộ” dùng ở dòng đầu nhưng chỉ được giải thích ở box. Nhẹ, tiêu đề chín từ. Nhẹ, notes dùng dấu chấm thập phân.
- Quyết định: sửa. Tiêu đề “Hai lượt đánh giá đồng bộ”. Dòng đầu nêu quy tắc bằng lời. Bốn phép tính viết $V_{k+1}(s)=r+0{,}9\,V_k(s_0)$; số liệu đã kiểm: $V_1=(1,2)$, $V_2=(1{,}9;2{,}9)$. Box định nghĩa cập nhật đồng bộ và “lượt” (cập nhật mỗi trạng thái một lần). Notes giải thích vì sao cả hai ô đọc $s_0$ và gọi tên cập nhật tại chỗ cho phép tính $2+0{,}9\cdot1{,}9=3{,}71$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 670/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B03 — Phương trình Bellman kỳ vọng

- Trang muốn nói: $v_\pi$ là kỳ vọng của tổng thưởng và thỏa quan hệ một bước, với cùng ẩn $v_\pi$ ở hai vế.
- Vấn đề: trung bình, chưa có cầu nối với phép tính tay ở B02; mặt trang không nói phương trình là phép tính đó với $V_k$, $V_{k+1}$ thay bằng cùng $v_\pi$. Trung bình, $\pi(a\mid s)$ và tổng theo $a$, $s'$, $r$ xuất hiện trong khi ví dụ là xác định. Nhẹ, tiêu đề tám từ.
- Quyết định: sửa. Tiêu đề “Phương trình Bellman kỳ vọng” (giữ “kỳ vọng” để đối lập với “tối ưu” ở D04, E03). Dòng đầu nối các bảng $V_k$ với hàm giá trị $v_\pi$. Thêm chú thích: phép tính hai lượt với $V_k$, $V_{k+1}$ thay bằng cùng $v_{\pi_0}$, mỗi tổng còn một hạng. Notes giải thích $\pi(a\mid s)$ cho chính sách xác định (A04 đã nêu $\pi_0(a\mid s)=1$). Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 656/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B04 — Toán tử đánh giá chính sách

- Trang muốn nói: thay $v_\pi$ ở vế phải bằng một bảng bất kỳ cho toán tử $T_\pi$; lặp toán tử này là phép tính ở B02, và $v_\pi$ là điểm bất động của nó.
- Vấn đề: trung bình, $T_\pi$ được đưa ra mà mặt trang không nêu thao tác sinh ra nó (“Toán tử $T_\pi$ biến bảng … thành bảng mới”). Trung bình, mặt trang không chỉ ra hai lượt ở B02 chính là $V_1=T_\pi V_0$, $V_2=T_\pi V_1$. Nhẹ, “điểm bất động” chỉ được nêu tên. Trung bình, notes quá tải: đoạn về độ lệch $0{,}9$ phục vụ nhu cầu tiêu chuẩn dừng của B05.
- Quyết định: sửa. Tiêu đề giữ. Dòng đầu: “Thay $v_\pi$ ở vế phải phương trình Bellman bằng một bảng $V$ bất kỳ; $p$ và $\pi$ giữ cố định.” Thẻ quy tắc lặp ghi hai lượt đã tính; thẻ nghiệm ghi “$v_\pi$ là điểm bất động của $T_\pi$”, notes thêm rằng tính duy nhất cần $\gamma<1$. Đoạn notes về độ lệch $0{,}9$ chuyển sang notes B05. “Lượt cập nhật toàn bảng” đổi thành “lượt”.
- Kiểm tra: 689/720; dòng “Hai lượt đã tính” tách khỏi công thức để KaTeX không ngắt giữa đẳng thức; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B05 — Thuật toán đánh giá chính sách đồng bộ

- Trang muốn nói: quy trình hai bảng với phép dừng theo phần dư tính được từ bảng hiện có.
- Vấn đề: nghiêm trọng, bốn ký hiệu mới ($\|\cdot\|_\infty$, phần dư, $\eta$, $K$) xuất hiện cùng lúc, không có nhu cầu đi trước; mặt trang không nói vì sao cần đại lượng dừng. Trung bình, bước 3–4 dài và lặp ý (“Khi hết $K$ lượt, tính lại … trên bảng cuối; trả … cùng kết quả kiểm tra ngưỡng.”).
- Quyết định: sửa. Tiêu đề giữ. Mở bằng nhu cầu: sau hữu hạn lượt, bảng chỉ xấp xỉ $v_\pi$. Định nghĩa phần dư kèm ví dụ $\Delta_{\pi_0}(V_1)=\max\{0{,}9;0{,}9\}=0{,}9$ (đã kiểm: $T_{\pi_0}V_1=(1{,}9;2{,}9)$). Quy trình ba bước; ngữ nghĩa giữ nguyên: kiểm ngưỡng ưu tiên, trả $V$ không trả $W$, sau lần nhận bảng thứ $K$ bước 2 đo phần dư của bảng cuối, $K=0$ trả bảng khởi tạo. Notes cập nhật theo bước mới và nhận đoạn ví dụ chuyển từ B04. Đồng bộ outline, storyboard.
- Kiểm tra: 648/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B06 — Hội tụ của đánh giá lặp

- Trang muốn nói: khi $\gamma<1$, $T_\pi$ là ánh xạ co; vì vậy đánh giá lặp hội tụ tới $v_\pi$ duy nhất và phần dư chặn được sai số.
- Vấn đề: trung bình, mặt trang không gọi tên “tính co” dù C05 (“$T_{\pi'}$ co”) và E05 dùng lại thuật ngữ này. Nhẹ, thiếu nhãn tính chất và hệ quả. Nhẹ, tiêu đề chưa song song với E05.
- Quyết định: sửa. Tiêu đề “Hội tụ của đánh giá lặp”. Giả thiết nêu thành một dòng riêng, kèm điều kiện không áp dụng khi $\gamma=1$. Thêm nhãn “Tính co.” với diễn giải bằng lời trước bất đẳng thức và nhãn “Hệ quả.” trước chặn sai số. Box cũ bỏ để tránh đè chân trang (bản đầu cao 711/720); ý “phần dư đo trên bảng trả về” chuyển xuống notes. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 659/720 sau khi sửa câu diễn giải tính co; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B07 — Giá trị chính xác của chính sách ban đầu

- Trang muốn nói: giải hệ Bellman cho $v_{\pi_0}=(10,11)$ và đối chiếu với các bảng lặp; giá trị này là giá trị tiếp nối để so sánh hành động ở mạch sau. Số liệu đã kiểm: $x=1/0{,}1=10$, $y=2+0{,}9\cdot10=11$.
- Vấn đề: nhẹ, tiêu đề “Nghiệm đánh giá của chính sách ban đầu” vòng. Nhẹ, hộp kết quả ngắt dòng giữa đẳng thức $v_{\pi_0}=(10,11)$.
- Quyết định: sửa tiêu đề thành “Giá trị chính xác của chính sách ban đầu” (dùng chữ, không đưa $\pi_0$ vào tiêu đề). Hộp kết quả tách hai dòng. Nội dung khác giữ. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 578/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-B08 — Kiểm tra đánh giá chính sách

- Trang muốn nói: người học tự tính $V_3$, phần dư và chặn sai số, rồi phân biệt bảng ước lượng với nghiệm chính xác.
- Vấn đề: nhẹ, câu 3 diễn đạt vụng (“Giải thích vì sao chưa được gọi $V_3$ là $v_{\pi_0}$.”). Nhẹ, lời giải trong notes dùng dấu chấm thập phân. Nhẹ, tiêu đề chưa theo mẫu “Kiểm tra” + tên khái niệm của mạch.
- Quyết định: sửa. Tiêu đề “Kiểm tra đánh giá chính sách”. Câu 3: “Giải thích vì sao $V_3$ chưa phải là $v_{\pi_0}$.” Lời giải đã kiểm: $V_3=(2{,}71;3{,}71)$, $\Delta_{\pi_0}(V_2)=0{,}81$, chặn $8{,}1$; notes thêm rằng sai số thật của $V_2$ cũng bằng $8{,}1$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 548/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C01 — Đổi hành động ở bước đầu

- Trang muốn nói: khi đã biết $v_{\pi_0}$, có thể đánh giá việc đổi hành động ở bước đầu rồi tiếp tục theo $\pi_0$; đại lượng so sánh là giá trị nhìn trước.
- Vấn đề: trung bình, trang chưa nêu bài toán cần giải (“Đã biết giá trị của chính sách hiện tại: $v_{\pi_0}=(10,11)$.”). Trung bình (Detect, mục đích mơ hồ, thiếu $\gamma$): “So sánh phần thưởng trước mắt cộng giá trị tiếp nối chuẩn bị cho việc thay đổi chính sách.” Trung bình, thuật ngữ “giá trị nhìn trước” được dùng từ C02 nhưng chưa định nghĩa trên mặt trang. Nhẹ, tiêu đề dài.
- Quyết định: sửa. Tiêu đề “Đổi hành động ở bước đầu”. Dòng đầu nêu bài toán điều khiển: xác định có nên đổi hành động của $\pi_0$ tại một trạng thái. Hộp cuối định nghĩa giá trị nhìn trước $r+\gamma\,v_{\pi_0}(s')$. Notes thêm kỳ vọng theo $p$ khi chuyển tiếp ngẫu nhiên và việc giữ $v_{\pi_0}$ cố định. Đồng bộ tiêu đề và ý chính ở outline, storyboard.
- Kiểm tra: 650/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C02 — So sánh hai nhánh hành động

- Trang muốn nói: tại $s_1$, chọn $b$ một bước rồi theo $\pi_0$ cho giá trị nhìn trước $12{,}9$, lớn hơn $v_{\pi_0}(s_1)=11$ của hành động cũ.
- Vấn đề: trung bình, trang không nói nhánh $a$ là hành động của $\pi_0$, nên không thấy $12{,}9$ vượt giá trị hiện tại. Nhẹ, thẻ “Hành động thứ nhất” và “Chọn $a$ tại $s_1$” lặp ý. Nhẹ, notes dùng dấu chấm thập phân (“Số 12.9”).
- Quyết định: sửa. Đề xuất tiêu đề “So sánh hai hành động tại $s_1$” (quyết định chung) KHÔNG áp dụng: CSS chung đặt tiêu đề `h2`/`h3` chữ hoa, nên KaTeX hiển thị $s_1$ thành $S_1$ và $a$ thành $A$, làm sai ký hiệu (biến ngẫu nhiên $S_t$ khác trạng thái $s$). Tiêu đề chọn “So sánh hai nhánh hành động”; thẻ đặt tên “Giữ hành động cũ”, “Đổi hành động”, ký hiệu chuyển xuống dòng thân. Hộp cuối: “Giá trị nhìn trước của $b$ vượt $v_{\pi_0}(s_1)=11$.” Notes đổi $12{,}9$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: bản có thêm mệnh đề trong hộp cao 714/720, đã rút còn 671/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C03 — Hàm giá trị hành động

- Trang muốn nói: $q_\pi(s,a)$ cố định hành động đầu rồi theo $\pi$; tách bước đầu cho dạng tính được, và hai giá trị nhìn trước ở trang trước chính là $q_{\pi_0}(s_1,\cdot)$.
- Vấn đề: trung bình, mặt trang không phân biệt định nghĩa với tính chất; định nghĩa bằng kỳ vọng chỉ có trong notes nên công thức tổng một bước trông như định nghĩa. Nhẹ, hộp cuối không nói hai số là giá trị nhìn trước vừa tính. Nhẹ, tiêu đề chưa song song với “Phương trình Bellman kỳ vọng”/“Hàm giá trị” ở mạch B.
- Quyết định: sửa. Tiêu đề “Hàm giá trị hành động”. Dòng đầu gắn nhãn “Định nghĩa.” với $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ và câu “Tách bước đầu cho dạng tính được:”. Hộp cuối: “Hai giá trị nhìn trước tại $s_1$ là …”. Notes bỏ câu lặp định nghĩa, giữ quy ước $\pi(a\mid s)=0$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 613/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C04 — Cải thiện chính sách tham lam

- Trang muốn nói: chọn hành động cực đại theo $q_\pi$ (với $v_\pi$ chính xác cố định) cho chính sách không kém $\pi$ tại mọi trạng thái; quy tắc phá hòa giữ hành động cũ khi hòa.
- Vấn đề: trung bình, định lý xuất hiện chưa có nhu cầu trên mặt trang (lý do “$12{,}9$ giả định tiếp nối theo $\pi_0$” chỉ có trong notes C02). Trung bình, “tham lam” và $\arg\max$ chưa giải thích trên mặt trang. Trung bình, lý do chính sách tham lam thỏa giả thiết định lý chỉ có trong notes. Trung bình, quy tắc phá hòa chưa có tên dù D05 gọi “phá hòa ổn định”. Nhẹ, câu khó đọc “Với giá trị chính xác $v_\pi$, giữ nguyên bảng này khi chọn hành động ở mọi trạng thái.”
- Quyết định: sửa. Tiêu đề “Cải thiện chính sách tham lam”. Thêm câu nhu cầu nối với $12{,}9$. Định nghĩa chính sách tham lam nội dòng; câu “$\arg\max$ là tập hành động đạt cực đại” và nhãn “Phá hòa:”. Hộp định lý thêm câu “Chính sách tham lam thỏa giả thiết vì $\max_a q_\pi(s,a)\ge\sum_a\pi(a\mid s)q_\pi(s,a)=v_\pi(s)$.” Notes tách trường hợp chính sách cũ xác định và ngẫu nhiên, đổi “phá hòa ổn định” thành “quy tắc phá hòa”. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: bản giữ công thức $\arg\max$ dạng khối cao 767/720 (tràn); chuyển công thức thành nội dòng, còn 626/720. Hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C05 — Chứng minh định lý cải thiện

- Trang muốn nói: từ $v_\pi\le T_{\pi'}v_\pi$, tính đơn điệu và tính co của $T_{\pi'}$ cho $v_\pi\le v_{\pi'}$.
- Vấn đề: nghiêm trọng, bước đầu của chứng minh thiếu căn cứ trên mặt trang; đẳng thức $(T_{\pi'}v_\pi)(s)=q_\pi(s,\pi'(s))$ chỉ có trong notes, còn mặt trang ghi “Từ điều kiện cải thiện: $v_\pi\le T_{\pi'}v_\pi$”. Trung bình, không nói dãy là đánh giá lặp $\pi'$ đã học ở mạch B và thiếu câu kết luận. Nhẹ, thẻ “Bảo toàn thứ tự” lệch tên “đơn điệu” trong notes, storyboard. Nhẹ (Detect, metadiscourse) trong notes: “Phép tính số minh họa điều kiện; lập luận này cung cấp kết quả cho toàn bộ lớp MDP đã nêu.”
- Quyết định: sửa. Tiêu đề “Chứng minh định lý cải thiện”. Dòng đầu đưa đẳng thức cầu nối lên mặt trang. Thẻ “Tính đơn điệu”. Thẻ giới hạn: dãy là đánh giá lặp $\pi'$ xuất phát từ $v_\pi$; do tính co, dãy hội tụ về $v_{\pi'}$; vậy $v_\pi\le v_{\pi'}$. Notes giải thích vì sao đẳng thức đúng (tổng theo hành động còn một hạng) và bỏ câu metadiscourse. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: tách câu kết luận để KaTeX không ngắt giữa bất đẳng thức; 635/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C06 — Lần cải thiện thứ nhất

- Trang muốn nói: cải thiện từ $\pi_0$ chỉ đổi hành động tại $s_1$, cho $\pi_1=(a,b)$ với $v_{\pi_1}=(10,30)\ge v_{\pi_0}=(10,11)$; giá trị tiếp nối tại $s_1$ tăng nên lựa chọn ở $s_0$ có thể đổi. Số liệu đã kiểm: $q_{\pi_0}(s_0,a)=10$, $q_{\pi_0}(s_0,b)=9{,}9$; $x=1/0{,}1=10$, $y=3/0{,}1=30$.
- Vấn đề: trung bình, hệ quả chính (đối chiếu định lý, giá trị tiếp nối 11 → 30) chỉ có trong notes, trong khi đó là ý nối sang C07. Nhẹ, “$x=1+0{,}9x$; $y=3+0{,}9y$” không nói đây là hệ Bellman của $\pi_1$. Nhẹ, notes dùng “Điểm $12{,}9$”.
- Quyết định: sửa. Tiêu đề “Lần cải thiện thứ nhất”. Thẻ phải: “Hệ Bellman của $\pi_1$: …”. Thêm hộp “$v_{\pi_1}\ge v_{\pi_0}$ theo từng trạng thái; giá trị tiếp nối tại $s_1$ tăng từ 11 lên 30.” Notes nêu $x,y$ và đổi sang “giá trị nhìn trước”. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-C07 — Kiểm tra cải thiện chính sách

- Trang muốn nói: lần cải thiện thứ hai phải dùng $v_{\pi_1}=(10,30)$; với giá trị này, tại $s_0$ chọn $b$ vì $27>10$.
- Vấn đề: nhẹ, tiêu đề “Kiểm tra lựa chọn theo giá trị chính sách” mơ hồ, chưa theo mẫu “Kiểm tra” + tên khái niệm của mạch. Nhẹ, câu 3 “Giải thích sự khác biệt so với cải thiện từ $\pi_0$.” chưa nói khác biệt ở đâu.
- Quyết định: sửa. Tiêu đề “Kiểm tra cải thiện chính sách” (dùng chữ, không đưa $\pi_1$ vào tiêu đề; tiêu đề chữ hoa làm sai ký hiệu toán viết thường). Câu 3: “Giải thích vì sao lựa chọn tại $s_0$ khác lần cải thiện từ $\pi_0$.” Lời giải ghi phép tính $1+0{,}9\cdot10=10$ và $0+0{,}9\cdot30=27$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 518/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D01 — Chu trình lặp chính sách

- Trang muốn nói: đổi chính sách làm đổi giá trị tiếp nối, nên phải xen kẽ đánh giá và cải thiện; chu trình này là lặp chính sách.
- Vấn đề: trung bình, thuật ngữ “lặp chính sách” chưa được gọi tên trên mặt trang (chỉ có trong notes và alt của hình) nhưng D02 dùng ngay. Trung bình, câu mở chung chung (“Chính sách thay đổi làm thay đổi giá trị tiếp nối. Vì vậy chính sách mới phải được đánh giá lại.”), không dùng bằng chứng từ C06–C07. Nhẹ, tiêu đề kể hai thao tác thay vì gọi tên khái niệm.
- Quyết định: sửa. Tiêu đề “Chu trình lặp chính sách”. Câu mở dùng bằng chứng 11 → 30 và lựa chọn tại $s_0$ đổi theo, rồi định nghĩa “Lặp chính sách (policy iteration) xen kẽ đánh giá và cải thiện cho đến khi chính sách không đổi.” Câu chung cũ chuyển xuống notes. Hình giữ nguyên. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 631/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D02 — Lặp chính sách trên MDP hai trạng thái

- Trang muốn nói: hai lần đổi chính sách đưa $(a,a)$ tới $(b,b)$; chính sách này không đổi khi cải thiện theo giá trị chính xác của nó, nên là chính sách ổn định. Số liệu đã kiểm: $(b,b)$ có $x=0{,}9y$, $y=3+0{,}9y$ nên $(27,30)$; $q_{\pi_2}=(25{,}3;\,27;\,26{,}3;\,30)$.
- Vấn đề: trung bình, “quỹ đạo” là thuật ngữ RL chỉ chuỗi trạng thái–hành động–phần thưởng, dùng cho dãy kết quả thuật toán gây nhầm. Trung bình, “chính sách ổn định” dùng ở D03, D04 mà chưa định nghĩa. Nhẹ, chỉ số $i$ giới thiệu ở D01 nhưng bảng không có cột $i$. Nhẹ, thẻ “Trạng thái thứ nhất” và “Tại $s_0$, theo $(b,b)$:” lặp ý; các số chưa được gọi là $q_{\pi_2}$.
- Quyết định: sửa. Tiêu đề “Lặp chính sách trên MDP hai trạng thái”. Bảng thêm cột $i$ (0, 1, 2). Thẻ ghi $q_{\pi_2}(s,\cdot)$ trên một dòng; giữ tên thẻ bằng chữ (không đưa $s_0$ vào `h3` vì chữ hoa làm sai ký hiệu). Câu cuối định nghĩa “Chính sách ổn định” và nêu $\pi_2=(b,b)$ ổn định. Notes dùng $v_{\pi_1}$, $\pi_2$. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: bản đầu cao 689/720, tiêu đề chạm mũi tên điều hướng dọc; gộp hai dòng $q$ mỗi thẻ, còn 617/720. Hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D03 — Thuật toán lặp chính sách

- Trang muốn nói: quy trình đầy đủ gồm đầu vào, đánh giá chính xác, cải thiện tham lam có quy tắc phá hòa, dừng khi chính sách ổn định hoặc hết ngân sách.
- Vấn đề: trung bình (xung đột thuật ngữ), bước 4 “trả $(\pi,v_\pi)$ với trạng thái ổn định”, chữ “trạng thái” trùng với trạng thái MDP. Nhẹ, bước 5 không nêu kết luận khi hết ngân sách, không đối xứng với bước 4. Nhẹ, bước 3 diễn đạt lại quy tắc phá hòa thay vì dùng tên đã đặt ở C04.
- Quyết định: sửa. Tiêu đề giữ. Bước 3 “áp dụng quy tắc phá hòa”. Bước 4 “trả $(\pi,v_\pi)$ và kết luận chính sách ổn định”. Bước 5 “trả $(\pi,v_\pi)$ và kết luận chưa ổn định”; “lặp từ bước 2”. Notes giữ (đã nêu cặp trả về khi hết ngân sách chưa được chứng nhận tối ưu).
- Kiểm tra: 521/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D04 — Chính sách ổn định là tối ưu

- Trang muốn nói: chính sách ổn định thỏa phương trình Bellman tối ưu; trong MDP hữu hạn chiết khấu phương trình này có nghiệm duy nhất $v_*$, nên chính sách ổn định là tối ưu. Với ví dụ: $\pi_*=(b,b)$, $v_*=(27,30)$.
- Vấn đề: trung bình, $v_*$ xuất hiện đột ngột (“Giá trị tối ưu: $v_*(s)=\max_\pi v_\pi(s)$.”), không nối với mục tiêu “lớn nhất tại mọi trạng thái” ở A03. Trung bình, bước $v_\pi(s)=q_\pi(s,\pi(s))=\max_a q_\pi(s,a)$ chỉ có trong notes. Trung bình, công thức khối chưa có nhãn “phương trình Bellman tối ưu” trên mặt trang. Nhẹ, tính duy nhất được chứng minh ở mạch E; notes đã ghi.
- Quyết định: sửa. Tiêu đề “Chính sách ổn định là tối ưu”. Dòng đầu nêu mục tiêu điều khiển là giá trị tối ưu tại mọi $s$. Dòng hai đưa chuỗi $v_\pi(s)=q_\pi(s,\pi(s))=\max_a q_\pi(s,a)$ lên mặt trang và gọi tên phương trình Bellman tối ưu. Hộp: “phương trình này có nghiệm duy nhất $v_*$, nên $v_\pi=v_*$.” “Mô hình hai trạng thái” → “MDP hai trạng thái”. Notes giải thích vì sao chính sách ổn định thỏa $\pi(s)\in\arg\max_a q_\pi(s,a)$ (quy tắc phá hòa). Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D05 — Dừng hữu hạn và đánh giá gần đúng

- Trang muốn nói: với đánh giá chính xác và quy tắc phá hòa, lặp chính sách dừng sau hữu hạn vòng; đánh giá gần đúng không có bảo đảm này.
- Vấn đề: trung bình, thiếu mắt xích “không chính sách nào lặp lại” trên mặt trang (chỉ có trong notes); mặt trang chỉ có số chính sách hữu hạn và “cải thiện nghiêm ở ít nhất một trạng thái”. Trung bình, “phá hòa ổn định” và “quy tắc giữ hòa” (notes) là hai tên khác cho quy tắc đã đặt tên ở C04.
- Quyết định: sửa. Tiêu đề giữ. Dòng cuối thẻ trái: “Mỗi lần đổi, giá trị không giảm và tăng nghiêm ở ít nhất một trạng thái, nên không chính sách nào lặp lại.” Hộp: “Đánh giá chính xác cùng quy tắc phá hòa bảo đảm dừng sau hữu hạn vòng.” Notes thống nhất “quy tắc phá hòa”.
- Kiểm tra: rút hộp để không còn một chữ rơi xuống dòng riêng; 612/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-D06 — Kiểm tra điều kiện dừng

- Trang muốn nói: chính sách không đổi khi cải thiện theo một bảng sai chưa phải tối ưu; định lý dừng chỉ áp dụng khi bảng là giá trị chính xác của chính sách đang giữ. Lời giải đã kiểm: bốn giá trị nhìn trước từ $V=(0,0)$ là $1,0,2,3$; $(a,b)$ tham lam theo $V$; $v_{(a,b)}=(10,30)$ kém $(27,30)$ của $(b,b)$.
- Vấn đề: nhẹ, tiêu đề dài (“Kiểm tra điều kiện dừng của lặp chính sách”). Thuật ngữ “giá trị nhìn trước” đã khớp định nghĩa ở C01 sau commit thống nhất thuật ngữ.
- Quyết định: sửa tiêu đề thành “Kiểm tra điều kiện dừng”; nội dung và notes giữ. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 556/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E01 — Cắt ngắn bước đánh giá

- Trang muốn nói: cắt bước đánh giá của lặp chính sách còn một lượt rồi gộp với lựa chọn tham lam cho quy tắc lặp giá trị; bảng trung gian không là giá trị của chính sách nào, nên điều kiện dừng đổi sang phần dư.
- Vấn đề: trung bình, nhu cầu cắt ngắn chỉ nêu chung (“Đánh giá có thể cần nhiều lượt tính.”), không dùng số liệu của mạch B. Trung bình (báo cáo mạch), D05–D06 vừa kết luận đánh giá gần đúng không chứng nhận tối ưu, E01 lại cắt đánh giá mà không nêu tiêu chuẩn dừng mới. Nhẹ, tiêu đề dài, cụm “trong bài toán điều khiển” thừa.
- Quyết định: sửa. Tiêu đề “Cắt ngắn bước đánh giá”. Câu mở nêu sai số $10\cdot0{,}9^k$ và 44 lượt (đã kiểm: $V_k(s_0)=10(1-0{,}9^k)$, $V_k(s_1)=11-10\cdot0{,}9^k$; $0{,}9^{43}\approx0{,}0108$, $0{,}9^{44}\approx0{,}0097$). Hộp thêm điều kiện dừng theo phần dư của toán tử tối ưu. Notes thêm phép tính 44 lượt và cầu nối “tham lam + một lượt đánh giá = cực đại”. Đồng bộ tiêu đề và quyết định ở outline, storyboard.
- Kiểm tra: 630/720; hai kích thước đạt, không lỗi KaTeX/JS/tài nguyên; đã xem ảnh.

### L04-E02 — Hai lượt lặp giá trị đồng bộ

- Trang muốn nói: tính tay hai lượt lặp giá trị đồng bộ trên MDP hai trạng thái; khác đánh giá chính sách ở phép cực đại trên các hành động. Số đã kiểm: $V_1=(1,3)$, $V_2=(2{,}7;5{,}7)$.
- Vấn đề: nhẹ, cụm “trên cùng mô hình” trong tiêu đề mơ hồ. Nhẹ, hành động đạt cực đại không ghi trên mặt trang, trong khi trang thuật toán trích $\pi_V$ và trang phần dư dùng “chính sách tham lam là $(b,b)$”.
- Quyết định: sửa. Tiêu đề “Hai lượt lặp giá trị đồng bộ” (song song “Hai lượt đánh giá đồng bộ”). Hộp thêm “Ở lượt hai, cực đại đạt tại $(b,b)$.” (báo cáo gốc viết “cả hai lượt”, sai vì lượt một cực đại tại $(a,b)$; dùng bản đã sửa). Notes ghi hành động cực đại của từng lượt. Bỏ câu dẫn “Mỗi ô lấy giá trị nhìn trước lớn nhất…” vì làm trang tràn (727/720) và trùng thẻ ở trang trước. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 678/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E03 — Toán tử Bellman tối ưu

- Trang muốn nói: ký hiệu hóa phép tính tay của lặp giá trị thành giá trị nhìn trước $Q_V$ và toán tử $T_*$; $v_*$ là điểm bất động của $T_*$.
- Vấn đề: trung bình, mặt trang dùng $q_*$ (“$V=v_*\Rightarrow Q_V=q_*$”) trong khi $q_*$ chỉ được định nghĩa trong notes trang chính sách ổn định. Trung bình, không nối với bảng tính tay ở trang trước. Nhẹ, “Điểm bất động tối ưu thỏa $v_*=T_*v_*$” không gợi lại phương trình Bellman tối ưu đã có.
- Quyết định: sửa. Tiêu đề giữ. Câu mở: “Mỗi ô của bảng lượt hai là một giá trị nhìn trước từ $V_1$.” Dòng cuối: “Với $V=v_\pi$, $Q_V=q_\pi$. Phương trình Bellman tối ưu, đã gặp khi xét chính sách ổn định, viết gọn là $v_*=T_*v_*$.” Chuyển $q_*$ và $V=v_*\Rightarrow Q_V=q_*$ vào notes cùng định nghĩa $q_*$.
- Kiểm tra: 634/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E04 — Thuật toán lặp giá trị đồng bộ

- Trang muốn nói: quy trình đầy đủ của lặp giá trị đồng bộ gồm đầu vào, phần dư tối ưu, điều kiện dừng và đầu ra kèm chính sách trích từ bảng trả về.
- Vấn đề: nhẹ, $\Delta_*$ được định nghĩa như ký hiệu mới, không gợi lại $\Delta_\pi$ của thuật toán đánh giá. Nhẹ, $\pi_V$ trong hộp không có tên gọi. Trung bình (báo cáo lượt 1), khuôn bốn bước khác khuôn ba bước của thuật toán đánh giá đã sửa, làm mất ký hiệu chung để so sánh.
- Quyết định: sửa. Tiêu đề giữ. Định nghĩa “Phần dư tối ưu, thay $T_\pi$ bằng $T_*$ trong $\Delta_\pi$”. Quy trình ba bước cùng khuôn: kiểm ngưỡng hoặc đủ $K$ bảng mới thì trả $(V,\Delta)$ và kết quả so ngưỡng, ngược lại $V\leftarrow W$. Hộp gọi tên chính sách tham lam trích từ chính bảng trả về. Notes thay câu cũ về hết ngân sách bằng mô tả lần nhận bảng thứ $K$, trường hợp $K=0$ và ví dụ $K=1$ trên MDP hai trạng thái ($V_1=(1,3)$, $\Delta_*(V_1)=2{,}7$, chính sách $(b,b)$; đã kiểm: $T_*V_1=(2{,}7;5{,}7)$, phần dư $\max\{1{,}7;2{,}7\}=2{,}7$). Đồng bộ ý chính ở outline và quyết định ở storyboard.
- Kiểm tra: 620/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E05 — Hội tụ của lặp giá trị

- Trang muốn nói: $T_*$ co với hệ số $\gamma$ như $T_\pi$, nên có điểm bất động duy nhất $v_*$ và lặp giá trị hội tụ với tốc độ $\gamma^k$; chặn này chứa $v_*$ nên chưa là điều kiện dừng.
- Vấn đề: trung bình, hộp cũ nêu nhu cầu “phép kiểm thực hành cần đại lượng tính được” nhưng trang lưới chen giữa trước khi phần dư được dùng. Nhẹ, không gợi lại tính co của $T_\pi$ đã có, làm tính co của $T_*$ trông như kết quả mới tách rời. Nhẹ, tiêu đề dài.
- Quyết định: sửa. Tiêu đề “Hội tụ của lặp giá trị”. Câu mở nối với $T_\pi$ (cùng giả thiết, $T_*$ cũng co). Câu giữa “Do đó $T_*$ có điểm bất động duy nhất…”. Hộp nêu đúng kết luận của trang: chặn theo $\gamma^k$ chứa $v_*$ chưa biết nên chưa là điều kiện dừng; câu nhu cầu đại lượng tính được chuyển lên đầu trang phần dư (giữ thứ tự E05–E07, bác đề xuất đổi thứ tự). Notes thêm chặn $30\cdot0{,}9^k$ cho MDP hai trạng thái (đã kiểm: $\|V_0-v_*\|_\infty=30$; sai số thật $27\cdot0{,}9^{k-1}=30\cdot0{,}9^k$ với $k\ge1$). Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: lần đầu “$0\le\gamma<1$” bị ngắt dòng giữa công thức; viết lại câu mở, 635/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E06 — Lan truyền giá trị trên lưới năm ô

- Trang muốn nói: lặp giá trị đồng bộ trên mô hình có trạng thái kết thúc; mỗi lượt truyền giá trị thêm một ô và bảng đạt điểm bất động $V_4$. Bảng số đã kiểm.
- Vấn đề: nhẹ, mặt trang không ghi $V_4$ là điểm bất động, trong khi trang phần dư và câu hỏi kiểm tra trên lưới dùng điều này. Nhẹ, notes liệt kê sẵn mọi giá trị nhìn trước từ $V_4$, trùng đáp án câu hỏi kiểm tra mới trên lưới.
- Quyết định: sửa. Tiêu đề giữ. Chú thích thêm “$V_5=V_4$”. Notes ghi $V_4=v_*$ và kết luận chính sách đi phải, bỏ danh sách số (chuyển sang lời giải của trang kiểm tra lưới). Thuật ngữ “giá trị nhìn trước” đã thống nhất từ commit 0.
- Kiểm tra: 666/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E07 — Phần dư và điều kiện dừng

- Trang muốn nói: phần dư tính được từ bảng hiện tại chặn sai số so với $v_*$, nên dùng làm điều kiện dừng; chính sách trích có thể đã tối ưu khi bảng còn xa nghiệm.
- Vấn đề: trung bình, trang mở bằng công thức, nhu cầu nằm ở trang hội tụ cách hai trang. Nhẹ, “sai số giá trị 27” mơ hồ giữa chặn và sai số thật (cả hai bằng 27: $2{,}7/0{,}1=27$; $\|V_1-v_*\|_\infty=\max\{26;27\}=27$). Nhẹ, tiêu đề nên nêu chức năng. Nhẹ, thẻ “Mô hình hai trạng thái” lệch tên “MDP hai trạng thái”.
- Quyết định: sửa. Tiêu đề “Phần dư và điều kiện dừng”. Thêm câu mở nêu nhu cầu và nối với $\Delta_\pi$. Thẻ phải: “MDP hai trạng thái”; “$\Delta_*(V_1)=2{,}7$; chặn và sai số thật đều bằng $27$”; “Chính sách tham lam $(b,b)$ đã tối ưu.” Thẻ trái rút còn “sai số không quá $0{,}1$ khi $\Delta_*(V)\le0{,}01$”. Notes bỏ câu về lưới (đã chuyển sang trang lưới), đổi “mô hình hai trạng thái” thành “MDP hai trạng thái”. Đồng bộ tiêu đề và quyết định ở outline, storyboard.
- Kiểm tra: bản đầu tràn (748/720); rút hai thẻ, 694/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-E08 — Kiểm tra lặp giá trị trên lưới

- Trang muốn nói: kiểm tra cập nhật tối ưu, phần dư và quy ước trạng thái kết thúc trên lưới.
- Vấn đề: trung bình, câu 1 cũ yêu cầu tính $V_3(c_1)$, $V_3(c_2)$, nhưng đáp án $-2{,}71$ và $6{,}2$ đã in ở hàng $k=3$ của bảng lan truyền; câu hỏi không đo được năng lực. Nhẹ, chưa kiểm phần dư vừa học. Nhẹ, tiêu đề dài.
- Quyết định: sửa. Tiêu đề “Kiểm tra lặp giá trị trên lưới”. Dữ kiện $V_4=(4{,}58;6{,}2;8;10;0)$. Câu 1: tính hai giá trị nhìn trước tại $c_1$ và $c_3$, xác định $\Delta_*(V_4)$ và chính sách trích. Câu 2 giữ, đổi chỉ số thành $V_4(c_5)$. Lời giải đã kiểm: $c_1$ trái $3{,}122$, phải $4{,}58$; $c_3$ trái $4{,}58$, phải $8$; $c_2$: $\max\{3{,}122;6{,}2\}$; $c_4$: $\max\{6{,}2;10\}$; $T_*V_4=V_4$, $\Delta_*(V_4)=0$, chính sách đi phải. Đồng bộ outline (luận điểm, ý chính, yêu cầu, đáp án, tiêu chí) và storyboard.
- Kiểm tra: 560/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F01 — Chi phí một lượt quét

- Trang muốn nói: một lượt quét toàn bảng tốn $O(n^2m)$ với mô hình đặc hoặc $O(nmd)$ với mô hình thưa; vì vậy cần cách phân bổ công việc khác lượt đồng bộ.
- Vấn đề: trung bình, trang mở mạch F mà không có điểm vào từ mạch E (“Đặt $n=|\mathcal S|$…” ngay dòng đầu). Trung bình, “Thay lịch cập nhật” trong hộp xuất hiện đột ngột vì khái niệm lịch chưa có. Nhẹ, giả thiết “đã gộp phần thưởng thành kỳ vọng” đứng sau bảng dù bảng dựa vào nó.
- Quyết định: sửa. Tiêu đề “Chi phí một lượt quét”. Câu mở nối với lượt đồng bộ của đánh giá và lặp giá trị, đưa giả thiết gộp thưởng lên trước bảng. Hộp nêu hai hướng thay đổi cụ thể: dùng ngay giá trị mới trong cùng lượt (trang tại chỗ) và chọn trạng thái cần cập nhật (trang bất đồng bộ). Notes giữ. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 636/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F02 — Cập nhật tại chỗ và thứ tự trạng thái

- Trang muốn nói: dùng ngay giá trị mới trong cùng lượt làm thay đổi kết quả, và thứ tự quét quyết định tốc độ lan truyền. Số đã kiểm: tại chỗ $(1;2{,}9)$ so với đồng bộ $(1,2)$; lưới ngược thứ tự cho $(4{,}58;6{,}2;8;10;0)$ trong một lượt.
- Vấn đề: trung bình, “tại chỗ” không được định nghĩa trên mặt trang. Trung bình, ví dụ lưới chỉ là mệnh đề không có số, và dùng $T_*$ trong khi ví dụ bên trái dùng $T_{\pi_0}$ mà không nói rõ.
- Quyết định: sửa. Tiêu đề giữ. Thêm định nghĩa “Tại chỗ: giá trị mới ghi đè ngay và được dùng cho các ô sau trong cùng lượt.” Phép tính hai trạng thái gộp thành một dòng (kết quả ở hộp). Dòng lưới ghi rõ $T_*$ và kết quả “một lượt cho $(4{,}58;6{,}2;8;10;0)$, bằng $V_4$ của bốn lượt đồng bộ”. Notes đổi dấu thập phân và thêm hai bước $c_2$, $c_1$.
- Kiểm tra: bản đầu tràn (744/720), rồi công thức bị ngắt dòng; rút phép tính, 626/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F03 — Thuật toán lặp giá trị bất đồng bộ

- Trang muốn nói: cập nhật từng trạng thái theo một lịch, dùng giá trị mới nhất; hội tụ khi mọi trạng thái chưa kết thúc được cập nhật vô hạn lần.
- Vấn đề: nhẹ, ý “quét tại chỗ là một lịch cụ thể; bất đồng bộ tổng quát không cần quét đủ lượt” chỉ có trong notes, trong khi đây là cầu nối từ trang tại chỗ. Nhẹ, tiêu đề không cho biết trang là quy trình; notes còn “mô hình hai trạng thái”.
- Quyết định: sửa. Tiêu đề “Thuật toán lặp giá trị bất đồng bộ”. Thêm câu mở “Mỗi bước cập nhật một trạng thái do lịch chọn; quét tại chỗ là một lịch cụ thể.” Gộp câu đầu ra vào bước 3 để giữ trang trong khung. Notes: “MDP hai trạng thái”. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: bản đầu tràn (743/720); gộp đầu ra vào bước 3, 612/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F04 — Lặp chính sách tổng quát

- Trang muốn nói: lặp chính sách, lặp giá trị và lịch bất đồng bộ là các cách xen kẽ đánh giá và cải thiện; khi cả hai quá trình cùng ổn định thì đạt tối ưu.
- Vấn đề: trung bình, mặt trang chỉ mô tả, chưa nêu kết quả; phát biểu “ổn định chung ⇒ $V=v_*$” chỉ có trong notes. Nhẹ, câu “GPI mô tả tương tác…” chưa nói GPI gọi chung điều gì.
- Quyết định: sửa. Tiêu đề giữ. Câu mở “Lặp chính sách tổng quát (GPI) gọi chung sự xen kẽ giữa đánh giá và cải thiện.” Thêm hộp “Khi cả hai cùng ổn định, $V=v_\pi$ và $\pi$ tham lam theo $V$, nên $V=T_*V=v_*$.” Rút chữ ba thẻ để giữ trang trong khung; ý “khác nhau ở mức hoàn tất đánh giá” chuyển vào notes. Câu nối sang CartPole đặt ở trang rời rạc hóa (theo báo cáo E–G).
- Kiểm tra: bản đầu tràn (779/720), rút thẻ còn 727, rút câu mở còn 683/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F05 — Rời rạc hóa trạng thái CartPole

- Trang muốn nói: áp dụng quy hoạch động cho trạng thái liên tục cần rời rạc hóa (ở đây $3\cdot3\cdot6\cdot6=324$ ô, đã kiểm) và vẫn cần mô hình chuyển–thưởng.
- Vấn đề: trung bình, rời rạc hóa xuất hiện đột ngột; mặt trang không nêu nhu cầu “các quy trình trên cần tập trạng thái hữu hạn và mô hình $p$ đã biết” (câu nối chỉ có trong notes trang GPI). Nhẹ, tiêu đề gộp hai ý.
- Quyết định: sửa. Tiêu đề “Rời rạc hóa trạng thái CartPole”. Thêm câu mở “Các quy trình trên cần trạng thái hữu hạn và $p$ đã biết; CartPole có trạng thái liên tục.” Gộp “Trạng thái $(x,\dot x,\theta,\dot\theta)$; chia lần lượt $3,3,6,6$ khoảng” thành một dòng để tránh lặp “liên tục”. Giữ kích thước hình để nhãn hình đọc được (đã thử lớp `figure short`, nhãn còn khoảng 0,56em nên bỏ). Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: bản đầu 703/720 với hộp chạm chân trang; rút câu mở, 656/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-F06 — Kiểm tra lịch cập nhật và mô hình

- Trang muốn nói: kiểm tra hai điều kiện áp dụng: lịch phải bao phủ mọi trạng thái chưa kết thúc và mô hình phải được biết.
- Vấn đề: trung bình, câu 1 “giá trị không được khôi phục” mơ hồ; lời giải chỉ nêu $V(s_1)=0$, bỏ qua hệ quả $V(s_0)\to10$ thay vì $27$ (đã kiểm: $x=\max\{1+0{,}9x;0\}$ có nghiệm $x=10$). Nhẹ, notes có câu khuyên răn “Phải kiểm tra điều kiện của thuật toán trước khi diễn giải đầu ra.” Nhẹ, tiêu đề dài.
- Quyết định: sửa. Tiêu đề “Kiểm tra lịch cập nhật và mô hình”. Câu 1 yêu cầu giới hạn của $V(s_0)$, giá trị $V(s_1)$, so sánh với $v_*=(27,30)$ và nêu điều kiện bị vi phạm. Lời giải thêm phép tính $V(s_0)\to10$. Xóa câu khuyên răn trong notes. Đồng bộ tiêu đề, yêu cầu và đáp án ở outline, storyboard.
- Kiểm tra: 583/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-G01 — Kết quả của bài toán lập kế hoạch

- Trang muốn nói: quay lại bài toán lập kế hoạch đã nêu ở phần mở đầu với hai lời giải, nghiệm $(b,b)$, $(27,30)$ và cách kiểm chứng (ổn định chính xác hoặc phần dư).
- Vấn đề: nhẹ, chưa đối chiếu với các mục tiêu ở trang mở đầu; phần so sánh cách tổ chức đã có ở trang sau.
- Quyết định: giữ mặt trang và tiêu đề. Notes thêm một câu ánh xạ bốn mục tiêu ở trang mở đầu với các phép tính, hai thuật toán, chặn phần dư và bảng so sánh. Câu đầu ra cho bài sau đặt ở trang tài liệu đọc.
- Kiểm tra: mặt trang không đổi; chạy lại kiểm hai kích thước, không tràn, không lỗi.

### L04-G02 — So sánh các phương pháp quy hoạch động

- Trang muốn nói: so sánh ba cách tổ chức cập nhật theo cách kiểm tra đầu ra và giả thiết chung.
- Vấn đề: nhẹ, tiêu đề “Lựa chọn phương pháp…” hứa tiêu chí chọn mà bảng không cung cấp; bảng chỉ so sánh. Nhẹ, dòng giả thiết bị ngắt giữa “$0\le$” và “$\gamma<1$”.
- Quyết định: sửa. Tiêu đề “So sánh các phương pháp quy hoạch động” (gọi lại mục tiêu so sánh ở trang mở đầu). Viết lại dòng giả thiết, đưa $0\le\gamma<1$ lên đầu để công thức không bị ngắt. Notes giữ. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 481/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-G03 — Bài tập lưới ngẫu nhiên

- Trang muốn nói: vận dụng lặp giá trị khi chuyển tiếp ngẫu nhiên; mỗi giá trị nhìn trước là kỳ vọng theo xác suất trượt. Lời giải đã kiểm: $7{,}8$; $0{,}1$; $V_1=(-1;-1;-1;7{,}8;0)$; $V_2(c_3)=4{,}436$ (trái $-1{,}108$).
- Vấn đề: trung bình, “Thưởng $10$ khi thực tế $c_4\to c_5$” dùng chữ “thực tế” kiểu văn nói và mơ hồ; lời giải tính cả nhánh trượt ngược vào $c_5$ vẫn nhận 10 mà mặt trang không nói rõ. Nhẹ, chú thích “Dữ kiện: bài tập tuần 4.” là nguồn trên mặt trang (notes đã trích hw04). Nhẹ, tiêu đề dài; câu hỏi bị ngắt giữa “$V_0=$” và “$0$”.
- Quyết định: sửa. Tiêu đề “Bài tập lưới ngẫu nhiên”. Dòng thưởng: “Thưởng $10$ khi chuyển vào $c_5$, kể cả do trượt; các bước khác nhận $-1$.” Xóa chú thích nguồn trên mặt trang. Viết lại câu hỏi để công thức không bị ngắt. Đồng bộ tiêu đề ở outline, storyboard.
- Kiểm tra: 609/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-G04 — Kiểm tra nghiệm tối ưu

- Trang muốn nói: chứng nhận một bảng là $v_*$ bằng phần dư bằng 0, phân biệt với giá trị chính xác của một chính sách chưa tối ưu, và nhận ra phép tính này cần mô hình.
- Vấn đề: trung bình, câu 1 cũ với $V=(27,30)$ lặp đúng bốn số $25{,}3$; $27$; $26{,}3$; $30$ đã in trên mặt trang lặp chính sách trên MDP hai trạng thái, nên không đo năng lực mới. Trung bình, chưa kiểm phân biệt $v_\pi$ với $v_*$ bằng phần dư. Nhẹ, tiêu đề dài; mặt trang còn “mô hình hai trạng thái”; lời giải dùng dấu chấm thập phân.
- Quyết định: sửa. Tiêu đề “Kiểm tra nghiệm tối ưu”. Dữ kiện: “MDP hai trạng thái, $\gamma=0{,}9$; hai bảng $U=(10,30)=v_{(a,b)}$ và $V=(27,30)$.” Câu 1: tính $T_*U$, $T_*V$, $\Delta_*(U)$, $\Delta_*(V)$ và hai chính sách tham lam; câu 2: xác định bảng nào là $v_*$ và căn cứ; câu 3 giữ. Lời giải đã kiểm: $T_*U=(\max\{10;27\},\max\{11;30\})=(27,30)$, $\Delta_*(U)=17$; $T_*V=V$, $\Delta_*(V)=0$; cả hai bảng cho chính sách tham lam $(b,b)$; chặn phần dư của $U$ là $170$, sai số thật $17$. Đồng bộ outline (ý chính, yêu cầu, đáp án, tiêu chí) và storyboard.
- Kiểm tra: 628/720; hai kích thước đạt, không lỗi; đã xem ảnh.

### L04-G05 — Tài liệu đọc và bài tập tiếp nối

- Trang muốn nói: tài liệu đọc, bài tập tiếp nối và kiến thức mang sang bài sau.
- Vấn đề: nhẹ, nhãn liên kết “Ghi chú chuyên sâu” mang tính quảng bá và lệch tên “Ghi chú bài giảng” trên trang chỉ mục. Nhẹ (báo cáo mạch và báo cáo E–G), chưa nêu kiến thức cần mang sang Bài 05.
- Quyết định: sửa. Tiêu đề giữ. Nhãn liên kết “Ghi chú bài giảng Bài 04”. Thêm câu “Khi không có $p$, giá trị phải ước lượng từ các chuyển tiếp lấy mẫu.” (căn cứ: tên Bài 05 “Dự đoán phi mô hình” trong chỉ mục và câu hỏi về bộ mô phỏng ở trang kiểm tra nghiệm tối ưu). Notes đổi tên ghi chú và thêm câu nối sang dự đoán phi mô hình. Đồng bộ quyết định ở storyboard.
- Kiểm tra: 627/720; hai kích thước đạt, không lỗi; đã xem ảnh; liên kết trình đọc ghi chú không đổi đích.

### Sửa bổ sung sau rà lại

Phạm vi: các phát hiện của hai lượt rà lại chỉ đọc (độ chính xác toán học–thuật toán; kết nối và mạch viết) sau lượt sửa A–B (c8994c6..8e3415a) và C–D (8e3415a..72276e2). Điều phối viên đã chấp nhận hàng đợi sửa; tác tử chỉnh sửa loại fork, mô hình Opus 5.5 kế thừa phiên điều phối, áp dụng tuần tự, mỗi trang một commit. Không có phát hiện chặn bàn giao hay nghiêm trọng.

#### L04-A02 — Sửa bổ sung sau rà lại

- Phát hiện (trung bình, mạch viết): mục tiêu 4 “So sánh cập nhật đồng bộ và bất đồng bộ” hẹp hơn bảng so sánh ở phần kết luận, vốn so sánh lặp chính sách, lặp giá trị và cập nhật bất đồng bộ; mục tiêu 1 “Đánh giá và cải thiện chính sách” không có động từ đo được.
- Quyết định: sửa. Mục tiêu 1 “Tính $v_\pi$ và cải thiện chính sách.”; mục tiêu 4 “So sánh ba cách tổ chức tính toán.”; notes nêu ba cách được so sánh. Bản đề xuất dài (“Tính giá trị của chính sách và cải thiện chính sách”, “So sánh lặp chính sách, lặp giá trị và cập nhật bất đồng bộ”) làm trang cao 712/720 và chạm mép dưới, nên không áp dụng nguyên văn. Đồng bộ ý chính ở outline.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi; đã xem ảnh 16:9.

#### L04-A03 — Sửa bổ sung sau rà lại

- Phát hiện (trung bình, mạch viết): câu mới trong notes “Các thuật toán quy hoạch động trong bài đều bắt đầu từ giá trị của một chính sách đã cho” sai với lặp giá trị, vốn khởi tạo từ một bảng bất kỳ.
- Quyết định: sửa notes thành “Bước đầu của lập kế hoạch là đánh giá một chính sách đã cho; giá trị của nó là căn cứ để đổi lựa chọn hành động.” Mặt trang không đổi.
- Kiểm tra: 665/720; hai kích thước đạt, không lỗi.

#### L04-A04 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, độ chính xác): “$\pi_0(a\mid s)=1$” thiếu lượng từ; chữ $a$ vừa là tên hành động vừa trùng biến hành động tổng quát.
- Quyết định: sửa hộp thành “$\pi_0(a\mid s)=1$ với mọi $s\in\{s_0,s_1\}$”.
- Kiểm tra: 673/720; hai kích thước đạt, không lỗi; đã xem ảnh 16:9, chú thích cuối không chạm mép dưới.

#### L04-B01 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, độ chính xác) mặt trang viết “tổng thưởng kỳ vọng”, thiếu “chiết khấu”; $V(s')$ ước lượng $\mathbb E_\pi[G_{t+1}\mid S_{t+1}=s']$. (Trung bình, mạch viết) câu mở không còn nêu lý do tách đệ quy $G_t$. (Nhẹ, mạch viết) hộp dùng “từng ô” trước khi khái niệm bảng xuất hiện ở trang sau.
- Quyết định: sửa. Câu mở “Bài toán dự đoán: tính tổng thưởng chiết khấu kỳ vọng từ mỗi trạng thái theo $\pi_0$.”; công thức $G_t=R_{t+1}+\gamma G_{t+1}$ giữ dạng khối ngay sau, trình bày phép tách hạng đầu của tổng vô hạn (diễn giải trong notes). Hộp: “Giá trị tiếp nối $V(s')$ ước lượng tổng thưởng chiết khấu kỳ vọng từ trạng thái kế tiếp $s'$; thay $G_{t+1}$ bằng $V(s')$ cho giá trị mới của mỗi trạng thái.” Bản đề xuất đầy đủ (giữ “Đánh giá chính sách (bài toán dự đoán)… khi luôn theo $\pi_0=(a,a)$. Tổng có vô hạn hạng; tách hạng đầu:” và hộp dài) làm trang cao 735/720 và đè chân trang; bản đưa công thức vào nội dòng làm công thức bị ngắt dòng. Vì vậy câu mở rút còn một dòng; tên “đánh giá chính sách” đã ở tiêu đề, $\pi_0=(a,a)$ đã ở trang ví dụ.
- Kiểm tra: 648/720; hai kích thước đạt, không lỗi; đã xem ảnh 16:9, hộp cách chân trang.

#### L04-B03 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): chú thích “Phép tính của hai lượt đánh giá với $V_k$, $V_{k+1}$ thay bằng…” thiếu chủ thể; câu mở dùng “xấp xỉ” khẳng định trước kết quả hội tụ ở trang hội tụ.
- Quyết định: sửa. Câu mở “Các bảng $V_k$ ước lượng hàm giá trị $v_\pi(s)$: kỳ vọng của tổng thưởng chiết khấu…”; chú thích “Hai thẻ trên lấy từ phép tính hai lượt đánh giá, với $V_k$ và $V_{k+1}$ cùng thay bằng $v_{\pi_0}$; …”. Không ghi mã trang trên mặt trang.
- Kiểm tra: 655/720; hai kích thước đạt, không lỗi; đã xem ảnh 16:9.

#### L04-B04 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, độ chính xác) notes viết “tính duy nhất cần thêm giả thiết $\gamma<1$”; $\gamma<1$ là điều kiện đủ đã giả thiết cho toàn bài, không phải điều kiện cần. (Nhẹ, mạch viết) notes gọi một biểu thức là “phương trình”. Notes còn “mô hình hai trạng thái”. Kiểm trực quan bổ sung: thẻ “Quy tắc lặp” chạm dòng chân trang ở 1600×900 (đáy 689, chân trang 689).
- Quyết định: sửa notes thành “Biểu thức định nghĩa $T_\pi$ là vế phải của phương trình Bellman kỳ vọng với $V$ thay cho $v_\pi$; vì vậy $v_\pi$ là một điểm bất động; với $0\le\gamma<1$, tính co ở trang sau bảo đảm đây là điểm bất động duy nhất.”; “MDP hai trạng thái”. Mặt trang: gộp hai dòng trong thẻ thành “Đã tính: $V_1=T_\pi V_0$, $V_2=T_\pi V_1$.” để bỏ chồng lấn; nội dung không đổi.
- Kiểm tra: 626/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-B05 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, độ chính xác) “bảng chỉ xấp xỉ $v_\pi$” quá tuyệt đối; bộ đếm dùng cho điều kiện “đã nhận $K$ bảng mới” không được khởi tạo trên mặt trang. (Nhẹ, mạch viết, no-ai-slop câu lặp) notes đoạn 1 và đoạn 2 cùng nói tính co liên hệ phần dư với sai số.
- Quyết định: sửa. “bảng nói chung chỉ xấp xỉ $v_\pi$”; bước 1 “Khởi tạo $V=0$, $k=0$”; bước 3 “Nếu $\Delta\le\eta$ hoặc $k=K$: … Ngược lại, $V\leftarrow W$, $k\leftarrow k+1$ rồi quay lại bước 2.” Ngữ nghĩa giữ nguyên: $K=0$ trả bảng khởi tạo cùng phần dư của nó; sau lần nhận bảng thứ $K$, bước 2 đo phần dư của bảng cuối; trả $V$, không trả $W$. Notes xóa câu lặp ở đoạn 1, gộp hai câu cuối đoạn 2; giữ phép tính $|1{,}9-1|$, $|2{,}9-2|$ vì mặt trang chỉ ghi $\max\{0{,}9;0{,}9\}$. Đồng bộ outline. Trang thuật toán lặp giá trị đồng bộ dùng cùng khuôn nhưng chưa có bộ đếm $k$; ngoài phạm vi lượt này, đã báo điều phối viên.
- Kiểm tra: 648/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-B06 — Sửa bổ sung sau rà lại

- Phát hiện: (trung bình, mạch viết) câu “Sau một lượt, độ lệch lớn nhất giữa hai bảng không vượt quá $\gamma$ nhân độ lệch cũ” dễ đọc thành hai bảng liên tiếp $V_k,V_{k+1}$, trong khi bất đẳng thức nói về $T_\pi$ áp lên hai bảng bất kỳ. (Nhẹ, độ chính xác) “không áp dụng khi $\gamma=1$” đứng sau danh sách giả thiết, chưa rõ chủ thể. (Nhẹ, mạch viết) tiêu đề “đánh giá lặp” lệch thuật ngữ với trang thuật toán đánh giá chính sách.
- Quyết định: sửa. Tiêu đề “Hội tụ của đánh giá chính sách” (đồng bộ outline, storyboard). Câu tính co: “$T_\pi$ thu hẹp độ lệch giữa hai bảng bất kỳ $U,V$ theo hệ số $\gamma$:”. Dòng giả thiết chỉ còn “MDP hữu hạn, phần thưởng bị chặn, $0\le\gamma<1$.”; câu “các kết quả trên trang không áp dụng khi $\gamma=1$” chuyển xuống notes. Bản đề xuất đầy đủ cho hai câu này làm trang cao 719/720 và đè chân trang, nên rút gọn như trên.
- Kiểm tra: 616/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-C01 — Sửa bổ sung sau rà lại

- Phát hiện (trung bình, độ chính xác; nhẹ, mạch viết): định nghĩa trên mặt trang “Giá trị nhìn trước của một hành động: $r+\gamma\,v_{\pi_0}(s')$” thiếu kỳ vọng theo $p$, nên chỉ đúng khi chuyển tiếp xác định; định nghĩa này được dùng lại ở trang kiểm tra điều kiện dừng và trong $Q_V$ của toán tử tối ưu, nơi có tổng theo $p$.
- Quyết định: sửa hộp thành “Giá trị nhìn trước của hành động $a$ tại $s$: $\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_{\pi_0}(s')\bigr]$. Với chuyển tiếp xác định, chỉ còn $r+\gamma\,v_{\pi_0}(s')$.” Notes thay câu kỳ vọng (nay đã ở mặt trang) bằng diễn giải hai thành phần. Rút một dòng trong thẻ phải để giữ chiều cao. Đồng bộ storyboard.
- Kiểm tra: 661/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9, hộp cách chân trang.

#### L04-C04 — Sửa bổ sung sau rà lại

- Phát hiện: (trung bình, mạch viết; nhẹ, độ chính xác) câu nhu cầu “Đổi hành động tại mọi trạng thái cần bảo đảm giá trị không giảm” nhầm vấn đề: $12{,}9$ chỉ sai khi việc đổi là vĩnh viễn, tức ở mọi lần gặp trạng thái. (Nhẹ, mạch viết) $\arg\max$ được dùng ở dòng chính sách tham lam nhưng dòng sau mới giải thích.
- Quyết định: sửa. Câu nhu cầu: “Giá trị $12{,}9$ chỉ đổi hành động ở bước đầu, sau đó vẫn theo $\pi_0$. Đổi hành động ở mọi lần gặp trạng thái, đồng thời tại nhiều trạng thái, cần một bảo đảm giá trị không giảm.” Gộp giải thích $\arg\max$ vào dòng chính sách tham lam (“tập hành động đạt cực đại của $q_\pi$…”); dòng phá hòa chỉ còn quy tắc.
- Kiểm tra: 585/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-C06 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): mặt trang dùng lại ẩn $x,y$ (ở trang giá trị chính xác của chính sách ban đầu là ẩn của $v_{\pi_0}$) cho $v_{\pi_1}$ mà không nói lại.
- Quyết định: sửa thành “Hệ Bellman của $\pi_1$, với $(x,y)=v_{\pi_1}$: $x=1+0{,}9x$; $y=3+0{,}9y$.” Kết quả $(10,30)$ không đổi.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-D02 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, độ chính xác): định nghĩa chính sách ổn định không nhắc quy tắc phá hòa; thiếu điều kiện này, khi có hòa chính sách có thể đổi giữa các hành động đồng giá trị.
- Quyết định: sửa thành “cải thiện theo giá trị chính xác của nó, với quy tắc phá hòa, không đổi chính sách.”
- Kiểm tra: 617/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-D04 — Sửa bổ sung sau rà lại

- Phát hiện: (trung bình, độ chính xác) hộp “phương trình này có nghiệm duy nhất $v_*$, nên $v_\pi=v_*$” ngầm giả định $v_*=\max_\pi v_\pi$ là nghiệm của phương trình Bellman tối ưu, điều chưa chứng minh tại điểm này; tính duy nhất dựa trên tính co của toán tử tối ưu ở mạch sau. (Nhẹ, độ chính xác) chuỗi $v_\pi(s)=q_\pi(s,\pi(s))=\max_a q_\pi(s,a)$ cần $\pi$ xác định và đánh giá chính xác, chỉ có trong notes. (Nhẹ, mạch viết) thiếu tham chiếu về sau cho tính duy nhất.
- Quyết định: sửa. Hộp chứng minh trực tiếp bằng công cụ đã có: “Với mọi $\pi'$: $(T_{\pi'}v_\pi)(s)=\sum_a\pi'(a\mid s)q_\pi(s,a)\le\max_a q_\pi(s,a)=v_\pi(s)$; tính đơn điệu và tính co cho $v_{\pi'}\le v_\pi$. Vậy $v_\pi=v_*$.” Đã kiểm: $T_{\pi'}v_\pi\le v_\pi$, áp dụng lặp toán tử đơn điệu cho $(T_{\pi'})^k v_\pi\le v_\pi$, tính co cho giới hạn $v_{\pi'}$. Dòng thứ hai: “Với $\pi$ xác định, ổn định và $v_\pi$ chính xác: …”. Notes nêu giả thiết của lập luận (MDP hữu hạn, thưởng bị chặn, $0\le\gamma<1$) và chuyển nhận xét về nghiệm duy nhất của phương trình Bellman tối ưu (tính co của toán tử tối ưu, ở mạch lặp giá trị) thành nhận xét bổ sung. Bản hộp dài theo nguyên văn đề xuất làm trang cao 709/720 và đè chân trang, nên rút câu “Lập luận đơn điệu–co của định lý cải thiện, với chiều bất đẳng thức đảo ngược” thành “tính đơn điệu và tính co”. Đồng bộ outline, storyboard.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-D06 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): notes viết $v_{(a,b)}$ và “chính sách $(b,b)$”, không thống nhất với tên $\pi_1,\pi_2$ đã đặt ở trang lặp chính sách trên MDP hai trạng thái.
- Quyết định: sửa lời giải trong notes thành “$v_{\pi_1}=(10,30)$ với $\pi_1=(a,b)$, còn $\pi_2=(b,b)$ có giá trị $(27,30)$”. Mặt trang không đổi.
- Kiểm tra: 556/720; hai kích thước đạt, không lỗi.

#### Ghi chú bài giảng — Sửa bổ sung sau rà lại

- Phát hiện (trung bình, độ chính xác, thuật ngữ): `materials/lec-04/lecture-note.md` còn gọi $Q_V$ là “điểm”/“bảng điểm” ở bảng ký hiệu, tiêu đề mục và hai câu giải thích, lệch thuật ngữ “giá trị nhìn trước” của bài giảng.
- Quyết định: đổi bốn chỗ thành “giá trị nhìn trước”, gồm tiêu đề mục “Giá trị nhìn trước $Q_V$ từ một bảng giá trị”. Không có liên kết hay `note-topic-id` nào trỏ tới tiêu đề cũ. Các chữ “điểm” khác (điểm bất động, hai điểm liên tục trong một ô rời rạc hóa) giữ nguyên vì khác nghĩa.
- Kiểm tra: trình đọc ghi chú tại cổng 8766 ở 1600×900 và 390×844: 1.108 biểu thức KaTeX, không `.katex-error`, không tràn ngang, tiêu đề mới hiển thị, không còn cụm cũ. Lỗi CSP trong console đến từ đoạn script tự tải lại do `reloadserver` chèn khi phục vụ, không có trong `material-viewer.html`.

#### L04-E01 — Sửa bổ sung sau rà lại

- Phát hiện (trung bình, mạch viết): câu mở lấy 44 lượt đánh giá lặp làm chi phí của lặp chính sách, trong khi thuật toán lặp chính sách đánh giá chính xác bằng hệ Bellman. Mắt xích “chọn tham lam rồi đánh giá đúng một lượt cho phép cực đại” chỉ có trong notes.
- Quyết định: sửa. Câu mở nêu hai cách có $v_\pi$: giải hệ tuyến tính với $|\mathcal S|$ ẩn hoặc đánh giá lặp nhiều lượt; giữ số liệu $10\cdot0{,}9^k$ và 44 lượt. Hộp: “Chọn tham lam theo bảng hiện tại rồi đánh giá đúng một lượt cho giá trị nhìn trước lớn nhất. Đó là lặp giá trị; điều kiện dừng là phần dư của toán tử tối ưu.” Thẻ trái rút còn hai dòng. Notes bỏ câu trùng mặt trang, thêm chi phí $O(|\mathcal S|^3)$ của giải hệ đặc. Ý “thay cho chính sách ổn định” giữ trong notes.
- Kiểm tra: bản đầu cao 688 và hộp chạm chân trang (đã xem ảnh); sau rút gọn 593/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-E03 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, độ chính xác): “Mỗi ô của bảng lượt hai là một giá trị nhìn trước từ $V_1$” không chính xác, vì cột cực đại là $T_*V_1$.
- Quyết định: sửa câu mở thành “Hai cột nhánh ở lượt hai là các giá trị nhìn trước từ $V_1$. Với bảng bất kỳ $V$:”. Không đưa $T_*V_1$ lên trước định nghĩa $T_*$ trên cùng trang; notes thêm “Cột cực đại của bảng lượt hai là $T_*V_1=(2{,}7;5{,}7)$, tức $V_2$.”
- Kiểm tra: bản dài (có “cột cực đại là bảng mới”) xuống dòng, cao 685; bản ngắn 634/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-E04 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, độ chính xác) ví dụ $K=1$ trong notes thiếu ngưỡng; kết quả “trả $V_1$” chỉ đúng khi $\eta<2{,}7$. (Nhất quán) quy trình chưa có bộ đếm $k$ như thuật toán đánh giá chính sách đồng bộ sau sửa bổ sung.
- Quyết định: sửa. Bước 1 “Khởi tạo $V=0$, $k=0$”; bước 3 “Nếu $\Delta\le\eta$ hoặc $k=K$ … $V\leftarrow W$, $k\leftarrow k+1$ rồi quay lại bước 2”, trùng từng chữ với quy trình đánh giá ngoài $T_*$. Notes: ví dụ ghi “$K=1$ và $\eta=0{,}01$ … (chưa đạt ngưỡng)”; “chính sách trích sau cập nhật từ chính bảng công bố” → “chính sách tham lam được lấy từ chính bảng trả về”.
- Kiểm tra: 620/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-E06 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): trang chưa nối với kết quả hội tụ của trang trước; chú thích chỉ ghi $V_5=V_4$.
- Quyết định: chú thích ghi “$V_5=V_4=v_*$”, nối điểm bất động của ví dụ với nghiệm duy nhất vừa chứng minh. Notes đã có câu “đây là $v_*$ của lưới”, giữ nguyên.
- Kiểm tra: 666/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9 (chú thích hai dòng ở cột phải, cách chân trang).

#### L04-E07 — Sửa bổ sung sau rà lại

- Phát hiện: (nghiêm trọng, hiển thị) điều phối viên kiểm trực quan toàn bài thấy hộp cuối đè lên dòng chân trang ở 1600×900 (đáy nội dung 694 px, chân trang 691 px). (Nhẹ, mạch viết) hộp nhắc lại ý của thẻ phải; thuật ngữ “chính sách trích” lệch với “chính sách tham lam theo $V$”.
- Quyết định: sửa. Bỏ câu “Chính sách tham lam $(b,b)$ đã tối ưu.” trong thẻ phải; hộp cụ thể hóa thành “Chính sách tham lam theo $V_1$ là $(b,b)$ và đã tối ưu.” (bản hai dòng có “còn cách $v_*$ một khoảng 27” làm trang cao 703, đè chân trang, nên rút). Câu tổng quát “Chính sách tham lam có thể đã tối ưu khi bảng giá trị còn cách xa nghiệm” chuyển xuống notes. Trong outline và storyboard, “chính sách trích” đổi thành “chính sách tham lam (theo bảng)”.
- Kiểm tra: 659/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9, hộp cách chân trang.

#### L04-E08 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): xác định $\Delta_*(V_4)$ cần giá trị nhìn trước ở cả bốn ô chưa kết thúc, nhưng câu hỏi chỉ yêu cầu hai ô; “chính sách trích” lệch thuật ngữ.
- Quyết định: câu 1 thành “Tính $T_*V_4$ (hai giá trị nhìn trước tại mỗi ô chưa kết thúc); xác định $\Delta_*(V_4)$ và chính sách tham lam theo $V_4$.” Lời giải ghi đủ tám giá trị: $c_1$: $3{,}122$ và $4{,}58$; $c_2$: $3{,}122$ và $6{,}2$; $c_3$: $4{,}58$ và $8$; $c_4$: $6{,}2$ và $10$ (đã tính lại), nên $T_*V_4=V_4$ và $\Delta_*(V_4)=0$. Outline và storyboard đồng bộ. Ghi nhận: hình lưới có chú thích “Mũi tên: chính sách tối ưu” gợi trước đáp án chính sách; giữ vì là hình nguồn dùng chung với trang lan truyền giá trị, phép tính phần dư vẫn là năng lực được đo.
- Kiểm tra: 589/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-F01 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, no-ai-slop: câu lặp): hộp “Lượt đồng bộ chỉ đọc bảng cũ và quét mọi trạng thái” nhắc lại câu mở của trang.
- Quyết định: hộp thành “Hai hướng giảm việc tính: dùng ngay giá trị mới trong cùng lượt; chỉ cập nhật các trạng thái do một lịch chọn.” Hai hướng vẫn dẫn tới trang cập nhật tại chỗ và trang bất đồng bộ.
- Kiểm tra: 636/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-F03 — Sửa bổ sung sau rà lại

- Phát hiện: (trung bình, mạch viết) bước ứng dụng của cụm bất đồng bộ, được storyboard đặt ở trang này, chỉ có trong notes. (Nhẹ) “lịch” và “bất đồng bộ” chưa được gọi tên như khái niệm; notes còn “chính sách trích”.
- Quyết định: sửa. Câu mở “Bất đồng bộ: từng trạng thái được cập nhật theo lịch, đọc giá trị mới nhất.” Đầu vào và đầu ra gộp một dòng. Bước 1 gồm khởi tạo $V=0$; bước 3 “Tại mốc kiểm tra: cố định bảng, tính $\Delta_*(V)$; dừng nếu đạt ngưỡng hoặc hết ngân sách.” Hộp “$V\to v_*$ nếu mọi trạng thái chưa kết thúc được cập nhật vô hạn lần.” Thêm dòng ứng dụng “Trên lưới, lịch $c_4,c_3,c_2,c_1$ cho $\Delta_*(V)=0$ sau một lượt; mọi ô chọn đi phải.” Để không tràn, các chi tiết sau chuyển xuống notes: giả thiết MDP hữu hạn, thưởng bị chặn, $0\le\gamma<1$; lịch là dãy trạng thái được chọn và quét tại chỗ là một lịch cụ thể; thời điểm hết ngân sách luôn là một mốc kiểm tra. Notes bỏ câu trùng với dòng ứng dụng. Không gọi tên “lịch bao phủ”; trang so sánh phương pháp sẽ dùng mô tả bằng lời.
- Kiểm tra: bản đầu (thêm dòng ứng dụng, giữ câu dài) cao 771, sau đó 818, tràn và đè chân trang; bản cuối 635/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-F04 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): “Khi cả hai cùng ổn định” dùng “ổn định” cho một quá trình, trong khi thuật ngữ này mới được định nghĩa cho chính sách.
- Quyết định: hộp thành “Khi cả $V$ và $\pi$ không còn đổi: $V=v_\pi$, $\pi$ tham lam theo $V$, nên $V=T_*V=v_*$.” Bản dài “Khi đánh giá không còn đổi $V$ và cải thiện không còn đổi $\pi$” xuống hai dòng, cao 735 và đè chân trang, nên rút. Thẻ “Lặp chính sách” thành “Tính đủ $v_\pi$ rồi cải thiện.” để thẻ còn một dòng và hộp cách chân trang. Ghi nhận ngoài phạm vi: nhãn “Cải thiện” trong `dp04-gpi.svg` chạm cung mũi tên, cần sửa SVG ở lượt riêng.
- Kiểm tra: 648/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-G01 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, mạch viết) vấn đề mở đầu chỉ được thu hồi ngầm qua kết quả, chưa nhắc lại bài toán. (Nhẹ, độ chính xác) notes viết “hai thuật toán lặp cho cùng nghiệm $(b,b)$, $(27,30)$”, trong khi lặp giá trị với số lượt hữu hạn chỉ cho bảng tiến tới $(27,30)$. Thẻ lặp giá trị dùng “trích chính sách”.
- Quyết định: câu mở “Bài toán mở đầu: từ mô hình chuyển–thưởng đã biết, tìm chính sách có tổng thưởng chiết khấu kỳ vọng lớn nhất tại mọi trạng thái.” Thẻ lặp giá trị “Cập nhật tối ưu trên bảng hiện tại → chính sách tham lam.” Hộp rút thành “Kết quả được kiểm bằng chính sách ổn định hoặc phần dư của bảng trả về.” để bỏ chữ rơi dòng và giữ khoảng cách với chân trang. Notes: “lặp chính sách dừng tại $(b,b)$ với $v_*=(27,30)$, lặp giá trị cho cùng chính sách tham lam và bảng hội tụ tới $(27,30)$”.
- Kiểm tra: bản trung gian 660 với hộp hai dòng sát chân trang; bản cuối 616/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-G02 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): thuật ngữ “lịch bao phủ” chỉ xuất hiện ở trang này; trang thuật toán bất đồng bộ nêu điều kiện bằng lời. Notes dùng “lần lặp chính sách ngoài”, lệch quy ước “vòng”.
- Quyết định: ô kiểm tra đầu ra của dòng bất đồng bộ thành “Phần dư; mọi trạng thái được cập nhật vô hạn lần” (bản có “toàn cục” làm ô xuống dòng). Notes: “Một vòng lặp chính sách không tương đương một lượt lặp giá trị.”
- Kiểm tra: 481/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9, mỗi ô của bảng một dòng.

#### L04-G04 — Sửa bổ sung sau rà lại

- Phát hiện (nhẹ, mạch viết): ký hiệu $v_{(a,b)}$ không thống nhất với tên $\pi_1=(a,b)$ đã đặt ở trang lặp chính sách trên MDP hai trạng thái.
- Quyết định: câu mở thành “MDP hai trạng thái, $\gamma=0{,}9$; $U=v_{\pi_1}=(10,30)$ với $\pi_1=(a,b)$; $V=(27,30)$.” Câu hỏi 2 rút thành “Xác định bảng nào là $v_*$ và căn cứ.” để không rơi chữ. Notes ghi “giá trị chính xác của $\pi_1=(a,b)$”. Outline đồng bộ.
- Kiểm tra: bản trung gian (câu mở hai dòng) cao 680 với khung câu hỏi sát chân trang; bản cuối 581/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-G05 — Sửa bổ sung sau rà lại

- Phát hiện: (nhẹ, mạch viết) bài tập tuần 4 và đầu ra cho bài sau nằm chung một đoạn dù không liên quan. (Nhẹ, độ chính xác; no-ai-slop: lời bình về bố cục văn bản) notes viết “câu cuối của trang chỉ ra giới hạn này”, trong khi dòng cuối là liên kết.
- Quyết định: tách thành hai phần; câu “Khi không có $p$, giá trị phải ước lượng từ các chuyển tiếp lấy mẫu.” đặt trong hộp. Notes: “Mọi phép tính trong bài dùng kỳ vọng đầy đủ theo $p$. Khi không có $p$, kỳ vọng này không tính trực tiếp được; dự đoán phi mô hình ở bài sau ước lượng giá trị từ chuyển tiếp lấy mẫu.” Dòng tài liệu viết tắt tên tác giả (“R. S. Sutton và A. G. Barto”) để không rơi chữ “2.” và giữ khoảng cách giữa liên kết với chân trang.
- Kiểm tra: bản trung gian 680 với liên kết sát chân trang; bản cuối 637/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

### Sửa nhẹ lượt cuối

Nguồn: báo cáo rà lại toán–câu nối của lượt sửa bổ sung A–D (5 phát hiện nhẹ) và hai lỗi hình được lượt bổ sung E–G ghi nhận. Tác tử chỉnh sửa: fork, Opus 5.5 kế thừa phiên điều phối. Kiểm trực quan tại cổng 8766.

#### L04-A02 — Sửa nhẹ lượt cuối

- Phát hiện (nhẹ): mục tiêu “Tính $v_\pi$ và cải thiện chính sách.” dùng ký hiệu $v_\pi$ ở trang bản đồ, trước khi hàm giá trị được định nghĩa.
- Quyết định: “Tính giá trị và cải thiện chính sách.” Độ dài tương đương.
- Kiểm tra: 658/720; hai kích thước đạt, không lỗi; đã xem ảnh 16:9.

#### L04-B01 — Sửa nhẹ lượt cuối

- Phát hiện (nhẹ): mặt trang gắn bài toán dự đoán riêng với $\pi_0$, trong khi notes nêu $\pi_0$ chỉ là ví dụ; lý do tách hạng đầu (tổng vô hạn hạng) chỉ ngầm định.
- Quyết định: “Bài toán dự đoán: với $\pi$ cố định, tính tổng thưởng chiết khấu kỳ vọng từ mỗi trạng thái.” Bản có “(vô hạn hạng)” làm câu xuống dòng và chạm chân trang (692), nên ý “tổng gồm vô hạn hạng, không cộng trực tiếp được” đặt trong notes.
- Kiểm tra: 648/720; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-B04 — Sửa nhẹ lượt cuối

- Phát hiện (nhẹ; no-ai-slop: tham chiếu điều hướng trong ghi chú diễn giả): notes viết “tính co ở trang sau bảo đảm đây là điểm bất động duy nhất”.
- Quyết định: “tính co của $T_\pi$ bảo đảm đây là điểm bất động duy nhất.” Mặt trang không đổi.
- Kiểm tra: 626/720; hai kích thước đạt, không lỗi, không cờ đè chân trang.

#### L04-B06 — Sửa nhẹ lượt cuối

- Phát hiện (nhẹ, độ chính xác): “thu hẹp độ lệch … theo hệ số $\gamma$” gợi ý hệ số co đúng bằng $\gamma$ và không nói độ lệch lấy cực đại.
- Quyết định: “$T_\pi$ nhân độ lệch lớn nhất giữa hai bảng bất kỳ $U,V$ với hệ số không quá $\gamma$:”, khớp $\|T_\pi U-T_\pi V\|_\infty\le\gamma\|U-V\|_\infty$.
- Kiểm tra: 616/720; câu vẫn một dòng; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-D04 — Sửa nhẹ lượt cuối

- Phát hiện (nhẹ, độ chính xác): lập luận “với mọi $\pi'$” dùng $T_{\pi'}$, toán tử chỉ định nghĩa cho chính sách Markov dừng; bài chưa nêu lớp chính sách mà cực đại trong $v_*$ được lấy.
- Quyết định: hộp viết “Với mọi $\pi'$ dừng:”. Notes thêm: “Cực đại trong $v_*$ lấy trên các chính sách dừng $\pi(a\mid s)$ đã định nghĩa ở phần mở đầu; xét cả chính sách phụ thuộc lịch sử thì cần lập luận khác, kết luận không đổi.”
- Kiểm tra: 658/720, chiều cao không đổi; hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-F04 — Sửa nhẹ lượt cuối (hình dp04-gpi.svg)

- Phát hiện (nhẹ, hiển thị; ghi nhận ở lượt bổ sung E–G): nhãn “Cải thiện” chạm cung mũi tên phía trên. Cung cũ `M482 53 Q584 -6 683 53` có điểm giữa ở y ≈ 23,5, trong khi chữ chiếm y ≈ 8–35.
- Quyết định: hạ cung thành `M482 75 Q584 25 683 75` (điểm giữa y ≈ 50). Hai đầu cung vẫn nằm ở mép hai hộp, chiều mũi tên và mọi nhãn giữ nguyên; `role="img"`, `<title>`, `<desc>` và alt của trang không đổi.
- Kiểm tra: ảnh SVG riêng có khoảng hở rõ giữa nhãn và cung; trang 648/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9.

#### L04-E08 — Sửa nhẹ lượt cuối (hình dp04-five-cell-plain.svg)

- Phát hiện (nhẹ, đánh giá; ghi nhận ở lượt bổ sung E–G): hình dp04-five-cell.svg có bốn mũi tên phải và chú thích “Mũi tên: chính sách tối ưu”, làm lộ đáp án câu hỏi về chính sách tham lam theo $V_4$.
- Quyết định: tạo `2627-1/img/lec-04/dp04-five-cell-plain.svg` từ cùng hình: giữ năm ô, nhãn c₁–c₅, viền kép của ô kết thúc, nhãn “Đích” và vòng “Trái ở c₁: ở lại”; bỏ bốn mũi tên chính sách, chú thích và marker không dùng; cắt khoảng trống đáy (chiều cao 247 → 195). `role="img"`, `<title>` “Lưới năm ô”, `<desc>` nêu hình không biểu diễn chính sách. E08 dùng hình mới với alt tương ứng; E06 giữ hình cũ. Storyboard (bảng tài sản) và outline (mục E08) đồng bộ.
- Kiểm tra: SVG hợp lệ; E08 589/720 và E06 666/720, hai kích thước đạt, không lỗi, không cờ đè chân trang; đã xem ảnh 16:9 của E08.

### Sửa theo rà mạch toàn bài

Nguồn phát hiện: tác tử kết nối và mạch viết rà toàn bộ 45 trang tại `e4dcb5a` (fork, Opus 5.5 kế thừa phiên điều phối), sau khi mở đầu A02 và kết luận G01, G05 thay đổi. Báo cáo không có lỗi chặn bàn giao hay nghiêm trọng; ba lỗi trung bình (E01 ×2, C04) và các lỗi nhẹ dưới đây. Tác tử chỉnh sửa (fork, Opus 5.5) áp dụng tuần tự từ `6aa819c`, mỗi trang một commit; biên tập theo no-ai-slop (Edit) và tự đối chiếu eval.md.

#### L04-C04 — Sửa theo rà mạch toàn bài

- Phát hiện (trung bình, tải nhận thức): trang dồn năm ý (nhu cầu, chính sách tham lam, phá hòa, định lý, lý do chính sách tham lam thỏa giả thiết); phá hòa chưa có nhu cầu ở mạch C, chỉ được dùng từ lặp chính sách.
- Quyết định: bỏ dòng “Phá hòa: …” khỏi mặt trang; quy tắc chọn khi hòa chuyển vào notes C04, nêu rằng tên “quy tắc phá hòa” được giới thiệu cùng định nghĩa chính sách ổn định (D02). Storyboard và outline C04 đồng bộ.
- Kiểm tra: mặt trang chỉ còn nhắc “phá hòa” từ D02 trở đi (grep); 16:9 cao 521/720, không cờ đè chân trang, KaTeX không lỗi; hai kích thước đạt; đã xem ảnh 16:9.

#### L04-D01 — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ): dòng ký hiệu kể cả $t$ (bước tương tác), trong khi mạch D không dùng $t$; “lần cải thiện” lệch quy ước “vòng” cho vòng ngoài của lặp chính sách.
- Quyết định: hộp thành “$i$ đếm vòng cải thiện; $k$ đếm lượt đánh giá lặp.” Outline D01 đồng bộ.
- Kiểm tra: 16:9 cao 631/720, không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### L04-D02 — Sửa theo rà mạch toàn bài

- Phát hiện (đi cùng mục trung bình của C04): sau khi bỏ dòng phá hòa ở C04, tên quy tắc cần được giới thiệu tại trang đầu tiên dùng nó.
- Quyết định: định nghĩa “Chính sách ổn định: cải thiện theo giá trị chính xác của nó không đổi chính sách; khi hòa, giữ hành động cũ (quy tắc phá hòa).” Notes nêu quy tắc đầy đủ (thứ tự cố định khi hành động cũ không đạt cực đại) và hệ quả khi thiếu quy tắc: phép kiểm $\pi'=\pi$ có thể không thỏa dù chính sách đã tối ưu (Sutton–Barto, Bài tập 4.4). D03 (“áp dụng quy tắc phá hòa”) và D05 (“quy tắc phá hòa”) dùng đúng tên. Outline và storyboard D02 đồng bộ.
- Kiểm tra: 16:9 cao 617/720, không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### L04-D06 — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ): câu hỏi dùng “giá trị nhìn trước từ $V$” cho bảng bất kỳ, trong khi C01 định nghĩa theo $v_{\pi_0}$; dạng tổng quát $Q_V$ đến E03 mới có.
- Quyết định: thêm vào notes “Giá trị nhìn trước tính theo cùng công thức như với $v_\pi$, với bảng $V$ thay cho $v_\pi$.” Mặt trang giữ nguyên.
- Kiểm tra: mặt trang không đổi (556/720); notes hiển thị KaTeX không lỗi; hai kích thước đạt.

#### L04-E01 — Sửa theo rà mạch toàn bài

- Phát hiện (trung bình ×2): hộp dùng “phần dư của toán tử tối ưu” trước khi $T_*$ và $\Delta_*$ được định nghĩa (E03–E04); câu cơ chế “… đánh giá đúng một lượt cho giá trị nhìn trước lớn nhất” không rõ chủ ngữ và kết quả.
- Quyết định: hộp thành “Chọn tham lam theo bảng hiện tại rồi đánh giá đúng một lượt: giá trị mới tại mỗi trạng thái bằng giá trị nhìn trước lớn nhất. Đó là lặp giá trị (value iteration); điều kiện dừng dùng phần dư, như ở đánh giá chính sách.” Notes ghi phần dư của toán tử tối ưu được định nghĩa cùng quy trình lặp giá trị. Storyboard E01 đồng bộ.
- Kiểm tra: 16:9 cao 636/720, không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### L04-E07 — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ, toán): “sai số không quá $0{,}1$ khi: $\Delta_*(V)\le0{,}01$” đọc như điều kiện cần và đủ; đây chỉ là điều kiện đủ.
- Quyết định: “Với $\gamma=0{,}9$, sai số $\le0{,}1$ nếu:”. Bản trung gian “… không quá $0{,}1$ nếu:” làm dòng xuống hàng và trang cao 703, hộp đè chân trang; đã rút bằng ký hiệu $\le$.
- Kiểm tra: 16:9 cao 659/720, không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### L04-F01 — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ, toán): hộp “Hai hướng giảm việc tính: dùng ngay giá trị mới trong cùng lượt; …” gợi rằng cập nhật tại chỗ giảm phép tính trong một lượt; thực tế nó tác động lên số lượt cần thiết.
- Quyết định: “Hai hướng giảm tổng việc tính: dùng ngay giá trị mới, thường giảm số lượt; chỉ cập nhật các trạng thái do một lịch chọn.” Chữ “thường” giữ đúng mức của Sutton–Barto §4.1, tr. 75 (cập nhật tại chỗ thường hội tụ nhanh hơn), không thành bảo đảm.
- Kiểm tra: 16:9 cao 636/720, không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### L04-F03 — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ, tải): trang dồn định nghĩa, đầu vào–đầu ra, ba bước, điều kiện hội tụ và ứng dụng; hai dòng cuối (điều kiện hội tụ và kết quả trên lưới) đứng rời nhau sát chân trang.
- Quyết định: gộp thành một hộp “Hội tụ: $V\to v_*$ nếu mọi trạng thái chưa kết thúc được cập nhật vô hạn lần. Trên lưới, lịch $c_4,c_3,c_2,c_1$ cho $\Delta_*(V)=0$ sau một lượt; mọi ô chọn đi phải.” Nội dung không đổi.
- Kiểm tra: 16:9 cao 615/720 (trước 635), không cờ đè chân trang, hai kích thước đạt; đã xem ảnh 16:9.

#### Hồ sơ outline.md và storyboard.md — Sửa theo rà mạch toàn bài

- Phát hiện (nhẹ): hồ sơ còn dùng “mô hình hai trạng thái”, lệch thuật ngữ “MDP hai trạng thái” trên mặt trang; storyboard ghi MT1–MT6 trong khi L04-A02 hiển thị bốn mục tiêu, ánh xạ chỉ có trong notes A02. Bảng tài sản còn ghi dp04-five-cell.svg dùng ở E08 dù E08 đã chuyển sang dp04-five-cell-plain.svg.
- Quyết định: thay thuật ngữ trong outline.md (14 chỗ) và storyboard.md (8 chỗ); thêm mục “Ánh xạ mục tiêu hiển thị và mục tiêu chi tiết” vào storyboard.md (bốn mục tiêu A02 → MT2–MT6 cùng trang kiểm tra; MT1 là năng lực đầu vào, kiểm tại A05); sửa dòng tài sản dp04-five-cell.svg thành L04-E06, F02–F03.
- Kiểm tra: grep không còn “mô hình hai trạng thái” trong hai hồ sơ; HTML không đổi.

## Bài thực hành: CartPole rời rạc hóa giải bằng quy hoạch động (2026-10-03)

### Phạm vi và quyết định

- Yêu cầu của người dùng: bài thực hành nối tiếp Bài 04 gồm dựng môi trường, đánh giá qua nhiều episode, huấn luyện bằng lặp chính sách và lặp giá trị trên CartPole đã rời rạc hóa; notebook mẫu có tính sư phạm, cuối bài có gợi mở cải tiến; notebook standalone (tự cài gói); thêm ô Markdown giải thích bằng công thức trong bài và chú thích code; gắn vào cột thứ ba của `2627-1/index.html`. Đây là yêu cầu trực tiếp nên ngoại lệ "không tự tạo notebook" của AGENTS.md được áp dụng.
- Sản phẩm: `2627-1/materials/lec-04/thuc-hanh-cartpole-quy-hoach-dong.ipynb` (79 ô trước khi thêm trực quan hóa, 96 ô sau đó; lưu kèm output; ô code đầu `%pip install -q "gymnasium>=1.0" numpy matplotlib`).
- Nguồn: Tạ Việt Cường, *Bài 04: Giải MDP*, tr. 35–37 (trạng thái $(x,\dot x,\theta,\dot\theta)$, chia 3, 3, 6, 6 khoảng thành 324 ô, cần mô hình chuyển hoặc mô phỏng để ước lượng xác suất chuyển, hạn chế của lượng tử hóa); ký hiệu và quy trình theo `materials/lec-04/lecture-note.md` (đánh giá chính sách bốn bước với $\eta$, $K$; lặp chính sách giải $(I-\gamma P_\pi)V=r_\pi$ với quy tắc giữ hòa; lặp giá trị trả $(V,\pi_V,\Delta)$ từ cùng một $V$; chặn $\Delta_*(V)/(1-\gamma)$); Sutton–Barto ấn bản 2 §4.1–4.4, tr. 74–84; Singh và Yee (1994), Machine Learning 16:227–233 cho chặn mất mát của chính sách tham lam.
- Lựa chọn thiết kế (công khai trong notebook): mô hình $(\hat p,\hat r)$ ước lượng bằng gán trạng thái đều trong ô, $M=200$ mẫu mỗi ô; $\gamma=0{,}99$, $\varepsilon=0{,}01$, $\eta=(1-\gamma)\varepsilon$; trạng thái kết thúc riêng $s_{\mathrm{term}}$; điểm cắt $\dot\theta$ chọn sau thử nghiệm sơ bộ, kết quả nhạy với hạt giống mô hình (mục 8.1 báo trung bình và độ lệch chuẩn trên 5 hạt giống).
- Index: thêm nhóm **Thực hành** cho mọi thẻ; Bài 4 có liên kết Colab (từ repo GitHub công khai, hoạt động sau khi push) và liên kết tải `.ipynb`; các bài khác ghi `Chưa có`. `material-index.css`: cột tài nguyên `minmax(500px, 1.2fr)`, thêm `.resource-links`, `.resource-alt`.

### Tác tử

| Vai trò | Loại | Mô hình | Effort | Ghi file |
|---|---|---|---|---|
| Điều phối, kiểm tra cuối, index | phiên chính | claude-opus-5-5 | high | `index.html`, `material-index.css`, nhật ký này |
| Soạn thảo, sau đó biên tập hai lượt | fork (Agent tool) | claude-opus-5-5 (kế thừa) | high | notebook |
| Rà soát học tăng cường và toán/thuật toán | fork | claude-opus-5-5 | high | không |
| Rà soát góc nhìn sinh viên, kiểm thử standalone | fork | claude-opus-5-5 | high | không |
| Rà soát sư phạm, mạch, văn phong (no-ai-slop Detect) | fork | claude-opus-5-5 | high | không |
| Rà soát lại toán | fork | claude-opus-5-5 | high | không |
| Rà soát lại mạch và văn phong (no-ai-slop Detect) | fork | claude-opus-5-5 | high | không |

Chỉ một tác tử ghi notebook tại mỗi thời điểm; các vai rà soát chạy song song, chỉ đọc.

### Phát hiện và quyết định (vòng rà soát 1)

| mức độ | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|
| nghiêm trọng | `policy_iteration` | Hết $I_{\max}$ trả chính sách chưa đánh giá với $V$ của chính sách cũ | Kiểm `i == I_max` trước khi nhận `pi_new`; thêm phép thử $I_{\max}=2$ | đã sửa |
| nghiêm trọng | mục 5, nhiệm vụ 8 | Coi entropy dương của $\hat p(\cdot\mid s,a)$ là không Markov | Định nghĩa không Markov qua phụ thuộc lịch sử; entropy chỉ đo phân tán; nhiệm vụ 8 thêm kiểm TV $\hat p(s'\mid s,a,s_{\text{trước}})$ với mốc hoán vị | đã sửa |
| nghiêm trọng | các hàm thuật toán | Tham số mặc định `P=P, R=R, gamma=GAMMA` làm phần mở rộng dùng nhầm mô hình cũ | Bắt buộc truyền `P, R, gamma`; thêm `build_tabular_mdp`, `run_pipeline`, mục "Quy trình làm lại" | đã sửa |
| trung bình | rời rạc hóa $\theta$ | Điểm cắt giữa bằng $2{,}78\cdot10^{-17}$, $\theta=0$ rơi vào $b_\theta=2$ | Điểm cắt tường minh, `assert` $b_\theta(0)=3$ | đã sửa |
| trung bình | mục 6, 7 | Dùng $v_\pi$ trước khi giải thích; thiếu tính tay từ $V_0=0$ | Thứ tự 6.1 $T_{\pi_0}$ tính tay → giải hệ → lặp có ngưỡng → $Q$ → giữ hòa → vòng lặp; 7.1 tính tay $V_1,V_2,V_3$ (cần $V_3$ vì bộ tích phân Euler cho cùng xác suất kết thúc ở hai hành động) | đã sửa |
| trung bình | mục 5 | Thiếu ví dụ nhỏ cho ước lượng mô hình | Ví dụ ô 130, $M=5$; nối với độ phủ 64/324 | đã sửa |
| trung bình | mục 4, 8 | Chưa công khai cách chọn điểm cắt, kết quả nhạy hạt giống | Công khai; 8.1 năm hạt giống mô hình | đã sửa |
| trung bình | mục 3, 8 | So sánh bằng khoảng tin cậy chồng nhau thay vì ghép cặp | `paired_difference`: $\bar d\pm1{,}96\,\mathrm{SE}(d)$ | đã sửa |
| trung bình | mục 8 | Thiếu nguồn sai lệch thống kê và phân phối trạng thái đầu; chiều tác động của cắt ngắn | Bốn nguồn, có số in ra | đã sửa |
| trung bình | ô cài đặt, bảng ký hiệu, tham chiếu chéo | Cảnh báo khởi động lại kernel; $\hat p$ so với $p$; "lượt"/"lượt quét"; tham chiếu phần 3 sai | Sửa theo đề xuất | đã sửa |
| nhẹ | nhiều ô | Lặp tại chỗ lệch một lượt; "rất ít"; viết tắt; hình mathtext; nhịp "Ô dưới"; nhiệm vụ Bài 05; trang Sutton–Barto; câu cơ chế vật lý | Sửa theo đề xuất | đã sửa |

Đề xuất không làm đúng nguyên văn: ghi "điểm cắt chọn với hạt giống 2026" bị thay bằng mô tả đúng thực tế của thử nghiệm sơ bộ (hạt giống mô hình 0–3, hạt giống đánh giá từ 1000).

### Phát hiện và quyết định (rà soát lại)

| mức độ | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|
| trung bình | 6.1, 6.4, 7 | Chuỗi đẳng thức đặt công thức với $p$ bằng công thức với $\hat p$ | Tách: công thức Bài 04, rồi "trên MDP ước lượng thay $p$ bằng $\hat p$" | đã sửa |
| trung bình | 7.5 | Ngưỡng phân biệt hành động sai | Ngưỡng $2\gamma\lVert V-v_*\rVert_\infty$ kèm lập luận và số in ra | đã sửa |
| trung bình | ví dụ 1×1×6×6 | Output 500/500 không diễn giải, dễ suy diễn sai | Ô diễn giải: một hạt giống, chạm trần, $x$ không kiểm soát | đã sửa |
| trung bình | 7.1/7.2 | Output tính tay nằm dưới mục quy trình | Tách ô, đối chiếu sau khi định nghĩa hàm | đã sửa |
| trung bình | Quy trình làm lại | Thiếu chính sách khởi tạo cỡ mới | Bổ sung `np.zeros(n, dtype=int)` và cách đánh giá | đã sửa |
| nhẹ | nhiều ô | Câu Markov; tầm nhìn hiệu dụng $e^{-1}$; "phá hòa" đụng nghĩa; bằng chứng lực đẩy; TD(0); số chiều tham số hóa; ví dụ thu dữ liệu có thăm dò; chú thích | Sửa theo đề xuất | đã sửa |

### Kiểm tra

- `no-ai-slop`: tác tử soạn dùng chế độ Edit và tự kiểm `eval.md` sau mỗi lượt (đạt); hai vai rà soát dùng Detect trên toàn bộ ô Markdown, các mẫu còn lại đã sửa. Phạm vi: mọi ô Markdown, lời giải trong `<details>`, chú thích code.
- Chạy: nbclient chạy hết 79 ô không lỗi, khoảng 33 giây; chạy lặp lại cho cùng số liệu (trừ số giây). Kiểm thử standalone trong venv mới chỉ có ipykernel/nbclient: ô `%pip` tự cài gymnasium 1.3.0, numpy 2.5.3, matplotlib 3.11.2, không cần khởi động lại kernel, 0 lỗi. Chưa chạy trên Colab.
- `nbformat.validate` đạt; công thức Markdown chỉ dùng `$...$` và `$$...$$`; đã xem hình chính sách, phần dư Bellman và boxplot.
- Index: Playwright Chromium 1600×900 và 390×844, cùng các độ rộng 901, 960, 1024, 1280: không lỗi console, không tài nguyên hỏng, không cuộn ngang; tệp `.ipynb` trả HTTP 200 từ server tại gốc repo.
- Kết quả chính (100 lượt, cùng tập hạt giống, gymnasium 1.3.0): ngẫu nhiên 22,5; theo dấu góc 43,6; lặp chính sách và lặp giá trị 343,4 (SE 9,2); hai chính sách trùng ở mọi ô.

### Bổ sung trực quan hóa chính sách

- Yêu cầu của người dùng: "thêm demo visualization trực tiếp trên notebook cho các policy sau khi đánh giá (phần 8)" và "trực quan hoá cả sau khi đánh giá các chính sách baseline (ngẫu nhiên và góc)".
- Thực hiện (tác tử biên tập, fork, claude-opus-5-5, high): mục 3.1 định nghĩa `record_episode`, `end_reason`, `plot_trajectories`, `draw_cartpole`, `cartpole_player`; ghi một lượt của hai chính sách tham chiếu trên hạt giống 10004, đồ thị $\theta(t)$, $x(t)$ với ngưỡng, trình phát hai ô. Mục 8.2 dùng lại các hàm cho bốn chính sách cùng hạt giống, thêm dải ảnh tĩnh và một **Câu hỏi:**. Phần 8 đánh số lại 8.1–8.3; nhiệm vụ 12 mới ở phần 10.
- Quyết định kỹ thuật: bản đầu dùng `FuncAnimation.to_jshtml` ở dpi 55 (notebook 2,22 MB), điều phối xem khung PNG thấy chữ và hình quá nhỏ; chuyển sang trình phát `<canvas>` vẽ từ mảng trạng thái (Phát/Dừng, thanh tua, tốc độ 0,25×–1×; 1× = 20 ms mỗi bước = $\tau$), không thêm phụ thuộc, không tải từ mạng, có dòng nhắc khi JavaScript không chạy. Notebook còn 0,55 MB. Không dùng `pygame`/`render_mode` để giữ notebook standalone; hướng này để ở nhiệm vụ 12.

| mức độ | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|
| trung bình | 8.2, lời giải | Khẳng định nguyên nhân xe trôi chưa kiểm chứng và gắn sai với nguồn sai lệch thứ ba | Viết thành hai giả thuyết (độ rộng khoảng $x$ 1,6 m, có in tỉ lệ tổ hợp đổi hành động theo $b_x$; tầm nhìn hiệu dụng của $\gamma=0{,}99$), dẫn tới nhiệm vụ 1 và 5 | đã sửa |
| nhẹ | 8.2, lời giải | "phần lớn" nhẹ hơn output 98/100 | Dẫn đúng output | đã sửa |
| nhẹ | 3.1 | Khẳng định chạy được trên Jupyter/Colab chưa kiểm; giọng giới thiệu | Viết có điều kiện, ghi mới kiểm trên Chromium; bỏ cụm quảng bá | đã sửa |
| nhẹ | `cartpole_player` | Trùng `id` khi hiển thị lại cùng dữ liệu | Bộ đếm tăng dần ghép md5 | đã sửa |
| nhẹ | nhiệm vụ 12 | `cell_label(s, CUTS)` dễ hiểu nhầm đối số | Ghi rõ chỉ số ô | đã sửa |

- Rà soát lại (fork, claude-opus-5-5, high, chỉ đọc, gộp vai toán và mạch cho sửa cục bộ): xác nhận hình học ($\theta>0$ nghiêng phải, cột dài `2*length`, hành động 1 đẩy phải), tái lập lượt bằng `assert` với phép đánh giá, lý do kết thúc, trình phát không lỗi console và không request mạng trên Playwright Chromium, hai trình phát độc lập, đánh số và tham chiếu chéo đúng; no-ai-slop Detect còn một cụm quảng bá, đã sửa.
- Kiểm tra cuối của điều phối: đã xem khung trình phát ở kích thước hiển thị, đồ thị $\theta(t)$/$x(t)$ và dải ảnh tĩnh; `nbformat.validate` đạt; 96 ô, không ô lỗi, không ô chưa chạy, không URL ngoài trong output; nbclient chạy khoảng 34 giây, output tất định trừ số giây; index vẫn đạt ở 1600×900 và 390×844. Chưa mở thử trên Jupyter hoặc Colab thật.

## Đợt sửa 2026-10-12 — Giai đoạn I: ghi chú bài giảng

### Tác tử và phạm vi

- Vai: tác tử soạn ghi chú bài giảng Bài 04 (viết tệp). Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high`, theo brief của điều phối viên; điều phối viên đối chiếu với lời gọi công cụ. Không commit.
- Tệp ghi: `2627-1/materials/lec-04/lecture-note.md` (viết lại toàn bộ); tạo mới `2627-1/img/lec-04/dp04-convergence-bound.svg`; mục này của `review-log.md`. Không sửa deck, `outline.md`, `storyboard.md`, SVG cũ, notebook, `index.html`.
- Căn cứ: `planning/quyet-dinh-chuan-2026-10-12.md` (mục 1–4, 6, 8), `planning/lec-04/revision-plan-2026-10-12.md` mục B, `AGENTS.md` các mục được giao, mẫu `materials/_templates/lecture-note.md`, sản phẩm mẫu `math-4-AI` Bài 07 (chỉ cách trình bày), deck hiện tại, ghi chú cũ, ô Markdown và output đã nhúng của notebook, `hw3.pdf`, `hw04.pdf`.

### Cấu trúc và số hiệu cuối cùng

- Mười một thành phần: tiêu đề; (giới thiệu bỏ, bài toán trung tâm nêu ở đầu Mục 1); Mục tiêu học tập; Kiến thức tiên quyết; Bảng ký hiệu (25 dòng); Bản đồ chủ đề (5 cốt lõi, 3 cầu nối, 4 bổ sung, 1 đọc thêm); Mục 1–5 ứng với mạch 2–6; Tình huống áp dụng và ứng dụng; Tóm tắt chương; Bài tập củng cố ba mức; Hướng dẫn đọc thêm và tài liệu tham khảo.
- `note-topic-id`: giữ `lec-04-part-01`…`-07`; mới `lec-04-part-08` (phần dư), `-09` (lặp chính sách), `-10` (lịch cập nhật, bất đồng bộ), `-11` (tồn tại chính sách tối ưu), `-12` (CartPole rời rạc hóa), `-13` (đọc thêm). `-06` chuyển từ "tính co và hội tụ" sang Mục 1.3; `-07` chuyển từ "chọn quy trình" sang Mục 5.3 (GPI và bảng so sánh).
- Bộ đếm chung 04.1–04.34: Định nghĩa 04.1 ($T_\pi$, lượt quét đồng bộ); Bổ đề 04.2 (đơn điệu); Định nghĩa 04.3 (chuẩn vô cùng, ánh xạ co); Mệnh đề 04.4 ($T_\pi$ co); Định lý 04.5 (điểm bất động trên $\mathbb R^n$, có chứng minh); Hệ quả 04.6 (nghiệm đánh giá chính sách, dạng ma trận); Định nghĩa 04.7 (phần dư); Hệ quả 04.8 (chặn theo phần dư); Thuật toán 04.9 (đánh giá đồng bộ có ngưỡng); Nhận xét 04.10; Định nghĩa 04.11 ($Q_V$); Định nghĩa 04.12 (tham lam, quy tắc phá hòa); Định lý 04.13 (cải thiện chính sách); Thuật toán 04.14 (cải thiện tham lam); Nhận xét 04.15; Định nghĩa 04.16 (chính sách ổn định); Thuật toán 04.17 (lặp chính sách); Mệnh đề 04.18 (dừng hữu hạn); Định nghĩa 04.19 ($v_*$, $q_*$, chính sách tối ưu, sup trên $\Pi$); Định lý 04.20 (chính sách ổn định thỏa Bellman tối ưu, tối ưu trên lớp dừng); Nhận xét 04.21; Định nghĩa 04.22 ($T_*$, $\Delta_*$); Bổ đề 04.23; Mệnh đề 04.24 ($T_*$ co); Định lý 04.25 (tồn tại chính sách tối ưu dừng xác định, $v_*$ điểm bất động duy nhất, kể cả so với chính sách phụ thuộc lịch sử); Hệ quả 04.26 (hội tụ hình học); Hệ quả 04.27 (chặn theo $\Delta_*$, $\theta=(1-\gamma)\kappa$); Thuật toán 04.28 (lặp giá trị); Nhận xét 04.29; Mệnh đề 04.30 (chi phí một lượt quét); Thuật toán 04.31 (lặp giá trị bất đồng bộ); Định lý 04.32 (hội tụ bất đồng bộ, có chứng minh); Định nghĩa 04.33 (GPI); Nhận xét 04.34.
- Ví dụ 04.1–04.18; Bài tập 04.1–04.6 trong các mục (trùng B08, C07, D06, E08, F06, G04 theo kế hoạch C), 04.7–04.9 ở Bài tập củng cố; Tình huống 04.1–04.3. Mỗi bài tập có `hint` và `solution`.
- Mỗi thuật toán có ví dụ tính tay đứng trước khối `algorithm`: 04.9 ← Ví dụ 04.2, 04.6; 04.14 ← Ví dụ 04.9; 04.17 ← Ví dụ 04.11; 04.28 ← Ví dụ 04.13; 04.31 ← Ví dụ 04.16.

### Sai khác so với kế hoạch B và lý do

| mức độ | vị trí | sai khác | lý do | trạng thái |
|---|---|---|---|---|
| — | toàn tệp | Bỏ bộ số riêng ($\gamma=0{,}5$, thưởng $(2,-1,5,10)$, lưới 24, chặn 64); dùng bộ số của deck và nguồn | Quyết định chung mục 6, 8 | đã làm |
| — | ký hiệu | Ngưỡng dừng $\theta$ (thay $\eta$ của deck và kế hoạch B6); sai số cho phép $\kappa$ (không dùng $\varepsilon$, dành cho chính sách $\varepsilon$-tham lam); góc cột CartPole $\phi$ (vì $\theta$ đã dành cho ngưỡng) | Quyết định chung mục 2; mỗi chữ một nghĩa. Deck, `dp04-cartpole-bins.svg` và notebook còn dùng $\eta$, $\varepsilon$, theta; Bảng ký hiệu nêu tương ứng. Giai đoạn II cần đổi deck sang $\theta$, $\kappa$ và quyết định nhãn góc trong SVG | cần điều phối viên xác nhận $\kappa$ |
| — | ký hiệu | Tên trạng thái, hành động viết chữ đứng: $\mathrm s_0,\mathrm s_1$, $\mathrm a,\mathrm b$, $\mathrm c_1..\mathrm c_5$, $\mathrm{trai},\mathrm{phai}$ | Quyết định chung mục 2; tránh trùng biến $a$, $s$ | giai đoạn II đồng bộ deck |
| — | Mục 1.3, 5.2 | Định lý Banach (04.5) và hội tụ bất đồng bộ (04.32) được chứng minh đầy đủ thay vì "ngoài phạm vi" | Có chứng minh sơ cấp gọn trên $\mathbb R^n$ và theo đoạn phủ; tránh nguồn chưa xác minh số trang | đã làm |
| — | Mục 2 | Thêm Thuật toán 04.14 (cải thiện tham lam) và Ví dụ 04.10 phần 2–3 (chính sách ngẫu nhiên đều, $v=(14,16)$, cải thiện tới $(\mathrm b,\mathrm b)$; số liệu sư phạm tự xây dựng) | Brief yêu cầu thuật toán cải thiện có ví dụ tính tay; minh họa giả thiết $\pi$ ngẫu nhiên của Định lý 04.13 | đã làm |
| — | Mục 1 | Ví dụ 04.7: Thuật toán 04.9 dừng ở $k=44$ với $\theta=0{,}01$; nối con số 44 của deck E01 với điều kiện dừng | Thống nhất ví dụ với thuật toán | đã làm |
| — | Mục 3–4 | Thứ tự theo deck: $v_*$ định nghĩa ở Mục 3 sau ví dụ ba vòng; Định lý 04.20 giới hạn ở lớp dừng, Định lý 04.25 mở rộng sang $\Pi$ | Kế hoạch B6 mục 2; tránh mở khái niệm bằng định nghĩa | đã làm |
| — | Tình huống | Thêm Tình huống 04.3 ($\gamma=1$ trên mô hình hai trạng thái) | Kế hoạch B4 cho phép; minh họa giả thiết $\gamma<1$ | đã làm |
| — | Bài tập củng cố | Ba bài 04.7–04.9 gộp hw3 bài 1–2, bài 5 và 3, bài 4 và 8 thay vì sáu bài | Giữ bộ đếm 04.10+ cho `exercises.md` theo kế hoạch C | đã làm |
| — | hình | Không còn dùng `two-state.svg`, `policy-evaluation.svg`, `gridworld.svg`, `convergence.svg`, `cartpole.svg` (cùng `bellman-choice.svg`, `dp-cycle.svg` vốn không dùng); vẽ mới `dp04-convergence-bound.svg` ($30\cdot0{,}9^k$ và sai số đo được, thang log, ngưỡng 0,1, $k=55$). Không xóa SVG cũ | Quyết định chung mục 8; xóa thuộc giai đoạn II | giai đoạn II quyết định |
| — | độ dài | 27 431 từ theo `wc` (khoảng 23 900 ngoài công thức), vượt mức thường 8 000–20 000 | Đủ tám bước cho năm khái niệm trọng tâm, chứng minh theo bước, ba tình huống; sản phẩm mẫu math-4-AI Bài 07 có 34 853 từ | ghi nhận |

### Giáo trình đã tham khảo theo mục (đối chiếu cách dẫn dắt, không dịch, không chép)

| Mục | Giáo trình và vị trí đã đọc | Điều học được |
|---|---|---|
| 1 | Sutton và Barto (2018), §4.1, tr. 74–76 (PDF tr. 96–98): đánh giá lặp, cập nhật kỳ vọng, cập nhật tại chỗ, Ví dụ 4.1 | Tên "expected update", "sweep"; gọi bài toán là dự đoán; tại chỗ là biến thể |
| 2 | Sutton và Barto (2018), §4.2, tr. 76–80 (PDF tr. 98–102), (4.6)–(4.9), định lý cải thiện tr. 78 | Thứ tự: thử một hành động rồi theo $\pi$ → định lý → tham lam; strict tại trạng thái |
| 3 | Sutton và Barto (2018), §4.3, tr. 80–82, Bài tập 4.4 (PDF tr. 104) | Lỗi không dừng khi không có quy tắc phá hòa |
| 4 | Sutton và Barto (2018), §4.4, tr. 82–84, (4.10) (PDF tr. 105–106); *Học máy thống kê* ch. 06, `sec_dynamic_progamming.tex`, tiểu mục "Thuật toán lặp giá trị" | Lặp giá trị là Bellman tối ưu biến thành quy tắc cập nhật; cách đọc $V_k$ là giá trị tối ưu $k$ bước, "nhìn về phía trước một bước" |
| 5 | Sutton và Barto (2018), §4.5, tr. 85–86 (PDF tr. 107–108), §4.6–4.7, tr. 86–88 | Phát biểu hội tụ bất đồng bộ khi mọi trạng thái xuất hiện vô hạn lần (tr. 85); Bertsekas và Tsitsiklis (1989) được dẫn ở phần ghi chú lịch sử chương 4, tr. 90 (đã sửa theo A3); GPI là khuôn mô tả |
| Tình huống | Bài thực hành CartPole (output đã nhúng); Sutton và Barto (2018), Ví dụ 4.1, tr. 76–77 | Số liệu "Trong thực hành"; trường hợp $\gamma=1$ cần điều kiện kết thúc |

Puterman (1994) §6.1–6.5, Bertsekas và Tsitsiklis (1989), Szepesvári (2010) không có bản trong kho: chỉ dẫn mục theo kế hoạch B5, không ghi trang; Szepesvári không được dẫn trong ghi chú.

### Số liệu đã tính lại (script trong scratchpad của phiên, Python thuần)

- Mô hình hai trạng thái, $\gamma=0{,}9$: $G$ cắt ngắn $3{,}71$; lượt quét $\pi_0$: $(1,2)$, $(1{,}9;2{,}9)$, $(2{,}71;3{,}71)$; $v_{\pi_0}=(10,11)$; sai số $10\cdot0{,}9^k$; $\Delta_{\pi_0}(V_k)=0{,}9^k$; dừng ở $k=44$ với $\theta=0{,}01$ ($0{,}9^{43}\approx0{,}0108$, $0{,}9^{44}\approx0{,}0097$); $q_{\pi_0}$: $10;9{,}9;11;12{,}9$; $v_{\pi_1}=(10,30)$; $q_{\pi_1}(\mathrm s_0,\cdot)=10;27$; $v_{(\mathrm b,\mathrm b)}=(27,30)$, $q$: $25{,}3;27;26{,}3;30$; $v_{(\mathrm b,\mathrm a)}\approx(9{,}47;10{,}53)$; ngẫu nhiên đều: một lượt $(0{,}5;2{,}5)$, $v=(14,16)$, $q$: $13{,}6;14{,}4;14{,}6;17{,}4$.
- Tính co: $U=(10,11)$, $V=0$: $T_{\pi_0}$ cho khoảng cách $9\le9{,}9$; $T_*$ cho $9{,}9=0{,}9\cdot11$.
- Lặp giá trị: $(1,3)$, $(2{,}7;5{,}7)$; sai số thật trùng $30\cdot0{,}9^k$ với mọi $k$; $\Delta_*(V_1)=2{,}7$, chặn 27; $k=55$ đầu tiên đạt sai số $\le0{,}1$ ($30\cdot0{,}9^{54}\approx0{,}101$); $V_{55}\approx(26{,}9087;29{,}9087)$, $\Delta\approx0{,}00913$; $T_*U=(27,30)$, $\Delta_*(U)=17$, chặn 170.
- Dãy năm ô: $V_1..V_4$ như bảng, $V_5=V_4$; $T_*V_4$: $3{,}122/4{,}58$, $3{,}122/6{,}2$, $4{,}58/8$, $6{,}2/10$; tại chỗ ngược: $V_4$ sau một lượt; xuôi: $(-1,-1,-1,10,0)$; trơn trượt (chỉ dùng ở exercises): $V_1=(-1,-1,-1,7{,}8,0)$, $V_2(\mathrm c_3)=4{,}436$.
- Bất đồng bộ chỉ $\mathrm s_0$: giới hạn $10$. $\gamma=1$: $V_k=(k,k+1)$.
- CartPole: $3\cdot3\cdot6\cdot6=324$; ô 130; $210\,600$ và $7\,776$ số hạng; $1+0{,}99\cdot0{,}565=1{,}55935$; $343{,}4/43{,}6\approx7{,}9$; $0{,}99^{500}/0{,}01\approx0{,}657$; $324-64=260$.

### Tự kiểm `no-ai-slop` (chế độ Edit) và `quill`

- Phạm vi: toàn bộ văn xuôi, khối định nghĩa, định lý, chứng minh, ví dụ, bài tập, lời giải, alt hình. Đối chiếu `eval.md`: đạt. Đã sửa: "thực sự cần", "chưa có lý do hiển nhiên", tương phản "không chỉ … mà", "Mục này xét" (tài liệu làm chủ ngữ), một câu bình luận "con số đáng ghi lại", câu hỏi trong đề bài đổi sang yêu cầu. Giữ các câu "đây chưa phải định nghĩa" theo yêu cầu bước trực giác của `AGENTS.md`. Một dấu gạch dài duy nhất ở tiêu đề.
- `quill` (Outline, Threads, Concept, Revise làm bảng kiểm, không tạo `quill.json`): mọi ký hiệu dùng sau khi được định nghĩa hoặc có trong Bảng ký hiệu; tham chiếu tiến (Định lý 04.25 từ Mục 3, Mục 5 từ Mục 1.2) nêu điều đang tạm chấp nhận; các "luồng" mở ở Mục 1 (44 lượt quét, $\gamma=1$, CartPole) được đóng ở Mục 4, Tình huống 04.3, Mục 5.4 và Tình huống 04.1–04.2; mỗi `##` mở bằng bài toán trên ví dụ xuyên suốt và kết bằng đoạn văn xuôi ba ý.

### Kết quả hai script

- `note_check.py`: bộ đếm chung 34, ví dụ 18, bài tập 9, không khoảng trống, không trùng, không khối lạ, không khối chưa đánh số; còn hai lần chữ "trang chiếu" trong Bản đồ chủ đề theo mẫu.
- `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html`: 1600×900 và 390×844, 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài, không tràn trang. Đo thêm: ở 1600×900 không công thức nào tràn khung; ở 390×844 các công thức dài cuộn ngang trong khối như ghi chú Bài 05 đã công bố.

### Giới hạn còn lại

- Kết quả Bài 03 được dẫn bằng "ghi chú Bài 03, Mục k" theo cấu trúc 5 mục trong kế hoạch Bài 03 (Mục 1 Markov và mô hình, 2 lợi tức, 3 chính sách và hàm giá trị, 4 Bellman kỳ vọng, 5 đánh giá bằng hệ tuyến tính); đợt đồng bộ sau cần thay bằng số hiệu `03.k` và kiểm lại số mục khi ghi chú Bài 03 mới hoàn tất.
- Các chỗ đề nghị tác tử rà toán soi kỹ: Bước 3–5 của chứng minh Định lý 04.25 (điều kiện hóa theo lịch sử, đổi giới hạn và kỳ vọng); phản ví dụ $F(V)=V+e^{-V}$ trên $[0,\infty)$ sau Định lý 04.5; Định lý 04.32 và phát biểu điều kiện dừng của Thuật toán 04.31; lời giải Bài tập 04.9(c) về trạng thái liên tục.
- Mục Puterman, Bertsekas và Tsitsiklis chưa xác minh trên bản sách.

### Rà soát vòng 1 và sửa (giai đoạn I)

- Hai báo cáo chỉ đọc: vai A (toán, thuật toán; 0 nghiêm trọng, 5 trung bình, 10 nhẹ) và vai B (mạch viết, chuẩn giáo trình, văn phong, `no-ai-slop` Detect; 2 nghiêm trọng, 16 trung bình, 15 nhẹ). Quyết định của điều phối viên: sửa toàn bộ A1–A15, B1–B33; chấp nhận $\theta$, $\kappa$, $\phi$; đổi $P(s'\mid s,a)$, $\bar r$ thành $p(s'\mid s,a)$, $r(s,a)$; thực hiện 13 mục cắt của vai B và bảng trùng lặp của vai A; đích dưới 25 000 từ.
- Tác tử sửa: chính tác tử soạn (Opus 5.5, `high`), tiếp tục cùng phiên. Không commit.
- Số từ theo `wc`: trước 27 464, sau 24 991.

| mã | mức độ | vị trí | xử lý | trạng thái |
|---|---|---|---|---|
| A1 | trung bình | sau Định lý 04.5 | Thay $V+e^{-V}$ trên $[0,\infty)$ bằng $F(V)=\sqrt{V^2+1}$ trên $\mathbb R$, có công thức tỉ lệ giảm và lý do không có điểm bất động | đã sửa |
| A2 | trung bình | mở Mục 5 | "chỉ thay đổi đúng một ô" → "chỉ đưa ảnh hưởng của phần thưởng 10 lùi thêm một ô" | đã sửa |
| A3 | trung bình | sau Nhận xét 04.33; Tài liệu tham khảo; review-log | Sutton và Barto §4.5, tr. 85 phát biểu kết quả; ghi chú lịch sử tr. 90 dẫn Bertsekas và Tsitsiklis (1989) | đã sửa |
| A4 | trung bình | Tình huống 04.2 | Viết lại vi phạm Markov theo phân phối ô kế tiếp phụ thuộc vị trí trong ô và lịch sử | đã sửa |
| A5 | trung bình | Thuật toán 04.31, điều kiện dừng | Thêm dòng $\Delta_*(V)\le(1+\gamma)\lVert V-v_*\rVert_\infty$ có căn cứ; tách trường hợp $K=\infty$ và $K$ hữu hạn | đã sửa |
| A6 | nhẹ | Định lý 04.25, Bước 5 | Thay định lý hội tụ bị chặn bằng chặn đuôi $\gamma^NR_{\max}/(1-\gamma)$ | đã sửa |
| A7 | nhẹ | Định lý 04.25, Bước 3 | Thêm câu: $\mathbb E_\pi$, $\Pr$ có điều kiện $S_0=s$ | đã sửa |
| A8 | nhẹ | Bảng ký hiệu, Thuật toán 04.9, Mục 5.1, Nhận xét 04.30 | $p(s'\mid s,a)$, $r(s,a)$ theo quyết định chung | đã sửa |
| A9 | nhẹ | Đọc thêm | $m\to\ell$; "trùng với lặp giá trị" | đã sửa |
| A10 | nhẹ | Thuật toán 04.31, Định lý 04.32 | Lịch $\sigma_0,\sigma_1,\dots$ | đã sửa |
| A11 | nhẹ | Nhận xét 04.33 | Câu về trạng thái bị bỏ qua viết có điều kiện, dẫn Bài tập 04.5 | đã sửa |
| A12 | nhẹ | Định nghĩa 04.1 | $\gamma\in[0,1]$; kết quả hội tụ giữ $\gamma<1$ | đã sửa |
| A13 | nhẹ | Nhận xét 04.29 | Thu hẹp thành "không là giá trị của chính sách xác định nào" | đã sửa |
| A14 | nhẹ | Bài tập 04.9(c) | Ba chỗ dùng tính hữu hạn thành danh sách, thêm ý tổng thành tích phân; ý đo được và không gian hàm ghi "ngoài phạm vi học phần" | đã sửa |
| A15 | nhẹ | "Trong thực hành" Mục 4.4 | Thêm $\Delta_*(V_k)\le\gamma^k\Delta_*(V_0)$ và $\theta=(1-\gamma)\cdot0{,}01$ theo từng $\gamma$ | đã sửa |
| B1 | nghiêm trọng | mở Mục 5 | Như A2 | đã sửa |
| B2 | nghiêm trọng | Mục 3.3 | Thêm đoạn trực giác trước Định nghĩa 04.19: so từng trạng thái, bốn chính sách xác định, chính sách nhớ lịch sử; chuyển phần đối chiếu bốn chính sách từ Ví dụ 04.12 lên đây | đã sửa |
| B3 | trung bình | Kiến thức tiên quyết | Bỏ câu quy trình; thay bằng câu quy ước cách dẫn | đã sửa |
| B4 | trung bình | sau Định lý 04.13 | "$1$ và $0$ tại $\mathrm s_0$; $2$ và $3$ tại $\mathrm s_1$"; giải tại chỗ $(27,30)$, $(10,30)$ | đã sửa |
| B5 | trung bình | sau Định lý 04.13 | Phản ví dụ bỏ (2.2): $(\mathrm b,\mathrm a)$ với $(9{,}47;10{,}53)<(10,11)$ | đã sửa |
| B6 | trung bình | "Trong thực hành" Mục 2 | Giải thích "chính sách theo dấu góc" tại chỗ | đã sửa |
| B7 | trung bình | sau Định lý 04.25 | Bỏ khẳng định quá mức; "Tình huống 04.2 xét hệ quả của việc mất tính Markov" | đã sửa |
| B8 | trung bình | Định lý 04.25, Bước 5 | Như A6 | đã sửa |
| B9 | trung bình | Mục 5.3 | Thêm đoạn đọc hình GPI và câu "chưa phải định nghĩa"; bỏ "kéo về hai phía" | đã sửa |
| B10 | trung bình | Đọc thêm | Như A9 | đã sửa |
| B11 | trung bình | Ví dụ 04.14, 04.16 | Ví dụ 04.14 chỉ kiểm $\mathrm c_1$ bằng lợi tức đi phải; Ví dụ 04.16 tự tính $T_*$ tại $\mathrm c_1$; đoạn sau hình chính sách trỏ Bài tập 04.4 | đã sửa |
| B12 | trung bình | Thuật toán 04.31 | Như A5 | đã sửa |
| B13 | trung bình | Định lý 04.5 Bước 2; Định lý 04.13 Bước 2; Định lý 04.32 Bước 2 | Đặt `aligned` có căn cứ cột phải; Định lý 04.5 Bước 2 gộp thành một chuỗi `aligned` | đã sửa |
| B14 | trung bình | quy ước sau Bảng ký hiệu; đọc (1.1); sau (3.1); sau Định nghĩa 04.22; "Trong thực hành" 4.4; Bài tập 04.9(c) | Tách đoạn, danh sách | đã sửa |
| B15 | trung bình | Mục 5.2 | Thêm Nhận xét 04.33 (lượt quét tại chỗ là trường hợp riêng; lượng thay đổi khác phần dư; vai trò "vô hạn lần"); câu dẫn trước Định lý 04.32 nêu Mệnh đề 04.24 và Định lý 04.25(a) | đã sửa |
| B16 | trung bình | Bài tập 04.9(c) | Như A14 | đã sửa |
| B17 | trung bình | ranh giới Mục 1/2, 2/3, 3/4, 4/5 | Ý thứ ba của đoạn kết còn một mệnh đề; số liệu giữ ở đoạn mở mục sau | đã sửa |
| B18 | trung bình | toàn tệp | 27 464 → 24 991 từ | đã sửa |
| B19 | nhẹ | mở Mục 1, Tóm tắt, sau Ví dụ 04.5, đoạn kết các mục, "Trong thực hành" 4.4, 5.2 | Bỏ tài liệu/mục làm chủ ngữ ("Bài toán của chương là…", "Chúng ta xuất phát…", "trong Mục N, chúng ta…", "Một lần chạy đã nhúng…") | đã sửa |
| B20 | nhẹ | Kiến thức tiên quyết; mở Mục 1 | Gọi tên $P_\pi$, $r_\pi$; "(Định nghĩa 04.3)" | đã sửa |
| B21 | nhẹ | Bảng ký hiệu; Thuật toán 04.31 | Thêm $d$; lịch $\sigma_j$ | đã sửa |
| B22 | nhẹ | mở Mục 4 | Dùng $V_1=(1,2)$: $1{,}9>1{,}8$, $4{,}8>2{,}9$ cho $(\mathrm a,\mathrm b)$ | đã sửa |
| B23 | nhẹ | Ví dụ 04.6, sau Định nghĩa 04.22, sau hình dãy năm ô, trước Định nghĩa 04.19, sau Ví dụ 04.10 | Bỏ "không phải ngẫu nhiên", "Một lưu ý…:", "cho thấy một điều mà…", "rất mạnh:", "hứa" | đã sửa |
| B24 | nhẹ | trước Thuật toán 04.9, 04.14, 04.28, 04.31 | Đổi cấu trúc câu dẫn bốn chỗ; giữ một chỗ trước Thuật toán 04.17 | đã sửa |
| B25 | nhẹ | "Trong thực hành" 4.4 | Như A15 | đã sửa |
| B26 | nhẹ | "Trong thực hành" 1.3; Tình huống 04.1 | Nêu ba trục của mảng; thay câu về hình bằng số kiểm được ($14/36$ ô) | đã sửa |
| B27 | nhẹ | mở Mục 5.4 | Tách câu, bỏ ngoặc lồng | đã sửa |
| B28 | nhẹ | Mệnh đề 04.24 Bước 3; Bổ đề 04.23 | Thêm nhãn bước và căn cứ dòng cuối | đã sửa |
| B29 | nhẹ | Ví dụ 04.1; Ví dụ 04.18; Bài tập 04.5 | Kiểm tra lại bằng phép tính khác | đã sửa |
| B30 | nhẹ | mở Bài tập củng cố | Bỏ "khi được công bố" và số hiệu chưa tồn tại | đã sửa |
| B31 | nhẹ | sau Định lý 04.5 | Như A1 | đã sửa |
| B32 | nhẹ | Mục tiêu 1; Bài tập 04.7 | Bài tập 04.7(a) đòi giải hệ Bellman của $\pi_1$; Mục tiêu 1 dẫn thêm 04.7 | đã sửa |
| B33 | nhẹ | sau Định lý 04.13, 04.20, 04.25 | "Bỏ $\gamma<1$" trỏ tới đoạn sau Ví dụ 04.5 (thay Tình huống 04.3) | đã sửa |

Không bác bỏ phát hiện nào.

**Cắt theo bảng của vai B và vai A.** Bản đồ chủ đề rút thành hai dòng mỗi chủ đề, giữ đủ trường của mẫu; câu nguồn sau Bảng ký hiệu rút; chứng minh Định lý 04.5 gộp Bước 2–4 cũ; Hệ quả 04.6(c) dẫn lại Bài 03, Mục 5 thay cho chứng minh khả nghịch qua tính co, bỏ phần dạng ma trận lặp ở Ví dụ 04.5; Ví dụ 04.10 bỏ phần 2–3; Tình huống 04.3 thay bằng đoạn ngắn sau Ví dụ 04.5 ($V_k=(k,k+1)$, mọi lợi tức vô hạn, $T_{\pi_0}(V+c\mathbf 1)=T_{\pi_0}V+c\mathbf 1$, cần giả thiết thay thế); Ví dụ 04.18 bỏ lượt quét thứ ba; các đoạn "Trong thực hành" bỏ câu lặp, bỏ dãy $\gamma\in\{0{,}95;0{,}995\}$, bỏ hẳn đoạn ở cuối Mục 5.4; cảnh báo "hết ngân sách" giữ ở Nhận xét 04.10 và Tóm tắt; Mệnh đề 04.30 đổi thành Nhận xét 04.30 không chứng minh; phản ví dụ $V=(0,0)$ giữ đầy đủ ở Mục 2.2 và Bài tập 04.3, các chỗ khác chỉ trỏ tới; Ví dụ 04.12 bỏ dòng đối chiếu bốn chính sách (chuyển lên trước Định nghĩa 04.19); Tình huống 04.1 phần "Áp dụng" trỏ tới các đoạn "Trong thực hành"; đoạn tóm tắt chương rút còn sáu câu.

**Chuyển cho `exercises.md` (giai đoạn III).** Ví dụ 04.10 cũ, phần 2–3 (số liệu sư phạm tự xây dựng): chính sách ngẫu nhiên đều trên mô hình hai trạng thái có $v_{\pi_u}=(14,16)$ (hệ $x=0{,}5+0{,}45x+0{,}45y$, $y=2{,}5+0{,}45x+0{,}45y$); giá trị nhìn trước $13{,}6$; $14{,}4$; $14{,}6$; $17{,}4$; một bước cải thiện cho $(\mathrm b,\mathrm b)$ với (2.2) nghiêm ngặt tại cả hai trạng thái. Có thể dùng làm bài tính toán về Định lý 04.13 với chính sách ngẫu nhiên. Tình huống 04.3 cũ ($\gamma=1$) có thể thành bài vận dụng ngắn.

**Số hiệu sau khi sửa** (thay danh sách trong mục trên ở các chỗ khác nhau): 04.1–04.29 giữ nguyên; Nhận xét 04.30 (chi phí một lượt quét, trước là Mệnh đề 04.30); Thuật toán 04.31; Định lý 04.32; Nhận xét 04.33 (mới: lịch cập nhật, phần dư và điều kiện "vô hạn lần"); Định nghĩa 04.34 (GPI, trước là 04.33); Nhận xét 04.35 (giới hạn của chứng nhận trên mô hình gộp, trước là 04.34). Ví dụ 04.1–04.18 giữ số hiệu (Ví dụ 04.10 chỉ còn phần đánh giá lại $\pi_1$). Bài tập 04.1–04.9 giữ số hiệu. Tình huống còn 04.1–04.2.

**Độ dài.** 24 991 từ theo `wc`, vượt mức thường 20 000. Lý do: năm khái niệm trọng tâm đi đủ tám bước, năm thuật toán đều có ví dụ tính tay và khối `algorithm` đầy đủ, sáu chứng minh chia bước được giữ đầy đủ theo yêu cầu "định lý có chứng minh", và chín bài tập có lời giải; các phần còn lại đã cắt theo hai bảng cắt.

**Kết quả hai script sau sửa.** `note_check.py`: bộ đếm chung 35, ví dụ 18, bài tập 9, không khoảng trống, không trùng, không khối lạ; hai chữ "trang chiếu" trong Bản đồ chủ đề theo mẫu. `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html`: 1600×900 và 390×844, 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài; ở 1600×900 không công thức nào tràn khung. `git diff --check` sạch.

**Tự kiểm `no-ai-slop` sau sửa.** Đoạn mới và đoạn viết lại đối chiếu `eval.md`: đạt; không còn tương phản "không phải… mà là" trong văn xuôi mới, không còn mục làm chủ ngữ ở các chỗ B19 nêu.

### Rà lại vòng 2 và sửa (giai đoạn I)

- Hai tác tử rà lại chỉ đọc, Opus 5.5, mức `high`: vai A (toán; 1 trung bình, 7 nhẹ) và vai B (mạch viết, `no-ai-slop` Detect; 4 trung bình R1–R4, 11 nhẹ R5–R15). Không còn phát hiện chặn bàn giao hay nghiêm trọng. Tác tử soạn sửa toàn bộ theo quyết định của điều phối viên; không commit.
- Số từ theo `wc`: trước 24 991, sau 24 994 (phần thêm R2, R3, R4, R7, R9, R10 được bù bằng các câu rút gọn trong Ví dụ 04.1, 04.3, 04.6, 04.10, 04.13, 04.14, Tình huống 04.1, Ứng dụng, Tài liệu tham khảo).

| mã | mức độ | vị trí | xử lý | trạng thái |
|---|---|---|---|---|
| A-1 / R1 | trung bình | Đọc thêm, gạch "Trường hợp không chiết khấu" | "Tình huống 04.3" → "đoạn sau Ví dụ 04.5" | đã sửa |
| A-2 | nhẹ | đoạn sau Ví dụ 04.5 | $V_k=(k,k+1)$ với $k\ge1$; thêm "mọi phần thưởng không âm" | đã sửa |
| A-3 / R6 | nhẹ | Bài tập 04.9(c) | Gợi ý đổi thành ba ý khớp lời giải (đếm chính sách, tổng theo $s'$, vectơ hữu hạn chiều); lời giải thêm "Định lý 04.25, Bước 2 vẫn đúng vì tập hành động hữu hạn" | đã sửa |
| A-4 | nhẹ | Thuật toán 04.31, điều kiện dừng | Thêm "Gọi $V_j$ là bảng sau $j$ bước cập nhật" | đã sửa |
| A-5 | nhẹ | Nhận xét 04.33, gạch 1 | "Lượt quét tại chỗ của lặp giá trị là trường hợp riêng…" | đã sửa |
| A-6 | nhẹ | Đọc thêm, lặp chính sách cải biên | "$\ell=1$ trùng với lặp giá trị từ vòng thứ hai" | đã sửa |
| A-7 | nhẹ | tương ứng ký hiệu sau Bảng ký hiệu | $R(s,a,s')$ là phần thưởng của một chuyển, $r(s,a)=\sum_{s'}p(s'\mid s,a)R(s,a,s')$ | đã sửa |
| A-8 | nhẹ | Ví dụ 04.16, kiểm tra lại | Thêm "(ba ô còn lại: Bài tập 04.4)" | đã sửa |
| R2 | trung bình | Ví dụ 04.10, Ví dụ 04.16(ii), Bài tập 04.6 | Chép đủ dữ kiện mô hình hai trạng thái và dãy năm ô vào khối | đã sửa |
| R3 | trung bình | đoạn sau Ví dụ 04.5 | Câu mở và danh sách "Bỏ $\gamma<1$: …" / "Bỏ chính sách cố định: …"; "thôi co" → "không còn co"; kèm A-2 | đã sửa |
| R4 | trung bình | "Trong thực hành" Mục 1.3, 1.4, 2.2 | 1.3 thêm mệnh đề: bảo đảm thuộc MDP 324 ô ước lượng, khoảng cách tới CartPole ở Mục 5.4; 1.4 và 2.2 thêm "trên MDP ước lượng" | đã sửa |
| R5 | nhẹ | đoạn sau bảng GPI | Bỏ suy luận lặp "đứng yên ⇒ $v_*$", giữ một mệnh đề nối | đã sửa |
| R7 | nhẹ | đoạn kết Mục 5 | Thêm mệnh đề: hai tình huống ở mục sau đo khoảng cách trên CartPole | đã sửa |
| R8 | nhẹ | Ví dụ 04.18, kiểm tra lại | Bỏ câu không có số liệu đỡ | đã sửa |
| R9 | nhẹ | Ví dụ 04.12 | Chép bốn giá trị chính sách vào Dữ kiện; kiểm tra lại dựa trên chúng | đã sửa |
| R10 | nhẹ | sau Thuật toán 04.17 | Thêm: nhãn "chưa chứng nhận" nghĩa là chính sách có thể còn cải thiện được | đã sửa |
| R11 | nhẹ | sau Ví dụ 04.12, gạch "Bỏ giá trị chính xác" | Trỏ thêm "phản ví dụ sau Định lý 04.13" | đã sửa |
| R12 | nhẹ | mở Mục 2 | "Ở Mục 1, ta có…" | đã sửa |
| R13 | nhẹ | Định lý 04.13, Bước 4 | Chuỗi đặt trong `aligned` với căn cứ Bổ đề 04.2 / Bước 1 / (2.2) | đã sửa |
| R14 | nhẹ | Bản đồ chủ đề | "công thức (4.6) của Sutton và Barto" | đã sửa |
| R15 | nhẹ | sau Định nghĩa 04.22 | "vì $V_1$ không là giá trị của chính sách xác định nào (Nhận xét 04.29)" | đã sửa |

Không bác bỏ phát hiện nào. Số hiệu không đổi so với vòng 1 (bộ đếm chung 04.1–04.35, Ví dụ 04.1–04.18, Bài tập 04.1–04.9, Tình huống 04.1–04.2).

**Kết quả kiểm tra.** `note_check.py`: bộ đếm chung 35, ví dụ 18, bài tập 9, không khoảng trống, không trùng, không khối lạ. `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html`: 1600×900 và 390×844, 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài; ở 1600×900 không công thức nào tràn khung. `git diff --check` sạch. Không còn chuỗi "Tình huống 04.3" hay "thôi co" trong ghi chú.

**`no-ai-slop` (Edit) trên phần sửa.** Đối chiếu `eval.md`: đạt. Đoạn $\gamma=1$ tách thành danh sách theo giả thiết; không thêm tương phản "không phải… mà", câu hỏi tu từ hay mục làm chủ ngữ.

## Đợt sửa 2026-10-12 — Giai đoạn II: bộ trang chiếu

### Tác tử và phạm vi

- Vai: tác tử soạn sửa deck Bài 04 (viết tệp), theo `scratchpad/brief_deck_writer.md`. Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` (theo lời gọi của điều phối viên; điều phối viên đối chiếu với lời gọi công cụ). Không commit.
- Tệp ghi: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` (viết lại toàn bộ thân deck, giữ phần đầu, chân trang, cấu hình RevealJS và plugin cục bộ); `planning/lec-04/outline.md`, `storyboard.md` (viết lại); mục này của `review-log.md`; tiêu đề `<title>` trong ba SVG (`dp04-two-state.svg`: "Mô hình hai trạng thái"; `dp04-five-cell.svg`, `dp04-five-cell-plain.svg`: "Dãy năm ô…"). Không sửa `lecture-note.md`, `lecture-slide.css`, `index.html`, notebook, tệp của bài khác.
- Căn cứ: quyết định chung `planning/quyet-dinh-chuan-2026-10-12.md`; kế hoạch `revision-plan-2026-10-12.md` mục A, D; `AGENTS.md` các mục được giao; ghi chú bài giảng đã commit (`36e8a5b`); deck mẫu `math-4-AI` Bài 07 (chỉ cấu trúc). Kỹ năng `no-ai-slop` nạp bằng công cụ `Skill`, chế độ Edit; `quill` dùng phần Outline, Threads, Concept, Revise làm bảng kiểm, không tạo `quill.json`.

### Kết quả chính

- 7 mạch (giữ theo A1); 45 → 76 trang; 6 trang tiêu đề mạch L04-B00…G00 với `id="mach-2"`…`mach-7`, số trong `span.strand-number` khớp trang "Nội dung" và `#/N` (kiểm bằng trình duyệt).
- Mạch mở đầu: bìa có câu luận đề, "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội", "Năm học 2026–2027, học kỳ 1", không tên giảng viên → Tiên quyết và quy ước → Mục tiêu học tập → Nội dung → Vấn đề trung tâm → Cấu trúc một phép cập nhật quy hoạch động → ví dụ xuyên suốt → bài tập lợi tức.
- Mạch kết luận: tiêu đề "Tổng kết và chuyển tiếp"; bảng tổng kết (2 trang, 6 hàng); bảng khung chung; bảng hội tụ; bài tập tổng hợp có lời giải trên mặt trang; trả lời vấn đề trung tâm có dòng "Nguồn:"; Câu hỏi tự kiểm tra (4 câu); bài tự làm dãy năm ô trơn trượt; Bài tập về nhà và tài liệu đọc với bảng `Mạch | Bài tập`, "Tài liệu đọc:", liên kết viewer ghi chú, "Bài tập: chưa có", dòng nối Bài 05.
- Ký hiệu theo ghi chú: $\mathrm s_0,\mathrm s_1$, $\mathrm a,\mathrm b$, $\mathrm c_k$, $\mathrm{trai}$, $\mathrm{phai}$ chữ đứng; ngưỡng $\theta$, sai số cho phép $\kappa$, góc cột $\phi$; "lợi tức", "lượt quét", "quy tắc phá hòa", "mô hình hai trạng thái", "dãy năm ô", "dãy năm ô trơn trượt", "CartPole rời rạc hóa". Số hiệu kết quả của ghi chú dẫn tối đa một lần mỗi trang.
- Mỗi cụm khái niệm có một bài tập với "Lời giải:" trên mặt trang: B08b (04.1), C07b (04.2), D06b (04.3), E08b (04.4), F06b (04.5), G04b (04.6); A05 có lời giải dạng fragment. Mọi lời giải cùng kết quả với ghi chú.

### Bảng mã trang cũ → mới

| Trang cũ | Trang mới | Quyết định |
|---|---|---|
| A01 | A01 | sửa |
| A02 | A02, A02b | tách |
| A03 | A01b, A03, A03b | tách |
| A04, A05 | A04, A05 | sửa |
| B01–B04 | B01–B04 | sửa |
| B05 | B05 (phần dư), B05b (thuật toán) | tách |
| B06 | B06 (tính co), B06c (hội tụ), B06b (chặn phần dư) | tách |
| B07 | B07 | sửa |
| B08 | B08, B08b | tách |
| C01 | C01 (công thức chuyển sang C03) | tách |
| C02, C03, C05, C06 | giữ mã | sửa |
| C04 | C04, C04b | tách |
| C07 | C07, C07b | tách |
| D01, D03, D05 | giữ mã | sửa |
| D02 | D02, D02b | tách |
| D04 | D04 (giá trị tối ưu), D04b (Bellman tối ưu) | tách |
| D06 | D06, D06b | tách |
| E01 | E01, E01b | tách |
| E02, E03, E04, E05, E07 | giữ mã | sửa |
| E05 | E05; thêm E03b (tính co $T_*$), E05b (tồn tại chính sách tối ưu) | tách, thêm |
| E06 | E06, E06b | tách |
| E08 | E08, E08b | tách |
| F01, F02, F04, F05 | giữ mã; thêm F05b | sửa, thêm |
| F03 | F03, F03b | tách |
| F06 | F06, F06b | tách |
| G01 | G01, G01b | tách |
| G02 | G02, G02b | tách |
| G03, G05 | giữ mã | sửa |
| G04 | G04, G04b | tách |
| — | B00, C00, D00, E00, F00, G00 (tiêu đề mạch); G06, G07 | thêm |

Không bỏ trang cũ nào. 31 trang thêm.

### Sai lệch so với kế hoạch A và lý do

| Vị trí | Kế hoạch A | Đã làm | Lý do |
|---|---|---|---|
| Mạch 2, thứ tự | B05 phần dư và B05b thuật toán đứng trước B06 tính co | Thứ tự: B04 → B06 tính co → B06c hội tụ → B07 giá trị chính xác → B05 phần dư → B06b chặn → B05b thuật toán | Theo thứ tự Mục 1.3–1.4 của ghi chú đã commit (Mệnh đề 04.4, Hệ quả 04.6, Ví dụ 04.5 trước Định nghĩa 04.7) |
| B06c, E03b, E05b | Không có trang riêng | Thêm | Một kết quả mỗi trang: Hệ quả 04.6, Mệnh đề 04.24 và Định lý 04.25 là kết quả riêng của ghi chú; Định lý 04.25 trả lời phần "so với mọi chính sách" của vấn đề trung tâm |
| D04b | Trang "Chứng minh: tính tối ưu của chính sách ổn định" riêng | Gộp thành dòng "Chứng minh." trên D04b, các bước trong ghi chú diễn giả | Giữ số trang; chứng minh gói trong một dòng theo mẫu trang kết quả |
| F05b | Không có | Thêm trang ứng dụng Tình huống 04.1–04.2 | Kế hoạch A4 (KN7) đòi bước ứng dụng nối số liệu notebook; quyết định chung mục 6 |
| G01 | Một bảng sáu hàng, tách nếu vượt | Tách G01, G01b | Bảng sáu hàng vượt sáu dòng |
| G05 | Bảng `Mạch \| Bài tập` từng mạch | Hai hàng gộp mạch 2–4 và 5–7, ba cột (Mạch, Bài tập trong ghi chú, Tệp bài tập) | Giữ ≤ 6 dòng khi thêm "Tài liệu đọc:", liên kết viewer và dòng nối Bài 05; số hiệu 04.10–04.15 là dự kiến theo kế hoạch C |
| A02b | Thêm dòng "Đọc trước" | Dòng này nằm trong ghi chú diễn giả | Bảy dòng mạch đã là ngoại lệ 7 dòng |
| Ký hiệu | $\eta=(1-\gamma)\varepsilon$, "quy tắc giữ hòa" (A1–A3) | $\theta=(1-\gamma)\kappa$, "quy tắc phá hòa" | Quyết định chung mục 1–2 và ghi chú đã commit |
| Tiêu đề có công thức | "Bài tập: lợi tức từ $s_1$", "Ví dụ: hai nhánh tại $s_1$", "Bài tập: cải thiện từ $\pi_1$" | "Bài tập: lợi tức của chính sách ban đầu", "Ví dụ: hai nhánh hành động", "Bài tập: lần cải thiện thứ hai"; B06 "Tính co của toán tử đánh giá", E03b "Tính co của toán tử tối ưu", C01 "Đổi hành động tại một trạng thái" | Chủ đề `white` đặt `text-transform: uppercase` cho `h2`; kiểm trình duyệt cho thấy $\mathrm s_1$ hiện thành "S1" và $\pi$ thành "Π" |
| E06b | "Diễn giải: $V_5=V_4$ nên $V_4=v_*$" | Kết luận này để cho Bài tập 04.4 (E08/E08b) | Tránh lộ lời giải trước bài tập |
| Mục tiêu A02 | Năm mục tiêu với sản phẩm 04.1–04.5 và Tình huống | Năm mục tiêu với 04.1–04.5; Tình huống ghi trong ghi chú diễn giả | Trần 80 âm tiết |

### Mật độ (đo bằng `scratchpad/density.py`)

| | Trước | Sau |
|---|---:|---:|
| Số trang | 45 | 76 |
| Dòng có cờ "VƯỢT" | 33 | 3 (A02 79/80, A02b 7 dòng, G02b 73/80; ngoại lệ ghi trong storyboard) |
| Trang trên 60 âm tiết | 15 | 2 (A02, G02b; cả hai là loại trần 80) |
| Trang trên 40 âm tiết | 38 | 55 (đều ≤ 60, trừ hai trang trên) |
| Trang trên 1,5 lần trần | 4 (E01 123, F01 103, F03 98, G05 100) | 0 |

Không còn CSS cục bộ nào trong deck (deck cũ cũng không có khối `<style>`); không dùng lớp thu chữ. Bảng số âm tiết trước/sau của 15 trang vượt trần nằm trong `storyboard.md`, mục "Ngoại lệ mật độ".

### SVG

- Sửa tiêu đề trong `dp04-two-state.svg`, `dp04-five-cell.svg`, `dp04-five-cell-plain.svg` theo tên ví dụ xuyên suốt; không đổi nhãn hay hình.
- Dùng thêm `dp04-convergence-bound.svg` (tạo ở giai đoạn I) trên L04-E05. Không tạo SVG mới.
- Deck dùng: `dp04-roadmap`, `dp04-two-state`, `dp04-expectation-backup`, `dp04-one-step-choice`, `dp04-policy-iteration`, `dp04-convergence-bound`, `dp04-five-cell-plain`, `dp04-update-order`, `dp04-gpi`, `dp04-cartpole-bins`, `dp04-stochastic-grid`. `dp04-five-cell.svg` chỉ ghi chú bài giảng dùng.
- Bảy SVG cũ không còn tệp nào dẫn tới (`two-state.svg`, `policy-evaluation.svg`, `gridworld.svg`, `convergence.svg`, `cartpole.svg`, `bellman-choice.svg`, `dp-cycle.svg`, đã kiểm bằng `grep` trên `.html`, `.md`, `.ipynb`, `.js`). Không xóa trong đợt này; đề nghị điều phối viên quyết định xóa.

### Đề nghị sửa ghi chú

- `dp04-cartpole-bins.svg` ghi góc cột bằng chữ theta, còn ghi chú và deck dùng $\phi$; ghi chú Mục 5.4 có câu "Hình dùng chữ theta cho góc, mà chương này ký hiệu là $\phi$". Đề nghị: đổi nhãn SVG sang φ và bỏ câu này trong ghi chú cùng một lần sửa. Deck hiện ghi chú sự khác biệt trong ghi chú diễn giả của L04-F05.
- Không phát hiện chỗ ghi chú sai khi đối chiếu số liệu đưa lên deck.

### Đề nghị cho `lecture-slide.css`

- Thêm `.reveal.lecture-deck h2 .katex { text-transform: none; }` để tiêu đề được chứa công thức mà không đổi $\mathrm s_1$ thành "S1", $\pi$ thành "Π". Deck này đã tránh công thức trong tiêu đề nên không phụ thuộc đề nghị.
- `reveal.css` đặt `list-style-type: decimal` cho `ol`, nên `ol type="a"` vẫn hiện 1, 2, 3. Deck dùng dòng "(a) …" trong `<p>`; nếu muốn dùng danh sách chữ cái, cần quy tắc `.reveal ol[type="a"] { list-style-type: lower-alpha; }`.

### Số liệu đã tính lại

$3{,}71$; $V_1=(1,2)$, $V_2=(1{,}9;2{,}9)$, $V_3=(2{,}71;3{,}71)$, $\Delta_{\pi_0}(V_2)=0{,}81$, chặn $8{,}1$; $v_{\pi_0}=(10,11)$, sai số $10\cdot0{,}9^k$; $0{,}9^{43}\approx0{,}0108$, $0{,}9^{44}\approx0{,}0097$; $q_{\pi_0}=10;9{,}9;11;12{,}9$; $v_{\pi_1}=(10,30)$; $q_{\pi_1}(\mathrm s_0,\cdot)=10;27$; $v_{(\mathrm b,\mathrm b)}=(27,30)$, $q=25{,}3;27;26{,}3;30$; $v_{(\mathrm b,\mathrm a)}\approx(9{,}47;10{,}53)$; $T_{\pi_0}(10,11)=(10,11)$, độ lệch $11\to9$; $T_*(10,11)=(10;12{,}9)$, $T_*(0,0)=(1,3)$, khoảng cách $9{,}9$; lặp giá trị $(1,3)$, $(2{,}7;5{,}7)$, $\Delta_*(V_1)=2{,}7$; $30\cdot0{,}9^{54}\approx0{,}101$, $30\cdot0{,}9^{55}\approx0{,}091$; dãy năm ô $V_1..V_4$, $T_*V_4=V_4$ ($3{,}122$; $4{,}58$; $6{,}2$; $8$; $10$); trơn trượt $V_1(\mathrm c_4)=7{,}8$, nhánh trái $0{,}1$, $V_2(\mathrm c_3)=4{,}436$, nhánh trái $-1{,}108$; lịch chỉ $\mathrm s_0$: giới hạn $10$; $T_*U=(27,30)$, $\Delta_*(U)=17$, chặn $170$; $210\,600$ và $7\,776$ số hạng; $1+0{,}99\cdot0{,}565=1{,}55935$; $2+0{,}9\cdot2{,}71=4{,}439$ (lỗi tại chỗ ở ghi chú B08b). Số liệu notebook lấy nguyên từ ghi chú (một lần chạy đã nhúng).

### Tự kiểm `no-ai-slop` (Edit) và `quill`

- Phạm vi: mặt trang và ghi chú diễn giả của cả 76 trang, alt hình. Đối chiếu `eval.md`: đạt. Đã sửa trong lúc soạn: bỏ dấu hai chấm kiểu "tiết lộ" ở Ý nghĩa của C04b, đổi bốn trong tám ghi chú bài tập cùng mở bằng "Bài tập kiểm…" sang câu mở khác, bỏ từ "mạch" (nhãn quy trình) khỏi ghi chú diễn giả, đổi câu "Phần này giao cho phần…" thành "Kết quả giao cho … là …". Không có câu hỏi tu từ ngoài nhãn "Câu hỏi:", không "ta thấy", "chúng ta", "rõ ràng", "hãy" trên mặt trang, không dấu gạch dài, không ghi chú mở bằng "Trang này".
- `quill` (bảng kiểm): mọi ký hiệu xuất hiện sau dòng "Ký hiệu:" hoặc định nghĩa ($\theta$, $\kappa$ ở B06b trước B05b; $Q_V$ ở C03 trước C04; $\pi_*$, $v_*$ ở D04 trước D04b, E03); luồng mở ở mạch 1 (tổng vô hạn, $\gamma<1$, CartPole) đóng ở B07, B06c (ghi chú), F05–F05b; mỗi trang tiêu đề mạch nêu đầu vào và đầu ra trong ghi chú diễn giả.

### Kiểm trình duyệt

- Server `reloadserver` cổng 8766 (cwd kho). Script Playwright `scratchpad/check_deck04.py` chặn yêu cầu `/api-reloadserver/` để trang không tự tải lại khi tác tử khác ghi tệp, tắt hiệu ứng chuyển trang khi đo.
- 1600×900: duyệt cả 76 trang (`Reveal.slide(h,v,99)`); 0 lỗi console/trang, 0 `.katex-error`, 0 yêu cầu ra ngoài localhost, 0 yêu cầu lỗi, không cuộn ngang; mọi trang nằm trong khung (cao nhất L04-F05, 705/720 px khung gốc); chữ thân nhỏ nhất 30,24 px (0,9 em của bảng). Hai cờ còn lại là dương tính giả đã xem ảnh: L04-G04 (phần tử SVG ẩn của `\xrightarrow`), L04-F05 (705 px, vừa khung).
- 390×844: RevealJS chuyển sang chế độ cuộn; 76 trang, 0 lỗi, không cuộn ngang ở tài liệu lẫn từng trang; trang tiêu đề mạch đúng số. Bàn phím: phím phải chuyển sang mạch kế.
- Ảnh đã xem: L04-A03, A05, B01, B02, B06, C03, C06, D02b, E05, F00 (hai cỡ), F04, F05, G01, G02b, G04, G05 tại `scratchpad/deck04shots/`.
- `git diff --check` sạch cho deck, SVG và ba tệp planning.

## Rà soát năm vai và biên tập (giai đoạn II)

### Tác tử

- Năm tác tử rà soát chỉ đọc, Opus 5.5 (`claude-opus-5-5`), mức `high`, do điều phối viên tạo: SV (góc nhìn sinh viên, đo mật độ), RL (chuyên gia), TOAN (toán và thuật toán), PB (phản biện sư phạm, `no-ai-slop` Detect), MACH (kết nối và mạch). Báo cáo: `deckrev-04-{SV,RL,TOAN,PB,MACH}.md` trong scratchpad của phiên điều phối.
- Tổng hợp: 0 chặn bàn giao; 1 nghiêm trọng (PB, B01); trung bình: PB 12, RL 6, SV 7, TOAN 1, MACH 5 (nhiều phát hiện trùng nhau); nhẹ: PB 12, RL 11, SV 13, TOAN 18, MACH 12.
- Biên tập viên: chính tác tử soạn deck (Opus 5.5, `high`, `general-purpose`), theo `brief_deck_editor.md` và quyết định của điều phối viên cho các chỗ có nhiều phương án. Không commit. `no-ai-slop` chế độ Edit.

### Trang đã đổi, thêm, bỏ, dời

- Thêm: L04-A01c (tách "Ký hiệu:" khỏi A01b, thêm $P_\pi$, $r_\pi$), L04-E05c (Chứng minh: tồn tại chính sách tối ưu), L04-E06c (Ví dụ: dãy năm ô trơn trượt, từ phần đầu G03 cũ).
- Bỏ: L04-G03 (phần $V_2(\mathrm c_3)$ và chọn $\theta$ để cho tệp bài tập, dự kiến Bài tập 04.13).
- Dời: L04-D05 lên ngay sau L04-D03 (thứ tự ghi chú Mục 3.2).
- Sửa mặt trang: A01, A01b, A02, A03, A03b, A05; B00 (từ khóa), B01, B05, B05b, B06, B06b, B06c, B07, B08; C01 (tiêu đề), C03, C04, C04b, C07; D01, D02b, D03, D04, D04b, D05, D06; E00 (từ khóa), E04, E05, E05b, E06, E08; F00 (dòng dẫn), F01, F03, F03b, F04, F05, F05b (tiêu đề và nội dung), F06; G00 (dòng dẫn), G01, G01b, G02, G02b, G04, G04b, G05, G06.
- Sửa chỉ ghi chú diễn giả: B06c, C01, C00, D00, E00, E01b, E03, E07, F00, F04, G00, G07 và các trang có ghi chú mới ở trên.
- `Reveal.initialize` thêm `scrollActivationWidth:null`. Không còn `\text{}` có chữ Việt (dùng `\forall`).
- SVG: `dp04-cartpole-bins.svg` đổi nhãn θ, θ̇ thành φ, φ̇ (cả mô tả); `dp04-convergence-bound.svg` phóng chữ (17 → 30, chỉ số 12 → 20), rút nhãn trục tung thành "Sai số (thang log)", dời hai chú thích để không chồng đường, mở rộng khung nhìn.
- Deck: 76 → 78 trang, 7 mạch; storyboard cộng đúng 120 phút.

### Bảng phát hiện

| mã | trang | mức | xử lý | trạng thái |
|---|---|---|---|---|
| PB-1 | B01 | nghiêm trọng | "Nhắc lại:" hệ $(I-\gamma P_\pi)v_\pi=r_\pi$, chi phí $O(n^3)$; "Nhu cầu:" phép lặp rẻ hơn, dùng được khi thay trung bình bằng cực đại; $P_\pi$, $r_\pi$ định nghĩa ở A01c | đã sửa |
| PB-2, RL-3, MACH-ngoài vai | ví dụ xác định | trung bình | Thêm E06c (nhánh tại $\mathrm c_4$: $7{,}8$ và $0{,}1$); bỏ G03 | đã sửa |
| PB-3, MACH-P6 | B06, B06c, B07 | trung bình | B06 thêm "Trực quan.", gộp chuẩn vô cùng vào "Nhu cầu:"; B07 nối "$(10,11)$ là $v_{\pi_0}$"; "Lưu ý:" chuyển từ B06c sang B07 | đã sửa |
| PB-4, TOAN, SV, MACH | B07, D03 ($P_\pi$, $r_\pi$) | trung bình | Định nghĩa ở A01c ("Ký hiệu:") và nhắc ở B01 | đã sửa |
| PB-5, MACH-P2 | D01 | trung bình | Nhu cầu mới: dừng khi nào, chính sách lúc dừng có tối ưu không | đã sửa |
| PB-6, TOAN, RL, SV | D04, D04b | trung bình/nhẹ | D04: "Nhắc lại:" chính sách nhớ lịch sử, $v_\pi(s)=\mathbb E_\pi[G_0\mid S_0=s]$, gắn bốn bảng với bốn chính sách; D04b: "Ý nghĩa:", "Lưu ý:" (tính Markov, định lý tồn tại); ghi chú sửa "tính co" thành "tính Markov" | đã sửa |
| PB-7, TOAN, SV | D05, G01b, G02b | trung bình | D05 thêm "MDP hữu hạn", "không giảm, tăng nghiêm ngặt ở ít nhất một trạng thái", số chính sách hữu hạn; G01b, G02b dòng giả thiết chung | đã sửa |
| PB-8, RL-4 | E05b | trung bình | "Chứng minh" tách thành trang E05c (dòng chứng minh làm trang vượt 6 dòng); "Hệ quả." thay "Ý nghĩa:"; "Dạng khác:" phương trình cho $q_*$, ví dụ $q_*(\mathrm s_0,\mathrm b)=27$ | đã sửa |
| PB-9, MACH-P1 | A03 | trung bình | Dòng 4, 5, 6 theo quyết định của điều phối viên | đã sửa (ngoại lệ 76/80) |
| PB-10, MACH-P11 | F01 | trung bình | Mở bằng "Nhu cầu:"; CartPole ghi "(cuối phần)" | đã sửa |
| PB-11, RL-1, SV, TOAN | F05b | trung bình | "số bước giữ cột"; lợi tức chiết khấu $95{,}38$ so với $v_*$ của MDP ước lượng $84{,}47$; chênh $10{,}9$; chặn lặp $\theta/(1-\gamma)=0{,}01$; tiêu đề "Chính sách tối ưu của CartPole rời rạc hóa" | đã sửa |
| PB-12, SV, RL, MACH-P14 | G05 | trung bình | Bảng chỉ ghi bài tập của ghi chú; 04.7, 04.8 xếp vào mạch 5; "Tệp bài tập: chưa có"; bỏ mô tả tệp trong ghi chú diễn giả | đã sửa (hàng gộp 2–4, 5–7 giữ để không quá 6 dòng; mạch của từng bài ghi trong ô) |
| PB-13, MACH-P15 | ghi chú B00…G00 | trung bình | Viết lại, mở bằng đối tượng kế thừa, đổi cấu trúc câu, bỏ "Nhiệm vụ của phần này" | đã sửa |
| RL-2, SV | A01b (chính sách dừng) | trung bình | "Nhắc lại: chính sách Markov dừng (stationary policy)…"; phân biệt với dừng thuật toán trong ghi chú A01b, D05; "Markov dừng" trên các trang kết quả | đã sửa |
| RL-5 | E07 | trung bình | Ghi chú thêm chặn Singh và Yee (1994), $2\gamma\kappa/(1-\gamma)=1{,}8$ | đã sửa |
| RL-6 | F05 | trung bình | Ghi chú thêm $k^4$ ô, lời nguyền số chiều (curse of dimensionality), dẫn sang Bài 07 | đã sửa |
| SV | A01 | trung bình | Luận đề theo điều phối viên (toán tử Bellman tối ưu, chính sách tham lam) | đã sửa |
| SV | F05 | trung bình | Giải thích $0{,}435=\hat p(s_{\mathrm{term}}\mid71,a)$, $\approx1{,}559$; "Nhu cầu:" (MACH-P3); SVG φ | đã sửa |
| SV | E05 | trung bình | Phóng chữ SVG; hình cỡ `figure` (chữ hiện ≈ 0,68em) | đã sửa |
| TOAN-1 | G02b, G01b | trung bình | Dòng "Chung:" MDP hữu hạn có tính Markov, $p$ đã biết, $0\le\gamma<1$ | đã sửa |
| MACH-P3 | F00 | trung bình | Dòng dẫn: "Muốn áp dụng quy hoạch động cho bài toán lớn, phải chọn lịch phủ mọi trạng thái và kiểm điều kiện mô hình." | đã sửa |
| MACH-P4 | G01, G01b | trung bình | Hàng đặt theo kết quả (04.6, 04.8, 04.13, 04.20, 04.25 với $v_*=T_*v_*$, 04.27, 04.32) | đã sửa |
| MACH-P5 | G03 | trung bình | Bỏ trang; phần đầu thành E06c | đã sửa |
| MACH-P7 | B05b | nhẹ | "Ví dụ." $\kappa=0{,}1$, dừng ở $k=44$ | đã sửa |
| MACH-P8, PB, TOAN, RL, SV | D05 thứ tự | nhẹ | Dời lên sau D03 | đã sửa |
| MACH-P9 | D04b | nhẹ | "Lưu ý:" dẫn sang định lý tồn tại | đã sửa |
| MACH-P10 | E06 | nhẹ | Dòng nêu vì sao có ví dụ thứ hai | đã sửa |
| MACH-P11 | F03 | nhẹ | "Quy hoạch động bất đồng bộ … tổng quát hóa cập nhật tại chỗ" | đã sửa |
| MACH-P12 | F05b → F06 thứ tự | nhẹ | Giữ thứ tự theo ghi chú §5 | từ chối: deck theo thứ tự ghi chú; dòng dẫn G00 vẫn nối được qua F06b (điều kiện lịch) |
| MACH-P13, RL | G06 | nhẹ | Viết song song từng dòng với A03, có số liệu, thêm dòng lịch | đã sửa (ngoại lệ 7 dòng, 79/80) |
| MACH-P16, PB, RL | B00, E00, G00 | nhẹ | Bỏ KaTeX ở dòng dẫn và từ khóa | đã sửa |
| MACH-P17, TOAN, RL | A01 | nhẹ | "toán tử Bellman tối ưu" | đã sửa |
| PB | A02 | nhẹ | MT2 "kiểm giá trị không giảm"; MT5 dẫn thêm 04.6 | đã sửa |
| PB | thuật ngữ tiếng Anh ở lần dùng đầu | nhẹ | "planning", "dynamic programming" lên bìa; "còn gọi là" ở B01 | sửa một phần: "lặp chính sách", "lặp giá trị", "tham lam" giữ tiếng Anh ở trang định nghĩa (D01, E01b, C04) vì A02 (79/80) và A03 (76/80) đã sát trần |
| PB | B05, B06b, C03, C04b (vị trí số hiệu) | nhẹ | Số hiệu đặt sau câu phát biểu | đã sửa |
| PB | ghi chú B01, C01, D01, E01b ("Đây là mô tả") | nhẹ | Thay bằng điều còn thiếu | đã sửa |
| PB | ghi chú A01 | nhẹ | Bỏ "Bài này" làm chủ ngữ | đã sửa |
| PB | F03 (mốc kiểm tra) | nhẹ | "mốc kiểm tra gồm $j=K$", "$K$ bước" | đã sửa |
| PB | KN5 ứng dụng | nhẹ | Storyboard ghi "không áp dụng trên mặt trang" kèm lý do | đã sửa |
| PB | C01, F05b (tiêu đề) | nhẹ | "Phép đổi hành động tại một trạng thái"; "Chính sách tối ưu của CartPole rời rạc hóa" | đã sửa |
| PB | A05 (b) | nhẹ | "Nêu cột của bảng mô hình cần dùng ngoài cột phần thưởng" | đã sửa |
| PB | ghi chú B06b | nhẹ | "không thể thay bằng hằng số nhỏ hơn dùng chung cho mọi bài toán" | đã sửa |
| RL | storyboard 119,5 phút | nhẹ | Cộng lại đúng 120 | đã sửa |
| RL | "thưởng bị chặn" | nhẹ | Thống nhất "phần thưởng bị chặn" | đã sửa |
| RL | ghi chú F05b (random seed) | nhẹ | "hạt giống ngẫu nhiên (random seed)" | đã sửa |
| RL | ghi chú G06 (model-based, Q-learning, DQN) | nhẹ | Thêm | đã sửa |
| RL | ghi chú F04 ($m$ lượt quét) | nhẹ | Thêm | đã sửa |
| TOAN | ghi chú B06c, G02b, G07 ($k\ge1$) | nhẹ | Thêm | đã sửa |
| TOAN | ghi chú B06 (tỉ lệ co) | nhẹ | "giảm ít nhất theo tỉ lệ $\beta$" | đã sửa |
| TOAN | B05b, E04 (nhãn khi trùng) | nhẹ | Ưu tiên "đạt ngưỡng" | đã sửa |
| TOAN | C04 ($\pi$ cũ) | nhẹ | "giữ $\pi(s)$ của chính sách cũ $\pi$"; "chính sách xác định (deterministic policy)" | đã sửa |
| TOAN | F03b ($V_j$) | nhẹ | "$V_j$ là bảng sau $j$ bước" | đã sửa |
| TOAN | G02 (hết $K$) | nhẹ | Thêm | đã sửa |
| TOAN | G05 (04.7, 04.8) | nhẹ | Xếp vào mạch 5 | đã sửa |
| SV | KaTeX `\text{với mọi}` (C04, C04b, D02b) | nhẹ | Dùng `\forall` | đã sửa |
| SV | B01, D01, F04 (hình nhỏ) | nhẹ | Hình ra hàng riêng | đã sửa |
| SV | C02, F02 (nhãn ≈ 0,6em) | nhẹ | Đo kích thước hiện: nhãn ≈ 0,63–0,67em | giữ, đạt mức 0,6em của brief mục 8 |
| SV | A03b (thuật ngữ chưa định nghĩa) | nhẹ | "phần dư, tức mức thay đổi sau một lượt quét"; "(phần 6)" | đã sửa |
| SV | C04b (giả thiết hai chỗ) | nhẹ | Gộp vào "Giả thiết:" | đã sửa |
| SV | D03 bước 4 | nhẹ | "trả $(\pi,v_\pi)$" | đã sửa |
| SV | G04b, G01 (ngắt công thức) | nhẹ | G04b (b) rút ngắn; G01 hàng viết lại | đã sửa |
| SV | khung đề bài (B08, C07, D06, E08, F06, G04, A05) | nhẹ | Dữ kiện ra ngoài khung; khung chỉ giữ "Câu hỏi:" và các ý | đã sửa |
| SV | 390 px chế độ cuộn | nhẹ | `scrollActivationWidth:null` | đã sửa |
| SV | bàn phím bỏ qua trang dọc | nhẹ | Hành vi chuẩn của RevealJS | từ chối: không đổi cấu hình điều hướng chung |

### Đề nghị sửa ghi chú (sau giai đoạn II)

| vị trí trong ghi chú | nội dung sửa | nguồn |
|---|---|---|
| Tình huống 04.1–04.2 (dòng ~1599, ~1620) | "tổng thưởng trung bình" → "số bước trung bình (lợi tức không chiết khấu)" | PB, RL |
| Kiến thức tiên quyết (dòng 19), Bảng ký hiệu (dòng 41) | "chính sách dừng" → "chính sách Markov dừng (stationary policy)", một câu phân biệt với dừng thuật toán | RL, SV |
| Bảng ký hiệu, dòng $K$ | $K$ là số lượt quét (Thuật toán 04.9, 04.28) hoặc số bước cập nhật (Thuật toán 04.31) | TOAN |
| Ví dụ 04.4 | Nối: $U=(10,11)$ không đổi dưới $T_{\pi_0}$; Ví dụ 04.5 cho $U=v_{\pi_0}$ | PB |
| Định lý 04.25(c) hoặc nhận xét sau | Dạng đệ quy $q_*(s,a)=\sum p\,[r+\gamma\max_{a'}q_*(s',a')]$ (nguồn tr. 8) | RL |
| Nhận xét 04.30 hoặc 04.35 | Số ô $k^4$ khi tăng số khoảng chia; lời nguyền số chiều (Sutton và Barto, §4.7) | RL |
| Mục 5.4, các tình huống | "hạt giống ngẫu nhiên (random seed)" ở lần dùng đầu | RL |
| Mục 5.4 | Bỏ câu "Hình dùng chữ theta cho góc…": `dp04-cartpole-bins.svg` đã đổi sang φ trong vòng này, nên câu này hiện **lệch tạm thời** với hình | tác tử soạn, TOAN, SV, PB |
| Mục 4.4, hình `dp04-convergence-bound.svg` | Nhãn trục tung trong hình đổi thành "Sai số (thang log)"; alt của ghi chú vẫn đúng | tác tử soạn |

### Số hiệu bài tập dự kiến cho giai đoạn III

04.10 (mạch 2, dạng ma trận và tính khả nghịch); 04.11 (mạch 3, tính đơn điệu của $T_\pi$, $T_*$); 04.12 (mạch 4, mô hình ba trạng thái); 04.13 (mạch 5, dãy năm ô trơn trượt: $V_1=(-1;-1;-1;7{,}8;0)$, $V_2(\mathrm c_3)=4{,}436$, nhánh trái $-1{,}108$, $\theta=0{,}01$ cho $\kappa=0{,}1$); 04.14, 04.15 (mạch 6, lập trình trên notebook). Deck không ghi các số này.

### Mật độ sau biên tập

78 trang; 67 không bị gắn cờ; 11 trang có ngoại lệ ghi trong storyboard (A01 bìa; A02, A03, G01, G01b, G02b, G06 loại trần 80; A02b và G06 về số dòng; dòng dẫn B00/E00/F00/G00 ≤ 25 âm tiết; F03 62/60 do dấu câu sau công thức). Không trang nào vượt 1,5 lần trần. Ghi chú diễn giả: mọi trang 40–150 âm tiết.

### Kiểm tra sau biên tập

- Playwright Chromium, cổng 8766, chặn `/api-reloadserver/`, tắt hiệu ứng chuyển trang; duyệt cả 78 trang ở 1600×900 và 390×844 (390 px nay không vào chế độ cuộn): 0 lỗi console, **0 cảnh báo** (kể cả KaTeX), 0 `.katex-error`, 0 yêu cầu ra ngoài localhost, không cuộn ngang, không phần tử nào vượt khung 1280×720 (sát nhất L04-F05: còn 46 px). Trang tiêu đề mạch 2.–7. khớp chỉ số ngang $h+1$. Kích thước hiện của hình đã đo (roadmap, expectation-backup, policy-iteration chiếm cả bề rộng 1160 px; convergence-bound 603 px; cartpole-bins 437×260).
- **Giới hạn:** thư mục scratchpad của phiên bị thu hồi giữa vòng biên tập, nên lần này không lưu được ảnh chụp để tự xem; kiểm trình duyệt chỉ dựa trên số đo hình học. Điều phối viên nên chụp và xem lại các trang đã đổi (danh sách ở mục đầu) trước khi chốt.
- `git diff --check` sạch.
- `no-ai-slop` (Edit) trên các đoạn mới: đạt; đã bỏ "Quan trọng hơn" (ghi chú B01), các câu siêu ngôn "Đây là mô tả", khung câu lặp ở ghi chú trang tiêu đề mạch.

### Rà lại vòng 2 và sửa (giai đoạn II)

Hai tác tử rà lại chỉ đọc, Opus 5.5 `high`: TOAN (2 trung bình, 5 nhẹ) và MACH (1 trung bình T1 trùng TOAN, 8 nhẹ N1–N8, 3 ngoài vai). Biên tập viên: tác tử soạn deck, Opus 5.5 `high`. Không commit.

| mã | trang | mức | xử lý | trạng thái |
|---|---|---|---|---|
| TOAN-1 | D05 | trung bình | Chứng minh: "giá trị không giảm và tăng nghiêm ngặt ở ít nhất một trạng thái. Do đó dãy không lặp lại; số chính sách xác định hữu hạn nên thuật toán dừng." | đã sửa (ngoại lệ 67/60 ghi storyboard) |
| TOAN-2, MACH-T1 | G01b hàng 1 | trung bình | "Dừng hữu hạn (Mệnh đề 04.18) \| Đánh giá chính xác; phá hòa \| Sau tối đa ∏ vòng, tại $\pi$ ổn định". Hàng Định lý 04.20 không thêm vì vượt 6 dòng và 80 âm tiết; $v_\pi=T_*v_\pi$ (Định lý 04.20) nêu trong ghi chú diễn giả G01b | đã sửa |
| TOAN-3 | B07, B05b ($k\ge1$) | nhẹ | Thêm "với $k\ge1$"; G06 dòng 2 cũng thêm | đã sửa |
| TOAN-4 | E05b ($q_*$) | nhẹ | "Dạng khác:" mở bằng $q_*(s,a)=Q_{v_*}(s,a)$ | đã sửa |
| TOAN-5 | F05 | nhẹ | "với cả hai $a$" | đã sửa |
| TOAN-6 | D05 ($I_{\max}$) | nhẹ | Giả thiết thêm "$I_{\max}$ đủ lớn" | đã sửa |
| TOAN-7, MACH ngoài vai | A01c | nhẹ | "$r_\pi$ là phần thưởng kỳ vọng một bước, cả hai dưới $\pi$" | đã sửa |
| MACH-N1 | A03, G06 | nhẹ | A03 dòng 4 "…tại chính sách ổn định"; $0\le\gamma<1$ đưa lên dòng "Nhu cầu:" của A03 và dòng mở của G06; bỏ "Khi $\gamma<1$," ở dòng 2 và 5; G06 dòng 4 "…tại $(\mathrm b,\mathrm b)$ ổn định" | đã sửa |
| MACH-N2 | E06c | nhẹ | Mở bằng "Nhu cầu: kỳ vọng theo $p$ khi một hành động có ba kết quả chuyển." | đã sửa |
| MACH-N3 | ghi chú E00 | nhẹ | "Cặp $(\mathrm b,\mathrm b)$, $(27,30)$, tối ưu trong lớp chính sách Markov dừng" | đã sửa |
| MACH-N4 | ghi chú B00 | nhẹ | $(10,11)$ dùng ở phần cải thiện; $\theta$ dùng lại ở lặp giá trị | đã sửa |
| MACH-N5 | ghi chú A01 | nhẹ | Tham lam ở phần cải thiện, $T_*$ ở phần lặp giá trị | đã sửa |
| MACH-N6 | G05 | nhẹ | Ghi mạch cho từng bài: 04.1 (mạch 2), 04.2 (mạch 3), 04.3 (mạch 4), 04.6 (mạch 7) | đã sửa |
| MACH-N7 | storyboard | nhẹ | KN1 vấn đề B01; KN7 $\approx1{,}559$; G01b bốn hàng; F03 = 60 (bỏ ngoại lệ), thêm ngoại lệ D05; bảng trước → sau thay bằng số hiện tại; "lớp chính sách Markov dừng" | đã sửa |
| MACH-N8 | A03, nhãn hình lộ trình | nhẹ (tùy chọn) | Giữ nhãn "Phân bổ tính" | từ chối: `dp04-roadmap.svg` dùng chung với ghi chú bài giảng, alt trong ghi chú ghi "phân bổ tính"; đổi nhãn sẽ tạo lệch ghi chú–hình |
| MACH ngoài vai | E06c, `dp04-stochastic-grid.svg` | nhẹ | "Hành động chọn: phai" (không dấu, khớp tên hành động của deck); hình chỉ deck dùng | đã sửa |
| MACH ngoài vai | footer ẩn ở mạch 1 | nhẹ | Không sửa CSS chung | ghi đề nghị dưới đây |

**Đề nghị cho `lecture-slide.css`.** Quy tắc `.reveal section:first-of-type.present~.footer` ẩn chân trang trên mọi trang của mạch ngoài thứ nhất (9 trang của mạch 1 ở deck này), không chỉ trên bìa. Đề nghị thu hẹp về trang bìa, chẳng hạn `.reveal .slides > section:first-of-type > section:first-of-type.present ~ .footer` (cần kiểm mọi deck).

**Kiểm tra.** `density.py`: 11 dòng gắn cờ (A01, A02, A02b, A03, D05, F00, G00, G01, G01b, G02b, G06), đều có ngoại lệ trong storyboard. `deck_check.py` (server tĩnh cổng 8799) ở 1600×900 và 390×844: 78 trang, 0 lỗi/cảnh báo console, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu lỗi, không cuộn ngang. Cột "overflow"/"small_font" của script là dương tính giả do phần tử phụ của KaTeX (vai SV đã xác nhận); đo riêng hộp nội dung so với khung 1280×720: không trang nào tràn, sát nhất F05 còn 21 px. Ảnh đã xem (1600×900): A03, D05, E05b, E06c, G01b, G05, G06; các trang tiêu đề mạch chụp lại ở `scratchpad/d04r2/`. `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-12, giai đoạn II, deck)

- Tác tử: tác tử soạn kiêm biên tập (general-purpose, claude-opus-5-5, high) hai vòng; rà lại toán và rà lại mạch (general-purpose, claude-opus-5-5, high, chỉ đọc); điều phối viên Claude Fable 5.1 (medium).
- Kiểm độc lập của điều phối viên sau vòng 2: `density.py` chỉ gắn cờ các trang có lý do trong `storyboard.md`; Playwright 1600×900 và 390×844: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang, đủ 6 trang tiêu đề mạch; ảnh các trang đổi ở vòng 2 đã xem; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-04)`.

## Đợt sửa 2026-10-14 — Sửa ghi chú sau giai đoạn II

### Tác tử và phạm vi

- Vai: tác tử biên tập ghi chú bài giảng Bài 04 (viết tệp), theo `scratchpad/brief_note_revision.md`. Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo lời gọi của điều phối viên (điều phối viên đối chiếu với lời gọi công cụ). Không commit.
- Danh sách việc: mục "Đề nghị sửa ghi chú" (giai đoạn II, soạn deck) và bảng "Đề nghị sửa ghi chú (sau giai đoạn II)"; mục "Rà lại vòng 2 và sửa (giai đoạn II)" không thêm đề nghị nào cho ghi chú (MACH-N8 đã bị từ chối ở vòng đó; đề nghị về `lecture-slide.css` không thuộc đợt này).
- Tệp ghi: `2627-1/materials/lec-04/lecture-note.md`; mục này của `review-log.md`. Không sửa SVG: `dp04-cartpole-bins.svg` đã mang nhãn φ, φ̇ từ giai đoạn II, `dp04-convergence-bound.svg` không cần đổi.
- Không đổi số hiệu kết quả, ví dụ, bài tập, tình huống hay `note-topic-id` (kiểm bằng `note_check.py`: bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng).

### Xử lý từng đề nghị

| vị trí trong ghi chú (dòng mới) | đề nghị | xử lý | trạng thái |
|---|---|---|---|
| Tình huống 04.1, mục "Áp dụng" (dòng 1599); Tình huống 04.2, dòng thứ hai của "Hậu quả quan sát được" (dòng 1620) | "tổng thưởng trung bình" → số bước, lợi tức không chiết khấu (PB, RL) | 04.1: "đánh giá nó … bằng số bước giữ cột của mỗi lượt; vì mỗi bước có phần thưởng $+1$, số bước này là lợi tức không chiết khấu của lượt", rồi "số bước trung bình là $343{,}4$"; 04.2: "số bước trung bình $343{,}4$; $221{,}3$; …". Khớp ghi chú diễn giả L04-F05b | đã sửa |
| Kiến thức tiên quyết, mục "Chính sách và hàm giá trị" (dòng 19); Bảng ký hiệu, dòng $\pi$ (dòng 41) | "chính sách dừng" → "chính sách Markov dừng (stationary policy)", một câu phân biệt với dừng thuật toán (RL, SV) | Dòng 19: "Chính sách Markov dừng (stationary policy) … chỉ phụ thuộc trạng thái hiện tại và không đổi theo thời gian. Chữ "dừng" ở đây chỉ tính chất không đổi theo thời gian của chính sách, khác với việc dừng một thuật toán ở các mục sau."; dòng 41 đổi tên | đã sửa |
| Toàn chương (35 lần trên 31 dòng; cộng dòng 19 và 41 thì cả tệp có 37 lần "Markov dừng": dòng 139, 235, 284, 341, 435, 504, 562, 707, 870, 880, 924, 933, 943, 946, 957, 961, 967, 986, 1029, 1136, 1138, 1144, 1188, 1191, 1264, 1328, 1644, 1715, 1717, 1752, 1801) | kéo theo đề nghị trên | Mọi "chính sách dừng" nghĩa dừng theo thời gian đổi thành "chính sách Markov dừng" để một khái niệm có một tên (khớp deck: A01b, B06, B06c, C04b, D04b, G01b); tiêu đề Định lý 04.25 thành "Tồn tại chính sách tối ưu Markov dừng, xác định" (số hiệu giữ). Giữ nguyên các chỗ "lặp chính sách dừng" nghĩa thuật toán dừng (dòng 903, 931, 1003) | đã sửa (nhất quán) |
| Bảng ký hiệu, dòng $K$ (dòng 53) | $K$ là số lượt quét (Thuật toán 04.9, 04.28) hoặc số bước cập nhật (Thuật toán 04.31) (TOAN) | "ngân sách số lượt quét (Thuật toán 04.9, 04.28) hoặc số bước cập nhật (Thuật toán 04.31)" | đã sửa |
| Ví dụ 04.4, "Diễn giải." (dòng 327); Ví dụ 04.5, "Hệ tuyến tính." (dòng 476) | Nối: $U=(10,11)$ không đổi dưới $T_{\pi_0}$; Ví dụ 04.5 cho $U=v_{\pi_0}$ (PB) | 04.4: "Bảng $U$ không đổi dưới $T_{\pi_0}$, tức $T_{\pi_0}U=U$; Ví dụ 04.5 cho thấy $U=v_{\pi_0}$."; 04.5: "Vậy $v_{\pi_0}=(10,11)$, chính là bảng $U$ không đổi dưới $T_{\pi_0}$ trong Ví dụ 04.4." | đã sửa |
| Định lý 04.25(c) (dòng 1145), Bước 6 của chứng minh (dòng 1185), đoạn sau định lý (dòng 1194) | Dạng đệ quy $q_*(s,a)=\sum p\,[r+\gamma\max_{a'}q_*(s',a')]$ (Bài giảng gốc, trang 8) (RL) | (c) thêm phương trình Bellman tối ưu cho giá trị hành động, quy ước $\max_{a'}q_*(s_{\mathrm{term}},a')=0$; Bước 6 thêm hai câu chứng minh ($q_*=Q_{v_*}$ theo Định nghĩa 04.19, thế $v_*(s')=\max_{a'}q_*(s',a')$); đoạn sau định lý kiểm trên mô hình hai trạng thái và dẫn nguồn trang 8 (đã xem lại trang 8 của PDF nguồn). Chọn sửa (c) thay vì thêm Nhận xét để không đổi số hiệu | đã sửa |
| Nhận xét 04.35, gạch đầu dòng cuối (dòng 1531) | Số ô $k^4$; lời nguyền số chiều (Sutton và Barto, §4.7) (RL) | "Khi mỗi biến chia cùng một số khoảng, số ô là lũy thừa bậc bốn của số đó: $10$ khoảng cho $10^4$ ô, $20$ khoảng cho $1{,}6\cdot10^5$ ô"; lời nguyền số chiều (curse of dimensionality) dẫn Sutton và Barto (2018, §4.7), kèm nhận xét của sách rằng đây là khó khăn của bài toán, không riêng của quy hoạch động (đã đối chiếu bản PDF, tr. 87); nối Bài 07. Không dùng chữ $k$ vì $k$ là chỉ số lượt quét trong bảng ký hiệu | đã sửa (diễn đạt bằng lời thay cho ký hiệu $k^4$) |
| Nhận xét 04.35, gạch đầu dòng thứ hai (dòng 1529) | "hạt giống ngẫu nhiên (random seed)" ở lần dùng đầu (RL) | Lần dùng đầu của chương nằm ở Nhận xét 04.35, trước các tình huống; thêm "(random seed)" tại đó | đã sửa |
| Mục 5.4, đoạn sau hình (dòng 1495); alt hình (dòng 1493) | Bỏ câu "Hình dùng chữ theta cho góc…" (tác tử soạn, TOAN, SV, PB) | Bỏ câu; alt đổi "nhãn góc và vận tốc góc" thành "các nhãn φ, φ chấm chỉ góc và vận tốc góc của cột" cho khớp SVG hiện tại (kéo theo). Câu ở dòng 66 về ký hiệu theta của notebook giữ nguyên vì notebook vẫn dùng theta | đã sửa |
| Mục 4.4, hình `dp04-convergence-bound.svg` (dòng 1216) | Nhãn trục tung đổi thành "Sai số (thang log)"; alt vẫn đúng (tác tử soạn) | Đối chiếu SVG: trục tung 0,01–100, trục hoành 0–60, đường $30\cdot0{,}9^k$, mức $0{,}1$, $k=55$ đều khớp alt; $30\cdot0{,}9^{60}\approx0{,}054$ | không cần sửa (đã kiểm) |

### Số liệu đã tính lại

$T_{\pi_0}(10,11)=(1+9;\,2+9)=(10,11)$; $v_{\pi_0}=(10,11)$; $q_*(\mathrm s_0,\mathrm a)=1+0{,}9\cdot27=25{,}3$, $q_*(\mathrm s_0,\mathrm b)=0+0{,}9\max\{26{,}3;30\}=27$, $q_*(\mathrm s_1,\mathrm a)=2+0{,}9\cdot27=26{,}3$, $q_*(\mathrm s_1,\mathrm b)=3+0{,}9\cdot30=30$; $10^4$, $20^4=160\,000=1{,}6\cdot10^5$; $30\cdot0{,}9^{60}\approx0{,}0539$. Số liệu notebook ($343{,}4$; $22{,}5$; $43{,}6$; năm hạt giống) giữ nguyên, chỉ đổi tên đại lượng.

### Tự kiểm `no-ai-slop` (Edit)

- Phạm vi: mọi câu mới hoặc sửa nêu trong bảng trên. Đối chiếu `eval.md`: đạt. Không thêm khẳng định ngoài nguồn (dạng đệ quy theo trang 8 của nguồn; lời nguyền số chiều theo Sutton và Barto §4.7); không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ, không dấu gạch dài mới. Đã sửa khi tự kiểm: câu số liệu $q_*$ ban đầu lặp khung "với …, ta có …" hai lần, viết lại thành một câu kiểm; câu lời nguyền số chiều ban đầu lặp "tăng theo hàm mũ" hai lần, rút còn một; câu "số bước … chính là lợi tức không chiết khấu" ban đầu chen giữa phép so sánh số liệu, chuyển lên trước.

### Kết quả kiểm

- `note_check.py`: 25 299 từ; khối 96; bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng; 0 dấu `\(`/`\[`. Hai lần khớp mẫu "trang chiếu" là dòng bản đồ chủ đề ("mạch 2 của bộ trang chiếu"), có từ trước, không phải "xem trang chiếu".
- `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html` (server `reloadserver` cổng 8766, cwd kho): 1600×900 và 390×844, 0 lỗi KaTeX, 96 khối, 0 lỗi console, 0 yêu cầu hỏng hoặc ra ngoài, không tràn ngang.
- `git diff --check` sạch.

### Rà lại sau đợt sửa và sửa bổ sung

- Tác tử rà lại toán và nhất quán: `general-purpose`, `claude-opus-5-5`, mức `high`, chỉ đọc; báo cáo `scratchpad/noterecheck-04.md`. Kết quả: 0 chặn bàn giao, 0 nghiêm trọng, 0 trung bình, 3 nhẹ. Phần đã kiểm và chấp nhận: Định lý 04.25(c) và Bước 6, số liệu $q_*$, dẫn chiếu của Bài tập 04.8(b), 37 lần "Markov dừng" đều đúng nghĩa, dòng $K$, nối Ví dụ 04.4–04.5, Nhận xét 04.35, hai tình huống, alt hình CartPole.
- Biên tập viên (cùng tác tử biên tập của đợt này) sửa cả ba phát hiện nhẹ:

| phát hiện | xử lý | trạng thái |
|---|---|---|
| Dòng 1531, Nhận xét 04.35: trích dẫn §4.7 thiếu trang | "Sutton và Barto (2018, §4.7, tr. 87)" | đã sửa |
| Review-log, số đếm "36 chỗ" không khớp danh sách | Sửa thành "35 lần trên 31 dòng; cộng dòng 19 và 41 thì cả tệp có 37 lần" (đếm bằng `grep -o`: 37) | đã sửa |
| Dòng 1194: bốn giá trị $q_*$ tính ở Ví dụ 04.11, Ví dụ 04.12 chỉ nhắc lại | "các giá trị nhìn trước tính ở Ví dụ 04.11 và nhắc lại ở Ví dụ 04.12" | đã sửa |

- Kiểm lại: `note_check.py` (bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng; 0 dấu `\(`/`\[`); `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, sửa ghi chú sau giai đoạn II)

- Kiểm độc lập: `note_check.py` sạch; viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 96 khối, 0 lỗi console, không tải ngoài; `git diff --check` sạch. Rà lại toán (Opus 5.5 high, chỉ đọc): 0 trung bình, 3 nhẹ đã sửa.
- Quyết định: **chấp nhận**; commit `fix(materials-04)`.

## Đợt sửa 2026-10-12 — Giai đoạn III: bài tập

### Tác tử và phạm vi

- Vai: tác tử soạn `exercises.md` Bài 04 (viết tệp), theo `scratchpad/brief_exercises_writer.md` (kể cả mục "Bổ sung 2026-10-14"). Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo lời gọi của điều phối viên (điều phối viên đối chiếu với lời gọi công cụ). Không commit.
- Tệp ghi: `2627-1/materials/lec-04/exercises.md` (tạo mới); mục này của `review-log.md`. Không tạo SVG mới. Không sửa ghi chú, deck, outline, storyboard, notebook, `index.html`.
- Căn cứ: quyết định chung `planning/quyet-dinh-chuan-2026-10-12.md`; kế hoạch `revision-plan-2026-10-12.md` mục C, D; mẫu `materials/_templates/exercises.md`; sản phẩm mẫu `math-4-AI` Bài 07 (chỉ cách trình bày); ghi chú và deck bản HEAD; `hw3.pdf` (bài 6, 7, 9), `hw04.pdf` (bài 1, 10); output đã nhúng của notebook (mục 7.2–7.4, nhiệm vụ 5–7).

### Danh sách bài

Mười bốn bài: nhận biết 2, tính toán hoặc chứng minh 8, vận dụng 4. Bộ đếm dùng chung với ghi chú; 04.7–04.9 (Bài tập củng cố) không chép lại, nên `note_check.py` báo khoảng trống 7, 8, 9 đúng như dự kiến.

| Số hiệu | Mức | Mạch | Nguồn | Mục tiêu | Trùng trang chiếu |
|---|---|---|---|---|---|
| 04.16 | nhận biết | 1 | Bài giảng gốc tr. 5, 17–18; Ví dụ 04.1 | 1 | A05 (`#/1/9`, lời giải fragment cùng trang); câu (c) mới |
| 04.3 | nhận biết | 4 | ghi chú Bài tập 04.3 | 3 | D06/D06b (`#/4/9`, `#/4/10`) |
| 04.1 | tính toán | 2 | ghi chú Bài tập 04.1 | 1 | B08/B08b (`#/2/12`, `#/2/13`) |
| 04.10 | chứng minh, tính toán | 2 | hw3 bài 6; Hệ quả 04.6(c) | 1 | không |
| 04.2 | tính toán | 3 | ghi chú Bài tập 04.2 | 2 | C07/C07b (`#/3/9`, `#/3/10`) |
| 04.17 | tính toán | 3 | số liệu sư phạm chuyển từ giai đoạn I (Ví dụ 04.10 cũ, phần 2–3) | 2 | không |
| 04.12 | tính toán | 4 | hw3 bài 9 | 3, 4 | không |
| 04.4 | tính toán | 5 | ghi chú Bài tập 04.4 | 4 | E08/E08b (`#/5/15`, `#/5/16`) |
| 04.11 | chứng minh | 5 | hw3 bài 7; Bổ đề 04.2 | 4 | không |
| 04.5 | tính toán | 6 | ghi chú Bài tập 04.5 | 5 | F06/F06b (`#/6/9`, `#/6/10`) |
| 04.13 | vận dụng | 5 | hw04 bài 10 | 4 | không; nối tiếp ví dụ E06c (`#/5/14`) |
| 04.14 | vận dụng [Lập trình] | 6 | notebook mục 7.3–7.4, nhiệm vụ 5 | 4, 5 | không |
| 04.15 | vận dụng [Lập trình] | 6 | notebook nhiệm vụ 7; Đọc thêm; Puterman §6.5 | 3, 5 | không |
| 04.6 | vận dụng (tổng hợp) | 7 | ghi chú Bài tập 04.6 | 4, 5 | G04/G04b (`#/7/6`, `#/7/7`) |

Lời giải của sáu bài trùng deck (04.1–04.6) cho cùng kết quả với ghi chú và trang lời giải; "Kiểm tra lại" bổ sung lỗi thường gặp, phần lớn lấy từ ghi chú diễn giả của trang lời giải. Mọi liên kết `#/h/v` được kiểm bằng Playwright (server tĩnh cổng 8799): mỗi liên kết mở đúng `data-slide-id` và tiêu đề; sáu trang tiêu đề mạch mở ở `#/2/1`…`#/7/1`.

### Sai lệch so với kế hoạch C và lý do

| vị trí | kế hoạch C | đã làm | lý do |
|---|---|---|---|
| 04.16 | không có | thêm bài nhận biết trùng A05 | Brief đòi mỗi mức ≥ 2 bài; kế hoạch C chỉ có 04.3 ở mức nhận biết. A05 là bài tập duy nhất của mạch 1 có lời giải trên mặt trang |
| 04.17 | không có | thêm bài cải thiện từ $\pi_u$ | Mục "Chuyển cho `exercises.md`" của giai đoạn I; kiểm Định lý 04.13 với $\pi$ ngẫu nhiên, điều Bài tập 04.2 không kiểm |
| 04.11 | mạch 3 | mạch 5 | Bài chứng minh tính đơn điệu của $T_*$; $T_*$ chỉ được định nghĩa ở mạch 5 (Định nghĩa 04.22). Tính đơn điệu của $T_\pi$ đã là Bổ đề 04.2, nên bài không lặp lại phần đó mà thêm hệ quả chặn hai phía $v_*$ |
| 04.12 | đến $\pi_1=(\mathrm b,\mathrm a,\mathrm a)$ | thêm câu (e): đánh giá $\pi_1$, kiểm ổn định | Hoàn tất một lần lặp chính sách trên mô hình ngẫu nhiên; $v_*=(7220,7420,7600)/461$ |
| 04.13 | trùng đề G03 (bài tự làm) | không trùng; G03 đã bỏ khỏi deck ở giai đoạn II | Phần đầu G03 thành ví dụ E06c; dòng Nguồn dẫn tới E06c. Thêm câu (d) kiểm $v_*$ (tính bằng chương trình) tại $\mathrm c_4$ |
| 04.14 | đối chiếu số đo với chặn | thêm câu (d): $\Delta_*(V_k)\le\gamma^k\rho_k$ | Giải thích có chứng minh vì sao số đo không vượt chặn; không khẳng định tính chất của $\rho_k$ trên MDP ước lượng |
| 04.15 | ký hiệu $m$ của notebook | ký hiệu $\ell$ | Ghi chú dùng $m$ cho số hành động và $\ell$ ở mục Đọc thêm. Thêm câu (a)–(c) tính tay và chạy trên mô hình hai trạng thái vì notebook chưa nhúng kết quả nhiệm vụ 7 |
| bảng mạch | chỉ bài của tệp | thêm "ghi chú: 04.7, 04.8" (mạch 5), "ghi chú: 04.9" (mạch 6) | Khớp cách xếp của deck G05 |

### Số liệu đã tính lại (script Python thuần trong `scratchpad/ex04/calc2.py`)

- 04.16: $3{,}71$; $G_0=2+9=11$; lỗi chỉ số $3{,}339$.
- 04.10: $\det(I-0{,}9P_{\pi_0})=0{,}1$, $v_{\pi_0}=(10,11)$; $\det(I-0{,}9P_{\pi_u})=0{,}1$, nghịch đảo $\bigl[\begin{smallmatrix}5{,}5&4{,}5\\4{,}5&5{,}5\end{smallmatrix}\bigr]$, $v_{\pi_u}=(14,16)$; $\gamma=1$: định thức $0$.
- 04.17: $q_{\pi_u}=13{,}6;14{,}4;14{,}6;17{,}4$; $v_{(\mathrm b,\mathrm b)}=(27,30)$; bảng một lượt quét $(0{,}5;2{,}5)$ cho $1{,}45;2{,}25$.
- 04.12: $V_1=(1,2,2)$, tham lam $(\mathrm b,\mathrm a,\mathrm a)$ (cũng tham lam theo $V_1$: $2{,}8$; $2{,}9$; $3{,}8$); $v_{\pi_0}=(10,11,9)$; $q_{\pi_0}$: $8{,}55/10$, $11/8{,}9$, $11{,}9/9$; $v_{\pi_1}=(7220,7420,7600)/461\approx(15{,}662;16{,}095;16{,}486)$; $q_{\pi_1}$: $14{,}466/15{,}662$, $16{,}095/13{,}486$, $16{,}486/14{,}095$; lặp giá trị 3 000 lượt cho cùng $v_*$.
- 04.11: $T_*(30,30)=(28,30)$, $T_*(28,30)=(27,30)$; $T_*(0,0)=(1,3)$, $T_*(10,11)=(10;12{,}9)$.
- 04.13: $V_1=(-1;-1;-1;7{,}8;0)$ (nhánh trái tại $\mathrm c_4$: $0{,}1$); $V_2=(-1{,}9;-1{,}9;4{,}436;8{,}412;0)$, nhánh trái tại $\mathrm c_3$: $-1{,}108$; $v_*\approx(2{,}6589;4{,}4171;6{,}6393;9{,}2281;0)$, trùng nghiệm hệ tuyến tính của chính sách luôn đi phải; $Q_{v_*}(\mathrm c_4,\cdot)\approx5{,}711/9{,}228$; Thuật toán 04.28 với $\theta=0{,}01$ dừng ở $k=12$, phần dư $0{,}0087$, sai số thật $0{,}018$.
- 04.14: $\ln\theta/\ln\gamma=65{,}56;148{,}19;916{,}42;1975{,}74$ → $66;149;917;1976$, khớp notebook mục 7.4 (số đo $65;143;736;1315$ lấy nguyên từ output đã nhúng); xấp xỉ $69;152;921;1981$; $0{,}9^{65}\approx1{,}06\cdot10^{-3}$, $0{,}9^{66}\approx9{,}55\cdot10^{-4}$; lỗi $\theta=\kappa$: $459$.
- 04.15: $\ell=1$ ba vòng $(1,2)$, $(1{,}9;4{,}8)$, $(4{,}32;7{,}32)$, phần dư $2{,}8$; $2{,}52$; $2{,}268$; dừng theo "chính sách không đổi" ở vòng 3, sai số $22{,}68$ = chặn; $\theta=0{,}01$: $\ell=1$: 55 vòng/110 phép, $\ell=5$: 12/72, $\ell=20$: 4/84.
- 04.1–04.6: số liệu trùng ghi chú và deck ($2{,}71$; $3{,}71$; $0{,}81$; $8{,}1$; $10$; $27$; $3{,}122$; $4{,}58$; $6{,}2$; $8$; $10$; giới hạn $10$; phần dư toàn bảng tại $(10,0)$ là $11$; $17$; $170$).

### Tự kiểm `no-ai-slop` (Edit)

Phạm vi: toàn tệp (đoạn mở, hướng dẫn, đề, gợi ý, lời giải, tài liệu tham khảo). Đối chiếu `eval.md`: đạt. Đã sửa khi tự kiểm: một tương phản "…, không phải quy luật chung" (04.15(c)) viết lại thành câu khẳng định; chữ "tình cờ" (04.15(b)) thay bằng dẫn chứng Ví dụ 04.12; danh sách lỗi của 04.12 bỏ ví dụ "cực đại trong trung bình" không rõ nghĩa, thay bằng lỗi cụ thể có số. Không câu hỏi tu từ, không "hãy" ngoài đề bài, không "Đáp án", một dấu gạch dài duy nhất ở tiêu đề tệp theo mẫu. Hai câu "không phải…" còn lại chép từ ghi chú và deck (04.3, 04.1), giữ để lời giải trùng nguyên văn.

### Kết quả kiểm

- `note_check.py`: 9 692 từ; 14 `exercise`, 14 `hint`, 14 `solution`, không khối lạ hay lồng; bộ đếm Bài tập 04.1–04.6, 04.10–04.17, không trùng; khoảng trống 04.7–04.9 là các bài của ghi chú; 0 dấu `\(`/`\[`; mẫu "trang chiếu" khớp 8 dòng, đều là dòng "Trùng trang chiếu" hoặc câu mô tả quan hệ với bộ trang chiếu.
- `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html exercises` (viewer cổng 8766): 1600×900 và 390×844, 0 lỗi KaTeX, 42 khối, 28 khối gập, 0 lỗi console, 0 yêu cầu hỏng hoặc ra ngoài, không tràn ngang. Ảnh chụp đầu tệp và lời giải 04.15 ở 1600×900 đã xem: bảng và công thức hiển thị đúng.
- `git diff --check` sạch.

### Đề nghị sửa deck và ghi chú (không sửa trong đợt này)

| đối tượng | đề nghị |
|---|---|
| Deck L04-G05 | Thay "Tệp bài tập: chưa có" bằng liên kết viewer `material-viewer.html?doc=materials/lec-04/exercises.md&deck=…`; bổ sung số hiệu 04.10–04.17 vào bảng `Mạch \| Bài tập` (mạch 1: 04.16; 2: 04.10; 3: 04.17; 4: 04.12; 5: 04.11, 04.13; 6: 04.14, 04.15), giữ trần 6 dòng |
| `storyboard.md`, dòng "Khối 30 phút" | "dự kiến Bài tập 04.13" → "Bài tập 04.13"; thêm 04.14, 04.15 cho phần notebook |
| Ghi chú, mục Đọc thêm (lặp chính sách cải biên) | Có thể dẫn Bài tập 04.15 cạnh câu về nhiệm vụ 7 |
| Notebook, ô Markdown nhiệm vụ 7 | Đổi $m$ thành $\ell$ (trong ghi chú $m$ là số hành động), theo quyền sửa ô Markdown của giai đoạn III |

### Rà soát ba vai và sửa (giai đoạn III)

- Ba tác tử rà soát chỉ đọc, `general-purpose`, `claude-opus-5-5`, mức `high`: TOAN (`scratchpad/exrev-04-TOAN.md`; 1 trung bình, 6 nhẹ), SV (`scratchpad/exrev-04-SV.md`; 5 trung bình, 9 nhẹ), PB (`scratchpad/exrev-04-PB.md`; 4 trung bình, 12 nhẹ). Không có phát hiện chặn bàn giao hay nghiêm trọng.
- Biên tập viên: chính tác tử soạn (Opus 5.5, `high`), theo quyết định của điều phối viên; `no-ai-slop` chế độ Edit. Không commit.

| mã | mức độ | vị trí | xử lý | trạng thái |
|---|---|---|---|---|
| TOAN-1 | trung bình | 04.15 Kiểm tra lại | Lỗi "khởi động lại $V\leftarrow0$": bảng luôn là $T_\pi^\ell0$, sai số $\gamma^\ell\lVert v_\pi\rVert_\infty$ không giảm; phần dư đứng yên $2{,}7$ / $1{,}771$ / $0{,}365$ với $\ell=1,5,20$. Ngưỡng $\ell$ tính lại bằng `scratchpad/ex04/restart.py`: thuật toán dừng khi $\ell\ge55$ (báo cáo TOAN ước "khoảng 80"); tệp ghi $\ell\ge55$ | đã sửa |
| TOAN-2 | nhẹ | 04.14 Kiểm tra lại; review-log | $0{,}9^{66}\approx9{,}55\cdot10^{-4}$ | đã sửa |
| TOAN-3 | nhẹ | 04.11(c) | "Theo chứng minh (b), $W_0\ge W_1\ge W_2\ge\cdots\to v_*$, nên $v_*\le W_2$" | đã sửa |
| TOAN-4 | nhẹ | 04.12(e) | Câu cuối tách tham lam theo $V_0$ và theo $V_1$, kèm ba so sánh $1{,}35<2{,}8$; $2{,}9>0{,}8$; $3{,}8>0{,}9$ | đã sửa |
| TOAN-5 | nhẹ | 04.10 (câu $\gamma=1$, nay là (d)) | "từ $V_0=(0,0)$, … $V_k=(k,k+1)$ với $k\ge1$" | đã sửa |
| TOAN-6 | nhẹ | 04.13 Nguồn | Ghi rõ quy ước biên $\mathrm c_1$ và thưởng trượt vào $\mathrm c_5$ lấy theo trang E06c; câu hỏi do bài đặt | đã sửa |
| TOAN-7 = PB-3 | nhẹ / trung bình | 04.14 lời giải | Bỏ "lệch vài đơn vị", viết "có thể khác" | đã sửa |
| SV-1, SV-2 | trung bình | đề 04.1, 04.3, 04.5, 04.6, 04.12, 04.17 | Thêm đoạn "Các kết quả dùng lại" vào mục Hướng dẫn: (2.2) và Định lý 04.13(a)(b), Hệ quả 04.8(a), Hệ quả 04.27, Định nghĩa 04.16, Định lý 04.32 (kèm cấu trúc đoạn phủ của chứng minh); đề giữ dẫn bằng tên | đã sửa |
| SV-3 = PB-2 | trung bình | 04.14 | Đổi thứ tự: (c) chứng minh $\Delta_*(V_k)\le\gamma^k\rho_k$, (d) [Lập trình] sửa `value_iteration` để ghi $\Delta_*(V_k)/\gamma^k$ và $\rho_k$ (đệ quy $u_k=P_{\pi_k}u_{k-1}$), kiểm bất đẳng thức tại mọi $k$; đề bỏ bốn số đo; bảng (a) bỏ cột "Đo được"/"Tỉ số", chuyển sang lời giải (d); thêm số kiểm $\Delta_*(V_{736})/0{,}99^{736}\approx0{,}16$ từ output nhúng; Nguồn ghi mục 7.2–7.4 và ý "số lượt quét" của nhiệm vụ 5 | đã sửa |
| SV-4 | trung bình | 04.10(a), 04.11(a), 04.12(a), 04.13(d) | 04.10(a) bỏ (gộp vào "Nhắc lại:"); 04.11(a) chú thích ra câu văn; 04.12(a) tách hai giá trị nhìn trước tại $\mathrm s_0$; 04.13(d) rút số hạng, chú thích ra câu văn. Đo lại ở 1600×900: 0 công thức hiển thị rộng hơn cột | đã sửa |
| SV-5 = PB-1 | trung bình | 04.17 Nguồn | Bỏ nhãn quy trình | đã sửa |
| PB-4 | trung bình | 04.10 | (a)–(b) cũ gộp thành dòng "Nhắc lại:" (Hệ quả 04.6(c), Định lý 03.28); giữ hai phép tính $\pi_0$, $\pi_u$ và trường hợp $\gamma=1$; thêm câu (c) chuỗi Neumann $(I-\gamma P_\pi)^{-1}=\sum_k\gamma^kP_\pi^k$, phần tử không âm, tổng hàng $\le1/(1-\gamma)$, ý nghĩa $(P_\pi^kr_\pi)(s)=\mathbb E_\pi[R_{k+1}\mid S_0=s]$, kiểm số $I+9P_{\pi_0}$, $I+9P_{\pi_u}$ (dùng $P^2=P$); đổi tiêu đề | đã sửa |
| SV nhẹ | nhẹ | đoạn mở | Câu nói thứ tự trong mỗi mức theo mạch; 04.10, 04.11, 04.12 dài hơn | đã sửa |
| SV nhẹ | nhẹ | 04.16(b) | Hỏi "thông tin của mô hình (bảng ở mục Hướng dẫn)" | đã sửa |
| SV nhẹ | nhẹ | 04.3 đề, gợi ý | Đề cho $v_{(\mathrm a,\mathrm b)}=(10,30)$, $v_{(\mathrm b,\mathrm b)}=(27,30)$; gợi ý dùng hai bảng đó | đã sửa |
| SV nhẹ | nhẹ | 04.13(b) | Thêm $Q_{V_1}(\mathrm c_4,\cdot)=8{,}412/0{,}082$ | đã sửa |
| SV nhẹ | nhẹ | 04.13 Kiểm tra lại | Thay phép kiểm tổng xác suất bằng thế $v_*$ tại $\mathrm c_3$ ($\approx6{,}639$); lỗi thứ ba nói rõ $6{,}02$ là đại lượng khác | đã sửa |
| SV nhẹ | nhẹ | 04.15(d) | "số vòng dự kiến"; gợi ý và lời giải nêu `bellman_pi`, `lookahead`, `greedy_keep_ties` | đã sửa |
| SV nhẹ, PB nhẹ | nhẹ | 04.17 Kiểm tra lại | Bỏ lỗi thứ ba, còn hai lỗi | đã sửa |
| SV nhẹ | nhẹ | dòng Mức độ | "Mục tiêu học tập N của ghi chú"; đoạn Hướng dẫn nói số thứ tự là của danh sách năm mục tiêu trong ghi chú | đã sửa |
| SV nhẹ | nhẹ | tiêu đề 04.2 | "Cải thiện từ chính sách π₁" (ký tự Unicode, mục lục viewer giữ chỉ số) | đã sửa |
| PB nhẹ | nhẹ | Hướng dẫn | "notebook viết $m$ cho $\ell$ ở nhiệm vụ 7"; "biến `theta` cho góc cột (ghi chú viết $\phi$)" thay cụm "chữ theta" | đã sửa |
| PB nhẹ | nhẹ | 04.15(c) | Kết luận "nhỏ nhất ở $\ell=5$" gắn với cách đếm $\ell+1$; với $\ell=1$ có thể dùng lại $T_*V$ | đã sửa |
| PB nhẹ | nhẹ | 04.15 Nguồn | Bỏ Định nghĩa 04.34; thêm Ví dụ 04.16 cho câu (e) | đã sửa |
| PB nhẹ | nhẹ | 04.14(c)–(d) câu cuối | Bỏ tài liệu làm chủ ngữ; nối với bảng $\rho_k$ của câu (d) | đã sửa |
| PB nhẹ | nhẹ | 04.14 dòng Mức độ | Ghi lý do mục tiêu 4, 5 và vị trí mạch 6 (MDP ước lượng của Mục 5.4) | đã sửa |
| PB nhẹ | nhẹ | 04.1 Kiểm tra lại | "…, tức kết quả của cập nhật tại chỗ" | đã sửa |
| PB nhẹ | nhẹ | phủ mục tiêu 5 | Thêm 04.15(e): hai lượt quét lặp giá trị tại chỗ trên mô hình hai trạng thái với hai thứ tự; $\mathrm s_0,\mathrm s_1$ cho $(1,3)$, $(2{,}7;5{,}7)$ như đồng bộ, $\mathrm s_1,\mathrm s_0$ cho $(2{,}7;3)$, $(5{,}13;5{,}7)$; lời giải dạng bảng | đã sửa |
| PB nhẹ | nhẹ | 04.12(e) tính tay nặng | Gợi ý cho phép dùng máy tính bỏ túi ở (c), (e) | đã sửa |

Không bác bỏ phát hiện nào. Số hiệu không đổi (Bài tập 04.1–04.6, 04.10–04.17).

**Số liệu mới đã tính lại.** Chuỗi Neumann: $I+9P_{\pi_0}=\bigl[\begin{smallmatrix}10&0\\9&1\end{smallmatrix}\bigr]$, nhân $(1,2)$ cho $(10,11)$; $I+9P_{\pi_u}$ trùng nghịch đảo câu (b); lỗi bỏ $I$ cho $(9,9)$. 04.13: $Q_{V_1}(\mathrm c_4,\cdot)=0{,}082/8{,}412$; $Q_{v_*}(\mathrm c_3,\mathrm{phai})\approx6{,}6393$. 04.14: $0{,}99^{736}\approx6{,}13\cdot10^{-4}$, $9{,}88\cdot10^{-5}/6{,}13\cdot10^{-4}\approx0{,}16$. 04.15: khởi động lại từ $0$ cho phần dư đứng yên $2{,}7$; $1{,}7715$; $0{,}3647$, dừng khi $\ell\ge55$; lặp giá trị tại chỗ hai thứ tự như bảng trên.

**`no-ai-slop` (Edit) trên phần sửa.** Đối chiếu `eval.md`: đạt. Bỏ một tương phản "chứ không phải" (04.1), từ nhấn mạnh "tăng mạnh" (04.15), câu tài liệu làm chủ ngữ (04.14); không thêm câu hỏi tu từ hay "hãy" ngoài đề. Hai câu "không phải" còn lại chép từ ghi chú (04.3 lời giải, 04.2 gợi ý).

**Kiểm tra.** `note_check.py`: 11 199 từ; 14 `exercise`, 14 `hint`, 14 `solution`; bộ đếm 04.1–04.6, 04.10–04.17, khoảng trống 7–9 như dự kiến; 0 `\(`/`\[`. `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html exercises` (cổng 8766): 1600×900 và 390×844, 0 lỗi KaTeX, 42 khối, 0 lỗi console, 0 yêu cầu ngoài hoặc hỏng, không tràn ngang; đo thêm ở 1600×900 với mọi khối mở: 0 công thức hiển thị rộng hơn cột. Cảnh báo KaTeX strict về chữ Việt trong `\text{}` (không phải lỗi) được chấp nhận như ở ghi chú. 21/21 liên kết `#/h/v` mở đúng `data-slide-id` (Playwright, cổng 8799). `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, giai đoạn III, bài tập)

- Kiểm độc lập: `note_check.py` sạch (14 bài); viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 42 khối, 0 lỗi console, không tải ngoài; `git diff --check` sạch; chạy lại kịch bản khởi động lại $V\leftarrow0$ của Bài tập 04.15: dừng từ ℓ ≥ 55 (ℓ = 54 còn phần dư 0,0101), đúng như tệp ghi, thay cho ước lượng "khoảng 80" của vai rà toán. Ba vai rà soát chỉ đọc (Opus 5.5 high): 0 chặn, 0 nghiêm trọng; mọi mục trung bình đã sửa.
- Quyết định: **chấp nhận**; commit `feat(materials-04)`. Trang G05 của deck và nhóm "Bài tập" trên `index.html` cập nhật ở đợt sau.

## Đợt sửa 2026-10-14 — Đồng bộ trang bài tập về nhà

### Tác tử và phạm vi

- Vai: biên tập viên deck Bài 04 (sửa nhỏ, có kiểm), theo `scratchpad/brief_deck_homework_sync.md`. Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo lời gọi của điều phối viên. `no-ai-slop` chế độ Edit. Không commit.
- Tệp ghi: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` (chỉ trang L04-G05); `storyboard.md` (dòng "Khối 30 phút", bảng ngoại lệ mật độ, bảng trang vượt trần, dòng L04-G05, câu về G03); `outline.md` (dòng "Dãy năm ô trơn trượt" của bảng ví dụ); mục này. Không sửa ghi chú, `exercises.md`, CSS, `index.html`, SVG, notebook.

### Sửa trên L04-G05

- Bảng `Mạch | Bài tập` chuyển sang dạng ngang: hàng tiêu đề "Mạch 1…7" (khớp `#/N`), hàng "Tệp bài tập" theo đúng bảng mạch của `exercises.md` (1: 04.16; 2: 04.1, 04.10; 3: 04.2, 04.17; 4: 04.3, 04.12; 5: 04.4, 04.11, 04.13; 6: 04.5, 04.14, 04.15; 7: 04.6), hàng "Chỉ trong ghi chú" (5: 04.7, 04.8; 6: 04.9). Bảng cũ hai hàng chỉ có 04.1–04.9.
- Dòng "Ghi chú bài giảng · Tệp bài tập: chưa có" thay bằng hai liên kết viewer "Ghi chú bài giảng · Bài tập"; liên kết thứ hai là `material-viewer.html?doc=materials/lec-04/exercises.md&deck=lecture-04-giai-mdp-bang-quy-hoach-dong.html`.
- Giữ dòng "Tài liệu đọc:" và dòng nối Bài 05.
- Ghi chú diễn giả viết lại (133 âm tiết): 04.1–04.6 có lời giải trên trang chiếu, cùng đề và kết quả trong ghi chú và tệp bài tập; 04.16 lấy hai câu của bài tập lợi tức ở mạch mở đầu, thêm câu tính $G_0$; 04.10–04.17 chỉ trong tệp bài tập (04.13 tính tiếp dãy năm ô trơn trượt; 04.14, 04.15 có phần lập trình trên notebook CartPole rời rạc hóa); 04.7–04.9 là bài tập củng cố của ghi chú; giữ câu về Ví dụ 4.1 của Sutton và Barto.
- Mật độ (`density.py`): 60 → 63 âm tiết, 6 → 6 dòng, dòng dài nhất 13 → 17, 0 công thức hiển thị. Script gắn cờ vì vượt 60; trang thuộc mạch tổng kết nên áp trần 80, ngoại lệ ghi trong `storyboard.md` mục "Ngoại lệ mật độ".

### Đề nghị sửa deck và ghi chú của giai đoạn III

| đối tượng | đề nghị | xử lý | trạng thái |
|---|---|---|---|
| Deck L04-G05 | Liên kết viewer bài tập; thêm 04.10–04.17 vào bảng theo mạch, giữ trần 6 dòng | Làm như trên; bảng ngang ba hàng giữ trang ở 6 dòng | đã sửa |
| `storyboard.md`, dòng "Khối 30 phút" | Bỏ "dự kiến" trước Bài tập 04.13; thêm 04.14, 04.15 cho phần notebook | Đã sửa; câu cuối mục quyết định từng trang ("dự kiến 04.13") cũng sửa thành "Bài tập 04.13 của tệp bài tập"; `outline.md` dòng dãy năm ô trơn trượt dẫn Bài tập 04.13 | đã sửa |
| Ghi chú, mục Đọc thêm | Dẫn Bài tập 04.15 cạnh câu về nhiệm vụ 7 | Ngoài phạm vi tệp của đợt này (brief cấm sửa `lecture-note.md`) | để lại cho điều phối viên |
| Notebook, ô Markdown nhiệm vụ 7 | Đổi $m$ thành $\ell$ | Ngoài phạm vi tệp của đợt này | để lại cho điều phối viên |

Không có đề nghị mức nhẹ nào khác cho deck (ghi chú diễn giả, dòng Nguồn, ký hiệu) trong mục giai đoạn III.

### Tự kiểm `no-ai-slop` (Edit)

Phạm vi: mặt trang và ghi chú diễn giả của L04-G05. Đối chiếu `eval.md`: đạt. Không câu hỏi tu từ, không mô tả quy trình hay nhãn vai trong ghi chú diễn giả, không tương phản "không phải … mà …", không gạch dài.

### Kết quả kiểm

- `deck_check.py lecture-04-giai-mdp-bang-quy-hoach-dong.html … L04-G05` (server tĩnh cổng 8799, cwd kho) ở 1600×900 và 390×844: 78 trang, 0 lỗi/cảnh báo console, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu lỗi, không cuộn ngang. Danh sách "overflow"/"small_font" của script là dương tính giả đã biết (phần tử phụ của KaTeX) và không chứa L04-G05 ở cột "overflow". Ảnh L04-G05 ở hai cỡ đã xem: bảng bảy cột vừa khung, ô dài xuống hai dòng, không chồng lấn; số trang `7.10` khớp `#/7/10`.
- Playwright (cổng 8766): từ trang L04-G05 mở hai liên kết; "Ghi chú bài giảng" hiện tiêu đề "Bài 04 — Giải MDP bằng quy hoạch động", "Bài tập" hiện "Bài tập Bài 04 — Giải MDP bằng quy hoạch động". `check_note.py 04 … exercises`: 1600×900 và 390×844, 0 lỗi KaTeX, 42 khối, 0 lỗi console, 0 yêu cầu ngoài hoặc hỏng, không tràn ngang.
- `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ trang bài tập về nhà)

- Tác tử biên tập deck (general-purpose, claude-opus-5-5, high). Kiểm độc lập: trang L04-G05 63 âm tiết (trần 80 của trang tổng kết, ngoại lệ ghi storyboard); Playwright 1600×900 và 390×844 toàn deck: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang; liên kết viewer bài tập mở được; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-04)`.

## Đợt sửa 2026-10-14 — Đồng bộ chéo ghi chú

### Tác tử và phạm vi

- Vai: tác tử biên tập ghi chú bài giảng Bài 04 (sửa nhỏ, viết tệp), theo `scratchpad/brief_note_crosssync.md`. Loại `general-purpose`, mô hình Opus 5.5 (`claude-opus-5-5`), mức `high` theo lời gọi của điều phối viên (điều phối viên đối chiếu với lời gọi công cụ). `no-ai-slop` chế độ Edit. Không commit.
- Tệp ghi: `2627-1/materials/lec-04/lecture-note.md`; mục này của `review-log.md`. Không sửa deck, `exercises.md`, outline, storyboard, notebook, SVG, CSS.
- Căn cứ: `planning/quyet-dinh-chuan-2026-10-12.md` (mục 1, 2, 4); các đề nghị còn mở cho ghi chú trong mục "Đề nghị sửa deck và ghi chú (không sửa trong đợt này)" của giai đoạn III và bảng "Đề nghị sửa deck và ghi chú của giai đoạn III" của đợt đồng bộ trang bài tập về nhà; `exercises.md` đã commit; ghi chú Bài 03 đã commit (`8aeeb31`) cho số hiệu 03.k; notebook (chỉ đọc) cho quy ước ký hiệu.
- Không đổi số hiệu kết quả, ví dụ, bài tập, tình huống hay `note-topic-id` (`note_check.py`: bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng).

### Xử lý từng đề nghị và việc của brief

| vị trí trong ghi chú (dòng mới) | đề nghị hoặc việc | xử lý | trạng thái |
|---|---|---|---|
| Đọc thêm, gạch "Lặp chính sách cải biên" (dòng 1794) | Dẫn Bài tập 04.15 cạnh câu về nhiệm vụ 7 (giai đoạn III; đồng bộ trang bài tập về nhà); nêu 04.10–04.17 | Thêm: notebook "viết $m$ cho $\ell$"; Bài tập 04.15 của tệp bài tập (liên kết viewer) tính tay ba vòng với $\ell=1$ trên mô hình hai trạng thái, đếm bằng chương trình số vòng và số phép áp dụng toán tử với $\ell\in\{1,5,20\}$, rồi chạy nhiệm vụ 7 trên CartPole rời rạc hóa; một câu nêu sáu bài còn lại 04.10–04.14, 04.16, 04.17 và chỗ liệt kê | đã sửa |
| Bảng ký hiệu, đoạn quy ước sau bảng (dòng 68) | Notebook viết $m$ cho $\ell$ và `theta` cho $\phi$; chỉ ghi câu quy ước trong ghi chú, không sửa notebook | Câu tương ứng ký hiệu của bài thực hành đổi thành: chữ theta (biến `theta` trong mã, $\theta$ và $\dot\theta$ trong công thức) cho góc cột và vận tốc góc, $m$ cho số lần áp dụng $T_\pi$ mỗi vòng của lặp chính sách cải biên ở nhiệm vụ 7; chương dùng $\theta$, $\kappa$, $\phi$, $\dot\phi$, $\ell$ vì $m$ đã chỉ số hành động tối đa. Khớp mục "Hướng dẫn và ký hiệu" của `exercises.md` | đã sửa |
| Mục 5.4, đoạn sau hình `dp04-cartpole-bins.svg` (dòng 1497) | Như trên (phần ở Mục 5.4) | Thêm một câu: bài thực hành viết góc cột là $\theta$ (biến `theta`), chỉ số khoảng $b_\theta$; chương viết $\phi$, $b_\phi$, còn $\theta$ là ngưỡng dừng. Đã kiểm notebook: ô Markdown dùng $\theta$, $\dot\theta$, $b_\theta$, $b_{\dot\theta}$ | đã sửa |
| Mục tiêu học tập (dòng 7–11, 13) | Brief việc (3): mục tiêu dẫn tới `exercises.md` | Mỗi mục tiêu thêm "tệp bài tập: …" theo dòng "Mức độ" của `exercises.md` (1: 04.10, 04.16; 2: 04.17; 3: 04.12, 04.15; 4: 04.11–04.14; 5: 04.14, 04.15); thêm một câu có liên kết viewer: Bài tập 04.1–04.9 nằm trong chương, tệp bài tập chép lại 04.1–04.6 và thêm 04.10–04.17, cùng bộ đếm | đã sửa |
| Bài tập củng cố, đoạn mở (dòng 1684) | Brief việc (3): dòng mở dẫn tới `exercises.md` và nêu số bài mới một câu | Liên kết viewer; câu liệt kê tám bài: 04.10 dạng ma trận và chuỗi Neumann, 04.11 tính đơn điệu của $T_*$, 04.12 MDP ba trạng thái, 04.13 dãy năm ô trơn trượt, 04.14 số lượt quét theo $\gamma$ trên CartPole rời rạc hóa, 04.15 lặp chính sách cải biên (cả hai có phần lập trình), 04.16 lợi tức của chính sách ban đầu, 04.17 cải thiện từ chính sách ngẫu nhiên đều | đã sửa |
| Tóm tắt chương, dòng số hiệu (dòng 1648) | Kéo theo | "Bài tập 04.1–04.9 (tệp bài tập thêm 04.10–04.17)" | đã sửa |
| Kiến thức tiên quyết và các chỗ dẫn Bài 03 (dòng 17, 19–24, 141, 451, 461, 670, 754, 1752) | Quyết định chung mục 4 và giới hạn ghi ở giai đoạn I: đợt đồng bộ thay "ghi chú Bài 03, Mục k" bằng số hiệu 03.k | Giữ cách dẫn theo mục, thêm số hiệu đã đối chiếu với tiêu đề khối trong ghi chú Bài 03: Định nghĩa 03.7; Định nghĩa 03.9, Mệnh đề 03.11, Bổ đề 03.18; Định nghĩa 03.13, 03.15, 03.16; Định lý 03.21, Mệnh đề 03.22, 03.23; Mệnh đề 03.27, Định lý 03.28 (dòng 141: 03.21, 03.28; Bước 1 của chứng minh Hệ quả 04.6: 03.11, 03.21; Bước 4: 03.28(a); dòng 670, 1752: 03.22; dòng 754: 03.23). Câu quy ước ở dòng 17 nói số hiệu 03.k là của ghi chú Bài 03. Cách dẫn này khớp `exercises.md` (Bài tập 04.10 dẫn Định lý 03.28) | đã sửa |
| Ký hiệu theo quyết định chung | Brief việc (2): $P_\pi$, $r_\pi$, $T_\pi$, $T_*$ chỉ số dưới; tên trạng thái chữ đứng; "hầu chắc chắn"; "quá trình quyết định Markov" | Quét bằng regex: 0 lần $P^\pi$, $r^\pi$, $T^\pi$, $T^*$; 0 tên trạng thái $s_k$, $c_k$ nghiêng (mọi chỗ là $\mathrm s_k$, $\mathrm c_k$, $\mathrm{trai}$, $\mathrm{phai}$); 0 "gần chắc chắn", "quy trình quyết định", "tác nhân", "tổng thưởng", "giữ hòa". $V^\pi$, $Q^\pi$ chỉ xuất hiện ở câu tương ứng với giáo trình *Học máy thống kê*, đúng chủ đích. Chương không dùng "hầu chắc chắn" | không cần sửa (đã kiểm) |

Không từ chối đề nghị nào. Đề nghị đổi $m$ thành $\ell$ trong ô Markdown nhiệm vụ 7 của notebook vẫn để lại cho điều phối viên (brief cấm sửa notebook); ghi chú và tệp bài tập đã nêu quy ước nên không phụ thuộc vào việc sửa đó.

### Đề nghị sửa deck

Không có. Deck đã commit dùng $T_\pi$, $T_*$, $P_\pi$, $r_\pi$ chỉ số dưới, $\phi$ cho góc cột, tên trạng thái chữ đứng; không có chỗ nào ghi $P^\pi$, $T^\pi$ hay chữ theta cho góc. Deck không nhắc lặp chính sách cải biên nên không cần quy ước $m$/$\ell$.

### Tự kiểm `no-ai-slop` (Edit)

Phạm vi: mọi câu thêm hoặc sửa trong bảng trên. Đối chiếu `eval.md`: đạt. Không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ, không dấu gạch dài mới, không tương phản "không phải … mà …". Đã sửa khi tự kiểm: câu Đọc thêm bản đầu nói Bài tập 04.15 "so số vòng với $\ell\in\{1,5,20\}$" mà không nói phần đó chạy bằng chương trình và phần (d) chạy trên CartPole, viết lại theo đúng đề 04.15; câu liệt kê bài ở mục Bài tập củng cố bản đầu gộp 04.14, 04.15 thành "trên CartPole rời rạc hóa", trong khi 04.15(a)–(c) chạy trên mô hình hai trạng thái, tách thành hai mục; câu Mục 5.4 bản đầu chỉ nói biến `theta` trong mã, bổ sung $\theta$, $b_\theta$ trong ô Markdown của notebook.

### Kết quả kiểm

- `note_check.py`: 25 666 từ; 96 khối; bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng; 0 dấu `\(`/`\[`. Hai lần khớp mẫu "trang chiếu" là dòng bản đồ chủ đề có từ trước.
- `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html` (server `reloadserver` cổng 8766, cwd kho): 1600×900 và 390×844, 0 lỗi KaTeX, 96 khối, 0 lỗi console, 0 yêu cầu hỏng hoặc ra ngoài, không tràn ngang.
- Playwright (cổng 8766): ghi chú có 3 liên kết tới `exercises.md`; mở liên kết đầu hiện tiêu đề "Bài tập Bài 04 — Giải MDP bằng quy hoạch động".
- `git diff --check` trên hai tệp của đợt sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ chéo ghi chú)

- Kiểm độc lập: `note_check.py` sạch; viewer 1600×900 và 390×844: 0 lỗi KaTeX, 0 lỗi console; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(materials-04)`.

### Quyết định của điều phối viên (2026-10-14, khép đợt Bài 04)

- Notebook CartPole viết `m` cho ℓ và `theta` cho φ: notebook không thuộc phạm vi đợt sửa 2026-10-12 (deck, ghi chú, bài tập); ghi chú và `exercises.md` đã nêu quy ước đối chiếu. Quyết định: **để lại** cho đợt sửa notebook, không sửa trong đợt này.

## Đợt sửa 2026-10-14 — Khép đợt: ký hiệu trong notebook

Vai: biên tập nhỏ notebook `materials/lec-04/thuc-hanh-cartpole-quy-hoach-dong.ipynb`, chỉ ô Markdown (agent `general-purpose` do điều phối viên tạo; mô hình và mức nỗ lực do điều phối viên ghi theo lời gọi công cụ). Không sửa ô mã, không xóa output, không chạy lại notebook. Sửa bằng script Python đọc/ghi JSON (`json.dumps(indent=1, ensure_ascii=False)`, đã kiểm ghi lại tệp gốc cho đúng từng byte trước khi sửa).

| Vị trí | Vấn đề | Sửa | Trạng thái |
| --- | --- | --- | --- |
| 18 ô Markdown (chỉ số ô 4, 6, 13, 16, 18, 20, 22, 23, 25, 27, 40, 41, 68, 70, 80, 84, 90, 93) | Notebook viết $\theta$, $\dot\theta$, $b_\theta$, $b_{\dot\theta}$, $m_\theta$, $m_{\dot\theta}$ cho góc cột; ghi chú (Mục 5.4, Ví dụ 04.17), `exercises.md` và deck viết $\phi$, $\dot\phi$, $b_\phi$ | Thay mọi `\theta` trong ô Markdown bằng `\phi` (77 chỗ). Dùng `\phi` như ghi chú và deck, không dùng `\varphi`, để glyph khớp. Notebook không dùng $\theta$ cho ngưỡng dừng (ngưỡng là $\eta$), nên không có chỗ nào phải giữ | đã sửa |
| Ô 93, nhiệm vụ 7 | "$m$ lần áp dụng $T_\pi$ … với $m\in\{1,5,20\}$"; ghi chú và `exercises.md` viết $\ell$ | Đổi hai chỗ thành $\ell$. Giữ $m$ ở nhiệm vụ 2 ("cho $m$ khoảng", đi cùng biểu thức mã `m + 1`) và $m_j$ ở mục 4 (số điểm cắt), vì hai chữ đó không phải số lần áp dụng $T_\pi$ | đã sửa |
| Ô 0, sau bảng ký hiệu | Mã, output và nhãn đồ thị vẫn viết `theta`, `theta_dot`, $\theta$, $\dot\theta$ | Thêm một câu quy ước: "Trong mã, output và nhãn đồ thị, biến `theta` (cùng `theta_dot`, $\theta$, $\dot\theta$) là góc cột $\phi$ và vận tốc góc $\dot\phi$; nhiệm vụ 7 ở phần 10 viết $\ell$ cho số lần áp dụng $T_\pi$ mỗi vòng của lặp chính sách cải biên, không có tham số `m` trong mã." Câu brief đề nghị nói "tham số `m` của nhiệm vụ 7", nhưng mã không có tham số `m` cho nhiệm vụ 7 (nhiệm vụ này không có khung hàm), nên câu được sửa cho đúng | đã sửa |

Kéo theo, ngoài phạm vi ghi của đợt này: ghi chú (dòng 68 và Mục 5.4, dòng 1497) và `exercises.md` (dòng 46) còn nói notebook viết $\theta$, $b_\theta$ cho góc cột và $m$ cho $\ell$. Sau đợt này, ô Markdown của notebook đã viết $\phi$ và $\ell$; chỉ mã và output còn `theta`. Để điều phối viên quyết định có sửa các câu đó không.

Kiểm: `json.load` đọc được; script so sánh trước/sau: 42 ô mã giống hệt (cả `outputs`, `execution_count`, `metadata`, `id`), mọi ô Markdown chỉ khác trường `source`, metadata notebook không đổi; sau sửa không còn `\theta` trong ô Markdown ngoài câu quy ước; `git diff --check` sạch. Tự kiểm `no-ai-slop` (Edit) trên câu quy ước thêm mới: đạt `eval.md` (không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ).

### Bổ sung: câu mô tả notebook trong ghi chú và tệp bài tập

Điều phối viên chấp nhận `\phi` và câu quy ước, rồi mở rộng phạm vi ghi sang `lecture-note.md` và `exercises.md` để các câu mô tả notebook khớp hiện trạng. Không đổi số hiệu.

| Vị trí | Trước | Sau | Trạng thái |
| --- | --- | --- | --- |
| Ghi chú, dòng 68 (câu tương ứng ký hiệu) | Notebook viết chữ theta cho góc cột và $m$ cho số lần áp dụng $T_\pi$; "chương này dùng $\theta$, $\kappa$, $\phi$, $\dot\phi$ và $\ell$, vì $m$ đã chỉ số hành động tối đa" | Notebook viết $\eta$, $\varepsilon$, chương này viết $\theta$, $\kappa$; ô Markdown của notebook viết $\phi$, $\dot\phi$, $b_\phi$ và $\ell$ như chương; chỉ mã, dòng in và nhãn đồ thị còn ghi `theta`, $\theta$; nhiệm vụ 7 không có tham số `m` trong mã | đã sửa |
| Ghi chú, Mục 5.4 (dòng 1497) | "Bài thực hành viết góc cột là $\theta$ … $b_\theta$" | Bài thực hành cũng viết $\phi$, $b_\phi$; riêng mã, dòng in và nhãn đồ thị ghi `theta` hoặc $\theta$, còn ở chương này $\theta$ là ngưỡng dừng | đã sửa |
| Ghi chú, Hướng dẫn đọc thêm, mục Lặp chính sách cải biên (dòng 1794) | "đề nghị thử $\ell\in\{1,5,20\}$ và viết $m$ cho $\ell$" | Bỏ vế "và viết $m$ cho $\ell$" vì notebook nay viết $\ell$. Dòng này không nằm trong danh sách của điều phối viên nhưng cũng là câu mô tả notebook, nếu giữ sẽ sai | đã sửa |
| `exercises.md`, Hướng dẫn và ký hiệu (dòng 46) | Notebook viết biến `theta` cho góc cột và $m$ cho số lần áp dụng $T_\pi$; "tệp này viết $\theta$, $\kappa$ và $\ell$, vì trong ghi chú $m$ là số hành động tối đa" | Notebook viết $\eta$, $\varepsilon$, tệp này viết $\theta$, $\kappa$; ô Markdown của notebook viết $\phi$, $\dot\phi$, $b_\phi$ và $\ell$ như ghi chú; chỉ mã, dòng in và nhãn đồ thị còn ghi `theta`, $\theta$; nhiệm vụ 7 không có tham số `m` trong mã | đã sửa |

Quét lại sau sửa: hai tệp không còn "chữ theta", $b_\theta$ hay "viết $m$ cho". Kiểm: `note_check.py` cho ghi chú (25 692 từ; bộ đếm chung 35, Ví dụ 18, Bài tập 9, không trống, không trùng; 0 dấu `\(`/`\[`) và cho tệp bài tập (14 bài; khoảng trống 04.7–04.9 có sẵn từ trước, vì ba bài này chỉ có trong ghi chú theo bộ đếm chung); `check_note.py 04 lecture-04-giai-mdp-bang-quy-hoach-dong.html` và bản `exercises` (server `reloadserver` cổng 8766, cwd kho), 1600×900 và 390×844: 0 lỗi KaTeX, 96 và 42 khối, 0 lỗi console, 0 yêu cầu hỏng hoặc ra ngoài, không tràn ngang; `git diff --check` sạch. Tự kiểm `no-ai-slop` (Edit) trên bốn câu sửa: đạt `eval.md` (không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ, không thêm khẳng định mới).

### Quyết định của điều phối viên (2026-10-14, khép đợt: ký hiệu notebook)

- Thay quyết định "để lại" trước đó: ô Markdown của notebook CartPole nay dùng $\phi$, $\dot\phi$, $b_\phi$, $\ell$; 42 ô mã và output giữ nguyên từng byte (điều phối viên so sánh với HEAD); ghi chú và `exercises.md` mô tả đúng hiện trạng; viewer 0 lỗi KaTeX; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(materials-04)`.

## Siết ghi chú theo chuẩn 2026-11 (2026-11-08)

Quy trình: `prompt_tighten_lecture_notes.md`. Chuẩn: `AGENTS.md`, `CLAUDE.md` học phần, `../CLAUDE.md` mục "The author's voice", `no-ai-slop` (Edit cho biên tập, Detect cho rà soát). Phạm vi ghi: `materials/lec-04/lecture-note.md`, `planning/lec-04/outline.md`, tệp này.

**Quyết định của người dùng ghi nhận ở đợt này:**

- Bỏ mục "Bản đồ chủ đề" khỏi ghi chú (2026-11-04). Phân loại bốn nhóm chuyển sang `outline.md`, mục "Phân loại chủ đề (chuyển từ ghi chú, 2026-11-08)", 13 hàng. Quyết định này thay yêu cầu bản đồ chủ đề trong `AGENTS.md` và `prompt_lecture_note_deck.md`.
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

**Rà toán:** 0 chặn bàn giao, 0 nghiêm trọng, 1 trung bình, 8 nhẹ.

Không lỗi số. Đã tính lại bằng phân số: Ví dụ 04.1–04.18, Bài tập 04.1–04.9, hai tình huống (đối chiếu đầu ra notebook), Bài tập 04.11–04.13 và 04.15–04.17 của `exercises.md`. Các chứng minh đều đúng: tính co, cận phần dư, cải thiện chính sách kể cả hòa, lặp chính sách dừng hữu hạn, tồn tại chính sách tối ưu, lịch bất đồng bộ.

Tất cả **chấp nhận**:

- **M4** (trung bình): kết Mục 3 dùng $v_*$, $\pi_*$ cho $(27,30)$ trước Định lý 04.25. Đã viết lại không dùng ký hiệu đó.
- **M1:** điều kiện dừng thiếu mắt xích $\Delta(V_k)\le\gamma^k\Delta(V_0)$.
- **M2:** "giá trị cuối" dễ đọc sai.
- **M3:** dẫn phản ví dụ sai chỗ.
- **M5:** câu cho mọi chính sách nhưng lý do chỉ cho chính sách xác định.
- **M6:** bộ nhớ $O(n)$ thành $O(nm)$ cho mảng $Q$.
- **M7:** Thuật toán 04.31 cần $K\ge1$.
- **M8:** Ví dụ 04.18 thiếu điều kiện hai hành động dùng chung mẫu của ô.
- **M9:** lời giải Bài tập 04.5(c) dẫn "Bước 2", phải là "Bước 3".

**Rà văn phong:** 59 phát hiện; 0 chặn bàn giao, 6 nghiêm trọng, 11 trung bình, 42 nhẹ.

- Nghiêm trọng: sáu câu về vị thế đoạn văn ở 194, 641, 836, 935, 1040, 1476.
- Mẫu khác:
  - 13 chỗ dẫn "ghi chú Bài 03, Mục k";
  - năm kết mục "Như vậy …";
  - đoạn đọc hình kể theo số mục;
  - "(đoạn sau Ví dụ 04.5)" lặp năm lần;
  - số trang nguồn trong thân bài;
  - tình huống chưa tự chứa.

Tất cả **chấp nhận**. Quyết định riêng:

- Số trang nguồn: bỏ trang Sutton & Barto, xóa đoạn trùng tài liệu tham khảo; giữ trang 17–18 và 25–28 của bài giảng gốc vì đó là nguồn của ví dụ chạy suốt.
- Danh sách Bài tập 04.10–04.17 chỉ giữ một chỗ, ngay sau mục tiêu.
- Thêm "(policy-stable)".

**Rà chuẩn giáo trình:** 29 phát hiện; 0 chặn bàn giao, 0 nghiêm trọng, 16 trung bình, 13 nhẹ. Các điểm chính:

- tiên quyết dẫn Bài 03 bằng "Mục k" và viết $v_\pi$ theo $G_t$, lệch Định nghĩa 03.15;
- mở Mục 1 bỏ giới hạn $n^3$ mà Bài 03 chuyển sang;
- thiếu "Trong thực hành" cho Định lý 04.25;
- sau Mệnh đề 04.18 chưa giải thích giả thiết đánh giá chính xác;
- tóm tắt theo mục chỉ ghi tên;
- thuật ngữ "chuẩn vô cùng" lệch "chuẩn cực đại" của Bài 03, 05, 06;
- câu nối ở hai phía năm ranh giới;
- Tình huống 04.1 chưa nêu số liệu tại chỗ.

Tất cả **chấp nhận**, kể cả các phần thêm G3, G11, G17, G19, G24; vòng kiểm tra lại độ chính xác đã xác nhận các phần này. Quyết định riêng:

- **G21: bác bỏ.** Không chuyển phép suy dẫn ra khỏi Thuật toán 04.31, vì đó là nội dung khối thuật toán.
- **G28:** không đổi đề Bài tập 04.8, chỉ thêm một dòng vào gợi ý.
- **Ký hiệu $M$ (số mẫu):** không đổi tên.

**Kiểm tra lại, mạch viết:** 0 chặn, 0 nghiêm trọng, 1 trung bình, 6 nhẹ, tất cả **chấp nhận** và đã sửa:

- **F1:** Tình huống 04.1 nay nêu tại chỗ quy tắc theo dấu góc và cấu trúc $3\cdot3\cdot6\cdot6=324$ ô.
- Câu lặp.
- Dẫn tiến (Nhận xét 04.29) đổi thành (Ví dụ 04.12).
- "44 lượt" thêm ngưỡng $0{,}1$.
- Đoạn cụt.
- Thêm tên "đánh giá chính sách lặp (iterative policy evaluation)" mà Bài 03 đã hứa.

**Kiểm tra lại, độ chính xác:** 0 chặn, 0 nghiêm trọng, 2 trung bình, 7 nhẹ, tất cả **chấp nhận** và đã sửa:

- **A1:** câu mới nói hai điều kiện của Mệnh đề 04.18 chỉ dùng ở Bước 1, trong khi đánh giá chính xác dùng cả ở Bước 3.
- **A2:** dẫn Hệ quả 04.27 như chứng nhận tối ưu cho chính sách, trái mục Phạm vi của nó.
- **A3, A4:** gán số hiệu trong đoạn đọc hình và trong câu về sự tồn tại.
- **A5, A6:** $(k\ge1)$ bị bỏ khỏi Ví dụ 04.5 và khỏi $V_k=(k,k+1)$.
- **A7:** liệt kê đủ mục notebook làm nguồn.
- **A8:** "chi phí cỡ $n^3$".
- **A9:** ghi chú $j$ là chỉ số tổng cục bộ trong bảng ký hiệu.

Không còn phát hiện chặn bàn giao hay nghiêm trọng nào mở.

**Câu nguồn chuyển từ thân bài vào đây:**

- "Sutton và Barto (2018, §4.5, tr. 85) phát biểu kết quả của Định lý 04.32; phần ghi chú lịch sử của chương (tr. 90) dẫn Bertsekas và Tsitsiklis (1989) cho các thuật toán bất đồng bộ."
- "Bài giảng gốc (2025–2026), trang 35–37, dùng CartPole làm ví dụ."
- Bài giảng gốc (2025–2026), trang 8, cho đoạn sau Định lý 04.25.
- Số trang Sutton & Barto đã bỏ: tr. 82 (§4.3, Bài tập 4.4), tr. 87 (§4.7), tr. 76–77 (Ví dụ 4.1).

### Số liệu và đối chiếu

- Số từ (`count_note_words.py 04`, cột prose): **20 757 → 20 455** (raw 25 692 → 25 367). Số từ giảm ít vì các phần thêm bắt buộc: "Trong thực hành" cho Định lý 04.25, tóm tắt theo mục có phát biểu, câu đọc giả thiết, tình huống tự chứa.
- Khối có số hiệu: 78 dòng tiêu đề trùng khít trước và sau. 13 chú thích `note-topic-id` giữ nguyên. Số hiệu mục `## 1.`–`## 5.` không đổi; tác tử mạch viết đã kiểm các dẫn chiếu từ Bài 05, 06, 07, 09, 10.
- Grep "chưa phải", "đây mới là", "Bản đồ chủ đề": còn 3 phát biểu toán (tổng cắt ngắn "chưa phải lợi tức $G_0$"; "chưa phải điểm bất động"; đề Bài tập 04.1(c)), giữ. `git diff --check`: sạch.

### Lệch cần đồng bộ (không sửa trong đợt này)

- **`exercises.md`**, dòng 510 (lời giải Bài tập 04.5(c)): còn dẫn "Bước 2", phải là "Bước 3" (M9).
- **Ký hiệu $M$:** ghi chú, deck (ghi chú diễn giả dòng 586) và notebook dùng $M=200$ cho số mẫu, trong khi Bài 03 dùng $M$ cho cận phần thưởng và $N_{\text{mẫu}}$ cho số mẫu.
- **Ghi chú Bài 05, 06:** dẫn Bài 04 bằng "Mục k", không kèm số hiệu.
- **Ghi chú Bài 06**, dòng 242: nói $q_*=\max_\pi q_\pi$ là "từ Bài 04", nhưng Bài 04 không phát biểu đẳng thức này.
- **Ghi chú Bài 09**, dòng 27: ghi "$q_*(s,a)=\max_\pi q_\pi(s,a)$ (Định nghĩa 04.19)", trong khi Định nghĩa 04.19 định nghĩa $q_*$ qua $v_*$.
- Deck: rà toán không thấy lỗi nào của ghi chú lặp lại trong deck.

### Kiểm tra trình duyệt (điều phối viên)

Máy chủ tĩnh cổng 8782, Playwright, viewer `material-viewer.html?doc=materials/lec-04/lecture-note.md&deck=lecture-04-giai-mdp-bang-quy-hoach-dong.html`:

- 1600×900, 390×844 và chế độ in: 0 lỗi console hoặc trang, 0 request lỗi hoặc ra ngoài, 0 `.katex-error`, không tràn ngang trang, không còn `:::` sót.
- Ở 390 px, 25 công thức hiển thị cuộn ngang trong khung (trước sửa: 39). Đó là quan hệ đơn chứa tổng dài, dòng của chứng minh có vế phải đơn dài, và dãy liệt kê.
- Nhãn `\tag` đè lên công thức rộng ở 390 px, ví dụ (4.1). Đây là lỗi CSS có sẵn của viewer, đã ghi ở Bài 03.
- Điều phối viên đã xem ảnh chụp.

`no-ai-slop`: biên tập viên tự kiểm `eval.md` (Edit) trên mọi câu sửa; tác tử mạch viết kiểm Detect trên câu mới.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-04)`.

## Rà soát ghi chú vòng hai (2026-11-08)

Goal của người dùng: "rà soát ghi chú các bài của rl-plan 01–10 về nội dung, bố cục, văn phong theo các nguyên tắc đã thiết lập". Người dùng chọn đi đủ vòng, commit và push từng bài. Trần độ dài của học phần là 30 000 từ prose (người dùng nới 2026-11-08).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai đều là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Ba rà soát chỉ đọc, song song: văn phong (`no-ai-slop` Detect); chuẩn giáo trình; toán/RL.
- Một biên tập viên (`no-ai-slop` Edit).
- Hai kiểm tra lại chỉ đọc.

**Rà soát:**

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| Văn phong | 0 | 0 | 10 | 37 |
| Chuẩn giáo trình | 0 | 0 | 4 | 16 |
| Toán/RL | 0 | 0 | 0 | 3 |

**Quyết định của điều phối viên:**
- **Chấp nhận mặc định** mọi phát hiện, trừ các mục dưới đây.
- **S5, cắt:** câu rào đón "số liệu sư phạm tự xây dựng" ở L69, như Bài 02.
- **Lặp ý:**
  - S19: "chứng nhận chỉ thuộc về MDP ước lượng" trước xuất hiện hơn mười lần. Nay giữ đầy đủ ở lần đầu, ở lý do Markov, ở Tình huống 04.2 và ở Tóm tắt.
  - S20: "lần chạy đã nhúng trong notebook" trước xuất hiện 12 lần, nay nêu một lần.
- **Bố cục:** G4 và S9 (năm ý ở L86 đổi thành danh sách); G19 và S44 (bỏ danh sách treo sau phủ định).
- **Bổ sung:**
  - G5: gọi tên $\mathcal S^+$, $s_{\mathrm{term}}$, $\mathcal R$, $\mathcal A(s)$ tại chỗ trong Định nghĩa 04.1.
  - G9: thêm bước trực giác trước Định lý 04.13.
- **Lặp chính sách tổng quát:** chỉ thêm câu nêu vấn đề, không thêm ví dụ số mới (ràng buộc số hiệu và nguồn).
- **G14, không áp dụng:** trùng S33; áp dụng thêm sẽ xóa căn cứ "(Ví dụ 04.12)".

**Kiểm tra lại:**
- Độ chính xác: 0 chặn, 0 nghiêm trọng, 1 trung bình, 3 nhẹ.
  - A1: khi cắt câu, Nhận xét 04.21 mất vế "tổn thất của chính sách cần chặn riêng", nên câu ngụ ý Hệ quả 04.27 chứng nhận chính sách tối ưu. Đã khôi phục; điều phối viên đã kiểm L978.
- Mạch viết: 0 chặn, 0 nghiêm trọng, 3 trung bình, 8 nhẹ.
  - F1: gạch 3 của Nhận xét 04.10 bị cắt.
  - F2: câu dẫn ở L973 nay khớp với hai điều kiện có phản ví dụ.
  - F3: khôi phục lý do của phản ví dụ $(a,b)$.
- Tất cả được chấp nhận và đã sửa.
- Đợt sửa đầu (dòng 1–135) được biên tập viên chạy bằng thay chuỗi tự động thay vì công cụ Edit. Tác tử kiểm tra lại độ chính xác đã rà kỹ đoạn này: không mất nội dung.

**Số liệu:**
- Prose 20 455 → 20 197.
- 113 dòng tiêu đề khối và mục trùng khít trước và sau.
- 13 `note-topic-id` giữ nguyên. `git diff --check`: sạch.

**Lệch cần đồng bộ (không sửa):**
- `exercises.md` L510: "Bước 2" phải là "Bước 3".
- `exercises.md` L271: "04.10(d)" phải là "04.10(b)".
- `exercises.md` L48, L169, L268 còn câu "số liệu sư phạm tự xây dựng", câu mà ghi chú đã cắt.
- Dấu vết nguồn: các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook do người soạn xây dựng để tính tay.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in.
- 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang.
- Ở 390 px, 27 công thức hiển thị cuộn trong khung.
- Lỗi CSP script nội tuyến đến từ môi trường kiểm tra.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-04)`.


## Rà câu rào đón và diễn giải (2026-11-09)

Yêu cầu của người dùng: "Duyệt xem còn câu rào đón nào không trong các ghi chú", "Hãy sửa", rồi "Đọc lại các phần diễn giải, ví dụ, xem có những giải thích lòng vòng, dài dòng, câu phủ định kép, … thì sửa luôn"; "Commit và push 1 lần thôi" (một commit chung cho mười bài, thay quy tắc mỗi bài một commit). Các nguyên tắc rà soát được ghi vào `../CLAUDE.md` mục "The author's voice" (2026-11-09); `AGENTS.md` dòng 410 sửa theo: đoạn quy ước đọc không ghi câu miễn trừ về nguồn số liệu.

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Rà rào đón chỉ đọc (`no-ai-slop` Detect), một tác tử cho hai bài.
- Rà diễn giải chỉ đọc (Detect), một tác tử cho mỗi bài.
- Biên tập viên (Edit): một tác tử cho câu rào đón của mọi bài, một tác tử cho diễn giải của mỗi bài.
- Kiểm tra lại chỉ đọc (độ chính xác, mạch, KaTeX), một tác tử cho mỗi bài.

**Câu rào đón đã sửa:** 1 (L880 "thường rất lớn" → $\prod_s|\mathcal A(s)|$, tức $m^n$); bác bỏ đổi tiêu đề Nhận xét 04.10, 04.35 (tiêu đề khối có số hiệu).

**Diễn giải và ví dụ** (lòng vòng, dài dòng, phủ định kép, cấu trúc khó theo, lời thay công thức): 34 (6 trung bình, 28 nhẹ); C04-7, C04-29 không áp dụng vì đổi tiêu đề. Điều phối viên chấp nhận mặc định câu thay; biên tập viên được điều chỉnh khi câu thay làm mất con số, điều kiện hay dẫn chiếu, hoặc thêm khẳng định.

**Kiểm tra lại:** 0 chặn bàn giao, 0 nghiêm trọng; 4 (1 trung bình: bỏ "chỉ" trong "Định lý chỉ bảo đảm $v_{\pi'}\ge v_\pi$", mâu thuẫn 04.13(b)(c); 3 nhẹ), đã sửa. Mọi chiều bất đẳng thức đã khớp khối kết quả.

**Nguồn số liệu tự xây dựng** (chuyển từ thân bài vào đây theo quy tắc mới): các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook là do người soạn xây dựng để tính tay.

**Số liệu:** prose 20 197 → 20 138. Khối có số hiệu và tiêu đề mục trùng khít HEAD; `note-topic-id` giữ nguyên; `git diff --check` sạch.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in: 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang; lỗi CSP script nội tuyến đến từ máy chủ xem trước.

Quyết định của điều phối viên: **chấp nhận**; commit chung `fix(materials): …`.


## Rà nhẹ theo quy tắc 2026-11-09 và làm lại tệp bài tập từ giáo trình (2026-11-12)

Yêu cầu của người dùng: "rà math-4-AI 10–14 và rl-plan 01–10: chỉ cần một lượt nhẹ, gồm rà theo quy tắc 09/11 và làm lại exercises.md từ giáo trình", rồi "chỉ làm lecture note và exercise" (không sửa deck).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Người rà chỉ đọc (`no-ai-slop` Detect), sau đó cũng tác tử đó làm biên tập viên (`no-ai-slop` Edit), tiếp tục bằng `SendMessage` để giữ ngữ cảnh.
- Người kiểm tra độc lập chỉ đọc (tác tử mới): đối chiếu đề với PDF, giải lại mọi bài trước khi đọc lời giải, rà các hunk đã đổi của ghi chú; sau đó kiểm lại phần đã sửa.

**Rà ghi chú:** 23 phát hiện (0 chặn bàn giao, 0 nghiêm trọng, 8 trung bình, 15 nhẹ): dẫn chiếu số bài tập ở mục tiêu (dòng 7–11), dòng 13 và 1819; câu nguồn gốc (465, 1703, 1708/1734/1785); "bài yêu cầu…" nói về vị thế của bài (1744); dòng 1699 mâu thuẫn chặn Singh–Yee ở dòng 1820. Điều phối viên chấp nhận: cả 23; dòng 1699 sửa theo chặn Singh–Yee (thêm thừa số $2\gamma/(1-\gamma)$); dòng 240 đổi giả thiết thành "không giảm" cho khớp $U\le V$.

**Nguồn bài tập:** Sutton và Barto (2018), ấn bản 2 (PDF, SHA-256 2dd0d71d…), đề đối chiếu PDF tr. 60, 65–67, 74, 76–77, 80, 82–84. Mười một bài 04.11–04.21: SB 4.1, 4.3, 3.25–3.28, 4.10, 4.2, 3.22, 3.24 (thêm câu $k=53$, $\theta=0{,}01$), 4.4, 4.5, 4.8, 4.9. Các bài về $v_*$, $q_*$ (3.22–3.28) thuộc bài này vì Bài 04 định nghĩa giá trị tối ưu. SB 4.7 (lập trình) bị bỏ. Bài 04.15(e) cũ (cập nhật tại chỗ) chuyển về ghi chú thành Bài tập 04.7, cuối Mục 5; vì đánh số theo thứ tự đọc, các bài củng cố cũ 04.7–04.9 thành 04.8–04.10 (dẫn chiếu trong ghi chú và tệp đã cập nhật; deck dòng 700–710 còn số cũ). Mọi bài cũ khác (04.1–04.6 bản lặp, tám bài tự dựng hoặc từ bộ bài tuần) bị bỏ.

**Kiểm tra độc lập:** 0 chặn bàn giao, 0 nghiêm trọng, 3 trung bình (04.20 dòng 417: "cược hết là hành động tối ưu duy nhất tại 50" mâu thuẫn Kiểm tra lại vì cược 0 cũng cho 0,4 và cược 49 hòa cược 1; 04.20/04.21: khẳng định họ chính sách tối ưu khi $\gamma=1$ thiếu lập luận, nay dùng kết thúc với xác suất 1 và tính duy nhất ở sách tr. 74; ghi chú dòng 1731 "lớn hơn" sai khi $\gamma<1/3$), 7 nhẹ; không lời giải sai. Bài người cờ bạc kiểm bằng số hữu tỉ: 72/99 mức vốn có hơn một cược tối ưu với $p_h=0{,}4$ và $0{,}25$; tại 51 cược 1 và 49 bằng nhau; công thức $(1-(9/11)^s)/(1-(9/11)^{100})$ cho $p_h=0{,}55$. Điều phối viên chấp nhận mọi phát hiện; biên tập viên sửa; kiểm lại: đạt; lập luận kết thúc với xác suất 1 đúng (xác suất chưa kết thúc sau $k$ khối $\le(1-p_h^{99})^k$); một lỗi nhẹ mới (ngoặc kép cong ở dòng 569) đã sửa.

**Mục tiêu chỉ có bài trong ghi chú:** MT5 (lịch cập nhật, bao phủ, CartPole; Bài tập 04.5, 04.6(d), 04.7, 04.10).

Ghi chú `2627-1/materials/lec-04/lecture-note.md` gồm Bài tập 04.1–04.10; 04.7 là bài chuyển về từ `exercises.md`, đặt cuối Mục 5. Tệp `exercises.md` gồm Bài tập 04.11–04.21, đều lấy từ Sutton–Barto.

| Cũ | Vị trí cũ | Mới | Vị trí mới / xử lý |
|---|---|---|---|
| 04.1–04.6 | ghi chú (có bản sao trong `exercises.md`) | 04.1–04.6 | chỉ còn ở ghi chú; bản sao trong tệp bài tập đã xóa |
| 04.7 | ghi chú, Bài tập củng cố, mức nhận biết | 04.8 | giữ chỗ |
| 04.8 | ghi chú, Bài tập củng cố, mức tính toán | 04.9 | giữ chỗ |
| 04.9 | ghi chú, Bài tập củng cố, mức vận dụng | 04.10 | giữ chỗ |
| 04.15(e) | `exercises.md` (lặp chính sách cải biên, câu về cập nhật tại chỗ) | 04.7 | ghi chú, cuối Mục 5, sau Bài tập 04.6: "Thứ tự cập nhật trong lặp giá trị tại chỗ" |
| 04.15(a)–(d) | `exercises.md` | — | bỏ (tự dựng, lập trình) |
| 04.10 | `exercises.md` (chuỗi Neumann) | — | bỏ |
| 04.11 | `exercises.md` (tính đơn điệu của $T_*$) | — | bỏ |
| 04.12 | `exercises.md` (MDP ba trạng thái) | — | bỏ |
| 04.13 | `exercises.md` (dãy năm ô trơn trượt) | — | bỏ |
| 04.14 | `exercises.md` (số lượt quét theo $\gamma$) | — | bỏ |
| 04.16 | `exercises.md` (lợi tức ban đầu) | — | bỏ |
| 04.17 | `exercises.md` (cải thiện từ $\pi_u$) | — | bỏ |
| — | — | 04.11 | SB 4.1 |
| — | — | 04.12 | SB 4.3 |
| — | — | 04.13 | SB 3.25–3.28 |
| — | — | 04.14 | SB 4.10 |
| — | — | 04.15 | SB 4.2 |
| — | — | 04.16 | SB 3.22 |
| — | — | 04.17 | SB 3.24, kèm câu (b) về chặn hội tụ và ngưỡng |
| — | — | 04.18 | SB 4.4 |
| — | — | 04.19 | SB 4.5 |
| — | — | 04.20 | SB 4.8 |
| — | — | 04.21 | SB 4.9 |

Các số 04.7–04.17 được dùng lại cho nội dung khác, nên mọi dẫn chiếu cũ tới các số này phải sửa; không được giữ nguyên.

### Dẫn chiếu trong phạm vi (đã cập nhật)

- Trong ghi chú đã cập nhật:
  - dòng 7–11 (mục tiêu học tập) và dòng 13 (câu liên kết tới tệp bài tập);
  - tiêu đề ba bài củng cố, nay là 04.8–04.10;
  - dòng tài liệu tham khảo, nay ghi "bài 1–5 và 8 cho Bài tập 04.8–04.10";
  - xóa câu "Bài tập 04.15 của tệp bài tập" ở mục Đọc thêm.
- Các dẫn chiếu của ghi chú tới 04.1–04.6 giữ nguyên vì số không đổi.
- Ghi chú và tệp bài tập của các bài khác không có dẫn chiếu `Bài tập 04.k` (đã grep).

### Dẫn chiếu ngoài phạm vi còn dùng số cũ (không sửa trong lượt này)

- Deck `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`:
  - Dòng 700–701, trang L04-G05 "Bài tập về nhà và tài liệu đọc". Theo mạch 1–7, hàng "Tệp bài tập" đang ghi: 04.16 | 04.1, 04.10 | 04.2, 04.17 | 04.3, 04.12 | 04.4, 04.11, 04.13 | 04.5, 04.14, 04.15 | 04.6. Hàng "Chỉ trong ghi chú" đang ghi 04.7, 04.8 (mạch 5) và 04.9 (mạch 6). Theo số mới:
    - tệp bài tập: — | 04.12, 04.15 | 04.11 | 04.16, 04.18, 04.19 | 04.13, 04.14, 04.17, 04.20, 04.21 | — | —;
    - ghi chú: — | 04.1 | 04.2 | 04.3 | 04.4, 04.8, 04.9 | 04.5, 04.7, 04.10 | 04.6.
  - Dòng 710, ghi chú diễn giả của L04-G05, lệch toàn bộ. Ba câu sai theo số mới:
    - "Bài tập 04.1–04.6 … tệp bài tập giữ cùng đề";
    - "Bài tập 04.16 gồm hai câu …";
    - "Bài tập 04.10–04.17 chỉ có trong tệp bài tập: 04.13 …, 04.14 và 04.15 …; Bài tập 04.7–04.9 là bài tập củng cố của ghi chú; 04.7 và 04.8 …".
  - Các dòng 44–48, 50, 205, 292, 379, 517, 601, 668 dẫn 04.1–04.6 "của ghi chú bài giảng" và vẫn đúng.
- `2627-1/planning/lec-04/outline.md`, `storyboard.md`, `review-log.md`, `revision-plan-2026-10-12.md` vẫn dẫn 04.7–04.17 theo số cũ.

**Số liệu:** ghi chú 25441 âm tiết (`wc -w`); `git diff --check` sạch; mỗi `exercise` có đúng một `hint` và một `solution`.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8812, 1600×900 và 390×844, mở mọi khối khi đo: 0 `.katex-error`, 0 `:::` sót, 0 lỗi console (trừ CSP của reloadserver), 0 request lỗi, không tràn ngang trang. Tệp bài tập: 0/24 công thức tràn khung ở 390 px. Ghi chú: 27 công thức có sẵn từ trước tràn khung (ngoài lượt nhẹ).

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-04): rà theo quy tắc 2026-11-09, làm lại bài tập từ Sutton–Barto`.


## Rà soát deck theo quy tắc deck hiện hành và đối chiếu ghi chú bài giảng (2026-11-13)

**Bối cảnh.** Yêu cầu người dùng (2026-11-13): kiểm deck 01–10 xem deck nào chưa tuân thủ nguyên tắc deck mới và chưa khớp ghi chú bài giảng, ghi bảng phát hiện đầy đủ vào `review-log.md` của từng bài. Deck 04 sửa nội dung lần cuối trước 2026-10-29 (ngày đó chỉ tách CSS); ghi chú được rà theo quy tắc 2026-11-09 và `exercises.md` được làm lại, đánh số lại ngày 2026-11-12. Đợt này chỉ đọc: kiểm deck theo `AGENTS.md` §"Mẫu RevealJS bắt buộc" đến §"Tiêu chuẩn trang chiếu và ghi chú", các mục "Course-specific rules", "Writing" và "Deck structure and content" của `CLAUDE.md` học phần, mục "The author's voice" của `../CLAUDE.md`, rồi đối chiếu với `materials/lec-04/`. Deck chưa được sửa.

**Tác tử (theo lời gọi công cụ).** Vai trò: rà soát chỉ đọc, gộp năm góc nhìn (sinh viên và mật độ, chuyên gia Học tăng cường, độ chính xác toán/thuật toán, phê bình học thuật–sư phạm với `no-ai-slop` chế độ Detect, mạch và liên kết); một tác tử cho Bài 04; loại `general-purpose`, mô hình `opus` (Opus 5.5), effort `high`. Không ghi tệp, không commit. Điều phối viên chạy trước một lượt quét cơ học (`deck_check.py`: mật độ, console, KaTeX, tràn khung ở 1600×900 và 390×844; script quét cấu trúc: số mạch, trang tiêu đề mạch, `<style>`, `style=""`, ghi chú diễn giả, dải số bài tập) và giao kết quả cho tác tử kiểm lại.

**Quét cơ học.** 78 trang, 7 mạch, mỗi mạch 2–7 có một trang tiêu đề mạch; 78/78 trang có ghi chú diễn giả; 0 `<style>`, 0 `style=""`; 0 lỗi console, 0 request lỗi, 0 `.katex-error`; cỡ chữ nhỏ nhất 0,94. Vượt trần âm tiết: A01 (68), A03 (73), D05 (65), G02b (67, bảng), G06 (70), đều có ngoại lệ trong storyboard; A02b 7 dòng (có ngoại lệ). Cờ OVERFLOW 4 px ở D06, F06, G04: dương tính giả do SVG của `\xrightarrow`, ảnh chụp không thấy tràn.

**Kết luận:** cần sửa. Bảng và ghi chú diễn giả của G05 theo số bài tập cũ; ví dụ "dãy năm ô trơn trượt" (E06c) không có trong ghi chú và phần tiếp của nó trong `exercises.md` đã bị bỏ; vài lệch ký hiệu và phát biểu ($m$ cho số lượt quét, "$Q_V$ là $q_\pi$ chỉ khi $V=v_\pi$", "sai số do gộp ô không có chặn").

**Điều phối viên kiểm lại:** html:704 hàng "Tệp bài tập" "04.16 | 04.1, 04.10 | 04.2, 04.17 | 04.3, 04.12 | 04.4, 04.11, 04.13 | 04.5, 04.14, 04.15 | 04.6" so với ex:7–13 (mạch 2 "04.12, 04.15; ghi chú: 04.1" … mạch 7 "ghi chú: 04.6"); `grep -c 'trơn'` trên `lecture-note.md` cho 0; html:430 "$Q_V$ là $q_\pi$ chỉ khi $V=v_\pi$"; html:593 "sai số do gộp ô không có chặn". Đúng như báo cáo.

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | L04-G05 | Quy tắc (mạch kết luận; dẫn chiếu): bảng ánh xạ theo số bài tập cũ. Hàng "Tệp bài tập" ghi 04.1–04.6 (nay chỉ trong ghi chú); 04.10, 04.12, 04.16, 04.17 nay là bài khác, ở mạch khác; hàng "Chỉ trong ghi chú" ghi 04.7–04.9, ghi chú nay có 04.7–04.10. | html:704 "Tệp bài tập … 04.16 \| 04.1, 04.10 \| 04.2, 04.17 \| 04.3, 04.12 \| 04.4, 04.11, 04.13 \| 04.5, 04.14, 04.15 \| 04.6"; html:705 "04.7, 04.8 \| 04.9"; ex:7–13 | Theo ex:7–13. Tệp bài tập, mạch 1–7: — \| 04.12, 04.15 \| 04.11 \| 04.16, 04.18, 04.19 \| 04.13, 04.14, 04.17, 04.20, 04.21 \| — \| —. Ghi chú: — \| 04.1 \| 04.2 \| 04.3 \| 04.4, 04.8, 04.9 \| 04.5, 04.7, 04.10 \| 04.6. Có thể chuyển sang dạng hai cột `Mạch \| Bài tập` như quy tắc |
| nghiêm trọng | L04-G05 (ghi chú diễn giả) | Quy tắc (dẫn chiếu): ba câu trỏ tới bài tập theo số và nội dung cũ. | html:710 "ghi chú bài giảng và tệp bài tập giữ cùng đề và cùng kết quả"; "Bài tập 04.16 gồm hai câu của bài tập lợi tức ở mạch mở đầu …"; "Bài tập 04.10–04.17 chỉ có trong tệp bài tập: 04.13 tính tiếp dãy năm ô trơn trượt, 04.14 và 04.15 có phần lập trình…"; "Bài tập 04.7–04.9 là bài tập củng cố của ghi chú …"; ex:3 "Bài tập 04.11–04.21 … không lặp đề bài nào của ghi chú"; note:1600, 1737–1814 | "Bài tập 04.1–04.6 có lời giải trên các trang bài tập và trong ghi chú bài giảng. Bài tập 04.7–04.10 chỉ có trong ghi chú; 04.8 và 04.9 dùng Định lý 04.25. Tệp bài tập gồm 04.11–04.21, lấy từ Sutton và Barto (2018), chương 3–4; 04.21 có phần lập trình." |
| trung bình | L04-E06c | Lệch ghi chú (nội dung chỉ có trên deck): ví dụ "dãy năm ô trơn trượt" (đúng hướng 0,8, đứng yên 0,1, ngược hướng 0,1) không có trong ghi chú; phần tiếp của nó (04.13 cũ) đã bị bỏ ngày 2026-11-12. | html:503–510; `grep 'trơn'` trên ghi chú: 0 kết quả; bảng 2026-11-12 "04.13 \| `exercises.md` (dãy năm ô trơn trượt) \| — \| bỏ"; outline:114 | Đề nghị sửa ghi chú: thêm một ví dụ kỳ vọng nhiều kết quả chuyển vào §4.5 (nguồn: Bài tập tuần 4, bài 10). Cách khác: bỏ E06c, chuyển ý "kỳ vọng theo $p$ với nhiều kết quả chuyển" vào ghi chú diễn giả F05 |
| trung bình | L04-F04 (ghi chú diễn giả) | Lệch ghi chú (ký hiệu): $m$ dùng cho số lượt quét, trùng $m$ là số hành động tối đa; ghi chú dùng $\ell$; "$m=1$ là lặp giá trị" thiếu "từ vòng thứ hai". | html:577 "Đánh giá bằng $m$ lượt quét rồi cải thiện nằm giữa hai đầu: $m=1$ là lặp giá trị, $m\to\infty$ là lặp chính sách."; html:541 "tối đa $m$ hành động"; note:36; note:1849 "Với $\ell=1$, thuật toán trùng với lặp giá trị từ vòng thứ hai" | "Đánh giá bằng $\ell$ lượt quét rồi cải thiện: với $\ell=1$, dãy bảng trùng lặp giá trị từ vòng thứ hai; khi $\ell\to\infty$, thuật toán thành lặp chính sách." |
| trung bình | L04-E03 | Quy tắc (chuẩn nội dung RL, độ chính xác): "chỉ khi" sai trong trường hợp tổng quát ($Q_V$ không phụ thuộc $V(\bar s)$ nếu không cặp $(s,a)$ nào chuyển tới $\bar s$); ghi chú chỉ nói chiều "khi". | html:430 "**Lưu ý:** $Q_V$ là $q_\pi$ chỉ khi $V=v_\pi$; bảng $V_1=(1,3)$ không là giá trị của chính sách xác định nào."; note:638 | "**Lưu ý:** khi $V=v_\pi$, $Q_V$ là $q_\pi$; bảng $V_1=(1,3)$ không là giá trị của chính sách xác định nào, nên $Q_{V_1}$ chỉ là giá trị nhìn trước." |
| trung bình | L04-F05b | Lệch ghi chú (phát biểu): deck nói sai số do gộp ô "không có chặn" một cách tuyệt đối và chỉ nêu gộp ô; ghi chú nói không có chặn nào trong chương, cho cả rời rạc hóa lẫn ước lượng mô hình. | html:593 "chênh $10{,}9$ vượt xa chặn lặp $\theta/(1-\gamma)=0{,}01$; sai số do gộp ô không có chặn."; note:1544 "sai số do rời rạc hóa và ước lượng mô hình, không có chặn nào trong chương" | "… sai số do gộp ô và ước lượng $\hat p$ nằm ngoài mọi chặn của bài." |
| trung bình | L04-G01, L04-G01b, L04-A02 | Quy tắc ("một số hiệu ghi chú tối đa một lần mỗi trang"): mỗi trang có nhiều số hiệu; storyboard tự ghi "mỗi trang dẫn tối đa một số hiệu" mà không ghi ngoại lệ. | html:624–626 (Hệ quả 04.6, 04.8, Định lý 04.13); html:634–637 (Mệnh đề 04.18, Định lý 04.25, Hệ quả 04.27, Định lý 04.32); html:44–48 (sáu số Bài tập 04.k); storyboard:3 | Ghi ngoại lệ có lý do trong storyboard (bảng tổng kết cần số hiệu để tra), hoặc chuyển số hiệu sang ghi chú diễn giả |
| trung bình | (kế hoạch) | Quy tắc (đồng bộ kế hoạch): storyboard và outline còn số bài tập cũ và mốc commit ghi chú cũ. | storyboard:213 (mục G05); storyboard:21 "chữa Bài tập 04.7–04.9 … Bài tập 04.13 … Bài tập 04.14, 04.15 của tệp bài tập"; storyboard:215; storyboard:3 và outline:5 "commit `36e8a5b`"; outline:114 | Cập nhật khi sửa G05; ghi lý do giữ hoặc bỏ E06c; cập nhật mốc commit |
| nhẹ | L04-A02 (ghi chú diễn giả) | Lệch ghi chú (mục tiêu): deck gán 04.6 cho mục tiêu 5 và nói 04.6 "dùng chung các mục tiêu 3 và 4"; ghi chú gán 04.6 cho mục tiêu 4 và 5, mục tiêu 5 gồm 04.5–04.7, 04.10. | html:48 "(Bài tập 04.5, 04.6)"; html:50; note:10–11 | Sửa theo note:10–11 |
| nhẹ | L04-A03b, L04-F01, L04-D04b | Quy tắc (văn phong tác giả: chỉ dẫn điều hướng trên mặt trang). | html:83 "Cập nhật theo lịch đồng bộ, tại chỗ hoặc bất đồng bộ (phần 6)."; html:543 "CartPole rời rạc hóa (cuối phần)"; html:371 "so với chính sách nhớ lịch sử cần tính Markov (định lý tồn tại)." | Bỏ "(phần 6)", "(cuối phần)"; D04b: "**Lưu ý:** so sánh với chính sách nhớ lịch sử cần thêm tính Markov của môi trường." |
| nhẹ | L04-A01, L04-A03, L04-B02, L04-D01, L04-D06b, L04-E01b, L04-G06 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: điều hướng, tự nói về văn bản). | html:25 "chính sách tham lam được định nghĩa ở phần cải thiện chính sách, …"; html:126 "xét ở phần lịch cập nhật"; html:388 "chặn sai số theo phần dư ở phần lặp giá trị"; html:319 "Khi nào dừng … là hai câu hỏi của phần này."; html:414 "Các bảng thu được tiến về đâu là câu hỏi của tính co và định lý tồn tại."; html:76 "Mỗi dòng đánh số là câu trả lời có điều kiện của một phần."; html:690 | Cắt các mệnh đề điều hướng; D06b: "Muốn dùng bảng gần đúng, cần chặn sai số theo phần dư $\Delta_*(V)/(1-\gamma)$." |
| nhẹ | L04-F02, L04-E08b (ghi chú diễn giả) | Quy tắc (văn phong tác giả: nêu giới hạn của ví dụ bằng nguyên nhân). | html:552 "Lợi ích của thứ tự ngược là tính chất riêng của ví dụ này (Ví dụ 04.16)."; html:526 "Lặp giá trị tới đúng $v_*$ sau hữu hạn lượt quét là tính chất của ví dụ này"; note:1397 | F02: "Thứ tự ngược có lợi vì giá trị lan từ đích sang trái, cùng chiều thứ tự cập nhật (Ví dụ 04.16)."; E08b: "Ở đây $V_4$ đã là điểm bất động sau bốn lượt quét; nói chung Hệ quả 04.26 cho sai số giảm theo $\gamma^k$." |
| nhẹ | L04-D05 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: từ giảm nhẹ "thường"); ghi chú đã sửa đúng chỗ này ngày 2026-11-09. | html:354 "Chặn thường rất lớn: trong bài thực hành CartPole là $2^{324}$" | "Chặn bằng $\prod_s\lvert\mathcal A(s)\rvert$, tức $m^n$: trong bài thực hành CartPole là $2^{324}$, …" |
| nhẹ | L04-C04b, L04-B03 (ghi chú diễn giả) | Quy tắc (`no-ai-slop`: liệt kê phủ định, đối lập nhị phân; văn phong tác giả: nêu nghĩa dương). | html:268 "Định lý bảo đảm không kém đi, không bảo đảm $\pi'$ tối ưu và không khẳng định tăng nghiêm ngặt ở mọi trạng thái."; html:135 "…, không phải công thức tính trực tiếp" | C04b: "Phạm vi: $v_{\pi'}\ge v_\pi$; $\pi'$ có thể chưa tối ưu và giá trị có thể giữ nguyên tại một số trạng thái."; B03: "nên đây là phương trình cần giải để tìm $v_\pi$." |
| nhẹ | L04-F05b | Quy tắc (văn phong: từ đánh giá thừa). | html:592 "$v_*$ của MDP ước lượng chỉ $84{,}47$" | Bỏ "chỉ" |
| nhẹ | L04-B04, L04-B06, L04-D02b, L04-D04 | Lệch ghi chú (thuật ngữ, tên tiếng Anh ở lần đầu). | html:399 "toán tử Bellman (Bellman operator) $T_\pi$" so với note:190 "Toán tử Bellman đánh giá (còn gọi là toán tử Bellman kỳ vọng; Bellman operator)"; html:408 "chuẩn vô cùng (sup norm)" so với note:296; html:331 thiếu "(policy-stable)" (note:840); html:361–362 thiếu "(optimal value)", "(optimal policy)" (note:918) | Theo ghi chú; bổ sung bảng thuật ngữ của outline |
| nhẹ | L04-C01 | Lệch ghi chú (định nghĩa thuật ngữ). | html:232 "Bài toán đổi chính sách gọi là bài toán điều khiển (control)."; note:136 "Bài toán tìm chính sách tốt nhất gọi là bài toán điều khiển (control)." | Theo note:136 |
| nhẹ | L04-B01, L04-B05b, L04-C04, L04-D03, L04-E04 (ghi chú diễn giả) | Quy tắc (định nghĩa ký hiệu trước khi dùng): $m$ (và $d$ ở E04) xuất hiện trước khi F01 định nghĩa. | html:118 "$O(n^2m)$"; html:198; html:259; html:346; html:484 "$O(nmd)$"; html:541 | Thêm "$m=\max_s\lvert\mathcal A(s)\rvert$" vào dòng "Ký hiệu:" của A01c |
| nhẹ | L04-D04, L04-G07 | Quy tắc (ký hiệu nhất quán): giá trị của chính sách $(\mathrm a,\mathrm b)$ có hai cách viết. | html:360 "$v_{\mathrm{ab}}=(10,30)$"; html:695 "$v_{(\mathrm a,\mathrm b)}(\mathrm s_1)$"; note:1003 | Dùng $v_{(\mathrm a,\mathrm b)}$ như ghi chú |
| nhẹ | L04-E05b | Lệch ghi chú: nhãn "Hệ quả." không số cho phần (d) của Định lý 04.25. | html:446 "**Hệ quả.** Chính sách ổn định, như $(\mathrm b,\mathrm b)$, tối ưu trên mọi chính sách."; note:1138 | Đổi thành gạch thứ ba của định lý, hoặc nhãn "Kết luận:" |
| nhẹ | L04-C02, L04-C06, L04-E02 | Quy tắc (bảng lặp cùng bố cục): ba bảng giá trị nhìn trước dùng ba bộ tên cột. | html:239 "Nhánh \| Thưởng \| Tiếp nối \| Nhìn trước"; html:282 "Trạng thái \| $q_{\pi_0}(s,\mathrm a)$ \| $q_{\pi_0}(s,\mathrm b)$ \| Hành động mới"; html:419 "Trạng thái \| Nhánh $\mathrm a$ \| Nhánh $\mathrm b$ \| Cực đại" | Thống nhất C06 và E02 theo một khuôn |
| nhẹ | L04-D06, L04-F06, L04-G04 | Quy tắc (dữ kiện bài tập cùng khuôn ví dụ dẫn nhập): mô hình viết bằng dãy mũi tên ngăn bằng dấu phẩy, "$\mathrm s_0,\mathrm s_0$" dễ đọc nhầm; A04 dùng bảng. | html:376, 598, 665 "$\mathrm s_0\xrightarrow{\mathrm a/1}\mathrm s_0$, $\mathrm s_0\xrightarrow{\mathrm b/0}\mathrm s_1$, …" | Dùng hình `dp04-two-state.svg` như B08, C07, hoặc ngăn bằng dấu chấm phẩy |
| nhẹ | L04-E00 (ghi chú diễn giả) | Quy tắc (ghi chú trang tiêu đề mạch 40–100 âm tiết). | 105 âm tiết | Bỏ câu cuối "Lịch cập nhật ở phần sau dùng lại …" |
| nhẹ | L04-G00 | Quy tắc (công thức trong KaTeX). | html:616 "hệ số chiết khấu nhỏ hơn 1." | "$\gamma<1$" |
| nhẹ | L04-A01b (ghi chú diễn giả) | Danh sách nhãn dừng thiếu "chưa chứng nhận" của lặp chính sách. | html:32 "thuật toán dừng luôn đi kèm nhãn "đạt ngưỡng", "hết ngân sách" hoặc "ổn định""; html:345 | Thêm "chưa chứng nhận" |
| nhẹ | L04-G01 (ghi chú diễn giả) | Quy tắc (ghi chú diễn giả không lặp mặt trang). | html:629 "Hàng thứ nhất là Hệ quả 04.6 cùng Thuật toán 04.9; …" | Giữ "Thuật toán 04.9" và ngưỡng $\theta$, cắt phần lặp |
| nhẹ | L04-G05 (ghi chú diễn giả) | Lệch ghi chú: điều kiện thay $\gamma<1$ trong Ví dụ 4.1 của Sutton–Barto áp cho chính sách được đánh giá. | html:710 "nơi điều kiện mọi chính sách đều tới đích thay cho $\gamma<1$"; note:1851; ex:28 | "nơi điều kiện chính sách được đánh giá tới đích với xác suất 1 từ mọi trạng thái thay cho $\gamma<1$" |
| nhẹ | (ghi chú) | Đề nghị sửa ghi chú: hiệu của hai số đã làm tròn là 10,91, ghi chú ghi 10,90. | note:1667 "$84{,}47$ … $95{,}38$ … Chênh lệch $10{,}90$" | "khoảng $10{,}9$", hoặc ba chữ số thập phân |

**Đã kiểm, không lỗi (theo báo cáo, điều phối viên kiểm mẫu).** Cấu hình RevealJS, plugin cục bộ, footer, thứ tự CSS; 78 `data-slide-id` duy nhất. Mở đầu đúng thứ tự, có khung chung A03b. Trang tiêu đề mạch 2–7 đúng markup, dòng dẫn 17–24 âm tiết, ≤ 4 từ khóa. Mạch kết luận đủ thành phần. Mỗi cụm có bài tập với "Lời giải:"; tính tay đứng trước giả mã (B02→B05b, D02→D03, E02→E04, F02→F03). Mọi số hiệu khối 04.1–04.35, Ví dụ 04.1–04.18, Tình huống 04.1–04.2 trỏ đúng; Bài tập 04.1–04.6 trên deck trùng ghi chú, cùng kết quả; liên kết `#/N/1` của `exercises.md` đúng. Tính lại: $v_{aa}=(10,11)$, $v_{ab}=(10,30)$, $v_{ba}=(9{,}4737;10{,}5263)$, $v_{bb}=(27,30)$; lượt quét $V_3=(2{,}71;3{,}71)$, $\Delta(V_2)=0{,}81$; dừng ở $k=44$; tính co $9\le9{,}9$; cải thiện $(\mathrm a,\mathrm a)\to(\mathrm a,\mathrm b)\to(\mathrm b,\mathrm b)$; lặp giá trị $V_2=(2{,}7;5{,}7)$, chặn $27$, $V_{55}=(26{,}9087;29{,}9087)$; dãy năm ô $(4{,}58;6{,}2;8;10;0)$; G04 chặn $170$; CartPole $210\,600$, $1{,}55935$. Ảnh chụp D06 (rộng, hẹp), F06, G04, G05, A03, E05 (rộng, hẹp): không tràn.

**Quyết định của điều phối viên:** **chấp nhận** báo cáo làm danh sách việc cần sửa, sau khi kiểm lại trên tệp gốc các phát hiện ghi ở mục "Điều phối viên kiểm lại". Mọi phát hiện ở trạng thái **mở**; các dòng "Đề nghị sửa ghi chú" chờ người dùng quyết định, không phải lỗi deck.

## Sửa deck theo bảng phát hiện 2026-11-13

**Vai trò.** Người sửa (editor) Bài 04, theo lời giao `editor-brief.md` và quyết định G1–G11, D04 của điều phối viên. Loại tác tử, mô hình và effort do điều phối viên ghi theo lời gọi công cụ. Văn bản sửa theo `no-ai-slop` chế độ Edit và tự kiểm theo `eval.md` (phạm vi: mặt trang và ghi chú diễn giả của các trang ghi trong bảng dưới; kết quả: không còn câu điều hướng "ở phần …", câu tự nói trạng thái, liệt kê phủ định ở C04b, từ giảm nhẹ "thường", "chỉ" đánh giá ở F05b). Không commit.

**Phạm vi ghi.** `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html`; `planning/lec-04/{storyboard.md, outline.md, review-log.md}`. Không sửa SVG (hình `dp04-two-state.svg` chỉ được nhúng thêm ở D06, F06, G04); không sửa `materials/`, CSS, `index.html`.

**Kết quả.** 78 → 77 trang, 7 mạch giữ nguyên, số mạch và `id="mach-N"` không đổi. Bỏ L04-E06c ("Ví dụ: dãy năm ô trơn trượt") theo D04; không thêm, không tách trang. Liên kết `#/N/1` của `exercises.md` vẫn đúng vì số mạch không đổi; deck 04 không có liên kết sâu khác. Thời lượng: bỏ 1,5 phút của E06c, cộng 0,5 phút cho E06b, E08, F05; tổng vẫn 120 phút. Hình `img/lec-04/dp04-stochastic-grid.svg` không còn trang nào dùng (ghi chú bài giảng cũng không nhúng); tệp được giữ, chờ điều phối viên quyết định xóa.

**Xuất xứ số liệu.** Không có số liệu tự dựng mới. Mọi số trên các trang sửa lấy từ ghi chú bài giảng (commit `bca27c1`) và `exercises.md` (bảng mạch, 2026-11-12). Ví dụ đã bỏ (E06c) lấy từ Bài tập tuần 4 (2025–2026), bài 10.

**Tính lại.** C06: cực đại $\max\{10;9{,}9\}=10$ (giữ $\mathrm a$), $\max\{11;12{,}9\}=12{,}9$ (đổi sang $\mathrm b$). E02: $\max\{1{,}9;2{,}7\}=2{,}7$, $\max\{2{,}9;5{,}7\}=5{,}7$, hành động tham lam $(\mathrm b,\mathrm b)$. F05b: $95{,}38-84{,}47=10{,}91\approx10{,}9$; $\theta/(1-\gamma)=10^{-4}/0{,}01=0{,}01$. F05 (ghi chú diễn giả): $1-0{,}435=0{,}565$, $1+0{,}99\cdot0{,}565=1{,}55935$. D05 (ghi chú diễn giả): $\prod_s\lvert\mathcal A(s)\rvert=2^{324}$ với $324$ ô, hai hành động. C04b (ghi chú diễn giả): $v_{(\mathrm a,\mathrm b)}=(10,30)$ giữ $10$ tại $\mathrm s_0$, kém $v_{(\mathrm b,\mathrm b)}=(27,30)$. G05: bảng chép từng ô của bảng mạch `exercises.md` dòng 7–13.

**Kiểm tra.** `deck_check.py` (máy chủ `http://127.0.0.1:8799/`): 77 trang, 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`, 0 cờ OVERFLOW (các cờ cũ ở D06, F06, G04 hết vì dãy mũi tên được thay bằng hình). Cờ mật độ còn lại đều có ngoại lệ trong storyboard: A01 68 (bìa), A02b 7 dòng, A03 73, D05 65, G02b 67, G06 70. A02 79 âm tiết (trần 80), G01 67, G01b 70, G05 30. Ghi chú diễn giả các trang sửa 72–150 âm tiết; trang tiêu đề mạch E00 98, G00 92. Đã xem ảnh 1600×900 và 390×844 của 39 trang sửa. `git diff --check` sạch.

| phát hiện | xử lý | trang | ghi chú |
|---|---|---|---|
| nghiêm trọng, G05, bảng theo số bài tập cũ | đã sửa | L04-G05 | Bảng chép bảng mạch `exercises.md`: hàng "Tệp bài tập" và hàng "Ghi chú", cột là số mạch 1–7. Bảng dọc bảy hàng (`Mạch \| Bài tập`) tràn khung 16:9 (ảnh chụp), nên giữ dạng ngang hai hàng; lý do ghi trong storyboard |
| nghiêm trọng, G05 ghi chú diễn giả, số bài cũ | đã sửa | L04-G05 | Theo đề xuất: 04.1–04.6 có lời giải trên deck và trong ghi chú; 04.7–04.10 chỉ trong ghi chú, 04.8 và 04.9 dùng Định lý 04.25; tệp bài tập 04.11–04.21 từ Sutton và Barto (2018), chương 3–4, 04.21 có phần lập trình. Bỏ câu "giữ cùng đề và cùng kết quả" |
| trung bình, E06c không có trong ghi chú | đã sửa: bỏ trang | L04-E06c | Quyết định D04. Bước "kỳ vọng trên nhiều kết quả chuyển" do hình B01 và ví dụ ô 71 của F05 (Ví dụ 04.18) đảm nhận; ghi chú diễn giả F05 nêu rõ hai xác suất $0{,}435$, $0{,}565$. Không thêm trang mới. E08 bỏ "(không trơn trượt)" |
| trung bình, F04 ghi chú diễn giả, $m$ cho số lượt quét | đã sửa | L04-F04 | Theo đề xuất, dùng $\ell$ và "từ vòng thứ hai" như ghi chú (mục Đọc thêm) |
| trung bình, E03 "chỉ khi" | đã sửa | L04-E03 | "**Lưu ý:** khi $V=v_\pi$, $Q_V$ là $q_\pi$; $V_1=(1,3)$ không là giá trị của chính sách xác định nào." Rút ngắn đề xuất để dòng ≤ 20 âm tiết; ý "chỉ là giá trị nhìn trước" đã có trong ghi chú diễn giả |
| trung bình, F05b "sai số do gộp ô không có chặn" | đã sửa | L04-F05b | Tách thành hai dòng: "chênh $10{,}9$ vượt chặn lặp $\theta/(1-\gamma)=0{,}01$." và "Sai số do gộp ô và ước lượng $\hat p$ không có chặn trong bài." (theo Nhận xét 04.35) |
| trung bình, G01, G01b, A02 nhiều số hiệu mỗi trang | đã sửa | L04-A02, L04-G01, L04-G01b | A02: chuyển mọi số bài tập vào ghi chú diễn giả. G01, G01b: giữ số hiệu từng hàng, ghi ngoại lệ bảng tổng kết có lý do trong storyboard (G4) |
| trung bình, kế hoạch còn số bài và mốc commit cũ | đã sửa | storyboard, outline | Mốc ghi chú `bca27c1`; mục G05, khối 30 phút, E06c, thời lượng, bảng mục tiêu theo ghi chú, ví dụ xuyên suốt |
| nhẹ, A02 ghi chú diễn giả gán sai mục tiêu cho 04.6 | đã sửa | L04-A02 | Mặt trang viết lại theo năm mục tiêu của ghi chú (79 âm tiết); ghi chú diễn giả chép đúng danh sách, tách bài của ghi chú và bài của tệp bài tập |
| nhẹ, A03b, F01, D04b điều hướng trên mặt trang | đã sửa | L04-A03b, L04-F01, L04-D04b | Bỏ "(phần 6)", "(cuối phần)"; D04b theo đề xuất |
| nhẹ, A01, A03, B02, D01, D06b, E01b, G06 điều hướng trong ghi chú diễn giả | đã sửa | các trang nêu | A01: thay câu điều hướng bằng nội dung của toán tử Bellman tối ưu và chính sách tham lam. A03: bỏ câu tự nói, gọi giả thiết theo tên phương pháp. B02: bỏ "xét ở phần lịch cập nhật". D01: bỏ câu cuối. D06b: theo đề xuất. E01b: nêu hội tụ nhờ tính co, giới hạn $v_*$ theo định lý tồn tại. G06: bỏ câu dẫn trang. Thêm A03b ghi chú diễn giả: bỏ "Phần 6 …" |
| nhẹ, F02, E08b nêu giới hạn ví dụ bằng nguyên nhân | đã sửa | L04-F02, L04-E08b | Theo đề xuất; E08b viết "với MDP bất kỳ" thay "nói chung" |
| nhẹ, D05 "thường" | đã sửa | L04-D05 | "Trong bài thực hành CartPole, chặn $\prod_s\lvert\mathcal A(s)\rvert$ bằng $2^{324}$ …"; không dùng $m^n$ vì đẳng thức chỉ đúng khi mọi tập hành động cùng cỡ |
| nhẹ, C04b, B03 liệt kê phủ định | đã sửa | L04-C04b, L04-B03 | C04b: nêu kết luận $v_{\pi'}\ge v_\pi$ và ví dụ $(\mathrm a,\mathrm b)$ giữ $10$ tại $\mathrm s_0$, còn kém $(\mathrm b,\mathrm b)$. B03 theo đề xuất |
| nhẹ, F05b "chỉ" | đã sửa | L04-F05b | Bỏ "chỉ" |
| nhẹ, B04, B06, D02b, D04 thuật ngữ, tên tiếng Anh | đã sửa | các trang nêu | B04: "toán tử Bellman đánh giá (còn gọi là toán tử Bellman kỳ vọng; Bellman operator)". B06: "chuẩn vô cùng (còn gọi là chuẩn cực đại; sup norm, max norm)"; bỏ "infinity norm" để dòng ≤ 20 âm tiết. D02b "(policy-stable)"; D04 "(optimal value)", "(optimal policy)". Bảng thuật ngữ của outline cập nhật |
| nhẹ, C01 định nghĩa bài toán điều khiển | đã sửa | L04-C01 | Theo ghi chú |
| nhẹ, $m$, $d$ dùng trước khi định nghĩa | đã sửa | L04-A01c, L04-F01 | A01c thêm $m=\max_s\lvert\mathcal A(s)\rvert$; F01 định nghĩa $d$ và nhắc $m$. $d$ ở ghi chú diễn giả E04 đã được định nghĩa tại chỗ |
| nhẹ, $v_{\mathrm{ab}}$ và $v_{(\mathrm a,\mathrm b)}$ | đã sửa | L04-D04 | Dùng $v_{(\cdot,\cdot)}$ như ghi chú, cả mặt trang và ghi chú diễn giả |
| nhẹ, E05b "Hệ quả." không số | đã sửa | L04-E05b | Thành ý thứ ba của Định lý 04.25 (phần (d) của ghi chú) |
| nhẹ, C02, C06, E02 ba bộ tên cột | đã sửa | L04-C06, L04-E02 | C06 và E02 dùng một khuôn `Trạng thái \| Nhánh a \| Nhánh b \| Cực đại \| Tham lam`. C02 giữ khuôn `Nhánh \| Thưởng \| Tiếp nối \| Nhìn trước` vì là bảng các nhánh của một trạng thái, khác loại phép tính |
| nhẹ, D06, F06, G04 dãy mũi tên | đã sửa | L04-D06, L04-F06, L04-G04 | Dùng hình `dp04-two-state.svg` như B08, C07 (`.figure.short-s`, đặt cạnh dữ kiện trong `.grid2`) |
| nhẹ, E00 ghi chú diễn giả 105 âm tiết | đã sửa | L04-E00 | Thay câu cuối bằng "Đầu ra là $T_*$, ngưỡng … và chi phí một lượt quét." (98 âm tiết theo `deck_check`) |
| nhẹ, G00 "hệ số chiết khấu nhỏ hơn 1" | đã sửa | L04-G00 | "$\gamma<1$" |
| nhẹ, A01b thiếu nhãn "chưa chứng nhận" | đã sửa | L04-A01b | Thêm nhãn |
| nhẹ, G01 ghi chú diễn giả lặp mặt trang | đã sửa | L04-G01 | Giữ Thuật toán 04.9 và ngưỡng $\theta$, bỏ phần lặp |
| nhẹ, G05 điều kiện thay $\gamma<1$ trong Ví dụ 4.1 | đã sửa | L04-G05 | "điều kiện chính sách được đánh giá tới đích với xác suất $1$ từ mọi trạng thái thay cho $\gamma<1$" |
| nhẹ, đề nghị sửa ghi chú 10,90 → 10,91 | không sửa (ngoài phạm vi) | — | Deck ghi $10{,}9$, khớp cả hai cách làm tròn. Chuyển vào mục "Đề nghị sửa ghi chú" của báo cáo cuối |

**Tệp hình không còn dùng.** `img/lec-04/dp04-stochastic-grid.svg` không còn trang nào của deck dùng (ghi chú bài giảng cũng không nhúng); điều phối viên quyết định giữ tệp, không xóa.

### Sửa sau kiểm lại

Điều phối viên kiểm lại kết luận "cần sửa" (1 trung bình, 7 nhẹ). Người sửa xử lý trong cùng phạm vi ghi. `deck_check` các trang đổi (A01, B06, D06, E00, F05b, F06, G01, G04, G05): 77 trang, 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`, 0 OVERFLOW; đã xem ảnh 1600×900 và 390×844 của D06, F06, G04, F05b. `git diff --check` sạch.

| phát hiện | xử lý | trang |
|---|---|---|
| trung bình: ghi chú diễn giả phát biểu $T_*$ thiếu kỳ vọng theo $p$ | Thay bằng "Toán tử Bellman tối ưu lấy cực đại theo hành động của kỳ vọng $r+\gamma V(s')$ theo $p$; chính sách tham lam chọn hành động đạt cực đại đó." | L04-A01 |
| nhẹ: dòng "Sai số … không có chặn trong bài" tự nói phạm vi | Thay bằng "Chặn $\theta/(1-\gamma)$ chỉ đo sai số lặp; sai số do gộp ô và ước lượng $\hat p$ nằm ngoài chặn đó." (18 token; trang 60 âm tiết, đúng trần) | L04-F05b |
| nhẹ: nhãn hình hai trạng thái quá nhỏ ở `.figure.short-s` | Đổi sang `.figure.short-m`; ảnh hai cỡ không tràn | L04-D06, L04-F06, L04-G04 |
| nhẹ: ghi chú diễn giả G05 mở bằng câu lặp tiêu đề hàng; câu Sutton–Barto thiếu số bài | Cắt câu lặp, giữ "Số cột là số mạch như trên trang nội dung."; thêm "(Bài tập 04.11, 04.12, 04.15)" theo `exercises.md` dòng 578 (Ví dụ 4.1 của sách gắn với ba bài này) | L04-G05 |
| nhẹ: "Đầu ra là $T_*$, …" | "Mạch này cho toán tử $T_*$, ngưỡng $\theta=(1-\gamma)\kappa$ và chi phí một lượt quét." (ghi chú 100 âm tiết, trong khoảng 40–100) | L04-E00 |
| nhẹ: "Nhu cầu:" nêu công cụ thay vì nhu cầu | "**Nhu cầu:** biết $V_k$ có tiến tới $v_\pi$; đo bằng chuẩn vô cùng (còn gọi là chuẩn cực đại; sup norm) …"; bỏ "max norm" để dòng còn 20 token | L04-B06 |
| nhẹ: "Hàng thứ nhất đi cùng Thuật toán 04.9" | "Thuật toán 04.9 thực hiện phép lặp ở hàng thứ nhất; …" | L04-G01 |
| nhẹ: storyboard "Ngoại lệ mật độ" theo số đo cũ | Viết lại bảng theo `deck_check` hiện tại (A01 68, A02 79, A02b 7 dòng, A03 73, G06 70 và 6 dòng, G01 67, G01b 70, G02b 67, D05 65, dòng dẫn B00, D00, F00); ghi các trang sát trần F05b 60, B06 57, B04 56; G05 hết ngoại lệ | storyboard |

### Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)

**Tác tử (theo lời gọi công cụ).**

| vai trò | loại | mô hình | effort | ghi tệp |
|---|---|---|---|---|
| rà soát chỉ đọc (bảng phát hiện) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |
| người sửa (deck, kế hoạch; tiếp tục bằng SendMessage cho vòng sửa sau kiểm lại) | `general-purpose` | `opus` (Opus 5.5) | `high` | có |
| kiểm lại chỉ đọc (vai trò A: độ chính xác toán và Học tăng cường; vai trò B: mạch, quy tắc deck, `no-ai-slop` Detect) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |

Quyết định chung của đợt: G1–G11, D01–D10 (tệp quyết định của điều phối viên trong thư mục nháp của phiên, chép tóm tắt ở mục sửa phía trên).

**Kiểm lại.** Kết luận "cần sửa": 29/29 phát hiện xử lý đúng (kiểm kỹ: bỏ E06c giữ mạch E06b → E08 liền; bước "kỳ vọng trên nhiều kết quả chuyển" do hình B01 và F05, Ví dụ 04.18, đảm nhận; G05 bảng ngang khớp `exercises.md`); 1 trung bình mới (L04-A01 ghi chú diễn giả: $T_*$ thiếu kỳ vọng theo $p$) và 7 nhẹ (F05b câu tự nói phạm vi; hình D06, F06, G04 nhỏ; G05, E00, G01 ghi chú diễn giả; B06 "Nhu cầu:"; số đo ngoại lệ trong storyboard). Người sửa xử lý đủ 8 ở "Sửa sau kiểm lại"; điều phối viên đọc lại câu $T_*$ trên tệp: "lấy cực đại theo hành động của kỳ vọng $r+\gamma V(s')$ theo $p$".

**Kiểm định cuối của điều phối viên.** `deck_check` toàn deck: 77 trang (78 → 77, bỏ L04-E06c theo D04), 0 lỗi console, lỗi trang, request lỗi, `.katex-error`, 0 cờ OVERFLOW; các trang vượt trần A01, A03, D05, G02b, G06, A02b có ngoại lệ. 38 trang đổi, 21 đổi mặt trang; điều phối viên tự xem bảng ảnh hai cỡ: không tràn. `img/lec-04/dp04-stochastic-grid.svg` không còn trang nào dùng; giữ tệp (quyết định của điều phối viên). `git diff --check` sạch.

**Đề nghị sửa ghi chú (chờ người dùng quyết định; không sửa `materials/` trong đợt này).** Ghi chú dòng 1667: $95{,}38-84{,}47=10{,}91$, ghi chú ghi $10{,}90$; viết "khoảng $10{,}9$" hoặc ba chữ số thập phân. Nếu muốn giữ ví dụ "dãy năm ô trơn trượt" trên deck, cần thêm vào ghi chú §4.5 trước.

**Quyết định của điều phối viên:** **chấp nhận** deck và các tệp kế hoạch; mọi phát hiện `nghiêm trọng` và `trung bình` của bảng 2026-11-13 và của lượt kiểm lại đã xử lý; phát hiện không sửa có lý do ghi ở bảng xử lý.


## Dựng lại 2026-12-24 (quy trình `planning/quy-trinh-dung-bai.md`, đầy đủ quy trình chấm)

### G1: lập kế hoạch

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 15:37 | người lập kế hoạch (vai a) | general-purpose | opus | high | `outline.md` |
| 15:37 | người phân tích nguồn (vai b) | general-purpose | opus | high | `scratchpad/lec04/phan-tich-nguon.md` |

**Phân tích nguồn** (bàn giao 15:46): `scratchpad/lec04/phan-tich-nguon.md`, đủ 8 mục.

- **Số liệu:** mọi số của deck nguồn và ghi chú cũ đều đúng, đã kiểm bằng `g1b/kiem_so.py`.
- **Lỗi và chỗ lệch** (giao người lập kế hoạch xử lý ở mục 8 của outline):
  - deck nguồn thiếu tính co của $T_\pi$, thiếu quy tắc phá hòa, và nhầm "tại chỗ" với "bất đồng bộ";
  - thuật ngữ "chính sách Markov dừng";
  - Định nghĩa 04.19 lệch so với Định nghĩa 03.14;
  - ký hiệu $\phi$ / $\theta$ chưa thống nhất;
  - bài tập 04.13 và 04.16 trùng với Bài 03.
- **Nguồn:** không có Puterman; ghi "chưa kiểm".

Kết luận: **chấp nhận**.

**Outline** (bàn giao 16:01):
- 697 dòng, 8 mục.
- Câu hỏi trung tâm: "Khi biết hàm động lực, phép lặp nào tính được giá trị của một chính sách và tìm được chính sách tối ưu?".
- 6 mạch, 69 trang.
- Ghi chú: 20 324 chữ, nhắm khoảng 13 050.

Điều phối viên đọc mục 1.1, mục 2 và mục 8, rồi chốt 20 rủi ro ở phần "Chốt của điều phối viên". Kết luận: **chấp nhận**.

**G1 xong.**

### G2: ghi chú

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 16:02 | vai số liệu | general-purpose | opus | high | `scratchpad/lec04/so-lieu/` |
| 16:02 | người vẽ hình | general-purpose | opus | high | `img/lec-04/` |
| 16:02 | người viết ghi chú | general-purpose | opus | high | `materials/lec-04/lecture-note.md` |

**Vai số liệu** (bàn giao 16:11): `scratchpad/lec04/so-lieu/`. Đối chiếu tự động với outline: 34 nhóm số, không lệch.

Ghi chú sai và dễ nhầm, đã chuyển người viết:
- B06: đẳng thức "$TV=V+(1;1)$" chỉ đúng khi $V(\mathrm M)=V(\mathrm N)$.
- 70 lượt là số đo được, 73 là chặn tiên nghiệm.
- Với $\gamma=0{,}9$, dừng ở phần dư $10^{-3}$ mà sai số thật vẫn ≈ 0,0085.
- Xe đua gốc không có hòa.
- Bài tập 04.9 xuất phát từ $q_{\pi_{\mathrm{nh}}}$.

Điều phối viên tính lại đánh giá lặp cho $\pi_1$: $v_1=(2;1)$, $v_2=(2{,}75;\,1{,}75)$.

Kết luận: **chấp nhận**.

**Hình G2** (bàn giao 16:16): 23 SVG trong `img/lec-04/`. Danh sách ở `scratchpad/lec04/hinh/danh-sach.md`. Điều phối viên xem ảnh ghép 6 hình và tính lại các số trên hình:
- `contraction-pair`: $\gamma P(U-V)=(1;1)$;
- `error-halving`: 7/2, 3/2, 3/4, …;
- `policy-lattice-path`: từ luôn nhanh qua luôn chậm (2; 2) tới $\pi_1$. Đã tính lại $q$ ở cả hai vòng;
- `sweeps-vs-gamma` (12, 18, 30, 157): chạy lại `sweeps.py`, cùng quy tắc sai số thật ≤ 0,01 đã cho 9 và 70.

Mọi số đúng. Kết luận: **chấp nhận**.

Lưu ý cho deck: chữ hình đạt 16 px chỉ khi hình rộng ≥ 800 px.

**Ghi chú bản 1** (bàn giao 16:28):
- Số chữ: phần chính 13 622, Đọc thêm 837, mã 715.
- `note_checks.py`: còn GC28 (lặp tên thuật ngữ và các dòng Đầu vào/Đầu ra), GC25 (9 dòng trích dẫn kết quả không chứng minh). Người viết đã giải thích từng mục.
- Đông cứng tại `frozen/lecture-note-v1.md` (1 476 dòng).

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 16:28 | rà: sinh-vien | general-purpose | opus | high | `ra/sinh-vien.md` |
| 16:28 | rà: chuyen-gia | general-purpose | opus | high | `ra/chuyen-gia.md` |
| 16:28 | rà: do-chinh-xac | general-purpose | opus | high | `ra/do-chinh-xac.md` |
| 16:28 | rà: phe-binh (no-ai-slop Detect) | general-purpose | opus | high | `ra/phe-binh.md` |
| 16:28 | rà: mach-lien-ket | general-purpose | opus | high | `ra/mach-lien-ket.md` |

**Năm báo cáo rà bản 1** (xong 16:40):

| Vai | Chặn bàn giao | Nghiêm trọng | Trung bình | Nhẹ |
|---|---|---|---|---|
| sinh-vien | 0 | 1 | 7 | 15 |
| chuyen-gia | 0 | 1 | 4 | 7 |
| do-chinh-xac | 0 | 0 | 5 | 11 |
| phe-binh | 0 | 1 | 24 | 48 |
| mach-lien-ket | 0 | 0 | 8 | 14 |

Rà độ chính xác: không có lỗi số học.

Quyết định ghi trong `scratchpad/lec04/quyet-dinh-ra-v1.md`:
- Chấp nhận mọi phát hiện, trừ một mục: **bác** mục nghiêm trọng về CSS của hình trong trình xem. Lý do: quyết định của học phần, commit adb055e.
- Hai mục nghiêm trọng còn lại được sửa: câu về Rust (1987) và nhận xét bị lặp năm lần.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 16:40 | người biên tập ghi chú (người viết, tiếp tục) | general-purpose | opus | high | `lecture-note.md`, `outline.md` §6 |

**Ghi chú bản 2** (bàn giao 16:56):
- Đã xử lý 146 phát hiện: sửa 145, bác 1 (mục CSS).
- Số chữ: phần chính 13 206, trên mức nhắm 13 050 khoảng 155 chữ, vẫn dưới trần 16 000. Phần vượt là chỗ bù cho các chữ bắt buộc thêm vào.
- `outline.md` §6.1 và §6.2 đã sửa số hiệu cho khớp ghi chú.
- Điều phối viên đọc lại câu về Rust (dòng 133): nay nói đúng là ước lượng tham số.
- Kết luận: **chấp nhận để rà lại.**

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 16:56 | rà lại độ chính xác bản 2 (tiếp tục) | general-purpose | opus | high | `ra/do-chinh-xac-v2.md` |
| 16:56 | người vẽ hình: nhãn chain-five-order (tiếp tục) | general-purpose | opus | high | `img/lec-04/` |

**Rà lại độ chính xác bản 2** (17:03):
- Năm mục trung bình của vòng 1 đã sửa đúng.
- Chín điểm được giao kiểm đều đạt.
- Còn 6 mục nhẹ. Người biên tập đã sửa cả 6, cùng chỗ "vùng ô nền lục" ở dòng 631.

Hình `chain-five-order`: nhãn đổi thành "nền lục: giá trị đúng".

Số chữ: phần chính 13 207. Kiểm tra: `note_checks` đạt; viewer có 0 lỗi katex.

**G2 xong.**

## G3: bài tập

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 17:04 | người viết bài tập | general-purpose | opus | high | `exercises.md` (04.7–04.15) |

Bài tập bản 1 (17:22): người viết bàn giao 779 dòng, 9 bài (04.7–04.15); số liệu kiểm bằng `kiem_bai_tap.py`. Lệch so với dàn ý: 04.8 bắt đầu từ $\pi_2$, 04.13 có thêm câu (b), số 72/99 đặt ở 04.15. Đóng băng: `frozen/exercises-v1.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 17:22 | rà bài tập: do-chinh-xac | general-purpose | opus | high | `ra/bt-do-chinh-xac.md` |
| 17:22 | rà bài tập: sinh-vien | general-purpose | opus | high | `ra/bt-sinh-vien.md` |

## G4: storyboard

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 17:23 | người viết storyboard (chạy song song với lượt rà G3; mỗi vai ghi tệp riêng) | general-purpose | opus | high | `storyboard.md` |

**Rà bài tập bản 1** (17:32):
- Độ chính xác: 2 phát hiện nghiêm trọng (04.9 "từ k=1" sửa thành "từ k=2"; 04.11(d) chưa có chứng cứ), 7 nhẹ.
- Sinh viên: 7 trung bình, 8 nhẹ.
- Quyết định ghi ở `scratchpad/lec04/quyet-dinh-bt-v1.md`: chấp nhận tất cả. Mục tiêu 6 được thêm thành một câu ở 04.15, không thêm bài mới (BT-RL-1).
- Người viết bài tập sửa tiếp.

**Bài tập bản 2** (17:45): 902 dòng. Đã áp quyết định 1–9; thêm 04.15(d) cho mục tiêu 6 và 04.10(c). Đóng băng tại `frozen/exercises-v2.md`. Vai độ chính xác rà lại (tiếp tục cùng tác tử).

**Ký hiệu ngưỡng $\eta$ và sai số $\varepsilon$ lệch VP-RL-5.** VP-RL-5 quy định ngưỡng là $\theta$ và dành $\varepsilon$ cho chính sách $\varepsilon$-tham lam.
- Quyết định: giữ $\eta$ và $\varepsilon$ trong Bài 04, coi là ngoại lệ của bài, không sửa luật.
- Lý do (chốt G1, rủi ro 8): $\theta$ đã là góc cột trong CartPole của Bài 03 và trong notebook; notebook Bài 04 viết $\eta$ và $\varepsilon$.
- Ở 04.13, $\varepsilon$ là mức mềm và có câu nói rõ. Bài 04 không dùng chính sách $\varepsilon$-tham lam ở chỗ nào khác.
- Ghi vào `de-xuat-tac-gia` khi đóng bài: đề xuất thêm ngoại lệ vào VP-RL-5.

**Rà lại bài tập bản 2** (17:50): không có phát hiện chặn bàn giao hay nghiêm trọng. Người viết đã sửa cả năm mục nhẹ, gồm các số 2,4026 và 2,0026 ở 04.14.

Điều phối viên đọc lại diff cuối. Kiểm lại phép tính "vốn kỳ vọng giảm $0{,}2a$": $0{,}4a-0{,}6a=-0{,}2a$, đúng.

**G3 xong.**

**Storyboard bản 1:** 69 trang, 6 mạch (9/13/8/16/15/8), 120 phút, trung vị mật độ 30.

**Cổng NT của điều phối viên.** Chốt tám điểm mở:
- yêu cầu sửa: TB11 (tối đa 4 ký hiệu trong dòng), NT33 (mỗi mạch một "Câu hỏi:"), tên mạch 5 là "Lặp giá trị và các biến thể";
- năm điểm còn lại giữ nguyên.

Người viết đã sửa xong. Đóng băng: `frozen/storyboard-v1.md`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 18:06 | chấm storyboard vòng 1: toàn bài và mạch 1–6 | `run_review.sh` (Codex, chuyển sang Claude CLI khi hết lượt), MAXJ=2 | — | — | `nhan-xet-*-storyboard-*-vong1.md` |
| 18:06 | người vẽ hình: đổi nhãn khối 5, vẽ các tầng anchor-chain-summary (tiếp tục) | general-purpose | opus | high | `img/lec-04/` |
| 18:06 | người viết bài tập: đổi tên mạch 5 trong bảng (tiếp tục) | general-purpose | opus | high | `exercises.md` |

**Hình mới** (18:09):
- Nhãn khối 5 trong 12 tệp `anchor-chain*` đổi thành "Lặp giá trị, biến thể", 5 âm tiết.
- Thêm các tầng summary `-base`, `-l1`…`-l4` và các tầng của lookahead-switch, two-arrays-vs-one, policy-lattice-path.
- Điều phối viên xem contact sheet và tính lại hai số trên hình:
  - $V(\mathrm N)=1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$;
  - $Q(\mathrm M,\mathrm{ch})=1+\tfrac12(-\tfrac23)=\tfrac23$.
- Kết luận: **chấp nhận.**

**Vòng chấm storyboard 1** (xong 18:35; cả 7 phần do Claude CLI chấm):

| Phần | Ý đồ | Hiểu TT | Dẫn dắt | Trực quan hóa | VD–toán | Cân bằng | LT→TT |
|---|---|---|---|---|---|---|---|
| toàn bài | 7,5 | 7,5 | 7,0 | 8,0 | 8,0 | 7,5 | 8,0 |
| mạch 1 | 7,5 | 8,0 | 7,0 | 7,5 | 7,0 | 7,0 | 7,5 |
| mạch 2 | 7,5 | 8,0 | 7,0 | 8,0 | 8,0 | 7,5 | 8,0 |
| mạch 3 | 8,0 | 7,5 | 7,5 | 8,0 | 7,5 | 7,5 | 8,0 |
| mạch 4 | 8,0 | 7,5 | 7,5 | 8,0 | 7,5 | 8,0 | 8,0 |
| mạch 5 | 8,0 | 7,5 | 7,5 | 8,0 | 7,5 | 7,5 | 8,0 |
| mạch 6 (tiêu chí tổng kết) | 7,5 | TL 7,5 | 7,0 | bảng 7,0 | 7,5 | 7,0 | CH 8,0 |

Quyết định ghi ở `scratchpad/lec04/quyet-dinh-sb-v1.md`:
- chấp nhận đổi thứ tự mạch 2 và mạch 4 về đúng NT-RL-14, không thêm trang;
- mạch 6 thêm trang trả lời câu hỏi trung tâm và gộp 6-03 với 6-04;
- D1–D4 (suy tính tối ưu trước khi có định lý) sửa hết;
- bác mọi đề xuất thêm trang mà không bù.

Người viết storyboard sửa tiếp (cùng tác tử), bắt đầu 18:38.

**Storyboard bản 2** (19:08):
- 70 trang (9/13/8/16/15/9); trung vị 30.
- 127 hàng xử lý; 24 ý bị bác, mỗi ý có lý do; 16 câu hỏi cho tác giả.
- Lệch quyết định: bảng tổng kết đo được 97 > 60 nên tách thành 6-04 và 6-05. Chấp nhận vì vẫn trong trần 72 trang.
- Vòng chấm 2 đã khởi chạy, kèm `--prev` vòng 1. Người vẽ hình làm song song ba hình mới và sửa nhãn 15 hình.

**Hình theo storyboard bản 2** (19:22):
- Ba hình mới: neumann-stack, value-plane-paths, schedule-grid. Sửa nhãn trên 15 hình.
- Điều phối viên xem contact sheet và tính lại:
  - $T_{\pi_1}(4;0)=(3;2)$;
  - $T_*0=(2;1)$, rồi $(\tfrac{11}4;\tfrac74)$;
  - lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$: $(\tfrac23;-\tfrac53)\to(\tfrac74;\tfrac34)$;
  - Neumann: $d=\tfrac43$, tổng $\tfrac83$, $v_{\pi_2}(\mathrm M)=2$.
- Kết luận: **chấp nhận.** Ba chỗ lệch nhỏ so với storyboard cũng chấp nhận; storyboard sẽ được cập nhật theo.

**Vòng chấm storyboard 2** (xong 19:52): điểm 7,5–9,0.
- Toàn bài: 8,0–9,0.
- Mạch 1: 7,5–8,5.
- Mạch 2–5: 8,0–8,5. Mạch 4 PLATEAU, đổi cách sửa.
- Mạch 6: 7,5–8,5.

Cách sửa vòng này: lấp đúng chỗ hổng trong lời kể lại (`quyet-dinh-sb-v2.md`). Người viết storyboard sửa tiếp.

**Storyboard bản 3** (20:12):
- 70 trang, trung vị 30.
- Lấp khoảng 60 chỗ hổng trong phần kể lại. Bác 3 đề xuất.
- 12 hình cần sửa nhãn, người vẽ hình làm song song.

Vòng chấm 3 (vòng cuối) đã chạy, kèm `--prev` là báo cáo vòng 2.

**12 hình sửa theo storyboard bản 3** (20:19):
- Điều phối viên tính lại các số trên hình:
  - max-gap: $V_0=v_{\pi_{\mathrm{nh}}}$, $V_1=(\tfrac23;-\tfrac53)$; $f=(\tfrac43;\tfrac74)$, $g=(\tfrac23;-\tfrac23)$; $\tfrac{13}{12}\le\tfrac{29}{12}\le\gamma\cdot\tfrac{25}3=\tfrac{25}6$.
  - one-step-backup: $(\tfrac{11}4;\tfrac74)$; phần dư và sai số đều $\tfrac34$.
- Chấp nhận.

**Vòng chấm storyboard 3** (xong 20:52): điểm 8,0–9,0.

| Phần | Điểm |
|---|---|
| Toàn bài | 8,5–9,0 |
| Mạch 1 | 8,5–9,0 |
| Mạch 2 | 8,0–9,0 |
| Mạch 3 | 8,5–9,0 |
| Mạch 4 | 8,0–9,0 |
| Mạch 5 | 8,0–9,0 |
| Mạch 6 | 8,0–9,0 |

Năm phần đứng điểm (PLATEAU): toàn bài, mạch 2, 3, 4 và 6.

Đã đủ ba vòng. Người viết làm một lượt sửa gọn rồi chốt storyboard. Các điểm còn thiếu chuyển sang `de-xuat-tac-gia` ở G6.

**Storyboard chốt** (20:59) sau lượt sửa gọn:
- 70 trang (9/13/8/16/15/9), trung vị 30.
- Sửa 3 lỗi: chặn $I\le\prod$, nhãn phần dư ở 2-05, gợi ý chứng minh hàng 5 ở 6-03.
- Còn 17 điểm không sửa được, ghi ở `sb-xu-ly-vong3.md`. G6 chuyển các điểm này sang `de-xuat-tac-gia`.

**G4 xong.**

## G5: deck

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 21:00 | người viết deck | general-purpose | opus | high | `lecture-04-giai-mdp-bang-quy-hoach-dong.html` |
| 21:00 | người vẽ hình: sửa nhãn 12 hình theo storyboard 115467a (tiếp tục) | general-purpose | opus | high | `img/lec-04/` |

**Nhãn 12 hình theo storyboard 115467a** (21:03): điều phối viên kiểm lại vết $\ell=2$ bằng $T_{\pi_{\mathrm{ch}}}(\tfrac23;-\tfrac53)=(\tfrac43;\tfrac34)$, khớp. **Chấp nhận.**

**Deck bản 1** (21:42): 70 trang.
- `order_check` đạt.
- `deck_lint` không có lỗi chặn. Trung vị 30. Có 8 cờ trần 50, đều là ngoại lệ đã ghi trong storyboard.
- Kiểm trình duyệt 140 ảnh ở 1600 px và 390 px: 0 lỗi, không tràn.
- `formula_overflow` 0, `footer_check` 0. Cỡ chữ hình nhỏ nhất 15,0 px.
- Đông cứng: `frozen/deck-v1.html`.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 21:42 | chấm deck vòng 1, mạch 1–6 | `run_review.sh` (Claude CLI), MAXJ=2 | — | — | `nhan-xet-*-mach*-vong1.md` |
| 21:42 | rà độ chính xác deck (tiếp tục tác tử rà ghi chú) | general-purpose | opus | high | `ra/deck-do-chinh-xac-v1.md` |

Ghi lại để biên tập sau: hình `racing-mdp-deck.svg` còn lớp "Nóng, chậm: về Mát" của Bài 03 (người viết báo). Lỗi CSS `ol[type=A]` hiện a., b. ở cả Bài 03: ghi vào `de-xuat-tac-gia`, không sửa CSS chung.

**Vòng chấm deck 1** (xong 22:07; Claude CLI):

| Mạch | Điểm |
|---|---|
| 1 | 7,5–8,5 |
| 2 | 8,0–9,0 |
| 3 | 8,0–8,5 |
| 4 | 8,0–9,0 |
| 5 | 7,5–8,5 |
| 6 | 7,5–8,5 |

Quyết định ghi ở `scratchpad/lec04/quyet-dinh-deck-v1.md`:
- chấp nhận cả 10 mục của báo cáo rà độ chính xác;
- sửa theo chiến lược lấp chỗ hổng trong lời kể lại.

| 22:22 | người vẽ hình: A1–A10, B1–B9 theo `hinh/yeu-cau-deck-v1.md` (tiếp tục) | general-purpose | opus | high | `img/lec-04/` |

Điều phối viên kiểm số trong yêu cầu hình:
- A6: lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$; sai số $\tfrac{25}2,\tfrac{25}6,\tfrac74$; $2\Delta_*=\tfrac{50}3,\tfrac{29}6,\tfrac74$.
- A7: sai số sau 6 lần gán: đồng bộ $\tfrac38$, tại chỗ $\tfrac{33}{128}$, lịch tùy chọn $\tfrac{43}{128}$.

Cả hai khớp.

**Hình vòng sửa 1** (22:34): 7 tệp `-slide` mới và 15 nhóm tệp sửa tại chỗ.

Điều phối viên đã xem contact sheet và kiểm:
- racing-mdp-slide: các cạnh của $\pi_1$ đúng (Mát nhanh, Nóng chậm);
- residual-line: $\tfrac72\le2+\tfrac12\cdot\tfrac72$;
- vi-bounds: (c) khít ở $k=2$;
- cartpole: 22,5 / 43,6 / 343,4, khớp ghi chú dòng 1173.

**Chấp nhận.**

**Deck bản 2** (22:50):
- Sửa 49 trang. Xử lý 87 đề xuất, bác 24 (có lý do), 4 câu hỏi cho tác giả. Sửa cả 10 mục của báo cáo độ chính xác.
- Gắn 7 hình mới.
- Kiểm: `deck_lint` 0 lỗi chặn, trung vị 30; `order_check` 16/16; `formula_overflow` 0.
- Còn lỗi `footer_check` ở 6-01 (873 > 863). Người vẽ hình đang thu chiều cao hình xuống ≤ 640.

- Thu chiều cao hình anchor-chain-summary xuống 1100×628; `footer_check` chạy lại: 0 trang lỗi.
- Đông cứng `frozen/deck-v2.html` lúc 22:51. Chạy song song:
  - chấm deck vòng 2, mạch 1–6, kèm `--prev` vòng 1;
  - rà lại độ chính xác deck v2 (tiếp tục cùng tác tử).

**Rà lại độ chính xác deck v2** (22:54):
- 10 mục của vòng 1 đã sửa đúng. Số trên các hình mới và hình sửa đều đúng.
- Phát hiện mới:
  - 2-09, trung bình: "$\gamma=1$: không có điểm bất động" thiếu "luôn chậm", nên câu sai.
  - 5-08, trung bình: định nghĩa lặp chính sách tổng quát bị thu hẹp thành lặp chính sách cải biên, lệch Định nghĩa 04.25.
  - 1-06, nhẹ: con số 3 không được giải thích.
- **Lỗi điều phối:** deck v2 chưa gắn 7 hình `-slide.svg` (bảng "Hình chờ gắn"). Lệnh grep của điều phối viên trước đó in ra danh sách `ls`, nên điều phối viên đọc nhầm là đã gắn.
- Vòng chấm 2 đang chạy trên v2 chưa có các hình này. Không dừng được tiến trình chấm, nên để vòng 2 chạy hết trên v2. Người biên tập gắn hình cùng lượt sửa vòng 2, sau khi vòng 2 xong. Không sửa deck trong lúc đang chấm.

**Vòng chấm deck 2** (xong 23:22):

| Mạch | Điểm |
|---|---|
| 1 | 8,0–8,5 |
| 2 | 8,5–9,0 |
| 3 | 8,5–9,0 |
| 4 | 8,5–9,0 |
| 5 | 8,0–9,0 |
| 6 | 8,0–8,5 |

- Năm mạch đứng điểm (PLATEAU): 1, 2, 4, 5, 6.
- Quyết định ghi trong `quyet-dinh-deck-v2.md`:
  - gắn 7 hình;
  - sửa 3 mục độ chính xác;
  - đổi sang chiến lược lấp chỗ hổng trong lời kể lại.
- Người biên tập tiếp tục sửa.

**Deck bản 3** (23:51):
- Đã gắn đủ 7 hình `-slide`; điều phối viên kiểm lại bằng grep.
- Sửa 34 trang. Sửa 3 mục độ chính xác. Lấp chỗ hổng ở 38 dòng tiêu chí. Bác 13 đề xuất.
- Kiểm: `deck_lint` 0 lỗi chặn, trung vị 30; `order_check` 16/16; `formula_overflow` 0; `footer_check` 0; trình duyệt 0 lỗi.
- Đông cứng ở `frozen/deck-v3.html`.
- Chạy song song: người vẽ hình sửa C1–C6; vai độ chính xác rà lại v3.

**Rà lại độ chính xác deck v3** (23:58):
- Không còn lỗi chặn bàn giao, nghiêm trọng hay trung bình.
- Có 3 mục nhẹ: alt, $\gamma<1$ ở 6-03, câu 4-12. Người biên tập đã sửa cả ba. Người vẽ hình đã sửa `desc` của SVG.
- Kiểm máy: `deck_lint` 0 lỗi chặn, trung vị 30; `footer_check` 0.

**Chu kỳ 1 của deck xong.** Commit và push.

Commit `be1734e` đã push. Pages đang build.

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 23:59 | chấm deck vòng 3 (chu kỳ 2), mạch 1–6, có `--prev` vòng 2 | `run_review.sh` | — | — | `nhan-xet-*-vong3.md` |

**Vòng chấm deck 3** (xong 00:22):
- Điểm từng mạch: mạch 1: 8,0–9,0; mạch 2: 8,5–9,0; mạch 3: 8,5–9,0; mạch 4: 8,5–9,0; mạch 5: 8,0–8,5; mạch 6: 8,0–9,0.
- Cả sáu mạch đều đứng điểm. Mạch 1, 2, 4, 5, 6 đứng điểm lần thứ hai.
- Xử lý: một lượt sửa gọn (`quyet-dinh-deck-v3.md`), sau đó chấm vòng 4 để khép chu kỳ 2, rồi dừng.

**Deck bản 5, sau lượt sửa gọn** (00:40):
- Sửa 17 trang, không thêm trang hay hình.
- Bác 6 mục. 12 điểm trừ không sửa được, chuyển sang `de-xuat-tac-gia`.
- Kiểm: `deck_lint` 0 lỗi chặn; `order_check` 16/16; trình duyệt 0 lỗi; `footer_check` 0.
- Đang chạy song song: người vẽ hình sửa nhãn 7 hình; vai độ chính xác rà lại v5.

- Đã sửa 3 mục của lượt rà độ chính xác v5: 5-09 (điều kiện mỗi ô được cập nhật vô hạn lần), 5-08 ($V_0$), 5-05 (đổi sang "≤").
- Người vẽ hình đã sửa nhãn 7 hình; viewBox giữ nguyên.
- Đông cứng `deck-v6`. Chấm vòng 4 (khép chu kỳ 2), bắt đầu lúc 00:44.

## G6: đóng bài (chạy song song với vòng chấm deck 4)

| Giờ | Vai | Loại | Mô hình | Effort | Đầu ra |
|---|---|---|---|---|---|
| 00:44 | người đồng bộ dẫn chiếu 04.k ở Bài 05–13 (tiếp tục tác tử G6 của Bài 03) | general-purpose | opus | high | `materials/lec-05…13`, `lecture-05…13` |

**Đồng bộ G6** (00:51):
- Đã sửa 75 dòng ở Bài 05–11. Điều phối viên đọc diff Bài 10 và Bài 11; dẫn Nhận xét 02.16 cho chặn $\lvert v_\pi\rvert$ là đúng.
- Commit mỗi bài một lần: 0a5a7bc (05), 3e7b455 (06), 7285be6 (07), db48d11 (09), 671e9bc (10), 90c014e (11). Đã push.
- Còn lại cho tác giả: chữ "Markov dừng" ở lec-09:25 và deck lec-11:440 (dẫn Bài 03, không phải Bài 04).

**Vòng chấm deck 4** (xong 01:07, khép chu kỳ 2):

| Mạch | Điểm |
|---|---|
| 1 | 8,0–9,0 |
| 2 | 8,5–9,0 |
| 3 | 8,5–9,0 |
| 4 | 8,5–9,0 |
| 5 | 8,5 (vòng 3: 8,0–8,5) |
| 6 | 8,5–9,0 (vòng 3: 8,0–9,0) |

Quyết định:
- Đây là lần đứng điểm thứ hai, và lượt sửa gọn đã làm. Theo quy trình, dừng chấm cho cả sáu mạch.
- Các tiêu chí < 9 và những mục còn lại của vòng 4 chuyển vào `de-xuat-tac-gia`.
- Còn phải làm: rà độ chính xác lần cuối (v6), sửa thẻ trang chủ, rồi commit chu kỳ 2.

**Rà độ chính xác v6 và sửa cuối** (01:12):
- 3 mục nhẹ, đã sửa hết:
  - Câu ở dòng 797 sai: $(21/8;13/8)$ là giá trị của một chính sách ngẫu nhiên (Mát chọn nhanh xác suất 5/12, Nóng chọn chậm xác suất 186/209; điều phối viên tính lại). Đã sửa thành "không là giá trị của chính sách tất định nào, chưa được chứng nhận".
  - Hình lịch cập nhật thêm "ô gán vô hạn lần → hội tụ".
  - alt khớp nhãn mới.
- Kiểm: `deck_lint` 0 lỗi chặn (8 ngoại lệ đã nhận); `footer_check` 0; `formula_overflow` rỗng; trình duyệt 1600 và 390: 70 trang, 0 lỗi, 0 `.katex-error`, 0 ảnh hỏng; điều phối viên đã xem ảnh chụp hai hình.
- **Chu kỳ 2 của deck xong. Dừng chấm.** Đề xuất cho tác giả ở `de-xuat-tac-gia-2026-12-25.md`.
