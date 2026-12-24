# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-07, L04-3-01, L04-3-02, L04-3-03, L04-3-06, L04-3-04, L04-3-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét storyboard mạch 3, Bài 04: Cập nhật tại chỗ và thứ tự quét (vòng sau chỉnh sửa)

Tôi đã tính lại mọi con số trên mặt trang và đối chiếu với ghi chú (Ví dụ 04.3, 04.6, 04.7, Mệnh đề 04.11, Bài tập 04.3). Không có số nào sai:
- **L04-3-03.** Tại chỗ: $2,\tfrac32,\tfrac{23}8,\tfrac{67}{32}$. Sai số theo từng ô: $(\tfrac32;\tfrac52)$, $(\tfrac32;1)$, $(\tfrac58;1)$, $(\tfrac58;\tfrac{13}{32})$. Đồng bộ: $(\tfrac32;\tfrac32)$, $(\tfrac34;\tfrac34)$. $\Delta$ bằng $2$ rồi $\tfrac78$.
- **L04-3-04.** $T_{\pi_1}U=(3;2)$, $G_{\pi_1}U=(3;\tfrac74)$, $G_{\pi_1}V=(2;\tfrac32)$. Độ lệch đi $(4;0)\to(1;0)\to(1;\tfrac14)$, và $1\le\tfrac12\cdot4$.
- **L04-3-05.** Các giá trị ô của năm hàng khớp Ví dụ 04.7.
- **L04-3-06.** Đáp án $\tfrac94$ đúng.

Bản này làm gần hết các đề xuất ưu tiên 1 của lần trước, và làm đúng chỗ. Còn bốn chỗ:
1. Ở L04-3-04, trang chưa nói chặn (b) áp cho bảng nào, và (b) chưa có dòng thay số.
2. Ở L04-3-05, câu "7 lượt thay cho 9" nằm trên trang về thứ tự quét nên dễ đọc sai. Trang cũng chưa nói vì sao phải đổi sang dãy năm ô.
3. Ở L04-3-02, sáu trên tám dòng được tô, nên chỗ thay đổi chính không còn nổi bật.
4. Lý do cần một mệnh đề mới chỉ xuất hiện sau mệnh đề.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Lượt đồng bộ giữ hai bảng. Vì thế, khi tính Nóng, phép tính vẫn đọc giá trị cũ 0 của Mát dù Mát vừa được 2, và Nóng chỉ lên 1. Trên trục số, đích của Nóng là $\tfrac52$. Nếu đọc ngay giá trị mới thì Nóng được $\tfrac32$, gần đích hơn, và chỉ cần một bảng.

Mạch đi theo thứ tự sau:
- ý tưởng;
- thủ tục ĐÁNH-GIÁ-TẠI-CHỖ;
- hai lượt chạy tay trên xe đua: sau lượt 2, mọi ô của bảng tại chỗ có sai số nhỏ hơn bảng đồng bộ, $(\tfrac58;\tfrac{13}{32})$ so với $(\tfrac34;\tfrac34)$;
- một mệnh đề: một lượt tại chỗ vẫn co với hệ số $\gamma$ và vẫn có điểm bất động $v_\pi$, nên ngưỡng dừng cũ còn dùng được;
- thứ tự quét đổi tốc độ, minh họa trên dãy năm ô.

Tôi kể lại được mục đích và lý do của mạch. Còn một chỗ tôi dễ đọc sai: câu "Xe đua, sai số dưới $0{,}01$: 7 lượt thay cho 9" nằm trên trang "Thứ tự quét đổi tốc độ". Tôi tưởng 7 và 9 là số lượt của hai thứ tự quét, trong khi thật ra đó là tại chỗ so với đồng bộ. Ý đúng không rút ra được từ trang chiếu (L04-3-05).

### 2. Thuật toán và kết quả

**ĐÁNH-GIÁ-TẠI-CHỖ**
- *Ý tưởng:* chỉ giữ một bảng. Tính xong trạng thái nào thì ghi đè ngay, để trạng thái tính sau đọc được giá trị mới.
- *Cách chạy:*
  - Bắt đầu với bảng toàn 0.
  - Mỗi lượt đi qua các trạng thái theo một thứ tự cho trước, mỗi trạng thái đúng một lần.
  - Ở mỗi trạng thái, lấy kỳ vọng của "thưởng cộng $\gamma$ nhân giá trị trạng thái kế" theo chính sách, đọc trên bảng hiện thời. Bảng này có ô vừa ghi và có ô chưa ghi.
  - Ghi lại mức đổi lớn nhất trong lượt, rồi ghi đè giá trị mới.
  - Hết lượt: nếu mức đổi lớn nhất không vượt ngưỡng thì trả bảng với nhãn "đạt ngưỡng"; nếu hết ngân sách thì trả bảng với nhãn "hết ngân sách".
