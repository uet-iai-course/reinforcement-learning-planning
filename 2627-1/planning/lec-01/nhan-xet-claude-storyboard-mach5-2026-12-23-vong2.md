# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 14 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-5-09, L01-5-10, L01-5-11, L01-5-00, L01-4-12, L01-6-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Báo cáo dưới đây dựa trên ba tệp `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và các mục 4.3–5.4 của `ghi-chu.md`.

# Nhận xét storyboard Mạch 5 (bản sửa 2): "Học giá trị thế cờ bằng sai phân thời gian", Bài 01

Lần này cả ba hình chính đã có mô tả: `y-tuong-cap-nhat.svg` (L01-5-02), bốn bàn (L01-5-03) và dải bàn (L01-5-06). Vì vậy mục Kể lại dùng được cả chữ trên mặt trang lẫn hình.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Ở mạch 4, X đánh giá mỗi nước bằng (4.1). Phép tính đó cần σ, tức cách chơi của O, và X không có σ (dòng "Nhắc lại:" ở L01-5-01). Mạch 5 cho X một bảng $V$ trên các thế cờ ngay sau nước của X. Bảng được sửa sau mỗi nước, dựa trên thế cờ thật sự tới tiếp trong ván, nên X không cần biết O (dòng dẫn ở L01-5-00). Mạch đi từ bảng khởi tạo (1, 0, 0,5) qua hai ván tính tay (0,5 → 0,25 rồi 0,5 → 0,75), tới thuật toán, điểm cài đặt và đánh giá. Mạch kết bằng giới hạn: X luôn tham lam thì ô 9 không bao giờ được thử (L01-5-10).

Chỗ không kể lại được:
- (4.1) đo gì: **không rút ra được từ trang chiếu** (L01-5-01). Trang chỉ ghi số hiệu "(4.1)". Cụm "xác suất thắng" xuất hiện lần đầu ở L01-5-05 ("Đầu ra:"), chậm bốn trang.

### 2. Thuật toán: học giá trị thế cờ bằng sai phân thời gian

**Ý tưởng một câu.** Sau mỗi nước của X, giá trị của thế cờ X để lại ở nước trước được dời một phần về giá trị của thế cờ X vừa chọn. Nếu O kết thúc ván thì giá trị đó được dời về 0.

**Các bước bằng lời** (L01-5-05, khớp với L01-5-06):
1. Bảng ban đầu rỗng. Mỗi ván bắt đầu ở thế cờ xuất phát, khi đó chưa có thế cờ trước.
2. Đến lượt X, X xét từng ô trống. Thế cờ nào gặp lần đầu thì được ghi giá trị khởi tạo: 1 nếu X đã thắng, 0 nếu bàn đầy, còn lại 0,5. X chọn thế cờ có giá trị lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
3. Nếu có thế cờ trước, X tính sai số bằng giá trị thế cờ vừa chọn trừ giá trị thế cờ trước, rồi cộng một phần α của sai số vào thế cờ trước.
4. Nếu thế cờ vừa chọn kết thúc ván (X thắng), ván dừng và thế cờ đó giữ nguyên 1.
5. O đi. Nếu O kết thúc ván, thế cờ X vừa chọn được dời về 0, rồi ván dừng.
6. Nếu chưa kết thúc, thế cờ vừa chọn trở thành thế cờ trước, và vòng lặp lại.

Lượt chạy tay khớp với các bước trên. Riêng hàng 1 của L01-5-06 ("$\tilde s_4$") và hàng 3 (không ghi X chọn ô 6) thì tôi phải tự suy kết quả.

