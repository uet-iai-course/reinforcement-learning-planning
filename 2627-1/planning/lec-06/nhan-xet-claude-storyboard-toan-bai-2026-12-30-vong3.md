# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 67 trang (L06-2-21, L06-3-12, L06-4-14, L06-4-15, L06-4-17, L06-1-11, L06-5-04, L06-1-03, L06-1-07, L06-1-08, L06-1-09, L06-2-01, L06-2-02, L06-2-03, L06-2-09, L06-2-20, L06-2-10, L06-2-15, L06-3-02, L06-3-06, L06-3-11, L06-4-04, L06-4-08, L06-4-01, L06-4-03, L06-4-10, L06-2-16, L06-2-19, L06-3-07, L06-3-10, L06-4-09, L06-2-04, L06-2-05, L06-2-06, L06-2-13, L06-2-14, L06-3-05, L06-4-07, L06-4-13, L06-2-17, L06-3-08, L06-1-02, L06-1-04, L06-5-01, L06-5-02, L06-5-03, L06-2-11, L06-3-04, L06-4-11, L06-1-05, L06-1-06, L06-1-10, L06-3-01, L06-3-03, L06-4-02, L06-4-05, L06-2-12, L06-4-06, L06-4-12, L06-2-08, L06-2-18, L06-3-09, L06-1-01, L06-2-00, L06-3-00, L06-4-00, L06-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 06, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với một bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 05 để lại: dự đoán chỉ đánh giá một chính sách cố định; cải thiện tham lam theo $v$ cần biết hàm động lực $p$;
- bài toán: tìm chính sách tối ưu $\pi_*$ khi không biết mô hình, chỉ từ tương tác (điều khiển phi mô hình);
- ví dụ chung là xe đua, $\gamma=\tfrac12$, hai lượt của Bài 05;
- ứng dụng thực tế có nguồn.

Phần lõi:
- **Thuật toán chính:** điều khiển Monte Carlo với chính sách ε-tham lam, đi vòng đủ các bước 4–8: tính chất (cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm) → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá (điểm dừng với ε cố định, GLIE, chi phí).
- **Các cải tiến:** Sarsa và Q-learning, đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng lượt → kết quả và đánh giá.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, ví dụ tham lam là ε-tham lam với ε = 0, học theo chính sách là trường hợp $b=\pi$ của học khác chính sách;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới với Bài 02–05:
- Chỉ nhắc lại $q_\pi$, $q_*$, phương trình Bellman tối ưu, cải thiện chính sách, GPI, Monte Carlo lần ghé đầu, TD(0), bước học; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: điều kiện hội tụ của Sarsa (GLIE, Robbins–Monro, mọi cặp được thử vô hạn lần) và của Q-learning; điều khiển Monte Carlo dưới GLIE không có định lý tổng quát.
- Không khẳng định "Q-learning tốt hơn Sarsa" khi không kèm điều kiện. Với ε cố định đủ lớn, Sarsa học đường an toàn, Q-learning học đường tối ưu nhưng hành vi khi học kém hơn; với ε nhỏ thì hai bên cùng chọn.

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
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20–30, trần 40 (NT-RL-20, tác giả nới trần 2026-12-27); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 80 (NT-RL-20, theo `deck_lint.py`); trung vị deck ≤ 35; số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 80 khi có hình (NT-RL-20); nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-4-14). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 06: Điều khiển phi mô hình (bản sau chỉnh sửa vòng 2)

Phạm vi: `storyboard-chung.md` (câu hỏi trung tâm, khung, bảng mạch) và `storyboard-cac-mach.md` (mặt trang và hình dự kiến của 72 trang). Tôi đối chiếu với `nhan-xet-truoc.md` và kiểm các khẳng định then chốt trên `ghi-chu.md`: Định nghĩa 06.11 và 06.20, Nhận xét 06.16, 06.19, 06.25, 06.26, Định lý 06.18 và 06.24, Ví dụ 06.12 và 06.15, Bài tập 06.6.

Tôi tính lại các số sau, và tất cả khớp ghi chú:
- bảng $V$ của TD(0) ($\tfrac{93}{128}$, $-\tfrac{117}{16}$) và ba giá trị $Q_V$ ở `L06-1-07`;
- $q_{\pi_{\mathrm{deu}}}$ và ba vòng lặp ε-mềm ở `L06-2-09`;
- hai lượt Monte Carlo, Sarsa và Q-learning;
- cả bốn phương án của `L06-3-11`;
- $\tfrac{73}{32}$ và $\tfrac{105}{64}$;
- hai điểm dừng khi $\varepsilon=\tfrac23$.

---

## 1. Kể lại như sinh viên

*Chỉ dùng mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của bài

Bài 05 cho em cách đánh giá một chính sách cố định bằng Monte Carlo hay TD mà không cần $p$ (`L06-1-02`). Muốn cải thiện chính sách thì phép chọn tham lam theo bảng $V$ lại cần $p$. Trên cây một bước, cùng một bảng $V$, đổi một xác suất chuyển là quyết định ở Mát đổi từ chậm sang nhanh (`L06-1-07`). Bài này tìm một chính sách có giá trị gần $v_*$ chỉ từ các lượt (`L06-1-05`).

Mạch mở đầu cho em hai nhu cầu:
- một bảng số theo cặp trạng thái–hành động, để chọn hành động mà không đọc $p$;
- thăm dò, vì luôn chọn ô lớn nhất thì kẹt ở giá trị 2 thay vì $\tfrac72$ (`L06-1-09`). Một bước thưởng cũng không đủ, vì cùng thưởng 2 mà hai lần lái nhanh có lợi tức $\tfrac74$ và $-3$.

