# Nhận xét của Codex: storyboard mạch 5 "Tổng kết", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 8 trang (L06-5-00, L06-5-07, L06-5-01, L06-5-02, L06-5-03, L06-5-04, L06-5-05, L06-5-06).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-5-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo phản biện storyboard Bài 06 – Mạch 5. Tổng kết

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào “Mặt trang” và hình dự kiến của `L06-5-00`–`L06-5-07`. Tôi chưa dùng ghi chú bài giảng để bổ sung những gì sinh viên không nhìn thấy.*

### 1.1. Ý đồ của phần này

Em cần tìm một chính sách tốt từ những lần tương tác với môi trường khi không biết hàm động lực. Bài này cho em ba cách học chung một bảng giá trị hành động, khác nhau ở mục tiêu cập nhật và điều kiện hội tụ. Phần tổng kết giúp em so sánh ba cách đó và nhận ra khi nào có thể tin vào kết quả học được.

Vì sao học bảng giá trị hành động lại đủ để giải quyết khó khăn mà bảng giá trị trạng thái để lại, cũng như cách lấy chính sách cuối cùng từ bảng đã học, **không rút ra được từ trang chiếu** `L06-5-01`, `L06-5-04` một cách trọn vẹn.

### 1.2. Kể lại các phương pháp bằng lời

#### Cải thiện chính sách tham lam và ε-tham lam — `L06-5-02`

**Ý tưởng.** Nếu biết đúng giá trị của các hành động, em có thể chọn hành động tốt nhất để cải thiện chính sách.

Em đọc giá trị của từng hành động tại trạng thái hiện tại, tìm giá trị lớn nhất rồi chọn một hành động đạt giá trị ấy. Chính sách mới không kém chính sách cũ.

Khi còn phải thăm dò, em dùng cách cải thiện ε-tham lam. Trang cho biết chính sách cũ phải ε-mềm và hai chính sách phải dùng cùng mức thăm dò.

Tuy nhiên, em chưa kể được cách phân chia xác suất giữa các hành động và vì sao cách phân chia mới bảo đảm giá trị không giảm. Điều kiện phải cải thiện theo **giá trị hành động đúng của chính sách hiện tại** ở hàng thứ hai cũng **không rút ra được từ trang chiếu** `L06-5-02`.

#### Điều khiển Monte Carlo — `L06-5-01`, `L06-5-03`, `L06-5-04`

**Ý tưởng.** Em thử các hành động rồi lấy trung bình lợi tức quan sát được để ước lượng giá trị của chúng.

Em thực hiện lần lượt những việc sau.

1. Chơi một lượt theo chính sách ε-tham lam.
2. Chờ lượt kết thúc. Nếu lượt bị cắt thì bỏ lượt đó.
3. Với mỗi cặp trạng thái và hành động, dùng lần ghé đầu tiên trong lượt để cập nhật giá trị trung bình.
4. Tiếp tục cho đến khi hết số lượt được cấp.

Em hiểu rằng phương pháp này dùng kết quả thực tế của các lượt nên có thể học mà không biết hàm động lực. Với mức thăm dò cố định, nếu bảng ổn định thì thu được chính sách ε-mềm tốt nhất.

**Chỗ chưa kể được.** Sau khi cập nhật bảng, chính sách sinh lượt kế tiếp thay đổi thế nào? Đây là bước biến một phương pháp dự đoán thành phương pháp điều khiển, nhưng **không rút ra được từ trang chiếu** `L06-5-03`, `L06-5-04`.

#### Sarsa — `L06-5-01`–`L06-5-04`

**Ý tưởng.** Em có thể cập nhật ngay sau mỗi chuyển bằng cách dùng giá trị của hành động kế tiếp mà chính sách đang học chọn.

Em thực hiện một hành động, quan sát kết quả, chọn hành động tiếp theo theo chính sách đang dùng, đọc giá trị của hành động đó rồi sửa ô hiện tại. Em lặp lại cho đến khi hết ngân sách.

Sarsa khắc phục việc Monte Carlo phải chờ hết lượt. Vì dùng hành động mà chính sách thực sự chọn, Sarsa học cả ảnh hưởng của việc thăm dò.

Em đọc được rằng Sarsa có thể hội tụ về giá trị hành động tối ưu khi thỏa GLIE và Robbins–Monro theo cặp.

**Chỗ chưa kể được.** Em chưa biết ghép phần thưởng vừa nhận với giá trị của hành động kế tiếp ra sao, hoặc làm gì khi chuyển vào trạng thái kết thúc. Vì sao giảm thăm dò đúng cách lại đưa bảng tới giá trị tối ưu cũng **không rút ra được từ trang chiếu** `L06-5-01`–`L06-5-03`.

#### Q-learning — `L06-5-01`–`L06-5-04`

**Ý tưởng.** Em dùng giá trị lớn nhất ở trạng thái kế tiếp để học cách hành động tối ưu, dù chính sách sinh dữ liệu vẫn đang thăm dò.

Em thực hiện một hành động theo chính sách hành vi, quan sát chuyển vừa xảy ra, đọc hàng giá trị ở trạng thái kế tiếp, lấy giá trị lớn nhất rồi sửa ô hiện tại. Em có thể tiếp tục học từ dữ liệu của một chính sách hành vi khác nếu dữ liệu đáp ứng điều kiện độ phủ.

