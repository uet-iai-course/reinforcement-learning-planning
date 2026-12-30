# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 06 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-06/storyboard.md` tại `333a5e2` cộng thay đổi chưa commit; 15 trang (L06-1-05, L06-1-06, L06-1-07, L06-1-10, L06-1-01, L06-1-02, L06-3-06, L06-1-03, L06-1-04, L06-1-08, L06-2-02, L06-1-09, L06-1-11, L06-2-01, L06-2-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét storyboard Bài 06 — Mạch 1. Mở đầu, sau chỉnh sửa

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào mục **Mặt trang** và mô tả hình dự kiến của 11 trang, bao gồm năm dòng mục tiêu mà L06-1-03 dẫn chiếu đến mục 1.3 của `storyboard-chung.md`. Tôi chưa dùng phần giải thích dành cho người viết hoặc ghi chú bài giảng để bổ sung những điều sinh viên chưa thấy.

### 1.1. Ý đồ của phần này

Em đã biết học giá trị của một chính sách từ các lượt tương tác, nhưng bảng giá trị trạng thái chưa đủ để chọn hành động khi không biết xác suất chuyển của môi trường. Qua xe đua, em còn thấy rằng ngay cả khi ghi điểm riêng cho từng hành động, nếu cứ chọn hành động đang có điểm cao nhất thì có thể bỏ qua hành động tốt hơn mãi mãi. Bài này sẽ tìm cách học một chính sách tốt chỉ từ tương tác, lần lượt bằng Monte Carlo, Sarsa và Q-learning.

Em vẫn chưa thấy rõ hai điều sau.

- **L06-1-02, L06-1-05:** Chính sách sinh dữ liệu trước đây phải giữ cố định, còn bây giờ tác tử được phép thay đổi chính sách trong khi học. Điều này **không rút ra được từ trang chiếu**.
- **L06-1-05:** Vì sao học được bảng giá trị hành động gần tối ưu thì có thể lấy ra một chính sách tốt. Cách sử dụng bảng để tạo chính sách **không rút ra được từ trang chiếu**.

### 1.2. Các phương pháp và thuật toán

#### Cải thiện chính sách bằng cách nhìn trước một bước — L06-1-02, L06-1-07

**Ý tưởng.** So sánh các hành động bằng cả phần thưởng nhận ngay và giá trị của những trạng thái có thể tới tiếp theo.

Em làm lần lượt như sau.

1. Xét từng hành động có thể chọn ở trạng thái hiện tại.
2. Xem hành động đó cho bao nhiêu thưởng và có thể đưa xe đến những trạng thái nào.
3. Lấy trung bình giá trị của các trạng thái tiếp theo theo xác suất chuyển, giảm giá trị ấy theo hệ số chiết khấu rồi cộng phần thưởng.
4. Chọn hành động có kết quả lớn nhất.
5. Làm tương tự ở các trạng thái khác để có chính sách mới.

Cách này giải quyết việc lựa chọn hành động nếu biết môi trường. Trang L06-1-07 cho em thấy khi thay xác suất chuyển thì hành động được chọn cũng thay đổi, dù các giá trị trạng thái giữ nguyên.

Em thấy công thức nói chính sách mới không kém chính sách cũ. Tuy nhiên, vì sao dùng xác suất thật ở L06-1-07 lại chọn chậm, trong khi nghiệm tối ưu ở L06-1-06 chọn nhanh, **không rút ra được từ trang chiếu**.

#### Dự đoán bằng Monte Carlo — L06-1-02, L06-1-06

**Ý tưởng.** Dùng lợi tức quan sát được trong một lượt để sửa giá trị dự đoán của trạng thái.

Em quan sát một lượt, lấy lợi tức kể từ trạng thái đang xét, so sánh với giá trị hiện có rồi điều chỉnh giá trị theo một phần của chênh lệch. Lặp lại việc này trên các lượt quan sát được.

Cách này học được giá trị từ dữ liệu thực tế mà không cần biết các xác suất chuyển. Khác với cách nhìn trước một bước, nó không phải liệt kê mọi kết quả có thể xảy ra.

Việc dùng lần ghé đầu tiên khi một trạng thái xuất hiện nhiều lần trong cùng lượt **không rút ra được từ trang chiếu** L06-1-02, L06-1-06. Đây là kiến thức phải nhớ từ Bài 05.

#### Dự đoán bằng TD(0) — L06-1-02, L06-1-07

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị dự đoán của trạng thái kế tiếp để sửa giá trị trạng thái hiện tại.

Em quan sát một lần chuyển, lấy phần thưởng, cộng giá trị đã chiết khấu của trạng thái tiếp theo, so sánh với dự đoán cũ rồi điều chỉnh dự đoán. Sau đó em tiếp tục với lần chuyển tiếp theo.

Khác Monte Carlo, em có thể tạo mục tiêu cập nhật ngay khi biết trạng thái tiếp theo. Cách này cũng không cần xác suất chuyển.

Em biết các lá cây ở L06-1-07 là kết quả học trên hai lượt. Tuy nhiên, muốn tự chạy lại để nhận đúng các phân số trên lá thì giá trị khởi tạo **không rút ra được từ trang chiếu** L06-1-07.

#### Tham lam theo thưởng trung bình — L06-1-08, L06-1-09

**Ý tưởng.** Ghi riêng thưởng trung bình của mỗi hành động rồi luôn chọn hành động đang có số lớn nhất.

Em hiểu cách chạy như sau.

1. Ban đầu, hai hành động ở Mát cùng có điểm bằng không.
2. Lần đầu xe chọn chậm, nhận một đơn vị thưởng và trở lại Mát.
3. Điểm của chậm trở thành một. Điểm của nhanh vẫn bằng không vì chưa được thử.
4. Lần tiếp theo xe lại chọn chậm, nhận đúng phần thưởng như trước.
5. Hai điểm không thay đổi nữa nên xe không bao giờ thử nhanh.

Đây là cách thử khắc phục việc bảng giá trị trạng thái không có điểm riêng cho từng hành động. Nó thất bại vì hành động chưa được chọn không có cơ hội nhận dữ liệu để thay đổi điểm.

Em hiểu vì sao xe bị kẹt. Tuy nhiên, tại sao ở đây lại chọn ghi **thưởng một bước** thay vì **lợi tức của hành động**, và nếu có thử cả hai hành động thì cách ghi thưởng này đã giải được bài toán hay chưa, **không rút ra được từ trang chiếu** L06-1-08–09.

#### Điều khiển Monte Carlo với chính sách ε-tham lam — L06-1-03, L06-1-04

Em đoán phương pháp này sử dụng kết quả của cả lượt và có cách cho phép thử những hành động khác để tránh mắc kẹt. Sơ đồ cho biết nó phải chờ hết lượt.

Cách chuyển từ dự đoán sang điều khiển, cách cập nhật từng hành động, vai trò cụ thể của tham số thăm dò và cách tạo chính sách mới **không rút ra được từ trang chiếu** L06-1-03–04.

#### Sarsa — L06-1-03, L06-1-04, L06-1-10

Em hiểu đây là phương pháp dùng mục tiêu một bước, giúp giải quyết giới hạn phải chờ hết lượt của Monte Carlo. Nó có liên hệ với chính sách đang thăm dò.

Hành động nào được dùng để tạo mục tiêu, thao tác cập nhật cụ thể và vì sao mục tiêu phụ thuộc vào thăm dò **không rút ra được từ trang chiếu** L06-1-04.

#### Q-learning — L06-1-03, L06-1-04, L06-1-10

Em hiểu phương pháp này cho phép học khác chính sách và xuất hiện sau Sarsa để xử lý sự phụ thuộc vào thăm dò.

Chính sách nào sinh dữ liệu, chính sách nào được học và thao tác nào khác Sarsa **không rút ra được từ trang chiếu** L06-1-04.

