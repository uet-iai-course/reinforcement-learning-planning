# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 17 trang (L04-5-00, L04-5-14, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-4-12, L04-5-07, L04-6-03, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Lặp giá trị và các biến thể", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo storyboard mạch 5 "Lặp giá trị và các biến thể" (L04-5-00 … L04-5-14)

Tôi đã đọc `storyboard-mach.md` (mạch 5), `storyboard-chung.md` (mục 1–2) và `ghi-chu.md` (mục 4–5, Bài tập 04.5–04.6). Mục 4 (bảng số đếm) không có trong thư mục làm việc. Vì vậy mọi số âm tiết dưới đây là ước lượng của tôi, ghi "(ước)", và cần đo lại bằng `deck_lint.py`. Tôi đã tính lại mọi số trên mặt trang của mạch: vết chạy L04-5-05, $T_*V$ ở L04-5-02, 9 lượt và 13 lượt, lời giải Bài tập 04.6. Tất cả khớp ghi chú.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Ở vòng 2 của lặp chính sách, đánh giá luôn chậm cần 9 lượt mới xuống dưới sai số 0,01. Nhưng chính sách tham lam theo bảng đã là $\pi_1$ ngay sau lượt 1 (hình L04-5-01), nên tám lượt sau chỉ làm bảng chính xác hơn mà không đổi quyết định. Mạch này đi theo các bước sau:
- cải thiện ngay trong từng lượt quét bằng phép cực đại (toán tử $T_*$);
- chứng minh $T_*$ co, để lặp giá trị hội tụ về $v_*$ và có phép dừng có bảo đảm;
- so sánh với lặp chính sách, rồi đặt cả hai vào khung lặp chính sách tổng quát;
- cuối cùng bỏ cả yêu cầu quét đủ mọi trạng thái (bất đồng bộ), miễn mỗi trạng thái được cập nhật vô hạn lần.

Chỗ kẹt:
- "9 lượt để đánh giá" là của cách đánh giá nào? L04-5-07 ghi một vòng lặp chính sách là "giải hệ $\tfrac23n^3$". Như vậy lặp chính sách đã học không quét lượt nào. **Không rút ra được từ trang chiếu (L04-5-01, L04-5-07).**
- Vì sao cập nhật từng ô lại giúp được, khi $n$ bước $O(nm)$ cũng bằng một lượt: **không rút ra được từ trang chiếu (L04-5-09).**

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 … L04-5-07)
- *Ý tưởng:* trong mỗi lượt quét, lấy cực đại theo hành động thay cho kỳ vọng theo một chính sách cố định.
- *Các bước:*
  - Từ bảng hiện có, tính giá trị nhìn trước của mọi cặp trạng thái–hành động.
  - Ở mỗi trạng thái, giữ giá trị lớn nhất làm bảng mới và ghi lại hành động đạt nó (hòa thì lấy chỉ số nhỏ nhất).
  - Đo thay đổi lớn nhất giữa bảng mới và bảng cũ.
  - Nếu thay đổi không vượt ngưỡng: trả bảng, chính sách tham lam, phần dư, số lượt, nhãn "đạt ngưỡng". Nếu hết ngân sách: trả với nhãn chưa đạt. Không thì thay bảng và quét tiếp.
