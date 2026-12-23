# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 66 trang (L02-6-11, L02-6-12, L02-1-07, L02-7-02, L02-1-03, L02-1-10, L02-2-03, L02-2-07, L02-1-05, L02-2-01, L02-3-01, L02-3-04, L02-3-06, L02-3-08, L02-3-10, L02-3-07, L02-4-05, L02-4-08, L02-4-01, L02-5-05, L02-5-06, L02-5-08, L02-5-11, L02-5-01, L02-6-04, L02-6-10, L02-7-04, L02-6-01, L02-1-06, L02-1-08, L02-1-09, L02-2-02, L02-2-05, L02-2-06, L02-2-04, L02-3-02, L02-3-09, L02-3-03, L02-3-05, L02-4-03, L02-4-02, L02-4-06, L02-4-04, L02-4-07, L02-5-03, L02-5-02, L02-5-04, L02-5-07, L02-5-10, L02-5-09, L02-6-06, L02-6-02, L02-6-03, L02-6-07, L02-6-05, L02-6-08, L02-6-09, L02-1-01, L02-2-00, L02-3-00, L02-4-00, L02-5-00, L02-6-00, L02-7-00, L02-1-04, L02-7-01).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 02, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
Đang viết báo cáo. Tôi đã đọc hết storyboard chung, storyboard các mạch và các đoạn liên quan trong ghi chú.

# Rà soát storyboard Bài 02: Giao diện tác tử–môi trường

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `storyboard-cac-mach.md`.)*

### 1. Ý đồ của bài

Ở Bài 01 tôi tính được giá trị của một thế cờ vì hai điều kiện: X thấy cả bàn cờ, và ván dừng sau tối đa năm nước (L02-1-05). Xe đua phá cả hai điều kiện. Người lái có thể chỉ thấy đèn báo, còn lái chậm mãi thì sau n bước tổng thưởng là n, không dừng ở số nào (L02-1-10). Vì vậy cần biết phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định (L02-1-07).

Bài đi lần lượt qua các bước sau:
- ghi một bước và một lượt (mạch 2);
- xét khi nào thông tin hiện tại đủ để dự báo, rồi viết luật thành bảng (mạch 3);
- gộp tổng vô hạn bằng chiết khấu (mạch 4);
- lấy kỳ vọng dưới một chính sách cố định (mạch 5);
- kiểm phần thưởng có đo đúng điều cần đạt không (mạch 6).

Các chỗ không kể lại được:
- **Đèn báo sáng khi nào, lượt bắt đầu ở đâu: không rút ra được từ trang chiếu (L02-1-05, L02-1-06, L02-3-01).** L02-3-01 viết "Nhắc lại: lượt bắt đầu ở Mát", nhưng trước đó không trang nào nêu điều này. Cũng không trang nào nói đèn chỉ sáng ở Quá nhiệt. Thiếu luật đèn thì không hiểu được hai số 0 và ½.
- **Vì sao mạch 6 thuộc câu hỏi trung tâm: không rút ra được từ trang chiếu (L02-1-07, L02-5-11 → L02-6-01).** Câu hỏi chỉ đòi "một giá trị xác định", mà sau mạch 5 điều đó đã đạt. Điều kiện "đo đúng điều cần đạt" chỉ xuất hiện ở L02-7-02.

### 2. Các phương pháp

Bài không có thuật toán. Tôi kể lại các cách làm mà bài dạy.

**(a) Ghi tương tác bằng mẫu chuyển và quỹ đạo (L02-2-01 … L02-2-03).**
- Ý tưởng: mỗi bước gồm bốn đại lượng: trạng thái, hành động, phần thưởng đến sau, trạng thái kế.
- Cách làm: nối các bước thành dãy, đánh số thời gian, rồi nhân xác suất từng bước. Quỹ đạo mẫu có T = 4 và xác suất ⅛.
- Vì sao giải được vấn đề: đã có chỉ số thống nhất thì mới nói được "thấy gì ở bước t" và "dừng ở T".
- Cách làm này kể lại được đủ.

