# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 26 trang (L06-4-00, L06-4-17, L06-4-02, L06-4-03, L06-4-04, L06-4-11, L06-4-01, L06-4-05, L06-3-05, L06-4-07, L06-4-08, L06-4-06, L06-2-13, L06-3-11, L06-4-09, L06-3-08, L06-4-10, L06-4-12, L06-3-10, L06-4-13, L06-4-14, L06-3-04, L06-4-15, L06-2-09, L06-3-09, L06-4-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét storyboard mạch 4 "Q-learning: học khác chính sách" (Bài 06), bản sau chỉnh sửa

Phạm vi đọc: `storyboard-mach.md` (18 trang, `L06-4-00`–`L06-4-17`), `storyboard-chung.md`, `ghi-chu.md` §3.3, §4.1–§4.4 và Bài tập 06.6, `nhan-xet-truoc.md`. Mình đã tính lại các số chính: bảy hàng chạy tay của hai thuật toán; hệ Bellman của tâm $\pi_{\mathrm{ch}}$ ra $(\tfrac{32}{17};-\tfrac{48}{17})$ và của tâm $\pi_1$ ra $(\tfrac{34}{19};-\tfrac{54}{19})$; bốn giá trị $q$ của mỗi tâm; các giá trị $\tfrac{73}{32}$, $\tfrac{105}{64}$, $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$. Mọi số đều khớp ghi chú.

Bản này đánh số lại so với bản được nhận xét lần trước. `L06-4-14` mới là trang Bài tập 06.11. Đề bài tổng hợp chuyển sang `L06-4-15`, hai trang lời giải sang `L06-4-16` và `L06-4-17`. Báo cáo này dùng số mới.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và mô tả hình.*

### 1.1 Ý đồ của mạch

Ở mạch trước, Sarsa với ε = 2/3 giữ cố định dừng ở một bảng chọn chậm ở Mát. Theo giá trị tối ưu thì lái nhanh mới đúng (`L06-4-01`, hình hai cặp thanh). Lý do là Sarsa đánh giá chính sách đang thăm dò, không đánh giá chính sách tham lam. Mạch này tách hai vai của chính sách: chính sách hành vi sinh dữ liệu, còn chính sách đích là chính sách mà mục tiêu cập nhật đánh giá. Khi lấy đích là chính sách tham lam, bảng học thẳng được $q_*$ trong khi xe vẫn thăm dò. Mạch đi theo thứ tự: giới hạn của Sarsa → hai vai → mục tiêu cực đại → thuật toán và chạy tay cạnh Sarsa → định lý hội tụ → cái giá phải trả trong lúc học → ba cách đọc hàng kế tiếp → so sánh → bài tập.

**Không rút ra được từ trang chiếu (`L06-4-01`):**
- Vì sao chính sách cần đánh giá đúng lại là chính sách tham lam. Ý "sau khi học, xe chạy tham lam, tắt thăm dò" chỉ hiện ở ô "tắt thăm dò" trên hình của `L06-4-10`, chín trang sau.
- Vì sao không giảm ε dần để Sarsa hội tụ theo GLIE, như bảng `L06-4-12` vẫn ghi. Mặt trang không nói vì sao người ta hay giữ ε cố định.

### 1.2 Các phương pháp

**Q-learning (`L06-4-04`–`L06-4-09`).**
- *Ý tưởng:* xe vẫn thăm dò, nhưng khi cập nhật thì đọc ô lớn nhất của hàng trạng thái kế tiếp, như thể từ đó trở đi xe chọn tham lam.
- *Các bước:*
  1. Xe ở một trạng thái và chọn hành động theo chính sách hành vi, có thể là một bước thăm dò.
  2. Xe nhận thưởng và thấy trạng thái mới.
  3. Nếu trạng thái mới là kết thúc, mục tiêu chỉ là phần thưởng.
  4. Nếu chưa kết thúc, mình tìm ô lớn nhất của hàng trạng thái mới, lấy một nửa (chiết khấu) rồi cộng với phần thưởng.
  5. Ô vừa đi được kéo về phía mục tiêu một nửa khoảng cách.
  6. Xong mới chọn hành động tiếp theo.
  7. Lượt bị cắt thì vẫn cộng phần tương lai (`L06-4-08`).
- *Vì sao nó giải được vấn đề:* phương trình Bellman tối ưu cũng lấy cực đại ở trạng thái kế tiếp. Dòng "Trực quan." ở `L06-4-05` nói rằng khi bảng đúng bằng $q_*$ thì mục tiêu có kỳ vọng $q_*$ với mọi hành vi. Nên bảng có thể đứng yên ở $q_*$ dù xe vẫn thăm dò.
- *Khác Sarsa ở đâu:* hình `two-reads-deck.svg` cho thấy rõ. Cùng một hàng Nóng (chậm 3/4, nhanh 0): Sarsa đọc ô "nhanh" vì hành vi vừa chọn nhanh, còn Q-learning đọc ô lớn nhất 3/4. Ngoài ra Q-learning không cần biết hành động kế tiếp trước khi cập nhật.

