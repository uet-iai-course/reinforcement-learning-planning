# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 16 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10, L02-01-01, L02-01-06, L02-01-03, L02-01-04, L02-01-02, L02-02-08).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Bài 02, mạch 1 "Mở đầu" (`L02-1-01` … `L02-1-10`)

Mục "hình" của storyboard chỉ ghi tên tệp (`racing-mdp.svg`, `chapter-structure-slide.svg`) và không mô tả nội dung hình. Khi kể lại, tôi giả định `racing-mdp.svg` đúng như lời mô tả hình trong ghi chú: ba nút, mỗi cạnh ghi hành động, xác suất và phần thưởng. Với `chapter-structure-slide.svg`, storyboard không cho biết hình có những khối và nhãn nào, nên tôi không giả định gì.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Ở Bài 01, giá trị một thế cờ Tic-tac-toe tính được nhờ hai điều kiện: người chơi thấy cả bàn cờ, và ván dừng sau tối đa năm nước (`L02-1-05`). Xe đua phá cả hai điều kiện: người lái có khi chỉ thấy đèn báo, và nếu lái chậm mãi thì lượt không dừng, tổng phần thưởng sau $n$ bước là $n$ (`L02-1-05`, `L02-1-10`). Vì vậy bài hỏi phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị (`L02-1-07`). Mạch đi từ bảng so sánh ván cờ và xe đua, qua đồ thị xe đua, tới câu hỏi trung tâm, hai ứng dụng và một câu hỏi kiểm tra.

Những chỗ tôi kể lại được nhưng không có căn cứ trên trang:

- **Vì sao "thấy cả bàn" là điều kiện để có giá trị:** không rút ra được từ trang chiếu (`L02-1-05`). Hàng "Thấy" chỉ ghi cái được thấy, không ghi điều kiện này dùng vào việc gì. Muốn biết đó là "giá trị ghi được theo thế cờ" (Mệnh đề 01.14) thì phải nhớ Bài 01. Trang `L02-1-02` cũng không nhắc lại ý này.
- **"Đèn báo" báo gì, và vì sao chỉ thấy đèn báo là không đủ:** không rút ra được từ trang chiếu (`L02-1-05`, `L02-1-06`). Trên mặt trang và trên đồ thị dự kiến đều không có đèn. Sinh viên không biết đèn tắt cả ở Mát lẫn Nóng, nên không thấy được thông tin nào bị mất.
- **Bài sẽ trả lời câu hỏi bằng những bước nào, và bước nào ứng với điều kiện nào:** không rút ra được từ trang chiếu (`L02-1-04`, `L02-1-07`). Danh sách mạch ở `L02-1-04` chỉ là tên mạch. Ghi chú có đoạn "bốn việc cần làm" và đoạn giải thích mũi tên phụ thuộc, nhưng cả hai không lên mặt trang. Storyboard cũng không nói sơ đồ neo có ghi chúng hay không. Điều duy nhất nối sang mạch sau là dòng "Cần ghi từng bước của xe." ở `L02-1-10`.

### 2. Phương pháp hoặc thuật toán

Mạch này không có thuật toán, đúng với một bài khái niệm. Thứ gần nhất với một "phương pháp" là cách đặc tả một tương tác bằng trạng thái, hành động, phần thưởng và cách dừng. Cách này xuất hiện ở đồ thị xe đua (`L02-1-06`), ở bài toán tồn kho (`L02-1-08`) và ở giao diện `step` (`L02-1-09`).