**Vì sao giải được vấn đề.**
- Không cần σ, vì thuật toán dùng nước O thật sự đã đánh (L01-5-02, dòng 1). Kể được.
- Vì sao nhiều ván thì bảng tiến tới đúng (4.1), chứ không chỉ nhớ kết quả của vài ván: **không rút ra được từ trang chiếu** (L01-5-08). Trang chỉ ghi "$V$ đứng yên ở trung bình mục tiêu". Trang không nói trung bình lấy theo tần suất các nước của O, và cũng không nói vì sao trung bình đó chính là (4.1).
- Vì sao chọn α < 1: phải ghép ba trang. L01-5-03 nói "dời nửa đường", L01-5-08 nói "0,25 dù thắng ⅔: phương sai", L01-5-09 nói "giữ lại một phần giá trị cũ". Vế "nên một ván lẻ kéo ít hơn" thì tôi phải tự thêm (L01-5-09).
- "Kết quả cuối ván truyền ngược qua mỗi lần dời" (L01-5-02): mỗi hàng của hình chỉ có một lần dời, nên tôi hiểu là trong một ván, kết quả chạy ngược hết về nước đầu. Listing lại cho thấy thế cờ trước được sửa bằng giá trị *cũ* của thế cờ sau, nên mỗi ván kết quả chỉ lùi được một nước. Câu này dễ làm hiểu sai. Tốc độ lan ngược **không rút ra được từ trang chiếu** (L01-5-02).

**Khác phương pháp trước ở đâu.** Phân tích một bước lấy trung bình trên mọi nước O có thể đánh, theo σ. Phương pháp mới chỉ dùng nước đã xảy ra (L01-5-02, dòng 1). Ý so sánh này chỉ có bằng chữ: hình chỉ vẽ nhánh đã xảy ra, không có nhánh nào bị thay.

### 3. Công thức chính

**Khởi tạo** (L01-5-01), $V = (1)\ \text{thưởng} + (2)\ \text{giá trị sau} = 1$: thế cờ X vừa thắng có giá trị bằng phần thưởng 1 của nước thắng cộng giá trị 0 của phần còn lại, vì ván đã hết. "Giá trị sau" là của thế cờ nào thì tôi đoán là thế cờ kết thúc. "Bàn đầy 0, còn lại 0,5": kể được.

