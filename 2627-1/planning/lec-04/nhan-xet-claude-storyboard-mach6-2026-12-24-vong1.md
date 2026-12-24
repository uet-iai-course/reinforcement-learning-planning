# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 11 trang (L04-5-13, L04-5-14, L04-6-00, L04-6-07, L04-6-01, L04-1-04, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06).
- Điểm: Ý đồ của mạch 7,5; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo phản biện storyboard mạch 6 "Tổng kết", Bài 04

Phạm vi đọc: `storyboard-mach.md` (mạch 6), `storyboard-chung.md` (mục 1–2; tệp dừng ở tiêu đề "## 3. Mục từng trang", nên các trang của mạch 1–5 chỉ kiểm được qua bảng ánh xạ 1.5, bản đồ mạch và bảng câu hỏi 1.9) và `ghi-chu.md`. Mục 4 (số đếm) được dẫn nhưng không có trong các tệp, nên mọi số âm tiết dưới đây là ước lượng.

---

## 1. Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" của `L04-6-00`…`L04-6-07` và mô tả hình `anchor-chain-summary.svg`. Tên năm khối lấy theo mô tả "cùng năm khối với `L04-1-04`": Hai bài toán → Đánh giá chính sách lặp → Tại chỗ, thứ tự quét → Lặp chính sách → Lặp giá trị và các biến thể.)*

### 1.1 Ý đồ của phần này

Mạch này nhắc lại câu hỏi của cả bài: khi biết hàm động lực, phép lặp nào tính được giá trị của một chính sách và phép lặp nào tìm được chính sách tối ưu. Nó đặt bốn câu trả lời lên sơ đồ năm khối, mỗi câu kèm một điều kiện. Sau đó nó xếp các kết quả, phương pháp và điều kiện hội tụ thành ba bảng, rồi kết thúc bằng câu hỏi tự kiểm tra, bài tập và một dòng nối sang bước tiếp: ước lượng $v_\pi$ khi không có $p$.

Phần "vì sao cần từng bước" thì **không rút ra được từ trang chiếu (`L04-6-01`)**. Storyboard không ghi chữ trong bốn ô giới hạn `-l1`…`-l4`. Ô duy nhất có chữ, "cần p đầy đủ", lại nằm dưới khối 1 "Hai bài toán". Như vậy sinh viên đọc được rằng *bài toán* cần $p$, nhưng không thấy giới hạn nào của Bài 03 mở ra khối 2, và cũng không thấy chính giới hạn đó là chỗ cả bài dừng lại.

### 1.2 Từng phương pháp

**Đánh giá chính sách lặp**
- Ý tưởng: thay bảng $V$ bằng $T_\pi V$ cho tới khi bảng gần như không đổi.
- Các bước (đọc từ `L04-6-03`): giữ hai bảng; tính bảng mới từ bảng cũ ở mọi trạng thái; đo mức thay đổi; dừng khi mức đó không quá ngưỡng.
- Vì sao giải được (đọc từ `L04-6-02`, `L04-6-04`): mỗi lượt kéo hai bảng lại gần nhau ít nhất $\gamma$ lần, nên sai số giảm như $\gamma^k$, và mức thay đổi chặn được sai số.
- $T_\pi V$ tính gì (trung bình theo $\pi$ của phần thưởng cộng $\gamma$ nhân giá trị trạng thái kế): **không rút ra được từ trang chiếu (`L04-6-02`, `L04-6-03`)**, vì chỉ có ký hiệu.
- Khác cách trước ở đâu (không giải hệ $\tfrac23n^3$): **không rút ra được (`L04-6-01`, `L04-6-03`)**. Ô giới hạn khối 1 không nhắc phép giải hệ. Cột giới hạn ghi "$O(n^2m)$ mỗi lượt" nhưng không ghi $n$, $m$ là gì và không so với gì.

**Cập nhật tại chỗ**
- Ý tưởng: một bảng, ghi đè theo thứ tự quét.
- Các bước: như trên, nhưng mỗi trạng thái dùng ngay giá trị vừa ghi.
- Bảo đảm: "Tại chỗ: cùng giới hạn" (`L04-6-01`). Trên trang này, "giới hạn" còn là tên của các ô nét đứt, nên sinh viên dễ đọc thành "có cùng hạn chế". **Ý "cùng điểm bất động $v_\pi$, cùng hệ số $\gamma$" không rút ra được một nghĩa (`L04-6-01`).**
- Vì sao thứ tự quét đổi tốc độ, và cách này hơn lượt đồng bộ ở đâu: **không rút ra được (`L04-6-03`)**.

