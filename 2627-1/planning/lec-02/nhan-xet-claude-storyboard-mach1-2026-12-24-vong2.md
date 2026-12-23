# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 18 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10, L02-01-01, L02-01-06, L02-01-03, L02-7-01, L02-01-04, L02-2-05, L02-02-08, L02-01-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard Bài 02, mạch 1 "Mở đầu" (`L02-1-01` … `L02-1-10`), bản sau chỉnh sửa

Bản này mô tả các hình mới (`racing-mdp.svg`, `inventory-day.svg`, `gym-step.svg`) và nhãn việc của `chapter-structure-slide.svg`, nên lần này tôi kể lại được từ storyboard, không phải giả định nội dung hình. Với `chapter-structure-slide.svg`, storyboard chỉ nói thêm nhãn việc. Nó không nói hình có bao nhiêu khối và có mũi tên phụ thuộc hay không.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 01, giá trị của thế cờ tính được nhờ hai điều kiện: thấy cả bàn cờ, và ván dừng sau tối đa năm nước (`L02-1-05`). Xe đua phá cả hai điều kiện. Đèn báo tắt ở cả Mát lẫn Nóng, nên người lái không phân biệt được hai trạng thái này. Còn vòng chậm ở Mát cho +1 mỗi bước, nên lượt có thể không dừng (`L02-1-06`, `L02-1-10`). Muốn mỗi cách lái có một giá trị thì cần "thông tin đủ" và "tổng hữu hạn", cũng là hai vế của luận điểm ở bìa. Kho hàng và Gymnasium cho thấy cùng cách đặc tả này dùng được ngoài ví dụ. Từ ba tương tác đó, bài nêu câu hỏi chung, và sơ đồ ở `L02-1-04` cho biết thứ tự xử lý: ghi từng bước → đủ để dự báo → tổng hữu hạn → lấy kỳ vọng → thưởng đúng ý.

Những chỗ chưa kể được:

- **Vì sao "thông tin đủ" cần cho giá trị:** không rút ra được từ trang chiếu (`L02-1-05`). Cột "Cần" chỉ nêu tên điều kiện, không nói điều kiện dùng vào việc gì. Câu nối "Bài 01 dựa vào hai điều kiện" không nói dựa vào để làm gì. Hàng "Dừng" thì hiểu được: không dừng thì tổng không hữu hạn. Hàng "Thấy" phải nhớ Mệnh đề 01.14 của Bài 01.
- **Người lái thấy gì:** hai trang nói ngược nhau. `L02-1-05` ghi xe đua "Thấy: đèn báo", `L02-1-06` vẽ đèn tắt ở M và N. Nhưng ở `L02-1-08`, ô dưới "quan sát" lại ghi "mức nhiệt". Sinh viên không biết người lái thấy đèn hay thấy mức nhiệt.
- **Mạch nào sửa điều kiện nào:** phải đoán (`L02-1-04`, `L02-1-05`). "tổng hữu hạn" trùng đúng nhãn sơ đồ. "thông tin đủ" thì phải tự ghép với nhãn "đủ để dự báo". Thứ tự phụ thuộc giữa các khối không rút ra được, vì storyboard không nói hình có mũi tên.

### 2. Phương pháp: đặc tả một tương tác

Bài này không có thuật toán. Theo quyết định đã chốt, tôi chấm phần này theo cách đặc tả bài toán.

- **Ý tưởng trong một câu:** ghi người ra quyết định thấy gì, chọn gì, được thưởng gì và tương tác dừng khi nào. Sau đó kiểm tra cái thấy có đủ để dự báo không, và tổng thưởng có hữu hạn không.
- **Làm gì, kể từng bước:**
  - Xe đua (`L02-1-06`): mỗi cạnh ghi hành động, xác suất, phần thưởng. Q viền đôi là nơi kết thúc. Đèn cạnh mỗi nút là cái người lái thấy.
  - Kho (`L02-1-07`): tối nay còn bao nhiêu hàng là trạng thái, lượng đặt là hành động, doanh thu trừ chi phí là phần thưởng. Hàng về buổi sáng, nhu cầu ngẫu nhiên, rồi tới lượng tồn tối mai.
  - Gymnasium (`L02-1-08`): `step(a)` trả quan sát, phần thưởng và hai cờ dừng.
