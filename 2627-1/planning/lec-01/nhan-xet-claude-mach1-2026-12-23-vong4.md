# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 01", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-g.html` tại `6725f8a` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-23-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-g.html#/1

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).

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
# Nhận xét bản đã sửa: Học tăng cường · Bài 01, mạch 1 (Mở đầu), L01-1-01 → L01-1-10

## Kể lại như sinh viên

### 1. Ý đồ của phần này

X chơi Tic-tac-toe với O. O đi trước và chơi theo một cách cố định mà X không biết. Thắng hay thua chỉ biết khi hết ván. X cần cách chọn nước có xác suất thắng cao nhất (L01-1-05).

Mạch đi như sau:
1. Một thế cờ cụ thể p, nơi X có bốn nước để so (L01-1-05).
2. Đọc đường dọa thì thấy X 9 chắc thắng. Ba nước còn lại "tùy nước của O: cần trung bình theo O" (L01-1-06).
3. Cây trò chơi, với giả thiết O chọn đều, cho mỗi nước một con số. Con số đó là xác suất thắng, tính bằng kỳ vọng toàn phần (L01-1-07).
4. Đổi cách chơi của O thì bốn con số đổi theo. Vì vậy X phải ước lượng chúng từ các ván (L01-1-08).
5. Bốn hệ thống thật cũng học từ đánh giá đến sau (L01-1-09).
6. Câu hỏi trung tâm: không biết O, hết ván mới biết kết quả, X học chọn nước tốt thế nào (L01-1-10).

Chỗ sinh viên chưa kể lại trọn được:
- **Ván cho X con số bằng cách nào.** Chuỗi lý do nay đã có trên trang: con số là trung bình theo O (L01-1-06), con số đổi theo O (L01-1-08), X chỉ có các ván (L01-1-10). Nhưng mắt xích cuối, "lấy trung bình kết quả nhiều ván đánh với O thật thì xấp xỉ con số đó", không có trên trang nào. Chữ "ước lượng" ở Kết luận của L01-1-08 không nói ước lượng bằng gì. **Không rút ra được trọn từ trang chiếu (L01-1-08).** Chỗ hổng hẹp hơn lần trước nhiều.
- **Mỗi hệ thống nhận đánh giá muộn đến đâu.** Hàng TD-Gammon và AlphaGo ghi "thắng, thua", nên tự suy ra được là cuối ván. Hàng InstructGPT ghi "cả câu trả lời", nên suy ra được là sau cả câu. Hàng DQN chỉ ghi "điểm số", không thấy gì về độ trễ. Bảng không có thành phần nào chỉ ra "đến sau hành động" như tiêu đề nói. **Không rút ra được từ trang chiếu (L01-1-09).**
- **"Ván tự chơi" ở L01-1-05.** Sinh viên có thể đọc thành "tự chơi với chính mình" (self-play). Chữ này lại đứng gần TD-Gammon ở L01-1-09, hệ thống nổi tiếng vì tự chơi. Trong bài này, ván là ván X đánh với O cố định. Đây là chỗ có thể hiểu sai, dù nhỏ.

### 2. Các phương pháp xuất hiện

**Đọc đường dọa (L01-1-06)**
- **Ý tưởng:** thử từng nước của X, rồi xem sau nước đó ai dọa ô nào.
- **Cách làm:**
  1. Đặt X lần lượt vào ô 1, 4, 6, 9.
  2. Kẻ các hàng chỉ còn thiếu một quân.
  3. Đọc hai dòng nhãn "X dọa…", "O dọa…" dưới mỗi bàn.
- **Vì sao giải được:** sau X 9, O hết đe dọa, còn X dọa hai ô. O chỉ chặn được một ô, nên X thắng. Nhãn "X chưa thắng ngay" ở p cho biết vì sao phải nhìn thêm một nước.
- **Giới hạn:** ba nước còn lại tùy O. Câu "cần trung bình theo O" dẫn thẳng sang phương pháp sau.

