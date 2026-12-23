# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 19 trang (L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11, L02-5-00, L02-04-00, L02-05-05, L02-04-01, L02-04-03, L02-04-07, L02-05-13, L02-05-17).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (bản 3)

Tôi đã đọc `storyboard-mach.md` (`L02-5-00` … `L02-5-11`), `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (mục 1.1 và mục 5). Mục Kể lại chỉ dùng "Mặt trang" và hình dự kiến.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Ở mạch trước, mỗi quỹ đạo có một lợi tức hữu hạn. `L02-5-01` cho thấy cùng cách lái "nhanh ở Mát, chậm ở Nóng" có thể cho lợi tức 4 (xe ở Mát mãi), 3 (sang Nóng rồi ở lại đó) hoặc một số nằm giữa. Cách lái "luôn chậm" thì luôn cho 2. Muốn so các cách lái, mỗi cách lái và mỗi trạng thái xuất phát cần một con số: lợi tức trung bình, mỗi quỹ đạo tính theo xác suất của nó. Mạch đi theo thứ tự sau:
- viết cách lái thành chính sách trên trạng thái;
- tính xác suất của từng nhánh quỹ đạo;
- tính lợi tức trung bình theo từng bước, đặt tên là $v_\pi$;
- ấn định hành động đầu để có $q_\pi$;
- tách hai việc: dự đoán và điều khiển.

Phép so mở ở đầu mạch được đóng ở `L02-5-05` bằng dòng "3,5, hơn luôn chậm: 2".

Chỗ còn phải tự suy:
- **`L02-5-01`, câu nối "Một cách lái, lợi tức 4 hoặc 3."** Câu này làm sinh viên đọc thành "có hai kết quả". Dòng cuối của bảng ("khác: giữa 3 và 4") sửa lại ý đó, nhưng sửa sau. Ở ví dụ này, trung bình hai đầu mút trùng với giá trị đúng ở mọi chỗ: $(4+3)/2=3{,}5$, $(3+2)/2=2{,}5$, $(3+2{,}5)/2=2{,}75$. Vì vậy cách hiểu sai "trung bình của 4 và 3" không bao giờ bị lật lại trên trang.
- **Không rút ra được từ trang chiếu (`L02-5-01`): vì sao cần *một* con số.** Câu "cần một con số" chỉ có trong "Câu chuyện" của storyboard, không có trên mặt trang. Thêm nữa, trong bảng $\pi_1$ hơn "luôn chậm" ở mọi diễn biến (3 và 4 đều lớn hơn 2), nên sinh viên so được hai cách lái mà không cần trung bình.

### 2. Các cách tính (bài không có thuật toán)

**(a) Chính sách trên trạng thái (`L02-5-02`).**
- *Ý tưởng:* cách lái chỉ nhìn trạng thái hiện tại, nên mỗi trạng thái có một phân phối trên các hành động hợp lệ.
- *Các bước:* mỗi hàng của bảng là một trạng thái; các ô trong một hàng không âm và cộng lại bằng 1.
- *Ví dụ trên trang:* $\pi_1$ cho xác suất 0 và 1. Hàng "ngẫu nhiên, Mát" 0,7/0,3 cho thấy một chính sách thật sự là xác suất.
- Kể lại được đầy đủ.

**(b) Xác suất của một đoạn quỹ đạo (`L02-5-03`).**
- *Ý tưởng:* nhân xen kẽ hai loại thừa số: tác tử chọn hành động và môi trường phản hồi.
- *Các bước trên cây:* $\pi_1$ chọn nhanh ở Mát (xác suất 1). Môi trường đưa xe sang Nóng với xác suất ½, thưởng 2. Ở Nóng, $\pi_1$ chọn chậm (1). Môi trường đưa xe về Mát với xác suất ½, thưởng 1. Tích là ¼.
- Ngoặc gom hai lá MM và NM cho "$S_2$ = M: ¼ + ¼". Các cạnh "½ về M" từ cả hai nút được tô cùng màu, nên thấy ngay trên hình rằng từ Mát hay Nóng đều về Mát với xác suất ½.
- *Vì sao cần:* câu nối nói rõ "lợi tức trung bình cần xác suất của từng quỹ đạo".

**(c) Lợi tức trung bình theo từng bước (`L02-5-04`, `L02-5-06`).**
- *Ý tưởng:* không liệt kê vô số quỹ đạo. Lấy thưởng trung bình ở mỗi bước, nhân trọng số $\gamma^k$, rồi cộng lại.
- *Các bước:*
  1. Ở bước 0, xe ở Mát nên thưởng là 2.
  2. Từ bước 1, xe ở Mát hay Nóng với xác suất bằng nhau, nên thưởng trung bình là $\tfrac12\cdot2+\tfrac12\cdot1=1{,}5$.
  3. Nhân với ½, ¼, … rồi cộng, được 3,5. Từ Nóng chỉ thưởng đầu khác, được 2,5.
- *Vì sao đúng:* "kỳ vọng của tổng là tổng các kỳ vọng"; vế $\mathbb E[\sum_k\gamma^kR_{k+1}]$ giờ đã có trên trang.
- *Khác (b):* không cần xác suất của cả quỹ đạo, chỉ cần biết xe ở đâu tại mỗi bước.
- **Không rút ra được từ trang chiếu (`L02-5-06`).** Dòng "Lưu ý:" nói "chính sách khác chưa chắc". Sinh viên không nêu được chính sách nào làm cách tính hỏng, và hỏng vì sao. Thêm nữa, "luôn chậm" ở `L02-5-05` cũng tính được.
- **Phải đoán (`L02-5-04`).** Đổi kỳ vọng với một tổng *vô hạn* cần điều kiện (thưởng bị chặn, $\gamma<1$), nhưng điều kiện này không có trên trang.

**(d) Ấn định hành động đầu (`L02-5-07` … `L02-5-09`).**
- *Ý tưởng:* ép hành động đầu là chậm, sau đó lái theo $\pi_1$.
- *Các bước:* chậm cho thưởng 1 và giữ xe ở Mát. Bước sau $\pi_1$ chọn nhanh, thưởng 2. Từ đó thưởng trung bình là 1,5. Cộng có trọng số được 2,75, nhỏ hơn 3,5. Hai dãy thưởng chỉ khác ở $k=0,1$.
- *Khác (c):* hành động đầu không do chính sách chọn. Hình hai nhánh ghi "3,5" ở nhánh $\pi_1$ chọn và "?" ở nhánh lệch một bước.
- **Không rút ra được từ trang chiếu (`L02-5-07`): vì sao phải so chậm với nhanh.** Câu nối nói *cách* so (ấn định hành động đầu), chưa nói *để làm gì* (thử đổi $\pi_1$ ở Mát có lợi không). Mục đích chỉ hiện ra ở `L02-5-10`.
- **Phải đoán (`L02-5-09`).** Dòng "$q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$, bằng $v_{\pi_1}(\mathrm M)$" không nói vì sao bằng: vì $\pi_1$ cũng chọn nhanh ở Mát. Đây lại chính là phân biệt mà phương án (A) của `L02-5-11` dùng để bắt lỗi.

**(e) Dự đoán và điều khiển (`L02-5-10`).**
- Dự đoán là tính $v$, $q$ của một chính sách cho trước. Điều khiển là so để chọn.
- **Phải đoán.** Dòng chữ nói "tìm chính sách tốt nhất", còn hình ghi đích là "chính sách tốt hơn". Tiêu chí "lớn nhất", "mọi trạng thái" là hai nhãn rời trên mũi tên. Thẻ "giữ nhanh" lại nằm dưới mũi tên dẫn tới "chính sách tốt hơn", trong khi phép so kết luận không đổi gì.

**Câu hỏi `L02-5-11`.** Giờ trả lời được từ mạch 5 nhờ nhãn "nhanh, −10" ở `L02-5-06`. **Không rút ra được từ trang chiếu:** câu chuyển "thưởng có thể lệch" không nói lệch khỏi cái gì.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| $\pi(a\mid s)\ge0$, $\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1$ (`L02-5-02`) | Mỗi hàng là một phân phối trên các hành động hợp lệ; hàng 0,7/0,3 là chính sách ngẫu nhiên. | Đủ. |
| $\Pr_\pi(\dots\mid S_0)=\pi\,p\,\pi\,p$ (`L02-5-03`) | (1) tác tử chọn, (2) môi trường phản hồi; nhánh tô cho $1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14$. | Thừa số (1) không bao giờ khác 1 trong một tích; chấp nhận được, vì hàng 0,7 đã có ở trang trước. |
| $\mathbb E[G_0\mid S_0=\mathrm M]=\mathbb E[\sum_k\gamma^kR_{k+1}]=\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ (`L02-5-04`) | (1) trọng số chờ; (2) thưởng trung bình của bước $k$, lấy từ hàng $\Pr(S_k=\mathrm M)$; thay số ra 3,5. | Điều kiện đổi kỳ vọng với tổng vô hạn chưa có. |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L02-5-05`) | (1) lái theo $\pi$: đổi $\pi$ thì đổi số (3,5 so với 2); (2) lợi tức; (3) điểm xuất phát. | Chú giải "(3) xuất phát, mọi bước" quá nén: sinh viên phải đoán ra "bước nào cũng cùng giá trị, nên tính ở bước 0". |
| $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (`L02-5-09`) | Như $v$, thêm (1) hành động đầu ấn định; 2,75 và 3,5. | Thiếu lý do của "bằng $v_{\pi_1}(\mathrm M)$". |
| $1+\tfrac12\cdot2+1{,}5(\tfrac14+\tfrac18+\cdots)=2{,}75$ (`L02-5-08`) | 1 là thưởng của bước chậm; $\tfrac12\cdot2$ là thưởng nhanh sau một bước chờ; phần đuôi là 1,5 mỗi bước. | Đủ (tổng ½ của đuôi lộ qua "0,75"). |

