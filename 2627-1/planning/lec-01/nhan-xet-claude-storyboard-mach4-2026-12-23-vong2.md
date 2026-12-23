# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 15 trang (L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-00, L01-3-08, L01-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01, bản sửa 2 (L01-4-00 … L01-4-12)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Lợi tức chỉ biết khi ván xong, còn X phải chọn nước trước đó, nên X cần một con số cho mỗi thế cờ (L01-4-00). Mạch đi theo thứ tự sau:
- Chính sách là quy tắc chọn nước (L01-4-01, -02).
- Giá trị là lợi tức trung bình khi đi tiếp theo chính sách. Trên cùng thế cờ $q$, hai chính sách cho 1 và ½ (L01-4-03).
- Giá trị ghi được theo thế cờ (L01-4-04).
- Giá trị của một nước tính được bằng cách nhìn trước một nước rồi tra giá trị (L01-4-05 … -08), từ đó chọn được nước tham lam là ô 9 (L01-4-09).
- Phép tính đó cần biết cách chơi của O. Mô hình sai cho nước sai, còn không có mô hình thì không tính được (L01-4-10 … -12).

Mạch dẫn tới đâu thì chỉ đoán được: hình L01-4-11 có ô "học từ ván", nhưng học cái gì từ ván thì **không rút ra được từ trang chiếu** (L01-4-11, L01-4-12). Lý do cần ghi giá trị theo thế cờ (để tra lại ở bước sau) cũng chỉ đoán được qua tiêu đề L01-4-05.

### 2. Các phương pháp xuất hiện

**Phân tích một bước (L01-4-05 … -08)**
- *Ý tưởng:* giá trị của một nước bằng phần thưởng ngay sau nước đó cộng trung bình giá trị các thế cờ O để lại.
- *Các bước bằng lời:* X thử từng nước ở $p$. Với mỗi nước, O có ba cách đáp, mỗi cách xác suất ⅓. Đọc giá trị của thế cờ sau mỗi cách đáp (ở lá cây), lấy trung bình, rồi cộng phần thưởng kế tiếp, ở đây bằng 0 vì không nước nào thắng ngay. Kết quả là ⅔, ⅓, ⅔, 1.
- *Vì sao giải được vấn đề:* có một con số cho từng nước trước khi đi.
- *Khác cây trò chơi của mạch 1 ở đâu:* tiêu đề nói "tra giá trị", nhưng trên hình không lá nào là một giá trị đã tính từ trước. Lá X 4 → O 1 chính là $q$, có giá trị 1 đã tính ở L01-4-03, nhưng hình không đánh dấu. Lá nào là chỗ tra và phần cây nào được bỏ qua thì **không rút ra được từ trang chiếu** (L01-4-05). Trực quan ở L01-4-07 ("tính ngược từ thế cờ kết thúc") trả lời một phần, nhưng đến sau hai trang.
- Câu đầu L01-4-05 "Ở $p$, O chọn đều, rồi X theo $\pi_w$" đọc như O đi trước ở $p$, trong khi ở $p$ đến phiên X.

**Trung bình theo chính sách (4.2) (L01-4-07)**
- Kể lại được: lấy trung bình bốn giá trị nước theo xác suất chọn ¼, được $v_{\pi_w}(p)=\tfrac23$.
- Con số ⅔ dùng để làm gì: **không rút ra được từ trang chiếu** (L01-4-07, L01-4-09). Không trang nào đem nó so với giá trị 1 của nước tham lam.

**Nước tham lam (L01-4-09)**
- *Ý tưởng:* chọn nước có giá trị một bước lớn nhất; nếu bằng nhau thì theo quy tắc phá hòa, chọn ô số nhỏ nhất. Ở $p$, nước tham lam là ô 9.
- Vì sao chọn tham lam tốt hơn đi theo $\pi_w$ ngay (1 so với ⅔): **không rút ra được từ trang chiếu** (L01-4-09).
- "Hàm $v$ có thể là ước lượng": ước lượng từ đâu thì chỉ đoán được qua ô "học từ ván" ở L01-4-11.

