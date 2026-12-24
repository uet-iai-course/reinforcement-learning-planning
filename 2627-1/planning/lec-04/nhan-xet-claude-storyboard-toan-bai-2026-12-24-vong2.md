# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 66 trang (L04-1-09, L04-6-01, L04-1-03, L04-2-02, L04-2-03, L04-2-09, L04-5-03, L04-2-01, L04-2-04, L04-2-08, L04-3-01, L04-3-03, L04-4-04, L04-4-06, L04-4-14, L04-4-07, L04-4-09, L04-4-11, L04-4-12, L04-5-02, L04-5-04, L04-5-05, L04-5-13, L04-5-14, L04-2-10, L04-3-04, L04-3-05, L04-4-10, L04-4-13, L04-5-06, L04-5-07, L04-5-10, L04-6-04, L04-6-05, L04-1-02, L04-1-04, L04-6-03, L04-1-05, L04-4-01, L04-1-06, L04-4-02, L04-1-07, L04-4-03, L04-4-05, L04-2-05, L04-2-06, L04-2-07, L04-4-08, L04-2-11, L04-2-12, L04-3-06, L04-3-07, L04-4-15, L04-5-11, L04-5-01, L04-5-08, L04-5-09, L04-1-01, L04-1-08, L04-3-02, L04-6-02, L04-2-00, L04-3-00, L04-4-00, L04-5-00, L04-6-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,93).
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
# Nhận xét storyboard Bài 04 (bản sau chỉnh sửa): Giải MDP bằng quy hoạch động

Báo cáo dựa trên `storyboard-chung.md`, `storyboard-cac-mach.md` (chỉ mục "Mặt trang" và hình dự kiến) và nhận xét lần trước. Tôi đối chiếu số liệu với `ghi-chu.md` ở các mục 1, 4.4, 5.1–5.4 và mục Đọc thêm "Lặp chính sách cải biên". Tôi đã tính lại mọi vết chạy trên mặt trang: 2-07, 3-03, 3-06, 4-02, 4-06, 4-08, 5-05, 5-14 và các dòng thay số. Không có sai số nào.

---

## A. Kể lại như sinh viên

### A1. Ý đồ của bài

Bài 03 cho hai phương trình. Phương trình cho $v_\pi$ là tuyến tính và giải bằng một hệ, tốn $\tfrac23n^3$ phép tính. Phương trình tối ưu có $\max$, nên chỉ dùng để kiểm một bảng cho sẵn, và chưa ai chứng minh nó có nghiệm (`L04-1-02`, `L04-4-01`). Khi biết hàm động lực, còn hai bài toán: tính $v_\pi$ mà không giải hệ, và tìm $\pi_*$ mà không liệt kê. Liệt kê trên CartPole cần $2^{324}$ hệ (`L04-1-05`, `L04-1-08`). Cả hai bài toán dùng chung một phép tính: thế bảng đang có vào vế phải rồi lặp lại (hình `L04-1-05`). Bài đi từ đánh giá lặp, sang cập nhật tại chỗ, sang lặp chính sách (phép lặp này cũng chứng minh phương trình tối ưu có nghiệm), rồi tới lặp giá trị, khung tổng quát và lịch bất đồng bộ (`L04-1-04`).

Chỗ phải đoán: dòng cuối của `L04-1-08` viết "Một hệ: … $2{,}3\cdot10^7$ phép tính, giải được." Ngay trước đó, sơ đồ neo `L04-1-04` có mũi tên "giải hệ đắt". Đọc riêng mạch 1, sinh viên thấy giải hệ còn làm được, nên không chắc vì sao bài toán 1 cần phép lặp. Lý do thật có hai: chi phí tăng theo $n^3$, và cùng phép lặp dùng được khi có $\max$. Hai lý do này chỉ hiện qua hai nhãn của hình `L04-1-05`.

### A2. Từng thuật toán

**ĐÁNH-GIÁ-LẶP** (`L04-2-01`–`L04-2-10`)
- **Ý tưởng:** lấy vế phải của phương trình Bellman làm phép gán, rồi lặp.
- **Các bước:** bắt đầu từ bảng 0. Mỗi lượt tính bảng mới, mọi ô đọc cùng bảng cũ. Đo phần dư. Phần dư dưới ngưỡng thì trả bảng đã đo với nhãn "đạt ngưỡng". Hết ngân sách thì trả kèm nhãn "chưa đạt". Còn lại thì nhận bảng mới.
- **Vì sao đúng:** trong hiệu của hai bảng, phần thưởng triệt tiêu, chỉ còn $\gamma$ nhân trung bình độ lệch cũ (`2-02`, `2-03`, cặp $(4;0)$, $0$). Phần dư chặn sai số qua tam giác cộng tính co (`2-04`), nên $\eta=(1-\gamma)\varepsilon$ cho sai số không quá $\varepsilon$.
- **Khác Bài 03:** mỗi lượt tốn $O(n^2m)$ thay cho $\tfrac23n^3$, nhưng số lượt tăng như $1/(1-\gamma)$.
- **Khớp vết chạy:** cột "chặn $2\Delta$" của `2-07` khớp chặn ở `2-04`; hàng "⋮" đã có.
- **Chỗ phải đoán:** ở `L04-2-10`, vì sao $\Delta(V_k)\le\gamma^k\Delta(V_0)$. Phần dư cũng co theo cùng hệ số, nhưng trang không nói.

