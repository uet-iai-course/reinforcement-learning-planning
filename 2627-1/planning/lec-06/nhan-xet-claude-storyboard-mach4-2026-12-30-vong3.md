# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 26 trang (L06-4-00, L06-4-17, L06-4-02, L06-4-03, L06-4-04, L06-4-11, L06-4-01, L06-4-05, L06-3-05, L06-4-07, L06-4-08, L06-4-06, L06-2-13, L06-3-11, L06-4-10, L06-4-09, L06-3-08, L06-4-12, L06-3-10, L06-4-13, L06-4-14, L06-3-04, L06-4-15, L06-2-09, L06-3-09, L06-4-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Q-learning: học khác chính sách", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Mình đã đọc xong storyboard, nhận xét trước, phần chung và các mục §3.3–§4.4 cùng Bài tập 06.6 của ghi chú, và đã tính lại các số. Báo cáo ở dưới.

# Nhận xét storyboard mạch 4 "Q-learning: học khác chính sách" (Bài 06), bản sau chỉnh sửa lần hai

**Phạm vi đọc:** `storyboard-mach.md` (18 trang, `L06-4-00` đến `L06-4-17`), `storyboard-chung.md`, `ghi-chu.md` (§3.3, §4.1–§4.4, Bài tập 06.6) và `nhan-xet-truoc.md`.

**Các số đã tính lại, tất cả khớp ghi chú:**
- bảy hàng chạy tay của hai thuật toán ở `L06-4-07`, cùng bảng Sarsa trung gian $Q(\mathrm M,\mathrm{nh})=\tfrac32$ sau lượt 1;
- nghiệm của hai hệ Bellman: $(\tfrac{32}{17};-\tfrac{48}{17})$ và $(\tfrac{34}{19};-\tfrac{54}{19})$;
- hai hàng $q$ ở `L06-4-16`;
- các giá trị $\tfrac{73}{32}$ và $\tfrac{105}{64}$;
- hai mục tiêu ở lời giải `L06-4-13`.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và mô tả hình.*

### 1.1 Ý đồ của mạch

Ở mạch trước, Sarsa với ε = 2/3 giữ cố định dừng ở một bảng chọn chậm ở Mát. Theo giá trị tối ưu thì phải lái nhanh (`L06-4-01`, hai cặp thanh). Sarsa đánh giá chính sách đang thăm dò, trong khi cái cần là đánh giá chính sách tham lam, dù dữ liệu vẫn do chính sách thăm dò sinh ra. Mạch này tách hai vai của chính sách: hành vi sinh dữ liệu, đích được mục tiêu đánh giá. Khi lấy đích tham lam, bảng học được $q_*$ trong lúc xe vẫn thăm dò. Cái giá là trong lúc học, hành vi thu được ít hơn của Sarsa.

**Không rút ra được từ trang chiếu:**
- **`L06-4-01`:** vì sao chính sách cần đánh giá là chính sách *tham lam*. Ý "sau khi học thì tắt thăm dò" chỉ xuất hiện ở câu nối `L06-4-08`, bảy trang sau.
- **`L06-4-01`, `L06-4-09`:** vì sao không giảm ε dần (GLIE) để Sarsa về $q_*$. Điểm khác quyết định, "Q-learning không cần GLIE, ε cố định vẫn đủ", không có trên mặt trang nào của mạch. Cụm "hành vi tùy ý" cũng không có, dù mục Số đếm của `L06-4-09` ghi là "giữ trên mặt trang".
- **`L06-4-10`:** điều kiện "với ε nhỏ thì hai bên cùng chọn". Dòng ε = ½ đã chuyển sang ghi chú diễn giả, nên mặt trang của mạch không còn vế này.

### 1.2 Các phương pháp

**Hành vi và đích (`L06-4-02`, `L06-4-03`).**
- Hành vi chọn hành động, đích được đánh giá. Học khác chính sách là đánh giá đích từ dữ liệu của hành vi.
- Ví dụ: Sarsa và Monte Carlo của Bài 05 có hành vi trùng đích.
- Phi ví dụ: lấy trung bình lợi tức của các lượt chọn đều thì không đánh giá được $\pi_1$, vì lợi tức chứa các hành động chọn đều.

**Không rút ra được từ trang chiếu:**
- **`L06-4-02`:** mục 3 viết "dữ liệu của $b\ne\pi$", mục 4 viết "học theo chính sách: $b=\pi$". Đọc như vậy thì hai loại *loại trừ nhau*. Mình không thấy học theo chính sách là trường hợp riêng của học khác chính sách, trái với ghi chú ("$b$ được phép khác $\pi$"; "trường hợp riêng $b=\pi$").
- **`L06-4-03`:** hai ví dụ đều là học *theo* chính sách. Ví dụ dương của khái niệm chính (học khác chính sách) không có trên trang này. Ở `L06-4-04` cũng không có chữ nào nói "Q-learning: $b$ ε-tham lam, $\pi$ tham lam".
- Liên hệ thực tế của khái niệm (DQN dùng lại các chuyển cũ đã lưu) không có trên mặt trang nào.

