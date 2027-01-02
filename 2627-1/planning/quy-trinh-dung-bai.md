# Quy trình dựng lại một bài của rl-plan (NT-RL-17)

Người dùng duyệt ngày 2026-12-23 (nhật ký yêu cầu thay đổi, hàng 70): "Tạo một quy trình thực hiện cho từng bài (không làm song song nhiều bài, có thể song song các thành phần của 1 bài), cho phép hoạt động trong khoảng 12h mỗi bài để có đủ thời gian xử lý nhiều vòng, tăng điểm số đánh giá, quy trình thực hiện tự động, tự đề xuất không cần hỏi, báo cáo tiến độ định kì 15 phút".

Quy tắc nội dung không đổi: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL, BT-RL, NT-RL-1–16, TB1–TB33, VP-RL) cùng bốn tệp nguyên tắc chung. Tệp này chỉ quy định cách chạy. Khi tệp này khác NT-RL-16, tệp này thắng (NT-RL-17).

**Kích hoạt.** Người dùng nêu một bài ("dựng lại Bài 05 rl-plan", "rl05"). Điều phối viên đọc tệp này, `NGUYEN-TAC-HOC-PHAN.md`, bảng bố cục dự kiến trong `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, rồi chạy tới hết bài mà không hỏi lại.

## 1. Nguyên tắc vận hành

- **Một bài một lúc.** Bài sau chỉ bắt đầu khi bài trước đã đóng (giai đoạn G6) hoặc hết ngân sách giờ.
- **Song song trong bài.** Các thành phần của bài chạy song song khi mỗi tác tử ghi tệp riêng: ghi chú, hình SVG, mã trong scratchpad, `exercises.md`, storyboard, HTML deck. Hai tác tử không bao giờ ghi cùng một tệp. Người viết ghi chú và người viết HTML deck không chạy cùng lúc (`CLAUDE.md` của học phần).
- **Ngân sách 12 giờ đồng hồ mỗi bài**, tính từ lúc bắt đầu G1, chia theo hộp thời gian ở mục 3.
  - Hết hộp của một giai đoạn: commit bản tốt nhất đã qua kiểm độ chính xác và kiểm máy, rồi sang giai đoạn sau.
  - Hết 12 giờ: đóng bài theo G6 với phần đã đạt.
  - Giai đoạn xong sớm thì giờ còn dư dồn cho các vòng chấm deck.
- **Tự quyết, không hỏi.** Điều phối viên tự quyết mọi mục mở:
  - dàn ý, bố cục mạch, thuật toán chính;
  - đề xuất cấu trúc nằm trong trần và nguyên tắc;
  - sửa ghi chú theo NT3 khi deck cần;
  - cách hiểu khi hai quy tắc vênh nhau: theo thứ tự ưu tiên của mục 0; vẫn không phân định được thì chọn cách chặt hơn.

  Mỗi quyết định ghi một dòng (quyết định, lý do, căn cứ) vào `review-log.md`; quyết định tác giả nên xem lại ghi thêm vào `2627-1/planning/lec-NN/de-xuat-tac-gia-<ngày>.md`. Tác giả đọc trên website sau đó.
- **Chỉ dừng để báo** (rồi chuyển sang việc khác của bài) khi:
  - cần ảnh raster;
  - thiếu một nguồn bắt buộc;
  - cần sửa nguyên tắc chung, hoặc sửa học phần hay bài khác ngoài các chỗ dẫn chéo theo bảng số hiệu;
  - gặp lỗi hạ tầng không tự khắc phục được: push bị từ chối sau hai lần thử, Codex và Claude CLI đều hết hạn mức, máy hết bộ nhớ lặp lại.
- **Báo cáo tiến độ 15 phút một lần** (mục 7), bằng một tác vụ định kỳ của phiên.
- **Mô hình.** Điều phối viên chạy Opus 5.5 ở mức `high`. Mọi vai là `Agent`, `subagent_type: "general-purpose"`, `model: "opus"`, mức theo vai ở `../CLAUDE.md` mục "Effort by role". Gọi lại hay mở tác tử mới theo mục "Reusing agents" của cùng tệp. Chấm độc lập dùng `../tools/deck/codex_review.py --engine auto` (Codex trước, hết hạn mức thì Claude CLI).
- **Tải máy và tác tử bị ngắt:** xem mục 1a (người dùng 2026-12-23: "Nhớ kiểm soát bộ nhớ và khởi tạo lại sub agent khi bị ngắt giữa chừng").
- **Git.**
  - Mỗi giai đoạn đạt thì commit và push không cần hỏi.
  - Stage đúng đường dẫn, chạy `git diff --check` và `git diff --cached --check`.
  - Kiểm `git log origin/main..HEAD` trước khi push, xác nhận bằng `git branch -r --contains HEAD`, rồi kiểm Pages build.
  - Không đụng thay đổi đang chờ của phiên khác.

## 1a. Kiểm soát bộ nhớ và khởi tạo lại tác tử

Máy có 15 GiB RAM, dùng chung với các phiên Claude khác. Mỗi tác tử hay tiến trình `claude -p` tốn khoảng 200–600 MB.

- **Trần đồng thời:**
  - khoảng 5 tác tử chạy cùng lúc;
  - tối đa 2 tiến trình `claude -p` chấm cùng lúc: `run_review.sh` chờ khi đã có ≥ 2 tiến trình `claude -p --model`, kể cả của phiên khác;
  - các việc còn lại xếp hàng đợi.
- **Trước mỗi đợt khởi chạy:** chạy `free -h`.
  - Bộ nhớ khả dụng dưới 3 GiB: chưa khởi chạy, chờ 2 phút rồi kiểm lại.
  - Dưới 1,5 GiB: chỉ còn một tác tử ghi và một tiến trình chấm.
  - Báo cáo 15 phút ghi mức bộ nhớ khả dụng.
- **Thiết kế để tiếp tục được:**
  - Mỗi bản giao việc yêu cầu tác tử lưu kết quả xuống tệp sau từng phần: người viết sau mỗi đoạn khoảng 150 dòng; người rà ghi báo cáo theo từng mục; người chấm có tệp `--out` riêng.
  - Bản giao việc nằm trong scratchpad (`lecNN/brief-*.md`), nên khởi tạo lại không phụ thuộc vào ngữ cảnh đã mất.
- **Phát hiện tác tử bị ngắt:**
  - thông báo của tác tử báo lỗi hoặc bị hủy;
  - tác tử kết thúc mà không bàn giao;
  - tệp đầu ra không đổi quá 20 phút trong khi tác tử còn được tính là đang chạy;
  - tiến trình `claude -p` mất mà không có báo cáo, hoặc báo cáo thiếu bảng điểm.

  Điều phối viên rà các dấu hiệu này ở mỗi lần báo cáo 15 phút.
- **Khởi tạo lại:**
  1. Tác tử còn nhận được tin và thỏa điều kiện của mục "Reusing agents" ở `../CLAUDE.md` (xong việc chưa quá 5 phút, hoặc ngữ cảnh dưới khoảng 60 nghìn token): `SendMessage` cho chính nó, nêu tệp đã lưu cuối và phần còn lại.
  2. Ngoài trường hợp đó: tạo tác tử mới cùng vai, cùng mô hình và mức của vai, cùng bản giao việc, thêm dòng "tiếp tục từ <tệp>, phần đã xong: …, không làm lại phần đã xong".
  3. Tiến trình chấm bị ngắt: chạy lại đúng lệnh qua `run_review.sh`, cùng `--out`.
  4. Trước khi giao tiếp, đọc phần đã lưu dưới dạng diff, vì phần cuối có thể bị cắt dở.
- **Giới hạn khởi tạo lại:** một việc bị ngắt hai lần thì chia nhỏ: mỗi tác tử một mạch hoặc một mục `##`, một bản giao việc ngắn hơn. Lần thứ ba thì ghi vào `de-xuat-tac-gia-*.md` và chuyển sang việc khác của bài.
- **Ghi nhật ký:** mỗi lần ngắt và khởi tạo lại ghi một hàng trong `review-log.md` (vai, thời điểm, dấu hiệu, cách tiếp tục, tệp tiếp tục). Thời gian mất tính vào hộp của giai đoạn.
- **Dọn dẹp:** chỉ dừng các tiến trình do phiên này khởi chạy, theo mã tác vụ hay mã tiến trình. Không dừng tiến trình của phiên khác.

