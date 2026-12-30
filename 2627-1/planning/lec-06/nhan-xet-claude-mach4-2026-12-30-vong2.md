# Nhận xét của Claude CLI (thay Codex): mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 18 trang (L06-4-00, L06-4-01, L06-4-02, L06-4-03, L06-4-04, L06-4-05, L06-4-06, L06-4-07, L06-4-08, L06-4-09, L06-4-10, L06-4-11, L06-4-12, L06-4-13, L06-4-14, L06-4-15, L06-4-16, L06-4-17).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Q-learning: học khác chính sách" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/4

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 18 trang của phần này, đúng thứ tự trình chiếu (L06-4-00, L06-4-01, L06-4-02, L06-4-03, L06-4-04, L06-4-05, L06-4-06, L06-4-07, L06-4-08, L06-4-09, L06-4-10, L06-4-11, L06-4-12, L06-4-13, L06-4-14, L06-4-15, L06-4-16, L06-4-17), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét bản sau chỉnh sửa: mạch 4 «Q-learning: học khác chính sách» (L06-4-00 → L06-4-17)

## Kể lại như sinh viên

**1. Ý đồ của phần này.** Mạch trước cho thấy Sarsa với ε cố định học giá trị của chính chính sách đang thăm dò. Với ε = ⅔, điểm dừng của Sarsa cho chậm 33/17 > nhanh 30/17, nên xe chọn chậm ở Mát. Giá trị tối ưu thì ngược lại: nhanh 7/2 > chậm 11/4 (L06-4-01). Muốn học được $q_*$ mà vẫn giữ ε cố định, hay học từ các chuyển cũ, thì mục tiêu phải đánh giá chính sách tham lam, không đánh giá chính sách đang thăm dò. Mạch đi theo thứ tự: tách chính sách sinh dữ liệu $b$ khỏi chính sách được học $\pi$, lấy mục tiêu từ phương trình Bellman tối ưu, viết thuật toán, chạy tay cạnh Sarsa, nêu điều kiện hội tụ, nêu cái giá phải trả khi học, gộp ba cách đọc hàng kế tiếp vào một công thức, rồi so sánh ba thuật toán.

- **Không rút ra được từ trang chiếu (L06-4-01):** «chuyển cũ» là gì: chuyển do chính sách cũ hay do tác tử khác sinh ra? Trong mạch cũng không có ví dụ thực tế nào dùng dữ liệu kiểu đó. Câu cuối trang nói *cần* gì, nhưng không nói vì sao người ta muốn giữ ε cố định khi Sarsa với GLIE đã về $q_*$.

**2. Các phương pháp.**

- **Q-learning.**
  - *Ý tưởng:* kéo ô vừa thử về phía thưởng một bước, cộng chiết khấu của ô lớn nhất ở hàng của trạng thái kế tiếp, bất kể hành vi sẽ chọn gì ở trạng thái đó.
  - *Các bước:*
    1. Ở trạng thái hiện tại, chọn hành động ε-tham lam theo bảng. Đây là hành vi $b$.
    2. Thực hiện hành động, nhận thưởng và trạng thái kế tiếp.
    3. Nếu trạng thái kế tiếp là trạng thái kết thúc, mục tiêu chỉ là thưởng. Nếu không, mục tiêu là thưởng cộng γ lần ô lớn nhất của hàng kế tiếp.
    4. Sửa ô vừa thử một đoạn về phía mục tiêu, độ dài đoạn bằng bước học.
    5. Lặp lại: hành động tiếp theo chỉ được chọn sau khi sửa, theo bảng mới. Dừng khi lượt kết thúc hoặc chạm ngân sách $L$; ở điểm cắt vẫn đọc ô lớn nhất, không cần rút hành động.
  - *Vì sao giải được bài toán:* khi biết cặp, môi trường quyết định thưởng và trạng thái kế tiếp, còn phép lấy cực đại không phụ thuộc hành vi. Nếu bảng bằng $q_*$ thì mục tiêu có kỳ vọng $q_*$, nên ε cố định không kéo điểm dừng ra khỏi $q_*$ (L06-4-04, L06-4-05, L06-4-09).
  - *Khác Sarsa:* đọc ô lớn nhất thay cho ô của $A_{t+1}$; chỉ cần bộ bốn; chọn hành động sau khi cập nhật; cần độ phủ thay cho GLIE.
  - **Không rút ra được từ trang chiếu (L06-4-09):** vì sao «toán tử co» dẫn tới hội tụ. Trên xe đua cũng không có phép thử nào cho thấy $q_*$ là điểm bất động của Q-learning nhưng không phải của Sarsa khi ε cố định. Nội dung «giả thiết nền» cũng không có trên trang.