- *Vì sao giải được:* $T_*$ co với hệ số $\gamma$ (L04-5-03). Từ mọi bảng đầu, khoảng cách tới $v_*$ giảm ít nhất $\gamma$ lần mỗi lượt (L04-5-06 b). Phần dư đo được chặn sai số (L04-5-06 c), nên dừng theo phần dư là có bảo đảm.
- *Khác phương pháp trước:* so với đánh giá lặp, chỉ dòng quét đổi. So với lặp chính sách, không giải hệ và không chờ đánh giá xong.
- *Chỗ kẹt:*
  - Dòng cũ của đánh giá lặp không có trên L04-5-04. "Chỉ dòng quét đổi" phải nhớ từ mạch 2.
  - Chọn $\eta$ thế nào để sai số $\le\varepsilon$: $\varepsilon$ chỉ hiện ở L04-5-07, và $\eta=(1-\gamma)\varepsilon$ không có trên trang. **Không rút ra được (L04-5-04, L04-5-06).**
  - Lượt 1 của lặp giá trị cho đúng bảng $(\tfrac23;-\tfrac53)$ như lượt 1 đánh giá luôn chậm; hai cách chỉ tách nhau từ lượt 2 ($\tfrac43$ so với $\tfrac74$ ở Mát). Trang không chỉ ra chỗ này, nên tôi không thấy "cải thiện ngay" khác gì trên số. **Không rút ra được (L04-5-01, L04-5-05).**
  - "Từ $k=2$, sai số giảm một nửa": bảng chỉ có cột $\Delta_*$, không có sai số. $v_*$ của xe đua với $\gamma=\tfrac12$ không có trên trang nào của mạch. **Không rút ra được (L04-5-05).**

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* mọi quy trình xen kẽ đánh giá và cải thiện thuộc một khung; các thuật toán khác nhau ở lượng đánh giá trước mỗi lần cải thiện.
- *Các bước:* giữ một cặp chính sách–bảng; đánh giá kéo bảng về gần giá trị của chính sách; cải thiện đặt chính sách tham lam theo bảng; lặp lại.
- *Chỗ kẹt:*
  - Vì sao lặp giá trị đứng ở điểm "một lượt", khi listing của nó không có chính sách nào được đánh giá: **không rút ra được (L04-5-08).**
  - "$\ell$ lượt, lặp chính sách cải biên" chỉ là nhãn hình; $\ell$ và thuật toán này làm gì không được nói: **không rút ra được (L04-5-08).**
  - Khung có bảo đảm gì: **không rút ra được (L04-5-08).**
- *Khác:* đây là khung, không phải thuật toán mới.

**Quy hoạch động bất đồng bộ** (L04-5-09, L04-5-10)
- *Ý tưởng:* mỗi bước chỉ cập nhật một trạng thái do lịch chọn.
- *Các bước:* ở bước $t$, lịch chọn một trạng thái; tính toán tử tại trạng thái đó từ bảng hiện thời và ghi vào ô đó; các ô khác giữ nguyên.
- *Vì sao hội tụ:* L04-5-10 nói: nếu mỗi trạng thái được chọn vô hạn lần thì bảng hội tụ. Vì sao điều kiện đó đủ: **không rút ra được (L04-5-10).**
- *Chỗ kẹt:*
  - $T$ ở L04-5-09 là toán tử nào: phải đợi L04-5-10 mới biết.
  - $\sigma_t$ là "trạng thái lịch chọn ở bước $t$": tôi đoán được, trang không ghi.
  - Lịch chỉ chọn Mát cho $\tfrac83$: số $\tfrac83$ từ đâu ra, **không rút ra được (L04-5-10).**
- *Khác:* lặp giá trị cập nhật cả bảng từ bảng cũ; ở đây mỗi bước một ô.

**Lặp chính sách** chỉ dùng lại: ở dòng so sánh L04-5-07 và ở bài tổng hợp. Bảng lời giải L04-5-14 đủ để tôi kể lại một vòng: đánh giá, nhìn trước, cải thiện, dừng khi ổn định.

### 3. Các công thức chính

