# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 13 trang (L04-5-13, L04-5-14, L04-6-00, L04-6-08, L04-6-01, L04-1-04, L04-6-02, L04-6-04, L04-6-05, L04-6-03, L04-6-06, L04-2-09, L04-6-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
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
# Phản biện vòng 2: storyboard mạch 6 "Tổng kết", Bài 04

**Phạm vi đọc.** Tôi đã đọc `storyboard-mach.md` (9 trang, từ `L04-6-00` đến `L04-6-08`) và `nhan-xet-truoc.md`. Từ `storyboard-chung.md`, tôi đọc mục 1–2, gồm bảng ánh xạ 1.5, bản đồ mạch và các liên kết. Tôi đối chiếu với `ghi-chu.md` ở các chỗ: Mệnh đề 04.3, 04.11, 04.17, 04.21; Hệ quả 04.7, 04.23; Định lý 04.14, 04.18, 04.27; Định nghĩa 04.25; Tóm tắt chương và phần Đọc thêm.

Mục 4 (số đếm) không có trong các tệp, nên mọi số âm tiết dưới đây là ước lượng.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" của `L04-6-00`…`L04-6-08` và mô tả hình `anchor-chain-summary.svg`.*

### 1.1 Ý đồ của phần này

Câu hỏi của bài: khi biết hàm động lực $p$, phép lặp nào tính được giá trị của một chính sách, và phép lặp nào tìm được chính sách tối ưu?

Mạch này đặt lại chuỗi năm khối. Mỗi khối có một thẻ bảo đảm và một thẻ giới hạn, và thẻ giới hạn đặt trên mũi tên sang khối kế. Nhờ vậy sinh viên đọc được vì sao có khối tiếp theo:
- giải hệ và liệt kê thì đắt, nên có đánh giá lặp;
- đánh giá lặp đọc giá trị cũ, nên có cập nhật tại chỗ;
- tại chỗ chỉ cho $v_\pi$, nên có lặp chính sách;
- lặp chính sách đánh giá tới hội tụ, nên có lặp giá trị và các biến thể;
- cuối cùng, mọi thuật toán đều đọc $p$ ở mỗi bước. Đó là chỗ bài dừng lại.

Sau đó mạch trả lời câu hỏi kèm giả thiết (MDP hữu hạn, $\gamma<1$, biết $p$), gom kết quả và phương pháp vào bảng, rồi kết thúc bằng câu hỏi tự kiểm tra, bài tập và tài liệu.

So với vòng trước, phần "vì sao cần từng khối" giờ đã **rút ra được** từ hình `L04-6-01`. Còn ba chỗ phải đoán:
- Thẻ "giải hệ, liệt kê" đặt trên mũi tên 1 → 2. Đánh giá lặp chỉ thay phép giải hệ, không tránh được phép liệt kê, nên một nửa thẻ không khớp với khối nó mở.
- Thẻ "chỉ cho $v_\pi$" đọc được là "chỉ tính được $v_\pi$", nhưng không nói vì sao điều đó buộc phải có khối 4 (muốn tìm chính sách tốt nhất mà chỉ có công cụ đánh giá thì phải liệt kê).
- Thẻ "tối ưu; có nghiệm": **không rút ra được từ trang chiếu (`L04-6-01`)** nghiệm của cái gì.

### 1.2 Từng phương pháp

**Đánh giá chính sách lặp**
- Ý tưởng, kể được: lặp phép $T_\pi$ trên hai bảng cho tới khi phần dư dưới ngưỡng.
- Các bước, kể được: tính bảng mới từ bảng cũ ở mọi trạng thái, đo phần dư, dừng khi phần dư không quá $\eta$.
- Vì sao đúng, kể được: một lượt kéo hai bảng lại gần nhau (`L04-6-03`, hàng 1), và phần dư chặn sai số (hàng 2).
- $T_\pi$ tính gì (trung bình theo $\pi$ của phần thưởng cộng $\gamma$ nhân giá trị trạng thái kế): **không rút ra được từ trang chiếu (`L04-6-03`, `L04-6-04`)**, vì chỉ có ký hiệu.
- $\eta$ liên hệ với $\varepsilon$ thế nào: **không rút ra được (`L04-6-04`)**. Ô "$\Delta\le\eta$: sai số $\le\varepsilon$" khiến sinh viên tưởng ngưỡng nào cũng cho sai số $\le\varepsilon$. Đây đúng là hiểu nhầm mà câu 2 ở `L04-6-06` muốn kiểm.
- Khác cách trước: không giải hệ. Kể được từ thẻ giới hạn của khối 1.

