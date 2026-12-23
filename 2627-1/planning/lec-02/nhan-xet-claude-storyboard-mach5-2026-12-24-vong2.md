# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 19 trang (L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11, L02-5-00, L02-04-00, L02-05-05, L02-04-01, L02-04-03, L02-04-07, L02-05-13, L02-05-17).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +1,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
- Trang "Mục tiêu" (một dòng mỗi mục tiêu, 3–5 dòng, NT-RL-13) và "Nội dung" (một dòng mỗi mạch) không chịu trần 4 mục danh sách.
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Bài 01–03 là bài khái niệm: thuật toán của bài đi vòng rút gọn có thêm một trang "Cài đặt" (điểm lưu ý, không mã); không đòi tính chất, cải tiến đầy đủ như Bài 04–13.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ (ở mạch Tổng kết, "Liên kết ví dụ–toán" không đòi dòng thay số; chấm theo việc mỗi ký hiệu trên trang có nghĩa); sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.
- Ngoại lệ (NT11): trang "Vấn đề trung tâm" ở mạch mở đầu chỉ có một hộp "Câu hỏi:"; câu trả lời có điều kiện của từng mạch nằm ở ghi chú diễn giả của trang đó và ở trang kết luận của "Tổng kết". Không trừ điểm vì trang này thiếu câu trả lời.
- Trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" được trần 50 âm tiết.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

**Thang có mốc** (dùng cho mọi tiêu chí; với mỗi điểm, ghi ở cột Mốc mốc đã dùng):

Thang điểm có mốc (áp cho mọi tiêu chí; ghi mốc đã dùng cạnh mỗi điểm, ví dụ "8 (mốc 8: còn chỗ phải đoán ở 3-07)"). Điểm lẻ 0,5 chỉ dùng giữa hai mốc liền nhau.

Mốc chung
- 6: thiếu một phần cần cho mục đích của mạch, hoặc có lỗi làm sinh viên hiểu sai.
- 7: ý chính đúng và đủ, nhưng sinh viên cần người giảng để nối các trang hoặc hiểu một bước.
- 8: sinh viên tự đọc hiểu được từ mặt trang; còn ít nhất một chỗ phải đoán (một bước nhảy, một ký hiệu chưa nhắc, một con số không có đường tính, một hình phải đọc kèm chữ ở chỗ khác).
- 9: sinh viên kể lại được mạch từ mặt trang, không còn chỗ phải đoán; các điểm còn góp ý chỉ là tinh chỉnh.
- 10: như 9 và không còn góp ý nào có ích.

