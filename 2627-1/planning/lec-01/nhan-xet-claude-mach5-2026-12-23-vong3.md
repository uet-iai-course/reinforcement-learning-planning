# Nhận xét của Claude CLI (thay Codex): mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-e.html` tại `d91b2a0` cộng thay đổi chưa commit; 12 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-05b, L01-5-06, L01-5-07, L01-5-08, L01-5-10, L01-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học giá trị thế cờ bằng sai phân thời gian" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-e.html#/5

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
# Nhận xét bản sửa (vòng 3): Mạch 5 "Học giá trị thế cờ bằng sai phân thời gian" (L01-5-00 … L01-5-11)

## Kể lại như sinh viên

Tôi đóng vai sinh viên đã học Mạch 1–4 và chỉ đọc mặt 12 trang chiếu.

### 1. Ý đồ của phần này

Mạch 4 kết thúc ở chỗ phân tích một bước (4.1) cho giá trị từng nước nhưng cần cách chơi σ của O, mà X không biết (L01-5-01 "Nhắc lại:", nối với L01-4-12). Nước của O chỉ phụ thuộc thế cờ sau nước đi, nên mỗi nước a ứng với một ô V(s̃ₐ) trong bảng. Mạch này học bảng đó từ chính các ván đã chơi. Sau mỗi nước, giá trị của thế cờ trước được dời một phần về phía giá trị của thế cờ thật sự tới tiếp trong ván, hoặc về 0 nếu O kết thúc ván. Cách này thay cho việc lấy kỳ vọng theo mô hình (L01-5-02).

Mạch đi theo thứ tự: bảng và khởi tạo → ý tưởng "dời về" → một cập nhật tính tay trên ván thua → công thức (5.1) → thuật toán ba hàm con → chạy tay ván thắng → cài đặt → điểm dừng, chệch, phương sai, chi phí → câu hỏi. Câu hỏi cuối cho thấy sau hai ván, X vẫn chưa thử ô 9 dù ô 9 thắng chắc.

Phần này kể lại được từ L01-5-01 và L01-5-02. Chỉ còn thiếu một kết luận rõ ràng về việc thuật toán có bảo đảm hay không (xem mục 2).

### 2. Thuật toán: học giá trị thế cờ (TD, luôn tham lam)

**Ý tưởng trong một câu.** Mỗi khi X chọn nước kế, giá trị của thế cờ X để lại ở lượt trước được dời một phần α về phía giá trị của thế cờ vừa chọn. Nếu O kết thúc ván thì giá trị đó được dời về 0.

**Các bước, kể bằng lời:**
- Bắt đầu với bảng rỗng và chơi N ván. Đầu mỗi ván chưa có thế cờ trước.
- Đến lượt X, thử từng ô trống theo thứ tự tăng dần. Thế cờ nào chưa có trong bảng thì ghi giá trị ban đầu: X thắng ghi 1, bàn đầy ghi 0, còn lại 0,5. Sau đó chọn thế cờ có giá trị lớn nhất; nếu bằng nhau thì lấy ô số nhỏ nhất.
- Nếu đã có thế cờ trước thì tính sai số TD: giá trị của thế cờ vừa chọn trừ giá trị của thế cờ trước. Cộng α lần sai số vào giá trị của thế cờ trước.
- Nếu nước của X kết thúc ván thì dừng. Giá trị 1 hoặc 0 của thế cờ cuối giữ nguyên.
- Đến lượt O. Nếu O kết thúc ván (O thắng hoặc bàn đầy), dời giá trị của thế cờ X vừa chọn về 0 rồi dừng. Nếu chưa kết thúc, thế cờ vừa chọn trở thành thế cờ trước và quay lại lượt X.

**Vì sao giải được vấn đề.**
- Không bước nào cần σ: nước của O lấy từ ván thật (hình L01-5-02: "O 6: ? O 9: ? không cần biết O").
- Thua thì giá trị giảm (0,5 → 0,25), thắng thì tăng (0,5 → 0,75).
- Hình mới ở L01-5-08 cho thấy V của nước X 1 bị kéo xuống khi O đánh 9, kéo lên khi O đánh 4 hoặc 6, và dừng ở 2/3. Đây đúng là con số của cây trò chơi ở L01-1-07. Như vậy thuật toán học được số (4.1) mà không cần biết O.

