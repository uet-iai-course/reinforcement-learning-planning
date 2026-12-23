# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 14 trang (L02-4-01, L02-4-02, L02-4-03, L02-4-04, L02-4-05, L02-4-06, L02-4-07, L02-4-08, L02-4-00, L02-05-00, L02-05-10, L02-05-12, L02-05-03, L02-05-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Lợi tức chiết khấu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát storyboard mạch 4 "Lợi tức chiết khấu" (Bài 02), bản 3, `L02-4-00` … `L02-4-08`

Bản được rà là `storyboard-mach.md` (9 trang). Bản này đã đổi thứ tự: cách đọc xác suất nay là `L02-4-05`, mệnh đề là `-06`, tính ngược là `-07`. Mã trang trong báo cáo theo thứ tự mới. Khi nhắc tới nhận xét trước, mã trang cũ được ghi kèm.

---

## Kể lại như sinh viên

Phần kể lại chỉ dùng mục "Mặt trang" và mô tả hình dự kiến.

### 1. Ý đồ của mạch

Xe lái chậm mãi nhận 1 mỗi bước và không bao giờ dừng ($T=\infty$). Tổng phần thưởng vì thế tăng mãi: 1, 2, 3, …. Tổng vô hạn thì không dùng để so hai cách lái được. Mạch nhân phần thưởng đến sau $k$ bước với $(\tfrac12)^k$, tổng quát là $\gamma^k$, nên tổng về một số hữu hạn (2). Tổng này được gọi là lợi tức chiết khấu. Sau đó mạch đi tiếp:
- trạng thái hấp thụ cho lượt có dừng dùng chung công thức tổng tới ∞;
- $\gamma$ quyết định phần thưởng xa nặng bao nhiêu;
- trọng số được đọc như xác suất còn chạy;
- rút ra hệ thức truy hồi và chặn;
- tính ngược $G_0=1{,}75$ trên quỹ đạo mẫu;
- kết bằng câu hỏi: với $\gamma=1$, lượt có dừng cho $-5$.

**Không rút ra được từ trang chiếu (`L02-4-01`):** cách lái thứ hai. Trang viết "không so được hai cách lái", nhưng bảng chỉ có lái chậm mãi. Nếu cách lái kia dừng thì tổng của nó hữu hạn, và sinh viên vẫn có thể nói "∞ lớn hơn". Lý do "không so được" chỉ đứng vững khi cả hai cách cùng cho ∞, mà trang chưa đưa ra cách thứ hai như vậy.

### 2. Các phương pháp

Bài không có thuật toán. Mạch có năm cách làm.

**a) Chiết khấu (`-01`, `-02`, `-04`)**
- **Ý tưởng:** mỗi bước chờ, trọng số nhân thêm $\gamma$, nên phần thưởng càng xa càng nhẹ.
- **Các bước:** phần thưởng kế lấy trọng số 1, phần thưởng sau một bước lấy $\gamma$, sau hai bước lấy $\gamma^2$, …, rồi cộng tất cả.
- **Vì sao giải được vấn đề:** hàng "tổng có trọng số" ở `-01` dừng ở 2. Hình `-04` ghi "tổng tới ∞ = 1 / 2 / 10", có dấu "⋯ →∞", nên tổng các cột hữu hạn khi $\gamma<1$.
- **Khác cách trước:** cộng đều thì hàng "tổng" đi tới ∞.
- **Chỗ phải đoán:** $t$ trong $G_t$ là bước bắt đầu tính. Đoán được, vì dòng thay số không ghi $G_0$.

**b) Trạng thái hấp thụ (`-03`)**
- **Ý tưởng:** trạng thái kết thúc tự quay về chính nó với thưởng 0, nên lượt có dừng cũng thành dãy vô hạn.
- **Các bước:** sau $T$ nối thêm các số 0, giữ nguyên công thức tổng tới ∞, và được $G_T=0$.
- **Vì sao đúng:** cộng thêm số 0 không làm đổi tổng. Nhãn "cả hai: dãy vô hạn" cho thấy một công thức dùng chung cho cả hai dòng thời gian.
- Kể lại được đầy đủ.