Cụ thể hóa theo tiêu chí
- Ý đồ của mạch: 7 nêu được việc của mạch nhưng không thấy vì sao cần; 8 thấy vì sao cần nhưng lời kể lại cần dựa vào kiến thức ngoài trang; 9 kể lại được mục đích và lý do từ trang mở mạch và trạm dừng.
- Hiểu trực quan thuật toán: 7 kể được các bước nhưng không nói được vì sao thuật toán giải được bài toán; 8 nói được vì sao nhưng một bước then chốt chỉ có công thức; 9 nói được ý tưởng, các bước bằng lời và lý do mỗi bước, khớp listing và lượt chạy tay.
- Mạch dẫn dắt: 7 các trang đúng nhưng có chỗ chuyển đột ngột; 8 mỗi trang đẩy câu hỏi của mạch thêm một bước, còn một chỗ chuyển thiếu lý do; 9 không có trang thừa hay chỗ chuyển thiếu lý do.
- Trực quan hóa: 7 có hình nhưng hình chỉ minh họa; 8 hình mang ý chính nhưng còn trang cấu trúc hay quá trình viết bằng chữ; 9 mọi cấu trúc, quá trình, so sánh được vẽ, hình đọc được mà không cần chữ ở chỗ khác.
- Liên kết ví dụ–toán: 7 ví dụ đúng nhưng không nối với các số hạng của công thức; 8 nối được, còn một số hạng chưa có nghĩa trên trang; 9 kể lại được mỗi số hạng của công thức chính đo gì và làm gì với kết quả, kèm dòng thay số từ ví dụ.
- Cân bằng trực giác–chứng minh: 7 có kết quả nhưng thiếu lý do hoặc thiếu trực giác; 8 có cả hai, còn một kết quả chính thiếu ý tưởng chứng minh hay thiếu trực giác; 9 mỗi kết quả chính có trực giác trên ví dụ và ý tưởng chứng minh hoặc dòng chứng minh.
- Từ lý thuyết đến thuật toán: 7 thuật toán có nhưng không thấy tính chất nào sinh ra nó; 8 thấy, còn một bước của listing không gắn với tính chất; 9 mỗi bước của listing gắn với một tính chất hay một mục tiêu con đã nêu.
- Trả lời câu hỏi trung tâm (mạch Tổng kết): 7 có câu trả lời nhưng thiếu điều kiện; 8 có điều kiện, còn một câu chưa định tính hoặc lặp số của ví dụ; 9 trả lời định tính, đủ điều kiện, khớp câu hỏi ở mở đầu.
- Bảng phương pháp và giới hạn (mạch Tổng kết): 7 bảng thiếu cột hoặc thiếu một phương pháp; 8 đủ, còn một giới hạn không dẫn tới cải tiến kế tiếp; 9 mỗi hàng có quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn mở cải tiến kế tiếp.
- Câu hỏi tự kiểm tra (mạch Tổng kết): 7 chỉ hỏi nhắc lại; 8 có câu khái niệm, thiếu câu vận dụng sang tình huống mới; 9 có cả hai, mỗi câu kiểm một giả thiết hay một phân biệt.
```

---
# Nhận xét storyboard mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (bản sau chỉnh sửa)

Tôi đã đọc `storyboard-mach.md` (`L02-5-00` … `L02-5-11`), `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (mục 1.1 và mục 5). Mục Kể lại chỉ dùng "Mặt trang" và hình dự kiến.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Ở mạch 4, mỗi quỹ đạo có một lợi tức hữu hạn. `L02-5-01` cho thấy cùng một cách lái "nhanh ở Mát, chậm ở Nóng" cho lợi tức 4 nếu xe ở Mát mãi và 3 nếu xe sang Nóng rồi ở đó mãi. Một cách lái vì vậy có nhiều lợi tức, và muốn so hai cách lái thì cần gắn cho mỗi cách một con số. Mạch đi qua các bước sau:
- viết cách lái thành chính sách trên trạng thái (`L02-5-02`);
- từ chính sách và hàm động lực, lấy xác suất của từng nhánh quỹ đạo (`L02-5-03`);
- tính lợi tức trung bình theo từng bước rồi đặt tên là $v_\pi$ (`L02-5-04` … `L02-5-06`);
- ấn định hành động đầu để có $q_\pi$ (`L02-5-07` … `L02-5-09`);
- tách hai việc dự đoán và điều khiển (`L02-5-10`).

Chỗ không kể lại được:
- **Không rút ra được từ trang chiếu (`L02-5-01`).** Câu nối nói "Cần so hai cách lái", nhưng bảng cho thấy $\pi_1$ hơn "luôn chậm" ở **mọi** diễn biến (3 và 4 đều lớn hơn 2). Sinh viên kết luận ngay "$\pi_1$ tốt hơn" mà không cần trung bình, nên vì sao phải có *một* con số chưa thật sự hiện ra. Trang cũng không nói còn những diễn biến khác, với lợi tức nằm giữa 3 và 4. Thiếu câu này, sinh viên dễ nghĩ cách lái chỉ có hai kết quả và hiểu 3,5 ở `L02-5-04` là trung bình của 4 và 3. Thật ra hai số này trùng nhau chỉ vì $\pi_1$ đối xứng.
- **Không rút ra được từ trang chiếu (cả mạch).** Câu hỏi mở mạch ("so hai cách lái") không được đóng lại. $3{,}5$ và $2$ cùng nằm trên một dòng ở `L02-5-05`, nhưng không trang nào viết "$\pi_1$ hơn luôn chậm ở Mát".

### 2. Các cách tính (bài không có thuật toán)