**Khác phương pháp trước.** Phân tích một bước tính trung bình trên mọi nước của O theo mô hình. Thuật toán này chỉ dùng một nước thật mỗi lần và mỗi lần chỉ dời một phần quãng đường.

**Chỗ không kể lại được:**
- **Vì sao V(s̃′) đứng được ở chỗ "giá trị sau nước O" của (4.1).** Dòng "Trực quan." mới ở L01-5-04 ("s̃′: X chọn tiếp trong ván thật, thay kỳ vọng (4.1)") đã cho kể được nửa đầu: một mẫu thật thay cho kỳ vọng. Nửa sau vẫn thiếu: X chọn s̃′ *tham lam*, nên V(s̃′) là số lớn nhất ở thế cờ sau nước O, tức là ước lượng giá trị của thế cờ đó. Trang cũng không nói V đang ước lượng xác suất thắng khi X chơi theo cách nào. Không rút ra được từ trang chiếu (L01-5-01, L01-5-04). Ý này chỉ có ở L01-6-04, mạch sau.
- **Mục tiêu là một ước lượng, không phải kết quả ván.** Mọi mục tiêu trong mạch đều là kết quả cuối ván: 0 ở L01-5-03, 1 (thế cờ X vừa thắng) ở L01-5-06. Sinh viên chưa thấy một cập nhật nào có mục tiêu là một ước lượng còn sai, nên không phân biệt được cách này với "chờ hết ván rồi dời về kết quả". Câu "Chệch: mục tiêu còn 0,5 khởi tạo" vì thế không có trường hợp cụ thể. Không rút ra được từ trang chiếu (L01-5-08).
- **Thuật toán có bảo đảm học đúng không.** Trang L01-5-08 mang tiêu đề "Hội tụ: …" nhưng không có dòng kết luận hay điều kiện nào. L01-5-10 chỉ gợi ý ("ô 9 thắng chắc nhưng chưa thử"). Câu "không có bảo đảm" chỉ xuất hiện ở L01-7-02. Không rút ra được từ trang chiếu (L01-5-08, L01-5-10).
- **"V dừng" mâu thuẫn với "một ván kéo xa".** Với α = 0,5, chỉ một ván thua đã kéo V từ 0,5 xuống 0,25 (chính hình L01-5-08 ghi điều này). Vậy V không dừng mà dao động quanh 2/3. Trang không nói 2/3 là điểm mà *thay đổi trung bình* bằng 0. Trọng số 1/3 và 2/3 (O chọn đều) cũng không có trên trang. Sinh viên phải tự nối với L01-1-07.
- **"Bước học dưới 1: … theo kịp O đổi".** Bài toán đặt O cố định (L01-1-05, L01-3-07). Theo kịp O đổi lại là tác dụng của bước học *giữ hằng* (không giảm về 0), không phải của bước học dưới 1: với α = 1, V nhảy ngay tới mục tiêu mới. Không rút ra được từ trang chiếu, và dễ hiểu sai (L01-5-08).
- **Vì sao mạch kết bằng bài tập đối xứng.** Mạch chưa nói gì về kích thước bảng hay bộ nhớ, nên Bài tập 01.16 không có chỗ móc (L01-5-11).

### 3. Các công thức chính

**L01-5-01: V = (1) 1 + (2) 0 = 1.**
- (1) là thưởng của nước X vừa thắng.
- (2) là giá trị sau đó, bằng 0 vì ván đã hết.
- Kết quả: thế cờ X vừa thắng có sẵn giá trị 1 trong bảng. "Bàn đầy 0; chưa biết: 0,5" cho hai giá trị ban đầu còn lại.
- Kể được.

**L01-5-03: một cập nhật tính tay.**
- Mục tiêu là thưởng 0 cộng giá trị sau 0, vì ván đã hết.
- Sai số là 0 − 0,5 = −0,5.
- Giá trị mới bằng 0,5 cộng nửa lần sai số, tức 0,25.
- Trục số mới vẽ đủ: mục tiêu ở 0, giá trị cũ ở 0,5, ngoặc "sai số", mũi tên "nửa đường".
- Kể được trọn vẹn. Hai chỗ nhỏ: chấm rỗng ở 0,25 chưa có nhãn; số 0 trong dòng "sai số: 0 − 0,5" vẫn màu đen, trong khi ở (5.1) mục tiêu màu xanh dương.

