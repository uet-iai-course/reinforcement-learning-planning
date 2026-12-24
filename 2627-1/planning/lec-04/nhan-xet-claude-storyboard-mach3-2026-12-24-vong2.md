# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-07, L04-3-01, L04-3-02, L04-3-03, L04-3-06, L04-3-04, L04-3-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,71).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-3-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 3, Bài 04: Cập nhật tại chỗ và thứ tự quét (bản sau chỉnh sửa)

Tôi đã tính lại mọi con số trên mặt trang. Tất cả đều đúng:
- **L04-3-03:** bảng chạy tay cho $2,\tfrac32,\tfrac{23}8,\tfrac{67}{32}$; sai số theo thành phần $(\tfrac32;\tfrac52)$, $(\tfrac32;1)$, $(\tfrac58;1)$, $(\tfrac58;\tfrac{13}{32})$; $\Delta=2$ rồi $\tfrac78$.
- **L04-3-04:** $G_{\pi_1}U=(3;\tfrac74)$ và $G_{\pi_1}V=(2;\tfrac32)$ với $U=(4;0)$, $V=0$, Mát trước Nóng; khoảng cách sau một lượt là $1\le2$.
- **L04-3-05:** dãy năm ô, quét ngược 1 lượt, quét xuôi 4 lượt. Các hàng quét xuôi là $(-1;-1;-1;10)$, $(-1{,}9;-1{,}9;8;10)$, $(-2{,}71;6{,}2;8;10)$, $(4{,}58;6{,}2;8;10)$.
- **L04-3-06:** đáp án $\tfrac94$. Phương án A ($2$) và C ($\tfrac52$) khớp hai hiểu nhầm ở bảng 1.9.

Bản này đã sửa được phần lớn góp ý lần trước. Phần còn lại là bốn chỗ sinh viên phải đoán, cộng một câu ý tưởng chứng minh có thể đọc sai.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Lượt quét đồng bộ giữ hai bảng. Vì thế, khi tính Nóng, phép tính vẫn đọc giá trị cũ 0 của Mát dù Mát vừa được 2, và Nóng chỉ được 1. Trục số trên hình cho thấy đích của Nóng là $\tfrac52$: đọc ngay giá trị mới thì Nóng được $\tfrac32$, gần đích hơn, và chỉ cần một bảng. Mạch đi theo thứ tự: ý tưởng, thủ tục ĐÁNH-GIÁ-TẠI-CHỖ, hai lượt chạy tay trên xe đua, mệnh đề "một lượt tại chỗ vẫn co với hệ số $\gamma$, điểm bất động vẫn là $v_\pi$, ngưỡng cũ vẫn dùng được", và cuối cùng thứ tự quét đổi tốc độ, minh họa trên dãy năm ô.

Ba chỗ tôi không kể lại được:
- **Mức lợi trên xe đua sau hai lượt.** Không rút ra được từ trang chiếu (L04-3-03). Từ cột sai số tôi lấy được $\tfrac58$ (phải tự lấy giá trị lớn nhất của vector). Nhưng trang không có con số của lượt đồng bộ ($\tfrac34$) để so.
- **"7 lượt thay cho 9" là số lượt để đạt điều gì.** Không rút ra được từ trang chiếu (L04-3-05). Trang không nói đó là số lượt để sai số xuống dưới $0{,}01$.
- **Chi phí một lượt có đổi không.** Không rút ra được từ trang chiếu (L04-3-01 đến L04-3-05). Hình chỉ cho thấy "1 bảng" thay cho "2 bảng".

### 2. Thuật toán và kết quả

