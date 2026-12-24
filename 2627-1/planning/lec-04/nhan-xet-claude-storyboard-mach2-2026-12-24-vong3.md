# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-12, L04-2-02, L04-2-03, L04-2-11, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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
# Nhận xét storyboard mạch 2 "Đánh giá chính sách lặp", Bài 04 (vòng 3)

## Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L04-2-00` đến `L04-2-12`.*

### 1. Ý đồ của mạch

Mạch đi tìm cách tính giá trị $v_\pi$ của một chính sách cho trước bằng cách lặp, không giải hệ. Lý do là giải hệ tốn $\tfrac23n^3$, còn một lượt lặp chỉ tốn $O(n^2m)$ (`L04-2-05`, `L04-2-10`). Mạch mở bằng cách đọc phương trình Bellman thành "bảng vào, bảng ra", trong đó $v_\pi$ là bảng không đổi. Sau đó mạch chứng minh hai tính chất: một lần áp dụng toán tử kéo hai bảng lại gần nhau theo hệ số $\gamma$, và phần dư đo được trên bảng thì chặn được sai số. Hai tính chất này dựng nên ĐÁNH-GIÁ-LẶP, có ngưỡng dừng $(1-\gamma)\varepsilon$. Mạch kết thúc bằng tốc độ $\gamma^k$, chi phí và số lượt.

**Không rút ra được từ trang chiếu:**
- `L04-2-01`: trang mở mạch không nói vì sao cần nhìn phương trình Bellman như một phép biến đổi bảng. Lý do "không giải hệ" chỉ xuất hiện ở `L04-2-05`, sau bốn trang tính chất. Sinh viên đi thẳng từ mạch 1 sang thì nối được, còn sinh viên đọc lại riêng mạch 2 thì phải đoán.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP (so với giải hệ của Bài 03)

**Ý tưởng trong một câu.** Thế bảng đang có vào vế phải của phương trình Bellman để được bảng mới. Lặp lại cho tới khi bảng gần như không đổi nữa.

**Các bước bằng lời** (`L04-2-05`–`L04-2-07`):
1. Bắt đầu từ bảng toàn 0.
2. Quét: ở mỗi trạng thái, lấy trung bình theo chính sách và theo xác suất chuyển của "thưởng bước đầu cộng chiết khấu nhân giá trị trạng thái kế". Giá trị trạng thái kế đọc từ bảng cũ, và bảng cũ giữ nguyên suốt lượt.
3. Đo độ thay đổi lớn nhất giữa bảng mới và bảng cũ.
4. Kiểm dừng:
   - độ thay đổi không quá ngưỡng thì trả bảng cũ, nhãn "đạt ngưỡng";
   - đã hết ngân sách lượt thì trả bảng cũ, nhãn "hết ngân sách".
5. Chưa dừng thì nhận bảng mới, tăng số lượt, rồi quét tiếp.

**Vì sao giải được bài toán.**
- $v_\pi$ là bảng đứng yên (`2-01`), còn toán tử co theo $\gamma$ (`2-02`). Vì vậy mỗi lượt đưa bảng lại gần $v_\pi$ ít nhất $\gamma$ lần (`2-09`).
- Sai số cần $v_\pi$ nên không đo được. Phần dư thì đo được, và phần dư chia $1-\gamma$ chặn sai số. Chọn ngưỡng $(1-\gamma)\varepsilon$ thì khi dừng, sai số không quá $\varepsilon$ (`2-04`).
- Vết chạy (`2-07`) cho thấy cụ thể: phần dư giảm một nửa mỗi lượt, thuật toán dừng ở lượt 9, sai số thật $\tfrac3{512}<0{,}01$.

**Khác giải hệ ở đâu.**
- Không giải hệ, mỗi lượt rẻ hơn, nhưng phải chạy nhiều lượt.
- Số lượt tăng như $\tfrac1{1-\gamma}$ (`2-10`).
- Kết quả là nghiệm xấp xỉ có chặn, không phải nghiệm đúng.

