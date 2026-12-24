# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lặp chính sách", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 16 trang (L04-4-00, L04-4-15, L04-4-01, L04-4-02, L04-4-06, L04-4-03, L04-4-04, L04-4-05, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Rà soát lần 2: storyboard mạch 4 "Lặp chính sách" (Bài 04, `L04-4-00`–`L04-4-15`)

*Mục 4 của storyboard (bảng số đếm) không có trong thư mục, nên mọi số âm tiết dưới đây là ước lượng, ghi "(ước)".*

## Kể lại như sinh viên

*(Chỉ đọc mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Tôi đã tính được giá trị của một chính sách cho trước, nhưng việc đó chưa chỉ ra chính sách nào tốt hơn (`L04-4-01`). Mạch muốn tìm chính sách có giá trị bằng $v_*$ mà không phải thử từng chính sách. Bài 03 chỉ kiểm được một ứng viên và chưa chứng minh được là có nghiệm. Trên xe đua, chỉ lái chậm một bước ở Mát đã đưa $-\tfrac23$ lên $\tfrac23$ (`L04-4-02`). CartPole rời rạc hóa có $2^{324}$ chính sách, nên không thử hết được (`L04-4-03`). Mạch đi tiếp qua định lý cải thiện, phép chọn tham lam theo giá trị nhìn trước và thuật toán lặp chính sách. Cuối mạch là ba kết quả: thuật toán dừng, chính sách ổn định là tối ưu, và phương trình tối ưu có nghiệm. Trên CartPole thuật toán chạy sáu vòng.

Chỗ chưa kể lại được:
- **"Chưa chứng minh có nghiệm" là nghiệm của gì:** không rút ra được từ trang chiếu (`L04-4-01`). Trang không nêu tên phương trình tối ưu và không nói nó có $\max$ nên không giải như một hệ tuyến tính. Tôi phải đoán đó là phương trình Bellman tối ưu của Bài 03.
- **Vì sao liệt kê đắt:** con số $2^{324}$ có ở `L04-4-03`. Chi phí giải hệ cho mỗi chính sách thì không rút ra được từ trang chiếu (`L04-4-01`, `L04-4-03`), trừ khi tôi nhớ lại mạch 1.

### 2. Các phương pháp và thuật toán

**a) Định lý cải thiện chính sách** (`L04-4-04`, `L04-4-05`). Đây là tính chất, chưa phải thuật toán.
- *Ý tưởng:* đổi một bước rồi theo chính sách cũ mà không thiệt ở trạng thái nào, thì đổi hẳn cũng không thiệt.
- *Bằng lời:* ở mỗi trạng thái, đo lợi $d(s)$ khi theo chính sách mới một bước rồi quay về chính sách cũ. Nếu lợi đó không âm ở mọi nơi, thì giá trị thật của chính sách mới lớn hơn giá trị cũ ít nhất một lượng $d$. Chỗ nào $d>0$ thì giá trị tăng chặt ở đó. Trên xe đua, chỉ đổi Mát sang chậm cho lợi một bước $\tfrac43$ và lợi thật $\tfrac83$.
- *Vì sao đúng:* hình cột chồng ở `L04-4-05` cho thấy lợi thật là lợi một bước $d$ cộng các lần nhận lại $d$ mỗi khi xe quay về Mát, mỗi lần nhân thêm $\gamma$: $\tfrac43+\tfrac23+\tfrac13+\dots=\tfrac83$. Mọi đoạn đều không âm, nên tổng không nhỏ hơn đoạn đầu.
- *Chỗ chưa kể được:*
  - Ở `L04-4-05`, $d$ viết thành $T_{\pi'}v_\pi-v_\pi$, còn `L04-4-04` viết bằng $\sum_a\pi'(a\mid s)q_\pi(s,a)-v_\pi(s)$. Việc hai cách viết là một: không rút ra được từ trang chiếu (`L04-4-05`).
  - Phản ví dụ "từ $\pi_1$, chậm ở Mát: $d<0$, giá trị giảm" không có số. Giảm bao nhiêu, và có giảm ở Nóng không: không rút ra được từ trang chiếu (`L04-4-05`).

**b) Giá trị nhìn trước và cải thiện tham lam** (`L04-4-06`)
- *Ý tưởng:* với mỗi hành động, cộng thưởng của bước đầu với giá trị trạng thái kế đọc từ bảng, rồi chọn hành động có tổng lớn nhất.
- *Bằng lời:* lấy bảng $V$ của luôn nhanh. Ở mỗi trạng thái, tính hai ô (chậm, nhanh) và tô đậm ô lớn nhất. Ô có viền là hành động đang chọn, và nó bằng cột $V$. Ô đậm không nhỏ hơn ô có viền, nên chính sách chọn ô đậm thỏa giả thiết của định lý.
- *Vì sao giải được vấn đề:* dòng "Trực quan." nói rõ điều này. Tôi kể được.
- *Khác trước:* đánh giá chỉ cho một con số. Ở đây con số đó được dùng để đổi hành động.
- *Chỗ chưa kể được:*
  - Đường tính của bốn ô nằm trên cây của `L04-4-02`, cách đó bốn trang. Trên chính trang định nghĩa thì không rút ra được từ trang chiếu (`L04-4-06`).
  - Chính sách mới là "luôn chậm": trang không ghi, tôi phải tự đọc từ hai ô đậm.

