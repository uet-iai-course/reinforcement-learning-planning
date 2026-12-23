# Nhận xét của Claude CLI (thay Codex): mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-c.html` tại `d91b2a0` cộng thay đổi chưa commit; 12 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-05b, L01-5-06, L01-5-07, L01-5-08, L01-5-10, L01-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach5-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học giá trị thế cờ bằng sai phân thời gian" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-c.html#/5

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L01-5-00, L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-05b, L01-5-06, L01-5-07, L01-5-08, L01-5-10, L01-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Mạch 5, "Học giá trị thế cờ bằng sai phân thời gian" (L01-5-00 … L01-5-11)

## Kể lại như sinh viên

Tôi đóng vai sinh viên đã học Mạch 1–4 và chỉ đọc mặt 12 trang chiếu.

### 1. Ý đồ của phần này

Mạch 4 dừng ở phân tích một bước (4.1). Công thức này cho giá trị của từng nước nhưng cần cách chơi σ của O, mà X không biết (L01-5-01, "Nhắc lại:"). O chỉ dựa vào thế cờ sau nước đi, nên mạch này ghi (4.1) thành một bảng V trên các thế cờ đó và học bảng từ chính các ván đã chơi. Thay vì lấy kỳ vọng theo mô hình, mạch dời giá trị cũ một phần về phía giá trị của thế cờ thật sự tới tiếp. Mạch đi qua các bước: bảng và khởi tạo → ý tưởng "dời về" → một lần cập nhật tính tay → công thức (5.1) → thuật toán → chạy tay → cài đặt → đánh giá → câu hỏi. Câu hỏi cuối cho thấy sau hai ván, ô 9 chưa được thử và vẫn giữ 0,5.

Phần này kể lại được trọn vẹn từ L01-5-01 và L01-5-02. Đây là chỗ khá hơn hẳn bản trước.

### 2. Thuật toán: học giá trị thế cờ (TD, luôn tham lam)

**Ý tưởng trong một câu.** Mỗi khi X chọn nước kế, dời giá trị của thế cờ X để lại ở lượt trước một phần α về phía giá trị của thế cờ vừa chọn. Nếu O kết thúc ván thì dời về phía 0.

**Các bước, kể bằng lời:**
- Bắt đầu với bảng rỗng, chơi N ván. Mỗi ván bắt đầu khi chưa có thế cờ trước.
- Đến lượt X, thử từng ô trống. Thế cờ nào chưa có trong bảng thì ghi giá trị ban đầu: X thắng ghi 1, bàn đầy ghi 0, còn lại 0,5. Sau đó chọn ô có giá trị lớn nhất; nếu bằng nhau thì lấy ô số nhỏ nhất.
- Nếu đã có thế cờ trước, tính sai số: giá trị của thế cờ vừa chọn trừ giá trị của thế cờ trước. Rồi cộng α lần sai số vào giá trị của thế cờ trước. Chú thích "(5.1), s̃′ = s̃" nói rõ đây là công thức nào.
- Nếu nước của X kết thúc ván thì dừng, giá trị 1 hoặc 0 giữ nguyên.
- O đánh. Nếu O kết thúc ván (O thắng hoặc bàn đầy), dời giá trị của thế cờ X vừa chọn về 0 rồi dừng. Nếu không, thế cờ vừa chọn trở thành thế cờ trước, quay lại lượt X.

**Vì sao giải được vấn đề.** Không bước nào cần σ, vì nước của O lấy từ ván thật (hình L01-5-02 ghi "O 6: ? O 9: ? không cần biết O"). Thua thì giá trị giảm (0,5 → 0,25), thắng thì tăng (0,5 → 0,75). Nhận xét ở L01-5-08 nói các lần lên và xuống triệt tiêu nhau khi V bằng trung bình mục tiêu.

**Khác phương pháp trước.** Phân tích một bước tính trung bình trên mọi nước của O theo mô hình. Thuật toán này chỉ dùng một nước thật mỗi lần và mỗi lần chỉ dời một phần quãng đường.