Sau đó bài đi qua ba thuật toán: Monte Carlo (học sau mỗi lượt), Sarsa (học sau mỗi chuyển), Q-learning (tách chính sách sinh dữ liệu khỏi chính sách được đánh giá).

Chỗ vướng nhỏ ở `L06-1-05`: dòng "**Đầu vào:** các lượt; đổi chính sách, không có $p$." không có chủ ngữ. Em đoán ai đổi chính sách là tác tử.

### 1.2 Các phương pháp và thuật toán

**Tham lam thuần, mốc thô (`L06-1-08`, `L06-1-09`).**
- *Ý tưởng:* ghi thưởng trung bình của mỗi hành động, luôn chọn ô lớn nhất.
- *Cách chạy:* lần đầu chọn chậm, ô chậm thành 1 và từ đó luôn lớn hơn ô nhanh. Lái nhanh không bao giờ được thử.
- *Kết quả:* lặp chậm mãi, giá trị $2<\tfrac72$.

**Cải thiện theo giá trị hành động, ε-tham lam, ε-mềm (`L06-2-01`–`L06-2-09`, `L06-2-18`).**
- *Ý tưởng:* chọn theo một hàng của $q_\pi$ thì không cần $p$. Giữ một phần $\varepsilon$ chia đều cho mọi hành động, dồn phần còn lại cho hành động tốt nhất.
- *Cách chạy:* đánh giá đúng chính sách hiện tại. Ở mỗi trạng thái, mỗi hành động nhận $\varepsilon/m$, và tâm nhận thêm $1-\varepsilon$. Lặp đến khi tâm không đổi.
- *Vì sao không giảm giá trị:* `L06-2-08` tách $\pi$ thành phần chọn đều cộng phần còn lại. Trung bình theo phần còn lại không vượt cực đại.
- *Vì sao điểm dừng tốt nhất trong lớp ε-mềm:* `L06-2-18` nói phải coi thăm dò bắt buộc là một phần của môi trường. Chỗ hụt của vòng trước đã được lấp.

**Điều khiển Monte Carlo (`L06-2-10`–`L06-2-21`).**
- *Ý tưởng:* thay $q_\pi$ đúng bằng trung bình lợi tức ở lần ghé đầu của từng cặp, rồi cải thiện ε-tham lam sau mỗi lượt.
- *Cách chạy:*
  1. Sinh một lượt; mỗi bước gọi `CHỌN-ε-THAM-LAM` theo bảng đang giữ nguyên.
  2. Bỏ lượt bị cắt.
  3. Tính lợi tức từ mỗi thời điểm.
  4. Ở lần ghé đầu của mỗi cặp, tăng bộ đếm và kéo ô về lợi tức một bước $1/N$.
- *Trên xe đua:* lượt 1 cho hàng Mát $(0;\tfrac74)$. Lượt 2 có bước thăm dò ở Nóng nhận $-10$ và kéo (Mát, nhanh) xuống $-\tfrac58$. Lời giải `L06-2-20` nói tâm về chậm.
- *Chỗ phải đoán:* lời giải không nói trước lượt 2 tâm là nhanh, tức chính sách tối ưu. Em phải tự so với `L06-2-13` mới thấy đây là bước lùi. Câu nối "Mệnh đề cần $q_\pi$ đúng; tác tử chỉ có lợi tức mẫu" ở `L06-2-10` cho em lý do.

**Sarsa (`L06-3-01`–`L06-3-12`).**
- *Ý tưởng:* thay phần tương lai chưa thấy bằng giá trị trong bảng của cặp kế tiếp mà chính sách đã chọn. Nhờ vậy cập nhật được ngay sau mỗi chuyển, kể cả khi lượt không kết thúc. Dưới chính sách luôn chậm, ô (Mát, chậm) đi $0\to\tfrac12\to\tfrac78\to\dots\to2$ (`L06-3-06`).
- *Cách chạy:* chọn $A_0$; thực hiện; nếu chưa kết thúc thì chọn trước $A_{t+1}$; lập mục tiêu bằng thưởng cộng $\gamma$ nhân ô kế tiếp; sửa ô vừa dùng; thực hiện đúng $A_{t+1}$ đã chọn.
- *Hội tụ (`L06-3-08`):* GLIE đưa mục tiêu Sarsa về mục tiêu tối ưu; Robbins–Monro làm nhiễu tắt dần.
- **Không rút ra được từ trang chiếu (`L06-3-09`):** câu nối viết "giá trị của tâm $\pi_{\mathrm{ch}}$:", rồi $v=(\tfrac{32}{17};-\tfrac{48}{17})$. Nhưng `L06-1-09` vừa cho em $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$. Em không biết số nào là giá trị của $\pi_{\mathrm{ch}}$, và $v$ này cũng không có đường tính trên trang. Hệ phương trình chỉ hiện ở lời giải `L06-4-16`, cuối mạch sau.

