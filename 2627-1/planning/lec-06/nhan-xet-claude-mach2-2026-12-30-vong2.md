# Nhận xét của Claude CLI (thay Codex): mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 22 trang (L06-2-00, L06-2-01, L06-2-02, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-07, L06-2-08, L06-2-09, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-16, L06-2-17, L06-2-18, L06-2-19, L06-2-20, L06-2-21).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Điều khiển bằng Monte Carlo với chính sách ε-tham lam" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/2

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
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L06-2-00, L06-2-01, L06-2-02, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-07, L06-2-08, L06-2-09, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-16, L06-2-17, L06-2-18, L06-2-19, L06-2-20, L06-2-21), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo mạch 2 (bản sau chỉnh sửa): Điều khiển bằng Monte Carlo với chính sách ε-tham lam (L06-2-00 … L06-2-21)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 22 trang, cùng những gì đã học ở mạch mở đầu.)*

### 1. Ý đồ của phần này

Ở mạch mở đầu tôi đã thấy hai trở ngại. Bảng $V$ phải có $p$ mới chọn được hành động. Còn nếu chỉ chọn ô lớn nhất thì tác tử kẹt ở $\pi_{\mathrm{ch}}$, giá trị 2, thấp hơn $\tfrac72$. Phần này giải từng trở ngại. Bảng theo cặp $Q$ cho phép chọn hành động mà không cần $p$ (L06-2-01, L06-2-02). Chính sách ε-tham lam bắt tác tử thử cả hành động chưa chọn (L06-2-03 … L06-2-06). Một mệnh đề cho biết cải thiện ε-tham lam không làm giảm giá trị trong lớp ε-mềm (L06-2-07, L06-2-08). Với mô hình, lặp kiểu này trên xe đua dừng ở $\tfrac{140}{67}$, còn dưới $v_*$ (L06-2-09). Ghép các ý đó lại được điều khiển Monte Carlo: lấy trung bình lợi tức của từng cặp và đổi chính sách sau mỗi lượt (L06-2-10 … L06-2-14). Mạch kết thúc bằng phần đánh giá: ε cố định cho chính sách ε-mềm tốt nhất, GLIE giảm dần ε, rồi chệch, phương sai và chi phí (L06-2-16 … L06-2-19).

Chỗ còn hụt:
- **L06-2-03.** Lý do "chỉ khai thác thì kẹt" phải nhớ lại hình ở L06-1-09; mặt trang chỉ có cụm "chậm, ô bằng 1".
- **L06-2-19.** Phần "đi tới đâu" dừng ở bảng chi phí. Ô "từ Nóng: 4/ε bước" nằm trong cột "Vì sao", không thành một câu nêu giới hạn.

### 2. Các phương pháp, thuật toán

**a) Cải thiện tham lam theo $q_\pi$ (L06-2-01)**
- *Ý tưởng:* đọc hàng $q_\pi(s,\cdot)$ và chọn ô lớn nhất, nên không cần $p$.
- *Vì sao đúng:* ô lớn nhất không nhỏ hơn trung bình theo $\pi$, mà trung bình đó chính là $v_\pi$. Nhãn "Nhắc lại:" giờ cho thấy đây là kiến thức cũ.
- *Trên ví dụ:* từ $\pi_{\mathrm{deu}}$, một bước cải thiện cho $\pi_{\mathrm{ch}}$; giá trị ở Mát tăng từ $\tfrac{24}{17}$ lên 2. Trang không nói đây đúng là chính sách bị kẹt ở L06-1-09.

**b) Chính sách ε-tham lam (L06-2-04, L06-2-05)**
- *Ý tưởng:* rải đều phần ε cho mọi hành động, dồn phần $1-\varepsilon$ vào các ô lớn nhất.
- *Vì sao giải được:* mọi hành động có xác suất dương, nên ô nào cũng còn cơ hội được sửa.
- *Quan hệ với cái đã có:* ε = 0 là chính sách tham lam, ε = 1 là $\pi_{\mathrm{deu}}$.
- Kể lại được đầy đủ nhờ hình ba khung cột.

