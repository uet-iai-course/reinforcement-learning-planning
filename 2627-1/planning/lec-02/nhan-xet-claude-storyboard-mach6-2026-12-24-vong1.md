# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 22 trang (L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-00, L02-06-00, L02-02-05, L02-06-07, L02-5-04, L02-06-01, L02-06-05, L02-5-10, L02-07-04, L02-07-05).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Thiết kế phần thưởng", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo rà storyboard mạch 6 "Thiết kế phần thưởng", Bài 02

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và các hình dự kiến (`coastrunners-loop.svg`, `step-penalty-threshold.svg`).

### 1. Ý đồ của mạch

Tác tử làm lớn nhất đúng đại lượng được thưởng. Thuyền CoastRunners được thưởng theo điểm nên học quay vòng ăn điểm và không về đích (L02-6-01). Vì vậy phần thưởng phải nêu điều cần đạt, không nêu cách đạt (L02-6-02). Sau đó mạch xét ba cách thay đổi phần thưởng và hỏi cách nào giữ được thứ tự:
- cộng một hằng số: an toàn khi lượt không kết thúc, nhưng ở xe đua có thể đảo thứ tự;
- thưởng mục tiêu phụ: tạo vòng thưởng dương;
- định hình theo thế năng: giữ thứ tự.

Mạch khép lại bằng bài robot mê cung.

**Không rút ra được từ trang chiếu:**
- Vì sao người thiết kế muốn sửa một phần thưởng đã đúng ý (L02-6-02 → L02-6-03). Trang L02-6-03 mở bằng "Sửa đơn giản nhất: cộng hằng số", nhưng không trang nào nói thưởng chỉ khi thắng thì thưa và học chậm. Sinh viên sẽ hiểu rằng cộng hằng số là cách chữa lỗi CoastRunners, và hiểu như vậy là sai.
- "Thứ tự" là thứ tự của cái gì, đo bằng gì (L02-6-03, L02-6-05, L02-6-08, L02-6-10). Tiêu chí "$\pi$ tốt hơn $\pi'$ khi $v_\pi\ge v_{\pi'}$ ở mọi trạng thái" có trong ghi chú (mục 6.1) nhưng không lên mặt trang. Cả mạch lại lấy tiêu chí này làm thước đo.

### 2. Các phương pháp (bài không có thuật toán; đây là bốn cách đặt hay sửa phần thưởng)

**a) Cộng hằng số $b$, hay chi phí mỗi bước $c$ (L02-6-03 … L02-6-05)**
- *Ý tưởng:* cộng cùng một số vào mọi phần thưởng.
- *Cách làm:* mỗi phần thưởng thêm $b$. Lợi tức thêm $b$ nhân với tổng trọng số chiết khấu của các bước còn trong lượt.
  - Lượt không kết thúc thì mọi giá trị dịch cùng $b/(1-\gamma)$.
  - Lượt kết thúc được thì chính sách dừng sớm trả ít chi phí hơn.
  - Ở xe đua, chậm ở Nóng mất $2c$, nhanh ở Nóng (vào Quá nhiệt) chỉ mất $c$.
- *Vì sao (không) giải được:* sinh viên đọc được hai công thức ở L02-6-04. Họ thấy hai đường cắt nhau trên hình, nhưng chiều đảo ("$c>12{,}5$ thì cố ý quá nhiệt lợi hơn") chỉ nằm trên hình, chữ trên trang không nói. Câu "chậm phải trả chi phí mãi, nhanh trả một lần" (ghi chú, dòng 763) **không rút ra được từ trang chiếu** (L02-6-04). Sinh viên phải tự đọc ra từ hai hệ số $2c$ và $c$.
- *Khác cách trước:* đây là cách sửa đầu tiên của mạch.
- **Có thể hiểu sai (L02-6-03):** câu "Lượt không kết thúc: giá trị dịch đều, thứ tự giữ" dễ bị đọc thành "chính sách nào không dừng thì thứ tự giữ". Dưới $\pi_1$ xe không dừng, nhưng L02-6-04 cho thấy thứ tự vẫn đổi. Điều kiện đúng là: **mọi** chính sách đều không kết thúc, tức môi trường không có trạng thái kết thúc.

**b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tới gần mục tiêu phụ.
- *Cách làm:* chỉ cộng khi tới gần, không trừ khi ra xa, nên đi vòng thì tích thưởng mãi. Xe đạp đạp vòng quanh điểm xuất phát.
- *Khác cách trước:* lượng thêm phụ thuộc hướng đi, không đều mọi bước.
- **Không rút ra được từ trang chiếu (L02-6-06):** trang không có hình, cũng không có con số cho thấy một vòng tích được bao nhiêu. Trang cũng không nối lại CoastRunners, dù đó chính là một vòng thưởng dương.

