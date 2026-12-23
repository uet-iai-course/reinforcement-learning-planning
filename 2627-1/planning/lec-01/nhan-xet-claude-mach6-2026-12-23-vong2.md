# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thăm dò bằng nước $\varepsilon$-tham lam", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-f.html` tại `6725f8a` cộng thay đổi chưa commit; 12 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thăm dò bằng nước $\varepsilon$-tham lam" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-f.html#/6

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).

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
# Nhận xét bản sau chỉnh sửa: mạch 6 «Thăm dò bằng nước ε-tham lam» (L01-6-00 → L01-6-11)

Tôi đã đọc 12 ảnh trong `trang/`, lấy công thức chính xác từ `mach.md`, đối chiếu với `nhan-xet-truoc.md`, và dùng `cac-mach-khac.md` để biết sinh viên đã được học những gì trước mạch này. Cả bài vẫn đúng 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), nghĩa là đã chạm trần. Vì vậy mọi đề xuất dưới đây chỉ thay nội dung trên các trang đang có, không thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 5, X học bảng V bằng sai phân thời gian nhưng luôn đi nước tham lam. Biểu đồ L01-6-01 cho thấy sau hai ván, ô 4 có V cao nhất nên được chọn lại, dù xác suất thắng thật của nó chỉ 1/3. Trong khi đó ô 9 thắng chắc (vạch xanh ở mức 1) mà chưa được đi ván nào, và V(s̃₉) chỉ đổi khi X đi ô 9. Mạch này thêm thăm dò: thỉnh thoảng đi một nước không tham lam, bằng nước ε-tham lam. Đồng thời mạch sửa phép cập nhật: nước thăm dò không được làm mục tiêu cho thế cờ trước nó. Mạch đi từ giới hạn này, qua định nghĩa, listing và một lượt chạy tay (ô 9 lên 0,75), tới bốn giả thiết để V hội tụ về xác suất thắng tối ưu.

- **Một chỗ còn phải đoán (L01-6-01):** trang không nói thẳng rằng ô 9 *có thể không bao giờ* được thử. Sinh viên phải tự nối ba điều: ô 6 cũng bằng 0,5, luật phá hòa chọn ô nhỏ nhất (học ở mạch 4–5), và ô 6 có giá trị thật 2/3. Kể lại được, nhưng phải dùng kiến thức của mạch trước.

### 2. Các phương pháp và thuật toán

**a) Nước ε-tham lam (L01-6-03)**
- **Ý tưởng:** phần lớn thời gian X đi nước tham lam. Với xác suất ε, X rút đều một ô trống.
- **Các bước:** X tìm nước có V lớn nhất. Với xác suất 1 − ε, X đi nước đó. Phần còn lại, X rút đều trong các ô trống, kể cả chính nước tham lam.
- **Vì sao giải được vấn đề:** nước nào cũng có xác suất dương, nên sớm muộn ô 9 cũng được đi.
- **Khác cách chọn cũ:** trước đây việc chọn là tất định; bây giờ là ngẫu nhiên. ε = 0 cho lại đúng cách cũ.
- **Đánh giá:** hình đã sửa đúng. Phần "khai thác 0,85" gồm 0,8 của nhánh tham lam cộng 0,05 khi rút đều trúng ô 4. Phần "thăm dò 0,15" gồm ba ô 1, 6, 9. Kể lại được trọn vẹn từ trang.

**b) Học giá trị với nước ε-tham lam (L01-6-04, L01-6-05)**
- **Ý tưởng:** giữ nguyên thuật toán ở mạch 5. Đổi cách chọn nước, và không cập nhật thế cờ trước khi nước vừa đi là nước thăm dò.
- **Các bước, kể bằng lời:**
  1. Chọn nước theo ε-tham lam và ghi lại nước đó có phải thăm dò không, tức là V của nó thấp hơn hẳn mức lớn nhất. Hòa thì không tính là thăm dò.
  2. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời V của thế cờ trước về V của thế cờ vừa chọn.
  3. Nếu nước của X kết thúc ván thì dừng.
  4. O đi. Nếu O kết thúc ván, dời V của thế cờ vừa chọn về 0 rồi dừng.
  5. Nhớ thế cờ vừa chọn làm thế cờ trước, kể cả khi nó đến từ nước thăm dò.
