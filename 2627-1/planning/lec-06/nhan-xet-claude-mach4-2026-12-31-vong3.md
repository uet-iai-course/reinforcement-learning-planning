# Nhận xét của Claude CLI (thay Codex): mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `1fede47`; 18 trang (L06-4-00, L06-4-01, L06-4-02, L06-4-03, L06-4-04, L06-4-05, L06-4-06, L06-4-07, L06-4-08, L06-4-09, L06-4-10, L06-4-11, L06-4-12, L06-4-13, L06-4-14, L06-4-15, L06-4-16, L06-4-17).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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

**1. Ý đồ của phần này.**
- Ở mạch trước, Sarsa với ε cố định học giá trị của chính chính sách đang thăm dò. Với ε = ⅔, điểm dừng của Sarsa cho ô chậm 33/17 lớn hơn ô nhanh 30/17, nên xe chọn chậm ở Mát. Giá trị tối ưu thì ngược lại: nhanh 7/2, chậm 11/4 (L06-4-01).
- Vì vậy, muốn học $q_*$ khi giữ ε cố định, hay khi học từ chuyển cũ, mục tiêu phải đánh giá chính sách tham lam chứ không đánh giá chính sách đang chạy.
- Mạch đi theo thứ tự: tách chính sách sinh dữ liệu $b$ khỏi chính sách được học $\pi$ → lấy mục tiêu từ phương trình Bellman tối ưu → listing → chạy tay cạnh Sarsa → cài đặt → định lý hội tụ → thành tích khi học và sau khi học → ba cách đọc hàng kế tiếp → bảng so sánh → câu hỏi và bài tập.

Những chỗ **không rút ra được từ trang chiếu (L06-4-01):**
- «Chuyển cũ» là chuyển do ai sinh ra. Cả mạch không có ví dụ nào học từ dữ liệu như vậy.
- Vì sao lại muốn giữ ε cố định, trong khi Sarsa với GLIE đã về $q_*$. Trang không nêu cái giá của giới hạn bằng giá trị. Con số đó thật ra đã có ở L06-4-10: tắt thăm dò sau khi học bằng Sarsa chỉ thu 2, còn tối ưu là 7/2.

**2. Các phương pháp.**

- **Q-learning.**
  - *Ý tưởng:* kéo ô vừa thử về phía thưởng một bước cộng γ lần ô lớn nhất của hàng kế tiếp, bất kể hành vi sẽ chọn gì ở trạng thái đó.
  - *Các bước:*
    1. Ở trạng thái hiện tại, chọn hành động ε-tham lam theo bảng. Đây là hành vi $b$.
    2. Thực hiện hành động, nhận thưởng và trạng thái kế tiếp.
    3. Nếu trạng thái kế tiếp là trạng thái kết thúc, mục tiêu chỉ là thưởng. Nếu không, mục tiêu là thưởng cộng γ lần ô lớn nhất của hàng kế tiếp; đây là phần của chính sách đích tham lam.
    4. Sửa ô vừa thử một đoạn về phía mục tiêu.
    5. Chỉ sau khi sửa mới chọn hành động tiếp theo, theo bảng mới. Lượt dừng khi tới trạng thái kết thúc hay chạm ngân sách $L$. Ở điểm cắt vẫn đọc ô lớn nhất, không cần rút hành động.
    6. Học xong thì tắt thăm dò và đi tham lam theo bảng.
  - *Vì sao giải được bài toán:* mục tiêu không chứa hành động nào do $b$ chọn. Nếu bảng đã bằng $q_*$ thì kỳ vọng mục tiêu bằng $q_*$; trang L06-4-09 kiểm điều này bằng số ở ô (Mát, nhanh). Vì vậy ε cố định không kéo điểm dừng ra khỏi $q_*$.
  - *Khác Sarsa:* đọc ô lớn nhất thay cho ô của $A_{t+1}$; chỉ cần bộ bốn; chọn hành động sau khi cập nhật; giả thiết là độ phủ thay cho GLIE (L06-4-06, L06-4-12).
  - **Không rút ra được từ trang chiếu (L06-4-09):**
    - «$T$ co» nghĩa là gì, và vì sao co thì hội tụ. Ký hiệu $T$ cũng khác $T^*$ đã dùng ở hình L06-3-08.
    - Số 5/2 trong dòng kiểm tra là gì: nó là $q_*(\mathrm N,\mathrm{ch})=v_*(\mathrm N)$, nhưng chưa xuất hiện ở trang nào. Hai hệ số ½ là xác suất chuyển của nhánh nhanh, trang cũng không ghi.
    - Không có phép đối chiếu cho thấy $q_*$ *không* là điểm dừng của Sarsa khi ε cố định. Đây lại là ý chính của mạch.
  - **Không rút ra được từ trang chiếu (L06-4-05):** $b$ còn ảnh hưởng gì sau khi đã vắng mặt trong mục tiêu. Ý «$b$ chỉ quyết định cặp nào được sửa» là cầu nối tới giả thiết độ phủ, nhưng trang không nói.