**L01-5-04: (5.1).**
- (1) V(s̃): ước lượng cũ của thế cờ trước.
- (2) α: bước học, tức phần quãng đường được dời.
- (3) V(s̃′): mục tiêu; bằng 0 khi O kết thúc ván. Nhãn mới này đã lấp được chỗ hụt của bản trước.
- (4) Sai số TD: mục tiêu trừ ước lượng cũ. Dấu của nó cho biết giá trị được dời lên hay xuống.
- Kết quả: giá trị mới nằm giữa giá trị cũ và mục tiêu.
- Dòng thay số "Ván thua: …" tô màu theo đúng số hạng, số 0 màu xanh dương. Dòng này không còn dùng trước con số 0,75 của lượt chạy tay.

Chỗ hụt của (5.1):
- Nghĩa của (3) so với "giá trị sau nước O" của (4.1): không rút ra được (đã nêu ở mục 2).
- Vì sao (5.1) không có số hạng thưởng như (4.1). Câu "V = 1 gồm thưởng" của bản trước đã bị bỏ. Muốn hiểu, sinh viên phải tự ghép L01-5-01 (V = 1 + 0) với L01-5-03 (mục tiêu = 0 + 0). Kể lại được, nhưng phải đoán.

**L01-5-05b: δ ← m − V(s̃); V(s̃) ← V(s̃) + α·δ.**
- Khớp từng dòng với (5.1); chú thích "▷ sai số TD" nối đúng tên.
- Tên biến m (mục tiêu) không được giải thích, nhưng đoán được.

**L01-5-08: "V dừng ở trung bình mục tiêu" kèm hình.**
- Hình cho thấy ba mục tiêu (O 9: 0; O 4, O 6: 1) và điểm dừng 2/3, nên kể được *chỗ* dừng.
- Không có dòng lý do vì sao lên và xuống bù nhau đúng tại 2/3, tức (1/3)·α·(0 − V) + (2/3)·α·(1 − V) = 0. Cũng không có trọng số 1/3, 2/3 trên trang.

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Nhãn (3) "0 khi O kết thúc" | L01-5-04 | Đã làm | Tốt. Trường hợp mục tiêu 0 giờ có trên trang phát biểu. |
| Dòng thay số chuyển sang ván thua, tô màu, số 0 xanh dương | L01-5-04 | Đã làm | Tốt. Hết dùng trước 0,75; màu khớp với (5.1). |
| "Diễn giải:" nối V(s̃′) với nước tham lam và (4.1) | L01-5-04 | Làm một phần | "X chọn tiếp trong ván thật, thay kỳ vọng (4.1)" nói được ý lấy mẫu, nhưng chưa có chữ "tham lam" và chưa nói V(s̃′) thay *giá trị sau nước O*. Nhãn "Trực quan." cho một câu diễn giải; "Diễn giải:" hợp hơn. |
| Trục số cho phép dời α phần đường, đặt ở L01-5-03 | L01-5-03 | Đã làm | Rất tốt. Cây bốn nhánh từ p kèm trục số mục tiêu, cũ, sai số, nửa đường. Hình cũ dễ đọc thành chuỗi nước đi thì nay đã thay hẳn. |
| Điểm dừng nối với (4.1), có dòng lý do | L01-5-08 | Làm một phần | Hình trục số "điểm dừng 2/3" có lên, xuống theo nước O: trực giác đã có trên ví dụ. Vẫn chưa có dòng lý do; chữ "dừng" nay lệch với điểm "1 ván thua 0,25" trên chính hình. |
| Hình phương sai và bước học | L01-5-08 | Làm một phần | Điểm "1 ván thua" trên hình gợi được phương sai. Ảnh hưởng của α vẫn chỉ là chữ. |
| "Chệch" có số | L01-5-08 | Chưa làm | Vẫn "mục tiêu còn 0,5 khởi tạo", không có trường hợp cụ thể. |
| Chi phí có bộ nhớ, móc cho Bài tập 01.16 | L01-5-08 | Chưa làm | Vẫn "Ba phép tính mỗi bước". |
| Kết luận về bảo đảm (thay câu "không chắc hội tụ" đã bỏ) | L01-5-08 / 5-10 | Chưa làm | Trang "Hội tụ:" vẫn không có kết luận. |
| Lời giải L01-5-10 nêu ô 9 thật ra thắng chắc | L01-5-10 | Đã làm | "ô 9 thắng chắc nhưng chưa thử, vẫn 0,5". Tốt, nhưng chưa gọi đây là giới hạn. |
| "Sửa V của thế cờ trước khi X chọn nước kế" | L01-5-07 | Đã làm, có lỗi mới | Câu đọc được hai nghĩa: "thế cờ trước, khi X chọn" (đúng) và "sửa trước khi X chọn" (sai thời điểm, vì listing dùng V(s̃) của nước *vừa chọn*). |
| Hình chạy tay hiện dần; thống nhất màu mũi tên "dời về" | L01-5-06 | Chưa làm | Trong `mach.md`, hình không có lượt bấm nên "0,5 → 0,75, đổi" lộ ngay. Mũi tên vẫn đỏ ở L01-5-06 và xanh dương ở L01-5-02. |
| Định nghĩa s̃ₐ ở lần đầu | L01-5-01 | Chưa làm | s̃ₐ chỉ được giải thích trong listing L01-5-05b. |
| Dời chú thích "▷ chưa có thế cờ trước" | L01-5-05 | Chưa làm | Vẫn nằm ở dòng "lặp N lần". |