**Không rút ra được từ trang chiếu:**
- `L06-4-03`: trang này vừa nói lấy trung bình lợi tức của các lượt chọn đều thì không đánh giá được $\pi_1$, "vì dữ liệu do chính sách khác sinh ra". Thế mà Q-learning cũng dùng dữ liệu của một chính sách khác đích mà lại đúng. Lời giải cho mâu thuẫn này chỉ có ở câu nối của `L06-4-08` (phân phối của mẫu chuyển không phụ thuộc hành vi), trên một trang cài đặt, năm trang sau và không có chữ "nên".
- `L06-4-04`: từ phương trình Bellman tối ưu (kỳ vọng, $q_*$) sang mục tiêu (một mẫu, bảng $Q$) có hai phép thay. Trên trang không có chữ hay mũi tên nào nói hai phép thay đó.
- `L06-4-05`: số 1 trong $1+\tfrac12(\tfrac{19}8-1)$ là giá trị cũ của ô (Mát, nhanh). Hình ở `L06-4-04` không vẽ ô này. Số ½ thứ hai là bước học hay chiết khấu thì không có nhãn: chỉ khác màu, và $\alpha$ chỉ được nêu tên ở câu nối `L06-4-07`.
- `L06-4-07`: các số $\tfrac74$ và $-\tfrac12$ trong cột Sarsa không có đường tính trên trang. Mình không thấy bảng riêng của Sarsa, cũng không thấy hành động kế tiếp mà Sarsa đọc.

**Sarsa kỳ vọng (`L06-4-11`).**
- *Ý tưởng:* thay vì đọc ô của một hành động rút được, lấy trung bình cả hàng kế tiếp theo xác suất của chính sách ε-tham lam.
- *Các bước:* mình nhân mỗi ô ở Nóng với xác suất của nó (3/4 cho chậm, 1/4 cho nhanh), cộng lại, chiết khấu, cộng phần thưởng, rồi kéo ô cũ về phía mục tiêu.
- *Quan hệ với hai thuật toán kia:* cùng một công thức. Dồn hết xác suất vào ô lớn nhất thì ra Q-learning. Rút một hành động thì ra Sarsa.

**Không rút ra được từ trang chiếu (`L06-4-11`):**
- Vì sao xác suất là (3/4; 1/4): mình phải tự nhớ ε = ½ từ câu nối của `L06-4-07` và tự xác định tâm ở Nóng là chậm.
- Sarsa kỳ vọng hơn Sarsa ở chỗ nào: cùng kỳ vọng, bớt nhiễu do rút hành động. Dòng "Sarsa lấy một mẫu; Sarsa kỳ vọng lấy trung bình" chỉ tả, không nói lợi ích.

**Hội tụ và thành tích (`L06-4-09`, `L06-4-10`, `L06-4-15`–`L06-4-17`).** Q-learning hội tụ về $q_*$ nếu mọi cặp được cập nhật vô hạn lần và bước học thỏa Robbins–Monro theo cặp, với hành vi tùy ý. Cái giá: hành vi của Q-learning lái nhanh ở Mát thường hơn nên tới Nóng thường hơn, mà ở Nóng vẫn có xác suất 1/3 lái nhanh và nhận −10. Tắt thăm dò thì Q-learning thu 7/2, Sarsa thu 2. Với ε = ½ thì hai bên cùng chọn nhanh.

**Không rút ra được từ trang chiếu:**
- `L06-4-09` sang `L06-4-12`: tên "độ phủ" xuất hiện ở bảng so sánh (`L06-4-12`) và lời giải (`L06-4-17`) nhưng trang định lý không gọi tên điều kiện này. Ý "ε cố định vẫn đủ, không cần GLIE" (điểm tương phản với Sarsa) không có trên trang định lý.
- `L06-4-10`: vì sao ở cùng ε, hành vi của Sarsa *luôn* thu không ít hơn hành vi của Q-learning. Hình cho thấy rủi ro, nhưng Q-learning cũng được +2 thường hơn. Mình không tự kết luận được phần nào thắng.
- `L06-4-16`: chuẩn "dừng / không dừng" là tham lam theo $q$ có cho lại đúng tâm không. Chuẩn này không được viết ra. Mình phải tự so $\tfrac{36}{19}>\tfrac{33}{19}$.
- `L06-4-17`: vì sao giá trị hành vi của Q-learning là $\tfrac{34}{19}$ của câu (b). Còn thiếu mắt xích "tham lam theo $q_*$ là $\pi_1$, nên hành vi có tâm $\pi_1$".
- `L06-4-07` sang `L06-4-10`: sau hai lượt, Q-learning cho $\pi_1$ còn Sarsa cho $\pi_{\mathrm{ch}}$. Mình dễ tưởng đây là bằng chứng cho giới hạn ở `L06-4-01`. Không có trang nào nói hai lượt với bước học hằng chưa phải điểm dừng, và lượt chạy dùng ε = ½ chứ không phải 2/3.