**Q-learning (`L06-4-04` đến `L06-4-09`).**
- *Ý tưởng:* xe vẫn thăm dò. Khi cập nhật, thuật toán đọc ô lớn nhất của hàng trạng thái kế tiếp, như thể từ đó trở đi xe chọn tham lam.
- *Các bước:*
  1. Xe chọn hành động theo hành vi ε-tham lam.
  2. Xe nhận thưởng và trạng thái mới.
  3. Nếu trạng thái mới là kết thúc, mục tiêu là phần thưởng. Nếu chưa, mục tiêu là phần thưởng cộng chiết khấu của ô lớn nhất ở hàng mới. Nếu lượt bị cắt, mục tiêu vẫn cộng phần đó.
  4. Ô vừa đi được kéo về phía mục tiêu, theo bước học.
  5. Chỉ sau đó mới chọn hành động kế tiếp, vì mục tiêu không cần nó.
  6. Học xong thì dùng chính sách tham lam.
- *Vì sao giải được vấn đề:* `L06-4-05` nói phân phối của chuyển khi biết cặp không phụ thuộc hành vi. Vì vậy, khi bảng bằng $q_*$, mục tiêu có kỳ vọng $q_*$ dù hành vi là gì. Ý này ghép với phi ví dụ ở `L06-4-03` thì mình tự gỡ được: lợi tức cả lượt chứa hành động của hành vi, còn mục tiêu một bước thì không.
- *Khác Sarsa:* trên cùng hàng Nóng (chậm 3/4, nhanh 0), Sarsa đọc ô nhanh vì hành vi vừa chọn nhanh, còn Q-learning đọc ô 3/4.

**Không rút ra được từ trang chiếu:**
- **`L06-4-04`:** từ phương trình Bellman tối ưu (kỳ vọng, $q_*$) sang mục tiêu (một mẫu, bảng $Q$) có hai phép thay, nhưng trang không nói ra.
- **`L06-4-04`:** vì sao hàng Nóng là $(\tfrac34;0)$ và vì sao Sarsa với Q-learning dùng chung một hàng. Mình phải nhớ lại chạy tay của mạch 3.
- **`L06-4-04`:** nhãn "đích chọn chậm" chỉ đúng cho Q-learning. Với Sarsa, đích cũng là hành vi.
- **`L06-4-05`:** số 1 trong $1+\tfrac12(\tfrac{19}8-1)$ là giá trị cũ của ô (Mát, nhanh), nhưng không có trên hình hay trên trang.
- **`L06-4-07`:** cột Sarsa hàng (2, 0) là $1+\tfrac12\cdot\tfrac32$. Số $\tfrac32$ là ô (Mát, nhanh) của bảng Sarsa sau lượt 1, mà trang không in, nên mình phải lật lại mạch 3.
- **`L06-4-07`:** sau hai lượt, Sarsa tham lam chọn chậm ở Mát, giống hệt giới hạn ở `L06-4-01`. Nhưng ở đây ε = ½, và theo ghi chú thì với ε = ½ điểm dừng của *cả hai* chọn nhanh. Mặt trang không nói hai bảng này chưa là điểm dừng (bước học hằng), nên mình dễ kết luận "Sarsa luôn học chậm, Q-learning tốt hơn".

**Sarsa kỳ vọng (`L06-4-11`).**
- *Ý tưởng:* lấy trung bình cả hàng kế tiếp theo xác suất của chính sách đích, thay cho việc đọc một ô.
- *Các bước:* nhân ô chậm 3/4 với xác suất 3/4 và ô nhanh 0 với xác suất 1/4, cộng lại, chiết khấu, cộng thưởng, rồi kéo ô cũ về phía mục tiêu.
- *Quan hệ với hai thuật toán kia:* đích tham lam cho Q-learning; Sarsa lấy một mẫu của tổng, cùng kỳ vọng.

**Không rút ra được từ trang chiếu (`L06-4-11`):**
- Nguồn của (3/4; 1/4) là ε = ½ và tâm chậm ở Nóng. Mình phải tự nhớ lại.
- Sarsa kỳ vọng hơn Sarsa ở chỗ nào (bớt nhiễu do rút hành động).
- "Ba thuật toán" ở câu nối là ba thuật toán nào? Trang trước so Sarsa với Q-learning, bảng sau so Monte Carlo, Sarsa và Q-learning, còn trang này mới giới thiệu Sarsa kỳ vọng.

