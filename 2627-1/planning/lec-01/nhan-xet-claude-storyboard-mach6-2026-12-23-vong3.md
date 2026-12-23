# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Thăm dò bằng nước ε-tham lam", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 17 trang (L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-00, L01-5-11, L01-7-03, L01-7-05, L01-5-05, L01-7-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Nhận xét bản sửa 3: storyboard mạch 6 "Thăm dò bằng nước ε-tham lam" (L01-6-00 … L01-6-11)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến. Các hình còn ghi "cần đổi/cần thêm" ở mục 10.2 (H7, H8, H9, H10) được coi là đã vẽ xong.)*

### 1. Ý đồ của phần này

Sau hai ván, bảng $V$ đặt ô 4 cao nhất (0,75), nên nước tham lam là ô 4. Theo vạch "thắng khi chơi tốt nhất" trên hình, ô 9 là ô thắng chắc, nhưng giá trị của nó vẫn 0,5. Giá trị của một ô chỉ đổi khi X đi ô đó, mà khi phá hòa ô 9 lại đứng cuối, nên chơi luôn tham lam thì X có thể không bao giờ thử ô 9 (L01-6-01). Mạch này đặt tên cho hai cách chọn là khai thác và thăm dò. Sau đó mạch đưa ra nước ε-tham lam để nước nào cũng có xác suất được chọn, và thêm một quy tắc: nước thăm dò không làm mục tiêu cho thế cờ trước nó. Mạch chạy tay một ván thăm dò, đưa ô 9 lên ngang ô 4. Cuối cùng mạch nêu bốn giả thiết để giá trị hội tụ và ô 9 thành nước tham lam, và nêu cái giá: ε nhỏ thì trung bình phải qua $p$ 40 lần mới thử ô 9.

Những chỗ còn hụt:
- **Từ "ngang ô 4" tới "thành tham lam":** không rút ra được từ trang chiếu (L01-6-06 → L01-6-07). L01-6-06 dừng ở "ô 9 ngang ô 4", mà khi phá hòa ô 4 vẫn thắng. L01-6-07 chỉ nêu điểm đến ("Ô 9 được 1"). Không trang nào nói vì sao các lần thử sau sẽ đẩy ô 9 vượt ô 4: mỗi lần ô 9 được cập nhật, mục tiêu đều là 1.
- **"X luôn chọn ô 4" (L01-6-01):** sinh viên dễ cãi. Ô 4 thua một ván thì tụt xuống 0,375, và X đổi sang ô 6. Chữ "luôn" đúng với *quy tắc* luôn tham lam, không đúng với *ô 4*.

### 2. Các phương pháp và thuật toán

**(a) Nước luôn tham lam** (mốc so sánh, từ mạch 5): chọn ô có $V$ lớn nhất, phá hòa theo ô số nhỏ. Giới hạn của nó ở L01-6-01: ô chưa thử thì không bao giờ có dữ liệu.

**(b) Nước ε-tham lam (L01-6-03)**
- *Ý tưởng:* phần lớn số lần đi nước tham lam; với xác suất ε thì rút đều một ô trống.
- *Các bước bằng lời:*
  1. Tìm nước tham lam.
  2. Rút thăm. Trúng nhánh tham lam thì đi nước đó. Trúng nhánh ε thì chọn đều một ô trống; ô tham lam cũng có thể trúng.
  3. Nếu ô được chọn có giá trị thấp hơn ô tham lam thì đánh dấu là nước thăm dò.
- *Vì sao giải được vấn đề:* nước nào cũng có xác suất dương, nên ô 9 rồi sẽ được thử.
- *Khác (a) ở:* có thêm nhánh rút ngẫu nhiên.
- Kể lại được đầy đủ. Tên nhánh đã khớp giữa L01-6-03 và L01-6-06.

