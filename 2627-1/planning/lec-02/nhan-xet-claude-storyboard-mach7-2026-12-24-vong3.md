# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 18 trang (L02-7-00, L02-7-01, L02-7-06, L02-6-12, L02-6-13, L02-07-00, L02-7-02, L02-1-04, L02-07-01, L02-07-06, L02-7-03, L02-7-04, L02-2-07, L02-07-02, L02-7-05, L02-07-03, L02-1-08, L02-07-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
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
Tôi đã đọc xong storyboard mạch 7, nhận xét trước, phần chung và các đoạn liên quan của ghi chú. Dưới đây là báo cáo.

# Rà soát lần 3: storyboard mạch 7 "Tổng kết", Bài 02 (`L02-7-00` … `L02-7-06`)

Gần như mọi đề xuất của vòng trước đã được làm. Những thay đổi chính:
- Sơ đồ neo `L02-7-01` đã ghi tên khối, có dòng phụ và chỗ đặt thẻ, và không còn ngoặc lặp ý với trang sau.
- `L02-7-02` không còn nhãn ngoài danh sách. Câu giới hạn đã có chủ ngữ.
- Bảng `L02-7-03` có $R'=R+b$, $R'=R+F$, bảo đảm "thứ tự giữ" và công thức $q_\pi$.
- Câu hỏi tự kiểm tra có câu phân biệt kết thúc với cắt lượt.

Còn bốn chỗ cần sửa:
1. **Hàng 2 của bảng (`L02-7-03`) ghi sai giả thiết cho hệ thức truy hồi.** Ô ghi "$\gamma<1$" là giả thiết không được bỏ. Thực ra hệ thức truy hồi vẫn đúng với $\gamma=1$ khi lượt kết thúc: Bài 01 đã dùng nó như vậy, và Mệnh đề 02.10(a) không đòi $\gamma<1$. Ô này cũng mâu thuẫn với thẻ "$\gamma<1$ hoặc kết thúc" trên hình của trang trước.
2. **Ô "Mẫu chuyển" của sơ đồ (`L02-7-01`) không có dòng phụ và không có thẻ.** Sinh viên không kể được vì sao mẫu chuyển giải quyết được nhãn "có thể chạy mãi".
3. **$\Phi$ chưa có tên trên mặt trang (`L02-7-03`).** Hàng 5 đã rút "Định hình theo thế năng" thành "Định hình".
4. **Hàng 4 (`L02-7-03`) không ghi $\gamma<1$, trong khi hàng 5 có ghi.** Đặt hai hàng cạnh nhau, sinh viên sẽ hiểu sai rằng cộng hằng số không cần $\gamma<1$.

