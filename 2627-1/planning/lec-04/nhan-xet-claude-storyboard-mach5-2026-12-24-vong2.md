# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 17 trang (L04-5-00, L04-5-14, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-4-12, L04-5-07, L04-6-04, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Lặp giá trị và các biến thể", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-5-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 "Lặp giá trị và các biến thể", Bài 04, bản sau chỉnh sửa (L04-5-00 … L04-5-14)

Tài liệu đã đọc: `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` (mục 1–2), và `ghi-chu.md` (mục 4.4, mục 5, Bài tập 04.5–04.6, Ví dụ 04.6, Đọc thêm "Lặp chính sách cải biên").

Thư mục làm việc không có mục 4 (bảng số đếm). Vì vậy mọi số âm tiết dưới đây là ước lượng của tôi, ghi "(ước)", và cần đo lại bằng `deck_lint.py`.

Tôi đã tính lại mọi số trên mặt trang:
- vết chạy ba lượt ở L04-5-05;
- 9 lượt đánh giá luôn chậm ở L04-5-01;
- $T_*V=(\tfrac23;-\tfrac53)$ ở L04-5-02;
- 4,83 và 4,17 ở L04-5-06;
- 13, 7, 5 vòng ở L04-5-08;
- hai bước tại chỗ 2 và $\tfrac32$ ở L04-5-09;
- giới hạn $\tfrac83$ ở L04-5-10;
- bảng lời giải ở L04-5-14.

Tất cả khớp ghi chú. Một số mà hình dự kiến ngầm đòi lại không đúng: lịch "ưu tiên phần dư" trên xe đua không phải lịch không đều. Xem đề xuất 5.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Ở mạch trước, nếu lặp chính sách đánh giá luôn chậm bằng lượt quét, bắt đầu từ giá trị của luôn nhanh, thì cần 9 lượt để sai số xuống dưới 0,01. Thế nhưng chính sách tham lam theo bảng đã là $\pi_1$ ngay sau lượt 1 (hình L04-5-01), nên tám lượt sau chỉ làm bảng đúng hơn mà không đổi quyết định.

Mạch này đi qua các bước:
- gộp cải thiện vào mỗi lượt bằng phép cực đại (toán tử $T_*$);
- chứng minh $T_*$ co, nên lặp giá trị hội tụ về $v_*$ và có phép dừng có bảo đảm;
- so sánh với lặp chính sách, rồi đặt cả hai làm hai đầu của một trục "lượng đánh giá mỗi vòng" (lặp chính sách tổng quát);
- cuối cùng bỏ cả yêu cầu quét đủ: mỗi bước chỉ cập nhật một trạng thái theo một lịch, miễn mỗi trạng thái được chọn vô hạn lần.

Lý do của bước cuối có trên trang: "324 ô, cả ô đã gần đúng".

Chỗ còn kẹt:
- Trên xe đua, tôi không thấy lợi ích của việc chọn ô có phần dư lớn. Dải "ưu tiên phần dư" của hình không có số: **không rút ra được từ trang chiếu (L04-5-09).**

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 … L04-5-07)
- *Ý tưởng:* trong mỗi lượt quét, ở mỗi trạng thái, lấy giá trị nhìn trước lớn nhất theo hành động thay cho kỳ vọng theo một chính sách cố định.
- *Các bước:*
  - Từ bảng hiện có, tính giá trị nhìn trước của mọi cặp trạng thái–hành động.
  - Ở mỗi trạng thái, giữ giá trị lớn nhất làm bảng mới và ghi lại hành động đạt nó (hòa thì lấy chỉ số nhỏ nhất).
  - Đo thay đổi lớn nhất giữa bảng mới và bảng cũ; đó là phần dư.
  - Nếu phần dư không vượt ngưỡng: trả bảng, chính sách tham lam, phần dư, số lượt, nhãn "đạt ngưỡng".
  - Nếu hết ngân sách: trả các thứ ấy với nhãn chưa đạt.
  - Không thì thay bảng và quét tiếp.
- *Vì sao giải được:*
  - Hai cực đại cách nhau không quá chênh lệch lớn nhất giữa hai hàm (hình L04-5-03), nên $T_*$ co với hệ số $\gamma$.
  - Vì vậy sai số giảm ít nhất $\gamma$ lần mỗi lượt (L04-5-06 b), và phần dư chia $1-\gamma$ chặn sai số (L04-5-06 c).
  - $v_*$ là điểm bất động: tồn tại nhờ chính sách ổn định, duy nhất nhờ tính co.
  - Bảng chạy tay L04-5-05 cho thấy cả sai số lẫn phần dư giảm ít nhất một nửa mỗi lượt.
