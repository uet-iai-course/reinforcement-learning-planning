# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 24 trang (L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13, L02-6-00, L02-06-00, L02-02-05, L02-06-07, L02-5-05, L02-06-01, L02-06-05, L02-5-04, L02-5-06, L02-07-04, L02-07-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Thiết kế phần thưởng", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-6-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 6 "Thiết kế phần thưởng", Bài 02 (bản 3, sau chỉnh sửa)

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và bốn hình dự kiến: `coastrunners-loop-slide.svg`, `step-penalty-threshold-slide.svg`, `subgoal-loop.svg`, `shaping-telescoping.svg`. Mô tả hình được đọc theo bản đã áp lệnh sửa bản 3.

### 1. Ý đồ của mạch

Tác tử làm lớn nhất đúng đại lượng được thưởng. Ví dụ là thuyền CoastRunners: được thưởng theo điểm nên nó quay vòng ăn điểm và không về đích (L02-6-01). Vì vậy phần thưởng phải nói điều cần đạt. Nhưng thưởng chỉ khi thắng thì thưa và học chậm, nên người thiết kế muốn sửa, và cách sửa an toàn phải giữ thứ tự các chính sách (L02-6-02).

Mạch thử ba cách sửa:
- cộng hằng số: an toàn khi không có kết thúc, có thể đảo thứ tự khi có kết thúc;
- thưởng mục tiêu phụ: tạo vòng thưởng dương;
- định hình theo thế năng: luôn giữ thứ tự, kể cả khi thứ tự gốc sai.

Mạch khép lại bằng robot mê cung. Ở đó thưởng gốc sai ý, nên phải sửa chính đặc tả (L02-6-11, L02-6-13).

Phần ý đồ kể lại được trọn vẹn. Còn hai chỗ phải đoán:
- *L02-6-02:* "an toàn" là an toàn với điều gì, và "thứ tự" so bằng đại lượng nào. Hai ý này chỉ rõ khi tới bảng L02-6-10 và câu "Thưởng gốc sai thì sửa đặc tả" (L02-6-11).
- *L02-6-10:* "Thứ tự sai của thưởng gốc" là thứ tự nào. Trên xe đua không có thứ tự nào được gọi là sai.

### 2. Các phương pháp (bài không có thuật toán; bốn cách đặt hoặc sửa phần thưởng)

**a) Cộng hằng số $b$, chi phí mỗi bước $c$ (L02-6-03 … L02-6-05)**
- *Ý tưởng:* cộng cùng một số vào phần thưởng của mọi bước.
- *Cách làm:*
  - Lợi tức tăng thêm $b$ nhân "tổng trọng số các bước".
  - Lượt không dừng thì tổng này là $1/(1-\gamma)$, bằng 2 ở xe đua. Khi đó mọi giá trị dịch cùng một lượng, nên thứ tự giữ nguyên.
  - Lượt dừng được thì chỉ cộng tới lúc dừng. Ở Nóng, lái chậm trả chi phí mãi, lái nhanh trả một lần.
  - Hình cho thấy hai đường giá trị cắt nhau ở $c=12{,}5$. Bên phải điểm cắt, lái nhanh có giá trị lớn hơn.
- **Không rút ra được từ trang chiếu (L02-6-03):** cộng hằng số nhằm đạt điều gì. Trang chỉ ghi "Sửa đơn giản nhất". Không câu nào nối với "thưa, học chậm" của L02-6-02. Mục đích quen thuộc, phạt mỗi bước để tác tử tới đích nhanh, phải đợi tới L02-6-13 mới hiện ra.

**b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tới gần mục tiêu phụ, không trừ khi ra xa.
- *Cách làm:* trên hình, nửa vòng hướng về đích được "+", nửa vòng ra xa được "0". Mỗi vòng được +1, nên tác tử đạp vòng thay vì về đích, giống CoastRunners.
- *Khác cách a:* lượng thêm phụ thuộc hướng đi, không đều ở mọi bước. Kể lại được đầy đủ.
- *Chỗ phải đoán:* hình ghi "cờ đích", câu ghi "mục tiêu phụ". Sinh viên phải tự hiểu rằng mục tiêu phụ ở đây là "tới gần đích".

