# Nhận xét của Codex: storyboard mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 24 trang (L06-2-00, L06-2-21, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-20, L06-2-02, L06-2-16, L06-2-17, L06-2-01, L06-1-09, L06-1-02, L06-2-07, L06-2-09, L06-2-08, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-18, L06-2-19).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 06 — Mạch 2

**Điều khiển bằng Monte Carlo với chính sách ε-tham lam**

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và hình dự kiến của `storyboard-mach.md`. Tôi chưa dùng ghi chú bài giảng để điền những chỗ còn thiếu trong lời kể.*

### 1.1. Ý đồ của phần này

Em cần tìm cách chọn hành động tốt hơn khi không biết hàm động lực của môi trường. Em sẽ học giá trị của từng cặp trạng thái–hành động từ các lượt tương tác, vừa ưu tiên hành động đang được đánh giá cao, vừa tiếp tục thử những hành động khác.

Phần này đi từ cách cải thiện chính sách khi biết giá trị hành động chính xác đến cách thay các giá trị ấy bằng trung bình lợi tức quan sát được, rồi xem việc tiếp tục thăm dò ảnh hưởng thế nào đến kết quả.

Em chưa kể được đầy đủ vì sao phương pháp dự đoán ở Bài 05 phải thay đổi cả **đơn vị được cập nhật** lẫn **chính sách sinh dữ liệu**. Hai thay đổi này chưa được đặt cạnh nhau trên mặt trang — **không rút ra được từ trang chiếu L06-2-02, L06-2-10**.

### 1.2. Các phương pháp và thuật toán

#### Cải thiện tham lam theo giá trị hành động — L06-2-01

**Ý tưởng.** Nếu biết trước lợi tức kỳ vọng của từng hành động, em có thể chọn hành động tốt nhất bằng cách đọc một hàng của bảng.

**Cách làm.**

1. Xét từng trạng thái.
2. So sánh giá trị của các hành động tại trạng thái ấy.
3. Chọn hành động có giá trị lớn nhất.
4. Dùng các lựa chọn vừa tìm được để lập chính sách mới.

Trên xe đua, khi chính sách cũ chọn đều, lái chậm có giá trị lớn hơn lái nhanh ở cả Mát và Nóng. Chính sách mới luôn lái chậm.

Cách này cải thiện được chính sách vì giá trị lớn nhất không nhỏ hơn giá trị trung bình theo cách chọn cũ. Khi đã có bảng giá trị hành động, phép chọn không cần đọc xác suất chuyển trạng thái.

Em chưa biết các giá trị chính xác trong bảng được tính bằng cách nào khi hàm động lực bị che — **không rút ra được từ trang chiếu L06-2-01**.

#### Chọn hành động ε-tham lam — L06-2-03–L06-2-06

**Ý tưởng.** Dành một phần xác suất để thử đều mọi hành động, rồi dành phần còn lại cho những hành động đang được đánh giá tốt nhất.

**Cách làm.**

1. Đọc hàng ứng với trạng thái hiện tại.
2. Tìm tất cả hành động cùng đạt giá trị lớn nhất.
3. Chia đều phần xác suất thăm dò cho mọi hành động.
4. Chia đều phần xác suất khai thác cho những hành động tốt nhất.
5. Rút một hành động theo các xác suất vừa tính.

Ở Mát sau lượt đầu, lái nhanh được đánh giá cao hơn. Với mức thăm dò bằng một nửa, em chọn nhanh với xác suất ba phần tư và chọn chậm với xác suất một phần tư. Nếu hai hành động đồng hạng, em chọn đều.

So với tham lam thuần, hành động đang bị đánh giá thấp vẫn có cơ hội nhận dữ liệu mới. Tham lam thuần và chọn đều là hai trường hợp biên của quy tắc này.

Em hiểu một hành động có cơ hội được thử lại mỗi khi ghé trạng thái của nó. Vì sao có thể kết luận mọi cặp đều sẽ được thử lại, kể cả khi trạng thái ấy không được ghé nữa — **không rút ra được từ trang chiếu L06-2-04**.

#### Lặp chính sách trong lớp ε-mềm — L06-2-06–L06-2-09

**Ý tưởng.** Giữ xác suất tối thiểu cho từng hành động, rồi phân bổ phần xác suất còn lại sao cho giá trị kỳ vọng tăng nhiều nhất.

**Cách làm.**

1. Bắt đầu bằng một chính sách thỏa mức xác suất tối thiểu.
2. Đánh giá chính xác chính sách đang dùng.
3. Ở mỗi trạng thái, giữ phần xác suất bắt buộc cho mọi hành động.
4. Dồn phần còn lại vào những hành động có giá trị lớn nhất.
5. Đánh giá lại và tiếp tục cho tới khi chính sách không đổi.

Em hiểu vì sao một lần cải thiện không làm giảm giá trị. Phần xác suất bắt buộc được giữ nguyên, còn phần có thể phân bổ lại được chuyển từ một trung bình sang giá trị lớn nhất.

Trên xe đua, phương pháp đi từ chọn đều đến ưu tiên lái chậm ở cả hai trạng thái, rồi ưu tiên lái nhanh ở Mát và lái chậm ở Nóng.

Hai điều em chưa tự giải thích được:

- Vì sao ở vòng thứ hai, lái nhanh ở Mát trở thành lựa chọn tốt hơn — **không rút ra được từ trang chiếu L06-2-09**.
- Vì sao chính sách không đổi ở vòng cuối là chính sách tốt nhất trong toàn bộ lớp ε-mềm — **không rút ra được từ trang chiếu L06-2-09**.

#### Điều khiển Monte Carlo lần ghé đầu — L06-2-10–L06-2-15

**Ý tưởng.** Dùng lợi tức thực tế của các lượt để ước lượng giá trị từng cặp, rồi dùng bảng mới để chọn hành động trong lượt tiếp theo.

**Cách làm.**

1. Đặt các ô giá trị và các bộ đếm về không.
2. Chạy một lượt theo chính sách ε-tham lam, giữ nguyên bảng giá trị trong lượt.
3. Nếu lượt bị cắt trước khi kết thúc thì bỏ lượt đó.
4. Khi lượt kết thúc, tính lợi tức từ từng thời điểm.
5. Duyệt lượt từ đầu đến cuối, chỉ giữ lần xuất hiện đầu tiên của mỗi cặp.
6. Tăng bộ đếm của cặp rồi đưa giá trị trong ô về gần lợi tức vừa nhận.
7. Sang lượt mới, chọn hành động theo bảng đã sửa.
8. Lặp lại đến khi hết số lượt được cấp.

Ở lượt thứ nhất, cặp Mát–nhanh xuất hiện hai lần nhưng chỉ lợi tức lần đầu được dùng. Ở lượt thứ hai, cặp này nhận một lợi tức âm, khiến giá trị trung bình giảm xuống dưới giá trị của Mát–chậm. Chính sách tham lam vì thế chuyển sang lái chậm.

Cách này cho phép học từ tương tác vì các lợi tức được lấy trực tiếp từ dữ liệu. So với lặp chính sách ε-mềm vừa học, em không phải tính chính xác giá trị của cả chính sách trước mỗi lần cải thiện.

Em vẫn còn ba chỗ phải đoán:

