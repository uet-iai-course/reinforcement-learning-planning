# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `da8c532` cộng thay đổi chưa commit; 71 trang (L01-1-09, L01-1-03, L01-1-05, L01-1-10, L01-2-01, L01-2-07, L01-3-07, L01-3-08, L01-3-01, L01-4-09, L01-4-01, L01-4-12, L01-5-01, L01-5-10, L01-6-11, L01-6-12, L01-6-01, L01-1-06, L01-1-08, L01-5-02, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-5-09, L01-6-09, L01-6-10, L01-3-02, L01-3-03, L01-4-06, L01-5-03, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-1-02, L01-1-04, L01-1-07, L01-2-03, L01-2-02, L01-2-04, L01-2-05, L01-2-06, L01-3-04, L01-3-05, L01-3-06, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-07, L01-4-08, L01-4-10, L01-4-11, L01-6-02, L01-6-03, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05, L01-7-06).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 01, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang bảng, mục tiêu, nội dung, tổng kết, tài liệu tham khảo trần 60. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ; sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 01: kế hoạch chung (`storyboard-chung.md`)

Đầu vào là storyboard 71 trang, 7 mạch, đối chiếu với `ghi-chu.md`. Phần kể lại chỉ dùng mục "Mặt trang" và hình dự kiến. Ghi chú diễn giả không được dùng, vì người chấm không đọc phần đó.

---

## 1. Kể lại như sinh viên

### 1.1 Ý đồ của phần này

"Bài hỏi người chơi X trong Tic-tac-toe học chọn nước tốt bằng cách nào, khi X không biết đối thủ O chơi ra sao và chỉ biết thắng thua ở cuối ván. Việc này cần giải vì cách làm trực tiếp, vẽ cây trò chơi từ thế cờ $p$, chỉ cho xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$ khi giả sử O chọn đều. Nếu O luôn thắng ngay khi được thì xác suất sau X 1 thành $0$, mà X lại không biết O. Bài đi từ thế cờ $p$ và câu hỏi đó, viết ván thành một dãy tương tác, đo kết quả bằng lợi tức, rồi định nghĩa giá trị và thấy rằng tính giá trị cần mô hình của O. Từ đó bài dựng một thuật toán học bảng giá trị từ các ván đã chơi, rồi thêm thăm dò để không bỏ sót nước tốt."

Những chỗ không rút ra được từ trang chiếu:
- Vì sao phải mô tả ván bằng tác tử và môi trường trước khi giải (`L01-2-00`). Dòng dẫn chỉ nêu việc của mạch ("hai bên: bên chọn nước và bên phản hồi"), không nêu lý do (không cần biết O).
- Vì sao có lợi tức rồi vẫn cần chính sách và giá trị (`L01-4-00`). Lý do "lợi tức chỉ có sau ván, còn X phải chọn trước khi đi" chỉ nằm ở ghi chú diễn giả.
- Bốn ứng dụng ở `L01-1-10` không có nguồn trên trang.

### 1.2 Các phương pháp và thuật toán

**(a) Cây trò chơi, rồi phân tích một bước (mốc so sánh)**
- *Ý tưởng:* liệt kê mỗi nước của X và mỗi nước trả lời của O, rồi lấy trung bình kết quả.
- *Các bước:* ở $p$, với mỗi ô trống của X, xét ba ô O có thể đánh, mỗi ô xác suất một phần ba. Ở thế cờ sau đó, ghi 1 nếu X thắng (khi X thắng ngay nếu được), ghi 0 nếu không. Lấy trung bình ba số, rồi chọn nước có trung bình lớn nhất, ở đây là ô 9.
- *Vì sao giải được:* cách này cho đúng xác suất thắng khi biết cách chơi của O.
- *Giới hạn:* cần biết O. Mô hình sai thì chọn ô 1 thay vì ô 9 (`L01-1-08`, `L01-4-10`, `L01-4-12`).
- *Không rút ra được từ trang chiếu (`L01-4-05`):* vì sao hàng "4, O 6" có giá trị $0$. Bảng không nói rằng ba con số mỗi hàng chính là các lá của cây ở `L01-1-07`, nên sinh viên phải tự đối chiếu.

**(b) Học giá trị thế cờ bằng sai phân thời gian (Thuật toán 01.20)**
- *Ý tưởng:* X giữ một bảng số cho các thế cờ ngay sau nước của mình. Sau mỗi nước kế tiếp, X kéo số của thế cờ trước về phía số của thế cờ vừa tới.
- *Các bước:*
  1. Bảng ban đầu rỗng.
  2. Ở mỗi lượt đi, X thử từng ô trống. Thế cờ gặp lần đầu được ghi số ban đầu: 1 nếu X vừa thắng, 0 nếu bàn đầy, 0,5 trong các trường hợp còn lại.
  3. X chọn thế cờ có số lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
  4. Nếu ván đã có một thế cờ trước, số của thế cờ đó được kéo một phần $\alpha$ về phía số của thế cờ vừa chọn.
  5. X vừa thắng hoặc bàn đầy thì dừng.
  6. O đánh. Nếu O thắng hoặc bàn đầy, số của thế cờ vừa chọn được kéo về 0 và ván dừng. Nếu không, thế cờ vừa chọn được nhớ làm thế cờ trước.
