# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 18 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10, L02-01-01, L02-01-06, L02-01-03, L02-7-01, L02-01-04, L02-2-05, L02-02-08, L02-01-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 02, mạch 1 "Mở đầu" (`L02-1-01` … `L02-1-10`), bản 3

Bản 3 đã sửa đủ sáu điểm trừ của lần trước; riêng câu nối ở `L02-1-05` mới sửa một phần. Lần sửa này cũng làm phát sinh vài chỗ mới:

- Nhãn sơ đồ neo ở `L02-1-04` nói về đèn và xe đua trước khi sinh viên thấy chiếc xe.
- Bìa nói "đủ thông tin", còn bảng và sơ đồ nói "đủ để dự báo".
- Ô "hết 100 bước" ở `L02-1-08` không có nguồn trong ví dụ.

Ngoài ra, nhiều chỗ ghi chép trong storyboard đã cũ so với mặt trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 01, giá trị tính được nhờ hai điều kiện: người chơi thấy cả bàn cờ, và ván dừng sau tối đa năm nước. Mỗi cách lái xe muốn có một giá trị thì cái thấy phải đủ để dự báo, và tổng phần thưởng phải hữu hạn (`L02-1-05`). Xe đua phá cả hai điều kiện:

- Đèn tắt ở cả Mát lẫn Nóng, nhưng chỉ từ Nóng lái nhanh mới vào Quá nhiệt (`L02-1-06`).
- Luôn lái chậm thì xe ở Mát mãi, và $G_0=1+1+\cdots$ (`L02-1-10`).

Kho hàng và Gymnasium được gắn cùng hai thẻ "Thấy", "Dừng", nên sinh viên thấy cùng hai câu hỏi được hỏi trên ba tương tác. Sau đó câu hỏi trung tâm được nêu cho một tương tác bất kỳ. Sơ đồ ở `L02-1-04` cho kế hoạch: mỗi chỗ thiếu trên mũi tên dẫn tới một mạch sửa nó (có thể chạy mãi → ghi từng bước; đèn không đủ → đủ để dự báo; tổng có thể vô hạn → tổng hữu hạn; lợi tức ngẫu nhiên → lấy kỳ vọng; thưởng có thể lệch → thưởng đúng ý).

Những chỗ chưa kể trọn được:

- **`L02-1-04`, lần đọc đầu:** không rút ra được từ trang chiếu "đèn" và "chạy mãi" chỉ cái gì. Xe đua chỉ xuất hiện hai trang sau. Đọc hết mạch thì hiểu, nhưng ở lần đọc đầu nhãn kế hoạch chưa có nghĩa.
- **Vì sao giá trị cần cái thấy "đủ để dự báo" (`L02-1-05`):** phải tự suy một bước: giá trị là kỳ vọng của lợi tức tương lai (`L02-1-02`), nên phải dự báo được các bước sau. Câu nối "Bài 01 cần hai điều kiện." không nói cần để làm gì. Phải ghép với tiêu đề trang mới đoán ra.
- **Bìa và bảng gọi điều kiện bằng hai tên:** bìa nói "trạng thái đủ thông tin", bảng và sơ đồ nói "đủ để dự báo". Sinh viên phải tự hiểu đây là một điều kiện.

### 2. Phương pháp: đặc tả một tương tác

Bài không có thuật toán, nên phần này chấm theo cách đặc tả bài toán (quyết định đã chốt).

- **Ý tưởng trong một câu:** ghi tác tử thấy gì, chọn gì, được thưởng gì, dừng khi nào; rồi kiểm tra hai câu: cái thấy có đủ để dự báo không, và tổng có hữu hạn không.
- **Kể từng bước trên ba hình:**
  - Xe đua (`L02-1-06`): mỗi cạnh ghi hành động, xác suất, thưởng. Thẻ "Thấy" đặt ở đèn; thẻ "Dừng" đặt ở Q và ở vòng chậm của Mát.
  - Kho (`L02-1-07`): tồn tối nay (Thấy) → đặt hàng → hàng về → nhu cầu ngẫu nhiên → tồn tối mai. Phần thưởng là doanh thu trừ chi phí, tô màu phần thưởng. Không có ngày cuối (Dừng).
  - Gymnasium (`L02-1-08`): `step(a)` trả quan sát (Thấy: đèn báo), phần thưởng (1, 2, −10) và hai cờ (Dừng: vào Q, hoặc hết 100 bước).
