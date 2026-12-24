# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-12, L04-2-02, L04-2-03, L04-2-11, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Đánh giá chính sách lặp", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-2-12). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 2 "Đánh giá chính sách lặp", Bài 04 (bản sau chỉnh sửa)

## Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L04-2-00` đến `L04-2-12`.*

### 1. Ý đồ của mạch

Mạch tìm cách tính giá trị $v_\pi$ của một chính sách mà không phải giải hệ phương trình. Lý do nằm ở `L04-2-05` ("Không giải hệ") và `L04-2-10`: giải hệ tốn $\tfrac23n^3$, còn một lượt lặp chỉ tốn $O(n^2m)$. Mạch đi từ phương trình Bellman, đọc như "bảng vào, bảng ra" với $v_\pi$ là bảng đứng yên, sang hai tính chất. Tính chất thứ nhất: hai bảng đi qua toán tử thì gần nhau hơn theo hệ số $\gamma$. Tính chất thứ hai: phần dư, tức độ thay đổi đo được sau một lượt, chặn được sai số. Hai tính chất này dựng nên ĐÁNH-GIÁ-LẶP có ngưỡng dừng, kèm tốc độ hội tụ và chi phí.

Những chỗ **không rút ra được từ trang chiếu**:
- `L04-2-02`: trang không nói vì sao phải so hai bảng bất kỳ $U=(4;0)$ và $V=0$. Câu nối chỉ nhắc lại định nghĩa khoảng cách, không nêu mục đích là biết bảng ra có gần $v_\pi$ hơn bảng vào hay không. Sinh viên chỉ hiểu sau khi đọc tới `L04-2-05` và `L04-2-09`.
- `L04-2-02`: tính đơn điệu (a) được phát biểu và chứng minh, nhưng không được dùng ở đâu trong mạch.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP

- **Ý tưởng trong một câu.** Thế bảng đang có vào vế phải của phương trình Bellman để được bảng mới, rồi lặp lại cho tới khi bảng gần như đứng yên.
- **Các bước bằng lời** (`L04-2-05`–`L04-2-07`):
  1. Bắt đầu từ bảng toàn 0.
  2. Quét: ở mỗi trạng thái, lấy trung bình của "thưởng bước đầu cộng chiết khấu nhân giá trị trạng thái kế". Giá trị trạng thái kế đọc từ bảng cũ, và bảng cũ giữ nguyên trong cả lượt.
  3. Đo độ thay đổi lớn nhất giữa bảng mới và bảng cũ.
  4. Độ thay đổi không quá ngưỡng thì trả bảng cũ, nhãn "đạt ngưỡng". Đã hết ngân sách lượt thì trả bảng cũ, nhãn "hết ngân sách".
  5. Chưa dừng thì nhận bảng mới và lặp lại.
- **Vì sao giải được bài toán.**
  - Tính co (`L04-2-02`) cộng với việc $v_\pi$ đứng yên (`L04-2-01`) làm mỗi lượt kéo bảng lại gần $v_\pi$ theo hệ số $\gamma$ (`L04-2-09`; chú thích "lặp $T_\pi$: bảng co về $v_\pi$" ở `L04-2-06`).
  - Phần dư nhân $\tfrac1{1-\gamma}$ chặn được sai số, nên chọn ngưỡng $(1-\gamma)\varepsilon$ thì sai số không quá $\varepsilon$ (`L04-2-04`).
- **Khác giải hệ ở đâu.** Phương pháp này không giải hệ. Mỗi lượt rẻ hơn nhưng phải chạy nhiều lượt, và chỉ được nghiệm xấp xỉ có chặn (`L04-2-10`).