**Không rút ra được từ trang chiếu:**
- `L04-2-05`: trên hình cây một bước, nhãn "phần dư 2" đặt cạnh gốc mang $V_1=(2;1)$. Sinh viên sẽ đọc thành phần dư của $V_1$ là 2. Nhưng ở `2-07`, hàng có $V=(2;1)$ có $\Delta=\tfrac34$; con số 2 là phần dư của $V_0$. Nhãn "phần dư $\tfrac34$" ở lớp `-l1` lệch theo đúng kiểu đó. Hình và bảng gán cùng một con số cho hai bảng khác nhau.
- `L04-2-07`: vì sao dừng ở $k=9$ mà không ở $k=8$. Muốn thấy, sinh viên phải tự đổi $\tfrac3{512}$ và $\tfrac3{1024}$ ra thập phân rồi so với $0{,}005$.
- `L04-2-08`: "thêm một cột" là cột của cái gì thì trang không nói. Bảng $V$ trên trang là một vector, không có cột. "Có thể không đạt" là không đạt cái gì thì sinh viên phải đoán (phần dư không xuống dưới ngưỡng).
- `L04-2-10`: không có trang nào nói thuật toán có chệch hay phương sai không.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Không rút ra được từ trang chiếu |
|---|---|---|
| $(T_\pi V)(s)$ (`2-01`) | (1) trọng số: xác suất chính sách chọn $a$. (2) thưởng bước đầu. (3) giá trị trạng thái kế đọc từ bảng, chiết khấu một lần. Kết quả là số mới ở ô $s$. Dòng thay số: $\pi_1$ chọn nhanh ở Mát, chậm ở Nóng nên (1) bằng 1; hai xác suất $p$ bằng $\tfrac12$. | $p(\mathrm M\mid\cdot)=\tfrac12$ chỉ đúng với hành động của $\pi_1$. Ở Mát, chậm cho $p(\mathrm M\mid\mathrm M,\mathrm{ch})=1$, nên ký hiệu "$\cdot$" dễ đọc sai. |
| $v_{\pi_1}=T_{\pi_1}v_{\pi_1}$ (`2-01`) | Thế $(\tfrac72;\tfrac52)$ vào vế phải: $2+\tfrac12\cdot3$ và $1+\tfrac12\cdot3$, với 3 là trung bình giá trị kế (nhãn $p$ dưới hai số $\tfrac12$). Kết quả cho lại chính bảng đó. | Kể lại được. |
| Mệnh đề (a), (b) (`2-02`) | (b): sau một lần áp dụng, khoảng cách hai bảng không quá $\gamma$ lần khoảng cách trước. Trên hình: 4 thành 1, nằm dưới vạch 2; mỗi ô mới là trung bình mọi ô cũ, nhân $\gamma$. | (a) dùng để làm gì thì không trang nào nói. Ghi chú chỉ dùng Mệnh đề 04.3(a) ở mục "Đọc thêm" (Mệnh đề 04.30). |
| Ba dòng (1)–(3) (`2-03`) | Lấy hiệu thì thưởng triệt tiêu. Ma trận chuyển không âm cho (a). Tổng hàng không quá 1 cho (b): ô mới bằng $\gamma$ nhân trung bình độ lệch cũ, và trung bình không vượt quá độ lệch lớn nhất. Thay số: $\tfrac12(\tfrac12\cdot4+\tfrac12\cdot0)=1\le2$. | $r_\pi$ chỉ hiểu được qua cụm "thưởng triệt tiêu". Dạng $r_\pi+\gamma P_\pi V$ không được đánh dấu là nhắc lại từ Bài 03. |
| $\lVert V-v_\pi\rVert\le\Delta_\pi(V)/(1-\gamma)$ (`2-04`) | (1) phần dư: độ đổi của bảng sau một lần áp dụng, đo được. (2) chia cho $1-\gamma=\tfrac12$, tức nhân 2. Dòng hai: đi vòng qua $T_\pi V$; đoạn sau co lại $\gamma$ lần, rồi chuyển vế. Thay số: phần dư 2, chặn 4, sai số thật $\tfrac72$. | Dòng hai viết $T_\pi v_\pi$ ở chỗ bất đẳng thức tam giác cho $v_\pi$. Bước thay $v_\pi=T_\pi v_\pi$ không có trên trang. |
| $V_{k+1}=T_\pi V_k$; $V_2(\mathrm M)=\tfrac{11}4$ (`2-05`) | Mọi ô đọc cùng bảng cũ. 2 là thưởng, $\tfrac12$ đầu là $\gamma$, phần trong ngoặc là trung bình bảng cũ ở trạng thái kế. | Nhãn "phần dư" trên hình gắn với bảng mới thay vì bảng cũ (xem ý 2). |
| $\lVert V_k-v_\pi\rVert\le\gamma^k\lVert V_0-v_\pi\rVert$ (`2-09`) | Sai số giảm ít nhất $\gamma$ lần mỗi lượt. Trên hình, cột sai số thật nằm dưới đường $\gamma^k$, còn chấm $2\Delta$ chạm đỉnh cột từ $k=1$. | Hình không nói vì sao cần chặn $2\Delta$ khi đã có chặn $\gamma^k$. Chữ "cần $v_\pi$" / "đo được" nằm ở `2-04`, không nằm trên hình. |
| Số lượt $\le\log\frac{\Delta(V_0)}{\eta}/\log\frac1\gamma$ (`2-10`) | Phần dư cũng co, nên chỉ cần giải $\gamma^k\Delta(V_0)\le\eta$. Thay số: $\log400/\log2\approx8{,}6$, nên đủ 9 lượt. | Kể lại được. |
| $(T V)(\mathrm M)=1+V(\mathrm M)$ khi $\gamma=1$ (`2-09`) | Mỗi lần áp dụng cộng thêm 1, nên không bảng nào đứng yên. | $T$ không có chỉ số. Chữ "luôn chậm" ở dòng trên mới cho biết đây là $T_{\pi_{\mathrm{ch}}}$. |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm? | Mức thực hiện | Còn lại |
|---|---|---|---|
| G1 `2-04`: dòng tam giác, câu nối, chú giải (2), kết luận "ngưỡng" | Có | **Tốt.** Dòng tam giác có nhãn dưới từng số hạng. Chú giải (2) khớp $\gamma=\tfrac12$ nên không còn lộ đáp án `2-11`. Từ "ngưỡng (threshold)" lên đúng trang mục 1.8 đặt. | Câu nối bỏ chữ "chưa biết" (chấp nhận được). Chưa có "$0\le\gamma<1$" ở đầu dòng một. Bước $v_\pi=T_\pi v_\pi$ chưa hiện trong dòng hai. |
| G2 `2-01`: giá trị của (1) và $p$; `2-05`: nhãn phần dư, sai số | Có | **Tốt ở `2-01`**: (1) bằng 1, $p$ có nhãn, hai số $\tfrac12$ đã phân biệt được. **Sai một chỗ ở `2-05`**: nhãn phần dư gắn nhầm bảng (lỗi do thực hiện đúng chữ của đề xuất trước, vốn mơ hồ). | Ký hiệu $p(\mathrm M\mid\cdot)$. Nhãn phần dư cần đặt lại (G1 dưới). |
| G3 `2-07`: tách hàng 8 | Có | Đã tách. Hàng 8 có chặn trên $\varepsilon$, hàng 9 có chặn dưới $\varepsilon$. Cột "chặn" hiện cùng lượt bấm "đo phần dư". | Ô hàng 8, 9 chỉ ghi phân số. Đề xuất trước có ghi "$\approx0{,}0059$", bản này chưa có. |
| G4 `2-09`: hình mang số, "MDP hữu hạn" | Phần lớn | **Tốt.** Hình có số trên đỉnh cột, có đường $\gamma^k$ và chấm $2\Delta$. Câu ý tưởng chứng minh gọn và đúng. | Hệ quả vẫn thiếu "MDP hữu hạn". Hình thiếu nhãn phụ "cần $v_\pi$" / "đo được". |
| G5 `2-10`: chệch–phương sai, giải thích $n^2m$ | Một phần | Ô "mọi bộ $(s,a,s')$" ✓. Nhãn "chặn 73" cạnh cột 70 ✓. Nhãn "tăng như $\tfrac1{1-\gamma}$" trên hình ✓. | **Vẫn thiếu chệch–phương sai.** Hàng "Khi $\gamma\to1$" giờ trùng với nhãn hình; đó chính là chỗ trống để thêm ý còn thiếu. Trang có khoảng 9 ký hiệu nội dòng. |
| G6 `2-02`, `2-03`: câu nối mục đích, (a), $P_\pi$, mũi tên | Phần lớn | Câu nối "Để biết bảng ra gần $v_\pi$ hơn" ✓. Hai mũi tên "trung bình, nhân $\gamma$" ✓. "Ma trận chuyển $P_\pi$" có tên ✓. | (a) vẫn không có chỗ dùng. $r_\pi$ chưa có tên. Dạng ma trận chưa đánh dấu nhắc lại. |
| G7 `2-08`: viết rõ | Rất ít | Chỉ thêm "$V$" vào dòng hai. | "Thêm một cột" và "có thể không đạt" vẫn mơ hồ. |
| G8 `2-06`: $\eta=(1-\gamma)\varepsilon$ ở Đầu vào | Có | **Tốt.** Chú thích "$\Delta\le\eta$: sai số $\le\varepsilon$" giờ có căn cứ ngay trên trang listing. | — |
| H-A … H-D | H-B, H-C, H-D có; H-A có nhưng sai chỗ | Xem G1, G8 dưới. | — |
| Đánh lại mã trang theo thứ tự deck | Có | `2-00` → `2-12` đúng thứ tự trình chiếu. | — |

