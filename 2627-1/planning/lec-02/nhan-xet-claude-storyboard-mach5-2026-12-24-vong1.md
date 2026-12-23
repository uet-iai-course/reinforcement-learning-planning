# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 21 trang (L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-08, L02-5-07, L02-5-09, L02-5-10, L02-5-11, L02-5-00, L02-04-00, L02-05-05, L02-1-02, L02-4-01, L02-04-01, L02-04-03, L02-04-07, L02-05-13, L02-05-17).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo rà soát storyboard: Bài 02, Mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động"

Tệp đã đọc: `storyboard-mach.md` (mạch 5, `L02-5-00` … `L02-5-11`), `storyboard-chung.md`, và `ghi-chu.md` mục 1.1 và 5. Phần kể lại dưới đây chỉ dùng mục "Mặt trang" và hình dự kiến.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Ở mạch 4, mỗi quỹ đạo của xe đua đã có một lợi tức hữu hạn. Nhưng `L02-5-01` cho thấy cùng một cách lái, "nhanh ở Mát, chậm ở Nóng", có thể cho lợi tức gần 4 hoặc gần 3, còn "luôn chậm" luôn cho 2. Vì vậy muốn so hai cách lái thì phải gắn cho mỗi cách lái một con số duy nhất. Mạch đi theo thứ tự: cố định cách lái thành chính sách theo trạng thái (`L02-5-02`), thấy chính sách cùng luật môi trường cho xác suất của từng đoạn quỹ đạo (`L02-5-03`), lấy kỳ vọng của lợi tức thành $v_\pi$ (`L02-5-04` … `L02-5-06`), ấn định hành động đầu thành $q_\pi$ (`L02-5-07`, `L02-5-08`), rồi tách hai việc dự đoán và điều khiển (`L02-5-10`).

Chỗ không kể lại được:
- **Không rút ra được từ trang chiếu (`L02-5-01`):** hai dòng 2 và 3 cùng ghi "nhanh ở Mát, chậm ở Nóng". Trang không nói diễn biến nào cho dãy $2,2,2,\dots$ và diễn biến nào cho $2,1,1,\dots$. Trang cũng không có đường tính "gần 4" và "gần 3".

### 2. Các phương pháp tính

Bài không có thuật toán. Các phương pháp ở đây là bốn cách tính xuất hiện trên trang.

**(a) Xác suất của một đoạn quỹ đạo (`L02-5-03`).**
- *Ý tưởng:* nhân xen kẽ xác suất tác tử chọn hành động với xác suất môi trường phản hồi.
- *Các bước:* ở Mát, $\pi_1$ chọn nhanh chắc chắn (1). Môi trường đưa xe sang Nóng với xác suất một nửa và thưởng 2 (½). Ở Nóng, $\pi_1$ chọn chậm chắc chắn (1). Môi trường đưa xe về Mát với xác suất một nửa và thưởng 1 (½). Tích bằng ¼.
- *Vì sao giải được vấn đề:* khi có xác suất cho từng quỹ đạo thì "nhiều lợi tức" trở thành một phân phối, và từ đó lấy được trung bình.
- *Khác mạch trước:* mạch 4 tính lợi tức của một quỹ đạo, còn ở đây quỹ đạo có trọng số.
- **Không rút ra được từ trang chiếu (`L02-5-03` → `L02-5-05`):** con số ¼ không được dùng lại ở đâu. Cách tính $v_{\pi_1}$ ở `L02-5-05` đi theo đường khác, qua xác suất ở Mát theo từng bước. Sinh viên không biết hai trang nối nhau thế nào.

