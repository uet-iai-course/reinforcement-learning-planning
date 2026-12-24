# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 64 trang (L03-3-08, L03-4-01, L03-4-02, L03-4-03, L03-4-05, L03-4-06, L03-4-07, L03-4-09, L03-6-11, L03-7-05, L03-7-06, L03-1-07, L03-7-02, L03-1-03, L03-2-01, L03-2-05, L03-2-07, L03-2-10, L03-2-08, L03-2-03, L03-3-03, L03-4-08, L03-3-02, L03-3-06, L03-3-07, L03-3-09, L03-3-04, L03-5-02, L03-5-06, L03-5-01, L03-5-05, L03-6-07, L03-6-08, L03-6-10, L03-6-01, L03-1-02, L03-1-05, L03-1-06, L03-1-08, L03-7-09, L03-1-09, L03-7-07, L03-6-05, L03-2-02, L03-2-04, L03-2-06, L03-2-09, L03-3-01, L03-3-05, L03-5-03, L03-5-04, L03-6-02, L03-6-03, L03-6-04, L03-6-06, L03-4-00, L03-1-01, L03-1-04, L03-7-01, L03-2-00, L03-3-00, L03-5-00, L03-6-00, L03-7-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 03, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 03 "Phương trình Bellman" (bản 1, 2026-12-24)

Phạm vi: `storyboard-chung.md` (câu hỏi trung tâm, bảng mạch, ánh xạ NT-RL-14) và `storyboard-cac-mach.md` (mặt trang, hình dự kiến), đối chiếu với `ghi-chu.md`. Tôi đã kiểm lại mọi con số tính tay trên mặt trang: $3{,}5$; $2{,}75$; $(-\tfrac23;-10)$; bốn giá trị $q$ của luôn nhanh; $(-6;-10)$ khi $\gamma=1$; $(1{,}41;-4{,}94)=(\tfrac{24}{17};-\tfrac{84}{17})$; $-\tfrac{70}{3}<-23$; $\tfrac{1}{1-\gamma^2}$, $\tfrac{2\gamma}{1-\gamma^2}$. Tất cả đều đúng. Các góp ý dưới đây nói về cách dẫn dắt và cách trình bày, không về lỗi số.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của bài

Ở Bài 02, giá trị của vài chính sách trên xe đua được tính bằng mẹo riêng: chuỗi hình học cho $\pi_1$, đếm số bước ở Mát cho luôn nhanh. Ô của chính sách "chọn đều" vẫn là "?" (`L03-1-05`). Bài này tìm một phương trình xác định giá trị của mọi chính sách khi biết hàm động lực. Bài đi theo các bước sau:
- nhìn trước một bước (phương trình Bellman kỳ vọng);
- gom mọi trạng thái thành một hệ tuyến tính có đúng một nghiệm khi $\gamma<1$;
- giải hệ bằng một thuật toán, tốn khoảng $\tfrac23n^3$ phép tính;
- so sánh các chính sách và định nghĩa $v_*$;
- dùng phương trình có cực đại để chứng nhận một chính sách là tối ưu mà không phải liệt kê.

Tôi kể lại được ý đồ này, với hai chỗ hụt:
- Ô "?" được lấp ở `L03-4-06` bằng một con số "máy cho" ($\approx(1{,}41;-4{,}94)$). Tôi không thấy thuật toán vừa học tự tay lấp ô đó.
- Ở trang ứng dụng (`L03-1-08`), tôi thấy trạng thái, hành động và thưởng của tồn kho và backgammon. Tôi không thấy chính sách cố định nào cần được đánh giá ở đó, cũng không thấy nguồn.

### 2. Các phương pháp và thuật toán

**(a) Mẹo của Bài 02** (`L03-1-05`, `L03-1-09`).
- Ý tưởng: tận dụng cấu trúc riêng của từng chính sách.
- Vì sao không đủ: lời giải ở `L03-1-09` nói "phân phối kế đổi theo trạng thái".
- Chỗ hụt: trang không cho thấy phân phối kế của chọn đều *khác thế nào*. Câu hỏi lại hỏi về luôn nhanh, trong khi ô "?" là của chọn đều. Tôi phải tự đoán vì sao chọn đều khó.

**(b) Phương trình Bellman kỳ vọng.** Đây là công cụ khái niệm, chưa phải thuật toán.
- Ý tưởng: giá trị ở gốc của cây một bước là trung bình có trọng số của các lá.
- Kể bằng lời:
  1. Tách lợi tức thành thưởng đầu cộng phần sau đã chiết khấu.
  2. Lấy trung bình theo lựa chọn của tác tử, rồi theo phản hồi của môi trường.
  3. Thay kỳ vọng của phần sau bằng giá trị của trạng thái kế. Bước này cần tính Markov.
