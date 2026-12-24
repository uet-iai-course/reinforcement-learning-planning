# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-09, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-08, L04-1-06, L04-1-07).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo rà soát storyboard mạch 1 "Mở đầu", Bài 04

Báo cáo dựa trên `storyboard-mach.md`, `storyboard-chung.md` (mục 1–2) và `ghi-chu.md`. Mục 4 về số đếm mà storyboard dẫn ("xem mục 4") không có trong tệp được gửi, nên các số đếm dưới đây là ước lượng của tôi.

---

## 1. Kể lại như sinh viên

*Tôi đóng vai một sinh viên chỉ đọc mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của phần này

Bài này giải MDP bằng quy hoạch động. Bìa hứa rằng lặp lại phép nhìn trước một bước sẽ đưa mọi bảng giá trị về nghiệm Bellman. Bài 03 để lại hai phương trình: phương trình trái có đúng một nghiệm, phương trình phải dùng để chứng nhận tối ưu. Từ đó có hai bài toán: cho $\pi$ thì tính $v_\pi$, và tìm $\pi_*$. Trên xe đua chỉ có bốn chính sách nên giải bốn hệ là xong. Trên CartPole 324 ô thì phải giải $2^{324}$ hệ, nên cần một phép lặp thay thế.

Những chỗ tôi không kể tiếp được:
- **Vì sao không giải thẳng phương trình phải, mà phải liệt kê?** Không rút ra được từ trang chiếu (L04-1-02, L04-1-05). Mặt trang chỉ ghi "phải: chứng nhận tối ưu". Không trang nào nói phương trình đó có phép lấy cực đại nên không tuyến tính, cũng không nói nó chỉ kiểm được một bảng cho sẵn chứ không cho cách tìm bảng.
- **Vì sao bài toán đánh giá cần cách mới?** Không rút ra được từ trang chiếu (L04-1-08). Con số duy nhất tôi thấy là một hệ tốn $2{,}3\cdot10^7$ phép tính, mà máy tính làm việc đó rất nhanh. Vậy với bài toán 1, giải hệ có gì hỏng? Hình `two-problems-deck.svg` của L04-1-05 ghi "chi phí" nhưng storyboard không nói hình ghi gì.
- **Vì sao lời giải phải là một "phép lặp"?** Không rút ra được từ trang chiếu (L04-1-08 → L04-1-09). Chữ "lặp" chỉ có ở luận điểm của bìa (L04-1-01).
- **Chính sách tối ưu có chắc tồn tại không?** Không rút ra được từ trang chiếu (L04-1-05). Trang viết "tìm $\pi_*$ với $v_{\pi_*}=v_*$" như thể $\pi_*$ chắc chắn có.
- **Ba ứng dụng ở L04-1-07 thuộc bài toán nào, và vì sao ô Schneider tô vàng?** Không rút ra được từ trang chiếu (L04-1-07).
- **CartPole từ đâu ra, 324 ô là gì?** Chỉ đoán được qua chữ "rời rạc hóa" (L04-1-08).

### 1.2 Các phương pháp xuất hiện

Mạch 1 không có thuật toán nào của bài. Chỉ có ba cách làm của Bài 03 và phép lặp được hứa trước.