- **Vì sao giải được vấn đề:**
  - Ở `L02-1-07` kể được: nhu cầu độc lập nên hàng tồn đủ để dự báo (điều kiện "Thấy" giữ), không có ngày cuối nên lượt không dừng (điều kiện "Dừng" bị phá).
  - Ở `L02-1-08`, không rút ra được từ trang chiếu vì sao phải tách `truncated` khỏi trạng thái kết thúc, và tách ra thì ảnh hưởng gì tới tổng thưởng. Trang cũng không nói đầu ra nào ứng với "Thấy", đầu ra nào ứng với "Dừng".
- **"Cùng khuôn" là khuôn nào:** phải tự ghép (`L02-1-06` … `L02-1-08`). Ba hình gọi các ô theo ba cách khác nhau:
  - `L02-1-06`: "hành động · xác suất · thưởng";
  - `L02-1-07`: "tồn", "đặt hàng", "doanh thu − chi phí";
  - `L02-1-08`: "quan sát", "phần thưởng", `terminated`, `truncated`.

  Không hình nào gắn cùng một nhãn cho cùng một ô của khuôn.
- **Khác Tic-tac-toe ở đâu:** xe đua có xác suất trên cạnh, có trạng thái ẩn sau đèn và có thể không dừng. Gymnasium tách hai kiểu dừng, còn Tic-tac-toe chỉ có một. Tôi kể được sự khác biệt, nhưng lý do phải tách hai kiểu dừng thì không (xem trên).
- **Ô "hết số bước" của xe đua (`L02-1-08`):** phải đoán. Ví dụ xe đua chưa từng có giới hạn số bước.

### 3. Công thức chính

- **$G_t=R_{t+1}+\dots+R_T$ (`L02-1-02`):**
  - $R$ là số trên các cạnh của đồ thị (+1, +2, −10).
  - $T$ là lúc xe vào Q.
  - Với vòng chậm ở Mát, tôi tự suy ra được rằng không có $T$ và tổng là $1+1+\cdots$. Trên trang không có dòng thay số nào viết ra điều này. Lời giải ở `L02-1-10` chỉ nói "không lái nhanh ở Nóng", không nói gì về tổng.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$ (`L02-1-02`):** kỳ vọng của tổng bằng tổng kỳ vọng. Công thức này sẽ dùng vào việc gì thì không rút ra được từ trang chiếu (`L02-1-02`).
- **$\sum_k\gamma^k=1/(1-\gamma)$ (`L02-1-02`):** tổng vô hạn số hạng vẫn có thể hữu hạn khi trọng số giảm dần. Ý "chuỗi này cứu tổng $1+1+\cdots$" không rút ra được từ trang chiếu (`L02-1-02`, `L02-1-10`). Tác giả cố ý không thêm cụm "cho tổng vô hạn" vì lo trung vị âm tiết. Bên dưới có cách sửa không tăng số âm tiết.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Mục cũ | Đề xuất | Trạng thái | Nhận xét |
|---|---|---|---|
| D1 | Ghi nguồn ứng dụng trên mặt trang | **Đã làm, tốt** | Câu nối `L02-1-07` ghi "Szepesvári (2010)", câu nối `L02-1-08` ghi "Gymnasium 1.4.0". Nguồn nằm trong câu, không thành dòng chú thích rời. |
| D2 | Đổi thứ tự: ứng dụng trước câu hỏi trung tâm | **Đã làm, tốt** | Thứ tự bài toán → ví dụ → kho → Gymnasium → câu hỏi trung tâm → câu hỏi. Câu nối của kho chỉ về đồ thị đứng ngay trước. |
| D3 | Nói mỗi điều kiện dùng vào việc gì; thêm nhãn việc vào sơ đồ neo | **Làm một phần** | Có cột "Cần" ở `L02-1-05` và năm nhãn việc ở `L02-1-04`. Nhưng cột "Cần" nêu điều kiện, không nêu lý do (lời "Câu chuyện" nói bảng "nói mỗi điều kiện dùng vào đâu" là chưa đúng). "thông tin đủ" lệch chữ với nhãn "đủ để dự báo". Storyboard không nói sơ đồ có mũi tên phụ thuộc. |
| D4 | Vẽ đèn báo trên đồ thị | **Đã làm, tốt** | Đèn tắt ở M và N, sáng ở Q. Hàng "Thấy" giờ nhìn được trên hình. |
| D5 | Vẽ một ngày của kho và lời gọi `step`, nối với hai điều kiện | **Kho tốt, Gymnasium một phần** | Kho có dòng thời gian và hai câu nói điều kiện nào giữ, điều kiện nào bị phá. Gymnasium có hình, nhưng không nói đầu ra nào ứng với "Thấy" hay "Dừng". Ô "mức nhiệt" mâu thuẫn với "đèn báo" ở `L02-1-05`. |
| D6 | Mô tả hình xe đua, chú giải, sự đánh đổi nhanh/chậm | **Đã làm, tốt** | Có chú giải, nhãn cạnh cùng dạng, nét liền/đứt thay cho màu (đúng NT32), câu nối nói sự đánh đổi. Vòng M–chậm chỉ ghi "+1 mỗi bước", bỏ "không dừng". Bỏ như vậy hợp lý vì để câu hỏi ở `L02-1-10` cho sinh viên tự phát hiện. |
| D7 | Cho $\gamma$ và chuỗi hình học có nghĩa; nối $G_t$ với "tổng $n$ sau $n$ bước" | **Chưa làm** | `L02-1-02` giữ nguyên vì lo trung vị âm tiết. Lời giải ở `L02-1-10` không có dòng nói về tổng. |
| D8 | Câu hỏi phải đọc đồ thị | **Đã làm, tốt** | Ba phương án; (A) bắt hiểu nhầm "thưởng lớn thì tổng vô hạn". Còn một chỗ mơ hồ ở chữ "không dừng" (xem dưới). |
| Tinh chỉnh | Trang câu hỏi trung tâm chỉ có hộp; thống nhất số đếm `L02-1-03`; ghi chú về M, N, Q | **Đã làm** | `L02-1-09` chỉ còn hộp "Câu hỏi:"; `L02-1-03` = 54, khớp phần chung; ghi chú về M/N/Q có trong mục "Lý do". |