**c) Trọng số như xác suất còn chạy (`-05`)**
- **Ý tưởng:** mỗi bước, quá trình chạy tiếp với xác suất $\gamma$ và dừng với xác suất $1-\gamma$. Vì vậy xác suất còn chạy tới bước $k$ là $\gamma^k$, đúng bằng chiều cao cột của `-04`.
- **Phải đoán (`L02-4-05`):** vì sao "trung bình tổng thưởng nhận được bằng lợi tức chiết khấu". Hình đặt hàng xác suất (1, γ, γ², γ³) và hàng "thưởng nhận: 1, 1, 1, 1" cạnh nhau. Không chỗ nào nói rằng thưởng ở bước $k$ chỉ đến khi còn chạy, nên trung bình nó đóng góp $\gamma^k\times$ thưởng. Cũng không chỗ nào nói "tổng thưởng nhận được" là tổng không trọng số.
- **Dễ hiểu sai (`L02-4-05`):** mũi tên "dừng" đổ vào ô "Q, thưởng 0". Sinh viên sẽ hiểu xe lái chậm mãi bị quá nhiệt với xác suất $\tfrac12$ mỗi bước. Điều đó trái với `-01`: lái chậm mãi không bao giờ vào Q. Trên quỹ đạo mẫu, vào Q còn cho thưởng −10 chứ không phải 0.
- **Không rút ra được (`L02-4-05`):** trang này phục vụ bước nào của mạch. `-06` và `-07` không dùng tới nó.

**d) Tính ngược bằng hệ thức truy hồi (`-06`, `-07`)**
- **Ý tưởng:** lợi tức từ một bước bằng thưởng kế cộng $\gamma$ lần lợi tức từ bước sau.
- **Các bước:**
  - đặt $G_4=0$;
  - lùi một bước: lấy kết quả vừa có nhân ½ rồi cộng thưởng của bước đó (mũi tên ghi "×½ rồi +R");
  - được dãy −10, −3, −0,5, 1,75.
- **Vì sao đúng:** trong display (a), phần trong ngoặc sau $\gamma$ chính là $G_{t+1}$, theo nhãn (2).
- **Khác cộng chuỗi:** mỗi bước chỉ một phép nhân và một phép cộng. "Cách khác:" cộng trực tiếp ra cùng 1,75.
- **Phải đoán (`L02-4-06`):** ở dòng "Trực quan.", vì sao $G_1=2$. Sinh viên phải tự thấy rằng từ bước 1 dãy thưởng vẫn là 1, 1, …. Dòng này cũng không viết ra kết quả $=2$, tức không khép vòng kiểm $G_0=2$.

**e) Chặn của lợi tức (`-06` (b))**
- **Ý tưởng:** mỗi phần thưởng không quá $R_{\max}$, và tổng các trọng số là "tổng cột" $1/(1-\gamma)$, nên $\lvert G_t\rvert$ không vượt $R_{\max}/(1-\gamma)$.
- **Không rút ra được (`L02-4-06`):** số 10 trong dòng "Ý nghĩa:" từ đâu ra. Trang không ghi $R_{\max}=10$ hay $\lvert-10\rvert$, dù mục "Lý do tồn tại" của trang khẳng định là có.

### 3. Các công thức chính

**$G_t=\sum_k\gamma^kR_{t+k+1}$ (`-02`)**
- (1) $\gamma^k$ là trọng số: mỗi bước chờ nhân thêm $\gamma$.
- (2) là phần thưởng đến sau $k$ bước chờ.
- Kết quả gộp cả quỹ đạo thành một số để so sánh.
- Dòng thay số: $1+\tfrac12+\tfrac14+\cdots=2$.
- Chỉ $t$ là phải đoán.