- **Lượt chạy tay so sánh (L06-4-07).** Kể được: trên cùng hai lượt, hai mục tiêu khác nhau ở các bước mà hành vi rút hành động không tham lam (ô vàng). Sau lượt 2, ở Mát, Q-learning chọn nhanh còn Sarsa chọn chậm.
  - **Không rút ra được từ trang chiếu (L06-4-07):** khác biệt này chỉ là tạm thời hay đã là điểm dừng. Với ε = ½, điểm dừng của Sarsa cũng chọn nhanh (chênh lệch 4/67 ở L06-3-09), nhưng trang không nhắc. Sinh viên dễ rút ra kết luận sai rằng «Sarsa luôn chọn chậm».
- **Thành tích khi học (L06-4-10).** Kể được: hành vi của Q-learning lái nhanh ở Mát với xác suất ⅔ (Sarsa ⅓), nên tới Nóng thường hơn và chịu −10 nhiều hơn. Vì vậy khi học, Q-learning thu 34/19, Sarsa thu 32/17. Tắt thăm dò thì ngược lại: Q-learning 7/2, Sarsa 2.
  - **Không rút ra được từ trang chiếu (L06-4-10):**
    - Số 34/19 đến từ đâu. Đường tính chỉ có ở lời giải L06-4-16, câu (b).
    - Vì sao «thu không ít hơn» đúng với mọi ε cố định. Trang chỉ nói hành vi của Sarsa là ε-mềm tốt nhất, thiếu vế «hành vi của Q-learning cũng ε-mềm».
    - Khi ε nhỏ thì sao.
- **Sarsa kỳ vọng (Expected Sarsa, L06-4-11).**
  - *Ý tưởng:* thay ô của một hành động kế tiếp rút ngẫu nhiên bằng trung bình cả hàng kế tiếp, lấy trọng số theo chính sách đích. Trung bình này bằng kỳ vọng của mục tiêu Sarsa (¾·19/8 + ¼·2 = 73/32) nên bớt nhiễu. Đặt trọng số tham lam (ε = 0) thì được Q-learning.
  - **Không rút ra được từ trang chiếu (L06-4-11):** dòng nào của listing thay đổi; điểm dừng của Sarsa kỳ vọng; nó học theo hay khác chính sách khi π là ε-tham lam.

**3. Các công thức chính.**

- **Phương trình Bellman tối ưu (L06-4-04).** Giá trị tối ưu của một cặp là kỳ vọng của thưởng cộng chiết khấu của ô tối ưu lớn nhất ở trạng thái kế tiếp. Hình có nhãn «mẫu thay kỳ vọng» và «bảng thay $q_*$», lại có hai mũi tên «hành vi chọn nhanh» và «đích tham lam: chậm», nên đọc được. ✓
- **Mục tiêu Q-learning (L06-4-05).** (1) là thưởng một bước; (2) là γ nhân giá trị kế tiếp nếu từ đó đi tham lam. Dòng thay số $Y_2 = 19/8$. ✓
  - Trong dòng cập nhật, ngoặc dưới «$t=0$» dưới số 1 vẫn khó hiểu. Đó là «ô cũ, đã sửa ở $t=0$», như hình L06-4-04 ghi.
- **Định lý hội tụ (L06-4-09).** Đọc được độ phủ và Robbins–Monro. «Giả thiết nền» và «toán tử co» không có nghĩa trên trang.
- **Mục tiêu tổng quát (L06-4-11).**
  - (1) là trọng số của chính sách đích. Ba khung có trọng số (0; 1), (¾; ¼), (1; 0) và ba giá trị 2, 73/32, 19/8.
  - Dòng «kỳ vọng của Sarsa» cho thấy «cùng kỳ vọng» bằng số. ✓