**ĐÁNH-GIÁ-TẠI-CHỖ** (`L04-3-01`–`L04-3-05`)
- **Ý tưởng:** đọc ngay giá trị vừa ghi.
- **Các bước:** một bảng; quét theo thứ tự cố định; ghi đè từng ô; giữ mức thay đổi lớn nhất của lượt để kiểm dừng như cũ.
- **Vì sao vẫn đúng:** ô vừa gán lệch không quá $\gamma$ lần độ lệch cũ, các ô khác giữ nguyên (`3-04`). Cột "sai số" của `3-03` cho thấy điều đó trên số. $G_\pi$ được gọi tên ở `3-03`.
- **Khác đánh giá lặp:** chỉ một bảng; 7 lượt thay cho 9; thứ tự quét đổi tốc độ (dãy năm ô: 1 lượt so với 4).
- Kể lại được đầy đủ.

**LẶP-CHÍNH-SÁCH** (`L04-4-01`–`L04-4-13`)
- **Ý tưởng:** đánh giá chính xác chính sách đang có, rồi ở mỗi trạng thái chọn hành động có giá trị nhìn trước lớn nhất. Lặp tới khi chính sách không đổi.
- **Các bước:** giải hệ; tính $Q$ cho mọi cặp; giữ hành động cũ khi hòa; chính sách không đổi thì trả nhãn "ổn định".
- **Vì sao đúng:**
  - Cực đại không nhỏ hơn ô đang chọn, nên chính sách tham lam thỏa giả thiết của định lý (`4-06`).
  - Định lý cho giá trị không giảm, và tăng chặt ở ô có $d>0$ (`4-04`, hình chuỗi Neumann `4-05`).
  - Giữ khi hòa nên mỗi lần đổi làm giá trị tăng chặt; không chính sách nào gặp lại; có hữu hạn chính sách, nên thuật toán dừng (`4-10`, `4-12`).
  - Chính sách ổn định thỏa phương trình tối ưu, nên tối ưu, và phương trình có nghiệm (`4-11`).
- **Vì sao ĐÁNH-GIÁ là giải hệ:** chú thích trong listing `4-07` và dòng 2 của `4-09`.
- **Khác liệt kê:** chỉ đi qua ba chính sách (hình `4-10`).
- **Chỗ phải đoán:** ở `L04-4-03`, "$\hat p$ từ mẫu" ($\hat p$ chưa có nghĩa), "theo dấu góc" (chính sách mốc là gì) và "tốt nhất trong $2^{324}$" (xem E3).

**LẶP-GIÁ-TRỊ** (`L04-5-01`–`L04-5-07`)
- **Ý tưởng:** cải thiện ngay trong lượt quét, lấy cực đại thay cho trung bình theo $\pi$.
- **Lý do mở vòng:** đánh giá luôn chậm bằng lượt quét cần 9 lượt, trong khi chính sách tham lam đã là $\pi_1$ từ lượt 1 (`5-01`; câu nối nay ghi rõ "bằng lượt quét").
- **Các bước:** nhìn trước mọi cặp, lấy cực đại, đo phần dư, kiểm ngưỡng.
- **Vì sao đúng:** hai cực đại cách nhau không quá hiệu lớn nhất, nên $T_*$ co (`5-03`). Chặn phần dư như mạch 2. $v_*$ có nhờ chính sách ổn định, duy nhất nhờ tính co (`5-06`).
- **Khác lặp chính sách:** không giải hệ, nhưng chỉ bảo đảm bảng, không bảo đảm chính sách trích.
- **Chỗ phải đoán:** ở `L04-5-04`, dòng "$a$ nhỏ nhất đạt max" phá hòa khác với "giữ khi hòa" của lặp chính sách, và trang không nói vì sao ở đây được làm khác.

**Lặp chính sách tổng quát** (`L04-5-08`)
- **Ý tưởng:** xen kẽ đánh giá một phần và cải thiện.
- **Kể được từ hình:** trục "lượng đánh giá mỗi vòng" có $\ell$ là số lượt; $\ell=1$ là lặp giá trị, giải hệ là lặp chính sách.
- **Không rút ra được từ trang chiếu (`L04-5-08`):**
  - Khung này giải được giới hạn nào. Câu nối "3 lần giải hệ; 13 lượt" nêu chi phí hai đầu, không nêu giới hạn.
  - Một vòng ở mức giữa làm gì, theo thứ tự nào (tham lam rồi $\ell$ lượt $T_\pi$).
  - Kết quả. Hình chỉ ghi "13, 7, 5 vòng", nên sinh viên dễ kết luận $\ell=3$ rẻ nhất. Ghi chú nói tổng số lượt là 13, 14, 15, gần như không đổi.

