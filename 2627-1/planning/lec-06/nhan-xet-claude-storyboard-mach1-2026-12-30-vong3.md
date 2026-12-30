# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `9551930` cộng thay đổi chưa commit; 15 trang (L06-1-05, L06-1-06, L06-1-07, L06-1-10, L06-1-01, L06-1-02, L06-3-06, L06-1-03, L06-1-04, L06-1-08, L06-2-02, L06-1-09, L06-1-11, L06-2-01, L06-2-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 06: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-1-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 06, mạch 1 "Mở đầu" (bản sau chỉnh sửa, vòng 3)

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và mô tả hình dự kiến của 11 trang `L06-1-01` đến `L06-1-11`.

### 1.1. Ý đồ của phần này

Ở Bài 05 em đã học cách ước lượng giá trị của một chính sách cố định từ các lượt, bằng Monte Carlo hay TD(0), mà không cần $p$. Muốn đổi sang chính sách tốt hơn bằng cách chọn tham lam theo bảng $V$ thì lại cần $p$, mà tác tử không có $p$. Mạch này đặt bài toán "tìm chính sách có giá trị gần $v_*$ chỉ từ các lượt" trên xe đua. Mạch cho thấy hai thất bại: bảng $V$ không chọn được hành động, và chọn tham lam theo thưởng trung bình thì kẹt ở giá trị $2$ thay cho $\tfrac72$. Mạch kết thúc ở câu hỏi trung tâm.

Những chỗ em chưa kể lại được:
- **L06-1-05:** dòng "Đầu vào: các lượt; đổi chính sách, không có $p$" không nói ai đổi chính sách và đổi lúc nào. Em không chắc chính sách được đổi trong khi học hay được cho sẵn nhiều chính sách. Điều đó **không rút ra được từ trang chiếu** (L06-1-05).
- **L06-1-05:** em không biết vế "không phải $v_\pi$ cho trước" nói rằng $v_\pi$ được cho sẵn hay đầu ra không phải là bảng giá trị của một chính sách cho trước. **Không rút ra được từ trang chiếu** (L06-1-05).
- **L06-1-05:** hình hai nhánh dùng "Mát", "chậm", "nhanh" khi xe đua chưa được giới thiệu (xe đua xuất hiện ở trang sau). Ở trang này, các tên đó **không rút ra được từ trang chiếu** (L06-1-05).

### 1.2. Các phương pháp xuất hiện

**a) Dự đoán bằng Monte Carlo và TD(0)** (nhắc lại, L06-1-02)
- **Ý tưởng:** sửa giá trị của trạng thái về phía một mục tiêu quan sát được.
- **Cách làm:** quan sát một lượt (Monte Carlo) hay một chuyển (TD(0)), lập mục tiêu, lấy mục tiêu trừ giá trị cũ, rồi cộng một phần của chênh lệch vào giá trị cũ.
- **Vì sao dùng được:** không cần $p$.
- **Giới hạn:** chỉ đánh giá một chính sách cố định. Trang ghi rõ điều này.

**b) Cải thiện tham lam theo bảng $V$** (L06-1-02, L06-1-07)
- **Ý tưởng:** chấm điểm từng hành động bằng thưởng ngay cộng giá trị chiết khấu của các trạng thái kế, lấy trung bình theo $p$, rồi chọn hành động có điểm cao nhất.
- **Trên L06-1-07:** từ Mát, chậm về Mát; nhanh đi về Mát hay sang Nóng, trên cạnh ghi "?". Với xác suất thật thì chọn chậm, với môi trường khác thì chọn nhanh.
- **Kết luận em rút ra:** cùng bảng $V$, lựa chọn đổi theo $p$, nên không có $p$ thì không chọn được.
- **Những chỗ em vướng:**
  - Dòng thứ ba của khối công thức có cùng vế trái $Q_V(\mathrm M,\mathrm{nh})$ với dòng thứ hai nhưng ra số khác ($\tfrac{181}{512}$ và $\tfrac{605}{256}$). Em phải nhìn bảng mới hiểu đó là môi trường khác. Đọc riêng khối công thức thì **không rút ra được** (L06-1-07).
  - Cạnh "chậm" trên cây không có "?". Em hiểu là xác suất của lái chậm đã biết, trái với hình L06-1-06, nơi mọi cạnh đều có "?". **Không rút ra được** vì sao chậm khác nhanh (L06-1-07).
  - Ở L06-1-06, chính sách tối ưu $\pi_1$ lái nhanh ở Mát. Ở L06-1-07, với $p$ thật lại chọn chậm. Em không biết vì sao biết $p$ mà vẫn chọn khác nghiệm tối ưu. Lý do là lá chỉ là ước lượng thô sau hai lượt, nhưng chữ "ước lượng" không có trên trang. **Không rút ra được** (L06-1-07).
  - Môi trường khác có $p(\mathrm M\mid\mathrm M,\mathrm{nh})=1$, trong khi cả hai lượt đều có chuyển Mát → nhanh → Nóng. Vì sao được dùng môi trường không sinh ra được dữ liệu thì **không rút ra được** (L06-1-07).