**$\gamma\in[0,1]$, $T=\infty\Rightarrow\gamma<1$ (`-02`)**
- $T=\infty$ đã được nhắc ở `-01` ("lái chậm mãi, $T=\infty$").
- Lý do cần $\gamma<1$ đọc được từ hàng "tổng" của `-01`.
- Đủ để kể lại.

**$R_k=0\ (k>T)\Rightarrow G_T=0$ (`-03`):** ứng với các ô xám 0, 0, … trong hình. Đủ để kể lại.

**$G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$ (`-06` (a))**
- (1) là thưởng kế.
- (2) là lợi tức sau; nó được nhân $\gamma$ vì phải chờ một bước.
- $G_T=0$ là điểm khởi đầu của tính ngược.
- Dòng thay số: bảng `-07`.
- Đủ để kể lại.

**$\lvert G_t\rvert\le R_{\max}(1+\gamma+\cdots)=R_{\max}/(1-\gamma)$ (`-06` (b))**
- $R_{\max}$ nay có nghĩa nhờ giả thiết $\lvert R_k\rvert\le R_{\max}$ nằm ngay trong display.
- (3) "tổng cột" nối sang hình `-04`.
- **Không rút ra được:** nghĩa của số 10 trong dòng thay số.

---

## Đề xuất lần trước: đã thực hiện đến đâu

| Đề xuất (nhận xét trước) | Trạng thái | Đánh giá |
|---|---|---|
| Chuyển cách đọc xác suất (cũ `-07`) lên ngay sau hình trọng số | Đã làm (`-05`) | Tốt về thứ tự: tính ngược `-07` nay đi liền câu hỏi `-08` trên cùng quỹ đạo. Nhưng mặt trang chưa cho thấy `-05` đỡ phát biểu nào (xem góp ý `-05`). |
| `-01`: câu nối nhắc $T=\infty$ | Đã làm | "Lái chậm mãi, $T=\infty$" đủ để đọc $T=\infty$ ở `-02`. |
| `-01`: "mọi cách lái đều cho tổng vô hạn", cho "hai cách lái" có cơ sở | **Chưa làm** | Bảng vẫn chỉ có một cách lái. Đây là chỗ "không rút ra được" còn lại của ý đồ. |
| `-02`: đưa "Trực quan." lên trước "Định nghĩa." | Đã làm | Tốt, hết lệch trình tự 1. Tùy chọn "từ $t=0$" chưa làm. |
| `-03`: nói thẳng $G_T=0$; câu nối có $T=4$; nhãn "cả hai: dãy vô hạn" | Đã làm cả ba | Tốt. Câu nối "công thức tổng tới ∞ cần sửa" còn nêu luôn vấn đề, nên bỏ được chỗ chuyển thiếu lý do của bản trước. |
| `-04`: "⋯ →∞", cột mờ, nhãn "tổng tới ∞ = …", số "0,008" | Đã làm cả bốn | Tốt. Chỗ lệch "tổng = 10" với tám cột đã hết. |
| `-06` (cũ `-05`): "Trực quan." đặt trước, không fragment | Đã làm | Vị trí đúng. Nội dung "$G_0=1+\tfrac12G_1$, $G_1=2$" chưa nói vì sao $G_1=2$ và chưa khép "$=2$". |
| `-06`: giả thiết vào display (b), nhãn "(3) tổng cột" | Đã làm | Tốt: (b) có cả phát biểu và dòng chứng minh. |
| `-06`: "Ý nghĩa:" ghi $R_{\max}=10$ và phép $10/(1-\tfrac12)$ | Một nửa | Có phép tính. **Không có** $R_{\max}=10$, dù mục "Lý do tồn tại" ghi là có. |
| `-07` (cũ `-06`): mũi tên "×½ rồi +R", nhánh nét đứt "ở lại M, ½" | Đã làm | Tốt. Nhánh nét đứt cho câu nối `-08` một cơ sở nhìn thấy được. |
| `-07`: xoay bảng thành bảng ngang dưới dải quỹ đạo, bỏ phần lặp | **Chưa làm**, không ghi lý do | Hàng $G$ của hình và cột cuối của bảng vẫn lặp nhau, và trang vẫn chật. |
| `-05` (cũ `-07`): ba dòng chữ có mắt xích "thưởng được nhận với xác suất bằng trọng số" | Một phần | Câu mắt xích bị thay bằng câu nối chung "Trọng số còn đọc được như xác suất". Dòng thay số bỏ "$\gamma=\tfrac12$". |
| `-05`: thêm hàng "thưởng nhận", mũi tên "dừng" đổ vào ô xám | Đã làm, **sinh lỗi mới** | Ô xám mang tên "Q", trùng với Quá nhiệt của xe đua (xem mục 2c). |
| Câu hỏi `-08` với $\gamma=1$ (câu hỏi cho tác giả lần trước) | Đã làm | Tốt. Câu này kiểm đúng một phân biệt (lượt dừng thì $\gamma=1$ dùng được), và hai phương án sai ứng với hai hiểu nhầm rõ. |
| Nhất quán `storyboard-chung.md`: bảng mạch, bảng màu, nhắc lại $T$, mã trang bài tổng hợp | Đã làm | Tốt. |