- *Vì sao cần chứng minh lại:* dòng đầu của phần thay số ở L04-3-04 cho thấy $G_{\pi_1}U\ne T_{\pi_1}U$. Như vậy một lượt tại chỗ không phải lượt đồng bộ, và tính co ở mạch 2 không dùng thẳng được. Tôi kể lại được ý này. Nhưng tôi chỉ hiểu ra sau khi đã đọc mệnh đề: ở L04-3-03, câu định nghĩa $G_\pi$ chưa nói $G_\pi$ khác lượt đồng bộ.
- *Vì sao nó giải được bài toán:* theo (a), một lượt tại chỗ co với hệ số $\gamma$. Theo (b), $v_\pi$ không đổi qua một lượt. Vậy bảng tiến về $v_\pi$. Kể lại được.
- *Ý tưởng chứng minh (a):* "ô vừa gán lệch không quá $\gamma\lVert U-V\rVert_\infty$; ô khác giữ nguyên". Dòng $(4;0)\to(1;0)\to(1;\tfrac14)$ cho thấy cả hai ý. Câu này không còn đọc sai được như bản trước. Kể lại được.
- *Vì sao "$\Delta\le\eta$ vẫn cho sai số không quá $\varepsilon$":* tôi biết tử số của (b) là $\Delta$ của listing, nhờ nhãn mới. Nhưng tử số $\lVert G_\pi V-V\rVert_\infty$ là chặn cho bảng **đầu** lượt, còn listing trả bảng **cuối** lượt. Vì sao bảng cuối lượt cũng đạt sai số không quá $\varepsilon$ (theo (a) với $U=v_\pi$ thì sai số còn nhỏ hơn) không rút ra được từ trang chiếu (L04-3-04).
- *Vì sao $v_\pi$ không đổi qua một lượt:* ý "trên bảng $v_\pi$, mỗi phép gán ghi lại đúng giá trị cũ" không rút ra được từ trang chiếu (L04-3-04). Tôi phải tin vào mệnh đề.
- *Khác ĐÁNH-GIÁ-LẶP ở đâu:* một bảng thay cho hai; đo $\Delta$ ngay trong lúc quét; đọc bảng hiện thời. Kể lại được. Tuy vậy, listing tô sáu trên tám dòng của hàm quét, nên khi nhìn listing tôi không chỉ ra được dòng nào mang ý chính.

**Thứ tự quét (dãy năm ô)**
- *Ý tưởng:* trạng thái chuyển sang phải. Quét từ phải sang trái thì mỗi ô đọc ô vừa ghi. Quét từ trái sang phải thì mỗi ô đọc ô chưa ghi, nên giống hệt lượt đồng bộ.
- *Kết quả:* quét ngược đúng sau 1 lượt. Quét xuôi cần 4 lượt, vì vùng ô đúng lùi một ô mỗi lượt. Kể lại được từ hình.
- *Chỗ chưa đủ:* vì sao phải bỏ xe đua để sang dãy năm ô thì không rút ra được từ trang chiếu (L04-3-05). Lý do là trên xe đua hai thứ tự gần như nhau.

### 3. Các công thức chính

- **Phép tính trên hình L04-3-01**, $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$:
  - 1 là thưởng, $\tfrac12$ ngoài ngoặc là $\gamma$;
  - $\tfrac12\cdot2$ là nhánh sang Mát nhân giá trị mới;
  - $\tfrac12\cdot0$ là nhánh ở lại Nóng nhân giá trị cũ của chính Nóng.

  Kể lại được. Riêng chữ 0 cuối, tôi phải tự suy ra rằng đó là giá trị *cũ* của Nóng, vì nhãn chỉ ghi "ở Nóng".
