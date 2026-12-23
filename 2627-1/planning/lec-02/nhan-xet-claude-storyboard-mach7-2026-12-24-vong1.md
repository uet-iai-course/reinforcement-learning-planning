# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 15 trang (L02-7-00, L02-7-01, L02-7-06, L02-6-11, L02-6-12, L02-07-00, L02-07-01, L02-7-02, L02-07-06, L02-7-03, L02-7-04, L02-07-02, L02-7-05, L02-07-03, L02-07-07).
- Điểm: Ý đồ của mạch 7,5; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-7-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Rà soát storyboard mạch 7 "Tổng kết", Bài 02 (`L02-7-00` … `L02-7-06`)

Mạch 7 trả lời đúng câu hỏi trung tâm và không dùng số của xe đua. Nhưng một sinh viên chỉ đọc mặt trang chưa kể lại được ba điều: vì sao cần từng điều kiện, các ký hiệu trong bảng nghĩa là gì, và mỗi kết quả bị giới hạn ở đâu. Cần sửa trước tiên trang `L02-7-02` và bảng `L02-7-03`.

Tôi chỉ có các mục từng trang của mạch 7. Với mạch 1–6, phần kiểm trình tự dựa trên hai bảng trong `storyboard-chung.md`: "Ánh xạ trình tự NT-RL-14" và "Chu trình khái niệm TB27".

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L02-7-00` … `L02-7-06`.)*

### 1. Ý đồ của phần này

Phần này trả lời câu hỏi của bài: một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định. Trang chiếu đi theo thứ tự sau:
- nhắc lại sơ đồ bốn khối;
- nêu bốn điều kiện: biểu diễn Markov, lợi tức hữu hạn, chính sách cố định, phần thưởng đúng ý;
- xếp năm kết quả vào bảng;
- kết thúc bằng câu hỏi, bài tập và tài liệu.

Các chỗ không rút ra được từ trang chiếu:
- **Vì sao các khối đi theo thứ tự đó** (`L02-7-01`). Sơ đồ chỉ có tên khối, không nói khối trước thiếu gì để cần khối sau.
- **Vì sao mỗi điều kiện cần cho giá trị** (`L02-7-02`). Mỗi gạch đầu dòng chỉ nêu điều kiện, không nói điều kiện đó đem lại gì.
- **Chữ "năm" chỉ cái gì.** `L02-7-01` ghi "Năm khái niệm" bên cạnh hình bốn khối. `L02-7-03` ghi "Năm kết quả" nhưng là năm thứ khác (không có mẫu chuyển, có cộng hằng số). `L02-7-04` ghi "năm khái niệm" nhưng chỉ có bốn câu hỏi. Tôi phải đoán năm khái niệm nằm trong khối nào.

### 2. Các "phương pháp" (bài không có thuật toán; năm hàng của bảng `L02-7-03`)

**Tính Markov**
- *Ý tưởng tôi đoán được:* hai lịch sử có cùng $f$ thì cho cùng dự báo.
- Không rút ra được từ trang chiếu (`L02-7-03`):
  - $f$, $h$ là gì, và "dự báo" là dự báo cái gì;
  - vì sao kết quả "lịch sử có tính Markov" lại có ích, và vì sao giả thiết của nó là "tập hữu hạn";
  - quan sát khi nào có tính Markov. Câu hỏi 1 ở `L02-7-04` hỏi đúng điều này, nhưng bảng không có.
- Không rút ra được (`L02-7-02`): "luật thành hàm động lực" dùng để làm gì cho giá trị.

**Lợi tức chiết khấu**
- *Tôi kể được:* lợi tức từ bước $t$ bằng phần thưởng ngay sau đó cộng $\gamma$ lần lợi tức từ bước sau. Khi lượt có thể vô hạn thì cần $\gamma<1$ để "chặn lợi tức".
- Không rút ra được (`L02-7-03`): $\gamma$ đo gì, lợi tức bị chặn bởi bao nhiêu, cách này khác tổng phần thưởng của Bài 01 ở đâu.

**Giá trị**
- *Tôi kể được:* $v_\pi(s)$ là trung bình lợi tức khi bắt đầu ở $s$ và theo $\pi$.
- Không rút ra được (`L02-7-03`): $q_\pi$ chỉ có tên, không có công thức. Vì vậy tôi không trả lời được câu hỏi 3 ở `L02-7-04` ("khác ở đâu").

**Cộng hằng số**
- Không rút ra được (`L02-7-03`):
  - $b$ là gì, và đại lượng nào bằng $v_\pi+\frac{b}{1-\gamma}$ (công thức thiếu vế trái);
  - vì sao "lượt không kết thúc" là điều kiện;
  - chuyện gì xảy ra khi lượt có kết thúc.

**Định hình theo thế năng**
- Không rút ra được (`L02-7-03`):
  - phần thưởng được thêm vào là gì (không có $F$);
  - $\Phi$, $v'_\pi$ là gì;
  - vì sao kết quả này quan trọng, tức là thứ tự giữa các chính sách không đổi;
  - nó khác cộng hằng số ở đâu.

### 3. Các công thức chính

| Công thức | Tôi đọc được | Không rút ra được từ trang chiếu |
|---|---|---|
| $f(h)=f(h')\Rightarrow$ cùng dự báo | tiền đề và kết luận | $f$, $h$, "dự báo" (`L02-7-03`) |
| $G_t=R_{t+1}+\gamma G_{t+1}$ | $R_{t+1}$ là phần thưởng của bước kế; $G_{t+1}$ là lợi tức từ bước sau | $\gamma$ làm gì với kết quả: mỗi bước chờ nhân trọng số $\gamma$ (`L02-7-03`) |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ | kỳ vọng của lợi tức theo $\pi$, bắt đầu ở $s$ | đọc được ở mức tên gọi |
| $v_\pi+\frac{b}{1-\gamma}$ | không đọc được | thiếu vế trái; $b$ là gì; $\frac1{1-\gamma}$ là tổng trọng số (`L02-7-03`) |
| $v'_\pi=v_\pi-\Phi$ | "giá trị mới bằng giá trị cũ trừ $\Phi$" | $v'_\pi$, $\Phi$, $F$; vì sao trừ cùng một lượng thì giữ thứ tự (`L02-7-03`) |

---

## Kiểm trình tự NT-RL-14

| Điểm kiểm | Kết quả | Chỗ |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing hay chạy tay; mạch 2–6 đi theo chu trình khái niệm | chung, mục 1 |
| Mạch mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Có đủ, nhưng thứ tự bị cắt (điểm trừ 1 bên dưới) | `L02-1-05` → `L02-1-06` → **`L02-1-07`** → `L02-1-08`, `L02-1-09` |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 3, mạch 4 và phần cộng hằng số của mạch 6. Lệch ở mạch 5 và phần thế năng của mạch 6 (điểm trừ 2, 3) | bảng TB27 |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt | `L02-2-07`, `L02-3-10` (thêm `L02-3-04`), `L02-4-08`, `L02-5-11`, `L02-6-10` |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt | `L02-6-11`, `L02-6-12` |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. Mạch 7 chỉ dùng hệ thức truy hồi của $G_t$; dòng Bellman chỉ ở `L02-7-06` | `L02-7-03`, `L02-7-06` |

**Các điểm trừ trình tự (tính vào "Mạch dẫn dắt")**

1. **`L02-1-07` chen giữa ví dụ và ứng dụng.** Trang vấn đề trung tâm làm đứt chuỗi bài toán → ví dụ → ứng dụng.
   - *Sửa:* đổi thứ tự thành `L02-1-05` → `L02-1-06` → `L02-1-08` → `L02-1-09` → `L02-1-07` → `L02-1-10`. Câu hỏi trung tâm khi đó đến sau cả xe đua, tồn kho và Gymnasium, nên đọc như câu hỏi chung cho cả ba.
2. **Mạch 5: trực giác đến sau phát biểu.** Trang trực quan duy nhất là `L02-5-03`, đặt sau định nghĩa chính sách ở `L02-5-02`.
   - *Sửa:* đặt hai cách lái và hai lợi tức của chúng (luôn chậm cho $2$; nhanh ở Mát, chậm ở Nóng cho khoảng $3$ đến $4$, mục 5 của ghi chú) lên `L02-5-01`. Câu nối của `L02-5-02` dẫn từ đó sang định nghĩa.
3. **Mạch 6, phần thế năng: không có ví dụ có số trước phát biểu.** Thứ tự hiện tại là `L02-6-06` → định nghĩa `L02-6-07` → kết quả `L02-6-08` → dòng thay số `L02-6-09`. Storyboard chung cũng tự ghi "lệch NT31".
   - *Sửa:* thêm một dòng "Trực quan." trên `L02-6-07`, dùng cùng thế năng $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$ của Ví dụ 02.13:
     - đi M → N nhận $F=-1$; về N → M nhận $F=\tfrac12$;
     - cả vòng M → N → M có tổng chiết khấu $-1+\tfrac12\cdot\tfrac12=-\tfrac34$, đúng bằng $\gamma^2\Phi(\mathrm M)-\Phi(\mathrm M)$, nên đi vòng không được lợi.
   - Đây vẫn là ví dụ chung, không thêm ví dụ thứ hai.

Mạch 2 nằm ở ranh giới: ví dụ tính tay `L02-2-03` đến sau định nghĩa `L02-2-02`, nhưng `L02-2-02` đã có dòng thay số $(\mathrm M,\mathrm{nh},2,\mathrm N)$. Tôi không trừ điểm.

---

## Góp ý theo trang

### `L02-7-00` Trang tiêu đề mạch
Đúng NT-RL-18. Không góp ý.

### `L02-7-01` và `L02-7-02`: gộp thành một trang "Tổng kết: câu trả lời" có hình

**Vấn đề**
- **`L02-7-01`:** sơ đồ chỉ có tên khối, nên sinh viên thấy *cái gì* mà không thấy *vì sao* (tiêu chí "Ý đồ của mạch"). Câu nối "Năm khái niệm" không khớp với bốn khối (tiêu chí "Mạch dẫn dắt").
- **`L02-7-02`:** bốn điều kiện đúng, nhưng không điều kiện nào kèm hệ quả (tiêu chí "Trả lời câu hỏi trung tâm"):
  - "Biểu diễn Markov, luật thành hàm động lực." là cụm danh từ, không nói điều này cho giá trị cái gì;
  - ba điều kiện đầu làm cho giá trị *xác định*, điều kiện thứ tư làm cho giá trị *đúng ý*. Đó là hai câu hỏi khác nhau, nhưng trang đặt chúng ngang hàng.
- **Thiếu giả thiết phần thưởng bị chặn.** Điều kiện $\gamma<1$ chỉ đủ khi phần thưởng bị chặn; ghi chú nêu giả thiết này ở Mệnh đề 02.10(b). Trên trang có thể viết ngắn "thưởng bị chặn".
- Trang đang ở 59/60 âm tiết, nên không thêm chữ được.

**Đề xuất hình** (`chapter-structure-answer.svg`, rộng ≥ 900 px; giữ vị trí và màu bốn khối như ở `L02-1-04` để sinh viên nhận ra):
- **Bốn khối nằm ngang:**
  - khối 1 "Bài toán: mô tả tương tác";
  - khối 2 "Mẫu chuyển, tính Markov", dưới có đầu ra $p(s',r\mid s,a)$;
  - khối 3 chia hai ô "Lợi tức" (đầu ra $G_t$) và "Giá trị" (đầu ra $v_\pi,q_\pi$), nối bằng một mũi tên trong;
  - khối 4 "Phần thưởng đúng ý".
- **Nhãn trên mũi tên, mỗi nhãn ≤ 5 âm tiết (không tính số đếm), nêu chỗ thiếu đã mở khối sau:**
  - 1 → 2: "quan sát không đủ";
  - 2 → 3: "tổng có thể vô hạn";
  - Lợi tức → Giá trị: "lợi tức ngẫu nhiên";
  - 3 → 4: "thưởng có thể lệch".
- **Hiện dần 1:** dưới mỗi ô hiện một thẻ điều kiện:
  - "biểu diễn Markov" dưới khối 2;
  - "$\gamma<1$ hoặc lượt dừng" dưới Lợi tức;
  - "chính sách cố định" dưới Giá trị;
  - "thưởng đúng ý" dưới khối 4.
- **Hiện dần 2:** một ngoặc ôm ba thẻ đầu ghi "giá trị xác định"; một ngoặc dưới thẻ cuối ghi "đo đúng mục tiêu".

**Đề xuất mặt trang**
- Hộp "**Câu hỏi:** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?" (22 âm tiết, giữ nguyên câu của mở đầu).
- Hình trên.
- "**Kết luận:** ba điều kiện đầu cho giá trị xác định, điều kiện cuối cho giá trị đúng ý." (khoảng 19 âm tiết)
- Tổng khoảng 48/60.

Sinh viên khi đó kể lại được cả hai chiều: chỗ thiếu nào mở khối nào, và điều kiện nào lấp chỗ thiếu đó.

Gộp hai trang thì dư một trang, dùng để tách bảng ở dưới. Deck vẫn 70 trang.

### `L02-7-03`: tách thành hai trang "Bảng tổng kết", thêm cột "Dùng" và "Giới hạn"

**Vấn đề** (tiêu chí "Bảng phương pháp và giới hạn" và "Liên kết ví dụ–toán")
- **Thiếu cột.** Không có cột "Giới hạn" và "Dữ liệu dùng" như luật cố định đòi.
- **Thiếu hàng.** Không có hàng mẫu chuyển. Hàm động lực bị gộp mất vào hàng Markov.
- **Hàng 1 dễ đọc lệch:**
  - cột công thức ghi định nghĩa tính Markov, không phải kết quả;
  - giả thiết "tập hữu hạn" chỉ là giả thiết kỹ thuật;
  - kết quả quan trọng (quan sát đầy đủ thì có tính Markov) không có.
- **Hàng 4 thiếu vế trái** ($v_\pi+\frac{b}{1-\gamma}$). Bài học thật của hàng này là khi lượt có kết thúc thì thứ tự giữa các chính sách có thể đổi, nhưng ý đó không có.
- **Hàng 5 không có $F$.**
- **Không có trực giác cho hàng nào** (tiêu chí "Cân bằng trực giác–chứng minh").

**Đề xuất.** Công thức trong ô bảng không tính vào số đếm. Vì vậy có thể dùng công thức để cho mỗi ký hiệu một nghĩa và để chứa luôn ý tưởng chứng minh. Mỗi hàng hiện dần, và giới hạn của hàng trước mở hàng sau.

**`L02-7-02` mới, "Bảng tổng kết: mô tả và lợi tức".** Câu nối: "Mỗi giới hạn mở hàng kế tiếp."

| Kết quả | Công thức | Dùng | Đúng khi | Giới hạn |
|---|---|---|---|---|
| Mẫu chuyển | $(S_t,A_t,R_{t+1},S_{t+1})$ | $t$ | tách kết thúc, cắt lượt | giữ gì của quá khứ |
| Tính Markov: cùng biểu diễn, cùng dự báo | $p(s',r\mid s,a)$ | $X_t=f(H_t)$ | quan sát đầy đủ | tổng có thể vô hạn |
| Lợi tức chiết khấu | $G_t=R_{t+1}+\gamma G_{t+1}$, $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ | $R_{t+1}$, $\gamma$ | $\gamma<1$ hoặc lượt dừng | $G_t$ ngẫu nhiên |

Ước tính khoảng 56/60.

**`L02-7-03` mới, "Bảng tổng kết: giá trị và phần thưởng".** Câu nối: "Giá trị và hai cách sửa phần thưởng."

| Kết quả | Công thức | Dùng | Đúng khi | Giới hạn |
|---|---|---|---|---|
| Giá trị | $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$; $q_\pi$ ấn định $A_t=a$ | $p,\pi,\gamma$ | chính sách cố định | đo theo thưởng đã cho |
| Cộng hằng số | $G'_0=G_0+b\sum_{k<T}\gamma^k$ | $R'=R+b$ | lượt không kết thúc | có kết thúc: thứ tự có thể đổi |
| Định hình theo thế năng | $\sum_k\gamma^kF_{k+1}=-\Phi(S_0)$ ⇒ $v'_\pi=v_\pi-\Phi$ | $R'=R+F$, $F=\gamma\Phi(s')-\Phi(s)$ | $\Phi=0$ khi kết thúc | không sửa thưởng gốc sai ý |

Ước tính khoảng 57/60.

Hai công thức trên làm luôn việc của dòng chứng minh:
- $G'_0=G_0+b\sum_{k<T}\gamma^k$ cho thấy lượng cộng thêm phụ thuộc $T$. Đó chính là giới hạn của hàng cộng hằng số.
- $\sum_k\gamma^kF_{k+1}=-\Phi(S_0)$ là tổng co lại. Lượng trừ chỉ phụ thuộc trạng thái đầu, nên mọi chính sách bị trừ như nhau.

Giới hạn còn lại, rằng chưa có cách tính $v_\pi$ chung cho mọi chính sách, nằm ở dòng Bài 03 của `L02-7-06`. Bảng không nêu tên bài sau.

Các số đếm trên là ước tính tay; cần đếm lại bằng `dem_mat_do.py`.

### `L02-7-04` Câu hỏi tự kiểm tra

**Vấn đề** (tiêu chí "Câu hỏi tự kiểm tra")
- **Câu 3** ("khác ở đâu") chỉ hỏi nhắc lại.
- **Câu 4** là câu vận dụng duy nhất nhưng thiếu mục tiêu của người thiết kế. Không biết mục tiêu thì không xét được phần thưởng có lệch hay không. "Điều hòa" làm tác tử cũng khó hiểu.
- **Câu nối** "Kiểm tra lại năm khái niệm." không khớp với bốn câu hỏi.

**Đề xuất**
- Bỏ câu nối.
- Dòng mở: "**Câu hỏi:** nêu kết quả đã dùng."
- Câu 1 và câu 2 giữ nguyên. Câu 1 kiểm giả thiết quan sát đầy đủ; câu 2 kiểm giả thiết $\gamma<1$.
- Câu 3 đổi thành câu phân biệt: "Đổi hành động đầu có lợi không: xem $v_\pi$ hay $q_\pi$?"
- Câu 4 đổi thành câu vận dụng có mục tiêu: "Bộ điều khiển điều hòa được thưởng mỗi lần bật máy, muốn phòng mát đều: nó học gì?"
  - Câu trả lời mong đợi: bật tắt liên tục, tức một vòng thưởng dương. Sửa bằng cách đặt thưởng theo nhiệt độ phòng, hoặc dùng thưởng dạng hiệu thế năng.
- Ước tính khoảng 58/60.

### `L02-7-05` Bài tập về nhà
Bài 02.21 đã chữa trên lớp (`L02-6-11`, `L02-6-12`) nhưng vẫn nằm trong danh sách mạch 6 mà không ghi chú gì. Sinh viên có thể làm lại bài đó. Nên ghi "02.21 (đã chữa)", khoảng 2 âm tiết, trang vẫn trong trần.

### `L02-7-06` Tài liệu tham khảo
Đạt. Dòng sang Bài 03 khép được giới hạn của hàng "Giá trị" (cách tính dựa vào cấu trúc riêng của từng chính sách).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba câu hỏi để chốt cách sửa:

1. TB2/TB32 có buộc sơ đồ neo cuối *chỉ* ghi tên khối không?
   - Nếu có: giữ `L02-7-01` như cũ, đặt hình có nhãn chỗ thiếu và thẻ điều kiện ở `L02-7-02`, và tách bảng sang một trang thêm. Deck thành 71/72 trang.
2. Bảng 5 cột ở trên ("Kết quả | Công thức | Dùng | Đúng khi | Giới hạn") gộp cột của `CLAUDE.md` ("Kết quả | Giả thiết không được bỏ | Công thức") với cột của luật cố định (quy tắc, dữ liệu dùng, bảo đảm, giới hạn). Tác giả có chấp nhận cách gộp này không?
3. Nếu thêm vào hàng "Giá trị" giới hạn "tính tay nhờ cấu trúc riêng của chính sách" (không nêu tên Bài 03), điều đó có trái NT-RL-9 không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | 7: trang nêu được việc của mạch (trả lời câu hỏi trung tâm), nhưng sơ đồ chỉ có tên khối và các điều kiện không kèm hệ quả, nên không thấy vì sao cần từng khối và từng điều kiện (`L02-7-01`, `L02-7-02`). |
| Trả lời câu hỏi trung tâm | 8 | 8: câu trả lời định tính, có điều kiện, khớp câu hỏi ở `L02-1-07`; nhưng không tách "xác định" với "đúng ý", thiếu phần thưởng bị chặn, và gạch đầu dòng Markov chưa nói được hệ quả. |
| Mạch dẫn dắt | 7 | 7: các trang của mạch đúng, nhưng chữ "năm" chỉ những thứ khác nhau ở `L02-7-01`, `L02-7-03`, `L02-7-04`, và trình tự NT-RL-14 lệch ở `L02-1-07`, mạch 5 và phần thế năng của mạch 6. |
| Bảng phương pháp và giới hạn | 7 | 7: bảng thiếu cột "Giới hạn" và "Dùng", thiếu hàng mẫu chuyển, hàm động lực; hàng cộng hằng số thiếu vế trái. |
| Liên kết ví dụ–toán | 7 | 7: $f$, $h$, $\gamma$, $b$, $\Phi$, $v'_\pi$, $q_\pi$ trên `L02-7-03` không có nghĩa trên trang, nên không kể lại được mỗi số hạng làm gì. |
| Cân bằng trực giác–chứng minh | 7 | 7: bảng chỉ có kết quả; không hàng nào kèm trực giác hay dòng chứng minh (tổng chiết khấu của $b$, tổng co lại của $F$). |
| Câu hỏi tự kiểm tra | 8 | 8: có câu khái niệm kiểm giả thiết (câu 1, 2), nhưng câu 3 chỉ nhắc lại và câu vận dụng duy nhất thiếu mục tiêu của người thiết kế. |