- **Phương trình điểm dừng (L06-4-16).** Hệ số ⅔, ⅓ và ¼ = γ·½ được giải thích. ✓

---

## Đề xuất của lần trước: đã làm và làm tốt đến đâu

| Trang | Đề xuất lần trước | Hiện trạng | Đánh giá |
|---|---|---|---|
| L06-4-01 | Nêu lý do giữ ε cố định hay học từ chuyển cũ | Có câu «Học $q_*$ với ε cố định hay từ chuyển cũ đòi mục tiêu đánh giá chính sách tham lam.» | **Làm được phần chính.** Câu nối giới hạn với mục tiêu rất gọn; «chuyển cũ» vẫn chưa có nghĩa trên trang. |
| L06-4-03 | Đặt tên đại lượng cho 24/17 và 7/2 | $v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}$, $v_{\pi_1}(\mathrm M)=\tfrac72$ | **Tốt.** Phi ví dụ giờ đọc được. |
| L06-4-03 | Thêm ví dụ $b\ne\pi$ | Chưa làm. Chỉ còn nhãn rời «khác chính sách: b ≠ π» dưới hình. | **Chưa làm.** |
| L06-4-03/05 | Tính chất «mục tiêu không chứa hành động nào của $b$» | Câu Trực quan L06-4-05 giữ nguyên | **Chưa làm.** |
| L06-4-03/12 | Liên hệ thực tế của học khác chính sách (DQN) | Không có trong mạch | **Chưa làm.** |
| L06-4-04 | Viết lại cụm cụt | «Ở lượt 1, bước $t=2$, xe vừa tới Nóng; có hai cách đọc hàng $Q(\mathrm N,\cdot)$.» Hình có nhãn «ô cũ». | **Tốt.** |
| L06-4-05 | Đổi «$t=0$» thành «ô cũ»; viết rõ câu Trực quan | Giữ nguyên | **Chưa làm.** |
| L06-4-06 | Chú giải dòng tô | «Dòng tô khác SARSA: mục tiêu đọc ô lớn nhất, nên chọn hành động sau cập nhật.» | **Tốt.** Câu còn nêu được quan hệ nhân quả. |
| L06-4-07 | Ghi khác biệt là tạm thời; hiện $A_{t+1}$; đổi «Q» kết thúc; viết lại chú thích | Câu kết viết thành câu đủ («Sau hai lượt, ở Mát: …»); các phần còn lại giữ nguyên | **Làm một phần.** Nguy cơ hiểu sai vẫn còn. |
| L06-4-08 | Thay bằng điểm riêng của Q-learning | Ba điểm: điểm cắt đọc cực đại, không rút hành động; chọn sau cập nhật; tắt thăm dò | **Tốt** về nội dung; chưa có hình. |
| L06-4-09 | Ghi rõ giả thiết nền; thêm dòng thay $q_*$ của xe đua | Giữ nguyên | **Chưa làm.** |
| L06-4-10 | Thêm giá trị khi học; nhãn «chọn nhanh» | Ô «khi học: 32/17 / 34/19» tô vàng, «tắt thăm dò: 2 / 7/2»; «chọn nhanh: 1/3, 2/3» | **Tốt.** Hình giờ mang được kết luận. |
| L06-4-10 | Điều kiện «ε = ½: hai bên cùng tâm $\pi_1$» | Không có | **Chưa làm.** Đây là yêu cầu ranh giới. |
| L06-4-11 | Vẽ đủ ba cách; ghi «tham lam (ε = 0)»; dòng đánh giá | Ba khung đủ trọng số, dòng kỳ vọng 73/32, chú thích có «(ε = 0)», câu «Phép rút gây nhiễu…» | **Tốt.** Chưa có dòng đổi trong listing. |
| L06-4-12 | Dòng «điểm dừng khi ε cố định», dòng «dùng chuyển do chính sách khác sinh» | Không có | **Chưa làm.** |
| L06-4-13 | Câu «hành vi chọn tham lam thì hai mục tiêu trùng» | Không có câu này, nhưng hai dòng số đều ra 19/8 | **Đủ dùng.** |
| L06-4-17 | Viết lại cụm cụt «(d)» | «(d) Tại hai điểm dừng:» | **Làm một phần.** Vẫn là cụm mở đầu. |
| Chung | Giải thích «bộ bốn», «toán tử co» | Chưa | **Chưa làm.** |

