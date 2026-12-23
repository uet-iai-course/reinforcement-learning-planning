# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 24 trang (L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13, L02-6-00, L02-06-00, L02-02-05, L02-06-07, L02-5-05, L02-06-01, L02-06-05, L02-5-04, L02-5-06, L02-07-04, L02-07-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +1,07).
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
# Nhận xét storyboard mạch 6 "Thiết kế phần thưởng", Bài 02 (bản sau chỉnh sửa)

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và bốn hình dự kiến: `coastrunners-loop.svg`, `step-penalty-threshold.svg`, `subgoal-loop.svg`, `shaping-telescoping.svg`.

### 1. Ý đồ của mạch

Tác tử làm lớn nhất đúng đại lượng được thưởng. Thuyền CoastRunners được thưởng theo điểm nên quay vòng ăn điểm, không về đích (L02-6-01). Vì vậy phần thưởng phải đặc tả điều cần đạt. Phần thưởng đúng ý lại thường thưa và làm học chậm, nên người thiết kế muốn sửa. Sửa thì phải giữ thứ tự các chính sách (L02-6-02).

Mạch đi qua ba cách sửa:
- cộng hằng số: an toàn khi không có trạng thái kết thúc, nhưng ở xe đua có thể đảo thứ tự;
- thưởng mục tiêu phụ: tạo vòng thưởng dương;
- định hình theo thế năng: luôn giữ thứ tự.

Mạch khép lại bằng bài robot mê cung. Ở bài này phần thưởng gốc sai ý, nên phải sửa chính đặc tả.

**Không rút ra được từ trang chiếu:**
- *L02-6-02:* "thứ tự các chính sách" đo bằng gì. Trang không nói là so giá trị ở từng trạng thái. Sinh viên phải nhớ lại mạch 5 và chỉ thấy rõ khi tới bảng L02-6-10.
- *L02-6-02 và L02-6-13:* trang L02-6-02 đặt luật "sửa phải giữ thứ tự", nhưng cả hai cách sửa ở L02-6-13 đều cố ý đổi thứ tự. Câu "Định hình không sửa thưởng gốc sai" (L02-6-11) gợi ra hai loại sửa: sửa cho học nhanh và sửa đặc tả sai. Nhưng câu này không có lý do, nên sinh viên dễ thấy hai trang mâu thuẫn nhau.

### 2. Các phương pháp

Bài không có thuật toán. Dưới đây là bốn cách đặt hoặc sửa phần thưởng.

**a) Cộng hằng số $b$, chi phí mỗi bước $c$ (L02-6-03 … L02-6-05)**
- *Ý tưởng:* cộng cùng một số vào mọi phần thưởng.
- *Cách làm:*
  - Mỗi phần thưởng thêm $b$. Lợi tức thêm $b$ nhân "tổng trọng số các bước" (nhãn (1)).
  - Lượt không bao giờ dừng thì tổng trọng số là $1/(1-\gamma)$. Nếu không có trạng thái kết thúc, mọi giá trị dịch cùng một lượng và thứ tự giữ.
  - Lượt dừng được thì chỉ cộng tới lúc dừng ("dừng sớm thì cộng ít lần"). Ở Nóng, lái chậm trả chi phí mãi (trọng số 2), lái nhanh trả một lần (trọng số 1).
  - Hình ở L02-6-04 cho thấy hai đường giá trị cắt nhau ở $c=12{,}5$. Bên phải điểm cắt, cố ý quá nhiệt có giá trị lớn hơn.
- *Vì sao (không) giải được vấn đề:* kể lại được đầy đủ từ hình và nhãn.
- *Chỗ dễ hiểu sai (L02-6-05):* "Ý nghĩa: … thứ tự đổi" viết như thể thứ tự luôn đổi. Trang trước cho thấy thứ tự chỉ đổi khi $c>12{,}5$.

**b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tới gần mục tiêu phụ.
- *Cách làm:* hình vẽ nửa vòng hướng về đích được "+", nửa vòng ra xa được "0". Đi vòng thì vòng nào cũng được thưởng, nên tác tử đi vòng thay vì về đích.
- *Khác cách a:* lượng thêm phụ thuộc hướng đi, không đều ở mọi bước.
- *Tinh chỉnh:* câu "Nhận xét." không nói "thưởng khi tới gần". Ý này chỉ có trên hình. Câu viết "vòng lặp", trong khi tiêu đề dùng thuật ngữ "vòng thưởng dương".

