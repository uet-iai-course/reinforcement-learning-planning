# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 26 trang (L06-2-00, L06-2-21, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-20, L06-2-02, L06-2-16, L06-2-17, L06-2-01, L06-1-06, L06-1-08, L06-1-09, L06-2-07, L06-2-09, L06-2-08, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-18, L06-2-19, L06-3-01).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard Bài 06, mạch 2, vòng 3: Điều khiển bằng Monte Carlo với chính sách ε-tham lam

**Nhận định chung.** Bản này đã làm phần lớn đề xuất của vòng trước, và làm đúng những chỗ quan trọng nhất:
- định nghĩa "tâm" là một chính sách (L06-2-09);
- dòng "Trực quan." nói vì sao lợi tức lần ghé đầu ước lượng được $q_\pi$ (L06-2-11);
- cột $\pi_\varepsilon(A_t\mid S_t)$ và câu "bước thăm dò ở Nóng…" ở lượt 2 (L06-2-14);
- tiêu đề GLIE nêu lý do chuyển (L06-2-16);
- tiêu đề lớp ε-mềm nêu lý do (L06-2-06);
- hàng "Thời gian / Bộ nhớ" có lý do (L06-2-19);
- "tổng $w$ bằng 1" (L06-2-08).

Mười bước của NT-RL-14 vẫn đúng thứ tự. Còn ba nhóm việc:
1. **Bốn đề xuất chưa làm hoặc mới làm một nửa:** phi ví dụ và nhãn khung giữa ở L06-2-05; tiêu đề cột "sau lượt 1" ở L06-2-02; lý do của quy ước đồng hạng ở L06-2-15; câu hỏi còn là cụm cụt ở L06-2-20.
2. **Một bước lùi do lượt mật độ:** L06-2-03 mất phi ví dụ và mất câu nêu bài toán mở khái niệm ε-tham lam. Mục "Cụm khái niệm" và phần chung vẫn ghi hai thứ đó nằm trên mặt trang.
3. **Hai lý do then chốt còn là cụm cụt hoặc vắng:**
   - vì sao điểm dừng với ε cố định là chính sách ε-mềm *tốt nhất* (L06-2-18);
   - vì sao điểm dừng nằm dưới $v_*$ (L06-2-09).

Số âm tiết tôi nêu dưới đây là ước lượng. Các trang L06-2-14, L06-2-15, L06-2-16, L06-2-18, L06-2-19 đang ở 39–49 trên trần 40 hay 50, nên mỗi đề xuất thêm chữ đều kèm chỗ bớt và cần đo lại bằng `deck_lint.py`.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của mạch

Ở mạch 1 em đã thấy hai điều. Bảng $V$ của Bài 05 không chọn được hành động khi không biết $p$. Còn chọn tham lam thuần thì kẹt ở lái chậm.

Mạch này đi từ phép cải thiện theo $q_\pi$, vốn chỉ đọc một hàng của bảng (L06-2-01), tới ba công cụ:
- một bảng $Q$ theo cặp;
- chính sách ε-tham lam, để mọi hành động còn xác suất dương;
- mệnh đề "trong lớp ε-mềm, bước cải thiện không làm giảm giá trị".

Trên xe đua, lặp chính sách ε-mềm dừng ở một chính sách dưới $v_*$. Sau đó, vì tác tử không có $q_\pi$ đúng, mạch thay $q_\pi$ bằng trung bình lợi tức và được MC-ĐIỀU-KHIỂN, rồi chạy tay hai lượt. Cuối cùng mạch đánh giá thuật toán:
- với ε cố định, thuật toán dừng ở chính sách ε-mềm tốt nhất;
- muốn tới $\pi_*$ thì phải giảm thăm dò theo GLIE, nhưng với điều khiển Monte Carlo chưa có định lý hội tụ;
- mỗi lượt tốn $O(T\,m)$, phương sai lớn.

Em kể được ý đồ. Còn một chỗ phải đoán: tiêu đề L06-2-06 "chính sách cũ chỉ cần giữ sàn" chỉ có nghĩa khi em đã đọc trang sau (L06-2-07, "Giả thiết: $\pi$ là ε-mềm"). Ở chính L06-2-06, em chưa biết "chính sách cũ" là chính sách nào.

### 1.2 Các phương pháp

**a. Cải thiện tham lam theo $q_\pi$ (L06-2-01).**
- *Ý tưởng:* ở mỗi trạng thái, chọn ô lớn nhất trong hàng $q_\pi$.
- *Cách làm:* đọc hai ô của hàng, lấy ô lớn hơn, ghép các lựa chọn thành chính sách mới. Trên xe đua, chính sách mới là $\pi_{\mathrm{ch}}$, giá trị $2$; đầu cột "(tham lam theo $q$)" cho em thấy điều này.
- *Vì sao đúng:* ô lớn nhất không nhỏ hơn trung bình theo chính sách cũ, mà trung bình đó là $v_\pi$.
- *Khác trước:* không cần $p$.

Chỗ phải đoán: dấu "⇒" dựa vào định lý cải thiện chính sách của Bài 04. Trang này không gọi tên định lý; tên chỉ xuất hiện ở L06-2-08.

**b. Bảng $Q$, khai thác và thăm dò, chính sách ε-tham lam (L06-2-02 đến L06-2-05).**
- *Ý tưởng:* chia đều phần ε cho mọi hành động, dồn $1-\varepsilon$ cho các ô lớn nhất.
- *Cách làm:* tìm tập tham lam, cộng $\varepsilon/m$ cho mỗi hành động, cộng $(1-\varepsilon)/\lvert\mathcal G\rvert$ cho hành động tham lam, rồi rút một hành động.
- *Vì sao thoát chỗ kẹt:* với ε > 0, ô "nhanh" vẫn có lúc được chọn.
- *Quan hệ:* ε = 0 cho chính sách tham lam, ε = 1 cho $\pi_{\mathrm{deu}}$.

