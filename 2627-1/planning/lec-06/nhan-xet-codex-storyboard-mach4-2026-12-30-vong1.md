# Nhận xét của Codex: storyboard mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 20 trang (L06-4-00, L06-4-16, L06-4-02, L06-4-03, L06-4-11, L06-4-01, L06-4-04, L06-3-05, L06-4-05, L06-4-06, L06-4-07, L06-3-11, L06-4-08, L06-4-09, L06-3-08, L06-4-10, L06-4-12, L06-4-13, L06-4-14, L06-4-15).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Q-learning: học khác chính sách", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo góp ý storyboard Bài 06 – Mạch 4. Q-learning: học khác chính sách

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào nội dung “Mặt trang” và mô tả hình dự kiến của `storyboard-mach.md`. Tôi giữ riêng những điều sinh viên có thể tự suy ra và những điều còn thiếu, trước khi đối chiếu với ghi chú bài giảng.*

### 1.1. Ý đồ của mạch

Em đã học Sarsa để cập nhật giá trị hành động ngay sau mỗi lần tương tác. Tuy nhiên, khi vẫn phải thăm dò khá nhiều, Sarsa có thể học được một bảng khiến em chọn chậm ở Mát, trong khi hành động tối ưu là nhanh.

Phần này chỉ cho em cách tiếp tục thăm dò để thu thập dữ liệu nhưng học giá trị của cách hành động tham lam, rồi so sánh kết quả khi còn thăm dò và khi tắt thăm dò.

**Điều em chưa giải thích được.** Vì sao việc chọn nhanh ở Mát lại khiến xe chịu thiệt trong lúc học, dù đó là hành động tối ưu sau khi học — **không rút ra được từ trang chiếu** (`L06-4-01`, `L06-4-10`, `L06-4-16`). Em thấy các con số chứng minh có sự khác biệt, nhưng chưa thấy diễn biến nào trên đường đua gây ra sự khác biệt ấy.

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo — `L06-4-03`, `L06-4-12`

**Ý tưởng em hiểu.** Muốn biết một hành động tốt đến đâu, có thể quan sát kết quả thực sự nhận được trong phần còn lại của lượt.

Em để xe chạy hết lượt, lấy lợi tức và dùng nó để đánh giá cách hành động đang tạo ra các lượt ấy. Nếu xe chạy theo chính sách chọn đều, trung bình lợi tức đánh giá chính sách chọn đều.

Em không thể lấy nguyên trung bình đó rồi tuyên bố đã đánh giá được một chính sách khác. Ví dụ trên trang cho hai giá trị khác nhau.

Cách nhận biết lần ghé đầu, cập nhật trung bình theo từng cặp và cải thiện chính sách sau mỗi lượt **không rút ra được từ trang chiếu** của riêng mạch này (`L06-4-12`). Đây là phương pháp đã học trước đó, nên em chỉ cần được gợi nhớ đúng chỗ.

#### Sarsa — `L06-4-01`–`L06-4-04`, `L06-4-07`, `L06-4-12`, `L06-4-13`

**Ý tưởng em hiểu.** Sarsa đánh giá hành động vừa thực hiện bằng phần thưởng vừa nhận và giá trị của hành động mà xe thực sự chọn tiếp theo.

Em thực hiện lần lượt như sau.

1. Chọn một hành động và lái xe.
2. Quan sát phần thưởng và trạng thái mới.
3. Chọn trước hành động tiếp theo theo chính sách đang sử dụng.
4. Đọc giá trị của chính hành động ấy để tính mục tiêu.
5. Điều chỉnh giá trị của cặp vừa trải qua về phía mục tiêu.
6. Tiếp tục với hành động đã chọn.

Sarsa cập nhật được ngay sau mỗi chuyển, trong khi Monte Carlo phải chờ hết lượt. Vì hành động tiếp theo vẫn có thể là hành động thăm dò, Sarsa tính cả hậu quả của việc tiếp tục thăm dò.

Ở lượt 2, nếu sau khi tới Nóng em chọn nhanh, Sarsa đọc giá trị âm. Nếu đổi sang chậm, mục tiêu của Sarsa đổi theo. Em hiểu vì sao gọi đây là học theo chính sách.

#### Q-learning — `L06-4-02`–`L06-4-09`

**Ý tưởng em hiểu.** Xe vẫn được phép thử các hành động, nhưng lúc cập nhật, em giả sử từ trạng thái vừa tới sẽ chọn hành động có giá trị cao nhất trong bảng hiện tại.

Em chạy thuật toán như sau.

1. Khởi tạo bảng giá trị và các bộ đếm.
2. Bắt đầu một lượt và quan sát trạng thái.
3. Chọn hành động theo chính sách hành vi, có thể thăm dò.
4. Thực hiện hành động, nhận thưởng và quan sát trạng thái kế tiếp.
5. Nếu lượt kết thúc, lấy phần thưởng làm mục tiêu. Nếu chưa kết thúc, tìm giá trị lớn nhất trong các hành động hợp lệ ở trạng thái kế tiếp, chiết khấu rồi cộng với phần thưởng.
6. Điều chỉnh ô ứng với hành động vừa thực hiện.
7. Nếu còn tiếp tục lượt, lúc này mới chọn hành động tiếp theo.
8. Khi học xong, chọn hành động có giá trị cao nhất ở mỗi trạng thái.

Điểm khác Sarsa là em không cần biết xe sẽ thực sự làm gì tiếp theo để hoàn thành cập nhật hiện tại.

Em thấy cách làm này có liên quan đến phương trình Bellman tối ưu, vì cả hai đều lấy giá trị lớn nhất ở trạng thái kế tiếp. Nếu mọi cặp được cập nhật đủ và bước học thích hợp, bảng sẽ tiến về giá trị tối ưu.

Tuy nhiên, tại chuyển đầu tiên mà hai phương pháp cho kết quả khác nhau, em phải tự tìm hành động kế tiếp ở một hàng khác của bảng chạy tay. Vì sao Sarsa đọc đúng ô có giá trị 0, còn Q-learning đọc ô có giá trị \(3/4\), **không rút ra được trực tiếp từ trang chiếu** tại thời điểm giới thiệu phép cập nhật (`L06-4-04`).

#### Sarsa kỳ vọng — `L06-4-11`

**Ý tưởng em hiểu.** Thay vì chọn một hành động tiếp theo rồi đọc một ô như Sarsa, em lấy trung bình các ô theo xác suất chọn từng hành động.