**c) Tham lam theo thưởng trung bình** (L06-1-08, L06-1-09)
- **Ý tưởng:** ghi một số cho mỗi hành động ở Mát, luôn chọn số lớn nhất.
- **Cách chạy:** hai ô bắt đầu ở $0$. Lần đầu chọn chậm, nhận $+1$, về Mát, ô chậm thành $1$. Ô nhanh không được chọn nên giữ $0$. Từ đó luôn chọn chậm, lượt không kết thúc, giá trị là $2$ so với $\tfrac72$.
- **Vì sao thất bại:** hành động không được thử thì không có dữ liệu để sửa số. Hình có nhãn "không thử".
- **Khác (b) ở chỗ:** có một số theo từng hành động, không cần $p$.
- **Những chỗ em vướng:**
  - Trang không nói hai ô bằng nhau thì chọn thế nào, nên em không loại được phương án C "lần đồng hạng sau" chỉ bằng suy luận. **Không rút ra được** (L06-1-08).
  - Em không biết vì sao bảng ở L06-1-08 là bảng mới toàn số $0$ chứ không phải bảng $V$ vừa học ở L06-1-07, vì không có câu nào nối hai trang. **Không rút ra được** (L06-1-08).
  - Hình chỉ cho trạng thái đã kẹt, không cho diễn biến của bảng (0|0 → 1|0 → 1|0 mãi).
  - Câu cuối "Cùng thưởng 2, hai lần nhanh ở Mát có lợi tức $\tfrac74$, $-3$: cần học lợi tức" bắt em quay lại L06-1-06. Em cũng không thấy câu này liên quan gì đến chỗ kẹt vừa giải. Vì sao "lợi tức khác nhau" dẫn tới "cần học lợi tức" **không rút ra được** (L06-1-09).

**d) Điều khiển Monte Carlo với ε-tham lam, Sarsa, Q-learning** (L06-1-03, L06-1-04)
- Em chỉ biết tên và thứ tự. Monte Carlo chờ hết lượt. Sarsa dùng "mục tiêu một bước theo chính sách". Q-learning "học khác chính sách" và ra đời vì Sarsa "phụ thuộc thăm dò".
- Ở mạch mở đầu, việc không biết cách chạy là chấp nhận được. Nhưng các cụm "phụ thuộc thăm dò" (cái gì phụ thuộc?) và "học khác chính sách" **không rút ra được** (L06-1-04).

**e) DQN** (L06-1-10)
- Em chỉ biết đây là một hệ chơi Atari. Tên DQN và quan hệ với Q-learning **không rút ra được** (L06-1-10).

### 1.3. Các công thức chính

**Quy tắc cập nhật dự đoán** $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$ (L06-1-02)
- $Y-V(s)$ là độ lệch giữa mục tiêu và giá trị cũ.
- $\alpha$ là phần của độ lệch được cộng vào.
- Với Monte Carlo, $Y=G_t$ là lợi tức của lượt. Với TD(0), $Y$ là thưởng vừa nhận cộng $\gamma$ nhân giá trị trạng thái kế.
- Kể lại được.

