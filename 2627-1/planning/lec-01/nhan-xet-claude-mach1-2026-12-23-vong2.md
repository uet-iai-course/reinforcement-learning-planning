# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 01", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-b.html` tại `d91b2a0` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach1-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-b.html#/1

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

X chơi Tic-tac-toe, O đi trước. O chơi theo một cách cố định nhưng X không biết cách đó. X chỉ có luật chơi và các ván X tự chơi, và phải tìm cách chọn nước cho xác suất thắng cao nhất. Khó ở hai chỗ: không biết O, và thắng thua chỉ biết khi hết ván (L01-1-05, L01-1-10).

Mạch đi như sau:
- Bài toán, có hình đi từ bàn trống tới thế cờ p.
- Ở p, đọc đường dọa thì thấy X 9 chắc thắng.
- Cây trò chơi, với giả thiết O chọn đều, cho bốn nước các số 2/3, 1/3, 2/3, 1.
- Đổi O sang "thắng ngay khi được" thì các số thành 0, 0, 0, 1. Vậy con số là trung bình kết quả theo O và ước lượng được từ các ván.
- Bốn hệ thống thật cũng học theo cách này.
- Câu hỏi trung tâm.

Những chỗ không kể lại được:
- Vì sao phải biết **đúng** O, khi ở cả hai hàng của bảng X 9 vẫn tốt nhất? Đọc bảng, sinh viên có thể kết luận: biết O hay không thì vẫn chọn X 9. Trang chưa cho thấy đoán sai O có thể làm chọn sai nước. **Không rút ra được từ trang chiếu (L01-1-08).** Phải đến L01-4-10 mới thấy.
- Ở mỗi hệ thống, hành động là gì và đánh giá đến lúc nào. Ví dụ dòng DQN ghi "điểm số" nhưng không cho thấy điểm đến chậm sau hành động, nên không khớp tiêu đề "đánh giá đến sau hành động". **Không rút ra được từ trang chiếu (L01-1-09).**

### 2. Các phương pháp xuất hiện

**Đọc đường dọa (L01-1-06)**
- Ý tưởng: với mỗi nước của X, xem sau nước đó X dọa ô nào, O dọa ô nào.
- Cách làm:
  1. Đặt X vào từng ô trống 1, 4, 6, 9.
  2. Kẻ các hàng X chỉ còn thiếu một quân, rồi các hàng O chỉ còn thiếu một quân.
  3. Đọc hai dòng nhãn dưới mỗi bàn.
- Vì sao giải được: X 9 chặn đường của O và dọa cùng lúc hai ô 1 và 6. O chỉ chặn được một ô, nên X chắc thắng.
- Giới hạn: ba nước còn lại chỉ có kết luận định tính.

**Cây trò chơi (L01-1-07)**
- Ý tưởng: liệt kê các nước đáp của O, ghi kết quả từng nhánh, rồi lấy trung bình theo xác suất O chọn nhánh đó.
- Cách làm:
  1. Từ p, vẽ bốn nhánh X. Dưới mỗi nhánh X, vẽ ba nhánh O, mỗi nhánh ⅓ (giả thiết "O chọn đều").
  2. Ở mỗi lá: X thắng ngay được thì ghi 1, O thắng thì ghi 0. "X hết đường thắng" cũng ghi 0.
  3. Cộng ⅓ × kết quả của ba lá, được con số ghi dưới nút X.
  4. So bốn con số. Khung tô ở X 9 là nước lớn nhất.
- Vì sao giải được: con số là xác suất thắng sau nước đó, đúng thứ "Đầu ra" ở L01-1-05 đòi.
- Khác đọc đường dọa: cây xếp hạng được cả bốn nước (X 1 hơn X 4), nhưng đổi lại cần biết O chơi thế nào (L01-1-08).

Mục này kể lại được đầy đủ từ mặt trang. Lá "X hết đường thắng · 0" đã có lý do ngay trên nhãn.