### 1.3 Các công thức chính

- **Bellman tối ưu (`L06-4-04`):** thưởng một bước cộng với chiết khấu của giá trị tốt nhất ở trạng thái kế tiếp, lấy trung bình theo các kết quả môi trường có thể trả về. Kết quả là giá trị tối ưu của cặp. *Không rút ra được từ trang chiếu:* phép cực đại của $q_*$ ứng với phép cực đại của hàng $Q$ trên hình, còn kỳ vọng ứng với một chuyển quan sát được.
- **Mục tiêu Q-learning (`L06-4-05`):** (1) thưởng vừa nhận; (2) giá trị kế tiếp theo chính sách tham lam, tức ô lớn nhất của hàng kế tiếp nhân γ. Thay số: $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$; ô (Mát, nhanh) từ 1 lên $\tfrac{27}{16}$. *Không rút ra được từ trang chiếu:* hai số ½ đóng hai vai khác nhau; số 1 là giá trị cũ của ô.
- **Khung ba mục tiêu (`L06-4-11`):** (1) xác suất chọn từng hành động ở trạng thái kế tiếp. Lấy tổng có trọng số của hàng thì ra giá trị kế tiếp. Thay số $\tfrac{73}{32}$, $\tfrac{105}{64}$ làm lại được. *Không rút ra được từ trang chiếu:* (1) là xác suất của *chính sách đích*. Chú giải chỉ ghi "ε-tham lam / tham lam", không nối với khái niệm đích của `L06-4-02`.
- **Định lý (`L06-4-09`):** bảng → $q_*$ hầu chắc chắn. Ý tưởng: mục tiêu là một mẫu của toán tử Bellman tối ưu, mà toán tử này co. Phần "co làm gì" (sai số cực đại giảm theo một hệ số) không có trên trang.
- **Hệ Bellman của bài tổng hợp (`L06-4-16`):** 2/3 và 1/3 là xác suất chọn; 1/4 là γ nhân xác suất chuyển; trong ngoặc là thưởng cộng giá trị tương lai. Từ $v$ sang $q$ có dòng mẫu cho $q(\mathrm M,\mathrm{ch})$. Phần này làm lại được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Mở `L06-4-04` bằng tình huống Nóng ở lượt 1 | Đã làm, tốt | Câu nối và hình `two-reads-deck.svg` dùng cùng một hàng Nóng, cô lập đúng một khác biệt. Đây là bước tiến lớn nhất của bản này. |
| `L06-4-05` dùng lại chuyển lượt 1, $t=2$ | Đã làm, tốt | Đường tính liền từ `L06-4-04`. Phép tính $\tfrac{59}{32}$ chuyển về đúng hàng của `L06-4-07`. |
| Hình hai cách đọc | Đã làm, còn tinh chỉnh | Nhãn "đích chọn chậm" mơ hồ, vì với Sarsa thì đích cũng là $\pi_\varepsilon$. Không ghi hai bảng còn trùng nhau tới đây. Thiếu ô cũ (Mát, nhanh) = 1. |
| Hai phép thay (mẫu thay kỳ vọng, bảng thay $q_*$) lên mặt trang | **Chưa làm** (đưa vào ghi chú diễn giả) | Vì thế còn mục "không rút ra được" ở `L06-4-04`. |
| Thay cụm "trọng số sửa" | Đã làm | Câu "Phân phối của mẫu chuyển … không phụ thuộc hành vi" đúng, nhưng đặt ở trang cài đặt `L06-4-08`, xa chỗ cần (`L06-4-03`, `L06-4-05`). |
| Ghi đủ tham số ở `L06-4-07`, ghi "sau hai lượt" | Đã làm, tốt | |
| Đối chiếu bước học hằng với Robbins–Monro | **Chưa làm** | Khoảng cách giữa kết quả sau hai lượt, điểm dừng và giới hạn hội tụ vẫn chưa được nói trên mặt trang. |
| Câu mở có điều kiện ở `L06-4-10` | Đã làm | |
| Hình rủi ro ở `L06-4-10` | Đã làm, tốt | Xác suất ($\tfrac13$ so với $\tfrac23$ ở Mát; nhánh chung Nóng → Quá nhiệt) đúng như Ví dụ 06.15. |
| Khóa thành tích có điều kiện; dòng ε = ½ | Đã làm | Câu khóa mới theo đúng Nhận xét 06.25, tốt hơn phương án mình đề xuất lần trước. |
| Đường tính Sarsa kỳ vọng, hình trọng số | Đã làm, tốt | Còn thiếu nguồn của (3/4; 1/4) và tính chất "cùng kỳ vọng, bớt nhiễu". |
| Đổi tên `L06-4-11` và nối lý do quay lại | Làm một phần | Tên đã đổi. Câu nối "Cùng bảng trước bước $t=2$ của lượt 1" nói *ở đâu*, chưa nói *vì sao*. |
| Bài tổng hợp: hình mô hình, chú giải hệ số, dòng $v\to q$, $v$ của câu (b) | Đã làm, tốt | |
| Câu "chính sách của câu (b) là hành vi của Q-learning tại điểm dừng" | Làm một phần | Chỉ còn nhãn ô "câu (b)", thiếu mắt xích "tham lam theo $q_*$ là $\pi_1$". |
| Ví dụ học khác chính sách và liên hệ DQN cho khung khái niệm | Làm một phần | Ví dụ dương được dời sang `L06-4-04` (chấp nhận được). Liên hệ thực tế chỉ ở ghi chú diễn giả. |
| Khung khái niệm thu gọn cho Sarsa kỳ vọng | Không làm (ghi là khái niệm phụ) | Xem mục 6. |
| "Chưa có định lý" thay "câu hỏi mở" | Đã làm | |
| Làm rõ tác dụng của phép co | Chưa làm | |
| Mật độ chữ (`L06-4-09` ≤ 50, `L06-4-13` ≤ 40, đề bài tổng hợp ≤ 80, nhãn "Phi ví dụ:") | Đã làm | Tách lời giải thành hai trang, bỏ nhãn ngoài danh sách. |