**Hội tụ và thành tích (`L06-4-09`, `L06-4-10`, `L06-4-15` đến `L06-4-17`).**
- Bảng về $q_*$ nếu mọi cặp được cập nhật vô hạn lần và bước học thỏa Robbins–Monro theo cặp.
- Ở điểm dừng với ε = 2/3, hành vi của Sarsa là chính sách ε-mềm tốt nhất. Hành vi của Q-learning tới Nóng thường hơn và chịu phạt nhiều hơn.
- Tắt thăm dò thì Q-learning thu 7/2, Sarsa thu 2. Lời giải cho 32/17 so với 34/19.

**Không rút ra được từ trang chiếu:**
- **`L06-4-10`:** bước "hành vi của Q-learning cũng là ε-mềm, nên thu không hơn" không được viết ra. Trang không có câu kết luận nào; mình phải ghép câu nối với hình.
- **`L06-4-16`:** câu (b) có $v=(\tfrac{34}{19};-\tfrac{54}{19})$ mà không có hệ phương trình, nên mình phải tự đổi xác suất ở Mát.
- **`L06-4-17`:** câu (c) hỏi "nhờ giả thiết nào?" nhưng lời giải chỉ nêu độ phủ, thiếu giả thiết nền và bước học.

### 1.3 Các công thức chính

- **Bellman tối ưu (`L06-4-04`):** giá trị tối ưu của cặp bằng trung bình, theo kết quả môi trường trả, của thưởng một bước cộng chiết khấu của giá trị tốt nhất ở trạng thái kế tiếp. *Không rút ra được từ trang chiếu:* kỳ vọng ứng với một chuyển quan sát được, còn $q_*$ ứng với hàng bảng $Q$.
- **Mục tiêu Q-learning (`L06-4-05`):**
  - (1) là thưởng vừa nhận; (2) là chiết khấu của ô lớn nhất ở hàng kế tiếp.
  - Thay số $2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$, rồi ô cũ cộng $\alpha=\tfrac12$ nhân khoảng cách, ra $\tfrac{27}{16}$.
  - *Không rút ra được từ trang chiếu:* số 1 là giá trị cũ của ô.