**c) Định hình theo thế năng (L02-6-07 … L02-6-10)**
- *Ý tưởng:* phần thưởng thêm là hiệu thế năng, gồm thế năng sau đã chiết khấu trừ thế năng trước.
- *Cách làm:*
  - Gán thế năng cho mỗi trạng thái, bằng 0 khi kết thúc.
  - Mỗi chuyển cộng $F$.
  - Trên quỹ đạo luôn chậm từ Mát, các số hạng $\gamma^kF$ khử nhau từng cặp kề nhau, và tổng tiến về $-\Phi(\mathrm M)=-1$ (hình L02-6-08).
  - Mọi quỹ đạo đều co lại như vậy, nên giá trị mới bằng giá trị cũ trừ $\Phi(s)$. Lượng trừ chung cho mọi chính sách, nên thứ tự giữ (L02-6-09). Bảng L02-6-10 kiểm lại cho $\pi_1$ và $\pi_{\mathrm{ch}}$.
- *Khác cách b:* tới gần được cộng, ra xa bị trừ lại.
- *Khác cách a:* lượng trừ chỉ phụ thuộc trạng thái xuất phát, không phụ thuộc lúc kết thúc.
- **Không rút ra được từ trang chiếu (L02-6-07):** nên chọn $\Phi$ thế nào. "Trực quan. Cộng khi tới gần, trừ lại khi ra xa" chỉ đúng khi $\Phi$ lớn ở gần mục tiêu, nhưng trang không nói điều này. Sinh viên chỉ đoán ra được ở L02-6-08 ("Thế năng thưởng việc giữ xe mát").