Tóm lại: các đề xuất ưu tiên 1 về hình và chuyển chung đã làm tốt. Ba chỗ còn lại đều thuộc một mạch ý: *vì sao dữ liệu của hành vi dùng được cho đích tham lam*, và *kết quả hữu hạn khác điểm dừng, khác giới hạn hội tụ*.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

Các mạch 1–3 chỉ kiểm được theo bảng ánh xạ ở `storyboard-chung.md` §1.5; mạch 4 kiểm từng trang.

| Bước | Trang | Kết quả |
|---|---|---|
| 1 Bài toán | `L06-1-05` | Đạt theo bản đồ (tìm $\pi_*$ khi không biết $p$). Hai giới hạn của Bài 05 nằm ở cột đầu vào và `L06-1-07` (`v-needs-p-deck.svg`). Khi dựng cần kiểm câu "dự đoán chỉ đánh giá chính sách cố định" có trên mặt trang. |
| 2 Ví dụ | `L06-1-06`–`L06-1-09` | Đạt: xe đua, γ = ½, hai lượt, mốc tham lam bị kẹt. |
| 3 Ứng dụng có nguồn | `L06-1-10` | Vị trí đúng. Nguồn mới xác nhận ở ghi chú diễn giả, nên kiểm khi dựng. |
| 4 Tính chất | `L06-2-01`–`L06-2-09` | Đạt: cần $q$ thay $v$, phải thăm dò, cải thiện trong lớp ε-mềm, tham lam = ε-tham lam với ε = 0. |
| 5 Ý tưởng + một cập nhật | `L06-2-10`, `L06-2-11`; `L06-3-02`; `L06-4-04` | Đạt. |
| 6 Listing → chạy tay | `L06-2-12`→`13`; `L06-3-04`→`05`; `L06-4-06`→`07` | Đạt: dòng đổi được tô, chạy tay hiện dần. |
| 7 Cài đặt | `L06-2-15`, `L06-3-06`, `L06-4-08` | Đạt, không mã. |
| 8 Đánh giá | `L06-2-16`–`19`; `L06-3-07`–`10`; `L06-4-09`–`12` | Đạt về thành phần: GLIE, điểm dừng với ε cố định, không định lý với GLIE, chệch–phương sai, chi phí. |
| 9 Cải tiến | `L06-3-01`, `L06-4-01` | Đạt: mỗi cải tiến mở bằng một giới hạn có số. |
| 10 Câu hỏi, bài tập | `L06-4-13`; `L06-4-14`; `L06-4-15`–`L06-4-17` | Đạt: bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. |

**Điểm trừ "Mạch dẫn dắt":**

1. **`L06-4-10` → `L06-4-11`.** Trang trước bàn điểm dừng với ε = 2/3; trang sau quay về một cập nhật với ε = ½ và giới thiệu một thuật toán mới (Sarsa kỳ vọng) giữa khối đánh giá. Câu nối nói chỗ quay về mà không nói lý do. *Sửa (cùng vị trí trang):* thay câu nối bằng "Ba thuật toán cùng cập nhật $Q\leftarrow Q+\alpha(Y-Q)$, chỉ khác mục tiêu; xét lại bước $t=2$ của lượt 1, ε = ½." Câu này cũng đưa lên mặt trang khung cập nhật chung mà `storyboard-chung.md` §1.4 và §2 (liên kết 4 → 5) nói là có ở `L06-4-11`, nhưng mục "Mặt trang" hiện không có. Câu mới dài hơn khoảng 11 âm tiết. Để giữ trần 40, bỏ vế "Sarsa rút một mẫu" ở chú giải vì dòng "Trực quan." đã nói ý này; đo lại sau khi sửa.
2. **`L06-4-03` → … → `L06-4-08`.** Phi ví dụ ở `L06-4-03` gợi ý "dữ liệu của chính sách khác thì không dùng được". Câu gỡ (phân phối chuyển không phụ thuộc hành vi) đến muộn năm trang, trên trang cài đặt. *Sửa:* xem mục 4.1.
3. **`L06-4-07` → `L06-4-09`/`L06-4-10`.** Không có cầu nối giữa kết quả sau hai lượt và điểm dừng hay giới hạn hội tụ. *Sửa:* xem mục 4.3.