**Mô hình sai, có mô hình và phi mô hình (L01-4-10, -11)**
- Theo $\hat\sigma$, mỗi nước của X có một nước đáp (4, 1, 1, 1) và cả bốn giá trị đều bằng 1. Quy tắc phá hòa chọn ô 1, trong khi giá trị thật chỉ là ⅔.
- Vì sao cả bốn đều thành 1 ($\hat\sigma$ không bao giờ đánh ô 9 nên đe dọa 7–8–9 biến mất): **không rút ra được từ trang chiếu** (L01-4-10). Ý này hiện chỉ nằm trong ghi chú diễn giả.
- Có mô hình thì làm phân tích một bước; phi mô hình thì "học từ ván". Học từ ván làm gì: **không rút ra được từ trang chiếu** (L01-4-11).

### 3. Các công thức chính

- **$\pi(a\mid h)\ge0,\ \sum_a\pi(a\mid h)=1$ (L01-4-02).** Kể lại được: xác suất chọn nước $a$ khi biết lịch sử $h$, các xác suất cộng lại bằng 1. Dòng thay số nối được với bảng L01-4-01. Còn hai chỗ vấp:
  - Định nghĩa dùng lịch sử $h$, nhưng dòng thay số viết $\pi_w(6\mid q)$ với $q$ là thế cờ. Đây đúng là lỗi mà L01-4-03 đã sửa cho $v$.
  - "Ở bảng trên" chỉ tới bảng của trang trước, không phải bảng trên trang này.
- **$v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03).** Kể lại đầy đủ: (1) là lợi tức, (2) là điều đã xảy ra, chỉ số $\pi$ nghĩa là các nước về sau theo $\pi$ (dòng Trực quan). Trong dòng thay số ½·1 + ½·0, số ½ là xác suất chọn (bảng L01-4-01), 1 là thắng ở ô 6, 0 là hòa ở ô 9 (hình).
- **Mệnh đề 01.14 (L01-4-04).** Kể lại được: mọi lịch sử tới cùng thế cờ có cùng giá trị, vì tương lai chỉ dựa vào thế cờ. Hai chỗ hở:
  - Giả thiết ghi "$\sigma$ cố định", chưa nói $\sigma$ chỉ dựa vào bàn. Không có điều này thì câu "tương lai chỉ dựa vào thế cờ" không suy ra được.
  - Trang không quay lại ví dụ $q$ để viết $v_{\pi_u}(q)=\tfrac12$, nên câu hỏi L01-4-03 để lại chưa được đóng trên trang.
- **(4.1) (L01-4-06).** (1) là thưởng kế tiếp, (2) là giá trị của thế cờ sau, bằng 0 khi ván hết, kỳ vọng lấy theo nước đáp của O. Dòng thay số $0+\tfrac13(1+1+1)=1$ đọc được trọn: 0 là thưởng, ⅓ là xác suất đáp của O, ba số 1 là giá trị ba thế cờ sau. Vế trái $\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ đo gì ("đánh $a$ rồi theo $\pi$"): **không rút ra được từ trang chiếu** (L01-4-06). Sinh viên chỉ đoán được bằng cách so với L01-4-03.
- **(4.2) (L01-4-07).** (1) là xác suất chọn, ở $p$ bằng ¼; (2) là vế phải của (4.1). Dòng thay số đọc được. Ký hiệu $\pi(a\mid s)$ trên thế cờ xuất hiện mà chưa trang nào nói "viết $\pi(a\mid s)$" (L01-4-04 chỉ có "$\pi$ chỉ dùng thế cờ cuối"), nên sinh viên phải tự đoán.
- **$a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09).** Kể lại được là vế phải của (4.1) với một hàm $v$ bất kỳ, và $a^*=9$ lấy từ bốn số ở L01-4-05. Công thức không tô màu $\tA$/$\tB$ như (4.1), nên phải tự nhận ra đó là cùng một biểu thức.

