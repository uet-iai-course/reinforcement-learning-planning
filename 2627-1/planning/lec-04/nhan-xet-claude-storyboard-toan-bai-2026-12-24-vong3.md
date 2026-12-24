# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 66 trang (L04-1-09, L04-6-01, L04-1-03, L04-2-02, L04-2-03, L04-2-09, L04-5-03, L04-2-01, L04-2-04, L04-2-08, L04-3-01, L04-3-03, L04-4-04, L04-4-06, L04-4-14, L04-4-07, L04-4-09, L04-4-11, L04-4-12, L04-5-02, L04-5-04, L04-5-05, L04-5-13, L04-5-14, L04-2-10, L04-3-04, L04-3-05, L04-4-10, L04-4-13, L04-5-06, L04-5-07, L04-5-10, L04-6-04, L04-6-05, L04-1-02, L04-1-04, L04-6-03, L04-1-05, L04-4-01, L04-1-06, L04-4-02, L04-1-07, L04-4-03, L04-4-05, L04-2-05, L04-2-06, L04-2-07, L04-4-08, L04-2-11, L04-2-12, L04-3-06, L04-3-07, L04-4-15, L04-5-11, L04-5-01, L04-5-08, L04-5-09, L04-1-01, L04-1-08, L04-3-02, L04-6-02, L04-2-00, L04-3-00, L04-4-00, L04-5-00, L04-6-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 04, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
Tôi đã đối chiếu xong ghi chú (§1.1, §2.4, §4.4, §5.3–5.4, Đọc thêm). Dưới đây là báo cáo.

# Nhận xét storyboard Bài 04 (vòng 3): Giải MDP bằng quy hoạch động

