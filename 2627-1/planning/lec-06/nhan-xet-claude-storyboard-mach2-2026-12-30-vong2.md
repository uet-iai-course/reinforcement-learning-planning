# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 25 trang (L06-2-00, L06-2-21, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-20, L06-2-02, L06-2-16, L06-2-17, L06-2-01, L06-1-08, L06-1-09, L06-2-07, L06-2-09, L06-2-08, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-18, L06-2-19, L06-3-01).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
Đã đọc xong storyboard mạch 2, nhận xét trước, phần chung và ghi chú §1–§2.4. Báo cáo ở dưới.

# Nhận xét storyboard Bài 06, mạch 2 (bản sau chỉnh sửa): Điều khiển bằng Monte Carlo với chính sách ε-tham lam

**Nhận định chung.** Bản này đã làm phần lớn đề xuất của lần trước:
- tách rõ số đúng với số ước lượng;
- hình thanh xác suất chia hai phần;
- hình vòng lặp có dữ liệu chạy qua;
- bảng $Q$ hai chiều ở cả hai trang chạy tay;
- điều kiện "không bỏ lượt" và giả thiết của ví dụ GLIE đã lên mặt trang;
- đổi bài tập cuối mạch.

Trình tự NT-RL-14 đúng mười bước. Còn sáu chỗ sinh viên phải đoán:
- lý do điểm dừng là chính sách ε-mềm tốt nhất (L06-2-09);
- vì sao lợi tức lần ghé đầu dùng được để ước lượng $q_\pi$ (L06-2-10, L06-2-11);
- vì sao sau lượt 2 ô (Mát, nhanh) tụt xuống (L06-2-14);
- vì sao cần đến lớp ε-mềm (L06-2-06);
- vì sao chuyển sang GLIE ngay sau trang cài đặt (L06-2-15 → L06-2-16);
- nguồn gốc các số của bảng $Q$ ở L06-2-02.

Bản sửa cũng sinh một lỗi mới: định nghĩa "tâm" ở L06-2-09 nói tâm là một hành động, trong khi bảng cùng trang và ghi chú coi tâm là một chính sách.

Ba trang L06-2-02, L06-2-03, L06-2-09 đang chạm trần 40 âm tiết. Vì vậy mọi bổ sung dưới đây đều kèm chỗ bớt. Số âm tiết tôi nêu là ước lượng, cần đo lại bằng `deck_lint.py`.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của mạch

Em đã có bảng giá trị trạng thái, nhưng bảng đó không cho biết nên lái chậm hay lái nhanh. Mạch này cho em cách chọn hành động mà không cần mô hình:
- lưu một số cho mỗi cặp trạng thái–hành động;
- luôn dành một phần xác suất để thử mọi hành động;
- thay giá trị đúng bằng trung bình lợi tức quan sát được.

Mạch đi từ phép cải thiện theo $q_\pi$ khi biết số đúng (L06-2-01), qua lặp chính sách trong lớp ε-mềm (L06-2-09), tới thuật toán MC-ĐIỀU-KHIỂN chạy tay trên hai lượt. Cuối mạch là câu hỏi thuật toán dừng ở đâu:
- với ε cố định, nó dừng ở chính sách ε-mềm tốt nhất, thấp hơn $v_*$;
- muốn tiến tới $\pi_*$ thì phải giảm ε theo GLIE, và với lịch đó chưa có định lý hội tụ.

Hai chỗ em chưa kể được:
- Vì sao phải xét cả một lớp rộng hơn ε-tham lam là ε-mềm: **không rút ra được từ trang chiếu** (L06-2-06). Tiêu đề trang nói "Tham lam, chọn đều…", nhưng hai trường hợp đó đã chuyển sang L06-2-05.
- Vì sao sau trang cài đặt lại học GLIE: **không rút ra được từ trang chiếu** (L06-2-16). Em phải tự nhớ lại khoảng thiếu ở L06-2-09, cách đó bảy trang.

### 1.2 Các phương pháp

**a. Cải thiện tham lam theo giá trị hành động (L06-2-01).**
- *Ý tưởng:* ở mỗi trạng thái, đọc hàng giá trị hành động rồi chọn ô lớn nhất.
- *Cách làm:* xét từng trạng thái, so các ô trong hàng, chọn hành động có ô lớn nhất. Các lựa chọn đó ghép thành chính sách mới.
- *Vì sao đúng:* ô lớn nhất không nhỏ hơn trung bình theo chính sách cũ, mà trung bình đó chính là $v_\pi$.
- *Khác bảng $V$:* chỉ đọc một hàng, không cần $p$.

Trên xe đua, hai ô in đậm đều là "chậm". Việc chính sách mới chính là $\pi_{\mathrm{ch}}$, có giá trị $2$ ở cột cuối, em phải tự đoán: trang không ghi "$\pi'=\pi_{\mathrm{ch}}$", và cột cuối chỉ cách hai cột $q$ bằng một đường kẻ.

**b. Bảng $Q$ ước lượng, thăm dò, chính sách ε-tham lam (L06-2-02 đến L06-2-05).**
- *Ý tưởng:* giữ một bảng theo cặp. Mỗi trạng thái chia đều phần ε cho mọi hành động, dồn phần còn lại cho hành động có ô lớn nhất.
- *Cách làm:* đọc hàng của trạng thái hiện tại, tìm các ô lớn nhất, chia đều ε cho mọi hành động, chia đều $1-\varepsilon$ cho các ô lớn nhất, rồi rút một hành động.
- *Vì sao thoát được chỗ kẹt:* với ε dương, mọi hành động có xác suất dương ở mỗi lần ghé, nên ô "nhanh" còn bằng 0 vẫn có lúc nhận dữ liệu.
- *Quan hệ:* ε = 0 cho chính sách tham lam, ε = 1 cho $\pi_{\mathrm{deu}}$.

