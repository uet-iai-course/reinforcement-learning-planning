# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 13 trang (L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-00, L01-2-08, L01-1-09, L01-4-09, L01-4-00).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Phần thưởng và lợi tức", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 3 "Phần thưởng và lợi tức" (Bài 01)

Mạch này là mạch khái niệm (`khai-niem`), không phải mạch thuật toán. Vì vậy các yêu cầu dành cho mạch thuật toán không áp vào đây: listing, chạy tay, điểm cài đặt, đánh giá, "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Trình tự được kiểm theo chu trình khái niệm: vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của L01-3-00 … L01-3-08.)*

### 1. Ý đồ của phần này

Ở thế cờ $p$ có hai ván: X 1 thì thua, X 4 thì thắng. Nhưng phần thưởng của nước đầu ở cả hai ván đều bằng 0, nên phần thưởng một bước không cho biết nước 1 hay nước 4 tốt hơn (L01-3-01). Phần này cộng mọi phần thưởng đến sau một nước thành lợi tức, rồi chỉ ra rằng lợi tức tách được thành "thưởng kế tiếp + lợi tức về sau" và tính ngược được từ cuối ván. Sau đó nó lấy kỳ vọng của lợi tức làm mục tiêu và viết lại từng bước của ván cờ.

Những chỗ em không kể lại được:
- **Kết luận "lợi tức phân biệt được hai ván".** Không trang nào viết câu này sau khi đã tính xong. Bảng ở L01-3-05 cho $G_0=1$ và $G_0=0$ nằm ở hai hàng xa nhau, không có dòng so sánh. Câu đó chỉ có ở dòng dẫn L01-3-00, tức là trước khi được chứng tỏ: **không rút ra được từ trang chiếu (L01-3-05)**.
- **Lý do mạch này có thêm "thế cờ sau nước đi" và "luật một bước".** Dòng khóa ở L01-3-00 không nhắc hai khái niệm này. L01-3-07 cũng không nói vì sao cần thêm một loại thế cờ: **không rút ra được từ trang chiếu (L01-3-00, L01-3-07)**.
- **Lý do cần hệ thức đệ quy.** Mặt trang không nói tính ngược có lợi gì so với cộng thẳng: **không rút ra được từ trang chiếu (L01-3-03)**.

### 2. Phương pháp xuất hiện trong mạch

Mạch không có thuật toán. Có hai thủ tục mà sinh viên phải tự làm lại được.

**(a) Tính lợi tức ngược từ cuối lượt (L01-3-03, L01-3-05)**
- *Ý tưởng một câu:* biết lợi tức của bước sau thì lợi tức bước này chỉ cần cộng thêm một phần thưởng.
- *Cách làm bằng lời:* bắt đầu ở cuối ván với lợi tức 0. Lùi một bước, cộng phần thưởng của chuyển đó vào số vừa có. Lặp lại tới đầu ván. Ván thắng cho 0, rồi 1, rồi 1. Ván thua cho 0, rồi 0.
- *Vì sao giải được vấn đề:* con số ở đầu ván gom cả phần thưởng 1 đến muộn, nên ván thắng ra 1, ván thua ra 0. Em phải tự dò hai hàng của bảng để thấy điều này: **không rút ra được từ trang chiếu (L01-3-05)**, vì không có dòng kết luận.
- *Khác cách cộng thẳng ở đâu:* **không rút ra được từ trang chiếu (L01-3-03, L01-3-05)**. Ở Tic-tac-toe mọi $G_t$ trước chuyển cuối đều bằng nhau, nên em không thấy tính ngược hơn gì. Dòng robot "$G_0=0{,}7$" lẽ ra cho thấy chỗ hơn, nhưng chỉ có kết quả, không có đường tính: em không biết robot đi mấy bước, nên không ra được 0,7.

