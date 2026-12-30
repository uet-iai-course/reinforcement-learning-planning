# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `333a5e2` cộng thay đổi chưa commit; 67 trang (L06-2-21, L06-3-12, L06-4-14, L06-4-15, L06-4-17, L06-1-11, L06-5-04, L06-1-03, L06-1-07, L06-1-08, L06-1-09, L06-2-01, L06-2-02, L06-2-03, L06-2-09, L06-2-20, L06-2-10, L06-2-15, L06-3-02, L06-3-06, L06-3-11, L06-4-04, L06-4-08, L06-4-01, L06-4-03, L06-4-10, L06-2-16, L06-2-19, L06-3-07, L06-3-10, L06-4-09, L06-2-13, L06-2-14, L06-3-05, L06-4-07, L06-4-13, L06-2-17, L06-3-08, L06-1-02, L06-1-04, L06-5-01, L06-5-02, L06-5-03, L06-2-11, L06-3-04, L06-4-11, L06-1-05, L06-1-06, L06-1-10, L06-3-01, L06-3-03, L06-4-02, L06-4-05, L06-2-12, L06-4-06, L06-4-12, L06-2-05, L06-2-06, L06-2-04, L06-2-08, L06-2-18, L06-3-09, L06-1-01, L06-2-00, L06-3-00, L06-4-00, L06-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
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
# Nhận xét storyboard Bài 06: Điều khiển phi mô hình (bản sau chỉnh sửa vòng 1)

Phạm vi: `storyboard-chung.md` (câu hỏi trung tâm, bảng mạch, khung) và `storyboard-cac-mach.md` (mặt trang và hình dự kiến của 72 trang). Tôi đối chiếu với `nhan-xet-truoc.md` và kiểm các kết quả then chốt trên `ghi-chu.md`: Nhận xét 06.8, 06.12, 06.16, 06.19, 06.25, 06.26; Định lý 06.18, 06.24; Ví dụ 06.9, 06.12, 06.15. Tôi tính lại mọi số của các bảng chạy tay (`L06-2-13`, `L06-2-14`, `L06-3-05`, `L06-4-07`), của câu hỏi `L06-3-11` (cả bốn phương án), của `L06-1-07`, `L06-2-07`, `L06-4-11` và của lời giải `L06-4-16`. Tất cả khớp ghi chú.

---

## 1. Kể lại như sinh viên

*Chỉ dùng mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của bài

Bài 05 cho em cách học giá trị $v_\pi$ của một chính sách từ các lượt, không cần $p$ (`L06-1-02`). Muốn đổi sang chính sách tốt hơn thì phép cải thiện lại cần $p$: cùng một bảng $V$, đổi một xác suất chuyển là quyết định ở Mát đổi từ chậm sang nhanh (`L06-1-07`). Bài này tìm một chính sách gần $\pi_*$ chỉ từ các lượt (`L06-1-05`), bằng hai thứ:
- một bảng số theo cặp trạng thái–hành động, để chọn hành động mà không đọc $p$;
- thăm dò, vì luôn chọn ô lớn nhất thì kẹt ở giá trị 2 thay cho $\tfrac72$ (`L06-1-09`).

Bài đi qua ba thuật toán: Monte Carlo (học sau mỗi lượt), Sarsa (học sau mỗi chuyển), rồi Q-learning (tách chính sách sinh dữ liệu khỏi chính sách được đánh giá).

Chỗ vướng nhỏ: câu hỏi ở `L06-1-11` hỏi "một chính sách tốt", còn `L06-1-05` ghi "gần $\pi_*$". Em tự hiểu đích là $\pi_*$.

### 1.2 Các phương pháp và thuật toán

**Tham lam thuần, mốc thô (`L06-1-08`, `L06-1-09`)**
- *Ý tưởng:* ghi thưởng trung bình của mỗi hành động và luôn chọn ô lớn nhất.
- *Cách chạy:* bắt đầu từ hai ô bằng 0. Lần đầu chọn chậm, ô chậm thành 1 và từ đó luôn lớn hơn ô nhanh. Hành động nhanh không bao giờ được thử nên ô nhanh không bao giờ được sửa.
- *Kết quả:* lặp chậm mãi, giá trị $2<\tfrac72$.
- *Khác cách cũ ở đâu:* chọn được mà không cần $p$, nhưng kẹt. Đây là lý do cần thăm dò.

**Cải thiện theo giá trị hành động và lặp chính sách ε-mềm (`L06-2-01`–`L06-2-09`)**
- *Ý tưởng:* chọn theo hàng $q_\pi$ của trạng thái thì không cần $p$. Giữ một phần xác suất $\varepsilon$ chia đều cho mọi hành động, phần còn lại dồn cho hành động tốt nhất.
- *Cách chạy:*
  - đánh giá đúng chính sách hiện tại;
  - ở mỗi trạng thái, mỗi hành động nhận $\varepsilon/m$;
  - hành động thắng (tâm) nhận thêm $1-\varepsilon$;
  - lặp lại đến khi tâm không đổi.
- *Trên xe đua:* bảng `L06-2-09` có cột $q$ nên em thấy vì sao tâm đổi từ chậm sang nhanh ở vòng 1: $\tfrac{119}{57}>\tfrac{115}{57}$. Dòng cuối cho thấy giá của thăm dò: ở Nóng vẫn lái nhanh với xác suất $\tfrac14$ và nhận $-10$.
- *Vì sao không giảm giá trị:* `L06-2-08` tách $\pi$ thành phần chọn đều cộng phần còn lại; dồn phần còn lại vào cực đại thì không giảm.
- **Không rút ra được từ trang chiếu (`L06-2-09`, `L06-2-18`):** vì sao chính sách dừng lại là *tốt nhất trong cả lớp ε-mềm*, không chỉ "không cải thiện được nữa".

