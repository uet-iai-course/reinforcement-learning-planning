# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 11 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10, L01-2-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý storyboard Bài 01, Mạch 1 "Mở đầu" (L01-1-01 … L01-1-10)

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến.

### 1. Ý đồ của phần này

"Trong Tic-tac-toe, X phải chọn một nước ở thế cờ $p$ (còn ô 1, 4, 6, 9) mà không biết O chơi thế nào. Nếu giả sử O chọn đều, cây trò chơi cho xác suất thắng của từng nước là ⅔, ⅓, ⅔, 1, nên X 9 tốt nhất. Nhưng nếu O luôn thắng khi được thì X 1 có xác suất thắng là 0, tức là con số thay đổi theo cách chơi của O, và O còn có thể đổi cách chơi. Có bốn hệ thống lớn học từ thắng thua hoặc điểm số. Câu hỏi đặt ra: người chơi học chọn nước tốt thế nào khi thắng thua chỉ biết ở cuối ván."

Chỗ không kể được:
- **Vì sao "thắng thua chỉ biết ở cuối ván" là khó khăn:** không rút ra được từ trang chiếu (L01-1-05, L01-1-10). Cả mạch chỉ nói khó khăn "không biết O" (L01-1-05, L01-1-08). Ý "đánh giá đến sau cả chuỗi nước" lần đầu xuất hiện ở câu hỏi trung tâm, nên câu hỏi dựa trên một tiền đề chưa được nêu.
- **Từ giới hạn của cây sang hướng "học từ các ván đã chơi":** không rút ra được từ trang chiếu (L01-1-08 → L01-1-09). Sinh viên chỉ đoán được nhờ luận điểm ở bìa và chữ "các ván đã chơi" trong "Đầu vào:". Không trang nào nói: không tính được cây thì còn lại dữ liệu ván, và các hệ thống ở L01-1-09 học từ đó.

### 2. Các phương pháp xuất hiện

**a) Lập luận đe dọa trên bàn cờ (L01-1-06)**
- Ý tưởng: xem từng nước để lại đe dọa gì cho hai bên.
- Cách làm: vẽ bốn bàn cờ sau X 1, X 4, X 6, X 9. Trên mỗi bàn, ghi ô X dọa và ô O dọa.
- Vì sao giải được: tìm ra nước 9 là nước duy nhất không để O thắng.
- Chỗ thiếu: mặt trang chỉ nói "O hết đường thắng". Lý do X thắng chắc (X dọa hai ô 1 và 6, O chỉ chặn được một) chỉ nằm trong nhãn hình. Nếu nhãn không đọc ra điều đó thì ý "X 9 thắng chắc", tức con số 1 ở trang sau, không rút ra được từ trang chiếu (L01-1-06).

**b) Cây trò chơi (L01-1-07), cách làm thô**
- Ý tưởng: liệt kê mọi nước của X và mọi nước trả lời của O, rồi tính tỉ lệ ván X thắng.
- Cách làm: (1) từ $p$, vẽ bốn nhánh cho bốn nước của X; (2) dưới mỗi nhánh, vẽ ba nước của O, mỗi nước có khả năng như nhau; (3) ở mỗi nút tầng hai, X thắng ngay nếu được; (4) với mỗi nước của X, lấy tỉ lệ thắng trên ba nhánh con.
- Vì sao giải được: mỗi nước có một con số, chọn nước có số lớn nhất.
- Khác lập luận (a): (a) chỉ chỉ ra nước tốt nhất, còn cây xếp hạng được cả bốn nước bằng số. Cái giá là phải biết cách chơi của O.
- Chỗ thiếu:
  - Bước (4), lấy trung bình ba nhánh mỗi nhánh nặng ⅓: không rút ra được từ trang chiếu (L01-1-07). Mặt trang chỉ cho kết quả ⅔, ⅓, ⅔, 1.
  - Vì sao X 4 chỉ được ⅓, tức vì sao sau O 6 thì X không thắng: không rút ra được từ trang chiếu (L01-1-07). Hình chỉ ghi "xác suất X thắng ở lá", không ghi lý do.
  - Câu "Ở lá, X đi tiếp…" làm sinh viên lúng túng: "lá" thường hiểu là chỗ ván kết thúc, vậy sao X còn "đi tiếp"? Trang không định nghĩa nút, cạnh, lá.