Ba chỗ em chưa kể được:
- **L06-2-02.** Nhãn $G_0$, $G_1$, $G_3$ và ô "chưa ghé" cho em đoán đây là lượt 1. Nhưng đầu cột không ghi "sau lượt 1". Em cũng chưa hiểu vì sao ô (Mát, nhanh) lấy $G_0$ chứ không lấy $G_2=-3$; phải tới L06-2-11 và L06-2-13 mới rõ. Chỗ này phải đoán.
- **L06-2-03.** Ô "nhanh: ô 0 có dữ liệu" em đọc thành "ô 0 *đã* có dữ liệu", tức ngược nghĩa. Trang cũng không nói rằng tham lam thuần không bao giờ sửa ô nhanh. Vì vậy em không thấy trên trang vì sao cần một quy tắc chọn mới: **không rút ra được từ trang chiếu** (L06-2-03).
- **L06-2-05.** Khung giữa "đồng hạng" là bảng nào: **không rút ra được từ trang chiếu** (L06-2-05). Do đó em không biết phân phối $(\tfrac12;\tfrac12)$ trên hình vòng lặp L06-2-10 đến từ đâu.

**c. Lớp ε-mềm, Mệnh đề và lặp chính sách ε-mềm (L06-2-06 đến L06-2-09).**
- *Ý tưởng chứng minh:* tách chính sách cũ thành phần chọn đều cộng $(1-\varepsilon)w$. Có $w\ge0$ và tổng $w$ bằng 1, nên trung bình theo $w$ không vượt cực đại. Em kể được.
- *Trên ví dụ:* $v(\mathrm M)$ tăng $\tfrac{24}{17}\to\tfrac{116}{57}\to\tfrac{140}{67}$. Mũi tên từ ô thắng cho thấy tâm của vòng sau, và thuật toán dừng khi tâm không đổi.

Ba chỗ em chưa kể được:
- **L06-2-09, số đúng hay số học được.** Trang không nói các số này tính từ $p$. Em chỉ biết nhờ câu nối của trang sau.
- **L06-2-09, vì sao điểm dừng nằm *dưới* $v_*$:** **không rút ra được từ trang chiếu** (L06-2-09). Cột $v(\mathrm N)$ đã bỏ, nên nguyên nhân ở Nóng (vẫn lái nhanh với xác suất $\tfrac14$, nhận $-10$) không còn trên trang.
- **L06-2-18, vì sao điểm dừng là chính sách ε-mềm *tốt nhất*:** **không rút ra được từ trang chiếu** (L06-2-18). Cụm "coi thăm dò bắt buộc là một phần môi trường" không nói coi như vậy thì được gì. "Thăm dò bắt buộc" cũng không phải tên đã học; tên đã học là "phần chọn đều".
- Dòng "Lưu ý: $\pi_1$ cho $w(\mathrm{ch})=-\tfrac12$" không nói bước nào của chứng minh hỏng. Em phải đoán (L06-2-08).

**d. MC-ĐIỀU-KHIỂN (L06-2-10 đến L06-2-15).**
- *Ý tưởng:* trong khuôn lặp chính sách tổng quát, đánh giá bằng trung bình lợi tức ở lần ghé đầu của từng cặp, cải thiện bằng ε-tham lam theo bảng mới.
- *Các bước:*
  1. Đặt bảng và các bộ đếm về 0.
  2. Sinh một lượt; ở mỗi bước, chọn ε-tham lam theo bảng $Q$, và bảng giữ nguyên trong lượt.
  3. Bỏ lượt bị cắt.
  4. Tính lợi tức từng thời điểm.
  5. Duyệt xuôi; với mỗi cặp chỉ lấy lần ghé đầu, tăng bộ đếm và kéo ô về phía lợi tức.
  6. Lượt sau chọn theo bảng mới.
- *Vì sao giải được bài toán:* khi chính sách giữ nguyên trong lượt, lợi tức lần ghé đầu có kỳ vọng $q_\pi$ (L06-2-11). Vậy trung bình thay được $q_\pi$ trong Mệnh đề, còn ε-tham lam giữ cho mọi cặp tiếp tục được thử.
- *Khác Monte Carlo của Bài 05:* ước lượng theo cặp, và chính sách đổi sau mỗi lượt.

Bốn chỗ em chưa kể được:
- **L06-2-12, bước cải thiện ở dòng nào.** Hình L06-2-10 có mũi tên "cải thiện", nhưng không chú thích nào của listing chứa chữ "cải thiện". Em phải tự suy ra rằng lượt sau gọi CHỌN-ε-THAM-LAM với $Q$ mới. Chỗ này phải đoán.
- **L06-2-11, số hạng (2) làm gì.** Chú giải chỉ gọi tên "nghịch đảo số lần cập nhật cặp". Trang không nói bước này biến ô thành trung bình mẫu của các lợi tức. Không nhớ Bài 05 thì **không rút ra được từ trang chiếu** (L06-2-11).
- **L06-2-14, $-10$ đi vào ô nào.** Câu "bước thăm dò ở Nóng nhận $-10$, kéo ô (Mát, nhanh) xuống" đúng ý. Nhưng hàng (Mát, nhanh) ghi $G_1=-3$, không phải $-10$. Đường tính $-3=2+\tfrac12(-10)$ không có trên trang, nên em phải đoán (L06-2-14).
- **L06-2-15, vì sao phải chia đều khi đồng hạng:** **không rút ra được từ trang chiếu** (L06-2-15).