- *Khác phương pháp trước:* chỉ dòng quét của đánh giá lặp đổi; chú thích trong listing ghi lại dòng cũ $\sum_a\pi(a\mid s)Q(s,a)$.
- *Chỗ kẹt:*
  - Phép tính tay duy nhất của L04-5-01 cho $\max\{\tfrac23,-\tfrac23\}=\tfrac23$, đạt ở chậm, tức đúng số mà đánh giá luôn chậm cho. Tôi không thấy trên số "cải thiện ngay trong lượt" khác gì. Chỗ hai cách tách nhau (lượt 2 ở Mát: $\tfrac43$ so với $\tfrac74$) nằm trong bảng L04-5-05, nhưng không trang nào chỉ ra. **Không rút ra được (L04-5-01, L04-5-05).**
  - Chọn $\eta$ thế nào để sai số $\le\varepsilon$: $\varepsilon$ chỉ xuất hiện ở ô bảng L04-5-07, và $\eta=(1-\gamma)\varepsilon$ không có trên trang nào của mạch. **Không rút ra được (L04-5-04, L04-5-06, L04-5-07).**
  - Ở L04-5-05, "cặp ghi (chậm; nhanh)" nhưng cột $V_k$ cũng là cặp có dấu chấm phẩy, theo thứ tự (Mát; Nóng). Tôi phải đoán cột nào theo thứ tự nào.

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* giữ một cặp chính sách–bảng, xen kẽ đánh giá và cải thiện. Các thuật toán khác nhau ở số lượt đánh giá $\ell$ trước mỗi lần cải thiện.
- *Các bước:* cải thiện (đặt chính sách tham lam theo bảng) rồi chạy $\ell$ lượt đánh giá chính sách vừa chọn, lặp lại.
- *Vì sao lặp giá trị ở $\ell=1$:* nhãn hình "cải thiện + một lượt $T_\pi$". Tôi phải tự nối "cực đại = chọn tham lam rồi tính một lượt theo hành động đó"; điều này không được nói ở trang định nghĩa $T_*$ (L04-5-02).
- *Chỗ kẹt:*
  - Hình ghi 13, 7, 5, 3 vòng, nên tôi kết luận $\ell$ càng lớn càng nhanh. Trang không nói tổng số lượt quét gần như không đổi (13, 14, 15 lượt; ghi chú, Đọc thêm). **Không rút ra được, và dễ hiểu sai (L04-5-08).**
  - Định nghĩa ghi "xen kẽ đánh giá một phần, cải thiện", nhưng đầu phải của trục là "giải hệ", tức đánh giá đủ. Lặp chính sách có thuộc khung không: hai chỗ mâu thuẫn.
  - Khung, hay điểm giữa trục, có bảo đảm gì: **không rút ra được (L04-5-08).**
  - Một vòng với $\ell=2$ chạy ra sao trên xe đua: không có bước tính tay. **Không rút ra được (L04-5-08).**

**Quy hoạch động bất đồng bộ** (L04-5-09, L04-5-10)
- *Ý tưởng:* mỗi bước chỉ cập nhật một trạng thái do lịch chọn, bằng $T_*$ hay $T_\pi$, đọc bảng hiện thời; các ô khác giữ nguyên.
- *Các bước:* lịch chọn $\sigma_t$; tính toán tử tại $\sigma_t$; ghi vào ô đó.
  - Dải "tại chỗ" của hình cho hai bước: từ bảng 0, Mát $\max\{1,2\}=2$, rồi Nóng $\tfrac32$.
  - Tôi nhận ra lịch Mát, Nóng luân phiên chính là cập nhật tại chỗ của mạch 3.
- *Vì sao hội tụ:* mỗi bước không làm tăng sai số lớn nhất; mỗi đoạn lịch phủ mọi trạng thái nhân sai số với $\gamma$ (bậc thang ở L04-5-10).
  - Bỏ điều kiện "vô hạn lần" thì sai: lịch chỉ Mát cho $\tfrac83\ne\tfrac72$, có đường tính. Tôi tự giải được $V=2+\tfrac14V$.
- *Chỗ kẹt:*
  - Bậc thang của L04-5-10 không ghi số. Tôi không kiểm được "nhân $\gamma$ mỗi đoạn" trên xe đua.
  - Dải "đồng bộ (cả cột)" cập nhật hai ô mỗi cột, còn dải "tại chỗ" cập nhật một ô mỗi cột. Hai dải không so cùng lượng công việc.