**Quy hoạch động bất đồng bộ** (`L04-5-09`, `L04-5-10`)
- **Ý tưởng:** mỗi bước cập nhật một ô do lịch chọn.
- **Lý do mở vòng:** lặp giá trị cập nhật đủ 324 ô, cả ô đã gần đúng.
- **Các bước:** chọn $\sigma_t$, áp $T_*$ hay $T_\pi$ tại ô đó, giữ các ô khác.
- **Vì sao đúng:** mỗi đoạn lịch phủ mọi ô giảm sai số $\gamma$ lần (hình bậc thang). Lịch bỏ sót Nóng cho $\tfrac83\ne\tfrac72$.
- **Khác cách trước:** dải "tại chỗ" của lưới lịch là đúng mạch 3; dải "ưu tiên phần dư" là lợi ích mới.
- **Chỗ phải đoán:** "phần dư" của một ô. Trên trang, $\Delta$ chỉ được định nghĩa cho cả bảng.

### A3. Từng công thức chính

| Công thức (trang) | Kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| $T_\pi V$ (`2-01`, thay số `2-05`) | (1) xác suất chọn $a$, (2) thưởng, (3) giá trị kế chiết khấu; ra một bảng mới; $\tfrac{11}4$ có đường tính | — |
| Tính co (b) (`2-02`, `2-03`) | $4\to1\le2$: thưởng triệt tiêu, trung bình rồi nhân $\gamma$ | — |
| $\lVert V-v_\pi\rVert\le\Delta_\pi/(1-\gamma)$ (`2-04`) | (1) đo được; (2) $\gamma=0{,}9$ thì chặn nhân 10; $\tfrac72\le4$ | — |
| Số lượt $\log\frac{\Delta(V_0)}{\eta}/\log\frac1\gamma$ (`2-10`) | $\log400/\log2\approx8{,}6$ | vì sao phần dư giảm theo $\gamma^k$ |
| $G_\pi$ (`3-03`, `3-04`) | một lượt tại chỗ; $(3;\tfrac74)$ so với $(2;\tfrac32)$ cách nhau 1 | — |
| $Q_V$, $Q_{v_\pi}=q_\pi$ (`4-06`) | (1) thưởng của $a$, (2) phần còn lại theo bảng; bốn số có đường tính ở hình `4-02` | — |
| Định lý cải thiện, $d(s)$ (`4-04`, `4-05`) | $d$ là lợi khi đổi một bước rồi theo chính sách cũ; hiệu thật $\tfrac83=\tfrac43+\tfrac23+\cdots$ | — |
| Ổn định suy ra tối ưu (`4-11`, `4-12`) | $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$; ba dòng chứng minh | — |
| $T_*V=\max_aQ_V$ (`5-02`) | (1) chọn hành động tốt nhất, (2) nhìn trước; $(\tfrac23;-\tfrac53)$ | — |
| Chặn của lặp giá trị (`5-06`) | chặn 4,83 so với sai số 4,17, nguồn ở cột "sai số" của `5-05` | — |
| $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$ (`5-09`) | $\sigma_t$ là ô lịch chọn; $T$ là $T_*$ hay $T_\pi$; giá trị 2 và $\tfrac32$ trên dải "tại chỗ" | — |

---

