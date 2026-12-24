# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-07, L04-3-01, L04-3-02, L04-3-03, L04-3-06, L04-3-04, L04-3-05).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Tôi đã đọc xong storyboard mạch 3, phần chung và các mục 2–3 của ghi chú, và đã tính lại các con số của mạch. Dưới đây là báo cáo.

# Báo cáo storyboard mạch 3, Bài 04: Cập nhật tại chỗ và thứ tự quét

Các số trong mạch đều đã được tính lại và khớp với ghi chú:
- bảng chạy tay ở 3-03: $2,\tfrac32,\tfrac{23}8,\tfrac{67}{32}$; $\Delta=2$ rồi $\tfrac78$; sai số $\tfrac58$ so với $\tfrac34$ của lượt đồng bộ;
- đáp án $\tfrac94$ của 3-06;
- 7 lượt tại chỗ so với 9 lượt đồng bộ để sai số dưới 0,01;
- dãy năm ô: quét ngược xong sau 1 lượt, quét xuôi sau 4 lượt.

Các lỗi nằm ở cách trình bày, không nằm ở số.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Ở lượt quét đồng bộ, khi tính Nóng, thuật toán vẫn đọc giá trị cũ 0 của Mát, dù trong cùng lượt Mát đã có giá trị mới là 2. Mạch này đổi sang một bảng duy nhất, ghi đè ngay khi tính xong, để các trạng thái tính sau dùng được giá trị mới. Mạch đi từ ý tưởng đó tới thủ tục ĐÁNH-GIÁ-TẠI-CHỖ, chạy tay hai lượt trên xe đua, rồi chứng minh lượt tại chỗ vẫn co với hệ số $\gamma$ và vẫn hội tụ về $v_\pi$. Cuối mạch cho thấy thứ tự quét chỉ làm đổi tốc độ.

Những chỗ tôi không kể lại được:
- **Vì sao 3/2 tốt hơn 1.** Không rút ra được từ trang chiếu (L04-3-01). Trang không nhắc đích $v_{\pi_1}(\mathrm N)=\tfrac52$. Sinh viên phải tự nhớ từ mạch 2 thì mới thấy 3/2 gần đích hơn 1.
- **Lợi về bộ nhớ.** Không rút ra được từ trang chiếu (L04-3-01 đến L04-3-05). Bản đồ mạch ghi "rẻ bộ nhớ hơn", nhưng không trang nào nói một bảng thay cho hai bảng, hay chi phí mỗi lượt vẫn như cũ.
- **Mức lợi về tốc độ.** Con số "7 lượt thay cho 9" chỉ xuất hiện ở dòng hiện dần cuối của L04-3-04. Trang không nói 7 và 9 là số lượt để làm gì (để sai số dưới 0,01), cũng không có đường tính.

### 2. Thuật toán và kết quả xuất hiện trong mạch

**ĐÁNH-GIÁ-TẠI-CHỖ.**
- *Ý tưởng:* giữ một bảng, tính xong trạng thái nào thì ghi đè ngay, để trạng thái tính sau đọc được giá trị mới.
- *Cách chạy:*
  - Bắt đầu với bảng toàn 0.
  - Mỗi lượt đi qua các trạng thái theo một thứ tự cố định. Ở mỗi trạng thái, lấy kỳ vọng của "thưởng cộng $\gamma$ nhân giá trị trạng thái kế" theo chính sách, đọc trên bảng hiện thời. Ghi nhớ mức thay đổi lớn nhất trong lượt, rồi ghi đè.
  - Hết lượt thì so mức thay đổi lớn nhất với ngưỡng. Nếu đủ nhỏ thì trả bảng với nhãn "đạt ngưỡng". Nếu đã hết ngân sách lượt thì trả bảng với nhãn "hết ngân sách".
