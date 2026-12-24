# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lặp chính sách", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 16 trang (L04-4-00, L04-4-15, L04-4-01, L04-4-02, L04-4-04, L04-4-03, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Lặp chính sách", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Rà soát storyboard mạch 4 "Lặp chính sách" (Bài 04, `L04-4-00`–`L04-4-15`)

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Mạch đã có cách tính giá trị của một chính sách cho trước. Giờ mạch cần tìm chính sách tối ưu mà không phải thử hết các chính sách (`L04-4-01`). Trên xe đua, đổi sang chậm một bước ở Mát làm lợi tức tăng từ $-\tfrac23$ lên $\tfrac23$ (`L04-4-02`). CartPole rời rạc hóa có $2^{324}$ chính sách nên không liệt kê được (`L04-4-03`). Mạch dựng lặp chính sách, cho thấy nó dừng ở một chính sách ổn định và chính sách đó tối ưu, rồi kết luận phương trình tối ưu có nghiệm (`L04-4-10`–`L04-4-12`).

Những chỗ sinh viên không kể lại được:
- **Vì sao phải chứng minh "phương trình tối ưu có nghiệm"**: không rút ra được từ trang chiếu (`L04-4-01`). Dòng "Nhắc lại: tham lam theo nghiệm của phương trình tối ưu là tối ưu" coi như nghiệm đã có. Không trang nào nói Bài 03 chỉ kiểm được một ứng viên cho sẵn, rằng phương trình có $\max$ nên không giải như hệ tuyến tính, hay rằng sự tồn tại nghiệm chưa được chứng minh. Vì vậy kết luận (c) ở `L04-4-11` hiện ra như một món quà, không như đích của mạch.
- **Vì sao "không liệt kê"**: ở `L04-4-01` không rút ra được từ trang chiếu. Con số $2^{324}$ chỉ xuất hiện ở `L04-4-03`, và trang này không nói một lần liệt kê tốn một lần giải hệ cỡ $n^3$.

### 2. Các phương pháp và thuật toán

**a) Giá trị nhìn trước và cải thiện tham lam** (`L04-4-02`, `L04-4-04`)
- *Ý tưởng:* thử làm hành động $a$ một bước, sau đó lấy bảng $V$ làm giá trị của phần còn lại, rồi chọn hành động cho tổng lớn nhất.
- *Bằng lời:* ở mỗi trạng thái, với mỗi hành động, lấy trung bình theo các kết quả có thể của (thưởng bước đầu cộng giá trị chiết khấu của trạng thái kế). Sau đó chọn hành động có số lớn nhất. Trên xe đua, chậm thắng ở cả Mát và Nóng, nên chính sách mới là luôn chậm.
- *Vì sao giải được vấn đề:* `L04-4-05` cho biết giá trị không giảm khi giả thiết của định lý thỏa. Nhưng việc **chính sách tham lam luôn thỏa giả thiết đó** (vì $\max_a Q\ge Q(s,\pi(s))=v_\pi(s)$) không rút ra được từ trang chiếu (`L04-4-04`, `L04-4-05`, `L04-4-07`). Sinh viên phải tự nối phép "chọn lớn nhất" với vế trái $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)$.
- *Khác phương pháp trước:* đánh giá lặp (mạch 2–3) chỉ tính $v_\pi$. Ở đây giá trị đó được dùng để đổi hành động.
- Ô $Q_V(\mathrm N,\mathrm{ch})=-\tfrac53$: không rút ra được từ trang chiếu (`L04-4-04`). Trang không có đường tính cho nhánh chia đôi Mát/Nóng.

**b) Định lý cải thiện chính sách** (`L04-4-05`, `L04-4-06`), là tính chất chứ không phải thuật toán
- *Kể được:* nếu chính sách mới không kém chính sách cũ ở mọi trạng thái theo phép đo bên trái, thì giá trị thật của nó không kém. Chứng minh viết hiệu giá trị thành một ma trận không âm nhân với $d\ge0$.
- *Không kể được:* vế trái của giả thiết nghĩa là gì. Rằng đó là "theo $\pi'$ một bước rồi theo $\pi$", rằng "đổi một bước không giảm thì đổi mãi cũng không giảm": không rút ra được từ trang chiếu (`L04-4-05`).