## B. Đề xuất lần trước: đã thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| E1 `1-02` nêu hai giới hạn của Bài 03 | **Đạt, tốt** | hai dòng "Trên"/"Dưới", dòng sau hiện dần |
| E2 `4-01` "chưa chứng minh có nghiệm" | **Đạt** | dòng "Nhắc lại:" |
| E3/F1 hình hai bài toán `1-05` | **Đạt, tốt** | thêm "$n$ gấp 10: gấp 1000", $\pi_*$ viền đứt "chưa rõ tồn tại" |
| E4 `5-09` đáp lại giới hạn | **Đạt** | câu nối 324 ô; dải "ưu tiên phần dư" |
| E5, E26 cầu nối tham lam ↔ định lý | **Đạt, tốt** | dòng "Trực quan." ở `4-06`, ô đang chọn có viền |
| E6 `4-10` tăng chặt | **Đạt** | mệnh đề và hình có "tăng chặt"; ý phá hòa chuyển vào chú thích listing |
| E7, E25 chú thích listing `4-07` | **Đạt** | |
| E8, F3 vì sao lượt tại chỗ co | **Đạt một phần** | có dòng ý tưởng chứng minh và cột sai số ở `3-03`; không có hình |
| E9 `5-01` "bằng lượt quét" | **Đạt** | |
| E10 thứ tự mạch 2 | **Đạt** | tính chất → ý tưởng → listing → chạy tay → cài đặt → hội tụ → chi phí |
| E11 thứ tự mạch 4, định lý bằng $q_\pi$ | **Đạt, tốt** | |
| E12, F6 lặp chính sách tổng quát | **Đạt một phần** | có số vòng và $\ell$; **thiếu tổng số lượt**, thiếu chỗ đổi, câu nối không phải giới hạn |
| E14 nguồn `4-03`, hàng "bài toán" `1-07` | **Đạt** | |
| E18 đường tính $Q_V(\mathrm N,\mathrm{ch})$ | **Đạt** | cây Nóng ở `4-02` |
| E19 cột sai số `5-05` | **Đạt** | |
| E20 ngưỡng ở `2-10` | **Đạt** | |
| E21 đặt tên $d$ và hiệu thật | **Đạt** | nhưng làm `4-04` vượt trần ký hiệu nội dòng (F1) |
| E22–E24 ý tưởng chứng minh | **Đạt** | `2-09`, `2-04` ("Tính đúng: …"), `4-12`, `5-10` |
| F2 hình định lý cải thiện | **Đạt** (biến thể) | hình chuỗi Neumann ở `4-05`, đọc tốt hơn phương án ba vạch |
| F4, F5 lưới lịch, bậc thang | **Đạt** | |
| D1 $Q_{v_\pi}=q_\pi$ | **Đạt** | |
| D2 `1-06` "Chứng nhận" | **Đạt một phần** | ô lớn nhất mỗi cột vẫn in đậm, gợi lại phép so bốn chính sách (E3) |
| D3 `4-03` "tốt nhất trong $2^{324}$" | **Chưa sửa** | E3 |
| D4 xuất xứ của $v_*=T_*v_*$ | **Đạt** | |
| Nhãn "Lộ trình." / "Đơn điệu." / "Co." | **Đạt** | |
| $\Delta_*$ rời `5-02` | **Đạt** | nằm trong chú thích listing `5-04` |
| Tổng kết: câu trả lời của lặp giá trị, cột "Bảo đảm", hàng cho tổng quát và bất đồng bộ | **Đạt** | `6-02`, `6-04`, `6-05` |
| B: "Đầu vào" mạch 1, "Đầu ra" mạch 5, liên kết 1 → 2 và 3 → 4 | **Đạt** | |
| B: bảng 1.7 thiếu dòng cho tổng quát và bất đồng bộ | **Chưa sửa** | C |

Tóm lại, khoảng 30 đề xuất đã sửa gần hết, và phần lớn sửa đúng ý. Hai việc còn lại có ảnh hưởng đến điểm là D3 và phần kết quả của E12.

---

## C. Nhận xét kế hoạch chung (`storyboard-chung.md`)

**Thứ tự các mạch** (mở đầu → đánh giá lặp → tại chỗ → lặp chính sách → lặp giá trị và các biến thể → tổng kết) đúng khung "một mạch chính, một mạch cải tiến cho mỗi bài toán". Bài có 6/8 mạch và 70/72 trang. Thứ tự này đúng; không cần đổi.

**Câu hỏi và đầu ra từng mạch:**
- Đầu ra của mạch 4 ("sự tồn tại nghiệm") nay khớp với đầu vào của mạch 1 ("chưa chứng minh"). Câu hỏi trung tâm được trả lời đủ hai nửa.
- Mạch 5 nêu đầu ra của lặp chính sách tổng quát là "nối hai thuật toán". Đó là vị trí của nó trong bài, không phải một kết quả. Nên ghi: "số vòng giảm khi $\ell$ tăng, tổng số lượt gần như không đổi (13, 14, 15)". Mặt trang `5-08` cũng cần câu này.

**Liên kết giữa các mạch:**
- **1 → 2:** bản chung đã viết đúng (tuyến tính so với có $\max$). Trên mặt trang, chữ "giải được" ở `1-08` làm liên kết yếu đi (F, mục 1).
- **2 → 3, 3 → 4, 4 → 5:** đã có câu nối trên trang, có số. Tốt.
- **5 → 6:** "mỗi bước đọc $p$" có ở `6-01`. Riêng trang `6-08` ghi tên "Bài 05" (G).