## 2. Chuẩn bị chung (G0, một lần trước bài đầu tiên; không tính vào 12 giờ)

1. `../tools/deck/codex_review.py`: thêm tùy chọn, mặc định tắt để học phần khác không đổi hành vi:
   - `--rules <tệp>`: tóm tắt luật cố định và điểm đã bác bỏ, chèn vào đề bài;
   - `--rubric <tệp>`: thang có mốc 7/8/9;
   - `--summary-criteria`: ba tiêu chí riêng của mạch "Tổng kết";
   - in dòng `PLATEAU` khi có `--prev` và mức tăng dưới ngưỡng của mục 4.
2. `../tools/courses/rl-plan/order_check.py`: kiểm trình tự NT-RL-14 trên deck (đạt hay không đạt cho mỗi mạch).
3. `../tools/courses/rl-plan/run_review.sh`: trình khởi chạy chấm có hàng đợi `MAXJ=2`, theo mẫu của đợt ds-foundation.
4. Hai tệp đầu vào cho người chấm: `../tools/courses/rl-plan/luat-co-dinh.md` (tóm tắt NT17, NT-RL-14/15, GC-RL-4, VP-RL-11) và `../tools/courses/rl-plan/thang-diem.md` (mốc 7/8/9 cho từng tiêu chí).
5. Viewer `2627-1/material-viewer.js` (cùng `material-viewer-course.css`): chép khối ```` ```python fold ```` và dấu `<!-- note-collapsed -->` từ viewer ds-foundation, rồi kiểm mọi ghi chú 01–12 ở màn rộng, màn hẹp và bản in.
6. `2627-1/lecture-course.css`: lớp cho trang listing hai cột và trang chạy tay hiện dần, rồi kiểm mọi deck.
7. `../tools/courses/rl-plan/count_note_words.py`: tách số đo phần chính, phần đọc thêm, phần mã (GC-RL-4).
8. Tạo tệp theo dõi `lectures/nhat-ky/dung-lai-rl-plan.md` (mục 8).

Commit phần trong repo (`docs:` cho viewer và CSS); phần dưới `tools/` không vào repo nào.

## 3. Lịch một bài (12 giờ)

| Giai đoạn | Hộp thời gian | Việc và vai | Chạy song song | Cổng | Commit |
|---|---|---|---|---|---|
| G1 Kế hoạch | 0:00–1:00 | (a) người lập kế hoạch viết lại `outline.md`: bài toán, thuật toán chính, cải tiến, bố cục mạch, ví dụ chung, kế hoạch cắt chữ về trần GC-RL-4, bảng số hiệu cũ → mới, bảng thuật ngữ VP-RL-11; (b) người phân tích nguồn: mục Sutton–Barto và giáo trình GC-RL-5, ứng dụng thực tế kèm nguồn, bài tập giáo trình ứng viên; (c) vai số liệu: script Python tính mọi con số của ví dụ chung | (a) và (b) song song; (c) chạy khi ví dụ chung đã chốt | điều phối viên gộp và tự chốt; vai độ chính xác tính lại số liệu độc lập, hai bên trùng | `outline.md` |
| G2 Ghi chú | 1:00–4:30 | (a) người viết ghi chú theo từng phần khoảng 150 dòng, `no-ai-slop` Edit; (b) người vẽ hình SVG của ghi chú; (c) người viết mã: hàm `python fold` trong scratchpad, `assert` khớp lượt chạy tay; rồi `note_checks.py`, năm vai rà trên một bản đóng băng, biên tập viên, kiểm lại phần đổi, kiểm trên viewer | (a), (b), (c) song song; năm vai rà song song | không còn lỗi `chặn bàn giao` hay `nghiêm trọng`; độ dài trong trần; viewer 0 lỗi | ghi chú, SVG |
| G3 Bài tập | 4:30–5:30 | người viết `exercises.md` (BT-RL-1–9); hai vai rà (độ chính xác, sinh viên); sửa | song song với G4 (khác tệp) | không còn lỗi `nghiêm trọng`; mỗi mục tiêu có bài | `exercises.md` |
| G4 Storyboard | 4:30–6:30 | người viết storyboard; cổng NT của Claude; chấm độc lập toàn bài rồi từng mạch; phân loại; người viết sửa | các mạch chấm song song (≤ 2) | luật dừng mục 4 | storyboard |
| G5 Deck | 6:30–11:00 | (a) người viết HTML theo mạch; (b) người vẽ SVG của deck; (c) kiểm máy (`deck_lint.py`, `footer_check.py`, `formula_overflow.py`, `order_check.py`, `mach1_lint.py --url` cho mạch 1 theo NT-RL-24, `area_check.py --course rl-plan <URL>` cho mật độ theo NT-RL-25, `khainiem_lint.py --url <URL>` cho trang khái niệm theo NT-RL-27 và NT-RL-26 (sau khi tác giả sửa xong Bài 01), kiểm trình duyệt); (d) vai độ chính xác; (e) chấm độc lập từng mạch; (f) biên tập viên, lượt sửa gọn; (g) lượt người đọc sau lượt sửa cuối của mạch (mục 4) | (a) song song với (b); (d) song song với (e); mạch k được chấm trong khi biên tập viên sửa mạch đã chấm trước | luật dừng mục 4 cho mỗi mạch | mỗi chu kỳ (hai vòng) |
| G6 Đóng bài | 11:00–12:00 | `index.html`; sửa chỗ dẫn chéo ở bài khác theo bảng số hiệu; dòng "Trùng trang chiếu" và liên kết `#/N/1` của `exercises.md`; kiểm cuối ở 1600×900, 390×844 và bản in của ghi chú; `de-xuat-tac-gia-<ngày>.md`; nhật ký | — | mọi kiểm cuối đạt | bàn giao |

