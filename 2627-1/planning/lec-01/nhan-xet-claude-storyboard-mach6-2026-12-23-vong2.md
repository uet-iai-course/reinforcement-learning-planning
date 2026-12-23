# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thăm dò bằng nước ε-tham lam", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 17 trang (L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-00, L01-5-11, L01-7-03, L01-7-05, L01-5-05, L01-7-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Thăm dò bằng nước ε-tham lam", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét bản sửa 2: storyboard mạch 6 "Thăm dò bằng nước ε-tham lam" (L01-6-00 … L01-6-11)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến. Các hình còn ghi "cần thêm/cần đổi" ở mục 10.2 được coi là đã vẽ xong.)*

### 1. Ý đồ của phần này

Sau hai ván ở mạch 5, X đi ô 4 vì ô 4 có giá trị cao nhất (0,75), dù ô 4 thắng ít nhất khi X chơi tốt nhất. Ô 9 thì thắng chắc, nhưng vẫn ở 0,5 và chưa được ván nào. Giá trị của một ô chỉ đổi khi X đi ô đó, nên nếu cứ chọn nước lớn nhất thì X không bao giờ biết ô 9 tốt (L01-6-01). Mạch này đặt tên cho hai lối chọn là khai thác và thăm dò, rồi đưa ra nước ε-tham lam để nước nào cũng có xác suất được chọn. Thuật toán học đổi thêm một chỗ: nước thăm dò không làm mục tiêu cho thế cờ trước nó. Sau đó mạch chạy tay một ván có ô 9, nêu bảo đảm hội tụ, và nêu cái giá khi ε nhỏ (trung bình 40 lần qua $p$ mới thử ô 9).

Những chỗ không kể lại được:
- **Vì sao "mãi":** không rút ra được từ trang chiếu (L01-6-01). Trang ghi "X luôn chọn ô 4". Sinh viên sẽ hỏi: ô 4 thua vài ván thì giá trị tụt và X sẽ đổi nước. Trang không nói ô 9 chỉ được chọn khi cả ô 1, 4, 6 đều dưới 0,5 (vì phá hòa ưu tiên ô số nhỏ). Thiếu ý này thì dòng dẫn "bỏ qua mãi" ở L01-6-00 chưa có căn cứ.
- **Thăm dò tốn gì:** trang chiếu cho thông tin sai (L01-6-02). Dòng "Ở $p$, thử ô 9 có thể mất ván" mâu thuẫn với "Ô 9 thắng chắc" ở trang ngay trước. Sinh viên không biết cái giá của thăm dò là gì.
- **Giới hạn đã được gỡ chưa:** không rút ra được từ trang chiếu (L01-6-06, L01-6-07). Sau ván thăm dò, ô 9 chỉ lên "ngang ô 4", và phá hòa vẫn chọn ô 4. Không trang nào cho thấy ô 9 rồi sẽ vượt ô 4 và thành nước được chọn.

### 2. Các phương pháp và thuật toán

**(a) Nước luôn tham lam** (mốc so sánh, từ mạch 5): luôn chọn nước có giá trị lớn nhất. Giới hạn của nó nằm ở L01-6-01.

**(b) Nước ε-tham lam (L01-6-03)**
- *Ý tưởng:* phần lớn số lần đi nước tốt nhất theo bảng, đôi khi rút ngẫu nhiên đều trên các ô trống.
- *Các bước:*
  1. Tìm nước tham lam.
  2. Rút thăm: với phần 1 − ε thì lấy nước tham lam. Với phần ε thì chọn đều một ô trống, có thể trúng lại ô tham lam.
  3. Nếu ô được chọn có giá trị thấp hơn ô tham lam thì đánh dấu là nước thăm dò.