- **Vì sao giải được vấn đề:**
  - Kho: nhu cầu độc lập nên hàng tồn đủ để dự báo, nhưng lượt không dừng.
  - Gym: `truncated` chỉ dừng chương trình, xe chưa vào trạng thái kết thúc. Lý do của "Lưu ý:" nay đã có trên trang.
- **Khác Tic-tac-toe ở đâu:** có xác suất trên cạnh, cái thấy không đủ, có thể không dừng, và có hai kiểu dừng.
- **Chỗ chưa kể được:**
  - Con số 100 trong "hết 100 bước" (`L02-1-08`): không rút ra được từ trang chiếu. Xe đua ở `L02-1-06` không có giới hạn số bước. Sinh viên có thể hiểu nhầm xe luôn bị cắt sau 100 bước, trái với câu trả lời "(B) chạy mãi" ở `L02-1-10`. Phải đọc kỹ "Lưu ý:" mới gỡ được.
  - Ô "hành động" và ô "thưởng" của khuôn: phải tự ghép. Thẻ chỉ có Thấy và Dừng. Màu phần thưởng chỉ được quy định trên hình kho, chưa quy định trên hình xe đua và hình Gym.
  - Thẻ "Dừng" ở vòng Mát–chậm (`L02-1-06`): một sinh viên đọc lần đầu dễ hiểu là "vòng này dừng", trong khi ý ngược lại.

### 3. Công thức chính

- **$G_t=R_{t+1}+\dots+R_T$ (`L02-1-02`):** $R$ là số trên cạnh (+1, +2, −10); $T$ là lúc xe vào Q, hình ghi Q là "kết thúc". Lợi tức cộng các phần thưởng tới lúc dừng. Dòng thay số có ở `L02-1-10`: (B) cho $G_0=1+1+\cdots$, nghĩa là không có $T$ và tổng không hữu hạn. Kể lại được.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$:** nhãn "cho giá trị" nói công thức sẽ dùng để tính giá trị. Dùng thế nào thì chưa có trên mạch này. Chấp nhận được, vì đây là trang nhắc lại.
- **$\sum_k\gamma^k=1/(1-\gamma)$:** nhãn "cho tổng vô hạn" nói một tổng vô hạn có trọng số giảm dần vẫn hữu hạn. Sinh viên nối được với $1+1+\cdots$ ở `L02-1-10` và nhãn "tổng hữu hạn" ở sơ đồ. Riêng $\gamma$ chưa gắn với gì trên xe đua; việc này để mạch 4 làm.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Mục cũ | Đề xuất | Trạng thái | Nhận xét |
|---|---|---|---|
| D9 | `gym-step.svg`: "mức nhiệt" → "đèn báo"; "hết số bước" → "hết 100 bước" | **Đã làm** | Mâu thuẫn về cái người lái thấy đã hết. Con số 100 lại sinh chỗ phải đoán mới (N3). |
| D3′ | Câu nối `L02-1-05` nói điều kiện dùng vào đâu; ô "đủ để dự báo"; mô tả mũi tên sơ đồ | **Làm phần lớn** | Ô "đủ để dự báo" đã khớp nhãn sơ đồ và câu ở kho. Sơ đồ có sáu ô, năm mũi tên mang nhãn chỗ thiếu, tốt hơn đề xuất cũ: mũi tên nói cái gì thiếu, ô nói mạch nào sửa. Câu nối chưa sửa: chỉ đổi thành "Bài 01 cần hai điều kiện.", vẫn không nói cần cho gì. |
| D5′ | Thẻ Thấy/Dừng trên `gym-step.svg`; lý do của "Lưu ý:" | **Đã làm, tốt** | Câu "Lưu ý:" dùng đúng câu đề xuất, 24 âm tiết. |
| D10 | Cùng bộ thẻ trên ba hình | **Đã làm** | "Cùng khuôn" đã thấy được với Thấy và Dừng. Hai ô "Chọn" và "Thưởng" chưa có dấu chung (N6). |
| D7 | Lời giải có $G_0=1+1+\cdots$; "Nhắc lại:" có mục đích | **Đã làm, tốt** | Có dòng thay số duy nhất của mạch, và trang vẫn 30 âm tiết. Mục "Lý do" của `L02-1-02` lại ghi cụm này "nói ở ghi chú diễn giả": ghi chép cũ (N10). |
| D8′ | "Cách lái nào làm xe chạy mãi?" | **Đã làm** | Hết chỗ mơ hồ với phương án (A). |
| Tinh chỉnh | Số khối và mũi tên của sơ đồ; thẻ Dừng ở `L02-1-06`; `term-a` và bỏ $s,a,s'$ ở kho; nhãn CartPole | **Đã làm** | Thẻ "Dừng" ở vòng chậm hai nghĩa (N4). |

