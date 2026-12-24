# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 63 trang (L04-1-09, L04-6-01, L04-1-03, L04-2-03, L04-2-04, L04-2-05, L04-5-03, L04-2-02, L04-2-06, L04-2-09, L04-3-01, L04-3-03, L04-4-04, L04-4-05, L04-4-06, L04-4-14, L04-4-07, L04-4-09, L04-5-02, L04-5-04, L04-5-05, L04-5-13, L04-5-14, L04-2-10, L04-3-04, L04-3-05, L04-4-10, L04-4-13, L04-5-06, L04-5-07, L04-5-10, L04-6-04, L04-1-02, L04-1-04, L04-6-03, L04-1-05, L04-4-01, L04-1-06, L04-4-02, L04-1-07, L04-4-03, L04-2-01, L04-2-07, L04-2-08, L04-4-08, L04-2-11, L04-2-12, L04-3-06, L04-3-07, L04-4-15, L04-5-11, L04-5-01, L04-5-08, L04-5-09, L04-1-01, L04-4-11, L04-1-08, L04-3-02, L04-2-00, L04-3-00, L04-4-00, L04-5-00, L04-6-00).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 04, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với hai bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 03 để lại: giải hệ tốn $n^3$; phương trình tối ưu phi tuyến, chỉ kiểm được một ứng viên cho sẵn;
- hai bài toán: đánh giá chính sách khi biết mô hình, tìm chính sách tối ưu khi biết mô hình;
- ví dụ chung là xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi gồm hai thuật toán chính, mỗi thuật toán đi vòng đủ các bước 4–8: tính chất → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → hội tụ và chi phí.
- Thuật toán thứ nhất là đánh giá chính sách lặp, cho bài toán 1.
- Thuật toán thứ hai là lặp chính sách, cho bài toán 2.

Các cải tiến đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → kết quả. Các cải tiến gồm:
- cập nhật tại chỗ và thứ tự quét;
- lặp giá trị;
- lặp chính sách tổng quát;
- quy hoạch động bất đồng bộ.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02–03:
- Bài 04 chỉ nhắc lại các khái niệm đã có: MDP, $v_\pi$, $q_\pi$, phương trình Bellman, thứ tự chính sách, phương trình tối ưu. Không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn, biết hàm động lực.
- Sự tồn tại của $v_*$ được chứng minh qua lặp chính sách, và không bước nào được giả thiết trước $v_*$ tồn tại.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Đã đọc xong `storyboard-chung.md`, `storyboard-cac-mach.md` và các mục 1–5 của `ghi-chu.md`. Báo cáo dưới đây dựa trên mục "Mặt trang" và hình dự kiến; ghi chú diễn giả không được dùng.

---

# Nhận xét storyboard Bài 04: Giải MDP bằng quy hoạch động

## A. Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến.*

### A1. Ý đồ của bài

Bài 03 cho hai phương trình. Phương trình Bellman cho $v_\pi$ có đúng một nghiệm. Phương trình tối ưu dùng để chứng nhận một chính sách là tối ưu (`L04-1-02`). Khi biết hàm động lực, còn hai việc phải làm: tính $v_\pi$ của một chính sách cho trước, và tìm $\pi_*$ (`L04-1-05`). Trên xe đua có bốn chính sách tất định, giải bốn hệ là xong. CartPole rời rạc hóa có 324 ô, nên liệt kê cần $2^{324}$ hệ, mỗi hệ khoảng $2{,}3\cdot10^7$ phép tính (`L04-1-08`). Vì vậy cần một phép lặp. Bài đi từ đánh giá lặp, sang cập nhật tại chỗ, sang lặp chính sách, rồi tới lặp giá trị và các biến thể (`L04-1-04`).

Những chỗ không rút ra được từ trang chiếu:
- **Phương trình tối ưu phi tuyến (có $\max$), nên không giải như hệ tuyến tính được.** Không trang nào nói điều này. `L04-1-02` chỉ ghi "phải: chứng nhận tối ưu".
- **Bài 03 chỉ kiểm được một ứng viên cho sẵn, không cho cách tìm, và chưa chứng minh phương trình tối ưu có nghiệm** (`L04-1-02`, `L04-4-01`). Vì thiếu ý này, kết quả "(c) phương trình tối ưu có nghiệm" ở `L04-4-11` hiện ra như một món thêm, không phải câu trả lời cho một lỗ hổng đã nêu.
- **Vì sao bài toán 1 cần phép lặp.** Con số duy nhất ở mạch 1 ($2^{324}$ hệ) là giới hạn của bài toán 2. Còn $2{,}3\cdot10^7$ phép tính cho một hệ thì không lớn. Sinh viên không thấy giải hệ hỏng ở đâu đối với bài toán 1 (`L04-1-05`, `L04-1-08`). Lý do thật nằm ở luận điểm bìa: cùng phép thế vào vế phải vẫn dùng được khi phương trình có $\max$. Lý do đó không được nối với giới hạn "phi tuyến", vì giới hạn này không có trên trang nào.

### A2. Từng thuật toán