**e. Lịch thăm dò GLIE (L06-2-16 đến L06-2-18).**
- *Ý tưởng:* giảm ε để xác suất dồn vào tập tham lam, nhưng đủ chậm để mọi cặp vẫn được thử vô hạn lần.
- *Ba lịch:* $1/n$ thỏa cả hai điều kiện; $\tfrac12$ cố định không tham lam trong giới hạn; $1/n^2$ có tổng hữu hạn nên chỉ thử hữu hạn lần.
- *Kết luận:* với GLIE, điều khiển Monte Carlo chưa có định lý, vì lợi tức trong một ô đến từ nhiều chính sách.

Hai chỗ em phải đoán (L06-2-17):
- bước "$\le\exp(\cdot)$" không có lý do;
- ô của lịch $1/n^2$ ghi "nhanh ở Nóng *có thể* không được thử lại", không nói vì sao là nhanh chứ không phải chậm (lý do: nó luôn nhận $-10$, nên không trở lại thành tham lam).

### 1.3 Các công thức chính

| Công thức (trang) | Kể lại được? |
|---|---|
| Cải thiện theo $q_\pi$ (L06-2-01) | Đủ: argmax, tổng theo $\pi$ bằng $v_\pi$, "⇒" cho chính sách mới không kém. |
| $\pi_\varepsilon$ (L06-2-04) | Đủ: (1) phần chọn đều, tổng ε; (2) phần khai thác chia đều trên tập tham lam; thay số $\tfrac14+\tfrac12=\tfrac34$. |
| Mệnh đề và $w$ (L06-2-07, L06-2-08) | Gần đủ: $w$ là phần xác suất cũ trên sàn chia cho $1-\varepsilon$, $w\ge0$, tổng bằng 1; còn thiếu lý do của dòng "Lưu ý:". |
| Quy tắc cập nhật Monte Carlo (L06-2-11, L06-2-14) | Chưa đủ: (1) và (3) có nghĩa và có thay số; (2) chỉ có tên, không nói nó làm gì với kết quả; hiệu $G_t-Q$ không có tên. |
| GLIE, $\pi_t(\mathcal G_{Q_t}(s)\mid s)$ (L06-2-16) | Đủ: "xác suất tập tham lam". |
| Tích của lịch $1/n$ (L06-2-17) | Thiếu lý do của "$\le\exp$". |
| $O(T\,m)$ (L06-2-19) | Đủ: mỗi bước đọc một hàng $m$ số. |

---

## 2. Đối chiếu với nhận xét trước