**Chỗ không kể lại được:**
- **Vì sao mục tiêu là giá trị của thế cờ X chọn ở lượt sau.** Theo (4.1), "giá trị sau" là giá trị của thế cờ sau nước O (ví dụ q), nhưng bảng chỉ ghi giá trị của thế cờ sau nước X. Trang không nói rằng X chọn tham lam nên V(s̃′) là số lớn nhất ở q, và vì vậy thay được "giá trị sau" của (4.1). Dòng "s̃′: thế cờ vừa chọn" chỉ nói s̃′ *là gì*, không nói *vì sao dùng được*. Không rút ra được từ trang chiếu (L01-5-04). Ý này chỉ có ở L01-6-04, mạch sau.
- **"Trung bình mục tiêu" là con số nào.** Nhận xét ở L01-5-08 cho biết V dừng ở đâu nhưng không nói chỗ dừng đó chính là vế phải của (4.1) với O thật. Một sinh viên giỏi có thể tự nối với kết luận ở L01-1-08 ("trung bình kết quả theo O"), nhưng trang không nối. Không rút ra được từ trang chiếu (L01-5-08).
- **Thuật toán này có chắc học đúng không.** Trang L01-5-08 mang tiêu đề "Hội tụ: …" nhưng không có dòng kết luận hay điều kiện nào về hội tụ. Câu "Lưu ý: … không chắc hội tụ" của bản trước đã bị bỏ hẳn. L01-5-10 chỉ gợi ý ("ô 9 chưa thử, vẫn 0,5") mà không nói đó là giới hạn. Không rút ra được từ trang chiếu (L01-5-08, L01-5-10).
- **"Theo kịp O đổi dần".** Bài toán đặt O cố định (L01-1-05, L01-3-07). Trường hợp O đổi dần xuất hiện lần đầu ở L01-5-08, không có ví dụ. Kể lại được câu chữ, nhưng không rút ra được từ trang chiếu vì sao bước học dưới 1 lại giúp theo kịp.
- **Vì sao mạch kết bằng bài tập đối xứng.** Mạch chưa nói gì về kích thước bảng, nên Bài tập 01.16 không có chỗ móc (L01-5-11).

### 3. Các công thức chính

**L01-5-01: V = (1) 1 + (2) 0 = 1.**
- (1) là thưởng của nước X vừa thắng.
- (2) là giá trị sau đó; ván đã hết nên bằng 0.
- Kết quả: thế cờ X vừa thắng được ghi sẵn 1 trong bảng. Dòng "Bàn đầy 0; chưa biết: 0,5" cho hai giá trị ban đầu còn lại.
- Kể được.

**L01-5-03: một cập nhật tính tay.**
- Mục tiêu là thưởng 0 cộng giá trị sau 0, vì ván đã hết.
- Sai số là 0 trừ 0,5, bằng −0,5.
- Giá trị mới bằng 0,5 cộng nửa lần sai số, tức 0,25.
- Kể được. Có một chỗ lệch màu: số 0 (mục tiêu) trong dòng "sai số: 0 − 0,5" để màu đen, trong khi ở (5.1) mục tiêu có màu xanh dương.

**L01-5-04: (5.1).**
- (1) V(s̃): ước lượng cũ của thế cờ trước.
- (2) α: phần quãng đường được dời. L01-5-03 có "dời nửa đường".
- (3) V(s̃′): mục tiêu, là giá trị của thế cờ vừa chọn.
- (4) Sai số TD: mục tiêu trừ ước lượng cũ. Dấu của nó cho biết giá trị được dời lên hay xuống. "Trực quan." nói đây là hiệu của hai ước lượng ở hai thời điểm.
- Kết quả: giá trị mới nằm giữa giá trị cũ và mục tiêu.
- Dòng thay số đã tô màu theo số hạng. Câu "V = 1 gồm thưởng" giải thích được vì sao (5.1) không có số hạng thưởng riêng. Đây là cải thiện rõ so với bản trước.

