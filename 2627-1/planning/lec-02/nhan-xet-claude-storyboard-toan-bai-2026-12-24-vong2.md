# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 67 trang (L02-6-11, L02-6-12, L02-1-09, L02-7-02, L02-1-03, L02-1-10, L02-2-04, L02-2-07, L02-1-05, L02-2-01, L02-3-01, L02-3-04, L02-3-05, L02-3-06, L02-3-08, L02-3-10, L02-3-07, L02-4-06, L02-4-08, L02-6-13, L02-4-01, L02-5-04, L02-5-06, L02-5-08, L02-5-11, L02-5-01, L02-6-04, L02-6-01, L02-1-06, L02-1-07, L02-1-08, L02-7-04, L02-2-06, L02-2-02, L02-2-05, L02-2-03, L02-3-02, L02-3-03, L02-3-09, L02-4-04, L02-4-02, L02-4-03, L02-4-05, L02-4-07, L02-5-03, L02-5-07, L02-5-02, L02-5-05, L02-5-09, L02-5-10, L02-6-02, L02-6-03, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-1-01, L02-2-00, L02-3-00, L02-4-00, L02-5-00, L02-6-00, L02-7-00, L02-1-04, L02-7-01).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 02, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-09). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát storyboard Bài 02 (bản 2): Giao diện tác tử–môi trường

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`.)*

### 1. Ý đồ của bài

Ở Bài 01, giá trị của một thế cờ tính được vì hai điều kiện: X thấy cả bàn cờ, nên thông tin đủ, và ván dừng sau tối đa năm nước, nên tổng hữu hạn (L02-1-05). Xe đua phá cả hai điều kiện. Người lái chỉ thấy đèn báo, mà đèn tắt ở cả Mát lẫn Nóng. Lái chậm mãi thì vòng ở Mát không bao giờ dừng (L02-1-06, L02-1-10). Kho hàng và Gymnasium có cùng khuôn đặc tả (L02-1-07, L02-1-08). Từ đó có câu hỏi: phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định (L02-1-09)?

Sơ đồ neo cho biết bài đi qua năm việc:
- ghi từng bước (mạch 2);
- xét khi nào thông tin đủ để dự báo (mạch 3);
- làm tổng hữu hạn (mạch 4);
- lấy kỳ vọng (mạch 5);
- kiểm phần thưởng có đúng ý không (mạch 6).

Câu nối ở L02-5-11 ("Giá trị xác định chưa chắc đo đúng điều cần đạt") cho tôi biết vì sao còn mạch 6.

Phần này kể lại được đủ.

### 2. Các cách làm của bài

Bài không có thuật toán. Dưới đây tôi kể lại các cách đặc tả và các cách tính.

**(a) Ghi tương tác bằng mẫu chuyển và quỹ đạo (L02-2-01 … L02-2-06).**
- Ý tưởng: mỗi bước có bốn đại lượng. Tác tử chọn hành động khi chưa biết phần thưởng, nên phần thưởng mang chỉ số t+1.
- Tác tử chỉ chọn hành động. Môi trường trả phần còn lại, kể cả luật thưởng mà tác tử đã biết (ranh giới).
- Nối các mẫu chuyển thành quỹ đạo, nhân các xác suất được ⅛, quỹ đạo dừng ở T = 4.
- Kết thúc là xe vào Q. Cắt lượt là chương trình dừng trước đó.
- Không rút ra được từ trang chiếu (L02-2-05): trong hình, mũi tên ghi "coi là kết thúc", "thưởng thành 0" chỉ vào đoạn nét đứt. Tôi không biết đó là cách làm đúng hay cách làm sai. Dòng "trạng thái có số bước còn lại thì cắt lượt thành kết thúc" cũng phải đọc hai lần mới hiểu.

**(b) Kiểm tra tính Markov (L02-3-01 … L02-3-05).**
- Ý tưởng: lấy hai lịch sử có cùng biểu diễn. Nếu chúng cho hai dự báo khác nhau thì biểu diễn không đủ.
- Cách làm: hai lịch sử cùng đèn tắt, cùng lái nhanh tiếp, cho xác suất đèn sáng 0 và ½.
- Lịch sử đầy đủ luôn đạt. Quan sát đầy đủ cũng đạt, vì cùng quan sát thì cùng trạng thái, và theo dòng "Nhắc lại:" thì trạng thái cùng hành động đủ để dự báo.
- Đèn báo hỏng ở phần (b), vì Mát và Nóng cùng đèn tắt.
- Không rút ra được từ trang chiếu (L02-3-01, L02-3-02): lịch sử viết là (0, ch, 1, 0). Tôi phải đoán số 0 là "đèn tắt", số 1 là phần thưởng, và thứ tự các thành phần là đèn · lái · thưởng · đèn. Câu nối nói "tắt/sáng", không nói "0/1".

**(c) Cửa sổ quan sát (L02-3-06).**
- Ý tưởng: giữ m bước gần nhất để kích thước cố định.
- Cửa sổ có kích thước cố định nhưng không bảo đảm tính Markov.
- Không rút ra được, mâu thuẫn (L02-3-06): trang định nghĩa cửa sổ là "m bước gần nhất" với m = 2. Nhưng hai dải của hình có bước đầu khác nhau ("nhanh, 2" so với "chậm, 1"). Nếu cửa sổ gồm hai bước thì hai cửa sổ khác nhau, và phản ví dụ không còn đúng. Khung "cửa sổ giống nhau" trong hình chỉ bao một bước.

**(d) Hàm động lực, xác suất chuyển, phần thưởng kỳ vọng, MDP (L02-3-07 … L02-3-09).**
- Ý tưởng: mức nhiệt có tính Markov, nên mỗi cạnh của đồ thị là một xác suất p(s′, r | s, a).
- Cộng theo r thì được xác suất chuyển. Nhân r với xác suất rồi cộng thì được phần thưởng kỳ vọng, ví dụ ô (M, nh) cho 2.
- Theo mức nhiệt, xe đua là MDP hữu hạn. Người lái chỉ thấy đèn thì quan sát một phần.
- Phần này kể lại được, chỉ còn phải đoán một chỗ: Q không có trong 𝒮 = {M, N} mà không có lời giải thích.

**(e) Chiết khấu và tính ngược lợi tức (mạch 4).**
- Ý tưởng: chờ thêm một bước thì nhân thêm γ, nên tổng 1 + ½ + ¼ + ⋯ về 2.
- Trạng thái hấp thụ biến mọi lượt thành chuỗi vô hạn có thưởng 0 sau T, nên một công thức dùng được cho cả hai loại nhiệm vụ.
- Cách làm: đi ngược từ G₄ = 0, mỗi bước "nhân ½ rồi cộng R". Quỹ đạo mẫu cho −10, −3, −0,5, 1,75.
- Kiểm lại bằng cộng trực tiếp, và bằng chặn 10/(1−½) = 20.
- Khác cách cộng cả chuỗi: mỗi bước chỉ dùng số vừa tính.
- Phần này kể lại được đủ.

**(f) Tính v_π, q_π bằng phân phối của S_k (L02-5-01 … L02-5-09).**
- Ý tưởng: cùng một cách lái cho nhiều lợi tức, nên lấy trung bình. Kỳ vọng của tổng là tổng các kỳ vọng, nên chỉ cần thưởng trung bình ở từng bước rồi nhân trọng số.
- Cách làm: từ Mát hay Nóng, bước sau đều ở Mát với xác suất ½. Thưởng trung bình mỗi bước từ k = 1 là 1,5. Do đó v(M) = 3,5 và v(N) = 2,5.
- Với q_π: ấn định hành động đầu là chậm, sau đó theo π₁, được 2,75 < 3,5. Phép so này là một bước điều khiển. Dự đoán chỉ tính giá trị.
- Khác (e): (e) tính một quỹ đạo, (f) lấy trung bình trên mọi quỹ đạo.
- Còn phải đoán (L02-5-04): số 2 và 1 trong "½·2 + ½·1" đến từ đâu. Tôi đọc lại được trên đồ thị L02-1-06, nhưng trang không nói đó là r(M, nh) và r(N, ch) của L02-3-08.
- Còn phải đoán (L02-5-01): hai diễn biến "ở Mát mãi", "ở Nóng mãi" có phải là hai kết quả duy nhất không.

**(g) Cộng hằng số, chi phí mỗi bước (L02-6-02 … L02-6-05).**
- Thưởng chỉ khi thắng thì thưa, nên người thiết kế muốn sửa. Cách sửa phải giữ thứ tự các chính sách.
- Khi lượt không kết thúc, cộng b thì mọi giá trị dịch đều b/(1−γ), nên thứ tự giữ.
- Ở xe đua, lái chậm ở Nóng trả chi phí mãi (hệ số 2), lái nhanh trả một lần (hệ số 1). Với c > 12,5, cố ý quá nhiệt lại lợi hơn.
- Phần này kể lại được.
- Chỉ còn một chỗ chưa thấy: cộng hằng số chữa "thưa" ra sao. Bài tổng hợp (c) chính là chi phí mỗi bước, nhưng trang không gọi đúng tên đó.

**(h) Định hình theo thế năng (L02-6-06 … L02-6-10).**
- Ý tưởng: thưởng mục tiêu phụ mà không trừ khi đi ra xa thì tạo vòng thưởng dương. Thưởng thêm dạng hiệu thế năng thì trừ lại.
- Trên quỹ đạo luôn chậm, tổng chiết khấu của F co về −Φ(M) = −1. Mệnh đề cho v′ = v − Φ, nên thứ tự giữ.
- Không rút ra được từ trang chiếu (L02-6-07, L02-6-08), có hai chỗ:
  - Φ đo gì. "Tới gần" cái gì, khi Φ phải bằng 0 ở trạng thái kết thúc?
  - Câu nối "Thế năng thưởng việc giữ xe mát" đứng ngay trên dòng F(M, ch, M) = −½. Giữ xe ở Mát lại bị trừ, và v′(M) giảm từ 3,5 xuống 2,5. Tôi không biết F trên các cạnh khác ra sao.

### 3. Các công thức chính

| Công thức (trang) | Mỗi thành phần đo gì, làm gì | Kể lại được? |
|---|---|---|
| (S_t, A_t, R_{t+1}, S_{t+1}) (2-02) | bốn nhãn; t+1 vì thưởng đến sau hành động; thay số (M, nh, 2, N) | được |
| xác suất quỹ đạo ½·½·½·1 = ⅛ (2-04) | mỗi thừa số là xác suất một cạnh, với dãy hành động đã cho | được |
| Đẳng thức Markov (3-02) | (1), (2) là dự báo theo h và theo h′; thay số 0 ≠ ½ | **phải đoán cách mã hóa lịch sử (0, ch, 1, 0), 0 = tắt (3-01, 3-02)** |
| p(s′, r \| s, a) (3-07) | bốn nhãn; một cạnh của đồ thị = ½ | được |
| p(s′ \| s, a), r(s, a) (3-08) | (1) gộp theo r, (2) trung bình theo xác suất; ô (M, nh) có đường tính | được |
| G_t = Σ γ^k R_{t+k+1} (4-02) | (1) trọng số giảm theo số bước chờ, (2) thưởng; 1 + ½ + ⋯ = 2 | được |
| Truy hồi, chặn (4-05) | (1) thưởng kế, (2) lợi tức sau; 1,875 = 1 + ½·1,75; R_max = 10 → 20 | được |
| Pr_π(quỹ đạo) (5-03) | (1) tác tử chọn, (2) môi trường phản hồi; nhánh tô ¼ | được |
| E[G₀] = Σ γ^k E[R_{k+1}] (5-04) | (1) trọng số, (2) thưởng trung bình bước k | được; số 2 và 1 phải đọc từ đồ thị |
| v_π (5-05), q_π (5-09) | theo chính sách · lợi tức · điểm xuất phát; hành động đầu cố định | được |
| G′ = G + b/(1−γ) (6-03) | (1) tổng trọng số; luôn chậm 2 → 0 | được |
| v′ = v + b·E[Σ_{k<T} γ^k] (6-05) | (1) là 2 khi chậm, 1 khi nhanh | được |
| F = γΦ(s′) − Φ(s) (6-07, 6-08) | (1) thế năng sau, chiết khấu; (2) thế năng trước; thay số −½ | **Φ đo gì, F trên các cạnh khác: không rút ra được (6-07, 6-08)** |
| v′ = v − Φ (6-09, 6-10) | (1) chung cho mọi chính sách; bảng hai chính sách | được |

## Đề xuất lần trước: đã làm đến đâu

| # | Đề xuất (nhận xét trước) | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | Luật đèn, điểm bắt đầu | **Đã làm, tốt** | Hình L02-1-06 có mũi tên "bắt đầu" và đèn cạnh từng nút; câu nối L02-3-01 nêu lại luật đèn. |
| 2 | Công thức của cách tính v_π | **Đã làm, tốt hơn đề xuất** | Công thức có nhãn đặt ở L02-5-04, trước định nghĩa; ô ¼+¼ và ½·2+½·1 có đường tính. Còn thiếu nguồn của số 2 và 1. |
| 3 | Dòng MDP gây hiểu sai | **Đã làm, tốt** | L02-3-09 tách "theo mức nhiệt là MDP" với "chỉ thấy đèn là quan sát một phần". |
| 4 | Định hình thiếu số, câu nối sai hướng | **Làm một phần** | Thêm L02-6-08 (thay số F, hình tổng co lại) nên đúng chu trình "ví dụ có số → phát biểu". **Câu nối "Thế năng thưởng việc giữ xe mát" vẫn giữ**, và F trên bốn cạnh còn lại chưa có. |
| 5 | Số hạng (1) của Mệnh đề 02.18 | **Đã làm, tốt** | Dòng "Ý nghĩa:" ở L02-6-05 nối với 2 và 1 của L02-6-04. |
| 6 | Trực giác trước hàm động lực | **Làm một phần** | Dòng "Trực quan." đã thành câu nối L02-3-07; hình hai cạnh của (M, nh) ở L02-3-08 chưa làm. |
| 7 | Tiền đề của phần (b) | **Đã làm** | "Nhắc lại:" ở L02-3-04 đủ để nối. |
| 8 | Trạng thái hấp thụ đến muộn | **Đã làm, tốt** | L02-4-03 đứng ngay sau định nghĩa, có hình hai dòng thời gian. |
| 9 | Thứ tự mạch 2 | **Làm theo cách khác, hợp lý** | Ranh giới đặt ngay sau mẫu chuyển, mọc ra từ câu hỏi "ai sinh thành phần nào". |
| 10 | Chỗ chuyển L02-6-02 → 6-03 | **Làm một phần** | L02-6-02 đã nêu lý do sửa và tiêu chí giữ thứ tự. Ý "luật thưởng thuộc môi trường" của mạch 2 chưa nối sang. |
| 11 | Nguồn ứng dụng | **Đã làm đủ** | Szepesvári (2010), Gymnasium 1.4.0, nhãn "Clark, Amodei, 2016"; L02-7-06 có Gymnasium. |
| 12 | Cột "Cần" ở L02-1-05 | **Đã làm** | |
| 13 | Câu hỏi trung tâm sau ứng dụng | **Đã làm** | L02-1-09 đứng sau ba tương tác cùng khuôn. |
| 14 | Mạch 6 trong câu hỏi trung tâm | **Đã làm** | Câu nối L02-5-11 và nhãn "thưởng đúng ý" trên sơ đồ neo. |
| 15 | Hình cho xác suất quỹ đạo | **Đã làm** | `policy-tree.svg`. |
| 16 | Trang mê cung lạc mạch | **Đã làm, tốt** | Bỏ trang mê cung, thay bằng trang hai nhánh L02-5-07, là trực giác của q_π. |
| 17 | Số 4, 3 ở L02-5-01 | **Làm một phần** | Đã có đường tính 4 và 3; chưa nói các diễn biến khác cho lợi tức nằm giữa 3 và 4. |
| 18 | Hình vòng thưởng dương | **Đã làm** | `subgoal-loop.svg`. |
| 19 | Cửa sổ trên xe đua | **Đã làm nhưng sinh lỗi mới** | "m bước" mâu thuẫn với khung trong hình (xem P1). |
| 20 | Đường tính chặn 20 | **Đã làm** | |
| 21 | Tổng co lại | **Đã làm, tốt hơn đề xuất** | Vẽ thành hình có các cặp số khử nhau và thanh tổng tích lũy. |
| 22 | Chỉnh nhỏ | **Đã làm** | Bỏ ký hiệu π(s) ở L02-5-09, có cờ truncated trong hình. |
| Câu hỏi 1, 2 | cột giới hạn; trần trang "So sánh" | Đã được điều phối viên chốt | |
| Câu hỏi 3 | câu hỏi trung tâm thiếu vế "đúng ý" | Còn mở | Xem mục Câu hỏi cho tác giả. |

Nhìn chung, gần như mọi đề xuất ưu tiên 1–2 đã được làm, và nhiều chỗ làm tốt hơn đề xuất (L02-5-04, L02-6-08, L02-5-07). Còn ba chỗ hỏng: một đề xuất bị bỏ dở (câu nối L02-6-08), và hai lỗi mới sinh ra khi sửa (L02-3-06, nhãn hình L02-2-05).

## Nhận xét mạch truyện cả bài

### Thứ tự các mạch

Thứ tự 2 → 3 → 4 → 5 → 6 → 7 đi đúng chuỗi phụ thuộc: ghi từng bước, rồi thông tin đủ, rồi tổng hữu hạn, rồi kỳ vọng, rồi đúng ý. Cột "Cần" ở L02-1-05 cho thấy ngay từ đầu vì sao có mạch 3 và mạch 4. Chu trình khái niệm đã đúng ở mạch 2, 4 và 5. Mạch 5 là mạch tốt nhất: mỗi định nghĩa đứng sau một ví dụ có số và một trang trực giác.

Mạch 3 (11 trang) vẫn mang hai khái niệm. Chỗ nối giữa chúng đã tốt hơn nhờ câu "Mức nhiệt có tính Markov: mỗi cạnh đồ thị là một xác suất". Mạch 6 (14 trang) mang ba việc: cộng hằng số, định hình, bài tổng hợp. Chu trình con "cộng hằng số" dừng ở phát biểu (L02-6-05), không có vận dụng hay kiểm tra riêng.

### Câu hỏi và đầu ra của từng mạch, như sinh viên đọc được

| Mạch | Câu hỏi đọc được từ trang | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | Vì sao cách của Bài 01 không dùng được cho xe đua? | hai điều kiện bị phá, đồ thị đủ luật, câu hỏi trung tâm | tốt |
| 2 | Ghi một bước, một lượt, chỗ dừng thế nào? | mẫu chuyển, ranh giới, quỹ đạo ⅛, kết thúc/cắt lượt, hai loại nhiệm vụ | hình L02-2-05 mơ hồ |
| 3 | Khi nào thông tin hiện tại đủ để dự báo, và luật viết ra sao? | 0 ≠ ½, mệnh đề, cửa sổ, bảng p và r, MDP | cách mã hóa lịch sử phải đoán; cửa sổ mâu thuẫn |
| 4 | Gộp tổng vô hạn thành một số thế nào? | G_t, hấp thụ, truy hồi, 1,75, chặn 20 | tốt |
| 5 | Lợi tức ngẫu nhiên thì lấy số nào? | v_{π₁} = (3,5; 2,5), q = 2,75, dự đoán/điều khiển | tốt; số 2 và 1 chưa nối với r(s, a) |
| 6 | Giá trị có đo đúng điều cần đạt không? | ngưỡng 12,5; tổng co về −1; v′ = v − Φ; bài tổng hợp | Φ thiếu nghĩa; câu nối L02-6-08 sai hướng |
| 7 | Trả lời câu hỏi trung tâm | sơ đồ có nhãn chỗ thiếu và điều kiện, câu trả lời hai vế, bảng, câu hỏi | nhãn "Giới hạn:" không có trong danh sách nhãn được phép |

### Liên kết giữa các mạch

- **1 → 2** ("Ghi từng bước thì biết lượt dừng khi nào"): tốt.
- **2 → 3** ("Chưa rõ tác tử cần giữ gì"): còn mỏng, nhưng câu nối L02-3-01 nêu lại luật đèn ngay, nên chấp nhận được.
- **3 → 4, 4 → 5, 5 → 6**: tốt. Câu nối L02-5-11 đã chuẩn bị ý "đo đúng".
- **Mạch 3 → mạch 5**: phần thưởng kỳ vọng r(s, a) của L02-3-08 chính là số 2 và 1 dùng ở L02-5-04, nhưng mặt trang không nói ra (xem P7).
- **Mạch 6, cộng hằng số → bài tổng hợp**: cách sửa (c) của L02-6-13 là chi phí mỗi bước, nhưng mặt trang không gọi tên đó. Mối nối chỉ nằm ở ghi chú diễn giả (xem P5).
- **Ranh giới (mạch 2) → mạch 6**: vẫn chưa nối. Đây là tinh chỉnh, không bắt buộc.

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | **Đạt.** Không có listing, không có chạy tay. |
| Mở đầu: bài toán → ví dụ chung → ứng dụng có nguồn | **Đạt.** L02-1-05 → 1-06 → 1-07 (Szepesvári 2010) → 1-08 (Gymnasium 1.4.0) → vấn đề trung tâm 1-09. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt ở mạch 2, 4, 5. Lệch hai chỗ nhẹ** (xem dưới). |
| Mỗi mạch nội dung có "Câu hỏi:" | **Đạt.** L02-1-10, 2-07, 3-04, 3-10, 4-08, 5-11, 6-11, 7-04. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | **Đạt.** L02-6-12 (đề), L02-6-13 (lời giải). |
| v_π, q_π không qua phương trình Bellman | **Đạt.** L02-5-04, 5-06, 5-08 dùng phân phối S_k và tính tuyến tính. q_{π₁}(M, ch) tính bằng bảng hai hàng, không bằng hệ thức một bước. |

Hai chỗ lệch còn lại, tính vào điểm trừ của "Mạch dẫn dắt":
- **Hàm động lực (L02-3-07, L02-3-08).** Ví dụ có số là đồ thị L02-1-06, nằm cách hơn 20 trang và không hiện lại. Trên trang, dòng thay số đứng sau định nghĩa.
- **Cộng hằng số (L02-6-03 … L02-6-05).** Chu trình dừng ở phát biểu. L02-6-11 kiểm định hình theo thế năng, không kiểm cộng hằng số. Bảng chu trình trong `storyboard-chung.md` ghi "Kiểm tra: L02-6-11" cho cả hai, nên chưa chính xác.

## Điểm trừ và đề xuất

### Ưu tiên 1: chỗ sinh viên không kể lại được hoặc hiểu sai

**P1. L02-3-06: định nghĩa cửa sổ mâu thuẫn với hình** (Hiểu trực quan, Liên kết ví dụ–toán; có lỗi làm sinh viên hiểu sai).
- Lỗi: "m bước gần nhất" với m = 2 thì hai dải đã khác nhau ở bước đầu (nhanh, chậm), nên không còn là phản ví dụ.
- Cách sửa khớp Nhận xét 02.6 của ghi chú, không đổi số đếm: đổi "m bước gần nhất" thành "m quan sát gần nhất". Trong hình, khung bao đúng "tắt –chậm, 1→ tắt" ở cả hai dải, ghi "m = 2". Giữ hai số 0 và ¼.
- Cách khác, nếu muốn giữ chữ "bước": mỗi dải có ba khối ("chậm · chậm · chậm" và "nhanh · chậm · chậm"), khung bao hai khối cuối, hai số là 0 và ⅛.

**P2. L02-6-07, L02-6-08: Φ không có nghĩa, câu nối ngược với số** (Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Mạch dẫn dắt).
- L02-6-08: đổi câu nối thành "Thế năng cao ở Mát: về Mát được cộng." (khoảng 18/30).
- Thêm vào đầu hình `shaping-telescoping.svg` một đồ thị xe đua thu nhỏ, ghi F trên năm cạnh: M→M −½, M→N −1, N→M +½, N→N 0, N→Q 0. Các nhãn đều là số nên không tính vào số đếm.
- Sinh viên khi đó thấy: rời Mát bị trừ nhiều hơn ở lại (−1 so với −½), và ở lại vẫn bị trừ ½ vì chiết khấu. Từ đó số v′(M) = 2,5 hết lạ.
- L02-6-07: đổi "Trực quan." thành "Lên thế năng thì cộng, xuống thì trừ." (khoảng 38/40). Cách viết này đúng cả khi Φ = 0 ở trạng thái kết thúc. Cách viết "tới gần/ra xa" mâu thuẫn với điều kiện đó khi trạng thái kết thúc là đích.

**P3. L02-3-01: cách mã hóa lịch sử** (Liên kết ví dụ–toán). Trong `indicator-histories.svg`, dưới lịch sử thứ nhất thêm nhãn bốn thành phần "đèn · lái · thưởng · đèn", và một chú giải "0: tắt, 1: sáng". Mọi nhãn ≤ 5 âm tiết, trang giữ 27/30. Khi đó công thức thay số thứ hai ở L02-3-02 (O₂ = 1, H₁ = (0, ch, 1, 0)) đọc được mà không phải đoán.

**P4. L02-2-05: nhãn hình không nói đúng hay sai** (Trực quan hóa, Hiểu trực quan).
- Trước cụm "coi là kết thúc · thưởng thành 0", thêm nhãn "quy ước Bài 01" (4 âm tiết) và một dấu ✗ trên đoạn nét đứt "thưởng vẫn có". Như vậy hình tự nói việc gán 0 làm mất phần thưởng còn lại.
- Dòng "Lưu ý:": đổi "trạng thái có số bước…" thành "trạng thái chứa số bước còn lại thì cắt lượt thành kết thúc" (giữ 30/30).

### Ưu tiên 2: trình tự và chỗ chuyển (Mạch dẫn dắt, Từ lý thuyết đến thuật toán)

**P5. Chu trình cộng hằng số thiếu vận dụng.** Ở L02-6-13, đổi "(c) Thay bằng −1 mỗi bước: G₀ = −k" thành "(c) Chi phí mỗi bước, bỏ +1: G₀ = −k". Câu này thêm 1 âm tiết; bỏ chữ "đã" ở dòng (b) để trang giữ 40/40. Bài tổng hợp khi đó công khai là vận dụng của L02-6-04 và L02-6-05. Ở `storyboard-chung.md`, sửa ô "Kiểm tra" của hàng cộng hằng số thành "L02-6-13 (c)".

**P6. L02-3-08: ví dụ có số của hàm động lực chưa được vẽ** (Trực quan hóa, Mạch dẫn dắt). Thay bảng bằng hình `dynamics-marginal.svg`:
- vẽ lại đồ thị xe đua, mỗi cặp (s, a) là một chấm nhỏ, từ đó tỏa các cạnh "½, +2";
- cạnh chấm ghi kết quả gộp "p(N) = ½", "r = 2";
- cặp (M, nh) tô đậm, hai cạnh cùng chụm vào nhãn "r = 2·½ + 2·½".

Trang thành trang có hình với khoảng 27/30. Hình này đóng vai ví dụ có số đứng ngay cạnh định nghĩa, thay cho việc phải nhớ lại L02-1-06.

**P7. L02-5-04: nối r(s, a) của mạch 3 vào cách tính giá trị** (Từ lý thuyết đến thuật toán). Thêm dưới bảng một dòng "$2=r(\mathrm M,\mathrm{nh})$, $1=r(\mathrm N,\mathrm{ch})$". Trang lên khoảng 32/40, có 3 ký hiệu nội dòng. Sinh viên thấy hàm động lực sinh ra hàng E[R_{k+1}].

**P8. L02-5-01: chưa nói hết các diễn biến.** Thêm một hàng bảng "″ | diễn biến khác | … | giữa 3 và 4" (khoảng 36/40). Hai diễn biến đang có là hai cực có xác suất 0. Không có hàng này, sinh viên dễ tưởng π₁ chỉ cho hai lợi tức.

**P9. L02-7-02: nhãn "Giới hạn:" không có trong danh sách nhãn được phép** (văn phong; ảnh hưởng Ý đồ ở trạm dừng). Đổi thành "**Lưu ý:** chỉ tính tay được nhờ cấu trúc chính sách." Số đếm từ 60 còn khoảng 60, câu rõ nghĩa hơn ("chỉ … được").

### Ưu tiên 3: nhất quán của `storyboard-chung.md` và tinh chỉnh

**P10. Số liệu không khớp giữa hai tệp:**
- Bảng mạch ghi "Cộng 70 trang", trong khi tổng các dòng và mục 5 là 71.
- Dòng "Số bài tập" vẫn ghi liên kết `#/6/12` (đề, `L02-6-11`) và `#/6/13`, trong khi bản 2 là `L02-6-12`/`#/6/13` và `L02-6-13`/`#/6/14`.
- Mục "6 → 7" ghi "ghép năm khái niệm", trong khi câu nối L02-7-01 đã đổi theo bốn khối.
- L02-1-04 ghi "mỗi khối của mạch 2–6 thêm một nhãn" (năm nhãn), trong khi L02-7-01 ghi bốn khối. Cần nói rõ khối 3 mang hai nhãn "tổng hữu hạn", "lấy kỳ vọng", để hai hình cùng vị trí và cùng khối.

