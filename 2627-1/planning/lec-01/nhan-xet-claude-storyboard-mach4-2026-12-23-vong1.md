# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 16 trang (L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-00, L01-3-08, L01-1-07, L01-5-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Phản biện storyboard mạch 4 "Chính sách, hàm giá trị và mô hình" (L01-4-00 … L01-4-12)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến. Chỗ nào trang chiếu không đủ để kể lại thì ghi rõ.)*

### 1. Ý đồ của mạch

Lợi tức chỉ biết khi ván đã xong, còn X phải chọn nước trước đó, nên X cần một con số cho thế cờ (L01-4-00). Mạch đi theo thứ tự sau:
- quy tắc chọn nước, tức chính sách (L01-4-01, -02);
- con số cho thế cờ, tức giá trị: lợi tức trung bình khi đi tiếp theo chính sách, và hai chính sách cho hai con số khác nhau trên cùng một thế cờ $q$ (L01-4-03);
- cách tính giá trị của một nước: nhìn trước một nước rồi tra giá trị (L01-4-05 … -08);
- chọn nước có giá trị lớn nhất (L01-4-09);
- cuối cùng: phép tính này cần biết O chơi thế nào (mô hình). Mô hình sai cho nước sai, còn không có mô hình thì không tính được (L01-4-10 … -12).

Mạch dẫn tới đâu thì chỉ đoán được: ô "học từ ván / phi mô hình" ở L01-4-11 gợi ý có lối khác, nhưng **không rút ra được từ trang chiếu** rằng mạch sau sẽ ước lượng giá trị từ các ván đã chơi (L01-4-12 dừng ở "không tính được").

### 2. Các phương pháp xuất hiện

**Phân tích một bước (L01-4-05 … -08)**
- *Ý tưởng:* giá trị của một nước bằng phần thưởng ngay sau nước đó cộng trung bình giá trị các thế cờ O để lại.
- *Các bước bằng lời:* với mỗi nước của X ở $p$, liệt kê ba nước đáp của O, mỗi nước có khả năng như nhau. Đọc giá trị của từng thế cờ còn lại (ghi ở lá cây, 1 hoặc 0). Lấy trung bình rồi cộng phần thưởng. Kết quả: nước 1, 4, 6, 9 được $\tfrac23,\tfrac13,\tfrac23,1$.
- *Vì sao giải được vấn đề:* nó cho một con số cho từng nước trước khi đi.
- *Chỗ không kể lại được:*
  - Số "0+" ở mỗi hàng bảng là gì và vì sao bằng 0 (thưởng kế tiếp, vì không nước nào thắng ngay): **không rút ra được từ trang chiếu** (L01-4-05). Chú giải "thưởng kế tiếp" chỉ xuất hiện ở trang sau.
  - Giá trị ở lá lấy từ đâu: **không rút ra được từ trang chiếu** (L01-4-05, L01-4-07). Không trang nào nói lá là những thế cờ ít ô trống hơn, tính được như $q$ ở L01-4-03. Thực ra lá "X 4, O 1" chính là $q$ nhưng hình không đánh dấu. (4.2) có $v_\pi$ ở cả hai vế, và sinh viên sẽ hỏi phép tính có vòng quanh không.
  - Khác cây trò chơi ở mạch 1 chỗ nào: **không rút ra được từ trang chiếu** (L01-4-05). Hình là chính cây của L01-1-07 và cho lại đúng bốn số cũ, nên sinh viên không thấy "một bước" mới ở đâu.

**Chọn nước tham lam (L01-4-09)**
- *Ý tưởng:* đi nước có giá trị một bước lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
- *Các bước:* tính đại lượng một bước cho từng nước, lấy nước lớn nhất, phá hòa.
- *Chỗ không kể lại được:*
  - Kết quả "$a^*=9$ ở $p$" không có trên trang như một kết luận. Sinh viên chỉ gặp nó qua chữ "vẫn là 9" trong một dòng về đổi mã hóa.
  - Vì sao nước tham lam tốt hơn đi tiếp theo $\pi_w$ ($1$ so với $v_{\pi_w}(p)=\tfrac23$): **không rút ra được từ trang chiếu** (L01-4-09).
  - Hàm $v$ trong công thức là gì ($v_\pi$ hay một ước lượng): **không rút ra được từ trang chiếu** (L01-4-09).
  - Các số $-\tfrac13$ của mã hóa $(1,0,-1)$ không có đường tính, và tình huống này đổi cùng lúc cả chính sách lẫn mã hóa (L01-4-09).