- *Vì sao nó giải được bài toán:* L04-3-04 cho biết một lượt tại chỗ là một ánh xạ co với cùng hệ số $\gamma$ và có cùng điểm bất động $v_\pi$, nên bảng tiến về $v_\pi$. Có ba chỗ tôi không kể lại được:
  - **Vì sao lượt tại chỗ vẫn co, khi các phép gán sau đọc những ô đã bị đổi trong lượt.** Không rút ra được từ trang chiếu (L04-3-04). Dòng "Mỗi phép gán áp $T_\pi$ cho một thành phần" chỉ mô tả lượt tại chỗ, không giải thích vì sao độ lệch không lan ra.
  - **Vì sao ngưỡng dừng cũ vẫn đúng.** Không rút ra được từ trang chiếu (L04-3-02, L04-3-04). Ở bản đồng bộ, $\Delta$ là phần dư của chính bảng được trả về. Ở bản tại chỗ, $\Delta$ là mức đổi giữa bảng đầu lượt và bảng cuối lượt, còn bảng trả về là bảng cuối lượt. Trang chỉ nói "kiểm dừng giữ nguyên".
  - **$\Delta$ của listing ứng với đại lượng nào trong mệnh đề.** Không rút ra được từ trang chiếu (L04-3-04). Trang không nói $\Delta$ chính là $\lVert G_\pi V-V\rVert_\infty$.
- *Khác ĐÁNH-GIÁ-LẶP ở đâu:* một bảng thay cho hai bảng, và $\Delta$ được đo ngay trong lúc quét. Riêng việc listing cũ có những dòng bị bỏ ("đo phần dư", "nhận bảng $V\leftarrow W$") thì không rút ra được từ trang chiếu (L04-3-02). Câu nối "Chỉ hàm quét đổi" còn khiến sinh viên nghĩ hàm chính giữ nguyên.

**Thứ tự quét (kết quả trên dãy năm ô).**
- *Ý tưởng:* nếu quét ngược chiều chuyển trạng thái, mỗi ô sẽ đọc được giá trị vừa ghi của ô đứng sau nó.
- *Kết quả:* quét ngược xong trong 1 lượt; quét xuôi cần 4 lượt, bằng lượt đồng bộ.
- *Vì sao:* không rút ra được từ trang chiếu (L04-3-05). Trang không nói lý do quét ngược nhanh, cũng không nói vì sao quét xuôi lại "như đồng bộ" (mỗi ô đọc ô bên phải khi ô đó chưa được ghi). Trang cũng không có hàng quét đồng bộ để so.

### 3. Các công thức chính