- Vì sao lợi tức ở lần ghé đầu là mẫu thích hợp để ước lượng giá trị của cặp — **không rút ra được từ trang chiếu L06-2-10–L06-2-11**.
- Dòng nào trong thuật toán thực hiện bước cải thiện chính sách của hình vòng lặp — **không rút ra được trực tiếp từ trang chiếu L06-2-12**.
- Vì sao kết quả sau hai lượt lại ưu tiên lái chậm dù mục tiêu cuối cùng là tìm chính sách tối ưu — **không rút ra được từ trang chiếu L06-2-14**.

#### Giảm thăm dò theo GLIE — L06-2-16–L06-2-18

**Ý tưởng.** Giảm dần xác suất thăm dò để hành vi ngày càng tham lam, nhưng giảm đủ chậm để mọi cặp vẫn được thử vô hạn lần.

Em đếm riêng số lần ghé từng trạng thái, dùng số đếm ấy để quyết định mức thăm dò và tiếp tục chọn hành động theo quy tắc ε-tham lam.

Lịch giảm theo nghịch đảo số lần ghé được trình bày là thỏa cả hai điều kiện. Giữ mức thăm dò cố định thì chính sách không trở thành tham lam trong giới hạn. Giảm theo nghịch đảo bình phương thì có thể ngừng thử một số hành động quá sớm.

Em hiểu GLIE là yêu cầu đối với cách thăm dò. Em cũng hiểu trang hội tụ chưa cho một định lý bảo đảm điều khiển Monte Carlo sẽ tìm được chính sách tối ưu dưới lịch này.

Vì sao lịch giảm nhanh làm một hành động cụ thể trên xe đua chỉ được thử hữu hạn lần, và điều kiện nào bảo đảm mỗi trạng thái được ghé đủ nhiều — **không rút ra được từ trang chiếu L06-2-17**.

### 1.3. Kể lại các công thức chính

#### Giá trị hành động và cải thiện tham lam — L06-2-01

- \(q_\pi(s,a)\) đo lợi tức kỳ vọng nếu chọn hành động đang xét trước rồi tiếp tục theo chính sách cũ.
- \(\pi(a\mid s)\) cho biết chính sách cũ dành bao nhiêu xác suất cho hành động ấy.
- Tổng các tích là giá trị trung bình của trạng thái dưới chính sách cũ.
- Phép lấy cực đại tìm hành động có giá trị cao nhất trong hàng.
- Kết quả so sánh cho phép lập chính sách mới có giá trị không thấp hơn chính sách cũ.

Ở Mát, \(29/17>19/17\), nên chọn chậm. Giá trị trạng thái cũ là \(24/17\), còn giá trị sau khi đổi chính sách là \(2\).

Cách đi từ hai số của hàng đến giá trị \(2\) sau khi đổi toàn bộ chính sách — **không rút ra được từ trang chiếu L06-2-01**.

#### Xác suất của chính sách ε-tham lam — L06-2-04–L06-2-06

\[
\pi_\varepsilon(a\mid s)
=\frac{\varepsilon}{m(s)}
+(1-\varepsilon)
\frac{\mathbf1\{a\in\mathcal G_Q(s)\}}
{|\mathcal G_Q(s)|}.
\]

Em đọc công thức thành hai phần:

- \(\varepsilon\) là tổng xác suất dành cho chọn đều.
- \(m(s)\) là số hành động để chia phần đó.
- \(\mathcal G_Q(s)\) gồm các hành động đạt giá trị lớn nhất.
- \(1-\varepsilon\) là phần khai thác.
- Mẫu số cuối đếm số hành động đồng hạng cùng nhận phần khai thác.
- Kết quả là xác suất dùng để rút hành động.

Với hai hành động và mức thăm dò bằng một nửa, mỗi hành động được một phần tư trước. Hành động tốt nhất nhận thêm một nửa, thành ba phần tư.

Em đoán ký hiệu \(\mathbf1\{\cdot\}\) dùng để bật hoặc tắt phần khai thác. Quy ước giá trị của ký hiệu này **không rút ra được trực tiếp từ trang chiếu L06-2-04**.

Điều kiện ε-mềm chỉ yêu cầu mỗi hành động nhận ít nhất phần xác suất tối thiểu. Vì vậy phân phối \((0{,}4;0{,}6)\) thỏa sàn một phần tư nhưng không trùng các cách chia của ε-tham lam với mức thăm dò đang xét.

#### Bất đẳng thức cải thiện ε-mềm — L06-2-07–L06-2-08

Ở bất đẳng thức thứ nhất, em dùng xác suất của chính sách mới để lấy trung bình các giá trị hành động của chính sách cũ. Việc đó đo kết quả nếu đổi cách chọn ngay tại trạng thái hiện tại rồi tiếp tục theo chính sách cũ.

Ở Mát, cách chọn mới cho \(53/34\), lớn hơn \(48/34\). Ở Nóng, kết quả là \(-41/17\), lớn hơn \(-84/17\).

Bất đẳng thức thứ hai cho biết nếu thay chính sách ở mọi trạng thái thì giá trị dài hạn cũng không giảm.

Trong công thức của \(w(a)\), em trừ phần xác suất bắt buộc khỏi xác suất cũ rồi chia cho tổng phần còn lại. Kết quả là cách chính sách cũ phân bổ riêng phần được phép thay đổi. Mức sàn bảo đảm các trọng số không âm.

Em chưa thấy một phép thay số cho trường hợp các trọng số hợp lệ. Trang chỉ thay số vào trường hợp có trọng số âm — **không rút ra được từ trang chiếu L06-2-08**.

#### Giá của thăm dò — L06-2-09

Em lấy giá trị tối ưu ở Mát trừ giá trị của chính sách tốt nhất vẫn phải thăm dò.

\[
\frac72-\frac{140}{67}=\frac{189}{134}\approx1{,}41.
\]

Kết quả đo phần giá trị phải hy sinh do giữ thăm dò. Hành động nào của xe đua trực tiếp gây ra tổn thất này — **không rút ra được từ trang chiếu L06-2-09**.

#### Lợi tức và quy tắc cập nhật Monte Carlo — L06-2-11–L06-2-14

\[
Q(S_t,A_t)\leftarrow Q(S_t,A_t)
+\frac1{N(S_t,A_t)}
\bigl[G_t-Q(S_t,A_t)\bigr].
\]

- \(S_t,A_t\) xác định ô cần sửa.
- \(Q\) ở vế phải là ước lượng trước khi sửa.
- \(G_t\) là tổng phần thưởng tương lai đã chiết khấu từ lần ghé đầu của cặp.
- Hiệu trong ngoặc đo mức chênh giữa mẫu mới và ước lượng cũ.
- \(N\) đếm số lần cập nhật, kể cả lần đang thực hiện.
- Nghịch đảo bộ đếm quyết định đưa bao nhiêu phần chênh lệch vào ô.

Ở lượt đầu, các phần thưởng \(2,1,2,-10\) được gán trọng số \(1,1/2,1/4,1/8\), cho lợi tức \(7/4\). Vì đây là lần cập nhật đầu, ô nhận toàn bộ giá trị ấy.

Ở lượt sau, ô Mát–nhanh đã có một mẫu nên nhận một nửa chênh lệch:

\[
\frac74+\frac12\left(-3-\frac74\right)=-\frac58.
\]

Đây là công thức em tự kể lại được rõ nhất trong mạch. Tuy nhiên, khi listing cho phép bước học hằng, vì sao vẫn có thể gọi mỗi ô là trung bình mẫu — **không rút ra được từ trang chiếu L06-2-12, L06-2-19**.

#### GLIE và ba lịch thăm dò — L06-2-16–L06-2-17

