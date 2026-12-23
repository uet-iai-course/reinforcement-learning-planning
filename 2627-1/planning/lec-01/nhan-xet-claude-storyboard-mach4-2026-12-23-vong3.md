# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 15 trang (L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-00, L01-3-08, L01-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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
# Nhận xét storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01, bản sửa 3 (L01-4-00 … L01-4-12)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Lợi tức chỉ biết khi ván xong, mà X phải chọn nước trước đó, nên X cần một con số cho thế cờ (L01-4-00). Mạch đi qua các bước sau:
- quy tắc chọn nước, tức chính sách (L01-4-01, -02);
- giá trị của thế cờ dưới quy tắc đó; trên cùng thế cờ $q$, hai quy tắc cho 1 và ½ (L01-4-03);
- giá trị ghi theo thế cờ để tra lại (L01-4-04);
- cách tính giá trị một nước bằng nhìn trước một nước rồi tra giá trị đã có, không đi hết cây (L01-4-05 … -08);
- dùng cách tính đó để chọn nước tham lam (L01-4-09).

Cuối mạch, phép tính này cần biết O chơi thế nào. Giả thiết sai về O cho nước sai, còn không biết O thì không tính được, nên phải "học giá trị từ ván" (hình L01-4-11, L01-4-12). Phần ý đồ kể lại trọn được từ mặt trang.

### 2. Các phương pháp xuất hiện

**Phân tích một bước (L01-4-05 … -08)**
- *Ý tưởng:* giá trị của một nước bằng phần thưởng ngay sau nó cộng trung bình giá trị các thế cờ O để lại. Các giá trị đó lấy từ thế cờ đã biết, không đi tiếp xuống cây.
- *Các bước bằng lời:*
  - X thử từng ô 1, 4, 6, 9. Không ô nào thắng ngay, nên phần thưởng là 0.
  - Với mỗi ô, O có ba cách đáp, cạnh nào cũng ghi ⅓.
  - Sau mỗi cách đáp, X đọc giá trị của thế cờ: X thắng ngay ở nước sau thì 1; O đã thắng thì 0; X không thắng được thì 0. Riêng lá X 4 → O 1 là bàn $q$, giá trị 1 "đã tính", và tam giác xám cho thấy phần cây không phải đi tiếp.
  - Lấy trung bình ba số rồi cộng phần thưởng, được ⅔, ⅓, ⅔, 1. Từng số hiện cùng lúc trên hình và trong bảng.
  - Lấy trung bình bốn số theo xác suất chọn ¼ của $\pi_w$, được giá trị của $p$ là ⅔ (L01-4-07).
- *Vì sao giải được vấn đề:* có một con số cho mỗi nước trước khi đi. Cách tính không vòng quanh, vì thế cờ sau có ít ô trống hơn và tính ngược được từ thế cờ kết thúc (L01-4-07).
- *Khác cây trò chơi của mạch 1:* cây bị cắt sau nước đáp của O. Tam giác "không đi tiếp" cho thấy phần cây bỏ qua. Chỗ hở của bản trước đã đóng.
- Vấp nhỏ: cột "Giá trị" của bảng L01-4-05 là giá trị của nước hay của thế cờ? Phải sang tiêu đề L01-4-06 ("đánh $a$ rồi theo $\pi$") mới rõ.

**Nước tham lam (L01-4-09)**
- *Ý tưởng:* chọn nước có đại lượng của (4.1) lớn nhất; khi bằng nhau thì chọn ô số nhỏ nhất. Ở $p$, nước tham lam là ô 9.
- *Các bước:* tính đại lượng cho từng nước (bốn số ở L01-4-05), rồi lấy nước lớn nhất.
- *Vì sao cần, khác $\pi_w$ ở đâu:* dòng hiển thị "$a^*=9:\ 1>v_{\pi_w}(p)=\tfrac23$" so 1 với ⅔, nhưng phép so này nói lên điều gì thì **không rút ra được từ trang chiếu** (L01-4-09).
  - Sinh viên dễ đọc ⅔ thành giá trị của nước 1 hay nước 6, vì hai nước này cũng bằng ⅔. Khi đó dòng này trông như lý do chọn argmax, mà thật ra không phải.
  - Điểm khác $\pi_w$ (chọn đều nên lấy trung bình, còn nước tham lam lấy số lớn nhất) chỉ suy được khi tự nối với L01-4-07; trang không nói.
- "Hàm $v$ có thể là ước lượng": ước lượng từ đâu thì đoán được qua ô "học giá trị từ ván" ở L01-4-11. Với một dòng nối sang mạch 5, chừng đó đủ.