- **Lượt chạy tay so sánh (L06-4-07).**
  - Kể được: trên cùng hai lượt, hai mục tiêu khác nhau ở các bước mà hành động kế tiếp không phải tham lam (ô vàng). Ở bước (2, 0), hai mục tiêu khác nhau vì hai bảng đã khác nhau (ô khung). Sau hai lượt, ở Mát, Q-learning chọn nhanh, Sarsa chọn chậm và «chưa ở điểm dừng».
  - **Không rút ra được từ trang chiếu (L06-4-07):**
    - Cột Sarsa đọc ô của $A_{t+1}$, nhưng hành động này không có trong cột «Bộ bốn», nên phải dò xuống hàng dưới.
    - Điểm dừng của Sarsa với ε = ½ chọn gì. Câu «chưa ở điểm dừng» không nói kết quả đúng sẽ ra sao.
    - Chú thích ghi «ε bằng ½», nhưng không ô nào dùng ε, vì hành động đã cho sẵn. Đây chính là chỗ cho thấy hai lượt cũ dùng được cho Q-learning, nhưng trang bỏ qua.

- **Thành tích khi học (L06-4-10).**
  - Kể được: với ε = ⅔, hành vi của Q-learning lái nhanh ở Mát với xác suất ⅔, còn Sarsa ⅓. Vì vậy Q-learning tới Nóng thường hơn, chịu −10 nhiều hơn, và khi học thu 34/19 < 32/17. Tắt thăm dò thì ngược lại: 7/2 > 2. Với ε = ½, hai hành vi cùng tâm $\pi_1$.
  - **Không rút ra được từ trang chiếu (L06-4-10):**
    - 34/19 tính ra sao. Đường tính chỉ có ở lời giải L06-4-16 (b), tức sau trang này.
    - Vì sao «thu không ít hơn» đúng với *mọi* ε cố định, như dòng khóa ở L06-4-00 khẳng định. Trang thiếu vế «hành vi của Q-learning cũng ε-mềm».
    - Với ε = ½, giá trị chung của hai hành vi là bao nhiêu.

- **Sarsa kỳ vọng (Expected Sarsa, L06-4-11).**
  - *Ý tưởng:* thay ô của một hành động kế tiếp rút ngẫu nhiên bằng trung bình cả hàng, lấy trọng số theo $\pi$. Trung bình này bằng kỳ vọng của mục tiêu Sarsa (¾·19/8 + ¼·2 = 73/32) nhưng không còn nhiễu do phép rút.
  - *Chỗ đổi:* dòng 2 của MỤC-TIÊU-Q-LEARNING, max thành tổng.
  - **Không rút ra được từ trang chiếu (L06-4-11):**
    - Q-learning là trường hợp ε = 0 của công thức này. Bản trước có ghi; bản này đã mất.
    - Sarsa kỳ vọng học theo hay khác chính sách, và điểm dừng của nó là gì.

**3. Các công thức chính.**