**Lặp chính sách**
- Ý tưởng: đánh giá chính sách hiện có, rồi chọn hành động tham lam theo giá trị vừa tính; dừng khi chính sách không đổi.
- Vì sao đúng: theo `L04-6-02`, chính sách mới không kém chính sách cũ, và chính sách ổn định thì tối ưu.
- "Tham lam theo gì" ($Q_{v_\pi}$ là giá trị nhìn trước một bước): **không rút ra được (`L04-6-02`)**.
- "Phá hòa" là quy tắc nào (giữ hành động cũ khi hòa), vì sao thiếu nó thì có thể không dừng, vì sao dừng sau hữu hạn vòng (hữu hạn chính sách tất định, không chính sách nào lặp lại): **không rút ra được (`L04-6-01`, `L04-6-04`)**.
- Lặp chính sách chứng minh luôn rằng phương trình tối ưu có nghiệm: **không rút ra được (`L04-6-01`, `L04-6-02`)**.

**Lặp giá trị**
- Ý tưởng: lặp $V\leftarrow T_*V$; dừng khi $\Delta_*\le\eta$; sai số chặn bởi $\Delta_*/(1-\gamma)$.
- $T_*$ làm gì (lấy cực đại theo hành động của giá trị nhìn trước), chính sách được trích từ bảng cuối ra sao, và nhãn "đạt ngưỡng" không chứng nhận chính sách: **không rút ra được (`L04-6-02`, `L04-6-03`, `L04-6-04`)**.
- Khác lặp chính sách ở đâu (cải thiện ngay sau mỗi lượt, không đánh giá tới hội tụ): **không rút ra được (`L04-6-03`)**. Hàng lặp chính sách ghi giới hạn "giải hệ mỗi vòng", nhưng không có dòng nào nói lặp giá trị tránh việc đó thế nào.
- Ở `L04-6-01`, khối 5 chỉ có dòng "Bất đồng bộ". Lặp giá trị không có câu trả lời trên trang trả lời câu hỏi trung tâm.

**Quy hoạch động bất đồng bộ**
- Chỉ đọc được điều kiện "mọi trạng thái vô hạn lần" và kết luận "$V_t\to v_*$ hay $v_\pi$".
- Mỗi bước làm gì (cập nhật một trạng thái do lịch chọn) và vì sao cần (một lượt quét mọi trạng thái là đắt): **không rút ra được (`L04-6-01`, `L04-6-04`; bảng `L04-6-03` không có hàng này)**.

**Lặp chính sách tổng quát**
- **Không xuất hiện trên mặt trang nào của mạch 6** (`L04-6-01`, `L04-6-03`), dù đây là một trong bốn cải tiến của bài.

### 1.3 Từng công thức chính

**$\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$** (`L04-6-02`)
- Đọc được: $U$, $V$ là hai bảng bất kỳ; sau một lượt, khoảng cách giữa chúng nhỏ đi ít nhất $\gamma$ lần.
- Hệ quả "có đúng một điểm bất động, dãy hội tụ về $v_\pi$" chỉ ghép được nhờ từ khóa ở `L04-6-00`.
- $\lVert\cdot\rVert_\infty$ là chênh lệch lớn nhất theo trạng thái: không có "Nhắc lại:" trên trang, nên **không rút ra được (`L04-6-02`)**.

**$\lVert V-v_\pi\rVert_\infty\le\Delta_\pi(V)/(1-\gamma)$** (`L04-6-02`)
- $\Delta_\pi(V)$ đo gì ($\lVert T_\pi V-V\rVert_\infty$, mức thay đổi sau một lượt, tính được từ bảng): **không rút ra được (`L04-6-02`)**. Tên hàng "Chặn phần dư" không định nghĩa phần dư.
- Kết quả dùng để chọn ngưỡng $\eta=(1-\gamma)\varepsilon$, nhưng không trang nào của mạch ghi ngưỡng này. Câu 2 ở `L04-6-05` lại hỏi đúng ngưỡng ấy.

