# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 66 trang (L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-06, L03-4-07, L03-4-08, L03-4-10, L03-6-11, L03-6-12, L03-6-13, L03-1-07, L03-7-02, L03-1-03, L03-6-09, L03-2-01, L03-2-05, L03-2-07, L03-2-10, L03-2-08, L03-2-03, L03-3-02, L03-4-09, L03-3-03, L03-3-06, L03-3-07, L03-3-08, L03-3-04, L03-5-02, L03-5-06, L03-5-01, L03-5-05, L03-6-03, L03-6-08, L03-6-10, L03-6-01, L03-1-02, L03-1-05, L03-1-06, L03-1-08, L03-7-07, L03-1-09, L03-7-05, L03-6-06, L03-2-02, L03-2-04, L03-2-06, L03-2-09, L03-3-01, L03-3-05, L03-5-03, L03-5-04, L03-6-02, L03-6-04, L03-6-05, L03-6-07, L03-4-00, L03-4-05, L03-1-01, L03-1-04, L03-7-01, L03-2-00, L03-3-00, L03-5-00, L03-6-00, L03-7-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Nhận xét storyboard Bài 03 "Phương trình Bellman" (bản sau vòng 2)

Tôi đã đọc `storyboard-chung.md` (câu hỏi trung tâm, bảng mạch, ánh xạ NT-RL-14) và mục "Mặt trang" cùng hình dự kiến ở `storyboard-cac-mach.md`, rồi đối chiếu với `ghi-chu.md` và `nhan-xet-truoc.md`.

**Kiểm số.** Tôi tính lại mọi số trên mặt trang, và tất cả đều đúng:
- `L03-1-09`: phân phối $(\tfrac34;\tfrac14)$, $(\tfrac58;\tfrac14;\tfrac18)$; $\mathbb E[R_2]=0$, $\mathbb E[R_3]=-\tfrac3{16}$.
- `L03-2-07`: $2{,}5$ tại Nóng.
- `L03-3-05`: $P_{\pi_1}^2=P_{\pi_1}$, $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$.
- `L03-3-07`: $(-6;-10)$.
- `L03-4-01`: bảng vết khử Gauss.
- `L03-4-05`, `L03-4-06`: chạy tay trên luôn nhanh.
- `L03-4-09`: $(\tfrac{24}{17};-\tfrac{84}{17})$.
- `L03-5-01`: $(2;2)$ và $(2;-10)$.
- `L03-6-08`: $(15{,}5;14{,}5)$.
- `L03-6-09`: điểm gãy $6{,}5$, nghiệm $3{,}5$.
- `L03-6-10`: $-\tfrac{67}3$, $-\tfrac{70}3$; ở Mát $-\tfrac{139}6<-\tfrac{67}3$.
- `L03-6-13`: $\tfrac1{1-\gamma^2}$, $\tfrac{2\gamma}{1-\gamma^2}$, hiệu $1-2\gamma$.

Có một chỗ đúng số nhưng sai về phương pháp, ở `L03-4-01` (xem G2).

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của bài

Bài 02 tính được giá trị của bốn chính sách tất định trên xe đua, mỗi chính sách bằng một cách riêng: chuỗi hình học cho $\pi_1$, liệt kê cho luôn nhanh. Ô của chọn đều còn "?" (`L03-1-05`). Hình `L03-1-09` cho tôi thấy lý do:
- dưới $\pi_1$, phân phối trạng thái đứng yên từ bước 1, nên thưởng kỳ vọng mỗi bước đều là $1{,}5$ và cộng được thành chuỗi hình học;
- dưới chọn đều, phân phối trôi và rò dần sang Quá nhiệt, nên mỗi bước cho một số mới ($1{,}5;0;-\tfrac3{16}$).

Tồn kho và backgammon cũng phải đánh giá một quy tắc cố định bằng phép "nhìn trước" (`L03-1-08`, nguồn ở đầu cột). Bài đi qua các bước sau:
1. Viết một phương trình nối giá trị của các trạng thái kề nhau.
2. Gom các phương trình thành một hệ tuyến tính có đúng một nghiệm khi $\gamma<1$.
3. Giải hệ bằng một thuật toán, và ô "?" được điền ở `L03-4-09`.
4. So sánh các chính sách và định nghĩa $v_*$.
5. Dùng phương trình có cực đại để chứng nhận $\pi_1$ tối ưu.

Bài dừng ở chỗ chưa có cách tìm ứng viên.

Còn một chỗ tôi không tự nối được:
- `L03-6-01` nói "vô số chính sách, liệt kê chỉ chạm bốn góc".
- `L03-6-09` lại ghi giới hạn là "$\lvert\mathcal A\rvert^n$ chính sách tất định", như thể chỉ cần xét chính sách tất định.
- Không trang nào nói rằng luôn có một chính sách tất định tối ưu. Vì thế tôi không biết vì sao số chính sách tất định là giới hạn đúng. **Không rút ra được từ trang chiếu (`L03-6-04`/`L03-6-05` → `L03-6-09`).**