- **Phương trình Bellman tối ưu (L06-4-04).** Giá trị tối ưu của một cặp là kỳ vọng của thưởng cộng γ lần ô tối ưu lớn nhất ở trạng thái kế tiếp. Hình có nhãn «mẫu thay kỳ vọng», «bảng thay $q_*$», «hành vi chọn nhanh», «đích tham lam: chậm», nên đọc được. ✓
- **Mục tiêu và cập nhật Q-learning (L06-4-05).**
  - (1) là thưởng một bước; (2) là γ lần giá trị kế tiếp nếu từ đó đi tham lam.
  - Dòng thay số $Y_2=19/8$; ngoặc dưới số 1 giờ ghi $Q(\mathrm M,\mathrm{nh})$, dưới ½ ghi α. ✓
- **Dòng kiểm điểm bất động (L06-4-09).**
  - Vế trái là kỳ vọng mục tiêu ở (Mát, nhanh) khi bảng bằng $q_*$; vế phải trả lại đúng 7/2.
  - Còn thiếu ở L06-4-09: hai hệ số ½ (xác suất sang Mát hay sang Nóng) và số 5/2 không có nghĩa trên trang.
- **Mục tiêu tổng quát (L06-4-11).** $\pi(a'\mid S_{t+1})$ là trọng số của mỗi ô hàng kế tiếp. Ba khung trọng số (0; 1), (¾; ¼), (1; 0) cho 2, 73/32, 19/8. ✓
- **Hệ phương trình điểm dừng (L06-4-16).** ⅔ và ⅓ là xác suất của chính sách; ¼ = γ·½. ✓

---

## Đề xuất của lần trước: đã làm và làm tốt đến đâu

| Trang | Đề xuất lần trước | Hiện trạng | Đánh giá |
|---|---|---|---|
| L06-4-01 | Gắn nghĩa cho «chuyển cũ» | Vẫn «hay từ chuyển cũ» | **Chưa làm.** |
| L06-4-03 | Ví dụ dương $b\ne\pi$ trên dòng «Ví dụ.» | «Ví dụ. $b=\pi$ ở Sarsa và Monte Carlo; $b\ne\pi$ ở Q-learning: $b$ ε-tham lam, $\pi$ tham lam.» | **Tốt.** Đúng như đề xuất. Hai nhãn rời dưới hình vẫn còn, nên giờ trùng ý với dòng ví dụ. |
| L06-4-03 | Bỏ «của Bài 05» để giữ trần | Đã bỏ | **Có làm, nhưng mất một tên.** Số 7/2 mất tên $v_{\pi_1}(\mathrm M)$, nên phi ví dụ lại thiếu một nửa. |
| L06-4-04 | Thêm $b$, $\pi$ vào hai nhãn của hình | Chưa | **Chưa làm.** |
| L06-4-05 | Ngoặc dưới «$t=0$» → «ô cũ» | Ngoặc ghi $Q(\mathrm M,\mathrm{nh})$ | **Tốt**, cách khác nhưng rõ. |
| L06-4-05 | Viết lại câu Trực quan | Giữ nguyên | **Chưa làm.** |
| L06-4-07 | Câu kết ghi rõ khác biệt là tạm thời | «Sarsa chậm, chưa ở điểm dừng» | **Làm một phần.** Câu đã chặn được cách hiểu «Sarsa luôn chọn chậm», nhưng chưa nói điểm dừng với ε = ½ chọn nhanh. «Sarsa chậm» là cụm thiếu động từ. |
| L06-4-07 | Ghi $A_{t+1}$ màu xám; viết chú thích thành câu; xử lý «Q» kết thúc | Giữ nguyên | **Chưa làm.** |
| L06-4-09 | Thay «giả thiết nền» | «MDP hữu hạn, $\gamma<1$» | **Tốt.** |
| L06-4-09 | Câu ý tưởng chứng minh cho «co» có nghĩa | «Mục tiêu lấy mẫu $T$ của Bellman tối ưu; $T$ co, điểm bất động $q_*$» | **Chưa đạt.** «Co» vẫn chưa có nghĩa, lại thêm ký hiệu mới $T$. |
| L06-4-09 | Dòng thay $q_*$ trên xe đua cho Q-learning và Sarsa | Có dòng của Q-learning (½·7/2 + ½·5/2) | **Làm một phần, tốt.** Thiếu dòng đối chiếu của Sarsa; 5/2 chưa có tên. |
| L06-4-10 | Lý do «cũng ε-mềm»; nguồn của 34/19 | Thêm «Hành vi Q-learning: ε-tham lam tâm $\pi_1$, thu 34/19 ở Mát.» | **Làm một phần.** Tâm $\pi_1$ đã rõ; vế «cũng ε-mềm» và đường tính 34/19 vẫn thiếu. |
| L06-4-10 | Điều kiện «ε = ½: hai bên cùng tâm $\pi_1$» | «Với ε = ½, hai hành vi cùng tâm $\pi_1$.» | **Tốt.** Đủ yêu cầu ranh giới. |
| L06-4-11 | Câu đầu; dòng đổi listing; bỏ «Lượt 1, $t=2$» | Có câu mới, có «dòng 2 của MỤC-TIÊU-Q-LEARNING: max thành tổng», đã bỏ cụm | **Tốt.** Có một chỗ lùi: nhãn «(ε = 0)» dưới khung Q-learning biến mất. |
| L06-4-12 | Gộp hai dòng dữ liệu; thêm «Điểm dừng, ε cố định» và «theo/khác chính sách» | Đủ cả ba | **Tốt.** Chưa có liên hệ thực tế (DQN). |
| L06-4-15/17 | Câu (d) hỏi ε = ½; viết «(d)» thành câu | Giữ nguyên | **Chưa làm.** Câu (d) vẫn lặp đáp án đã có ở L06-4-10. |
| Hình 1–3 | Dải ε = ½ ở L06-4-10; hình điểm cắt ở L06-4-08; nhãn hình L06-4-03 | Không có | **Chưa làm.** |

**Tóm lại:** các sửa ở định lý (giả thiết, dòng thay số), điều kiện ε = ½, dòng đổi của Sarsa kỳ vọng và ba dòng mới của bảng so sánh đều làm tốt. Còn bỏ ngỏ bốn việc:
- «chuyển cũ» chưa có nghĩa;
- «co» chưa có nghĩa;
- thứ tự 34/19 ↔ bài tập (d);
- câu chữ của L06-4-07.

Có hai chỗ lùi nhỏ: tên $v_{\pi_1}(\mathrm M)$ ở L06-4-03 và nhãn «ε = 0» ở L06-4-11.

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán; giới hạn Bài 05 (dự đoán chỉ đánh giá chính sách cố định; cải thiện theo $v$ cần $p$) | L06-1-02, L06-1-05 | đủ |
| 2. Ví dụ chung: xe đua, γ = ½, hai lượt | L06-1-06 | đủ |
| 3. Ứng dụng có nguồn | L06-1-10 (Reddy 2016, Ipek 2008, Mnih 2015) | đủ |
| 4. Tính chất: cần $q$; phải thăm dò; cải thiện trong lớp ε-mềm | L06-1-07 → L06-1-09, L06-2-01 → L06-2-09 | đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | đủ |
| 6. Listing chia hàm con | L06-2-12 | đủ |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | đủ |
| 8. Cài đặt | L06-2-15 | đủ |
| 9. Đánh giá: điểm dừng ε cố định, GLIE, chệch–phương sai, chi phí | L06-2-16 → L06-2-19 | đủ |
| 10. Cải tiến → bài tập | mạch 3 (Sarsa), mạch 4 (Q-learning) | xem dưới |

**Vòng rút gọn của mạch 4:**
- Giới hạn có con số (33/17 > 30/17): L06-4-01 ✓.
- Khái niệm $b$/$\pi$: L06-4-02, L06-4-03 ✓.
- Ý tưởng: L06-4-04 ✓. Chỗ thay đổi: L06-4-05, kèm cập nhật tính tay, và L06-4-06, dòng tô ✓.
- Chạy tay trên cùng lượt, hiện dần, ngay sau listing: L06-4-07 ✓.
- Cài đặt: L06-4-08 ✓.
- Đánh giá: L06-4-09, L06-4-10, L06-4-12 ✓.
- Biến thể: L06-4-11, có dòng đổi ✓.
- Câu hỏi: L06-4-13 ✓. Bài tập: L06-4-14 ✓. Bài tập tổng hợp có lời giải, ở cuối mạch nội dung cuối: L06-4-15 → L06-4-17 ✓.

**Chỗ lệch trình tự (trừ ở «Mạch dẫn dắt»):**
1. **L06-4-10 dùng 34/19 trước khi tính.** Đường tính chỉ có ở lời giải L06-4-16 (b). Bảng (d) ở L06-4-17 lặp đúng bốn ô của L06-4-10. Câu (a) của bài tập tổng hợp cũng lặp nguyên phép tính ở L06-3-09. Như vậy bài tập tổng hợp chỉ có câu (b) là mới.
2. **Khẳng định chung ở dòng khóa L06-4-00** («với ε cố định … Sarsa thu không ít hơn») không có trang nào chứng minh. Trên trang chỉ có trường hợp ε = ⅔.
3. **L06-4-11 đứng riêng:** Sarsa kỳ vọng không có trong bảng L06-4-12, và không có dòng đánh giá điểm dừng hay hội tụ.

---

## Góp ý theo trang

**L06-4-01** (Ý đồ của mạch)
- Gắn nghĩa cho «chuyển cũ» và nêu cái giá bằng giá trị. Viết lại câu cuối thành hai câu:
  - «Tắt thăm dò sau khi học, xe chọn chậm và thu 2, dưới $v_*(\mathrm M)=\tfrac72$.»
  - «Học $q_*$ khi giữ ε cố định, hay từ chuyển do chính sách khác sinh, cần mục tiêu đánh giá chính sách tham lam.»
- Hai câu này khoảng 35 âm tiết; nhãn hình đều ≤ 5 âm tiết, nên trang vẫn dưới trần 40.

**L06-4-03** (Liên kết ví dụ–toán; khung khái niệm)
- Viết lại phi ví dụ để lộ đúng thuộc tính bị vi phạm và trả lại tên cho 7/2: «Trung bình lợi tức các lượt của $\pi_{\mathrm{deu}}$ cho $v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}$, không cho $v_{\pi_1}(\mathrm M)=\tfrac72$: mục tiêu $G_t$ đánh giá $b$.»
- Bỏ hai nhãn rời «cùng chính sách: b = π / khác chính sách: b ≠ π» dưới hình, vì dòng «Ví dụ.» đã nói đủ. Phần âm tiết lấy lại dùng cho câu phi ví dụ dài hơn.

