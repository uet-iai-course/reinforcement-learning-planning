# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 15 trang (L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10, L02-3-00, L02-03-00, L02-03-04, L02-03-06, L02-05-08).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-3-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà storyboard Mạch 3, Bài 02: "Tính Markov và quá trình quyết định Markov hữu hạn" (L02-3-00 … L02-3-10)

Tôi chỉ đọc nội dung hình qua phần mô tả trong storyboard và lời mô tả hình trong `ghi-chu.md`, vì không có ảnh đính kèm. Cụ thể:
- `indicator-histories.svg` (L02-3-01) có ba cột: lịch sử → phân phối của $S_1$ → xác suất.
- `full-partial-observation.svg` (L02-3-05) xếp thẻ thành hai nhóm.
- `observation-window.svg` (L02-3-06) vẽ một khung bao bốn quan sát gần nhất, trượt sang phải.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

"Người lái chỉ thấy đèn. Có hai lịch sử cùng kết thúc bằng đèn tắt, và cùng chọn lái nhanh. Xác suất đèn sáng ở bước sau lại là 0 với lịch sử này và ½ với lịch sử kia, nên đèn không đủ để dự báo. Mạch vì thế đặt một tiêu chuẩn chung là tính Markov. Có hai biểu diễn luôn đạt tiêu chuẩn này: cả lịch sử, và quan sát đầy đủ. Nhiều bài toán chỉ có quan sát một phần. Cửa sổ quan sát giữ kích thước cố định nhưng không bảo đảm tính Markov. Sau đó mạch viết luật của xe thành hàm động lực, suy ra xác suất chuyển và phần thưởng kỳ vọng, rồi gọi cả bộ là MDP hữu hạn."

Hai chỗ tôi không kể tiếp được:
- **Vì sao cần dự báo được, và việc đó giúp gì cho câu hỏi "mỗi cách hành động có một giá trị xác định".** Không rút ra được từ trang chiếu (L02-3-01, L02-3-02, L02-3-03). Không trang nào nói rằng khi biểu diễn có tính Markov thì chính sách và giá trị ghi theo biểu diễn đó được.
- **Vì sao đang nói về điều tác tử thấy thì chuyển sang luật của xe.** Không rút ra được từ trang chiếu (chỗ chuyển L02-3-06 → L02-3-07).

### 2. Các phương pháp

Bài không có thuật toán. Có bốn cách làm sinh viên cần kể lại được.

**(a) Kiểm tra tính Markov bằng một cặp lịch sử** (L02-3-01, L02-3-02)
- *Ý tưởng:* một biểu diễn đạt nếu hai lịch sử nào cho cùng biểu diễn cũng cho cùng dự báo về bước sau.
- *Các bước bằng lời:* tìm hai lịch sử có cùng biểu diễn (cùng đèn cuối); cho cả hai cùng một hành động; tính, với từng lịch sử, khả năng nhận từng phần thưởng và từng biểu diễn kế; nếu khác nhau ở một chỗ nào đó thì biểu diễn không có tính Markov.
- *Chỗ hỏng:* ở lịch sử "đầu lượt, nhanh, thưởng 2, đèn tắt", xác suất xe đang ở Nóng là ½. Muốn ra số đó phải biết hai điều: đèn tắt ở cả Mát lẫn Nóng, và lái nhanh ở Nóng thì chắc chắn quá nhiệt. **Không rút ra được từ trang chiếu (L02-3-01).** Dòng "Nhắc lại:" chỉ nhắc điểm xuất phát. Luật của đèn và luật của xe nằm ở L02-1-06, cách đó khoảng 25 trang.
- *Vì sao giải được vấn đề:* biểu diễn đạt thì thay được cả lịch sử khi dự báo. Ý này nằm ở câu "khi đó dự báo chỉ cần $X_t$" của ghi chú. **Không rút ra được từ trang chiếu (L02-3-02).**
- *Khác Bài 01:* Bài 01 cho sẵn trạng thái. Ở đây phép kiểm áp lên bất kỳ hàm nào của lịch sử.