- Vì sao giải được vấn đề: phương trình không cần cấu trúc riêng nào, nên đúng cho mọi chính sách.
- Khác mẹo Bài 02: chỉ nối các trạng thái kề nhau, không cộng cả chuỗi.
- Kể lại được đầy đủ từ `L03-2-01`, `L03-2-02`, `L03-2-07`, `L03-2-08`.

**(c) `ĐÁNH-GIÁ-GIẢI-HỆ`.**
- Ý tưởng: hệ có đúng một nghiệm, nên lập hệ rồi giải đúng một lần.
- Kể bằng lời:
  1. Với mỗi trạng thái, mỗi hành động chính sách có thể chọn và mỗi phản hồi, lấy trọng số bằng xác suất chọn nhân xác suất phản hồi.
  2. Cộng trọng số đó nhân phần thưởng vào ô thưởng của hàng. Cộng trọng số vào ô ma trận của trạng thái kế, trừ khi trạng thái kế là trạng thái kết thúc.
  3. Kiểm tổng mỗi hàng không vượt 1.
  4. Lập $A=I-\gamma P$ và giải bằng khử Gauss, không nghịch đảo.
  5. Thế nghiệm ngược vào hệ, đo phần dư.
  6. Nhìn trước một bước từ $v$ để có $q$.
- Vì sao đúng: định lý nghiệm duy nhất (`L03-3-05`) bảo đảm nghiệm của hệ chính là $v_\pi$.
- Khác mẹo Bài 02: chạy được cho mọi chính sách, dừng sau hữu hạn phép tính.
- Chỗ không kể trọn được:
  - Chạy tay trên luôn nhanh (`L03-4-03`) có mọi xác suất chọn bằng 0 hoặc 1. Dòng nhân trọng số `w ← π(a|sᵢ)·p(…)` vì vậy không lần nào được chạy với xác suất chọn thực sự nằm giữa 0 và 1. Tôi không thấy "trung bình theo chính sách" xảy ra trong thuật toán.
  - "Ba việc của mạch trước" (`L03-4-01`) dễ lẫn với "ba việc" của `L03-2-02`.
  - Tôi không biết vì sao tổng hàng lớn hơn 1 là lỗi, và vì sao dung sai nhân với $\max(1,\lVert r\rVert_\infty)$.
  - Cụm "không lặp" ở `L03-3-08` nhắc tới một phép lặp mà tôi chưa gặp.

**(d) Chứng nhận tối ưu và đọc chính sách từ $q_*$.**
- Ý tưởng: thay vì liệt kê vô số chính sách, kiểm xem một vector có thỏa phương trình "cực đại thay trung bình" hay không.
- Kể bằng lời:
  1. Từ vector đề xuất, tính bốn giá trị nhìn trước một bước.
  2. Lấy cực đại ở mỗi trạng thái; nếu cực đại bằng đúng vector thì vector thỏa phương trình.
  3. Chính sách chọn hành động đạt cực đại có giá trị bằng vector, và không chính sách nào vượt.
- Vì sao đúng: chính sách tham lam thỏa hệ tuyến tính của chính nó, nên nghiệm duy nhất cho giá trị của nó bằng vector. Với chính sách khác, trung bình không vượt cực đại, và chuỗi Neumann giữ dấu không âm.
- Khác (c): (c) chỉ đánh giá một chính sách; (d) so với mọi chính sách cùng lúc.
- Chỗ không kể trọn được:
  - `L03-6-02` viết "$v_*(s)=\max\ldots$" mà không nói đây là định nghĩa hay định lý, cũng không nói vì sao $v_*$ thỏa nó.
  - Dòng (2) của `L03-6-05` dùng đẳng thức $(r_{\pi'}+\gamma P_{\pi'}v)(s)=\sum_a\pi'(a\mid s)[\ldots]$, đẳng thức này không có trên trang nào.
  - Ở `L03-6-07`, tôi không biết bảng bốn ô chính là `TÍNH-Q` chạy trên $(3{,}5;2{,}5)$. Mối nối giữa chứng nhận và thuật toán của mạch 4 bị bỏ ngỏ.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hụt |