Tóm lại, các sửa về **hình** (L06-4-10, L06-4-11) và **câu chữ** (L06-4-04, L06-4-06, L06-4-08) làm tốt. Các sửa về **lập luận** chưa làm: dòng thay $q_*$ ở L06-4-09, điều kiện ε nhỏ, điểm khác biệt tạm thời ở L06-4-07, liên hệ thực tế.

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán; giới hạn Bài 05: dự đoán chỉ đánh giá chính sách cố định, cải thiện theo $v$ cần $p$ | L06-1-02, L06-1-05 | đủ |
| 2. Ví dụ chung: xe đua, γ = ½, hai lượt | L06-1-06, L06-1-07 | đủ |
| 3. Ứng dụng có nguồn | L06-1-10 (Reddy 2016, Ipek 2008, Mnih 2015) | đủ |
| 4. Tính chất: cần $q$, phải thăm dò, cải thiện trong lớp ε-mềm | L06-1-07 → L06-1-09, L06-2-01 → L06-2-09 | đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | đủ |
| 6. Listing chia hàm con | L06-2-12 | đủ |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | đủ |
| 8. Cài đặt | L06-2-15 | đủ |
| 9. Đánh giá: ε cố định, GLIE, chệch–phương sai, chi phí | L06-2-16 → L06-2-19 | đủ |
| 10. Cải tiến → bài tập | mạch 3 (Sarsa), mạch 4 (Q-learning) | xem dưới |

**Vòng rút gọn của mạch 4:**
- Giới hạn của thuật toán trước, có con số (33/17 > 30/17): L06-4-01 ✓.
- Khái niệm $b$/$\pi$: L06-4-02, L06-4-03.
- Ý tưởng: L06-4-04 ✓.
- Chỗ thay đổi: L06-4-05 (kèm cập nhật tính tay) và L06-4-06 (dòng tô) ✓.
- Chạy tay trên cùng lượt: L06-4-07, hiện dần ✓.
- Cài đặt: L06-4-08 ✓.
- Đánh giá: L06-4-09, L06-4-10, L06-4-12 ✓.
- Biến thể: L06-4-11.
- Câu hỏi: L06-4-13 ✓. Bài tập: L06-4-14 ✓. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối: L06-4-15 → L06-4-17 ✓.

**Chỗ lệch trình tự (trừ ở «Mạch dẫn dắt»):**
1. **L06-4-10 dùng 34/19 trước khi tính.** Số này chỉ được tính ở L06-4-16, câu (b). Bảng (d) ở L06-4-17 cũng lặp đúng ô của L06-4-10, nên câu (d) của bài tập đã có đáp án trước khi được hỏi.
2. **L06-4-11 chưa đủ vòng rút gọn của một biến thể.** Có ý tưởng, một bước tính tay và một dòng đánh giá, nhưng thiếu dòng đổi trong listing. Sarsa kỳ vọng cũng không có mặt trong bảng so sánh L06-4-12, nên trang này hơi đứng riêng.
3. **L06-4-03 thiếu ví dụ dương $b\ne\pi$ và phần liên hệ thực tế** của khung khái niệm. Ví dụ $b\ne\pi$ thật ra đã có ở hình L06-4-04, nhưng không được gọi tên.

---

## Góp ý theo trang

**L06-4-01** (Ý đồ của mạch)
- Gắn nghĩa cho «chuyển cũ» ngay trong câu cuối, độ dài gần như cũ: «Học $q_*$ khi giữ ε cố định, hay từ chuyển do chính sách cũ sinh ra, đòi mục tiêu đánh giá chính sách tham lam.»