**ĐÁNH-GIÁ-TẠI-CHỖ**
- *Ý tưởng:* chỉ giữ một bảng; tính xong trạng thái nào thì ghi đè ngay, để trạng thái tính sau đọc được giá trị mới.
- *Cách chạy:*
  - Bắt đầu với bảng toàn 0.
  - Mỗi lượt đi qua từng trạng thái theo một thứ tự cho trước, mỗi trạng thái đúng một lần.
  - Ở mỗi trạng thái, tính kỳ vọng của "thưởng cộng $\gamma$ nhân giá trị trạng thái kế" theo chính sách, đọc trên bảng hiện thời. Bảng này có thể lẫn ô vừa ghi và ô chưa ghi.
  - Ghi nhớ mức đổi lớn nhất trong lượt, rồi ghi đè giá trị mới.
  - Hết lượt: mức đổi lớn nhất không vượt ngưỡng thì trả bảng với nhãn "đạt ngưỡng"; hết ngân sách thì trả với nhãn "hết ngân sách".
- *Vì sao nó giải được bài toán:* L04-3-04 nói một lượt tại chỗ là một ánh xạ co với cùng hệ số $\gamma$ và cùng điểm bất động $v_\pi$, nên bảng tiến về $v_\pi$. Có hai chỗ tôi không kể lại được:
  - **Vì sao cần một mệnh đề mới.** Không rút ra được từ trang chiếu (L04-3-03, L04-3-04). Trang đặt tên $G_\pi$ nhưng không nói $G_\pi$ khác lượt đồng bộ $T_\pi$, nên tôi không thấy tính co của mạch 2 không dùng lại được.
  - **Vì sao "ngưỡng cũ vẫn cho sai số không quá $\varepsilon$".** Không rút ra được từ trang chiếu (L04-3-04). Tôi không biết tử số $\lVert G_\pi V-V\rVert_\infty$ của (b) chính là $\Delta$ mà listing đo. Tôi cũng không biết chặn này áp cho bảng đầu lượt, còn bảng trả về là bảng cuối lượt.
- *Ý tưởng chứng minh:* tôi đọc "ô vừa gán lệch không quá $\gamma$ lần độ lệch cũ" là độ lệch cũ *của chính ô đó*. Nhưng ở dòng thay số, ô Nóng lệch 0 lúc đầu và lệch $\tfrac14$ sau phép gán, mà $\tfrac14>\tfrac12\cdot0$. Như vậy cách đọc tự nhiên nhất của câu lại sai. Ý đúng ("$\gamma$ lần độ lệch lớn nhất ban đầu") không rút ra được từ trang chiếu (L04-3-04).
- *Khác ĐÁNH-GIÁ-LẶP ở đâu:* một bảng thay cho hai; $\Delta$ được đo ngay trong lúc quét; bảng thứ hai bỏ hẳn (câu nối L04-3-02). Kể lại được.

**Thứ tự quét (dãy năm ô)**
- *Ý tưởng:* chuyển trạng thái đi sang phải. Quét từ phải sang trái thì mỗi ô đọc ô vừa ghi; quét từ trái sang phải thì mỗi ô đọc ô chưa ghi, nên giống hệt lượt đồng bộ.
- *Kết quả:* quét ngược tới giá trị đúng sau 1 lượt, quét xuôi sau 4 lượt. Hai mũi tên "đọc ô vừa ghi" và "đọc ô chưa ghi" cho tôi kể lại được lý do.
- *Chỗ chưa đủ:* vì sao quét xuôi cần đúng 4 lượt (mỗi lượt thêm một ô đúng, lùi từ $\mathrm c_4$ về $\mathrm c_1$) thì không rút ra được từ trang chiếu (L04-3-05). Mô tả hình không ghi giá trị ô của từng hàng, cũng không có vùng tô "đã đúng".

### 3. Các công thức chính

- **Phép tính trên hình L04-3-01** $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$:
  - 1 là thưởng; $\tfrac12$ ngoài ngoặc là $\gamma$;
  - $\tfrac12\cdot2$ là nhánh sang Mát nhân giá trị mới 2; $\tfrac12\cdot0$ là nhánh ở lại Nóng nhân giá trị cũ 0;
  - các nhãn trên hình đủ để đoán hai chữ $\tfrac12$ trong ngoặc là xác suất mỗi nhánh. Kể lại được.