**Ưu tiên sửa trước:**
1. `L02-5-01`: câu nối nói nhu cầu "một con số" và nói lợi tức trải trên một dải.
2. `L02-5-06`: "Lưu ý:" nêu một chính sách cụ thể làm cách tính hỏng.
3. `L02-5-07`: câu nối nói mục đích của phép so.
4. `L02-5-10`: hình thống nhất "tốt nhất" và tiêu chí.
5. `L02-5-11`: câu chuyển nói rõ lệch khỏi cái gì.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| `L02-5-01`: câu nối "Mỗi cách lái cần một con số.", dòng "diễn biến khác: giữa 3 và 4", ô gộp thay "″" | Làm một phần | Dòng "khác: giữa 3 và 4" đã có. Câu nối lại thành "lợi tức 4 hoặc 3": nhu cầu "một con số" không lên trang, và câu này mời cách hiểu "hai kết quả" mà dòng cuối bảng vừa sửa. Dấu "″" vẫn còn. Mục "Lý do" nhắc một cột "Diễn biến" không có trong bảng. |
| `L02-5-02`: hàng $\pi$ ngẫu nhiên 0,7/0,3; "hành động hợp lệ $\mathcal A(s)$" | Đã làm | Tốt: định nghĩa "phân phối" giờ có ví dụ thật. |
| `L02-5-03`: câu nối "Lợi tức trung bình cần xác suất…"; ngoặc ¼+¼; tô các cạnh "½ về M" | Đã làm đúng | Tốt: trực giác của $v_\pi$ giờ đứng trước ví dụ, và cây nối thẳng sang bảng `L02-5-04`. |
| `L02-5-04`: vế $\mathbb E[\sum_k\gamma^kR_{k+1}]$, ô $k=1$ có đường tính | Đã làm | Tốt. Ô $k=1$ viết bằng $r(\mathrm M,\mathrm{nh})$, $r(\mathrm N,\mathrm{ch})$, nối được với mạch 3. Bước "$=2+1{,}5\cdot1$" chưa thêm, không đáng kể. |
| `L02-5-05`: chú giải (3) cho $t$; dòng "3,5 > 2" đóng câu hỏi mở mạch | Đã làm | Câu hỏi mở mạch đã được đóng. Chú giải "xuất phát, mọi bước" còn khó đọc. Trang đang ở 40/40. |
| `L02-5-06`: "Lưu ý:" có điều kiện; bỏ "Diễn giải:"; nhãn "nhanh, −10" | Đã làm | Điều kiện đã có. Còn hai việc: chữ "dễ tính" (trong tiếng Việt thường hiểu là "tính tình dễ chịu") và vế "chính sách khác chưa chắc" quá chung. |
| `L02-5-07`: "3,5" và "?" trên hai nhánh; rút câu nối | Đã làm | Tốt: hình mang câu hỏi bằng số. |
| `L02-5-08`: gộp câu nối, nhãn hàng, bước giữa | Đã làm đầy đủ | Tốt. |
| `L02-5-09`: "Trực quan." làm câu nối; thống nhất "ấn định" | Đã làm | Tốt, còn 29/40. |
| `L02-5-10`: thẻ "3,5 > 2: $\pi_1$ hơn"; nhãn tiêu chí trên mũi tên | Đã làm | Có đủ thành phần, nhưng "lớn nhất" dẫn tới hộp "tốt hơn", và "giữ nhanh" nằm dưới mũi tên dẫn tới chính sách *tốt hơn*. |
| `L02-5-11`: giữ nguyên | Giữ | Đúng: −10 giờ có ở `L02-5-06`. |