**Điều khiển Monte Carlo (`L06-2-10`–`L06-2-21`)**
- *Ý tưởng:* thay $q_\pi$ đúng bằng trung bình lợi tức đã quan sát của từng cặp, rồi cải thiện ε-tham lam sau mỗi lượt.
- *Cách chạy:*
  1. Sinh một lượt bằng chính sách ε-tham lam theo bảng hiện tại, giữ bảng nguyên trong lượt.
  2. Lượt bị cắt vì quá ngân sách bước thì bỏ.
  3. Tính lợi tức từ mỗi thời điểm.
  4. Với mỗi cặp, chỉ lấy lợi tức ở lần ghé đầu, tăng bộ đếm, đưa ô về trung bình.
  5. Lượt sau chọn theo bảng mới.
- *Khác Bài 05:* ước lượng theo cặp, và chính sách đổi sau mỗi lượt (`L06-2-10`).
- *Trên xe đua:* lượt 1 cho hàng Mát $(0;\tfrac74)$; lượt 2 kéo (Mát, nhanh) về $-\tfrac58$.
- **Không rút ra được từ trang chiếu (`L06-2-12`):** thủ tục `CHỌN-ε-THAM-LAM` được định nghĩa ở cột phải nhưng không dòng nào của `MC-ĐIỀU-KHIỂN` gọi nó. Em phải đoán `SINH-LƯỢT` gọi nó ở mỗi bước. Đầu thủ tục cũng thiếu $\varepsilon$.
- **Không rút ra được từ trang chiếu (`L06-2-14`, `L06-2-20`):** sau lượt 2, tâm ở Mát lùi từ nhanh về chậm, tức đi từ chính sách tối ưu về chính sách giá trị 2. Không trang nào nói ra điều đó, cũng không trang nào nói đây là ví dụ cho việc bảng mẫu không thỏa giả thiết của mệnh đề cải thiện. Em chỉ đoán được từ lời giải "Vì $-\tfrac12>-\tfrac58$". Câu hỏi tự kiểm tra 2 ở `L06-5-05` mới hỏi lại ý này.

**Sarsa (`L06-3-01`–`L06-3-12`)**
- *Ý tưởng:* thay phần tương lai chưa thấy bằng giá trị trong bảng của cặp kế tiếp mà chính sách đã chọn. Nhờ đó cập nhật được ngay sau mỗi chuyển, kể cả khi lượt không kết thúc (dưới chính sách luôn chậm, Monte Carlo không có lượt nào để học, `L06-3-01`).
- *Cách chạy:*
  1. Chọn $A_0$ ε-tham lam.
  2. Thực hiện, nhận thưởng và trạng thái kế tiếp.
  3. Nếu chưa kết thúc, chọn trước $A_{t+1}$ theo bảng hiện tại.
  4. Lập mục tiêu: thưởng cộng $\gamma$ nhân ô kế tiếp.
  5. Sửa ô vừa thực hiện một bước $\alpha$ về phía mục tiêu.
  6. Thực hiện đúng $A_{t+1}$ đã chọn.
- *Trên xe đua:* hình `L06-3-02` chỉ rõ ô được đọc và ô được sửa. Hàng $t=2$ của `L06-3-05` cho thấy Sarsa đọc ô "nhanh" bằng 0 dù ô "chậm" bằng $\tfrac34$.
- *Với ε cố định:* hình `L06-3-09` (nhánh Nóng → Quá nhiệt, $\tfrac13$, $-10$) cho em thấy vì sao với $\varepsilon=\tfrac23$ Sarsa thích chậm ở Mát: lái nhanh đưa xe tới Nóng, nơi bước thăm dò bị phạt.
- **Không rút ra được từ trang chiếu (`L06-3-08`):** vì sao GLIE làm Sarsa về được $q_*$. Trang chỉ có giả thiết và kết luận; vai trò của "tham lam trong giới hạn" không có trực giác nào trên mặt trang.

**Q-learning (`L06-4-01`–`L06-4-17`)**
- *Ý tưởng:* hành vi $b$ vẫn thăm dò, nhưng mục tiêu đánh giá chính sách tham lam: đọc ô lớn nhất của hàng kế tiếp.
- *Cách chạy:*
  1. Chọn $A_t$ ε-tham lam.
  2. Thực hiện, quan sát.
  3. Lập mục tiêu: thưởng cộng $\gamma$ nhân cực đại hàng kế tiếp.
  4. Sửa ô.
  5. Chỉ sau đó mới chọn hành động kế tiếp.
- *Khác Sarsa:* chỉ một chỗ, đọc cực đại thay cho ô của hành động đã chọn (hình hai cách đọc `L06-4-04`). Hai bảng bắt đầu khác nhau từ $t=2$ của lượt 1 ($\tfrac{19}8$ so với 2).
- *Cái giá:* với $\varepsilon=\tfrac23$, hành vi của Q-learning tới Nóng thường hơn nên chịu phạt nhiều hơn khi học. Với $\varepsilon=\tfrac12$ hai bên cùng chọn nhanh.
- **Chỗ phải đoán (`L06-4-12`, `L06-5-01`–`L06-5-04`):** chữ "độ phủ" dùng ở đây nhưng chưa trang nào gọi tên điều kiện "mọi cặp được cập nhật vô hạn lần" là độ phủ (`L06-4-06`, `L06-4-09` chỉ viết thành câu).

**Sarsa kỳ vọng (`L06-4-11`)**
- *Ý tưởng:* thay một mẫu $A_{t+1}$ bằng trung bình theo xác suất ε-tham lam. Đọc được qua hình trọng số và dòng $\tfrac{73}{32}$.
- **Không rút ra được từ trang chiếu (`L06-4-11`):** được gì khi lấy trung bình thay vì một mẫu. "Trực quan." chỉ tả lại phép tính.