Ba chỗ em chưa kể được:
- Các số $\tfrac74$, $-\tfrac12$, $-10$ trong bảng $Q$ đến từ đâu: **không rút ra được từ trang chiếu** (L06-2-02). Trang chỉ có bảng, không nói "lấy bằng lợi tức lần ghé đầu của lượt 1". Đường tính chỉ xuất hiện ở L06-2-11 và L06-2-13.
- Vì sao "chọn đều giữa hai ô bằng nhau vẫn là khai thác": **không rút ra được từ trang chiếu** (L06-2-03). Trang chỉ có câu khẳng định, không có lý do và không nối với lần chọn đầu ở chỗ kẹt.
- Khung giữa của hình L06-2-05 ("đồng hạng") là bảng nào. Em đoán là bảng toàn 0 trước lượt 1, nhưng hình không ghi.

**c. Lặp chính sách trong lớp ε-mềm (L06-2-06 đến L06-2-09).**
- *Ý tưởng:* giữ sàn ε/m cho mọi hành động, dồn phần còn lại vào hành động có $q$ lớn nhất, rồi đánh giá lại.
- *Cách làm:* đánh giá đúng chính sách hiện tại, đọc hai ô $q$ ở Mát, đặt phần khai thác vào ô lớn hơn, lặp cho tới khi chính sách không đổi.
- *Vì sao giá trị không giảm:* phần chọn đều giữ nguyên, phần còn lại đi từ một trung bình theo $w$ lên cực đại. Bảng L06-2-09 cho thấy $v(\mathrm M)$ tăng $\tfrac{24}{17}\to\tfrac{116}{57}\to\tfrac{140}{67}$, và mũi tên cho thấy ô thắng quyết định chính sách của vòng sau.

Ba chỗ em chưa kể được:
- Vì sao chính sách ở điểm dừng là chính sách ε-mềm *tốt nhất*, không chỉ là chính sách không đổi nữa: **không rút ra được từ trang chiếu** (L06-2-09). Lý do "coi phần chọn đều là một phần của môi trường" chỉ có ở ghi chú diễn giả.
- "Tâm" là gì. Dòng đầu L06-2-09 nói tâm là "hành động nhận phần khai thác", nhưng bảng ghi "tâm $\pi_{\mathrm{ch}}$", tức một chính sách. Em không biết hiểu theo cách nào.
- Các số trong bảng là số đúng tính từ $p$ hay số tác tử học được. Em chỉ đoán là số đúng nhờ câu nối ở trang sau.

**d. MC-ĐIỀU-KHIỂN (L06-2-10 đến L06-2-15).**
- *Ý tưởng:* sau mỗi lượt, lấy trung bình lợi tức ở lần ghé đầu của từng cặp, rồi chọn hành động ε-tham lam theo bảng mới ở lượt sau.
- *Cách làm:*
  1. Đặt bảng và các bộ đếm về 0.
  2. Sinh một lượt bằng chính sách ε-tham lam theo bảng hiện tại; bảng giữ nguyên trong lượt.
  3. Lượt quá ngân sách bước thì bỏ.
  4. Tính lợi tức từng thời điểm.
  5. Duyệt xuôi; mỗi cặp chỉ lấy lần ghé đầu, tăng bộ đếm của cặp và kéo ô về phía lợi tức với bước bằng nghịch đảo bộ đếm.
  6. Lượt sau đọc bảng mới. Đây là bước cải thiện, nằm trong phép chọn hành động.
- *Khác Monte Carlo của Bài 05:* ước lượng theo cặp, và chính sách đổi sau mỗi lượt.
- *Trên ví dụ:* lượt 1 cho bảng có hàng Mát $(0;\tfrac74)$ và hàng Nóng $(-\tfrac12;-10)$. Ở lượt 2, ô (Mát, nhanh) nhận lợi tức $-3$ và tụt còn $-\tfrac58$.

Ba chỗ em chưa kể được:
- Vì sao trung bình lợi tức lần ghé đầu thay được $q_\pi$: **không rút ra được từ trang chiếu** (L06-2-10, L06-2-11). Câu "Mỗi ô là trung bình các lợi tức nó đã nhận" nói thuật toán làm gì, chưa nói vì sao làm vậy là đúng.
- Trong listing, $\pi_\varepsilon$ ở dòng 2.1 là thủ tục `CHỌN-ε-THAM-LAM`: em phải đoán (L06-2-12). Không dòng nào gọi thủ tục này.
- Vì sao sau lượt 2 ô (Mát, nhanh) tụt dưới ô (Mát, chậm) dù mục tiêu là lái nhanh ở Mát: **không rút ra được từ trang chiếu** (L06-2-14). Trang không cho thấy lượt 2 có hai bước thăm dò (chậm ở Mát, nhanh ở Nóng) và bước thứ hai nhận $-10$.

Ở L06-2-15, em biết ba quy ước nhưng không biết vì sao cần chúng. Ví dụ: xét lần ghé đầu theo trạng thái thì sai ở đâu, hay lấy chỉ số đầu của argmax thì lệch thế nào. **Không rút ra được từ trang chiếu** (L06-2-15).