- **Vì sao bỏ cập nhật (L01-6-04):** mục tiêu phải ước lượng xác suất thắng khi X chơi tốt nhất. Ở q, X 9 không phải nước tốt nhất (X 6 thắng ngay), nên giá trị sau X 9 không được dùng làm mục tiêu cho s̃₄.
- **Khác mạch 5:** hai dòng được tô và một hàm con mới. ε = 0 cho lại thuật toán cũ.
- **Không rút ra được từ trang chiếu:**
  - **L01-6-04:** hình không có con số nào. Sinh viên không thấy nếu học từ nước thăm dò thì V(s̃₄) bị kéo về *phía nào* và *bao nhiêu*. Muốn biết phải tự lấy 0,75 ở biểu đồ L01-6-01 và giá trị khởi tạo 0,5 ở mạch 5. Phép tính cụ thể (0,75 → 0,625) chỉ có ở lời giải L01-6-11 (c).
  - **L01-6-04, L01-6-05:** *vì sao* vẫn nhớ thế cờ sau nước thăm dò. Trang chỉ nêu sự việc ("Sau X 9 vẫn học từ O 6"), không nêu lý do: thăm dò đi ra là để học giá trị của chính nước thăm dò. Lượt chạy tay L01-6-06 có cho thấy lợi ích (ô 9 lên 0,75), nhưng không nói thành lời.
  - **L01-6-06:** "ô 9 ngang ô 4", rồi sao nữa. Hòa thì phá hòa vẫn chọn ô 4, nên ô 9 cần thêm một lần rơi vào nhánh ε mới vượt lên. Trang không nói điều này.
  - **L01-6-07:** "bước học giảm thích hợp" nghĩa là gì. Lượt chạy tay dùng α = 0,5 cố định, nên sinh viên không biết bảo đảm hội tụ có áp dụng cho chính thuật toán vừa chạy hay không.

### 3. Các công thức chính

- **Pr(a\*) = 1 − ε + ε/|𝒜(s)|, Pr(a) = ε/|𝒜(s)| (a ≠ a\*)** (L01-6-03):
  - Số hạng (1) là xác suất rơi vào nhánh tham lam; khi đó X chắc chắn đi a\*.
  - Số hạng (2) là phần ε chia đều cho các ô trống, kể cả a\*.
  - Thay số trên hình: 0,8 + 0,05 = 0,85 cho ô 4, mỗi ô khác 0,05, tổng phần thăm dò 0,15.
  - Kể được đầy đủ.