Biểu thức \(\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1\) nói rằng tổng xác suất dành cho các hành động tốt nhất theo bảng hiện tại tiến tới một.

Với lịch \(1/n\), mỗi hành động được ít nhất \(1/(2n)\). Em hiểu mỗi thừa số trong tích là cận trên cho xác suất bỏ qua hành động ở một lần ghé. Tích tiến về không nghĩa là xác suất bỏ qua mãi từ một lần ghé nào đó bằng không.

Em chưa biết vì sao tổng hữu hạn của lịch \(1/n^2\) đủ để kết luận âm về thăm dò vô hạn trên xe đua — **không rút ra được từ trang chiếu L06-2-17**.

#### Chi phí — L06-2-15, L06-2-19

Em hiểu thuật toán phải lưu bảng giá trị, các bộ đếm và lượt đang chạy. Chi phí tăng theo độ dài lượt và số hành động phải xem xét.

Điều kiện để độ dài trung bình từ Nóng bằng \(4/\varepsilon\), cũng như lý do xuất hiện tích \(T\,m\) trong chi phí thời gian — **không rút ra được từ trang chiếu L06-2-15, L06-2-19**.

---

## 2. Nhận định sau khi đối chiếu với ghi chú

**Mạch có khung thuật toán tốt, đặc biệt từ L06-2-10 đến L06-2-14. Điểm yếu lớn nhất là sinh viên có thể tính đúng từng ô nhưng chưa tự giải thích được quan hệ giữa định lý cải thiện, bảng học từ mẫu và chính sách thực sự được thực hiện.**

Ba việc nên ưu tiên trước khi dựng trang chiếu:

1. Phân biệt rõ giá trị đúng dùng để phân tích với giá trị ước lượng mà tác tử học được.
2. Cho thấy bằng hình và số nơi chính sách thay đổi sau một lượt.
3. Sửa các phát biểu thiếu giả thiết về thăm dò, hội tụ và việc bỏ lượt bị cắt.

Tôi đã tính lại hai dãy lợi tức, các cập nhật Monte Carlo, ba vòng lặp chính sách ε-mềm và các giá trị so sánh Sarsa–Q-learning bằng phân số. Các kết quả số trong storyboard khớp với ghi chú.

Mạch có 22 trang, thời lượng cộng đúng 38 phút. Toàn bài dự kiến 71 trang, 5 mạch, 120 phút. Các đề xuất dưới đây đều có thể thực hiện trong số trang hiện tại.

## 3. Những điểm cần sửa trước hết

### 3.1. Làm rõ vì sao bài toán cần bảng theo cặp

**L06-2-01–L06-2-03 — Ý đồ của mạch; Từ lý thuyết đến thuật toán**

Bảng ở L06-2-01 đồng thời trình bày giá trị hành động chính xác và giá trị trạng thái trước, sau cải thiện. Sinh viên rất dễ hiểu rằng tác tử bằng cách nào đó đã có sẵn các phân số \(29/17\), \(19/17\).

Điều này đặc biệt dễ gây nhầm ngay sau mạch mở đầu khẳng định hàm động lực bị che.

**Đề xuất sửa L06-2-01.** Thay câu nối bằng:

> Khi đã biết giá trị hành động, phép chọn chỉ cần đọc một hàng.

Đặt chú thích ngắn trên bảng:

> **Ví dụ.** Các giá trị đúng dùng để đối chiếu.

Giữ hai ô cực đại in đậm. Nối hai ô đó với lựa chọn lái chậm bằng mũi tên, tách cột giá trị sau cải thiện khỏi hai cột giá trị hành động bằng một đường phân cách.

**Đề xuất sửa L06-2-02.** Đặt bảng \(V\) bên trái, bảng \(Q\) bên phải. Căn thẳng hàng Mát và Nóng giữa hai bảng.

- Ở hàng Mát bên trái chỉ có \(93/128\).
- Ở hàng Mát bên phải có hai ô \(0\) và \(7/4\).
- Ô \(0\) dùng nền trắng có viền nét đứt, chú thích “chưa ghé”.
- Hai cột ghi rõ “chậm” và “nhanh”.

Thay phần giải thích phi ví dụ bằng câu:

> Bảng \(V\) chỉ có một số mỗi trạng thái nên không phân biệt hai hành động.

Như vậy sinh viên nhìn thấy ngay thuộc tính bị thiếu, đồng thời hiểu số \(0\) là giá trị khởi tạo của ô chưa có dữ liệu.

**L06-2-03** cần ghi rõ hai số \(1\) và \(0\) thuộc tình huống tham lam bị kẹt của L06-1-08–L06-1-09. Chúng xuất hiện ngay sau bảng \((0;7/4)\), khiến người đọc dễ tưởng tác giả đã thực hiện thêm một lần cập nhật Monte Carlo.

Câu nối có thể viết:

> Xét lại lần chọn chậm đầu tiên khi tác tử chỉ khai thác.

### 3.2. Sửa khẳng định quá mạnh về thăm dò

**L06-2-00, L06-2-04, L06-2-17 — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán**

L06-2-04 viết:

> Mọi hành động giữ ít nhất \(\varepsilon/m(s)\), nên không cặp nào bị bỏ mãi.

Kết luận này vượt quá điều đã chứng minh.

- Với \(\varepsilon=0\), mức sàn bằng không.
- Với \(\varepsilon>0\) cố định, còn cần trạng thái tương ứng được ghé vô hạn lần để kết luận về số lần thử.
- Với lịch giảm dần, xác suất dương ở từng lần ghé vẫn có thể giảm quá nhanh. Chính L06-2-17 đưa ra một trường hợp như vậy.

**Đề xuất sửa L06-2-04:**

> **Trực quan.** Khi \(\varepsilon>0\), mỗi lần ghé trạng thái đều cho mọi hành động cơ hội được chọn.

Sửa tương ứng khóa thứ hai của L06-2-00:

> Với ε dương, mọi hành động đều có cơ hội được chọn.

Giữ kết luận mạnh hơn về thăm dò vô hạn cho L06-2-17, sau khi đã nêu đủ điều kiện.

### 3.3. Cho sinh viên nhìn thấy phần xác suất được chia

**L06-2-04–L06-2-06 — Hiểu trực quan thuật toán; Trực quan hóa; Liên kết ví dụ–toán**

Hình ba khung ở L06-2-05 đã chọn đúng các trường hợp cần phân biệt. Tuy nhiên, nếu mỗi thanh chỉ biểu diễn xác suất cuối cùng, sinh viên vẫn phải quay về công thức để hiểu vì sao xác suất thăm dò bằng \(1/2\) lại cho xác suất chọn hành động kém hơn bằng \(1/4\).

**Đề xuất hình cho L06-2-05.**

Trong cả ba khung, trục xác suất từ 0 đến 1 có vạch ngang tại \(1/4\). Mỗi thanh gồm hai phần phân biệt bằng nền và kiểu gạch.

- **Khung trái, Mát sau lượt 1.** Chậm có phần chọn đều \(1/4\). Nhanh có phần chọn đều \(1/4\) và phần khai thác \(1/2\).
- **Khung giữa, Mát khi đồng hạng.** Cả hai thanh đều gồm \(1/4\) chọn đều và \(1/4\) khai thác.
- **Khung phải, luôn nhanh.** Thanh chậm bằng 0, dưới vạch sàn. Khoanh đúng khoảng thiếu từ 0 đến \(1/4\).