**L06-4-04** (Liên kết ví dụ–toán)
- Đổi hai nhãn thành «$b$: hành vi chọn nhanh» và «$\pi$: đích tham lam: chậm». Mỗi nhãn vẫn ≤ 5 âm tiết nên không tốn trần. Hình khi đó là ví dụ $b\ne\pi$ gắn thẳng với định nghĩa.

**L06-4-05** (Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán)
- Câu Trực quan hiện viết «không chứa hành động do $b$ chọn». Viết như vậy chưa chính xác, vì $A_t$ do $b$ chọn và có mặt trong cặp được sửa. Viết lại: «Trực quan. Mục tiêu không chứa hành động kế tiếp do $b$ chọn; $b$ chỉ quyết định cặp nào được sửa. Nên khi $Q=q_*$, kỳ vọng mục tiêu là $q_*$ với mọi $b$ có độ phủ.»
- Câu này nối thẳng sang giả thiết «độ phủ» của L06-4-09, mà hiện chưa có cầu nối nào.

**L06-4-07** (Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Ranh giới)
- Câu kết: «Ở Mát, Q-learning chọn nhanh. Sarsa chọn chậm nhưng chưa ở điểm dừng: với ε = ½, điểm dừng của Sarsa cũng chọn nhanh.»
- Chú thích, viết thành câu và tận dụng việc không ô nào dùng ε: «Bảng đầu bằng 0, α = γ = ½. Hai lượt cũ không ô nào dùng ε: Q-learning học $q_*$ từ chuyển do chính sách khác sinh.»
  - Câu này cho «chuyển cũ» một ví dụ ngay trên ví dụ chung, không thêm trang.
  - Nghĩa của ô vàng và ô khung chuyển thành hai mẫu màu nhỏ cạnh bảng, nhãn ≤ 5 âm tiết: «đọc ô khác», «bảng đã khác».
