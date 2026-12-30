# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 17 trang (L06-3-00, L06-3-12, L06-3-07, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-06, L06-3-05, L06-2-13, L06-3-11, L06-4-07, L06-1-02, L06-3-08, L06-4-09, L06-3-09, L06-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Nhận xét storyboard mạch 3 "Sarsa: mục tiêu một bước theo chính sách" (Bài 06), bản sau chỉnh sửa

*Phạm vi đọc: `storyboard-mach.md` (13 trang `L06-3-00`–`L06-3-12`), `nhan-xet-truoc.md`, `storyboard-chung.md`, `ghi-chu.md` §1, §2.4, §3. Mục 1 chỉ dùng "Mặt trang" và mô tả hình dự kiến. Mục 2 trở đi mới đối chiếu với ghi chú.*

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Điều khiển Monte Carlo chỉ sửa bảng khi lượt kết thúc. Ở lượt 1, cả ba ô đều đợi đến sau chuyển thứ tư mới được sửa. Nếu xe luôn lái chậm, lượt không bao giờ kết thúc, nên Monte Carlo không có gì để lấy trung bình, dù giá trị thật ở Mát là 2 (`L06-3-01`). Mạch này dựng Sarsa: sửa bảng ngay sau mỗi chuyển, rồi hỏi bảng hội tụ về đâu, trong hai trường hợp thăm dò tắt dần và thăm dò giữ cố định.

Em kể được vì sao cần Sarsa. Nhưng em không thấy trang nào cho biết Sarsa xử lý được trường hợp "luôn chậm" này, tức bảng có tiến về 2 hay không. **Không rút ra được từ trang chiếu** (`L06-3-01` nêu vấn đề, `L06-3-05`/`L06-3-06`/`L06-3-10` không đóng lại bằng con số đó). Trang `L06-3-10` chỉ khẳng định "cả khi lượt không kết thúc".

Em cũng có thể nghĩ: chính sách ε-tham lam rồi cũng sẽ lái nhanh ở Nóng và kết thúc lượt, vậy "luôn chậm" có quan trọng không? Trang không nói rằng chính chính sách tối ưu cũng không bao giờ vào Quá nhiệt. **Không rút ra được từ trang chiếu** (`L06-3-01`).

### 1.2. Các phương pháp

**Điều khiển Monte Carlo** (`L06-3-01`, `L06-3-10`, nhắc từ mạch 2)
- Ý tưởng: lấy trung bình lợi tức thật của mỗi cặp.
- Cách chạy: chạy hết lượt, tính lợi tức, rồi sửa mỗi cặp ở lần ghé đầu. Hình cho thấy lần thứ hai của (Mát, nhanh) chỉ là "đã ghé", nên bốn chuyển cho ba lần sửa.
- Giới hạn: phải chờ hết lượt và giữ cả lượt trong bộ nhớ.

**TD(0)** (`L06-3-02`, nhắc lại): sau một chuyển, cộng phần thưởng với giá trị ước lượng của trạng thái kế tiếp.

**Sarsa** (`L06-3-02`–`L06-3-06`)
- Ý tưởng: giống TD(0), nhưng ô được đọc là ô của cặp kế tiếp (trạng thái mới cùng hành động đã chọn ở đó). Ô được sửa là ô của cặp vừa thực hiện.
- Các bước:
  1. Đặt bảng bằng 0, quan sát trạng thái đầu và chọn hành động ε-tham lam theo bảng hiện tại.
  2. Thực hiện hành động, nhận thưởng, thấy trạng thái mới.
  3. Nếu trạng thái mới chưa kết thúc, chọn trước hành động kế tiếp, cũng theo bảng hiện tại.
  4. Lập mục tiêu: thưởng cộng nửa giá trị ô của cặp kế tiếp. Nếu đã kết thúc thì mục tiêu chỉ là thưởng, vì giá trị ở trạng thái kết thúc bằng 0.
  5. Sửa ô vừa thực hiện một phần (bước học) của sai số.
  6. Nếu lượt còn tiếp, thực hiện đúng hành động đã chọn trước. Nếu bị cắt thì vẫn đọc ô kế tiếp rồi dừng.