**L06-4-03** (Mạch dẫn dắt; Liên kết ví dụ–toán)
- Thay hai nhãn rời «cùng chính sách: b = π / khác chính sách: b ≠ π» bằng ví dụ dương trên dòng «Ví dụ.»: «Ví dụ. $b=\pi$ ở Sarsa và Monte Carlo; $b\ne\pi$ ở Q-learning: $b$ ε-tham lam, $\pi$ tham lam (trang sau).»
- Để giữ trần 40, bỏ cụm «của Bài 05» vì $\pi_{\mathrm{deu}}$ đã gợi đúng bối cảnh.

**L06-4-04** (Liên kết ví dụ–toán)
- Thêm ký hiệu vào hai nhãn đã có: «$b$: hành vi chọn nhanh» và «$\pi$: đích tham lam: chậm». Hình khi đó thành ví dụ $b\ne\pi$ gắn với định nghĩa, mà gần như không thêm âm tiết.

**L06-4-05** (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)
- Đổi ngoặc dưới «$t=0$» thành «ô cũ».
- Viết câu Trực quan sao cho lộ ra tính chất then chốt: «Trực quan. Khi biết cặp, môi trường quyết định $R_{t+1}$, $S_{t+1}$; mục tiêu không chứa hành động nào do $b$ chọn, nên khi $Q=q_*$, mục tiêu có kỳ vọng $q_*$ với mọi hành vi.»

**L06-4-07** (Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Ranh giới)
- **Nguy cơ hiểu sai.** Viết lại câu kết: «Sau hai lượt, ở Mát, Q-learning chọn nhanh. Sarsa chọn chậm vì đã đọc ô thăm dò −5 ở Nóng; đây chưa là điểm dừng: với ε = ½, điểm dừng của Sarsa cũng chọn nhanh.»
- Đổi chú thích dạng cụm cụt thành hai ô màu mẫu kèm chữ ngắn («đọc ô khác», «bảng đã khác»), cộng một dòng «Bảng đầu bằng 0; α = γ = ε = ½.». Cách này lấy lại chỗ cho câu kết ở trên.
- Trong cột «Bộ bốn», ghi thêm hành động kế tiếp bằng chữ xám, ví dụ «(M, nh, 2, N) · ch». Sinh viên khi đó thấy ngay ô mà Sarsa đọc, không phải dò sang hàng sau.
- Nhỏ: trạng thái «Q» (Quá nhiệt) đứng cạnh cột «$Q(S_t,A_t)$». Trên trang này nên ghi «Q, kết thúc» hoặc tô trạng thái kết thúc màu xám.

**L06-4-08** (Trực quan hóa): xem đề xuất hình 2.

**L06-4-09** (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)
- Thay «giả thiết nền» bằng giả thiết đã nêu ở L06-1-05: «MDP hữu hạn, $\gamma<1$».
- Viết lại dòng ý tưởng chứng minh để «co» có nghĩa: «Mục tiêu là mẫu của vế phải phương trình Bellman tối ưu; vế phải này thu khoảng cách giữa hai bảng lại γ lần, nên chỉ có một điểm bất động $q_*$.»
- Thêm hai công thức hiển thị, không tốn âm tiết, để kiểm điểm bất động trên xe đua với ε = ⅔, $q_*(\mathrm N,\cdot)=(\tfrac52;-10)$:
  $$\text{Q-learning: }2+\tfrac12\bigl(\tfrac12\max(\tfrac{11}4;\tfrac72)+\tfrac12\max(\tfrac52;-10)\bigr)=\tfrac72=q_*(\mathrm M,\mathrm{nh})$$
  $$\text{Sarsa: }2+\tfrac12\bigl(\tfrac12\cdot\tfrac{13}4+\tfrac12\cdot(-\tfrac53)\bigr)=\tfrac{115}{48}\ne\tfrac72$$
  Hai số 13/4 = ⅓·11/4 + ⅔·7/2 và −5/3 = ⅔·5/2 + ⅓·(−10) là trung bình theo hành vi ε-tham lam. Đây là dòng chứng minh trên ví dụ mà định lý còn thiếu.