**(b) Kiểm tra tính Markov (L02-3-01 … L02-3-04).**
- Ý tưởng: lấy hai lịch sử có cùng biểu diễn. Nếu chúng cho hai dự báo khác nhau thì biểu diễn không đủ.
- Cách làm: chọn hai lịch sử cùng đèn tắt, cùng hành động nhanh, rồi tính xác suất đèn sáng ở bước sau cho từng lịch sử: được 0 và ½.
- Lịch sử đầy đủ luôn đạt. Quan sát đầy đủ cũng đạt, vì "cùng quan sát thì cùng trạng thái, đủ quyết định bước sau".
- **Vì sao trạng thái đủ quyết định bước sau: không rút ra được từ trang chiếu (L02-3-04).** Ý "luật của xe chỉ phụ thuộc trạng thái và hành động" chỉ được hình thức hóa ở L02-3-07, tức ba trang sau.

**(c) Cửa sổ quan sát (L02-3-06).**
- Cách làm: giữ m bước gần nhất. Kích thước cố định, nhưng không bảo đảm tính Markov.
- **Vì sao cửa sổ hỏng trên xe đua: không rút ra được từ trang chiếu (L02-3-06).** Hình là một cửa sổ trượt chung chung, không có ví dụ xe đua.

**(d) Viết luật thành hàm động lực (L02-3-07 … L02-3-09).**
- Ý tưởng: mỗi cạnh của đồ thị chuyển là một giá trị p(s′, r | s, a).
- Cách làm: cộng theo r để được xác suất chuyển. Nhân r với p rồi cộng để được phần thưởng kỳ vọng, ví dụ ô (Mát, nhanh) cho 2.
- **Vì sao chuyển từ cửa sổ sang hàm động lực: không rút ra được từ trang chiếu (L02-3-06 → L02-3-07).**
- **"Xe đua là MDP hữu hạn, kể cả khi chỉ thấy đèn" (L02-3-09) mâu thuẫn với L02-3-02 ("đèn báo không có tính Markov").** Mặt trang không tách "môi trường là MDP" với "tác tử chỉ quan sát một phần", nên sinh viên dễ hiểu sai.

**(e) Lợi tức chiết khấu và tính ngược (mạch 4).**
- Ý tưởng: phần thưởng chờ thêm một bước thì nhân thêm γ, nên tổng vô hạn thành hữu hạn. Ví dụ 1 + ½ + ¼ + ⋯ = 2.
- Cách làm: bắt đầu từ G_T = 0 rồi đi ngược, mỗi bước lấy G_t = R_{t+1} + γ·G_{t+1}. Quỹ đạo mẫu cho −10, −3, −0,5, 1,75.
- Khác phương pháp trước: không cộng cả chuỗi, mỗi bước chỉ dùng số vừa tính.
- **Chặn 20 (L02-4-04) không có đường tính:** R_max = 10 không có trên trang.
- **Vì sao G_T = 0 khi tổng chạy tới ∞:** trạng thái hấp thụ chỉ đến ở L02-4-06, sau khi đã dùng G_T = 0.

**(f) Tính v_π, q_π không qua hệ thức một bước (L02-5-04 … L02-5-08).**
- Ý tưởng: giá trị là trung bình lợi tức. Theo tính tuyến tính của kỳ vọng, có thể lấy trung bình phần thưởng từng bước rồi nhân trọng số.
- Cách làm:
  1. Tìm phân phối của trạng thái ở bước k.
  2. Suy ra phần thưởng kỳ vọng ở bước k.
  3. Nhân với γ^k.
  4. Cộng lại.
- Với q_π: ấn định hành động đầu, sau đó đi theo π. Kết quả là 2,75 < 3,5.
- Khác (e): (e) tính một quỹ đạo, (f) lấy trung bình trên mọi quỹ đạo.
- **Công thức tổng quát v_π(s) = Σ_k γ^k·E_π[R_{k+1} | S_0 = s]: không rút ra được từ trang chiếu (L02-5-05).** Trang chỉ có bảng số và một dòng thay số, nên đây là bước nhảy chính của bài.
- **Vì sao Pr(S_k = M) = ½ với mọi k ≥ 1:** dòng "Bước sau ở Mát hay Nóng, mỗi bên một nửa" chỉ nói về một bước.
- **Số 1,5 trong hàng E[R]:** không có đường tính ½·2 + ½·1.
- **Ký hiệu π(s) (L02-5-07):** chưa được đặt; trước đó chỉ có π(a | s).