**Cây trò chơi (L01-1-07)**
- **Ý tưởng:** với mỗi nước của X, liệt kê ba nước đáp của O, ghi kết quả từng nhánh, rồi lấy trung bình có trọng số theo xác suất O chọn nhánh đó.
- **Cách làm:**
  1. Từ p vẽ bốn nhánh X. Mỗi nhánh X tách ba nhánh O, mỗi nhánh ⅓ (theo giả thiết "O chọn đều").
  2. Ghi giá trị lá: X thắng ghi 1 (theo giả thiết "X thắng ngay nếu được"); O thắng hoặc X hết đường thắng ghi 0.
  3. Cộng ⅓ nhân giá trị ba lá, được con số ghi dưới nút X. Khung đứt quanh X 1 chỉ nhánh mà công thức đang tính.
  4. So bốn số. X 9 lớn nhất.
- **Vì sao giải được:** con số là xác suất thắng, đúng thứ mà "Đầu ra" ở L01-1-05 đòi.
- **Khác đọc đường dọa:** cây xếp hạng được cả bốn nước, nhưng phải biết O chơi thế nào. L01-1-08 cho thấy giới hạn này bằng ba hàng số.

Hai phương pháp kể lại được đầy đủ từ mặt trang. Mạch mở đầu không có thuật toán học. "Ước lượng từ ván" là hướng đi, còn cách làm thuộc mạch 5.

### 3. Các công thức chính

- **Kỳ vọng (L01-1-02):** lấy mỗi giá trị của W nhân với xác suất của nó, rồi cộng lại.
- **Kỳ vọng toàn phần (L01-1-02):** chia theo trường hợp z. Lấy trung bình của W trong từng trường hợp, rồi lấy trung bình các kết quả đó với trọng số là xác suất của trường hợp.
- **L01-1-07:**
  - W bằng 1 khi X thắng, 0 khi không, nên 𝔼[W] là xác suất thắng.
  - Z là nước của O sau X 1.
  - Pr(Z = z) là xác suất O đánh ô z. Ngoặc dưới ghi 1/3, khớp với nhãn ⅓ trên cạnh cây.
  - 𝔼[W | Z = z] là kết quả khi O đã đánh z. Ngoặc dưới ghi 1, 1, 0, khớp với ba lá trong khung đứt. Số hạng này và ba số 1, 1, 0 trong dòng thay số nay được tô xanh.
  - Dòng thay số ⅓·1 + ⅓·1 + ⅓·0 = ⅔ cho đúng số ghi dưới nút X 1.

  Mọi số hạng kể lại được. Còn hai chỗ phải đoán nhỏ:
  - Giá trị z = 4, 6, 9 chỉ hiểu được qua thứ tự 1, 1, 0.
  - Màu xanh của công thức không xuất hiện trên cây, nên màu chỉ nối công thức với mạch 4 (L01-4-05), chưa nối với hình trên cùng trang.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Đã làm? | Đánh giá |
|---|---|---|---|
| Đổi Câu hỏi thành "đổi cách chơi của O, bốn số bằng mấy?" | L01-1-08 | Đã làm, đúng nguyên văn | Tốt. Hàng "ô nhỏ nhất" nay là lời giải của câu được hỏi. |
| In đậm bốn số 1 ở hàng "ô nhỏ nhất" | L01-1-08 | Đã làm | Tốt. Quy ước "in đậm số lớn nhất" nay nhất quán cả ba hàng. Nhìn bảng là thấy X 9 hết nổi bật. Khung cam không cần thêm nữa. |
| Cầu nối "trung bình → ước lượng từ ván" (cách A ở L01-1-02 hoặc cách B ở L01-1-08) | L01-1-02, L01-1-08 | Chưa làm theo cả hai cách; tác giả nối bằng đường khác | Một phần. Hai câu mới ở L01-1-06 ("cần trung bình theo O") và L01-1-10 ("X chỉ có các ván") làm chuỗi lý do gần đủ. Vẫn thiếu mắt xích "trung bình nhiều ván xấp xỉ con số". |
| Cột hình dòng thời gian | L01-1-09 | Chưa làm (lần thứ ba) | Bảng vẫn chưa chứng minh được tiêu đề. Lần này đề xuất cách rẻ hơn (mục 2 dưới đây). |
| Tô 𝔼[W \| Z = z] và 1, 1, 0 bằng màu \tB, để ⅓ không màu | L01-1-07 | Đã làm | Tốt, khớp màu "về sau" của L01-4-05, L01-4-06. Chưa tô nhãn ngoặc "1, 1, 0" và các số ở lá cây, nên màu chưa nối với hình trên cùng trang. |
| Nhãn z (O 4, O 6, O 9) dưới ba số hạng | L01-1-07 | Chưa làm | Nhỏ |
| Làm nhạt nền X 9 khi khung X 1 hiện | L01-1-07 | Chưa làm | Nhỏ |
| Dòng 𝔼[W] = Pr(X thắng) | L01-1-07 | Chưa làm | Tùy chọn. Trang đã ở trần. |
| Nhãn "hết ván mới biết" trên mũi tên 2→3 | L01-1-04 | Chưa làm | Nhỏ |
| Thống nhất "Bài toán" / "Mở đầu" | L01-1-04 | Chưa làm | Nhỏ |
| (không đề xuất) Nhãn mũi tên 5→6 | L01-1-04 | Tác giả đổi "bỏ sót nước tốt" thành "có thể bỏ sót" | Khớp chữ "có thể sót" ở bảng L01-7-02, nhưng mất tân ngữ: sinh viên không biết bỏ sót cái gì. Nên ghi "có thể bỏ sót nước tốt". |
| Vẽ luật thắng ở bàn "?" | L01-1-05 | Chưa làm | Nhỏ |
| "(reinforcement learning)", "(game tree)" | L01-1-01, L01-1-07 | Chưa làm | Nhỏ (văn phong) |
| (không đề xuất) Thêm hai dòng dưới hộp Câu hỏi | L01-1-10 | Tác giả tự thêm | Dòng 1 có ích. Dòng 2 lặp lại hộp. Xem mục 3 dưới đây và Câu hỏi cho tác giả. |