- *Vì sao giải được:* thuật toán không cần $\sigma$. Nó "thay kỳ vọng theo mô hình bằng thế cờ thật sự xảy ra tiếp trong ván" (`L01-5-02`). Ván thua kéo $V(\tilde s_1)$ xuống 0,25, ván thắng kéo $V(\tilde s_4)$ lên 0,75.
- *Khác phương pháp trước:* không lấy trung bình trên mọi nước trả lời của O, chỉ dùng nước O thật sự đánh. Thuật toán chỉ sửa các thế cờ X đã đi qua và cần nhiều ván.
- *Không rút ra được từ trang chiếu:*
  - `L01-5-01`: vì sao bảng ghi trên **thế cờ sau nước đi** mà không ghi trên thế cờ đến phiên X. Lý do "nước của O chỉ dựa vào $\tilde s_a$, nên giá trị của nước $a$ chỉ phụ thuộc $\tilde s_a$; X lập được $\tilde s_a$ bằng luật" chỉ ở ghi chú diễn giả.
  - `L01-5-01`: vì sao thế cờ X vừa thắng được ghi **1**, trong khi `L01-4-03` ghi "Lượt đã kết thúc: $v_\pi=0$". Cách tính $1+0$ chỉ có ở ghi chú diễn giả, nhưng `L01-7-04` câu 1 lại hỏi đúng điều này.
  - `L01-5-02`, `L01-5-04`: vì sao kéo về số của *một* ván lại tiến tới xác suất thắng. Ý "nhiều lần dời một phần là trung bình của nhiều ván, trung bình đó về kỳ vọng ở (4.1)" không có trên trang.
  - `L01-5-04`: phần thưởng $R_{t+1}$ của (4.1) đi đâu trong (5.1).
  - `L01-5-05`: trong (5.1), $\tilde s$ là thế cờ **cũ** và $\tilde s'$ là thế cờ mới. Trong `CHƠI-MỘT-VÁN`, $\tilde s$ là thế cờ **mới** và $\tilde s_{\text{trước}}$ là thế cờ cũ. Trong `CẬP-NHẬT-GIÁ-TRỊ(s̃, m)`, $\tilde s$ lại là thế cờ cũ. Không trang nào nói cách đổi tên này.

**(c) Nước ε-tham lam (Thuật toán 01.23)**
- *Ý tưởng:* phần lớn các lần, X chọn nước tham lam. Thỉnh thoảng, với xác suất $\varepsilon$, X chọn đều một ô bất kỳ. Nước chọn ngẫu nhiên mà kém hơn thì không được dùng để sửa thế cờ trước nó.
- *Các bước:* tìm nước tham lam; với xác suất $\varepsilon$ thì chọn đều một ô trống; đánh dấu nước là "thăm dò" nếu số của nó nhỏ hơn số lớn nhất; nước thăm dò thì bỏ qua lần kéo thế cờ trước; các bước còn lại như (b).
- *Vì sao giải được:* mọi nước có xác suất dương. Ô 9 có xác suất 0,05, trung bình được thử sau 20 lần chọn, nên $V(\tilde s_9)$ có dữ liệu (0,75 sau một ván).
- *Khác phương pháp trước:* đổi hai dòng và thêm tham số $\varepsilon$.
- *Không rút ra được từ trang chiếu:*
  - `L01-6-05`: **vì sao** bỏ qua cập nhật sau nước thăm dò. Trang chỉ nói "không dời". Lý do chỉ xuất hiện ở lời giải bài tổng hợp `L01-6-12` (c).
  - `L01-6-07`: lượt chạy tay không chạy qua dòng đổi "và không thăm dò", vì ván bắt đầu ở $p$, chưa có thế cờ trước. Trước bài tập, sinh viên không thấy lần bỏ qua nào.
  - `L01-6-08`: vì sao mỗi giả thiết hội tụ đều cần.

### 1.3 Các công thức chính

| Trang | Công thức | Kể lại từ mặt trang |
|---|---|---|
| `L01-2-04` | $O_0,A_0,R_1,\dots$ | Kể được: (1) X thấy gì, (2) X chọn gì, (3) môi trường đánh giá ra sao. Thay số $p,4,0,q,6,1$. |
| `L01-3-03` | $G_t=R_{t+1}+G_{t+1}$ | Kể được: thưởng ngay sau nước cộng lợi tức của phần ván còn lại. Bảng `L01-3-05` tính ngược từ $G_T=0$. |
| `L01-4-03` | $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ | Kể được là kỳ vọng của lợi tức. Trung bình lấy theo nước X chọn theo $\pi$ và nước O theo $\sigma$, nhưng ý này chỉ có ở chú giải của `L01-4-06`. |
| `L01-4-06` | (4.1), (4.2) | (1) thưởng kế tiếp, (2) giá trị nơi đến; kỳ vọng theo luật và $\sigma$. Thừa số $\pi(a\mid s)$ của (4.2) không có chú giải, chỉ hiểu được nhờ `L01-4-07` dòng 3. Dòng thay số của (4.2), $v_{\pi_w}(p)=\tfrac23$, nằm ở trang trước. |
| `L01-4-08` | $a^*\in\arg\max\dots$ | Kể được, có thay số $a^*=9$. |
| `L01-5-04` | (5.1) | (1) giá trị cũ, (2) bước học, (3) mục tiêu; $\delta$ là sai số; giá trị mới là giá trị cũ cộng $\alpha\delta$. **Không rút ra được:** vì sao mục tiêu không có số hạng phần thưởng. |
| `L01-6-04` | $\Pr(a=4)=1-\varepsilon+\tfrac\varepsilon4$ | Kể được: nhánh tham lam cộng phần của nhánh ngẫu nhiên rơi đúng ô 4; 0,85 và 0,05. |