---

## Kiểm trình tự NT-RL-14 (bài khái niệm)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt: không listing, không chạy tay, `data-mach="khai-niem"`. |
| Mở đầu có bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt theo `storyboard-chung.md` (`L02-1-05` … `L02-1-08`; Szepesvári 2010, Gymnasium). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Gần đạt. `-01` (vấn đề, số) → `-02` (trực giác, phát biểu) → `-03` (vấn đề, hình, phát biểu) → `-04`, `-05` (trực giác) → `-06` (trực giác, phát biểu) → `-07` (vận dụng) → `-08` (kiểm tra). Còn hai chỗ lệch nhẹ (xem dưới). |
| Có "Câu hỏi:" | Đạt (`-08`). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt, ngoài mạch này (`L02-6-12`, `L02-6-13`). Mã trang nay khớp giữa ba bảng. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. Dòng "Trực quan." ở `-06` là truy hồi trên một quỹ đạo tất định, không phải kỳ vọng. `-05` nói "trung bình" của một quá trình dừng, không viết hệ thức một bước. Ghi chú diễn giả của `-05` không nên giảng "$G=1+\tfrac12G$ theo trung bình". |

**Chỗ lệch trình tự còn lại (điểm trừ "Mạch dẫn dắt"):**
1. **`L02-4-01`:** hai hàng "trọng số" và "tổng có trọng số" hiện cùng lúc với hàng "tổng". Cách chữa lộ ra trước khi vấn đề được nêu xong. Chỉ dòng "Hệ số chiết khấu" là fragment.
2. **`L02-4-05` → `L02-4-06`:** trang trực giác `-05` không gắn vào phát biểu nào. Câu nối của `-06` ("Tính từng bước, không cộng chuỗi") không nhắc gì tới trang trước. Đây là chỗ chuyển thiếu lý do.

---

## Góp ý theo trang (trước hết là những chỗ "không rút ra được")

### `L02-4-01`: cho cách lái thứ hai lên mặt trang, hiện dần phần cách chữa
- Thay dòng "Tổng vô hạn không so được hai cách lái." bằng: "Nhanh ở Mát, chậm ở Nóng: cũng vô hạn, không so được."
  - Cách lái này không bao giờ vào Quá nhiệt, vì chỉ Nóng–nhanh mới vào Q.
  - Mỗi bước nó nhận 2 hoặc 1, không ít hơn lái chậm mãi, mà tổng vẫn là ∞ như nhau. Vì vậy "không so được" có lý do nhìn thấy được.
  - Ước tính 40/40 (dòng mới 12 âm tiết thay 9).