---

## Kiểm trình tự NT-RL-14

| Yêu cầu | Trang | Đạt |
|---|---|---|
| Bìa một dòng ≤ 22 âm tiết | L01-1-01 (13 âm tiết) | Đạt |
| Tiên quyết và quy ước | L01-1-02 | Đạt |
| Mục tiêu 3–5 dòng | L01-1-03 (5 dòng) | Đạt |
| Nội dung, một dòng mỗi mạch, sơ đồ neo bài toán → thuật toán chính → cải tiến | L01-1-04 | Đạt |
| Bài toán | L01-1-05 | Đạt |
| Ví dụ chung (thế cờ p) | L01-1-06 → L01-1-08 | Đạt |
| Ứng dụng thực tế có nguồn | L01-1-09 | Đạt về trình tự. Nội dung chưa khớp tiêu đề. |
| Vấn đề trung tâm | L01-1-10 | Đạt về vị trí. Có thêm hai dòng ngoài hộp (xem Câu hỏi cho tác giả). |
| "Câu hỏi:" | L01-1-08 | Có. Mạch mở đầu không phải mạch thuật toán, nên không đòi trang "Bài tập: …". |

Không có chỗ lệch trình tự. Các điểm trừ còn lại của **Mạch dẫn dắt**:
- **L01-1-08:** chữ "nên" trong Kết luận nhảy từ "con số đổi theo O" sang "ước lượng từ ván" mà không nói ván cho con số bằng cách nào.
- **L01-1-09:** tiêu đề "đánh giá đến sau hành động" chưa được bảng chứng minh, nhất là hàng DQN.
- **L01-1-10:** dòng "Kết quả chỉ đến khi hết ván." lặp gần nguyên văn vế "thắng thua chỉ biết khi hết ván" trong hộp ngay trên.

---

## Những chỗ cần sửa trước hết

### 1. L01-1-08: nói rõ "ước lượng từ ván" là lấy trung bình, không tốn âm tiết

Trang đang ở khoảng 39/40 âm tiết. Đề xuất đổi Kết luận:
- Từ: "Kết luận: con số đổi theo O, nên X ước lượng từ ván." (11 âm tiết sau nhãn)
- Thành: "Kết luận: con số đổi theo O: X lấy trung bình các ván." (11 âm tiết)

Câu mới dùng lại đúng chữ "trung bình" của L01-1-06 ("cần trung bình theo O"). Sinh viên khi đó nối được ba trang:
- L01-1-06: con số là trung bình theo O.
- L01-1-08: O thật không biết, nên lấy trung bình trên các ván đánh với O thật.
- L01-1-10: X chỉ có các ván.

Câu mới cũng khớp với bìa ("học… từ kết quả của các ván đã chơi") và với điểm dừng ⅔ ở L01-5-08.

