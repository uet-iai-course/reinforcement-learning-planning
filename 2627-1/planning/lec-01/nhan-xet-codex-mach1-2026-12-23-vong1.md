# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 01", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `f037edc` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/1

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Học tăng cường · Bài 01, mạch 1 (Mở đầu), trang L01-1-01 → L01-1-10

## Kể lại như sinh viên

### 1. Ý đồ của phần này

X chơi Tic-tac-toe và muốn chọn nước có xác suất thắng cao nhất. Khó ở hai chỗ: X không biết O chơi thế nào, và thắng thua chỉ biết khi hết ván.

Ở thế cờ p, nếu coi O chọn đều thì cây trò chơi cho mỗi nước một con số: X 1, 4, 6, 9 được 2/3, 1/3, 2/3, 1, nên X 9 tốt nhất. Khi O đổi sang thắng ngay khi được, các con số đổi thành 0, 0, 0, 1. Vậy cây cần biết O, và vì không biết O nên X phải học con số từ các ván đã chơi. Các hệ thống thật như TD-Gammon, DQN, AlphaGo, InstructGPT cũng học từ đánh giá đến sau hành động.

Phần này đi theo thứ tự: bài toán → ví dụ p → cây và giới hạn của nó → ứng dụng → câu hỏi trung tâm.

Những chỗ không kể lại được:
- "Xác suất thắng" tính với O nào? Muốn con số có nghĩa thì O phải chơi theo một cách cố định, có thể ngẫu nhiên. **Không rút ra được từ trang chiếu (L01-1-05).** Đến L01-3-07 mới nói.
- "Các ván đã chơi" do ai sinh ra: X tự chơi hay có sẵn một kho ván? **Không rút ra được từ trang chiếu (L01-1-05).**
- Sinh viên đã học minimax sẽ hỏi: sao không coi O chơi giỏi nhất cho khỏi cần biết O? **Không rút ra được từ trang chiếu (L01-1-08).** Hàng "thắng ngay" ở L01-1-08 chính là O giỏi nhất tại các thế cờ này, nhưng trang không nói vậy. Trang cũng không chỉ ra cái mất đi: X 1 và X 4 cùng bằng 0, trong khi với O chọn đều X 1 thắng gấp đôi X 4.
- Thế cờ p có 3 quân O và 2 quân X mà đến phiên X, tức O đi trước. Trang không nói điều này, nên sinh viên phải đoán (L01-1-06).

### 2. Phương pháp xuất hiện: đọc đường dọa và cây trò chơi

**Đọc đường dọa (L01-1-06).**
- Ý tưởng: với mỗi nước của X, xem X dọa ô nào và O dọa ô nào.
- Cách làm: đặt quân X vào từng ô trống của p. Kẻ các hàng chỉ còn thiếu một quân của X, rồi các hàng chỉ còn thiếu một quân của O.
- Vì sao giải được: X 9 vừa chặn đường dọa của O vừa dọa hai ô 1 và 6. O chỉ chặn được một ô, nên X chắc thắng.
- Giới hạn: chỉ cho kết luận định tính với các nước còn lại.

**Cây trò chơi (L01-1-07).**
- Ý tưởng: liệt kê mọi nước đáp của O, ghi kết quả của từng nhánh, rồi lấy trung bình có trọng số.
- Cách làm:
  1. Từ p, vẽ bốn nhánh cho bốn nước của X.
  2. Dưới mỗi nước của X, vẽ ba nhánh cho ba nước của O, mỗi nhánh xác suất 1/3.
  3. Sau nước của O, X thắng ngay nếu được và ghi 1; O đã thắng thì ghi 0.
  4. Cộng ba kết quả, mỗi kết quả nhân 1/3, được con số của nước X.
  5. So bốn con số. Khung tô ở X 9 cho thấy nước được chọn.
- Vì sao giải được: con số là xác suất thắng sau nước đó, đúng thứ "Đầu ra" ở L01-1-05 đòi.
- Khác phương pháp trước: đọc đường dọa chỉ nói nước nào chắc thắng, còn cây xếp hạng được mọi nước (X 1 hơn X 4). Đổi lại, cây cần biết O chơi thế nào (L01-1-08).