**(g) Cộng hằng số, chi phí mỗi bước (L02-6-03 … L02-6-05).**
- Ý tưởng: cộng b vào mọi phần thưởng thì lợi tức tăng thêm b nhân tổng trọng số của các bước còn sống.
- Khi lượt không kết thúc: mọi giá trị dịch đều, thứ tự giữ.
- Khi lượt kết thúc được: lượng cộng phụ thuộc thời điểm dừng. Với c > 12,5, cố ý quá nhiệt lại lợi hơn.
- **Vì sao muốn cộng hằng số: không rút ra được từ trang chiếu (L02-6-02 → L02-6-03).** Câu "Sửa đơn giản nhất" không nói sửa cái gì.

**(h) Định hình theo thế năng (L02-6-06 … L02-6-09).**
- Ý tưởng: thưởng thêm có dạng hiệu thế năng thì cộng lại trên quỹ đạo sẽ triệt tiêu, nên mọi giá trị chỉ giảm đi Φ(s), và thứ tự các chính sách giữ nguyên.
- Khác (g): lượng thêm không phụ thuộc chính sách.
- **F trên từng cạnh của xe đua: không rút ra được từ trang chiếu (L02-6-07, L02-6-09).** Câu nối "Thế năng thưởng việc giữ xe mát" ngược với bảng ngay dưới: v′(M) giảm từ 3,5 xuống 2,5, và ở lại Mát bị trừ ½ mỗi bước.

### 3. Các công thức chính

- **Mẫu chuyển (S_t, A_t, R_{t+1}, S_{t+1}) (L02-2-02).** Bốn nhãn, thay số (M, nh, 2, N). Chỉ số t+1 nói phần thưởng đến sau hành động. Kể lại được.
- **Định nghĩa tính Markov (L02-3-02).** Vế trái và vế phải là dự báo (phần thưởng, biểu diễn kế) từ hai lịch sử có cùng biểu diễn. Thay số: 0 và ½. Kể lại được, với điều kiện hình L02-3-01 mang đủ đường tính.
- **p(s′, r | s, a) (L02-3-07).** Bốn nhãn, thay số ½. Kể lại được.
- **p(s′ | s, a) và r(s, a) (L02-3-08).** Một công thức bỏ biến r, một công thức lấy trung bình r. Bảng có ô (M, nh) ghi đường tính. Kể lại được.
- **G_t = Σ γ^k·R_{t+k+1} (L02-4-02).** "Trọng số" đo độ nhẹ của phần thưởng muộn. Thay số: 1 + ½ + ⋯ = 2. Kể lại được.
- **Truy hồi và chặn R_max/(1−γ) (L02-4-04).** Truy hồi kể lại được. **Chặn 20 thì không**, vì thiếu R_max = 10.
- **Xác suất đoạn quỹ đạo (L02-5-03).** Nhãn (1) là tác tử chọn, (2) là môi trường phản hồi. Thay số: ¼. Kể lại được.
- **v_π(s) = E_π[G_t | S_t = s] (L02-5-04).** Ba nhãn, thay số: luôn chậm cho 2. Phép tính cho π₁ thì dùng một công thức không có trên trang (xem (f)).
- **q_π(s, a) (L02-5-07).** Nhãn "hành động đầu ấn định". Thay số ở L02-5-08. Kể lại được, trừ ký hiệu π(s) và hệ số ½ trong "1,5·½".
- **G′ = G + b/(1−γ) (L02-6-03).** Thay số: b = −1, lợi tức từ 2 thành 0. Kể lại được.
- **v′_π = v_π + b·E[Σ_{k<T} γ^k] (L02-6-05).** **Số hạng E[Σ_{k<T} γ^k] không có nghĩa trên ví dụ: không rút ra được từ trang chiếu (L02-6-05).** Nó chính là hệ số 2 (xe không dừng) và 1 (dừng ngay) ở L02-6-04, nhưng hai trang không nối với nhau.
- **F = γ·Φ(s′) − Φ(s) (L02-6-07).** Hai nhãn có. **Không có giá trị F nào trên xe đua (L02-6-07, L02-6-09).**
- **v′_π = v_π − Φ (L02-6-08).** Thay số ở L02-6-09. Bước "tổng co lại" chỉ có bằng lời.

## Nhận xét mạch truyện cả bài

### Thứ tự các mạch