"Ước lượng từ ván" (L01-1-08) mới là hướng đi, chưa phải phương pháp. Mạch sau mới dạy cách ước lượng; đây là chủ ý của tác giả, không phải lỗi.

### 3. Các công thức chính

**Kỳ vọng (L01-1-02).** 𝔼[W] lấy mỗi giá trị w của W nhân với xác suất W bằng w, rồi cộng lại.

**Kỳ vọng toàn phần (L01-1-02).** Chia theo các trường hợp z của Z. Trong mỗi trường hợp, lấy trung bình của W. Sau đó lấy trung bình các kết quả này, trọng số là xác suất của từng trường hợp.

**L01-1-07.**
- Dòng "W = 1 khi X thắng, 0 khi không: 𝔼[W] là xác suất thắng" gán nghĩa cho W.
- Dòng thay số ⅓·1 + ⅓·1 + ⅓·0 = ⅔:
  - mỗi số ⅓ là xác suất O đánh ô ghi dưới ngoặc;
  - mỗi số 1 hay 0 là kết quả của nhánh đó;
  - tổng ⅔ là xác suất thắng sau X 1.

Những chỗ không kể lại được:
- Dòng thay số chính là kỳ vọng toàn phần, với Z là nước của O. Theo đó ⅓ là Pr(Z = z), còn 1/0 là 𝔼[W | Z = z]. L01-1-07 không gọi tên Z, không nhắc tên "kỳ vọng toàn phần", và không viết dạng tổng quát cạnh dòng số. Sinh viên phải tự ghép với L01-1-02. **Không rút ra được trực tiếp từ trang chiếu (L01-1-07).**
- "𝔼[W] là xác suất thắng" được nêu như một sự thật, không có dòng tính. Sinh viên tự suy được từ công thức đầu của L01-1-02, nên đây chỉ là chỗ phải đoán nhỏ.
- Cùng ký hiệu 𝔼[W] được dùng cho bốn giá trị khác nhau (2/3, 1/3, 2/3, 1); chỉ chữ "Sau X 1" phân biệt chúng (L01-1-07).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Đã làm? | Đánh giá |
|---|---|---|---|
| Nói "O chơi theo cách cố định", "X tự chơi" | L01-1-05 | Đã làm, đúng nguyên văn | Tốt. "Xác suất thắng" đã có nghĩa rõ. |
| Thêm hình cho trang bài toán | L01-1-05 | Đã làm, gọn hơn đề xuất: bàn trống → (O đi trước, …) → p → (X chọn, …) → "?" | Tốt. Hình giải thích vì sao p có 3 quân O, minh họa "hết ván mới biết" và dẫn sang L01-1-06. Nhưng dòng luật thắng đã bỏ mà hình không gánh lại (xem góp ý L01-1-05). |
| Viết "O chọn đều" thành giả thiết | L01-1-07 | Đã làm, dùng nhãn "Giả thiết:" | Tốt. Giả thiết có tên nên L01-1-08 đổi đúng giả thiết đó. |
| Cho lá "O chặn ô 6 · 0" một lý do | L01-1-07 | Đã làm: "X hết đường thắng · 0" | Tốt. |
| Bỏ dòng trùng "Sau X 1, 4, 6, 9: …" | L01-1-07 | Đã làm | Tốt. |
| Nối ⅓ và 1/0 với Pr(Z = z), 𝔼[W \| Z = z]; tô hai màu | L01-1-07 | Một phần: đổi biến thành W, Z cho W khớp; có "𝔼[W] là xác suất thắng" | Chưa gọi tên Z, chưa nối từng số hạng, chưa tô màu. Đây là chỗ còn lại lớn nhất của Liên kết ví dụ–toán. |
| Rút gọn câu hỏi | L01-1-08 | Đã làm | Tốt. |
| Kết luận: con số là trung bình kết quả nên ước lượng được từ ván | L01-1-08 | Đã làm | Tốt. Đã có cầu nối từ "cây cần biết O" sang "học từ ván". |
| Nêu cái mất khi coi O giỏi nhất (X 1 ngang X 4); đổi nhãn hàng "thắng ngay (giỏi nhất)" | L01-1-08 | Chưa làm | Còn khoảng trống "biết O hay không vẫn chọn X 9". Đề xuất mới bên dưới nhắm đúng chỗ này. |
| Ghi lý do lên mũi tên của sơ đồ | L01-1-04 | Chưa làm. Có thêm nhãn nhóm (bài toán · khái niệm · thuật toán chính · cải tiến) | Nhãn nhóm hiện chuỗi neo, là điểm tốt. Mũi tên vẫn chưa mang lý do. |
| Đổi cột "Bài toán", "Đánh giá" thành "Hành động", "Đánh giá, đến khi" | L01-1-09 | Chưa làm | Tiêu đề và bảng vẫn chưa khớp. |
| Ghi tên tiếng Anh: (game tree), (law of total expectation), (reinforcement learning) | L01-1-07, L01-1-02, L01-1-01 | Chưa làm | Nhỏ. |