### 1.3 Các công thức chính

| Công thức (trang) | Em kể lại được | Chỗ hụt |
|---|---|---|
| $Q_V$ nhìn trước một bước (`L06-1-02`, `L06-1-07`) | thưởng ngay; $V$ ở lá; $p$ là trọng số của lá; $\gamma$ giảm phần tương lai. Hai dấu "?" trên cây là hai $p$ tác tử không có. | ba số $\tfrac{349}{256}$, $\tfrac{181}{512}$, $\tfrac{605}{256}$ không có đường tính trên trang; phải tự thế vào công thức ở `L06-1-02` |
| Cải thiện theo $q_\pi$ (`L06-2-01`) | cực đại của hàng không nhỏ hơn trung bình theo $\pi$, mà trung bình đó là $v_\pi$. Trên ví dụ: chọn chậm ở cả hai trạng thái nâng giá trị từ $\tfrac{24}{17}$ lên 2. | — |
| Bảng $Q$ ước lượng (`L06-2-02`) | một số cho mỗi cặp | ba số $\tfrac74$, $-\tfrac12$, $-10$ của "bảng sau lượt 1" xuất hiện trước khi thuật toán được giới thiệu, **không rút ra được** chúng từ đâu (thật ra là $G_0$, $G_1$, $G_3$ của `L06-1-06`) |
| $\pi_\varepsilon$ (`L06-2-04`) | (1) sàn chọn đều, tổng $\varepsilon$; (2) phần khai thác chia đều trên tập tham lam. Thay số: $\tfrac14+\tfrac12=\tfrac34$. | — |
| $w(a)$ và bất đẳng thức (`L06-2-08`) | trừ sàn rồi chuẩn hóa; $w\ge0$ vì ε-mềm; dồn phần $w$ vào cực đại không giảm. Phi ví dụ $\pi_1$ cho $w<0$. | — |
| Cập nhật Monte Carlo (`L06-2-11`) | (1) ước lượng cũ; (2) $1/N$ quyết định lấy bao nhiêu phần của độ lệch; (3) lợi tức lần ghé đầu; hiệu (3)−(1) là độ lệch. $\tfrac74$, rồi $-\tfrac58$. | — |
| Tích GLIE (`L06-2-17`) | xác suất không bao giờ thử một hành động từ lần ghé $n_0$; tích bằng 0 vì $\sum 1/(2n)=\infty$ | ô $1/n^2$ không nói vì sao trên xe đua "chỉ thử hữu hạn lần" dẫn tới vi phạm (lái nhanh ở Nóng luôn $-10$, không thành tham lam lại) |
| Robbins–Monro theo cặp (`L06-3-07`) | tổng vô hạn để sửa sai lệch đầu; tổng bình phương hữu hạn để nhiễu tắt dần; hai lịch vi phạm hai tổng khác nhau | hàng "$1/(t+1)$ theo bước chung, cặp ở $t=2^n$" quá gọn, em phải tự cộng $\sum 1/(2^n+1)$; trang không nói đây là điều kiện bước học của Bài 05 đặt riêng cho từng cặp |
| Mục tiêu Sarsa, $\delta_t$ (`L06-3-03`) | (1) thưởng một bước; (2) ô kế tiếp chiết khấu; (3) ước lượng hiện tại; $\delta>0$ làm tăng ô. $\tfrac32$. | — |
| Mục tiêu Q-learning (`L06-4-05`) | (2) là giá trị kế tiếp theo chính sách tham lam; khi $Q=q_*$, kỳ vọng là $q_*$ với mọi hành vi. $\tfrac{19}8$, $\tfrac{27}{16}$. | — |
| Khung chung (`L06-4-11`) | (1) là trọng số của chính sách đích; ba cách chọn trọng số cho ba thuật toán; $\tfrac{73}{32}$ | lợi ích của trung bình (xem 1.2) |
| Hệ Bellman ở lời giải (`L06-4-16`) | $\tfrac23$, $\tfrac13$ là xác suất của chính sách; $\tfrac14=\gamma\cdot\tfrac12$ là chiết khấu nhân xác suất chuyển | — |

So với vòng trước, phần kể lại tiến rõ. Các chỗ hụt cũ (vì sao tâm đổi, vì sao tác tử có số đúng, $\tfrac{73}{32}$, hệ số $\tfrac14$, nguồn gốc $\tfrac{34}{19}$) đã được lấp. Còn bảy chỗ, nêu ở mục 5.

---

## 2. Đề xuất vòng trước đã được thực hiện đến đâu