## Đối chiếu với nhận xét trước

| Mục trước | Đã làm | Mức độ |
|---|---|---|
| 1. L01-4-06: kỳ vọng theo O, nhãn vế trái, dòng thay số hiển thị | Có "Kỳ vọng theo nước đáp của O"; dòng thay số thành công thức hiển thị cùng màu. Không làm nhãn (3) cho vế trái (lý do trần 40) | Tốt ở hai ý; vế trái vẫn hở. Sửa được mà không tốn âm tiết (mục 2 bên dưới) |
| 2. L01-4-05: số 0, số ⅓, màu, tiêu đề, hình có lá $q$ | Có dòng giải nghĩa 0 và ⅓, có màu, có tiêu đề mới. **Không làm việc đánh dấu lá $q$ trên hình.** Bỏ nhãn "R = 0" có lý do (NT25) | Phần chữ tốt. Phần quan trọng nhất, chỗ "tra giá trị đã có", chưa làm |
| 3. L01-4-07: giải thích ¼, Trực quan "có vòng quanh không" | Đã làm | Tốt |
| 4. L01-4-09: $a^*=9$, "$v$ có thể là ước lượng", tên "quy tắc phá hòa", bỏ dòng mã hóa | Đã làm. Không làm phần so 1 với ⅔ | Tốt. Còn thiếu vai trò của (4.2) |
| 5. L01-4-04: giả thiết đủ, sửa L01-4-03 thành "mọi lịch sử tới $q$" | L01-4-03 làm tốt; số hiệu 01.14 ở tiêu đề. Giả thiết vẫn thiếu "$\sigma$ chỉ dựa vào bàn" | Làm một phần |
| 6. L01-4-10: đường tính bốn số 1 | Có cột "O đáp". Lý do "đe dọa 7–8–9" chuyển sang ghi chú diễn giả | Làm một phần, và việc chuyển sang ghi chú **trái luật** "ghi chú diễn giả không chứa ý mà mặt trang thiếu" |
| 7. L01-4-11: hình thay bảng, dòng Ví dụ | Đã làm | Tốt |
| 8. L01-4-12: gỡ mơ hồ ở (B) | Đã làm. (A) chưa được bác trên trang, nhưng suy ra được từ L01-4-06 | Tốt |
| 9. L01-4-01: cột "X thắng", đường 4–5–6 vẽ vào hình | Đã làm | Rất tốt: hiện tượng có ngay trên ví dụ |
| 10. L01-4-02: bỏ "tất định" | Đã làm, nhưng dòng thay mới dùng $q$ thay cho lịch sử | Làm, nhưng tạo một chỗ lệch ký hiệu mới |
| 11. L01-4-08: hiển thị, thứ tự, dòng ví dụ, khớp mục Dữ liệu | Đã làm. Giữ ≤ 40 theo quyết định 13 | Tốt. Năm dòng có thể vượt trần 4 mục danh sách nếu dựng bằng `<li>` |
| 12. L01-4-00: hình neo năm ô | Từ chối, có lý do (TB2) | Hợp lý |

Hai câu hỏi trước cho tác giả đều đã được trả lời: dòng mã hóa đã bỏ, hình hai lịch sử không thêm (quyết định 8).

## Nhận xét chung

Bản sửa 2 xử lý tốt phần lớn chỗ hở về chữ:
- số 0 và ¼ đã có đường tính;
- (4.1) đã nói kỳ vọng lấy theo O;
- L01-4-03 không còn dùng $v(q)$ quá sớm;
- $a^*=9$ đã có trên trang;
- mô hình đã được nối với hai mô hình cụ thể.

