# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 17 trang (L04-5-00, L04-5-14, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-4-12, L04-5-07, L04-6-04, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,21).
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
# Nhận xét storyboard mạch 5 "Lặp giá trị và các biến thể", Bài 04, bản sau chỉnh sửa (vòng 3)

Tôi đã đọc bốn tệp: `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` (mục 1–2) và `ghi-chu.md` (mục 1, 4.4, 5, Bài tập 04.2–04.6, Đọc thêm "Lặp chính sách cải biên" và "Chất lượng của chính sách tham lam").

Thư mục không có mục 4 (bảng số đếm) nên mọi số âm tiết dưới đây là ước lượng của tôi, ghi "(ước)". Cần đo lại bằng `deck_lint.py`.

Tôi đã tính lại mọi số mới hay đã sửa trên mặt trang. Tất cả đều đúng:
- vết chạy ba hàng ở L04-5-05: các cặp nhìn trước, $\Delta_*$, sai số;
- hình `max-gap-deck.svg` dựng trên Mát: $\tfrac{13}{12}$, $\tfrac{29}{12}$, $\tfrac{25}6$;
- dải "lịch không đều" (Mát, Mát, Nóng): $2,\tfrac52,\tfrac{13}8,\tfrac{97}{32}$;
- dải "tại chỗ": $2,\tfrac32,\tfrac{23}8,\tfrac{67}{32}$;
- dải "đồng bộ": $(2;1)$, $(\tfrac{11}4;\tfrac74)$;
- các bậc $\tfrac72,\tfrac32,\tfrac58$ ở L04-5-10;
- bảng lời giải L04-5-14.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Đánh giá luôn chậm bằng lượt quét, bắt đầu từ giá trị của luôn nhanh, cần 9 lượt mới xuống dưới sai số 0,01. Thế nhưng chính sách tham lam theo bảng đã là $\pi_1$ ngay sau lượt 1 (hình L04-5-01): tám lượt sau chỉ làm bảng đúng thêm mà không đổi quyết định. Mạch này đi qua các bước:
- gộp cải thiện vào từng lượt bằng phép cực đại, tức toán tử $T_*$;
- chứng minh $T_*$ co, nên lặp giá trị hội tụ và có phép dừng có bảo đảm;
- so với lặp chính sách, rồi đặt hai thuật toán làm hai đầu của một trục "lượng đánh giá mỗi vòng";
- cuối cùng bỏ yêu cầu quét đủ: mỗi bước cập nhật một trạng thái theo lịch, miễn mỗi trạng thái được chọn vô hạn lần.

Chỗ còn phải đoán:
- Vì sao lại "đánh giá luôn chậm, từ $v_{\pi_{\mathrm{nh}}}$"? Tôi phải tự nhớ rằng đó là vòng 2 của lặp chính sách ở mạch 4. Câu nối không nói điều này (L04-5-01).
- Câu "cả ô đã gần đúng" ở L04-5-09 là lý do để bỏ quét đủ, nhưng trên xe đua tôi không thấy lợi ích nào của việc chọn lịch: **không rút ra được từ trang chiếu (L04-5-09).**

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 … L04-5-07)
- *Ý tưởng:* trong mỗi lượt, ở mỗi trạng thái, lấy giá trị nhìn trước lớn nhất theo hành động thay cho kỳ vọng theo chính sách cố định.
- *Các bước:*
  - tính giá trị nhìn trước của mọi cặp trạng thái–hành động từ bảng hiện có;
  - ở mỗi trạng thái giữ giá trị lớn nhất làm bảng mới, ghi hành động đạt nó;
  - đo thay đổi lớn nhất giữa bảng mới và bảng cũ (phần dư);
  - nếu phần dư không vượt ngưỡng thì trả kết quả với nhãn "đạt ngưỡng";
  - nếu hết ngân sách thì trả với nhãn "chưa đạt";
  - không thì thay bảng và quét tiếp.