**ĐÁNH-GIÁ-LẶP** (`L04-2-01`–`L04-2-10`)
- Ý tưởng: thế bảng đang có vào vế phải của phương trình Bellman để được bảng mới, rồi lặp lại.
- Các bước: bắt đầu từ bảng 0. Mỗi lượt tính bảng mới từ bảng cũ, bảng cũ giữ cố định suốt lượt. Đo mức thay đổi lớn nhất. Nhỏ hơn ngưỡng thì dừng, hết ngân sách thì dừng kèm nhãn "chưa đạt". Còn lại thì nhận bảng mới.
- Vì sao giải được bài toán: hiệu hai bảng mất phần thưởng, chỉ còn $\gamma$ nhân trung bình chênh lệch cũ, nên sai số giảm $\gamma$ lần mỗi lượt (`L04-2-03`, `L04-2-04`, hình ở `L04-2-05`). Mức thay đổi đo được chặn sai số, nên ngưỡng $\eta=(1-\gamma)\varepsilon$ bảo đảm sai số không quá $\varepsilon$ (`L04-2-06`).
- Khác Bài 03: không giải hệ; mỗi lượt tốn $O(n^2m)$ thay cho $\tfrac23n^3$, nhưng cần nhiều lượt.
- Chỗ phải đoán:
  - Vì sao tính co kéo theo hội tụ: `L04-2-05` có hình nhưng không có dòng lý do.
  - Vì sao phần dư chặn được sai số: `L04-2-06` chỉ có "Bảng gần đứng yên thì gần $v_\pi$", không có dòng chứng minh.
  - Vết chạy `L04-2-08` nhảy từ $k=3$ sang $k=9$ mà không có hàng "⋮".

**ĐÁNH-GIÁ-TẠI-CHỖ** (`L04-3-01`–`L04-3-05`)
- Ý tưởng: dùng ngay giá trị vừa tính trong cùng lượt.
- Các bước: một bảng; quét các trạng thái theo thứ tự cố định; ghi đè từng ô; giữ mức thay đổi lớn nhất của lượt để kiểm dừng như cũ.
- Khác đánh giá lặp: một mảng thay cho hai; tốc độ phụ thuộc thứ tự quét (dãy năm ô: 1 lượt so với 4 lượt).
- Chỗ không rút ra được từ trang chiếu (`L04-3-04`): **vì sao lượt tại chỗ vẫn co với cùng hệ số $\gamma$**. Câu "Mỗi phép gán áp $T_\pi$ cho một thành phần" không cho thấy sai số lớn nhất giảm. Sinh viên cũng không biết $G_\pi$ là ghép của $n$ phép gán.

**LẶP-CHÍNH-SÁCH** (`L04-4-01`–`L04-4-13`)
- Ý tưởng: đánh giá chính sách đang có, rồi ở mỗi trạng thái chọn hành động có giá trị nhìn trước lớn nhất, lặp tới khi chính sách không đổi.
- Các bước: đánh giá (giải hệ); tính $Q_V$ cho mọi cặp; giữ hành động cũ khi hòa, ngược lại lấy hành động đạt cực đại; chính sách không đổi thì trả về với nhãn "ổn định".
- Vì sao đúng: định lý cải thiện cho giá trị không giảm. Có hữu hạn chính sách nên thuật toán dừng. Chính sách ổn định thỏa phương trình tối ưu, nên là tối ưu.
- Khác liệt kê: chỉ đi qua một dãy chính sách có giá trị tăng (luôn nhanh → luôn chậm → $\pi_1$).
- Chỗ không rút ra được từ trang chiếu:
  - `L04-4-04`/`L04-4-05`: **vì sao chính sách tham lam thỏa giả thiết của định lý.** Lý do là cực đại không nhỏ hơn trung bình theo $\pi$, mà trung bình đó bằng $v_\pi$. Dòng này thiếu, trong khi đây chính là cầu nối từ định lý sang hàm CẢI-THIỆN-THAM-LAM.
  - `L04-4-10`: **vì sao thuật toán dừng.** Trang ghi "giá trị không giảm", nhưng không giảm thì chưa loại được vòng lặp. Cần câu "mỗi lần đổi, giá trị tăng chặt ở một trạng thái, nên không chính sách nào lặp lại". Vai trò của quy tắc phá hòa chỉ hiện ở dòng "Lưu ý", không có lý do.
  - `L04-4-07`: **vì sao ĐÁNH-GIÁ lại là giải hệ**, trong khi câu hỏi trung tâm và mạch 2 vừa tìm cách tránh giải hệ. Lý do (cần đánh giá chính xác thì nhãn "ổn định" mới là chứng nhận) chỉ suy ra ngược được từ dòng 2 của `L04-4-09`.