- **Ý tưởng trong một câu:** ghi lại người ra quyết định thấy gì, chọn gì, được thưởng gì, và khi nào tương tác dừng. Tôi kể được ý này từ `L02-1-08` và `L02-1-09`.
- **Làm gì, kể từng bước:**
  - Với tồn kho: trạng thái là hàng tồn buổi tối, hành động là lượng hàng đặt, phần thưởng là doanh thu trừ chi phí, và bài toán không có ngày cuối.
  - Với thư viện mô phỏng: hàm `step(a)` nhận hành động, trả quan sát, phần thưởng và hai cờ dừng. Cờ thứ nhất bật khi vào trạng thái kết thúc, cờ thứ hai bật khi bị cắt.
  - Tôi kể được cả hai. Tuy vậy, chuỗi sự kiện trong một ngày của kho (tối đặt hàng, sáng hàng về, trong ngày có nhu cầu ngẫu nhiên, tối có tồn mới) không có trên trang. Sinh viên chỉ thấy bốn nhãn rời.
- **Vì sao cách đặc tả giải được vấn đề:** không rút ra được từ trang chiếu (`L02-1-08`, `L02-1-09`). Hai trang không nói ứng dụng nào giữ hay phá điều kiện "Thấy" và "Dừng" của `L02-1-05`. Ví dụ, không có câu nào nói hàng tồn tối nay đủ để dự báo tối mai vì nhu cầu độc lập giữa các ngày. Cũng không có câu nào nói "bị cắt" khác "kết thúc" ở chỗ nào và vì sao điều đó quan trọng với lợi tức.
- **Khác cách làm trước ở đâu:** Tic-tac-toe chỉ có một kiểu dừng. Gymnasium tách hai kiểu dừng. Tôi nói được sự khác biệt này, nhưng vì sao phải tách thì không rút ra được từ trang chiếu (`L02-1-09`).
- **Nguồn của ứng dụng:** không có trên mặt trang. `L02-1-08` không ghi Szepesvári (2010). `L02-1-09` không ghi cả tên Gymnasium lẫn phiên bản 1.4.0.

### 3. Công thức chính

- **$G_t=R_{t+1}+\dots+R_T$ (`L02-1-02`):** lợi tức là tổng các phần thưởng từ bước sau $t$ tới lúc kết thúc $T$; giá trị là kỳ vọng của tổng đó. Ở `L02-1-10`, tôi nối được công thức với ví dụ: lái chậm mãi thì mỗi bước được 1, nên tổng sau $n$ bước là $n$. Như vậy khi không có $T$, tổng không dừng ở một số nào. Muốn nối được, đồ thị phải ghi thưởng 1 trên vòng Mát–chậm, mà điều này không rút ra được từ storyboard vì storyboard không mô tả hình. Trang cũng không ghi ra rằng $T$ là thứ biến mất trong trường hợp này.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$ (`L02-1-02`):** kỳ vọng của một tổng bằng tổng các kỳ vọng. Trang không nói công thức này sẽ dùng vào việc gì, nên tôi không rút ra được từ trang chiếu (`L02-1-02`).
- **$\sum_k\gamma^k=1/(1-\gamma)$ với $0\le\gamma<1$ (`L02-1-02`):** tổng vô hạn của các lũy thừa vẫn hữu hạn khi $\gamma<1$. Ký hiệu $\gamma$ chưa có nghĩa trên trang, và không trang nào của mạch nối chuỗi này với tổng "$n$ sau $n$ bước". Ý "chuỗi này sẽ cứu tổng vô hạn" không rút ra được từ trang chiếu (`L02-1-02`, `L02-1-10`).

---