- *Vì sao giải được:*
  - Hai cực đại cách nhau không quá hiệu lớn nhất (hình L04-5-03, có $a^\star$ và mũi tên "$\le\max g$"), nên $T_*$ co với hệ số $\gamma$.
  - Vì vậy sai số giảm ít nhất $\gamma$ lần mỗi lượt, và phần dư chia cho $1-\gamma$ chặn sai số.
  - Ngưỡng $\eta=(1-\gamma)\varepsilon$ ở "Đầu vào" cho sai số $\le\varepsilon$ khi dừng. Tôi tự nối được bằng một phép chia.
  - $v_*$ là điểm bất động: có nhờ chính sách ổn định, duy nhất nhờ tính co.
- *Khác phương pháp trước:* chỉ dòng quét đổi; chú thích listing ghi lại dòng cũ.
- *Lượt chạy:*
  - Lượt 1 cho $(\tfrac23;-\tfrac53)$, tức đúng một lượt đánh giá luôn chậm.
  - Lượt 2 ở Mát: luôn chậm cho $\tfrac43$, còn cực đại chọn nhanh, cho $\tfrac74$ (L04-5-01, hiện dần). Đây là chỗ "cải thiện trong lượt" lộ ra; tôi kể được.
- *Chỗ còn kẹt (nhỏ):*
  - Câu "một lượt $T_*$ = cải thiện tham lam rồi một lượt $T_\pi$" ở dạng tổng quát chỉ có ở nhãn hình L04-5-08.
  - L04-5-02 cho đúng một trường hợp ($T_*V=T_{\pi_{\mathrm{ch}}}V$). Tôi đoán được dạng tổng quát nhưng phải đoán.

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* xen kẽ cải thiện với $\ell$ lượt đánh giá. $\ell=1$ là lặp giá trị, đầu "giải hệ" là lặp chính sách.
- *Các bước:* chọn chính sách tham lam theo bảng, chạy $\ell$ lượt đánh giá chính sách đó, rồi lặp lại.
- *Kết quả trên hình:* 13, 7, 5 vòng ứng với 13, 14, 15 lượt, "tổng gần bằng". Lần trước tôi hiểu sai ("$\ell$ càng lớn càng nhanh"); giờ thì hiểu đúng.
- *Chỗ kẹt:*
  - Một vòng với $\ell=2$ chạy ra sao trên xe đua thì không có bước nào để tôi theo: **không rút ra được (L04-5-08).**
  - Định nghĩa ghi "$\ell$ lượt", mà đầu phải là "giải hệ", không phải một số lượt. Lặp chính sách có thuộc định nghĩa không thì phải đoán.
  - Hai đầu trục ghi "có bảo đảm", còn điểm giữa không ghi gì. Điểm giữa có hội tụ không: **không rút ra được (L04-5-08).** Tôi dễ hiểu là "không hội tụ".

**Quy hoạch động bất đồng bộ** (L04-5-09, L04-5-10)
- *Ý tưởng:* mỗi bước chỉ cập nhật một trạng thái do lịch chọn; các ô khác giữ nguyên.
- *Các bước:* lịch chọn $\sigma_t$; tính toán tử tại ô đó; ghi vào.
  - Dải "tại chỗ" cho hai bước $2$, $\tfrac32$. Tôi nhận ra lịch Mát, Nóng luân phiên chính là cập nhật tại chỗ của mạch 3.
  - Dải "lịch không đều" (Mát, Mát, Nóng) cho thấy lịch lệch vẫn tiến.
- *Vì sao hội tụ:* mỗi đoạn phủ mọi trạng thái làm sai số giảm $\gamma$ lần (bậc thang $\tfrac72\to\tfrac32\to\tfrac58$). Bỏ "vô hạn lần" thì sai: chỉ cập nhật Mát cho $\tfrac83\ne\tfrac72$.
- *Chỗ kẹt:*
  - Vì sao một đoạn giảm đúng $\gamma$ lần: trang chỉ phát biểu, không có cơ chế ("ô vừa cập nhật có sai số $\le\gamma$ lần sai số lớn nhất"). **Không rút ra được (L04-5-10).**
  - Bậc thang dùng lịch nào: hình không ghi.
  - Ba dải của L04-5-09 không so cùng lượng công việc: dải đồng bộ cập nhật hai ô mỗi cột. Lịch nào tốt hơn: **không rút ra được (L04-5-09).**

