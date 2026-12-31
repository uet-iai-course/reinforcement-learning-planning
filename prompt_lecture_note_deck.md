# /goal — Quy trình hai giai đoạn cho một buổi học: lecture note rồi slide deck

## Biến đầu vào

- `BÀI_NN`: số bài cần xử lý, ví dụ `BÀI_06`. Có thể thay bằng tên bài hoặc đường dẫn tệp trong kho nguồn học kỳ 2 năm học 2025–2026 tại `RL-hk2-2025-2026/`; sản phẩm đích vẫn thuộc học kỳ 1 năm học 2026–2027.
- Suy ra số bài và tên bài từ tên tệp, nội dung nguồn và các bài hiện có. Nếu vẫn không xác định được, dừng sau khi kiểm kê và hỏi người dùng. Không tự chọn bài.

## Phạm vi và chuẩn

- Học phần là **Học tăng cường** (học kỳ 1, 2026–2027), tuân theo `AGENTS.md`. Không nhầm chuẩn Học tăng cường với giải thuật dữ liệu lớn; mọi thuật ngữ, công thức, giả thiết phải theo tiêu chuẩn Học tăng cường trong `AGENTS.md`.
- Tham khảo trực tiếp `../ds-foundation-algorithms/AGENTS.md`, `../ds-foundation-algorithms/2627-1/material-viewer.*`, `material-index.css`, `materials/_templates/lecture-note.md` và `index.html`; chuyển các cơ chế dưới đây sang Học tăng cường, không sao chép nội dung môn học:
  - Lecture note của mỗi bài nằm tại `2627-1/materials/lec-NN/lecture-note.md`.
  - Lecture note Markdown là bản nội dung đã kiểm định dùng để đồng bộ slide deck. Không sao chép nguyên văn note lên trang chiếu; giữ chung thuật ngữ, ký hiệu, giả thiết, ví dụ và thứ tự khái niệm.
  - Mỗi thẻ trong `2627-1/index.html` có bốn nhóm: **Bài giảng** (link slide deck), **Ghi chú bài giảng** và **Bài tập** (link material-viewer) và **Thực hành** (link Colab và tải notebook). Link viewer chỉ được thêm khi lecture note hoặc exercises đã đạt kiểm định; nhóm chưa có ghi `Chưa có`.
  - Phân loại chủ đề của mỗi bài gồm bốn nhóm: **cốt lõi**, **cầu nối**, **bổ sung**, **đọc thêm**. Phân loại này nằm trong `planning/lec-NN/outline.md`, mục "Phân loại chủ đề"; ghi chú bài giảng không có mục "Bản đồ chủ đề" (quyết định của người dùng 2026-11-04, áp dụng cho mọi ghi chú từ 2026-11-08). Đề xuất mục cầu nối hoặc bổ sung chỉ khi có khoảng trống cụ thể đã chỉ ra và có nguồn cụ thể; không thêm cho đủ.
  - Dùng `note-topic-id` trong lecture note và `data-slide-id` trong slide deck để ánh xạ hai chiều giữa note và trang chiếu.
- Ngôn ngữ, biên tập, `no-ai-slop`, `quill`, cấu trúc học tập, tiêu chuẩn toán học và RevealJS theo đúng `AGENTS.md`. Lecture note tuân theo `AGENTS.md` §"Tiêu chuẩn giáo trình cho ghi chú bài giảng" (giọng kể "chúng ta/ta", môi trường có số hiệu, mười bốn loại khối, đoạn móc nối, tình huống áp dụng, kiểm định ghi chú). Slide deck tuân theo §"Văn phong và mật độ mặt trang chiếu" và §"Trang tiêu đề mạch". Bài tập tuân theo §"Ghi chú bài giảng, bài tập và bài thực hành".

## Quy tắc vận hành bắt buộc