Tóm lại: 10 trên 11 nhóm đề xuất đã được làm, phần lớn đúng ý. Chỗ thực hiện chưa tới là câu nối của `L02-5-01`, nơi ý đồ của mạch được đặt.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt: không listing, không chạy tay, không `data-thuat-toan`. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Thuộc mạch 1: `L02-1-05` (bài toán), `-06` (xe đua), `-07` (Szepesvári 2010), `-08` (Gymnasium). Mạch 5 dùng đúng ví dụ chung với $\gamma=\tfrac12$. Hàng $\pi$ ngẫu nhiên vẫn trên xe đua (TB25). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt. Chính sách: `-01` → câu nối, bảng → định nghĩa (`-02`). $v_\pi$: `-03` → `-04` → `-05` → `-06`. $q_\pi$: `-07` → `-08` → `-09` → `-10`. Kiểm tra ở `-11`. Lệch nhỏ duy nhất: khâu "vấn đề" của $q_\pi$ (`-07`) chưa nêu mục đích, nên mục đích đến muộn ở khâu vận dụng (`-10`); điểm trừ 2. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (`L02-5-11`); phương án (A) 2,5 bắt lỗi nhầm $q$ với $v$, (C) 0 bắt lỗi lấy giá trị trạng thái kết thúc. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Thuộc mạch 6 (`L02-6-12`, `-13`); mạch 5 không cần. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. `-04`, `-06`, `-08` dùng phân phối của $S_k$ và tính tuyến tính. `-08` so hai dãy chứ không viết $1+\tfrac12v$. `-11` cho −10 trực tiếp. |