---

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Không listing, không chạy tay, không `data-thuat-toan`. |
| Mở đầu có bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt | `L02-1-05` → `L02-1-06` → `L02-1-07` (Szepesvári 2010) → `L02-1-08` (Gymnasium 1.4.0) → `L02-1-09`, theo quyết định TB20. Khung đủ: bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm. |
| Chu trình vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp trực tiếp cho mạch 1 | Mạch 1 tự đi một vòng tương tự: bảng (vấn đề) → đồ thị (ví dụ có số) → kho, Gym (vận dụng) → câu hỏi (kiểm tra). Có một tham chiếu ngược trình tự: nhãn ở `L02-1-04` dùng chữ của ví dụ trước khi ví dụ xuất hiện (N1, trừ ở Mạch dẫn dắt). |
| Mỗi mạch có một "Câu hỏi:" | Đạt | `L02-1-10`, lời giải hiện dần. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Không áp cho mạch 1 | `L02-6-12`, `L02-6-13`. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt | `L02-1-02` nhắc tính tuyến tính và chuỗi hình học, không nhắc hệ thức một bước của Mệnh đề 01.16. |

---

## Vấn đề còn lại và đề xuất

Không đề xuất nào thêm trang. Số âm tiết dưới đây là ước lượng; cần đếm lại bằng `dem_mat_do.py`.

### Ưu tiên 1: chỗ sinh viên chưa tự kể lại được

**N1. `L02-1-04`: nhãn kế hoạch dùng chữ của ví dụ trước khi có ví dụ.**
- Trên `chapter-structure-slide.svg`, đổi hai nhãn mũi tên:
  - "đèn không đủ" → **"thấy chưa đủ"** (3 âm tiết);
  - "có thể chạy mãi" → **"có thể không dừng"** (4 âm tiết).
- Hai cụm mới trùng đúng chữ ở hàng "Thấy" và ô "có thể không dừng" của bảng `L02-1-05`. Sơ đồ khi đó đọc được ngay ở lần đầu, và bảng hai trang sau nối thẳng vào nó.
- Nhãn ≤ 5 âm tiết nên không đổi số đếm.
- Sơ đồ neo cuối `chapter-structure-answer.svg` ở `L02-7-01` phải theo cùng bố cục sáu ô và cùng nhãn mũi tên. Phần nó thêm vào chỉ còn thẻ điều kiện, để tránh lặp nhãn chỗ thiếu đã có ở `L02-1-04`.

**N2. `L02-1-01`: luận điểm bìa gọi điều kiện đúng tên của bảng và sơ đồ.**
- "Trạng thái đủ để dự báo và lợi tức hữu hạn cho mỗi chính sách một giá trị." (18 âm tiết, dưới 22).
- Khi đó cụm "đủ để dự báo" có mặt ở bốn chỗ: bìa, sơ đồ, bảng, kho.

**N3. `L02-1-08`: con số 100 phải có nguồn trên hình.**
- Đổi ô dưới `truncated` từ "hết 100 bước" thành **"tự đặt 100 bước"** (4 âm tiết).
- Chữ "tự đặt" cho thấy giới hạn là lựa chọn của người viết chương trình, không phải luật của xe. Nó khớp câu "Lưu ý:" và không còn mâu thuẫn bề ngoài với "(B) chạy mãi" ở `L02-1-10`.
- Con số 100 vẫn giữ để nối với câu hỏi `L02-2-07`.

**N9 (còn lại từ D3′). `L02-1-05`: câu nối nói hai điều kiện dùng cho giá trị.**
- "Giá trị ở Bài 01 cần hai điều kiện." (8 âm tiết; trang ≈ 32/40).
- Ngắn hơn câu đề xuất lần trước, nhưng đủ để nối "Thấy → đủ để dự báo" với "giá trị là kỳ vọng" ở `L02-1-02`.