Giờ dư của G1–G4 dồn sang G5. Nếu G2 vượt hộp, rút G4 về tối thiểu một vòng chấm toàn bài và một vòng cho mỗi mạch, vẫn giữ cổng NT.

## 4. Vòng chấm và luật dừng (thay luật dừng của NT-RL-16)

- **Một vòng** gồm bốn bước:
  1. chấm (`codex_review.py` với `--rules`, `--rubric`, `--prev`; mạch "Tổng kết" thêm `--summary-criteria`);
  2. điều phối viên phân loại mọi mục (`chấp nhận | yêu cầu sửa | bác bỏ`, kèm lý do; đối chiếu ghi chú, nguyên tắc và phép tính lại);
  3. lượt sửa gọn: khoảng ≤ 15 trang, mỗi trang gắn một tiêu chí bị chấm thấp, điểm đã bác bỏ nêu trong bản giao việc;
  4. kiểm lại độ chính xác trên trang đổi, rồi kiểm máy.
- **Đạt:** mọi tiêu chí bắt buộc ≥ 9 (miễn trừ của mạch mở đầu giữ). Phần đạt thì commit và push, không chấm thêm.
- **Số vòng:** tối đa hai vòng mỗi phần (storyboard toàn bài, mỗi mạch storyboard, mỗi mạch deck), theo `../CLAUDE.md` mục "Review rounds" (người dùng 2026-12-31; thay luật đứng điểm và "tối đa 8 vòng"). Lượt sửa sau vòng 1 chọn theo tiêu chí thấp nhất: thay chữ bằng hình (NT30), tách trang trong trần, viết lại trang mở mạch, đổi số hoặc dàn bảng của ví dụ chung, chuyển chi tiết sang ghi chú diễn giả hoặc Phụ lục, sửa ghi chú theo NT3 (tự quyết, ghi vào `de-xuat-tac-gia-*.md`). Lỗi toán, thuật toán, số liệu và phát hiện `chặn bàn giao`, `nghiêm trọng` vẫn sửa hết sau vòng 2.
- **Dừng mà chưa đạt:** sau vòng 2, chốt bản sau lượt sửa cuối, commit và push; ghi điểm còn thiếu và lý do vào `review-log.md`, các mục đã bác bỏ và mục cần tác giả vào `de-xuat-tac-gia-*.md`; báo tác giả. Không tự mở vòng ba.
- **Lượt người đọc** (tác giả 2027-01-02; NT17 và §3 của `NGUYEN-TAC-TRANG-CHIEU.md`, `../CLAUDE.md` mục "Reader pass"): sau lượt sửa cuối của mạch (đạt, hoặc sau vòng 2), trước commit, một tác tử riêng (Opus 5.5, effort `high`, `no-ai-slop` Edit) đọc từng trang như sinh viên đọc to và chỉ viết lại câu: câu đủ hoặc mục danh sách có động từ, đối tượng gọi đủ tên ("hành động nhanh", "trạng thái Nóng"), không chuỗi dấu chấm phẩy (`SEMI2`), xét từng cảnh báo `NOVERB`; giữ mọi con số, ký hiệu, điều kiện; mỗi trang một ý chính, ý phụ sang ghi chú diễn giả thay vì nén câu. Sau đó rà độ chính xác trên trang đổi và kiểm máy. Không tính là một vòng, không chấm lại.
- **Thứ tự ưu tiên** khi các mạch cùng chờ chấm: mạch điểm thấp nhất trước; mạch đã đạt không chấm lại, trừ khi lượt sửa của mạch khác đụng tới trang của nó.