- **Dấu hiệu thăm dò `V(s̃) < V(s̃*)`** (L01-6-05): nước có V thấp hơn hẳn mức lớn nhất là nước thăm dò; hòa thì không. Thay số ở L01-6-06: 0,5 < 0,75. Kể được.
- **Phép cập nhật (5.1) có điều kiện** (L01-6-06): cũ + bước học × (mục tiêu − cũ), màu khớp với L01-5-04. Thay số: 0,5 + 0,5 (1 − 0,5) = 0,75. Kể được cho trường hợp **được** cập nhật. Trường hợp **bị bỏ** không có dòng thay số ở phần lý thuyết; xem L01-6-04 ở mục 2b.
- **0,1/4 = 0,025** (L01-6-08): kể được. Riêng ký hiệu "(1 : 0,025)" lạ, sinh viên phải đoán rằng nó nghĩa là 1/0,025 = 40.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Bỏ dòng dẫn; dòng từ khóa mới | 6-00 | **Đã làm** | Đúng NT-RL-18; từ khóa đúng như đề xuất. |
| Ghi số trên vạch xanh | 6-01 | **Đã làm** | Tốt. Hình tự cho thấy ô 4 thật ra kém nhất (1/3), ô 9 tốt nhất (1). |
| Câu giải thích chữ "mãi" | 6-01 | Chưa làm | Còn một chỗ phải đoán (xem mục 1). |
| Đổi ví dụ "ô 1" thành hai mặt của ô 9; tách định nghĩa | 6-02 | **Đã làm** | Tốt. Hết chỗ hiểu sai ô 1, định nghĩa không còn vòng quanh. |
| Hình so sánh khai thác và thăm dò | 6-02 | Chưa làm | Trang vẫn toàn chữ. |
| Sửa nhãn "thăm dò" trên hình; thêm ngoặc "thăm dò 0,15" | 6-03 | **Đã làm, rất tốt** | Hai ngoặc "ô 4, khai thác: 0,85" và "thăm dò: 0,15" phân biệt rõ *nhánh ε* với *nước thăm dò*. |
| Ghi giá trị V trên hình | 6-04 | Chưa làm | Ý tưởng bỏ cập nhật vẫn không có số. |
| Lý do của "vẫn học" | 6-04 | Làm một nửa | Có câu "Sau X 9 vẫn học từ O 6", nhưng câu này nêu sự việc, chưa nêu lý do. |
| Bỏ tham chiếu "Thuật toán 01.20" | 6-05 | **Đã làm** | Thay bằng "Như học giá trị bằng sai phân thời gian, trừ dòng tô". |
| Một dòng "Lưu ý:" cài đặt | 6-05 | Chưa làm | Xem "Kiểm trình tự": với mạch cải tiến, luật không bắt buộc. |
| Lượt chạy tay đi qua nhánh bỏ cập nhật | 6-06 | Chưa làm | Chấp nhận được nếu L01-6-04 có số (xem dưới). |
| Sửa "Diễn giải" khi ô 9 hòa ô 4; ghi "α cố định" | 6-06 | Chưa làm | Còn chỗ phải đoán. |
| Ghi "nhánh ε … (0,05)" | 6-06 | **Đã làm** | Nối được với hình L01-6-03. |
| Bảng ba cột Giả thiết · Vai trò · Nếu thiếu | 6-07 | **Đã làm** | Cột "Vai trò" mang ý tưởng chứng minh. Còn lệch thuật ngữ "đích"/"mục tiêu" (xem dưới). |
| Nghĩa cụ thể của "giảm thích hợp" | 6-07 | Chưa làm | |
| "(1 : 0,025)" → hình hoặc 1/0,025 | 6-08 | Chưa làm | Nhỏ. |
| "bỏ cập nhật sau nước thăm dò", "bảng V" | 6-09 | **Đã làm** | |
| Nhãn "đầu, sau nước X" | 6-10 | **Đã làm** | |

Tóm lại, các lỗi gây hiểu sai đã được sửa hết: nhãn hình ở 6-03, ví dụ ô 1 ở 6-02, tham chiếu 01.20 ở 6-05. Các chỗ "phải đoán" thì phần lớn còn nguyên: số trên hình 6-04, chuyện hòa ở 6-06, bước học ở 6-07.

---

## Góp ý theo trang (những gì còn cần sửa)

### L01-6-01: nói thẳng hậu quả, giữ trần 30 âm tiết
Hiện trang có khoảng 28 âm tiết. Đề xuất thay ba dòng chữ bằng:
- "Ô 4 lớn nhất: chọn lại."
- "V(s̃₉) chỉ đổi khi X đi ô 9."
- "Hòa ô 6, phá hòa chọn ô 6: ô 9 có thể không được thử."

Ba dòng này khoảng 27 âm tiết. Sinh viên đọc ra ngay vì sao ô 9 có thể bị bỏ qua, không phải tự nối với mạch 4.