| Đề xuất trước (mục) | Trạng thái | Đánh giá |
|---|---|---|
| 4.1 "Tâm" là chính sách (L06-2-09) | Đã làm, tốt | "Ký hiệu: tâm là chính sách tham lam ứng với phần khai thác" khớp các ô "tâm $\pi_{\mathrm{ch}}$". Nhãn đã thuộc danh sách. |
| 4.2 Lý do điểm dừng là ε-mềm tốt nhất (L06-2-18) | Làm một nửa | Có cụm "coi thăm dò bắt buộc là một phần môi trường" nhưng thiếu vế kết quả, và dùng tên chưa học (xem §4.1). |
| 4.3 Vì sao trung bình lợi tức thay được $q_\pi$ (L06-2-11) | Đã làm, tốt | Dòng "Trực quan." đúng mắt xích. Vế "mỗi ô là trung bình" bị bỏ ở lượt mật độ, nên (2) mất vai trò (§4.3). |
| 4.4 Cột $\pi_\varepsilon$ và câu thăm dò (L06-2-14) | Đã làm, tốt | Bước thăm dò hiện ra trên bảng. Còn thiếu đường đi của $-10$ vào $G_1$ (§4.4). |
| 4.5 Lý do chuyển sang GLIE (L06-2-16) | Đã làm | Tiêu đề "Giảm thăm dò để tiến tới $\pi_*$" nối được với L06-2-09. Thứ tự đánh giá vẫn lệch (§4.8). |
| 4.6 Phi ví dụ $(0{,}4;0{,}6)$, khung "trước lượt 1", nhãn $\pi_1$ (L06-2-05, L06-2-06) | **Chưa làm** | Storyboard không ghi lý do. Khung giữa vẫn không cho biết là bảng nào. Điểm $(0;1)$ trên hình tập lồng nhau vẫn không có nhãn $\pi_1$. |
| 4.7 Nguồn gốc các số của $Q$ (L06-2-02) | Làm một nửa | Nhãn $G_0$, $G_1$, $G_3$ là cách hay. Nhưng đầu cột không có "sau lượt 1". Phi ví dụ rút thành "Bảng $V$ không phân biệt hai hành động", mất thuộc tính bị vi phạm ("một số mỗi trạng thái"). Câu "Mỗi ô của $Q$ ghi lợi tức…" ở mục Mặt trang không có ngoặc kép, còn mục Số đếm nói nó không lên chữ: người dựng deck không biết theo bên nào. |
| 4.8 Lý do "chọn đều vẫn là khai thác" (L06-2-03) | **Lùi** | Câu phi ví dụ bị chuyển hẳn sang ghi chú diễn giả. Ô "ô 0 có dữ liệu" dễ đọc ngược nghĩa. Trang không còn câu nào nêu bài toán (§4.5). |
| 4.9 Listing (L06-2-12) | Đã làm | Dòng 2.1 gọi CHỌN-ε-THAM-LAM; lịch có nghĩa ở "Đầu vào:"; có chú thích "dùng cho GLIE". Chưa có chú thích "cải thiện" và "đánh giá" (§4.2). |
| 4.10 Lý do của các quy ước cài đặt (L06-2-15) | Làm hai phần ba | Dòng 2 có hệ quả trên lượt 2, dòng 3 có hệ quả. Dòng 1 (đồng hạng) chưa có lý do. |
| 4.11 L06-2-08: tổng $w$, dòng 3, dòng "Lưu ý:" | Làm hai phần ba | Dòng "Lưu ý:" vẫn chưa nói bước nào hỏng. |
| 4.11 L06-2-17: ô của lịch $1/n^2$ | Làm một nửa | "có thể không được thử lại" yếu hơn ghi chú và không có lý do. |
| 4.12 Chi phí (L06-2-19) | Đã làm, tốt | |
| 4.13 Văn phong (L06-2-21, L06-2-10, L06-2-06, L06-2-01, L06-2-04) | Đã làm | Hộp định nghĩa L06-2-04 vẫn thiếu danh từ: "ε-tham lam theo $Q$" thay vì "chính sách ε-tham lam theo $Q$". |
| 4.13 Câu hỏi L06-2-20 | **Chưa làm** | Vẫn còn "Xác suất lái nhanh?" và "D đảo tâm". |
| 4.13 Gộp hai dòng "Thăm dò và khai thác" của mục Cụm khái niệm | **Chưa làm** | Dòng 14 còn ghi phi ví dụ nằm trên mặt trang, nay đã sai (§6). |
| 4.14 Hình tổng tích lũy ở L06-2-17 | **Chưa làm** | Không có lý do ghi lại. |
| Câu hỏi cho tác giả 1, 2 (trần ký hiệu nội dòng; liên hệ thực tế) | Chưa có trả lời | Xem §7. |

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán: tìm $\pi_*$ khi không biết $p$ | L06-1-05 | Đạt, theo phần chung. |
| 2. Ví dụ chung (xe đua, $\gamma=\tfrac12$, hai lượt); giới hạn Bài 05 để lại | L06-1-06 đến L06-1-09 | Đạt: bảng $V$ cần $p$ (L06-1-07); tham lam kẹt ở $2$ so với $\tfrac72$. Ý "dự đoán chỉ đánh giá chính sách cố định" theo phần chung nằm ở L06-1-02, L06-1-05; tôi chưa xem trang mạch 1. |
| 3. Ứng dụng có nguồn | L06-1-10 | Đạt về vị trí. Phần chung chỉ bảo đảm năm và "Nguồn" có ở ghi chú diễn giả; nên ghi tác giả và năm ngắn trên hình. |
| 4. Tính chất: cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm | L06-2-01 đến L06-2-09 | Đủ, đúng thứ tự. L06-2-03 không còn câu nêu nhu cầu thăm dò (§4.5). |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | Đạt; có câu "So với Monte Carlo của Bài 05…". |
| 6. Listing chia hàm con có tên, ngay sau là chạy tay hiện dần | L06-2-12; L06-2-13, L06-2-14 | Đạt; hai cột 12 và 10 dòng. |
| 7. Cài đặt, không mã | L06-2-15 | Đạt về vị trí; thiếu lý do của dòng đồng hạng. |
| 8. Đánh giá: điểm dừng với ε cố định, GLIE, chệch–phương sai, chi phí | L06-2-16 đến L06-2-19 | Đủ nội dung. **Điểm trừ, Mạch dẫn dắt:** yêu cầu là điểm dừng trước, rồi GLIE, rồi chi phí; deck đặt định nghĩa GLIE (L06-2-16, L06-2-17) trước trang nêu điểm dừng (L06-2-18). Tiêu đề L06-2-16 giảm bớt chỗ hẫng, nhưng thứ tự vẫn lệch (§4.8). |
| 9. Cải tiến: Sarsa, Q-learning (vòng rút gọn) | L06-3-01 đến L06-4-12 | Đạt, theo phần chung. Giới hạn nêu bằng số: chỉ đổi bảng sau bước thứ tư; dưới $\pi_{\mathrm{ch}}$ không có lượt hoàn chỉnh; Sarsa với $\varepsilon=\tfrac23$ có $(\tfrac{33}{17};\tfrac{30}{17})$. Giả thiết hội tụ đúng ghi chú. So sánh có điều kiện ($\tfrac{34}{19}<\tfrac{32}{17}$ khi học, ε nhỏ thì cùng tâm $\pi_1$). Quan hệ $b=\pi$ ở L06-4-02. |
| 10. Câu hỏi, bài tập; bài tổng hợp có lời giải cuối mạch nội dung cuối | L06-2-20, L06-2-21; L06-3-11, L06-3-12; L06-4-13, L06-4-14; L06-4-15 đến L06-4-17 | Đạt. |

**Khung khái niệm trong mạch 2:**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Bảng $Q$ ước lượng | L06-2-02 | L06-2-02 | Có, nhưng không nêu thuộc tính bị vi phạm | L06-2-01 (đọc một hàng) | Không |
| Khai thác, thăm dò | L06-2-03 | L06-2-03 | **Mất khỏi mặt trang** | Không | Không |
| ε-tham lam | L06-2-04 | L06-2-05 | Có (vi phạm sàn) | L06-2-05 (ε = 0, ε = 1), L06-2-06 | Không (DQN có ở ghi chú) |
| ε-mềm | L06-2-06 | Hình L06-2-06 | $\pi_1$ | L06-2-07 | Không |
| GLIE | L06-2-16 | L06-2-17 | Hai lịch | L06-2-18 | Không (DQN có ở ghi chú) |