**(b) Tính $v_{\pi_1}$ bằng bảng theo bước (`L02-5-05`, `L02-5-06`).**
- *Ý tưởng:* thay vì liệt kê quỹ đạo, tính phần thưởng trung bình ở mỗi bước, nhân trọng số rồi cộng.
- *Các bước:* (i) ở bước 0 xe ở Mát nên thưởng 2. (ii) Từ bước 1, xe ở Mát hay Nóng với xác suất một nửa mỗi bên. (iii) Vì vậy phần thưởng trung bình mỗi bước là 1,5. (iv) Nhân với trọng số 1, ½, ¼, … rồi cộng được 3,5. Từ Nóng, chỉ phần thưởng đầu đổi thành 1, nên được 2,5.
- *Vì sao giải được vấn đề:* trang chỉ ghi "tính tuyến tính của kỳ vọng".
- **Không rút ra được từ trang chiếu (`L02-5-05`):**
  - Không có hệ thức $v_\pi(s)=\sum_k\gamma^k\,\mathbb E_\pi[R_{k+1}\mid S_0=s]$. Đây là bước biến định nghĩa ở `L02-5-04` thành cái bảng.
  - Không nói "trọng số" chính là $\gamma^k$.
  - Không nói vì sao xác suất ở Mát vẫn là ½ ở bước 2, 3, …. Câu "Bước sau ở Mát hay Nóng, mỗi bên một nửa" không nói điều này đúng *từ cả hai* trạng thái.
  - Không nói khi nào cách tính này dùng được. Sinh viên dễ nghĩ nó áp cho mọi chính sách, kể cả luôn nhanh.

**(c) Tính $q_{\pi_1}(\mathrm M,\mathrm{ch})$ (`L02-5-07`, `L02-5-08`).**
- *Ý tưởng:* ép hành động đầu là chậm, sau đó lái theo $\pi_1$, rồi tính như (b).
- *Các bước:* chậm cho thưởng 1 và giữ xe ở Mát. Bước sau $\pi_1$ chọn nhanh và cho thưởng 2 với trọng số ½. Từ đó trở đi thưởng trung bình 1,5 mỗi bước. Kết quả 2,75 nhỏ hơn 3,5.
- *Vì sao giải được vấn đề:* $v$ đã ngầm cố định hành động đầu theo chính sách. Muốn so chậm với nhanh thì phải cố định hành động đầu.
- *Khác (b):* chỉ khác ở hai bước đầu.
- **Không rút ra được từ trang chiếu:**
  - `L02-5-08`: thừa số ½ trong "$1{,}5\cdot\tfrac12$" đến từ đâu. Sinh viên phải tự đoán đó là $\tfrac14+\tfrac18+\cdots$.
  - `L02-5-07`: ký hiệu $\pi(s)$ trong $q_\pi(s,\pi(s))=v_\pi(s)$ chưa được định nghĩa ở đâu trên mặt trang. Chính sách tất định chỉ được gộp ở mục "Quyết định" của `L02-5-02`.

**(d) Mê cung (`L02-5-09`).**
- *Ý tưởng:* chính sách tất định trên môi trường tất định thì chỉ có một quỹ đạo, nên giá trị đọc ngay từ quỹ đạo đó.
- **Không rút ra được từ trang chiếu (`L02-5-09`):**
  - Vì sao giá trị bằng "trừ số bước". Trang thiếu hai dữ kiện: thưởng −1 mỗi bước và $\gamma=1$.
  - "Bài giảng gốc" là gì. Sinh viên học lần đầu chưa từng thấy bài giảng nào khác.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| $\pi(a\mid s)\ge0$, $\sum_a\pi(a\mid s)=1$ (`L02-5-02`) | Ở mỗi trạng thái, chính sách cho mỗi hành động một xác suất không âm. Các xác suất cộng lại bằng 1. | Không có số minh họa: $\pi_1$ chỉ được nêu bằng lời. $\mathcal A(s)$ dùng lại sau khoảng 11 trang mà không nhắc lại nghĩa. |