| Đề xuất vòng trước | Trang | Đã làm | Đánh giá |
|---|---|---|---|
| Tách nghiệm đối chiếu khỏi thông tin của tác tử | `L06-1-06`, `L06-2-01`, `L06-3-09`, `L06-4-15` | "Lưu ý: … tác tử không biết"; "số đúng, chỉ để đối chiếu"; tiêu đề hình "điểm dừng, giá trị đúng"; hình mô hình có nhãn "mô hình, để đối chiếu" | **Tốt.** Lỗi đọc nhầm lớn nhất của vòng trước đã hết. |
| Cột $q$ ở bảng lặp ε-mềm | `L06-2-09` | thêm hai cột $q$ ở Mát, ô thắng in đậm, mũi tên tới tâm của hàng sau | **Tốt.** |
| Dùng sự đảo chiều sau lượt 2 làm kết luận | `L06-2-14`, `L06-2-20` | bỏ khỏi `L06-2-14` để câu hỏi không lộ (hợp lý) | **Một nửa.** Không trang nào sau câu hỏi nói ra hệ quả (mục 5, B). |
| Sửa "không cặp nào bị bỏ mãi" | `L06-2-04` | "Với $\varepsilon>0$, mọi hành động có xác suất dương ở mỗi lần ghé." | **Tốt.** |
| Giả thiết Ví dụ 06.9; "chưa có định lý"; bỏ khởi đầu thăm dò | `L06-2-17`, `L06-2-18` | đã đưa lên | **Tốt**, trừ ô $1/n^2$ thiếu lý do trên xe đua. |
| "Không bỏ lượt"; bỏ $4/\varepsilon$ | `L06-2-15`, `L06-2-19`, `L06-3-10` | đã sửa cả ba | **Tốt.** |
| Hình hai cách đọc hàng Nóng | `L06-4-04` | hình hai cách đọc gần đúng như mô tả đề xuất | **Tốt.** |
| Tô hành động kế tiếp của Sarsa; tách hai nguyên nhân khác biệt ở lượt 2 | `L06-4-07` | chỉ tô chung ba ô khác nhau | **Chưa làm** (mục 5, H). |
| Giả thiết nền; tác dụng của hai tổng; thanh điều kiện chung | `L06-3-07`, `L06-3-08`, `L06-5-01` | đủ | **Tốt.** Ý tưởng chứng minh Định lý 06.18 vẫn chỉ ở ghi chú diễn giả. |
| Chú thích ba điểm trên đồ thị ngưỡng; hình rủi ro; trường hợp $\varepsilon=\tfrac12$ | `L06-3-09`, `L06-4-10` | đủ | **Tốt.** |
| Phát biểu thành tích có điều kiện | `L06-4-00`, `L06-5-01`, `L06-5-02` | "không ít hơn" thay "ít hơn" | **Một phần.** Thiếu "tại điểm dừng" ở dòng khóa `L06-4-00` và ở cột "Giới hạn" của `L06-5-02`. |
| Dòng $\tfrac{73}{32}$; hình trọng số | `L06-4-11` | đủ | **Tốt.** Câu "lấy trung bình bỏ nhiễu" chưa có. |
| Dòng khóa có điều kiện | `L06-2-00`, `L06-3-00`, `L06-4-00` | đã sửa | **Tốt.** |
| Phi ví dụ của bài toán điều khiển trên mặt trang | `L06-1-05` | dựa vào dòng "Kết luận:" của `L06-1-07` | **Yếu.** Câu đó không đọc ra được là phi ví dụ của định nghĩa. |
| Off-policy có $b\ne\pi$ | `L06-4-04` | câu nối "hành vi chọn nhanh, chính sách tham lam chọn chậm" | **Đạt.** |
| Lunar Lander ở điều kiện hội tụ | `L06-3-07`, `L06-3-08` | chưa | **Chưa** (mục 5, N gợi ý chỗ đặt không tốn trang). |
| "Thưởng trung bình"; bảng 2×2; bỏ nhãn "Phi ví dụ:"; bỏ "Định lý 04.14" | nhiều trang | đã sửa | **Tốt.** |
| DQN cần bối cảnh | `L06-1-10` | bỏ câu "xấp xỉ hàm" | **Một phần.** DQN vẫn chưa được giải thích. |
| Nguồn ứng dụng trên mặt trang | `L06-1-10` | bác, theo `CLAUDE.md` của học phần; nguồn có ở `L06-5-07` | Không trừ điểm; ghi ở Câu hỏi cho tác giả. |
| Bảng phương pháp có cột "Bảo đảm", "Giới hạn" | `L06-5-02` | đủ năm cột | **Tốt.** Cột "Bảo đảm" rút gọn tới mức dễ đọc thành điều kiện đủ. |
| Bài tập cuối mạch lấy từ tệp bài tập | `L06-2-21`, `L06-4-14` | 06.7, 06.11; deck lên 72 trang | **Tốt.** |
| Bỏ bảng thành tích trùng lời giải | `L06-4-10`, `L06-4-17` | bỏ hàng "hành vi khi học" | **Tốt.** |
| Đổi thứ tự cụm đánh giá mạch 4 | `L06-4-09`–`L06-4-12` | bác ("đổi cấu trúc lớn") | Mục 5, G đề xuất một phép đổi chỗ nhỏ hơn. |
| Câu hỏi trung tâm "tiến tới tối ưu" | `L06-1-11`, `L06-5-04` | không đổi (giữ chữ của ghi chú) | Ghi ở Câu hỏi cho tác giả. |
| Mật độ | mọi trang | trung vị 35 | Đạt trần trung vị. Mười hai trang vẫn có hơn bốn công thức nội dòng (mục 5, L). |

Tóm lại: khoảng hai phần ba đề xuất được làm đầy đủ và làm tốt, nhất là phần phân biệt nghiệm đối chiếu với dữ liệu của tác tử, các hình mới H12–H16 và phần điều kiện hội tụ. Phần còn lại là những chỗ cần một câu nối hay một nhãn, không cần thêm trang.

---

## 3. Mạch truyện của cả bài

**Thứ tự năm mạch nên giữ nguyên.** Chuỗi kể "bảng $V$ không đủ → bảng $Q$ cộng thăm dò → Monte Carlo chờ hết lượt → Sarsa học ngay nhưng đánh giá chính sách đang thăm dò → Q-learning tách hành vi khỏi đích" đúng với ghi chú. Mỗi bước có một con số mở bước sau: `L06-1-09` (2 so với $\tfrac72$), `L06-3-01` (chỉ đổi sau bước thứ tư; chính sách luôn chậm có giá trị 2 nhưng không có lượt hoàn chỉnh), `L06-4-01` ($\tfrac{33}{17}$ so với $\tfrac{30}{17}$).