**Q-learning (`L06-4-01`–`L06-4-17`).**
- *Ý tưởng:* hành vi $b$ vẫn thăm dò, còn mục tiêu đánh giá chính sách tham lam: đọc ô lớn nhất của hàng kế tiếp (`L06-4-04`, hình hai cách đọc hàng Nóng).
- *Cách chạy:* chọn $A_t$ ε-tham lam; thực hiện; lập mục tiêu bằng thưởng cộng $\gamma$ nhân cực đại hàng kế tiếp; sửa ô; chỉ sau đó mới chọn hành động kế tiếp, vì mục tiêu không cần nó.
- *Khác Sarsa:* hai bảng tách nhau từ $t=2$ của lượt 1 ($\tfrac{19}8$ so với $2$).
- **Không rút ra được từ trang chiếu (`L06-4-01`, `L06-4-09`):** vì sao không chỉ giảm $\varepsilon$ cho Sarsa, khi `L06-3-08` đã cho Sarsa với GLIE về $q_*$. Trang định lý của Q-learning chỉ ghi "độ phủ", không ghi "không cần GLIE" hay "kể cả khi $\varepsilon$ cố định". Phải so hai hàng "Hội tụ" ở `L06-4-12` em mới đoán ra.
- **Không rút ra được từ trang chiếu (`L06-4-02`):** em kể lại định nghĩa là "khác chính sách khi $b\ne\pi$, theo chính sách khi $b=\pi$", nghĩa là hai loại rời nhau. Từ trang này em không rút ra được rằng học theo chính sách là trường hợp riêng của học khác chính sách. Ở `L06-4-14`, Q-learning chọn hành động tham lam ($b=\pi$), và em không biết lúc đó nó còn là học khác chính sách không.
- *Cái giá (`L06-4-10`):* với $\varepsilon=\tfrac23$, hành vi của Q-learning tới Nóng thường hơn nên bị phạt nhiều hơn.
- **Không rút ra được từ trang chiếu (`L06-4-10`):** khi nào hai thuật toán như nhau. Dòng $\varepsilon=\tfrac12$ đã rời mặt trang, nên em chỉ còn chữ "không ít hơn" ở dòng khóa.
- *Chỗ phải đoán (`L06-4-08`):* câu "Chính sách học được đánh giá bằng chính sách tham lam, tắt thăm dò" làm em đọc "đánh giá" theo nghĩa ước lượng $v_\pi$. Bảng bên dưới lại nói về mục tiêu khi lượt kết thúc hay bị cắt.

**Sarsa kỳ vọng và khung chung (`L06-4-11`).** Ba thuật toán chỉ khác trọng số đặt lên hàng kế tiếp. Chính sách đích ε-tham lam cho Sarsa kỳ vọng, chính sách đích tham lam cho Q-learning, còn Sarsa lấy một mẫu của tổng với cùng kỳ vọng. Em kể lại được.

### 1.3 Các công thức chính

| Công thức (trang) | Em kể lại được | Chỗ hụt |
|---|---|---|
| $Q_V$ nhìn trước một bước (`L06-1-02`, `L06-1-07`) | thưởng ngay; $V$ ở lá; $p$ là trọng số của lá; $\gamma$ thu nhỏ tương lai. Ba dòng `aligned` cho đường tính $\tfrac{349}{256}$, $\tfrac{181}{512}$, $\tfrac{605}{256}$ | — (vòng trước hụt, nay đủ) |
| Cải thiện theo $q_\pi$ (`L06-2-01`) | cực đại của hàng ≥ trung bình theo $\pi$, mà trung bình đó là $v_\pi$; từ $\tfrac{24}{17}$ lên 2 | — |
| Bảng $Q$ (`L06-2-02`) | ô ghi $G_0$, $G_1$, $G_3$, nối về bảng lợi tức `L06-1-06` | — (đã lấp) |
| $\pi_\varepsilon$ (`L06-2-04`) | (1) sàn chọn đều; (2) phần khai thác chia trên tập tham lam; $\tfrac14+\tfrac12$ | — |
| $w(a)$ và bất đẳng thức (`L06-2-08`) | trừ sàn rồi chuẩn hóa; $w\ge0$ vì ε-mềm; $\pi_1$ cho $w<0$ | — |
| Cập nhật Monte Carlo (`L06-2-11`) | (1) ước lượng cũ; (2) $1/N$; (3) lợi tức có kỳ vọng $q_\pi$ vì chính sách cố định trong lượt | — |
| Tích GLIE (`L06-2-17`) | xác suất không bao giờ thử một hành động; bằng 0 vì $\sum\tfrac1{2n}=\infty$; với $1/n^2$, lái nhanh ở Nóng có thể không được thử lại | — |
| Robbins–Monro theo cặp (`L06-3-07`) | điều kiện của Bài 05 đếm theo cặp; hàng "Tác dụng" cho nghĩa hai tổng; hàng bài thực hành | hàng "$1/(t+1)$, cặp ở $t=2^n$" vẫn để em tự cộng $\sum 1/(2^n+1)$ |
| Mục tiêu Sarsa, $\delta_t$ (`L06-3-03`) | (1) thưởng; (2) ô kế tiếp do chính sách chọn, chiết khấu; (3) ước lượng cũ; $\tfrac32$ | — |
| $q$ ở điểm dừng (`L06-3-09`) | $q=$ thưởng $+\gamma\cdot$ kỳ vọng $v$ ở trạng thái sau | **$v$ không có đường tính và bị gọi là "giá trị của tâm $\pi_{\mathrm{ch}}$"**; hệ số $\tfrac14$ chỉ được giải nghĩa ở `L06-4-16` |
| Mục tiêu Q-learning (`L06-4-05`) | (2) giá trị kế tiếp theo chính sách tham lam; phân phối chuyển không phụ thuộc hành vi; $\tfrac{19}8$, $\tfrac{27}{16}$ | — |
| Khung chung (`L06-4-11`) | (1) trọng số của chính sách đích; $\tfrac{73}{32}$ | — |
| Hệ Bellman ở lời giải (`L06-4-16`) | $\tfrac23$, $\tfrac13$ là xác suất của chính sách; $\tfrac14=\gamma\cdot\tfrac12$ | — |

