# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-j.html` tại `b732d86` cộng thay đổi chưa commit; 7 trang (L01-7-00, L01-7-01, L01-7-03, L01-7-02, L01-7-04, L01-7-05, L01-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-j.html#/7

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L01-7-00, L01-7-01, L01-7-03, L01-7-02, L01-7-04, L01-7-05, L01-7-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 7 "Tổng kết", vòng sau chỉnh sửa (L01-7-00 … L01-7-06)

Bản này đã làm gần hết các đề xuất chính của vòng trước:
- màu của ba vế câu hỏi đã nhất quán;
- ε đã có nghĩa ("xác suất thử");
- khối 5, 6 đã ghi vai trò;
- "sót" đã có tân ngữ;
- L01-7-03 đã có câu nối "nước tham lam tốt nhất";
- câu hỏi tự kiểm tra đã đánh số.

Còn ba chỗ hụt nhỏ:
1. Ô "trừ sau thăm dò" ở L01-7-02 và dòng "bỏ sau thăm dò" ở L01-7-03 không nói rõ cập nhật nào bị bỏ. Đọc theo nghĩa đen thì dễ hiểu sai.
2. Hàng "phân tích một bước" ở L01-7-02 vẫn không ghép được với khối 4 của sơ đồ.
3. Hộp "bảng quá lớn" ở L01-7-01 là ngõ cụt: không trỏ tới bài nào.

---

## Kể lại như sinh viên

*Vai: sinh viên lần đầu học, đã qua mạch 1–6, chỉ đọc mặt trang của mạch 7.*

### 1. Ý đồ của phần này

- Bài hỏi: X không biết O, thắng thua chỉ biết khi hết ván, vậy X học chọn nước tốt bằng cách nào (L01-7-01)?
- Sơ đồ cho thấy đường đi của bài: bài toán, qua các khái niệm (tác tử, phần thưởng, giá trị), tới "Học giá trị" (thuật toán chính), rồi "Thăm dò" (cải tiến). Mỗi bước chuyển có một giới hạn: "không biết O", "sót nước tốt", "cờ lớn".
- Mạch đi từ câu hỏi (L01-7-01), tới câu trả lời có điều kiện (L01-7-03), tới bảng so sánh ba cách chọn nước (L01-7-02), rồi câu hỏi tự kiểm tra (L01-7-04).
- Ba màu trên câu hỏi trỏ thẳng tới chỗ giải từng vế, nên tôi kể lại được ý đồ mà không phải đoán.

### 2. Các phương pháp

**a) Phân tích một bước** (hàng 1, L01-7-02)
- *Ý tưởng:* biết luật và cách chơi của O thì tính kỳ vọng theo nước đáp của O cho từng nước, rồi chọn nước tốt nhất.
- *Các bước:* với mỗi nước của X, xét các nước O có thể đáp, lấy trung bình, chọn nước có số lớn nhất.
- *Vì sao chưa đủ:* cần O đúng, trong khi câu hỏi nói không biết O. Mũi tên "không biết O" ở L01-7-01 nói đúng điều này.
- **Không rút ra được từ trang chiếu:**
  - Kỳ vọng của đại lượng nào (thưởng cộng giá trị thế cờ sau). Ô chỉ ghi "kỳ vọng theo O" (L01-7-02).
  - Hàng này ứng với khối nào trên sơ đồ. Tôi phải tự ghép với khối 4 "Chính sách, giá trị, mô hình", nhờ nhớ từ khóa của mạch 4 (L01-7-01 ↔ L01-7-02).

**b) Học giá trị, tham lam** (khối 5 "thuật toán chính"; hàng 2)
- *Ý tưởng:* giữ bảng V. Sau mỗi nước, dời V của thế cờ trước về V của thế cờ sau.
- *Các bước:* chọn nước có V lớn nhất; tới thế cờ mới thì kéo V cũ về V mới. Qua nhiều ván, thắng thua lùi dần, mỗi ván thêm một nước (caption "lùi mỗi ván một nước").
- *Vì sao giải được:* chỉ dùng các ván đã chơi, nên không cần O; kết quả cuối ván truyền ngược về các nước đầu. L01-7-03 nói đúng ý này: "Thắng thua lùi qua V, không cần biết O".
- *Khác cách trước:* dùng thế cờ thật sự tới, thay kỳ vọng theo O. Không có bảo đảm và có thể "sót nước tốt".

