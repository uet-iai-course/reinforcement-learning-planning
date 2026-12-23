# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thăm dò bằng nước $\varepsilon$-tham lam", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 12 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thăm dò bằng nước $\varepsilon$-tham lam" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/6

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo góp ý mạch 6: «Thăm dò bằng nước ε-tham lam» (L01-6-00 → L01-6-11)

Tôi đã đọc 12 ảnh trang trong `trang/`, đối chiếu công thức với `mach.md` và kiểm những gì đã dạy ở các mạch trước qua `cac-mach-khac.md`. Theo `cac-mach-khac.md`, cả bài hiện có đúng 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), tức đã chạm trần. Vì vậy mọi đề xuất dưới đây chỉ thay nội dung trên các trang đang có, không thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 5, X học bảng giá trị V bằng sai phân thời gian nhưng luôn đi nước tham lam. Sau hai ván từ thế cờ p, ô 4 có V cao nhất (0,75) nên cứ được chọn lại. Ô 9 chưa được đi lần nào nên V vẫn là 0,5, mà V(s̃₉) chỉ đổi khi X đi ô 9. Trên biểu đồ, đường xanh cho thấy ô 9 thật ra là nước thắng chắc, nên X có thể bỏ lỡ nước tốt nhất. Vì vậy mạch này thêm thăm dò, tức thỉnh thoảng đi một nước không tham lam để lấy dữ liệu. Cách làm cụ thể là nước ε-tham lam. Đi kèm là một sửa đổi ở phép cập nhật: không lấy mục tiêu từ nước thăm dò. Phần chạy tay cho thấy ô 9 tăng lên 0,75, và mạch kết thúc bằng bốn giả thiết để V tới xác suất thắng tối ưu.

- **Không rút ra được từ trang chiếu (L01-6-00, L01-6-01):** vì sao ô 9 có thể bị bỏ qua **mãi**. Trang chỉ ghi "X đánh ô 9 chỉ khi 0,5 lớn hơn hẳn ba ô kia". Trang không nói vì sao điều đó có thể không bao giờ xảy ra: chỉ cần V(s̃₆) học gần tới giá trị thật 2/3 (lớn hơn 0,5) là ô 9 không còn được thử. Các con số 2/3, 1/3, 2/3, 1 của đường xanh cũng không ghi trên hình, nên sinh viên phải tự nhớ từ mạch 4.

### 2. Các phương pháp và thuật toán

**a) Nước ε-tham lam (L01-6-03)**

- **Ý tưởng:** phần lớn thời gian X đi nước tham lam, thỉnh thoảng X rút đều một ô trống.
- **Các bước:** X tìm nước có V lớn nhất. Với xác suất 1 − ε, X đi nước đó. Phần còn lại, X chọn đều một ô trống bất kỳ, có thể trùng nước tham lam.
- **Vì sao giải được vấn đề:** nước nào cũng có xác suất dương, nên ô 9 sớm muộn sẽ được đi và V(s̃₉) được cập nhật.
- **Khác mạch 5:** mạch 5 chọn theo một quy tắc tất định (V lớn nhất, hòa thì lấy ô nhỏ nhất). Ở đây việc chọn nước là ngẫu nhiên, và ε = 0 cho lại đúng cách chọn cũ.
- **Chỗ dễ hiểu sai (L01-6-03):** hình gọi cả bốn ô của nhánh chia đều là "thăm dò: chọn đều", kể cả ô 4. Theo định nghĩa ở L01-6-02 và dòng `thăm dò ← V(s̃) < V(s̃*)` trong listing thì đi ô 4 không phải nước thăm dò. Nhìn hình, sinh viên sẽ nói "xác suất thăm dò là 0,2", trong khi xác suất đi nước thăm dò thật là 3 × 0,05 = 0,15.

**b) Học giá trị với nước ε-tham lam (L01-6-05)**