So với vòng trước, phần kể lại tiến thêm một bậc. Còn bốn chỗ "không rút ra được": `L06-3-09`, `L06-4-01`/`L06-4-09`, `L06-4-02`, `L06-4-10`. Cả bốn nằm ở nửa sau, quanh điểm dừng và học khác chính sách.

---

## 2. Đề xuất vòng trước đã được thực hiện đến đâu

| Đề xuất vòng trước (mục 5) | Trang | Đánh giá |
|---|---|---|
| A. Listing gọi `CHỌN-ε-THAM-LAM`, đầu thủ tục có ε | `L06-2-12` | **Tốt.** Chú thích dòng 2.1 và "dùng cho GLIE" gắn bộ đếm $N(s)$ với lịch thăm dò. |
| A. "chính sách cố định" ở `L06-1-02`; phi ví dụ "không phải $v_\pi$ cho trước" ở `L06-1-05` | `L06-1-02`, `L06-1-05` | **Tốt**, nhưng để bù chỗ, "Đầu vào:" thành cụm cụt (mục 5, H). |
| B. Nói ra sự đảo chiều sau lượt 2 | `L06-2-20` | **Một phần.** Có "Tâm về chậm", nhưng chưa nói tâm trước đó là nhanh (mục 5, I). |
| C. Trực giác cho Định lý 06.18 | `L06-3-08` | **Đạt**, theo cách khác: có dòng "Ý tưởng chứng minh." hai vế. Nhãn "$\varepsilon=0$: $q_*$" trên hình ngưỡng chưa làm. |
| D. Lý do "ε-mềm tốt nhất" | `L06-2-18` | **Tốt.** |
| E. Ô $Q$ ghi $G_0$, $G_1$, $G_3$; cột $A_{t+1}$ ở `L06-4-07` | `L06-2-02`, `L06-4-07` | **Tốt** ở `L06-2-02`. Ở `L06-4-07`, cột Sarsa có biểu thức thay cho cột $A_{t+1}$: **đạt**. |
| F. "Tại điểm dừng" ở dòng khóa; "thêm GLIE", "thêm độ phủ" | `L06-4-00`, `L06-5-02` | **Một phần.** Dòng khóa và cột "Bảo đảm" đã sửa. `L06-5-01`, `L06-5-02` (cột "Giới hạn") và `L06-5-04` vẫn thiếu "tại điểm dừng". |
| G. Đổi chỗ `L06-4-10`/`L06-4-11` | `L06-4-11` | **Một phần.** Không đổi chỗ, nhưng có câu nối "cùng bước $t=2$ của lượt 1". Đủ để người đọc biết vì sao đổi bối cảnh. |
| H. Hai kiểu tô ở `L06-4-07` | `L06-4-07` | **Làm, nhưng gắn sai một ô** (mục 5, E). |
| I. Cụm cụt ở các trang câu hỏi | `L06-2-20`, `L06-3-11`, `L06-4-13`, `L06-1-08` | **Tốt** ở ba trang đầu; bảng `Phương án | Mục tiêu đã dùng` ở `L06-3-11` rất tốt. `L06-1-08` chưa sửa. |
| J. "Độ phủ", "điểm dừng", DQN, "SARSA", Robbins–Monro với Bài 05 | nhiều trang | **Một phần.** Độ phủ, SARSA và quan hệ với Bài 05 đã làm. "Điểm dừng" chưa được gọi tên ở lần dùng đầu. DQN chưa được giải thích. |
| K. Nhãn ngoài danh sách | `L06-2-07`, `L06-2-09`, `L06-2-21`, `L06-2-01`, `L06-2-05`, `L06-4-03` | **Tốt**, đã sửa hết. |
| L. Mật độ ký hiệu nội dòng | 12 trang | Chưa đổi; để tác giả quyết. |
| M. Ô $1/n^2$ có hệ quả trên xe đua | `L06-2-17` | **Tốt.** |
| N. "Trực quan." của Sarsa kỳ vọng | `L06-4-11` | **Đạt** ("một mẫu của tổng, cùng kỳ vọng", đúng chữ Nhận xét 06.26). |
| O. Nhất quán của `storyboard-chung.md` | §1.3, §1.8, §1.11, §2 | **Một phần** (mục 5, K). |

**Hai thay đổi của vòng 2 làm bản này kém đi:**
1. `L06-4-02` đổi mục 3 thành "đánh giá $\pi$ từ dữ liệu của $b\ne\pi$". Định nghĩa 06.20 của ghi chú viết "với $b$ được phép khác $\pi$" và "học theo chính sách là trường hợp riêng $b=\pi$". Câu mới làm hỏng đúng quan hệ tổng quát–riêng mà tác giả yêu cầu.
2. Lượt mật độ chuyển dòng $\varepsilon=\tfrac12$ của `L06-4-10` và cụm "kể cả khi hành vi giữ $\varepsilon$ cố định" của `L06-4-09` sang ghi chú diễn giả. Mục "Số đếm" của `L06-4-09` ghi "'hành vi tùy ý' giữ trên mặt trang", nhưng mục "Mặt trang" không có chữ đó. Hai điều kiện mà đề bài đòi ("với ε nhỏ thì hai bên cùng chọn"; Q-learning về $q_*$ khi ε cố định) nay không còn trên trang mạch 4.

---

## 3. Mạch truyện của cả bài