**Lặp chính sách** chỉ được dùng lại. Bảng lời giải L04-5-14 đủ để tôi kể lại hai vòng:
- vòng 1: đánh giá, nhìn trước, cải thiện;
- vòng 2: dừng khi ổn định.

Dòng "cực đại mỗi hàng bằng $V$, tức $V=T_*V$" nối bài này với toán tử của mạch.

### 3. Các công thức chính

- **L04-5-01** $V(\mathrm M)\leftarrow\max\{Q_V(\mathrm M,\mathrm{ch}),Q_V(\mathrm M,\mathrm{nh})\}$: lấy hai giá trị nhìn trước ở Mát và giữ cái lớn hơn.
  - Bảng $V$ là $v_{\pi_{\mathrm{nh}}}$ (câu nối có ghi).
  - $\tfrac23$ thì tôi nhớ được từ mạch trước. $-\tfrac23$ thì phải tự tính: $2+\tfrac12\cdot(-\tfrac{16}3)$.
- **L04-5-02** $(T_*V)(s)=\max_a Q_V(s,a)$: (1) chọn hành động tốt nhất ở bước đầu; (2) phần còn lại tin vào bảng. Kết quả là một bảng mới; dòng thay số kiểm được.
- **L04-5-03**
  - (1) Hai cực đại cách nhau không quá chênh lệch lớn nhất. Hình có $a^\star$ và mũi tên "$\le\max g$", nên tôi kể được lý do.
  - (2) Thưởng triệt tiêu, xác suất cộng lại $\le1$, nên chênh nhìn trước $\le\gamma$ lần chênh bảng.
  - (3) Ghép (1) với $f=Q_U(s,\cdot)$, $g=Q_V(s,\cdot)$, rồi lấy cực đại theo $s$.
  - Dòng thay số của tính co nằm ở L04-5-05 ("mỗi phần dư không quá nửa hàng trên"), kiểm được: $\tfrac{29}{12}\le\tfrac{25}6$, $\tfrac78\le\tfrac{29}{24}$.
- **L04-5-04**: $\Delta=\lVert W-V\rVert_\infty$ là phần dư $\Delta_*(V)$, so với $\eta$. Ý nghĩa của $\eta$: xem chỗ kẹt ở trên.
- **L04-5-06** (b), (c): mỗi thành phần đều kể được.
  - 4,83 là $\tfrac{29}{12}:\tfrac12$ lấy từ cột $\Delta_*$ của L04-5-05; 4,17 là $\tfrac{25}6$ ở cột sai số. Kiểm được, nhưng phải tự đổi phân số ra số thập phân.
  - Vì sao (b), (c) đúng với $T_*$: trang không ghi "chứng minh như đánh giá lặp". **Không rút ra được (L04-5-06).**
- **L04-5-09** $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$, các ô khác giữ nguyên: đủ nghĩa ($T$ và $\sigma_t$ đều có trên trang).
- **L04-5-10** $\max\{1+\tfrac12V(\mathrm M),\,2+\tfrac14V(\mathrm M)\}$ với $V(\mathrm N)=0$:
  - nhánh chậm giữ nguyên ở Mát;
  - nhánh nhanh có nửa khả năng sang Nóng, mà $V(\mathrm N)$ bị kẹt ở 0;
  - giới hạn $\tfrac83$ tự giải được.