### 2. Các phương pháp và thuật toán

**(a) Cách tính của Bài 02** (`L03-1-05`, `L03-1-09`).
- Ý tưởng: dựa vào cấu trúc riêng của từng chính sách.
- Vì sao không đủ: lý do giờ đã chặt (phân phối giữ nguyên hay trôi).
- Hụt nhỏ: trang chỉ chú thích hai số $1{,}5$ ở Mát và $-4{,}5$ ở Nóng, không có đường tính, dù tôi tự tính được từ `racing-mdp.svg`. Chữ trên trang cũng không nói "thưởng kỳ vọng như nhau thì cộng thành chuỗi hình học"; tôi phải tự nối với cột "Ở Bài 02".

**(b) Phương trình Bellman kỳ vọng** (mạch 2).
- Ý tưởng: giá trị ở gốc cây một bước là trung bình có trọng số của các lá.
- Kể bằng lời:
  1. Tách lợi tức thành thưởng đầu cộng phần sau đã chiết khấu.
  2. Lấy trung bình theo lựa chọn của tác tử, rồi theo phản hồi của môi trường.
  3. Thay kỳ vọng của phần sau bằng giá trị trạng thái kế. Bước này cần tính Markov ở mọi bước sau và cần chính sách dừng; hình hai lịch sử ở `L03-2-03` cho thấy vì sao lịch sử không thêm thông tin.
- Vì sao giải được vấn đề: không cần cấu trúc riêng nào, nên đúng với mọi chính sách.
- Khác (a): chỉ nối các trạng thái kề nhau, không cộng cả chuỗi.
- **Chỗ vấp:**
  - Trên cây `L03-2-02`, nhãn ③ là "thay bằng $v(s')$".
  - Ở `L03-2-08`, dòng ③ lại là tầng phản hồi ("②, ③ hai tầng"), còn việc thay bằng $v$ là dòng ④.
  - Cùng một nhãn ③ mang hai nghĩa ở hai trang. Ghi chú của storyboard nói nhãn của cây là "① tách, ②③ hai tầng, ④ thay", nhưng mô tả hình lại ghi ①②③. **Không rút ra được từ trang chiếu (`L03-2-02` ↔ `L03-2-08`).**

**(c) Dạng ma trận và nghiệm duy nhất** (mạch 3).
- Ý tưởng: lấy trung bình theo chính sách trước, mỗi cạnh của đồ thị thành một ô của ma trận (`L03-3-02`). Hệ có dạng "giá trị = thưởng một bước + chiết khấu × giá trị bước sau".
- Vì sao nghiệm duy nhất (`L03-3-06`): nhân với ma trận chuyển không làm tăng phần tử lớn nhất về trị tuyệt đối. Thêm thừa số $\gamma<1$ thì hiệu hai nghiệm phải bằng 0.
- Chuỗi Neumann: mỗi lần thế phương trình vào chính nó thì nhân thêm $\gamma P_\pi$ (`L03-3-05`).
- Khi $\gamma=1$, luôn chậm làm hệ vô nghiệm (`L03-3-07`).
- Hụt:
  - Chú giải "(2) chuyển nhiều bước" không nói $P_\pi^kr_\pi$ là thưởng kỳ vọng sau $k$ bước. Tôi chỉ đoán được nhờ dòng "Ý nghĩa:". **Không rút ra được từ trang chiếu (`L03-3-05`).**
  - Từ "chỉ có nghiệm 0" sang "khả nghịch" (vế đầu của định lý) không có dòng nào (`L03-3-06`).

**(d) `ĐÁNH-GIÁ-GIẢI-HỆ`** (mạch 4).
- Ý tưởng: hệ có đúng một nghiệm, nên khử từng ẩn, thế ngược, rồi kiểm.
- Kể bằng lời:
  1. Với mỗi trạng thái, hành động và phản hồi, lấy trọng số bằng xác suất chọn nhân xác suất phản hồi. Cộng trọng số nhân thưởng vào ô thưởng, cộng trọng số vào ô của trạng thái kế nếu trạng thái đó chưa kết thúc.
  2. Kiểm mỗi tổng hàng không quá 1.
  3. Lập $A=I-\gamma P$ và khử Gauss, không lập nghịch đảo (`L03-4-07`: tốn gấp ba).
  4. Đo phần dư.
  5. Nhìn trước một bước từ $v$ để có $q$.