**Cập nhật tại chỗ**
- Ý tưởng, kể được: ghi đè theo thứ tự quét, dùng ngay giá trị vừa ghi. Cùng $v_\pi$, cùng hệ số.
- Được gì so với đánh giá đồng bộ (một bảng thay hai bảng; thứ tự quét đổi tốc độ): **không rút ra được (`L04-6-04`)**. Hàng 1 ghi "hai bảng", hàng 2 không ghi "một bảng". Bảo đảm lại "cùng" ở mọi mặt, nên sinh viên không thấy lý do dùng cách này.
- "cùng hệ số" là hệ số gì (hệ số co $\gamma$): phải đoán.

**Lặp chính sách**
- Ý tưởng, kể được: đánh giá chính sách hiện có, rồi chọn tham lam. Dừng khi chính sách ổn định, và chính sách ổn định thì tối ưu.
- Điều kiện, kể được một phần từ `L04-6-02`: "đánh giá chính xác, giữ khi hòa". "Giữ khi hòa" là giữ gì (hành động cũ) thì phải đoán.
- Tham lam theo gì (giá trị nhìn trước $Q_{v_\pi}$): **không rút ra được (`L04-6-03`, `L04-6-04`)**.
- Vì sao dừng sau hữu hạn vòng: **không rút ra được (`L04-6-02`)**. Lý do là có hữu hạn chính sách tất định và không chính sách nào lặp lại.
- Lặp chính sách chứng minh luôn rằng phương trình tối ưu có nghiệm: chỉ có cụm "có nghiệm" (`L04-6-01`, `L04-6-03`). **Nghiệm của phương trình nào thì không rút ra được.**
- Khác cách trước: tìm chính sách, không chỉ đánh giá. Mũi tên "bước đánh giá" từ khối 2 sang khối 4 cho thấy lặp chính sách dùng đánh giá làm bước con. Kể được.

**Lặp giá trị**
- Ý tưởng: $V\leftarrow T_*V$; dừng khi phần dư tối ưu dưới ngưỡng; bảng có sai số $\le\varepsilon$; chính sách trích chưa được chứng nhận. Kể được.
- $T_*$ làm gì (lấy cực đại của giá trị nhìn trước), và vì sao lặp giá trị tránh được việc "đánh giá tới hội tụ" (cải thiện ngay trong mỗi lượt): **không rút ra được (`L04-6-05`)**.

**Lặp chính sách tổng quát**
- Ý tưởng, kể được: $\ell$ lượt $T_\pi$ rồi chọn tham lam.
- "Hai đầu đã chứng minh" là hai đầu nào ($\ell=1$ là lặp giá trị, đánh giá tới hội tụ là lặp chính sách): **không rút ra được (`L04-6-05`)**.
- Vì sao cần nó: giới hạn của hàng trên, "số lượt tăng khi $\gamma\to1$", **không dẫn tới** cách làm này (xem mục 4, `L04-6-05`).

**Quy hoạch động bất đồng bộ**
- Kể được đủ: mỗi bước cập nhật một trạng thái theo lịch; nếu mọi trạng thái được cập nhật vô hạn lần thì hội tụ.
- Vì sao cần: lượt quét phải đi qua mọi trạng thái, mà đó là giới hạn của hàng trên.
- Giới hạn còn lại: mỗi bước đọc $p$.

### 1.3 Từng công thức chính