- **Hai phép gán hiển thị ở L04-3-03:** mỗi hàng của bảng là một lần thay số vào đây. Tính lại được $\tfrac{23}8$ và $\tfrac{67}{32}$. Kể lại được, và đây là chỗ hở lần trước nay đã sửa.
- **Dòng $x\leftarrow\dots$ của listing:** công thức của $T_\pi$, đọc trên bảng hiện thời. Kể lại được.
- **Dòng $\Delta\leftarrow\max\{\Delta,|x-V(s)|\}$:** mức đổi lớn nhất trong lượt, so với giá trị trước khi ghi đè. Tính lại được $\Delta=2$ và $\tfrac78$. Kể lại được.
- **Mệnh đề (a):** khoảng cách giữa hai bảng sau một lượt không quá $\gamma$ lần khoảng cách trước lượt. Dòng thay số $1\le\tfrac12\cdot4$ minh họa ý này. Kể lại được.
- **Mệnh đề (b):**
  - Phần $G_\pi v_\pi=v_\pi$: kể lại được nghĩa, không kể được lý do (xem ý 2).
  - Chặn $\lVert V-v_\pi\rVert_\infty\le\Delta/(1-\gamma)$: tử số là $\Delta$, mẫu số nhỏ khi $\gamma$ gần 1. Nhưng trang không nói $V$ ở đây là bảng đầu lượt, và chặn không có dòng thay số. Phần này không rút ra được từ trang chiếu (L04-3-04).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Đã làm? | Mức độ |
|---|---|---|---|
| Sửa câu ý tưởng chứng minh | 3-04 | Có, theo cách khác | Tốt hơn đề xuất. Ghi thẳng $\gamma\lVert U-V\rVert_\infty$ nên không còn cách đọc "độ lệch của chính ô đó". |
| Khối `aligned` hai dòng ($T\ne G$; chuỗi độ lệch) | 3-04 | Có | Đúng nguyên văn, hiện dần từng dòng. Dòng 1 nối được với lượt 1 của 3-03. |
| Nhãn "$=\Delta$" dưới tử số (b) | 3-04 | Có | Tốt. Chỗ hở chính lần trước đã đóng. |
| Dòng Kết luận "$\Delta\le\eta$ vẫn cho sai số không quá $\varepsilon$" | 3-04 | Có | Đúng nguyên văn. Câu này vẫn chưa nói chặn áp cho bảng nào. Lỗi nằm ở chính đề xuất lần trước, nay cần sửa tiếp. |
| Công thức hai phép gán trên bảng chạy tay | 3-03 | Có | Tốt. Đóng chỗ hở "công thức Mát chỉ có ở 3-06". |
| Rút gọn "Nhắc lại:" | 3-03 | Có | Tốt. |
| Cột so sánh với đồng bộ | 3-03 | Có, theo cách khác | Cột "đồng bộ" ghi vector sai số ở hàng cuối mỗi lượt, kèm ô sai số vừa giảm được tô. So từng ô còn rõ hơn so giá trị lớn nhất. Tốt. |
| Dòng $G_\pi$ | 3-03 | Có (bản rút gọn) | Bỏ "theo thứ tự đã chọn", đúng như phương án dự phòng. Vẫn thiếu vế "khác lượt đồng bộ" (xem ưu tiên 1). |
| Tiêu đề, câu nối 3-05 | 3-05 | Có | Con số đã có nghĩa ("sai số dưới $0{,}01$"). Nhưng trên trang về thứ tự quét, câu này đọc như so hai thứ tự (xem ưu tiên 1). |
| Giá trị ô và vùng tô trong hình 3-05 | 3-05 | Có | Tốt. Hình tự giải thích được vì sao cần 4 lượt. |
| Tô dòng 4 và dòng 7 của hàm quét | 3-02 | Có, quá tay | Tô cả dòng 1, 3–7, tức sáu trên tám dòng. Dòng 2 ($\Delta\leftarrow0$) cũng mới nhưng lại không tô. Tín hiệu "chỗ đổi" bị loãng. |
| Chú thích chi phí trong `pre` | 3-02 | Có | Tốt. Bước đánh giá có chi phí mà không tốn âm tiết. |
| Mũi tên "thứ tự quét" trên hình 3-01 | 3-01 | Có | Tốt. |
| "Lưu ý:" giải thích phương án A, C | 3-06 | Không | Còn là tinh chỉnh. |
| D3: ứng dụng có nguồn cho bài toán 2 | `L04-4-03` | Không | Bảng 1.5 vẫn ghi "CartPole rời rạc hóa, notebook". |
| Cách viết bài toán 2 | mục 1.4 | Không | Vẫn ghi "tìm $\pi_*$ với $v_{\pi_*}=v_*$". |