- Trong cột «Bộ bốn», ghi hành động kế tiếp bằng chữ xám, ví dụ «(M, nh, 2, N) · ch». Như vậy thấy ngay ô Sarsa đọc.
- Trạng thái «Q» đứng sát cột «$Q(S_t,A_t)$». Trên trang này nên ghi «QN» hoặc tô xám «Q, kết thúc».
- Hai bảng cuối gạch chân ô tham lam mà không có chú giải. Thêm «gạch: tham lam».

**L06-4-08** (Trực quan hóa)
- Trang chỉ có chữ. Xem đề xuất hình 2.
- Có thể thêm một ý cài đặt riêng của Q-learning: «đồng hạng ở hàng kế tiếp không đổi mục tiêu, vì max chỉ lấy giá trị».

**L06-4-09** (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)
- Bỏ ký hiệu $T$, hoặc dùng đúng $T^*$ như hình L06-3-08. Viết câu ý tưởng sao cho «co» có nghĩa: «Ý tưởng chứng minh. Mục tiêu là mẫu của vế phải Bellman tối ưu; vế phải thu khoảng cách hai bảng γ lần, nên chỉ có một điểm bất động $q_*$.»
- Gắn nghĩa cho các số trong công thức hiển thị bằng ngoặc dưới, không tốn âm tiết: ½ ghi «$p$», 7/2 ghi «$\max q_*(\mathrm M,\cdot)$», 5/2 ghi «$\max q_*(\mathrm N,\cdot)$».
- Thêm công thức hiển thị thứ hai, phép đối chiếu với Sarsa ở ε = ⅔:
  $$\text{Sarsa: }2+\tfrac12\bigl(\tfrac12\cdot\tfrac{13}4+\tfrac12\cdot(-\tfrac53)\bigr)=\tfrac{115}{48}\ne\tfrac72$$
  với 13/4 = ⅓·11/4 + ⅔·7/2 và −5/3 = ⅔·5/2 + ⅓·(−10) là trung bình theo hành vi ε-tham lam. Đây là dòng chứng minh trên ví dụ cho ý chính của mạch: $q_*$ là điểm dừng của Q-learning nhưng không là điểm dừng của Sarsa.