- *Vì sao giải được vấn đề:* nước nào cũng có xác suất dương, nên ô 9 rồi sẽ được thử. Giá của việc này ở L01-6-08: với ε = 0,1, ô 9 chỉ có xác suất 0,025 mỗi lần, trung bình 40 lần qua $p$ mới thử một lần.
- *Khác nước luôn tham lam ở:* có thêm nhánh rút ngẫu nhiên.
- *Chỗ vấp:* L01-6-06 gọi nhánh ngẫu nhiên là "nhánh ε", còn thanh xác suất ở L01-6-03 ghi "chọn đều". Sinh viên phải tự nối hai tên.

**(c) Học giá trị với nước ε-tham lam (L01-6-04 … L01-6-06)**
- *Ý tưởng:* học như Thuật toán 01.20, nhưng chọn nước bằng ε-tham lam và không dời giá trị của thế cờ trước khi nước vừa đi là nước thăm dò.
- *Các bước:*
  1. Mỗi lượt của X, chọn nước ε-tham lam và biết nước đó có phải thăm dò không.
  2. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời giá trị thế cờ trước về giá trị thế cờ vừa tới.
  3. Nếu X kết thúc ván thì dừng.
  4. O đi. Nếu O kết thúc ván thì dời giá trị thế cờ vừa tới về 0 rồi dừng.
  5. Nhớ thế cờ vừa tới làm "thế cờ trước", kể cả khi nó là thế cờ thăm dò.