---

## Kiểm trình tự NT-RL-14

### Trong mạch 3 (vòng rút gọn của cải tiến, bài toán 1)

| Bước | Trang | Nhận xét |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | 3-01 | Đạt: "Nóng vẫn đọc 0 dù Mát đã có 2", trục số 1 so với $\tfrac32$ trên đường tới $\tfrac52$, "2 bảng" so với "1 bảng". |
| Ý tưởng kèm một cập nhật tính tay | 3-01 | Đạt: phép tính ra $\tfrac32$ có nhãn từng số hạng. |
| Chỗ thay đổi | 3-02 | Đạt về nội dung, nhưng tô quá nhiều dòng (ưu tiên 1). |
| Một bước chạy tay | 3-03 | Đạt: mỗi lượt bấm một phép gán, có so sánh với đồng bộ. |
| Kết quả, đánh giá | 3-04, 3-05 | Có điểm bất động, điều kiện hội tụ, chi phí (chú thích listing) và kết quả trên ví dụ chung. Còn hở chỗ chặn áp cho bảng nào. |
| Câu hỏi; bài tập | 3-06; 3-07 | Đạt. |

Điểm trừ "Mạch dẫn dắt" trong mạch 3:
- **3-03 → 3-04:** lý do cần mệnh đề mới ($G_\pi\ne T_\pi$) chỉ hiện sau mệnh đề.
- **3-04 → 3-05:** trang đổi sang ví dụ phụ mà không nói xe đua thiếu gì.

### Toàn bài (theo `storyboard-chung.md`)

- **Mở đầu:** nêu đủ giới hạn của Bài 03 (giải hệ tốn $\tfrac23n^3$; chỉ chứng nhận một ứng viên; phép thế dùng được cả khi có $\max$). Có hai bài toán, ví dụ xe đua, ứng dụng có nguồn ở L04-1-07. Đạt.
- **Hai thuật toán chính đi vòng đủ:** mạch 2 và mạch 4 đều đủ tính chất → ý tưởng → listing → chạy tay → cài đặt → hội tụ và chi phí. Đạt.
- **Bốn cải tiến đi vòng rút gọn:** cập nhật tại chỗ ở mạch 3; lặp giá trị, lặp chính sách tổng quát và bất đồng bộ ở mạch 5. Mạch nào cũng có câu hỏi (bảng 1.9). Bài tổng hợp có lời giải nằm cuối mạch 5. Đạt.
- **Ranh giới với Bài 02–03:** mạch 3 không định nghĩa lại khái niệm nào và không dùng $v_*$. Giả thiết của mệnh đề khớp ghi chú.
- **Còn lệch ở cấp bài** (điểm trừ "Mạch dẫn dắt" của mạch 4 và mạch 1, không tính vào điểm mạch 3):
  - **`L04-4-03`:** CartPole trong notebook không phải ứng dụng thực tế có nguồn. Nên lấy Golabi 1982 (mặt đường) hoặc Rust 1987 (động cơ xe buýt), vốn đã có ở L04-1-07, làm ứng dụng của bài toán chọn chính sách. CartPole chỉ giữ một dòng.
  - **`L04-1-05`, mục 1.4:** câu "tìm $\pi_*$ với $v_{\pi_*}=v_*$" ngầm coi như $v_*$ đã tồn tại và có một chính sách đạt nó. Nên viết "tìm chính sách có giá trị lớn nhất ở mọi trạng thái", để mạch 4 chứng minh sự tồn tại như bảng mạch đã ghi.

---

## Góp ý theo trang

### Ưu tiên 1: các chỗ sinh viên không kể lại được hoặc dễ đọc sai

**L04-3-04: chặn (b) áp cho bảng nào; (b) chưa có dòng thay số** (Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán)
- **Sửa dòng Kết luận:** "**Kết luận:** $\Delta\le\eta$: bảng đầu lượt sai số không quá $\varepsilon$, bảng trả về còn gần hơn." (hiện dần)
  - Bước "trả bảng cuối lượt" của listing nhờ đó gắn được với (b) cho bảng đầu lượt và với (a) cho bảng cuối lượt.
  - Số đếm: khoảng 41 lên 48 âm tiết (trần 50). Ký hiệu nội dòng vẫn là 4: $\gamma<1$, $\gamma\lVert U-V\rVert_\infty$, $\Delta\le\eta$, $\varepsilon$.
