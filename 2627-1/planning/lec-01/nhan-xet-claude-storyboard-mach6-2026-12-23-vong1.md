# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thăm dò bằng nước ε-tham lam", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 15 trang (L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-00, L01-5-10, L01-5-06, L01-7-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Thăm dò bằng nước ε-tham lam", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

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
- Ngoại lệ (NT11): trang "Vấn đề trung tâm" ở mạch mở đầu chỉ có một hộp "Câu hỏi:"; câu trả lời có điều kiện của từng mạch nằm ở ghi chú diễn giả của trang đó và ở trang kết luận của "Tổng kết". Không trừ điểm vì trang này thiếu câu trả lời.
- Trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" được trần 50 âm tiết.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Mạch 6 "Thăm dò bằng nước ε-tham lam" (L01-6-00 … L01-6-11)

## Kể lại như sinh viên

*(Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của phần này

Mạch 5 đã chơi hai ván và học được bảng V. Theo bảng này, ở thế cờ $p$ ô 4 cao nhất (0,75), nhưng nếu X chơi tốt nhất thì ô 4 lại thắng ít nhất (1/3). Ô 9 thì thắng chắc mà V chỉ 0,5 và chưa có ván nào (L01-6-01). Người chơi luôn chọn nước có V lớn nhất nên có thể không bao giờ thử ô 9. Phần này đặt tên cho vấn đề (khai thác, thăm dò), sửa cách chọn nước: thỉnh thoảng chọn ngẫu nhiên (nước ε-tham lam), và sửa cách cập nhật: không cho nước thăm dò làm mục tiêu cho thế cờ trước nó. Sau đó chạy tay một ván và kết thúc bằng bảo đảm hội tụ khi đủ bốn giả thiết.

Những chỗ không kể lại được:
- **Vì sao V(s̃₉) không tự sửa được:** không rút ra được từ trang chiếu (L01-6-01). Trang không nói "V của một ô chỉ đổi khi X đi ô đó". Trang cũng không nhắc quy tắc phá hòa, nên không hiểu vì sao ô 6 và ô 9 cùng 0,5 mà ô 9 không được chọn.
- **Vì sao gọi là "xung đột" khai thác và thăm dò, thăm dò tốn gì:** không rút ra được từ trang chiếu (L01-6-02, L01-6-07).
- **Sau ván thăm dò, vấn đề ở L01-6-01 đã được giải chưa:** không rút ra được từ trang chiếu (L01-6-06). V(s̃₉) lên 0,75, bằng V(s̃₄), rồi trang dừng. Sinh viên không biết ô 9 có thành nước được chọn hay không.

### 2. Các phương pháp và thuật toán

**(a) Nước luôn tham lam** (mốc so sánh, nhắc lại từ mạch 5). Luôn chọn nước có V lớn nhất. Giới hạn nằm ở L01-6-01.

**(b) Nước ε-tham lam (L01-6-03)**
- *Ý tưởng:* phần lớn thời gian đi nước tốt nhất theo bảng, thỉnh thoảng bốc ngẫu nhiên một nước.
- *Các bước bằng lời:* tìm nước tham lam. Rút thăm: với phần 1−ε thì lấy nước tham lam; với phần ε thì chọn đều một ô trống, có thể trùng ô tham lam. Nếu nước được chọn có V thấp hơn nước tham lam thì đánh dấu là nước thăm dò.
- *Vì sao giải được vấn đề:* nước nào cũng có xác suất dương ("Trực quan."), nên ô 9 rồi sẽ được thử.
- *Khác nước luôn tham lam ở:* có thêm nhánh ngẫu nhiên.
- *Chỗ thiếu:* "rồi sẽ được thử" là sau bao lâu thì không rút ra được từ trang chiếu (L01-6-03); ghi chú có số "trung bình 20 lần qua $p$". Thêm nữa, L01-6-06 dùng cụm "nhánh ε" nhưng thanh xác suất ở L01-6-03 chỉ ghi "nhánh tham lam".

**(c) Học giá trị với nước ε-tham lam (L01-6-04 … L01-6-06)**
- *Ý tưởng:* học như mạch 5, nhưng chọn nước bằng ε-tham lam và không dời V của thế cờ trước khi nước vừa đi là nước thăm dò.
- *Các bước bằng lời:* mỗi lượt của X, chọn nước bằng ε-tham lam và biết nước đó có phải thăm dò không. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời V của thế cờ trước về phía V của thế cờ vừa tới. Còn lại "giữ nguyên".
- *Phần "giữ nguyên" không kể lại được:* O kết thúc ván thì sao; thế cờ vừa thăm dò có thành "thế cờ trước" của lượt sau không. Không rút ra được từ trang chiếu (L01-6-05). Ý sau chỉ đoán được qua ô "thế cờ trước s̃₉" ở L01-6-06.
- *Vì sao bỏ qua:* mục tiêu đo cách X chơi tốt nhất. Ván xấu đi là do chính nước thăm dò, không do thế cờ trước (L01-6-04).
- *Chỗ thiếu ở L01-6-04:* không rút ra được vì sao X 9 ở $q$ là nước thăm dò, vì hình không ghi V sau X 6 = 1 và V sau X 9 = 0,5. Cũng không rút ra được "ván hòa" từ đâu ra, vì hình dừng ở "thế cờ sau X 9".
- *Khác Thuật toán 01.20 ở:* hai dòng tô.
- *Chạy tay L01-6-06:* X đi 9 theo nhánh ε, O đi 1, X đi 6 theo nhánh tham lam, V(s̃₉) từ 0,5 lên 0,75. Có ba chỗ vấp:
  - Hàng thứ ba ghi CHỌN-NƯỚC-ε-THAM-LAM($q$). Nhưng $q$ là thế cờ *sau X 4, O 1*; ở đây X đã đi 9 rồi O đi 1, bàn còn ô 4 và ô 6. **Thế cờ này ghi sai.**
  - Không rút ra được vì sao mục tiêu là 1.
  - 0,75 không có đường tính.

### 3. Các công thức chính

- **$\Pr(a^*)=1-\varepsilon+\varepsilon/|\mathcal A(s)|$; $\Pr(a)=\varepsilon/|\mathcal A(s)|$ (L01-6-03).**
  - (1) $1-\varepsilon$: phần của nhánh tham lam, luôn rơi vào $a^*$.
  - (2) $\varepsilon/|\mathcal A(s)|$: phần của nhánh chọn đều chia cho mỗi nước. $a^*$ nhận cả hai phần.
  - Thay số ở $p$, ε = 0,2: 0,8 + 0,05 = 0,85 cho ô 4; mỗi ô 1, 6, 9 được 0,05.
  - Kết quả dùng để X rút nước theo phân phối đó.
  - $|\mathcal A(s)|$ là "số nước hợp lệ": không rút ra được từ trang chiếu (L01-6-03). Chỉ đoán được từ chữ "chia bốn phần" trong hình; ký hiệu không được gọi tên, và bảng ký hiệu chung cũng không có dòng $\mathcal A(s)$.
- **thăm dò ← V(s̃) < V(s̃\*) (L01-6-05).** So V của nước được chọn với V của nước tham lam; nếu nhỏ hơn thì tắt cập nhật cho thế cờ trước. Kể lại được từ L01-6-02.
- **Cập nhật (5.1) dùng ở L01-6-06, L01-6-11:** V mới = V cũ + α(mục tiêu − V cũ). L01-6-11 có dòng thay số; L01-6-06 chỉ có kết quả.
- **Bảo đảm hội tụ (L01-6-07).**
  - Kể lại được: đủ bốn giả thiết thì V tới xác suất thắng tối ưu.
  - Không rút ra được từ trang chiếu (L01-6-07):
    - "lệch về thăm dò": lệch thế nào;
    - "V dao động": vì sao;
    - vì sao đủ bốn giả thiết thì hội tụ: không có dòng trực quan nào;
    - nước tham lam cuối cùng có thành nước tốt nhất không.

---

## Kiểm trình tự NT-RL-14 (vòng rút gọn của cải tiến)

| Bước | Trang | Nhận xét |
|---|---|---|
| Giới hạn cụ thể của thuật toán trước | L01-6-01 | Đạt: có số, có hình. Thiếu cơ chế gây ra giới hạn. |
| Khái niệm | L01-6-02 | **Lệch:** đi phát biểu → ví dụ, không có trực giác (lợi ích ngay đổi lấy thông tin). |
| Ý tưởng kèm thay số | L01-6-03, L01-6-04 | Đạt ở L01-6-03 (thanh xác suất). L01-6-04 không có số (xem Câu hỏi cho tác giả). |
| Listing dòng đổi tô | L01-6-05 | Đạt. Nhưng "…" giấu dòng 2.5, 2.6, là chỗ giải thích vì sao thế cờ thăm dò vẫn học. |
| Chạy tay hiện dần ngay sau listing | L01-6-06 | Đúng vị trí, có fragment. **Lệch:** không đi qua nhánh "bỏ qua" của dòng đổi thứ hai; thiếu hàng dòng 2.2 ở $p$; ghi sai $q$. |
| Đánh giá | L01-6-07 | Có. **Lệch:** bỏ chi phí theo ε, mà đây chính là giá của thăm dò. |
| Câu hỏi | L01-6-08 | Đạt. Phương án sai đúng là hiểu nhầm thật (0,1/3). |
| Bài tập cuối mạch | L01-6-09 | Có. Đề chủ yếu hỏi lại điều L01-6-01 đã trả lời. |
| Bài tập tổng hợp có lời giải | L01-6-10, L01-6-11 | Đạt TB32. Câu (a) đã được trả lời nguyên văn ở L01-6-04. |

Chuyển L01-6-06 → L01-6-07 thiếu lý do: chưa thấy giới hạn ở L01-6-01 được gỡ thì đã sang hội tụ.

---

## Đề xuất theo trang (xếp theo mức cần sửa)

### 1. L01-6-06: sửa lỗi $q$, cho thấy dòng đổi chạy, cho thấy kết quả
- Hàng 3 viết lại thành "CHỌN-NƯỚC-ε-THAM-LAM(sau X 9, O 1)", hoặc đặt ô "nước của O" là "O 1; còn ô 4, 6". Không dùng $q$.
- Bảng vết gợi ý (5 fragment, gộp hàng "kết thúc" vào hàng cập nhật):

  | Lời gọi | Kết quả |
  |---|---|
  | CHỌN-NƯỚC-ε-THAM-LAM($p$) | nhánh ε: ô 9; 0,5 < 0,75, thăm dò |
  | dòng đổi 2.2 | chưa có thế cờ trước, không cập nhật |
  | O 1 | thế cờ trước $\tilde s_9$; còn ô 4, 6 |
  | CHỌN-NƯỚC-ε-THAM-LAM(sau X 9, O 1) | nhánh tham lam: X 6, X thắng, V = 1 |
  | không thăm dò: CẬP-NHẬT-GIÁ-TRỊ($\tilde s_9$, 1) | 0,5 + 0,5(1 − 0,5) = 0,75, đổi; dừng |

- Bảng V ở đầu trang: ô của nước 9 nhận fragment cuối "0,5 → 0,75" (`td.trace-cell-changed`, chữ "đổi"). Sinh viên thấy ngay ô 9 đã ngang ô 4. Số trong ô bảng không tính âm tiết.
- Số đếm tăng khoảng 3–5 so với 37. Nếu vượt 40, bỏ dòng dẫn "Sau hai ván," vì bảng V đã cho dữ kiện; cần đo lại bằng `dem_mat_do.py`.

### 2. L01-6-04: hình phải tự đọc được
- Thêm nhãn ngắn ≤ 5 âm tiết trên hình `quy-tac-bo-qua.svg`: "V = 1" cạnh nước X 6 mờ, "V = 0,5" cạnh nước X 9 nét đứt.
- Kéo dải tới "→ O 6 → hòa".
- Câu 1 rút lại: "Ở $q$, X 9 thăm dò: $V(\tilde s_4)$ không dời."
- Câu 2 nêu tên số hạng của (5.1): "Mục tiêu $V(\tilde s')$ ước lượng ván khi X chơi tốt nhất; ván hòa do X 9, không do $\tilde s_4$."
- Còn khoảng 28/30 âm tiết, 4 ký hiệu nội dòng.

### 3. L01-6-01: nêu cơ chế, nêu quy tắc phá hòa
- Thay dòng "Một ván với ô 9 cho dữ liệu đầu tiên về nước đó." bằng "$V$ của một ô chỉ đổi khi X đi ô đó." (khoảng 10 âm tiết). Ý "dữ liệu" chuyển sang L01-6-02.
- Trên biểu đồ cột thêm các nhãn ≤ 5 âm tiết:
  - ngôi sao "X chọn" trên nhóm ô 4;
  - "quá cao" ở ô 4, "quá thấp" ở ô 9 (mũi tên từ cột V tới vạch "thắng khi chơi tốt nhất");
  - "hòa: ô nhỏ hơn" giữa nhóm ô 6 và ô 9.

### 4. L01-6-02: nói được vai trò của thăm dò
- Định nghĩa thứ hai đang tự vòng ("thăm dò: đi một nước thăm dò"). Viết lại: "Thăm dò (exploration): đi nước có $V$ dưới mức lớn nhất (nước thăm dò)."
- Thêm dòng trực giác: "Khai thác dùng $V$ hiện có; thăm dò thu dữ liệu, có thể mất ván."
- Chuyển "Ở $p$: ô 4 khai thác, ô 1, 6, 9 thăm dò" thành nhãn trên thanh xác suất ở L01-6-03: đoạn 0,8 ghi "khai thác", các phần 0,05 của ô 1, 6, 9 ghi "thăm dò".
- Ước khoảng 40/40; cần đo lại.

### 5. L01-6-07: thêm trực quan và kết quả cho ví dụ, dùng trần 50
- Trang "Hội tụ: …" có trần 50, nhưng storyboard ghi trần 40.
- Thêm dòng: "**Trực quan.** Ở $p$, thêm một ván nhánh ε chọn ô 9 mà X thắng, ô 9 vượt ô 4." (khoảng 15 âm tiết). Dòng này lấy từ Diễn giải của Ví dụ 01.13: 0,875 > 0,75. Nó vừa cho thấy giới hạn ở L01-6-01 đã được gỡ, vừa là trực giác cho hội tụ.
- Sửa các ô "Nếu thiếu" cho kể lại được:
  - "lệch về thăm dò" → "V đo cả nước thăm dò";
  - "bước học giảm dần" → "$\alpha$ giảm dần".
- Bổ sung vào dòng Bảo đảm: "và nước tham lam thành nước tốt nhất" nếu còn chỗ.
- Ước khoảng 50–52; cần rút 1–2 âm tiết ở bảng.

### 6. L01-6-05: hiện đủ CHƠI-MỘT-VÁN
- Luật cho phép "listing hoặc dòng đổi được tô". Dùng hai cột:
  - cột 1: CHƠI-MỘT-VÁN đủ 9 dòng, hai dòng đổi tô;
  - cột 2: CHỌN-NƯỚC-ε-THAM-LAM, 6 dòng.
- Trên dòng $\tilde s_{\text{trước}}\leftarrow\tilde s$ ghi chú thích "▷ cả sau nước thăm dò". Đó là lý do thế cờ thăm dò vẫn học từ nước sau nó.
- Thêm dòng mặt trang "$\varepsilon=0$: lại Thuật toán 01.20." Trang đang 12/40 nên còn chỗ.

### 7. L01-6-03: gọi tên số hạng
- Chú giải (2) đổi thành "chia đều mọi nước" (4 âm tiết). Nhờ vậy $|\mathcal A(s)|$ có nghĩa ngay trên trang, khớp "chia bốn phần" của hình.
- Đoạn 0,2 của thanh ghi "nhánh ε" để neo cụm từ dùng ở L01-6-06.

### 8. L01-6-08: nối sang giá của ε nhỏ
- Lời giải (fragment) thêm: "trung bình 40 lần qua $p$ mới thử ô 9." (khoảng 10 âm tiết, lên khoảng 38/40). Câu hỏi có thêm ý chi phí mà L01-6-07 đã bỏ.

### 9. L01-6-09, L01-6-10, L01-6-11: nhãn và trùng lặp
- **Nhãn:** L01-6-09 gắn "Câu hỏi:" cho một câu khẳng định, còn L01-6-10 gắn "Câu hỏi:" cho phần dữ kiện. Đổi thành "**Giả thiết:**" ở L01-6-09 và "**Đầu vào:**" ở L01-6-10, để "Câu hỏi:" chỉ dùng cho câu nhanh ở L01-6-08.
- **L01-6-10:** câu (a) đã được trả lời ở L01-6-04.
  - Bỏ (a); tách (b) thành (a) "cặp nào được cập nhật, cặp nào bỏ qua" và (b) "giá trị mới".
  - Vẽ X 9 nét đứt như ở L01-6-04 cho cùng ngữ pháp hình.
- **L01-6-11:**
  - "(a) $0{,}5<1$" chưa gọi tên hai số. Viết "V sau X 9 = 0,5 < V sau X 6 = 1", hoặc bỏ nếu (a) đã bỏ.
  - Viết đồng nhất ba phép tính theo dạng V + α(mục tiêu − V): hàng 1 thành $0{,}5+0{,}5(0{,}75-0{,}5)=0{,}625$, giống câu (c).

---

## Điểm trừ (mã trang, tiêu chí)

- **Ý đồ của mạch**
  - L01-6-01: thiếu cơ chế "V chỉ đổi khi đi nước đó" và quy tắc phá hòa.
  - L01-6-02: thiếu vai trò và cái giá của thăm dò, tức mục tiêu 5 của deck.
  - L01-6-06, L01-6-07: không thấy giới hạn ở L01-6-01 được gỡ.
- **Hiểu trực quan thuật toán**
  - L01-6-06: ghi sai thế cờ $q$ (lỗi làm hiểu sai).
  - L01-6-04: hình thiếu V của hai nước ở $q$ và thiếu kết quả hòa.
  - L01-6-05: "…" giấu dòng 2.5, 2.6.
  - L01-6-06: điều kiện "không thăm dò" của dòng đổi không hiện ra.
- **Mạch dẫn dắt (lệch NT-RL-14)**
  - L01-6-02: khái niệm không có bước trực giác.
  - L01-6-06: chạy tay không đi qua nhánh bỏ qua, thiếu hàng dòng 2.2 ở $p$.
  - L01-6-07: bỏ chi phí theo ε.
  - L01-6-06 → L01-6-07: chuyển thiếu lý do.
  - L01-6-09 lặp ý L01-6-01; L01-6-10(a) đã giải ở L01-6-04.
- **Trực quan hóa**
  - L01-6-04: hình phải đọc kèm kiến thức ngoài hình.
  - L01-6-06: bảng V không hiện thay đổi.
  - L01-6-03: thanh thiếu nhãn "nhánh ε", "khai thác/thăm dò".
- **Liên kết ví dụ–toán**
  - L01-6-03: $|\mathcal A(s)|$ chưa có nghĩa trên trang.
  - L01-6-06: 0,75 không có đường tính, mục tiêu 1 không rõ nguồn.
  - L01-6-11: dòng (a) không gọi tên hai số.
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: kết quả hội tụ không có dòng trực quan nào; hai ô "Nếu thiếu" ("V dao động", "lệch về thăm dò") không kể lại được.
- **Từ lý thuyết đến thuật toán**
  - L01-6-05: dòng $\tilde s_{\text{trước}}\leftarrow\tilde s$ sau nước thăm dò không hiện và không gắn với tính chất nào.
  - L01-6-04: lý do của dòng đổi 2.2 dựa vào "mục tiêu" nhưng không gọi đúng số hạng $V(\tilde s')$ của (5.1).

---

## Câu hỏi cho tác giả

1. **Thay số cho ý tưởng của dòng đổi thứ hai (L01-6-04).** Con số duy nhất trên ví dụ chung là 0,625, mà đó là đáp án L01-6-10(c). Muốn có số khác thì phải dùng ví dụ thứ hai có tính tay, trái TB25. Không tính điểm trừ ở đây. Tác giả có chấp nhận để L01-6-04 không có số không?
2. **Bài tập 01.17 ở L01-6-09** chủ yếu hỏi lại điều L01-6-01 đã trình bày. `exercises.md` có bài nào khác cho mục tiêu 6 (01.13, 01.14, 01.18, 01.19) đặt được trên một trang không? Phiên này không có tệp đó.
3. **$\mathcal A(s)$** đã được đặt trên mặt trang ở mạch 4 (L01-4-09) chưa? Bảng ký hiệu chung không có dòng này. Nếu chưa, L01-6-03 có hai phần tử mới.
4. **Trần của L01-6-07:** storyboard ghi 40, luật cho trang "Hội tụ: …" trần 50. Xin xác nhận `deck_lint.py` nhận đúng tiêu đề này trước khi dùng phần trần thêm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L01-6-01 cho thấy vì sao cần thăm dò, nhưng cơ chế (V chỉ đổi khi đi nước đó), cái giá của thăm dò (L01-6-02) và việc giới hạn đã được gỡ (L01-6-06) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 7 | Mốc 7: kể được các bước và lý do mọi nước có xác suất dương, nhưng lý do X 9 là thăm dò (L01-6-04) và việc thế cờ thăm dò tự học (L01-6-05) phải đoán; L01-6-06 ghi sai $q$. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: khung NT-RL-14 đúng thứ tự, nhưng L01-6-02 thiếu trực giác, chạy tay không qua nhánh bỏ qua, L01-6-06 → L01-6-07 chuyển thiếu lý do, hai bài tập lặp ý trang trước. |
| Trực quan hóa | 8 | Mốc 8: biểu đồ cột ghép và thanh xác suất mang ý chính, nhưng hình L01-6-04 thiếu V và kết quả hòa nên phải đọc kèm chữ, bảng V ở L01-6-06 không hiện thay đổi. |
| Liên kết ví dụ–toán | 8 | Mốc 8: thanh xác suất là dòng thay số của công thức, còn $|\mathcal A(s)|$ chưa có nghĩa trên trang và 0,75 ở L01-6-06 không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: nước ε-tham lam và quy tắc bỏ qua có trực giác, nhưng kết quả hội tụ (L01-6-07) không có dòng trực quan hay ý tưởng chứng minh, chỉ có bảng "nếu thiếu" khó kể lại. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: hai dòng đổi gắn rõ với L01-6-03, L01-6-04 và định nghĩa ở L01-6-02, còn dòng $\tilde s_{\text{trước}}\leftarrow\tilde s$ sau nước thăm dò bị giấu, không gắn tính chất nào. |