Những chỗ **không rút ra được từ trang chiếu**:
- `L04-2-05`: trang ý tưởng không nói vì sao lặp vế phải lại tiến tới $v_\pi$, và không nói khi nào dừng. Lý do chỉ có ở chú thích listing `L04-2-06` và ở `L04-2-09`, tức là sau trang ý tưởng.
- `L04-2-07`: vì sao dừng đúng ở $k=9$. Hàng $8$ bị gộp vào dải xám "4–8". Phải tự tính $\tfrac3{512}\approx0{,}0059>0{,}005$ rồi $\tfrac3{1024}\approx0{,}0029\le0{,}005$ mới thấy.
- `L04-2-08`: "thêm một cột" là cột của mảng nào thì trang không nói. "Trả bảng đã đo phần dư" là $V$ hay $W$, và vì sao không trả $W$, trang cũng không nói.
- `L04-2-08`: "cần ngân sách" có nêu, nhưng vì sao phần dư có thể không xuống dưới ngưỡng thì chỉ có ba chữ "cỡ làm tròn".

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ không rút ra được từ trang chiếu |
|---|---|---|
| $(T_\pi V)(s)$ (`L04-2-01`) | (1) trọng số theo xác suất chính sách chọn $a$; (2) thưởng bước đầu; (3) giá trị trạng thái kế đọc từ bảng $V$, chiết khấu một lần. Kết quả là số mới ở ô $s$. | Thừa số $p$ không có nhãn. Ở dòng thay số, số hạng (1) biến mất mà trang không nói $\pi_1$ chọn nhanh ở Mát, chậm ở Nóng, nên (1) bằng 1. Điều đó chỉ thấy ở hình `L04-2-05`, sau trang này. Cả mạch không có chỗ nào thay (1) bằng một số khác 1. |
| $v_{\pi_1}=T_{\pi_1}v_{\pi_1}$ (`L04-2-01`) | $(\tfrac72;\tfrac52)$ thế vào vế phải cho lại chính nó: $2+\tfrac12\cdot3$ và $1+\tfrac12\cdot3$, với $3$ là trung bình giá trị kế. | Đọc được, nếu sinh viên phân biệt được $\tfrac12$ màu xanh là $\gamma$ và hai $\tfrac12$ không màu là $p$. |
| Mệnh đề (b) (`L04-2-02`) | Khoảng cách hai bảng sau một lần áp dụng $T_\pi$ không quá $\gamma$ lần khoảng cách trước. Trên hình: 4 thành 1, dưới vạch 2. | Kể lại được. Trang không cho biết (a) dùng để làm gì. |
| Ba dòng (1)–(3) (`L04-2-03`) | Thưởng triệt tiêu khi lấy hiệu. Ma trận không âm cho tính đơn điệu. Tổng hàng không quá 1 cho tính co, vì ô mới là $\gamma$ nhân trung bình của độ lệch cũ, và trung bình không vượt quá giá trị lớn nhất. | $P_\pi$, $r_\pi$ là gì thì trang không nhắc lại. Sinh viên chỉ biết hai tính chất của $P_\pi$, không biết đó là ma trận chuyển dưới $\pi$. |
| $\lVert V-v_\pi\rVert\le\Delta_\pi(V)/(1-\gamma)$ (`L04-2-04`) | (1) phần dư đo được từ bảng. Chia cho $1-\gamma$ thì chặn phình ra khi $\gamma$ gần 1. Thay số: phần dư 2, chặn 4, sai số thật $\tfrac72$. | Vì sao lại là $\tfrac1{1-\gamma}$: dòng "Tam giác qua $T_\pi V$, rồi tính co" quá gọn, sinh viên học lần đầu không dựng lại được bất đẳng thức. Chú giải (2) dùng $\gamma=0{,}9$, không khớp với dòng thay số ngay dưới ($\gamma=\tfrac12$, nhân 2). |
| $V_{k+1}=T_\pi V_k$; $V_2(\mathrm M)=\tfrac{11}4$ (`L04-2-05`) | Mỗi ô mới đọc cùng bảng cũ. $2$ là thưởng, $\tfrac12$ là $\gamma$, còn $\tfrac12\cdot2+\tfrac12\cdot1$ là trung bình bảng cũ ở trạng thái kế. | Kể lại được. |
| $\lVert V_k-v_\pi\rVert\le\gamma^k\lVert V_0-v_\pi\rVert$ (`L04-2-09`) | Sai số giảm ít nhất theo hệ số $\gamma$ mỗi lượt. Hình cho thấy cột sai số thật nằm dưới đường chặn. | Hình ghi "cùng số với vết chạy", nhưng bảng ở `L04-2-07` không có cột sai số thật. Hình phải tự mang số. Trang không nói $v_\pi$ là điểm bất động duy nhất. |
| Số lượt $\le\log\frac{\Delta(V_0)}{\eta}/\log\frac1\gamma$ (`L04-2-10`) | Phần dư giảm theo $\gamma^k$, nên giải $\gamma^k\Delta(V_0)\le\eta$. Thay số: $\log400/\log2\approx8{,}6$, nên đủ 9 lượt. | Vì sao mỗi lượt tốn $n^2m$ (duyệt mọi bộ $(s,a,s')$) thì trang không nói. |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm? | Mức thực hiện | Còn lại |
|---|---|---|---|
| P1 sắp lại theo NT-RL-14 | Có | **Tốt.** Tính chất `2-01`–`2-04`, rồi ý tưởng `2-05`, listing, chạy tay, cài đặt, hội tụ, chi phí. Phần dư được chứng minh không cần kết quả $\gamma^k$. | Mất câu mồi "cách nhau 4, còn cách 1" ở câu nối `2-02`. Câu nối hiện là một định nghĩa, không nêu mục đích. |
| P2 lý do ở chỗ chuyển | Một phần | `2-01` có dòng kiểm trên $\pi_1$ (tốt). `2-04` có câu nối "Sai số chưa đo được". `2-05` giải thích "đồng bộ" bằng chữ và bằng mũi tên "đọc bảng cũ" (tốt). | `2-04` chưa nói vì sao chưa đo được (vì cần $v_\pi$). |
| P3 dòng chứng minh | Một phần | `2-10` có dòng $\Delta(V_k)\le\gamma^k\Delta(V_0)$ và thay số 8,6 (tốt). `2-09` có ý tưởng chứng minh bằng chữ. | `2-04` chưa có dòng chứng minh hay hình H2. Chú giải (2) dùng $\gamma=0{,}9$ nên lộ đáp án `2-11`. Chưa có "nghiệm duy nhất". |
| P4 trực quan tính co trên ví dụ | Có | **Tốt.** $\tfrac12(\tfrac12\cdot4+\tfrac12\cdot0)=1\le2$ dùng đúng cặp bảng. Đã bỏ các nhãn ngoài danh sách. | Dạng $r_\pi+\gamma P_\pi V$ chưa được đánh dấu là nhắc lại, $P_\pi$ chưa có nghĩa bằng chữ. |
| P5 (a) chưa có chỗ dùng | Một phần | Nhãn $(3;2)$, $(2;1)$ đã lên hình. | Chưa có dòng nói (a) dùng ở đâu. |
| P6 chú thích listing gắn tính chất; $\gamma$ ở Đầu vào | Có | **Tốt.** | Đầu vào chưa ghi $\eta=(1-\gamma)\varepsilon$, nên chú thích "$\Delta\le\eta$: sai số $\le\varepsilon$" dựa vào một quan hệ không có trong listing. |
| P7 vết chạy | Có | Cột chặn $2\Delta$ và dải "4–8 giảm nửa" đã có. | Hàng 8, nơi phần dư vừa còn trên ngưỡng, bị gộp vào dải xám (xem G3). |
| P8 viết rõ cài đặt | Một phần | Có đủ ba ý. | Câu quá gọn: "thêm một cột" không nói của mảng nào; "bảng đã đo phần dư" không nói là $V$. |
| P9 chi phí: mô hình thưa, chệch–phương sai, điều kiện lợi hơn giải hệ | **Chưa** | — | Bước 8 vẫn thiếu chệch–phương sai. Ghi chú cũng không có ý này. |
| P10 bỏ "Câu hỏi:" ở bài tập | Có | Tốt. | — |
| H1 lớp thứ hai cho cây một bước | Có | Tốt. | Có thể thêm nhãn sai số (G2). |
| H2 hình chuỗi hình học cho phần dư | **Chưa** | — | Đề xuất chuyển ý này sang hình `2-09` (H-B), vì `2-04` không còn chỗ cho hình. |
| H3 nhãn hình tính co | Có | Tốt. | Mũi tên "từ cột 4 ở Mát, 0 ở Nóng tới cột 1" còn mơ hồ (G6). |
| H4 dời `error-halving` | Có | Đúng vị trí. | Hình phải tự mang số (G4). |

---

## Kiểm trình tự NT-RL-14 và ranh giới

### Mạch 2 trong vòng đủ

| Bước | Trang | Nhận xét |
|---|---|---|
| 4 tính chất | `2-01`–`2-04` | Đạt. Thứ tự là điểm bất động, tính co, ý tưởng chứng minh, phần dư. |
| 5 ý tưởng + cập nhật tính tay | `2-05` | Đạt: $V_2(\mathrm M)=\tfrac{11}4$. Trang chưa nối với hai tính chất vừa học (lặp thì tiến tới $v_\pi$; dừng theo phần dư). |
| 6 listing → chạy tay ngay sau | `2-06` → `2-07` | Đạt. Mỗi lượt bấm ứng một hàm con. |
| 7 cài đặt | `2-08` | Đạt về vị trí, chưa rõ về nội dung. |
| 8 đánh giá | `2-09`, `2-10` | Có điểm bất động, điều kiện hội tụ, phản ví dụ $\gamma=1$ và chi phí. **Thiếu chệch–phương sai**, cả trên deck lẫn trong ghi chú. Đây là điểm trừ "Mạch dẫn dắt". |
| 9 cải tiến | mạch 3 | Ngoài mạch này. |
| 10 câu hỏi, bài tập | `2-11`, `2-12` | Đạt. Chỉ một "Câu hỏi:". Lời giải không có trên trang bài tập. |

### Toàn bài, theo `storyboard-chung.md` (chỉ ghi nhận, không tính vào điểm mạch 2)

- Mạch mở đầu có đủ các phần đề bài yêu cầu:
  - giới hạn của Bài 03: giải hệ $\tfrac23n^3$, chỉ chứng nhận một ứng viên;
  - hai bài toán (`L04-1-05`);
  - ví dụ xe đua (`L04-1-06`);
  - ba ứng dụng có nguồn (`L04-1-07`).
- Bài toán 2 có lại các bước 1–3 ở `L04-4-01`–`L04-4-03`. Hai thuật toán chính (mạch 2, mạch 4) đi vòng đủ. Bốn cải tiến (mạch 3, mạch 5) đi vòng rút gọn. Bài tổng hợp có lời giải nằm cuối mạch 5. Mỗi mạch nội dung có một "Câu hỏi:" (bảng 1.9).
- Về $v_*$, chuỗi ở mục 1.4 đặt "lặp chính sách → ổn định là tối ưu (cho cả sự tồn tại nghiệm) → $T_*$ co → lặp giá trị", nên thứ tự đạt. Riêng cách phát biểu bài toán 2 ở mục 1.4, "tìm $\pi_*$ với $v_{\pi_*}=v_*$", ngầm giả thiết đã có một chính sách đạt $v_*$ ở mọi trạng thái cùng lúc. Nên viết ở `L04-1-05` và `L04-4-01` là "tìm $\pi$ có $v_\pi\ge v_{\pi'}$ ở mọi trạng thái, với mọi $\pi'$", để lặp chính sách chứng minh sự tồn tại.
- Ứng dụng của bài toán 2 (`L04-4-03`) là notebook CartPole, một bài thực hành chứ không phải ứng dụng thực tế. Trong khi đó, ứng dụng mặt đường Arizona ở `L04-1-07` thực chất là bài toán tìm chính sách. Nên xét dẫn lại công trình Golabi và cộng sự ở `L04-4-03`, còn CartPole chỉ giữ một dòng kết quả.
- Sổ sách chưa khớp với các trang:
  - mục 1.7 ghi dòng thay số $V_1(\mathrm M)=2$ ở `L04-2-01`, `L04-2-05` và chú giải (2) "nhỏ khi $\gamma$ gần 1". Mặt trang hiện tại khác cả hai.
  - mục 1.8 đặt "ngưỡng (threshold)" ở `L04-2-04`, nhưng chữ "ngưỡng" chỉ xuất hiện ở `L04-2-06`.

### Ranh giới với Bài 02–03, giả thiết

- Mạch không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman. Tiêu đề `2-01` đã gọi đúng tên "phương trình Bellman". Có hai chỗ nhắc lại chưa được đánh dấu:
  - $\lVert\cdot\rVert_\infty$ ở câu nối `2-02`;
  - $r_\pi+\gamma P_\pi V$ ở `2-03`.
- Giả thiết: "MDP hữu hạn" có ở `2-02`; "hàm động lực" có ở Đầu vào `2-06`; $\gamma<1$ có ở `2-02` và `2-09`. Hai chỗ còn thiếu:
  - `2-04` chia cho $1-\gamma$ mà không ghi $\gamma<1$;
  - Hệ quả ở `2-09` thiếu "MDP hữu hạn".
- Mạch không dùng $v_*$ và không dựa vào định lý Banach. Sự tồn tại của $v_\pi$ đến từ Bài 03. **Đạt.**

---

## Góp ý theo trang (ưu tiên trước)

### G1. `L04-2-04`: đưa lý do của $\tfrac1{1-\gamma}$ lên mặt trang (Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán)

Trang đang sát trần 50 (ước khoảng 49), nên mỗi chỗ thêm phải kèm chỗ bớt:
- **Công thức hiển thị thứ nhất** đổi thành khối `aligned` hai dòng:
  - dòng 1: giữ như cũ, thêm "$0\le\gamma<1$:" ở đầu. Công thức hiển thị không tính vào số âm tiết.
  - dòng 2: $\lVert V-v_\pi\rVert_\infty\le\underbrace{\lVert V-T_\pi V\rVert_\infty}_{\Delta_\pi(V)}+\underbrace{\lVert T_\pi V-T_\pi v_\pi\rVert_\infty}_{\le\gamma\lVert V-v_\pi\rVert_\infty}$.
- **Dòng ý tưởng chứng minh** thay bằng "**Ý tưởng chứng minh.** Dòng hai, rồi chuyển vế." Câu mới ngắn hơn câu cũ khoảng 3 âm tiết.
- **Câu nối:** "Sai số cần $v_\pi$, chưa biết; phần dư chỉ cần bảng:" (11 chữ). Câu này nêu được vì sao sai số chưa đo được.
- **Chú giải (2):** "(2) $\gamma=\tfrac12$: chặn gấp 2 phần dư". Chú giải khớp với dòng thay số ngay dưới, và không còn lộ đáp án của `2-11`.
- **Kết luận:** "**Kết luận:** ngưỡng $\eta=(1-\gamma)\varepsilon$ cho sai số $\le\varepsilon$." Từ "ngưỡng" lên trang đúng chỗ mục 1.8 đặt nó.
- Số ký hiệu nội dòng vẫn là 3–4. Cần đo lại bằng `dem_mat_do.py`.

### G2. `L04-2-01`, `L04-2-05`: số hạng (1) và lý do lặp (Liên kết ví dụ–toán, Hiểu trực quan thuật toán)

- **`2-01`:** đổi công thức hiển thị thứ hai thành khối `aligned`:
  - dòng đầu: $\tC{\pi_1(\mathrm{nh}\mid\mathrm M)}=\tC{\pi_1(\mathrm{ch}\mid\mathrm N)}=1$;
  - dòng sau: dòng kiểm hiện tại, ghi chỉ số dưới $p$ cho các $\tfrac12$ của "$3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$".

  Cách này không tốn âm tiết, cho số hạng (1) và thừa số $p$ một giá trị cụ thể, và tách được $\tfrac12$ của $\gamma$ khỏi $\tfrac12$ của $p$.
- **`2-05`:** thêm nhãn ngắn (≤ 5 âm tiết, không tính vào số đếm) lên hình `one-step-backup`:
  - lớp `-base`: "phần dư 2", "sai số $\tfrac32$";
  - lớp `-l1`: "phần dư $\tfrac34$", "sai số $\tfrac34$".

  Sinh viên thấy ngay trên trang ý tưởng rằng bảng tiến tới $v_{\pi_1}$ và độ thay đổi giảm theo. Đó là hai tính chất vừa học, và là căn cứ cho phép kiểm dừng ở listing.

### G3. `L04-2-07`: tách hàng $k=8$ (Hiểu trực quan thuật toán, Liên kết ví dụ–toán)

Dải xám rút còn "$4$–$7$". Tách riêng hàng 8 rồi hàng 9:

| $k$ | $V$ | $W$ | $\Delta$ | $2\Delta$ | kiểm dừng |
|---:|---|---|---:|---:|---|
| $8$ | $(3{,}488;\,2{,}488)$ | $(3{,}494;\,2{,}494)$ | $\tfrac3{512}\approx0{,}0059$ | $\approx0{,}0117$ | tiếp |
| $9$ | $(3{,}494;\,2{,}494)$ | $(3{,}497;\,2{,}497)$ | $\tfrac3{1024}\approx0{,}0029$ | $\approx0{,}0059$ | đạt ngưỡng |

Hai hàng này cho thấy ngưỡng bị vượt qua ở đâu: hàng 8 có chặn trên $\varepsilon$, hàng 9 có chặn dưới $\varepsilon$. Số trong ô bảng không tính vào số đếm. Nên ghi thêm trên trang lượt bấm nào làm hiện cột "chặn"; đề xuất cho hiện cùng lượt "đo phần dư".

### G4. `L04-2-09`: hình mang số, và so hai loại chặn (Trực quan hóa, Cân bằng)

- Sửa `error-halving-deck.svg` theo H-B ở mục dưới. Trên hình phải có số, không dẫn "cùng số với vết chạy", vì vết chạy không có cột sai số thật.
- Hệ quả: "**Hệ quả.** MDP hữu hạn, $\gamma<1$, lặp $T_\pi$ từ mọi bảng đầu:".
- Bù số âm tiết bằng cách rút dòng ý tưởng chứng minh còn "Mỗi lượt co một lần quanh điểm bất động." Trang đang ước khoảng 38/40.

### G5. `L04-2-10`: thêm chệch–phương sai, giải thích $n^2m$ (Mạch dẫn dắt)

- Bổ sung một câu vào Nhận xét 04.9 của ghi chú trước, để mặt trang không vượt nguồn. Ví dụ: "Không lấy mẫu nên không có phương sai; chệch chỉ do dừng sớm, không quá $\varepsilon$ khi đạt ngưỡng."
- Trên trang, thay hàng "Khi $\gamma\to1$" bằng hàng "Chệch–phương sai | không lấy mẫu: không phương sai; chệch $\le\varepsilon$". Ý "tăng như $\tfrac1{1-\gamma}$" chuyển thành nhãn trên hình `sweeps-vs-gamma`.
- Dòng hiện dần "$\gamma=0{,}9$ … chặn 73, dừng thật ở 70" chuyển thành nhãn "chặn 73" đặt cạnh cột 70 đã tô màu. Như vậy trang có hình vẫn ở khoảng 28/30.
- Ô "Mỗi lượt": "mọi bộ $(s,a,s')$: $O(n^2m)$".

### G6. `L04-2-02`, `L04-2-03`: nêu mục đích, chỗ dùng (a), nhắc lại $P_\pi$ (Mạch dẫn dắt, Từ lý thuyết đến thuật toán)

- **Câu nối `2-02`:** "Để biết bảng ra có gần $v_\pi$ hơn, đo $\lVert U-V\rVert_\infty=\max_s\lvert U(s)-V(s)\rvert$:". Câu nêu mục đích và giữ phần nhắc lại chuẩn.
- **Tên "tính đơn điệu (monotonicity)":** chuyển từ `2-02` sang mục 2 của danh sách ở `2-03`, để bù số âm tiết cho câu nối mới (trang 30). Mục đó thành: "Mọi phần tử của $P_\pi$ không âm: tính đơn điệu (monotonicity), dùng khi so hai chính sách." Trang `2-03` còn chỗ, ước khoảng 32/50.
- **Mục 1 của danh sách ở `2-03`:** "Nhắc lại dạng ma trận $T_\pi V=r_\pi+\gamma P_\pi V$ (thưởng kỳ vọng, ma trận chuyển): thưởng triệt tiêu."
- **Hình `contraction-pair`:** vẽ hai mũi tên, một từ cặp cột "4, 0" sang cột "1" ở Mát, một sang cột "1" ở Nóng. Cùng nhãn "trung bình, nhân $\gamma$". Hình khi đó vẽ được cả câu "mỗi ô mới đều là trung bình của mọi ô cũ".

### G7. `L04-2-08`: viết rõ, thêm móc cho mạch 3 (Hiểu trực quan thuật toán)

Bốn dòng, ước khoảng 37/40, bốn ký hiệu nội dòng:
- "Cột Quá nhiệt trong mảng chuyển: giá trị luôn 0."
- "Trả $V$: phần dư đo trên $V$."
- "Ngưỡng cỡ làm tròn: phần dư có thể không xuống dưới; ngân sách bảo đảm dừng."
- "Giữ hai bảng $V$, $W$."

Dòng cuối là con số mà mạch 3 sẽ cải tiến.

### G8. `L04-2-06`: Đầu vào

Đầu vào nên ghi "ngưỡng (threshold) $\eta=(1-\gamma)\varepsilon$". Khi đó chú thích "$\Delta\le\eta$: sai số $\le\varepsilon$" có căn cứ ngay trên trang.

---

## Hình đề xuất

- **H-A, sửa `one-step-backup-deck.svg` (`L04-2-05`).** Giữ nguyên hai lớp hiện có. Thêm cạnh hàng gốc mỗi lớp hai nhãn ngắn:
  - lớp `-base`: "phần dư 2", "sai số $\tfrac32$";
  - lớp `-l1`: "phần dư $\tfrac34$", "sai số $\tfrac34$".
- **H-B, sửa `error-halving-deck.svg` (`L04-2-09`)** thành hình so hai loại chặn. Trục ngang $k=0,\dots,4$. Ba lớp số liệu:
  - cột "sai số thật": $\tfrac72$, $\tfrac32$, $\tfrac34$, $\tfrac38$, $\tfrac3{16}$, ghi số trên đỉnh cột;
  - đường đứt "chặn $\gamma^k$" (nhãn phụ "cần $v_\pi$"): $\tfrac72$, $\tfrac74$, $\tfrac78$, $\tfrac7{16}$, $\tfrac7{32}$;
  - chấm tròn "chặn $2\Delta$" (nhãn phụ "đo được"): $4$, $\tfrac32$, $\tfrac34$, $\tfrac38$, $\tfrac3{16}$. Từ $k=1$ các chấm chạm đỉnh cột.

  Hình đọc được không cần chữ ở chỗ khác:
  - chặn tính trước cần nghiệm, còn chặn theo phần dư chỉ cần bảng;
  - trên ví dụ này, chặn theo phần dư chặt hơn chặn tính trước.

  Hình thay được ý của H2 cũ, vì `L04-2-04` không còn chỗ cho hình. Mọi nhãn ≤ 5 âm tiết.
- **H-C, sửa `contraction-pair-deck.svg` (`L04-2-02`).** Như G6: hai mũi tên từ cặp cột chênh lệch cũ tới hai cột chênh lệch mới.
- **H-D, sửa `sweeps-vs-gamma-deck.svg` (`L04-2-10`).** Thêm nhãn "tăng như $\tfrac1{1-\gamma}$" dọc đường bao, và nhãn "chặn 73" cạnh cột 70.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch.** `2-01`–`2-02` không nêu vì sao cần đo khoảng cách hai bảng. Mục đích của các trang tính chất chỉ lộ ra ở `2-05`. Sửa theo G6.
- **Hiểu trực quan thuật toán.**
  - Trang ý tưởng `2-05` chưa nối với hội tụ và phép dừng.
  - Lý do của ngưỡng $(1-\gamma)\varepsilon$ ở `2-04` chỉ có công thức và cụm "tam giác".
  - `2-07` giấu hàng 8.
  - `2-08` viết mơ hồ.

  Sửa theo G1, G2, G3, G7.
- **Mạch dẫn dắt.**
  - Bước 8 thiếu chệch–phương sai (`2-10`, cả ghi chú).
  - Chỗ chuyển `2-01` → `2-02` thiếu lý do.

  Sửa theo G5, G6.
- **Trực quan hóa.**
  - Chặn phần dư, kết quả trung tâm thứ hai, không có hình.
  - Hình `2-09` phải đọc kèm số ở chỗ khác.
  - Mũi tên của hình `2-02` mơ hồ.

  Sửa theo H-B, H-C.
- **Liên kết ví dụ–toán.**
  - Số hạng (1) và thừa số $p$ của $T_\pi$ chưa có giá trị trên trang (`2-01`).
  - Chú giải (2) ở `2-04` dùng $\gamma=0{,}9$, lệch với dòng thay số.
  - $P_\pi$ chưa có nghĩa bằng chữ (`2-03`).

  Sửa theo G1, G2, G6.
- **Cân bằng trực giác–chứng minh.** Chặn phần dư có ý tưởng chứng minh nhưng không dựng lại được. "Nghiệm duy nhất" chưa nêu, nhưng đây chỉ là tinh chỉnh. Sửa theo G1, G4.
- **Từ lý thuyết đến thuật toán.**
  - Dòng trả $V$ (không phải $W$) và dòng ngân sách chỉ được giải thích ở `2-08`, sau listing, và còn mơ hồ.
  - Đầu vào thiếu $\eta=(1-\gamma)\varepsilon$.

  Sửa theo G7, G8.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn ba điểm cần tác giả xác nhận:
1. **Chệch–phương sai.** Ghi chú chưa có ý này cho quy hoạch động. Tác giả có đồng ý thêm một câu vào Nhận xét 04.9 để `L04-2-10` có căn cứ không?
2. **Tiêu đề cột ở `L04-2-07`.** Tiêu đề có năm ký hiệu nội dòng. Trần "≤ 4 ký hiệu nội dòng" có tính các ký hiệu trong tiêu đề bảng không?
3. **Điều kiện lặp lợi hơn giải hệ.** Câu hỏi lần trước, về điều kiện "lặp lợi hơn giải hệ khi số lượt dưới $\tfrac{2n}{3m}$", vẫn chưa có trả lời. Ghi chú vẫn chưa có dòng này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy được vì sao cần (không giải hệ, $\tfrac23n^3$ so với $n^2m$), nhưng mục đích của `2-01`–`2-02` phải suy từ các trang sau. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, listing, chạy tay khớp nhau và có lý do, nhưng ngưỡng ở `2-04`, điểm dừng $k=9$ ở `2-07` và các điểm cài đặt ở `2-08` còn phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự đã đúng NT-RL-14, nhưng bước 8 thiếu chệch–phương sai và chỗ chuyển `2-01` → `2-02` thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: các hình tính co, cây một bước, số lượt mang ý chính, nhưng chặn phần dư chưa có hình và hình `2-09` phải dựa vào số ở chỗ khác. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính đã có dòng thay số, còn số hạng (1) và $p$ (`2-01`), $P_\pi$ (`2-03`) chưa có nghĩa trên trang và chú giải `2-04` lệch tham số. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính co, hội tụ và số lượt có đủ trực giác và dòng chứng minh, còn chặn phần dư có ý tưởng chứng minh quá gọn để tự dựng lại. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi dòng listing đã có chú thích gắn tính chất, còn dòng trả $V$ và quan hệ $\eta=(1-\gamma)\varepsilon$ chưa có căn cứ ngay trên trang listing. |
