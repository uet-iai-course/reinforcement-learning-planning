# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 16 trang (L02-7-00, L02-7-01, L02-7-06, L02-6-12, L02-6-13, L02-07-00, L02-07-01, L02-7-02, L02-07-06, L02-7-03, L02-7-04, L02-07-02, L02-7-05, L02-07-03, L02-1-08, L02-07-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,93).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-7-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
# Rà soát lần 2: storyboard mạch 7 "Tổng kết", Bài 02 (`L02-7-00` … `L02-7-06`)

Phần lớn góp ý lần trước đã được sửa. Sơ đồ neo cuối giờ cho thấy khối trước thiếu gì thì mới cần khối sau. Câu trả lời đã tách "giá trị xác định" khỏi "giá trị đúng ý". Hàng 4 của bảng có vế trái, hàng 5 có $F$, và câu hỏi tự kiểm tra có câu vận dụng nêu rõ mục tiêu. Trình tự NT-RL-14 đã đạt ở mạch mở đầu và ở phần thế năng.

Còn bốn chỗ cần sửa:
- `L02-7-02` dùng nhãn "Giới hạn:", không có trong danh sách nhãn được phép. Câu giới hạn thiếu chủ ngữ, và trang lặp lại hiện dần 2 của `L02-7-01`.
- Hàng 1 của bảng `L02-7-03` có thể đọc sai chiều. Hàng 4 và 5 chưa nói điều quan trọng nhất: thứ tự giữa các chính sách giữ nguyên.
- $b$, $F$, $v'_\pi$, $q_\pi$ chưa có nghĩa trên mặt trang.
- Thẻ "$\gamma<1$ hoặc dừng" dùng khẩu ngữ "dừng" thay cho thuật ngữ "kết thúc". Sinh viên dễ lẫn với cắt lượt.