**Lặp chính sách** (bài tổng hợp L04-5-13, L04-5-14): tôi kể lại được hai vòng. Dòng "cực đại mỗi cặp $Q_V(s,\cdot)$ bằng $V(s)$, tức $V=T_*V$" nối bài này với toán tử của mạch.

### 3. Các công thức chính

- **L04-5-01** $V(\mathrm M)\leftarrow\max\{Q_V(\mathrm M,\mathrm{ch}),Q_V(\mathrm M,\mathrm{nh})\}$: hai giá trị nhìn trước ở Mát, giữ cái lớn hơn.
  - $\tfrac23$ nhớ được từ mạch 4.
  - $-\tfrac23$ phải tự tính. Kiểm được, vì bảng $V$ là $v_{\pi_{\mathrm{nh}}}$.
- **L04-5-02** $(T_*V)(s)=\max_aQ_V(s,a)$:
  - (1) chọn hành động tốt nhất ở bước đầu; (2) phần còn lại tin vào bảng;
  - dòng thay số $(\tfrac23;-\tfrac53)$ kiểm được ở hàng $k=0$ của L04-5-05.
- **L04-5-03**:
  - (1) đọc được từ hình;
  - (2) "thưởng triệt tiêu, xác suất cộng lại $\le1$";
  - (3) ghép lại;
  - số trên Mát: $\tfrac{13}{12}\le\tfrac{29}{12}\le\tfrac{25}6$, đều có đường tính từ L04-5-05.
- **L04-5-04** $\Delta=\lVert W-V\rVert_\infty=\Delta_*(V)$, so với $\eta=(1-\gamma)\varepsilon$. Đủ nghĩa.
- **L04-5-06**:
  - (b) sai số co theo $\gamma^k$; (c) phần dư chia $1-\gamma$ chặn sai số;
  - thay số $\tfrac{25}6\le2\cdot\tfrac{29}{12}$ lấy từ hai cột của L04-5-05;
  - chỉ dẫn chứng minh có trên trang.
- **L04-5-09** $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$: đủ nghĩa.
- **L04-5-10** $\max\{1+\tfrac12V(\mathrm M),\,2+\tfrac14V(\mathrm M)\}$:
  - nhánh nào là chậm, nhánh nào là nhanh thì tôi phải tự khớp với $Q_V$;
  - hệ số $\tfrac14=\gamma\cdot\tfrac12$ đến từ nửa khả năng sang Nóng. Kiểm được, nhưng không có nhãn.