Còn ba chỗ hở về ý, cả ba sửa được trên trang hiện có:
1. **Chỗ "tra giá trị" chưa thấy được** (L01-4-05). Đây là điểm khác cây trò chơi của mạch 1, nhưng hình vẫn chưa chỉ ra.
2. **(4.2) treo** (L01-4-07). Con số ⅔ không được dùng lại, nên sinh viên không thấy vì sao nước tham lam có ích.
3. **Lý do mô hình sai cho nước sai** (L01-4-10) chỉ có trong ghi chú diễn giả.

Deck đang ở 72/72 trang, nên mọi đề xuất dưới đây sửa ngay trên trang hiện có.

## Góp ý theo trang (thứ tự ưu tiên)

1. **L01-4-05: cho thấy chỗ tra giá trị và phần cây được bỏ qua** (Hiểu trực quan thuật toán, Trực quan hóa, Mạch dẫn dắt)
   - Trên `cay-gia-tri-p.svg`, lá X 4 → O 1 vẽ thành bàn cờ nhỏ, giống `ban-co-q.svg` của L01-4-01, nhãn "đã tính: 1" (3 âm tiết, không tính). Dưới lá này vẽ một tam giác xám nét đứt, nhãn "không đi tiếp".
   - Hình đang ghi sẵn bốn trung bình ⅔, ⅓, ⅔, 1 ở các nhánh X, nên bốn hàng bảng hiện dần không còn gì để phát hiện. Bỏ bốn số đó khỏi SVG, hoặc cho chúng hiện cùng `data-fragment-index` với hàng bảng tương ứng.
   - Mỗi cạnh của O ghi nhãn "⅓". Nhờ vậy dòng 2 bỏ được vế "mỗi nhánh O ⅓".
   - Viết lại dòng 1 cho đúng thứ tự nước: "Sau nước của X ở $p$: O chọn đều, rồi X theo $\pi_w$ (thắng ngay nếu được)."
   - Ước tính khoảng 29/30.

2. **L01-4-06: nói nghĩa vế trái ở tiêu đề** (Liên kết ví dụ–toán)
   - Tiêu đề không tính âm tiết. Đổi thành "Phân tích một bước (4.1): đánh $a$ rồi theo $\pi$".
   - Mặt trang giữ nguyên ở 40, nhưng giờ mọi thành phần của (4.1) đều có nghĩa trên trang.

3. **L01-4-09: cho (4.2) một vai trò và nói vì sao chọn tham lam** (Từ lý thuyết đến thuật toán, Mạch dẫn dắt)
   - Thay dòng "Ở $p$: $a^*=9$." bằng công thức hiển thị thứ hai: $a^*=9:\quad \tB{1}\;>\;v_{\pi_w}(p)=\tfrac23$.
   - Thêm dòng "**Nhận xét.** Nước tham lam rồi theo $\pi_w$ hơn chỉ theo $\pi_w$."
   - Tô $\tA{R_{t+1}}$, $\tB{v(S_{t+1})}$ trong công thức định nghĩa để khớp (4.1).
   - Ký hiệu nội dòng: $v$, $v$, $\pi_w$, $\pi_w$ (4/4). Ước tính khoảng 37/40.
   - Dòng này cũng là mầm của mạch 5, nơi X chọn nước tham lam theo bảng $V$.

4. **L01-4-10: đưa lý do lên mặt trang bằng hình, và nêu vấn đề ở tiêu đề** (Trực quan hóa, Mạch dẫn dắt, luật về ghi chú diễn giả)
   - Tiêu đề: "Ví dụ: tính ở $p$ với giả thiết sai về O". Tiêu đề hiện tại dùng "mô hình" trước định nghĩa ở L01-4-11.
   - Thêm lại cây của L01-4-05 (mô tả ở mục Hình đề xuất): bốn đường mà $\hat\sigma$ chọn tô đậm, các lá 0 tô xám.
   - Bỏ cột "O đáp" vì hình đã cho thấy nước đáp. Đổi tiêu đề cột thành "theo $\hat\sigma$ | O chọn đều" để không đọc gộp hai cột.
   - Ước tính khoảng 26/30.