**Giá trị nhìn trước một bước** $Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$ (L06-1-02)
- $r(s,a)$ là thưởng ngay.
- $p$ là trọng số của từng trạng thái kế; $V(s')$ là giá trị ở trạng thái kế.
- $\gamma$ giảm trọng số của phần tương lai.
- Kết quả là điểm để so hai hành động.
- Kể lại được. Em chỉ nối được "?" trên hình L06-1-07 với $p$ qua tiêu đề cột bảng, vì trong khối công thức $p$ đã bị thay bằng số $\tfrac12$ và $1$.

**Bảo đảm cải thiện** $\pi'\in\arg\max Q_{v_\pi}\Rightarrow v_{\pi'}\ge v_\pi$ (L06-1-02)
- Chọn tham lam theo giá trị đúng của $\pi$ thì không kém $\pi$.
- Bảo đảm này có áp dụng cho bảng $V$ ước lượng ở L06-1-07 hay không thì **không rút ra được** (L06-1-02, L06-1-07).

**Lợi tức** $G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$ (L06-1-06)
- Mỗi thưởng được nhân hệ số giảm một nửa mỗi bước.
- Màu xanh giúp em đoán $\tfrac12,\tfrac14,\tfrac18$ là $\gamma,\gamma^2,\gamma^3$, nhưng trang không viết dạng tổng quát $R_1+\gamma R_2+\dots$.
- Vì sao hai mũi tên (Mát, nhanh) được tô cùng kiểu viền thì đến L06-1-09 em mới biết. Hình phải đọc kèm chữ ở trang khác.

**Ba dòng $Q_V$** (L06-1-07)
- Em hiểu cách thay số: $1+\tfrac12\cdot\tfrac{93}{128}$ cho chậm; $2+\tfrac12(\tfrac12\cdot\tfrac{93}{128}+\tfrac12\cdot(-\tfrac{117}{16}))$ cho nhanh.
- Chỗ vướng của dòng ba đã nêu ở mục 1.2b.

**Giá trị của chính sách luôn chậm** $v_{\pi_{\mathrm{ch}}}(\mathrm M)=1+\tfrac12+\tfrac14+\dots=2<\tfrac72$ (L06-1-09)
- Thưởng $1$ mỗi bước, chiết khấu một nửa, tổng là $2$, thấp hơn giá trị tối ưu.
- Kể lại đầy đủ. Đây là công thức rõ nhất của mạch.

---

## 2. Đối chiếu với các đề xuất vòng trước

| Đề xuất vòng trước | Mức thực hiện | Nhận xét |
|---|---|---|
| L06-1-02: thu hẹp "cải thiện cần $p$" thành "theo bảng $V$"; nêu "chính sách cố định" | **Đạt** | Hai dòng "Nhắc lại:" đúng phạm vi và đúng thứ tự (dự đoán trước, cải thiện sau). Còn 4 ký hiệu nội dòng, đúng trần. |
| L06-1-02: hình nối đầu ra $V$ vào phép nhìn trước, có "?" trên $p$ | **Chưa làm** | Trang vẫn hoàn toàn bằng chữ và công thức, 39/40 âm tiết. |
| L06-1-05: quyền đổi chính sách; tiêu chuẩn theo giá trị | **Một phần** | "giá trị gần $v_*$" đạt. Quyền đổi chính sách thành cụm cụt "đổi chính sách" sau khi bỏ chữ "tự" để bù mật độ. |
| L06-1-05–07: phi ví dụ "có mô hình" hiện dần trên cây | **Chưa làm, và mục "Cụm khái niệm" ghi sai** | Mục "Cụm khái niệm" ghi phi ví dụ nằm ở dòng "Kết luận:" của L06-1-07. Dòng đó hiện chỉ nói "cùng bảng $V$, hai mô hình cho hai lựa chọn". Trên mặt trang không có chữ "có mô hình". |
| L06-1-06: dòng tính $G_0$; viền hai lần (Mát, nhanh) | **Đạt phần lớn** | Có dòng tính và có viền. Viền chưa có nhãn nên chưa tự giải thích. |
| L06-1-07: "Kết luận:" chính xác | **Đạt** | Câu mới đúng điều cây và bảng chứng minh. |
| L06-1-07: "môi trường khác" | **Đạt** | Lý do dùng một môi trường mâu thuẫn với dữ liệu vẫn chỉ ở ghi chú diễn giả. |
| L06-1-07: đường tính ba ô, hiện dần | **Đạt, phát sinh lỗi mới** | Dòng ba trùng vế trái với dòng hai (xem mục 3). |
| L06-1-07: ghi khởi tạo, chữ "ước lượng" | **Làm rồi bỏ** | Vòng 2 có, đến lượt rút mật độ thì bỏ. Đây lại là chữ trả lời câu "vì sao biết $p$ vẫn chọn chậm". |
| L06-1-08: báo "thử lại từ đầu" | **Làm rồi bỏ** | Đã chuyển sang ghi chú diễn giả. Chỗ chuyển L06-1-07 → L06-1-08 lại thiếu lý do. |
| L06-1-08: luật đồng hạng | **Chưa làm** | Phương án C dựa vào luật này. |
| L06-1-09: diễn biến bảng hiện dần | **Chưa làm** | Hình chỉ có trạng thái cuối. |
| L06-1-09: nối thưởng một bước với lợi tức | **Một phần** | Có câu nối, nhưng câu dựa vào trang khác và lập luận nhảy bước. |
| L06-1-09: rút ba dòng loại phương án | **Đạt** | |
| L06-1-04: hình nhỏ, nhãn giới hạn thành câu | **Chưa làm** | "phụ thuộc thăm dò" vẫn là cụm cụt. |
| L06-1-10: làm nổi một quyết định; giải thích DQN | **Chưa làm** | Trang mới 12 âm tiết, còn nhiều chỗ. |
| L06-1-03: dòng 1 "bảng giá trị trạng thái chưa đủ" | **Đạt nguyên văn, nhưng vẫn cụt** | "chưa đủ" mà không nói chưa đủ để làm gì. |
| Đồng bộ storyboard chung §1.3, §1.11 | **Đạt** | §1.8 lại lệch mới (xem mục 6). |