---

## 4. Những điểm cần sửa (theo thứ tự ưu tiên)

### 4.1 Điểm dừng với ε cố định: vì sao dưới $v_*$, vì sao tốt nhất (L06-2-09, L06-2-18; Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán)

Nhận xét 06.8 là đích của thuật toán khi ε cố định. Hiện L06-2-09 *khẳng định* "ε-mềm tốt nhất" mà không có lý do, còn L06-2-18 có lý do nhưng là cụm cụt. Nên chia việc giữa hai trang:

- **L06-2-09: chỉ nêu chính sách dừng ở đâu trên số, và vì sao thấp hơn $v_*$.**
  - Khôi phục cột $v(\mathrm N)$: $-\tfrac{84}{17}$, $-\tfrac{32}{19}$, $-\tfrac{112}{67}$, $\tfrac52$. Số trong ô không tính; đầu cột tính 1. Sinh viên sẽ thấy khoảng thiếu lớn nhất nằm ở Nóng.
  - Đổi dòng kết luận thành: "**Kết luận:** dừng dưới $\tD{v_*}$: ở Nóng vẫn lái nhanh với xác suất $\tfrac14$, nhận $\tA{-10}$." (khoảng +4).
  - Ghi tính chất "số đúng" vào tiêu đề, vì tiêu đề không tính âm tiết: "Lặp chính sách ε-mềm trên xe đua, với giá trị đúng".
  - Tổng khoảng 37/40.
- **L06-2-18: phát biểu "tốt nhất" kèm lý do, dùng đúng tên đã học.** Ô "ε cố định":

  > nếu bảng $\tD Q$ ổn định: ε-mềm tốt nhất, vì khi gộp phần chọn đều vào môi trường, chính sách là tham lam theo giá trị của chính nó

  Ô này dài hơn khoảng 7 âm tiết. Bù lại:
  - đầu cột "Kết luận và điều kiện" thành "Kết luận" (−3);
  - ô GLIE viết gọn như §4.10.

  Tổng khoảng 50. Nếu vượt, bỏ vế "theo giá trị của chính nó" và giữ "chính sách là tham lam ở đó".

### 4.2 Listing chưa chỉ ra hai nửa của vòng lặp (L06-2-12; Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán)

Hình L06-2-10 có ba mũi tên "sinh lượt", "đánh giá", "cải thiện", nhưng listing không có chữ nào ứng với chúng. Mệnh đề 06.7 sinh ra đúng bước cải thiện, vậy mà bước đó không gắn với dòng nào. Chữ trong `<pre>` không tính, nên sửa không tốn âm tiết:
- Dòng 2.1: "▷ cải thiện: mỗi bước chọn ε-tham lam theo $Q$ mới, qua CHỌN-ε-THAM-LAM".
- Dòng 2.3: "▷ đánh giá: lần ghé đầu của cặp".
- Chuyển "▷ $Q$ giữ nguyên trong lượt" về dòng 2.1. Đặt ở dòng "nếu lượt bị cắt" thì chú thích không còn liên quan tới dòng của nó. Ở dòng bỏ lượt, viết "▷ thiếu lợi tức".
- Ba chi tiết nhỏ:
  - `SINH-LƯỢT(L)` nên là `SINH-LƯỢT(π_ε, L)`, khớp ghi chú;
  - `α` của CẬP-NHẬT-TRUNG-BÌNH không có trong đầu thủ tục;
  - "Đầu ra:" ghi chính sách nhưng dòng 3 trả $Q$, $N$; nên viết dòng 3 là "trả $Q$, $N$; chính sách là ε-tham lam theo $Q$", hoặc sửa "Đầu ra:" cho khớp.

### 4.3 Số hạng (2) của quy tắc cập nhật không nói nó làm gì (L06-2-11; Liên kết ví dụ–toán)

Chú giải (2) chỉ đặt tên. Tiêu đề L06-2-10 nói "trung bình lợi tức", nhưng không trang nào nói bước $1/N$ cho đúng trung bình đó. Phần chung §1.5 cũng ghi quan hệ "trung bình mẫu là bước học nghịch đảo số lần cập nhật" nằm ở L06-2-11, nay không còn đúng.

**Sửa:** "(2) một trên số lần cập nhật cặp, nên ô là trung bình các lợi tức đã nhận" (khoảng +6, tổng khoảng 39/40).

### 4.4 Đường đi của $-10$ vào lợi tức (L06-2-14, L06-2-13; Liên kết ví dụ–toán, Trực quan hóa)

- **L06-2-14:** ô $G_t$ của hàng $t=1$ ghi "$\tA2+\tB{\tfrac12}(\tA{-10})=-3$", với $-10$ cùng màu $\tA{}$ như câu "Bước thăm dò ở Nóng nhận $\tA{-10}$". Số trong ô không tính. Đổi chỉ số hiện dần của câu này thành 2, cùng hàng $t=1$, vì ô (Mát, nhanh) tụt ở chính hàng đó.
- **L06-2-13:** thêm cột $\pi_\varepsilon(A_t\mid S_t)$ với bốn giá trị $\tfrac12$, đúng như phần ghi "cùng khuôn". Bốn số $\tfrac12$ cho thấy bảng giữ nguyên trong lượt, là điều kiện của dòng "Trực quan." ở L06-2-11.