**c) Định hình theo thế năng (L02-6-07 … L02-6-09)**
- *Ý tưởng:* phần thưởng thêm là hiệu thế năng: thế năng sau (chiết khấu) trừ thế năng trước.
- *Cách làm:*
  - Gán cho mỗi trạng thái một thế năng, bằng 0 khi kết thúc.
  - Mỗi chuyển cộng thêm "thế năng sau đã chiết khấu trừ thế năng trước".
  - Trên một quỹ đạo, các phần thêm triệt tiêu nhau, chỉ còn "trừ thế năng của trạng thái xuất phát".
  - Vậy mọi chính sách bị trừ cùng một lượng ở cùng một trạng thái, nên thứ tự giữ.
- *Khác cách b:* tới gần được cộng nhưng ra xa bị trừ lại.
- *Khác cách a:* lượng trừ chỉ phụ thuộc trạng thái xuất phát, không phụ thuộc lúc kết thúc.
- **Không rút ra được từ trang chiếu:**
  - *L02-6-07:* vì sao có $\gamma$ trước $\Phi(s')$. Chú giải chỉ ghi "chiết khấu", không nói nó làm hai số hạng kề nhau trong tổng chiết khấu khử nhau.
  - *L02-6-08:* "co lại" diễn ra thế nào. Trang chỉ có một dòng chữ.
  - *L02-6-09:* dòng "luôn chậm: một nửa mỗi bước, tổng 1" không giải mã được. Trang không có giá trị $F(\mathrm M,\cdot,\mathrm M)=-\tfrac12$, nên sinh viên không biết "một nửa" là $1-\tfrac12$.

**d) Hai cách sửa ở robot mê cung (L02-6-12)**
- Chi phí $-1$ mỗi bước, hoặc chiết khấu $\gamma<1$. Cả hai làm đường ngắn có lợi tức lớn hơn.
- **Không rút ra được từ trang chiếu:**
  - Hai cách này gắn với Mệnh đề cộng hằng số thế nào: lượng cộng phụ thuộc $T$, và ở đây điều đó lại có lợi.
  - "$-1$ mỗi bước" là thay phần thưởng ($G_0=-k$) hay cộng thêm vào phần thưởng cũ ($G_0=1-k$). Trang không nói.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từ mặt trang | Chỗ hổng |
|---|---|---|
| $G'=G+\frac{b}{1-\gamma}$ (L02-6-03) | $R'_k$ là phần thưởng mới. Mỗi bước thêm $b$, cân bằng $\gamma^k$, cộng lại được $b/(1-\gamma)$. Dòng ví dụ $2\to0$ khớp. | Không có nhãn cho $\sum\gamma^k$ ("tổng trọng số các bước"), nên con số 2 trong $2c$ ở trang sau không có nguồn gọi tên. |
| $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-2c$, $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$ (L02-6-04) | 2,5 là giá trị cũ, $-2c$ là chi phí trả mãi; $-10$ là chế tài, $-c$ là chi phí một lần. | Trang không nhắc $\pi_1$ chọn **chậm** ở Nóng, nên không thấy vì sao $q'(\mathrm N,\mathrm{ch})$ lấy 2,5. Bảng ký hiệu ở `storyboard-chung.md` hứa "chậm, rồi theo $\pi_1$" ở trang này nhưng mặt trang không có. Ngưỡng 12,5 chỉ có trên hình. |
| $v'_\pi=v_\pi+b\,\mathbb E_\pi[\sum_{k<T}\gamma^k]$ (L02-6-05) | Lượng cộng bằng $b$ nhân kỳ vọng của tổng trọng số các bước trước khi kết thúc, nên phụ thuộc $\pi$ qua $T$. | Không dòng thay số: chậm ở Nóng có tổng trọng số 2, nhanh có 1. Không nói khi $T=\infty$ thì về lại công thức của L02-6-03. |
| $F=\gamma\Phi(s')-\Phi(s)$ (L02-6-07) | (1) thế năng sau, chiết khấu; (2) thế năng trước; $F$ được cộng vào phần thưởng. | **Không có dòng thay số nào của $F$ trên mặt trang.** L02-6-09 thay số vào $v'=v-\Phi$, không vào $F$. Vai trò của $\gamma$ chưa giải thích. |
| $v'_\pi=v_\pi-\Phi$, $q'_\pi=q_\pi-\Phi$ (L02-6-08) | Lượng trừ chung mọi chính sách và mọi hành động, nên thứ tự giữ. Bảng L02-6-09 khớp. | — |
| $G_0=-k$, $G_0=\gamma^{k-1}$ (L02-6-12) | Đường dài hơn có lợi tức nhỏ hơn. | Chưa rõ "thay" hay "cộng thêm"; không nối với Mệnh đề cộng hằng số. |

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing, không chạy tay, không trang "Cài đặt". |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt theo bảng ánh xạ (L02-1-05, L02-1-06, L02-1-08, L02-1-09). Riêng L02-6-01 có nguồn chỉ ở ghi chú diễn giả, sinh viên không thấy (xem góp ý L02-6-01). |
| Chu trình vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Cộng hằng số: gần đạt.** L02-6-03 (trực giác và trường hợp dễ) → L02-6-04 (ví dụ) → L02-6-05 (phát biểu). Thiếu lý do "vì sao sửa" ở đầu. Phần vận dụng dồn sang bài tổng hợp nhưng không nối về mệnh đề. **Định hình theo thế năng: lệch.** L02-6-06 (vấn đề) → L02-6-07 (định nghĩa) → L02-6-08 (mệnh đề) → L02-6-09 (con số đầu tiên). Ví dụ có số đi **sau** phát biểu. |
| Mỗi mạch một "Câu hỏi:" | Đạt (L02-6-10). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-11, L02-6-12). |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. L02-6-04 dùng $v_{\pi_1}(\mathrm N)=2{,}5$ của mạch 5 cộng chuỗi hình học. $q'(\mathrm N,\mathrm{nh})$ đi thẳng một bước tới trạng thái kết thúc. L02-6-09 dùng mệnh đề. Không chỗ nào dùng hệ thức một bước. |