**Các bảng trong bản chung:**
- **Bảng 1.5 (ánh xạ NT-RL-14):** nay khớp thứ tự trên deck của cả hai bài toán.
- **Bảng 1.7:** vẫn thiếu dòng cho lặp chính sách tổng quát và bất đồng bộ, dù `5-09` có công thức hiển thị. Dòng mạch 2 ghi thay số "$V_1(\mathrm M)=2$" ở `2-01`, `2-05`, nhưng mặt trang dùng phép kiểm điểm bất động (`2-01`) và $V_2(\mathrm M)=\tfrac{11}4$ (`2-05`). Nên sửa bảng theo mặt trang.
- **Mục 1.8 (thuật ngữ):** hứa "lặp chính sách cải biên (modified policy iteration)" ở `5-08`, nhưng mặt trang không có. Cũng hứa "(policy iteration)" ở `4-07` và "(value iteration)" ở `5-04`, mà hai trang đó không có chữ tiếng Anh. Mục 1.8 ghi "ngưỡng (threshold)" ở `2-04`, thực tế nằm ở `2-06`.

---

## D. Kiểm trình tự NT-RL-14

| Bước | Bài toán 1 | Đạt? | Bài toán 2 | Đạt? |
|---|---|---|---|---|
| 1 bài toán | `1-05` | có | `1-05`, `4-01` | có |
| 2 ví dụ | `1-06` | có | `4-02` | có |
| 3 ứng dụng có nguồn | `1-07` | có nguồn; cả ba ứng dụng là bài toán chọn chính sách hay tham số, không phải đánh giá (H) | `4-03` | có nguồn; **ô "tốt nhất trong $2^{324}$"** (E3) |
| 4 tính chất | `2-01`–`2-04` | **có** (đã sửa) | `4-04`, `4-05` | **có** (đã sửa) |
| 5 ý tưởng và cập nhật tính tay | `2-05`: $\tfrac{11}4$ | có | `4-06` | có |
| 6 listing → chạy tay | `2-06` → `2-07` | có | `4-07` → `4-08` | có |
| 7 cài đặt | `2-08` | có | `4-09` | có |
| 8 đánh giá | `2-09`, `2-10` | điểm bất động, hội tụ, chi phí có; **chệch–phương sai không có dòng nào** | `4-10`–`4-13` | có; chệch do đánh giá gần đúng (`4-09`) và do mô hình (`4-13`) |
| 9 cải tiến | mạch 3 | đủ vòng rút gọn | mạch 5 | lặp giá trị và bất đồng bộ đủ; **lặp chính sách tổng quát thiếu giới hạn, chỗ đổi và kết quả đúng** |
| 10 câu hỏi, bài tập | `2-11`, `2-12`; `3-06`, `3-07` | có | `4-14`, `4-15`; `5-11`–`5-14` | có; bài tổng hợp có lời giải ở cuối mạch 5 |

**Vòng rút gọn của bốn cải tiến:**

| Cải tiến | Giới hạn có số | Ý tưởng | Chỗ đổi | Kết quả |
|---|---|---|---|---|
| Tại chỗ, thứ tự quét | "Nóng vẫn đọc 0 dù Mát đã có 2" | `3-01` | dòng tô ở `3-02` | `3-04`, `3-05` |
| Lặp giá trị | "9 lượt" | `5-01` | dòng 4–5 tô ở `5-04` | `5-06`, `5-07` |
| Lặp chính sách tổng quát | **"3 lần giải hệ; 13 lượt" là chi phí, không phải giới hạn** | `5-08` | **không có** | **số vòng, thiếu tổng lượt** |
| Bất đồng bộ | "324 ô" | `5-09` | dòng hiển thị | `5-10` |

---

## E. Ranh giới với Bài 02–03, giả thiết, sự tồn tại của $v_*$

- **Nhắc lại, không định nghĩa lại.** Đạt.
  - `1-02` chỉ nhắc lại hai phương trình, vế trái của phương trình dưới viết $v$, không viết $v_*$. Đây là cách viết đúng.
  - `4-04` phát biểu định lý bằng $q_\pi$; `4-06` ghi $Q_{v_\pi}=q_\pi$.
  - Không trang nào định nghĩa lại MDP, $v_\pi$ hay thứ tự chính sách.
- **Giả thiết.** Đạt. $\gamma<1$, MDP hữu hạn và biết $p$ ở `1-02` và `6-02`; được nhắc ở mỗi mệnh đề. Phản ví dụ $\gamma=1$ ở `2-09`.
- **Sự tồn tại của $v_*$.** Chuỗi `4-10` → `4-11`(c) → `4-12`(1)–(3) → `5-02` "Trực quan." → `5-06`(a) không vòng quanh. Hai chỗ còn ngầm giả thiết điều chưa chứng minh:
  - **E3 (`L04-4-03`)**, chưa sửa từ lần trước. "Cần tìm: tốt nhất trong $2^{324}$" giả thiết đã có một chính sách tất định tối ưu, tức `4-11`(c), hai mươi trang trước khi chứng minh. Sửa: ô "Cần tìm: chính sách tối ưu", thêm một hàng "Ứng viên tất định: $2^{324}$". Số đếm khoảng 33/40 (ước).
  - **E4 (`L04-1-06`).** Câu chữ đã là "Chứng nhận", nhưng ô lớn nhất mỗi cột giá trị vẫn in đậm. Hình ảnh đó dạy "lớn nhất trong bốn chính sách tất định nên tối ưu". Sửa: bỏ in đậm theo cột. Thay chữ "Chứng nhận:" (không có trong danh sách nhãn) bằng "**Nhắc lại:** $\pi_1$ tối ưu, $v_*=(\tfrac72;\tfrac52)$." Số âm tiết giữ nguyên (29/30), và nhãn báo đây là kết quả của Bài 03.