### 1.4 Chỗ cần sửa trước hết (để sinh viên tự kể lại được)

| Thứ tự | Trang | Thiếu | Sửa (chi tiết ở mục 4) |
|---|---|---|---|
| 1 | `L01-5-01` | lý do dùng thế cờ sau nước đi; vì sao khởi tạo $1=1+0$ | Đ7 |
| 2 | `L01-6-05`, `L01-6-07` | lý do bỏ qua cập nhật; chạy tay không gặp dòng đổi | Đ15, Đ16 |
| 3 | `L01-5-04`, `L01-5-05` | $R_{t+1}$ biến mất; $\tilde s$ đổi vai giữa (5.1) và listing | Đ8, Đ9 |
| 4 | `L01-2-00`, `L01-4-00` | lý do mở mạch | Đ2 |
| 5 | `L01-4-05` | đường tính ba số mỗi hàng | Đ4 |

---

## 2. Mạch truyện của cả bài

### 2.1 Thứ tự các mạch

Thứ tự bài toán → tác tử/môi trường → lợi tức → chính sách, giá trị, mô hình → TD → ε-tham lam → tổng kết là đúng logic (theo chương 1 của Sutton và Barto). Mỗi khái niệm đều được dùng ở mạch sau, và cả bài giữ một ví dụ chung ($p$, $q$, hai ván). Hai điểm yếu về nhịp:
- Ba mạch khái niệm dài 30 trang, khoảng 53 phút, trước khi có thuật toán. Riêng mạch 4 có 13 trang. Kết luận "phải học vì thiếu $\sigma$" (`L01-4-12`) đến sau hai trang bên lề là `L01-4-09` (đổi mã hóa) và `L01-4-10`.
- `L01-3-07`, `L01-3-08` (phát biểu đầy đủ bài toán, định nghĩa $\tilde s$ và $\sigma$) nằm cuối mạch "Phần thưởng và lợi tức" nhưng không thuộc chủ đề đó. Ký hiệu $\tilde s$ được định nghĩa ở `L01-3-07` và chỉ được dùng lại ở `L01-5-01`, cách hơn 15 trang.

### 2.2 Câu hỏi và đầu ra của từng mạch (đọc trên mặt trang)

| Mạch | Câu hỏi sinh viên thấy được | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | `L01-1-09`: học chọn nước thế nào khi kết quả chỉ biết ở cuối ván | $\tfrac23,\tfrac13,\tfrac23,1$ khi biết $\sigma$; với O khác thì thành 0 | Rõ. Trang cuối của mạch lại là bảng ứng dụng, không phải câu hỏi. |
| 2 | không có trên trang; `L01-2-01` mở bằng một ván | dãy $O_0=p,\dots,R_2=1$; bốn khác biệt | Đầu ra rõ, câu hỏi thiếu. |
| 3 | `L01-3-01`: nước đầu nhận $0$ ở cả hai ván | $G_0=1$ và $0$; hệ thức; $\mathbb E[G_0]$ là xác suất thắng | Tốt. Hai trang cuối lệch chủ đề. |
| 4 | không có câu mở; `L01-4-01` là bảng | $v(q)=1$ và $\tfrac12$; (4.1); $a^*=9$; phải có $\sigma$ | Câu kết `L01-4-12` mạnh, câu mở yếu. |
| 5 | dòng dẫn và `L01-4-12` | 0,25; 0,75; listing | Tốt. |
| 6 | dòng dẫn và `L01-6-01` | 0,85 và 0,05; $V(\tilde s_9)=0{,}75$; hội tụ có điều kiện | Tốt, trừ lý do của quy tắc bỏ qua. |
| 7 | lặp lại câu hỏi trung tâm | kết luận có điều kiện; bảng phương pháp | Khớp mở đầu. |

### 2.3 Liên kết giữa các mạch