**c) LẶP-CHÍNH-SÁCH** (`L04-4-07`–`L04-4-13`)
- *Ý tưởng:* đánh giá chính sách đang có, rồi cải thiện tham lam. Lặp lại cho tới khi chính sách không đổi nữa.
- *Bằng lời:*
  1. Bắt đầu từ một chính sách tất định.
  2. Giải hệ để có giá trị chính xác của nó.
  3. Ở mỗi trạng thái, tính giá trị nhìn trước cho mọi hành động. Nếu hành động cũ đã lớn nhất thì giữ, nếu không thì đổi sang hành động lớn nhất.
  4. Không trạng thái nào đổi thì trả kết quả với nhãn "ổn định". Hết ngân sách vòng thì trả chính sách vừa đánh giá với nhãn "chưa chứng nhận".

  Trên xe đua, thuật toán đi luôn nhanh → luôn chậm → $\pi_1$ rồi dừng, sau ba lần đánh giá, và giá trị tăng qua mỗi vòng (`L04-4-08`). Trên CartPole nó chạy sáu vòng, số ô đổi giảm dần về 0 (`L04-4-13`).
- *Vì sao giải được:* mỗi bước cải thiện thỏa giả thiết của định lý, nên giá trị không giảm. Giữ hành động cũ khi hòa làm cho không chính sách nào gặp lại, nên thuật toán dừng (`L04-4-10`, `L04-4-12`). Chính sách ổn định thỏa phương trình tối ưu, nên tối ưu, và phương trình có nghiệm (`L04-4-11`, `L04-4-12`).
- *Chỗ chưa kể được:*
  - **Vì sao giữ khi hòa thì không gặp lại:** cần nối "chỗ đổi có $d(s)>0$" với định lý cải thiện ("$d(s)>0$ ⇒ tăng chặt"). Mắt xích đó không rút ra được từ trang chiếu (`L04-4-12`, mục 1). Ký hiệu $\lneq$ cũng không được giải thích. Tôi dễ đọc nó là "nhỏ hơn ở mọi trạng thái", và hình `L04-4-10` (cả hai mũi tên đi lên và sang phải, nhãn "tăng chặt") củng cố cách đọc sai đó.
  - **Phép kiểm "$\pi'=\pi$" của listing chính là định nghĩa "ổn định" của `L04-4-11`:** không rút ra được từ trang chiếu (`L04-4-07`, `L04-4-11`). Listing dừng khi $\pi'=\pi$, còn định lý định nghĩa ổn định bằng "ô đang chọn đạt cực đại". Hai điều này trùng nhau nhờ quy tắc giữ khi hòa, nhưng không trang nào nói ra.
  - **Chi phí mỗi vòng:** không rút ra được từ trang chiếu (`L04-4-13`). Trang chỉ có số vòng.
  - **Vì sao cần dung sai $\tau$:** không rút ra được từ trang chiếu (`L04-4-09`). **Vì sao "chưa chứng nhận" trả chính sách vừa đánh giá:** cũng không rút ra được từ trang chiếu (`L04-4-09`).
  - **Vì sao đánh giá bằng giải hệ dù mạch 1 chê giải hệ đắt:** nay kể được, nhờ chú thích "▷ V = v_π chính xác: 'ổn định' là chứng nhận" ở `L04-4-07` và dòng 2 của `L04-4-09`.