**Giả thiết sai, có mô hình và phi mô hình (L01-4-10, -11)**
- Theo $\hat\sigma$, O đánh ô trống nhỏ nhất nên không bao giờ đi ô 9. Hình cho thấy mọi lá 0 nằm ngoài các đường $\hat\sigma$ chọn, nên cả bốn giá trị thành 1. Phá hòa chọn ô 1, trong khi giá trị thật chỉ là ⅔. Kể lại được trọn.
- "Mô hình dự báo phần thưởng, trạng thái kế tiếp": dự báo từ cái gì (từ thế cờ và nước đi) thì **không rút ra được từ trang chiếu** (L01-4-11). Sinh viên chỉ đoán được qua điều kiện $S_t=s,A_t=a$ của (4.1).
- "Luật cộng O chọn đều: mô hình đúng": vì sao đúng thì chỉ đoán qua chữ "thật ra" ở L01-4-10. Không trang nào của mạch nói O thật chọn đều, nên câu này dễ lẫn với lời giải L01-4-12 ("coi O chọn đều là đoán").

### 3. Các công thức chính

- **$\pi(a\mid h)$ (L01-4-02).** Đây là xác suất chọn nước $a$ khi biết lịch sử $h$, các xác suất cộng lại bằng 1. Dòng thay số "mọi lịch sử $h$ tới $q$" khớp với bảng L01-4-01. Đọc trọn.
- **$v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03).** (1) là lợi tức, (2) là điều đã xảy ra, chỉ số $\pi$ là cách đi tiếp (Trực quan). Trong ½·1 + ½·0, số ½ là xác suất chọn, 1 là thắng ở ô 6, 0 là hòa ở ô 9 (hình L01-4-01). Đọc trọn.
- **Mệnh đề 01.14 (L01-4-04).** Giả thiết đủ: X thấy cả bàn, $\sigma$ và $\pi$ chỉ dựa vào thế cờ. Từ đó "tương lai chỉ dựa vào thế cờ", nên mọi lịch sử tới cùng thế cờ có cùng giá trị. Hai số $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=1$ đóng câu hỏi mà L01-4-03 để lại. Đọc trọn.
- **(4.1) (L01-4-06).** Vế trái là lợi tức trung bình khi đánh $a$ rồi theo $\pi$ (tiêu đề). (1) là thưởng kế tiếp, (2) là giá trị của thế cờ sau, bằng 0 khi ván hết. Kỳ vọng lấy theo nước đáp của O. Trong $0+\tfrac13(1+1+1)$, mọi số đều có nghĩa. Đọc trọn.
- **(4.2) (L01-4-07).** (1) là xác suất chọn, ở $p$ bằng ¼; (2) là vế phải của (4.1). Cách viết $\pi(a\mid s)$ dựa được vào giả thiết "π chỉ dựa vào thế cờ" của L01-4-04. Đọc trọn.
- **Chuỗi chứng minh (L01-4-08).** Tách lợi tức theo hệ thức đệ quy, lấy kỳ vọng theo nước đáp của O, rồi biết $s'$ thì thay bằng $v_\pi(s')$. Câu "vậy được (4.1)" không có trên trang, sinh viên phải tự ghép. Đây là tinh chỉnh.
- **$a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09).** Biểu thức tô cùng màu với (4.1) nên nhận ra ngay là cùng một đại lượng. Riêng số hạng $v_{\pi_w}(p)$ trong dòng thay số **không rút ra được từ trang chiếu**: trang không nói vì sao đem 1 so với giá trị của $p$.

## Đối chiếu với nhận xét trước