- **$\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$** (`L04-6-03`, hàng 1)
  - $U$, $V$ là hai bảng bất kỳ; sau một lượt, khoảng cách giữa chúng nhỏ đi ít nhất $\gamma$ lần. Kể được nhờ cụm "co hai bảng".
  - $\lVert\cdot\rVert_\infty$ là chênh lệch lớn nhất theo trạng thái: **không rút ra được (`L04-6-03`)**.
- **$\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$** (hàng 2)
  - Tử số là mức thay đổi sau một lượt, đo được ngay từ bảng. Kể được: vòng này đã viết rõ phần dư.
  - Mẫu $1-\gamma$ phóng đại chặn khi $\gamma$ gần 1. Đoán được nhờ ô "số lượt tăng khi $\gamma\to1$".
  - Ở `L04-6-04`, ký hiệu $\Delta$ không được nối với "phần dư" này.
- **$v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$** (hàng 3)
  - Cụm "tham lam không giảm giá trị" chỉ giải nghĩa phần $\ge0$.
  - Số hạng giữa là phần lợi khi đi một bước theo $\pi'$ rồi tiếp tục theo $\pi$, và nó chặn dưới phần lợi thật: **không rút ra được (`L04-6-03`)**.
- **$v_\pi=\max_aQ_{v_\pi}(\cdot,a)\Rightarrow v_\pi=v_*$** (hàng 4)
  - $Q_{v_\pi}$ là giá trị nhìn trước một bước; vế trái là phương trình tối ưu viết cho $v_\pi$: **không rút ra được (`L04-6-03`)**.
- **$\lVert T_*U-T_*V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$** (hàng 5)
  - Đọc được tính co. $T_*$ là phép gì: **không rút ra được**.
- **$\Delta\le\eta$, $\Delta_*\le\eta$** (`L04-6-04`, `L04-6-05`)
  - Đọc được đây là điều kiện dừng.
  - Liên hệ $\eta=(1-\gamma)\varepsilon$, hay sai số $\le\eta/(1-\gamma)$: **không rút ra được**.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| `6-00`: thêm "phần dư" vào từ khóa | Đã làm | Tốt. |