#### DQN — L06-1-10

Em biết đây là một ứng dụng trên trò chơi Atari. Ý nghĩa tên DQN, quan hệ của nó với Q-learning và cách nó học từ tương tác **không rút ra được từ trang chiếu** L06-1-10 theo mô tả hình hiện có.

### 1.3. Các công thức chính

#### Giá trị nhìn trước một bước — L06-1-02

\[
Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s').
\]

Em hiểu:

- \(s\) là trạng thái hiện tại, \(a\) là hành động đang xét.
- \(r(s,a)\) là phần thưởng trung bình nhận ngay khi chọn hành động ấy.
- \(s'\) là một trạng thái có thể tới tiếp theo.
- \(p(s'\mid s,a)\) cho biết khả năng đi tới trạng thái đó.
- \(V(s')\) là giá trị đã biết hoặc đã ước lượng ở trạng thái tiếp theo.
- Tổng các tích cho giá trị trung bình của phần tương lai. Hệ số \(\gamma\) giảm trọng số của phần tương lai.
- Kết quả là một số để so sánh hành động đang xét với các hành động khác.

Cây ở L06-1-07 giúp em nhận ra các xác suất bị thiếu chính là trọng số cần dùng để gộp giá trị của hai lá.

#### Quy tắc cải thiện chính sách — L06-1-02

\[
\pi'(s)\in\arg\max_a Q_{v_\pi}(s,a)
\quad\Rightarrow\quad v_{\pi'}\ge v_\pi.
\]

Em chọn hành động có giá trị nhìn trước lớn nhất ở mỗi trạng thái để tạo chính sách mới. Kết luận nói rằng giá trị của chính sách mới không thấp hơn giá trị của chính sách cũ.

Sự khác nhau giữa việc dùng \(v_\pi\) trong bảo đảm này và dùng \(V\) học được sau hai lượt ở L06-1-07 **không rút ra được từ trang chiếu** một cách chắc chắn.

#### Cập nhật dự đoán — L06-1-02

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em lấy mục tiêu mới trừ dự đoán cũ, nhân với bước học rồi cộng vào dự đoán cũ. Mục tiêu lớn hơn dự đoán thì giá trị tăng, nhỏ hơn thì giá trị giảm.

- Monte Carlo dùng \(Y=G_t\), tức lợi tức từ thời điểm đang xét.
- TD(0) dùng \(Y=R_{t+1}+\gamma V(S_{t+1})\), tức thưởng vừa nhận cộng giá trị đã chiết khấu của trạng thái tiếp theo.

Ký hiệu \(m(s)\) cho biết số hành động có thể chọn ở trạng thái đó. Trên xe đua, ở Mát và Nóng đều có hai hành động. Công dụng của số này trong thuật toán mới chưa xuất hiện.

#### Đầu ra của bài toán — L06-1-05, L06-1-06

\[
Q\approx q_*,\qquad
v_*=\left(\frac72,\frac52\right).
\]

Em hiểu cần tìm một chính sách gần tối ưu hoặc một bảng ghi giá trị cho từng cặp trạng thái và hành động. Nghiệm dùng để đối chiếu chọn nhanh ở Mát và chậm ở Nóng. Hai giá trị tối ưu tương ứng là \(7/2\) và \(5/2\).

Em biết tác tử chưa được cho nghiệm này. Nhưng “chính sách gần \(\pi_*\)” được đo bằng mức độ giống nhau của cách chọn hành động hay bằng giá trị thu được thì **không rút ra được từ trang chiếu** L06-1-05.

#### Hai dãy lợi tức — L06-1-06

Lượt thứ nhất có bốn phần thưởng \(2,1,2,-10\), ứng với bốn lợi tức \(7/4,-1/2,-3,-10\). Lượt thứ hai có ba phần thưởng \(1,2,-10\), ứng với ba lợi tức \(-1/2,-3,-10\).

Em nhận ra mỗi lợi tức ứng với một vị trí bắt đầu khác nhau trên cùng lượt. Tuy nhiên, đường tính từ bốn phần thưởng đến \(7/4\) **không rút ra được từ trang chiếu** L06-1-06 nếu không tự nhớ và áp dụng công thức của bài trước.

#### So sánh hai hành động ở Mát — L06-1-07

Em hiểu giá trị ở hai lá Mát và Nóng là \(93/128\) và \(-117/16\).

- Nếu nhanh có xác suất một nửa trở về Mát, điểm nhìn trước của nhanh là khoảng \(0{,}35\), thấp hơn \(1{,}36\) của chậm.
- Nếu nhanh luôn trở về Mát, điểm của nhanh tăng lên khoảng \(2{,}36\), cao hơn điểm của chậm.

Vậy một bảng giá trị trạng thái chưa quyết định được hành động nào có điểm nhìn trước lớn hơn.

Em có thể đoán cách thay số từ L06-1-02. Tuy nhiên, vì sao được phép xét môi trường thứ hai trong khi cả hai lượt vừa quan sát đều có lần lái nhanh từ Mát sang Nóng **không rút ra được từ trang chiếu** L06-1-07.

#### Giá trị của chính sách luôn chậm — L06-1-09

\[
v_{\pi_{\mathrm{ch}}}(\mathrm M)
=1+\frac12\cdot1+\frac14\cdot1+\cdots
=2<\frac72=v_*(\mathrm M).
\]

Mỗi lần lái chậm, xe nhận một đơn vị thưởng và trở lại Mát. Phần thưởng càng xa thì trọng số càng giảm một nửa. Tổng vô hạn bằng hai, thấp hơn giá trị tối ưu là ba rưỡi.

Em phân biệt được số một trong ô thưởng trung bình và số hai biểu thị giá trị dài hạn của chính sách. Đây là công thức em dễ kể lại nhất trong cả mạch.

---

## 2. Nhận định chung về bản sửa

**Bản sửa đã tiến bộ thực chất, đặc biệt ở L06-1-05–09.** Hai thất bại liên tiếp của cách làm cũ đã có hình và số liệu đủ sức tạo động cơ cho bài học.

Ba thay đổi có giá trị nhất là:

- **L06-1-05:** Hình một nhánh được quan sát và một nhánh chưa có dữ liệu làm rõ giới hạn của tương tác.
- **L06-1-06–07:** Nghiệm đối chiếu được tách khỏi dữ liệu của tác tử, cây nhìn trước đã có đủ hai hành động.
- **L06-1-08–09:** Bỏ ký hiệu \(Q\) khỏi bảng thưởng trung bình và thêm phép tính giá trị dài hạn bằng \(2\). Hai thay đổi này giải quyết phần lớn nguy cơ nhầm lẫn được nêu ở vòng trước.

Điểm yếu còn lại tập trung ở **quan hệ giữa những điều đã được trình bày đúng**. Sinh viên thấy từng kết quả nhưng vẫn phải tự nối ba ý:

1. Bài 05 đánh giá một chính sách cố định, còn bài này cần thay đổi chính sách.
2. Giá trị trạng thái không đủ để so sánh hành động khi thiếu mô hình.
3. Muốn điều khiển tốt, phải học lợi tức theo từng hành động và tiếp tục tạo cơ hội thử chúng.

Đề nghị giữ nguyên 11 trang, 14 phút và thứ tự tổng thể. Toàn bài hiện đã sử dụng đủ 72 trang.

## 3. Đối chiếu từng đề xuất của lần nhận xét trước

### 3.1. L06-1-05 — Chuyển từ dự đoán sang điều khiển

**Mức thực hiện: Khá, còn thiếu một phần quan trọng.**

Đã thực hiện đúng đề xuất vẽ hai nhánh từ Mát, với kết quả quan sát được của chậm và dấu hỏi ở nhanh. Hình này tốt hơn việc dùng thêm một đoạn định nghĩa bằng chữ.

Tuy nhiên, hai ý trong Định nghĩa 06.1 của ghi chú vẫn chưa lên mặt trang:

- Tác tử tự đặt và có thể thay đổi chính sách sinh dữ liệu.
- Mức gần tối ưu được xét theo giá trị thu được.

**Điểm trừ — Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Cụm “chính sách gần \(\pi_*\)” thiếu tiêu chuẩn so sánh. Hai chính sách khác nhau về hành động vẫn có thể đạt cùng giá trị tối ưu.

Đề nghị sửa hộp định nghĩa thành:

> **Giả thiết:** MDP hữu hạn, động lực cố định, thấy đủ trạng thái, \(0\leq\gamma<1\).
>
> **Đầu vào:** Tác tử tự chọn hành động, được đổi chính sách và không biết \(p\).
>
> **Đầu ra:** Tìm chính sách gần tối ưu.

Kèm một công thức hiển thị:

\[
v_\pi\approx v_*
\qquad\text{hoặc học}\qquad Q\approx q_*.
\]

Khi dựng KaTeX, đặt phần chữ “hoặc học” ngoài công thức theo quy ước của học phần. Giữ hình hai nhánh hiện tại.

Có thể dùng tiêu đề **“Bài toán tìm chính sách tối ưu khi không biết mô hình”** nếu cần làm rõ thêm đích lý tưởng, đồng thời giữ tên tiếng Anh của khái niệm ở lần giới thiệu.

### 3.2. L06-1-05–07 — Phi ví dụ của điều khiển phi mô hình

**Mức thực hiện: Một phần.**

Bản sửa đã đưa trường hợp biết \(p\) vào kết luận L06-1-07. Đây là một lựa chọn đúng về mặt nội dung, vì chỉ thay đổi quyền truy cập mô hình.

Tuy vậy, câu hiện tại:

> Biết \(p\) thì chọn được; không biết \(p\), cùng bảng \(V\) không chọn được.

chủ yếu mô tả khả năng tính toán. Sinh viên chưa chắc nhận ra đây là ranh giới giữa hai loại bài toán điều khiển.

**Điểm trừ — Mạch dẫn dắt; Ý đồ của mạch.**

Đề nghị đặt trường hợp đối lập ngay sau ví dụ xe đua, trước khi giải thích sự phụ thuộc của phép tính vào xác suất.

**Hình đề xuất tại L06-1-07.** Giữ nguyên cây xe đua và cho hiện dần hai trạng thái của hình.

- Ban đầu các xác suất mang dấu hỏi, bên trên ghi “Điều khiển phi mô hình”.
- Sau đó hiện các xác suất thật, ghi “Điều khiển có mô hình”.

Mọi hành động, phần thưởng, trạng thái và mục tiêu đều giữ nguyên. Chỉ quyền đọc xác suất thay đổi.

Khi đó trình tự khái niệm sẽ rõ ràng:

- Định nghĩa ở L06-1-05.
- Ví dụ ở L06-1-06.
- Phi ví dụ ở đầu L06-1-07.
- Tính chất thể hiện qua hai thất bại cụ thể ở L06-1-07–09.
- Liên hệ thực tế ở L06-1-10.

Không cần bổ sung trang hoặc đặt một nhãn “Phi ví dụ:” ngoài danh sách nhãn được phép.

### 3.3. L06-1-06 — Dữ liệu quan sát và nghiệm đối chiếu

**Mức thực hiện: Tốt.**

Dòng lưu ý mới đã giải quyết đúng vấn đề của vòng trước. Sinh viên biết nghiệm Bài 04 chỉ dùng để đối chiếu, tác tử chưa biết nghiệm, và hai thành phần của vector ứng với Mát và Nóng.

Hai lượt, hệ số chiết khấu và toàn bộ lợi tức đều khớp Ví dụ 06.1 của ghi chú.

Đề xuất về đường tính lợi tức và đánh dấu hai lần ghé cùng cặp chưa được thực hiện.

**Điểm trừ — Liên kết ví dụ–toán; Trực quan hóa.**

Chính lượt thứ nhất chứa một chi tiết rất đáng khai thác. Cặp (Mát, nhanh) xuất hiện hai lần, có cùng thưởng tức thời \(2\), nhưng cho hai lợi tức khác nhau \(7/4\) và \(-3\).

Đề nghị biến hai dãy chuyển trong bảng thành hai dải hình có các nút trạng thái và mũi tên hành động.

- Dưới mỗi mũi tên đặt lợi tức tương ứng.
- Khoanh hai mũi tên (Mát, nhanh) của lượt thứ nhất bằng cùng một kiểu viền.
- Nối chúng với hai lợi tức \(7/4\) và \(-3\).
- Cho hiện một dòng tính mẫu dưới hình.

\[
G_0=2+\frac12\cdot1+\frac14\cdot2
+\frac18\cdot(-10)=\frac74.
\]

Dùng màu nhất quán cho phần thưởng và hệ số chiết khấu như quy ước chung.

Đây là một lần thay số cho kiến thức tiên quyết. Nó chuẩn bị đồng thời cho việc phân biệt thưởng với lợi tức ở L06-1-08–09 và chọn lần ghé đầu ở L06-2-11–13.

### 3.4. L06-1-07 — Cây nhìn trước và hai môi trường

**Mức thực hiện: Khá tốt về hình, chưa hoàn tất về lập luận.**

Đề xuất vẽ thêm nhánh chậm đã được thực hiện. Hai giá trị lá và bảng lựa chọn đều đúng. Nhãn “môi trường giả định” cũng giúp phân biệt hàng thứ hai với môi trường thật.

Đây là trang cần ưu tiên sửa nhất trước khi dựng.

#### a. Phạm vi của kết luận

**Điểm trừ — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Kết luận “biết \(p\) thì chọn được” dễ bị hiểu thành biết \(p\) thì chọn được hành động tối ưu. Ngay trên ví dụ này, điều đó không đúng với bảng \(V\) đang dùng.

Với xác suất thật, lựa chọn tham lam theo \(V\) là chậm. Chính sách tối ưu của Bài 04 lại chọn nhanh.

Đề nghị thay bằng:

> **Kết luận:** Cùng bảng \(V\), hai mô hình có thể cho hai lựa chọn tham lam khác nhau.

Câu này phát biểu chính xác kết quả mà cây và bảng vừa chứng minh.

#### b. Phân biệt giá trị đúng và ước lượng

**Điểm trừ — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Đề xuất ở mục 3.5 của nhận xét vòng trước mới được thực hiện một phần. Trang đã ghi bảng được học bằng TD(0), nhưng chưa ghi khởi tạo bằng không và chưa nhấn mạnh đây chỉ là ước lượng.

Đề nghị dùng câu:

> **Nhắc lại:** TD(0) khởi tạo bằng không, với \(\alpha=\tfrac12\). Sau hai lượt, các giá trị ở lá vẫn là ước lượng.

Hình nên đặt chữ \(V\) tại mỗi lá, tránh trình bày các phân số như những giá trị đúng của môi trường.

Ở L06-1-02, giữ rõ ký hiệu \(v_\pi\) trong bảo đảm cải thiện chính sách. Hai trang sẽ cùng giải thích vì sao kết quả tham lam trên bảng học được có thể khác nghiệm tối ưu.

#### c. Hàng giả định không thể sinh ra hai lượt đã quan sát

**Điểm trừ — Cân bằng trực giác–chứng minh.**

Với \(p(\mathrm M\mid\mathrm M,\mathrm{nh})=1\), hành động nhanh ở Mát không thể đưa xe sang Nóng. Cả hai lượt tại L06-1-06 lại có chuyển này.

Hàng thứ hai vẫn hợp lệ để khảo sát sự phụ thuộc của phép tính vào mô hình. Tuy nhiên, không thể coi hai hàng là hai mô hình cùng giải thích được dữ liệu quan sát.

Nhãn “môi trường giả định” hiện tại đã giảm rủi ro, nhưng lời giải thích đầy đủ vẫn nằm ngoài mặt trang.

Đề nghị đổi nhãn hàng thành **“Môi trường khác”**, đồng thời cho hình thể hiện rõ ở lần hiện cuối rằng đang giữ nguyên bảng đã học và thay luật chuyển để so sánh.

Không cần đổi xác suất sang một số khác. Giữ \(1\) và \(0\) giúp bài giảng nhất quán với Ví dụ 06.2 của ghi chú.

#### d. Đường tính của ba kết quả

**Điểm trừ — Liên kết ví dụ–toán; Trực quan hóa.**

Bảng có đủ kết quả nhưng chưa chỉ rõ hai dấu hỏi trở thành các trọng số như thế nào.

Đề nghị dùng ba lần hiện dần trên cùng trang.

**Lần đầu**, hiện cây đủ hai hành động, các lá và dấu hỏi trên các cạnh.

**Lần tiếp theo**, hiện xác suất thật trên cạnh, đồng thời cho hiện hai dòng tính:

\[
\begin{aligned}
Q_V(\mathrm M,\mathrm{ch})
&=1+\frac12\cdot\frac{93}{128}
\approx1{,}36,\\
Q_V(\mathrm M,\mathrm{nh})
&=2+\frac12\left(
\frac12\cdot\frac{93}{128}
+\frac12\cdot\frac{-117}{16}
\right)\approx0{,}35.
\end{aligned}
\]

Tô nền ô chậm trong bảng.

**Lần cuối**, hiện cặp xác suất \(1,0\) của môi trường khác, làm mờ đóng góp từ lá Nóng, hiện kết quả \(2{,}36\) và tô nền ô nhanh.

Có thể bỏ các phân số kết quả chính xác trong bảng khi chúng đã xuất hiện trên đường tính hoặc trong tài liệu nguồn. Giữ bảng so sánh bằng số thập phân để giảm mật độ nhìn.

Ưu điểm của cách này là sinh viên thấy trực tiếp **dữ kiện thay đổi, phép tính thay đổi và quyết định thay đổi**.

### 3.5. L06-1-08–09 — Thưởng tức thời và giá trị dài hạn

**Mức thực hiện: Tốt nhất trong các đề xuất của vòng trước.**

Đã thực hiện được ba việc quan trọng:

- Bỏ ký hiệu \(Q\) khỏi bảng thưởng trung bình.
- Giữ một hàng hai ô với khởi tạo bằng không.
- Thêm dòng tính giá trị của chính sách luôn chậm bằng \(2\), so với \(7/2\).

Lời giải cũng đã loại từng phương án sai. Việc xe ở Mát mãi khiến lượt không kết thúc được nêu rõ, chuẩn bị tốt cho L06-3-01.

Còn ba chi tiết nên sửa.

#### a. Giải thích vì sao bắt đầu một cách thử mới

**Điểm trừ — Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Sau L06-1-07, sinh viên vừa thấy một bảng được học từ hai lượt. Sang L06-1-08, bảng mới lại toàn số không.

Hai bảng có ý nghĩa khác nhau, nhưng cần báo cho người học biết đây là một cách thử mới, bắt đầu lại từ đầu.

Đề nghị sửa câu hỏi thành:

> **Câu hỏi:** Thử lại từ đầu, luôn chọn hành động có thưởng trung bình lớn nhất. Lần đầu chọn chậm. Khi nào xe thử nhanh ở Mát?

Giữ bảng hai ô. Thêm vòng Mát → Mát mang nhãn “chậm, \(+1\)” ngay dưới bảng nếu bố cục cho phép. Như vậy, sinh viên có đủ dữ kiện trả lời mà không cần quay lại đồ thị L06-1-06.

Cách xử lý đồng hạng có thể ghi ngắn trên hình bằng nhãn “Đồng hạng chọn đều”. Việc đã cho trước kết quả lần chọn đầu giúp câu hỏi có đáp án xác định.

#### b. Cho thấy diễn biến của bảng

**Điểm trừ — Hiểu trực quan thuật toán; Trực quan hóa.**

Hình L06-1-09 hiện mô tả trạng thái mắc kẹt sau khi đã xảy ra. Đề xuất cho hiện quá trình biến đổi của bảng ở vòng trước chưa được ghi vào storyboard.

Nên dùng ba hàng hoặc ba trạng thái hiện dần của cùng một hình:

- Ban đầu, chậm \(0\), nhanh \(0\).
- Sau khi chọn chậm lần đầu, chậm \(1\), nhanh \(0\).
- Sau nhiều lần chọn chậm, chậm \(1\), nhanh \(0\).

Dùng mũi tên quay lại ô chậm và giữ nguyên ô nhanh với chú thích “Chưa được thử”.

Khi đó sinh viên nhìn thấy nguyên nhân của việc mắc kẹt trước khi đọc đáp án D.

#### c. Nối thưởng một bước với nhu cầu học lợi tức

**Điểm trừ — Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán.**

Bản hiện tại đã phân biệt được thưởng một bước \(1\) với giá trị dài hạn \(2\). Tuy nhiên, lý do phải học lợi tức theo cặp vẫn chưa được khai thác hết.

Có thể sử dụng ngay hình của L06-1-06 để nhắc rằng hai lần lái nhanh ở Mát đều nhận \(+2\), nhưng lợi tức lần lượt là \(7/4\) và \(-3\).

Chi tiết này cho thấy hai nhu cầu khác nhau:

- Cần thử hành động để có dữ liệu.
- Cần xét cả hậu quả tương lai để đánh giá hành động.

Đề nghị kết thúc phần giải thích L06-1-09 bằng một câu ngắn trên hình:

> Không thử nhanh thì ô nhanh không được cập nhật.

Để giữ trần, có thể rút phần giải thích ba đáp án sai:

> A sai vì thưởng chậm luôn dương.
> B sai vì lượt không kết thúc.
> C sai vì hai ô hết đồng hạng.

Dòng công thức hiện tại nên giữ nguyên.

### 3.6. L06-1-10 — Ứng dụng thực tế

**Mức thực hiện: Khá.**

Bản sửa đã bỏ câu về xấp xỉ hàm chưa được giới thiệu. Việc thay cột cách lưu bằng cột hành động cần chọn là cải tiến đúng hướng.

Các ứng dụng đều có căn cứ trong `ghi-chu.md`, §1.3:

- Tàu lượn điều chỉnh góc nghiêng cánh và góc tấn, Reddy và cộng sự (2016).
- Bộ điều khiển DRAM chọn lệnh trong mô phỏng, Ipek và cộng sự (2008).
- DQN chơi Atari, Mnih và cộng sự (2015).
- Lunar Lander là tình huống của bài thực hành.

Tôi không trừ điểm vì nguồn được bố trí trong ghi chú diễn giả theo quy ước được nêu tại L06-1-10. Cần kiểm khi dựng rằng nguồn và năm thực sự được ghi đầy đủ.

**Điểm trừ — Trực quan hóa; Mạch dẫn dắt.**

Mô tả hình hiện vẫn là bốn hàng ứng dụng tương đối độc lập. Sinh viên chưa dễ nhận thấy điểm chung giữa các hệ thống đó và xe đua.

Đề nghị dùng hàng tàu lượn làm hình nổi bật nhất:

- Vẽ tàu lượn ở cạnh một cột khí nóng.
- Vẽ hai lựa chọn điều chỉnh góc nghiêng cánh.
- Đường bay đã thực hiện có nét đậm và mũi tên biểu thị thay đổi độ cao quan sát được.
- Đường bay chưa thực hiện có nét mờ và dấu hỏi.

Ba ứng dụng còn lại có thể giữ thành ba hàng ngắn bên cạnh, mỗi hàng cho biết hệ thống và hành động cần chọn.

Hình sẽ lặp lại có chủ đích cấu trúc của L06-1-05. Người học thấy vấn đề thiếu kết quả của hành động chưa chọn cũng xuất hiện trong điều khiển thực tế.

Nếu giữ DQN và DRAM, cần giúp người học nhận ra vai trò của hai tên này ngay trên hình. Chẳng hạn “Bộ nhớ DRAM” và “DQN chơi Atari” đi kèm hành động cụ thể. Không cần mở thêm phần giảng về mạng nơ-ron.

### 3.7. L06-1-11 — Vấn đề trung tâm

**Mức thực hiện: Đầy đủ.**

Câu nối ngoài hộp đã được bỏ. Trang chỉ giữ câu hỏi:

> **Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?

Đúng ngoại lệ NT11. Câu hỏi xuất hiện sau khi sinh viên đã thấy cả hai thất bại bằng số liệu.

Không đề nghị sửa trang này. Hai nhu cầu về bảng giá trị hành động và thăm dò được tiếp nhận ở L06-2-01 và L06-2-03 theo bản đồ chung.

---

## 4. Rà soát các trang khung và quy cách trình bày

### 4.1. L06-1-01 — Bìa

**Đạt.** Tên bài ngắn, không có câu luận điểm, không có mã nội bộ trên mặt trang.

Bìa đảm nhiệm vai trò mở mạch 1 theo bản đồ chung. Không cần thêm trang tiêu đề mạch riêng.

### 4.2. L06-1-02 — Tiên quyết và quy ước

**Mức thực hiện đề xuất trước: Một phần.**

Storyboard đã giao hai dòng “Nhắc lại:” cho hai vùng riêng, nhưng chưa mô tả đường nối giữa chúng.

**Điểm trừ — Ý đồ của mạch; Trực quan hóa; Từ lý thuyết đến thuật toán.**

Câu “cải thiện chính sách cần \(p\)” có phạm vi quá rộng. Chính L06-2-01 sẽ cho thấy cải thiện tham lam theo \(q_\pi\) không cần đọc \(p\).

Đề nghị sửa thành hai vùng đặt theo thứ tự sinh viên sử dụng công cụ:

- Vùng trên ghi **“Nhắc lại: Bài 05 đánh giá chính sách cố định từ các lượt.”** Kèm công thức cập nhật Monte Carlo và TD(0).
- Vùng dưới ghi **“Nhắc lại: Cải thiện tham lam theo giá trị trạng thái cần mô hình.”** Kèm công thức nhìn trước và bảo đảm cải thiện.

Nối đầu ra \(V\) của vùng trên vào vùng dưới. Đặt dấu hỏi trên đường đưa \(p\) vào phép tính nhìn trước.

Hình này sẽ trả lời ngay vì sao cần học bài mới.

**Điểm trừ — Trực quan hóa, quy cách mật độ.** Chính mục “Số đếm” của L06-1-02 ghi nhận năm công thức nội dòng, vượt trần bốn. Có thể sửa câu cuối thành:

> **Ký hiệu:** \(m(s)\) là số hành động tại trạng thái đang xét.

Cách viết lại hai vùng ở trên cũng loại bỏ được các ký hiệu nội dòng lặp lại mà không phải thu nhỏ chữ.

### 4.3. L06-1-03 — Mục tiêu học tập

**Mức thực hiện: Khá tốt.**

Đã khôi phục động từ “Giải thích vì sao”, giữ đủ năm mục tiêu, bổ sung tên tiếng Anh của ε-tham lam và giữ việc kiểm tra điều kiện hội tụ.

**Điểm trừ — Ý đồ của mạch.**

Mục tiêu đầu “Giải thích vì sao chọn hành động cần giá trị hành động” vẫn thiếu bối cảnh không biết mô hình. Phát biểu này dễ được hiểu thành cần bảng giá trị hành động trong mọi cách điều khiển.

Nên viết:

> Giải thích vì sao bảng giá trị trạng thái chưa đủ.

Bối cảnh đã có ở tên bài và L06-1-02.

Dòng thứ hai “kiểm lớp ε-mềm” có thể sửa cho đủ nghĩa:

> Tính phân phối ε-tham lam (ε-greedy), nhận diện chính sách ε-mềm.

Ngoài ra, `storyboard-chung.md`, §1.3 có một chỗ chưa đồng bộ. Đoạn ngay dưới bảng mục tiêu vẫn gán dòng 1 cho lặp chính sách ε-mềm và dòng 2 cho chạy tay Monte Carlo. Hai liên kết này chưa khớp với năm mục tiêu vừa sửa trong bảng. Nên cập nhật để tránh dùng sai khi dựng hoặc kiểm tra độ phủ mục tiêu.

### 4.4. L06-1-04 — Nội dung và sơ đồ neo

**Mức thực hiện: Một phần.**

Ba giới hạn đã được sắp đúng thứ tự. Nhãn “phụ thuộc thăm dò” tốt hơn “học giá trị thăm dò” của bản trước.

Tuy nhiên, “chờ hết lượt” và “phụ thuộc thăm dò” vẫn đòi người học suy ra chủ thể và nguyên nhân.

**Điểm trừ — Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa.**

Đây là nơi phù hợp nhất để đáp ứng yêu cầu giúp sinh viên hình dung ba phương pháp mà vẫn giữ vòng thuật toán ở mạch sau.

Đề nghị dùng ba hình nhỏ ngay trong các khối của sơ đồ:

- **Monte Carlo:** Một dãy bốn chuyển, có mũi tên cập nhật ở cuối dãy.
- **Sarsa:** Một chuyển dẫn đến trạng thái tiếp theo, có mũi tên trỏ vào hành động thực sự được chọn.
- **Q-learning:** Cùng hàng hai hành động đó, có mũi tên trỏ vào ô lớn nhất.

Nhãn giới hạn có thể viết thành câu ngắn, gắn trực tiếp với khối đứng trước:

- “Tham lam có thể mắc kẹt.”
- “Monte Carlo chờ hết lượt.”
- “Sarsa tính cả rủi ro thăm dò.”

Nhãn dài hơn năm âm tiết phải được cộng vào mật độ. Trang Nội dung có trần 80 nên còn khả năng bố trí.

Cần thống nhất mô tả hình giữa L06-1-04 và mục 1.11 của storyboard chung. Mục chung ghi “bốn khối” nhưng liệt kê năm khối kể cả Tổng kết. Nên quy định rõ bốn khối nội dung và một ô Tổng kết.

### 4.5. Mật độ và khả năng dựng

Mật độ đã được cải thiện rõ so với bản trước. Đặc biệt, L06-1-05 và L06-1-08 đã được rút gọn bằng hình và bảng. Nhãn ngoài danh sách cho phép ở L06-1-05 cũng đã đổi thành “Đầu vào:”.

**Điểm trừ — Trực quan hóa.** Vẫn còn một số rủi ro cụ thể.

- **L06-1-02:** Đã xác nhận có năm công thức nội dòng. Cần giảm về tối đa bốn.
- **L06-1-06:** Hai dãy chuyển, hai vector lợi tức, tiêu đề cột và phần lưu ý cùng chứa nhiều biểu thức. Nên dựng dãy chuyển và lợi tức thành hình có cấu trúc, kiểm lại cách đếm công thức trong bảng.
- **L06-1-07:** Riêng câu nối và kết luận đã dùng năm lượt ký hiệu nội dòng nếu đếm cả hai lần \(p\), hai lần \(V\) và \(\alpha\). Chưa kể tiêu đề cột của bảng. Câu kết đề nghị ở mục 3.4 giúp giảm số này.
- **L06-1-10:** Con số 12 âm tiết chưa bao gồm đầy đủ các nhãn dài trên hình. Chưa có đủ nội dung SVG để xác nhận mật độ cuối cùng.

Các con số “đo” của storyboard là ước lượng trước khi dựng. Chưa thể xác nhận trung vị của cả deck, độ vừa khung hoặc kết quả thực tế của `deck_lint.py` từ bộ tệp hiện có.

---

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Phần này sử dụng bản đồ trong `storyboard-chung.md` và đối chiếu với `ghi-chu.md`. Mạch 2–5 chưa có nguyên văn từng mặt trang trong bộ tệp được cung cấp, nên các kết luận về những mạch này áp dụng ở mức thiết kế.

### 1. Bài toán — L06-1-05

**Đúng vị trí, nội dung cần hoàn thiện.**

Có một bài toán duy nhất là tìm chính sách tốt từ tương tác khi không biết hàm động lực. Quyền thay đổi chính sách và tiêu chuẩn gần tối ưu cần được nói rõ hơn.

### 2. Ví dụ — L06-1-06–09

**Đạt.**

Xe đua, \(\gamma=1/2\), hai lượt của Bài 05, một cách tham số hóa. Hai thất bại của bảng \(V\) và tham lam theo thưởng trung bình đều xuất phát từ cùng môi trường.

Không có ví dụ tính tay thứ hai.

### 3. Ứng dụng thực tế có nguồn — L06-1-10

**Đạt về vị trí và căn cứ nguồn.**

Ghi chú §1.3 có nguồn cho các ứng dụng nghiên cứu. Storyboard quy định nguồn và năm ở ghi chú diễn giả. Nên làm nổi một quyết định cụ thể để trang ứng dụng tiếp tục câu chuyện vừa hình thành.

L06-1-11 đặt sau trang ứng dụng là hợp lý và đúng chức năng của trang vấn đề trung tâm.

### 4. Tính chất — L06-2-01–09

**Đúng trình tự dự kiến.**

Chuỗi nội dung đi từ cải thiện theo \(q_\pi\), bảng \(Q\), nhu cầu thăm dò, chính sách ε-tham lam, lớp ε-mềm đến mệnh đề cải thiện trong lớp này và ý tưởng chứng minh.

Quan hệ tổng quát–riêng đã được phân công rõ:

- L06-2-05 giải thích tham lam ứng với \(\varepsilon=0\), chọn đều ứng với \(\varepsilon=1\).
- L06-2-06 giải thích ε-tham lam là trường hợp riêng của ε-mềm.

Đây là cải tiến tốt so với việc dồn nhiều quan hệ vào cùng một trang.

### 5. Ý tưởng thuật toán và một cập nhật tính tay — L06-2-10–11

**Đạt theo thiết kế.**

Vòng đánh giá và cải thiện chính sách được minh họa trước listing. Phép tính tay đi tới cả thay đổi hành vi:

\[
G_0=\frac74
\longrightarrow
Q(\mathrm M,\mathrm{nh})=\frac74
\longrightarrow
\pi_\varepsilon(\mathrm{nh}\mid\mathrm M)=\frac34.
\]

Đây là một lựa chọn sư phạm tốt. Sinh viên thấy kết quả học giá trị được dùng để làm gì.

Cần chuẩn bị \(7/4\) bằng đường tính ở L06-1-06.

### 6. Trang thuật toán và chạy tay ngay sau đó — L06-2-12–14

**Đạt theo thiết kế.**

L06-2-12 dự kiến có listing chia ba thủ tục có tên. L06-2-13–14 chạy tay hiện dần trên hai lượt ngay sau listing.

Nên giữ nổi bật việc bỏ qua lần ghé thứ hai của (Mát, nhanh) trong lượt thứ nhất. Đây là nơi hình đề xuất ở L06-1-06 được sử dụng lại trực tiếp.

Khi dựng, cần kiểm giới hạn 20 dòng mỗi thủ tục và 14 dòng mỗi cột. Bản đồ hiện chưa đủ để xác nhận số dòng thực tế.

### 7. Cài đặt — L06-2-15

**Đạt theo thiết kế.**

Trang cài đặt đứng sau chạy tay và được quy định không đưa mã lên mặt trang.

Các điểm cần khớp Thuật toán 06.9 gồm xử lý đồng hạng, nhận diện lần ghé đầu của cặp, tính lợi tức, bỏ lượt bị cắt và giữ bảng cố định trong lúc sinh lượt.

### 8. Đánh giá — L06-2-16–19

**Đạt về phạm vi dự kiến.**

Có GLIE, điểm dừng ứng với ε cố định, giới hạn của bảo đảm hội tụ, chệch–phương sai và chi phí.

Cần giữ ba điều kiện diễn đạt tại mục 6 bên dưới. Đặc biệt, lời giải thích vì sao GLIE chưa đủ để kết luận hội tụ của điều khiển Monte Carlo nên có trên mặt trang.

### 9. Hai vòng cải tiến — L06-3-01–12, L06-4-01–17

**Đúng cấu trúc vòng rút gọn.**

Sarsa bắt đầu bằng giới hạn chờ bốn chuyển mới cập nhật. Q-learning bắt đầu bằng sự khác nhau giữa lựa chọn tại điểm dừng của Sarsa và lựa chọn tối ưu khi \(\varepsilon=2/3\).

Cả hai đều có ý tưởng, dòng thuật toán thay đổi, chạy tay ngay sau listing và đánh giá. Việc thêm trang cài đặt cho từng cải tiến nằm trong ngân sách hiện tại.

### 10. Câu hỏi và bài tập — L06-1-08–09, L06-2-20–21, L06-3-11–12, L06-4-13–17

**Đã sửa tốt so với vòng trước.**

Các mạch nội dung đều có câu hỏi. Ba mạch thuật toán đều có trang bài tập riêng.

- L06-2-21 nêu Bài tập 06.7.
- L06-3-12 nêu Bài tập 06.10.
- L06-4-14 đã được bổ sung để nêu Bài tập 06.11.
- L06-4-15–17 dành cho Bài tập tổng hợp 06.6 và lời giải, đúng cuối mạch nội dung cuối.

Cần giữ L06-4-15 là trang đề và đặt nhãn **“Lời giải:”** trên các trang giải tương ứng. Bản đồ xác nhận vị trí và chủ đích có lời giải, chưa đủ để kiểm nguyên văn từng trang.

### Những điểm trừ về Mạch dẫn dắt

Không thấy lỗi đảo thứ tự lớn trong mười bước. Ba điểm trừ còn lại thuộc trình tự nhận thức của người học.

- **L06-1-05–07:** Phi ví dụ chưa được nhận diện rõ trước khi đi đến kết luận về tính chất.
- **L06-1-07–08:** Chưa có dấu hiệu đủ rõ rằng đang chuyển sang thử một cách đánh giá hành động mới từ trạng thái khởi tạo khác.
- **L06-1-04, L06-1-10:** Một số tên thuật toán và ứng dụng xuất hiện trước khi có trực giác tối thiểu về thao tác hoặc vấn đề chúng giải quyết.

Tôi không tính hai thất bại cụ thể L06-1-07–09 là lỗi đưa bước tính chất lên trước bước ứng dụng. Chúng đang đảm nhiệm vai trò ví dụ và mốc so sánh. Các tính chất tổng quát vẫn được trình bày ở mạch 2.

---

## 6. Kiểm ranh giới kiến thức và điều kiện toán học

### 6.1. Kiến thức Bài 02–05 — L06-1-02, L06-2-01, L06-2-10

Bản sửa giữ đúng hướng chỉ nhắc lại các công cụ đã học. Không cần định nghĩa lại giá trị hành động, cải thiện chính sách, Monte Carlo lần ghé đầu hoặc TD(0).

Điểm cần sửa là phạm vi phát biểu “cải thiện chính sách cần \(p\)” ở L06-1-02. Phải gắn điều này với phép nhìn trước từ giá trị trạng thái.

L06-2-10 đã được giao nhiệm vụ nói rõ điều khiển Monte Carlo theo khuôn lặp chính sách tổng quát, đồng thời chỉ ra những thay đổi so với Monte Carlo dự đoán của Bài 05. Cách phân biệt này đúng.

### 6.2. Điều khiển Monte Carlo — L06-2-16–19

Cần giữ đúng Nhận xét 06.12 của ghi chú.

- Với ε cố định, **nếu bảng ổn định**, chính sách tại điểm dừng là chính sách ε-mềm tốt nhất.
- GLIE gồm thăm dò vô hạn và tham lam trong giới hạn.
- Không có định lý hội tụ tổng quát cho điều khiển Monte Carlo dưới GLIE trong phạm vi bài này.
- Lợi tức là mẫu không chệch của giá trị hành động khi chính sách cố định và không bỏ lượt. Trong điều khiển, các mẫu tích lũy có thể đến từ nhiều chính sách khác nhau.
- Chi phí mỗi lượt là \(O(Tm)\), bộ nhớ cho bảng là \(O(|\mathcal S|m)\), thêm \(O(T)\) để giữ lượt.

**Điểm trừ — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Mục 1.7 của storyboard chung vẫn dự kiến đặt lý do của Nhận xét 06.12 ở ghi chú diễn giả L06-2-18.

Nên dành một dòng trên mặt trang:

> Các lợi tức trong cùng một ô có thể đến từ những chính sách khác nhau.

Đặt cạnh hình hai mẫu \(7/4\) và \(-3\) của cặp (Mát, nhanh). Hai mẫu minh họa sự biến động của lợi tức. Câu chữ giải thích riêng vấn đề chính sách thay đổi. Không dùng sự khác nhau giữa hai mẫu để suy ra rằng chúng chắc chắn đến từ hai chính sách khác nhau.

### 6.3. Sarsa — L06-3-01–10

Vòng rút gọn dự kiến có liên kết tốt.

- L06-3-01 cho thấy Monte Carlo chờ hết bốn chuyển của lượt thứ nhất.
- L06-3-02 cho thấy Sarsa có thể cập nhật ngay sau chuyển đầu, với mục tiêu \(2\) và giá trị mới \(1\).
- L06-3-04 tô dòng thay đổi.
- L06-3-05 chạy tay trên cùng lượt.
- L06-3-06 xử lý cài đặt.
- L06-3-07–10 đánh giá.

Đề nghị dùng lại đúng bốn mũi tên của L06-1-06 ở L06-3-01, đặt dấu cập nhật ở cuối lượt cho Monte Carlo và sau mỗi chuyển cho Sarsa.

**Điều kiện hội tụ tại L06-3-07–08 phải khớp Định lý 06.18.**

- MDP hữu hạn, động lực cố định, phần thưởng bị chặn, \(0\leq\gamma<1\).
- Biểu diễn bảng, khởi tạo hữu hạn.
- Mẫu chuyển đúng phân phối môi trường khi biết trạng thái và hành động, với trạng thái có tính Markov.
- Bước học được chọn từ thông tin có trước mẫu cập nhật.
- Thuật toán chạy không giới hạn số chuyển, hành động kế tiếp được rút theo chính sách lập từ bảng hiện tại.
- GLIE, bao gồm mọi cặp được thử vô hạn lần hầu chắc chắn và xác suất chọn hành động không tham lam tiến về không.
- Robbins–Monro theo từng cặp.

Không được suy ra hội tụ từ lần chạy tay có \(\alpha=1/2\).

**Điểm trừ — Cân bằng trực giác–chứng minh.** Mục 1.7 của storyboard chung dự kiến để vai trò của các điều kiện hội tụ ở ghi chú diễn giả L06-3-08. Có thể phân bổ ý nghĩa của từng điều kiện vào L06-3-07–08, tận dụng phi ví dụ bước học hằng và hình mắc kẹt ở L06-1-09. Không cần thêm trang chứng minh dài.

### 6.4. Q-learning — L06-4-01–12

Giới hạn có số ở L06-4-01 phù hợp với Ví dụ 06.12.

Với \(\varepsilon=2/3\) cố định, tại điểm dừng của Sarsa:

\[
q(\mathrm M,\cdot)=
\left(\frac{33}{17},\frac{30}{17}\right),
\]

nên hành động tham lam là chậm. Trong khi đó:

\[
q_*(\mathrm M,\cdot)=
\left(\frac{11}{4},\frac72\right),
\]

nên hành động tối ưu là nhanh.

L06-4-02 đã có nhiệm vụ nói rõ học theo chính sách là trường hợp \(b=\pi\) của khuôn cho phép chính sách hành vi và chính sách đích khác nhau. Quan hệ tổng quát–riêng này được đặt đúng chỗ.

L06-4-04–07 nên giữ hình cùng một hàng giá trị ở Nóng, với hai ô chậm \(3/4\) và nhanh \(0\).

- Sarsa đọc ô nhanh vì đó là hành động tiếp theo đã chọn.
- Q-learning đọc ô chậm vì ô đó lớn nhất.

Kết quả tại chuyển \(t=2\) của lượt thứ nhất là \(3/2\) và \(27/16\). Đây là hình quan trọng nhất để sinh viên tự kể lại sự khác nhau giữa hai thuật toán.

**L06-4-09 phải giữ đủ giả thiết của Định lý 06.24.** Ngoài các giả thiết nền và Robbins–Monro theo cặp, mọi cặp phải được cập nhật vô hạn lần hầu chắc chắn. Chính sách hành vi có thể thay đổi và có thể giữ ε cố định nếu vẫn bảo đảm độ phủ. Q-learning không đòi GLIE.

### 6.5. So sánh Sarsa và Q-learning — L06-3-09, L06-4-10, L06-4-15–17

Bản đồ chung đã ghi đúng sự khác nhau giữa điểm dừng của Sarsa và giá trị tối ưu, đồng thời có số liệu về thành tích khi học. Cần kiểm nguyên văn trang so sánh để tránh kết luận vượt điều kiện.

Với \(\varepsilon=2/3\) cố định, xét tại hai điểm dừng trên xe đua:

- Khi vẫn thăm dò, hành vi của Sarsa đạt \(32/17\), cao hơn \(34/19\) của Q-learning.
- Sau khi tắt thăm dò, chính sách tham lam của Sarsa đạt \(2\), còn chính sách tham lam của Q-learning đạt \(7/2\).

Sarsa tính đến rủi ro lái nhanh ở Nóng và chọn hành động an toàn hơn ở Mát. Q-learning học giá trị tối ưu, nhưng hành vi còn thăm dò có thể đưa xe đến vùng rủi ro thường xuyên hơn.

Với \(\varepsilon=1/2\), hai bên cùng chọn nhanh ở Mát khi lấy chính sách tham lam. Ngưỡng đổi lựa chọn của Sarsa trên ví dụ là \(6/11\).

**Hình đề xuất tại L06-4-10.** Vẽ hai cặp thanh trên cùng thang giá trị ở Mát. Cặp thứ nhất ghi “Còn thăm dò”, cặp thứ hai ghi “Tắt thăm dò”. Ghi rõ \(\varepsilon=2/3\) và điều kiện xét tại điểm dừng. Đặt một dòng dưới hình về trường hợp \(\varepsilon=1/2\) cho cùng lựa chọn.

Không kết luận phương pháp nào luôn tốt hơn.

---

## 7. Kiểm tra độc lập số liệu

Tôi đã tính lại bằng phân số từ hai dãy chuyển của L06-1-06.

**L06-1-06 — Hai dãy lợi tức đúng.**

\[
\begin{aligned}
\text{Lượt 1}&:\ (7/4,-1/2,-3,-10),\\
\text{Lượt 2}&:\ (-1/2,-3,-10).
\end{aligned}
\]

**L06-1-07 — Bảng TD(0) đúng** khi khởi tạo bằng không và dùng \(\alpha=1/2\).

- Sau lượt thứ nhất, \(V=(27/16,-37/8)\).
- Sau lượt thứ hai, \(V=(93/128,-117/16)\).

Ba giá trị nhìn trước đều đúng:

\[
Q_V(\mathrm M,\mathrm{ch})=\frac{349}{256},
\]

\[
Q_V(\mathrm M,\mathrm{nh})=
\begin{cases}
181/512 & \text{khi xác suất về Mát bằng }1/2,\\
605/256 & \text{khi xác suất về Mát bằng }1.
\end{cases}
\]

**L06-1-08–09 — Đáp án D và hai mốc giá trị đúng.** Sau giả thiết lần đầu chọn chậm, xe nhận \(1\) ở mỗi lần và không bao giờ thử nhanh. Giá trị dài hạn bằng \(2<7/2\).

**L06-2-13–14, L06-3-05, L06-4-07 — Các kết quả chạy tay trong bản đồ chung khớp dữ liệu.** Theo thứ tự các ô (Mát, chậm), (Mát, nhanh), (Nóng, chậm), (Nóng, nhanh):

- Monte Carlo sau hai lượt cho \((-1/2,-5/8,-1/2,-10)\).
- Sarsa sau lượt thứ nhất cho \((0,3/2,3/4,-5)\).
- Q-learning sau hai lượt cho \((59/64,65/32,3/4,-15/2)\).

**Thời lượng và số trang đúng.** Mạch 1 cộng thành 14 phút. Toàn bài cộng thành 72 trang, 120 phút, năm mạch. Mọi đề xuất sửa trong báo cáo đều có thể thực hiện bằng thay đổi nội dung và bố cục trên các trang hiện tại.

## 8. Thứ tự ưu tiên sửa trước khi dựng

### Ưu tiên 1 — Những chỗ sinh viên chưa tự kể lại được

1. **L06-1-02:** Nói rõ Bài 05 đánh giá chính sách cố định và chỉ cải thiện tham lam từ giá trị trạng thái mới cần mô hình trong phép tính đang xét.
2. **L06-1-05:** Nêu quyền thay đổi chính sách, việc không biết \(p\) và tiêu chuẩn gần tối ưu theo giá trị.
3. **L06-1-07:** Phân biệt \(V\) với \(v_\pi\), ghi khởi tạo, bổ sung đường tính, làm rõ môi trường giả định và giới hạn của kết luận.
4. **L06-1-08–09:** Báo hiệu cách thử mới, cho hiện diễn biến bảng và nối việc không thử hành động với việc không có dữ liệu cập nhật.

### Ưu tiên 2 — Những thay đổi giúp hình tự giải thích

5. **L06-1-06:** Vẽ lại hai lượt thành dải chuyển có lợi tức tương ứng, đánh dấu hai lần ghé (Mát, nhanh) và tính mẫu \(7/4\).
6. **L06-1-04:** Dùng ba hình nhỏ để phân biệt thời điểm cập nhật và cách đọc giá trị kế tiếp.
7. **L06-1-10:** Làm nổi một quyết định thực tế bằng hình hai nhánh tương tự L06-1-05.

### Ưu tiên 3 — Hoàn thiện trước khi kiểm deck

8. **L06-1-02, L06-1-06, L06-1-07, L06-1-10:** Kiểm số ký hiệu nội dòng, nhãn hình và độ vừa khung sau khi dựng.
9. **Storyboard chung §1.3, §1.11:** Đồng bộ liên kết mục tiêu và mô tả số khối của sơ đồ.
10. **L06-2-18, L06-3-08:** Bảo đảm lý do của những kết luận hội tụ quan trọng có thể đọc được trên mặt trang.

Sau các sửa đổi ưu tiên 1, sinh viên nên có thể tự kết thúc mạch bằng lời kể sau:

> Bài 05 giúp đánh giá một chính sách cố định. Muốn chọn hành động từ bảng giá trị trạng thái thì còn thiếu xác suất chuyển. Vì vậy cần học trực tiếp giá trị dài hạn của từng hành động. Nếu cứ chọn hành động đang có điểm cao nhất, một hành động tốt có thể không bao giờ được thử, nên cách học còn phải duy trì thăm dò.

Đây là kết quả nhận thức cần đạt khi sang mạch 2. Không cần đưa nguyên đoạn này lên L06-1-11.

## 9. Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm trừ.

- **L06-1-03–04:** Khi tên thuật toán bắt buộc xuất hiện trong mục tiêu và nội dung trước phần giảng chính thức, một hình nhỏ giải thích thao tác đặc trưng có được xem là đáp ứng yêu cầu giải thích tên ở lần dùng đầu không? Tôi đã chấm theo hướng chỉ yêu cầu trực giác tối thiểu ở đây.
- **L06-2-00, L06-3-00, L06-4-00, L06-5-00:** Bản đồ xác nhận có các trang tiêu đề mạch nhưng chưa cung cấp nguyên văn dòng khóa. Khi có storyboard tương ứng, cần kiểm dòng khóa có nêu kiến thức thu được sau mạch hay chưa. Không yêu cầu thêm câu dẫn.
- **L06-1-10:** Theo quy ước ghi trong storyboard, nguồn nằm ở ghi chú diễn giả. Tôi không giữ đề xuất vòng trước về việc bắt buộc đưa nguồn lên mặt trang. Việc kiểm đủ nguồn và năm cần thực hiện trên bản dựng.
- **L06-1-11:** Việc sinh viên chưa thể kể đầy đủ cách chạy ba thuật toán mới ở cuối mở đầu phù hợp với NT-RL-14 và NT11. Không trừ điểm vì thiếu listing, lời giải hoặc điều kiện hội tụ trên trang này.

## 10. Bảng điểm

Điểm dành cho bản storyboard mạch 1 sau chỉnh sửa. So với vòng trước, mức tiến bộ rõ nhất nằm ở trực quan hóa, khả năng phân biệt thưởng tức thời với giá trị dài hạn và liên kết giữa ví dụ với công thức. Các khoảng trống được ghi ở mục Kể lại như sinh viên vẫn chưa cho phép chấm từ 9 ở ba tiêu chí có điều kiện tương ứng.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Hai thất bại và mục đích học chính sách đã rõ, còn thiếu sự chuyển đổi từ chính sách cố định sang chính sách được phép thay đổi ở L06-1-02–05. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên kể được cách tham lam mắc kẹt và phân biệt thưởng với giá trị, còn phải đoán vai trò của lợi tức theo cặp và thao tác đặc trưng của ba phương pháp ở L06-1-04, L06-1-08–09. |
| Mạch dẫn dắt | 8 | Mốc 8. Trình tự một bài toán đúng và trang trung tâm đã đúng khuôn, nhưng phi ví dụ cùng bước chuyển sang bảng thưởng trung bình ở L06-1-07–08 chưa đủ rõ. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình quan sát một nhánh, cây đủ hai hành động và vòng mắc kẹt đều mang ý chính, còn thiếu diễn biến bảng và đường nối trực quan giữa các công cụ ở L06-1-02, L06-1-06–09. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Số liệu đúng, nghiệm đối chiếu và phép tính giá trị bằng hai đã rõ, còn thiếu đường tính lợi tức, khởi tạo TD và phép thay trọng số vào cây ở L06-1-06–07. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Phép so sánh hai môi trường và tổng chiết khấu giải thích tốt hai thất bại, còn thiếu điều kiện phân biệt giá trị đúng với ước lượng và phạm vi của môi trường giả định ở L06-1-07. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Nhu cầu học theo cặp và duy trì thăm dò đã hình thành rõ, còn thiếu mắt xích giải thích vì sao phải học lợi tức dài hạn thay cho thưởng một bước ở L06-1-06, L06-1-08–09. |