| Liên kết | Trên mặt trang? | Nhận xét |
|---|---|---|
| 1 → 2 | Không. Ý "mô tả ván mà không cần biết O" chỉ ở ghi chú diễn giả `L01-2-00`. | Chuyển đột ngột từ bảng ứng dụng sang "hai bên". |
| 2 → 3 | Có: hàng "trễ: 1 đến ở chuyển thứ hai" (`L01-2-07`), rồi `L01-3-01`. | Tốt. |
| 3 → 4 | Không. `L01-3-08` kết bằng bảng luật một bước. | Thiếu lý do. |
| 4 → 5 | Có: `L01-4-12` (C) "Kỳ vọng trong (4.1) lấy theo $\sigma$". | Tốt. |
| 5 → 6 | Có: `L01-5-08` (hội tụ), `L01-5-09`, `L01-6-01`. | Tốt, nhưng `L01-5-10` (tự chơi) chen giữa và nhắc một kết quả hội tụ chưa học. |
| 6 → 7 | Có. | Tốt. |

---

## 3. Kiểm trình tự học phần (NT-RL-14)

| Yêu cầu | Nơi | Kết quả |
|---|---|---|
| Khung mạch 1: bìa (12 âm tiết), tiên quyết, mục tiêu, nội dung, vấn đề trung tâm | `L01-1-01` … `L01-1-04`, `L01-1-09` | Đạt |
| Bài toán → ví dụ → ứng dụng **có nguồn** | `L01-1-05` … `L01-1-10` | **Lệch:** nguồn chỉ ở ghi chú diễn giả. Trang vấn đề trung tâm chen giữa ví dụ và ứng dụng. |
| Mạch khái niệm: vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 4 | **Lệch:** mạch 2 không nêu vấn đề, và câu kiểm tra `L01-2-03` đứng trước trang vận dụng `L01-2-04`. Ở mạch 3, kiểm tra `L01-3-04` đứng trước vận dụng `L01-3-05`, và mạch kết bằng một định nghĩa mới (`L01-3-07`, `L01-3-08`) không có vấn đề hay trực giác. Ở mạch 4, `L01-4-09` nằm ngoài chu trình. |
| Tính chất của bài toán sinh ra thuật toán | `L01-5-01` | **Lệch:** tính chất then chốt ("(4.1) chỉ phụ thuộc $\tilde s_a$") không có trên mặt trang. |
| Ý tưởng kèm một cập nhật tính tay | `L01-5-02`, `L01-5-03` | Đạt |
| Listing đủ bước, có hàm con | `L01-5-05` | Đạt (hai cột, 14 và 13 dòng) |
| Chạy tay hiện dần ngay sau listing | `L01-5-06` | Đạt |
| Điểm cài đặt, không có mã | `L01-5-07` | Đạt |
| Đánh giá: điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí | `L01-5-08` | **Lệch:** thiếu điểm bất động và độ chệch–phương sai. |
| Câu hỏi và trang "Bài tập: …" của mạch 5 | `L01-5-09`, `L01-5-10` | Có, nhưng đề `L01-5-10` (a) nhắc "kết quả hội tụ cho đối thủ cố định", tức kết quả của `L01-6-08`. |
| Cải tiến mở bằng giới hạn cụ thể | `L01-6-01` | Đạt, có số. |
| Vòng rút gọn: ý tưởng, dòng đổi được tô, một bước chạy tay, đánh giá | `L01-6-04` … `L01-6-08` | **Lệch một phần:** lượt chạy tay không thực thi dòng đổi thứ hai. |
| Câu hỏi, bài tập, bài tổng hợp có lời giải | `L01-6-09` … `L01-6-12` | Đạt |
| Tổng kết định tính, có bảng phương pháp và câu hỏi | mạch 7 | Đạt (về sơ đồ neo, xem Câu hỏi cho tác giả) |

Các chỗ lệch trên được tính vào tiêu chí **Mạch dẫn dắt** (mục 4).

---

## 4. Điểm trừ và đề xuất (góc nhìn sinh viên)

Mỗi mục ghi mã trang và tiêu chí bị trừ, rồi đến cách sửa. Hình đề xuất được mô tả bằng lời.

### Ý đồ của mạch

- **Đ1. `L01-1-10`, `L01-1-09`** [Ý đồ; Mạch dẫn dắt]: ứng dụng không có nguồn trên trang, và mạch 1 kết bằng bảng ứng dụng.
  - *Sửa:* thêm cột "Nguồn" (Tesauro 1995; Mnih và cs. 2015; Silver và cs. 2016; Ouyang và cs. 2022), khoảng +12 âm tiết, còn dưới trần 60 của trang bảng.
  - Đảo thứ tự hai trang: `L01-1-10` lên trước `L01-1-09`. Cột "Tín hiệu học" ("thắng thua cuối ván") dẫn thẳng vào câu hỏi trung tâm, và câu hỏi thành trang cuối nối sang mạch 2. Thứ tự này cũng khớp bài toán → ví dụ → ứng dụng.
- **Đ2. `L01-2-00`, `L01-4-00`** [Ý đồ]: dòng dẫn nêu việc của mạch mà không nêu lý do.
  - *Sửa:* mạch 2: "Không biết O, ván vẫn viết được thành dãy: X chọn, phần còn lại phản hồi." Mạch 4: "Lợi tức chỉ có sau ván; trước khi đi, X cần một con số cho thế cờ." Mỗi dòng khoảng 17–18 âm tiết.