---

## F. Điểm trừ theo tiêu chí và cách sửa

### Ý đồ của mạch
1. **`L04-1-08`: "giải được" làm yếu lý do cần phép lặp cho bài toán 1.**
   - Thay dòng cuối bằng: "Một hệ: $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ phép tính; $2^{324}$ hệ: không khả thi."
   - Để giữ trần, bỏ "của bài thực hành" trong hộp câu hỏi (tiêu đề đã có "CartPole rời rạc hóa"). Khoảng 39/40 (ước), 3 ký hiệu nội dòng.
   - Ở hình `two-problems-deck.svg` (`L04-1-05`), thêm dưới nhãn "thế vào vế phải, lặp" một nhãn "dùng cả khi có max" (5 âm tiết, không tính). Khi đó lý do "một phép lặp cho cả hai bài toán" thấy được ngay trên hình.
2. **`L04-5-08`: không thấy lặp chính sách tổng quát giải giới hạn nào.**
   - Đổi câu nối thành một giới hạn: "Hai đầu: 3 lần giải hệ, hay 13 lần cải thiện." (10 chữ).
   - Thêm trên hình nhãn "chọn mức giữa" ở đoạn giữa trục (không tính). Xem thêm mục 4.

### Hiểu trực quan thuật toán
3. **`L04-5-08`: thiếu các bước của một vòng ở mức giữa.** Trên hình, đổi nhãn trục thành "tham lam, rồi ℓ lượt" (≤ 5 âm tiết). Nhãn này cho đúng thứ tự của ghi chú: chọn tham lam theo $V$ rồi chạy $\ell$ lượt $T_\pi$. Ở điểm $\ell=1$, giữ nhãn "cải thiện + một lượt $T_\pi$". Sinh viên khi đó thấy lặp giá trị là trường hợp $\ell=1$.
4. **`L04-5-08`: kết quả dễ đọc sai.** Hình ghi "13, 7, 5 vòng" mà không ghi số lượt quét. Dưới mỗi điểm, thêm "13 lượt", "14 lượt", "15 lượt" (lấy từ Đọc thêm của ghi chú), và một ngoặc chung "tổng gần bằng". Mọi nhãn ≤ 5 âm tiết, không tính; trang vẫn 30/30.
5. **`L04-5-04`: "$a$ nhỏ nhất đạt max" khác "giữ khi hòa" mà không có lý do.** Thêm chú thích trong `pre` (không tính): "▷ chỉ để trích chính sách; không cần dừng theo chính sách". Câu "Lưu ý:" ở `5-06` sẽ dựa được vào chú thích này.

### Mạch dẫn dắt (gồm các chỗ lệch trình tự)
6. **`L04-4-03`: dùng sự tồn tại chính sách tất định tối ưu trước khi chứng minh** (E3). Đây là chỗ lệch trình tự duy nhất còn lại về sự tồn tại của $v_*$.
7. **Vòng rút gọn của lặp chính sách tổng quát chưa đủ bốn phần** (D): giới hạn, chỗ đổi, kết quả. Sửa theo các mục 2, 3, 4.
8. **`L04-6-05`: giới hạn của lặp giá trị không mở hàng kế.** "Số lượt tăng khi $\gamma\to1$" đúng, nhưng lặp chính sách tổng quát không gỡ giới hạn này (tổng số lượt gần như không đổi). Đổi thành "đánh giá đúng một lượt", vì chính giới hạn này mở trục $\ell$. Ý "$\gamma\to1$" đã có ở `2-10`. Cũng ở hàng "Tổng quát", đổi "$\ell$ lượt $T_\pi$, rồi tham lam" thành "tham lam, rồi $\ell$ lượt $T_\pi$" để khớp ghi chú và hình `5-08`.
9. **Bước 8 của bài toán 1 thiếu ý chệch–phương sai** (`L04-2-08`). Thêm một dòng cài đặt: "Không lấy mẫu: chạy lại cho cùng bảng, phương sai 0." Khoảng 40/40 (ước); nếu cần ngắn hơn: "Không lấy mẫu: phương sai 0." (khoảng 35). Phần chệch đã có ở ngưỡng $\varepsilon$. Dòng này còn chuẩn bị đối lập với phương pháp dùng mẫu, mà không phải nêu tên bài sau.