**Có mô hình và phi mô hình (L01-4-11)**
- "Phân tích một bước" thì có mô hình; "học từ ván" là cách gì thì **không rút ra được từ trang chiếu** (L01-4-11).
- Trong ví dụ, mô hình cụ thể là gì (luật chơi cộng $\sigma$ chọn đều, hay cộng $\hat\sigma$): **không rút ra được từ trang chiếu** (L01-4-11).

**Mô hình sai (L01-4-10).** Bảng cho bốn số 1 theo $\hat\sigma$, nhưng không có đường tính: vì sao O theo $\hat\sigma$ không bao giờ đánh ô 9, làm đe dọa 7–8–9 biến mất. Phần này **không rút ra được từ trang chiếu** (L01-4-10).

### 3. Các công thức chính

- **$\pi(a\mid h)\ge0,\ \sum_a\pi(a\mid h)=1$ (L01-4-02).** Xác suất chọn nước $a$ khi đã biết lịch sử $h$; các xác suất cộng lại bằng 1. Kể lại được. Còn hai chỗ hở:
  - Trang không nối với bảng của L01-4-01. Bảng có tiêu đề cột "ô 6 | ô 9", nên sinh viên dễ đọc $\tfrac12$ là xác suất thắng thay vì xác suất chọn.
  - Vì sao định nghĩa trên lịch sử chứ không trên thế cờ: **không rút ra được từ trang chiếu** (L01-4-02).
- **$v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03).** $G_t$ là lợi tức. $H_t=h$ cố định những gì đã xảy ra. Chỉ số $\pi$ nghĩa là các nước về sau theo $\pi$, và ý này chỉ có ở dòng "Trực quan", chú giải không gắn nhãn. Dòng thay số $\tfrac12\cdot1+\tfrac12\cdot0$ đọc được: $\tfrac12$ là xác suất chọn, 1 là thắng ở ô 6, 0 là hòa ở ô 9. Chỗ hở: công thức định nghĩa trên lịch sử $h$, nhưng dòng thay số viết $v(q)$ trên thế cờ, trước khi L01-4-04 cho phép viết như vậy.
- **(4.1) (L01-4-06).** (1) là thưởng kế tiếp, (2) là giá trị thế cờ kế tiếp, bằng 0 khi hết lượt. Còn hai chỗ không kể được:
  - Vế trái $\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ đo gì ("đánh $a$ rồi theo $\pi$") và khác $v_\pi(s)$ ở đâu: **không rút ra được từ trang chiếu** (L01-4-06).
  - Kỳ vọng ở vế phải lấy theo cái gì (theo nước đáp của O): **không rút ra được từ trang chiếu** (L01-4-06). Ý này chỉ lộ ra ở lời giải L01-4-12, trong khi đó lại là ý cốt lõi của cả mạch.
- **(4.2) (L01-4-07).** (1) là xác suất chọn nước, (2) là vế phải (4.1). Dòng thay số $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)$ chỉ đọc được nếu sinh viên tự nhớ $\pi_w$ "không thì chọn đều", vì trang không giải thích $\tfrac14$. (4.2) dùng để làm gì trong mạch (để thấy giá trị tính ngược được, hay để so với nước tham lam): **không rút ra được từ trang chiếu** (L01-4-07).
- **$a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09).** Lấy nước làm vế phải (4.1) lớn nhất. Ý nghĩa của $v$ và dòng thay số ra $a^*=9$ không có (xem mục 2).

## Nhận xét chung

Mạch có ba điểm mạnh:
- một ví dụ chung xuyên suốt ($q$ rồi $p$), đúng TB25;
- mỗi công thức trung tâm có chú giải nhãn và dòng thay số;
- mô hình được dẫn bằng hiện tượng trước (mô hình sai cho nước sai), rồi mới đến định nghĩa.

Chỗ yếu chính: ý quan trọng nhất của mạch, *phép tính một bước lấy trung bình theo cách chơi của O*, không có trên trang nào trước L01-4-12. Bên cạnh đó, ba câu hỏi tự nhiên của sinh viên chưa được trả lời trên mặt trang:
- vì sao chuyển từ lịch sử sang thế cờ;
- giá trị ở lá lấy từ đâu;
- vì sao nước tham lam tốt hơn đi theo $\pi_w$.

Deck đang ở 71/72 trang, nên mọi đề xuất dưới đây sửa ngay trên trang hiện có, không thêm trang.

## Góp ý theo trang (thứ tự ưu tiên)