- Vì sao chính sách tốt dần: mỗi lần chọn đọc bảng hiện tại, nên bảng đổi thì chính sách đổi theo (`L06-3-04`).
- Lượt 1 (`L06-3-05`): bảng thành Mát (0; 3/2), Nóng (3/4; −5). Ở chuyển thứ ba, xe ở Nóng chọn nhanh dù ô chậm đang là 3/4. Sarsa vẫn đọc ô nhanh bằng 0, tức nó đọc cả bước thăm dò.
- Khác Monte Carlo: sửa sau mỗi chuyển, chỉ giữ một chuyển, dùng ước lượng nên có thể chệch (`L06-3-10`).

Chỗ em chưa kể được:
- `L06-3-05`: các ô in đậm ở bảng "Sau lượt 1" nghĩa là gì, và ε = ½ dùng vào đâu khi mọi hành động đã ghi sẵn trong lượt. Em phải đoán bảng in đậm là "hành động tham lam". **Không rút ra được từ trang chiếu.**
- `L06-3-04`: các dòng tô khác so với cái gì. Em đoán là so với MC-ĐIỀU-KHIỂN nhờ dòng "Đầu vào". Trang không nói.
- `L06-3-06`: vì sao lượt bị cắt vẫn đọc ô (Nóng, nhanh), trong khi câu nối nói hành động kế tiếp "rồi thực hiện". Em suy được từ câu "trạng thái kết thúc có giá trị 0" (Nóng không kết thúc nên giá trị khác 0), nhưng phải tự suy.

**Điều kiện hội tụ và điểm dừng** (`L06-3-07`–`L06-3-09`)
- Lịch bước học phải có tổng vô hạn (để còn sửa được sai lệch ban đầu) và tổng bình phương hữu hạn (để nhiễu tắt dần), đếm theo từng cặp. Bước ½ hằng vi phạm điều kiện thứ hai. Lịch theo thời gian chung vi phạm điều kiện thứ nhất ở cặp hiếm gặp.
- Với giả thiết nền, GLIE và điều kiện trên, bảng tiến về q*.
- Với ε = 2/3 cố định, nếu bảng ổn định thì nó là giá trị của chính sách đang thăm dò. Khi đó Mát ưu tiên chậm, vì lái nhanh có thể đưa xe sang Nóng rồi lái nhanh tiếp với xác suất 1/3 và nhận −10.

Chỗ em chưa kể được:
- `L06-3-08`: vì sao ba điều kiện đủ để về q*, và mỗi điều kiện lo việc gì. **Không rút ra được từ trang chiếu.** "Mẫu theo p" và "bước học chọn trước mẫu" em đọc được chữ nhưng không hiểu nghĩa. Kết luận nói bảng về q*, nhưng không nói chính sách tham lam theo bảng có thành tối ưu không.
- `L06-3-09`: vì sao "bảng ổn định thì là giá trị của chính sách đang thăm dò", và 33/17, 30/17 từ đâu ra. **Không rút ra được từ trang chiếu.**
- `L06-3-07`: điều kiện này liên quan gì tới điều kiện bước học của TD(0) ở Bài 05. **Không rút ra được từ trang chiếu.**

### 1.3. Các công thức chính