**c) Định hình theo thế năng (L02-6-07 … L02-6-10)**
- *Ý tưởng:* phần thưởng thêm là hiệu thế năng, gồm thế năng sau đã chiết khấu trừ thế năng trước.
- *Cách làm:*
  - Lên thế năng thì được cộng, xuống thì bị trừ.
  - Trên quỹ đạo luôn chậm từ Mát, các số hạng kề nhau khử nhau, tổng tiến về $-\Phi(\mathrm M)=-1$, và lợi tức 2 thành 1 (L02-6-08).
  - Mọi quỹ đạo đều co lại như vậy, nên giá trị mới bằng giá trị cũ trừ $\Phi(s)$. Lượng trừ chung cho mọi chính sách, nên thứ tự giữ nguyên (L02-6-09). Bảng L02-6-10 kiểm lại điều này.
- *Khác cách b:* đi ra xa bị trừ lại, nên đi vòng không được lời.
- **Không rút ra được từ trang chiếu (L02-6-07, L02-6-09):** vì sao định nghĩa đòi $\Phi=0$ khi kết thúc.
  - Ví dụ duy nhất (L02-6-08) là quỹ đạo không bao giờ kết thúc và không đổi trạng thái. Trên quỹ đạo đó, tổng co lại nhờ $\gamma^n\to0$, nên điều kiện "0 khi kết thúc" không đóng vai trò nào.
  - Câu nối "Mọi quỹ đạo đều co lại" (L02-6-09) suy rộng từ một quỹ đạo hằng, trong khi trên quỹ đạo hằng, sự khử nhau trông giống một cấp số nhân.
- *Chỗ phải đoán:*
  - Nên chọn $\Phi$ thế nào. Chỉ L02-6-08 gợi ý: "Thế năng cao ở Mát: về Mát được cộng."
  - $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$: ở yên thế năng mà vẫn bị trừ. Dòng "Trực quan." chỉ nói lên thì cộng, xuống thì trừ.

**d) Sửa đặc tả ở robot mê cung (L02-6-12, L02-6-13)**
- Có hai cách:
  - thay phần thưởng bằng $-1$ mỗi bước, khi đó $G_0=-k$;
  - giữ $+1$ và dùng $\gamma<1$, khi đó $G_0=\gamma^{k-1}$.