Tóm lại: các đề xuất về nội dung số (kết luận, đường tính, $G_0$) được làm tốt. Các đề xuất về hình (L06-1-02, L06-1-04, L06-1-09, L06-1-10) hầu như chưa làm. Hai chữ then chốt ("ước lượng", "thử lại từ đầu") bị bỏ trong lượt rút mật độ, và chính việc bỏ đó tạo lại hai chỗ phải đoán.

---

## 3. Điểm trừ còn lại và cách sửa

Số âm tiết dưới đây là ước lượng; người viết deck cần đo lại bằng `deck_lint.py`.

### L06-1-05: Bài toán

**Ý đồ của mạch; Mạch dẫn dắt (câu đủ nghĩa).** "Đầu vào: các lượt; đổi chính sách, không có $p$" là cụm cụt. Đây lại đúng là điểm phân biệt bài này với Bài 05.

**Mạch dẫn dắt (khung khái niệm).** "Không phải $v_\pi$ cho trước" được ghi là phi ví dụ. Nhưng bài toán dự đoán của Bài 05 khác bài toán điều khiển ở hai thuộc tính: chính sách cố định ở đầu vào, và bảng $V$ ở đầu ra (ghi chú, đoạn sau Định nghĩa 06.1). Nó không "vi phạm đúng một thuộc tính". Phi ví dụ sạch là "cùng xe đua nhưng biết $p$", tức điều khiển có mô hình: chỉ vi phạm thuộc tính "không có $p$".

Đề xuất, giữ trần 40:
- **Đầu vào:** "các lượt theo chính sách tác tử tự đổi; không có $p$." (khoảng +5 âm tiết)
- **Đầu ra:** "chính sách có giá trị gần $v_*$." Bỏ vế "không phải $v_\pi$ cho trước" (khoảng −5); phi ví dụ chuyển sang hình L06-1-07, xem bên dưới. Trang còn 4 ký hiệu nội dòng.
- **Hình `observed-branch.svg`:** đổi thành sơ đồ tổng quát. Nút "trạng thái $s$"; nhánh liền đậm "hành động đã chọn" tới "thưởng, trạng thái kế"; nhánh đứt mờ "hành động khác" tới "?" kèm nhãn "chưa có dữ liệu". Mọi nhãn ≤ 5 âm tiết, không cộng vào số đếm. Cách này tránh dùng tên Mát, chậm, nhanh trước khi xe đua xuất hiện.

### L06-1-06: Xe đua và hai lượt

**Liên kết ví dụ–toán.** Viết dòng hiển thị bắt đầu bằng dạng tổng quát, vẫn là một công thức hiển thị:
$\tC{G_0}=\tA{R_1}+\tB\gamma\,\tA{R_2}+\tB{\gamma^2}\tA{R_3}+\tB{\gamma^3}\tA{R_4}=\tA2+\tB{\tfrac12}\cdot\tA1+\tB{\tfrac14}\cdot\tA2+\tB{\tfrac18}\cdot(\tA{-10})=\tfrac74$.
Khi đó sinh viên đọc được mỗi phân số xanh là một lũy thừa của $\gamma$.

