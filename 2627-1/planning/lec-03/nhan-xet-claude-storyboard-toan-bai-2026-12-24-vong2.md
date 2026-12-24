# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 65 trang (L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-06, L03-4-07, L03-4-08, L03-4-10, L03-6-11, L03-6-12, L03-6-13, L03-1-07, L03-7-02, L03-1-03, L03-6-09, L03-2-01, L03-2-05, L03-2-07, L03-2-10, L03-2-08, L03-2-03, L03-3-02, L03-4-09, L03-3-03, L03-3-06, L03-3-07, L03-3-08, L03-3-04, L03-5-02, L03-5-06, L03-5-01, L03-5-05, L03-6-03, L03-6-08, L03-6-10, L03-6-01, L03-1-02, L03-1-05, L03-1-06, L03-1-08, L03-7-07, L03-1-09, L03-7-05, L03-6-06, L03-2-02, L03-2-04, L03-2-06, L03-2-09, L03-3-01, L03-3-05, L03-5-03, L03-5-04, L03-6-02, L03-6-04, L03-6-05, L03-6-07, L03-4-00, L03-1-01, L03-1-04, L03-7-01, L03-2-00, L03-3-00, L03-5-00, L03-6-00, L03-7-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 03, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 03 "Phương trình Bellman" (bản 2, sau chỉnh sửa)

Phạm vi đọc: `storyboard-chung.md` (câu hỏi trung tâm, bảng mạch, ánh xạ NT-RL-14) và `storyboard-cac-mach.md` (mặt trang, hình dự kiến), đối chiếu với `ghi-chu.md` và `nhan-xet-truoc.md`.

Tôi đã tính lại các số mới hoặc đã đổi trên mặt trang, và tất cả đều đúng:
- $2{,}5$ tại Nóng (`L03-2-07`); $(\tfrac34;\tfrac14)$ và $1{,}5$ (`L03-3-03`); $(\tfrac14;\tfrac14)$ và $-4{,}5$ (`L03-4-09`);
- $-\tfrac{70}3$ (`L03-6-10`); $v_{\mathrm{trai}}$, $v_{\mathrm{phai}}$ và $1-2\gamma$ (`L03-6-13`);
- $(15{,}5;14{,}5)$ (`L03-6-08`); $(-6;-10)$ (`L03-3-07`).

Có một chỗ lập luận sai, không phải sai số; tôi nêu ở `L03-1-09` bên dưới.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của bài

Ở Bài 02, mỗi giá trị trên xe đua có một cách tính riêng: chuỗi hình học cho $\pi_1$, liệt kê cho luôn nhanh. Ô của chọn đều còn "?", ghi "chưa tính được" (`L03-1-05`). Quản lý tồn kho và backgammon cũng phải đánh giá một quy tắc cố định (`L03-1-08`, có nguồn ở đầu cột).

Bài này tìm phương trình xác định giá trị của một chính sách bất kỳ khi biết $p$ (`L03-1-07`). Bài đi theo các bước:
- nhìn trước một bước;
- gom thành một hệ tuyến tính có đúng một nghiệm khi $\gamma<1$;
- giải hệ bằng một thuật toán, tốn khoảng $\tfrac23n^3$;
- so sánh các chính sách và định nghĩa $v_*$;
- dùng phương trình có cực đại để chứng nhận một chính sách tối ưu mà không phải liệt kê.

Còn hai chỗ hụt:
- **Lý do chọn đều khó tính.** `L03-1-09` cho $\mathbb E[R_2]=0\ne1{,}5=\mathbb E[R_1]$ và kết luận "phân phối trạng thái đổi theo bước". Nhưng dưới $\pi_1$ cũng có $\mathbb E[R_1]=2\ne1{,}5=\mathbb E[R_2]$ (tính được từ `L03-2-01`), mà $\pi_1$ vẫn tính được bằng chuỗi hình học. Trang không cho tôi thấy chọn đều khác $\pi_1$ ở đâu. Chỗ khác thật sự là: dưới $\pi_1$, phân phối trạng thái như nhau *từ bước 1 trở đi*, còn dưới chọn đều thì không. **Không rút ra được từ trang chiếu (`L03-1-09`).** Hai số $1{,}5$, $-4{,}5$ trên trang này cũng chưa có đường tính.
- **Ô "?" vẫn được điền bằng một số máy cho**, $\approx(1{,}41;-4{,}94)$ ở `L03-4-07`. Hệ của chọn đều đã được lập trên mặt trang (hàng Mát ở `L03-3-03`, hàng Nóng ở `L03-4-09`) nhưng không được giải. **Không rút ra được từ trang chiếu (`L03-4-07`).**

### 2. Các phương pháp và thuật toán

**(a) Cách tính của Bài 02** (`L03-1-05`, `L03-1-09`). Ý tưởng là dựa vào cấu trúc riêng của từng chính sách. Lý do nó không đủ cho chọn đều còn hụt như đã nêu ở mục 1.