Những chỗ không kể lại được:
- Lá "O chặn ô 6 · 0" dưới X 4: sau O 6, X không thắng ngay được, và quy tắc trên trang chỉ nói "X thắng ngay nếu được". Vì sao lá này bằng 0? **Không rút ra được từ trang chiếu (L01-1-07).** Sinh viên phải tự đi tiếp: chặn ô 9 thì hòa, không chặn thì O thắng.
- "X học con số từ ván đã chơi" (L01-1-08): trang không cho biết vì sao con số học được từ ván, tức con số là trung bình kết quả nên đo được bằng cách chơi nhiều ván. **Không rút ra được từ trang chiếu (L01-1-08).** Học bằng cách nào thì để các mạch sau, đó là chủ ý của tác giả, không phải lỗi.

### 3. Công thức chính

**Kỳ vọng (L01-1-02).** 𝔼[Z] là trung bình các giá trị z, mỗi giá trị nhân với xác suất xảy ra của nó.

**Kỳ vọng toàn phần (L01-1-02).** Chia theo các trường hợp của Y. Trong mỗi trường hợp lấy trung bình của Z, rồi lấy trung bình các kết quả đó theo xác suất của từng trường hợp.

**Dòng thay số ở L01-1-07.** ⅓·1 + ⅓·1 + ⅓·0 = ⅔.
- Mỗi số ⅓ là xác suất O đánh ô đó: O chọn đều giữa ba ô trống.
- Số 1 hoặc 0 là kết quả của nhánh: X thắng hay không.
- Nhãn O 4, O 6, O 9 dưới ngoặc cho biết số hạng thuộc nhánh nào.
- Tổng ⅔ là con số của X 1.

Những chỗ không kể lại được:
- Ở ví dụ này Z là gì và Y là gì. Sinh viên phải tự gán Z là kết quả 1/0 và Y là nước của O. **Không rút ra được từ trang chiếu (L01-1-02, L01-1-07).**
- Vì sao kỳ vọng này chính là "xác suất thắng" mà L01-1-05 đòi. Cần một dòng: kỳ vọng của kết quả 1/0 bằng xác suất kết quả bằng 1. **Không rút ra được từ trang chiếu (L01-1-07).** L01-3-05 mới nói.

---

## Những chỗ cần sửa trước hết

1. **L01-1-07.** Viết rõ "O chọn đều" là giả thiết. Nối từng số hạng với Pr(Y = y) và 𝔼[Z | Y = y]. Cho lá "O chặn ô 6 · 0" một đường tính.
2. **L01-1-08.** Nêu lý do phải học: với O giỏi nhất, X 1 và X 4 cùng bằng 0, mất phân biệt. Nêu thêm: con số là trung bình kết quả nên ước lượng được từ các ván.
3. **L01-1-05.** Nói O chơi theo cách cố định và X tự chơi các ván. Thêm hình cho trang bài toán.

---

## Kiểm trình tự NT-RL-14 cho mạch mở đầu

| Yêu cầu | Trang | Đạt |
|---|---|---|
| Bìa một dòng ≤ 22 âm tiết | L01-1-01 (12 âm tiết) | Đạt |
| Tiên quyết và quy ước | L01-1-02 | Đạt |
| Mục tiêu 3–5 dòng | L01-1-03 (5 dòng) | Đạt |
| Nội dung, mỗi mạch một dòng | L01-1-04 | Đạt |
| Bài toán | L01-1-05 | Đạt; thiếu giả thiết về O (xem dưới) |
| Ví dụ chung, một cách tham số hóa | L01-1-06 → L01-1-08 (thế cờ p, "X a") | Đạt |
| Ứng dụng thực tế có nguồn | L01-1-09 | Đạt |
| Vấn đề trung tâm chỉ có hộp "Câu hỏi:" | L01-1-10 | Đạt (ngoại lệ NT11, không trừ) |

Thứ tự bìa → tiên quyết → mục tiêu → nội dung → bài toán → ví dụ → ứng dụng → vấn đề trung tâm đúng NT-RL-14. Mạch mở đầu không phải mạch thuật toán, nên không đòi trang "Bài tập: …". Mạch vẫn có một "Câu hỏi:" ở L01-1-08.

**Không có chỗ lệch trình tự.** Điểm trừ của "Mạch dẫn dắt" chỉ đến từ hai chỗ chuyển thiếu lý do: L01-1-07 → L01-1-08 và phần "Kết luận" của L01-1-08.