**(c) Thuật toán 01.23 (L01-6-04 … L01-6-06)**
- *Ý tưởng:* như Thuật toán 01.20, nhưng chọn nước bằng ε-tham lam và không dời thế cờ trước về một thế cờ thăm dò.
- *Các bước bằng lời:*
  1. Chọn nước ε-tham lam và biết nước đó có phải thăm dò không.
  2. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời giá trị thế cờ trước về giá trị thế cờ vừa tới.
  3. Nếu X kết thúc ván thì dừng.
  4. O đi. Nếu O kết thúc ván thì dời giá trị thế cờ vừa tới về 0 rồi dừng.
  5. Nhớ thế cờ vừa tới làm thế cờ trước, kể cả khi đó là thế cờ thăm dò.
- *Vì sao bỏ qua:* mục tiêu phải ước lượng ván khi X chơi tốt nhất, mà từ $q$ X chơi tốt nhất thì thắng. Hình L01-6-04 vẽ đủ hai vế: mũi tên gạch "không dời" về "sau X 4", và mũi tên "vẫn học" từ "hòa" về "sau X 9".
- *Khác Thuật toán 01.20 ở:* hai dòng tô "▷ đổi" và một hàm "▷ mới".
- *Chạy tay (L01-6-06):* nhánh ε chọn ô 9; vì 0,5 < 0,75 nên đây là nước thăm dò. O đi ô 1. Thế cờ sau X 9 vẫn được nhớ dù là thăm dò. X đi ô 6 theo nhánh tham lam và thắng, nên $V(\tilde s_9)$ thành 0,5 + 0,5 (1 − 0,5) = 0,75.
- Nhánh "bỏ qua" chạy bằng số ở L01-6-11.
- Kể lại được và khớp với listing.

**(d) Bảo đảm hội tụ (L01-6-07)**
- Kể lại được phần "cần": mỗi giả thiết thiếu thì hỏng gì, theo cột "Nếu thiếu".
- **Vì sao bốn giả thiết là đủ:** không rút ra được từ trang chiếu (L01-6-07). Trang không có dòng nào đặt cơ chế lên ví dụ, chẳng hạn "mỗi lần ô 9 được cập nhật, mục tiêu là 1".
- Hai ô "đích di chuyển" và "lệch về thăm dò" phải đoán nghĩa. Ô thứ hai thì cố ý để Bài tập 01.18 trả lời, nên chấp nhận được.

### 3. Các công thức chính

- **Xác suất của nước ε-tham lam (L01-6-03):**
  - (1) $1-\varepsilon$ là nhánh tham lam, luôn rơi vào $a^*$.
  - (2) $\varepsilon/|\mathcal A(s)|$ là phần ε chia đều cho các ô trống.
  - $a^*$ nhận cả hai phần. Thay số ở $p$: ô 4 được 0,85, mỗi ô khác 0,05.
  - Kể lại được đầy đủ.
- **Cờ thăm dò $V(\tilde s)<V(\tilde s^*)$ (L01-6-05):** so giá trị ô được chọn với ô tham lam; nhỏ hơn thì tắt cập nhật cho thế cờ trước. Có thay số ở L01-6-06 (0,5 < 0,75) và L01-6-11 (0,5 < 1). Kể lại được.
- **Cập nhật (5.1) ở L01-6-06 và L01-6-11:**
  - Kể lại được dạng "giá trị cũ + α × (mục tiêu − giá trị cũ)" nếu nhớ mạch 5.
  - **α là gì, và số 0,5 nào là α, số 0,5 nào là giá trị cũ:** không rút ra được từ trang chiếu của mạch 6 (L01-6-06). Trang chỉ ghi "$\alpha=0{,}5$", không có chữ "bước học", trong khi lần cuối α được gọi tên là L01-5-04, cách khoảng 14 trang. Hai số 0,5 đứng cạnh nhau trong "0,5 + 0,5 (1 − 0,5)". Chỉ dòng (c) ở L01-6-11 (0,75 + 0,5 (0,5 − 0,75)) mới tách được các vai.
- **Số 40 (L01-6-08):** có đường tính "1 : 0,025". Kể lại được.

---

## Đối chiếu với nhận xét trước