5. **L01-4-04: giả thiết đủ và đóng câu hỏi của L01-4-03** (Cân bằng trực giác–chứng minh)
   - Giả thiết: "X thấy cả bàn; $\sigma$, $\pi$ chỉ dựa vào thế cờ." Câu này ngắn hơn bản hiện tại 2 âm tiết và có đủ điều kiện 2.
   - Thêm "**Ví dụ.**" kèm công thức hiển thị $v_{\pi_u}(q)=\tfrac12,\ v_{\pi_w}(q)=1$. Công thức hiển thị không tính âm tiết và không thêm ký hiệu nội dòng.
   - Ước tính khoảng 39/40. Có thể thêm vào tiêu đề "… để tra lại" để nói lý do của mệnh đề.

6. **L01-4-02: thống nhất lịch sử và thế cờ** (Liên kết ví dụ–toán)
   - Thay "Ở bảng trên: …" bằng "Với mọi lịch sử $h$ tới thế cờ $q$:", kèm công thức hiển thị $\pi_w(6\mid h)=1,\ \pi_u(6\mid h)=\tfrac12$.
   - Cách viết này giống L01-4-03. Ký hiệu nội dòng 4/4, ước tính khoảng 27/40.

7. **L01-4-11: gắn hình với (4.1) và với mạch 5**
   - Đổi ô đích "phân tích một bước" thành "phân tích một bước (4.1)".
   - Đổi "học từ ván" thành "học giá trị từ ván". Cả hai nhãn ≤ 5 âm tiết.
   - Ô đích mới trả lời câu "học cái gì từ ván" ở mục Kể lại.

8. **L01-4-08: kiểm trần mục danh sách; tùy chọn nối với ví dụ**
   - Năm dòng hiện dần phải dựng bằng `<p>`, không bằng `<li>`. Nếu dựng bằng `<li>` thì vượt trần 4 mục.
   - Tùy chọn: viết "Kỳ vọng toàn phần theo thế cờ kế tiếp $s'$, tức theo nước đáp của O" và "Nước 9: thưởng 0, ba giá trị sau đều bằng 1". Hai câu này nối các bước chứng minh với ba nhánh ⅓ của L01-4-05. Tổng khoảng 46: trong trần 50 của luật, nhưng vượt quyết định 13 (xem Câu hỏi cho tác giả).

9. **L01-4-07 (nhỏ).** Chú giải (1) có thể ghi "xác suất chọn $a$ ở $s$" để giới thiệu cách viết $\pi(a\mid s)$ trên thế cờ.

## Hình đề xuất (mô tả bằng lời)

- **`cay-gia-tri-p.svg` (L01-4-05), bản sửa**
  - Gốc là bàn $p$, có bốn cạnh X 1, X 4, X 6, X 9. Không ghi trung bình trên SVG; bốn trung bình chỉ nằm ở bảng hiện dần.
  - Mỗi nhánh X có ba cạnh O, mỗi cạnh nhãn "⅓".
  - Mười hai lá giữ nhãn hiện có ("X thắng: 1", "O thắng: 0", "X không thắng: 0").
  - Lá X 4 → O 1 là bàn $q$ thu nhỏ (đường 4–5–6 như L01-4-01), nhãn "đã tính: 1". Dưới nó có tam giác xám nét đứt, nhãn "không đi tiếp".
  - Nhánh X 9 tô như hiện có.
- **Cây cho L01-4-10 (mới, dùng lại khung trên)**
  - Bốn cạnh O mà $\hat\sigma$ chọn (O 4 sau X 1; O 1 sau X 4, X 6, X 9) vẽ nét đậm, đều tới lá "X thắng: 1".
  - Bốn lá 0 (ba lá "O thắng: 0" sau O 9 và lá "X không thắng: 0") tô xám, nhãn chung "$\hat\sigma$ bỏ qua".
  - Sinh viên thấy ngay mọi lá 0 nằm ngoài đường của $\hat\sigma$. Đó chính là lý do bốn giá trị thành 1, và nhờ hình, lý do này lên mặt trang thay vì nằm trong ghi chú.