Tóm lại, sáu trên tám điểm trừ đã được sửa tốt hoặc gần hết. Hai chỗ còn lại là lý do của điều kiện "Thấy" (D3) và nghĩa của các công thức nhắc lại (D7). Lần sửa này cũng sinh ra một lỗi mới: hai trang ghi khác nhau về cái người lái thấy.

---

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Không có listing, không có chạy tay, không mang `data-thuat-toan`. |
| Mở đầu có bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt | `L02-1-05`, `L02-1-06`, `L02-1-07` (Szepesvári 2010), `L02-1-08` (Gymnasium 1.4.0). Nguồn đã lên mặt trang. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp dụng trực tiếp cho mạch 1 | Mạch 1 giao vấn đề cho các mạch sau qua nhãn ở `L02-1-04`. Chỉ lệch ở cách gọi (xem D3′). |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt | `L02-1-10`, câu hỏi đọc đồ thị, lời giải hiện dần. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Không áp dụng cho mạch 1 | Nằm ở `L02-6-12`, `L02-6-13` theo phần chung. |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt | `L02-1-02` nhắc tính tuyến tính và chuỗi hình học, không nhắc hệ thức một bước. |

Không có chỗ nào lệch trình tự. Thứ tự "ứng dụng → vấn đề trung tâm" theo quyết định TB20 đã chốt.

---

## Vấn đề còn lại và đề xuất

Không đề xuất nào thêm trang. Mạch vẫn 10 trang, deck vẫn 70 trang. Số âm tiết dưới đây là ước lượng, cần đếm lại bằng `dem_mat_do.py`.

### Ưu tiên 1: chỗ sinh viên chưa tự kể lại được

**`L02-1-05` và `L02-1-08`: thống nhất cái người lái thấy.**
- Ở `gym-step.svg`, ô dưới "quan sát" của xe đua đổi "mức nhiệt" thành **"đèn báo"**, cho khớp với `L02-1-05` và đèn trên `L02-1-06`. Cách đọc "thấy mức nhiệt" đã có chỗ ở mạch 3, nơi hai biểu diễn được so sánh.
- Trong cùng hình, ô "hết số bước" đổi thành **"hết 100 bước"**, dùng đúng giới hạn của câu hỏi ở `L02-2-07`. Nhãn dài 3 âm tiết, không tính vào số đếm.

**`L02-1-05`: nói hai điều kiện dùng vào việc gì, và gọi đúng tên như sơ đồ neo.**
- Câu nối: "Bài 01 ghi giá trị theo thế cờ nhờ hai điều kiện." (12 âm tiết, thay câu 7 âm tiết hiện tại). Câu này cho sinh viên lý do của hàng "Thấy": giá trị được ghi theo cái người chơi thấy, nên cái thấy phải đủ.
- Ô "Cần" của hàng Thấy đổi "thông tin đủ" thành **"đủ để dự báo"**. Cụm này khi đó trùng ba chỗ: nhãn sơ đồ ở `L02-1-04`, ô của bảng, và câu "hàng tồn đủ để dự báo" ở `L02-1-07`. Hàng Dừng đã trùng sẵn ("tổng hữu hạn").
- Ước lượng 30 − 7 + 12 + 1 = 36, dưới trần 40.