Tóm lại, hai đề xuất trực quan hóa lớn đã làm và làm tốt (trục số L01-5-03, hình điểm dừng L01-5-08). L01-5-04 đã gọn và đúng màu. Còn ba nhóm chưa làm:
- nối mục tiêu với nước tham lam (L01-5-04);
- phần đánh giá có lý do, có trường hợp chệch cụ thể và có kết luận bảo đảm (L01-5-08, 5-10);
- chạy tay hiện dần (L01-5-06).

## Kiểm trình tự theo NT-RL-14 (bài khái niệm, vòng rút gọn có trang "Cài đặt")

| Bước theo luật | Trang | Nhận xét |
|---|---|---|
| Vấn đề | L01-5-01 | Có, rõ. Trang vẫn dồn bảng V, giá trị thế cờ kết thúc và khởi tạo. |
| Trực giác | L01-5-02 | Đúng chỗ, hình tốt. |
| Ý tưởng kèm một cập nhật tính tay | L01-5-03 | Đúng chỗ, hiện dần, nay có trục số. |
| Phát biểu | L01-5-04 | Đúng chỗ. Còn thiếu ý "tham lam" của mục tiêu. |
| Listing đủ bước, chia hàm con | L01-5-05, 5-05b | Đủ; ba hàm con có tên; chú thích nối với (5.1). |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Bảng hiện dần, hình thì không. |
| Cài đặt | L01-5-07 | Có, đủ ý; một câu đọc hai nghĩa. |
| Đánh giá | L01-5-08 | **Lệch:** tiêu đề "Hội tụ" nhưng không có kết luận hay điều kiện; điểm dừng không có lý do; chi phí thiếu bộ nhớ. |
| "Câu hỏi:" | L01-5-10 | Có. |
| "Bài tập: …" cuối mạch | L01-5-11 | Có, không lời giải. Không có móc trong mạch. |

Các chỗ lệch, tính vào **Mạch dẫn dắt**:
- L01-5-08 thiếu bước kết luận và điều kiện hội tụ. Vì vậy chỗ chuyển L01-5-08 → 5-10 → Mạch 6 thiếu lý do ("vì sao cần thăm dò" chỉ được gợi ý).
- L01-5-10 → 5-11: bài đối xứng không có móc, vì chi phí bộ nhớ chưa từng được nêu.

## Góp ý theo trang (xếp theo ưu tiên)

### Ưu tiên 1: sửa những chỗ sinh viên không kể lại được

**L01-5-04: nối mục tiêu với nước tham lam.** Tiêu chí: Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.