---

## 4. Góp ý ưu tiên

### 4.1 Gỡ mâu thuẫn "dữ liệu của chính sách khác" (`L06-4-02`, `L06-4-03`, `L06-4-05`, `L06-4-08`)

*Tiêu chí:* Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.

- **`L06-4-02`, mục 3.** "Học khác chính sách (off-policy): $b\ne\pi$ được phép." bỏ mất nghĩa chính của Định nghĩa 06.20: *ước lượng giá trị của π từ dữ liệu do b sinh*. Thiếu vế này thì phi ví dụ ở `L06-4-03` không vi phạm thuộc tính nào đã nêu trên trang. *Sửa, giữ ≤ 4 ký hiệu nội dòng:* "Học khác chính sách (off-policy): đánh giá chính sách đích từ dữ liệu của chính sách hành vi; hai chính sách có thể khác nhau." Mục 2 nên ghi "mục tiêu cập nhật" thay "mục tiêu" để không lẫn với nghĩa "đích đến". Trang đang ở trần 40, cần rút mục 1 thành "Chính sách hành vi (behavior policy) $b$ chọn hành động." rồi đo lại.
- **`L06-4-03`, phi ví dụ.** Thay vế "vì dữ liệu do chính sách khác sinh ra" bằng "vì lợi tức cả lượt chứa mọi hành động của chính sách chọn đều". Thuộc tính bị vi phạm khi đó là *ước lượng giá trị của π*, không phải *b ≠ π*. Câu mới dọn đường cho mục tiêu một bước.
- **`L06-4-05`, dòng "Trực quan."** Đổi thành "Mục tiêu chỉ dùng một chuyển, mà phân phối của chuyển khi biết cặp không phụ thuộc hành vi; khi $\tD Q=\tD{q_*}$, mục tiêu có kỳ vọng $\tD{q_*}$." Độ dài tăng khoảng 10 âm tiết, trang lên khoảng 40. Có thể bù bằng cách đưa nhãn "mẫu thay kỳ vọng", "bảng thay $q_*$" vào hình ở `L06-4-04` (xem 4.2).
- **`L06-4-08`.** Khi câu nối hiện tại đã lên `L06-4-05`, thay nó bằng một điểm cài đặt có liên hệ thực tế: "Vì mục tiêu chỉ cần một chuyển, các chuyển cũ đã lưu vẫn dùng được; DQN học như vậy (Sutton và Barto 2018)." Cách này đưa liên hệ thực tế của khung khái niệm lên mặt trang mà không thêm trang. Nên đưa thêm câu "Chính sách học được được đánh giá bằng chính sách tham lam, tắt thăm dò." từ ghi chú diễn giả lên mặt trang, vì `L06-4-10` dựa vào ý này. Cần rút "Cực đại lấy trên các hành động hợp lệ" thành "Cực đại chỉ trên hành động hợp lệ." để giữ trần 40.

### 4.2 Hình `two-reads-deck.svg` và trang mục tiêu (`L06-4-04`, `L06-4-05`)

*Tiêu chí:* Liên kết ví dụ–toán, Trực quan hóa.

- Nhãn mũi tên nét liền đổi thành "đích tham lam: chậm" (5 âm tiết). Nhãn nét đứt giữ "hành vi chọn nhanh".
- Thêm một nhãn nhỏ cạnh hàng Nóng: "hai bảng còn trùng" (4 âm tiết). Tới $t=2$, bảng Sarsa và bảng Q-learning bằng nhau, nên dùng một hàng là đúng; sinh viên cần biết điều đó.
- Thêm ô "Mát, nhanh: 1" ở bên trái hình, ghi nhãn "ô cũ", để số 1 ở `L06-4-05` có nguồn.
- Nối hai đường nét chấm từ công thức "Nhắc lại:" xuống hình. Từ $\max_{a'}q_*(S_{t+1},a')$ tới hàng Nóng, nhãn "bảng thay $q_*$". Từ $\mathbb E[\cdot]$ tới mũi tên Mát → Nóng, nhãn "một mẫu thay kỳ vọng". Hai nhãn ≤ 5 âm tiết nên không tính vào số đếm.
- Ở cột phải, thêm giá trị mới cạnh mỗi mục tiêu: Sarsa $\tfrac32$, Q-learning $\tfrac{27}{16}$, như Ví dụ 06.13.
- **`L06-4-05`:** ghi nhãn bước học trong dòng thay số, $\leftarrow 1+\underbrace{\tfrac12}_{\alpha}\bigl(\tfrac{19}8-1\bigr)$. Màu không được là kênh duy nhất (§1.6 của phần chung), và hai số ½ ở đây đóng hai vai khác nhau.
- **`L06-4-04`:** câu "Tương tự Sarsa, khác ở: đọc cực đại của hàng kế tiếp." còn là cụm thiếu chủ ngữ. Sửa thành "Q-learning tương tự Sarsa, chỉ khác ở chỗ đọc ô lớn nhất của hàng kế tiếp thay cho ô của hành động kế tiếp."