Chỗ hụt của (5.1):
- Trường hợp không có s̃′ vì O kết thúc ván (mục tiêu 0) không có trên L01-5-04. Phải lấy từ L01-5-03 hoặc từ listing.
- Dòng thay số không nêu thế cờ nào được cập nhật (s̃₄). Phải đối chiếu với hình ở L01-5-02.
- Nghĩa của (3) so với (4.1): không rút ra được từ trang chiếu (đã nêu ở mục 2).

**L01-5-08: "Lên, xuống triệt tiêu khi V bằng trung bình mục tiêu".**
- Câu này có trực giác nhưng không có dòng lý do. Lý do là: trung bình thay đổi bằng α nhân (trung bình mục tiêu − V).
- Không rút ra được từ trang chiếu vì sao câu này đúng và nó nghĩa là gì so với (4.1).

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| "Nhắc lại: (4.1) cần σ của O, X không biết σ" | L01-5-01 | Đã làm | Tốt. Ý đồ giờ kể lại được ngay từ trang đầu. |
| Khởi tạo có lý do ("chưa biết: 0,5") | L01-5-01 | Đã làm | Tốt. |
| (Tác giả tự thêm) "O chỉ dựa vào s̃ₐ, nên (4.1) ghi được thành bảng V(s̃ₐ)" | L01-5-01 | Mới | Tốt: lý do có bảng giờ nằm trên mặt trang, đúng tinh thần "từ lý thuyết đến thuật toán". Ký hiệu s̃ₐ chưa được định nghĩa ở trang này. |
| Sửa câu "lùi thêm một nước" | L01-5-02 | Đã làm (cách 1) | "Mỗi cập nhật, kết quả lùi một nước" khớp với hình. |
| Nhãn (3) "lấy từ ván; 0 nếu O kết thúc ván" | L01-5-04 | Chưa làm | Trường hợp mục tiêu 0 vẫn không có trên trang phát biểu. |
| Dòng "Diễn giải:" nối V(s̃′) với nước tham lam và (4.1) | L01-5-04 | Chưa làm | Đây là chỗ hụt lớn nhất còn lại (xem mục 2). |
| Thưởng đã nằm trong V = 1 | L01-5-04 | Làm một phần | "V = 1 gồm thưởng" đủ ý, nhưng câu bị nén, đọc hơi khó. |
| Dòng thay số tô màu và nêu V(s̃₄) | L01-5-04 | Làm một phần | Đã tô màu. Chưa nêu s̃₄. Vẫn dùng trước con số 0,75 của lượt chạy tay. |
| Hình trục số cho (5.1) | L01-5-04 | Chưa làm | Xem đề xuất mới ở Ưu tiên 2: đặt hình này ở L01-5-03 để không vượt trần chữ. |
| Điểm dừng nối với (4.1) | L01-5-08 | Làm một phần | Đã có trực giác "lên, xuống triệt tiêu". Chưa nối với (4.1), chưa có dòng lý do. |
| "Chệch" có số | L01-5-08 | Làm một phần | Đã nêu nguồn chệch (0,5 khởi tạo), chưa có số. |
| Chi phí | L01-5-08 | Làm một phần | Có "ba phép tính", thiếu bộ nhớ (một ô cho mỗi thế cờ). |
| Sửa câu "Lưu ý: … không chắc hội tụ" | L01-5-08 | Bị bỏ hẳn | Trang "Hội tụ:" giờ không còn kết luận nào về bảo đảm. Đây là điểm trừ mới. |
| Hình phương sai và bước học | L01-5-08 | Chưa làm | Tác giả thêm dòng chữ "Bước học dưới 1…" thay cho hình. |
| Ghi lý do chọn ở hàng 1 của bảng chạy tay | L01-5-06 | Chưa làm | Chấp nhận được: dòng đầu "V(s̃₁) = 0,25, còn lại 0,5" đủ để suy ra. |
| Thay "O cố định" bằng kịch bản O 9 rồi O 1; bỏ nhãn "Khóa:", "Kiểm:" | L01-5-07 | Đã làm | Tốt. |
| Sửa Đầu ra; dời chú thích "▷ chưa có thế cờ trước" | L01-5-05 | Làm một phần | Đầu ra đã đúng. Chú thích vẫn nằm ở dòng "lặp N lần". Các chú thích mới ("(5.1), s̃′ = s̃", "giữ 1 hoặc 0", "O thắng, bàn đầy") rất tốt. |
| Lời giải nêu giới hạn để nối sang Mạch 6 | L01-5-10 | Làm một phần | Có "ô 9 chưa thử, vẫn 0,5", nhưng chưa nói đây là giới hạn. |
| Bỏ dòng dẫn, đổi từ khóa | L01-5-00 | Đã làm | Đúng NT-RL-18. |