**c) "Học từ con số đánh giá" (L01-1-09)**
- Mặt trang chỉ cho biết bốn hệ thống dùng tín hiệu gì.
- Hệ thống làm gì với tín hiệu, và vì sao cách đó tránh được giới hạn của cây: không rút ra được từ trang chiếu (L01-1-09). Ở mạch mở đầu, thiếu cách làm thì chấp nhận được. Nhưng phải thấy được "không cần biết O": đó là lý do trang này đứng sau L01-1-08, và trang chưa cho thấy điều đó.

### 3. Các công thức xuất hiện

- **$\mathbb E[X]=\sum_x x\,\Pr(X=x)$ (L01-1-02):** "lấy mỗi giá trị nhân với xác suất của nó rồi cộng lại". Sinh viên kể được nhờ kiến thức cũ, mặt trang chỉ ghi "Nhắc lại: kỳ vọng". Không có dòng thay số.
- **Kỳ vọng toàn phần $\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$ (L01-1-02):** "chia theo từng trường hợp của $Y$, lấy trung bình trong mỗi trường hợp, rồi cộng lại theo trọng số xác suất". Công thức này dùng vào đâu trong mạch thì không rút ra được từ trang chiếu (L01-1-02, L01-1-07). Ở L01-1-07, ⅔ chính là kỳ vọng toàn phần với $Y$ là nước trả lời của O: $\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0$. Mặt trang không viết dòng này, nên công thức vừa nhắc lại không có số hạng nào gắn với ví dụ.
- **Bốn số ⅔, ⅓, ⅔, 1 (L01-1-07):** đây là kết quả chính của mạch. Sinh viên không có đường tính, xem mục 2b.

---

## Kiểm trình tự (NT-RL-14) cho mạch mở đầu

Khung bắt buộc của mạch 1 có đủ:
- bìa một dòng luận điểm (13 âm tiết, dưới 22);
- tiên quyết và quy ước (L01-1-02);
- mục tiêu (L01-1-03);
- nội dung (L01-1-04);
- bài toán (L01-1-05);
- ví dụ chung $p$, cây và giới hạn (L01-1-06 … L01-1-08);
- ứng dụng có nguồn (L01-1-09);
- vấn đề trung tâm (L01-1-10).

Thứ tự bài toán → ví dụ → ứng dụng đúng luật. Mạch này không có thuật toán nên không phải có "Câu hỏi:" và "Bài tập: …"; câu hỏi ở L01-1-08 là thêm, và hợp lý.

**Không có chỗ lệch trình tự nào để trừ ở "Mạch dẫn dắt".** Điểm trừ của tiêu chí này đến từ hai chỗ chuyển thiếu lý do, nêu ở dưới.

---

## Góp ý theo trang

### Cần sửa trước (các chỗ "không rút ra được")

**G1. L01-1-05: thiếu tiền đề "đánh giá đến cuối ván" (Ý đồ của mạch, Mạch dẫn dắt).** Đặc điểm làm bài toán khó (đánh giá chỉ đến sau cả chuỗi nước, theo ghi chú §1) không có trên mặt trang. Đề xuất viết lại cả trang (ước tính 37 âm tiết, trần 40):
- "Bàn $3\times3$, ba quân thẳng hàng thì thắng." (8)
- "**Đầu vào:** luật, các ván đã chơi; không biết O." (10)
- "**Đầu ra:** cách chọn nước có xác suất thắng cao." (10). Câu này cũng thay "thắng nhiều nhất", vốn mơ hồ.
- "**Lưu ý:** thắng thua chỉ biết khi hết ván." (9)

**G2. L01-1-07: đường tính của bốn xác suất và chữ "lá" (Hiểu trực quan thuật toán, Liên kết ví dụ–toán).** Đề xuất mặt trang (ước tính 28, trần 30; 1 công thức hiển thị; 4 ký hiệu nội dòng):
- Thay "Ở lá, X đi tiếp và thắng ngay nếu được." bằng "Ở tầng hai, X đánh nước thắng ngay nếu có." (10)
- Thêm "Sau X 1, O chọn đều ba ô:" (8), kèm công thức hiển thị $\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$.
- Rút dòng kết quả thành "Sau X 1, 4, 6, 9: $\tfrac23$, $\tfrac13$, $\tfrac23$, $1$." (10)

Dòng hiển thị có cùng dạng $\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$ ở L01-1-02, nên công thức tiên quyết được dùng ngay trong mạch. Hình xem H2.