- **Bảng trường hợp (`L06-4-08`):** đủ nghĩa.
- **Khung mục tiêu (`L06-4-11`):** (1) là xác suất của chính sách đích ở trạng thái kế tiếp, dùng để lấy tổng có trọng số của hàng. Thay số làm lại được. *Không rút ra được từ trang chiếu:* nguồn (3/4; 1/4), và quan hệ "tham lam = ε-tham lam với ε = 0".
- **Định lý (`L06-4-09`):** bảng tiến về $q_*$ hầu chắc chắn; mục tiêu là mẫu của toán tử Bellman tối ưu, một toán tử co. *Không rút ra được từ trang chiếu:* hành vi được phép là gì (bất kỳ, kể cả ε cố định), và phép co làm gì với sai số.
- **Hệ Bellman (`L06-4-16`):** 2/3 và 1/3 là xác suất chọn; 1/4 là γ nhân xác suất chuyển. Làm lại được cho (a), chưa làm lại được cho (b).

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| `L06-4-02` mục 3 nêu nghĩa chính "đánh giá π từ dữ liệu của b" | Đã làm, **sinh lỗi mới** | Có vế "đánh giá π", nhưng "$b\ne\pi$" làm mất quan hệ trường hợp riêng (mục 4.1). |
| `L06-4-03` phi ví dụ nêu lý do "lợi tức chứa các hành động chọn đều" | Đã làm, tốt | Phi ví dụ giờ vi phạm đúng thuộc tính "đánh giá π" và dọn đường cho mục tiêu một bước. |
| `L06-4-05` "Trực quan.": phân phối chuyển không phụ thuộc hành vi | Đã làm, tốt | Mâu thuẫn "dữ liệu của chính sách khác" được gỡ ngay sau khi nảy ra. Đây là bước tiến chính của bản này. |
| `L06-4-08`: câu "đánh giá bằng tham lam, tắt thăm dò" | Đã làm | |
| `L06-4-08`: liên hệ DQN lên mặt trang | Chưa làm | Khung khái niệm vẫn thiếu liên hệ thực tế trên mặt trang. |
| Hình `two-reads`: nhãn "đích tham lam", "hai bảng còn trùng", ô cũ = 1, hai phép thay, giá trị mới | Chưa làm | Còn ba chỗ "không rút ra được" ở `L06-4-04`, `L06-4-05`. |
| Nhãn $\alpha$ trong dòng thay số `L06-4-05` | Đã làm | |
| Câu "Q-learning tương tự Sarsa…" đủ chủ vị | Đã làm | |
| Cột Sarsa ghi biểu thức ở `L06-4-07` | Đã làm | Thêm hai kiểu tô "đọc ô khác" và "bảng đã khác" là cải tiến tốt. Còn thiếu $\tfrac32$ của bảng Sarsa. |
| Dòng "chưa là điểm dừng" ở `L06-4-07` | Chưa làm (ghi chú diễn giả) | Rủi ro hiểu sai giờ nặng hơn, vì dòng ε = ½ cũng đã rời `L06-4-10`. |
| `L06-4-09` gọi tên độ phủ | Làm một phần | Độ phủ được gọi tên ở `L06-4-06` và `L06-4-09`. Câu "không cần GLIE, ε cố định vẫn đủ" và cụm "hành vi tùy ý" không có trên mặt trang. |
| `L06-4-09` "Ý tưởng chứng minh" thành câu, nói tác dụng của phép co | Làm một phần | Đã có nhãn đúng. "một toán tử co" vẫn là đồng vị ngữ, chưa nói sai số giảm. |
| `L06-4-10` dòng lý do "ε-mềm tốt nhất" | Đã làm | Còn thiếu vế "hành vi của Q-learning cũng ε-mềm, nên…" và một câu kết luận. |
| `L06-4-10` dòng ε = ½ | **Lùi lại** | Bị bỏ trong lượt mật độ. Vế "ε nhỏ thì hai bên cùng chọn" của ranh giới không còn trên mặt trang. |
| `L06-4-11`: chú giải gọi tên chính sách đích | Đã làm | |
| `L06-4-11`: ghi "(ε = 0)", nguồn (3/4; 1/4), tính chất "bớt nhiễu" | Chưa làm | |
| `L06-4-11`: câu nối có lý do | Làm một phần | Có vế "chỉ khác mục tiêu", nhưng vế sau "cùng bước $t=2$ của lượt 1" là cụm cụt. Khung $Q\leftarrow Q+\alpha(Y-Q)$, mà `storyboard-chung.md` §1.4 hứa đặt ở trang này, chưa có. |
| `L06-4-15`: "chính sách tâm", giữ vế tham lam ở (c) | Đã làm | |
| `L06-4-16`: cột chuẩn dừng | Đã làm, tốt | |
| `L06-4-17`: trỏ "tâm π_ch", "tâm π_1"; (c) gọi tên độ phủ | Đã làm | Mắt xích tới $\tfrac{34}{19}$ giờ đọc được. (c) còn thiếu hai giả thiết. |
| `L06-4-01`: thêm lý do "sau khi học, xe chạy tham lam" | Chưa làm | |
| `L06-4-06`: lý do chọn sau cập nhật, chú thích "đích tham lam" | Đã làm, tốt | |
| `L06-4-13`: dữ liệu ở dòng hiển thị, lý do loại thành câu | Đã làm | Còn mơ hồ "mục tiêu nào" là mục tiêu của chuyển nào (mục 4.6). |
| Nhãn dấu chấm; ô Monte Carlo "kể cả với GLIE"; "bảng khởi tạo" | Đã làm | |

**Tóm lại:** nhóm ưu tiên 1 (gỡ mâu thuẫn hành vi–đích, lý do cái giá) đã làm tốt. Còn ba việc:
- một lỗi mới ở định nghĩa;
- một chỗ lùi lại (mất điều kiện ε nhỏ);
- nhóm đề xuất về hình `two-reads` và câu "không cần GLIE", hầu như chưa làm.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

Mạch 1–3 chỉ kiểm được theo bảng ánh xạ ở `storyboard-chung.md` §1.5. Mạch 4 kiểm từng trang.

| Bước | Trang | Kết quả |
|---|---|---|
| 1 Bài toán | `L06-1-05` | Đạt theo bản đồ (tìm $\pi_*$ khi không biết $p$). Hai giới hạn của Bài 05 nằm ở cột đầu vào của mạch 1 và `L06-1-07`. Khi dựng cần kiểm câu "dự đoán chỉ đánh giá chính sách cố định" có trên mặt trang. |
| 2 Ví dụ | `L06-1-06` đến `L06-1-09` | Đạt: xe đua, γ = ½, hai lượt. |
| 3 Ứng dụng có nguồn | `L06-1-10` | Vị trí đúng; nguồn ở ghi chú diễn giả, kiểm khi dựng. |
| 4 Tính chất | `L06-2-01` đến `L06-2-09` | Đạt: cần $q$ thay $v$, phải thăm dò, cải thiện trong lớp ε-mềm, tham lam là ε-tham lam với ε = 0. |
| 5 Ý tưởng và một cập nhật | `L06-2-10`, `L06-2-11`; `L06-3-02`; `L06-4-04`, `L06-4-05` | Đạt. |
| 6 Listing rồi chạy tay | `L06-2-12`→`13`; `L06-3-04`→`05`; `L06-4-06`→`07` | Đạt. |
| 7 Cài đặt | `L06-2-15`, `L06-3-06`, `L06-4-08` | Đạt, không mã. |
| 8 Đánh giá | `L06-2-16` đến `19`; `L06-3-07` đến `10`; `L06-4-09` đến `12` | Đạt về thành phần. Ở mạch 4, hội tụ có nhưng thiếu vế quyết định "không cần GLIE"; chệch–phương sai của mục tiêu không có trên mặt trang (vòng rút gọn không bắt buộc, xem 4.5). |
| 9 Cải tiến mở bằng giới hạn có số | `L06-3-01`, `L06-4-01` | Đạt. |
| 10 Câu hỏi, bài tập | `L06-4-13`; `L06-4-14`; `L06-4-15` đến `L06-4-17` | Đạt: bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. |