- **L04-5-07** "chặn tính trước: 917": tôi đoán đây là công thức số lượt của mạch 2, nhưng không biết $\Delta_*(V_0)$ và $\varepsilon$ của CartPole. **Không rút ra được (L04-5-07).**

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | L04-5-08: tổng lượt; bước tay $\ell=2$; định nghĩa gồm đánh giá đến hội tụ; "Bảo đảm:"; chuyển câu nối | **Làm một phần** | Tổng lượt 13/14/15, "3 lần giải hệ", "tổng gần bằng": tốt, hết chỗ hiểu sai. Bước tay vẫn thiếu. Định nghĩa đổi theo hướng *hẹp hơn* ghi chú ("$\ell$ lượt"), làm lặp chính sách rơi khỏi khung. "Có bảo đảm" chỉ ở hai đầu trục, dễ đọc thành "giữa không hội tụ". |
| 2 | L04-5-01: dòng lượt 2 cho thấy cải thiện | **Đã làm, tốt** | Đúng chỗ, đúng số. Cùng với chữ đậm số thắng ở L04-5-05, đây là chỗ cải thiện rõ nhất của vòng này. |
| 3 | L04-5-02: "Trực quan." chứa thay số $T_*V=T_{\pi_{\mathrm{ch}}}V$; điều nhắc lại sang "Nhắc lại:" | **Đã làm** | Còn thiếu câu tổng quát "một lượt $T_*$ = cải thiện rồi một lượt đánh giá" (đề xuất 4). |
| 4 | L04-5-04: "MDP hữu hạn", $\eta=(1-\gamma)\varepsilon$; câu nối ngắn | **Đã làm, tốt** | Khoảng trống lớn nhất của "Từ lý thuyết đến thuật toán" đã lấp. Bài tập L04-5-12(a) giờ có chỗ dựa. |
| 5 | L04-5-09: sửa dải thứ ba; dải đồng bộ cùng lượng công việc; dải tại chỗ ghi tiếp | **Phần lớn đã làm** | Dải "lịch không đều" Mát, Mát, Nóng có số đúng và khớp phương án B của L04-5-11. Đây là lựa chọn tốt hơn dải "chỉ Mát" tôi đề xuất. Dải đồng bộ vẫn cập nhật hai ô mỗi cột. |
| 6 | L04-5-10: số trên bậc thang | **Làm một phần** | Có $\tfrac72,\tfrac32,\tfrac58$. Thiếu: tên lịch, giá trị trung gian $\tfrac52$, $1$, vạch "$\le\tfrac12\cdot$" ở cuối đoạn. |
| 7 | L04-5-05: thứ tự trong cặp; tô số thắng; "khớp tính co" | **Phần lớn đã làm** | Câu hiện dần vẫn ghi "$T_*$ co", tức nói bảng chứng minh điều mà nó chỉ minh họa (tinh chỉnh). |
| 8 | L04-5-06: phân số; chỉ dẫn chứng minh; "MDP hữu hạn"; chuyển "Lưu ý" | **Đã làm, tốt** | "Lưu ý" thành hàng "Chính sách trả về" ở L04-5-07, đặt cạnh lặp chính sách, nặng ký hơn. |
| 9 | L04-5-07: chú thích hình mặt phẳng; ô CartPole | **Làm một phần** | Ô "chặn tính trước: 917" đã đổi. Chú thích "lặp giá trị đi qua bảng không thuộc chính sách nào" chưa có. |
| 10 | L04-5-11: phrasing | **Đã làm, khác đề xuất, tốt hơn** | "không thỏa giả thiết định lý" chặt hơn và tránh tranh cãi về C. Bảng 1.9 của `storyboard-chung.md` chưa đổi theo. |
| 11 | L04-5-03: hình trên xe đua; "$P_\pi$ chung"; "MDP hữu hạn" | **Phần lớn đã làm** | Hình có đủ $a^\star$, mũi tên, ba ngoặc số. "MDP hữu hạn" vẫn thiếu. |
| 12 | Tinh chỉnh L04-5-00, L04-5-14 | **Đã làm** | Dòng từ khóa giờ thiếu chính "lặp giá trị"; "lịch cập nhật" trùng ý "bất đồng bộ" (tinh chỉnh). |

---

## Kiểm trình tự NT-RL-14

### Vòng rút gọn của các cải tiến

| Yêu cầu | Tại chỗ, thứ tự quét (mạch 3) | Lặp giá trị | Lặp chính sách tổng quát | Bất đồng bộ |
|---|---|---|---|---|
| Giới hạn có số | theo bảng 1.5 ✓ (không có storyboard mạch 3 để kiểm từng trang) | L04-5-01: 9 lượt so với 1 ✓ | L04-5-08: "giải hệ 3 vòng; một lượt 13 vòng" nêu hai đầu, chưa nêu giới hạn | L04-5-09: 324 ô ✓; "cả ô đã gần đúng" không kiểm được |
| Ý tưởng + một bước tính tay | ✓ (bảng 1.7) | L04-5-01 ✓ | **thiếu** | trên hình L04-5-09 ✓, mỏng (chỉ ghi kết quả) |
| Chỗ thay đổi | ✓ | L04-5-04, dòng tô kèm dòng cũ ✓ | trục $\ell$ ✓ | dòng hiển thị ✓ |
| Kết quả | ✓ | L04-5-06, L04-5-07 ✓ | "tổng gần bằng", "có bảo đảm" ở hai đầu: một phần | L04-5-10 ✓; chưa có so sánh tốc độ giữa các lịch |