| `6-01`: thẻ bảo đảm (viền liền) và thẻ giới hạn (nét đứt) trên mũi tên ra; khối 1 "giải hệ, liệt kê"; khối 5 "mỗi bước đọc $p$"; ba dòng con; mũi tên "bước đánh giá"; thẻ vai trò; các lớp từ `-l1` đến `-l4` | Đã làm, đúng đặc tả | Đây là thay đổi có ích nhất: hình giờ kể được vì sao có khối kế. Còn ba chỗ: "liệt kê" mở nhầm khối; "có nghiệm" chưa có nghĩa; các thẻ bảo đảm viết tắt quá ("về $v_\pi$"). |
| `6-01`: bỏ chữ "giới hạn" theo nghĩa *limit* | Đã làm | Tốt ("cùng $v_\pi$"). |
| Trang mới `6-02` với dòng "Giả thiết:" và bốn câu trả lời | Đã làm phần lớn | "$v_*$ tồn tại" bị bỏ. "Giữ hành động cũ khi hòa" bị rút thành "giữ khi hòa". Mục 1 và mục 4 chỉ nêu cách làm hay điều kiện, **thiếu kết luận** ("hội tụ về $v_\pi$"). |
| `6-03`: cột "Kết quả" là cụm có nghĩa; viết rõ phần dư; giả thiết hàng 4 là giả thiết của định lý; thêm $\gamma<1$ ở hàng 3 | Đã làm phần lớn | Phần dư đã rõ. Hàng 3 không dùng cụm "lợi một bước chặn dưới lợi thật", nên số hạng giữa vẫn chưa có nghĩa. Hàng 4 vẫn để $Q_{v_\pi}$ trơn, và "có nghiệm" mơ hồ. |
| `6-04`: một bảng sáu hàng, cột "Bảo đảm" và "Giới hạn", tách đôi nếu vượt 60 | Đã làm (tách thành `6-04`, `6-05`) | Đủ hàng và đủ cột. Ô bảo đảm thay $(1-\gamma)\varepsilon$ bằng $\eta$, nên mất điều kiện, dễ gây hiểu sai. Giới hạn của lặp giá trị ("số lượt tăng khi $\gamma\to1$") **không mở hàng tổng quát**. Lỗi này nằm sẵn trong bảng tôi đề xuất lần trước, nay tôi sửa ở mục 4. |
| `6-06`: viết rõ ký hiệu ở câu 2; thay câu 3 bằng câu bỏ giả thiết $\gamma<1$ | Đã làm | Tốt hơn hẳn. Cách hỏi ở câu 3 còn dẫn tới một câu trả lời quá dễ và dễ hiểu sai (mục 4). |
| `6-07`: hàng mục 5 ghi tên ba biến thể | Không làm | Tinh chỉnh tùy chọn, không trừ điểm. |
| Ngoài mạch: ý tưởng đứng trước tính chất (`L04-2-02`, `L04-4-04`) | Đã sửa (bảng 1.5: tính chất ở `2-01`–`2-04`, ý tưởng ở `2-05`; tính chất ở `4-04`, `4-05`, ý tưởng ở `4-06`) | Tốt. |
| Ngoài mạch: ứng dụng có nguồn của bài toán 2 (`L04-4-03`) | Không thấy đã làm | Bảng 1.5 vẫn ghi "CartPole rời rạc hóa, notebook". |

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1 | Bài toán 2 | Nhận xét |
|---|---|---|---|
| Giới hạn Bài 03 | Mạch 1 (đầu vào: giải hệ $\tfrac23n^3$; chứng nhận một ứng viên; sự tồn tại nghiệm chưa chứng minh). Liên kết 1 → 2 nêu tính phi tuyến của phép $\max$. | như cột trái | Đạt (theo bản đồ mạch). |
| 1–2 bài toán, ví dụ | `1-05`, `1-06` (xe đua) | `4-01`, `4-02` | Đạt. |
| 3 ứng dụng có nguồn | `1-07` (mặt đường, động cơ xe buýt, tài xế) | `4-03` (CartPole, notebook) | **Lệch, giữ nguyên từ vòng trước.** Ba ứng dụng có nguồn đều là bài toán lập chính sách nhưng gắn với bài toán 1. Bài toán 2 chỉ có notebook của học phần. |
| 4 tính chất → 5 ý tưởng có cập nhật tính tay | `2-01`–`2-04` → `2-05` ($V_1=(2;1)$) | `4-04`, `4-05` → `4-06` (tham lam theo $v_{\pi_{\mathrm{nh}}}$) | **Đã sửa**, đạt. |
| 6 listing + chạy tay | `2-06`, `2-07` | `4-07`, `4-08` | Đạt. |
| 7 cài đặt | `2-08` | `4-09` | Đạt. |
| 8 đánh giá | `2-09`, `2-10` | `4-10`–`4-13` | Đạt. |
| 9 cải tiến, vòng rút gọn | mạch 3 | mạch 5 (lặp giá trị, tổng quát, bất đồng bộ) | Đạt. Ở mạch 6 đủ cả sáu hàng. |
| 10 câu hỏi, bài tập | `2-11`, `2-12`; `3-06`, `3-07` | `4-14`, `4-15`; `5-11`, `5-12`; bài tổng hợp có lời giải `5-13`, `5-14` | Đạt: bài tổng hợp nằm cuối mạch nội dung cuối. |
| Ranh giới Bài 02–03, sự tồn tại $v_*$ | — | Hàng 4 (ổn định) đứng trước hàng 5 ($T_*$ co) ở `6-03` | Thứ tự đúng. Nhưng **mặt trang mạch 6 không nói rõ** phương trình tối ưu có nghiệm nhờ lặp chính sách; chỉ có "có nghiệm". |
| Giả thiết | `6-02`: "MDP hữu hạn, $\gamma<1$, biết $p$" | | **Đã sửa**, đạt. |