**d) Hai cách sửa ở robot mê cung (L02-6-12, L02-6-13)**
- Thay phần thưởng bằng $-1$ mỗi bước ($G_0=-k$), hoặc giữ $+1$ và dùng $\gamma<1$ ($G_0=\gamma^{k-1}$). Cả hai làm đường ngắn có lợi tức lớn hơn.
- Đã rõ là "thay", không phải "cộng thêm".
- **Không rút ra được từ trang chiếu (L02-6-13):** cách thứ nhất dùng đúng cơ chế "dừng sớm thì cộng ít lần" của L02-6-05. Cơ chế này có hại ở xe đua nhưng có ích ở mê cung. Storyboard đặt mối nối này ở ghi chú diễn giả, tức ghi chú chứa một ý mà mặt trang thiếu.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từ mặt trang | Chỗ hổng |
|---|---|---|
| $G'=G+b\sum\gamma^k=G+\frac{b}{1-\gamma}$ (L02-6-03) | Phần thưởng mới bằng phần thưởng cũ cộng $b$. (1) là tổng trọng số các bước. Luôn chậm với $b=-1$ cho $2-1\cdot2=0$. | Hai số 2 trùng nhau: lợi tức là 2 và (1) cũng là 2. Sinh viên không biết số nào là số nào. Số 2 của (1) lại chính là số 2 trong $-2c$ ở trang sau. |
| $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-2c$, $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$ (L02-6-04) | 2,5 là giá trị cũ, vì $\pi_1$ chậm ở Nóng. Lái chậm trả $c$ mãi với trọng số 2. Lái nhanh nhận $-10$ rồi dừng, trả $c$ một lần. Hai đường cắt nhau ở 12,5. | Không còn chỗ hổng. |
| $v'_\pi=v_\pi+b\cdot(1)$ (L02-6-05) | (1) là kỳ vọng tổng trọng số các bước trước khi kết thúc: 2 khi chậm ở Nóng, 1 khi nhanh. | $T$ không được nhắc lại (đặt từ mạch 2). Kết luận "thứ tự đổi" thiếu điều kiện. |
| $F=\gamma\Phi(s')-\Phi(s)$ (L02-6-07, thay số ở L02-6-08) | (1) là thế năng sau đã chiết khấu, (2) là thế năng trước. $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$. Hình cho thấy $\gamma$ làm hai số hạng kề nhau khử nhau. | $\Phi$ đo gì: chỉ đoán được từ ví dụ. |
| $v'_\pi=v_\pi-\Phi(s)$, $q'_\pi=q_\pi-\Phi(s)$ (L02-6-09) | Lượng trừ chung cho mọi chính sách, nên thứ tự giữ. Bảng L02-6-10 khớp. | Không còn chỗ hổng. Riêng giá trị 1 của $\pi_{\mathrm{ch}}$ ở L02-6-10 có thể kiểm trực tiếp từ L02-6-08 ($2-1$), nhưng trang chưa ghi. |
| $G_0=-k$, $G_0=\gamma^{k-1}$ (L02-6-13) | Đường càng dài thì lợi tức càng nhỏ. | Chưa nối về L02-6-05 (xem 2d). |

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| L02-6-02: nêu lý do sửa (thưa, học chậm) và tiêu chí giữ thứ tự | Đã làm | Tốt. Còn thiếu thước đo của "thứ tự" (giá trị) và phạm vi "sửa cho học nhanh". |
| L02-6-03: điều kiện "Không trạng thái kết thúc", nhãn (1), dòng $2-1\cdot2=0$ | Đã làm đủ | Tốt. Phát sinh chỗ hai số 2 trùng nhau. |
| L02-6-04: nhắc "$\pi_1$ chậm ở Nóng", thêm bốn nhãn hình | Đã làm đủ | Tốt. Hình tự mang được ngưỡng và lý do. Nhãn "quá nhiệt lợi hơn" dùng khẩu ngữ. |
| L02-6-05: nhãn (1), "Ý nghĩa:" có số 2 và 1, điều kiện $c>12{,}5$ | Làm một phần | Nhãn và số đã có. Mất điều kiện, nên "thứ tự đổi" thành khẳng định quá mạnh. |
| Thêm trang ví dụ có số trước mệnh đề định hình | Đã làm (L02-6-08) | Rất tốt. Hình tổng co lại mang đúng bước then chốt của chứng minh, và trình tự nay đúng. |
| L02-6-06: câu nối có lý do, hình vòng thưởng dương, nhãn "như CoastRunners" | Làm phần lớn | Câu nối và hình đã có. Nhãn CoastRunners chưa có. Nhãn "mỗi vòng: thưởng" không có số. |
| L02-6-07: câu nối dùng "vòng thưởng dương"; nói $\Phi$ là số của mỗi trạng thái | Đã làm | Đúng thuật ngữ. Nghĩa của $\Phi$ (cao ở gần mục tiêu) vẫn thiếu. |
| Câu hỏi (nay L02-6-11): "thứ tự các chính sách", lời giải không dùng "lời" | Làm phần lớn | Lời giải tốt. Câu hỏi vẫn ghi "thứ tự" trơn. |
| Bài tổng hợp: phân biệt "thay" với "cộng", nối về Mệnh đề cộng hằng số | Làm một phần | "Thay bằng −1" đã rõ. Mối nối với mệnh đề bị chuyển xuống ghi chú diễn giả, mặt trang vẫn thiếu. |
| L02-6-01: nhãn nguồn trong hình | Đã làm | Tốt. |

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing, chạy tay hay trang "Cài đặt". |
| Mở đầu có bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt (L02-1-05 … L02-1-08). L02-6-01 mở mạch bằng một ứng dụng có nguồn ngay trên hình. |
| Chu trình vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Định hình theo thế năng: **đạt** (6-06 → 6-07 → 6-08 → 6-09 → 6-10 → 6-11). Cộng hằng số: đạt tới phát biểu (6-01/02 → 6-03 → 6-04 → 6-05). Bước vận dụng được giao cho bài tổng hợp (6-12, 6-13), nhưng mặt trang không nối về mệnh đề, nên trên trang chiếu bước này chưa hiện ra. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-12, L02-6-13). |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | Đạt. L02-6-04 dịch giá trị theo chuỗi hình học. $q'(\mathrm N,\mathrm{nh})$ đi một bước tới trạng thái kết thúc. L02-6-08 cộng trực tiếp. L02-6-10 dùng mệnh đề. |

