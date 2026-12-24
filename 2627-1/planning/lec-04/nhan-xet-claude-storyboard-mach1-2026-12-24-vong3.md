# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-09, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-08, L04-1-06, L04-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,75).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-1-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát storyboard mạch 1 "Mở đầu", Bài 04 (bản sửa lần hai)

Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` (mục 1–2) và `ghi-chu.md` (đầu bài, §1.1–1.2, các chỗ có CartPole, Tình huống 04.1). Mục 4 (số đếm) mà các trang ghi "xem mục 4" không có trong các tệp được gửi. Vì vậy mọi số âm tiết dưới đây là tôi ước, ghi "(ước)".

---

## 1. Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của phần này

Bài 03 để lại hai phương trình (L04-1-02). Phương trình của $v_\pi$ tuyến tính, giải hệ tốn $\tfrac23n^3$ phép tính. Phương trình có $\max$ thì chỉ kiểm được một bảng cho sẵn, và chưa rõ nó có nghiệm hay không.

Khi biết $p$, còn lại hai bài toán (L04-1-05): cho $\pi$ thì tính $v_\pi$; và tìm $\pi_*$ có giá trị lớn nhất ở mọi trạng thái, mà $\pi_*$ còn "chưa rõ tồn tại". Trên xe đua, cách cũ vẫn chạy (L04-1-06): có $2\cdot2=4$ chính sách nên giải bốn hệ. Thế bảng của $\pi_1$ vào phương trình có $\max$ thì hai trạng thái trả lại đúng số cũ, nên $\pi_1$ tối ưu. Nhưng CartPole 324 ô cần $2^{324}$ hệ, "không khả thi" (L04-1-08), và các hệ thống thật còn lớn hơn (L04-1-07).

Vì thế cần một phép lặp "thế vào vế phải" (hình L04-1-05) thay cho cả giải hệ lẫn liệt kê. Đó là câu hỏi trung tâm ở L04-1-09.

Ý 1 kể lại được trọn vẹn từ mặt trang. Không có chỗ nào phải ghi "không rút ra được".

### 1.2 Các phương pháp xuất hiện

Mạch 1 chưa có thuật toán của bài. Nó có hai cách làm của Bài 03 và một phép lặp được hứa trước.

| Phương pháp | Ý tưởng một câu | Các bước bằng lời | Vì sao giải được | Khác cách trước ở đâu |
|---|---|---|---|---|
| Giải hệ (L04-1-02 dòng trên; hộp trái hình L04-1-05) | Giá trị của $\pi$ là nghiệm của một phương trình tuyến tính. | Viết phương trình ở mọi trạng thái rồi giải hệ. Cách giải là phần nhắc lại, chấp nhận được. | "tuyến tính" | Cách gốc; $n$ gấp 10 thì công gấp 1000. |
| Liệt kê rồi kiểm (L04-1-06; hộp phải hình L04-1-05) | Giải hệ cho mọi chính sách tất định, rồi kiểm ứng viên tốt nhất bằng phương trình có $\max$. | Mỗi trạng thái chọn một hành động, được $2\cdot2=4$ chính sách. Đọc bốn hàng giá trị (lấy từ Bài 03) và chọn $\pi_1$, vì nó lớn nhất ở cả hai cột. Thế bảng của $\pi_1$ vào vế phải có $\max$ ở Mát và Nóng; mỗi trạng thái trả lại đúng số cũ. Từ đó kết luận $\pi_1$ tối ưu. | Phương trình dưới chỉ "kiểm bảng cho sẵn" (L04-1-02), và L04-1-06 làm đúng phép kiểm đó. Còn một chỗ phải đoán nhẹ: trang không gọi tên công thức hiển thị là phương trình dưới của L04-1-02. Tôi nhận ra nhờ chữ $\max$ và màu teal của $\tfrac72$, $\tfrac52$. | Nhân chi phí giải hệ với $\prod_s\lvert\mathcal A(s)\rvert$. CartPole cần $2^{324}$ hệ. |
| Phép lặp được hứa (mũi tên "thế vào vế phải, lặp" ở hình L04-1-05; luận điểm bìa) | Dùng vế phải của phương trình như một phép gán, rồi lặp lại. | Chỉ có nhãn. Mạch 2 làm phần này, nên không trừ điểm. | Mũi tên chung dưới hai hộp cho thấy cách này dùng được cả khi có $\max$. | Không giải hệ, không liệt kê. Tôi tự nhận ra công thức ở L04-1-06 chính là một lần "thế vào vế phải", nhưng trang không nói ra. Bìa gọi phép này là "nhìn trước một bước", hình gọi là "thế vào vế phải"; hai tên chưa được nối với nhau. |

### 1.3 Các công thức chính

**Phương trình trên (L04-1-02)**
- Khóa màu cho tôi biết $\pi(a\mid s)$ là chính sách, $r$ là thưởng, $\gamma$ là chiết khấu, $v_\pi$ là giá trị.
- $p$ là "hàm động lực", đọc được từ dòng Giả thiết ngay trên.
- Tổng ngoài lấy trung bình theo hành động mà $\pi$ chọn. Tổng trong lấy trung bình theo trạng thái kế. Ngoặc vuông là thưởng một bước cộng giá trị kế đã chiết khấu. Hai vế đều có $v_\pi$, nên phương trình tuyến tính.
- **$n$ trong $\tfrac23n^3$: không rút ra được từ trang chiếu (L04-1-02, L04-1-05).** Tôi chỉ đoán được $n$ là số trạng thái khi gặp $\tfrac23\cdot324^3$ ở L04-1-08.
- Mạch 1 không có dòng thay số cho phương trình này. Bảng chỉ ghi "giá trị: Bài 03".

**Phương trình dưới (L04-1-02)**
- $\max_a$ thay cho trung bình theo $\pi$. $v$ không có chỉ số là "một bảng cho sẵn".
- Dòng thay số nằm ở L04-1-06.

**Công thức kiểm (L04-1-06)**
- $1$, $2$, $-10$ là thưởng trên các cạnh của hình. $\tfrac12$ đứng ngoài là $\gamma$ (nhãn trên hình). $\tfrac12$ bên trong là xác suất của hai nhánh.
- $\tfrac72$, $\tfrac52$ là bảng của $\pi_1$.
- $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$ trả lại đúng $v(\mathrm M)$.
- **Nhánh "nhanh" ở Nóng chỉ ghi $-10$, không có số hạng chiết khấu: không rút ra được từ trang chiếu (L04-1-06).** Hình ghi "Quá nhiệt (kết thúc)", nhưng không chỗ nào nói giá trị ở trạng thái kết thúc bằng 0.

**$\prod_s\lvert\mathcal A(s)\rvert$, $2^{324}$, $\tfrac23\cdot324^3$ (hình L04-1-05, L04-1-08)**
- Đọc được nhờ nhãn "2 · 2 = 4 chính sách" và câu "mỗi ô chọn độc lập".
- $\mathcal A(s)$ không được nhắc nghĩa, nhưng đoán được từ "hai hành động mỗi ô".

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L04-1-06: thay "Chứng nhận:" bằng công thức kiểm (hiện dần) và dòng "Kết luận:" | Đã làm, đúng nguyên văn | Tốt. Đây là chỗ hở lớn nhất lần trước, nay đã lấp. Còn hai điểm: số hạng ở trạng thái kết thúc, và công thức chưa được gọi tên (mục 3.1). |
| L04-1-06: đưa $\gamma=\tfrac12$ vào hình | Đã làm | Tốt. |
| L04-1-06: gộp tiêu đề cột giá trị để đủ trần 4 ký hiệu nội dòng | Chưa làm | Trang có $\pi_1$, $\pi_2$, $v(\mathrm M)$, $v(\mathrm N)$, $v_*$: năm ký hiệu khác nhau (ước). Còn vượt trần (mục 3.1). |
| L04-1-06: nhãn "2 · 2 = 4 chính sách" | Đã làm | Tốt. Câu hỏi CartPole nay có chỗ để nối về. |
| L04-1-06: in đậm số lớn nhất mỗi cột | Đã bỏ ("không in đậm theo cột") | Chấp nhận được. Phép kiểm nay mang ý "$\pi_1$ tối ưu", mà phép kiểm này đúng cho mọi chính sách, kể cả ngẫu nhiên. Số in đậm chỉ so được bốn chính sách tất định. |
| L04-1-05: "tìm $\pi_*$ có giá trị lớn nhất ở mọi trạng thái" | Đã làm | Tốt. Viền đứt "chưa rõ tồn tại" nay có nghĩa, và $v_*$ không xuất hiện trước khi có số. |
| L04-1-05: bỏ câu nối, đưa "quy hoạch động" vào tiêu đề | Đã làm | Tốt. |
| L04-1-05: chip vào/ra cho hai hộp | Đã làm một phần | Hộp "Đánh giá" chỉ có chip vào $\pi$, không có $p$. Sinh viên có thể hiểu là bài toán đánh giá không cần mô hình (mục 3.2). |
| L04-1-07: đổi tên hàng thành "cần tìm" | Đã làm | Tốt. Tên hàng mới cũng làm lộ rõ lệch E: cả ba mục cần tìm đều thuộc kiểu điều khiển (mục 4). |
| L04-1-08: khép bằng "$2^{324}$ hệ thì không" | Đã làm ("không khả thi") | Tốt, ngắn hơn bản đề xuất. Chữ "bài thực hành" đã bỏ. Không sao, vì CartPole đã quen từ Bài 03. |
| L04-1-02: thêm chữ "tốn" | Chưa làm | Trang đã khoảng 40/40 (ước), nên bỏ qua được. |
| L04-1-01 và hình L04-1-05: một cách gọi phép lặp | Chưa làm | Vẫn là hai cách gọi (mục 3.4). |
| L04-1-04: tên mạch 5 che mất lặp chính sách tổng quát và quy hoạch động bất đồng bộ | Giữ, có ghi lý do (mục 8, điểm 7) | Chấp nhận như một quyết định đã ghi; là tinh chỉnh. |
| Ghi số đo vào mục "Số đếm" từng trang | Chưa làm | Ba trang L04-1-02, L04-1-06, L04-1-08 vẫn sát hoặc vượt trần (ước). |

**Tóm lại:** các đề xuất ưu tiên 1–3 lần trước đã được làm đúng ý. Phần còn lại là tinh chỉnh ở L04-1-06 và hình L04-1-05, cộng lệch E vẫn còn mở.

---

## 3. Góp ý theo trang, theo thứ tự ưu tiên

### 3.1 Ưu tiên 1 (L04-1-06): cho thấy phép kiểm cũng là phép sẽ được lặp, và hiện mọi số hạng

**(a) Sửa công thức hiển thị.** Công thức hiển thị không tính âm tiết, nên sửa ở đây không tốn gì.
- Ở Nóng, viết đủ nhánh nhanh thành $\tA{-10}+\tB{\tfrac12}\cdot\tD0$. Số 0 nằm trên nút "kết thúc" của hình, nên chỗ hở ở 1.3 được lấp.
- Đặt `\underbrace{…}_{\tC{\pi_1}}` dưới nhánh mà $\pi_1$ chọn: nhánh nhanh ở Mát, nhánh chậm ở Nóng. Nhãn chỉ là ký hiệu, không có chữ Việt trong `\text{}`.

$$\begin{aligned}\mathrm M:&\ \max\{\tA1+\tB{\tfrac12}\cdot\tD{\tfrac72},\ \underbrace{\tA2+\tB{\tfrac12}(\tfrac12\cdot\tD{\tfrac72}+\tfrac12\cdot\tD{\tfrac52})}_{\tC{\pi_1}}\}=\max\{\tfrac{11}4,\tfrac72\}=\tD{\tfrac72}\\ \mathrm N:&\ \max\{\underbrace{\tA1+\tB{\tfrac12}(\tfrac12\cdot\tD{\tfrac72}+\tfrac12\cdot\tD{\tfrac52})}_{\tC{\pi_1}},\ \tA{-10}+\tB{\tfrac12}\cdot\tD0\}=\max\{\tfrac52,-10\}=\tD{\tfrac52}\end{aligned}$$

Sinh viên khi đó thấy hai việc:
- Nhánh có nhãn $\pi_1$ chính là phương trình trên của $\pi_1$, cho $\tfrac72$ và $\tfrac52$. Đây là dòng thay số mà phương trình trên đang thiếu ở mạch 1.
- Nhánh kia nhỏ hơn, nên $\max$ trả lại đúng bảng cũ. Không hành động nào thắng $\pi_1$.

Các số đã kiểm khớp ghi chú, Câu hỏi ôn nhanh 3.

**(b) Gọi tên phép tính bằng tiêu đề** (tiêu đề không tính âm tiết). Đề xuất: "Ví dụ: xe đua, nhìn trước một bước từ bảng của $\pi_1$".
- Tiêu đề nối công thức với chữ "kiểm bảng cho sẵn" ở L04-1-02 và với luận điểm bìa.
- Nếu tác giả chọn tên "thế vào vế phải" (mục 3.4) thì dùng tên đó ở đây.

**(c) Trần ký hiệu nội dòng và âm tiết.**
- Ước khoảng 33/30 nếu dòng nguồn được đếm: ô chữ của bảng 18, dòng "Kết luận:" 6, dòng nguồn 9.
- Cách sửa rẻ nhất: rút dòng "Kết luận:" thành "**Kết luận:** $\tC{\pi_1}$ tối ưu." Công thức đã hiện $\tfrac72$, $\tfrac52$, và $v_*$ sẽ được nhắc ở mạch 4–5, nơi sự tồn tại được chứng minh. Sau đó trang còn bốn ký hiệu ($\pi_1$, $\pi_2$, $v(\mathrm M)$, $v(\mathrm N)$) và bớt 1 âm tiết.
- Cách thứ hai: bỏ chữ "Theo" ở dòng nguồn, bớt thêm 1 âm tiết.
- Muốn giữ $v_*$ thì gộp hai cột giá trị dưới một tiêu đề $\tD{v_\pi}$. Cách này tốn thêm khoảng 1 âm tiết.
- Dù chọn cách nào, cần ghi số đo bằng `dem_mat_do.py` vào mục "Số đếm".

### 3.2 Ưu tiên 2 (hình `two-problems-deck.svg`, L04-1-05): cả hai bài toán đều dùng $p$

- Đặt một chip "$p$" phía trên, có hai mũi tên xuống hai hộp. Hộp "Đánh giá" có thêm chip vào "$\pi$". Chip ra giữ nguyên: "$v_\pi$" và "$\pi_*$" viền đứt.
- Hình khi đó tự nói: cả hai bài toán đều dùng mô hình, và bài toán đánh giá cần thêm một chính sách. Điều này khớp dòng Giả thiết của L04-1-02.
- Đổi nhãn "Bài 03: giải hệ" thành "giải hệ $n$ ẩn" (4 âm tiết, không tính). $n$ có nghĩa ngay trước "$\tfrac23n^3$ phép tính" và "$n$ gấp 10: gấp 1000", nên chỗ hở ở 1.3 được lấp. Nguồn "Bài 03" đã có ở chữ "Nhắc lại:" của L04-1-02.

### 3.3 Ưu tiên 3 (L04-1-02): gọi tên hai phương trình bằng tiêu đề

- Trang đã khoảng 40/40 (ước), nên dùng tiêu đề: "Tiên quyết: phương trình Bellman kỳ vọng và tối ưu".
- "Trên:" và "Dưới:" khi đó trỏ vào hai tên đã có, đúng ranh giới "chỉ nhắc lại". Chạy `deck_lint.py` để chắc hai chữ này không bị bắt là nhãn lạ.

### 3.4 Tinh chỉnh

- **Bìa L04-1-01 và hình L04-1-05.** Luận điểm đã chốt dùng "nhìn trước một bước". Đề xuất đổi nhãn mũi tên của hình thành "nhìn trước, lặp" (4 âm tiết) và dùng cùng chữ ở tiêu đề L04-1-06. Khi đó mạch 1 chỉ có một tên cho phép tính sẽ được lặp.
- **L04-1-07.** Ô "điểm bất động Bellman" có viền nhưng không có chú giải. Chú giải màu chỉ nói nghĩa của màu vàng. Thêm "viền: nghiệm Bellman" (4 âm tiết, không tính), để khớp chữ "nghiệm Bellman" của bìa. Không thì bỏ viền.
- **L04-1-04.** Dòng danh sách (trang được trần 60) có thể ghi tên đủ của mạch 5. Khối trên hình giữ tên ngắn.
- **L04-1-08, L04-1-09.** Đạt yêu cầu. Trang L04-1-08 khoảng 39/40 (ước).

---

## 4. Kiểm trình tự NT-RL-14 (mười bước, hai bài toán) và ranh giới

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1 bài toán | L04-1-05 ✓ | L04-1-05 (giới thiệu), L04-4-01 ✓ | $\pi_*$ có nhãn "chưa rõ tồn tại" ✓ |
| 2 ví dụ | L04-1-06 ✓ | L04-4-02 ✓ | Phép kiểm ở L04-1-06 phục vụ bài toán 2 nhiều hơn (lệch E). |
| 3 ứng dụng có nguồn | L04-1-07 (Golabi 1982, Rust 1987, Simão 2009) | L04-4-03 (CartPole của notebook) | Hàng "cần tìm" cho thấy cả ba ứng dụng đều thuộc kiểu điều khiển. L04-4-03 là mô hình của bài thực hành, chưa phải ứng dụng thực tế có nguồn (thuộc mạch 4, không trừ ở đây). |
| 4 tính chất | L04-2-01–04 ✓ | L04-4-04, 05 ✓ | |
| 5 ý tưởng và cập nhật tính tay | L04-2-05: $V_1=(2;1)$ ✓ | L04-4-06 ✓ | |
| 6 listing, rồi chạy tay | L04-2-06 → 07 ✓ | L04-4-07 → 08 ✓ | |
| 7 cài đặt | L04-2-08 ✓ | L04-4-09 ✓ | |
| 8 đánh giá | L04-2-09, 10 ✓ | L04-4-10–13 ✓ | Chệch–phương sai: xem câu hỏi 1. |
| 9 cải tiến (vòng rút gọn) | Mạch 3; giới hạn có số "Nóng đọc $V_0(\mathrm M)=0$" ✓ | Mạch 5: lặp giá trị ("9 lượt") ✓; lặp chính sách tổng quát L04-5-08; bất đồng bộ L04-5-09, 10 | Bảng chung chưa cho thấy con số giới hạn mở hai cải tiến cuối. Ghi chú §5.4 có sẵn một con số cho bất đồng bộ: "736 lượt, mỗi lượt cả 324 ô". Cần kiểm ở storyboard mạch 5. |
| 10 câu hỏi, bài tập | L04-2-11, 12; L04-3-06, 07 ✓ | L04-4-14, 15; L04-5-11–14, bài tổng hợp có lời giải ở cuối mạch 5 ✓ | Mạch 1 có "Câu hỏi:" ở L04-1-08 ✓ |

- **Khung mạch 1** đủ các phần: bìa (luận điểm 16 âm tiết, không quá 22), tiên quyết và quy ước, mục tiêu (5 dòng), nội dung, vấn đề trung tâm. Bài có 6 mạch và 70 trang, trong trần.
- **Mạch 1 có đủ những gì đề bài yêu cầu:**
  - giới hạn $n^3$ và giới hạn "phi tuyến, chỉ kiểm được": L04-1-02, hình L04-1-05;
  - hai bài toán: L04-1-05;
  - ví dụ xe đua: L04-1-06;
  - ứng dụng có nguồn: L04-1-07.

**Chỗ lệch tính vào "Mạch dẫn dắt" của mạch 1**
- **Lệch E (L04-1-06, L04-1-07)** vẫn còn. Bước 3 của bài toán 1 không có ứng dụng nào mà việc đánh giá một chính sách cho trước là đích. Cách sửa không trái luật cố định nào: bổ sung ghi chú, hoặc cho công cụ nhận nhãn hai bài toán (câu hỏi 2). Vì vậy tôi trừ nhẹ.
- **Lệch F lần trước** (cầu nối 2·2=4, câu khép "không khả thi") đã gỡ.

**Ranh giới với Bài 02–03**
- Giả thiết "MDP hữu hạn, biết $p$, $\gamma<1$" khớp ghi chú ✓.
- Hai phương trình được đưa ra dưới chữ "Nhắc lại:", không định nghĩa lại ✓.
- Phương trình dưới viết bằng $v$, không phải $v_*$, và ghi "chưa rõ có nghiệm" ✓.
- "$\pi_1$ tối ưu" dựa trên phép kiểm của Bài 03, không giả thiết có nghiệm ✓.
- Mạch 4 chứng minh sự tồn tại trước khi mạch 5 dùng tính co của $T_*$ ✓.
- Luận điểm bìa ngầm giả thiết có nghiệm, nhưng điều kiện nằm ở ghi chú diễn giả (NT11), nên không tính.

---

## 5. Câu hỏi cho tác giả

1. **Bước 8 (độ chệch–phương sai).** Quy hoạch động dùng $p$ chính xác. Nên ghi một dòng "không áp dụng: dùng $p$ chính xác" ở L04-2-10 và L04-4-13, hay bỏ mục này ở Bài 04? (Giữ từ lần trước.)
2. **Ứng dụng cho từng bài toán.** Ghi chú §1.2 không có công trình nào mà đánh giá là đích, và hàng "cần tìm" nay cho thấy cả ba công trình đều thuộc kiểu điều khiển. Tác giả chọn cách nào:
   - (a) bổ sung vào ghi chú một nguồn cho bài toán đánh giá;
   - (b) cho `order_check.py` nhận `data-bai-toan="1 2"` ở L04-1-07, để L04-4-03 chỉ cần nhắc lại bảng đó thay vì dùng CartPole của notebook làm "ứng dụng thực tế"?

   Đây là ràng buộc của công cụ, không phải luật cố định. Vì vậy lệch E vẫn bị trừ nhẹ ở "Mạch dẫn dắt".

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: ý 1 kể lại trọn vẹn từ mặt trang (hai giới hạn, hai bài toán, phép kiểm trên xe đua, $2^{324}$ "không khả thi", nhu cầu một phép lặp), không có chỗ "không rút ra được". |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách liệt kê rồi kiểm nay kể được từng bước, nhưng công thức kiểm ở L04-1-06 chưa được gọi tên là "phương trình dưới" hay "phép nhìn trước một bước", nên mối nối với phép lặp được hứa phải tự đoán. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: chỗ chuyển L04-1-06 → L04-1-08 đã có cầu nối 2·2=4 và câu khép "không khả thi", còn lệch E (bước 3 của bài toán 1 chỉ có ứng dụng kiểu điều khiển). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các hình mang ý chính và chip vào/ra đã có, còn hộp "Đánh giá" thiếu chip $p$ và viền ô Rust ở L04-1-07 chưa có chú giải. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: phương trình có $\max$ nay có dòng thay số đủ, nhưng số hạng ở trạng thái kết thúc và nghĩa của $n$ chưa có trên trang, và phương trình trên chưa có dòng thay số (sửa bằng `\underbrace` nhãn $\pi_1$). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: "$\pi_1$ tối ưu" có dòng chứng minh trên ví dụ, $2^{324}$ có lý do ("mỗi ô chọn độc lập") và trực giác 2·2=4, chi phí có trực giác "$n$ gấp 10: gấp 1000"; phần còn lại chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi giới hạn của Bài 03 có trên mặt trang và nối với một mạch qua nhãn mũi tên ở L04-1-04 và L04-1-05, và "chỉ kiểm bảng cho sẵn" nay được làm thật ở L04-1-06; còn tinh chỉnh là hợp nhất tên phép tính. |