Trang khoảng 37–38 âm tiết, nên chỉ đổi chữ, không thêm dòng:
- Thay dòng "Trực quan." bằng: **"Diễn giải: s̃′ là nước tham lam kế tiếp, nên V(s̃′) thay giá trị sau nước O trong (4.1)."** Câu này khoảng 20 âm tiết, dài hơn câu cũ khoảng 6.
- Bù lại bằng cách bỏ "Ván thua:" (dòng thay số đã đủ rõ nhờ s̃₁ và số 0) và rút "(1) cũ, thế cờ trước" thành "(1) thế cờ trước". Tổng khoảng 40.
- Nếu muốn giữ chữ như cũ, thêm vào hình L01-5-02, dưới bàn "sau X 6" của ván 2, nhãn **"lớn nhất ở q"** (4 âm tiết, không tính). Như vậy ý tham lam được vẽ ra, còn L01-5-04 chỉ cần thêm hai chữ "tham lam".

**L01-5-08: điểm dừng có lý do, chệch có trường hợp cụ thể, bước học đúng vai.** Tiêu chí: Cân bằng trực giác–chứng minh; Hiểu trực quan thuật toán; Liên kết ví dụ–toán.
- **Dòng lý do** (công thức hiển thị, không tính âm tiết, tô màu như (5.1)):
  $\tfrac13\,\alpha(\tB{0}-V)+\tfrac23\,\alpha(\tB{1}-V)=0\iff V=\tfrac23$
  Sửa Nhận xét thành: "Nhận xét. Thay đổi trung bình bằng 0 tại trung bình mục tiêu." Câu này thay chữ "dừng" và khớp với điểm "1 ván thua".
- **Chệch có số, lấy từ ví dụ chung.** Sau X 4 và O 6, X còn ô 1 và ô 9, đều chưa thắng, nên đều được khởi tạo 0,5. X chọn ô 1 (ô nhỏ nhất), sau đó O đánh 9 thắng. Vậy mục tiêu của V(s̃₄) là 0,5, trong khi giá trị thật là 0. Viết: **"Chệch (bias): X 4, O 6 rồi X 1: mục tiêu 0,5 khởi tạo, thật 0."** Dòng này đồng thời là ví dụ duy nhất mà mục tiêu là một ước lượng chưa đúng. Nó lấp chỗ hụt "mục tiêu là ước lượng" ở mục 2.
- **Bước học:** "Bước học nhỏ: bớt dao động; giữ hằng: theo kịp O đổi." Giữ ý "theo kịp O đổi" vì L01-7-04 câu 3 dựa vào nó, nhưng gắn đúng vào bước học *hằng*.
- **Chi phí:** "Ba phép tính mỗi bước; một ô cho mỗi thế cờ đã gặp." Đây là móc cho Bài tập 01.16.
- **Để bù chỗ:** chuyển dòng "Phương sai…" thành nhãn trên hình (xem Ưu tiên 2). Ước tính trang còn khoảng 44 âm tiết, dưới trần 50 của trang "Hội tụ" (về trần 30 của trang có hình, xem Câu hỏi cho tác giả).

**L01-5-10: nêu kết luận bảo đảm.** Tiêu chí: Mạch dẫn dắt; Ý đồ của mạch.
- Thêm sau Lời giải: **"Bảo đảm: không có khi X luôn tham lam."** (khoảng 10 âm tiết; trang khoảng 26).
- Trang "Hội tụ" vẫn không có câu bảo đảm, nhưng câu hỏi ngay sau nó trả lời bằng ví dụ. Câu này cũng mở đúng giới hạn mà L01-6-01 bắt đầu, và khớp hàng "TD, tham lam: không có" ở L01-7-02.

### Ưu tiên 2: trực quan hóa

**L01-5-08: hình đã tốt, thêm hai lớp nhãn** (mỗi nhãn ≤ 5 âm tiết):
- Cạnh chấm "1 ván thua 0,25", thêm nhãn "một ván kéo xa". Nhãn này thay dòng chữ "Phương sai…".
- Thêm một chấm nhỏ ở 0,45 nhãn "α = 0,1" cạnh chấm 0,25 nhãn "α = 0,5". Cả hai là kết quả của cùng một ván thua (0,5 + 0,1·(0 − 0,5) = 0,45). Hai chấm này cho thấy bước học nhỏ thì bị kéo ít.
- Dưới "điểm dừng 2/3", thêm "O chọn đều" để trọng số 1/3, 2/3 có nguồn trên trang.