**c) Lặp chính sách ε-mềm (L06-2-09)**
- *Ý tưởng:* lặp chính sách như cũ, nhưng bước cải thiện lấy ε-tham lam với ε = ½. "Tâm" là hành động tham lam, nhận khối $1-\varepsilon$.
- *Diễn biến:* tâm đi $\pi_{\mathrm{deu}}\to\pi_{\mathrm{ch}}\to\pi_1$ rồi dừng, $v(\text{Mát})=\tfrac{140}{67}<\tfrac72$.
- Bản này đã ghi ε nên tôi kể lại được.
- *Chỗ hụt:* hàng "tối ưu" không nói đó là trường hợp ε = 0.

**d) Điều khiển Monte Carlo (L06-2-10 … L06-2-15)**
- *Ý tưởng:* thay $q_\pi$ đúng bằng trung bình lợi tức của từng cặp, rồi cải thiện ε-tham lam sau mỗi lượt.
- *Các bước bằng lời:*
  1. Đặt bảng $Q$ và các bộ đếm về 0.
  2. Cho xe chạy một lượt; ở mỗi bước chọn ε-tham lam theo bảng hiện tại. Lượt quá ngân sách thì bỏ.
  3. Tính lợi tức tại mọi bước.
  4. Đi từ đầu lượt. Gặp cặp nào lần đầu trong lượt thì tăng bộ đếm của cặp đó và kéo ô về phía lợi tức một đoạn bằng nghịch đảo bộ đếm, tức là lấy trung bình.
  5. Lượt sau dùng bảng mới, nên chính sách cũng mới.
- *Vì sao giải được:* chọn hành động chỉ đọc bảng $Q$. Phần chọn đều giữ việc thăm dò. Chính sách cố định trong lượt, nên lợi tức lần ghé đầu có kỳ vọng $q_\pi$ (L06-2-11).
- *Khác trước:* Monte Carlo của Bài 05 ước lượng theo trạng thái, với chính sách cố định.
- *Chỗ hụt 1:* ở lượt 2 (L06-2-14), trang ghi "tâm ở Mát đổi sang chậm", tức tâm lùi khỏi $\pi_1$ là chính sách tối ưu. Trang không nói vì sao điều này không trái mệnh đề ở L06-2-07: bảng sau hai lượt chưa phải $q_\pi$. **Không rút ra được từ trang chiếu** (L06-2-14).
- *Chỗ hụt 2:* listing gọi SINH-LƯỢT(L) nhưng không cho thấy hàm này gọi CHỌN-ε-THAM-LAM. Mối nối chỉ nằm ở chú thích của dòng "lặp K lần" (L06-2-12).
- *Chỗ hụt 3:* dòng "nếu dùng lịch: ε ← ε_{N(s)}(s)" và chữ "lịch GLIE" ở Đầu vào xuất hiện bốn trang trước định nghĩa GLIE (L06-2-12).

**e) Lịch thăm dò GLIE (L06-2-16, L06-2-17)**
- *Ý tưởng:* giảm ε dần, nhưng đủ chậm để mọi cặp vẫn được thử vô hạn lần.
- *Ví dụ và phi ví dụ:* lịch $1/n$ đạt cả hai điều kiện. Lịch ½ cố định vi phạm "tham lam trong giới hạn". Lịch $1/n^2$ vi phạm "thăm dò vô hạn". Mỗi phi ví dụ vi phạm đúng một thuộc tính, nên kể lại được tốt.
- *Kết quả ở L06-2-18:* "ε cố định, bảng ổn định → ε-mềm tốt nhất", với lý do "coi phần chọn đều là một phần của môi trường". Vì sao bảng ổn định lại cho chính sách ε-mềm tốt nhất: **không rút ra được từ trang chiếu** (L06-2-18).
- *Chệch (L06-2-19):* ô Kết quả ghi "không", ô Vì sao ghi "ô trộn nhiều chính sách". Đọc trên trang, tôi không biết điều khiển Monte Carlo có chệch hay không: **không rút ra được từ trang chiếu** (L06-2-19).