**Điểm trừ "Mạch dẫn dắt":**
1. **`L06-4-10` → `L06-4-11`.** Sau trang thành tích ở ε = 2/3, mạch quay về một cập nhật với ε = ½ và giới thiệu thuật toán mới giữa khối đánh giá. Câu nối chỉ nói "chỉ khác mục tiêu". Cách sửa ở mục 4.5.
2. **`L06-4-07` → `L06-4-09`/`L06-4-10`.** Không có cầu nối giữa kết quả sau hai lượt (bước học hằng, ε = ½) và điểm dừng hay giới hạn hội tụ. Cách sửa ở mục 4.2.
3. **`L06-4-01`.** Trang mở mạch nêu nhu cầu, nhưng chưa nêu vì sao không giảm ε dần (GLIE). Sinh viên tới `L06-4-12` mới thấy, và chỉ thấy ngầm, rằng Q-learning khác Sarsa ở điều kiện hội tụ. Cách sửa ở mục 4.3 và 4.7.

---

## 4. Góp ý ưu tiên

### 4.1 Sửa định nghĩa để giữ quan hệ trường hợp riêng (`L06-4-02`, `L06-4-03`, `L06-4-04`)

*Tiêu chí:* Ý đồ của mạch, Hiểu trực quan thuật toán. Đây là yêu cầu chung của tác giả.

- **`L06-4-02`, mục 3 và 4.** Sửa thành:
  - "Học khác chính sách (off-policy): đánh giá $\pi$ từ dữ liệu của $b$; $b$ được phép khác $\pi$."
  - "Học theo chính sách (on-policy): trường hợp riêng $b=\pi$."

  Trang vẫn có 4 ký hiệu nội dòng, nhưng tăng khoảng 5 âm tiết so với trần 40. Bù bằng cách rút mục 2 thành "Chính sách đích (target policy) $\pi$: chính sách mà mục tiêu đánh giá." (cũng giúp nghĩa rõ hơn "được đánh giá" không chủ thể), hoặc bỏ "(off-policy)/(on-policy)" nếu các tên này đã chú ở `L06-1-03`. Đo lại.
- **`L06-4-04`, hình `two-reads`: biến trang ý tưởng thành ví dụ dương của học khác chính sách**, không thêm âm tiết vì mỗi nhãn ≤ 5 âm tiết:
  - mũi tên nét đứt: "hành vi $b$: nhanh";
  - mũi tên nét liền: "đích tham lam: chậm" (thay "đích chọn chậm", vốn sai với Sarsa);
  - dưới kết quả Sarsa: "Sarsa: $b=\pi$"; dưới kết quả Q-learning: "Q-learning: $b\ne\pi$".

  Như vậy khung "định nghĩa → ví dụ" có đủ ví dụ cho cả hai loại, và quan hệ riêng–tổng quát hiện ngay trên hình.
- **`L06-4-08`, liên hệ thực tế lên mặt trang.** Thay câu "Cực đại chỉ trên hành động hợp lệ." (vốn thiếu động từ) bằng "DQN dùng lại các chuyển cũ đã lưu, vì mục tiêu chỉ cần một chuyển (Sutton và Barto 2018)." Ý "hành động hợp lệ" chuyển vào ô bảng, viết $\max_{a'\in\mathcal A(S_{t+1})}$; công thức trong ô không tốn âm tiết. Trang khoảng 40.
- **`L06-4-03`, phi ví dụ (nhỏ).** Gộp "kỳ vọng $\tfrac{24}{17}\ne\tfrac72$" thành một công thức $v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}\ne v_{\pi_1}(\mathrm M)=\tfrac72$. Vẫn là một ký hiệu nội dòng, và hai số có nghĩa.