Thứ tự 2 → 3 → 4 → 5 → 6 hợp lý và theo đúng chuỗi phụ thuộc: chỉ số, rồi luật, rồi lợi tức, rồi kỳ vọng, rồi phần thưởng đúng ý. Mạch 3 và mạch 4 xử lý đúng hai điều kiện bị phá ở L02-1-05, nhưng theo thứ tự "thấy" trước, "dừng" sau. Bảng L02-1-05 không nói hai điều kiện ấy dẫn tới việc gì. Sinh viên chỉ thấy mạch 3 và mạch 4 sửa hai điều kiện đó sau khi học xong.

Mạch 3 (11 trang, 21 phút) mang hai khái niệm: tính Markov và hàm động lực/MDP. Chỗ nối giữa hai khái niệm là chỗ yếu nhất của bài.

### Câu hỏi và đầu ra của từng mạch, như sinh viên đọc được

| Mạch | Câu hỏi đọc được từ trang | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | Vì sao cách của Bài 01 không dùng được cho xe đua? | hai điều kiện bị phá, đồ thị chuyển, câu hỏi trung tâm | thiếu luật đèn và điểm bắt đầu; nguồn của ứng dụng không trên mặt trang |
| 2 | Ghi một bước, một lượt, chỗ dừng thế nào? | mẫu chuyển, quỹ đạo T = 4 với xác suất ⅛, ranh giới, theo lượt/tiếp diễn, cắt lượt | quỹ đạo được dùng lại ở L02-4-05; ranh giới chen giữa quỹ đạo và chỗ dừng |
| 3 | Khi nào thông tin hiện tại đủ để dự báo, và viết luật ra sao? | định nghĩa, mệnh đề, bảng p và r, MDP hữu hạn | thiếu lý do chuyển từ cửa sổ sang hàm động lực; dòng MDP dễ gây hiểu sai |
| 4 | Gộp tổng vô hạn thành một số? | G_t, truy hồi, 1,75, chặn 20 | trạng thái hấp thụ đến muộn; 20 không có đường tính |
| 5 | Lợi tức ngẫu nhiên thì lấy số nào? | v_{π₁} = (3,5; 2,5), q = 2,75, dự đoán/điều khiển | thiếu công thức tổng quát của cách tính; trang mê cung L02-5-09 đi lạc mạch |
| 6 | Giá trị có đo đúng điều cần đạt không? | ngưỡng 12,5, v′ = v − Φ, robot mê cung | câu hỏi này không có trong câu hỏi trung tâm; F không có số trên xe đua |
| 7 | Trả lời câu hỏi trung tâm | bốn điều kiện, bảng, câu hỏi tự kiểm tra | bảng thiếu cột giới hạn (xem mục Câu hỏi cho tác giả) |

### Liên kết giữa các mạch

- **1 → 2** ("Cần ghi từng bước của xe"): thiếu lý do. Nên viết rõ: muốn nói "thấy gì" và "dừng khi nào" thì trước hết phải ghi từng bước.
- **2 → 3, 3 → 4, 4 → 5**: tốt. Câu nối nêu đúng kết quả nhận được và nhu cầu mới.
- **5 → 6** ("Giá trị đo theo phần thưởng đã cho"): đúng, nhưng câu hỏi trung tâm chưa chuẩn bị cho ý "đo đúng".
- **Ranh giới (mạch 2) → mạch 6**: ranh giới đặt luật thưởng phía môi trường, nhưng mạch 6 không nhắc lại ý này. Mạch 6 lại là nơi ý này có ích nhất, vì người thiết kế đặt luật thưởng mà tác tử không đổi được.
- **L02-5-09 → L02-6-12**: mê cung có thưởng −1 mỗi bước cho giá trị bằng trừ số bước. Đó đúng là cách sửa (c) của bài tổng hợp, nhưng hai trang không nối với nhau.

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | **Đạt.** Không có listing, không có chạy tay. |
| Mạch mở đầu: bài toán → ví dụ chung → ứng dụng có nguồn | **Lệch nhẹ.** Thứ tự L02-1-05 → 1-06 → 1-08, 1-09 đúng, nhưng có L02-1-07 chen giữa. **Nguồn của cả ba ứng dụng không trên mặt trang**: L02-1-08 (Szepesvári), L02-1-09 (Gymnasium), L02-6-01 (Clark và Amodei). Gymnasium còn vắng ở L02-7-06. |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch ba chỗ** (chi tiết ở dưới) |
| Mỗi mạch nội dung có "Câu hỏi:" | **Đạt.** L02-2-07, 3-04, 3-10, 4-08, 5-11, 6-10; mạch 1 có L02-1-10. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | **Đạt** (L02-6-11, L02-6-12) |
| v_π, q_π tính không qua phương trình Bellman | **Đạt** (L02-5-05, 5-06, 5-08 dùng phân phối của S_k). Nhưng công thức tổng quát của cách tính này vắng (xem (f)). |