**`L02-1-06` … `L02-1-08`: cho thấy "khuôn" trên cả ba hình.**
- Gắn cùng một cặp thẻ nhỏ, cùng hình dạng và màu trung tính, trên ba hình:
  - **"Thấy"** gắn ở biểu tượng đèn (`racing-mdp.svg`), ở "tồn tối nay $s$" (`inventory-day.svg`) và ở mũi tên "quan sát" (`gym-step.svg`);
  - **"Dừng"** gắn ở nút Q và vòng M–chậm, ở mũi tên "…" sang ngày sau, và ở dấu ngoặc ôm `terminated`, `truncated`.
- Hai thẻ chính là hai hàng của bảng `L02-1-05`. Sinh viên lật qua ba trang và thấy cùng hai câu hỏi được trả lời trên ba tương tác. Câu "cùng khuôn" khi đó có hình làm chứng.
- Thẻ dài 1 âm tiết, không tính vào số đếm. Nếu muốn đủ khuôn, thêm "Chọn" và "Thưởng".

**`L02-1-08`: nói vì sao `truncated` khác kết thúc.**
- "**Lưu ý:** `truncated` chỉ dừng chương trình, xe chưa vào trạng thái kết thúc."
- Ước lượng 19 − 9 + 14 = 24, dưới trần 30. Câu này cho sinh viên lý do của "Lưu ý:": xe vẫn chạy tiếp được, chỉ phần ghi bị cắt. Nó chuẩn bị đúng cho `L02-2-05`.

### Ưu tiên 2: nối công thức với ví dụ (D7 chưa xử lý)

**`L02-1-10`: lời giải nêu tổng của (B).**
- "**Lời giải:** (B), (C): không nhanh ở Nóng; (B) cho $G_0=1+1+\cdots$." (fragment)
- Đây là dòng thay số duy nhất của mạch. Nó nối $G_t$ ở `L02-1-02` với vòng chậm, và cho thấy $T$ không còn.
- Ước lượng khoảng 40, đúng trần. Nếu vượt, rút câu nối thành "Ghi từng bước để biết lúc dừng." (7 âm tiết).
- Đồng thời đổi câu hỏi thành "Cách lái nào làm xe chạy mãi?". Số âm tiết không đổi ("chạy mãi" thay "không dừng"). Câu mới bỏ được chỗ mơ hồ: với (A), vẫn có một đường đi xác suất 0 ở lại Mát mãi. Đọc "không dừng" theo nghĩa "có thể không dừng" của `L02-1-05` thì (A) cũng có vẻ đúng.

**`L02-1-02`: cho dòng nhắc lại một mục đích mà không thêm âm tiết.**
- "**Nhắc lại:** cho giá trị và cho tổng vô hạn:" thay "**Nhắc lại:** kỳ vọng tuyến tính, chuỗi hình học:". Cả hai đều 10 âm tiết, trang vẫn 29.
- Tên của hai công thức sinh viên đọc được từ chính công thức hiển thị. Mục đích của chúng thì hiện không có ở đâu. Vế "tổng vô hạn" nối thẳng với $G_0=1+1+\cdots$ ở `L02-1-10`.

### Ưu tiên 3: tinh chỉnh

- **`L02-1-04`:** ghi trong storyboard số khối của `chapter-structure-slide.svg` và việc có mũi tên phụ thuộc giữa các khối hay không. Ghi chú bài giảng nói mũi tên chỉ thứ tự phụ thuộc, ví dụ "lợi tức cần phần thưởng ghi đúng chỉ số". Có mũi tên thì sinh viên kể được vì sao thứ tự các mạch là như vậy.
- **`L02-1-06`:** vòng M–chậm tô đậm nhưng trang chưa nói vì sao, phải đợi tới `L02-1-10`. Chấp nhận được vì để dành cho câu hỏi. Có thể gắn thẻ "Dừng" như đề xuất trên để sinh viên có gợi ý.
- **`L02-1-07`:** nhánh "doanh thu − chi phí" là phần thưởng, nên tô màu `term-a` như quy tắc màu trong hình (NT32). Trên hình có $s'$, ký hiệu chưa xuất hiện trước đó. Có thể giữ nhãn chữ "tồn tối mai" mà bỏ $s'$, vì mẫu chuyển chỉ có ở mạch 2.
- **`L02-1-08`:** hình CartPole không có nhãn tên. Nếu giữ, ghi "CartPole" cạnh hình (2 âm tiết) để sinh viên tra được trong tài liệu Gymnasium.