**LẶP-GIÁ-TRỊ** (`L04-5-01`–`L04-5-07`)
- Ý tưởng: cải thiện ngay trong từng lượt quét, lấy cực đại theo hành động thay cho kỳ vọng theo $\pi$.
- Các bước: nhìn trước mọi cặp; lấy cực đại làm bảng mới và ghi hành động đạt cực đại; đo phần dư; kiểm ngưỡng.
- Vì sao đúng: hai cực đại cách nhau không quá hiệu lớn nhất, nên $T_*$ co (`L04-5-03`); chặn phần dư như mạch 2.
- Khác lặp chính sách: không có vòng đánh giá bên trong; bảo đảm thuộc về bảng, không thuộc chính sách trích ra.
- Chỗ không rút ra được từ trang chiếu:
  - `L04-5-01`: con số mở vòng "9 lượt để đánh giá luôn chậm" mâu thuẫn với listing `L04-4-07`, nơi ĐÁNH-GIÁ là giải hệ và không có lượt nào. Mặt trang không nói 9 lượt là khi đánh giá bằng lượt quét, bắt đầu từ bảng của vòng trước.
  - Trang không nói một lượt $T_*$ bằng "chọn tham lam theo $V$ rồi quét một lượt $T_{\pi_V}$". Đó là lý do lặp giá trị là "cải thiện ngay".

**Lặp chính sách tổng quát** (`L04-5-08`)
- Ý tưởng: xen kẽ đánh giá và cải thiện, mỗi lần chỉ làm một phần.
- Chỗ không rút ra được từ trang chiếu: các bước, chỗ khác so với lặp giá trị, kết quả. Hình có nhãn "$\ell$ lượt" nhưng $\ell$ chưa định nghĩa. Lặp chính sách cải biên (modified policy iteration) được hứa ở `L04-5-08` (mục 1.8 của storyboard chung) nhưng không có chữ trên trang. Sinh viên chỉ kể lại được một cái tên.

**Quy hoạch động bất đồng bộ** (`L04-5-09`, `L04-5-10`)
- Ý tưởng: mỗi bước chỉ cập nhật một trạng thái do lịch chọn.
- Các bước: chọn $\sigma_t$; áp toán tử tại ô đó; giữ nguyên các ô khác.
- Chỗ không rút ra được từ trang chiếu:
  - **Nó giải được giới hạn đã nêu ra sao** (`L04-5-09`). Giới hạn là "736 lượt × 324 ô". Lịch bất đồng bộ không làm giảm tổng số phép cập nhật, nên sinh viên không thấy được lợi ích. Lợi ích thật (được chọn thứ tự, ưu tiên ô có phần dư lớn, như Nhận xét 04.28 của ghi chú) không có trên trang.
  - **Vì sao "vô hạn lần" là đủ** (`L04-5-10`): chỉ có phản ví dụ, không có lý do.
  - Ký hiệu $T$ dùng ở `L04-5-09` trước khi `L04-5-10` nói $T$ là $T_*$ hay $T_\pi$.
  - Mặt trang không nói cập nhật tại chỗ của mạch 3 là một lịch quét vòng, nên mất một liên kết sẵn có.

### A3. Từng công thức chính

| Công thức (trang) | Kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| $T_\pi V$ (`L04-2-01`, thay số ở `L04-2-02`) | (1) xác suất chọn $a$; (2) thưởng bước đầu; (3) giá trị ô kế, chiết khấu một lần. Kết quả: một bảng mới. Thay số $2+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot1)$ khớp (2), (3). | Số hạng (1) với $\pi_1$ tất định bằng 1, nên "chỉ còn nhánh nhanh ở Mát". Sinh viên phải tự suy từ cây ở hình. |
| $\lVert V_k-v_\pi\rVert\le\gamma^k\lVert V_0-v_\pi\rVert$ (`L04-2-05`) | Đường $\gamma^k\cdot\tfrac72$ nằm trên các cột sai số. | Lý do (áp tính co $k$ lần) không có. |
| $\lVert V-v_\pi\rVert\le\Delta_\pi(V)/(1-\gamma)$ (`L04-2-06`) | (1) đo được từ bảng; thay số $2/(1/2)=4\ge\tfrac72$. | Chú giải "(2) nhỏ khi $\gamma$ gần 1" không nói kết quả là chặn bị phóng lên $1/(1-\gamma)$ lần. Câu hỏi `L04-2-11` chữa được phần nào. |
| $G_\pi$ và chặn của nó (`L04-3-04`) | Cùng hệ số, cùng điểm bất động; 7 lượt so với 9. | $G_\pi$ là gì (ghép $n$ phép gán theo thứ tự quét) không có. |
| $Q_V(s,a)$ (`L04-4-04`) | (1) thưởng của $a$; (2) giá trị phần còn lại theo bảng. Bảng bốn số. | $Q_V(\mathrm N,\mathrm{ch})=-\tfrac53$ không có đường tính ở trang nào (cần $\tfrac12(-\tfrac23)+\tfrac12(-10)$). Trang không nói $Q_{v_\pi}=q_\pi$ của Bài 03. |
| Định lý cải thiện (`L04-4-05`) | Thay số $(\tfrac83;12)\ge(\tfrac43;\tfrac{25}3)$. | Vế trái $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)$ đo gì: theo $\pi'$ một bước rồi theo $\pi$. Trang không nói, cũng không nói $(\tfrac43;\tfrac{25}3)$ là $d$ còn $(\tfrac83;12)$ là hiệu thật. |
| $(T_*V)(s)=\max_aQ_V(s,a)$ (`L04-5-02`) | (1) chọn hành động tốt nhất; (2) nhìn trước theo bảng. Thay số $(\tfrac23;-\tfrac53)$. | Không có. |
| $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$ (`L04-5-09`) | Thay số $\max\{1,2\}=2$. | $\sigma_t$ là "ô lịch chọn ở bước $t$"; $T$ là toán tử nào. |

