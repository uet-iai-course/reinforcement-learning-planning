# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 13 trang (L04-5-13, L04-5-14, L04-6-00, L04-6-08, L04-6-01, L04-1-04, L04-6-02, L04-6-04, L04-6-05, L04-6-03, L04-6-06, L04-2-09, L04-6-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-6-00). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Phản biện vòng 3: storyboard mạch 6 "Tổng kết", Bài 04

**Phạm vi đọc.** Tôi đọc 9 trang của `storyboard-mach.md` (từ `L04-6-00` đến `L04-6-08`) và toàn bộ `nhan-xet-truoc.md` (phản biện vòng 2). Ở `storyboard-chung.md`, tôi đọc mục 1–2, trong đó có ánh xạ NT-RL-14 ở mục 1.5. Tôi đối chiếu với `ghi-chu.md` ở các chỗ sau: §4.4 (Mệnh đề 04.17, Định lý 04.18), §5.1–5.4 (Mệnh đề 04.21, Hệ quả 04.23, Định nghĩa 04.25, Định lý 04.27), Tóm tắt chương, câu hỏi ôn và phần Đọc thêm (Mệnh đề 04.30, mục γ = 1).

Các tệp không có mục 4 (số đếm), cũng không có mục từng trang của các mạch 1–5. Vì vậy mọi số âm tiết dưới đây là ước lượng, và tôi chỉ kiểm được các trang ngoài mạch 6 qua bảng 1.5.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và mô tả hình `anchor-chain-summary.svg`.*

### 1.1 Ý đồ

Bài hỏi: khi biết hàm động lực $p$, phép lặp nào tính được giá trị của một chính sách, và phép lặp nào tìm được chính sách tối ưu? Mạch Tổng kết dựng lại chuỗi năm khối. Mỗi khối có một thẻ bảo đảm, và trên mũi tên sang khối kế có một thẻ giới hạn, nên tôi kể được lý do của từng khối:
- giải hệ tốn $n^3$, nên có đánh giá lặp;
- đánh giá lặp đọc giá trị cũ, nên có cập nhật tại chỗ;
- công cụ đánh giá muốn tìm $\pi$ thì phải liệt kê, nên có lặp chính sách;
- lặp chính sách phải đánh giá tới hội tụ, nên có lặp giá trị và các biến thể;
- mọi phép lặp đọc $p$ ở mỗi bước, và bài dừng ở đó.

Sau đó mạch trả lời câu hỏi kèm điều kiện, gom kết quả và phương pháp vào bảng, rồi kết thúc bằng câu hỏi tự kiểm tra, bài tập và tài liệu. So với vòng trước, phần "vì sao cần" giờ **kể lại được trọn** từ hình `L04-6-01`. Còn một chỗ phải đoán: thẻ "tối ưu; $v_*$ là nghiệm" là nghiệm của phương trình nào (**không rút ra được từ trang chiếu, `L04-6-01`**).

### 1.2 Từng phương pháp

**Đánh giá chính sách lặp**
- Ý tưởng: lặp "lượt đánh giá" trên hai bảng cho tới khi phần dư không quá ngưỡng.
- Từng bước: tính bảng mới từ bảng cũ ở mọi trạng thái, đo mức đổi lớn nhất, dừng khi mức đổi không quá $\eta$.
- Vì sao đúng: một lượt kéo hai bảng lại gần nhau theo hệ số $\gamma$ (`6-03`, hàng 1), và phần dư chặn sai số theo $\eta/(1-\gamma)$ (`6-04`). Kể được.
- Khác cách trước: không giải hệ (thẻ khối 1).

**Cập nhật tại chỗ**
- Một bảng, ghi đè theo thứ tự; cùng giới hạn $v_\pi$, cùng hệ số co. Kể được: hàng 1 ghi "hai bảng", hàng 2 ghi "một bảng".
- Vai trò của thứ tự quét (đổi tốc độ, không đổi giới hạn): **không rút ra được từ trang chiếu (`L04-6-04`)**. Chữ "thứ tự" chỉ có ở cột "Dữ liệu dùng".

