# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `07da43e` cộng thay đổi chưa commit; 65 trang (L06-1-11, L06-5-04, L06-1-03, L06-1-07, L06-2-01, L06-2-09, L06-2-20, L06-2-21, L06-2-10, L06-2-15, L06-3-02, L06-3-06, L06-3-11, L06-4-04, L06-4-08, L06-4-01, L06-4-03, L06-4-10, L06-4-16, L06-2-16, L06-2-19, L06-3-07, L06-3-10, L06-4-09, L06-2-13, L06-2-14, L06-3-05, L06-4-07, L06-4-13, L06-4-14, L06-2-17, L06-3-08, L06-2-06, L06-1-02, L06-1-04, L06-5-01, L06-5-02, L06-5-03, L06-2-11, L06-3-04, L06-4-11, L06-1-05, L06-1-06, L06-1-08, L06-1-09, L06-1-10, L06-3-01, L06-3-03, L06-4-02, L06-4-05, L06-2-12, L06-4-06, L06-4-12, L06-3-12, L06-2-04, L06-2-08, L06-2-18, L06-3-09, L06-2-02, L06-2-03, L06-1-01, L06-2-00, L06-3-00, L06-4-00, L06-5-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 06, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo nhận xét storyboard Bài 06 — Điều khiển phi mô hình

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung dự kiến lên mặt trang và mô tả hình trong `storyboard-cac-mach.md`. Các kiến thức đã học ở Bài 02–05 được coi là tiên quyết.*

### 1.1. Ý đồ của cả bài

Ở Bài 05, em đã học được giá trị của một chính sách từ các lượt tương tác, nhưng vẫn chưa biết cách tìm chính sách tốt hơn khi thiếu mô hình môi trường. Bài này chuyển sang học giá trị của từng hành động, đồng thời giữ khả năng thử những hành động chưa được đánh giá đúng. Từ cách học sau mỗi lượt, bài tiến tới cách học ngay sau mỗi chuyển, rồi tách chính sách dùng để lấy dữ liệu khỏi chính sách muốn học.

### 1.2. Các phương pháp và thuật toán

#### Tham lam không thăm dò — `L06-1-08`–`L06-1-09`

**Ý tưởng.** Ghi lại kết quả trung bình của từng hành động và luôn chọn hành động đang có số lớn nhất.

Em thực hiện như sau.

- Ban đầu, mọi hành động đều có giá trị bằng không.
- Nếu nhiều hành động bằng nhau, em chọn ngẫu nhiên một hành động.
- Sau khi nhận thưởng, em sửa trung bình phần thưởng của hành động vừa chọn.
- Lần sau, em chọn hành động có trung bình lớn nhất.

Cách này cho phép chọn hành động mà không cần biết xác suất chuyển. Nhưng nếu lần đầu em lái chậm ở Mát, hành động đó luôn nhận thưởng dương, còn lái nhanh giữ nguyên số không. Em sẽ lái chậm mãi và không phát hiện được phương án tốt hơn.

Em hiểu vì sao cần thăm dò. Tuy nhiên, vì sao cùng một chữ \(Q\) lúc này đo phần thưởng một bước, sang `L06-2-02` lại đo lợi tức sau cả lượt, **không rút ra được từ trang chiếu** (`L06-1-08`, `L06-2-02`).

#### Cải thiện chính sách ε-tham lam — `L06-2-01`–`L06-2-09`

**Ý tưởng.** Ưu tiên hành động tốt nhất đang biết, đồng thời dành một phần xác suất để mọi hành động còn cơ hội được thử.

Em thực hiện như sau.

- Xem hàng giá trị hành động của trạng thái hiện tại.
- Chia đều phần xác suất dành cho thăm dò cho tất cả hành động.
- Chia phần còn lại cho những hành động tốt nhất.
- Nếu biết đúng giá trị hành động của chính sách hiện tại, em có thể lập chính sách mới theo cách trên.
- Đánh giá lại chính sách mới rồi tiếp tục cải thiện đến khi chính sách không đổi.

Cách này giải quyết chỗ kẹt của tham lam thuần. Em hiểu rằng khi giữ nguyên phần xác suất bắt buộc dành cho tất cả hành động, dồn phần còn lại vào hành động tốt nhất sẽ có lợi hơn chia phần đó tùy ý.

Với mức thăm dò bằng một nửa, chính sách cuối vẫn kém chính sách tối ưu vì còn phải thăm dò.

Có hai điều em chưa tự giải thích được.

- Tại sao ở vòng thứ hai chính sách chuyển từ ưu tiên chậm sang ưu tiên nhanh ở Mát, **không rút ra được từ trang chiếu** (`L06-2-09`).
- Vì sao tác tử không biết mô hình mà lại có các giá trị chính xác để thực hiện những vòng này, **không rút ra được từ trang chiếu** (`L06-2-01`, `L06-2-09`).

#### Điều khiển Monte Carlo — `L06-2-10`–`L06-2-21`

**Ý tưởng.** Dùng trung bình lợi tức quan sát được của từng cặp trạng thái–hành động để thay cho giá trị hành động chính xác.

Em thực hiện như sau.

- Khởi tạo bảng giá trị và các bộ đếm.
- Sinh một lượt bằng cách chọn hành động ε-tham lam theo bảng hiện có. Giữ nguyên bảng giá trị trong lượt.
- Khi lượt kết thúc, tính lợi tức từ từng thời điểm. Nếu lượt bị cắt, bỏ lượt đó.
- Duyệt lượt từ đầu. Với mỗi cặp, chỉ lấy lợi tức ứng với lần xuất hiện đầu tiên.
- Tăng bộ đếm của cặp và sửa trung bình của ô tương ứng.
- Dùng bảng vừa sửa để chọn hành động trong lượt tiếp theo.

Khác với cách cải thiện vừa học, em không cần tính giá trị hành động từ mô hình. Khác với Monte Carlo của Bài 05, em ghi theo cặp và thay đổi chính sách trong quá trình học.

Em thấy rõ ở lượt đầu, cặp Mát–nhanh xuất hiện hai lần nhưng chỉ nhận lợi tức của lần đầu. Sau lượt thứ hai, lợi tức âm làm ô này giảm xuống thấp hơn ô Mát–chậm. Chính sách tham lam vì thế đổi lại.

Em cũng hiểu một giới hạn quan trọng. Nếu lượt không kết thúc thì em không có lợi tức đầy đủ để thực hiện cập nhật.

Vì sao bỏ những lượt bị cắt có thể làm số trung bình sai lệch, **không rút ra được từ trang chiếu** (`L06-2-15`, `L06-2-19`).

#### Sarsa — `L06-3-01`–`L06-3-12`

**Ý tưởng.** Thay phần lợi tức chưa quan sát được bằng giá trị ước lượng của hành động mà chính sách thực sự sẽ chọn tiếp.

Em thực hiện như sau.

- Chọn hành động đầu tiên theo chính sách đang dùng.
- Thực hiện hành động, nhận thưởng và quan sát trạng thái kế tiếp.
- Nếu chưa kết thúc, chọn luôn hành động sẽ thực hiện tiếp.
- Dùng phần thưởng vừa nhận và giá trị của cặp kế tiếp để lập mục tiêu.
- Sửa ô của cặp vừa thực hiện về phía mục tiêu đó.
- Thực hiện đúng hành động đã chọn trước và lặp lại.

Nếu xe đã quá nhiệt, em chỉ dùng phần thưởng cuối. Nếu dừng vì hết ngân sách bước, em vẫn dùng giá trị ước lượng của cặp kế tiếp.

Sarsa giải quyết việc phải chờ hết lượt của Monte Carlo. Vì hành động kế tiếp được chọn theo chính sách đang dùng, nó học cả hậu quả của những lần thăm dò.