- Lặp giá trị đi vòng đầy hơn vòng rút gọn đòi (tính chất, listing, ba lượt chạy, hội tụ). Điều này hợp lý.
- "Câu hỏi:" của mạch ở L04-5-11 ✓. "Bài tập:" cuối mạch, không lời giải, ở L04-5-12 ✓. Bài tổng hợp có "Lời giải:" ở L04-5-13, L04-5-14, cuối mạch nội dung cuối ✓.
- Bốn cải tiến đúng danh sách và đúng chỗ ✓.

### Mười bước của cả bài (bảng 1.5)

- Cả hai bài toán đều đi đủ mười bước. ĐÁNH-GIÁ-LẶP (mạch 2) và LẶP-CHÍNH-SÁCH (mạch 4) đi vòng đủ.
- Theo bảng mạch, mạch 1 có đủ các ý:
  - giới hạn của Bài 03: $\tfrac23n^3$; chỉ chứng nhận một ứng viên; sự tồn tại chưa chứng minh;
  - hai bài toán;
  - ví dụ xe đua;
  - ứng dụng có nguồn ở L04-1-07.
- Ngoài mạch 5, không tính điểm: bước 3 của bài toán 2 (L04-4-03) vẫn là CartPole của notebook, không phải ứng dụng công bố có nguồn.
  - Ghi chú đã có sẵn một ứng dụng điều khiển có nguồn: Rust (1987), thay động cơ xe buýt, dùng phép lặp điểm bất động.
  - Golabi và cộng sự (1982), bảo trì mặt đường, cũng dùng được.

### Ranh giới với Bài 02–03

- Không định nghĩa lại khái niệm cũ. $Q_V$ và phương trình tối ưu xuất hiện ở dạng "Nhắc lại: … $v_*=T_*v_*$" ✓.
- Sự tồn tại của $v_*$: L04-5-02 và L04-5-06(a) đều dẫn về chính sách ổn định. Không trang nào giả thiết trước ✓.
- Giả thiết:
  - L04-5-04, L04-5-06, L04-5-10 đủ ✓;
  - L04-5-03 có $\gamma<1$ nhưng thiếu "MDP hữu hạn" (Mệnh đề 04.21 có ghi);
  - L04-5-02 không có giả thiết. Ghi chú ghi "Như Định nghĩa 04.13", nên chấp nhận được.

---

## Đề xuất theo trang (theo thứ tự ưu tiên)

**1. L04-5-08: đủ vòng rút gọn và sửa định nghĩa.**
- Định nghĩa: "xen kẽ cải thiện tham lam với đánh giá: $\ell$ lượt, hay đến hội tụ." Như vậy lặp chính sách nằm trong khung, đúng Định nghĩa 04.25 ("một hay nhiều lượt").
- Bước tay ở điểm $\ell=2$ của hình, ba nhãn ngắn (mỗi nhãn ≤ 5 âm tiết):
  - "vòng 1: luôn chậm";
  - "hai lượt: $(\tfrac23;-\tfrac53)\to(\tfrac43;\tfrac34)$";
  - "vòng 2: $\pi_1$".
  - Cách tính:
    - $(\tfrac43;\tfrac34)$ là hai ô "chậm" ở hàng $k=1$ của L04-5-05, nên sinh viên kiểm được.
    - Tham lam theo $(\tfrac43;\tfrac34)$: ở Mát, nhanh $\tfrac{121}{48}$ thắng chậm $\tfrac53$; ở Nóng, chậm $\tfrac{73}{48}$ thắng nhanh $-10$; vậy chính sách là $\pi_1$.
- Thay hai nhãn "có bảo đảm" bằng bảo đảm cụ thể:
  - đầu trái: "sai số $\le\varepsilon$";
  - đầu phải: "chính sách tối ưu";
  - điểm giữa: "hội tụ: ghi chú, Đọc thêm" (Mệnh đề 04.30, với $V_0=v_{\pi_{\mathrm{nh}}}$ thỏa $T_*V_0\ge V_0$). Xem câu hỏi cho tác giả 1.
- Câu nối: "Chỗ khác duy nhất: lượng đánh giá trước mỗi lần cải thiện." (12 chữ). Câu này nêu ý tưởng; số 3 và 13 vòng đã có trên hình.
- Bù âm tiết (trang có hình, trần 30, hiện khoảng 30, ước): bỏ nhãn trục "tham lam, rồi $\ell$ lượt", vì nó lặp định nghĩa và nhãn "$\ell$ = số lượt".
- Vòng $\pi\leftrightarrow V$ bên trái: ghi nhãn hai mũi tên, "đánh giá" và "cải thiện".