### 4.5 L06-2-03 mất bài toán và phi ví dụ (Mạch dẫn dắt; khung khái niệm)

Mục Cụm khái niệm coi L06-2-03 là "bài toán" mở khái niệm ε-tham lam. Phần chung (liên kết 1 → 2) cũng ghi trang này có câu nối. Thực tế mặt trang chỉ còn bảng.

**Sửa:**
- Ô khai thác: "chậm; ô nhanh giữ 0 mãi" (+3). Câu này nêu bài toán ngay trong bảng.
- Ô thăm dò: "nhanh: ô đang bằng 0 nhận dữ liệu" (+2). Câu mới hết bị đọc ngược nghĩa.
- Tổng khoảng 32/40.
- Phi ví dụ "chọn đều giữa hai ô bằng nhau vẫn là khai thác" không cần chữ: hình L06-2-05 đã mang nó. Khung giữa có phần gạch "khai thác" ở *cả hai* thanh. Chỉ cần đổi nhãn khung đó từ "đồng hạng" thành "bảng toàn 0" (4 âm tiết, không tính). Sinh viên sẽ thấy lần chọn đầu ở chỗ kẹt là khai thác chia đôi, và biết $(\tfrac12;\tfrac12)$ của hình L06-2-10 đến từ đâu.
- Sửa mục Cụm khái niệm cho khớp (§6).

### 4.6 Bảng $Q$ ở L06-2-02 (Liên kết ví dụ–toán; khung khái niệm)

- Đầu cột: "$\tD Q$ sau lượt 1, chậm", "$\tD Q$ sau lượt 1, nhanh", "$\tD V$ sau hai lượt" (khoảng +6).
- Phi ví dụ nêu thuộc tính bị vi phạm: "Bảng $\tD V$ có một số mỗi trạng thái, nên không phân biệt hai hành động." (khoảng +6).
- Tổng khoảng 44. Để về 40, bỏ "(estimated action-value table)"? Không được, vì đây là lần dùng đầu. Thay vào đó, rút định nghĩa thành "…$\tD Q$: mỗi cặp một số $\tD{Q(s,a)}$" và rút đầu cột thành "$\tD Q$ lượt 1". Cần đo lại.
- Xóa hoặc đặt ngoặc kép cho câu "Mỗi ô của $Q$ ghi lợi tức…" để hết mâu thuẫn với mục Số đếm.

### 4.7 Quy ước đồng hạng không có lý do (L06-2-15; Từ lý thuyết đến thuật toán)

**Sửa dòng 1:** "Đồng hạng thì chia đều; lấy argmax đầu tiên thì bảng 0 cho lái chậm $\tfrac34$, không phải $\tfrac12$." (khoảng +8).

Bù lại, dòng 3 thành "Lượt quá ngân sách bị bỏ vì thiếu lợi tức, có thể gây chệch." (khoảng −3). Tổng khoảng 44; nếu vượt, bỏ "đầu tiên". Dòng này giải thích luôn vì sao chạy tay lượt 1 có $\tfrac12$ ở Mát.

### 4.8 Thứ tự của bước đánh giá (L06-2-15 đến L06-2-18; Mạch dẫn dắt)

Yêu cầu là điểm dừng với ε cố định trước, rồi GLIE, rồi chi phí. Deck đặt định nghĩa GLIE trước. Tiêu đề L06-2-16 dựa vào kết luận của L06-2-09, cách bảy trang. Sửa triệt để là chuyển L06-2-18 lên trước L06-2-16 và viết hàng GLIE bằng lời ("ε giảm dần, mọi cặp vẫn được thử"). Việc đó cần thêm khoảng 15 âm tiết trên trang đang 49/50, nên phải bỏ nguồn, bỏ lý do, hoặc thêm trang (deck đã ở trần 72).

**Trong luật, đề xuất:** giữ thứ tự hiện tại. Sau khi sửa §4.1, L06-2-09 đã là chỗ xác lập điểm dừng, còn L06-2-18 chỉ áp kết quả đó vào thuật toán. Ghi rõ lựa chọn này vào mục "Thứ tự trên deck" như một lệch có chủ đích. Nếu tác giả muốn đúng thứ tự, xem §7.

### 4.9 L06-2-17: một bước chứng minh thiếu lý do, ô $1/n^2$ còn mơ hồ, thiếu liên hệ thực tế (Cân bằng trực giác–chứng minh, Trực quan hóa)

- Trong công thức hiển thị (không tính âm tiết), thêm lý do của bước nhảy: $\prod(1-\tfrac1{2n})\le\exp(-\sum\tfrac1{2n})$ vì $1-x\le e^{-x}$.
- Ô của lịch $1/n^2$: "không: $\sum_n\tfrac1{2n^2}$ hữu hạn, chỉ thử hữu hạn lần; nhanh ở Nóng luôn nhận $\tA{-10}$, không thành tham lam lại" (khoảng +1 so với vế cũ).
- **Hình thay câu dẫn** (gợi ý của vòng trước, nay cụ thể hơn):
  - trục ngang là số lần ghé $n$, thang log từ 1 đến $10^4$; trục dọc là $\sum_{k\le n}\varepsilon_k/2$, tổng các sàn;
  - lịch $1/n$ là một đường gần thẳng trên thang log, lên khoảng 4,9 ở $10^4$, nhãn "tăng mãi";
  - lịch $\tfrac12$ vượt khung, có mũi tên, nhãn "tăng nhanh";
  - lịch $1/n^2$ nằm ngang ở khoảng 0,82, nhãn "chững lại".

  Mỗi nhãn ≤ 5 âm tiết. Câu dẫn của tích rút thành "Lịch $1/n$: xác suất bỏ lỡ mãi một hành động từ lần ghé $n_0$:" (khoảng −5).