Ràng buộc trang: cả bài đang có đúng 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), bằng trần. Vì vậy mọi đề xuất dưới đây đều sửa trong trang hiện có, không thêm trang.

---

## Góp ý theo trang

### L01-1-01 — Bìa
- Ổn. Một dòng phụ đề, 12 âm tiết.
- Góp ý nhỏ (văn phong): nếu muốn theo luật "tên tiếng Anh trong ngoặc ở lần đầu", có thể thêm "(reinforcement learning)" vào tiêu đề. Hiện tên tiếng Anh xuất hiện lần đầu ở L01-2-07.

### L01-1-02 — Tiên quyết và quy ước
- Hình bàn cờ đánh số, có sẵn X ở ô 4 và O ở ô 9, minh họa đúng dòng "Ký hiệu:". Đây là điểm tốt.
- **Liên kết ví dụ–toán.** Y và Z để trống nghĩa. Không nên thêm chữ ở trang này; nên gán nghĩa tại L01-1-07, nơi công thức được dùng.
- Góp ý nhỏ: "X 4, O 9: đánh ô 4, ô 9" dễ đọc hơn nếu viết "X 4: X đánh ô 4; O 9: O đánh ô 9". Số âm tiết tăng khoảng 4, vẫn dưới trần.

### L01-1-03 — Mục tiêu
- Ổn: 5 dòng, mỗi mục tiêu một động từ đo được.

### L01-1-04 — Nội dung
- **Trực quan hóa / Mạch dẫn dắt.** Sơ đồ và danh sách nói cùng một điều. Các mũi tên không nói vì sao mạch sau cần đến, nên sơ đồ chưa mang mạch lý do.
- **Đề xuất (không tốn âm tiết vì mỗi nhãn ≤ 5 âm tiết):** ghi lên mỗi mũi tên cái thiếu mà mạch kế tiếp lấp. Các nhãn lấy từ câu mở của từng mạch:
  - 1→2: "ghi ván thành dữ liệu"
  - 2→3: "kết quả đến trễ"
  - 3→4: "cần số trước khi đi"
  - 4→5: "không biết O"
  - 5→6: "bỏ sót nước tốt"
- Đổi nhãn khối 1 thành "Mở đầu: bài toán" cho khớp dòng 1 của danh sách.

### L01-1-05 — Bài toán
- **Ý đồ của mạch.** "Không biết O" có thể hiểu là không biết O là ai. Trang không nói O chơi theo một cách cố định, nên "xác suất thắng" chưa có nghĩa rõ. "Các ván đã chơi" cũng không nói ai chơi, trong khi điểm khác biệt của Học tăng cường là X tự sinh dữ liệu.
- **Trực quan hóa.** Trang định nghĩa bài toán chỉ có chữ.
- **Đề xuất hình: "Một ván đi tới thế cờ p".** Dải 6 bàn cờ nhỏ nối bằng mũi tên:
  - trống → O 2 → X 5 → O 8 → X 3 → O 7, bàn cuối là thế cờ p, khung đậm.
  - Nước X màu cam, nước O màu xanh, như ở L01-1-06.
  - Thứ tự này hợp lệ và không bên nào bỏ lỡ nước thắng: X 3 dọa ô 7, O 7 chặn và tạo đường dọa ô 9.
  - Sau p là một bàn mờ có dấu "?".
  - Nhãn (mỗi nhãn ≤ 5 âm tiết): "O đi trước", "thế cờ p", "hết ván mới biết".

  Hình này làm ba việc: minh họa "thắng thua chỉ biết khi hết ván", giải thích vì sao p có 3 quân O, và dẫn thẳng sang L01-1-06. Hình từ bàn trống nên không trùng các hình "từ p" ở L01-2-01 và L01-3-01.
- **Chữ đề xuất** (trang có hình, khoảng 27 âm tiết, dưới trần 30):
  - "Đầu vào: luật, các ván X tự chơi; O chơi theo cách cố định, X không biết."
  - "Đầu ra: cách chọn nước có xác suất thắng cao nhất."
  - Bỏ dòng "Bàn 3×3, ba quân thẳng hàng thì thắng"; luật này hình và tiêu đề đã gánh. Bỏ dòng "thắng thua chỉ biết khi hết ván"; nhãn hình đã nói.