- Câu ý tưởng mới dài hơn khoảng 7 âm tiết. Để giữ trần 50, rút «cả ε cố định» thành «kể cả ε cố định», hay bỏ «Giả thiết:» vì danh sách đã tự nói. Cần đo lại bằng `deck_lint.py`.

**L06-4-10** (Cân bằng; Liên kết ví dụ–toán; Mạch dẫn dắt)
- Viết lại ba dòng chữ, khoảng 39 âm tiết:
  - «Với ε = ⅔: hành vi Sarsa là ε-mềm tốt nhất; hành vi Q-learning cũng ε-mềm, nên thu ít hơn.»
  - «34/19: giải như 32/17, ở Mát đổi chỗ hai xác suất.»
  - «Với ε = ½, hai hành vi cùng tâm $\pi_1$.»
- Dòng giữa cho 34/19 một đường tính, dựa vào phép giải đã thấy ở L06-3-09. Dòng đầu cho lý do tổng quát của dòng khóa L06-4-00.

**L06-4-11** (Ranh giới: quan hệ tổng quát–riêng)
- Trả lại nhãn «tham lam, ε = 0» dưới khung Q-learning. Nhãn ≤ 5 âm tiết nên không tính vào trần.
- Trang hiện ước khoảng 45 âm tiết, có thể vượt trần 40 của trang có hình. Rút chú thích dài thành «$\pi$ ε-tham lam: Sarsa kỳ vọng (Expected Sarsa); đổi dòng 2 của MỤC-TIÊU-Q-LEARNING.» Cần đo lại.