## 5. Bản giao việc

Mỗi bản giao việc ghi: vai; đầu vào (đường dẫn); đầu ra (đường dẫn); phạm vi đọc và ghi; điều kiện xong; chế độ `no-ai-slop` (Edit cho người viết và biên tập viên, Detect cho người rà); các quy tắc phải kiểm theo số hiệu; danh sách điểm đã bác bỏ; "không commit, không `git stash`, `checkout`, `reset`". Bản giao việc lưu trong scratchpad của phiên (`lecNN/brief-*.md`) để tạo lại được.

| Vai | Đầu ra | Quy tắc phải kiểm |
|---|---|---|
| Người lập kế hoạch | `outline.md` | NT-RL-14 (bố cục mạch), GC-RL-20, GC-RL-4, VP-RL-11, TB1, TB2, TB25 |
| Người phân tích nguồn | báo cáo trong scratchpad | GC-RL-5, P8, NT-RL-14 bước 3, BT-RL-1 |
| Vai số liệu | `lecNN/so-lieu.py` và bảng số | TB14, TB15, TB29, GC23 |
| Người viết ghi chú | `lecture-note.md` | GC1–GC30, GC-RL-1–21, VP1–VP25, VP-RL-1–11 |
| Người vẽ hình | `img/lec-NN/*.svg` | NT25, NT30, TB10, NT-RL-15(f) |
| Người viết mã | `lecNN/code/*.py` (scratchpad), khối `python fold` do người viết ghi chú chèn | GC-RL-20 bước 7, GC29 |
| Năm vai rà ghi chú | báo cáo trong scratchpad | theo vai (`../CLAUDE.md` mục "Sub-agents") |
| Người viết bài tập | `exercises.md` | BT1–BT13, BT-RL-1–9 |
| Người viết storyboard | `storyboard.md` | NT-RL-14, NT-RL-15, NT-RL-24 (mạch 1), TB1–TB33, NT34 |
| Người viết HTML deck | `lecture-NN-<slug>.html` | NT1–NT34, NT-RL-7–16, NT-RL-20–24, TB1–TB33 |
| Vai độ chính xác | báo cáo | mọi số, công thức, listing, điều kiện hội tụ; nhận định "A tốt hơn B" phải tính lại |
| Biên tập viên | các tệp được giao | chỉ các mục đã được chấp nhận |