**$v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$** (`L04-6-02`)
- $T_{\pi'}v_\pi-v_\pi$ là phần lợi khi đi một bước theo $\pi'$ rồi tiếp tục theo $\pi$; phần lợi một bước ấy chặn dưới phần lợi thật. **Không rút ra được (`L04-6-02`).**

**$v_\pi=\max_aQ_{v_\pi}(\cdot,a)\Rightarrow v_\pi=v_*$** (`L04-6-02`)
- Vế trái là phương trình Bellman tối ưu viết cho $v_\pi$; $Q_{v_\pi}$ là giá trị nhìn trước. Cả hai **không rút ra được (`L04-6-02`)**.

**$\lVert V_k-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty$** (`L04-6-04`)
- Đọc được: sai số giảm theo cấp số nhân với công bội $\gamma$.

**$O(n^2m)$** (`L04-6-03`)
- $n$, $m$ là gì: **không rút ra được**.

---

## 2. Kiểm trình tự NT-RL-14 cho cả bài (mười bước, hai bài toán)

| Bước | Bài toán 1 (đánh giá) | Bài toán 2 (điều khiển) | Nhận xét |
|---|---|---|---|
| Giới hạn Bài 03 | mạch 1, `L04-1-08` ($2^{324}$ hệ, $2{,}3\cdot10^7$ phép tính) | như cột trái | Có $n^3$ và phép liệt kê. Ý "phương trình tối ưu phi tuyến, Định lý 03.17 chỉ kiểm được một nghiệm cho sẵn" không thấy trong bản đồ mạch; trang mạch 1 không có trong tệp nên chưa kiểm được. |
| 1–2 bài toán, ví dụ | `L04-1-05`, `L04-1-06` (xe đua) | `L04-1-05` nêu tên; `L04-4-01`, `L04-4-02` | Đạt: mở đầu nêu cả hai bài toán, ví dụ chung là xe đua. |
| 3 ứng dụng có nguồn | `L04-1-07` (mặt đường, động cơ xe buýt, tài xế) | `L04-4-03` (CartPole, notebook) | **Lệch.** Ba ứng dụng có nguồn đều lập *chính sách* (bảo trì, thay động cơ, điều phối), tức bài toán 2, nhưng mang `data-bai-toan="1"`. Bài toán 2 chỉ có notebook của học phần làm "ứng dụng". |
| 4 → 5 tính chất → ý tưởng | `L04-2-01` → **`L04-2-02` (ý tưởng)** → `L04-2-03`–`L04-2-06` (tính chất) | **`L04-4-04` (ý tưởng)** → `L04-4-05`, `L04-4-06` (tính chất) | **Lệch thứ tự** ở cả hai bài toán: trang ý tưởng có cập nhật tính tay đứng trước hoặc xen giữa các trang tính chất. |
| 6 listing + chạy tay | `L04-2-07`, `L04-2-08` | `L04-4-07`, `L04-4-08` | Đạt. |
| 7 cài đặt | `L04-2-09` | `L04-4-09` | Đạt. |
| 8 đánh giá | `L04-2-10` | `L04-4-10`–`L04-4-13` | Đạt. |
| 9 cải tiến (vòng rút gọn) | mạch 3: tại chỗ, thứ tự quét | mạch 5: lặp giá trị, tổng quát, bất đồng bộ | Đạt ở mạch 3–5. Ở mạch 6, lặp chính sách tổng quát và bất đồng bộ không có hàng trong bảng phương pháp. |
| 10 câu hỏi, bài tập | `L04-2-11`, `L04-2-12`; `L04-3-06`, `L04-3-07` | `L04-4-14`, `L04-4-15`; `L04-5-11`, `L04-5-12`; bài tổng hợp có lời giải `L04-5-13`, `L04-5-14` | Đạt: bài tổng hợp nằm cuối mạch nội dung cuối. |
| Ranh giới Bài 02–03 | chỉ nhắc lại | sự tồn tại của $v_*$ đi qua lặp chính sách (chuỗi 1.4: "ổn định là tối ưu (cho cả sự tồn tại nghiệm) → $T_*$ co") | Đạt ở mạch 4–5. **Ở mạch 6, mặt trang không nói $v_*$ tồn tại nhờ lặp chính sách** (`L04-6-01`, `L04-6-02`). |
| Giả thiết | — | — | Mạch 6 có $\gamma<1$ nhưng **không trang nào ghi "MDP hữu hạn" và "biết đủ $p$"**. "Cần p đầy đủ" là một ô giới hạn, không phải dòng giả thiết. |

---

## 3. Nhận xét và đề xuất theo trang

### `L04-6-00` Tiêu đề mạch
Đúng NT-RL-18. Tinh chỉnh tùy chọn: thêm "phần dư" vào từ khóa (vẫn ≤ 5 cụm), vì phần dư là đại lượng mà cả ba bảng dùng để chặn sai số.

### `L04-6-01` Vấn đề trung tâm

**Điểm trừ**
1. **Trả lời câu hỏi trung tâm.** Khối 5 "Lặp giá trị và các biến thể" chỉ được trả lời bằng "Bất đồng bộ". Lặp giá trị là nửa gần đúng của câu trả lời "tìm được chính sách tối ưu", nhưng không có câu trả lời nào.
2. **Trả lời câu hỏi trung tâm.** Câu trả lời cho lặp chính sách thiếu hai điều kiện: "đánh giá chính xác" và "giữ hành động cũ khi hòa". Cụm "phá hòa" không nói quy tắc nào.
3. **Trả lời câu hỏi trung tâm.** Không có dòng "Giả thiết:" ghi MDP hữu hạn và biết đủ $p$. Không câu nào nói phương trình tối ưu có nghiệm, mà đó là giới hạn thứ hai Bài 03 để lại.
4. **Mạch dẫn dắt.** Ô "cần p đầy đủ" đặt dưới khối 1. Đó là giới hạn của *cả bài*, mở ra bước tiếp. Giới hạn của khối 1 (từ Bài 03, mở khối 2) phải là "giải hệ, liệt kê".
5. **Ý đồ của mạch.** Chữ trong bốn ô `-l1`…`-l4` không được đặc tả, nên hình không kể được vì sao có khối tiếp theo.
6. **Ý đồ của mạch.** "Tại chỗ: cùng giới hạn" dùng chữ "giới hạn" theo nghĩa *limit*, ngay trên trang mà "giới hạn" là tên các ô hạn chế.
7. **Mật độ** (ước): câu hỏi khoảng 25 âm tiết, bốn mục khoảng 32, nhãn khối dài hơn 5 âm tiết ("Đánh giá chính sách lặp", "Lặp giá trị và các biến thể") khoảng 13, chưa kể chữ trong ô giới hạn. Tổng đã khoảng 70, vượt trần 60.

**Đề xuất (hình).** Giữ năm khối như `L04-1-04`. Mỗi khối có hai thẻ:
- thẻ **bảo đảm** viền liền, phía trên mũi tên ra;
- thẻ **giới hạn** nét đứt, đặt *trên mũi tên* sang khối kế, vì giới hạn là cái mở khối kế.

Mỗi thẻ ≤ 5 âm tiết và định tính (TB32):

| Khối | Bảo đảm (thẻ liền) | Giới hạn (thẻ đứt, trên mũi tên ra) |
|---|---|---|
| 1 Hai bài toán | — | "giải hệ, liệt kê" |
| 2 Đánh giá chính sách lặp | "về $v_\pi$" | "đọc giá trị cũ" |
| 3 Tại chỗ, thứ tự quét | "cùng $v_\pi$" | "chỉ cho $v_\pi$" |
| 4 Lặp chính sách | "tối ưu; có $v_*$" | "đánh giá tới hội tụ" |
| 5 Lặp giá trị và các biến thể | "về $v_*$" | "mỗi bước đọc $p$" (mũi tên ra mép phải, không ghi tên bài) |

Trong khối 5 ghi ba dòng nhỏ "lặp giá trị · tổng quát · bất đồng bộ", để mỗi cải tiến có mặt trên sơ đồ. Thêm một mũi tên mảnh từ khối 2 xuống khối 4, nhãn "bước đánh giá". Hai thẻ vai trò "bài toán 1" (khối 2–3) và "bài toán 2" (khối 4–5) để sinh viên thấy hai nhánh. Các lớp `-l1`…`-l4` hiện lần lượt cặp thẻ của khối 2–5.

**Đề xuất (chữ).** Trên `L04-6-01` chỉ còn hộp "Câu hỏi:" và hình. Bốn câu trả lời chuyển sang một trang riêng (xem trang mới dưới đây).

### Trang mới `L04-6-02` "Tổng kết: trả lời câu hỏi trung tâm"
Trang này lấy chỗ của `L04-6-04` cũ. Nội dung `L04-6-04` cũ được gộp vào cột "Bảo đảm" của bảng phương pháp, nên số trang của mạch giữ ở 8.

- "**Giả thiết:** MDP hữu hạn, $\gamma<1$, biết đủ $p$."
- `ol` hiện dần, bốn mục khớp khối 2–5:
  1. "Tính $v_\pi$: lặp $V\leftarrow T_\pi V$, đồng bộ hay tại chỗ."
  2. "Lặp chính sách: đánh giá chính xác, giữ hành động cũ khi hòa: tối ưu sau hữu hạn vòng; $v_*$ tồn tại."
  3. "Lặp giá trị: bảng sai số $\le\varepsilon$; chính sách trích chưa được chứng nhận."
  4. "Bất đồng bộ: mỗi trạng thái cập nhật vô hạn lần."

Ước khoảng 64 âm tiết. Nếu đo vượt 60, bỏ "đồng bộ hay tại chỗ" ở mục 1 (thông tin này đã có ở bảng phương pháp). Hai nửa của câu hỏi được trả lời tách bạch: mục 1 cho "tính được giá trị"; mục 2–3 cho "tìm được chính sách tối ưu", một cách chính xác và một cách gần đúng; mục 4 cho "theo lịch nào".

### `L04-6-02` cũ → `L04-6-03` "Tổng kết: kết quả chính"

**Điểm trừ**
- **Liên kết ví dụ–toán** (Tổng kết: mỗi ký hiệu phải có nghĩa trên trang). $\Delta_\pi(V)$, $T_{\pi'}v_\pi-v_\pi$, $Q_{v_\pi}$, $\lVert\cdot\rVert_\infty$ không có nghĩa trên trang.
- **Cân bằng trực giác–chứng minh.** Năm kết quả chỉ có công thức, không câu nào cho biết vì sao kết quả đúng.
- **Trả lời câu hỏi trung tâm.** Hàng "Ổn định là tối ưu" ghi giả thiết "đánh giá chính xác". Đó là điều kiện của thuật toán; giả thiết của Định lý 04.18 là "$\pi$ ổn định, $\gamma<1$". Hàng này cũng không ghi "phương trình tối ưu có nghiệm".
- Hàng "Cải thiện chính sách" thiếu $\gamma<1$: ma trận $(I-\gamma P_{\pi'})^{-1}$ không âm cần giả thiết này.

**Đề xuất.** Giữ ba cột bắt buộc `Kết quả | Giả thiết không được bỏ | Công thức`. Viết cột "Kết quả" thành một cụm *có nghĩa*: cụm đó giải nghĩa ký hiệu và cho trực giác, mà không cần thêm dòng ký hiệu nội dòng.

| Kết quả | Giả thiết không được bỏ | Công thức |
|---|---|---|
| Một lượt $T_\pi$ kéo hai bảng lại gần $\gamma$ lần | $\gamma<1$ | (giữ) |
| Thay đổi sau một lượt chặn sai số | $\gamma<1$ | $\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$ (viết rõ phần dư thay cho $\Delta_\pi$) |
| Lợi một bước chặn dưới lợi thật | $T_{\pi'}v_\pi\ge v_\pi$, $\gamma<1$ | (giữ) |
| Ổn định thì thỏa phương trình tối ưu; nghiệm tồn tại | $\pi$ ổn định, $\gamma<1$ | $v_\pi=\max_aQ_{v_\pi}(\cdot,a)\Rightarrow v_\pi=v_*$ |
| Một lượt $T_*$ co $\gamma$ lần | $\gamma<1$ | (giữ) |

Hàng 4 đứng trước hàng 5 như hiện nay. Thứ tự đó giữ đúng ranh giới: tính co của $T_*$ chỉ dùng $v_*$ sau khi lặp chính sách đã cho $v_*$ tồn tại. Ước khoảng 55 âm tiết.

### `L04-6-03` cũ (và `L04-6-04` cũ) → `L04-6-04` "Tổng kết: phương pháp, bảo đảm và giới hạn"

**Điểm trừ**
1. **Bảng phương pháp và giới hạn.** Thiếu hai phương pháp: lặp chính sách tổng quát và quy hoạch động bất đồng bộ.
2. **Bảng phương pháp và giới hạn.** Thiếu cột "Bảo đảm" (TB32). Bảo đảm bị tách sang bảng thứ ba `L04-6-04`. Bảng đó lặp lại $\gamma^k$ và chặn phần dư đã có ở `L04-6-02`.
3. **Bảng phương pháp và giới hạn.** Giới hạn không mở cải tiến kế tiếp:
   - "$O(n^2m)$ mỗi lượt" không phải lý do có cập nhật tại chỗ, vì tại chỗ có cùng chi phí;
   - "tốc độ theo thứ tự" là một tính chất, không mở lặp chính sách;
   - "giải hệ mỗi vòng" không khớp liên kết 4 → 5 của bản đồ mạch, tức đánh giá tới hội tụ trong khi chính sách tham lam đã đổi xong.
4. **Mạch dẫn dắt.** Ba bảng liên tiếp có hai cột "Giả thiết không được bỏ" chồng nhau, nên sinh viên phải đối chiếu qua lại.
5. **Mật độ** (ước): bảng bốn hàng hiện có khoảng 75 âm tiết chữ trong ô, đã có nguy cơ vượt 60.

**Đề xuất.** Một bảng, sáu hàng, cột "Điều kiện dừng" đổi thành "Bảo đảm" (ghi kèm điều kiện dừng):

| Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| Đánh giá lặp | $V\leftarrow T_\pi V$, hai bảng | $p,\pi,\gamma$ | $\Delta\le(1-\gamma)\varepsilon$: sai số $\le\varepsilon$ | đọc giá trị cũ |
| Tại chỗ | ghi đè theo thứ tự | $p,\pi,\gamma$, thứ tự | cùng $v_\pi$, cùng hệ số | chỉ cho $v_\pi$ |
| Lặp chính sách | đánh giá, rồi tham lam | $p,\gamma,\pi^{(0)}$ | ổn định: tối ưu | đánh giá tới hội tụ |
| Lặp giá trị | $V\leftarrow T_*V$ | $p,\gamma,V_0$ | sai số $\le\varepsilon$ | số lượt tăng khi $\gamma\to1$ |
| Tổng quát | $\ell$ lượt $T_\pi$, rồi tham lam | $p,\gamma,\ell$ | hai đầu đã chứng minh | quét mọi trạng thái |
| Bất đồng bộ | một trạng thái theo lịch | $p,\gamma$, lịch | vô hạn lần: hội tụ | mỗi bước đọc $p$ |

Mỗi giới hạn mở đúng hàng dưới nó; hàng cuối mở bước tiếp mà không nêu tên bài. Nếu `deck_lint.py` đo vượt 60, tách thành hai trang ba hàng theo chuỗi khối. Khi đó mạch có 9 trang, deck 70/72, thời lượng chia lại (kết quả 1,5; phương pháp 1,5 + 1,5 phút).

### `L04-6-05` Câu hỏi tự kiểm tra
- Câu 1 tốt: kiểm sự phân biệt "ổn định" và "đạt ngưỡng" cùng giả thiết của từng nhãn.
- Câu 2: viết rõ ký hiệu: "$\gamma=0{,}99$, sai số cho phép $\varepsilon=0{,}01$: chọn ngưỡng $\eta$ bằng bao nhiêu? Dừng ở $\eta=0{,}01$ thì chặn sai số bằng bao nhiêu?"
- **Điểm trừ, tiêu chí Câu hỏi tự kiểm tra.** Câu 3 gắn với xe đua và cần một phép quy nạp; nó gần như trùng Bài tập 04.5(c). Câu hỏi này không vận dụng sang tình huống mới và không kiểm một giả thiết.

  Đề xuất thay bằng: "MDP hữu hạn với $\gamma=1$, mọi lượt kết thúc chắc chắn: hàng nào của bảng kết quả mất hiệu lực, và nhãn “đạt ngưỡng” còn cho chặn sai số không?" Câu này trả lời được từ cột "Giả thiết không được bỏ": tính co và chặn phần dư cần $\gamma<1$, và thừa số $1/(1-\gamma)$ không xác định.

  Phương án khác, kiểm giả thiết "biết đúng $p$": "$p$ được ước lượng từ dữ liệu của một hệ thật: nhãn “ổn định” chứng nhận điều gì, và không chứng nhận điều gì?" Chỉ dùng phương án này nếu `L04-4-03` hoặc mạch 4 đã có câu "bảo đảm thuộc MDP mà $p$ mô tả".

### `L04-6-06` Bài tập về nhà
Ổn. Tinh chỉnh: hàng mục 5 có thể ghi "lặp giá trị, tổng quát, bất đồng bộ" để khớp khối 5 của sơ đồ.

### `L04-6-07` Tài liệu tham khảo
Ổn. Dòng "Bài 05: …" xem mục Câu hỏi cho tác giả. Nếu phải bỏ số bài, viết: "Bước tiếp: ước lượng $v_\pi$ từ các lượt quan sát, không cần $p$."

### Ngoài mạch 6 (điểm trừ của Mạch dẫn dắt, theo yêu cầu kiểm trình tự)
- **`L04-2-02` đứng trước `L04-2-03`–`L04-2-06`**, và **`L04-4-04` đứng trước `L04-4-05`, `L04-4-06`**: ý tưởng đi trước tính chất. Cách sửa trong luật:
  - Bài toán 1: chuyển `L04-2-02` (với cập nhật $V_1=(2;1)$) xuống ngay trước listing `L04-2-07`. Nếu `L04-2-03` dùng $V_1$, đổi phép thử co ở đó sang hai bảng bất kỳ $U=(2;2)$, $V=(0;0)$, như Bài tập 04.2(b).
  - Bài toán 2: để định nghĩa $Q_V$ trên trang tính chất đầu, rồi đặt phép tính tay "tham lam theo $v_{\pi_{\mathrm{nh}}}$ cho luôn chậm" ngay sau định lý cải thiện, ngay trước listing `L04-4-07`.
- **`L04-1-07` và `L04-4-03`**: ứng dụng có nguồn của bài là các bài toán lập chính sách nhưng gắn nhãn bài toán 1. Bài toán 2 chỉ có notebook. Cách sửa: ở `L04-4-03` thêm một dòng nguồn "Golabi và cs. (1982); Rust (1987): chính sách bảo trì, chính sách thay động cơ", và giữ CartPole làm tình huống thực hành.

---

## 4. Câu hỏi cho tác giả

1. NT15 đòi "một dòng nối bài sau" ở trang cuối. Quyết định NT-RL-17 ghi "không được nêu tên hay số hiệu bài sau". Dòng "Bài 05: …" ở `L04-6-07` có được miễn không? Phần nhận xét trên không trừ điểm cho dòng này.
2. `order_check.py` đòi bài toán 2 có ba trang `bai-toan`, `vi-du`, `ung-dung` riêng ở đầu mạch 4. Có thể cho một trang mang hai số bài toán (để `L04-1-07` phục vụ cả hai) không? Nếu được, lệch ở bước 3 sửa được mà không cần thêm dòng nguồn ở `L04-4-03`.

---

## 5. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy mạch gom câu trả lời, nhưng ô giới hạn ở `L04-6-01` chưa có chữ và "cần p đầy đủ" đặt sai khối, nên không kể được vì sao có từng khối. Lặp giá trị, tổng quát và bất đồng bộ không kể được từ trang. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: ba câu có điều kiện, nhưng lặp giá trị không có câu trả lời. Lặp chính sách thiếu "đánh giá chính xác" và quy tắc phá hòa. Không có giả thiết MDP hữu hạn, biết $p$, và không nói $v_*$ tồn tại. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng ba bảng chồng nhau. Ở cả hai bài toán, ý tưởng đứng trước tính chất (`L04-2-02`, `L04-4-04`), và ứng dụng có nguồn gắn sai bài toán. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7: thiếu hàng lặp chính sách tổng quát và bất đồng bộ, thiếu cột "Bảo đảm", và ba giới hạn không mở cải tiến kế tiếp. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: phần lớn ký hiệu đọc được, nhưng $\Delta_\pi$, $T_{\pi'}v_\pi-v_\pi$, $Q_{v_\pi}$, $n$, $m$ chưa có nghĩa trên trang (`L04-6-02`, `L04-6-03`). |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7: bảng kết quả chỉ có công thức, không có cụm "vì sao" hay trực giác nào cho năm kết quả. |
| Câu hỏi tự kiểm tra | 8 | Mốc 8: có câu khái niệm tốt và một câu tính ngưỡng, nhưng câu 3 bám ví dụ, không vận dụng sang tình huống mới và không kiểm giả thiết. |