Thứ tự năm mạch nên giữ nguyên. Mỗi mạch mở bằng một con số của thuật toán trước:
- `L06-1-09`: 2 so với $\tfrac72$;
- `L06-3-01`: Monte Carlo chỉ đổi bảng sau bước thứ tư; chính sách luôn chậm và cả $\pi_*$ không kết thúc lượt;
- `L06-4-01`: $\tfrac{33}{17}$ so với $\tfrac{30}{17}$.

Mạch 3 đóng lại con số mở mạch ở `L06-3-06`: dưới chính sách luôn chậm, Sarsa vẫn về 2.

| Mạch | Câu hỏi của mạch (đọc ra từ trang) | Đầu ra trên mặt trang | Nối sang mạch sau |
|---|---|---|---|
| 1. Mở đầu | Không biết $p$, chọn hành động và tìm chính sách tốt thế nào? | hai lượt; bảng $V$ không chọn được; mốc kẹt 2 so với $\tfrac72$; cần học lợi tức | hai nhu cầu: bảng theo cặp, thăm dò |
| 2. Monte Carlo | Ước lượng từng cặp từ lượt và cải thiện mà vẫn thăm dò được không? | ε-tham lam, ε-mềm, Mệnh đề 06.7; thuật toán; điểm dừng ε-mềm tốt nhất; GLIE; chưa có định lý | chờ hết lượt (`L06-3-01`) |
| 3. Sarsa | Cập nhật ngay sau mỗi chuyển được không? | mục tiêu một bước; định lý với GLIE; điểm dừng khi $\varepsilon=\tfrac23$ chọn chậm | đánh giá chính sách đang thăm dò (`L06-4-01`) |
| 4. Q-learning | Học giá trị của chính sách tham lam từ dữ liệu thăm dò được không? | hành vi và đích; mục tiêu cực đại; định lý với độ phủ; giá khi học; khung ba mục tiêu; so sánh; bài tổng hợp | một khung, ba mục tiêu |
| 5. Tổng kết | Mục tiêu nào, bảo đảm nào? | sơ đồ neo có lớp; bảng phương pháp; bảng kết quả; câu trả lời có điều kiện | — |

Còn ba chỗ chuyển yếu, cả ba ở mạch 4:
- **`L06-3-12` → `L06-4-01`.** Mạch 3 vừa cho Sarsa với GLIE về $q_*$. Trang mở mạch 4 không nói vì sao vẫn cần thuật toán mới: Q-learning về $q_*$ ngay khi thăm dò còn giữ nguyên.
- **`L06-4-07` → `L06-4-08`.** Câu nối của trang cài đặt nói về cách dùng chính sách sau khi học. Bảng của trang lại nói về mục tiêu ở cuối lượt. Hai ý không nối nhau.
- **`L06-4-09` → `L06-4-10`.** Trang định lý không ghi rằng kết luận đúng cả khi $\varepsilon$ cố định. Vì thế câu hỏi "giá phải trả khi giữ $\varepsilon$" ở trang sau đến mà người đọc chưa biết vì sao lại xét $\varepsilon$ cố định.

---

## 4. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết luận |
|---|---|---|
| 1. Bài toán | `L06-1-05` | Đạt: đứng trước ví dụ; có phi ví dụ ở "Đầu ra:". |
| 2. Ví dụ | `L06-1-06`–`L06-1-09` | Đạt: xe đua, $\gamma=\tfrac12$, hai lượt của Bài 05, mốc thô có số. |
| 3. Ứng dụng có nguồn | `L06-1-10` (nguồn ở ghi chú diễn giả), `L06-5-07` | Đạt theo luật học phần. DQN chưa được giải thích. |
| 4. Tính chất | `L06-2-01`–`L06-2-09` | Đạt đủ ba ý: cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm. |
| 5. Ý tưởng kèm một cập nhật tính tay | `L06-2-10`, `L06-2-11` | Đạt; có câu "So với Monte Carlo của Bài 05 …". |
| 6. Listing, ngay sau là chạy tay hiện dần | `L06-2-12` → `L06-2-13`, `L06-2-14` | Đạt. |
| 7. Cài đặt, không mã | `L06-2-15` | Đạt. |
| 8. Đánh giá | `L06-2-16`–`L06-2-19` | Đạt: GLIE, ba lịch, điểm dừng với ε cố định, chưa có định lý với GLIE, chệch–phương sai, chi phí. |
| 9. Cải tiến, vòng rút gọn | Sarsa `L06-3-01`–`L06-3-10`; Q-learning `L06-4-01`–`L06-4-12` | Đạt về thứ tự: giới hạn có số, ý tưởng, dòng đổi được tô, chạy tay trên cùng lượt, đánh giá. Ở Q-learning, giới hạn `L06-4-01` chưa nói vì sao GLIE không đủ (mục 5, C). |
| 10. Câu hỏi, bài tập | `L06-1-08`; `L06-2-20`/`L06-2-21`; `L06-3-11`/`L06-3-12`; `L06-4-13`/`L06-4-14`; tổng hợp `L06-4-15`–`L06-4-17` | Đạt: mỗi mạch nội dung có "Câu hỏi:"; bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. |

Không bước nào sai thứ tự. Điểm trừ "Mạch dẫn dắt" về trình tự là bước 9 của Q-learning: con số giới hạn ở `L06-4-01` không mở đúng cải tiến, vì Sarsa với GLIE đã sửa được con số đó.