**(b) Luật một bước của ván (L01-3-07, L01-3-08)**
- *Ý tưởng một câu:* sau mỗi nước của X, hoặc ván hết ngay, hoặc O đi rồi mới đến phiên X.
- *Cách làm bằng lời, theo bảng L01-3-08:* X thắng thì được 1 và hết ván. Bàn đầy thì hòa. O đi theo $\sigma$ mà thắng hoặc làm đầy bàn thì hết ván. "Còn lại" thì đến phiên X.
- *Chỗ em hiểu sai được:* bảng xếp bốn hàng ngang nhau. Em đọc hàng "còn lại" thành "X đi xong, chưa ai thắng, đến phiên X lại", tức là O không đi. Bảng không cho thấy các hàng được xét theo thứ tự, cũng không cho thấy hàng thứ tư cũng xảy ra sau nước của O: **không rút ra được từ trang chiếu (L01-3-08)**. Bản thân storyboard cũng ghi ý chính "chỉ trường hợp thứ ba cần $\sigma$", và câu này sai.
- *Vì sao cần, khác mô tả ván ở mạch 2 ra sao:* **không rút ra được từ trang chiếu (L01-3-07)**.

### 3. Công thức chính

- **$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (L01-3-02).** $R_{t+1}$ là thưởng của chuyển ngay sau nước ở bước $t$. Phần (2) là mọi thưởng đến sau đó, tới cuối lượt. Thay số ván thắng: $G_0=0+1=1$.
  - "Lượt" là gì, và $T$ đếm cái gì (số nước X đã đi): **không rút ra được từ trang chiếu (L01-3-02)**. Tiêu đề có chữ "Lượt (episode)" nhưng mặt trang không định nghĩa.
  - Vì sao $G_T=0$: **không rút ra được từ trang chiếu (L01-3-02)**. Em phải đoán là "tổng rỗng".
  - Ván thua không được thay số trên trang này, nên chưa thấy sự phân biệt ngay chỗ có định nghĩa.
- **$G_t=R_{t+1}+G_{t+1}$ (L01-3-03).** Số hạng (1) là thưởng kế tiếp. Số hạng (2) là lợi tức từ bước sau, gói phần còn lại của ván thành một số. Dòng thay số "$G_0=0+G_1$" dừng giữa chừng, không cho $G_1=1$ và cũng không ra kết quả. Mặt trang không nói hệ thức dùng để tính ngược.
- **"Kỳ vọng của $G_0$ là xác suất thắng" (L01-3-06).**
  - Kỳ vọng lấy theo cái gì ngẫu nhiên (nước của O): **không rút ra được từ trang chiếu (L01-3-06)**.
  - Bước giữa "$G_0$ chỉ nhận 1 khi thắng, 0 khi không": **không rút ra được từ trang chiếu (L01-3-06)**.
  - Không có dòng thay số từ ví dụ, chẳng hạn $\tfrac23$ của nước 1 ở mạch 1.
  - Câu "Mọi mục tiêu là làm lớn kỳ vọng…" đặt dưới nhãn "Nhận xét." đọc như một định lý. Em không biết đây là giả thiết của người mô hình hóa.
- **$\sigma(\cdot\mid\tilde s)$ (L01-3-07).** Dấu "$\cdot$" là gì (phân phối trên các ô trống): **không rút ra được từ trang chiếu (L01-3-07)**. Câu "O chọn đều, theo quy tắc … mà X không biết" làm em bối rối: đã biết O chọn đều thì sao X lại không biết?

---

## Đối chiếu trình tự (NT-RL-14, chu trình khái niệm)

| Bước | Cụm 1: lợi tức | Cụm 2: mục tiêu và bài toán |
|---|---|---|
| Vấn đề | L01-3-01 (có) | thiếu: L01-3-06 mở thẳng bằng "Nhận xét." |
| Trực giác | L01-3-01 dòng cuối, "Trực quan." ở 3-02, 3-03 | thiếu ở L01-3-06; L01-3-07 không nói vì sao cần $\tilde s$ |
| Ví dụ | L01-3-01, thay số ở 3-02 | L01-3-07 (hình), nhưng L01-3-08 không gắn ví dụ |
| Phát biểu | L01-3-02, L01-3-03 | L01-3-06, L01-3-07, L01-3-08 |
| Vận dụng | L01-3-05 | thiếu |
| Kiểm tra | **L01-3-04 đứng trước vận dụng** | thiếu |