- **L04-5-01** $V(\mathrm M)\leftarrow\max\{Q_V(\mathrm M,\mathrm{ch}),Q_V(\mathrm M,\mathrm{nh})\}$: lấy hai giá trị nhìn trước của hai hành động ở Mát và giữ cái lớn hơn làm giá trị mới. Trang không ghi bảng $V$ nào (tôi đoán là $v_{\pi_{\mathrm{nh}}}$ qua hình). **Không rút ra được (L04-5-01).**
- **L04-5-02** $(T_*V)(s)=\max_aQ_V(s,a)$: (1) chọn hành động tốt nhất ở bước đầu; (2) phần còn lại tin vào bảng. Kết quả là một bảng mới. $\Delta_*(V)$ là thay đổi lớn nhất khi áp $T_*$ một lần. Dòng thay số $(\tfrac23;-\tfrac53)$ kiểm được.
  - "$V=T_*V$" là phương trình tối ưu. Trang không nói $v_*$ thỏa phương trình này hay điều đó đã được chứng minh ở đâu. **Không rút ra được (L04-5-02, L04-5-06).**
- **L04-5-03**, ba dòng chứng minh:
  - (1) Hai cực đại cách nhau không quá chênh lệch lớn nhất theo từng hành động. Hình cho thấy điều này, nhưng lý do ("từ $\max f$ đi xuống theo đoạn tại $a^\star$ gặp $g(a^\star)\le\max g$") không có. Tôi phải đoán.
  - (2) Hai giá trị nhìn trước chênh không quá $\gamma$ lần chênh lớn nhất giữa hai bảng. "Thưởng triệt tiêu" giải thích phần thưởng biến mất; vì sao phần còn lại không vượt $\gamma\lVert U-V\rVert$ (các xác suất cộng lại không quá 1): **không rút ra được.**
  - (3) Ghép (1), (2) với $f,g$ nào: không ghi.
  - Cả trang không có dòng thay số.
- **L04-5-06**
  - (b): sai số sau $k$ lượt không quá $\gamma^k$ lần sai số đầu.
  - (c): sai số của một bảng bất kỳ không quá phần dư chia $1-\gamma$. Phần dư đo được ngay, nên dùng làm phép dừng.
  - Thay số: 4,83 tìm được nếu nhìn sang cột $\Delta_*$ của L04-5-05 ($2\cdot\tfrac{29}{12}$). 4,17 cần $v_*=(\tfrac72;\tfrac52)$, không có trên trang. **Không rút ra được (L04-5-06).**
- **L04-5-09** $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$, các ô khác giữ nguyên. Thay số $\max\{1,2\}=2$: từ bảng 0, nhìn trước ở Mát chỉ còn phần thưởng. Kiểm được. $T$ và $\sigma_t$ chưa được nói nghĩa.
- **L04-5-07** "chặn 917": **không rút ra được** (công thức số lượt của mạch 2, với $\Delta_*(V_0)=1$, không được nhắc).

---

## Kiểm trình tự NT-RL-14

### Vòng rút gọn trong mạch 5

| Yêu cầu | Lặp giá trị | Lặp chính sách tổng quát | Bất đồng bộ |
|---|---|---|---|
| Giới hạn của thuật toán trước, có số | L04-5-01: 9 lượt so với 1 ✓, nhưng mâu thuẫn với "giải hệ" ở L04-5-07 | **thiếu**: câu nối L04-5-08 không có số | L04-5-09: 736 lượt × 324 ô ✓ |
| Ý tưởng + một cập nhật tính tay | L04-5-01 ✓ | **thiếu**: không có cập nhật nào | L04-5-09 ✓; thiếu lý do vì sao có lợi |
| Chỗ thay đổi | L04-5-04: tô dòng ✓, nhưng không thấy dòng cũ | trục ba điểm ✓ | dòng hiển thị ✓ |
| Kết quả | L04-5-06, L04-5-07 ✓ | **thiếu** | L04-5-10 ✓ |

Lặp giá trị còn có tính chất (L04-5-02, L04-5-03), listing và chạy tay ba lượt. Vòng này đầy đủ hơn mức vòng rút gọn đòi, và hợp lý.

"Câu hỏi:" của mạch nằm ở L04-5-11 ✓. Bài tập cuối mạch ở L04-5-12 ✓. Bài tổng hợp có "Lời giải:" ở L04-5-13, L04-5-14, cuối mạch nội dung cuối ✓.