**G3. L01-1-08: thiếu kết luận và chưa cho thấy cả bốn số đổi (Mạch dẫn dắt, Trực quan hóa).** Hiện câu hỏi chỉ hỏi X 1, nên sinh viên dễ nghĩ "vẫn chọn 9, có sao đâu". Ý thật cần nói là X không tính được cây vì không biết O. Đề xuất (ước tính 39, trần 40):
- Đổi tiêu đề thành "Cây trò chơi cần biết cách chơi của O". Tiêu đề không tính âm tiết, nên ý "O đổi cách chơi" đặt ở đây được.
- "**Câu hỏi:** nếu O luôn thắng khi được, bốn xác suất thành bao nhiêu?" (15). Câu này kiểm cả lý do X 9 vẫn bằng 1 (ghi chú, câu tự kiểm tra 2).
- Lời giải hiện bằng fragment, dạng bảng hai hàng × bốn cột X 1, X 4, X 6, X 9:
  - "O chọn đều": 2/3, 1/3, 2/3, 1
  - "O thắng khi được": 0, 0, 0, 1

  Viết số dạng "2/3" thường, không dùng KaTeX, để không vượt 4 ký hiệu nội dòng. Chữ trong bảng khoảng 11.
- "**Kết luận:** không biết O, X chỉ còn các ván đã chơi." (13). Đây chính là câu nối sang L01-1-09.

**G4. L01-1-09: tiêu đề chưa nói "đến sau" (Ý đồ của mạch).** Ý chính của trang ("đánh giá đến sau") chỉ nằm ở trường "Ý chính" của storyboard. Đề xuất:
- Đổi tiêu đề thành "Ứng dụng: học từ đánh giá đến sau hành động". Không dùng "không cần biết đối thủ" vì DQN và InstructGPT không có đối thủ.
- Ô InstructGPT: "điểm mô hình chấm" trùng chữ "mô hình" (mô hình môi trường của mạch 4, có trong mục tiêu L01-1-03). Đổi thành "điểm chấm cả câu trả lời" (+1, thành 39/40).

**G5. L01-1-10: câu hỏi trung tâm nên chứa cả hai khó khăn đã dựng (Ý đồ của mạch).** Đề xuất: "**Câu hỏi:** không biết đối thủ, thắng thua chỉ biết ở cuối ván, người chơi học chọn nước tốt thế nào?" (khoảng 22, trần 40; vẫn chỉ có một hộp, đúng NT11). Câu hỏi khi đó khớp L01-1-05 và L01-1-08. Nếu sửa, phải sửa đồng bộ `storyboard-chung.md` mục 1 và trang kết luận của mạch 7.

### Tinh chỉnh

**G6. L01-1-06: nêu lý do X 9 thắng chắc trên mặt trang (Cân bằng trực giác–chứng minh).** Thay "Chỉ sau X 9, O hết đường thắng." bằng "Sau X 9, X dọa hai ô, O chặn được một." (11; trang thành 23/30). Câu này là lý do của con số 1 ở L01-1-07. Hình xem H1.

**G7. L01-1-04: sơ đồ neo trùng danh sách (Trực quan hóa).** Sáu khối chỉ có chữ lặp lại danh sách bảy mục. Đề xuất đánh số khối 1–6 theo danh sách và thêm nhãn vai trò dưới khối, mỗi nhãn ≤ 5 âm tiết nên không tính:
- khối 1: "bài toán";
- móc chung khối 2–4: "khái niệm";
- khối 5: "thuật toán chính";
- khối 6: "cải tiến".

Sinh viên khi đó thấy trước chuỗi bài toán → thuật toán chính → cải tiến mà mạch 7 dùng lại.

**G8. L01-1-02: quy ước ký hiệu (Liên kết ví dụ–toán).**
- "O 9" dùng ở L01-1-08 và trong hình cây, nhưng quy ước chỉ nói về X.
- Đề xuất: "**Ký hiệu:** X 4, O 9: đánh ô 4, ô 9." (+3). Để bù, gộp hai nhãn "Nhắc lại:" thành một dòng ("Nhắc lại: kỳ vọng, kỳ vọng toàn phần; học có giám sát dùng cặp (đầu vào, nhãn) độc lập."), bớt khoảng 3 âm tiết và giữ dưới trần 30.
- Trong hình `ban-co-so-o.svg`, vẽ mẫu một quân X ở ô 4 và một quân O ở ô 9.