Nhìn chung, phần lớn đề xuất lớn đã được làm tốt: `2-04` có dòng chứng minh, `2-09` có hình tự đọc được, `2-06` có quan hệ ngưỡng. Còn sót ba chỗ: chệch–phương sai, trang cài đặt, và một lỗi mới do nhãn hình `2-05`.

---

## Kiểm trình tự NT-RL-14 và ranh giới

### Mạch 2 trong vòng đủ

| Bước | Trang | Nhận xét |
|---|---|---|
| 4 tính chất | `2-01`–`2-04` | Đạt: điểm bất động → co → ý tưởng chứng minh → phần dư. |
| 5 ý tưởng + cập nhật tính tay | `2-05` | Đạt: $V_2(\mathrm M)=\tfrac{11}4$. |
| 6 listing → chạy tay ngay sau | `2-06` → `2-07` | Đạt. Mỗi lượt bấm ứng với một hàm con. |
| 7 cài đặt | `2-08` | Đạt về vị trí; nội dung còn mơ hồ. |
| 8 đánh giá | `2-09`, `2-10` | Có điểm bất động, điều kiện hội tụ, phản ví dụ $\gamma=1$ và chi phí. **Thiếu chệch–phương sai** (điểm trừ "Mạch dẫn dắt"). |
| 9 cải tiến | mạch 3 | Ngoài mạch này. Liên kết 2 → 3 có con số ($V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$). |
| 10 câu hỏi, bài tập | `2-11`, `2-12` | Đạt. Có đúng một "Câu hỏi:". Đề `2-12` khớp Bài tập 04.1 của ghi chú, và lời giải không có trên trang. |