- **Các con số của bảng L04-3-03** ($\tfrac{23}8$, $\tfrac{67}{32}$) **và của dòng thay số L04-3-04** ($G_{\pi_1}U=(3;\tfrac74)$). Muốn tính lại cần công thức của Mát, $2+\tfrac12(\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N))$. Công thức này chỉ xuất hiện ở L04-3-06, tức là sau đó. Không rút ra được từ trang chiếu (L04-3-03, L04-3-04), trừ khi nhớ mạch 2.
- **Dòng $x\leftarrow\dots$ của listing:** đây là công thức của toán tử $T_\pi$, đọc bảng hiện thời. Kể lại được.
- **Dòng $\Delta\leftarrow\max\{\Delta,|x-V(s)|\}$:** mức đổi lớn nhất trong lượt. Tính lại được $\Delta=2$ và $\tfrac78$ từ hai cột "đọc" và "mới". Kể lại được.
- **Mệnh đề (a):** chạy một lượt tại chỗ từ hai bảng thì độ lệch sau không vượt $\gamma$ lần độ lệch trước. Dòng thay số $1\le\tfrac12\cdot4$ cho thấy điều đó. Kể lại được.
- **Mệnh đề (b), phần $G_\pi v_\pi=v_\pi$:** $v_\pi$ không đổi qua một lượt. Kể lại được.
- **Mệnh đề (b), chặn sai số $\lVert V-v_\pi\rVert_\infty\le\lVert G_\pi V-V\rVert_\infty/(1-\gamma)$:** mẫu số thì kể được. Tử số đo gì trong listing, và chặn áp cho bảng nào, thì không rút ra được từ trang chiếu (L04-3-04). Chặn này cũng không có dòng thay số.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Đã làm? | Mức độ |
|---|---|---|---|
| Câu nối "Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai." | 3-02 | Có | Đúng nguyên văn. |
| Sửa Đầu ra (bảng cuối lượt, $\Delta$ của lượt, …) | 3-02 | Có | Tốt. |
| Thêm tham số `thứ tự` vào hai chữ ký; ghi "mỗi trạng thái đúng một lần" | 3-02 | Có | Tốt. Cụm "đúng một lần" nằm ở chú thích trong `pre`, không tốn âm tiết. |
| Chú thích "▷ đo thay đổi trong lượt" | 3-02 | Có | Tốt. |
| Ý tưởng chứng minh nêu cơ chế | 3-04 | Có, nhưng mất ý | Câu mới bỏ "$\gamma d$, $d$ là độ lệch ban đầu" thành "$\gamma$ lần độ lệch cũ", nên đọc thành độ lệch của chính ô đó, và dòng thay số cho thấy cách đọc này sai (xem ưu tiên 1). |
| Dòng thay số $U=(4;0)$, $V=0$ | 3-04 | Có | Số đúng. Hiện chỉ có kết quả cuối, chưa có bước giữa. |
| Nhãn "tử số là $\Delta$" ở (b) | 3-04 | Không | Đây là chỗ hở chính của tiêu chí "Từ lý thuyết đến thuật toán". |
| Kết luận nối ngưỡng với listing | 3-04 | Một phần | Có câu "ngưỡng cũ vẫn cho sai số không quá $\varepsilon$". Câu không nhắc $\Delta$, $\eta$, cũng không nói chặn áp cho bảng nào. |
| Giả thiết "mọi thứ tự qua mỗi trạng thái một lần" | 3-04 | Có | Tốt. Câu này mang luôn ý "thứ tự không đổi giới hạn". |
| Chuyển "7 thay cho 9" sang 3-05, chuyển $G_\pi$ sang 3-03 | 3-04 | Có | Mỗi trang giờ chỉ còn một phần tử mới. |
| "Nhắc lại:" thêm hành động của $\pi_1$ | 3-03 | Một phần | Hành động nằm trong cột "phép gán". Xác suất và thưởng của Mát vẫn không có trên trang. |
| Cột "sai số (đồng bộ)" | 3-03 | Không, thay bằng cách khác | Cột vector sai số cho thấy rõ từng ô tiến dần. Nhưng con số đồng bộ $\tfrac34$ biến mất khỏi mặt trang, nên kết quả "$\tfrac58$ thay cho $\tfrac34$" ở mục Câu chuyện không còn ở trang nào. Đây là bước lùi. |
| Dòng $G_\pi$ kèm "không phải lượt đồng bộ" | 3-03 | Một phần | Có định nghĩa, bỏ mất vế "không phải lượt đồng bộ". Lý do cần mệnh đề mới vì thế cũng mất. |
| Hình 3-01: hai khung, mũi tên đọc cũ và đọc mới, nhãn số hạng, trục số tới đích | 3-01 | Có | Rất tốt. Hình tự kể được ý đồ của mạch. |
| Câu nối 3-01 nêu cái giá | 3-01 | Có | "2 bảng" chuyển lên tiêu đề khung trên hình, nên câu nối vẫn ngắn. |
| Hình 3-05: mũi tên chuyển, mũi tên đọc, dữ liệu | 3-05 | Có | Tốt. Lý do của thứ tự quét đã đọc được từ hình. |
| Câu nối 3-05 "để sai số dưới 0,01" | 3-05 | Không | Con số 7 và 9 chưa có nghĩa. |
| Câu nối 3-04 giải thích vì sao phải chứng minh lại | 3-04 | Không | Chỗ chuyển 3-03→3-04 vẫn thiếu lý do. |
| Chi phí mỗi lượt | 3-01 đến 3-05 | Một phần | Bộ nhớ có ("1 bảng"). Chi phí phép tính không có. |
| Từ khóa trang tiêu đề | 3-00 | Có | Tốt. |
| Lời đề 3-07 | 3-07 | Có | Tốt. |
| D1, D2: ý tưởng đặt sau tính chất ở mạch 2, mạch 4 | bảng 1.5 | Có | `L04-2-05` sau `L04-2-01`–`2-04`; `L04-4-06` sau `L04-4-04`, `4-05`. |
| D3: ứng dụng có nguồn cho bài toán 2 | `L04-4-03` | Không | Bảng 1.5 vẫn ghi "CartPole rời rạc hóa, notebook". |
| Cách viết bài toán 2 ở L04-1-05 | mục 1.4 | Không thấy sửa | Mục 1.4 vẫn ghi "tìm $\pi_*$ với $v_{\pi_*}=v_*$". |