### 3. Các công thức chính

| Trang | Công thức | Kể lại bằng lời | Còn thiếu |
|---|---|---|---|
| L06-2-01 | $\max_a q_\pi\ge\sum_a\pi q_\pi=v_\pi\Rightarrow v_{\pi'}\ge v_\pi$ | Ô lớn nhất không nhỏ hơn trung bình theo $\pi$; trung bình đó là $v_\pi$. | Đủ. |
| L06-2-04 | $\pi_\varepsilon=\frac{\varepsilon}{m}+(1-\varepsilon)\frac{\mathbf 1\{a\in\mathcal G\}}{\lvert\mathcal G\rvert}$ | (1) là sàn chia đều, tổng ε; (2) là phần khai thác, chia đều trên tập tham lam. Hai số ¼ và ¾ khớp. | Đủ. |
| L06-2-06 | $\pi(a\mid s)\ge\varepsilon/m(s)$ | Mỗi hành động giữ ít nhất phần sàn. | Đủ. |
| L06-2-07 | $\sum_a\pi'q_\pi\ge v_\pi$, $v_{\pi'}\ge v_\pi$ | Vế trái là giá trị khi bước đầu theo $\pi'$, sau đó theo $\pi$; bản này đã ghi rõ. | Ví dụ chỉ thay số bất đẳng thức thứ nhất. Bất đẳng thức thứ hai đã có số ở L06-2-09, hàng 1 ($\tfrac{116}{57}\ge\tfrac{24}{17}$), nhưng hai trang không trỏ nhau. |
| L06-2-08 | $w=\frac{\pi-\varepsilon/m}{1-\varepsilon}$; $v_\pi\le\sum\pi'q_\pi$ | $w$ là phần của $\pi$ nằm trên sàn, chuẩn hóa lại cho tổng bằng 1. Trung bình theo $w$ không vượt cực đại. | Thiếu câu "ε = 0 thì mệnh đề chính là định lý cải thiện chính sách". |
| L06-2-11 | $Q\leftarrow Q+\frac1N[G_t-Q]$ | (1) ước lượng cũ, (2) nghịch đảo số lần ghé, nên ô là trung bình, (3) lợi tức. Có dòng thay số. | Đủ. |
| L06-2-16 | $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ | Xác suất chọn tập tham lam tiến tới 1. | Chưa rõ $t$ đếm lượt, bước hay lần chọn. |
| L06-2-17 | $\prod(1-\frac1{2n})\le e^{-\sum 1/(2n)}=0$ | Tích là xác suất không bao giờ thử hành động kia kể từ lần ghé $n_0$. | Phải tự suy ra $\frac1{2n}=\varepsilon_n/m$. |
| L06-2-19 | $O(Tm)$, $O(\lvert\mathcal S\rvert m)$ | Mỗi bước đọc một hàng của bảng; bảng có một ô cho mỗi cặp. | "$4/\varepsilon$" ứng với chính sách nào thì không ghi; theo L06-3-01, đó là tâm $\pi_1$. |