Với mạch 1–6, tôi chỉ có hai bảng "Ánh xạ trình tự NT-RL-14" và "Chu trình khái niệm theo mạch" trong `storyboard-chung.md`. Phần kiểm trình tự dựa vào hai bảng này.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L02-7-00` … `L02-7-06`.)*

### 1. Ý đồ của phần này

Bài hỏi: một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định.

Phần tổng kết đi lại chuỗi bốn khối. Mỗi khối ra đời vì khối trước còn thiếu một thứ:
- quan sát không đủ;
- tổng phần thưởng có thể vô hạn;
- lợi tức còn ngẫu nhiên;
- phần thưởng có thể lệch ý.

Mỗi khối kèm một điều kiện lấp chỗ thiếu đó. Từ bốn điều kiện ra câu trả lời hai vế. Biểu diễn Markov, lợi tức hữu hạn và chính sách cố định cho giá trị xác định. Phần thưởng đúng ý cho giá trị đo đúng mục tiêu. Sau đó là bảng năm kết quả kèm giả thiết, câu hỏi, bài tập và tài liệu.

Các chỗ không rút ra được từ trang chiếu:
- **Tên khối 1, 2 và 4** (`L02-7-01`). Hình dự kiến chỉ ghi "giữ vị trí và màu bốn khối của `chapter-structure-slide.svg`" và chỉ nêu tên hai ô của khối 3. Tôi phải đoán khối 2 là "tính Markov" từ nhãn mũi tên "quan sát không đủ". Tôi cũng không biết mẫu chuyển, từ khóa đầu tiên ở `L02-7-00`, nằm ở khối nào.
- **Vì sao "chính sách cố định" lấp được chỗ "lợi tức ngẫu nhiên"** (`L02-7-01`). Hình không ghi rằng giá trị là *trung bình* lợi tức. Thiếu chữ đó, tôi không nối được chính sách cố định với việc lấy trung bình.
- **"hoặc dừng"** (`L02-7-01`). Tôi không biết cắt lượt sau một số bước cố định có tính là "dừng" không.
- **Dòng giới hạn** (`L02-7-02`). Câu "tính tay nhờ cấu trúc riêng của chính sách" không nói *cái gì* được tính tay. Câu cũng không nói vì sao đây là giới hạn, tức là chính sách nào thì chưa tính được.

### 2. Các "phương pháp"

Bài không có thuật toán. Dưới đây là năm hàng của bảng `L02-7-03`.

**Tính Markov**
- *Ý tưởng:* khi tác tử thấy đúng trạng thái thì quan sát đủ để dự báo bước sau.
- *Làm gì:* xét quan sát có trùng trạng thái không. Nếu trùng, dùng quan sát làm trạng thái.
- *Vì sao giải được vấn đề:* lấp chỗ "quan sát không đủ" trên mũi tên 1 → 2.
- *Khác phương pháp trước:* là khối đầu của chuỗi, không có khối trước để so.
- Không rút ra được từ trang chiếu (`L02-7-03`):
  - "tính Markov" nghĩa là gì: trang chỉ có tên;
  - hàng này đọc được thành "muốn có tính Markov thì phải quan sát đầy đủ", tức coi điều kiện đủ là điều kiện cần. Tôi không biết lịch sử luôn có tính Markov.

**Lợi tức chiết khấu**
- *Ý tưởng:* phần thưởng càng xa càng bị nhân nhỏ, nên tổng hữu hạn.
- *Làm gì:* lợi tức bây giờ bằng phần thưởng kế cộng hệ số nhân với lợi tức từ bước sau. Nếu phần thưởng bị chặn và hệ số nhỏ hơn 1 thì lợi tức bị chặn.
- *Vì sao giải được vấn đề:* lấp chỗ "tổng có thể vô hạn".
- *Khác phương pháp trước:* gộp cả dãy phần thưởng thành một số.
- Không rút ra được: hình ghi "$\gamma<1$ hoặc dừng" (`L02-7-01`), còn bảng chỉ ghi "$\gamma<1$, thưởng bị chặn" (`L02-7-03`). Hai trang nêu hai điều kiện khác nhau cho cùng một việc.

**Giá trị**
- *Ý tưởng:* lấy trung bình lợi tức khi bắt đầu ở $s$ và theo $\pi$.
- *Làm gì:* mỗi trạng thái nhận một số thay vì mỗi quỹ đạo một số.
- *Vì sao giải được vấn đề:* lấp chỗ "lợi tức ngẫu nhiên".
- Không rút ra được (`L02-7-03`): $q_\pi$ chỉ có tên. Vì vậy tôi không trả lời được câu 3 ở `L02-7-04` từ mạch này.

**Cộng hằng số $b$**
- *Tôi đọc được:* có một giá trị mới bằng giá trị cũ cộng $\frac{b}{1-\gamma}$, khi lượt không kết thúc.
- Không rút ra được (`L02-7-03`):
  - $b$ được cộng vào đâu, $v'_\pi$ là gì;
  - kết quả này để làm gì, tức thứ tự giữa các chính sách giữ nguyên;
  - vì sao lượt phải không kết thúc.

**Định hình theo thế năng**
- *Tôi đọc được:* $F$ là hiệu thế năng, và giá trị mới bằng giá trị cũ trừ $\Phi$.
- Không rút ra được (`L02-7-03`):
  - $F$ được cộng vào phần thưởng;
  - vì sao "trừ $\Phi$" là tin tốt: mọi chính sách bị trừ cùng $\Phi(s)$, nên thứ tự giữ;
  - nó khác cộng hằng số ở đâu: không cần lượt vô hạn, chỉ cần $\Phi=0$ khi kết thúc.

### 3. Các công thức chính

| Công thức | Tôi kể được | Không rút ra được từ trang chiếu |
|---|---|---|
| $O_t=S_t$ | quan sát bằng trạng thái | điều này cho tính Markov theo chiều nào: đủ hay cần (`L02-7-03`) |
| $G_t=R_{t+1}+\gamma G_{t+1}$ | lợi tức là thưởng kế cộng $\gamma$ nhân lợi tức sau; $\gamma$ làm nhẹ phần tương lai | — |
| $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ | $R_{\max}$ là chặn của thưởng ("thưởng bị chặn") | $\frac1{1-\gamma}$ là tổng trọng số; chấp nhận được ở mức tổng kết |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ | trung bình lợi tức từ $s$ theo $\pi$ | $q_\pi$ (`L02-7-03`) |
| $v'_\pi=v_\pi+\frac{b}{1-\gamma}$ | giá trị dịch đi một lượng | $b$ cộng vào gì, $v'_\pi$ là gì, hệ quả về thứ tự (`L02-7-03`) |
| $F=\gamma\Phi(s')-\Phi(s)$, $v'_\pi=v_\pi-\Phi$ | hiệu thế năng; giá trị trừ $\Phi$ | $F$ cộng vào thưởng; vì sao thứ tự giữ (`L02-7-03`) |

---

## Đề xuất lần trước đã làm đến đâu

| Đề xuất lần trước | Kết quả | Đánh giá |
|---|---|---|
| Sơ đồ ghi chỗ thiếu trên mũi tên, thẻ điều kiện dưới khối | Đã làm (`L02-7-01`) | Tốt. Nhãn mũi tên khớp liên kết giữa các mạch. Còn thiếu tên khối 1, 2, 4 trong đặc tả hình; khẩu ngữ "dừng"; thiếu dòng phụ "trung bình" ở ô Giá trị |
| Sửa câu nối "Năm khái niệm" | Đã làm | Tốt: "Mỗi khối lấp chỗ thiếu của khối trước." khớp bốn khối. `storyboard-chung.md` mục 2, liên kết 6 → 7, vẫn còn "ghép năm khái niệm" (không tính điểm) |
| Tách "xác định" với "đúng ý" | Đã làm (`L02-7-02`, hiện dần 2 của `L02-7-01`) | Đúng ý, nhưng nói hai lần ở hai trang liền nhau |
| Thêm "thưởng bị chặn" | Làm ở hàng 2 của bảng | Thẻ trên hình chưa có, nên hai trang không khớp |
| Gộp `L02-7-01` với `L02-7-02` | Không làm | Theo quyết định điều phối viên; không tính |
| Bảng 5 cột tách hai trang | Không làm; giới hạn chuyển sang `L02-7-02` | Theo quyết định giữ ba cột; không tính. Dòng giới hạn còn lỗi nhãn và thiếu chủ ngữ |
| Hàng 1 ghi kết quả thay cho định nghĩa | Làm một phần | Cột Công thức giờ chỉ lặp giả thiết ($O_t=S_t$). Ô Kết quả "Tính Markov" chỉ là tên tính chất, dễ đọc thành điều kiện cần |
| Hàng 4 có vế trái | Đã làm | Chưa nói $b$ cộng vào đâu và hệ quả "thứ tự giữ" |
| Hàng 5 có $F$ | Đã làm | Chưa có $R'=R+F$ và "thứ tự giữ" |
| Công thức của $q_\pi$ | Không làm | Câu 3 ở `L02-7-04` vẫn hỏi về $q_\pi$ |
| Câu hỏi tự kiểm tra: bỏ câu nối, câu 3 phân biệt, câu 4 nêu mục tiêu | Đã làm | Tốt. Khung "xem $v_\pi$ hay $q_\pi$" ở câu 3 còn lệch (xem dưới) |
| "02.21 (đã chữa)" | Đã làm (`L02-7-05`) | Tốt |
| Trình tự: chuyển `L02-1-07` | Đã làm: câu hỏi trung tâm nay ở `L02-1-09`, sau hai ứng dụng | Đạt |
| Trình tự: phần thế năng của mạch 6 | Đã làm: `L02-6-07` có dòng "Trực quan.", ví dụ `L02-6-08` đứng trước phát biểu `L02-6-09` | Đạt |
| Trình tự: mạch 5 | Bảng chu trình vẫn ghi trực giác `L02-5-03` sau `L02-5-02` | Chu trình của $v_\pi$ đi đúng thứ tự: `L02-5-03` → `L02-5-04` → `L02-5-05`. `L02-5-02` chỉ đặt công cụ (chính sách kèm bảng $\pi_1$). Không trừ |

---

## Kiểm trình tự NT-RL-14

| Điểm kiểm | Kết quả | Chỗ |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Không listing, không chạy tay | chung, mục 1 |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt. Bài toán → xe đua → tồn kho (Szepesvári 2010) → Gymnasium 1.4.0 → câu hỏi trung tâm | `L02-1-05` → `L02-1-06` → `L02-1-07`, `L02-1-08` → `L02-1-09` |
| Chu trình khái niệm vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 3, 4, 5 và hai phần của mạch 6. Mạch 2: định nghĩa `L02-2-02` đứng trước ví dụ `L02-2-04` nhưng đã có dòng thay số. Mạch 6: câu hỏi `L02-6-11` đứng trước bài tổng hợp, do luật đặt bài tổng hợp ở cuối mạch. Không trừ | bảng chu trình |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt | `L02-2-07`, `L02-3-04`, `L02-3-10`, `L02-4-08`, `L02-5-11`, `L02-6-11` |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt | `L02-6-12` (đề), `L02-6-13` (lời giải) |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. Chỉ có hệ thức truy hồi của $G_t$. Dòng sang Bài 03 không nêu tên phương trình | `L02-7-03`, `L02-7-06` |

Trình tự không còn điểm trừ. Điểm trừ còn lại của "Mạch dẫn dắt" nằm trong mạch 7: `L02-7-02` lặp lại hiện dần 2 của `L02-7-01`.

---

## Góp ý theo trang

### `L02-7-00`
Đúng NT-RL-18. Không góp ý.

### `L02-7-01`: hình phải đọc được một mình
Các vấn đề thuộc tiêu chí "Ý đồ của mạch" và "Mạch dẫn dắt".

**Sửa đặc tả hình** (`chapter-structure-answer.svg`). Mọi nhãn ≤ 5 âm tiết, nên số đếm vẫn là 8.
- **Ghi rõ tên bốn khối trong storyboard,** đúng như ở `L02-1-04`, và nói mẫu chuyển nằm ở khối nào.
- **Thêm dòng phụ dưới tên khối:**
  - khối 2: "đủ để dự báo";
  - ô Lợi tức: "tổng chiết khấu";
  - ô Giá trị: "trung bình lợi tức";
  - khối 4: "đặc tả mục tiêu".

  Dòng "trung bình lợi tức" là mắt xích sinh viên đang thiếu: muốn lấy trung bình thì phân phối của quỹ đạo phải cố định, nên cần chính sách cố định.
- **Đổi thẻ "$\gamma<1$ hoặc dừng" thành "$\gamma<1$ hoặc kết thúc".** "Kết thúc" là thuật ngữ đã định nghĩa. "Dừng" gộp luôn cả cắt lượt, mà cắt lượt không làm lợi tức hữu hạn.
- **Ghi rõ thẻ nào nằm dưới khối nào:**
  - "biểu diễn Markov" dưới khối 2;
  - "$\gamma<1$ hoặc kết thúc" dưới Lợi tức;
  - "chính sách cố định" dưới Giá trị;
  - "thưởng đúng ý" dưới khối 4.
- **Bỏ hiện dần 2** (hai ngoặc "giá trị xác định", "đo đúng mục tiêu"). Ý gom bốn điều kiện thành hai câu trả lời khi đó xuất hiện lần đầu ở `L02-7-02`. Mỗi trang thêm đúng một bước: `L02-7-01` nối chỗ thiếu với điều kiện, `L02-7-02` gom điều kiện thành câu trả lời.

### `L02-7-02`: đổi dòng giới hạn
Các vấn đề thuộc tiêu chí "Trả lời câu hỏi trung tâm":
- **"Giới hạn:" không có trong danh sách nhãn được phép.**
- **Câu "tính tay nhờ cấu trúc riêng của chính sách" thiếu chủ ngữ.** Câu nói điều đã làm được, không nói điều chưa làm được.

**Đề xuất mặt trang** (khoảng 58/60, cần đếm lại bằng `dem_mat_do.py`):
- Hộp "**Câu hỏi:** …" giữ nguyên (22).
- "Giá trị xác định khi biểu diễn Markov, lợi tức hữu hạn, chính sách cố định." (fragment, 15)
- "Giá trị đo đúng mục tiêu khi phần thưởng đúng ý." (fragment, 11)
- "Chính sách tổng quát: giá trị chưa tính tay được." (fragment, 10). Đây đúng là dạng câu giới hạn điều phối viên đã cho phép, không nêu tên bài sau.

### `L02-7-03`: mỗi ký hiệu có nghĩa, hai hàng cuối nói hệ quả
Các vấn đề thuộc tiêu chí "Bảng phương pháp và giới hạn", "Liên kết ví dụ–toán" và "Cân bằng trực giác–chứng minh". Bảng vẫn giữ ba cột.

Câu nối rút còn "Mỗi kết quả kèm giả thiết." (6 âm tiết; đầu cột đã ghi "không được bỏ").

| Kết quả | Giả thiết không được bỏ | Công thức |
|---|---|---|
| Quan sát có tính Markov | quan sát đầy đủ | $O_t=S_t$ |
| Truy hồi, chặn lợi tức | $\gamma<1$, thưởng bị chặn | $G_t=R_{t+1}+\gamma G_{t+1}$, $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ |
| Giá trị $v_\pi$, $q_\pi$ | chính sách cố định | $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ |
| Cộng hằng số: thứ tự giữ | lượt không kết thúc | $R'=R+b\ \Rightarrow\ v'_\pi=v_\pi+\frac{b}{1-\gamma}$ |
| Định hình theo thế năng: thứ tự giữ | $\gamma<1$, $\Phi=0$ khi kết thúc | $R'=R+F$, $F=\gamma\Phi(s')-\Phi(s)\ \Rightarrow\ v'_\pi=v_\pi-\Phi$ |

Ước tính khoảng 59/60: chữ trong bảng tăng khoảng 9, câu nối giảm 3. Cần đếm lại bằng `dem_mat_do.py`.

Bảng mới sửa được những gì:
- **Hàng 1** ghi kết quả ("quan sát *có* tính Markov") với giả thiết của nó, nên không còn đọc thành điều kiện cần.
- **$R'=R+b$ và $R'=R+F$** cho $b$, $F$ và $v'_\pi$ một vai trò: lượng cộng vào phần thưởng, và giá trị theo phần thưởng mới.
- **"thứ tự giữ"** là bảo đảm của hai hàng cuối. Công thức bên cạnh chính là dòng lý do: mọi chính sách được dịch cùng một lượng.
- **Công thức $q_\pi$** giúp trả lời câu 3 của `L02-7-04` mà không cần lật lại mạch 5.

### `L02-7-04`: câu hỏi kiểm cả phân biệt kết thúc với cắt lượt
Các vấn đề thuộc tiêu chí "Câu hỏi tự kiểm tra":
- **Câu 3 đặt sai khung.** Câu hỏi "xem $v_\pi$ hay $q_\pi$" bắt chọn một trong hai. Câu trả lời đúng là so $q_\pi(s,a)$ với $v_\pi(s)$, tức cần cả hai.
- **Câu 1 và câu 2 chỉ hỏi nhắc lại.**
- **Mạch 7 không kiểm phân biệt kết thúc với cắt lượt** (mục tiêu 1), dù đây là chỗ sinh viên dễ nhầm nhất với điều kiện "$\gamma<1$ hoặc kết thúc".

**Đề xuất** (khoảng 59/60):
- **Câu 2:** "Cắt lượt sau 50 bước, thưởng dương mỗi bước: $\gamma=1$ được không?"
  - Đáp án: không. Cắt lượt không phải kết thúc, nên nhiệm vụ vẫn tiếp diễn và lợi tức thật vô hạn.
  - Câu này kiểm giả thiết $\gamma<1$ và phân biệt kết thúc với cắt lượt.
  - Không dùng số 100 vì số này đã có ở `L02-2-07` (TB32).
- **Câu 3:** "Đổi hành động đầu có lợi không: so $q_\pi$ với gì?"
  - Đáp án: so với $v_\pi(s)$.
- **Câu 1 và câu 4** giữ nguyên.

### `L02-7-05`, `L02-7-06`
Đạt. Dòng "Bài 03: hệ thức giữa giá trị các trạng thái kề nhau." khép được câu giới hạn mới của `L02-7-02`.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai câu cần tác giả chốt:
1. Câu "Chính sách tổng quát: giá trị chưa tính tay được." có dấu hai chấm sau một cụm danh từ. Mẫu này có bị coi là nhãn ngoài danh sách không? Câu thay thế không dùng dấu hai chấm (12 âm tiết, trang thành 60/60): "Chưa có cách tính tay giá trị của chính sách bất kỳ."
2. Theo `CLAUDE.md`, bảng ghi một dòng cho mỗi kết quả chính. Hàng "Giá trị $v_\pi$, $q_\pi$" là định nghĩa, không phải mệnh đề. Tác giả có muốn đổi ô Kết quả thành "$v_\pi$, $q_\pi$ xác định" để khớp câu trả lời ở `L02-7-02` không? Đổi như vậy thêm 2 âm tiết, trang tới đúng trần 60.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: nhãn chỗ thiếu và thẻ điều kiện cho thấy vì sao cần từng khối, nhưng tên khối 1, 2, 4, mắt xích "trung bình" và nghĩa của "dừng" ở `L02-7-01` vẫn phải đoán. |
| Trả lời câu hỏi trung tâm | 8,5 | 8: câu trả lời định tính, đủ điều kiện, tách "xác định" với "đúng ý" và khớp `L02-1-09`; còn nhãn "Giới hạn:" ngoài danh sách và câu giới hạn thiếu chủ ngữ ở `L02-7-02`. |
| Mạch dẫn dắt | 8,5 | 8: trình tự NT-RL-14 đã đạt và các trang chuyển có lý do; còn `L02-7-02` lặp lại hiện dần 2 của `L02-7-01`. |
| Bảng phương pháp và giới hạn | 8 | 8: đủ năm kết quả kèm giả thiết, giới hạn đặt ở `L02-7-02`; hàng 4–5 chưa nêu bảo đảm "thứ tự giữ" và hàng 1 dễ đọc sai chiều. |
| Liên kết ví dụ–toán | 8 | 8: phần lớn ký hiệu có nghĩa qua tên hàng, nhưng $b$, $F$, $v'_\pi$, $q_\pi$ trên `L02-7-03` chưa có vai trò trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: hình cho trực giác của từng điều kiện, công thức chặn cho lý do của $\gamma<1$; hai hàng sửa phần thưởng thiếu dòng lý do vì sao thứ tự giữ. |
| Câu hỏi tự kiểm tra | 8,5 | 8: có câu khái niệm và câu vận dụng có mục tiêu; câu 3 đặt sai khung và chưa câu nào kiểm phân biệt kết thúc với cắt lượt. |