Chú giải dùng chung gồm “Chọn đều” và “Khai thác”.

Ở L06-2-04, giải thích ký hiệu chỉ báo bằng lời ngay trong chú giải của số hạng thứ hai:

> Phần khai thác chỉ dành cho các hành động đạt cực đại và được chia đều khi đồng hạng.

Dòng thay số nên gắn trực tiếp với **Mát sau lượt 1**. Điều kiện chỉ có một hành động đạt cực đại phải nhìn thấy trên mặt trang.

**L06-2-06** nên bổ sung điểm \((3/4;1/4)\) vào tập ε-tham lam của hình lồng nhau. Khi đó hình thể hiện đủ ba phân phối có thể có tại một trạng thái với hai hành động và \(\varepsilon=1/2\). Sinh viên có thể tự loại \((0{,}4;0{,}6)\) bằng cách đối chiếu.

### 3.4. Khép kín lập luận từ cải thiện đến điểm dừng

**L06-2-07–L06-2-09 — Cân bằng trực giác–chứng minh; Trực quan hóa; Liên kết ví dụ–toán**

L06-2-07 có một ưu điểm đáng giữ. Cả hai trạng thái đều được thay số, kể cả Nóng với giá trị âm. Sinh viên thấy cải thiện còn có thể là làm một giá trị âm bớt âm.

Khoảng trống xuất hiện khi sang L06-2-08 và L06-2-09.

#### L06-2-08 — Cho thấy phần giữ nguyên và phần thay đổi

Hiện tại công thức dài chứa hai lần cùng một tổng và hai cách phân bổ xác suất. Sinh viên phải tự tìm phần giống nhau giữa các vế.

Nên căn các vế thành hai dòng trong cùng một khối hiển thị. Đặt cùng một kiểu gạch dưới phần chọn đều, khoanh phần trung bình theo \(w\) và phần cực đại tương ứng.

Thay câu “Thế vào, đổi trung bình theo \(w\) thành cực đại” bằng:

> Phần chọn đều giữ nguyên. Dồn phần còn lại vào cực đại chỉ làm giá trị tăng hoặc giữ nguyên.

Đưa ví dụ trọng số hợp lệ vào ngay biểu thức định nghĩa \(w\), cùng khối hiển thị:

\[
w(\mathrm{ch})=
\frac{1/2-1/4}{1/2}
=\frac12.
\]

Chỉ cần một phép thay số ở Mát. Trường hợp \(w(\mathrm{ch})=-1/2\) tiếp tục đóng vai trò phi ví dụ bên dưới.

Nếu chuyển sang hình thanh xác suất, phải rút ngắn phần chữ để tuân thủ trần 40 âm tiết của trang chứng minh có hình.

#### L06-2-09 — Bảng cần cho thấy nguyên nhân đổi chính sách

Đây là trang cần chỉnh nhiều nhất trong cụm lý thuyết. Bảng hiện cho \(v\) và chính sách tham lam theo \(q\), nhưng thiếu chính các giá trị \(q\) quyết định hành động.

Nên bỏ phần số thập phân lặp lại sau các phân số của cột \(v\), dùng khoảng trống để hiện hai giá trị hành động ở Mát.

**Hình đề xuất.** Giữ ba hàng ứng với ba vòng. Ở mỗi hàng, đặt cạnh tên chính sách một cặp thanh ngang có nhãn chậm và nhanh, cùng thang đo.

- Vòng 0 có \(29/17>19/17\), đánh dấu chậm.
- Vòng 1 có \(115/57<119/57\), đánh dấu nhanh.
- Vòng 2 có \(137/67<141/67\), tiếp tục đánh dấu nhanh.

Ở Nóng, ghi gọn rằng chậm luôn có giá trị lớn hơn nhanh trong ba vòng. Hàng cuối nối lựa chọn mới với tâm chính sách hiện tại để thể hiện việc không còn đổi chính sách.

Thêm một câu giải thích giá của thăm dò, lấy từ Nhận xét 06.8:

> Ở Nóng, xe vẫn có xác suất \(1/4\) lái nhanh và nhận \(-10\).

Về lập luận tối ưu trong lớp ε-mềm, nên thay một phần kết luận hiện tại bằng câu:

> Coi phần chọn đều bắt buộc là một phần của môi trường, điểm dừng thỏa điều kiện tối ưu.

Đây là ý tưởng chứng minh có sẵn trong nguồn. Không cần đưa thêm chứng minh dài hay mở rộng sang một bài toán khác.

### 3.5. Làm rõ bước chuyển từ lý thuyết sang Monte Carlo

**L06-2-09–L06-2-12 — Ý đồ của mạch; Mạch dẫn dắt; Từ lý thuyết đến thuật toán**

L06-2-10 là điểm chuyển quan trọng nhất của toàn mạch. Dòng hiện tại:

> Theo khuôn lặp chính sách tổng quát (generalized policy iteration), với hai thay đổi trên hình.

Câu này thiếu chủ ngữ và đòi sinh viên tự nhớ hai đối tượng được thay thế. Phần “Quyết định” của storyboard còn xác nhận hai khác biệt với Bài 05 chỉ được ghi trong ghi chú diễn giả.

**Đề xuất lời trên mặt trang:**

> Điều khiển Monte Carlo áp dụng lặp chính sách tổng quát. Mỗi lượt cập nhật các cặp đã ghé rồi đổi chính sách theo bảng mới.

**Đề xuất sửa hình `gpi-mc-deck.svg`.**

Vẫn dùng hai nút chính là bảng \(Q\) và chính sách, nhưng cho thấy dữ liệu đi qua vòng lặp:

- Nút chính sách ban đầu ghi xác suất ở Mát \((1/2;1/2)\).
- Trên mũi tên sinh dữ liệu, vẽ dãy phần thưởng \(2,1,2,-10\).
- Trên mũi tên đánh giá, ghi “Lần ghé đầu của cặp”.
- Nút bảng có hàng Mát \((0;7/4)\).
- Mũi tên cải thiện quay về chính sách ghi xác suất mới \((1/4;3/4)\).

Đặt cạnh mũi tên đánh giá một câu ngắn:

> Khi giữ chính sách cố định, lợi tức lần ghé đầu ước lượng giá trị của cặp.

Có thể rút bớt câu dẫn để giữ trần chữ. Hình này đồng thời trả lời ba câu hỏi sinh viên thường gặp: dữ liệu đến từ đâu, thay đổi cái gì sau một lượt và kết quả được dùng vào việc gì.

### 3.6. Làm cho listing và chạy tay kể cùng một câu chuyện

**L06-2-11–L06-2-14 — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán; Trực quan hóa**

L06-2-11 đã làm tốt việc giải thích ba thành phần của cập nhật. L06-2-13 và L06-2-14 cũng xử lý đúng lần ghé lặp.

Có bốn điểm cần chỉnh.

**Thứ nhất, L06-2-12 chưa cho thấy bước cải thiện nằm ở đâu.**

Hình L06-2-10 có hai mũi tên đánh giá và cải thiện. Listing chỉ hiện rõ thủ tục cập nhật trung bình. Bước cải thiện nằm ngầm trong thủ tục chọn hành động của lượt sau.

Thêm một chú thích ngắn trong listing, cạnh lời gọi sinh lượt:

> Chính sách của lượt mới đọc bảng vừa cập nhật.

Không cần thêm thủ tục cải thiện hoặc thay đổi thuật toán.

**Thứ hai, L06-2-12 sử dụng hai bộ đếm có ý nghĩa khác nhau.**