Mọi bản giao việc có viết chữ cho storyboard hay deck (người viết storyboard, người viết HTML, biên tập viên, lượt rút chữ, lượt người đọc) dẫn `planning/mau-trang-chieu-tac-gia.md` (các trang tác giả sửa tay, tác giả 2027-01-02) và nêu mục trang cùng loại với trang được giao; viết theo bản sau của mẫu.

## 6. Tự quyết của điều phối viên

- Trước khi giao, điều phối viên đọc lại mọi đầu ra:
  - phát hiện đối chiếu với tệp và dòng được dẫn;
  - phép tính và hằng số tính lại;
  - tệp đã ghi đọc dưới dạng diff;
  - chạy các kiểm của học phần.
- Câu và con số điều phối viên định đưa vào bản giao việc qua vai độ chính xác trước (NT-RL-15(e)).
- Quyết định cấu trúc trong trần (gộp, tách, thêm, bỏ trang; đổi thứ tự trong mạch; chuyển sang Phụ lục): tự quyết, ghi lý do.
- Ngoài trần, hoặc khi phải đổi một quy tắc: không làm; ghi vào `de-xuat-tac-gia-*.md`.
- Sửa ghi chú theo NT3 khi deck cần: biên tập viên sửa, vai độ chính xác kiểm, ghi bản trước và sau vào `de-xuat-tac-gia-*.md`. Tác giả xem sau.

