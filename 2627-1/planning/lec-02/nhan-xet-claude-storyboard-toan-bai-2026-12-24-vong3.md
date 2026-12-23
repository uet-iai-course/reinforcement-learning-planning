# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 67 trang (L02-6-12, L02-6-13, L02-1-09, L02-7-02, L02-1-03, L02-1-10, L02-2-04, L02-2-07, L02-1-05, L02-2-01, L02-3-01, L02-3-04, L02-3-05, L02-3-06, L02-3-08, L02-3-10, L02-3-07, L02-4-07, L02-4-08, L02-4-01, L02-5-04, L02-5-06, L02-5-08, L02-5-11, L02-5-01, L02-6-04, L02-6-11, L02-6-01, L02-1-06, L02-1-07, L02-1-08, L02-7-04, L02-2-06, L02-2-02, L02-2-05, L02-2-03, L02-3-02, L02-3-03, L02-3-09, L02-4-02, L02-4-04, L02-4-05, L02-4-03, L02-4-06, L02-5-03, L02-5-07, L02-5-02, L02-5-05, L02-5-09, L02-5-10, L02-6-02, L02-6-03, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-1-01, L02-2-00, L02-3-00, L02-4-00, L02-5-00, L02-6-00, L02-7-00, L02-1-04, L02-7-01).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 02, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-09). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong năm tệp và đối chiếu từng đề xuất cũ. Dưới đây là báo cáo.

# Rà soát storyboard Bài 02 (bản 3): Giao diện tác tử–môi trường

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và dòng "hình:" trong `storyboard-cac-mach.md`, kể cả lệnh sửa hình bản 3.)*

### 1. Ý đồ của bài

Ở Bài 01, giá trị thế cờ tính được nhờ hai điều kiện: X thấy cả bàn cờ, nên thông tin đủ để dự báo; ván dừng sau tối đa năm nước, nên tổng hữu hạn (L02-1-05). Xe đua phá cả hai điều kiện. Người lái chỉ thấy đèn, mà đèn tắt ở cả Mát lẫn Nóng. Lái chậm mãi thì xe không bao giờ dừng (L02-1-06, có thẻ "Thấy" và "Dừng"). Kho hàng và Gymnasium dùng cùng khuôn đặc tả (L02-1-07, L02-1-08), nên câu hỏi chung là: mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định (L02-1-09)? Bài đi qua năm việc: ghi từng bước → đủ để dự báo → tổng hữu hạn → lấy kỳ vọng → thưởng đúng ý. Mỗi mũi tên của sơ đồ ghi chỗ thiếu mà ô sau phải lấp (L02-1-04, L02-7-01).

Phần này kể lại được. Còn hai chỗ phải đoán:
- **L02-1-10, L02-2-01.** Câu "không có bước cuối, nên ghi từng bước" không nói vì sao "chạy mãi" buộc phải ghi theo bước. Tôi phải tự nghĩ ra lý do: không có kết quả cuối ván để chấm.
- **L02-1-04.** Nhãn mũi tên "đèn không đủ" xuất hiện khi tôi chưa biết đèn là gì. Đèn chỉ xuất hiện ở L02-1-06.

### 2. Các cách đặc tả và cách tính (bài không có thuật toán)

**(a) Mẫu chuyển, ranh giới, quỹ đạo, kết thúc và cắt lượt (mạch 2).**
- Ý tưởng: mỗi bước có bốn đại lượng. Tác tử chọn hành động khi chưa biết phần thưởng, nên phần thưởng mang chỉ số t+1.
- Tác tử chỉ chọn hành động. Môi trường trả phần còn lại. Luật thưởng nằm ngoài tác tử, vì nếu sửa được luật thưởng thì tác tử sẽ "tự nâng thưởng" (hình L02-2-03).
- Nối các bước thành quỹ đạo, nhân các xác suất được ⅛. Xe vào Q ở T = 4 là kết thúc. Chương trình dừng khi chưa kết thúc là cắt lượt.
- Khác Bài 01: có thêm loại nhiệm vụ tiếp diễn.
- **Phải đoán (L02-2-05):** dấu ✗ đặt trên đoạn "thưởng vẫn có". Tôi đọc là "phần thưởng không còn", tức là hình đang ủng hộ "quy ước Bài 01", ngược với ý định.
- **Phải đoán (L02-1-08 → L02-2-07):** dòng "Lưu ý:" nói `truncated` có nghĩa là xe chưa kết thúc. Ở L02-2-07, bước 100 vừa chạm giới hạn vừa vào Q. Nếu nghĩ theo hai cờ của Gymnasium thì (C) "cả hai" nghe cũng hợp lý.