---

## Kiểm trình tự NT-RL-14

| Yêu cầu | Trang | Đạt |
|---|---|---|
| Bìa một dòng ≤ 22 âm tiết | L01-1-01 (13 âm tiết) | Đạt |
| Tiên quyết và quy ước | L01-1-02 | Đạt |
| Mục tiêu 3–5 dòng | L01-1-03 (5 dòng) | Đạt |
| Nội dung, mỗi mạch một dòng | L01-1-04 | Đạt |
| Bài toán | L01-1-05 | Đạt, nay đã có giả thiết về O |
| Ví dụ chung | L01-1-06 → L01-1-08 (thế cờ p) | Đạt |
| Ứng dụng thực tế có nguồn | L01-1-09 | Đạt |
| Vấn đề trung tâm chỉ có hộp "Câu hỏi:" | L01-1-10 | Đạt (ngoại lệ NT11) |

- Không có chỗ lệch trình tự.
- Mạch mở đầu không phải mạch thuật toán, nên không đòi trang "Bài tập: …". Mạch vẫn có "Câu hỏi:" ở L01-1-08.
- Cả bài đang có 72 trang, bằng trần. Mọi đề xuất dưới đây sửa trong trang hiện có.

Điểm trừ của Mạch dẫn dắt chỉ còn hai chỗ chuyển thiếu lý do:
- L01-1-06 → L01-1-07: đã biết X 9 chắc thắng, vậy vì sao còn cần con số cho mọi nước?
- L01-1-08: bảng chưa cho thấy đoán sai O có thể làm chọn sai nước.

---

## Những chỗ cần sửa trước hết

1. **L01-1-07: nối dòng số với kỳ vọng toàn phần.**
   - Gọi tên Z là nước của O.
   - Thêm dạng tổng quát có ngoặc ngay trên dòng số.
   - Tô màu ⅓ và 1/0 khớp với cây.
   - Làm nổi nhánh X 1 khi công thức hiện ra. Hiện khung tô nằm ở X 9 trong khi công thức tính X 1.
2. **L01-1-08: cho thấy đoán sai O thì chọn sai.** Thêm hàng "ô nhỏ nhất", số đã có sẵn ở L01-4-10.
3. **L01-1-09: cho thấy "đánh giá đến sau".** Đổi hai cột thành "Hành động" và "Đánh giá, đến khi".

---

## Góp ý theo trang

### L01-1-01 — Bìa
- Ổn.
- Nhỏ (văn phong): thêm "(reinforcement learning)" sau tiêu đề vì đây là lần đầu tên này xuất hiện. Hiện tên tiếng Anh xuất hiện lần đầu ở L01-2-07.