- **Thêm dòng thứ ba vào khối `aligned`** (hiện dần; công thức hiển thị không tính âm tiết; vẫn là một công thức hiển thị):
  $$G_{\pi_1}\tD{v_{\pi_1}}=(\tfrac72;\tfrac52);\qquad V=0:\ \lVert V-\tD{v_{\pi_1}}\rVert_\infty=\tfrac72\ \le\ \frac{\Delta}{1-\tB\gamma}=\frac{2}{1/2}=4$$
  - Vế đầu là thay số cho $G_\pi v_\pi=v_\pi$: mỗi phép gán trên đích ghi lại đúng giá trị cũ.
  - Vế sau là thay số cho chặn (b). Số $\Delta=2$ lấy từ hàng cuối lượt 1 của bảng 3-03, nên hai trang nối với nhau.

**L04-3-03: chưa nói $G_\pi$ khác lượt đồng bộ** (Mạch dẫn dắt)
- Đổi dòng cuối thành: "Một lượt: ánh xạ $G_\pi$ từ bảng đầu tới bảng cuối, khác lượt đồng bộ."
- Trang lên khoảng 36 âm tiết (trần 40), ký hiệu nội dòng giữ 4.
- Sinh viên rời trang với câu hỏi "$G_\pi$ còn co không?", và L04-3-04 trả lời đúng câu đó. Dòng $T_{\pi_1}U\ne G_{\pi_1}U$ ở 3-04 khi đó là bằng chứng bằng số, không phải lần đầu nêu lý do.

**L04-3-05: "7 thay cho 9" dễ đọc thành so hai thứ tự; chưa có lý do đổi ví dụ** (Mạch dẫn dắt, Liên kết ví dụ–toán)
- **Câu nối mới:** "Xe đua, dưới $0{,}01$: hai thứ tự cùng 7 lượt, đồng bộ 9." (khoảng 13 âm tiết)
  - Câu này nói rõ 7 và 9 so cái gì.
  - Nó cũng cho lý do sang dãy năm ô: trên xe đua thứ tự gần như không đổi tốc độ.
- **Rút dòng cuối:** "Quét ngược hướng chuyển: 1 lượt; quét xuôi: 4 lượt, như đồng bộ." Vùng tô "đúng" trên hình đã mang ý "tới giá trị đúng". Trang còn khoảng 26 âm tiết (trần 30).
- **Thêm chú giải trên hình:** một ô mẫu nền lục kèm nhãn "đã đúng" (2 âm tiết, không tính). Hình khi đó đọc được mà không cần chữ ở chỗ khác.

**L04-3-02: tô quá nhiều dòng** (Từ lý thuyết đến thuật toán, Trực quan hóa)
- Ở cột phải, chỉ tô dòng 3 ("mỗi $s$ đúng một lần", theo thứ tự), dòng 4 ("đọc $V$ hiện thời") và dòng 6 ("ghi đè ngay"). Ba dòng này đúng là ý tưởng ở hình 3-01, và mỗi dòng gắn với một giả thiết hay một tính chất: thứ tự qua mỗi trạng thái một lần; đọc mới; một bảng.
- Các dòng $\Delta$ không cần tô. Câu nối "Đo $\Delta$ trong lúc quét" và chú thích "▷ đo thay đổi trong lượt" đã mang ý này. Cách này cũng gỡ chỗ không nhất quán: dòng 2 ($\Delta\leftarrow0$) mới mà không tô.
- Ở cột trái, thêm một dòng chú thích: "▷ bỏ: đo phần dư ngoài lượt; V ← W". Cột lên 8 dòng (trần 14), chữ trong `pre` không tính. Sinh viên thấy được chỗ đã bỏ so với ĐÁNH-GIÁ-LẶP.
- Sửa Đầu ra: đổi "$\Delta$ của lượt" thành "$\Delta$ của lượt cuối", cho khớp ghi chú.

### Ưu tiên 2: tinh chỉnh