---

## Kiểm trình tự NT-RL-14

### Trong mạch 3 (vòng rút gọn của cải tiến, bài toán 1)

| Bước | Trang | Nhận xét |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | 3-01 | Đạt: "đọc 0 dù Mát đã có 2", và trục số 1 so với $\tfrac52$. |
| Ý tưởng kèm một cập nhật tính tay | 3-01 | Đạt: phép tính $\tfrac32$ nằm trên hình, có nhãn số hạng. |
| Chỗ thay đổi (dòng đổi được tô) | 3-02 | Có, nhưng tô lệch. Dòng $x\leftarrow\dots$ (dòng 4 cột phải, "đọc $V$ hiện thời") không được tô, dù mục 1.7 của phần chung ghi công thức trung tâm của mạch 3 là "dòng đổi của listing tô màu". Dòng "trả $(V,\Delta)$" (trước là "trả $W$") cũng không được tô. |
| Một bước chạy tay | 3-03 | Đạt, mỗi lượt bấm một phép gán. |
| Kết quả, đánh giá | 3-04, 3-05 | Có điểm bất động và điều kiện hội tụ. Thiếu chi phí phép tính, và thiếu con số so với lượt đồng bộ trên ví dụ chung. |
| Câu hỏi | 3-06 | Đạt. |
| Bài tập (không lời giải trên trang) | 3-07 | Đạt. |

### Toàn bài (theo `storyboard-chung.md`)