**L06-4-10** (Cân bằng; Ranh giới)
- Viết lại câu đầu để có đủ lý do và đủ điều kiện: «Với ε = ⅔, hành vi của Sarsa là ε-mềm tốt nhất, nên thu hơn hành vi, cũng ε-mềm, của Q-learning. Với ε = ½, hai hành vi cùng tâm $\pi_1$.»
- Dưới ô «khi học: 34/19», ghi nguồn của số: «giá trị của tâm $\pi_1$, câu (b) bài tập tổng hợp».

**L06-4-11** (Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán)
- Thay câu đầu, độ dài gần như cũ: «Sarsa kỳ vọng thay ô của $A_{t+1}$ rút ngẫu nhiên bằng trung bình theo $\pi$: cùng kỳ vọng với Sarsa, ít nhiễu hơn.»
- Thêm dòng đổi: «Chỉ đổi dòng 2 của MỤC-TIÊU: thay max bằng tổng có trọng số $\pi$.»
- Trang hiện đã khoảng 45 âm tiết, có thể vượt trần 40 của trang có hình. Muốn thêm thì rút cụm «Lượt 1, $t=2$» vì hình đã chỉ rõ bước.

**L06-4-12** (Mạch dẫn dắt; khung khái niệm)
- Gộp «Dữ liệu trước cập nhật» và «Bộ nhớ thêm» thành một dòng, ví dụ «cả lượt ($T$ chuyển) / bộ năm / bộ bốn». Chỗ trống dùng cho hai dòng mới:
  - «Điểm dừng khi ε cố định»: ε-mềm tốt nhất / ε-mềm tốt nhất / $q_*$.
  - «Học từ chuyển do chính sách khác sinh»: không / không / có, như DQN trên Atari (Mnih và cộng sự, 2015). Dòng này là phần liên hệ thực tế cho khái niệm học khác chính sách.

**L06-4-15 / L06-4-17** (Mạch dẫn dắt; Ranh giới)
- Câu (d) hiện lặp L06-4-10. Đổi thành «(d) Với ε = ½, so giá trị ở Mát khi học của hai hành vi.». Lời giải: cả hai cùng tâm $\pi_1$, cùng $\tfrac{140}{67}$ (số đã có ở L06-2-09). Như vậy vế «ε nhỏ thì hai bên cùng chọn» có đường tính, và câu (d) không còn có đáp án sẵn trước khi hỏi.
- Viết «(d)» thành câu đủ: «(d) Bảng dưới so giá trị ở Mát của hai thuật toán.»

---

## Đề xuất hình

1. **L06-4-10, nâng cấp hình hai cột.** Thêm bên phải một dải hẹp «ε = ½». Dải có hai chấm chồng nhau trên một trục giá trị ở Mát, cùng ghi 140/67, nhãn «cùng tâm $\pi_1$». Đối chiếu với hai chấm tách nhau 32/17 và 34/19 của ε = ⅔, sinh viên thấy ngay: «chỉ khi ε lớn, hai hành vi mới khác nhau.»
2. **L06-4-08, hình cài đặt.** Dùng lại trục thời gian lượt 1 của L06-3-06, vạch cắt L = 3. Chỉ đổi khung giữa (bị cắt, xe ở Nóng): bỏ ô nền vàng viền đứt «chỉ để tính mục tiêu», thay bằng hàng Nóng (chậm 3/4, nhanh 0) có ô 3/4 tô vàng, ghi «đọc max, không rút hành động», và $Y = 2+\tfrac12\cdot\tfrac34 = \tfrac{19}8$. Hai khung còn lại giữ nguyên. Đặt hai hình cạnh nhau trong đầu sinh viên, khác biệt duy nhất nằm ở khung giữa.
3. **L06-4-03, gắn hai nhãn rời vào hình.** Trên mũi tên chấm «có thể dùng bảng Q», tách thành hai nhãn: «Sarsa: $b=\pi$ = ε-tham lam theo Q» và «Q-learning: $b$ ε-tham lam, $\pi$ tham lam theo Q». Nếu cách này làm trang vượt trần 40, chỉ làm đề xuất chữ ở L06-4-03/L06-4-04 phía trên.

---

## Ranh giới với Bài 02–05 và các yêu cầu chung