**e. Lịch thăm dò GLIE (L06-2-16 đến L06-2-18).**
- *Ý tưởng:* giảm ε theo số lần ghé trạng thái, đủ chậm để mọi cặp vẫn được thử vô hạn lần, đủ nhanh để xác suất dồn hết vào hành động tham lam.
- *Ba lịch:*
  - lịch $1/n$ thỏa cả hai điều kiện, vì tích các xác suất "bỏ lỡ" bằng 0;
  - giữ ½ cố định thì không tham lam trong giới hạn;
  - lịch $1/n^2$ có tổng hữu hạn, nên chỉ thử hữu hạn lần.
- *Kết luận:* với GLIE, điều khiển Monte Carlo chưa có định lý hội tụ, vì các lợi tức trong một ô đến từ nhiều chính sách khác nhau.

Với lịch $1/n^2$, hành động nào trên xe đua bị bỏ, và vì sao nó không trở lại thành tham lam: **không rút ra được từ trang chiếu** (L06-2-17).

### 1.3 Các công thức chính

- **Cải thiện theo $q_\pi$ (L06-2-01):** $\arg\max$ chọn ô lớn nhất của hàng. Tổng $\sum_a\pi(a\mid s)q_\pi(s,a)$ là giá trị của chính sách cũ, và ô cực đại không nhỏ hơn tổng đó. Mũi tên "⇒" dẫn tới việc chính sách mới không kém. *Kể được.*
- **Chính sách ε-tham lam (L06-2-04):**
  - $\varepsilon/m(s)$ là phần chọn đều, mỗi hành động một phần như nhau, tổng ε;
  - $(1-\varepsilon)$ là phần khai thác;
  - chỉ báo cùng mẫu số $|\mathcal G_Q(s)|$ chia đều phần khai thác cho các ô lớn nhất;
  - dòng thay số $\tfrac14+\tfrac12=\tfrac34$ ứng với hàng Mát sau lượt 1.

  *Kể được đầy đủ.*
- **Mệnh đề và trọng số $w$ (L06-2-07, L06-2-08):**
  - vế trái là trung bình các giá trị $q$ của chính sách cũ, lấy theo xác suất của chính sách mới;
  - $w(a)$ là phần xác suất cũ còn lại sau khi trừ sàn, chia cho $1-\varepsilon$;
  - ở Mát với $\pi_{\mathrm{deu}}$: $w(\mathrm{ch})=\tfrac12$.

  Chỗ thiếu: bước "trung bình theo $w$ không vượt cực đại" cần $w\ge0$ **và tổng $w$ bằng 1**, nhưng trang chỉ nêu $w\ge0$. Dòng "Lưu ý:" cho $w(\mathrm{ch})=-\tfrac12$ mà không nói bước nào hỏng (L06-2-08).
- **Quy tắc cập nhật Monte Carlo (L06-2-11, L06-2-14):**
  - (1) là ước lượng cũ;
  - (2) là nghịch đảo số lần cập nhật cặp, quyết định lấy bao nhiêu phần chênh lệch;
  - (3) là lợi tức lần ghé đầu, tức tổng phần thưởng chiết khấu;
  - hiệu trong ngoặc là phần mẫu mới chênh với ước lượng cũ;
  - thay số: $G_0=\tfrac74$ cho ô $\tfrac74$; ở lượt 2: $\tfrac74+\tfrac12(-3-\tfrac74)=-\tfrac58$.

  *Kể được đầy đủ.*
- **GLIE (L06-2-16, L06-2-17):** ký hiệu $\pi_t(\mathcal G_{Q_t}(s)\mid s)$ dùng $\pi_t$ cho một *tập* hành động. Em đoán nó là tổng xác suất của các hành động tham lam, nhưng trang không giải thích. Trong tích, mỗi thừa số là xác suất không chọn một hành động ở một lần ghé. Bước "$\le\exp(\cdot)$" không có lời giải thích. Kể được phần lớn.
- **Chi phí $O(T\,m)$ (L06-2-19):** em không biết $T$ là độ dài lượt hay vì sao có thừa số $m$. **Không rút ra được từ trang chiếu** (L06-2-19).

---

## 2. Đối chiếu với nhận xét trước