| $\Pr_\pi(\dots\mid S_0)=\pi\,p\,\pi\,p$ (`L02-5-03`) | Thừa số (1) là tác tử chọn, thừa số (2) là môi trường phản hồi. Tích của chúng là xác suất của đoạn quỹ đạo. Thay số ra ¼. | Không thấy xác suất này được dùng ở trang sau (xem 2a). |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L02-5-04`) | (1) lấy trung bình khi lái theo $\pi$, (2) của lợi tức, (3) xuất phát ở $s$. Thay số: luôn chậm cho 2. | Dòng thay số dùng $\pi_{\mathrm{ch}}$, chỉ có một quỹ đạo, nên phép lấy trung bình (1) không được minh họa. Vì sao viết $t$ trong định nghĩa nhưng lại tính với $S_0$ ở trang sau. |
| $v_{\pi_1}(\mathrm M)=2+1{,}5(\tfrac12+\tfrac14+\cdots)$ (`L02-5-05`) | 2 là thưởng bước đầu, 1,5 là thưởng trung bình mỗi bước sau, phần trong ngoặc là tổng trọng số. | Hệ thức tổng có trọng số và nguồn gốc của ½ không có trên trang (xem 2b). |
| $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (`L02-5-07`) | Như $v$, nhưng hành động đầu bị ấn định (1). | $q_\pi(s,\pi(s))=v_\pi(s)$: $\pi(s)$ chưa định nghĩa. |
| $q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot2+1{,}5\cdot\tfrac12$ (`L02-5-08`) | 1 là thưởng của bước chậm, 2 là thưởng của bước nhanh có trọng số ½, phần còn lại là đuôi. | Thừa số ½ cuối cùng. |

**Ưu tiên sửa trước** (theo các chỗ "không rút ra được"):
1. `L02-5-05`: hệ thức $\sum_k\gamma^k\mathbb E[R_{k+1}]$, lý do xác suất ở Mát giữ ½, và nối với ¼ của `L02-5-03`.
2. `L02-5-01`: diễn biến ứng với từng dòng và đường tính "gần 4", "gần 3".
3. `L02-5-07`: ký hiệu $\pi(s)$.
4. `L02-5-09`: dữ kiện của mê cung.
5. Giới hạn của cách tính (đặt ở `L02-5-06`).

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả ở mạch 5 |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing hay chạy tay, không có `data-thuat-toan`. |
| Mở đầu nêu bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Thuộc mạch 1 (`L02-1-05`, `-06`, `-08`, `-09`). Mạch 5 dùng đúng ví dụ chung với cùng tham số ($\gamma=\tfrac12$, bảng luật của Ví dụ 02.1). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch ở bốn chỗ**, ghi thành điểm trừ của Mạch dẫn dắt ở dưới. Chính sách: phát biểu (`L02-5-02`) đứng trước số. $v_\pi$: "Trực quan." đứng *sau* định nghĩa và sau dòng thay số (`L02-5-04`). $q_\pi$: không có trực giác hay số trước định nghĩa (`L02-5-07`). Vận dụng sang bài toán khác (`L02-5-09`) chỉ dùng $v$ nhưng lại đặt sau $q$. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (`L02-5-11`). Phương án nhiễu nhắm đúng hiểu nhầm $q$ với $v$. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Thuộc mạch 6 (`L02-6-11`, `L02-6-12`). Mạch 5 không cần. |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. `L02-5-05`, `-06`, `-08` dùng phân phối trạng thái và tổng có trọng số. `L02-5-11` cho −10 trực tiếp. Các đề xuất ở dưới cũng không dùng hệ thức một bước. |

---

## Góp ý theo trang

**`L02-5-01`: cho bảng tự nói lên vấn đề.**
- Gộp ô "nhanh ở Mát, chậm ở Nóng" cho dòng 2 và 3 (rowspan), rồi thêm cột "Diễn biến" với ba ô: "mọi lượt", "ở lại Mát mãi", "sang Nóng, ở lại Nóng".
- Ghi đường tính vào ô lợi tức (số không tính âm tiết): "$2\cdot2=4$" và "$2+\tfrac12\cdot2=3$".
- Ước số đếm sau sửa: khoảng 32/40.
- Lý do: sinh viên thấy ngay hai dòng là hai trường hợp cực của cùng một chính sách. Như vậy họ không lấy 3,5 là "trung bình của 4 và 3". Hai số này trùng nhau chỉ do tính đối xứng của $\pi_1$.

**`L02-5-02`: số trước, phát biểu sau.**
- Thay dòng "$\pi_1$: nhanh ở Mát, chậm ở Nóng." bằng một bảng nhỏ $\pi_1(a\mid s)$ đặt *trước* "Định nghĩa.". Hai dòng Mát, Nóng; hai cột chậm, nhanh; các ô 0, 1 / 1, 0. Có thể thêm một dòng chính sách ngẫu nhiên 0,7 / 0,3 lấy từ ghi chú.
- Sinh viên đọc được ngay "mỗi dòng cộng lại bằng 1". Đây là ví dụ có số đứng trước phát biểu.

**`L02-5-03`: hình cây hai bước (đề xuất hình chính của mạch).**
- Đặt hình cạnh công thức: cây xuất phát ở M dưới $\pi_1$.
  - Mỗi cạnh tác tử ghi "nhanh, 1" hoặc "chậm, 1" bằng màu `\tC`.
  - Mỗi cạnh môi trường ghi "½, thưởng 2" hoặc "½, thưởng 1".
  - Bốn lá ghi ¼. Tô lá M→N→M, ứng với dòng thay số ¼.
- Số đếm giữ 30 (nhãn ≤ 5 âm tiết, không tính).
- Hình phục vụ ba việc: (i) minh họa tích $\pi\,p\,\pi\,p$; (ii) là trực giác "trung bình theo xác suất quỹ đạo" *trước* định nghĩa $v$; (iii) cho ¼ + ¼ = ½ dùng ngay ở `L02-5-05`.

**`L02-5-04`: trực quan đứng trước định nghĩa.**
- Gộp câu nối và dòng "Trực quan." thành một dòng mở trang: "**Trực quan.** Lợi tức trung bình từ $s$, mỗi quỹ đạo theo xác suất của nó." Số đếm gần như không đổi (≤ 40).

**`L02-5-05`: nối định nghĩa với bảng.**
- Bỏ dòng "Nhắc lại:" (bớt khoảng 11) và thêm hình `racing-pi1.svg`. Hình này là `racing-values.svg` chưa ghi giá trị: chỉ các cạnh $\pi_1$ chọn, mỗi cạnh ghi ½, thưởng ghi trên cạnh.
- Sửa dòng chữ thành: "Từ cả Mát lẫn Nóng, bước sau ở Mát với xác suất ½."
- Trong bảng:
  - đổi nhãn hàng "trọng số" thành "trọng số $\tB{\gamma^k}$";
  - ghi ô $\Pr(S_2=\mathrm M)$ là "$\tfrac14+\tfrac14$", nối với cây ở `L02-5-03`.
- Công thức hiển thị viết thành một chuỗi có nhãn: $v_{\pi_1}(\mathrm M)=\sum_k\underbrace{\tB{\gamma^k}}_{(1)}\underbrace{\mathbb E[\tA{R_{k+1}}]}_{(2)}=2+1{,}5\,(\tfrac12+\tfrac14+\cdots)=3{,}5$.
- Ước số đếm: khoảng 24/30 (trang có hình).

**`L02-5-06`: nêu giới hạn của cách tính** (đây là tính chất của chính bài này, không nhắc bài sau).
- Thêm dòng "**Lưu ý:** cần xác suất ở Mát không đổi theo $k$." (khoảng 11, nên tổng khoảng 30/30).
- Nếu sát trần, rút Diễn giải còn "Chênh 1, đúng hiệu phần thưởng đầu."

**`L02-5-07`: hình trước định nghĩa và bỏ $\pi(s)$.**
- Thêm hình "hai nhánh ở Mát":
  - Gốc M có hai nhánh. Nhánh "nhanh, thưởng 2" được tô và ghi "$\pi_1$ chọn: $v_{\pi_1}$". Nhánh "chậm, thưởng 1" quay về M.
  - Mỗi nhánh nối tiếp bằng một khối "theo $\pi_1$".
- Bỏ dòng $q_\pi(s,\pi(s))=v_\pi(s)$: nhãn của hình đã nói điều đó bằng một trường hợp cụ thể. Tổng khoảng 29/30.
- Nếu tác giả muốn giữ dạng tổng quát, phải định nghĩa $\pi(s)$ ở `L02-5-02` bằng một dòng "Ký hiệu:".

**`L02-5-08`: so hai dãy thay vì một.**
- Bảng có hai hàng thưởng kỳ vọng thẳng cột theo $k$:
  - "chậm trước": 1, 2, 1,5, 1,5, …
  - "nhanh trước": 2, 1,5, 1,5, …
  - Tô hai cột khác nhau ($k=0,1$).
- Viết rõ đuôi trong công thức: $1{,}5\cdot(\tfrac14+\tfrac18+\cdots)$.
- Diễn giải: "chỉ khác ở $k=0,1$: $(1-2)+\tfrac12(2-1{,}5)=-0{,}75$."
- Đây vẫn là tổng có trọng số, không dùng hệ thức một bước. Ước số đếm: khoảng 34/40.

**`L02-5-09`: đặt lại chỗ và bỏ tham chiếu nội bộ.**
- Chuyển trang lên ngay sau `L02-5-06`: trang chỉ dùng $v$, và đi tiếp sau ý "khi xác suất không đổi". Trường hợp tất định có một quỹ đạo là bổ sung tự nhiên ở đó.
- Câu nối mới: "Mê cung tất định, thưởng $-1$ mỗi bước, $\gamma=1$." Bỏ cụm "bài giảng gốc".
- Nếu cần chỗ cho các đề xuất trên, đây là trang nên bỏ: $\pi_{\mathrm{ch}}$ trên xe đua đã minh họa trường hợp một quỹ đạo.

**`L02-5-10`: cho thấy điều khiển trên chính số của mạch.**
- Thay hai dòng danh sách bằng một sơ đồ hai khối:
  - "Dự đoán": $\pi$ cho trước → $v_\pi$, $q_\pi$, kèm thẻ "$v_{\pi_1}(\mathrm M)=3{,}5$".
  - "Điều khiển": so các chính sách → chính sách tốt hơn, kèm thẻ "$3{,}5>2{,}75$: giữ nhanh".
- Giữ dòng "**Nhận xét.**" với tên tiếng Anh.
- Số đếm giảm từ 40 xuống khoảng 30. Câu "so 0,75 rồi giữ nhanh" là bước nối từ `L02-5-08` sang khái niệm điều khiển, hiện đang thiếu.

**`L02-5-11`:** giữ nguyên. Phương án (A) 2,5 bắt đúng lỗi nhầm $q$ với $v$.

---

## Điểm trừ (mã trang, tiêu chí)

1. **Mạch dẫn dắt, `L02-5-02`:** phát biểu chính sách trước ví dụ có số (lệch trình tự). Sửa: bảng $\pi_1(a\mid s)$ đứng trước Định nghĩa.
2. **Mạch dẫn dắt, `L02-5-04`:** "Trực quan." đứng sau định nghĩa và sau dòng thay số (lệch trình tự). Sửa: đưa lên đầu trang.
3. **Mạch dẫn dắt, `L02-5-07`:** $q_\pi$ thiếu trực giác và số trước phát biểu (lệch trình tự). Sửa: hình hai nhánh ở Mát.
4. **Mạch dẫn dắt, `L02-5-09`:** vận dụng của $v$ đặt sau $q$, cắt ngang dòng $q$ → dự đoán/điều khiển (lệch trình tự). Cụm "bài giảng gốc" là tham chiếu nội bộ. Sửa: chuyển trang lên sau `L02-5-06` và sửa câu nối.
5. **Mạch dẫn dắt, `L02-5-03` → `L02-5-05`:** chuyển trang đột ngột. Xác suất quỹ đạo ¼ không được dùng lại, cách tính đổi sang phân phối theo bước mà không có lý do. Sửa: cây hai bước và ô "¼+¼".
6. **Hiểu trực quan, `L02-5-05`:** bước then chốt (xác suất ở Mát giữ ½ từ cả hai trạng thái, rồi tổng $\sum\gamma^k\mathbb E[R_{k+1}]$) không có trên trang.
7. **Cân bằng trực giác–chứng minh, `L02-5-05`, `L02-5-06`:** không nêu điều kiện để cách tính dùng được. Sinh viên dễ áp sai cho chính sách luôn nhanh.
8. **Liên kết ví dụ–toán:**
   - `L02-5-05`: "trọng số" chưa gắn với $\gamma^k$.
   - `L02-5-08`: thừa số ½ không có đường tính.
   - `L02-5-07`: $\pi(s)$ chưa định nghĩa.
   - `L02-5-04`: dòng thay số dùng chính sách một quỹ đạo nên thành phần (1) "theo chính sách" không được minh họa.
9. **Liên kết ví dụ–toán, `L02-5-01`:** "gần 4", "gần 3" không có đường tính. Hai dòng cùng tên không ghi diễn biến.
10. **Liên kết ví dụ–toán, `L02-5-09`:** thiếu dữ kiện của mê cung (thưởng −1, $\gamma=1$) nên kết luận "trừ số bước" không có cơ sở trên trang.
11. **Trực quan hóa, cả mạch:** chỉ có hình kết quả (`racing-values.svg`) và mê cung. Cấu trúc quỹ đạo, phép lấy trung bình, khác biệt $v$/$q$ và cặp dự đoán/điều khiển đều viết bằng chữ hoặc công thức. Sửa: bốn hình ở `L02-5-03`, `-05`, `-07`, `-10`.
12. **Từ lý thuyết đến cách tính, `L02-5-05`, `L02-5-10`:** hàng $\Pr(S_k=\mathrm M)$ không gắn với tích $\pi p$ ở `L02-5-03`. Khái niệm điều khiển không gắn với phép so 2,75 và 3,5 vừa tính.

---

## Câu hỏi cho tác giả

1. **Hai trình tự khác nhau.** Chu trình TB27 mà storyboard dùng là "vấn đề → trực quan → định nghĩa → kết quả → ví dụ → kiểm tra". Trình tự được giao để kiểm là "vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra". Hai trình tự đặt ví dụ có số ở hai chỗ khác nhau. Báo cáo này đã trừ điểm theo trình tự thứ hai. Tác giả xác nhận trình tự nào áp cho bài khái niệm.
2. **Giới hạn của cách tính.** Câu nối sang bài sau chỉ được đặt ở dòng "Tài liệu tham khảo" (NT9, NT-RL-9), nên trên mặt trang mạch 5 không thể nói chính sách bất kỳ cần công cụ nào. Đề xuất ở `L02-5-06` chỉ nêu điều kiện của chính bài này. Tác giả xác nhận mức đó là đủ, hay muốn để câu "Lưu ý:" ở Tổng kết.
3. **`L02-5-09` (mê cung).** Theo quyết định đã chốt, ví dụ phụ được phép khi ví dụ chung *không thể* thể hiện khái niệm. Trường hợp "một quỹ đạo, giá trị đọc ngay" thì $\pi_{\mathrm{ch}}$ trên xe đua đã thể hiện được. Báo cáo không trừ điểm vì việc giữ ví dụ nguồn (P1). Tác giả cân nhắc giữ trang này (đã chuyển chỗ) hay dùng chỗ đó cho đề xuất khác.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: `L02-5-01` cho thấy vì sao cần một con số cho mỗi cách lái, nhưng hai dòng cùng tên không ghi diễn biến và "gần 4", "gần 3" thiếu đường tính, nên lời kể lại phải dựa ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước tính $v_{\pi_1}$, $q_{\pi_1}$, nhưng vì sao xác suất ở Mát giữ ½ và vì sao cộng theo bước được (`L02-5-05`) không có trên trang. |
| Mạch dẫn dắt | 7 | Mốc 7: lệch trình tự ở `L02-5-02`, `-04`, `-07`, `-09` và chuyển đột ngột từ `L02-5-03` sang `-05`. |
| Trực quan hóa | 7 | Mốc 7: chỉ có hình kết quả và hình mê cung; quỹ đạo, phép lấy trung bình, $v$ khác $q$ đều viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: công thức có nhãn và dòng thay số, nhưng $\gamma^k$, hệ thức tổng, $\pi(s)$ và thừa số ½ ở `L02-5-08` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: có trực giác (Diễn giải chênh 1, chênh 0,75), nhưng cách tính chính thiếu lý do và điều kiện dùng được (`L02-5-05`, `-06`). |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: các hàng của bảng tính gắn với $\gamma$ và phần thưởng, nhưng hàng xác suất không gắn với tích $\pi p$ và điều khiển không gắn với phép so 2,75/3,5. |