**Lặp chính sách**
- Đánh giá chính sách hiện có, rồi chọn tham lam. Dừng khi chính sách ổn định, và chính sách ổn định thì tối ưu.
- "Giữ khi hòa" là giữ gì: phải đoán (`6-02`).
- Dừng sau hữu hạn vòng, và vì sao dừng (hữu hạn chính sách tất định, mỗi vòng chưa dừng tăng giá trị): **không rút ra được (`L04-6-02`, `L04-6-03`)**. Hàng 3 của `6-03` chỉ cho biết giá trị không giảm.
- Vì sao chính sách ổn định cho $v_\pi=T_*v_\pi$: phải đoán (`6-03`, hàng 4).
- Phương trình tối ưu có nghiệm *nhờ* lặp chính sách dừng: **không rút ra được (`L04-6-03`)**. Trang chỉ ghi "có nghiệm" và không nối nó với việc thuật toán dừng.

**Lặp giá trị**
- Một lượt "cực đại nhìn trước" thay cho một lượt đánh giá. Dừng khi phần dư không quá $\eta$, khi đó sai số không quá $\eta/(1-\gamma)$ (`6-05`). Kể được.
- `6-02` lại ghi "đạt ngưỡng: sai số $\le\varepsilon$". Ngưỡng nào và $\varepsilon$ là gì: **không rút ra được (`L04-6-02`)**. Sinh viên có thể nghĩ ngưỡng nào cũng cho sai số $\le\varepsilon$.
- "Chính sách trích chưa chứng nhận": chưa chứng nhận điều gì (tối ưu) thì phải đoán.

**Lặp chính sách tổng quát**
- $\ell$ lượt đánh giá rồi tham lam. Giới hạn của hàng trên ("một lượt đánh giá") cùng giới hạn của lặp chính sách ("đánh giá tới hội tụ") cho thấy đây là mức ở giữa. Kể được, nhưng phải lật lại `6-04`.
- $\ell$ là gì, và "$\ell=1$, $\ell\to\infty$" ứng với thuật toán nào: **không rút ra được (`L04-6-05`)**.

**Quy hoạch động bất đồng bộ**
- Mỗi bước cập nhật một trạng thái theo lịch; nếu mọi trạng thái được cập nhật vô hạn lần thì hội tụ. Ra đời vì lượt quét phải đi qua mọi trạng thái. Kể được.
- Hội tụ về đâu ($v_*$ hay $v_\pi$, tùy toán tử): phải đoán (`6-02`, `6-05`).

### 1.3 Từng công thức chính