### Trực quan hóa
10. **`L04-3-04`: lý do lượt tại chỗ co chỉ có bằng chữ.** Không thêm hình được vì trang không hình đã ở 45/50 và trần có hình là 40. Cách sửa trong luật: ở `L04-3-03`, cho cột "sai số" vạch đứt ở mức $\gamma\cdot\tfrac72=\tfrac74$ (tô ô vừa gán dưới vạch), hoặc tô nền hai ô giảm ở mỗi hàng. Khi đó bảng tự kể "mỗi phép gán kéo đúng một ô xuống".
11. **`L04-2-04`: chặn phần dư chưa có hình.** Đây là kết quả trung tâm thứ hai của mạch, nhưng trang đã ở 50/50 nên không thêm hình được. Cách khác là thêm vào hình `error-halving-deck.svg` (`2-09`) một chuỗi vạch "$2\Delta$" cạnh cột sai số, lấy từ cột "chặn" của `2-07`. Chuỗi vạch cho thấy chặn luôn nằm trên sai số thật và trùng khít từ $k=1$. Nhãn "chặn $2\Delta$" có 3 âm tiết, không tính.

### Liên kết ví dụ–toán
12. **`L04-4-03`:** "$\hat p$ từ mẫu" có ký hiệu chưa nhắc; "theo dấu góc" chưa có nghĩa. Đổi ô thành "ước lượng từ mẫu" và "đẩy theo chiều nghiêng: 43,6 bước". Mỗi ô ≤ 6 chữ, khoảng 37/40 (ước) khi gộp với E3.
13. **`L04-2-10`:** hàng "Số lượt" dùng $\Delta(V_k)\le\gamma^k\Delta(V_0)$ mà không có lý do. Thêm vào ô "phần dư cũng co:" (4 âm tiết), khoảng 30/30 (ước).
14. **`L04-5-09`:** "ưu tiên phần dư" dùng phần dư của một ô. Trên hình, đổi nhãn dải thành "ưu tiên ô đổi nhiều" (5 âm tiết). Nhãn này đọc được bằng giá trị trên lưới, không cần khái niệm mới.

### Cân bằng trực giác–chứng minh
- Không có điểm trừ chính. Mỗi kết quả chính đều có trực giác trên xe đua và ý tưởng chứng minh: tính co của $T_\pi$ và $T_*$, chặn phần dư, hội tụ $\gamma^k$, lượt tại chỗ, định lý cải thiện, dừng hữu hạn, ổn định là tối ưu, bất đồng bộ.
- Chỗ còn tinh chỉnh là mục 13.

### Từ lý thuyết đến thuật toán
- Mỗi dòng của bốn listing có chú thích gắn với một tính chất đã nêu. Chỗ còn tinh chỉnh là mục 5.

### Ngoài bảy tiêu chí (nên sửa luôn)
- **Trần ký hiệu nội dòng: `L04-4-04` có 5 > 4** (bảng đo ở mục 4 ghi "inl 5", trong khi ghi chú mục 8.2 nói "mọi trang ≤ 4"). Gộp thành một ký hiệu: "**Ý nghĩa:** chỉ đổi Mát sang chậm ($\tC{\pi_2}$): hiệu thật $(\tfrac83;0)\ge d=(\tfrac43;0)$." Còn 4 ký hiệu, khoảng 35/40.
- **Tên tiếng Anh lần đầu:**
  - "(policy iteration)": đổi câu nối `L04-4-07` thành "Lặp chính sách (policy iteration): đánh giá xen cải thiện." (khoảng 30/40).
  - "(value iteration)": thêm ở `L04-5-01` dòng "**Lặp giá trị** (value iteration): cực đại ngay trong lượt quét." (khoảng 22/30).
  - "lặp chính sách cải biên": hoặc bỏ khỏi mục 1.8, hoặc thay nhãn hàng "Tổng quát" ở `6-05` bằng "Cải biên (modified policy iteration)" (khoảng 59/60, ước). Hàng đó thực chất là quy tắc của lặp chính sách cải biên.
- **`L04-6-08`:** "Bài 05: ước lượng $v_\pi$ …" nêu số hiệu bài sau, trái quyết định đã chốt. Viết: "Tiếp theo: ước lượng $v_\pi$ từ các lượt quan sát, không cần $p$."
- **`L04-5-09`:** có hai khái niệm mới (quy hoạch động bất đồng bộ, lịch cập nhật). Có thể bỏ in đậm "lịch cập nhật", coi nó là một phần của định nghĩa. Chuyển "(update schedule)" sang `5-10`, ở đó còn 0/40 trống, nên phải đo lại.

---

## G. Đề xuất hình