| Đề xuất trước (mục) | Trạng thái | Đánh giá |
|---|---|---|
| L06-2-01: nói rõ số đúng chỉ để đối chiếu, có mũi tên từ ô thắng tới chính sách mới (3.1) | Làm một nửa | Dòng "Ví dụ: …số đúng, chỉ để đối chiếu" tốt. Không có mũi tên hay chữ "$\pi'=\pi_{\mathrm{ch}}$", nên cột $v_{\pi_{\mathrm{ch}}}$ vẫn phải đoán. |
| L06-2-02: đặt $V$ cạnh $Q$, ô 0 viền nét đứt "chưa ghé", phi ví dụ thành câu (3.1) | Đã làm, tốt | Thuộc tính bị vi phạm đã lên mặt trang. Còn thiếu nguồn gốc các số của $Q$ (xem §4). |
| L06-2-03: báo đổi bối cảnh sang chỗ kẹt (3.1, 5.4) | Đã làm | Đầu cột "Chỗ kẹt ở Mát, sau lần chọn đầu" đủ để đổi bối cảnh. |
| L06-2-04: sửa câu thăm dò quá mạnh (3.2) | Đã làm, tốt | "Với ε>0, mọi hành động có xác suất dương ở mỗi lần ghé" đúng phạm vi. |
| L06-2-00: sửa khóa thứ hai (3.2) | Đã làm | |
| L06-2-05: thanh hai phần, vạch sàn, khoanh khoảng thiếu (3.3) | Đã làm, tốt | Hình mang được ý "phần chọn đều cũng rơi vào hành động tham lam". |
| L06-2-04: giải thích chỉ báo, gắn thay số với Mát sau lượt 1 (3.3) | Đã làm | |
| L06-2-06: thêm $(\tfrac34;\tfrac14)$, ghi "ở Mát" (3.3, 4) | Đã làm | Điểm $(0;1)$ nên có nhãn $\pi_1$ để nối với câu phi ví dụ. |
| L06-2-08: hai dòng thẳng hàng, gạch phần chọn đều, câu "giữ nguyên/dồn", thay số $w$ (3.4) | Đã làm | Còn thiếu "tổng $w$ bằng 1" (xem §4). |
| L06-2-09: cột $q$, bỏ số thập phân, câu về Nóng (3.4) | Đã làm, tốt | Bảng có mũi tên từ ô thắng tới chính sách của vòng sau. Cách này thay hình thanh mà vẫn cho thấy nguyên nhân đổi chính sách. |
| L06-2-09: câu "coi phần chọn đều là một phần của môi trường" (3.4) | **Chưa làm** (chuyển vào ghi chú diễn giả) | Kết quả chính vẫn thiếu ý tưởng chứng minh trên mặt trang. |
| L06-2-10: câu có chủ ngữ, hình mang dữ liệu (3.5) | Đã làm, tốt | |
| L06-2-10: nhãn "khi giữ chính sách cố định, lợi tức lần ghé đầu ước lượng giá trị của cặp" (3.5) | **Chưa làm** | Bước then chốt vẫn chỉ có "lần ghé đầu". |
| L06-2-12: chú thích chỗ cải thiện, hai bộ đếm, Đầu ra, $\mathcal V$ (3.6) | Đã làm | Chưa nối $\pi_\varepsilon$ với `CHỌN-ε-THAM-LAM`. |
| L06-2-13, L06-2-14: bảng hai chiều thay vector bốn số (3.6) | Đã làm, tốt | |
| L06-2-14: câu "hai mẫu chưa đủ…" (3.6) | **Chưa làm** | Chỗ tụt của (Mát, nhanh) vẫn không có lý do trên trang. |
| L06-2-15: phạm vi của $4/\varepsilon$, hệ quả của bỏ lượt (3.7) | Đã làm (bỏ $4/\varepsilon$ khỏi mặt trang) | Hợp lý. Đổi lại, các quy ước đồng hạng và lần ghé đầu theo cặp không có lý do. |
| L06-2-17: giả thiết, câu dẫn cho tích, mắt xích tổng hữu hạn (3.7) | Đã làm | Còn thiếu hành động cụ thể trên xe đua bị bỏ khi dùng lịch $1/n^2$. |
| L06-2-18: cột "Kết luận và điều kiện", bỏ "khởi đầu thăm dò" (3.7) | Đã làm, tốt | |
| L06-2-19: điều kiện "không bỏ lượt" (3.7) | Đã làm | Lý do của $O(T\,m)$ vẫn chưa có. |
| L06-2-15 → L06-2-16: câu nối nhu cầu GLIE (5.8) | **Chưa làm** (ghi chú diễn giả) | Chỗ chuyển vẫn thiếu lý do. |
| L06-2-21: bài tập cần mô hình (5.10) | Đã giải quyết bằng cách đổi sang Bài tập 06.7 | Đúng luật. Còn thiếu câu nối bài tập với mạch. |
| Liên hệ thực tế cho ε-tham lam, GLIE (4) | **Chưa làm** | Xem Câu hỏi cho tác giả. |
| Bỏ nhãn "Phi ví dụ:", "Trường hợp riêng:"; gọi định lý bằng tên (6.2) | Đã làm | Bản sửa thêm hai nhãn mới ngoài danh sách: "Tâm:" (L06-2-09), "Hình:" (L06-2-21). |
| L06-2-17: tiêu đề "So sánh …" (6.3) | Đã làm | |

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán: tìm $\pi_*$ khi không biết $p$ | L06-1-05 | Đạt, theo phần chung. |
| 2. Ví dụ: xe đua, $\gamma=\tfrac12$, hai lượt; mốc tham lam kẹt ở $2$ so với $\tfrac72$ | L06-1-06 đến L06-1-09 | Đạt. |
| 3. Ứng dụng có nguồn | L06-1-10 | Đạt về vị trí. Phần chung chỉ xác nhận nguồn nằm ở ghi chú diễn giả. Nên có tên tác giả và năm ngắn trên hình để sinh viên thấy nguồn. |
| 4. Tính chất: cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm | L06-2-01 đến L06-2-09 | Đạt, đủ ba tính chất, đúng thứ tự. |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | Đạt. Có câu "Khác Bài 05: …". |
| 6. Listing chia hàm con có tên, ngay sau là chạy tay hiện dần | L06-2-12; L06-2-13, L06-2-14 | Đạt. 12 và 10 dòng, trong giới hạn hai cột. |
| 7. Cài đặt, không mã | L06-2-15 | Đạt về vị trí. Thiếu lý do của các quy ước (§4). |
| 8. Đánh giá: điểm dừng với ε cố định, GLIE, chệch–phương sai, chi phí | L06-2-16 đến L06-2-19 | Đủ nội dung. **Điểm trừ, Mạch dẫn dắt:** định nghĩa GLIE (L06-2-16) đứng trước kết luận "ε cố định dừng dưới $v_*$" (L06-2-18), mà kết luận đó mới là lý do cần GLIE. Đoạn L06-2-15 → L06-2-16 vì vậy không có lý do trên mặt trang. |
| 9. Cải tiến: Sarsa, Q-learning | L06-3-01 đến L06-3-12; L06-4-01 đến L06-4-17 | Đạt về cấu trúc, theo phần chung. Giới hạn nêu bằng số: chỉ đổi bảng sau bước thứ tư, và dưới $\pi_{\mathrm{ch}}$ không có lượt hoàn chỉnh; Sarsa với $\varepsilon=\tfrac23$ có $\tfrac{33}{17}>\tfrac{30}{17}$ ở Mát. Giả thiết hội tụ đúng: Sarsa cần GLIE, Robbins–Monro theo cặp và mọi cặp được thử vô hạn lần; Q-learning không cần GLIE. So sánh có điều kiện: với $\varepsilon=\tfrac23$, $\tfrac{34}{19}<\tfrac{32}{17}$ khi học; với $\varepsilon=\tfrac12$ hai bên cùng tâm $\pi_1$. Quan hệ $b=\pi$ ở L06-4-02. |
| 10. Câu hỏi và bài tập | L06-2-20, L06-2-21; L06-3-11, L06-3-12; L06-4-13, L06-4-14; bài tổng hợp L06-4-15 đến L06-4-17 | Đạt. Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. |