Nên trình bày song song:

- \(N(s)\) đếm số lần ghé trạng thái, dùng cho lịch thăm dò.
- \(N(s,a)\) đếm số lần cập nhật cặp, dùng cho bước học trung bình mẫu.

Tại L06-2-13, khi hiện hàng \(t=2\), đánh dấu Mát đã được ghé lần thứ hai nhưng bộ đếm cập nhật của Mát–nhanh vẫn bằng 1. Đây là chỗ phân biệt hai bộ đếm trực quan nhất.

**Thứ ba, L06-2-12 cần thống nhất đầu ra.**

Phần đầu ra nêu bảng, bộ đếm và chính sách. Dòng cuối chỉ trả bảng và bộ đếm. Có thể giữ nguyên listing và viết:

> **Đầu ra:** Bảng giá trị và bộ đếm. Chính sách ε-tham lam được suy ra từ bảng.

Cũng nên dùng \(\mathcal V\) nhất quán cho tập đã ghé để tránh nhầm với bảng giá trị trạng thái \(V\).

**Thứ tư, L06-2-13–L06-2-14 cần giữ cấu trúc hai chiều của bảng.**

Hiện tại kết quả cuối lượt được viết thành một vector bốn số. Thứ tự vector được giải thích trong ghi chú diễn giả, trong khi storyboard chung §1.8 nói thứ tự đã có trên mặt trang.

Thay vector cuối mỗi trang bằng bảng nhỏ hai hàng Mát, Nóng và hai cột chậm, nhanh, đúng bố cục L06-2-02. Tô ô thắng trong từng hàng.

Ở cuối L06-2-14, thêm một câu:

> Hai mẫu chưa đủ để thứ tự ước lượng ở Mát ổn định.

Không hiện phân phối ε-tham lam sau lượt 2 ở đây, để giữ giá trị tự kiểm tra của L06-2-20.

### 3.7. Sửa phần cài đặt và đánh giá để tránh học sai điều kiện

**L06-2-15–L06-2-19 — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán**

#### L06-2-15 — Độ dài lượt phụ thuộc chính sách

Công thức \(4/\varepsilon\) trong ghi chú chỉ áp dụng khi xuất phát từ Nóng dưới chính sách ε-tham lam có tâm \(\pi_1\), với ε dương cố định.

Mặt trang hiện bỏ điều kiện về tâm chính sách, khiến sinh viên có thể áp dụng công thức cho cả bảng sau lượt 2.

Đề xuất:

> Với tâm \(\pi_1\) và ε dương cố định, từ Nóng cần trung bình \(4/\varepsilon\) bước.

Có thể thay dòng này bằng hình kết quả nhỏ cùng nội dung, ghi \(\varepsilon=1/2\) bên cạnh 8 bước. Không cần đưa hệ phương trình tính thời gian chờ lên mặt trang.

Ở quy ước bỏ lượt, phải làm rõ hệ quả:

> Lượt bị cắt thiếu lợi tức đầy đủ. Bỏ các lượt ấy có thể gây chệch.

#### L06-2-16–L06-2-17 — Tách hai điều kiện GLIE

Cấu trúc hai cột kiểm tra từng thuộc tính khá tốt. Hai phi ví dụ đã được chọn đúng mục đích, mỗi lịch làm hỏng một thuộc tính.

L06-2-17 cần bổ sung giả thiết của Ví dụ 06.9:

> Giả sử mỗi trạng thái được ghé vô hạn lần. Lịch đếm riêng số lần ghé từng trạng thái.

Phần tích vô hạn nên có lời dẫn ngay trên trang:

> Xác suất bỏ qua mãi một hành động từ lần ghé \(n_0\) không vượt quá

Sau đó mới đặt biểu thức tích.

Với lịch \(1/n^2\), tổng hữu hạn chưa cho sinh viên biết hành động nào sẽ mất cơ hội. Có thể dùng dòng giải thích lấy từ chính xe đua:

> Ở Nóng, lái nhanh nhận \(-10\), nên sau khi bị đánh giá thấp, hành động này chỉ còn được chọn nhờ thăm dò.

Gắn kết luận với việc tổng các xác suất chọn hành động không tham lam hữu hạn. Ghi chú đã cung cấp lập luận bằng bổ đề Borel–Cantelli. Nếu dùng tên bổ đề trên trang, phải giải thích ý nghĩa ngay lần đầu, hoặc chỉ giữ diễn giải bằng lời.

#### L06-2-18 — Phân biệt điểm bất động và bảo đảm hội tụ

Hai hàng hiện tại có thể khiến sinh viên hiểu rằng đã có chứng minh Monte Carlo với ε cố định luôn hội tụ.

Nên đổi tiêu đề cột “Bảo đảm” thành “Kết luận và điều kiện”, rồi diễn đạt:

- **ε cố định.** Nếu đánh giá đúng và bước cải thiện trả lại chính sách cũ, chính sách đó tốt nhất trong lớp ε-mềm. Với Monte Carlo, đây là đích khi bảng ổn định.
- **GLIE.** Chưa có định lý hội tụ tổng quát cho điều khiển Monte Carlo đang xét. Các lợi tức trong một ô đến từ nhiều chính sách khác nhau.

Giữ dẫn nguồn Sutton và Barto theo ghi chú. Cụm “khởi đầu thăm dò” hiện xuất hiện lần đầu ngay trong bảng đánh giá mà chưa được giải thích. Có thể bỏ cụm này khỏi mặt trang vì đó là một biến thể khác, đã có trong phần đọc thêm của ghi chú.

#### L06-2-19 — Sửa hai phát biểu thiếu phạm vi

“Mỗi ô là trung bình mẫu” chỉ đúng với bước học nghịch đảo số lần cập nhật. L06-2-12 còn cho phép bước học hằng.

“Không chệch với chính sách cố định” còn thiếu điều kiện lượt không bị bỏ, theo Nhận xét 06.12.

Đề xuất nội dung rút gọn:

- Với bước học \(1/N\), mỗi ô là trung bình mẫu.
- Lợi tức không chệch khi chính sách cố định và không bỏ lượt.
- Hai lợi tức \(7/4\) và \(-3\) minh họa độ dao động lớn.
- Mỗi bước đọc một hàng gồm \(m\) hành động, nên một lượt tốn \(O(Tm)\).

Giữ các công thức bộ nhớ trong bảng chi phí. Có thể đưa ý “chờ hết lượt” vào tiêu đề hoặc hình dòng thời gian để giảm chữ.

**Hình đề xuất cho L06-2-19.** Vẽ bốn chuyển của lượt 1 từ trái sang phải. Dưới ba chuyển đầu, bảng \(Q\) giữ nguyên. Sau chuyển thứ tư, đặt dấu cập nhật đầu tiên. Hình này cũng chuẩn bị trực tiếp cho giới hạn có số ở L06-3-01.

---

## 4. Kiểm tra khung trình bày từng khái niệm

### Bảng giá trị hành động ước lượng — L06-2-02

Có định nghĩa, ví dụ và phi ví dụ. Bảng \(V\) là phi ví dụ phù hợp vì thiếu đúng chiều hành động.

**Điểm trừ — Từ lý thuyết đến thuật toán.** Thuộc tính bị vi phạm chỉ được nói ở ghi chú diễn giả. Cần đưa lên mặt trang như đề xuất tại §3.1.

Liên hệ thực tế có thể dùng một chú thích ngắn về việc bộ điều khiển tàu lượn lưu giá trị theo trạng thái và hành động, lấy từ ứng dụng của ghi chú §1.3.