Em đọc được trên hình rằng khi tăng mức thăm dò đủ cao, Sarsa chuyển sang ưu tiên lái chậm ở Mát. Nhưng chuỗi nguyên nhân khiến **việc thăm dò ở Nóng làm thay đổi lựa chọn ở Mát** chưa hiện rõ, **không rút ra được từ trang chiếu** (`L06-3-09`, `L06-4-01`).

#### Q-learning — `L06-4-01`–`L06-4-10`

**Ý tưởng.** Vẫn lấy dữ liệu bằng một chính sách có thăm dò, nhưng khi tính mục tiêu thì giả sử ở trạng thái kế tiếp sẽ chọn hành động tốt nhất.

Em thực hiện như sau.

- Chọn và thực hiện hành động bằng chính sách sinh dữ liệu.
- Quan sát phần thưởng và trạng thái kế tiếp.
- Đọc giá trị lớn nhất trong hàng của trạng thái kế tiếp.
- Dùng giá trị đó cùng phần thưởng để lập mục tiêu rồi sửa ô vừa thực hiện.
- Sau khi cập nhật, mới chọn hành động tiếp theo.
- Khi đánh giá chính sách đã học, tắt thăm dò và chọn tham lam.

Khác Sarsa, Q-learning có thể cập nhật trước khi biết hành động kế tiếp mà tác tử thực sự thực hiện. Vì nó dùng giá trị lớn nhất, em thấy được liên hệ với phương trình Bellman tối ưu.

Ở chuyển thứ ba của lượt đầu, xe sắp lái nhanh ở Nóng. Sarsa dùng ô nhanh, còn Q-learning dùng ô chậm vì ô này lớn hơn. Đây là lần đầu hai bảng bắt đầu khác nhau.

Em hiểu được vì sao hai thuật toán có thể cho kết quả khác khi đang học và sau khi tắt thăm dò. Nhưng kết luận khi nào hai thuật toán cho cùng lựa chọn và khi nào một bên thu được nhiều hơn chưa được nói nhất quán, **không rút ra được từ trang chiếu** (`L06-4-00`, `L06-4-10`, `L06-4-16`, `L06-5-01`).

#### Sarsa kỳ vọng — `L06-4-11`

**Ý tưởng.** Thay việc lấy giá trị của một hành động kế tiếp được rút ngẫu nhiên bằng trung bình giá trị của tất cả hành động theo xác suất chọn chúng.

Em đọc hàng kế tiếp, nhân từng giá trị với xác suất của hành động tương ứng, cộng lại, rồi dùng kết quả để tính mục tiêu và cập nhật ô hiện tại.

Sarsa lấy một hành động, Sarsa kỳ vọng xét cả phân phối, Q-learning lấy cực đại. Em có thể kể lại ba cách đọc cùng một hàng.

Vì sao mục tiêu ở giữa trục số bằng \(73/32\), và lợi ích của việc lấy trung bình so với lấy một mẫu, **không rút ra được từ trang chiếu** (`L06-4-11`).

### 1.3. Em hiểu các công thức chính như thế nào?

#### Giá trị nhìn trước một bước — `L06-1-02`, `L06-1-07`

\[
Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s').
\]