---

## Các điểm trừ theo tiêu chí

| Mã | Trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|---|
| D9 (mới) | `L02-1-05`, `L02-1-08` | Liên kết ví dụ–toán; Hiểu trực quan thuật toán | Người lái thấy "đèn báo" ở `1-05`, `1-06` nhưng thấy "mức nhiệt" ở `1-08`. | Đổi ô thành "đèn báo"; "hết số bước" → "hết 100 bước". |
| D3′ | `L02-1-04`, `L02-1-05` | Ý đồ của mạch; Từ lý thuyết đến thuật toán | Cột "Cần" nêu điều kiện, không nêu lý do. "thông tin đủ" lệch chữ với nhãn "đủ để dự báo". Mũi tên phụ thuộc chưa được mô tả. | Câu nối mới; ô "đủ để dự báo"; mô tả mũi tên trong storyboard. |
| D5′ | `L02-1-08` | Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh | Không nói đầu ra nào ứng với Thấy/Dừng. "Lưu ý" không có lý do. | Thẻ "Thấy"/"Dừng"; câu "chỉ dừng chương trình, xe chưa vào trạng thái kết thúc". |
| D10 (mới) | `L02-1-06` … `L02-1-08` | Trực quan hóa | "Cùng khuôn" không nhìn thấy được: ba hình gọi các ô theo ba cách. | Cùng bộ thẻ trên ba hình. |
| D7 | `L02-1-02`, `L02-1-10` | Liên kết ví dụ–toán | Không có dòng thay số nối $G_t$ với ví dụ. $\mathbb E$ và chuỗi hình học chưa có mục đích. | Lời giải có $G_0=1+1+\cdots$; dòng "Nhắc lại" mới, cùng số âm tiết. |
| D8′ | `L02-1-10` | Mạch dẫn dắt | "không dừng" mơ hồ với phương án (A). | "Cách lái nào làm xe chạy mãi?" |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách làm trái luật cố định. Có một câu hỏi làm rõ, không tính vào điểm:

1. Luật cố định chỉ nêu "trang nội dung nhắm 30, trần 40". Mục "trung vị ≤ 30" là quy ước của storyboard, và đây là lý do `L02-1-02` không thêm "cho tổng vô hạn". Đề xuất ở trên giữ nguyên 29 âm tiết nên không đụng tới quy ước này. Nếu tác giả coi trung vị là luật cứng, xin cho biết để lần sau tôi chỉ đề xuất các cách sửa không đổi số âm tiết.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được vấn đề, hai điều kiện và kế hoạch từ trang, nhưng lý do "thông tin đủ" cần cho giá trị vẫn phải nhớ Bài 01 (`L02-1-05`). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được cách đặc tả trên xe đua và kho, nhưng ở `L02-1-08` không thấy đầu ra nào ứng với Thấy/Dừng, không thấy vì sao tách `truncated`, và ô "mức nhiệt" mâu thuẫn với "đèn báo". |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đúng trình tự NT-RL-14, mỗi trang đẩy câu hỏi thêm một bước; còn chữ "không dừng" mơ hồ ở `L02-1-10` và vòng tô đậm ở `L02-1-06` chưa có lý do trên trang. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình đã được vẽ (đèn, vòng chậm, một ngày của kho, `step`), nhưng "cùng khuôn" chưa nhìn thấy được qua ba hình và một ô của `gym-step.svg` sai với ví dụ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $R$ và $T$ của $G_t$ đọc được trên đồ thị, nhưng không có dòng thay số, còn $\mathbb E$ và chuỗi hình học ở `L02-1-02` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: "đèn không đủ" và "lượt có thể không dừng" đã có hình làm chứng, kho có lý do "nhu cầu độc lập"; còn "Lưu ý" ở `L02-1-08` chỉ là khẳng định. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: nhãn việc ở `L02-1-04` nối hai điều kiện với các mạch sau; còn lệch chữ "thông tin đủ"/"đủ để dự báo" và chưa rõ có mũi tên phụ thuộc. |
