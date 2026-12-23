# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 01", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-d.html` tại `d91b2a0` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-d.html#/1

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

O đi trước và chơi theo một cách cố định, nhưng X không biết cách đó. X chỉ có luật và các ván tự chơi, và phải tìm cách chọn nước có xác suất thắng cao nhất. Thắng thua chỉ biết khi hết ván (L01-1-05, L01-1-10).

Mạch đi theo thứ tự sau:
1. Hình từ bàn trống tới thế cờ p.
2. Ở p, đọc đường dọa thì thấy X 9 chắc thắng; ba nước còn lại thắng hay không tùy O.
3. Cây trò chơi, với giả thiết O chọn đều, cho mỗi nước một con số. Con số này là xác suất thắng, tính bằng kỳ vọng toàn phần theo nước của O.
4. Đổi cách chơi của O thì các con số đổi: "thắng ngay" cho 0, 0, 0, 1; "ô nhỏ nhất" cho cả bốn số bằng 1. Vậy con số là trung bình theo O, và ước lượng được từ ván.
5. Bốn hệ thống thật.
6. Câu hỏi trung tâm.

Chỗ sinh viên chưa kể lại được:
- **Vì sao "trung bình" thì "ước lượng được từ ván".** Bước này cần ý "trung bình kết quả nhiều ván xấp xỉ kỳ vọng", mà ý đó không có trên trang nào của mạch, kể cả phần Nhắc lại ở L01-1-02. **Không rút ra được từ trang chiếu (L01-1-08).**
- **Mỗi hệ thống nhận đánh giá muộn đến đâu sau hành động.** Tiêu đề nói "đánh giá đến sau hành động", nhưng bảng không có cột hành động. Dòng DQN chỉ ghi "điểm số". **Không rút ra được từ trang chiếu (L01-1-09).**
- **Hàng "ô nhỏ nhất" muốn nói gì.** Sinh viên thấy bốn số bằng nhau. Nhưng ở hai hàng trên số lớn nhất được in đậm, còn ở hàng này không số nào in đậm. Trang cũng không nói hệ quả: X không còn thấy X 9 hơn các nước kia. Đây là chỗ phải đoán nhỏ (L01-1-08). Cái giá của việc đoán sai O đã có ở L01-4-10, nên mạch 1 không cần nói đủ.
- **Luật thắng.** "Ba quân thẳng hàng" chỉ suy ra được từ các đường dọa ở L01-1-06. Chỗ này nhỏ.

### 2. Các phương pháp xuất hiện

**Đọc đường dọa (L01-1-06)**
- Ý tưởng: thử từng nước của X, xem sau nước đó X dọa ô nào và O dọa ô nào.
- Cách làm:
  1. Đặt X lần lượt vào ô 1, 4, 6, 9.
  2. Kẻ các hàng chỉ còn thiếu một quân.
  3. Đọc hai dòng nhãn dưới mỗi bàn.
- Vì sao giải được: sau X 9, O hết đe dọa, còn X dọa hai ô 1 và 6. O chỉ chặn được một ô, nên X chắc thắng. Nhãn "X chưa thắng ngay" ở p cho biết vì sao phải đọc sâu thêm một nước.
- Giới hạn: ba nước còn lại "tùy nước của O". Đây là lý do cần phương pháp sau.

**Cây trò chơi (L01-1-07)**
- Ý tưởng: liệt kê các nước đáp của O, ghi kết quả từng nhánh, rồi lấy trung bình có trọng số theo xác suất O chọn nhánh đó.
- Cách làm:
  1. Từ p, vẽ bốn nhánh X. Dưới mỗi nhánh X vẽ ba nhánh O, mỗi nhánh ⅓ (theo giả thiết "O chọn đều").
  2. Ghi giá trị lá. Theo giả thiết "X thắng ngay nếu được", lá "X thắng" ghi 1. Lá "O thắng" và lá "X hết đường thắng" ghi 0.
  3. Cộng ⅓ × giá trị ba lá, được con số dưới nút X. Khung đứt quanh X 1 cho biết dòng công thức đang tính nhánh nào.
  4. So bốn con số. Nước lớn nhất là X 9 (nền tô).
- Vì sao giải được: con số là xác suất thắng, đúng thứ mà "Đầu ra" ở L01-1-05 đòi.
- Khác đọc đường dọa: cây xếp hạng được cả bốn nước, nhưng phải biết O chơi thế nào (L01-1-08).

Mục này kể lại được đầy đủ từ mặt trang. "Ước lượng từ ván" mới là hướng đi; mạch 2 và mạch 5 mới dạy cách làm.