- **Bellman kỳ vọng cho q_π** (`L06-3-02`): giá trị của cặp bằng trung bình của thưởng một bước cộng γ lần giá trị cặp kế tiếp. Câu nối "dùng một chuyển quan sát được; bảng hiện tại ước lượng phần tương lai" cho em thấy kỳ vọng được thay bằng một mẫu, còn q_π được thay bằng bảng. Em kể được. Nhưng vì sao phép thay ấy "đúng trung bình" thì trang không nói (nit).
- **Mục tiêu Y_t và sai số δ_t** (`L06-3-03`): (1) thưởng một bước; (2) giá trị chiết khấu của cặp kế tiếp; (3) ước lượng hiện tại. Sai số dương thì ô tăng. Thay số: Y₁ = 1 + ½·1 = 3/2, δ₁ = 3/2. Em kể đủ. Riêng việc ai chọn A_{t+1} thì định nghĩa không nói. Em lấy được từ listing `L06-3-04`.
- **Quy tắc sửa Q ← Q + α[y − Q]** (listing `L06-3-04`, hình `L06-3-02`, bảng `L06-3-05`): kể đủ, có nhãn "bước học" phân biệt với "chiết khấu".
- **Hai tổng Robbins–Monro** (`L06-3-07`): kể đủ tác dụng từng tổng nhờ hàng "Tác dụng".
- **Q_t → q*** (`L06-3-08`): đọc được kết luận, không kể được lý do (xem trên).
- **Hiệu q(M,nh) − q(M,ch) theo ε** (`L06-3-09`): đọc được dấu và ý nghĩa. Hai số 30/17, 33/17 không có đường tính.
- **Đẳng thức bài tập** (`L06-3-12`): vế trái là sai số Monte Carlo, vế phải là tổng chiết khấu các sai số TD. Chứng minh là việc của bài tập, không tính là thiếu.

---

## 2. Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất (nhận xét trước) | Trạng thái | Đánh giá |
|---|---|---|
| 4.1 `L06-3-00`: dòng khóa có điều kiện | Đã làm | Tốt. "GLIE và điều kiện bước học để Sarsa hội tụ", "điểm dừng … khi ε cố định" đúng phạm vi. |
| 4.2 `L06-3-01`: hình hai hàng, "đã ghé", vòng luôn chậm, chuỗi 1+½+¼+⋯ = 2, đổi câu | Đã làm | Tốt. Còn thiếu chỗ đóng lại con số 2 bằng Sarsa (mục 4, ưu tiên 1). |
| 4.3 `L06-3-02`: ô được đọc/ô được sửa, nhãn chiết khấu/bước học, tên S-A-R-S-A trên hình | Đã làm | Tốt. Đây là trang mạnh nhất của mạch. Câu "khác ở: …" còn cụt. |
| 4.4 `L06-3-03`: thay số cả Y và δ, "Trực quan." nêu tác dụng, tên tiếng Anh | Đã làm | Tốt. Định nghĩa vẫn chưa nói A_{t+1} do chính sách chọn. |
| 4.5 `L06-3-04`: tô cùng kiểu hai lời gọi chọn, chú thích "theo bảng hiện tại", nhánh A_{t+1} ← rỗng, lịch α_n(s,a), câu cải thiện chính sách | Đã làm | Tốt. Thiếu chú giải "dòng tô = khác MC-ĐIỀU-KHIỂN". |
| 4.6 `L06-3-05`: làm nổi hàng t = 2 (ô chậm 3/4 không tô, ô nhanh 0 khoanh) | Đã làm | Tốt. Bảng kết quả in đậm chưa có chú giải. |
| 4.7 `L06-3-06`: sơ đồ ba nhánh | Đã làm | Khá. Câu nối vẫn nói "rồi thực hiện" như quy tắc chung, trái với nhánh "bị cắt". |
| 4.8 `L06-3-07`: miền (0,1], hàng tác dụng, có/không | Đã làm | Tốt. |
| 4.8: câu mở "bước hằng vừa dùng chưa bảo đảm hội tụ"; liên hệ thực tế "mỗi cặp một bộ đếm" | Chuyển vào ghi chú diễn giả | Chưa đạt trên mặt trang. Chỗ chuyển `3-06 → 3-07` vẫn thiếu lý do. Khung khái niệm thiếu bước "liên hệ thực tế". |
| 4.9 `L06-3-08`: đủ giả thiết | Làm một phần | Đã thêm Q₀ hữu hạn, bước học chọn trước mẫu, chạy vô hạn. Chưa làm: A_{t+1} theo π_t; ý tưởng chứng minh vẫn chỉ ở ghi chú diễn giả. Phát sinh lỗi mới: 6 ký hiệu nội dòng, vượt trần 4. |
| 4.10 `L06-3-09`: nhãn vùng, đồng hạng, chú thích 30/17 − 33/17, nhánh rủi ro, nhận xét có điều kiện, tiêu đề hình "điểm dừng, giá trị đúng" | Đã làm | Tốt. Còn thiếu đường tính hai số và lý do của nhận xét. |
| 4.11 `L06-3-10`: không bỏ lượt, "có thể", "chưa có định lý", bộ nhớ | Đã làm | Tốt. Từ chối hàng phương sai là có cơ sở (ghi chú không có khẳng định nào về phương sai của Sarsa). |
| 4.12 `L06-3-11`: bảng 2×2, ε = ½ ở giải thích C, khoanh ô −5 | Đã làm | Tốt. Còn cụm cụt (mục 4). |
| 4.13 `L06-3-12`: đổi tiêu đề; đổi gợi ý | Từ chối tiêu đề; gợi ý vào ghi chú diễn giả | Chấp nhận được, vì điều kiện bảng cố định đã nằm ở câu (a). Có lỗi mới về trần ký hiệu nội dòng (mục 4). |
| 5.1 quan hệ CẬP-NHẬT-TRUNG-BÌNH = CẬP-NHẬT-Q với y = G_t | Vào ghi chú diễn giả | Câu nối `L06-3-10` "Cùng khung cập nhật, khác mục tiêu" giữ được ý. Đủ dùng. |