**c) Học giá trị, ε-tham lam** (khối 6 "cải tiến"; hàng 3)
- *Ý tưởng:* phần lớn thời gian chọn nước V lớn nhất, đôi khi thử nước khác (với xác suất ε), để nước nào cũng được thử.
- *Các bước:* như (b), nhưng "dời, trừ sau thăm dò".
- *Vì sao giải được:* thử mọi nước nên không sót nước tốt. Có bảo đảm khi đủ bốn giả thiết, mỗi giả thiết ghi rõ vai trò (L01-7-03). Khi V tối ưu thì nước tham lam là nước tốt nhất, tức là trả lời đúng vế "học chọn nước tốt".
- *Giới hạn:* "bảng quá lớn" khi cờ lớn.
- **Không rút ra được từ trang chiếu:**
  - **Cập nhật nào bị bỏ.** Đọc nguyên chữ "trừ sau thăm dò" (L01-7-02) hay "bỏ sau thăm dò" (L01-7-03), tôi hiểu là sau nước thăm dò thì không cập nhật gì. Như vậy là hiểu sai. Mạch 6 dạy rằng chỉ thế cờ *trước* nước thăm dò không được dời về nó; thế cờ sau nước thăm dò vẫn học (L01-6-04: "Sau X 9 vẫn học từ O 6"). Chi tiết này chỉ lấy lại được nhờ nhớ mạch 6.
  - **Ai giải "bảng quá lớn".** Không rút ra được (L01-7-01). L01-7-06 hẹn "Bài 02: các khái niệm này cho mọi môi trường", không nói tới bảng lớn.

### 3. Ký hiệu và quy tắc trên trang

Mạch không có công thức hiển thị. Theo TB32, chỉ chấm xem mỗi ký hiệu có nghĩa trên trang hay không.

| Ký hiệu / quy tắc | Đọc được từ trang | Không rút ra được từ trang chiếu |
|---|---|---|
| V | "giá trị: xác suất thắng" (L01-7-01); "bảng V" (L01-7-04) | Chữ V không đứng cạnh "giá trị" ở cùng trang; phải tự ghép (nhẹ) |
| "V tối ưu" | V bằng xác suất thắng khi chơi tốt nhất, suy từ caption khối 4 | Cụm "tối ưu" hơi nén; đọc được |
| ε | "xác suất thử ε>0: thử mọi nước" (L01-7-03); ε=0 là quay về tham lam (L01-7-04) | — |
| "dời V về V sau" | kéo V của thế cờ trước về V của thế cờ sau | — |
| "kỳ vọng theo O" | trung bình theo nước đáp của O | kỳ vọng của đại lượng nào (L01-7-02) |
| "trừ / bỏ sau thăm dò" | bỏ một cập nhật quanh nước thăm dò | bỏ cập nhật của thế cờ nào (L01-7-02, L01-7-03) |

**Cần sửa trước hết:**
1. Tân ngữ của "trừ / bỏ sau thăm dò".
2. Ghép hàng 1 của bảng với khối 4.
3. Đích của hộp "bảng quá lớn".

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Màu nhất quán: lam ở caption khối 5, cam ở khối 5, lục ở khối 6 | Đã làm | Tốt. Lam: "lùi mỗi ván một nước"; cam: "không biết O"; lục: "Thăm dò / thử mọi nước". L01-7-03 dùng lại đúng ba màu đó. Hình giờ đọc được như một câu trả lời. |
| Cho ε một nghĩa | Đã làm, ở chỗ khác | Tốt. Làm ở L01-7-03 ("xác suất thử ε>0"), không phải ở caption khối 6. Như vậy đủ. |
| Ghi "thuật toán chính", "cải tiến" trên khối 5, 6 | Đã làm | Tốt. Sơ đồ neo của TB32 giờ tự đọc được. |
| Thêm số ④ để ghép khối 4 với hàng 1 | Chưa làm | Vẫn là chỗ phải đoán (xem điểm trừ "Mạch dẫn dắt"). |
| "sót nước tốt" ở sơ đồ và bảng | Đã làm | Tốt. Mũi tên và ô Giới hạn giống hệt nhau. |
| Viết lại L01-7-03 (ba dòng màu, câu nối, "đích tham lam") | Đã làm | Tốt. Gần như nguyên văn đề xuất, khoảng 59/60 âm tiết. Câu nối "nước tham lam tốt nhất" đã có. |
| Hàng 1 Bảo đảm "tốt nhất nếu O đúng" | Làm theo cách khác | Chấp nhận được. Giới hạn "cần O đúng" mang điều kiện ngay trên cùng hàng. |
| Hàng 3 cột Cập nhật ghi đủ | Đã làm | Khá. "dời, trừ sau thăm dò" cho biết vẫn dời, nhưng "sau thăm dò" chưa chỉ đúng cập nhật bị bỏ. |
| Huy hiệu ④⑤⑥ và mũi tên giới hạn trong bảng | Chưa làm | Huy hiệu vẫn nên thêm. Mũi tên không bắt buộc. |
| Gộp ô "các ván" | Chưa làm | Không cần: hai ô cùng chữ đã đủ. |
| Đánh số 1–4 ở L01-7-04 | Đã làm | Tốt. |
| Ghi số bài lên hộp "mạng nơ-ron" | Đã bỏ "mạng nơ-ron" | Hết mâu thuẫn với lời hẹn "Bài 02". Đổi lại, hộp "bảng quá lớn" giờ là ngõ cụt (xem Câu hỏi cho tác giả). |