- Vì sao đúng: mỗi dòng listing có chú thích gắn với tính chất của nó.
- Ý tưởng, listing và lượt chạy tay giờ dùng cùng một cách giải.
- Khác (a): chạy được cho mọi chính sách, dừng sau hữu hạn phép tính.
- Hụt:
  - Hàng "kiểm" ở `L03-4-01` thế nghiệm vào **hàng Mát**, đúng hàng vừa dùng để thế ngược, nên phần dư bằng 0 theo cách dựng. Tôi học được rằng "kiểm" là thao tác luôn qua.
  - Con số $\tfrac23n^3$ (`L03-4-08`) không có đường tính. **Không rút ra được từ trang chiếu (`L03-4-08`).**
  - Ở `L03-4-09`, phép giải hệ $2\times2$ nhảy thẳng tới $\tfrac{24}{17}$.

**(e) Thứ tự và giá trị tối ưu** (mạch 5).
- So sánh ở từng trạng thái. Với $\gamma=0$, luôn nhanh và luôn chậm không so sánh được, nên đây là thứ tự bộ phận.
- $v_*$ là cận trên lấy riêng ở từng trạng thái. Mặt phẳng giá trị (`L03-5-05`) cho thấy $v_*$ là giao của hai vạch cực đại, và $\pi_1$ đạt đúng điểm đó.
- Kể lại được đầy đủ.

**(f) Chứng nhận tối ưu, đọc chính sách từ $q_*$** (mạch 6).
- Ý tưởng: không liệt kê, mà kiểm một ứng viên với phương trình "cực đại thay trung bình".
- Kể bằng lời:
  1. Chạy `TÍNH-Q` trên ứng viên.
  2. So cực đại ở mỗi hàng với ứng viên (`L03-6-03`).
  3. Chính sách tham lam có đúng giá trị ứng viên, và mọi chính sách khác không vượt, nhờ phần dư không âm và chuỗi Neumann không âm (`L03-6-06`). Vậy ứng viên là $v_*$.
  4. Với $q_*$, chọn ô lớn nhất mỗi hàng, không cần $p$.