Ba chỗ lệch của mạch khái niệm:
- **L02-3-07**: hàm động lực được định nghĩa trước trực giác. Dòng "Trực quan." đứng sau định nghĩa, không có vấn đề dẫn vào.
- **L02-6-07 → L02-6-09**: định hình được phát biểu (định nghĩa và mệnh đề) trước khi có ví dụ số. Số trên xe đua đến hai trang sau.
- **L02-4-06**: trạng thái hấp thụ đến sau khi G_T = 0 đã được dùng ở L02-4-04 và L02-4-05.

Các chỗ lệch này tính là điểm trừ của tiêu chí "Mạch dẫn dắt".

## Điểm trừ và đề xuất (xếp theo mức ưu tiên)

### Ưu tiên 1: những chỗ sinh viên không kể lại được

1. **L02-1-06, L02-3-01: thiếu luật đèn và điểm bắt đầu** (Ý đồ của mạch, Liên kết ví dụ–toán). Thêm vào hình `racing-mdp.svg` ba nhãn ngắn, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm: mũi tên "bắt đầu" vào Mát, "đèn tắt" dưới Mát và Nóng, "đèn sáng" dưới Quá nhiệt. Khi đó dòng "Nhắc lại:" ở L02-3-01 mới đúng nghĩa.

2. **L02-5-05: thiếu công thức của cách tính** (Hiểu trực quan, Từ lý thuyết đến thuật toán).
   - Thêm công thức hiển thị thứ hai (trang có 1, trần là 2) có nhãn: $v_\pi(s)=\sum_k \underbrace{\gamma^k}_{(1)}\,\underbrace{\mathbb E_\pi[R_{k+1}\mid S_0=s]}_{(2)}$, với chú giải "(1) trọng số · (2) thưởng trung bình bước k".
   - Đổi dòng chữ thành "Từ Mát hay Nóng, bước sau đều nửa–nửa."
   - Ghi "½·2+½·1" vào ô 1,5. Số trong ô bảng không tính.
   - Ở L02-5-08, viết rõ "1,5·(¼+⅛+⋯)".

3. **L02-3-09: dòng MDP dễ gây hiểu sai** (Mạch dẫn dắt; mốc 6 vì có lỗi làm sinh viên hiểu sai). Thay bằng: "Theo mức nhiệt, xe đua là MDP hữu hạn. Người lái chỉ thấy đèn thì quan sát một phần." Khoảng 35/40.

4. **L02-6-07 → L02-6-09: định hình thiếu số, câu nối sai hướng** (Liên kết ví dụ–toán, Trực quan hóa, Mạch dẫn dắt).
   - Đưa L02-6-09 lên trước L02-6-08.
   - Trên L02-6-09 thêm hình đồ thị xe đua ghi F trên từng cạnh: Mát→Mát −½, Mát→Nóng −1, Nóng→Mát +½, Nóng→Nóng 0, Nóng→Quá nhiệt 0.
   - Thêm một dòng: "luôn chậm từ Mát: tổng F = −1 = −Φ(M)".
   - Đổi câu nối thành "Thế năng cao ở Mát: về Mát được cộng, rời Mát bị trừ."
   - Bỏ dòng "Diễn giải:" vì hình đã mang ý này. Trang có hình còn khoảng 24/30.
   - Bảng v′ chuyển thành dòng "Ý nghĩa:" của L02-6-08.
   - Cách sắp xếp này sửa cả lệch "ví dụ có số → phát biểu" lẫn lệch NT31.