**L06-4-12** (Khung khái niệm: liên hệ thực tế; Đánh giá)
- Ô «khác: dùng được chuyển cũ» → «khác: dùng được chuyển cũ, như DQN (Mnih và cộng sự, 2015)». Đây là phần liên hệ thực tế còn thiếu của khái niệm học khác chính sách. Nguồn đã có ở L06-1-10.
- Dòng «Điểm dừng, ε cố định» đang trộn hai loại đối tượng: «ε-mềm tốt nhất» là chính sách, còn $q_*$ là bảng. Ghi thống nhất theo bảng: «$q$ của ε-mềm tốt nhất / $q$ của ε-mềm tốt nhất / $q_*$».
- Nếu còn chỗ trong trần 80, thêm dòng «Chi phí mỗi chuyển: $O(m)$, thêm $O(T)$ bộ nhớ / $O(m)$ / $O(m)$». Bảng của mạch 3 có dòng này nhưng bảng này đã bỏ.

**L06-4-13** (tinh chỉnh)
- Lời giải chỉ giải thích phương án b. Thêm nửa dòng cho thấy ý mà bài tập L06-4-14 sẽ khai thác: «Khi $A_2$ là tham lam, hai mục tiêu trùng: cùng 19/8.»

**L06-4-15 / L06-4-17** (Mạch dẫn dắt; Cân bằng trực giác–chứng minh)
- Thay câu (d) đang lặp L06-4-10 bằng câu chứng minh khẳng định chung của mạch: «(d) Chứng tỏ: với mọi ε cố định, hành vi của Sarsa tại điểm dừng thu không ít hơn hành vi của Q-learning; nêu khi nào bằng nhau.»
- Lời giải ở L06-4-17: «Hành vi Q-learning ε-tham lam theo $q_*$, nên ε-mềm. Hành vi Sarsa là ε-mềm tốt nhất, nên không kém. Hai bên bằng nhau khi cùng tâm, như ε = ½.»
- Cách này bỏ được câu (d) có đáp án sẵn trước khi hỏi, và cho dòng khóa L06-4-00 một chứng minh. Cụm cụt «(d) Tại hai điểm dừng:» cũng mất theo.

---

## Đề xuất hình

1. **L06-4-10, dải ε = ½.**
   - Thêm bên phải hình hai cột một trục dọc hẹp «giá trị ở Mát khi học».
   - Ở ε = ⅔ có hai chấm tách nhau: Sarsa 32/17, Q-learning 34/19.
   - Ở ε = ½ có hai chấm chồng nhau, nhãn «cùng tâm $\pi_1$: 140/67». Số 140/67 đã có ở L06-2-09.
   - Mọi nhãn ≤ 5 âm tiết. Sinh viên thấy ngay khoảng cách giữa hai thuật toán chỉ mở ra khi ε lớn.
2. **L06-4-08, hình điểm cắt.**
   - Dùng lại trục thời gian lượt 1 của L06-3-06, vạch cắt L = 3.
   - Chỉ đổi khung giữa (bị cắt, xe ở Nóng): thay ô «chọn nhanh, chỉ để tính mục tiêu» bằng hàng Nóng (chậm 3/4 tô vàng, nhanh 0), nhãn «đọc max, không rút», và $Y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$.
   - Đặt cạnh hình của Sarsa trong trí nhớ sinh viên, khác biệt duy nhất nằm ở khung giữa.
3. **L06-4-09, cây kiểm điểm bất động** (nếu đo lại thấy trang còn chỗ dưới trần 40 của trang có hình).
   - Gốc (Mát, nhanh), +2. Hai nhánh ½: nhánh sang Mát có hàng $q_*$ (11/4; 7/2), ô 7/2 tô vàng «max»; nhánh sang Nóng có hàng (5/2; −10), ô 5/2 tô vàng.
   - Bên cạnh, viền đứt, cùng hai hàng nhưng tô theo trọng số ε-tham lam (⅓; ⅔) và (⅔; ⅓), ghi «Sarsa: 115/48».
   - Nếu không đủ chỗ, chỉ làm hai công thức hiển thị như ở phần góp ý cho L06-4-09.

---

## Ranh giới với Bài 02–05 và các yêu cầu chung

- Phương trình Bellman tối ưu chỉ được nhắc lại (L06-4-04). ✓
- Điều kiện hội tụ:
  - Q-learning: độ phủ (kể cả ε cố định), Robbins–Monro theo cặp, MDP hữu hạn, $\gamma<1$ (L06-4-09) ✓.
  - Sarsa: GLIE, Robbins–Monro (L06-4-12) ✓.
  - Monte Carlo: «với GLIE: không nêu định lý» ✓.
