# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 11 trang (L06-5-00, L06-5-07, L06-5-01, L06-5-02, L06-5-03, L06-2-15, L06-3-06, L06-4-08, L06-5-04, L06-5-05, L06-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Tôi đã đọc xong storyboard mạch 5, nhận xét trước, phần chung và các mục liên quan của ghi chú. Báo cáo đầy đủ ở dưới.

# Nhận xét storyboard Bài 06, mạch 5 "Tổng kết" (vòng 3)

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L06-5-00`–`L06-5-07`.*

### 1.1. Ý đồ của phần này

Câu hỏi của bài là tìm một chính sách tốt từ các lượt tương tác khi không biết hàm động lực (`L06-5-04`). Ở sơ đồ `L06-5-01`, giá trị của hai hành động chậm và nhanh ghi "chưa biết". Bài học ba thuật toán nối nhau: Monte Carlo phải "chờ hết lượt" nên có Sarsa; Sarsa "phụ thuộc thăm dò" nên có Q-learning. Phần tổng kết đi từ chuỗi đó sang khung cập nhật chung (`L06-5-02`), rồi điều kiện của từng kết quả (`L06-5-03`), câu trả lời có điều kiện (`L06-5-04`), và cuối cùng là câu hỏi tự kiểm tra (`L06-5-05`).

Em rút ra được rằng học giá trị từng cặp thì không cần $p$ (`L06-5-04`, mục 1). Có ba chỗ **không rút ra được từ trang chiếu**:
- Vì sao phải thăm dò, tức vì sao chọn ε-tham lam thay vì tham lam (`L06-5-01`). Cạnh từ bài toán sang Monte Carlo không có nhãn.
- Monte Carlo lập lại chính sách lúc nào. Em chỉ đoán được qua cụm "sau mỗi lượt Monte Carlo" trong câu hỏi 2 của `L06-5-05` (`L06-5-01`, `L06-5-02`).
- Cả ba thuật toán chung giới hạn gì. Chân hình "dữ liệu riêng từng cặp" chỉ là một cụm danh từ, nên em không biết đó là điểm mạnh hay giới hạn (`L06-5-01`).

### 1.2. Các phương pháp

**Cải thiện ε-tham lam (`L06-5-03`)**
- *Ý tưởng:* dồn phần lớn xác suất vào hành động có giá trị lớn nhất, phần ε còn lại dùng để thăm dò. Với ε = 0 thì đây là cải thiện tham lam. Quan hệ này giờ đã thấy trên trang.
- *Bảo đảm:* chính sách mới không kém chính sách cũ, khi chính sách cũ là ε-mềm, chính sách mới dựng theo giá trị đúng và dùng cùng ε. Lý do: "cực đại ≥ trung bình".
- **Không rút ra được** (`L06-5-03`): đó là trung bình của cái gì và theo trọng số nào, và vì sao giả thiết "ε-mềm" là cần.

**Điều khiển Monte Carlo (`L06-5-01`–`L06-5-03`)**
- *Ý tưởng:* chơi hết lượt rồi kéo ô của mỗi cặp về lợi tức $G_t$, với bước học $1/N$.
- *Các bước:* chơi một lượt; chờ lượt kết thúc; với mỗi cặp ghé lần đầu, cập nhật ô bằng bước $1/N$; lập lại chính sách (bước cuối là em đoán).
- *Vì sao giải được bài toán:* chỉ dùng lợi tức quan sát được.
- *Bảo đảm:* với ε cố định, nếu bảng ổn định thì được chính sách ε-mềm tốt nhất. Với GLIE thì chưa có định lý, vì lợi tức của một ô đến từ nhiều chính sách (`L06-5-01`, hiện dần 1). Chỗ này đã kể lại được.
- **Không rút ra được:**
  - $N$ đếm gì, và vì sao bước $1/N$ cho ra trung bình mẫu (`L06-5-02`).
  - Chính sách ε-mềm tốt nhất có kém $\pi_*$ không (`L06-5-02`, `L06-5-04`).
  - Trên hình, ba dòng "ε cố định", "bảng ổn định", "ε-mềm tốt nhất" vẫn xếp ngang hàng. Phải đọc bảng `L06-5-03` mới biết dòng nào là điều kiện, dòng nào là kết luận.

**Sarsa**
- *Ý tưởng:* cập nhật sau mỗi chuyển. Mục tiêu là thưởng một bước cộng giá trị có chiết khấu của cặp kế tiếp mà chính sách thật sự chọn.
- *Khác Monte Carlo:* không chờ hết lượt.
- *Bảo đảm:* hội tụ về tối ưu với giả thiết nền, Robbins–Monro theo cặp và GLIE. Với ε cố định, nếu ổn định, bảng đánh giá chính sách đang thăm dò, cho chính sách ε-mềm tốt nhất.
- **Không rút ra được:**
  - Đánh giá chính sách thăm dò thì hại gì, tức chính sách tham lam theo bảng có thể không tối ưu (`L06-5-02`). Em chỉ suy ngược được từ vế "tắt thăm dò, chính sách của Q-learning tối ưu".
  - Sarsa có cần mọi cặp được thử vô hạn lần không. Trang ghi "Sarsa thêm GLIE, Q-learning thêm độ phủ", nên em dễ hiểu là Sarsa không cần độ phủ (`L06-5-01`, `L06-5-03`).
  - "Giả thiết nền" gồm những gì (`L06-5-01`, `L06-5-03`).
  - Sarsa là "học theo chính sách". Tên này và quan hệ $b=\pi$ không xuất hiện ở mạch 5.

**Q-learning**
- *Ý tưởng:* mục tiêu đọc ô lớn nhất của hàng kế tiếp, không đọc ô mà hành vi chọn.
- *Khác Sarsa:* bỏ được sự phụ thuộc vào thăm dò. Độ phủ nghĩa là mọi cặp được cập nhật vô hạn lần (`L06-5-01`, hiện dần 3). Chỗ này đã kể lại được.
- *Đánh đổi:* cùng ε cố định, hành vi của Q-learning thu không hơn Sarsa; tắt thăm dò thì chính sách của nó tối ưu. Kể lại được.
- **Không rút ra được:**
  - Đánh đổi này đúng ở lúc nào: trong cả quá trình học hay chỉ ở điểm dừng (`L06-5-01`).
  - Khi nào hai thuật toán chọn như nhau (`L06-5-01`, `L06-5-04`).

### 1.3. Các công thức chính

- **$Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha[Y_t-Q(S_t,A_t)]$ (`L06-5-02`).** (1) là ước lượng cũ. (2) là bước học. Hiệu trong ngoặc cho biết ô thấp hay cao hơn mục tiêu, và ô được kéo một phần $\alpha$ của khoảng đó. Kể lại được.
  - Chú giải (3) ghi "mục tiêu: thưởng một bước, giá trị kế tiếp chiết khấu". Câu này **sai với hàng Monte Carlo**: mục tiêu ở hàng đó là $G_t$, không có giá trị kế tiếp. Em sẽ hiểu là Monte Carlo cũng lấy giá trị kế tiếp vào mục tiêu (bootstrap).
- **Ba mục tiêu.**
  - $G_t$ ở lần ghé đầu, với $\alpha=1/N$: chú giải không nói đó là lợi tức, và không nói $N$ là gì.
  - $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$: thưởng một bước cộng giá trị cặp được chọn, có chiết khấu. Kể lại được.
  - $R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$: thay ô được chọn bằng ô lớn nhất. Kể lại được.
- **$v_{\pi'}\ge v_\pi$, "vì cực đại ≥ trung bình" (`L06-5-03`).** Kể lại được chiều của bất đẳng thức. Không kể được vì sao cần ε-mềm.
- **$Q_t\to q_*$.** Kể lại được, trừ nghĩa của "giả thiết nền".

---

## 2. Các đề xuất của vòng trước đã được thực hiện thế nào

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| `5-01`: nhãn cạnh bài toán → Monte Carlo ("cần giá trị từng cặp", "tham lam thuần bị kẹt") | **Chưa làm** | Lý do ghi là "hình đã vẽ", nhưng đây chỉ là sửa SVG. Hai nhãn ≤ 5 âm tiết nên không tính vào số đếm. Vẫn là điểm trừ. |
| `5-01`: lớp 1 có mũi tên điều kiện → kết luận, thêm dòng GLIE | Làm một nửa | Câu dưới hình "Monte Carlo với GLIE chưa có định lý: lợi tức của một ô đến từ nhiều chính sách" **tốt hơn đề xuất**, vì có cả lý do. Mũi tên chưa có. |
| `5-01`: sửa nhãn "hành vi thu không hơn" | Làm qua câu dưới hình | Câu ở hiện dần 3 có vật so sánh, có điều kiện, có hai vế. Nhãn cụt cũ vẫn còn trong hình, thành lặp. |
| `5-01`: nghĩa của "độ phủ" | Làm | Tốt. |
| `5-01`: bỏ nét đứt cho "ô hành vi chọn" | **Chưa làm** | Vẫn xung đột với quy ước nét đứt = "nhanh" (mục 1.6). |
| `5-01`: trục thời gian nhỏ | Chưa làm | Không bắt buộc, nhưng là cách rẻ nhất để "chờ hết lượt" thành hình. |
| `5-01`: chân hình thành câu | **Chưa làm** | Mục "Số đếm" của `5-04` lại dựa vào chân hình này ("đã mang ý một ô không học từ ô khác"). Mặt trang không có ý đó. |
| `5-02`: chú giải gọi tên thưởng và chiết khấu | Làm | Nhưng sinh ra lỗi mới: chú giải (3) không đúng với $G_t$ (mục 4). |
| `5-02`: "Mục tiêu (3)", $\alpha=1/N$ cho Monte Carlo | Làm | Tốt. Trang nêu được quan hệ "trung bình mẫu là bước $1/N$". |
| `5-02`: giới hạn Q-learning có điều kiện, thêm "mỗi cặp một ô" | Làm một nửa | Có "cùng ε" nhưng thiếu "cố định". Vế "mỗi cặp một ô" chuyển vào ghi chú diễn giả, nên hàng cuối không mở giới hạn kế tiếp. |
| `5-02`: "Bảo đảm" nói hội tụ về đâu | Làm | Tốt. |
| `5-03`: tách hàng "Monte Carlo với GLIE" | Làm | Đúng. |
| `5-03`: gộp hai hàng cải thiện, thêm lý do | Làm | Tốt. Có quan hệ ε = 0, lý do đặt gọn trong ô. |
| `5-03`: mục "Số đếm" khớp mặt trang | Làm phần lớn | Dòng "hai hàng cải thiện, rồi ba hàng" ở mục "Mặt trang" và câu đếm công thức nội dòng vẫn là bản cũ (mục 4). |
| `5-03`: hàng Sarsa có cùng kết luận với hàng Monte Carlo | Làm | Hai hàng nay trùng hẳn, nên gộp được (mục 4). |
| `5-04`: bốn mục có đánh đổi | Làm phần lớn | Thiếu "giả thiết nền", "cố định" và trường hợp ε nhỏ. |
| `5-04`: bỏ "ô lân cận" | Làm | Đúng. Nhưng giới hạn chung không còn chỗ nào nói rõ. |
| `5-05`: lời câu 3 | Làm | Tốt. |
| `5-06`: cột "Mạch" | Làm | Tốt. |
| `5-07`: mục đích đọc §16 | Chưa làm | Tinh chỉnh. |

**Kết luận.** Vòng này sửa đúng các điểm trừ về lý do: lý do của "Monte Carlo với GLIE chưa có định lý", lý do của bất đẳng thức cải thiện, nghĩa của độ phủ, và đánh đổi có điều kiện. Còn bốn việc:
1. Ba sửa trên hình được ghi "chưa làm: hình đã vẽ". Cả ba đều không tốn âm tiết.
2. Chú giải (3) mới sai với hàng Monte Carlo.
3. Giới hạn chung "một ô mỗi cặp" không có trên mặt trang nào.
4. Một số mục "Số đếm" và "Mặt trang" vẫn còn câu cũ, mô tả bản trước.

---

## 3. Kiểm trình tự NT-RL-14 của toàn bài

Mục 1.5 của `storyboard-chung.md` không đổi so với vòng trước. Đối chiếu lại thì mười bước vẫn đúng thứ tự:
- bài toán `L06-1-05`;
- ví dụ xe đua, hai lượt, mốc $2$ so với $\tfrac72$: `L06-1-06`–`09`;
- ứng dụng: `L06-1-10`;
- tính chất cần $q$, thăm dò, ε-mềm: `L06-2-01`–`09`;
- ý tưởng có cập nhật tính tay: `L06-2-10`, `11`;
- listing rồi chạy tay: `L06-2-12` → `13`, `14`;
- cài đặt: `L06-2-15`;
- đánh giá, có ghi "không định lý với GLIE": `L06-2-16`–`19`;
- Sarsa, giới hạn có số "Q chỉ đổi sau bước thứ tư": `L06-3-01`;
- Q-learning, giới hạn có số $\tfrac{33}{17}$ so với $\tfrac{30}{17}$: `L06-4-01`;
- câu hỏi và bài tập mỗi mạch; bài tổng hợp có lời giải ở `L06-4-15`–`17`.

Quan hệ ε = 0 nằm ở `L06-2-05`, và nay có thêm ở `L06-5-03`. Quan hệ $b=\pi$ nằm ở `L06-4-02`.

Không kiểm được vì không có mặt trang của mạch 1–4: nguồn của ứng dụng ở `L06-1-10` có lên mặt trang không, hay chỉ ở ghi chú diễn giả (mục 1.10 chỉ đòi ghi chú diễn giả); "giả thiết nền" có được viết nghĩa ở lần dùng đầu (`L06-3-07`/`08`) không.

**Điểm trừ, Mạch dẫn dắt (`L06-5-01`):**
- Sơ đồ neo tổng kết vẫn thiếu nhãn cạnh đầu, nên không khớp sơ đồ mở đầu `L06-1-04`, vốn có ba nhãn. Bước 4 của trình tự (cần $q$, phải thăm dò) không được gom lại ở cuối bài.
- Mạch 5 không còn nhắc cặp tên "học theo chính sách / học khác chính sách" và quan hệ $b=\pi$, dù đây là mục tiêu 4 của bài.

---

## 4. Góp ý theo trang

### `L06-5-00`
Đạt. Tinh chỉnh tùy chọn: khóa 3 thành "đánh đổi giữa chính sách học được và hành vi khi thăm dò".

### `L06-5-01` — chuỗi ba thuật toán

Theo số đo của storyboard, trang còn khoảng 30 âm tiết dư so với trần 80. Nhãn ≤ 5 âm tiết không tính, nên mọi sửa trên hình dưới đây gần như miễn phí.

1. **Điểm trừ, Ý đồ của mạch và Mạch dẫn dắt.** Thêm hai nhãn cho cạnh bài toán → Monte Carlo: "cần giá trị từng cặp", "tham lam thuần bị kẹt" (5 + 5, không tính).
2. **Điểm trừ, Trả lời câu hỏi trung tâm: điều kiện của Sarsa.** Dưới khối Sarsa, cạnh "thêm GLIE", thêm nhãn "GLIE gồm độ phủ" (4). Như vậy sinh viên thấy Sarsa cũng cần mọi cặp được thử vô hạn lần, đúng Định lý 06.18.
3. **Điểm trừ, Mạch dẫn dắt (quan hệ tổng quát–riêng).**
   - Trong khối Sarsa: "học theo chính sách" và "$b=\pi$".
   - Trong khối Q-learning: "học khác chính sách".

   Mỗi nhãn ≤ 5 âm tiết.
4. **Điểm trừ, Bảng phương pháp và giới hạn: giới hạn chung chưa có.** Đổi chân hình "dữ liệu riêng từng cặp" thành câu "Cả ba: mỗi cặp một ô, ô không học từ ô khác, nên mọi cặp phải được thử." (khoảng 17 âm tiết). Mục "Số đếm" của `5-04` khi đó mới đúng.
5. **Điểm trừ, Trả lời câu hỏi trung tâm: đánh đổi thiếu thời điểm và thiếu trường hợp hai bên trùng nhau.** Sửa câu ở hiện dần 3 thành: "Ở điểm dừng, cùng ε cố định đủ lớn, hành vi của Q-learning thu không hơn Sarsa; tắt thăm dò, chính sách của Q-learning tối ưu. Với ε đủ nhỏ, hai bên có thể chọn như nhau." (thêm khoảng 14 âm tiết). Câu này theo Nhận xét 06.25, "tại hai điểm dừng", và đáp đúng yêu cầu "ε nhỏ thì hai bên cùng chọn".
6. **Sửa hình, không tốn âm tiết:**
   - Bỏ nhãn cụt "hành vi thu không hơn" trong hình, vì câu dưới hình đã mang ý này.
   - Ô cực đại tô nền vàng, nhãn "mục tiêu đọc". Nền vàng là "phần đổi" so với Sarsa, đúng quy ước.
   - Ô hành vi chọn dùng viền đậm, nhãn "hành vi chọn". Bỏ nét đứt.
7. **Ý đồ của mạch: Monte Carlo lập lại chính sách lúc nào, $1/N$ là gì.** Ở lớp 1:
   - vẽ hai ô "ε cố định", "bảng ổn định", có mũi tên sang "ε-mềm tốt nhất", cùng kiểu mũi tên với thanh chung → $q_*$;
   - thêm "cải thiện sau lượt" (4) và "trung bình mẫu" (4).
8. **Cạnh Sarsa → Q-learning.** Thay "phụ thuộc thăm dò" bằng hai nhãn xếp chồng: "học giá trị hành vi" (5) và "tham lam có thể sai" (5). Như vậy cái hại của việc đánh giá chính sách thăm dò hiện ra ngay trên cạnh.
9. **Trực quan (tùy chọn).** Mỗi khối có một trục bốn vạch chuyển:
   - Monte Carlo: một dấu cập nhật sau vạch cuối;
   - Sarsa và Q-learning: một dấu cập nhật sau mỗi vạch, nối tới ô "hành vi chọn" hoặc ô "mục tiêu đọc".

   Nếu chật thì cho hình chiếm cả bề rộng trang, không thu nhỏ chữ.

Ước lượng sau khi sửa: khoảng 49 + 11 + 14 ≈ 74, dưới trần 80. Người dựng cần đo lại.

### `L06-5-02` — ba phương pháp

Trang đang ở trần 80. Đếm tay theo quy ước mục 1.3 ("Monte Carlo" tính 4 âm tiết), tôi ra khoảng 85. Cần đo lại bằng `deck_lint.py`. Các sửa dưới đây gần như không đổi ngân sách.

1. **Điểm trừ, Liên kết ví dụ–toán: chú giải (3) sai với hàng Monte Carlo.** Đổi thành "(3) mục tiêu: lợi tức cả lượt, hoặc thưởng một bước cộng giá trị kế tiếp chiết khấu." (+6). Bù bằng cách bỏ "lần ghé đầu" khỏi ô mục tiêu của Monte Carlo (−3). Chi tiết lần ghé đầu đã ở mạch 2, còn "cả lượt" vẫn nằm ở cột dữ liệu.
2. **Điểm trừ, Bảng phương pháp và giới hạn: hàng Q-learning không mở giới hạn kế tiếp.** Đổi ô "Giới hạn" của Q-learning thành "cả ba: mỗi cặp một ô riêng" (−2).
   - Đánh đổi Sarsa–Q-learning trỏ ngược về Sarsa, không mở bước nào sau.
   - Đánh đổi đó đã có đủ ở `5-01` (hiện dần 3) và `5-04` (mục 4).
   - Cách viết này nêu một giới hạn cụ thể, không nêu tên bài sau, đúng quyết định của điều phối viên.
3. **Tinh chỉnh.** Ô "Giới hạn" của Sarsa có thể viết "ε cố định: học giá trị của hành vi" (−1), cho khớp nhãn cạnh mới ở `5-01`.
4. **Tài liệu storyboard.** Câu "bốn công thức nội dòng (ba mục tiêu và tiêu đề cột)" đã cũ. Bản hiện tại có $G_t$, $\alpha=1/N$ và hai mục tiêu một bước; tiêu đề cột không còn công thức.

### `L06-5-03` — kết quả chính

1. **Điểm trừ, Cân bằng trực giác–chứng minh.** Hai hàng "Monte Carlo, ε cố định" và "Sarsa, ε cố định" nay giống hệt nhau. Gộp thành một hàng: "Monte Carlo, Sarsa với ε cố định | bảng ổn định | ε-mềm tốt nhất, vì cải thiện không đổi chính sách". Phần âm tiết tiết kiệm được dùng cho lý do (Nhận xét 06.12, 06.19). Sinh viên cũng thấy ngay hai thuật toán có chung điểm dừng.
2. **Tinh chỉnh.** Ô lý do của hàng cải thiện có thể đổi thành "cực đại ≥ trung bình có trọng số". Nếu còn chỗ: "π ε-mềm cho trọng số không âm". Vế sau nối giả thiết ε-mềm với bước chứng minh.
3. **Tài liệu storyboard.**
   - Mục "Mặt trang" ghi "hai hàng cải thiện, rồi ba hàng". Thực tế là một hàng cải thiện và bốn hàng quá trình học, hoặc ba hàng nếu gộp theo ý 1.
   - Mục "Số đếm" còn cả câu của vòng 1 lẫn câu của vòng 2 ("hai hàng cải thiện gộp một"), và câu "ba ở cột công thức" đã cũ.

   Người dựng làm theo mục "Mặt trang", nên dòng cũ sẽ dựng sai hiện dần.

### `L06-5-04` — vấn đề trung tâm

1. **Điểm trừ, Trả lời câu hỏi trung tâm: thiếu điều kiện.**
   - Mục 2 thành "Q-learning hội tụ với giả thiết nền, độ phủ, Robbins–Monro theo cặp; Sarsa thêm GLIE." (+2). Thiếu giả thiết nền thì câu trả lời sai trên ô gộp quan sát (Tình huống 06.1).
   - Mục 4 thành "ε cố định: khi học, Sarsa thu không ít hơn; tắt thăm dò, Q-learning không kém." (+1). Nếu chỉ ghi "cùng ε" thì câu này cũng đọc như đúng với ε giảm dần.
2. **Điểm trừ, Trả lời câu hỏi trung tâm: chưa nói chính sách ε-mềm tốt nhất chưa phải $\pi_*$.** Câu hỏi đòi "chính sách tốt". Mục 3 đọc như một bảo đảm trọn vẹn. Ý "còn kém $\pi_*$, tắt thăm dò mới so được" đã có ở vế cuối mục 4, nên chỉ cần mục 3 bỏ "Với" (−1) để bù ngân sách.
3. **Ngân sách.** Tổng thay đổi khoảng +2, cần đo lại. Nếu vượt thì giữ "giả thiết nền" và "cố định", vì đó là điều kiện. Trường hợp ε nhỏ đã chuyển sang `5-01`.

### `L06-5-05` — câu hỏi tự kiểm tra
Đạt mốc 9. Mỗi câu kiểm một phân biệt:
- câu 1: GLIE khác Robbins–Monro;
- câu 2: giá trị đúng khác trung bình mẫu;
- câu 3: học theo chính sách khác học khác chính sách.

Câu 1 và câu 3 là vận dụng sang tình huống mới. Tinh chỉnh tùy chọn, nếu còn chỗ sau khi đo: nối vào câu 1 "Đổi sang Q-learning thì câu trả lời đổi thế nào?". Câu này kiểm thêm ý "Q-learning không cần GLIE".

### `L06-5-06`
Đạt.

### `L06-5-07`
Đạt. Tinh chỉnh còn từ vòng trước: ghi mục đích cho các mục của chương 16, ví dụ "§16.4, §16.5, §16.8: ba ứng dụng (DRAM, Atari, tàu lượn)".

---

## 5. Câu hỏi cho tác giả

- **`L06-5-02`.** Nếu muốn cột "Giới hạn" của Q-learning giữ cả đánh đổi Sarsa–Q-learning lẫn giới hạn chung "mỗi cặp một ô", trang vượt trần 80. Deck đã 72 trang, nên muốn giữ cả hai thì phải tách bảng sang trang mới hoặc nới trần, tức là trái luật. Vì vậy điểm này không tính điểm. Đề xuất ở mục 4 chọn giữ giới hạn chung trong bảng và để đánh đổi ở `5-01`, `5-04`. Xin tác giả xác nhận thứ tự ưu tiên này.
- **Cần xác nhận, không phải câu hỏi về luật.** Mặt trang `L06-3-07`/`08` và `L06-4-09` đã viết nghĩa của "giả thiết nền" chưa? Mục 1.8 của `storyboard-chung.md` chưa ghi tên này trong danh sách "lần dùng đầu". Nếu chưa có thì cần sửa ở mạch 3, không phải ở mạch 5.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và chuỗi giới hạn kể lại được, nay có cả "không cần $p$"; còn không rút ra được vì sao phải thăm dò và lúc Monte Carlo lập lại chính sách (`L06-5-01`). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: `L06-5-04` định tính, có đánh đổi hai vế; còn thiếu "giả thiết nền", "cố định" ở mục 4, và Sarsa trông như không cần độ phủ. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: mười bước và thứ tự trong mạch đúng; sơ đồ neo vẫn thiếu cạnh đầu, thiếu tên học theo/khác chính sách, và mục "Mặt trang" của `L06-5-03` còn mô tả bản cũ. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ năm cột, ba phương pháp, có $\alpha=1/N$ và hướng hội tụ; giới hạn của hàng Q-learning không mở bước kế tiếp, vì giới hạn chung "mỗi cặp một ô" chỉ ở ghi chú diễn giả. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $R_{t+1}$, $\gamma$, độ phủ đã có nghĩa; chú giải (3) mô tả sai $G_t$ ở hàng Monte Carlo, và $N$ trong $1/N$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: hai lý do đã lên mặt trang (cực đại ≥ trung bình; lợi tức từ nhiều chính sách); điểm dừng với ε cố định còn thiếu dòng "vì". |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: ba câu ở `L06-5-05` kiểm ba phân biệt, có câu khái niệm và câu vận dụng, trả lời được từ bài. |