| Mục trước | Đã làm | Mức độ |
|---|---|---|
| 1. L01-4-05: bàn $q$ "đã tính: 1", tam giác "không đi tiếp", "⅓" trên cạnh O, trung bình hiện cùng hàng bảng, sửa dòng 1 | Làm đủ cả năm ý | **Rất tốt.** Chỗ "tra giá trị" giờ thấy được trên hình, là bước tiến lớn nhất của bản này |
| 2. L01-4-06: vế trái ở tiêu đề | Đã làm | Tốt: mọi thành phần của (4.1) có nghĩa mà không tốn âm tiết |
| 3. L01-4-09: vai trò của (4.2), Nhận xét "tham lam hơn $\pi_w$", tô màu | Đã thêm dòng $1>v_{\pi_w}(p)=\tfrac23$ và tô màu; không thêm Nhận xét (ghi chú không phát biểu kết quả này) | Từ chối Nhận xét là đúng. Nhưng giữ phép so mà bỏ lời giải thích làm dòng hiển thị **mất nghĩa và dễ đọc sai**. Đây là chỗ hở chính còn lại (góp ý 1) |
| 4. L01-4-10: tiêu đề, hình $\hat\sigma$, bỏ cột "O đáp" | Làm đủ, thêm "nên không đi ô 9" | Rất tốt: lý do đã lên mặt trang bằng hình, không còn nằm ở ghi chú diễn giả |
| 5. L01-4-04: giả thiết đủ, dòng $v(q)$, "để tra lại" | Làm đủ (không có nhãn "Ví dụ." trước dòng hiển thị) | Tốt |
| 6. L01-4-02: "mọi lịch sử $h$ tới $q$" | Đã làm | Tốt: ký hiệu thống nhất với L01-4-03 |
| 7. L01-4-11: nhãn "(4.1)", "học giá trị từ ván" | Đã làm | Tốt. Còn thiếu đầu vào của mô hình (góp ý 3) |
| 8. L01-4-08: dựng bằng `<p>`, hai câu nối ví dụ, trần 50 | Làm đủ, n = 49 | Tốt. Câu hỏi trước cho tác giả đã được trả lời |
| 9. L01-4-07: "xác suất chọn $a$ ở $s$" | Từ chối vì vượt 4 ký hiệu nội dòng | Hợp lý; giả thiết mới ở L01-4-04 đã đủ chỗ dựa |

## Nhận xét chung

Bản sửa 3 đóng được ba chỗ hở về ý mà vòng trước nêu:
- chỗ tra giá trị và phần cây bị bỏ qua giờ thấy được ở L01-4-05;
- lý do mô hình sai cho nước sai đã lên mặt trang bằng hình ở L01-4-10;
- giả thiết của Mệnh đề 01.14 đã đủ để suy ra ý tưởng chứng minh.

Còn một chỗ hở thật: **L01-4-09**. Dòng $1>v_{\pi_w}(p)=\tfrac23$ được thêm để (4.2) có vai trò, nhưng câu nói vai trò ấy bị bỏ, nên sinh viên thấy một bất đẳng thức không có nghĩa. Số ⅔ lại trùng giá trị của nước 1 và nước 6. Ngoài ra còn hai chỗ phải đoán nhỏ ở L01-4-10/-11: O thật chọn đều, và đầu vào của mô hình. Cả ba sửa được trên trang hiện có, không thêm trang.

## Góp ý theo trang (thứ tự ưu tiên)

1. **L01-4-09: vẽ "trung bình hay lớn nhất" thay cho bất đẳng thức treo** (Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán, Trực quan hóa)
   - Thêm hình `cay-tham-lam-p.svg` (mô tả ở mục Hình đề xuất). Hình đặt cạnh nhau trung bình ⅔ của $\pi_w$, tức (4.2), và số lớn nhất 1 của nước tham lam.
   - Đổi dòng hiển thị thứ hai thành $a^*=9:\quad \max\big(\tfrac23,\tfrac13,\tfrac23,1\big)=1$. Như vậy lý do chọn argmax nằm ngay trong công thức, và ⅔ không còn bị đọc lẫn với giá trị của $p$. Bỏ màu `\tB` ở số 1 vì số này là cả đại lượng của (4.1), không riêng số hạng $v(S_{t+1})$.
   - Dòng định nghĩa rút thành "**Định nghĩa.** Nước tham lam (greedy move):"; ký hiệu $v$ đã có trong công thức hiển thị.
   - Đếm: 7 + 9 ("Quy tắc phá hòa…") + 4 ("Ở $p$, theo $v_{\pi_w}$:") + 7 ("Hàm $v$ có thể là ước lượng.") = **27/30** (trang có hình); ký hiệu nội dòng 3/4.
   - Hình chỉ nói "π_w lấy trung bình, nước tham lam lấy lớn nhất", đúng theo định nghĩa. Hình không khẳng định "tham lam rồi theo $\pi_w$ hơn $\pi_w$", nên vẫn tôn trọng quyết định không vượt ghi chú.

2. **L01-4-10: nói rõ O thật chọn đều** (Mạch dẫn dắt, Hiểu trực quan thuật toán)
   - Dòng 1 bỏ "Giả thiết sai" vì tiêu đề đã có: "$\hat\sigma$: O đánh ô trống nhỏ nhất, nên không đi ô 9." Tiết kiệm 3 âm tiết.
   - Tiêu đề cột thứ ba đổi thành "O thật chọn đều" (thêm 1 âm tiết). Đếm khoảng **28/30**.
   - Nhờ vậy, chỗ chuyển L01-4-09 → L01-4-10 có lý do ngay trên trang: bốn số trước là của O thật, còn đây là phép tính với giả thiết khác. Dòng "mô hình đúng" ở L01-4-11 và lời giải L01-4-12 cũng có chỗ dựa.
   - Sửa hàng phân cách của bảng: `|---|---|---|---|` có 4 cột trong khi bảng có 3 cột. Script đếm và trình dựng có thể đọc sai bảng này.