| Mục | Đề xuất trước | Đã làm? | Mức |
|---|---|---|---|
| 1 | L01-6-02: sửa dòng Trực quan (ô 1 thua, ô 9 cho dữ liệu), đặt trước Định nghĩa, đặt tên "nước thăm dò" | Có | Tốt. Lỗi ví dụ sai đã hết, thứ tự trực giác → phát biểu đã đúng. Câu định nghĩa "đi nước thăm dò, có $V$ dưới mức lớn nhất" vẫn đọc như vòng quanh nhẹ (đề xuất 5) |
| 2 | L01-6-07: nối kết luận về giới hạn ở L01-6-01; trực giác gắn từng giả thiết | Có một phần (phương án B) | Khá. Bảng `Giả thiết \| Nếu thiếu` đưa vai trò từng giả thiết lên mặt trang, và dòng "Ô 9 được 1: thành tham lam" nối về L01-6-01. Mất phần trực giác "vì sao đủ"; điểm đến có mà đường đi chưa có |
| 3 | L01-6-06: phép so 0,5 < 0,75; "dù thăm dò"; thay số (5.1) | Có đủ | Tốt. Còn α chưa được gọi tên (đề xuất 2) |
| 4 | L01-6-01: căn cứ cho chữ "mãi" | Có, theo cách khác | Tốt. "đứng cuối khi phá hòa" gọn hơn đề xuất cũ, sinh viên chỉ cần suy một bước. Chữ "luôn" ở dòng 1 còn dễ bị cãi (đề xuất 6) |
| 5 | L01-6-05: số hiệu 01.23; chú thích "▷ kể cả ô của $\tilde s^*$", "▷ định nghĩa thăm dò" | Có đủ, thêm "▷ mới" | Rất tốt |
| 6 | L01-6-04: mũi tên "vẫn học", nhãn "O 1" | Có (trong đặc tả hình); thêm dòng "Từ $q$, X chơi tốt nhất thì thắng" | Tốt. Hình mang cả hai vế của quy tắc. Dòng 2 còn từ mơ hồ "ước lượng ván" |
| 7 | L01-6-03: thống nhất tên nhánh; chuyển $\mathcal A(p)$ sang L01-6-01 | Có phần tên nhánh; bác phần $\mathcal A(p)$ vì NT25 | Lý do bác hợp lý. Nhãn "khai thác/thăm dò" trên thanh (từ vòng trước nữa) vẫn chưa làm, không ghi lý do |
| 8 | L01-6-09: bỏ dòng trái với câu (a) | Có | Tốt |
| 9 | L01-6-10(a); hàng X 9 ở L01-6-11; "1/0,025" ở L01-6-08; câu "giới hạn được gỡ" ở mục Câu chuyện | Có đủ | Tốt. Mục Câu chuyện giờ khớp mặt trang. Bốn hình vẫn còn việc dở trong đặc tả |

Tóm lại: mọi lỗi nội dung của vòng trước đã hết. L01-6-02 hết ví dụ sai, L01-6-01 có cơ chế "mãi", L01-6-06 có đường tính, L01-6-05 nối đủ với lý thuyết. Còn ba chỗ:
1. Cơ chế làm ô 9 vượt ô 4: hội tụ mới có điểm đến, chưa có lý do trên ví dụ.
2. α chưa được gọi tên ở mạch 6.
3. Thanh xác suất chưa nối với hai khái niệm khai thác và thăm dò.

---

## Kiểm trình tự NT-RL-14 (vòng rút gọn của cải tiến)