**G9. L01-1-01: số đếm lệch nhau.** "Số đếm" ghi 13 âm tiết, còn "Lý do" và `storyboard-chung.md` ghi 12. Đếm lại được 13 âm tiết. Sửa hai chỗ ghi 12.

---

## Hình đề xuất

**H1. `tictactoe-four-moves.svg` (L01-1-06)**
- Giữ năm bàn: $p$ và bốn bàn sau X 1, X 4, X 6, X 9.
- Kẻ đường đe dọa: nét đứt màu gạch cho đường 7–8–9 của O; nét đứt xanh cho 1–5–9 và 3–6–9 của X trên bàn sau X 9. Ô bị dọa tô viền.
- Nhãn ≤ 5 âm tiết: "O dọa 9" trên ba bàn đầu; "X dọa 1, 6" trên bàn X 9.
- Bàn X 9 có khung đậm.

**H2. `cay-tro-choi-p.svg` (L01-1-07)**
- Gốc là bàn $p$ thu nhỏ. Bốn cạnh ghi X 1, X 4, X 6, X 9. Dưới mỗi nút, ba cạnh ghi O + ô, cạnh nào cũng ghi "⅓".
- Nút tầng hai ghi kết quả và số: "X thắng · 1", "O thắng · 0", "X hết đường thắng · 0" (cho X 4 → O 6).
- Mỗi nút tầng một mang giá trị trung bình (⅔, ⅓, ⅔, 1); nhánh X 9 tô đậm.
- Hiện dần theo nhánh, nhánh X 1 trước, khớp dòng hiển thị ở G2.

**H3. Bảng hai hàng ở L01-1-08** (G3)
- Đặt cạnh nhau hai hàng số: O chọn đều và O thắng khi được.
- Cột X 9 tô vì không đổi; ba cột đầu tô màu khác vì đổi.

---

## Câu hỏi cho tác giả

1. **Trần "≤ 4 mục danh sách" ở trang khung.** L01-1-03 có 5 mục (theo NT-RL-13) và L01-1-04 có 7 mục (theo NT11, đánh số mọi mạch). Muốn theo trần 4 mục thì phải trái NT-RL-13 hoặc NT11. Trang khung có được miễn trần này không? Báo cáo không trừ điểm.
2. **Thêm cột "đánh giá đến khi" ở L01-1-09.** Bảng ứng dụng sẽ rõ hơn nếu có cột này (cuối ván / khi điểm đổi / cuối ván / cuối câu trả lời). Nhưng ở tiêu đề "Ứng dụng: …" thì vượt trần 40. Trang có được đặt tiêu đề "So sánh: …" để dùng trần 60 không? Báo cáo không trừ điểm; G4 dùng tiêu đề thay cho cột.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (không biết O, con số đổi theo O), nhưng tiền đề "thắng thua chỉ biết ở cuối ván" của câu hỏi trung tâm chưa có trên mặt trang trước L01-1-10. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước của cây trò chơi, nhưng bước then chốt (lấy trung bình theo ba nước của O, và vì sao X 4 được ⅓) không có cả công thức lẫn lời ở L01-1-07. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: trình tự NT-RL-14 đủ, không lệch; còn hai chỗ chuyển thiếu lý do: L01-1-08 → L01-1-09 thiếu kết luận "chỉ còn ván đã chơi", L01-1-09 → L01-1-10 thiếu tiền đề "đánh giá đến sau". |
| Trực quan hóa | 8 | Mốc 8: bàn cờ và cây mang ý chính, nhưng phép so sánh hai cách chơi của O ở L01-1-08 viết bằng chữ, và hình cây chưa ghi lý do của nút "0". |
| Liên kết ví dụ–toán | 7 | Mốc 7: ví dụ đúng, nhưng công thức kỳ vọng toàn phần nhắc ở L01-1-02 không nối với số hạng nào của cây ở L01-1-07; ý 3 của phần Kể lại không làm đủ được. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: "X 9 thắng chắc" có trực giác qua hình đe dọa, nhưng lý do chỉ ở nhãn hình; bốn xác suất của cây không có dòng tính. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: thấy giới hạn "cây cần biết O" sinh ra nhu cầu học từ ván đã chơi, nhưng bước này chưa gắn với giới hạn trên mặt trang (L01-1-08 thiếu kết luận). |