### Toàn bài (chỉ ghi nhận, không tính vào điểm mạch 2)

- **Mạch mở đầu** có đủ các phần đề bài yêu cầu:
  - giới hạn của Bài 03: giải hệ $\tfrac23n^3$, chỉ chứng nhận được ứng viên, phương trình tối ưu phi tuyến (liên kết 1 → 2);
  - hai bài toán (`L04-1-05`);
  - ví dụ xe đua (`L04-1-06`);
  - ứng dụng có nguồn (`L04-1-07`).
- **Cấu trúc:** hai thuật toán chính đi vòng đủ (mạch 2, mạch 4); bốn cải tiến đi vòng rút gọn (mạch 3, mạch 5). Bài tổng hợp có lời giải ở cuối mạch 5. Toàn bài 70/72 trang, 6/8 mạch.
- **Hai điểm vòng trước vẫn để nguyên:**
  - Bài toán 2 vẫn phát biểu là "tìm $\pi_*$ với $v_{\pi_*}=v_*$" (mục 1.4, `L04-1-05`). Cách viết này ngầm giả thiết đã có một chính sách đạt $v_*$ ở mọi trạng thái cùng lúc. Nên viết "tìm $\pi$ có $v_\pi\ge v_{\pi'}$ ở mọi trạng thái, với mọi $\pi'$".
  - Ứng dụng của bài toán 2 (`L04-4-03`) vẫn là notebook CartPole. Bảo trì mặt đường Arizona mới là ứng dụng điều khiển có nguồn.