---

## B. Nhận xét kế hoạch chung (`storyboard-chung.md`)

**Thứ tự các mạch.** Sáu mạch (mở đầu → đánh giá lặp → tại chỗ → lặp chính sách → lặp giá trị và các biến thể → tổng kết) khớp đúng khung "mỗi bài toán một mạch chính, một mạch cải tiến", và nằm trong trần 8 mạch, 69 trên 72 trang. Đây là thứ tự đúng.

**Câu hỏi và đầu ra từng mạch** (bảng mạch, mục 2):
- Đầu ra của mạch 2, 3, 4 rõ và có giả thiết.
- Đầu ra của mạch 4 có "sự tồn tại nghiệm của phương trình tối ưu". Đầu vào của mạch 1 lại không ghi "Bài 03 chưa chứng minh có nghiệm", nên đầu ra này không trả lời một câu hỏi nào đã đặt. Nên thêm vào cột "Đầu vào" của mạch 1: "Bài 03: chứng nhận, không tìm; tồn tại nghiệm chưa chứng minh".
- Mạch 5 gánh ba cải tiến và bài tổng hợp (15 trang, 28 phút). Cột "Đầu ra" chỉ nêu lặp giá trị và điều kiện lịch. Lặp chính sách tổng quát không có đầu ra nào.

**Liên kết giữa các mạch:**
- **1 → 2 lệch logic.** Liên kết hiện tại là "$2^{324}$ hệ", một con số về liệt kê (bài toán 2), nhưng lại dùng để mở bài toán 1. Nên đổi thành: "giải hệ chỉ dùng được cho phương trình tuyến tính, tốn $\tfrac23n^3$; phép thế vào vế phải dùng được cả khi có $\max$".
- **2 → 3** ("Nóng vẫn đọc 0 dù đã có 2"): có số, tốt.
- **3 → 4**: câu "$v_{\pi_1}$ không cho biết có chính sách tốt hơn" không lên trang nào (`L04-4-01` không có).
- **4 → 5 mâu thuẫn với listing.** Con số "9 lượt" giả định ĐÁNH-GIÁ là đánh giá lặp có khởi động từ bảng cũ, trong khi `L04-4-07` dùng giải hệ.
- **5 → 6**: tốt.

**Bảng 1.5 (ánh xạ NT-RL-14)** tự ghi bước 4 của bài toán 1 là "`L04-2-01`, `L04-2-03`–`L04-2-06`" và bước 5 là `L04-2-02`, tức ý tưởng nằm xen giữa các tính chất. Bước 4 của bài toán 2 (`L04-4-05`) đứng sau bước 5 (`L04-4-04`). Hai chỗ lệch này được nêu ở mục C.

**Bảng 1.7 (công thức trung tâm)** không có dòng cho lặp chính sách tổng quát và cho quy hoạch động bất đồng bộ. Hai cải tiến này vì vậy không có số hạng nào được gắn nghĩa.

---

## C. Kiểm trình tự NT-RL-14

| Bước | Bài toán 1 | Đạt? | Bài toán 2 | Đạt? |
|---|---|---|---|---|
| 1 bài toán | `1-05` | có | `1-05`, `4-01` | có, nhưng `4-01` mỏng (xem D3) |
| 2 ví dụ | `1-06` | có | `4-02` | có |
| 3 ứng dụng có nguồn | `1-07` | có nguồn; ba ứng dụng đều là bài toán chọn chính sách, không phải đánh giá | `4-03` | **không có dòng "nguồn:" trên mặt trang**; CartPole là bài thực hành |
| 4 tính chất | `2-01`, `2-03`, `2-04`, `2-06` | **lệch**: `2-02` (ý tưởng) nằm giữa | `4-05`, `4-06` | **lệch**: đứng sau ý tưởng `4-04` |
| 5 ý tưởng + tính tay | `2-02` | có | `4-04` | có |
| 6 listing → chạy tay | `2-07` → `2-08` | có | `4-07` → `4-08` | có |
| 7 cài đặt | `2-09` | có | `4-09` | có |
| 8 hội tụ, chi phí | `2-05` (**đặt trước listing**), `2-10` | lệch | `4-10`–`4-13` | có |
| 9 cải tiến | mạch 3 | đủ vòng rút gọn | mạch 5 | lặp giá trị đủ; **lặp chính sách tổng quát thiếu con số giới hạn, chỗ đổi, kết quả**; bất đồng bộ có con số nhưng kết quả không đáp lại giới hạn |
| 10 câu hỏi, bài tập | `2-11`, `2-12`; `3-06`, `3-07` | có | `4-14`, `4-15`; `5-11`–`5-14` | có; bài tổng hợp có lời giải ở cuối mạch 5 |