Tóm lại: các sửa chữa về chữ và luật đã làm gần hết và làm tốt (L01-5-00, 5-01, 5-02, 5-05, 5-07). Còn ba nhóm chưa làm:
- nối mục tiêu V(s̃′) với (4.1) qua nước tham lam (L01-5-04);
- đánh giá có kết luận và có lý do (L01-5-08);
- các hình đề xuất.

## Kiểm trình tự theo NT-RL-14

| Bước theo luật | Trang | Nhận xét |
|---|---|---|
| Vấn đề | L01-5-01 | Có, đã rõ. Trang vẫn dồn ba phần tử (bảng, giá trị của thế cờ kết thúc, khởi tạo). |
| Trực giác | L01-5-02 | Đúng chỗ, hình tốt. |
| Ý tưởng kèm một cập nhật tính tay | L01-5-03 | Đúng chỗ, hiện dần. Hình dễ đọc nhầm (xem Ưu tiên 2). |
| Phát biểu | L01-5-04 | Đúng chỗ. Thiếu nghĩa của mục tiêu và trường hợp mục tiêu 0. |
| Listing đủ bước, chia hàm con | L01-5-05, 5-05b | Đủ; ba hàm con có tên; chú thích nối với (5.1). |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Đúng chỗ. Hình bên phải không có lượt bấm nên lộ kết quả 0,75 trước bảng. |
| Cài đặt | L01-5-07 | Có, đủ ý. |
| Đánh giá (điểm bất động, điều kiện hội tụ, chệch–phương sai, chi phí) | L01-5-08 | **Lệch:** không có điều kiện hội tụ hay bảo đảm; chi phí thiếu bộ nhớ; điểm bất động không có lý do. |
| "Câu hỏi:" | L01-5-10 | Có. |
| "Bài tập: …" cuối mạch | L01-5-11 | Có, không có lời giải trên trang. Trong mạch không có ý nào móc tới bài này. |

Các chỗ lệch tính vào **Mạch dẫn dắt**:
- L01-5-08 thiếu bước "điều kiện hội tụ" của phần đánh giá.
- L01-5-11 không có móc: chi phí bộ nhớ chưa từng được nêu.
- L01-5-04 dùng trước con số 0,75 của lượt chạy tay.

## Góp ý theo trang (xếp theo ưu tiên)

### Ưu tiên 1: sửa những chỗ sinh viên không kể lại được

**L01-5-04: nghĩa của mục tiêu.** Tiêu chí: Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán. Trang đang sát trần 40 âm tiết, nên đổi chữ chứ không thêm:
- Thay "s̃′: thế cờ vừa chọn." và "Trực quan. Sai số: hiệu hai ước lượng." bằng một dòng: **"Diễn giải: s̃′ là thế cờ X chọn tham lam ở lượt sau, nên V(s̃′) thay giá trị sau của (4.1)."** (khoảng 20 âm tiết)
- Nhãn (3): "(3) mục tiêu, 0 khi O kết thúc".
- Đổi dòng thay số sang ván thua, tô màu theo số hạng, với số 0 (mục tiêu) màu xanh dương: "Ván 1: V(s̃₁) ← 0,5 + 0,5 (0 − 0,5) = 0,25". Cách này vừa minh họa trường hợp mục tiêu 0, vừa trả con số 0,75 về cho lượt chạy tay ở L01-5-06. Ý "thưởng nằm trong V = 1" đã có ở L01-5-01, nên không mất gì.
- Ước tính tổng khoảng 38–40 âm tiết.