| Bước | Trang | Nhận xét |
|---|---|---|
| Giới hạn cụ thể của thuật toán trước | L01-6-01 | Đạt: có số, có cơ chế, có căn cứ cho "mãi" |
| Khái niệm (vấn đề → trực giác → ví dụ → phát biểu) | L01-6-02 | Đạt: Trực quan có ví dụ ô 1 và ô 9, sau đó mới tới Định nghĩa |
| Ý tưởng kèm thay số | L01-6-03, L01-6-04 | Đạt. L01-6-04 không có số theo quyết định 11, vòng rút gọn không đòi |
| Listing, dòng đổi tô, hàm con có tên | L01-6-05 | Đạt |
| Chạy tay hiện dần ngay sau listing | L01-6-06 | Đạt: bốn fragment, ô bảng đổi |
| Đánh giá | L01-6-07; chi phí ở L01-6-08 | Đạt về vị trí. Còn thiếu lý do của bước chuyển từ L01-6-06 |
| "Câu hỏi:" | L01-6-08 | Đạt. Hai đáp án nhiễu kiểm đúng hai lỗi hay gặp: lấy cả ε, hoặc chia cho ba |
| Trang "Bài tập: …" cuối mạch | L01-6-09 | Đạt |
| Bài tập tổng hợp có lời giải | L01-6-10, L01-6-11 | Đạt TB32 |

Không còn chỗ lệch thứ tự. Chỗ chuyển còn thiếu lý do là **L01-6-06 → L01-6-07**. Trang chạy tay kết ở "ô 9 ngang ô 4", mà khi phá hòa ô 4 vẫn thắng. Trang hội tụ khẳng định "Ô 9 được 1" nhưng không nói vì sao.

---

## Đề xuất theo trang (xếp theo mức cần sửa)

### 1. L01-6-07: thay dòng kết bằng một lý do trên ví dụ
- Dòng 1 bỏ "đủ bốn giả thiết", vì bảng đã có cột "Giả thiết": "**Bảo đảm:** $V$ tới xác suất thắng tối ưu." (−4 âm tiết)
- Dòng kết đổi thành "Mục tiêu của ô 9 luôn là 1: ô 9 thành tham lam." (+5 âm tiết).
  - Dòng này đúng với thuật toán. Từ thế cờ sau X 9, nước tham lam kế tiếp của X luôn là nước thắng, có giá trị khởi tạo 1, vì X có hai đường thắng 1–5–9 và 3–6–9 mà O chỉ chặn được một. Còn khi nước kế tiếp là thăm dò thì không có cập nhật.
  - Sinh viên đã thấy chính điều này ở hàng 3–4 của L01-6-06: X 6 thắng, mục tiêu 1.
- Ước khoảng 50/50 (trần của trang "Hội tụ: …"); cần đo lại bằng `dem_mat_do.py`.
- Bảng giữ nguyên.
- Hiệu quả: L01-6-06 → L01-6-07 có lý do ("ngang" rồi mỗi lần thử đều kéo về 1, nên vượt). Kết quả hội tụ có trực giác trên ví dụ, không chỉ có cột "Nếu thiếu".

### 2. L01-6-06: gọi tên α, gỡ chỗ hai số 0,5
- Dòng đầu: "$\alpha=0{,}5$ (bước học), $\varepsilon=0{,}2$:" (+2 âm tiết).
- Bù lại trong bảng:
  - hàng 2: "O đánh ô 1" thành "O 1", cùng cách ghi với nhãn trên hình L01-6-04 (−2);
  - hàng 4: bỏ chữ "đổi", vì ô của bảng $V$ đã có "đổi" (−1).
  - Ước khoảng 39/40.
- Ô kết quả hàng 4: tô màu ba vai theo NT32 đã dùng ở L01-5-04. Giá trị cũ tô tím (`\tC`), α xanh lục (`\tD`), mục tiêu 1 xanh dương (`\tB`). Màu chỉ giúp nhận vai, chữ "bước học" ở dòng đầu vẫn là nhãn.
- Không tốn âm tiết (số trong ô bảng không tính):
  - ô kết quả hàng 1: "nhánh ε: ô 9 (0,05), 0,5 < 0,75: thăm dò", để nối với lát 0,05 trên thanh ở L01-6-03;
  - hàng 3: "tham lam: X 6 thắng (1)", để sinh viên biết số 1 truyền vào hàng 4 từ đâu.