### 4.3 Tách kết quả sau hai lượt, điểm dừng và hội tụ (`L06-4-07`, `L06-4-09`)

*Tiêu chí:* Ý đồ của mạch, Cân bằng trực giác–chứng minh. Đây là chỗ dễ hiểu sai nhất còn lại: sinh viên dễ đọc hai bảng cuối của `L06-4-07` thành "Q-learning tốt hơn Sarsa", trái với yêu cầu không khẳng định khi thiếu điều kiện.

- **`L06-4-07`**, sau hai bảng kết quả (hiện dần 8), thêm một dòng: "Hai bảng sau hai lượt, bước học hằng: chưa là điểm dừng, cũng chưa là giới hạn của định lý." Trang đang đo 30, còn chỗ tới 40.
- **`L06-4-07`, cột Sarsa:** viết thành biểu thức như cột Q-learning, ví dụ hàng (2, 0) là $1+\tfrac12\cdot\tfrac32=\tfrac74$, hàng (2, 1) là $2+\tfrac12\cdot(-5)=-\tfrac12$. Đặt cạnh $\max(0;\tfrac{27}{16})$ của Q-learning, sinh viên thấy cùng lúc hai việc: Sarsa đọc một ô, Q-learning đọc cực đại, và hai bảng đã tách nhau. Số trong ô bảng không tính vào số đếm.
- **`L06-4-09`:** gọi tên độ phủ và đưa câu tương phản với Sarsa lên trang. Đề xuất: "**Giả thiết:** giả thiết nền; độ phủ: mọi cặp được cập nhật vô hạn lần, hầu chắc chắn; bước học Robbins–Monro theo cặp. Không cần GLIE: hành vi giữ ε cố định vẫn đủ." Bỏ "thỏa" và "Hành vi tùy ý" để bù chữ; đo lại với trần 50. Như vậy "độ phủ" được giải thích ở lần đầu trên mặt trang, trước khi `L06-4-12` và `L06-4-17` dùng tên này.
- **`L06-4-09`, "Ý tưởng chứng minh":** "một phép co" là cụm cụt. Sửa: "mỗi mục tiêu là một mẫu của toán tử Bellman tối ưu; toán tử này co, nên sai số cực đại của bảng giảm dần."

### 4.4 Lý do của cái giá khi học (`L06-4-10`)

*Tiêu chí:* Cân bằng trực giác–chứng minh.

Hình rủi ro cho trực giác tốt. Nhưng kết quả "ở cùng ε, hành vi của Sarsa thu không ít hơn" (dòng khóa ở `L06-4-00`) không có dòng lý do. Câu "tới Nóng thường hơn, nên chịu phạt nhiều hơn" không đủ, vì hành vi của Q-learning cũng được +2 thường hơn. *Sửa:* thay câu nối bằng "Ở hai điểm dừng với ε = 2/3, hành vi của Sarsa là chính sách ε-mềm tốt nhất." Câu này nhắc lại kết quả của mạch 2 và mạch 3, không phải khái niệm mới. Giữ câu rủi ro làm phần trực giác. Trang tăng khoảng 6 âm tiết, lên khoảng 40; nếu vượt, rút dòng ε = ½ thành "Với ε = ½, cả hai chọn nhanh ở Mát."

### 4.5 Ba cách đọc hàng kế tiếp (`L06-4-11`)

*Tiêu chí:* Liên kết ví dụ–toán, quan hệ tổng quát–riêng.

- Chú giải (1) nên mở đầu bằng "xác suất của chính sách đích ở trạng thái kế tiếp", đúng như bảng công thức trung tâm ở §1.7 của phần chung. Thiếu cụm này thì khung ba mục tiêu không nối được với khái niệm hành vi và đích.
- Ghi quan hệ riêng: "tham lam (ε = 0): Q-learning". Đây đúng là quan hệ tổng quát–riêng mà tác giả yêu cầu nói rõ.
- Ghi nguồn của xác suất trên hình: nhãn "ε = ½, tâm chậm" (≤ 5 âm tiết) cạnh cặp (3/4; 1/4).
- "Sarsa rút một mẫu" là cụm cụt; nên bỏ, vì dòng "Trực quan." đã nói ý này. Dòng "Trực quan." nên thêm tính chất: "Sarsa lấy một mẫu của tổng này; Sarsa kỳ vọng tính đủ tổng: cùng kỳ vọng, bớt nhiễu do rút hành động."