**Điểm trừ "Mạch dẫn dắt":**
1. *L02-6-13:* bước vận dụng của Mệnh đề cộng hằng số không hiện trên mặt trang. Sinh viên không thấy cách sửa "−1 mỗi bước" chính là "dừng sớm thì cộng ít lần".
2. *L02-6-11 → L02-6-12:* câu "Định hình không sửa thưởng gốc sai" nêu kết luận mà không có lý do. Lý do là L02-6-09/10: thứ tự giữ nguyên, kể cả khi thứ tự đó sai. Câu này lại đứng sau một câu hỏi về thưởng không có dạng hiệu, tức một chủ đề khác.

---

## Góp ý theo trang (ưu tiên trước)

### Ưu tiên 1: lấp các chỗ không rút ra được

**L02-6-07: nói $\Phi$ nên đo gì**
- Đổi "Trực quan." thành "**Trực quan.** $\Phi$ cao gần đích: tới gần cộng, ra xa trừ lại." (khoảng 13, hiện là 10).
- Rút chú giải thành "(1) sau, chiết khấu · (2) trước" (6, hiện là 10).
- Tổng khoảng 38/40, 2 ký hiệu nội dòng.

**L02-6-05: thêm điều kiện cho "thứ tự đổi"**
- "**Ý nghĩa:** chậm ở Nóng (1) là 2, nhanh là 1: thứ tự có thể đổi." (16)
- Bù chữ bằng "**Chứng minh.** Cộng từng số hạng, lấy kỳ vọng." (9)
- Tổng 40/40.

**L02-6-13: nối về mệnh đề trên mặt trang**
- "(a) $G_0=1$ mọi độ dài." (bỏ "không thoát: 0", vì câu hỏi không cần)
- "(b) Chọn đều chắc thoát, đã đạt tối đa 1."
- "(c) Thay bằng −1 mỗi bước: thoát sớm trả ít, $G_0=-k$." "Thoát sớm trả ít" gọi lại đúng câu nối "dừng sớm thì cộng ít lần" của L02-6-05.
- Giữ dòng $\gamma<1$ và câu kết "Phần thưởng nói thoát, không nói thoát nhanh."
- Tổng khoảng 40/40, 4 ký hiệu nội dòng. Bỏ ý này khỏi ghi chú diễn giả, hoặc ghi chú chỉ giảng lại ý đã có trên trang.

**L02-6-10 và L02-6-11: đặt lý do cho "định hình không sửa thưởng gốc sai"**
- *L02-6-10:* thêm fragment "Thứ tự sai của thưởng gốc cũng giữ nguyên." (9; 18 lên 27/40).
- *L02-6-11:* thay câu cuối bằng "Thưởng gốc sai thì sửa đặc tả." (7, vẫn 40). Câu này dẫn thẳng sang robot mê cung và gỡ chỗ mâu thuẫn bề ngoài với luật "sửa phải giữ thứ tự" ở L02-6-02.

### Ưu tiên 2: tinh chỉnh

**L02-6-02**
- Đổi thành "Sửa cho học nhanh phải giữ thứ tự giá trị." (10, tổng 40). Câu này nêu luôn thước đo (giá trị) và phạm vi của luật (sửa để học nhanh, không phải sửa đặc tả).

**L02-6-03: gỡ hai số 2**
- "Luôn chậm, $b=-1$: (1) bằng 2, lợi tức từ 2 thành $2-2=0$." (12)
- Bỏ "của" trong chú giải nếu cần.
- Tổng 40/40.

**L02-6-08: đóng vòng ví dụ → mệnh đề**
- Gộp ba thế năng vào một công thức nội dòng: $\Phi(\mathrm M)=1,\ \Phi(\mathrm N)=\Phi(\mathrm Q)=0$.
- Thêm fragment "Luôn chậm: lợi tức $2$ thành $2-1=1$."
- Tổng khoảng 21/30, 4 ký hiệu nội dòng. Số 1 này quay lại đúng ô $\pi_{\mathrm{ch}}$ của bảng L02-6-10, nên sinh viên thấy mệnh đề khớp phép cộng trực tiếp.

**L02-6-06**
- "**Nhận xét.** Thưởng khi tới gần mục tiêu phụ (subgoal reward), không trừ khi ra xa, tạo vòng thưởng dương." Câu này nói đủ cơ chế và dùng đúng thuật ngữ.
- Câu nối rút thành "Thưởng dày giúp học nhanh nhưng có thể lệch."
- Tổng khoảng 30/30.
- Thêm nhãn hình "như CoastRunners" (≤ 5 âm tiết).