### Hiểu trực quan thuật toán

- **Đ7. `L01-5-01`** [Hiểu trực quan; Từ lý thuyết đến thuật toán]: không có lý do dùng thế cờ sau nước đi, không có lý do khởi tạo bằng 1.
  - *Sửa:* thay dòng "X giữ bảng $V$…" bằng hai dòng: "Nước của O chỉ dựa vào $\tilde s_a$, nên (4.1) của nước $a$ chỉ phụ thuộc $\tilde s_a$; X lập $\tilde s_a$ bằng luật." và "Khởi tạo theo (4.1): X thắng $1+0=1$; bàn đầy $0+0=0$; còn lại 0,5." Tổng khoảng 30 âm tiết, đúng trần trang có hình.
  - *Hình:* trong bốn bàn $\tilde s_a$, thêm mũi tên mảnh "O theo $\sigma$" từ mỗi bàn đi ra để thấy $\sigma$ chỉ tác động sau $\tilde s_a$.
- **Đ8. `L01-5-04`** [Hiểu trực quan; Liên kết ví dụ–toán]: thiếu lý do vì sao kéo về một ván lại hội tụ về kỳ vọng, và $R_{t+1}$ biến mất.
  - *Sửa:* thay "**Trực quan.** $\alpha=1$ chép mục tiêu; …" bằng "**Trực quan.** Giá trị mới là trung bình có trọng số của giá trị cũ và mục tiêu; qua nhiều ván, nó tiến về kỳ vọng ở (4.1)."
  - Thêm vào chú giải (3): "phần thưởng đã nằm trong $V(\tilde s')$".
- **Đ9. `L01-5-05`** [Hiểu trực quan]: $\tilde s$ đổi vai giữa (5.1) và listing.
  - *Sửa:* thêm chú thích ở dòng cập nhật: `CẬP-NHẬT-GIÁ-TRỊ(s̃_trước, V(s̃))  ▷ (5.1): s̃_trước là s̃ cũ, s̃ vừa chọn là s̃'`. Chú thích nằm trong khối `<pre>` nên không tính âm tiết.
- **Đ15. `L01-6-05`** [Hiểu trực quan; Trực quan hóa]: không có lý do của quy tắc bỏ qua, và hình dùng các chữ a–g trừu tượng.
  - *Hình:* vẽ lại Hình 1.1 trên ví dụ chung. Dãy bàn $p$ →(X 4, tham lam)→ $\tilde s_4$ →(O 1)→ $q$ →(X 9, nét đứt, nhãn "thăm dò"; X 6 vẽ mờ, nhãn "tham lam")→ thế cờ sau X 9. Mũi tên cập nhật từ $\tilde s_4$ bị gạch, nhãn "không dời".
  - *Chữ:* thay dòng thứ hai bằng: "Mục tiêu đo cách X chơi khi chọn nước tốt nhất; sau X 9, ván hòa vì nước thăm dò, không vì $\tilde s_4$." Khoảng 26 âm tiết.
  - Hình này trùng một phần câu (b) của bài tổng hợp, xem Đ16.
- **Đ16. `L01-6-07`** [Hiểu trực quan; Mạch dẫn dắt]: lượt chạy tay không gặp lần bỏ qua nào.
  - *Phương án A (đề xuất):* giữ ván X 9, O 1, X 6, vì nó cho thấy thăm dò mang lại dữ liệu đầu tiên. Thêm một hàng fragment cuối: "nếu nước sau cũng là thăm dò: $\tilde s_9$ không được dời". Đồng thời dùng hình ở Đ15 để lần bỏ qua có mặt trước bài tập.
  - *Phương án B:* chuyển lượt chạy tay sang ván $p$: X 4, O 1, X 9 (thăm dò), O 6. Ván này đi qua cả hai dòng đổi lẫn dòng 2.5. Khi đó phải đổi đề bài tổng hợp.

### Mạch dẫn dắt

- **`L01-1-08`** [Mạch dẫn dắt]: dòng "$255\,168$ ván" nêu kích thước như một giới hạn mà không nói gì tiếp. Học tăng cường của bài không giải giới hạn này: `L01-7-03` ghi "bảng lớn ở trò chơi lớn".
  - *Sửa:* đổi thành "O có thể đổi cách chơi giữa các ván", là giới hạn mà mạch 5 và mạch 6 thật sự xử lý. Kích thước để ở bảng tổng kết.
- **`L01-3-07`** [Mạch dẫn dắt; Trực quan hóa]: định nghĩa gộp ($\tilde s$, $\sigma$, $S_t$) không có hình.
  - *Hình mới, "một bước của ván":* năm bàn nhỏ trên một hàng. $p$ (nhãn $S_0$) →[X 4, $A_0$]→ $\tilde s_4$ (viền đậm, "thế cờ sau nước đi, đến phiên O") →[O 1, ngoặc "môi trường, theo $\sigma$"]→ $q$ ($S_1$, $R_1=0$) →[X 6, $A_1$]→ bàn X thắng ($R_2=1$, kết thúc).
  - *Chữ:* chỉ giữ "**Định nghĩa.** Thế cờ sau nước đi $\tilde s$: ngay sau nước của X, đến phiên O." và "O chọn theo $\sigma(\cdot\mid\tilde s)$, cố định, chưa biết; trong bài: chọn đều." Khoảng 28 âm tiết, không thêm trang.
  - Hình này dùng lại thu nhỏ ở `L01-5-02`.