**Chỗ cần sửa trước hết:** L06-2-14 (bảng nhiễu và tâm lùi), L06-2-18 (lý do của kết quả với ε cố định), L06-2-19 (dòng chệch), L06-2-12 (lịch ε đi trước GLIE).

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | L06-2-02: nhãn $V$ "sau lượt 1" sai; dùng $V$ Monte Carlo sau lượt 1; thêm nghĩa của $Q$ vào định nghĩa | **Một phần** | Nhãn đã đúng ("TD(0) hai lượt"), nên hết sai. Bảng vẫn so hai thuật toán ở hai thời điểm, và câu "$V$ không tách hai hành động" chưa chỉ vào con số nào. Định nghĩa vẫn chưa nói $Q$ ước lượng $q_\pi$. |
| 2 | L06-2-19: dòng "Chệch: không" gây hiểu sai | **Một phần, chưa đạt** | Đã thêm "ô trộn nhiều chính sách" vào cột Vì sao, nhưng cột Kết quả vẫn ghi "không". Hai cột giờ mâu thuẫn nhau. |
| 3 | Tiêu đề hiện ε thành "E" | **Đã sửa tốt** | Mọi tiêu đề từ L06-2-04 đến L06-2-09 hiện đúng ε. |
| 4 | L06-2-01: thêm "Nhắc lại:"; câu "số tính từ mô hình" | **Đã sửa tốt** | |
| 5, 15 | L06-2-03: định nghĩa thăm dò và khai thác thành câu; hình "kẹt và gỡ" | **Chưa làm** | Trang vẫn là bảng ba cột với các cụm cụt. |
| 6 | L06-2-12: chú thích SINH-LƯỢT; thêm α vào chữ ký; tô dòng lịch | **Chưa làm** | Đầu vào còn thêm chữ "lịch GLIE", tức dùng tên này trước định nghĩa. |
| 7 | L06-2-14: câu "Q chưa phải $q_\pi$, mệnh đề chưa áp dụng" | **Một phần** | Trang đã nêu hiện tượng (tâm đổi sang chậm), chưa nêu bài học. |
| 8 | L06-2-16: dòng nối từ L06-2-09; đổi chỉ số $t$ | **Chưa làm** | Tiêu đề nay vừa một dòng. Xem đề xuất đổi thứ tự ở điểm 5 dưới đây. |
| 9 | Trạm dừng nêu giới hạn bằng số ở cuối mạch | **Một phần** | L06-2-19 có "từ Nóng: 4/ε bước". L06-3-01 mở mạch 3 bằng đúng con số này, nên cầu nối sang cải tiến đã có. Ở mạch 2, con số vẫn chưa thành câu giới hạn. |
| 10 | L06-2-07: nghĩa của vế trái; quan hệ ε = 0 với định lý cải thiện | **Một phần** | Nghĩa vế trái đã có. Quan hệ tổng quát–riêng chưa có. Câu thêm vào đẩy trang lên khoảng 48 âm tiết, xem điểm 9. |
| 11 | L06-2-18: giải thích "coi chọn đều là môi trường"; điểm bất động | **Chưa đạt** | Chỉ đổi chữ. Lý do vẫn là cụm cụt, và nhãn "Lý do" không nằm trong danh sách nhãn được phép. |
| 12 | L06-2-17: ví dụ "nhanh ở Mát" thay "nhanh ở Nóng"; quá 4 ký hiệu nội dòng | **Chưa làm** | |
| 13, 14 | Liên hệ thực tế cho ε-tham lam và GLIE (DQN) | **Chưa làm** | |
| 16 | L06-2-15: thêm bối cảnh | **Một phần** | Đã có "với bảng 0 và ε = ½". "Lần ghé đầu xét theo cặp" vẫn cụt. |
| 17 | L06-2-20: thống nhất a–d | **Đã sửa tốt** | |
| 18 | L06-2-00: cụm thứ năm thành kiến thức | **Đã sửa tốt** | "GLIE: giảm thăm dò mà vẫn thử mọi cặp". |
| 19 | L06-2-10: rút tiêu đề | **Đã sửa** | |
| — | L06-2-09: ghi ε, định nghĩa "tâm" | **Đã sửa tốt** | Dòng "Ký hiệu:" giúp kể lại được cả trang. |
| — | Bảy đề xuất hình (L06-2-03, -08, -09, -13, -17, -18, -19) | **Chưa làm hình nào** | |

**Tóm lại:** các lỗi hình thức (ε trong tiêu đề, nhãn, phương án a–d, ε ở L06-2-09) đã sửa gọn. Các lỗi nội dung có ảnh hưởng tới việc kể lại (L06-2-14, L06-2-18, L06-2-19) mới sửa nửa chừng, và chưa có hình mới nào.

---