5. **L02-6-05: số hạng E[Σ_{k<T} γ^k] chưa có nghĩa** (Liên kết ví dụ–toán). Ở L02-6-04, gắn nhãn (1)/(2) dưới hệ số 2c và c: "(1) xe không dừng, tổng trọng số 2 · (2) dừng sau một bước, tổng 1". Bỏ dòng "Nhắc lại:" vì 2,5 đã có trong công thức hiển thị. Trang vẫn ≤ 30.

### Ưu tiên 2: chỗ chuyển thiếu lý do và lệch trình tự (Mạch dẫn dắt)

6. **L02-3-06 → L02-3-07.** Đổi câu nối của L02-3-07 thành "Theo mức nhiệt, mỗi cạnh của đồ thị là một xác suất." Câu này đặt trực giác trước định nghĩa. Bỏ dòng "Trực quan." ở cuối trang, còn khoảng 36/40. Đưa phần trực quan sang L02-3-08 (20/40) dưới dạng hình trích hai cạnh ra từ (Mát, nhanh), mỗi cạnh xác suất ½, thưởng 2.
7. **L02-3-04 (b).** Đổi thành "cùng quan sát thì cùng trạng thái, nên cùng các cạnh của đồ thị chuyển". Độ dài giữ nguyên, và phần (b) dựa vào hình sinh viên đã thấy.
8. **L02-4-06.** Chuyển lên ngay sau L02-4-02. Đổi câu nối thành "Lượt dừng ở T, tổng vô hạn vẫn dùng được."
9. **L02-2-04.** Chuyển lên ngay sau L02-2-01, vì vòng tương tác đã vẽ hai bên. Khi đó L02-2-03, quỹ đạo dừng ở T = 4, nối thẳng sang L02-2-05 "Lái chậm mãi thì không dừng".
10. **L02-6-02 → L02-6-03.** Đổi câu nối thành "Chỉnh hay gặp: cộng một hằng số, như chi phí mỗi bước." Ở L02-6-02, gộp dòng "Nhắc lại:" với ý của mạch 2: "luật thưởng thuộc môi trường, do người thiết kế đặt".
11. **L02-1-08, L02-1-09, L02-6-01: thiếu nguồn.**
    - L02-1-08: thêm "(Szepesvári 2010)", khoảng 33/40.
    - L02-1-09: đổi câu nối thành "Gymnasium 1.4.0 dùng cùng khuôn".
    - L02-6-01: thêm nhãn hình ngắn "Clark, Amodei 2016".
    - L02-7-06: thêm Gymnasium.
12. **L02-1-05.** Thêm cột "Cần" với hai ô "thông tin đủ" và "tổng hữu hạn", khoảng 36/40. Sinh viên sẽ thấy ngay vì sao có mạch 3 và mạch 4.
13. **L02-1-07 (tùy chọn).** Chuyển ra sau L02-1-09. Bài toán → ví dụ → ứng dụng liền nhau, và câu hỏi "một tương tác" được đặt sau khi đã thấy cùng khuôn ở tồn kho và Gymnasium.
14. **Mạch 6 và câu hỏi trung tâm.** Đổi câu nối của L02-5-11 thành "Giá trị xác định chưa chắc đo đúng điều cần đạt."

### Ưu tiên 3: trực quan hóa và tinh chỉnh

15. **L02-5-03.** Thay dòng "Đoạn M, nhanh, 2, N, chậm, 1, M dưới π₁:" bằng một hình dải: các mũi tên tác tử (hệ số 1) xen với mũi tên môi trường (hệ số ½), cùng màu với hai nhãn của công thức. Trang khoảng 21/30.
16. **L02-5-09.** Thay mê cung bằng hình "phân phối lợi tức của π₁ từ Mát": mọi lợi tức nằm giữa 3 và 4, có vạch trung bình 3,5. Hình này khép vòng với L02-5-01 ("một cách lái, nhiều lợi tức") và là hình kết quả trên ví dụ chung. Nếu giữ mê cung, thêm ở L02-6-12 (c) cụm "như mê cung ở mạch 5".
17. **L02-5-01.** Thay "gần 4", "gần 3" bằng đúng các giá trị 4 và 3, rồi thêm dòng "Mọi lượt: lợi tức giữa 3 và 4", khoảng 37/40.
18. **L02-6-06.** Thêm hình vòng đạp xe: mũi tên "+" khi đi về đích, "0" khi đi ra xa, cùng nhãn nguồn. Chuyển câu xe đạp vào nhãn hình, trang khoảng 20/30.
19. **L02-3-06.** Vẽ cửa sổ trên xe đua: hai lịch sử có cùng cửa sổ "chậm, chậm" cho xác suất đèn sáng 0 và ⅛ (ghi chú đã có số β₃ = ⅛).
20. **L02-4-04.** Viết "$\lvert G_t\rvert\le 10/(1-\tfrac12)=20$" thay cho "$\lvert G_t\rvert\le20$". Số ký hiệu nội dòng không đổi.
21. **L02-6-08.** Thêm công thức hiển thị thứ hai cho tổng co lại: $\sum_k\gamma^k(\gamma\Phi(S_{k+1})-\Phi(S_k))=-\Phi(S_0)$.
22. **Các chỉnh nhỏ:**
    - L02-5-07: viết "Nếu π luôn chọn a ở s: q_π(s, a) = v_π(s)", thay cho π(s) chưa được đặt.
    - L02-2-06: thêm nhãn "truncated" trên hình để nối với L02-1-09.
    - L02-2-05: ô bảng ghi "tiếp diễn (dù có Quá nhiệt)".