| Mạch | Câu hỏi của mạch (đọc ra từ trang) | Đầu ra trên mặt trang | Nối sang mạch sau |
|---|---|---|---|
| 1. Mở đầu | Không biết $p$, chọn hành động và tìm $\pi_*$ thế nào? | hai lượt; bảng $V$ không chọn được; mốc kẹt 2 so với $\tfrac72$ | hai nhu cầu: bảng theo cặp và thăm dò (`L06-2-01`, bảng đầu cột ở `L06-2-03`) |
| 2. Monte Carlo | Vừa ước lượng từng cặp từ lượt vừa cải thiện mà vẫn thăm dò được không? | ε-tham lam, lớp ε-mềm, Mệnh đề 06.7; thuật toán; bảng sau hai lượt; điểm dừng với ε cố định; GLIE; chưa có định lý | chờ hết lượt (`L06-3-01`) |
| 3. Sarsa | Cập nhật ngay sau mỗi chuyển được không? | mục tiêu một bước; thuật toán; Định lý 06.18; điểm dừng với $\varepsilon=\tfrac23$ chọn chậm | đánh giá chính sách đang thăm dò (`L06-3-09` → `L06-4-01`) |
| 4. Q-learning | Học giá trị của chính sách tham lam từ dữ liệu thăm dò được không? | hành vi và đích; mục tiêu cực đại; Định lý 06.24; thành tích khi học; ba cách đọc; so sánh; bài tổng hợp | một khung, ba mục tiêu (`L06-4-11`, `L06-4-12`) |
| 5. Tổng kết | Mục tiêu nào, bảo đảm nào? | sơ đồ neo có lớp; bảng phương pháp; bảng kết quả; trả lời có điều kiện; giới hạn chung "mỗi cặp cần dữ liệu riêng" | — |

Có hai chỗ chuyển còn yếu:
- **`L06-2-14` → `L06-2-15`.** Chạy tay lượt 2 kết thúc bằng một bảng không in đậm (đúng, để câu hỏi không lộ), rồi sang ngay trang cài đặt. Hiện tượng đáng dạy nhất của mạch là chính sách tham lam lùi về $\pi_{\mathrm{ch}}$ và mệnh đề cải thiện không áp cho bảng mẫu. Hiện tượng này chỉ ngầm trong lời giải `L06-2-20`.
- **`L06-4-10` → `L06-4-11`.** Trang thành tích xét hai điểm dừng với $\varepsilon=\tfrac23$. Trang sau quay lại bảng của lượt 1, $t=2$, với $\varepsilon=\tfrac12$, không có câu chuyển. Rồi `L06-4-12` lại so ba thuật toán. Người đọc đổi bối cảnh hai lần trong ba trang.

---

## 4. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết luận |
|---|---|---|
| 1. Bài toán | `L06-1-05` | Đạt; đứng trước ví dụ. Giới hạn "dự đoán chỉ đánh giá một chính sách cố định" chưa nói thành chữ (mục 5, A). |
| 2. Ví dụ | `L06-1-06`–`L06-1-09` | Đạt: xe đua, $\gamma=\tfrac12$, hai lượt của Bài 05, mốc thô có số. |
| 3. Ứng dụng có nguồn | `L06-1-10` (nguồn ở ghi chú diễn giả), `L06-5-07` | Đạt theo luật học phần. |
| 4. Tính chất | `L06-2-01`–`L06-2-09` | Đạt đủ ba ý: cần $q$ thay $v$ (`L06-2-01`, `L06-2-02`), phải thăm dò (`L06-2-03`), cải thiện trong lớp ε-mềm (`L06-2-07`–`L06-2-09`). |
| 5. Ý tưởng kèm một cập nhật tính tay | `L06-2-10`, `L06-2-11` | Đạt; có câu "khác Bài 05 ở …". |
| 6. Listing, ngay sau là chạy tay hiện dần | `L06-2-12` → `L06-2-13`, `L06-2-14` | Đạt về vị trí. Listing chưa gọi hàm con `CHỌN-ε-THAM-LAM` (mục 5, A). |
| 7. Cài đặt, không mã | `L06-2-15` | Đạt. |
| 8. Đánh giá | `L06-2-16`–`L06-2-19` | Đạt: GLIE, điểm dừng với ε cố định, chưa có định lý với GLIE, chệch–phương sai, chi phí. |
| 9. Cải tiến, vòng rút gọn | Sarsa `L06-3-01`–`L06-3-10`; Q-learning `L06-4-01`–`L06-4-12` | Đạt: giới hạn có số → ý tưởng → dòng đổi được tô → chạy tay trên cùng lượt → đánh giá. Vòng đánh giá dài hơn mức luật đòi, nhưng vẫn trong 72 trang. |
| 10. Câu hỏi, bài tập | `L06-2-20`/`L06-2-21`; `L06-3-11`/`L06-3-12`; `L06-4-13`/`L06-4-14`; bài tổng hợp `L06-4-15`–`L06-4-17` | Đạt: mỗi mạch nội dung có "Câu hỏi:"; bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. |

Không có bước nào sai thứ tự. Điểm trừ duy nhất của "Mạch dẫn dắt" về trình tự là chỗ đặt `L06-4-11` giữa hai trang đánh giá có bối cảnh $\varepsilon=\tfrac23$ (mục 5, G).

**Yêu cầu của tác giả và ranh giới với Bài 02–05:**
- Đã đạt:
  - bìa không có luận điểm (`L06-1-01`);
  - dòng khóa nêu kiến thức thu được;
  - quan hệ tổng quát–riêng nói trên mặt trang: $\varepsilon=0$ cho chính sách tham lam, $\varepsilon=1$ cho $\pi_{\mathrm{deu}}$ (`L06-2-05`); ε-tham lam nằm trong ε-mềm (`L06-2-06`); $b=\pi$ (`L06-4-02`); ba mục tiêu trong một khung (`L06-4-11`);
  - các nhắc lại không định nghĩa lại;
  - giả thiết hội tụ đúng ghi chú;
  - không khẳng định "Q-learning tốt hơn Sarsa" (có dòng $\varepsilon=\tfrac12$ ở `L06-4-10`).