### L01-1-02 — Tiên quyết và quy ước
- Đổi Y, Z thành W, Z là đúng hướng: W ở đây chính là W của L01-1-07.
- Trang khoảng 30 âm tiết, có hình, đã ở trần 30. Không thêm chữ. Phần nối với ví dụ đặt ở L01-1-07.
- Nhỏ: "Ký hiệu: X 4, O 9: đánh ô 4, ô 9" đọc nhanh dễ hiểu nhầm là X đánh cả ô 4 và ô 9. Hình bàn cờ có X ở ô 4, O ở ô 9 đã gỡ được phần lớn, nên có thể để nguyên.

### L01-1-03 — Mục tiêu
- Ổn.

### L01-1-04 — Nội dung
- **Trực quan hóa / Mạch dẫn dắt.** Nhãn nhóm đã cho thấy chuỗi bài toán → khái niệm → thuật toán chính → cải tiến, là điểm tốt. Mũi tên vẫn chưa nói vì sao cần mạch sau.
- **Đề xuất:** ghi lên ba mũi tên, mỗi nhãn ≤ 5 âm tiết. Trang "Nội dung" có trần 60 nên đủ chỗ.
  - 2→3: "hết ván mới biết", trùng nhãn hình ở L01-1-05.
  - 4→5: "không biết O", trùng "Đầu vào" ở L01-1-05.
  - 5→6: "bỏ sót nước tốt", giới hạn mở mạch cải tiến (L01-6-01).

  Ba nhãn này nối sơ đồ với hai vế của câu hỏi trung tâm L01-1-10.
- Nhỏ:
  - Khối 1 ghi "Bài toán" và nhãn nhóm phía trên cũng ghi "bài toán", lặp lại. Nên bỏ nhãn nhóm "bài toán".
  - Danh sách vẫn ghi "1. Mở đầu", lệch tên khối. Nên thống nhất một tên.

### L01-1-05 — Bài toán
- Sửa tốt. Hình và hai dòng Đầu vào, Đầu ra đã đủ để sinh viên phát biểu bài toán.
- **Ý đồ của mạch (nhỏ).** Đã bỏ dòng luật "ba quân thẳng hàng thì thắng", nhưng hình không cho thấy luật này. Sinh viên chưa biết Tic-tac-toe chỉ đoán ra được luật ở L01-1-06, qua các đường dọa.
- **Đề xuất, không tốn âm tiết:** ở bàn mờ cuối cùng, vẽ mờ ba quân thẳng hàng có nét gạch ngang, và đặt dấu "?" chồng lên. Hình khi đó nói luôn luật thắng và "hết ván mới biết ai thắng". Trang đang khoảng 29/30 âm tiết nên không thêm chữ.

### L01-1-06 — Thế cờ p và bốn nước
- Hình tốt: đường dọa nét đứt và hai dòng nhãn dưới mỗi bàn.
- **Mạch dẫn dắt.** Câu cuối chỉ nói về X 9. Sinh viên sang L01-1-07 sẽ hỏi: đã biết X 9 chắc thắng, sao còn phải tính con số? Ba nước còn lại thắng hay không tùy O, và đó chính là chỗ cây trò chơi cần đến.
- **Đề xuất (đổi một dòng, giữ khoảng 27/30 âm tiết):**
  - Bỏ dòng "Thế cờ p: đến phiên X, còn ô 1, 4, 6, 9." Hình đã có nhãn "thế cờ p", số các ô trống và bốn mũi tên "X đánh ô …"; L01-1-05 cũng đã cho thấy đến phiên X.
  - Thêm dòng: "Ba nước kia: X thắng hay không tùy nước của O."

  Dòng này đúng cho cả ba nước: sau X 1, X 4, X 6, O đánh ô 9 thì O thắng, đánh ô khác thì X thắng ngay. Nó dẫn thẳng sang dòng "Giả thiết: O chọn đều" ở L01-1-07.

