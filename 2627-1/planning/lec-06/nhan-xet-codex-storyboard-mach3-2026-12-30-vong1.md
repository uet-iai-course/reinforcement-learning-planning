# Nhận xét của Codex: storyboard mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 15 trang (L06-3-00, L06-3-12, L06-3-07, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-05, L06-3-11, L06-4-07, L06-3-06, L06-3-08, L06-4-09, L06-3-09, L06-3-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-3-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard mạch 3 – Sarsa: mục tiêu một bước theo chính sách

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến của `L06-3-00`–`L06-3-12`. Tôi chưa dùng ghi chú bài giảng để bổ sung những điều sinh viên không nhìn thấy.*

### 1.1. Ý đồ của phần này

Monte Carlo phải chờ xe chạy hết lượt mới học được, trong khi có những chính sách khiến xe chạy mãi mà không kết thúc lượt. Sarsa giải quyết vấn đề đó bằng cách ước lượng phần thưởng tương lai ngay sau mỗi lần xe chuyển trạng thái. Cuối phần này, em biết cách cập nhật bảng sau từng chuyển và thấy rằng việc tiếp tục thăm dò có thể làm thay đổi hành động mà bảng đánh giá là tốt nhất.

### 1.2. Các phương pháp và cách chúng hoạt động

#### Điều khiển Monte Carlo — `L06-3-01`, `L06-3-04`, `L06-3-10`

**Ý tưởng.** Dùng những gì thực sự thu được đến cuối lượt để đánh giá hành động đã chọn.

Em kể lại được các bước sau:

1. Cho xe chạy theo chính sách hiện tại.
2. Chờ xe kết thúc lượt.
3. Tính lợi tức từ những phần thưởng đã nhận.
4. Dùng lợi tức để cập nhật bảng giá trị hành động.

Phương pháp này dùng kết quả thực tế của cả lượt nên không cần ước lượng phần tương lai chưa xảy ra. Nhưng ở lượt 1, phải chờ cả bốn chuyển mới cập nhật được bảng. Nếu xe luôn chạy chậm, lượt không kết thúc và thuật toán không có lượt hoàn chỉnh để cập nhật.

Vì sao bốn chuyển chỉ tạo ra ba lần cập nhật Monte Carlo **không rút ra được từ trang chiếu** `L06-3-01`. Em phải nhớ quy tắc lần ghé đầu từ mạch trước.

#### TD(0) — `L06-3-02`, `L06-3-03`

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị ước lượng của trạng thái tiếp theo để học ngay.

Em hiểu rằng TD(0) quan sát một chuyển, dùng bảng hiện có để ước lượng phần tương lai rồi sửa giá trị của trạng thái vừa rời đi. Nhờ vậy, nó không cần chờ hết lượt như Monte Carlo.

Sarsa kế thừa cách làm này nhưng sửa giá trị của từng cặp trạng thái–hành động. Vì thế, ngay tại trạng thái Mát, em có thể đánh giá riêng việc lái nhanh và lái chậm.

#### Sarsa — `L06-3-02`–`L06-3-06`

**Ý tưởng.** Đánh giá hành động vừa thực hiện bằng phần thưởng vừa nhận và giá trị của hành động mà chính sách đã chọn cho lần tiếp theo.

Em có thể kể lại thuật toán như sau:

1. Đặt các giá trị ban đầu và các bộ đếm về không.
2. Quan sát trạng thái xuất phát, chọn một hành động theo chính sách ε-tham lam.
3. Thực hiện hành động, nhận phần thưởng và quan sát trạng thái mới.
4. Nếu xe chưa kết thúc lượt, chọn trước hành động tiếp theo.
5. Dùng phần thưởng vừa nhận và giá trị của cặp kế tiếp để lập mục tiêu.
6. So sánh mục tiêu với giá trị đang lưu, rồi điều chỉnh ô của hành động vừa thực hiện.
7. Nếu lượt còn tiếp tục, thực hiện đúng hành động đã chọn trước.
8. Lặp lại cho đến khi hết số lượt và trả bảng kết quả.

Nếu xe quá nhiệt, phần thưởng cuối cùng là toàn bộ mục tiêu. Nếu lượt bị cắt vì giới hạn số bước, thuật toán vẫn dùng giá trị ước lượng ở điểm cắt.

Sarsa học được ngay vì phần tương lai chưa quan sát được đã có bảng hiện tại ước lượng thay. Nó khác Monte Carlo ở cả thời điểm cập nhật lẫn dữ liệu dùng để cập nhật.

Tuy nhiên, em còn ba chỗ chưa kể được trọn vẹn:

- `L06-3-04`–`L06-3-05` — Sau khi bảng thay đổi, chính sách chọn hành động thay đổi như thế nào, và vì sao đây là **điều khiển** chứ không chỉ là dự đoán, **không rút ra được từ trang chiếu** một cách trực tiếp.
- `L06-3-06` — Nếu đã chạm giới hạn số bước thì hành động vừa chọn trước có thực sự được thực hiện hay không, **không rút ra được từ trang chiếu**. Hai câu trên trang khiến em hiểu theo hai hướng.
- `L06-3-09` — Vì sao thăm dò nhiều khiến xe chuyển từ ưu tiên nhanh sang ưu tiên chậm ở Mát, **không rút ra được từ trang chiếu**. Em đọc được kết quả trên đồ thị nhưng chưa giải thích được nguyên nhân.

#### Chính sách ε-tham lam và lịch bước học — `L06-3-04`, `L06-3-07`, `L06-3-08`

Em hiểu chính sách ε-tham lam quyết định hành động tiếp theo, còn lịch bước học quyết định mỗi lần có dữ liệu mới thì bảng thay đổi bao nhiêu.

Mỗi cặp có một bộ đếm riêng. Một cặp ít xuất hiện vẫn cần đủ cơ hội sửa giá trị của nó. Bước học hằng dùng trong ví dụ chạy tay không thỏa điều kiện hội tụ được nêu sau đó.

Ý nghĩa trực quan của hai điều kiện tổng và lý do chúng phải cùng đúng **không rút ra được từ trang chiếu** `L06-3-07`.

Em cũng chưa thể kể đầy đủ GLIE đòi hỏi những gì nếu chỉ đọc `L06-3-08`. Đây là kiến thức đã xuất hiện ở mạch trước.