- Người dùng cho phép Claude Code **commit và push** sau khi hoàn tất lecture note hoặc slide deck, không cần hỏi lại. Thực hiện commit và push ngay khi cổng kiểm soát của giai đoạn đạt.
- Cấm force push, rebase và viết lại lịch sử Git.
- Tiêu đề, nội dung trang chiếu, ghi chú diễn giả, ghi chú bài giảng và lời giải phải có văn phong trang trọng, học thuật. Dùng `no-ai-slop`: tác tử soạn hoặc sửa biên tập rồi tự kiểm trực tiếp bằng `eval.md`; tác tử rà soát chỉ đọc nêu mẫu diễn đạt, trích đoạn và đề xuất sửa theo chế độ Detect. Cấm văn nói mô phỏng, câu hỏi tu từ, lời ca tụng, khẩu hiệu, lời dẫn rỗng, nhịp câu khuôn mẫu và chỉ dẫn biên soạn, điều hành lớp hoặc thao tác trình chiếu trong sản phẩm. Giữ giả thiết, ký hiệu, nguồn, phép suy luận và yêu cầu học tập như “Tính”, “Xác định”, “Chứng minh”. Ghi phạm vi và kết quả biên tập trong nhật ký rà soát.
- Dùng `quill` để rà dàn ý và tính liên tục, nhưng **không tạo `quill.json`**.
- Phiên Claude Code chính là điều phối viên và kiểm soát chất lượng, chạy Claude Opus 5.5 (`claude-opus-5-5`); điều phối viên không tự đảm nhận vai soạn, rà soát hay chỉnh sửa. Mọi tác tử con, kể cả tác tử tạo tiếp, dùng Claude Opus 5.5 (`claude-opus-5-5`) với mức suy luận theo vai ở `../CLAUDE.md` mục "Effort by role" qua cơ chế tác tử gốc của Claude Code: công cụ `Agent` với `model: "opus"`, `effort` theo vai, loại `general-purpose` hoặc loại tác tử trong `.claude/agents/` khai báo `claude-opus-5-5`; không dùng `fork`; gọi lại hay mở tác tử mới theo `../CLAUDE.md` mục "Reusing agents". Mỗi nhiệm vụ phải nêu vai trò, đầu vào, đầu ra, phạm vi tệp và điều kiện hoàn thành. Mọi đầu ra của tác tử con được điều phối viên rà và ghi quyết định `chấp nhận | yêu cầu sửa | bác bỏ` vào nhật ký trước giai đoạn phụ thuộc, theo `AGENTS.md` §"Điều phối mô hình trong dự án".
- Không dùng OpenRouter, cầu nối `../tools/openrouter-mcp/` hoặc script gọi mô hình qua API/CLI. Các ủy quyền OpenRouter trong hồ sơ lịch sử hết hiệu lực. Không đọc hoặc nạp `.env`, `.env.*` hay bí mật để xác thực tác tử.
- Ghi tên tác tử, vai trò và mô hình đã chỉ định từ lời gọi công cụ. Chỉ ghi mô hình thực chạy hoặc tuyến xác thực khi công cụ cung cấp bằng chứng; lời tự khai của tác tử không phải bằng chứng thực thi.
- Tác tử chỉ đọc chạy song song trong giới hạn khả dụng; chia lượt khi cần để giữ đủ năm vai độc lập. Chỉ một tác tử ghi tệp tại một thời điểm. Khi không tạo được tác tử theo quy định, báo lỗi và dừng phần phụ thuộc; tiếp tục công việc độc lập đã được phép, không đổi mô hình ngầm.

## Giai đoạn I — Lecture note