- **Sổ sách lệch:** mục 1.7, hàng mạch 2, vẫn ghi chú giải (2) "nhỏ khi $\gamma$ gần 1" và dòng $V_1(\mathrm M)=2+\dots$ ở `2-05`. Mặt trang hiện là "(2) $\gamma=\tfrac12$: nhân 2" và $V_2(\mathrm M)=\tfrac{11}4$. Mục 1.8 giờ đã khớp.

### Ranh giới với Bài 02–03, giả thiết

- Mạch không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman; $T_\pi$ là đối tượng mới.
- Hai chỗ nhắc lại nên đánh dấu:
  - chuẩn cực đại ở câu nối `2-02`;
  - $r_\pi+\gamma P_\pi V$ ở `2-03`.
- Giả thiết:
  - "MDP hữu hạn" có ở `2-02`;
  - "hàm động lực" có ở `2-06`;
  - $\gamma<1$ có ở `2-02`, `2-09`;
  - còn thiếu "MDP hữu hạn" ở Hệ quả `2-09` và "$\gamma<1$" ở `2-04`.
- Mạch không dùng $v_*$ và không dựa vào định lý Banach. **Đạt.**

---

## Góp ý theo trang (ưu tiên trước)

### G1. `L04-2-05`: gắn nhãn phần dư đúng bảng (Liên kết ví dụ–toán, Hiểu trực quan thuật toán)

Phần dư là độ đổi **từ** bảng cũ, nên nhãn của nó phải nằm trên mũi tên "đọc bảng cũ", không nằm ở gốc mang bảng mới.

- **Lớp `-base`:**
  - đặt "đổi 2" (hoặc "phần dư của $V_0$: 2", 4 âm tiết) trên mũi tên từ hàng $V_0$ sang hàng $V_1$;
  - giữ "sai số $\tfrac32$" cạnh gốc $V_1$.
- **Lớp `-l1`:**
  - đặt "đổi $\tfrac34$" trên mũi tên $V_1\to V_2$;
  - giữ "sai số $\tfrac34$" cạnh gốc $V_2$.

Khi đó hình khớp với hàng $k=0$, $k=1$ của `2-07`. Sinh viên áp được chặn của `2-04` lên bảng cũ: đổi 2 cho chặn 4, đúng với sai số $\tfrac72$ của $V_0$. Mọi nhãn ≤ 5 âm tiết, không tính vào số đếm.

### G2. `L04-2-10`: thêm chệch–phương sai, giảm ký hiệu nội dòng (Mạch dẫn dắt)

Trang hiện có khoảng 9 ký hiệu nội dòng, gồm cả một phân số `\dfrac` trong ô bảng. Hàng "Khi $\gamma\to1$" lặp lại nhãn trên hình.