---

## D. Ranh giới với Bài 02–03, giả thiết, sự tồn tại của $v_*$

- **Giả thiết.** "MDP hữu hạn, biết $p$, $\gamma<1$" nằm ở `L04-1-02` và được nhắc ở mỗi mệnh đề chính. Phản ví dụ $\gamma=1$ có ở `L04-2-05`. Đạt.
- **Nhắc lại, không định nghĩa lại.** `L04-1-02` nhắc đúng hai phương trình; `L04-2-01` định nghĩa $T_\pi$ (khái niệm mới), không định nghĩa lại $v_\pi$. Đạt, trừ một chỗ:
  - **D1 (`L04-4-04`).** $Q_V$ được định nghĩa mà không nói $Q_{v_\pi}=q_\pi$. Sinh viên sẽ thấy một khái niệm "mới" trùng với $q_\pi$ của Bài 03. Thêm "**Nhắc lại:** $Q_{v_\pi}=q_\pi$" (có thể gộp vào dòng chú giải).
- **Sự tồn tại của $v_*$ không được giả thiết trước.** Chuỗi `4-05` → `4-10` → `4-11` → `4-12` không vòng quanh: dừng hữu hạn, rồi ổn định, rồi chứng nhận của Bài 03, rồi nghiệm tồn tại. Hai chỗ trên mặt trang ngầm dùng điều chưa chứng minh:
  - **D2 (`L04-1-06`).** Câu "Liệt kê bốn hệ: $\pi_1$ tối ưu" suy tính tối ưu từ việc so bốn chính sách *tất định*. Điều đó chỉ đúng khi đã biết có một chính sách tất định tối ưu, tức `L04-4-11`(c). Sửa: "Giải bốn hệ; chứng nhận: $\pi_1$ tối ưu, $v_*=(\tfrac72;\tfrac52)$." Câu sửa dùng phép chứng nhận của Bài 03, như Ví dụ 04.1 của ghi chú, và giữ khoảng 30 âm tiết (ước).
  - **D3 (`L04-4-03`).** Ô "Cần tìm: tốt nhất trong $2^{324}$" có cùng vấn đề. Sửa: "chính sách tối ưu; $2^{324}$ ứng viên tất định".
- **D4 (`L04-5-06`).** Dòng "(a) $v_*$ là điểm bất động duy nhất của $T_*$" không ghi xuất xứ. Thêm "(có nghiệm: định lý chính sách ổn định; duy nhất: tính co)". Khi đó sinh viên thấy $v_*=T_*v_*$ đến từ lặp chính sách, không phải giả thiết. Đo lại trần 50.

---

## E. Điểm trừ theo tiêu chí và cách sửa

### Ý đồ của mạch
1. **`L04-1-02`: thiếu hai giới hạn của Bài 03 mà mở đầu phải nêu.** Thay "Trái: đúng một nghiệm; phải: chứng nhận tối ưu." bằng "Trái: tuyến tính, giải hệ $\tfrac23n^3$. Phải: có $\max$, phi tuyến; chỉ kiểm một ứng viên cho sẵn." Khoảng 37/40 (ước).
2. **`L04-4-01`: không nêu Bài 03 chưa chứng minh nghiệm tồn tại.** Viết: "**Nhắc lại:** nghiệm của phương trình tối ưu cho chính sách tối ưu; Bài 03 chưa cho cách tìm, chưa chứng minh có nghiệm." Khoảng 35/40 (ước).
3. **`L04-1-05`: không thấy vì sao bài toán 1 cần phép lặp.** Hình `two-problems-deck.svg` nên ghi cụ thể dưới hai hộp (mỗi nhãn ≤ 5 âm tiết, không tính vào số đếm; xem mục F).
4. **`L04-5-09`: kết quả không đáp lại giới hạn đã nêu.** Đổi câu nối thành "Lặp giá trị: mỗi lượt cập nhật đủ 324 ô, cả ô đã gần đúng." Thay "Mỗi bước: $O(nm)$" bằng "Lịch có thể ưu tiên ô có phần dư lớn." Chuyển dòng thay số thành công thức hiển thị thứ hai để giữ trần 40 (ước).