- Phương trình Bellman tối ưu chỉ được nhắc lại (L06-4-04). ✓
- Điều kiện hội tụ của Q-learning đúng: độ phủ, kể cả ε cố định, cộng Robbins–Monro theo cặp. L06-4-12 ghi đúng điều kiện của Sarsa, và ghi «với GLIE: không nêu định lý» cho Monte Carlo. ✓
- **Vế «với ε nhỏ thì hai bên cùng chọn» vẫn thiếu** (L06-4-07, L06-4-10). Không trang nào viết «Q-learning tốt hơn», nhưng câu kết L06-4-07 ở ε = ½ dễ đọc theo nghĩa đó.
- Quan hệ tổng quát–riêng:
  - học theo chính sách là trường hợp $b=\pi$ (L06-4-02) ✓;
  - tham lam là ε-tham lam với ε = 0 (L06-4-11) ✓, mới thêm, làm tốt.
- Khung khái niệm của $b$/$\pi$:
  - định nghĩa ✓; phi ví dụ ✓, đã có tên đại lượng;
  - ví dụ $b\ne\pi$ chưa được gọi tên;
  - tính chất chưa phát biểu rõ;
  - liên hệ thực tế thiếu.
- Câu chưa đủ nghĩa: chú thích L06-4-07, «giả thiết nền;» ở L06-4-09, «(d) Tại hai điểm dừng:» ở L06-4-17.
- Tên chưa giải thích ở lần dùng đầu: «toán tử co» (L06-4-09); «chuyển cũ» (L06-4-01). «Bộ bốn» đọc được qua ví dụ ở L06-4-07, chấp nhận được.

---

## Câu hỏi cho tác giả

- L06-4-02 định nghĩa hai cặp: hành vi/đích và học theo/khác chính sách. Nếu tính là hai phần tử mới thì trang vượt luật «≤ 1 phần tử mới». Tách thành hai trang thì deck, hiện ở khoảng 72 trang, sẽ vượt trần. Tác giả có coi cặp theo/khác chính sách là hệ quả của cặp $b$/$\pi$, tức chỉ một phần tử, không? Điểm này không tính vào bảng điểm.
- Khung khái niệm đòi «phi ví dụ», nhưng danh sách nhãn được phép không có «Phi ví dụ.». Vì vậy phi ví dụ ở L06-4-03 (và L06-2-05) chỉ nhận ra được qua nội dung. Tác giả có muốn bổ sung nhãn này vào danh sách không? Không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L06-4-01 nêu giới hạn bằng số và nêu đích cần đạt, nhưng «chuyển cũ» và lý do muốn giữ ε cố định vẫn phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: Q-learning kể lại được từng bước, có lý do, khớp listing và lượt chạy tay; còn không rút ra được vì sao «co» dẫn tới hội tụ (L06-4-09), khác biệt ở L06-4-07 là tạm thời hay không, và dòng đổi của Sarsa kỳ vọng. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự vòng rút gọn đúng; còn L06-4-10 dùng 34/19 trước khi tính và câu (d) lặp nó, L06-4-11 thiếu dòng đổi và không có trong bảng L06-4-12, L06-4-03 thiếu ví dụ $b\ne\pi$. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L06-4-01, L06-4-04, L06-4-10, L06-4-11 đã mang ý chính và đọc được độc lập; còn quy trình ở điểm cắt (L06-4-08) viết bằng chữ, và nhãn rời ở hình L06-4-03. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi mục tiêu đều có dòng thay số và phi ví dụ đã có tên đại lượng; còn ngoặc «$t=0$» ở L06-4-05 và số 34/19 ở L06-4-10 chưa có đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Sarsa kỳ vọng có cả trực giác lẫn dòng số; định lý hội tụ chỉ có một dòng ý tưởng mà «co» không có nghĩa và chưa có phép thử $q_*$ trên xe đua, còn «thu không ít hơn» thiếu vế «hành vi của Q-learning cũng ε-mềm». |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi dòng của Q-LEARNING gắn với một tính chất (hành vi $b$ ↔ độ phủ, đích tham lam ↔ Bellman tối ưu, chọn sau cập nhật có lý do); Sarsa kỳ vọng chưa có dạng thuật toán trên trang. |