### 1.3. Các công thức chính

#### Giá trị của chính sách luôn chậm — `L06-3-01`

\[
q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2.
\]

Em hiểu đây là giá trị của việc lái chậm ở Mát rồi tiếp tục theo chính sách luôn chậm. Con số vẫn có nghĩa dù xe không kết thúc lượt.

Đường tính từ phần thưởng mỗi chuyển đến kết quả \(2\) **không rút ra được từ trang chiếu** `L06-3-01`.

#### Phương trình Bellman kỳ vọng — `L06-3-02`

\[
q_\pi(s,a)=
\mathbb E_\pi\!\left[
R_{t+1}+\gamma q_\pi(S_{t+1},A_{t+1})
\mid S_t=s,A_t=a
\right].
\]

Em đọc được các thành phần sau:

- \(q_\pi(s,a)\) là giá trị cần đánh giá của hành động hiện tại.
- \(R_{t+1}\) là phần thưởng vừa nhận.
- \(\gamma\) làm giảm trọng số của phần tương lai.
- \(q_\pi(S_{t+1},A_{t+1})\) là giá trị khi tiếp tục từ cặp kế tiếp.
- Kỳ vọng lấy trung bình trên những diễn biến có thể xảy ra khi đi theo chính sách.

Hình cho em thấy thuật toán lấy một chuyển thực tế để tính. Tuy nhiên, vì sao có thể chuyển từ kỳ vọng chứa giá trị thật sang một mẫu dùng bảng ước lượng **không rút ra được từ trang chiếu** `L06-3-02` một cách đầy đủ.

#### Mục tiêu, sai số và cập nhật Sarsa — `L06-3-02`–`L06-3-05`

\[
Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1}),
\qquad
\delta_t=Y_t-Q(S_t,A_t).
\]

\[
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\delta_t.
\]

Em hiểu mục tiêu là điều bảng nên tiến tới sau khi thấy một chuyển. Sai số cho biết giá trị đang lưu thấp hay cao hơn mục tiêu. Bước học quyết định lấy bao nhiêu phần của sai số để sửa bảng.

Ở chuyển đầu tiên, xe lái nhanh từ Mát, nhận \(2\), sang Nóng và chọn chậm. Ô kế tiếp đang bằng \(0\), nên mục tiêu bằng \(2\). Ô hiện tại cũng bằng \(0\), lấy một nửa sai số thì giá trị mới bằng \(1\).

Ở chuyển tiếp theo, xe nhận \(1\), trở về Mát và chọn nhanh. Ô vừa sửa ở chuyển trước đã bằng \(1\), nên mục tiêu mới bằng \(3/2\). Giá trị của việc lái chậm ở Nóng trở thành \(3/4\).

Ở chuyển cuối, xe quá nhiệt, nhận \(-10\). Không còn phần tương lai, nên ô lái nhanh ở Nóng đổi thành \(-5\).

Em kể lại được các phép tính. Nhưng ở lần đầu nhìn hình `L06-3-02`, ý nghĩa khác nhau của hai hệ số cùng bằng \(1/2\) **không rút ra được từ trang chiếu** nếu chưa đọc tiếp listing và trang chạy tay.

#### Điều kiện Robbins–Monro — `L06-3-07`

\[
\sum_{n\ge1}\alpha_n(s,a)=\infty,
\qquad
\sum_{n\ge1}\alpha_n(s,a)^2<\infty.
\]

Em biết \(n\) đếm số lần cập nhật của chính cặp đang xét. Tổng thứ nhất cộng các bước học, tổng thứ hai cộng bình phương của chúng.

Em kiểm được lịch nghịch đảo số lần cập nhật thỏa cả hai điều kiện. Bước hằng vi phạm điều kiện thứ hai. Lịch theo thời gian chung có thể vi phạm điều kiện thứ nhất ở cặp hiếm gặp.

Vì sao tổng thứ nhất phải vô hạn còn tổng thứ hai phải hữu hạn **không rút ra được từ trang chiếu** `L06-3-07`.

#### Hội tụ và điểm dừng — `L06-3-08`, `L06-3-09`

\[
Q_t\longrightarrow q_*,
\qquad
Q=q_{\tilde\pi}.
\]

Em hiểu kết quả thứ nhất nói rằng khi thỏa các giả thiết hội tụ, bảng học được tiến tới giá trị hành động tối ưu.

Kết quả thứ hai nói rằng khi tiếp tục thăm dò với mức cố định, nếu bảng ổn định thì bảng đánh giá chính sách ε-tham lam do chính bảng đó tạo ra.

Đồ thị cho em biết ở Mát:

- Với mức thăm dò \(1/2\), lái nhanh nhỉnh hơn \(4/67\).
- Với mức \(6/11\), hai hành động đồng hạng.
- Với mức \(2/3\), lái chậm nhỉnh hơn \(3/17\).

Nguồn gốc của hai giá trị \(33/17\), \(30/17\), cũng như nguyên nhân khiến hiệu đổi dấu, **không rút ra được từ trang chiếu** `L06-3-09`.

#### Chi phí — `L06-3-10`

Em đọc được rằng hai phương pháp đều tốn \(O(m)\) mỗi chuyển và Monte Carlo phải lưu thêm \(O(T)\).

Việc nào trong thuật toán tạo ra từng chi phí, \(m\) đếm gì và tại sao Sarsa không cần lưu cả lượt **không rút ra được từ trang chiếu** `L06-3-10` nếu chỉ đọc bảng này.

#### Câu hỏi áp dụng — `L06-3-11`

Em phải dùng ô của hành động nhanh ở Nóng, vì đây là hành động đã được chọn, dù giá trị của nó đang là \(-5\).

Phần thưởng \(2\) cộng với một nửa của \(-5\) cho mục tiêu \(-1/2\). Giá trị cũ là \(3/2\), nên sai số bằng \(-2\). Sửa một nửa sai số thì giá trị mới bằng \(1/2\).

Em chọn B và giải thích được vì sao A sai. Để tự tính lại phương án C, em phải nhớ mức thăm dò từ trang trước. Để tự tính lại D, em phải nhớ phần còn lại của lượt 2.

#### Quan hệ giữa sai số Monte Carlo và sai số TD — `L06-3-12`