Em đọc hàng giá trị ở trạng thái kế tiếp, nhân từng giá trị với xác suất tương ứng, cộng lại, chiết khấu và cộng phần thưởng. Sau đó em điều chỉnh giá trị cũ về phía mục tiêu vừa tính.

Q-learning cũng nằm trong cách làm chung này khi toàn bộ xác suất được dành cho các hành động cực đại.

Vì sao phép lấy trung bình vẫn đánh giá cùng chính sách với Sarsa và vì sao nó loại được một nguồn dao động **không rút ra được từ trang chiếu** (`L06-4-11`). Em cũng chưa biết các xác suất cụ thể nào đã tạo ra kết quả trên hình.

### 1.3. Các công thức chính

#### Hai chính sách — `L06-4-02`, `L06-4-03`

- \(b\) quyết định xe thực sự làm gì để sinh dữ liệu.
- \(\pi\) quyết định chính sách mà mục tiêu cập nhật đang đánh giá.
- \(b=\pi\) nghĩa là chính sách được đánh giá cũng là chính sách sinh dữ liệu.
- Học khác chính sách cho phép hai vai này do hai chính sách khác nhau đảm nhiệm.

Em hiểu quan hệ trường hợp riêng. Tuy nhiên, hai ví dụ được nêu đều là học theo chính sách. Một ví dụ thành công với hai chính sách thực sự khác nhau **không rút ra được từ trang chiếu** `L06-4-03` nếu em chưa đọc tiếp.

#### Phương trình Bellman tối ưu — `L06-4-04`

\[
q_*(s,a)=
\mathbb E\!\left[
R_{t+1}+\gamma\max_{a'}q_*(S_{t+1},a')
\mid S_t=s,A_t=a
\right].
\]

Em đang xét việc thực hiện một hành động cụ thể tại một trạng thái cụ thể.