- "Thoát sớm trả ít" gọi lại câu "Dừng sớm, cộng ít lần" của L02-6-05.
- **Không rút ra được từ trang chiếu (L02-6-13):** cùng một cơ chế, chi phí mỗi bước kéo về kết thúc sớm, có hại ở xe đua nhưng đúng ý ở mê cung. Trang không đặt hai trường hợp cạnh nhau. Sinh viên dễ kết luận rằng chi phí mỗi bước "lúc xấu, lúc tốt" mà không thấy lý do: điều quyết định là kết thúc có nghĩa gì trong mỗi bài.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từ mặt trang | Chỗ hổng |
|---|---|---|
| $G'=G+b\sum\gamma^k=G+\frac b{1-\gamma}$ (L02-6-03) | Mỗi phần thưởng thêm $b$. (1) là tổng trọng số các bước, bằng 2. Luôn chậm với $b=-1$: lợi tức từ 2 thành $2-2=0$. | Không còn chỗ hổng về ký hiệu. Thiếu mục đích của $b$ (xem 2a). |
| $q'_{\pi_1}(\mathrm N,\cdot)$ (L02-6-04) | 2,5 là giá trị cũ. Chậm thì không dừng và trả $c$ với trọng số 2. Nhanh thì nhận $-10$, trả $c$ một lần rồi dừng. Hai đường cắt nhau ở 12,5. | Không còn. |
| $v'_\pi=v_\pi+b\cdot(1)$ (L02-6-05) | (1) là kỳ vọng tổng trọng số tới lúc dừng: 2 khi chậm ở Nóng, 1 khi nhanh. Thứ tự đổi khi $c>12{,}5$. | $T$ không được nhắc lại, nhưng "đến lúc dừng" đủ để đoán. Mệnh đề viết cho $v$, còn "Ý nghĩa:" áp vào hai hành động. Đây chỉ là tinh chỉnh. |
| $F=\gamma\Phi(s')-\Phi(s)$ (L02-6-07, thay số ở L02-6-08) | (1) là thế năng sau đã chiết khấu, (2) là thế năng trước. $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$. Hình ghi $F$ trên năm cạnh. | Điều kiện "0 khi kết thúc" không có vai trò trên trang nào. $\Phi$ nên đo gì chỉ đoán được qua ví dụ. |
| $v'_\pi=v_\pi-\Phi(s)$, $q'_\pi=q_\pi-\Phi(s)$ (L02-6-09, L02-6-10) | (1) chung cho mọi chính sách. Bảng: $3{,}5\to2{,}5$, $2\to1$ ở Mát, Nóng không đổi. Số 1 khớp L02-6-08. | Phần $q'$ chưa có "Ý nghĩa:" riêng: thứ tự các hành động cũng giữ. Đây là tinh chỉnh. |
| $G_0=-k$, $G_0=\gamma^{k-1}$ (L02-6-13) | Đường càng dài thì lợi tức càng nhỏ. | Chưa nối tên "chi phí mỗi bước" và chưa đặt cạnh xe đua (xem 2d). |

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| L02-6-07: "$\Phi$ cao gần đích", rút chú giải | Làm một phần | Chú giải đã rút. "Trực quan." đổi thành "Lên thế năng thì cộng, xuống thì trừ". Câu này đúng chiều nhưng vẫn không nói nên chọn $\Phi$ thế nào, và không giải thích được $-\tfrac12$ khi ở yên. |
| L02-6-05: điều kiện cho "thứ tự đổi" | Đã làm, tốt | "Ý nghĩa:" có cả số 2, số 1 và điều kiện $c>12{,}5$. Trang đúng trần 40. |
| L02-6-13: nối về mệnh đề trên mặt trang | Làm phần lớn | "Thoát sớm trả ít" gọi lại câu nối của L02-6-05. Chưa gọi tên "chi phí mỗi bước", chưa nêu sự đối lập với xe đua. |
| L02-6-10, L02-6-11: lý do "định hình không sửa thưởng gốc sai" | Đã làm | Mâu thuẫn bề ngoài với L02-6-02 đã gỡ. Câu ở L02-6-10 còn trừu tượng vì trên xe đua không có thứ tự sai nào. |
| L02-6-02: "Sửa cho học nhanh phải giữ thứ tự…" | Chưa làm | Vẫn là "Cách sửa an toàn…". Phạm vi của luật chưa rõ. |
| L02-6-03: gỡ hai số 2 | Đã làm, tốt | "(1) bằng 2, lợi tức 2 thành $2-2=0$" đọc rõ. |
| L02-6-08: dòng "Luôn chậm: 2 thành $2-1=1$" | Đã làm, tốt | Khớp ô $\pi_{\mathrm{ch}}$ của L02-6-10. Thêm đồ thị $F$ trên năm cạnh là một cải tiến tốt, vì sinh viên đọc được số cho câu hỏi L02-6-11. |
| L02-6-06: "Nhận xét." đủ cơ chế, nhãn "như CoastRunners", "mỗi vòng: +1" | Đã làm | Tốt. Lệnh sửa hình được ghi chồng lên mô tả cũ (xem Ghi chú sổ sách). |
| Văn phong: "quá nhiệt lợi hơn", "lợi tức lớn hơn", bỏ "vẫn" | Đã làm | "Nhanh lớn hơn" chỉ nằm trong lệnh sửa, chưa vào mô tả hình. |
| Hình "dịch cùng lượng" ở L02-6-10 | Chưa làm | L02-6-10 vẫn chỉ có bảng, dù trang có chỗ (27 âm tiết, trần trang có hình là 30). |
| Sổ sách `storyboard-chung.md` (liên kết `#/6/13`, `#/6/14`; tổng 71 trang) | Đã sửa | Khớp. |

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Mạch không có listing, chạy tay hay trang "Cài đặt". |
| Mở đầu có bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt theo bảng ánh xạ của `storyboard-chung.md` (L02-1-05 … L02-1-08); bản này không gửi kèm storyboard mạch 1. L02-6-01 có thêm một ứng dụng có nguồn ngay trên hình. |
| Chu trình vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Định hình theo thế năng:** đạt (6-06 → 6-07 → 6-08 → 6-09 → 6-10 → 6-11). **Cộng hằng số:** đạt tới phát biểu (6-01/02 → 6-03 → 6-04 → 6-05). Vận dụng nằm ở bài tổng hợp, cách bảy trang. Kiểm tra được ghi là 6-11, nhưng câu hỏi 6-11 không kiểm cộng hằng số. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-12, L02-6-13). |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. L02-6-04 dịch giá trị theo chuỗi hình học và đi một bước tới trạng thái kết thúc. L02-6-08 cộng trực tiếp. L02-6-10 dùng mệnh đề. |

**Điểm trừ "Mạch dẫn dắt":**
1. *Cộng hằng số, bước vận dụng và kiểm tra (L02-6-13; bảng chu trình của `storyboard-chung.md`):* bước vận dụng nằm ở bài tổng hợp nhưng chỉ nối bằng một tiếng vọng ("thoát sớm trả ít"). Bảng chu trình ghi bước kiểm tra là 6-11, trong khi 6-11 hỏi về thưởng không có dạng hiệu.
   - Sửa: dùng câu (c) ở L02-6-13 như đề xuất dưới đây.
   - Sửa ô "Kiểm tra" của dòng "6 (cộng hằng số)" thành `L02-6-12` (c).