| Phương pháp | Ý tưởng | Kể từng bước bằng lời | Vì sao giải được | Khác cách trước ở đâu |
|---|---|---|---|---|
| Giải hệ (L04-1-02 trái, hình L04-1-05) | Giá trị của $\pi$ là nghiệm duy nhất của một hệ tuyến tính. | Lập hệ từ $\pi$ và mô hình, rồi giải hệ. **Không rút ra được từ trang chiếu**: trang không nêu bước (khử Gauss) và không nêu công thức $\tfrac23n^3$. Con số này chỉ hiện ngầm trong lời giải L04-1-08. | "Đúng một nghiệm" (L04-1-02). | Là cách đầu tiên, không có gì để so. |
| Liệt kê (L04-1-06, L04-1-08) | Thử mọi chính sách tất định, mỗi chính sách giải một hệ, rồi lấy chính sách tốt nhất. | Lập bảng bốn chính sách, giải bốn hệ, so từng cột. | Trang chỉ ghi "$\pi_1$ tối ưu". **Không rút ra được từ trang chiếu** vì sao chính sách tốt nhất trong bốn chính sách tất định lại tối ưu trong mọi chính sách, kể cả chính sách ngẫu nhiên. Ghi chú cần bước chứng nhận cho kết luận này. | Nhân chi phí giải hệ lên theo số chính sách: 4 trên xe đua, $2^{324}$ trên CartPole. |
| Chứng nhận (L04-1-02 phải) | Một bảng thỏa phương trình phải thì là $v_*$. | Thế bảng vào vế phải rồi so với chính bảng đó. **Không rút ra được từ trang chiếu**: trang chỉ ghi "chứng nhận tối ưu". | Có trên trang. | Chỉ kiểm được, không tìm được. **Không rút ra được từ trang chiếu.** |
| Phép lặp (L04-1-01, L04-1-09) | "Lặp lại phép nhìn trước một bước." | **Không rút ra được từ trang chiếu**: "nhìn trước một bước" không được nhắc lại. Phần này mạch 2 làm, nhưng mạch 1 không cho thấy vì sao phải lặp. | | |

### 1.3 Các công thức chính xuất hiện

- **$v_\pi=r_\pi+\gamma P_\pi v_\pi$ (L04-1-02).** Khóa màu cho tôi biết $r_\pi$ là thưởng, $\gamma$ là chiết khấu, $v_\pi$ là giá trị. **$P_\pi$ không rút ra được từ trang chiếu**: nó không tô màu, không có trong chú giải, và chữ "ma trận chuyển" không xuất hiện. Tôi đọc được kết quả là đúng một nghiệm. Tôi không đọc được rằng giải hệ này tốn $\tfrac23n^3$ phép tính.
- **$v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$ (L04-1-02).** Màu cho tôi biết $r$, $\gamma$, $v$. Ba thành phần còn lại không rút ra được từ trang chiếu: $\max_a$ chọn hành động tốt nhất, $\sum p$ lấy kỳ vọng theo phản hồi, và $v$ không có chỉ số là một bảng chưa biết. Về kết quả, tôi đọc được chữ "chứng nhận" mà không biết chứng nhận bằng cách nào.
- **$v_{\pi_*}=v_*$ (L04-1-05).** **$v_*$ không rút ra được từ trang chiếu.** Trang không nhắc rằng đó là giá trị lớn nhất ở mọi trạng thái.
- **$2^{324}$ và $\tfrac23\cdot324^3$ (L04-1-08).** $2^{324}$ chỉ đoán được nếu tôi tự nhận ra 4 = 2·2 ở bảng L04-1-06, vì mặt trang không ghi điều này. **Nguồn gốc $\tfrac23n^3$ không rút ra được từ trang chiếu.**

---

## 2. Góp ý theo trang, theo thứ tự ưu tiên

### Ưu tiên 1: nêu giới hạn của Bài 03 ngay trên mặt trang (L04-1-02, L04-1-05)

**L04-1-02.** Viết cả hai phương trình ở dạng thành phần, xếp thẳng hàng trong một khối hiển thị:
- $v_\pi(s)=\sum_a\pi(a\mid s)\sum_{s',r}p(\cdot)[r+\gamma v_\pi(s')]$
- $v(s)=\max_a\sum_{s',r}p(\cdot)[r+\gamma v(s')]$

Tô nền vàng #FFE9A8 hai chỗ khác nhau: $\sum_a\pi(a\mid s)$ và $\max_a$. Cách viết này có ba lợi ích:
1. Sinh viên thấy hai bài toán chỉ khác nhau đúng ở chỗ được tô.
2. $P_\pi$ và $r_\pi$ biến mất khỏi trang, nên không còn ký hiệu nào thiếu nghĩa.
3. Dạng này trùng với $(T_\pi V)(s)$ ở L04-2-01, nên mạch 2 nối liền.