**c) LẶP-CHÍNH-SÁCH** (`L04-4-07`–`L04-4-13`)
- *Ý tưởng:* xen kẽ đánh giá chính sách hiện có và cải thiện tham lam cho tới khi chính sách không đổi.
- *Bằng lời:* bắt đầu từ một chính sách tất định. Giải hệ để có giá trị của nó. Ở mỗi trạng thái, tính giá trị nhìn trước của mọi hành động. Giữ hành động cũ nếu nó đã lớn nhất, nếu không thì đổi sang một hành động lớn nhất. Nếu không trạng thái nào đổi, trả chính sách với nhãn "ổn định". Hết ngân sách vòng thì trả chính sách vừa đánh giá với nhãn "chưa chứng nhận". Trên xe đua: luôn nhanh → luôn chậm → $\pi_1$, dừng sau ba lần đánh giá (`L04-4-08`).
- *Vì sao giải được:* mỗi vòng không làm giá trị giảm (`L04-4-05`). Thuật toán dừng sau hữu hạn vòng (`L04-4-10`). Chính sách ổn định là tối ưu (`L04-4-11`).
  - **Vì sao nó dừng**, tức mỗi vòng chưa dừng tăng chặt giá trị ở ít nhất một trạng thái nên không chính sách nào gặp lại: không rút ra được từ trang chiếu (`L04-4-10` chỉ có kết luận). Dòng "bỏ quy tắc phá hòa, vòng lặp có thể không dừng" không có lý do hay ví dụ.
  - **Thứ tự chứng minh tồn tại** (`L04-4-12`): dòng (1), (2) đọc như thể đã có sẵn một $\pi$ ổn định, còn dòng (3) mới nói luôn tới được một chính sách ổn định. Sinh viên dễ thấy đây là lập luận vòng quanh.
- *Khác phương pháp trước:* khác liệt kê là chỉ đánh giá các chính sách trên một dãy có giá trị tăng (nhận ra được từ hình `L04-4-10`). Khác đánh giá lặp là có thêm bước đổi chính sách.
  - Vì sao `ĐÁNH-GIÁ` quay lại giải hệ dù mở đầu chê giải hệ đắt: chỉ đoán được qua `L04-4-09` dòng 2.
  - **Chi phí mỗi vòng** ($\tfrac23n^3$ cộng $O(n^2m)$): không rút ra được từ trang chiếu (`L04-4-13` chỉ có số vòng).

### 3. Các công thức chính