- **Công thức hiển thị 1:** $\Delta(V_k)\le\gamma^k\Delta(V_0)\le\eta\ \Leftarrow\ k\ge\log\dfrac{\Delta(V_0)}{\eta}\Big/\log\dfrac1\gamma$.
- **Công thức hiển thị 2** (hiện dần): $\gamma=\tfrac12:\ \log400/\log2\approx8{,}6\ \to\ 9$.
- **Bảng còn hai hàng:**
  - "Mỗi lượt | mọi bộ $(s,a,s')$: $O(n^2m)$; giải hệ: $\tfrac23n^3$";
  - "Chệch–phương sai | không lấy mẫu: không phương sai; chệch $\le\varepsilon$".
- Bỏ hàng "Số lượt" (đã thành công thức hiển thị) và hàng "Khi $\gamma\to1$" (hình đã mang ý này).

Kết quả ước: 4 ký hiệu nội dòng, khoảng 22/30 âm tiết; cần đo lại. Hàng chệch–phương sai cần một câu tương ứng trong Nhận xét 04.9 của ghi chú (xem Câu hỏi cho tác giả).

### G3. `L04-2-08`: viết lại ba dòng (Hiểu trực quan thuật toán)

Ước khoảng 38/40 âm tiết, hai ký hiệu nội dòng:
- "Quá nhiệt: một ô cố định bằng 0 ở cuối bảng."
- "Trả $V$, không trả $W$: chặn phần dư áp cho bảng đã đo."
- "Ngưỡng cỡ sai số làm tròn: phần dư có thể không xuống dưới; ngân sách bảo đảm dừng."

Dòng một khớp với chú thích "$V(s')=0$ khi $s'$ kết thúc" trong listing. Dòng hai trả lời câu hỏi tự nhiên của sinh viên: vì sao trả bảng cũ trong khi bảng mới gần $v_\pi$ hơn.

### G4. `L04-2-01`: nêu lý do ngay ở trang mở mạch; sửa ký hiệu $p$ (Ý đồ của mạch, Liên kết ví dụ–toán)

- **Tiêu đề:** đổi thành "Tính $v_\pi$ không giải hệ: $v_\pi$ là điểm bất động". Tiêu đề không tính vào số đếm, và trang mở mạch nêu được ngay việc của mạch cùng lý do.
- **Ký hiệu $p$:** trong dòng thay số, thay $p(\mathrm M\mid\cdot)=p(\mathrm N\mid\cdot)=\tfrac12$ bằng $p(\mathrm M\mid s,\pi_1(s))=p(\mathrm N\mid s,\pi_1(s))=\tfrac12$. Công thức hiển thị nên không tốn âm tiết.

### G5. `L04-2-02`, `L04-2-03`: xử lý (a), nhắc lại $r_\pi$ (Mạch dẫn dắt, Liên kết ví dụ–toán)

- **Tính đơn điệu (a)** không được dùng ở mạch 2. Trong ghi chú, nó chỉ được dùng ở mục "Đọc thêm" (Mệnh đề 04.30). Hai cách xử lý:
  - nếu mạch 4, 5 không dẫn tới (a), bỏ (a) khỏi `2-02` và bỏ dòng (2) ở `2-03`; mệnh đề còn đúng tính co, và `2-02` có thêm chỗ;
  - nếu có trang sau dẫn tới (a), thêm vào mục 2 của `2-03`: "…không âm: (a), dùng khi so hai chính sách."
- **Mục 1 của `2-03`:** "Nhắc lại: $T_\pi V=r_\pi+\gamma P_\pi V$, $r_\pi$ là thưởng kỳ vọng: thưởng triệt tiêu." Trang có 4 ký hiệu nội dòng, trần 50 còn chỗ.

### G6. `L04-2-07`: số thập phân ở hàng quyết định; tách $\varepsilon$, $\eta$ (Hiểu trực quan thuật toán)

- **Cột $\Delta$:** hàng 8 ghi "$\tfrac3{512}\approx0{,}0059$", hàng 9 ghi "$\tfrac3{1024}\approx0{,}0029$". Số trong ô không tính vào số đếm. Sinh viên khi đó thấy ngay $0{,}0059>0{,}005\ge0{,}0029$.
- **Dòng "Nhắc lại:"** hiện gộp cả $\varepsilon=0{,}01$, là giá trị mới. Đổi công thức hiển thị thành $\gamma=\tfrac12,\ v_{\pi_1}=(\tfrac72;\tfrac52);\quad \varepsilon=0{,}01\Rightarrow\eta=(1-\gamma)\varepsilon=0{,}005$. Sinh viên thấy $\eta$ được tính ra như thế nào, đúng như Đầu vào của listing.

