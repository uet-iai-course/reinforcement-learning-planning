# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 15 trang (L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10, L02-3-00, L02-03-00, L02-03-04, L02-03-06, L02-05-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét bản sửa storyboard Mạch 3, Bài 02: "Tính Markov và quá trình quyết định Markov hữu hạn" (L02-3-00 … L02-3-10)

Không có ảnh đính kèm. Nội dung hình được đọc qua phần mô tả trong `storyboard-mach.md`, đối chiếu với `ghi-chu.md` (Ví dụ 02.3–02.5, Định nghĩa 02.4, 02.7, 02.8, Nhận xét 02.6, Bài tập 02.2).

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

"Người lái chỉ thấy đèn: đèn tắt ở Mát và Nóng, sáng ở Quá nhiệt. Có hai lịch sử cùng đèn tắt, cùng lái nhanh tiếp, nhưng một lịch sử cho xác suất đèn sáng là 0, lịch sử kia cho ½. Vậy đèn không đủ để dự báo. Mạch đặt ra tiêu chuẩn: cùng biểu diễn thì phải cùng dự báo (tính Markov). Lịch sử và quan sát đầy đủ luôn đạt tiêu chuẩn này, nên giá trị ghi theo mức nhiệt được. Đèn thì hỏng đúng ở bước 'cùng quan sát thì cùng trạng thái'. Cửa sổ hai bước trên đèn cũng không đạt. Vì mức nhiệt có tính Markov, luật của xe viết được thành hàm động lực $p$. Từ $p$ suy ra xác suất chuyển và phần thưởng kỳ vọng. Bộ ba (trạng thái, hành động, $p$) là MDP hữu hạn."

So với bản trước, mạch đã kể được từ đầu đến cuối. Còn ba chỗ phải đoán:
- **Vì sao lại cần một biểu diễn có kích thước cố định.** Không rút ra được từ trang chiếu (L02-3-06). Câu "lịch sử dài thêm mỗi bước" đã bị chuyển xuống ghi chú diễn giả cùng với số $3t+1$. Trên mặt trang chỉ còn nhãn "4 thành phần" ở L02-3-01, và nhãn này không cho thấy lịch sử dài dần.
- **Vì sao có tính Markov thì "giá trị ghi theo mức nhiệt" được.** Câu này đứng ở L02-3-03 như một khẳng định. Sinh viên chép lại được nhưng không giải thích được. Đây là cầu sang mạch 5, nên chấp nhận được ở mức tinh chỉnh.
- **Xe chỉ thấy đèn có còn là MDP không.** L02-3-09 có hai câu "Theo mức nhiệt, xe đua là MDP hữu hạn" và "chỉ thấy đèn là quan sát một phần". Hai câu này không nói ý nối giữa chúng: MDP là của môi trường, còn đèn chỉ đổi cái tác tử nhận được. Cái hiểu "đèn không Markov nên không phải MDP" vẫn có thể còn (L02-3-09).

### 2. Các phương pháp

Bài không có thuật toán. Có bốn cách làm sinh viên cần kể lại được.

**(a) Kiểm tính Markov bằng một cặp lịch sử** (L02-3-01, L02-3-02)
- *Ý tưởng:* tìm hai lịch sử cho cùng biểu diễn. Nếu dự báo bước sau khác nhau thì biểu diễn không có tính Markov.
- *Các bước bằng lời:* chọn hai lịch sử cùng kết thúc bằng đèn tắt; cho cả hai cùng hành động nhanh; với mỗi lịch sử, suy ra xe đang ở đâu; từ đó tính xác suất đèn sáng; so sánh hai kết quả.
- *Kể được:*
  - Lịch sử (0, nhanh, 2, 0): theo cạnh "Mát–nhanh: ½ Mát, ½ Nóng", xe ở Nóng với xác suất ½, và "Nóng–nhanh → Quá nhiệt" cho kết quả ½.
  - Hàng đối chứng "thấy mức nhiệt: Mát → 0, Nóng → 1" cho thấy một biểu diễn đạt trông thế nào.