### Mười bước của cả bài (theo bảng 1.5 của `storyboard-chung.md`)

Hai bài toán đều đi đủ các bước. Bước 9 của bài toán 1 là mạch 3, bước 9 của bài toán 2 là mạch 5; bốn cải tiến đúng danh sách. Hai thuật toán chính đi vòng đủ: ĐÁNH-GIÁ-LẶP ở mạch 2, LẶP-CHÍNH-SÁCH ở mạch 4.

Hai quan sát ngoài mạch 5, không tính vào điểm mạch này:
- Bước 3 của bài toán 2 (L04-4-03) dùng CartPole của notebook học phần, không phải ứng dụng có nguồn công bố. Hai ứng dụng có nguồn ở L04-1-07 (mặt đường Arizona, Golabi và cộng sự 1982; động cơ xe buýt, Rust 1987) thực chất là bài toán tìm chính sách. Nên nêu lại một trong hai ở L04-4-03.
- Tôi không có storyboard mạch 1. Bảng 1.4 cho thấy L04-1-05 nêu cả hai bài toán, nhưng cần kiểm trên trang.

### Ranh giới với Bài 02–03

- Mạch 5 không định nghĩa lại khái niệm cũ ✓. $Q_V$ và "phương trình tối ưu" đều dùng lại.
- Giả thiết:
  - L04-5-04 ghi "mô hình", trong khi ghi chú ghi "MDP hữu hạn với hàm động lực $p$".
  - L04-5-02 và L04-5-03 không ghi giả thiết. Tiêu đề "tính co" cần $\gamma<1$.
  - L04-5-09 định nghĩa mà chưa có giả thiết; L04-5-10 mới có.
- Sự tồn tại của $v_*$: thứ tự đúng, vì chứng minh đã chuyển về L04-4-12 và không trang nào của mạch 5 giả thiết trước. Nhưng mặt trang L04-5-02 và L04-5-06(a) không nhắc $v_*=T_*v_*$ đến từ chính sách ổn định. Ở Bài 03, phần Đọc thêm dẫn sự tồn tại từ tính co. Thiếu dòng nhắc này, sinh viên dễ hiểu ngược: tính co (L04-5-03) sinh ra $v_*$.

---

## Đề xuất theo trang (theo thứ tự ưu tiên)

**1. L04-5-01: nói rõ 9 lượt từ đâu và cho thấy chỗ cải thiện.**
- Câu nối đổi thành: "Đánh giá luôn chậm bằng lượt quét, từ $\tD{v_{\pi_{\mathrm{nh}}}}$: 9 lượt." Câu này gỡ mâu thuẫn với L04-5-07 và ghi rõ bảng đầu (+3 âm tiết, ước).
- Trên hình: trục dọc ghi "sai số tới $v_{\pi_{\mathrm{ch}}}$"; hàng dưới ghi "tham lam theo $V_k$".

**2. L04-5-08: bổ sung đủ vòng rút gọn.**
- Câu nối có số: "CartPole: 6 vòng giải hệ hay 736 lượt quét."
- Hình `gpi-loop-deck.svg`, điểm "một lượt": thêm nhãn "cải thiện + một lượt $T_\pi$" và ô ví dụ "xe đua, lượt 1: luôn chậm → $(\tfrac23;-\tfrac53)$". Số này đã có ở L04-5-05 và giải thích vì sao lặp giá trị nằm trên trục.
- Điểm giữa ghi "$\ell$ lượt đánh giá".
- Thêm dòng kết quả: "**Bảo đảm:** hai đầu trục đã chứng minh; điểm giữa chưa chứng minh ở đây." Đây là giới hạn cụ thể, luật cho phép.
- Trang có hình trần 30, nên đo lại. Nếu vượt, rút định nghĩa thành "xen kẽ đánh giá một phần và cải thiện".

**3. L04-5-09: thay dòng tính tay bằng một bảng nhỏ** (số trong ô không tính âm tiết).