---

## Góp ý theo trang

**`L02-5-01`: đặt đúng nhu cầu, vẽ dải lợi tức.**
- Đổi câu nối thành "Một cách lái, cả dải lợi tức: từ 3 tới 4." (khoảng 11, +3). Như vậy không còn "4 hoặc 3", và tiêu đề "nhiều lợi tức" có số đi kèm.
- Thay "″" bằng ô gộp hai dòng; sửa mục "Lý do" cho khớp bảng (không có cột "Diễn biến").
- Hình đề xuất `return-range.svg`, thay dòng "khác | giữa 3 và 4" (−5):
  - trục ngang "lợi tức" từ 1 tới 4,5, vạch ở 2, 3, 4;
  - một chấm ở 2, nhãn "luôn chậm";
  - một đoạn đậm từ 3 tới 4, cùng màu với hai dòng "nhanh ở Mát, chậm ở Nóng" của bảng, hai đầu ghi "Mát mãi" và "Nóng mãi";
  - mọi nhãn ≤ 5 âm tiết.

  Ước 32 − 5 = 27, dưới trần 30 của trang có hình. Hình cho sinh viên *thấy* một cách lái là một đoạn, không phải một điểm, nên câu hỏi "lấy số nào đại diện cho đoạn" tự hiện ra.

**`L02-5-04`: nêu điều kiện của bước then chốt.**
- Thêm "**Lưu ý:** đổi được vì thưởng bị chặn, $\gamma<1$." (khoảng 9, ước 39/40). Dòng này dùng lại chặn của mạch 4, và trả lời câu tự kiểm tra số 2 của ghi chú ngay trên trang.

**`L02-5-05`: làm chú giải (3) đọc được, giữ dưới trần.**
- Chú giải (3) thành "xuất phát, bước nào cũng thế" (+2).
- Gộp dòng cuối thành một công thức nội dòng: "$\tD{v_{\pi_1}}(\mathrm M)=3{,}5>2=\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm M)$, luôn chậm." (−1 âm tiết, −1 ký hiệu nội dòng).
- Bỏ chữ "mỗi" ở dòng "Trực quan." (−1).
- Ước 39/40.