**(b) Kiểm tra tính Markov (L02-3-01 … L02-3-05).**
- Ý tưởng: lấy hai lịch sử có cùng biểu diễn. Nếu chúng cho hai dự báo khác nhau thì biểu diễn không đủ.
- Hình đã ghi các cột "đèn · lái · thưởng · đèn" và "0: tắt". Nhờ vậy tôi đọc được hai lịch sử (0, ch, 1, 0) và (0, nh, 2, 0), cho xác suất đèn sáng là 0 và ½.
- Lịch sử đầy đủ luôn đạt. Quan sát đầy đủ cũng đạt. Đèn hỏng ở phần (b).
- Kể lại được đủ. Chỉ còn một chỗ nhỏ: ký hiệu O₂ trong dòng thay số ở L02-3-02 đến trước khi L02-3-03 gọi tên "quan sát".

**(c) Cửa sổ quan sát (L02-3-06).**
- Khung bao O₁, A₁, R₂, O₂ ở cả hai dải. Lần lái nhanh nằm ngoài khung. Hai dự báo là 0 và ¼, nên kích thước cố định không bảo đảm tính Markov.
- Kể lại được. Mặt trang nói "m quan sát cuối", còn khung trong hình bao cả hành động và phần thưởng xen giữa. Hình nói đủ, chữ thì chưa.

**(d) Hàm động lực, xác suất chuyển, phần thưởng kỳ vọng, MDP (L02-3-07 … L02-3-09).**
- Ý tưởng: theo mức nhiệt, "Mát–nhanh sang Nóng luôn ½, thưởng 2". Vì vậy luật của xe là một bảng bốn biến.
- Cộng bảng theo r thì được xác suất chuyển. Nhân r với xác suất rồi cộng thì được phần thưởng kỳ vọng.
- **Không rút ra được từ trang chiếu (L02-3-09):** vì sao Q ∉ 𝒮. Trang có ký hiệu nhưng không có lý do.
- **Phải đoán (L02-3-08):** "(1) gộp theo r" làm gì. Ở xe đua, mỗi cạnh chỉ có một mức thưởng, nên tổng theo r chỉ có một số hạng.

**(e) Chiết khấu và tính ngược lợi tức (mạch 4).**
- Ý tưởng: chờ thêm một bước thì nhân thêm γ, nên tổng về 2. Trạng thái hấp thụ làm mọi lượt thành chuỗi vô hạn có G_T = 0. Trọng số cũng đọc được như xác suất còn chạy.
- Cách làm: đi ngược "×½ rồi +R", được −10, −3, −0,5, 1,75. Kiểm lại bằng cộng trực tiếp và bằng chặn 20.
- Kể lại được đủ.

**(f) Tính v_π, q_π bằng phân phối của S_k (mạch 5).**
- Ý tưởng: cùng một cách lái cho nhiều lợi tức, nên lấy trung bình. Kỳ vọng của tổng là tổng các kỳ vọng.
- Cách làm: bước sau ở Mát với xác suất ½, nên thưởng trung bình là ½·r(M, nh) + ½·r(N, ch) = 1,5. Từ đó v(M) = 3,5 và v(N) = 2,5.
- Ấn định hành động đầu là chậm thì được 2,75 < 3,5. Phép so này là điều khiển, còn tính giá trị là dự đoán. Không dùng hệ thức một bước.
- Kể lại được đủ. L02-5-04 nay gọi tên r(s, a). Chỉ còn một chỗ vênh nhỏ: câu nối ở L02-5-01 viết "4 hoặc 3", trong khi bảng đã có hàng "giữa 3 và 4".

**(g) Cộng hằng số, chi phí mỗi bước (L02-6-02 … L02-6-05).**
- Thưởng chỉ khi thắng thì thưa, nên người thiết kế muốn sửa. Cách sửa an toàn phải giữ thứ tự các chính sách.
- Khi lượt không kết thúc, mọi giá trị dịch cùng một lượng. Ở xe đua, nếu c > 12,5 thì lái nhanh ở Nóng (vào Quá nhiệt) lại có giá trị lớn hơn.
- **Phải đoán (L02-6-03):** "thứ tự giữ" chỉ được minh họa bằng một chính sách (luôn chậm, từ 2 thành 0). Không có cặp nào để so thứ tự.
- **Phải đoán (L02-6-13):** cách sửa (c) chính là chi phí mỗi bước của L02-6-04, nhưng trang không gọi tên. Trang cũng không nói vì sao chi phí giúp ở mê cung mà lại hại ở xe đua (ở mê cung, dừng sớm là về đích).