**(b) Phương trình Bellman kỳ vọng** (mạch 2, công cụ khái niệm).
- Ý tưởng: giá trị ở gốc của cây một bước là trung bình có trọng số của các lá.
- Kể bằng lời:
  1. Tách lợi tức thành thưởng đầu cộng phần sau đã chiết khấu.
  2. Lấy trung bình theo lựa chọn của tác tử, rồi theo phản hồi của môi trường.
  3. Thay kỳ vọng của phần sau bằng giá trị của trạng thái kế. Bước này cần tính Markov của mọi bước sau và tính dừng (`L03-2-08`, nhãn (4)).
- Vì sao giải được vấn đề: không cần cấu trúc riêng nào, nên đúng với mọi chính sách.
- Khác (a): chỉ nối các trạng thái kề nhau, không cộng cả chuỗi.
- Kể lại được đầy đủ. Chỗ hụt nhỏ: $r(s,a)$ và $p(s'\mid s,a)$ ở dòng "Dạng khác:" (`L03-2-04`) chưa được nói nghĩa ở đâu.

**(c) Dạng ma trận và nghiệm duy nhất** (mạch 3).
- Ý tưởng: lấy trung bình theo chính sách trước, được một ma trận chuyển và một vector thưởng. Hệ có dạng "giá trị = thưởng một bước + chiết khấu × giá trị bước sau".
- Vì sao nghiệm duy nhất (`L03-3-06`): nhân với ma trận chuyển không làm tăng phần tử lớn nhất. Nhân thêm $\gamma<1$ thì hệ thuần nhất chỉ còn nghiệm 0.
- Hụt (`L03-3-05`):
  - Trang không nói vì sao $P_\pi^k r_\pi$ là thưởng kỳ vọng ở bước $k$.
  - Trang không nói vì sao với $\pi_1$, mọi số hạng từ $k=1$ đều là $(1{,}5;1{,}5)$ (vì $P_{\pi_1}^k=P_{\pi_1}$).
  - Vế (c) (chuỗi Neumann) không có dòng chứng minh nào, dù `L03-3-08` và `L03-6-06` dòng (4) dựa vào nó.
- Hụt (`L03-3-06`): bước "chỉ có nghiệm 0 nên khả nghịch" chưa được viết ra.
- Trực giác *trước* định lý chỉ có dòng "$\gamma=0$: chỉ còn $r_\pi$". Dòng này không gợi vì sao nghiệm duy nhất.

**(d) `ĐÁNH-GIÁ-GIẢI-HỆ`** (mạch 4).
- Ý tưởng (`L03-4-01`): hệ có đúng một nghiệm, nên lập hệ, giải một lần, rồi thế nghiệm lại để kiểm.
- Kể bằng lời (`L03-4-02`, `L03-4-03`):
  1. Với mỗi trạng thái, mỗi hành động có xác suất dương và mỗi phản hồi, lấy trọng số bằng xác suất chọn nhân xác suất phản hồi. Chú thích ghi "trung bình theo $\pi$".
  2. Cộng trọng số nhân thưởng vào ô thưởng của hàng. Cộng trọng số vào ô ma trận của trạng thái kế, trừ khi trạng thái kế đã kết thúc.
  3. Kiểm tổng mỗi hàng ≤ 1. Đây đúng là giả thiết của dòng (1) ở `L03-3-06`, nên giờ tôi hiểu vì sao phép kiểm này cần.
  4. Lập $A=I-\gamma P$ và giải bằng khử Gauss.
  5. Đo phần dư bằng chuẩn cực đại.
  6. Nhìn trước một bước từ $v$ để có $q$.
- Vì sao đúng: chú thích "// nghiệm duy nhất" trỏ về Định lý ở `L03-3-05`.
- Lượt chạy tay khớp listing: `LẬP-HỆ` (`L03-4-04`), giải và phần dư (`L03-4-05`), `TÍNH-Q` (`L03-4-06`).
- Khác (a): chạy được cho mọi chính sách và dừng sau hữu hạn phép tính.
- Hụt:
  - `L03-4-01` tính tay bằng **nghịch đảo** $2\times2$, còn listing ghi "không tính $A^{-1}$". Tôi không biết cách nào là "thuật toán", và vì sao không nên nghịch đảo (`L03-4-07` cũng không nói lý do).
  - Dòng nhân trọng số theo $\pi$ không chạy với xác suất nằm giữa 0 và 1 trong lượt chạy tay chính. Nó chỉ chạy ở câu hỏi `L03-4-09`. Mức này chấp nhận được.
  - Dung sai nhân với $\max(1,\lVert r\rVert_\infty)$ chưa có lý do. Đây là tinh chỉnh.

**(e) Thứ tự và giá trị tối ưu** (mạch 5).
- So ở từng trạng thái: $\gamma=0$ có hai chính sách không so sánh được, nên thứ tự là thứ tự bộ phận.
- $v_*$ là cận trên lấy riêng ở từng trạng thái; chính sách tối ưu phải đạt cận đó ở mọi trạng thái cùng lúc.
- Hụt: giá trị của $\pi_{\mathrm{ch}}$ $(2;2)$ và $\pi_2$ $(2;-10)$ xuất hiện lần đầu ở bảng `L03-5-01`, không có đường tính. **Không rút ra được từ trang chiếu (`L03-5-01`).**

**(f) Chứng nhận tối ưu và đọc chính sách từ $q_*$** (mạch 6).
- Ý tưởng: không liệt kê vô số chính sách (hình vuông ở `L03-6-01`), mà kiểm một vector ứng viên với phương trình "cực đại thay trung bình".
- Kể bằng lời:
  1. Chạy `TÍNH-Q` trên ứng viên (`L03-6-03`; câu nối nói rõ đây là hàm con của mạch 4).
  2. So cực đại ở mỗi hàng với ứng viên.
  3. Hành động đạt cực đại cho chính sách tham lam (`L03-6-04`).
  4. Định lý (`L03-6-05`) nói chính sách tham lam có đúng giá trị đó và không chính sách nào vượt, nên vector là $v_*$.
  5. Với $q_*$ thì chỉ cần chọn ô lớn nhất mỗi hàng, không cần $p$ (`L03-6-07`, `L03-6-08`).
- Vì sao đúng (`L03-6-06`): trung bình không vượt cực đại, và nghịch đảo của chuỗi Neumann không âm.
- Khác (d): (d) đánh giá một chính sách; (f) so với mọi chính sách cùng lúc, nhưng phương trình không còn tuyến tính.
- Hụt nhỏ:
  - `L03-6-02` viết phương trình với $v_*$ rồi "thử $v=(3{,}5;2{,}5)$". Vai trò "phương trình với ẩn $v$, nghiệm là $v_*$" chỉ rõ ở `L03-6-05`.
  - `L03-6-10` chỉ kiểm Nóng, mà tiêu đề kết luận chính sách tối ưu đã đổi.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hụt |
|---|---|---|
| Bellman kỳ vọng (`L03-2-07`) | (1) xác suất tác tử chọn $a$; (2) xác suất môi trường trả $(s',r)$; (3) thưởng bước đầu; (4) giá trị kế, chiết khấu. Gốc là trung bình các lá. Dòng thay số tại Nóng đi qua đủ bốn nhãn. | đủ |
| $q_\pi$ theo $v_\pi$ (`L03-2-04`) | ấn định hành động đầu; phản hồi, thưởng, giá trị kế. | $r(s,a)$, $p(s'\mid s,a)$ ở "Dạng khác:" chưa có nghĩa |
| $v_\pi$ theo $q_\pi$ (`L03-2-06`) | trung bình theo xác suất chọn. | đủ |
| $P_\pi$, $r_\pi$ (`L03-3-03`) | trung bình theo chính sách; dòng "Ví dụ." trên chọn đều cho $(\tfrac34;\tfrac14)$ và $1{,}5$. | đủ |
| Dạng ma trận (`L03-3-04`) | thưởng một bước cộng giá trị bước sau; hàng $i$ là phương trình tại $s_i$. | đủ |
| Chuỗi Neumann (`L03-3-05`) | số hạng $k$: thưởng kỳ vọng ở bước $k$, chiết khấu. | nghĩa của $P_\pi^k$; vì sao $P_{\pi_1}^kr=(1{,}5;1{,}5)$ với mọi $k\ge1$ |
| $v_*=\sup_\pi v_\pi$ (`L03-5-04`) | cận trên riêng ở từng trạng thái; với $\gamma=0$, trung bình ≤ cực đại cho $(2;1)$. | đủ |
| Bellman tối ưu (`L03-6-02`) | (1) cực đại theo hành động; (2) phản hồi vẫn lấy trung bình. | vai trò "ẩn $v$ / nghiệm $v_*$" chỉ rõ ở `L03-6-05` |
| Chứng nhận (`L03-6-05`, `L03-6-06`) | (a) tham lam đạt $v$; (b) không chính sách nào vượt; (c) $v=v_*$. | dòng (2): đẳng thức "$(r_{\pi'}+\gamma P_{\pi'}v)(s)$ là trung bình theo $\pi'$ của các số trong cực đại" chỉ đoán được qua nhãn "trung bình ≤ cực đại" |

**Những chỗ "không rút ra được từ trang chiếu"** (sửa trước hết): `L03-1-09` (vì sao chọn đều khác $\pi_1$; đường tính của $1{,}5$, $-4{,}5$); `L03-4-07` (ô "?" chưa có đường tính); `L03-5-01` (giá trị của $\pi_{\mathrm{ch}}$, $\pi_2$); `L03-3-05` (nghĩa của $P^k$, $P_{\pi_1}^k=P_{\pi_1}$); `L03-4-01` (nghịch đảo hay khử Gauss); `L03-2-04` ($r(s,a)$, $p(s'\mid s,a)$).

Danh sách này ngắn hơn bản trước khoảng một nửa.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm | Mức | Còn lại |
|---|---|---|---|
| D1 bài tổng hợp về cuối mạch 6 | `L03-6-12`, `L03-6-13`; câu nối ra dời xuống cuối lời giải | **Tốt** | — |
| D2 ví dụ có số trước định nghĩa ở mạch 6 | `L03-6-03` đứng ngay sau phương trình, trước "tham lam" | **Tốt** | trường "Liên kết" của `L03-6-03`, `L03-6-04` chưa cập nhật (nit) |
| D3 dời "Vấn đề trung tâm" ra sau ứng dụng | không làm; giữ theo TB19, TB20 (mục 7, lệch 3) | chấp nhận | trang này là trang khung, không phải một trong mười bước, nên thứ tự bài toán → ví dụ → ứng dụng vẫn giữ. Không trừ điểm. |
| D4 nguồn ở trang ứng dụng | nguồn đặt ở đầu cột; hàng "Chính sách" nêu quy tắc cố định | **Tốt** | trang ở 39/40, không còn chỗ thêm |
| D5 trực giác trước định lý nghiệm duy nhất; ý tưởng chứng minh vế (c) | chỉ thêm dòng "Ý nghĩa:" có đường tính $1{,}5$; ví dụ ma trận đưa lên trước định nghĩa | **Một phần** | vẫn thiếu trực giác của "nghiệm duy nhất", nghĩa của $P^k$, dòng chứng minh (c) |
| D6 ý tưởng sát listing | `L03-4-01` đứng ngay sau tiêu đề mạch 4 | **Tốt** | trang này tính tay bằng nghịch đảo, trái với listing |
| G1 chọn đều làm sợi chỉ của thuật toán | `L03-3-03` (hàng Mát) và `L03-4-09` (hàng Nóng) chạy `LẬP-HỆ` trên chọn đều | **Một phần**, cách làm nhẹ hơn và hợp lý | hệ đã lập trên mặt trang nhưng không được giải; ô "?" vẫn là số máy |
| G2 vai trò phương trình tối ưu | `L03-6-05` "Lưu ý: nghiệm tồn tại (Szepesvári, 2010)"; `L03-6-07` ghi giả thiết "$v_*$ thỏa phương trình tối ưu" | **Khá** | `L03-6-02` vẫn chuyển từ $v_*$ sang "thử $v$" mà không gọi $v$ là ứng viên |
| G3 nối chứng nhận với `TÍNH-Q` | câu nối `L03-6-03` | **Tốt** | — |
| G4 câu hỏi mạch 1 trên chọn đều | `L03-1-09` hỏi $\mathbb E[R_2]$ dưới chọn đều | **Làm nhưng sinh lỗi lập luận** | xem mục 1 ở trên; hình H1 chưa có |
| G5 nhắc lại $q_\pi$, tính dừng, $r(s,a)$ | $q_\pi$ đã có ở `L03-1-02`; "chính sách dừng trên trạng thái" | **Một phần** | $r(s,a)$, $p(s'\mid s,a)$ chưa nhắc. Chữ "dừng" dễ hiểu nhầm là "kết thúc". |
| G6 nguồn cho trường hợp $\gamma=1$ | dòng "Lưu ý:" giữ, nói đúng điều kiện "từ mọi trạng thái" | **Một phần** | chưa có nguồn trên mặt trang |
| G7 phản ví dụ ở $\gamma=\tfrac12$ | không làm (tùy chọn) | — | không trừ điểm |
| G8 đường tính các số nhảy cóc | `L03-3-01`, `L03-2-07`, `L03-4-05`, `L03-3-05` đã có | **Tốt** | thiếu $P_{\pi_1}^k=P_{\pi_1}$ |
| G9 câu hỏi bước then chốt lộ đáp án | `L03-3-06` bỏ câu nối; `L03-2-08` nhãn (4) hiện sau lời giải; `L03-6-06` lời giải có lý do | **Tốt** | — |
| G10 lời giải bài tổng hợp | hiển thị $q(\mathrm g,\mathrm{trai})-q(\mathrm g,\mathrm{phai})=1-2\gamma$ | **Tốt** | thứ tự $\gamma$ giữ theo đề (lý do hợp lệ) |
| G11 chữ trên trang thuật toán | Đầu vào viết bằng chữ; "ba việc" lên `L03-4-01`; bỏ "không lặp" | **Tốt** | — |
| H3 luồng dữ liệu thuật toán | thay bằng chú thích cuối dòng trong listing | chấp nhận | mỗi bước giờ gắn với một tính chất |
| H4 trung bình–cực đại trên số | hai lá 2,75 và 3,5 trên hình | **Tốt** | — |
| H5 số mạch dưới sơ đồ neo | có | **Tốt** | — |
| H1, H2 | không làm | — | xem phần "Hình đề xuất" |
| Nit: ký hiệu nội dòng, phần tử mới | mọi trang ≤ 4 ký hiệu nội dòng; tên "phần dư", "khử Gauss" tách hai trang | **Tốt** | — |

Tóm lại: các lệch trình tự lớn (D1, D2, D4, D6) đã sửa gọn mà không thêm trang. Phần còn yếu nằm ở ba điểm: lý do của mạch 1, mạch 3 (trực giác và chuỗi Neumann), và ô "?" chưa được thuật toán lấp bằng đường tính.

---

## Mạch truyện cả bài

| Mạch | Câu hỏi sinh viên thấy trên trang | Đầu ra | Nhận xét |
|---|---|---|---|
| 1 | Phương trình nào xác định giá trị? Vì sao cách tính cũ không đủ? | ô "?", "phân phối đổi theo bước" | Lý do đối chiếu nhầm cặp (R₁, R₂); xem `L03-1-09`. |
| 2 | Hệ thức đúng cho mọi chính sách? | phương trình Bellman, chỗ dùng tính Markov và tính dừng | Mạch chặt nhất. Câu nối ra "Hai vế cùng chứa giá trị chưa biết." dẫn tốt sang mạch 3. |
| 3 | Dạng chung, điều kiện để nghiệm duy nhất? | $(I-\gamma P_\pi)v=r_\pi$, nghiệm duy nhất, phản ví dụ $\gamma=1$ | Trình tự vấn đề → ví dụ → phát biểu đã đúng. Trực giác của nghiệm duy nhất chỉ đến sau phát biểu. |
| 4 | Giải hệ $n$ ẩn thế nào, tốn bao nhiêu? | thuật toán, $(-\tfrac23;-10)$, $q>v$, $\tfrac23n^3$ | Vòng rút gọn đủ. Ô "?" chưa được lấp bằng đường tính. |
| 5 | Chính sách nào tốt nhất? | thứ tự bộ phận, $v_*$, chính sách tối ưu | Gọn; hai số ở `L03-5-01` thiếu đường tính. |
| 6 | So $\pi_1$ với vô số chính sách? | chứng nhận, $q_*$, giới hạn, bài tổng hợp | Trình tự đã đúng; câu hỏi `L03-6-10` chưa đủ để rút ra kết luận ở tiêu đề. |
| 7 | Trả lời có điều kiện | hai bảng, câu hỏi tự kiểm tra | Định tính, không dùng số của ví dụ. |

**Liên kết giữa các mạch.** Mỗi mạch giờ có câu nối vào và câu nối ra trên mặt trang:
- 3 → 4: "Còn cần cách giải hệ $n$ ẩn."
- 4 → 5: "Mỗi lần giải chỉ cho một chính sách."
- 5 → 6: "Vô số chính sách, không liệt kê hết."
- 6 → 7: "Chưa có cách giải phương trình tối ưu."

Riêng 1 → 2 còn yếu, vì lý do ở `L03-1-09` không chặt. Sợi chỉ "chọn đều" đã xuất hiện ở `L03-1-05`, `L03-1-09`, `L03-2-10`, `L03-3-03`, `L03-4-09`, `L03-4-07`; nó chỉ thiếu một nút thắt, là phép giải hệ của chính chọn đều.

---

## Kiểm trình tự NT-RL-14 và các yêu cầu riêng

| Bước / yêu cầu | Nơi trên deck | Đạt | Ghi chú |
|---|---|---|---|
| Khung mở đầu | `L03-1-01` … `L03-1-04`, `L03-1-07` | Đạt | luận điểm bìa 22 âm tiết; năm mục tiêu |
| Giới hạn Bài 02 để lại | `L03-1-05` | Đạt | lý do ở `L03-1-09` sai cặp so sánh |
| 1 bài toán · 2 ví dụ xe đua · 3 ứng dụng có nguồn | `L03-1-05`, `L03-1-06`, `L03-1-08` | Đạt | nguồn ở đầu cột |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | 2, 3, 5, 6 | Đạt ở 2, 5, 6; **lệch nhẹ ở 3** | mạch 3: trực giác của Định lý nghiệm duy nhất chỉ có ở `L03-3-06`, sau phát biểu |
| 5 ý tưởng + một bước tính tay | `L03-4-01` | Đạt | bước tính tay dùng nghịch đảo, trái với listing |
| 6 listing chia hàm con, chạy tay hiện dần ngay sau | `L03-4-02` … `L03-4-06` | Đạt | ≤ 9 dòng mỗi cột |
| 7 trang "Cài đặt" (không mã) | `L03-4-07` | Đạt | — |
| 8 trang "Hội tụ: …" | `L03-4-08` | Đạt | dừng, thời gian, bộ nhớ, sai số; có "Bảo đảm:" |
| 9 cải tiến | mạch 5, 6 | Đạt | — |
| "Câu hỏi:" mỗi mạch nội dung | `L03-1-09`, `L03-2-10`, `L03-3-08`, `L03-4-09`, `L03-5-06`, `L03-6-10` | Đạt | **tiêu đề `L03-4-09` ("chi phí với một nghìn trạng thái") không khớp nội dung mới** |
| "Bài tập: …" cuối mạch thuật toán | `L03-4-10`, `L03-6-11` | Đạt | — |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | **Đạt** (sửa từ bản trước) | — |
| Chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ | `L03-1-02` | Đạt | không định nghĩa lại; thiếu nhắc $r(s,a)$, $p(s'\mid s,a)$ |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-1-02`, mỗi khối ghi "giả thiết chung" | Gần đạt | `L03-3-07` "Lưu ý:" nói về $\gamma=1$ mà không có nguồn |
| Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn | `L03-6-05`, `L03-6-07` | Đạt | — |

---

## Điểm trừ "Mạch dẫn dắt"

**M1. Lý do mở bài không chặt** (`L03-1-09`; tiêu chí Mạch dẫn dắt, cũng ảnh hưởng Ý đồ của mạch).
- Phép so $\mathbb E[R_2]\ne\mathbb E[R_1]$ cũng xảy ra dưới $\pi_1$ ($2\ne1{,}5$), nên chưa chỉ ra vì sao chuỗi hình học hỏng với chọn đều.
- Chỗ khác thật sự: dưới $\pi_1$, phân phối trạng thái sau mỗi bước luôn là $(\tfrac12;\tfrac12)$; dưới chọn đều, nó đổi từ $(\tfrac34;\tfrac14)$ sang $(\tfrac58;\tfrac14)$, phần còn lại $\tfrac18$ đã quá nhiệt. Thưởng kỳ vọng vì vậy là $1{,}5;1{,}5;\dots$ dưới $\pi_1$, nhưng là $0;-\tfrac3{16};\dots$ dưới chọn đều.
- Cách sửa: dùng hình H1′ và dòng hiển thị mới ở mục góp ý S1.

**M2. Mạch 3: trực giác đến sau phát biểu** (`L03-3-05` → `L03-3-06`). Dòng "Trực quan." của định lý chỉ nói trường hợp $\gamma=0$. Lý do nghiệm duy nhất ("mỗi bước sau bị nhân thêm $\gamma$") chỉ có ở trang ý tưởng chứng minh. Cách sửa ở S4.

**M3. Bước nhảy số ở đầu mạch 5** (`L03-5-01`): hai hàng $\pi_{\mathrm{ch}}$, $\pi_2$ xuất hiện không đường tính. Cách sửa ở S5.

**M4. Tiêu đề `L03-4-09` lệch nội dung** ("chi phí với một nghìn trạng thái", trong khi câu hỏi hỏi `LẬP-HỆ` trên chọn đều). Đổi thành "Câu hỏi: `LẬP-HỆ` cho chọn đều".

---

## Góp ý theo trang (xếp theo mức ưu tiên)

Mọi đề xuất dưới đây sửa trên trang có sẵn; deck giữ 69 trang.

**S1. `L03-1-09`: đổi lý do và thêm hình H1′.**
- Thay dòng "Lời giải: sau một bước, Mát ¾, Nóng ¼:" bằng hình H1′ (mô tả ở cuối). Giữ nhãn "**Lời giải:**".
- Viết hiển thị có đường tính cho hai số thưởng: $\mathbb E[R_2]=\tfrac34\cdot\tfrac{1+2}2+\tfrac14\cdot\tfrac{1-10}2=0$.
- Thay dòng cuối bằng "$\pi_1$ giữ phân phối, chọn đều thì không." (khoảng 9 âm tiết).
- Ước tính khoảng 25/30 (trang có hình), 2 ký hiệu nội dòng.

**S2. `L03-4-09` → điền ô "?" bằng đường tính** (thay vì chỉ có số máy ở `L03-4-07`).
- Sau hiển thị hàng Nóng, thêm hiển thị thứ hai, dùng hàng Mát của `L03-3-03`:
  $$\begin{pmatrix}\tfrac58&-\tfrac18\\[2pt]-\tfrac18&\tfrac78\end{pmatrix}v=\begin{pmatrix}1{,}5\\-4{,}5\end{pmatrix}\ \Rightarrow\ v=\bigl(\tfrac{24}{17};-\tfrac{84}{17}\bigr)\approx(1{,}41;-4{,}94)$$
  (nhân 8: $5v_{\mathrm M}-v_{\mathrm N}=12$, $-v_{\mathrm M}+7v_{\mathrm N}=-36$; đã kiểm).
- Thêm dòng "Ô "?" của bài toán đã điền." (khoảng 7 âm tiết).
- Bỏ dòng "Tổng hàng ½: phần thiếu là xác suất kết thúc." vì `L03-3-02` đã nói ý này. Ước tính 37 − 11 + 7 ≈ 33/40.
- Ở `L03-4-07`, bỏ dòng chọn đều. Chỗ trống dành cho S3.

**S3. Nghịch đảo hay khử Gauss** (`L03-4-01`, `L03-4-07`).
- Ở `L03-4-07`, viết mục 2 thành "Gọi `np.linalg.solve`, không lập nghịch đảo: tốn gấp ba." (khoảng 24/40 sau S2).
- Ở `L03-4-01`, đổi câu nối thành "Tay: nghịch đảo $2\times2$; máy: khử Gauss." để sinh viên không lẫn hai cách. Cách khác là thay phép nghịch đảo bằng khử hai hàng: trừ hai hàng được $v_{\mathrm M}-v_{\mathrm N}=1$, cộng hai hàng được $v_{\mathrm M}+v_{\mathrm N}=6$. Cách này lệch Ví dụ 03.6, xem Câu hỏi cho tác giả.

**S4. Mạch 3: trực giác và chuỗi Neumann** (`L03-3-05`, `L03-3-06`).
- `L03-3-05`:
  - Thay "Trực quan. $\gamma=0$: chỉ còn $r_\pi$." bằng "**Trực quan.** Thưởng mỗi bước sau bị nhân thêm $\gamma$: chuỗi hội tụ, giá trị xác định." (khoảng 15 âm tiết, 1 ký hiệu nội dòng).
  - Tách nhãn $\underbrace{P_\pi^k}_{(2)}$, chú giải "(2) xác suất chuyển $k$ bước".
  - Trong hiển thị "Ý nghĩa:", viết $P_{\pi_1}^k\,r_{\pi_1}=P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$.
  - Ước tính khoảng 38/40, 3 ký hiệu nội dòng.
- `L03-3-06`:
  - Thêm hiển thị thứ hai $(I-\gamma P_\pi)\sum_{k<K}\gamma^kP_\pi^k=I-\gamma^KP_\pi^K\to I$.
  - Thêm mục (4) "Tổng lồng: chuỗi Neumann là nghịch đảo."
  - Sửa mục (2) thành "Hệ thuần nhất chỉ có nghiệm $0$: khả nghịch."
  - Ước tính khoảng 49/50: trong trần của luật (trang không hình), nhưng vượt trần 40 của `deck_lint.py`; xem Câu hỏi cho tác giả.

**S5. `L03-5-01`: đường tính cho hai hàng mới.** Thêm một hiển thị: $v_{\pi_{\mathrm{ch}}}=\sum_k(\tfrac12)^k\cdot1=(2;2)$; $v_{\pi_2}(\mathrm M)=1+\tfrac12v_{\pi_2}(\mathrm M)=2$, $v_{\pi_2}(\mathrm N)=-10$. Công thức hiển thị không tính âm tiết.

**S6. `L03-1-02`: nhắc lại đủ.**
- Gộp vào hiển thị thứ hai một dòng `aligned`: $r(s,a)=\sum_{s',r}r\,p(s',r\mid s,a)$, $p(s'\mid s,a)=\sum_rp(s',r\mid s,a)$.
- Viết "chính sách dừng (không đổi theo bước) trên trạng thái". Ước tính khoảng 33/40.

**S7. `L03-3-07`: nguồn cho trường hợp $\gamma=1$.** Viết gọn "Lưu ý: $\gamma=1$ vẫn có nghiệm duy nhất khi lượt chắc chắn kết thúc từ mọi trạng thái (Sutton và Barto)." và bỏ "Hàng Mát,". Ước tính khoảng 38–40.

**S8. `L03-6-02`: gọi đúng vai trò.**
- Viết "Tại Nóng, thử **ứng viên** $v=(3{,}5;2{,}5)$:".
- Rút chú giải (1) còn "(1) cực đại theo hành động"; hình đã cho thấy cực đại thay cho $\pi$. Số đếm giữ khoảng 29/30.

**S9. `L03-6-05`: nói rõ nghiệm tồn tại là gì.** Viết "Lưu ý: nghiệm tồn tại, là giá trị tối ưu (Szepesvári, 2010)." và bỏ "Khi đó" để giữ ≤ 40.

**S10. `L03-6-10`: đủ cho kết luận ở tiêu đề.**
- Thêm "Ở Mát cũng là nhanh: luôn nhanh tối ưu." (khoảng 33/40).
- Trong hiển thị dùng $q$ thay $q_*$, vì ứng viên chưa được chứng nhận khi đặt câu hỏi.

**S11 (tinh chỉnh, Từ lý thuyết đến thuật toán).**
- Ở `L03-6-03`, thêm ba dòng `pre` "CHỨNG-NHẬN$(p,\gamma,v)$: $q\leftarrow$ TÍNH-Q; nếu $\max_aq(s,\cdot)=v(s)$ ở mọi $s$: trả chính sách tham lam". Đây là dạng "dòng đổi được tô" của vòng rút gọn; chữ trong `pre` không tính âm tiết.
- Ở `L03-4-07`, thêm "dung sai theo cỡ phần thưởng" nếu còn chỗ.

### Hình đề xuất (mô tả bằng lời)

- **H1′. Phân phối trạng thái theo bước** (`L03-1-09`). Hai hàng cột chồng.
  - Hàng trên ghi "$\pi_1$". Ba cột "bước 1, 2, 3", mỗi cột Mát ½ / Nóng ½. Dưới mỗi cột ghi thưởng kỳ vọng kế: 1,5 · 1,5 · 1,5.
  - Hàng dưới ghi "chọn đều". Cột bước 1: Mát ¾, Nóng ¼. Cột bước 2: Mát ⅝, Nóng ¼, Quá nhiệt ⅛. Dưới hai cột ghi 0 · −3/16.
  - Ba màu M, N, Q giống `racing-mdp.svg`, kèm nhãn chữ; mỗi nhãn ≤ 5 âm tiết.
  - Hình cho thấy ngay: một hàng đứng yên, một hàng trôi và rò sang Quá nhiệt.
- **H2. Chuỗi Neumann xếp chồng** (giữ đề xuất cũ, đặt ở `L03-3-05` nếu trang được bố cục có hình; khi đó phải rút chữ về ≤ 30). Hai cột Mát và Nóng; lớp $k=0$ là $(2;1)$, lớp $k=1$ là $(0{,}75;0{,}75)$, lớp $k=2$ là $(0{,}375;0{,}375)$, …; đỉnh cột chạm 3,5 và 2,5. Nếu trang quá chật thì bỏ H2, chỉ làm S4.

### Nit (người viết deck đọc, sinh viên không thấy)

- Trường "Liên kết" và "Lý do" chưa theo thứ tự mới:
  - `L03-3-02` ("← định nghĩa"), `L03-3-03` ("→ ma trận của $\pi_1$");
  - `L03-3-07` ("→ giải một lần"), `L03-3-08` ("← giải một lần");
  - `L03-4-01` ("← phản ví dụ; → câu hỏi");
  - `L03-6-03` ("← hệ quả"), `L03-6-04` ("← phương trình tối ưu").
  - Dòng "Thời lượng mạch 3" cũng còn ghi thứ tự cũ.
- `storyboard-chung.md` dòng 10 nói "storyboard giữ chúng ≤ 40". Luật và quyết định của điều phối viên cho trần 50 với trang "Ý tưởng chứng minh"/"Hội tụ" không hình. Nên ghi rõ đây là ràng buộc của công cụ lint, không phải của luật.

---

## Câu hỏi cho tác giả

1. **Câu hỏi trung tâm** chỉ hỏi về giá trị của *một* chính sách, trong khi mạch 5–6 và `L03-7-02` đi tới chính sách tốt nhất. Câu này phải chép đúng ghi chú (NT11), nên muốn đổi thì phải đổi từ ghi chú. Câu hỏi này đã nêu ở vòng trước; không tính điểm.
2. **Trần 50 và `deck_lint.py`**: S4 đưa `L03-3-06` lên khoảng 49, đúng luật nhưng lint báo `SYLL40`. Nên sửa lint theo luật, hay chấp nhận cảnh báo?
3. **Câu tự kiểm tra 1 của ghi chú §1.1** có cùng lỗ hổng như `L03-1-09` (so $\mathbb E[R_1]$ với $\mathbb E[R_2]$). Có muốn sửa ghi chú cho khớp S1 không, chẳng hạn hỏi thêm $\mathbb E[R_3]=-\tfrac3{16}$ hoặc so với $\pi_1$?
4. **Ví dụ 03.6 dùng nghịch đảo**, còn Thuật toán 03.11 cấm nghịch đảo. Giữ nghịch đảo ở `L03-4-01` theo ghi chú và thêm câu nối ở S3, hay đổi sang khử hai hàng (lệch ghi chú)?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | mốc 8: thấy vì sao cần từ ô "?" ở `L03-1-05` và trang ứng dụng có nguồn, nhưng lý do chọn đều khó tính ở `L03-1-09` không chặt và ô "?" chỉ được điền bằng số máy ở `L03-4-07`. |
| Hiểu trực quan thuật toán | 8,5 | giữa mốc 8 và 9: ý tưởng sát listing, mỗi bước có chú thích và lượt chạy tay khớp; còn mâu thuẫn nghịch đảo/khử Gauss ở `L03-4-01` và hệ của chọn đều không được giải. |
| Mạch dẫn dắt | 8 | mốc 8: các lệch D1, D2, D4, D6 đã sửa và mỗi mạch có câu nối vào/ra; còn lý do sai cặp ở `L03-1-09`, trực giác đến sau phát biểu ở mạch 3, số không đường tính ở `L03-5-01`. |
| Trực quan hóa | 8 | mốc 8: hình mang ý chính ở mạch 1, 2, 3, 5, 6 và sơ đồ neo đã có số mạch; phân phối trạng thái đổi theo bước và chuỗi Neumann vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | mốc 8: các công thức trung tâm có nhãn và dòng thay số, kể cả trên chọn đều; $P_\pi^k$ (`L03-3-05`) và $r(s,a)$, $p(s'\mid s,a)$ (`L03-2-04`) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | mốc 8: phương trình Bellman và định lý chứng nhận đủ trực giác và ý tưởng chứng minh; định lý nghiệm duy nhất thiếu trực giác trước phát biểu và vế (c) không có dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | giữa mốc 8 và 9: mỗi dòng listing có chú thích tính chất (trung bình theo $\pi$, tổng hàng ≤ 1, nghiệm duy nhất, $q$ theo $v$) và chứng nhận nối với `TÍNH-Q`; riêng "không tính $A^{-1}$" và cách chia tỉ lệ dung sai chưa có lý do trên trang. |