## Kiểm trình tự học phần (NT-RL-14) cho mạch 1

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Mạch 1 không hứa listing hay chạy tay. Bìa và mục tiêu chỉ nêu khái niệm. |
| Mở đầu có bài toán, ví dụ chung (xe đua), ứng dụng có nguồn | **Lệch một phần** | Có bài toán (`L02-1-05`), ví dụ (`L02-1-06`) và hai ứng dụng (`L02-1-08`, `L02-1-09`), nhưng **nguồn không ở mặt trang**. Nguồn chỉ có trong bảng ánh xạ của storyboard. `L02-1-09` không ghi cả tên Gymnasium. Đây là điểm trừ "Mạch dẫn dắt". |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp dụng trực tiếp | Mạch 1 phải giao "vấn đề" cho từng mạch khái niệm, nhưng hiện chỉ giao cho mạch 2 (`L02-1-10`). "Thấy" (mạch 3) và "Dừng" (mạch 2 và 4) không được nối với mạch nào trên mặt trang. Xem điểm trừ D3. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt về hình thức | `L02-1-10` có câu hỏi, nhưng đáp án (B) đọc thẳng được từ hàng "Dừng: có thể không dừng" của `L02-1-05`. Câu hỏi chỉ kiểm nhắc lại, không kiểm vận dụng. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Không áp dụng cho mạch 1 | Theo phần chung, bài tập nằm ở `L02-6-11` và `L02-6-12`. |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt | `L02-1-02` nhắc tính tuyến tính của kỳ vọng và chuỗi hình học, không nhắc hệ thức một bước của Mệnh đề 01.16. |

---

## Phân tích từng trang và đề xuất

Thứ tự dưới đây theo mức ưu tiên sửa. Các đề xuất không thêm trang. Mạch vẫn 10 trang và deck vẫn 70 trên trần 72. Số âm tiết là ước lượng, cần đếm lại bằng `dem_mat_do.py`.

### Ưu tiên 1: những chỗ sinh viên không tự kể lại được

**`L02-1-05`: nói rõ mỗi điều kiện dùng vào việc gì, và dùng cùng chữ với luận điểm ở bìa.** Bảng hiện chỉ cho biết điều kiện bị phá, không cho biết vì sao điều kiện đó cần cho giá trị. Đề xuất:

- câu nối "Bài 01 dựa vào hai điều kiện."
- bảng

  | | Tic-tac-toe | Xe đua |
  |---|---|---|
  | Thấy đủ, nên giá trị ghi theo thế cờ | cả bàn cờ | chỉ đèn quá nhiệt |
  | Dừng, nên lợi tức hữu hạn | sau ≤ 5 nước | có thể không dừng |

Ước lượng khoảng 38 âm tiết, dưới trần 40. Hai cụm "thấy đủ" và "lợi tức hữu hạn" lặp lại đúng luận điểm ở bìa `L02-1-01` ("Trạng thái đủ thông tin và lợi tức hữu hạn…"). Nhờ đó sinh viên thấy bìa là câu trả lời cho bảng này.

**`L02-1-06`: đưa vào đồ thị sự đánh đổi của ví dụ và cả hai điều kiện.** Câu "Đồ thị chuyển ghi đủ luật của xe đua." không cho biết ví dụ thú vị ở đâu. Hình dự kiến nên có:

- Ba nút ghi đủ tên: "Mát (M)", "Nóng (N)", "Quá nhiệt (Q)". Nút Q viền đôi, kèm nhãn "kết thúc".
- Mỗi cạnh ghi theo một dạng thống nhất, ví dụ "nh · ½ · +2". Một hộp chú giải ghi "hành động · xác suất · phần thưởng".
- Cạnh chậm và cạnh nhanh khác màu, và vẫn có chữ "ch", "nh" trên cạnh (NT25).
- **Biểu tượng đèn báo cạnh mỗi nút: tắt ở M, tắt ở N, sáng ở Q.** Sinh viên nhìn thấy ngay M và N có cùng tín hiệu, tức hàng "Thấy" của `L02-1-05` được vẽ ra.
- Vòng M–chậm tô đậm, ghi "+1 mỗi bước, không dừng". Đây là hàng "Dừng" được vẽ ra.

Mặt trang:

- câu nối "Lái nhanh được 2 thay vì 1 nhưng có thể sang Nóng."
- "**Ký hiệu:** ch chậm, nh nhanh." Tên trạng thái đã ở trong nút.

Ước lượng khoảng 27 âm tiết tính cả hộp chú giải, dưới trần 30.