### L01-1-06 — Thế cờ p và bốn nước
- Trang tốt. Các đường dọa nét đứt và hai dòng nhãn "X dọa / O dọa" dưới mỗi bàn cho đọc thế cờ mà không cần lời giảng. Câu cuối nói đúng lý do X 9 thắng chắc.
- Chỗ phải đoán "O đi trước" được giải quyết bằng hình đề xuất ở L01-1-05.
- Khoảng 26 âm tiết, dưới trần 30. Không thêm chữ.

### L01-1-07 — Cây trò chơi
- **Liên kết ví dụ–toán.**
  - "O chọn đều" xuất hiện như một sự thật, không phải giả thiết. Trong khi đó L01-1-08 lại đổi chính giả thiết này.
  - Số hạng ⅓ và 1/0 không được nối với Pr(Y = y) và 𝔼[Z | Y = y] của L01-1-02.
  - Kết quả ⅔ không được gọi là xác suất thắng.
- **Hiểu trực quan thuật toán.** Lá "O chặn ô 6 · 0" là con số không có đường tính.
- **Đề xuất chữ bên phải** (khoảng 30 âm tiết):
  - "Giả thiết: O chọn đều; X thắng ngay nếu được." (nhãn có trong danh sách được phép)
  - "Sau X 1, kỳ vọng toàn phần theo nước O:"
  - Công thức giữ ngoặc O 4, O 6, O 9. Tô hai màu: các số ⅓ một màu, các số 1/0 một màu. Ghi dưới vế phải: "= ⅔ = Pr(X thắng)", đặt trong công thức hiển thị nên không tính âm tiết.
  - Dòng chú: "(1) xác suất nước O · (2) kết quả: thắng 1, không 0".
  - Bỏ dòng "Sau X 1, 4, 6, 9: ⅔, ⅓, ⅔, 1" vì các con số này đã in dưới từng nút X trong hình. Bỏ dòng này lấy chỗ cho dòng giả thiết và dòng chú.
- **Sửa nhãn lá trong hình:** "O 6 · X hết đường thắng · 0". Nhãn có 7 âm tiết nên tính đủ; vẫn trong trần nhờ đã bỏ dòng trùng.

### L01-1-08 — Cây trò chơi cần biết cách chơi của O
- Câu hỏi hay: cùng cây, đổi cách chơi của O thì con số đổi. Tô đậm cột X 9 giúp đọc nhanh.
- **Mạch dẫn dắt / Ý đồ của mạch.** "Kết luận: không biết O, X học con số từ ván đã chơi" nhảy một bước, vì hai lẽ:
  - Ở cả hai hàng X 9 vẫn tốt nhất. Sinh viên có thể nghĩ biết O hay không cũng chọn như nhau.
  - Sinh viên đã học minimax sẽ đề nghị coi O giỏi nhất. Hàng "thắng ngay" chính là O giỏi nhất ở đây, và nó cho thấy cái mất: X 1 ngang X 4 (cùng 0), trong khi với O chọn đều X 1 gấp đôi X 4. Đây là lý do học theo đúng đối thủ, nhưng trang chưa nói ra.
- **Từ lý thuyết đến thuật toán.** Chưa nói vì sao học được từ ván: con số là trung bình kết quả.
- **Đề xuất** (giữ khoảng 40 âm tiết bằng cách rút gọn câu hỏi):
  - "Câu hỏi: O thắng ngay khi được, bốn xác suất là bao nhiêu?"
  - Bảng giữ nguyên. Đổi nhãn hàng hai thành "thắng ngay (giỏi nhất)". Tô nền hai ô X 1, X 4 ở cả hai hàng.
  - "Kết luận: coi O giỏi nhất thì X 1 ngang X 4; con số là trung bình kết quả, X ước lượng từ các ván."
- **Cách khác, trực quan hơn:** thay bảng bằng hình thu nhỏ của chính cây L01-1-07. Trọng số nhánh O đổi thành 0, 0, 1 (dồn về O 9) dưới X 1, X 4, X 6; các nhánh trọng số 0 làm mờ; số dưới nút X thành 0, 0, 0, 1. Sinh viên thấy cùng một cây với trọng số khác. Khi đó trang thành trang có hình, trần 30, nên phần kết luận phải gọn hơn.