---

## 4. Nhận xét và đề xuất theo trang

### `L04-6-00` Tiêu đề mạch
Đúng NT-RL-18: năm cụm từ khóa. Không có góp ý.

### `L04-6-01` Vấn đề trung tâm (sơ đồ neo có thẻ)

**Điểm trừ**
1. **Mạch dẫn dắt.** Thẻ "giải hệ, liệt kê" nằm trên mũi tên 1 → 2. Đánh giá lặp chỉ thay phép giải hệ. Phép liệt kê là lý do có khối 4, nhưng mũi tên 3 → 4 chỉ ghi "chỉ cho $v_\pi$". Sinh viên không thấy nối giữa "chỉ đánh giá được" và "phải liệt kê để tìm".
2. **Trả lời câu hỏi trung tâm.** Thẻ "tối ưu; có nghiệm" không nói nghiệm của phương trình nào. Đây lại là chỗ đóng giới hạn thứ hai mà Bài 03 để lại.
3. **Ý đồ của mạch** (tinh chỉnh). "về $v_\pi$", "về $v_*$", "cùng $v_\pi$" là các thẻ viết tắt; sinh viên phải tự thêm động từ.

**Đề xuất.** Giữ bố cục; chỉ đổi chữ trong thẻ. Mọi thẻ ≤ 5 âm tiết, định tính:

| Khối | Bảo đảm (viền liền) | Giới hạn (nét đứt, trên mũi tên ra) |
|---|---|---|
| 1 Hai bài toán | — | "giải hệ $n^3$" |
| 2 Đánh giá chính sách lặp | "hội tụ về $v_\pi$" | "đọc giá trị cũ" |
| 3 Tại chỗ, thứ tự quét | "một bảng, cùng $v_\pi$" | "tìm $\pi$: liệt kê" |
| 4 Lặp chính sách | "tối ưu; $v_*$ là nghiệm" | "đánh giá tới hội tụ" |
| 5 Lặp giá trị và các biến thể | "hội tụ về $v_*$" | "mỗi bước đọc $p$" |

Thẻ "tìm $\pi$: liệt kê" nói rằng chỉ với công cụ đánh giá, muốn tìm chính sách tốt nhất thì phải liệt kê. Đó đúng là lý do có khối 4, và nó đưa giới hạn "liệt kê" của Bài 03 về đúng mũi tên nó mở.

### `L04-6-02` Trả lời câu hỏi trung tâm

**Điểm trừ**
1. **Trả lời câu hỏi trung tâm.** Mục 1 chỉ nêu cách làm, không nêu kết luận ("hội tụ về $v_\pi$"). Mục 4 chỉ nêu điều kiện, không nêu kết luận ("thì hội tụ"). Hai nửa của câu hỏi hỏi "phép lặp nào *tính được*", nên mỗi mục phải có dạng điều kiện → kết luận.
2. **Trả lời câu hỏi trung tâm.** Vòng này đã bỏ ý "phương trình tối ưu có nghiệm" (đề xuất "$v_*$ tồn tại" lần trước). Câu hỏi trung tâm không hỏi trực tiếp điều này, nhưng đây là giới hạn mà mạch 1 nêu là đầu vào, nên trang trả lời phải đóng nó.
3. **Văn phong.** Mục 2 có hai dấu hai chấm ("Lặp chính sách: …, giữ khi hòa: tối ưu …"), và "giữ khi hòa" phải đoán.

**Đề xuất mặt trang** (giữ đúng 4 công thức nội dòng):
- "**Giả thiết:** MDP hữu hạn, $\gamma<1$, biết $p$."
- `ol`, hiện dần, khớp khối 2–5:
  1. "Đánh giá lặp, cả tại chỗ: hội tụ về $v_\pi$."
  2. "Lặp chính sách, đánh giá chính xác, giữ hành động cũ khi hòa: tối ưu sau hữu hạn vòng; phương trình tối ưu có nghiệm."
  3. "Lặp giá trị đạt ngưỡng: bảng gần $v_*$ trong sai số cho phép; chính sách trích chưa chứng nhận tối ưu."
  4. "Bất đồng bộ: mọi trạng thái cập nhật vô hạn lần thì hội tụ."

