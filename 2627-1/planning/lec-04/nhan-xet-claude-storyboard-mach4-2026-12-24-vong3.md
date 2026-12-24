# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lặp chính sách", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 16 trang (L04-4-00, L04-4-15, L04-4-01, L04-4-02, L04-4-06, L04-4-03, L04-4-04, L04-4-05, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Lặp chính sách", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-4-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard mạch 4, nhận xét trước, phần chung và §1, §4 của ghi chú. Báo cáo ở dưới.

# Rà soát lần 3: storyboard mạch 4 "Lặp chính sách" (Bài 04, `L04-4-00`–`L04-4-15`)

*Thư mục không có mục 4 (bảng số đếm) của storyboard. Mọi số âm tiết dưới đây là ước lượng, ghi "(ước)". Tôi đếm cả chữ trong ô bảng, chỉ bỏ số.*

---

## Kể lại như sinh viên

*(Chỉ đọc mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Tôi đã tính được giá trị của một chính sách, nhưng con số đó không chỉ ra chính sách nào tốt hơn. Phương trình tối ưu của Bài 03 có phép $\max$, và Bài 03 chưa biết nó có nghiệm không (`L04-4-01`). Thử hết các chính sách thì không được: CartPole rời rạc hóa có $2^{324}$ chính sách tất định (`L04-4-03`). Trong khi đó, trên xe đua, chỉ đổi sang chậm trong một bước ở Mát đã nâng $-\tfrac23$ lên $\tfrac23$ (`L04-4-02`).

Mạch đi theo thứ tự sau:
- định lý bảo đảm rằng lợi một bước kéo theo lợi khi đổi hẳn;
- chọn tham lam theo giá trị nhìn trước;
- lặp chính sách;
- chứng minh nó dừng sau hữu hạn vòng ở một chính sách ổn định, chính sách đó tối ưu, nên phương trình tối ưu có nghiệm;
- trên CartPole, thuật toán dừng sau sáu vòng.

Phần này kể lại được. Còn hai chỗ yếu, chưa đến mức hổng:
- Vì sao mỗi chính sách thử tốn kém: con số $\tfrac23n^3$ mãi đến `L04-4-13` mới xuất hiện.
- `L04-4-01` không còn ý "Bài 03 chỉ kiểm được một ứng viên cho sẵn". Vì vậy khi "định lý chứng nhận của Bài 03" làm bước cuối ở `L04-4-12`, tôi thấy nó hơi bất ngờ.

### 2. Các phương pháp và thuật toán

**a) Liệt kê** (phương pháp trước, `L04-4-03`). Giải hệ cho từng chính sách rồi so sánh. Với $2^{324}$ ứng viên thì không làm được. Kể được.

**b) Định lý cải thiện chính sách** (`L04-4-04`, `L04-4-05`). Đây là tính chất, chưa phải thuật toán.
- *Ý tưởng:* nếu theo chính sách mới một bước rồi quay về chính sách cũ không thiệt ở trạng thái nào, thì theo chính sách mới mãi mãi cũng không thiệt.
- *Bằng lời:*
  - Ở mỗi trạng thái, đo lợi một bước $d(s)$.
  - Nếu $d$ không âm ở mọi nơi, giá trị thật tăng ít nhất một lượng $d$.
  - Chỗ nào $d>0$ thì giá trị tăng chặt ở đó.
  - Trên xe đua, chỉ đổi Mát sang chậm cho $d=(\tfrac43;0)$ và lợi thật $(\tfrac83;0)$. Nóng có $d=0$ và giá trị giữ nguyên $-10$.