- **`L01-4-09`** [Mạch dẫn dắt; Liên kết ví dụ–toán]: trang chen giữa nước tham lam và mô hình, với bốn hàng số không có đường tính.
  - *Sửa trong luật:* thay cột $(1,0,0)$ (trùng đáp số Bài tập 01.6) bằng cột "(thắng, hòa, thua)" và thêm một dòng tính cho nước 4: "O 1 → $q$: thắng hoặc hòa $\tfrac12$ mỗi bên; O 6 → thua hoặc hòa; O 9 → thua". Sinh viên khi đó thấy công thức $\Pr(\text{thắng})+r_{\text{thua}}\Pr(\text{thua})$.
  - Nếu theo TB25, rút trang thành một dòng kết quả (xem Câu hỏi cho tác giả).
- **Đ11. `L01-5-08`** [Mạch dẫn dắt; Cân bằng]: phần đánh giá thiếu điểm bất động và độ chệch–phương sai. Sửa với ba mục:
  - "**Bảo đảm:** $V$ đứng yên khi trung bình mục tiêu bằng $V(\tilde s)$, tức (4.1) với nước tham lam."
  - "**Lưu ý:** mục tiêu là một ước lượng (ban đầu 0,5), nên bị chệch; một ván thua kéo $V(\tilde s_1)$ xuống 0,25 dù xác suất thắng là $\tfrac23$."
  - "**Lưu ý:** mỗi cập nhật $O(1)$; bảng tối đa $3^9$ ô; luôn tham lam thì không bảo đảm hội tụ."
  - Bỏ dòng "Bộ nhớ" riêng. Tổng khoảng 40 âm tiết.
- **Đ12. `L01-5-10`** [Mạch dẫn dắt]: câu (a) nhắc kết quả hội tụ chưa học, và đề có thăm dò.
  - *Sửa:* viết lại (a) thành "Đối thủ của mỗi bên còn cố định không? Bài toán ở trang thuật toán còn đúng không?". Hoặc chuyển Bài tập 01.15 sang bài tập về nhà của mạch 6, và dùng ở `L01-5-10` một bài tập về chính phép cập nhật (xem Câu hỏi cho tác giả).
- **`L01-2-03`, `L01-3-04`** [Mạch dẫn dắt, nhẹ]: câu kiểm tra đứng trước trang vận dụng. Cách này chấp nhận được nếu câu hỏi có vai "dự đoán", nhưng cần một dòng nối ở trang vận dụng: "Đáp án (B) thấy rõ trên dãy:".
- **`L01-6-11`** [Mạch dẫn dắt]: đề không nói thuật toán chạy `CHƠI-MỘT-VÁN`$(p,\tilde s_{\text{đầu}})$, trong khi listing luôn truyền "không có". Thêm cụm này vào dòng dữ kiện.

### Trực quan hóa

- **Đ4. `L01-4-05`** [Trực quan hóa; Liên kết ví dụ–toán]: thay bảng bằng cây của `L01-1-07` tô lại. Mỗi lá ghi $v_{\pi_w}(S_{t+1})$ (1 hoặc 0, có nhãn ngắn "O thắng", "X đi tiếp"). Mỗi nút nước X ghi "$0+\tfrac13(1+1+0)=\tfrac23$". Dưới hình là dòng $v_{\pi_w}(p)=\tfrac14(\dots)=\tfrac23$. Sinh viên thấy ngay rằng phân tích một bước chính là cây hai tầng, với lá thay bằng giá trị.
- **Đ10. `L01-5-06`** [Trực quan hóa]: thêm một dải bàn nhỏ phía trên bảng: $p$ → $\tilde s_4$ → $q$ → bàn X thắng. Dưới $\tilde s_4$ ghi "0,5 → 0,75" (ô tô, nhãn "đổi"), dưới bàn thắng ghi "1". Trang thành trang có hình, trần 30, nên cần gọn cột "Tính" (bỏ chữ, giữ số).
  - Storyboard tự mâu thuẫn ở hình này: `L01-5-06` nói hình `bon-the-co-sau-nuoc-di-van-2.svg` "dùng ở `L01-6-01`", nhưng `L01-6-01` chỉ có bảng, còn mục 10 xếp hình này vào "Hình không dùng".