## 7. Báo cáo 15 phút

Khi bắt đầu bài, tạo tác vụ định kỳ của phiên (`CronCreate`, mỗi 15 phút). Mỗi lần báo bằng tiếng Việt, gửi "thầy", khoảng 4–8 dòng:

- Bài NN, giai đoạn hiện tại, giờ đã dùng trên 12 giờ.
- Việc đã xong từ lần báo trước (commit, số chữ, số trang).
- Việc đang chạy (vai, mạch).
- Điểm mới nhất của mỗi phần đang chấm (thấp nhất – cao nhất, tiêu chí thấp nhất).
- Việc tiếp theo và rủi ro, nếu có.

Không hỏi trong báo cáo. Khi đóng bài thì xóa tác vụ định kỳ.

## 8. Theo dõi và bàn giao

- `lectures/nhat-ky/dung-lai-rl-plan.md`: một hàng mỗi bài (giờ bắt đầu, giai đoạn, commit, điểm cuối của mỗi phần, giờ dùng).
- `planning/lec-NN/review-log.md`: mỗi tác tử một hàng (vai, kiểu, mô hình, mức, đầu ra), lấy từ lời gọi công cụ, không từ lời tự khai của tác tử; mỗi vòng chấm một hàng; mỗi quyết định một hàng.
- Bàn giao khi đóng bài gồm:
  - tệp sản phẩm và URL;
  - nguồn chính;
  - hình vẽ mới;
  - các kiểm đã chạy;
  - điểm cuối của mỗi phần;
  - ngoại lệ;
  - commit và xác nhận push;
  - tệp `de-xuat-tac-gia-*.md`;
  - giới hạn còn lại.
- Cập nhật tệp nhớ của dự án khi đóng bài.