- Khác (d): (d) đánh giá một chính sách; (f) so với mọi chính sách cùng lúc, nhưng phương trình không còn tuyến tính (`L03-6-09`, hình đường bao gãy).
- Hụt:
  - Ở `L03-6-06`, dòng thay số dùng trọng số $\tfrac12,\tfrac12$ nhưng không nói $\pi'$ là chọn đều.
  - Ở `L03-6-10`, ứng viên $(-\tfrac{67}3;-23)$ không có đường tính; ở Mát chỉ có chữ "cũng vậy".
  - Ở `L03-6-13`, $v_{\mathrm{trai}}$ đọc được thành "giá trị của trạng thái trái", vì hình `L03-6-12` cũng đặt tên hai nút là "trái" và "phải".

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hụt |
|---|---|---|
| Bellman kỳ vọng (`L03-2-07`) | (1) tác tử chọn; (2) môi trường phản hồi; (3) thưởng bước đầu; (4) giá trị kế đã chiết khấu. Dòng thay số tại Nóng đi qua đủ bốn nhãn. | đủ |
| $q_\pi$ theo $v_\pi$ (`L03-2-04`) | ấn định hành động đầu; (2)–(4) như trên; dạng $r(s,a)$ đã nhắc ở `L03-1-02` | đủ |
| $v_\pi$ theo $q_\pi$ (`L03-2-06`) | trung bình theo xác suất chọn | đủ |
| $P_\pi$, $r_\pi$ (`L03-3-03`) | trung bình theo chính sách; ví dụ chọn đều ở Mát cho $(\tfrac34;\tfrac14)$ và $1{,}5$ | đủ |
| Dạng ma trận (`L03-3-04`) | thưởng một bước cộng giá trị bước sau; hàng $i$ là phương trình tại $s_i$ | đủ |
| Chuỗi Neumann (`L03-3-05`) | (1) chiết khấu; (2) chuyển nhiều bước | không nói $P_\pi^kr_\pi$ là thưởng kỳ vọng sau $k$ bước |
| $v_*=\sup_\pi v_\pi$ (`L03-5-04`) | cận trên riêng ở từng trạng thái; ở $\gamma=0$, trung bình ≤ cực đại cho $(2;1)$ | đủ |
| Bellman tối ưu (`L03-6-02`) | (1) cực đại theo hành động thay cho chính sách; (2) môi trường vẫn lấy trung bình; ứng viên là $v_{\pi_1}$ | đủ |
| Chứng nhận (`L03-6-05`, `L03-6-06`) | (a) tham lam đạt $v$; (b) phần dư $u\ge0$, Neumann cho $v\ge v_{\pi'}$; (c) $v=v_*$ | không nói $\pi'$ ở dòng thay số là chọn đều |
| Bài tổng hợp (`L03-6-13`) | hai bước tại gốc; hiệu $q$ bằng $1-2\gamma$ | $v_{\mathrm{trai}}$ trùng tên nút |

**Những chỗ "không rút ra được từ trang chiếu"** (cần sửa trước):
- `L03-2-02` ↔ `L03-2-08`: nhãn ③ mang hai nghĩa.
- `L03-3-05`: chưa nói nghĩa của $P_\pi^kr_\pi$.
- `L03-4-08`: đường tính của $\tfrac23n^3$.
- `L03-6-04`/`L03-6-05` → `L03-6-09`: chưa nói có chính sách tất định tối ưu.

Danh sách này còn bốn mục, bản trước có sáu, và không mục nào còn là lỗi lập luận.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm | Mức | Còn lại |
|---|---|---|---|
| M1/S1: lý do ở `L03-1-09`, hình H1′ | hình `state-dist-steps.svg` có hai hàng; hiển thị có nhãn $\Pr(S_1=\cdot)$; thêm $\mathbb E[R_3]$; kết luận "giữ hay trôi" | **Tốt** | $1{,}5$, $-4{,}5$ chỉ có ở chú thích góc; hình ghi $-0{,}19$ còn hiển thị ghi $-\tfrac3{16}$ |
| M2/S4: trực giác và chuỗi Neumann ở mạch 3 | `L03-3-05`: dòng "Trực quan." mới, tách hai nhãn, thêm $P_{\pi_1}^2=P_{\pi_1}$. `L03-3-06` không đổi | **Khá** | nghĩa của $P^kr$; bước "khả nghịch"; không có dòng tổng lồng |
| M3/S5: đường tính ở `L03-5-01` | có hiển thị cho $\pi_{\mathrm{ch}}$, $\pi_2$ | **Tốt** | — |
| M4: tiêu đề `L03-4-09` | đổi thành "`LẬP-HỆ` và ô "?" của chọn đều" | **Tốt** | — |
| S2: giải hệ của chọn đều | `L03-4-09` có đường tính, có dòng "Ô "?" của bài toán đã điền." | **Tốt** | phép giải $2\times2$ nhảy bước; câu hỏi không còn "nhanh" (G9) |
| S3: nghịch đảo hay khử Gauss | `L03-4-01` dựng lại thành bảng vết khử Gauss; `L03-4-07` nêu lý do "tốn gấp ba" | **Tốt**, vượt đề xuất | hàng "kiểm" dùng lại hàng vừa thế ngược (G2) |
| S6: nhắc $r(s,a)$, $p(s'\mid s,a)$, chữ "dừng" | `L03-1-02` | **Tốt** | — |
| S7: nguồn cho $\gamma=1$ (`L03-3-07`) | **không làm** | — | trang còn 11 âm tiết trống; ghi chú có nguồn Sutton và Barto §4.1 |
| S8: "ứng viên" ở `L03-6-02` | có | **Tốt** | — |
| S9: `L03-6-05` "nghiệm tồn tại, là giá trị tối ưu" | có | **Tốt** | — |
| S10: `L03-6-10` | có câu nối nguồn ứng viên; dùng $q$ thay $q_*$; "ở Mát cũng vậy" | **Khá** | ứng viên và phép kiểm ở Mát chưa có số |
| S11: dòng `pre` cho chứng nhận; dung sai | chú thích "dung sai theo cỡ của r" ở `L03-4-03`; không có `pre` chứng nhận | **Một phần** | vòng rút gọn không đòi, nên chỉ là tinh chỉnh (G13) |
| H1′ | có | **Tốt** | thêm nhãn ≤ 5 âm tiết (G11) |
| H2: chuỗi Neumann xếp chồng | không làm, thay bằng dòng $P^2=P$ | chấp nhận | — |
| Nit "Liên kết"/"Lý do" theo thứ tự mới | đã cập nhật ở `L03-3-02`, `-3-07`, `-4-01`, `-6-03`, `-6-04` | **Tốt** | dòng "Thời lượng" của mạch 2 và mạch 3 còn liệt kê theo thứ tự cũ |

Tóm lại: các lỗi lập luận (M1) và các con số nhảy cóc (M3, S2, S3) đã sửa gọn, và deck vẫn 69 trang. Phần còn lại là những chỗ nối nhỏ: nhãn của cây, nghĩa của $P^k$, chính sách tất định tối ưu, và vài con số chưa có đường tính.

---

## Mạch truyện cả bài

| Mạch | Câu hỏi sinh viên thấy | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | Vì sao Bài 02 không tính được chọn đều? | ô "?"; "giữ hay trôi" | Lý do giờ đúng và được vẽ. |
| 2 | Có hệ thức nào đúng cho mọi chính sách? | phương trình Bellman; chỗ dùng tính Markov và tính dừng | Mạch chặt; chỉ vấp ở nhãn ③. |
| 3 | Dạng chung và điều kiện để nghiệm duy nhất? | $(I-\gamma P_\pi)v=r_\pi$, nghiệm duy nhất, phản ví dụ $\gamma=1$ | Trực giác đứng ngay sau công thức, trên cùng trang: chấp nhận được. |
| 4 | Giải hệ $n$ ẩn thế nào, tốn bao nhiêu? | thuật toán; $(-\tfrac23;-10)$; $q>v$; ô "?" được điền | Vòng rút gọn đủ. Kết quả $q>v$ ở `L03-4-06` để lơ lửng. |
| 5 | Chính sách nào tốt nhất? | thứ tự bộ phận, $v_*$, chính sách tối ưu | Gọn, hình mặt phẳng giá trị tốt. |
| 6 | Làm sao so $\pi_1$ với vô số chính sách? | chứng nhận, $q_*$, giới hạn, bài tổng hợp | Thiếu một dòng nối "tham lam là tất định" sang `L03-6-09`. |
| 7 | Câu trả lời có điều kiện | sơ đồ, hai bảng, câu hỏi tự kiểm tra | Định tính. Câu 2 ở `L03-7-05` hai nghĩa (G5). |

**Liên kết giữa các mạch.** Sáu chỗ nối đều có câu nối vào và câu nối ra trên mặt trang, khớp với `storyboard-chung.md` §2. Sợi chỉ "chọn đều" giờ đã khép: `L03-1-05` → `L03-1-09` → `L03-2-01` → `L03-2-10` → `L03-3-01` → `L03-3-03` → `L03-4-09`. Chỗ nối 4 → 5 vẫn yếu nhất:
- `L03-4-06` cho thấy đổi hành động đầu thì lợi tức lớn hơn, một dữ kiện rất gợi.
- Mặt trang không rút ra từ đó "luôn nhanh chưa tốt nhất".
- `L03-4-10` ra bằng một câu chung ("Chưa biết chính sách nào tốt hơn."), đặt trên trang bài tập lưới, không gắn với dữ kiện đó.

---

## Kiểm trình tự NT-RL-14 và các yêu cầu riêng

| Bước / yêu cầu | Nơi trên deck | Đạt | Ghi chú |
|---|---|---|---|
| Khung mở đầu (bìa ≤ 22, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | `L03-1-01` … `L03-1-04`, `L03-1-07` | Đạt | — |
| Giới hạn Bài 02 để lại | `L03-1-05`, `L03-1-09` | Đạt | `L03-1-05` chưa ghi $\gamma=\tfrac12$ trên mặt trang (G8) |
| 1 bài toán · 2 ví dụ xe đua · 3 ứng dụng có nguồn | `L03-1-05`, `L03-1-06`, `L03-1-08` | Đạt | — |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 5, 6 | Đạt | ở mạch 3, trực giác của định lý nằm cùng trang và sau phát biểu, nên không trừ |
| 5 ý tưởng + một bước tính tay | `L03-4-01` | Đạt | hàng "kiểm" không có tác dụng (G2) |
| 6 listing chia hàm con; chạy tay hiện dần ngay sau | `L03-4-02` … `L03-4-06` | Đạt | — |
| 7 trang "Cài đặt" (không mã) | `L03-4-07` | Đạt | — |
| 8 trang "Hội tụ: …" | `L03-4-08` | Đạt | $\tfrac23n^3$ chưa có đường tính |
| 9 cải tiến | mạch 5, 6 | Đạt | không có `pre` chứng nhận; không bắt buộc |
| "Câu hỏi:" mỗi mạch nội dung | `L03-1-09`, `L03-2-08`, `L03-2-10`, `L03-3-06`, `L03-3-08`, `L03-4-09`, `L03-5-06`, `L03-6-10` | Đạt | `L03-4-09` dài hơn một câu hỏi "nhanh" |
| "Bài tập: …" cuối mạch thuật toán | `L03-4-10`, `L03-6-11` | Đạt | — |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | Đạt | — |
| Chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ | `L03-1-02` | Đạt | — |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-1-02`, "giả thiết chung" ở mỗi khối | Gần đạt | "Lưu ý:" ở `L03-3-07` nêu kết quả cho $\gamma=1$ mà không có nguồn |
| Sự tồn tại nghiệm phương trình tối ưu chỉ dẫn nguồn | `L03-6-05`, `L03-7-03` | Đạt | — |

---

## Điểm trừ

**Mạch dẫn dắt**
- **D1.** `L03-2-02` ↔ `L03-2-08`: nhãn ③ của cây ("thay bằng $v(s')$") trùng số với dòng ③ của chứng minh (tầng phản hồi). Sinh viên nối sai cây với chứng minh. Sửa ở G1.
- **D2.** `L03-4-06` → `L03-4-10` → `L03-5-01`: dữ kiện $q>v$ không được rút thành vấn đề của mạch 5. Sửa ở G6.
- **D3.** `L03-6-01` → `L03-6-09`: lý do mở mạch 6 là "vô số chính sách", nhưng giới hạn ở `L03-6-09` lại đếm chính sách tất định, và không trang nào nói có chính sách tất định tối ưu. Sửa ở G4.

**Hiểu trực quan thuật toán**
- `L03-4-01`: hàng "kiểm" thế nghiệm vào đúng hàng vừa dùng để thế ngược, nên phép kiểm luôn qua.
- `L03-4-08`: $\tfrac23n^3$ không có đường tính.

**Liên kết ví dụ–toán**
- `L03-3-05`: nhãn (2) không nói số hạng đo gì.
- `L03-6-13`: $v_{\mathrm{trai}}$ trùng tên nút ở hình `L03-6-12`.

**Cân bằng trực giác–chứng minh**
- `L03-3-06`: không có dòng "chỉ nghiệm 0 ⇒ khả nghịch".
- `L03-6-07`: "$q$ của tham lam theo $v_*$, lớn nhất trong $\Pi$" chưa có lý do (vì $v_\pi\le v_*$ ở mọi trạng thái kế).

**Trực quan hóa**
- Chuỗi Neumann vẫn chỉ viết bằng chữ.
- Hình cây `L03-2-02` mâu thuẫn nhãn với trang chứng minh.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

Mọi đề xuất sửa trên trang có sẵn; deck giữ 69 trang.

**G1. `L03-2-02`: đánh lại nhãn của cây cho khớp bốn dòng ở `L03-2-08`.**
- ① "tách lợi tức"; ② "chọn" ở tầng hành động; ③ "phản hồi" ở tầng phản hồi; ④ "thay bằng $v(s')$" dưới lá.
- Ba fragment giữ nguyên: ②③ hiện cùng dòng tính thứ nhất.
- Mỗi nhãn ≤ 5 âm tiết, nên số đếm giữ khoảng 16/30.

**G2. `L03-4-01`: kiểm ở hàng chưa dùng.**
- Thay hàng "kiểm" bằng: hàng Nóng $-\tfrac14\cdot3{,}5+\tfrac34\cdot2{,}5-\tA1$, kết quả $0$.
- Ô "việc" ghi "kiểm hàng kia". Số đếm giữ khoảng 30/40.
- Dòng này cũng chuẩn bị cho `KIỂM-PHẦN-DƯ`, là hàm đo cả hai hàng.

**G3. `L03-3-05`: cho nhãn (2) một nghĩa đo được.**
- Đặt nhãn $\underbrace{P_\pi^k\,r_\pi}_{(2)}$; chú giải "(1) chiết khấu · (2) thưởng kỳ vọng sau từng ấy bước".
- Rút "**Ý nghĩa:** với $\pi_1$:" thành "**Ý nghĩa:**", vì hiển thị đã có $P_{\pi_1}$. Số đếm khoảng 36 − 2 + 4 = 38/40; ký hiệu nội dòng còn 3.
- Sinh viên sẽ thấy hàng $\pi_1$ của hình `L03-1-09` ($2;1{,}5;1{,}5$) chính là các số hạng của chuỗi.

**G4. `L03-6-04`: nói rằng tham lam cho chính sách tất định.**
- Thêm dòng hiện dần "Chọn một hành động mỗi trạng thái: được chính sách tất định." (12 âm tiết, khoảng 38/40, ký hiệu nội dòng giữ 4).
- Định lý `L03-6-05` cùng dòng "Lưu ý:" tồn tại khi đó cho ra chính sách tất định tối ưu, đúng câu của ghi chú (dòng 921). Hàng "$\lvert\mathcal A\rvert^n$ tất định" ở `L03-6-09` có lý do, và câu 2 ở `L03-7-05` không còn hai nghĩa.

**G5. `L03-7-05`, câu 2: trả về ý của câu ôn 1 trong ghi chú.**
- Câu hiện tại "vì sao chưa đủ?" có hai đáp án: nếu đã có kết quả tồn tại thì liệt kê chính sách tất định là đủ.
- Đề xuất: "Chỉ so các chính sách tất định: đã chứng minh được tối ưu chưa?" (12 âm tiết, thay 13, nên trang còn ≤ 57/60).
- Câu này kiểm đúng một phân biệt: so sánh thì khác chứng nhận trên mọi chính sách.

**G6. `L03-4-06`: rút vấn đề cho mạch 5.**
- Viết dòng "Diễn giải:" thành "chậm ở bước đầu, sau đó luôn nhanh: lợi tức kỳ vọng lớn hơn, nên luôn nhanh chưa tốt nhất." (khoảng 30/40).
- Câu nối vào `L03-5-01` khi đó có lý do, và chỗ nối không nêu tên bài sau.

**G7. `L03-6-12`, `L03-6-13`: bỏ trùng tên.**
- Trên hình `left-right-mdp.svg`, đặt tên hai nút bên là "A" (trái) và "B" (phải); hai cạnh ra từ gốc vẫn ghi hành động "trái", "phải".
- Ở `L03-6-13`, viết $v_{\pi_{\mathrm{trai}}}(\mathrm g)$, $v_{\pi_{\mathrm{phai}}}(\mathrm g)$ trong hiển thị và đầu bảng. Công thức hiển thị và số trong ô không tính âm tiết.

**G8. `L03-1-05`: ghi $\gamma$ trên trang.** Thêm chú thích bảng "xe đua, $\gamma=\tfrac12$" (khoảng 31/40, 3 ký hiệu nội dòng). Hiện $\gamma=\tfrac12$ lần đầu lên mặt trang ở `L03-2-02`, trong khi các số $3{,}5$, $-\tfrac23$ đã cần nó từ trước.

**G9. `L03-4-09`: câu hỏi nhanh, lời giải đủ.**
- Hộp chỉ hỏi "Chọn đều: `LẬP-HỆ` cho hàng Nóng nào?" (bớt khoảng 5 âm tiết).
- Phép giải giữ trong "Lời giải:". Trong hiển thị thứ hai thêm một dòng `aligned`: "nhân 8: $5v(\mathrm M)-v(\mathrm N)=12$, $-v(\mathrm M)+7v(\mathrm N)=-36$". Như vậy vẫn hai công thức hiển thị.

**G10. `L03-4-08`: đường tính của chi phí.** Ô "Thời gian" ghi $\sum_k2(n-k)^2\approx\tfrac23n^3$ phép tính, thay cho $\tfrac23n^3$. Số đếm không đổi: vẫn một ký hiệu nội dòng, số trong ô không tính.

**G11. `L03-1-09` (hình): nhãn ≤ 5 âm tiết, không tính vào số đếm.**
- Cuối hàng $\pi_1$ ghi "chuỗi hình học"; cuối hàng chọn đều ghi "mỗi bước số mới".
- Chú thích góc ghi "Mát: ½·1+½·2", "Nóng: ½·1+½·(−10)".
- Thay $-0{,}19$ bằng $-\tfrac3{16}$ cho khớp hiển thị.
- Kết luận "giữ thì cộng chuỗi" khi đó được vẽ mà trang không thêm chữ (29/30).

**G12. Các dòng thiếu số (mỗi dòng ≤ 6 âm tiết).**
- `L03-3-07`: "Lưu ý: … (Sutton và Barto, 2018)." Khoảng 35/40; đáp ứng yêu cầu "giả thiết đúng như ghi chú".
- `L03-6-06`: "Dòng (2) ở Mát, $\pi'$ chọn đều:" Khoảng 32/40, 4 ký hiệu nội dòng.
- `L03-6-10`: câu nối "Trừ $13$ mỗi bước; giải hệ luôn nhanh làm ứng viên." Hiển thị lời giải thêm dòng `aligned` $q(\mathrm M,\mathrm{ch})=-12+\tfrac12(-\tfrac{67}3)=-\tfrac{139}6<-\tfrac{67}3$. Khoảng 32/40.

**G13 (tinh chỉnh, Từ lý thuyết đến thuật toán).** Ở `L03-6-03`, thêm một khối `pre` ba dòng: `CHỨNG-NHẬN(p, γ, v)`: `q ← TÍNH-Q(p, γ, v)`; nếu `max_a q(s,a) = v(s)` ở mọi `s`: trả chính sách tham lam. Chữ trong `pre` không tính âm tiết. Hàng "Chứng nhận" ở `L03-7-04` khi đó có quy tắc cập nhật trỏ về một thủ tục đã thấy.

### Hình đề xuất (mô tả bằng lời)

- **`one-step-tree.svg` sửa** (`L03-2-02`).
  - Cây từ Mát dưới $\pi_1$, nhánh chậm mờ.
  - Bốn huy hiệu tròn cùng kiểu với cột nhãn của `L03-2-08`: ① trên mũi tên gốc → lá ("tách lợi tức"); ② cạnh tầng hành động ("chọn"); ③ cạnh tầng phản hồi ("phản hồi"); ④ dưới hai lá, cạnh tam giác "tương lai" thu về $3{,}5$ và $2{,}5$ ("thay bằng $v(s')$").
- **`state-dist-steps.svg` bổ sung** (`L03-1-09`): như G11. Hai nhãn cuối hàng đặt cạnh số thưởng kỳ vọng của bước 2.
- **`left-right-mdp.svg` sửa** (`L03-6-12`): ba nút "gốc", "A", "B". Cạnh gốc → A ghi "trái, +1", A → gốc ghi "0"; gốc → B ghi "phải, 0", B → gốc ghi "+2".

### Nit (cho người viết, sinh viên không thấy)

- `storyboard-chung.md`, bảng công thức trung tâm:
  - cột "Trực quan." của `L03-2-07` còn ghi "Gốc của cây một bước là trung bình các lá.", dòng đã bỏ khỏi mặt trang;
  - của `L03-3-05` còn ghi "$\gamma=0$: chỉ còn thưởng một bước.", mặt trang đã đổi;
  - chú giải (1) của `L03-6-02` lệch chữ với mặt trang.
- Ánh xạ NT-RL-14, bước 10: còn liệt kê `L03-6-06` là "câu hỏi của bước then chốt", nhưng trang này đã đổi hộp câu hỏi thành dòng "Lưu ý:".
- Dòng 77: "mạch 4" được nhắc hai lần.
- `L03-6-07`: "(hiện dần) (hiện dần)" lặp.
- Dòng "Thời lượng" của mạch 2 và mạch 3 còn liệt kê theo thứ tự trang cũ.
- `L03-2-01`: nhãn hình "kỳ vọng $=v(S_{t+1})$?" đọc như câu hỏi tu từ. Nên viết "kỳ vọng: $v(S_{t+1})$" và để bổ đề `L03-2-03` xác nhận.
- `L03-7-04`: ô Giới hạn "chọn đều chưa tính" là tên riêng của ví dụ. Có thể viết định tính hơn: "chính sách không cấu trúc".

---

## Câu hỏi cho tác giả

1. **Phạm vi câu hỏi trung tâm.** Câu hỏi chỉ hỏi giá trị của *một* chính sách, trong khi mạch 5–6 (21 trang, 39 phút) đi tới chính sách tối ưu. NT11 đòi chép đúng câu của ghi chú, nên muốn mở rộng thì phải sửa ghi chú trước. Câu này không tính vào điểm.
2. **Trần 50 và `deck_lint.py`.** Luật cho trang "Ý tưởng chứng minh: …" và "Hội tụ: …" không hình được 50 âm tiết, nhưng lint chỉ cho 40. Muốn thêm dòng "chỉ nghiệm 0 nên khả nghịch" (khoảng 8 âm tiết) vào `L03-3-06`, hiện ở 40, thì phải nâng lint theo luật hoặc chấp nhận cảnh báo `SYLL40`.
3. **Câu tự kiểm tra 1 của ghi chú §1.1.** Lời giải vẫn viết "hai số khác nhau vì phân phối của trạng thái đổi". Dưới $\pi_1$ cũng có $\mathbb E[R_1]\ne\mathbb E[R_2]$. Deck đã sửa ý này ở `L03-1-09`; có nên sửa ghi chú cho khớp không?
4. **Ví dụ 03.6 dùng nghịch đảo $2\times2$**, còn deck dùng khử Gauss với cùng số (T12 của vòng 2). Ghi chú cần đổi theo, hay giữ nghịch đảo ở ghi chú làm "Cách khác:"?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do mở bài giờ chặt và được vẽ (`L03-1-09`), ô "?" được điền có đường tính (`L03-4-09`), nhưng chưa kể lại được vì sao giới hạn ở `L03-6-09` là số chính sách tất định (thiếu dòng "tham lam là tất định"). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, listing và lượt chạy tay cùng một cách khử Gauss, mỗi bước có lý do; còn hàng "kiểm" không có tác dụng ở `L03-4-01` và $\tfrac23n^3$ không có đường tính ở `L03-4-08`. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự NT-RL-14 và mọi câu nối vào/ra đã đúng; còn nhãn ③ hai nghĩa (`L03-2-02` ↔ `L03-2-08`), dữ kiện $q>v$ bỏ lửng ở `L03-4-06`, và chỗ nối `L03-6-01` → `L03-6-09`. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: phân phối trôi, đồ thị → ma trận, mặt phẳng giá trị và đường bao gãy đều được vẽ; chuỗi Neumann vẫn chỉ viết bằng chữ, và hình cây `L03-2-02` mâu thuẫn nhãn với trang chứng minh. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức trung tâm có nhãn và dòng thay số trên xe đua; nhãn (2) ở `L03-3-05` chưa nói đo gì, và $v_{\mathrm{trai}}$ ở `L03-6-13` trùng tên nút. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Bellman, nghiệm duy nhất và chứng nhận đều có trực giác và ý tưởng chứng minh, sự tồn tại chỉ dẫn nguồn; còn thiếu dòng "chỉ nghiệm 0 nên khả nghịch" ở `L03-3-06` và lý do "lớn nhất trong $\Pi$" ở `L03-6-07`. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing gắn với một tính chất đã nêu (trung bình theo $\pi$, tổng hàng ≤ 1, nghiệm duy nhất, phần dư, $q$ theo $v$, dung sai theo cỡ của $r$), và chứng nhận nối với `TÍNH-Q`; khối `pre` cho chứng nhận chỉ là tinh chỉnh. |