## Kiểm trình tự mười bước (NT-RL-14)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L06-1-05 | Đúng chỗ. |
| 2. Ví dụ | L06-1-06 | Mạch 2 dùng lại xe đua, γ = ½, hai lượt, xuyên suốt. Đúng TB25. |
| 3. Ứng dụng có nguồn | L06-1-10 | Mạch 2 không nối lại lần nào, kể cả khi định nghĩa ε-tham lam, bảng $Q$, GLIE. Khung khái niệm thiếu bước "liên hệ thực tế". |
| 4. Tính chất | L06-2-01 … L06-2-09 | Đủ ba ý: cần $q$, phải thăm dò, cải thiện trong lớp ε-mềm. L06-2-09 đặt ở đây chấp nhận được, vì nó là hệ quả của mệnh đề khi biết mô hình. Nhưng L06-2-18 lặp lại kết luận của nó mà không trỏ về con số $\tfrac{140}{67}$. |
| 5. Ý tưởng kèm cập nhật tính tay | L06-2-10, L06-2-11 | Có. |
| 6. Listing | L06-2-12 | **Lệch:** dòng lịch ε và chữ "lịch GLIE" (bước 9) lọt vào bước 6. |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | Có fragment, số đúng (đã tính lại). L06-2-13 vẫn thiếu cột $\pi_\varepsilon$ dù L06-2-14 có. |
| 8. Cài đặt | L06-2-15 | Đúng loại nội dung. |
| 9. Đánh giá | L06-2-16 … L06-2-19 | Đủ thành phần. **Lệch:** thứ tự định nghĩa GLIE → ba lịch → hội tụ làm GLIE xuất hiện trước lý do cần nó, tức trước kết quả "ε cố định dừng dưới $v_*$". Dòng chệch mâu thuẫn. |
| 10. Câu hỏi, bài tập | L06-2-20, L06-2-21 | Đúng luật. |

---

## Điểm trừ và cách sửa

### Lỗi nội dung, cần sửa trước

**1. L06-2-19, dòng Chệch (Cân bằng trực giác–chứng minh).** Ô Kết quả ghi "không: π cố định, không bỏ lượt", ô Vì sao ghi "ô trộn nhiều chính sách". Thuật toán ở L06-2-12 vừa đổi chính sách sau mỗi lượt vừa bỏ lượt bị cắt (L06-2-15), nên nó có chệch.

*Sửa trong trần 40:*
- Kết quả: "có".
- Vì sao: "ô trộn nhiều chính sách; bỏ lượt bị cắt".

Ý "không chệch khi π cố định" là kiến thức của Bài 05, và L06-3-10 vẫn giữ ý này. Cách sửa này bớt khoảng 2 âm tiết, đủ chỗ cho điểm 6.

**2. L06-2-14, tâm lùi khỏi $\pi_1$ mà không có lời giải thích (Hiểu trực quan thuật toán).** Thay câu "Thăm dò ở Nóng nhận −10; tâm ở Mát đổi sang chậm." bằng:

> "Tâm ở Mát lùi từ nhanh về chậm: $Q$ mới là trung bình của một, hai lợi tức, chưa phải $q_\pi$, nên mệnh đề cải thiện chưa áp dụng."

Để giữ trần 40, bỏ cột "Lần ghé đầu?". Ở lượt 2 cả ba hàng đều là "có", nên cột này không mang thông tin. Câu mới vừa lấp chỗ hụt ở mục Kể lại, vừa chuẩn bị cho dòng "GLIE: chưa có định lý".

**3. L06-2-18, lý do của kết quả với ε cố định (Cân bằng trực giác–chứng minh, Văn phong).** "Lý do," không nằm trong danh sách nhãn được phép, và cụm "coi phần chọn đều là một phần của môi trường" không kể lại được. Đề xuất viết lại, khoảng 50 âm tiết, đúng trần của trang "Hội tụ:":

- "ε cố định, $Q$ ổn định: π ε-tham lam theo chính $q_\pi$ của nó, tức điểm dừng của lặp ε-mềm, chính sách ε-mềm tốt nhất."
- Công thức hiển thị, không tính âm tiết: $v(\mathrm M)=\tfrac{140}{67}<\tfrac72=v_*(\mathrm M)$, trỏ về L06-2-09.
- "Ý tưởng chứng minh. Gộp phần chọn đều vào môi trường; π tối ưu trong môi trường mới."