### 3. Các công thức chính

- **Kỳ vọng (L01-1-02).** Lấy mỗi giá trị của W nhân với xác suất của giá trị đó, rồi cộng lại.
- **Kỳ vọng toàn phần (L01-1-02).** Chia theo các trường hợp z. Trong mỗi trường hợp, lấy trung bình của W. Sau đó lấy trung bình các kết quả này, trọng số là xác suất của từng trường hợp.
- **L01-1-07.** Kể lại được từng số hạng:
  - W là 1 khi X thắng, 0 khi không; 𝔼[W] là xác suất thắng.
  - Z là nước của O sau X 1.
  - Pr(Z = z) là xác suất O đánh ô z. Ngoặc dưới ghi ⅓, khớp với nhãn ⅓ trên cạnh cây.
  - 𝔼[W | Z = z] là kết quả khi O đã đánh z. Ngoặc dưới ghi 1, 1, 0, khớp với ba lá trong khung đứt.
  - Dòng thay số ⅓·1 + ⅓·1 + ⅓·0 = ⅔ cho số ghi dưới nút X 1.

  Công thức tổng quát giống hệt dòng thứ hai của L01-1-02, nên sinh viên nhận ra đây là kỳ vọng toàn phần.

Còn ba chỗ phải đoán nhỏ, đều chỉ là tinh chỉnh:
- "𝔼[W] là xác suất thắng" được nêu mà không có dòng tính, dù tự suy được từ dòng đầu của L01-1-02.
- Các giá trị z = 4, 6, 9 chỉ được hiểu qua thứ tự 1, 1, 0.
- Cùng ký hiệu 𝔼[W] dùng cho cả bốn nước; chỉ chữ "Sau X 1" phân biệt chúng.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Đã làm? | Đánh giá |
|---|---|---|---|
| Gọi tên Z là nước của O | L01-1-07 | Đã làm | Tốt |
| Viết dạng tổng quát, ngoặc dưới ⅓ và 1, 1, 0 | L01-1-07 | Đã làm, gộp vào một dòng với dòng thay số | Tốt hơn đề xuất: một công thức hiển thị, đọc liền từ trái sang phải. Ý 3 nay kể lại được. |
| Tô màu ⅓ và 1/0 khớp với cây | L01-1-07 | Chưa làm | Công thức vẫn đen. Xem đề xuất mới: dùng màu \tB để nối sang L01-4-05. |
| Khung quanh nhánh X 1 khi công thức hiện | L01-1-07 | Đã làm (khung đứt màu cam) | Tốt. Mắt không còn bị kéo về X 9. Nền tô ở X 9 vẫn hiện cùng lúc; chỗ này nhỏ. |
| Thêm hàng "ô nhỏ nhất" | L01-1-08 | Đã làm, hiện ở lượt bấm 2; số đúng (đã tính lại) | Một phần. Thiếu khung hay chữ đậm cho bốn số 1, và câu hỏi không hỏi hàng này. |
| Đổi cột thành "Hành động", "Đánh giá, đến khi" | L01-1-09 | Chưa làm (lần thứ hai) | Bảng vẫn chưa khớp tiêu đề. Bản chữ đầy đủ sẽ vượt trần 40, nên lần này đề xuất cách bằng hình. |
| Bỏ dòng "Thế cờ p: đến phiên X…", thêm "Ba nước kia: … tùy nước của O" | L01-1-06 | Đã làm, thêm nhãn hình "X chưa thắng ngay" | Tốt. Chỗ chuyển L01-1-06 → L01-1-07 đã có lý do. |
| Nhãn trên mũi tên của sơ đồ | L01-1-04 | Làm 2/3: "không biết O" (4→5), "bỏ sót nước tốt" (5→6) | Tốt. Còn mũi tên 2→3 chưa ghi "hết ván mới biết". |
| Bỏ nhãn nhóm "bài toán" | L01-1-04 | Đã làm | Tốt |
| Thống nhất "Mở đầu" và "Bài toán" | L01-1-04 | Chưa làm | Nhỏ |
| Vẽ luật thắng ở bàn "?" | L01-1-05 | Chưa làm | Nhỏ |
| Thêm "(reinforcement learning)", "(game tree)" | L01-1-01, L01-1-07 | Chưa làm | Nhỏ (văn phong) |
| (không có trong đề xuất) Thêm "X thắng ngay nếu được" vào Giả thiết | L01-1-07 | Tác giả tự thêm | Tốt. Lá "X thắng · 1" nay có lý do. |