- «Q-learning tốt hơn» luôn đi kèm điều kiện: L06-4-10 có cả ε = ⅔ lẫn ε = ½ ✓. Câu kết L06-4-07 nên ghi rõ điều kiện như đề xuất ở trên.
- Quan hệ tổng quát–riêng:
  - $b=\pi$ (L06-4-02) ✓;
  - tham lam là ε-tham lam với ε = 0: đã mất ở L06-4-11, cần trả lại.
- Khung khái niệm $b$/$\pi$:
  - định nghĩa ✓; ví dụ ✓;
  - phi ví dụ: có, nhưng chưa nêu thuộc tính bị vi phạm và 7/2 chưa có tên;
  - tính chất: câu Trực quan ở L06-4-05, cần viết rõ;
  - liên hệ thực tế: thiếu.
- Câu chưa đủ nghĩa: chú thích L06-4-07, «Sarsa chậm» (L06-4-07), «(d) Tại hai điểm dừng:» (L06-4-17).
- Tên chưa giải thích ở lần dùng đầu: «chuyển cũ» (L06-4-01), «$T$ co» (L06-4-09). «Bộ bốn» đọc được nhờ «bộ năm» của mạch 3.
- Không có mã nội bộ, huy hiệu số, «chúng ta» hay câu hỏi tu từ. Các nhãn trên trang đều nằm trong danh sách được phép. ✓

---

## Câu hỏi cho tác giả

- L06-4-02 định nghĩa hai cặp: hành vi/đích và theo/khác chính sách. Theo quyết định đã chốt, mỗi cặp đối lập tính là một phần tử mới, nên trang có hai phần tử, vượt luật «≤ 1 phần tử mới». Tách thành hai trang thì deck vượt trần trang. Tác giả có coi cặp theo/khác chính sách là hệ quả của cặp $b$/$\pi$, tức một phần tử, không? Không tính vào điểm.
- Khung khái niệm đòi «phi ví dụ», nhưng danh sách nhãn được phép không có «Phi ví dụ.». Phi ví dụ ở L06-4-03 vì vậy chỉ nhận ra qua nội dung. Tác giả có muốn thêm nhãn này không? Không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L06-4-01 nêu giới hạn bằng số và đích cần đạt; còn «chuyển cũ» và lý do giữ ε cố định phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: Q-learning kể lại được từng bước, có lý do, khớp listing và lượt chạy tay; còn không rút ra được vì sao «$T$ co» cho hội tụ, vai trò còn lại của $b$ (độ phủ), và quan hệ ε = 0 của Sarsa kỳ vọng. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự vòng rút gọn đúng và L06-4-03 đã có ví dụ $b\ne\pi$; còn L06-4-10 dùng 34/19 trước khi tính, câu (d) lặp đáp án đã có, và khẳng định chung ở L06-4-00 không có trang chứng minh. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L06-4-01, L06-4-04, L06-4-10, L06-4-11 mang ý chính và đọc được độc lập; còn quy trình ở điểm cắt (L06-4-08) và phép kiểm điểm bất động (L06-4-09) chỉ bằng chữ và công thức. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi mục tiêu đều có dòng thay số và ngoặc dưới ở L06-4-05 đã rõ; còn 5/2 và hai hệ số ½ ở L06-4-09, 34/19 ở L06-4-10 chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý giờ có dòng thay số trên xe đua và Sarsa kỳ vọng có cả trực giác lẫn dòng số; còn «co» chưa có nghĩa, chưa có dòng đối chiếu Sarsa, và «thu không ít hơn với mọi ε» chưa có lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của Q-LEARNING gắn với một tính chất (hành vi $b$ ↔ độ phủ, đích tham lam ↔ Bellman tối ưu, chọn sau cập nhật có lý do) và Sarsa kỳ vọng đã có dòng đổi; phần còn góp ý (bộ đếm $N(s)$ không dùng khi ε cố định) chỉ là tinh chỉnh. |
