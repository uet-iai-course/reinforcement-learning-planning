# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 15 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-5-09, L01-5-10, L01-5-11, L01-5-00, L01-4-12, L01-7-04, L01-6-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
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
# Nhận xét storyboard Mạch 5 (bản sửa 3): "Học giá trị thế cờ bằng sai phân thời gian", Bài 01

Báo cáo dựa trên `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và các mục 4.3–5.4 của `ghi-chu.md`. Số âm tiết trong các đề xuất là ước lượng theo cách đếm của storyboard; cần đo lại bằng `dem_mat_do.py`.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

Ở mạch trước, X chọn nước bằng (4.1), tức xác suất thắng sau một nước. Muốn tính (4.1) phải biết σ, cách chơi của O, mà X không có (L01-5-01). Mạch này cho X giữ một bảng V trên các thế cờ ngay sau nước của X, khởi tạo bằng 1, 0 hoặc 0,5. Bảng được sửa trong từng ván bằng thế cờ thật sự tới tiếp, nên X không cần biết O. Kết quả cuối ván lùi dần về các nước trước, và đó là cách xử lý chuyện "thắng thua chỉ biết ở cuối ván" (L01-5-00, L01-5-02). Mạch đi từ bảng khởi tạo, qua ván thua (0,5 → 0,25), công thức (5.1), thuật toán và ván thắng (0,5 → 0,75), rồi tới cài đặt và đánh giá. Mạch dừng ở giới hạn: X luôn tham lam thì ô 9 không được thử (L01-5-10).

Ý 1 kể lại được đủ từ mặt trang.

### 2. Thuật toán học giá trị thế cờ bằng sai phân thời gian

**Ý tưởng một câu.** Mỗi lần X chọn nước, giá trị của thế cờ X để lại ở nước trước được dời một phần về giá trị của thế cờ vừa chọn. Nếu O kết thúc ván thì giá trị đó được dời về 0.

**Các bước bằng lời** (L01-5-05, khớp L01-5-06):
1. Bảng ban đầu rỗng. Mỗi ván bắt đầu ở thế cờ xuất phát, lúc đó chưa có thế cờ trước.
2. Đến lượt X, X xét các ô trống theo thứ tự tăng dần. Thế cờ nào gặp lần đầu thì được ghi giá trị khởi tạo: 1 nếu X đã thắng, 0 nếu bàn đầy, còn lại 0,5. X chọn thế cờ có giá trị lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
3. Nếu có thế cờ trước, X lấy giá trị thế cờ vừa chọn trừ giá trị thế cờ trước để được sai số, rồi cộng một phần α của sai số vào thế cờ trước.
4. Nếu thế cờ vừa chọn kết thúc ván, ván dừng và giá trị của nó (1 hoặc 0) giữ nguyên.
5. O đi. Nếu O kết thúc ván, thế cờ X vừa chọn được dời về 0, rồi ván dừng.
6. Nếu chưa kết thúc, thế cờ vừa chọn trở thành thế cờ trước, và vòng lặp lại từ bước 2.

Lượt chạy tay khớp với các bước trên. Hàng 3 nay ghi rõ "→ X 6". Ở hàng 1, lý do chọn $\tilde s_4$ suy được từ dòng dữ kiện cộng quy tắc "ô nhỏ nhất" của listing. Lần kiểm "chưa có thế cờ trước nên không sửa" ở nước đầu không có hàng nào trên bảng, tôi phải tự đối với listing.

**Vì sao giải được vấn đề.**
- *Không cần σ.* Hình L01-5-02 vẽ hai nhánh xám "O 6", "O 9" có dấu "?" và nhãn "không cần biết O"; chỉ nhánh đã xảy ra được dùng. Kể lại được.
- *Vì sao qua nhiều ván bảng tiến về đúng (4.1), chứ không chỉ nhớ vài ván:* **không rút ra được từ trang chiếu (L01-5-08).** Trang ghi "Lần dời lên, xuống triệt tiêu khi V bằng trung bình mục tiêu". Câu này cho biết khi nào bảng đứng yên, nhưng không nói trung bình lấy theo các nước O đánh, cũng không nói vì sao trung bình đó là (4.1). Mục "Lý do" của trang ghi rằng bản sửa 3 đã thêm "trung bình lấy theo nước O (nối (4.1))". Sau đó Đ-5 viết lại dòng này, và mặt trang hiện tại không còn ý đó.
- *Kết quả cuối ván về tới các nước đầu thế nào:* "Mỗi ván, kết quả lùi thêm một nước" (L01-5-02). Vế "lùi một nước" thấy được trên hình, vì mỗi hàng có một mũi tên "dời về". Chữ "thêm" (ván sau lùi tiếp một nước nữa) thì **không rút ra được từ ví dụ (L01-5-02).** Cả hai ván chỉ có một lần dời, và $p$ không có nước nào đứng trước. Tôi chỉ suy được điều này từ thứ tự dòng của listing: thế cờ trước được sửa bằng giá trị *cũ* của thế cờ vừa chọn.
- *Vì sao chọn α < 1:* L01-5-09 ghi "bớt dao động" nhưng không nêu cơ chế. Muốn thấy vì sao bớt, tôi phải ghép với "dời nửa đường" ở L01-5-03.

**Khác phương pháp trước ở đâu.** Phân tích một bước lấy trung bình trên mọi nước O có thể đánh, theo σ. Phương pháp mới chỉ dùng nước đã xảy ra. Hình L01-5-02 nay vẽ đúng phép thay này. Kể lại được.

### 3. Công thức chính

**Khởi tạo** (L01-5-01), $V = (1)\text{ thưởng} + (2)\text{ giá trị sau}$: thế cờ X vừa thắng có giá trị bằng phần thưởng 1 cộng giá trị 0 của phần còn lại, vì ván đã hết. "Bàn đầy 0, còn lại 0,5": kể lại được. Lý do chọn 0,5 thì không có, nhưng chỗ này không cản việc hiểu.

**(5.1)** (L01-5-04):
- (1) "cũ, thế cờ trước": giá trị đang ghi của thế cờ X để lại ở nước trước. Kể lại được.
- (2) "bước học": phần của sai số được cộng vào. α = 0,5 nghĩa là dời nửa đường (L01-5-03). Kể lại được.
- (3) "mục tiêu" $V(\tilde s')$: giá trị của thế cờ X vừa chọn. Kể lại được. Tuy vậy, ở L01-5-03 mục tiêu được viết là *thưởng + giá trị sau* ($\tA{0}+\tB{0}$), còn ở (5.1) chỉ còn một số hạng màu xanh. **Vì sao số hạng thưởng biến mất thì phải đoán (L01-5-04).** Tôi chỉ đoán được nhờ L01-5-01: V của thế cờ thắng đã gồm thưởng 1. Màu xanh lại đổi nghĩa giữa hai trang: ở L01-5-01, xanh là "giá trị sau" = 0; ở L01-5-04, xanh là mục tiêu = 1, mà số 1 này chủ yếu là thưởng. Trường hợp O kết thúc ván (mục tiêu 0) rút ra được từ L01-5-03 và L01-5-07, không có ở trang công thức.
- (4) "sai số TD": mục tiêu trừ giá trị cũ; dấu của nó cho biết giá trị đi lên hay đi xuống. Dòng "Trực quan." giải thích tên gọi. Kể lại được.
- Dòng thay số "$\tilde s'$ sau X 6: 0,5 + 0,5(1 − 0,5) = 0,75": số 0,5 cũ là V của thế cờ nào thì trang không nói. Tôi phải nhìn hàng 2 của hình L01-5-02 mới biết đó là "sau X 4".

**Độ chệch** (L01-5-08), "mục tiêu $V(\tilde s')$ còn 0,5 khởi tạo (X 9 ở $q$): chệch": X 9 ở $q$ chưa từng là mục tiêu trong hai ván. Trang cũng không nói giá trị thật của nước đó. **Không rút ra được từ trang chiếu vì sao 0,5 là lệch, và lệch so với cái gì (L01-5-08).**

**Chi phí** (L01-5-09), "Mỗi cập nhật $O(1)$": trong deck này "O 1" là "O đánh ô 1" (hình L01-5-02, bảng L01-5-06). Lần đầu đọc, tôi hiểu nhầm dòng này.

**Chỗ cần sửa trước hết:**
1. L01-5-08: điểm dừng cần trung bình theo nước O, mối nối với (4.1) và trực giác trên ví dụ. Câu "chệch" cần nêu giá trị thật.
2. L01-5-09: bỏ ký hiệu $O(1)$ và nêu cơ chế của α < 1.
3. L01-5-04: nói số hạng thưởng nằm ở đâu trong mục tiêu.
4. L01-5-02 và L01-5-07: làm chữ "thêm" kiểm được trên trang.

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| L01-5-01: "Nhắc lại" có "xác suất thắng"; "X vừa thắng:"; "khởi tạo" lên tiêu đề | Làm tốt | (4.1) nay có nghĩa trên trang. Đây là chỗ hổng của tiêu chí "Ý đồ" ở vòng trước. |
| L01-5-02: "Mỗi ván, kết quả lùi thêm một nước." | Làm | Hết hiểu sai "truyền ngược hết trong một ván". Chữ "thêm" chưa có ví dụ trên trang (xem góp ý). |
| L01-5-02: đổi thứ tự hai hàng, thêm nhánh xám "O 6", "O 9" | Làm tốt | Nhãn "không cần biết O" tốt hơn "không cần σ" vì không thêm ký hiệu. Phép thay kỳ vọng nay được vẽ. |
| L01-5-03: bốn bàn ghi 0,5, "→ 0,25" là fragment; "(ô nhỏ nhất)"; màu $\tA{0}+\tB{0}$ | Làm tốt | Hình không còn lộ kết quả, và tự giải thích vì sao X đánh ô 1. |
| L01-5-04: nhãn (1) "cũ, thế cờ trước" | Làm tốt | |
| L01-5-04: dòng thay số "Ván thua, mục tiêu 0" | Thay bằng dòng ván 2 (Đ-3) | Hợp lý: trường hợp có $\tilde s'$ đúng là dạng chính của (5.1). Có hai hệ quả: số hạng thưởng không còn chỗ dựa trên trang, và 0,75 hiện ra hai trang trước lượt chạy tay. |
| L01-5-04: sửa mục "Lý do" cho khớp mặt trang | Làm một phần | Mục "Lý do" của L01-5-04 và L01-5-08 vẫn giữ các câu "bản sửa 3: …" mà mặt trang hiện tại không còn. |
| L01-5-06: nhãn "0,5 → 0,75", "đổi", mũi tên là fragment chỉ số 4; hàng 3 "→ X 6" | Làm tốt | |
| L01-5-06: ký hiệu nội dòng trong ô bảng | Giao cho `dem_mat_do.py` (quyết định 6) | Chưa rõ trần 4 ký hiệu có áp cho ô bảng không (xem câu hỏi 2 cho tác giả). |
| L01-5-07: bỏ "hạt giống"; thêm "Kiểm: hai ván"; "O kết thúc ván: mục tiêu 0" | Làm | Chữ "O cố định" trong dòng "Kiểm" dễ hiểu nhầm (xem góp ý). Hình nhỏ "khóa" (tùy chọn) không làm. |
| L01-5-08: "O đi theo σ", nối (4.1) | **Ghi là đã làm, mặt trang không có** | Dòng Nhận xét nay chỉ nêu cơ chế triệt tiêu, không nói trung bình theo gì. |
| L01-5-08: chệch có ví dụ từ lượt chạy tay | Làm một nửa | Có "X 9 ở $q$", nhưng thiếu giá trị thật (hòa). Trên trang, X 9 ở $q$ cũng chưa từng là mục tiêu. |
| L01-5-08: hình ba nhánh cho điểm dừng | Không làm | Đây vẫn là quá trình chính chỉ có bằng chữ. |
| L01-5-09: tiêu đề "Hội tụ: …" (câu hỏi 1 vòng trước) | Làm | Dòng "Số đếm" vẫn ghi "trần 40" với n = 49 (xem góp ý). |
| L01-5-09: dòng α nói "vì sao" | Làm một nửa | "bớt dao động, theo kịp O đổi dần" nêu tác dụng, chưa nêu cơ chế (giữ một phần giá trị cũ). |
| L01-5-10: số trong bảng viết chữ thường | Làm | |
| Ngân sách: ưu tiên rút chú thích ▷ trước khi gộp hai trang đánh giá | Không làm | Phương án dự phòng nay không thực hiện được (xem góp ý L01-5-05). |

Bản sửa 3 xử lý tốt các lỗi về hình và nhãn: lộ kết quả, thứ tự ván, nghĩa của (4.1), ký hiệu $\tilde s$. Chỗ hổng chính về *lý do* vẫn còn đó, và là cùng một chỗ: vì sao điểm dừng của bảng là (4.1) (L01-5-08).

---

## Kiểm trình tự NT-RL-14 (bài khái niệm, vòng rút gọn có thêm trang "Cài đặt")

| Bước | Trang | Nhận xét |
|---|---|---|
| Vấn đề (giới hạn của mạch 4) | L01-5-01, dòng "Nhắc lại:" | Đạt. |
| Tính chất | L01-5-01 | Đạt: (4.1) chỉ phụ thuộc $\tilde s_a$, nên ghi được thành bảng. |
| Ý tưởng kèm một cập nhật tính tay | L01-5-02, L01-5-03 | Đạt. Hai hàng của hình nay theo thứ tự ván. |
| Phát biểu | L01-5-04 | Đạt. |
| Listing đủ bước, chia hàm con | L01-5-05 | Đạt: ba hàm con có tên, cột 14 và 13 dòng. Có rủi ro tràn bề ngang. |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Đạt. |
| Cài đặt | L01-5-07 | Đạt. |
| Đánh giá (điểm bất động, chệch–phương sai, chi phí, hội tụ) | L01-5-08, L01-5-09 | Đủ mục. Điểm bất động chưa có lý do nối về (4.1). |
| "Câu hỏi:" | L01-5-10 | Đạt. |
| "Bài tập: …" cuối mạch | L01-5-11 | Đạt. |

Không có bước nào của NT-RL-14 bị thiếu hay đặt sai chỗ.

**Điểm trừ "Mạch dẫn dắt":**
- L01-5-08: chỗ chuyển từ phép cập nhật sang "triệt tiêu khi V bằng trung bình mục tiêu" chưa nối về (4.1). Trang này là trạm dừng trả lời câu hỏi của mạch ("bảng học được đúng cái gì"), nên đây là chỗ chuyển thiếu lý do quan trọng nhất.
- L01-5-05: phương án dự phòng (gộp L01-5-08 với L01-5-09) không còn khả thi. Hai trang cộng lại khoảng 30 + 49 = 79 âm tiết, vượt trần 50. Nếu listing tràn, storyboard hiện không có đường lùi.

---

## Góp ý theo trang

### L01-5-08: Đánh giá: điểm dừng và độ chệch (sửa trước hết)
*Tiêu chí: Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Trực quan hóa, Mạch dẫn dắt.*

Đề xuất chuyển thành trang có hình (trần 30), dùng đúng ví dụ chung ($p$, $\tilde s_1$, O chọn đều), không thêm ví dụ mới:

- **Hình mới** `diem-dung-sau-x1.svg`:
  - bên trái là bàn "sau X 1", nhãn "V = ⅔";
  - ba mũi tên ra "O 4", "O 6", "O 9", mỗi mũi tên ghi "⅓ số ván";
  - ba đầu mút: hai bàn "X 9 thắng" ghi "1" và ô "O thắng" ghi "0", màu `\tB` như mục tiêu ở L01-5-04;
  - dưới mỗi đầu mút ghi lần dời khi V = ⅔: "+⅓·α", "+⅓·α", "−⅔·α";
  - một ngoặc gom ba nhánh ghi "cộng lại: 0".

  Mọi nhãn ≤ 5 âm tiết. Các số đều kiểm được: sau O 4 hay O 6, X tham lam đánh ô 9 thắng (1–5–9), thế cờ đó có V = 1 do khởi tạo; sau O 9, O thắng. Hình cho thấy vì sao V đứng yên ở ⅔, và ⅔ chính là (4.1) của nước 1.
- "**Nhận xét.** Dời lên, xuống triệt tiêu khi $V$ bằng trung bình mục tiêu: (4.1)." (≈ 15)
- "**Lưu ý:** mục tiêu còn 0,5, như X 9 ở $q$ dù hòa: chệch (bias)." (≈ 15). Chữ "dù hòa" cho biết 0,5 lệch so với cái gì. Nước X 9 ở $q$ dẫn tới bàn đầy hòa, nên giá trị thật là 0 với mã hóa (1, 0, 0).
- Tổng khoảng 30/30. Nếu đo ra vượt, bỏ "(4.1)" ở dòng Nhận xét, vì hình đã ghi ⅔.
- Sửa mục "Lý do" cho khớp mặt trang mới, bỏ các câu "bản sửa 3: …" đã lỗi thời.

### L01-5-09: Hội tụ: phương sai, chi phí và nước luôn tham lam
- **Liên kết ví dụ–toán.** "Mỗi cập nhật $O(1)$" trùng với cách viết "O 1" (O đánh ô 1) của cả deck. Đề xuất: "Mỗi cập nhật: ba phép tính; bảng tối đa $3^9$ ô." Ba phép tính là một phép trừ, một phép nhân, một phép cộng, theo ghi chú §5.2.
- **Hiểu trực quan thuật toán.** Đề xuất: "Bước học cố định dưới 1: giữ phần giá trị cũ, theo kịp O đổi dần." (≈ 16). Cơ chế "giữ phần giá trị cũ" nối thẳng với "dời nửa đường" ở L01-5-03, và giữ được ý "theo kịp" mà L01-7-04 cần.
- **Dòng phương sai.** Nên viết "dù xác suất thắng thật $\tfrac23$". Viết "dù thắng ⅔" dễ đọc thành "thắng ⅔ số ván".
- **Số đếm.** Dòng "Số đếm" ghi "trần 40" với n = 49. Ghi đúng "trần 50 (Hội tụ: …)". Theo `storyboard-chung.md`, `deck_lint.py` chưa biết trần 50, nên trang này sẽ bị lint báo lỗi (câu hỏi 1 cho tác giả). Với các sửa trên, trang khoảng 50; nếu cần chỗ thì bỏ "luôn" ở dòng Lưu ý, hoặc bỏ "Một" ở dòng đầu.

### L01-5-05: Thuật toán
- **Mạch dẫn dắt (ngân sách).** Dòng dài nhất của cột 1, "lặp N lần: CHƠI-MỘT-VÁN(s₀, không có) ▷ chưa có thế cờ trước", dài khoảng 65–70 ký tự. Ở cỡ 0.752em, hai cột rất có thể tràn. Nên đo ngay khi dựng và rút chú thích trước:
  - bỏ "▷ chưa có thế cờ trước", vì chữ ký CHƠI-MỘT-VÁN(s, s̃_trước) nằm ngay dòng dưới đã nói rõ;
  - rút "▷ (5.1), s̃' = s̃ vừa chọn" thành "▷ (5.1)".
- Viết lại phương án dự phòng: không gộp L01-5-08 với L01-5-09 (cộng lại vượt 50). Nếu vẫn tràn sau khi rút chú thích, phải lấy một trang ở mạch khác, và việc này do tác giả quyết.

### L01-5-04: Phép cập nhật sai phân thời gian
- **Liên kết ví dụ–toán.** Dòng thay số nên nói mục tiêu 1 đã gồm thưởng: "$\tilde s'$ sau X 6, $V=1$ gồm thưởng: $0{,}5+0{,}5\,(1-0{,}5)=0{,}75$." Dòng này tăng khoảng 3 âm tiết và vẫn 4 ký hiệu nội dòng. Để giữ trần 40, rút câu dẫn thành "$\tilde s'$: thế cờ X vừa chọn." Như vậy sinh viên thấy $\tA{}$ của L01-5-03 đi đâu, và màu xanh của mục tiêu không còn mâu thuẫn với L01-5-01.
- **Tinh chỉnh.** Nếu còn chỗ, gọi tên thế cờ bị sửa ("sau X 4") ngay trong dòng thay số.

### L01-5-07: Cài đặt
- **Liên kết ví dụ–toán.** "Kiểm: O cố định, hai ván từ $p$" mâu thuẫn nhẹ với "khi O cố định" ở "Đầu ra:" của L01-5-05. Ở đó "cố định" là chính sách cố định, có thể ngẫu nhiên; phép kiểm thì cần O đánh đúng các ô định trước. Đề xuất: "Kiểm: O đánh 9 rồi 1, hai ván từ $p$: 0,25 rồi 0,75."
- **Hiểu trực quan thuật toán.** "Gặp lần đầu: ghi khởi tạo." lặp lại dòng 4–5 của CHỌN-NƯỚC-THAM-LAM. Đề xuất thay bằng một điểm dễ cài sai, đồng thời là chỗ dựa cho câu "lùi thêm một nước" của L01-5-02: "Sửa ngay khi X chọn nước kế, không đợi hết ván." (≈ 11). Cài theo kiểu chờ hết ván rồi sửa ngược sẽ ra một thuật toán khác.
- **Tinh chỉnh.** Viết "Khóa của bảng: chuỗi chín ô." để biết "khóa" là của cái gì. Tổng khoảng 36/40.

### L01-5-02: Ý tưởng: dời giá trị về thế cờ sau
- **Trực quan hóa.** Để chữ "thêm" có hình đi kèm mà không thêm ví dụ: ở hàng 2, bên trái bàn "sau X 4", vẽ một ô xám nét đứt "nước trước (nếu có)" và một mũi tên xám nét đứt từ "sau X 4" về ô đó, nhãn "ván sau" (đều ≤ 5 âm tiết, không tính). Trang vẫn khoảng 21/30. Kết hợp với mục mới của L01-5-07, sinh viên thấy được: ván này dời một nước, ván sau giá trị vừa sửa lại thành mục tiêu cho nước trước nó.

### L01-5-06: Chạy tay ván thứ hai
- **Tinh chỉnh.** Hàng 3 nên viết "mới: X 6: 1, X 9: 0,5 → X 6". Dấu hai chấm không tốn âm tiết, và "X 6 1" không còn bị đọc thành hai nước.
- **Tinh chỉnh (nhất quán với L01-5-03).** Nên hiện "0,5" dưới bàn "sau X 4" ngay từ fragment 1, chỉ để "→ 0,75", "đổi" và mũi tên ở fragment 4, như cách làm "0,5 → 0,25" ở L01-5-03.
- Nếu đo còn chỗ (hiện 29/30), ghi thêm ở hàng 1 "$\tilde s_4$, chưa sửa", để lần kiểm "nếu có s̃_trước" ở nước đầu có hàng trên bảng.

### L01-5-01: Bảng giá trị trên thế cờ sau nước đi và khởi tạo
- **Tinh chỉnh (văn phong).** "O chỉ nhìn $\tilde s_a$" là khẩu ngữ. Đề xuất "O chỉ dựa vào $\tilde s_a$" (+1, thành 40/40).

### L01-5-03, L01-5-10, L01-5-11
- Đạt. Không còn góp ý có ích.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai điểm cần tác giả quyết:

1. **Trần 50 của L01-5-09 và `deck_lint.py`.** Luật cố định cho trang "Hội tụ: …" trần 50, nhưng `deck_lint.py` chưa biết trần này, nên trang khoảng 49–50 âm tiết sẽ bị báo lỗi. Tác giả muốn cập nhật lint, hay muốn giữ trang ≤ 40? Nếu giữ ≤ 40, cần chọn bỏ một trong bốn dòng (gợi ý: dòng chi phí).
2. **Ký hiệu nội dòng trong ô bảng (L01-5-06).** Bảng vết có khoảng 7 ký hiệu ($p$, $q$, $\tilde s_4$ ba lần, $\tilde s$), cộng 2 ở dòng dữ kiện. Trần "≤ 4 ký hiệu nội dòng mỗi trang" có áp cho ô bảng không? Quyết định 6 chỉ nói đo bằng `dem_mat_do.py`, chưa nói trần.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: ý 1 của Kể lại nay làm đủ từ mặt trang (L01-5-01 nêu (4.1) đo gì và vì sao cần), nhưng mục Kể lại còn chỗ không rút ra được ở L01-5-08 nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa 8 và 9: ý tưởng, các bước và lý do không cần σ khớp hình, listing và lượt chạy tay; còn thiếu vì sao điểm dừng là (4.1) (L01-5-08), và chữ "thêm" ở L01-5-02 chưa có chỗ kiểm trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: đủ và đúng trình tự NT-RL-14; còn chỗ chuyển thiếu lý do ở L01-5-08, và phương án dự phòng của L01-5-05 không còn khả thi. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: ba hình chính mang ý chính, fragment không lộ kết quả, phép thay kỳ vọng đã được vẽ; quá trình lấy trung bình ở điểm dừng (L01-5-08) vẫn chỉ bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: bốn số hạng của (5.1) có nghĩa và có dòng thay số từ ván 2; còn phải đoán số hạng thưởng của L01-5-03 nằm ở đâu trong mục tiêu (L01-5-04), và ví dụ chệch chưa có giá trị thật (L01-5-08). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: (5.1) và phương sai có trực giác trên ví dụ, điểm dừng có một dòng lý do "triệt tiêu"; nhưng kết quả chính "bảng dừng ở (4.1)" chưa có trực giác trên ví dụ, và α < 1 chưa có cơ chế. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của listing có chỗ dựa trên trang: chọn V lớn nhất từ (4.1) ghi thành bảng (L01-5-01), cập nhật từ (5.1), khởi tạo và dừng từ L01-5-01, mục tiêu 0 khi O kết thúc từ L01-5-03; các góp ý còn lại chỉ là tinh chỉnh. |