### Thăm dò và khai thác — L06-2-03

Có ví dụ phân biệt hai hành động trên cùng một hàng. Tuy nhiên, cụm “hành động khác” dễ làm sinh viên đồng nhất **chọn đều** với **chọn hành động không tham lam**.

**Điểm trừ — Hiểu trực quan thuật toán.** Nên dùng chính trường hợp chọn đều nhưng vẫn rút được hành động tốt nhất để phân biệt cơ chế rút ngẫu nhiên với kết quả hành động cuối cùng. Hai màu hoặc hai kiểu gạch trong hình L06-2-05 giải quyết được việc này.

### Chính sách ε-tham lam — L06-2-04–L06-2-06

Đây là cụm khái niệm được tổ chức tốt nhất. Có định nghĩa, hai ví dụ khác nhau về đồng hạng, phi ví dụ dưới sàn và quan hệ tổng quát–riêng.

**Điểm trừ — Liên kết ví dụ–toán.** Điều kiện của phép thay số và ý nghĩa ký hiệu chỉ báo chưa đủ rõ. Cần gắn số với một hàng cụ thể của xe đua.

**Điểm trừ — Ý đồ của mạch.** Thiếu liên hệ thực tế ngay sau tính chất. Ghi chú §2.1 đã có ví dụ DQN trên Atari dùng ε-tham lam với mức thăm dò giảm dần rồi giữ nhỏ. Có thể dùng một dòng kết quả ở L06-2-06, thay phần câu nối chung chung.

### Chính sách ε-mềm — L06-2-06–L06-2-09

Quan hệ bao hàm được thể hiện bằng hình và được sử dụng ngay trong mệnh đề cải thiện. Đây là lựa chọn hợp lý.

**Điểm trừ — Liên kết ví dụ–toán.** Hình hiện dùng các phân phối ở Mát để đại diện cho cả chính sách mà chưa nói rõ phạm vi. Ghi “Ở Mát, với \(\varepsilon=1/2\)” trên hình. Nếu dùng phân phối \((0{,}4;0{,}6)\) làm ví dụ chính sách ε-mềm của toàn xe đua, cần ghi áp dụng ở cả hai trạng thái.

Liên hệ ứng dụng có thể gắn với giá của việc buộc chính sách luôn giữ cơ hội cho hành động rủi ro tại L06-2-09.

### GLIE — L06-2-16–L06-2-18

Có định nghĩa và hai phi ví dụ kiểm tra hai thuộc tính độc lập. Cách chọn ví dụ tốt.

**Điểm trừ — Cân bằng trực giác–chứng minh.** Thiếu giả thiết mọi trạng thái được ghé vô hạn và thiếu mắt xích từ tổng hữu hạn tới hành động bị bỏ.

Liên hệ thực tế ngắn có thể thay một phần chữ trong L06-2-17:

> Lịch thực hành giữ ε ở \(0{,}05\), nên không đạt điều kiện tham lam trong giới hạn khi có hành động kém hơn.

Đây là ứng dụng của định nghĩa vào lịch đã có trong ghi chú, không mở thêm ví dụ tính tay.

---

## 5. Kiểm tra trình tự NT-RL-14 theo mười bước

Phần kiểm tra dưới đây dùng `storyboard-chung.md` để xác định vị trí của các mạch còn lại. Chỉ mạch 2 có đầy đủ đặc tả từng mặt trang trong bộ tệp được cung cấp. Vì vậy các nhận định về mạch 1, 3 và 4 ở mức kiểm tra cấu trúc và đối chiếu nguồn.

### 1. Bài toán — Đạt về cấu trúc

**L06-1-05, L06-1-07.** Bài toán tìm chính sách khi không biết hàm động lực được đặt đúng ở mạch mở đầu. Hai giới hạn của công cụ cũ có trong khung chung.

Cần giữ rõ sự phân biệt giữa mục tiêu lý tưởng \(\pi_*\) và đầu ra gần tối ưu có thể thu được từ dữ liệu hữu hạn, đúng Định nghĩa 06.1.

Bìa L06-1-01 không có luận điểm. L06-1-11 chỉ đặt câu hỏi trung tâm, đúng ngoại lệ NT11.

### 2. Ví dụ và mốc so sánh — Đạt

**L06-1-06–L06-1-09.** Xe đua, \(\gamma=1/2\), hai lượt cũ và mốc tham lam kẹt ở giá trị \(2\) so với \(7/2\) tạo được nhu cầu học bảng theo cặp và tiếp tục thăm dò.

Cần bảo toàn sự phân biệt giữa mốc dùng phần thưởng một bước ở L06-1-08–L06-1-09 và bảng dùng lợi tức ở L06-2-02–L06-2-03.

### 3. Ứng dụng thực tế có nguồn — Đạt về vị trí

**L06-1-10.** Đặt đúng trước phần tính chất. Ghi chú §1.3 có nguồn cho tàu lượn, bộ điều khiển DRAM và DQN trên Atari.

Storyboard chung xác nhận có nguồn và năm ở ghi chú diễn giả. Chưa có đủ mặt trang L06-1-10 để xác nhận người học nhìn thấy cách gắn từng ứng dụng với nguồn. Khi dựng, nên dùng tên tác giả và năm ngắn gọn nếu cần thể hiện nguồn trực tiếp.

### 4. Tính chất bài toán — Đạt, còn một chỗ chuyển yếu

**L06-2-01–L06-2-09.** Thứ tự hợp lý, từ giá trị hành động đến bảng ước lượng, thăm dò, ε-tham lam, ε-mềm, cải thiện và điểm dừng.

**Điểm trừ — Mạch dẫn dắt, L06-2-02–L06-2-03.** Đang dùng bảng sau lượt 1 bỗng quay về bảng của tình huống tham lam bị kẹt mà không báo rõ việc đổi ngữ cảnh.

Cách sửa là gọi lại tên tình huống ở đầu L06-2-03. Không cần đổi thứ tự trang.

L06-2-09 vẫn thuộc phần tính chất vì phân tích lặp chính sách với đánh giá đúng. Không tính đây là lỗi đưa đánh giá của Monte Carlo lên trước thuật toán.

### 5. Ý tưởng kèm một cập nhật tính tay — Đạt một phần

**L06-2-10–L06-2-11.** Có vòng lặp, công thức, tính \(G_0=7/4\), cập nhật ô và đổi phân phối hành động.

**Điểm trừ — Mạch dẫn dắt, L06-2-09–L06-2-11.** Thiếu câu chuyển giải thích rõ hai thay đổi từ Monte Carlo dự đoán của Bài 05. Trong khi đó, storyboard chung §1.5 đã ghi đây là một thành phần của ý tưởng thuật toán.

Sửa ngay L06-2-10 theo §3.5. Giữ nguyên vị trí của phép tính tay trước listing.

### 6. Thuật toán và chạy tay ngay sau listing — Đạt

**L06-2-12–L06-2-14.** Listing có thủ tục chính và các thủ tục con có tên. Hai trang chạy tay nằm ngay sau, dùng hiện dần từng hàng, không chen phần đánh giá vào giữa.

Đếm theo các dòng dự kiến, listing nằm trong giới hạn hai cột, mỗi cột không quá 14 dòng. Cần kiểm tra độ rộng thực tế của các chú thích dài để tránh phát sinh dòng khi dựng.