- \(r(s,a)\) là phần thưởng ngay khi thực hiện hành động.
- \(V(s')\) là giá trị của mỗi trạng thái có thể tới.
- \(p(s'\mid s,a)\) cho biết mỗi giá trị đó phải được tính với trọng số bao nhiêu.
- \(\gamma\) làm giảm phần đóng góp của tương lai.

Em cộng phần thưởng hiện tại với giá trị tương lai trung bình đã chiết khấu, rồi so các hành động. Cùng bảng \(V\), thay xác suất chuyển có thể làm quyết định đổi từ chậm sang nhanh.

Em hiểu hai dấu hỏi trên cây chính là thông tin còn thiếu.

#### Cải thiện theo giá trị hành động — `L06-2-01`

\[
\max_a q_\pi(s,a)\geq
\sum_a\pi(a\mid s)q_\pi(s,a)=v_\pi(s).
\]

Mỗi ô cho em biết kết quả kỳ vọng nếu chọn hành động đó trước rồi tiếp tục theo chính sách cũ. Trung bình có trọng số của cả hàng là giá trị hiện tại. Chọn ô lớn nhất cho kết quả nhìn trước không thấp hơn trung bình ấy.

Ở Mát, em so \(29/17\) với \(19/17\), chọn chậm. Làm tương tự ở Nóng cho chính sách luôn chậm.

#### Xác suất ε-tham lam — `L06-2-04`–`L06-2-06`

\[
\pi_\varepsilon(a\mid s)=
\frac{\varepsilon}{m(s)}
+(1-\varepsilon)
\frac{\mathbf1\{a\in\mathcal G_Q(s)\}}
{|\mathcal G_Q(s)|}.
\]

- Phần đầu là xác suất tối thiểu của mỗi hành động.
- Phần sau chỉ dành cho những hành động đạt giá trị lớn nhất.
- Mẫu số của phần sau chia đều phần khai thác khi đồng hạng.
- Cộng hai phần cho xác suất thực sự dùng để chọn hành động.

Với hai hành động và mức thăm dò bằng một nửa, mỗi hành động nhận trước một phần tư. Hành động tốt nhất nhận thêm một nửa, tổng cộng ba phần tư.

Em hiểu vì sao xác suất chọn hành động kém hơn không bằng chính tham số thăm dò.

#### Cải thiện trong lớp ε-mềm — `L06-2-07`–`L06-2-09`

\[
w(a)=\frac{\pi(a\mid s)-\varepsilon/m(s)}{1-\varepsilon}.
\]

Em trừ phần xác suất tối thiểu rồi chuẩn hóa phần còn lại thành một phân phối. Chính sách cũ chia phần còn lại theo phân phối đó. Chính sách mới dành phần ấy cho các hành động tốt nhất.

Ở Mát, thay trọng số chọn đều bằng ba phần tư cho chậm và một phần tư cho nhanh làm giá trị nhìn trước tăng từ \(48/34\) lên \(53/34\).

Em hiểu vì sao một lần cải thiện không làm giảm giá trị. Vì sao khi chính sách không đổi nữa thì nó tốt nhất trong toàn bộ lớp ε-mềm, **không rút ra được từ trang chiếu** (`L06-2-09`, `L06-2-18`).

#### Cập nhật Monte Carlo — `L06-2-11`–`L06-2-14`

\[
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+
\frac1{N(S_t,A_t)}[G_t-Q(S_t,A_t)].
\]

Ô cũ là ước lượng trước khi nhận mẫu. Lợi tức là kết quả thực tế sau lần ghé đầu của cặp. Hiệu giữa hai số đo mức cần sửa. Nghịch đảo số lần cập nhật cho biết lấy bao nhiêu phần của mức sửa ấy.

Ở lượt đầu, tổng các phần thưởng sau chiết khấu bằng \(7/4\). Ở lượt sau, cùng ô nhận \(-3\), nên trung bình mới bằng \(-5/8\).

Đây là công thức em tự kể lại được rõ nhất.

#### GLIE và điều kiện bước học — `L06-2-16`–`L06-2-17`, `L06-3-07`

Với GLIE, em phải kiểm hai việc. Mỗi cặp còn được thử mãi và xác suất chọn hành động không tham lam phải tiến về không.

Tích ở `L06-2-17` dùng để xét khả năng bỏ qua một hành động từ một lần ghé trở đi. Nếu tích có chặn trên bằng không thì em không thể bỏ mãi hành động đó.

Với Robbins–Monro,

\[
\sum_n\alpha_n(s,a)=\infty,\qquad
\sum_n\alpha_n(s,a)^2<\infty.
\]

Em biết phải kiểm hai tổng riêng cho từng ô. Em nhận ra bước học nghịch đảo bộ đếm thỏa cả hai, bước hằng vi phạm tổng thứ hai, còn bộ đếm thời gian chung có thể làm tổng thứ nhất hữu hạn.

Tuy nhiên, vì sao phải kiểm hai tổng này và vì sao lập luận về GLIE cần trạng thái được ghé đủ nhiều, **không rút ra được từ trang chiếu** (`L06-2-17`, `L06-3-07`).

#### Mục tiêu Sarsa và sai số TD — `L06-3-02`–`L06-3-05`

\[
Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1}),\qquad
\delta_t=Y_t-Q(S_t,A_t).
\]

Phần thưởng là kết quả vừa quan sát. Ô kế tiếp là phần tương lai chưa quan sát được, có chiết khấu. Hiệu giữa mục tiêu và ô hiện tại cho biết phải tăng hay giảm ước lượng. Bước học quyết định mức thay đổi.

Ở chuyển đầu, mục tiêu bằng \(2\), ô cũ bằng \(0\), bước học bằng một nửa nên ô mới bằng \(1\). Chuyển sau đã dùng được ngay giá trị \(1\) này.

#### Mục tiêu Q-learning — `L06-4-04`–`L06-4-07`

\[
Y_t=R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a').
\]

Em giữ phần thưởng và hệ số chiết khấu của Sarsa, nhưng đọc ô lớn nhất ở hàng kế tiếp.

Ở chuyển thứ ba lượt đầu, hàng Nóng có hai số \(3/4\) và \(0\). Mục tiêu Q-learning bằng \(19/8\), còn Sarsa dùng hành động nhanh nên mục tiêu bằng \(2\). Từ cùng ô cũ bằng \(1\), hai giá trị mới lần lượt là \(27/16\) và \(3/2\).

#### Khung mục tiêu chung — `L06-4-11`

\[
Y_t=R_{t+1}+
\gamma\sum_{a'}\pi(a'\mid S_{t+1})Q(S_{t+1},a').
\]

Chính sách đích cung cấp trọng số cho từng ô của hàng kế tiếp. Lấy trung bình theo chính sách ε-tham lam cho Sarsa kỳ vọng. Dồn trọng số vào cực đại cho Q-learning. Rút một hành động theo phân phối cho Sarsa.

Em hiểu các số hạng nhưng thiếu dòng nối từ hàng giá trị và hàng xác suất tới kết quả trên trục số.

#### Điểm dừng và thành tích — `L06-3-09`, `L06-4-10`, `L06-4-14`–`L06-4-16`

Em hiểu cách kiểm điểm dừng của Sarsa. Giả sử một chính sách, tính giá trị hành động của nó, rồi kiểm xem lập chính sách ε-tham lam từ bảng đó có cho lại chính sách ban đầu hay không.

Em cũng hiểu cần đo riêng hành vi còn thăm dò và chính sách đã tắt thăm dò.

Tuy nhiên, nguồn gốc của các hệ số \(1/4\) trong phương trình Bellman ở lời giải, cũng như cách nhận được \(34/19\) ở trường hợp thứ hai, **không rút ra được từ trang chiếu** (`L06-1-06`, `L06-4-14`–`L06-4-16`).

---

## 2. Nhận xét chung về mạch truyện

**Nên giữ nguyên thứ tự năm mạch.** Đây là điểm mạnh chính của storyboard. Ba thuật toán cùng trả lời một bài toán, mỗi thuật toán sau xử lý một giới hạn cụ thể đã thấy ở thuật toán trước.

Chuỗi dẫn dắt hiện tại có thể kể lại rất tự nhiên.

> Bảng giá trị trạng thái chưa đủ để quyết định khi thiếu mô hình.
> Bảng giá trị hành động giúp quyết định, nhưng cần thăm dò để học đủ.
> Monte Carlo học được từ lượt, nhưng phải chờ hết lượt.
> Sarsa học ngay, nhưng tính cả rủi ro của hành vi thăm dò.
> Q-learning tách hành vi lấy dữ liệu khỏi chính sách tham lam muốn học.

Điểm đáng giữ nhất là việc sử dụng lại cùng hai lượt xe đua. Sinh viên có thể quan sát một thay đổi nhỏ trong cách tính mục tiêu dẫn tới hai bảng giá trị khác nhau.

**Điểm yếu lớn nhất nằm ở việc chuyển qua lại giữa ba loại kết quả.**

- Giá trị chính xác, được người phân tích tính từ mô hình.
- Bảng ước lượng của tác tử sau một số hữu hạn lượt.
- Điểm dừng hoặc giới hạn lý thuyết của thuật toán.

Ba loại kết quả này xuất hiện đan xen ở `L06-1-06`, `L06-2-09`, `L06-2-14`, `L06-2-18`, `L06-3-09`, `L06-4-07`, `L06-4-10`. Sinh viên có thể đọc đúng từng trang nhưng vẫn tưởng rằng hai lượt đã đủ để suy ra nghiệm tối ưu hoặc nghiệm tại điểm dừng.

### 2.1. Câu hỏi, đầu ra và liên kết của từng mạch

#### Mạch 1 — Mở đầu

**Câu hỏi cần hình thành:** Khi chỉ quan sát kết quả của các hành động đã thực hiện, làm cách nào để tìm chính sách tối ưu?

**Đầu ra cần có:** Hai lượt xe đua, hai giới hạn của phương pháp cũ và hai nhu cầu mới là bảng theo cặp và thăm dò.

`L06-1-05`–`L06-1-09` làm tốt nhiệm vụ này. Hai con số \(2\) và \(7/2\) tạo được động cơ học rõ ràng.

**Điểm trừ — Ý đồ của mạch, `L06-1-05`, `L06-1-11`, `L06-5-04`.** Câu hỏi trung tâm hiện dùng “một chính sách tốt”, trong khi đích tối ưu và mức bảo đảm khác nhau của ba thuật toán là trọng tâm của bài. Nên làm rõ đích ngay từ đầu, đồng thời giữ khả năng chỉ đạt gần tối ưu khi dữ liệu hữu hạn.

Đề xuất câu hỏi dùng thống nhất ở mở đầu và tổng kết:

> **Câu hỏi:** Khi không biết hàm động lực, làm thế nào để học một chính sách tiến tới tối ưu chỉ từ tương tác?

`L06-1-11` chỉ giữ hộp câu hỏi theo NT11. Chuyển câu nối hiện có về kết luận `L06-1-09` hoặc sử dụng nó ở `L06-2-01`.

#### Mạch 2 — Điều khiển Monte Carlo

**Câu hỏi cần giải quyết:** Làm thế nào để vừa đánh giá từng hành động từ lượt vừa cải thiện chính sách mà vẫn tiếp tục thăm dò?

**Đầu ra cần có:** Quy tắc ε-tham lam, điều kiện cải thiện, thuật toán Monte Carlo, bảng sau hai lượt và giới hạn của bảo đảm.

Đây là mạch có cấu trúc lý thuyết tốt nhất. Đặc biệt, `L06-2-07`–`L06-2-11` đi được từ mệnh đề cải thiện đến nhu cầu thay giá trị chính xác bằng ước lượng mẫu.

**Điểm trừ — Mạch dẫn dắt, `L06-2-09`, `L06-2-14`, `L06-2-18`.** Storyboard đã đặt cạnh nhau một hiện tượng rất đáng dạy nhưng chưa khai thác. Khi đánh giá đúng, giá trị tăng qua các vòng. Khi học từ hai lượt, chính sách tham lam lại đổi từ \(\pi_1\) về \(\pi_{\mathrm{ch}}\).

Nên dùng chính sự đảo chiều này làm kết luận của chạy tay và mở phần đánh giá:

> Sau lượt 2, chính sách tham lam đổi từ nhanh sang chậm ở Mát. Bảng mẫu chưa thỏa giả thiết của mệnh đề cải thiện.

Như vậy, sinh viên hiểu ngay lý do phải học phần hội tụ.

#### Mạch 3 — Sarsa

**Câu hỏi cần giải quyết:** Có thể sửa bảng ngay khi nhận một chuyển, kể cả khi lượt không kết thúc hay không?

**Đầu ra cần có:** Mục tiêu một bước, thứ tự chọn hành động và cập nhật, điều kiện hội tụ, giới hạn khi giữ thăm dò.

`L06-3-01` là một trang chuyển mạch tốt. Hình ba ô Monte Carlo cùng được sửa sau chuyển thứ tư đối chiếu với Sarsa sửa từng ô có sức giải thích cao. Việc dùng chính sách luôn chậm, có giá trị bằng \(2\) nhưng không có lượt hoàn chỉnh, còn làm rõ sự cần thiết của cải tiến.

**Điểm trừ — Ý đồ của mạch, `L06-3-09`–`L06-4-01`.** Sinh viên thấy Sarsa chọn chậm khi mức thăm dò tăng nhưng chưa thấy lý do kinh tế của quyết định đó. Nên kết mạch bằng hệ quả trực tiếp của việc tính cả hành động thăm dò ở Nóng. Đây là động cơ tự nhiên để tách chính sách hành vi và chính sách đích.

#### Mạch 4 — Q-learning

**Câu hỏi cần giải quyết:** Có thể học giá trị tối ưu trong khi chính sách sinh dữ liệu vẫn tiếp tục thăm dò hay không?

**Đầu ra cần có:** Phân biệt hành vi và đích, mục tiêu cực đại, điều kiện độ phủ, sự khác nhau giữa thành tích khi học và sau khi học.

`L06-4-01`–`L06-4-07` có liên kết tốt. Câu hỏi `L06-4-13` còn kiểm tra đúng bản chất phương pháp bằng cách thay đổi một hành động kế tiếp trong khi giữ nguyên chuyển đang xét.

**Điểm trừ — Mạch dẫn dắt, `L06-4-10`–`L06-4-16`.** Sau khi đã đến kết quả đối chiếu quan trọng nhất, bài chuyển sang Sarsa kỳ vọng, quay lại bảng so sánh ba thuật toán rồi lặp lại bảng thành tích trong bài tổng hợp. Nhịp kết mạch bị phân tán.

Nên đổi thứ tự trong cụm đánh giá thành:

`L06-4-09` → `L06-4-11` → `L06-4-12` → `L06-4-10` → `L06-4-13` → bài tập.

Ở `L06-4-10`, trình bày cơ chế và kết luận có điều kiện. Dành bảng bốn kết quả số cho `L06-4-16`.

#### Mạch 5 — Tổng kết

**Câu hỏi cần giải quyết:** Với dữ liệu và yêu cầu đang có, nên dùng mục tiêu cập nhật nào và có thể tin vào bảo đảm nào?

**Đầu ra cần có:** Một cách chọn phương pháp, câu trả lời có điều kiện và giới hạn chung của biểu diễn bảng.

`L06-5-04` trả lời khá đúng câu hỏi mở đầu. `L06-5-05` có cả kiểm tra khái niệm lẫn vận dụng với dữ liệu cũ.

**Điểm trừ — Ý đồ của mạch, `L06-5-01`–`L06-5-04`, `storyboard-chung.md` §2.** Bản đồ mạch hứa nêu giới hạn chung của bảng, nhưng mặt trang chưa thực sự đưa ra kết luận này.

Nên kết phần trả lời bằng một câu:

> Mỗi cặp cần dữ liệu riêng. Học ở một ô chưa giúp sửa các ô lân cận.

Câu này cũng tạo được điểm kết cho cả bài mà không cần nêu tên hay số hiệu bài tiếp theo.

---

## 3. Kiểm trình tự NT-RL-14 theo mười bước

Theo cách đánh số trong `storyboard-chung.md` §1.5, listing và chạy tay thuộc cùng bước 6.

1. **Bài toán — Đạt về vị trí.** `L06-1-05` đứng trước ví dụ. Cần làm rõ hơn mục tiêu tối ưu như đề xuất ở trên.

2. **Ví dụ — Đạt.** `L06-1-06`–`L06-1-09` sử dụng đúng xe đua, \(\gamma=1/2\), hai lượt của Bài 05 và mốc tham lam không thăm dò.

3. **Ứng dụng thực tế có nguồn — Đạt về vị trí, chưa đủ trên mặt trang.** `L06-1-10` có bốn ứng dụng nhưng hình dự kiến chưa gắn từng ứng dụng với nguồn tương ứng.

4. **Tính chất — Đạt.** `L06-2-01`–`L06-2-09` giải thích nhu cầu học theo cặp, nhu cầu thăm dò và cải thiện trong lớp ε-mềm. Cần bổ sung điều kiện của một số kết luận.

5. **Ý tưởng kèm cập nhật tính tay — Đạt.** `L06-2-10`–`L06-2-11` có vòng đánh giá–cải thiện và phép tính cụ thể từ lượt đầu.

6. **Thuật toán và chạy tay hiện dần — Đạt.** `L06-2-12` đứng ngay trước `L06-2-13`, `L06-2-14`. Các hàm con có tên, mỗi hàng chạy tay ứng với một thao tác có thể kiểm tra.

7. **Cài đặt — Đạt về vị trí.** `L06-2-15` đặt sau chạy tay, không có đoạn mã. Cần sửa giả thiết về độ dài lượt và hệ quả của việc bỏ lượt.

8. **Đánh giá — Đạt về thành phần.** `L06-2-16`–`L06-2-19` có GLIE, điểm dừng, chệch–phương sai và chi phí. Cần phân biệt rõ bảo đảm có điều kiện với định lý hội tụ.

9. **Cải tiến — Đạt cấu trúc vòng rút gọn.** Sarsa mở bằng giới hạn có số ở `L06-3-01`, đi qua ý tưởng, dòng đổi, chạy tay và đánh giá ở `L06-3-02`–`L06-3-10`. Q-learning thực hiện tương tự ở `L06-4-01`–`L06-4-12`. Không cần thêm một vòng đầy đủ cho hai cải tiến.

10. **Câu hỏi và bài tập — Đạt một phần.** Các câu hỏi nhanh có ở `L06-2-20`, `L06-3-11`, `L06-4-13`. Bài tổng hợp có lời giải ở đúng cuối mạch nội dung cuối, `L06-4-14`–`L06-4-16`. Tuy nhiên, bài tập độc lập cuối mỗi mạch chưa hoàn toàn khớp yêu cầu về nguồn và vị trí.

### Các điểm trừ về Mạch dẫn dắt

- **`L06-1-10`, `L06-5-07`.** Bước ứng dụng có nguồn chưa tự đọc được trên mặt trang. Gắn trực tiếp tên tác giả và năm với hàng tương ứng của hình. Có thể rút còn hai ứng dụng tiêu biểu để giữ mật độ.
- **`L06-2-21`, `L06-5-06`.** Bài 06.2 thuộc phần bài tập trong ghi chú. Luật yêu cầu trang cuối mạch lấy một bài từ tệp bài tập. Theo chính bảng phân công hiện tại, nên thay bằng bài phù hợp trong 06.7 hoặc 06.9, ưu tiên bài buộc sinh viên thực hiện điều khiển Monte Carlo.
- **`L06-4-13`–`L06-4-16`, `L06-5-06`.** Mạch 4 chỉ có bài tổng hợp 06.6 kèm lời giải. Cần phân biệt với bài tập độc lập không có lời giải trên mặt trang. Có thể dành một trang cho 06.11 ngay trước bài tổng hợp. Bài tổng hợp vẫn là phần cuối.
- **`L06-5-03`, `storyboard-cac-mach.md` §7, lệch 12.** Bảng phương pháp thiếu bảo đảm và giới hạn theo yêu cầu cố định. Việc hai nội dung này có mặt ở sơ đồ neo chưa thay thế được chức năng tra cứu của bảng.

Đề xuất trên sử dụng tối đa **72 trang**. Một phương án giữ nguyên 71 trang là gộp phần kết quả trùng nhau của `L06-4-10` và `L06-4-16`, dùng chỗ còn lại cho bài tập độc lập.

Tệp `exercises.md` không có trong bộ tài liệu được cung cấp, nên việc đối chiếu số hiệu bài tập ở đây dựa trên phân công trong storyboard, chưa xác nhận được nguyên văn đề.

---

## 4. Các sửa đổi ưu tiên từ góc nhìn sinh viên

### 4.1. Phân biệt thông tin của người phân tích và thông tin của tác tử

**Điểm trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**
**Trang:** `L06-1-06`, `L06-2-01`, `L06-2-09`, `L06-2-21`, `L06-4-14`–`L06-4-15`.

Đây là sửa đổi cần thực hiện trước tiên.

`L06-1-06` che xác suất chuyển nhưng lại cho ngay chính sách tối ưu và giá trị tối ưu. `L06-2-01` cho bảng giá trị chính xác của chính sách chọn đều. Sau đó sinh viên được yêu cầu tự giải phương trình Bellman dù trên hình chưa có đủ xác suất.

Ghi chú §1.1 và phần mở đầu Bài tập củng cố đã phân biệt hai vai này rất rõ. Storyboard nên chuyển sự phân biệt ấy lên mặt trang.

**Hình đề xuất cho `L06-1-06`.** Giữ đồ thị trạng thái và hai lượt. Đặt nghiệm tối ưu trong một vùng riêng có chú thích:

> Nghiệm dùng để đối chiếu. Tác tử không biết nghiệm này.

Dùng cùng quy ước cho các bảng tính đúng ở `L06-2-01`, `L06-2-09`.

**Hình đề xuất cho bài tập `L06-4-14`.** Dùng lại đồ thị xe đua, mở các xác suất cần cho người giải bài tập:

- Mát–chậm luôn về Mát.
- Mát–nhanh sang Mát hoặc Nóng, mỗi nhánh một nửa.
- Nóng–chậm sang Mát hoặc Nóng, mỗi nhánh một nửa.
- Nóng–nhanh luôn vào Quá nhiệt.

Chú thích ngắn:

> Người giải dùng mô hình để kiểm kết quả của thuật toán.

Có thể thay phần gợi ý dài hiện tại bằng hình này. Không phát sinh ví dụ mới.

### 4.2. Làm rõ sự khác nhau giữa cải thiện chính xác và cải thiện từ mẫu

**Điểm trừ — Từ lý thuyết đến thuật toán, Cân bằng trực giác–chứng minh.**
**Trang:** `L06-2-07`–`L06-2-11`, `L06-2-14`, `L06-2-18`.

Trang `L06-2-09` bỏ cột \(q\) có trong Ví dụ 06.6 của ghi chú. Trong khi đó, chính cột này giải thích từng lần đổi tâm chính sách.

**Hình đề xuất.** Thay bảng hiện tại bằng hai hàng giá trị hành động ở Mát được đặt dưới từng chính sách, vẫn giữ một cột giá trị trạng thái để thấy tiến bộ.

- Vòng đầu, chậm \(29/17\), nhanh \(19/17\). Tô ô chậm.
- Vòng sau, chậm \(115/57\), nhanh \(119/57\). Tô ô nhanh.
- Vòng cuối, chậm \(137/67\), nhanh \(141/67\). Tô ô nhanh.

Vẽ mũi tên từ ô được tô tới tâm chính sách của vòng tiếp theo. Chỉ cần hiển thị hàng Mát vì đây là nơi lựa chọn thay đổi.

Ở `L06-2-10`, thay câu “với hai thay đổi trên hình” bằng câu trực tiếp hơn:

> Monte Carlo dùng lợi tức mẫu để ước lượng từng cặp rồi cải thiện chính sách theo bảng vừa học.

Ở `L06-2-14`, giữ kết quả đảo chiều và nối về mệnh đề. Đây là cách trực quan nhất để sinh viên phân biệt một định lý cải thiện với một lần cập nhật mẫu.

### 4.3. Sửa phát biểu về thăm dò và GLIE

**Điểm trừ — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.**
**Trang:** `L06-2-00`, `L06-2-04`, `L06-2-16`–`L06-2-18`.

Câu “mọi hành động giữ ít nhất \(\varepsilon/m(s)\), nên không cặp nào bị bỏ mãi” ở `L06-2-04` quá mạnh.

Có ba điều sinh viên cần phân biệt:

- Khi \(\varepsilon=0\), sàn xác suất bằng không.
- Xác suất chọn hành động dương tại một trạng thái chưa bảo đảm trạng thái ấy được ghé vô hạn lần.
- Một dãy xác suất luôn dương nhưng giảm quá nhanh vẫn có thể làm một hành động chỉ được chọn hữu hạn lần.

Đề xuất thay câu cuối `L06-2-04`:

> Với ε dương, mỗi hành động đều có cơ hội được chọn mỗi khi trạng thái được ghé.

Ở `L06-2-17`, thay câu nối bằng giả thiết đúng theo Ví dụ 06.9:

> **Giả thiết:** Mỗi trạng thái được ghé vô hạn lần. Lịch thăm dò đếm riêng theo trạng thái.

Cột lịch giảm theo bình phương cần nêu rõ vì sao kết quả về số lần chọn không tham lam dẫn tới vi phạm độ phủ trên xe đua. Có thể chú thích ngay ô tương ứng rằng lái nhanh ở Nóng tiếp tục là hành động không tham lam vì luôn nhận \(-10\).

Ở `L06-2-18`, nên ghi trực tiếp:

> Với GLIE, điều khiển Monte Carlo chưa có định lý hội tụ tổng quát trong khuôn khổ đang xét.

Giữ lý do các lợi tức đến từ nhiều chính sách khác nhau. Bỏ phần khởi đầu thăm dò khỏi mặt trang này vì đó là phương pháp phụ chưa được giải thích và không phải thuật toán vừa chạy tay.

### 4.4. Nối cài đặt Monte Carlo với độ chệch

**Điểm trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**
**Trang:** `L06-2-12`, `L06-2-15`, `L06-2-19`, `L06-3-10`.

Có hai điều kiện quan trọng bị thiếu so với ghi chú §2.3–2.4.

- Độ dài kỳ vọng \(4/\varepsilon\) tính từ Nóng áp dụng cho chính sách ε-tham lam có tâm \(\pi_1\).
- Lợi tức Monte Carlo không chệch khi chính sách cố định **và không bỏ lượt**.

Storyboard hiện hướng dẫn bỏ lượt bị cắt, sau đó phát biểu không chệch chỉ với điều kiện chính sách cố định. Hai trang này dễ làm sinh viên hiểu sai về cài đặt.

Đề xuất sửa `L06-2-15`:

> Lượt bị cắt thiếu lợi tức đầy đủ. Bỏ các lượt dài có thể làm trung bình lợi tức bị chệch.

Chuyển con số về độ dài lượt sang `L06-3-01`, gắn với đúng chính sách nếu còn chỗ. Hình trục thời gian hiện có đã đủ mạnh để mở Sarsa, nên cũng có thể bỏ con số này khỏi deck.

Sửa dòng chệch–phương sai ở `L06-2-19`, `L06-3-10` thành “không chệch khi chính sách cố định và không bỏ lượt”.

### 4.5. Biến sự khác nhau giữa Sarsa và Q-learning thành một hình có thể tự đọc

**Điểm trừ — Trực quan hóa, Hiểu trực quan thuật toán.**
**Trang:** `L06-3-05`, `L06-4-04`, `L06-4-07`, `L06-4-11`.

Bảng chạy tay hiện tại chính xác, nhưng sinh viên phải tự tìm hàng gây ra khác biệt, nhớ hành động kế tiếp và đối chiếu hai cách đọc bảng.

Nên lấy chuyển \(t=2\) của lượt 1 làm hình trung tâm của nửa sau bài.

**Hình đề xuất cho `L06-4-04`.**

- Phía trái là chuyển Mát — nhanh, thưởng \(2\) → Nóng.
- Chính giữa là hàng Nóng gồm hai ô, chậm \(3/4\), nhanh \(0\).
- Nhánh trên ghi “Hành vi chọn nhanh”, nối tới ô \(0\), cho mục tiêu Sarsa bằng \(2\).
- Nhánh dưới ghi “Giá trị lớn nhất”, nối tới ô \(3/4\), cho mục tiêu Q-learning bằng \(19/8\).
- Hai mũi tên cuối cùng xuất phát từ cùng ô cũ \(1\), đi tới \(3/2\) và \(27/16\).

Giữ màu của phần thưởng, hệ số chiết khấu, mục tiêu và giá trị theo §1.6. Dùng cả đường nối và nhãn chữ để phân biệt cách đọc.

Ở `L06-4-07`, khi hiện đến hàng khác biệt đầu tiên, tô thêm hành động kế tiếp của Sarsa. Bảng hiện chỉ có bộ bốn nên việc đọc cột mục tiêu Sarsa chưa hoàn toàn độc lập.

Ở lượt 2, cần phân biệt hai nguyên nhân gây khác biệt:

- Tại \(t=0\), hai thuật toán đã có bảng khác nhau từ lượt trước.
- Tại \(t=1\), hai thuật toán đọc hai hành động khác nhau trên cùng hàng Nóng.

Đây là một cơ hội tốt để sinh viên tự nhận ra khác biệt của phép cập nhật và hệ quả tích lũy của các cập nhật trước.

### 4.6. Giải thích đầy đủ điều kiện hội tụ

**Điểm trừ — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**
**Trang:** `L06-3-00`, `L06-3-07`–`L06-3-09`, `L06-4-00`, `L06-4-09`, `L06-5-01`–`L06-5-04`.

Các trang định lý chính đã có phần lớn điều kiện trọng yếu. Tuy nhiên, các dòng khóa và sơ đồ neo đang rút ngắn tới mức có thể bị hiểu là điều kiện đủ.

Theo Nhận xét 06.16, Định lý 06.18 và 06.24 của ghi chú, cần giữ rõ:

- **Điều kiện nền:** MDP hữu hạn, động lực cố định, thưởng bị chặn, trạng thái Markov, hệ số chiết khấu phù hợp, bảng khởi tạo hữu hạn và bước học được xác định từ thông tin trước mẫu.
- **Sarsa:** Chạy không giới hạn số chuyển, GLIE bao gồm mọi cặp được thử vô hạn lần, Robbins–Monro theo từng cặp và hành động kế tiếp được lấy theo chính sách lập từ bảng trước cập nhật.
- **Q-learning:** Chạy không giới hạn số chuyển, mọi cặp được cập nhật vô hạn lần và Robbins–Monro theo từng cặp. Hành vi có thể tiếp tục thăm dò.

Có thể phân bổ điều kiện nền giữa `L06-1-05`, `L06-3-07` và `L06-3-08`, rồi dẫn lại ở `L06-4-09`. Không cần nhồi toàn bộ vào hai trang định lý.

Tại `L06-3-07`, nên làm cho hai tổng có ý nghĩa bằng hai câu ngắn thay cho một phần diễn giải lặp:

> Tổng bước học đủ lớn để ô còn sửa được sai lệch. Tổng bình phương hữu hạn giúp hạn chế nhiễu tích lũy.

Tại `L06-5-01`, các lớp hiện dần cần giữ điều kiện Robbins–Monro theo cặp cho cả hai phương pháp TD. Riêng GLIE hoặc riêng độ phủ đều chưa đủ.

### 4.7. Giải thích vì sao Sarsa chọn an toàn và khi nào hai bên cùng chọn

**Điểm trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**
**Trang:** `L06-3-09`, `L06-4-00`, `L06-4-01`, `L06-4-10`, `L06-4-16`, `L06-5-01`.

Đây là kết quả trực giác quan trọng nhất của phần cải tiến. Storyboard đã có đúng các số nhưng chưa tận dụng chúng để kể chuyện.

**Hình đề xuất cho `L06-3-09`.** Giữ đồ thị hiệu hai giá trị hành động. Bổ sung chú thích trực tiếp vào ba vị trí:

- Tại \(\varepsilon=1/2\), hiệu \(4/67>0\). Sarsa ưu tiên nhanh ở Mát.
- Tại \(\varepsilon=6/11\), hiệu bằng không. Hai hành động đồng hạng.
- Tại \(\varepsilon=2/3\), hiệu \(-3/17<0\). Sarsa ưu tiên chậm ở Mát.

**Hình đề xuất cho `L06-4-10`.** Thay bảng kết quả trùng với lời giải bằng một phần đồ thị xe đua:

Mát → lái nhanh → Nóng → thăm dò lái nhanh với xác suất \(1/3\) → thưởng \(-10\).

Bên dưới hình:

> Sarsa tính cả rủi ro của lần thăm dò tiếp theo. Q-learning tính giá trị của hành động tốt nhất ở Nóng.

Sau đó nêu hai trường hợp ở điểm dừng trên xe đua:

- Với \(\varepsilon=1/2\), cả hai cùng ưu tiên nhanh ở Mát.
- Với \(\varepsilon=2/3\), Sarsa ưu tiên chậm, Q-learning ưu tiên nhanh.

Ở `L06-4-16`, giữ bảng kết quả đã được tính đúng:

- Khi còn thăm dò, \(32/17>34/19\).
- Khi tắt thăm dò, \(2<7/2\).

Phải giữ bối cảnh cùng mức thăm dò cố định và tại điểm dừng. Kết quả này không phát biểu về tổng phần thưởng thu được trong toàn bộ quá trình huấn luyện.

Dòng khóa `L06-4-00` hiện viết “khi còn thăm dò, hành vi của Sarsa thu nhiều hơn hành vi của Q-learning”. Nên sửa thành:

> Với cùng ε cố định, tại điểm dừng, hành vi Sarsa không kém hành vi Q-learning.

Tương tự, `L06-5-01` không nên ghi chung chung “hành vi thu ít hơn”.

### 4.8. Hoàn thiện khung mục tiêu chung

**Điểm trừ — Liên kết ví dụ–toán, Trực quan hóa.**
**Trang:** `L06-4-11`, `storyboard-chung.md` §1.7.

Kế hoạch chung có dòng thay số của Sarsa kỳ vọng, nhưng mục “Mặt trang” chưa đưa dòng này lên.

Nên bổ sung công thức hiển thị thứ hai:

\[
Y_2=2+\tfrac12
\left(\tfrac34\cdot\tfrac34+\tfrac14\cdot0\right)
=\tfrac{73}{32}.
\]

Trên hình, đặt hàng xác suất ngay phía trên hàng giá trị, nối từng cặp số bằng đường thẳng. Sinh viên sẽ phân biệt được hai số \(3/4\) xuất hiện trong cùng một tích. Một số là xác suất chọn chậm, số còn lại là giá trị của hành động chậm.

Bổ sung kết luận ngắn:

> Lấy trung bình loại bỏ nhiễu do rút hành động kế tiếp.

Không cần mở thêm một vòng thuật toán cho Sarsa kỳ vọng.

---

## 5. Kiểm yêu cầu chung của tác giả

### 5.1. Bìa và trang tiêu đề mạch

`L06-1-01` đạt yêu cầu không có câu luận điểm. Các trang `L06-2-00`, `L06-3-00`, `L06-4-00`, `L06-5-00` có dòng khóa hướng vào kiến thức thu được và không vượt năm cụm.

**Điểm trừ — Ý đồ của mạch, `L06-2-00`, `L06-3-00`, `L06-4-00`.** Một số dòng khóa phát biểu kết quả thiếu điều kiện, chẳng hạn ε-tham lam luôn giữ xác suất dương, Sarsa hội tụ khi có GLIE, Q-learning hội tụ khi có độ phủ.

Nên rút gọn các dòng này bằng cách ghi đúng nội dung học được:

- `L06-2-00`: “Điều kiện để ε-tham lam tiếp tục thăm dò”.
- `L06-3-00`: “GLIE và điều kiện bước học để Sarsa hội tụ”.
- `L06-4-00`: “Độ phủ và điều kiện bước học để Q-learning hội tụ”.

Giữ nguyên cấu trúc trang tiêu đề mạch, không thêm câu dẫn hay hình.

### 5.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Điểm trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, `storyboard-cac-mach.md` §9.** Bảng kiểm khái niệm đầy đủ hơn những gì sinh viên thực sự nhìn thấy.

Các cụm làm tốt:

- `L06-2-02`: bảng theo cặp đối chiếu bảng theo trạng thái.
- `L06-2-04`–`L06-2-06`: phân phối ε-tham lam, đồng hạng, phân phối vi phạm sàn, quan hệ giữa các lớp chính sách.
- `L06-2-16`–`L06-2-17`: hai lịch vi phạm hai thuộc tính khác nhau của GLIE.
- `L06-3-07`: hai lịch bước học vi phạm hai điều kiện khác nhau.

Các cụm cần sửa:

- **`L06-1-05`.** Phi ví dụ của điều khiển đang nằm ở ghi chú diễn giả. Dùng cùng dữ liệu và cùng điều kiện tương tác, chỉ đổi yêu cầu đầu ra thành ước lượng giá trị của chính sách cho trước. Như vậy phi ví dụ vi phạm đúng yêu cầu đầu ra.
- **`L06-3-03`, `L06-4-05`.** Dùng chính chuyển \(t=2\) của lượt 1 để tạo ví dụ và phi ví dụ của hai mục tiêu. Giữ nguyên phần thưởng, hệ số chiết khấu và bảng, chỉ đổi cách đọc hàng kế tiếp.
- **`L06-4-02`–`L06-4-03`.** Ví dụ hiện có chủ yếu là học theo chính sách. Nên cho một trường hợp \(b\) ε-tham lam và \(\pi\) tham lam, rồi chỉ ra Sarsa có \(b=\pi\). Trường hợp bằng nhau vẫn nằm trong khuôn tổng quát cho phép hai chính sách khác nhau.
- **`L06-3-07`, `L06-3-08`.** Có thể liên hệ với bài thực hành Lunar Lander bằng một dòng kết quả từ ghi chú §3.3. Lịch thăm dò và bước học có sàn trong bài thực hành không thỏa định lý. Đây là một liên hệ thực tế hữu ích hơn việc chỉ nêu tên ứng dụng ở đầu bài.

Các liên hệ trên đều dùng lại ví dụ chính hoặc một kết quả ứng dụng, không yêu cầu thêm bài tính tay.

### 5.3. Thuật ngữ, ký hiệu và câu đủ nghĩa

**Điểm trừ — Liên kết ví dụ–toán, Trực quan hóa.**

- `L06-1-08`, `L06-2-02`: nên gọi số dùng trong phương pháp thô là “trung bình thưởng một bước” trên hình. Chỉ dùng \(Q\) theo nghĩa bảng giá trị hành động sau khi đã chuyển sang lợi tức.
- `L06-2-02`, `L06-2-13`: phần kế hoạch §1.8 nói đã nêu thứ tự bốn ô, nhưng mặt trang chưa có quy ước minh thị khi chuyển từ bảng sang vector. Nên giữ bảng hai hàng, hai cột thu nhỏ ở kết quả chạy tay. Cách này còn tránh bắt sinh viên ghi nhớ thứ tự bốn số.
- `L06-2-00`, `L06-2-16`: GLIE xuất hiện ở tiêu đề mạch trước khi được giải thích. Có thể dùng tên tiếng Việt ở dòng khóa và giới thiệu viết tắt tại định nghĩa.
- `L06-1-10`: DQN, DRAM và cách lưu bằng xấp xỉ hàm cần được đặt trong bối cảnh đủ hiểu. Nên giảm số ứng dụng nếu không đủ chỗ giải thích.
- `L06-2-02`, `L06-2-05`, `L06-4-03`: “Phi ví dụ:” không thuộc danh sách nhãn cố định. Có thể viết thành câu đầy đủ, chẳng hạn “Bảng \(V\) chỉ có một số mỗi trạng thái nên không phải bảng giá trị hành động.”
- `L06-2-08`: thay dẫn chiếu trơ “Định lý 04.14” bằng “Theo định lý cải thiện chính sách, kết luận cũng đúng cho chính sách ngẫu nhiên.”
- `L06-2-12`, `L06-3-04`, `L06-4-06`: giữ tên thủ tục trong listing, bỏ tên dạng mã khỏi phần tiêu đề hoặc câu nối nếu đã có tên thuật toán đầy đủ.

Các trang nhắc lại \(q_\pi\), Bellman, cải thiện chính sách, Monte Carlo và TD(0) nhìn chung giữ được ranh giới với Bài 02–05. Không cần thêm trang định nghĩa lại những kiến thức này.

### 5.4. Nguồn của ứng dụng

**Điểm trừ — Mạch dẫn dắt, `L06-1-10`, `L06-5-07`.**

Ghi chú §1.3 đã cung cấp đầy đủ nguồn. Nên gắn từng nguồn ngay trong hàng hình ứng dụng:

- Tàu lượn theo cột khí nóng — Reddy và cộng sự (2016), Sarsa.
- Điều khiển bộ nhớ — Ipek và cộng sự (2008), Sarsa.
- Atari — Mnih và cộng sự (2015), mục tiêu Q-learning.
- Lunar Lander — bài thực hành của học phần.

Nếu phải chọn vì mật độ, nên giữ tàu lượn và Atari. Chúng cung cấp hai ứng dụng đại diện cho hai kiểu mục tiêu sắp học. Lunar Lander có thể trở lại ở phần kiểm giả thiết.

---

## 6. Tổng kết, câu hỏi và bài tập

### 6.1. Sửa bảng phương pháp

**Điểm trừ — Mạch dẫn dắt, Từ lý thuyết đến thuật toán, `L06-5-02`, `L06-5-03`.**

Bảng hiện có cột “Điều kiện dừng”, chủ yếu mô tả hết ngân sách huấn luyện. Sinh viên cần phân biệt hết ngân sách với điểm bất động và bảo đảm hội tụ.

Đề xuất `L06-5-03` có năm cột gồm **Phương pháp, Quy tắc cập nhật, Dữ liệu dùng, Bảo đảm, Giới hạn**.

Nội dung ba hàng nên cô đọng như sau.

- **Monte Carlo:** Trung bình lợi tức lần ghé đầu. Cần lượt đầy đủ. Với ε cố định, nếu ổn định thì đạt chính sách ε-mềm tốt nhất. Phải chờ hết lượt, chưa có bảo đảm hội tụ tổng quát dưới GLIE.
- **Sarsa:** Cập nhật theo hành động kế tiếp đã chọn. Cần bộ năm. Hội tụ dưới GLIE và Robbins–Monro theo cặp. Khi giữ thăm dò, giá trị học được phản ánh hành vi đang dùng.
- **Q-learning:** Cập nhật theo cực đại hàng kế tiếp. Cần bộ bốn. Hội tụ với độ phủ và Robbins–Monro theo cặp. Chính sách sinh dữ liệu có thể chịu tổn thất do thăm dò.

Để giữ trần 80 âm tiết, sử dụng công thức cập nhật ở cột quy tắc, chuyển các giả thiết nền dùng chung về `L06-5-02`, bỏ các câu giải thích lặp với sơ đồ neo.

### 6.2. Câu hỏi nhanh

Ba câu hỏi ở `L06-2-20`, `L06-3-11`, `L06-4-13` đều đáng giữ. Chúng lần lượt kiểm tra xác suất thực của hành động, việc đọc đúng hành động kế tiếp và quan hệ giữa hành vi với mục tiêu.

**Điểm trừ — Liên kết ví dụ–toán, `L06-3-11`.** Phương án nhiễu \(101/64\) được giải thích là lấy trung bình ε-tham lam nhưng đề chưa nêu lại mức thăm dò. Nên ghi rõ đang dùng cấu hình của lượt chạy tay, với \(\varepsilon=1/2\). Có thể rút phần giải thích các phương án sai để giữ mật độ.

### 6.3. Bài tổng hợp

**Điểm trừ — Liên kết ví dụ–toán, Mạch dẫn dắt, `L06-4-14`–`L06-4-16`.**

Bài tổng hợp chọn đúng vấn đề cần kiểm. Sinh viên phải nối chính sách, giá trị, điểm dừng và thành tích.

Nên sửa ba chi tiết:

1. Cung cấp xác suất chuyển dùng cho người giải như đề xuất ở mục 4.1.
2. Ở `L06-4-15`, hiện dần bước kiểm hai hành động trong hàng Mát, sau đó mới kết luận tâm có được giữ nguyên hay không. Với trường hợp thứ hai, cho thêm giá trị trạng thái \((34/19;-54/19)\) để nối tới bảng thành tích.
3. Ở `L06-4-16`, thay kết luận chung bằng kết luận gắn với xe đua và \(\varepsilon=2/3\) tại điểm dừng.

Giữ nhãn **“Lời giải:”** ở đầu phần giải, giữ vị trí cuối mạch 4.

---

## 7. Tính khả thi khi dựng trang

Đã kiểm lại số trang và tổng thời gian từ từng mạch.

- Mạch 1 có 11 trang, 14 phút.
- Mạch 2 có 22 trang, 38 phút.
- Mạch 3 có 13 trang, 24 phút.
- Mạch 4 có 17 trang, 32 phút.
- Mạch 5 có 8 trang, 12 phút.

Tổng cộng **71 trang, 5 mạch, 120 phút**. Các listing nằm trong giới hạn dòng theo mô tả storyboard.

### Mật độ

**Điểm trừ — Trực quan hóa, `storyboard-cac-mach.md` §4, §8.**

Tính lại từ 66 trang có số đếm ước lượng cho trung vị **36**, vượt trần 35. Ngoài ra, §8 cho biết một số trang chỉ đếm ký hiệu nội dòng mới, khác với luật cố định áp cho lần đánh giá này.

Các trang cần ưu tiên rút gọn:

- `L06-2-04`, `L06-2-07`, `L06-4-05` cần kiểm lại giới hạn ký hiệu nội dòng. Đưa chú giải vào cùng hình hoặc khối công thức hiện có, bỏ phép nhắc ký hiệu trùng nhau.
- `L06-2-05`, `L06-2-11`, `L06-2-15` có thể giảm câu nối trùng với hình và kết quả đã hiển thị.
- `L06-2-17` nên đổi tiêu đề thành “So sánh ba lịch thăm dò” nếu sử dụng trần dành cho trang so sánh.
- `L06-4-07` có bảy hàng tính và tám lần hiện dần. Nên thử bố trí hai lượt cạnh nhau với cùng cấu trúc cột nếu bảng dọc bị tràn.
- `L06-5-02`–`L06-5-03` cần phân công lại nội dung để bảng kết quả giữ giả thiết, bảng phương pháp giúp lựa chọn thuật toán.

Không nên giải quyết mật độ bằng cách chuyển những điều kiện toán học hoặc mắt xích giải thích còn thiếu sang ghi chú diễn giả.

Các con số trong chạy tay Monte Carlo, Sarsa, Q-learning, giá trị các chính sách ε-mềm và ngưỡng \(6/11\) đã được tính lại và khớp ghi chú. Việc đánh giá mật độ, độ đọc được của hình và khả năng tràn trang vẫn dựa trên storyboard vì chưa có bản dựng để kiểm bằng `deck_lint.py`.

---

## 8. Thứ tự sửa đề nghị

Nếu thực hiện một vòng sửa trước khi dựng deck, nên ưu tiên theo thứ tự sau.

1. **`L06-1-06`, `L06-2-09`, `L06-4-14`** — phân biệt kết quả tính từ mô hình với thông tin mà tác tử có.
2. **`L06-2-04`, `L06-2-15`–`L06-2-19`, `L06-3-08`, `L06-4-09`** — sửa các điều kiện thăm dò, không chệch và hội tụ.
3. **`L06-3-09`, `L06-4-04`, `L06-4-10`–`L06-4-11`** — trực quan hóa nguyên nhân khiến hai mục tiêu khác nhau và hành vi an toàn hơn khi thăm dò đủ lớn.
4. **`L06-2-21`, `L06-4-13`–`L06-4-16`, `L06-5-03`** — hoàn thiện trình tự bài tập và bảng phương pháp.
5. **`storyboard-cac-mach.md` §4, §8** — giảm mật độ, kiểm thuật ngữ, số ký hiệu nội dòng và các câu thiếu bối cảnh.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này bắt buộc phải sửa bằng cách trái luật cố định của học phần.

Việc không đặt sơ đồ neo trên trang tiêu đề mạch, không trả lời ngay câu hỏi trung tâm ở mở đầu và không đưa thêm một ví dụ tính tay thứ hai đều phù hợp với luật đã chốt. Các điểm này không bị trừ.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy rõ động cơ của ba thuật toán, nhưng phải tự phân biệt nghiệm đối chiếu, bảng mẫu và điểm dừng. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể lại được các bước và mục đích, còn thiếu cơ chế trực quan giải thích lựa chọn an toàn của Sarsa. |
| Mạch dẫn dắt | 8 | Mốc 8. Thứ tự năm mạch hợp lý, còn vướng ở bài tập độc lập, kết quả lặp và bảng phương pháp cuối bài. |
| Trực quan hóa | 8 | Mốc 8. Hình và bảng chạy tay mang được ý chính, nhưng phép so hai mục tiêu và quan hệ giữa các vòng cải thiện chưa tự đọc được. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Các cập nhật chính có thay số đúng, còn thiếu dữ kiện mô hình và đường tính cho một số kết quả quan trọng. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. Có mệnh đề và ý tưởng chứng minh, nhưng một số bảo đảm thiếu giả thiết hoặc thiếu giải thích trực giác. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Thấy rõ cách hình thành ba thuật toán, còn thiếu cầu nối từ cải thiện chính xác đến cập nhật mẫu và hệ quả của việc cắt lượt. |