1. **L01-4-06 — làm rõ kỳ vọng lấy theo O và vế trái.**
   - Câu dẫn: "**Mệnh đề.** Với mọi $s$ chưa kết thúc, trung bình theo nước đáp của O:".
   - Thêm nhãn (3) dưới vế trái, chú giải "(3) đánh $a$ rồi theo $\pi$".
   - Để giữ trần 40, chuyển dòng thay số thành công thức hiển thị thứ hai, có màu khớp chú giải: $a=9:\ \tA{0}+\tfrac13\big(\tB{1+1+1}\big)=1$. Công thức hiển thị không tính âm tiết, bớt khoảng 6 đơn vị.
   - Ước tính khoảng 40; đo lại bằng `dem_mat_do.py`.
   - Nhờ vậy lời giải ở L01-4-12 ("lấy kỳ vọng theo $\sigma$") có chỗ dựa.

2. **L01-4-05 — nói rõ số 0, số ⅓, và chỗ giá trị đã tính trước được dùng lại.**
   - Đổi tiêu đề (không tính âm tiết) thành "Ví dụ: nhìn một nước rồi tra giá trị ở $p$". Như vậy tiêu đề nêu luôn vấn đề: không đi hết cây.
   - Thêm dòng "$0$: không nước nào thắng ngay · $\tfrac13$: O chọn đều ba ô" (khoảng +12, thành khoảng 29/30).
   - Trong bảng, tô số 0 bằng `\tA` và phần $(1+1+0)$ bằng `\tB`, cùng màu với (4.1) ở trang sau.
   - **Hình:** trên `cay-gia-tri-p.svg`, cạnh nước của X ghi "R = 0" (đỏ gạch). Mỗi lá ghi giá trị màu xanh. Lá "X 4, O 1" vẽ thành bàn cờ nhỏ, nhãn "$q$: 1" (giá trị đã tính khi có ô 6 thắng). Đây là chỗ sinh viên thấy được "tra giá trị đã có".

3. **L01-4-07 — trả lời câu hỏi "có vòng quanh không" và giải thích ¼.**
   - Chú giải (1): "xác suất chọn; $\pi_w$ ở $p$ chọn đều".
   - Thay dòng Trực quan bằng: "**Trực quan.** Thế cờ kế tiếp ít ô trống hơn: tính ngược tới thế cờ kết thúc, giá trị 0."
   - Ước tính khoảng 38/40.

4. **L01-4-09 — đưa kết quả chính lên trang và nối với mạch 5.**
   - Thay dòng đổi mã hóa bằng hai dòng:
     - "Ở $p$ theo $v_{\pi_w}$: nước 9 lớn nhất, $a^*=9$."
     - "Hàm $v$ có thể là một ước lượng."
   - Đổi "Nước bằng nhau: chọn ô số nhỏ nhất" thành "Quy tắc phá hòa: nước bằng nhau thì chọn ô số nhỏ nhất". L01-4-10 dùng chữ "phá hòa" mà chưa trang nào đặt tên này.
   - Có thể thêm một fragment so $1$ (đi 9 rồi theo $\pi_w$) với $v_{\pi_w}(p)=\tfrac23$, viết thành công thức hiển thị. Fragment này cho (4.2) một vai trò và giải thích vì sao chọn tham lam có ích.
   - Giữ ≤ 4 ký hiệu nội dòng.
   - Dòng $(1,0,-1)$ là quyết định của điều phối viên (xem mục Câu hỏi cho tác giả).

5. **L01-4-04 — có lý do và giả thiết đủ.**
   - Giả thiết viết đủ ba điều kiện bằng lời: "X thấy cả bàn; O theo $\sigma$ cố định, chỉ dựa vào bàn; $\pi$ chỉ dùng thế cờ cuối".
   - Bỏ vế "bằng 0 ở thế cờ kết thúc", vì chú giải L01-4-06 đã có "0 khi hết lượt".
   - Nếu vượt 40, rút Ý tưởng chứng minh thành "Mọi diễn biến từ $s$ chỉ dựa vào $s$".
   - Lý do của trang đặt ở L01-4-03: viết dòng thay số thành "$v_{\pi_u}$ của mọi lịch sử tới $q$ …", để L01-4-04 trả lời câu hỏi mà trang trước để lại.