**(b) Mệnh đề: lịch sử và quan sát đầy đủ luôn đạt** (L02-3-03, L02-3-04)
- Phần (a): hai lịch sử cùng biểu diễn thì là một lịch sử, nên đạt. Kể lại được.
- Phần (b): cùng quan sát thì cùng trạng thái, mà trạng thái "đủ quyết định bước sau". Vế sau dựa vào tính chất của trạng thái ở Bài 01, nhưng tính chất này không được nhắc trên trang. **Không rút ra được từ trang chiếu (L02-3-04).**
- Câu hỏi "đèn báo hỏng ở phần nào" kể lại được.
- Số "$3t+1$ thành phần" (L02-3-03) phải tự đếm từ hình ở L02-3-01.

**(c) Cửa sổ quan sát** (L02-3-06)
- *Ý tưởng:* chỉ giữ $m$ bước gần nhất. Các bước kể được: khung trượt sang phải một ô sau mỗi bước.
- *Vì sao không bảo đảm tính Markov:* **không rút ra được từ trang chiếu (L02-3-06).** Hình chỉ vẽ khung trượt. Trang không cho hai lịch sử nào có cùng cửa sổ mà dự báo khác nhau.
- *Khác các biểu diễn trước:* nằm giữa lịch sử (luôn đạt nhưng dài mãi) và đèn (một ô, không đạt). Ý này phải tự ghép.

**(d) Lập bảng động lực, suy ra xác suất chuyển và phần thưởng kỳ vọng** (L02-3-07, L02-3-08, L02-3-09)
- *Ý tưởng:* mỗi dòng của luật xe là một giá trị của $p$.
- *Các bước:* đọc $p$ theo bốn biến; cộng theo phần thưởng để ra xác suất chuyển; lấy trung bình phần thưởng có trọng số xác suất để ra phần thưởng kỳ vọng.
- *Thiếu:*
  - **Vì sao $p$ chỉ cần trạng thái và hành động, không cần lịch sử hay $t$:** không rút ra được từ trang chiếu (L02-3-07). Đây chính là cầu nối từ tính Markov sang hàm động lực.
  - "Một cạnh đồ thị" là cạnh của đồ thị nào: trang không có đồ thị (L02-3-07).
  - **Vì sao xe chỉ thấy đèn vẫn là MDP hữu hạn, và $\mathcal S$, $\mathcal A$ của xe là gì:** không rút ra được từ trang chiếu (L02-3-09). Sinh viên vừa học "đèn không Markov" nên dòng này đọc như mâu thuẫn.

### 3. Các công thức chính

**Đẳng thức tính Markov** (L02-3-02)
- *Đọc được:* vế trái là khả năng nhận phần thưởng kế và biểu diễn kế khi biết lịch sử $h$ và hành động; vế phải là cùng đại lượng ấy với lịch sử $h'$ cho cùng biểu diễn; dấu bằng nói rằng biểu diễn đủ thay lịch sử.
- *Phải đoán:*
  - Trang không đặt nhãn cho các vế.
  - Không ghi "$=r$", "$=x'$", "$=a$", nên không rõ đẳng thức phải đúng với mọi giá trị.
  - Dòng "hai lịch sử cho 0 và một nửa" không nói 0 thuộc vế nào, ứng với hành động nào và giá trị nào của $X_{t+1}$ (đèn sáng). **Không rút ra được từ trang chiếu (L02-3-02).**