1. **Kiểm kê và lập kế hoạch:** giao một tác tử lập kế hoạch chỉ đọc; điều phối viên chấp nhận kế hoạch trước khi giao tác tử chỉ đọc khác phân tích nguồn chi tiết. Tác tử lập kế hoạch và tác tử phân tích nguồn đề xuất bản đồ chủ đề độc lập. Đầu ra bất biến của đợt này gồm mục tiêu, tiên quyết, bảng ánh xạ nguồn, kiểm kê công thức–ví dụ–hình–mã, rủi ro và hai bản đề xuất chủ đề.
2. **Hợp nhất bản đồ chủ đề (reader/reviewer):** một tác tử riêng đối chiếu hai đề xuất và phân loại `cốt lõi`, `cầu nối`, `bổ sung`, `đọc thêm`. Mỗi mục ghi nguồn, vai trò trong mạch, kiến thức đầu vào, sản phẩm học tập, vị trí, kết nối trước–sau và tác động phạm vi. Chỉ giữ mục cầu nối hoặc bổ sung khi nó sửa một khoảng trống cụ thể và có nguồn phù hợp. Kết quả ghi vào `planning/lec-NN/outline.md`, mục "Phân loại chủ đề", không vào ghi chú. Điều phối viên duyệt phạm vi trước khi writer chạy.
3. **Soạn note (một tác tử, tuần tự):** giao tác tử soạn phạm vi tệp cụ thể để tạo `2627-1/materials/lec-NN/lecture-note.md` từ `materials/_templates/lecture-note.md`. Mỗi chủ đề có `note-topic-id`; công thức dùng `$...$`/`$$...$$`; mỗi khái niệm trọng tâm đi theo vấn đề → trực giác → ví dụ tính tay → hình thức/thuật toán → ứng dụng và giới hạn → kiểm tra, trình bày theo tám bước của `AGENTS.md` §"Mẫu trình bày một khái niệm" với môi trường có số hiệu, đoạn móc nối, đoạn "Trong thực hành", kết mục bằng văn xuôi, tình huống áp dụng, tóm tắt chương và bài tập củng cố ba mức. Tác tử soạn đối chiếu cách diễn giải của giáo trình chuẩn và ghi mục đã tham khảo vào nhật ký. Chỉ gộp bước khi vẫn giữ một luận điểm trung tâm và ghi lý do trong dàn ý cùng nhật ký rà soát. Ghi nguồn theo trang hoặc trang chiếu nguồn. Biên tập theo `no-ai-slop`; rà dàn ý và tính liên tục bằng `quill` mà không tạo `quill.json`.
4. **Năm tác tử rà soát độc lập:** giao năm vai góc nhìn sinh viên, chuyên gia Học tăng cường, độ chính xác toán học–thuật toán, phản biện học thuật–giảng dạy và kết nối–mạch viết. Tất cả dùng Claude Opus 5.5 (mức suy luận `high`) và chỉ đọc cùng một bản đã cố định; chạy song song trong giới hạn khả dụng, chia lượt khi cần. Mỗi báo cáo có `mức độ`, `vị trí`, `vấn đề`, `bằng chứng`, `đề xuất sửa`. Vai phản biện học thuật–giảng dạy rà cả văn phong bằng `no-ai-slop`.
5. **Sửa tuần tự:** một writer hợp nhất báo cáo và sửa note tuần tự; ghi quyết định với đề xuất không áp dụng vào nhật ký rà soát.
6. **Recheck theo phạm vi:** sau mỗi lần sửa, chỉ rà lại các phần bị ảnh hưởng và hai mục lân cận mỗi phía. Nếu sửa mở bài, kết bài hoặc luận điểm trung tâm, rà lại toàn bộ.
7. **Cổng kiểm soát giai đoạn I:** note đạt bảng kiểm `AGENTS.md` §"Kiểm định ghi chú bài giảng", mọi lỗi chặn bàn giao và nghiêm trọng đã xử lý, bản đồ chủ đề đủ bốn nhóm, `note-topic-id` duy nhất, không vi phạm no-ai-slop; viewer mở được với 0 lỗi KaTeX.
8. **Công bố và index:** với lecture note đầu tiên, tạo hoặc thích nghi `material-viewer.html`, `material-viewer.css`, `material-viewer.js`, `material-index.css`, `materials/_templates/lecture-note.md` và thư viện cục bộ cần thiết; cập nhật `.gitignore` để các tệp công khai này được theo dõi. Viewer phải làm sạch HTML, chỉ nhận `doc` trong `materials/lec-NN/`, buộc NN của `doc` và `deck` trùng nhau, render KaTeX cục bộ và dùng được bằng bàn phím. Trong `index.html`, liên kết ghi chú dùng đúng dạng `material-viewer.html?doc=materials/lec-NN/lecture-note.md&deck=lecture-NN-<ten-bai>.html`. Chưa đạt kiểm định thì hiển thị `Chưa có`, không tạo liên kết giả. Ghi trong `review-log.md` rằng nhóm tài nguyên hai liên kết thay thế quy tắc một liên kết duy nhất hiện có trong `AGENTS.md`, theo yêu cầu của goal này.
9. **Commit và push** khi cổng đạt (đã được phép, không hỏi lại). Kiểm tra `git status --short` và diff; không đưa tệp tạm hoặc thay đổi bài khác vào commit. Dùng `feat(materials-NN): add <ten-bai> lecture note` hoặc `fix(materials-NN): revise <ten-bai> lecture note`, rồi `git push origin main`. Thông báo tệp, URL ghi chú, kiểm tra, sai khác có chủ ý và giới hạn.

## Giai đoạn II — Slide deck