Các chỗ lệch, mỗi chỗ là một điểm trừ của **Mạch dẫn dắt**:
1. **L01-3-04 → L01-3-05: kiểm tra đứng trước vận dụng.** Câu hỏi về $G_2$ được đặt trước bảng tính ngược. Vì L01-3-05 lấy luôn đáp án (B) làm dòng đầu, câu hỏi biến thành một bước của ví dụ, không còn kiểm được gì.
2. **L01-3-06: thiếu vấn đề mở.** Không có câu nối từ "lợi tức là một con số của một ván" sang "X cần một con số trước khi ván diễn ra, cho mọi ván có thể xảy ra".
3. **L01-3-06 → L01-3-07: chuyển đột ngột.** Từ giả thuyết phần thưởng nhảy sang thế cờ sau nước đi mà không có lý do. Dòng khóa ở L01-3-00 cũng không báo trước.
4. **L01-3-08: khép mạch mà không vận dụng và không đóng câu hỏi của mạch.** Câu "lợi tức phân biệt hai ván" không trở lại sau khi đã tính.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: chỗ gây hiểu sai hoặc sinh viên không kể lại được

**L01-3-08 (Hiểu trực quan, Trực quan hóa).** Thay bảng bằng **sơ đồ rẽ nhánh** của một bước:
- Gốc là "$S_t$, X đánh $A_t$". Ô quyết định "X thắng?": có → "$R_{t+1}=1$, hết ván". Không → ô "bàn đầy?": có → "$0$, hòa". Không → khung "$\tilde s$" → mũi tên "O theo $\sigma$" → ô "O thắng hoặc đầy?": có → "$0$, hết ván"; không → "$0$, $S_{t+1}$, đến phiên X".
- Gắn ví dụ chung lên ba nhánh bằng nhãn nhỏ: "X 6 ở $q$" ở nhánh đầu, "X 1, O 9" ở nhánh O thắng, "X 4, O 1" ở nhánh cuối.
- Hình cho thấy thứ tự xét và cho thấy cả hai nhánh cuối đều đi qua $\sigma$. Sửa luôn ý chính trong storyboard thành "hai trường hợp cuối xảy ra sau nước của O theo $\sigma$".
- Chuyển $\sigma$ từ L01-3-07 sang đây, để L01-3-07 chỉ còn một phần tử mới là $\tilde s$. Hiện L01-3-07 có hai phần tử mới, $\tilde s$ và $\sigma$, trái giới hạn ≤ 1.
- Lời trên trang, khoảng 28 âm tiết (cần đo lại bằng `dem_mat_do.py`):
  - "O chọn ô theo quy tắc cố định $\sigma(\cdot\mid\tilde s)$, một phân phối trên ô trống; X không biết $\sigma$."
  - "Mục tiêu của X: làm lớn kỳ vọng của $G_0$."
- Dòng thứ hai hoàn tất phát biểu bài toán. Hiện mặt trang không nêu mục tiêu. "Trong ví dụ, chọn đều" đặt thành nhãn của mũi tên $\sigma$ trên hình.

**L01-3-05 (Ý đồ, Liên kết ví dụ–toán).**
- Thêm dòng đóng câu hỏi của mạch: "Lợi tức đầu ván: 1 ở ván thắng, 0 ở ván thua; $R_1$ như nhau."
- Đổi dòng đầu thành "Tính ngược từ $G_T=0$, mỗi hàng một phép cộng." Câu này đưa ý chính của trang lên mặt trang.
- Viết lại dòng robot thành dòng có đường tính: "Robot ba lần đi rồi hút rác: $G_0=3\cdot(-0{,}1)+1=0{,}7$." Vẫn là một dòng kết quả, đúng TB25. Với các dòng trên, trang có khoảng 38 âm tiết và 4 ký hiệu nội dòng.
- Tô cột $R_{t+1}$ bằng `\tA` và phần "$+G_{t+1}$" bằng `\tB`, cùng màu với L01-3-03. Thêm mũi tên nhỏ từ ô $G$ của hàng trên xuống số hạng $G_{t+1}$ của hàng dưới.
- Cho fragment hiện theo thứ tự tính, từ $t=T$ xuống $t=0$. Trường "Dữ liệu" hiện ghi "từ dưới lên theo chiều tính", trong khi bảng đặt $t=2$ ở trên cùng. Hai chỗ này mâu thuẫn, người dựng sẽ làm sai.

**L01-3-04 ↔ L01-3-05 (Mạch dẫn dắt).**
- Đổi chỗ hai trang: ví dụ tính ngược trước, câu hỏi sau.
- Viết câu hỏi thành một trường hợp mới của cùng hiểu nhầm, để bảng không trả lời sẵn:
  - "**Câu hỏi:** Nước thắng nhận $R_{t+1}=1$. Lợi tức ngay sau đó, $G_{t+1}$, bằng (A) 1, (B) 0, hay (C) chưa xác định vì ván đã hết."
  - "**Lời giải:** (B): ván hết tại $T=t+1$; số 1 đã nằm trong $G_t$." (fragment)