Tôi đã kiểm lại các con số, tất cả đều đúng:
- bảng lượt 1 (2; 3/2; 2; −10 → 1; 3/4; 3/2; −5);
- bốn phương án của `L06-3-11` (31/16; 1/2; 101/64; −3/4);
- năm điểm của đồ thị (3/4; 4/67; 0; −3/17; −10/17);
- nhánh rủi ro 1/3 ở ε = 2/3;
- tổng thời lượng 24 phút.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán)

| Bước | Trang | Kết quả |
|---|---|---|
| 1 Bài toán (tìm π* khi không biết p) | `L06-1-05` | Đúng vị trí. |
| 2 Ví dụ (xe đua, γ = ½, hai lượt; bảng V cần p; tham lam kẹt ở 2) | `L06-1-06`–`L06-1-09` | Đúng. Giới hạn của Bài 05 (bảng V của chính sách cố định, cải thiện cần p) nằm ở `L06-1-07`. |
| 3 Ứng dụng có nguồn | `L06-1-10` | Đúng. Nguồn và năm ở ghi chú diễn giả, theo máy kiểm. |
| 4 Tính chất (cần q; thăm dò; ε-mềm) | `L06-2-01`–`L06-2-09` | Đúng. |
| 5 Ý tưởng + cập nhật tính tay | `L06-2-10`–`11`; `L06-3-02`–`03`; `L06-4-02`–`05` | Đúng. |
| 6 Listing → chạy tay ngay sau | `L06-2-12`–`14`; `L06-3-04`→`05`; `L06-4-06`→`07` | Đúng. Không có trang chen giữa. |
| 7 Cài đặt | `L06-2-15`; `L06-3-06`; `L06-4-08` | Đúng. |
| 8 Đánh giá | `L06-2-16`–`19`; `L06-3-07`–`10`; `L06-4-09`–`12` | Đúng vị trí. Nội dung còn thiếu ở `3-08`, `3-09` (mục 4). |
| 9 Cải tiến mở bằng giới hạn có số | `L06-3-01` (sửa sau bước 4; luôn chậm = 2); `L06-4-01` (33/17; 30/17 so với 11/4; 7/2) | Đúng. |
| 10 Câu hỏi, bài tập; bài tổng hợp có lời giải ở cuối mạch nội dung cuối | `L06-2-20`–`21`; `L06-3-11`–`12`; `L06-4-13`–`17` | Đúng. |

Trong mạch 3, thứ tự giới hạn → ý tưởng → định nghĩa mục tiêu → listing tô dòng đổi → chạy tay → cài đặt → đánh giá → câu hỏi → bài tập khớp vòng rút gọn. Không có chỗ đảo thứ tự. Mạch 3 có bốn trang đánh giá, nhiều hơn mức tối thiểu "một dòng", nhưng không trái luật.