Phần chữ đề xuất:
- Đưa dòng "**Giả thiết:** MDP hữu hạn, biết $p$, $\gamma<1$." lên trước, không để hiện dần. Câu "đúng một nghiệm" cần $\gamma<1$ nên giả thiết phải đứng trước nó.
- "Trái: tuyến tính, đúng một nghiệm; với $n$ trạng thái, giải tốn $\tfrac23n^3$ phép tính."
- "Phải: có phép lấy cực đại, chỉ kiểm được bảng cho sẵn."
- Giữ chú giải màu.

Ước lượng khoảng 37/40 âm tiết. Ký hiệu nội dòng: $p$, $\gamma<1$, $n$, $\tfrac23n^3$, tức 4/4. Trang không có phần tử mới.

**L04-1-05.**
- Bỏ câu nối, đưa "quy hoạch động (dynamic programming)" vào tiêu đề, ví dụ "Hai bài toán của quy hoạch động (dynamic programming)". Tiêu đề không tính vào số đếm.
- Thêm dòng "**Lưu ý:** Bài 03 chưa chứng minh $\pi_*$ tồn tại." Dòng này khớp ghi chú §1 ("Bài 03 chỉ dẫn, không chứng minh") và Định nghĩa 03.14 (cận trên đúng có thể không đạt). Nó cũng gieo trước kết quả "ổn định là tối ưu, cho cả sự tồn tại" của mạch 4.
- Ước lượng khoảng 27/30 âm tiết. Bản hiện tại đã khoảng 30 trước khi tính nhãn hình, nên có nguy cơ vượt trần.

Hình `two-problems-deck.svg` cần được đặc tả cụ thể. Mỗi nhãn ≤ 5 âm tiết để không bị tính vào số đếm:
- **Hộp trái "Đánh giá":** chip vào "$\pi$" → hộp → chip ra "$v_\pi$". Dải xám bên dưới ghi "Bài 03: giải hệ" và "$\tfrac23n^3$ phép tính", kèm thẻ "$n$ gấp 10: gấp 1000".
- **Hộp phải "Điều khiển":** chip vào "$p$" → hộp → chip ra "$\pi_*$" viền nét đứt, kèm thẻ "chưa rõ tồn tại". Dải xám bên dưới ghi "không tuyến tính", "liệt kê mọi chính sách" và "$\prod_s\lvert\mathcal A(s)\rvert$ hệ".

### Ưu tiên 2: sửa lập luận "liệt kê nên tối ưu" (L04-1-06)

- **Sửa fragment** thành "Giải bốn hệ, rồi chứng nhận: $\pi_1$ tối ưu, $v_*=(\tfrac72;\tfrac52)$." Ghi chú (Ví dụ 04.1) kết luận được nhờ chứng nhận, không phải nhờ liệt kê. Liệt kê chỉ so các chính sách tất định.
- **Cho hình nói thay chữ.** In đậm giá trị lớn nhất của mỗi cột $v(\mathrm M)$ và $v(\mathrm N)$. Cả hai đều nằm ở hàng $\pi_1$, nên sinh viên tự thấy "tốt nhất ở mọi trạng thái", tức nghĩa của $v_*$, mà không cần thêm ký hiệu.
- **Một lớp hiện dần trên đồ thị.** Khi hàng $\pi_1$ sáng lên, chỉ giữ cạnh "nhanh" ở Mát và cạnh "chậm" ở Nóng. Dưới tiêu đề hai cột Mát và Nóng đặt nhãn "2 × 2 = 4". Đây là cầu nối trực tiếp tới $2^{324}$ ở L04-1-08.
- **Nút đồ thị** ghi "Mát (M)", "Nóng (N)", "Quá nhiệt (kết thúc)", để $v(\mathrm M)$ và $v(\mathrm N)$ trong bảng có nghĩa.
- **Nguồn của các giá trị:** thêm "(giá trị: Bài 03)" cạnh bảng. Hiện các số không có đường tính.
- **Kiểm trần ký hiệu nội dòng.** Bảng và fragment có $\gamma$, $\pi_1$, $\pi_2$, $v(\cdot)$, $v_*$, tức 5 ký hiệu. Nếu `deck_lint.py` đếm cả ô tiêu đề bảng thì trang vượt 4.