### 3. L01-6-03: cho thanh xác suất mang hai khái niệm của L01-6-02
Trên `thanh-xac-suat-epsilon.svg`, thêm hai ngoặc dưới thanh. Mỗi nhãn ≤ 5 âm tiết nên không tính:
- ngoặc "ô 4, khai thác: 0,85" ôm đoạn 0,8 và lát ô 4 của nhánh ε. Ngoặc này thay ngoặc "ô 4: 0,85" đang có;
- ngoặc "thăm dò: 0,15" ôm ba lát ô 1, 6, 9; lát ô 9 tô đậm để L01-6-06 dẫn về.

Hình khi đó tự nói được ba điều:
- nhánh ε trúng ô 4 vẫn là khai thác, tức "▷ kể cả ô của $\tilde s^*$" và cờ $V(\tilde s)<V(\tilde s^*)$ ở listing;
- xác suất thăm dò thật sự là 0,15, không phải 0,2;
- L01-6-02 không còn là cặp khái niệm chỉ có chữ.

### 4. L01-6-04: dòng 2 gọi đúng đại lượng
- "Mục tiêu $V(\tilde s')$ ước lượng xác suất thắng khi X chơi tốt nhất." (+2 âm tiết, khoảng 30/30).
- "ước lượng ván" chưa nói rõ được ước lượng là con số gì.

### 5. L01-6-02: bỏ dáng vòng quanh của định nghĩa
- "Thăm dò (exploration): đi nước thăm dò, tức nước có $V$ dưới mức lớn nhất." (+1 âm tiết, 40/40).
- Chữ "tức" cho thấy vế sau là định nghĩa của tên vừa đặt.

### 6. L01-6-01: sửa chữ "luôn", làm rõ nhãn dữ liệu
- Dòng 1: "Nước tham lam là ô 4; $V$ một ô chỉ đổi khi X đi ô đó." (+1, khoảng 29/30). Chữ "luôn" đã có ở tiêu đề và gắn đúng với quy tắc.
- Trên `cot-ghep-bon-nuoc.svg`, nhãn dưới cột đổi thành "1 ván thua" (ô 1), "1 ván thắng" (ô 4), "chưa ván nào" (ô 6, 9), mỗi nhãn ≤ 5 âm tiết. Nhờ vậy "(ô 1)" ở dòng Trực quan của L01-6-02 đọc được ngay từ hình.
- Ghi số cho bốn vạch "thắng khi chơi tốt nhất" (2/3, 1/3, 2/3, 1), để "1" ở đề xuất 1 có chỗ dựa trên hình.

### 7. L01-6-05: tô hàm mới
- Dòng đầu: "Thuật toán 01.23 giống Thuật toán 01.20, trừ các dòng tô và hàm mới." (+3, khoảng 24/40).
- Hoặc tô cả tiêu đề hàm ở cột 2. Hiện chỉ hai dòng bọc `line-changed`, nên "trừ các dòng tô" chưa phủ cột 2.

### 8. Việc giữ sổ (không ảnh hưởng điểm)
- **L01-6-07, dòng "Số đếm":** còn ghi "giữ ≤ 40 theo quyết định 13" trong khi n = 49. Mục "Lý do" còn câu cũ "Trực quan gắn với từng giả thiết" của phương án đã bỏ. Cần dọn, và cần ghi ngoại lệ trần 50 vào mục 11 hoặc vào `deck_lint.py`, nếu không lint sẽ báo lỗi.
- **L01-6-06, mục "Lý do":** ghi "dòng cập nhật chưa chạy ở $p$ nói trong ghi chú diễn giả". Điều này trái luật cố định (ghi chú diễn giả không mang ý mà mặt trang thiếu). Nên bỏ khỏi ghi chú: dòng "nếu có $\tilde s_{\text{trước}}$" của listing đã đủ để sinh viên tự thấy.
- **L01-6-01:** lặp nhãn "Bản sửa 3: Bản sửa 3:".
- **Bốn hình còn việc dở** (H7 nhãn, H8 nhãn đoạn 0,2, H9 nhánh "→ O 6 → hòa" và mũi tên "vẫn học", H10 nét đứt): mọi điểm ở trên giả định chúng đã xong. Riêng H9 là chỗ dựa duy nhất của chú thích "▷ cả sau nước thăm dò".
- **L01-6-10(b) và hình L01-6-04:** cả hai dùng cùng ván, nên phần định tính của (b) (cặp nào bỏ qua) đã lộ. Phần số vẫn còn nguyên, nên giữ được.