**Điểm trừ "Mạch dẫn dắt":**
1. Ở khái niệm định hình theo thế năng (L02-6-07 → L02-6-09), ví dụ có số đứng sau phát biểu.
2. Chuyển L02-6-02 → L02-6-03 thiếu lý do: chưa nói vì sao cần sửa phần thưởng, và sửa thế nào thì được gọi là an toàn.
3. Chuyển L02-6-05 → L02-6-06 thiếu lý do: chưa nói vì sao lại thêm thưởng không đều.
4. Văn phong: câu nối L02-6-07 viết "vòng lợi" trong khi thuật ngữ đã đặt ở L02-6-06 là "vòng thưởng dương". L02-6-10 dùng "lời", là khẩu ngữ.

---

## Góp ý theo trang (ưu tiên trước)

### Ưu tiên 1: lấp các chỗ "không rút ra được"

**L02-6-02: đặt lý do sửa và tiêu chí "tốt hơn"**
- Bỏ dòng "Nhắc lại: …" (≈ 10 âm tiết; câu nối đã nói ý này).
- Thêm dòng: "**Lưu ý:** thưởng chỉ khi thắng thì thưa, học chậm. Sửa thưởng phải giữ chính sách nào tốt hơn." (≈ 20 âm tiết)
- Tổng khoảng 40, đúng trần. Không thêm ký hiệu mới. Từ đây mọi chữ "thứ tự" ở các trang sau đều có nghĩa.

**L02-6-03: sửa điều kiện và gọi tên tổng trọng số**
- Đổi câu thành "Không trạng thái kết thúc: mọi giá trị dịch cùng lượng, thứ tự giữ."
- Gắn `\underbrace{…}_{(1)}` vào $\sum\gamma^k$, chú giải "(1) tổng trọng số chiết khấu của các bước".
- Viết dòng ví dụ thành "lợi tức từ 2 thành $2-1\cdot2=0$" để con số 2 hiện ra. Số 2 này sẽ quay lại ở $-2c$ của L02-6-04.
- Tổng khoảng 38–40.

**L02-6-04: nhắc đúng điều cần cho phép tính**
- Đổi dòng "Nhắc lại" thành: "**Nhắc lại:** $\pi_1$ chậm ở Nóng, $v_{\pi_1}(\mathrm N)=2{,}5$, xe không dừng." (vẫn 3 công thức nội dòng).
- Thêm nhãn ngắn (≤ 5 âm tiết, không tính vào số đếm) trên `step-penalty-threshold.svg`:
  - đường dốc: "chậm: trả mãi";
  - đường thoải: "nhanh: trả một lần";
  - giao điểm: "$c=12{,}5$";
  - vùng bên phải: "quá nhiệt lợi hơn".