**2. L04-5-10: cho thấy cơ chế "một đoạn giảm $\gamma$ lần".**
- Ghi tên lịch dưới bậc thang: "lịch tại chỗ: M, N, M, N", tức dải giữa của L04-5-09.
- Vẽ đủ năm mức theo bước: $\tfrac72,\tfrac52,\tfrac32,1,\tfrac58$. Mức cuối đoạn tô đậm, mức trung gian nhạt.
- Ở mỗi bước, đánh dấu sai số của ô vừa cập nhật dưới vạch "$\tfrac12\times$ lớn nhất":
  - $\tfrac32\le\tfrac74$ (Mát);
  - $1\le\tfrac54$ (Nóng);
  - $\tfrac58\le\tfrac34$ (Mát);
  - $\tfrac{13}{32}\le\tfrac12$ (Nóng).
  - Phần (a) và (b) của chứng minh khi đó đọc được trên hình mà không thêm chữ.
- Trang đang ở 4/4 ký hiệu nội dòng và khoảng 40/40 âm tiết (ước). Nếu lint cho phép, sửa dòng ý tưởng thành "Ô vừa cập nhật có sai số không quá $\gamma$ lần sai số lớn nhất; một đoạn phủ mọi trạng thái nên giảm $\gamma$ lần." Không thì để cơ chế nằm trên hình.
- Công thức hiển thị: thêm `\underbrace` "chậm", "nhanh" dưới hai nhánh (công thức hiển thị không tính âm tiết).
- Ô phải: ghi ba điểm đầu $2,\tfrac52,\tfrac{21}8$ trên đường $V(\mathrm M)$.

**3. L04-5-09: so cùng lượng công việc và nêu kết quả.**
- Dải "đồng bộ": mỗi lượt chiếm hai cột bước, ghi $(2;1)$ ở cột 2, $(\tfrac{11}4;\tfrac74)$ ở cột 4, $(\tfrac{25}8;\tfrac{17}8)$ ở cột 6.
- Thêm cột cuối "sai số sau 6 lần cập nhật một ô":
  - tại chỗ $\tfrac{33}{128}\approx0{,}26$ (Bài tập 04.3, Mát trước Nóng);
  - không đều $\tfrac{43}{128}\approx0{,}34$;
  - đồng bộ $\tfrac38\approx0{,}38$.
  - Cả ba lịch đều tiến, với tốc độ khác nhau. Đây là "kết quả" của vòng rút gọn, và cũng là lý do để chọn lịch.
  - Số $\tfrac{43}{128}$ chưa có trong ghi chú; xem câu hỏi cho tác giả 2.
- Hai ô đầu dải "tại chỗ": ghi "$\max\{1,2\}$" và "$\max\{\tfrac32,-10\}$" thay cho chỉ kết quả, để bước tính tay thật sự có trên hình.
- Câu nối: "Lặp giá trị: 736 lượt, mỗi lượt cập nhật đủ 324 ô." (12 chữ). Câu này nêu đúng giới hạn bằng số; ý "cả ô đã gần đúng" không kiểm được trên trang.

**4. L04-5-02: câu tổng quát cho "Trực quan."**
- "**Trực quan.** Một lượt $T_*$ là cải thiện tham lam rồi một lượt đánh giá; từ $v_{\pi_{\mathrm{nh}}}$, tham lam là luôn chậm:" (giữ công thức hiển thị).
- Thêm khoảng 12 âm tiết, tổng khoảng 40/40; 3 ký hiệu nội dòng (ước). Nếu vượt, rút chú giải thành "(1) hành động tốt nhất · (2) nhìn trước".
- Như vậy nhãn "cải thiện + một lượt $T_\pi$" của L04-5-08 có gốc ở trang định nghĩa.