### Ưu tiên 2: hình mang trọn ý

**N4. `L02-1-06`: thẻ "Thấy" chứng minh "đèn không đủ"; thẻ "Dừng" chỉ một nghĩa.**
- Thay thẻ "Thấy" đơn bằng một ngoặc ôm hai biểu tượng "đèn tắt" ở M và N, nhãn **"Thấy: giống nhau"** (4 âm tiết).
- Trên hình, N có cạnh nhanh sang Q còn M thì không. Ngoặc cho thấy ngay: cùng cái thấy, hai tương lai khác nhau. Đây là trực giác cho kết quả "đèn không đủ" mà không cần thêm chữ (trang giữ 18).
- Thẻ "Dừng" chỉ đặt ở Q. Vòng Mát–chậm giữ nét đậm và "+1 mỗi bước", để câu hỏi `L02-1-10` vẫn cho sinh viên tự phát hiện. Hiện tại thẻ "Dừng" đặt cạnh vòng không bao giờ dừng, dễ bị đọc ngược.

**N6. `L02-1-06`, `L02-1-08`: ô "thưởng" của khuôn dùng một màu trên cả ba hình.**
- Lệnh cho người vẽ hình:
  - số thưởng trên cạnh ở `racing-mdp-slide.svg` (+1, +2, −10, "+1 mỗi bước") tô `term-a`;
  - ô "1, 2, −10" và mũi tên "phần thưởng" ở `gym-step.svg` tô `term-a`.
- Kho đã tô nhánh "doanh thu − chi phí". Ba hình khi đó có chung ba dấu: Thấy, Dừng, màu thưởng. Không cần thêm thẻ "Chọn", "Thưởng".
- Hành động trên đồ thị xe đua vẫn phân biệt bằng nét liền và nét đứt (NT32).

**N5. `L02-1-10`: câu hỏi đọc đồ thị, nhưng đồ thị nằm ở `L02-1-06`, cách bốn trang.**
- Trang đã ở trần 40, nên không đặt thêm hình được (trang có hình có trần 30).
- Giữ vị trí hiện tại, vì câu nối sang mạch 2 cần ở trang cuối mạch. Xem câu hỏi 1 cho tác giả.

### Ưu tiên 3: tinh chỉnh

- **N7. `L02-1-07`:** "có cùng đặc tả" có thể bị đọc là kho giống hệt xe đua. Đổi thành "Kho hàng của Szepesvári (2010) đặc tả theo cùng khuôn." (≈ 28/30). Chữ "khuôn" khi đó trùng với `L02-1-08`.
- **N8. `L02-1-10`:** câu nối "Xe có thể chạy mãi, nên ghi từng bước." có quan hệ nhân quả yếu: chạy mãi không tự đòi ghi từng bước. Đổi thành "Chạy mãi nên ghi từng bước và lúc dừng." (vẫn 9 âm tiết, trang vẫn 40). Vế "lúc dừng" nối với hai cờ ở `L02-1-08` và với nội dung kết thúc, cắt lượt của mạch 2. Trang đang đúng trần 40, không còn dư; cần lint xác nhận.
- **N11. `L02-1-04`:** hình rộng ≥ 900 px cộng bảy dòng danh sách có thể không vừa khung 1280×720 nếu không thu nhỏ chữ. Kiểm khi dựng; nếu tràn, xếp danh sách hai cột (4 + 3). `racing-mdp-slide.svg` nay có ba thẻ, ngoặc và chú giải, nên cũng nên ghi vào danh sách hình rộng ≥ 900 px.
- **N10. Ghi chép cũ trong storyboard (không lên mặt trang, nhưng người dựng sẽ đọc):**
  - "Câu chuyện" của mạch còn ghi "thông tin đủ" và "bảng nói mỗi điều kiện dùng vào đâu".
  - Mục "Lý do" của `L02-1-02` nói cụm "cho tổng vô hạn" nằm ở ghi chú diễn giả, trong khi cụm đã lên mặt trang.
  - Hình `L02-1-04` có hai lớp mô tả (bản sửa và lệnh bản 3), mâu thuẫn về số khối. Nên gộp thành một đặc tả.
  - Phần chung: "Bản đồ mạch", dòng 1, còn thứ tự cũ (vấn đề trung tâm trước ứng dụng). Bảng câu hỏi, dòng 1, còn chữ "lượt không dừng". Liên kết 6 → 7 còn nói "bốn khối", trong khi sơ đồ nay có sáu ô.