### Ưu tiên 3: làm rõ bài toán đánh giá vướng ở đâu và vì sao cần phép lặp (L04-1-08)

Câu hỏi hiện tại dẫn sinh viên tới kết luận "giải một hệ thì rẻ". Đề xuất:
- **Hộp:** "**Câu hỏi:** Bài thực hành rời rạc hóa (discretization) CartPole thành 324 ô, mỗi ô hai hành động. Liệt kê cần giải bao nhiêu hệ?" Câu này cho biết CartPole đến từ đâu.
- **Lời giải (hiện dần):** "$2^{324}$ hệ: mỗi ô chọn độc lập một trong hai hành động." Câu này chặn đúng lỗi nhầm "2·324" mà mục 1.9 dự kiến.
- **Fragment 2:** "Một hệ: $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ phép tính, giải được; $2^{324}$ hệ thì không."
- Ước lượng khoảng 38/40 âm tiết.

Cần một câu nói thật về bài toán 1. Không nên viết trên mặt trang rằng lặp rẻ hơn giải hệ ở $n=324$. Ghi chú §2.4 cho thấy `policy_evaluation` cần 218 lượt, mỗi lượt khoảng $2\cdot10^5$ phép tính, tổng lớn hơn một lần giải hệ. Giới hạn của bài toán 1 nên nêu bằng tốc độ tăng của $n^3$ (thẻ "$n$ gấp 10: gấp 1000" ở hình L04-1-05), còn so sánh cụ thể để cho L04-2-10.

### Ưu tiên 4: nối ứng dụng với hai bài toán (L04-1-07)

- Thêm một hàng "cần tìm" vào hình: "chính sách bảo trì" · "tham số chi phí" · "cách gán tải".
- Thêm chú thích màu "vàng: bảng quá lớn" để sinh viên không phải đoán vì sao ô Schneider tô vàng.
- Đánh dấu ô "điểm bất động Bellman" của cột Rust bằng viền, vì đó là chỗ nối với bài này.

### Ưu tiên 5: sơ đồ neo và mục tiêu (L04-1-04, L04-1-03)

**L04-1-04.**
- Thêm hai ngoặc trên khối: "bài toán 1: đánh giá" trên khối 2–3, "bài toán 2: điều khiển" trên khối 4–5.
- Mỗi mũi tên mang nhãn giới hạn ≤ 5 âm tiết, đúng như câu của ghi chú "mỗi mũi tên nối một thuật toán với một giới hạn":
  - 1→2 "giải hệ đắt"
  - 2→3 "đọc bảng cũ"
  - 3→4 "chỉ đánh giá"
  - 4→5 "đánh giá tới hội tụ"
- Đây là chỗ duy nhất được cho biết vì sao mạch 2 đi trước, vì trang tiêu đề mạch không có dòng dẫn.
- Sửa mục "Số đếm": "Mở đầu" và "Lặp giá trị và các biến thể" không trùng tiêu đề `##` của ghi chú ("Hai bài toán khi biết mô hình"; "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ"). Chọn một: đổi tên mạch, hoặc bỏ lời khẳng định "trùng".

**L04-1-03.** Dòng 4 bỏ mất phần "chứng minh tối ưu" của mục tiêu 4 trong ghi chú, mà đó chính là kết quả tồn tại. Đề xuất: "Chạy lặp chính sách, lặp giá trị; chứng minh tối ưu." (11 âm tiết).

### Tinh chỉnh

