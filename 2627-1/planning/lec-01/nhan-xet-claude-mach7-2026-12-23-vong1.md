# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 7 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05, L01-7-06).
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/7

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05, L01-7-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo góp ý: Mạch 7 "Tổng kết" (L01-7-00 … L01-7-06)

## Kể lại như sinh viên

*Đóng vai sinh viên lần đầu học phần, chỉ đọc mặt trang của mạch này, có nhớ những gì đã học ở mạch 1–6.*

### 1. Ý đồ của phần này

Bài hỏi một câu: X không biết đối thủ, thắng thua chỉ biết ở cuối ván, vậy X học chọn nước tốt thế nào (L01-7-01). Mạch này khép bài lại theo thứ tự sau:
- nhắc lại câu hỏi;
- vẽ chuỗi sáu khối từ bài toán tới thăm dò, mỗi mũi tên là một chỗ thiếu đẩy sang khối sau (L01-7-01);
- so sánh ba cách chọn nước trong một bảng (L01-7-02);
- trả lời câu hỏi kèm bốn điều kiện (L01-7-03);
- cuối cùng là câu hỏi tự kiểm tra, bài tập và tài liệu.

Mạch cần có vì nó cho thấy mỗi khái niệm góp gì vào câu trả lời, và câu trả lời đúng trong điều kiện nào.

### 2. Các phương pháp

**a) Phân tích một bước** (hàng 1 của L01-7-02; nằm trong khối 4 ở L01-7-01)
- *Ý tưởng:* dùng luật và cách chơi của O để tính trước mỗi nước tốt tới đâu, rồi chọn nước tốt nhất.
- *Các bước:* trên trang chỉ có "tính (4.1)", "luật và O", "tốt nhất một bước". Nội dung của (4.1) **không rút ra được từ trang chiếu (L01-7-02)**: nó là thưởng ngay cộng giá trị thế cờ sau, lấy trung bình theo nước đáp của O. Tôi phải lật lại mạch 4 mới nhớ. "Tốt nhất một bước" tốt nhất trong điều kiện nào (khi O đúng và giá trị sau đúng) cũng **không rút ra được (L01-7-02)**.
- *Vì sao giải được, vì sao không:* chỉ giải được khi biết O. Câu hỏi của bài lại nói không biết O, nên cần khối sau. Mũi tên "không biết O" ở L01-7-01 nói đúng điều này.

**b) TD, tham lam, tức "Học giá trị"** (khối 5)
- *Ý tưởng:* giữ một bảng V ước lượng xác suất thắng, chơi nhiều ván, sau mỗi nước dời V của thế cờ trước về V của thế cờ vừa tới.
- *Các bước bằng lời:*
  - ở mỗi lượt, X chọn nước có V lớn nhất;
  - khi tới thế cờ mới, V của thế cờ trước được kéo về phía V của thế cờ này;
  - hết ván, kết quả thắng hoặc thua là đích cuối;
  - qua nhiều ván, kết quả "lùi mỗi ván một nước" (L01-7-01, L01-7-03).
- *Chỗ không rút ra được:*
  - Mỗi lần dời bao nhiêu **không rút ra được (L01-7-02)**. "Bước học" chỉ xuất hiện ở L01-7-03 như một điều kiện hội tụ, không gắn vào quy tắc.
  - V ghi theo thế cờ nào (thế cờ ngay sau nước của X) chỉ đoán được qua câu "thế cờ X vừa thắng" ở L01-7-04.
- *Vì sao giải được:* dữ liệu là các ván đã chơi, nên không cần biết O. Kết quả cuối ván truyền ngược dần về các nước đầu, nên phần thưởng trễ vẫn tới được nước đầu.
- *Khác phương pháp trước:* dùng thế cờ thật sự tới thay cho phép tính theo O. Lý do "thế cờ thật sự tới" thì trang không nói, tôi nhớ từ L01-5-02.