---

## Kiểm trình tự NT-RL-14

| Yêu cầu | Trang | Đạt |
|---|---|---|
| Bìa một dòng ≤ 22 âm tiết | L01-1-01 (13 âm tiết) | Đạt |
| Tiên quyết và quy ước | L01-1-02 | Đạt |
| Mục tiêu 3–5 dòng | L01-1-03 (5 dòng) | Đạt |
| Nội dung, mỗi mạch một dòng, sơ đồ neo bài toán → thuật toán chính → cải tiến | L01-1-04 | Đạt |
| Bài toán | L01-1-05 | Đạt |
| Ví dụ chung (thế cờ p) | L01-1-06 → L01-1-08 | Đạt |
| Ứng dụng thực tế có nguồn | L01-1-09 | Đạt về trình tự; nội dung bảng chưa khớp tiêu đề |
| Vấn đề trung tâm chỉ có hộp "Câu hỏi:" | L01-1-10 | Đạt (ngoại lệ NT11) |

- Không có chỗ lệch trình tự.
- Mạch mở đầu không phải mạch thuật toán, nên không đòi trang "Bài tập: …". Mạch vẫn có "Câu hỏi:" ở L01-1-08.

Điểm trừ còn lại của **Mạch dẫn dắt**:
- **L01-1-08:** hàng "ô nhỏ nhất" hiện trong Lời giải mà Câu hỏi không hỏi. Sinh viên thấy một đáp án cho câu chưa được hỏi.
- **L01-1-08 → L01-1-09:** từ "ước lượng được từ ván" sang ứng dụng còn thiếu cầu nối "trung bình nhiều ván xấp xỉ kỳ vọng".
- **L01-1-09:** tiêu đề nói "đến sau hành động" nhưng bảng không cho thấy điều đó.

---

## Những chỗ cần sửa trước hết

### 1. L01-1-08: cho hàng "ô nhỏ nhất" một câu hỏi và một kết luận nhìn thấy được

Trang đang ở khoảng 40/40 âm tiết, nên chỉ đổi chữ ngang độ dài hoặc sửa bằng hình.

- **Đổi Câu hỏi, giữ nguyên số âm tiết.** Viết lại thành "Câu hỏi: đổi cách chơi của O, bốn số bằng mấy?". Cụm "đổi cách chơi của O" có 5 âm tiết, bằng cụm "O thắng ngay khi được" đang dùng. Khi đó cả hai hàng "thắng ngay" và "ô nhỏ nhất" đều là lời giải của câu hỏi. Nhãn hàng đọc liền với đầu cột "O chơi", nên tự nói O chơi thế nào.
- **In đậm theo cùng một quy ước.** Hai hàng trên in đậm số lớn nhất, vậy hàng "ô nhỏ nhất" cũng phải in đậm cả bốn số 1. Ở lượt bấm 2, kẻ thêm một khung đứt màu cam quanh bốn ô này. Hình khi đó nói được "bốn nước ngang nhau, X 9 không còn nổi bật" mà không cần thêm chữ.

### 2. Cầu nối "trung bình → ước lượng từ ván"

Có hai cách, đều nằm trong luật; tác giả chọn một.

- **Cách A, sửa L01-1-02.** Thay dòng "Học có giám sát dùng cặp (đầu vào, nhãn) độc lập." (11 âm tiết) bằng "Nhắc lại: trung bình nhiều lần thử độc lập xấp xỉ 𝔼[W]." (khoảng 10 âm tiết, nhãn "Nhắc lại" đã có ở đầu trang nên có thể gộp).
  - Được: kết luận ở L01-1-08 có căn cứ ngay trên trang tiên quyết.
  - Mất: lời nhắc về học có giám sát. Bảng so sánh ở L01-2-08 tự nêu lại "nhãn đúng" và "mẫu độc lập", nên mất mát nhỏ.
- **Cách B, sửa L01-1-08.** Đổi Kết luận thành "con số là trung bình theo O, xấp xỉ bằng trung bình nhiều ván."
  - Câu này dài hơn câu hiện tại 2 âm tiết.
  - Để bù, rút Câu hỏi còn "Câu hỏi: đổi cách chơi của O, bốn số?".

### 3. L01-1-09: cho thấy "đánh giá đến sau" bằng hình, không thêm chữ

Bảng đang ở khoảng 40/40 âm tiết. Bản đổi cột bằng chữ đề xuất lần trước sẽ vượt trần, có lẽ vì thế chưa làm.