### G7. `L04-2-04`: hiện bước $v_\pi=T_\pi v_\pi$ (Cân bằng trực giác–chứng minh)

- **Dòng hai của khối `aligned`:** viết $\lVert V-v_\pi\rVert_\infty\le\lVert V-T_\pi V\rVert_\infty+\lVert T_\pi V-\underbrace{v_\pi}_{=T_\pi v_\pi}\rVert_\infty$, rồi chặn số hạng sau bằng $\gamma\lVert V-v_\pi\rVert_\infty$. Công thức hiển thị không tính vào số đếm.
- **Dòng một:** thêm "$0\le\gamma<1$:" ở đầu, cũng miễn phí.
- **Chú giải (2):** "nhân 2" sửa thành "chia $\tfrac12$: gấp 2". Cụm này nói rõ mẫu số làm gì với kết quả.

### G8. `L04-2-09`: giả thiết, ký hiệu, nhãn phụ trên hình (Trực quan hóa)

- **Hệ quả:** "**Hệ quả.** MDP hữu hạn, $\gamma<1$, lặp $T_\pi$ từ mọi bảng đầu:".
- **Phản ví dụ:** viết $(T_{\pi_{\mathrm{ch}}}V)(\mathrm M)=1+V(\mathrm M)$.
- **Hình `error-halving`:** thêm nhãn phụ "cần $v_\pi$" dưới "chặn $\gamma^k$" và "đo được" dưới "chặn $2\Delta$". Hình khi đó tự nói lý do có hai loại chặn.

### G9. `L04-2-11`: phương án B (tinh chỉnh)

Phương án B ($0{,}27$) ứng với Hệ quả 04.7(b), mà kết quả này không có trên deck. Sinh viên chỉ đọc deck không có hiểu nhầm nào dẫn tới B. Nên thay bằng "$0{,}033$", tức chia cho $\gamma$ thay cho $1-\gamma$. Đây là lỗi đọc nhầm mẫu số của `2-04`, sinh ra đúng từ chú giải (2). Mục 1.9 cập nhật theo.

---

## Hình đề xuất

- **H-A′, `one-step-backup-deck.svg` (`2-05`).** Giữ hai lớp.
  - Nhãn độ đổi đặt trên mũi tên "đọc bảng cũ": lớp `-base` "đổi 2", lớp `-l1` "đổi $\tfrac34$".
  - Nhãn sai số đặt cạnh gốc mang bảng mới: "sai số $\tfrac32$", "sai số $\tfrac34$".
  - Nền vàng #FFE9A8 cho ô vừa đổi.
- **H-B′, `error-halving-deck.svg` (`2-09`).** Giữ nguyên số liệu, chỉ thêm hai nhãn phụ:
  - "cần $v_\pi$" cho đường đứt $\gamma^k$ ($\tfrac72,\tfrac74,\tfrac78,\tfrac7{16},\tfrac7{32}$);
  - "đo được" cho chấm $2\Delta$ ($4,\tfrac32,\tfrac34,\tfrac38,\tfrac3{16}$).
- **H-D, `sweeps-vs-gamma-deck.svg` (`2-10`).** Giữ như hiện tại. Nhãn "tăng như $\tfrac1{1-\gamma}$" thay cho hàng bảng bị bỏ ở G2.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** `2-01` chưa nêu lý do của mạch; "không giải hệ" chỉ xuất hiện ở `2-05`. Sửa theo G4.
- **Hiểu trực quan thuật toán:**
  - nhãn phần dư ở `2-05` gắn nhầm bảng;
  - `2-07` phải tự đổi phân số mới thấy điểm dừng;
  - `2-08` mơ hồ.

  Sửa theo G1, G6, G3.