- **L04-3-01** (Liên kết ví dụ–toán): đổi nhãn "ở Nóng" dưới số hạng $\tfrac12\cdot0$ thành "Nóng, giá trị cũ" (4 âm tiết, không tính). Hình khi đó cho thấy cả hai phía của cập nhật tại chỗ: đọc mới ở ô đứng trước, đọc cũ ở ô chưa ghi.
- **L04-3-01** (phần tử mới): trang giới thiệu hai thuật ngữ. Có thể sửa trong luật bằng cách chuyển "(sweep order)" sang dòng Đầu vào của 3-02 ("thêm thứ tự quét (sweep order) $s_{(1)},\dots,s_{(n)}$"). Mũi tên "thứ tự quét" trên hình 3-01 vẫn giữ. Cần sửa theo ở mục 1.8 của phần chung.
- **L04-3-04** (Cân bằng trực giác–chứng minh): nếu còn âm tiết, có thể thêm vào câu ý tưởng chứng minh lý do của vế đầu ("ô vừa gán là một ô của lượt đồng bộ trên bảng hiện thời"). Với dòng Kết luận mới thì trang không còn chỗ. Xem phương án tách trang ngay dưới.
- **Phương án tách L04-3-04** (Trực quan hóa): deck đang ở 70/72 trang, nên thêm một trang không trái trần.
  - Trang mới: "Ý tưởng chứng minh: lượt tại chỗ co" (có hình, trần 40). Hình gồm ba cột độ lệch giữa hai bảng hiện thời: $(4;0)$, $(1;0)$, $(1;\tfrac14)$. Mỗi cột có hai thanh Mát, Nóng; một vạch ngang "$\lVert U-V\rVert_\infty=4$" và một vạch "$\gamma\cdot4=2$". Thanh vừa gán được tô.
  - Trang 3-04 khi đó chỉ còn mệnh đề, thay số và kết luận, và có chỗ cho lý do của (b).
  - Thời lượng lấy trong mạch: câu hỏi 1,5 → 1 phút, bài tập 1 → 0,5 phút. Mạch giữ 13 phút, bài giữ 120 phút.
- **L04-3-06** (Hiểu trực quan thuật toán): sau "Lời giải: B." thêm dòng hiện dần: "**Lưu ý:** A đọc Nóng cũ; C quên xác suất một nửa sang Nóng." Viết "một nửa" bằng chữ để trang giữ 4 ký hiệu nội dòng. Trang lên khoảng 36 âm tiết (trần 40).
- **L04-3-07:** giữ nguyên.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Hai câu hỏi lần trước nay sửa được trong luật:
1. Hai thuật ngữ ở 3-01: chuyển "(sweep order)" sang 3-02, như ở ưu tiên 2.
2. Hình quá trình cho chứng minh: deck đang 70/72 trang, nên tách được 3-04 như phương án ở ưu tiên 2.

Tác giả chỉ cần chọn có tách trang hay không. Điểm Trực quan hóa dưới đây không trừ vì thiếu hình đó.

---

## Bảng điểm (mạch 3)

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | 9: hình 3-01 và cột "đồng bộ" ở 3-03 cho sinh viên kể lại được vì sao cần cập nhật tại chỗ và lợi bao nhiêu trên xe đua; câu "7 thay cho 9" ở 3-05 chỉ cần đổi lời cho khỏi đọc nhầm. |
| Hiểu trực quan thuật toán | 8,5 | 8: các bước bằng lời khớp listing và bảng chạy tay, lý do co đọc được từ dòng thay số, nhưng vì sao bảng trả về (cuối lượt) đạt sai số không quá $\varepsilon$ chưa rút ra được từ 3-04. |
| Mạch dẫn dắt | 8,5 | 8: trình tự vòng rút gọn đúng, nhưng lý do cần mệnh đề mới chỉ hiện sau mệnh đề (3-03→3-04) và việc đổi sang dãy năm ô chưa có lý do (3-04→3-05). |
| Trực quan hóa | 8,5 | 8: hình 3-01 và 3-05 mang ý chính và có giá trị ô, nhưng listing 3-02 tô sáu trên tám dòng nên chỗ đổi không nổi bật, và hình 3-05 thiếu chú giải nền "đã đúng". |
| Liên kết ví dụ–toán | 8,5 | 8: phép tính $\tfrac32$, hai phép gán ở 3-03 và (a) đều có thay số, tử số (b) đã có nghĩa, nhưng chặn (b) và $G_\pi v_\pi=v_\pi$ chưa có dòng thay số. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: (a) có ý tưởng chứng minh và chuỗi độ lệch trên số, còn (b) (điểm bất động và chặn) chưa có lý do hay trực giác trên ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: $\Delta$ đã nối với tử số (b), kiểm dừng nối với Kết luận, chi phí có ở chú thích, nhưng bước "trả bảng cuối lượt" chưa gắn với tính chất nào. |