**`L02-5-06`: một giới hạn cụ thể, đúng từ.**
- Thay "Lưu ý:" bằng "**Lưu ý:** cần thưởng trung bình không đổi từ bước 1; luôn nhanh thì không." (khoảng 15; ước 21/30).
- Câu này nêu một giới hạn cụ thể của công cụ vừa học, không nhắc bài sau. Sinh viên tự kiểm được trên chính hình của trang: dưới "luôn nhanh", cạnh nét đứt "nhanh, −10" được dùng, xe có thể dừng, nên thưởng trung bình đổi theo bước.
- Bỏ "dễ tính".
- Trên `racing-values-slide.svg`, cạnh nút Quá nhiệt ghi "0" thêm nhãn "kết thúc" (≤ 5 âm tiết). Nhờ vậy phương án (C) của `L02-5-11` có nghĩa.

**`L02-5-07`: nói mục đích của phép so.**
- Câu nối "Thử đổi $\tC{\pi_1}$ ở Mát sang chậm cần ấn định hành động đầu." (11 + 1 ký hiệu nội dòng; ước 22/30).
- Câu này nói vì sao cần nhánh chậm: thử cải thiện $\pi_1$. Nó cũng chuẩn bị cho chữ "điều khiển" ở `L02-5-10`.

**`L02-5-09`: lý do của "bằng $v$".**
- Viết dòng cuối thành "…$=3{,}5$, bằng $\tD{v_{\pi_1}}(\mathrm M)$ vì trùng hành động chính sách chọn." (+6, không thêm ký hiệu nội dòng; ước 35/40).

**`L02-5-10`: hình thống nhất với chữ.**
- Hộp đích của khối "Điều khiển" đổi thành "chính sách tốt nhất".
- Hai nhãn mũi tên đọc liền: "giá trị lớn nhất" và "ở mọi trạng thái" (mỗi nhãn ≤ 5 âm tiết, không tính).
- Thẻ "giữ nhanh" thành "ở Mát: giữ nhanh".
- Thêm một mũi tên từ khối "Dự đoán" sang khối "Điều khiển", nhãn "cấp số để so". Khối "Dự đoán" thêm thẻ "$q(\mathrm M,\mathrm{ch})=2{,}75$", để thấy số 2,75 đem so là sản phẩm của dự đoán.
- Số đếm không đổi (30/30).

**`L02-5-11`: câu trả lời giảng phân biệt $q$–$v$; câu chuyển rõ nghĩa.**
- "**Lời giải:** (B), dự đoán: nhận −10, hết lượt; (A) là $\tD{v_{\pi_1}}(\mathrm N)$." (khoảng +3).
- Câu hỏi đổi "Tính nó là" thành "Đây là" (−1).
- Câu chuyển: "Giá trị chỉ đo theo phần thưởng đã cho." (cùng số đếm với câu cũ).
- Ước 40/40. Nếu đo lại thấy vượt trần, bỏ "(A) là $v_{\pi_1}(\mathrm N)$", vì ghi chú diễn giả đã có ý này.

---

## Điểm trừ (mã trang, tiêu chí)