1. **Kế hoạch deck (reader):** từ lecture note đã đạt kiểm định, lập kế hoạch ánh xạ `note-topic-id` → `data-slide-id`, dàn ý 5–7 mạch `<section>` ngoài, storyboard và thời lượng 120 phút.
2. **Soạn deck (một writer, tuần tự):** tạo `2627-1/lecture-NN-<ten-bai>.html`, SVG tại `2627-1/img/lec-NN/`, và ba tệp quy trình tại `2627-1/planning/lec-NN/` (`outline.md`, `storyboard.md`, `review-log.md`) theo đúng `AGENTS.md`: mẫu `lecture-template.html`, `lecture-style.css` + `lecture-course.css`, `lang="vi"`, khung 1280×720, thư viện cục bộ, `data-slide-id` duy nhất, ghi chú diễn giả `<aside class="notes">`, mọi hình vẽ lại SVG; mạch mở đầu có trang tiên quyết, mục tiêu, Nội dung, vấn đề trung tâm; mỗi mạch còn lại mở bằng trang tiêu đề mạch `section.strand-title`; mặt trang theo trần mật độ 40/60/80 âm tiết; mỗi cụm có bài tập "Lời giải:" trên mặt trang; mạch kết luận có bảng tổng kết ba cột và câu hỏi tự kiểm tra. Biên tập theo `no-ai-slop`; rà bằng `quill` không tạo `quill.json`.
3. **Năm tác tử rà soát độc lập:** dùng đúng năm vai và cơ chế tác tử gốc ở giai đoạn I; rà slide deck, ghi chú diễn giả và ánh xạ với lecture note.
4. **Sửa tuần tự và recheck theo phạm vi:** như giai đoạn I.
5. **Cổng kiểm soát giai đoạn II:**
   - Kiểm định viewer/RevealJS: chạy `../.venv/bin/python -m reloadserver 8765` tại thư mục gốc (cổng là đối số vị trí, không dùng `--port`); mở `http://localhost:8765/2627-1/lecture-NN-<ten-bai>.html` và duyệt mọi trang ngang, dọc; kiểm tra tràn chữ, công thức KaTeX, SVG, đường dẫn, bàn phím, tương phản ở khung 16:9 và màn hình hẹp.
   - Kiểm định index: `2627-1/index.html` có thẻ bài với nhóm **Bài giảng** (link deck) và nhóm **Ghi chú bài giảng** (link material-viewer tĩnh, chỉ khi note đã đạt kiểm định); không link tới tệp quy trình.
   - Kiểm định material-viewer tĩnh: viewer hiển thị đúng nội dung Markdown, `note-topic-id` khớp bảng "Phân loại chủ đề" trong `outline.md`, không phụ thuộc mạng.
   - Rà trực quan sau cùng bằng Chromium không giao diện qua Playwright, chụp ở 1600×900 và 390×844; nếu không mở được trình duyệt, báo rõ giới hạn và không tuyên bố đã kiểm tra trực quan.
6. **Commit và push** khi cổng đạt (đã được phép, không hỏi lại). Kiểm tra `git status --short` và diff. Dùng `feat(lecture-NN): add <ten-bai> slide deck` cho deck mới hoặc `fix(lecture-NN): revise <ten-bai> slide deck` cho lần sửa đáng kể, rồi `git push origin main`. Bàn giao tệp deck, URL cục bộ cổng 8765, tệp note, hình đã vẽ lại, kiểm tra, sai khác có chủ ý, ngoại lệ và giới hạn.

## Giai đoạn III — Bài tập (`exercises.md`, khi người dùng yêu cầu)

1. **Soạn (một writer, tuần tự):** sau khi deck đã commit, tạo `2627-1/materials/lec-NN/exercises.md` từ `materials/_templates/exercises.md` theo `AGENTS.md` §"Ghi chú bài giảng, bài tập và bài thực hành": đoạn mở nêu quan hệ với ghi chú, bảng `Mạch | Mở phần | Bài tập` dẫn tới trang tiêu đề mạch (`#/N/1`), mục "Hướng dẫn và ký hiệu" nêu lại dữ kiện dùng chung, mỗi bài có dòng "Mức độ", dòng "Trùng trang chiếu" khi có, `exercise`, `hint`, `solution` với "Kiểm tra lại" nêu lỗi thường gặp; số hiệu `Bài tập NN.k` dùng chung bộ đếm với ghi chú; không lặp đề bài của mục "Bài tập củng cố".
2. **Rà soát:** ba vai chỉ đọc chạy song song: độ chính xác toán học và thuật toán (tính lại mọi lời giải), góc nhìn sinh viên (dữ kiện đủ trong khối, mức độ đúng, tiên quyết có trong ghi chú), phản biện sư phạm kèm `no-ai-slop` Detect. Sửa tuần tự và rà lại phần bị ảnh hưởng.
3. **Cổng kiểm soát:** viewer mở `exercises.md` với 0 lỗi KaTeX, mọi liên kết tới deck trỏ đúng trang, lời giải trùng kết quả trang chiếu; thêm nhóm **Bài tập** vào thẻ bài trong `index.html`.
4. **Commit và push:** `feat(materials-NN): add <ten-bai> exercises` hoặc `fix(materials-NN): revise <ten-bai> exercises`.