### L01-6-02: thay chữ bằng một hình so sánh
**Hình đề xuất:** hai nhánh cùng xuất phát từ thế cờ p, vẽ bằng cột nhỏ theo kiểu biểu đồ 6-01.
- Nhánh trái, "khai thác: X 4": cột ô 4 cao nhất (0,75); cột ô 9 xám, nhãn "0,5, chưa học".
- Nhánh phải, "thăm dò: X 9": nhãn "ván này: theo V kém hơn (0,5 < 0,75)"; cột ô 9 có mũi tên "được học".

Giữ hai dòng định nghĩa và bỏ dòng "Trực quan." vì hình đã mang ý đó. Như vậy trang có hình vẫn dưới trần 30. Trang sẽ cho thấy cái giá của thăm dò (ván này) và cái được (về sau), là ý cốt lõi của "khai thác và thăm dò".

### L01-6-03: tinh chỉnh
- Có thể thêm "a\*: nước tham lam (ô 4)" vào dòng định nghĩa. Hình đã có chữ "nhánh tham lam → ô 4" nên đây chỉ là tinh chỉnh.
- Tùy chọn: một chữ nối với mạch 4, ví dụ "nước ε-tham lam là một chính sách π". Khi đó Pr(a) chính là π(a | s) đã định nghĩa ở L01-4-02.

### L01-6-04: ý tưởng cần một cập nhật bằng số (điểm sửa quan trọng nhất)
- Ghi giá trị lên hình:
  - "V = 0,75" dưới "sau X 4";
  - "V = 0,5" dưới "sau X 9";
  - "V = 1" dưới thế cờ "thắng ngay";
  - trên mũi tên bị gạch: "mục tiêu 0,5 < 1".

  Mỗi nhãn ≤ 5 âm tiết nên không tính vào trần.