### 4.6 Lời giải bài tổng hợp (`L06-4-15`–`L06-4-17`)

*Tiêu chí:* Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.

- **`L06-4-15`:** "q của tâm $\pi_{\mathrm{ch}}$" dùng sai thuật ngữ. Tâm là một chính sách tham lam; $q$ ở đây là của chính sách ε-tham lam có tâm đó. Sửa (a) thành "Chứng tỏ $q$ của chính sách tâm $\pi_{\mathrm{ch}}$ là điểm dừng của Sarsa." Bỏ "một" để bù chữ; sửa (b) tương tự. Câu (c) nên giữ vế "chính sách tham lam theo bảng đó là gì" như Bài tập 06.6 của ghi chú, vì câu (d) cần vế này.
- **`L06-4-16`, cột cuối:** đổi tiêu đề thành "Tham lam theo $q$ ở Mát", với hai ô "chậm, đúng tâm: dừng" và "chậm, khác tâm $\pi_1$: không dừng". Như vậy chuẩn kiểm điểm dừng nằm ngay trên bảng.
- **`L06-4-17`, câu (c):** "(c) Mọi cặp được thử vô hạn lần (ε > 0, Nóng tới được từ Mát): bảng về $q_*$, tham lam là $\pi_1$." Trong bảng, thay "câu (a)", "câu (b)" bằng "tâm $\pi_{\mathrm{ch}}$", "tâm $\pi_1$". Khi đó mắt xích "hành vi của Q-learning ε-tham lam theo $q_*$, có tâm $\pi_1$, nên thu $\tfrac{34}{19}$" đọc được trên trang. Đo lại với trần 40.

### 4.7 Các chỗ nhỏ khác

- **`L06-4-01`:** thêm vế lý do: "Sau khi học, xe chạy theo chính sách tham lam, nên cần một mục tiêu đánh giá chính sách đó từ dữ liệu của chính sách thăm dò." Trang lên khoảng 38 âm tiết.
- **`L06-4-06`:** câu nối nên có lý do: "Mục tiêu không cần hành động kế tiếp, nên Q-learning chọn nó sau khi cập nhật." Thêm chú thích "▷ đích tham lam" ở dòng 2 của `MỤC-TIÊU-Q-LEARNING` (chữ trong `<pre>` không tính). Như vậy dòng $b$ và dòng $\pi$ đều được đánh dấu trên listing.
- **`L06-4-13`:**
  - "đổi hành động kế tiếp ở Nóng" chưa có bối cảnh: đổi từ gì sang gì, sau chuyển nào. Đề xuất đặt dữ liệu vào một công thức hiển thị ở đề (không tính âm tiết): $(\mathrm M,\mathrm{nh},\tA2,\mathrm N),\ A_{t+1}:\mathrm{nh}\to\mathrm{ch}$. Trang khi đó vẫn đủ hai công thức hiển thị.
  - "C sai: đảo vai" là cụm cụt. Sửa: "A sai: mục tiêu Sarsa đọc ô của hành động kế tiếp. C, D sai: mục tiêu Q-learning chỉ đọc ô lớn nhất của hàng Nóng."
- **Nhãn:** danh sách nhãn được phép có "Ví dụ." và "Ý tưởng chứng minh." (dấu chấm). Storyboard dùng "**Ví dụ:**" ở `L06-4-03` và "**Ý tưởng chứng minh:**" ở `L06-4-09`; nên đổi về dấu chấm.
- **`L06-4-12`:** ô Monte Carlo ở hàng "Hội tụ về $q_*$" nên ghi "chưa có định lý tổng quát, kể cả với GLIE", cho khớp ranh giới đã nêu.
- **`L06-4-14`:** "cùng bảng đầu" nên đổi thành "cùng bảng khởi tạo".

---

## 5. Kiểm yêu cầu của tác giả và ranh giới với Bài 02–05

- **Trang tiêu đề mạch (`L06-4-00`):** năm khóa là kiến thức thu được. Khóa thành tích có điều kiện "ε cố định", đúng Nhận xét 06.25. Không có huy hiệu số hay dải sơ đồ. Đạt.
- **Khung khái niệm, hành vi và đích:**
  - Định nghĩa và quan hệ $b=\pi$ có trên trang; chỉ thiếu vế nghĩa (4.1).
  - Ví dụ: hai ví dụ học theo chính sách ở `L06-4-03`, ví dụ học khác chính sách ở `L06-4-04`.
  - Phi ví dụ: có, nhưng chỉ vi phạm đúng một thuộc tính khi định nghĩa có đủ vế.
  - Tính chất (phân phối chuyển): có, nhưng đặt ở `L06-4-08`.
  - Liên hệ thực tế: chỉ ở ghi chú diễn giả. Sửa ở 4.1.