- **Đ13. `L01-6-01`, bỏ `L01-6-03`** [Trực quan hóa]: thay bảng bằng biểu đồ cột ghép theo bốn nước 1, 4, 6, 9.
  - Mỗi nước có một cột "$V$ sau hai ván" (0,25; 0,75; 0,5; 0,5) và một vạch "xác suất thắng khi X chơi tốt nhất" ($\tfrac23$, $\tfrac13$, $\tfrac23$, $1$). Dưới mỗi cột ghi "1 ván", "1 ván", "0 ván", "0 ván".
  - Khoảng cách ở ô 4 (đánh giá quá cao) và ô 9 (đánh giá quá thấp, chưa thử) hiện ngay trên hình.
  - Đổi tiêu đề cột "giá trị dưới $\pi_w$" thành "xác suất thắng khi chơi tốt nhất" để khớp thứ $V$ ước lượng.
  - Nhận xét của `L01-6-03` gộp thành một dòng dưới hình, nên bỏ được trang `L01-6-03`. Trang đó đang vượt trần 30 (31 âm tiết), và hình `explore-exploit.svg` không được mô tả.
- **Đ14. `L01-6-04`** [Trực quan hóa]: thêm một thanh xếp chồng dài 1. Đoạn 0,8 mang nhãn "nhánh tham lam → ô 4". Đoạn 0,2 chia bốn phần 0,05, ghi 1, 4, 6, 9. Ngoặc trên ô 4 ghi "0,85". Bỏ dòng chữ đầu để vừa trần 30.
- **Đ17. `L01-6-08`** [Trực quan hóa; Cân bằng trực giác–chứng minh]: viết lại thành bảng `Giả thiết | Thiếu thì` (trang bảng, trần 60):
  - đối thủ cố định | không có xác suất thắng cố định để tới
  - $\varepsilon>0$ giữ nguyên | có nước không bao giờ thử ($V(\tilde s_9)$ đứng ở 0,5)
  - bước học giảm dần | giá trị dao động theo từng ván
  - không cập nhật sau nước thăm dò | giá trị kéo về cách chơi có thăm dò
  - Kèm dòng "**Bảo đảm:** … (Sutton và Barto 2018, §1.5)". Mỗi giả thiết khi đó có trực giác trên ví dụ.

### Liên kết ví dụ–toán

Ngoài Đ4, Đ8 và `L01-4-09`: ở `L01-4-06`, dòng thay số "$a=9$: …" mới chỉ thay số cho (4.1). Thêm "(4.2) ở $p$: $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$" hoặc một tham chiếu ngắn sang `L01-4-05`, để cả hai công thức có dòng thay số trên cùng trang.

### Cân bằng trực giác–chứng minh

Ngoài Đ11 và Đ17: ở `L01-4-04`, dòng "**Chứng minh.** Diễn biến từ bước $t$ chỉ phụ thuộc thế cờ hiện tại" chỉ là ý tưởng. Đổi nhãn thành "**Ý tưởng chứng minh.**" (nhãn nằm trong danh sách được phép).

### Từ lý thuyết đến thuật toán

Ngoài Đ7: hàm con `GIÁ-TRỊ-BAN-ĐẦU` không gắn với tính chất nào trên trang. Sau Đ7, hàm này gắn với (4.1), vì $R_{t+1}+v=1+0$.

### Cân đối trang

Các sửa đổi giữ số trang: bỏ `L01-6-03` (−1). Mọi hình mới đặt trên trang có sẵn. Tổng còn 70 trang, nếu listing `L01-5-05` phải tách hai trang thì là 71, vẫn trong trần 72.

---

## 5. Kiểm luật mật độ, nhãn và văn phong (phải sửa, không tính điểm riêng)

- **Nhãn ngoài danh sách được phép:** "Giới hạn:" (`L01-1-05`, đổi thành "Lưu ý:"); "Bài toán:" (`L01-5-05`, gộp vào "Đầu ra:"); "Chi phí:", "Bộ nhớ:", "Hội tụ:" (`L01-5-08`, xem Đ11); "Bước học cố định:" (`L01-6-08`, đổi thành "Lưu ý:").
- **Trang có hình vượt trần 30:** `L01-1-02` có 38 âm tiết kèm hình bàn số. Chuyển "Nhắc lại: học có giám sát…" lên mặt trang `L01-2-06`, hoặc bỏ hình. `L01-6-03` có 31 âm tiết, xử lý bằng Đ13.
- **Trang "Bài tập" tính trần 60:** luật không có loại trang này trong nhóm 60, nên áp trần 40. Đang vượt: `L01-5-10` (khoảng 55), `L01-6-10` (khoảng 45), `L01-6-11` (khoảng 56). Cách sửa: chuyển diễn biến ván của `L01-6-11` thành bảng `Nước | Loại | Thế cờ` (trang bảng) và rút gọn đề hai trang còn lại.
- **Nhiều hơn một phần tử mới trên một trang:** `L01-2-05` (trạng thái/quan sát và lịch sử); `L01-3-07` ($\tilde s$, $\sigma$, $S_t$; sửa bằng hình "một bước của ván" ở mục 4); `L01-4-11` (mô hình, lập kế hoạch, có mô hình/phi mô hình). Ở `L01-4-11`, nên bỏ "lập kế hoạch" khỏi cả mặt trang lẫn ghi chú diễn giả, chỉ giữ "mô hình" và "phi mô hình".
- **Hơn 4 ký hiệu nội dòng:** `L01-2-02` ($t$, $O_t$, $A_t$, $R_{t+1}$, $O_{t+1}$), `L01-4-03`, `L01-6-11`.
- **Phương án dự phòng "chuyển sang ghi chú diễn giả"** (`L01-1-05`, `L01-1-08`, `L01-2-02`, `L01-4-11`, `L01-6-03`) trái luật "ghi chú diễn giả không chứa ý mà mặt trang thiếu". Nhiều ghi chú hiện đã mang ý không có trên trang: nguồn ứng dụng, $3^{50}$, "thử và sai", lý do của bốn giả thiết, TD-Gammon dùng mạng nơ-ron. Phải đưa lên mặt trang hoặc xóa khỏi ghi chú.
- **Tên tiếng Anh ở lần đầu** chưa có trên mặt trang: lợi tức (return), chính sách (policy), thế cờ sau nước đi (afterstate), sai phân thời gian (temporal difference).