- Lời giải này nói được điều bản hiện tại thiếu: số 1 thuộc về $G_t$, không thuộc $G_{t+1}$.

**L01-3-06 (Ý đồ, Liên kết ví dụ–toán, Trực quan hóa).**
- Đổi nhãn thành "**Giả thiết:** mọi mục tiêu mô tả được bằng việc làm lớn kỳ vọng của tổng phần thưởng." Nhãn "Giả thiết:" nằm trong danh sách được phép và báo cho sinh viên đây là lựa chọn mô hình hóa, không phải định lý.
- Dòng thứ hai: "Với mã hóa $(1,0,0)$, kỳ vọng của $G_0$ là xác suất thắng."
- Thêm hình nhỏ nối với mạch 1:
  - Gốc "X 1 từ $p$", ba nhánh "O 4", "O 6", "O 9".
  - Lá ghi "X thắng: $G_0=1$", "X thắng: $G_0=1$", "O thắng: $G_0=0$".
  - Dưới hình: "trung bình $\tfrac23$" và mũi tên tới "xác suất thắng (mạch 1)".
- Hình thay được bước "$G_0$ chỉ nhận 0 hoặc 1" và trả lời "kỳ vọng theo cái gì": theo nước của O. Lời còn khoảng 30 âm tiết, vừa trần trang có hình.
- Không đặt $\tilde s_1$ trên hình vì ký hiệu này chưa định nghĩa.

### Ưu tiên 2: chỗ phải đoán

**L01-3-01 (Trực quan hóa, Mạch dẫn dắt).**
- Vẽ **cả hai ván** thành hai hàng song song:
  - Hàng thắng: $p$ →(X 4, O 1; $R_1=0$)→ $q$ →(X 6; $R_2=1$)→ bàn X thắng, ghi "$T=2$".
  - Hàng thua: $p$ →(X 1, O 9; $R_1=0$)→ bàn O thắng ở đường 7–8–9, ghi "$T=1$".
- Hai mũi tên $R_1=0$ thẳng cột với nhau.
- Hai dòng chữ về từng ván chuyển thành nhãn trên hình. Phần âm tiết dôi ra dùng để định nghĩa lượt ngay đây: "Mỗi ván là một lượt (episode), kết thúc ở bước $T$." Trang này hiện không có phần tử mới, nên L01-3-02 chỉ còn một phần tử mới là lợi tức.
- Giữ dòng "Nước đầu chỉ phân biệt được qua phần thưởng về sau."

**L01-3-02 (Liên kết ví dụ–toán).**
- Đổi tiêu đề thành "Lợi tức (return)", vì lượt đã sang L01-3-01.
- Thay số cả hai ván: "Ván thắng, $T=2$, và ván thua, $T=1$:" kèm hiển thị $G_0=\tA{0}+1=1,\qquad G_0=\tA{0}=0$. Khoảng 35 âm tiết và 4 ký hiệu nội dòng.
- Bỏ "$G_T=0$" khỏi hiển thị ở đây, chuyển sang L01-3-03 làm điều kiện cuối của hệ thức. Ở đó hình sẽ giải thích nó.

**L01-3-03 (Trực quan hóa, Cân bằng trực giác–chứng minh).**
- Thêm **hình ngoặc lồng nhau** trên hàng ván thắng của hình L01-3-01, dùng lại hình đó:
  - Ngoặc $G_0$ trùm hai mũi tên ($=1$).
  - Ngoặc $G_1$ trùm mũi tên cuối ($=1$).
  - Ở bàn cuối, nhãn "$G_2=0$, hết thưởng".
  - Ngoặc $G_0$ chia thành "mũi tên $R_1$" (màu `\tA`) và "ngoặc $G_1$" (màu `\tB`).
- Hình này chính là dòng chứng minh "tách $R_{t+1}$ khỏi tổng" và cho thấy vì sao $G_T=0$.
- Để vừa trần trang có hình (30):
  - Viết dòng thay số thành hiển thị thứ hai: $G_0=\tA{0}+\tB{1}=1$. Dòng này làm trọn phép tính đang dừng ở "$0+G_1$".
  - Bỏ "(Mệnh đề 01.9)" khỏi mặt trang.