6. **L01-4-10 — đường tính cho bốn số 1.**
   - Thêm cột "O đáp theo $\hat\sigma$" với các giá trị 4, 1, 1, 1. Số trong ô bảng không tính, chỉ tiêu đề cột tính chữ.
   - Gộp dòng cuối: "$\hat\sigma$ không cho O đánh ô 9 nên đe dọa 7–8–9 mất; phá hòa chọn ô 1, thắng $\tfrac23$ thay vì 1."

7. **L01-4-11 — nối định nghĩa với ví dụ.** Thay bảng "Cách làm | Loại" (18 chữ) bằng hình, rồi thêm dòng "**Ví dụ.** Luật cộng $\sigma$ chọn đều: mô hình đúng; luật cộng $\hat\sigma$: mô hình sai." Trang có hình trần 30; ước tính khoảng 28.

8. **L01-4-12 — gỡ chỗ mơ hồ của phương án (B).** Trong mọi ví dụ của bài, O đúng là chọn đều, nên (B) dễ bị coi là đúng. Lời giải nên viết: "(C): (4.1) lấy trung bình theo nước đáp của O. Coi O chọn đều là đoán $\sigma$, có thể sai như $\hat\sigma$." Có thể rút lời các phương án cho vừa trần 40. Cũng nên thêm vào ghi chú diễn giả câu nối sang mạch 5 (giá trị phải ước lượng từ ván), vì mặt trang L01-4-11 đã có "học từ ván".

9. **L01-4-01 — tránh đọc nhầm bảng.**
   - Tiêu đề cột: "Quy tắc | chọn ô 6 | chọn ô 9 | X thắng"; cột mới có giá trị 1 và ½. Như vậy hiện tượng "cùng thế cờ, hai xác suất thắng" xuất hiện ngay ở ví dụ, trước định nghĩa.
   - Câu "Ô 6 hoàn thành hàng 4–5–6, ô 9 dẫn tới hòa" chuyển vào hình: vẽ đường 4–5–6 và ghi nhãn ngắn "thắng" ở ô 6, "hòa" ở ô 9. Nhãn ≤ 5 âm tiết không tính.
   - Ước tính khoảng 21/30.

10. **L01-4-02.** Thay "$\pi_w$ ở $q$ là tất định: luôn chọn ô 6" bằng dòng thay số nối với bảng: "$\pi_w(6\mid q)=1$, $\pi_u(6\mid q)=\tfrac12$". Cách này bỏ luôn thuật ngữ mới thứ hai "tất định", đúng luật ≤ 1 phần tử mới.

11. **L01-4-08.**
    - Tiêu đề "Ý tưởng chứng minh: …" được trần 50, không phải 40 như dòng "Số đếm" ghi. Dùng phần dư để thêm một dòng bằng chữ trên ví dụ: "Nước 9 ở $p$: thưởng 0, ba thế cờ kế tiếp đều thắng chắc."
    - Đổi dòng đầu thành công thức hiển thị để giữ ≤ 4 ký hiệu nội dòng.
    - Gộp hai dòng giữa thành một: "biết $s'$ thì kỳ vọng của $G_{t+1}$ là $v_\pi(s')$, vì giá trị ghi theo thế cờ".
    - Thay "Mệnh đề 01.9", "Mệnh đề 01.14" bằng tên nội dung ("hệ thức đệ quy của lợi tức", "giá trị ghi theo thế cờ"). L01-4-04 không hiện số hiệu 01.14 nên sinh viên không tra lại được.
    - Mục "Dữ liệu" ghi "ba bước hiện dần" trong khi mặt trang có bốn mục; cần sửa cho khớp.

12. **L01-4-00.** Hình `so-do-neo-4.svg` chưa được mô tả. Đề xuất: một chuỗi năm ô trên $q$ và $p$, gồm "chính sách: chọn ô nào", "giá trị: con số", "một bước: $\tfrac23,\tfrac13,\tfrac23,1$", "$a^*=9$", "cần cách chơi của O".

## Hình đề xuất (mô tả bằng lời)

- **`cay-gia-tri-p.svg` (L01-4-05), bản sửa.**
  - Gốc là bàn $p$. Bốn cạnh của X mang nhãn ô 1, 4, 6, 9, mỗi cạnh có nhãn nhỏ "R = 0" màu gạch.
  - Mỗi nhánh có ba cạnh của O, mỗi cạnh nhãn "⅓".
  - Mười hai lá ghi giá trị màu xanh (1 hoặc 0). Lá "4 / O 1" là bàn nhỏ có nhãn "$q$: 1".
  - Bốn tổng $\tfrac23,\tfrac13,\tfrac23,1$ đặt ở bảng KaTeX bên cạnh, không vẽ vào SVG.
  - Hàng của nước 9 có viền đậm để L01-4-06 nhắc lại.