- *Vì sao bỏ qua:* mục tiêu $V(\tilde s')$ ước lượng ván khi X chơi tốt nhất. Ván hòa ở $q$ là do X đi 9, không do nước 4 (L01-6-04).
- *Khác Thuật toán 01.20 ở:* hai dòng tô ở L01-6-05.
- *Chạy tay L01-6-06:* nhánh ε chọn ô 9 (thăm dò), O đi 1, X đi 6 theo nhánh tham lam và thắng, $V(\tilde s_9)$ từ 0,5 lên 0,75. Lỗi ghi sai $q$ đã được sửa.
- *Chỗ không kể lại được:*
  - **"Thuật toán 01.23" ở L01-6-10 là thuật toán nào:** không rút ra được từ trang chiếu (L01-6-05). Trang listing chỉ ghi "Giống Thuật toán 01.20", không có số 01.23.
  - **0,75 ở L01-6-06 từ đâu ra:** không rút ra được từ trang chiếu. Ô chỉ ghi "0,5 → 0,75", không có phép tính.
  - **Vì sao ô 9 là thăm dò mà $V(\tilde s_9)$ vẫn được dời:** chỉ đoán được qua chú thích "▷ cả sau nước thăm dò" ở L01-6-05. Hình L01-6-04 có mũi tên gạch "không dời" cho $\tilde s_4$, nhưng không có mũi tên nào cho thấy thế cờ thăm dò "sau X 9" vẫn học (về 0 khi hòa).
  - **Vai trò từng giả thiết của bảo đảm hội tụ:** không rút ra được từ trang chiếu (L01-6-07), nhất là "O cố định" và "bước học giảm dần". Dòng "Thử mãi mọi nước, rồi lấy trung bình" chỉ khớp ε > 0, và mơ hồ khớp bước học giảm dần.

### 3. Các công thức chính

- **Công thức xác suất của nước ε-tham lam (L01-6-03):**
  - (1) $1-\varepsilon$: phần của nhánh tham lam, luôn rơi vào $a^*$.
  - (2) $\varepsilon/|\mathcal A(s)|$: phần ε chia đều cho các ô trống ($\mathcal A(s)$ đã được định nghĩa trên trang).
  - $a^*$ nhận cả hai phần, các nước khác chỉ nhận phần (2).
  - Thay số ở $p$, ε = 0,2: ô 4 được 0,8 + 0,05 = 0,85; ô 1, 6, 9 mỗi ô 0,05.
  - Kể lại được đầy đủ. Còn lệch tên nhỏ: chú giải (1) ghi "nước tham lam", hình ghi "nhánh tham lam".
- **Cờ thăm dò, $V(\tilde s)<V(\tilde s^*)$ (L01-6-05):** so giá trị nước được chọn với giá trị nước tham lam. Nhỏ hơn thì tắt cập nhật cho thế cờ trước. Khớp định nghĩa ở L01-6-02. Kể lại được.
- **Cập nhật (5.1) dùng ở L01-6-06 và L01-6-11:**
  - Giá trị mới = giá trị cũ + α × (mục tiêu − giá trị cũ).
  - L01-6-04 gọi đúng tên mục tiêu là $V(\tilde s')$.
  - L01-6-11 có đủ ba dòng thay số. L01-6-06 chỉ có kết quả, không có đường tính.
- **Bảo đảm hội tụ (L01-6-07):** kể lại được kết luận: đủ bốn giả thiết thì giá trị tới xác suất thắng khi X chơi tốt nhất. Hai ý không rút ra được từ trang chiếu: vai trò của từng giả thiết, và hệ quả "nước tham lam thành nước tốt nhất" (X sẽ chọn ô 9).
- **Số 40 (L01-6-08):** có xác suất 0,025 trên trang, nhưng không có dòng "1/0,025 = 40". Sinh viên phải tự suy ra.

---

## Đối chiếu với nhận xét trước

| Mục | Đề xuất trước | Đã làm? | Mức |
|---|---|---|---|
| 1 | L01-6-06: sửa $q$ | Có: "sau X 9, O 1" | Tốt. Lỗi nghiêm trọng nhất đã hết |
| 1 | L01-6-06: ô 9 của bảng $V$ đổi bằng fragment, có dòng Diễn giải | Có | Tốt |
| 1 | L01-6-06: lý do "0,5 < 0,75", hàng dòng 2.2 ở $p$, phép tính 0,5 + 0,5(1 − 0,5) | Chưa | Hàng dòng 2.2 được chuyển vào ghi chú diễn giả, mà luật không cho ghi chú mang ý trang thiếu. Phép tính vẫn thiếu, dù số trong ô bảng không tính âm tiết |
| 2 | L01-6-04: kéo hình tới "→ O 6 → hòa"; câu 1, câu 2 gọi tên $V(\tilde s')$; tách câu "Ván hòa do X 9" | Có | Tốt |
| 2 | L01-6-04: nhãn "V = 1", "V = 0,5" | Không (quyết định 11) | Chấp nhận được, vì nhãn sẽ lộ đáp án L01-6-10(a). Hình vẫn thiếu mũi tên "thế cờ thăm dò vẫn học" |
| 3 | L01-6-01: cơ chế "V chỉ đổi khi X đi ô đó"; nhãn "X chọn" | Có | Tốt |
| 3 | L01-6-01: quy tắc phá hòa, nhãn "quá cao/quá thấp" | Không | Lý do bác bỏ ("sai thứ tự với $V(\tilde s_4)=0{,}75$") chưa đúng: phá hòa không giải thích nước hôm nay mà giải thích vì sao ô 9 bị bỏ *mãi* (Ví dụ 01.12 của ghi chú). Ý "mãi" vẫn chưa có trên trang |
| 4 | L01-6-02: định nghĩa thăm dò hết vòng quanh; thêm dòng Trực quan | Có, nhưng nội dung sai | Dòng Trực quan lấy ô 9 làm ví dụ cho "có thể mất ván", trong khi ô 9 thắng chắc. Tên "nước thăm dò" vẫn chưa được đặt trong định nghĩa |
| 4 | Nhãn "khai thác/thăm dò" trên thanh xác suất | Không | Câu "Ở $p$: ô 4 khai thác…" bị bỏ, không chuyển đi đâu |
| 5 | L01-6-07: thêm Trực quan, bỏ bảng "Nếu thiếu" | Có một phần | Dòng Trực quan chung chung, không đặt trên ví dụ. Bỏ bảng làm mất luôn vai trò của các giả thiết. Chưa có "nước tham lam thành nước tốt nhất" |
| 6 | L01-6-05: listing đủ, chú thích "▷ cả sau nước thăm dò", dòng "ε = 0" | Có đủ | Rất tốt |
| 7 | L01-6-03: chú giải (2) "chia đều"; định nghĩa $\mathcal A(s)$ | Có | Tốt. Còn sót nhãn "nhánh ε" trên thanh |
| 8 | L01-6-08: dòng "40 lần" | Có | Tốt |
| 9 | Nhãn "Giả thiết:", "Đầu vào:"; L01-6-11(a) gọi tên hai số; ba phép tính viết cùng dạng; đổi bài tập sang 01.18 | Có | Tốt. L01-6-10(a) vẫn lặp gần hết L01-6-04 |

Tóm lại: các lỗi nặng của vòng trước (ghi sai $q$, listing có "…", $\mathcal A(s)$ chưa có nghĩa, bài tập hỏi lại trang đầu) đã được sửa tốt. Còn ba chỗ chưa xong: ý "mãi", chỗ nối từ giới hạn được gỡ sang hội tụ, và trực giác cho hội tụ. Bản sửa cũng sinh thêm một lỗi mới ở L01-6-02.

---

## Kiểm trình tự NT-RL-14 (vòng rút gọn của cải tiến)

| Bước | Trang | Nhận xét |
|---|---|---|
| Giới hạn cụ thể của thuật toán trước | L01-6-01 | Đạt: có số, có cơ chế. Còn thiếu ý "mãi" |
| Khái niệm | L01-6-02 | **Lệch nhẹ:** định nghĩa đi trước trực giác (phát biểu → trực giác). Dòng trực giác lại dùng sai ví dụ |
| Ý tưởng kèm thay số | L01-6-03, L01-6-04 | L01-6-03 đạt. L01-6-04 không có số, đã được chấp nhận ở vòng trước |
| Listing đủ, dòng đổi tô | L01-6-05 | Đạt. Thiếu số hiệu "Thuật toán 01.23" trên trang |
| Chạy tay hiện dần ngay sau listing | L01-6-06 | Đúng vị trí, có fragment. Ô cập nhật chưa có đường tính |
| Đánh giá | L01-6-07 (+ chi phí ở L01-6-08) | Có. Trực giác chưa đặt trên ví dụ |
| Câu hỏi | L01-6-08 | Đạt |
| Bài tập cuối mạch | L01-6-09 | Đạt (Bài tập 01.18 vận dụng đúng quy tắc bỏ qua). Dòng 2 thừa |
| Bài tập tổng hợp có lời giải | L01-6-10, L01-6-11 | Đạt TB32. Câu (a) lặp L01-6-04 |

Chỗ chuyển còn thiếu lý do: **L01-6-06 → L01-6-07**. Ván thăm dò chỉ đưa ô 9 lên ngang ô 4, và phá hòa vẫn chọn ô 4. Trang hội tụ đến ngay mà không trang nào nói "thêm ván thì sao".

---

## Đề xuất theo trang (xếp theo mức cần sửa)

### 1. L01-6-02: sửa dòng Trực quan
- Thay bằng: "**Trực quan.** Ở $p$, thăm dò có thể thua (ô 1) nhưng cho dữ liệu (ô 9)."
  - Ô 1 đã thua một ván, nên đúng là thăm dò có thể thua.
  - Ô 9 chưa có ván nào, nên thăm dò ở đây cho dữ liệu.
  - Ước khoảng 39/40; cần đo lại bằng `dem_mat_do.py`.
- Đặt dòng Trực quan *trước* khối Định nghĩa: vấn đề → trực giác → phát biểu, đúng thứ tự của mạch khái niệm.
- Nếu còn chỗ, kết dòng hai bằng "(nước thăm dò)", để thuật ngữ dùng ở L01-6-04 và L01-6-05 có chỗ đặt tên.

### 2. L01-6-06 → L01-6-07: cho thấy giới hạn được gỡ, và vì sao hội tụ
Viết lại L01-6-07 (trang "Hội tụ: …", trần 50 theo luật cố định):
- "**Bảo đảm:** O cố định, $\varepsilon>0$, bước học giảm dần, bỏ qua sau nước thăm dò." (giữ nguyên)
- "Khi đó $V$ tới xác suất thắng khi chơi tốt nhất; ô 9 thành nước tham lam." Dòng này nối kết luận về đúng giới hạn ở L01-6-01.
- "**Trực quan.** Thử mãi mọi nước, lấy trung bình các mục tiêu từ nước tham lam."
  - "thử mãi" ứng với ε > 0;
  - "trung bình" ứng với bước học giảm dần;
  - "từ nước tham lam" ứng với quy tắc bỏ qua.
- Ước 48–50 âm tiết. Con số này vượt mức tự đặt ≤ 40 (quyết định 13) nhưng nằm trong trần 50 của luật cố định (xem Câu hỏi cho tác giả 1).
- Nếu muốn trực giác đặt trên ví dụ thay cho dòng Trực quan, có thể dùng hình. Vẽ lại biểu đồ cột của L01-6-01:
  - mũi tên từ mỗi cột giá trị tới vạch "thắng khi chơi tốt nhất": ô 4 xuống, ô 9 lên;
  - nhãn "mỗi lần thử: thắng" trên ô 9;
  - ngôi sao "X chọn" chuyển sang ô 9.

  Các nhãn ≤ 5 âm tiết, nên không tính vào số đếm.

### 3. L01-6-06: đường tính và chỗ nối với listing
- Hàng 1, cột Kết quả: "nhánh ε: ô 9; 0,5 < 0,75: thăm dò".
- Hàng 2: "nhớ $\tilde s_9$, dù thăm dò" (+2 âm tiết). Hàng này khớp chú thích "▷ cả sau nước thăm dò" của listing.
- Hàng 4: "0,5 + 0,5 (1 − 0,5) = 0,75, đổi". Số trong ô bảng không tính, nên không tốn âm tiết.
- Ước khoảng 40/40. Nếu vượt, bỏ chữ "lên" trong dòng Diễn giải.

### 4. L01-6-01: thêm ý "mãi"
- Dòng 1: "X chọn ô 4; $V$ của một ô chỉ đổi khi X đi ô đó."
- Dòng 2: "Ô 9 thắng chắc, chỉ được chọn khi ô 1, 4, 6 đều dưới 0,5."
- Hai ý "vẫn 0,5" và "chưa được thử" đã có trên hình (cột 0,5, nhãn "0 ván"). Ước 29/30.
- Nhờ dòng 2, dòng dẫn "bỏ qua mãi" ở L01-6-00 có căn cứ trên trang. Quy tắc phá hòa đã có từ mạch 5.

### 5. L01-6-05: ghi số hiệu thuật toán, nối listing với lý thuyết
- Dòng đầu: "Thuật toán 01.23 giống Thuật toán 01.20, trừ các dòng tô." (khoảng 22/40). Nhờ vậy L01-6-10 dẫn "Thuật toán 01.23" mới có chỗ dựa.
- Thêm chú thích trong khối `<pre>` (không tính âm tiết):
  - dòng chọn đều: "▷ kể cả ô của $\tilde s^*$", nối với số hạng (2) ở L01-6-03;
  - dòng cờ thăm dò: "▷ định nghĩa thăm dò", nối với L01-6-02.

### 6. L01-6-04: cho thấy thế cờ thăm dò vẫn học
- Trên `quy-tac-bo-qua.svg`, thêm mũi tên cập nhật từ "hòa" về "sau X 9", nhãn "vẫn học". Mũi tên này nằm cạnh mũi tên gạch "không dời" về "sau X 4", nên hình cho thấy cả hai vế của quy tắc mà không cần thêm số (giữ quyết định 11).
- Ghi "O 1" trên mũi tên "sau X 4" → "thế cờ q".

### 7. L01-6-03: thống nhất tên các nhánh
- Chú giải (1) đổi thành "nhánh tham lam", khớp với hình.
- Đoạn 0,2 của thanh ghi "nhánh ε, chọn đều" (4 âm tiết), khớp với cách gọi ở L01-6-06.
- Trang đang có hai phần tử mới: nước ε-tham lam và $\mathcal A(s)$. Có thể đặt trước $\mathcal A(p)$ thành ngoặc dưới bốn nhóm cột ở L01-6-01, nhãn "$\mathcal A(p)$: ô trống". L01-6-01 hiện không có phần tử mới, và bốn nhóm cột 1, 4, 6, 9 chính là $\mathcal A(p)$. Khi đó dòng ở L01-6-03 thành dòng nhắc lại.

### 8. L01-6-09: bỏ dòng thừa
- Dòng "Giả sử cập nhật cả sau nước thăm dò." trái với câu (a), vốn so cả hai cách. Bỏ dòng này và viết lại (a): "(a) Mô tả các xác suất $V$ hội tụ tới khi bỏ qua và khi cập nhật cả sau nước thăm dò." Ước khoảng 52/60.

### 9. Các tinh chỉnh khác
- **L01-6-10(a):** hình L01-6-04 đã ghi "X 9, thăm dò", nên đổi câu hỏi thành "(a) Nêu giá trị khởi tạo của thế cờ sau X 6 và sau X 9 ở $q$." Lời giải (a) ở L01-6-11 giữ nguyên ý.
- **L01-6-11, hàng X 9:** cột Cặp ghi "$\tilde s_4$ → sau X 9", cột Giá trị mới ghi "bỏ qua, giữ 0,75", để cột Cặp nhất quán (nếu vừa 40).
- **L01-6-08:** viết "Trung bình $1/0{,}025=40$ lần qua $p$ mới thử ô 9." để số 40 có đường tính.
- **Mục "Câu chuyện":** câu "giới hạn ở trang đầu được gỡ" nói quá so với mặt trang L01-6-06. Sau đề xuất 2 thì câu này mới đúng.
- **Ba hình còn việc dở** (H7 nhãn, H9 "→ O 6 → hòa", H10 X 9 nét đứt): cần làm xong trước khi dựng trang. Điểm dưới đây giả định ba việc này đã xong.

---

## Điểm trừ (mã trang, tiêu chí)

- **Ý đồ của mạch**
  - L01-6-02: cái giá của thăm dò nêu bằng ví dụ sai (ô 9 "có thể mất ván").
  - L01-6-01: thiếu căn cứ cho "bỏ qua mãi".
  - L01-6-06, L01-6-07: giới hạn mới được gỡ một nửa (ngang ô 4), không trang nào cho thấy ô 9 thành nước được chọn.
- **Hiểu trực quan thuật toán**
  - L01-6-06: 0,75 không có đường tính.
  - L01-6-05: thiếu số hiệu Thuật toán 01.23.
  - L01-6-04: hình chưa cho thấy thế cờ thăm dò vẫn học.
  - L01-6-07: vai trò của các giả thiết không kể lại được.
- **Mạch dẫn dắt (lệch NT-RL-14)**
  - L01-6-02: phát biểu trước trực giác.
  - L01-6-06 → L01-6-07: chuyển thiếu lý do.
  - L01-6-10(a): lặp L01-6-04.
  - L01-6-09: dòng 2 trái với câu (a).
- **Trực quan hóa**
  - L01-6-07: quá trình hội tụ chỉ viết bằng chữ.
  - L01-6-04: hình thiếu mũi tên "vẫn học".
  - L01-6-03: thanh xác suất thiếu nhãn "nhánh ε".
- **Liên kết ví dụ–toán**
  - L01-6-06: phép tính (5.1) chưa thay số.
  - L01-6-03 và L01-6-06: lệch tên nhánh ("chọn đều" và "nhánh ε").
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: trực giác chung chung, không đặt trên ví dụ, không gắn với từng giả thiết.
- **Từ lý thuyết đến thuật toán**
  - L01-6-05: dòng "chọn đều" và dòng cờ thăm dò chưa được nối trên trang với số hạng (2) và với định nghĩa ở L01-6-02.
  - L01-6-05: dòng $\tilde s_{\text{trước}}\leftarrow\tilde s$ có chú thích, nhưng chưa trang nào phát biểu tính chất "thế cờ thăm dò vẫn học" để chú thích đó dựa vào.

---

## Câu hỏi cho tác giả

1. **Trần của L01-6-07.** Luật cố định cho trang "Hội tụ: …" trần 50, còn quyết định 13 tự giữ ≤ 40 vì `deck_lint.py` chưa biết mức này. Đề xuất 2 cần khoảng 48–50. Tác giả có đồng ý dùng trần 50 của luật cố định không?
2. **Nếu dùng phương án có hình ở L01-6-07:** trang "Hội tụ: …" có hình thì áp trần 50 hay trần 30 của trang có hình? Luật hiện chưa nói rõ.
3. **Nhánh "bỏ qua" chưa được chạy trên số trong lượt chạy tay.** Lượt chạy tay (L01-6-06) để thăm dò ở nước đầu, nên dòng đổi thứ hai không bao giờ bỏ qua. Nhánh này chỉ chạy với số ở bài tập tổng hợp. Muốn chạy tay qua nhánh bỏ qua thì phải dùng ván của Bài tập 01.9, và như vậy lộ lời giải bài tổng hợp. Luật vòng rút gọn chỉ đòi một bước chạy tay, nên không trừ điểm ở đây. Tác giả có chấp nhận cách chia này không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: lý do cần thăm dò đọc được từ L01-6-01, nhưng ý "mãi" thiếu căn cứ, cái giá của thăm dò ở L01-6-02 nêu sai ví dụ, và giới hạn chỉ được gỡ tới "ngang ô 4". |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: listing đủ, chạy tay đúng, các bước kể lại được bằng lời; còn phải đoán đường tính 0,75 (L01-6-06), số hiệu 01.23 (L01-6-05) và việc thế cờ thăm dò vẫn học (L01-6-04). |
| Mạch dẫn dắt | 8 | Mốc 8: các bước NT-RL-14 đúng thứ tự, mỗi trang đẩy câu hỏi thêm một bước; còn L01-6-06 → L01-6-07 chuyển thiếu lý do, L01-6-02 phát biểu trước trực giác, L01-6-10(a) lặp L01-6-04. |
| Trực quan hóa | 8 | Mốc 8: biểu đồ cột, thanh xác suất, dải quy tắc bỏ qua và ô bảng đổi đều mang ý chính; quá trình hội tụ ở L01-6-07 vẫn chỉ viết bằng chữ, hình L01-6-04 thiếu vế "vẫn học". |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số hạng của công thức xác suất có nghĩa kèm thay số, (5.1) có thay số ở L01-6-11; còn ô cập nhật ở L01-6-06 chưa thay số và lệch tên "nhánh ε". |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: nước ε-tham lam và quy tắc bỏ qua có trực giác trên ví dụ; kết quả hội tụ chỉ có một dòng trực giác chung, không trên ví dụ, không giải thích vai trò từng giả thiết. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: hai dòng đổi gắn rõ với L01-6-03 và L01-6-04; còn dòng chọn đều và dòng cờ thăm dò chưa được nối trên trang với số hạng (2) và định nghĩa, và chưa trang nào nêu tính chất "thế cờ thăm dò vẫn học" cho dòng nhớ thế cờ trước. |