**L01-3-07 (Mạch dẫn dắt, Từ lý thuyết đến thuật toán).**
- Đổi tiêu đề thành "Thế cờ sau nước đi (afterstate)".
- Thay dòng $\sigma$ bằng lý do: "Nước của X quyết định $\tilde s$; phần ngẫu nhiên chỉ nằm ở nước O." Đây là trực giác mà mạch 5 cần khi đặt bảng $V$ trên $\tilde s$.
- Trên hình, vẽ hai màu mũi tên ("X chọn" và "môi trường: O") và một ngoặc dưới $p$ → $\tilde s_4$ → $q$ ghi "một bước, $R_1=0$". Ngoặc này cho thấy nước của O nằm trong bước.
- Sửa mô tả hình: storyboard ghi "năm bàn" nhưng chỉ liệt kê bốn bàn.

**L01-3-00 (Mạch dẫn dắt).**
- Đổi dòng khóa thành "phần thưởng trễ · lợi tức · hệ thức đệ quy · giả thuyết phần thưởng · bài toán Tic-tac-toe", để báo trước nửa sau của mạch.

### Ưu tiên 3: tinh chỉnh

- **L01-3-02:** "Trực quan. Thưởng muộn vẫn được tính đủ." nên đổi thành "Trực quan. Thưởng đến muộn vẫn có trọng số 1." Câu này nói đúng điều định nghĩa khẳng định.
- **Cụm 2 thiếu kiểm tra.** Deck đang ở 71/72 trang. Nếu dùng trang cuối còn trống, có thể thêm một "Câu hỏi:" sau L01-3-08: "Ván X 1, O 9 đi qua nhánh nào, $R_1$ bằng bao nhiêu." Nếu không dùng trang đó, hình rẽ nhánh có nhãn ví dụ ở L01-3-08 đã thay được phần vận dụng.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất trên giữ trần âm tiết và ký hiệu theo ước tính, cần đo lại bằng `dem_mat_do.py`, và không thêm trang bắt buộc. Có hai chỗ cần tác giả xác nhận, không tính vào điểm:
1. Thứ tự fragment ở L01-3-05: "từ dưới lên" hay theo thứ tự hàng của bảng?
2. Hình `mot-buoc-cua-van.svg` có bốn hay năm bàn? Nếu năm, bàn thứ năm là gì?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa 7 và 8: L01-3-01 cho thấy vì sao cần lợi tức, nhưng câu kết "phân biệt hai ván" không xuất hiện sau khi đã tính (L01-3-05), và lý do của nửa sau (L01-3-06 … 3-08) không có trên mặt trang. |
| Hiểu trực quan thuật toán | 7 | Mốc 7: sinh viên kể được các bước tính ngược và luật một bước, nhưng không nói được tính ngược hơn cộng thẳng ở đâu, và bảng L01-3-08 làm đọc sai hàng "còn lại". |
| Mạch dẫn dắt | 7 | Mốc 7: kiểm tra đứng trước vận dụng (L01-3-04/05), L01-3-06 thiếu vấn đề mở, L01-3-06 → 3-07 chuyển đột ngột, mạch khép mà không đóng câu hỏi của mạch. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình L01-3-07 mang ý chính, nhưng hình L01-3-01 chỉ vẽ một trong hai ván đang so sánh, còn hệ thức (L01-3-03) và luật một bước (L01-3-08) chưa được vẽ. |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: $G_t$ được thay số ván thắng, nhưng $G_T=0$ chưa có nghĩa trên trang, dòng thay số ở L01-3-03 dừng giữa chừng, và "kỳ vọng = xác suất thắng" ở L01-3-06 không có dòng thay số. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định nghĩa và mệnh đề có cả "Trực quan." lẫn dòng chứng minh; giả thuyết và hệ quả "xác suất thắng" ở L01-3-06 thiếu lý do và trực giác trên ví dụ. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: bảng tính ngược gắn rõ với hệ thức đệ quy, nhưng $\tilde s$ ở L01-3-07, khái niệm chuẩn bị cho mạch 5, được đặt ra mà không có tính chất hay mục tiêu nào trên trang giải thích vì sao cần. |