### Hiểu trực quan thuật toán
5. **`L04-4-07`: thiếu cầu nối giữa định lý và chính sách tham lam.** Đổi câu nối thành "Tham lam thỏa giả thiết định lý: cực đại không nhỏ hơn trung bình." Rút "Đầu ra" thành "chính sách, giá trị, nhãn dừng" (hai nhãn vẫn có trong listing). Khoảng 39/40 (ước).
6. **`L04-4-10`: lý do dừng sai trọng tâm.** Viết lại mệnh đề: "Đánh giá chính xác, giữ hành động cũ khi hòa: mỗi vòng đổi làm giá trị tăng chặt ở một trạng thái; dừng sau tối đa $\prod_s\lvert\mathcal A(s)\rvert$ vòng." Hình: ghi nhãn "tăng chặt" trên hai mũi tên.
7. **`L04-4-07`/`L04-4-09`: vì sao ĐÁNH-GIÁ là giải hệ.** Thêm chú thích trong listing ("▷ chính xác: nhãn ổn định là chứng nhận"; chữ trong `pre` không tính).
8. **`L04-3-04`: vì sao lượt tại chỗ vẫn co.** Thêm công thức hiển thị thứ hai $\lvert V'(s)-v_\pi(s)\rvert\le\gamma\lVert V-v_\pi\rVert_\infty$ sau "Mỗi phép gán áp $T_\pi$ cho một thành phần", kèm "các ô khác giữ nguyên". Khoảng 50/50 (ước). Ở `L04-3-03`, thêm cột "sai số sau phép gán": $(\tfrac32;\tfrac52)$, $(\tfrac32;1)$, $(\tfrac58;1)$, $(\tfrac58;\tfrac{13}{32})$. Số trong ô bảng không tính.
9. **`L04-5-01`: con số mở vòng mâu thuẫn với listing.** Viết "Đánh giá luôn chậm bằng lượt quét, từ bảng vòng 1: 9 lượt." Còn chỗ: trang có hình, hiện 13/30.

### Mạch dẫn dắt (gồm các chỗ lệch trình tự)
10. **Mạch 2, lệch thứ tự bước 4 → 5 và bước 8.** `L04-2-02` (ý tưởng) chen giữa các tính chất; `L04-2-05` (hội tụ của phép lặp, thuộc bước 8) đứng trước listing. Sửa không thêm trang, theo thứ tự `2-01 → 2-03 → 2-04 → 2-06 → 2-02 → 2-07 → 2-08 → 2-09 → 2-05 → 2-10`:
    - `2-05` có thể đổi tiêu đề thành "Hội tụ: ĐÁNH-GIÁ-LẶP", và `2-10` thành "Chi phí: ĐÁNH-GIÁ-LẶP".
    - Để `2-06` vẫn có số $(2;1)$, thêm nhãn "$T_{\pi_1}0=(2;1)$" lên hình `contraction-pair-deck.svg` ở `2-03`.
    - Câu nối của `2-03` dùng cặp $U=(4;0)$, $V=0$ thay cho "sai số giảm một nửa".
11. **Mạch 4, bước 5 đứng trước bước 4** (`L04-4-04` trước `L04-4-05`). Sửa không thêm trang:
    - Phát biểu `4-05` bằng $q_\pi$ của Bài 03 (khái niệm đã có): giả thiết $\sum_a\pi'(a\mid s)\,q_\pi(s,a)\ge v_\pi(s)$. Dòng "Ý nghĩa:" dùng số của cây ở `4-02`: "ở Mát: hiệu thật $\tfrac83\ge d=\tfrac43$".
    - Rồi `4-06`, rồi `4-04` (ý tưởng: $Q_V$ cho bảng bất kỳ, tham lam, bảng bốn số), rồi `4-07`.
12. **Mạch 5, lặp chính sách tổng quát (`L04-5-08`) chưa đi vòng rút gọn.** Thiếu giới hạn bằng con số, chỗ đổi và kết quả. Sửa:
    - Câu nối: "Lặp chính sách: 3 lần giải hệ; lặp giá trị: 13 lượt."
    - Kết quả ghi trên trục của hình bằng nhãn ≤ 5 âm tiết, lấy từ Đọc thêm của ghi chú: "$\ell=1$: 13 vòng", "$\ell=2$: 7 vòng", "$\ell=3$: 5 vòng", "tổng ≈ 13–15 lượt".
13. **Liên kết 1 → 2 và 3 → 4 thiếu lý do trên mặt trang.** Mục 1 và mục 2 ở trên đã sửa phần mặt trang. Sửa thêm bảng liên kết của `storyboard-chung.md` như ở mục B.
14. **`L04-4-03` (bước 3 của bài toán 2) không có nguồn trên mặt trang.** Thêm dòng "nguồn: notebook thực hành Bài 04, `CartPole-v1`". Ở `L04-1-07`, thêm vào hình một hàng "bài toán" (chọn chính sách / điểm bất động lồng / xấp xỉ), để sinh viên thấy ứng dụng nào ứng với bài toán nào.

### Trực quan hóa
15. **`L04-3-04`, `L04-5-10`: lý do hội tụ viết bằng chữ hoặc không có, chưa có hình** (xem F3, F5).
16. **`L04-5-09`: quá trình cập nhật theo lịch chỉ là một công thức** (xem F4).
17. **`L04-4-05`: định lý cải thiện không có hình.** Sinh viên phải đọc hai vector rồi tự so (xem F2).