- Còn hụt:
  - quan hệ "Robbins–Monro theo cặp là điều kiện của Bài 05 đặt cho từng cặp" có trong kế hoạch (§1.5) nhưng không có trên `L06-3-07`;
  - một số cụm cụt, nhãn ngoài danh sách được phép, một số hiệu khối (mục 5, I–K).

---

## 5. Điểm trừ và đề xuất sửa

Sắp theo thứ tự nên sửa trước. Số âm tiết ghi kèm là ước lượng; người dựng đo lại bằng `deck_lint.py`.

**A. Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán (`L06-2-12`, `L06-1-02`, `L06-1-05`).**
- Listing không gọi `CHỌN-ε-THAM-LAM`. Sửa dòng 2.1 thành `lượt ← SINH-LƯỢT(L)   ▷ mỗi bước: A_t ← CHỌN-ε-THAM-LAM(Q, S_t, ε)`, và đầu thủ tục thành `MC-ĐIỀU-KHIỂN(γ, ε, K, L)`. Chữ trong khối mã không tính, và cột vẫn ≤ 14 dòng.
- Ở `L06-1-02`, sửa thành "… học $V\approx v_\pi$ *của một chính sách cố định* từ lượt …" (+5, lên khoảng 39/40). Câu này nêu đúng giới hạn thứ nhất của Bài 05.
- Ở `L06-1-05`, dòng "Đầu ra:" thêm "(không phải $v_\pi$ cho trước)" (+5, lên khoảng 39). Đây là phi ví dụ của bài toán, vi phạm đúng thuộc tính "đầu ra".

**B. Mạch dẫn dắt; Từ lý thuyết đến thuật toán (`L06-2-20`).**
Lời giải nên nói ra sự đảo chiều mà không lộ câu hỏi: "**Lời giải:** A. Tâm ở Mát lùi về chậm ($-\tfrac12>-\tfrac58$); nhanh có $\tfrac\varepsilon2=\tfrac14$." (+3, lên khoảng 38). Câu tự kiểm tra 2 ở `L06-5-05` khi đó có điểm tựa trên mặt trang.

**C. Cân bằng trực giác–chứng minh (`L06-3-08`, `L06-3-09`).**
Định lý 06.18 không có trực giác trên mặt trang. Cách không tốn chữ: trên hình ngưỡng ở `L06-3-09`, gắn nhãn ở điểm $\varepsilon=0$ là "giới hạn: $q_*$". Hiệu $\tfrac34$ ở đó đúng bằng $q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})=\tfrac72-\tfrac{11}4$. Sinh viên thấy ngay khi $\varepsilon\to0$, điểm dừng tiến về $q_*$; đó là việc của "tham lam trong giới hạn".

**D. Cân bằng trực giác–chứng minh (`L06-2-18`).**
Lý do "ε-mềm tốt nhất" (Nhận xét 06.8) chưa có trên trang nào. Ở hàng "ε cố định", thay vế số "xe đua, $\varepsilon=\tfrac12$: $v(\mathrm M)=\tfrac{140}{67}$" (đã có ở `L06-2-09`) bằng "vì coi phần chọn đều là một phần của môi trường" (khoảng 47/50).

**E. Liên kết ví dụ–toán (`L06-2-02`, `L06-4-07`).**
- Ở `L06-2-02`, ghi ba ô của bảng $Q$ thành $G_0=\tfrac74$, $G_1=-\tfrac12$, $G_3=-10$. Công thức trong ô bảng không tính âm tiết, và mỗi số được nối về bảng lợi tức của `L06-1-06`.
- Ở `L06-4-07`, thêm một cột hẹp "$A_{t+1}$ của Sarsa", đọc từ hàng sau, để cột mục tiêu Sarsa tự kiểm được.

**F. Ý đồ của mạch; Cân bằng trực giác–chứng minh (`L06-4-00`, `L06-5-02`).**
- Dòng khóa: "với ε cố định, *tại điểm dừng*, hành vi của Sarsa thu không ít hơn hành vi của Q-learning".
- Cột "Giới hạn" của hàng Q-learning: "ε cố định, tại điểm dừng: hành vi không thu hơn Sarsa" (khoảng 79/80).
- Cột "Bảo đảm" của `L06-5-02` ("hội tụ với GLIE", "hội tụ với độ phủ") nên đổi thành "thêm GLIE: về $q_*$" và "thêm độ phủ: về $q_*$". Chữ "thêm" báo rằng còn điều kiện chung, đã đặt ở `L06-5-01` và `L06-5-03`.

**G. Mạch dẫn dắt (`L06-4-10`, `L06-4-11`).**
Đổi chỗ hai trang kề nhau: `L06-4-09` → `L06-4-11` → `L06-4-10` → `L06-4-12`. Trang ba cách đọc đi ngay sau định lý và vẫn ở trên bảng của lượt 1, cùng mạch với `L06-4-04`, `L06-4-05`. Trang thành tích ($\varepsilon=\tfrac23$) đi liền trang so sánh, nơi có hàng "chính sách được đánh giá". Không thêm trang, câu nối hai trang giữ nguyên. Phép đổi này nhỏ hơn đề xuất đã bị bác.

**H. Trực quan hóa (`L06-4-07`).**
Tô ba ô khác nhau theo hai kiểu, có chú thích ≤ 5 âm tiết:
- "đọc ô khác" (nền vàng) ở hàng (1, 2) và (2, 1);
- "bảng đã khác" (viền đậm) ở hàng (2, 0) và (2, 1).

Sinh viên tách được khác biệt của phép cập nhật khỏi hệ quả tích lũy, như đề xuất vòng trước.