- **L04-5-07** "chặn 917": **không rút ra được** (công thức số lượt của mạch 2 với $\Delta_*(V_0)=1$ không được nhắc).

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | L04-5-01: ghi rõ 9 lượt đến từ đâu; nhãn hình | **Đã làm, tốt** | Hết mâu thuẫn với "giải hệ" ở L04-5-07. Còn lại: phép tính tay không cho thấy sự cải thiện (đề xuất 2 dưới đây). |
| 2 | L04-5-08: giới hạn có số; nhãn "cải thiện + một lượt $T_\pi$"; ô ví dụ; "Bảo đảm:" | **Làm một phần** | Có câu nối có số, nhãn $\ell$, và thêm số vòng 13/7/5/3 (tốt hơn đề xuất). Thiếu ô ví dụ một bước tính tay và dòng "Bảo đảm:". Số vòng thiếu tổng lượt, nên gây hiểu sai. |
| 3 | L04-5-09: một bước tính tay; "tại chỗ"; lý do; nghĩa của $T$ | **Phần lớn đã làm** | Phép tính tay chuyển vào hình (đúng NT30). Câu nối "cả ô đã gần đúng" cho lý do. Dải "ưu tiên phần dư" không có số và sai về bản chất trên xe đua (đề xuất 5). |
| 4 | L04-5-10: đường tính của $\tfrac83$; ý tưởng chứng minh; dải lịch | **Đã làm, tốt** | Thêm cả ô bậc thang, vượt đề xuất. Còn thiếu số trên bậc thang. Số âm tiết sát trần 40 (ước). |
| 5 | L04-5-06: nguồn gốc $v_*$; đường tính | **Đã làm** | "Có nhờ ổn định, duy nhất nhờ co" gọn và đúng ranh giới. Số thập phân buộc sinh viên tự đổi. |
| 6 | L04-5-03: dòng (2), (3); $a^\star$; $\gamma<1$ | **Đã làm, tốt** | Còn thiếu "MDP hữu hạn". |
| 7 | L04-5-05: $v_*$; câu "$k=1$, Mát"; câu tính co | **Làm một phần** | Có $v_*$, có cột sai số (thêm), có câu tính co. Câu chỉ ra chỗ tách nhau ở $k=1$ chưa có. |
| 8 | L04-5-04: chú thích dòng cũ; Đầu vào; nhãn $\Delta_*$ | **Làm một phần** | Có chú thích dòng cũ và nhãn $\Delta_*$. Chưa có "MDP hữu hạn" và $\eta=(1-\gamma)\varepsilon$. Đây là khoảng trống lớn nhất của "Từ lý thuyết đến thuật toán". |
| 9 | L04-5-07: hình mặt phẳng giá trị; bỏ hàng xe đua; ô 917 | **Phần lớn đã làm** | Hình đã thêm, hàng xe đua đã bỏ. Chưa có chú thích "điểm của lặp giá trị không là giá trị của chính sách nào". "Chặn 917" vẫn không có nghĩa. |
| 10 | L04-5-02: bỏ $\Delta_*$; "Trực quan." nối chính sách ổn định | **Đã làm** | Dòng "Trực quan." giờ chứa một điều nhắc lại, không phải trực giác của $T_*$ (đề xuất 3). |
| 11 | L04-5-12 … L04-5-14: bỏ nhãn "Câu hỏi:"; dòng $V=T_*V$ | **Đã làm, tốt** | |

---

## Kiểm trình tự NT-RL-14

### Vòng rút gọn trong mạch 5

| Yêu cầu | Lặp giá trị | Lặp chính sách tổng quát | Bất đồng bộ |
|---|---|---|---|
| Giới hạn của thuật toán trước, có số | L04-5-01: 9 lượt so với 1 ✓ | L04-5-08: "3 lần giải hệ; 13 lượt" chỉ nhắc lại số của L04-5-07, không nêu giới hạn | L04-5-09: 324 ô, "cả ô đã gần đúng" ✓ |
| Ý tưởng + một bước tính tay | L04-5-01 ✓, nhưng bước tính không cho thấy cải thiện | **thiếu** | trên hình L04-5-09 ✓ |
| Chỗ thay đổi | L04-5-04: dòng tô màu kèm dòng cũ ✓ | trục $\ell$ ✓ | dòng hiển thị ✓ |
| Kết quả (đánh giá một dòng) | L04-5-06, L04-5-07 ✓ | **thiếu** | L04-5-10 ✓ |

- Lặp giá trị đi vòng đầy hơn mức vòng rút gọn đòi: tính chất, listing, chạy tay ba lượt, hội tụ. Điều này hợp lý vì bài sau dùng lại.
- "Câu hỏi:" của mạch ở L04-5-11 ✓. Bài tập cuối mạch ở L04-5-12 ✓. Bài tổng hợp có "Lời giải:" ở L04-5-13, L04-5-14, cuối mạch nội dung cuối ✓.
- Bốn cải tiến đúng danh sách: tại chỗ và thứ tự quét ở mạch 3; lặp giá trị, lặp chính sách tổng quát, bất đồng bộ ở mạch 5 ✓.

### Mười bước của cả bài (bảng 1.5, `storyboard-chung.md`)

- Hai bài toán đều đi đủ mười bước. Hai thuật toán chính đi vòng đủ: ĐÁNH-GIÁ-LẶP ở mạch 2, LẶP-CHÍNH-SÁCH ở mạch 4.
- Mạch 1, theo bảng mạch: giới hạn của Bài 03 (giải hệ $\tfrac23n^3$; chỉ chứng nhận được một ứng viên; sự tồn tại chưa chứng minh), hai bài toán, xe đua, ứng dụng có nguồn ở L04-1-07 ✓. Tôi không có storyboard mạch 1 để kiểm trên từng trang.
- Ngoài mạch 5, không tính điểm: bước 3 của bài toán 2 (L04-4-03) vẫn là CartPole của notebook, không phải ứng dụng có nguồn công bố. Lần trước đã nêu; bảng 1.5 chưa đổi.