- Thay "Sau X 9 vẫn học từ O 6." bằng "Sau X 9 vẫn học: thăm dò để biết V(s̃₉)." Câu này nêu đúng lý do của dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò`.
- Có số ở trang này thì câu (c) của L01-6-10 bị lộ đáp án. Đề xuất đổi (c) sang trường hợp đối chứng: "(c) Nếu ở q X đi X 6 (tham lam) thay vì X 9, V(s̃₄) bằng bao nhiêu?" Đáp án: 0,75 + 0,5 (1 − 0,75) = 0,875. Khi đó lời giải L01-6-11 (c) đổi theo, và đặt cạnh nhau sẽ cho thấy rõ 0,625 (học từ nước thăm dò, sai) khác 0,875 (học từ nước tham lam).

### L01-6-05: một dòng điểm cài đặt (khuyến nghị)
Trang hiện khoảng 22 âm tiết. Thêm dưới khối mã giả bên trái: "**Lưu ý:** so sánh < chặt, nước hòa không là thăm dò; kiểm: ε = 0 cho lại 0,25 rồi 0,75." Sinh viên thấy cách kiểm thuật toán mới bằng đúng ca kiểm của L01-5-07.

### L01-6-06: nói nốt chuyện sau khi hòa
- Đổi "Diễn giải: ô 9 ngang ô 4." thành "Diễn giải: ô 9 ngang ô 4, phá hòa vẫn chọn ô 4; thử ô 9 thêm một lần: 0,875." Nếu lint báo vượt trần 40, rút "(bước học)" ở dòng đầu, vì "bước học" đã có ở mạch 5.
- Khi L01-6-04 đã có cập nhật bằng số cho nhánh bỏ, lượt chạy tay không cần thêm lượt bấm cho nhánh bỏ. Vòng rút gọn chỉ đòi một bước chạy tay.

### L01-6-07: thống nhất thuật ngữ, nối với α = 0,5
- "Đích" đang được dùng cho hai thứ khác nhau:
  - hàng 1: "đích đứng yên", nghĩa là xác suất thắng thật không đổi;
  - hàng 4: "đích tham lam", nghĩa là *mục tiêu* của (5.1).

  "Mục tiêu" là thuật ngữ đã định nghĩa (L01-5-04, số hạng (3)), và Tổng kết L01-7-03 dùng "mục tiêu tham lam", "lấy trung bình". Đề xuất:
  - hàng 1: "giá trị thật đứng yên | giá trị thật đổi";
  - hàng 3: "lấy trung bình mục tiêu";
  - hàng 4: "mục tiêu tham lam".
- Ô "Nếu thiếu" của hàng bước học: đổi "dao động" thành "cố định (0,5 ở chạy tay): dao động". Sinh viên biết ngay lượt chạy tay chưa thỏa giả thiết này. Nếu vượt trần 50, rút ô "Vai trò" hàng 1 thành "đích đứng yên" như cũ.

### L01-6-08
- Đổi "(1 : 0,025)" thành "1/0,025 = 40", ví dụ: "Trung bình 1/0,025 = 40 lần qua p mới thử ô 9."

### L01-6-10
- "Đầu vào: Thuật toán 01.23" lặp lại đúng lỗi đã sửa ở 6-05: số 01.23 không có trên mặt trang L01-6-05. Đổi thành "Đầu vào: học giá trị với nước ε-tham lam, α = 0,5, ván như hình, bảng:".
- Câu (c): xem đề xuất ở L01-6-04.

---

## Kiểm trình tự (NT-RL-14): mạch cải tiến của bài khái niệm

| Bước | Trang | Đánh giá |
|---|---|---|
| Trang tiêu đề không có dòng dẫn (NT-RL-18) | 6-00 | Đạt (đã sửa) |
| Mở bằng giới hạn cụ thể của thuật toán trước | 6-01 | Đạt, có số; còn thiếu câu "có thể không được thử" |
| Khái niệm: vấn đề → trực giác → phát biểu | 6-01 → 6-02 | Đạt, nhưng trang 6-02 toàn chữ |
| Phát biểu ε-tham lam, ví dụ bằng hình | 6-03 | Đạt; định nghĩa đứng trước ví dụ, lệch nhẹ, chấp nhận được |
| Ý tưởng kèm một cập nhật tính tay | 6-04 | **Lệch:** ý tưởng bỏ cập nhật không có số nào |
| Listing đủ bước, chia hàm con, tô dòng đổi | 6-05 | Đạt |
| Chạy tay hiện dần ngay sau listing | 6-06 | Đạt (5 lượt bấm) |
| Điểm cài đặt | — | Không có. Luật cho cải tiến đi vòng rút gọn, không đòi bước này, nên không trừ; khuyến nghị một dòng "Lưu ý:" |
| Đánh giá | 6-07 | Đạt: điều kiện hội tụ kèm vai trò từng giả thiết |
| "Câu hỏi:" | 6-08 | Đạt |
| "Bài tập: …" cuối mạch; bài tổng hợp có lời giải ở mạch nội dung cuối | 6-09, 6-10, 6-11 | Đạt; riêng 6-10 còn tham chiếu "Thuật toán 01.23" |

Hai chỗ lệch tính vào **Mạch dẫn dắt**: 6-04 (ý tưởng không có cập nhật bằng số) và 6-10 (tham chiếu mã thuật toán không có trên mặt trang).

---

## Các điểm trừ

- **Ý đồ của mạch**
  - L01-6-01: hậu quả "ô 9 có thể không bao giờ được thử" phải tự suy từ luật phá hòa của mạch trước. Sửa: dòng chữ mới đề xuất ở L01-6-01.
- **Hiểu trực quan thuật toán**
  - L01-6-04: lý do bỏ cập nhật không có số; lý do nhớ thế cờ sau nước thăm dò chưa thành lời. Sửa: thêm số lên hình, đổi câu "vẫn học".
  - L01-6-06: không nói ô 9 vượt ô 4 bằng cách nào sau khi hòa. Sửa: đổi "Diễn giải".
- **Mạch dẫn dắt**
  - L01-6-04: ý tưởng không có cập nhật tính tay.
  - L01-6-10: "Thuật toán 01.23" không có trên mặt trang.
- **Trực quan hóa**
  - L01-6-02: so sánh khai thác và thăm dò vẫn viết bằng chữ.
  - L01-6-04: hình không có giá trị V.
- **Liên kết ví dụ–toán**
  - L01-6-04: phép cập nhật bị bỏ không có dòng thay số ở phần lý thuyết.
  - L01-6-08: "(1 : 0,025)" không có đường tính rõ.
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: "bước học giảm thích hợp" chưa có nghĩa cụ thể, chưa đối chiếu với α = 0,5 cố định khi chạy tay.
  - L01-6-07: "đích" dùng hai nghĩa, lệch với Tổng kết.
  - L01-6-04: quy tắc bỏ cập nhật chỉ có trực giác bằng chữ.
- **Từ lý thuyết đến thuật toán**
  - L01-6-05: dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò` đã có chỗ dựa ở 6-04, nhưng chỉ là sự việc, chưa phải tính chất hay mục tiêu con. Sửa: câu "thăm dò để biết V(s̃₉)".