**`L02-1-04`: mô tả sơ đồ neo trong storyboard và cho nó mang kế hoạch của bài.** Mỗi khối mạch 2–6 nên có một nhãn việc ≤ 5 âm tiết, để nhãn không bị tính vào số đếm: "ghi từng bước" → "đủ để dự báo" → "tổng hữu hạn" → "lấy kỳ vọng" → "thưởng đúng ý". Mũi tên phụ thuộc nối các khối. Sinh viên đọc được kế hoạch trả lời câu hỏi trung tâm mà không thêm chữ lên trang. Cùng hình này quay lại ở `L02-7-01`, nên lời kể đầu bài và lời kể cuối bài khép lại với nhau.

**`L02-1-08`: vẽ một ngày của kho, nói nó giữ hay phá điều kiện nào, và ghi nguồn.**

- Hình đề xuất là một dòng thời gian: "tồn tối nay (s)" → "đặt hàng (a)" → "hàng về sáng" → "nhu cầu ngẫu nhiên" → "tồn tối mai (s′)". Một nhánh "doanh thu − chi phí" là phần thưởng. Cuối dòng là mũi tên "…" sang ngày sau.
- câu nối "Đặc tả của xe đua dùng được cho kho hàng."
- "Nhu cầu độc lập, nên hàng tồn đủ để dự báo."
- "Không có ngày cuối. (Szepesvári 2010)"

Ước lượng khoảng 27 âm tiết, dưới trần 30. Bốn dòng danh sách hiện có thành các nhãn trên hình.

**`L02-1-09`: vẽ lời gọi `step` và đặt nó cạnh xe đua, ghi tên thư viện cùng phiên bản.**

- Hình đề xuất: hộp "môi trường" nhận mũi tên `step(a)` và trả ra bốn mũi tên "quan sát", "phần thưởng", `terminated`, `truncated`.
- Dưới mỗi đầu ra là ô tương ứng của xe đua: "mức nhiệt", "1, 2, −10", "vào Q", "hết số bước".
- Ở góc có phác hình CartPole, nhãn "cắt sau 500 bước".
- câu nối "Thư viện Gymnasium dùng cùng khuôn với xe đua."
- "**Lưu ý:** bị cắt chưa phải trạng thái kết thúc."
- "(tài liệu Gymnasium 1.4.0)"

Ước lượng khoảng 25 âm tiết. Dòng "Lưu ý:" nêu đúng lý do trang này tồn tại, và chuẩn bị cho câu hỏi ở `L02-2-07`.

### Ưu tiên 2: dẫn dắt

**Đổi thứ tự thành `1-05` → `1-06` → `1-08` → `1-09` → `1-07` → `1-10`.** Có ba lý do:

- Câu nối "Đặc tả này…" ở `L02-1-08` đang chỉ ngược về đồ thị cách hai trang, qua trang câu hỏi trung tâm. Khi đổi thứ tự, đồ thị đứng ngay trước.
- Câu hỏi trung tâm nói về "một tương tác". Đặt sau ba tương tác (xe đua, kho, mô phỏng) thì việc khái quát hóa có cơ sở.
- Hiện từ `L02-1-09` (Gymnasium) nhảy về xe đua ở `L02-1-10` mà không có lý do. Sau khi đổi, câu hỏi trung tâm dẫn thẳng sang câu kiểm tra trên ví dụ chung.

Thứ tự mới vẫn giữ bài toán → ví dụ → ứng dụng, và câu hỏi trung tâm vẫn đứng sau ví dụ (TB20).

**`L02-1-10`: thay câu hỏi nhắc lại bằng câu hỏi phải đọc đồ thị.**

- Tiêu đề: "Câu hỏi: khi nào lượt xe đua không dừng"
- "**Câu hỏi:** Cách lái nào làm lượt không bao giờ dừng?"
- "(A) luôn nhanh · (B) luôn chậm · (C) chậm chỉ ở Nóng" (đọc là: nhanh ở Mát, chậm ở Nóng)
- "**Lời giải:** (B), (C); tổng của (B) là $n$ sau $n$ bước." (fragment)
- "Cần ghi từng bước của xe." (fragment)