Điểm trừ duy nhất về dẫn dắt nằm ở chỗ chuyển `L06-3-06 → L06-3-07`: trang `3-07` không có câu nối, còn lý do (bước ½ vừa dùng chưa bảo đảm hội tụ; mỗi ô nhận mẫu riêng) chỉ ở ghi chú diễn giả.

---

## 4. Góp ý chi tiết (theo thứ tự ưu tiên)

### Ưu tiên 1: chỗ sinh viên không tự kể lại được

**a) Giới hạn mở ở `L06-3-01` chưa được đóng lại bằng chính con số 2.**
*Tiêu chí: Ý đồ của mạch; Liên kết ví dụ–toán.*

Ghi chú (Nhận xét 06.15) có sẵn câu trả lời: dưới chính sách luôn chậm, Sarsa sửa Q(M,ch) ở mọi chuyển, với điểm bất động 1/(1−γ) = 2.

Đề xuất thêm vào hình `sarsa-end-cases-deck.svg` của `L06-3-06` nhánh thứ tư "lượt không kết thúc":
- vòng Mát → Mát, nhãn "chậm, thưởng 1";
- dưới vòng là dãy giá trị Q(Mát, chậm) với α = ½: **0 → ½ → 7/8 → 37/32 → … → 2**;
- dòng nhỏ ghi điểm bất động: Q = 1 + ½Q nên Q = 2;
- nhãn "mỗi vòng sửa một lần" (≤ 5 âm tiết).

Trang đang ở 24 âm tiết nên còn chỗ. Nhánh này không thêm phần tử mới. Đây là lúc sinh viên thấy Sarsa làm được điều Monte Carlo không làm được.

**b) `L06-3-01`: lý do khiến chuyện "không kết thúc" có ý nghĩa với bài toán điều khiển.**
*Tiêu chí: Ý đồ của mạch.*

Sinh viên có thể gạt đi: chính sách ε-tham lam rồi cũng kết thúc lượt. Ghi chú §3 nêu một lý do mạnh hơn: chính sách tối ưu cũng không bao giờ vào Quá nhiệt.

Đề xuất thay câu cuối bằng:

> "Dưới chính sách luôn chậm, và cả chính sách tối ưu, lượt từ Mát không kết thúc; Monte Carlo không có lượt hoàn chỉnh."

Câu này dài gần bằng câu cũ. Có thể thêm nhãn hình "ε nhỏ: lượt dài" (4 âm tiết) cạnh vòng lặp, nối với ý: dưới GLIE, càng gần đích thì lượt càng dài (4/ε bước từ Nóng, ghi chú §2.4).

**c) `L06-3-08`: Định lý 06.18 không có ý tưởng chứng minh hay trực giác trên mặt trang, và vượt trần 4 ký hiệu nội dòng.**
*Tiêu chí: Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.*

Hiện có 6 ký hiệu nội dòng (γ<1, Q₀, p, (π_t), Q_t, q*); storyboard tự ghi nhận điều này. Cách sửa nằm trong luật:
- Chuyển danh sách "giả thiết nền" lên dòng "Giả thiết:" của `L06-1-02` và đặt tên ở đó. Tên này còn dùng lại ở `L06-4-09`. Người viết đo lại `1-02`.
- Viết lại `3-08` (ước chừng 46 âm tiết, 2 ký hiệu nội dòng):
  - "**Giả thiết:** giả thiết nền; Sarsa chạy vô hạn; $(\pi_t)$ là GLIE; bước học thỏa Robbins–Monro theo cặp."
  - "**Kết luận:** $Q_t\to q_*$ hầu chắc chắn."
  - "**Ý tưởng chứng minh:** GLIE đưa mục tiêu Sarsa về mục tiêu của phương trình Bellman tối ưu; Robbins–Monro làm nhiễu tắt dần."

  Phương trình Bellman tối ưu là kiến thức được phép nhắc lại, nên không phải tham chiếu tới phần sau.