- **Thêm cột hình** "dòng thời gian" giữa cột "Đánh giá" và cột "Nguồn". Mỗi hàng là một trục ngang nhỏ, chấm tròn là một hành động, ngôi sao cam là lúc nhận đánh giá:
  - TD-Gammon và AlphaGo: một chuỗi dài chấm, một sao ở cuối.
  - DQN: chấm dày, thỉnh thoảng có sao, mỗi sao cách nước gây ra nó nhiều chấm (vẽ một cung mảnh nối nước đó với sao).
  - InstructGPT: chấm là từng từ, một sao ở cuối câu trả lời.
- **Chú giải trong hình.** Ghi "chấm: hành động", "sao: đánh giá". Mỗi nhãn ≤ 5 âm tiết nên không tính.
- **Đầu cột.** Bỏ chữ đầu cột hình, hoặc bù bằng cách rút "Bài toán" thành "Trò".

Khi đó tiêu đề "đánh giá đến sau hành động" được hình chứng minh ngay trên trang. Bốn hàng cũng cùng dạng với ván cờ ở L01-1-05: nhiều nước, kết quả ở cuối.

---

## Góp ý theo trang

### L01-1-01 — Bìa
- Ổn.
- Nhỏ (văn phong): tên tiếng Anh "reinforcement learning" lần đầu xuất hiện ở L01-2-07. Có thể ghi "(Reinforcement Learning)" thành một dòng nhỏ dưới tiêu đề lớn. Dòng phụ đề một dòng không đổi.

### L01-1-02 — Tiên quyết và quy ước
- Xem cách A ở mục "Những chỗ cần sửa trước hết".
- Nhỏ: "X 4, O 9: đánh ô 4, ô 9" vẫn có thể đọc thành X đánh cả hai ô. Hình bàn cờ đã gỡ được phần lớn, nên có thể để nguyên.

### L01-1-03 — Mục tiêu
- Ổn.

### L01-1-04 — Nội dung
- Hai nhãn mũi tên mới làm tốt việc của chúng:
  - "không biết O" (4→5) nối với vế đầu của câu hỏi trung tâm.
  - "bỏ sót nước tốt" (5→6) là giới hạn mở mạch cải tiến.
- **Trực quan hóa (nhỏ).** Ghi "hết ván mới biết" (4 âm tiết) lên mũi tên 2→3, trùng nhãn hình ở L01-1-05. Khi đó sơ đồ mang đủ cả hai vế của câu hỏi ở L01-1-10. Trang "Nội dung" có trần 60 nên đủ chỗ.
- Nhỏ: khối 1 ghi "Bài toán" mà danh sách ghi "1. Mở đầu". Đổi chữ trong khối thành "Mở đầu: bài toán" để sinh viên khớp khối với dòng.

### L01-1-05 — Bài toán
- Ổn. Hình và hai dòng "Đầu vào", "Đầu ra" đủ để phát biểu bài toán.
- Nhỏ: luật thắng vẫn chưa thấy trên trang. Ở bàn mờ "?", vẽ mờ ba quân thẳng hàng có nét gạch nối, không tốn âm tiết.

### L01-1-06 — Thế cờ p và bốn nước
- Sửa tốt. Nhãn "X chưa thắng ngay" khớp với giả thiết "X thắng ngay nếu được" ở L01-1-07.
- Dòng "Ba nước kia: X thắng hay không tùy nước của O" dẫn thẳng sang cây trò chơi. Không góp ý thêm.

### L01-1-07 — Cây trò chơi
- **Liên kết ví dụ–toán: đã đạt.** Có công thức tổng quát, ngoặc ghi số, có Z, và khung đứt quanh X 1.
- **Trực quan hóa: tô màu, nối với phần sau của bài.**
  - Tô 𝔼[W | Z = z], ngoặc "1, 1, 0" và ba số 1, 1, 0 của dòng thay số bằng màu \tB ("về sau"). Đó là màu mà L01-4-05 dùng cho đúng phép tính này ("0 + ⅓(1 + 1 + 0)") và L01-4-06 dùng cho "giá trị sau nước O".
  - Để ⅓ không màu, như ở L01-4-05.

  Khi đến mạch 4, sinh viên nhận ra ngay cùng một phép tính, giờ thêm số hạng thưởng.
- Nhỏ: nhãn z.
  - Dưới ba số hạng ⅓·1, ⅓·1, ⅓·0, thêm ngoặc nhỏ ghi O 4, O 6, O 9 để z không phải đoán qua thứ tự.
  - Chữ trong KaTeX không tính âm tiết, và các nhãn này là nhãn toán, không phải chữ thay thế.