**Văn phong ("lợi hơn" là khẩu ngữ, thuật ngữ đúng là "giá trị lớn hơn", "lợi tức lớn hơn")**
- *L02-6-04:* nhãn hình "quá nhiệt lợi hơn" đổi thành "nhanh lớn hơn".
- *L02-6-12:* "(c) Hai cách sửa để đường ngắn lợi tức lớn hơn." Bỏ "vẫn" ở dòng "Học xong vẫn không thoát nhanh hơn" để giữ 60/60.
- *L02-6-11:* "thứ tự còn chắc giữ" nên là "thứ tự các chính sách còn chắc giữ" nếu bù được chữ. Nếu không bù được thì giữ nguyên, vì L02-6-09 và L02-6-10 đã làm nghĩa rõ.

### Đề xuất hình

**1. L02-6-10, "dịch cùng lượng".** Thay bảng bằng một hình, hoặc đặt hình cạnh bảng nếu vẫn dưới trần 30 của trang có hình.
- Hai cụm cột theo trạng thái: Mát và Nóng.
- Mỗi cụm có hai điểm, $\pi_1$ nét liền và $\pi_{\mathrm{ch}}$ nét đứt, cùng màu `term-d`.
- Mũi tên đi từ giá trị cũ xuống giá trị mới: ở Mát, 3,5 → 2,5 và 2 → 1, hai mũi tên dài bằng nhau, nhãn "$-\Phi(\mathrm M)$". Ở Nóng không có mũi tên, nhãn "$\Phi(\mathrm N)=0$".
- Hình cho thấy thứ tự giữ vì hai mũi tên song song và dài như nhau. Đây đúng là hình ảnh đối lập với hai đường cắt nhau ở L02-6-04.

**2. L02-6-06.** Nhãn "mỗi vòng: thưởng" có thể ghi số, ví dụ "mỗi vòng: +1", để khớp con số "thêm 1" ở câu hỏi L02-6-11.

---

## Ghi chú sổ sách (`storyboard-chung.md`, không tính điểm)

- Dòng 13 vẫn ghi liên kết Bài tập 02.21 là `#/6/12` (L02-6-11) và `#/6/13` (L02-6-12). Storyboard mạch đã đổi thành `#/6/13` và `#/6/14` cho L02-6-12 và L02-6-13.
- Bảng mạch ghi "Cộng 70" trang, nhưng cộng cột Trang ra 71 (10 + 8 + 11 + 9 + 12 + 14 + 7). Deck vẫn dưới trần 72.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên giữ nguyên số trang và đã kiểm trần âm tiết, số ký hiệu nội dòng của từng trang.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích và lý do sửa phần thưởng từ L02-6-01 và L02-6-02, nhưng thước đo của "thứ tự" và ranh giới giữa sửa cho học nhanh với sửa đặc tả (L02-6-02, L02-6-11) vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ba cách sửa đều kể lại được bằng lời nhờ các hình, nhưng nên chọn $\Phi$ thế nào (L02-6-07) chỉ đoán được qua ví dụ, và "thứ tự đổi" ở L02-6-05 thiếu điều kiện. |
| Mạch dẫn dắt | 8 | Mốc 8: chu trình định hình nay đúng thứ tự, nhưng vận dụng của mệnh đề cộng hằng số không hiện ở L02-6-13 và câu kết L02-6-11 → L02-6-12 thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bốn hình mang ý chính (ngưỡng, vòng thưởng dương, tổng co lại), còn phép so sánh "dịch cùng lượng" ở L02-6-10 chỉ là bảng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính đều có dòng thay số trên xe đua, còn $\Phi$ đo gì chưa có nghĩa ở L02-6-07 và hai số 2 ở L02-6-03 lẫn vào nhau. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cả hai mệnh đề có trực giác, ví dụ có số đi trước, dòng chứng minh và "Ý nghĩa:"; hình tổng co lại vẽ đúng bước then chốt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi tính chất dẫn tới một quyết định thiết kế (chi phí nguy hiểm khi lượt dừng được, thế năng an toàn), riêng hai cách sửa ở robot mê cung chưa gắn với mệnh đề trên mặt trang. |