- **L04-1-01.** "mọi bảng giá trị" nói hơi quá với lặp chính sách, vốn lặp trên chính sách. Có thể giữ, vì điều kiện đã nằm ở ghi chú diễn giả theo NT11.
- **L04-1-09.** Đạt yêu cầu.

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1 bài toán | L04-1-05 ✓ | L04-1-05, nhắc lại ở L04-4-01 ✓ | Ở L04-1-05, câu "$v_{\pi_*}=v_*$" ngầm giả thiết $\pi_*$ tồn tại (**lệch R**). |
| 2 ví dụ | L04-1-06 ✓ | Thực chất là fragment của L04-1-06 (liệt kê, $\pi_1$ tối ưu); L04-4-02 | Nội dung phục vụ bài toán 2 nhưng trang gắn nhãn bài toán 1 (**lệch C**). |
| 3 ứng dụng có nguồn | L04-1-07 | L04-4-03: CartPole lấy từ notebook | Ba ứng dụng ở L04-1-07 đều tìm chính sách hay tham số, tức gần bài toán 2 hơn. L04-4-03 là bài benchmark mô phỏng, không phải ứng dụng thực tế (**lệch C**, phần thuộc mạch 4). |
| 4 tính chất | L04-2-01, L04-2-03–06 | L04-4-05, 06 | Bước 5 chen vào giữa các tính chất (**lệch D**, mạch 2 và 4). |
| 5 ý tưởng + cập nhật tính tay | L04-2-02: $V_1=(2;1)$ ✓ | L04-4-04 ✓ | Đứng trước một phần bước 4. |
| 6 listing → chạy tay | L04-2-07 → L04-2-08 ✓ | L04-4-07 → L04-4-08 ✓ | |
| 7 cài đặt | L04-2-09 ✓ | L04-4-09 ✓ | |
| 8 đánh giá | L04-2-10 | L04-4-10–13 ✓ | Chệch–phương sai không áp dụng được cho DP; xem câu hỏi cho tác giả. |
| 9 cải tiến | Mạch 3: tại chỗ, thứ tự quét ✓ (giới hạn có số: "Nóng đọc $V_0(\mathrm M)=0$") | Mạch 5: lặp giá trị ✓ (9 lượt so với 1 lượt), GPI (L04-5-08), bất đồng bộ (736 lượt × 324 ô) ✓ | Lặp giá trị có vết chạy ba lượt, dài hơn mức "rút gọn" nhưng có lý do. GPI chỉ một trang; cần kiểm trang đó có đủ chuỗi giới hạn có số → ý tưởng → chỗ đổi → kết quả. |
| 10 câu hỏi, bài tập | ✓ ở mạch 2 và 3 | ✓ ở mạch 4 và 5; bài tổng hợp có lời giải ở cuối mạch 5 ✓ | Mạch 1 có "Câu hỏi:" ✓ |

**Các chỗ lệch tính vào điểm "Mạch dẫn dắt" của mạch 1**

- **A (L04-1-02, L04-1-05).** Giới hạn của Bài 03 phải mở đầu chuỗi nhưng không lên mặt trang ở dạng phát biểu. Ba ý ($n^3$; phương trình phi tuyến; chỉ kiểm được ứng viên) chỉ có ở hình chưa đặc tả và trong lời giải L04-1-08. Cách sửa: ưu tiên 1.
- **B (L04-1-07 → L04-1-08).** Storyboard ghi L04-1-08 "nối thẳng từ bảng của L04-1-06", nhưng L04-1-07 nằm chen giữa. CartPole xuất hiện mà không có nguồn. Cách sửa: hộp câu hỏi mở bằng "Bài thực hành …" (ưu tiên 3).
- **C (L04-1-06, L04-1-07).** Bước 2–3 của bài toán 2 thực chất nằm ở mạch 1 nhưng gắn nhãn bài toán 1. Mặt trang không cho biết ứng dụng nào thuộc bài toán nào. Cách sửa: thêm hàng "cần tìm" (ưu tiên 4). Ngoài ra, L04-4-03 nên dẫn lại một ứng dụng có nguồn của L04-1-07 (Golabi hoặc Schneider) và giữ CartPole làm một dòng kết quả.
- **R (L04-1-05).** Bài toán điều khiển được phát biểu như thể $\pi_*$ chắc chắn tồn tại, trong khi bài này chứng minh sự tồn tại ở mạch 4. Cách sửa: thêm "Lưu ý:" (ưu tiên 1).