- *Khác trước:* liệt kê thử mọi chính sách. Thuật toán này chỉ đi trên một dãy có giá trị tăng (hình `L04-4-10`) và chỉ thêm bước đổi chính sách vào đánh giá.

### 3. Các công thức chính

- **$d(s)$ và kết luận của định lý** (`L04-4-04`):
  - $\sum_a\pi'q_\pi$ là lợi tức khi theo chính sách mới một bước rồi theo chính sách cũ, đúng như dòng "Diễn giải:".
  - $d\ge0$ ở mọi $s$ là điều kiện để được kết luận.
  - $v_{\pi'}-v_\pi\ge d$ nói lợi thật không nhỏ hơn lợi một bước.
  - $d(s)>0$ cho tăng chặt tại $s$.
  - Thay số: $d=(\tfrac43;0)$ đọc được từ hai lá của cây Mát ở `L04-4-02`. Hiệu thật $(\tfrac83;0)$ thì cần $v_{\pi_2}=(2;-10)$, mà số này không có trên trang. Đường tính của hiệu thật không rút ra được từ trang chiếu (`L04-4-04`).
- **Chuỗi Neumann** (`L04-4-05`):
  - Dòng (1): hiệu giá trị bằng ma trận nghịch đảo nhân $d$.
  - Dòng (2): ma trận đó là tổng các lũy thừa, hội tụ vì $\gamma<1$.
  - Dòng (3): mọi số hạng không âm, và số hạng đầu chính là $d$.
  - Hình cho nghĩa của $\gamma^kP^kd$: lợi một bước, nhận lại mỗi khi về Mát, mỗi lần nhân $\gamma$. Kể được.
  - Vì sao vế trái của giả thiết bằng $T_{\pi'}v_\pi$: không rút ra được từ trang chiếu (`L04-4-05`).
- **$Q_V(s,a)$** (`L04-4-06`):
  - (1) là thưởng của $a$ ở bước đầu. (2) là giá trị chiết khấu của phần còn lại, đọc từ bảng. $\sum p$ lấy trung bình theo kết quả (biết từ Bài 03).
  - $Q_{v_\pi}=q_\pi$ nằm ngay trên display. Kể được.
  - Dòng thay số chỉ có trên hình của `L04-4-02`, không có trên trang này (xem mục 2b).
- **Ổn định ⇒ phương trình tối ưu** (`L04-4-11`):
  - Vế trái: ô đang chọn đạt cực đại. Vế phải: giá trị bằng ô cực đại, tức phương trình tối ưu. Kể được.
  - Thay số: $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$, $\max\{\tfrac52,-10\}=\tfrac52$. Muốn thấy hai số này bằng $v_{\pi_1}$, tôi phải lật lại hàng 3 của `L04-4-08`.
- **Chặn $\prod_s\lvert\mathcal A(s)\rvert$** (`L04-4-10`, `L04-4-12`):
  - Đó là số chính sách tất định. Tôi đoán được nhờ `L04-4-13` ("chặn $2^{324}$"), còn trên hình bốn chấm của `L04-4-10` không có chú thích "$2\cdot2=4$".
  - Ký hiệu $\lneq$ ở `L04-4-12`: không rút ra được từ trang chiếu.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Trang | Đề xuất lần trước | Bản này | Đánh giá |
|---|---|---|---|
| `4-01` | nêu giới hạn Bài 03 (chỉ kiểm ứng viên, chưa có nghiệm) | có dòng "Nhắc lại: Bài 03 chỉ kiểm một ứng viên, chưa chứng minh có nghiệm." | **Tốt phần lớn.** Còn thiếu tên phương trình và ý "có $\max$". |
| `4-02` | ghi phép tính trên nhánh, thẻ "từ đây: luôn nhanh" | đủ cả bốn nhánh | **Tốt.** Hình mang được cả dòng thay số. |
| `4-02` | câu cầu sang định lý ("đổi mọi bước: chưa biết") | không làm | Chỗ chuyển sang `4-04` vẫn thiếu lý do. |
| `4-03` | nguồn trên mặt trang, ghi rõ "mốc" | có nguồn, có "theo dấu góc: 43,6 bước" | **Tốt.** Hình CartPole chưa có. |
| `4-04`↔`4-05/06` | tính chất trước ý tưởng | đã đổi chỗ | **Tốt.** Đúng NT-RL-14. |
| `4-04` | giả thiết viết bằng $q_\pi$, thêm "chặt ⇒ tăng chặt", "Diễn giải:", "Ý nghĩa:" với $\pi_2$ | đủ cả bốn | **Tốt.** Có hai lỗi mới: mất "MDP hữu hạn" trong giả thiết, và trang có 5 công thức nội dòng (trần 4). |
| `4-05` | "hội tụ vì $\gamma<1$", hình cột chồng, phản ví dụ chuyển về đây | đủ cả ba | **Tốt về hình** (đúng số: $\tfrac43+\tfrac23+\dots=\tfrac83$, cột Nóng bằng 0). Phản ví dụ mất hết số. Trang có thể vượt trần 40 (ước ≈ 45). |
| `4-06` | $Q_{v_\pi}=q_\pi$, cột $V$, viền ô đang chọn, dòng "Trực quan." | đủ | **Tốt.** Dòng thay số chuyển sang hình `4-02` thay vì đặt trên trang công thức. |
| `4-07` | chú thích nối từng dòng listing với tính chất; ghi "hàm động lực" | chú thích đủ; Đầu vào ghi "$p$" | **Tốt.** Thiếu chữ "MDP hữu hạn", "hàm động lực". Chưa có dải hình vòng lặp. |
| `4-08` | in đậm ô cực đại; nhắc nguồn của $V$ | đủ | **Tốt.** |
| `4-09` | "mất bảo đảm dừng"; lý do của "chưa chứng nhận" | làm vế đầu | Một nửa. |
| `4-10` | giả thiết MDP hữu hạn, $I_{\max}\ge\prod$; "đôi một khác nhau"; nhãn mũi tên | có MDP hữu hạn và nhãn mũi tên | Một nửa. Thiếu $\gamma<1$ và $I_{\max}$. "Tăng chặt giá trị" dễ hiểu sai. |
| `4-11` | (c) dẫn mệnh đề dừng; "Ý nghĩa:" có số | đủ | **Tốt.** Hết vòng quanh. Nhưng mất "MDP hữu hạn" trong giả thiết. |
| `4-12` | đổi tiêu đề, xếp chuỗi một chiều dừng → ổn định → tối ưu | đủ | **Tốt về thứ tự.** Mục 1 quá ngắn, bỏ mắt xích "$d(s)>0$ ⇒ tăng chặt". |
| `4-13` | dòng chi phí mỗi vòng | **không làm** | Bước 8 vẫn thiếu chi phí. |
| `4-15` | (c) bắt đầu từ chính sách tham lam ở (a) | có | **Tốt.** |

Nhìn chung, các lỗi nặng của lần trước đã được sửa: thứ tự tính chất → ý tưởng, vòng quanh ở phần tồn tại, mắt xích tham lam → định lý, chứng minh Neumann chỉ có chữ. Phần còn lại tập trung ở cụm dừng hữu hạn và chi phí (`4-09`, `4-10`, `4-12`, `4-13`). Có thêm một lỗi mới: giả thiết "MDP hữu hạn" bị rơi ở hai định lý.

---

## Kiểm trình tự NT-RL-14 (bài toán 2)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1 bài toán | `4-01` | Đúng chỗ. Đã nêu giới hạn của Bài 03. Còn thiếu tên phương trình và ý "phi tuyến (có $\max$)". |
| 2 ví dụ | `4-02` | Đúng. Dùng ví dụ chung xe đua. |
| 3 ứng dụng có nguồn | `4-03` | Có nguồn, nhưng là bài thực hành chứ chưa phải ứng dụng thực tế. Ghi chú §1.2 có ứng dụng thật thuộc bài toán điều khiển (chính sách bảo trì mặt đường Arizona, Golabi và cộng sự 1982). **Lệch nhẹ.** |
| 4 tính chất | `4-04`, `4-05` | **Đã đúng thứ tự.** |
| 5 ý tưởng + cập nhật tính tay | `4-06` | Đúng. Phép tính tay nằm trên hình `4-02`, không nằm trên trang công thức. |
| 6 listing → chạy tay | `4-07` → `4-08` | Đúng. Mỗi lượt bấm ứng với một hàm con. |
| 7 cài đặt | `4-09` | Đúng, không có mã. Hai dòng thiếu lý do. |
| 8 đánh giá | `4-10`–`4-13` | Có điểm dừng và tính tối ưu. **Thiếu chi phí mỗi vòng** ($\tfrac23n^3$ cộng $O(n^2m)$), dù tiêu đề `4-13` có chữ "chi phí". **Lệch.** Độ chệch–phương sai không áp dụng cho quy hoạch động chính xác, không trừ điểm. |
| 9 cải tiến | mạch 5 | Ngoài mạch. Dòng 2 của `4-09` đã mở sẵn ý "đánh giá gần đúng". |
| 10 câu hỏi, bài tập | `4-14`, `4-15` | Đúng. Lời giải của bài tập không lên trang. Bài tổng hợp nằm ở mạch 5. |

## Ranh giới với Bài 02–03, giả thiết, sự tồn tại

- **Không định nghĩa lại khái niệm cũ: đạt.**
  - $q_\pi$, chính sách tham lam, phương trình tối ưu và "Định lý chứng nhận của Bài 03" đều chỉ được nhắc lại.
  - $Q_V$ là khái niệm mới, áp cho bảng bất kỳ, và đã ghi $Q_{v_\pi}=q_\pi$.
- **Giả thiết, so với ghi chú:**
  - `L04-4-04`: thiếu "MDP hữu hạn" (Định lý 04.14 có). Đây là lỗi mới so với bản trước.
  - `L04-4-11`: thiếu "MDP hữu hạn" (Định lý 04.18 có).
  - `L04-4-10`: thiếu "$\gamma<1$" và "$I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$" (Mệnh đề 04.17). Thiếu điều kiện sau thì "dừng sau tối đa $\prod$ vòng" vô nghĩa, vì thuật toán luôn dừng theo ngân sách.
  - `L04-4-07`: Đầu vào chỉ ghi "$p$". Ghi chú ghi "MDP hữu hạn với hàm động lực $p$".
- **Sự tồn tại: đạt.**
  - `4-01` dùng $v_*$ theo nghĩa cận trên đúng của Bài 03, nên không giả thiết trước điều gì.
  - Chuỗi ở `4-12` đi đúng chiều: dãy tăng, không lặp → có $\pi$ ổn định → thỏa phương trình tối ưu → $v_\pi=v_*$.
  - (c) của `4-11` dẫn mệnh đề dừng. Không còn vòng quanh.

---

## Góp ý theo trang

**`L04-4-01`** (ước 30 → 35/40). Đổi dòng thứ ba thành: "**Nhắc lại:** Bài 03 chỉ kiểm một ứng viên; phương trình tối ưu có $\max$, chưa chứng minh có nghiệm." Như vậy "nghiệm" có chủ ngữ, và đích thứ hai của mạch khớp với (c) ở `4-11`.

**`L04-4-02`** (ước 20 → 28/30).
- Thêm một dòng hiện dần cuối trang: "Đổi ở mọi bước: chưa có bảo đảm." Đây là lý do cần định lý ở `4-04`.
- Gốc mỗi cây ghi nhãn "$q_{\pi_{\mathrm{nh}}}(\mathrm M,\cdot)$" và "$q_{\pi_{\mathrm{nh}}}(\mathrm N,\cdot)$" (nhãn công thức, không tính âm tiết). Sinh viên sẽ thấy giá trị trên lá chính là $q_\pi$, ký hiệu mà `4-04` dùng ngay sau.
- Tiêu đề nên đổi thành "Ví dụ: đổi hành động một bước", vì trang có cả Nóng.

**`L04-4-03`**
- Thêm một dòng nguồn: "Cùng bài toán: chính sách bảo trì mặt đường Arizona (Golabi và cộng sự, 1982)." Đây là ứng dụng thực tế của bước 3.
- Nếu `L04-1-08` đã có hình CartPole, dùng lại một hình nhỏ (xe, cột, góc $\theta$, lưới "$3\cdot3\cdot6\cdot6=324$ ô") và bỏ hàng "Trạng thái" của bảng để giữ trần 30.
- Đổi "$\hat p$ từ mẫu" thành "$p$ ước lượng từ mẫu" để bớt một ký hiệu mới.

**`L04-4-04`** (ước 38 → 34/40; 5 → 3 công thức nội dòng).
- Giả thiết: "**Định lý.** MDP hữu hạn, $\gamma<1$, hai chính sách trên trạng thái:".
- "**Ý nghĩa:** chỉ đổi Mát sang chậm: $\tD{v_{\pi_2}}-\tD{v_{\pi_{\mathrm{nh}}}}=(2;-10)-(-\tfrac23;-10)=(\tfrac83;0)\ge d=(\tfrac43;0)$." Một công thức nội dòng mang luôn đường tính của hiệu thật. $d$ đọc từ hai lá cây Mát ở `4-02`.

**`L04-4-05`** (ước 45 → 32/40).
- Rút ba mục `ol`:
  - (1) "Nghịch đảo của Bài 03."
  - (2) "Hội tụ vì $\gamma<1$; số hạng không âm."
  - (3) "Số hạng đầu là $d$, theo giả thiết không âm."
- Đổi nhãn hình thành "×½ mỗi lần về Mát" (≤ 5 âm tiết, không tính).
- Trả số cho phản ví dụ: "**Lưu ý:** từ $\tC{\pi_1}$, đổi Mát sang chậm: $d(\mathrm M)=\tfrac{11}4-\tfrac72<0$; giá trị về $(2;2)$, giảm cả ở Nóng." Sinh viên sẽ thấy dòng (3) gãy, và thấy cái giảm lan sang cả trạng thái không đổi hành động.
- Nối $d$ ở dòng (1) với `4-04`: viết "$d=T_{\pi'}\tD{v_\pi}-\tD{v_\pi}$ (vế trái giả thiết trừ $v_\pi$)" trong display, hoặc ghi nhãn "(như định lý)".
- Bố cục: display ba dòng, `ol` và hình 760 px đặt cạnh nhau trên cùng một trang là dày. Nên kiểm trên khung 1280×720.

**`L04-4-06`**
- Thêm display thứ hai (không tính âm tiết): $\tD{Q_V}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\cdot\tD{(-\tfrac23)}=\tfrac23$. Đây là dòng thay số mà mục 1.7 của storyboard chung hứa, và nó đặt ngay dưới công thức có nhãn (1), (2).
- Ghi chú dưới bảng "$V=v_{\pi_{\mathrm{nh}}}$" phải lên mặt trang.
- Kết dòng "Trực quan." bằng "… chọn ô đậm: luôn chậm." để kết quả cải thiện có trên trang.

**`L04-4-07`**
- Thay câu nối bằng một dải hình nhỏ: $\pi$ →"đánh giá"→ $v_\pi$ →"cải thiện tham lam"→ $\pi'$ ↺, nhánh ra "$\pi'=\pi$: ổn định". Mỗi nhãn ≤ 5 âm tiết. Trang thành trang có hình, trần 30 (ước 27).
- Đầu vào: "MDP hữu hạn, hàm động lực $p$, $\gamma<1$, chính sách tất định đầu, ngân sách $I_{\max}$".
- Hai dòng chú thích dài (khoảng 85–90 ký tự) sẽ tràn cột. Rút thành "▷ chính xác: nhãn là chứng nhận" và "▷ giữ khi hòa → tăng chặt".
- Câu nối hay dải hình nên có "(policy iteration)" ở lần đầu thuật ngữ lên mặt trang.

**`L04-4-09`** (ước ≈ 39/40). Mỗi dòng cần có lý do:
- "Làm tròn có thể phá hòa: coi hòa khi lệch ≤ $\tau=10^{-9}$, giữ hành động cũ."
- "Đánh giá lặp có ngưỡng thay giải hệ: mất chứng nhận, mất bảo đảm dừng."
- "“Chưa chứng nhận”: trả $\pi$ vừa đánh giá; $\pi'$ chưa được đánh giá."

**`L04-4-10`** (ước 28 → 37/40).
- "**Mệnh đề.** MDP hữu hạn, $\gamma<1$, đánh giá chính xác, giữ hành động cũ khi hòa, $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$:"
- "trả “ổn định” sau tối đa $\prod_s\lvert\mathcal A(s)\rvert$ vòng; giá trị không giảm, tăng chặt ở ít nhất một trạng thái."
- Trên hình: trục "$v(\mathrm{Mát})$", "$v(\mathrm{Nóng})$", tọa độ của bốn chấm, nhãn "$2\cdot2=4$ chính sách". Mũi tên ghi "vòng 1", "vòng 2" cho khớp hàng của `4-08`. Bỏ nhãn "tăng chặt" trên mũi tên, hoặc đổi thành "không giảm", để hình không dạy sai rằng mọi tọa độ đều tăng.

**`L04-4-11`** (ước ≈ 48/50; 4 công thức nội dòng).
- "**Định lý.** MDP hữu hạn, $\gamma<1$; chính sách tất định ổn định (stable policy):"
- Display: thêm "$\ (\Leftrightarrow\ \pi'=\pi)$" sau vế trái (không tính âm tiết). Phép kiểm dừng của listing nối thẳng vào giả thiết.
- (c): "mệnh đề trước có chính sách ổn định: phương trình tối ưu có nghiệm $\tD{v_*}$."
- Display "Ý nghĩa:" viết thêm "$=\tD{v_{\pi_1}}(\mathrm M)$", "$=\tD{v_{\pi_1}}(\mathrm N)$".

**`L04-4-12`** (ước 28 → 38/50).
- Display dòng (1): thay $\lneq$ bằng "$\tD{v_{\pi^{(0)}}}\le\tD{v_{\pi^{(1)}}}\le\cdots$, hai bảng liền nhau khác nhau".
- `ol`:
  - (1) "Chỗ đổi có $d(s)>0$ nhờ giữ khi hòa; định lý cải thiện: tăng chặt ở đó; không chính sách nào gặp lại."
  - (2) "Ổn định: ô đang chọn đạt cực đại, bằng $\tD{v_\pi}(s)$."
  - (3) giữ nguyên.
- Nếu muốn hình (trần 40): chuỗi năm ô "$\pi^{(0)}$" → "dãy tăng, không lặp" → "$\pi$ ổn định" → "phương trình tối ưu" → "$v_\pi=v_*$, có nghiệm". Khi đó bỏ chữ của mục (2), (3).

**`L04-4-13`** (ước 29 → 37/40).
- Thêm: "Mỗi vòng: giải hệ $\tfrac23n^3$, cải thiện $O(n^2m)$; sáu vòng ≈ $1{,}4\cdot10^8$ phép tính." Số $2{,}3\cdot10^7$ cho mỗi hệ $n=324$ là của ghi chú §1.1.
- Kết quả viết rõ hơn: "giữ cột trung bình 343,4 bước (tối đa 500)".
- Cột trên hình ghi số 173, 87, 23, 10, 1, 0, kèm vạch "324 ô".

**`L04-4-14`, `L04-4-15`**: không cần sửa. Có thể thêm một dòng dưới bảng lời giải: "Mát giữ chậm ($2>0$); Nóng đổi ($-1>-10$)."

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- `L04-4-01`: "chưa chứng minh có nghiệm" không nói nghiệm của phương trình nào, cũng không nói phương trình có $\max$.

**Hiểu trực quan thuật toán**
- `L04-4-12` (mục 1): mắt xích then chốt "giữ khi hòa ⇒ chỗ đổi có $d(s)>0$ ⇒ tăng chặt ⇒ không lặp" bị nén thành một câu.
- `L04-4-07`/`L04-4-11`: phép kiểm $\pi'=\pi$ chưa được nối với định nghĩa "ổn định".
- `L04-4-09`: dung sai $\tau$ và nhãn "chưa chứng nhận" không có lý do.

**Mạch dẫn dắt**
- `L04-4-13`: **lệch bước 8 của NT-RL-14**, thiếu chi phí mỗi vòng.
- `L04-4-03`: bước 3 dùng bài thực hành, chưa có ứng dụng thực tế.
- `L04-4-02`/`03` → `L04-4-04`: chỗ chuyển thiếu lý do vì sao phép đổi một bước cần một định lý.

**Trực quan hóa**
- `L04-4-07`: vòng đánh giá ↔ cải thiện, quá trình trung tâm của mạch, chưa được vẽ.
- `L04-4-12`: chuỗi tồn tại vẫn chỉ có chữ.
- `L04-4-10`: hình thiếu trục và tọa độ trong mô tả, nhãn "tăng chặt" dễ hiểu sai.
- `L04-4-03`: không có hình CartPole.

**Liên kết ví dụ–toán**
- `L04-4-06`: dòng thay số của $Q_V$ nằm trên hình `4-02`, cách bốn trang.
- `L04-4-04`: hiệu thật $(\tfrac83;0)$ cần $v_{\pi_2}$, mà số này không có trên trang.
- `L04-4-05`: phản ví dụ không có số; $T_{\pi'}v_\pi$ chưa được nối với vế trái của giả thiết.
- `L04-4-12`: ký hiệu $\lneq$ không được giải thích.

**Cân bằng trực giác–chứng minh**
- `L04-4-04`, `L04-4-11`: thiếu giả thiết "MDP hữu hạn"; `L04-4-10` thiếu $\gamma<1$ và $I_{\max}\ge\prod$. Các kết quả này không phát biểu đúng như ghi chú.
- `L04-4-10`/`L04-4-12`: mệnh đề dừng hữu hạn có hình trực giác nhưng ý tưởng chứng minh còn mỏng.
- Ước lượng số đếm: `L04-4-05` có thể vượt trần 40; `L04-4-04` có 5 công thức nội dòng, vượt trần 4. Cả hai sửa được như ở mục góp ý.

**Từ lý thuyết đến thuật toán**
- `L04-4-07`: dòng "nếu $\pi'=\pi$: ổn định" chưa được gắn với giả thiết của định lý ở `L04-4-11`. Mọi dòng khác của listing đều đã có chú thích tính chất.

## Câu hỏi cho tác giả

1. **Chu trình khi đổi lúc hòa** (`L04-4-10`, `L04-4-12`). Ví dụ cụ thể của ghi chú (trừ $c=\tfrac{25}2$ vào mọi thưởng: $\pi_1\to$ luôn nhanh $\to\pi_1\to\cdots$) là một cách tham số hóa thứ hai của xe đua, nên TB25 không cho lên mặt trang. Phần lý do trừu tượng ("đổi khi hòa: giá trị đứng yên, có thể quay lại chính sách cũ") thì lên trang được mà không trái luật. Tác giả có muốn cho phép thêm một dòng kết quả của ví dụ cụ thể không? Điểm này không tính vào điểm.
2. **Nhãn bài toán của `L04-1-07`.** Golabi (1982) và Rust (1987) là bài toán điều khiển nhưng đang ghi nhãn bài toán 1. Có muốn gắn `L04-1-07` cho cả hai bài toán (sửa ở mạch 1, ngoài phạm vi mạch này) không? Dòng nguồn đề xuất cho `L04-4-03` không phụ thuộc câu trả lời.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ `4-01`, `4-03`, chỉ còn phải đoán "nghiệm" là của phương trình nào và vì sao phương trình đó khó. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được ý tưởng, các bước và lý do tham lam thỏa định lý, nhưng bước then chốt "giữ khi hòa ⇒ tăng chặt ⇒ không lặp" (`4-12`) chỉ có một câu nén cùng ký hiệu $\lneq$, và phép kiểm $\pi'=\pi$ chưa nối với "ổn định". |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự tính chất → ý tưởng đã đúng, chuỗi tồn tại đi một chiều; còn lệch bước 8 (thiếu chi phí ở `4-13`), bước 3 chưa có ứng dụng thực tế, và chỗ chuyển `4-02`→`4-04` thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây có phép tính, cột chồng Neumann và đường đi trên mặt phẳng giá trị đều mang ý chính; vòng lặp đánh giá ↔ cải thiện (`4-07`) và chuỗi tồn tại (`4-12`) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mọi số hạng của $Q_V$, $d$ và chuỗi Neumann có nghĩa trên xe đua, nhưng dòng thay số của $Q_V$ cách bốn trang, hiệu thật ở `4-04` thiếu $v_{\pi_2}$, phản ví dụ ở `4-05` không có số. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý cải thiện và định lý tối ưu có cả trực giác lẫn ý tưởng chứng minh; mệnh đề dừng hữu hạn có ý tưởng chứng minh mỏng, và giả thiết "MDP hữu hạn", $\gamma<1$, $I_{\max}$ bị rơi ở `4-04`, `4-10`, `4-11`. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi dòng listing có chú thích gắn với một tính chất, chỉ còn phép kiểm "$\pi'=\pi$" chưa được nối với định nghĩa ổn định ở `4-11`. |