|---|---|---|
| Bellman kỳ vọng (`L03-2-07`) | (1) xác suất tác tử chọn $a$; (2) xác suất môi trường trả $(s',r)$; (3) thưởng bước đầu; (4) giá trị trạng thái kế, nhân $\gamma$. Tổng có trọng số của các lá cây cho giá trị ở gốc. Dòng thay số tại Nóng. | Số "3" trong $1+\tfrac12\cdot3$ không có đường tính trên trang. |
| $q_\pi$ theo $v_\pi$ (`L03-2-04`) | thưởng một bước, chiết khấu, giá trị kế; ấn định hành động đầu. | $r(s,a)$ và $p(s'\mid s,a)$ chưa được nhắc trên mặt trang (`L03-1-02` không có). Tôi không biết hai đại lượng này suy từ $p(s',r\mid s,a)$. |
| $v_\pi$ theo $q_\pi$ (`L03-2-06`) | trung bình theo xác suất chọn, không lấy cực đại. | đủ |
| Dạng ma trận (`L03-3-04`) | $r_\pi$ là thưởng một bước trung bình theo chính sách; $\gamma P_\pi v$ là giá trị bước sau; hàng $i$ là phương trình tại $s_i$. | Ở `L03-3-01`, tôi không biết hai phương trình là của chính sách nào, và hệ số $\tfrac14$ từ đâu ra ($\gamma\cdot p=\tfrac12\cdot\tfrac12$). |
| Chuỗi Neumann (`L03-3-05`) | số hạng thứ $k$ là thưởng kỳ vọng ở bước $k$, đã chiết khấu. | Trang không nói vì sao $P_\pi^k r_\pi$ là thưởng kỳ vọng ở bước $k$ ($P^k$ là xác suất chuyển $k$ bước). Số $1{,}5$ ở dòng "Ý nghĩa:" không có đường tính ($P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$). |
| $v_*=\sup_\pi v_\pi$ (`L03-5-04`) | cực đại lấy riêng ở mỗi trạng thái. | đủ |
| Bellman tối ưu (`L03-6-02`) | (1) cực đại theo hành động thay trung bình theo chính sách; (2) phản hồi vẫn lấy trung bình theo $p$. | Vai trò của phương trình chưa rõ: $v_*$ thỏa nó vì sao, hay nó là phương trình với ẩn $v$? |
| Chứng nhận (`L03-6-04`) | (a) chính sách tham lam đạt đúng $v$; (b) không chính sách nào vượt $v$; (c) $v=v_*$. | đủ, trừ dòng (2) của chứng minh như đã nêu. |

**Những chỗ "không rút ra được từ trang chiếu"** (cần sửa trước hết):
`L03-4-06` (giá trị của chọn đều không có đường tính); `L03-4-03` (dòng nhân trọng số theo chính sách không được chạy); `L03-3-05` (nghĩa của $P^k$, số $1{,}5$); `L03-3-01` (chính sách nào, hệ số $\tfrac14$); `L03-2-04` ($r(s,a)$, $p(s'\mid s,a)$); `L03-6-02` (vai trò của phương trình tối ưu); `L03-6-05` dòng (2); `L03-4-01` (tổng hàng lớn hơn 1, "ba việc"); `L03-3-06` (chưa có dòng nhắc lại rằng "hệ thuần nhất chỉ có nghiệm 0" kéo theo khả nghịch); `L03-7-06` (dòng "Kiểm phương trình tối ưu tại gốc" không có phép kiểm).

---

## Nhận xét mạch truyện cả bài

### Thứ tự mạch, câu hỏi và đầu ra

| Mạch | Câu hỏi sinh viên thấy được trên trang | Đầu ra | Nhận xét |
|---|---|---|---|
| 1. Mở đầu | Phương trình nào xác định giá trị? Vì sao mẹo cũ không đủ? | Ô "?" và lý do "phân phối kế đổi" | Câu hỏi cuối mạch nói về luôn nhanh, còn ô "?" là của chọn đều. Lực kéo của bài toán bị lệch sang một chính sách đã giải xong. |
| 2. Bellman kỳ vọng | Tách giá trị theo cách tách lợi tức? | Một phương trình mỗi trạng thái, chỗ dùng tính Markov | Mạch tốt nhất của deck: ví dụ, ba việc, bổ đề, hai hệ thức, định lý, chứng minh. Mạch chỉ kiểm lại các số đã biết ($\pi_1$), không viết phương trình nào có ẩn thật. |
| 3. Ma trận, nghiệm duy nhất | Gom thành hệ; khi nào có đúng một nghiệm? | $(I-\gamma P_\pi)v=r_\pi$, nghiệm duy nhất khi $\gamma<1$ | Thiếu trực giác trước định lý. Phần (c) (chuỗi Neumann) thiếu ý tưởng chứng minh, dù được dùng then chốt ở `L03-6-05`. Trang ý tưởng của thuật toán (`L03-3-08`) bị câu hỏi `L03-3-09` tách khỏi listing. |
| 4. Giải hệ | Quy trình cho MDP bất kỳ, chi phí? | Thuật toán, $(-\tfrac23;-10)$, $q>v$, $\tfrac23n^3$ | Chạy tay trên một chính sách tất định đã biết giá trị, nên ô "?" không được lấp bằng thuật toán. |
| 5. Thứ tự, $v_*$ | Chính sách nào tốt nhất? | Thứ tự bộ phận, $v_*$, chính sách tối ưu | Gọn. Phản ví dụ phải đổi sang $\gamma=0$, dù ở $\gamma=\tfrac12$ đã có sẵn một cặp không so sánh được (xem G7). |
| 6. Bellman tối ưu | Chứng nhận $\pi_1$ mà không liệt kê? | Chính sách tham lam, định lý chứng nhận, $q_*$, giới hạn | Ví dụ có số đến sau năm trang hình thức. Vai trò của phương trình ở `L03-6-02` chưa rõ. |
| 7. Tổng kết | Trả lời có điều kiện | Hai bảng, bài tổng hợp, câu hỏi tự kiểm tra | Bài tổng hợp đặt sai mạch (xem D1). |

### Liên kết giữa các mạch

- **1→2, 2→3:** liên kết rõ trên mặt trang (`L03-2-01`, `L03-3-01`). Riêng `L03-3-01` không nói hai phương trình là của $\pi_1$.
- **3→4:** liên kết ổn về nội dung. Câu hỏi `L03-3-09` chen giữa ý tưởng và listing làm đứt nhịp.
- **4→5:** tốt. Dòng "lái chậm một bước rồi luôn nhanh tốt hơn luôn nhanh" (`L03-4-05`) và câu nối `L03-4-09` cho thấy vì sao cần so sánh.
- **5→6:** tốt (`L03-5-05` "Lưu ý:", hình vuông `L03-6-01`).
- **6→7:** `L03-6-11` có câu nối ra. Nếu bài tổng hợp chuyển về mạch 6 (D1), câu nối này phải dời xuống cuối trang lời giải.
- **Cả bài:** thiếu một sợi chỉ xuyên suốt. Chọn đều là động lực ở `L03-1-05` nhưng biến mất cho tới một dòng ở `L03-4-06`. Đề xuất G1 biến chọn đều thành sợi chỉ đó: phương trình, rồi hệ, rồi chạy tay, rồi $q$, rồi so sánh, mà không thêm ví dụ thứ hai.

---

## Kiểm trình tự NT-RL-14 và các yêu cầu riêng của bài

| Bước / yêu cầu | Nơi trên deck | Đạt | Ghi chú |
|---|---|---|---|
| Khung mở đầu (bìa ≤ 22 âm tiết, tiên quyết, mục tiêu 3–5 dòng, nội dung, vấn đề trung tâm) | `L03-1-01` … `L03-1-04`, `L03-1-07` | Đạt | Vấn đề trung tâm đứng giữa ví dụ và ứng dụng (D3). |
| Giới hạn Bài 02 để lại | `L03-1-05` | Đạt, còn yếu | Câu nối "mẹo riêng" chưa nói thẳng "chính sách tổng quát: chưa tính tay được" (quyết định chốt cho phép câu này). |
| 1 bài toán | `L03-1-05` | Đạt | |
| 2 ví dụ chung xe đua | `L03-1-06` | Đạt | Có hình và bảng năm chính sách. |
| 3 ứng dụng có nguồn | `L03-1-08` | **Lệch** | Mặt trang không có nguồn; bảng không cho thấy chính sách cố định nào được đánh giá (D4). |
| 4 tính chất (mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra) | mạch 2, 3, 5, 6 | Lệch ở mạch 3, 6 | Mạch 3 thiếu trực giác trước `L03-3-05` (D5). Mạch 6 có ví dụ sau phát biểu (D2). Mạch 2 đặt ví dụ trước trực giác, nhưng hình cây ở `L03-2-01` đóng vai trực giác nên chấp nhận được. |
| 5 ý tưởng + một cập nhật tính tay | `L03-3-08` | Đạt, sai chỗ | Bị `L03-3-09` và trang tiêu đề mạch 4 tách khỏi listing (D6). |
| 6 listing chia hàm con + chạy tay hiện dần | `L03-4-01` … `L03-4-05` | Đạt về hình thức | Chạy tay không chạy dòng nhân trọng số theo chính sách (G1). |
| 7 cài đặt (không mã) | `L03-4-06` | Đạt | Dòng chọn đều là con số không có đường tính. |
| 8 "Hội tụ: …" | `L03-4-07` | Đạt | Gộp dừng, thời gian, bộ nhớ, mô hình; có "Bảo đảm:". |
| 9 cải tiến | mạch 5, 6 | Đạt | |
| 10 "Câu hỏi:" mỗi mạch nội dung | `L03-1-09`, `L03-2-10`, `L03-3-09`, `L03-4-08`, `L03-5-06`, `L03-6-10` | Đạt | Hai câu hỏi bước then chốt (`L03-2-08`, `L03-3-06`) bị lộ đáp án (G9). |
| "Bài tập: …" cuối mạch thuật toán | `L03-4-09`, `L03-6-11` | Đạt | |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | `L03-7-05`, `L03-7-06` | **Lệch** | Đang nằm ở mạch 7 (Tổng kết), không phải cuối mạch 6 (D1). |
| Chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ | `L03-1-02` | Đạt, thiếu | Không định nghĩa lại (đạt). Nhưng $q_\pi$, $r(s,a)$, $p(s'\mid s,a)$, tính dừng chưa được nhắc dù được dùng ở `L03-2-03`, `L03-2-04`, `L03-2-08` (G5). |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-1-02`, mọi khối "Giả thiết chung" | Gần đạt | `L03-3-07` "Lưu ý:" phát biểu trường hợp $\gamma=1$ có kết thúc chắc chắn mà không dẫn nguồn (G6). |
| Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn | `L03-6-04` | Đạt ở `L03-6-04` | `L03-6-02` và `L03-6-06` ngầm dùng sự tồn tại mà không ghi (G6). |

---

## Điểm trừ "Mạch dẫn dắt" (lệch trình tự)

**D1. Bài tổng hợp đặt ở mạch Tổng kết** (`L03-7-05`, `L03-7-06`; tiêu chí Mạch dẫn dắt).
- Luật yêu cầu bài tổng hợp ở cuối mạch nội dung cuối. Danh sách quyết định chốt của điều phối viên không có ngoại lệ cho điểm này.
- Sửa: dời nguyên hai trang ra sau `L03-6-11`, chuyển câu nối ra của `L03-6-11` xuống cuối trang lời giải, đổi liên kết "Trùng trang chiếu" của 03.14. Mạch 6 lên 14 trang, mạch 7 còn 8 trang; tổng số trang không đổi.

**D2. Mạch 6: ví dụ có số đến sau phát biểu** (`L03-6-07`, `L03-6-08` đứng sau `L03-6-02` … `L03-6-06`).
- Sửa: chỉ đổi thứ tự, theo trình tự `L03-6-01` → `L03-6-02` → **`L03-6-07`** → `L03-6-03` → `L03-6-04` → `L03-6-05` → `L03-6-06` → `L03-6-08` → `L03-6-09` ….
- Diễn biến cho sinh viên: thấy cực đại của bảng bốn ô khớp đúng $(3{,}5;2{,}5)$; tiếp theo, đọc hành động đạt cực đại (nhanh ở Mát, chậm ở Nóng), chính là $\pi_1$, nên định nghĩa "chính sách tham lam" đến tự nhiên; sau đó định lý giải thích vì sao phép kiểm này đủ.

**D3. "Vấn đề trung tâm" chen giữa ví dụ và ứng dụng** (`L03-1-07`).
- Trình tự NT-RL-14 là bài toán → ví dụ → ứng dụng.
- Sửa: dời `L03-1-07` ra sau `L03-1-08`. Trang vẫn đứng sau ví dụ mở bài, như TB20 mà storyboard viện dẫn.

**D4. Ứng dụng thiếu nguồn trên mặt trang** (`L03-1-08`).
- Yêu cầu là ứng dụng thực tế *có nguồn*. Trang `L03-1-06` đã có dòng `nguồn:`, nên cùng cách làm áp được ở đây.
- Sửa trong trần 40:
  - thêm dòng nguồn "Szepesvári (2010); Tesauro, theo Bertsekas (2020)." (khoảng 12 âm tiết);
  - rút câu nối thành "Hai hệ thống thật:";
  - đổi hàng "Hành động" thành hàng "Chính sách cố định" ("quy tắc đặt hàng" · "chọn nước theo mạng giá trị"), để thấy cái gì đang được đánh giá;
  - rút hàng "Nhìn trước" còn "lãi nay, giá trị ngày mai" · "giá trị thế cờ kế".
- Nếu `CLAUDE.md` của học phần thật sự cấm dòng nguồn trên trang ứng dụng, chuyển điểm này sang "Câu hỏi cho tác giả".

**D5. Mạch 3 thiếu trực giác trước định lý nghiệm duy nhất; phần (c) thiếu ý tưởng chứng minh** (`L03-3-05`, `L03-3-06`; cũng ảnh hưởng tiêu chí Cân bằng).
- Sửa: tách `L03-3-05` thành hai trang (deck lên 70 ≤ 72).
  - Trang 1 "Định lý" giữ (a), (b).
  - Trang 2 "Trực quan: chuỗi Neumann trên $\pi_1$" có hình H2 và chú giải "$P_\pi^k$: xác suất chuyển $k$ bước".
  - Ở `L03-3-06`, thêm dòng hiển thị thứ hai cho (c): $(I-\gamma P_\pi)\sum_{k<K}\gamma^kP_\pi^k=I-\gamma^KP_\pi^K\to I$ (trần 50, đang khoảng 40).

**D6. Ý tưởng thuật toán bị tách khỏi listing** (`L03-3-08` → `L03-3-09` → `L03-4-00` → `L03-4-01`).
- Sửa: dời `L03-3-08` vào đầu mạch 4, ngay sau `L03-4-00`. Mạch 3 kết ở `L03-3-07` → `L03-3-09`, và câu hỏi vẫn đứng sau ý chính cuối. Mạch 4 đi trọn vòng rút gọn: ý tưởng → listing → chạy tay → cài đặt → hội tụ → câu hỏi → bài tập.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

**G1. Cho chọn đều làm sợi chỉ của thuật toán** (`L03-4-03` … `L03-4-06`). Đây là đề xuất lớn nhất. Chọn đều cùng ví dụ chung, cùng $\gamma=\tfrac12$, nên không phải ví dụ thứ hai. Mọi số đều nhỏ:

- `L03-4-03` (`LẬP-HỆ` trên chọn đều), bảng có cột trọng số $w=\pi\cdot p$:

  | Trạng thái | Phản hồi và trọng số | Kết quả |
  |---|---|---|
  | Mát | (chậm; M, 1): $\tfrac12$; (nhanh; M, 2): $\tfrac14$; (nhanh; N, 2): $\tfrac14$ | $r=1{,}5$, hàng $(\tfrac34,\tfrac14)$, tổng 1 |
  | Nóng | (chậm; M, 1): $\tfrac14$; (chậm; N, 1): $\tfrac14$; (nhanh; Q, −10): $\tfrac12$ | $r=-4{,}5$, hàng $(\tfrac14,\tfrac14)$, tổng $\tfrac12$ |

  Dòng hiện dần: "Tổng hàng Nóng là $\tfrac12$: phần thiếu là xác suất kết thúc." Dòng này trả lời luôn vì sao tổng hàng lớn hơn 1 là lỗi.
- `L03-4-04`: $A=\begin{pmatrix}5/8&-1/8\\-1/8&7/8\end{pmatrix}$. Nhân 8 được $5v_M-v_N=12$ và $-v_M+7v_N=-36$; suy ra $34v_M=48$, tức $v=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}41;-4{,}94)$. Phần dư hàng Mát bằng $\tfrac{48-51+3}{34}=0$. Dòng diễn giải: "Ô ? của bảng đầu bài."
- `L03-4-05` (`TÍNH-Q`): $q(\mathrm M,\cdot)=(\tfrac{29}{17};\tfrac{19}{17})$, $q(\mathrm N,\cdot)=(\tfrac{2}{17};-10)$. Trung bình mỗi hàng bằng đúng $v$; đây là câu hỏi `L03-2-10` với $a$, $b$ là số thật. Hai ô "chậm" đều lớn hơn $v$, nên liên kết sang mạch 5 vẫn giữ.
- `L03-4-06`: thay dòng chọn đều bằng một dòng kết quả "Luôn nhanh: cùng thuật toán cho $(-\tfrac23;-10)$, khớp Bài 02."

**G2. Làm rõ vai trò của phương trình tối ưu** (`L03-6-02`, `L03-6-06`).
- Ở `L03-6-02`: viết công thức với ẩn $v$, kèm dòng "**Trực quan.** Nếu từ bước sau tác tử hành động tối ưu, $v_*$ thỏa phương trình này."
- Ở `L03-6-06`: thêm vào giả thiết "$v_*$ thỏa phương trình tối ưu (Szepesvári, 2010)".
- Như vậy ranh giới "tồn tại chỉ dẫn nguồn" giữ đúng ở cả ba trang.

**G3. Nối chứng nhận với thuật toán** (`L03-6-07`).
- Câu nối: "`TÍNH-Q` trên $(3{,}5;2{,}5)$, rồi so cực đại với $v$."
- Mạch 6 khi đó cho sinh viên một quy trình cụ thể: chạy `ĐÁNH-GIÁ-GIẢI-HỆ`, lấy cực đại từng hàng của $q$, so với $v$. Hàng "Chứng nhận" ở `L03-7-04` cũng có nghĩa thao tác.

**G4. Đổi câu hỏi `L03-1-09` sang chọn đều, kèm hình H1.** "**Câu hỏi:** Vì sao hai cách của Bài 02 không dùng được cho chọn đều?" Giữ ba phương án. Để vừa trần 30 của trang có hình, rút lời giải còn "(B)."

**G5. Bổ sung phần nhắc lại** (`L03-1-02`).
- Thêm $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ vào dòng hiển thị thứ nhất.
- Đổi dòng giả thiết thành "chính sách trên trạng thái, không đổi theo bước".
- Thêm vào câu nối `L03-2-04`: "**Nhắc lại:** $r(s,a)$, $p(s'\mid s,a)$ suy từ $p$." Trang có 4 ký hiệu nội dòng.

**G6. Ranh giới giả thiết** (`L03-3-07`).
- Sửa "Lưu ý:" thành "với $\gamma=1$, luôn nhanh vẫn cho hệ khả nghịch, $v=(-6;-10)$, vì lượt chắc chắn kết thúc (Sutton và Barto, §4.1)."
- Câu cũ "định lý còn đúng" vượt giả thiết chung mà không có nguồn.

**G7. Phản ví dụ ở mạch 5 trên cùng $\gamma=\tfrac12$** (`L03-5-02`; tùy chọn, không phải điểm trừ). Sau G1, chọn đều $(1{,}41;-4{,}94)$ và $\pi_2$ $(2;-10)$ là một cặp không so sánh được ở chính $\gamma=\tfrac12$. Vẽ lại `gamma0-values.svg` thành hai nhóm cột (Mát, Nóng) cho hai chính sách này. Ở `L03-5-04`, dòng thay số thành "$v_*\ge(3{,}5;2{,}5)$; dấu bằng cần một phép chứng nhận." Dòng này mở thẳng mạch 6.

**G8. Đường tính cho các số nhảy cóc.**
- `L03-3-01`: câu nối "Dưới $\pi_1$, hệ số $\tfrac14=\gamma\cdot\tfrac12$."
- `L03-2-07`: viết $1+\tfrac12\cdot\tfrac12(3{,}5+2{,}5)$.
- `L03-4-04`: viết $2+\tfrac14\cdot(-10)$, thêm dòng "$(Pv)_{\mathrm M}=-\tfrac13-5$".
- `L03-3-05`: $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$.
- `L03-6-05` dòng (2): thêm vào chú giải "$(r_{\pi'}+\gamma P_{\pi'}v)(s)$ là trung bình theo $\pi'$ của biểu thức trong cực đại".

**G9. Câu hỏi bước then chốt đang bị lộ đáp án.**
- `L03-3-06`: câu nối "bước hai dùng $\gamma<1$" đọc ra đáp án. Rút còn "Ba bước."
- `L03-2-08`: chú giải "(4) tính Markov, tính dừng" có sẵn đáp án. Cho nhãn (4) hiện dần sau "Lời giải:" (fragment chỉ thêm, không ẩn).
- `L03-6-05`: "Lời giải: không" nên có lý do: "cần mọi phần tử của $P^k$ không âm."

**G10. Lời giải bài tổng hợp** (`L03-7-06`).
- Thay dòng "Kiểm phương trình tối ưu tại gốc cho từng $\gamma$" bằng phép kiểm thật: "Tại gốc: $\max\{1+\gamma^2v,\ 2\gamma+\gamma^2v\}$; trái đạt cực đại khi $1\ge2\gamma$."
- Xếp các hàng của bảng theo $\gamma$ tăng dần (0; 0,5; 0,9) cho khớp đề và cho thấy điểm đổi chính sách.

**G11. Chữ trên trang thuật toán.**
- `L03-4-01`: câu nối "Lập hệ, giải hệ, kiểm phần dư: mỗi việc một hàm con." Viết Đầu vào bằng chữ (đang có 6 ký hiệu nội dòng, quá 4).
- `L03-3-08` (sau D6): bỏ "không lặp" hoặc thay bằng "sau hữu hạn phép tính".

### Hình đề xuất (mô tả bằng lời)

- **H1. Ba đồ thị chuyển cảm sinh** (`L03-1-09`). Ba ô nhỏ cạnh nhau, mỗi ô vẽ M, N, Q:
  - $\pi_1$: từ M và từ N đều có mũi tên ½ tới M và ½ tới N. Nhãn: "phân phối kế như nhau".
  - Luôn nhanh: từ M ½ tới M, ½ tới N; từ N mũi tên 1 tới Q. Nhãn: "đếm bước ở Mát".
  - Chọn đều: từ M ¾ tới M, ¼ tới N; từ N ¼ tới M, ¼ tới N, ½ tới Q. Nhãn: "?".
  - Cùng màu cạnh với `racing-mdp.svg`; mỗi nhãn ≤ 5 âm tiết.
- **H2. Chuỗi Neumann xếp chồng** (trang tách từ `L03-3-05`). Hai cột chồng, Mát và Nóng; mỗi lớp là một bước $k$:
  - $k=0$: $(2;1)$;
  - $k=1$: $(0{,}75;0{,}75)$;
  - $k=2$: $(0{,}375;0{,}375)$; …
  - đỉnh cột chạm $3{,}5$ và $2{,}5$. Nhãn lớp: "bước $k$, đã chiết khấu".
- **H3. Luồng dữ liệu của thuật toán** (trang ý tưởng sau D6, dạng dải ngang). Các hộp nối nhau: $p,\pi$ → `LẬP-HỆ` → $(P,r)$ → `GIẢI-TUYẾN-TÍNH` → $v$ → `KIỂM-PHẦN-DƯ`; nhánh $v$ → `TÍNH-Q` → $q$. Dưới mỗi hộp ghi kết quả nó dựa vào: "định nghĩa $P_\pi$", "nghiệm duy nhất", "dạng ma trận", "$q$ theo $v$". Mỗi bước listing khi đó gắn với một tính chất trên hình.
- **H4. Trung bình và cực đại trên số** (vẽ lại `backup-mean-max.svg`, `L03-6-02`). Cùng cây từ Mát tại $v=(3{,}5;2{,}5)$, hai lá hành động có giá trị 2,75 (chậm) và 3,5 (nhanh). Bên trái, chọn đều cho trung bình 3,125; bên phải, cung "max" cho 3,5.
- **H5. Sơ đồ neo có số mạch** (`chapter-structure.svg`, `L03-1-04`, `L03-7-01`). Ghi dưới bốn khối lần lượt "mạch 1", "mạch 2", "mạch 3–4", "mạch 5–6", để bảy dòng của trang Nội dung khớp với bốn khối.

### Mật độ và luật trang (nit)

- **Quá 4 ký hiệu nội dòng:** `L03-2-03` (5), `L03-2-10` (6), `L03-3-09` (5), `L03-4-01` (6), `L03-5-06` (5), `L03-6-03` (5), `L03-6-11` (8). Sửa bằng cách viết phương án hoặc mục bằng chữ, ví dụ ở `L03-6-11`: "Viết giá trị tối ưu theo giá trị hành động tối ưu".
- **Hơn 1 phần tử mới:**
  - `L03-4-02`: khử Gauss và phần dư. Sửa: chuyển "phần dư" lên câu nối `L03-4-01`.
  - `L03-2-09`: phương trình cho $q_\pi$ và tên "sơ đồ cập nhật". Có thể chấp nhận vì hình thay chữ.

---

## Câu hỏi cho tác giả

1. **Câu hỏi trung tâm chỉ hỏi về giá trị của một chính sách**, trong khi mạch 5–6 và trang trả lời `L03-7-02` đi tới chính sách tốt nhất. Có muốn sửa câu ở ghi chú thành "…xác định giá trị của một chính sách, và của chính sách tốt nhất?" không? Đây là thay đổi nội dung nguồn nên không tính điểm.
2. **Dòng nguồn trên trang ứng dụng** (D4): `CLAUDE.md` của học phần có cấm nguồn ở chân trang không? Nếu có, D4 không tính và cần một ngoại lệ cho bước "ứng dụng có nguồn" của NT-RL-14.
3. **Trang "Hội tụ: …" `L03-4-07`** ước khoảng 42 âm tiết, trong trần 50 của luật, nhưng `deck_lint.py` sẽ báo `SYLL40`. Nên sửa lint hay rút trang? Không tính điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: thấy vì sao cần từ ô "?" ở `L03-1-05`, nhưng ô đó chỉ được lấp bằng một con số không có đường tính (`L03-4-06`) và trang ứng dụng `L03-1-08` không cho thấy chính sách nào được đánh giá. |
| Hiểu trực quan thuật toán | 8 | 8: kể được ý tưởng, các bước và lý do của `ĐÁNH-GIÁ-GIẢI-HỆ`, nhưng chạy tay `L03-4-03` không chạy dòng nhân trọng số theo chính sách, và vai trò của phương trình tối ưu ở `L03-6-02` phải đoán. |
| Mạch dẫn dắt | 7,5 | giữa mốc 7 và 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng có nhiều chỗ lệch trình tự (bài tổng hợp ở mạch 7, ví dụ sau phát biểu ở mạch 6, ý tưởng tách khỏi listing, vấn đề trung tâm chen giữa ví dụ và ứng dụng, ứng dụng không nguồn). |
| Trực quan hóa | 8 | 8: hình mang ý chính ở mạch 1, 2, 3, 5, 6, nhưng chuỗi Neumann, luồng dữ liệu của thuật toán và phép so trung bình–cực đại trên số vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | 8: mọi công thức chính có nhãn và dòng thay số, còn $r(s,a)$, $p(s'\mid s,a)$ (`L03-2-04`) và $P_\pi^k$ cùng số $1{,}5$ (`L03-3-05`) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: phương trình Bellman và định lý chứng nhận có đủ trực giác và ý tưởng chứng minh; định lý nghiệm duy nhất thiếu trực giác trước khi phát biểu và phần (c) thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | 8: `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`, `TÍNH-Q` gắn được với `L03-3-02`, `L03-3-05`, `L03-3-04`, `L03-2-04`; riêng phép kiểm tổng hàng (và cách chia tỉ lệ dung sai) không gắn với tính chất nào trên mặt trang. |