**I. Mạch dẫn dắt (văn phong, yêu cầu "không có cụm cụt").**
- `L06-2-20`: "B sai: lấy ε. C sai: bỏ phần chọn đều. D sai: đảo tham lam." nên viết thành mệnh đề có động từ: "B coi ε là đáp số; C quên phần chọn đều; D đảo hành động tham lam."
- `L06-3-11`: thay dòng "A: cực đại hàng Nóng. C: … D: …" bằng một bảng nhỏ `Phương án | Mục tiêu đã dùng`. Trong ô ghi công thức: $2+\tfrac12\max(\tfrac34;-5)$; $2+\tfrac12(\tfrac34\cdot\tfrac34+\tfrac14\cdot(-5))$; $G_1=-3$. Ô công thức không tính âm tiết, và bảng báo trước ba cách đọc của `L06-4-11`.
- `L06-4-13`: "C sai: đảo vai." viết thành "C đảo vai hai mục tiêu." Câu hỏi thiếu bối cảnh chuyển nào. Thêm một công thức hiển thị ở đề (trang còn chỗ, mới có một), ví dụ $t=1:\ (\mathrm M,\mathrm{nh},2,\mathrm N),\ A_2:\ \mathrm{nh}\to\mathrm{ch}$, và rút lời đề còn "Câu hỏi: lượt 2, đổi $A_2$ như dòng trên: mục tiêu nào đổi?".
- `L06-1-08`: phương án "Lần đồng hạng sau." nên đọc được thành câu: "Khi hai ô đồng hạng lần nữa."

**J. Mạch dẫn dắt (tên được giải thích ở lần dùng đầu).**
- "Độ phủ": thêm "(độ phủ)" sau "chọn mọi cặp vô hạn lần" ở "Đầu vào:" của `L06-4-06` (khoảng 36/40).
- "Điểm dừng": "**Nhận xét.** Bảng ổn định (điểm dừng) là …" ở `L06-3-09` (khoảng 34).
- "DQN" ở `L06-1-10`: nhãn hàng trên hình thành "DQN: Q-learning, hành vi ε-tham lam". Nhãn này cũng là liên hệ thực tế của hai khái niệm ε-tham lam và hành vi–đích, đang chỉ có ở ghi chú diễn giả. Trang mới 12 âm tiết, còn nhiều chỗ.
- `L06-3-12`: "như trong Thuật toán 06.14" thay bằng "như trong SARSA". Số hiệu khối không xuất hiện ở đâu khác trên deck; tên listing thì có.
- `L06-3-07`: câu định nghĩa nên nói quan hệ riêng: "Điều kiện bước học của Bài 05, đặt riêng cho lần cập nhật thứ $n$ của từng cặp:" (độ dài tương đương câu cũ).

**K. Mạch dẫn dắt (nhãn ngoài danh sách được phép).**
- "Thay số:" ở `L06-2-07` → "**Ví dụ.**"
- "Tâm:" ở `L06-2-09` → "**Ký hiệu:** tâm nhận phần khai thác." (cùng số âm tiết)
- "Hình:" ở `L06-2-21` → câu đủ chủ vị "Hình bên là sơ đồ cập nhật (backup diagram) của Monte Carlo cho $v_\pi$."
- "Ví dụ:" (dấu hai chấm) ở `L06-2-01`, `L06-2-05`, `L06-4-03` → "**Ví dụ.**" theo danh sách.

**L. Trực quan hóa (mật độ ký hiệu nội dòng, luật "≤ 4 ký hiệu nội dòng").**
Mười hai trang vượt bốn theo cách đếm mọi `$…$` (storyboard §8, điểm 3): `L06-2-07` 10, `L06-3-12` 10, `L06-2-20` 9, `L06-3-11` 8, … Sửa được trong luật bằng cách chuyển phân số vào ô bảng hay vào công thức hiển thị:
- `L06-2-20`: đưa $Q(\mathrm M,\cdot)$ vào bảng hai ô như `L06-3-11`;
- `L06-2-07`: đưa "$\pi_{\mathrm{deu}}$, $\varepsilon=\tfrac12$, $\pi'$ chậm $\tfrac34$" vào dòng đầu của khối `aligned`.

Cách đọc luật thì hỏi tác giả (mục 7).

**M. Liên kết ví dụ–toán (`L06-2-17`).**
Ô $1/n^2$ thêm "nhanh ở Nóng không được thử lại". Bỏ hai nhãn "(ví dụ)", "(phi ví dụ)" trong cột lịch để bù, vì chữ "có"/"không" đã chỉ thuộc tính bị vi phạm (khoảng 75/80).

**N. Cân bằng trực giác–chứng minh (`L06-4-11`, `L06-5-05`).**
- "**Trực quan.** Hai mục tiêu cùng kỳ vọng; Sarsa kỳ vọng không mang nhiễu của việc rút $A_{t+1}$." (Nhận xét 06.26; khoảng 37/40)
- Ở `L06-5-05`, câu 1 có thể đổi sang cấu hình của bài thực hành (Tình huống 06.2): "Bài thực hành giữ $\varepsilon\ge0{,}05$ và $\alpha\ge0{,}05$. Định lý hội tụ nào còn áp dụng?" Câu này vận dụng sang tình huống mới, kiểm cả GLIE lẫn Robbins–Monro, và là liên hệ thực tế cho cụm điều kiện hội tụ mà vòng trước đề xuất. Độ dài tương đương câu cũ.