- **Quan hệ tổng quát–riêng:** $b=\pi$ có ở `L06-4-02`. "Q-learning là trường hợp π tham lam" có ở `L06-4-11`, nên thêm "(ε = 0)" (4.5).
- **Câu đủ nghĩa:** còn bốn cụm cần sửa: `L06-4-02` mục 3, `L06-4-04` "khác ở:", `L06-4-09` "một phép co", `L06-4-13` "đảo vai".
- **Mọi tên được giải thích ở lần dùng đầu:** "độ phủ" dùng ở `L06-4-12` và `L06-4-17` mà trang định lý chưa gọi tên (4.3). "Bộ bốn" ở tiêu đề cột `L06-4-07` tự rõ nhờ các ô bên dưới.
- **Giả thiết hội tụ:** giả thiết của Q-learning đúng Định lý 06.24 (giả thiết nền, mọi cặp được cập nhật vô hạn lần hầu chắc chắn, Robbins–Monro theo cặp). Sarsa ở `L06-4-12` ghi "GLIE, Robbins–Monro theo cặp", khớp Định lý 06.18. Monte Carlo ghi "chưa có định lý". Đạt.
- **Không khẳng định "Q-learning tốt hơn" khi thiếu điều kiện:** các trang đánh giá đạt. Còn rủi ro ở hai bảng cuối của `L06-4-07` (4.3).
- **Ranh giới:** chỉ nhắc lại phương trình Bellman tối ưu (dòng "Nhắc lại:") và toán tử Bellman tối ưu. Không định nghĩa lại $q_\pi$, $q_*$, bước học hay TD(0). Đạt.
- **Mã nội bộ:** mặt trang không có mã nội bộ. Tên SARSA và Q-LEARNING ở `L06-4-14` là tên listing đã in trên trang, không phải mã nội bộ.

---

## 6. Câu hỏi cho tác giả

1. **Sarsa kỳ vọng có tính là "khái niệm mới" theo khung đầy đủ không** (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế)? Nếu có, `L06-4-11` không chứa nổi trong trần 40; deck đang ở trần 72 trang nên phải gộp hoặc bỏ một trang khác. Nếu tác giả coi đây là khái niệm phụ như storyboard ghi, mình không trừ điểm. Mục 4.5 là bản tối thiểu.
2. **`L06-4-02` có hai cặp khái niệm** (hành vi/đích và theo/khác chính sách). Quyết định đã chốt tính *một* cặp đối lập là một phần tử mới. Hai cặp trong một định nghĩa (Định nghĩa 06.20) có được coi là một phần tử mới, như "mệnh đề nhiều câu", không? Nếu không, phải tách trang, mà deck đang ở trần. Mình không trừ điểm.
3. **Hàng "hành vi khi học" ($\tfrac{32}{17}$ so với $\tfrac{34}{19}$) bị ẩn khỏi `L06-4-10`** để không lộ câu (d), theo "quyết định 6" của storyboard (quyết định này không có trong danh sách đã chốt gửi kèm). Vì thế khóa "thu không ít hơn" không có số trên trang đánh giá. Tác giả có muốn giữ cách này không? Mục 4.4 bù bằng dòng lý do "ε-mềm tốt nhất" thay cho số.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (lên 0,5): `L06-4-01` và hình `L06-4-10` cho thấy vấn đề và cái giá, nhưng lý do cần đánh giá đúng chính sách tham lam chưa có ở trang mở mạch, nên mục Kể lại còn chỗ "không rút ra được". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (lên 0,5): hình hai cách đọc cùng hàng Nóng, listing và chạy tay khớp nhau, nhưng lý do dữ liệu của hành vi dùng được cho đích tham lam còn thiếu ở `L06-4-03`–`L06-4-05`. |
| Mạch dẫn dắt | 8 | Mốc 8: đủ mười bước và vòng rút gọn, còn chỗ chuyển thiếu lý do ở `L06-4-10`→`L06-4-11` và cầu nối muộn từ `L06-4-03` tới `L06-4-08`. |
| Trực quan hóa | 8,5 | Mốc 8 (lên 0,5): hình hai cách đọc, hình rủi ro, hình trọng số và hình mô hình đều mang ý chính; hai phép thay của mục tiêu ở `L06-4-04` vẫn chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 (lên 0,5): hai công thức trung tâm có nhãn và dòng thay số; còn α không có nhãn ở `L06-4-05`, cột Sarsa của `L06-4-07` không có đường tính, và $\tfrac{34}{19}$ ở `L06-4-17` thiếu mắt xích. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có ý tưởng chứng minh, thành tích có trực giác bằng hình, nhưng kết quả "hành vi của Sarsa thu không ít hơn" thiếu dòng lý do trên `L06-4-10`. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (lên 0,5): dòng hành vi $b$, dòng mục tiêu cực đại và các trường hợp kết thúc đều có nguồn; chỗ chọn hành động sau cập nhật ở `L06-4-06` chưa gắn với tính chất "mục tiêu không cần hành động kế tiếp". |