- *Vì sao đúng:* hình cột chồng cho thấy lợi thật là $d$ cộng các lần nhận lại $d$, mỗi lần nhân thêm $\gamma$: $\tfrac43+\tfrac23+\tfrac13+\dots=\tfrac83$. Mọi đoạn đều không âm.
- *Chỗ chưa kể được:*
  - Dòng (1) của `L04-4-05`: hiệu giá trị bằng nghịch đảo nhân $d$ là nhờ phép biến đổi nào? Mục "Nghịch đảo của Bài 03" không nói phải viết cả $v_{\pi'}$ lẫn $v_\pi$ qua cùng một nghịch đảo rồi trừ. **Không rút ra được từ trang chiếu (`L04-4-05`).**
  - Phản ví dụ "giá trị về $(2;2)$, giảm cả ở Nóng": giảm từ bao nhiêu? $v_{\pi_1}=(\tfrac72;\tfrac52)$ không có trên trang, $d<0$ không có số, và trang không nói dòng nào của chứng minh gãy. **Không rút ra được từ trang chiếu (`L04-4-05`).**
  - $d=(\tfrac43;0)$ ở `L04-4-04` chỉ có đường tính trên hình `L04-4-02`. $v_{\pi_2}=(2;-10)$ xuất hiện mà không nói lấy từ đâu. Tôi đoán được đó là bảng giá trị ở phần mở đầu.

**c) Cải thiện tham lam theo giá trị nhìn trước** (`L04-4-06`)
- *Ý tưởng:* với mỗi hành động, cộng thưởng bước đầu với giá trị chiết khấu của trạng thái kế đọc từ bảng, rồi chọn ô lớn nhất mỗi hàng.
- *Bằng lời:*
  - Lấy $V$ của luôn nhanh và tính bốn ô.
  - Ô viền (hành động đang chọn) bằng đúng cột $V$.
  - Ô đậm không nhỏ hơn ô viền, nên chính sách chọn ô đậm thỏa giả thiết của định lý.
  - Kết quả là luôn chậm.
- *Vì sao giải được:* dòng "Trực quan." nói rõ. Có dòng thay số $Q_V(\mathrm M,\mathrm{ch})=\tfrac23$ ngay trên trang. **Kể được.**
- *Khác trước:* đánh giá chỉ cho con số. Ở đây con số đó quyết định hành động.

**d) LẶP-CHÍNH-SÁCH** (`L04-4-07`–`L04-4-13`)
- *Ý tưởng:* đánh giá chính xác, cải thiện tham lam, lặp lại tới khi không trạng thái nào đổi.
- *Bằng lời:*
  1. Bắt đầu từ một chính sách tất định.
  2. Tính giá trị chính xác của nó.
  3. Ở mỗi trạng thái, tính giá trị nhìn trước của mọi hành động. Hành động cũ đã lớn nhất thì giữ, nếu không thì đổi sang hành động lớn nhất.
  4. Không trạng thái nào đổi thì trả kết quả với nhãn "ổn định". Hết ngân sách thì trả chính sách vừa đánh giá với nhãn "chưa chứng nhận".

  Trên xe đua: luôn nhanh → luôn chậm → $\pi_1$, ba lần đánh giá, giá trị tăng qua mỗi vòng. Trên CartPole: số ô đổi là 173, 87, 23, 10, 1, 0, rồi dừng.
- *Vì sao giải được:*
  - Mỗi bước cải thiện thỏa giả thiết định lý, nên giá trị không giảm.
  - Giữ khi hòa nên chỗ nào đổi cũng có $d(s)>0$, giá trị tăng chặt ở đó, và không chính sách nào gặp lại. Có hữu hạn chính sách, nên thuật toán dừng.
  - "Ổn định" là "ô đang chọn đạt cực đại" (chú thích listing, `L04-4-11`). Khi đó $v_\pi$ thỏa phương trình tối ưu, nên $\pi$ tối ưu và phương trình có nghiệm.