- **`mo-hinh-hai-cach.svg` (L01-4-11):** giữ bố cục, chỉ đổi hai nhãn đích như góp ý 7.

## Kiểm trình tự NT-RL-14 (điểm trừ của "Mạch dẫn dắt")

Mạch 4 là mạch khái niệm. Các bước vấn đề, trực giác, ví dụ, phát biểu, vận dụng, kiểm tra phần lớn đúng thứ tự:
- chính sách: 4-01 → 4-02;
- giá trị: dòng dẫn → 4-01 → 4-03;
- phân tích một bước: 4-05 → 4-06/07 → 4-08 → 4-09;
- mô hình: 4-10 → 4-11 → 4-12.

Các chỗ lệch còn lại:
- **L01-4-05:** thiếu bước "vấn đề". Tiêu đề nêu cách làm (nhìn một nước), chưa nêu vấn đề (cây của mạch 1 phải đi tới cuối ván), và hình chưa cho thấy phần cây được bỏ qua.
- **L01-4-07 → L01-4-09:** (4.2) không có bước vận dụng; $v_{\pi_w}(p)=\tfrac23$ không được dùng lại.
- **L01-4-10:** thiếu câu nêu vấn đề (bốn số ở $p$ đã giả thiết O chọn đều), và tiêu đề dùng "mô hình" trước định nghĩa ở L01-4-11.
- **L01-4-04:** chưa có bước vận dụng trên $q$ (góp ý 5).

Lối ra L01-4-12 → L01-5-00 chấp nhận được, vì hình L01-4-11 đã có nhánh "học từ ván". Luật "Câu hỏi:" và "Bài tập: …" chỉ áp cho mạch thuật toán; mạch 4 vẫn có "Câu hỏi:" ở L01-4-12, nên không trừ điểm.

## Câu hỏi cho tác giả

1. **Quyết định 13 (L01-4-08).** Luật cố định cho trang "Ý tưởng chứng minh: …" trần 50, nhưng quyết định 13 giữ trang này ≤ 40. Điểm này không trái luật nên không tính vào điểm, nhưng chính trần 40 ngăn việc nối bước "kỳ vọng toàn phần" với ba nhánh ⅓ của O (góp ý 8). Tác giả có muốn nới riêng trang này tới khoảng 46 không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: dòng dẫn và L01-4-12 nói rõ vì sao cần giá trị và mô hình, nhưng lý do ghi theo thế cờ (L01-4-04) và đích "học từ ván" (L01-4-11) vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước của phân tích một bước kể được bằng lời, nhưng bước then chốt "tra giá trị đã có" chưa thấy trên hình L01-4-05, và vì sao nước tham lam có ích chưa có ở L01-4-09. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, còn L01-4-05 và L01-4-10 thiếu bước nêu vấn đề, và (4.2) ở L01-4-07 không được dùng lại. |
| Trực quan hóa | 8 | Mốc 8: hình ở L01-4-01, -05, -11 mang ý chính, nhưng phép so sánh ở L01-4-10 chỉ có bảng, lý do của nó nằm trong ghi chú, và hình L01-4-05 không chỉ chỗ tra. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số đọc trọn được; còn vế trái (4.1) ở L01-4-06 chưa có nghĩa trên trang, và dòng thay số $\pi_w(6\mid q)$ ở L01-4-02 lệch lịch sử/thế cờ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: (4.1), (4.2) có Trực quan, ý tưởng chứng minh và dòng ví dụ; Mệnh đề 01.14 có trực giác từ L01-4-03 nhưng giả thiết thiếu "$\sigma$ chỉ dựa vào bàn", nên ý tưởng chứng minh không suy ra trọn từ giả thiết. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: nước tham lam sinh từ (4.1) và có cầu "$v$ có thể là ước lượng" sang mạch 5; còn (4.2) không dẫn tới bước nào. |