### Ranh giới với Bài 02–03

- Mạch 5 không định nghĩa lại khái niệm cũ ✓. $Q_V$ và phương trình tối ưu được dùng lại dưới dạng $v_*=T_*v_*$.
- Sự tồn tại của $v_*$: không trang nào giả thiết trước. L04-5-02 và L04-5-06(a) đều dẫn về chính sách ổn định ✓.
- Giả thiết: "MDP hữu hạn" thiếu ở L04-5-03, L04-5-04 và L04-5-06. Ghi chú ghi giả thiết này ở Mệnh đề 04.21, Thuật toán 04.22 và Hệ quả 04.23. L04-5-10 thì đủ ✓.

---

## Đề xuất theo trang (theo thứ tự ưu tiên)

**1. L04-5-08: sửa chỗ dễ hiểu sai và đủ vòng rút gọn.**
- Hình `gpi-loop-deck.svg`: dưới mỗi số vòng ghi tổng lượt quét: "$\ell=1$: 13 vòng = 13 lượt", "$\ell=2$: 7 vòng = 14 lượt", "$\ell=3$: 5 vòng = 15 lượt" (Đọc thêm, ghi chú). Đầu phải ghi "3 lần giải hệ". Thêm một chú thích dưới trục: "ít vòng hơn, tổng lượt gần như không đổi".
- Thêm một bước tính tay vào ô ví dụ của hình, ở điểm $\ell=2$: "vòng 1: tham lam theo $v_{\pi_{\mathrm{nh}}}$ là luôn chậm; hai lượt: $(\tfrac23;-\tfrac53)\to(\tfrac43;\tfrac34)$".
  - $\tfrac43$ và $\tfrac34$ chính là hai ô "chậm" ở hàng $k=1$ của L04-5-05, nên sinh viên kiểm được.
  - Cần ghi thêm số này vào `so-lieu.md`.
- Định nghĩa: "xen kẽ đánh giá (một phần hay đến hội tụ) và cải thiện". Định nghĩa của ghi chú cho phép "một hay nhiều lượt". Bản hiện tại loại chính lặp chính sách ra khỏi khung.
- Thêm dòng kết quả: "**Bảo đảm:** hai đầu trục đã chứng minh; mức giữa chưa chứng minh trên trang." Đây là một giới hạn cụ thể, luật cho phép.
- Bù âm tiết (trang có hình, trần 30, hiện khoảng 30, ước): bỏ câu nối của trang này. Chuyển nó thành hiện dần cuối L04-5-07 (trần 60): "Hai thuật toán: đánh giá đến hội tụ, hay đúng một lượt, trước mỗi lần cải thiện." Như vậy L04-5-07 kết bằng câu hỏi mở cho L04-5-08.

**2. L04-5-01: cho bước tính tay thấy được sự cải thiện.**
- Giữ công thức hiển thị. Thêm một dòng hiện dần:
  - "Lượt 2 ở Mát: luôn chậm cho $\tfrac43$; cực đại cho $\max\{\tfrac43,\tfrac74\}=\tfrac74$."
  - Lượt 1 của hai cách trùng nhau, cùng cho bảng $(\tfrac23;-\tfrac53)$. Lượt 2 là chỗ phép cực đại chọn nhanh. Đây là cái "aha" mà mạch cần.
- Khoảng 25/30 âm tiết, 3 ký hiệu nội dòng (ước).
- Ở L04-5-05, tô đậm ô $\tfrac74$ trong cột nhìn trước của hàng $k=1$, để nối lại với dòng này.

**3. L04-5-02: đặt trực giác của $T_*$ vào "Trực quan.", chuyển điều nhắc lại sang "Nhắc lại:".**
- "**Trực quan.** Từ $v_{\pi_{\mathrm{nh}}}$, tham lam là luôn chậm: $T_*V=T_{\pi_{\mathrm{ch}}}V=(\tfrac23;-\tfrac53)$." Dòng này gộp dòng thay số hiện có. Nó cho thấy một lượt $T_*$ là "cải thiện tham lam rồi một lượt $T_\pi$", đúng điều mà nhãn hình L04-5-08 cần.
- "**Nhắc lại:** chính sách ổn định cho $v_*=T_*v_*$."
- Trang có 3 ký hiệu nội dòng, khoảng 38/40 âm tiết (ước).