**(h) Định hình theo thế năng (L02-6-06 … L02-6-10).**
- Ý tưởng: thưởng thêm dạng hiệu thì "lên thế năng thì cộng, xuống thì trừ", nên đi một vòng không được lợi.
- Đồ thị nhỏ ghi F trên năm cạnh. Tổng co lại về −Φ(M) = −1, rồi v′ = v − Φ, nên thứ tự giữ nguyên.
- **Phải đoán (L02-6-07):** Φ đo gì. Trang chỉ nói "thế năng, 0 khi kết thúc".
- **Phải đoán (L02-6-08):** câu nối "về Mát được cộng" đứng ngay trên dòng số duy nhất, F(M, ch, M) = −½. Ở lại Mát thì không "lên" cũng không "xuống", vậy mà vẫn bị trừ. Phải nhìn đồ thị nhỏ (N→M +½) mới thấy câu nối đúng.

**(i) Bài tổng hợp 02.21 (L02-6-12, L02-6-13).** Kể lại được: phần thưởng chỉ nói "thoát", nên mọi độ dài đường đi có cùng G₀ = 1. Có hai cách sửa.

### 3. Các công thức chính

| Công thức (trang) | Mỗi thành phần đo gì, làm gì | Kể lại được? |
|---|---|---|
| (S_t, A_t, R_{t+1}, S_{t+1}) (2-02) | bốn nhãn; chỉ số t+1 vì thưởng đến sau hành động; thay số (M, nh, 2, N) | được |
| ½·½·½·1 = ⅛ (2-04) | mỗi thừa số là xác suất một cạnh, với dãy hành động đã cho | được |
| Đẳng thức Markov (3-02) | (1), (2) là dự báo theo h và theo h′; thay số 0 ≠ ½ | được (hình 3-01 đã ghi cách mã hóa) |
| p(s′, r \| s, a) (3-07) | bốn nhãn; thay số ½ | được |
| p(s′ \| s, a), r(s, a) (3-08) | (1) gộp theo r, (2) trung bình theo xác suất; ô (M, nh) cho 2 | **(1) phải đoán: ở xe đua tổng theo r chỉ có một số hạng** |
| (𝒮, 𝒜, p) (3-09) | bộ các tập hữu hạn và bảng p | **Q ∉ 𝒮: không rút ra được lý do** |
| G_t = Σ γ^k R_{t+k+1} (4-02) | (1) trọng số, (2) phần thưởng; 1 + ½ + ⋯ = 2 | được |
| Truy hồi, chặn (4-06) | (1) thưởng kế, (2) lợi tức sau, (3) tổng cột; chặn 20 | được |
| Pr_π(quỹ đạo) (5-03) | (1) tác tử chọn, (2) môi trường phản hồi; nhánh tô ¼ | được |
| E[G₀] = Σ γ^k E[R_{k+1}] (5-04) | (1) trọng số, (2) thưởng trung bình, tính bằng r(·,·) | được |
| v_π (5-05), q_π (5-09) | theo chính sách · lợi tức · điểm xuất phát; hành động đầu ấn định | được |
| G′ = G + b/(1−γ) (6-03) | (1) tổng trọng số; luôn chậm 2 → 0 | được; **"thứ tự giữ" chưa có cặp để so** |
| v′ = v + b·E[Σ_{k<T} γ^k] (6-05) | (1) là 2 khi chậm, 1 khi nhanh | được |
| F = γΦ(s′) − Φ(s) (6-07, 6-08) | (1) thế năng sau, đã chiết khấu; (2) thế năng trước; F trên năm cạnh | được về phép tính; **Φ đo gì phải đoán** |
| v′ = v − Φ (6-09, 6-10) | (1) chung cho mọi chính sách; bảng hai chính sách | được |

## Đề xuất lần trước: đã làm đến đâu