- Nối định lý với ví dụ ở hình `L06-3-09` (xem d): điểm ε = 0 của đồ thị chính là hiệu của q*. Ghi nhãn "q*: nhanh". Sinh viên sẽ thấy "GLIE đưa ε về 0" trên chính đường cong.
- Nếu còn chỗ, thêm vế thứ hai của Kết luận: chính sách tham lam theo Q_t tối ưu từ một thời điểm không biết trước. Đây là câu trả lời đúng cho bài toán điều khiển.

**d) `L06-3-09`: hai giá trị 33/17, 30/17 không có đường tính, và nhận xét điểm dừng không có lý do.**
*Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.*
- Thêm một công thức hiển thị (trang chưa có công thức hiển thị nào, nên không tốn âm tiết):
  $$q(\mathrm M,\mathrm{ch})=1+\tfrac12v(\mathrm M)=\tfrac{33}{17},\quad q(\mathrm M,\mathrm{nh})=2+\tfrac14\bigl(v(\mathrm M)+v(\mathrm N)\bigr)=\tfrac{30}{17},\quad v=\bigl(\tfrac{32}{17};-\tfrac{48}{17}\bigr)$$
  Vector $v$ là giá trị trạng thái của chính sách ε-tham lam tâm "luôn chậm". Nếu cần thì thêm nhãn hình ngắn "giá trị chính sách thăm dò".
- Sửa Nhận xét cho có lý do và bỏ chữ "chính nó" mơ hồ:

  > "**Nhận xét.** Nếu bảng ổn định, mục tiêu trung bình bằng chính bảng, nên bảng là giá trị của chính sách ε-tham lam theo bảng đó."

  Câu này thêm khoảng 8 âm tiết (32 → khoảng 40). Đo lại. Nếu vượt trần, rút câu cuối thành "Sarsa tính rủi ro ở Nóng."

### Ưu tiên 2: chỗ phải đoán hoặc hình cần chữ ở chỗ khác

**e) `L06-3-05`: bảng chưa cho thấy "bảng đổi thì chính sách đổi", và các ô in đậm không có chú giải.**
*Tiêu chí: Hiểu trực quan thuật toán; Trực quan hóa.*
- Ở hiện dần 2 (hàng t = 1), gắn nhãn "tham lam: 1 > 0" vào hành động kế tiếp "nhanh" ở Mát. Ô (Mát, nhanh) vừa thành 1 nên nhanh trở thành tham lam.
- Đổi nhãn ở hàng t = 2 từ "đã chọn" thành "thăm dò". Hai hàng t = 1 và t = 2 khi đó thành một cặp đối chiếu tham lam/thăm dò. Ý nghĩa của ε = ½ cũng hiện ra: mỗi hành động luôn có xác suất ít nhất ¼.
- Thêm nhãn "in đậm: tham lam" dưới bảng "Sau lượt 1".

**f) `L06-3-06`: câu nối mâu thuẫn với nhánh "bị cắt".**
*Tiêu chí: Hiểu trực quan thuật toán.*
- Sửa câu nối thành: "Khi lượt còn tiếp tục, hành động kế tiếp được chọn một lần, dùng trong mục tiêu, rồi thực hiện."
- Trên nhánh "bị cắt", thêm nhãn "Nóng chưa kết thúc" để sinh viên đặt nó cạnh câu "Ở trạng thái kết thúc, giá trị bằng 0".

**g) `L06-3-07`: thiếu câu nối, thiếu liên hệ thực tế, thiếu quan hệ tổng quát–riêng trên mặt trang.**
*Tiêu chí: Mạch dẫn dắt; Từ lý thuyết đến thuật toán; yêu cầu khung khái niệm.*
- Viết lại câu định nghĩa cho có cả quan hệ với Bài 05 lẫn lý do "theo cặp":

  > "Điều kiện bước học của Bài 05, đếm theo lần cập nhật thứ n của từng cặp: lịch α_n(s,a) ∈ (0,1] thỏa khi"

  Hoặc đưa (0,1] vào công thức hiển thị để bớt chữ.