**c) TD, ε-tham lam, tức "Thăm dò"** (khối 6)
- *Ý tưởng:* đôi khi thử nước khác để nước nào cũng được thử.
- *Các bước bằng lời:* thường chọn nước có V lớn nhất, đôi khi chọn nước khác. Nếu nước vừa chọn là nước thăm dò thì "bỏ" cập nhật; phần còn lại như TD.
- *Chỗ không rút ra được:*
  - "Đôi khi" là bao nhiêu, ε đo gì (xác suất chọn đều mọi nước): **không rút ra được (L01-7-02, L01-7-03)**. Trang chỉ có "ε>0: thử mọi nước" và câu hỏi về ε=0.
  - "Bỏ sau thăm dò" bỏ cái gì, cập nhật của thế cờ nào: phải đoán (L01-7-02). Câu hỏi 2 ở L01-7-04 cho biết đó là bỏ *cập nhật*. Nhưng thế cờ bị bỏ cập nhật là thế cờ *trước* nước thăm dò, và điều này **không rút ra được**; chữ "sau" còn kéo người đọc theo hướng ngược lại.
- *Vì sao giải được:* nước nào cũng được thử nên nước tốt không bị bỏ sót. Bỏ cập nhật để V vẫn đo xác suất thắng khi chơi tốt nhất ("mục tiêu tham lam").
- *Bảo đảm và câu nối còn thiếu:* V tới xác suất thắng tối ưu khi đủ bốn giả thiết. Nhưng câu nối "V đúng thì nước có V lớn nhất là nước tốt nhất", tức nối bảo đảm về V với câu hỏi về *chọn nước*, **không rút ra được trực tiếp (L01-7-03)**.
- *Khác trước và giới hạn:* thêm nước thăm dò và bỏ cập nhật. Giới hạn là bảng quá lớn khi cờ lớn, dẫn tới "mạng nơ-ron"; trang không nói bài nào xử lý việc này.

### 3. Công thức và ký hiệu

Mạch không có công thức hiển thị. Các ký hiệu và quy tắc trên trang:

| Ký hiệu / quy tắc | Đọc được gì từ trang | Chỗ không rút ra được |
|---|---|---|
| V | Bảng giá trị, ước lượng xác suất thắng (L01-7-01: "giá trị: xác suất thắng"; L01-7-03) | V gắn với thế cờ nào chỉ đoán được qua L01-7-04 |
| "dời V về V kế tiếp" (quy tắc (5.1) viết bằng lời) | V cũ của thế cờ trước; V kế tiếp là đích | Dời một phần bằng bước học, và hiệu hai V là sai số TD: **không rút ra được (L01-7-02)** |
| (4.1) | Chỉ có số hiệu | Không có nghĩa trên trang (L01-7-02) |
| ε | ε>0 thì nước nào cũng được thử; ε=0 thì quay về tham lam (suy từ câu 4 ở L01-7-04) | "ε là xác suất thăm dò": **không rút ra được (L01-7-03)** |

**Những chỗ cần sửa trước:** nghĩa của (4.1), của ε và của bước học trong quy tắc dời; thế cờ nào bị bỏ cập nhật; câu nối từ "V đúng" sang "nước chọn đúng".

---

## Kiểm trình tự (NT-RL-14, TB32, NT-RL-18)

Mạch "Tổng kết" không phải mạch thuật toán, nên không đòi "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Đối chiếu các thành phần TB32 đòi:

| Thành phần TB32 / quy ước | Có ở | Nhận xét |
|---|---|---|
| Sơ đồ neo: bài toán → thuật toán chính → cải tiến | L01-7-01 | Có. Viền đậm ở khối 1, 5, 6, nhưng không ghi vai trò "thuật toán chính", "cải tiến" |
| Bảng phương pháp đủ bốn cột | L01-7-02 | Có đủ cột; một số ô phải tra trang khác |
| Kết luận cho câu hỏi trung tâm, kèm điều kiện | L01-7-03 | Có; câu hỏi lại nằm cách hai trang, ở L01-7-01 |
| Câu hỏi tự kiểm tra (khái niệm và vận dụng) | L01-7-04 | Có cả hai loại |
| Định tính, không số của ví dụ | L01-7-02 … 04 | Đạt: không có 0,25, 0,75, 2/3… |
| Trang tiêu đề mạch không có dòng dẫn (NT-RL-18) | L01-7-00 | **Lệch:** có dòng dẫn "Ba khái niệm, sai phân thời gian và thăm dò trả lời câu hỏi của bài." |