### L01-1-07 — Cây trò chơi
- **Liên kết ví dụ–toán.** Đây là chỗ còn lại lớn nhất. **Đề xuất cho cột phải** (khoảng 30 âm tiết, ≤ 2 công thức hiển thị, 3 ký hiệu nội dòng):
  - Giữ dòng "W = 1 khi X thắng, 0 khi không: 𝔼[W] là xác suất thắng."
  - Đổi "Sau X 1, theo nước của O:" thành "Sau X 1, Z là nước của O:".
  - Thêm công thức hiển thị thứ nhất: 𝔼[W] = Σ_z Pr(Z = z) · 𝔼[W | Z = z]. Dưới Pr(Z = z) đặt ngoặc ghi "⅓"; dưới 𝔼[W | Z = z] đặt ngoặc ghi "1, 1, 0". Chữ trong KaTeX không tính âm tiết.
  - Giữ dòng số hiện có làm công thức thứ hai, kèm các ngoặc O 4, O 6, O 9.
  - Tô màu: các số ⅓ màu xanh lá, như nhãn ⅓ trên cạnh O của cây; các số 1/0 màu cam, như nhãn lá "X thắng · 1".
- **Trực quan hóa.** Khung tô đang nằm quanh X 9 (nước tốt nhất), trong khi công thức tính X 1. Mắt sinh viên bị kéo về X 9 lúc đọc X 1. **Đề xuất:**
  - Ở lượt bấm 1, khi công thức hiện, kẻ viền đứt màu cam quanh nhánh X 1 và ba lá của nó.
  - Khung tô X 9 có thể hiện ở một lượt bấm sau, như kết luận "nước lớn nhất".
- Nhỏ (ký hiệu):
  - Vế trái có thể viết 𝔼[W | X 1] để bốn giá trị 2/3, 1/3, 2/3, 1 không cùng mang một ký hiệu. Cách viết này khớp với 𝔼_π[G_t | S_t = s, A_t = a] ở L01-4-06. Nếu dùng thì ký hiệu điều kiện ở công thức tổng quát cũng phải ghi kèm X 1.
  - Có thể thêm "(game tree)" sau chữ "cây trò chơi" ở tiêu đề.

### L01-1-08 — Cây trò chơi cần biết cách chơi của O
- Kết luận mới là cầu nối đúng: con số là trung bình kết quả, nên ước lượng được từ ván.
- **Ý đồ của mạch / Mạch dẫn dắt.** Ở cả hai hàng X 9 đều tốt nhất, nên bảng chưa chứng minh được rằng phải biết đúng O thì mới chọn đúng nước.
- **Đề xuất: thêm hàng thứ ba "ô nhỏ nhất"** (O đánh ô trống nhỏ nhất), giá trị 1 · 1 · 1 · 1. Tính lại: sau X 1, O đánh 4 thì X thắng ở 9; sau X 4, X 6, X 9, O đánh 1 thì X thắng ở 6, ở 4 hoặc 9, ở 6.
  - Cho hàng này hiện cùng lượt bấm với Kết luận.
  - Kẻ một khung quanh bốn số 1 để thấy cả bốn nước bằng nhau, X không còn phân biệt được X 9.
  - Chỉ thêm 3 âm tiết, trang lên khoảng 39/40, giữ nguyên kết luận.
  - Vẫn là cùng ví dụ p và cùng cách tham số hóa, nên không trái TB25.
  - L01-4-10 dùng đúng các số này. Khi đó trang ấy thành lời nhắc lại có hình và có thêm cột O thật, nên không bị thừa.
- Cách khác, nếu tác giả muốn để L01-4-10 là chỗ lật vấn đề: đổi nhãn hàng hai thành "thắng ngay (giỏi nhất)" và tô nền hai ô X 1, X 4 ở cả hai hàng, như đề xuất lần trước.