| # | Đề xuất trước | Trạng thái | Nhận xét |
|---|---|---|---|
| P1 | Cửa sổ L02-3-06 mâu thuẫn với hình | **Đã làm, tốt** | "m quan sát cuối"; khung bao O₁…O₂; có "nhanh: ở ngoài", "Nóng: ½ → ¼". Hai số 0 và ¼ đúng (khớp công thức 2^{-(1+j)} với j = 1 của ghi chú). |
| P2 | Φ thiếu nghĩa, câu nối L02-6-08 sai hướng | **Làm phần lớn** | "Trực quan." ở L02-6-07 đã sửa, đồ thị F trên năm cạnh đã thêm, câu nối không còn "giữ xe mát". Còn hai chỗ: Φ đo gì, và câu nối "về Mát được cộng" đứng trên dòng −½. |
| P3 | Cách mã hóa lịch sử | **Đã làm, tốt** | Nhãn cột "đèn · lái · thưởng · đèn" và chú thích "0: tắt", "1: sáng". |
| P4 | Nhãn hình L02-2-05 | **Làm, sinh chỗ mơ hồ mới** | Dòng "Lưu ý:" đã rõ. Nhãn "quy ước Bài 01" và dấu ✗ đã thêm, nhưng ✗ đặt trên "thưởng vẫn có" nên đọc được theo hai nghĩa ngược nhau (xem D2). |
| P5 | Chu trình cộng hằng số thiếu vận dụng | **Làm một phần** | Bài tổng hợp được ghi là vận dụng, (c) thêm "thoát sớm trả ít". Chưa gọi tên "chi phí mỗi bước". Ô "Kiểm tra" vẫn ghi L02-6-11, mà trang này kiểm định hình. |
| P6 | Ví dụ có số của hàm động lực ở xa | **Làm theo cách khác, đủ dùng** | Số "½, thưởng 2" lên câu nối L02-3-07 và lên hình L02-3-01. Không vẽ hình mới, chấp nhận được. |
| P7 | Nối r(s, a) vào L02-5-04 | **Đã làm, tốt** | Có ngay trong ô bảng. |
| P8 | Hàng "diễn biến khác" ở L02-5-01 | **Đã làm** | Câu nối chưa theo kịp ("4 hoặc 3"). |
| P9 | Nhãn "Giới hạn:" ở L02-7-02 | **Đã làm** | Thành câu không nhãn. |
| P10 | Số liệu lệch giữa hai tệp | **Đã làm** | 71 trang, `#/6/13`–`#/6/14`, "bốn khối", sáu ô với năm mũi tên. Còn sót vài chỗ mới (xem D9). |
| P11 | Q ∉ 𝒮 | **Làm một nửa** | Ký hiệu có, lý do chưa có. |
| P12 | Hàng "Tính Markov" ở L02-7-03 | **Chưa làm** | Ô công thức O_t = S_t vẫn lặp lại giả thiết. |
| Câu hỏi 3 | Vế "đúng ý" của câu hỏi trung tâm | Vẫn mở | Xem mục Câu hỏi cho tác giả. |

Mọi lỗi làm hiểu sai của vòng trước (L02-3-06, câu nối L02-6-08, cách mã hóa lịch sử) đã được sửa. Những gì còn lại là chỗ phải đoán, không còn chỗ sai.

## Nhận xét mạch truyện cả bài

### Thứ tự các mạch

Thứ tự 2 → 3 → 4 → 5 → 6 → 7 đi đúng chuỗi phụ thuộc. Chuỗi giới hạn ở mục 7, lệch 22 là cải tiến lớn nhất của bản này. Mỗi mạch kết thúc bằng một giới hạn nói bằng lời, mạch sau mở bằng cùng giới hạn đó có số, và sơ đồ neo ở L02-1-04, L02-7-01 dùng cùng chữ trên mũi tên. Sinh viên thấy được vì sao có mạch kế.

Mạch 5 vẫn là mạch tốt nhất. Mạch 6 (14 trang) mang ba việc. Chu trình con "cộng hằng số" có vấn đề, trực giác, ví dụ và phát biểu, nhưng phần kiểm tra trên mặt trang chưa có (xem D6).

### Câu hỏi và đầu ra của từng mạch, như sinh viên đọc được