- **Hàng 1, $\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$.** Kể được: $\lVert\cdot\rVert_\infty$ là "lệch lớn nhất" (đầu cột), $T_\pi$ là "lượt đánh giá" (cột Kết quả), $U$, $V$ là hai bảng.
- **Hàng 2, chặn phần dư.** Kể được: tử số là mức đổi sau một lượt, mẫu số $1-\gamma$ phóng đại chặn. Dòng (2) dùng $\Delta_\pi(V)$, một ký hiệu không được nối với $\lVert T_\pi V-V\rVert_\infty$ của hàng 2: phải đoán.
- **Hàng 3, $v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$.** Số hạng giữa là "lợi một bước". Kể được. Dòng (3) dùng $d$ và $P_{\pi'}$: **không rút ra được (`L04-6-03`)**.
- **Hàng 4, $v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$.** Đọc được hướng suy luận. Không thấy vì sao "ổn định" cho vế trái, cũng không thấy chính sách ổn định có được từ đâu (lặp chính sách dừng).
- **Hàng 5, $T_*$ co.** "Lượt cực đại" cho nghĩa của $T_*$. Dòng ý chứng minh "hàng 1, 5 lấy trung bình rồi nhân $\gamma$" làm tôi tưởng chứng minh của $T_\pi$ dùng lại được nguyên vẹn. Bước so hai cực đại không có: **ý chứng minh sai lệch (`L04-6-03`)**.
- **Dòng (5).** Dòng này dùng ngầm $v_*=T_*v_*$ từ hàng 4, nhưng không dẫn "(4)". Thứ tự "hàng 4 cấp điểm bất động cho hàng 5" vẫn phải đoán.
- **Ô bảo đảm "phần dư $\le\eta$: sai số $\le\eta/(1-\gamma)$" (`6-04`, `6-05`).** Kể được, khớp hàng 2.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất vòng 2 | Trạng thái | Đánh giá |
|---|---|---|
| `6-01`: bộ thẻ mới ("giải hệ $n^3$", "tìm π: liệt kê", "tối ưu; $v_*$ là nghiệm", "hội tụ về …") | **Đã làm đủ** | Tốt nhất vòng này: hình tự kể được vì sao có khối kế. Còn "là nghiệm" chưa nói phương trình nào. |
| `6-02`: mục 1, 4 thêm kết luận | Đã làm | Mục 1 tốt. Mục 4 có "hội tụ" nhưng không nói về đâu. |
| `6-02`: "giữ hành động cũ khi hòa"; "sau hữu hạn vòng; phương trình tối ưu có nghiệm" | **Không làm** | Vẫn là "giữ khi hòa"; thiếu ý dừng hữu hạn và sự tồn tại nghiệm. |
| `6-02`: "bảng gần $v_*$ trong sai số cho phép" | Làm khác | Thành "sai số $\le\varepsilon$" mà không có ngưỡng $(1-\gamma)\varepsilon$, nên quay lại đúng lỗi vòng 2 đã sửa ở `6-04`. |
| `6-02`: chuyển dòng "Giả thiết:" sang `6-01` nếu vượt trần | Không làm, thay bằng nhãn "biết $p$, $\gamma<1$" trên khối 1 | Chấp nhận được, nhưng `6-02` đang ở sát trần 60 (ước khoảng 60). |
| `6-03`: cụm Kết quả có nghĩa; hàng 4 viết bằng $T_*$ | Đã làm phần lớn | Hàng 4 dùng $T_*$: tốt. Hàng 3 viết "≤" thay cho chữ, trái văn phong. Hàng 4 vẫn ghi "có nghiệm". |
| `6-03`: ý chứng minh, cho thấy hàng 4 cấp điểm bất động cho hàng 5 | **Đã thêm** dòng "Ý chứng minh:" và bốn dòng hiển thị | Có tiến bộ, nhưng: nhãn không thuộc danh sách; gợi ý cho hàng 5 sai lệch; $d$, $P_{\pi'}$, $\Delta_\pi$ chưa có nghĩa; (5) không dẫn (4). |
| `6-03`: thêm mục tiêu 4 | Không làm | Tinh chỉnh. |
| `6-04`/`6-05`: chặn $\eta/(1-\gamma)$; giới hạn lặp giá trị "một lượt đánh giá"; tại chỗ "một bảng, ghi đè"; "cùng hệ số co" | Đã làm | Tốt. |
| `6-04`: giới hạn hàng tại chỗ khớp thẻ mới của `6-01` | Không làm | Ô vẫn là "chỉ cho $v_\pi$", lệch với thẻ "tìm π: liệt kê" của `6-01`. |
| `6-05`: dải trục "lượng đánh giá mỗi vòng"; hàng lặp chính sách mờ ở đầu trang | Không làm | Vì vậy "$\ell=1$, $\ell\to\infty$" vẫn phải đoán. |
| `6-05`: viền quanh $p$ ở cột Dữ liệu | Làm khác ($\boldsymbol p$) | Chữ đậm dễ đọc thành vector hay ma trận; xem mục 4. |
| `6-06`: câu 2 rõ chặn của gì; câu 3 bỏ $\gamma<1$; sửa dòng Liên kết | Đã làm | Tốt. |
| `6-07`: dòng chú chữ in đậm | Đã làm | Câu "In đậm: …" đọc như một nhãn ngoài danh sách. |
| `6-08`: không nêu số hiệu bài sau | Đã làm ("Tiếp theo: …") | Đúng NT-RL-17, nhưng "Tiếp theo:" cũng là nhãn ngoài danh sách. |
| Ngoài mạch: ứng dụng có nguồn cho bài toán 2 (`L04-4-03`) | **Không làm** | Bảng 1.5 vẫn ghi "CartPole rời rạc hóa, notebook". |

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1 | Bài toán 2 | Nhận xét |
|---|---|---|---|
| Giới hạn Bài 03 | Mạch 1: giải hệ $\tfrac23n^3$; chứng nhận một ứng viên; sự tồn tại nghiệm chưa chứng minh. Liên kết 1 → 2 nêu phép $\max$ phi tuyến. | như trái | Đạt. |
| 1–2 bài toán, ví dụ | `1-05`, `1-06` (xe đua) | `4-01`, `4-02` | Đạt, một ví dụ chung. |
| 3 ứng dụng có nguồn | `1-07` (ba nguồn) | `4-03`: chỉ có notebook | **Lệch, vòng thứ hai liên tiếp.** Ba ứng dụng của `1-07` (Golabi 1982, Rust 1987, Simão 2009) đều là bài toán tìm chính sách nhưng gắn với bài toán 1. |
| 4 tính chất → 5 ý tưởng có cập nhật tính tay | `2-01`–`2-04` → `2-05` | `4-04`, `4-05` → `4-06` | Đạt. |
| 6 listing → chạy tay | `2-06`, `2-07` | `4-07`, `4-08` | Đạt. |
| 7 cài đặt | `2-08` | `4-09` | Đạt. |
| 8 hội tụ, chi phí | `2-09`, `2-10` | `4-10`–`4-13` | Đạt. |
| 9 cải tiến rút gọn, giới hạn có số | mạch 3 (mở bằng $V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$) | mạch 5 (mở bằng 9 lượt) | Đạt theo bảng liên kết. Con số mở `5-08`, `5-09` không kiểm được từ các tệp được cấp. |
| 10 câu hỏi, bài tập; bài tổng hợp có lời giải ở cuối | `2-11`, `2-12`; `3-06`, `3-07` | `4-14`, `4-15`; `5-11`–`5-14` | Đạt. Mạch 6 có "Câu hỏi:" ở `6-06`. |
| Ranh giới, $v_*$ | Không định nghĩa lại khái niệm Bài 02–03 | `6-03`: hàng 4 đứng trước hàng 5 | Thứ tự đúng. Nhưng trên mặt trang mạch 6, sự tồn tại nghiệm chưa được nối với việc lặp chính sách dừng (mục 4, `6-03`). |
| Giả thiết | `6-02`: MDP hữu hạn, $\gamma<1$, biết $p$ | | Đạt. |

---

## 4. Nhận xét và đề xuất theo trang

### `L04-6-00` Tiêu đề mạch
Đúng NT-RL-18. Không góp ý.

### `L04-6-01` Vấn đề trung tâm
**Điểm trừ, Ý đồ của mạch.** Thẻ "tối ưu; $v_*$ là nghiệm" không nói nghiệm của phương trình nào. Đây là chỗ đóng giới hạn thứ hai mà Bài 03 để lại.

**Đề xuất (chỉ đổi chữ, giữ bố cục):**
- Thẻ bảo đảm khối 4: "tối ưu; $v_*=T_*v_*$". Thẻ có 2 âm tiết và một công thức, trùng công thức hàng 4 của `6-03`, và là điểm bất động mà hàng 5 dùng.
- Theo TB32, sơ đồ neo cuối phải là chuỗi bài toán → thuật toán chính → cải tiến. Hình hiện chỉ có ngoặc "bài toán 1/2". Thêm dưới khối 2 và khối 4 thẻ "thuật toán chính", dưới khối 3 và khối 5 thẻ "cải tiến", như ở `L04-1-04`. Mỗi nhãn ≤ 5 âm tiết, nên không vào số đếm.
- Đánh số 2–5 trong vòng tròn màu ở góc mỗi khối. Các trang sau dùng lại số này (xem `6-02`, `6-04`).
- Nếu chuyển dòng "Giả thiết:" từ `6-02` lên đây, ngay dưới hộp "Câu hỏi:", thì bỏ nhãn "biết $p$, $\gamma<1$" trên khối 1 để khỏi lặp. Trang ước còn khoảng 35 âm tiết.

### `L04-6-02` Trả lời câu hỏi trung tâm
**Điểm trừ**
1. **Trả lời câu hỏi trung tâm.** Mục 3 "đạt ngưỡng: sai số $\le\varepsilon$" thiếu điều kiện ngưỡng $(1-\gamma)\varepsilon$. Mục này còn mâu thuẫn bề ngoài với ô "sai số $\le\eta/(1-\gamma)$" của `6-05`, và $\varepsilon$ chưa có nghĩa trên trang.
2. **Trả lời câu hỏi trung tâm.** Mục 2 thiếu "sau hữu hạn vòng" và vẫn ghi "giữ khi hòa". Mục 4 "hội tụ" không có đích.
3. **Văn phong.** Mục 3 ghi "chưa chứng nhận" nhưng không nói chứng nhận điều gì.

**Đề xuất mặt trang** (dòng "Giả thiết:" lên `6-01`; 4 công thức nội dòng):
1. "Đánh giá lặp, cả tại chỗ: hội tụ về $v_\pi$."
2. "Lặp chính sách, đánh giá chính xác, giữ hành động cũ khi hòa: tối ưu sau hữu hạn vòng."
3. "Lặp giá trị, ngưỡng $(1-\gamma)\varepsilon$: bảng cách $v_*$ không quá $\varepsilon$; chính sách trích chưa chứng nhận tối ưu."
4. "Bất đồng bộ: mọi trạng thái cập nhật vô hạn lần thì hội tụ."

Ước khoảng 60 âm tiết; cần đo lại bằng `dem_mat_do.py`.

**Trực quan.** Đặt ở đầu mỗi mục vòng tròn số 2–5 cùng màu với khối của `6-01`. Sinh viên khi đó thấy ngay mỗi câu trả lời ứng với khối nào và với nửa nào của câu hỏi.

### `L04-6-03` Kết quả chính
**Điểm trừ**
1. **Văn phong.** Nhãn "Ý chứng minh:" không có trong danh sách nhãn. Dùng "Ý tưởng chứng minh.".
2. **Cân bằng trực giác–chứng minh (gây hiểu sai).** Câu "hàng 1, 5 lấy trung bình rồi nhân $\gamma$" bỏ mất bước then chốt của hàng 5, là bất đẳng thức hai cực đại (Mệnh đề 04.21(a)). Ghi chú nói rõ rằng chứng minh của $T_\pi$ qua $P_\pi$ không dùng lại được cho $T_*$.
3. **Cân bằng trực giác–chứng minh và ranh giới $v_*$.**
   - Hàng 4 chỉ cho "nếu $v_\pi$ là điểm bất động của $T_*$ thì $v_\pi=v_*$". Bước "có một chính sách ổn định, vì lặp chính sách dừng sau hữu hạn vòng" (Mệnh đề 04.17, Định lý 04.18(c)) không có trên trang, nên "có nghiệm" chưa được chứng minh trên mặt trang.
   - Dòng (5) dùng $T_*v_*=v_*$ nhưng không dẫn (4).
4. **Liên kết ví dụ–toán.** $d$, $P_{\pi'}$ ở dòng (3) và $\Delta_\pi(V)$ ở dòng (2) chưa có nghĩa trên trang. Vì sao "ổn định" cho $v_\pi=T_*v_\pi$ cũng phải đoán.
5. **Văn phong.** Ô "Lợi một bước ≤ lợi thật" thay chữ bằng ký hiệu. Viết "Lợi một bước chặn dưới lợi thật".

**Đề xuất**
- Cột Kết quả, hàng 4: "Ổn định thì tối ưu; phương trình tối ưu có nghiệm".
- Sửa các dòng hiển thị (không thêm chữ):
  - (2): viết $\lVert T_\pi V-V\rVert_\infty$ thay cho $\Delta_\pi(V)$.
  - (3): viết $T_{\pi'}v_\pi-v_\pi$ thay cho $d$.
  - (4): mở đầu bằng $v_\pi=T_\pi v_\pi=T_*v_\pi$, để thấy "ổn định" là đẳng thức thứ hai.
  - (5): tách thành (5a) $\lvert\max f-\max g\rvert\le\max\lvert f-g\rvert$ và (5b) $\lVert U-v_*\rVert_\infty=\lVert T_*U-T_*v_*\rVert_\infty\le\gamma\lVert U-v_*\rVert_\infty$, có chỉ dẫn "(4)" ở đẳng thức giữa.
- Dòng chữ: "**Ý tưởng chứng minh.** Hàng 1: trung bình theo $p$ rồi nhân $\gamma$; hàng 5 thêm so hai cực đại; hàng 4 dùng chính sách ổn định mà lặp chính sách trả sau hữu hạn vòng."
- **Mật độ.** Theo ước lượng của tôi, bảng năm hàng cộng đầu cột và dòng ý chứng minh đã khoảng 70 âm tiết, vượt trần 60. Trang cũng quá dày với sinh viên: năm công thức trong bảng cộng bốn dòng chứng minh. Đề xuất tách thành trang mới ngay sau, **"Ý tưởng chứng minh: năm kết quả"** (trần 40 vì có hình). Deck lên 71 trang, vẫn dưới trần 72. Thời lượng: `6-03` từ 2 xuống 1,5 phút, trang mới 1,5, `6-06` từ 2 xuống 1,5, `6-07` từ 1 xuống 0,5. Mạch vẫn 12 phút.
  - **Hình của trang mới:**
    - Đồ thị năm nút xếp hai cột, nhãn là năm cụm Kết quả: "co hai bảng", "phần dư chặn sai số", "lợi một bước", "ổn định thì tối ưu", "cực đại co".
    - Mũi tên 1 → 2, nhãn "co ⇒ chặn"; 3 → 4.
    - Một nút nét đứt "lặp chính sách dừng" có mũi tên vào nút 4.
    - Mũi tên 4 → 5 nhãn "điểm bất động $v_*$", tô nền vàng (phần then chốt).
    - Bên phải, các dòng (2)–(5b) đặt ngang hàng nút tương ứng, hiện dần theo nút.
  - Hình cho sinh viên thấy không bước nào giả thiết trước $v_*$ tồn tại. Nếu tác giả không muốn thêm trang thì giữ trên `6-03`, nhưng phải sửa nhãn và dòng cho hàng 5, rồi đo lại.

### `L04-6-04`, `L04-6-05` Phương pháp, bảo đảm và giới hạn
**Điểm trừ**
1. **Bảng phương pháp và giới hạn (Mạch dẫn dắt).** Giới hạn hàng tại chỗ "chỉ cho $v_\pi$" lệch với thẻ "tìm π: liệt kê" của `6-01`, và không nói vì sao phải có lặp chính sách. Sửa thành "tìm $\pi$: liệt kê".
2. **Liên kết ví dụ–toán.** Ở `6-05`, $\ell$ chưa có nghĩa. "$\ell=1$, $\ell\to\infty$: đã chứng minh" không nói hai đầu là thuật toán nào.
3. **Mạch dẫn dắt.** Giới hạn "đánh giá tới hội tụ" nằm ở cuối `6-04`, còn hàng nó mở nằm ở đầu `6-05`, và hàng tổng quát cần cả hai giới hạn.

**Đề xuất**
- **Dải trên bảng `6-05`** (lấy nửa phải `gpi-loop-deck.svg`):
  - trục ngang "đánh giá mỗi vòng";
  - ba chấm: "một lượt", "$\ell$ lượt", "tới hội tụ";
  - dưới mỗi chấm một nhãn: "lặp giá trị", "tổng quát", "lặp chính sách";
  - hai đầu chấm đặc, chấm giữa rỗng.

  Nhãn ≤ 5 âm tiết, trần 60 vẫn giữ. Dải cho $\ell$ một nghĩa và chỉ ra "hai đầu".
- Đầu `6-05`, nhắc lại hàng "Lặp chính sách" bằng chữ mờ, chỉ giữ ô Giới hạn.
- Trong cột Giới hạn, vẽ mũi tên nhỏ từ mỗi ô xuống ô Phương pháp của hàng dưới. Mũi tên biến chú thích "mỗi giới hạn mở hàng dưới nó" thành hình. Thêm vòng tròn số 2–5 ở cột Phương pháp, khớp `6-01`.
- $\boldsymbol p$ chữ đậm dễ đọc thành một đối tượng khác. Giữ $p$ thường và tô viền cả cột "Dữ liệu dùng" ở hai trang, để thấy cột chung "mỗi bước đọc $p$".
- Đo lại `6-04`: tôi ước khoảng 70 âm tiết, cao hơn con số mà phép đo 97 âm tiết cho bảng sáu hàng gợi ý. Nếu vượt, rút "đánh giá, rồi tham lam" thành "đánh giá rồi tham lam".

### `L04-6-06` Câu hỏi tự kiểm tra
- Câu 1 kiểm sự phân biệt hai nhãn. Câu 2 vận dụng chặn $\eta/(1-\gamma)$ với số mới. Câu 3 kiểm giả thiết $\gamma<1$. Đạt đủ khái niệm và vận dụng.
- Tinh chỉnh câu 3: vế "giả thiết nào hỏng?" tự trả lời được từ đề. Viết "Lượt luôn kết thúc, $\gamma=1$: hàng nào của bảng kết quả còn dùng được? Phần dư nhỏ còn chặn sai số không?" Câu này buộc đọc cột giả thiết. Đáp án theo ghi chú: không hàng nào áp trực tiếp, và thừa số $1/(1-\gamma)$ không xác định.
- Tùy chọn, nếu còn số đếm: thêm câu kiểm giả thiết "biết $p$" (ví dụ $p$ ước lượng từ mẫu thì nhãn "ổn định" chứng nhận điều gì). Chỉ thêm khi mặt trang đã có câu "bảo đảm thuộc MDP mà $p$ mô tả".

### `L04-6-07` Bài tập về nhà
**Văn phong.** "In đậm: nên làm trước." đọc như một nhãn ngoài danh sách. Viết "Bài in đậm nên làm trước."

### `L04-6-08` Tài liệu tham khảo
**Văn phong.** "Tiếp theo:" là nhãn ngoài danh sách. Viết "Bước tiếp theo ước lượng $v_\pi$ từ các lượt quan sát, không cần $p$." Câu này vẫn đúng NT-RL-17.

### Ngoài mạch 6 (Mạch dẫn dắt)
`L04-4-03` vẫn thiếu ứng dụng có nguồn cho bài toán 2. Cách sửa trong luật: chuyển một ứng dụng của `1-07` sang `4-03` kèm dòng nguồn, ví dụ "Rust (1987): chính sách thay động cơ xe buýt". Giữ CartPole làm tình huống thực hành. Nếu `1-07` còn hai ứng dụng thì vẫn đủ cho bài toán 1.

---

## 5. Câu hỏi cho tác giả

1. Luật "≤ 4 ký hiệu nội dòng mỗi trang" có áp cho ô bảng không? Cột "Công thức" bắt buộc của `6-03` và các cột ký hiệu ở `6-04`, `6-05` vượt xa con số 4. Tôi không trừ điểm, vì muốn sửa thì phải bỏ một cột bắt buộc.
2. `order_check.py` đòi mỗi trang chỉ mang một số bài toán. Nếu cho phép `L04-1-07` mang cả hai số, lệch ở bước 3 sửa được mà không phải dời ứng dụng sang `4-03`.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: hình `6-01` giờ kể trọn vì sao có từng khối, nhưng mục Kể lại còn chỗ phải đoán ("là nghiệm" của gì, $\ell$, "chưa chứng nhận" điều gì). |
| Trả lời câu hỏi trung tâm | 8,5 | Mốc 8, cộng 0,5: có giả thiết chung và kết luận cho bốn mục, còn mục 3 thiếu điều kiện ngưỡng $(1-\gamma)\varepsilon$, mục 2 thiếu "sau hữu hạn vòng", mục 4 thiếu đích hội tụ. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự trong mạch trơn, còn giới hạn hàng tại chỗ lệch thẻ `6-01`, chỗ ngắt `6-04`/`6-05` thiếu nối, và `4-03` vẫn thiếu ứng dụng có nguồn. |
| Bảng phương pháp và giới hạn | 8,5 | Mốc 8, cộng 0,5: đủ sáu hàng, bốn cột và cột giới hạn, mỗi giới hạn mở hàng dưới, trừ ô "chỉ cho $v_\pi$" không dẫn tới lặp chính sách và ô bảo đảm hàng tổng quát còn phải đoán. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $\lVert\cdot\rVert_\infty$, phần dư, $T_\pi$, $T_*$, $\eta$ đã có nghĩa, còn $d$, $P_{\pi'}$, $\Delta_\pi$, $\ell$, $\varepsilon$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mỗi kết quả giờ có cụm trực giác và một dòng chứng minh, còn hàng 5 có gợi ý sai lệch và hàng 4 thiếu bước "lặp chính sách dừng" cho sự tồn tại nghiệm. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu phân biệt hai nhãn, câu vận dụng chặn với số mới và câu bỏ giả thiết $\gamma<1$; góp ý còn lại chỉ là tinh chỉnh cách hỏi câu 3. |