**P11. L02-3-09: Q không có trong 𝒮.** Thêm vào công thức hiển thị (không tính số đếm) "$\mathcal S^+=\{\mathrm M,\mathrm N,\mathrm Q\}$" cạnh bộ ba. Cách khác là ghi chú giải trong hình. Đây là tinh chỉnh.

**P12. L02-7-03, hàng "Tính Markov":** ô "Công thức" ($O_t=S_t$) đang lặp lại giả thiết. Nên ghi kết quả: "$X_t=H_t$; $X_t=O_t$" ở ô công thức, và "lịch sử, quan sát đầy đủ: Markov" ở ô kết quả. Bảng còn dư khoảng 7 đơn vị.

## Câu hỏi cho tác giả

1. **Câu hỏi trung tâm (L02-1-09, L02-7-02).** Câu hỏi giữ đúng câu của ghi chú nên chỉ hỏi về "một giá trị xác định". Trong khi đó mạch 6 và vế thứ hai của L02-7-02 trả lời "đo đúng mục tiêu". Trên mặt trang, chỗ hở này đã được vá bằng câu nối L02-5-11 và nhãn sơ đồ neo. Tác giả có muốn thêm vế "và đo đúng điều người thiết kế muốn" vào câu hỏi trong ghi chú không? Không tính điểm trừ.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ cả bài và lý do từng mạch kể lại được từ L02-1-05, L02-1-04, L02-1-09, L02-5-11, nhưng mục Kể lại chưa làm được trọn (L02-3-06, L02-6-08) nên chưa được 9. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: cách đặc tả và các cách tính (tính ngược, phân phối S_k, ngưỡng chi phí) nói được vì sao; cửa sổ (L02-3-06) mâu thuẫn với hình, và trực giác định hình (L02-6-07, 6-08) ngược với số trên trang. |
| Mạch dẫn dắt | 8 | Mốc 8: ba chỗ lệch cũ đã sửa và mỗi trang đẩy câu hỏi thêm một bước; còn chu trình cộng hằng số thiếu vận dụng/kiểm tra, ví dụ có số của hàm động lực nằm xa (L02-3-07), và câu nối sai hướng ở L02-6-08. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mới mang ý chính (cây quỹ đạo, hai nhánh, tổng co lại, ngưỡng, vòng thưởng); còn hàm động lực (L02-3-08) và F trên đồ thị viết bằng chữ, và nhãn hình L02-2-05 phải đoán. |
| Liên kết ví dụ–toán | 8 | Mốc 8: gần như mọi công thức có nhãn và dòng thay số; còn Φ chưa có nghĩa (L02-6-07), cách mã hóa lịch sử (L02-3-01, 3-02) và nguồn số 2, 1 ở L02-5-04 phải đoán. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: bốn mệnh đề đều có trực giác trên xe đua và dòng chứng minh (L02-3-04, 4-05, 6-05, 6-08/6-09); riêng Mệnh đề 02.20 có dòng "Trực quan." chưa khớp số của ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: truy hồi sinh ra tính ngược, tuyến tính kỳ vọng sinh ra bảng S_k, tổng co lại sinh ra v′ = v − Φ; còn r(s, a) của mạch 3 chưa được gọi tên ở bước tính giá trị (L02-5-04). |