Nếu muốn có căn cứ toán, có thể thay thêm dòng "Học có giám sát dùng cặp (đầu vào, nhãn) độc lập." ở L01-1-02 bằng "Trung bình nhiều lần thử độc lập xấp xỉ kỳ vọng." (khoảng 10 âm tiết, cùng nhóm "Nhắc lại"). Lời nhắc về học có giám sát được L01-2-08 nêu lại đầy đủ.

### 2. L01-1-09: cho thấy "đến sau" bằng một dải hình chung và một chữ ở hàng DQN

Đề xuất cột hình đã ba lần chưa được làm. Cách nhẹ hơn:
- **Một dải dòng thời gian chung** ngay dưới tiêu đề, trên bảng:
  - Một hàng chấm tròn xám, nhãn "hành động".
  - Ở cuối hàng có một ngôi sao cam, nhãn "đánh giá".
  - Một cung mảnh nối chấm đầu tiên với ngôi sao.

  Hai nhãn đều ≤ 5 âm tiết nên không tính. Dải này cùng dạng với hình ván cờ ở L01-1-05 (nhiều nước, "hết ván mới biết"). Bốn hàng của bảng đọc thành bốn trường hợp của dải.
- **Ô DQN:** đổi "điểm số" thành "điểm, đến trễ" (thêm 1 âm tiết). Khi đó cả bốn ô "Đánh giá" đều tự nói thời điểm: hết ván, trễ, hết ván, cả câu trả lời.

### 3. L01-1-10: bỏ dòng lặp, giữ dòng nối

- Giữ "Cây trò chơi cần cách chơi của O; X chỉ có các ván.". Dòng này nối L01-1-08 với câu hỏi và là mắt xích của mục 1.
- Bỏ "Kết quả chỉ đến khi hết ván." vì hộp đã nói. Nếu muốn giữ hai vế song song, viết dòng 2 theo hướng ví dụ, như "Hình ở L01-1-05: '?' chỉ lộ khi hết ván". Tuy vậy, bỏ hẳn vẫn gọn hơn.

### 4. L01-1-05: "ván tự chơi" → "ván đã chơi"

Hai cụm cùng 3 âm tiết. Cụm mới trùng chữ ở bìa và tránh hiểu nhầm thành self-play, nhất là khi L01-1-09 có TD-Gammon.

---

## Góp ý theo trang

### L01-1-01 — Bìa
Ổn. Nhỏ (văn phong): có thể ghi "(Reinforcement Learning)" thành dòng phụ dưới tiêu đề lớn.

### L01-1-02 — Tiên quyết và quy ước
Ổn. Xem phương án phụ ở mục 1. Hình bàn cờ gỡ được cách đọc "X 4, O 9".

### L01-1-03 — Mục tiêu
Ổn.

### L01-1-04 — Nội dung
- Nhãn 5→6: đổi "có thể bỏ sót" thành "có thể bỏ sót nước tốt". Trang Nội dung có trần 60 nên đủ chỗ. Sinh viên khi đó biết thăm dò sửa điều gì.
- Ghi "hết ván mới biết" lên mũi tên 2→3, trùng nhãn ở L01-1-05. Sơ đồ khi đó mang đủ hai vế của câu hỏi trung tâm: "hết ván mới biết" ở 2→3 và "không biết O" ở 4→5.
- Khối 1 "Bài toán" và dòng "1. Mở đầu": đổi chữ trong khối thành "Mở đầu: bài toán".

### L01-1-05 — Bài toán
- Xem mục 4.
- Nhỏ: luật "ba quân thẳng hàng" vẫn chỉ suy ra từ đường dọa ở L01-1-06. Có thể vẽ mờ một nét gạch ba ô trong bàn "?".

### L01-1-06 — Thế cờ p và bốn nước
- Sửa tốt. "Cần trung bình theo O" gọi đúng tên phép mà L01-1-07 sẽ làm, nên chỗ chuyển sang cây có lý do.
- Nhỏ: câu đầu dừng ở "O chặn được một". Kết luận "X vẫn thắng" để sinh viên tự suy, và L01-1-07 xác nhận bằng số 1. Trang ở khoảng 28/30 âm tiết, nên chỉ thêm nếu rút chữ khác. Có thể để nguyên.