Điểm khác Sarsa là em không cần biết hành động kế tiếp mà chính sách hành vi thực sự chọn.

**Chỗ chưa kể được.** Em chưa biết vì sao phép lấy cực đại cho phép học chính sách đích từ dữ liệu của chính sách khác. Em cũng không biết trong trường hợp nào hành vi Q-learning thu ít hơn hay bằng hành vi Sarsa. Những điều này **không rút ra được từ trang chiếu** `L06-5-01`, `L06-5-03`, `L06-5-04`.

### 1.3. Kể lại các công thức chính

#### Phép chọn tham lam — `L06-5-02`

\[
\pi'(s)\in\arg\max_a q_\pi(s,a)
\]

- \(s\) là trạng thái đang xét, \(a\) là hành động được đem ra so sánh.
- \(q_\pi(s,a)\) cho em giá trị của hành động dưới chính sách hiện tại.
- Phép lấy cực đại tìm những hành động có giá trị cao nhất.
- Chính sách mới chọn một trong những hành động đó.

Em hiểu công thức cho em **một hành động để thực hiện**, khác với việc chỉ tìm giá trị lớn nhất.

#### Bảo đảm cải thiện — `L06-5-02`

\[
v_{\pi'}\ge v_\pi
\]

Em hiểu vế trái là giá trị của chính sách mới, vế phải là giá trị của chính sách cũ. Bất đẳng thức nói rằng chính sách mới không kém chính sách cũ.

Việc so sánh đúng tại từng trạng thái và cách dựng chính sách mới để bất đẳng thức đúng **không rút ra được từ trang chiếu** `L06-5-02`.

#### Cập nhật Monte Carlo — `L06-5-03`

\[
Q\leftarrow Q+\frac1N(G_t-Q)
\]

- \(Q\) bên phải là giá trị trước khi sửa.
- \(G_t\) là lợi tức dùng làm mục tiêu.
- Hiệu trong ngoặc cho biết ước lượng hiện tại cao hay thấp hơn kết quả vừa quan sát.
- Hệ số trước ngoặc quyết định phần chênh lệch được dùng để điều chỉnh.
- \(Q\) bên trái là giá trị được ghi trở lại bảng.

Em chưa biết \(N\) đếm số lượt, số lần ghé trạng thái hay số lần cập nhật chính cặp đó. Cách chọn phần thưởng nào để tính \(G_t\) cũng **không rút ra được từ trang chiếu** `L06-5-03`.

#### Cập nhật Sarsa và Q-learning — `L06-5-03`

\[
Q\leftarrow Q+\alpha(Y_t-Q)
\]

Em hiểu rằng hai thuật toán lấy giá trị cũ, tính khoảng cách tới mục tiêu rồi đi một phần khoảng cách ấy. Bước học quyết định mức điều chỉnh.

Điểm khác nhau nằm ở hai biểu thức mà mục tiêu đọc.

- \(Q(S_{t+1},A_{t+1})\) là giá trị của hành động kế tiếp được chọn tại trạng thái kế tiếp.
- \(\max_{a'}Q(S_{t+1},a')\) là giá trị cao nhất trong những hành động có thể chọn tại trạng thái kế tiếp.

Đây là chỗ em dễ hiểu nhầm nhất. Trang chỉ nói mục tiêu **đọc** hai đại lượng trên. Em không biết chúng có phải toàn bộ mục tiêu hay còn phải cộng phần thưởng và chiết khấu. **Không rút ra được từ trang chiếu** `L06-5-03`.

#### Hội tụ và điểm dừng — `L06-5-02`

\[
Q_t\to q_*,\qquad Q=q_{\tilde\pi}
\]

Em hiểu công thức thứ nhất nói bảng đang học tiến tới giá trị hành động tối ưu. Công thức thứ hai nói bảng ổn định của Sarsa bằng giá trị hành động của một chính sách.

Chính sách \(\tilde\pi\) được dựng từ bảng nào, vì sao nó còn thăm dò và tại sao hai kết luận có thể khác nhau **không rút ra được từ trang chiếu** `L06-5-02`.

---

## 2. Nhận định chung

Mạch có cấu trúc hợp lý cho 12 phút cuối bài. Sơ đồ neo, bảng kết quả, bảng phương pháp, câu trả lời trung tâm và câu hỏi tự kiểm tra đều có chức năng riêng.

**Điểm yếu lớn nhất là sinh viên có thể nhớ tên ba thuật toán và điều kiện hội tụ nhưng chưa chắc tự giải thích được vì sao ba thuật toán học ra những kết quả khác nhau.**

Có ba việc nên sửa trước khi dựng trang chiếu.

1. **`L06-5-03`** phải cho thấy đầy đủ ba mục tiêu cập nhật, đồng thời khôi phục cột bảo đảm và giới hạn.
2. **`L06-5-01`, `L06-5-02`** phải phân biệt điều kiện hội tụ, điểm dừng có điều kiện và thành tích của hành vi khi học.
3. **`L06-5-04`** phải kết thúc bằng cách lấy chính sách từ bảng học được, để trả lời đúng bài toán điều khiển đã đặt ra.

Các sửa đổi dưới đây giữ nguyên tám trang của mạch, không thêm ví dụ tính tay và không đưa số liệu xe đua lên phần tổng kết.

## 3. Kiểm trình tự NT-RL-14 của toàn bài

Phần kiểm này dựa trên `storyboard-chung.md`, đặc biệt các mục 1.4–1.11 và bản đồ mạch, đối chiếu với `ghi-chu.md`. Chỉ mạch 5 có storyboard chi tiết trong thư mục được cung cấp, nên những nhận xét về mạch 1–4 phân biệt giữa nội dung đã được quy hoạch và nội dung có thể kiểm trực tiếp trên mặt trang.

### 3.1. Mười bước của một bài toán

**1. Bài toán — `L06-1-05`. Đúng hướng.**

Bài toán duy nhất là tìm chính sách tối ưu khi không biết hàm động lực. Giới hạn của dự đoán và nhu cầu cải thiện chính sách có trong khung chung và ghi chú §1.

Cần giữ rõ hai ý ngay khi đặt bài toán. Bài 05 chỉ đánh giá một chính sách cố định. Muốn cải thiện tham lam từ giá trị trạng thái thì còn thiếu xác suất chuyển. Ý thứ hai đã có trang minh họa riêng `L06-1-07`.

**2. Ví dụ và mốc so sánh — `L06-1-06`–`L06-1-09`. Đúng trình tự.**

Xe đua với \(\gamma=\tfrac12\), hai lượt của Bài 05 và trường hợp tham lam mắc kẹt tạo thành một ví dụ xuyên suốt. Mốc \(2\) so với \(\tfrac72\) cho sinh viên thấy hậu quả của việc không thăm dò trước khi học thuật toán.

**3. Ứng dụng thực tế có nguồn — `L06-1-10`. Đúng vị trí, cần kiểm phần nhìn thấy.**

Ghi chú §1.3 có nguồn cho tàu lượn, bộ điều khiển DRAM và DQN trên Atari. Storyboard chung §1.10 xác nhận nguồn và năm nằm trong ghi chú diễn giả.

**Điểm cần kiểm — Mạch dẫn dắt.** Nếu hình ứng dụng chưa có nguồn trực tiếp, nên ghi tên tác giả và năm ngay ở hàng ứng dụng tương ứng, chẳng hạn Reddy và cộng sự (2016). Danh mục `L06-5-07` đã có các nguồn này nhưng chưa giúp sinh viên ghép từng công trình với ứng dụng ngay lúc đọc.

**4. Tính chất — `L06-2-01`–`L06-2-09`. Đúng trình tự.**

Chuỗi cải thiện theo giá trị hành động → bảng theo cặp → thăm dò → ε-tham lam → lớp ε-mềm → bảo đảm cải thiện tạo được lý do cho thuật toán chính.

Quan hệ tham lam là trường hợp ε bằng không và ε-tham lam là trường hợp riêng của ε-mềm đã được bố trí tại `L06-2-06`.

**5. Ý tưởng và một cập nhật tính tay — `L06-2-10`, `L06-2-11`. Đúng.**

Vòng đánh giá–cải thiện đi trước cập nhật đầu tiên. Sinh viên thấy cả sự thay đổi của bảng và sự thay đổi xác suất hành động. Đây là mắt xích cần giữ lại khi tổng kết.

**6. Listing và chạy tay — `L06-2-12`–`L06-2-14`. Đúng.**

Listing có các thủ tục được đặt tên, ngay sau đó là hai lượt chạy tay hiện dần. Không có trang lý thuyết chen giữa listing và chạy tay.

**7. Cài đặt — `L06-2-15`. Đúng.**

Vị trí sau chạy tay phù hợp. Nên giữ việc phân biệt lần ghé đầu của cặp và việc bỏ lượt bị cắt, vì hai chi tiết này ảnh hưởng trực tiếp đến dữ liệu dùng để cập nhật.

**8. Đánh giá — `L06-2-16`–`L06-2-19`. Đúng theo bản đồ mạch.**

Đã bố trí GLIE, điểm dừng với ε cố định, giới hạn của kết quả hội tụ, chệch–phương sai và chi phí. Ghi chú Nhận xét 06.12 xác nhận điều khiển Monte Carlo dưới GLIE chưa có định lý hội tụ tổng quát.

**9. Cải tiến — `L06-3-01`–`L06-4-12`. Đúng cấu trúc hai vòng rút gọn.**

- Sarsa bắt đầu bằng việc Monte Carlo phải chờ đến chuyển thứ tư mới cập nhật. Tiếp theo là một cập nhật tính tay, mục tiêu một bước, listing tô dòng đổi, chạy tay và đánh giá.
- Q-learning bắt đầu bằng sự khác nhau giữa hành động tham lam theo điểm dừng Sarsa và hành động tối ưu khi ε cố định đủ lớn. Sau đó mới đưa vào chính sách hành vi, chính sách đích, mục tiêu cực đại, dòng đổi và chạy tay.

Hai vòng dùng chung xe đua. Quan hệ học theo chính sách là trường hợp \(b=\pi\) đã có ở `L06-4-02`.

**10. Câu hỏi và bài tập — `L06-2-20`–`L06-2-21`, `L06-3-11`–`L06-3-12`, `L06-4-13`–`L06-4-16`. Cơ bản đúng.**

Mỗi mạch nội dung có câu hỏi nhanh. Bài tổng hợp 06.6 và lời giải nằm cuối mạch 4, trước tổng kết, đúng yêu cầu của tác giả.

**Điểm trừ — Mạch dẫn dắt, `L06-2-21`, `L06-4-14`–`L06-4-16`.** Theo bảng ánh xạ, bài 06.2 và bài 06.6 đều thuộc ghi chú, trong khi luật yêu cầu bài cuối mạch thuật toán lấy từ tệp bài tập. Riêng mạch 4 còn có ngoại lệ về lời giải của bài tổng hợp.

Nên đối chiếu lại với `exercises.md` khi tệp hoàn tất. Có thể dùng đề tương ứng trong tệp bài tập ở `L06-2-21` và giữ nguyên bài tổng hợp 06.6 cùng lời giải ở cuối mạch 4. Không nên suy đoán nội dung các bài 06.7–06.13 từ số hiệu.

### 3.2. Các yêu cầu chung của tác giả

- **Bìa `L06-1-01`** đúng quy hoạch, không có câu luận điểm.
- **Tiêu đề mạch `L06-5-00`** có ba cụm kiến thức thu được, đúng NT-RL-18. Không cần thêm dòng dẫn.
- **Các quan hệ tổng quát–riêng** đã có vị trí trong storyboard chung §1.5.
- **Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế** chưa thể kiểm đủ ở mạch 1–4 vì thiếu mặt trang chi tiết. Ghi chú có nhiều cặp ví dụ và phi ví dụ thích hợp, đặc biệt ở `L06-2-06`, `L06-2-17`, `L06-4-02`–`L06-4-03`. Mạch 5 không đưa vào khái niệm mới nên không cần lặp khung này.
- **Ranh giới với Bài 02–05** nhìn chung được giữ. Các đề xuất dưới đây chỉ nhắc lại ý nghĩa của những đại lượng đã học.
- **Quy mô** 71 trang, năm mạch, 120 phút, nằm trong giới hạn học phần. Mạch tổng kết chiếm tám trang và 12 phút.

**Kết luận về trình tự.** Không phát hiện việc đảo thứ tự các bước chính của thuật toán. Chỗ yếu thuộc về cách mạch tổng kết nối lại các bước đã học và việc đối chiếu nguồn bài tập cuối mạch.

## 4. Góp ý chi tiết từng trang

### `L06-5-00` — Tổng kết

**Điểm tốt — Ý đồ của mạch.** Ba cụm từ khóa đã nêu kiến thức thu được, không chỉ liệt kê tên thuật toán.

**Điểm trừ — Ý đồ của mạch.** Cụm thứ hai đặt GLIE, Robbins–Monro và độ phủ cạnh nhau, khiến sinh viên có thể hiểu rằng cả ba thuật toán cùng cần ba điều kiện ấy. Cụm thứ ba tương đối dài và chưa cho thấy sự khác nhau giữa kết quả học được với thành tích khi thăm dò.

Đề nghị giữ ba cụm, rút thành:

- Một khung cập nhật, ba mục tiêu.
- Điều kiện hội tụ và điểm dừng của từng thuật toán.
- Chính sách được học và hành vi khi thăm dò.

Không thêm hình, câu dẫn hay câu hỏi vào trang tiêu đề mạch.

### `L06-5-01` — Ba thuật toán, bảo đảm và giới hạn

Đây là trang cần sửa nhiều nhất về **độ chính xác của hình**.

#### Bảo đảm đang bị rút gọn quá mức

**Điểm trừ — Trả lời câu hỏi trung tâm, Cân bằng trực giác–chứng minh.**

Ba nhãn hiện tại dễ tạo ra những kết luận mạnh hơn ghi chú.

- Monte Carlo được ghi là có điểm dừng ε-mềm tốt nhất nhưng thiếu điều kiện ε cố định và bảng ổn định.
- Sarsa được ghi là đạt \(q_*\) khi GLIE nhưng thiếu điều kiện bước học.
- Q-learning được ghi là đạt \(q_*\) khi đủ độ phủ nhưng cũng thiếu điều kiện bước học.

Cần làm sáng tỏ rằng hai định lý hội tụ sử dụng các giả thiết nền của Nhận xét 06.16, bước học Robbins–Monro theo từng cặp và quá trình cập nhật không giới hạn. GLIE của Sarsa bao gồm việc mọi cặp được thử vô hạn lần cùng tính tham lam trong giới hạn. Q-learning chỉ cần độ phủ đối với hành vi, không cần hành vi trở nên tham lam.

Không cần chép lại toàn bộ định lý vào hình. Có thể dùng một dòng điều kiện chung cho hai khối Sarsa và Q-learning, rồi ghi điều kiện riêng tại từng khối.

#### Giới hạn của Q-learning đang được phát biểu như kết luận tuyệt đối

**Điểm trừ — Bảng phương pháp và giới hạn, Cân bằng trực giác–chứng minh.**

Nhãn “hành vi thu ít hơn” thiếu đối tượng so sánh và thiếu điều kiện.

Theo Nhận xét 06.25 và Ví dụ 06.12, 06.15 trong ghi chú, trên xe đua:

- Khi mức thăm dò cố định đủ lớn và hai bảng ở điểm dừng, Sarsa ưu tiên lái chậm ở Mát, còn Q-learning ưu tiên lái nhanh. Hành vi Sarsa có thể thu được nhiều hơn trong khi học.
- Khi mức thăm dò nhỏ, hai bên có thể cùng chọn lái nhanh ở Mát.
- Sau khi tắt thăm dò, chính sách tham lam theo bảng tối ưu của Q-learning không kém chính sách tham lam của Sarsa.

Nhãn nên đổi thành **“Hành vi khi thăm dò có thể thu ít hơn.”**

#### Đề xuất hình thay thế

Giữ sơ đồ neo và ba lần hiện dần. Mỗi lần hiện cần làm rõ một nguyên nhân dẫn sang phương pháp tiếp theo.

- **Khối bài toán** có hình một hàng giá trị với hai ô *chậm* và *nhanh*, ban đầu đều chưa biết. Chú thích rằng muốn chọn hành động phải học giá trị từng cặp.
- **Khối Monte Carlo** có một lượt xe đua với dấu cập nhật ở cuối lượt. Mũi tên sang Sarsa ghi “Phải chờ lượt kết thúc”.
- **Khối Sarsa** có dấu cập nhật sau một chuyển và một đường nối tới ô hành động thực sự được chọn. Mũi tên sang Q-learning ghi “Giá trị còn phụ thuộc hành vi thăm dò”.
- **Khối Q-learning** dùng lại cùng hàng hành động, khoanh ô lớn nhất và phân biệt nó với ô hành vi vừa chọn. Chú thích rằng hành vi khi học có thể thu ít hơn.
- **Chân hình** ghi giới hạn chung “Mỗi cặp cần dữ liệu riêng để cập nhật.”

Không ghi số liệu của lượt xe đua. Dùng nét liền cho *chậm*, nét đứt cho *nhanh*, kèm chữ như quy ước của bài.

Hình này giúp sinh viên kể lại được cả lý do xuất hiện của từng cải tiến. Câu nối hiện tại “Mỗi khối mở bằng giới hạn của khối trước” có thể bỏ để dành chỗ cho thông tin đó.

### `L06-5-02` — Kết quả chính

**Điểm trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Bảng có đủ nhiều kết quả quan trọng, nhưng bảy hàng đang gộp ba loại phát biểu khác nhau.

- Bảo đảm của một phép cải thiện khi biết đúng giá trị.
- Mô tả điểm dừng nếu bảng ổn định.
- Định lý hội tụ của một quá trình học ngẫu nhiên.

Sinh viên dễ suy từ hàng cải thiện ε-tham lam sang kết luận rằng điều khiển Monte Carlo cải thiện sau từng lượt. Đây lại chính là hiểu nhầm mà câu hỏi thứ hai ở `L06-5-05` muốn kiểm tra.

#### Sửa các hàng có nguy cơ gây hiểu sai

- **Hàng cải thiện ε-tham lam.** Bổ sung rằng chính sách mới được dựng theo \(q_\pi\) đúng, với cùng ε. Việc chỉ ghi chính sách cũ ε-mềm chưa đủ.
- **Hàng Monte Carlo.** Giữ điều kiện bảng ổn định với ε cố định. Nêu thêm rằng GLIE chưa cho một định lý hội tụ tổng quát đối với thuật toán này.
- **Hàng Sarsa với ε cố định.** Giải thích \(\tilde\pi\) là chính sách ε-tham lam theo chính bảng đã ổn định.
- **Hàng hội tụ.** Phân biệt “mọi cặp được cập nhật vô hạn lần” với “mọi cặp đã từng được thử”. Chỉ điều kiện thứ nhất phù hợp với các định lý trong ghi chú.
- **Hàng thành tích.** Giữ cụm “cùng ε cố định, tại điểm dừng”. Đây là hàng đang phát biểu đúng và cần được giữ làm căn cứ sửa sơ đồ `L06-5-01`.

#### Làm rõ trực giác bằng một dòng chứng minh

Có thể sử dụng hai lần hiện dần trong cùng bảng.

Trước hết hiện các kết quả cải thiện, kèm một dòng:

> Cực đại không nhỏ hơn trung bình có trọng số.

Sau đó hiện các kết quả về quá trình học, kèm một dòng:

> Trung bình lợi tức từ nhiều chính sách chưa chắc bằng giá trị của chính sách hiện tại.

Hai dòng nhắc lại lập luận của Mệnh đề 06.7 và Nhận xét 06.12, giúp sinh viên tự giải câu hỏi Monte Carlo ở cuối mạch.

Để có chỗ, chuyển hàng so sánh thành tích sang phần hình ở `L06-5-01` và gom hai hàng hội tụ bằng điều kiện chung.

#### Mật độ công thức

**Điểm trừ — Liên kết ví dụ–toán.** Đếm trực tiếp mã Markdown của phần mặt trang cho thấy `L06-5-02` có **13 cụm toán nội dòng**, vượt trần bốn cụm. Ước lượng 72 âm tiết chưa phản ánh vấn đề này.

Nên giữ hai công thức hiển thị cho hai kết quả cải thiện, viết các kết luận hội tụ trùng nhau bằng lời và chỉ giữ ký hiệu cần phân biệt. Việc hiện dần các hàng giúp đọc dễ hơn nhưng không làm thay đổi tổng số công thức của trang.

### `L06-5-03` — Ba phương pháp

**Điểm trừ chính — Bảng phương pháp và giới hạn.**

Đây là điểm lệch trực tiếp với TB32. Storyboard chủ động bỏ cột “Giới hạn” vì đã có sơ đồ neo, trong khi bảng phương pháp được yêu cầu phải chứa giới hạn mở ra cải tiến tiếp theo.

Cột “Điều kiện dừng” hiện tại chủ yếu trả lời câu hỏi chương trình dừng lúc nào. Nó chưa trả lời bảng học được có thể đạt kết quả gì và với điều kiện nào.

Ví dụ, chạy hết ngân sách không đồng nghĩa với việc bảng đã hội tụ.

**Điểm trừ — Liên kết ví dụ–toán.** Trang có 13 cụm toán nội dòng. Ba hàng lặp gần nguyên quy tắc cập nhật nhưng hai mục tiêu một bước lại thiếu phần thưởng và hệ số chiết khấu.

#### Đề xuất bố cục

Đặt một công thức hiển thị chung phía trên bảng:

\[
Q(S_t,A_t)\leftarrow Q(S_t,A_t)
+\alpha\,[Y_t-Q(S_t,A_t)].
\]

Ngay dưới công thức, dùng ba đường chú giải chỉ vào **ước lượng cũ**, **bước học** và **mục tiêu**.

Bảng bên dưới có năm cột `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn`. Nội dung nên được tổ chức như sau.

- **Monte Carlo**
  - Quy tắc cập nhật dùng \(G_t\), trung bình ở lần ghé đầu của cặp.
  - Dữ liệu là lượt đầy đủ.
  - Với ε cố định, nếu ổn định thì đạt chính sách ε-mềm tốt nhất.
  - Giới hạn là phải chờ hết lượt.

- **Sarsa**
  - Mục tiêu là \(R_{t+1}+\gamma Q(S_{t+1},A_{t+1})\).
  - Dữ liệu là bộ năm, gồm hành động kế tiếp.
  - Hội tụ về giá trị tối ưu dưới GLIE và điều kiện bước học theo cặp.
  - Giới hạn là mục tiêu phụ thuộc hành vi đang thăm dò.

- **Q-learning**
  - Mục tiêu là \(R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')\).
  - Dữ liệu là bộ bốn, không cần hành động kế tiếp.
  - Hội tụ về giá trị tối ưu khi đủ độ phủ và thỏa điều kiện bước học theo cặp.
  - Giới hạn là hành vi khi học có thể thu ít hơn.

Đây là nội dung cần bảo toàn khi biên tập các ô, không phải đề nghị đưa nguyên các câu dài trên vào bảng. Có thể gom giả thiết Robbins–Monro vào đầu cột bảo đảm dành cho hai thuật toán một bước, rút các ô còn lại thành cụm có nghĩa trong ngữ cảnh tiêu đề cột.

Quy tắc trung bình mẫu của Monte Carlo có thể dùng cụm toán nội dòng thứ tư, \(\alpha=1/N(s,a)\). Như vậy trang có một công thức hiển thị và bốn cụm toán nội dòng.

Điều kiện dừng theo ngân sách đã được học ở `L06-2-15`, `L06-3-06`, `L06-4-08`, nên có thể bỏ khỏi bảng này.

#### Cách làm cho bảng trực quan

Tô cùng màu phần thưởng và hệ số chiết khấu ở hai mục tiêu một bước. Dùng nền vàng đánh dấu riêng phần **hành động được chọn** và **cực đại**.

Khi hiện hàng Q-learning, giữ nguyên hàng Sarsa ở ngay phía trên để sinh viên nhận ra chính xác phần thay đổi. Đây là một so sánh có thể đọc trực tiếp mà không cần đối chiếu lại trang listing.

### `L06-5-04` — Vấn đề trung tâm

**Điểm tốt — Trả lời câu hỏi trung tâm.** Câu hỏi được nhắc lại nguyên văn từ `L06-1-11`. Các kết luận đều định tính, có phân biệt Monte Carlo với hai thuật toán một bước.

**Điểm trừ — Trả lời câu hỏi trung tâm, Ý đồ của mạch.** Câu hỏi yêu cầu tìm một chính sách tốt, nhưng hai câu trả lời cuối dừng ở việc đạt bảng giá trị tối ưu. Sinh viên vẫn phải tự bổ sung bước lấy chính sách từ bảng.

Ngoài ra, đầu ra của Monte Carlo với ε cố định và đầu ra của hai định lý hội tụ cần được phân biệt rõ.

#### Đề nghị viết lại mặt trang

> **Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?
>
> - Học giá trị từng cặp. Tham lam theo \(q_*\) cho \(\pi_*\).
> - Với ε cố định, Monte Carlo ổn định cho chính sách ε-mềm tốt nhất.
> - Với độ phủ và Robbins–Monro theo cặp, Q-learning hội tụ về \(q_*\).
> - Sarsa cần thêm tính tham lam trong giới hạn.

Bản này giữ bốn mục, ba cụm toán nội dòng và nêu trực tiếp cách lấy chính sách. Các điều kiện được hiểu trong phạm vi giả thiết nền của bài đã nhắc tại `L06-5-02`.

Nên hiện câu đầu tiên với một hình nhỏ gồm một hàng giá trị hành động và mũi tên từ ô lớn nhất tới hành động được chọn. Hình không cần số.

Nếu phải chọn một thay đổi duy nhất trên trang này, nên chọn câu **“Tham lam theo \(q_*\) cho \(\pi_*\).”**

### `L06-5-05` — Câu hỏi tự kiểm tra

Đây là trang tốt nhất của mạch về khả năng kiểm tra hiểu biết.

Ba câu hiện tại lần lượt kiểm tra:

1. Phân biệt điều kiện bước học với điều kiện thăm dò.
2. Phân biệt cải thiện với giá trị đúng và cập nhật từ dữ liệu hữu hạn.
3. Vận dụng sự khác biệt giữa học theo chính sách và học khác chính sách vào dữ liệu cũ.

Cả ba đều có căn cứ trong mục “Câu hỏi ôn cuối chương” của ghi chú.

**Góp ý tinh chỉnh — Câu hỏi tự kiểm tra.** Câu thứ nhất hỏi “định lý nào áp dụng” có thể khiến sinh viên tưởng phải chọn được một định lý hội tụ. Câu thứ ba nên giới hạn rõ trong ba thuật toán đang so sánh để tránh cách trả lời bằng những phương pháp được nhắc ở phần đọc thêm.

Có thể sửa thành:

> **Câu hỏi:** Hãy trả lời và nêu kết quả đã dùng.
>
> 1. Sarsa có ε dương cố định và bước học \(1/N(s,a)\). Có bảo đảm hội tụ về \(q_*\) không? Nếu ổn định, bảng đánh giá chính sách nào?
> 2. Vì sao cải thiện ε-tham lam không bảo đảm giá trị tăng sau mỗi lượt Monte Carlo?
> 3. Trong ba thuật toán, thuật toán nào dùng được các chuyển cũ của chính sách khác mà vẫn giữ nguyên mục tiêu?

Không cần thêm trang đáp án. Các câu phải tự trả lời được từ những trang vừa học.

Đáp án dùng để kiểm tra tính đầy đủ của mạch khi dựng:

- Sarsa thiếu tính tham lam trong giới hạn. Nếu ổn định, bảng đánh giá chính sách ε-tham lam theo chính nó.
- Monte Carlo chỉ có trung bình mẫu từ những lượt có thể được sinh bởi các chính sách khác nhau.
- Q-learning dùng cực đại ở trạng thái kế tiếp nên không cần hành động kế tiếp của chính sách sinh dữ liệu. Điều đó chưa tự bảo đảm dữ liệu cũ đủ độ phủ để hội tụ.

Với 1,5 phút, nên hiện từng câu riêng và cho sinh viên khoảng 30 giây suy nghĩ mỗi câu.

### `L06-5-06` — Bài tập về nhà

Bảng đã chia theo mạch kiến thức cuối cùng mà sinh viên cần dùng. Hai liên kết tài liệu rất hữu ích.

**Góp ý tinh chỉnh — Mạch dẫn dắt.** Nên dùng các tên hàng ngắn hơn để sinh viên tìm bài nhanh.

- Điều khiển Monte Carlo.
- Sarsa.
- Q-learning.

Giữ số hiệu bài tập vì đó là thông tin tra cứu thực tế, không phải mã nội bộ của storyboard.

Các bài 06.1–06.6 khớp ghi chú. Chưa kiểm chứng được nội dung và số hiệu 06.7–06.13 vì thư mục được cung cấp không có `exercises.md`. Không trừ điểm cho phần chưa thể kiểm này.

### `L06-5-07` — Tài liệu tham khảo

Trang có đủ bốn mục, phù hợp trần danh sách. Các tài liệu được nêu có trong phần tài liệu tham khảo của ghi chú.

Nên gắn mục đích đọc với hai nhóm công trình cuối bằng cách viết ngắn trong cùng mục:

- Watkins và Dayan (1992), hội tụ của Q-learning. Singh và cộng sự (2000), hội tụ của Sarsa.
- Mnih và cộng sự (2015), Atari. Reddy và cộng sự (2016), tàu lượn. Ipek và cộng sự (2008), bộ nhớ DRAM.

Như vậy sinh viên biết tìm công trình nào khi cần kiểm tra một định lý hoặc một ứng dụng. Giữ nguyên liên kết “Bài tiếp theo”, không thêm tên hay số hiệu bài sau.

## 5. Đề xuất điều chỉnh thứ tự trong mạch tổng kết

**Điểm trừ — Mạch dẫn dắt, `L06-5-01`–`L06-5-04`.**

Thứ tự hiện tại đưa sinh viên từ sơ đồ neo sang bảy hàng kết quả lý thuyết, rồi mới nhắc lại cách ba thuật toán hoạt động. Đặc biệt, sinh viên đọc kết luận về điểm dừng của Sarsa trước khi được nhìn lại sự khác nhau giữa hai mục tiêu một bước.

Tôi đề nghị đổi chỗ nội dung `L06-5-02` và `L06-5-03`, giữ các trang còn lại.

Trình tự đọc sau điều chỉnh:

1. **`L06-5-00` — Tổng kết.** Sinh viên biết mình cần phân biệt ba mục tiêu và các bảo đảm.
2. **`L06-5-01` — Sơ đồ neo.** Mỗi giới hạn dẫn đến một cải tiến.
3. **`L06-5-03` — Ba phương pháp.** Sinh viên nhìn thấy cụ thể dòng nào thay đổi và dữ liệu nào cần dùng.
4. **`L06-5-02` — Kết quả chính.** Từ mục tiêu vừa nhìn thấy, sinh viên hiểu vì sao điều kiện hội tụ khác nhau.
5. **`L06-5-04` — Vấn đề trung tâm.** Sinh viên ghép kết quả thành cách tìm chính sách.
6. **`L06-5-05` — Tự kiểm tra.** Sinh viên thử áp dụng các phân biệt vừa học.
7. **`L06-5-06`, `L06-5-07` — Bài tập và tài liệu.** Sinh viên biết tiếp tục thực hành và tra cứu ở đâu.

Các mã trên chỉ vị trí nội dung trong bản hiện tại. Khi dựng bản mới, đánh lại mã theo thứ tự thực tế.

Đây là điều chỉnh sư phạm trong mạch tổng kết. NT-RL-14 không bắt buộc hai bảng tổng kết phải theo một thứ tự cố định.

## 6. Kiểm mật độ và khả năng dựng

Có ba điểm cần xử lý trước khi chuyển storyboard thành trang chiếu.

- **`L06-5-02`, `L06-5-03` — Liên kết ví dụ–toán.** Mỗi trang có 13 cụm toán nội dòng. Cần giảm xuống tối đa bốn bằng cách dùng công thức chung, bỏ phép viết lặp và chuyển những kết luận không cần biểu thức sang lời.
- **`L06-5-01`–`L06-5-06` — Mạch dẫn dắt.** Storyboard dùng trần 80 cho tất cả các trang vì thuộc mạch tổng kết. Để tránh phụ thuộc vào cách nhận dạng của `deck_lint.py`, nên dùng tiêu đề phù hợp nhóm trang được hưởng trần, chẳng hạn “Tổng kết: Kết quả chính”, “So sánh ba phương pháp”, “Tổng kết: Vấn đề trung tâm”, “Tổng kết: Câu hỏi tự kiểm tra” và “Bảng bài tập về nhà”.
- **`L06-5-01` — Cân bằng trực giác–chứng minh.** Hình rộng 900 px phải chứa năm khối và ba lớp chú thích. Nên đặt phần điều kiện chung dưới hai thuật toán một bước, bỏ nhãn giới hạn lặp lại ở cả cạnh và khối. Không thu nhỏ chữ để giữ đủ nhãn.

Các số âm tiết ghi trong storyboard vẫn là ước lượng. Chưa có HTML, SVG thành phẩm hoặc kết quả chạy `deck_lint.py` để xác nhận mật độ sau khi dựng. Không trừ điểm vì thiếu những tệp thành phẩm ở giai đoạn lập storyboard.

## 7. Câu hỏi cho tác giả

Không có điểm nào buộc phải sửa bằng cách vi phạm một luật cố định của học phần.

Tôi không trừ điểm vì mạch tổng kết không có phép thay số của xe đua, trang tiêu đề mạch không có câu dẫn, trang vấn đề trung tâm ở mở đầu chưa trả lời ngay, hay vì mạch tổng kết không lặp lại chứng minh đầy đủ của từng định lý.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy mục đích so sánh ba phương pháp nhưng còn phải tự nối từ bảng học được đến chính sách ở `L06-5-04`. |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8. `L06-5-04` trả lời định tính và có điều kiện, nhưng thiếu thao tác lấy chính sách tối ưu và chưa thống nhất điều kiện với `L06-5-01`. |
| Mạch dẫn dắt | 8 | Mốc 8. Trình tự thuật toán chính và hai cải tiến đúng, nhưng `L06-5-02` đưa ra kết quả trước khi nhắc lại đầy đủ cơ chế cập nhật ở `L06-5-03`. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7. `L06-5-03` có đủ ba thuật toán nhưng thiếu cột bảo đảm và giới hạn, còn điều kiện dừng theo ngân sách không thay thế được hai cột này. |
| Liên kết ví dụ–toán | 7 | Mốc 7. `L06-5-03` chưa cho thấy đầy đủ mục tiêu một bước, còn `L06-5-02` chưa giải thích chính sách trong công thức điểm dừng. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8. Sơ đồ `L06-5-01` cho thấy động cơ cải tiến nhưng `L06-5-02` thiếu lý do phân biệt bảo đảm cải thiện với hội tụ từ dữ liệu mẫu. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9. `L06-5-05` kiểm tra cả giả thiết hội tụ, điều kiện cải thiện và khả năng vận dụng vào dữ liệu của chính sách khác. |