**5. L04-5-01: câu nối nêu nguồn của "luôn chậm".**
- "Vòng 2 lặp chính sách: đánh giá luôn chậm cần 9 lượt." (12 chữ).
- Chuyển "từ $v_{\pi_{\mathrm{nh}}}$" vào nhãn trục ngang của hình: "lượt quét, từ $v_{\pi_{\mathrm{nh}}}$".

**6. L04-5-04: kết luận dừng ngay trong listing, không tốn âm tiết.**
- Chú thích dòng kiểm dừng: "▷ đạt ngưỡng: sai số ≤ ε (chặn phần dư)". Chữ trong `pre` không tính.
- Rút chú thích dòng 5 (khoảng 95 ký tự, dễ tràn một cột) thành "▷ cực đại thay Σₐ π(a|s)·Q(s,a)". Phần "π_V chỉ để trích chính sách" chuyển sang chú thích dòng trả về.
- Câu nối ghi "Chỉ dòng quét đổi", nhưng hai dòng được tô:
  - nếu ĐÁNH-GIÁ-LẶP ở mạch 2 không có dòng $Q$, thì ghi "Dòng quét tách đôi: nhìn trước, rồi cực đại.";
  - nếu có, thì chỉ tô dòng 5.

**7. L04-5-07: chú thích hình và hai hàng bảng.**
- Nhãn ở điểm $(\tfrac23;-\tfrac53)$ của đường đứt: "bảng không thuộc chính sách nào". Trang trần 60 nên đủ chỗ.
- Hàng "Chính sách trả về": "đã chứng nhận | chưa chứng nhận", tránh lặp "chính sách tối ưu" của hàng "Bảo đảm".
- "chặn tính trước: 917" đổi thành "chặn số lượt: 917", cùng thuật ngữ với L04-5-12(b) và mạch 2.

**8. L04-5-11: lời giải nêu cả hai phương án sai.**
- "**Lời giải:** C: Nóng chỉ hữu hạn lần. A, B: mỗi trạng thái vẫn vô hạn lần." (khoảng 9 âm tiết thêm, trần 40).
- Sửa bảng 1.9 ở `storyboard-chung.md` theo phrasing mới.

**9. L04-5-03 (thấp, đo trước):**
- Thêm "MDP hữu hạn" vào dòng 2 của `ol` nếu còn chỗ (trang khoảng 38/40, ước).
- Ngoặc $\tfrac{29}{12}$ ghi "ở nhanh". Số này trùng $\Delta_*(V_1)$ ở L04-5-05 (cả hai bằng $\gamma\cdot\Delta\nu$), nên sinh viên dễ lẫn hai nghĩa. Ghi chú diễn giả nên nói rõ.

**10. Tinh chỉnh**
- L04-5-05: "khớp tính co" thay "$T_*$ co".
- L04-5-00: thay "lịch cập nhật" (đã nằm trong "bất đồng bộ") bằng "chặn sai số khi dừng". Như vậy kiến thức của lặp giá trị có mặt trong dòng từ khóa.
- L04-5-06(a): "có nhờ chính sách ổn định" thay "có nhờ ổn định".

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L04-5-01: nguồn của "luôn chậm, từ $v_{\pi_{\mathrm{nh}}}$" (vòng 2 của lặp chính sách) phải nhớ từ ngoài trang.
  - L04-5-09: lý do bỏ quét đủ không kiểm được trên ví dụ.
- **Hiểu trực quan thuật toán:**
  - L04-5-08: một vòng giữa trục không chạy được trên xe đua.
  - L04-5-10: cơ chế giảm $\gamma$ lần mỗi đoạn chỉ được phát biểu.
  - L04-5-02: "một lượt $T_*$ = cải thiện + một lượt $T_\pi$" chỉ có ở dạng một trường hợp.
- **Mạch dẫn dắt (lệch trình tự):**
  - L04-5-08 thiếu bước tính tay của vòng rút gọn (NT-RL-14).
  - Định nghĩa của L04-5-08 hẹp hơn ghi chú và mất nối sang "cập nhật ở một số trạng thái" của L04-5-09.
  - Câu nối của L04-5-01 thiếu "vòng 2".
- **Trực quan hóa:**
  - L04-5-09: dải đồng bộ không cùng lượng công việc, không có kết quả so sánh.
  - L04-5-10: bậc thang không ghi lịch, không có vạch $\gamma\times$.
  - L04-5-07: thiếu chú thích điểm không thuộc chính sách nào.