**Các chỗ lệch tính vào "Mạch dẫn dắt":**
1. **L01-7-00: lệch NT-RL-18.** Trang có dòng dẫn. Cần xóa dòng này và đưa ý vào ghi chú diễn giả. Dòng từ khóa đang là các khái niệm của cả bài; với Tổng kết nên là điều nắm được sau mạch, ví dụ "chuỗi bài toán → TD → thăm dò · bảng phương pháp · điều kiện hội tụ · tự kiểm tra".
2. **L01-7-01 → L01-7-02 → L01-7-03: câu hỏi và câu trả lời bị tách.** Câu hỏi ở L01-7-01, kết luận ở L01-7-03, xen giữa là bảng. Bảng còn nhắc "hội tụ, 4 giả thiết" trước khi bốn giả thiết được liệt kê ở trang sau.
3. **Một phương pháp mang ba tên.** Sơ đồ gọi là "Học giá trị", bảng gọi là "TD, tham lam", trang tiêu đề gọi là "sai phân thời gian". Sinh viên phải tự ghép. Tương tự, sơ đồ ghi "không biết O", bảng ghi "cần biết O"; sơ đồ ghi "cờ lớn: bảng quá lớn", bảng ghi "bảng quá lớn".

---

## Góp ý theo trang (để trình bày rõ và trực quan hơn)

Deck đang ở đúng trần 72 trang (mạch 1: 10, mạch 2: 9, mạch 3: 9, mạch 4: 13, mạch 5: 12, mạch 6: 12, mạch 7: 7). Vì vậy mọi đề xuất dưới đây **không thêm trang**, chỉ đổi thứ tự hoặc đổi chữ lấy chữ.

### Thứ tự trang (ưu tiên 1)
Đổi thành **L01-7-00 → L01-7-01 (sơ đồ và câu hỏi) → L01-7-03 (kết luận) → L01-7-02 (bảng) → L01-7-04 …**
- Câu trả lời đứng ngay sau câu hỏi.
- Bảng đọc sau thành lời giải thích "vì sao hai cách kia chưa đủ".
- "4 giả thiết" trong bảng thành tham chiếu lùi về trang vừa đọc.

Chuyển hộp "Câu hỏi:" sang L01-7-03 thì không làm được: trang đó đã khoảng 58/60 âm tiết và đã đủ 4 ký hiệu nội dòng. Đổi thứ tự trang giải quyết được việc này mà không vượt trần.

### L01-7-01: sơ đồ của bài
- **Tô màu để nối câu hỏi với sơ đồ.** Tô ba cụm trong hộp câu hỏi đúng màu khối trả lời:
  - "thắng thua chỉ biết ở cuối ván": màu lam, như khối 1 "chỉ biết cuối ván";
  - "không biết đối thủ": màu cam, như mũi tên 4→5 và khối 5;
  - "học chọn nước tốt": màu lục, như khối 6.

  Khi đó hình tự đọc được như một câu trả lời.
- **Ghi vai trò lên chuỗi chính.** Đặt nhãn nhỏ trên khối 5 "thuật toán chính" và trên khối 6 "cải tiến". Chú giải hiện chỉ có "viền đậm: chuỗi chính" với một ô màu lam, chưa nói vì sao khối 5 màu cam và khối 6 màu lục.
- **Thống nhất nhãn mũi tên với cột "Giới hạn" của bảng.** Ba mũi tên nên ghi đúng chữ của cột đó: "cần biết O" (4→5), "bỏ sót nước tốt" (5→6), "bảng quá lớn" (6→hộp nét đứt).
- **Ghi tên đầy đủ lên khối 5.** Đổi thành "Học giá trị bằng TD", cho khớp tiêu đề mạch 5 và hàng của bảng.
- **Ghi bài tiếp theo lên hộp nét đứt.** Ví dụ "mạng nơ-ron (Bài …)", để sinh viên biết giới hạn cuối sẽ được giải ở đâu.