### L01-1-09 — Ứng dụng
- **Mạch dẫn dắt / Liên kết ví dụ–toán.** Tiêu đề nói "đánh giá đến sau hành động", nhưng bảng không có hành động và không nói đánh giá đến khi nào. Sinh viên chưa đặt được bốn hệ thống vào khung "chọn từng nước, kết quả cuối ván".
- **Đề xuất (lặp lại lần trước, có tinh chỉnh):** đổi cột chứ không thêm cột, giữ cột Nguồn và các lượt bấm theo hàng.

  | Hệ thống | Hành động | Đánh giá, đến khi | Nguồn |
  |---|---|---|---|
  | TD-Gammon | nước backgammon | thắng thua, hết ván | Tesauro 1995 |
  | DQN | nút điều khiển, 49 trò Atari | điểm, có thể trễ nhiều khung hình | Mnih và cs. 2015 |
  | AlphaGo | nước cờ vây | thắng thua, hết ván | Silver và cs. 2016 |
  | InstructGPT | từng từ của câu trả lời | điểm chấm, hết câu trả lời | Ouyang và cs. 2022 |

  Dòng InstructGPT khi đó song song với Tic-tac-toe: chọn từng phần, nhận đánh giá cho cả chuỗi.

### L01-1-10 — Vấn đề trung tâm
- Đúng NT11. Câu hỏi khớp hai khó khăn đã nêu ở L01-1-05 và L01-1-08. Không góp ý.

---

## Câu hỏi cho tác giả

Các câu dưới đây không tính vào điểm.

1. "Tic-tac-toe" và "backgammon" đang để nguyên tiếng Anh. Tác giả coi đây là tên riêng, hay muốn ghi "cờ ca-rô 3×3 (Tic-tac-toe)" ở L01-1-05?
2. L01-1-02 chỉ nhắc kiến thức (kỳ vọng, học có giám sát), không nêu học phần tiên quyết (xác suất, lập trình). Đây có phải chủ ý không?
3. Kết luận L01-1-08 cần thêm ý "trung bình nhiều ván xấp xỉ kỳ vọng". Chỗ hợp lý nhất là L01-1-02, nhưng trang này đã ở trần 30, nên phải bỏ một dòng khác, ví dụ dòng "Học có giám sát…" (L01-2-08 có nhắc lại). Tác giả có muốn đổi như vậy không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: mục đích và lý do ("không biết O", "hết ván mới biết", "ước lượng từ ván") kể lại được từ L01-1-05, L01-1-08 và L01-1-10, nhưng bảng ở L01-1-08 chưa cho thấy đoán sai O thì chọn sai nước, và L01-1-09 chưa cho thấy đánh giá đến sau. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: đọc đường dọa và cây trò chơi kể lại được đủ bước, có lý do, lá X 4/O 6 đã có lý do; chưa lên 9 vì mục Kể lại còn chỗ thiếu, và khung tô X 9 lệch với công thức X 1 ở L01-1-07. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: đúng trình tự NT-RL-14, hai chỗ chuyển cũ đã sửa; còn L01-1-06 → L01-1-07 (vì sao cần con số khi X 9 đã chắc thắng) và L01-1-08 (chưa thấy cái giá của việc đoán sai O). |
| Trực quan hóa | 8,5 | Mốc 8–9: L01-1-05 nay có hình, L01-1-06 và L01-1-07 mang ý chính; còn tô màu công thức chưa khớp cây và khung tô chỉ sai nhánh ở L01-1-07, mũi tên L01-1-04 chưa mang lý do. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: W và "𝔼[W] là xác suất thắng" đã có nghĩa trên trang, nhưng Z và việc ⅓ ứng với Pr(Z = z), 1/0 ứng với 𝔼[W \| Z = z] chưa có ở L01-1-07, nên ý 3 chưa làm đủ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: X 9 tốt nhất có cả trực giác (đường dọa) lẫn dòng tính (cây), "con số đổi theo O" có bảng làm chứng; dòng 𝔼[W] = Pr(X thắng) còn thiếu chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9: bước "ước lượng từ ván" đã gắn với "con số là trung bình kết quả"; còn bước cộng có trọng số của cây chưa được gọi là kỳ vọng toàn phần trên L01-1-07. |