### 4.2 Tách kết quả sau hai lượt khỏi điểm dừng, khôi phục điều kiện ε nhỏ (`L06-4-07`, `L06-4-10`)

*Tiêu chí:* Ý đồ của mạch, Cân bằng trực giác–chứng minh, ranh giới "không khẳng định Q-learning tốt hơn khi thiếu điều kiện". Đây là chỗ dễ hiểu sai nhất còn lại: ở `L06-4-07`, Sarsa với ε = ½ cho tham lam $\pi_{\mathrm{ch}}$, đúng như giới hạn ε = 2/3 của `L06-4-01`. Trong khi đó, ở ε = ½ hai điểm dừng cùng chọn nhanh.

- **`L06-4-07`.** Đổi chú thích chung của hai bảng kết quả thành "Sau hai lượt, chưa là điểm dừng" (tăng 4 âm tiết, trang khoảng 39).
- **`L06-4-07`, cột Sarsa.** Ghi ô được đọc ngay trong biểu thức, vì số trong ô bảng không tính: hàng (2, 0) là $1+\tfrac12\,Q(\mathrm M,\mathrm{nh})=1+\tfrac12\cdot\tfrac32$; hàng (2, 1) là $2+\tfrac12\,Q(\mathrm N,\mathrm{nh})=2+\tfrac12\cdot(-5)$. Số $\tfrac32$ của bảng Sarsa khi đó có nguồn, và kiểu tô "bảng đã khác" có nghĩa cụ thể.
- **`L06-4-10`, viết lại phần chữ** (hình giữ nguyên, hình đã mang ý rủi ro):
  - câu nối: "Với ε = 2/3, hành vi của Sarsa tại điểm dừng là chính sách ε-mềm tốt nhất, nên thu không ít hơn hành vi của Q-learning." (khoảng 28 âm tiết)
  - dòng thứ hai: "Với ε = ½, hai tâm cùng là $\pi_1$." (khoảng 7)

  Cộng khoảng 35, dưới trần 40. Câu "tới Nóng thường hơn…" bỏ được vì cạnh tô đậm và nhánh đỏ trên hình nói đúng ý đó; nếu còn chỗ thì giữ bản rút gọn. Trang khi đó có kết luận có điều kiện ở cả hai vế, đúng yêu cầu ranh giới.

### 4.3 Đưa vế "không cần GLIE" lên mặt trang (`L06-4-09`, `L06-4-12`, `L06-4-17`)

*Tiêu chí:* Ý đồ của mạch, Cân bằng trực giác–chứng minh.

- **`L06-4-09`.** Sửa "Giả thiết:" thành "giả thiết nền; hành vi bất kỳ, miễn mọi cặp được cập nhật vô hạn lần (độ phủ); bước học Robbins–Monro theo cặp." Sửa "Kết luận:" thành "$\tD{Q_t}\to\tD{q_*}$ hầu chắc chắn, kể cả khi ε cố định." Để giữ trần 50, rút "Ý tưởng chứng minh." thành "Mục tiêu là mẫu của toán tử Bellman tối ưu; toán tử này co, nên sai số cực đại giảm." Câu này dài tương đương câu cũ nhưng đủ chủ vị và nói được phép co làm gì. Đo lại; nếu vẫn vượt, bỏ cụm "hành vi bất kỳ, miễn" và giữ "kể cả khi ε cố định".
- **`L06-4-12`, ô "Hội tụ về $q_*$" của cột Q-learning.** Đổi thành "độ phủ (ε cố định đủ), Robbins–Monro theo cặp" (khoảng 4 âm tiết, trang khoảng 79 ≤ 80). Đặt cạnh ô "GLIE" của Sarsa, sinh viên thấy được chỗ khác quyết định.
- **`L06-4-17`, câu (c).** Viết "(c) Giả thiết nền thỏa; bước học theo đề; ε > 0 và Nóng tới được từ Mát nên có độ phủ. Không cần GLIE: bảng về $q_*$, tham lam là $\pi_1$." Đề hỏi "nhờ giả thiết nào", nên lời giải phải nêu đủ ba giả thiết. Trang khoảng 40; đo lại.

### 4.4 Hình `two-reads` và trang mục tiêu (`L06-4-04`, `L06-4-05`)

*Tiêu chí:* Liên kết ví dụ–toán, Trực quan hóa. Mỗi nhãn dưới đây ≤ 5 âm tiết.