2. *L02-6-02 → L02-6-03:* chỗ chuyển thiếu lý do. Trang trước nêu "thưa, học chậm", trang sau mở bằng "Sửa đơn giản nhất: cộng hằng số", không nói cộng hằng số chữa cái thưa thế nào.
3. *L02-6-08 → L02-6-09:* bước nhảy "Mọi quỹ đạo đều co lại" được rút từ một quỹ đạo hằng không kết thúc.

---

## Góp ý theo trang (ưu tiên trước)

### Ưu tiên 1: lấp các chỗ "không rút ra được"

**L02-6-08: thêm một hàng quỹ đạo kết thúc vào hình tổng co lại** (không đổi số đếm, nhãn ≤ 5 âm tiết)
- Giữ hàng 1 (luôn chậm từ Mát, năm ô, tổng tích lũy tiến về $-1$). Hàng này cho thấy vai trò của $\gamma$: phần đuôi tắt dần.
- Thêm hàng 2: quỹ đạo mẫu của mạch 2, $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$. Đây là một lần dùng lại ví dụ chung, chỉ ghi kết quả. Bốn ô theo $k=0..3$, ghi $\gamma^kF$ dạng hiệu:
  - $k=0$: $0-1$;
  - $k=1$: $\tfrac14-0$;
  - $k=2$: $0-\tfrac14$;
  - $k=3$: $0-0$.
- Cặp $\tfrac14$ và $-\tfrac14$ gạch chéo, nối bằng cung "khử nhau". Ô cuối ghi nhãn "$\Phi(\mathrm Q)=0$". Tổng bằng đúng $-1$ mà không cần qua giới hạn.
- Cả hai hàng dừng ở cùng vạch "$-\Phi(\mathrm M)$", kèm nhãn "cùng từ Mát: cùng −1".
- Số của hàng 2 đọc thẳng từ đồ thị $F$ năm cạnh đã có trong hình.
- Để đủ chỗ, thay thanh tổng tích lũy bằng các số tích lũy nhỏ dưới mỗi ô.
- Kết quả: điều kiện "0 khi kết thúc" (L02-6-07) có vai trò thấy được, và câu nối L02-6-09 "Mọi quỹ đạo đều co lại" có hai quỹ đạo khác nhau làm chỗ dựa.

**L02-6-03: nối với "thưa"**
- Câu nối "Sửa đơn giản nhất: cộng hằng số." (7) đổi thành "Thưởng thưa: cộng cùng hằng số vào mọi bước." (9).
- Tổng 38 + 2 = 40/40.

**L02-6-13: gọi đúng cơ chế và đặt cạnh xe đua**
- "(b) Chọn đều chắc thoát, đạt tối đa 1." (bỏ "đã", −1)
- "(c) Thay bằng −1 mỗi bước, như xe đua: dừng sớm trả ít, $G_0=-k$." (+3). "Dừng sớm" lặp đúng câu nối của L02-6-05.
- "Hoặc $\gamma<1$: $G_0=\gamma^{k-1}$." (thay "Giữ +1,", −1)
- "Thưởng nói thoát, không nói thoát nhanh." (bỏ "Phần", −1)
- Tổng giữ 40/40, 4 ký hiệu nội dòng. Ghi chú diễn giả giảng lại: ở xe đua dừng sớm là quá nhiệt, ở mê cung dừng sớm là thoát.

### Ưu tiên 2: tinh chỉnh

**L02-6-07**
- "**Trực quan.** $\Phi$ cao ở nơi muốn tới: lên thì cộng, xuống thì trừ." (13 âm tiết + 1, hiện là 10)
- Tổng 36 + 2 = 38/40, 2 ký hiệu nội dòng.
- Trang tự nói nên chọn $\Phi$ thế nào. L02-6-08 lúc đó thành ví dụ của nguyên tắc, không còn là chỗ duy nhất để đoán.

**L02-6-08**
- Trên đồ thị $F$ thu nhỏ, nhãn cạnh M→M đổi thành "−½: chiết khấu" (≤ 5).
- Nhãn này giải thích vì sao ở yên vẫn bị trừ, điều mà dòng "Trực quan." không nói.

**L02-6-10**
- Thay fragment "Thứ tự sai của thưởng gốc cũng giữ nguyên." (9) bằng "Định hình CoastRunners: vòng ăn điểm vẫn giá trị lớn nhất." (11).
- Câu mới cho "thứ tự sai" một ví dụ cụ thể đã có trên mạch (L02-6-01) và dẫn thẳng sang "sửa đặc tả" ở L02-6-11.