- **$Q_V(s,a)$** (`L04-4-04`): (1) $r$ là thưởng bước đầu của $a$. (2) $\gamma V(s')$ là giá trị phần còn lại, đọc từ bảng, chiết khấu một lần. $\sum p$ lấy trung bình theo kết quả: không có chú giải nhưng đã biết từ Bài 03. Liên hệ $Q_{v_\pi}=q_\pi$: không rút ra được từ trang chiếu (`L04-4-04`). Dòng thay số $Q_V(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot(-\tfrac23)$ có trong §1.7 của storyboard chung nhưng **không có trên mặt trang** `L04-4-04`. Nó chỉ đọc được từ cây `L04-4-02` nếu hình ghi phép tính, mà mô tả hình không hứa điều đó.
- **Định lý cải thiện** (`L04-4-05`):
  - $v_{\pi'}-v_\pi$ đo lợi thật khi đổi hẳn chính sách.
  - $T_{\pi'}v_\pi-v_\pi$ đo lợi khi đổi một bước: không rút ra được từ trang chiếu.
  - $(\tfrac43;\tfrac{25}3)$ không có đường tính (`L04-4-05`).
  - Ở dòng "$\tfrac{11}4<\tfrac72$", trang không nói số nào so với số nào. Sinh viên phải đoán đó là $Q(\mathrm M,\mathrm{ch})$ so với $v_{\pi_1}(\mathrm M)$, và giá trị giảm tới đâu.
- **Chuỗi Neumann** (`L04-4-06`):
  - "mọi số hạng không âm" kể được.
  - $\gamma^kP_{\pi'}^kd$ đo gì (lợi một bước, gặp lại sau $k$ bước, chiết khấu $\gamma^k$): không rút ra được từ trang chiếu.
  - Dòng nào cần $\gamma<1$: không rút ra được từ trang chiếu. Ý này nằm ở ghi chú diễn giả.
- **Ổn định ⇒ phương trình tối ưu** (`L04-4-11`): vế trái là "hành động đang chọn đạt cực đại", vế phải là phương trình tối ưu. Kể được. Phần (c) trông như suy ra từ giả thiết "$\pi$ ổn định", còn sự tồn tại của một $\pi$ ổn định thì trang không nhắc. Nó nằm ở `L04-4-12` dòng (3), là dòng cuối.

---

## Kiểm trình tự NT-RL-14 (bài toán 2)

| Bước | Yêu cầu | Trang | Nhận xét |
|---|---|---|---|
| 1 bài toán | đầu vào, đầu ra, giới hạn Bài 03 | `L04-4-01` | Thiếu giới hạn (phương trình phi tuyến, chỉ kiểm ứng viên, chưa có tồn tại). "Nhắc lại" coi nghiệm như đã có. |
| 2 ví dụ | ví dụ chung | `L04-4-02` | Đúng. Thiếu câu nối sang định lý ("đổi một bước chưa nói gì về đổi mọi bước"). |
| 3 ứng dụng có nguồn | thực tế, có nguồn | `L04-4-03` | Nguồn chỉ ở ghi chú diễn giả. CartPole là bài thực hành, không phải ứng dụng thực tế. |
| 4 tính chất | trước ý tưởng | `L04-4-05`, `-06` | **Lệch:** đứng sau ý tưởng `L04-4-04`. |
| 5 ý tưởng + cập nhật tính tay | sau tính chất | `L04-4-04` | **Lệch:** đứng trước tính chất. Bảng có số nhưng không có dòng thay số. |
| 6 listing → chạy tay | ngay sau | `L04-4-07` → `-08` | Đúng. Mỗi lượt bấm ứng một hàm con. |
| 7 cài đặt | không mã | `L04-4-09` | Đúng. |
| 8 hội tụ, chi phí | điểm dừng, điều kiện, chi phí | `L04-4-10`–`-13` | Mệnh đề dừng thiếu ý tưởng chứng minh. **Thiếu chi phí mỗi vòng.** |
| 9 cải tiến | mạch 5 | ngoài mạch | Mạch 4 có `L04-4-15` mở bằng bài tập, nhưng chưa có trang/câu nêu giới hạn bằng số ("vòng 2 cần 9 lượt…"). Ý đó ở liên kết 4 → 5 của storyboard chung, cần lên trang đầu mạch 5. |
| 10 câu hỏi, bài tập | "Câu hỏi:", "Bài tập:" | `L04-4-14`, `-15` | Đúng. Lời giải của bài tập không lên trang. Bài tổng hợp ở mạch 5, đúng luật. |

## Ranh giới với Bài 02–03, giả thiết, sự tồn tại

- **Không định nghĩa lại:** đạt. $Q_V$ là đối tượng mới (cho bảng $V$ bất kỳ), không trùng $q_\pi$. Nhưng nên có một dòng "Nhắc lại: $Q_{v_\pi}=q_\pi$" để sinh viên không tưởng đây là khái niệm khác (`L04-4-04`).
- **Giả thiết:**
  - `L04-4-05` và `L04-4-11` có "MDP hữu hạn, $\gamma<1$", đúng.
  - `L04-4-10` thiếu "MDP hữu hạn" và "$I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$" (Mệnh đề 04.17 của ghi chú). Thiếu điều kiện sau thì thuật toán có thể trả "chưa chứng nhận" trước khi dừng.
  - `L04-4-07` ghi "mô hình". Nên ghi "hàm động lực $p$", đúng thuật ngữ đã định nghĩa.
- **Không giả thiết trước $v_*$ tồn tại (theo nghĩa đạt được, tức có nghiệm hay có chính sách tối ưu):**
  - `L04-4-01`: "tham lam theo nghiệm của phương trình tối ưu" và "Cần tìm chính sách tối ưu" ngầm giả thiết có nghiệm và có chính sách tối ưu.
  - `L04-4-11` (c) và `L04-4-12` đặt bước "tồn tại chính sách ổn định" ở cuối, nên đọc như lập luận vòng quanh.
  - Bản thân các bước toán (`L04-4-05`, `-06`, `-10`) không dùng $v_*$. Chuỗi đúng, chỉ cách trình bày gây hiểu lầm.

---

## Góp ý theo trang

**`L04-4-01` Bài toán.** Viết lại để mặt trang tự nói mạch cần làm gì và vì sao (ước ≈ 38/40 âm tiết):
- câu nối: "Đánh giá chưa chỉ ra chính sách tốt hơn."
- "Tìm $\tC\pi$ với $\tD{v_\pi}=\tD{v_*}$ ở mọi trạng thái, không liệt kê."
- "**Nhắc lại:** nếu $\tD V$ thỏa phương trình tối ưu thì $\tD V=\tD{v_*}$, tham lam theo $\tD V$ tối ưu."
- "**Lưu ý:** phương trình có $\max$; Bài 03 chỉ kiểm một ứng viên, chưa chứng minh có nghiệm."

Dòng cuối đặt đích thứ hai của mạch (tồn tại) và nối thẳng tới `L04-4-11` (c).

**`L04-4-02` Ví dụ.**
- Hình `lookahead-switch-deck.svg` nên ghi phép tính trên từng nhánh:
  - nhánh chậm: "$1+\tfrac12\cdot(-\tfrac23)=\tfrac23$";
  - nhánh nhanh: "$2+\tfrac12(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10))=-\tfrac23$";
  - dưới các lá: thẻ "từ đây: luôn nhanh".
- Thêm một dòng hiện dần: "Chưa biết: đổi ở mọi bước có còn tốt hơn." Dòng này là cầu sang định lý.
- Rút câu cuối thành "Chậm một bước ở Mát: $-\tfrac23\to\tfrac23$." để giữ trần 30.

**`L04-4-03` Ứng dụng.**
- Thêm dòng `nguồn:` trên mặt trang (notebook thực hành Bài 04, mục 6.6–8; Tình huống 04.1).
- Ô "Mốc" ghi rõ "theo dấu góc: 43,6 bước". Nếu không, "mốc" là chữ phải đoán.
- Nên có hình nhỏ: xe, cột, góc $\theta$, và lưới chia "$3\cdot3\cdot6\cdot6=324$ ô". Sinh viên chưa biết CartPole nhìn thế nào.
- Ứng dụng thực tế đúng nghĩa của bài toán điều khiển (chính sách bảo trì mặt đường Arizona, Golabi và cộng sự 1982; thay động cơ xe buýt, Rust 1987) đang nằm ở `L04-1-07` dưới nhãn bài toán 1. Xem mục Câu hỏi cho tác giả.

**Đổi chỗ `L04-4-04` ↔ `L04-4-05`/`-06` để đúng thứ tự tính chất → ý tưởng.** Không thêm trang.
- **Trang tính chất (vị trí `L04-4-04` mới): Định lý cải thiện chính sách.** Viết giả thiết bằng $q_\pi$, đã có từ Bài 03: $\sum_a\pi'(a\mid s)\,q_\pi(s,a)\ge v_\pi(s)$. Nhờ vậy trang không cần $Q_V$.
  - display 2: "chặt tại $s$ ⇒ $v_{\pi'}(s)>v_\pi(s)$". Câu này cần cho phần dừng hữu hạn, hiện không có trên trang nào.
  - "**Diễn giải:** vế trái: theo $\pi'$ một bước, sau đó theo $\pi$."
  - "**Ý nghĩa:** chỉ đổi Mát sang chậm ($\pi_2$): $(2;-10)\ge(-\tfrac23;-10)$." Đây chính là phép đổi của `L04-4-02`, và $v_{\pi_2}$ đã có ở bảng bốn chính sách của mạch 1. Ước ≈ 32/40.
- **Trang ý tưởng chứng minh (`L04-4-06` → vị trí `-05`).**
  - Giữ ba dòng. Mục 2 thêm "hội tụ vì $\gamma<1$". Hiện trên trang không thấy chỗ dùng giả thiết này.
  - Thêm hình cột chồng cho $\pi=\pi_{\mathrm{nh}}$, $\pi'=\pi_2$. Ở Mát: $d=\tfrac43$, rồi $\tfrac23,\tfrac13,\tfrac16,\dots$ cộng dồn tới $\tfrac83=v_{\pi_2}(\mathrm M)-v_{\pi_{\mathrm{nh}}}(\mathrm M)$. Ở Nóng mọi đoạn bằng 0. Chú thích "lợi một bước, nhận lại mỗi lần về Mát, chiết khấu $\tfrac12$". Hình biến chuỗi Neumann thành một phép cộng nhìn thấy được.
  - Chuyển phản ví dụ từ trang định lý về đây: "**Lưu ý:** từ $\pi_1$, chậm ở Mát cho $d(\mathrm M)=\tfrac{11}4-\tfrac72<0$; giá trị giảm về $(2;2)$, cả ở Nóng." Sinh viên thấy đúng dòng nào của chứng minh gãy.
  - Có hình thì trần 40. Rút ba mục `ol` còn mỗi mục khoảng 6 âm tiết là vừa.
- **Trang ý tưởng (vị trí `-06` mới): tham lam theo giá trị nhìn trước.**
  - Giữ định nghĩa $Q_V$ và chú giải. Thêm "**Nhắc lại:** $Q_{v_\pi}=q_\pi$."
  - Bảng thêm cột $V(s)$ và viền ô của hành động đang chọn (nhanh). Sinh viên thấy cột nhanh bằng $V$.
  - "**Trực quan.** $\max_aQ\ge Q(s,\pi(s))=V(s)$: giả thiết của định lý thỏa ở mọi trạng thái; chọn lớn nhất: luôn chậm." Đây là mắt xích tính chất → thuật toán đang thiếu.
  - Display 2 (hiện dần) là dòng thay số Nóng: $Q_V(\mathrm N,\mathrm{ch})=\tA1+\tB{\tfrac12}(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10))=-\tfrac53$.
  - Một dòng kết quả: "định lý: $\ge(\tfrac43;\tfrac{25}3)$; thật: $(\tfrac83;12)$".

**`L04-4-07` Listing.**
- Chú thích trong `pre` (không tính âm tiết):
  - dòng `CẢI-THIỆN-THAM-LAM`: "▷ thỏa giả thiết định lý cải thiện";
  - dòng `giữ khi hòa`: "▷ để mỗi vòng tăng chặt";
  - dòng kiểm dừng: "▷ π ổn định".
  - Mỗi dòng listing gắn với một tính chất đã nêu hoặc sẽ nêu.
- Đổi "mô hình" thành "hàm động lực $p$".
- Có thể thay câu nối bằng một dải hình $\pi^{(0)}\xrightarrow{\text{đánh giá}}v\xrightarrow{\text{cải thiện}}\pi^{(1)}\to\cdots\to$ "ổn định". Nhãn ≤ 5 âm tiết, không tính.

**`L04-4-08` Chạy tay.**
- In đậm số lớn nhất trong mỗi cặp $Q_V$, như ở trang ý tưởng. Sinh viên thấy vì sao cột $\pi'$ ra như vậy. Ví dụ vòng 2 Mát: $(2;\mathbf3)$, hành động đang chọn cho 2, nên đổi.
- "**Nhắc lại:**" thêm "$V$: giá trị bốn chính sách ở mở đầu". Khi đó cột $V$ không còn là số rơi từ trên xuống.

**`L04-4-09` Cài đặt.**
- Dòng 2 thêm "và không còn bảo đảm dừng" (Nhận xét 04.19).
- Dòng 3 thêm lý do: "vì $\pi'$ chưa được đánh giá".
- Có thể thêm mục 4: "$V=0$ ở trạng thái kết thúc; tính cả bảng $Q_V$ cỡ $n\times m$ một lần."

**`L04-4-10` Hội tụ: dừng hữu hạn.**
- Giả thiết thêm "MDP hữu hạn" và "$I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$".
- Kết luận thêm "các vòng có chính sách đôi một khác nhau". Đây là lõi của phép đếm.
- Trên hình, gắn nhãn mũi tên: vòng 1 "đổi Mát, Nóng", vòng 2 "đổi Mát". Chấm $\pi_2$ có nhãn.
- Lý do dừng đưa về `L04-4-12` (xem dưới).

**`L04-4-11` Ổn định là tối ưu.**
- (c) viết "theo mệnh đề dừng hữu hạn, luôn có chính sách ổn định; nên phương trình tối ưu có nghiệm, duy nhất, là $v_*$; có chính sách tất định tối ưu."
- "**Ý nghĩa:**" kèm dòng thay số từ vòng 3: "$\max(\tfrac{11}4,\tfrac72)=\tfrac72$, $\max(\tfrac52,-10)=\tfrac52$: $v_{\pi_1}$ thỏa phương trình tối ưu."

**`L04-4-12` Ý tưởng chứng minh.** Đổi tiêu đề thành "Ý tưởng chứng minh: dừng hữu hạn và tồn tại chính sách tối ưu", và đổi thứ tự cho chuỗi đi một chiều (ước ≈ 42/50):
1. "$\mathcal A(s)$ khác rỗng: có $\pi^{(0)}$. Giữ khi hòa: vòng chưa dừng tăng chặt $v$ ở một trạng thái; không chính sách nào gặp lại; hữu hạn chính sách, nên tới một $\pi$ ổn định."
2. "Ổn định: $\max_aQ_{v_\pi}=Q_{v_\pi}(s,\pi(s))=v_\pi(s)$: phương trình tối ưu."
3. "Định lý chứng nhận của Bài 03: $v_\pi=v_*$, $\pi$ tối ưu."

Nếu thêm hình chuỗi năm ô ($\pi^{(0)}$ → $\pi$ ổn định → phương trình tối ưu → $v_\pi=v_*$ → tồn tại), trần còn 40 nên phải rút chữ ở mục 1.

**`L04-4-13` Hội tụ và chi phí.** Thêm dòng chi phí (bước 8): "Mỗi vòng: giải hệ $\tfrac23n^3$, cải thiện $O(n^2m)$; sáu vòng ≈ $1{,}4\cdot10^8$ phép tính, thay cho $2^{324}$ hệ." (ước 24 + 14 = 38/40.)

**`L04-4-15` Bài tập.** Câu (c) ghi "từ chính sách tham lam ở (a)", đúng như Bài tập 04.4. Listing nhận chính sách **tất định**, mà chọn đều là ngẫu nhiên.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- `L04-4-01`: thiếu giới hạn Bài 03 để lại (phương trình phi tuyến, chỉ kiểm ứng viên, chưa có tồn tại), nên đích thứ hai của mạch không hiện ra.
- `L04-4-01`: lý do "không liệt kê" đến muộn, ở `-03`.

**Hiểu trực quan thuật toán**
- `L04-4-04`/`-05`/`-07`: thiếu mắt xích "chính sách tham lam thỏa giả thiết của định lý".
- `L04-4-10`: không có lý do dừng.
- `L04-4-05`: vế trái của giả thiết chưa có nghĩa bằng lời.

**Mạch dẫn dắt**
- `L04-4-04` → `L04-4-05`: **lệch NT-RL-14**, ý tưởng đứng trước tính chất.
- `L04-4-02` → `L04-4-04`: chuyển thiếu lý do, không nói vì sao phép đổi một bước cần một định lý.
- `L04-4-11`/`-12`: chuỗi tồn tại đặt bước "có chính sách ổn định" ở cuối, đọc như vòng quanh.
- `L04-4-01`: cách viết "nghiệm của phương trình tối ưu" giả thiết trước điều mạch sẽ chứng minh.
- `L04-4-13`: bước 8 thiếu chi phí mỗi vòng.

**Trực quan hóa**
- `L04-4-06`: chứng minh Neumann chỉ có chữ.
- `L04-4-12`: chuỗi tồn tại chỉ có chữ.
- `L04-4-02`: cây chưa hứa ghi phép tính.
- `L04-4-03`: không có hình CartPole.

**Liên kết ví dụ–toán**
- `L04-4-04`: thiếu dòng thay số mà §1.7 đã hứa; ô Nóng không có đường tính.
- `L04-4-05`: $(\tfrac43;\tfrac{25}3)$ và "$\tfrac{11}4<\tfrac72$" không có đường tính.
- `L04-4-06`: $\gamma^kP^kd$ chưa có nghĩa trên ví dụ.

**Cân bằng trực giác–chứng minh**
- `L04-4-10`: mệnh đề dừng hữu hạn, một kết quả chính, không có ý tưởng chứng minh trên trang nào. `L04-4-12` hiện chỉ có "hữu hạn chính sách: luôn tới".

**Từ lý thuyết đến thuật toán**
- `L04-4-07`: bước `CẢI-THIỆN-THAM-LAM` không gắn rõ với định lý cải thiện.
- `L04-4-07`: bước `ĐÁNH-GIÁ` (giải hệ chính xác) chỉ được biện minh gián tiếp ở `-09`.

## Câu hỏi cho tác giả

1. **Ví dụ phá hòa không dừng** (`L04-4-10`): ghi chú dùng xe đua trừ $c=\tfrac{25}2$ vào mọi thưởng. Đó là một cách tham số hóa thứ hai của ví dụ chung (TB25). Có cho phép một dòng kết quả trên mặt trang, "trừ $\tfrac{25}2$ mọi thưởng: Nóng hòa; đổi khi hòa cho $\pi_1\to$ luôn nhanh $\to\pi_1\to\cdots$", không? Nếu không, "Lưu ý" ở `L04-4-10` vẫn là một khẳng định không có chỗ dựa trên trang. Điểm này không tính vào điểm.
2. **Ứng dụng thực tế của bài toán 2:** các ứng dụng có nguồn và là bài toán điều khiển (Golabi 1982, Rust 1987) nằm ở `L04-1-07` dưới nhãn bài toán 1, còn `L04-4-03` dùng bài thực hành. Có muốn ghi nhãn lại `L04-1-07` cho cả hai bài toán (sửa ở mạch 1, ngoài phạm vi mạch này) không? Điểm này không tính vào điểm của mạch 4.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (không liệt kê $2^{324}$), nhưng đích "phương trình tối ưu có nghiệm" phải dựa vào kiến thức ngoài trang vì `L04-4-01` không nêu giới hạn của Bài 03. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước khớp listing và chạy tay, nhưng mắt xích "tham lam thỏa giả thiết định lý" và lý do dừng (`L04-4-07`, `-10`) không có trên trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: lệch NT-RL-14 (ý tưởng trước tính chất); chỗ chuyển `-02`→`-04` thiếu lý do; chuỗi tồn tại `-11`/`-12` đặt ngược thứ tự. |
| Trực quan hóa | 8 | Mốc 8: cây nhìn trước, đường đi trên mặt phẳng giá trị và cột CartPole mang ý chính, nhưng chứng minh Neumann (`-06`) và chuỗi tồn tại (`-12`) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: $Q_V$ có bảng số nhưng thiếu dòng thay số (`-04`); $d=(\tfrac43;\tfrac{25}3)$ và số hạng $\gamma^kP^kd$ chưa có nghĩa trên ví dụ (`-05`, `-06`). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý cải thiện và định lý ổn định có cả trực giác lẫn ý tưởng chứng minh; mệnh đề dừng hữu hạn (`-10`) thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: thấy định lý sinh ra lặp chính sách, quy tắc phá hòa gắn với phần dừng, nhưng bước `CẢI-THIỆN-THAM-LAM` của listing chưa gắn rõ với giả thiết của định lý cải thiện. |