## Câu hỏi cho tác giả

1. **L02-7-03.** Luật cố định đòi bảng phương pháp ở Tổng kết có cột "giới hạn". Bảng hiện có ba cột `Kết quả | Giả thiết | Công thức` theo CLAUDE.md của học phần, và đã ở 59/60. Thêm cột thì phải tách bảng thành hai trang (deck lên 71/72 trang). Hơn nữa, giới hạn tự nhiên của hàng v_π là "cần phương trình Bellman", mà ý về bài sau chỉ được nằm ở L02-7-06. Tác giả chọn tách trang, chọn ghi giới hạn mà không nêu tên Bài 03, hay giữ bảng hiện tại? Phần này không tính điểm trừ.
2. **L02-3-05.** Trang có hình nhưng dùng tiêu đề "So sánh" để được trần 60 thay vì 30, với 43 âm tiết nhãn hình. Trần nào áp dụng cho trang "So sánh" có hình?
3. **Câu hỏi trung tâm (L02-1-07).** Câu hỏi giữ đúng câu của ghi chú nên không nói tới "đo đúng điều cần đạt", trong khi L02-7-02 trả lời cả ý đó. Tác giả có muốn mở rộng câu hỏi trong ghi chú không? Đề xuất 14 chỉ vá được phần này trên deck.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy được vì sao cần từng mạch từ L02-1-05 và các câu nối, nhưng luật đèn, điểm bắt đầu (L02-1-06, L02-3-01) và chỗ của mạch 6 trong câu hỏi trung tâm phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các cách làm (tính ngược lợi tức, tính v_π bằng phân phối S_k, cộng hằng số, định hình) nói được vì sao, nhưng bước then chốt ở L02-5-05 chỉ có số mà không có công thức tổng quát, còn định hình (L02-6-07) chỉ có công thức mà không có F trên ví dụ. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: có nhiều chỗ chuyển thiếu lý do (L02-3-06→3-07, L02-6-02→6-03, L02-5-09), ba chỗ lệch trình tự khái niệm (L02-3-07, L02-4-06, L02-6-07/6-09), và nguồn ứng dụng không trên mặt trang. |
| Trực quan hóa | 8 | Mốc 8: các hình đồ thị chuyển, hai lịch sử, trọng số γ và ngưỡng 12,5 mang ý chính, nhưng xác suất quỹ đạo (L02-5-03), hàm động lực (L02-3-07), vòng thưởng (L02-6-06) và định hình (L02-6-09) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có nhãn và dòng thay số, còn F, số hạng E[Σ_{k<T} γ^k] (L02-6-05) và chặn 20 (L02-4-04) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: các mệnh đề đều có dòng chứng minh và "Ý nghĩa:", nhưng phần (b) ở L02-3-04 dựa vào một giả thiết chưa nêu, còn tổng co lại ở L02-6-08 chỉ có bằng lời. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: truy hồi sinh ra cách tính ngược và tính tuyến tính sinh ra bảng S_k, nhưng bước từ tính Markov sang bảng động lực (L02-3-07) và công thức của cách tính v_π (L02-5-05) chưa gắn với tính chất đã nêu. |