3. **L01-4-11: vẽ đầu vào và đầu ra của mô hình** (Trực quan hóa, Hiểu trực quan thuật toán)
   - Trên `mo-hinh-hai-cach.svg`, thêm mũi tên vào khối "mô hình" nhãn "thế cờ, nước đi" (4 âm tiết) và mũi tên ra nhãn "thưởng, thế cờ sau" (4 âm tiết).
   - Nhãn ≤ 5 âm tiết nên không tính; mặt trang giữ 28/30. Định nghĩa "dự báo phần thưởng, trạng thái kế tiếp" có đủ điều kiện mà không thêm chữ.

4. **L01-4-05: gắn lá với số hạng (2) và gỡ chữ "Giá trị" mơ hồ** (Liên kết ví dụ–toán)
   - Trên `cay-gia-tri-p.svg`, tô số ở lá (1 hay 0) bằng màu `term-b`, cùng màu với $\tB{(1+1+0)}$ trong cột "Tính" và số hạng (2) của (4.1). Sinh viên thấy ngay "số ở lá là giá trị của thế cờ sau".
   - Tiêu đề cột "Giá trị" đổi thành "X thắng", cùng chữ với bảng L01-4-01. Cả hai đều 2 âm tiết nên số đếm giữ 28. Cách gọi này tránh lẫn giá trị của nước với $v$ của thế cờ, và nối thẳng với câu "thật ra chỉ thắng ⅔" ở L01-4-10.

5. **L01-4-08: nói chỗ kết luận (4.1)** (Cân bằng trực giác–chứng minh)
   - Dòng 2 rút thành "Kỳ vọng toàn phần theo nước đáp của O, tức theo $s'$." (bớt 3 âm tiết).
   - Dòng 3 thêm "…, Mệnh đề 01.14, nên được (4.1)." (thêm 3 âm tiết). Số đếm giữ 49/50.

6. **Tinh chỉnh**
   - L01-4-06 và L01-4-07 đều mở bằng "**Mệnh đề.**" không số hiệu, trong khi L01-4-04 có số 01.14. Sinh viên không biết hai trang là hai phần của một mệnh đề. Đặt số "01.16" ở tiêu đề L01-4-06 (tiêu đề không tính âm tiết) và đổi tiêu đề L01-4-07 thành "Mệnh đề 01.16 (tiếp): giá trị của thế cờ".
   - L01-4-04: dòng hiển thị $v_{\pi_u}(q)=\tfrac12,\ v_{\pi_w}(q)=1$ đứng sau "Kết luận" mà không có câu dẫn. Thêm "Ở $q$:" (thêm 1 âm tiết và 1 ký hiệu nội dòng; ký hiệu sẽ thành 5/4, vượt trần). Vì vậy nên viết bằng chữ "Ví dụ ở thế cờ q" trong công thức? Không được, vì NT26 cấm `\text{}` tiếng Việt. Cách gọn nhất là để nguyên, hoặc thay "$s$" ở dòng Kết luận bằng chữ "thế cờ" nếu muốn có chỗ cho "$q$".
   - Ghi chép storyboard: dòng "Số đếm" của L01-4-08 vẫn ghi "giữ ≤ 40 theo quyết định 13" trong khi n = 49 và mục Lý do nói đã áp trần 50. L01-4-10 lặp hai lần "Bản sửa 3". Nên làm sạch để người dựng không đọc nhầm.

## Hình đề xuất (mô tả bằng lời)

- **`cay-tham-lam-p.svg` (L01-4-09, mới, dùng lại khung tầng trên của `cay-gia-tri-p.svg`)**
  - Gốc là bàn $p$ thu nhỏ, có bốn cạnh tới bốn nút "X 1", "X 4", "X 6", "X 9", ghi lần lượt ⅔, ⅓, ⅔, 1 (lấy từ L01-4-05).
  - Bốn cạnh nét mảnh, mỗi cạnh nhãn "chọn đều: ¼". Cạnh tới X 9 nét đậm, màu nhấn, nhãn "lớn nhất: tham lam" (4 âm tiết).
  - Cạnh gốc ghi "trung bình (4.2): ⅔" (4 âm tiết).
  - Hai fragment: trước hiện nhãn trung bình ở gốc, sau hiện cạnh tham lam.
  - Nhãn bằng chữ và số, không ký hiệu (NT25).