**4. L04-5-04: nối ngưỡng với bảo đảm, ghi đủ giả thiết.**
- "**Đầu vào:** MDP hữu hạn với hàm động lực, $\gamma<1$, bảng đầu $V_0$, ngưỡng $\eta=(1-\gamma)\varepsilon$, ngân sách $K$." Vẫn 4 ký hiệu nội dòng.
- Bù âm tiết (trang đang sát trần 40, ước): câu nối rút thành "Chỉ dòng quét đổi: cực đại thay kỳ vọng." Chú thích trong `pre` đã ghi dòng cũ.
- Sửa này cũng cho $\varepsilon$ ở L04-5-07 và câu (a) của Bài tập L04-5-12 một chỗ dựa.

**5. L04-5-09: sửa dải thứ ba của `schedule-grid-deck.svg`.**
- Trên xe đua, từ bảng 0 với $T_*$, lịch "ưu tiên phần dư" chọn Mát, Nóng, Mát, Nóng, Mát, Nóng. Tôi đã tính sáu bước:
  - phần dư (M; N) lần lượt là (2; 1), ($\tfrac12$; $\tfrac32$), ($\tfrac78$; $\tfrac38$), …, luôn bên kia lớn hơn;
  - tức đúng lịch tại chỗ.
- Vẽ dải này thành "lịch không đều" là sai số liệu. Đề xuất bỏ dải đó và thay bằng dải "chỉ Mát": giá trị 2, $\tfrac52$, $\tfrac{21}8$ (Ví dụ 04.11), ô Nóng gạch chéo "giữ 0", có dấu hỏi ở cuối dải. Dải này dẫn thẳng sang phản ví dụ của L04-5-10.
- Ý "ưu tiên phần dư" đã có ở câu nối ("cả ô đã gần đúng"). Nó không thể hiện được trên xe đua.
- Dải "đồng bộ": cho mỗi lượt chiếm hai cột bước, ghi $(2;1)$, $(\tfrac{11}4;\tfrac74)$, $(\tfrac{25}8;\tfrac{17}8)$. Như vậy hai dải so cùng lượng công việc: hai lần cập nhật một ô bằng một lượt.
- Dải "tại chỗ" ghi tiếp $\tfrac{23}8$, $\tfrac{67}{32}$ (Ví dụ 04.6; ở mọi bước, cực đại đạt ở hành động của $\pi_1$, nên $T_*$ trùng $T_{\pi_1}$).

**6. L04-5-10: cho bậc thang con số của xe đua.**
- Dùng lịch tại chỗ của L04-5-09. Sai số lớn nhất tới $v_*$ theo bước là $\tfrac72,\ \tfrac52,\ \tfrac32,\ 1,\ \tfrac58$.
- Cuối mỗi đoạn hai bước có nhãn: "$\tfrac32\le\tfrac12\cdot\tfrac72$", "$\tfrac58\le\tfrac12\cdot\tfrac32$". Các số ở cuối đoạn là sai số của Ví dụ 04.6 (Mát trước Nóng).
- Bậc thang cho thấy cả hai ý của ý tưởng chứng minh: mỗi bước không tăng sai số, mỗi đoạn nhân với $\gamma$.
- Nhãn trong hình không thêm âm tiết đáng kể. Trang đang khoảng 40/40 (ước); nếu vượt, rút câu định lý thành "Mỗi trạng thái **vô hạn lần**: bảng hội tụ về điểm bất động."

**7. L04-5-05: gỡ chỗ mơ hồ về thứ tự trong cặp.**
- "**Nhắc lại:** … bảng ghi (Mát; Nóng), cặp $Q_V$ ghi (chậm; nhanh)." Hoặc đổi tiêu đề cột thành "$Q_V(\mathrm M,\cdot)$: chậm, nhanh".
- Ở mỗi ô nhìn trước, tô đậm giá trị thắng. Cột "tham lam" khi đó đọc được ngay từ ô.
- Câu hiện dần nên ghi "khớp tính co" thay cho "$T_*$ co". Bảng chỉ minh họa tính co, không chứng minh nó.