- Cạnh hàng Nóng thêm "hai bảng còn trùng" và "sau $t=1$". Thêm ô "Mát, nhanh: 1" bên trái hình, nhãn "ô cũ". Số 1 ở `L06-4-05` khi đó có nguồn.
- Hai đường nét chấm nối dòng "Nhắc lại:" xuống hình: từ $\mathbb E[\cdot]$ tới mũi tên Mát → Nóng, nhãn "một mẫu"; từ $\max_{a'}q_*$ tới hàng Nóng, nhãn "bảng thay $q_*$". Đây là hai phép thay mà sinh viên chưa tự đọc được.
- Ở cột phải, thêm giá trị mới cạnh mỗi mục tiêu: Sarsa $\tfrac32$, Q-learning $\tfrac{27}{16}$.

### 4.5 Đặt lại `L06-4-11` trong khối đánh giá

*Tiêu chí:* Mạch dẫn dắt, Liên kết ví dụ–toán, quan hệ tổng quát–riêng.

- **Thứ tự (không thêm trang).** Đổi chỗ `L06-4-10` và `L06-4-11`, để thứ tự đánh giá thành hội tụ → khung mục tiêu → thành tích → so sánh.
  - Sau "Ý tưởng chứng minh" (mục tiêu lấy mẫu toán tử Bellman tối ưu), trang khung mục tiêu cho thấy: đổi chính sách đích thì đổi điểm hội tụ. Đích tham lam cho $q_*$; đích ε-tham lam cho giá trị của chính sách đang thăm dò. Đây đúng là hai "điểm dừng" mà trang thành tích so sánh ngay sau đó.
  - Câu nối của `L06-4-11` khi đó có lý do thật: "Sarsa và Q-learning cùng cập nhật $Q\leftarrow Q+\alpha(Y-Q)$, chỉ khác chính sách đích khi đọc hàng kế tiếp." Câu này thay câu nối hiện tại (có cụm cụt "cùng bước $t=2$ của lượt 1"), và đưa lên trang khung cập nhật chung mà `storyboard-chung.md` §1.4 hứa đặt ở đây. Bối cảnh "lượt 1, $t=2$" chuyển thành nhãn hình "hàng Nóng, $t=2$".
  - Kiểm lại `order_check.py`: cả hai trang đều mang `danh-gia`, nên đổi chỗ không phạm máy kiểm.
- **Chú giải (1).** Thêm "tham lam (ε = 0) cho Q-learning" để nối với `L06-2-05`.
- **Hình trọng số.** Thêm nhãn "ε = ½, tâm chậm" cạnh cặp (3/4; 1/4).
- **"Trực quan."** Viết "Sarsa lấy một mẫu của tổng: cùng kỳ vọng, thêm nhiễu do rút hành động." Đây là tính chất duy nhất cho thấy Sarsa kỳ vọng đáng có mặt. Nếu trang vượt trần, bù bằng phần câu nối đã rút gọn ở trên.

### 4.6 Câu hỏi và lời giải bài tổng hợp

- **`L06-4-13`.** "mục tiêu nào đổi?" mơ hồ: đổi $A_2$ cũng đổi cả chuyển $t=2$, nên mục tiêu ở $t=2$ của cả hai thuật toán đều đổi. Sửa thành "**Câu hỏi:** ở lượt 2, nếu $A_2$ đổi như dòng trên, mục tiêu của chuyển $t=1$ đổi ở thuật toán nào?" Bù âm tiết bằng cách rút câu loại phương án thành "A sai: Sarsa đọc ô của $A_2$. C, D sai: Q-learning đọc ô lớn nhất."
- **`L06-4-16`.** Thêm một dòng thứ ba vào khối `aligned` đang có (vẫn là một công thức hiển thị, không tốn âm tiết): $v(\mathrm M)=\tfrac13(\tA1+\tB{\tfrac12}v(\mathrm M))+\tfrac23(\tA2+\tB{\tfrac14}v(\mathrm M)+\tB{\tfrac14}v(\mathrm N))$, ghi chú giải dòng là "(b)" ở chữ ngoài KaTeX. Số $\tfrac{34}{19}$ khi đó có đường tính.

### 4.7 Các chỗ nhỏ khác

- **`L06-4-00`, khóa 4.** Khóa hiện tại chỉ nêu vế có lợi cho Sarsa. Đề xuất: "với ε cố định: khi học Sarsa thu không ít hơn, sau khi học Q-learning không kém". Khóa 3 dùng "độ phủ" trước khi được định nghĩa; có thể viết "mọi cặp được thử vô hạn lần và điều kiện bước học".
- **`L06-4-01`.** Viết dòng cuối thành "Sau khi học, xe chạy tham lam; cần một mục tiêu đánh giá chính sách đó từ dữ liệu của chính sách đang thăm dò." (trang khoảng 36).
- **`L06-4-14`.** "phá hòa tất định" có thể là lần đầu lên mặt trang; kiểm mạch 2 đã giải thích chưa, nếu chưa thì viết "chọn cùng một hành động khi đồng hạng".

---

## 5. Kiểm yêu cầu của tác giả và ranh giới với Bài 02–05

- **Trang tiêu đề mạch:** năm khóa là kiến thức thu được, không huy hiệu số. Khóa 4 cần thêm vế cân bằng (4.7).
- **Khung khái niệm hành vi–đích:**
  - định nghĩa ở `L06-4-02`: sai quan hệ riêng (4.1);
  - ví dụ ở `L06-4-03`: chỉ có học theo chính sách;
  - phi ví dụ: tốt;
  - tính chất ("Trực quan." `L06-4-05`): tốt;
  - liên hệ thực tế: chưa có trên mặt trang.
- **Quan hệ tổng quát–riêng:** "$b=\pi$" có trên trang nhưng không còn là trường hợp riêng; "tham lam = ε-tham lam với ε = 0" chưa có ở `L06-4-11`.
- **Câu đủ nghĩa:** còn các cụm ở `L06-4-08` ("Cực đại chỉ trên…"), `L06-4-11` (vế sau câu nối), `L06-4-13` ("lượt 2, đổi $A_2$ như dòng trên"), `L06-4-09` ("một toán tử co").
- **Giả thiết hội tụ:** đúng như ghi chú ở cả Sarsa (GLIE, Robbins–Monro theo cặp) và Q-learning (giả thiết nền, độ phủ, Robbins–Monro theo cặp). Monte Carlo ghi "chưa có định lý, kể cả với GLIE". Thiếu vế "kể cả ε cố định" (4.3).
- **Không khẳng định "Q-learning tốt hơn" khi thiếu điều kiện:** vế ε lớn có ở `L06-4-10` và `L06-4-17`; vế ε nhỏ đã mất (4.2).
- **Ranh giới:** chỉ nhắc lại phương trình Bellman tối ưu ("Nhắc lại:") và toán tử Bellman tối ưu; không định nghĩa lại $q_*$, TD(0) hay bước học. Đạt.
- **Mã nội bộ, nhãn, "chúng ta":** đạt.

---

## 6. Câu hỏi cho tác giả

1. **Sarsa kỳ vọng và thiên lệch cực đại.** Nếu tác giả muốn Sarsa kỳ vọng đi đủ khung khái niệm, hoặc muốn có một trang "chệch–phương sai" riêng cho ba mục tiêu (thiên lệch cực đại của Q-learning, nhiễu do rút hành động của Sarsa), thì phải thêm trang, mà deck đang ở trần 72. Mục 4.5 là bản tối thiểu trong luật; không tính vào điểm.
2. **Quyết định ẩn $\tfrac{32}{17}$ so với $\tfrac{34}{19}$ khỏi `L06-4-10`.** "Quyết định 6" được dẫn trong storyboard nhưng không có trong danh sách đã chốt gửi kèm. Tác giả xác nhận giữ cách này chứ? Mục 4.2 bù bằng câu lý do có điều kiện thay cho số.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (lên 0,5): giới hạn và nhu cầu ở `L06-4-01` rõ, nhưng lý do chọn đích tham lam, vế "không cần GLIE" và điều kiện ε nhỏ không có trên mặt trang, và `L06-4-02` làm mất quan hệ trường hợp riêng. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (lên 0,5): kể được các bước và lý do dữ liệu hành vi dùng được (`L06-4-05`), nhưng hai phép thay ở `L06-4-04` và cách đọc kết quả sau hai lượt ở `L06-4-07` vẫn phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: đủ mười bước và vòng rút gọn, còn chỗ chuyển thiếu lý do ở `L06-4-10`→`L06-4-11` và thiếu cầu nối giữa `L06-4-07` và điểm dừng. |
| Trực quan hóa | 8,5 | Mốc 8 (lên 0,5): hình hai cách đọc, rủi ro, trọng số và mô hình mang ý chính; hình `two-reads` còn thiếu ô cũ, nhãn đích đúng và hai phép thay, nên phải đọc kèm chữ ở trang khác. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 (lên 0,5): hai công thức trung tâm có nhãn và dòng thay số, $\alpha$ đã có nhãn; còn số 1 ở `L06-4-05`, nguồn (3/4; 1/4) ở `L06-4-11` và hệ (b) ở `L06-4-16` chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 (lên 0,5): thành tích đã có dòng lý do "ε-mềm tốt nhất" và định lý có ý tưởng chứng minh; định lý còn thiếu vế "kể cả ε cố định" và tác dụng của phép co. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: dòng hành vi $b$ gắn với độ phủ, dòng mục tiêu gắn với Bellman tối ưu, chọn sau cập nhật có lý do, các trường hợp kết thúc và cắt có bảng; chỉ còn tinh chỉnh ở bộ đếm kế thừa từ SARSA. |