- *Chỗ chưa kể được:*
  - **"Tăng chặt ở một chỗ" ⇒ "không gặp lại":** mắt xích còn thiếu là dãy không giảm ở mọi trạng thái, nên quay lại chính sách cũ buộc mọi bước giữa phải đứng yên. **Không rút ra được từ trang chiếu (`L04-4-12`, mục 1).**
  - **Số vòng:** `L04-4-10` ghi $I\le\prod_s\lvert\mathcal A(s)\rvert$ với $I$ là số vòng, còn `L04-4-12` ghi $I+1\le\prod_s\lvert\mathcal A(s)\rvert$. Hai trang mâu thuẫn. Với cách đặt $I$ của `L04-4-10`, bản ở `L04-4-12` sai: MDP một trạng thái, hai hành động, bắt đầu ở hành động kém cho $I=2$ nhưng $\prod=2$. **Không rút ra được từ trang chiếu (`L04-4-10`/`L04-4-12`).**
  - **$I_{\max}$:** "$\le I_{\max}$" nằm trong vế kết luận của display `L04-4-10`. Tôi đọc nó như một điều được chứng minh, không phải một giả thiết.
  - **Dung sai $\tau$:** "Làm tròn phá hòa" không nói hậu quả: đổi qua lại giữa hai hành động đồng hạng, thuật toán không dừng. **Không rút ra được từ trang chiếu (`L04-4-09`).**
  - **Chi phí bước cải thiện ($O(n^2m)$) và tổng chi phí trên CartPole:** **không rút ra được từ trang chiếu (`L04-4-13`).** Trang chỉ có "giải hệ $\tfrac23n^3$".
  - **Vì sao phải đánh giá lại sau mỗi lần cải thiện:** câu nối "Đánh giá, cải thiện, lặp lại" ở `L04-4-07` chỉ kể việc làm. Lý do (giá trị mới khác, nên bảng $Q_V$ cũ không còn đúng) tôi phải suy ra từ `L04-4-04`.
- *Khác trước:* liệt kê thử mọi chính sách. Thuật toán này đi trên một dãy giá trị không giảm và dừng sau rất ít vòng (hình `L04-4-10`, `L04-4-13`).

### 3. Các công thức chính