Dòng GLIE chuyển sang L06-2-17 (xem điểm 5).

**4. L06-2-18, cách nói về GLIE (đúng như ghi chú).** "học phần không nêu định lý" dễ bị hiểu là có định lý nhưng học phần bỏ qua. Ghi chú nói điều khiển Monte Carlo dưới GLIE **không có định lý tổng quát**. Nên viết "chưa có định lý tổng quát: một ô gộp lợi tức của nhiều chính sách". Cụm cũ còn ở L06-3-10, L06-4-12, L06-5-03; các mạch đó nằm ngoài phần chấm, tác giả nên sửa đồng bộ.

### Mạch dẫn dắt

**5. Đổi thứ tự L06-2-16 … L06-2-18, không thêm trang.** Thứ tự đề xuất:

1. L06-2-15, Cài đặt.
2. **Hội tụ với ε cố định** (L06-2-18 viết lại theo điểm 3), kết bằng "dưới $v_*$".
3. L06-2-16, GLIE.
4. L06-2-17, ba lịch, thêm dòng cuối "Điều khiển Monte Carlo với GLIE: chưa có định lý tổng quát". Đây là trang "So sánh …", trần 80, hiện khoảng 71 âm tiết nên còn chỗ.
5. L06-2-19, chi phí.

Như vậy GLIE xuất hiện ngay sau lý do cần nó, và chỗ chuyển thiếu lý do từ L06-2-15 sang L06-2-16 biến mất.

**6. L06-2-19, giới hạn mở mạch sau.** Ô Vì sao của dòng Thời gian nên ghi "chờ hết lượt; tâm $\pi_1$, Nóng: $4/\varepsilon$ bước". Cụm "chờ hết lượt" khớp nhãn giới hạn trên sơ đồ Nội dung (L06-1-04) và trang mở mạch 3 (L06-3-01).

**7. L06-2-12 (Từ lý thuyết đến thuật toán).**
- Đổi thành SINH-LƯỢT(Q, ε, L) và chuyển chú thích "▷ mỗi bước gọi CHỌN-ε-THAM-LAM" xuống đúng dòng này. Số dòng không đổi.
- Đầu vào: bỏ chữ "GLIE"; ghi "ε cố định hay lịch giảm $\varepsilon_n(s)$". Dòng "nếu dùng lịch" thêm chú thích "▷ điều kiện cho lịch: phần đánh giá".
- **Mâu thuẫn nhỏ mới phát hiện:** với lịch, ε đổi theo $N(s)$ ngay trong lượt, trong khi L06-2-11 viết "Chính sách cố định trong lượt". Sửa L06-2-11 thành "Với ε cố định, chính sách không đổi trong lượt, nên …" (thêm khoảng 3 âm tiết). Câu này cũng nối thẳng sang lý do "một ô gộp lợi tức của nhiều chính sách".

**8. L06-2-02 (Liên kết ví dụ–toán).** Nếu tác giả muốn giữ $V$ của TD(0) để khớp L06-1-07, thì đổi câu kết thành câu có số: "Ở Nóng, $V$ chỉ có một số; $Q$ tách thành $-\tfrac12$ (chậm) và $-10$ (nhanh)." Định nghĩa thêm "…, ước lượng $q_\pi(s,a)$".

### Cân bằng và quan hệ tổng quát–riêng

**9. L06-2-07, mật độ.** Tôi đếm được khoảng 48 âm tiết ngoài công thức hiển thị (trần 40), sau khi thêm câu về vế trái. Cần đo lại bằng `deck_lint`. Nếu quá trần:
- bỏ "với mọi $s$," ở Kết luận;
- ghi ví dụ gọn thành "Ví dụ. $\pi'$ tâm $\pi_{\mathrm{ch}}$, ε = ½:".

**10. L06-2-08, thiếu quan hệ tổng quát–riêng của mệnh đề.** Dòng 3 thêm: "ε = 0: mọi chính sách là 0-mềm, mệnh đề chính là định lý đó". Trang sẽ khoảng 49 âm tiết, trong trần 50.