Ước khoảng 70 âm tiết. Nếu `dem_mat_do.py` đo vượt 60, chuyển dòng "Giả thiết:" sang `L04-6-01`, ngay dưới hộp "Câu hỏi:" (ngoại lệ NT11 chỉ áp cho trang vấn đề trung tâm của mạch mở đầu). `6-01` ước còn dư khoảng 10 âm tiết. Giả thiết khi đó đứng cạnh câu hỏi, đúng chỗ của nó.

### `L04-6-03` Kết quả chính

**Điểm trừ**
1. **Liên kết ví dụ–toán** (mỗi ký hiệu có nghĩa).
   - Hàng 3: số hạng giữa $T_{\pi'}v_\pi-v_\pi$ chưa có nghĩa trên trang.
   - Hàng 4: $Q_{v_\pi}$ chưa có nghĩa.
   - Hàng 1 và 5: $T_\pi$, $T_*$, $\lVert\cdot\rVert_\infty$ chỉ có ký hiệu.
2. **Cân bằng trực giác–chứng minh.** Các cụm kết quả đã có trực giác ("phần dư chặn sai số"), nhưng không kết quả nào có ý chứng minh. Đặc biệt, trang không cho thấy hàng 4 cung cấp điểm bất động mà hàng 5 cần. Đó là then chốt của ranh giới "không giả thiết trước $v_*$".

**Đề xuất.** Giữ ba cột. Chỉ đổi chữ, không thêm ký hiệu:

| Kết quả | Giả thiết không được bỏ | Công thức |
|---|---|---|
| Một lượt đánh giá co hai bảng | $\gamma<1$ | (giữ) |
| Phần dư chặn sai số | $\gamma<1$ | (giữ) |
| Lợi một bước chặn dưới lợi thật | $T_{\pi'}v_\pi\ge v_\pi$, $\gamma<1$ | (giữ) |
| Ổn định thì tối ưu; phương trình tối ưu có nghiệm | $\pi$ tất định, ổn định, $\gamma<1$ | $v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$ |
| Lượt cực đại nhìn trước co hai bảng | $\gamma<1$ | (giữ) |

Viết hàng 4 bằng $T_*$ thay cho $\max_aQ_{v_\pi}$ có hai lợi ích:
- bỏ được một ký hiệu chưa có nghĩa trên trang;
- cho thấy hàng 4 sinh điểm bất động của $T_*$, còn hàng 5 cho điểm đó duy nhất và cho lặp giá trị hội tụ. Đây đúng là chứng minh của Hệ quả 04.23(a), và vẫn giữ thứ tự hàng 4 trước hàng 5.

Ước khoảng 60 âm tiết. Nếu vượt, giữ "co hai bảng" ở hàng 1 như hiện nay. Thêm mục tiêu 4 vào dòng **Mục tiêu** của trang.

### `L04-6-04`, `L04-6-05` Phương pháp, bảo đảm và giới hạn

**Điểm trừ**
1. **Bảng phương pháp và giới hạn.** Ô giới hạn của lặp giá trị là "số lượt tăng khi $\gamma\to1$". Giới hạn này **không mở** hàng tổng quát: theo phần Đọc thêm, khi tăng $\ell$ thì số vòng giảm nhưng tổng số lượt gần như giữ nguyên. Ghi chú mở lặp chính sách tổng quát bằng ý "chỗ khác nhau là lượng đánh giá trước mỗi lần cải thiện" (§5.3). Thay bằng: "luôn một lượt đánh giá". Hàng lặp chính sách đã có "đánh giá tới hội tụ"; hai đầu đó cùng mở hàng tổng quát.
2. **Bảng phương pháp và giới hạn** (sinh viên có thể hiểu sai). "$\Delta\le\eta$: sai số $\le\varepsilon$" và "$\Delta_*\le\eta$: sai số $\le\varepsilon$" bỏ mất liên hệ giữa $\eta$ và $\varepsilon$. Viết "phần dư $\le\eta$: sai số $\le\eta/(1-\gamma)$". Viết như vậy khớp hàng 2 của `6-03`, gọi đúng tên phần dư thay cho $\Delta$, và để câu 2 của `6-06` thành phép vận dụng thật.
3. **Liên kết ví dụ–toán.** Cột "Quy tắc cập nhật" của lặp giá trị chỉ có $V\leftarrow T_*V$, nên không thấy lặp giá trị tránh "đánh giá tới hội tụ" bằng cách nào. Hàng tổng quát ghi "hai đầu đã chứng minh" nhưng không nói hai đầu nào.

**Đề xuất cụ thể**
- Hàng tại chỗ, cột Quy tắc: "một bảng, ghi đè theo thứ tự", đối với "hai bảng" của hàng 1. Cột Bảo đảm: "cùng $v_\pi$, cùng hệ số co".
- Hàng lặp giá trị, cột Quy tắc: "một lượt, lấy cực đại nhìn trước". Cột Giới hạn: "luôn một lượt đánh giá".
- Hàng tổng quát, cột Bảo đảm: "chỉ hai đầu có bảo đảm".
- **Hình nhỏ cho `6-05`** (trần 60 vẫn giữ khi có hình):
  - một dải ngang trên bảng, lấy nửa phải của `gpi-loop-deck.svg`;
  - trục "lượng đánh giá mỗi vòng", ba điểm: "một lượt" (lặp giá trị), "$\ell$ lượt" (tổng quát), "tới hội tụ" (lặp chính sách);
  - hai đầu là chấm đặc, có thẻ "có bảo đảm"; điểm giữa là chấm rỗng.

  Dải này cho sinh viên thấy ngay "hai đầu" là gì, và vì sao hàng tổng quát nằm giữa hai hàng.
- **Trực quan cho cột "Dữ liệu dùng"** ở cả hai trang: viền đậm quanh $p$ ở mọi hàng, để giới hạn cuối "mỗi bước đọc $p$" hiện thành một cột chung. Không dùng nền vàng, vì màu đó đã dành cho "phần đổi".
- Hàng lặp chính sách nằm cuối `6-04`, còn giới hạn của nó mở hàng đầu `6-05`. Đầu `6-05`, nhắc lại hàng đó bằng chữ mờ và chỉ giữ ô Giới hạn, nếu số đếm cho phép.
- Đo lại `6-04` (ước 60–65). Nếu vượt, rút "đánh giá, rồi tham lam" thành "đánh giá → tham lam".

### `L04-6-06` Câu hỏi tự kiểm tra
- Câu 1 tốt: kiểm sự phân biệt hai nhãn cùng giả thiết của mỗi nhãn.
- Câu 2: viết "Ngưỡng 0,01 cho chặn sai số nào?" để rõ chặn của cái gì.
- **Điểm trừ, tiêu chí Câu hỏi tự kiểm tra.** Câu 3 hỏi "hàng kết quả nào mất?" có hai vấn đề:
  - đọc từ cột giả thiết thì đáp án là "cả năm hàng", quá dễ;
  - câu hỏi gợi rằng mất giả thiết là mất kết quả. Theo phần Đọc thêm, khi mọi lượt kết thúc chắc chắn, đánh giá lặp vẫn hội tụ.

  Sửa: "$\gamma=1$, mọi lượt kết thúc chắc chắn: giả thiết nào của bảng kết quả không còn thỏa? Phần dư nhỏ còn chặn được sai số không?" Câu này kiểm đúng giả thiết $\gamma<1$ và thừa số $1/(1-\gamma)$.
- Tùy chọn (luật cho 2–4 câu): thêm câu kiểm giả thiết "biết $p$": "$p$ ước lượng từ dữ liệu: nhãn “ổn định” chứng nhận điều gì?" Chỉ thêm nếu mạch 4 có câu "bảo đảm thuộc MDP mà $p$ mô tả" trên mặt trang.
- Dòng **Liên kết** "← điều kiện hội tụ" trỏ tới một trang đã bỏ. Sửa thành "← bảng phương pháp".

### `L04-6-07` Bài tập về nhà
Trang không nói chữ in đậm nghĩa là gì. Thêm một dòng chú "in đậm: nên làm trước" (5 âm tiết).

### `L04-6-08` Tài liệu tham khảo
Ổn; danh sách đã ở trần 4 mục. Về dòng "Bài 05: …", xem câu hỏi 1 dưới đây.

### Ngoài mạch 6 (điểm trừ Mạch dẫn dắt theo yêu cầu kiểm trình tự)
`L04-4-03` vẫn chỉ có CartPole của notebook làm ứng dụng cho bài toán 2. Cách sửa trong luật: thêm một dòng nguồn, chẳng hạn "Golabi và cs. (1982); Rust (1987): chính sách bảo trì, chính sách thay động cơ". Giữ CartPole làm tình huống thực hành.

---

## 5. Câu hỏi cho tác giả

1. NT15 đòi "một dòng nối bài sau" ở trang cuối, còn NT-RL-17 cấm nêu tên hay số hiệu bài sau. Dòng "Bài 05: ước lượng $v_\pi$ … không cần $p$" ở `L04-6-08` có được miễn không? Tôi không trừ điểm cho dòng này. Nếu không được miễn, viết "Bước tiếp: ước lượng $v_\pi$ từ các lượt quan sát, không cần $p$."
2. Luật "≤ 4 ký hiệu nội dòng mỗi trang" có áp cho ô bảng không? Cột "Công thức" của bảng kết quả (CLAUDE.md) và các cột ký hiệu của bảng phương pháp làm `6-03`, `6-04`, `6-05` vượt xa con số 4. Tôi không trừ điểm, vì sửa thì phải bỏ một cột bắt buộc.
3. `order_check.py` đòi mỗi trang chỉ mang một số bài toán. Nếu cho `L04-1-07` mang cả hai số, lệch ở bước 3 sửa được mà không cần thêm dòng nguồn ở `L04-4-03`.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: hình `6-01` giờ kể được vì sao có từng khối, nhưng thẻ "giải hệ, liệt kê" mở nhầm khối, "có nghiệm" mơ hồ, và $T_\pi$, $T_*$ còn cần kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: đã có dòng giả thiết và điều kiện cho bốn phép lặp, nhưng mục 1 và 4 ở `6-02` thiếu kết luận, và ý phương trình tối ưu có nghiệm chưa được nói rõ. |
| Mạch dẫn dắt | 8 | Mốc 8: đã sửa thứ tự tính chất → ý tưởng và trình tự trong mạch trơn, còn một chỗ chuyển thiếu lý do (giới hạn lặp giá trị → tổng quát) và ứng dụng có nguồn của bài toán 2 ở `4-03`. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ sáu hàng và bốn cột cùng cột giới hạn, còn ô giới hạn của lặp giá trị không mở hàng tổng quát và ô bảo đảm bỏ mất liên hệ $\eta$–$\varepsilon$. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: phần dư và các cụm kết quả đã có nghĩa, nhưng $Q_{v_\pi}$, $T_{\pi'}v_\pi-v_\pi$, $T_*$, $\lVert\cdot\rVert_\infty$ và $\eta$ còn chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: các cụm kết quả có trực giác, nhưng không kết quả nào có ý chứng minh và trang không thấy hàng 4 cấp điểm bất động cho hàng 5. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu phân biệt, câu vận dụng và câu bỏ giả thiết, nhưng cách hỏi ở câu 3 cho đáp án quá dễ và gợi sai rằng mất giả thiết là mất kết quả. |