- **`mo-hinh-hai-cach.svg` (L01-4-11):** giữ bố cục. Thêm mũi tên vào khối "mô hình" nhãn "thế cờ, nước đi" và mũi tên ra nhãn "thưởng, thế cờ sau".
- **`cay-gia-tri-p.svg` (L01-4-05):** giữ bản sửa 3, chỉ tô số ở lá bằng `term-b`.

## Kiểm trình tự NT-RL-14 (điểm trừ của "Mạch dẫn dắt")

Mạch 4 là mạch khái niệm. Bốn chuỗi vấn đề → ví dụ → phát biểu → vận dụng → kiểm tra đều đúng thứ tự:
- **Chính sách:** khung bài toán của mạch 1 → L01-4-01 → L01-4-02, kèm dòng thay số.
- **Giá trị:** dòng dẫn → L01-4-01 (cột "X thắng") → L01-4-03 → tính chất L01-4-04 → vận dụng trên $q$ (dòng hiển thị L01-4-04).
- **Phân tích một bước:** vấn đề ở tiêu đề L01-4-05 → ví dụ L01-4-05 → phát biểu L01-4-06, -07 → ý tưởng chứng minh L01-4-08 → vận dụng L01-4-09.
- **Mô hình:** vấn đề ở tiêu đề L01-4-10 → ví dụ L01-4-10 → định nghĩa L01-4-11 kèm "Ví dụ." → kiểm tra L01-4-12.

Chỗ lệch còn lại:
- **L01-4-09 → L01-4-10.** Trang trước kết bằng "Hàm $v$ có thể là ước lượng", trang sau đột ngột chuyển sang giả thiết sai về O. Lý do (bốn số trước là của O thật) không có trên trang (góp ý 2).
- **L01-4-09.** Bước vận dụng của (4.2) chỉ là một bất đẳng thức không có lời. Như vậy vận dụng có mặt nhưng chưa đẩy câu hỏi của mạch thêm bước nào (góp ý 1).

Luật "Câu hỏi:" và "Bài tập: …" chỉ áp cho mạch thuật toán. Mạch 4 vẫn có "Câu hỏi:" ở L01-4-12 với lời giải gỡ được hiểu nhầm thật, nên không trừ. Lối ra L01-4-12 → L01-5-00 dựa vào nhánh "phi mô hình → học giá trị từ ván" của hình L01-4-11, như vậy là đủ.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Một câu hỏi không tính điểm: nếu tác giả muốn giữ phép so $1>v_{\pi_w}(p)$ như một kết quả ("đánh nước tham lam rồi theo $\pi_w$ không kém $\pi_w$", tức mầm của cải thiện chính sách), có định bổ sung một nhận xét vào ghi chú §4.3 trước để mặt trang được phát biểu nó không? Nếu không bổ sung, nên dùng cách "trung bình hay lớn nhất" ở góp ý 1.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý 1 kể lại trọn được từ dòng dẫn, L01-4-04 ("để tra lại") và hình L01-4-11, nhưng mục Kể lại còn chỗ không rút ra được ở L01-4-09, nên theo luật chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: phân tích một bước kể được bằng lời từng bước, có lý do và khớp hình hiện dần ở L01-4-05, còn vì sao nước tham lam khác $\pi_w$ ở L01-4-09 chỉ có một bất đẳng thức không lời. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: bốn chuỗi khái niệm đúng thứ tự NT-RL-14, còn chỗ chuyển L01-4-09 → L01-4-10 thiếu lý do trên trang. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L01-4-01, -05, -10, -11 mang ý chính và L01-4-05 đã cho thấy chỗ tra, còn phép so trung bình với lớn nhất ở L01-4-09 chưa vẽ và đầu vào của mô hình ở L01-4-11 chưa có trên hình. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số hạng của $v_\pi$, (4.1), (4.2) có nghĩa và có dòng thay số, còn số hạng $v_{\pi_w}(p)$ trong dòng thay số của $a^*$ ở L01-4-09 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: Mệnh đề 01.14, (4.1), (4.2) đều có trực giác trên $q$ hay $p$ và ý tưởng chứng minh suy được từ giả thiết đã đủ; câu "nên được (4.1)" ở L01-4-08 chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: nước tham lam sinh trực tiếp từ (4.1), có màu khớp và cầu "ước lượng" sang mạch 5, còn (4.2) gắn vào nước tham lam chỉ qua một phép so không được giải thích. |