### L01-7-03: vấn đề trung tâm
- **Nối bảo đảm về V với việc chọn nước.** Đổi dòng kết luận thành: "Kết luận: V đúng thì nước có V lớn nhất là nước tốt nhất; X đôi khi thử nước khác để V đúng."
- **Vẽ thay cho câu "Kết quả cuối ván lùi dần qua V".** Hình định tính, không có số:
  - ba hàng ngang "ván 1, ván 2, ván 3", mỗi hàng là chuỗi bốn vòng tròn (các thế cờ sau nước X), kết thúc bằng ô "thắng";
  - ván 1 chỉ tô vòng cuối, ván 2 tô hai vòng cuối, ván 3 tô ba vòng cuối, cho thấy kết quả lùi mỗi ván một nước;
  - ở ván 3 có một nhánh nét đứt ghi "thăm dò", mũi tên dời giá trị vào nó bị gạch chéo ("không dời");
  - chú thích dưới hình: "lùi dần, nhờ thế cờ thật sự tới, không cần O".

  Hình dùng lại kiểu vẽ của L01-5-02 và L01-6-04. Nó cho thấy luôn hai ý "lùi dần" và "bỏ cập nhật trước nước thăm dò", là hai chỗ Kể lại đang hụt.
- **Mỗi gạch đầu dòng giả thiết nêu vai trò của nó.**
  - "O cố định: đích không đổi" (hiện chỉ có "O cố định", không nói vì sao);
  - "ε>0: nước nào cũng có xác suất được thử" (cho ε có nghĩa ngay trên trang);
  - "bước học giảm thích hợp: V lấy trung bình nhiều ván";
  - "không học từ nước thăm dò: mục tiêu là nước tham lam".

Trang đang ở khoảng 58/60 âm tiết. Phần thêm vào được bù bằng chú thích hình ngắn hơn câu số 2 hiện có. Tác giả cần đếm lại bằng `deck_lint.py`.

### L01-7-02: bảng phương pháp
**Làm mỗi ô tự đủ nghĩa.**

| | Phương pháp | Quy tắc cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
|---|---|---|---|---|---|
| hàng 1 | ④ phân tích một bước | kỳ vọng theo O của thưởng + giá trị sau (thay "tính (4.1)") | luật và O (mô hình) | tốt nhất nếu O đúng | cần biết O |
| hàng 2 | ⑤ TD, tham lam | dời V trước một phần, theo bước học, về V sau | các ván (phi mô hình) | không chắc hội tụ | bỏ sót nước chưa thử |
| hàng 3 | ⑥ TD, ε-tham lam | như ⑤; không dời về nước thăm dò | các ván | hội tụ nếu đủ 4 giả thiết | bảng quá lớn |

- **Lý do từng thay đổi:**
  - "(mô hình)/(phi mô hình)" gắn cột Dữ liệu với từ khóa "mô hình" ở L01-7-00. Hiện từ khóa này không xuất hiện ở đâu khác trong mạch.
  - "bỏ sót nước chưa thử" ngắn hơn "có thể bỏ sót nước tốt", và nói rõ cơ chế.
- **Huy hiệu số.** Các số ④ ⑤ ⑥ cùng màu với khối trong sơ đồ, để bảng và hình khớp nhau.
- **Mũi tên giới hạn.** Thêm mũi tên mảnh từ ô Giới hạn của mỗi hàng xuống ô Phương pháp của hàng dưới. Hàng cuối trỏ ra "mạng nơ-ron". Như vậy cột Giới hạn được vẽ thành chuỗi, khớp sơ đồ L01-7-01.
- **Trần âm tiết.** Trang ước khoảng 60 âm tiết. Phần chữ thêm ở cột Quy tắc phải bù bằng cách rút ô khác ("có thể bỏ sót nước tốt" → "bỏ sót nước chưa thử"; "hội tụ, 4 giả thiết" giữ nguyên). Không thay chữ bằng ký hiệu để vừa trần.