Báo cáo dựa trên `storyboard-chung.md`, mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`, nhận xét trước, và `ghi-chu.md`. Tôi tính lại các số có trên mặt trang: `1-06`, `2-01`, `2-04`, `2-05`, `2-07`, `3-03`, `3-05`, `4-02`, `4-04`, `4-06`, `4-08`, `4-14`, `5-01`, `5-03`, `5-05`, `5-06`, `5-09`, `5-10`, `5-12`, `5-14`. Không có số nào sai. Có một lỗi ở một bất đẳng thức đếm của `4-12` (mục F, điểm 6).

---

## A. Kể lại như sinh viên

### A1. Ý đồ của bài

Bài 03 để lại hai phương trình (`1-02`):
- Phương trình của $v_\pi$ tuyến tính. Giải hệ tốn $\tfrac23n^3$ phép tính, và $n$ gấp 10 thì chi phí gấp 1000 (hình `1-05`).
- Phương trình tối ưu có $\max$. Nó chỉ kiểm được một bảng cho sẵn và chưa ai chứng minh nó có nghiệm.

Khi biết hàm động lực thì còn hai bài toán: tính $v_\pi$ mà không giải hệ, và tìm $\pi_*$ mà không liệt kê. Trên CartPole, liệt kê cần $2^{324}$ hệ, không làm được (`1-08`). Hình `1-05` đặt một mũi tên chung "thế vào vế phải, lặp" dưới cả hai bài toán. Bài đi theo thứ tự: đánh giá lặp → tại chỗ → lặp chính sách (phép lặp này cũng chứng minh phương trình tối ưu có nghiệm) → lặp giá trị, khung tổng quát, lịch bất đồng bộ (`1-04`).

Chỗ còn phải đoán (nhỏ): mặt trang không có chỗ nào cho thấy một lượt quét rẻ hơn giải hệ *theo cùng hệ số $n$*. Trang `2-10` ghi $O(n^2m)$ và $\tfrac23n^3$ cạnh nhau, nhưng con số "gấp 1000" của `1-05` không có con số đối ứng cho lượt quét.

### A2. Từng thuật toán

**ĐÁNH-GIÁ-LẶP** (`2-01`–`2-10`)
- **Ý tưởng:** dùng vế phải của phương trình Bellman làm phép gán, rồi lặp.
- **Các bước:**
  - bắt đầu từ bảng 0;
  - mỗi lượt, mọi ô đọc cùng bảng cũ;
  - đo phần dư;
  - phần dư dưới ngưỡng thì trả bảng đã đo, nhãn "đạt ngưỡng";
  - hết ngân sách thì trả nhãn "chưa đạt".
- **Vì sao đúng:** trong hiệu hai bảng, phần thưởng triệt tiêu; còn lại $\gamma$ nhân trung bình độ lệch cũ (`2-02`, `2-03`). Phần dư chặn sai số (`2-04`), và phần dư cũng co (`2-10`).
- **Khác Bài 03:** không giải hệ; mỗi lượt $O(n^2m)$; số lượt tăng như $1/(1-\gamma)$.
- **Khớp vết chạy:** cột "chặn $2\Delta$" ở `2-07` khớp hình `2-09`.
- **Chỗ phải đoán (`2-05`):** nhãn "phần dư 2" và "sai số $\tfrac32$" đặt chung cạnh gốc $V_1$. Thật ra phần dư là của $V_0$, còn sai số là của $V_1$. Sinh viên dễ đọc thành $\Delta(V_1)=2$.

**ĐÁNH-GIÁ-TẠI-CHỖ** (`3-01`–`3-05`)
- **Ý tưởng:** đọc ngay giá trị vừa ghi.
- **Các bước:** một bảng; quét theo thứ tự cố định; ghi đè từng ô; giữ mức đổi lớn nhất để kiểm dừng như cũ.
- **Vì sao đúng:** ô vừa gán lệch không quá $\gamma$ lần độ lệch cũ; các ô khác giữ nguyên (`3-04`). Ô sai số vừa giảm được tô ở `3-03`.
- **Khác đánh giá lặp:** chỉ cần một bảng; 7 lượt thay cho 9; thứ tự quét đổi tốc độ (dãy năm ô: 1 lượt so với 4).
- **Chỗ phải đoán (`3-02`):** listing trả *bảng cuối lượt*, trong khi `2-08` vừa nhấn mạnh "trả bảng đã đo phần dư". Chặn (b) của `3-04` viết cho bảng đầu lượt. Trang không nói vì sao bảng cuối lượt vẫn đạt sai số $\le\varepsilon$.

**LẶP-CHÍNH-SÁCH** (`4-01`–`4-13`)
- **Ý tưởng:** đánh giá chính xác chính sách đang có; ở mỗi trạng thái chọn hành động có giá trị nhìn trước lớn nhất, giữ hành động cũ khi hòa; lặp tới khi chính sách không đổi.
- **Vì sao đúng:**
  - ô đậm ≥ ô viền, nên chính sách tham lam thỏa giả thiết của định lý (`4-06`);
  - chuỗi Neumann không âm cho hiệu thật ≥ $d$ (`4-05`);
  - giữ khi hòa nên mỗi lần đổi làm giá trị tăng chặt, và không chính sách nào gặp lại (`4-10`, `4-12`);
  - chính sách ổn định thỏa phương trình tối ưu, nên tối ưu, và phương trình có nghiệm (`4-11`).
- **Khác liệt kê:** chỉ đi qua 3 trong 4 chính sách (`4-10`). Trên CartPole, 6 vòng thay cho $2^{324}$ (`4-13`).
- **`4-03`:** bản này kể lại được (mốc 43,6 bước, "từ mẫu", "Ứng viên tất định $2^{324}$").
- **Chỗ phải đoán (`4-10`/`4-12`):** `4-10` ghi $I\le\prod_s\lvert\mathcal A(s)\rvert$, còn dòng (1) của `4-12` ghi $I+1\le\prod_s\lvert\mathcal A(s)\rvert$. Hai trang lệch nhau một đơn vị, và bản ở `4-12` sai (F6).

**LẶP-GIÁ-TRỊ** (`5-01`–`5-07`)
- **Ý tưởng:** cải thiện ngay trong lượt quét, lấy cực đại thay cho trung bình theo $\pi$.
- **Lý do mở vòng:** đánh giá luôn chậm cần 9 lượt, trong khi chính sách tham lam đã là $\pi_1$ từ lượt 1.
- **Vì sao đúng:** hai cực đại cách nhau không quá hiệu lớn nhất (`5-03`, hình trên chính xe đua). Chặn phần dư như mạch 2.
- **Khác lặp chính sách:** không giải hệ; chính sách trích "chưa chứng nhận"; dòng phá hòa nay có chú thích "chỉ để trích chính sách".
- Kể lại được đầy đủ.

**Lặp chính sách tổng quát** (`5-08`)
- **Kể được từ hình:**
  - hai đầu của trục (giải hệ: 3 vòng; một lượt: 13 vòng);
  - một vòng ở mức giữa là "tham lam, rồi $\ell$ lượt";
  - $\ell=1,2,3$ cho 13, 7, 5 vòng, và tổng 13, 14, 15 lượt, "tổng gần bằng".
- **Chỗ hiểu sai:** dòng "Định nghĩa." viết lặp chính sách tổng quát là "xen kẽ cải thiện với $\ell$ lượt đánh giá". Ghi chú (Định nghĩa 04.25) định nghĩa rộng hơn: đánh giá *một hay nhiều* lượt $T_\pi$ *ở một số trạng thái*. Họ có tham số $\ell$ chỉ là lặp chính sách cải biên. Sinh viên sẽ không nhận ra tại chỗ và bất đồng bộ cũng thuộc khung này.
- **Không rút ra được từ trang chiếu (`5-08`):** các mức giữa có hội tụ không. Thẻ "có bảo đảm" chỉ đặt ở hai đầu trục, nên dễ đọc thành "ở giữa không có bảo đảm".

**Quy hoạch động bất đồng bộ** (`5-09`, `5-10`)
- **Ý tưởng:** mỗi bước cập nhật một ô do lịch chọn.
- **Các bước:** chọn $\sigma_t$, áp $T_*$ hay $T_\pi$ tại ô đó, giữ các ô khác.
- **Vì sao hội tụ:** mỗi đoạn lịch phủ mọi ô giảm sai số $\gamma$ lần (bậc thang $\tfrac72,\tfrac32,\tfrac58$). Lịch bỏ sót Nóng cho $\tfrac83\ne\tfrac72$.
- **Không rút ra được từ trang chiếu (`5-09`):** câu nối hứa gỡ giới hạn "cập nhật đủ 324 ô, cả ô đã gần đúng". Không trang nào cho thấy lịch nào bỏ qua được ô đã gần đúng. Dải "lịch không đều" (M, M, N, M) sau 4 bước còn sai số lớn nhất $\tfrac78$, lớn hơn $\tfrac58$ của dải "tại chỗ". Vì vậy sinh viên không nói được vì sao bất đồng bộ giải được vấn đề đã nêu.

### A3. Từng công thức chính

| Công thức (trang) | Kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| $T_\pi V$ (`2-01`, `2-05`) | (1) xác suất chọn $a$, (2) thưởng, (3) giá trị kế đã chiết khấu; $\tfrac72=2+\tfrac12\cdot3$; $\tfrac{11}4$ | ký hiệu "$p(\mathrm M\mid\cdot)$" ở `2-01` mơ hồ (ý là theo $\pi_1$) |
| Tính co (`2-02`, `2-03`) | $4\to1\le2$ | — |
| Chặn phần dư (`2-04`) | (1) đo được; (2) nhân 2; $\tfrac72\le4$ | — |
| Số lượt (`2-10`) | phần dư cũng co; $\log400/\log2\approx8{,}6$ | — |
| $G_\pi$ (`3-03`, `3-04`) | $(4;0)\to(1;0)\to(1;\tfrac14)$ | bảng nào được trả (`3-02`) |
| $Q_V$, $Q_{v_\pi}=q_\pi$ (`4-06`) | thưởng của $a$ cộng phần còn lại; $\tfrac23$ | — |
| Định lý cải thiện (`4-04`, `4-05`) | $d$ là lợi một bước; $\tfrac83=\tfrac43+\tfrac23+\cdots$ | — |
| Ổn định ⇒ tối ưu (`4-11`, `4-12`) | $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$ | số vòng: $I$ hay $I+1$ |
| $T_*V$ (`5-02`) | chọn tốt nhất, nhìn trước; $(\tfrac23;-\tfrac53)$ | — |
| Chặn của lặp giá trị (`5-06`) | $4{,}17\le4{,}83$ | — |
| $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$ (`5-09`) | $\sigma_t$, $T$, giá trị trên lưới | lợi ích của lịch |

---

## B. Đề xuất lần trước: đã thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| F1 `1-08` "không khả thi", rút gọn hộp | **Đạt, tốt** | 38/40 |
| F1/G2 nhãn "dùng cả khi có max" ở `1-05` | **Chưa** | còn là tinh chỉnh vì mũi tên chung đã phủ hộp "có max" |
| F2 câu nối `5-08` thành giới hạn | **Đạt một phần** | "Hai đầu: giải hệ 3 vòng; một lượt 13 vòng" đọc được như giới hạn |
| F3, F4, G1 trục "tham lam, rồi ℓ lượt"; 13/14/15 lượt; "tổng gần bằng" | **Đạt, tốt** | kết quả hết bị đọc sai |
| F5 chú thích phá hòa `5-04` | **Đạt** | |
| F6, F12 `4-03` | **Đạt, tốt** | bỏ giả thiết ngầm về sự tồn tại; bỏ $\hat p$; mốc có số |
| F7 vòng rút gọn của tổng quát | **Đạt phần lớn** | còn định nghĩa quá hẹp (F3 dưới) |
| F8 giới hạn hàng lặp giá trị `6-05` | **Đạt** | "một lượt đánh giá" |
| F8 thứ tự hàng "Tổng quát" `6-05` | **Chưa** | vẫn "$\ell$ lượt $T_\pi$, rồi tham lam" |
| F9 chệch–phương sai ở mạch 2 | **Chưa** | |
| F10, G4 tô ô sai số `3-03` | **Đạt** | thêm cột "đồng bộ" để so, tốt |
| F11, G3 "chặn $2\Delta$" ở `2-09` | **Đạt** | |
| F13 "phần dư cũng co" `2-10` | **Đạt** | |
| F14, G5 phần dư của một ô `5-09` | **Đạt bằng cách khác** | dải "lịch không đều"; nhưng lợi ích của lịch nay không còn trên trang (F2 dưới) |
| Trần ký hiệu nội dòng `4-04` | **Đạt** | 3 |
| "(policy iteration)", "(value iteration)" | **Đạt** | `4-07`, `5-01` |
| "lặp chính sách cải biên" ở mục 1.8 | **Đạt** | bỏ, chuyển thành câu hỏi cho tác giả |
| `6-08` tên bài sau | **Đạt** | "Tiếp theo: …" |
| `5-09` hai khái niệm mới | **Chưa** | |
| E4 in đậm theo cột `1-06` | **Đạt** | |
| Bản chung: đầu ra mạch 5 | **Chưa** | vẫn "nối hai thuật toán" |
| Bản chung: bảng 1.7 | **Đạt phần lớn** | dòng mạch 2 khớp mặt trang; có dòng bất đồng bộ |

Đề xuất có ảnh hưởng tới điểm đã sửa gần hết, và sửa đúng ý. Còn ba việc mở: chệch–phương sai, thứ tự hàng "Tổng quát", đầu ra mạch 5 ở bản chung. Có thêm hai việc mới: định nghĩa ở `5-08` và lợi ích của lịch ở `5-09`.

---

## C. Nhận xét kế hoạch chung (`storyboard-chung.md`)

- **Thứ tự mạch:** mở đầu → đánh giá lặp → tại chỗ → lặp chính sách → lặp giá trị và các biến thể → tổng kết. Thứ tự này đúng khung "mạch chính + mạch cải tiến cho mỗi bài toán". Bài dùng 6/8 mạch và 70/72 trang. Không cần đổi.
- **Câu hỏi và đầu ra:**
  - Đầu vào của mạch 1 ("chưa chứng minh có nghiệm") khớp đầu ra của mạch 4.
  - Đầu ra của mạch 5 vẫn ghi lặp chính sách tổng quát "nối hai thuật toán". Nên đổi thành: "tăng $\ell$: bớt vòng, tổng lượt gần như không đổi (13, 14, 15); mọi mức có bảo đảm".
  - Thêm cho bất đồng bộ: "lịch tùy chọn, miễn mỗi trạng thái vô hạn lần".
- **Liên kết:**
  - 1 → 2, 2 → 3, 3 → 4, 4 → 5 đều có câu nối có số trên mặt trang.
  - Liên kết trong mạch 5, từ lặp giá trị sang bất đồng bộ (câu nối `5-09`), hứa một lợi ích mà mạch không trả (F2).
- **Bảng 1.5:**
  - Bước 8 của bài toán 1 ghi `2-09`, `2-10`, nhưng hai trang đó không có ý chệch–phương sai.
  - Bước 9 của bài toán 2 nên ghi rõ: lặp chính sách tổng quát là khung, không có listing.
- **Mục 1.8:**
  - "giá trị nhìn trước một bước (one-step lookahead)" nhưng mặt trang `4-06` ghi "Giá trị nhìn trước (one-step lookahead)". Chọn một cách viết.
  - Định nghĩa lặp chính sách tổng quát ở `5-08` cần khớp Định nghĩa 04.25 (F3).
- **Mục 1.11 và mạch 6:** cùng giới hạn 3 → 4 nhưng có ba cách viết: "chỉ đánh giá" (`1-04`), "tìm π: liệt kê" (`6-01`), "chỉ cho $v_\pi$" (`6-04`). Nên dùng một nhãn.

---

## D. Kiểm trình tự NT-RL-14

| Bước | Bài toán 1 | Đạt? | Bài toán 2 | Đạt? |
|---|---|---|---|---|
| 1 bài toán | `1-05` | có | `1-05`, `4-01` | có |
| 2 ví dụ | `1-06` | có | `4-02` | có |
| 3 ứng dụng có nguồn | `1-07` | có nguồn; không ứng dụng nào là bài toán đánh giá (H1) | `4-03` | **có, đã sửa** |
| 4 tính chất | `2-01`–`2-04` | có | `4-04`, `4-05` | có |
| 5 ý tưởng + cập nhật tính tay | `2-05` | có | `4-06` | có |
| 6 listing → chạy tay | `2-06` → `2-07` | có | `4-07` → `4-08` | có |
| 7 cài đặt | `2-08` | có | `4-09` | có |
| 8 đánh giá | `2-09`, `2-10` | **thiếu chệch–phương sai** | `4-10`–`4-13` | có (chệch do ngưỡng ở `4-09`, do mô hình ở `4-13`) |
| 9 cải tiến | mạch 3 | đủ | mạch 5 | lặp giá trị đủ; tổng quát đủ bốn phần; **bất đồng bộ: kết quả không trả giới hạn đã nêu** |
| 10 câu hỏi, bài tập | `2-11`, `2-12`; `3-06`, `3-07` | có | `4-14`, `4-15`; `5-11`–`5-14` | có; bài tổng hợp có "Lời giải:" ở cuối mạch 5 |

**Vòng rút gọn của bốn cải tiến:**

| Cải tiến | Giới hạn có số | Ý tưởng | Chỗ đổi | Kết quả |
|---|---|---|---|---|
| Tại chỗ, thứ tự quét | "Nóng đọc 0 dù Mát đã có 2" | `3-01` | dòng tô `3-02` | `3-04`, `3-05` |
| Lặp giá trị | "9 lượt" | `5-01` | dòng 4–5 `5-04` | `5-06`, `5-07` |
| Tổng quát | "3 vòng; 13 vòng" | `5-08` | nhãn trục "tham lam, rồi ℓ lượt" | 13/14/15 lượt |
| Bất đồng bộ | "324 ô, cả ô đã gần đúng" | `5-09` | dòng hiển thị | `5-10`: hội tụ nếu vô hạn lần; **không trả "ô đã gần đúng"** |

---

## E. Ranh giới với Bài 02–03, giả thiết, sự tồn tại của $v_*$

- **Nhắc lại, không định nghĩa lại:** đạt.
  - `1-02` dùng "Nhắc lại:" và viết $v$ ở phương trình tối ưu.
  - `4-04` phát biểu định lý bằng $q_\pi$.
  - `1-06` kết luận $\pi_1$ tối ưu bằng phép kiểm của Bài 03 trên riêng xe đua. Đúng với "chỉ kiểm bảng cho sẵn" của `1-02`.
- **Giả thiết:** đạt.
  - $\gamma<1$, MDP hữu hạn, biết $p$ có ở `1-02` và `6-02`, và được nhắc ở mỗi mệnh đề.
  - Phản ví dụ $\gamma=1$ ở `2-09`.
  - Riêng `4-10` thiếu giả thiết $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$: trang đặt nó vào chuỗi kết luận (F6).
- **Sự tồn tại của $v_*$:** chuỗi `4-10` → `4-11`(c) → `4-12` → `5-02` "Nhắc lại" → `5-06`(a) không vòng quanh. Chỗ ngầm giả thiết ở `4-03` đã sửa. Không còn bước nào giả thiết trước sự tồn tại.

---

## F. Điểm trừ theo tiêu chí và cách sửa

### Ý đồ của mạch
1. **`L04-2-10`: chi phí không đặt cạnh "gấp 1000" của `1-05`.** Trên hình `sweeps-vs-gamma-deck.svg`, thêm nhãn "n gấp 10: gấp 100" (5 âm tiết, không tính), đặt cạnh hàng "Mỗi lượt". Sinh viên sẽ thấy lượt quét tăng chậm hơn giải hệ. (Tinh chỉnh.)
2. **`L04-5-09`: câu nối hứa một lợi ích mà mạch không trả.** "cả ô đã gần đúng" không được trang nào gỡ, và dải "lịch không đều" còn kém hơn dải "tại chỗ". Cách sửa:
   - Đổi câu nối thành giới hạn mà mạch trả được, lấy số của ghi chú §5.4: "Lặp giá trị trên CartPole: 736 lượt, lượt nào cũng đủ 324 ô." (khoảng 15 chữ).
   - Rút dòng định nghĩa thành "Mỗi bước đổi một ô $\sigma_t$ do **lịch cập nhật** (update schedule) chọn:". Tổng khoảng 30/30 (ước), cần đo lại.
   - Trên hình, gắn "mỗi bước: một ô" cho hai dải dưới, "mỗi cột: hai ô" cho dải "đồng bộ", và "lịch tùy chọn" cho dải ba. Mọi nhãn ≤ 5 âm tiết.
   - Khi đó kết quả ở `5-10` ("vô hạn lần: hội tụ") trả đúng giới hạn đã nêu.

### Hiểu trực quan thuật toán
3. **`L04-5-08`: định nghĩa lặp chính sách tổng quát hẹp hơn ghi chú.** Trang viết "xen kẽ cải thiện với $\ell$ lượt đánh giá". Đây là lặp chính sách cải biên, không phải Định nghĩa 04.25. Cách sửa:
   - Viết: "**Định nghĩa.** Lặp chính sách tổng quát (generalized policy iteration): xen kẽ đánh giá, chưa cần hội tụ, với cải thiện tham lam." Số âm tiết gần như giữ nguyên (29/30, ước).
   - Họ có tham số $\ell$ đã nằm ở nhãn trục "tham lam, rồi ℓ lượt".
4. **`L04-5-08`: các mức giữa trông như không có bảo đảm.** Thêm nhãn "hội tụ: đọc thêm" (4 âm tiết) ở đoạn giữa trục, ứng với Mệnh đề 04.30 trong mục Đọc thêm của ghi chú.
5. **`L04-3-02`: bảng trả về.** Thêm chú thích trong `pre` (không tính) ở dòng "trả (V, Δ)": "▷ bảng cuối lượt: sai số ≤ γΔ/(1−γ)". Chú thích này nối với câu hỏi tự kiểm tra 3 của ghi chú §2.4.

### Mạch dẫn dắt (gồm các chỗ lệch trình tự)
6. **Bước 8 của bài toán 1 thiếu chệch–phương sai** (`L04-2-08`). Thêm dòng thứ tư: "Không lấy mẫu: phương sai 0; chệch $\le\varepsilon$." (khoảng 39/40, ước). Ghi chú không có câu này, nên thêm một câu vào cuối Nhận xét 04.9 của ghi chú để giữ nguồn duy nhất.
7. **`L04-6-05`: hàng "Tổng quát" ngược thứ tự với `5-08` và ghi chú.** Đổi thành "tham lam, rồi $\ell$ lượt $T_\pi$".
8. **Vòng rút gọn của bất đồng bộ:** kết quả không trả giới hạn đã nêu. Sửa theo điểm 2.

### Trực quan hóa
9. **`L04-2-05`: nhãn hình đặt nhầm bảng.** Đổi thành "$\Delta(V_0)=2$" và "sai số $V_1$: $\tfrac32$" ở lớp `-base`, và "$\Delta(V_1)=\tfrac34$" và "sai số $V_2$: $\tfrac34$" ở lớp `-l1`. Như vậy hình đọc được mà không phải đoán số nào thuộc bảng nào.

### Liên kết ví dụ–toán
10. **`L04-2-01`: "$p(\mathrm M\mid\cdot)=p(\mathrm N\mid\cdot)=\tfrac12$" mơ hồ.** Viết $p(\mathrm M\mid\mathrm M,\mathrm{nh})=p(\mathrm M\mid\mathrm N,\mathrm{ch})=\tfrac12$. Cách viết này không thêm ký hiệu nội dòng vì nằm trong công thức hiển thị. (Tinh chỉnh.)

### Cân bằng trực giác–chứng minh
11. **`L04-4-12` dòng (1): $I+1\le\prod_s\lvert\mathcal A(s)\rvert$ sai, và lệch với `4-10`.** Các chính sách đã đánh giá là $\pi^{(0)},\dots,\pi^{(I-1)}$, đôi một khác nhau, nên $I\le\prod_s\lvert\mathcal A(s)\rvert$ (Mệnh đề 04.17). Ví dụ: một MDP mà lặp chính sách đi qua cả 4 chính sách cho $I=4$, khi đó $I+1=5>4$. Cách sửa:
    - Ở `4-12`, viết "$I\le\prod_s\lvert\mathcal A(s)\rvert$".
    - Ở `4-10`, chuyển $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$ vào dòng giả thiết. Trang có thêm 1 ký hiệu nội dòng (3/4), khoảng 30/40 (ước). Dòng hiển thị chỉ còn $I\le\prod_s\lvert\mathcal A(s)\rvert$.

### Từ lý thuyết đến thuật toán
- Không có điểm trừ chính. Mỗi dòng của bốn listing có chú thích gắn với một tính chất. Còn tinh chỉnh ở điểm 5.

### Ngoài bảy tiêu chí (nên sửa luôn)
- **`L04-6-03`: nhãn "Ý chứng minh:" không có trong danh sách nhãn.** Đổi thành "**Ý tưởng chứng minh.**" (thêm 1 âm tiết; 60/60, cần đo lại; nếu vượt thì bỏ "rồi").
- **`L04-5-09`: vẫn có hai khái niệm in đậm mới.** Sau khi rút gọn theo điểm 2, chỉ giữ in đậm "lịch cập nhật". Tên "quy hoạch động bất đồng bộ" đã nằm ở tiêu đề.
- **Thống nhất nhãn giới hạn 3 → 4** ở `1-04`, `6-01`, `6-04` (mục C).

---

## G. Đề xuất hình

1. **`schedule-grid-deck.svg` (`L04-5-09`):**
   - Giữ ba dải.
   - Gắn "mỗi cột: hai ô" cho dải "đồng bộ", "mỗi bước: một ô" cho hai dải dưới, và "lịch tùy chọn" cho dải "lịch không đều".
   - Không gắn nhãn "ưu tiên …", vì lịch M, M, N, M không phải lịch ưu tiên theo mức đổi: ở bước 2, Nóng có mức đổi $\tfrac32$, lớn hơn $\tfrac12$ ở Mát.
2. **`gpi-loop-deck.svg` (`L04-5-08`):** thêm "hội tụ: đọc thêm" ở giữa trục, giữa hai thẻ "có bảo đảm" ở hai đầu.
3. **`one-step-backup-deck.svg` (`L04-2-05`):** nhãn theo điểm 9 của mục F.
4. **`sweeps-vs-gamma-deck.svg` (`L04-2-10`):** nhãn "n gấp 10: gấp 100" cạnh chú thích chi phí mỗi lượt.
5. **`two-problems-deck.svg` (`L04-1-05`):** nếu còn chỗ, thêm "dùng cả khi có max" dưới mũi tên chung (tinh chỉnh từ vòng trước).

---

## H. Câu hỏi cho tác giả

*Các điểm dưới đây chỉ sửa được bằng cách trái luật cố định hoặc nguồn duy nhất, nên không tính vào điểm.*

1. **`L04-1-07`:** cả ba ứng dụng của ghi chú §1.2 đều là bài toán tìm chính sách hay ước lượng tham số, không phải đánh giá một chính sách cho trước. Tác giả chấp nhận trang này phục vụ chung lớp "MDP hữu hạn có mô hình", hay sẽ thêm một ứng dụng đánh giá vào ghi chú?
2. **Lặp chính sách cải biên:** mặt trang `5-08` bỏ tên này, nhưng họ có tham số $\ell$ trên hình chính là nó. Tác giả có muốn đặt tên ở nhãn trục, ví dụ "cải biên" (3 âm tiết), để khớp ghi chú §5.3 không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do của từng mạch nay kể lại được từ trang (giới hạn của Bài 03, `1-08`, `4-03` đã sửa), nhưng câu nối `5-09` hứa gỡ "ô đã gần đúng" mà mạch không trả, nên không kể được vì sao bất đồng bộ cần đến. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: năm thuật toán kể được ý tưởng, các bước và lý do, khớp listing và vết chạy; định nghĩa ở `5-08` thu hẹp lặp chính sách tổng quát thành họ $\ell$, và lợi ích của lịch bất đồng bộ không rút ra được. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: chỗ lệch về sự tồn tại ở `4-03` đã hết, và vòng rút gọn của lặp chính sách tổng quát đã đủ; còn thiếu chệch–phương sai ở bước 8 của bài toán 1, kết quả của bất đồng bộ không trả giới hạn đã nêu, và `6-05` ngược thứ tự với `5-08`. |
| Trực quan hóa | 9 | Mốc 9: mọi quá trình chính đều có hình mang ý (chuỗi Neumann, lưới lịch, bậc thang, trục $\ell$ có tổng lượt, cột sai số có chặn $2\Delta$, ô sai số được tô); còn lại là tinh chỉnh nhãn ở `2-05`, `2-10`, `5-09`. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi công thức chính có nhãn số hạng và dòng thay số kiểm được trên xe đua; $\hat p$, "theo dấu góc", lý do phần dư co đã sửa; chỉ còn ký hiệu "$p(\mathrm M\mid\cdot)$" ở `2-01` cần viết rõ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả chính có trực giác trên ví dụ và ý tưởng chứng minh, nhưng dòng (1) của `4-12` ghi sai số vòng ($I+1$) và lệch với `4-10`, còn `4-10` đặt $I_{\max}$ vào kết luận thay cho giả thiết. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của bốn listing có chú thích gắn với một tính chất (co, phần dư, định lý cải thiện, giữ khi hòa, trích chính sách); chỉ còn chú thích về bảng trả về ở `3-02`. |