### L01-1-07 — Cây trò chơi
- **Màu: nối thêm vào hình.** Tô xanh (\tB) cả nhãn ngoặc "1, 1, 0" và ba chữ số sau dấu "·" của ba lá trong khung đứt. Giữ màu chữ "X thắng"/"O thắng" như cũ. Mắt khi đó đi được theo một màu: lá cây → ngoặc → dòng thay số. Đến L01-4-05, sinh viên gặp lại đúng màu đó.
- **Nhãn z.** Thêm ngoặc nhỏ "O 4, O 6, O 9" dưới ba số hạng ⅓·1, ⅓·1, ⅓·0. Đây là nhãn trong KaTeX, như L01-4-06 đã làm với "O 1, O 4, O 6".
- **Nền X 9.** Cho nền tô X 9 hiện từ đầu, rồi nhạt đi ở lượt bấm 1 khi khung X 1 và công thức hiện. Hoặc ngược lại, để nền X 9 hiện sau công thức.

### L01-1-08 — Cây trò chơi cần biết cách chơi của O
- Sửa tốt. Câu hỏi bao cả hai hàng mới, và quy ước in đậm nhất quán.
- Đã kiểm lại số liệu cả ba hàng, đều đúng:
  - "Thắng ngay": O 9 thắng ở X 1, X 4, X 6. Ở X 9, X còn hai đường dọa nên X thắng.
  - "Ô nhỏ nhất": O đáp O 4, O 1, O 1, O 1, và lần nào X cũng thắng ngay ở nước kế.
- Xem mục 1.

### L01-1-09 — Ứng dụng
Xem mục 2.

### L01-1-10 — Vấn đề trung tâm
Xem mục 3 và Câu hỏi cho tác giả.

---

## Câu hỏi cho tác giả

Các câu dưới đây không tính vào điểm.

1. NT11 ghi trang "Vấn đề trung tâm" chỉ có một hộp "Câu hỏi:". Bản này thêm hai dòng hiện dần dưới hộp. Hai dòng đó không phải câu trả lời, nên không trái tinh thần NT11, nhưng trái câu chữ "chỉ có". Tác giả có chấp nhận dòng nối "Cây trò chơi cần cách chơi của O; X chỉ có các ván." trên trang này không? Nếu không, có thể chuyển ý đó vào Kết luận của L01-1-08 như mục 1 đề xuất.
2. Ở L01-1-09, nếu muốn đổi cột bằng chữ đầy đủ ("Đánh giá, đến khi": hết ván / trễ nhiều khung hình / hết ván / hết câu trả lời), trang có thể vượt trần 40. Dải hình chung ở mục 2 là cách nằm trong luật.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: lý do của mạch nay nối được từ L01-1-05, L01-1-06, L01-1-08 đến L01-1-10, nhưng mắt xích "lấy trung bình các ván" (L01-1-08) và độ trễ của đánh giá ở L01-1-09 vẫn không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: đọc đường dọa và cây trò chơi kể lại được đủ ý tưởng, bước và lý do, nhưng theo luật, mục Kể lại chưa đầy đủ (L01-1-08, L01-1-09) nên chưa được 9. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: đúng trình tự NT-RL-14 và L01-1-06 → L01-1-07 → L01-1-08 nay liền mạch; còn chữ "nên" thiếu lý do ở L01-1-08, bảng L01-1-09 chưa khớp tiêu đề, và một dòng lặp ở L01-1-10. |
| Trực quan hóa | 8,5 | Mốc 8–9: hình ở L01-1-05 đến L01-1-07 và bảng in đậm nhất quán ở L01-1-08 mang ý chính; quá trình "đánh giá đến sau" ở L01-1-09 vẫn chỉ viết bằng chữ, và màu của công thức L01-1-07 chưa nối sang cây. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng ở L01-1-07 (W, Z, Pr(Z = z) = ⅓, 𝔼[W \| Z = z] = 1, 1, 0) có nghĩa trên trang, kèm dòng thay số và màu nối sang L01-4-05; nhãn z chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: X 9 tốt nhất có cả trực giác (đường dọa) lẫn dòng tính (cây); "con số đổi theo O" có ba hàng số kiểm lại được làm chứng. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước của cây trò chơi gắn với kỳ vọng toàn phần ở L01-1-02, với Giả thiết ở L01-1-07, hoặc với Đầu ra ở L01-1-05. |