- **Phương trình tối ưu** (`L04-4-01`):
  - $\max_a$ chọn hành động tốt nhất; $\sum p$ lấy trung bình theo kết quả; $r$ là thưởng; $\gamma v(s')$ là phần còn lại.
  - Trang chỉ "Nhắc lại:", không có chú giải số hạng. Đủ với người đã học Bài 03. Không có dòng thay số, nhưng `L04-4-11` thế số về sau.
- **$d(s)$ và kết luận định lý** (`L04-4-04`):
  - $\sum_a\pi'q_\pi$ là lợi tức khi theo chính sách mới một bước rồi theo chính sách cũ; trừ $v_\pi$ ra lợi một bước.
  - $v_{\pi'}-v_\pi\ge d$: lợi thật không nhỏ hơn lợi một bước.
  - Thay số: hiệu thật $(\tfrac83;0)$ có trên trang. Đường tính của $d=(\tfrac43;0)$ thì không, phải lật lại `L04-4-02`.
- **Chuỗi Neumann** (`L04-4-05`):
  - $d=T_{\pi'}v_\pi-v_\pi=\sum_a\pi'q_\pi-v_\pi$ đã nối được với giả thiết. Kể được.
  - $\gamma^kP_{\pi'}^kd$ là "nhận lại $d$ mỗi lần về Mát, nhân $\gamma$" (hình). Kể được.
  - Dòng (1) thì không (xem 2b).
- **$Q_V(s,a)$** (`L04-4-06`): (1) là thưởng của $a$; (2) là phần còn lại theo bảng; có $Q_{v_\pi}=q_\pi$ và dòng thay số. **Kể được đầy đủ.**
- **$I\le\prod_s\lvert\mathcal A(s)\rvert$** (`L04-4-10`): đó là số chính sách tất định ("$2\cdot2=4$ chính sách" trên hình). Kể được, nhưng $I$ ở `L04-4-12` thì không, do mâu thuẫn chỉ số.
- **Ổn định ⇒ phương trình tối ưu** (`L04-4-11`): vế trái là ô đang chọn đạt cực đại, tức $\pi'=\pi$ của listing; vế phải là phương trình tối ưu; thế số $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72=v_{\pi_1}(\mathrm M)$. **Kể được đầy đủ.**
- **$\tfrac23n^3$** (`L04-4-13`): chi phí giải hệ mỗi vòng. Không có thay số $n=324$ và không có số hạng của bước cải thiện.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Trang | Đề xuất lần trước | Bản này | Đánh giá |
|---|---|---|---|
| `4-01` | nêu tên phương trình tối ưu và ý "có $\max$" | "**Nhắc lại:** phương trình tối ưu, Bài 03 chưa rõ có nghiệm:" cùng display đủ $\max$ | **Tốt.** Đích (c) của `4-11` khớp. Nhưng mất ý "chỉ kiểm một ứng viên". |
| `4-02` | dòng cầu "Đổi ở mọi bước: chưa có bảo đảm"; gốc cây ghi $q_{\pi_{\mathrm{nh}}}$; đổi tiêu đề | đủ cả ba | **Tốt.** Bốn phép tính trên nhánh đều đúng. |
| `4-03` | dòng ứng dụng thực tế (Golabi 1982); hình CartPole; bớt $\hat p$ | chỉ bỏ $\hat p$ ("từ mẫu") | **Chưa làm** phần chính. Bước 3 vẫn chỉ có notebook. |
| `4-04` | thêm "MDP hữu hạn"; ≤ 4 công thức nội dòng; "Ý nghĩa:" có $v_{\pi_2}$ | đủ; 3 công thức nội dòng | **Tốt.** Còn thiếu đường tính của $d$. |
| `4-05` | rút `ol`; nhãn hình; phản ví dụ có số; nối $d$ với $T_{\pi'}$ | `ol` rút; $d=T_{\pi'}v_\pi-v_\pi=\sum\pi'q_\pi-v_\pi$ trong display | **Phần lớn.** Phản ví dụ chỉ thêm "$(2;2)$", không có $d(\mathrm M)$ hay $v_{\pi_1}$. Dòng (1) vẫn nén. |
| `4-06` | dòng thay số trên trang; "$V=v_{\pi_{\mathrm{nh}}}$" lên trang; "ra luôn chậm" | đủ | **Tốt.** |
| `4-07` | dải hình vòng lặp; Đầu vào đủ; rút chú thích | Đầu vào có "MDP hữu hạn ($p$)"; chú thích trái rút; "▷ ô đang chọn đạt cực đại" nối với ổn định | **Một nửa.** Chưa có hình vòng lặp. Chú thích "▷ giữ khi hòa → đổi thì tăng chặt" ở cột phải vẫn dài (dòng khoảng 85 ký tự). |
| `4-09` | lý do cho từng dòng | dòng 2, 3 có lý do | **Phần lớn.** Dòng 1 thiếu hậu quả. |
| `4-10` | $\gamma<1$, $I_{\max}\ge\prod$; trục, tọa độ, "2·2 = 4", bỏ "tăng chặt" | đủ hình; $\gamma<1$ có; $I_{\max}$ chuyển vào display kết luận | **Phần lớn.** $I_{\max}$ đặt sai vai (xem trên). |
| `4-11` | "MDP hữu hạn"; "$\Leftrightarrow\pi'=\pi$"; "Ý nghĩa:" ghi "$=v_{\pi_1}$" | đủ | **Tốt.** |
| `4-12` | thay $\lneq$; mục (1) có "$d(s)>0$" và giữ khi hòa; hình chuỗi | $\lneq$ bỏ; mục (1) có; chưa có hình | **Phần lớn**, nhưng **có lỗi mới**: "$I+1\le\prod$" mâu thuẫn với `4-10`. |
| `4-13` | chi phí mỗi vòng; số trên cột; "giữ cột trung bình" | có "giải hệ $\tfrac23n^3$"; số trên cột có | **Một nửa.** Thiếu $O(n^2m)$ và tổng chi phí. |
| `4-14` | (tùy chọn) dòng lý do dưới bảng | không | Không ảnh hưởng. |

Các lỗi nặng của lần trước đã được sửa: giả thiết rơi ở hai định lý, ký hiệu $\lneq$, dòng thay số của $Q_V$ cách bốn trang, phép kiểm $\pi'=\pi$ chưa nối với "ổn định". Phần còn lại tập trung ở `4-05` (dòng 1, phản ví dụ), cụm dừng hữu hạn `4-10`/`4-12` (chỉ số $I$, vai của $I_{\max}$, mắt xích "không gặp lại") và chi phí ở `4-13`.

---

## Kiểm trình tự NT-RL-14 (hai bài toán)

*Bài toán 1 chỉ kiểm được qua bảng ánh xạ 1.5 và bản đồ mạch của `storyboard-chung.md`, vì không có storyboard mạch 2, 3, 5.*

| Bước | Bài toán 1 (theo ánh xạ) | Bài toán 2 (mạch 4) |
|---|---|---|
| Mở đầu: giới hạn Bài 03, hai bài toán, xe đua, ứng dụng | Bản đồ mạch 1 có đủ: giải hệ $\tfrac23n^3$, có $\max$, "chứng nhận một ứng viên, không tìm", sự tồn tại nghiệm chưa chứng minh; `1-06` xe đua; `1-07` ba ứng dụng có nguồn. Đạt. | `4-01` nhắc phương trình có $\max$ và chưa rõ nghiệm. |
| 1 bài toán | `1-05` | `4-01`. Đúng. |
| 2 ví dụ | `1-06` | `4-02`, ví dụ chung. Đúng. |
| 3 ứng dụng có nguồn | `1-07` | `4-03`: CartPole notebook, là bài thực hành chứ không phải ứng dụng thực tế. **Lệch nhẹ.** |
| 4 tính chất | `2-01`–`2-04` | `4-04`, `4-05`, đứng trước ý tưởng. Đúng. |
| 5 ý tưởng + cập nhật tính tay | `2-05` | `4-06`, có $Q_V(\mathrm M,\mathrm{ch})=\tfrac23$ trên trang. Đúng. |
| 6 listing → chạy tay | `2-06` → `2-07` | `4-07` → `4-08`; mỗi lượt bấm ứng với một hàm con. Đúng. |
| 7 cài đặt | `2-08` | `4-09`, không có mã. Đúng. |
| 8 đánh giá | `2-09`, `2-10` | `4-10`–`4-13`: điểm dừng và tính tối ưu đủ; **chi phí thiếu bước cải thiện $O(n^2m)$**. Chệch–phương sai không áp dụng cho quy hoạch động chính xác, không trừ. |
| 9 cải tiến | mạch 3, mở bằng "$V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$" (có số) | mạch 5: lặp giá trị mở bằng "9 lượt" (có số). Với lặp chính sách tổng quát (`5-08`) và bất đồng bộ (`5-09`) thì không thấy con số giới hạn trong phần chung. Cần kiểm ở storyboard mạch 5. |
| 10 câu hỏi, bài tập | `2-11`, `2-12`; `3-06`, `3-07` | `4-14` ("Câu hỏi:"), `4-15` (đề, không lời giải). Bài tổng hợp có lời giải ở `5-11`–`5-14`, cuối mạch nội dung cuối. Đúng. |

Thêm một điểm của Mạch dẫn dắt: luật buộc thứ tự `4-02` → `4-03` → `4-04`, nên dòng cầu "Đổi ở mọi bước: chưa có bảo đảm" bị trang ứng dụng chen giữa. `4-04` mở thẳng bằng "**Định lý.**", không có gì nhắc lại câu hỏi đó. Sửa được bằng tiêu đề, không tốn âm tiết (xem góp ý `4-04`).

## Ranh giới với Bài 02–03, giả thiết, sự tồn tại

- **Không định nghĩa lại: đạt.**
  - Phương trình tối ưu ở `4-01` là "Nhắc lại:". Định lý viết bằng $q_\pi$. "Tham lam" và "định lý chứng nhận của Bài 03" chỉ được gọi tên.
  - $Q_V$ và "chính sách ổn định" là khái niệm mới, mỗi cái ở một trang.
- **Giả thiết: gần đạt.**
  - `4-04`, `4-11`: MDP hữu hạn, $\gamma<1$. Đúng ghi chú.
  - `4-07`: Đầu vào có MDP hữu hạn, $p$, $\gamma<1$. Đúng.
  - `4-10`: điều kiện $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$ của Mệnh đề 04.17 là giả thiết, nhưng đang nằm trong vế kết luận của display. Cần chuyển lên dòng "**Mệnh đề.**".
- **Sự tồn tại: đạt.**
  - `4-01` dùng $v_*$ như đích, theo nghĩa cận trên của Bài 03.
  - Chuỗi ở `4-12` đi một chiều: dãy không giảm, không lặp → có chính sách ổn định → thỏa phương trình tối ưu → chứng nhận Bài 03 cho $v_\pi=v_*$.
  - (c) của `4-11` dẫn mệnh đề dừng. Không bước nào giả thiết trước rằng phương trình có nghiệm.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

**`L04-4-12`** (ước 30/50; 1 công thức nội dòng). Đây là chỗ cần sửa trước, vì có một khẳng định sai.
- Display dòng (1): thay "$I+1\le\prod_s\lvert\mathcal A(s)\rvert$" bằng "$\pi^{(0)},\dots,\pi^{(I-1)}$ đôi một khác $\Rightarrow I\le\prod_s\lvert\mathcal A(s)\rvert$", khớp `4-10`.
- Mục (1): "Giữ khi hòa: chỗ đổi có $d(s)>0$, tăng chặt ở đó; dãy không giảm, quay lại chính sách cũ thì phải đứng yên: không gặp lại." (ước +9 âm tiết)
- Mục (2): "Ổn định: ô đang chọn đạt cực đại và bằng $v_\pi(s)$." Thêm 1 công thức nội dòng, cùng hình ảnh "ô viền = cột $V$" của `4-06`.
- Mục (3): "Bài 03: bảng thỏa phương trình tối ưu là $v_*$." Thay cho tên định lý trần trụi.
- Tổng ước 43/50; 3 công thức nội dòng.

**`L04-4-10`** (ước 30/40)
- Dòng giả thiết: "**Mệnh đề.** MDP hữu hạn, $\gamma<1$, đánh giá chính xác, giữ hành động cũ khi hòa, $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$:"
- Display: bỏ "$\le I_{\max}$"; viết "$I\le\prod_s\lvert\mathcal A(s)\rvert;\ \ v_{\pi^{(i+1)}}\ge v_{\pi^{(i)}},\ v_{\pi^{(i+1)}}\ne v_{\pi^{(i)}}\ \ (i+1<I)$".
- Hình: từ mỗi chấm đã đi qua, tô nhạt góc phần tư phía trên–bên phải và chú thích "không giảm" (3 âm tiết). Chấm kế luôn nằm trong góc tô, không trùng đỉnh góc; chấm cũ nằm ngoài góc mới. Hình khi đó tự nói "không giảm ở mọi trạng thái", "không đứng yên" và "không quay lại", mà không cần nhãn "tăng chặt".

**`L04-4-05`** (ước 32 → 39/40; giữ 4 công thức nội dòng)
- Display dòng (1): chèn bước giữa "$=(I-\gamma P_{\pi'})^{-1}\bigl[r_{\pi'}-(I-\gamma P_{\pi'})v_\pi\bigr]$" trước "$=(I-\gamma P_{\pi'})^{-1}d$". Display không tính âm tiết.
- `ol` (1): "Cả hai giá trị qua nghịch đảo của Bài 03."
- "**Lưu ý:** từ $\pi_1$, đổi Mát sang chậm: $d(\mathrm M)=\tfrac{11}4-\tfrac72<0$; giá trị $(\tfrac72;\tfrac52)\to(2;2)$, giảm cả ở Nóng." Bỏ "$\gamma<1$" khỏi `ol` (2) nếu cần giữ trần 4 công thức nội dòng: "Hội tụ; mọi số hạng không âm", vì $\gamma<1$ đã có trong giả thiết của `4-04`.
- Hình: thêm nhãn cột Nóng "$d=0$, không về Mát" (nhãn công thức cộng 3 âm tiết).
- Vẫn nên kiểm bố cục trên khung 1280×720: display ba dòng, `ol` và hình 760 px trên cùng một trang.

**`L04-4-13`** (ước 30 → 34/40)
- Câu nối: "Mỗi vòng: giải hệ $\tfrac23n^3\approx2{,}3\cdot10^7$, cải thiện $O(n^2m)$; số vòng thật:" (2 công thức nội dòng). Bước 8 khi đó có đủ chi phí.
- Dòng kết quả: "Chính sách tìm được giữ cột 343,4 bước (tối đa 500)."

**`L04-4-09`** (ước 38/40). Dòng 1 viết lại cùng độ dài: "Sai số làm tròn phá hòa, gây đổi qua lại: lệch ≤ $\tau=10^{-9}$ coi là hòa." "Giữ hành động cũ" đã có trên listing.

**`L04-4-08`** (ước 40–43/40 nếu đếm chữ trong ô bảng; cần đo lại)
- "**Nhắc lại:** … $V$ như bảng mở đầu" mơ hồ, vì `4-06` cũng có bảng. Đổi thành "$V$ giải hệ như ở phần mở đầu".
- Trực quan hóa vòng lặp mà không tốn trang: trong bảng, viền ô $Q_V$ của hành động đang chọn (như `4-06`); vẽ mũi tên cong từ ô $\pi'$ của hàng $i$ sang ô $\pi$ của hàng $i+1$, nhãn "đánh giá lại" (4 âm tiết). Ở vòng 3, ô viền trùng ô đậm ở cả hai hàng, đúng nghĩa "ổn định". Đây là dải vòng lặp mà lần trước đề xuất cho `4-07`; đặt ở đây đỡ chật hơn.
- Nếu trang vượt trần, rút "cặp $Q_V(s,\cdot)$: (chậm; nhanh)" vào tiêu đề cột.

**`L04-4-07`**
- Cột phải: tách chú thích dài. "nếu $Q(s,\pi(s))=\max_aQ(s,a)$: $\pi'(s)\leftarrow\pi(s)$ ▷ hòa: giữ" và "ngược lại: … ▷ đổi: $d(s)>0$". Mỗi dòng khi đó dưới khoảng 60 ký tự.
- Chú thích của `ĐÁNH-GIÁ`: "▷ giải hệ: $V=v_\pi$, nhãn là chứng nhận". Sinh viên biết ngay đây không phải ĐÁNH-GIÁ-LẶP có ngưỡng của mạch 2.

**`L04-4-04`** (ước 32/40)
- Tiêu đề (không tính âm tiết): "Từ đổi một bước đến đổi hẳn: định lý cải thiện chính sách". Đưa "(policy improvement theorem)" xuống sau "**Định lý.**" (ước 37/40). Tiêu đề nhận lại câu hỏi mà `4-02` bỏ ngỏ.
- Display "Ý nghĩa:" viết hai dòng `aligned`: "$d=(\tfrac23+\tfrac23;\,-10+10)=(\tfrac43;0)$" rồi dòng hiệu thật hiện có.

**`L04-4-03`** (ước 29 → 37/40)
- Bỏ hàng "Cần tìm" (tiêu đề `4-01` đã nói). Rút ô Mốc thành "theo dấu góc: 43,6 bước".
- Thêm nguồn: "Cùng bài toán ngoài thực tế: bảo trì mặt đường Arizona (Golabi và cộng sự, 1982)." Ghi chú diễn giả nói đó là bài toán điều khiển khi biết mô hình, giải bằng quy hoạch tuyến tính.

**`L04-4-11`** (ước 48/50; đã đủ 4 công thức nội dòng)
- Đổi tiêu đề thành "Tính đúng: chính sách ổn định là tối ưu". Cùng trần 50 và đúng tên hơn: đây là tính đúng của kết quả trả về, không phải hội tụ.
- Không thêm công thức nội dòng.

**`L04-4-01`** (tùy chọn, nếu số đo cho phép): "**Nhắc lại:** phương trình tối ưu; Bài 03 chỉ kiểm một ứng viên, chưa rõ có nghiệm:". Câu này báo trước vai của bước (3) ở `4-12`.

**`L04-4-02`, `4-06`, `4-14`, `4-15`**: không cần sửa.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- `L04-4-01`: mất ý "Bài 03 chỉ kiểm được một ứng viên cho sẵn". Chi phí của mỗi phép thử (giải hệ) chỉ xuất hiện ở `4-13`. Mức nhẹ.

**Hiểu trực quan thuật toán**
- `L04-4-12` mục (1): thiếu mắt xích "dãy không giảm ⇒ quay lại thì đứng yên ⇒ không gặp lại".
- `L04-4-10`/`L04-4-12`: hai chặn số vòng mâu thuẫn ($I$ và $I+1$).
- `L04-4-09` dòng 1: không nói hậu quả của sai số làm tròn.

**Mạch dẫn dắt**
- `L04-4-13`: **lệch bước 8**, chi phí thiếu bước cải thiện $O(n^2m)$ và tổng chi phí.
- `L04-4-03`: **lệch nhẹ bước 3**, chưa có ứng dụng thực tế có nguồn.
- `L04-4-03` → `L04-4-04`: câu hỏi "đổi hẳn có bảo đảm không" không được nhắc lại ở trang định lý.
- `L04-4-11`: tiêu đề "Hội tụ:" cho một kết quả về tính đúng.

**Trực quan hóa**
- `L04-4-07`/`L04-4-08`: vòng đánh giá → cải thiện → đánh giá lại, quá trình trung tâm của mạch, vẫn chỉ có câu nối bằng chữ.
- `L04-4-10`: hình chưa cho thấy vì sao không quay lại (thiếu vùng "không giảm").
- `L04-4-12`: chuỗi tồn tại chỉ có chữ. Chấp nhận được nếu hình `4-10` mang ý "không gặp lại".

**Liên kết ví dụ–toán**
- `L04-4-04`: $d=(\tfrac43;0)$ không có đường tính trên trang.
- `L04-4-05`: phản ví dụ thiếu $v_{\pi_1}$ và $d(\mathrm M)$, nên chữ "giảm" không có đối chiếu.
- `L04-4-12`: $I$ không còn cùng nghĩa với `4-10`.

**Cân bằng trực giác–chứng minh**
- `L04-4-12`: "$I+1\le\prod_s\lvert\mathcal A(s)\rvert$" sai với cách đặt $I$ của `4-10`.
- `L04-4-10`: $I_{\max}\ge\prod$ là giả thiết nhưng đang viết như kết luận.
- `L04-4-05` dòng (1): bước đại số then chốt của ý tưởng chứng minh bị nén thành "Nghịch đảo của Bài 03".

**Từ lý thuyết đến thuật toán**
- Không có điểm trừ đáng kể. Mọi dòng listing đều gắn với một tính chất hoặc một lưu ý cài đặt. Còn tinh chỉnh: chú thích `ĐÁNH-GIÁ` nên nói "giải hệ"; chú thích cột phải quá dài (`L04-4-07`).

## Câu hỏi cho tác giả

1. **Chu trình khi đổi lúc hòa** (`L04-4-10`, `L04-4-12`). Ví dụ trừ $c=\tfrac{25}2$ vào mọi thưởng là cách tham số hóa thứ hai của xe đua, nên TB25 không cho nó lên mặt trang dưới dạng tính tay. Tác giả có muốn cho phép một dòng kết quả ("trừ $\tfrac{25}2$ mọi thưởng: $\pi_1$ và luôn nhanh hòa; đổi khi hòa thì lặp mãi") ở `4-09` hoặc `4-12` không? Điểm này không tính vào điểm.
2. **Nhãn bài toán của `L04-1-07`.** Golabi (1982) là bài toán điều khiển khi biết mô hình nhưng đang được gắn cho bài toán 1. Có muốn gắn `L04-1-07` cho cả hai bài toán (sửa ở mạch 1) không? Dòng nguồn đề xuất cho `L04-4-03` không phụ thuộc câu trả lời.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ `4-01`–`4-03`; thiếu ý "Bài 03 chỉ kiểm một ứng viên", và mục Kể lại còn chỗ hổng ở ý 2 nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước, lý do tham lam thỏa định lý và "ổn định = ô đang chọn đạt cực đại" đều kể được; mắt xích "không gặp lại" (`4-12`) và hậu quả của làm tròn (`4-09`) chưa có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự mười bước đúng và chuỗi tồn tại đi một chiều; còn lệch nhẹ bước 8 (thiếu chi phí cải thiện ở `4-13`) và bước 3 (`4-03` chưa có ứng dụng thực tế). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây nhìn trước, cột chồng Neumann, mặt phẳng giá trị và cột CartPole đều mang ý chính; vòng đánh giá ↔ cải thiện vẫn viết bằng chữ, hình `4-10` chưa cho thấy vì sao không quay lại. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $Q_V$, ổn định và hiệu thật đều có dòng thay số trên trang; $d$ ở `4-04` và phản ví dụ ở `4-05` còn thiếu số, $I$ ở `4-12` lệch nghĩa với `4-10`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: ba kết quả đều có trực giác trên xe đua và ý tưởng chứng minh, nhưng `4-12` có chặn $I+1\le\prod$ sai, `4-10` viết giả thiết $I_{\max}$ thành kết luận, và dòng (1) của `4-05` bị nén. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing gắn với định lý cải thiện, định nghĩa ổn định hay lưu ý cài đặt; chỉ còn tinh chỉnh chú thích `ĐÁNH-GIÁ` và độ dài dòng ở cột phải `4-07`. |