| $t$ | $\sigma_t$ | $V(\mathrm M)$ | $V(\mathrm N)$ |
|---|---|---|---|
| 0 | Mát | **2** | 0 |
| 1 | Nóng | 2 | **$\tfrac32$** |

- Ô vừa cập nhật tô `td.trace-cell-changed`; hàng thứ hai hiện dần.
- Hai bước này trùng lượt tại chỗ của mạch 3 (cùng số $\tfrac32$, L04-3-01). Tôi đã kiểm: cực đại đạt ở hành động của $\pi_1$ ở cả hai bước.
- Thêm một dòng: "Lịch Mát, Nóng lặp lại là cập nhật tại chỗ."
- Thay "Mỗi bước: $O(nm)$" bằng dòng lý do: "Lịch chọn trước trạng thái có phần dư lớn hay trạng thái hay gặp." (Nhận xét 04.28.)
- Ghi "$T$ là $T_*$ hay $T_\pi$" ngay dưới công thức.

**4. L04-5-10: cho phản ví dụ một đường tính và cho định lý một ý tưởng chứng minh.**
- Thêm công thức hiển thị: $V(\mathrm M)\leftarrow\max\{1+\tfrac12V(\mathrm M),\ 2+\tfrac14V(\mathrm M)\}$ khi $V(\mathrm N)=0$; điểm bất động $\tfrac83$. Công thức hiển thị không tính âm tiết.
- Thêm dòng: "Ý tưởng: mỗi đoạn lịch phủ mọi trạng thái giảm sai số $\gamma$ lần."
- Bù âm tiết: rút dòng định lý thành "Mỗi trạng thái **vô hạn lần**: $V_t\to$ điểm bất động". Bỏ "Lưu ý", vì hình và công thức đã mang ý đó. Ước khoảng 37/40.
- Trên hình: thêm dải lịch phía trên đường cong, ô "M M M …" tô, ô Nóng gạch chéo với nhãn "giữ 0".

**5. L04-5-06: nhắc nguồn gốc $v_*$ và cho đường tính của thay số.**
- (a) thành "$v_*$ (từ chính sách ổn định) là điểm bất động duy nhất của $T_*$".
- "Ý nghĩa:" thành "$V_1$: $\Delta_*=\tfrac{29}{12}$, chặn $\tfrac{29}6\approx4{,}83$; sai số thật $\tfrac{25}6\approx4{,}17$."
- Cần $v_*$ có trên L04-5-05 (đề xuất 7). Trang đã gần trần 50 (ước), nên đo lại trước khi thêm.

**6. L04-5-03: làm rõ dòng (2) và dòng (3).**
- Mục 2 thành "Thưởng triệt tiêu; xác suất cộng lại không quá 1."
- Mục 3 thành "(1) với $f=Q_U(s,\cdot)$, $g=Q_V(s,\cdot)$, rồi cực đại theo $s$." Trang lên 4 ký hiệu nội dòng, đúng trần.
- Hình `max-gap-deck.svg`: đánh dấu $a^\star$; mũi tên từ vạch $\max f$ xuống $g(a^\star)$, nhãn "$\le\max g$".
- Ghi giả thiết "$\gamma<1$". Nếu vượt 40 thì rút dòng "Trực quan.".

**7. L04-5-05: biến bảng thành bằng chứng cho tính co.**
- "Nhắc lại:" thêm $\tD{v_*}=(\tfrac72;\tfrac52)$.
- Thay câu hiện dần bằng hai câu:
  - "$k=1$, Mát: luôn chậm cho $\tfrac43$; cực đại chọn nhanh, $\tfrac74$." Đây là chỗ hai cách tách nhau; tô ô $\tfrac74$.
  - "Mỗi $\Delta_*$ không quá nửa hàng trên: $T_*$ co." Kiểm: $\tfrac{29}{12}\le\tfrac{25}6$, $\tfrac78\le\tfrac{29}{24}$.