- **Phép tính trên hình L04-3-01:** $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$. Số 1 là thưởng, $\tfrac12$ ngoài ngoặc là $\gamma$, $\tfrac12\cdot2$ là nhánh sang Mát nhân giá trị **mới** của Mát, $\tfrac12\cdot0$ là nhánh ở lại Nóng nhân giá trị cũ. Hai chữ "$\tfrac12$" trong ngoặc là xác suất chuyển nào thì không rút ra được từ trang chiếu (L04-3-01, L04-3-03): trang không nhắc rằng $\pi_1$ đi chậm ở Nóng, hay rằng từ Nóng xe về Mát hoặc ở lại Nóng, mỗi khả năng $\tfrac12$.
- **Dòng cập nhật của listing** ($x\leftarrow\sum_a\pi\sum p[r+\gamma V(s')]$, "đọc $V$ hiện thời"). Đây là công thức của $T_\pi$ ở mạch 2. Điểm mới chỉ là "bảng hiện thời", tức một bảng lẫn ô mới và ô cũ. Cột "bảng đọc" của L04-3-03 cho thấy rõ điều này. Kể lại được.
- **$\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$:** mức thay đổi lớn nhất trong lượt. Từ cột "bảng đọc" tính lại được $\Delta=2$ và $\tfrac78$. Kể lại được.
- **Mệnh đề (a):** chạy một lượt tại chỗ từ hai bảng khác nhau thì độ lệch giữa hai kết quả không vượt quá $\gamma$ lần độ lệch ban đầu. Không có dòng thay số trên ví dụ, và lý do thì không rút ra được từ trang chiếu (L04-3-04).
- **Mệnh đề (b):** $v_\pi$ không đổi qua một lượt tại chỗ. Sai số của một bảng bị chặn bởi mức đổi qua một lượt chia cho $1-\gamma$. Trang không nối chặn này với $\Delta$ của listing, cũng không thay số trên ví dụ (với bảng đầu lượt 2 là $(2;\tfrac32)$ và $\Delta=\tfrac78$, chặn là $\tfrac74$, còn sai số thật là $\tfrac32$). Không rút ra được từ trang chiếu (L04-3-04).
- **"Sai số sau 2 lượt: $\tfrac58$" (L04-3-03):** không có đường tính trên trang, vì thiếu $v_{\pi_1}=(\tfrac72;\tfrac52)$.

---

## Kiểm trình tự NT-RL-14

### Trong mạch 3 (vòng rút gọn của cải tiến cho bài toán 1)

| Bước của vòng rút gọn | Trang | Nhận xét |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | 3-01 (câu nối) | Có số ("0 dù đã có 2"), nhưng đó là triệu chứng, không phải cái giá phải trả (hai bảng; 9 lượt). |
| Ý tưởng kèm một cập nhật tính tay | 3-01 (hình) | Đủ: phép tính $\tfrac32$ nằm trên hình. |
| Chỗ thay đổi (listing, tô dòng đổi) | 3-02 | Có, nhưng các dòng bị bỏ không hiện ra; chữ ký thủ tục thiếu tham số thứ tự quét. |
| Một bước chạy tay | 3-03 | Đủ (hai lượt). |
| Kết quả, đánh giá | 3-04, 3-05 | Thiếu chi phí và bộ nhớ; thiếu lý do ngưỡng cũ vẫn đúng. |
| Câu hỏi | 3-06 | Đủ, đáp án và lý do các phương án sai khớp bảng 1.9. |
| Bài tập (không lời giải trên trang) | 3-07 | Đủ. |

### Toàn bài (theo bảng 1.5 của `storyboard-chung.md`)

- **Mạch mở đầu:** đủ các trang bài toán, ví dụ xe đua, ứng dụng có nguồn và giới hạn của Bài 03 (L04-1-05 đến L04-1-08).
- **Tổ chức mạch:** có hai mạch thuật toán chính (2, 4), mỗi mạch có một mạch cải tiến đi sau (3, 5); 6 mạch, 69 trang, cả hai đều dưới trần. Bài tập tổng hợp có lời giải nằm cuối mạch 5, là mạch nội dung cuối. Đúng yêu cầu.
- **Ranh giới với Bài 02–03:** mạch 3 không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman, và không nhắc tới $v_*$. Giả thiết của mệnh đề (MDP hữu hạn, $\gamma<1$) khớp ghi chú; việc biết hàm động lực nằm ở đầu vào $p$ của listing. Đạt.
- **Lệch trình tự ở cấp bài** (ghi là điểm trừ "Mạch dẫn dắt" của mạch 2 và mạch 4; không tính vào điểm của mạch 3):
  - **D1 (mạch 2).** Trang ý tưởng L04-2-02 đứng trước các trang tính chất L04-2-03 đến L04-2-06, nên trang "Thuật toán." L04-2-07 không đi ngay sau ý tưởng. NT-RL-14 đòi thứ tự tính chất → ý tưởng → listing. Cách sửa: chuyển L04-2-02 xuống sát trước L04-2-07, và viết ý tưởng thành "$T_\pi$ co, nên lặp phép thế".
  - **D2 (mạch 4).** Tương tự: L04-4-04 (ý tưởng tham lam) đứng trước định lý cải thiện L04-4-05 và L04-4-06. Nếu L04-4-04 còn mang định nghĩa $Q_V$ mà định lý cần, hãy tách đôi: định nghĩa $Q_V$ đặt trước định lý, còn bước tham lam tính tay đặt sau định lý.
  - **D3 (bước 3 của bài toán 2).** L04-4-03 dùng CartPole rời rạc hóa từ notebook thực hành. Đây không phải ứng dụng thực tế có nguồn. Trong khi đó, ba ứng dụng ở L04-1-07 (bảo trì mặt đường của Golabi và cộng sự 1982, thay động cơ xe buýt của Rust 1987, điều phối tài xế của Simão và cộng sự 2009) đều là bài toán chọn chính sách, tức hợp với bài toán 2 hơn. Cách sửa: L04-4-03 lấy Golabi 1982 (lập chính sách bảo trì) hoặc Rust 1987 (thay hay giữ động cơ) kèm nguồn, còn CartPole chỉ giữ một dòng.
  - **Kiểm thêm ở L04-1-05:** nếu bài toán 2 được viết là "tìm $\pi_*$ với $v_{\pi_*}=v_*$", câu đó ngầm giả thiết đã có một chính sách đạt cực đại ở mọi trạng thái cùng lúc. Nên viết "tìm chính sách có giá trị lớn nhất ở mọi trạng thái" và để sự tồn tại cho mạch 4 chứng minh. Mạch 3 không vi phạm điểm này.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: các chỗ sinh viên không kể lại được

**L04-3-02: câu nối, Đầu ra, chữ ký** (Mạch dẫn dắt, Từ lý thuyết đến thuật toán)
- **Câu nối.** "Chỉ hàm quét đổi; kiểm dừng giữ nguyên" không đúng hẳn: hàm chính mất hai dòng "đo phần dư" và "nhận bảng", và $k$ được tăng trước khi kiểm dừng. Đề xuất: "Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai."
- **Đầu ra.** "Như ĐÁNH-GIÁ-LẶP" là sai: $\Delta$ bây giờ là mức đổi của lượt cuối, không phải phần dư của bảng được trả về. Đề xuất: "**Đầu ra:** bảng cuối lượt, $\Delta$ của lượt đó, $k$, nhãn dừng."
- **Chữ ký.** Đầu vào ghi "thêm thứ tự quét", nhưng cả `ĐÁNH-GIÁ-TẠI-CHỖ(p, π, γ, η, K)` lẫn `QUÉT-TẠI-CHỖ(p, π, γ, V)` đều không nhận tham số này, còn `s₍ᵢ₎` thì xuất hiện mà không được giới thiệu. Đề xuất: thêm tham số `thứ tự` vào cả hai chữ ký, và sửa Đầu vào thành "thêm thứ tự quét $s_{(1)},\dots,s_{(n)}$, qua mỗi trạng thái đúng một lần". Cụm "đúng một lần" cũng chuẩn bị cho lịch cập nhật bất đồng bộ ở mạch 5.
- **Chú thích dòng $\Delta$** ở cột phải: đổi thành "▷ đo thay đổi trong lượt".

**L04-3-04: lý do co, lý do ngưỡng, thay số** (Hiểu trực quan thuật toán, Cân bằng, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán)
- **Thay dòng "Ý tưởng chứng minh."** bằng ý then chốt của chứng minh: "**Ý tưởng chứng minh.** Ô vừa ghi lệch không quá $\gamma d$; ô chưa ghi giữ độ lệch cũ."
- **Thêm công thức hiển thị thứ hai** (thay số trên cặp bảng $U=(4;0)$, $V=(0;0)$ của mạch 2, ghi chú Ví dụ 04.3; đã tính lại):
  $$G_{\pi_1}U=(3;\tfrac74),\quad G_{\pi_1}V=(2;\tfrac32),\quad \lVert G_{\pi_1}U-G_{\pi_1}V\rVert_\infty=1\le\tB\gamma\cdot4 .$$
- **Gắn nhãn (1) dưới tử số của (b),** với chú giải "(1) là $\Delta$ của lượt quét".
- **Thêm dòng nối với listing:** "**Kết luận:** $\Delta\le(1-\gamma)\varepsilon$ thì bảng trả về có sai số $\le\gamma\varepsilon$." Dòng này cho biết vì sao ngưỡng cũ vẫn dùng được (ghi chú, đoạn ngay sau Mệnh đề 04.11).
- **Giả thiết:** sửa "thứ tự quét cố định" thành "mọi thứ tự qua mỗi trạng thái một lần". Như vậy dòng này cũng mang luôn ý "không đổi giới hạn".
- **Giữ trần:** chuyển "Ý nghĩa: 7 lượt thay cho 9" sang L04-3-05, và chuyển định nghĩa $G_\pi$ sang L04-3-03 (xem dưới). Ước lượng: khoảng 45 âm tiết (trần 50), 4 ký hiệu nội dòng, 2 công thức hiển thị.
- **Một phần tử mới mỗi trang:** hiện trang có cả ký hiệu mới $G_\pi$ lẫn mệnh đề. Đặt $G_\pi$ ở L04-3-03 (trang chạy tay không có phần tử mới) thì trang này chỉ còn mệnh đề.

**L04-3-03: đường tính sai số, định nghĩa $G_\pi$** (Liên kết ví dụ–toán)
- **Sửa dòng Nhắc lại:** "**Nhắc lại:** $\tC{\pi_1}$ nhanh ở Mát, chậm ở Nóng; $\tB\gamma=\tfrac12$; bảng đầu 0; đích $\tD{v_{\pi_1}}=(\tfrac72;\tfrac52)$."
- **Thêm cột "sai số (đồng bộ)" vào bảng,** chỉ điền ở hàng cuối mỗi lượt: $\tfrac32\ (\tfrac32)$ và $\tfrac58\ (\tfrac34)$. Số trong ô bảng không tính âm tiết, nên dòng chữ "Sai số sau 2 lượt…" có thể bỏ.
- **Thay chỗ dòng đó bằng dòng hiện dần:** "Một lượt biến bảng đầu thành bảng cuối: ánh xạ $G_\pi$, không phải lượt đồng bộ." Trang có 4 ký hiệu nội dòng ($\pi_1$, $\gamma$, $v_{\pi_1}$, $G_\pi$).

**L04-3-01: đích và chiều đọc** (Ý đồ của mạch, Trực quan hóa). Trang đã sát trần 30 (ước lượng khoảng 30–33 âm tiết), nên mọi thứ thêm vào đều đặt trên hình, dưới dạng nhãn ngắn (≤ 5 âm tiết, không tính vào số đếm):
- **Hai khung cạnh nhau,** tiêu đề "Đồng bộ: 2 bảng" và "Tại chỗ: 1 bảng".
- **Khung trái:**
  - hàng $V_0=(0\,|\,0)$ và hàng $V_1=(2\,|\,1)$;
  - mũi tên xám từ ô Mát của $V_0$ tới phép tính ở Nóng, nhãn "đọc cũ";
  - dưới khung ghi phép tính $1+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot0)=1$.
- **Khung phải:**
  - một hàng; ô Mát ghi "0 → 2" (số 0 gạch ngang), ô Nóng ghi "0 → 3/2";
  - mũi tên tô màu từ số 2 mới tới phép tính, nhãn "đọc mới";
  - dưới khung ghi phép tính $\tfrac32$; dưới mỗi số hạng một nhãn ngắn: "thưởng", "$\gamma$", "sang Mát", "ở Nóng".
- **Dưới cả hai khung:** một trục số cho Nóng từ 0 tới $\tfrac52$, đánh dấu 1 ("đồng bộ"), $\tfrac32$ ("tại chỗ") và $\tfrac52$ ("đích"). Trục này cho thấy "gần đích hơn" mà không cần thêm chữ.
- **Câu nối** nên nêu cái giá của bản đồng bộ chứ không chỉ triệu chứng: "Lượt đồng bộ giữ hai bảng; Nóng vẫn đọc 0 dù Mát đã có 2." Câu này dài hơn câu cũ khoảng 3 âm tiết. Nếu vượt trần, bỏ cụm "(sweep order)" ở đây và đưa thuật ngữ tiếng Anh sang L04-3-05 (xem câu hỏi 1 cho tác giả).

**L04-3-05: lý do của thứ tự quét** (Hiểu trực quan thuật toán, Trực quan hóa)
- **Sửa hình:**
  - phía trên năm ô có mũi tên chuyển trạng thái hướng sang phải (nhãn "chuyển"); cạnh mỗi hàng có mũi tên chiều quét (nhãn "quét ngược" hoặc "quét xuôi");
  - ở hàng quét ngược, mũi tên từ $\mathrm c_4=10$ tới $\mathrm c_3$, nhãn "đọc ô vừa ghi";
  - ở hàng quét xuôi đầu tiên, mũi tên từ $\mathrm c_2$ tới ô $\mathrm c_3$ còn bằng 0, nhãn "đọc ô chưa ghi";
  - dữ liệu ghi gọn trên hình: "−1 mỗi bước", "+10 vào đích", "$\gamma=0{,}9$".
- **Câu nối mới**, nhận dòng chuyển từ L04-3-04 sang: "Xe đua: 7 lượt thay cho 9 để sai số dưới 0,01."
- **Dòng kết quả giữ nguyên.** Ước lượng khoảng 27 âm tiết (trần 30).

### Ưu tiên 2: tinh chỉnh

- **L04-3-04, câu nối** (Mạch dẫn dắt). Đoạn chuyển từ 3-03 sang 3-04 thiếu lý do: trang không nói vì sao phải chứng minh lại. Nếu $G_\pi$ đã được đặt ở 3-03 thì có thể bỏ câu nối. Nếu giữ, viết: "Lượt tại chỗ không phải $T_\pi$; tính co cần kiểm lại."
- **Lợi về bộ nhớ và chi phí** (bước đánh giá của NT-RL-14) chưa có ở trang nào. Đề xuất ghi ngay trên hình 3-01, ở tiêu đề hai khung ("2 bảng" và "1 bảng"). Nếu còn chỗ ở 3-04, thêm "chi phí mỗi lượt như đồng bộ".
- **L04-3-00, dòng từ khóa.** "Lượt quét tại chỗ" trùng nghĩa với "cập nhật tại chỗ". Đề xuất: "cập nhật tại chỗ · thứ tự quét · cùng điểm bất động · cùng hệ số co · quét ngược hướng chuyển".
- **L04-3-07.** Sửa "so với hai cách quét kia" thành "so với đồng bộ và Mát trước Nóng". Ý (c) nên giữ nguyên, vì nó buộc sinh viên phân biệt "$\gamma$ là chặn trên" với "tốc độ thật". Sau khi 3-05 có câu "7 lượt thay cho 9", ý này sẽ có chỗ bám.
- **Cầu sang mạch 4.** Câu "$v_{\pi_1}$ cho biết $\pi_1$ tốt đến đâu, không cho biết có chính sách tốt hơn" không có trên trang nào của mạch 3. Cần kiểm rằng nó nằm ở câu nối của L04-4-01, vì L04-4-00 là trang tiêu đề mạch, không có dòng dẫn.

---

## Câu hỏi cho tác giả

1. **L04-3-01 có hai thuật ngữ mới:** "cập nhật tại chỗ" và "thứ tự quét". Nếu tính đây là hai phần tử mới, chỉ còn hai cách sửa: chuyển "thứ tự quét" sang 3-02, khi đó trang listing có hai phần tử mới; hoặc thêm một trang, trong khi mạch đang ổn ở 8 trang. Đề nghị tác giả chốt rằng "cập nhật tại chỗ theo một thứ tự quét" là một phần tử, giống cách đã chốt cho cặp khái niệm đối lập. Điểm này không tính vào điểm.
2. **Hình quá trình cho chứng minh.** Có thể vẽ hình "hai lần chạy song song": ba cột độ lệch $(4;0)\to(1;0)\to(1;\tfrac14)$, có hai vạch "$d=4$" và "$\gamma d=2$". Hình này đạt mốc 9 về trực quan hóa cho trang hội tụ. Nhưng thêm hình thì trần của 3-04 hạ xuống 40, không đủ chỗ cho mệnh đề, ý tưởng chứng minh và dòng Kết luận. Muốn có hình thì phải thêm một trang (69 lên 70, vẫn dưới trần 72), mà trong mạch 3 không có trang nào gộp được mà không trái luật: trang Câu hỏi có lời giải trên mặt trang, còn trang Bài tập thì không được có. Tác giả có muốn lấy chỗ từ một mạch khác không? Điểm Trực quan hóa ở bảng dưới không trừ vì thiếu hình này.

---

## Bảng điểm (mạch 3)

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: thấy được vì sao cần đọc giá trị mới, nhưng muốn thấy $\tfrac32$ tốt hơn 1 phải nhớ đích $\tfrac52$ từ mạch 2, và lợi về bộ nhớ không có trên trang nào. |
| Hiểu trực quan thuật toán | 7,5 | 8 (chưa tới): kể được các bước bằng lời và khớp với bảng chạy tay, nhưng vì sao lượt tại chỗ vẫn co và vì sao ngưỡng cũ vẫn đúng (3-02, 3-04) chỉ có công thức hoặc một dòng không giải thích. |
| Mạch dẫn dắt | 7,5 | 8 (chưa tới): trình tự vòng rút gọn đúng, nhưng câu nối 3-02 lệch với listing, đoạn chuyển 3-03→3-04 thiếu lý do, và giới hạn mở vòng chỉ là triệu chứng, không có cái giá của bản đồng bộ. |
| Trực quan hóa | 8 | 8: hình 3-01 và 3-05 mang ý chính, nhưng hình 3-01 thiếu đích, hình 3-05 thiếu mũi tên đọc, và cơ chế chứng minh ở 3-04 chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | 8 (chưa tới): dòng cập nhật nối được với phép tính $\tfrac32$, nhưng hai xác suất $\tfrac12$ không được nhắc, sai số $\tfrac58$ không có đường tính, và mệnh đề (a), (b) không có dòng thay số. |
| Cân bằng trực giác–chứng minh | 7,5 | 8 (chưa tới): mệnh đề có trực giác số (7 so với 9), nhưng dòng ý tưởng chứng minh không nêu lý do, và kết quả về thứ tự quét ở 3-05 không có lý do. |
| Từ lý thuyết đến thuật toán | 8 | 8: thấy mệnh đề sinh ra thuật toán, nhưng dòng kiểm dừng chưa được nối với chặn (b), Đầu ra ghi "như ĐÁNH-GIÁ-LẶP" là sai, và thứ tự quét không có trong chữ ký. |