**Yêu cầu của tác giả và ranh giới với Bài 02–05:**
- Đã đạt:
  - bìa không có luận điểm;
  - dòng khóa nêu kiến thức thu được, có điều kiện;
  - $\varepsilon=0$ cho chính sách tham lam, $\varepsilon=1$ cho $\pi_{\mathrm{deu}}$ (`L06-2-05`); ε-tham lam nằm trong ε-mềm (`L06-2-06`);
  - Robbins–Monro theo cặp là điều kiện của Bài 05 (`L06-3-07`); một khung cho ba mục tiêu (`L06-4-11`);
  - các trang nhắc lại không định nghĩa lại;
  - "chưa có định lý" cho Monte Carlo với GLIE; giả thiết của Định lý 06.18 đúng ghi chú.
- **Chưa đạt:**
  - "học theo chính sách là trường hợp $b=\pi$ của học khác chính sách": `L06-4-02` nói ngược lại;
  - "với ε nhỏ thì hai bên cùng chọn": không còn trên mặt trang mạch 4;
  - "Q-learning về $q_*$ cả khi ε cố định": không có trên trang định lý.

---

## 5. Điểm trừ và đề xuất sửa

Sắp theo thứ tự nên sửa trước. Số âm tiết là ước lượng; người dựng đo lại bằng `deck_lint.py`. Không đề xuất nào thêm trang.

**A. Ý đồ của mạch (mạch 4): định nghĩa học khác chính sách trái Định nghĩa 06.20 và trái yêu cầu tác giả (`L06-4-02`).**
- Sửa hai mục cuối, giữ nguyên số âm tiết (mục 3 bớt khoảng 3, mục 4 thêm khoảng 3):
  - "Học khác chính sách (off-policy): $b$ có thể khác $\pi$."
  - "Học theo chính sách (on-policy): trường hợp riêng $b=\pi$."
- Thêm một hình lồng hai tập, theo khuôn `eps-soft-sets-slide.svg` của `L06-2-06`. Nhãn mỗi vùng không quá 5 âm tiết, nên không cộng số đếm.
  - Tập ngoài: "$b$ tùy ý". Tập trong: "$b=\pi$".
  - Trong tập trong có điểm "Sarsa". Ngoài tập trong có điểm "Q-learning, ε > 0".
  - Trên biên có điểm "Q-learning, ε = 0".
- Điểm cuối dọn đường cho Bài tập 06.11 ở `L06-4-14`.

**B. Liên kết ví dụ–toán; Hiểu trực quan thuật toán (`L06-3-09`).**
- Câu nối gọi $v=(\tfrac{32}{17};-\tfrac{48}{17})$ là "giá trị của tâm $\pi_{\mathrm{ch}}$", trái với $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ ở `L06-1-09`.
- Sửa thành "Với $\varepsilon=\tfrac23$, GLIE không thỏa; giá trị đúng của chính sách ε-tham lam tâm $\pi_{\mathrm{ch}}$:" (khoảng +5).
- Bù bằng cách bỏ câu cụt "Sarsa tính rủi ro ở Nóng." (−6), vì nhánh Nóng → Quá nhiệt trên hình đã mang ý đó.
- Trên hình, gắn nhãn ≤ 5 âm tiết "$\varepsilon=0$: $q_*$" ở điểm có hiệu $\tfrac34$. Nhãn này là trực giác trên ví dụ cho Định lý 06.18: khi thăm dò tắt dần, điểm dừng về $q_*$ (đề xuất C vòng trước).

**C. Mạch dẫn dắt (bước 9 của Q-learning); Cân bằng trực giác–chứng minh (`L06-4-01`, `L06-4-09`).**
- `L06-4-01` đang 30/40. Thêm một câu trước câu cuối: "Muốn về $q_*$, Sarsa phải giảm thăm dò theo GLIE." (khoảng +10, lên 40). Câu này nói đúng lý do của cải tiến: giữ thăm dò mà vẫn học $q_*$.
- `L06-4-09` đang 45/50. Dòng "Giả thiết:" thành "… độ phủ, kể cả với ε cố định: mọi cặp được cập nhật vô hạn lần …" (khoảng +5, lên 50). Theo kết luận của Định lý 06.24 trong ghi chú.

**D. Cân bằng trực giác–chứng minh (`L06-4-10`).**
- Trường hợp đẳng thức của Nhận xét 06.25 không còn trên trang. Không cần thêm chữ: thêm một nhãn ≤ 5 âm tiết dưới hình, "$\varepsilon<\tfrac6{11}$: như nhau".
- Hay dùng lại bản thu nhỏ của hình ngưỡng `L06-3-09`, đánh dấu hai điểm $\tfrac12$ ("cùng nhanh") và $\tfrac23$ ("khác nhau"). Hình dùng lại không thêm ví dụ mới (TB25).

**E. Trực quan hóa (`L06-4-07`).**
- Hàng (2, 1) bị tô "bảng đã khác", nhưng ô mà hai mục tiêu đọc ở đó, hàng Nóng $(\tfrac34;-5)$, bằng nhau ở hai bảng. Khác biệt của mục tiêu chỉ do đọc ô khác.
- Sửa: hàng (2, 1) chỉ tô "đọc ô khác". "Bảng đã khác" chỉ ở hàng (2, 0), nơi hai bảng có ô (Mát, nhanh) là $\tfrac32$ và $\tfrac{27}{16}$.
- Nếu muốn giữ ý "ô cũ khác", tô ở cột "giá trị mới" của (2, 1), không ở cột mục tiêu.

**F. Mạch dẫn dắt (`L06-4-08`).**
- Câu nối không nối với bảng bên dưới, và chữ "đánh giá" trùng thuật ngữ đánh giá chính sách.
- Đổi câu nối thành câu dẫn bảng: "Mục tiêu Q-learning ở ba trường hợp cuối lượt:".
- Thêm một dòng dưới bảng: "Sau khi học, chính sách đem dùng là tham lam theo $Q$, tắt thăm dò." (trang 34 → khoảng 40).