- Đánh dấu fragment cho hai hàng "trọng số $(\tfrac12)^k$" và "tổng có trọng số", hiện cùng dòng "Hệ số chiết khấu". Như vậy trang đi đúng thứ tự: vấn đề trước, cách chữa sau. Không tốn chữ.

### `L02-4-02`: cho $t$ một nghĩa, không tốn chữ
- Dòng thay số đổi thành: "Lái chậm mãi, $\tB\gamma=\tfrac12$: $G_0=\tA1+\tfrac12\cdot\tA1+\tfrac14\cdot\tA1+\cdots=2$."
- Số đếm và số ký hiệu nội dòng giữ nguyên. Sinh viên thấy $G_0$ là tổng tính từ bước 0.

### `L02-4-05`: sửa nhãn ô dừng, nói mắt xích, cho trang một vai trong mạch
- **Hình:** đổi ô xám "Q, thưởng 0" thành "dừng, thưởng 0", giữ vòng tự về như hình `-03`. Đây là trạng thái hấp thụ của một quá trình dừng tưởng tượng, không phải Quá nhiệt.
- **Hình:** thêm cạnh hàng xác suất nhãn "$1+\gamma+\gamma^2+\cdots$ = tổng cột" (≤ 5 âm tiết, không tính). Nghĩa của nhãn: số phần thưởng nhận được trung bình bằng tổng cột của `-04`. Nhãn này là trực giác của chặn (b): mỗi bước nhận không quá $R_{\max}$, trung bình chạy "tổng cột" bước.
- **Mặt trang đề xuất** (≈ 28/30, 4 ký hiệu nội dòng):
  - "Thưởng ở bước $k$ nhận được với xác suất $\tB{\gamma^k}$." (câu nối, thay "Trọng số còn đọc được như xác suất.")
  - "Trung bình tổng thưởng nhận được bằng lợi tức chiết khấu."
  - "Lái chậm mãi, $\tB\gamma=\tfrac12$: trung bình $1+\tfrac12+\tfrac14+\cdots=2$."
- Sửa xong, "(3) tổng cột" ở `-06` nối được với cả `-04` và `-05`. Chỗ chuyển `-05` → `-06` có lý do mà không cần thêm trang.

### `L02-4-06`: khép dòng trực quan, cho số 10 một nghĩa
- "**Trực quan.** Lái chậm mãi, mỗi bước như nhau: $G_0=1+\tfrac12G_1=1+\tfrac12\cdot2=2$."
  - "Mỗi bước như nhau" cho biết vì sao $G_1=G_0=2$.
  - Dấu "$=2$" khép vòng kiểm với `-02`.
  - Dòng còn một ký hiệu nội dòng thay vì hai.
- "**Ý nghĩa:** xe đua: $\lvert G_t\rvert\le\dfrac{\lvert\tA{-10}\rvert}{1-1/2}=20$." (fragment)
  - Viết $\lvert-10\rvert$ cho thấy $R_{\max}$ lấy từ phần thưởng quá nhiệt.
  - Bỏ được "tức 20".
- Ước tính 39/40, 3 ký hiệu nội dòng.

### `L02-4-07`: bỏ phần lặp giữa hình và bảng
- Đề xuất giữ nguyên ý của lần trước: ghi phép tính thẳng vào các ô $G_t$ ở hàng dưới của dải quỹ đạo, chẳng hạn ô $G_2$ ghi "$2+\tfrac12\cdot(-10)=-3$", rồi bỏ bảng dọc.
  - Các ô hiện dần từ phải sang trái như hiện nay.
  - Mỗi phép tính đứng ngay dưới mũi tên "×½ rồi +R" sinh ra nó.