\[
G_t-Q(S_t,A_t)
=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Em hiểu vế trái là khoảng cách giữa lợi tức thực tế và giá trị đang lưu. Vế phải cộng các sai số một bước từ hiện tại đến cuối lượt, trong đó sai số càng xa càng bị chiết khấu.

Nếu giữ bảng bằng không, mỗi sai số chính là phần thưởng và tổng thu được bằng \(7/4\).

Em chưa thấy ngay vì sao các giá trị trung gian triệt tiêu và vì sao việc thay đổi bảng làm phép triệt tiêu mất hiệu lực. Đây chính là phần bài tập yêu cầu em tự chứng minh, nên em không coi việc chưa thấy lời giải là thiếu sót của trang.

---

## 2. Nhận định chung sau khi đối chiếu nguồn

**Mạch 3 có cấu trúc tốt và số liệu chạy tay chính xác. Điểm yếu lớn nhất là sinh viên có thể tính đúng Sarsa nhưng vẫn chưa giải thích được Sarsa đang học chính sách nào và vì sao việc thăm dò làm thay đổi kết quả.**

Ba đối tượng nên được nối thành một câu chuyện xuyên suốt:

1. **Ô được đọc** do hành động kế tiếp mà chính sách chọn quyết định.
2. **Ô được sửa** thuộc hành động vừa thực hiện.
3. **Chính sách tiếp tục chọn hành động** dựa trên bảng đã thay đổi.

Nếu sinh viên nhìn thấy cả ba ngay trên lượt xe đua, họ sẽ hiểu được đồng thời thuật toán, tính theo chính sách và giới hạn dẫn sang Q-learning.

Tôi đã đối chiếu với `ghi-chu.md`, đặc biệt các mục 3.1–3.3, và kiểm lại độc lập các phép tính. Bảng sau lượt 1, bốn phương án của câu hỏi, năm điểm trên đồ thị ngưỡng và các giá trị tại \(\varepsilon=2/3\) đều đúng.

## 3. Kiểm tra trình tự NT-RL-14 với một bài toán

Phần này kiểm tra toàn bài theo `storyboard-chung.md`, đồng thời kiểm tra chi tiết mạch 3 theo `storyboard-mach.md`. Các mạch còn lại chỉ có bản đồ và mô tả tổng quát trong tài liệu được cung cấp, nên chưa thể xác nhận từng câu trên mặt trang của chúng.

### 3.1. Đối chiếu mười bước

1. **Bài toán — `L06-1-05`. Đúng vị trí.** Bài toán duy nhất là tìm chính sách từ tương tác khi không biết hàm động lực. Cần giữ rõ đích tối ưu \(\pi_*\), đồng thời phân biệt với khả năng chỉ tìm được chính sách gần tối ưu từ dữ liệu hữu hạn.

2. **Ví dụ — `L06-1-06`–`L06-1-09`. Đúng.** Xe đua, hai lượt của Bài 05 và giới hạn của bảng giá trị trạng thái tạo được nhu cầu học theo cặp. Mốc \(2\) so với \(7/2\) cho thấy tác hại của tham lam không thăm dò.

3. **Ứng dụng — `L06-1-10`. Đúng theo kế hoạch.** Ghi chú §1.3 có nguồn cho tàu lượn, điều khiển bộ nhớ và Atari. Storyboard chung xác nhận có nguồn và năm trong ghi chú diễn giả. Chưa có mặt trang chi tiết để kiểm tra cách trình bày nguồn.

4. **Tính chất — `L06-2-01`–`L06-2-09`. Đúng.** Đã có chuỗi cần giá trị hành động, cần thăm dò, chính sách ε-tham lam, lớp ε-mềm và cải thiện trong lớp đó.

5. **Ý tưởng và cập nhật tính tay — `L06-2-10`–`L06-2-11`. Đúng.** Cập nhật Monte Carlo nối được lợi tức \(7/4\) với việc thay đổi xác suất chọn hành động. Sarsa lặp lại bước này tại `L06-3-02`–`L06-3-03`, Q-learning tại `L06-4-04`–`L06-4-05`.

6. **Listing và chạy tay ngay sau listing — `L06-2-12`–`L06-2-14`, `L06-3-04`–`L06-3-05`, `L06-4-06`–`L06-4-07`. Đúng.** Riêng mạch 3 có đánh dấu dòng thay đổi và hiện dần từng chuyển. Không có trang lý thuyết chen giữa listing và lượt chạy.

7. **Cài đặt — `L06-2-15`, `L06-3-06`, `L06-4-08`. Đúng vị trí.** Mạch 3 cần sửa cách phân biệt điểm cắt và kết thúc thật, nhưng không cần thêm trang.

8. **Đánh giá — `L06-2-16`–`L06-2-19`, `L06-3-07`–`L06-3-10`, `L06-4-09`–`L06-4-12`. Đúng vị trí.** Mạch chính có điểm dừng, GLIE, chệch–phương sai và chi phí. Phần đánh giá Sarsa còn thiếu một số giả thiết và trực giác về phương sai.

9. **Cải tiến — `L06-3-01`, `L06-4-01`. Đúng.** Cả hai đều mở bằng giới hạn định lượng của phương pháp trước. Sarsa dùng thời điểm cập nhật và lượt không kết thúc. Q-learning dùng sự khác biệt giữa hành động tại điểm dừng của Sarsa và hành động tối ưu.

10. **Câu hỏi và bài tập — `L06-2-20`–`L06-2-21`, `L06-3-11`–`L06-3-12`, `L06-4-13`–`L06-4-16`. Đúng.** Mạch 3 có câu hỏi tính tay và bài tập chứng minh riêng. Bài tổng hợp có lời giải nằm cuối mạch 4. Mạch mở đầu cũng có câu hỏi tại `L06-1-08`.

**Kết luận về thứ tự:** Không thấy đảo thứ tự bắt buộc nào của NT-RL-14. Không trừ điểm vì mạch 3 và mạch 4 không lặp lại vòng đầy đủ của thuật toán chính.

### 3.2. Những chỗ chuyển mạch còn yếu

- **`L06-3-06` → `L06-3-07` — Mạch dẫn dắt.** Từ xử lý điểm cắt chuyển thẳng sang hai tổng vô hạn. Sinh viên chưa thấy vấn đề mới xuất phát từ đâu. Nên dùng chính bước học hằng của lượt vừa chạy để mở nhu cầu kiểm tra hội tụ.
- **`L06-3-08` → `L06-3-09` — Mạch dẫn dắt.** Có chuyển từ GLIE sang ε cố định, nhưng chưa giải thích vì sao thay đổi giả thiết này lại khiến hành động tham lam đổi theo.
- **`L06-3-09` → `L06-3-10` → `L06-4-01` — Mạch dẫn dắt.** Giới hạn quan trọng nhất mở Q-learning xuất hiện trước bảng so sánh, câu hỏi và bài tập. Nên giữ thứ tự hiện tại, đồng thời dùng lời giải `L06-3-11` nhắc lại nguyên nhân bằng hành động nhanh ở Nóng. Nhờ đó, giới hạn của Sarsa vẫn còn rõ khi sang mạch 4.

## 4. Góp ý chi tiết theo trang

### 4.1. `L06-3-00` — Làm chính xác lời hứa của mạch

**Tiêu chí bị trừ — Ý đồ của mạch; Cân bằng trực giác–chứng minh.**

Hai dòng khóa cuối dễ bị hiểu thành những bảo đảm mạnh hơn nội dung nguồn:

- “Sarsa với GLIE hội tụ về giá trị hành động tối ưu” chưa thể hiện điều kiện bước học.
- “Với ε cố định, Sarsa học giá trị của chính sách đang thăm dò” chưa phân biệt điểm dừng với bảo đảm bảng sẽ hội tụ.

Năm cụm hiện tại cũng khá dài đối với một trang tiêu đề.

**Đề xuất thay bằng năm cụm khóa:**

- Mục tiêu một bước dùng hành động kế tiếp đã chọn
- Cập nhật từng cặp ngay sau mỗi chuyển
- Điều kiện Robbins–Monro theo cặp
- Hội tụ với GLIE và bước học thích hợp
- Điểm dừng của Sarsa khi ε cố định

Giữ nguyên khuôn trang tiêu đề, không thêm câu dẫn hay sơ đồ.

### 4.2. `L06-3-01` — Biến thời điểm cập nhật thành điều nhìn thấy được

**Tiêu chí bị trừ — Trực quan hóa; Liên kết ví dụ–toán.**

Hình hai hàng thời gian là lựa chọn rất tốt. Tuy nhiên, sinh viên có thể tưởng rằng Monte Carlo và Sarsa chỉ khác thời điểm cập nhật, trong khi ví dụ còn khác số lần cập nhật một cặp.

**Hình đề xuất:**

- Trục ngang gồm bốn chuyển của lượt 1, ghi lần lượt các phần thưởng \(2,1,2,-10\).
- Hàng Monte Carlo đặt ba ô cập nhật ở cuối lượt, ghi tên ba cặp được cập nhật.
- Hàng Sarsa đặt bốn ô cập nhật ngay dưới từng chuyển.
- Dùng cùng một đường viền cho hai lần xuất hiện của (Mát, nhanh).
- Ở hàng Monte Carlo, nối lần xuất hiện thứ hai về lần đầu bằng nét mảnh, kèm nhãn ngắn “đã ghé”.
- Dòng cuối vẽ vòng Mát → Mát, hành động chậm, thưởng \(1\), lặp vô hạn.

Thay câu hiện tại bằng:

> Chính sách luôn chậm cho giá trị \(2\), nhưng Monte Carlo không thu được lượt hoàn chỉnh.

Nếu còn chỗ trên hình, thể hiện \(1+\tfrac12+\tfrac14+\cdots=2\) ngay dưới vòng lặp.

Cách diễn đạt này tránh làm sinh viên hiểu rằng lợi tức chiết khấu không tồn tại khi lượt không kết thúc.

### 4.3. `L06-3-02` — Cho thấy phép thay thế tạo ra Sarsa

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.**

Đây là trang quan trọng nhất của mạch. Hiện trang đặt phương trình Bellman kỳ vọng cạnh một cập nhật số, còn sinh viên phải tự suy ra quan hệ giữa hai phần.

Nên làm rõ việc **dùng một chuyển quan sát được và lấy bảng hiện tại ước lượng phần còn lại**.

**Hình đề xuất:**

Vẽ bộ năm trên một hàng:

> Mát ⟶ nhanh ⟶ thưởng 2 ⟶ Nóng ⟶ chậm

Bên dưới có bảng \(Q\) hai hàng Mát, Nóng và hai cột chậm, nhanh.

- Khoanh ô (Nóng, chậm) đang bằng \(0\), ghi “ô được đọc”.
- Nối ô đó với số hạng tương lai trong \(2+\tfrac12\cdot0=2\).
- Nối mục tiêu \(2\) về ô (Mát, nhanh), ghi “ô được sửa”.
- Hiện giá trị của ô này đổi từ \(0\) thành \(1\).
- Đặt nhãn “chiết khấu” dưới hệ số \(1/2\) thứ nhất và “bước học” dưới hệ số \(1/2\) thứ hai.

Giữ hệ màu đã thống nhất trong `storyboard-chung.md` §1.6.

Câu trên mặt trang có thể thay bằng:

> Sarsa dùng một chuyển quan sát được và lấy bảng hiện tại ước lượng phần tương lai.

Dòng liên hệ với TD(0) có thể rút thành:

> TD(0) đọc giá trị trạng thái. Sarsa đọc giá trị của cặp kế tiếp.

Điểm cần đạt là sinh viên nhìn hình và chỉ được ngay **đọc ô nào, sửa ô nào, vì sao hai ô khác nhau**.

### 4.4. `L06-3-03` — Nối mục tiêu với sai số và tác dụng của sai số

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Ba số hạng đã có chú giải, nhưng dòng thay số chỉ tính mục tiêu. Sinh viên chưa thấy ngay sai số vừa định nghĩa được dùng vào việc gì.

Nên giữ công thức tổng quát và thay công thức hiển thị thứ hai bằng:

\[
Y_1=1+\tfrac12\cdot1=\tfrac32,
\qquad
\delta_1=\tfrac32-0=\tfrac32.
\]

Thay dòng trực quan hiện tại bằng một câu có tác dụng giải thích thao tác:

> **Trực quan.** Sai số dương làm tăng giá trị của cặp vừa thực hiện.

Quan hệ với TD(0) đã được trình bày ở `L06-3-02`, nên có thể chuyển hẳn phần liên hệ đó sang trang trước.

**Về tên gọi.** `L06-3-00` và `L06-3-02` đã sử dụng tên Sarsa, nhưng đến `L06-3-03` mới giải thích năm chữ cái. Có thể đặt năm chữ S–A–R–S–A trên bộ năm trong hình `L06-3-02`, kèm tên tiếng Anh tương ứng. Khi đó `L06-3-03` không phải lặp lại cả chuỗi tiếng Anh.

`storyboard-chung.md` §1.8 còn dự kiến giới thiệu “Sarsa target” và “TD error”, nhưng hai tên này chưa xuất hiện trong mặt trang chi tiết `L06-3-03`. Cần thống nhất hai tệp trước khi dựng.

### 4.5. `L06-3-04` — Làm rõ bước cải thiện chính sách trong listing

**Tiêu chí bị trừ — Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Listing có đủ thao tác chính. Chỗ còn thiếu là ý nghĩa điều khiển của lời gọi `CHỌN-ε-THAM-LAM`.

Sinh viên có thể nhìn thấy một thuật toán sửa bảng mà chưa thấy quá trình cải thiện chính sách diễn ra ở đâu.

**Đề xuất:**

- Giữ tô sáng các dòng đổi so với Monte Carlo.
- Đánh dấu cùng kiểu ở hai lời gọi chọn hành động.
- Thêm chú thích ngắn trong listing tại lời gọi thứ hai, chẳng hạn `▷ chọn theo bảng hiện tại`.
- Thay câu nối bằng:

> Mỗi lần chọn ε-tham lam đều dùng bảng hiện tại. Sarsa cập nhật bảng sau từng chuyển.

Điểm thứ hai cần sửa nằm ở lời gọi `MỤC-TIÊU-SARSA`. Khi trạng thái kế tiếp kết thúc, biến hành động kế tiếp chưa được gán nhưng vẫn xuất hiện trong lời gọi hàm.

Có thể thêm nhánh ngắn trong listing:

```text
nếu trạng thái kế tiếp kết thúc:
    y ← phần thưởng
ngược lại:
    chọn hành động kế tiếp
    y ← MỤC-TIÊU-SARSA(...)
```

Hoặc giữ hàm con hiện tại và gán giá trị rỗng cho hành động ở nhánh kết thúc. Cả hai cách đều nằm trong giới hạn dòng nếu bố trí lại phần kiểm dừng.

Cuối cùng, dòng đầu vào nên nói rõ bước học có thể là hằng hoặc lịch theo cặp. Ghi chú §3.2 cho phép lịch bước học tổng quát hơn cách lấy trung bình mặc định của Monte Carlo.

### 4.6. `L06-3-05` — Khai thác chuyển thứ ba, nơi Sarsa bộc lộ bản chất

**Tiêu chí bị trừ — Trực quan hóa; Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Bảng tính đúng và cách hiện dần từng hàng phù hợp. Tuy nhiên, hàng đáng chú ý nhất đang trông giống ba hàng còn lại.

Ở \(t=2\), xe đến Nóng. Bảng khi đó có:

\[
Q(\mathrm N,\mathrm{ch})=\tfrac34,
\qquad
Q(\mathrm N,\mathrm{nh})=0.
\]

Xe lại chọn nhanh. Đây là lần đầu sinh viên có thể nhìn thấy Sarsa đọc một hành động có giá trị thấp hơn hành động tốt nhất hiện có.

**Hình đề xuất ngay trong bảng chạy tay:**

- Khi hiện hàng \(t=2\), hiện thêm hàng Nóng thu nhỏ gồm hai ô “chậm \(3/4\)” và “nhanh \(0\)”.
- Khoanh ô nhanh bằng nét đứt kèm nhãn “đã chọn”.
- Nối ô \(0\) vào phép tính mục tiêu.
- Để ô \(3/4\) vẫn nhìn thấy nhưng không tô.

Dòng kết luận có thể đổi thành:

> Sarsa dùng giá trị của hành động đã chọn, kể cả khi hành động đó là thăm dò.

Bảng sau lượt 1 vẫn giữ dưới dạng kết quả hiển thị. Thao tác này không cần thêm một ví dụ hay giới thiệu trước công thức Q-learning.

### 4.7. `L06-3-06` — Phân biệt ba trường hợp kết thúc một chuyển

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Trực quan hóa; Từ lý thuyết đến thuật toán.**

Câu “Hành động trong mục tiêu phải là hành động thực hiện tiếp” đúng khi lượt còn tiếp tục. Ở điểm cắt, thuật toán vẫn chọn một hành động để tính mục tiêu nhưng có thể không thực hiện hành động ấy.

Đây là chỗ có nguy cơ khiến sinh viên cài đặt sai.

**Đề xuất thay danh sách bằng sơ đồ ba nhánh:**

- **Lượt tiếp tục.** Chọn một lần, dùng trong mục tiêu rồi thực hiện.
- **Xe quá nhiệt.** Chỉ dùng phần thưởng cuối.
- **Lượt bị cắt.** Vẫn đọc giá trị cặp kế tiếp rồi dừng.

Có thể dùng chính lượt 1 để minh họa hai nhánh cuối:

- Cắt sau chuyển thứ ba, xe còn ở Nóng, mục tiêu vẫn đọc ô (Nóng, nhanh).
- Kết thúc sau chuyển thứ tư, xe đã Quá nhiệt, mục tiêu bằng \(-10\).

Hình chỉ cần hai dấu cắt trên cùng trục thời gian đã dùng ở `L06-3-01`.

### 4.8. `L06-3-07` — Cho sinh viên hiểu hai tổng trước khi kiểm chúng

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Đây là trang cần cải thiện nhiều về trực giác toán học.

Hai phi ví dụ hiện tại được chọn rất tốt:

- Bước hằng vi phạm riêng điều kiện tổng bình phương.
- Lịch theo bước chung trên cặp hiếm vi phạm riêng điều kiện tổng bước học.

Nên giữ cả hai. Điều còn thiếu là ý nghĩa của từng điều kiện và liên hệ với cách cài đặt.

**Đề xuất mở trang bằng:**

> Bước học hằng vừa dùng giúp tính tay dễ dàng, nhưng chưa bảo đảm hội tụ.

Công thức định nghĩa cần bổ sung miền \(0<\alpha_n(s,a)\le1\) theo Định nghĩa 06.17.

Thay các tiêu đề cột chung chung bằng phần diễn giải ngắn ngay dưới hai tổng:

- Tổng bước học vô hạn — còn đủ khả năng sửa sai.
- Tổng bình phương hữu hạn — hạn chế ảnh hưởng tích lũy của nhiễu.

Rút gọn phần chữ trong bảng bằng cách để ký hiệu đúng, sai ngay tại tổng bị vi phạm, thay vì thêm cột “Thỏa” và các nhãn “ví dụ”, “phi ví dụ” dài.

**Liên hệ thực tế còn thiếu.** Có thể dùng một câu ngắn trên `L06-3-06` hoặc `L06-3-07`:

> Mỗi ô cần bộ đếm riêng vì các cặp được gặp với tần suất khác nhau.

Như vậy cụm khái niệm đi đủ từ định nghĩa, ví dụ, phi ví dụ đến tính chất và hệ quả khi cài đặt.

### 4.9. `L06-3-08` — Phát biểu đủ giả thiết hội tụ

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Đối chiếu Nhận xét 06.16 và Định lý 06.18, mặt trang hiện tại chưa nói rõ:

- Bảng khởi tạo có giá trị hữu hạn.
- Bước học được chọn từ thông tin có trước mẫu dùng để cập nhật.
- Thuật toán được xét khi chạy không giới hạn số chuyển.
- Hành động kế tiếp được lấy theo chính sách lập từ bảng trước cập nhật.

Điều kiện mọi cặp được thử vô hạn lần đã nằm trong GLIE theo `L06-2-16`. Vì vậy đây không phải là thiếu hẳn giả thiết độ phủ. Tuy nhiên, nên gọi lại thành phần này để sinh viên không đồng nhất GLIE với việc chỉ giảm ε.

**Cách sửa trong giới hạn mật độ:**

Chuyển các giả thiết nền sử dụng chung cho cả Sarsa và Q-learning vào `L06-1-02`, tận dụng phần quy ước và giả thiết của bài. Đặt quy tắc chọn bước học trước khi nhận mẫu ở `L06-3-07`.

Tại `L06-3-08`, dành mặt trang cho các điều kiện riêng và ý tưởng chứng minh:

> **Giả thiết:** Với giả thiết nền, Sarsa chạy vô hạn, thỏa GLIE và Robbins–Monro theo cặp.
>
> **Kết luận:** \(Q_t\to q_*\) hầu chắc chắn.
>
> **Ý tưởng chứng minh:** GLIE duy trì mọi cặp được thử và đưa mục tiêu kỳ vọng về Bellman tối ưu.

Khi dựng, cần kiểm lại số âm tiết để giữ trần 50 và bảo đảm phần giả thiết nền đã thực sự xuất hiện ở trang được viện dẫn.

Về trực giác chứng minh, cách diễn giải tốt nhất là cho sinh viên thấy mỗi điều kiện làm một việc:

- Thăm dò vô hạn giúp mọi ô tiếp tục nhận dữ liệu.
- Tham lam trong giới hạn đưa mục tiêu kỳ vọng về cực đại.
- Robbins–Monro kiểm soát ảnh hưởng của nhiễu mẫu.

Không cần đưa chứng minh dài lên trang.

### 4.10. `L06-3-09` — Giải thích vì sao Sarsa chuyển sang hành động an toàn

**Tiêu chí bị trừ — Ý đồ của mạch; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Đây là điểm cần sửa ưu tiên cao nhất cùng với `L06-3-02`.

Đồ thị hiện tại cho kết quả đúng nhưng người học phải tự nối ba điều:

1. Lái nhanh ở Mát có thể đưa xe sang Nóng.
2. Chính sách còn thăm dò có thể tiếp tục lái nhanh ở Nóng.
3. Hành động ấy gây Quá nhiệt và nhận \(-10\).

Chính chuỗi này làm giảm giá trị của việc lái nhanh ngay từ Mát.

**Hình đề xuất:**

Giữ đồ thị hiệu giá trị theo ε và bổ sung trực tiếp vào hình:

- Phần trên đường ngang bằng không có nhãn “Mát ưu tiên nhanh”.
- Phần dưới có nhãn “Mát ưu tiên chậm”.
- Điểm \(6/11\) ghi “đồng hạng”.
- Tại \(2/3\), đặt chú thích
  \[
  \tfrac{30}{17}-\tfrac{33}{17}=-\tfrac3{17}.
  \]
- Bên cạnh điểm này, vẽ một nhánh nhỏ từ Mát qua Nóng đến Quá nhiệt. Trên cạnh Nóng → Quá nhiệt ghi “nhanh, xác suất \(1/3\), thưởng \(-10\)”.

Chú thích mặt trang nên tập trung vào nguyên nhân:

> Khi thăm dò nhiều, xe dễ lái nhanh ở Nóng và nhận \(-10\). Sarsa tính cả rủi ro ấy.

Giữ kết luận điểm dừng dưới dạng có điều kiện:

> Nếu bảng ổn định, nó đánh giá chính sách ε-tham lam theo chính bảng đó.

Hình cần phân biệt rõ các giá trị tại điểm dừng được tính bằng Bellman để đối chiếu với giá trị học được sau một số lượt hữu hạn. Hai lượt chạy tay không tự sinh ra \(33/17\) và \(30/17\).

Đây cũng là chỗ thích hợp để nhắc lại kết quả ε nhỏ. Với \(\varepsilon=1/2\), hiệu \(4/67>0\), nên Sarsa vẫn ưu tiên nhanh ở Mát như chính sách tối ưu.

### 4.11. `L06-3-10` — Sửa bảng so sánh cho chính xác và đủ sức giải thích

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Có bốn điểm nên chỉnh.

**Thứ nhất, độ chệch của Monte Carlo.** Cụm “không, khi chính sách cố định” thiếu điều kiện không bỏ lượt. Ghi chú §2.4 đã giải thích việc bỏ lượt bị cắt có thể làm trung bình bị chệch xuống.

Đề xuất ghi:

> Không chệch khi chính sách cố định và không bỏ lượt.

**Thứ hai, độ chệch của Sarsa.** Câu “có, khi \(Q\ne q_\pi\)” quá tuyệt đối nếu xét từng cặp. Bảng sai ở một ô chưa chắc làm mục tiêu của mọi cặp bị chệch.

Đề xuất ghi:

> Có thể chệch vì dùng giá trị ước lượng.

**Thứ ba, phương sai.** Bảng đang có độ chệch nhưng thiếu phương sai. Có thể gộp hai hàng “Cập nhật lúc nào” và “Cần lượt kết thúc” để dành chỗ cho một hàng mới:

- Monte Carlo — phụ thuộc toàn bộ phần còn lại của lượt.
- Sarsa — thường giảm biến động nhờ chỉ lấy mẫu một bước.

Dùng chữ “thường” để tránh khẳng định một bất đẳng thức phương sai đúng trong mọi trường hợp.

**Thứ tư, bảo đảm và chi phí.**

- Monte Carlo nên ghi “Chưa có định lý tổng quát dưới GLIE” để xác định đúng phạm vi kết luận.
- Sarsa nên ghi rõ điều kiện GLIE và Robbins–Monro theo cặp, trên giả thiết nền.
- Hai phương pháp cùng đọc một hàng có \(m\) hành động mỗi lần chọn. Monte Carlo phải nhớ thêm \(T\) chuyển của lượt. Sarsa chỉ cần giữ dữ liệu chuyển đang xử lý bên cạnh các bảng chung.

Có thể giải thích hàng chi phí bằng hai hình nhỏ, một hàng \(Q\) có \(m\) ô và một dải lịch sử có \(T\) chuyển. Không cần thêm bảng ký hiệu mới.

### 4.12. `L06-3-11` — Giữ câu hỏi, làm lời giải trực quan hơn

**Tiêu chí bị trừ — Liên kết ví dụ–toán; Trực quan hóa.**

Đây là câu hỏi tốt nhất của mạch. Cả bốn đáp án đều có đường tính xác định và phân biệt được các cách chọn mục tiêu.

Tôi đã kiểm lại:

- A — lấy cực đại hàng Nóng, được \(31/16\).
- B — đọc hành động nhanh đã chọn, được \(1/2\).
- C — lấy trung bình theo chính sách ε-tham lam với \(\varepsilon=1/2\), được \(101/64\).
- D — dùng lợi tức \(-3\) với bước học \(1/2\), được \(-3/4\).

**Đề xuất hình trong lời giải:**

Hiện hàng Nóng với hai ô chậm \(3/4\), nhanh \(-5\). Khoanh ô nhanh và nối thẳng vào phép tính mục tiêu.

Chú thích:

> Xe đã chọn nhanh ở Nóng. Sarsa dùng giá trị \(-5\) của hành động ấy.

Nên ghi mức \(\varepsilon=1/2\) trong phần giải thích C nếu muốn sinh viên tự kiểm được phương án này.

Có thể rút câu giải thích A, C, D thành ba nhãn ngắn gắn với các nhánh đọc bảng. Phương án C chỉ cần được mô tả là lấy trung bình theo chính sách, chưa cần giới thiệu tên Sarsa kỳ vọng ở đây.

### 4.13. `L06-3-12` — Giúp sinh viên nhìn ra điều kiện của phép triệt tiêu

**Tiêu chí bị trừ — Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

Bài tập phù hợp với cuối mạch, không cần kiến thức Q-learning. Việc yêu cầu xét cả bảng cố định và bảng thay đổi rất có giá trị.

Tuy nhiên, tiêu đề hiện tại khẳng định đẳng thức mà chưa nêu hai điều kiện quan trọng là chiết khấu và bảng cố định.

**Đề xuất đổi tiêu đề:**

> Bài tập: Tổng sai số TD chiết khấu khi giữ cố định bảng \(Q\)

Gợi ý hiện tại dùng bảng bằng không, khiến mọi số hạng chứa \(Q\) biến mất. Sinh viên kiểm được kết quả nhưng không nhìn thấy cấu trúc triệt tiêu mà câu (b) yêu cầu.

Nên thay gợi ý bằng:

> **Gợi ý:** Khai triển hai sai số liên tiếp và tìm hai số hạng chứa cùng một cặp.

Giữ nguyên hai công thức và hai yêu cầu chứng minh. Không đưa lời giải lên mặt trang.

Cũng nên ghi rõ ở chuyển cuối dùng quy ước phần giá trị kế tiếp bằng không, để sinh viên không phải đặt một hành động thật ở trạng thái kết thúc.

## 5. Kiểm tra các yêu cầu chung của tác giả

### 5.1. Ranh giới kiến thức và quan hệ tổng quát–riêng

**Các điểm đạt:**

- `L06-3-02` nhắc lại Bellman kỳ vọng, không định nghĩa lại \(q_\pi\).
- `L06-3-03` nối mục tiêu Sarsa với TD(0) trên cặp.
- `L06-3-04` dùng lại thủ tục chọn ε-tham lam của Monte Carlo.
- `L06-3-07` đặt điều kiện bước học của Bài 05 lên từng cặp.
- `L06-2-06` và `L06-4-02` theo storyboard chung đã dự kiến nêu các quan hệ riêng về ε-tham lam và học theo chính sách.

**Điểm cần chỉnh — `L06-3-04`, Từ lý thuyết đến thuật toán.** Chú thích về cập nhật trung bình nên phân biệt hai ý:

- Thay mục tiêu bằng lợi tức khôi phục thủ tục cập nhật của Monte Carlo.
- Muốn đúng trung bình mẫu, bước học còn phải bằng nghịch đảo số lần cập nhật.

Điều này đặc biệt hữu ích vì lượt chạy tay Sarsa dùng bước học hằng.

### 5.2. Điều kiện hội tụ và so sánh với Q-learning

Các phát biểu liên quan toàn bài nên được giữ nhất quán ở `L06-3-08`–`L06-3-10`, `L06-4-01`, `L06-4-09`–`L06-4-10` và phần Tổng kết:

- **Sarsa:** giả thiết nền, mọi cặp được thử vô hạn lần, tham lam trong giới hạn, Robbins–Monro theo cặp.
- **Q-learning:** giả thiết nền, mọi cặp được cập nhật vô hạn lần, Robbins–Monro theo cặp. Không cần hành vi trở nên tham lam trong giới hạn.
- **Điều khiển Monte Carlo:** chưa có định lý hội tụ tổng quát dưới GLIE trong phạm vi ghi chú.
- **Sarsa với ε cố định:** kết luận về điểm dừng phải có điều kiện bảng ổn định.

Đặc biệt, `L06-3-09` và `L06-4-10` cần tạo thành một cặp kết luận có điều kiện:

- Khi \(\varepsilon=1/2\), hai phương pháp cùng ưu tiên nhanh ở Mát.
- Khi \(\varepsilon=2/3\), Sarsa ưu tiên chậm ở Mát, Q-learning ưu tiên nhanh.
- Tại hai điểm dừng với mức thăm dò này, giá trị hành vi ở Mát của Sarsa là \(32/17\), cao hơn \(34/19\) của Q-learning.
- Sau khi tắt thăm dò, hai chính sách tương ứng có giá trị \(2\) và \(7/2\).

Như vậy sinh viên phân biệt được thành tích trong khi học với chất lượng chính sách khi đã tắt thăm dò.

### 5.3. Mật độ chữ và khả năng dựng trang

**Tiêu chí bị trừ — Trực quan hóa.**

Storyboard chung có 71 trang, 5 mạch và 120 phút. Mạch 3 có 13 trang, 24 phút. Tổng thời lượng phân bổ chi tiết của mạch 3 cộng đúng 24 phút.

Tuy nhiên, một số ước lượng âm tiết trong storyboard thấp đáng kể so với lượng chữ đã viết. Tôi kiểm đếm sơ bộ trực tiếp các chuỗi dự kiến lên mặt trang, quy mỗi công thức nội dòng thành một đơn vị. Đây chưa phải kết quả chạy `deck_lint.py` trên HTML hoàn chỉnh.

- `L06-3-03` — khoảng 50 đơn vị trước khi tính đầy đủ cách đọc tên tiếng Anh, trong khi storyboard ghi khoảng 40.
- `L06-3-06` — khoảng 54, trong khi storyboard ghi khoảng 33.
- `L06-3-08` — khoảng 74, trong khi storyboard ghi khoảng 50.
- `L06-3-09` — khoảng 45 trước khi cộng nhãn hình dài.
- `L06-3-11` — khoảng 49 khi tính cả nội dung hiện dần, trước khi xét đầy đủ các nhãn.

`L06-3-03`, `L06-3-05`, `L06-3-08`, `L06-3-09`, `L06-3-11` và `L06-3-12` cũng cần kiểm lại trần bốn ký hiệu nội dòng. Riêng `L06-3-11` nên xử lý các đáp án số bằng bố cục ô lựa chọn để tránh dồn quá nhiều biểu thức vào câu hỏi.

**Nên ưu tiên thay chữ bằng cấu trúc hình có ý nghĩa, bỏ câu lặp và phân bổ lại giả thiết đã dùng chung.** Các đề xuất ở trên không yêu cầu tăng số trang, thu nhỏ chữ hoặc dùng ký hiệu thay cho những câu cần giải thích.

## 6. Thứ tự ưu tiên chỉnh sửa trước khi dựng

### Ưu tiên 1 — Sửa những chỗ có thể dẫn đến hiểu sai

- `L06-3-06` — Phân biệt hành động được thực hiện tiếp và hành động chỉ dùng để tính mục tiêu tại điểm cắt.
- `L06-3-08` — Khôi phục đầy đủ giả thiết hội tụ theo nguồn.
- `L06-3-00`, `L06-3-09` — Phân biệt điểm dừng với bảo đảm hội tụ.
- `L06-3-10` — Sửa điều kiện không chệch và phạm vi bảo đảm của Monte Carlo.

### Ưu tiên 2 — Giúp sinh viên tự giải thích thuật toán

- `L06-3-02` — Vẽ rõ ô được đọc và ô được sửa.
- `L06-3-04` — Cho thấy chính sách được chọn từ bảng hiện tại.
- `L06-3-05` — Làm nổi bật trường hợp chính sách chọn hành động có giá trị thấp hơn.
- `L06-3-09` — Nối mức thăm dò với nguy cơ Quá nhiệt và sự đổi dấu của hiệu giá trị.

### Ưu tiên 3 — Hoàn thiện trực giác toán học và cách trình bày

- `L06-3-03` — Thay số cả mục tiêu và sai số.
- `L06-3-07` — Giải thích tác dụng của hai tổng.
- `L06-3-11` — Dùng hàng Nóng để giải thích đáp án.
- `L06-3-12` — Đổi gợi ý để hướng vào phép triệt tiêu.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi không tính điểm trừ cho việc trang tiêu đề mạch thiếu câu dẫn, mạch cải tiến không đi vòng thuật toán đầy đủ, bài tập `L06-3-12` không có lời giải trên mặt trang, hay việc chỉ chạy trọn lượt 1 rồi dành một chuyển của lượt 2 cho câu hỏi.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Thấy rõ nhu cầu học trước khi hết lượt, nhưng quan hệ giữa cập nhật bảng và cải thiện chính sách còn phải tự nối ở `L06-3-04`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 — Kể được thuật toán và tính đúng từng chuyển, còn phải đoán cách xử lý hành động tại điểm cắt ở `L06-3-06`. |
| Mạch dẫn dắt | 8,5 | Mốc 8 — Đúng trình tự NT-RL-14, còn thiếu động cơ chuyển từ lượt chạy tay sang điều kiện bước học và từ hội tụ sang rủi ro thăm dò. |
| Trực quan hóa | 8 | Mốc 8 — Hình thời gian và bảng hiện dần mang ý chính, nhưng việc chọn ô kế tiếp và nguyên nhân đổi hành động ở `L06-3-09` chưa được vẽ rõ. |
| Liên kết ví dụ–toán | 8 | Mốc 8 — Các phép cập nhật có số đúng, còn thiếu đường nối từ kỳ vọng đến mẫu và từ rủi ro thăm dò đến các giá trị tại điểm dừng. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7 — Đã có ý tưởng chứng minh hội tụ, nhưng hai điều kiện Robbins–Monro và sự đổi dấu trên đồ thị vẫn cần người giảng giải thích. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 — Thấy cách TD trên cặp tạo ra Sarsa, còn thiếu liên hệ rõ giữa bước cải thiện, hành động chọn trước và các giả thiết của listing. |