- **`ban-co-q.svg` (L01-4-01), bản sửa.** Đường 4–5–6 nét liền với nhãn "thắng" ở ô 6; ô 9 nhãn "hòa".
- **Hình ba khối (L01-4-11), thay bảng.**
  - Ba khối "chính sách" ($\pi_w$), "hàm giá trị" ($v_{\pi_w}$), "mô hình" (luật cộng $\sigma$).
  - Từ khối mô hình có hai mũi tên: "có mô hình" dẫn tới "phân tích một bước", và "phi mô hình" dẫn tới "học từ ván".
  - Mọi nhãn ≤ 5 âm tiết.

## Kiểm trình tự NT-RL-14 (điểm trừ của "Mạch dẫn dắt")

Mạch 4 là mạch khái niệm, nên phải đi theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra. Các chỗ lệch:

- **L01-4-04 (giá trị ghi theo thế cờ):** thiếu vấn đề và trực giác/ví dụ. Hơn nữa L01-4-03 đã dùng $v(q)$ trên thế cờ trước khi mệnh đề này cho phép, nên phát biểu đến sau khi đã dùng.
- **L01-4-05 (phân tích một bước):** thiếu nêu vấn đề (vì sao không đi hết cây như mạch 1). Ví dụ đến trước nhưng sinh viên không thấy nó khác mạch 1 ở đâu.
- **L01-4-09 (nước tham lam):** phần vận dụng không ghi kết quả ($a^*=9$). Dòng đổi mã hóa chen vào và không đẩy câu hỏi của mạch thêm bước nào.
- **L01-4-10 (mô hình):** thiếu câu nêu vấn đề "bốn giá trị ở $p$ đã dùng $\sigma$ chọn đều". Hiện tượng có, nhưng lý do chuyển sang mô hình phải tự suy.
- **Lối ra L01-4-12 → L01-5-00:** mặt trang dừng ở "không tính được", chưa nói lối khác là gì.

Luật "Câu hỏi:" và trang "Bài tập: …" áp cho mạch thuật toán. Mạch 4 vẫn có một "Câu hỏi:" (L01-4-12), nên không trừ điểm.

## Câu hỏi cho tác giả

1. **Dòng đổi mã hóa ở L01-4-09** là quyết định của điều phối viên, và giữ nó không trái luật nào. Đề xuất bỏ hoặc chuyển về Bài tập 01.6 để lấy chỗ cho "$a^*=9$" và "$v$ có thể là ước lượng". Tác giả có đồng ý thay không?
2. **Hình hai lịch sử khác thứ tự nước cùng tới $q$ (L01-4-04)** là trực giác tốt nhất cho mệnh đề này. Nhưng trang có hình chỉ được 30, mà ba giả thiết cộng kết luận cộng ý tưởng chứng minh đã khoảng 35–40, nên muốn thêm hình thì phải vượt trần. Điểm này không tính vào điểm. Tác giả có muốn dùng trang thứ 72 còn trống cho hình này không? Trần 72 vẫn cho phép.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: dòng dẫn và L01-4-12 cho thấy vì sao cần giá trị và mô hình, nhưng vai trò của L01-4-04 và (4.2), cùng lối ra sang mạch 5, phải dựa vào hiểu biết ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước của phân tích một bước và chọn tham lam, nhưng không trả lời được vì sao giá trị ở lá có sẵn (L01-4-05, -07) và vì sao nước tham lam hơn $\pi_w$ (L01-4-09). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng, nhưng có bốn chỗ lệch NT-RL-14 (L01-4-04, -05, -09, -10) và lối ra L01-4-12 thiếu lý do. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: cây ở L01-4-05 chỉ lặp cây mạch 1, không cho thấy chỗ tra giá trị đã có; cấu trúc ở L01-4-04, -06 và -11 vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: L01-4-03, -06, -07 đều có dòng thay số, nhưng vế trái và kỳ vọng theo O ở (4.1), cùng số 0 và ¼, chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: (4.1) và (4.2) có Trực quan và ý tưởng chứng minh, nhưng L01-4-04 thiếu trực giác trên ví dụ, và ý tưởng chứng minh không dùng ví dụ dù trần 50 còn chỗ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: nước tham lam sinh ra từ (4.1), nhưng (4.2) không dẫn tới bước nào, và ý "$v$ có thể là ước lượng" (cầu sang mạch 5) chưa có trên trang. |