- Nếu tác giả muốn giữ bảng, thì bỏ hàng $G$ của hình, chỉ giữ ô $G_4=0$ ở Q. Như vậy mỗi số chỉ xuất hiện một lần.
- Nên ghi vào storyboard lý do giữ hay bỏ đề xuất này.

### `L02-4-03`, `L02-4-04`, `L02-4-08`: tinh chỉnh
- `-03` đang ở đúng trần 30/30 và kể lại được đầy đủ, không nên thêm chữ.
- `-04` (tùy chọn): nhãn góc ghi "tổng tới ∞ = $\tfrac1{1-\gamma}$ = 10". Cách ghi này đưa công thức tổng cột lên hình trước khi (b) dùng tới nó.
- `-08`: tốt. Câu nối "Cùng cách lái, lợi tức là ngẫu nhiên." nay có nhánh nét đứt ở trang ngay trước làm cơ sở.

### Nhất quán trong `storyboard-mach.md`
- Các ô "trước/sau" trong mục "Lý do tồn tại" còn theo thứ tự cũ:
  - `-04` ghi "sau: mệnh đề", nay là `-05`;
  - `-05` ghi "trước: tính ngược; sau: câu hỏi", nay là `-04` và `-06`;
  - `-06` ghi "trước: trọng số", nay là cách đọc xác suất;
  - `-07` ghi "sau: cách hiểu xác suất", nay là câu hỏi;
  - `-08` ghi "trước: cách hiểu xác suất", nay là tính ngược.
- `-06` ghi "$R_{\max}=10$ trên mặt trang", nhưng mặt trang không có (xem góp ý `-06`).
- Ngoài mạch: `storyboard-chung.md` ghi "`#/6/13` (đề, `L02-6-12`)". Nếu `L02-6-00` ở `#/6/0` thì đề ở `#/6/12`. Nên kiểm lại chỉ số liên kết.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất trên giữ 9 trang và nằm trong trần. Còn một điểm để tác giả quyết:

1. **Vai trò của `L02-4-05`.** Nếu nhãn "số bước trung bình = tổng cột" được thêm vào, trang này thành trực giác cho chặn (b), và mạch không còn nhánh lẻ. Nếu tác giả chỉ muốn nó làm cầu sang "trung bình" của mạch 5, thì nên nói rõ trong storyboard. Khi đó điểm "chuyển thiếu lý do `-05` → `-06`" vẫn còn.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề, lý do và đường đi của mạch kể lại được từ mặt trang; riêng "hai cách lái" ở `-01` chưa có cách lái thứ hai cùng vô hạn, nên lý do "không so được" vẫn dựa vào ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: chiết khấu, trạng thái hấp thụ và tính ngược kể lại được từng bước kèm lý do; còn phải đoán mắt xích "thưởng bước $k$ đến với xác suất $\gamma^k$" ở `-05` và vì sao $G_1=2$ ở `-06`. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: hai lệch trình tự lớn của bản trước đã hết; còn bảng `-01` lộ cách chữa cùng lúc với vấn đề, và chỗ chuyển `-05` → `-06` thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: các quá trình chính đều được vẽ và hình `-04` đã khớp số, nhưng ô "Q" ở `-05` dễ làm hiểu dừng là quá nhiệt, và hình với bảng ở `-07` vẫn lặp nhau. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số và mọi số hạng có nhãn; chỉ số 10 trong dòng thay số của (b) chưa có nghĩa trên trang ($R_{\max}=\lvert-10\rvert$). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định nghĩa, (a), (b) đều có trực giác và dòng chứng minh trong display; trực giác của (a) chưa khép vòng, và khẳng định "trung bình = lợi tức" ở `-05` thiếu một dòng lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính ngược gắn với (a), điểm khởi đầu gắn với $G_T=0$ ở `-03`, phần kiểm lại gắn với định nghĩa và (b); góp ý còn lại chỉ là tinh chỉnh. |