| Mạch | Câu hỏi đọc được | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | Vì sao cách của Bài 01 không dùng được cho xe đua? | hai điều kiện bị phá, đồ thị đủ luật, câu hỏi trung tâm | tốt; nhãn "đèn không đủ" ở L02-1-04 đến sớm |
| 2 | Ghi một bước, một lượt và chỗ dừng thế nào? | mẫu chuyển, ranh giới, quỹ đạo ⅛, kết thúc và cắt lượt, hai loại nhiệm vụ | lý do vào mạch còn mỏng; dấu ✗ ở L02-2-05 mơ hồ |
| 3 | Khi nào thông tin hiện tại đủ để dự báo, và luật viết ra sao? | 0 ≠ ½, mệnh đề, cửa sổ 0 và ¼, bảng p và r, MDP | tốt; còn Q ∉ 𝒮 |
| 4 | Gộp tổng vô hạn thành một số thế nào? | G_t, trạng thái hấp thụ, xác suất còn chạy, truy hồi, 1,75, chặn 20 | tốt |
| 5 | Lợi tức ngẫu nhiên thì lấy số nào? | v = (3,5; 2,5), q = 2,75, dự đoán và điều khiển | tốt |
| 6 | Giá trị có đo đúng điều cần đạt không? | ngưỡng 12,5; F trên các cạnh; v′ = v − Φ; bài tổng hợp | Φ chưa có nghĩa; cộng hằng số chưa có cặp để so thứ tự |
| 7 | Trả lời câu hỏi trung tâm | sơ đồ có giới hạn và điều kiện, câu trả lời hai vế, bảng, bốn câu hỏi | tốt; L02-7-03 hàng 1, 2 cần chỉnh |

### Liên kết giữa các mạch

- **1 → 2:** câu "chạy mãi, nên ghi từng bước" thiếu mắt xích "không có cuối ván để chấm" (xem D4).
- **2 → 3** ("chỉ giữ đèn báo thì chưa đủ"): đã tốt hơn bản trước nhiều.
- **3 → 4, 4 → 5, 5 → 6:** tốt. Mỗi câu nối đều khớp nhãn mũi tên của sơ đồ.
- **Mạch 3 → mạch 5:** đã nối (r(·,·) có trong bảng ở L02-5-04).
- **Cộng hằng số → bài tổng hợp:** chưa nối trên mặt trang (D6).
- **Ranh giới (mạch 2) → mạch 6:** hình L02-2-03 có nhánh "tự nâng thưởng", gần ý CoastRunners. Có thể nối bằng một nhãn, nhưng chỉ là tinh chỉnh.

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | **Đạt.** Không có listing, không có chạy tay, không trang nào mang `data-thuat-toan`. |
| Mở đầu: bài toán → ví dụ chung → ứng dụng có nguồn | **Đạt.** L02-1-05 → 1-06 → 1-07 (Szepesvári 2010) → 1-08 (Gymnasium 1.4.0) → 1-09. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt ở mạch 3, 4, 5 và phần định hình.** Lệch nhẹ ở cộng hằng số (thiếu kiểm tra) và ranh giới (khái niệm thứ hai của mạch 2, không có kiểm tra trên mặt trang). |
| Mỗi mạch nội dung có "Câu hỏi:" | **Đạt.** L02-1-10, 2-07, 3-04, 3-10, 4-08, 5-11, 6-11, 7-04. |
| Bài tổng hợp có "Lời giải:" cuối mạch nội dung cuối | **Đạt.** L02-6-12, L02-6-13. |
| v_π, q_π không qua phương trình Bellman | **Đạt.** L02-5-04, 5-06 dùng phân phối của S_k; L02-5-08 so hai hàng thưởng; L02-6-04 dùng kết quả cộng hằng số; L02-5-11 đọc trực tiếp. Không trang nào viết q = r + γ·v. |

Điểm trừ "Mạch dẫn dắt" do lệch trình tự:
- **Cộng hằng số (L02-6-03 … 6-05):** chu trình không có kiểm tra riêng. L02-6-11 kiểm định hình, nhưng bảng chu trình ở `storyboard-chung.md` vẫn ghi "Kiểm tra: L02-6-11" cho hàng cộng hằng số.
- **Bảng chu trình mạch 2 ghi chưa đúng thực tế:** ví dụ có số của mẫu chuyển là L02-2-01 (M, nhanh, 2, Nóng, ½), không phải L02-2-04. L02-2-03 (ranh giới) là một khái niệm mới, không phải bước vận dụng của mẫu chuyển.

## Điểm trừ và đề xuất

### Ưu tiên 1: chỗ sinh viên còn phải đoán