- **Liên hệ thực tế:** dùng chỗ vừa bớt để thêm một hàng "bài thực hành: giảm từ 1 về 0,05 rồi giữ | có | không: ε giữ 0,05". Ghi chú có câu tương ứng cho DQN (Sutton và Barto 2018, §16.5). Tổng khoảng 80; cần đo lại. Hàng này cho thấy lịch dùng trong thực hành không thỏa GLIE, nên điểm dừng của nó thuộc loại ε cố định.

### 4.10 Câu "chưa có định lý hội tụ" mạnh hơn ghi chú (L06-2-18; Cân bằng trực giác–chứng minh)

Ghi chú viết: "sách này cũng không nêu định lý". Đề bài viết: "không có định lý tổng quát". Mặt trang viết "chưa có định lý hội tụ (Sutton và Barto 2018)", tức gán cho sách một khẳng định về toàn bộ tài liệu. Sinh viên đã gặp phát biểu khác ở tài liệu khác sẽ thấy hai bên mâu thuẫn.

**Sửa:** "Sutton và Barto (2018) không nêu định lý hội tụ tổng quát; lợi tức một ô đến từ nhiều chính sách." Số âm tiết gần như không đổi.

### 4.11 Câu hỏi còn là cụm cụt (L06-2-20; yêu cầu "câu đủ nghĩa")

- Câu hỏi: "Sau lượt 2, ở Mát $\tD{Q}=(-\tfrac12;-\tfrac58)$ và $\varepsilon=\tfrac12$. Lái nhanh có xác suất bao nhiêu?" (khoảng +6).
- Lời giải: "A. Chậm là tham lam vì $-\tfrac12>-\tfrac58$, nên nhanh chỉ có $\tfrac\varepsilon2=\tfrac14$. B lấy cả $\varepsilon$; C bỏ phần chọn đều; D lấy nhanh làm tham lam." (khoảng +3). Câu này bỏ "đảo tâm", vốn không có nghĩa với người chưa quen chữ "tâm".
- Tổng khoảng 44. Để về 40, rút câu lời giải còn "A: chậm là tham lam, nhanh chỉ có $\tfrac\varepsilon2=\tfrac14$."

### 4.12 Các mắt xích nhỏ

- **L06-2-01:** câu nối thêm "không đọc $p$" (+3); dòng "Ví dụ." viết "số đúng, tính từ $p$" (+3). Tổng khoảng 41; bỏ vế "lợi tức kỳ vọng theo cặp" nếu vượt. Đây là chỗ đối lập trực tiếp với L06-1-07.
- **L06-2-06:**
  - Hình: nhãn "$\pi_1$" cạnh điểm $(0;1)$; nhãn "giữ sàn, không dồn" cạnh $(0{,}4;0{,}6)$ (≤ 5 âm tiết). Sinh viên sẽ thấy vì sao điểm này ε-mềm mà không ε-tham lam.
  - Thêm câu nối "Chính sách đang dùng có thể không ε-tham lam." (khoảng +11). Bù lại, viết câu phi ví dụ thành "$\pi_1$ không ε-mềm: ở Mát, lái chậm có $0<\tfrac14$" (khoảng −4). Tổng khoảng 39. Câu nối này cho tiêu đề "chính sách cũ" có nghĩa ngay trên trang.
- **L06-2-08:**
  - Dòng "Lưu ý:" thêm "…nên vế giữa không còn là trung bình" (+9, tổng khoảng 51; bỏ "Phần chọn đều giữ nguyên" nếu cần).
  - Hai công thức hiển thị phải nằm *trong* mục danh sách đứng trước, không thành mục riêng; nếu thành mục riêng thì `ol` có 5 mục, vượt trần 4.
- **L06-2-16:** "hầu chắc chắn" áp cho cả hai thuộc tính, như ghi chú: chuyển nó lên câu dẫn ("… là GLIE khi, hầu chắc chắn:"). Số âm tiết không đổi.
- **L06-2-04:** "Với $\varepsilon\in[0,1]$, chính sách ε-tham lam theo $\tD Q$:" (+2).
- **L06-2-14:** câu nối "Lượt 2 theo bảng sau lượt 1" thiếu chủ thể; viết "Lượt 2 chọn ε-tham lam theo bảng sau lượt 1." (+3; số đo đang 39, nên bỏ "(Mát, nhanh)" ở câu thăm dò thành "kéo ô lái nhanh ở Mát xuống" không tiết kiệm được, cần đo lại).

---

## 5. Gợi ý trực quan hóa (không thêm trang)

1. **L06-2-17:** hình tổng tích lũy ba lịch (§4.9). Đây là trang so sánh duy nhất của mạch còn bằng chữ.
2. **L06-2-09:** bảng có mũi tên đã thay được hình. Thêm cột $v(\mathrm N)$ và một ngoặc đứng ở hàng "tối ưu", nhãn "giá của thăm dò" (4 âm tiết), nối từ $\tfrac{140}{67}$ tới $\tfrac72$ và từ $-\tfrac{112}{67}$ tới $\tfrac52$. Khoảng thiếu ở Nóng sẽ lớn thấy rõ.
3. **L06-2-14:** tô nền nhạt hai ô $\pi_\varepsilon=\tfrac14$, chú giải "thăm dò" (3 âm tiết); ô $G_1$ có $\tA{-10}$ cùng màu (§4.4). Sinh viên sẽ đọc được trên bảng: hai bước thăm dò, bước thứ hai nhận $-10$, và $-10$ đi vào lợi tức của (Mát, nhanh).
4. **L06-2-12 ↔ L06-2-10:** ba chữ "sinh lượt", "đánh giá", "cải thiện" trong chú thích listing (§4.2) nên trùng chữ và cùng màu nền với ba mũi tên của hình vòng lặp.
5. **L06-2-05:** nhãn "bảng toàn 0" cho khung giữa (§4.5).