---

## 6. Câu hỏi cho tác giả

1. **`L01-4-09` và TB25.** Điều phối viên yêu cầu giữ trang này. Trang dùng một cách tham số hóa thứ hai (X đi tiếp theo $\pi_u$, mã hóa $(1,0,-1)$) với bảng bốn hàng. Muốn mọi con số có đường tính thì phải tính tay đầy đủ một ví dụ thứ hai, trái TB25. Tác giả chọn cách nào: rút thành một dòng kết quả theo TB25, hay giữ bảng với chỉ một hàng có đường tính như đề xuất ở mục 4? Điểm trừ "con số không có đường tính" được tính trong phạm vi cách sửa thứ hai.
2. **Sơ đồ neo (`L01-7-01`).** TB32 nói sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến. Sơ đồ sáu khối có thêm ba khối khái niệm ở giữa. Tác giả có chấp nhận dạng này cho bài khái niệm không? Mục này không tính vào điểm.
3. **Bài tập cuối mạch 5 (`L01-5-10`).** Nếu chuyển Bài tập 01.15 (tự chơi) sang mạch 6, thì bài nào trong `exercises.md` luyện đúng phép cập nhật (5.1) để đặt ở `L01-5-10`? Storyboard cũng ghi số bài chưa chắc (01.14 hay 01.15, 01.16 hay 01.17).
4. **Lượt chạy tay của cải tiến (Đ16).** Phương án A giữ ván thăm dò ở $p$ và thêm hình ví dụ chung cho quy tắc bỏ qua. Phương án B đổi lượt chạy tay sang ván có lần bỏ qua và phải đổi bài tổng hợp. Tác giả chọn phương án nào?

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: câu hỏi trung tâm và lý do của mạch 5, 6 đọc được từ trang, nhưng lý do mở mạch 2 và mạch 4 chỉ nằm ở ghi chú diễn giả (`L01-2-00`, `L01-4-00`), và ứng dụng không có nguồn (`L01-1-10`). |
| Hiểu trực quan thuật toán | 7,5 | Mốc 8, hạ 0,5: kể được các bước và vì sao TD bỏ được mô hình của O, nhưng lý do dùng thế cờ sau nước đi và khởi tạo 1 (`L01-5-01`), lý do bỏ qua cập nhật (`L01-6-05`) đều thiếu, và lượt chạy tay `L01-6-07` không chạy dòng đổi. |
| Mạch dẫn dắt | 7,5 | Mốc 8, hạ 0,5: phần lớn trang đẩy câu hỏi thêm một bước, nhưng có nhiều chỗ lệch NT-RL-14: ứng dụng không nguồn, đánh giá `L01-5-08` thiếu điểm bất động và độ chệch–phương sai, bài tập `L01-5-10` nhắc kết quả chưa học, `L01-3-07`/`L01-3-08` và `L01-4-09` lệch chủ đề. |
| Trực quan hóa | 7,5 | Mốc 8, hạ 0,5: hình `L01-1-07`, `L01-5-02` mang ý chính, nhưng một bước của ván (`L01-3-07`), phân tích một bước (`L01-4-05`), giới hạn (`L01-6-01`), xác suất ε (`L01-6-04`) còn viết bằng chữ hay bảng, và hình quy tắc bỏ qua (`L01-6-05`) dùng chữ a–g trừu tượng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mọi công thức chính có dòng thay số trên ví dụ chung, nhưng $R_{t+1}$ biến mất khỏi (5.1) mà không có giải thích (`L01-5-04`), và số ở `L01-4-05`, `L01-4-09` không có đường tính. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 01.9 và 01.16 có cả trực giác lẫn ý tưởng chứng minh, nhưng kết quả hội tụ `L01-6-08` không có trực giác nào trên mặt trang, và `L01-5-08` thiếu điểm bất động. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: `CHỌN-NƯỚC-THAM-LAM` và `CẬP-NHẬT-GIÁ-TRỊ` gắn với Định nghĩa 01.17 và (4.1), nhưng `GIÁ-TRỊ-BAN-ĐẦU` và lựa chọn thế cờ sau nước đi không gắn với tính chất nào trên mặt trang (`L01-5-01`). |