- Thêm hàng liên hệ thực tế từ ghi chú §3.3: "max(0,05; n^{−0,6}) ở bài thực hành | có | **không**". Bù lại bằng cách rút nhãn hàng ba thành "1/(t+1) chung, cặp ở t = 2ⁿ". Chữ "bước chung" dễ nhầm giữa bước thời gian và bước học, nên rút đi cũng tốt hơn. Đo lại trần 40.

**h) `L06-3-03`: định nghĩa chưa nói ai chọn A_{t+1}.** Đây là cốt lõi của chữ "theo chính sách" trong tên mạch.
*Tiêu chí: Từ lý thuyết đến thuật toán.*

Trang đang ở 39/40, nên đưa ý vào chú giải: "(2) giá trị chiết khấu của cặp kế tiếp do chính sách chọn". Song song, thêm nhãn "chính sách chọn" (3 âm tiết) trên chữ "chậm" cuối bộ năm ở hình `L06-3-02`.

### Ưu tiên 3: tuân luật và tinh chỉnh

**i) `L06-3-12`: vượt trần 4 ký hiệu nội dòng, và tham chiếu tới một tên không có trên mặt trang.**
- Trang có khoảng 9–10 ký hiệu nội dòng. Cách sửa:
  - đưa đẳng thức $G_t-Q(S_t,A_t)=\sum_k\gamma^{k-t}\delta_k$ thành công thức hiển thị thứ hai;
  - gộp "Bảng Q có Q(S_T,·) = 0" với dòng quy ước thành một câu;
  - viết "bảng" thay cho "Q" trong lời văn.

  Kết quả còn khoảng 4 ký hiệu nội dòng.
- "Thuật toán 06.14" chưa từng xuất hiện trên trang chiếu, vì tiêu đề `L06-3-04` là "Thuật toán Sarsa dạng bảng (SARSA)". Viết "như trong SARSA" để khỏi phạm luật "mọi tên được giải thích ở lần dùng đầu".

**j) `L06-3-11`: còn cụm cụt.** "Ô (Mát, nhanh) mới?" và "A: cực đại hàng Nóng." chưa phải câu đủ nghĩa.
- Sửa câu hỏi: "Sau cập nhật Sarsa, ô (Mát, nhanh) bằng bao nhiêu?"
- Sửa lời giải: "A dùng cực đại hàng Nóng; C lấy trung bình theo ε = ½; D dùng lợi tức −3."
- Bù âm tiết bằng cách bỏ "bảng trước đó:" và để chú thích của bảng đảm nhận vai trò ấy. Đo lại trần 40.

**k) `L06-3-04`:** câu nối nên nói dòng tô khác MC-ĐIỀU-KHIỂN: "Dòng tô khác MC-ĐIỀU-KHIỂN: hành động kế tiếp được chọn trước khi cập nhật."

**l) `L06-3-02`:** câu "khác ở: đọc giá trị của cặp kế tiếp, không của trạng thái" có dấu hai chấm làm câu cụt. Viết lại: "Tương tự TD(0) của Bài 05, nhưng đọc giá trị của cặp kế tiếp thay vì của trạng thái."

**m) `L06-3-08`:** cụm "Giả thiết: giả thiết nền:" lặp chữ và hai dấu hai chấm. Mục (c) đã giải quyết chỗ này.

---

## 5. Yêu cầu chung và ranh giới với Bài 02–05

- Bìa, tiêu đề mạch, mã nội bộ, chữ "Bước k", "chúng ta", nhãn: đạt. Riêng "Thuật toán 06.14" ở `3-12` cần sửa (mục 4i).
- Quan hệ tổng quát–riêng:
  - mục tiêu Sarsa là mục tiêu TD trên cặp: đạt ở `3-02`;
  - cùng khung cập nhật, khác mục tiêu: đạt ở `3-10`;
  - Robbins–Monro theo cặp là trường hợp riêng của điều kiện ở Bài 05: chưa có trên mặt trang (mục 4g).