- **Ý tưởng:** giữ nguyên thuật toán ở mạch 5, chỉ đổi cách chọn nước. Thế cờ trước chỉ được cập nhật khi nước vừa đi là nước tham lam.
- **Các bước, kể bằng lời:**
  1. Chọn nước theo ε-tham lam và ghi lại nước đó có phải thăm dò không.
  2. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời giá trị thế cờ trước về giá trị thế cờ vừa chọn.
  3. Nếu X vừa kết thúc ván thì dừng.
  4. O đi. Nếu O kết thúc ván, dời giá trị thế cờ vừa chọn về 0 rồi dừng.
  5. Ghi thế cờ vừa chọn làm thế cờ trước, kể cả khi nó đến từ nước thăm dò.
- **Vì sao bỏ cập nhật sau nước thăm dò (L01-6-04):** mục tiêu V(s̃′) phải ước lượng ván khi X chơi tốt nhất. Ở q, X chơi tốt nhất thì thắng, nên nước X 9 thăm dò không đại diện cho giá trị của s̃₄.
- **Khác mạch 5:** có hai dòng được tô và một hàm con mới. Chọn ε = 0 thì thu lại thuật toán cũ.
- **Không rút ra được từ trang chiếu:**
  - **L01-6-04, L01-6-05 (dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò`):** vì sao thế cờ sau nước thăm dò vẫn được nhớ và vẫn được học. Hình có nhãn "vẫn học" nhưng không có lý do. Lý do còn thiếu là: nước thăm dò làm hỏng mục tiêu của thế cờ trước nó, còn giá trị của chính thế cờ sau nước thăm dò vẫn học đúng được.
  - **L01-6-05:** "Thuật toán 01.20" là thuật toán nào. Trang thuật toán ở mạch 5 (L01-5-05) không ghi số 01.20 trên mặt trang.
  - **L01-6-06:** lượt chạy tay không đi qua nhánh **bỏ** cập nhật. Nước thăm dò xảy ra ở nước đầu tiên, lúc chưa có thế cờ trước, nên điều kiện "và không thăm dò" chưa bao giờ quyết định kết quả. Sinh viên chỉ thấy nhánh bỏ cập nhật ở hình L01-6-04 và ở bài tổng hợp.
  - **L01-6-06:** "ô 9 ngang ô 4" rồi sao nữa. Trang không nói rằng khi hòa thì luật phá hòa vẫn chọn ô 4, nên ô 9 cần thêm một lần rơi vào nhánh ε nữa.
  - **L01-6-07:** "bước học giảm thích hợp" nghĩa là gì. Listing và lượt chạy tay đều dùng α = 0,5 cố định, nên sinh viên không biết bảo đảm hội tụ có áp dụng cho thuật toán vừa chạy hay không. Trang cũng không cho biết vì sao bốn giả thiết đủ để hội tụ (không có ý tưởng chứng minh).

### 3. Các công thức chính

- **Pr(a\*) = 1 − ε + ε/|𝒜(s)|** (L01-6-03):
  - Số hạng (1), 1 − ε, là xác suất rơi vào nhánh tham lam, khi đó chắc chắn đi a\*.
  - Số hạng (2), ε/|𝒜(s)|, là phần ε chia đều cho mọi ô trống. Nó được cộng vào cả a\* vì phép rút đều có thể trúng chính a\*.
  - Mọi nước khác chỉ nhận phần (2).
  - Thay số ở p với ε = 0,2: 0,8 + 0,05 = 0,85 cho ô 4, và 0,05 cho mỗi ô còn lại.
  - Kể được từ trang, nhưng có hai chỗ hở. Thứ nhất, a\* không được nhắc lại là "nước tham lam (ô 4)". Thứ hai, nhãn "thăm dò" trên hình mâu thuẫn với định nghĩa (xem mục 2a).
- **Dấu hiệu thăm dò `V(s̃) < V(s̃*)`** (L01-6-05): một nước là thăm dò khi giá trị của nó thấp hơn hẳn giá trị lớn nhất. Ví dụ trên trang: 0,5 < 0,75 (L01-6-06). Hệ quả "nước bằng giá trị lớn nhất thì không tính là thăm dò" không được nói ra, dù ngay sau lượt chạy tay ô 9 đã ngang ô 4.
- **Phép cập nhật (5.1) có điều kiện** (L01-6-06): cũ + bước học × (mục tiêu − cũ). Thay số: 0,5 + 0,5 (1 − 0,5) = 0,75. Mục tiêu 1 là giá trị của nước thắng X 6, một nước tham lam nên được dùng. Phép tính bị bỏ khi mục tiêu đến từ nước thăm dò thì không có dòng thay số nào ở phần lý thuyết (L01-6-04). Dòng này chỉ có ở lời giải L01-6-11 (c), dạng 0,75 → 0,625.
- **0,1/4 = 0,025** (L01-6-08): kể được từ trang. Riêng ký hiệu "(1 : 0,025)" lạ, nên viết 1/0,025 = 40.

---

## Góp ý theo trang

### L01-6-00 (trang tiêu đề mạch)
- Trang có dòng dẫn "Luôn chọn nước có giá trị lớn nhất…", trái quy định NT-RL-18 (trang tiêu đề không có dòng dẫn). Nên bỏ dòng này; ý của nó đã do L01-6-01 gánh.
- Dòng từ khóa có "thăm dò" và "nước thăm dò" gần trùng nhau, và còn thiếu hai kiến thức chính của mạch. Đề xuất: `khai thác và thăm dò · nước ε-tham lam · bỏ cập nhật sau nước thăm dò · bốn giả thiết hội tụ`.

### L01-6-01 (giới hạn của nước luôn tham lam): trang mở tốt, cần thêm số và lý do cho chữ "mãi"
- Ghi số ngay trên bốn vạch xanh: 2/3, 1/3, 2/3, 1. Bổ sung nhãn chú giải "thắng khi chơi tốt nhất, O chọn đều". Khi đó hình tự nói được rằng nước tham lam đang bám vào ô 4, ô **thật ra kém nhất** (thật 1/3), còn ô 9 thắng chắc lại chưa được đi ván nào.
- Thay dòng "X đánh ô 9 chỉ khi 0,5 lớn hơn hẳn ba ô kia." bằng: "Ô 9 chỉ được thử khi ba ô kia cùng dưới 0,5; ô 6 thật 2/3 nên có thể không bao giờ." Câu này cho sinh viên lý do của chữ "mãi" mà không cần giảng viên.

### L01-6-02 (khai thác và thăm dò): trang toàn chữ, ví dụ dễ gây nhầm
- "Thăm dò có thể thua (ô 1)" dễ hiểu sai. Ở ván 1, ô 1 được đi vì luật phá hòa, tức là một nước tham lam, không phải thăm dò. Nên đổi ví dụ thành hai mặt của cùng một nước ô 9: "ván này, theo V ô 9 kém ô 4 (0,5 < 0,75); về lâu, chỉ đi ô 9 mới biết ô 9 thắng chắc."
- Định nghĩa "Thăm dò: đi nước thăm dò, có V dưới mức lớn nhất" gần như vòng quanh. Nên tách thành: "Nước thăm dò: nước có V dưới mức lớn nhất. Thăm dò: đi nước thăm dò."
- **Hình đề xuất**, hai ô cạnh nhau, cùng xuất phát từ thế cờ p:
  - Ô trái, "khai thác: X 4": cột ô 4 được tinh chỉnh, cột ô 9 vẫn 0,5 với nhãn "0 ván".
  - Ô phải, "thăm dò: X 9": cột ô 9 có mũi tên "được cập nhật", kèm nhãn "ván này rủi ro theo V".
  - Để trang có hình không vượt trần 30 âm tiết, bỏ dòng "Trực quan." vì hình đã mang ý đó.

### L01-6-03 (nước ε-tham lam): sửa nhãn hình
- Đổi nhãn "thăm dò: chọn đều" thành **"nhánh ε: chọn đều, mỗi ô 0,05"**. Đây cũng là chữ L01-6-06 đang dùng ("nhánh ε").
- Thêm một ngoặc dưới ba ô 1, 6, 9 với nhãn "nước thăm dò: 0,15", để thấy rõ nhánh ε khác với nước thăm dò.
- Thêm vào dòng định nghĩa "a\*: nước tham lam (ở p: ô 4)", vì a\* chưa được nhắc lại trên trang.
- Tùy chọn: một dòng thay số "1 − 0,2 + 0,2/4 = 0,85" đặt cạnh số hạng (1) và (2). Hình đã có 0,8 và 0,05 nên đây chỉ là tinh chỉnh.

### L01-6-04 (nước thăm dò không làm mục tiêu): thêm số, thêm lý do của "vẫn học"
- Ghi giá trị lên hình: dưới "sau X 4" ghi V = 0,75, dưới "sau X 6" ghi 1, dưới "sau X 9" ghi 0,5. Trên mũi tên bị gạch "không dời", ghi "mục tiêu 0,5, đúng ra 1". Như vậy ý tưởng có số cụ thể mà chưa lộ phép tính 0,625 của bài tập L01-6-10 (c).
- Thay "Từ q, X chơi tốt nhất thì thắng." (ý này đã nằm trên hình qua nhánh "X 6, tham lam → thắng ngay") bằng lý do của "vẫn học": "Sau X 9 vẫn học: mục tiêu của nó đến từ nước O, không từ lựa chọn của X." Đây là lý do của dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò` ở listing.

### L01-6-05 (thuật toán)
- Thay "Thuật toán 01.23 giống Thuật toán 01.20, trừ các dòng tô." bằng "Giống thuật toán học giá trị thế cờ ở mạch 5, trừ các dòng tô." Số 01.20 không có trên mặt trang của mạch 5.
- Chỗ chữ tiết kiệm được nên dùng cho một dòng **Lưu ý:** về cài đặt (xem mục kiểm trình tự), ví dụ: "so sánh bằng < chặt: nước hòa với s̃\* không là thăm dò; kiểm: ε = 0 cho lại 0,25 rồi 0,75."

### L01-6-06 (chạy tay): cho lượt chạy đi qua nhánh bỏ cập nhật
- Thêm một lượt bấm ở bước 3: "Nếu nhánh ε chọn X 4 | 0,5 < 1: thăm dò, **bỏ** cập nhật s̃₉, giữ 0,5". Nước X 4 ở thế cờ (sau X 9, O 1) không thắng, khởi tạo 0,5, nên đúng là nước thăm dò. Với dòng này, cả hai dòng được tô của listing đều được chạy trên trang.
- Đổi "Diễn giải: ô 9 ngang ô 4." thành "Diễn giải: ô 9 ngang ô 4; phá hòa vẫn chọn ô 4, ô 9 cần thêm một lần nhánh ε." Nếu cần chỗ, có thể chuyển câu "Ô 9 được 1: thành tham lam" từ L01-6-07 sang đây.
- Ghi rõ ở dòng tham số: "α = 0,5 cố định, chỉ để tính tay". Câu này nối sang giả thiết "bước học giảm" ở L01-6-07.
- Ở dòng đầu, có thể ghi "nhánh ε (0,2), rút đều trúng ô 9 (0,05)" để nối với hình L01-6-03.

### L01-6-07 (hội tụ): cho bảng mang cả trực giác lẫn ý tưởng chứng minh
- Bảng hiện chỉ có cột "Nếu thiếu". Trong khi đó, Tổng kết (L01-7-03) lại dùng các cụm "thử mọi nước", "lấy trung bình", "mục tiêu tham lam", những cụm chưa từng xuất hiện ở mạch 6.
- Đề xuất bảng ba cột **Giả thiết | Vai trò | Nếu thiếu**, ô ngắn:

  | Giả thiết | Vai trò | Nếu thiếu |
  |---|---|---|
  | O cố định | đích đứng yên | đích đổi |
  | ε > 0 | thử mọi nước | sót ô 9 |
  | α giảm thích hợp | lấy trung bình | dao động |
  | bỏ sau thăm dò | mục tiêu tham lam | lệch về thăm dò |

  Cột giữa đọc theo hàng dọc chính là ý tưởng chứng minh.
- Để giữ trần 50 âm tiết: rút dòng bảo đảm thành "Bảo đảm: V tới xác suất thắng tối ưu.", và chuyển "Ô 9 được 1…" sang L01-6-06.
- Nên có một chữ cụ thể cho "giảm thích hợp", ví dụ "α = 1/(số lần cập nhật thế cờ đó)". Câu ở L01-6-06 giúp sinh viên biết lượt chạy tay chưa thỏa giả thiết này.

### L01-6-08 (câu hỏi)
- Thay dòng "Trung bình 40 lần qua p (1 : 0,025) mới thử ô 9." bằng một hình nhỏ: dải 40 ô nhỏ nối nhau, mỗi ô là một lần qua p, ô cuối được tô với nhãn "trung bình lần thử ô 9 đầu tiên: 1/0,025 = 40". Hình thay được chữ nên không vượt trần.

### L01-6-09 (bài tập 01.18)
- "khi bỏ qua" nên viết thành "khi bỏ cập nhật sau nước thăm dò".
- "nên học bộ nào" nên viết thành "nên học bảng V nào". Từ "bộ" chưa được định nghĩa ở đâu trên mặt trang.

### L01-6-10 và L01-6-11 (bài tổng hợp)
- Đúng số và đủ bước. Riêng "thế cờ đầu" là một thế cờ sau nước đi (đến phiên O), nên đặt nhãn hình là "thế cờ đầu (sau nước X)" cho khớp với bảng V.

---

## Kiểm trình tự (NT-RL-14) — mạch cải tiến trong bài khái niệm

| Bước theo luật | Trang | Đánh giá |
|---|---|---|
| Mở bằng giới hạn cụ thể của thuật toán trước | L01-6-01 | Có, tốt; thiếu lý do của "mãi" |
| Ý tưởng kèm một cập nhật tính tay | L01-6-02–04 | L01-6-03 có tính xác suất; **ý tưởng bỏ cập nhật (L01-6-04) không có số** |
| Listing đủ bước, chia hàm con, tô dòng đổi | L01-6-05 | Có; tham chiếu "01.20" không có trên mặt trang |
| Chạy tay hiện dần ngay sau listing | L01-6-06 | Có; **không đi qua nhánh bỏ cập nhật** |
| Điểm cài đặt (bài khái niệm có trang "Cài đặt") | — | **Thiếu**; không có cả một dòng "Lưu ý:" |
| Đánh giá | L01-6-07 | Có điều kiện hội tụ; thiếu ý tưởng chứng minh và chi phí. Tổng kết ghi giới hạn "bảng quá lớn" nhưng mạch 6 chưa chuẩn bị ý này |
| "Câu hỏi:" | L01-6-08 | Có |
| "Bài tập: …" cuối mạch, bài tổng hợp có lời giải | L01-6-09, 6-10, 6-11 | Có, đúng chỗ |
| Trang tiêu đề không có dòng dẫn (NT-RL-18) | L01-6-00 | **Lệch** |
| Thứ tự trong mạch khái niệm (vấn đề → trực giác → ví dụ → phát biểu) | L01-6-02, 6-03 | L01-6-03 đặt định nghĩa trước ví dụ; lệch nhẹ, chấp nhận được |

Các chỗ lệch được tính là điểm trừ của **Mạch dẫn dắt**, kê ở mục dưới.

---

## Các điểm trừ

- **Ý đồ của mạch**
  - L01-6-01: lý do của chữ "mãi" và giá trị thật của các vạch xanh phải dựa vào mạch 4. Sửa: ghi số trên vạch xanh và thay câu thứ hai như đã đề xuất.
- **Hiểu trực quan thuật toán**
  - L01-6-04, L01-6-05: dòng "cả sau nước thăm dò" không có lý do trên mặt trang. Sửa: câu "vẫn học" ở L01-6-04.
  - L01-6-06: lượt chạy tay không đi qua nhánh bỏ cập nhật, và không nói chuyện gì xảy ra khi ô 9 hòa với ô 4. Sửa: thêm lượt bấm cho nhánh bỏ cập nhật và sửa "Diễn giải".
- **Mạch dẫn dắt**
  - L01-6-00 còn dòng dẫn (NT-RL-18).
  - L01-6-04: ý tưởng không có cập nhật tính bằng số.
  - Thiếu điểm cài đặt. Sửa: một dòng "Lưu ý:" trên L01-6-05.
  - L01-6-05 tham chiếu "Thuật toán 01.20", không có trên mặt trang mạch 5.
  - L01-6-06 không chạy qua nhánh bỏ cập nhật, một dòng then chốt của listing.
- **Trực quan hóa**
  - L01-6-02: so sánh khai thác và thăm dò viết bằng chữ.
  - L01-6-03: nhãn "thăm dò" trên hình mâu thuẫn với định nghĩa.
  - L01-6-04: hình không có giá trị V nên không đọc được vì sao bỏ cập nhật.
  - L01-6-06: quá trình chạy tay chỉ có bảng.
- **Liên kết ví dụ–toán**
  - L01-6-03: nhãn hình làm sai nghĩa số hạng (2).
  - L01-6-04: mục tiêu bị bỏ không có số.
  - L01-6-01: vạch "thắng khi chơi tốt nhất" không ghi số.
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: kết quả hội tụ không có ý tưởng chứng minh. Sửa: thêm cột "Vai trò".
  - L01-6-07: giả thiết "α giảm" chưa được đối chiếu với α = 0,5 cố định dùng khi chạy tay.
  - L01-6-04: lý do bỏ cập nhật chỉ có trực giác bằng chữ.
- **Từ lý thuyết đến thuật toán**
  - L01-6-05: dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò` không gắn với một tính chất nào đã nêu.

---

## Câu hỏi cho tác giả

1. **Trang "Cài đặt" cho mạch 6.** Luật nói bài khái niệm có thêm một trang "Cài đặt", nhưng cũng nói cải tiến chỉ cần đi vòng rút gọn. Cả bài đang đúng 72 trang, nên thêm trang thì phải gộp một trang khác. Tôi chưa thấy cặp trang nào gộp được mà không trái luật "≤ 1 phần tử mới" hay luật trần âm tiết. Thầy/cô muốn mạch 6 có trang "Cài đặt" riêng (khi đó cần quyết định bỏ trang nào), hay chấp nhận một dòng "Lưu ý:" trên L01-6-05? Tôi không trừ điểm cho việc thiếu trang riêng, chỉ trừ cho việc thiếu hẳn điểm cài đặt.
2. **Đặt số liệu vào L01-6-04.** Nếu đặt dòng "0,75 → 0,625" ở L01-6-04 để ý tưởng có một cập nhật tính tay, câu (c) của bài tổng hợp L01-6-10 sẽ lộ đáp án. Đề xuất của tôi chỉ ghi hai mục tiêu (0,5 và 1) trên hình. Thầy/cô có đồng ý mức này là đủ cho yêu cầu "ý tưởng kèm một cập nhật tính tay" không?
3. **Dòng dẫn trên trang tiêu đề.** Mọi trang tiêu đề mạch trong bài (L01-2-00 … L01-7-00) đều còn dòng dẫn, có lẽ vì bài soạn trước NT-RL-18. Thầy/cô muốn sửa đồng loạt cả bài, hay chỉ sửa mạch này?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L01-6-01 cho thấy vì sao cần thăm dò, nhưng chữ "mãi" và giá trị thật của các vạch xanh phải lấy từ mạch 4. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được ý tưởng và các bước; riêng lý do của dòng "nhớ cả sau nước thăm dò" không có trên trang, và lượt chạy tay L01-6-06 không đi qua nhánh bỏ cập nhật. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự giới hạn → ý tưởng → listing → chạy tay → hội tụ → câu hỏi → bài tập đúng; còn lệch ở dòng dẫn L01-6-00, ý tưởng L01-6-04 không có số, thiếu điểm cài đặt, tham chiếu "01.20". |
| Trực quan hóa | 8 | Mốc 8: hình ở L01-6-01, 6-03, 6-04 mang ý chính; L01-6-02 và lượt chạy tay vẫn viết bằng chữ, nhãn hình L01-6-03 lệch định nghĩa. |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức ε-tham lam và phép cập nhật có dòng thay số; mục tiêu bị bỏ ở L01-6-04 chưa có số, nhãn "thăm dò" làm sai nghĩa số hạng (2). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: hội tụ có trực giác qua cột "Nếu thiếu" nhưng không có ý tưởng chứng minh; quy tắc bỏ cập nhật chỉ có trực giác bằng chữ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: hàm chọn nước gắn với L01-6-03, dấu hiệu thăm dò với L01-6-02, điều kiện bỏ với L01-6-04; dòng nhớ thế cờ sau nước thăm dò không gắn với tính chất nào. |