Ước lượng khoảng 40 âm tiết, đúng trần, nên cần đếm lại. Nếu vượt trần, rút ngắn câu hỏi thay vì bỏ dòng cuối, vì dòng cuối nối sang mạch 2. Câu hỏi này kiểm ba điều:

- Sinh viên đọc được rằng lượt dừng chỉ khi lái nhanh ở Nóng.
- Phương án (A) bắt lỗi nghĩ "lái nhanh được thưởng lớn thì tổng lớn vô hạn". Thực ra luôn nhanh thì xe chắc chắn sẽ quá nhiệt.
- Phương án (C) cho thấy không chỉ một cách lái làm lượt không dừng.

### Ưu tiên 3: tinh chỉnh

- **`L02-1-02`:** gắn mục đích cho dòng nhắc lại, ví dụ "**Nhắc lại:** kỳ vọng tuyến tính, chuỗi hình học (cho tổng có vô hạn số hạng):". Thêm khoảng 5 âm tiết, tổng khoảng 34, dưới trần 40. Khi đó $\gamma$ không còn là ký hiệu treo, và sinh viên biết chuỗi này cứu "tổng $n$ sau $n$ bước".
- **`L02-1-07`:** câu nối "Cả hai điều kiện đều bị phá." lặp lại `L02-1-05`. Nếu đổi thứ tự như trên, nên bỏ câu này để trang chỉ còn hộp "Câu hỏi:" như NT11 mô tả. Nếu cần giữ một câu nối, có thể dùng "Xe đua, kho hàng, mô phỏng có chung một khuôn." để nối ba ứng dụng với câu hỏi.
- **`L02-1-03`:** số đếm 48 lệch với con số 50 ghi ở phần chung (mục 1, "Cộng dòng mở 7 âm tiết: 50 ≤ 60"). Cần thống nhất.
- **`L02-1-06`:** M, N, Q viết chữ thường ở trang này nhưng viết $\mathrm M$ bằng KaTeX từ mạch 2. Nên ghi trong storyboard rằng đây là chủ ý, để người dựng không sửa nhầm.

---

## Các điểm trừ theo tiêu chí

| Mã | Trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|---|
| D1 | `L02-1-08`, `L02-1-09` | Mạch dẫn dắt | Ứng dụng không ghi nguồn trên mặt trang. `L02-1-09` không ghi cả tên Gymnasium. Lệch NT-RL-14 ("ứng dụng thực tế có nguồn"). | Ghi chú thích nguồn ngắn trên mặt trang (mục ưu tiên 1). |
| D2 | `L02-1-07` → `L02-1-08`; `L02-1-09` → `L02-1-10` | Mạch dẫn dắt | Hai chỗ chuyển thiếu lý do: "Đặc tả này" chỉ ngược qua trang câu hỏi, và từ Gymnasium quay về xe đua. | Đổi thứ tự (ưu tiên 2). |
| D3 | `L02-1-04`, `L02-1-05` | Ý đồ của mạch; Từ lý thuyết đến thuật toán | Không thấy vì sao mỗi điều kiện cần cho giá trị, và không thấy điều kiện nào được mạch nào xử lý. | Thêm cột lý do vào bảng ở `1-05`; thêm nhãn việc vào sơ đồ neo ở `1-04`. |
| D4 | `L02-1-05`, `L02-1-06` | Hiểu trực quan; Cân bằng trực giác–chứng minh | Ý "đèn báo không đủ" chỉ được khẳng định, không có lý do hay hình. | Thêm biểu tượng đèn tắt, tắt, sáng trên đồ thị. |
| D5 | `L02-1-08`, `L02-1-09` | Trực quan hóa; Hiểu trực quan | Hai quá trình (một ngày của kho, lời gọi `step`) chỉ được viết bằng chữ, và không nối với hai điều kiện. | Vẽ dòng thời gian và hình vòng `step`, mỗi hình kèm một dòng "Thấy" hoặc "Dừng". |
| D6 | `L02-1-06` | Trực quan hóa | Storyboard không mô tả hình. Đồ thị thiếu chú giải nhãn cạnh và thiếu sự đánh đổi nhanh/chậm. | Mô tả hình trong storyboard; thêm hộp chú giải, màu kèm chữ và câu nối nói sự đánh đổi. |
| D7 | `L02-1-02`, `L02-1-10` | Liên kết ví dụ–toán | $\gamma$ và chuỗi hình học chưa có nghĩa trên trang. Trang không nói vì sao $G_t$ hỏng khi không có $T$. | Gắn mục đích cho dòng nhắc lại; dòng lời giải của câu hỏi mới nêu "tổng $n$ sau $n$ bước". |
| D8 | `L02-1-10` | Mạch dẫn dắt | Câu hỏi chỉ kiểm nhắc lại: đáp án đọc thẳng từ bảng ở `1-05`. | Thay bằng câu hỏi đọc đồ thị ba phương án (ưu tiên 2). |

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.