---

## Điểm trừ (mã trang, tiêu chí)

- **Ý đồ của mạch**
  - L01-6-06 → L01-6-07: giới hạn "được gỡ" chỉ có điểm đến, sinh viên không kể được vì sao ô 9 vượt ô 4.
  - L01-6-01: "X luôn chọn ô 4" dễ bị cãi.
- **Hiểu trực quan thuật toán**
  - L01-6-07: lý do bốn giả thiết là đủ không có trên ví dụ.
  - L01-6-06: vai trò của α không đọc được trong mạch.
- **Mạch dẫn dắt**
  - L01-6-06 → L01-6-07: chuyển thiếu lý do. Không còn chỗ lệch NT-RL-14.
- **Trực quan hóa**
  - L01-6-03: thanh xác suất chưa mang nhãn khai thác và thăm dò.
  - L01-6-02: cặp khái niệm chỉ có chữ, gỡ được qua đề xuất 3.
- **Liên kết ví dụ–toán**
  - L01-6-06: α chưa được gọi tên, hai số 0,5 không tách được vai.
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: kết quả hội tụ có phần "cần" của từng giả thiết, nhưng thiếu trực giác "đủ" trên ví dụ.
- **Từ lý thuyết đến thuật toán**
  - Không còn điểm trừ, với điều kiện H9 vẽ xong mũi tên "vẫn học".

---

## Câu hỏi cho tác giả

1. **Hình cho trang "Hội tụ: …".** Luật cố định cho trang "Hội tụ: …" trần 50, trang có hình trần 30, nhưng chưa nói trang thuộc cả hai loại thì dùng trần nào. Một hình cột "trước/sau hội tụ" (mũi tên ô 4 xuống vạch 1/3, ô 9 lên vạch 1, ngôi sao "X chọn" chuyển sang ô 9) sẽ vẽ được quá trình hội tụ. Nếu trần 30 áp dụng thì hình này phải bỏ bảng giả thiết, trái nhu cầu nêu đủ điều kiện. Điểm "quá trình hội tụ chỉ viết bằng chữ" vì thế không tính vào điểm Trực quan hóa ở trên. Tác giả muốn luật nói rõ trường hợp này không?
2. **`deck_lint.py` và trần 50.** L01-6-07 ở 49 âm tiết, đúng luật cố định, nhưng lint hiện chỉ biết trần 40. Tác giả cập nhật lint hay ghi ngoại lệ ở mục 11?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề, lý do "mãi" và điểm đến đều có trên trang; còn một chỗ không rút ra được (vì sao ô 9 vượt ô 4, L01-6-06 → L01-6-07). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước và lý do bỏ qua khớp listing và lượt chạy tay; còn phải đoán vai trò α ở L01-6-06 và lý do đủ của hội tụ ở L01-6-07. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đúng trình tự NT-RL-14, không trang thừa; còn chỗ chuyển L01-6-06 → L01-6-07 chỉ có kết luận, thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bốn hình mang ý chính, H9 đã vẽ đủ hai vế quy tắc; thanh xác suất L01-6-03 chưa mang khai thác và thăm dò, nên cặp khái niệm ở L01-6-02 còn chỉ có chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức ε-tham lam và cờ thăm dò có nghĩa và thay số đủ; ở (5.1) trên L01-6-06, α chưa được gọi tên và hai số 0,5 không tách được vai. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: quy tắc bỏ qua có trực giác và phản ví dụ bằng số (L01-6-11(c)); hội tụ có vai trò từng giả thiết nhưng chưa có lý do "đủ" trên ví dụ. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng đổi và mỗi chú thích của listing đều gắn với một trang (L01-6-02, số hạng (2) ở L01-6-03, hai vế của hình L01-6-04), với điều kiện H9 vẽ xong. |