Cụm khái niệm trong mạch 2:

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ vi phạm đúng một thuộc tính | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Bảng $Q$ ước lượng | Có | Có | Có (bảng $V$) | Có | Không |
| Thăm dò, khai thác | Có | Có | Có, nhưng không kèm lý do | Có | Không |
| ε-tham lam | Có | Có | Có, nhưng chưa tách đúng một thuộc tính (xem §4.6) | Có | Không |
| ε-mềm | Có | Có (chỉ trên hình) | Có | Có | Không |
| GLIE | Có | Có | Có (hai phi ví dụ) | Có | Không |

Cột liên hệ thực tế trống ở cả năm khái niệm; xem Câu hỏi cho tác giả.

---

## 4. Những điểm cần sửa (theo thứ tự ưu tiên)

### 4.1 Định nghĩa "tâm" sai đối tượng: L06-2-09 (Liên kết ví dụ–toán; Hiểu trực quan thuật toán)

Câu "Tâm: hành động nhận phần khai thác." mâu thuẫn với các ô "tâm $\pi_{\mathrm{ch}}$", "tâm $\pi_1$" trong bảng và với ghi chú: tâm là *chính sách* tham lam nhận khối $1-\varepsilon$. "Tâm:" cũng không thuộc danh sách nhãn được phép.

**Sửa:** "Tâm của chính sách ε-tham lam là chính sách tham lam nhận phần khai thác." Câu dài hơn khoảng 3 âm tiết. Bù lại: viết "Ở Nóng, xe vẫn lái nhanh với xác suất $\tfrac14$, nhận $\tA{-10}$." (bỏ "và"), và đổi "thấp hơn $v_*$" thành "dưới $v_*$".

### 4.2 Điểm dừng là chính sách ε-mềm tốt nhất nhưng thiếu lý do: L06-2-09, L06-2-18 (Cân bằng trực giác–chứng minh)

Nhận xét 06.8 là kết quả chính: nó là đích của thuật toán khi ε cố định, và L06-2-18 dùng lại nó. Trên ví dụ đã có trực giác (bảng dừng ở vòng 2), nhưng không có ý tưởng chứng minh trên mặt trang.

**Sửa ở L06-2-18** (trang "Hội tụ: …", trần 50, đang 42). Ô của hàng "ε cố định":

> nếu bảng $\tD Q$ ổn định, chính sách là ε-mềm tốt nhất, vì coi phần chọn đều là một phần của môi trường thì điểm dừng là tham lam theo $q$ của chính nó; $\tD{v(\mathrm M)}=\tfrac{140}{67}<\tfrac72$

Ô này dài hơn khoảng 6 âm tiết, tổng khoảng 48 ≤ 50, vì bỏ cụm "xe đua, $\varepsilon=\tfrac12$:" (số $\tfrac{140}{67}$ đã gắn với xe đua ở L06-2-09). Dòng "Kết luận:" của L06-2-09 giữ nguyên.

### 4.3 Vì sao trung bình lợi tức thay được $q_\pi$: L06-2-11 (Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán)

Câu nối L06-2-10 nói "Mệnh đề cần $q_\pi$ đúng; tác tử chỉ có lợi tức mẫu", nhưng không trang nào nói lợi tức mẫu liên hệ với $q_\pi$ thế nào. Đây là lập luận nhắc lại từ Bài 05, đặt cho cặp, và là mắt xích nối Mệnh đề 06.7 với thuật toán.

**Sửa dòng "Trực quan." ở L06-2-11:**

> **Trực quan.** Khi chính sách giữ nguyên trong lượt, lợi tức lần ghé đầu có kỳ vọng $\tD{q_\pi(s,a)}$; mỗi ô là trung bình các lợi tức đó.

Câu mới dài hơn khoảng 12 âm tiết. Bù lại: rút chú giải (3) thành "lợi tức" (dòng Trực quan đã nói "lần ghé đầu"). Tổng khoảng 41, cần đo lại. Nếu vẫn vượt, viết chú giải (2) là "một trên số lần cập nhật".

### 4.4 Vì sao ô (Mát, nhanh) tụt sau lượt 2: L06-2-14 (Hiểu trực quan thuật toán; Trực quan hóa)