**(5.1)** (L01-5-04):
- (1) "cũ" $V(\tilde s)$: giá trị đang ghi của thế cờ bị sửa. Trang chỉ định nghĩa $\tilde s'$. Việc $\tilde s$ là thế cờ X chọn ở nước *trước* thì phải đoán qua hình L01-5-02 hay biến `s̃_trước` của listing. **Không rút ra được từ trang chiếu** (L01-5-04).
- (2) "bước học" α: phần quãng đường dời về mục tiêu; α = 0,5 là dời nửa đường (L01-5-03). Kể được.
- (3) "mục tiêu" $V(\tilde s')$: giá trị của thế cờ X vừa chọn. Kể được. Khi O kết thúc ván thì không có $\tilde s'$ và mục tiêu là 0. Tôi kể được điều này nhờ L01-5-03 ("$0+0$, thưởng 0 và ván hết"), nhưng dòng thay số của L01-5-04 không nói số 0 thay cho cái gì.
- (4) "sai số TD": mục tiêu trừ giá trị cũ; dấu của nó cho biết giá trị đi lên hay đi xuống. Dòng "Trực quan." giải thích được tên "sai phân thời gian". Kể được.
- Kết quả: giá trị mới nằm giữa giá trị cũ và mục tiêu (từ "dời nửa đường"). Dòng thay số có màu và nhãn phân biệt được ba số 0,5. Kể được.

**Điểm dừng và độ chệch** (L01-5-08): trung bình theo gì thì không rút ra được. Câu "Mục tiêu có thể là ước lượng: chệch" thì tôi không tìm được ví dụ trên trang: cả hai lượt tính tay đều có mục tiêu chính xác (0 và 1). Chỗ này phải đoán (L01-5-08).

**Bốn chỗ cần sửa trước hết:**
1. L01-5-08: nói trung bình theo tần suất các nước của O, và vì sao điểm dừng là (4.1).
2. L01-5-02: sửa câu "truyền ngược" thành "mỗi ván lùi thêm một nước".
3. L01-5-04: định nghĩa $\tilde s$, và nói rõ số 0 trong dòng thay số.
4. L01-5-03 và L01-5-06: hình đang lộ kết quả trước khi bảng hay dòng tính hiện ra.

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| L01-5-00: sơ đồ neo bốn hộp | Không làm (TB2: mọi trang tiêu đề mạch giữ sáu khối) | Lý do hợp lệ. "Vì sao cần" nay đã có ở dòng "Nhắc lại:" của L01-5-01. |
| L01-5-01: dòng "Nhắc lại" bằng lời, có "xác suất thắng" | Làm một nửa | σ đã có, nên lý do của mạch đã thấy. (4.1) vẫn chỉ là số hiệu, chưa có "xác suất thắng". |
| L01-5-01: 1 là phần thưởng | Làm tốt | Công thức có nhãn "thưởng · giá trị sau", màu khớp (4.1). |
| L01-5-02: mô tả hình ý tưởng | Làm (hình H4 có sẵn, thêm số "1" và màu) | Hình đọc được. Phương án hai hàng "có mô hình / sai phân" không làm, nên phép thay kỳ vọng vẫn chỉ có bằng chữ. Dòng "truyền ngược" mới thêm thì gây hiểu sai (xem dưới). |
| L01-5-03: tên và nghĩa α, "(step size)" | Làm tốt | "Bước học $\alpha=0{,}5$: dời nửa đường." |
| L01-5-03: "$0+0$", bỏ "Tính lại", màu ba số 0,5 | Làm tốt | |
| L01-5-03: "phá hòa" mơ hồ | Chưa làm | Vẫn là "X đánh ô 1 (phá hòa)". Hình vẫn hiện sẵn 0,25. |
| L01-5-04: định nghĩa $\tilde s'$, nhãn (4) "sai số TD", Trực quan về tên | Làm tốt | |
| L01-5-04: "$V(\tilde s')$ thay bằng 0 khi O kết thúc ván" | **Ghi là đã làm nhưng mặt trang không có** | Mục "Lý do" ghi "dòng thay số nói rõ mục tiêu thay bằng 0", nhưng mặt trang chỉ có "Ván thua: $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$." |
| L01-5-05: chú thích "giữ 1 hoặc 0, không sửa", "chưa có thế cờ trước" | Làm tốt | Mọi dòng của listing nay có chỗ dựa. |
| L01-5-06: bàn hiện cùng hàng, hàng 3 nói "khởi tạo", hàng 4 có sai số | Làm phần lớn | Nhãn "0,5 → 0,75 đổi" gắn dưới bàn thứ nhất vẫn có thể lộ kết quả ở fragment 1 (xem dưới). Không thêm cột "thế cờ trước"; ô "nhớ $\tilde s_4$" ở hàng 2 bù được phần lớn. |
| Trang "Cài đặt" | Làm (L01-5-07), deck vẫn 72 trang | Đúng luật. Mục "hạt giống" là thuật ngữ mới không giải thích; thiếu mục "kiểm hai ván". |
| L01-5-08: lỗi "chệch" minh họa phương sai | Sửa đúng | Lỗi khái niệm đã hết. Nhãn "Nhận xét." thay "Bảo đảm:" là đúng. |
| L01-5-08: trung bình theo gì; trực giác trên ví dụ cho điểm dừng | Chưa làm | Đây là chỗ hổng chính còn lại. |
| L01-5-09: nối phương sai với α < 1; bỏ 2 738 | Làm một nửa | Dòng α nói "làm gì", chưa nói "vì sao". |
| L01-5-10: lời giải nói vì sao không chọn ô 9 | Làm tốt | Là cầu tốt sang mạch 6. |
| L01-5-11: ngoặc "(bốn phép quay, bốn phép lật)" | Làm | Giữ câu chữ (b) của tệp bài tập là hợp lý. |

Nhìn chung bản sửa xử lý tốt các lỗi về ký hiệu và nhãn, cùng lỗi khái niệm "chệch". Các đề xuất về *lý do* thì còn bỏ dở: vì sao trung bình mẫu thay được kỳ vọng, và vì sao α < 1.

---

## Kiểm trình tự NT-RL-14 (bài khái niệm: vòng rút gọn có thêm trang "Cài đặt")

| Bước | Trang | Nhận xét |
|---|---|---|
| Vấn đề (giới hạn của mạch 4) | L01-5-01, dòng "Nhắc lại:" | Có. (4.1) chưa được nhắc bằng lời. |
| Tính chất | L01-5-01 | Có: (4.1) chỉ phụ thuộc $\tilde s_a$. |
| Ý tưởng kèm một cập nhật tính tay | L01-5-02, L01-5-03 | Có. Hình ý tưởng xếp ván 2 ở hàng trên, ván 1 ở hàng dưới, ngược thứ tự thời gian của L01-5-03 → L01-5-06. |
| Phát biểu | L01-5-04 | Có. |
| Listing đủ bước, chia hàm con | L01-5-05 | Đạt: ba hàm con có tên, cột 14 và 13 dòng. |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Đạt về vị trí. Nhãn của hình có thể hiện sớm. |
| Cài đặt | L01-5-07 | Đạt. |
| Đánh giá | L01-5-08, L01-5-09 | Có điểm dừng, chệch, phương sai, chi phí, hội tụ. Điểm dừng chưa có lý do. |
| "Câu hỏi:" | L01-5-10 | Đạt. |
| "Bài tập: …" | L01-5-11 | Đạt. |

**Điểm trừ "Mạch dẫn dắt":**
- L01-5-02: thứ tự hai hàng của hình ngược với thứ tự hai ván. Câu "truyền ngược qua mỗi lần dời" hứa một điều mà listing và lượt chạy tay không làm.
- L01-5-08: chỗ chuyển từ phép cập nhật sang "đứng yên ở trung bình mục tiêu" thiếu lý do. Đây là trạm dừng nối thuật toán với (4.1), tức với câu hỏi của mạch.

Không còn bước nào của NT-RL-14 bị thiếu.

---

## Góp ý theo trang

Số âm tiết dưới đây là ước lượng theo cách đếm của storyboard; cần đo lại bằng `dem_mat_do.py`.

### L01-5-01: Bảng giá trị trên thế cờ sau nước đi
- **Ý đồ của mạch.** Thêm nghĩa của (4.1) vào dòng nhắc lại, rồi rút chữ ở các dòng sau để giữ trần 40:
  - "**Nhắc lại:** (4.1), xác suất thắng sau một nước, cần $\sigma$ của O." (≈ 13)
  - "O chỉ nhìn $\tilde s_a$, nên (4.1) ghi được thành bảng $V(\tilde s_a)$." (≈ 11)
  - "X vừa thắng:" thay cho "Khởi tạo, X vừa thắng:" (≈ 3). Chữ "khởi tạo" có thể đặt vào tiêu đề hoặc nhãn, nếu cần.
  - Tổng khoảng 37 âm tiết, 3 ký hiệu nội dòng.

### L01-5-02: Ý tưởng: dời giá trị về thế cờ sau (sửa trước hết)
- **Hiểu trực quan thuật toán / Mạch dẫn dắt.** Thay "Kết quả cuối ván truyền ngược qua mỗi lần dời." bằng "Mỗi ván, kết quả lùi thêm một nước." (≈ 8). Câu mới đúng với listing (thế cờ trước được sửa bằng giá trị cũ của thế cờ sau), đúng với Bài tập 01.8(b) và ngắn hơn.
- **Trực quan hóa.** Chỉnh nhẹ hình đã vẽ, không vẽ lại:
  - Đổi hai hàng: hàng trên là ván 1 ("sau X 1" → "O thắng" → "mục tiêu 0"), hàng dưới là ván 2. Ghi nhãn đầu hàng "ván 1: thua", "ván 2: thắng" (≤ 5 âm tiết, không tính).
  - Ở mũi tên "O 1" của ván 2, thêm hai mũi tên mảnh màu xám "O 6", "O 9", đầu mút ghi "?", và một nhãn nhỏ "không cần σ". Như vậy phép "thay kỳ vọng bằng nhánh đã xảy ra" được vẽ ra, không chỉ nằm trong chữ.

### L01-5-03: Ví dụ: cập nhật sau ván thua
- **Trực quan hóa.** Hình bốn bàn ghi sẵn 0,25 nên lộ kết quả trước ba dòng fragment. Đề xuất: bốn bàn đều ghi 0,5; nhãn "→ 0,25" dưới bàn "sau X 1" là một fragment cùng chỉ số với công thức hiển thị (fragment chỉ thêm, không ẩn). Bốn số 0,5 bằng nhau trên hình cũng giải thích luôn vì sao X đánh ô 1.
- **Liên kết ví dụ–toán.**
  - "X đánh ô 1 (ô nhỏ nhất), O đánh ô 9 thắng." thay cho "(phá hòa)". Cách viết này tự giải thích, không bị đọc thành "phá thế hòa".
  - "mục tiêu: $\tA{0}+\tB{0}$, thưởng 0, ván hết": dùng đúng hai màu như công thức khởi tạo ở L01-5-01 (NT32). Bỏ "và" để giữ trần 30.

### L01-5-04: Phép cập nhật sai phân thời gian
- **Liên kết ví dụ–toán.**
  - Nhãn (1) "cũ" → "cũ, thế cờ trước" (≤ 6 âm tiết, NT31). Như vậy $\tilde s$ có nghĩa trên trang mà không cần thêm ký hiệu nội dòng.
  - Dòng thay số: "Ván thua, mục tiêu 0: $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$." Đây đúng là điều mục "Lý do" nói đã làm.
  - Để giữ trần 40: câu dẫn "$\tilde s'$: thế cờ X vừa chọn. (5.1):", và dòng Trực quan "Sai số: hiệu hai ước lượng liên tiếp."
- Sửa mục "Lý do, …" cho khớp mặt trang. Hiện mục này mô tả một dòng thay số không có thật.

### L01-5-05: Thuật toán
- Đạt. **Tinh chỉnh:** CHỌN-NƯỚC-THAM-LAM chọn $V$ lớn nhất vì $V$ ước lượng (4.1), mà nước tham lam ở mạch 4 làm lớn nhất (4.1). Nếu L01-5-01 đã nêu "(4.1), xác suất thắng sau một nước" thì mối nối này tự hiện ra, không cần thêm chữ ở đây.

### L01-5-06: Chạy tay ván thứ hai
- **Trực quan hóa.** Bàn "sau X 4" hiện ở fragment 1, nên nhãn "0,5 → 0,75", chữ "đổi" và mũi tên cong "dời về" phải là fragment riêng có chỉ số 4. Nếu không, hình lộ kết quả của hàng 4 ngay từ hàng 1. Ghi rõ điều này trong mục Dữ liệu.
- **Hiểu trực quan thuật toán.** Hàng 3 không ghi thế cờ được chọn. Đề xuất "mới: X 6 1, X 9 0,5 → X 6" (số chữ như hiện tại, vẫn 30/30).
- **Kiểm mật độ.** Bảng có khoảng 7 công thức nội dòng ($p$, $q$, $\tilde s_4$ ba lần, $\tilde s$), cộng 2 ở dòng dữ kiện. Cần kiểm `deck_lint.py` có đếm ký hiệu trong ô bảng vào trần 4 hay không. Nếu có, viết "s̃₄" bằng HTML `<sub>`, giống cách làm của listing.

### L01-5-07: Cài đặt
- **Liên kết ví dụ–toán / Từ lý thuyết đến thuật toán.**
  - "Cố định phá hòa và hạt giống." mang thuật ngữ mới "hạt giống" mà không có tên tiếng Anh hay lý do. Trong mạch 5, X cũng không có bước ngẫu nhiên nào. Đề xuất thay bằng "Kiểm: hai ván từ $p$ cho 0,25 rồi 0,75." (≈ 9). Đây là phép thử đơn vị của chính lượt chạy tay.
  - "Thế cờ kết thúc không cập nhật." trùng chú thích của listing. Có thể đổi thành điểm dễ cài sai: "O kết thúc ván: mục tiêu 0, không đọc $V$ của bàn đó."
- **Trực quan hóa (tùy chọn).** Thay dòng "Khóa: …" bằng một hình nhỏ: bàn "sau X 1" có đánh số ô 1–9, dưới ghi chuỗi `XOX.X.OO.` (nhãn ≤ 5 âm tiết). Trang khi đó là trang có hình, còn khoảng 24/30 âm tiết.

### L01-5-08: Đánh giá: điểm dừng, độ chệch và phương sai (sửa trước hết)
- **Cân bằng trực giác–chứng minh / Hiểu trực quan thuật toán.** Đây là trang nói vì sao thuật toán giải được bài toán, nhưng câu hiện tại không có lý do. Đề xuất:
  - "**Nhận xét.** Qua nhiều ván, O đi theo $\sigma$; $V$ dừng khi sai số trung bình bằng 0." (≈ 14). Câu này là ý chứng minh một dòng: các lần dời lên và xuống triệt tiêu nhau.
  - "**Lưu ý:** mục tiêu có thể là 0,5 khởi tạo, như X 9 ở $q$, nên điểm dừng lệch (4.1): chệch." (≈ 18). Câu này dùng con số đã có trên hàng 3 của L01-5-06, không lấy từ lời giải Bài tập 01.8, nên đúng quyết định 10.
  - Giữ dòng phương sai. Viết "nước 1" thay cho $V(\tilde s_1)$ để còn ≤ 4 ký hiệu nội dòng.
  - Tổng khoảng 40, cần đo lại.
- **Trực quan hóa (nếu có chỗ).** Hình ba nhánh từ "sau X 1": "O 4", "O 6", "O 9", mỗi nhánh ghi "≈ ⅓ số ván", đích ghi 1, 1, 0, một ngoặc gom "trung bình ⅔". Hình này cần trần 30 nên không cùng trang được với ba dòng trên. Xem câu hỏi 1 cho tác giả.

### L01-5-09: Đánh giá: chi phí và hội tụ
- **Hiểu trực quan thuật toán.** Đổi thành "Bước học dưới 1 giữ một phần giá trị cũ, nên một ván lẻ kéo ít hơn." (≈ 17). Để giữ trần 40:
  - rút dòng chi phí thành "Mỗi cập nhật $O(1)$; bảng ≤ $3^9$ ô.";
  - bỏ "nên" ở dòng "Lưu ý:".

### L01-5-10: Câu hỏi
- **Tinh chỉnh.** Các số $1$, $0{,}25$, … trong bảng nên viết bằng chữ thường, không dùng KaTeX, để không bị đếm thành ký hiệu nội dòng.

### L01-5-11: Bài tập
- Không còn góp ý.

---

## Ngân sách trang
Deck vẫn 72/72 trang. Mọi đề xuất trên đều sửa tại chỗ, không thêm trang. Phương án dự phòng của L01-5-05 (tách listing, gộp L01-5-08 với L01-5-09) sẽ làm mất chỗ cho lý do của điểm dừng. Nếu listing tràn, nên ưu tiên rút chú thích ▷ trước khi gộp.

---

## Câu hỏi cho tác giả
Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai câu hỏi mà quyết định nằm ở tác giả:
1. **Hình điểm dừng ở L01-5-08.** Đặt hình ba nhánh vào L01-5-08 thì trang đó còn trần 30, không đủ chỗ cho ba ý (điểm dừng, chệch, phương sai). Có hai cách trong luật:
   - chuyển dòng phương sai sang L01-5-09;
   - đặt lại tiêu đề L01-5-09 thành "Hội tụ: bước học, chi phí và nước luôn tham lam" để trang được trần 50.

   Tác giả có chấp nhận tiêu đề "Hội tụ: …" cho một trang có cả chi phí không?
2. **Hình H4 (L01-5-02).** Tác giả có chấp nhận sửa nhỏ hình đã vẽ (đổi thứ tự hai hàng, thêm hai nhánh xám "O 6", "O 9") không? Cách này rẻ hơn nhiều so với vẽ lại theo phương án hai hàng của lần trước.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: lý do của mạch đã có ở dòng "Nhắc lại:" của L01-5-01, nhưng (4.1) đo gì (xác suất thắng) vẫn phải nhớ từ mạch 4. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước kể được và khớp listing với lượt chạy tay; còn thiếu vì sao điểm dừng là (4.1) (L01-5-08), và câu "truyền ngược" ở L01-5-02 dễ làm hiểu sai tốc độ lan ngược. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: đủ mọi bước NT-RL-14, kể cả trang Cài đặt; còn chỗ chuyển thiếu lý do ở L01-5-08 và thứ tự hai ván ngược trong hình L01-5-02. |
| Trực quan hóa | 8 | Mốc 8: hình ý tưởng và dải bàn mang ý chính; hình ở L01-5-03 và L01-5-06 lộ kết quả, còn phép thay kỳ vọng và điểm dừng chỉ có bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: bốn nhãn có nghĩa, màu và dòng thay số đầy đủ; còn $\tilde s$ chưa được định nghĩa và số 0 trong dòng thay số ở L01-5-04 chưa có nghĩa. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: (5.1) và phương sai có trực giác trên ví dụ; điểm dừng thiếu cả ý chứng minh lẫn trực giác, và độ chệch không có ví dụ trên trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: mọi dòng của listing có chỗ dựa, kể cả dòng dừng; mối nối "chọn $V$ lớn nhất là nước tham lam theo (4.1)" vẫn cần nhớ mạch 4. |