**(a) Xác suất của một đoạn quỹ đạo (`L02-5-03`).**
- *Ý tưởng:* nhân xen kẽ xác suất tác tử chọn hành động với xác suất môi trường phản hồi.
- *Các bước:* ở Mát, $\pi_1$ chọn nhanh với xác suất 1. Môi trường đưa xe sang Nóng với xác suất ½ và thưởng 2. Ở Nóng, $\pi_1$ chọn chậm với xác suất 1. Môi trường đưa xe về Mát với xác suất ½ và thưởng 1. Tích bằng ¼, và cây có bốn lá, mỗi lá ¼.
- *Vì sao giải được vấn đề:* mỗi nhánh có xác suất, nên "nhiều lợi tức" trở thành một phân phối.
- *Khác mạch 4:* quỹ đạo giờ có trọng số xác suất.
- Câu "để làm gì" (lấy trung bình lợi tức theo các xác suất này) chỉ xuất hiện ở `L02-5-05`, sau ví dụ. Câu nối của `L02-5-03` chỉ nói chính sách và hàm động lực cho xác suất.
- Thừa số (1) "tác tử chọn" luôn bằng 1 trên cây và trên bảng $\pi_1$. Sinh viên chưa thấy lần nào $\pi(a\mid s)$ là một xác suất thật sự nhỏ hơn 1.

**(b) Tính $v_{\pi_1}$ theo từng bước (`L02-5-04`, `L02-5-06`).**
- *Ý tưởng:* thay vì liệt kê vô số quỹ đạo, tính phần thưởng trung bình ở mỗi bước, nhân với trọng số rồi cộng lại.
- *Các bước:*
  1. Ở bước đầu xe ở Mát nên thưởng 2.
  2. Từ Mát hay từ Nóng, bước sau xe ở Mát với xác suất ½. Ô "¼+¼" khớp với hai lá của cây, nên từ bước 1 trở đi xe ở Mát hay Nóng với xác suất bằng nhau.
  3. Thưởng trung bình mỗi bước sau là $\tfrac12\cdot2+\tfrac12\cdot1=1{,}5$.
  4. Nhân với trọng số $\gamma^k$ rồi cộng, được 3,5. Từ Nóng chỉ phần thưởng đầu khác, nên được 2,5.
- *Vì sao giải được vấn đề:* "Kỳ vọng của tổng là tổng các kỳ vọng".
- *Khác (a):* không cần xác suất của cả quỹ đạo, chỉ cần biết xe ở đâu tại mỗi bước.
- **Phải nhớ từ mạch 4, không có trên trang (`L02-5-04`):** tổng nào đang được lấy kỳ vọng. Công thức hiển thị nhảy từ $\mathbb E[G_0\mid S_0=\mathrm M]$ sang $\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ mà không viết $G_0=\sum_k\gamma^kR_{k+1}$. Câu nối "kỳ vọng của tổng…" nói về một tổng không có trên trang.
- **Không rút ra được từ trang chiếu (`L02-5-06`):** dòng "chính sách tổng quát: chưa tính tay được" không nói tính chất nào của $\pi_1$ làm phép tính dễ. Sinh viên còn thấy một chỗ có vẻ mâu thuẫn: $\pi_{\mathrm{ch}}$ cũng được tính tay ở `L02-5-05`.

**(c) Tính $q_{\pi_1}(\mathrm M,\mathrm{ch})$ (`L02-5-07`, `L02-5-08`).**
- *Ý tưởng:* ép hành động đầu là chậm, sau đó lái theo $\pi_1$, rồi tính theo bước như (b).
- *Các bước:* chậm cho thưởng 1 và giữ xe ở Mát. Bước sau $\pi_1$ chọn nhanh và cho thưởng 2. Từ bước 2, thưởng trung bình 1,5. Cộng có trọng số được 2,75, nhỏ hơn 3,5.
- *Vì sao giải được vấn đề:* $v_{\pi_1}(\mathrm M)$ chỉ đo nhánh "nhanh" mà $\pi_1$ chọn. Muốn so với nhánh "chậm" thì phải ấn định hành động đầu.
- *Khác (b):* hai dãy thưởng chỉ khác ở $k=0,1$, nên hiệu bằng $-0{,}75$.
- Kể lại được đầy đủ. Hai chỗ còn phải tự tính hoặc tự đoán:
  - tổng $\tfrac14+\tfrac18+\cdots=\tfrac12$ không ghi;
  - trên hình `L02-5-07`, hai nhánh chưa mang giá trị, nên hình chưa nói "nhánh nhanh là 3,5, nhánh chậm là bao nhiêu".

