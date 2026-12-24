# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 16 trang (L03-6-00, L03-6-01, L03-6-13, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-10, L03-6-11, L03-6-12, L03-5-06, L03-4-06, L03-6-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Phương trình Bellman tối ưu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-6-13). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard mạch 6, nhận xét lần trước, phần chung và mục 5–6 của ghi chú, và đã tính lại các số của xe đua, của chi phí 13 và của MDP trái–phải. Báo cáo đầy đủ ở dưới.

# Nhận xét bản sửa: storyboard mạch 6 "Phương trình Bellman tối ưu" (Bài 03)

**Tóm lại.** Hai lỗi trình tự lớn của lần trước đã được sửa.
- Ví dụ có số `L03-6-03` nay đứng trước định nghĩa và định lý.
- Bài tổng hợp 03.14 nay nằm ở cuối mạch 6 (`L03-6-12`, `L03-6-13`).

Hệ quả cho $q_*$ (`L03-6-07`) đã có công thức $q_*=\sum p[r+\gamma v_*]$ và đủ giả thiết. $\gamma$ trong bảng đã được tô màu. Mọi số đều đúng: bốn ô của bảng, $(15{,}5;14{,}5)$, $(-\tfrac{67}3;-23)$, $-\tfrac{70}3$, $\tfrac1{1-\gamma^2}$ và $\tfrac{2\gamma}{1-\gamma^2}$, $1-2\gamma$.

Sinh viên vẫn chưa tự kể lại được năm chỗ:
- $u$ đo gì, và vì sao dòng (2) đúng (`L03-6-06`);
- vì sao $q_*$, vốn định nghĩa là cận trên đúng, lại bằng biểu thức trong dấu cực đại (`L03-6-07`);
- kết luận ở `L03-6-08` dựa vào hai giả thiết nào của định lý;
- vì sao "phi tuyến" làm `GIẢI-TUYẾN-TÍNH` không dùng được (`L03-6-09`);
- con số $-\tfrac{67}3$ ở `L03-6-10` lấy từ đâu.

Hai hình đề xuất lần trước (hình vuông được chứng nhận, đường bao gãy) chưa có.

## Kể lại như sinh viên