**O. Không trừ điểm; nhất quán của `storyboard-chung.md`.**
- §1.3, dòng 2 ("Tính phân phối ε-tham lam (ε-greedy), kiểm lớp ε-mềm.") khác §7, lệch 1 ("Cải thiện chính sách ε-tham lam … theo giá trị hành động.").
- §2, liên kết 1 → 2 dẫn "câu nối `L06-2-03`", nhưng trang đó đã bỏ câu nối.
- §1.5 và §1.8 hứa quan hệ Robbins–Monro với Bài 05 ở `L06-3-07`, chữ "(generalized policy iteration)" ở `L06-2-10` và dòng "Ký hiệu:" ở `L06-1-06`; mặt trang không còn các chữ đó.
- §1.11 viết "bốn khối", trong khi `L06-1-04` và hình có năm khối.

---

## 6. Gợi ý trình bày trực quan hơn, nhìn từ sinh viên

- **Một "băng" lượt 1 dùng chung.** Trục thời gian của lượt 1 ($2,1,2,-10$) đã có ở `L06-2-10`, `L06-3-01`, `L06-3-06`. Nên giữ đúng một kiểu vẽ (cùng vị trí chuyển, cùng màu ô) ở cả hình hai cách đọc `L06-4-04` và hình ba trường hợp `L06-3-06`. Sinh viên nhận ra "cùng lượt, khác cách đọc" bằng mắt.
- **Bảng $Q$ thu nhỏ có mũi tên tâm.** Ở các bảng kết quả 2×2 (`L06-2-13`, `L06-3-05`, `L06-4-07`), thêm một mũi tên nhỏ cạnh hàng Mát chỉ tâm của chính sách kế tiếp. Riêng `L06-2-14` để trống, vì câu hỏi dùng nó. Ba bảng đặt cạnh nhau sẽ kể được chuyện "Monte Carlo lùi về chậm, Sarsa chọn chậm, Q-learning giữ nhanh".
- **Hình ngưỡng là xương sống của nửa sau.** Hình ở `L06-3-09` đã mang ba câu chuyện: $\varepsilon=\tfrac12$ hai bên cùng chọn nhanh, $\varepsilon=\tfrac23$ Sarsa chọn chậm, $\varepsilon\to0$ về $q_*$. Có thể dùng lại bản thu nhỏ của nó ở `L06-4-10`, đánh dấu điểm $\tfrac12$ và $\tfrac23$, thay cho dòng chữ "Với $\varepsilon=\tfrac12$ …". Hình dùng lại không thêm ví dụ mới.

---

## 7. Câu hỏi cho tác giả

Các điểm dưới đây chỉ sửa được bằng cách trái một luật cố định hoặc cần tác giả quyết định. Chúng không tính vào điểm.

1. **Câu hỏi trung tâm** (`L06-1-11`, `L06-5-04`) giữ đúng chữ của ghi chú: "tìm một chính sách tốt". Bài toán ở `L06-1-05` lại ghi "gần $\pi_*$". Tác giả có muốn sửa câu trong ghi chú thành "… học một chính sách tiến tới tối ưu …" để hai chỗ khớp nhau không?
2. **Nguồn ứng dụng trên mặt trang** (`L06-1-10`). Yêu cầu "ứng dụng thực tế có nguồn" hiện được đáp ứng bằng ghi chú diễn giả và trang `L06-5-07`, theo `CLAUDE.md` của học phần (nguồn không lên mặt trang). Tác giả xác nhận cách này là đủ?
3. **Cách đọc luật "≤ 4 ký hiệu nội dòng"**: đếm mọi công thức nội dòng, hay chỉ ký hiệu mới? Mười hai trang phụ thuộc vào câu trả lời (mục 5, L).
4. **Bài tập 06.6** của ghi chú: câu (a) và (c) đã sửa trên `L06-4-15` để đề không hỏi lại số đã in. Tác giả có đồng ý sửa ghi chú theo không?
5. **Trang `L06-4-02`** định nghĩa cùng lúc cặp "hành vi/đích" và cặp "theo/khác chính sách". Nếu tính là hai phần tử mới thì vượt giới hạn một phần tử mỗi trang. Tách ra phải bỏ một trang khác, vì deck đã ở trần 72. Tác giả có coi hai cặp này là một khái niệm không?

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do của từng mạch kể lại được từ trang mở mạch và các trang giới hạn có số (`L06-1-09`, `L06-3-01`, `L06-4-01`), nhưng phần Kể lại còn chỗ hụt và bài toán chưa có phi ví dụ trên mặt trang (`L06-1-05`), nên chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ba thuật toán kể được bằng lời, khớp listing và chạy tay, nhưng listing Monte Carlo không gọi hàm chọn hành động (`L06-2-12`) và vì sao GLIE đưa Sarsa về $q_*$ chưa có trên trang (`L06-3-08`). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đúng đủ mười bước, không trang thừa, còn một chỗ chuyển thiếu lý do (`L06-4-10` → `L06-4-11`), sự đảo chiều sau lượt 2 chưa được nói ra (`L06-2-20`), cùng vài cụm cụt và nhãn ngoài danh sách. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các hình mới mang ý chính và tự đọc được, còn `L06-4-07` không tách hai nguyên nhân khác biệt và mười hai trang dày công thức nội dòng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức trung tâm có nhãn số hạng và dòng thay số, còn số không có đường tính ở `L06-2-02` và `L06-1-07`, và ô $1/n^2$ của `L06-2-17` thiếu lý do trên xe đua. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 06.7, GLIE, Định lý 06.24 có cả trực giác lẫn ý tưởng chứng minh, nhưng Định lý 06.18 và kết luận "ε-mềm tốt nhất" (Nhận xét 06.8) chưa có lý do trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: hầu hết các bước của listing gắn với một tính chất (ε-tham lam, lần ghé đầu, $1/N$, chọn trước hay sau cập nhật), còn lời gọi hàm chọn ở `L06-2-12` và chỗ mệnh đề cải thiện không áp cho bảng mẫu chưa hiện trên trang. |