**Ghi nhận cho mạch 2 và 4, không tính vào điểm mạch này (D).** Ý tưởng (L04-2-02, L04-4-04) đứng trước một phần tính chất (L04-2-03–06, L04-4-05–06). Nếu giữ thứ tự này, trang ý tưởng chỉ nên dựa vào tính chất đã nêu trước nó: L04-2-01 "điểm bất động" và $Q_V$. Các tính chất sau nó đóng vai bảo đảm cho listing.

**Ranh giới với Bài 02–03**
- Giả thiết ở L04-1-02 khớp ghi chú ✓.
- L04-1-02 không định nghĩa lại $v_*$ ✓.
- $q_\pi$ và thứ tự chính sách chưa được nhắc ở mạch 1. Không sao, miễn là chúng được "Nhắc lại:" ở L04-4-04 và L04-4-05.
- Chuỗi tồn tại đi đúng hướng: L04-4-10–13 chứng minh trước, L04-5 mới dùng tính co của $T_*$ ✓. Chỗ hở duy nhất là cách phát biểu ở L04-1-05 (R).

---

## 4. Câu hỏi cho tác giả

1. **Trang L04-1-09** chỉ có hộp câu hỏi theo NT11, nên không trừ điểm. Lý do của chữ "phép lặp" vì thế phải nằm ở L04-1-08 hoặc ở hình L04-1-04. Tác giả có đồng ý đặt nó ở đó không?
2. **Bước 8 của NT-RL-14 đòi độ chệch–phương sai.** Quy hoạch động dùng $p$ chính xác nên không có phương sai. Nên ghi một dòng như vậy ở L04-2-10 và L04-4-13, hay bỏ hẳn mục này cho Bài 04?
3. **`order_check.py` buộc mỗi trang chỉ mang một số bài toán**, nên L04-1-06 và L04-1-07 đang gắn nhãn bài toán 1 dù nội dung phục vụ cả hai. Có thể cho phép `data-bai-toan="1 2"` ở mạch mở đầu không? Đây là ràng buộc của công cụ, không phải luật cố định.

---

## 5. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy vì sao cần với bài toán 2 ($2^{324}$), nhưng giới hạn của bài toán 1, tính phi tuyến và vì sao phải là "phép lặp" thì không rút ra được từ L04-1-02, L04-1-05, L04-1-08. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: hai bài toán có đầu vào, đầu ra rõ ở L04-1-05, nhưng phải đoán $v_*$, cách làm của Bài 03 với bài toán điều khiển, và ý nghĩa của hình chưa đặc tả. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng giới hạn của Bài 03 không mở đầu chuỗi (A), L04-1-07 → L04-1-08 chuyển đột ngột (B), và bước 2–3 của bài toán 2 bị gắn nhãn sai bài toán (C). |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: có hình xe đua và bảng ứng dụng, nhưng chỗ khác nhau giữa hai phương trình chưa được vẽ, hình hai bài toán chưa đặc tả, và màu vàng ở L04-1-07 phải đọc kèm chữ ở chỗ khác. |
| Liên kết ví dụ–toán | 7 | Mốc 7: bảng xe đua đúng nhưng không nối với số hạng nào của hai phương trình ở L04-1-02; các giá trị không có đường tính và $P_\pi$ không có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7: "$\pi_1$ tối ưu" thiếu bước chứng nhận nên có vẻ như liệt kê là đủ, và "$\pi_*$" được giả thiết tồn tại mà không có dòng lưu ý. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: chỉ giới hạn "liệt kê" dẫn rõ tới thuật toán sau; hai giới hạn "$n^3$" và "có phép lấy cực đại" chưa lên mặt trang nên chưa sinh ra đánh giá lặp và lặp giá trị. |