**G. Từ lý thuyết đến thuật toán (`L06-3-04`, `L06-4-06`).**
- Đầu thủ tục `SARSA(γ, K, L)` và `Q-LEARNING(γ, K, L)` thiếu $\varepsilon$, trong khi thân thủ tục dùng nó và `MC-ĐIỀU-KHIỂN(γ, ε, K, L)` có nó. Thêm ε vào cả hai đầu thủ tục.
- Thêm vào thủ tục `CẬP-NHẬT-Q` chú thích "▷ `CẬP-NHẬT-TRUNG-BÌNH` là trường hợp $y=G_t$, $\alpha=1/N$". Chữ trong khối mã không tính, cột phải vẫn ≤ 14 dòng. Quan hệ tổng quát–riêng mà §1.5 hứa khi đó lên mặt trang.

**H. Mạch dẫn dắt (yêu cầu "không có cụm cụt").**
- `L06-1-05`: "**Đầu vào:** các lượt tác tử tự sinh; không có $p$." (khoảng +1). Bù bằng cách bỏ "cho trước" ở "Đầu ra:", vì "không phải $v_\pi$" vẫn nêu đúng thuộc tính bị vi phạm.
- `L06-2-03`: "nhanh: ô 0 có dữ liệu" thành "nhanh: ô đang 0 được sửa".
- `L06-3-01`: "Chính sách luôn chậm (giá trị 2 ở Mát) và cả $\pi_*$ không bao giờ kết thúc lượt, nên Monte Carlo không có lượt hoàn chỉnh để học." Có thể thêm "ε càng nhỏ, lượt càng dài" (ghi chú, dòng 535) nếu số đếm cho phép.
- `L06-1-08`: phương án C thành "Khi hai ô lại bằng nhau."
- `L06-1-07`: "Nhắc lại: lá ghi $V$ của TD(0) …" thành "Lá của cây ghi bảng $V$ của TD(0) sau hai lượt, $\alpha=\tfrac12$."

**I. Mạch dẫn dắt; Ý đồ của mạch (mạch 2: `L06-2-20`).**
- Lời giải: "**Lời giải:** A. Tâm lùi từ nhanh về chậm vì $-\tfrac12>-\tfrac58$; nhanh có $\tfrac\varepsilon2=\tfrac14$." (+2, lên khoảng 37).
- Chữ "lùi" cho thấy trung bình mẫu chưa là $q_\pi$, nên Mệnh đề 06.7 không áp dụng. Đó là ý của câu nối `L06-2-10` và câu tự kiểm tra 2 ở `L06-5-05`.

**J. Tên ở lần dùng đầu.**
- "Điểm dừng" (`L06-3-09`): "**Nhận xét.** Bảng ổn định (điểm dừng) thì mục tiêu trung bình bằng bảng, …" (+3).
- DQN (`L06-1-10`, trang 12/40): câu nối thành "Bốn hệ học chính sách từ tương tác, không dùng mô hình; DQN dùng mục tiêu Q-learning trên ảnh màn hình Atari." Câu này cũng là liên hệ thực tế của mục tiêu Q-learning.
- `L06-3-11`: thêm chú thích bảng "bảng Sarsa ngay trước chuyển" (≤ 5 âm tiết). Khi đó $\tfrac78$ có nguồn: bước $t=0$ của lượt 2.

**K. Không trừ điểm; nhất quán của `storyboard-chung.md`.**
- §1.3, dòng 2 vẫn khác §7, lệch 1.
- §2, liên kết 1 → 2 và mục `L06-1-11` vẫn dẫn "câu nối `L06-2-03`", nhưng trang này không có câu nối.
- §1.4 dẫn khung cập nhật ở "câu nối `L06-3-04`". Câu đó nay là "Dòng tô khác MC-ĐIỀU-KHIỂN …"; khung nằm ở câu nối `L06-3-10`.
- §1.8 còn ghi dòng "Ký hiệu:" ở `L06-1-06`; trang đó chỉ có "Lưu ý:".
- §1.9 (mạch 3, mạch 4) còn tả dữ liệu và lý do loại theo bản cũ.
- §1.5 ghi "học theo chính sách là trường hợp $b=\pi$ (`L06-4-02`)", trái với mặt trang (mục A).
- Mục "Số đếm" của `L06-4-09` ghi "'hành vi tùy ý' giữ trên mặt trang"; mặt trang không có cụm này.
- Bảng mạch §2, mạch 4, "học chậm ở Mát" nên viết "chọn lái chậm ở Mát", vì chậm ở đây là tên hành động.

**L. Mạch Tổng kết (không thuộc bảy tiêu chí; ghi để sửa).**
- `L06-5-01`, `L06-5-02` (cột "Giới hạn", hàng Q-learning) và `L06-5-04` (mục 4) thiếu "tại điểm dừng" của Nhận xét 06.25.
- Cột "Bảo đảm" hàng Monte Carlo ở `L06-5-02` thiếu "bảng ổn định". Đổi "ε cố định:" thành "nếu ổn định:" (cùng số âm tiết).
- Ở hàng Q-learning, đổi "cùng ε:" thành "tại điểm dừng:" (+2). Bù bằng cách rút chú giải (3) "thưởng một bước, giá trị kế tiếp chiết khấu" còn "theo từng thuật toán".

---

## 6. Gợi ý trình bày trực quan hơn, nhìn từ sinh viên