- **Mở đầu:** đủ giới hạn của Bài 03 (giải hệ $\tfrac23n^3$; chỉ chứng nhận được một ứng viên), hai bài toán, ví dụ xe đua và ba ứng dụng có nguồn (L04-1-07). Đạt.
- **Hai thuật toán chính đi vòng đủ:** mạch 2 có tính chất → ý tưởng → listing → chạy tay → cài đặt → hội tụ; mạch 4 cũng vậy. D1 và D2 đã sửa. Đạt.
- **Bốn cải tiến đi vòng rút gọn:** tại chỗ ở mạch 3; lặp giá trị, lặp chính sách tổng quát, bất đồng bộ ở mạch 5. Bài tổng hợp có lời giải nằm cuối mạch 5, là mạch nội dung cuối. Đạt.
- **Ranh giới với Bài 02–03:** mạch 3 không định nghĩa lại khái niệm nào và không dùng $v_*$. Giả thiết của mệnh đề khớp ghi chú; mặt trang bỏ "chính sách trên trạng thái", chỗ này không ảnh hưởng.
- **Còn lệch ở cấp bài** (điểm trừ "Mạch dẫn dắt" của mạch 4 và mạch 1, không tính vào điểm mạch 3):
  - **D3, L04-4-03:** CartPole của notebook không phải ứng dụng thực tế có nguồn. Nên dùng Golabi 1982 hoặc Rust 1987 (đã có ở L04-1-07) làm ứng dụng của bài toán chọn chính sách; CartPole chỉ giữ một dòng.
  - **L04-1-05:** cần kiểm mặt trang. Nếu bài toán 2 viết "tìm $\pi_*$ với $v_{\pi_*}=v_*$" như mục 1.4, câu đó ngầm giả thiết đã có một chính sách đạt cực đại ở mọi trạng thái cùng lúc. Nên viết "tìm chính sách có giá trị lớn nhất ở mọi trạng thái", và để mạch 4 chứng minh sự tồn tại.

---

## Góp ý theo trang

### Ưu tiên 1: các chỗ sinh viên không kể lại được hoặc dễ hiểu sai

**L04-3-04: ý tưởng chứng minh có thể đọc sai; tử số chưa nối với $\Delta$; thiếu lý do cần mệnh đề mới** (Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán, Mạch dẫn dắt)
- **Sửa câu ý tưởng chứng minh.** Đổi thành: "**Ý tưởng chứng minh.** Ô vừa gán lệch không quá $\tB\gamma$ lần độ lệch lớn nhất ban đầu; ô khác giữ nguyên." Câu này dài hơn câu cũ 3 âm tiết và bỏ được cách đọc sai.
- **Thay công thức hiển thị thứ hai bằng một khối hai dòng.** Khối này vẫn là một công thức hiển thị, hiện dần từng dòng:
  $$\begin{aligned}&T_{\pi_1}U=(3;2)\ \ne\ G_{\pi_1}U=(3;\tfrac74),\qquad G_{\pi_1}V=(2;\tfrac32)\\ &U-V=(4;0)\xrightarrow{\ \mathrm M\ }(1;0)\xrightarrow{\ \mathrm N\ }(1;\tfrac14)=G_{\pi_1}U-G_{\pi_1}V,\qquad 1\le\tB{\tfrac12}\cdot4\end{aligned}$$
  - Dòng 1 trả lời "vì sao phải chứng minh lại": $G_{\pi_1}U$ khác $T_{\pi_1}U=(3;2)$ mà sinh viên đã thấy ở mạch 2.
  - Dòng 2 là câu ý tưởng chứng minh chạy trên số. Sau phép gán ở Mát, độ lệch còn $(1;0)$. Sau phép gán ở Nóng, ô Nóng từ 0 lên $\tfrac14$, vẫn dưới $\tfrac12\cdot4$.
  - $G_{\pi_1}V=(2;\tfrac32)$ đúng là lượt 1 của bảng L04-3-03, nên hai trang nối với nhau.
- **Gắn nhãn tử số của (b)** ngay trong công thức hiển thị (không tốn âm tiết): $\underbrace{\lVert G_\pi\tD V-\tD V\rVert_\infty}_{=\,\Delta}$.
- **Sửa dòng Kết luận:** "**Kết luận:** $\Delta\le\eta$ vẫn cho sai số không quá $\varepsilon$." (bớt 1 âm tiết). Sinh viên nhìn thấy ngay dòng kiểm dừng của listing.
- **Ước lượng số đếm:** khoảng 47 âm tiết (trần 50). Ký hiệu nội dòng $\gamma,\Delta,\eta,\varepsilon$, tức 4. Hai công thức hiển thị.