- **Liên kết ví dụ–toán:**
  - L04-5-07: số 917 không có đường tính.
  - L04-5-10: hai nhánh của công thức không có nhãn.
- **Cân bằng trực giác–chứng minh:**
  - L04-5-08: điểm giữa trục không có bảo đảm hay giới hạn nêu rõ.
  - L04-5-10: ý tưởng chứng minh thiếu bước "ô vừa cập nhật $\le\gamma\times$ lớn nhất".
- **Từ lý thuyết đến thuật toán:** chỉ còn tinh chỉnh. Kết luận "đạt ngưỡng ⇒ sai số $\le\varepsilon$" chưa được viết ra (đề xuất 6).

## Câu hỏi cho tác giả

Mọi điểm trừ ở trên đều sửa được trong luật cố định. Các câu dưới đây là lựa chọn của tác giả, không tính vào điểm.

1. Điểm giữa trục L04-5-08 có bảo đảm hội tụ ở Mệnh đề 04.30 (Đọc thêm của ghi chú). Mặt trang có được dẫn một kết quả của mục Đọc thêm không, hay chỉ ghi giới hạn "chưa chứng minh trên trang"? Ghi một kết quả thành nhãn có thể bị coi là phần tử mới thứ hai của trang.
2. Đề xuất 1 và 3 dùng các số suy ra được nhưng chưa ghi nguyên văn trong ghi chú: $(\tfrac43;\tfrac34)$, $\tfrac{121}{48}$, $\tfrac{43}{128}$, $(\tfrac{25}8;\tfrac{17}8)$. Có thêm các số này vào `so-lieu.md` không?
3. Câu hỏi đổi vai hai bài tập (lần trước) vẫn mở: Bài tập 04.5 dùng thuật toán của mạch cuối, còn bài tổng hợp hiện dùng lặp chính sách. Dòng $V=T_*V$ đã nối hai bên, nên tôi không coi đây là điểm trừ.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | giữa mốc 8 và 9: mục đích và lý do của từng bước kể lại được từ trang, trừ hai chỗ phải dựa ngoài trang: "vòng 2" ở L04-5-01 và lợi ích của lịch ở L04-5-09. |
| Hiểu trực quan thuật toán | 8,5 | giữa mốc 8 và 9: lặp giá trị giờ kể được trọn (cải thiện lộ ra ở lượt 2), còn vòng giữa của L04-5-08 và cơ chế giảm $\gamma$ lần ở L04-5-10 chưa kể lại được. |
| Mạch dẫn dắt | 8 | mốc 8: các trang nối có lý do, nhưng L04-5-08 vẫn lệch vòng rút gọn (thiếu bước tính tay, định nghĩa hẹp hơn ghi chú). |
| Trực quan hóa | 8,5 | giữa mốc 8 và 9: mọi quá trình chính đã có hình có số; còn dải đồng bộ không cùng lượng công việc, bậc thang thiếu tên lịch và vạch $\gamma\times$. |
| Liên kết ví dụ–toán | 8,5 | giữa mốc 8 và 9: mọi công thức trung tâm có nhãn số hạng và dòng thay số trên xe đua; còn số 917 không có đường tính và hai nhánh ở L04-5-10 không có nhãn. |
| Cân bằng trực giác–chứng minh | 8,5 | giữa mốc 8 và 9: tính co và hai định lý hội tụ có cả hình trên ví dụ lẫn chỉ dẫn chứng minh; còn L04-5-08 không nêu bảo đảm của điểm giữa và L04-5-10 thiếu bước then chốt. |
| Từ lý thuyết đến thuật toán | 9 | mốc 9: mỗi dòng của LẶP-GIÁ-TRỊ gắn với $Q_V$, $T_*$, $\Delta_*$ và ngưỡng $\eta=(1-\gamma)\varepsilon$, dòng cập nhật bất đồng bộ gắn với Định lý; phần còn lại chỉ là tinh chỉnh (viết rõ "đạt ngưỡng ⇒ sai số $\le\varepsilon$"). |