**$p(s',r\mid s,a)$** (L02-3-07)
- Bốn nhãn và dòng thay số $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ đủ để kể mỗi biến là gì.
- Vì sao vế phải không có lịch sử: **không rút ra được từ trang chiếu (L02-3-07).**

**$p(s'\mid s,a)=\sum_r p(s',r\mid s,a)$** (L02-3-08)
- Theo ký hiệu thì đoán được là "cộng mọi phần thưởng đi cùng $s'$".
- Nhưng trên xe đua, mỗi $s'$ chỉ có một phần thưởng, nên tổng chỉ có một số hạng, và ô ½ của bảng không ghi đường tính. Tổng làm gì: **không rút ra được từ trang chiếu (L02-3-08).**

**$r(s,a)=\sum_{s',r} r\,p(s',r\mid s,a)$** (L02-3-08)
- Ô $2\cdot\tfrac12+2\cdot\tfrac12$ cho thấy "phần thưởng nhân xác suất rồi cộng".
- Số hạng nào ứng với "ở lại Mát", số hạng nào ứng với "sang Nóng" thì phải tự đoán. L02-3-10 củng cố đúng công thức này.

**Bộ $(\mathcal S,\mathcal A,p)$** (L02-3-09)
- Bộ này ứng với gì trên xe: **không rút ra được từ trang chiếu (L02-3-09).**

---

## Kiểm trình tự học phần (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | **Đạt.** Không có listing hay chạy tay; `data-buoc` chỉ gồm `vi-du`, `tinh-chat`, `y-tuong-chung-minh`, `khac`, `cau-hoi`. |
| Mở đầu có bài toán, ví dụ xe đua, ứng dụng có nguồn | **Đạt** ở mạch 1 (L02-1-05, -06, -08, -09), theo `storyboard-chung.md`. |
| Khái niệm 1 (tính Markov): vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch nhẹ.** Vấn đề, ví dụ có số (L02-3-01) và phát biểu (L02-3-02) đúng thứ tự. Nhưng câu kiểm tra L02-3-04 đứng *trước* phần vận dụng L02-3-05, L02-3-06. Hai trang vận dụng chỉ để xem, sinh viên không phải làm gì. |
| Khái niệm 2 (hàm động lực → MDP): cùng trình tự | **Lệch.** L02-3-07 mở bằng định nghĩa, rồi mới có "Ví dụ." và "Trực quan."; không có vấn đề hay trực giác trước định nghĩa. L02-3-09 cũng định nghĩa trước rồi mới có một dòng ví dụ, không có trực giác. |
| Mỗi mạch nội dung có một "Câu hỏi:" | **Đạt** (L02-3-04, L02-3-10). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Không thuộc mạch này. Theo `storyboard-chung.md`, bài này đặt ở L02-6-11, L02-6-12. **Đạt.** |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 3 không tính $v_\pi$, $q_\pi$. Đầu ra $r(s,a)$ được mạch 5 dùng qua tính tuyến tính. **Không lệch.** |

Hai chỗ lệch ở hàng 3 và hàng 4 được trừ ở tiêu chí "Mạch dẫn dắt".

---

## Góp ý theo trang, xếp theo mức ưu tiên

### A. Chỗ sinh viên không kể lại được (sửa trước)

**1. L02-3-01: thiếu luật của đèn và luật của xe**
- Tiêu chí: Liên kết ví dụ–toán; Hiểu trực quan.
- Sửa hình `indicator-histories.svg`:
  - Thêm một ô nhỏ bên trái vẽ lại đồ thị xe. Tô hai cạnh: "Mát–nhanh: ½ Mát, ½ Nóng" và "Nóng–nhanh → Quá nhiệt".
  - Thêm nhãn ngắn "Mát, Nóng: tắt" và "Quá nhiệt: sáng". Mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm, trang vẫn khoảng 24/30.
  - Thêm một hàng đối chứng ở dưới: "thấy mức nhiệt: Mát → 0, Nóng → 1, bất kể lịch sử". Hàng này cho sinh viên thấy một biểu diễn đạt trông thế nào ngay trên ví dụ. Kết luận này đã có trong Ví dụ 02.3 của ghi chú.
- Ghi số thành phần của lịch sử ngay trong hình (ví dụ lịch sử $(0,\mathrm{ch},1,0)$ có bốn thành phần). Khi đó "$3t+1$" ở L02-3-03 có đường đếm.

**2. L02-3-02: thiếu chú giải và dòng thay số cho đẳng thức**
- Tiêu chí: Liên kết ví dụ–toán.
- Thêm nhãn dưới công thức và dòng `.formula-legend`: "(1) dự báo bước sau · (2), (3) hai lịch sử cùng biểu diễn".
- Thay dòng "Đèn báo không có tính Markov: hai lịch sử cho 0 và một nửa." bằng nhãn "Đèn báo:" và công thức hiển thị thứ hai (còn trong trần hai công thức hiển thị):
  $\Pr(O_2{=}1\mid(0,\mathrm{ch},1,0),\mathrm{nh})=0\neq\tfrac12=\Pr(O_2{=}1\mid(0,\mathrm{nh},2,0),\mathrm{nh})$.
- Ước tính số đếm: 36 − 11 + 2 + khoảng 12 ≈ 39/40. Cần đo lại bằng `dem_mat_do.py`.
- Ghi đủ "$=r$", "$=x'$", "$=a$" trong công thức hiển thị (không tính vào số đếm).
- Viết rõ điều kiện: "với mọi hai lịch sử $h,h'$ có $f(h)=f(h')$".

**3. L02-3-06: lời khẳng định "không bảo đảm tính Markov" chưa có lý do**
- Tiêu chí: Cân bằng trực giác–chứng minh; Trực quan hóa.
- Thay `observation-window.svg` bằng hình hai dải lịch sử dùng ngay ví dụ đèn báo, cửa sổ $m=1$:
  - Dải trên: "chậm, chậm" → xe chắc chắn ở Mát → dự báo 0.
  - Dải dưới: "nhanh, chậm" → xác suất ở Nóng là ¼ → dự báo ¼.
  - Khung cửa sổ bao đúng phần chung "(chậm, 1, tắt)" của hai dải, nhãn "cửa sổ giống nhau".
- Các nhãn đều ≤ 5 âm tiết nên số đếm vẫn khoảng 29/30.
- Số ¼ rút từ quy luật $2^{-(1+j)}$ của Nhận xét 02.6 với $j=1$. Đây là biến thể của chính ví dụ đèn báo, chỉ ghi kết quả, không tính tay đầy đủ (xem mục Câu hỏi cho tác giả).

**4. L02-3-06 → L02-3-07: chuyển đột ngột và thiếu cầu nối Markov → $p$**
- Tiêu chí: Mạch dẫn dắt; Từ lý thuyết đến thuật toán.
- Đổi câu nối của L02-3-07 từ "Luật của xe là hàm bốn biến." thành "Mức nhiệt đủ dự báo, nên luật xe là một bảng."
- Câu này nói rõ hai điều: luật viết theo mức nhiệt dù người lái chỉ thấy đèn, và vì trạng thái có tính Markov nên $p$ không cần lịch sử.

**5. L02-3-07: khái niệm 2 phải đi vấn đề → trực giác → ví dụ → phát biểu**
- Tiêu chí: Mạch dẫn dắt; Trực quan hóa.
- Đặt `racing-mdp.svg` lên trang, cạnh Mát–nhanh→Nóng tô màu `\tA`, nhãn "½, thưởng 2". Đặt hình lên trước định nghĩa.
- Bỏ dòng "Trực quan. Một cạnh đồ thị, một giá trị $p$." vì hình đã thay dòng này (bớt khoảng 10 âm tiết).
- Giữ dòng "Ví dụ." làm dòng thay số theo NT31.
- Ước tính số đếm: khoảng 30/30 (trang có hình). Nếu vượt thì rút gọn chú giải, ví dụ "(2) phần thưởng" thành "(2) thưởng".

**6. L02-3-09: dòng "kể cả khi chỉ thấy đèn" thiếu lý do và thiếu ví dụ cụ thể**
- Tiêu chí: Ý đồ; Liên kết ví dụ–toán.
- Công thức hiển thị (không tính số đếm):
  $(\mathcal S,\mathcal A,p)=(\{\mathrm M,\mathrm N\},\{\mathrm{ch},\mathrm{nh}\},\text{bảng}\ p)$. Vì NT26 cấm `\text{}` chứa tiếng Việt, ghi phần $p$ bằng ký hiệu hoặc đặt "bảng $p$ ở trang trước" ngoài công thức.
- Thay dòng "Xe đua là MDP hữu hạn, kể cả khi chỉ thấy đèn." bằng: "**Lưu ý:** MDP mô tả môi trường; đèn chỉ đổi điều tác tử thấy."
- Hình đề xuất: khối "môi trường = MDP xe đua" → bộ lọc "đèn" → khối "tác tử", kèm nhãn "quan sát một phần". Có hình thì trần là 30, nên chọn một trong hai: hình, hoặc công thức hiển thị cộng dòng "Lưu ý:" (khoảng 32/40, không hình).

**7. L02-3-08: tổng theo $r$ không có ý nghĩa trên ví dụ**
- Tiêu chí: Liên kết ví dụ–toán.
- Thêm nhãn dưới hai công thức: "(1) gộp mọi phần thưởng cùng trạng thái kế · (2) trung bình phần thưởng theo xác suất". Trang còn chỗ (20/40).
- Ô $(\mathrm M,\mathrm{nh})$ ghi rõ "$2\cdot\tfrac12$ (ở Mát) $+\,2\cdot\tfrac12$ (sang Nóng)".
- Đổi bảng thành hình bốn thanh xác suất, mỗi thanh một cặp $(s,a)$, chia đoạn theo $s'\in\{\mathrm M,\mathrm N,\mathrm Q\}$, ghi phần thưởng trên từng đoạn và đánh dấu $r(s,a)$ ở đầu thanh. Có hình thì trần là 30; trang đang 20 nên còn đủ chỗ.
- Nhận xét: ký hiệu $r$ vừa là giá trị phần thưởng vừa là hàm $r(s,a)$. Màu `\tA` chưa đủ để phân biệt, nên chú giải cần nói rõ.

**8. L02-3-04: thiếu tiền đề của phần (b)**
- Tiêu chí: Cân bằng trực giác–chứng minh.
- Thay câu nối bằng "**Nhắc lại:** trạng thái và hành động đủ dự báo bước sau."
- Rút gọn dòng (b) thành "cùng quan sát thì cùng trạng thái."
- Ước tính số đếm: 48 − 7 + 12 − 4 ≈ 49/50.

### B. Trình tự và luật mật độ

**9. L02-3-02: hai phần tử mới trên một trang**
- "Biểu diễn" và "tính Markov" cùng xuất hiện lần đầu ở đây.
- Cách sửa: đặt "biểu diễn" thành tiêu đề cột ngắn "đèn cuối = biểu diễn" trong hình L02-3-01 (nhãn ≤ 5 âm tiết). L02-3-02 khi đó chỉ còn định nghĩa tính Markov.
- Tên tiếng Anh "(representation)" đang nằm ở ghi chú diễn giả, trái quy tắc văn phong ("tên tiếng Anh trong ngoặc ở lần đầu"). Đặt nó trên mặt trang, ở chỗ khái niệm xuất hiện lần đầu.

**10. L02-3-08: hai thuật ngữ mới trên một trang**
- Đó là "xác suất chuyển" và "phần thưởng kỳ vọng".
- Có thể coi chúng là một phép biến đổi (lấy tổng theo $p$) và ghi rõ như vậy trên trang. Hoặc tách thành hai trang: deck đang 70/72 trang nên còn chỗ.

**11. L02-3-04 đứng trước L02-3-05, L02-3-06 (kiểm tra trước vận dụng)**
- Cho L02-3-05 hiện dần: các thẻ hiện trước kèm câu kiểm "hai trạng thái khác nhau, cùng quan sát?", nhãn nhóm "đầy đủ / một phần" là fragment hiện sau. Fragment chỉ thêm nên không trái NT-RL-15(c).
- Như vậy sinh viên tự phân loại, đúng bước "vận dụng".

**12. L02-3-05: hai thẻ mê cung $8\times8$ lặp nhau, và mê cung là ví dụ của deck cũ**
- Thay một thẻ bằng cặp thẻ của xe đua: "thấy mức nhiệt" ở nhóm đầy đủ, "chỉ thấy đèn" ở nhóm một phần. Hình khi đó neo vào ví dụ chung và bớt âm tiết nhãn (đang 43).

**13. L02-3-03: số "$3t+1$" không có đường tính**
- Thay dòng "Ý nghĩa:" bằng "mức nhiệt thay lịch sử ngày càng dài" (cùng số âm tiết, 40/40). Hoặc giữ số này nếu hình ở L02-3-01 đã ghi số thành phần (góp ý 1).
- Sửa "Giả thiết: quan sát, phần thưởng hữu hạn" thành "tập quan sát, tập phần thưởng hữu hạn". Cách viết hiện tại đọc như các giá trị quan sát và phần thưởng hữu hạn.

**14. Lý do tồn tại của mạch trên mặt trang (tiêu chí Ý đồ)**
- Trang tiêu đề mạch không có dòng dẫn (NT-RL-18), nên lý do phải nằm ở một câu nối.
- Đề xuất cho dòng "Ý nghĩa:" của L02-3-03: "mức nhiệt đủ dự báo, nên chính sách và giá trị ghi theo mức nhiệt được." Câu này nối với Mệnh đề 01.14 của Bài 01 và mở ra mạch 5. Vì trang đang 40/40, câu này phải thay dòng "Ý nghĩa:" hiện có.

---

## Câu hỏi cho tác giả

1. **Phản ví dụ cho cửa sổ quan sát (góp ý 3).** Cặp "chậm, chậm → 0" và "nhanh, chậm → ¼" dùng chính ví dụ đèn báo, chỉ ghi kết quả trong hình. Tác giả có coi đây là một phần của ví dụ chung (TB25) hay là ví dụ tính tay thứ hai (NT23)? Nếu là ví dụ thứ hai thì lời khẳng định ở L02-3-06 chỉ còn giải thích được ở ghi chú diễn giả, và tiêu chí "Cân bằng trực giác–chứng minh" giữ ở mốc 8.
2. Ngoài điểm trên, không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên đều có cách làm trong trần (đã ước tính số đếm, cần đo lại bằng `dem_mat_do.py`).

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy cần tiêu chuẩn vì đèn hỏng (L02-3-01), nhưng vì sao dự báo được lại cần cho giá trị, và vì sao chuyển sang luật xe (L02-3-07, L02-3-09), phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: các bước kiểm tính Markov và lập bảng $p$ kể được, nhưng lý do cửa sổ thất bại (L02-3-06), vai trò của tổng theo $r$ (L02-3-08) và tiền đề phần (b) (L02-3-04) không có trên trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: khái niệm 2 đi định nghĩa trước rồi mới ví dụ và trực quan (lệch NT-RL-14), kiểm tra đứng trước vận dụng, và chỗ chuyển L02-3-06 → L02-3-07 thiếu lý do. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình L02-3-01 mang ý chính, nhưng hình cửa sổ chỉ minh họa, còn hàm động lực và MDP (L02-3-07 … L02-3-09) chỉ viết bằng chữ dù đồ thị xe có sẵn. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: $p$ và $r(s,a)$ có dòng thay số, nhưng đẳng thức Markov (L02-3-02) thiếu chú giải và dòng thay số, tổng theo $r$ và bộ $(\mathcal S,\mathcal A,p)$ chưa có nghĩa trên ví dụ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề có trang ý tưởng chứng minh kèm câu hỏi đúng bước then chốt, còn lời khẳng định về cửa sổ quan sát (L02-3-06) thiếu cả trực giác lẫn lý do. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: thấy luật xe thành bảng, nhưng tính chất sinh ra dạng bốn biến của $p$ (trạng thái có tính Markov, luật không đổi theo $t$) không được nêu ở L02-3-07. |