**Trực quan hóa.** Đặt cạnh hai viền (Mát, nhanh) một nhãn "cùng cặp, thưởng 2" (4 âm tiết, không cộng). Viền tự nói ý của nó mà không cần chờ đến L06-1-09.

### L06-1-07: Bảng $V$ không chọn được hành động (trang cần sửa trước hết)

1. **Mạch dẫn dắt (phi ví dụ), Trực quan hóa.**
   - Cho cây hai trạng thái hiện dần. Trạng thái đầu: nhãn đầu hình "phi mô hình", mọi cạnh "?", kể cả cạnh chậm.
   - Fragment: nhãn đổi thành "có mô hình", các "?" thành $\tfrac12$, $\tfrac12$ và $1$.
   - Nhãn ≤ 5 âm tiết, không tốn số đếm. Đây là phi ví dụ khớp đúng mục "Cụm khái niệm" của storyboard. Nó cũng sửa mâu thuẫn "cạnh chậm không có ?" với L06-1-06.
2. **Liên kết ví dụ–toán.** Bỏ dòng ba trùng vế trái. Khối `aligned` còn hai dòng:
   - $\tD{Q_V(\mathrm M,\mathrm{ch})}=\tA1+\tB{\tfrac12}\cdot\tfrac{93}{128}=\tfrac{349}{256}$
   - $\tD{Q_V(\mathrm M,\mathrm{nh})}=\tA2+\tB{\tfrac12}\bigl[p(\mathrm M\mid\mathrm M,\mathrm{nh})\cdot\tfrac{93}{128}+p(\mathrm N\mid\mathrm M,\mathrm{nh})\cdot(-\tfrac{117}{16})\bigr]$

   Dòng thứ hai chính là công thức trung tâm của mạch ghi ở §1.7 của storyboard chung, nhưng hiện chưa lên mặt trang. Hai giá trị $\tfrac{181}{512}\approx0{,}35$ và $\tfrac{605}{256}\approx2{,}36$ chuyển vào ô bảng (số trong ô không tính). "?" trên hình nối trực tiếp với $p$ trong công thức.
3. **Cân bằng trực giác–chứng minh.** Khôi phục "Nhắc lại: lá ghi ước lượng $\tD V$ của TD(0) sau hai lượt, từ $0$, $\alpha=\tfrac12$." (khoảng +3 âm tiết; tính cả $0$ thì thêm một ký hiệu nội dòng, nên cần mục 4). Chữ "ước lượng" trả lời câu "vì sao với $p$ thật vẫn chọn chậm, khác $\pi_1$".
4. **Mật độ.** Nếu `deck_lint.py` đếm tiêu đề cột bảng là ký hiệu nội dòng thì trang có khoảng 6 ký hiệu, vượt trần 4.
   - Bỏ cột $Q_V(\mathrm M,\mathrm{ch})$ khỏi bảng (hai hàng có cùng giá trị, đã có ở dòng hiển thị).
   - Viết "Kết luận:" là "cùng một bảng, hai mô hình cho hai lựa chọn tham lam khác nhau".
   - Đổi nhãn hàng "môi trường khác" thành "mô hình khác" cho khớp chữ "mô hình" của Kết luận và nhãn hình.

### L06-1-08: Câu hỏi

**Mạch dẫn dắt; Hiểu trực quan thuật toán.** Chuyển ý nối và luật chọn vào ngay hộp câu hỏi:
"**Câu hỏi:** mỗi ô ghi thưởng trung bình đã nhận; luôn chọn ô lớn nhất, đồng hạng chọn đều; lần đầu ra chậm. Khi nào lái nhanh ở Mát?"

Bỏ tiêu đề "Thưởng trung bình" ở góc bảng để bù (khoảng +8 −4, ước chừng 38/40). Câu hỏi tự đủ: sinh viên thấy đây là bảng theo hành động mới, bắt đầu từ $0$, và có luật để loại phương án C.

### L06-1-09: Lời giải

**Trực quan hóa; Hiểu trực quan thuật toán.** Hình `greedy-stuck-deck.svg` thành ba trạng thái hiện dần của cùng bảng hai ô:
- "ban đầu": $0\,|\,0$
- "sau lần 1": $1\,|\,0$, mũi tên vòng chậm đậm
- "mãi về sau": $1\,|\,0$, nhánh nhanh mờ ghi "không thử, không đổi"