---

## 6. Tài liệu nội bộ (không lên trang, nhưng gây lệch khi dựng deck)

- Mục Cụm khái niệm:
  - dòng 14 và 15 vẫn trùng nhau;
  - dòng 14 ghi phi ví dụ "chọn đều giữa hai ô bằng nhau vẫn là khai thác" ở trên mặt trang, nay không còn;
  - dòng 13 ghi phi ví dụ bảng $V$ dài hơn câu đang có trên trang.
- Phần chung:
  - liên kết 1 → 2 ghi câu nối ở L06-2-03, nhưng trang này không còn câu nối;
  - §1.7 ghi chú giải (3) là "lợi tức lần ghé đầu", trang ghi "lợi tức";
  - §1.5 ghi quan hệ "trung bình mẫu" nằm ở dòng "Trực quan." của L06-2-11, nay không còn.
- L06-2-02: câu "Mỗi ô của $Q$ ghi…" không có ngoặc kép, mâu thuẫn với mục Số đếm (§4.6).

---

## 7. Câu hỏi cho tác giả

1. **Trần "≤ 4 ký hiệu nội dòng"** (câu hỏi của vòng trước, chưa có trả lời):
   - L06-2-07 tự ghi chín công thức nội dòng, viện dẫn "mục 8, điểm 3";
   - "Đầu vào:" của L06-2-12 có khoảng sáu;
   - hai trang đã có hai công thức hiển thị, và deck đã ở trần 72 trang.

   Nếu "mục 8, điểm 3" là quyết định đếm theo ký hiệu *khác nhau*, xin ghi quyết định đó vào `luat-co-dinh.md`.
2. **Liên hệ thực tế cho từng khái niệm.** §4.9 đề xuất một hàng "bài thực hành / DQN" ở L06-2-17, phục vụ cả ε-tham lam lẫn GLIE. Bảng $Q$, khai thác–thăm dò và ε-mềm vẫn không có liên hệ thực tế, và các trang của chúng đều ở 32–44/40. Một liên hệ chung cho cả cụm thăm dò có đủ không?
3. **Thứ tự của bước đánh giá** (§4.8). Đúng thứ tự "điểm dừng → GLIE → chi phí" cần thêm khoảng 15 âm tiết trên L06-2-18 (49/50), hoặc thêm một trang khi deck đã ở trần. Cách giữ thứ tự hiện tại, với điểm dừng được xác lập ở L06-2-09 và tiêu đề L06-2-16 làm cầu nối, có được chấp nhận không?
4. **Phần tử mới ở L06-2-04.** Trang đưa vào cả $\pi_\varepsilon$ lẫn ký hiệu tập tham lam $\mathcal G_Q(s)$. Một ký hiệu chỉ dùng bên trong định nghĩa có tính là phần tử mới thứ hai không?

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: em kể được vấn đề, lý do và đường đi từ L06-2-01 tới L06-2-19; tiêu đề L06-2-06 chỉ có nghĩa sau khi đọc L06-2-07, và phần Kể lại còn chỗ không rút ra được, nên chưa lên 9. |
| Hiểu trực quan thuật toán | 8,5 | 8: các bước khớp listing và hai lượt chạy tay, và lý do "lợi tức lần ghé đầu có kỳ vọng $q_\pi$" đã lên trang; bước cải thiện không gắn với dòng nào của listing (L06-2-12), còn quy ước đồng hạng (L06-2-15) và lý do "ε-mềm tốt nhất" (L06-2-18) không rút ra được. |
| Mạch dẫn dắt | 8,5 | 8: hai chỗ chuyển (sang ε-mềm, sang GLIE) đã có lý do ở tiêu đề; còn thứ tự đánh giá lệch (GLIE trước điểm dừng) và L06-2-03 mất câu nêu bài toán mở ε-tham lam. |
| Trực quan hóa | 8 | 8: hình thanh, hình tập lồng nhau, hình vòng lặp và bảng có mũi tên mang ý chính; trang so sánh ba lịch (L06-2-17) vẫn bằng chữ, và đường đi của $-10$ ở lượt 2 chưa hiện trên bảng. |
| Liên kết ví dụ–toán | 8,5 | 8: hai công thức trung tâm có thay số, $w$, $\pi_t(\mathcal G\mid s)$, $O(T\,m)$ đã có nghĩa; số hạng (2) của quy tắc cập nhật chưa nói nó làm gì (L06-2-11), và L06-2-02 chưa ghi "sau lượt 1". |
| Cân bằng trực giác–chứng minh | 8,5 | 8: Mệnh đề 06.7 có ví dụ và ý tưởng chứng minh đủ, lịch $1/n$ có dòng chứng minh; Nhận xét 06.8 mới có cụm lý do thiếu vế kết quả (L06-2-18), và bước "$\le\exp$" chưa có lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: dòng lần ghé đầu gắn với "Trực quan." của L06-2-11, dòng lịch gắn với GLIE, dòng bỏ lượt gắn với cài đặt; dòng 2.1, nơi Mệnh đề 06.7 tác động, chưa được chú thích là bước cải thiện. |