### Liên kết ví dụ–toán
18. **`L04-4-04`:** $Q_V(\mathrm N,\mathrm{ch})=-\tfrac53$ không có đường tính. Thêm nhánh Nóng vào hình `lookahead-switch-deck.svg` ở `4-02` (hai cây: Mát, Nóng).
19. **`L04-5-05`:** câu "từ $k=2$ sai số giảm một nửa" không kiểm được vì bảng không có cột sai số. Thêm cột sai số $\tfrac{25}2,\tfrac{25}6,\tfrac74$. Khi đó con số 4,17 ở `5-06` cũng có nguồn.
20. **`L04-2-10`:** "chặn 73 lượt, dừng thật ở 70" với $\gamma=0{,}9$ không nói ngưỡng ($10^{-3}$). Ký hiệu $c$ chưa có nghĩa. Ghi "ngưỡng $10^{-3}$" và viết "tăng như $\tfrac1{1-\gamma}$" bằng chữ.
21. **`L04-4-05`:** không nói $(\tfrac43;\tfrac{25}3)$ là $d$ và $(\tfrac83;12)$ là hiệu thật. Sửa thành "hiệu thật $(\tfrac83;12)\ge d=(\tfrac43;\tfrac{25}3)$".

### Cân bằng trực giác–chứng minh
22. **`L04-2-05`:** thêm "**Ý tưởng chứng minh.** Mỗi lượt áp tính co cho bảng đang có và cho điểm bất động." (không thêm ký hiệu nội dòng; khoảng 36/40, ước).
23. **`L04-2-06`:** thêm dòng lý do "tam giác qua $T_\pi V$, rồi tính co". Đặt tiêu đề "Tính đúng: phần dư chặn sai số" để dùng trần 50. Trang này chứng minh tính đúng của phép kiểm dừng, nên tiêu đề đó đúng nội dung.
24. **`L04-4-10`, `L04-5-10`:** kết quả chính chỉ có hình hoặc phản ví dụ, không có ý tưởng chứng minh (sửa theo mục 6 ở trên và F5).

### Từ lý thuyết đến thuật toán
25. **`L04-4-07`:** dòng "giữ khi hòa" của CẢI-THIỆN-THAM-LAM không gắn với tính chất nào đứng trước hoặc ngay tại listing. Tính chất đó chỉ xuất hiện ở `4-10`, dưới dạng "Lưu ý". Thêm chú thích trong `pre`: "▷ để mỗi lần đổi tăng chặt giá trị".
26. **`L04-4-07`:** dòng CẢI-THIỆN gắn với định lý `4-05` chỉ khi có câu "cực đại ≥ trung bình" (mục 5).

### Ngoài bảy tiêu chí (nên sửa luôn)
- **Văn phong.** `L04-2-04` dùng nhãn "**Lộ trình.**", "**Đơn điệu.**", "**Co.**", không có trong danh sách nhãn được phép. Bỏ in đậm, hoặc viết thành câu thường.
- **Mật độ phần tử mới.** `L04-5-02` ($T_*$ và $\Delta_*$) và `L04-5-09` (bất đồng bộ, lịch cập nhật, $T$ chung) có hơn một phần tử mới. Có thể chuyển $\Delta_*$ sang `L04-5-04` (Đầu ra).
- **Tổng kết.**
  - `L04-6-01`: danh sách bỏ sót câu trả lời của lặp giá trị ($T_*$ co khi $\gamma<1$; "đạt ngưỡng" cho bảng, không cho chính sách).
  - `L04-6-03`: dùng cột "Điều kiện dừng" thay cho "Bảo đảm", và thiếu hàng cho lặp chính sách tổng quát, bất đồng bộ.
  - `L04-4-13`: chưa nói bảo đảm thuộc mô hình 324 ô, không thuộc CartPole liên tục (ghi chú §5).

---

## F. Đề xuất hình

1. **`two-problems-deck.svg` (`L04-1-05`).**
   - Hộp trái "Đánh giá: cho $\pi$, tính $v_\pi$", dưới hộp: "Bài 03: giải hệ" · "$\tfrac23n^3$" · "phương trình tuyến tính".
   - Hộp phải "Điều khiển: tìm $\pi_*$", dưới hộp: "Bài 03: chỉ kiểm" · "có $\max$: phi tuyến" · "$\prod_s\lvert\mathcal A(s)\rvert$ ứng viên".
   - Một mũi tên chung dưới hai hộp: "thế vào vế phải, lặp".
   - Mọi nhãn ≤ 5 âm tiết.
2. **Định lý cải thiện (thêm vào `L04-4-04` hoặc `L04-4-05`, thay bảng $Q$).**
   - Hai cột trạng thái Mát, Nóng; mỗi cột ba vạch ngang: $v_{\pi_{\mathrm{nh}}}$ ($-\tfrac23$; $-10$), $T_{\pi_{\mathrm{ch}}}v_{\pi_{\mathrm{nh}}}$ ($\tfrac23$; $-\tfrac53$), $v_{\pi_{\mathrm{ch}}}$ ($2$; $2$).
   - Ngoặc "$d$" giữa hai vạch dưới; ngoặc "hiệu thật" từ vạch dưới tới vạch trên.
   - Chú thích: "một bước đổi" · "đổi mọi bước".