**L02-6-02**
- "Sửa cho học nhanh: giữ thứ tự các chính sách." (10, thay câu cùng độ dài; giữ 40/40).
- Câu mới nêu phạm vi của luật, nên ba trang 6-10, 6-11, 6-13 không còn có vẻ trái với nó.

**L02-6-06**
- Thêm nhãn hình "mục tiêu phụ: gần đích" (5) cạnh nửa vòng "+".

**L02-6-09 (tùy chọn)**
- "**Ý nghĩa:** thứ tự các chính sách, các hành động giữ nguyên." (+3)
- Bù bằng câu nối "Mọi quỹ đạo co lại." (−1) và một chữ ở chú giải "(1) chung mọi chính sách" (−1).
- Tổng ≤ 40. Phần $q'$ của mệnh đề khi đó có ý nghĩa riêng.

### Đề xuất hình

**L02-6-10, "dịch cùng lượng".** Thay bảng bằng hình. Trang còn 25 âm tiết, cộng 11 của câu CoastRunners là 27/30.
- Hai cột trạng thái, Mát và Nóng; trục dọc là giá trị.
- $\pi_1$ là chấm đặc, $\pi_{\mathrm{ch}}$ là chấm rỗng, cùng màu `term-d`, có nhãn chữ.
- Ở Mát có hai mũi tên xuống cùng dài: 3,5 → 2,5 và 2 → 1, nhãn "$-\Phi(\mathrm M)$". Khoảng cách giữa hai chấm ghi "1,5" trước và sau khi dịch.
- Ở Nóng không có mũi tên, nhãn "$\Phi(\mathrm N)=0$".
- Hai mũi tên song song là hình đối lập với hai đường cắt nhau ở L02-6-04. Sinh viên thấy bằng mắt vì sao một cách sửa giữ thứ tự còn cách kia thì không.

---

## Ghi chú sổ sách (không tính điểm)

- **Mô tả hình còn hai lớp mâu thuẫn.** Lệnh sửa bản 3 được nối vào cuối mô tả cũ, nên người vẽ hình đọc thấy hai chỉ dẫn trái nhau:
  - L02-6-04: "quá nhiệt lợi hơn" ở mô tả cũ, "nhanh lớn hơn" ở lệnh sửa.
  - L02-6-06: nửa vòng "+" tô "xanh két" ở mô tả cũ, `term-a` ở lệnh sửa.
  - L02-6-08: đồ thị thu nhỏ chỉ có trong lệnh sửa.

  Cần viết lại mỗi mô tả hình thành một bản duy nhất.
- **Bảng chu trình khái niệm trong `storyboard-chung.md`:** ô "Kiểm tra" của dòng "6 (cộng hằng số)" ghi `L02-6-11`. Nên ghi `L02-6-12` (c), như ở điểm trừ 1.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất giữ nguyên số trang và nằm trong trần âm tiết, trần ký hiệu nội dòng đã đếm ở trên.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L02-6-01, L02-6-02, nhưng phạm vi của "cách sửa an toàn" (L02-6-02) phải đoán, và mục Kể lại còn ba chỗ không rút ra được. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bốn cách đặt phần thưởng đều kể được bằng lời nhờ hình, nhưng mục đích của cộng hằng số (L02-6-03) và vai trò của $\Phi=0$ khi kết thúc (L02-6-07, L02-6-09) không có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: chu trình định hình đủ và đúng thứ tự; cộng hằng số còn chỗ chuyển thiếu lý do ở 6-02 → 6-03, bước vận dụng ở 6-13 chỉ nối bằng tiếng vọng, và 6-08 → 6-09 suy rộng từ một quỹ đạo hằng. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bốn hình mang ý chính (ngưỡng, vòng thưởng dương, tổng co lại, $F$ trên cạnh), còn phép so sánh "dịch cùng lượng" ở L02-6-10 chỉ là bảng, và mô tả hình có chỉ dẫn mâu thuẫn. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số trên xe đua, còn điều kiện "$\Phi=0$ khi kết thúc" của $F$ không có nghĩa trên trang nào. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cả hai mệnh đề có ví dụ có số đi trước, dòng chứng minh và "Ý nghĩa:" có số; hình tổng co lại vẽ đúng bước then chốt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi mệnh đề dẫn tới một quyết định thiết kế (chi phí nguy hiểm khi lượt dừng được, thế năng an toàn), riêng cách sửa "−1 mỗi bước" ở L02-6-13 chưa được gọi là chi phí mỗi bước và chưa đặt cạnh xe đua. |