## Nguyên tắc pipeline và mức song song

- Chia công việc thành các đợt `fan-out → fan-in → cổng kiểm soát`. Chỉ mở đợt sau khi đầu vào chung đã ổn định và điều phối viên đã chấp nhận đầu ra của đợt trước.
- Song song hóa các tác vụ chỉ đọc độc lập: các gói nguồn không trùng nhau sau khi kế hoạch đã được chấp nhận; năm reviewer; các kiểm tra liên kết, công thức, cấu trúc và tài nguyên. Mỗi tác tử nhận danh sách tệp, mục tiêu, sản phẩm và điều kiện dừng rõ ràng; chia lượt theo giới hạn số tác tử khả dụng.
- Đóng băng hồ sơ nguồn và đặc tả đã duyệt trước khi writer chạy. Reviewer đọc cùng một checkpoint để báo cáo có thể hợp nhất.
- Chỉ một writer được sửa một tập tệp tại một thời điểm. Không để writer của lecture note và writer của slide deck chạy đồng thời. Không sửa deck khi giai đoạn lecture note chưa commit và push thành công.
- Sau khi hợp nhất báo cáo, tạo một hàng đợi sửa tuần tự. Thay đổi toán học hoặc thuật toán quay lại reviewer độ chính xác; thay đổi cấu trúc hoặc câu chuyển quay lại reviewer mạch viết; thay đổi hiển thị quay lại kiểm định trực quan.
- Có thể kiểm kê nguồn của bài kế tiếp trong một pipeline riêng chỉ khi người dùng đã chỉ định bài đó; không để đầu ra hoặc writer của hai bài trộn chung commit.

## Checklist đầu ra

- [ ] `2627-1/materials/lec-NN/lecture-note.md` đạt kiểm định, có `note-topic-id`, không có mục "Bản đồ chủ đề"; phân loại bốn nhóm nằm trong `outline.md`.
- [ ] `2627-1/lecture-NN-<ten-bai>.html` đạt kiểm định RevealJS, ánh xạ `data-slide-id` ↔ `note-topic-id` đầy đủ.
- [ ] SVG trong `2627-1/img/lec-NN/`, không ảnh raster trái phép.
- [ ] `2627-1/planning/lec-NN/` đủ `outline.md`, `storyboard.md`, `review-log.md`.
- [ ] `2627-1/index.html` cập nhật bốn nhóm Bài giảng / Ghi chú bài giảng / Bài tập / Thực hành; nhóm chưa có ghi `Chưa có`.
- [ ] Deck có trang tiêu đề mạch cho mọi mạch trừ mạch mở đầu, không trang nào vượt trần mật độ mà không có ngoại lệ trong storyboard.
- [ ] Lecture note đạt bảng kiểm §"Kiểm định ghi chú bài giảng"; `exercises.md` (nếu có) đạt cổng giai đoạn III.
- [ ] Material-viewer tĩnh hoạt động và được liên kết.
- [ ] Năm báo cáo reviewer độc lập cho mỗi giai đoạn; mọi lỗi bắt buộc đã xử lý.
- [ ] Tiêu đề, nội dung hiển thị, lecture note và ghi chú diễn giả có văn phong trang trọng, học thuật, không còn văn nói mô phỏng hoặc chỉ dẫn điều phối; đã tự kiểm trực tiếp theo `no-ai-slop/eval.md`.
- [ ] Kiểm định cổng 8765 và rà trực quan bằng trình duyệt hoàn tất.
- [ ] Commit và push đã thực hiện sau mỗi giai đoạn, không force push.

## Điều kiện dừng

- Không xác định được số bài hoặc tên bài sau khi kiểm tra tên tệp và nội dung nguồn: dừng và hỏi người dùng.
- Không tạo được tác tử Claude Opus 5.5 (mức suy luận của vai) qua cơ chế gốc: dừng phần phụ thuộc, báo lỗi và giới hạn; tiếp tục công việc độc lập đã được phép, không chuyển sang OpenRouter hoặc mô hình khác.
- Thiếu giả thiết, ảnh raster cần ngoại lệ hoặc thông tin không suy ra được từ kho: dừng phần bị ảnh hưởng và hỏi người dùng.
- Cổng kiểm soát không đạt sau khi sửa: không commit, tiếp tục xử lý rồi chạy lại kiểm định.