- Nhắc lại, không định nghĩa lại: Bellman kỳ vọng, TD(0), GLIE, bước học đều chỉ được nhắc lại. Đạt.
- Giả thiết hội tụ so với ghi chú:
  - GLIE và Robbins–Monro theo cặp: đúng;
  - "mọi cặp được thử vô hạn lần" nằm trong GLIE: đúng;
  - Monte Carlo "chưa có định lý": đúng;
  - còn thiếu A_{t+1} rút theo π_t và vế "chính sách tham lam tối ưu từ một thời điểm" (mục 4c).
- Sarsa và Q-learning: mạch 3 không khẳng định bên nào hơn. Kết quả ε nhỏ (ε = ½ vẫn nhanh) và ε lớn (2/3 chậm) đều nằm trên hình `3-09`. Đạt.
- Khung khái niệm của Robbins–Monro theo cặp: định nghĩa, ví dụ, hai phi ví dụ (mỗi cái vi phạm đúng một tổng), tính chất (hàng "Tác dụng") đều có. Thiếu liên hệ thực tế (mục 4g).

---

## 6. Câu hỏi cho tác giả

1. **`L06-3-08`, trần 4 ký hiệu nội dòng.** Storyboard ghi "Sáu công thức nội dòng (mục 8, điểm 3)", tức đang chờ ngoại lệ. Tôi đã đề xuất cách sửa trong luật (chuyển giả thiết nền lên `L06-1-02`). Nếu tác giả muốn giữ đủ giả thiết nền ngay trên trang định lý, việc đó cần ngoại lệ cho luật ≤ 4 ký hiệu nội dòng. Điểm này không trừ.
2. **Cách đếm ký hiệu nội dòng trong ô bảng và trong danh sách phương án** (`L06-3-07`, `L06-3-11`). Luật nói "số trong ô bảng không tính" cho âm tiết, nhưng không nói rõ cho trần 4 ký hiệu nội dòng. Nếu có tính, hai trang này vượt trần. Tôi không trừ điểm vì chỗ chưa rõ này.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: `3-00` và `3-01` cho thấy rõ vì sao cần Sarsa, nhưng con số mở mạch (luôn chậm = 2) không được Sarsa đóng lại trên trang nào, và chưa có lý do để thấy "lượt không kết thúc" chạm tới cả chính sách tối ưu. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước, chỗ đọc ô và sửa ô, việc chọn trước khi cập nhật và chỗ chính sách cải thiện đều kể lại được, nhưng sinh viên còn phải đoán nghĩa ô in đậm ở `3-05` và lý do nhánh bị cắt vẫn đọc ô kế tiếp ở `3-06`. |
| Mạch dẫn dắt | 8,5 | Mốc 8: đúng trình tự NT-RL-14 và mỗi trang đẩy câu hỏi thêm một bước, còn chỗ chuyển `3-06 → 3-07` thiếu lý do trên mặt trang. |
| Trực quan hóa | 8,5 | Mốc 8: các hình `3-01`, `3-02`, `3-06`, `3-09` mang ý chính, nhưng việc chính sách đổi theo bảng chỉ viết bằng chữ ở `3-04`, và bảng kết quả `3-05` cần chú giải ở chỗ khác. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi số hạng của mục tiêu Sarsa có nghĩa và có dòng thay số, còn 33/17, 30/17 ở `3-09` thiếu đường tính và định lý `3-08` chưa nối với ví dụ. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7: Robbins–Monro và rủi ro thăm dò đã có trực giác, nhưng Định lý 06.18 ở `3-08` không có ý tưởng chứng minh lẫn trực giác trên mặt trang, và nhận xét điểm dừng ở `3-09` không có lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: hầu hết dòng listing gắn với một tính chất (Bellman ở `3-02`, chọn trước ở `3-06`, lịch bước học ở `3-07`), còn định nghĩa `3-03` chưa nói A_{t+1} do chính sách chọn và lý do bộ đếm theo cặp chỉ ở ghi chú diễn giả. |