- Hình khi đó tự mang được cả ngưỡng lẫn lý do.

**L02-6-05: nối mệnh đề với số của ví dụ**
- Gắn nhãn (1) vào $\mathbb E[\sum_{k<T}\gamma^k]$.
- Đổi câu nối thành "Tổng trọng số chỉ tính các bước trước kết thúc." (≈ 10 âm tiết, thay câu 8 âm tiết).
- Đổi "Ý nghĩa:" thành "chậm ở Nóng (1) bằng 2, nhanh bằng 1, nên thứ tự đổi khi $c>12{,}5$."
- Giữ ≤ 4 công thức nội dòng. Phải bỏ $b$ trong dòng "Chứng minh." (viết "Cộng hằng số vào từng số hạng"), tổng khoảng 40.

**L02-6-07 → L02-6-09: đưa ví dụ có số lên trước mệnh đề**
- Thêm một trang `vi-du` giữa L02-6-07 và L02-6-08, tạm gọi L02-6-07b, tiêu đề "Thưởng thêm co lại trên quỹ đạo luôn chậm":
  - câu nối "Thế năng thưởng việc giữ xe mát." (chuyển từ L02-6-09);
  - "$\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=\Phi(\mathrm Q)=0$.";
  - hiển thị: $F(\mathrm M,\mathrm{ch},\mathrm M)=\tfrac12\cdot1-1=-\tfrac12$ (dòng thay số còn thiếu của công thức trung tâm);
  - hình co lại (mô tả ở mục hình 2);
  - khoảng 12–15 âm tiết, dưới trần 30 của trang có hình.
- Ví dụ này tính trực tiếp, không cần mệnh đề: mỗi bước nhận $1-\tfrac12=\tfrac12$, tổng chiết khấu là 1, bằng $2-\Phi(\mathrm M)$. Như vậy trình tự thành vấn đề → định nghĩa và trực giác → ví dụ có số → mệnh đề (L02-6-08) → vận dụng (L02-6-09) → kiểm tra (L02-6-10).
- L02-6-09 bỏ dòng "Diễn giải:" (đã chuyển lên L02-6-07b). Chỉ còn hàng thế năng, bảng và kết luận "Thứ tự hai chính sách giữ nguyên".
- Deck đi từ 70 lên 71 trang (≤ 72). Mạch 6 thêm khoảng 2 phút. Cần cập nhật liên kết "Trùng trang chiếu" của Bài tập 02.21 thành `#/6/13` và `#/6/14`.
- Nếu không muốn thêm trang thì phải bỏ một trang khác của mạch. Tôi không khuyên làm vậy: mọi trang hiện có đều mang một bước.

### Ưu tiên 2: chuyển đoạn và văn phong

**L02-6-06**
- Câu nối "Thưởng thêm có thể lệch." chưa có lý do. Đổi thành "Thưởng dày hơn giúp học nhanh nhưng có thể lệch."
- Thêm hình (mục hình 1). Chuyển câu xe đạp vào chú thích hình. Nối lại CoastRunners bằng một nhãn ngắn "như CoastRunners".

**L02-6-07**
- Câu nối đổi thành "Dạng hiệu không tạo vòng thưởng dương." (dùng đúng thuật ngữ).
- "Định nghĩa. Thế năng $\Phi$ …" nên nói rõ $\Phi$ là một số cho mỗi trạng thái, ví dụ "Thế năng $\Phi(s)$ của mỗi trạng thái". Có thể bù chữ bằng cách rút gọn chú giải.

**L02-6-10**
- "Thứ tự còn chắc giữ?" đổi thành "Thứ tự các chính sách còn chắc giữ?"
- "Lời giải:" đổi thành "không: Mát sang Nóng không bị trừ, mỗi vòng thêm 1." Câu này dùng đúng tiêu chí "trừ lại khi ra xa" của L02-6-07 và bỏ chữ "lời".

**L02-6-12**
- Dòng (c) viết rõ là cộng thêm: "(c) Cộng $-1$ mỗi bước: $G_0=1-k$." (đúng dạng Mệnh đề cộng hằng số).
- Nếu ý tác giả là thay phần thưởng thì ghi "Thay bằng $-1$ mỗi bước: $G_0=-k$".
- Để nối về L02-6-05, rút gọn (b) thành "(b) Chọn đều đã thoát chắc, giá trị 1 tối đa." rồi thêm "Lượng cộng phụ thuộc $T$, ở đây có lợi." Giữ tổng ≤ 40 công thức nội dòng ≤ 4.