- \(R_{t+1}\) là phần thưởng nhận ngay.
- \(S_{t+1}\) là nơi xe đi tới.
- \(a'\) là một hành động có thể thực hiện ở nơi đó.
- Phép cực đại chọn giá trị tốt nhất nếu từ đó hành động tối ưu.
- \(\gamma\) làm giảm phần đóng góp của tương lai.
- Kỳ vọng lấy trung bình theo các kết quả mà môi trường có thể trả về.

Kết quả là giá trị tối ưu của cặp đang xét.

Em hiểu phương trình cần hướng tới. Phép chuyển từ kỳ vọng chưa biết sang một mẫu tương tác quan sát được, đồng thời từ giá trị đúng chưa biết sang bảng ước lượng hiện có, **không rút ra được thành lời một cách đầy đủ từ trang chiếu** `L06-4-04`.

#### Mục tiêu và cập nhật Q-learning — `L06-4-04`, `L06-4-05`, `L06-4-07`

\[
Y_t=R_{t+1}+\gamma
\max_{a'\in\mathcal A(S_{t+1})}Q(S_{t+1},a').
\]

Em lấy thưởng vừa nhận cộng với giá trị lớn nhất đã chiết khấu trong hàng kế tiếp. Nếu tới trạng thái kết thúc thì không còn phần tương lai.

Ở lượt 1, tại thời điểm 2, xe nhận 2 và tới Nóng. Hai ô ở Nóng chứa \(3/4\) và 0. Em chọn \(3/4\), lấy một nửa rồi cộng 2, được \(19/8\).

\[
\delta_2=\frac{19}{8}-1=\frac{11}{8},
\qquad
Q(\mathrm M,\mathrm{nh})\leftarrow
1+\frac12\frac{11}{8}=\frac{27}{16}.
\]

Sai số cho biết mục tiêu cao hơn giá trị cũ bao nhiêu. Em cộng một phần của sai số vào ô cũ.

Có hai số \(1/2\) làm hai việc khác nhau. Số thứ nhất chiết khấu tương lai, số thứ hai quyết định mức sửa bảng. Em nhận ra điều này khi đọc cả `L06-4-04` và `L06-4-07`, nhưng ở trang tính tay đầu tiên chưa có nhãn phân biệt.

Ở `L06-4-05`, em kiểm được phép cộng cho ra \(59/32\). Tuy nhiên, bảng nào đã cho ra hai số \(0\) và \(27/16\), đang xét chuyển nào và sẽ cập nhật ô nào **không rút ra được từ trang chiếu** này nếu chưa đọc bảng `L06-4-07`.

#### Công thức chung của ba mục tiêu một bước — `L06-4-11`

\[
Y_t=R_{t+1}+\gamma
\sum_{a'}\pi(a'\mid S_{t+1})Q(S_{t+1},a').
\]

Mỗi xác suất cho biết hành động tương ứng đóng góp bao nhiêu vào giá trị trung bình. Mỗi ô \(Q\) cho biết giá trị đang ước lượng của hành động đó. Tổng có trọng số là giá trị dự kiến khi tiếp tục theo chính sách đích.

Em hiểu ba cách đọc hàng kế tiếp qua hình. Sarsa đọc một ô được chọn, Sarsa kỳ vọng đọc trung bình có trọng số, Q-learning đọc cực đại.

Tuy nhiên, đường tính từ hai ô ở Nóng đến \(73/32\), rồi đến \(105/64\), **không rút ra được từ trang chiếu** `L06-4-11`. Hình cho vị trí của các kết quả nhưng thiếu các trọng số.

#### Hội tụ — `L06-4-09`, `L06-4-12`

\[
Q_t\longrightarrow q_*
\quad\text{hầu chắc chắn}.
\]

Em hiểu đây là kết luận về bảng sau quá trình học đủ lâu. Mọi cặp phải tiếp tục được cập nhật và bước học phải thỏa điều kiện Robbins–Monro theo cặp. Q-learning vẫn chấp nhận hành vi giữ mức thăm dò cố định.

Em chưa giải thích được vì sao bước học hằng trong bảng chạy tay không được dùng để viện dẫn định lý, cũng như vai trò cụ thể của phép co đối với việc giảm sai số. Hai điều này **không rút ra được từ trang chiếu** của riêng mạch 4 (`L06-4-07`, `L06-4-09`).

#### Phương trình tính điểm dừng và thành tích — `L06-4-10`, `L06-4-14`–`L06-4-16`

Em hiểu mỗi phương trình ở `L06-4-15` lấy trung bình kết quả của hai hành động tại cùng một trạng thái, theo xác suất xe chọn chậm hoặc nhanh. Trong mỗi ngoặc là thưởng trước mắt cộng giá trị tương lai đã chiết khấu.

Giải xong, em so hai hành động ở mỗi trạng thái. Nếu các hành động tốt nhất đúng với chính sách dùng làm tâm ban đầu, em tìm được điểm dừng của Sarsa.

Ba mắt xích **không rút ra được từ trang chiếu** là:

- `L06-4-14`–`L06-4-15` — Vì sao trong ngoặc có hệ số \(1/4\), khi đề chỉ nêu hệ số chiết khấu \(1/2\)?
- `L06-4-15` — Từ giá trị hai trạng thái, làm thế nào thu được bốn giá trị hành động, đặc biệt ở câu (b)?
- `L06-4-16` — Vì sao hành vi của Q-learning lại có giá trị \(34/19\), trong khi bảng mà Q-learning học được là bảng tối ưu?

Đây là những chỗ em cần người giảng nhất.

---

## 2. Nhận xét chung sau khi đối chiếu nguồn

**Mạch có một ý tưởng sư phạm tốt, nhưng chưa khai thác hết khoảnh khắc hai thuật toán đọc hai ô khác nhau trên cùng một hàng.** Đây nên là hình ảnh sinh viên nhớ được sau 32 phút.

Tôi đã đối chiếu với `ghi-chu.md`, đặc biệt các mục 3.3, 4.1–4.4 và Bài tập 06.6, đồng thời tính lại độc lập cả bảy chuyển của hai thuật toán và các hệ phương trình của xe đua.

Các kết quả số đều khớp, gồm:

- `L06-4-04`–`L06-4-07` — Hai bảng sau hai lượt và ba vị trí có mục tiêu khác nhau.
- `L06-4-10` — Hai giá trị hành vi \(32/17\) và \(34/19\).
- `L06-4-11` — Mục tiêu \(73/32\) và giá trị mới \(105/64\) của Sarsa kỳ vọng.
- `L06-4-15`–`L06-4-16` — Hai bảng ứng với hai tâm chính sách và bảng tối ưu.

Điểm cần sửa tập trung ở **đường suy luận từ dữ kiện đến kết quả, điều kiện của kết luận và việc phân biệt các bối cảnh tính toán**.

### Những điểm nên giữ

- `L06-4-01` mở bằng một giới hạn định lượng thật sự của Sarsa. Hai cặp thanh đã tạo được nhu cầu học phương pháp mới.
- `L06-4-04` chọn đúng chuyển đầu tiên mà hai thuật toán khác nhau.
- `L06-4-06`–`L06-4-07` đặt listing sát chạy tay, tô dòng đổi và hiện dần từng chuyển.
- `L06-4-08` phân biệt kết thúc tự nhiên với điểm cắt. Đây là chi tiết cài đặt quan trọng.
- `L06-4-13` đặt câu hỏi phản thực tế, giữ nguyên trạng thái và bảng, chỉ đổi hành động kế tiếp. Câu hỏi kiểm tra đúng bản chất của phương pháp.
- `L06-4-14`–`L06-4-16` kết bằng bài tập tổng hợp đúng trọng tâm, có lời giải.

## 3. Kiểm trình tự NT-RL-14 cho toàn bài

Phạm vi kiểm của các mạch 1, 2, 3 và 5 là bản đồ, bảng ánh xạ và các mô tả trong `storyboard-chung.md`. Chỉ mạch 4 có đầy đủ storyboard từng trang để kiểm sâu. Vì vậy, các nhận xét về những mạch còn lại xác nhận thiết kế dự kiến, chưa xác nhận toàn bộ câu chữ mặt trang.

### 3.1. Mười bước của một bài toán

1. **Bài toán — đạt về bố cục.** `L06-1-05` đặt bài toán tìm chính sách tối ưu khi không biết \(p\). `L06-1-07` minh họa giới hạn của bảng \(V\). Cần bảo đảm ngay tại `L06-1-05` đã có cả hai ý từ Bài 05, gồm dự đoán đánh giá chính sách cố định và cải thiện theo \(v\) cần \(p\). Hình ở `L06-1-07` làm nhiệm vụ minh họa sau đó.

2. **Ví dụ — đạt.** `L06-1-06`–`L06-1-09` dùng xe đua, hai lượt chung và mốc tham lam bị kẹt. Mạch 4 tiếp tục sử dụng đúng hai lượt ấy.

3. **Ứng dụng thực tế — đúng vị trí.** `L06-1-10` nằm sau ví dụ và trước tính chất. `ghi-chu.md` §1.3 có nguồn cụ thể cho tàu lượn, bộ điều khiển DRAM và DQN trên Atari. Storyboard chung mới xác nhận nguồn trong ghi chú diễn giả. Nên kiểm khi dựng để nguồn được nhận diện rõ trên trang hoặc liên kết rõ với tài liệu tham khảo.

4. **Tính chất — đạt.** `L06-2-01`–`L06-2-09` đi từ nhu cầu học theo cặp đến thăm dò, chính sách ε-tham lam, lớp ε-mềm và cải thiện trong lớp ấy. Quan hệ tham lam là trường hợp \(\varepsilon=0\) đã được bố trí ở `L06-2-06`.

5. **Ý tưởng và một cập nhật tính tay — đạt.** `L06-2-10`–`L06-2-11` có vòng đánh giá–cải thiện và cập nhật Monte Carlo. Sarsa có `L06-3-02`, Q-learning có `L06-4-04`.

6. **Thuật toán và chạy tay — đạt.** `L06-2-12` đi ngay tới `L06-2-13`–`L06-2-14`. Hai cải tiến cũng thực hiện đúng cặp trang `L06-3-04`–`L06-3-05` và `L06-4-06`–`L06-4-07`.

7. **Cài đặt — đạt.** `L06-2-15`, `L06-3-06`, `L06-4-08` đều được đặt sau chạy tay. Mạch 4 không đưa mã cài đặt lên trang.

8. **Đánh giá — đạt về thành phần.** `L06-2-16`–`L06-2-19` có điểm dừng, GLIE, giới hạn bảo đảm, chệch–phương sai và chi phí. `L06-3-07`–`L06-3-10` và `L06-4-09`–`L06-4-12` đều có đánh giá riêng. Mạch 4 cần làm rõ thêm phạm vi kết luận, phân tích tại mục 4.

9. **Cải tiến — đạt.** `L06-3-01` nêu giới hạn chờ hết bốn chuyển và trường hợp không có lượt kết thúc. `L06-4-01` nêu giới hạn của Sarsa bằng hai cặp giá trị. Cả hai đều mở vòng rút gọn đúng yêu cầu. Không cần buộc hai mạch này lặp lại vòng đầy đủ của Monte Carlo.

10. **Câu hỏi và bài tập — đạt.** Có câu hỏi ở `L06-1-08`, `L06-2-20`, `L06-3-11`, `L06-4-13`. Các mạch thuật toán có bài tập cuối mạch. Bài tổng hợp 06.6 và lời giải nằm đúng cuối mạch nội dung cuối, `L06-4-14`–`L06-4-16`.

### 3.2. Các điểm trừ về trình tự — Mạch dẫn dắt

**`L06-4-03` → `L06-4-04`.** Sinh viên vừa học cách phân biệt hai vai chính sách, nhưng trang sau chuyển thẳng sang phương trình Bellman tối ưu. Chưa có một trường hợp cụ thể cho thấy ở cùng một trạng thái, hành vi chọn một hành động còn đích đánh giá một hành động khác.

**Cách sửa.** Kết thúc `L06-4-03` hoặc mở `L06-4-04` bằng chính tình huống Nóng ở lượt 1. Đặt hành động đã chọn và hành động tham lam cạnh nhau trước khi hiện công thức.

**`L06-4-04` → `L06-4-05` → `L06-4-07`.** Vừa tính chuyển thứ ba của lượt 1, trang định nghĩa đã đổi sang đầu lượt 2 với bảng chưa được dựng. Đến trang chạy tay sinh viên mới thấy nguồn gốc đầy đủ của các số.

**Cách sửa.** Dùng lại chuyển lượt 1, \(t=2\) ở `L06-4-05`, đúng như bảng công thức trung tâm tại `storyboard-chung.md` §1.7. Giữ phép tính \(59/32\) ở đúng hàng của `L06-4-07`.

**`L06-4-10` → `L06-4-11` → `L06-4-12`.** Sau khi so thành tích của hai thuật toán tại điểm dừng, trang tiếp quay về một cập nhật riêng lẻ và giới thiệu Sarsa kỳ vọng. Ngay sau đó, nhóm ba thuật toán lại thay thành Monte Carlo, Sarsa và Q-learning. Hai trang liên tiếp đều nói đến “ba mục tiêu” nhưng có hai tập phương pháp khác nhau.

**Cách sửa.** Giữ thứ tự trang, đổi tiêu đề `L06-4-11` thành **Ba cách đọc hàng giá trị kế tiếp**. `L06-4-12` giữ tên ba phương pháp của bài. Câu nối `L06-4-11` cần cho biết đang quay lại một chuyển để giải thích nguồn gốc của sự khác biệt.

Đây là các điểm trừ của **Mạch dẫn dắt**. Không có bước bắt buộc nào của vòng Q-learning bị bỏ hẳn.

## 4. Những chỉnh sửa ưu tiên trước khi dựng trang

### 4.1. Làm cho sinh viên nhìn thấy hành vi và đích chọn khác nhau

**Trang:** `L06-4-02`–`L06-4-05`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.

Hình `behavior-target.svg` hiện mô tả đúng luồng thông tin, nhưng còn trừu tượng. Hai ví dụ của `L06-4-03` đều có \(b=\pi\). Phi ví dụ cho thấy lấy trung bình sai chính sách có vấn đề, nhưng chưa cho sinh viên thấy một cách học khác chính sách hợp lệ.

#### Hình đề xuất cho `L06-4-04`

Dùng lại chuyển đã có, không tạo ví dụ mới.

- Bên trái là xe từ Mát, lái nhanh, nhận 2 và tới Nóng.
- Ở giữa là một hàng bảng Nóng với hai ô ghi rõ **chậm \(3/4\)** và **nhanh \(0\)**.
- Phía trên hàng bảng, một mũi tên nét đứt ghi “Hành vi chọn nhanh”, chỉ vào ô 0.
- Phía dưới, một mũi tên nét liền ghi “Đích tham lam chọn chậm”, chỉ vào ô \(3/4\).
- Bên phải là hai kết quả song song. Sarsa có mục tiêu 2, giá trị mới \(3/2\). Q-learning có mục tiêu \(19/8\), giá trị mới \(27/16\).

Hiện dần theo trình tự xe tới Nóng, Sarsa đọc ô, Q-learning đọc ô, rồi cập nhật.

Phải dùng **cùng một hàng bảng** cho hai nhánh. Đây là chi tiết có giá trị sư phạm cao nhất của hình, vì nó cô lập đúng một khác biệt giữa hai phương pháp.

Có thể dành `L06-4-04` cho hình và phép cập nhật, chuyển công thức Bellman nhắc lại sang `L06-4-05` nếu cần diện tích. Hai trang vẫn giữ chức năng ý tưởng rồi khái quát hóa.

### 4.2. Giải thích vì sao lấy cực đại có thể học từ dữ liệu thăm dò

**Trang:** `L06-4-04`, `L06-4-05`, `L06-4-08`
**Tiêu chí bị trừ:** Ý đồ của mạch, Từ lý thuyết đến thuật toán, Cân bằng trực giác–chứng minh.

Câu “Kỳ vọng trong Bellman tối ưu chỉ lấy theo môi trường” đúng, nhưng sinh viên cần nối nó với thao tác đang làm.

Có hai phép thay thế đang diễn ra:

- Dùng kết quả thật của một lần tương tác để lấy mẫu phần thưởng và trạng thái kế tiếp.
- Dùng bảng hiện có để ước lượng giá trị tốt nhất tại trạng thái ấy.

Chỉ cần làm hiện rõ hai phép thay thế bên cạnh công thức đã có. Có thể dùng đường nối từ \(R_{t+1},S_{t+1}\) đến chuyển quan sát và từ cực đại của \(q_*\) đến cực đại của hàng \(Q\).

**Câu mặt trang đề xuất cho `L06-4-05`:**

> Môi trường cho một mẫu chuyển. Bảng hiện tại ước lượng giá trị tốt nhất ở trạng thái kế tiếp.

Ở `L06-4-08`, cụm “trọng số sửa” xuất hiện trước khi sinh viên được giải thích khái niệm đó. Có thể thay bằng một câu trực tiếp hơn.

> Với cùng cặp trạng thái–hành động, phân phối kết quả chuyển không phụ thuộc chính sách hành vi.

Câu này cũng chuẩn bị tốt hơn cho định lý ở `L06-4-09`. Không cần đưa thêm lý thuyết học khác chính sách có trọng số vào phần chính.

### 4.3. Phân biệt kết quả hữu hạn, điểm dừng và hội tụ

**Trang:** `L06-4-00`, `L06-4-07`, `L06-4-09`, `L06-4-10`, `L06-4-16`
**Tiêu chí bị trừ:** Ý đồ của mạch, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.

Đây là nguy cơ hiểu sai lớn nhất của mạch. Sinh viên đang gặp ba tình huống.

- **Sau hai lượt** (`L06-4-07`), hai thuật toán có bảng khác nhau với bước học hằng \(1/2\).
- **Tại điểm dừng khi \(\varepsilon=2/3\)** (`L06-4-10`), hai hành vi có giá trị khác nhau.
- **Trong giới hạn hội tụ** (`L06-4-09`), Q-learning có bảo đảm dưới những giả thiết xác định.

Ba kết quả không tự động suy ra nhau.

Đặc biệt, theo Ví dụ 06.14 trong ghi chú, chạy tay dùng \(\varepsilon=1/2\), trong khi hình mở mạch và bảng thành tích dùng \(\varepsilon=2/3\). Với \(\varepsilon=1/2\), điểm dừng của Sarsa cũng có tâm \(\pi_1\), dù sau hai lượt bảng Sarsa cho \(\pi_{\mathrm{ch}}\).

**Sửa `L06-4-07`.** Ghi đủ tham số của lượt chạy bằng một câu ngắn.

> Hai lượt dùng \(\alpha=\gamma=\varepsilon=\tfrac12\). Mỗi thuật toán cập nhật bảng riêng từ 0.

Sau khi hiện kết quả, dùng cụm “sau hai lượt” ngay trong tiêu đề hoặc câu kết luận.

**Sửa `L06-4-09`.** Giữ giả thiết nền, độ phủ và Robbins–Monro. Thay phần lặp về hành vi tùy ý bằng một đối chiếu trực tiếp với ví dụ vừa chạy.

> Bước học hằng của hai lượt chạy tay không thỏa Robbins–Monro.

Có thể đưa đối chiếu này vào `L06-4-07` nếu trang định lý đã đầy.

**Sửa `L06-4-10`.** Câu mở nên có điều kiện.

> Xét hai điểm dừng trên xe đua với \(\varepsilon=\tfrac23\).

Cách viết này tránh khiến sinh viên tưởng đã có định lý bảo đảm Sarsa luôn hội tụ trong cấu hình ε cố định.

### 4.4. Cho thấy vì sao đường tối ưu có thể bất lợi khi đang học

**Trang:** `L06-4-01`, `L06-4-10`, `L06-4-16`
**Tiêu chí bị trừ:** Ý đồ của mạch, Trực quan hóa, Cân bằng trực giác–chứng minh.

Bảng ở `L06-4-10` có kết quả quan trọng, nhưng câu “vì hành vi của nó là ε-mềm tốt nhất” chủ yếu là lý do lý thuyết. Ghi chú có một giải thích dễ hình dung hơn nhiều trong Ví dụ 06.15.

#### Hình đề xuất cho `L06-4-10`

Giữ bảng thành tích, thay đoạn nhận xét dài bằng sơ đồ xe đua thu gọn.

- Tại Mát, ghi xác suất chọn nhanh của hành vi Sarsa là \(1/3\), của hành vi Q-learning là \(2/3\).
- Từ Mát tới Nóng, làm nổi bật nhánh lái nhanh.
- Từ Nóng tới Quá nhiệt, tô nổi hành động nhanh, ghi xác suất \(1/3\) và phần thưởng \(-10\).
- Dùng chung nhánh cuối cho cả hai thuật toán để sinh viên nhận ra rủi ro tại Nóng là như nhau khi đã đến đó.

Câu kết hình có thể là:

> Hành vi của Q-learning tới Nóng thường hơn, nên dễ chịu phạt khi thăm dò.

Đây là cách giải thích được cả thứ tự \(32/17>34/19\) và lý do thứ tự đảo chiều sau khi tắt thăm dò.

**Bắt buộc giới hạn phạm vi kết luận.** Dòng khóa thứ tư của `L06-4-00` hiện nói “khi còn thăm dò, hành vi của Sarsa thu nhiều hơn hành vi của Q-learning”. Mệnh đề này quá rộng.

Nên thay bằng:

> Thành tích khi thăm dò phụ thuộc mức thăm dò.

Ở `L06-4-10` hoặc `L06-4-16`, dành một dòng ngắn cho trường hợp đối chiếu đã có trong Nhận xét 06.25.

> Với \(\varepsilon=\tfrac12\), cả hai tâm đều chọn nhanh ở Mát.

Không cần tính tay thêm trường hợp này. Một dòng kết quả đủ để ngăn sinh viên học thuộc một thứ hạng sai.

### 4.5. Hoàn thành đường tính của Sarsa kỳ vọng

**Trang:** `L06-4-11`
**Tiêu chí bị trừ:** Liên kết ví dụ–toán, Hiểu trực quan thuật toán, Trực quan hóa.

Đây là chỗ lệch rõ giữa `storyboard-chung.md` §1.7 và storyboard chi tiết. Bản chung yêu cầu dòng thay số, còn bản chi tiết chuyển phép tính sang ghi chú diễn giả.

Hình trục số có bảy giá trị, trong đó \(105/64\) và \(27/16\) rất gần nhau. Nếu chỉ đánh dấu trên trục, sinh viên khó đọc và càng khó tái tạo phép tính.

**Đề xuất dùng hai công thức hiển thị đã được phép.** Giữ công thức tổng quát và bổ sung:

\[
\begin{aligned}
Y_2&=2+\tfrac12
\left(\tfrac34\cdot\tfrac34+\tfrac14\cdot0\right)
=\tfrac{73}{32},\\
Q_{\text{mới}}&=1+\tfrac12\left(\tfrac{73}{32}-1\right)
=\tfrac{105}{64}.
\end{aligned}
\]

Trong công thức dựng thật, dùng ký hiệu \(Q(\mathrm M,\mathrm{nh})\) để tuân thủ quy ước KaTeX của bài.

**Hình thay thế.** Một hàng gồm hai ô chậm \(3/4\), nhanh \(0\). Ngay phía trên là xác suất tương ứng \(3/4\), \(1/4\). Dùng hai đường nối từ từng xác suất tới ô được nhân. Phân biệt bằng nhãn “xác suất” và “giá trị”, vì hai số \(3/4\) cạnh nhau có ý nghĩa khác nhau.

Giữ một câu kết:

> Sarsa lấy một mẫu. Sarsa kỳ vọng lấy trung bình theo cùng chính sách.

Để nêu tính chất, có thể tiếp tục bằng một mệnh đề ngắn thay cho câu trực quan hiện tại:

> Hai mục tiêu có cùng kỳ vọng. Lấy trung bình loại nhiễu do chọn hành động.

Nếu không đủ diện tích, ưu tiên hình trọng số và đường tính hơn trục số.

### 4.6. Làm cho lời giải bài tổng hợp có thể tự kiểm lại

**Trang:** `L06-4-14`–`L06-4-16`
**Tiêu chí bị trừ:** Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.

Bài này có một vấn đề sư phạm đáng chú ý. Suốt bài, xác suất chuyển bị che với tác tử. Đến lời giải, xác suất ấy lại được dùng để lập hệ Bellman mà chưa nói rõ ai được phép biết nó và để làm gì.

#### `L06-4-14` — Phân biệt học và kiểm chứng

Thay một phần gợi ý bằng câu:

> Dùng mô hình xe đua đã biết để kiểm chứng điểm dừng.

Đồng thời đưa lại hình xe đua với xác suất thật ở dạng thu gọn, hoặc ghi ngắn hai chuyển có nhánh ngẫu nhiên đều chia đôi xác suất.

Sinh viên cần hiểu người phân tích dùng mô hình để kiểm chứng kết quả. Thuật toán Q-learning vẫn chỉ dùng các mẫu tương tác.

#### `L06-4-15` — Giải thích nguồn gốc các hệ số

Trong hệ phương trình hiện có, chú thích trực tiếp:

- \(2/3\) và \(1/3\) là xác suất chọn hành động.
- \(1/4\) là tích của hệ số chiết khấu \(1/2\) với xác suất chuyển \(1/2\).

Có thể đặt hai tầng ngoặc hoặc hai màu nhãn ngay trên dòng phương trình, để sinh viên phân biệt xác suất của chính sách và xác suất của môi trường.

Tận dụng công thức hiển thị thứ hai cho một phép tính mẫu:

\[
q(\mathrm M,\mathrm{ch})
=1+\tfrac12\cdot\tfrac{32}{17}
=\tfrac{33}{17}.
\]

Như vậy sinh viên biết cách đi từ hai giá trị trạng thái sang bốn giá trị hành động.

Ở câu (b), cần xuất hiện kết quả trung gian \(v=(34/19;-54/19)\) đã có trong lời giải nguồn. Có thể đưa phần này sang đầu `L06-4-16` để cân mật độ.

#### `L06-4-16` — Giải thích bảng thành tích

Bảng hiện lặp lại nguyên kết quả của `L06-4-10`. Lần xuất hiện thứ hai nên cho thấy các kết quả được ghép từ đâu.

- \(32/17\) lấy từ chính sách ở câu (a).
- \(34/19\) lấy từ chính sách ở câu (b).
- \(2\) là giá trị khi luôn chậm.
- \(7/2\) là giá trị khi chọn nhanh ở Mát và chậm ở Nóng.

Đặc biệt, nên làm nổi bật nhận xét sau.

> Chính sách ở câu (b) không phải điểm dừng của Sarsa nhưng là hành vi của Q-learning tại điểm dừng.

Đây là kết nối quan trọng nhất của bài tổng hợp. Nó cho sinh viên thấy vì sao việc tính một chính sách không phải điểm dừng của Sarsa vẫn có ích.

## 5. Kiểm khái niệm, giả thiết và ranh giới kiến thức

### 5.1. Khung giới thiệu khái niệm mới

**`L06-4-02`–`L06-4-03` — Từ lý thuyết đến thuật toán.**

Định nghĩa hai chính sách và quan hệ trường hợp riêng đã đúng. Khung khái niệm còn thiếu một ví dụ dương về học khác chính sách tại thời điểm giới thiệu, và liên hệ thực tế đang nằm ngoài mặt trang.

Đề xuất tổ chức lại mà không thêm trang.

- `L06-4-02` giữ định nghĩa và quan hệ \(b=\pi\).
- `L06-4-03` giữ ví dụ Sarsa, dùng Q-learning với hành vi thăm dò và đích tham lam làm ví dụ đối chiếu.
- Phi ví dụ giữ nguyên dữ liệu chọn đều, chỉ thay chính sách mà người học tuyên bố đang đánh giá. Tính chất bị vi phạm là trung bình lợi tức không còn có kỳ vọng bằng giá trị đích.
- `L06-4-08` thể hiện tính chất về phân phối mẫu chuyển. Có thể dùng một dòng liên hệ DQN từ ghi chú §4.1 nếu còn diện tích.

Dòng liên hệ thực tế có thể viết:

> DQN dùng lại các chuyển đã lưu để học mục tiêu tham lam.

Nguồn trong ghi chú là Sutton và Barto (2018), §16.5. Dùng lại ứng dụng đã nêu ở mở đầu, không hình thành một ví dụ tính tay thứ hai.

**`L06-4-11` — Hiểu trực quan thuật toán.**

Sarsa kỳ vọng được giới thiệu như một phương pháp phụ. Có thể hoàn thành khung khái niệm trong một trang bằng cùng hàng Nóng đã có.

- Định nghĩa là lấy trung bình theo chính sách đích.
- Ví dụ là phép tính \(73/32\).
- Phi ví dụ là chỉ đọc ô nhanh có giá trị 0 dù chính sách vẫn dành xác suất cho ô chậm.
- Tính chất là cùng kỳ vọng với Sarsa và loại nhiễu lấy mẫu hành động.
- Liên hệ thực hành là có thể tính trực tiếp trung bình khi đọc được toàn bộ hàng hành động.

Không cần thêm chứng minh dài hay đưa thiên lệch cực đại thành một khái niệm mới trên cùng trang.

### 5.2. Giả thiết hội tụ

**`L06-4-09`, `L06-4-12`, `L06-4-16` — Cân bằng trực giác–chứng minh.**

Cần duy trì đúng ba mức bảo đảm sau, theo ghi chú.

- **Điều khiển Monte Carlo.** Với ε cố định, kết luận về chính sách ε-mềm tốt nhất có điều kiện bảng ổn định. Dưới GLIE, không được suy ra một định lý hội tụ tổng quát. Ở `L06-4-12`, nên thay “câu hỏi mở” bằng “chưa có định lý tổng quát với GLIE” để khớp đúng phạm vi đang dạy.
- **Sarsa.** Theo Định lý 06.18, cần giả thiết nền, GLIE bao gồm mọi cặp được thử vô hạn lần và tham lam trong giới hạn, cùng bước học Robbins–Monro theo cặp. Trường hợp ε cố định đang xét là phân tích điểm dừng.
- **Q-learning.** Theo Định lý 06.24, cần giả thiết nền, mọi cặp được cập nhật vô hạn lần hầu chắc chắn và Robbins–Monro theo cặp. Không cần hành vi trở thành tham lam trong giới hạn.

Trang `L06-4-09` đã nêu hai điều kiện phân biệt quan trọng. Việc dẫn lại giả thiết nền của Sarsa là hợp lý, miễn `L06-3-08` thực sự bao gồm đầy đủ Nhận xét 06.16, kể cả tính Markov, bảng khởi tạo hữu hạn và việc chọn bước học trước mẫu cập nhật.

Nên thay câu ý tưởng chứng minh hiện tại bằng câu chỉ rõ tác dụng của phép co.

> Mục tiêu lấy mẫu toán tử Bellman tối ưu. Phép co làm giảm sai số cực đại trong cập nhật kỳ vọng.

Ở `L06-4-16`, việc ε dương bảo đảm mọi hành động có xác suất dương tại trạng thái đã ghé. Để suy ra độ phủ còn cần khả năng ghé các trạng thái. Có thể giải thích ngay trên xe đua:

> Mỗi lượt bắt đầu ở Mát. Lái nhanh có thể tới Nóng. Cả hai hành động luôn có xác suất dương.

Câu này cần được hiểu trong quá trình chạy vô hạn với độ dài lượt cho phép cập nhật ở Nóng. Không nên biến kết quả riêng của xe đua thành khẳng định rằng ε dương luôn bảo đảm độ phủ cho mọi MDP.

### 5.3. Ranh giới với Bài 02–05

`L06-4-04` nhắc lại phương trình Bellman tối ưu là đúng mức. `L06-4-06` tái sử dụng thủ tục cập nhật của Sarsa cũng hợp lý. Không cần định nghĩa lại \(q_\pi,q_*\), bước học, TD(0), Monte Carlo lần ghé đầu hay GPI.

Điểm cần bổ sung là ý nghĩa của những thao tác mới trên các đối tượng ấy, đặc biệt việc thay hành động kế tiếp bằng cực đại và tách chính sách hành vi khỏi chính sách đích.

## 6. Kiểm mặt trang và khả năng dựng

### 6.1. Trang tiêu đề mạch

**`L06-4-00` — Ý đồ của mạch.**

Trang thực hiện đúng NT-RL-18 về cấu trúc. Năm khóa đều hướng đến kiến thức thu được. Tuy nhiên, khóa hội tụ thiếu điều kiện bước học và khóa thành tích khẳng định quá rộng.

Đề xuất năm cụm khóa ngắn hơn:

- Hai vai của chính sách trong học từ tương tác
- Mục tiêu cực đại của Q-learning
- Độ phủ và bước học bảo đảm hội tụ
- Ảnh hưởng của thăm dò đến thành tích
- Ba cách đọc giá trị hành động kế tiếp

Không thêm dòng dẫn, huy hiệu hoặc sơ đồ neo vào trang này.

Bìa `L06-1-01` theo `storyboard-chung.md` §1.2 đã đúng yêu cầu không có câu luận điểm.

### 6.2. Mật độ chữ và công thức

**`L06-4-02`, `L06-4-03`, `L06-4-05`, `L06-4-07`, `L06-4-09`–`L06-4-16` — Trực quan hóa, Liên kết ví dụ–toán.**

Số đếm ước lượng trong storyboard có dấu hiệu thấp hơn lượng chữ thực tế. Tôi đã đếm sơ bộ phần chữ dự kiến sau khi bỏ công thức hiển thị và thay mỗi công thức nội dòng bằng một đơn vị. Đây chưa phải kết quả chạy `deck_lint.py` trên HTML hoàn chỉnh.

Những trường hợp cần xử lý trước:

- `L06-4-03` có khoảng chín công thức nội dòng trong phần chữ, vượt trần bốn. Câu nối đã có hình đảm nhiệm, có thể bỏ. Đưa phép đối chiếu hai kỳ vọng thành một công thức hiển thị.
- `L06-4-05` có khoảng sáu công thức nội dòng và hai công thức hiển thị. Rút chú giải, bỏ việc lặp ký hiệu đã nằm trong công thức.
- `L06-4-07` có bảy hàng tính, một hàng kết quả và hai bảng cuối. Nên ưu tiên một bảng chung để nhìn được hai mục tiêu cạnh nhau. Đưa hai bảng kết quả cuối vào một khối hiển thị có hai dòng.
- `L06-4-09` đếm sơ bộ khoảng 65–70 âm tiết so với trần 50. Rút các cụm lặp về giả thiết nền, hành vi và kết luận.
- `L06-4-10`, `L06-4-16` có nhiều chữ nằm trong bảng ngoài câu dẫn và nhận xét. Cần tính cả nhãn hàng, nhãn cột.
- `L06-4-12` có nguy cơ vượt trần 80 của trang so sánh. Rút tên tiêu chí và bỏ câu mở lặp lại tiêu đề nếu cần.
- `L06-4-13` đếm sơ bộ trên 70 đơn vị khi tính cả đáp án và lời giải, cao hơn đáng kể so với trần 40.
- `L06-4-14` đếm sơ bộ trên 110 đơn vị, vượt trần 80 của trang bài tập không lời giải. Câu (a), (b) lặp gần như toàn bộ cấu trúc.
- `L06-4-15` có khoảng mười công thức nội dòng. Nên tổ chức lại kết quả thành hai khối hiển thị thay vì xen nhiều bộ giá trị vào văn xuôi.

Việc hiện dần hỗ trợ tiếp nhận nhưng không làm giảm tổng lượng chữ trên trang. Không nên dựa vào fragment để giải quyết trần mật độ.

#### Gợi ý rút `L06-4-13`

Giữ chuyển và hàng bảng dưới dạng công thức hiển thị hoặc hình hai ô.

> **Câu hỏi:** Ở Nóng, đổi hành động kế tiếp từ nhanh sang chậm làm mục tiêu nào đổi?
>
> A. Không bên nào
> B. Chỉ Sarsa
> C. Chỉ Q-learning
> D. Cả hai
>
> **Lời giải:** B. Chỉ Sarsa đọc hành động vừa đổi.

Giữ hai phép tính trong khối hiển thị hiện dần. Có thể bỏ câu dài liệt kê chung A, C, D vì phép tính và câu lý do đã phân biệt trực tiếp hai cơ chế.

#### Gợi ý rút `L06-4-14`

> Xe đua dùng \(\gamma=\tfrac12\), \(\varepsilon=\tfrac23\) cố định và bước học Robbins–Monro theo cặp.
>
> **Câu hỏi:**
>
> (a) Tính bảng giá trị của chính sách ε-tham lam tâm \(\pi_{\mathrm{ch}}\).
> (b) Làm tương tự với tâm \(\pi_1\). Bảng nào là điểm dừng của Sarsa?
> (c) Q-learning hội tụ về bảng và chính sách nào?
> (d) So sánh thành tích ở Mát trước và sau khi tắt thăm dò.

Gợi ý kiểm tra tâm có thể chuyển thành thao tác đầu tiên của lời giải, đồng thời dùng hình môi trường thu gọn để cung cấp dữ kiện kiểm chứng.

### 6.3. Kiểm thuật ngữ và câu đủ nghĩa

**`L06-4-02`, `L06-4-04`, `L06-4-06`, `L06-4-08` — Hiểu trực quan thuật toán.**

Nên thay một số cụm rút gọn bằng câu có chủ thể và hành động cụ thể.

- `L06-4-02` — “Chính sách hành vi (behavior policy) chọn hành động sinh dữ liệu.” và “Chính sách đích (target policy) là chính sách được đánh giá.”
- `L06-4-04` — “Q-learning đọc cực đại ở trạng thái kế tiếp. Sarsa đọc hành động đã chọn.”
- `L06-4-06` — “Q-learning chọn hành động kế tiếp sau khi cập nhật bảng.”
- `L06-4-08` — “Khi lượt bị cắt, mục tiêu vẫn dùng giá trị tương lai.”

`L06-4-03` đang dùng nhãn “Phi ví dụ:” ngoài danh sách nhãn được phép. Có thể diễn đạt bằng câu đầy đủ mà vẫn giữ chức năng phi ví dụ.

> Trung bình lợi tức của chính sách chọn đều không đánh giá đúng chính sách chạy nhanh ở Mát.

Tên Sarsa kỳ vọng được giải thích bằng tiếng Anh ở `L06-4-11`, nhưng đã xuất hiện trong khóa `L06-4-00`. Phương án rút khóa ở trên giải quyết luôn điểm này.

### 6.4. Trần trang và thời lượng

Theo bản đồ chung, bài có **71 trang, 5 mạch, 120 phút**. Mạch 4 có 17 trang, 32 phút. Tổng thời lượng chi tiết của 17 trang khớp 32 phút.

Tôi đề xuất giữ nguyên số trang và thời lượng.

Có thể chuyển khoảng 30 giây từ phần đọc bảng so sánh `L06-4-12` và 30 giây từ phần đọc lại bảng kết quả `L06-4-16` sang:

- `L06-4-04` để sinh viên tự chỉ ra ô mà mỗi thuật toán đọc.
- `L06-4-15` để sinh viên giải thích xác suất chuyển và cách kiểm tâm chính sách.

Không cần sử dụng trang dự phòng thứ 72 nếu sắp xếp lại hình và công thức như trên.

## 7. Thứ tự sửa đề nghị

**Ưu tiên cao nhất**

1. `L06-4-04`–`L06-4-05` — Vẽ cùng một hàng Nóng, hai cách đọc và hai kết quả cập nhật. Giữ cùng chuyển trong cả hai trang.
2. `L06-4-00`, `L06-4-07`, `L06-4-09`, `L06-4-10`, `L06-4-16` — Phân biệt hai lượt chạy tay với điểm dừng và định lý hội tụ. Giới hạn kết luận so sánh theo ε.
3. `L06-4-11` — Đưa xác suất và đường tính \(73/32\) lên mặt trang.
4. `L06-4-14`–`L06-4-16` — Cung cấp dữ kiện mô hình để kiểm chứng, nối giá trị trạng thái với giá trị hành động và giải thích nguồn của \(34/19\).

**Ưu tiên tiếp theo**

5. `L06-4-03`, `L06-4-08` — Hoàn thiện ví dụ học khác chính sách và giải thích tại sao mẫu chuyển sử dụng được.
6. `L06-4-10` — Minh họa rủi ro tới Nóng khi còn thăm dò.
7. `L06-4-09`, `L06-4-12`–`L06-4-16` — Rút chữ, kiểm số công thức nội dòng và đo lại bằng công cụ khi dựng.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi không tính điểm trừ cho việc trang tiêu đề mạch thiếu câu dẫn, việc không định nghĩa lại kiến thức Bài 02–05, việc không có chứng minh hội tụ đầy đủ hay việc Q-learning không đi lại toàn bộ vòng của thuật toán chính.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. `L06-4-01` nêu rõ nhu cầu học đích tham lam, nhưng `L06-4-10` chưa cho thấy nguyên nhân hành vi chịu thiệt khi thăm dò. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được quy trình và lý do lấy cực đại, nhưng `L06-4-04` chưa cho thấy trực tiếp hai ô được đọc và `L06-4-11` thiếu cách lấy trọng số. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Đủ vòng cải tiến, còn bước nhảy giữa hai lượt ở `L06-4-04`–`L06-4-05` và sự thay đổi nhóm ba phương pháp ở `L06-4-10`–`L06-4-12`. |
| Trực quan hóa | 8 | Mốc 8. Hình giới hạn, sơ đồ hai vai và bảng chạy tay mang ý chính, nhưng thao tác chọn ô và cơ chế chịu phạt ở `L06-4-04`, `L06-4-10` chưa được vẽ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Các số đều đúng và mục tiêu cực đại có thay số, nhưng thiếu đường tính của Sarsa kỳ vọng và các hệ số Bellman ở `L06-4-11`, `L06-4-15`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. `L06-4-09` có ý tưởng phép co và `L06-4-10` có lý do lý thuyết, nhưng thiếu trực giác về rủi ro và phân biệt điểm dừng với hội tụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Phương trình Bellman dẫn đúng tới listing, nhưng `L06-4-04`–`L06-4-08` chưa nối rõ phân phối mẫu chuyển với khả năng cập nhật từ hành vi khác chính sách. |