---

## Kiểm trình tự (NT-RL-14, TB32, NT-RL-18)

"Tổng kết" không phải mạch thuật toán, nên không đòi "Câu hỏi:" nhanh hay trang "Bài tập: …".

| Thành phần | Trang | Nhận xét |
|---|---|---|
| Trang tiêu đề: từ khóa, không dòng dẫn | L01-7-00 | Đạt. |
| Sơ đồ neo: bài toán → thuật toán chính → cải tiến | L01-7-01 | Đạt. Chuỗi 1 → 5 → 6 viền đậm, có nhãn vai trò. Sơ đồ phản ánh đúng cấu trúc của bài: mạch 4 khái niệm, mạch 5 thuật toán chính, mạch 6 cải tiến. |
| Kết luận định tính kèm điều kiện | L01-7-03 | Đạt. Đứng ngay sau câu hỏi, không dùng số của ví dụ. |
| Bảng phương pháp đủ bốn cột | L01-7-02 | Đạt. Còn một ô mơ hồ (hàng 3, Cập nhật). |
| Câu hỏi tự kiểm tra khái niệm và vận dụng | L01-7-04 | Đạt. |
| Bài tập về nhà, tài liệu tham khảo | L01-7-05, L01-7-06 | Đạt. |

**Điểm trừ "Mạch dẫn dắt":**
1. **L01-7-01 ↔ L01-7-02:** hàng "phân tích một bước" không có số hay tên tương ứng trên sơ đồ. Khối 5 và 6 ghép được với hàng 2 và 3 nhờ cụm "học giá trị" và "thăm dò". Hàng 1 thì phải nhớ từ khóa mạch 4 mới ghép được với khối 4.
2. **L01-7-01 → L01-7-06:** giới hạn cuối chuỗi "cờ lớn → bảng quá lớn" không trỏ tới đâu. Lời hẹn duy nhất về sau ("Bài 02: … mọi môi trường") nói chuyện khác, nên sinh viên không biết giới hạn này mở bài nào.

Không còn chỗ lệch thứ tự.

---

## Đề xuất theo trang

Deck ở trần 72 trang. Mọi đề xuất dưới đây chỉ đổi chữ lấy chữ hoặc thêm đồ họa không tính âm tiết.

### L01-7-02: so sánh các cách chọn nước

**Huy hiệu số.** Đặt huy hiệu tròn "4", "5", "6" trước ô Cách của ba hàng, cùng kiểu và cùng màu với số trên khối ở L01-7-01:
- 4: viền lam đậm;
- 5: nền cam;
- 6: nền lục.

Số không tính âm tiết. Bảng và sơ đồ khi đó ghép được bằng mắt, và chỗ hụt "phân tích một bước ↔ khối 4" được giải.

**Hàng 3, cột Cập nhật.** Đổi "dời, trừ sau thăm dò" thành **"dời, trừ về nước thăm dò"** (thêm 1 âm tiết). Ô mới đọc song song với hàng 2 "dời V về V sau": vẫn dời, chỉ không dời *về* V của nước thăm dò. Nó cũng khớp tiêu đề L01-6-04 "Nước thăm dò không làm mục tiêu".

Bảng mới:

| | Cách | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
|---|---|---|---|---|---|
| ④ | phân tích một bước | kỳ vọng theo O | luật, O | tốt nhất một bước | cần O đúng |
| ⑤ | học giá trị, tham lam | dời V về V sau | các ván | không | sót nước tốt |
| ⑥ | học giá trị, ε-tham lam | **dời, trừ về nước thăm dò** | các ván | hội tụ, giả thiết trên | bảng quá lớn |

### L01-7-03: câu trả lời của bài