*(Chỉ dùng mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ

Mạch trước so được bốn chính sách tất định, và $\pi_1$ lớn nhất ở cả Mát và Nóng (bốn góc của hình ở `L03-6-01`). Nhưng mỗi điểm của hình vuông là một chính sách, tức có vô số chính sách, mà liệt kê chỉ chạm bốn góc. Vậy cần một cách so $\pi_1$ với cả hình vuông.

Mạch đổi tầng hành động của phương trình Bellman từ trung bình sang cực đại. Nó thử ứng viên $v_{\pi_1}$, định nghĩa chính sách tham lam và phát biểu định lý chứng nhận. Từ đó mạch kết luận $\pi_1$ tối ưu trên mọi chính sách, đọc chính sách từ $q_*$, nêu giới hạn, rồi luyện cả hai phương trình trên MDP trái–phải.

- **Không rút ra được từ trang chiếu (`L03-6-01` → `L03-6-03`):** cách mạch sẽ giải bài toán, tức tìm một *phép kiểm* thay cho việc giải từng hệ, chỉ hiện ra ở `L03-6-05`.
  - Ở `L03-6-02` và `L03-6-03`, sinh viên tính cực đại và thấy nó bằng $v$ mà không biết "bằng" ấy dùng để làm gì.
  - Chữ "ứng viên" ở `L03-6-03` không nói là ứng viên cho việc gì.

### 2. Các phương pháp

**(A) Phương trình Bellman tối ưu (`L03-6-02`)**
- *Ý tưởng:* nếu từ bước sau tác tử đã hành động tối ưu, thì ở bước đầu chỉ cần chọn hành động cho số lớn nhất (dòng "Trực quan.").
- *Làm gì:* ở mỗi trạng thái, với mỗi hành động, lấy trung bình theo phản hồi của "thưởng cộng giá trị kế đã chiết khấu", rồi chọn số lớn nhất.
- *Vì sao giải được vấn đề:* chú giải (1) ghi "thay $\pi$", nên phương trình không còn chính sách nào.
- *Khác trước:* hình hai sơ đồ chỉ khác nhau ở tầng hành động: trung bình theo $\pi$ đổi thành cực đại theo $a$.
- **Không rút ra được (`L03-6-02`):** vì sao tầng phản hồi *vẫn* là trung bình. Chú giải (2) nói "vẫn trung bình" mà không nói lý do: môi trường chọn phản hồi, tác tử không chọn được.

**(B) Phép kiểm một ứng viên (`L03-6-03`)**
- *Các bước:*
  1. Lấy ứng viên $v_{\pi_1}$.
  2. Dùng `TÍNH-Q` cho bốn cặp trạng thái–hành động.
  3. Ở mỗi trạng thái, lấy số lớn nhất và so với $v$: Mát $3{,}5=3{,}5$, Nóng $2{,}5=2{,}5$.
  4. Ghi lại hành động đạt cực đại: nhanh ở Mát, chậm ở Nóng.
- Sinh viên kể lại được các bước này.
- **Không rút ra được (`L03-6-03`):** trang không chốt "ứng viên thỏa phương trình". Trong bảng, $\tfrac12$ nào là $\gamma$ và $\tfrac12$ nào là xác suất chỉ phân biệt được bằng màu, vì đầu cột vẫn ghi "phép tính".

**(C) Chính sách tham lam (`L03-6-04`)**
- Chỉ chọn hành động đạt cực đại. Nếu có $q$ thì chỉ cần so các số $q(s,\cdot)$, không cần hàm động lực. Kể lại được.

**(D) Định lý chứng nhận (`L03-6-05`, `L03-6-06`)**
- *Phát biểu:* nếu $v$ thỏa phương trình tối ưu và $\pi$ tham lam theo $v$, thì giá trị của $\pi$ bằng $v$, không chính sách nào vượt $v$, và $v=v_*$. Kết luận áp cho mọi chính sách, kể cả ngẫu nhiên. Sự tồn tại nghiệm chỉ dẫn nguồn.
- *Vì sao đúng, theo những gì trang có:*
  - dòng (1): tham lam, nên $v$ thỏa hệ của $\pi$, và hệ có nghiệm duy nhất;
  - dòng (2): trung bình không vượt cực đại;
  - dòng (3): trừ phương trình của $\pi'$;
  - dòng (4): chuỗi Neumann; lời giải câu hỏi cho biết điều này cần mọi $P_{\pi'}^k$ không âm.
- **Không rút ra được (`L03-6-06`):**
  - vì sao $(r_\pi+\gamma P_\pi v)(s)=v(s)$ khi $\pi$ tham lam: cần ý "trung bình của các số bằng nhau thì bằng cực đại";
  - vì sao hàng $s$ của $r_{\pi'}+\gamma P_{\pi'}v$ là trung bình theo $\pi'$ của bốn số trong bảng;
  - $u$ đo gì. Chú giải chỉ nói cách lập $u$, không nói nghĩa: $u$ là phần dư của $v$ trong hệ của $\pi'$;
  - dòng nào cho (a), dòng nào cho (b), và vì sao (a), (b) cho (c).

**(E) Đọc chính sách từ $q_*$ (`L03-6-07`, `L03-6-08`)**
- Ở mỗi hàng của bảng $q_*$, chọn ô lớn nhất: nhanh ở Mát, chậm ở Nóng, đúng là $\pi_1$.
- **Không rút ra được (`L03-6-07`):** vì sao $q_*$ (cận trên đúng ở mạch 5) bằng vế phải của dòng đầu. "Ý tưởng chứng minh." chỉ giải thích dạng đệ quy, tức bước dễ.
- **Không rút ra được (`L03-6-08`):** "Kết luận:" không nêu căn cứ: ứng viên đã thỏa phương trình ở `L03-6-03` và $\pi_1$ tham lam theo nó. Bảng ghi $q_*$ đứng *trước* dòng khẳng định $v_*=(3{,}5;2{,}5)$, nên lúc đọc bảng, sinh viên chưa biết vì sao các số ấy là $q_*$.

**(F) Giải trực tiếp, nêu như giới hạn (`L03-6-09`)**
- Kể lại được ba ý: có $\lvert\mathcal A\rvert^n$ chính sách tất định, mỗi lần giải tốn khoảng $\tfrac23n^3$ phép tính và cần $p$, backgammon có khoảng $10^{20}$ trạng thái.
- **Không rút ra được (`L03-6-09`):**
  - vì sao cực đại phá tính tuyến tính, và vì sao điều đó làm `GIẢI-TUYẾN-TÍNH` không dùng được;
  - vì sao chỉ cần liệt kê chính sách *tất định*. Mặt trang không nói mỗi cách chọn nhánh của cực đại ứng với một chính sách tất định.

**(G) Bài tổng hợp (`L03-6-12`, `L03-6-13`)**
- *Các bước:*
  1. Giải phương trình Bellman tại gốc cho hai chính sách (qua hai bước nên có $\gamma^2$).
  2. Lập bảng theo ba giá trị của $\gamma$.
  3. Kiểm phương trình tối ưu tại gốc: hiệu hai giá trị hành động là $1-2\gamma$.
  4. Kết luận: tối ưu đổi tại $\gamma=\tfrac12$.
- Kể lại được, *nếu* hình `left-right-mdp.svg` ghi phần thưởng trên cạnh. Mặt trang của đề chỉ ghi "(hình)", và storyboard không mô tả hình.
- **Không rút ra được (`L03-6-12`):** các phần thưởng $+1$, $0$, $0$, $+2$ nằm ở cạnh nào.

**(H) Câu hỏi chi phí 13 (`L03-6-10`)**
- Kể lại được phép so ở Nóng: $-\tfrac{70}3<-23$.
- **Không rút ra được (`L03-6-10`):**
  - $(-\tfrac{67}3;-23)$ lấy từ đâu: đó là giá trị của luôn nhanh sau khi trừ chi phí;
  - ở Mát hành động nào đạt cực đại;
  - nên chính sách nào tối ưu. Câu chuyện của mạch nói "đổi thành luôn nhanh", nhưng mặt trang không nói.

### 3. Các công thức chính

- **Phương trình tối ưu (`L03-6-02`):**
  - $v_*(s)$: giá trị tối ưu ở $s$;
  - (1) $\max_a$: chọn hành động tốt nhất, thay cho $\pi$;
  - (2) $p(s',r\mid s,a)$: trung bình theo phản hồi;
  - $r$ và $\gamma v_*(s')$ không có nhãn, chỉ nhận ra nhờ màu và nhờ dòng thay số: $\tA1$ là thưởng, $\tB{\tfrac12}$ là $\gamma$, $\tfrac12(3{,}5+2{,}5)$ là trung bình giá trị kế.
  - Kể lại được, nhưng $r$ và $\gamma v_*$ chỉ phân biệt bằng màu.
- **arg max (`L03-6-04`):** tập hành động cho số lớn nhất. Nối được với "đạt tại nhanh/chậm" ở `L03-6-03`.
- **Định lý (`L03-6-05`):** đọc được (a), (b), (c). "Kể cả ngẫu nhiên" nối đúng về `L03-6-01`.
- **Bốn dòng chứng minh (`L03-6-06`):**
  - (1) kể lại được một phần;
  - (2) kể được "trung bình ≤ cực đại", nhưng không thấy vế trái là trung bình *của bốn số trong bảng*;
  - (3) **không rút ra được** nghĩa của $u$;
  - (4) kể lại được nhờ lời giải câu hỏi.
- **Hệ quả $q_*$ (`L03-6-07`):** dòng đầu là đúng biểu thức trong dấu cực đại, cùng biểu thức với bảng `L03-6-03`. $v_*=\max_a q_*$ đọc được. Ở dòng đệ quy, $\max_{a'}q_*(s',a')$ đóng vai $v_*(s')$. Kể lại được. Lý do của dòng đầu thì không (xem (E)).
- **Giới hạn (`L03-6-09`):** $\lvert\mathcal A\rvert^n$ và $\tfrac23n^3$ đọc được.
- **Chi phí 13 (`L03-6-10`):** $-12$ là thưởng $1-13$, $\tfrac12$ ngoài ngoặc là $\gamma$ (nhưng không tô $\tB$), trong ngoặc là trung bình giá trị kế. Ứng viên **không rút ra được**.
- **Lời giải 03.14 (`L03-6-13`):** $\tA1$ là thưởng bước đầu, $\tB{\gamma^2}$ là chiết khấu sau hai bước quay về gốc. Ở hiển thị thứ hai, $\gamma^2v(\mathrm g)$ triệt tiêu, nên chỉ còn dấu của $1-2\gamma$. Kể lại được, dù trang không chỉ ra phép triệt tiêu.

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Hiện trạng | Đánh giá |
|---|---|---|
| Ví dụ có số trước phát biểu | `L03-6-03` (bảng bốn ô) đứng sau phương trình, trước định nghĩa tham lam | **Đã làm, tốt.** Trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra nay đúng |
| Chuyển 03.14 về cuối mạch 6 | `L03-6-12` (đề), `L03-6-13` (lời giải), câu nối ra trên mặt trang | **Đã làm, tốt.** Hiển thị thứ hai là phép kiểm phương trình tối ưu tại gốc, nên bài luyện đúng cả hai phương trình. Còn hai lỗi nhỏ: mục "Lý do" của `L03-6-13` vẫn ghi "câu nối ra … ở ghi chú diễn giả", mâu thuẫn với "Mặt trang"; liên kết "Trùng trang chiếu" `#/6/13`, `#/6/14` có vẻ lệch một (xem đề xuất `L03-6-12`) |
| `L03-6-02`: vế "bước đầu chọn cực đại", tầng phản hồi | Dòng "**Trực quan.** Bước sau tối ưu, bước đầu chọn cực đại."; chú giải (1) "thay $\pi$" | **Làm một phần.** Hai vế của lập luận đã có, nhãn đúng danh sách. Chú giải (2) vẫn chỉ "vẫn trung bình", thiếu lý do |
| `L03-6-02`: công thức kỳ vọng nhạt có dòng đổi được tô | Không làm; thay bằng dòng thay số tại Nóng | **Chấp nhận được:** trần hai công thức hiển thị, và hình hai sơ đồ đã mang phép so |
| Bảng ví dụ: tô $\gamma$, ghi "$=v(\mathrm M)$" | Đã tô $\tB{\tfrac12}$; hai dòng cực đại ghi "$=\tD v(\mathrm M)$", "$=\tD v(\mathrm N)$" | **Đã làm, tốt.** Đầu cột "thưởng + $\gamma$ · trung bình kế" chưa đổi, nên $\gamma$ và $p$ vẫn chỉ phân biệt bằng màu (NT25) |
| Bảng ví dụ: dòng "chọn đều ở Mát $3{,}125\le3{,}5$" | Không làm | **Chưa làm.** Đây là dòng thay số duy nhất có thể cho dòng (2) của chứng minh |
| `L03-6-04`: "tham lam theo $v_{\pi_1}$ là $\pi_1$" | Không làm; trang thêm dòng "Theo $q$ …" | Một phần: ý này ngầm ở `L03-6-03` ("đạt tại nhanh/chậm") nhưng không được nói ra |
| `L03-6-05`: "kể cả ngẫu nhiên" | Có | **Đã làm, tốt** |
| `L03-6-06`: $\Rightarrow$(a), $\Rightarrow$(b); nghĩa của $u$; câu hỏi | Chú giải (3) đổi thành "trừ phương trình của $\pi'$"; lời giải nay nêu lý do | **Làm một phần.** Lời giải tốt hơn. $u$ mới có cách lập, chưa có nghĩa; chưa nối dòng với (a), (b), (c) |
| `L03-6-07`: giả thiết $v_*$; công thức $q_*$ theo $v_*$; dòng lý do | Đủ cả ba | **Đã làm.** Nhưng dòng lý do chỉ giải thích dạng đệ quy, không giải thích dòng đầu |
| `L03-6-08`: hình vuông được chứng nhận; câu nối "theo định lý" | Không làm | **Chưa làm.** Câu hỏi của `L03-6-01` vẫn chỉ được trả lời bằng chữ |
| `L03-6-09`: hình đường bao gãy | Không làm; hàng "Phi tuyến" giữ nguyên | **Chưa làm** |
| `L03-6-10`: "ứng viên $v$" | Có | **Đã làm.** Hiển thị vẫn ghi $q_*$ trước khi kiểm xong; "Diễn giải:" chưa có |

## Kiểm trình tự NT-RL-14 và các yêu cầu

| Yêu cầu | Nơi | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | `L03-1-05` (chọn đều "?") | Đạt (theo phần chung) |
| Mở đầu: ví dụ chung xe đua | `L03-1-06` | Đạt |
| Mở đầu: ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt; đúng thứ tự bài toán → ví dụ → ứng dụng |
| Tính chất | mạch 2, 3 | Đạt |
| Thuật toán chính, vòng rút gọn | `L03-4-01` (một bước tính tay) → `L03-4-02`, `-03` (listing) → `L03-4-04` … `-06` (chạy tay hiện dần) → `L03-4-07` (Cài đặt) → `L03-4-08` (Hội tụ) | Đạt (theo bảng ánh xạ ở phần chung; lần này tôi không đọc từng trang của mạch 4) |
| Cải tiến | mạch 5, 6 | Đạt. Mạch 6 có đủ phần rút gọn: ý tưởng (`L03-6-02`), dòng đổi (chú giải (1) và hình), một bước tính tay (`L03-6-03`), đánh giá (`L03-6-09`) |
| Trình tự khái niệm ở mạch 6 | 01 vấn đề → 02 trực giác (kèm dòng thay số) → 03 ví dụ → 04–07 phát biểu → 08 vận dụng → 09 giới hạn → 10–13 kiểm tra | **Đạt**, không còn chỗ lệch |
| "Câu hỏi:" mỗi mạch | `L03-6-06` (tự giải thích), `L03-6-10` | Đạt |
| "Bài tập: …" cuối mạch, không lời giải | `L03-6-11` (03.8) | Đạt về hình thức; về nội dung xem đề xuất `L03-6-11` |
| Bài tổng hợp có lời giải, cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | **Đạt** |
| Ranh giới với Bài 02 | — | Đạt: MDP, lợi tức, $v_\pi$, $q_\pi$ không được định nghĩa lại; "Giả thiết chung" ở `L03-6-05`, `-07`, `-11`; sự tồn tại nghiệm chỉ dẫn nguồn ("**Lưu ý:** nghiệm tồn tại (Szepesvári, 2010)"); Hệ quả đã có giả thiết "$v_*$ thỏa phương trình tối ưu" |

## Đề xuất theo trang

Số âm tiết dưới đây là ước lượng; người viết đo lại bằng `deck_lint.py`.

**`L03-6-01`.** Đổi dòng hiện dần thành "Liệt kê chỉ chạm bốn góc; cần phép kiểm không giải từng hệ." (khoảng 14 âm tiết, trang khoảng 22/30). Trang khi đó báo trước *cách* giải: một phép kiểm, không giải từng hệ. Cụm "mỗi điểm là một chính sách" chuyển thành nhãn trục của hình.

**`L03-6-02`.**
- Chú giải: "(1) cực đại theo $a$, thay $\tC\pi$ · (2) môi trường chọn: vẫn trung bình". Đổi "theo hành động" thành "theo $a$" bớt 2 âm tiết, "môi trường chọn" thêm 1; trang khoảng 28/30, ba ký hiệu nội dòng.
- Hình `backup-mean-max.svg`: ghi nhãn lá "$r+\gamma v(s')$" ở cả hai sơ đồ (nhãn ≤ 5 âm tiết). Khi đó $r$ và $\gamma v_*(s')$ có nhãn chữ, đúng NT25.
- Viết "thử $\tD v=\tD{v_{\pi_1}}=(3{,}5;2{,}5)$" để sinh viên biết ứng viên lấy từ đâu (cùng số ký hiệu).

**`L03-6-03`.**
- Đầu cột "phép tính" đổi thành "thưởng + chiết khấu · trung bình kế" (toàn chữ, không thêm ký hiệu nội dòng).
- Thêm dòng hiện dần cuối: "Hai cực đại bằng ứng viên: ứng viên thỏa phương trình." (khoảng 11 âm tiết; trang khoảng 38/40). Dòng này chốt giả thiết thứ nhất của định lý ngay trên ví dụ.
- Hai hàng Nóng trùng dòng thay số ở `L03-6-02`. Có thể hiện chúng ngay, không hiện dần, để thời gian dồn cho hàng Mát.

**`L03-6-06`** (chỗ cần sửa trước nhất của phần chứng minh):
- Viết dòng (3) thành $u:=\tD v-\tA{r_{\pi'}}-\tB\gamma P_{\pi'}\tD v=(I-\tB\gamma P_{\pi'})(\tD v-\tD{v_{\pi'}})\ge0$. Hiển thị không tính âm tiết. Dòng này cho thấy $u$ là *phần dư* (thuật ngữ đã có ở `L03-4-01`) của $v$ trong hệ của $\pi'$, và $u\ge0$ chính là dòng (2).
- Ghi $\Rightarrow\text{(a)}$ cuối dòng (1), $\Rightarrow\text{(b)}$ cuối dòng (4), và thêm dòng năm "$\text{(a)},\text{(b)}\Rightarrow\tD v=\tD{v_*}$" trong cùng khối `aligned`.
- Chú giải: "(1) tham lam: trung bình bằng cực đại · (2) $\tC{\pi'}$ chỉ lấy trung bình · (3) $u$: phần dư trong hệ của $\tC{\pi'}$ · (4) Neumann giữ dấu".
- Hiển thị thứ hai (hiện dần), là dòng (2) trên ví dụ, chọn đều ở Mát: $\tC{\tfrac12}\cdot2{,}75+\tC{\tfrac12}\cdot3{,}5=3{,}125\le3{,}5=\tD v(\mathrm M)$, kèm lời dẫn "Dòng (2), chọn đều ở Mát:". Hai số $2{,}75$ và $3{,}5$ là hai ô của bảng `L03-6-03`, nên sinh viên thấy vế trái là trung bình của các số trong cực đại.
- Số đếm khoảng 46: dưới trần 50 của luật, nhưng trên 40 của lint (xem Câu hỏi cho tác giả). Nếu phải giữ 40, đổi hộp câu hỏi và lời giải thành "**Lưu ý:** dòng (4) cần mọi $P_{\pi'}^k$ không âm." (khoảng 9 âm tiết, bớt khoảng 8). Mạch vẫn còn "Câu hỏi:" ở `L03-6-10`.

**`L03-6-07`.**
- Đổi "Ý tưởng chứng minh." thành: "Dòng đầu: giá trị hành động của tham lam theo $\tD{v_*}$, lớn nhất trong $\Pi$. Thế dòng hai vào dòng đầu."
- Để giữ trần 40 và bốn ký hiệu: bỏ "với mọi cặp $(s,a)$" (hiển thị đã có $(s,a)$), và bỏ dòng "Tham lam theo $q_*$ … không cần $p$". Ý này đã có ở `L03-6-04` ("Theo $\tD q$ … không cần hàm động lực") và được làm ở `L03-6-08`. Trang khoảng 36/40, ba ký hiệu nội dòng.

**`L03-6-08`** (đóng câu hỏi của `L03-6-01`):
- Thứ tự mới:
  1. "**Kết luận:** $\tC{\pi_1}$ tham lam theo ứng viên đã thỏa phương trình, nên tối ưu trên mọi chính sách.";
  2. bảng $q_*$, có cùng số với `L03-6-03` (nay đọc được là $q_*$ vì ứng viên đã là $v_*$);
  3. dòng $\gamma=0{,}9$.
- Thêm hình `policy-square-certified.svg`, cùng trục với `L03-6-01`:
  - cả hình vuông tô nhạt một màu;
  - góc $(1,0)$ đánh dấu sao, nhãn "$\pi_1$: $(3{,}5;2{,}5)$";
  - ba góc kia giữ giá trị như ở `L03-6-01`;
  - tâm ghi "chọn đều", có mũi tên nhãn "≤ $\pi_1$".
  - Không ghi giá trị của chọn đều; ghi chú để nó làm câu tự kiểm tra 3.
- $v_*=(3{,}5;2{,}5)$ chuyển vào nhãn hình. Bỏ câu nối "Đọc chính sách: ô lớn nhất mỗi hàng." vì tiêu đề đã nêu.
- Trang có hình, trần 30; ước lượng khoảng 28; tối đa bốn ký hiệu nội dòng.

**`L03-6-09`.**
- Thay hàng "Phi tuyến" bằng hình `bellman-max-kink.svg`:
  - trục ngang là $v(\mathrm M)$ từ 0 đến 8, giữ $v(\mathrm N)=2{,}5$;
  - đường "chậm" $1+\tfrac12x$ và đường "nhanh" $2{,}625+\tfrac14x$;
  - đường bao trên tô đậm, gãy tại $x=6{,}5$;
  - đường $y=x$ cắt đường bao tại $x=3{,}5$; tại đó hai đường cao $2{,}75$ và $3{,}5$, đúng hai ô của bảng;
  - nhãn: "chậm", "nhanh", "nghiệm 3,5", "gãy 6,5".
- Đổi ô "Số chính sách" thành "mỗi nhánh một hệ: $\lvert\mathcal A\rvert^n$; xe đua $4$". Ô này nối hình gãy với phép liệt kê: mỗi cách chọn nhánh là một hệ tuyến tính, tức một chính sách tất định.
- Đổi câu nối thành "`GIẢI-TUYẾN-TÍNH` không áp được; định lý chỉ kiểm." hoặc tương tự (≤ 8 chữ), để giới hạn gắn với thuật toán của mạch 4.
- Trang có hình, trần 30; ước lượng khoảng 27.

**`L03-6-10`.**
- Câu nối: "Chi phí 13; ứng viên: giá trị luôn nhanh." (8 chữ). Câu này cho biết $-\tfrac{67}3$ lấy từ đâu.
- Thêm dòng hiện dần cuối: "Ở Mát cũng đạt tại nhanh: luôn nhanh tối ưu." (khoảng 10 âm tiết, trang khoảng 36/40).
- Tô $\tB{\tfrac12}$ cho $\gamma$ trong hiển thị. Ghi vế trái là $\tD q(\mathrm N,\mathrm{ch})$, không phải $q_*$, cho tới khi kiểm xong.
- Nếu còn chỗ: "**Diễn giải:** vào Quá nhiệt kết thúc lượt, thôi chịu phí."

**`L03-6-11`.** Mục 1 của đề ("Viết $v_*$ theo $q_*$, rồi $q_*$ theo $v_*$ và hàm động lực") đang trùng nguyên văn hiển thị thứ nhất của `L03-6-07`, nên bài tập chỉ còn là chép lại. Trong 03.8, nên nêu câu chưa có trên mặt trang, chẳng hạn viết $q_*$ theo $r(s,a)$ và $p(s'\mid s,a)$ ("Dạng khác:"), và giữ mục 2. Nếu tác giả muốn đổi bài, xem Câu hỏi cho tác giả.

**`L03-6-12`.**
- Mô tả hình `left-right-mdp.svg`:
  - ba nút: gốc ở giữa, "trái" và "phải" hai bên;
  - cạnh gốc → trái ghi $+1$, trái → gốc ghi $0$, gốc → phải ghi $0$, phải → gốc ghi $+2$;
  - hai cạnh ra từ gốc ghi tên hành động "trái" và "phải";
  - không có trạng thái kết thúc.
- Kiểm lại liên kết "Trùng trang chiếu". Nếu `L03-6-00` là `#/6`, tức `#/6/0`, thì `L03-6-12` là `#/6/12` và `L03-6-13` là `#/6/13`, không phải `#/6/13` và `#/6/14`.

**`L03-6-13`.**
- Trong hiển thị thứ nhất, viết $\tA1+\tB\gamma\cdot\tA0+\tB{\gamma^2}\tD{v_{\mathrm{trai}}}$ và $\tA0+\tB\gamma\cdot\tA2+\tB{\gamma^2}\tD{v_{\mathrm{phai}}}$, để thấy hai bước. Hiển thị không tính âm tiết.
- Trong hiển thị thứ hai, tô cùng một màu nhấn hai số hạng $\tB{\gamma^2}\tD v(\mathrm g)$ để thấy chúng triệt tiêu.
- Có thể đổi "Kết luận:" thành "trái khi $\gamma<\tfrac12$, phải khi $\gamma>\tfrac12$" (cùng cỡ).
- Sửa mục "Lý do" cho khớp: câu nối ra đang ở trên mặt trang, không ở ghi chú diễn giả.

## Điểm trừ

1. **Ý đồ của mạch (`L03-6-01`–`L03-6-03`):** mặt trang không báo trước rằng mạch tìm một phép kiểm thay cho việc giải từng hệ; "ứng viên" không rõ ứng viên cho việc gì. Sửa: dòng mới ở `L03-6-01`, dòng chốt ở `L03-6-03`.
2. **Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh (`L03-6-06`):** nghĩa của $u$, việc dòng (2) là trung bình của các số trong bảng, và chỗ nối dòng với (a)/(b)/(c) chỉ có công thức. Sửa như đề xuất ở trên.
3. **Cân bằng trực giác–chứng minh (`L03-6-07`):** "Ý tưởng chứng minh." chỉ cho bước dễ (thế vào), thiếu lý do của dòng đầu.
4. **Mạch dẫn dắt (`L03-6-08`):** "Kết luận:" không dẫn hai giả thiết đã kiểm; bảng $q_*$ đứng trước khẳng định $v_*$. Sửa bằng thứ tự mới.
5. **Mạch dẫn dắt (`L03-6-11`):** mục 1 của bài tập trùng nguyên văn `L03-6-07`, nên trang không thêm được bước nào.
6. **Trực quan hóa (`L03-6-08`, `L03-6-09`):** việc chứng nhận phủ cả hình vuông và việc cực đại phá tính tuyến tính vẫn chỉ có chữ. Hình đề bài tổng hợp (`L03-6-12`) chưa được đặc tả.
7. **Liên kết ví dụ–toán (`L03-6-03`, `L03-6-10`):** $\gamma$ và $p$ trong bảng chỉ phân biệt bằng màu (NT25); $-\tfrac{67}3$ không có đường tính, và phép kiểm ở Mát bị thiếu.
8. **Từ lý thuyết đến thuật toán (`L03-6-09`):** giới hạn "phi tuyến" chưa gắn với `GIẢI-TUYẾN-TÍNH`, và chưa nói mỗi nhánh của cực đại là một hệ của một chính sách tất định.
9. **Nhỏ (`L03-6-12`, `L03-6-13`):** liên kết `#/6/13`, `#/6/14` có vẻ lệch một; mục "Lý do" của `L03-6-13` mâu thuẫn với "Mặt trang".

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba điểm cần tác giả quyết định:
- **Trần của `L03-6-06`.** Luật cho trang "Ý tưởng chứng minh: …" không hình trần 50, nhưng storyboard ghi lint chỉ cho 40 và tự giữ ≤ 40. Bản sửa đề xuất cần khoảng 46. Tác giả có sửa `deck_lint.py` cho khớp luật không, hay giữ 40 và đổi hộp câu hỏi thành "Lưu ý:" như phương án dự phòng?
- **Trần của `L03-6-12`.** Trang "Bài tập: …" có hình nhưng không có lời giải: trần là 60 (trang bài tập) hay 30 (trang có hình)? Quyết định đã chốt chỉ giữ trần 60 khi có hình cho trang "So sánh …", "Tổng kết: …", "Bảng …". Trang đang ở 41.
- **Bài `L03-6-11`.** Storyboard dẫn "tin của điều phối viên" đặt 03.8 ở mạch 6, nhưng tin này không có trong danh sách NT-RL-17. Giữ 03.8 và sửa câu hỏi cho khỏi trùng `L03-6-07`, hay đổi sang bài khác của `exercises.md` (ví dụ 03.12, tức S&B 3.29)?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: `L03-6-01` cho thấy rõ vì sao cần, nhưng cách giải (một phép kiểm thay việc giải từng hệ) chỉ hiện ra ở `L03-6-05`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: phép kiểm ứng viên kể được bằng lời và nói được vì sao đúng, nhưng bước then chốt ($u$, dòng (2)) ở `L03-6-06` chỉ có công thức. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự nay đúng hoàn toàn, bài tổng hợp đã về cuối mạch, còn chỗ chuyển thiếu căn cứ ở `L03-6-08` và bài tập trùng nội dung ở `L03-6-11`. |
| Trực quan hóa | 8 | Mốc 8: hình vuông và hai sơ đồ mang ý chính, nhưng việc chứng nhận phủ cả miền (`L03-6-08`) và tính phi tuyến (`L03-6-09`) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi công thức chính có dòng thay số, $\gamma$ đã tô màu, $q_*$ có công thức; còn $\gamma$/$p$ chỉ phân biệt bằng màu ở `L03-6-03` và ứng viên ở `L03-6-10` không có đường tính. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có trực giác, ví dụ và bốn dòng chứng minh, nhưng hệ quả `L03-6-07` chỉ có lý do cho bước dễ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi bước của phép kiểm gắn với một giả thiết của định lý và bài tổng hợp dùng cả hai phương trình; còn giới hạn "phi tuyến" chưa gắn với `GIẢI-TUYẾN-TÍNH`. |