- **Mạch dẫn dắt:**
  - bước 8 thiếu chệch–phương sai (`2-10`);
  - (a) ở `2-02`, `2-03` không có chỗ dùng.

  Sửa theo G2, G5.
- **Trực quan hóa:**
  - hình `2-05` đọc lệch với vết chạy;
  - hình `2-09` chưa tự nói vì sao cần chặn đo được.

  Sửa theo H-A′, H-B′.
- **Liên kết ví dụ–toán:**
  - `2-05` gán phần dư của $V_0$ cho $V_1$;
  - ký hiệu $p(\mathrm M\mid\cdot)$ ở `2-01`;
  - $r_\pi$ chưa có tên ở `2-03`.

  Sửa theo G1, G4, G5.
- **Cân bằng trực giác–chứng minh:** chỉ còn tinh chỉnh: bước $v_\pi=T_\pi v_\pi$ trong dòng hai của `2-04` (G7).
- **Từ lý thuyết đến thuật toán:** chỉ còn tinh chỉnh: lý do trả $V$ và lý do cần ngân sách nằm ở `2-08` nhưng viết gọn quá (G3).

## Câu hỏi cho tác giả

1. **Chệch–phương sai (lần hai).** Ghi chú vẫn chưa có ý này cho quy hoạch động. Tác giả có đồng ý thêm vào Nhận xét 04.9 câu "Không lấy mẫu nên không có phương sai; chệch chỉ do dừng sớm, không quá $\varepsilon$ khi đạt ngưỡng" không? Nếu đồng ý, `L04-2-10` dùng đúng ô của hàng "Khi $\gamma\to1$" đang thừa (G2).
2. **Ký hiệu nội dòng trong bảng.** Trần "≤ 4 ký hiệu nội dòng" có tính ký hiệu ở tiêu đề cột và ô bảng không? `2-07` có 5 ký hiệu ở tiêu đề cột cộng 2 ở dòng cuối; `2-10` có khoảng 9.
   - Nếu có tính: `2-10` sửa được trong luật theo G2.
   - `2-07` sửa được bằng tiêu đề cột bằng chữ ("lượt | bảng | quét | phần dư | chặn | kiểm dừng"), nhưng sẽ sát trần 40 âm tiết.
3. **Mệnh đề 04.3(a).** Mạch 4 hoặc mạch 5 của deck có dẫn tới tính đơn điệu của $T_\pi$ không? Câu trả lời quyết định nên bỏ (a) hay thêm chỗ dùng cho nó (G5).
4. **Điều kiện "lặp lợi hơn giải hệ"** (lần ba). Câu hỏi về điều kiện số lượt dưới $\tfrac{2n}{3m}$ vẫn chưa có trả lời, và ghi chú vẫn chưa có dòng này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ `2-02`, `2-04`, `2-05`, nhưng trang mở mạch `2-01` chưa nêu lý do "không giải hệ". |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, listing và vết chạy khớp nhau và có lý do, còn nhãn phần dư ở `2-05`, điểm dừng ở `2-07` và các dòng của `2-08` phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự đúng NT-RL-14 và mọi chỗ chuyển có lý do, nhưng bước 8 vẫn thiếu chệch–phương sai và (a) không có chỗ dùng. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình tính co, hình sai số và hình số lượt đã tự mang số, còn hình `2-05` đọc lệch với vết chạy. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có số hạng mang nhãn và dòng thay số, còn `2-05` gán phần dư cho nhầm bảng và $p(\mathrm M\mid\cdot)$ dễ đọc sai. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: tính co, chặn phần dư, hội tụ $\gamma^k$ và số lượt đều có trực giác trên xe đua và dòng chứng minh; chỉ còn tinh chỉnh bước $v_\pi=T_\pi v_\pi$. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing có chú thích gắn tính chất, và ngưỡng $(1-\gamma)\varepsilon$ có ngay ở Đầu vào; chỉ còn cách viết ở `2-08` cần làm rõ. |