**11. L06-2-07 và L06-2-09.** Nối hai trang: ở L06-2-07 thêm "$v_{\pi'}(\mathrm M)=\tfrac{116}{57}$ ở vòng 1, trang sau" vào khối công thức hiển thị. Ở L06-2-09, đổi nhãn hàng "tối ưu" thành "ε = 0: lặp chính sách". Đây là quan hệ tổng quát–riêng thứ hai, gần như không tốn chữ.

**12. L06-2-17.**
- Câu cuối đổi sang ví dụ có hại thật: "Với lịch $1/n^2$, lái nhanh ở Mát có xác suất dương không được thử lại sau lượt 2 ($-\tfrac58<-\tfrac12$): kẹt ở chậm như $\pi_{\mathrm{ch}}$."
- Trang còn 5 ký hiệu nội dòng ngoài bảng; chuyển "$m=2$" vào tiêu đề cột.

### Khung khái niệm: liên hệ thực tế

**13.**
- **L06-2-17:** thêm một hàng bảng "DQN trên Atari: ε giảm 1 → 0,1 rồi giữ | có | không". Đây là một phi ví dụ thực tế của GLIE, vi phạm đúng thuộc tính tham lam trong giới hạn, và cũng là liên hệ thực tế cho ε-tham lam. Tác giả nên đối chiếu con số với Mnih và cộng sự (2015).
- **L06-2-02:** nếu còn chỗ, thêm "Lunar Lander của bài thực hành: bảng $Q$ có 2 187 × 4 ô". Số này đã có ở L06-1-10.

### Văn phong, chi tiết

**14.**
- **L06-2-15:** "Lần ghé đầu xét theo cặp" nên thành câu: "Lần ghé đầu xét theo cặp, không theo trạng thái: (Mát, chậm) và (Mát, nhanh) đếm riêng."
- **L06-2-12:** tiêu đề bị ngắt giữa "MC-ĐIỀU-" và "KHIỂN"; nên rút tiêu đề cho vừa một dòng.
- **L06-2-16:** ghi rõ "$t$: lần chọn hành động thứ $t$".

---

## Đề xuất trình bày trực quan hơn (bài đang đúng 72 trang; mọi đề xuất thay tại chỗ)

Xếp theo mức có ích cho việc kể lại:

1. **L06-2-14, hình "tâm lùi".** Hai cặp cột nhỏ cho $Q(\text{Mát},\cdot)$, đặt cạnh bảng.
   - Trước lượt 2: chậm 0, nhanh $\tfrac74$; cột nhanh tô vàng, ghi "tâm = $\pi_1$".
   - Sau lượt 2: chậm $-\tfrac12$, nhanh $-\tfrac58$; cột chậm tô vàng.
   - Mũi tên ghi "một lợi tức −3"; đường nét đứt $q_*(\text{Mát},\text{nhanh})=\tfrac72$.
   - Hình này thay cho chữ ở điểm 2, và cũng là hình phương sai đề xuất lần trước cho L06-2-19.
2. **L06-2-09, đồ thị bậc thang** (thay bảng).
   - Trục ngang là vòng 0, 1, 2; trục đứng là $v(\text{Mát})$: 1,41; 2,04; 2,09.
   - Đường nét đứt ở $\tfrac72$, ghi "ε = 0: $v_*$". Khoảng trống giữa hai mức ghi "giá của thăm dò, ε = ½".
   - Dưới mỗi điểm ghi tâm: đều, $\pi_{\mathrm{ch}}$, $\pi_1$.
3. **L06-2-18, hình "gộp chọn đều vào môi trường".**
   - Từ nút Mát, tác tử chọn "nhanh" và đi vào một ô tròn "môi trường mới".
   - Từ ô tròn ra hai nhánh: "giữ nhanh ¾" và "đổi thành chậm ¼".
   - Hình làm cho dòng "Ý tưởng chứng minh" ở điểm 3 kể lại được.