**8. L04-5-06: đổi số thập phân, thêm chỉ dẫn chứng minh, chuyển "Lưu ý".**
- "**Ý nghĩa:** lượt 1: chặn $2\cdot\tfrac{29}{12}\approx4{,}83\ge$ sai số $\tfrac{25}6\approx4{,}17$." Một ký hiệu nội dòng; phân số khớp bảng L04-5-05.
- Thêm "(b), (c): chứng minh như đánh giá lặp, chỉ cần tính co." và thêm "MDP hữu hạn" vào dòng "Hệ quả.".
- Bù âm tiết (khoảng 46/50, ước): chuyển "Lưu ý" sang ô bảng của L04-5-07, đổi ô "sai số $\le\varepsilon$" thành "bảng sai số $\le\varepsilon$; chính sách trích chưa chắc tối ưu". Ở bảng so sánh, ý này đứng ngay cạnh "chính sách tối ưu" của lặp chính sách, nên có sức nặng hơn.
- Nếu vẫn giữ "Lưu ý" ở L04-5-06, nên ghi "không bảo đảm chính sách trích **tối ưu**". Ghi chú (Đọc thêm) có chặn cho chính sách tham lam, nên "không bảo đảm" trơn là quá mạnh.

**9. L04-5-07: chú thích hình, sửa ô CartPole.**
- Chú thích `value-plane-paths-deck.svg`:
  - "lặp chính sách nhảy giữa giá trị của các chính sách; lặp giá trị đi qua bảng không thuộc chính sách nào";
  - đánh dấu "từ $V_2$: trên đường chéo, mỗi lượt nửa khoảng cách". Thật vậy, $V_2=v_*-\tfrac74(1;1)$ và $V_3=v_*-\tfrac78(1;1)$.
- Ô CartPole: "736 lượt (chặn tính trước: 917)".

**10. L04-5-11: khớp phrasing với bảng 1.9.**
- "Lịch nào **không** được định lý bảo đảm cho $V_t\to v_*$?"
- Với C, sau 1 000 bước luân phiên, bảng đã sát $v_*$; giới hạn chỉ lệch khoảng $e_N/3$ với $e_N$ rất nhỏ. Một sinh viên tính số có thể cãi rằng "C vẫn hội tụ". Chữ "bảo đảm" đúng với nội dung của định lý.

**11. L04-5-03 (tùy chọn, mạnh cho "Liên kết ví dụ–toán"):** dựng `max-gap-deck.svg` trên xe đua thay cho bốn hành động trừu tượng.
- $f=Q_{V_1}(\mathrm M,\cdot)=(\tfrac43;\tfrac74)$, cực đại ở nhanh.
- $g=Q_{V_0}(\mathrm M,\cdot)=(\tfrac23;-\tfrac23)$, cực đại ở chậm.
- Khoảng cách hai vạch là $\tfrac{13}{12}$, không vượt đoạn dài nhất $\tfrac{29}{12}$, và đoạn đó không vượt $\tfrac12\cdot\tfrac{25}3$.
- Hình khi đó vừa là ví dụ của dòng (1)–(2) vừa cho thấy "hành động đạt cực đại đổi theo bảng". Mọi số đều có ở L04-5-05.
- Đồng thời đổi "không có ma trận chung" thành "không có một $P_\pi$ chung" (ký hiệu nội dòng thứ 4), và thêm "MDP hữu hạn".

**12. Tinh chỉnh**
- L04-5-00: cụm từ khóa "lặp giá trị và các biến thể" lặp lại tên mạch. Thay bằng "tính co của $T_*$", một kiến thức nắm được sau mạch (mục tiêu 1).
- L04-5-14: "cực đại mỗi hàng" thành "cực đại mỗi cặp $Q_V(s,\cdot)$". Trong bảng, "hàng" đang là một vòng.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** L04-5-08 không cho thấy khung cần để làm gì ngoài việc xếp hai thuật toán lên một trục (thiếu giới hạn, thiếu bảo đảm). L04-5-09: lợi ích của lịch không đều không thấy trên ví dụ.
- **Hiểu trực quan thuật toán:**
  - L04-5-01: bước tính tay không cho thấy cải thiện.
  - L04-5-02 / L04-5-08: "một lượt $T_*$ = cải thiện + một lượt $T_\pi$" chỉ có ở nhãn hình.
  - L04-5-08: số vòng thiếu tổng lượt, dễ dẫn đến kết luận sai.
- **Mạch dẫn dắt (lệch trình tự):**
  - L04-5-08 thiếu một bước tính tay và thiếu đánh giá một dòng của vòng rút gọn.
  - Câu nối của L04-5-08 nhắc lại số của L04-5-07 thay vì nêu giới hạn.
- **Trực quan hóa:**
  - Dải "ưu tiên phần dư" ở L04-5-09 sẽ vẽ một lịch mà xe đua không sinh ra.
  - Dải đồng bộ và dải tại chỗ không so cùng lượng công việc.
  - Bậc thang ở L04-5-10 không có số.