Nhãn ≤ 5 âm tiết. Sinh viên thấy nguyên nhân kẹt trước khi đọc đáp án.

**Từ lý thuyết đến thuật toán.** Thay câu cuối bằng một câu dựa vào công thức ngay trên trang: "Ô chậm ghi thưởng 1, giá trị dài hạn là 2: ô theo cặp cần ghi lợi tức." Độ dài tương đương câu cũ. Cặp $\tfrac74$, $-3$ giữ cho mạch 2, nơi nó minh họa lần ghé đầu và phương sai. Trang cũng tách rõ hai bài học: "không thử thì ô không đổi" ở hình (thăm dò), "thưởng một bước khác lợi tức" ở chữ (bảng theo cặp ghi lợi tức).

### L06-1-02: Tiên quyết

**Trực quan hóa; Liên kết ví dụ–toán.** Gắn dấu hỏi lên $p$ trong công thức hiển thị thứ hai: `\underbrace{p(s'\mid s,a)}_{?}`. Không tốn âm tiết, và nối với "?" ở L06-1-05, L06-1-06, L06-1-07.

**Mật độ (39/40, nhắm 30).** "Ký hiệu: $m(s)$" không được dùng ở mạch 1. Theo đúng lý do storyboard đã dùng khi chuyển quy ước trạng thái kết thúc xuống `L06-3-06`, nên chuyển $m(s)$ xuống `L06-2-04`, nơi công thức $\tfrac{\varepsilon}{m(s)}$ dùng nó, nếu trang đó còn chỗ. Trang này còn khoảng 33.

### L06-1-04: Nội dung

**Hiểu trực quan thuật toán (câu đủ nghĩa).** Ba nhãn giới hạn viết thành câu có chủ thể, theo ghi chú §1:
- "Tham lam thuần bị kẹt."
- "Monte Carlo chờ hết lượt."
- "Sarsa học giá trị còn thăm dò."

Trang có trần 80 nên còn chỗ cho các nhãn dài được cộng. "Phụ thuộc thăm dò" hiện cũng lệch chữ "học giá trị thăm dò" của hình trong ghi chú (NT3).

### L06-1-10: Ứng dụng

**Mạch dẫn dắt.** Trang ứng dụng chen giữa thất bại (L06-1-09) và câu hỏi trung tâm (L06-1-11) mà không nối với cả hai. Đổi câu nối thành: "Như xe đua, mỗi hệ chỉ thấy kết quả của hành động đã chọn." (khoảng 14 âm tiết, cả trang còn dưới 30.) Trang lặp lại ý của hình L06-1-05.

**Mọi tên được giải thích ở lần dùng đầu.** Ghi hàng DQN là "chơi Atari (DQN)", cột thuật toán là "mục tiêu Q-learning, mạng nơ-ron" (nhãn dài, được cộng, trang vẫn dưới 40).

### L06-1-03: Mục tiêu

**Câu đủ nghĩa.** Dòng 1 thành "Giải thích vì sao bảng $V$ chưa đủ để chọn hành động." (khoảng 12 âm tiết). Dòng 2: "kiểm lớp ε-mềm" có thể thành "kiểm chính sách ε-mềm" (cùng số âm tiết). Đây chỉ là tinh chỉnh.

---

## 4. Kiểm trình tự NT-RL-14 theo mười bước (một bài toán)