- *Phải đoán:*
  - Bốn ô của bộ $(0,\mathrm{ch},1,0)$ là gì (đèn, hành động, thưởng, đèn), và 0 có phải là "tắt" không. Hình chỉ ghi "4 thành phần" (L02-3-01).
  - Vì sao lịch sử (0, nhanh, 2, 0) không lộ được xe đang ở đâu. Lý do là cả hai nhánh đều cho thưởng 2 và đèn tắt, nhưng ô đồ thị nhỏ không ghi thưởng trên hai cạnh được tô. **Không rút ra được từ trang chiếu (L02-3-01).**
  - Vì sao lịch sử (0, chậm, 1, 0) chắc chắn ở Mát. Cạnh Mát–chậm không được tô.
- *Vì sao giải được vấn đề:* dòng "Trực quan. Cùng biểu diễn thì cùng dự báo." cùng công thức thay số $0\ne\tfrac12$ (L02-3-02) đủ để kể lại.

**(b) Mệnh đề: lịch sử và quan sát đầy đủ luôn đạt** (L02-3-03, L02-3-04)
- Phần (a): cùng biểu diễn thì là một lịch sử, nên cùng dự báo.
- Phần (b): cùng quan sát thì cùng trạng thái, và "trạng thái và hành động đủ dự báo bước sau" (dòng Nhắc lại). Kể được trọn vẹn.
- Câu hỏi "đèn báo hỏng ở phần nào" kể được.

**(c) Phân loại đầy đủ / một phần** (L02-3-05)
- Nhãn nhóm hiện sau, nên sinh viên tự xếp thẻ trước.
- Tiêu chí của nhóm "một phần" (hai trạng thái khác nhau cho cùng quan sát) không có trên trang. Trang cũng không có câu giao việc. **Không rút ra được từ trang chiếu (L02-3-05):** sinh viên không biết theo quy tắc nào để xếp, chỉ đoán theo cảm giác.

**(d) Cửa sổ quan sát** (L02-3-06)
- *Ý tưởng:* chỉ giữ phần gần nhất của lịch sử.
- *Phản ví dụ:* hai dải "chậm, chậm" và "nhanh, chậm" có cùng cửa sổ, cho 0 và ¼. Kể được kết luận "không Markov".
- *Phải đoán:*
  - **Số ¼ lấy từ đâu.** Cần thêm cạnh Nóng–chậm: ½ ở lại, và phép ½ · ½. **Không rút ra được từ trang chiếu (L02-3-06).**
  - **$m=2$ đo cái gì.** Mặt trang ghi "$m$ bước gần nhất". Nếu đọc theo câu này, cửa sổ hai bước gồm cả hai ô "nhanh, 2, tắt" và "chậm, 1, tắt", tức hai cửa sổ **khác nhau** và phản ví dụ sụp. Phản ví dụ chỉ đúng với định nghĩa của ghi chú: $m$ *quan sát* gần nhất cùng hành động, thưởng xen giữa, tức (tắt, chậm, 1, tắt). Hình và câu trên mặt trang đang mâu thuẫn (L02-3-06).

**(e) Lập hàm động lực, suy ra xác suất chuyển và phần thưởng kỳ vọng, đặc tả MDP** (L02-3-07 … L02-3-09)
- *Ý tưởng:* mức nhiệt có tính Markov, nên mỗi cạnh của đồ thị là một giá trị của $p$.
- *Các bước:* đọc $p$ theo bốn biến; cộng theo thưởng để ra xác suất chuyển; lấy trung bình thưởng theo xác suất để ra phần thưởng kỳ vọng; gom tập trạng thái, tập hành động và $p$ thành MDP.
- *Phải đoán:*
  - **Vì sao vế trái của $p$ không có $t$.** Giả thiết "luật không đổi theo thời gian" không có trên trang. Không rút ra được từ trang chiếu (L02-3-07).
  - "Mỗi cạnh đồ thị": trang không có đồ thị. Đồ thị gần nhất là ô nhỏ ở L02-3-01, cách sáu trang.
  - **Quá nhiệt nằm đâu trong bộ $(\{\mathrm M,\mathrm N\},\{\mathrm{ch},\mathrm{nh}\},p)$.** Không rút ra được từ trang chiếu (L02-3-09).