**L01-5-06: hình chạy tay hiện dần, cùng màu.**
- Cho các phần của hình (X 4, O 1, X 6, mũi tên "dời về", ô "0,5 → 0,75") hiện cùng lượt bấm với hàng tương ứng của bảng.
- Đổi mũi tên "dời về" sang xanh dương như ở L01-5-02.

**L01-5-03: hai chỉnh nhỏ.**
- Thêm nhãn "mới" cho chấm rỗng ở 0,25.
- Tô số 0 trong dòng "sai số: 0 − 0,5" màu xanh dương (mục tiêu).
- Ngoặc "sai số" trên hình đang màu cam, trùng màu với "thưởng" ở L01-5-01; nên dùng một màu trung tính.

### Ưu tiên 3: tinh chỉnh

- **L01-5-07.** "Sửa V của thế cờ trước, ngay sau khi X chọn nước kế." Câu này bỏ được nghĩa sai về thời điểm cập nhật.
- **L01-5-06.** Hàng 1, cột Kết quả: "s̃₄ (4, 6, 9 bằng 0,5: ô nhỏ nhất)". Đây là lần duy nhất quy tắc phá hòa quyết định nước đi; nên viết ra.
- **L01-5-05b.** Thêm "▷ m: mục tiêu" ở dòng đầu của CẬP-NHẬT-GIÁ-TRỊ.
- **L01-5-05.** Dời "▷ chưa có thế cờ trước" xuống dòng CHƠI-MỘT-VÁN(s₀, không có).
- **L01-5-01.** "O chỉ dựa vào thế cờ sau nước a, s̃ₐ, nên …" (+4 âm tiết).

## Câu hỏi cho tác giả

1. **L01-5-08 và luật "≤ 1 phần tử mới mỗi trang".** Ở bài khái niệm, điểm dừng, chệch, phương sai và chi phí dồn vào một trang. Deck đang ở trần 72 trang, nên không tách được nếu không bỏ một trang khác. Trang "Hội tụ:" có được miễn luật này không? Tôi không trừ điểm cho chỗ này.
2. **Trần chữ của trang "Hội tụ:" khi có hình.** L01-5-08 nay có hình và khoảng 40–42 âm tiết. Trần 50 (trang "Hội tụ") hay trần 30 (trang có hình) áp dụng? Nếu là 30, đề xuất ở Ưu tiên 1 phải chuyển dòng "Chệch" hoặc "Bước học" sang ghi chú, và như vậy mất một ý luật đòi. Tôi không trừ điểm cho phần chỉ sửa được bằng cách vượt trần.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề, lý do và đường đi kể được từ L01-5-01/5-02, nhưng mạch không kết luận thuật toán có bảo đảm hay không (L01-5-08, 5-10), nên mục Kể lại chưa đầy đủ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước kể được bằng lời, khớp listing và chạy tay; còn hai chỗ phải đoán là vì sao V của nước tham lam kế tiếp làm được mục tiêu (L01-5-04) và mục tiêu là ước lượng chứ không phải kết quả ván (L01-5-08). |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự khớp NT-RL-14, nhưng L01-5-08 mang tiêu đề "Hội tụ" mà không có kết luận, và L01-5-11 không có móc trong mạch. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: trục số L01-5-03 và hình điểm dừng L01-5-08 mang ý chính; còn ảnh hưởng của bước học viết bằng chữ, hình L01-5-06 không hiện dần và màu "dời về" chưa thống nhất. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi số hạng của (5.1) có nhãn, màu và dòng thay số ván thua; còn nghĩa của (3) so với "giá trị sau nước O" của (4.1) chưa có trên L01-5-04. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: điểm dừng 2/3 đã có trực giác trên ví dụ nhưng không có dòng lý do; câu "bước học dưới 1 … theo kịp O đổi" gán sai tác dụng (L01-5-08). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: L01-5-01 nối bảng với (4.1), listing chú thích "(5.1), s̃′ = s̃"; còn bước lấy V của nước tham lam kế tiếp làm mục tiêu chưa gắn với tính chất nào trên trang. |
