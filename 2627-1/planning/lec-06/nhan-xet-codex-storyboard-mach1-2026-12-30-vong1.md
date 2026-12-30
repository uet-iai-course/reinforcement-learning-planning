# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 11 trang (L06-1-05, L06-1-06, L06-1-10, L06-1-07, L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-08, L06-1-09, L06-1-11).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-1-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 06 — Mạch 1. Mở đầu

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung dự kiến xuất hiện trên mặt trang và mô tả hình, kể cả năm mục tiêu mà L06-1-03 dẫn chiếu tới. Tôi chưa dùng ghi chú bài giảng để bổ sung lời kể.*

### 1.1. Ý đồ của phần này

Ở Bài 05, em đã biết đánh giá một chính sách cố định từ các lượt tương tác. Bây giờ em cần tìm cách điều khiển xe tốt hơn, nhưng bảng giá trị trạng thái chưa giúp em chọn hành động khi không biết xác suất chuyển, còn việc luôn chọn hành động đang có điểm cao nhất có thể khiến em mắc kẹt.

Phần này dùng hai lượt xe đua để chỉ ra hai khó khăn đó, rồi đặt câu hỏi làm thế nào để học được một chính sách tốt chỉ từ tương tác.

### 1.2. Các phương pháp và thuật toán

#### Cải thiện chính sách bằng cách nhìn trước một bước — L06-1-02, L06-1-07

**Ý tưởng.** Em so sánh kết quả trước mắt và triển vọng tương lai của từng hành động rồi chọn hành động tốt nhất.

Em thực hiện như sau:

1. Xét từng hành động có thể chọn ở trạng thái hiện tại.
2. Tính phần thưởng nhận được và xem hành động ấy có thể đưa xe đến những trạng thái nào.
3. Lấy giá trị của các trạng thái tiếp theo, cân theo khả năng xe đi đến từng trạng thái và giảm trọng số của phần tương lai.
4. Cộng hai phần rồi chọn hành động có kết quả lớn nhất.

Cách này có thể cải thiện chính sách vì em lựa chọn dựa trên giá trị của từng hành động. Khó khăn là em cần biết xác suất chuyển, trong khi bài toán mới che các xác suất ấy.

Vì sao bảo đảm cải thiện ở L06-1-02 không đồng nghĩa với việc chọn được hành động tối ưu từ bảng TD ở L06-1-07, em **không rút ra được từ trang chiếu**.

#### Dự đoán bằng Monte Carlo — L06-1-02, L06-1-06

**Ý tưởng.** Em dùng lợi tức quan sát được trong lượt chạy để sửa dự đoán về giá trị trạng thái.

Em chạy xe theo một chính sách, quan sát các phần thưởng, xác định lợi tức từ trạng thái đang xét, so với dự đoán cũ rồi điều chỉnh dự đoán về phía kết quả vừa quan sát.

Cách này giúp em đánh giá chính sách khi không biết mô hình. Em vẫn chưa biết nên thay đổi chính sách như thế nào.

Quy tắc xử lý khi cùng một trạng thái xuất hiện nhiều lần trong một lượt, em **không rút ra được từ trang chiếu** ở L06-1-02.

#### Dự đoán bằng TD(0) — L06-1-02, L06-1-07

**Ý tưởng.** Em dùng phần thưởng vừa nhận cùng dự đoán về trạng thái kế tiếp để sửa dự đoán hiện tại.

1. Quan sát xe thực hiện một hành động.
2. Ghi nhận phần thưởng và trạng thái mới.
3. Kết hợp phần thưởng với giá trị dự đoán của trạng thái mới.
4. Điều chỉnh giá trị trạng thái cũ theo sai lệch vừa tìm được.

So với Monte Carlo, em có thể sử dụng ngay thông tin của chuyển vừa xảy ra.

Trang cho kết quả của bảng sau hai lượt. Giá trị khởi tạo và mức điều chỉnh ở mỗi lần cập nhật, em **không rút ra được từ trang chiếu** ở L06-1-07.

#### Tham lam theo trung bình phần thưởng một bước — L06-1-08, L06-1-09

**Ý tưởng.** Em ghi điểm riêng cho từng hành động ở mỗi trạng thái và luôn chọn hành động đang có điểm cao nhất.

1. Ban đầu mọi hành động đều có điểm bằng không.
2. Nếu các hành động bằng điểm nhau, em chọn ngẫu nhiên đều.
3. Giả sử lần đầu em lái chậm ở Mát.
4. Em nhận một điểm và cập nhật điểm trung bình của hành động chậm.
5. Xe vẫn ở Mát. Hành động chậm đang có điểm cao hơn hành động nhanh.
6. Em tiếp tục lái chậm, nên không thu được dữ liệu nào về hành động nhanh.

Cách này cho phép so sánh trực tiếp hai hành động mà không cần biết xác suất chuyển. Tuy nhiên, nó không giải được bài toán tìm chính sách tốt vì em có thể bỏ qua một hành động tốt hơn mãi mãi.

Em chưa biết bảng điểm này khác bảng giá trị hành động được nhắc ở mục tiêu học tập như thế nào. Sự khác biệt đó **không rút ra được từ trang chiếu** ở L06-1-05 và L06-1-08.

#### Điều khiển Monte Carlo với chính sách ε-tham lam — L06-1-03, L06-1-04

Em đoán phương pháp này dùng kết quả của các lượt đã chạy để đánh giá hành động, đồng thời cho phép thử những hành động chưa được đánh giá cao.

Hình cho biết phương pháp này xử lý hiện tượng tham lam bị kẹt và có hạn chế là phải chờ hết lượt.

Cách chọn hành động, cách cập nhật bảng, thời điểm thay đổi chính sách và ý nghĩa cụ thể của ε **không rút ra được từ trang chiếu** ở L06-1-03, L06-1-04.

#### Sarsa — L06-1-03, L06-1-04, L06-1-10

Em biết Sarsa dùng mục tiêu một bước theo chính sách. Em đoán nó giải quyết việc phải chờ hết lượt của Monte Carlo.

Một bước ấy cần những thông tin nào, em cập nhật ô nào và vì sao kết quả phụ thuộc vào việc thăm dò, em **không rút ra được từ trang chiếu**.

#### Q-learning — L06-1-03, L06-1-04, L06-1-10

Em biết đây là phương pháp học khác chính sách. Em đoán phương pháp này liên quan đến việc tách cách chọn hành động khi học khỏi điều mà em muốn học.

Hai chính sách đó là gì, phương pháp thay đổi phép tính nào của Sarsa và khi nào sự thay đổi ấy có lợi, em **không rút ra được từ trang chiếu**.

#### DQN — L06-1-10

Em biết DQN được dùng trên trò chơi Atari và thuộc nhóm sử dụng xấp xỉ hàm để lưu giá trị hành động.