### L01-1-09 — Ứng dụng
- Đạt yêu cầu "có nguồn".
- **Mạch dẫn dắt / Liên kết ví dụ–toán.** Tiêu đề nói "đánh giá đến sau hành động", nhưng bảng không có cột hành động và không nói đánh giá đến khi nào. Ví dụ, dòng DQN chỉ ghi "điểm số", không cho thấy độ trễ. Vì vậy sinh viên chưa nối được bốn hệ thống với cấu trúc "X chọn nước, kết quả cuối ván".
- **Đề xuất:** đổi cột "Bài toán" thành "Hành động" và cột "Đánh giá" thành "Đánh giá, đến khi". Ví dụ:

  | Hệ thống | Hành động | Đánh giá, đến khi |
  |---|---|---|
  | TD-Gammon | nước backgammon | thắng thua, hết ván |
  | DQN | nút điều khiển Atari | điểm, sau nhiều khung hình |
  | AlphaGo | nước cờ vây | thắng thua, hết ván |
  | InstructGPT | câu trả lời | điểm chấm, hết câu |

  Đổi cột chứ không thêm cột, nên số âm tiết gần như giữ nguyên.

### L01-1-10 — Vấn đề trung tâm
- Đúng NT11: chỉ có hộp "Câu hỏi:". Câu hỏi khớp đúng hai khó khăn đã nêu ở L01-1-05 và L01-1-08. Không góp ý.

### Văn phong (góp ý nhỏ)
- "Cây trò chơi" ở lần đầu (L01-1-07) nên kèm "(game tree)".
- "Kỳ vọng toàn phần" (L01-1-02) có thể kèm "(law of total expectation)".

---

## Câu hỏi cho tác giả

Các câu dưới đây không tính vào điểm.

1. Thế cờ p có nước X 9 chắc thắng, nên nước tốt nhất không đổi theo O; chỉ các con số đổi. Muốn cho thấy chính lựa chọn đổi theo O thì cần một thế cờ thứ hai có tính tay. TB25 không cho thêm ví dụ thứ hai tính tay đầy đủ, chỉ cho một dòng kết quả. Tác giả có muốn thêm một dòng kết quả như vậy không, chẳng hạn ở thế cờ nào đó: "O chọn đều: nước a tốt nhất; O giỏi nhất: nước b tốt nhất"?
2. "Tic-tac-toe" và "backgammon" là tên trò chơi tiếng Anh, chưa có tên Việt trong ngoặc. Tác giả coi đây là tên riêng được giữ nguyên, hay muốn ghi "cờ ca-rô 3×3 (Tic-tac-toe)" ở L01-1-05?
3. Trang "Tiên quyết" chỉ nhắc kiến thức (kỳ vọng, học có giám sát), không nêu học phần tiên quyết (xác suất, lập trình). Đây có phải chủ ý không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần học (cây cần biết O, L01-1-08), nhưng "O chơi cố định", "X tự chơi" (L01-1-05) và "vì sao không coi O giỏi nhất" (L01-1-08) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đọc đường dọa và cây trò chơi kể lại được bằng lời và có lý do, còn lá "O chặn ô 6 · 0" ở L01-1-07 không có đường tính. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự đúng NT-RL-14, không lệch; còn chuyển L01-1-07 → L01-1-08 dựa vào giả thiết "O chọn đều" chưa nói rõ và "Kết luận" L01-1-08 nhảy tới "học từ ván" thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: hình đường dọa (L01-1-06) và cây (L01-1-07) mang ý chính, nhưng trang bài toán L01-1-05 chỉ có chữ, và L01-1-04 có mũi tên không mang lý do chuyển mạch. |
| Liên kết ví dụ–toán | 8 | Mốc 8: dòng thay số ⅓·1 + ⅓·1 + ⅓·0 nối được với nhánh cây, nhưng Z, Y và "kỳ vọng của kết quả 1/0 là xác suất thắng" chưa có trên trang (L01-1-02, L01-1-07). |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9: giá trị bốn nước có cả trực giác (đường dọa) lẫn dòng tính (cây), "cây cần biết O" có bảng làm chứng; chỉ còn một lá thiếu đường tính. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: cây gắn rõ với kỳ vọng toàn phần, nhưng bước "X học con số từ ván" chưa gắn với tính chất "con số là trung bình kết quả" (L01-1-08). |