Các vấn đề ở đây thuộc độ rõ của thuật toán, đã nêu tại §3.6, không phải lỗi thứ tự.

### 7. Cài đặt — Đạt

**L06-2-15.** Đúng vị trí, không có đoạn mã, nêu các quy ước quan trọng.

Cần sửa phạm vi của \(4/\varepsilon\) và hệ quả của bỏ lượt bị cắt.

### 8. Đánh giá — Đạt về thứ tự, thiếu điều kiện trên mặt trang

**L06-2-16–L06-2-19.** Có GLIE, các lịch, điểm dừng với ε cố định, độ chệch, phương sai, thời gian, bộ nhớ và giới hạn phải chờ hết lượt.

**Điểm trừ — Mạch dẫn dắt, L06-2-15–L06-2-16.** Sau ba quy ước cài đặt, trang tiếp theo lập tức chuyển sang GLIE. Sinh viên phải tự nhớ lại khoảng thiếu \(1{,}41\) ở L06-2-09 để giải thích vì sao cần giảm ε.

Thay câu mở L06-2-16 bằng:

> Giữ ε cố định phải trả giá cho thăm dò. Muốn tiến tới chính sách tối ưu, cần giảm ε đủ chậm.

Cách này nối trực tiếp điểm dừng của chính sách ε-mềm với nhu cầu GLIE.

### 9. Hai cải tiến — Đạt về cấu trúc vòng rút gọn

#### Sarsa — L06-3-01–L06-3-10

Storyboard chung bố trí đúng trình tự:

- L06-3-01 nêu giới hạn có số. Monte Carlo chờ bốn bước mới cập nhật, còn chính sách luôn chậm có giá trị \(2\) nhưng không tạo lượt kết thúc.
- L06-3-02–L06-3-03 chuyển sang mục tiêu một bước, cập nhật đầu cho kết quả \(1\).
- L06-3-04 tô các dòng thay đổi.
- L06-3-05 chạy tay trên lượt 1.
- L06-3-06–L06-3-10 nêu cài đặt và đánh giá.

Cần giữ đúng Định lý 06.18 tại L06-3-07–L06-3-08. Với biểu diễn bảng, các giả thiết nền của Nhận xét 06.16, số chuyển không giới hạn, chính sách GLIE bảo đảm mọi cặp được thử vô hạn lần và bước học thỏa Robbins–Monro theo từng cặp, \(Q_t\) hội tụ hầu chắc chắn về \(q_*\).

Bước học hằng \(1/2\) của phần chạy tay không thỏa điều kiện Robbins–Monro. Sinh viên cần nhìn thấy sự khác biệt giữa cấu hình minh họa và cấu hình của định lý.

#### Q-learning — L06-4-01–L06-4-12

Storyboard chung bố trí đúng giới hạn của Sarsa trước khi đưa ra cải tiến.

Với \(\varepsilon=2/3\), ở Mát, Sarsa có \(33/17>30/17\), nên ưu tiên chậm. Giá trị tối ưu lại có \(11/4<7/2\), nên ưu tiên nhanh.

L06-4-02 cần giữ quan hệ tổng quát–riêng mà ghi chú đã nêu. Trong khuôn học khác chính sách, chính sách sinh dữ liệu \(b\) có thể khác chính sách đích \(\pi\). Học theo chính sách là trường hợp \(b=\pi\).

L06-4-04–L06-4-07 chọn đúng chuyển phân biệt hai thuật toán. Tại \(t=2\) của lượt 1, Sarsa dùng hành động nhanh thực sự được chọn ở Nóng, còn Q-learning dùng giá trị lớn nhất của hàng Nóng. Hai mục tiêu lần lượt bằng \(2\) và \(19/8\).

L06-4-09 phải giữ các giả thiết nền, Robbins–Monro theo cặp và mọi cặp được cập nhật vô hạn lần hầu chắc chắn. Q-learning không đòi chính sách hành vi phải GLIE.

**L06-4-10–L06-4-12** cần bảo toàn cả hai trường hợp của Nhận xét 06.25:

- Với \(\varepsilon=2/3\), tại các điểm dừng, Sarsa có hành vi an toàn hơn ở Mát. Giá trị hành vi khi còn thăm dò là \(32/17\), cao hơn \(34/19\) của Q-learning.
- Khi tắt thăm dò trong trường hợp này, Sarsa đạt \(2\), Q-learning đạt \(7/2\).
- Với \(\varepsilon=1/2\), hai bên cùng có tâm \(\pi_1\).

Như vậy kết luận so sánh luôn đi kèm điều kiện và thời điểm đánh giá.

Không có căn cứ để yêu cầu hai cải tiến thực hiện lại toàn bộ vòng của thuật toán chính.

### 10. Câu hỏi và bài tập — Đạt về cấu trúc

- L06-1-08–L06-1-09 có câu hỏi và lời giải.
- L06-2-20 có câu hỏi nhanh cùng lời giải hiện dần. L06-2-21 là đề Bài tập 06.2, không đưa lời giải lên mặt trang.
- L06-3-11–L06-3-12 có câu hỏi và bài tập.
- L06-4-13 có câu hỏi. L06-4-14–L06-4-16 đặt bài tập tổng hợp và lời giải ở cuối mạch nội dung cuối.

**Điểm trừ — Mạch dẫn dắt, L06-2-20–L06-2-21.** Câu hỏi nhanh kiểm tra xác suất sau lượt 2, sau đó bài tập quay lại đánh giá chính xác chính sách chọn đều. Bài tập đúng nguồn nhưng chưa giải thích vì sao tác giả đưa mô hình trở lại sau khi vừa học điều khiển phi mô hình.

Thêm câu mở cho L06-2-21:

> Dùng mô hình xe đua đã biết để kiểm tra bước cải thiện mà Monte Carlo đang ước lượng.

Cần cho phép sinh viên tra lại xác suất chuyển của xe đua khi làm bài. Hai lượt quan sát và bảng \(v_{\pi_{\mathrm{deu}}}\) trên mặt trang chưa tự cung cấp đầy đủ dữ kiện mô hình cho yêu cầu tính bằng Bellman.

Không cần chuyển bài tập sang mạch khác.

---

## 6. Rà soát văn phong, mật độ và ranh giới kiến thức

### 6.1. Trang tiêu đề mạch

**L06-2-00 — Ý đồ của mạch**

Năm khóa hiện tại đều hướng tới kiến thức thu được. Đúng cấu trúc NT-RL-18, không cần thêm câu dẫn.

Tuy nhiên, năm khóa dài gần bằng năm câu hoàn chỉnh. Có thể rút thành các cụm kiến thức sau:

- Cải thiện theo giá trị hành động không cần mô hình.
- Thăm dò bằng chính sách ε-tham lam.
- Cải thiện không giảm giá trị trong lớp ε-mềm.
- Monte Carlo ước lượng từng cặp bằng lợi tức.
- GLIE duy trì thăm dò khi tiến dần tới tham lam.

Khóa cuối mô tả đúng thuộc tính GLIE, tránh gợi ý rằng GLIE đủ để bảo đảm hội tụ của Monte Carlo.

### 6.2. Câu đủ nghĩa và tên ở lần xuất hiện đầu

**L06-2-01, L06-2-03, L06-2-08, L06-2-10, L06-2-18 — Hiểu trực quan thuật toán; Liên kết ví dụ–toán**

Các câu nên chỉnh trực tiếp:

- **L06-2-01.** “So hai hành động không đọc \(p\): dùng giá trị của cặp” nên thành “Giá trị hành động cho phép so sánh hai lựa chọn mà không cần biết hàm động lực.”
- **L06-2-03.** “hành động khác, để có dữ liệu sửa nó” nên thành “thử hành động khác để cập nhật ước lượng của hành động ấy”.
- **L06-2-08.** “Định lý 04.14” nên gọi bằng tên “định lý cải thiện chính sách”. Sinh viên cần nhớ kết quả được sử dụng. Số hiệu bài cũ không cần xuất hiện tại đây.
- **L06-2-10.** Viết lại câu về lặp chính sách tổng quát với chủ ngữ rõ ràng.
- **L06-2-18.** Bỏ hoặc giải thích “khởi đầu thăm dò” ở lần xuất hiện đầu tiên.

Các nhãn “Phi ví dụ:” tại L06-2-02 và L06-2-05, “Trường hợp riêng:” tại L06-2-06 cũng cần đối chiếu danh sách nhãn được phép. Có thể dùng câu hoàn chỉnh dưới hình, chẳng hạn “Chính sách luôn nhanh vi phạm mức xác suất tối thiểu.” Vẫn giữ đầy đủ chức năng phi ví dụ.

### 6.3. Mật độ mặt trang

**L06-2-04, L06-2-06–L06-2-08, L06-2-11–L06-2-12, L06-2-15–L06-2-20 — Trực quan hóa**

Số đếm dự kiến trong storyboard có dấu hiệu thấp hơn lượng chữ đang mô tả. Ví dụ L06-2-11 ghi khoảng 36 âm tiết, nhưng riêng câu nối, chú giải ba số hạng, câu đổi chính sách và dòng trực quan đã có khoảng 60 đơn vị chữ khi thay mỗi công thức nội dòng bằng một đơn vị.

Các trang cần ưu tiên đo lại:

- **L06-2-04, L06-2-06, L06-2-07, L06-2-08, L06-2-12.** Nhiều hơn bốn biểu thức nội dòng theo cách viết hiện tại. Không nên dùng lập luận “chỉ có một ký hiệu mới” để thay cho việc kiểm giới hạn nội dòng.
- **L06-2-11.** Chú giải và dòng trực quan có phần trùng ý. Rút chú giải thành “ước lượng cũ”, “nghịch đảo số lần cập nhật”, “lợi tức lần ghé đầu”.
- **L06-2-15.** Có thể bỏ câu “Ba quy ước giữ mã khớp với chạy tay” để lấy chỗ cho điều kiện độ dài lượt.
- **L06-2-17.** Tiêu đề hiện bắt đầu bằng “Ví dụ”, trong khi mục số đếm áp trần 80 của trang so sánh. Nên đổi thành “So sánh ba lịch thăm dò theo số lần ghé”.
- **L06-2-18, L06-2-19.** Bảng có nhiều chữ hơn số đếm ước lượng, nhất là phần giải thích nguyên nhân.
- **L06-2-20.** Bốn đáp án, lời giải và ba lý do loại phương án sai cần được kiểm trên trạng thái đã hiện đầy đủ.

Đây là rà soát ở mức storyboard. Chưa có HTML dựng xong hoặc kết quả `deck_lint.py`, nên chưa thể xác nhận số đếm chính thức và trung vị toàn bài.

### 6.4. Ranh giới với Bài 02–05

Phần lớn mạch giữ đúng ranh giới.

- L06-2-01 nhắc lại \(q_\pi\) và vận dụng cải thiện chính sách, không cần thêm định nghĩa.
- L06-2-08 chỉ cần viện dẫn định lý cải thiện chính sách.
- L06-2-10 dùng lại khuôn lặp chính sách tổng quát.
- L06-2-11–L06-2-13 dùng lại Monte Carlo lần ghé đầu và bước học trung bình mẫu.
- L06-2-12 gọi lại thủ tục tính lợi tức đã học, không cần viết lại.

Phần cần bổ sung là **cách những công cụ cũ thay đổi khi chuyển sang điều khiển**. Các đề xuất tại L06-2-02, L06-2-10 và L06-2-12 đáp ứng việc này mà không mở lại nội dung định nghĩa của bài trước.

---

## 7. Thứ tự ưu tiên khi sửa storyboard

**Ưu tiên cao nhất, sửa trước khi dựng hình**

- **L06-2-04, L06-2-15, L06-2-17–L06-2-19.** Bổ sung điều kiện còn thiếu, sửa các phát biểu dễ dẫn đến kết luận sai.
- **L06-2-09.** Hiện số hạng quyết định đổi hành động và lý do điểm dừng tối ưu trong lớp ε-mềm.
- **L06-2-10–L06-2-12.** Nối trực tiếp lợi tức mẫu, bước đánh giá và bước cải thiện với listing.
- **L06-2-21.** Làm rõ dữ kiện mô hình được phép dùng khi giải bài tập.

**Ưu tiên tiếp theo, sửa khi đặc tả hình**

- **L06-2-02–L06-2-03.** Phân biệt bảng theo trạng thái, bảng theo cặp và hai tình huống sinh số.
- **L06-2-05–L06-2-06.** Dùng thanh xác suất phân lớp, hiện đủ ba phân phối ε-tham lam.
- **L06-2-13–L06-2-14.** Duy trì bảng hai chiều và thể hiện việc đổi thứ tự hành động.
- **L06-2-19.** Dùng dòng thời gian bốn chuyển để chuẩn bị cho Sarsa.

Các chỉnh sửa này không đòi thêm trang, thêm mạch hay thêm ví dụ tính tay thứ hai.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Có một vấn đề nên xác nhận khi hoàn thiện công cụ kiểm tra, không tính thêm vào điểm: tại L06-2-04, L06-2-06 và L06-2-07, phần số đếm của storyboard đang diễn giải giới hạn ký hiệu nội dòng theo số ký hiệu mới. Trong khi đó, luật cố định được cung cấp quy định riêng giới hạn bốn ký hiệu nội dòng và một phần tử mới. Công cụ dựng bài sẽ kiểm hai giới hạn này theo cùng cách nào?

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy nhu cầu học giá trị theo cặp và duy trì thăm dò, nhưng L06-2-10 chưa làm rõ hai thay đổi từ bài toán dự đoán sang điều khiển. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên kể được quy trình và lý do chính, còn phải tự tìm bước cải thiện trong listing L06-2-12. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Vòng thuật toán đúng thứ tự, nhưng các chuyển tiếp L06-2-02–03, L06-2-09–10 và L06-2-15–16 còn cần người giảng nối ý. |
| Trực quan hóa | 8 | Mốc 8. Hình xác suất và bảng chạy tay mang ý chính, còn quá trình đổi hành động ở L06-2-09 và thời điểm cập nhật ở L06-2-19 chưa được thể hiện trực quan. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Hai công thức trung tâm có thay số đúng, còn thiếu đường giải thích cho trọng số ở L06-2-08, lựa chọn ở L06-2-09 và độ dài lượt ở L06-2-15. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7. Có ý tưởng chứng minh cải thiện, nhưng kết luận về điểm dừng và các giả thiết thăm dò, độ chệch ở L06-2-04, L06-2-09, L06-2-17–19 còn thiếu mắt xích quan trọng. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Các tính chất dẫn được tới bảng theo cặp và ε-tham lam, nhưng L06-2-10–12 chưa giải thích đầy đủ vì sao mẫu lần ghé đầu thay được giá trị đúng và cách chính sách mới được thực hiện. |