Sửa dòng thứ tư cho khớp với L01-7-02, giữ trang trong trần 60 âm tiết:
- "Thắng thua lùi qua V, **không cần O**." Bớt 1 âm tiết; vẫn tô cam và vẫn khớp vế "không biết O".
- Dòng 4: "**không dời về nước thăm dò**: đích tham lam." Thêm 2 âm tiết.

Tổng khoảng 60/60 âm tiết. Vẫn 4 ký hiệu nội dòng và 4 mục danh sách.

Tinh chỉnh (không bắt buộc): "V tối ưu" đọc được nhờ caption khối 4 "giá trị: xác suất thắng". Nếu sau này còn chỗ, viết "V tới xác suất thắng tối ưu", cho khớp tiêu đề L01-6-07.

### L01-7-01: sơ đồ của bài

- **Hộp "bảng quá lớn":** khi tác giả cho biết bài xử lý giới hạn này, ghi nhãn nhỏ "Bài 0x" dưới hộp nét đứt (2 âm tiết, nhãn ≤ 5 âm tiết không tính). Mũi tên cuối chuỗi khi đó mở ra bài kế, đúng tinh thần cột Giới hạn.
- **Màu mũi tên (tinh chỉnh):** nhãn "sót nước tốt" đang cùng màu cam với vế "không biết O" của câu hỏi. Sinh viên có thể đọc thành hai cụm này liên quan. Có thể vẽ hai mũi tên giới hạn bằng một màu trung tính (xám đậm hoặc đỏ sẫm) và chỉ giữ chữ "không biết O" màu cam. Không thêm âm tiết.

### L01-7-04: câu hỏi tự kiểm tra

Đạt. Mỗi câu kiểm một phân biệt hoặc một giả thiết:
1. V khác lợi tức: V gồm cả thưởng của nước thắng (L01-5-01, L01-3-08).
2. Có mô hình hay phi mô hình.
3. O đổi cách chơi: kiểm giả thiết "O cố định" và cách chọn bước học (L01-5-08).
4. ε=0: kiểm giả thiết ε>0.

Giả thiết thứ tư ("bỏ sau thăm dò") không có câu hỏi riêng, nhưng Bài tập 01.18 đã phủ. Trang ở trần 4 mục, nên không đề xuất thêm.

### L01-7-05, L01-7-06

- L01-7-05 đạt. Tinh chỉnh không chấm: số bài tập 01.14, 01.16 trùng số với Mệnh đề 01.14, 01.16 ở mạch 4. Cột tiêu đề "Bài tập" đã phân biệt được.
- L01-7-06 đạt. Xem câu hỏi 1 bên dưới.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Một câu để làm rõ:

1. Giới hạn "bảng quá lớn" (L01-7-01, L01-7-02) được giải ở bài số mấy? Cần biết để ghi nhãn dưới hộp nét đứt ở L01-7-01. Đó là cách duy nhất để mũi tên cuối chuỗi mở ra cải tiến kế tiếp mà không thêm trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được trọn từ L01-7-01 và L01-7-03 nhờ ba màu, nhưng phần Kể lại còn hụt cập nhật nào bị bỏ sau thăm dò và cách ghép hàng 1 với khối 4 (L01-7-02, L01-7-03). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: ba vế câu hỏi được trả lời định tính bằng đúng ba màu, đủ bốn điều kiện có vai trò, có câu nối "nước tham lam tốt nhất"; chỉ còn tinh chỉnh chữ "V tối ưu" (L01-7-03). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự câu hỏi → trả lời → bảng → kiểm tra đúng TB32; còn hàng "phân tích một bước" không ghép được với khối 4 và giới hạn cuối chuỗi không trỏ tới bài nào (L01-7-01, L01-7-02, L01-7-06). |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ bốn cột, ba hàng, hai giới hạn đầu khớp mũi tên sơ đồ; còn ô "trừ sau thăm dò" dễ hiểu sai và "bảng quá lớn" chưa dẫn tới cải tiến được nêu (L01-7-02). |
| Liên kết ví dụ–toán | 9 | Mốc 9: V, ε ("xác suất thử"), "dời V về V sau", "kỳ vọng theo O" đều có nghĩa trên trang, không lặp số ví dụ; chỉ còn tinh chỉnh "V tối ưu". |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: bảo đảm hội tụ có trực giác "lùi mỗi ván một nước" và vai trò từng giả thiết làm ý tưởng chứng minh; góp ý còn lại chỉ là chữ của dòng thứ tư (L01-7-03). |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: bốn câu đánh số, có câu khái niệm (V và lợi tức; có và phi mô hình) và câu vận dụng (O đổi cách chơi; ε=0), mỗi câu kiểm một giả thiết hay một phân biệt (L01-7-04). |