### L01-7-04: câu hỏi tự kiểm tra
- **Thay câu 2.** "Vì sao bỏ cập nhật sau nước thăm dò?" có đáp án nguyên văn ở L01-7-03 ("bỏ sau thăm dò: mục tiêu tham lam"), nên chỉ là câu nhắc lại. Chữ "sau" còn dễ hiểu ngược. Đề xuất thay bằng câu phân biệt mô hình với phi mô hình: "Biết cách chơi của O: dùng hàng nào của bảng, còn cần thăm dò không?" Câu này kiểm giả thiết "không biết O", là gốc của cả bài.
- **Rút câu 1 cho rõ.** "V=1 ở thế cờ X vừa thắng, lợi tức tính từ thế cờ đó là 0: vì sao khác?" Rút như vậy cũng bù âm tiết cho câu mới; trang đang khoảng 57/60.
- **Gắn nhãn loại câu.** Có thể đặt nhãn màu nhỏ "khái niệm" hoặc "vận dụng" cạnh mỗi câu, để sinh viên biết câu nào kiểm phân biệt, câu nào kiểm giả thiết.

### L01-7-05: bài tập về nhà
- **Giải nghĩa các chú thích.** "ghi chú:" và "(trên lớp)" chưa có nghĩa trên trang. Có hai cách:
  - tách thành hai cột "Tệp bài tập | Trong ghi chú bài giảng";
  - thêm một dòng "Lưu ý: (trên lớp) là bài đã làm trên lớp."

### L01-7-06: tài liệu tham khảo
Trang ổn. Có thể ghi thêm vào dòng chuyển tiếp bài nào xử lý "bảng quá lớn", nếu không phải Bài 02.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Các câu hỏi sau là để làm rõ:
1. Giới hạn "bảng quá lớn → mạng nơ-ron" được giải ở bài số mấy? Cần biết để ghi lên hộp nét đứt ở L01-7-01 và ô cuối của bảng L01-7-02.
2. Trang "Bài tập về nhà" (L01-7-05) và "Tài liệu tham khảo" (L01-7-06) có tính vào trần 72 không? Nếu tính, deck đang đúng 72 trang, nên mọi đề xuất trên đều không thêm trang.
3. Câu 1 ở L01-7-04 dùng "V=1" và "lợi tức 0". Đây là giá trị phần thưởng, không phải số của ví dụ. Xin xác nhận TB32 cho phép.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L01-7-01 và L01-7-03, nhưng phần Kể lại còn hụt nghĩa của (4.1), ε và bước học (L01-7-02, L01-7-03). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: kết luận định tính, đủ bốn điều kiện, khớp câu hỏi, nhưng thiếu câu nối "V đúng → nước tham lam tốt nhất" và câu hỏi nằm cách hai trang (L01-7-03). |
| Mạch dẫn dắt | 8 | Mốc 8: các trang đẩy câu hỏi tới, nhưng câu hỏi và câu trả lời bị tách, bảng tham chiếu tới "4 giả thiết" trước khi nêu, một phương pháp mang ba tên, và L01-7-00 có dòng dẫn trái NT-RL-18. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ cột, các giới hạn nối thành chuỗi, nhưng "tính (4.1)" và "bỏ sau thăm dò" không tự đủ nghĩa, và hàng ε-tham lam không nêu cách chọn nước (L01-7-02). |
| Liên kết ví dụ–toán | 8 | Mốc 8: V có nghĩa trên trang, nhưng (4.1), ε và bước học trong quy tắc dời chưa có nghĩa trên trang (L01-7-02, L01-7-03). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: có trực giác "lùi mỗi ván một nước" và lý do cho ba giả thiết, còn "O cố định" thiếu lý do (L01-7-03). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng (O đổi cách chơi, ε=0), nhưng câu 2 chỉ nhắc lại đáp án của L01-7-03 và chưa có câu kiểm mô hình với phi mô hình (L01-7-04). |