1. **`gpi-loop-deck.svg` (`L04-5-08`).** Giữ vòng $\pi\leftrightarrow V$ bên trái. Trên trục bên phải, nhãn trục "tham lam, rồi ℓ lượt", và bốn điểm:

   | Điểm | Nhãn trên | Nhãn dưới |
   |---|---|---|
   | $\ell=1$ | "$\ell=1$: 13 vòng" | "13 lượt", kèm "cải thiện + một lượt $T_\pi$" |
   | $\ell=2$ | "$\ell=2$: 7 vòng" | "14 lượt" |
   | $\ell=3$ | "$\ell=3$: 5 vòng" | "15 lượt" |
   | giải hệ | "giải hệ: 3 vòng" | "3 lần giải hệ" |

   - Ngoặc dưới ba điểm đầu: "tổng gần bằng".
   - Chân trục: "xe đua, tới $10^{-3}$".
   - Ý chính hình phải mang: tăng $\ell$ thì bớt số lần cải thiện, tổng số lượt quét gần như không đổi.
2. **`two-problems-deck.svg` (`L04-1-05`).** Dưới mũi tên chung, thêm nhãn "dùng cả khi có max".
3. **`error-halving-deck.svg` (`L04-2-09`).** Cạnh mỗi cột sai số thật, thêm vạch ngắn "chặn $2\Delta$": 4; $\tfrac32$; $\tfrac34$; $\tfrac38$; …; $\tfrac3{512}$ (cùng số với `2-07`). Vạch trùng đỉnh cột từ $k=1$.
4. **Bảng chạy tay `L04-3-03`.** Cột "sai số" thêm vạch đứt $\tfrac74=\gamma\cdot\tfrac72$, ô vừa gán tô màu. Mỗi hàng cho thấy đúng một ô xuống dưới vạch.
5. **`schedule-grid-deck.svg` (`L04-5-09`).** Dải thứ ba đổi nhãn thành "ưu tiên ô đổi nhiều". Ở hai bước đầu, ô được chọn là ô có giá trị đổi lớn nhất của bước trước, ghi giá trị mới.

---

## H. Câu hỏi cho tác giả

*Các điểm dưới đây chỉ sửa được bằng cách trái luật cố định, nên không tính vào điểm.*

1. **Ứng dụng của bài toán 1 (`L04-1-07`).** Hàng "bài toán" mới cho thấy cả ba ứng dụng của ghi chú là bài toán chọn chính sách hay ước lượng tham số; không ứng dụng nào là đánh giá một chính sách cho trước. Muốn có ứng dụng đánh giá thì phải thêm nguồn ngoài ghi chú, trái P1 ("nguồn nội dung duy nhất"). Tác giả có chấp nhận trang này phục vụ chung cho lớp bài toán "MDP hữu hạn có mô hình" không? Hay ghi chú §1.2 sẽ thêm một ứng dụng đánh giá?
2. **Mật độ mạch 5.** Ba cải tiến nằm chung một mạch theo luật "một mạch cải tiến cho mỗi bài toán". Vì vậy lặp chính sách tổng quát chỉ có một trang và không có listing tô dòng đổi. Các đề xuất 2–4 đưa chỗ đổi và kết quả lên hình. Nếu tác giả muốn một listing lặp chính sách cải biên tô dòng `ĐÁNH-GIÁ` → "$\ell$ lượt $T_\pi$", thì cần thêm một trang (70 → 71) và bớt thời lượng ở chỗ khác, trong khi 120 phút đã dùng hết.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: các giới hạn của Bài 03 và lý do của từng mạch nay kể lại được từ trang, nhưng mục đích của lặp chính sách tổng quát không rút ra được từ `5-08`, và chữ "giải được" ở `1-08` làm mờ lý do bài toán 1 cần phép lặp. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: năm thuật toán kể được ý tưởng, các bước và lý do, khớp listing và vết chạy; lặp chính sách tổng quát thiếu các bước của một vòng và có kết quả dễ đọc sai (thiếu tổng lượt). |
| Mạch dẫn dắt | 8 | Mốc 8: mạch 2 và mạch 4 đã đúng thứ tự NT-RL-14, nhưng `4-03` dùng sự tồn tại chính sách tất định tối ưu trước khi chứng minh, và vòng rút gọn của lặp chính sách tổng quát thiếu giới hạn, chỗ đổi và kết quả. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mang ý chính ở hầu hết các trang (chuỗi Neumann, lưới lịch, bậc thang, hai cây nhìn trước); còn lượt tại chỗ co (`3-04`) và chặn phần dư (`2-04`) chỉ có chữ hoặc công thức. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có nhãn số hạng và dòng thay số kiểm được; còn $\hat p$ và "theo dấu góc" ở `4-03`, lý do phần dư giảm theo $\gamma^k$ ở `2-10`, và "phần dư" của một ô ở `5-09` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính có trực giác trên xe đua và ý tưởng chứng minh ngay trên trang; chỉ còn tinh chỉnh một dòng lý do ở `2-10`. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của bốn listing có chú thích gắn với một tính chất đã nêu (co, phần dư, định lý cải thiện, giữ khi hòa); chỉ còn dòng phá hòa của `5-04` cần một chú thích. |