---

## Các điểm trừ theo tiêu chí

| Mã | Trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|---|
| N1 | `L02-1-04` | Mạch dẫn dắt; Ý đồ của mạch | Nhãn kế hoạch "đèn không đủ", "có thể chạy mãi" dùng chữ của ví dụ trước khi có ví dụ | Đổi thành "thấy chưa đủ", "có thể không dừng"; đồng bộ `L02-7-01` |
| N2 | `L02-1-01`, `L02-1-05` | Ý đồ của mạch; Liên kết ví dụ–toán | "đủ thông tin" (bìa) và "đủ để dự báo" (bảng, sơ đồ) là hai tên của một điều kiện | Bìa dùng "đủ để dự báo" (18 âm tiết) |
| N3 | `L02-1-08` | Hiểu trực quan thuật toán | "hết 100 bước" không có nguồn trong ví dụ, dễ đọc thành luật của xe | "tự đặt 100 bước" |
| N9 | `L02-1-05` | Ý đồ của mạch | Câu nối không nói điều kiện cần cho gì | "Giá trị ở Bài 01 cần hai điều kiện." |
| N4 | `L02-1-06` | Cân bằng trực giác–chứng minh; Trực quan hóa | "Đèn không đủ" chưa có trực giác trên hình; thẻ "Dừng" ở vòng chậm đọc ngược nghĩa | Ngoặc "Thấy: giống nhau" ôm hai đèn; "Dừng" chỉ ở Q |
| N6 | `L02-1-06`, `L02-1-08` | Trực quan hóa | Ô "thưởng" của khuôn chỉ được tô màu trên hình kho | Tô `term-a` số thưởng trên cả ba hình |
| N8 | `L02-1-10` | Mạch dẫn dắt | Câu nối sang mạch 2 có lý do yếu | "Chạy mãi nên ghi từng bước và lúc dừng." |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách làm trái luật cố định. Có một câu hỏi làm rõ, không tính vào điểm:

1. **N5:** câu hỏi `L02-1-10` cần đồ thị ở `L02-1-06`. Trong trần hiện tại, cách duy nhất để hình và câu hỏi gần nhau là chuyển câu hỏi lên ngay sau `L02-1-06`. Khi đó mạch mất câu nối sang mạch 2 ở trang cuối, vì `L02-1-09` chỉ có hộp. Quy ước TB22 ("câu hỏi sau ý chính cuối của mạch") có bắt buộc cho mạch mở đầu không? Nếu không, tác giả chọn bên nào: câu hỏi gần hình, hay câu nối cuối mạch?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được vấn đề, hai điều kiện và kế hoạch từ trang, nhưng ở `L02-1-04` nhãn chưa có nghĩa khi đọc lần đầu, và bìa với bảng gọi điều kiện bằng hai tên. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách đặc tả kể được trên ba hình nhờ thẻ Thấy/Dừng và lý do của `truncated`; còn con số 100 ở `L02-1-08` phải đoán, và ô thưởng chưa có dấu chung. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đúng trình tự NT-RL-14, mỗi trang đẩy câu hỏi thêm một bước; còn tham chiếu trước ví dụ ở `L02-1-04` và câu nối sang mạch 2 có lý do yếu. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình và chỗ thiếu đều được vẽ; còn thẻ "Dừng" hai nghĩa ở `L02-1-06`, màu thưởng chưa thống nhất, và câu hỏi cách đồ thị bốn trang. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $R$, $T$ của $G_t$ đọc được trên đồ thị, có dòng $G_0=1+1+\cdots$, hai công thức nhắc lại đã có mục đích; còn $\gamma$ chưa có nghĩa trên ví dụ và tên điều kiện lệch giữa bìa với bảng. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: "không dừng" có dòng chứng minh, kho và `truncated` có lý do; "đèn không đủ" chưa có trực giác nêu ra trên `L02-1-06`. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi mạch 2–6 gắn với một chỗ thiếu trên mũi tên và một nhãn việc, và hai nhãn trùng chữ với cột "Cần"; phần còn lại (chữ nhãn N1) chỉ là tinh chỉnh. |