| Bước | Trang | Kết luận |
|---|---|---|
| 1. Bài toán | L06-1-05 | Đúng vị trí, trước ví dụ. Câu "Đầu vào" cần sửa (mục 3). |
| 2. Ví dụ | L06-1-06–09 | Một ví dụ chung, $\gamma=\tfrac12$, hai lượt của Bài 05. Hai mốc thô có số ($Q_V$ đổi theo $p$; $2<\tfrac72$). Không có ví dụ tính tay thứ hai. |
| 3. Ứng dụng có nguồn | L06-1-10 | Đúng vị trí. Nguồn và năm ở ghi chú diễn giả theo quy ước; ghi chú §1.3 có đủ nguồn (Reddy và cộng sự 2016; Ipek và cộng sự 2008; Mnih và cộng sự 2015). |
| 4. Tính chất | L06-2-01–09 | Theo bản đồ: cần $q$ thay $v$, thăm dò, ε-tham lam (ε = 0 là tham lam ở L06-2-05), ε-mềm, Mệnh đề 06.7. L06-2-05 nên trỏ lại hình L06-1-09 như trường hợp ε = 0. |
| 5. Ý tưởng + một cập nhật tính tay | L06-2-10–11 | $G_0=\tfrac74\to Q(\mathrm M,\mathrm{nh})=\tfrac74\to$ xác suất nhanh $\tfrac34$. Được chuẩn bị bởi dòng $G_0$ mới ở L06-1-06. |
| 6. Listing + chạy tay ngay sau | L06-2-12; L06-2-13–14 | Đúng thứ tự theo bản đồ. |
| 7. Cài đặt | L06-2-15 | Đúng. |
| 8. Đánh giá | L06-2-16–19 | Có GLIE, điểm dừng với ε cố định, "không có định lý tổng quát dưới GLIE", chệch–phương sai, chi phí $O(Tm)$. Lý do của Nhận xét 06.12 vẫn ở ghi chú diễn giả (§1.7 chung), nên đưa một dòng lên mặt trang. |
| 9. Cải tiến | L06-3-01…, L06-4-01… | Sarsa mở bằng một số (Q chỉ đổi sau bước thứ tư; dưới $\pi_{\mathrm{ch}}$ không có lượt hoàn chỉnh). Q-learning mở bằng $(\tfrac{33}{17};\tfrac{30}{17})$ so với $(\tfrac{11}4;\tfrac72)$. Cả hai có dòng đổi tô, chạy tay trên cùng lượt và đánh giá. |
| 10. Câu hỏi, bài tập | L06-1-08; L06-2-20/21; L06-3-11/12; L06-4-13/14; tổng hợp L06-4-15–17 có "Lời giải:" | Đúng: mỗi mạch có "Câu hỏi:", bài tổng hợp ở cuối mạch nội dung cuối. |

**Điểm trừ "Mạch dẫn dắt" vì trình tự:** không có chỗ đảo bước. Ba chỗ chuyển còn thiếu lý do trên mặt trang:
- L06-1-07 → L06-1-08: không có câu báo bảng theo hành động mới.
- L06-1-09 → L06-1-10 → L06-1-11: trang ứng dụng không nối vào câu chuyện.
- Khung khái niệm thiếu phi ví dụ đúng một thuộc tính (L06-1-05, L06-1-07).

L06-1-07–09 làm vai mốc thô của ví dụ trước trang ứng dụng; tôi không tính là đưa "tính chất" lên trước "ứng dụng", vì phát biểu tổng quát nằm ở mạch 2.

---

## 5. Ranh giới và giả thiết

- **L06-1-02:** chỉ nhắc lại Monte Carlo, TD(0), $Q_V$, cải thiện chính sách. Không định nghĩa lại. Đạt.
- **Giả thiết** (storyboard chung §1.4, bản đồ):
  - Sarsa cần GLIE, Robbins–Monro theo cặp, mọi cặp cập nhật vô hạn lần.
  - Q-learning cần độ phủ và Robbins–Monro, không cần GLIE.
  - Điều khiển Monte Carlo dưới GLIE không có định lý tổng quát.

  Cả ba khớp ghi chú.
- **So sánh Sarsa và Q-learning:** bản đồ ghi $\tfrac{34}{19}<\tfrac{32}{17}$ kèm $\varepsilon=\tfrac23$ cố định. Khi dựng L06-4-10, cần thêm vế "với ε nhỏ (ví dụ $\tfrac12$, dưới ngưỡng $\tfrac6{11}$) hai bên cùng chọn nhanh ở Mát". Bản đồ chưa ghi vế này cho trang so sánh của mạch 4.
- **L06-1-05:** "Giả thiết: … $\gamma<1$". Ghi chú viết $0\le\gamma<1$. Đây là tinh chỉnh.

## 6. Kiểm số liệu và đồng bộ