- Câu thứ hai là dòng thay số mà L04-5-03 đang thiếu. Ước khoảng 30/40.

**8. L04-5-04: hiện chỗ thay đổi và sửa đầu vào.**
- Thêm chú thích cuối dòng 5: "▷ cực đại (đánh giá lặp: Σₐ π(a|s)·Q(s,a))". Chữ trong `pre` không tính.
- "Đầu vào:" thành "MDP hữu hạn, hàm động lực, $\gamma<1$, $V_0$, ngưỡng $\eta=(1-\gamma)\varepsilon$, ngân sách $K$". Giữ 4 ký hiệu nội dòng.
- Đổi nhãn dòng 6 thành "▷ phần dư $\Delta_*$", để $\Delta_*$ ra đời ở đây.

**9. L04-5-07: vẽ phần so sánh.**
- Thêm hình mặt phẳng giá trị: trục ngang $v(\mathrm M)$, trục dọc $v(\mathrm N)$, dùng lại nền `policy-lattice-path` của mạch 4.
  - Lặp chính sách: ba chấm nối mũi tên, $(-\tfrac23;-10)\to(2;2)\to(\tfrac72;\tfrac52)$, nhãn "3 lần đánh giá".
  - Lặp giá trị: đường đứt $(-\tfrac23;-10)\to(\tfrac23;-\tfrac53)\to(\tfrac74;\tfrac34)\to(\tfrac{21}8;\tfrac{13}8)\to\cdots$, từ $V_2$ đi theo đường chéo tới $v_*$, nhãn "13 lượt tới $10^{-3}$".
  - Chú thích: "lặp chính sách nhảy giữa giá trị của chính sách; lặp giá trị đi qua bảng không của chính sách nào".
- Bỏ hàng "Xe đua" của bảng vì hình đã mang số đó. Hàng CartPole ghi "chặn số lượt: 917".

**10. L04-5-02: một phần tử mới mỗi trang.** Bỏ $\Delta_*$ khỏi công thức hiển thị (đã chuyển sang L04-5-04). Đổi "Trực quan." thành "Chính sách ổn định cho $v_*=T_*v_*$." Câu này vẫn là trực quan của công thức trung tâm, đồng thời nối với chứng minh tồn tại.

**11. L04-5-12 … L04-5-14**
- Bỏ nhãn "**Câu hỏi:**" trên hai trang bài tập; mỗi mạch chỉ một "Câu hỏi:" ở L04-5-11. Thay bằng "**Giả thiết:**" cho dòng dữ kiện.
- Ở L04-5-14, thêm một hiện dần: "Vòng 2: cực đại mỗi hàng $Q_V$ bằng $V$, nên $\Delta_*=0$, tức $V=T_*V$." Bài tổng hợp khi đó chạm toán tử của mạch, không chỉ lặp chính sách.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** L04-5-01 ↔ L04-5-07 mâu thuẫn về cách đánh giá; L04-5-09 thiếu lý do của bất đồng bộ.
- **Hiểu trực quan thuật toán:**
  - L04-5-08: không nói vì sao lặp giá trị ở điểm "một lượt"; $\ell$ chưa có nghĩa.
  - L04-5-09, L04-5-10: không nói vì sao bất đồng bộ có lợi, vì sao "vô hạn lần" đủ.
  - L04-5-05: câu "sai số giảm một nửa" không kiểm được.
- **Mạch dẫn dắt (lệch trình tự):**
  - L04-5-08: cải tiến không mở bằng giới hạn có số, thiếu ý tưởng tính tay, thiếu bước kết quả.
  - L04-5-01: chuyển thiếu lý do (9 lượt của cách đánh giá nào).
  - L04-5-12, L04-5-13: nhãn "Câu hỏi:" lặp ba lần trong mạch (nhẹ).