- Nhỏ: nền tô ở X 9.
  - Nền tô X 9 và khung X 1 đang hiện cùng lúc. Có thể làm nhạt nền X 9 ở lượt bấm 1.
  - Hoặc cho nền tô X 9 chỉ hiện từ một lượt bấm sau, khi ý "nước lớn nhất" cần tới.
- Nhỏ: "𝔼[W] là xác suất thắng" có thể thêm dòng chứng minh ngắn 1·Pr(W = 1) + 0·Pr(W = 0) = Pr(X thắng).
  - Trang đang ở khoảng 30/30 âm tiết, nên chỉ thêm được dưới dạng công thức hiển thị thứ hai.
  - Nếu tác giả thấy chật, để nguyên: dòng đầu của L01-1-02 đã đủ để tự suy.

### L01-1-08 — Cây trò chơi cần biết cách chơi của O
- Xem mục 1 và mục 2 ở trên.
- Đã kiểm lại số liệu, đúng cả ba hàng.
  - Hàng "thắng ngay" không nói O làm gì khi chưa thắng ngay được. Với X 9, kết quả không phụ thuộc điều đó vì X có hai đường dọa, nên bảng vẫn đúng.

### L01-1-09 — Ứng dụng
- Xem mục 3 ở trên.

### L01-1-10 — Vấn đề trung tâm
- Đúng NT11. Câu hỏi khớp hai khó khăn ở L01-1-05 và L01-1-08. Không góp ý.

---

## Câu hỏi cho tác giả

Các câu dưới đây không tính vào điểm.

1. Ở L01-1-09, nếu tác giả muốn giữ bản đổi cột bằng chữ (cột "Hành động" và cột "Đánh giá, đến khi" với "hết ván", "trễ nhiều khung hình", "hết câu trả lời"), trang sẽ vượt trần 40 âm tiết. Nếu không chấp nhận vượt trần, cột hình dòng thời gian ở mục 3 là cách thay thế nằm trong luật.
2. "Tic-tac-toe" và "backgammon" đang để nguyên tiếng Anh. Tác giả coi đây là tên riêng, hay muốn ghi "cờ ca-rô 3×3 (Tic-tac-toe)" ở L01-1-05? Nếu chọn cách sau, trang tăng khoảng 4 âm tiết.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: lý do của mạch ("không biết O", "hết ván mới biết") kể lại được từ L01-1-05, L01-1-08 và L01-1-10, nhưng cầu nối "trung bình → ước lượng từ ván" (L01-1-08) và "đánh giá đến sau" (L01-1-09) vẫn cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: ý 2 nay kể lại được đầy đủ (khung X 1 khớp với công thức, mỗi loại lá có lý do), nhưng theo luật chấm, điểm 9 cần cả mục Kể lại đầy đủ, mà ý 1 còn hai chỗ không rút ra được (L01-1-08, L01-1-09). |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: đúng trình tự NT-RL-14, chỗ chuyển L01-1-06 → L01-1-07 đã có lý do; còn hàng "ô nhỏ nhất" hiện mà câu hỏi không hỏi, và bảng L01-1-09 chưa khớp tiêu đề. |
| Trực quan hóa | 8,5 | Mốc 8–9: hình ở L01-1-05, L01-1-06, L01-1-07 và sơ đồ có nhãn ở L01-1-04 mang ý chính; còn công thức chưa tô màu khớp cây, bảng L01-1-08 in đậm không nhất quán, và quá trình "đánh giá đến sau" ở L01-1-09 chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 9 | Mốc 9: ý 3 làm được đầy đủ (W, Z, Pr(Z = z) = ⅓, 𝔼[W \| Z = z] = 1, 1, 0 đều có nghĩa trên L01-1-07, kèm dòng thay số); các góp ý còn lại về nhãn z và dòng 𝔼[W] = Pr(X thắng) chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: X 9 tốt nhất có cả trực giác (đường dọa) lẫn dòng tính (cây), "con số đổi theo O" có bảng ba hàng làm chứng. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước của cây trò chơi (chia theo Z, trọng số theo giả thiết, giá trị lá là W, cộng có trọng số, chọn lớn nhất theo Đầu ra) gắn với kỳ vọng toàn phần ở L01-1-02 hoặc với Đầu ra ở L01-1-05; bước "ước lượng từ ván" là hướng sang mạch sau, đã tính ở Ý đồ. |
