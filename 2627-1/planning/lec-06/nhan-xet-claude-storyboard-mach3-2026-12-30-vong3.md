# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 18 trang (L06-3-00, L06-3-12, L06-3-07, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-06, L06-3-05, L06-2-13, L06-3-11, L06-4-07, L06-1-02, L06-3-08, L06-4-09, L06-3-09, L06-3-10, L06-4-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 3 "Sarsa: mục tiêu một bước theo chính sách" (Bài 06), bản sau chỉnh sửa vòng 2

*Tôi đọc `storyboard-mach.md` (13 trang, `L06-3-00`–`L06-3-12`), `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (§1, §2.3–§2.4, §3). Mục 1 chỉ dựa vào "Mặt trang" và hình dự kiến. Từ mục 2 trở đi tôi mới đối chiếu với ghi chú.*

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Điều khiển Monte Carlo chỉ sửa bảng khi lượt kết thúc. Ở lượt 1, ba ô phải đợi tới sau chuyển thứ tư mới được sửa. Nếu xe luôn lái chậm, xe quay vòng ở Mát mãi, lợi tức là $1+\tfrac12+\tfrac14+\dots=2$, nhưng lượt không bao giờ kết thúc. Khi đó Monte Carlo không có lượt nào để lấy trung bình, và trang nói chính sách tối ưu cũng vậy (`L06-3-01`). Mạch này dựng Sarsa để sửa bảng ngay sau mỗi chuyển. Trên trường hợp luôn chậm, Sarsa đưa ô (Mát, chậm) về $2$ dù lượt không kết thúc (`L06-3-06`). Sau đó mạch hỏi bảng tiến về đâu trong hai trường hợp: thăm dò tắt dần (về $q_*$) và thăm dò giữ cố định (về giá trị của chính sách còn thăm dò).

Chỗ em chưa kể được:
- Vì sao cả $\pi_*$ cũng không kết thúc lượt, và vì sao điều đó quan trọng khi chính sách ε-tham lam vẫn đôi lúc lái nhanh ở Nóng và kết thúc lượt. **Không rút ra được từ trang chiếu** (`L06-3-01`). Em phải tự nhớ $\pi_*$ là "nhanh ở Mát, chậm ở Nóng" từ mạch 1, và tự suy ra rằng thăm dò càng ít thì lượt càng dài.

### 1.2. Các phương pháp

**Điều khiển Monte Carlo** (nhắc lại, `L06-3-01`, `L06-3-10`)
- Ý tưởng: lấy trung bình lợi tức thật của từng cặp.
- Cách chạy: chạy hết lượt, tính lợi tức, sửa mỗi cặp ở lần ghé đầu. Lần ghé thứ hai của (Mát, nhanh) chỉ được ghi "đã ghé".
- Giới hạn: phải chờ lượt kết thúc và giữ cả lượt trong bộ nhớ.

**Sarsa** (`L06-3-02`–`L06-3-06`)
- Ý tưởng trong một câu: giống TD(0), nhưng sau mỗi chuyển, ô được sửa là cặp vừa thực hiện, còn ô được đọc là cặp kế tiếp (trạng thái mới cùng hành động chính sách đã chọn ở đó).
- Các bước, kể bằng lời:
  1. Đặt bảng bằng 0, quan sát trạng thái đầu, chọn hành động ε-tham lam theo bảng hiện tại.
  2. Thực hiện hành động, nhận thưởng, thấy trạng thái mới.
  3. Nếu trạng thái mới chưa kết thúc, chọn trước hành động kế tiếp, cũng theo bảng hiện tại.
  4. Lập mục tiêu: thưởng cộng nửa giá trị ô kế tiếp. Nếu đã vào trạng thái kết thúc thì mục tiêu chỉ là thưởng.
  5. Dời ô vừa thực hiện một phần (bước học) của sai số.
  6. Nếu lượt còn tiếp, thực hiện đúng hành động đã chọn. Nếu bị cắt thì vẫn đọc ô kế tiếp, vì điểm cắt không phải trạng thái kết thúc.
- Vì sao giải được vấn đề: không cập nhật nào phải chờ hết lượt, nên lượt không kết thúc vẫn cho dữ liệu. Dãy $0\to\tfrac12\to\tfrac78\to\dots\to2$ ở `L06-3-06` cho thấy điều đó. Vì mỗi lần chọn đều đọc bảng hiện tại, chính sách đổi theo bảng.
- Khác Monte Carlo: sửa sau mỗi chuyển, chỉ giữ một chuyển, dùng ước lượng nên có thể chệch (`L06-3-10`).
- Lượt 1 (`L06-3-05`): bảng thành Mát $(0;\tfrac32)$, Nóng $(\tfrac34;-5)$. Ô in đậm là hành động tham lam. Ở chuyển thứ ba, xe ở Nóng chọn nhanh, tức là thăm dò, dù ô chậm đang là $\tfrac34$. Sarsa vẫn đọc ô nhanh bằng $0$.

Chỗ em phải đoán:
- `L06-3-03`: trong $\delta_1=\tfrac32-0$, số $0$ là ô nào. Em đoán là (Nóng, chậm) vì chuyển thứ hai của lượt 1 xuất phát ở Nóng, nhưng trang không ghi bộ năm của $t=1$.
- `L06-3-05`: ở $t=1$, vì sao hành động kế tiếp ở Mát là nhanh. Em tự thấy ô (Mát, nhanh) vừa thành $1$, nhưng trang không chỉ ra rằng chính sách đã đổi ngay trong lượt.

**Điều kiện hội tụ và điểm dừng** (`L06-3-07`–`L06-3-09`)
- Bước học, đếm theo từng cặp, phải có tổng vô hạn (để sửa được sai lệch ban đầu) và tổng bình phương hữu hạn (để nhiễu tắt dần). Bước ½ hằng vi phạm điều kiện thứ hai. Lịch theo thời gian chung vi phạm điều kiện thứ nhất ở cặp hiếm gặp. Lịch của bài thực hành có sàn nên cũng vi phạm điều kiện thứ hai.
- Có giả thiết nền, GLIE và điều kiện trên thì bảng tiến về $q_*$. Ý tưởng chứng minh: GLIE đưa mục tiêu Sarsa về "mục tiêu tối ưu", còn Robbins–Monro làm nhiễu tắt dần.
- Với ε = ⅔ cố định, nếu bảng ổn định thì nó là giá trị của chính sách đang thăm dò. Ở Mát khi đó chậm hơn nhanh $\tfrac3{17}$, vì lái nhanh có thể đưa xe sang Nóng, rồi xe lái nhanh tiếp với xác suất ⅓ và nhận −10.

Chỗ em chưa kể được:
- `L06-3-06` → `L06-3-07`: ở `3-06`, bước ½ hằng đưa ô (Mát, chậm) đúng về $2$. Sang `3-07`, bảng ghi bước ½ hằng "**không**" thỏa điều kiện. Em thấy hai trang mâu thuẫn và không biết vì sao. **Không rút ra được từ trang chiếu.** Lý do thật là mục tiêu ở (Mát, chậm) không ngẫu nhiên, và lý do này không có trên mặt trang.
- `L06-3-08`: "mục tiêu tối ưu" là mục tiêu nào; "mẫu theo $p$" nghĩa là gì; chính sách tham lam theo bảng có thành tối ưu không. **Không rút ra được từ trang chiếu.**
- `L06-3-09`: câu nối ghi "giá trị của tâm $\pi_{\mathrm{ch}}$", nhưng ở mạch 1 em đã biết giá trị của $\pi_{\mathrm{ch}}$ ở Mát là $2$, còn ở đây $v(\mathrm M)=\tfrac{32}{17}$. Em không hiểu hai số này khác nhau ở đâu. Vector $v$ cũng không có đường tính, và em không biết vì sao lại giả sử tâm là $\pi_{\mathrm{ch}}$. **Không rút ra được từ trang chiếu.**
- `L06-3-09`: vì sao chuyển từ ε = ½ (lượt chạy tay) sang ε = ⅔. Em chỉ hiểu khi nhìn hình: ½ vẫn chọn nhanh, ⅔ chọn chậm.

### 1.3. Các công thức chính

- **Bellman kỳ vọng cho $q_\pi$** (`L06-3-02`): giá trị của cặp là trung bình của thưởng một bước cộng γ lần giá trị cặp kế tiếp. Sarsa thay trung bình bằng một chuyển và thay $q_\pi$ bằng bảng. Em kể được.
- **$Y_t$, $\delta_t$** (`L06-3-03`): (1) thưởng một bước; (2) giá trị cặp kế tiếp do chính sách chọn, đã chiết khấu; (3) ước lượng cũ. Sai số dương làm ô tăng. Thay số: $Y_1=\tfrac32$. Em kể đủ, trừ ô của số $0$ trong $\delta_1$.
- **$Q\leftarrow Q+\alpha[y-Q]$** (listing `3-04`, hình `3-02`, bảng `3-05`): kể đủ. Nhãn "bước học" tách được với "chiết khấu".
- **Dãy $Q(\mathrm M,\mathrm{ch})$** (`3-06`): mỗi mũi tên là một cập nhật, và $2=1+\tfrac12\cdot2$ là chỗ dãy dừng. Em kể được.
- **Hai tổng Robbins–Monro** (`3-07`): kể đủ nhờ hàng "Tác dụng".
- **$Q_t\to q_*$** (`3-08`): đọc được kết luận. Cơ chế "mục tiêu tối ưu" thì không kể được.
- **$q(\mathrm M,\mathrm{nh})=2+\tfrac14(v(\mathrm M)+v(\mathrm N))$** (`3-09`): số $\tfrac14$ tô màu xanh của γ, mà γ = ½. Em không biết $\tfrac14$ đo gì. **Không rút ra được từ trang chiếu.** Thật ra $\tfrac14=\gamma\cdot\tfrac12$, với ½ là xác suất chuyển, mà tác tử không biết.
- **Đẳng thức bài tập** (`3-12`): vế trái là sai số Monte Carlo, vế phải là tổng chiết khấu các sai số TD.

---

## 2. Đề xuất lần trước đã thực hiện đến đâu

| Đề xuất (nhận xét trước) | Trạng thái | Đánh giá |
|---|---|---|
| 4a `L06-3-06`: đóng lại con số 2 bằng Sarsa | Đã làm, bằng một dòng hiển thị thay cho nhánh thứ tư của hình | Tốt, các số đúng. Tuy vậy dòng này gây mâu thuẫn bề ngoài với hàng "½ hằng: không" ở `3-07` (xem 4b). |
| 4b `L06-3-01`: nêu cả $\pi_*$ không kết thúc lượt | Làm một phần | Ý đã có, nhưng câu ghép ba cụm ("Chính sách luôn chậm, giá trị 2 ở Mát, và cả $\pi_*$…") đọc như một danh sách chủ ngữ. Chưa có lý do (chỉ lái nhanh ở Nóng mới vào Quá nhiệt). Chưa có nhãn "ε nhỏ: lượt dài". |
| 4c `L06-3-08`: ý tưởng chứng minh, trần ký hiệu nội dòng | Làm một phần | Có dòng "Ý tưởng chứng minh." hai vế, ký hiệu nội dòng còn 3–4. Mới phát sinh: cụm "mục tiêu tối ưu" chưa được giải thích. Chưa nối định lý với ví dụ (điểm ε = 0 của hình `3-09`). |
| 4d `L06-3-09`: đường tính 33/17, 30/17; lý do của Nhận xét | Làm một phần | Nhận xét đã có lý do. Dòng hiển thị cho $q$ từ $v$, nhưng $v$ chưa có đường tính. Phát sinh hai lỗi: "giá trị của tâm $\pi_{\mathrm{ch}}$" dễ đọc thành $v_{\pi_{\mathrm{ch}}}$; $\tfrac14$ tô màu γ. |
| 4e `L06-3-05`: nhãn "thăm dò", chú thích "in đậm: tham lam" | Đã làm | Tốt. Chưa có nhãn "tham lam: 1 > 0" ở $t=1$, nên chưa thấy chính sách đổi ngay trong lượt. |
| 4f `L06-3-06`: câu nối mâu thuẫn với nhánh "bị cắt" | Làm một phần | Câu "điểm cắt không kết thúc, nên vẫn đọc ô kế tiếp" giải được chỗ khó. Câu nối vẫn viết như quy tắc chung ("rồi thực hiện"). Chấp nhận được. |
| 4g `L06-3-07`: quan hệ với Bài 05, $(0,1]$, hàng thực hành | Đã làm | Tốt. Khung khái niệm đủ năm bước. Chỗ chuyển từ `3-06` vẫn thiếu lý do trên mặt trang. |
| 4h `L06-3-03`: chú giải (2) "do chính sách chọn" | Đã làm | Tốt. Nhãn "chính sách chọn" trên hình `3-02` chưa làm (nhỏ). |
| 4i `L06-3-12`: trần ký hiệu nội dòng; "Thuật toán 06.14" | Làm một phần | Đã đổi thành "SARSA". Trang vẫn có khoảng 9 ký hiệu nội dòng, vượt trần 4. |
| 4j `L06-3-11`: cụm cụt | Làm một phần | Câu hỏi đã thành câu đủ nghĩa. Dòng mở "lượt 2, chuyển (…), α = ½." vẫn là cụm liệt kê. |
| 4k `L06-3-04`, 4l `L06-3-02`, 4m `L06-3-08` | Đã làm | Tốt. |

Tôi đã kiểm lại các con số, tất cả đều đúng:
- bảng lượt 1;
- dãy $0\to\tfrac12\to\tfrac78\to\tfrac{37}{32}\to\dots\to2$;
- bảng ở `3-07` (cả hàng $\max(0{,}05;n^{-0{,}6})$);
- $v=(\tfrac{32}{17};-\tfrac{48}{17})$ giải từ $7v(\mathrm M)=16+v(\mathrm N)$ và $5v(\mathrm N)=-16+v(\mathrm M)$, cùng $\tfrac{33}{17}$, $\tfrac{30}{17}$;
- điểm $-\tfrac{10}{17}$ ở ε = 1 (tính qua $\pi_{\mathrm{deu}}$: $v=(\tfrac{24}{17};-\tfrac{84}{17})$);
- bốn phương án của `3-11` ($\tfrac{31}{16}$; $\tfrac12$; $\tfrac{101}{64}$; $-\tfrac34$).

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang (theo `storyboard-chung.md`) | Kết quả |
|---|---|---|
| 1 Bài toán: tìm $\pi_*$ khi không biết $p$ | `L06-1-05` | Đúng vị trí. |
| 2 Ví dụ: xe đua, γ = ½, hai lượt; giới hạn của Bài 05 (bảng $V$ cần $p$) | `L06-1-06`–`1-09` | Đúng. |
| 3 Ứng dụng có nguồn | `L06-1-10` | Đúng. |
| 4 Tính chất: cần $q$; thăm dò; ε-mềm | `L06-2-01`–`2-09` | Đúng. |
| 5 Ý tưởng kèm một cập nhật tính tay | `2-10`–`11`; `3-02`–`03`; `4-02`–`05` | Đúng. |
| 6 Listing rồi chạy tay ngay sau | `2-12`→`13`; `3-04`→`05`; `4-06`→`07` | Đúng, không có trang chen giữa. |
| 7 Cài đặt | `2-15`; `3-06`; `4-08` | Đúng. |
| 8 Đánh giá | `2-16`–`19`; `3-07`–`10`; `4-09`–`12` | Đúng vị trí. |
| 9 Cải tiến mở bằng giới hạn có số | `3-01` (sửa sau chuyển thứ tư; luôn chậm = 2); `4-01` | Đúng. |
| 10 Câu hỏi, bài tập; bài tổng hợp có lời giải cuối mạch nội dung cuối | `2-20`–`21`; `3-11`–`12`; `4-13`–`17` | Đúng. |

Trong mạch 3, thứ tự là: giới hạn có số → ý tưởng → mục tiêu → listing tô dòng đổi → chạy tay lượt 1 → cài đặt → đánh giá → câu hỏi → bài tập. Thứ tự này khớp vòng rút gọn, không có chỗ đảo.

Điểm trừ "Mạch dẫn dắt" không nằm ở thứ tự mà ở hai chỗ chuyển:
- `L06-3-06 → L06-3-07`: thiếu lý do, và nay còn có mâu thuẫn bề ngoài về bước ½.
- `L06-3-08 → L06-3-09`: ε nhảy từ ½ sang ⅔ mà câu nối không nói vì sao. Lý do chỉ đọc được trên hình.

---

## 4. Góp ý chi tiết (theo thứ tự ưu tiên)

### Ưu tiên 1: chỗ gây hiểu sai hoặc không kể lại được

**a) `L06-3-09`: "giá trị của tâm $\pi_{\mathrm{ch}}$" sai nghĩa, và $\tfrac14$ tô màu γ.** *Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.*
- Câu nối hiện nói $v$ là giá trị của $\pi_{\mathrm{ch}}$. Sinh viên đã biết $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ từ mạch 1, nên sẽ thấy $\tfrac{32}{17}$ mâu thuẫn. Sửa thành: "Với $\varepsilon=\tfrac23$, GLIE không thỏa; giá trị của chính sách ε-tham lam tâm $\pi_{\mathrm{ch}}$:". Câu này thêm khoảng 5 âm tiết.
- Bù số âm tiết: bỏ câu "Sarsa tính rủi ro ở Nóng." (6 âm tiết) và đặt nhãn "rủi ro ở Nóng" (4 âm tiết, không tính) cạnh nhánh Mát → Nóng → Quá nhiệt của hình. Trang còn khoảng 39 âm tiết.
- Trong dòng hiển thị, viết $\tA2+\tB{\tfrac12}\cdot\tfrac12\bigl(v(\mathrm M)+v(\mathrm N)\bigr)$ thay cho $\tB{\tfrac14}(\dots)$. Như vậy γ và xác suất chuyển ½ tách nhau, đúng quy ước màu ở mục 1.6. Tiêu đề hình "giá trị đúng" đã cho biết đây là phép tính kiểm, có dùng $p$.
- Thêm công thức hiển thị thứ hai để có đường tính cho $v$ và lộ rõ "chính sách đang thăm dò":
  $$v(\mathrm M)=\tfrac23\cdot\tfrac{33}{17}+\tfrac13\cdot\tfrac{30}{17}=\tfrac{32}{17},\qquad v(\mathrm N)=\tfrac23\cdot\tfrac{13}{17}+\tfrac13\cdot(-10)=-\tfrac{48}{17}$$
  Hai trọng số ⅔ và ⅓ là phân phối ε-tham lam với ε = ⅔, và −10 ở Nóng vào giá trị với trọng số ⅓. Đây chính là trực giác "Sarsa tính rủi ro". Công thức hiển thị không tốn âm tiết. Số $\tfrac{13}{17}$ có sẵn trong Ví dụ 06.12.
- Thêm nhãn hình "tâm $\pi_{\mathrm{ch}}$ khớp" (≤ 5 âm tiết) ở điểm ε = ⅔. Nhãn này cho biết vì sao đây là điểm dừng: tham lam theo bảng lại chọn chậm ở cả hai trạng thái.

**b) `L06-3-06 → L06-3-07`: bước ½ hội tụ ở trang trước nhưng "không thỏa" ở trang sau.** *Tiêu chí: Mạch dẫn dắt; Cân bằng trực giác–chứng minh.*

Ghi chú §3.3 có lý do: bước hằng làm ô dao động mãi khi mục tiêu còn ngẫu nhiên, còn ở (Mát, chậm) mục tiêu luôn bằng $1+\tfrac12Q(\mathrm M,\mathrm{ch})$. Cách sửa trong trần 40 của `3-06`:
- Rút "Trạng thái kết thúc có giá trị $0$; điểm cắt không kết thúc, nên vẫn đọc ô kế tiếp." thành "Điểm cắt không kết thúc, nên vẫn đọc ô kế tiếp." Chuyển "giá trị 0" thành nhãn trên nhánh quá nhiệt ("Quá nhiệt: giá trị 0", 5 âm tiết, không tính). Tiết kiệm khoảng 7 âm tiết.
- Đổi dòng dẫn của dãy thành: "Dưới chính sách luôn chậm, mục tiêu không ngẫu nhiên; với $\alpha=\tfrac12$:". Dòng này dài thêm khoảng 6 âm tiết. Trang còn khoảng 39 âm tiết.

Khi đó hàng "Tác dụng: nhiễu tắt dần" ở `3-07` trả lời luôn câu hỏi của sinh viên: bước ½ đủ khi không có nhiễu, và không đủ khi có. Đo lại bằng `deck_lint.py`.

**c) `L06-3-08`: "mục tiêu tối ưu" chưa có nghĩa, và định lý chưa có trực giác trên ví dụ.** *Tiêu chí: Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.*
- Thêm một công thức hiển thị (trang chưa có công thức hiển thị nào, nên không tốn âm tiết):
  $$\tA{R_{t+1}}+\tB\gamma\,\tD{Q_t(S_{t+1},A_{t+1})}\ \xrightarrow{\ \text{GLIE}\ }\ \tA{R_{t+1}}+\tB\gamma\max_{a'}\tD{Q_t(S_{t+1},a')}$$
  Vế phải là vế của phương trình Bellman tối ưu, được phép nhắc lại. Cụm "mục tiêu tối ưu" trong dòng "Ý tưởng chứng minh." khi đó trỏ vào đúng vế này, và sinh viên thấy cơ chế: hành động kế tiếp dần thành tham lam.
- Trên hình `L06-3-09`, thêm nhãn "$q_*$: nhanh" ở điểm ε = 0 (hiệu $\tfrac34=\tfrac72-\tfrac{11}4$) và một mũi tên "GLIE" chỉ về phía ε = 0. Định lý `3-08` và trang ε cố định khi đó cùng nằm trên một đường cong.
- "mẫu theo $p$" vẫn khó hiểu. Nếu còn 2–3 âm tiết thì viết "chuyển rút theo $p$". Danh sách đủ giả thiết nền xem mục 7.

**d) `L06-3-01`: câu cuối thiếu lý do và đọc như danh sách.** *Tiêu chí: Ý đồ của mạch.*
- Thay bằng: "Chỉ lái nhanh ở Nóng dẫn tới Quá nhiệt; chính sách luôn chậm và cả $\pi_*$ không làm vậy, nên lượt từ Mát không kết thúc." Câu này khoảng 26 âm tiết. Cộng câu nối thì trang còn khoảng 36 âm tiết.
- Chuyển "Monte Carlo không có lượt hoàn chỉnh" thành nhãn hình "không lượt hoàn chỉnh" (5 âm tiết) ở hàng Monte Carlo, dưới vòng lặp.
- Thêm nhãn "ε nhỏ: lượt dài" cạnh vòng lặp (ghi chú §2.4: lượt từ Nóng dài trung bình $4/\varepsilon$ bước). Nhãn này trả lời câu hỏi "thăm dò rồi cũng kết thúc lượt": dưới GLIE, càng gần $\pi_*$ thì lượt càng dài.

### Ưu tiên 2: chỗ phải đoán, hình cần chữ ở chỗ khác

**e) `L06-3-05`: thay bảng "Sau lượt 1" bằng một bảng $Q$ hiện dần theo từng hàng.** *Tiêu chí: Trực quan hóa; Hiểu trực quan thuật toán.*
- Đặt bảng 2×2 Mát/Nóng × chậm/nhanh bên phải bảng chạy tay. Ở mỗi fragment, ô được sửa ghi thêm giá trị mới. Ví dụ ô (Mát, nhanh) ghi "$0\to1$" ở fragment 1, thành "$0\to1\to\tfrac32$" ở fragment 3. Cách này chỉ thêm, không xóa, đúng quy ước fragment.
- Ô được đọc ở mỗi hàng khoanh nét đứt, có nhãn "đọc". Nhãn "thăm dò" ở $t=2$ giữ nguyên.
- Ở fragment 2, ô (Mát, nhanh) in đậm khi vừa thành tham lam, kèm nhãn "tham lam: 1 > 0". Sinh viên thấy chính sách đổi ngay trong lượt, đúng câu "Bảng đổi thì chính sách đổi theo" của `3-04`. Đây cũng là điểm khác Monte Carlo, vốn giữ bảng nguyên trong lượt.
- Bảng này thay luôn hình "hàng Nóng thu nhỏ", nên trang không thêm thành phần. Số trong ô không tính âm tiết.
- Cho cột "Giá trị mới" cùng một dạng ở mọi hàng: hàng 1 viết "$0+\tfrac12\cdot\tfrac32=\tfrac34$", hàng 3 viết "$0+\tfrac12\cdot(-10)=-5$".

**f) `L06-3-03`: ghi rõ ô trừ đi trong $\delta_1$, sửa "ô vừa dùng".** *Tiêu chí: Liên kết ví dụ–toán.*
- Trong dòng thay số, viết $\delta_1=\tfrac32-\tD{Q(\mathrm N,\mathrm{ch})}=\tfrac32-0=\tfrac32$. Công thức hiển thị không tốn âm tiết.
- Sửa "Sai số dương làm tăng ô vừa dùng." thành "Sai số dương làm tăng ô được sửa." Câu mới cùng số âm tiết và khớp nhãn "ô được sửa"/"ô được đọc" của hình `3-02`. "Vừa dùng" dễ hiểu nhầm là ô được đọc.

**g) `L06-3-04`: dòng 2.5 cũng khác MC-ĐIỀU-KHIỂN.** *Tiêu chí: Từ lý thuyết đến thuật toán.*

MC-ĐIỀU-KHIỂN bỏ lượt bị cắt. Sarsa giữ mọi cập nhật của lượt bị cắt. Đây chính là lý do của `3-01`. Thêm chú thích trong khối mã (không tính âm tiết): "▷ không bỏ lượt bị cắt" ở dòng 2.5.

**h) `L06-3-09`: câu nối nhảy từ ε = ½ sang ε = ⅔.** *Tiêu chí: Mạch dẫn dắt.*

Cách rẻ nhất là xếp hình lên trước câu nối, và tô vùng "ưu tiên chậm" từ ngưỡng $\tfrac6{11}$. Như vậy ⅔ hiện ra là một điểm trên ngưỡng. Hoặc thêm nhãn hình "trên ngưỡng" cạnh điểm ⅔.

### Ưu tiên 3: tuân luật và tinh chỉnh

**i) `L06-3-12`: vẫn khoảng 9 ký hiệu nội dòng (trần 4).**
- Đưa đẳng thức của (a) thành công thức hiển thị thứ hai.
- Gộp "Bảng $Q$ có $Q(S_T,\cdot)=0$" với dòng "Quy ước $Q(S_T,A_T)=0$" thành một câu. Hai dòng hiện nói cùng một ý.
- Viết "bảng" thay cho "$Q$" trong lời văn.

Câu (a) vẫn chép đúng đề, chỉ phần thân đẳng thức đổi chỗ hiển thị. Kết quả còn khoảng 4 ký hiệu nội dòng ($T<\infty$, $G_T=0$, quy ước, $t=0,\dots,T-1$).

**j) `L06-3-11`: dòng mở còn là cụm liệt kê.** Gộp với câu hỏi: "**Câu hỏi:** Sarsa gặp bộ năm $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{nh})$ ở lượt 2, $\alpha=\tfrac12$; ô (Mát, nhanh) của bảng dưới thành bao nhiêu?" Câu này khoảng 37 âm tiết. Gọi là "bộ năm" để khớp cột của `3-05`, vì "chuyển" có bốn phần tử. Ô phương án C nên ghi "$\varepsilon=\tfrac12$:" ở đầu công thức (số trong ô không tính), đúng như phần "Số đếm" của trang đã nói.

**k) `L06-3-02`:**
- Thêm tên tiếng Việt dưới năm nhãn tiếng Anh của hình ("trạng thái", "hành động", "phần thưởng"; mỗi nhãn ≤ 5 âm tiết), theo luật tiếng Việt chủ đạo.
- Thêm nhãn "chính sách chọn" trên chữ "chậm" cuối bộ năm.

---

## 5. Yêu cầu chung và ranh giới với Bài 02–05

- **Mặt trang:** không có mã nội bộ, huy hiệu số, chữ "Bước k" hay "chúng ta"; các nhãn đều thuộc danh sách được phép. Trang tiêu đề mạch có năm khóa, đều là kiến thức thu được, và có điều kiện đi kèm.
- **Quan hệ tổng quát–riêng trên mặt trang:**
  - mục tiêu Sarsa là mục tiêu TD đặt trên cặp (`3-02`);
  - cùng khung cập nhật, khác mục tiêu (`3-10`);
  - Robbins–Monro theo cặp là điều kiện của Bài 05 đếm theo từng cặp (`3-07`).

  Cả ba đều đạt.
- **Nhắc lại, không định nghĩa lại:** Bellman kỳ vọng, TD(0), GLIE và bước học đều chỉ được nhắc lại. Đạt.
- **Giả thiết hội tụ:**
  - GLIE (có thăm dò vô hạn, tức mọi cặp được thử vô hạn lần) và Robbins–Monro theo cặp: đúng;
  - Monte Carlo "chưa có định lý": đúng.
  - Còn thiếu trên mặt trang: $Q_0$ hữu hạn, bước học chọn trước mẫu, thuật toán chạy không giới hạn, $A_{t+1}$ rút theo $\pi_t$. Phần "Số đếm" của `3-08` lại ghi là đã đủ (mục 6).
- **Sarsa và Q-learning:** mạch 3 không so hơn kém. Hình `3-09` cho cả hai phía: ε dưới ngưỡng vẫn chọn nhanh, ε = ⅔ chọn chậm. Đạt.
- **Khung khái niệm của Robbins–Monro theo cặp:** có định nghĩa, ví dụ $1/N$, hai phi ví dụ (mỗi cái vi phạm đúng một tổng), tính chất (hàng "Tác dụng") và liên hệ thực tế (lịch của bài thực hành). Đạt.

## 6. Chỗ storyboard tự mô tả lệch với mặt trang

- `L06-3-08`, "Số đếm":
  - ghi "Đủ giả thiết nền … ($Q_0$ hữu hạn, bước học chọn trước mẫu) và điều kiện chạy vô hạn", nhưng mặt trang chỉ còn "(MDP hữu hạn, thưởng bị chặn, mẫu theo $p$)";
  - ghi "Sáu công thức nội dòng", nay chỉ còn 3–4.
- `L06-3-11`, "Số đếm": ghi "ε = ½ ghi ở dòng giải thích phương án C", nhưng ô C không có ε.
- `storyboard-chung.md` mục 1.7: ghi ý tưởng chứng minh Định lý 06.18 "ở ghi chú diễn giả", nay đã lên mặt trang.

Người dựng trang sẽ làm theo phần ghi chú này, nên cần sửa cho khớp.

---

## 7. Câu hỏi cho tác giả

1. **Cách đếm ký hiệu nội dòng trong ô bảng và trong danh sách phương án** (`L06-3-05`, `L06-3-07`, `L06-3-11`). Luật nói "số trong ô bảng không tính" cho âm tiết, nhưng không nói rõ cho trần 4 ký hiệu nội dòng. Nếu có tính, các trang này vượt trần, và đề xuất bảng $Q$ hiện dần ở 4e cũng chịu ảnh hưởng. Tôi không trừ điểm vì chỗ chưa rõ này.
2. **Đủ giả thiết nền của Định lý 06.18.** Bốn ý còn thiếu (mục 5) không vừa trần 50 âm tiết và 4 ký hiệu nội dòng của `L06-3-08`. Cách nằm trong luật là ghi đủ danh sách "giả thiết nền" một lần ở dòng "Giả thiết:" của `L06-1-02`, rồi gọi tên ở `3-08` và `4-09`. Cách này cần đo lại `1-02`, một trang ngoài mạch. Tác giả có muốn đặt ở đó không? Tôi không trừ điểm cho phần chưa vừa trang.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: `3-01` và `3-06` cho thấy vì sao cần Sarsa và đóng lại con số 2, nhưng lý do $\pi_*$ cũng không kết thúc lượt và vì sao điều đó quan trọng khi còn thăm dò chưa rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước, ô đọc và ô sửa, việc chọn trước khi cập nhật khớp listing và lượt chạy tay, nhưng việc chính sách đổi ngay trong lượt (ở $t=1$) và ô bị trừ trong $\delta_1$ còn phải đoán. |
| Mạch dẫn dắt | 8,5 | Mốc 8: đúng trình tự NT-RL-14 và mỗi trang đẩy câu hỏi thêm một bước, còn chỗ chuyển `3-06 → 3-07` thiếu lý do (bước ½ hội tụ rồi lại "không thỏa") và bước nhảy ε từ ½ sang ⅔ ở `3-09`. |
| Trực quan hóa | 8,5 | Mốc 8: hình `3-01`, `3-02`, `3-06`, `3-09` mang ý chính, nhưng sự đổi của bảng và chính sách trong lượt chạy tay `3-05` chưa được vẽ, và định lý `3-08` không có điểm neo trên hình. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mục tiêu Sarsa có đủ nhãn số hạng và dòng thay số, nhưng ở `3-09` cụm "giá trị của tâm $\pi_{\mathrm{ch}}$" dễ đọc sai, số $\tfrac14$ tô màu γ chưa có nghĩa đúng, và $v$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Định lý 06.18 đã có dòng ý tưởng chứng minh và điểm dừng đã có lý do, nhưng định lý chưa có trực giác trên ví dụ, "mục tiêu tối ưu" chưa có nghĩa, và mâu thuẫn bề ngoài về bước ½ chưa được giải. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng đổi của listing gắn với một tính chất đã nêu (chọn trước theo `3-03`, kết thúc và điểm cắt theo `3-06`, bộ đếm theo cặp theo `3-07`, bảng hiện tại theo câu cải thiện), còn chú thích "không bỏ lượt bị cắt" ở dòng 2.5 chỉ là tinh chỉnh. |