4. **L06-2-17, đồ thị ba lịch** (thay bảng).
   - Trục ngang là lần ghé $n$ từ 1 đến 10; trục đứng là $\varepsilon_n/2$.
   - Ba đường: ½ nằm ngang ("không tham lam dần"), $1/(2n)$ ("tổng vô hạn: GLIE"), $1/(2n^2)$ ("tổng hữu hạn: có thể ngừng thử").
   - Thêm đường DQN: giảm rồi nằm ngang ở 0,05.
5. **L06-2-13, dải lượt 1 phía trên bảng.** Dùng cùng kiểu dải với L06-3-01.
   - Bốn chuyển với phần thưởng 2, 1, 2, −10.
   - Mũi tên đi ngược từ phải sang trái tính lợi tức: −10 → −3 → −½ → $\tfrac74$.
   - Cặp (Mát, nhanh) ở $t=2$ viền đứt.
   - Có dải thì bỏ được cột "Lần ghé đầu?" và thêm cột $\pi_\varepsilon=\tfrac12$ cho khớp L06-2-14.
6. **L06-2-08, chứng minh bằng thanh xếp chồng**, cùng kiểu L06-2-05.
   - So $\pi_{\mathrm{deu}}$ với $\pi'$ ở Mát: phần sàn ¼ giống nhau; phần ½ còn lại chia đều ở $\pi_{\mathrm{deu}}$, dồn vào chậm ở $\pi'$.
   - Chú thích số: $\tfrac{24}{17}\le\tfrac{53}{34}$.
7. **L06-2-03.** Lấy lại khung cuối của hình L06-1-09 (ô nhanh mờ, "không thử"), thêm mũi tên "thăm dò: thử nhanh với xác suất ¼" và hai câu định nghĩa thăm dò, khai thác. Không vẽ lại cả hình của mạch 1.

---

## Câu hỏi cho tác giả

*(Không tính vào điểm, vì muốn sửa trọn thì phải đụng luật cố định.)*

1. Trang listing L06-2-12 đưa vào cùng lúc $N(s)$, $\mathcal V$ và lịch ε, vượt "≤ 1 phần tử mới mỗi trang". Trang "Thuật toán." có được miễn luật này không?
2. Bài đang ở trần 72 trang. Muốn có một trang riêng làm trạm dừng "chờ hết lượt" ở cuối mạch 2 thì phải gộp L06-2-16 với L06-2-17. Tác giả có muốn vậy không, hay coi trang L06-3-01 là đủ cho bước "giới hạn nêu bằng một con số"?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: kể lại được vì sao cần $q$, cần thăm dò và cần ε-mềm, nhưng L06-2-03 còn dựa vào hình ở mạch mở đầu, và cuối mạch (L06-2-19) chưa có câu nêu giới hạn. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước và lý do của điều khiển Monte Carlo kể được, nhưng chỗ tâm lùi ở L06-2-14 và lý do của kết quả với ε cố định ở L06-2-18 không kể lại được từ trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các nhãn và số đã gọn hơn, nhưng lịch ε vẫn lọt vào listing trước GLIE, và GLIE vẫn đến trước lý do cần nó (L06-2-15 sang L06-2-16). |
| Trực quan hóa | 8 | Mốc 8: các hình ở L06-2-05, -06, -10 mang ý chính và tiêu đề đã hiện đúng ε, nhưng lặp ε-mềm, chứng minh, ba lịch và hội tụ vẫn chỉ là bảng hay chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số xe đua và vế trái của mệnh đề đã có nghĩa, nhưng $\tfrac1{2n}$ ở L06-2-17 và chỉ số $t$ ở L06-2-16 chưa được giải nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mệnh đề ε-mềm có ví dụ và ý tưởng chứng minh, nhưng kết quả với ε cố định (L06-2-18) thiếu cả trực giác lẫn ý chứng minh, và dòng chệch ở L06-2-19 tự mâu thuẫn. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: bảng theo cặp, chọn ε-tham lam và trung bình lần ghé đầu đều gắn với tính chất đã nêu, nhưng dòng lịch ε ở L06-2-12 chưa gắn với tính chất nào và trái câu "chính sách cố định trong lượt" ở L06-2-11. |