Đây là chỗ cho thấy rõ nhất cái giá của thăm dò bên trong thuật toán: bước thăm dò ở Nóng nhận $-10$ và kéo lợi tức của (Mát, nhanh) xuống. Mặt trang hiện không cho thấy chuyện đó.

**Sửa:**
- Thêm cột "$\pi_\varepsilon(A_t\mid S_t)$" với ba giá trị $\tfrac14$, $\tfrac34$, $\tfrac14$, đọc từ bảng sau lượt 1. Số trong ô không tính âm tiết.
- Thêm một câu, hiện cùng bảng nhỏ "Sau lượt 2": "Hai bước có xác suất $\tfrac14$ là thăm dò; bước ở Nóng nhận $\tA{-10}$ và kéo ô (Mát, nhanh) xuống."
- Bù số âm tiết: câu nối chỉ giữ "Lượt 2 sinh theo bảng sau lượt 1." Dãy lợi tức đã có ở cột $G_t$.
- Không viết "xuống dưới ô (Mát, chậm)", để L06-2-20 vẫn còn là câu hỏi.

### 4.5 Chuyển sang GLIE thiếu lý do: L06-2-15 → L06-2-16 (Mạch dẫn dắt)

L06-2-16 đang ở 39/40, nên không thêm được câu nối. Tiêu đề không tính âm tiết, vì vậy đặt lý do vào tiêu đề:

> "Giảm thăm dò để tiến tới $\pi_*$: tham lam trong giới hạn với thăm dò vô hạn (greedy in the limit with infinite exploration, GLIE)"

Trong cùng trang, thay "$\mathcal G$ là tập tham lam" ($\mathcal G$ đã định nghĩa ở L06-2-04) bằng lời đọc ký hiệu: "tổng xác suất của các hành động tham lam, $\pi_t(\mathcal G_{Q_t}(s)\mid s)$, tiến về 1 ở mọi $s$". Số âm tiết gần như không đổi, và ký hiệu xác suất của một tập có nghĩa trên mặt trang.

### 4.6 Phi ví dụ của ε-tham lam chưa tách được đúng một thuộc tính: L06-2-05, L06-2-06 (Liên kết ví dụ–toán; yêu cầu khung khái niệm)

Hai trang cùng dùng một phi ví dụ: chính sách luôn nhanh, hay $\pi_1$ ở Mát, có lái chậm bằng 0. Phi ví dụ này vi phạm cái sàn, là thuộc tính chung với ε-mềm. Nó không chạm tới thuộc tính riêng của ε-tham lam là "dồn cả khối $1-\varepsilon$, chia đều, vào tập tham lam".

Ghi chú đã có phân phối vi phạm đúng thuộc tính riêng đó: $(0{,}4;0{,}6)$ giữ sàn ($0{,}4\ge\tfrac14$) nhưng không ε-tham lam theo bảng nào.

**Sửa:**
- Khung phải của hình L06-2-05 dùng $(0{,}4;0{,}6)$. Thanh chậm gồm $\tfrac14$ chọn đều và $0{,}15$ khai thác; thanh nhanh gồm $\tfrac14$ và $0{,}35$. Phần khai thác nằm ở *cả hai* thanh, vòng khoanh đặt vào phần $0{,}15$ trên thanh chậm.
- Câu dưới hình: "$(0{,}4;0{,}6)$ không là ε-tham lam: phần khai thác không dồn vào một tập tham lam." Câu này dài gần bằng câu cũ.
- Giữ $\pi_1$ (vi phạm sàn) làm phi ví dụ của ε-mềm ở L06-2-06. Hình tập lồng nhau thêm nhãn "$\pi_1$" cạnh điểm $(0;1)$.
- Cũng ở hình L06-2-05: đổi nhãn khung giữa "đồng hạng" thành "trước lượt 1" (3 âm tiết). Khi đó sinh viên thấy $(\tfrac12;\tfrac12)$ của hình vòng lặp L06-2-10 đến từ đâu.

### 4.7 Nguồn gốc các số của bảng $Q$: L06-2-02 (Liên kết ví dụ–toán)

Các số $\tfrac74$, $-\tfrac12$, $-10$ xuất hiện ba lần (L06-2-02, L06-2-04, L06-2-10) trước khi có đường tính ở L06-2-11.

**Sửa:**
- Đầu nhóm cột của bảng: "$\tD Q$ sau lượt 1" và "$\tD V$ sau hai lượt", khoảng 4 âm tiết mỗi bên.
- Bù lại: viết phi ví dụ thành "Bảng $\tD V$ có một số mỗi trạng thái, không phân biệt hai hành động."
- Nếu vẫn vượt trần, có thể nhắc ngắn ở L06-2-01 (đang 32/40) bằng chữ trong câu nối, không cần thêm trang.

### 4.8 Lý do của "chọn đều vẫn là khai thác": L06-2-03 (Hiểu trực quan thuật toán)

Câu phi ví dụ đúng nhưng không có "vì". Nó cũng bỏ lỡ chỗ nối hay nhất: lần chọn đầu ở chỗ kẹt *chính là* chọn đều giữa hai ô bằng 0, nên tham lam thuần chưa từng thăm dò.

**Sửa:** "Chọn đều giữa hai ô bằng nhau vẫn là khai thác, vì ô nào cũng lớn nhất; lần chọn đầu ở chỗ kẹt là như vậy."

Câu mới dài hơn khoảng 9 âm tiết. Bù lại: rút ô "nhanh, ô 0 được sửa" thành "nhanh: ô 0 có dữ liệu" (câu cũng rõ hơn), và rút đầu cột thành "Chỗ kẹt ở Mát, sau lần đầu". Cần đo lại.