1. **Ý đồ của mạch, `L02-5-01`.** Câu nối "lợi tức 4 hoặc 3" mời cách hiểu "hai kết quả". Nhu cầu "một con số" không có trên mặt trang. Sửa: câu nối "cả dải lợi tức: từ 3 tới 4" và hình dải lợi tức.
2. **Mạch dẫn dắt, `L02-5-06` → `L02-5-07`.** Phép so chậm–nhanh được mở mà chưa nói để làm gì; mục đích chỉ hiện ở `L02-5-10`. Sửa: câu nối "Thử đổi $\pi_1$ ở Mát sang chậm…".
3. **Mạch dẫn dắt, `L02-5-11`.** Câu chuyển sang mạch 6 "thưởng có thể lệch" không nói lệch khỏi cái gì. Sửa: "Giá trị chỉ đo theo phần thưởng đã cho."
4. **Hiểu trực quan thuật toán, `L02-5-06`.** "Chính sách khác chưa chắc" không cho sinh viên nêu được trường hợp hỏng. Sửa: nêu "luôn nhanh thì không", kiểm được trên hình cùng trang.
5. **Hiểu trực quan thuật toán và Trực quan hóa, `L02-5-10`.** Hình ghi "tốt hơn", chữ ghi "tốt nhất". Tiêu chí bị tách thành hai nhãn rời; "giữ nhanh" nằm dưới mũi tên dẫn tới một chính sách khác. Sửa: như mục góp ý `L02-5-10`.
6. **Cân bằng trực giác–chứng minh, `L02-5-04`, `L02-5-09`.** Bước đổi kỳ vọng với tổng vô hạn thiếu điều kiện. Đẳng thức $q_{\pi_1}(\mathrm M,\mathrm{nh})=v_{\pi_1}(\mathrm M)$ thiếu lý do. Sửa: "Lưu ý:" ở `-04`; vế "vì trùng hành động chính sách chọn" ở `-09`.
7. **Trực quan hóa, `L02-5-01`.** Cấu trúc trung tâm của vấn đề (một cách lái là một dải lợi tức, so với một điểm) chỉ có bằng bảng chữ. Sửa: hình `return-range.svg`.
8. **Liên kết ví dụ–toán, `L02-5-05` (nhẹ).** Chú giải "(3) xuất phát, mọi bước" quá nén. Sửa: "xuất phát, bước nào cũng thế", bù số đếm như đã nêu.
9. **Nhẹ, không trừ riêng.** Dấu "″" ở `L02-5-01`. Mục "Lý do" của `L02-5-01` nhắc một cột không có. `L02-5-05` (40/40) và `L02-5-10` (30/30) đang chạm trần, nên phải đo lại sau khi người vẽ hình thêm nhãn.

---

## Câu hỏi cho tác giả

1. **Trùng hợp "trung bình hai đầu mút".** Trên xe đua dưới $\pi_1$, mọi giá trị đều bằng trung điểm khoảng lợi tức (3,5; 2,5; 2,75), nên cách hiểu sai không bị lật lại. Cách lật trực tiếp là một dòng kết quả $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$, khác trung điểm của khoảng từ −3 tới 4. Nhưng phép tính đó vượt công cụ của bài; nếu chỉ ghi kết quả thì thành một con số không có đường tính. Báo cáo không trừ điểm vì thiếu phép lật này. Tác giả muốn chấp nhận trùng hợp này, hay cho phép một dòng kết quả không đường tính?
2. **Hình dịch cột ở `L02-5-08`** (nhắc lại từ vòng trước). Báo cáo vẫn không đề xuất hình này, vì nó nói ra $q=1+\tfrac12v$, tức ý của phương trình Bellman (Bài 03).

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mạch đi từ đâu tới đâu, và phép so mở mạch đã được đóng ở `L02-5-05`; nhưng nhu cầu "một con số" không có trên `L02-5-01`, và câu nối "4 hoặc 3" mời cách hiểu hai kết quả. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách tính theo bước có ý tưởng, các bước bằng lời và lý do "½ về Mát từ cả hai trạng thái"; còn giới hạn chưa cụ thể ở `L02-5-06` và hình `L02-5-10` lệch với chữ. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự NT-RL-14 đã đúng cho cả ba khái niệm; còn chỗ chuyển `L02-5-06` → `L02-5-07` thiếu mục đích và câu chuyển mơ hồ ở `L02-5-11`. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây, đồ thị giá trị và hình hai nhánh mang ý chính; dải lợi tức ở `L02-5-01` còn là bảng chữ, và sơ đồ `L02-5-10` chưa thống nhất "tốt hơn" với "tốt nhất". |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi công thức chính có nhãn, mỗi số hạng có nghĩa trên trang và có dòng thay số từ xe đua (¼, 3,5, 2,5, 2,75, −10); chú giải (3) chỉ cần tinh chỉnh câu chữ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả có trực giác trên xe đua và dòng lý do; còn thiếu điều kiện đổi kỳ vọng với tổng vô hạn (`L02-5-04`) và lý do của $q=v$ khi hành động trùng chính sách (`L02-5-09`). |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi hàng của bảng tính gắn với một tính chất đã nêu (cây → ¼+¼, "½ từ cả hai" → thưởng 1,5, $\gamma^k$ → trọng số), và điều khiển gắn với phép so 3,5 > 2,75 vừa tính. |