- **Một hình cho "theo ⊂ khác chính sách"** (mục 5, A). Mạch 2 đã dạy quan hệ tổng quát–riêng bằng hai tập lồng nhau ở `L06-2-06`. Dùng lại đúng kiểu vẽ đó ở `L06-4-02`, sinh viên nhận ra cùng một loại quan hệ bằng mắt. Hình không tốn âm tiết.
- **Hình ngưỡng làm xương sống của nửa sau.** Ba điểm trên hình `L06-3-09` kể ba chuyện:
  - $\varepsilon=0$: về $q_*$, việc của GLIE;
  - $\varepsilon=\tfrac12$: Sarsa và Q-learning cùng chọn nhanh;
  - $\varepsilon=\tfrac23$: Sarsa chọn chậm.

  Gắn ba nhãn ngắn và dùng lại bản thu nhỏ ở `L06-4-10`. Khi đó cả điều kiện "với ε nhỏ thì hai bên cùng chọn" lẫn trực giác của Định lý 06.18 đều có trên mặt trang.
- **Mũi tên tâm trên các bảng $2\times2$ kết quả** (`L06-2-13`, `L06-3-05`, `L06-4-07`). Đặt một mũi tên nhỏ cạnh hàng Mát chỉ tâm của chính sách kế tiếp. Riêng `L06-2-14` để trống, vì câu hỏi dùng nó. Đặt cạnh nhau, ba bảng kể chuyện "Monte Carlo lùi về chậm, Sarsa chọn chậm, Q-learning giữ nhanh" mà không cần chữ.
- **`L06-3-09` đang quá dày:** một dòng hiển thị ba công thức, một nhận xét, một hình nhiều số. Sau khi bỏ câu cuối (mục 5, B), xếp dòng hiển thị thành `aligned` hai dòng, $v$ ở dòng trên và hai giá trị $q$ ở dòng dưới. Mắt sẽ đi từ $v$ xuống $q$ rồi sang hình.

---

## 7. Câu hỏi cho tác giả

Các điểm dưới đây chỉ sửa được bằng cách trái một luật cố định, hoặc cần tác giả quyết. Chúng không tính vào điểm.

1. **Câu hỏi trung tâm** (`L06-1-11`, `L06-5-04`) giữ chữ của ghi chú, "tìm một chính sách tốt", trong khi `L06-1-05` ghi "gần $v_*$". Tác giả có muốn sửa câu trong ghi chú cho hai chỗ khớp nhau không?
2. **Nguồn ứng dụng** (`L06-1-10`) nằm ở ghi chú diễn giả và `L06-5-07`, theo `CLAUDE.md` của học phần. Tác giả xác nhận cách này đáp ứng "ứng dụng thực tế có nguồn"?
3. **Cách đọc luật "≤ 4 ký hiệu nội dòng"**: đếm mọi công thức nội dòng hay chỉ ký hiệu mới? Mười hai trang (mục 8, điểm 3 của storyboard) phụ thuộc câu trả lời.
4. **Bài tập 06.6**: câu (a) và (c) đã sửa trên `L06-4-15` để đề không hỏi lại số đã in. Tác giả có đồng ý sửa ghi chú theo không?
5. **`L06-4-02`** định nghĩa cùng lúc cặp "hành vi/đích" và cặp "theo/khác chính sách". Hai cặp này tính là một hay hai phần tử mới? Tách trang thì phải bỏ một trang khác, vì deck đã ở trần 72.
6. **Tên "Sutton và Barto (2018)" trên mặt trang `L06-2-18`** theo quyết định KN của dàn ý, trong khi NT-RL-15 đặt nguồn ở ghi chú diễn giả. Tác giả giữ ngoại lệ này?

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: lý do của từng mạch kể lại được từ các trang giới hạn có số, nhưng ở mạch 4 định nghĩa `L06-4-02` làm "học theo chính sách" rời khỏi "học khác chính sách", và `L06-4-01` không nói vì sao Sarsa với GLIE chưa đủ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ba thuật toán kể được bằng lời, khớp listing đã sửa và chạy tay, còn điểm dừng ở `L06-3-09` bị gọi là "giá trị của tâm $\pi_{\mathrm{ch}}$" và thiếu đường tính. |
| Mạch dẫn dắt | 8 | Mốc 8: mười bước đúng thứ tự, nhưng bước 9 của Q-learning (`L06-4-01`) mở bằng một giới hạn mà GLIE đã sửa được, `L06-4-08` có câu nối lạc chủ đề, và còn năm cụm cụt (`L06-1-05`, `L06-2-03`, `L06-3-01`, `L06-3-09`, `L06-1-08`). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các hình mang ý chính và tự đọc được, còn ô (2, 1) của `L06-4-07` bị tô sai nguyên nhân, và quan hệ theo/khác chính sách chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức trung tâm có nhãn số hạng và dòng thay số, các chỗ hụt cũ (`L06-1-07`, `L06-2-02`) đã lấp, còn $v$ ở `L06-3-09` và $\tfrac78$ ở `L06-3-11` chưa có nguồn trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mọi kết quả chính có dòng "vì" hay ý tưởng chứng minh, còn Định lý 06.18 thiếu trực giác trên ví dụ, và hai điều kiện của Q-learning ("kể cả ε cố định", trường hợp đẳng thức với ε nhỏ) đã rời mặt trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của ba listing gắn với một tính chất đã nêu (ε-tham lam, lần ghé đầu, $1/N$, chọn trước hay sau cập nhật, độ phủ); hai đầu thủ tục thiếu ε và quan hệ giữa hai thủ tục cập nhật chỉ là tinh chỉnh. |