### 4.9 Listing chưa nối $\pi_\varepsilon$ với thủ tục chọn: L06-2-12 (Từ lý thuyết đến thuật toán)

Đổi chú thích dòng 2.1 thành "▷ mỗi bước gọi CHỌN-ε-THAM-LAM(Q, S_t, ε)". Chuyển "▷ Q giữ nguyên trong lượt" xuống dòng "nếu lượt bị cắt". Cột trái lên 13 dòng, vẫn ≤ 14. Chữ trong `<pre>` không tính.

Ở dòng "Đầu vào:", viết "lịch $\varepsilon_n(s)$ giảm theo số lần ghé $s$", để lịch có nghĩa ngay từ lần dùng đầu. Lý do cần lịch đến ở L06-2-16; nên ghi một chú thích "▷ dùng cho GLIE" ở dòng 2 của `CHỌN-ε-THAM-LAM`.

### 4.10 Cài đặt chỉ có quy ước, không có lý do: L06-2-15 (Từ lý thuyết đến thuật toán; Liên kết ví dụ–toán)

Viết mỗi gạch đầu dòng thành một câu có hệ quả trên ví dụ. Ba câu dưới đây dài khoảng 40 âm tiết, cần đo lại:
- "Khi đồng hạng, chia đều phần khai thác; lấy argmax đầu tiên thì bảng 0 luôn khai thác lái chậm."
- "Lần ghé đầu xét theo cặp: ở lượt 2, (Mát, nhanh) tại $t=1$ vẫn được cập nhật dù Mát đã ghé ở $t=0$."
- "Lượt quá ngân sách bước bị cắt và bỏ, vì thiếu lợi tức; bỏ lượt dài có thể gây chệch."

Bỏ nhãn kiểu "Đồng hạng:" ở đầu dòng, vì nó không thuộc danh sách nhãn.

### 4.11 Thiếu hai mắt xích nhỏ

- **L06-2-08 (Cân bằng trực giác–chứng minh):**
  - Dòng 1: thêm "…$w\ge0$ vì $\pi$ là ε-mềm, tổng $w$ bằng 1."
  - Dòng 3: thay bằng "Phần chọn đều giữ nguyên; trung bình theo $w$ không vượt cực đại:". Câu này nêu đúng lý do và ngắn hơn câu cũ.
  - Dòng "Lưu ý:": thêm "…nên vế giữa không còn là trung bình."
  - Tổng khoảng 50, đúng trần 50.
- **L06-2-17 (Cân bằng trực giác–chứng minh):** ô của lịch $1/n^2$ thêm "(Nóng, nhanh) luôn nhận $-10$, không thành tham lam lại" (khoảng 10 âm tiết). Bù lại: bỏ "(ví dụ)", "(phi ví dụ)" ở cột đầu (các ô "có/không" đã cho thấy điều đó), và viết "chỉ thử hữu hạn lần" (bỏ "nên"). Tổng khoảng 80, cần đo lại.

### 4.12 Chi phí: L06-2-19 (Liên kết ví dụ–toán)

Viết ô thời gian là "$O(T\,m)$ mỗi lượt: mỗi bước đọc một hàng $m$ số". Bù lại: viết "$O(\lvert\mathcal S\rvert m)$ cho bảng, $O(T)$ cho lượt" thành một ô riêng có đầu hàng "Bộ nhớ", và đổi đầu hàng còn lại thành "Thời gian". Ý "chờ hết lượt" đã có ở hình L06-3-01; không cần lặp ở đây.

### 4.13 Văn phong và nhãn

- **L06-2-21:** "Hình: sơ đồ cập nhật…" dùng nhãn "Hình:" ngoài danh sách. Viết thành câu: "Sơ đồ cập nhật (backup diagram) của Monte Carlo cho $v_\pi$ ở hình bên." Thêm một câu nối bài tập với mạch (trang đang 59/80): "Điều khiển Monte Carlo ước lượng theo cặp, nên sơ đồ phải dựng lại cho $q_\pi$."
- **L06-2-20:** câu hỏi và các lý do loại phương án còn là cụm cụt ("xác suất lái nhanh?", "B sai: lấy ε"). Đề xuất:
  - Câu hỏi: "Sau lượt 2, $Q(\mathrm M,\cdot)=(-\tfrac12;-\tfrac58)$ và $\varepsilon=\tfrac12$. Chính sách ε-tham lam lái nhanh ở Mát với xác suất bao nhiêu?"
  - Lý do loại: "B coi ε là xác suất của hành động không tham lam. C bỏ phần chọn đều. D lấy nhanh làm hành động tham lam."
  - Để giữ trần 40, rút câu lời giải còn "A: chậm là tham lam vì $-\tfrac12>-\tfrac58$, nên nhanh chỉ có $\tfrac\varepsilon2=\tfrac14$."