**D1. L02-6-07, L02-6-08: Φ đo gì, và "ở lại Mát bị trừ"** (Liên kết ví dụ–toán, Hiểu trực quan).
- L02-6-07: đổi định nghĩa thành "**Định nghĩa.** $\Phi(s)$: thế năng, điểm gán cho trạng thái, 0 khi kết thúc. Thưởng thêm:". Trang lên khoảng 39/40.
- L02-6-08: đổi câu nối thành "Ở lại Mát vẫn bị trừ, do chiết khấu." Câu này cùng 9 âm tiết, nên trang giữ 30/30. Câu nối khi đó giải thích đúng dòng −½ ngay dưới nó. Ý "về Mát được cộng" đã có trên đồ thị nhỏ (N→M +½).

**D2. L02-2-05: dấu ✗ đọc được theo hai nghĩa ngược nhau** (Trực quan hóa). Chỉ sửa hình, mọi nhãn ≤ 5 âm tiết nên số đếm không đổi:
- chuyển dấu ✗ lên mũi tên "coi là kết thúc", tức là đặt lên cách làm bị bác;
- giữ đoạn nét đứt "thưởng vẫn có", không gạch;
- thêm nhãn "bỏ mất thưởng" cạnh dấu ✗.

**D3. L02-6-03: "thứ tự giữ" mới có một chính sách** (Liên kết ví dụ–toán). Thay dòng fragment bằng "$b=-1$, (1) bằng 2: $\pi_1$ 3,5 thành 1,5, luôn chậm 2 thành 0." Trang lên khoảng 40/40, có 2 ký hiệu nội dòng. π₁ cũng không bao giờ kết thúc (lời giải của L02-1-10), nên sinh viên thấy hai giá trị cùng dịch 2 và thứ tự 3,5 > 2 vẫn còn là 1,5 > 0. Sửa kèm hàng mạch 6 của bảng "Công thức trung tâm".

**D4. Chỗ chuyển 1 → 2 và nhãn sớm ở L02-1-04** (Ý đồ của mạch, Mạch dẫn dắt).
- L02-2-01, câu nối: "Luôn chậm: $G_0=1+1+\cdots$, không có cuối ván để chấm, nên ghi từng bước." Khoảng 23/30.
- L02-1-04 và L02-7-01: đổi nhãn mũi tên "đèn không đủ" thành "quan sát thiếu" (4 âm tiết). Sửa ở cả hai hình để giữ "cùng chữ". Câu nối L02-2-07 ("chỉ giữ đèn báo thì chưa đủ") vẫn nối nhãn này với đèn.

**D5. L02-3-09: lý do Q ∉ 𝒮** (Hiểu trực quan). Đổi "các tập hữu hạn" thành "tập hữu hạn, $\mathcal S$ chưa kết thúc". Trang lên khoảng 39/40, có 2 ký hiệu nội dòng.

### Ưu tiên 2: trình tự và chỗ chuyển

**D6. Cộng hằng số → bài tổng hợp** (Mạch dẫn dắt, Từ lý thuyết đến thuật toán). Ở L02-6-13, đổi dòng (c) thành "(c) Bỏ +1, chi phí 1 mỗi bước: $G_0=-k$." Dòng này khớp lời giải "thay, không cộng" của `exercises.md`, gọi đúng tên của L02-6-04, và trang giảm khoảng 2, còn 38/40. Ở `storyboard-chung.md`, ghi "Kiểm tra: L02-6-13 (c)" cho hàng cộng hằng số.

**D7. L02-1-08: dòng "Lưu ý:" để ngỏ cách đọc (C) ở L02-2-07** (Hiểu trực quan). Đổi thành "**Lưu ý:** cờ `truncated` chỉ dừng chương trình, chỉ `terminated` là kết thúc." Khoảng 23/30. Sinh viên khi đó tự suy ra đáp án (A) của L02-2-07 được, kể cả khi hai cờ cùng bật.

**D8. L02-5-01: câu nối "Một cách lái, lợi tức 4 hoặc 3."** Đổi thành "Một cách lái, lợi tức từ 3 tới 4." để khớp hàng "giữa 3 và 4".

### Ưu tiên 3: nhất quán của `storyboard-chung.md` và tinh chỉnh