**L04-3-03: thiếu công thức của Mát, thiếu số đồng bộ để so** (Liên kết ví dụ–toán, Ý đồ của mạch)
- **Thêm một công thức hiển thị** ngay trên bảng (trang này chưa có công thức hiển thị nào):
  $$\tD V(\mathrm M)\leftarrow\tA2+\tB{\tfrac12}\bigl(\tfrac12\tD V(\mathrm M)+\tfrac12\tD V(\mathrm N)\bigr),\qquad \tD V(\mathrm N)\leftarrow\tA1+\tB{\tfrac12}\bigl(\tfrac12\tD V(\mathrm M)+\tfrac12\tD V(\mathrm N)\bigr)$$
  Mỗi hàng của bảng thành một lần thay số vào công thức này. $\gamma$ nằm trong công thức, nên dòng Nhắc lại rút còn "**Nhắc lại:** bảng đầu 0, đích $\tD{v_{\pi_1}}=(\tfrac72;\tfrac52)$." Trang giữ được 4 ký hiệu nội dòng ($v_{\pi_1}$, $V$, $\Delta$, $G_\pi$).
- **Thêm cột "lớn nhất: tại chỗ | đồng bộ"**, chỉ điền ở hàng cuối mỗi lượt: $\tfrac32\,|\,\tfrac32$ và $\tfrac58\,|\,\tfrac34$, tô ô $\tfrac58$. Số trong ô bảng không tính âm tiết. Kết quả của cải tiến trên ví dụ chung trở lại mặt trang.
- **Dòng $G_\pi$**, nếu còn chỗ: "Một lượt theo thứ tự đã chọn: ánh xạ $G_\pi$ từ bảng đầu tới bảng cuối." Ước lượng khoảng 39 âm tiết. Nếu vượt trần 40, bỏ cụm "theo thứ tự đã chọn", vì giả thiết ở 3-04 đã mang ý đó.

**L04-3-05: con số 7 và 9 chưa có nghĩa; hình chưa ghi giá trị ô** (Liên kết ví dụ–toán, Trực quan hóa)
- **Đưa ý "thứ tự đổi tốc độ" lên tiêu đề** (tiêu đề không tính âm tiết): "Thứ tự quét đổi tốc độ: dãy năm ô".
- **Câu nối mới:** "Xe đua, sai số dưới $0{,}01$: 7 lượt thay cho 9." Câu này dài bằng câu cũ (khoảng 12 âm tiết), nên trang vẫn ở khoảng 29 âm tiết (trần 30).
- **Ghi rõ trong mô tả hình:**
  - hàng quét ngược: $(4{,}58;\,6{,}2;\,8;\,10)$, cả bốn ô tô nền "đúng";
  - bốn hàng quét xuôi: $(-1;-1;-1;10)$, $(-1{,}9;-1{,}9;8;10)$, $(-2{,}71;6{,}2;8;10)$, $(4{,}58;6{,}2;8;10)$;
  - vùng ô đúng được tô, lùi thêm một ô mỗi hàng từ $\mathrm c_4$ về $\mathrm c_1$.

  Khi đó hình tự giải thích vì sao quét xuôi cần đúng 4 lượt.

**L04-3-02: tô đúng dòng đổi** (Từ lý thuyết đến thuật toán)
- **Tô dòng 4 cột phải** ($x\leftarrow\dots$ ▷ đọc $V$ hiện thời) và **dòng 7** ("trả $(V,\Delta)$"). Dòng 4 mang ý chính của cải tiến, và mục 1.7 coi nó là công thức trung tâm của mạch.
- **Thêm một dòng chú thích** cuối cột phải: "▷ chi phí như QUÉT-ĐỒNG-BỘ; một bảng". Chữ trong `pre` không tính; cột lên 8 dòng (≤ 14). Bước đánh giá có đủ chi phí mà không tốn âm tiết.