- **L06-2-10:** lần đầu "lặp chính sách tổng quát" trên deck (theo §1.8 của phần chung) chưa có "(generalized policy iteration)". Thêm vào tiêu đề để không tăng số âm tiết. "Khác Bài 05:" đọc như một nhãn; viết thành "So với Monte Carlo của Bài 05, bảng ước lượng theo cặp và chính sách đổi sau mỗi lượt."
- **L06-2-06:** tiêu đề "Tham lam, chọn đều và lớp ε-mềm" đã lỗi thời. Đổi thành "Lớp ε-mềm: chính sách cũ chỉ cần giữ sàn". Tiêu đề mới cũng trả lời câu "vì sao cần lớp rộng hơn" ở §1.1.
- **L06-2-01:** thêm vào đầu cột cuối "$\tD{v_{\pi_{\mathrm{ch}}}}$ (tham lam theo $q$)", khoảng 4 âm tiết, tổng khoảng 36. Sinh viên sẽ thấy $\pi'=\pi_{\mathrm{ch}}$.
- **L06-2-04:** hộp "Định nghĩa." nên gọi tên đối tượng: "Với $\varepsilon\in[0,1]$, chính sách ε-tham lam theo bảng $\tD Q$:".
- **Tài liệu nội bộ (không lên trang):** mục "Cụm khái niệm" có hai gạch đầu dòng "Thăm dò và khai thác" với nội dung khác nhau (dòng 14 và 15). Gộp làm một.

### 4.14 Trực quan hóa (gợi ý, không thêm trang)

- **L06-2-17** là trang so sánh nhưng đang là bảng chữ. Có thể thay câu dẫn của tích bằng một hình nhỏ (trang vẫn trần 80), nhãn ≤ 5 âm tiết:
  - trục ngang là số lần ghé $n$ từ 1 đến 30;
  - trục dọc là tổng tích lũy của $\varepsilon_n/2$;
  - ba đường: $1/n$ tăng mãi, nhãn "tăng mãi"; $\tfrac12$ tăng thẳng, nhãn "không giảm"; $1/n^2$ chững ở $\pi^2/12\approx0{,}82$, nhãn "chững lại".

  Hình đó cho thấy "tổng vô hạn thì thử vô hạn lần" mà không cần đọc chữ. Công thức tích giữ nguyên.
- **L06-2-14:** cột xác suất ở §4.4 đã đủ để bước thăm dò hiện ra trên bảng, không cần hình riêng.

---

## 5. Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng.** L06-2-07 tự ghi "chín công thức nội dòng (mục 8, điểm 3)". Dòng "Đầu vào:" của L06-2-12 có khoảng bảy. Luật cố định ghi "≤ 4 ký hiệu nội dòng". Mỗi trang đã có hai công thức hiển thị và deck đã ở trần 72 trang, nên sửa triệt để phải tách trang, tức là trái trần. Quyết định ở "mục 8, điểm 3" có phải là cách đếm theo ký hiệu khác nhau không? Nếu đúng, xin ghi quyết định đó vào `luat-co-dinh.md` để người chấm không trừ điểm.
2. **Liên hệ thực tế cho từng khái niệm.** Khung của tác giả đòi liên hệ thực tế cho mỗi khái niệm mới. Mạch 2 có năm khái niệm, đều chưa có liên hệ thực tế trên mặt trang. Ba trang chạm trần 40, và không được thêm trang. Ghi chú có sẵn ví dụ: DQN chọn hành động ε-tham lam, ε giảm tuyến tính rồi giữ nhỏ, nên không tham lam trong giới hạn; bài thực hành giảm từ 1 về 0,05. Chỉ cần một liên hệ cho cả cụm thăm dò (chẳng hạn một dòng ở L06-2-17, thay ô "½ cố định" bằng "ε giữ cố định: ½ ở xe đua, nhỏ ở DQN sau giai đoạn giảm") là đủ, hay mỗi khái niệm phải có một liên hệ riêng?

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: lý do cần bảng theo cặp, cần thăm dò và cần trung bình lợi tức đều có trên trang; còn phải đoán vì sao cần lớp ε-mềm (L06-2-06) và vì sao chuyển sang GLIE (L06-2-16). |
| Hiểu trực quan thuật toán | 8,5 | 8: các bước khớp listing và chạy tay, có bước cải thiện trong listing; nhưng chưa nói vì sao trung bình lợi tức thay được $q_\pi$ (L06-2-11) và vì sao (Mát, nhanh) tụt sau lượt 2 (L06-2-14). |
| Mạch dẫn dắt | 8 | 8: trình tự mười bước đúng, các chỗ chuyển L06-2-02 → 03 và L06-2-09 → 10 đã có lý do; còn L06-2-15 → 16 (GLIE trước kết luận về ε cố định) và L06-2-05 → 06 thiếu lý do. |
| Trực quan hóa | 8 | 8: hình thanh hai phần, hình tập lồng nhau, hình vòng lặp có dữ liệu và bảng có mũi tên mang ý chính; so sánh ba lịch (L06-2-17) và bước thăm dò trong lượt 2 (L06-2-14) chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | 8: hai công thức trung tâm kể lại đủ từng số hạng, có dòng thay số; còn thiếu tổng $w$ bằng 1 (L06-2-08), nghĩa của $\pi_t(\mathcal G\mid s)$ (L06-2-16), lý do của $O(T\,m)$ (L06-2-19), nguồn gốc các số của $Q$ (L06-2-02), và định nghĩa "tâm" mâu thuẫn (L06-2-09). |
| Cân bằng trực giác–chứng minh | 8 | 8: Mệnh đề 06.7 có cả trực giác lẫn ý tưởng chứng minh, GLIE có dòng tích; riêng Nhận xét 06.8 (điểm dừng là ε-mềm tốt nhất) có trực giác trên ví dụ nhưng chưa có ý tưởng chứng minh trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: phần lớn các dòng của listing gắn với một tính chất đã nêu; dòng lịch $\varepsilon_{N(s)}$ chỉ có lý do ở trang sau, và $\pi_\varepsilon$ ở dòng 2.1 chưa nối với `CHỌN-ε-THAM-LAM`. |
