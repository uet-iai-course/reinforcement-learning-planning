# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 11 trang (L06-5-00, L06-5-07, L06-5-01, L06-5-02, L06-5-03, L06-2-15, L06-3-06, L06-4-08, L06-5-04, L06-5-05, L06-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Nhận xét storyboard Bài 06, mạch 5 "Tổng kết" (bản sau chỉnh sửa)

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L06-5-00`–`L06-5-07`.*

### 1.1. Ý đồ của phần này

Câu hỏi của bài là: khi không biết hàm động lực, làm sao tìm một chính sách tốt từ các lượt tương tác (hộp "Câu hỏi:" ở `L06-5-04`). Em được học ba cách. Cả ba cùng học một bảng giá trị cho từng cặp trạng thái–hành động bằng cùng một quy tắc "đi một phần khoảng cách tới mục tiêu", và chỉ khác nhau ở mục tiêu (`L06-5-02`). Phần tổng kết đi từ chuỗi ba thuật toán, trong đó giới hạn của thuật toán trước mở ra thuật toán sau (`L06-5-01`). Tiếp theo là bảng cách cập nhật, rồi bảng kết quả kèm giả thiết (`L06-5-03`), rồi câu trả lời có điều kiện (`L06-5-04`), cuối cùng là câu hỏi tự kiểm tra.

Hai ý không rút ra được từ trang chiếu (`L06-5-01`):
- Vì sao phải học giá trị **từng cặp** mà không học giá trị trạng thái như bài trước. Khối bài toán chỉ có hai ô "chậm", "nhanh" ghi "chưa biết". Cạnh từ bài toán sang Monte Carlo không có nhãn, nên không thấy ý "chọn hành động theo $q$ thì không cần đọc $p$".
- Vì sao phải thăm dò, tức vì sao dùng chính sách ε-tham lam. Sơ đồ neo ở mở đầu có nhãn "tham lam thuần bị kẹt", sơ đồ tổng kết thì không có.

### 1.2. Các phương pháp

**Cải thiện tham lam và ε-tham lam (`L06-5-03`).**
- *Ý tưởng:* nếu biết đúng giá trị hành động của chính sách hiện tại thì chọn hành động có giá trị lớn nhất. Bản ε-tham lam vẫn giữ một phần ε để thăm dò.
- *Bảo đảm:* chính sách mới không kém chính sách cũ, với điều kiện chính sách cũ ε-mềm, chính sách mới dựng theo giá trị đúng và dùng cùng ε.
- Hai điều sau **không rút ra được từ trang chiếu** `L06-5-03`: chính sách ε-tham lam chia xác suất thế nào, và vì sao bất đẳng thức đúng. Câu "cực đại không nhỏ hơn trung bình có trọng số" chỉ nằm ở ghi chú diễn giả.
- Hai hàng "tham lam" và "ε-tham lam" đứng riêng. Em không thấy hàng thứ nhất là trường hợp ε = 0 của hàng thứ hai.

**Điều khiển Monte Carlo (`L06-5-01`–`L06-5-03`).**
- *Ý tưởng:* chơi hết một lượt, lấy lợi tức thật ở lần ghé đầu của mỗi cặp làm mục tiêu cho ô của cặp đó.
- *Các bước:* chơi một lượt; chờ lượt kết thúc; với mỗi cặp ghé lần đầu, kéo ô về phía lợi tức theo bước học; lặp lại.
- *Vì sao giải được bài toán:* dùng lợi tức quan sát được, không cần biết hàm động lực.
- *Bảo đảm:* với ε cố định, nếu bảng ổn định thì được chính sách ε-mềm tốt nhất; với GLIE thì chưa có định lý.
- **Không rút ra được từ trang chiếu:**
  - Bước học của Monte Carlo là bao nhiêu. Công thức chung có $\alpha$, còn hàng Monte Carlo không nói $\alpha=1/N$ (`L06-5-02`).
  - Sau mỗi lượt, chính sách được lập lại thế nào. Em chỉ đoán được qua cụm "sau mỗi lượt Monte Carlo" trong câu hỏi 2 của `L06-5-05`.
  - Vì sao với GLIE lại chưa có định lý (`L06-5-03`).
  - Trên hình, ba dòng "ε cố định", "bảng ổn định", "ε-mềm tốt nhất" xếp ngang hàng, nên em không biết dòng nào là điều kiện, dòng nào là kết luận (`L06-5-01`).

**Sarsa (`L06-5-01`–`L06-5-04`).**
- *Ý tưởng:* cập nhật ngay sau mỗi chuyển. Mục tiêu là phần thưởng một bước cộng giá trị có chiết khấu của cặp kế tiếp mà chính sách thật sự chọn.
- *Các bước:* làm một hành động; nhận phần thưởng và trạng thái mới; chọn hành động kế tiếp theo chính sách đang dùng; đọc ô của cặp kế tiếp; kéo ô hiện tại về phía mục tiêu.
- *Khác Monte Carlo:* không chờ hết lượt (nhãn cạnh "chờ hết lượt").
- *Bảo đảm:* hội tụ về $q_*$ khi có giả thiết nền, Robbins–Monro theo cặp và GLIE. Với ε cố định, nếu ổn định, bảng là giá trị của chính sách ε-tham lam theo chính nó.
- **Không rút ra được từ trang chiếu:**
  - Học giá trị của chính sách đang thăm dò thì có hại gì. Hệ quả "chính sách tham lam theo bảng đó có thể không tối ưu" không có trên trang nào (`L06-5-01`, `L06-5-02`).
  - "Bộ năm" gồm những gì (`L06-5-02`).

**Q-learning (`L06-5-01`–`L06-5-04`).**
- *Ý tưởng:* mục tiêu đọc ô lớn nhất của hàng kế tiếp, không đọc ô mà hành vi chọn, nên bảng học giá trị tối ưu dù hành vi vẫn thăm dò.
- *Các bước:* như Sarsa, nhưng không cần hành động kế tiếp ("bộ bốn"). Em lấy cực đại của hàng kế tiếp.
- *Khác Sarsa:* bỏ được sự phụ thuộc vào thăm dò (nhãn cạnh "phụ thuộc thăm dò").
- *Bảo đảm:* hội tụ về $q_*$ khi có giả thiết nền, Robbins–Monro theo cặp và độ phủ.
- **Không rút ra được từ trang chiếu:**
  - "Độ phủ" nghĩa là gì: chỉ có tên (`L06-5-01`, `L06-5-03`, `L06-5-04`). "Giả thiết nền" cũng vậy.
  - Q-learning có hội tụ cả khi ε cố định hay không (`L06-5-04`).
  - "Hành vi thu không hơn": không hơn ai, trong điều kiện nào (`L06-5-01`). Câu "khi học, hành vi không thu nhiều hơn Sarsa" ở `L06-5-02` đọc như một khẳng định không điều kiện.
  - Sau khi tắt thăm dò thì bên nào tốt hơn.

### 1.3. Các công thức chính

- **$Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha[Y_t-Q(S_t,A_t)]$ (`L06-5-02`).** (1) là ước lượng cũ; (2) là bước học, cho biết đi bao xa; (3) là mục tiêu. Hiệu trong ngoặc cho biết ước lượng thấp hay cao hơn mục tiêu, và ô được kéo một phần $\alpha$ của khoảng đó. Kể lại được.
- **Ba mục tiêu (`L06-5-02`).**
  - $G_t$ lần ghé đầu: lợi tức của cả phần lượt còn lại.
  - $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$: thưởng một bước cộng giá trị cặp kế tiếp được chọn. Phần được chọn có tô nền.
  - $R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$: thay ô được chọn bằng ô lớn nhất.
  - Trên trang, $R_{t+1}$ và $\gamma$ chỉ được phân biệt bằng màu, không có chú giải chữ. Em hiểu được nhờ nhớ bài trước, chứ **không rút ra được từ trang chiếu** `L06-5-02`.
- **$\pi'(s)\in\arg\max_a q_\pi(s,a)$ và $v_{\pi'}\ge v_\pi$ (`L06-5-03`).** Công thức thứ nhất chọn một hành động có giá trị lớn nhất. Công thức thứ hai nói chính sách mới không kém chính sách cũ. Hai điều **không rút ra được** (`L06-5-03`): bất đẳng thức đúng ở mọi trạng thái, và lý do nó đúng.
- **$Q_t\to q_*$ (`L06-5-03`).** Bảng ở bước $t$ tiến tới giá trị hành động tối ưu khi đủ các giả thiết ghi ở cột giữa. Kể lại được, trừ nghĩa của "độ phủ" và "giả thiết nền".

---

## 2. Các đề xuất của nhận xét trước đã được thực hiện thế nào

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| `L06-5-00`: rút ba cụm khóa | Làm đúng nguyên văn | Tốt. Ba cụm là kiến thức thu được, không gợi ý ba điều kiện dùng chung. |
| `L06-5-01`: đặt điều kiện chung một lần dưới hai thuật toán một bước, điều kiện riêng ở từng khối | Làm | Tốt. Thanh chung "giả thiết nền" và "Robbins–Monro theo cặp" có mũi tên tới $q_*$; "thêm GLIE" và "thêm độ phủ" đặt ở khối riêng. |
| `L06-5-01`: Monte Carlo có điều kiện "ε cố định, bảng ổn định" | Làm một nửa | Ba dòng xếp ngang hàng, không có mũi tên từ điều kiện tới kết luận như ở thanh chung. Thiếu dòng "GLIE: chưa có định lý", nên sinh viên dễ suy theo đối xứng rằng Monte Carlo cũng hội tụ với GLIE. |
| `L06-5-01`: đổi nhãn thành "Hành vi khi thăm dò có thể thu ít hơn" | Đổi khác | "Hành vi thu không hơn" đúng chiều (Nhận xét 06.25) nhưng là cụm cụt: thiếu vật so sánh (Sarsa) và điều kiện (cùng ε cố định, tại điểm dừng). |
| `L06-5-01`: vẽ một lượt và lúc cập nhật trong khối Monte Carlo và khối Sarsa | Chưa làm | "Chờ hết lượt" chỉ là chữ trên cạnh, không thấy qua hình. |
| `L06-5-01`: bỏ câu nối | Làm | Đúng. |
| Đổi chỗ bảng phương pháp và bảng kết quả | Làm | Tốt. Sinh viên thấy mục tiêu trước rồi mới thấy điều kiện hội tụ. |
| Bảng phương pháp: công thức chung có ba nhãn | Làm | Tốt. Chú giải (1)–(3) đủ nghĩa. |
| Bảng phương pháp: khôi phục cột "Bảo đảm", "Giới hạn"; bỏ "Điều kiện dừng" | Làm | Đúng TB32. |
| Bảng phương pháp: mục tiêu một bước viết đủ $R_{t+1}$, $\gamma$ | Làm | Tốt. Còn thiếu chú giải chữ cho hai số hạng tô màu (xem `L06-5-02` ở mục 4). |
| Bảng phương pháp: dùng công thức nội dòng thứ tư cho $\alpha=1/N(s,a)$ của Monte Carlo | Chưa làm | Công thức nội dòng thứ tư được dùng cho tiêu đề cột $Y_t$, vốn đã có nhãn (3) ở công thức hiển thị. |
| Bảng phương pháp: tô nền phần đổi, giữ hàng Sarsa khi hiện Q-learning | Làm | Tốt. |
| Bảng kết quả: hàng ε-tham lam "theo giá trị đúng, cùng ε" | Làm | Đúng Mệnh đề 06.7. |
| Bảng kết quả: Monte Carlo với GLIE chưa có định lý | Làm, sai chỗ | Cụm "GLIE: chưa có định lý" nằm trong hàng tên "Monte Carlo, ε cố định": nhãn hàng và nội dung mâu thuẫn. |
| Bảng kết quả: giải thích $\tilde\pi$ | Làm tốt | Bỏ ký hiệu, viết "giá trị của ε-tham lam theo chính bảng". |
| Bảng kết quả: ghi "mọi cặp cập nhật vô hạn lần" cho Q-learning | **Không có trên mặt trang** | Mục "Số đếm" của `L06-5-03` ghi đã làm, nhưng mặt trang chỉ có "độ phủ". Hai câu khác của mục đó cũng không khớp mặt trang: "dựng theo giá trị đúng" và "với GLIE chưa có định lý". |
| Bảng kết quả: hai dòng trực giác | Chuyển sang ghi chú diễn giả | Người chấm và sinh viên không thấy. Điểm trừ "Cân bằng trực giác–chứng minh" vẫn còn. |
| Bảng kết quả: gộp hai hàng hội tụ, giảm công thức nội dòng | Làm | Đúng (4 công thức nội dòng). |
| `L06-5-04`: thêm "tham lam theo $q_*$ cho $\pi_*$" | Làm | Tốt. Thêm "nếu ổn định" cho Monte Carlo cũng tốt. |
| `L06-5-04`: hình nhỏ một hàng giá trị, mũi tên từ ô lớn nhất | Chưa làm | Không bắt buộc. |
| `L06-5-05`: sửa câu 1 và câu 3 | Làm nguyên văn | Tốt. |
| `L06-5-06`: rút tên hàng | Làm | Tốt. |
| `L06-5-07`: gắn mục đích đọc | Làm | Tốt. |
| Tiêu đề "Tổng kết: …" để được trần 80 | Làm | `L06-5-01`–`L06-5-05` đều có tiêu đề "Tổng kết: …". |
| Toàn bài: bài cuối mạch 2 lấy từ tệp bài tập | Làm | `L06-2-21` dùng 06.7 (`storyboard-chung.md`, mục đầu). |

**Kết luận.** Phần lớn đề xuất đã được thực hiện, kể cả hai điểm trừ chính (cột "Giới hạn" và đủ ba mục tiêu). Còn bốn chỗ hở:
- Dòng trực giác chuyển vào ghi chú diễn giả, nên vẫn không có trên mặt trang.
- Nhãn so sánh thành tích còn cụt.
- Mục "Số đếm" của `L06-5-03` ghi những sửa chưa có trên mặt trang.
- Cạnh đầu của sơ đồ neo mất ý "cần $q$, cần thăm dò".

---

## 3. Kiểm trình tự NT-RL-14 của toàn bài

Phần này đối chiếu bảng 1.5 và bản đồ mạch của `storyboard-chung.md` với ghi chú. Mặt trang của mạch 1–4 không có trong thư mục, nên những chỗ chỉ kiểm được qua bảng ánh xạ đều ghi rõ.

| Bước | Trang | Kết quả kiểm |
|---|---|---|
| 1. Bài toán: tìm $\pi_*$ không cần mô hình | `L06-1-05` | Đúng. |
| Giới hạn Bài 05 để lại | `L06-1-07`; dòng "Nhắc lại:" ở `L06-1-02` | Ý "cải thiện theo $v$ cần $p$" có hình riêng. Ý "dự đoán chỉ đánh giá chính sách cố định" chỉ thấy ở cột "Đầu vào" của bản đồ mạch, cần kiểm trên mặt trang mạch 1. |
| 2. Ví dụ chung: xe đua, $\gamma=\tfrac12$, hai lượt | `L06-1-06`–`L06-1-09` | Đúng, có mốc $2$ so với $\tfrac72$. |
| 3. Ứng dụng có nguồn | `L06-1-10` | Đúng chỗ. Nguồn ở ghi chú diễn giả. `L06-5-07` nay ghép công trình với ứng dụng, đã đỡ hơn. |
| 4. Tính chất: cần $q$, phải thăm dò, cải thiện trong lớp ε-mềm | `L06-2-01`–`L06-2-09` | Đúng thứ tự. Quan hệ "ε = 0 là tham lam" ở `L06-2-05`, "ε-tham lam là trường hợp riêng của ε-mềm" ở `L06-2-06`. |
| 5. Ý tưởng kèm một cập nhật tính tay | `L06-2-10`, `L06-2-11` | Đúng. |
| 6. Listing, ngay sau là chạy tay hiện dần | `L06-2-12` → `L06-2-13`, `L06-2-14` | Đúng. |
| 7. Cài đặt | `L06-2-15` | Đúng. |
| 8. Đánh giá: điểm dừng với ε cố định, GLIE, chệch–phương sai, chi phí | `L06-2-16`–`L06-2-19` | Đúng; ghi rõ không có định lý cho Monte Carlo dưới GLIE (Nhận xét 06.12). |
| 9a. Sarsa: giới hạn có số → ý tưởng → dòng đổi → chạy tay cùng lượt → đánh giá | `L06-3-01`–`L06-3-10` | Đúng. Con số giới hạn: "Q chỉ đổi sau bước thứ tư". |
| 9b. Q-learning, cùng khuôn | `L06-4-01`–`L06-4-12` | Đúng. Con số giới hạn: $\tfrac{33}{17}$ so với $\tfrac{30}{17}$. Quan hệ $b=\pi$ ở `L06-4-02`. |
| 10. "Câu hỏi:" mỗi mạch; bài tập cuối mạch; bài tổng hợp có lời giải cuối mạch nội dung cuối | `L06-2-20`/`21`, `L06-3-11`/`12`, `L06-4-13`/`14`, `L06-4-15`–`17` | Đúng. Bài cuối mạch lấy từ tệp bài tập (06.7, 06.10, 06.11). |
| Tổng kết | `L06-5-00`–`L06-5-07` | Đúng khung TB32: sơ đồ neo → bảng phương pháp → bảng kết quả → trả lời → tự kiểm tra. |

Hai điểm cần kiểm, không trừ điểm vì không thấy được mặt trang:
- **`L06-4-12` và `L06-5-02`.** `L06-4-12` là trang "so sánh" ba thuật toán. Nếu nó đã có cột bảo đảm và giới hạn thì `L06-5-02` lặp lại. `L06-5-02` cần khác `L06-4-12` ít nhất ở cột "Giới hạn" và hàng Monte Carlo.
- **"Giả thiết nền" và "độ phủ".** Hai tên này không có trong danh sách "lần dùng đầu trên mặt trang" (mục 1.8 của `storyboard-chung.md`). Nếu chúng chỉ nằm ở ghi chú diễn giả của `L06-3-07`/`L06-3-08` và `L06-4-09`, thì mạch 5 dùng tên chưa giải thích. Khi đó trang dùng tên lần đầu phải viết nghĩa ra, và mục 1.8 phải bổ sung hai tên này.

**Điểm trừ, tiêu chí Mạch dẫn dắt, ở `L06-5-01`.** Trình tự toàn bài đúng mười bước. Riêng sơ đồ neo của tổng kết bỏ mất cạnh đầu (bài toán → Monte Carlo), nên sơ đồ ở mở đầu (`L06-1-04`, ba nhãn cạnh) và sơ đồ ở tổng kết (hai nhãn) không khớp. Bước 4 của trình tự (cần $q$, phải thăm dò) không được gom lại ở cuối bài.

---

## 4. Góp ý theo trang

### `L06-5-00` — Tổng kết
Đạt. Không góp ý.

### `L06-5-01` — Tổng kết: chuỗi ba thuật toán

Trang này còn khoảng 74 âm tiết dư so với trần 80 (đo được ≈ 6). Đây là chỗ đặt các ý đang thiếu mà không phải thêm trang.

1. **Điểm trừ, Ý đồ của mạch và Mạch dẫn dắt: cạnh bài toán → Monte Carlo không có nhãn.** Thêm hai nhãn, giống sơ đồ mở đầu:
   - "cần giá trị từng cặp" (5 âm tiết);
   - "tham lam thuần bị kẹt" (5 âm tiết).

   Trong khối bài toán, thêm một dòng nhỏ dưới hàng hai ô: "không đọc hàm động lực" (6 âm tiết, tính đủ).
2. **Điểm trừ, Trả lời câu hỏi trung tâm: lớp 1 (Monte Carlo) thiếu quan hệ điều kiện → kết luận và thiếu dòng về GLIE.** Vẽ hai ô "ε cố định", "bảng ổn định" có mũi tên sang ô "ε-mềm tốt nhất", cùng kiểu mũi tên với thanh chung → $q_*$. Dưới đó thêm một dòng mờ "GLIE: chưa có định lý" (6 âm tiết). Muốn có cả lý do thì thêm "lợi tức từ nhiều chính sách" (7 âm tiết). Dòng này đưa ý của Nhận xét 06.12 lên mặt trang.
3. **Điểm trừ, Bảng phương pháp và giới hạn, Cân bằng trực giác–chứng minh: nhãn "hành vi thu không hơn" là cụm cụt và thiếu điều kiện.** Thay bằng hai nhãn:
   - "cùng ε cố định: hành vi thu không hơn Sarsa" (11 âm tiết);
   - "tắt thăm dò: chính sách tối ưu" (7 âm tiết).

   Như vậy trang nói đủ cả hai mặt của Nhận xét 06.25 và không ngầm khẳng định "Q-learning tốt hơn".
4. **Điểm trừ, Liên kết ví dụ–toán: "thêm độ phủ" chỉ có tên.** Đổi thành "độ phủ: mọi cặp cập nhật vô hạn lần" (9 âm tiết).
5. **Điểm trừ, quy ước hình: ô hành vi chọn vẽ nét đứt.** Theo mục 1.6 của `storyboard-chung.md`, nét đứt là "nhanh". Dùng nét đứt cho "ô hành vi chọn" là dùng một tín hiệu cho hai nghĩa. Thay bằng nền vàng kèm nhãn "hành vi chọn" (4 âm tiết). Ô cực đại giữ vòng khoanh, nhãn "cực đại".
6. **Trực quan hóa (chưa làm từ lần trước).** Mỗi khối thuật toán thêm một trục thời gian nhỏ gồm bốn vạch chuyển, không có số:
   - Monte Carlo: một dấu cập nhật sau vạch cuối.
   - Sarsa: một dấu cập nhật sau mỗi vạch, mỗi dấu nối tới ô "hành động được chọn" của hàng kế tiếp.
   - Q-learning: cùng trục như Sarsa, dấu cập nhật nối tới ô "cực đại".

   Khi đó nhãn "chờ hết lượt" và "phụ thuộc thăm dò" thành điều nhìn thấy được trên hình. Nếu 900 px không đủ chỗ thì cho hình chiếm cả bề rộng trang, không thu nhỏ chữ.
7. **Tinh chỉnh.** Đổi "phụ thuộc thăm dò" thành "giá trị theo hành vi thăm dò" (7 âm tiết) để nhãn có chủ ngữ. Chân hình "dữ liệu riêng từng cặp" nên đổi thành câu "một ô không học từ ô khác" (7 âm tiết).

Tổng số âm tiết các nhãn dài hơn 5 sau khi sửa vào khoảng 55–60, dưới trần 80. Người dựng cần đo lại.

### `L06-5-02` — Tổng kết: ba phương pháp

1. **Điểm trừ, Liên kết ví dụ–toán: $R_{t+1}$ và $\gamma$ chỉ có màu.** Mục 1.6 của chính storyboard chung quy định "màu không bao giờ là kênh duy nhất". Nối thêm vào chú giải: "trong mục tiêu: thưởng một bước, chiết khấu" (≈ 9 âm tiết).
2. **Điểm trừ, Bảng phương pháp và giới hạn: Monte Carlo thiếu bước học.** Đổi tiêu đề cột "Mục tiêu $Y_t$" thành "Mục tiêu (3)". Nhãn (3) của công thức hiển thị đã gắn $Y_t$, nên không mất nghĩa. Công thức nội dòng được giải phóng dùng cho ô "$\tC{G_t}$, lần ghé đầu, $\alpha=1/N$". Gộp như vậy vẫn là bốn công thức nội dòng, và trang nêu được quan hệ "trung bình mẫu là bước học $1/N$".
3. **Điểm trừ, Bảng phương pháp và giới hạn: giới hạn của Q-learning không có điều kiện và không mở cải tiến kế tiếp.** Viết lại hai ô "Giới hạn":
   - Sarsa: "ε cố định: đánh giá chính sách đang thăm dò" (ngắn hơn bản hiện tại 2–3 âm tiết).
   - Q-learning: "cùng ε cố định: hành vi thu không hơn Sarsa; mỗi cặp một ô riêng".

   Vế sau là giới hạn chung của cả bài, nêu dưới dạng một giới hạn cụ thể, không nêu tên bài sau. Quyết định của điều phối viên cho phép cách này.
4. **Tinh chỉnh.** Ô "Bảo đảm" của Sarsa ghi "hội tụ với GLIE", không nói hội tụ về đâu. Đổi thành "thêm GLIE: về giá trị tối ưu". Chữ "thêm" nhắc rằng còn thanh điều kiện chung đã thấy ở `L06-5-01`.
5. **Ngân sách âm tiết.** Bản hiện tại đo được 76. Ý 1 và ý 3 cộng khoảng 12 âm tiết. Bù bằng cách rút ô "Bảo đảm" của Monte Carlo thành "ε cố định: ε-mềm tốt nhất", vì "bảng ổn định" có nguyên văn ở `L06-5-03`, và bằng ý 3 cho hàng Sarsa. Người dựng đo lại; nếu vẫn vượt 80 thì chuyển vế "mỗi cặp một ô riêng" sang chân hình `L06-5-01`.

### `L06-5-03` — Tổng kết: kết quả chính và điều kiện hội tụ

1. **Điểm trừ, Mạch dẫn dắt: cụm "GLIE: chưa có định lý" nằm trong hàng "Monte Carlo, ε cố định".** Tách thành hàng riêng "Monte Carlo với GLIE | — | chưa có định lý", đặt ngay dưới hàng hội tụ để sinh viên so ba thuật toán trên cùng một tiêu chí.
2. **Điểm trừ, Cân bằng trực giác–chứng minh: gộp hai hàng cải thiện để có chỗ cho dòng lý do.** Một hàng: "Cải thiện ε-tham lam (ε = 0: tham lam) | $\pi$ ε-mềm, $\pi'$ theo $q_\pi$ đúng, cùng ε | $v_{\pi'}\ge v_\pi$ ở mọi trạng thái". Mệnh đề 06.7 đúng với $0\le\varepsilon<1$. Với ε = 0 thì lớp ε-mềm là mọi chính sách, nên hàng gộp vẫn đúng. Hàng này cũng thực hiện yêu cầu của tác giả về quan hệ tổng quát–riêng. Dòng chữ được giải phóng (khoảng 7 âm tiết, cộng một công thức nội dòng) dùng cho fragment "**Ý tưởng chứng minh:** cực đại không nhỏ hơn trung bình có trọng số". Nếu vượt trần, chuyển dòng này thành nhãn ở `L06-5-01`, dưới khối Monte Carlo.
3. **Điểm trừ, Liên kết ví dụ–toán: "độ phủ" chỉ có tên.** Nếu áp dụng ý 4 của `L06-5-01` thì trang này giữ "độ phủ". Nếu không thì viết "Q-learning thêm độ phủ (mọi cặp cập nhật vô hạn lần)".
4. **Tài liệu storyboard.** Sửa mục "Số đếm" của trang cho khớp mặt trang. Hiện mục này ghi "mọi cặp cập nhật vô hạn lần", "dựng theo giá trị đúng", "với GLIE chưa có định lý", nhưng mặt trang không có các cụm đó. Người dựng deck sẽ làm theo mục "Mặt trang", nên những chỗ ghi ở mục "Số đếm" sẽ mất.
5. **Tinh chỉnh.** Hàng "Sarsa, ε cố định" có thể nói thêm "tức ε-mềm tốt nhất" (Nhận xét 06.19). Khi đó sinh viên thấy hai hàng ε cố định có cùng một kết luận.

### `L06-5-04` — Tổng kết: vấn đề trung tâm

1. **Điểm trừ, Trả lời câu hỏi trung tâm: câu trả lời không có sự đánh đổi Sarsa–Q-learning.** Câu hỏi là tìm một chính sách *tốt*. Theo ghi chú, "tốt" có hai nghĩa: tốt trong khi học và tốt sau khi học. Mặt trang chưa có câu nào về điều này, nên sinh viên dễ rút ra "Q-learning luôn tốt hơn vì không cần GLIE". Đề xuất bốn mục:
   - "Học giá trị từng cặp, không cần hàm động lực; tham lam theo $q_*$ cho $\pi_*$."
   - "Q-learning hội tụ về $q_*$ với giả thiết nền, độ phủ và Robbins–Monro theo cặp; Sarsa cần thêm tham lam trong giới hạn."
   - "Với ε cố định, nếu bảng ổn định, Monte Carlo và Sarsa cho chính sách ε-mềm tốt nhất."
   - "Cùng ε cố định, hành vi của Sarsa khi học thu không ít hơn; tắt thăm dò thì chính sách của Q-learning không kém. Với ε nhỏ, hai bên có thể chọn như nhau."

   Bản này có ba công thức nội dòng và vẫn bốn mục. Mục 3 gộp hai thuật toán có cùng điểm dừng (Nhận xét 06.8, 06.19). Mục 2 thêm "giả thiết nền" cho khớp thanh chung ở `L06-5-01`.
2. **Điểm trừ, Liên kết ví dụ–toán: "ô lân cận" không có nghĩa trên bảng.** Trạng thái Mát và Nóng không có quan hệ lân cận. Đổi dòng hiện dần cuối thành "Một ô không học từ dữ liệu của ô khác, nên mọi cặp phải được thử."
3. **Ngân sách.** Trang đang đo đúng 80. Bản đề xuất dài hơn chừng 15 âm tiết. Nếu vượt thì bỏ dòng hiện dần cuối, vì sau khi sửa `L06-5-01`, chân hình đã mang ý này. Không thêm trang.

### `L06-5-05` — Tổng kết: câu hỏi tự kiểm tra

Đạt mốc 9. Ba câu lần lượt kiểm ba phân biệt:
1. Điều kiện thăm dò khác điều kiện bước học.
2. Giá trị đúng khác trung bình mẫu.
3. Học theo chính sách khác học khác chính sách.

Cả ba trả lời được từ những gì đã học.

- **Tinh chỉnh.** Ở câu 3, "mà giữ nguyên mục tiêu" có thể hiểu là "giữ nguyên mục đích học". Đổi thành "mà không phải sửa công thức mục tiêu".
- **Tùy chọn.** Nếu sau khi đo còn chỗ, thêm câu 4 về sự đánh đổi: "Cùng ε cố định lớn, hành vi của thuật toán nào thu nhiều hơn khi học, và chính sách nào tốt hơn sau khi tắt thăm dò?" Không bắt buộc, vì bài tổng hợp 06.6(d) đã kiểm ý này.

### `L06-5-06` — Bài tập về nhà
Đạt. Thứ tự bài khớp ghi chú: 06.4 cần cả Sarsa và Q-learning, 06.5 cần Định lý 06.24, nên hai bài nằm ở hàng 4 là đúng. Tinh chỉnh: tiêu đề cột "Mục" đổi thành "Mạch", vì số 2, 3, 4 trùng với số mạch.

### `L06-5-07` — Tài liệu tham khảo
Đạt. Tinh chỉnh: mục Sutton và Barto có thể ghi mục đích cho các chương 16 ("§16.4, §16.5, §16.8: ba ứng dụng"), như hai mục cuối đã làm.

---

## 5. Câu hỏi cho tác giả

Mọi điểm trừ ở trên đều sửa được trong các luật cố định, chủ yếu bằng cách dùng phần âm tiết còn dư của `L06-5-01`. Không có điểm trừ nào phải ghi riêng ở mục này.

Một việc cần tác giả xác nhận, không phải câu hỏi về luật: "giả thiết nền" và "độ phủ" đã được viết nghĩa trên mặt trang `L06-3-07`/`L06-3-08` và `L06-4-09` chưa? Nếu chưa, cần sửa ở mạch 3 và mạch 4 chứ không phải ở mạch 5.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy mục đích và chuỗi giới hạn, nhưng ý "cần $q$, phải thăm dò" và bước lập lại chính sách của Monte Carlo không rút ra được từ `L06-5-01`. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: `L06-5-04` định tính, có điều kiện và có cách lấy $\pi_*$, nhưng thiếu sự đánh đổi khi học và sau khi học, và mục 3 không có "giả thiết nền". |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự toàn bài và thứ tự hai bảng đúng; còn cạnh đầu của sơ đồ neo không có nhãn và cụm GLIE đặt sai hàng ở `L06-5-03`. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ năm cột và ba phương pháp; giới hạn của Q-learning ở `L06-5-02` thiếu điều kiện, không mở giới hạn chung, và Monte Carlo thiếu bước học. |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức chung và ba mục tiêu có nghĩa; còn $R_{t+1}$, $\gamma$ chỉ có màu ở `L06-5-02`, "độ phủ" chỉ có tên, và "ô lân cận" không có nghĩa trên bảng. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: hai dòng lý do vẫn chỉ ở ghi chú diễn giả, nên $v_{\pi'}\ge v_\pi$ và "Monte Carlo với GLIE chưa có định lý" không có lý do trên mặt trang. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: ba câu ở `L06-5-05` kiểm ba phân biệt, có câu khái niệm và câu vận dụng; còn tinh chỉnh lời câu 3. |