### 3. Các công thức chính

**Đẳng thức tính Markov** (L02-3-02)
- (1) là dự báo phần thưởng và biểu diễn kế khi biết lịch sử $h$ và hành động $a$; (2) là cùng đại lượng với $h'$.
- Hai lịch sử có cùng biểu diễn thì (1) phải bằng (2), với mọi giá trị. Dòng thay số cho (1) = 0, (2) = ½.
- Kể lại được. Còn hai điểm nhỏ:
  - Dòng thay số chỉ có $O_2=1$, thiếu $R_2=-10$, nên không khớp dạng "thưởng và biểu diễn kế" của định nghĩa.
  - Chưa rõ "(mọi $t$, $a$, $r$, $x'$)" nằm trong công thức hiển thị hay là một dòng chữ.

**$p(s',r\mid s,a)$** (L02-3-07)
- Bốn nhãn và dòng $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ đủ để kể mỗi biến là gì.
- Vì sao vế trái bỏ được lịch sử: dòng "Trực quan." nói "mức nhiệt có tính Markov", kể được.
- Vì sao bỏ được $t$: **không rút ra được từ trang chiếu (L02-3-07).**

**$p(s'\mid s,a)=\sum_r p(s',r\mid s,a)$** (L02-3-08)
- Chú giải "gộp theo $r$" cho biết phép tính làm gì.
- Trên xe đua, mỗi $s'$ chỉ đi với một mức thưởng, nên tổng chỉ có một số hạng. Ô ½ của bảng không có đường tính. Sinh viên kể được ý nghĩa của tổng nhưng không thấy nó làm việc trên ví dụ. **Không rút ra được từ trang chiếu (L02-3-08)** là tổng này có ích ở đâu.

**$r(s,a)=\sum_{s',r} r\,p(s',r\mid s,a)$** (L02-3-08)
- Chú giải "trung bình theo xác suất" và ô $2\cdot\tfrac12+2\cdot\tfrac12$ đọc được.
- Số hạng nào ứng với "ở lại Mát", số hạng nào ứng với "sang Nóng" thì phải tự ghép. L02-3-10 củng cố đúng công thức này.

**Bộ $(\mathcal S,\mathcal A,p)$** (L02-3-09)
- $\mathcal S$ là mức nhiệt, $\mathcal A$ là cách lái: đọc được.
- Phải đoán: $p$ ở đây là bảng nào, và vì sao Quá nhiệt không nằm trong $\mathcal S$ (L02-3-09).

---

## Đối chiếu với nhận xét trước

| # | Đề xuất trước | Thực hiện | Đánh giá |
|---|---|---|---|
| 1 | L02-3-01: luật đèn, luật xe, hàng đối chứng, số thành phần | Câu nối nêu luật đèn; ô đồ thị nhỏ tô hai cạnh; "4 thành phần"; hàng "thấy mức nhiệt" | **Tốt.** Đây là thay đổi lớn nhất của bản sửa. Còn thiếu thưởng trên cạnh, cạnh Mát–chậm, mã 0/1 của đèn, tên bốn ô (góp ý A1). |
| 2 | L02-3-02: nhãn, chú giải, dòng thay số hiển thị, ghi đủ $=r,=x',=a$ | Đủ cả bốn | **Tốt.** Còn thiếu $R_2=-10$ trong dòng thay số, chỗ đặt "mọi $t,a,r,x'$" chưa rõ, và cụm "mọi $f(h)=f(h')$" thiếu chủ ngữ "lịch sử" (A4). |
| 3 | L02-3-06: phản ví dụ trên chính đèn báo | Hình mới, $m=2$, hai dải, 0 và ¼, số ghi trên mặt trang | **Làm, nhưng gây lỗi mới:** định nghĩa trên mặt trang ("$m$ bước") mâu thuẫn với khung cửa sổ trong hình; số ¼ không có đường tính (A2). |
| 4 | Cầu nối Markov → $p$ ở L02-3-07 | Dòng "Trực quan. Mức nhiệt có tính Markov: mỗi cạnh đồ thị là một xác suất." đứng đầu trang | **Khá.** Nêu được tính Markov, thiếu "không đổi theo thời gian" (A5). |
| 5 | Đặt đồ thị xe lên L02-3-07 | Không làm | Chấp nhận được, vì trang có hình chỉ được 30 âm tiết mà NT31 cần đủ dòng "Trực quan.", chú giải và dòng thay số. Ô đồ thị nhỏ ở L02-3-01 thay một phần. |
| 6 | L02-3-09: thay số bộ ba, tách môi trường với quan sát | Công thức hiển thị thay số; hai câu "theo mức nhiệt…" và "Lưu ý: chỉ thấy đèn là quan sát một phần" | **Một phần.** Dòng "Lưu ý:" chưa nói "MDP không đổi, chỉ đầu vào của tác tử đổi"; Quá nhiệt bị mất khỏi bộ ba (A6). |
| 7 | L02-3-08: chú giải, ghi rõ số hạng, hình thanh xác suất | Có chú giải (1), (2); ô bảng và hình chưa đổi | **Một phần.** Tổng theo $r$ vẫn không có nghĩa trên ví dụ (A7). |
| 8 | L02-3-04: dòng "Nhắc lại:" cho tiền đề phần (b) | Đã thêm | **Tốt.** Trang ý tưởng chứng minh nay kể được trọn vẹn. |
| 9 | Hai phần tử mới ở L02-3-02; tên tiếng Anh "representation" | Nhãn "biểu diễn: đèn" đặt ở L02-3-01; "(representation)" lên mặt trang | **Tốt.** |
| 10 | Hai thuật ngữ mới ở L02-3-08 | Ghi thành một phép biến đổi | **Đạt.** |
| 11 | L02-3-05: thẻ hiện trước, nhãn nhóm hiện sau, kèm câu kiểm tra | Có fragment; **không có** câu giao việc hay tiêu chí | **Một phần** (A3). |
| 12 | L02-3-05: cặp thẻ xe đua thay một thẻ mê cung | Đã làm | **Tốt.** |
| 13 | L02-3-03: số $3t+1$, sửa giả thiết | Sửa thành "tập quan sát, tập phần thưởng"; $3t+1$ xuống ghi chú diễn giả | **Tốt** cho L02-3-03, nhưng làm L02-3-06 mất lý do (A2). |
| 14 | Lý do của mạch trên mặt trang | "Ý nghĩa: giá trị ghi theo mức nhiệt." | **Đạt.** |
| — | Câu hỏi cho tác giả về phản ví dụ cửa sổ | Điều phối viên đã chốt là một lần dùng lại ví dụ chung | Đã giải quyết. |

---

## Kiểm trình tự học phần (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | **Đạt.** Không có listing, không có chạy tay; `data-buoc` chỉ gồm `vi-du`, `khac`, `tinh-chat`, `y-tuong-chung-minh`, `cau-hoi`. |
| Mở đầu nêu bài toán, ví dụ xe đua, ứng dụng có nguồn | **Đạt** ở mạch 1 (L02-1-05 … L02-1-08), theo `storyboard-chung.md`. |
| Khái niệm 1 (tính Markov): vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt.** Vấn đề, ví dụ có số và trực giác ở L02-3-01 → phát biểu ở L02-3-02, L02-3-03 → câu hỏi bước then chốt ở L02-3-04 → vận dụng chủ động ở L02-3-05 (tự xếp thẻ) và L02-3-06. Câu hỏi L02-3-04 đứng trước phần vận dụng là câu hỏi của trang ý tưởng chứng minh (TB28), không phải câu kiểm tra cuối. Lệch nhỏ này không còn trừ điểm. |
| Khái niệm 2 (hàm động lực → MDP): cùng trình tự | **Lệch nhẹ ở L02-3-07.** Dòng "Trực quan." đã đứng trước định nghĩa, nhưng con số cụ thể ($p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$) vẫn đứng *sau* định nghĩa. Chưa có câu nêu vấn đề (vì sao cần viết luật xe thành một hàm). Trừ ở "Mạch dẫn dắt". |
| Mỗi mạch nội dung có một "Câu hỏi:" | **Đạt** (L02-3-04, L02-3-10). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Không thuộc mạch này. Đặt ở L02-6-12, L02-6-13 theo `storyboard-chung.md`. **Đạt.** |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 3 không tính $v_\pi$, $q_\pi$. **Không lệch.** |

Các điểm trừ của tiêu chí "Mạch dẫn dắt" là lệch nhẹ ở L02-3-07 (con số đứng sau định nghĩa) và chỗ chuyển L02-3-05 → L02-3-06 thiếu lý do (A2).

---

## Góp ý theo trang

### A. Chỗ sinh viên chưa kể lại được (sửa trước)

**A1. L02-3-01: đường tính của ½ còn thiếu một mắt xích** (Liên kết ví dụ–toán; Hiểu trực quan)
- Trong ô đồ thị nhỏ, ghi trên hai cạnh Mát–nhanh nhãn "½, thưởng 2". Tô thêm cạnh Mát–chậm với nhãn "chắc chắn, thưởng 1". Sinh viên khi đó thấy được: hai nhánh của Mát–nhanh cho cùng thưởng và cùng đèn tắt, nên lịch sử không phân biệt được.
- Tách nhãn "Mát–nhanh: ½ Mát, ½ Nóng" thành nhãn đặt trên từng cạnh. Theo cách đếm token của `deck_lint`, nhãn hiện tại có thể dài 6 âm tiết; khi đó nó bị tính vào số đếm và trang lên khoảng 33/30. Cần đo lại.
- Đặt nhãn cột trên bốn ô của lịch sử: "đèn · lái · thưởng · đèn". Thêm chú thích "0 tắt", "1 sáng" (mỗi nhãn ≤ 5 âm tiết, không tính vào số đếm). Ký hiệu $O_2=1$ ở L02-3-02 khi đó mới có nghĩa.
- Giữ một cột giữa "xe đang ở": "Mát" / "½ Nóng". Như vậy ½ có đường tính hai bước, và cột này cùng dạng với hình ở L02-3-06.

**A2. L02-3-06: định nghĩa cửa sổ mâu thuẫn với hình; ¼ không có đường tính; thiếu lý do cần kích thước cố định** (Hiểu trực quan; Mạch dẫn dắt; Liên kết)
- Sửa "Cửa sổ quan sát (observation window): $m$ bước gần nhất." thành "…: $m$ quan sát cuối." Số đếm không đổi.
- Trong `window-aliasing.svg`, vẽ quan sát và mẫu chuyển thành ô riêng: "tắt │ nhanh, 2 │ tắt │ chậm, 1 │ tắt". Khung cửa sổ bao đúng "tắt │ chậm, 1 │ tắt", nhãn "2 quan sát". Đặt nhãn "nhanh: ở ngoài" trỏ vào ô nhanh nằm ngoài khung. Nhãn này cũng cho lý do vì sao tăng $m$ không cứu được: chỉ cần đẩy lần nhanh ra xa hơn.
- Ghi dưới từng ô của dải dưới "Nóng: ½", rồi "Nóng: ¼". Tô cạnh Nóng–chậm "½ ở lại" (mỗi nhãn ≤ 5 âm tiết). Thêm một dải đầu "bắt đầu: Mát" cho cả hai dải.
- Đổi câu nối thành "Lịch sử dài dần, cần kích thước cố định." (khoảng +1). Rút "đèn sáng với xác suất 0 hoặc ¼" thành "đèn sáng 0 hoặc ¼" (−3). Ước tính 28/30, cần đo lại.

**A3. L02-3-05: tự phân loại nhưng không có tiêu chí** (Hiểu trực quan; Ý đồ)
- Thêm dòng đầu trang: "Xếp mỗi thẻ vào một nhóm. Một phần: hai trạng thái khác nhau cho cùng quan sát." Khoảng 18 âm tiết, trang lên khoảng 30/60. Dòng này đặt luôn định nghĩa của "quan sát một phần", phần tử mới duy nhất của trang.
- Mô tả trong storyboard phải liệt kê đủ các thẻ còn lại. Thẻ cờ vua phải ghi "kèm quyền nhập thành" (nhãn dài, tính vào số đếm, trang vẫn còn chỗ). Nếu không có điều kiện này, sinh viên biết luật cờ sẽ xếp sai, đúng như ghi chú cảnh báo ở phần "Đọc bảng" của Ví dụ 02.4.

**A4. L02-3-02: chỉnh câu định nghĩa và dòng thay số** (Liên kết ví dụ–toán)
- "nếu mọi $f(h)=f(h')$ cho" → "nếu mọi lịch sử có $f(h)=f(h')$ cho" (+3). Rút câu nối thành "Cần tiêu chuẩn chung." (−4). Ước tính 38/40.
- Ghi rõ "$\forall t,a,r,x'$" nằm trong công thức hiển thị. Nếu đặt thành chữ trên trang, số ký hiệu nội dòng lên 8, vượt trần 4.
- Dòng thay số hiển thị viết $\Pr(R_2{=}{-10},O_2{=}1\mid\cdots)$ để khớp dạng "thưởng và biểu diễn kế" của (1). Công thức hiển thị không tính vào số đếm.

**A5. L02-3-07: đưa con số lên trước định nghĩa, nêu giả thiết không đổi theo thời gian** (Mạch dẫn dắt; Từ lý thuyết đến thuật toán)
- Dòng "Trực quan." viết thành: "Mức nhiệt có tính Markov: cạnh Mát–nhanh sang Nóng luôn ½, thưởng 2, mọi bước." Trình tự khi đó đúng: ví dụ có số → phát biểu. Dòng sau định nghĩa rút còn công thức thay số $p(\mathrm N,\tA2\mid\mathrm M,\mathrm{nh})=\tfrac12$. Số đếm gần như không đổi, cần đo lại.
- Thêm "$\ \forall t$" vào cuối công thức hiển thị (không tính vào số đếm). Sinh viên khi đó thấy vì sao vế trái không có $t$.

**A6. L02-3-09: Quá nhiệt và quan hệ môi trường–tác tử** (Liên kết; Ý đồ)
- Công thức hiển thị: $(\mathcal S,\mathcal A,p)=(\{\mathrm M,\mathrm N\},\{\mathrm{ch},\mathrm{nh}\},p),\ \ \mathrm Q\notin\mathcal S$ (Quá nhiệt là trạng thái kết thúc, đã có từ mạch 2).
- Thay hai câu "Theo mức nhiệt, xe đua là MDP hữu hạn." và "Lưu ý: chỉ thấy đèn là quan sát một phần." bằng một câu: "**Lưu ý:** chỉ thấy đèn, môi trường vẫn là MDP này; tác tử quan sát một phần." Ước tính 37 − 19 + 17 ≈ 35/40.

**A7. L02-3-08: tổng theo $r$ chưa làm việc trên ví dụ** (Liên kết ví dụ–toán)
- Mở bảng thành ba hàng $p(\mathrm M\mid s,a)$, $p(\mathrm N\mid s,a)$, $p(\mathrm Q\mid s,a)$ (số trong ô không tính). Mỗi cột cộng bằng 1, hàng Q chuẩn bị cho "$\mathrm Q\notin\mathcal S$" ở L02-3-09. Ô $2\cdot\tfrac12+2\cdot\tfrac12$ khi đó đứng ngay dưới hai số ½ của nó, sinh viên đọc ra được số hạng nào ứng với nhánh nào.
- Thêm dòng: "Xe đua: mỗi $s'$ một thưởng, tổng theo $r$ một số hạng." Khoảng 12 âm tiết, trang lên 39/40, đủ 4 ký hiệu nội dòng. Sinh viên khi đó không phải tự đoán vì sao tổng "không làm gì".
- Tùy chọn cho L02-3-10, nếu muốn kiểm cả vế "suy ra $p(s'\mid s,a)$" của mục tiêu 2 trên deck: dùng biến thể "sang Nóng thưởng 4 hoặc 2, mỗi khả năng 0,25". Khi đó $p(\mathrm N\mid\mathrm M,\mathrm{nh})=0{,}25+0{,}25=0{,}5$ và $r=2{,}5$, đặt phép tính trong công thức hiển thị của "Lời giải:". Cách này dễ vượt 40, cần đo trước khi chọn.

### B. Tinh chỉnh

- **L02-3-03:** "Ý nghĩa: giá trị ghi theo mức nhiệt." nên thành "Ý nghĩa: dự báo và giá trị ghi theo mức nhiệt." (+3 âm tiết, trang đang 40/40, phải bớt chỗ khác). Chữ "dự báo" nối với L02-3-02. Nếu không bớt được thì giữ nguyên.
- **L02-3-07:** dòng "Trực quan." nhắc "cạnh" mà trang không có đồ thị. Cách sửa A1 làm ô đồ thị ở L02-3-01 rõ hơn, nên chỗ nhắc này đỡ hẫng. Không cần thêm hình vào L02-3-07.
- **L02-3-08:** $r$ vừa là mức thưởng vừa là hàm $r(s,a)$. Chú giải (2) có thể ghi "trung bình thưởng $r$ theo xác suất" nếu còn chỗ sau A7.
- **L02-3-10:** câu hỏi và các phương án sai đều tốt (2: lấy một nhánh; 5: cộng mà không nhân xác suất). Câu nối "Chuỗi phần thưởng còn chưa gộp." mở đúng sang mạch 4.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên đều có cách làm trong trần đã ước tính (cần đo lại bằng `dem_mat_do.py`). Một câu hỏi để chọn hướng, không ảnh hưởng điểm: mục tiêu "suy ra $p(s'\mid s,a)$" hiện chỉ được kiểm qua bảng ở L02-3-08. Tác giả có muốn L02-3-10 kiểm cả vế này (biến thể ở cuối A7), hay để Bài tập 02.9, 02.10 đảm nhận?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề (L02-3-01) và lý do của tính Markov (L02-3-03) đã có trên mặt trang, còn thiếu lý do cần kích thước cố định (L02-3-06) và ý nối môi trường–tác tử (L02-3-09). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: cách kiểm tính Markov và cách lập $p$ kể được bằng lời, nhưng định nghĩa "$m$ bước" mâu thuẫn với hình cửa sổ và số ¼ không có đường tính (L02-3-06); L02-3-05 chưa có tiêu chí phân loại. |
| Mạch dẫn dắt | 8 | Mốc 8: các trang đều có câu nối và đẩy câu hỏi lên, còn chỗ chuyển L02-3-05 → L02-3-06 thiếu lý do và con số ở L02-3-07 đứng sau định nghĩa (lệch nhẹ NT-RL-14). |
| Trực quan hóa | 8 | Mốc 8: hình L02-3-01 và L02-3-06 mang ý chính, nhưng hình cửa sổ còn thiếu đường tính, và quan hệ MDP–đèn–tác tử ở L02-3-09 vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: đẳng thức Markov và $p$ có chú giải và dòng thay số, còn tổng theo $r$ (L02-3-08) và vị trí của Quá nhiệt trong bộ $(\mathcal S,\mathcal A,p)$ (L02-3-09) chưa có nghĩa trên ví dụ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định nghĩa có trực quan và dòng thay số, Mệnh đề có ý tưởng chứng minh đủ tiền đề, phản ví dụ cửa sổ đã có; chỉ còn số ¼ thiếu đường tính. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: thấy tính Markov của mức nhiệt sinh ra dạng $p(s',r\mid s,a)$, còn giả thiết không đổi theo thời gian (vì sao bỏ được $t$) chưa có trên L02-3-07. |