**D9. Sổ sách sau các lần đổi thứ tự:**
- Bảng ký hiệu, dòng "cửa sổ quan sát", vẫn ghi "$m$ bước gần nhất". Sửa thành "$m$ quan sát gần nhất cùng hành động, thưởng xen giữa" (Nhận xét 02.6).
- Bảng chu trình mạch 2 và hàng cộng hằng số mạch 6: xem phần kiểm trình tự ở trên.
- Trường "trước/sau" của L02-4-05 ("trước: tính ngược; sau: câu hỏi"), L02-4-07 ("sau: cách hiểu xác suất") và L02-4-08 ("trước: cách hiểu xác suất") còn theo thứ tự bản 2.
- Mục 7 đánh số lộn: các mục đi theo 14, 16, 17, 18, 15.
- L02-7-01: ô "Mẫu chuyển" chưa có dòng phụ. Nhãn dưới ô ở L02-1-04 ("tổng hữu hạn", "lấy kỳ vọng") khác chữ với dòng phụ ở L02-7-01 ("tổng chiết khấu", "trung bình lợi tức") dù cùng vị trí. Nếu chủ ý là "việc → kết quả" thì nên ghi rõ điều đó trong lệnh vẽ.

**D10. L02-7-03:**
- Hàng 1: ô công thức ghi "$X_t=H_t$; $X_t=O_t$", ô kết quả ghi "Lịch sử, quan sát đầy đủ: Markov" (P12 cũ).
- Hàng 2: ghi giả thiết "chặn: $\gamma<1$, thưởng bị chặn". Hệ thức truy hồi vẫn đúng với γ = 1 khi lượt dừng (L02-4-08 vừa dùng điều đó). Bảng khoảng 60/60.

**D11. Tinh chỉnh (không bắt buộc):**
- L02-3-08: nêu trong ghi chú cho người vẽ, hoặc bằng một nhãn ≤ 5 âm tiết, rằng ở xe đua tổng theo r chỉ có một số hạng.
- Hình L02-2-03: thêm nhãn "như CoastRunners" cạnh nhánh "tự nâng thưởng" để nối với mạch 6.

## Câu hỏi cho tác giả

1. **Câu hỏi trung tâm (L02-1-09, L02-7-02).** NT11 buộc giữ đúng câu của ghi chú, nên câu hỏi chỉ hỏi về "một giá trị xác định". Mạch 6 và câu thứ hai ở L02-7-02 trả lời thêm vế "đo đúng mục tiêu". Trên mặt trang, chỗ hở này đã được vá bằng nhãn "thưởng có thể lệch" và câu nối L02-5-11. Tác giả có muốn thêm vế "và đo đúng điều người thiết kế muốn" vào câu hỏi trong ghi chú không? Không tính điểm trừ.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ cả bài và lý do từng mạch kể lại được nhờ chuỗi giới hạn, nhưng lý do vào mạch 2 (L02-2-01) cần kiến thức ngoài trang, và nhãn "đèn không đủ" ở L02-1-04 đến trước ví dụ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các cách đặc tả và cách tính đều nói được vì sao, cửa sổ đã hết mâu thuẫn; còn dấu ✗ mơ hồ ở L02-2-05, Q ∉ 𝒮 không có lý do (L02-3-09), và Φ chưa có nghĩa (L02-6-07). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: chuỗi giới hạn làm mọi chỗ chuyển giữa các mạch có lý do; còn chu trình cộng hằng số thiếu kiểm tra và chưa nối với bài tổng hợp (L02-6-13), và chỗ chuyển 1 → 2 còn mỏng. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mang ý chính và nay có F trên đồ thị, khung cửa sổ đúng, lịch sử có nhãn cột; riêng hình L02-2-05 vẫn phải đọc kèm chữ ở chỗ khác mới biết đúng hay sai. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có nhãn và dòng thay số, r(s, a) đã nối sang L02-5-04; còn Φ chưa có nghĩa, "thứ tự giữ" ở L02-6-03 chỉ có một chính sách, và "(1) gộp theo r" chưa có tác dụng thấy được ở L02-3-08. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: bốn mệnh đề (02.5, 02.10, 02.18, 02.20) đều có trực giác trên xe đua và dòng chứng minh hoặc ý tưởng chứng minh; "Trực quan." của định hình nay khớp số, chỉ còn tinh chỉnh câu nối L02-6-08. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: truy hồi sinh ra cách tính ngược, tính tuyến tính sinh ra bảng S_k (có r(s, a)), cộng hằng số sinh ra ngưỡng, tổng co lại sinh ra v′ = v − Φ; việc gọi tên "chi phí mỗi bước" ở L02-6-13 chỉ là tinh chỉnh. |