---

## Câu hỏi cho tác giả

1. **Điểm cài đặt cho mạch cải tiến trong bài khái niệm.** Luật cho cải tiến đi vòng rút gọn (ý tưởng, listing, một bước chạy tay, đánh giá một dòng), không có bước cài đặt. Đề bài lại kể "điểm cài đặt" trong mạch thuật toán. Tôi hiểu là mạch 6 không bắt buộc, nên không trừ điểm. Thầy/cô xác nhận giúp có đúng vậy không, hay muốn có một dòng "Lưu ý:" ở L01-6-05?
2. **Số liệu ở L01-6-04 và câu (c) của bài tổng hợp.** Đề xuất của tôi là đưa phép tính 0,75 → 0,625 lên trang ý tưởng, và đổi câu (c) sang trường hợp X 6 (0,875). Thầy/cô có đồng ý đổi đề Bài tập 01.9 (c) trong tệp bài tập không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L01-6-01 nay có số, sinh viên tự thấy vì sao cần thăm dò; còn ý "ô 9 có thể không bao giờ được thử" phải suy từ luật phá hòa của mạch trước, và mục Kể lại còn chỗ hở ở 6-04, 6-06, 6-07. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được ý tưởng, các bước và vì sao ε-tham lam giải được vấn đề; nhưng bước then chốt "bỏ cập nhật" ở L01-6-04 không có số, lý do nhớ thế cờ sau nước thăm dò chưa thành lời, và L01-6-06 không nói chuyện gì xảy ra sau khi hòa. |
| Mạch dẫn dắt | 8 | Mốc 8: đã sửa dòng dẫn và tham chiếu 01.20, thứ tự giới hạn → khái niệm → listing → chạy tay → hội tụ → câu hỏi → bài tập đúng; còn lệch ở L01-6-04 (ý tưởng không có cập nhật bằng số) và L01-6-10 ("Thuật toán 01.23"). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L01-6-03 nay phân biệt đúng nhánh ε với nước thăm dò, hình L01-6-01 có số; L01-6-02 vẫn là so sánh viết bằng chữ, hình L01-6-04 thiếu giá trị V. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức ε-tham lam và phép cập nhật đều có dòng thay số khớp màu với mạch 5; riêng phép cập nhật bị bỏ chưa có dòng thay số ở phần lý thuyết (L01-6-04). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: cột "Vai trò" ở L01-6-07 nay mang ý tưởng chứng minh; còn giả thiết bước học chưa có nghĩa cụ thể và chưa đối chiếu với α = 0,5, và quy tắc bỏ cập nhật chỉ có trực giác bằng chữ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi dòng tô của listing gắn với một trang (6-02, 6-03, 6-04); riêng dòng nhớ thế cờ sau nước thăm dò mới có sự việc làm chỗ dựa, chưa có lý do. |