Tên DQN có nghĩa gì, nó giữ lại phần nào của Q-learning và tại sao phải thay bảng, em **không rút ra được từ trang chiếu**.

### 1.3. Các công thức chính

#### Giá trị nhìn trước một bước — L06-1-02

\[
Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s').
\]

Em hiểu rằng:

- \(s\) là trạng thái hiện tại, \(a\) là hành động em định thực hiện.
- \(r(s,a)\) là phần thưởng trước mắt của hành động ấy.
- \(s'\) là một trạng thái mà xe có thể đi tới.
- \(p(s'\mid s,a)\) cho biết khả năng đi tới trạng thái ấy.
- \(V(s')\) cho biết triển vọng từ trạng thái tiếp theo.
- Tổng các tích là triển vọng trung bình sau khi thực hiện hành động.
- \(\gamma\) làm giảm trọng số của phần tương lai.

Em dùng kết quả để so sánh các hành động ở cùng một trạng thái.

#### Quy tắc cải thiện chính sách — L06-1-02

\[
\pi'(s)\in\arg\max_a Q_{v_\pi}(s,a)
\quad\Rightarrow\quad v_{\pi'}\ge v_\pi.
\]

Em chọn hành động có giá trị nhìn trước lớn nhất ở mỗi trạng thái. Trang cho biết chính sách mới có giá trị không thấp hơn chính sách cũ.

Vai trò của việc dùng đúng giá trị của chính sách cũ trong bảo đảm này và điều gì xảy ra khi thay bằng bảng học từ hai lượt, em **không rút ra được từ trang chiếu** ở L06-1-02, L06-1-07.

#### Quy tắc cập nhật dự đoán — L06-1-02

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em lấy kết quả dùng để sửa dự đoán trừ đi dự đoán hiện tại. Nếu kết quả lớn hơn, em tăng dự đoán. Nếu nhỏ hơn, em giảm dự đoán. Bước học quyết định em sửa nhiều hay ít.

Monte Carlo dùng lợi tức của lượt làm mục tiêu. TD(0) dùng phần thưởng vừa nhận cộng với giá trị đã chiết khấu của trạng thái kế tiếp. Trạng thái kết thúc có giá trị bằng không.

#### Đầu ra của bài toán — L06-1-05, L06-1-06

\[
v_\pi\approx v_*,\qquad Q\approx q_*.
\]

Em cần tìm chính sách có giá trị gần tối ưu hoặc học một bảng đủ tốt để lựa chọn hành động tham lam.

Trong ví dụ xe đua, trang cho em biết nên lái nhanh ở Mát và lái chậm ở Nóng.

Tại sao chính sách này có hai giá trị \(7/2\) và \(5/2\), hai giá trị được sắp theo thứ tự nào và tác tử có được biết chúng khi học hay không, em **không rút ra được từ trang chiếu** ở L06-1-06.

#### Hai dãy lợi tức — L06-1-06

Em thấy lượt thứ nhất có bốn phần thưởng lần lượt là \(2,1,2,-10\). Lượt thứ hai có ba phần thưởng là \(1,2,-10\).

Em biết hệ số chiết khấu bằng một nửa. Em hiểu lợi tức phụ thuộc cả những phần thưởng nhận sau hành động hiện tại.

Tuy nhiên, đường tính từ từng mũi tên đến các số \(7/4,-1/2,-3,-10\) và lý do cùng một hành động nhanh ở Mát có thể cho hai lợi tức khác nhau **không rút ra được từ trang chiếu** một cách trực tiếp ở L06-1-06.

#### So sánh hai hành động ở Mát — L06-1-07

Khi lái nhanh, em nhận hai điểm ngay. Sau đó xe có thể ở Mát hoặc Nóng. Em cần lấy giá trị của từng trạng thái nhân với xác suất tương ứng, cộng lại rồi chiết khấu.

Em thấy bảng so sánh cho hai kết quả:

- Với xác suất thật, chậm được khoảng \(1{,}36\), nhanh được \(0{,}35\), nên chọn chậm.
- Với xác suất giả định, chậm vẫn được \(1{,}36\), nhanh được \(2{,}36\), nên chọn nhanh.

Em hiểu cùng một bảng giá trị trạng thái có thể dẫn đến hai lựa chọn khác nhau.

Đường tính đầy đủ của nhánh chậm, lý do giá trị của nó giữ nguyên và vì sao có thể giả định lái nhanh luôn về Mát dù vừa quan sát xe đi đến Nóng, em **không rút ra được từ trang chiếu** ở L06-1-07.

#### Giá trị khi mắc kẹt — L06-1-09

Em hiểu hành động chậm được một điểm mỗi lần, còn hành động nhanh giữ điểm bằng không vì chưa được thử. Vì vậy em tiếp tục chọn chậm.

Hình lại ghi giá trị của việc luôn lái chậm bằng \(2\), so với \(7/2\) của chính sách tối ưu.

Vì sao một ô có điểm bằng \(1\) nhưng chính sách tương ứng có giá trị bằng \(2\), em **không rút ra được từ trang chiếu** ở L06-1-09.

---

## 2. Nhận định chung

**Mạch có một câu chuyện sư phạm tốt và nên giữ cấu trúc hai lần thất bại.**

- L06-1-07 cho thấy biết giá trị trạng thái vẫn chưa đủ để chọn hành động.
- L06-1-08–09 cho thấy có điểm riêng cho từng hành động vẫn có thể mắc kẹt.
- L06-1-11 đặt câu hỏi dẫn sang điều khiển Monte Carlo.

Điểm đáng sửa nhất là sinh viên đang phải tự phân biệt **ba loại số xuất hiện liên tiếp**:

1. Giá trị của một trạng thái.
2. Trung bình phần thưởng tức thời của một hành động.
3. Giá trị dài hạn của một hành động.

Nếu không làm rõ, sinh viên dễ hiểu rằng chỉ cần đổi bảng \(V\) thành bảng \(Q\), rồi thêm chút ngẫu nhiên, là đã có thuật toán điều khiển Monte Carlo. Khi ấy, ý nghĩa của việc học từ lợi tức gần như bị mất.

Tôi đề nghị giữ 11 trang và 14 phút của mạch, tập trung sửa L06-1-05–09. Bản đồ chung hiện có 71 trang, 120 phút. Các đề xuất dưới đây không cần tăng số trang.

## 3. Những điểm cần sửa trước khi dựng trang

### 3.1. L06-1-05 — Làm rõ sự chuyển đổi từ dự đoán sang điều khiển

**Tiêu chí bị trừ — Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Trang hiện có đủ ba thành phần giả thiết, dữ liệu và đầu ra. Tuy nhiên, câu quan trọng nhất của bài toán mới lại nằm ngoài mặt trang, đó là mỗi chuyển chỉ cho biết kết quả của hành động đã chọn.

Đây chính là lý do khiến vấn đề thăm dò xuất hiện. Sinh viên cần nhìn thấy nó trước khi gặp tình huống mắc kẹt.

Ngoài ra, đầu ra hiện chỉ ghi gần tối ưu, trong khi câu chuyện của bài cần một đích rõ ràng là tìm \(\pi_*\).

**Đề xuất sửa**

Chuyển phần nhắc lại Bài 05 lên L06-1-02. Dùng phần diện tích tiết kiệm được để trình bày định nghĩa ngắn hơn.

> **Định nghĩa.** MDP hữu hạn, động lực cố định, quan sát đủ trạng thái, \(0\leq\gamma<1\).
>
> Tác tử được đổi chính sách, chỉ thấy kết quả hành động đã chọn.
>
> **Đầu ra:** Tìm chính sách tối ưu \(\pi_*\) khi chưa biết \(p\).

Có thể dùng một công thức hiển thị riêng để giữ ý nghĩa xấp xỉ trong thực hành.

\[
v_\pi\approx v_*
\qquad\text{hoặc}\qquad
Q\approx q_*.
\]

**Hình đề xuất.** Vẽ một trạng thái Mát có hai nhánh chậm và nhanh. Nhánh tác tử vừa chọn dẫn đến phần thưởng và trạng thái tiếp theo. Nhánh còn lại dừng ở một ô trống có dấu hỏi. Chú thích ngắn trên nhánh này là “Chưa có dữ liệu”.

Khi sang L06-1-09, dùng lại đúng ô trống ấy. Sinh viên sẽ thấy hậu quả của việc không thử một hành động.

### 3.2. L06-1-05–06 — Bổ sung phi ví dụ đúng một thuộc tính

**Tiêu chí bị trừ — Mạch dẫn dắt; Ý đồ của mạch.**

Mục “Cụm khái niệm” dự kiến đặt phi ví dụ ở ghi chú diễn giả. Sinh viên chỉ đọc mặt trang sẽ không gặp phi ví dụ.

Hơn nữa, dùng toàn bộ bài toán dự đoán của Bài 05 làm phi ví dụ có thể thay đổi đồng thời hai đặc điểm đã nêu trong ghi chú:

- Chính sách sinh dữ liệu được giữ cố định.
- Đầu ra cần tìm là bảng giá trị trạng thái.

Vì vậy, đây chưa phải phi ví dụ sạch theo yêu cầu chỉ vi phạm một thuộc tính.

**Đề xuất sửa tại L06-1-06**

Giữ nguyên xe đua, hai lượt, mục tiêu tìm chính sách và quyền lựa chọn hành động. Chỉ thay đổi khả năng truy cập mô hình.

> Nếu đề bài cho thêm hàm động lực, đây là bài toán điều khiển có mô hình.

**Hình đề xuất.** Dùng một bản thu nhỏ của chính đồ thị xe đua. Đồ thị chính có dấu hỏi trên các xác suất. Bản thu nhỏ hiện các xác suất thật, giữ nguyên mọi cạnh, hành động và phần thưởng.

Không cần một ví dụ khác hay một phép tính khác. Sự thay đổi duy nhất nhìn thấy được là tác tử có hay không có quyền đọc mô hình.

Trình tự khái niệm khi ấy là định nghĩa ở L06-1-05, ví dụ và phi ví dụ ở L06-1-06, tính chất thể hiện qua L06-1-07–09, liên hệ thực tế ở L06-1-10.

### 3.3. L06-1-06 — Phân biệt dữ liệu học với nghiệm dùng để đối chiếu

**Tiêu chí bị trừ — Ý đồ của mạch; Liên kết ví dụ–toán; Trực quan hóa.**

Trang hiện đưa hai lượt quan sát và chính sách tối ưu vào cùng một bố cục. Sinh viên có thể hiểu rằng tác tử đã được cung cấp nghiệm hoặc hai lượt đủ để suy ra nghiệm.

Trong ghi chú §1.1, nghiệm của Bài 04 chỉ dùng để so sánh. Tác tử không biết nghiệm ấy. Thông tin này cần xuất hiện trên mặt trang.

**Đề xuất sửa**

Thay dòng “Đầu ra” hiện tại bằng:

> **Nhắc lại:** Nghiệm Bài 04 chỉ dùng để đối chiếu. Tác tử chưa biết nghiệm này.

Dùng hình thay phần mô tả dài về chính sách:

- Đặt hai nút Mát và Nóng cạnh nhau ở một vùng riêng.
- Dưới Mát ghi “nhanh” và \(7/2\).
- Dưới Nóng ghi “chậm” và \(5/2\).
- Đặt tên chính sách \(\pi_1\) cạnh hai lựa chọn.
- Phân cách vùng đối chiếu khỏi vùng dữ liệu quan sát bằng một đường mảnh.

Cách này giải thích luôn thứ tự của vector giá trị và tránh việc sinh viên phải suy đoán.

**Đường tính nên có trên trang**

Chọn duy nhất lợi tức sẽ được dùng lại ở L06-2-11.

\[
G_0
=2+\frac12\cdot1+\frac14\cdot2+\frac18(-10)
=\frac74.
\]

Hiện dần các số hạng cùng bốn mũi tên của lượt thứ nhất. Mỗi lần bấm, làm nổi một phần thưởng và số hạng tương ứng.

Không cần tính lại cả bảy lợi tức. Một đường tính mẫu là đủ để sinh viên tự đọc phần còn lại.

**Chi tiết hình có giá trị sư phạm cao:** đánh dấu hai lần xuất hiện của cặp (Mát, nhanh) trong lượt thứ nhất. Nối lần thứ nhất với \(7/4\), lần thứ hai với \(-3\). Sinh viên sẽ nhận thấy cùng một cặp có thể cho các lợi tức quan sát khác nhau, chuẩn bị trực tiếp cho Monte Carlo lần ghé đầu.

### 3.4. L06-1-07 — Biến hai dấu hỏi thành một phép so sánh có thể tự kiểm

**Tiêu chí bị trừ — Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Đây là trang quan trọng nhất của mạch và cũng là trang đáng đầu tư hình nhất.

Hiện hình chỉ vẽ hành động nhanh, trong khi bảng kết quả yêu cầu so sánh cả nhanh lẫn chậm. Sinh viên phải tự dựng nửa còn lại của phép tính.

Có thêm một vấn đề về suy luận. Giả định \(p(\mathrm M\mid\mathrm M,\mathrm{nh})=1\) không thể sinh ra hai lượt đã quan sát, vì trong cả hai lượt xe đều từng đi từ Mát đến Nóng khi lái nhanh.

Phép tính trong ghi chú đúng nếu hiểu đây là một thay đổi giả định của môi trường để khảo sát sự phụ thuộc vào \(p\). Cần nói rõ điều đó, tránh khiến sinh viên tưởng đây là hai mô hình đều phù hợp với dữ liệu.

**Đề xuất hình thay thế**

Vẽ một cây có gốc Mát, chia thành hai nhánh hành động ngang hàng.

- Nhánh chậm ghi phần thưởng \(1\), dẫn về Mát với \(V(\mathrm M)=93/128\).
- Nhánh nhanh ghi phần thưởng \(2\), chia tiếp thành Mát và Nóng.
- Hai lá của nhánh nhanh ghi lần lượt \(93/128\) và \(-117/16\).
- Xác suất trên hai cạnh nhanh ban đầu là hai dấu hỏi.
- Giữ quy ước chậm nét liền, nhanh nét đứt.

Cho hình hiện theo ba lần bấm.

**Lần đầu**, hiện hai hành động và giá trị tại các lá. Sinh viên nhìn thấy giá trị trạng thái đã biết nhưng trọng số của nhánh chưa biết.

**Lần tiếp theo**, hiện xác suất thật và hai phép tính.

\[
\begin{aligned}
Q_V(\mathrm M,\mathrm{ch})
&=1+\frac12\frac{93}{128}\approx1{,}36,\\
Q_V(\mathrm M,\mathrm{nh})
&=2+\frac12\left(
\frac12\frac{93}{128}
+\frac12\frac{-117}{16}\right)\approx0{,}35.
\end{aligned}
\]

Tô nền ô chậm.

**Lần cuối**, giữ nguyên các giá trị ở lá, thay hai xác suất của nhánh nhanh bằng \(1\) và \(0\). Hiện giá trị \(2{,}36\), chuyển nền nổi sang ô nhanh.

Nếu giữ số liệu nguồn, nên có câu sau:

> **Giả thiết:** Chỉ để so sánh, xét một môi trường khác trong đó lái nhanh luôn giữ xe ở Mát.

Một cách chặt chẽ hơn là dùng xác suất giả định \(4/5\) và \(1/5\). Khi ấy, cả hai mô hình đều có thể sinh ra hai lượt đã quan sát.

\[
Q_V(\mathrm M,\mathrm{nh})
=2+\frac12\left(
\frac45\frac{93}{128}
+\frac15\frac{-117}{16}\right)
=\frac{499}{320}\approx1{,}56.
\]

Vì \(1{,}56>1{,}36\), lựa chọn vẫn đảo chiều. Đây là phương án thay số cho phản chứng trên chính xe đua, cần cập nhật đồng bộ với ghi chú nếu tác giả chọn dùng.

**Câu kết đề xuất**

> **Kết luận:** Cùng bảng \(V\), hai mô hình có thể cho hai lựa chọn khác nhau.

Câu kết này phát biểu đúng điều hình vừa chứng minh. Việc học trực tiếp giá trị hành động sẽ được giải thích ở L06-2-01.

### 3.5. L06-1-07 — Phân biệt giá trị đúng và giá trị ước lượng

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Một sinh viên chú ý có thể đặt ra thắc mắc hợp lý:

- L06-1-06 cho biết chính sách tối ưu chọn nhanh ở Mát.
- L06-1-07 dùng xác suất thật lại chọn chậm ở Mát.
- L06-1-02 vừa nhắc định lý cải thiện chính sách.

Ba thông tin này tương thích, nhưng storyboard chưa giúp sinh viên tự giải thích.

Bảng \(V\) sau hai lượt là một ước lượng. Định lý cải thiện được nhắc ở L06-1-02 sử dụng \(v_\pi\) đúng. Hơn nữa, ngay cả một bước cải thiện đúng cũng chưa nhất thiết đạt tối ưu.

**Đề xuất sửa**

Đặt cạnh cây một bước ở L06-1-07 một chú thích ngắn:

> **Lưu ý:** \(V\) sau hai lượt chỉ là ước lượng.

Trong dòng nhắc lại bảng TD, bổ sung điều kiện tạo bảng:

> TD(0) của Bài 05 dùng \(V_0=0\) và \(\alpha=\tfrac12\).

Các giá trị của \(V\) đã xuất hiện ở lá cây nên không cần lặp lại trong câu dẫn.

Không cần định nghĩa lại TD(0) hoặc chứng minh lại định lý cải thiện.

### 3.6. L06-1-08–09 — Tách điểm thưởng tức thời khỏi giá trị hành động

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.**

Đây là điểm có nguy cơ gây hiểu sai lớn nhất.

L06-1-05 dùng \(Q\approx q_*\). L06-1-08 dùng cùng chữ \(Q\) cho trung bình phần thưởng một bước. Sau đó L06-2-02 lại dùng \(Q\) cho bảng ước lượng giá trị hành động dài hạn.

Với xe đua, sự khác biệt đặc biệt rõ:

- Thưởng tức thời khi lái chậm ở Mát bằng \(1\).
- Giá trị khi luôn lái chậm bằng \(2\).
- Giá trị tối ưu của hành động chậm ở Mát bằng \(11/4\).

Ba con số trả lời ba câu hỏi khác nhau.

**Đề xuất sửa L06-1-08**

Dùng một hàng hai ô ghi bằng chữ “Thưởng trung bình”, không cần đưa thêm ký hiệu mới. Trong hàng có hai cột chậm và nhanh, cùng khởi tạo bằng \(0\).

Đặt dưới hàng điểm một vòng tự chuyển Mát → Mát, ghi “chậm, \(+1\)”.

Phần chữ có thể rút thành:

> Chọn hành động có thưởng trung bình lớn nhất, đồng hạng chọn đều. Lần đầu chọn chậm.
>
> **Câu hỏi:** Khi nào xe thử nhanh ở Mát?

Giữ bốn phương án ngắn. Có thể thay phương án C bằng “Khi hai ô lại bằng nhau” để kiểm tra trực tiếp sự biến đổi của bảng.

**Đề xuất sửa L06-1-09**

Cho hiện dần ba trạng thái của cùng hàng điểm:

- Ban đầu, chậm \(0\), nhanh \(0\).
- Sau lần đầu, chậm \(1\), nhanh \(0\).
- Sau nhiều lần, chậm \(1\), nhanh \(0\).

Vẽ mũi tên từ ô chậm quay lại chính nó. Ô nhanh giữ nguyên, ghi “Chưa được thử”.

Bên dưới, đưa thêm một phép tính:

\[
v_{\pi_{\mathrm{ch}}}(\mathrm M)
=1+\frac12+\frac14+\cdots
=2<\frac72.
\]

Đây là một dòng vừa cung cấp trực giác vừa giải thích kết quả. Nó giúp sinh viên phân biệt thưởng của một bước với giá trị dài hạn của chính sách.

**Câu kết nên có**

> Hành động chưa được thử không có dữ liệu để sửa ước lượng.

Câu này dẫn trực tiếp đến nhu cầu thăm dò ở L06-2-03.

### 3.7. L06-1-10 — Cho ứng dụng thực tế một quyết định cụ thể và một nguồn nhìn thấy được

**Tiêu chí bị trừ — Trực quan hóa; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Trang hiện có bốn ứng dụng đúng với ghi chú §1.3. Tuy nhiên, người học phải tiếp nhận đồng thời Sarsa, Q-learning, DRAM, DQN, Atari, Lunar Lander và xấp xỉ hàm trước khi hiểu thuật toán chính.

Câu “Hai hàng giữa thay bảng bằng xấp xỉ hàm và giữ mục tiêu cập nhật” còn đòi sinh viên biết mục tiêu cập nhật nào được giữ.

Nguồn cũng mới được dự kiến đặt trong ghi chú diễn giả. Điều này có thể đáp ứng kiểm tra kỹ thuật của deck, nhưng sinh viên đọc trang chưa kiểm chứng được ứng dụng.

**Đề xuất ưu tiên một ứng dụng làm hình chính.**

Chọn tàu lượn theo cột khí nóng, lấy từ `ghi-chu.md`, §1.3, Reddy và cộng sự (2016), được trình bày trong Sutton và Barto (2018), §16.8.

Hình gồm:

- Một tàu lượn đang ở cạnh cột khí nóng.
- Hai tư thế nghiêng cánh biểu diễn hai lựa chọn.
- Một đường bay đậm là hành động đã thực hiện.
- Một đường bay mờ là hành động chưa thực hiện.
- Một mũi tên thẳng đứng biểu diễn kết quả độ cao quan sát được.

Phần chữ có thể dùng:

> Tàu lượn học cách điều chỉnh góc nghiêng cánh từ kết quả những lần bay trước.
>
> Reddy và cộng sự (2016) dùng Sarsa để học cách điều khiển này.

Dùng hình hai nhánh tương tự L06-1-05 và L06-1-09. Sinh viên nhận ra ngay điểm chung giữa xe đua và điều khiển tàu lượn.

Nếu muốn giữ đủ bốn ứng dụng, nên rút hình thành bốn hàng có tên hệ thống, hành động cần chọn và nguồn. Cột cách lưu giá trị hành động có thể trở lại khi sinh viên đã hiểu bảng \(Q\).

Không cần thêm ví dụ tính tay.

### 3.8. L06-1-11 — Giữ đúng vai trò trang vấn đề trung tâm

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Trang hiện có một câu nối và một hộp câu hỏi. Theo ngoại lệ NT11 trong yêu cầu chấm, trang này chỉ có một hộp “Câu hỏi:”.

Chuyển câu nối về L06-1-09 hoặc để L06-2-01 tiếp nhận hai nhu cầu đã hình thành.

Giữ nguyên hộp:

> **Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?

Không cần đưa câu trả lời, điều kiện hội tụ hoặc tên ba thuật toán vào trang này.

## 4. Rà soát các trang khung và mật độ

### L06-1-01 — Bìa

**Đạt.** Tên bài ngắn, không có câu luận điểm. Không cần bổ sung hình hoặc câu dẫn.

### L06-1-02 — Tiên quyết và quy ước

**Tiêu chí bị trừ — Trực quan hóa; Mạch dẫn dắt.**

Hai khối công thức cần thiết, nhưng đặt cạnh nhau dưới dạng văn bản liên tiếp sẽ khiến sinh viên khó nhận ra vì sao phải nhắc lại đúng hai công cụ này.

Đề nghị tổ chức thành hai vùng rõ ràng:

- Vùng dự đoán từ lượt, có Monte Carlo và TD(0), đầu ra là \(V\).
- Vùng cải thiện chính sách, nhận \(V\) và cần thêm \(p\).

Vẽ đường nối từ đầu ra của vùng thứ nhất tới vùng thứ hai. Đặt một dấu hỏi tại đầu vào \(p\).

Hình này thể hiện ngay điểm gián đoạn giữa Bài 05 và bài toán mới. Giữ đúng hai khối công thức hiện có, không định nghĩa lại kiến thức cũ.

### L06-1-03 — Mục tiêu học tập

**Tiêu chí bị trừ — Ý đồ của mạch.**

Năm mục tiêu đáp ứng số dòng quy định. Tuy nhiên, mục tiêu đầu tiên hiện bắt đầu từ cải thiện chính sách ε-tham lam. Năng lực giải thích vì sao dự đoán chưa đủ để điều khiển đã biến mất khỏi mặt trang.

Có thể viết lại năm dòng như sau:

1. Giải thích vì sao dự đoán chưa đủ để điều khiển.
2. Cải thiện chính sách ε-tham lam theo giá trị hành động.
3. Thực hiện điều khiển Monte Carlo trên hai lượt.
4. Tính và phân biệt cập nhật Sarsa và Q-learning.
5. Kiểm tra điều kiện hội tụ của từng thuật toán.

Nếu dùng phương án này, cần giữ tên tiếng Anh của ε-tham lam ở lần đầu và kiểm lại giới hạn từng dòng. Nội dung phân biệt học theo và khác chính sách phải được thể hiện rõ trong mục tiêu thứ tư hoặc giữ nguyên mục tiêu hiện tại nếu tác giả ưu tiên năng lực ấy.

### L06-1-04 — Nội dung

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Mạch dẫn dắt.**

Sơ đồ neo là lựa chọn đúng. Ba ô nét đứt cần mô tả giới hạn bằng câu có chủ thể rõ hơn.

Đề xuất thay:

- “tham lam thuần bị kẹt” bằng “Tham lam có thể bỏ sót hành động tốt.”
- “chờ hết lượt” bằng “Monte Carlo phải chờ lượt kết thúc.”
- “học giá trị thăm dò” bằng “Sarsa học giá trị của chính sách đang thăm dò.”

Đặc biệt, “giá trị thăm dò” dễ khiến sinh viên hiểu là một đại lượng đo lợi ích của thăm dò.

Có thể bổ sung trực giác bằng ba hình nhỏ ngay trong các khối thuật toán:

- Monte Carlo có một dãy chuyển và mũi tên cập nhật ở cuối dãy.
- Sarsa có một mũi tên cập nhật sau mỗi chuyển, nối tới hành động thực sự được chọn.
- Q-learning có một hàng gồm hai ô và mũi tên tới ô lớn nhất.

Không cần trình bày công thức của ba thuật toán ở mạch mở đầu. Sơ đồ chỉ cần giúp người học kể được sự khác nhau ở mức ý tưởng.

### Kiểm tra mật độ chữ

**Tiêu chí bị trừ — Trực quan hóa.**

Tôi đếm sơ bộ các đoạn chữ đã viết trong dấu ngoặc kép, thay mỗi công thức nội dòng bằng một đơn vị, chưa cộng chữ trên hình và phần lớn tiêu đề bảng. Kết quả cho thấy một số ước lượng của storyboard thấp đáng kể so với nội dung thực tế.

- **L06-1-02:** khoảng 49 đơn vị thay vì 36.
- **L06-1-05:** khoảng 75 đơn vị thay vì 34.
- **L06-1-06:** khoảng 58 đơn vị thay vì 35.
- **L06-1-08:** khoảng 72 đơn vị thay vì 34.
- **L06-1-09:** khoảng 37 đơn vị, gần trần trước khi cộng nhãn hình.

Đây là phép đếm sơ bộ trên Markdown, chưa phải kết quả của `deck_lint.py`. Tuy vậy, L06-1-05 và L06-1-08 chắc chắn cần biên tập lại trước khi dựng.

L06-1-05 còn dùng nhãn **“Dữ liệu:”** ngoài danh sách nhãn được phép. Có thể đổi thành **“Đầu vào:”** hoặc viết thành câu đầy đủ trong hộp định nghĩa.

Với L06-1-06, cần kiểm riêng số công thức nội dòng trong bảng. Storyboard hiện đếm các công thức ngoài bảng nhưng chưa nêu rõ cách xử lý toàn bộ các dãy và vector trong bảng khi áp dụng giới hạn bốn công thức nội dòng. Nên dựng dãy chuyển thành hình có các nút và mũi tên thực sự, giúp đọc được cấu trúc của lượt.

## 5. Kiểm trình tự NT-RL-14 của toàn bài

Phần này đối chiếu `storyboard-chung.md`, đặc biệt các mục 1.4–1.11 và mục 2, với `ghi-chu.md`. Các mạch 2–5 chỉ có bản đồ và thông tin dẫn chiếu trong bộ tệp được cung cấp, nên kết luận về các mạch đó là kết luận ở mức thiết kế.

### 5.1. Mười bước của một bài toán

**1. Bài toán — L06-1-05: Đạt về vị trí, cần sửa cách nêu đích.**

Chỉ có một bài toán điều khiển phi mô hình. Cần làm nổi việc tìm \(\pi_*\) khi không biết \(p\) và chỉ quan sát kết quả hành động đã chọn.

**2. Ví dụ — L06-1-06–09: Đạt.**

Xe đua, \(\gamma=1/2\), đúng hai lượt của Bài 05. Hai trường hợp thất bại đều dựng trên cùng môi trường. Không phát sinh ví dụ tính tay thứ hai.

**3. Ứng dụng thực tế có nguồn — L06-1-10: Đạt về vị trí, chưa đủ đối với người chỉ đọc trang.**

Các ứng dụng có căn cứ trong ghi chú §1.3. Cần đưa nguồn của ít nhất ứng dụng chính lên mặt trang.

Đây là điểm trừ của **Mạch dẫn dắt**, vì sinh viên chưa thấy được bằng chứng cho bước chuyển từ bài toán mẫu sang ứng dụng thực tế.

**4. Tính chất — L06-2-01–09: Đúng thiết kế.**

Thứ tự dự kiến hợp lý:

- Cải thiện theo \(q_\pi\) không cần đọc \(p\).
- Học bảng giá trị hành động.
- Duy trì thăm dò.
- Chính sách ε-tham lam và lớp ε-mềm.
- Cải thiện trong lớp ε-mềm.

L06-2-06 đã được giao nhiệm vụ nói rõ tham lam là ε-tham lam với \(\varepsilon=0\), chọn đều ứng với \(\varepsilon=1\), và ε-tham lam là trường hợp riêng của ε-mềm.

Không cần thêm định nghĩa về \(q_\pi\), \(q_*\), cải thiện chính sách hoặc lặp chính sách tổng quát.

**5. Ý tưởng và một cập nhật tính tay — L06-2-10–11: Đạt theo bản đồ.**

Chuỗi cần giữ là:

\[
G_0=\frac74
\longrightarrow Q(\mathrm M,\mathrm{nh})=\frac74
\longrightarrow
\pi_\varepsilon(\mathrm{nh}\mid\mathrm M)=\frac34.
\]

Điểm tốt là phép tính đi đến thay đổi hành vi. Sinh viên sẽ thấy học giá trị dẫn đến thay đổi chính sách như thế nào.

Đường tính ở L06-1-06 cần chuẩn bị trực tiếp cho chuỗi này.

**6. Trang thuật toán và chạy tay ngay sau đó — L06-2-12–14: Đạt theo bản đồ.**

L06-2-12 dự kiến chia thủ tục chính, chọn ε-tham lam và cập nhật trung bình. L06-2-13–14 chạy tay hiện dần trên hai lượt.

Cần giữ nổi bật dòng bỏ qua lần ghé thứ hai của (Mát, nhanh) ở lượt thứ nhất. Đây là nơi sinh viên dễ lấy nhầm \(-3\) thay cho \(7/4\).

**7. Cài đặt — L06-2-15: Đạt theo bản đồ.**

Các điểm cần xuất hiện gồm xử lý đồng hạng, nhận diện lần ghé đầu của cặp, cách tính lợi tức và xử lý lượt chưa kết thúc. Không cần mã trên trang.

**8. Đánh giá — L06-2-16–19: Đạt theo bản đồ.**

Đã có chỗ dành cho điểm dừng với ε cố định, GLIE, chệch–phương sai và chi phí.

Cần giữ chính xác sự phân biệt giữa điểm dừng giả định bảng ổn định và định lý hội tụ. Đặc biệt, điều khiển Monte Carlo dưới GLIE không có định lý hội tụ tổng quát trong phạm vi ghi chú.

**9. Cải tiến — L06-3-01–12 và L06-4-01–16: Đúng vòng rút gọn.**

Sarsa bắt đầu bằng hạn chế phải chờ hết lượt. Q-learning bắt đầu bằng hạn chế học giá trị của chính sách còn thăm dò. Cả hai đã có số liệu mở đầu, thay đổi ở listing, chạy tay và đánh giá.

**10. Câu hỏi và bài tập — L06-1-08, L06-2-20–21, L06-3-11–12, L06-4-13–16: Đúng vị trí tổng thể.**

Mỗi mạch nội dung có câu hỏi. Bài tập tổng hợp 06.6 nằm cuối mạch nội dung cuối, trước Tổng kết.

Cần bảo đảm L06-4-14 chỉ nêu đề và L06-4-15–16 có nhãn “Lời giải:” trên mặt trang. Bản đồ hiện ghi chung ba trang có lời giải, chưa đủ để xác nhận việc tách đề và lời giải đã được thực hiện chính xác.

### 5.2. Các điểm lệch trình tự cần tính vào Mạch dẫn dắt

**L06-1-05–06 — Thiếu phi ví dụ trên mặt trang.** Trình tự khái niệm bị khuyết giữa ví dụ và tính chất. Dùng chính xe đua và chỉ thay đổi quyền đọc mô hình như mục 3.2.

**L06-1-03–04, L06-1-10 — Thuật ngữ xuất hiện trước khi có ý nghĩa trực quan.** Sarsa, Q-learning, ε-tham lam và học khác chính sách có thể được báo trước trong mục tiêu và nội dung. Tuy nhiên, cần gắn mỗi tên với một vai trò dễ hiểu trên sơ đồ neo. L06-1-10 hiện còn đưa thêm xấp xỉ hàm trước khi sinh viên hiểu đối tượng được xấp xỉ.

**L06-1-07–09 — Bước chuyển từ thiếu mô hình sang tham lam theo phần thưởng tức thời còn đột ngột.** Cần nói rõ đây là một cách thử đơn giản để xem việc có điểm riêng cho từng hành động đã đủ hay chưa.

**L06-1-10–11 — Trang ứng dụng làm gián đoạn hai kết luận vừa hình thành.** Giữ nguyên vị trí ứng dụng theo NT-RL-14. Dùng lại hình một nhánh được chọn, một nhánh chưa quan sát để ứng dụng tiếp tục câu chuyện của xe đua.

**L06-1-11 — Câu nối nằm ngoài hộp câu hỏi.** Chuyển về trang trước theo NT11.

Tôi không tính L06-1-07–09 là một lần đảo thứ tự bước tính chất và bước ứng dụng. Các trang này đang làm nhiệm vụ minh họa thất bại cụ thể của hai công cụ cũ. Phần phát biểu và chứng minh tính chất chung có vị trí riêng tại L06-2-01–09.

## 6. Kiểm hai vòng cải tiến và điều kiện toán học

### 6.1. Sarsa — L06-3-01–12

**Mạch dẫn dắt dự kiến tốt.** Có một giới hạn đo được của Monte Carlo ngay trước ý tưởng cải tiến.

- L06-3-01 cho thấy lượt thứ nhất cần bốn chuyển trước khi Monte Carlo cập nhật.
- L06-3-02 cho thấy Sarsa cập nhật sau chuyển đầu tiên, với mục tiêu bằng \(2\) và giá trị mới bằng \(1\).
- L06-3-04 tô dòng thay đổi.
- L06-3-05 chạy tay trên cùng lượt.
- L06-3-07–10 đánh giá.

Đề nghị hình mở đầu L06-3-01 dùng lại đúng bốn mũi tên của L06-1-06. Hàng trên chỉ xuất hiện dấu cập nhật ở cuối lượt. Hàng dưới có dấu cập nhật sau từng chuyển.

L06-3-08 cần khớp Định lý 06.18 của ghi chú:

- MDP hữu hạn, động lực dừng, phần thưởng bị chặn, \(0\leq\gamma<1\), trạng thái Markov.
- Biểu diễn bảng và khởi tạo hữu hạn.
- Dữ liệu chuyển đúng phân phối của môi trường, bước học được chọn từ thông tin có trước mẫu cập nhật.
- Chính sách thỏa GLIE, bao gồm mọi cặp được thử vô hạn lần và xác suất chọn hành động không tham lam tiến về không.
- Robbins–Monro được áp dụng riêng theo từng cặp.

Không được suy ra hội tụ từ ví dụ chạy tay dùng bước học hằng \(\alpha=1/2\).

### 6.2. Q-learning — L06-4-01–16

L06-4-01 đã chọn được một giới hạn có số rất tốt. Với \(\varepsilon=2/3\) cố định, tại điểm dừng, hàng Mát của Sarsa là

\[
\left(\frac{33}{17},\frac{30}{17}\right),
\]

nên hành động tham lam là chậm. Hàng tối ưu là

\[
\left(\frac{11}{4},\frac72\right),
\]

nên hành động tối ưu là nhanh.

L06-4-02 cần giữ quan hệ tổng quát–riêng của ghi chú. Học theo chính sách là trường hợp \(b=\pi\) trong khuôn học cho phép chính sách hành vi và chính sách đích khác nhau.

L06-4-04–07 nên đặt hai mũi tên trên cùng hàng giá trị ở Nóng:

- Mũi tên của Sarsa tới ô hành động tiếp theo thực sự được chọn.
- Mũi tên của Q-learning tới ô lớn nhất.

Trên chuyển \(t=2\) của lượt thứ nhất, đây là cách trực quan nhất để giải thích vì sao hai cập nhật lần lượt cho \(3/2\) và \(27/16\).

L06-4-09 cần giữ các giả thiết nền và Robbins–Monro theo cặp như trên. Q-learning yêu cầu mọi cặp được cập nhật vô hạn lần hầu chắc chắn. Hành vi có thể duy trì ε cố định nếu vẫn bảo đảm độ phủ. Không cần GLIE.

### 6.3. So sánh kết quả — L06-3-09, L06-4-10, L06-4-14–16

Cần tách hai tình huống đánh giá ngay trên hình.

**Khi vẫn thăm dò với \(\varepsilon=2/3\) cố định**, tại các điểm dừng, giá trị hành vi ở Mát của Sarsa là \(32/17\), cao hơn \(34/19\) của Q-learning.

**Sau khi tắt thăm dò**, chính sách tham lam của Sarsa cho \(2\), còn chính sách tham lam của Q-learning cho \(7/2\).

**Với \(\varepsilon=1/2\)**, hai bên cùng chọn nhanh ở Mát khi lấy chính sách tham lam. Theo Ví dụ 06.12, ngưỡng đổi lựa chọn của Sarsa trên xe đua là \(6/11\).

Hình nên dùng hai cặp thanh, mỗi cặp ứng với một tình huống đánh giá, kèm một dòng về trường hợp ε nhỏ. Tránh kết luận chung rằng Q-learning tốt hơn Sarsa.

Các số trên khớp `ghi-chu.md`, Ví dụ 06.12, Ví dụ 06.15 và Bài tập 06.6.

### 6.4. Giới hạn của Monte Carlo — L06-2-16–19

Cần giữ riêng ba phát biểu:

- Với ε cố định, **nếu bảng ổn định**, chính sách tại điểm dừng là chính sách ε-mềm tốt nhất.
- GLIE đòi hỏi vừa thăm dò vô hạn vừa tham lam trong giới hạn.
- Không dùng GLIE để kết luận điều khiển Monte Carlo chắc chắn hội tụ về \(q_*\).

Một trực giác rất tốt đã có ngay trong bài. Ô (Mát, nhanh) nhận \(7/4\) ở lần ghé đầu của lượt thứ nhất và \(-3\) ở lượt thứ hai. Hai mẫu này chưa đủ để đánh giá chính xác. Ngoài ra, khi chính sách thay đổi, các lợi tức tích lũy trong cùng một ô có thể đến từ các chính sách khác nhau.

Đây là lý do sinh viên cần hiểu trước khi đọc phần đánh giá hội tụ.

## 7. Kiểm số liệu của mạch mở đầu

Tôi đã tính lại từ hai dãy chuyển của L06-1-06 với \(\gamma=1/2\).

**L06-1-06 — Hai dãy lợi tức đều đúng.**

\[
\begin{aligned}
\text{Lượt 1}&:\quad (7/4,-1/2,-3,-10),\\
\text{Lượt 2}&:\quad (-1/2,-3,-10).
\end{aligned}
\]

**L06-1-07 — Bảng TD(0) đúng** khi khởi tạo bằng không và dùng \(\alpha=1/2\).

Sau lượt thứ nhất:

\[
V=\left(\frac{27}{16},-\frac{37}{8}\right).
\]

Sau lượt thứ hai:

\[
V=\left(\frac{93}{128},-\frac{117}{16}\right).
\]

**L06-1-07 — Các giá trị nhìn trước đều đúng.**

- Hành động chậm được \(349/256\).
- Hành động nhanh với xác suất thật được \(181/512\).
- Hành động nhanh với xác suất giả định bằng một được \(605/256\).

Điểm cần sửa là cách giải thích phạm vi của giả định, không phải phép tính.

**L06-1-08–09 — Đáp án D đúng** với khởi tạo, cách chọn và giả thiết lần đầu chọn chậm đã nêu.

**L06-1-09 — Hai mốc \(2\) và \(7/2\) đúng.** Cần thêm đường tính cho \(2\) và chỉ rõ \(7/2\) là mốc tối ưu đã biết từ Bài 04.

**Thời lượng mạch 1** cộng đúng 14 phút. Bản đồ chung cộng đúng 71 trang và 120 phút.

## 8. Phương án trình bày đề nghị cho toàn mạch

Giữ nguyên số trang, thứ tự tổng thể và một ví dụ xe đua duy nhất.

1. **L06-1-01:** Giữ nguyên bìa.
2. **L06-1-02:** Đặt hai công cụ cũ cạnh nhau, làm nổi đầu vào \(p\) còn thiếu.
3. **L06-1-03:** Cho thấy mục tiêu giải thích giới hạn của dự đoán.
4. **L06-1-04:** Dùng sơ đồ neo có ba hình nhỏ mô tả thời điểm và đối tượng cập nhật.
5. **L06-1-05:** Nêu đích tìm chính sách tối ưu, quyền đổi chính sách và giới hạn quan sát.
6. **L06-1-06:** Hiện hai lượt, một đường tính lợi tức, nghiệm đối chiếu và phi ví dụ thay đổi đúng quyền đọc mô hình.
7. **L06-1-07:** Vẽ đủ cây chậm và nhanh, giữ nguyên các lá rồi thay xác suất để cho thấy lựa chọn đảo chiều.
8. **L06-1-08:** Đặt câu hỏi trên một hàng hai ô thưởng trung bình, kèm vòng tự chuyển ở Mát.
9. **L06-1-09:** Cho hàng điểm hiện dần, giải thích vì sao hành động nhanh không có dữ liệu và vì sao giá trị dài hạn bằng \(2\).
10. **L06-1-10:** Minh họa một quyết định điều khiển thực tế có nguồn bằng cấu trúc hình quen thuộc.
11. **L06-1-11:** Chỉ giữ hộp câu hỏi trung tâm.

Kết quả mong muốn là khi rời mạch 1, sinh viên tự kể được ba điều:

- Dự đoán đánh giá một chính sách đã cho, còn điều khiển cần tìm chính sách.
- Muốn so sánh hành động mà không đọc mô hình, cần học trực tiếp giá trị dài hạn của từng hành động.
- Muốn sửa được những ước lượng ban đầu chưa chính xác, phải tiếp tục tạo cơ hội thử hành động.

Ba điều này đủ để sinh viên bước vào L06-2-01 với một nhu cầu rõ ràng đối với từng thành phần của thuật toán chính.

## 9. Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm trừ.

- **L06-1-03–04:** Trong trường hợp mục tiêu học tập phải gọi tên thuật toán trước khi thuật toán được giới thiệu chính thức, tác giả có xem một hình nhỏ diễn tả chức năng của thuật toán là đủ để đáp ứng yêu cầu giải thích ở lần dùng đầu không? Việc trình bày đầy đủ cách chạy ngay tại đây sẽ làm đảo trình tự NT-RL-14.
- **L06-2-00, L06-3-00, L06-4-00:** Bản đồ chung xác nhận có trang tiêu đề mạch, nhưng chưa cung cấp nguyên văn dòng khóa. Cần kiểm khi có storyboard tương ứng xem dòng khóa đã nêu được kiến thức thu được sau mạch hay chưa. Không yêu cầu thêm câu dẫn.
- **L06-1-11:** Không yêu cầu đưa lời giải câu hỏi trung tâm lên mặt trang. Việc chưa trả lời tại đây đúng ngoại lệ NT11 và không bị trừ điểm.
- **L06-1-02:** Không yêu cầu bổ sung định nghĩa hay chứng minh lại các kết quả của Bài 02–05. Những chỗ sinh viên chưa kể lại được kiến thức tiên quyết chỉ cần được xử lý bằng nhắc lại có chọn lọc.

## 10. Bảng điểm

Điểm dành cho storyboard hiện tại của mạch 1. Phần kiểm toàn bài được dùng để đánh giá sự chuẩn bị và chuyển tiếp sang thuật toán chính. Các thuật toán mới chỉ được báo trước ở mạch mở đầu nên không bị trừ điểm vì thiếu listing tại đây.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy rõ lý do chuyển từ dự đoán sang điều khiển, còn phải suy đoán vai trò nghiệm đối chiếu và giới hạn dữ liệu ở L06-1-05–06. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. Kể được cách tham lam mắc kẹt, nhưng chưa phân biệt rõ thưởng tức thời với giá trị hành động dài hạn ở L06-1-08–09. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Hai lần thất bại tạo động cơ tốt, còn thiếu phi ví dụ trên mặt trang và bước nối từ L06-1-07 sang L06-1-08. |
| Trực quan hóa | 8 | Mốc 8. Cây chuyển và vòng mắc kẹt mang ý chính, nhưng nhánh chậm, diễn biến bảng điểm và quan hệ giữa hai công cụ cũ chưa được vẽ đủ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Số liệu đúng và nhất quán, còn thiếu đường tính lợi tức, nhánh chậm và giá trị bằng 2 ở L06-1-06–09. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Phản chứng bằng hai lựa chọn có sức thuyết phục, còn thiếu phân biệt giá trị đúng với ước lượng và điều kiện của mô hình giả định ở L06-1-07. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Đã tạo nhu cầu học theo cặp và thăm dò, còn thiếu mắt xích giải thích vì sao phải học lợi tức dài hạn thay cho thưởng một bước ở L06-1-08–09. |