**L01-5-08: đánh giá có lý do và có kết luận.** Tiêu chí: Cân bằng trực giác–chứng minh; Mạch dẫn dắt; Từ lý thuyết đến thuật toán. Trang đang khoảng 50 âm tiết, đúng trần.
- Thêm một công thức hiển thị (không tính âm tiết) làm dòng lý do cho Nhận xét: $\mathbb E[\Delta V(\tilde s)]=\alpha\big(\mathbb E[V(\tilde s')]-V(\tilde s)\big)$, bằng 0 khi và chỉ khi $V(\tilde s)=\mathbb E[V(\tilde s')]$. Nối thêm vào Nhận xét: "…, tức vế phải (4.1) với O thật" (+6 âm tiết).
- "Chệch" có số, lấy từ ví dụ chung: "mục tiêu V(s̃₁) = 0,5 khởi tạo, thật ⅔" (L01-1-07).
- Chi phí: "Mỗi cập nhật ba phép tính; bảng một ô mỗi thế cờ gặp". Câu này là móc cho Bài tập 01.16 (L01-5-11) và cho giới hạn "bảng quá lớn" ở L01-7-02.
- Để bù chỗ, chuyển dòng "Phương sai…" thành hình (xem Ưu tiên 2). Giữ "Bước học dưới 1: … theo kịp O đổi dần", vì L01-7-04 câu 3 dựa vào dòng này.

**L01-5-10: nói rõ giới hạn.** Tiêu chí: Mạch dẫn dắt; Ý đồ của mạch.
- Lời giải: "(B), lớn nhất; ô 9 thật ra thắng chắc (L01-1-08) nhưng chưa thử, vẫn 0,5."
- Nếu còn chỗ, thêm: "Bảo đảm: luôn tham lam thì không có." Như vậy trang này thay cho câu bảo đảm còn thiếu ở L01-5-08 và mở đúng giới hạn mà L01-6-01 bắt đầu.

### Ưu tiên 2: trực quan hóa

**L01-5-03: hình đang dễ đọc nhầm.** Tiêu chí: Trực quan hóa.
- Bốn bàn "sau X 1 … sau X 9" xếp ngang, giữa các bàn có mũi tên "O chọn →". Sinh viên dễ đọc thành một chuỗi nước đi theo thời gian, trong khi đây là bốn nước X có thể đi từ p.
- Đề xuất vẽ lại:
  - bên trái là thế cờ p, bốn nhánh tỏa ra như ở L01-1-06, mỗi nhánh một bàn nhỏ kèm ô giá trị 0,5;
  - nhánh X 1 kẻ viền đậm, nối tiếp "O 9 → O thắng → mục tiêu 0";
  - bên phải là một trục số 0 — 0,25 — 0,5 — 1: chấm tím ở 0,5 (giá trị cũ), chấm xanh dương ở 0 (mục tiêu), ngoặc "sai số −0,5", mũi tên xanh lá đi nửa đường tới 0,25 với nhãn "α = 0,5".
- Trục số này thực hiện đề xuất "trục số" của lần trước, ở trang đã có hình, nên không đẩy L01-5-04 vượt trần. Nhãn trên hình giữ ≤ 5 âm tiết.

**L01-5-08: hình phương sai và bước học** thay dòng "Phương sai…".
- Trục ngang: sáu lần X đi ô 1 từ p, với nước O lần lượt 9, 4, 6, 9, 4, 6; mục tiêu tương ứng 0, 1, 1, 0, 1, 1.
- Trục dọc: V(s̃₁).
- Đường α = 0,5: 0,5 → 0,25 → 0,625 → 0,81 → 0,41 → 0,70 → 0,85.
- Đường α = 0,1: 0,5 → 0,45 → 0,505 → 0,55 → 0,50 → 0,55 → 0,59.
- Vạch ngang nét đứt ở ⅔, nhãn "thật ⅔".
- Hình này chứa cả ba ý của trang: lên xuống triệt tiêu, phương sai, bước học bớt dao động. Về trần chữ của trang có hình, xem Câu hỏi cho tác giả.

**L01-5-06: hình chạy tay hiện dần.**
- Hình bên phải không có lượt bấm, nên "0,5 → 0,75, đổi" hiện ngay khi vào trang, trước hàng 4 của bảng.
- Đề xuất cho các phần của hình (X 4, O 1, X 6, mũi tên "dời về") hiện cùng lượt bấm với hàng tương ứng.
- Màu mũi tên "dời về" ở đây là đỏ, ở L01-5-02 là xanh dương; nên dùng một màu.

### Ưu tiên 3: tinh chỉnh

- **L01-5-01.** Định nghĩa s̃ₐ ngay lần đầu: "O chỉ dựa vào thế cờ sau nước a, s̃ₐ, nên …" (+4 âm tiết, trang khoảng 40).
- **L01-5-04.** Câu "X 6 thắng, V = 1 gồm thưởng:" bị nén, đọc khó. Nếu không đổi sang ván thua như đề xuất ở trên, ít nhất ghi "V(s̃₄) ←" ở đầu dòng thay số.
- **L01-5-05.** Dời chú thích "▷ chưa có thế cờ trước" xuống dòng lời gọi CHƠI-MỘT-VÁN(s₀, không có).
- **L01-5-07.** "Sửa khi X chọn nước kế" nên nói rõ sửa gì: "Sửa V của thế cờ trước khi X chọn nước kế."
- **L01-5-03.** Công thức cuối trang nằm sát chân trang. Kiểm lại ở độ phân giải nhỏ hơn.

## Câu hỏi cho tác giả

1. **L01-5-08 và luật "≤ 1 phần tử mới mỗi trang".** NT-RL-14 đòi phần đánh giá có điểm bất động, điều kiện hội tụ, chệch–phương sai và chi phí. Ở bài khái niệm, tất cả dồn vào một trang. Deck đang ở trần 72 trang (Mạch 1–7: 10, 9, 9, 13, 12, 12, 7), nên không tách được nếu không bỏ một trang khác. Trang "Hội tụ:" có được miễn luật này không? Tôi không trừ điểm cho chỗ này.
2. **Trần chữ của trang "Hội tụ:" khi có hình.** Luật cho trang "Hội tụ:" trần 50 và trang có hình trần 30. Nếu L01-5-08 thêm hình phương sai, trần nào áp dụng? Nếu là 30, đề xuất hình ở trên phải đi kèm việc chuyển dòng "Chệch" sang ghi chú, và như vậy lại mất một ý luật đòi. Tôi không trừ điểm Trực quan hóa cho phần chỉ sửa được bằng cách vượt trần.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề và lý do giờ kể được từ L01-5-01/5-02, nhưng mục Kể lại chưa đầy đủ (ý 2 còn chỗ hụt) nên chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước kể được bằng lời, khớp listing và lượt chạy tay; còn bước then chốt "vì sao mục tiêu là V của thế cờ X chọn tham lam ở lượt sau" không có trên L01-5-04. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự khớp NT-RL-14, nhưng L01-5-08 thiếu điều kiện hội tụ hay bảo đảm, L01-5-11 không có móc trong mạch, L01-5-04 dùng trước kết quả chạy tay. |
| Trực quan hóa | 8 | Mốc 8: hình ở L01-5-02 và 5-06 mang ý chính, nhưng hình L01-5-03 dễ đọc thành chuỗi, phép dời α phần đường và độ chệch, phương sai (L01-5-08) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi số hạng của (5.1) có nhãn, màu và dòng thay số; còn trường hợp mục tiêu 0 và nghĩa của V(s̃′) so với (4.1) chưa có trên L01-5-04. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: điểm dừng có trực giác "lên, xuống triệt tiêu" nhưng không có dòng lý do và không nối với (4.1); "Chệch" không có số (L01-5-08). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: L01-5-01 nối bảng với (4.1) và listing chú thích "(5.1), s̃′ = s̃"; còn bước lấy V(s̃) của nước tham lam làm mục tiêu chưa gắn với tính chất nào trên trang. |