1. **Tiêu chí "Hiểu trực quan thuật toán" cho mạch mở đầu của một bài không có thuật toán.** Ở báo cáo này tôi chấm tiêu chí đó trên "phương pháp đặc tả" mà các ứng dụng minh họa. Nếu tác giả muốn bỏ qua tiêu chí này cho mạch 1, hoặc thay bằng tiêu chí khác, xin cho biết.
2. **Trang `L02-1-07` có được giữ câu nối không?** NT11 nói trang "Vấn đề trung tâm" "chỉ có một hộp Câu hỏi:", còn quy ước câu nối không xếp trang này vào trang khung. Tôi đề xuất bỏ câu nối, nhưng chưa trừ điểm vì luật chưa rõ.
3. **Kế hoạch trả lời của bài** (bốn việc trong ghi chú mục 1) không được đặt trên `L02-1-07` (NT11) và cũng không được đặt trên trang tiêu đề mạch (NT-RL-18). Chỗ hợp lệ duy nhất là nhãn của sơ đồ neo ở `L02-1-04`. Tôi đã đề xuất làm vậy. Nếu sơ đồ neo của học phần có khuôn cố định không cho thêm nhãn việc, xin cho biết có chỗ nào khác được phép không.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: sinh viên thấy xe đua phá hai điều kiện và vì thế cần một cách mô tả mới, nhưng muốn hiểu vì sao "thấy đủ" cần cho giá trị thì phải nhớ Mệnh đề 01.14 (`L02-1-05`), và kế hoạch của bài không có trên trang (`L02-1-04`). |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các thành phần đặc tả của kho hàng và của `step`, nhưng không nói được vì sao chúng giữ hay phá điều kiện "Thấy" và "Dừng"; riêng "Không có ngày cuối" nối được với "Dừng" (`L02-1-08`, `L02-1-09`). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự bài toán → ví dụ → ứng dụng đúng, nhưng có hai chỗ chuyển thiếu lý do, nguồn ứng dụng không ở mặt trang, và câu hỏi cuối mạch chỉ kiểm nhắc lại (D1, D2, D8). |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: bảng và đồ thị mang ví dụ, nhưng điều kiện "Thấy" (đèn báo) không được vẽ, đồ thị chưa có chú giải nhãn cạnh, và hai quá trình ở `L02-1-08`, `L02-1-09` viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $G_t$ nối được với "tổng $n$ sau $n$ bước" của vòng Mát–chậm, nhưng $\gamma$ và chuỗi hình học ở `L02-1-02` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: khẳng định "lượt có thể không dừng" có lý do bằng ví dụ, nhưng khẳng định "đèn báo không đủ" không có lý do hay hình (`L02-1-05`, `L02-1-06`). |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: thấy được nhu cầu ghi từng bước dẫn sang mạch 2, nhưng hai điều kiện bị phá chưa được nối với mạch 3 và mạch 4 xử lý chúng. |