3. **Lượt tại chỗ co (`L04-3-04`, hoặc cột thêm ở `L04-3-03`).**
   - Ba cặp cột sai số (Mát; Nóng): trước lượt $(\tfrac72;\tfrac52)$, sau gán Mát $(\tfrac32;\tfrac52)$, sau gán Nóng $(\tfrac32;1)$.
   - Vạch đứt ở $\gamma\cdot\tfrac72=\tfrac74$; cột vừa gán tô màu.
   - Ý chính: mỗi phép gán kéo đúng một cột xuống dưới vạch.
4. **Lịch cập nhật (`L04-5-09`).**
   - Lưới hai hàng (Mát, Nóng) × sáu cột bước $t$; ô được chọn tô màu, kèm giá trị mới.
   - Ba dải: "đồng bộ" (cả cột), "tại chỗ" (M, N, M, N…), "ưu tiên phần dư" (lịch không đều).
   - Dải thứ hai nối mạch 3 với mạch 5.
5. **Bất đồng bộ hội tụ (`L04-5-10`).** Thêm ô bên trái cạnh hình hiện có: đường sai số lớn nhất dạng bậc thang theo bước, mỗi bậc là một khối đã cập nhật đủ Mát và Nóng; nhãn "× $\gamma$ mỗi khối". Ô bên phải giữ phản ví dụ $\tfrac83$.
6. **`gpi-loop-deck.svg` (`L04-5-08`).** Trên trục "lượng đánh giá mỗi vòng" ghi số vòng và tổng lượt của ba điểm (xe đua, ngưỡng $10^{-3}$): "1 lượt: 13 vòng", "2 lượt: 7 vòng", "3 lượt: 5 vòng", "giải hệ: 3 vòng". Định nghĩa $\ell$ bằng nhãn "$\ell$ = số lượt".

---

## G. Câu hỏi cho tác giả

*Các điểm dưới đây chỉ sửa được bằng cách trái luật cố định, nên không tính vào điểm.*

1. **Mật độ của mạch 5.** Ba cải tiến (lặp giá trị, lặp chính sách tổng quát, bất đồng bộ) nằm chung một mạch theo luật "mỗi bài toán một mạch cải tiến". Mỗi vòng rút gọn chỉ được 1–2 trang, nên lặp chính sách tổng quát không thể có chạy tay riêng. Tách thành mạch thứ 7 thì trái luật. Đề xuất ở mục E12 là cách tốt nhất trong luật; tác giả có chấp nhận lặp chính sách tổng quát chỉ ở mức "khung + số trên hình" không?
2. **Trình tự bước 4 → 5 ở mạch 2.** Thứ tự hiện tại (thấy sai số giảm một nửa rồi mới giải thích bằng tính co) có sức dẫn dắt hơn thứ tự luật đòi. Mục E10 sửa được trong luật nhưng mất phần quan sát mở đầu. Nếu tác giả muốn giữ thứ tự cũ thì cần một ngoại lệ cho NT-RL-14.

---

## H. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: sinh viên thấy vì sao cần thuật toán cho bài toán 2 ($2^{324}$ hệ), nhưng giới hạn "phi tuyến, chỉ kiểm ứng viên, chưa chứng minh có nghiệm" không có ở `L04-1-02`/`L04-4-01`, và lý do bài toán 1 cần phép lặp không rút ra được từ trang chiếu. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: đánh giá lặp và lặp giá trị kể lại được, nhưng các lý do then chốt của lặp chính sách (tham lam thỏa định lý, tăng chặt nên dừng) và của tại chỗ, bất đồng bộ không có trên mặt trang (`4-07`, `4-10`, `3-04`, `5-10`). |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng nhưng lệch trình tự ở mạch 2 (`2-02`, `2-05`) và mạch 4 (`4-04` trước `4-05`); chỗ chuyển 4 → 5 mâu thuẫn với listing (`5-01`); lặp chính sách tổng quát chưa đi vòng rút gọn (`5-08`). |
| Trực quan hóa | 8 | Mốc 8: hình mang ý chính (co, sai số, đường chính sách, khoảng cách cực đại, lịch bỏ sót), còn lượt tại chỗ, lịch cập nhật và định lý cải thiện viết bằng chữ hoặc công thức. |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức chính có nhãn số hạng và dòng thay số; còn $Q_V(\mathrm N,\mathrm{ch})$, cột sai số ở `5-05`, ngưỡng ở `2-10` không có đường tính, và vế trái định lý cải thiện chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: co của $T_\pi$, $T_*$, cải thiện và ổn định là tối ưu có đủ cả hai, nhưng hội tụ `2-05`, chặn phần dư `2-06`, dừng hữu hạn `4-10` và bất đồng bộ `5-10` thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mọi dòng của ĐÁNH-GIÁ-LẶP và LẶP-GIÁ-TRỊ gắn với tính chất đã nêu; ở LẶP-CHÍNH-SÁCH, dòng "giữ khi hòa" và phép chọn cực đại chưa gắn với tính chất nào đứng trước listing. |