- **Số liệu:**
  - Lợi tức $(\tfrac74,-\tfrac12,-3,-10)$ và $(-\tfrac12,-3,-10)$: đúng.
  - Dòng $G_0=2+1\cdot\tfrac12+\tfrac14\cdot2-\tfrac{10}8=\tfrac74$: đúng.
  - TD(0) từ $0$, $\alpha=\tfrac12$: sau lượt 1 là $(\tfrac{27}{16};-\tfrac{37}8)$, sau lượt 2 là $(\tfrac{93}{128};-\tfrac{117}{16})$. Đúng.
  - $\tfrac{349}{256}$, $\tfrac{181}{512}$, $\tfrac{605}{256}$: đúng. $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$: đúng.
  - Điểm dừng Sarsa với $\varepsilon=\tfrac23$: $v(\mathrm M)=\tfrac{32}{17}$, $q(\mathrm M,\cdot)=(\tfrac{33}{17};\tfrac{30}{17})$; hành vi của Q-learning $\tfrac{34}{19}$. Tính lại khớp.
- **Đồng bộ:**
  - Storyboard chung §1.8 vẫn ghi chữ viết tắt được giải thích ở "dòng Ký hiệu: ở L06-1-06". Bản mạch đã chuyển vào chú giải hình. Cần sửa §1.8.
  - Mục "Cụm khái niệm" của mạch ghi phi ví dụ ở "Kết luận:" của L06-1-07, nhưng dòng đó không chứa phi ví dụ. Cần sửa theo mục 3.

---

## 7. Câu hỏi cho tác giả

Các điểm này không tính vào điểm.

1. **L06-1-07, môi trường khác.** Ghi chú (Ví dụ 06.2) dùng $p(\mathrm M\mid\mathrm M,\mathrm{nh})=1$, một mô hình không sinh được hai lượt đã quan sát. Lấy $p(\mathrm M\mid\mathrm M,\mathrm{nh})=\tfrac78$ thì mô hình vẫn khớp dữ liệu (cả hai chuyển đều có xác suất dương) và vẫn đổi lựa chọn: $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac78\cdot\tfrac{93}{128}-\tfrac18\cdot\tfrac{117}{16}\bigr)=\tfrac{3811}{2048}\approx1{,}86>1{,}36$, nên chọn nhanh. Ngưỡng đổi lựa chọn là $p\approx0{,}75$. Sửa như vậy phải đổi ghi chú (NT3). Tác giả có muốn đổi không?
2. **L06-1-03, L06-1-04.** Tên Sarsa, Q-learning, "học khác chính sách", ε-mềm xuất hiện ở trang Mục tiêu và Nội dung trước khi được giải thích. Hai trang này có được miễn yêu cầu "mọi tên được giải thích ở lần dùng đầu" không?
3. **L06-1-11.** Trang "Vấn đề trung tâm" đặt ở cuối mạch 1 (theo deck 05) thay vì ngay sau "Nội dung" như thứ tự liệt kê của khung mở đầu. Tôi không trừ điểm; xin tác giả xác nhận cách đặt này.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L06-1-02 nêu đủ hai giới hạn của Bài 05 và L06-1-05 có tiêu chuẩn theo giá trị, nhưng "đổi chính sách" ở L06-1-05 còn cụt, nên mục Kể lại chưa đủ. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: sinh viên kể được vì sao tham lam kẹt, nhưng thiếu luật đồng hạng (L06-1-08), diễn biến bảng (L06-1-09) và nghĩa của "phụ thuộc thăm dò" (L06-1-04). |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự mười bước đúng, nhưng chỗ chuyển L06-1-07 → 08 và L06-1-09 → 10 thiếu lý do, và khung khái niệm thiếu phi ví dụ đúng một thuộc tính. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình ở L06-1-05, 06, 07, 09 mang ý chính, nhưng L06-1-02 vẫn chỉ có chữ, hình L06-1-09 tĩnh và viền ở L06-1-06 phải đọc kèm trang khác. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: đã có dòng tính $G_0$ và đường tính ba ô, nhưng "?" chưa nối với $p$ trong công thức, và dòng ba của L06-1-07 trùng vế trái nên ý 3 chưa trọn. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: kết luận L06-1-07 đã chính xác và $v_{\pi_{\mathrm{ch}}}=2$ có dòng chứng minh, nhưng chữ "ước lượng" bị bỏ nên việc chọn chậm dưới $p$ thật không được giải thích. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: hai nhu cầu (số theo cặp, thăm dò) đã hình thành cho mạch 2, nhưng câu "cần học lợi tức" ở L06-1-09 dựa vào trang khác và nhảy bước. |