- **Liên kết ví dụ–toán:**
  - $\varepsilon$ ở L04-5-07 và "chặn 917" chưa có nghĩa trên trang.
  - L04-5-05: thứ tự trong cặp mơ hồ.
  - L04-5-06: số thập phân thay cho phân số của bảng.
- **Cân bằng trực giác–chứng minh:**
  - L04-5-06 (b), (c): không có dòng chỉ cách chứng minh.
  - L04-5-08: không có bảo đảm nào.
- **Từ lý thuyết đến thuật toán:** L04-5-04: ngưỡng $\eta$ không nối với $\varepsilon$ và với chặn (c); "MDP hữu hạn" thiếu ở Đầu vào.

## Câu hỏi cho tác giả

Mọi điểm trừ ở trên sửa được trong luật cố định. Các câu hỏi dưới đây là lựa chọn của tác giả, không tính vào điểm.

1. `storyboard-chung.md` mục 1.8 ghi lần đầu của "lặp chính sách cải biên (modified policy iteration)" ở L04-5-08, nhưng mặt trang không còn tên này. Thêm tên lên trang sẽ thành phần tử mới thứ hai của trang (sau GPI), trái luật "≤ 1 phần tử mới". Đề xuất: bỏ mục đó khỏi 1.8, hoặc chấp nhận để tên chỉ ở ghi chú bài giảng.
2. Câu hỏi đổi vai hai bài tập (lần trước) vẫn mở. Nếu đổi, Bài tập 04.5 (lặp giá trị, ngưỡng, chặn bằng đúng sai số thật) thành bài tổng hợp có lời giải, và bài tổng hợp sẽ dùng thuật toán của mạch cuối. Bản hiện tại đã nối được Bài tập 04.6 với $T_*$ qua dòng $V=T_*V$, nên tôi không coi đây là điểm trừ.
3. Các số mới mà đề xuất 1, 5 và 6 đòi ($(\tfrac43;\tfrac34)$ của $\ell=2$; các bảng đồng bộ với $T_*$; sai số trung gian $\tfrac52$, $1$) suy ra được từ ghi chú nhưng chưa được ghi tường minh. Có thêm chúng vào `so-lieu.md` không, hay chỉ dùng các số đã có nguyên văn?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | giữa mốc 8 và 9: L04-5-01 giờ cho thấy rõ vì sao cần cải thiện trong lượt, và L04-5-09 có lý do; nhưng L04-5-08 chưa cho thấy khung để làm gì (thiếu giới hạn, thiếu bảo đảm), nên lời kể lại chưa đầy đủ. |
| Hiểu trực quan thuật toán | 8 | mốc 8: lặp giá trị và bất đồng bộ kể được cả bước lẫn lý do, nhưng bước then chốt "$T_*$ = cải thiện + một lượt $T_\pi$" chỉ có ở nhãn hình, và bước tính tay ở L04-5-01 không cho thấy sự cải thiện. |
| Mạch dẫn dắt | 8 | mốc 8: các trang nối có lý do; còn L04-5-08 lệch vòng rút gọn (không có bước tính tay, không có đánh giá một dòng, câu nối nhắc lại số thay cho giới hạn). |
| Trực quan hóa | 8,5 | giữa mốc 8 và 9: mọi quá trình chính đã có hình (mặt phẳng giá trị, trục GPI, lưới lịch, bậc thang); còn dải "ưu tiên phần dư" sẽ sai số liệu, hai dải lưới không cùng lượng công việc, và bậc thang không có số. |
| Liên kết ví dụ–toán | 8,5 | giữa mốc 8 và 9: mọi công thức trung tâm có nhãn số hạng và dòng thay số kiểm được; còn $\varepsilon$ và "chặn 917" ở L04-5-07 chưa có nghĩa, và thứ tự trong cặp ở L04-5-05 phải đoán. |
| Cân bằng trực giác–chứng minh | 8,5 | giữa mốc 8 và 9: tính co, hội tụ và định lý bất đồng bộ đều có trực giác trên xe đua và ý tưởng chứng minh; còn (b), (c) của L04-5-06 thiếu dòng chỉ cách chứng minh, và L04-5-08 không có kết quả. |
| Từ lý thuyết đến thuật toán | 8 | mốc 8: các dòng nhìn trước, cực đại và phần dư của L04-5-04 gắn với $Q_V$, $T_*$ và chặn (c); còn ngưỡng $\eta$ chưa nối với $\varepsilon$, và "MDP hữu hạn" thiếu ở Đầu vào. |