**(d) Dự đoán và điều khiển (`L02-5-10`).**
- Dự đoán là tính $v$, $q$ của một chính sách cho trước. Điều khiển là so để tìm chính sách tốt hơn. Phép so $3{,}5>2{,}75$ là một bước điều khiển.
- **Không rút ra được từ trang chiếu (`L02-5-10`):**
  - Thẻ trên hình so hai *hành động*, còn dòng chữ nói tìm *chính sách*. Trang không nói "giữ nhanh ở Mát" là chọn giữa hai chính sách.
  - "Tốt nhất" chưa có tiêu chí: lớn nhất theo giá trị, ở mọi trạng thái.

**Câu hỏi `L02-5-11`.**
- **Không rút ra được từ trang chiếu (`L02-5-11`):** phần thưởng $-10$ của cạnh Nóng–nhanh không xuất hiện trên trang nào của mạch 5. Cây chỉ vẽ các cạnh $\pi_1$ chọn. `racing-values.svg` vẽ cạnh này nét đứt nhưng không ghi số thưởng. Sinh viên phải nhớ đồ thị của mạch 1.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| $\pi(a\mid s)\ge0$, $\sum_a\pi(a\mid s)=1$ (`L02-5-02`) | Mỗi trạng thái có một phân phối trên các hành động; mỗi dòng của bảng $\pi_1$ cộng lại bằng 1. | Bảng chỉ có các số 0 và 1, nên "phân phối" chưa được minh họa. $\mathcal A(s)$ không được nhắc nghĩa. |
| $\Pr_\pi(\dots\mid S_0)=\pi\,p\,\pi\,p$ (`L02-5-03`) | (1) tác tử chọn, (2) môi trường phản hồi; nhánh tô cho $1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14$. | Thừa số (1) luôn bằng 1 trong ví dụ. |
| $\mathbb E[G_0\mid S_0=\mathrm M]=\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ (`L02-5-04`) | (1) trọng số chờ, (2) thưởng trung bình của bước $k$, lấy từ hàng $\Pr(S_k=\mathrm M)$; thay số ra 3,5. | Thiếu vế giữa $\mathbb E[\sum_k\gamma^kR_{k+1}]$, là chỗ dùng "kỳ vọng của tổng". |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L02-5-05`) | (1) lái theo $\pi$, (2) lợi tức, (3) điểm xuất phát; $\pi_1$ cho 3,5, luôn chậm cho 2. Hai chính sách cho hai số khác nhau, nên thấy rõ vai trò của (1). | Trang không nói vì sao định nghĩa viết $t$ trong khi mọi phép tính dùng bước 0. |
| $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (`L02-5-09`) | Như $v$, thêm (1) hành động đầu cố định; nhánh chậm 2,75, nhánh nhanh 3,5 bằng $v$. | Đủ. |
| $1+\tfrac12\cdot2+1{,}5(\tfrac14+\tfrac18+\cdots)=2{,}75$ (`L02-5-08`) | 1 là thưởng của bước chậm, $\tfrac12\cdot2$ là thưởng nhanh sau một bước chờ, phần còn lại là đuôi 1,5 mỗi bước. | Tổng của đuôi ($\tfrac12$) không ghi. |

**Ưu tiên sửa trước:**
1. `L02-5-01`: đặt vấn đề "một cách lái cần một con số", ghi rằng mọi diễn biến khác cho lợi tức giữa 3 và 4, rồi đóng câu hỏi này ở `L02-5-05` hoặc `L02-5-10`.
2. `L02-5-06`: nêu tính chất của $\pi_1$ làm phép tính dễ, thay cho câu giới hạn chung chung.
3. `L02-5-04`: viết vế $\mathbb E[\sum_k\gamma^kR_{k+1}]$ trong công thức hiển thị.
4. `L02-5-06` (hình): ghi "nhanh, −10" trên cạnh nét đứt để `L02-5-11` trả lời được từ mạch 5.
5. `L02-5-07`: ghi giá trị lên hai nhánh của hình.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| `L02-5-01`: cột "Diễn biến", đường tính 4 và 3 | Đã làm | Tốt: hai dòng giờ đọc ra hai trường hợp của cùng một cách lái. Dấu "″" trên trang chiếu nên thay bằng ô gộp (rowspan). Bảng mới lại làm lộ một vấn đề khác: $\pi_1$ hơn luôn chậm ở mọi diễn biến (xem Ý đồ). |
| `L02-5-02`: bảng $\pi_1(a\mid s)$ trước "Định nghĩa." | Đã làm | Tốt, đúng trình tự. Dòng chính sách ngẫu nhiên 0,7/0,3 chưa có, nên chưa có ví dụ $\pi<1$. $\mathcal A(s)$ vẫn chưa nhắc nghĩa. |
| `L02-5-03`: cây hai bước | Đã làm, đúng mô tả | Tốt nhất trong các thay đổi: tích $\pi p\pi p$, nhánh tô ¼ và bốn lá khớp nhau. Còn thiếu ngoặc gom hai lá kết thúc ở M, để nối sang ô "¼+¼". |
| "Trực quan." đứng trước định nghĩa | Đã làm một phần | Dòng này đã ở đầu `L02-5-05`. Vì ví dụ có số đã chuyển lên trước, trực giác "trung bình theo xác suất quỹ đạo" giờ lại đứng *sau* ví dụ `L02-5-04`. |
| `L02-5-04`: "từ cả hai trạng thái", "trọng số $\gamma^k$", ô ¼+¼, chuỗi có nhãn | Đã làm | Tốt. Bước then chốt giờ có lý do trên trang. Hình `racing-pi1.svg` không làm, nhưng cây thay được. |
| `L02-5-06`: giới hạn của cách tính | Đã làm một phần | Câu "chính sách tổng quát: chưa tính tay được" đúng khuôn của điều phối viên, nhưng không nêu điều kiện. Điều kiện đó là phần cần cho Cân bằng trực giác–chứng minh. |
| `L02-5-07`: hình hai nhánh, bỏ $\pi(s)$ | Đã làm, bỏ nhãn giá trị | $\pi(s)$ đã bỏ. Nhãn "$v_{\pi_1}$" trên nhánh nhanh đã đề xuất nhưng không có, nên hình chưa mang câu hỏi bằng số. |
| `L02-5-08`: hai hàng thẳng cột, đuôi viết rõ, Diễn giải −0,75 | Đã làm đầy đủ | Tốt. Còn hai câu nối gần trùng nhau ở đầu trang. |
| Mê cung | Bỏ (điều phối viên) | Hợp lý: $\pi_{\mathrm{ch}}$ ở `L02-5-05` thay được trường hợp một quỹ đạo. |
| `L02-5-10`: sơ đồ hai khối, thẻ 3,5 > 2,75 | Đã làm | Tốt. Còn khoảng cách giữa so hành động và tìm chính sách. |
| $t$ trong định nghĩa so với $S_0$ khi tính | Chưa làm | Còn là chỗ hổng ở `L02-5-05`. |

Tóm lại: 9 trên 11 đề xuất đã được thực hiện, phần lớn đúng tinh thần. Hai đề xuất còn thiếu (điều kiện của cách tính, nhãn giá trị trên hình hai nhánh) là chỗ hổng lớn nhất còn lại.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không listing, không chạy tay, không `data-thuat-toan`. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Thuộc mạch 1 (`L02-1-05` … `L02-1-08`). Mạch 5 dùng đúng ví dụ chung với $\gamma=\tfrac12$. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Gần đúng. Lệch nhẹ ở $v_\pi$: trực giác "lợi tức trung bình, mỗi quỹ đạo theo xác suất" nằm ở `L02-5-05`, sau ví dụ `L02-5-04`. Cây ở `L02-5-03` là trực giác của *xác suất*, chưa phải của *trung bình*. Với chính sách và $q_\pi$, trình tự đã đúng. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (`L02-5-11`). Phương án (A) 2,5 bắt đúng lỗi nhầm $q$ với $v$. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Thuộc mạch 6 (`L02-6-11`, `-12`). Mạch 5 không cần. |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. `L02-5-04`, `-06`, `-08` dùng phân phối của $S_k$ và tính tuyến tính. Bảng của `L02-5-08` so hai dãy chứ không dùng $1+\tfrac12 v$. `L02-5-11` cho −10 trực tiếp. |

---

## Góp ý theo trang

**`L02-5-01`: đặt vấn đề cho đúng điều bảng chứng minh.**
- Đổi câu nối thành "Mỗi cách lái cần một con số." (khoảng 7 âm tiết). Bảng chứng minh đúng điều này: một cách lái cho nhiều lợi tức. Phép so giữa hai cách lái để dành cho `L02-5-10`.
- Thêm dưới bảng: "Diễn biến khác: giữa 3 và 4." (khoảng 7). Ước số đếm 30 − 5 + 7 + 7 ≈ 39/40.
- Thay "″" bằng ô gộp hai dòng.
- Không khuyên thêm dòng "luôn nhanh" (lợi tức từ −3 tới gần 4, chồng lên khoảng của $\pi_1$). Dòng đó cho động cơ mạnh hơn, nhưng vượt trần và kéo theo số chưa tính trên deck.

**`L02-5-02`: cho thấy chính sách là một phân phối.**
- Thêm một hàng vào bảng: "$\pi$ ngẫu nhiên, Mát | 0,7 | 0,3". Hàng này lấy từ ghi chú; số trong ô không tính, chữ thêm khoảng 3. Hai hàng đầu đổi nhãn thành "$\pi_1$, Mát", "$\pi_1$, Nóng".
- Viết "phân phối trên các hành động hợp lệ $\mathcal A(s)$" (thêm khoảng 4). Ước tổng khoảng 34/40.

**`L02-5-03`: nói ngay xác suất dùng để làm gì.**
- Thay câu nối bằng "Lợi tức trung bình cần xác suất của từng quỹ đạo." (11, số đếm không đổi). Trực giác của $v_\pi$ khi đó đứng trước ví dụ, đúng trình tự.
- Trong `policy-tree.svg`, gom hai lá MM và NM bằng một ngoặc nhãn "$S_2$ = M: ¼ + ¼". Tô cùng màu với ô "¼+¼" ở `L02-5-04`.
- Tô cùng một màu các cạnh môi trường "½ về M" từ cả nút M lẫn nút N, để câu "từ Mát hay Nóng, bước sau ở Mát ½" của trang sau đọc được ngay trên hình.

**`L02-5-04`: hiện vế mà "kỳ vọng của tổng" tác động lên.**
- Tách công thức hiển thị thành hai dòng (trang vẫn ≤ 2 công thức hiển thị, số đếm không đổi):
  - dòng 1: $\mathbb E_{\pi_1}[G_0\mid S_0=\mathrm M]=\mathbb E\bigl[\sum_k\tB{\gamma^k}\tA{R_{k+1}}\bigr]=\sum_k\underbrace{\tB{\gamma^k}}_{(1)}\underbrace{\mathbb E[\tA{R_{k+1}}]}_{(2)}$
  - dòng 2: $=2+1{,}5\,(\tfrac12+\tfrac14+\cdots)=2+1{,}5\cdot1=3{,}5$
- Viết ô $k=1$ của hàng thưởng thành "$\tfrac12\cdot2+\tfrac12\cdot1=1{,}5$".

**`L02-5-05`: nối $t$ với bước 0 và đóng câu hỏi mở mạch.**
- Sửa chú giải (3) thành "xuất phát, mọi bước" (+1).
- Viết dòng cuối thành "$\tD{v_{\pi_1}}(\mathrm M)=3{,}5>2=\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm M)$, luôn chậm." Câu hỏi của `L02-5-01` được trả lời bằng chính định nghĩa. Số đếm khoảng 39/40.

**`L02-5-06`: nêu điều kiện, bỏ câu trùng ý.**
- Câu nối "Từ Nóng, chỉ thưởng đầu khác." và dòng "Diễn giải:" nói cùng một ý. Bỏ dòng "Diễn giải:" (−9).
- Thay dòng "Lưu ý:" bằng "**Lưu ý:** dễ tính nhờ thưởng trung bình không đổi từ bước 1; chính sách khác: chưa chắc." (khoảng 20). Câu này nêu đúng tính chất của $\pi_1$, không nhắc bài sau, và không mâu thuẫn với $\pi_{\mathrm{ch}}$ (thưởng của $\pi_{\mathrm{ch}}$ cũng không đổi). Ước 6 + 20 = 26/30.
- Trên `racing-values.svg`, ghi "nhanh, −10" bằng màu `term-a` trên cạnh nét đứt Nóng → Quá nhiệt (nhãn ≤ 5 âm tiết, không tính).

**`L02-5-07`: cho hình mang câu hỏi bằng số.**
- Ghi cuối nhánh nhanh "3,5" bằng màu `term-d`, kèm "$\pi_1$ chọn". Ghi cuối nhánh chậm "?".
- Câu nối hiện có 13 âm tiết, vượt quy ước ≤ 12 nếu đếm theo âm tiết. Rút thành "So chậm với nhanh ở Mát cần ấn định hành động đầu." (11).

**`L02-5-08`: gọn câu, đủ đường tính.**
- Gộp hai câu đầu thành một: "Chậm giữ xe ở Mát, rồi $\tC{\pi_1}$ chọn nhanh." (−8, còn khoảng 21). Trang còn 3 ký hiệu nội dòng.
- Ghi nhãn hàng là "thưởng trung bình, chậm trước" và "thưởng trung bình, nhanh trước". Bảng hiện không nói hai hàng này là $\mathbb E[R_{k+1}]$.
- Công thức hiển thị thêm bước giữa: $1+\tfrac12\cdot2+1{,}5(\tfrac14+\tfrac18+\cdots)=1+1+0{,}75=2{,}75<3{,}5$.

**`L02-5-09`: rời khỏi trần 40.**
- Đưa "**Trực quan.** Làm $a$ một lần, rồi theo chính sách." lên làm câu nối và bỏ câu nối hiện tại (−11). Ước khoảng 29/40.
- Thống nhất một từ cho cả mạch: "ấn định" (`L02-5-07`) hay "cố định" (chú giải).

**`L02-5-10`: nối so hành động với so chính sách.**
- Thêm vào khối "Điều khiển" của `predict-control-racing.svg` một thẻ "3,5 > 2: $\pi_1$ hơn luôn chậm" (so chính sách), đặt cạnh thẻ "3,5 > 2,75: giữ nhanh" (so hành động).
- Thêm nhãn trên mũi tên "giá trị lớn nhất, mọi trạng thái" (nhãn ≤ 5 âm tiết mỗi cụm). Số đếm không đổi (30/30). Tiêu chí của "tốt nhất" khi đó có trên hình, và vòng "so hai cách lái" của `L02-5-01` được đóng.

**`L02-5-11`:** giữ nguyên nội dung. Trang đang ở 40/40, nên không thêm chữ. Câu trả lời giờ rút ra được từ mạch 5 nhờ nhãn "−10" thêm ở `L02-5-06`.

---

## Điểm trừ (mã trang, tiêu chí)

1. **Ý đồ của mạch, `L02-5-01`.** Bảng cho $\pi_1$ hơn luôn chậm ở mọi diễn biến, nên chưa thấy vì sao cần *một* con số. Trang không nói còn các diễn biến khác giữa 3 và 4. Sửa: câu nối "Mỗi cách lái cần một con số." và dòng "Diễn biến khác: giữa 3 và 4."
2. **Mạch dẫn dắt, `L02-5-03` → `L02-5-05`.** Trực giác "trung bình theo xác suất quỹ đạo" đứng sau ví dụ có số `L02-5-04` (lệch trình tự NT-RL-14). Sửa: đưa ý này vào câu nối `L02-5-03`.
3. **Mạch dẫn dắt, `L02-5-01` ↔ `L02-5-05`/`L02-5-10`.** Câu hỏi mở mạch không được trả lời trên mặt trang, nên `L02-5-07` mở phép so mới khi phép so cũ chưa đóng. Sửa: dòng "$3{,}5>2$" ở `L02-5-05` và thẻ ở `L02-5-10`.
4. **Hiểu trực quan thuật toán và Cân bằng trực giác–chứng minh, `L02-5-06`.** Giới hạn được nêu mà không có điều kiện, nên sinh viên không nói được vì sao cách tính dùng được cho $\pi_1$. Sửa: "Lưu ý:" nêu thưởng trung bình không đổi từ bước 1.
5. **Liên kết ví dụ–toán, `L02-5-04`.** Thiếu vế $\mathbb E[\sum_k\gamma^kR_{k+1}]$, nên bước "kỳ vọng của tổng" không thấy được tổng nào. Sửa: tách công thức hiển thị thành hai dòng.
6. **Liên kết ví dụ–toán, `L02-5-05`.** Trang không nói vì sao định nghĩa dùng $t$ còn phép tính dùng bước 0. Sửa: chú giải (3) "xuất phát, mọi bước".
7. **Liên kết ví dụ–toán, `L02-5-02`, `L02-5-03`.** Thừa số "tác tử chọn" chỉ có giá trị 1 trong mọi ví dụ. Sửa: thêm hàng $\pi$ ngẫu nhiên 0,7/0,3.
8. **Liên kết ví dụ–toán, `L02-5-11`.** Phần thưởng −10 không có trên trang nào của mạch 5. Sửa: nhãn "nhanh, −10" trên `racing-values.svg`.
9. **Trực quan hóa, `L02-5-07`, `L02-5-03`.** Hình hai nhánh chưa mang giá trị. Tính chất "từ cả hai trạng thái, ½ về Mát" chỉ có bằng chữ. Sửa: nhãn "3,5" và "?" trên hai nhánh; tô màu các cạnh "½ về M" trên cây.
10. **Mạch dẫn dắt, `L02-5-08`, `L02-5-06`.** Mỗi trang có hai câu trùng ý: hai câu nối ở `L02-5-08`; câu nối và "Diễn giải:" ở `L02-5-06`. Lỗi nhẹ. Sửa: gộp như đã nêu.

---

## Câu hỏi cho tác giả

1. **Hình dịch cột ở `L02-5-08`.** Hàng "chậm trước" chính là "1, rồi hàng nhanh trước lùi một cột". Vẽ mũi tên dịch cột sẽ là trực giác rất mạnh, nhưng nó gần như nói ra $q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\,v_{\pi_1}(\mathrm M)$, tức ý của phương trình Bellman (Bài 03). Báo cáo không đề xuất hình này và không trừ điểm vì thiếu nó. Tác giả xác nhận có giữ ranh giới đó không.
2. **Câu "Lưu ý:" ở `L02-5-06`.** Khuôn của điều phối viên là "chính sách tổng quát: chưa tính tay được". Đề xuất ở trên thêm điều kiện mà không nêu bài sau. Tác giả xác nhận cách viết này nằm trong quyết định đã chốt.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mạch đi từ đâu tới đâu, nhưng ở `L02-5-01` bảng cho $\pi_1$ thắng ở mọi diễn biến nên "vì sao cần một con số" còn phải đoán, và câu hỏi mở mạch không được đóng trên trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách tính theo bước có ý tưởng, các bước bằng lời và lý do "½ từ cả hai trạng thái", nhưng điều kiện để cách tính dùng được (`L02-5-06`) và vế $\mathbb E[\sum\gamma^kR]$ (`L02-5-04`) không có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự chính sách và $q_\pi$ đã đúng; còn trực giác của $v_\pi$ đứng sau ví dụ và chỗ chuyển `L02-5-06` → `L02-5-07` khi phép so mở mạch chưa đóng. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây, hai nhánh và sơ đồ dự đoán–điều khiển mang ý chính; hình hai nhánh chưa mang số và tính chất "½ về Mát" còn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có nhãn và dòng thay số; còn $t$ so với bước 0, thừa số $\pi$ luôn bằng 1, và −10 của `L02-5-11` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả có trực giác trên xe đua và dòng lý do (tuyến tính, chênh 1, chênh −0,75); giới hạn của cách tính thiếu điều kiện. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi hàng của bảng tính gắn với một tính chất đã nêu (cây → ¼+¼, "½ từ cả hai" → hàng xác suất, $\gamma^k$ → trọng số), và điều khiển gắn với phép so 3,5 > 2,75; phần còn lại là tinh chỉnh. |