Với mạch 1–6, tôi chỉ có hai bảng "Ánh xạ trình tự NT-RL-14" và "Chu trình khái niệm theo mạch" trong `storyboard-chung.md`, nên phần kiểm trình tự dựa vào hai bảng này.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L02-7-00` … `L02-7-06`.)*

### 1. Ý đồ của phần này

Câu hỏi của bài: một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định. Phần tổng kết đi lại sáu ô của sơ đồ, từ "Bài toán" tới "Phần thưởng". Ô sau ra đời để lấp chỗ thiếu của ô trước: xe có thể chạy mãi, đèn không đủ, tổng có thể vô hạn, lợi tức ngẫu nhiên, thưởng có thể lệch. Dưới mỗi ô hiện một thẻ là điều kiện cần thêm.

Từ các thẻ đó ra câu trả lời hai vế:
- giá trị xác định khi biểu diễn có tính Markov, lợi tức hữu hạn và chính sách cố định;
- giá trị đo đúng mục tiêu khi thưởng đúng ý.

Phần còn mở là chưa có cách tính tay giá trị của chính sách bất kỳ. Sau đó là bảng năm kết quả kèm giả thiết, câu hỏi, bài tập và tài liệu.

Các chỗ không rút ra được từ trang chiếu:
- **Ô "Mẫu chuyển" (`L02-7-01`).** Ô này nằm sau mũi tên "có thể chạy mãi" nhưng không có dòng phụ, cũng không có thẻ. Tôi không kể được mẫu chuyển lấp chỗ "chạy mãi" bằng cách nào. Mọi ô khác đều có dòng phụ.
- **Các thẻ hiện dần là gì (`L02-7-01`).** Câu nối chỉ nói "giới hạn", không nói "điều kiện". Tôi đoán được các thẻ là điều kiện, nhưng phải sang `L02-7-02` mới chắc.
- **"hoặc kết thúc" (`L02-7-01`) và "$\gamma<1$ không được bỏ" (`L02-7-03`, hàng 2).** Lượt kết thúc với $\gamma=1$ thì có dùng được truy hồi không? Hình nói được, bảng nói không.
- **Vì sao chưa tính tay được (`L02-7-02`).** Tôi đã tính tay giá trị ở mạch 5, nên câu "chưa có cách tính tay… chính sách bất kỳ" chỉ hiểu được một nửa. Đây là tinh chỉnh vì trang đã ở trần.

### 2. Các "phương pháp"

Bài không có thuật toán. Dưới đây là sáu ô của sơ đồ và hai hàng sửa phần thưởng của bảng.

**Mẫu chuyển**
- Ý tưởng, cách làm, vì sao giải được "có thể chạy mãi": **không rút ra được từ trang chiếu** (`L02-7-01`). Từ này chỉ có ở dòng từ khóa `L02-7-00` và trong tên ô.

**Tính Markov**
- *Ý tưởng:* chọn biểu diễn đủ để dự báo bước sau ("đủ để dự báo").
- *Làm gì:* nếu quan sát đầy đủ, tức quan sát bằng trạng thái, thì quan sát đã có tính Markov.
- *Vì sao giải được:* lấp chỗ "đèn không đủ".
- *Khác ô trước:* mẫu chuyển ghi lại mọi thứ; ô này hỏi phần nào là đủ.
- Chỗ phải đoán: bảng chỉ cho điều kiện đủ. Câu 1 của `L02-7-04` ("Khi nào…") dễ được trả lời là "khi quan sát đầy đủ".

**Lợi tức chiết khấu**
- *Ý tưởng:* phần thưởng càng xa càng bị nhân nhỏ, nên tổng hữu hạn.
- *Làm gì:* lợi tức bây giờ bằng phần thưởng kế cộng $\gamma$ lần lợi tức từ bước sau. Khi thưởng bị chặn và $\gamma<1$, lợi tức bị chặn.
- *Vì sao giải được:* lấp chỗ "tổng có thể vô hạn".
- Mâu thuẫn hình–bảng: xem mục trên.

**Giá trị**
- *Ý tưởng:* lấy trung bình lợi tức ("trung bình lợi tức").
- *Làm gì:* mỗi trạng thái, và mỗi cặp trạng thái–hành động, nhận một số.
- *Vì sao giải được:* lấp chỗ "lợi tức ngẫu nhiên". Chính sách cố định thì trung bình mới là một số.
- Kể được. Dòng phụ mới đã lấp mắt xích còn thiếu ở vòng trước.

**Phần thưởng**
- *Ý tưởng:* phần thưởng là "đặc tả mục tiêu", nên có thể lệch ý người thiết kế.
- Kể được ở mức định tính.

**Cộng hằng số**
- *Làm gì:* cộng $b$ vào mọi phần thưởng thì mọi giá trị tăng $\frac{b}{1-\gamma}$, nên thứ tự giữ.
- *Vì sao cần "lượt không kết thúc":* chỉ suy ra được nếu tự nhận ra $\frac1{1-\gamma}$ là tổng trọng số khi cộng $b$ ở mọi bước mãi mãi. Trang không nói, nên phải đoán (`L02-7-03`).
- Không ghi $\gamma<1$, nên tôi hiểu là cộng hằng số không cần $\gamma<1$ (`L02-7-03`).

**Định hình**
- *Làm gì:* cộng $F$ vào phần thưởng thì giá trị trừ $\Phi$ ở mọi chính sách, nên thứ tự giữ.
- *Khác cộng hằng số:* không cần lượt vô hạn, chỉ cần $\Phi=0$ khi kết thúc. Đọc được từ hai cột giả thiết.
- $\Phi$ là gì: **không rút ra được từ trang chiếu** (`L02-7-03`). Không trang nào của mạch có chữ "thế năng".

### 3. Các công thức chính

| Công thức | Tôi kể được | Không rút ra được từ trang chiếu |
|---|---|---|
| $O_t=S_t$ | quan sát bằng trạng thái, nên quan sát có tính Markov | đây chỉ là điều kiện đủ; trang không nói (`L02-7-03`) |
| $G_t=R_{t+1}+\gamma G_{t+1}$ | lợi tức bằng thưởng kế cộng $\gamma$ lần lợi tức sau | hàng ghi $\gamma<1$ là không được bỏ, trái với thẻ "hoặc kết thúc" (`L02-7-03`) |
| $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ | thưởng bị chặn bởi $R_{\max}$, và $\gamma<1$ giữ tổng hữu hạn | — |
| $v_\pi$, $q_\pi$ | trung bình lợi tức từ $s$, hoặc từ $s$ sau khi làm $a$, theo $\pi$ | — |
| $R'=R+b\Rightarrow v'_\pi=v_\pi+\frac{b}{1-\gamma}$ | mọi chính sách dịch cùng lượng, nên thứ tự giữ | vì sao cần lượt không kết thúc; thiếu $\gamma<1$ (`L02-7-03`) |
| $R'=R+F$, $F=\gamma\Phi(s')-\Phi(s)\Rightarrow v'_\pi=v_\pi-\Phi$ | $F$ cộng vào thưởng; mọi chính sách trừ cùng $\Phi(s)$ | $\Phi$ là gì (`L02-7-03`) |

---

## Đề xuất lần trước đã làm đến đâu

| Đề xuất lần trước | Kết quả | Đánh giá |
|---|---|---|
| Ghi tên bốn khối; nói mẫu chuyển ở khối nào | Đã làm (`L02-7-01`) | Tốt |
| Dòng phụ "đủ để dự báo", "tổng chiết khấu", "trung bình lợi tức", "đặc tả mục tiêu" | Đã làm | Tốt. Khối 2 tách hai ô, nên ô mới "Mẫu chuyển" không có dòng phụ |
| "hoặc dừng" thành "hoặc kết thúc" | Đã làm | Tốt. Nên chính xác thêm thành "luôn kết thúc" (xem dưới) |
| Ghi thẻ nào dưới ô nào | Đã làm | Tốt |
| Bỏ hiện dần 2 của `L02-7-01` | Đã làm, lớp `-l2` không dùng | Tốt: mỗi trang thêm đúng một bước |
| Nhãn "Giới hạn:", câu thiếu chủ ngữ (`L02-7-02`) | Đã làm bằng câu "Chưa có cách tính tay giá trị của chính sách bất kỳ." | Tốt. Trang đúng trần 60/60 |
| Câu nối bảng rút còn 6 âm tiết | Đã làm | Đạt |
| Hàng 1 "Quan sát có tính Markov" | Đã làm | Tốt. Không còn đọc ngược chiều |
| Công thức $q_\pi$; ô Kết quả "xác định và hữu hạn" | Đã làm | Tốt. Khớp `L02-7-02` |
| Hàng 4: $R'=R+b$, "thứ tự giữ" | Đã làm | Còn thiếu $\gamma<1$ ở cột giả thiết |
| Hàng 5: $R'=R+F$, "Định hình theo thế năng: thứ tự giữ" | Làm một phần: ô Kết quả rút còn "Định hình" | $\Phi$ mất tên trên trang |
| Câu 2 (cắt lượt, $\gamma=1$), câu 3 ("so $q_\pi$ với gì") | Đã làm (`L02-7-04`) | Tốt |
| Liên kết 6 → 7 còn "năm khái niệm" (`storyboard-chung.md`) | Đã sửa thành "bốn khối" | Đạt |

Lỗi giả thiết ở hàng 2 đã có từ bản trước, nhưng vòng trước chưa nêu. Lần này tôi nêu thành điểm trừ.

---

## Kiểm trình tự NT-RL-14

| Điểm kiểm | Kết quả | Chỗ |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Không listing, không chạy tay, không `data-thuat-toan` | chung, mục 1 |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt. Bài toán → xe đua → tồn kho (Szepesvári 2010) → Gymnasium 1.4.0 → câu hỏi trung tâm | `L02-1-05` → `L02-1-06` → `L02-1-07`, `L02-1-08` → `L02-1-09` |
| Chu trình vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 3, 4, 5 và phần thế năng của mạch 6 | bảng chu trình |
| | Mạch 2: định nghĩa `L02-2-02` đứng trước ví dụ quỹ đạo `L02-2-04`, nhưng có dòng thay số $(\mathrm M,\mathrm{nh},2,\mathrm N)$ ngay trên trang và trực giác ở `L02-2-01`. Không trừ | |
| | Mạch 6, phần cộng hằng số: vận dụng (bài tổng hợp) đứng sau kiểm tra, do luật đặt bài tổng hợp ở cuối mạch. Không trừ | |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt | `L02-2-07`, `L02-3-04`, `L02-3-10`, `L02-4-08`, `L02-5-11`, `L02-6-11` |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt | `L02-6-12` (đề), `L02-6-13` (lời giải) |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. `L02-7-03` chỉ có truy hồi của $G_t$. Dòng sang Bài 03 ở `L02-7-06` không nêu tên phương trình | `L02-7-03`, `L02-7-06` |

Trình tự không còn điểm trừ. Điểm trừ còn lại của "Mạch dẫn dắt" nằm ở chỗ chuyển `L02-7-01` → `L02-7-03`: điều kiện của lợi tức trên hình ("$\gamma<1$ hoặc kết thúc") không khớp giả thiết ở hàng 2 của bảng ("$\gamma<1$" không được bỏ). Sinh viên phải tự giải mâu thuẫn này.

---

## Góp ý theo trang

### `L02-7-00`
Đúng NT-RL-18: năm cụm, đều là kiến thức của bài. Không góp ý.

### `L02-7-01`: ô nào cũng phải kể được
Tiêu chí: "Ý đồ của mạch", "Mạch dẫn dắt". Mọi sửa dưới đây là nhãn hình ≤ 5 âm tiết, nên số đếm không đổi (n = 8).

- **Thêm dòng phụ "kết thúc, cắt lượt" dưới ô "Mẫu chuyển"** (4 âm tiết). Dòng này trả lời nhãn "có thể chạy mãi": mẫu chuyển ghi được tương tác dừng ở đâu và theo cách nào. Nó cũng nối sang thẻ "hoặc kết thúc" của ô Lợi tức và sang câu 2 của `L02-7-04`. Không cần thêm thẻ điều kiện cho ô này.
- **Đặt chữ "điều kiện" ở đầu hàng thẻ, trong lớp hiện dần `-l1`**, cùng màu viền với các thẻ. Khi thẻ hiện ra, sinh viên biết ngay đó là điều kiện lấp chỗ thiếu. Trang sau khi đó chỉ còn việc gom các điều kiện thành câu trả lời.
- **Đổi thẻ "$\gamma<1$ hoặc kết thúc" thành "$\gamma<1$ hoặc luôn kết thúc"** (≤ 5 âm tiết, cần đo lại bằng `dem_mat_do.py`). Giả thiết của bài là *mọi* lượt kết thúc chắc chắn. "Kết thúc" không có "luôn" vẫn cho phép đọc là "có lượt kết thúc", mà một chính sách có lượt không bao giờ kết thúc thì $\gamma=1$ không dùng được.

Hình đề xuất, mô tả bằng lời: sáu ô xếp ngang, giữ vị trí và màu bốn khối như cũ. Dưới tên mỗi ô có một dòng phụ, chữ nhỏ hơn:
- Bài toán: "mô tả tương tác";
- Mẫu chuyển: "kết thúc, cắt lượt";
- Tính Markov: "đủ để dự báo";
- Lợi tức: "tổng chiết khấu";
- Giá trị: "trung bình lợi tức";
- Phần thưởng: "đặc tả mục tiêu".

Năm mũi tên giữ nguyên nhãn giới hạn. Lớp hiện dần thêm một hàng thẻ bo góc dưới bốn ô, mở đầu bằng chữ "điều kiện": "biểu diễn Markov", "$\gamma<1$ hoặc luôn kết thúc", "chính sách cố định", "thưởng đúng ý".

### `L02-7-02`
Đạt. Câu trả lời định tính, đủ điều kiện, khớp câu hỏi ở `L02-1-09`, tách "xác định" với "đo đúng mục tiêu". Câu giới hạn có chủ ngữ và không nêu bài sau.

Tinh chỉnh, không tính điểm: câu giới hạn chưa nói vì sao chưa tính tay được, trong khi sinh viên đã tính tay ở mạch 5. Trang đã ở 60/60. Nếu muốn nêu lý do mà không thêm âm tiết, có thể thay bằng "Cách tính tay đã học chỉ hợp vài chính sách đặc biệt." (12 âm tiết, như câu hiện có).

### `L02-7-03`: giả thiết đúng cho từng hàng, mọi ký hiệu có tên
Tiêu chí: "Bảng phương pháp và giới hạn", "Liên kết ví dụ–toán", "Cân bằng trực giác–chứng minh".

| Kết quả | Giả thiết không được bỏ | Công thức |
|---|---|---|
| Quan sát có tính Markov | quan sát đầy đủ | $O_t=S_t$ |
| Truy hồi; chặn khi $\gamma<1$ | thưởng bị chặn | $G_t=R_{t+1}+\gamma G_{t+1}$, $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ |
| $v_\pi$, $q_\pi$ xác định và hữu hạn | chính sách cố định | (giữ nguyên) |
| Cộng hằng số: thứ tự giữ | $\gamma<1$, không kết thúc | (giữ nguyên) |
| Định hình theo thế năng: thứ tự giữ | $\gamma<1$, $\Phi=0$ khi kết thúc | (giữ nguyên) |

Câu nối rút còn "Kết quả kèm giả thiết." (5 âm tiết).

Bảng đề xuất sửa được những gì:
- **Hàng 2.** $\gamma<1$ chuyển sang phần "chặn", đúng với Mệnh đề 02.10(b). Hệ thức truy hồi không còn mang giả thiết sai, và bảng khớp thẻ "$\gamma<1$ hoặc luôn kết thúc" trên hình.
- **Hàng 4.** Có $\gamma<1$ như hàng 5. Sinh viên so hai hàng sẽ thấy đúng chỗ khác: "không kết thúc" và "$\Phi=0$ khi kết thúc".
- **Hàng 5.** "theo thế năng" cho $\Phi$ một tên.

Ước tính số đếm: hàng 2 giảm 1, hàng 4 giảm 0 hoặc 1, hàng 5 tăng 3, câu nối giảm 1. Tổng khoảng 59–60/60, cần đếm lại bằng `dem_mat_do.py`.

Tinh chỉnh: hàng 3 chỉ ghi "chính sách cố định", trong khi `L02-7-02` nêu ba điều kiện. Thứ tự hàng theo thứ tự ô của sơ đồ đã gợi ý rằng điều kiện cộng dồn. Nếu đo lại còn chỗ, ghi điều này trong câu nối.

### `L02-7-04`: câu 1 nên kiểm định nghĩa, không chỉ nhắc lại
Tiêu chí: "Câu hỏi tự kiểm tra".
- **Câu 1 hỏi "Khi nào quan sát… có tính Markov?" mà trang chỉ có điều kiện đủ** (hàng 1 của bảng). Câu trả lời dễ dừng ở "khi quan sát đầy đủ".
- **Đề xuất thay bằng:** "Khung hình không cho hướng bóng: có tính Markov không?" (10 âm tiết, bằng câu cũ; trang giữ 58/60).
  - Đáp án: không. Hai lịch sử có cùng khung hình cuối, bóng bay lên hoặc bay xuống, cho hai dự báo khác nhau.
  - Câu này kiểm đúng định nghĩa "đủ để dự báo" trong một tình huống mới, theo Tình huống 02.1 của ghi chú.
  - Cập nhật dòng "ba khái niệm, một vận dụng" của mạch 7 trong bảng câu hỏi ở `storyboard-chung.md`.
- **Câu 2, 3, 4 giữ nguyên.** Câu 2 kiểm $\gamma<1$ và phân biệt kết thúc với cắt lượt, câu 3 kiểm phân biệt $q_\pi$ với $v_\pi$, câu 4 kiểm "thưởng đúng ý".
- **Tinh chỉnh:** chưa câu nào kiểm giả thiết "không kết thúc" của hàng 4. Trần 4 mục danh sách không cho thêm câu, nên để ở bài tập 02.17, 02.20.

### `L02-7-05`, `L02-7-06`
Đạt. Bảng bài tập khớp đủ mười lăm bài theo mạch. Dòng sang Bài 03 không nêu tên phương trình.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Theo quyết định điều phối viên, bảng giữ ba cột và giới hạn đặt ở `L02-7-02`, nên phần cột "quy tắc cập nhật, dữ liệu dùng, giới hạn" của tiêu chí "Bảng phương pháp và giới hạn" không tính.

Có hai câu cần tác giả chốt:
1. **Nhãn mũi tên "đèn không đủ"** dùng từ của ví dụ chung trong trang Tổng kết định tính. TB32 chỉ cấm số, nên nhãn này không sai luật. Tác giả có muốn đổi thành "quan sát không đủ" ở cả `L02-1-04` lẫn `L02-7-01` để hai sơ đồ vẫn cùng chữ không?
2. **`L02-7-03` ghi "Mục tiêu: khung".** Trang khung theo quy ước không có câu nối. Nếu được bỏ câu nối, trang có thêm khoảng 5 âm tiết để ghi "theo thứ tự ô của sơ đồ" cho hàng 3.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: chuỗi giới hạn và dòng phụ đủ để kể lại mục đích và lý do của phần lớn các ô, nhưng ô "Mẫu chuyển" ở `L02-7-01` không có dòng phụ và các thẻ hiện dần chưa được gọi là điều kiện. |
| Trả lời câu hỏi trung tâm | 9 | 9: `L02-7-02` trả lời định tính, đủ điều kiện, tách "xác định" với "đo đúng mục tiêu" và khớp `L02-1-09`; lý do của câu giới hạn chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 8,5 | 8: trình tự NT-RL-14 đạt và mỗi trang thêm một bước, còn chỗ chuyển `L02-7-01` → `L02-7-03` lệch điều kiện ("$\gamma<1$ hoặc kết thúc" so với "$\gamma<1$" không được bỏ). |
| Bảng phương pháp và giới hạn | 8 | 8: đủ năm kết quả, có bảo đảm "thứ tự giữ" và giới hạn ở `L02-7-02`, nhưng hàng 2 gán sai giả thiết $\gamma<1$ cho hệ thức truy hồi và hàng 4 thiếu $\gamma<1$. |
| Liên kết ví dụ–toán | 8,5 | 8: $b$, $F$, $v'_\pi$, $q_\pi$ đã có vai trò trên trang; còn $\Phi$ ở `L02-7-03` chưa có tên. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: hình cho trực giác của từng điều kiện, công thức chặn và hai công thức dịch giá trị là dòng lý do; giả thiết "không kết thúc" của hàng 4 chưa có lý do thấy được trên trang. |
| Câu hỏi tự kiểm tra | 8,5 | 8: có câu phân biệt và hai câu vận dụng sang tình huống mới, nhưng câu 1 ở `L02-7-04` chỉ hỏi nhắc lại và dễ được trả lời bằng điều kiện đủ. |