- **Trực quan hóa:** L04-5-09 (quá trình cập nhật từng ô) và L04-5-07 (so sánh) chỉ có chữ hoặc bảng.
- **Liên kết ví dụ–toán:**
  - L04-5-03: không có dòng thay số.
  - L04-5-06: 4,17 thiếu $v_*$.
  - L04-5-10: $\tfrac83$ không có đường tính.
  - L04-5-01: không ghi bảng $V$ nào.
  - L04-5-07: "chặn 917".
- **Cân bằng trực giác–chứng minh:** L04-5-10 thiếu ý tưởng chứng minh; L04-5-03 thiếu trực giác trên ví dụ.
- **Từ lý thuyết đến thuật toán:** L04-5-04: ngưỡng $\eta$ không nối với $\varepsilon$ và với chặn (c) trên mặt trang.

## Câu hỏi cho tác giả

Không điểm trừ nào ở trên đòi trái luật cố định; mọi cách sửa đều nằm trong trần (ước). Ba lựa chọn cần tác giả quyết:
1. Nếu đo lại thấy L04-5-08 (trần 30) hay L04-5-10 (trần 40) vẫn vượt sau các đề xuất: tách thành trang mới (deck 69 → 70) và gộp trang nào? Phương án tôi thấy ít mất nhất là bỏ hàng "Xe đua" của L04-5-07 rồi chuyển câu nối GPI vào hiện dần cuối L04-5-07. Phương án này không bớt được trang nào.
2. Có nên đổi vai hai bài tập không? Bài 04.5 (lặp giá trị, ngưỡng, ý (c) nối lặp giá trị với đánh giá $\pi_1$) thành bài tổng hợp có lời giải; bài 04.6 thành trang "Bài tập:" không lời giải. Bài tổng hợp khi đó dùng thuật toán của mạch cuối.
3. Nhãn dữ kiện trên trang "Bài tập: …" thống nhất cho cả deck là "Giả thiết:" hay không nhãn?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | mốc 8: L04-5-01 cho thấy vì sao cần cải thiện trong lượt, nhưng "9 lượt" phải dựa vào kiến thức ngoài trang (L04-5-07 ghi lặp chính sách giải hệ), và L04-5-09 không nói vì sao cần bất đồng bộ. |
| Hiểu trực quan thuật toán | 7,5 | giữa mốc 7 và 8: lặp giá trị kể được cả bước lẫn lý do, nhưng L04-5-08 không cho biết vì sao lặp giá trị là "một lượt đánh giá", và L04-5-09, L04-5-10 không cho biết vì sao bất đồng bộ có lợi và hội tụ. |
| Mạch dẫn dắt | 7,5 | giữa mốc 7 và 8: L04-5-08 lệch vòng rút gọn (không có giới hạn bằng số, không có kết quả), và L04-5-01 chuyển thiếu lý do; hai chỗ, nhiều hơn mức của mốc 8. |
| Trực quan hóa | 8 | mốc 8: bốn hình mang ý chính (sai số và tham lam, khoảng cách cực đại, trục GPI, lịch bỏ sót), còn quá trình cập nhật từng ô ở L04-5-09 và phần so sánh ở L04-5-07 chỉ viết bằng chữ hoặc bảng. |
| Liên kết ví dụ–toán | 7,5 | giữa mốc 7 và 8: $T_*$ và phép cập nhật có nhãn số hạng và dòng thay số, nhưng L04-5-03 không có số, L04-5-06 thiếu $v_*$ cho 4,17, và $\tfrac83$ ở L04-5-10 không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | giữa mốc 7 và 8: tính co có ý tưởng chứng minh và hình, nhưng thiếu trực giác trên xe đua, và định lý bất đồng bộ (L04-5-10) chỉ có phản ví dụ, không có ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | mốc 8: các dòng nhìn trước, cực đại, phần dư và dừng của L04-5-04 gắn với $Q_V$, $T_*$ và chặn (c), còn ngưỡng $\eta$ chưa nối với $\varepsilon$ trên mặt trang. |