**L02-6-01**
- Nguồn (Clark và Amodei, 2016) nên in nhỏ ngay trong hình `coastrunners-loop.svg` (≤ 5 âm tiết nên không tính vào số đếm), để sinh viên thấy ứng dụng có nguồn.

### Đề xuất hình

1. **L02-6-06, "vòng thưởng dương"**
   - Điểm xuất phát ở giữa, cờ đích xa bên phải. Một vòng tròn bán kính 1 m quanh điểm xuất phát.
   - Nửa vòng hướng về đích tô màu và ghi "+"; nửa vòng ra xa vẽ nét xám, ghi "0".
   - Mũi tên vòng lặp lại, nhãn "mỗi vòng: +2" (thưởng +1 mỗi mét tới gần).
   - Một đường thẳng mờ từ xuất phát tới đích, ghi "đường đúng ý".

2. **L02-6-07b, "tổng co lại"**
   - Một dải ô theo bước $k=0,1,2,3,4,\dots$ của luôn chậm từ Mát.
   - Mỗi ô ghi số hạng $\gamma^kF$ dưới dạng hiệu: $\tfrac12-1$, $\tfrac14-\tfrac12$, $\tfrac18-\tfrac14$, …
   - Các cặp số bằng nhau ở hai ô kề nhau ($\tfrac12$ với $\tfrac12$, $\tfrac14$ với $\tfrac14$) gạch chéo và nối bằng cung, nhãn "khử nhau". Nhãn này trả lời câu hỏi vì sao có $\gamma$.
   - Dưới dải là một thanh tổng tích lũy $-\tfrac12,-\tfrac34,-\tfrac78,\dots$ tiến về $-1$, nhãn "$-\Phi(\mathrm M)$".

3. **L02-6-04:** giữ hình hiện có, thêm bốn nhãn như ở trên.

---

## Câu hỏi cho tác giả

1. **Hình cho L02-6-11.** Đề bài robot mê cung chỉ có chữ (59 âm tiết). Thêm một hình mê cung nhỏ sẽ đưa trang về trần 30 của trang có hình, mà đề không rút xuống mức đó được. Tôi không trừ điểm vì chỗ này. Nếu muốn có hình, có thể đặt nó ở L02-6-12 thay cho một dòng lời giải. Tác giả có muốn vậy không?
2. **Thứ tự chu trình khái niệm.** `storyboard-chung.md` khai chu trình TB27 là "định nghĩa → kết quả → ví dụ". Yêu cầu rà lần này là "ví dụ có số → phát biểu". Tôi đã tính độ lệch ở mạch 6 là điểm trừ vì sửa được trong luật (trang L02-6-07b). Xin tác giả xác nhận thứ tự nào là chuẩn cho cả Bài 02, vì mạch 2–5 cũng theo TB27.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy vì sao phần thưởng phải đúng ý (L02-6-01, L02-6-02), nhưng lý do sửa phần thưởng (thưa, học chậm) và nghĩa của "thứ tự" không có trên trang, nên kể lại phần sau phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: cơ chế cộng hằng số đọc được từ công thức và hình, nhưng bước then chốt của định hình (tổng co lại, vai trò của $\gamma$) chỉ có một dòng chữ (L02-6-07, L02-6-08), và L02-6-09 có một dòng không giải mã được. |
| Mạch dẫn dắt | 7 | Mốc 7: ví dụ có số của định hình theo thế năng đi sau phát biểu, và hai chỗ chuyển (L02-6-02 → 03, L02-6-05 → 06) thiếu lý do. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình ngưỡng ở L02-6-04 mang ý chính, nhưng hai quá trình cốt lõi (vòng thưởng dương ở L02-6-06, tổng co lại ở L02-6-08) chỉ có chữ. |
| Liên kết ví dụ–toán | 7 | Mốc 7: công thức trung tâm $F=\gamma\Phi(s')-\Phi(s)$ không có dòng thay số nào trên mặt trang, và $\mathbb E[\sum_{k<T}\gamma^k]$ ở L02-6-05 không nối với con số 2 và 1 của ví dụ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: hai mệnh đề đều có dòng chứng minh và "Ý nghĩa:", nhưng Mệnh đề định hình thiếu trực giác trên số trước khi phát biểu. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: các cách sửa trong lời giải robot mê cung (L02-6-12) không gắn với Mệnh đề cộng hằng số, và trang không nói lượng cộng phụ thuộc $T$ ở đây có lợi. |
