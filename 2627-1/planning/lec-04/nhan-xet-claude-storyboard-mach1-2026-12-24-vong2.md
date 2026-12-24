# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-09, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-08, L04-1-06, L04-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,88).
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
# Báo cáo rà soát storyboard mạch 1 "Mở đầu", Bài 04 (bản sau chỉnh sửa)

Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` (mục 1–2) và `ghi-chu.md` (§1, §2.4, §4.4, Tình huống 04.1). Mục 4 về số đếm ("xem mục 4") không có trong các tệp được gửi. Vì vậy mọi số âm tiết dưới đây là ước lượng của tôi và ghi "(ước)".

---

## 1. Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của phần này

Bài 03 để lại hai phương trình. Phương trình trên tuyến tính, giải hệ tốn $\tfrac23n^3$ phép tính, và hình ở L04-1-05 cho thấy $n$ gấp 10 thì chi phí gấp 1000. Phương trình dưới có $\max$ nên phi tuyến, chỉ kiểm được một bảng cho sẵn, và chưa ai chứng minh nó có nghiệm. Khi biết hàm động lực có hai bài toán: cho $\pi$ thì tính $v_\pi$ (đánh giá), và tìm $\pi_*$ (điều khiển), mà $\pi_*$ còn "chưa rõ tồn tại". Xe đua chỉ có bốn chính sách tất định, nên giải bốn hệ là đủ. CartPole 324 ô cần $2^{324}$ hệ, nên phải tìm một phép lặp "thế vào vế phải" dùng được cho cả hai bài toán.

Tôi kể được mạch đi từ đâu tới đâu. Còn ba chỗ vẫn phải đoán:
- **"Chứng nhận" làm gì.** Không rút ra được từ trang chiếu (L04-1-06). Trang ghi "Chứng nhận: $\pi_1$ tối ưu", nhưng không cho thấy bảng của $\pi_1$ được thế vào phương trình dưới của L04-1-02. Tôi không biết "kiểm một bảng cho sẵn" là kiểm cái gì.
- **$v_*$ ở L04-1-05.** Không rút ra được từ trang chiếu (L04-1-05). Ký hiệu xuất hiện mà không có lời nào nhắc nghĩa. Sang L04-1-06, tôi đoán được từ hai số in đậm, mỗi số lớn nhất trong cột của nó, rằng $v_*$ là giá trị lớn nhất ở từng trạng thái. Nhưng đó vẫn là đoán.
- **Vì sao $2^{324}$, và vì sao "giải được" lại là lý do phải đổi cách làm.** Lời giải ở L04-1-08 có nêu "mỗi ô chọn độc lập". Tuy vậy, cầu nối "xe đua: $2\cdot2=4$" không có trên L04-1-06. Dòng cuối của L04-1-08 dừng ở "giải được", nên ngay trước câu hỏi trung tâm tôi lại nhớ ý "một hệ thì rẻ".

### 1.2 Các phương pháp xuất hiện

Mạch 1 chưa có thuật toán của bài. Nó chỉ có các cách làm của Bài 03 và một phép lặp được hứa trước.

| Phương pháp | Ý tưởng trong một câu | Các bước bằng lời | Vì sao giải được | Khác cách trước ở đâu |
|---|---|---|---|---|
| Giải hệ (L04-1-02 trên; hình L04-1-05 hộp trái) | Giá trị của $\pi$ là nghiệm của một phương trình tuyến tính. | Viết phương trình ở mọi trạng thái, rồi giải hệ. Phép giải cụ thể không có trên trang, nhưng đây là phần nhắc lại nên chấp nhận được. | "tuyến tính" | Cách gốc; giá tăng theo bậc ba của $n$. |
| Liệt kê rồi chứng nhận (L04-1-06; hình L04-1-05 hộp phải) | Giải hệ cho từng chính sách tất định, chọn chính sách tốt nhất, rồi kiểm nó bằng phương trình dưới. | Lập bảng bốn chính sách và đọc giá trị, rồi tìm số lớn nhất mỗi cột. Bước chứng nhận thì **không rút ra được từ trang chiếu (L04-1-06)**: trang không có dòng thế bảng vào vế phải có $\max$. | Hai số in đậm cùng nằm ở hàng $\pi_1$. **Không rút ra được** vì sao kết luận phủ cả chính sách ngẫu nhiên. | Nhân chi phí giải hệ với $\prod_s\lvert\mathcal A(s)\rvert$; CartPole cần $2^{324}$ hệ. |
| Phép lặp được hứa (hình L04-1-05 "thế vào vế phải, lặp"; luận điểm L04-1-01) | Dùng vế phải của phương trình như một phép gán rồi lặp lại. | Chỉ có nhãn, chưa có bước. Mạch 2 làm phần này, nên không trừ điểm. | Mũi tên chung dưới hai hộp cho thấy nó dùng được cả khi có $\max$. | Không giải hệ và không liệt kê. Bìa gọi nó là "nhìn trước một bước", hình gọi là "thế vào vế phải". Hai cách gọi chưa được nối với nhau (tinh chỉnh). |

### 1.3 Các công thức chính

- **Phương trình trên ở L04-1-02.**
  - Khóa màu cho tôi biết $\pi(a\mid s)$ là chính sách (nền vàng: phần khác dòng dưới), $r$ là thưởng, $\gamma$ là chiết khấu, $v_\pi(s)$ và $v_\pi(s')$ là giá trị.
  - $\sum_{s',r}p(\cdot)$: **không rút ra được từ trang chiếu (L04-1-02)**. $p$ không tô màu, không có trong chú giải, và dòng giả thiết chỉ ghi "biết $p$". Tôi chỉ đoán được qua câu nối "Biết hàm động lực" ở L04-1-05, hoặc qua nhãn xác suất trên cạnh ở hình L04-1-06.
  - Kết quả: "tuyến tính, giải hệ $\tfrac23n^3$". $n$ là số trạng thái thì tôi đoán được qua $\tfrac23\cdot324^3$ ở L04-1-08.
- **Phương trình dưới ở L04-1-02.**
  - $\max_a$ (nền vàng) chọn hành động tốt nhất; $v$ không có chỉ số là "một bảng cho sẵn". Hai ý này đọc được.
  - Bảng thỏa phương trình thì là gì: **không rút ra được từ trang chiếu (L04-1-02, L04-1-06)**.
  - Trên toàn mạch không có dòng thay số nào cho phương trình này.
- **$v_{\pi_*}=v_*$ ở L04-1-05.** $v_*$ không rút ra được từ trang chiếu (L04-1-05), như đã nêu ở 1.1.
- **$\prod_s\lvert\mathcal A(s)\rvert$ (hình L04-1-05), $2^{324}$, $\tfrac23\cdot324^3$ (L04-1-08).** Đọc được nhờ câu "mỗi ô chọn độc lập một hành động". $\mathcal A(s)$ không được nhắc nghĩa, nhưng đoán được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L04-1-02: hai phương trình dạng thành phần, xếp thẳng hàng, tô vàng $\sum_a\pi(a\mid s)$ và $\max_a$ | Đã làm | Tốt. Chỗ khác nhau giữa hai bài toán nay nhìn thấy được, và $P_\pi$, $r_\pi$ đã rời khỏi trang. |
| L04-1-02: giả thiết đứng đầu, không hiện dần | Đã làm | Tốt; khớp ghi chú. |
| L04-1-02: nêu $\tfrac23n^3$ và "chỉ kiểm được bảng cho sẵn" | Đã làm, thêm "chưa chứng minh có nghiệm" | Tốt. Hai giới hạn của Bài 03 nay nằm trên mặt trang, và sự tồn tại không bị giả thiết trước. Dòng "giải hệ $\tfrac23n^3$ phép tính" thiếu động từ "tốn" (tinh chỉnh). |
| L04-1-05: lưu ý $\pi_*$ chưa chắc tồn tại | Đã làm theo cách khác: viền đứt và nhãn "chưa rõ tồn tại" ở hình | Tốt, và không tốn âm tiết. |
| L04-1-05: đặc tả hình `two-problems-deck.svg` | Đã làm, thêm mũi tên "thế vào vế phải, lặp" | Tốt. Mũi tên này lấp chỗ hở "vì sao phải là phép lặp" của lần trước. Hình chưa có chip vào/ra ($\pi\to v_\pi$; $p\to\pi_*$), nên chưa đọc được nếu thiếu hai dòng chữ (tinh chỉnh). |
| L04-1-05: đưa "quy hoạch động" vào tiêu đề để bớt âm tiết | Chưa làm | Nên làm, vì cần chỗ cho đề xuất ở mục 3.2. |
| L04-1-06: "Giải bốn hệ, rồi chứng nhận …" | Làm một phần: "Chứng nhận: $\pi_1$ tối ưu, …" | Chưa đạt. (a) "Chứng nhận:" không thuộc danh sách nhãn được phép. (b) Trang vẫn không cho thấy chứng nhận bằng cách nào (mục 3.1). |
| L04-1-06: in đậm số lớn nhất mỗi cột | Đã làm | Tốt; đây là chỗ duy nhất cho $v_*$ một nghĩa nhìn thấy được. |
| L04-1-06: nhãn nút Mát (M), Nóng (N), Quá nhiệt; nguồn "giá trị: Bài 03" | Đã làm | Tốt. |
| L04-1-06: lớp giữ một cạnh mỗi nút và nhãn "2 × 2 = 4" | Chưa làm ("không lớp") | Cầu nối tới $2^{324}$ vẫn thiếu (mục 3.3). |
| L04-1-06: kiểm trần ký hiệu nội dòng | Chưa giải quyết ("xem mục 4") | Vẫn có nguy cơ 6/4 (mục 3.1). |
| L04-1-07: hàng "cần tìm", chú thích màu vàng, viền ô Rust | Đã làm; hàng được đặt tên "bài toán" | Tốt. Nhưng tên "bài toán" dễ lẫn với "bài toán 1/2" (mục 3.4). |
| L04-1-08: hộp mở bằng "bài thực hành"; lời giải "mỗi ô chọn độc lập" | Đã làm | Tốt. |
| L04-1-08: thêm "$2^{324}$ hệ thì không" | Chưa làm | Dòng cuối dừng ở "giải được" (mục 3.3). |
| L04-1-04: ngoặc hai bài toán, nhãn bốn mũi tên, sửa câu "trùng tiêu đề" | Đã làm | Tốt. Mỗi mũi tên nay mang một giới hạn, đúng câu của ghi chú. |
| L04-1-03: dòng 4 có "chứng minh tối ưu" | Đã làm (12 âm tiết) | Tốt. |
| Lệch D (ý tưởng đứng trước tính chất ở mạch 2, 4) | Đã sửa trong bảng 1.5 chung: tính chất `L04-2-01`–`04` rồi mới đến ý tưởng `L04-2-05`; tương tự `L04-4-04`–`05` rồi `L04-4-06` | Tốt. |

Tóm lại, khoảng hai phần ba đề xuất đã được làm và làm đúng ý. Các chỗ còn lại tập trung ở L04-1-06 và L04-1-08, nơi ví dụ phải nối với công thức và với con số $2^{324}$.

---

## 3. Góp ý theo trang, theo thứ tự ưu tiên

### 3.1 Ưu tiên 1: cho thấy phép chứng nhận trên xe đua (L04-1-06)

Đây là chỗ hở lớn nhất còn lại. Cả "Liên kết ví dụ–toán" lẫn ý "chỉ kiểm một bảng cho sẵn" của L04-1-02 đều treo ở đây.

**Thay dòng "Chứng nhận: …" bằng một công thức hiển thị (hiện dần) và một dòng "Kết luận:".**

Công thức hiển thị: thế bảng của $\pi_1$ vào vế phải có $\max$ ở hai trạng thái, giữ màu của deck:

$$\begin{aligned}\mathrm M:&\ \max\{\tA1+\tB{\tfrac12}\cdot\tD{\tfrac72},\ \tA2+\tB{\tfrac12}(\tfrac12\cdot\tD{\tfrac72}+\tfrac12\cdot\tD{\tfrac52})\}=\max\{\tfrac{11}4,\tfrac72\}=\tD{\tfrac72}\\ \mathrm N:&\ \max\{\tA1+\tB{\tfrac12}(\tfrac12\cdot\tD{\tfrac72}+\tfrac12\cdot\tD{\tfrac52}),\ \tA{-10}\}=\max\{\tfrac52,-10\}=\tD{\tfrac52}\end{aligned}$$

Dòng chữ (hiện dần): "**Kết luận:** $\tC{\pi_1}$ tối ưu, $\tD{v_*}=(\tfrac72;\tfrac52)$."

Lợi ích:
- Phần thưởng 1, 2, −10 và xác suất ½ là nhãn cạnh của hình bên trái. Sinh viên tự ghép mỗi số hạng với một cạnh, và hiểu $p$ và $\max_a$ mà không cần thêm chữ.
- Hai số cuối trùng hai số in đậm. "Bảng thỏa phương trình dưới là $v_*$" nhờ đó hiện ra trên ví dụ. Đây chính là dòng thay số mà phương trình dưới của L04-1-02 đang thiếu.
- Các số đã kiểm khớp ghi chú, Câu hỏi ôn nhanh 3: $\tfrac{11}4$, $\tfrac72$; $\tfrac52$, $-10$.

Số đếm:
- Công thức hiển thị không tính âm tiết. "Kết luận:" dài bằng "Chứng nhận:", nên trang vẫn khoảng 30/30 (ước).
- Nếu trang chật, chỉ giữ dòng Nóng.
- Dòng này là phần nhắc lại Ví dụ 03.10, không phải phần tử mới.

**Trần ký hiệu nội dòng.** Hiện trang có $\gamma=\tfrac12$, $\pi_1$, $\pi_2$, $v(\mathrm M)$, $v(\mathrm N)$, $v_*$, tức 6/4 nếu lint đếm cả ô tiêu đề bảng. Đề xuất:
- gộp hai cột giá trị dưới một tiêu đề chung $\tD{v_\pi}$, với hai cột con "Mát", "Nóng";
- đưa "$\gamma=\tfrac12$" thành nhãn trong hình xe đua.

Sau hai thay đổi này còn $\pi_1$, $\pi_2$, $v_\pi$, $v_*$, tức 4/4.

### 3.2 Ưu tiên 2: cho $v_*$ một nghĩa ngay lúc nó xuất hiện (L04-1-05)

- Đổi dòng thứ hai thành "**Điều khiển** (control): tìm $\tC{\pi_*}$ có giá trị lớn nhất ở mọi trạng thái."
  - Đây là phát biểu lại bài toán, không định nghĩa lại $v_*$.
  - Viền đứt "chưa rõ tồn tại" nhờ đó mới có nghĩa: có thể không có chính sách nào thắng ở mọi trạng thái cùng lúc.
  - $v_*$ xuất hiện lần đầu ở L04-1-06, đúng chỗ có hai số in đậm.
- Bù âm tiết: bỏ câu nối, chuyển vào tiêu đề: "Bài toán: hai bài toán của quy hoạch động (dynamic programming)". Ý "biết hàm động lực" đã có ở dòng giả thiết của L04-1-02.
  - Ước khoảng 26/30. Ký hiệu nội dòng: $\pi$, $v_\pi$, $\pi_*$, tức 3/4.
- Tinh chỉnh hình: thêm chip vào và chip ra cho hai hộp, chip trái "$\pi$ → $v_\pi$", chip phải "$p$ → $\pi_*$". Khi đó hình đọc được mà không cần hai dòng chữ.

### 3.3 Ưu tiên 3: nối bảng bốn chính sách với $2^{324}$ và khép câu hỏi (L04-1-06, L04-1-08)

**L04-1-06.** Thêm vào hình xe đua một nhãn "2 · 2 = 4 chính sách" (5 âm tiết, không tính), đặt dưới hai nút Mát và Nóng; mỗi nút có hai loại cạnh. Phần "Lý do" của L04-1-08 hiện ghi rằng hộp câu hỏi "nối thẳng từ bảng bốn chính sách". Điều đó chỉ đúng khi trang này có nhãn ấy, vì L04-1-07 đứng chen giữa.

**L04-1-08.** Đề xuất viết lại (ước 39/40; bản hiện tại đã khoảng 41, nên cần đo lại bằng `dem_mat_do.py`):
- Hộp: "**Câu hỏi:** CartPole của bài thực hành: 324 ô, hai hành động mỗi ô. Liệt kê giải bao nhiêu hệ?"
- Hiện dần: "**Lời giải:** $2^{324}$, vì mỗi ô chọn độc lập."
- Hiện dần: "Một hệ: $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ phép tính, giải được; $2^{324}$ hệ thì không."

Nửa câu cuối là ý mà L04-1-09 cần. Thiếu nó, sinh viên rời trang với kết luận "giải hệ ổn".

### 3.4 Ưu tiên 4: tên hàng ở hình ứng dụng (L04-1-07)

- Đổi tên hàng "bài toán" thành "cần tìm". Tên hiện tại dễ bị đọc như "bài toán 1/2" của L04-1-05.
- Cả ba mục trong hàng (chính sách bảo trì, tham số chi phí, cách gán tải) đều thuộc kiểu điều khiển, hoặc là điểm bất động của phương trình tối ưu. Trang mang `data-bai-toan="1"` nhưng không có ứng dụng nào mà đánh giá một chính sách cho trước là mục đích. Xem mục 4, lệch E, và câu hỏi 3 cho tác giả.

### 3.5 Tinh chỉnh

- **L04-1-02.** Sửa "giải hệ $\tfrac23n^3$ phép tính" thành "giải hệ tốn $\tfrac23n^3$ phép tính" nếu còn 1 âm tiết; trang đang khoảng 39/40 (ước). "Trên:" và "Dưới:" là chỉ vị trí, không phải nhãn, nhưng nên chạy `deck_lint.py` để chắc lint không bắt chúng như nhãn lạ.
- **L04-1-01 và hình L04-1-05.** Luận điểm nói "phép nhìn trước một bước", mũi tên hình nói "thế vào vế phải, lặp". Nên chọn một cách gọi cho mạch 1, hoặc ghép thành "nhìn trước: thế vào vế phải" (≤ 5 âm tiết nếu bỏ chữ "lặp").
- **L04-1-04.** Tên "Lặp giá trị và các biến thể" che mất lặp chính sách tổng quát và quy hoạch động bất đồng bộ, hai cải tiến mà bài cam kết. Dòng danh sách (trần 60) có thể ghi "Lặp giá trị, lặp chính sách tổng quát, bất đồng bộ"; khối hình giữ tên ngắn.
- **Văn bản storyboard.** Ba trang L04-1-02, L04-1-06, L04-1-08 đều sát trần nhưng chỉ ghi "xem mục 4". Nên ghi số đo ngay trong mục "Số đếm" của từng trang.
- **L04-1-09.** Đạt yêu cầu. Thứ tự mới (câu hỏi CartPole → vấn đề trung tâm) cho chữ "phép lặp" một lý do ngay trang trước, cùng mũi tên của hình L04-1-05.

---

## 4. Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1 bài toán | L04-1-05 ✓ | L04-1-05 (giới thiệu), L04-4-01 ✓ | Không còn giả thiết ngầm rằng $\pi_*$ tồn tại ✓ |
| 2 ví dụ | L04-1-06 ✓ | L04-4-02 ✓ | Nội dung của L04-1-06 (chọn chính sách tốt nhất, chứng nhận) phục vụ bài toán 2 hơn bài toán 1 (xem E). |
| 3 ứng dụng có nguồn | L04-1-07 (Golabi 1982, Rust 1987, Simão 2009) | L04-4-03: CartPole của notebook | Ba ứng dụng của L04-1-07 đều là điều khiển (lệch E). L04-4-03 là mô hình học tập, không phải ứng dụng thực tế có nguồn (thuộc mạch 4, không tính ở đây). |
| 4 tính chất | L04-2-01–04 ✓ | L04-4-04, 05 ✓ | Lệch D lần trước đã sửa ✓ |
| 5 ý tưởng + cập nhật tính tay | L04-2-05: $V_1=(2;1)$ ✓ | L04-4-06 ✓ | |
| 6 listing → chạy tay | L04-2-06 → 07 ✓ | L04-4-07 → 08 ✓ | |
| 7 cài đặt | L04-2-08 ✓ | L04-4-09 ✓ | |
| 8 đánh giá | L04-2-09, 10 ✓ | L04-4-10–13 ✓ | Mục chệch–phương sai: xem câu hỏi 2. |
| 9 cải tiến (rút gọn) | Mạch 3: tại chỗ, thứ tự quét; giới hạn có số "Nóng đọc $V_0(\mathrm M)=0$" ✓ | Mạch 5: lặp giá trị (giới hạn có số "9 lượt") ✓; GPI (L04-5-08); bất đồng bộ (L04-5-09, 10) | Bảng chung không cho thấy con số giới hạn mở GPI và mở bất đồng bộ. Cần kiểm ở storyboard mạch 5. |
| 10 câu hỏi, bài tập | L04-2-11, 12; L04-3-06, 07 ✓ | L04-4-14, 15; L04-5-11–14, bài tổng hợp có lời giải ở cuối mạch 5 ✓ | Mạch 1 có "Câu hỏi:" ở L04-1-08 ✓ |

**Khung mạch 1.** Có đủ bìa, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm. Vấn đề trung tâm đặt sau câu hỏi CartPole (TB20) là hợp lý và không tính lệch.

**Các chỗ lệch tính vào "Mạch dẫn dắt" của mạch 1**
- **E (L04-1-06, L04-1-07).** Bước 2–3 gắn nhãn bài toán 1, nhưng phép chứng nhận và cả ba ứng dụng đều là điều khiển. Trên mặt trang, bài toán đánh giá không có ứng dụng nào mà đánh giá là đích. Cách sửa trong luật:
  - đổi tên hàng thành "cần tìm" (mục 3.4) để sinh viên không đọc nhầm;
  - phần nội dung cần ghi chú bổ sung (câu hỏi 3).
- **F (L04-1-07 → L04-1-08).** Chữ "liệt kê" ở hộp câu hỏi trỏ về bảng của L04-1-06, cách hai trang, mà không có cầu nối "2 · 2 = 4". Dòng cuối dừng ở "giải được". Cách sửa: mục 3.3.

Lệch A, B, C, R của lần trước đã được gỡ: A và R ở L04-1-02 và L04-1-05, B nhờ chữ "bài thực hành", C một phần.

**Ranh giới với Bài 02–03**
- Giả thiết ở L04-1-02 khớp ghi chú ✓. Ghi chú viết $0\le\gamma<1$; mặt trang viết $\gamma<1$, đủ dùng.
- Hai phương trình được "Nhắc lại:", không định nghĩa lại ✓.
- Sự tồn tại: L04-1-02 ghi "chưa chứng minh có nghiệm", hình L04-1-05 ghi "chưa rõ tồn tại", và mạch 4 chứng minh (Định lý 04.18(c)) trước khi mạch 5 dùng tính co của $T_*$ ✓.
- Kết luận "$\pi_1$ tối ưu" ở L04-1-06 dùng Định lý 03.17, không giả thiết tồn tại ✓.
- Luận điểm bìa "đưa mọi bảng giá trị về nghiệm Bellman" ngầm có nghiệm, nhưng điều kiện nằm ở ghi chú diễn giả theo NT11. Không tính.

---

## 5. Câu hỏi cho tác giả

1. **Bước 8 (độ chệch–phương sai).** Quy hoạch động dùng $p$ chính xác nên không có phương sai lấy mẫu. Ghi một dòng "không áp dụng: dùng $p$ chính xác" ở L04-2-10 và L04-4-13, hay bỏ mục này cho Bài 04? (Câu hỏi giữ từ lần trước.)
2. **`order_check.py` buộc mỗi trang mang một số bài toán.** Có cho phép `data-bai-toan="1 2"` ở L04-1-06 và L04-1-07 không? Nội dung hai trang phục vụ cả hai bài toán. Đây là ràng buộc của công cụ, không phải luật cố định.
3. **Ứng dụng của bài toán 1.** Ghi chú §1.2 không có công trình nào mà đánh giá một chính sách cho trước là mục đích. Có bổ sung vào ghi chú một nguồn như vậy không, hay chấp nhận rằng ứng dụng của bài toán 1 chỉ là "bước con" của các ứng dụng điều khiển? Nếu chấp nhận, nên nói điều đó ở đâu, vì hiện ghi chú không xác nhận điều này cho Golabi, công trình giải bằng quy hoạch tuyến tính.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do (n³, max phi tuyến, chưa rõ tồn tại, 2^324) nay kể lại được từ L04-1-02, L04-1-05, L04-1-08, nhưng "chứng nhận" ở L04-1-06 và $v_*$ ở L04-1-05 vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: hai bài toán được đặc tả rõ và hình hai hộp nói vì sao cần phép lặp, nhưng bước then chốt của cách làm Bài 03 (thế bảng vào vế phải có max để chứng nhận) chỉ còn một chữ ở L04-1-06. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước và thứ tự khung đúng, còn chỗ chuyển L04-1-07 → L04-1-08 thiếu cầu nối 2·2=4 cùng lệch E (ứng dụng của bài toán 1 đều là điều khiển). |
| Trực quan hóa | 8 | Mốc 8: phần khác nhau giữa hai phương trình, hai bài toán, sơ đồ neo và bảng ứng dụng đều mang ý chính, còn phép chứng nhận viết bằng chữ và hình L04-1-05 thiếu chip vào/ra. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: bảng xe đua đúng và số in đậm cho $v_*$ một nghĩa, nhưng chưa có dòng thay số nào nối ví dụ với số hạng của hai phương trình ở L04-1-02, và $p$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: chi phí, $2^{324}$ và sự chưa tồn tại đều có lý do trên trang, còn kết quả "$\pi_1$ tối ưu" thiếu dòng chứng nhận. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi giới hạn của Bài 03 nay có trên mặt trang và nối với một mạch qua nhãn mũi tên ở L04-1-04 và L04-1-05, còn "chỉ kiểm bảng cho sẵn" chưa nói kiểm điều gì. |