### Ưu tiên 2: tinh chỉnh

- **L04-3-01** (Trực quan hóa): thêm mũi tên nhãn "thứ tự quét" từ ô Mát sang ô Nóng phía trên hàng của khung phải. Hình khi đó tự mang thuật ngữ thứ hai của trang; nhãn 3 âm tiết, không tính.
- **L04-3-06** (Hiểu trực quan thuật toán): sau "Lời giải: B." thêm dòng hiện dần "**Lưu ý:** A đọc Nóng cũ; C bỏ xác suất $\tfrac12$ sang Nóng." Trang lên khoảng 34 âm tiết (trần 40). Hai hiểu nhầm của bảng 1.9 hiện trên trang.
- **L04-3-07:** giữ nguyên. Khi có cột "đồng bộ" ở 3-03 và câu nối mới ở 3-05, ý (b) và (c) có chỗ bám.

---

## Câu hỏi cho tác giả

1. **L04-3-01 có hai thuật ngữ mới**, "cập nhật tại chỗ" và "thứ tự quét", viết trong một định nghĩa. Câu hỏi lần trước chưa có quyết định chốt. Đề nghị chốt rằng "cập nhật tại chỗ theo một thứ tự quét" là một phần tử mới, như cách đã chốt cho cặp khái niệm đối lập. Điểm này không tính vào điểm.
2. **Hình quá trình cho chứng minh ở L04-3-04.** Hình ba cột độ lệch $(4;0)\to(1;0)\to(1;\tfrac14)$, có vạch "$d=4$" và "$\gamma d=2$", sẽ đưa trang lên mốc 9 về trực quan hóa. Nhưng có hình thì trần của trang hạ xuống 40, không chứa nổi mệnh đề, ý tưởng chứng minh và kết luận; muốn có hình phải thêm một trang, mà mạch 3 không có trang nào gộp được. Đề xuất ở ưu tiên 1 thay hình bằng dòng mũi tên trong công thức hiển thị. Tác giả có muốn lấy một trang từ mạch khác cho hình này không? Điểm Trực quan hóa dưới đây không trừ vì thiếu hình này.

---

## Bảng điểm (mạch 3)

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: hình 3-01 cho thấy vì sao cần (1 so với $\tfrac32$ trên trục tới $\tfrac52$, "2 bảng" so với "1 bảng"), nhưng mức lợi trên ví dụ chung ($\tfrac58$ so với $\tfrac34$; 7 lượt so với 9 để đạt gì) chưa kể lại được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | 8: các bước bằng lời khớp listing và bảng chạy tay, lý do của thứ tự quét đọc được từ hình, nhưng câu ý tưởng chứng minh ở 3-04 dễ đọc sai và lý do ngưỡng cũ vẫn đúng chưa có trên trang. |
| Mạch dẫn dắt | 8,5 | 8: trình tự vòng rút gọn đúng, và các câu nối 3-01, 3-02 đã đủ lý do; chỗ chuyển 3-03→3-04 vẫn chưa nói vì sao $G_\pi$ cần một mệnh đề mới. |
| Trực quan hóa | 8,5 | 8: hình 3-01 và 3-05 mang ý chính và có mũi tên đọc, nhưng mô tả hình 3-05 chưa ghi giá trị ô, và quá trình của chứng minh ở 3-04 còn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | 8: phép tính $\tfrac32$ có nhãn từng số hạng và (a) có dòng thay số, nhưng tử số của (b) chưa có nghĩa trên trang, và công thức của Mát cần cho bảng 3-03 chưa xuất hiện. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: mệnh đề có ý tưởng chứng minh và dòng thay số cho (a); chặn (b), cái nối với ngưỡng dừng, chưa có trực giác hay dòng số trên ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: ghi đè ngay nối với ý tưởng, kiểm dừng nối với dòng Kết luận; nhưng $\Delta$ của listing chưa được nối với tử số của (b), và dòng đổi chính ($x\leftarrow\dots$) chưa được tô. |
