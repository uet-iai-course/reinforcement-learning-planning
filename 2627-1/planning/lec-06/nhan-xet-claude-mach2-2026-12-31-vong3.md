# Nhận xét của Claude CLI (thay Codex): mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `92d36a1`; 22 trang (L06-2-00, L06-2-01, L06-2-02, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-07, L06-2-08, L06-2-09, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-16, L06-2-17, L06-2-18, L06-2-19, L06-2-20, L06-2-21).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Báo cáo mạch 2, bản sau chỉnh sửa lần hai: Điều khiển bằng Monte Carlo với chính sách ε-tham lam (L06-2-00 … L06-2-21)

## Kể lại như sinh viên

*Phần này chỉ dựa vào ảnh và chữ trên 22 trang, cùng những gì đã học ở mạch mở đầu (L06-1-05 … L06-1-11).*

### 1. Ý đồ của phần này

Mạch mở đầu để lại hai trở ngại:
- bảng $V$ phải có $p$ mới chọn được hành động (L06-1-07);
- nếu chỉ chọn ô lớn nhất thì tác tử kẹt ở $\pi_{\mathrm{ch}}$, giá trị 2, thấp hơn $\tfrac72$ (L06-1-09).

Phần này giải lần lượt từng trở ngại:
- Bảng theo cặp $Q$ cho phép chọn hành động mà không cần $p$ (L06-2-01, L06-2-02).
- Chính sách ε-tham lam bắt tác tử thử cả hành động chưa chọn (L06-2-03 … L06-2-06).
- Cải thiện ε-tham lam không làm giảm giá trị trong lớp ε-mềm. Khi biết mô hình, lặp kiểu này trên xe đua dừng ở $\tfrac{140}{67}$, còn dưới $\tfrac72$ (L06-2-07 … L06-2-09).
- Ghép các ý trên được điều khiển Monte Carlo: lấy trung bình lợi tức của từng cặp và đổi chính sách sau mỗi lượt (L06-2-10 … L06-2-15).
- Mạch kết bằng phần đánh giá: GLIE, điểm dừng khi ε cố định, chệch, chi phí. Câu cuối là giới hạn "mọi cập nhật chờ hết lượt" (L06-2-16 … L06-2-19).

Bản này đã có câu giới hạn ở cuối mạch, nên tôi kể được phần này đi từ đâu tới đâu. Chỉ còn một chỗ nhỏ: ở L06-2-03, số "2" là giá trị của chính sách nào thì phải nhớ lại từ L06-1-09.

### 2. Các phương pháp, thuật toán

**a) Cải thiện tham lam theo $q_\pi$ (L06-2-01).**
- *Ý tưởng:* đọc hàng $q_\pi(s,\cdot)$ và chọn ô lớn nhất, nên không cần $p$.
- *Vì sao đúng:* ô lớn nhất không nhỏ hơn trung bình theo $\pi$, mà trung bình đó là $v_\pi$.
- *Trên ví dụ:* từ $\pi_{\mathrm{deu}}$, một bước cải thiện cho $\pi_{\mathrm{ch}}$. Giá trị ở Mát tăng từ $\tfrac{24}{17}$ lên 2.

**b) Chính sách ε-tham lam (L06-2-04, L06-2-05).**
- *Ý tưởng:* chia đều phần ε cho mọi hành động, dồn phần $1-\varepsilon$ vào các ô lớn nhất.
- *Vì sao giải được:* mọi hành động có xác suất dương, nên ô nào cũng còn được thử.
- *Quan hệ với cái đã có:* ε = 0 là chính sách tham lam, ε = 1 là $\pi_{\mathrm{deu}}$.
- Hình ba khung cột cho phép kể lại đủ cả ví dụ lẫn phi ví dụ.

**c) Lặp chính sách ε-mềm (L06-2-09, nhắc lại bằng hình ở L06-2-18).**
- *Diễn biến:* tâm đi $\pi_{\mathrm{deu}}\to\pi_{\mathrm{ch}}\to\pi_1$ rồi dừng, $v(\text{Mát})=\tfrac{140}{67}$.
- *Chỗ hụt 1:* trang không nói các số này tính từ mô hình, như L06-2-01 đã nói. Tôi phải tự đoán tác tử "biết" $q$ bằng cách nào.
- *Chỗ hụt 2:* hàng "tối ưu" không nói đó là trường hợp ε = 0.

**d) Điều khiển Monte Carlo (L06-2-10 … L06-2-15).**
- *Ý tưởng:* thay $q_\pi$ đúng bằng trung bình lợi tức của từng cặp, rồi cải thiện ε-tham lam sau mỗi lượt.
- *Các bước bằng lời:*
  1. Đặt bảng và các bộ đếm về 0.
  2. Cho xe chạy một lượt; ở mỗi bước chọn ε-tham lam theo bảng hiện tại. Lượt quá ngân sách thì bỏ.
  3. Tính lợi tức tại mọi bước.
  4. Đi từ đầu lượt. Gặp cặp nào lần đầu trong lượt thì tăng bộ đếm của cặp đó và kéo ô về phía lợi tức một đoạn bằng nghịch đảo bộ đếm, tức là lấy trung bình.
  5. Lượt sau dùng bảng mới, nên chính sách cũng mới.
- *Vì sao giải được:* chọn hành động chỉ đọc bảng $Q$. Phần chọn đều giữ việc thăm dò. Bảng không đổi trong lượt, nên lợi tức lần ghé đầu có kỳ vọng $q_\pi$.
- *Khác trước:* Monte Carlo của Bài 05 ước lượng theo trạng thái và giữ chính sách cố định.
- *Lượt 2 (L06-2-14):* nay kể lại được. Tâm ở Mát lùi về chậm vì $Q$ mới là trung bình của một, hai lợi tức. Hình hai hàng ô cho thấy rõ chỗ này.
- *Chỗ hụt 1:* hàng nét đứt của hình ở L06-2-14 ghi $q_*$, còn câu dưới hình nói "chưa phải $q_\pi$". Tôi không biết $Q$ đáng lẽ phải gần số nào. **Không rút ra được từ trang chiếu** (L06-2-14).
- *Chỗ hụt 2:* listing gọi SINH-LƯỢT(L) mà không truyền $Q$, ε. Mối nối với CHỌN-ε-THAM-LAM chỉ nằm ở chú thích của dòng "lặp K lần" (L06-2-12).
- *Chỗ hụt 3:* trang ghi "Lượt quá ngân sách bị bỏ, có thể gây chệch". Chệch theo chiều nào, vì sao thì **không rút ra được từ trang chiếu** (L06-2-15).

**e) Lịch thăm dò GLIE (L06-2-16, L06-2-17).**
- *Ý tưởng:* giảm ε dần, nhưng đủ chậm để mọi cặp vẫn được thử vô hạn lần.
- Đồ thị ba lịch kèm ba thẻ kể lại được tốt: ½ cố định thì ε không về 0; $1/n$ đạt cả hai điều kiện; $1/n^2$ thì ε về 0.
- *Chỗ hụt:* thẻ $1/n^2$ ghi "kỳ vọng ≤ π²/12" mà không nói kỳ vọng của đại lượng nào. Hai thẻ kia ghi "số lần thử kia". Vì sao kỳ vọng hữu hạn thì không còn là GLIE: **không rút ra được từ trang chiếu** (L06-2-17).

**f) Điểm dừng khi ε cố định (L06-2-18).**
- Hình elip cho tôi kể được: ba bước cải thiện nằm trong lớp ε-mềm, dừng ở "tốt nhất" $\tfrac{140}{67}$, thiếu $\tfrac{189}{134}$ so với $\pi_*$.
- *Chỗ hụt 1:* vì sao "bảng ổn định" thì chính sách là ε-mềm tốt nhất, và "gộp phần chọn đều vào môi trường" làm gì. **Không rút ra được từ trang chiếu** (L06-2-18).
- *Chỗ hụt 2:* hình ghi "tâm π1" ở điểm tốt nhất và "π*: 7/2" ở ngoài lớp. Tôi không biết phần thiếu $\tfrac{189}{134}$ là do chọn sai hành động hay chỉ do còn thăm dò.

**g) Chệch, phương sai, chi phí (L06-2-19).**
- Nay kể lại được: có chệch vì ô trộn nhiều chính sách và vì bỏ lượt bị cắt; phương sai lớn ($\tfrac74$ rồi $-3$); thời gian $O(Tm)$ mỗi lượt.
- *Chỗ hụt:* "từ Nóng, lượt dài $4/\varepsilon$ bước" ứng với chính sách nào, và đó là độ dài trung bình hay chặn trên. **Không rút ra được từ trang chiếu** (L06-2-19). Phải đọc L06-3-01 mới biết đó là tâm $\pi_1$, trung bình.

### 3. Các công thức chính

| Trang | Công thức | Kể lại bằng lời | Còn thiếu |
|---|---|---|---|
| L06-2-01 | $\max_a q_\pi\ge\sum_a\pi q_\pi=v_\pi\Rightarrow v_{\pi'}\ge v_\pi$ | Ô lớn nhất không nhỏ hơn trung bình theo $\pi$; trung bình đó là $v_\pi$. | Đủ. |
| L06-2-04 | $\pi_\varepsilon=\tfrac{\varepsilon}{m}+(1-\varepsilon)\tfrac{\mathbf 1\{a\in\mathcal G\}}{\lvert\mathcal G\rvert}$ | (1) là sàn chọn đều, tổng ε; (2) là phần khai thác, chia đều trên tập tham lam. Ví dụ cho ¼ và ¾. | Đủ. |
| L06-2-06 | $\pi(a\mid s)\ge\varepsilon/m(s)$ | Mỗi hành động giữ ít nhất phần sàn. | Đủ. |
| L06-2-07 | $\sum_a\pi'q_\pi\ge v_\pi$; $v_{\pi'}\ge v_\pi$ | Vế trái là giá trị khi bước đầu theo $\pi'$, sau đó theo $\pi$. | Bất đẳng thức thứ hai chưa có dòng thay số trên trang, dù số $\tfrac{116}{57}\ge\tfrac{24}{17}$ đã có ở L06-2-09 và L06-2-18. |
| L06-2-08 | $w=\tfrac{\pi-\varepsilon/m}{1-\varepsilon}$; $v_\pi\le\sum\pi'q_\pi$ | $w$ là phần của $\pi$ nằm trên sàn, chuẩn hóa cho tổng bằng 1; trung bình theo $w$ không vượt cực đại. | Dòng "Lưu ý: $\pi_1$ cho $w(\mathrm{ch})<0$" chưa nói hệ quả: $\pi_1$ không ε-mềm, nên chứng minh không áp dụng được. Thiếu câu "ε = 0 cho lại định lý cải thiện chính sách". |
| L06-2-11 | $Q\leftarrow Q+\tfrac1N[G_t-Q]$ | (1) ước lượng cũ; (2) nghịch đảo số lần ghé, nên ô là trung bình; (3) lợi tức. Có dòng thay số. | Đủ. |
| L06-2-16 | $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ | Xác suất chọn tập tham lam tiến tới 1, $t$ đếm lần chọn. | Đủ. |
| L06-2-17 | $\prod_{n\ge n_0}(1-\tfrac1{2n})=0$ | Xác suất kể từ lần ghé $n_0$ không bao giờ thử lại hành động kia. | Phải tự suy ra $\tfrac1{2n}=\varepsilon_n/m$. |
| L06-2-19 | $O(Tm)$, $O(\lvert\mathcal S\rvert m)$, $4/\varepsilon$ | Mỗi bước đọc một hàng; bảng có một ô mỗi cặp. | $4/\varepsilon$ thiếu chính sách và chữ "trung bình". |

**Chỗ cần sửa trước hết:**
- L06-2-18: lý do của điểm dừng, và phần thiếu là do thăm dò.
- L06-2-14: hàng $q_*$ không khớp câu "chưa phải $q_\pi$".
- L06-2-19: $4/\varepsilon$ ứng với chính sách nào.
- L06-2-15: chiều của chệch khi bỏ lượt.
- L06-2-17: thẻ $1/n^2$.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | L06-2-19: dòng Chệch tự mâu thuẫn | **Đã sửa tốt** | "có — trộn chính sách; bỏ lượt cắt". Hai cột nay khớp nhau. |
| 2 | L06-2-14: giải thích tâm lùi | **Đã sửa tốt, còn một lỗi nhỏ** | Có câu "Tâm lùi về chậm vì $Q$ là trung bình của một, hai lợi tức, chưa phải $q_\pi$", cùng hình hai hàng ô. Đây là thay đổi có ích nhất của vòng này. Lỗi nhỏ: hàng đối chiếu ghi $q_*$ thay vì $q_\pi$ (điểm 3 dưới đây). |
| 3 | L06-2-18: nhãn "Lý do" không hợp lệ; lý do cụt | **Một phần** | Nhãn đã đổi thành "Ý tưởng chứng minh.", và có hình elip nối về các số của L06-2-09. Câu "Gộp phần chọn đều vào môi trường; π tối ưu ở môi trường mới" vẫn không kể lại được. |
| 4 | L06-2-18: "học phần không nêu định lý" → "chưa có định lý tổng quát" | **Chưa làm** | Cách nói hiện tại vẫn lệch ghi chú. |
| 5 | Đổi thứ tự L06-2-16 … L06-2-18 | **Chưa làm** | GLIE vẫn đến trước lý do cần nó. |
| 6 | L06-2-19: câu giới hạn mở mạch sau | **Đã làm, cần chỉnh** | "Giới hạn: mọi cập nhật chờ hết lượt; từ Nóng, lượt dài $4/\varepsilon$ bước." Còn thiếu chính sách và chữ "trung bình". "Giới hạn:" không nằm trong danh sách nhãn được phép. |
| 7 | L06-2-12: SINH-LƯỢT(Q, ε, L); bỏ "GLIE" ở Đầu vào; sửa L06-2-11 | **Một phần** | Đầu vào đã bỏ "GLIE" và thêm α. L06-2-11 đổi thành "Bảng Q giữ nguyên trong lượt". SINH-LƯỢT chưa đổi; tiêu đề vẫn ngắt "MC-ĐIỀU-/KHIỂN". |
| 8 | L06-2-02: câu có số; định nghĩa nêu "ước lượng $q_\pi$" | **Chưa làm** | |
| 9 | L06-2-07: quá trần âm tiết | **Chưa làm** | Tôi ước khoảng 48–50 âm tiết, trần 40. |
| 10 | L06-2-08: quan hệ ε = 0 với định lý cải thiện | **Chưa làm** | |
| 11 | L06-2-09: hàng "tối ưu" → "ε = 0"; nối với L06-2-07 | **Một phần** | Hình ở L06-2-18 nối lại ba số của L06-2-09. Hàng "tối ưu" và việc trỏ từ L06-2-07 chưa đổi. |
| 12 | L06-2-17: ví dụ có hại thật; số ký hiệu nội dòng | **Một phần** | Đã thay bằng đồ thị ba lịch và câu kết "Chỉ $1/n$ là GLIE". Thẻ $1/n^2$ còn cụt. |
| 13 | Liên hệ thực tế (DQN) cho ε-tham lam, GLIE | **Chưa làm** | |
| 14 | L06-2-15 "Lần ghé đầu xét theo cặp"; L06-2-16 chỉ số $t$ | **Một phần** | $t$ đã được giải nghĩa ("ở lần chọn thứ $t$"). L06-2-15 chưa đổi. |
| 15 | L06-2-03: định nghĩa thành câu; hình "kẹt và gỡ" | **Một phần** | Hai định nghĩa nay là câu đủ. Vẫn chưa có hình, và "Giá trị 2" chưa nói của chính sách nào. |
| Hình 1 | L06-2-14: hình tâm lùi | **Đã làm** | Tốt. Hàng đối chiếu cần đổi (điểm 3). |
| Hình 2 | L06-2-09: đồ thị bậc thang | **Thay bằng cách khác** | Hình elip ở L06-2-18 làm việc này. Chấp nhận được. |
| Hình 3 | L06-2-18: hình "môi trường mới" | **Chưa làm** | |
| Hình 4 | L06-2-17: đồ thị ba lịch | **Đã làm tốt** | Chưa có đường DQN. |
| Hình 5–7 | L06-2-13 dải lượt; L06-2-08 thanh xếp chồng; L06-2-03 | **Chưa làm** | L06-2-13 chỉ thêm tô vàng các ô. |

**Tóm lại:**
- Ba lỗi nội dung nặng nhất của vòng trước (dòng chệch, tâm lùi, giới hạn cuối mạch) đã được sửa, kèm ba hình mới đúng chỗ (L06-2-14, -17, -18).
- Còn lại: thứ tự phần đánh giá, cách nói về GLIE (lệch ghi chú), lý do ở L06-2-18, quan hệ ε = 0 của mệnh đề, và liên hệ thực tế.

---

## Kiểm trình tự mười bước (NT-RL-14)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L06-1-05 | Đúng chỗ. |
| 2. Ví dụ | L06-1-06 | Mạch 2 dùng lại xe đua, γ = ½, hai lượt, xuyên suốt. Đúng TB25. |
| 3. Ứng dụng có nguồn | L06-1-10 | Có ở mạch 1, nhưng mạch 2 không nối lại lần nào. Khung khái niệm của ε-tham lam và GLIE thiếu bước "liên hệ thực tế". |
| 4. Tính chất | L06-2-01 … L06-2-09 | Đủ ba ý: cần $q$, phải thăm dò, cải thiện trong lớp ε-mềm. L06-2-03 gần như lặp L06-1-09 mà không có hình. |
| 5. Ý tưởng kèm cập nhật tính tay | L06-2-10, L06-2-11 | Có, kèm hình vòng lặp và dòng thay số. |
| 6. Listing | L06-2-12 | Có, chia hàm con. Dòng lịch ε dùng một khái niệm chỉ có ý nghĩa ở bước 9, nhưng nay đã trung tính, không còn chữ "GLIE". |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | Có fragment. Tôi đã tính lại: $-\tfrac58$, $-10$, ¼, ¾ đều đúng. |
| 8. Cài đặt | L06-2-15 | Đúng loại nội dung, nhưng ba gạch đầu dòng còn cụt. |
| 9. Đánh giá | L06-2-16 … L06-2-19 | Đủ thành phần. **Lệch:** NT-RL-14 đặt "điểm bất động" trước "điều kiện hội tụ", còn ở đây GLIE (L06-2-16, -17) đứng trước điểm dừng với ε cố định (L06-2-18). |
| 10. Câu hỏi, bài tập | L06-2-20, L06-2-21 | Đúng luật. Câu hỏi ít sức phân loại, vì hình ở L06-2-14 đã ghi "tâm" ở ô chậm. |

Tôi đã kiểm lại các số ở L06-2-09 bằng phương trình Bellman cho tâm $\pi_{\mathrm{ch}}$ và tâm $\pi_1$ với ε = ½: $\tfrac{116}{57}$, $\tfrac{115}{57}$, $\tfrac{119}{57}$, $\tfrac{140}{67}$ đều đúng. Độ dài trung bình $4/\varepsilon$ từ Nóng dưới tâm $\pi_1$ cũng đúng. Số $\tfrac{189}{134}=\tfrac72-\tfrac{140}{67}$ đúng.

---

## Điểm trừ và cách sửa

### A. Lỗi nội dung, cần sửa trước

**1. L06-2-18, cách nói về GLIE (Cân bằng trực giác–chứng minh; giả thiết phải đúng như ghi chú).**
- "Với GLIE, học phần không nêu định lý." dễ bị hiểu là định lý có nhưng học phần bỏ qua. Ghi chú nói điều khiển Monte Carlo dưới GLIE **không có định lý tổng quát**.
- Sửa thành: "Với GLIE: chưa có định lý hội tụ tổng quát, vì mỗi ô gộp lợi tức của nhiều chính sách." Câu này thêm khoảng 8 âm tiết, xem cách bù ở điểm 2.

**2. L06-2-18, lý do của điểm dừng (Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh).** Trang có hình nên trần 40, và hiện đã gần trần. Đề xuất:
- *Nhận xét* viết thành câu đủ: "ε cố định, bảng ổn định thì π ε-tham lam theo chính $q_\pi$ của nó: π là ε-mềm tốt nhất."
- *Ý tưởng chứng minh* do một hình nhỏ đặt cạnh elip mang, thay cho câu cụt.
  - Hình: nút Mát, tác tử "chọn nhanh", đi vào hộp "môi trường mới".
  - Từ hộp ra hai nhánh: "làm nhanh ¾" và "làm chậm ¼".
  - Chữ còn lại: "Trong môi trường mới, π tham lam theo $q$ của chính nó, nên tối ưu."
- *Nhãn đường đứt* đổi "thiếu 189/134" thành "thiếu 189/134, do thăm dò". Ở ε = ½, tâm $\pi_1$ trùng $\pi_*$, nên tắt thăm dò là được $\pi_*$. Ý này chuẩn bị cho mạch 4: với ε nhỏ thì Sarsa và Q-learning cùng chọn.
- Đo lại bằng `deck_lint`. Nếu quá trần, chuyển câu GLIE ở điểm 1 sang L06-2-17. Trang đó tiêu đề "So sánh …", trần 80, hiện khoảng 50 âm tiết.

**3. L06-2-14, hàng đối chiếu trong hình (Liên kết ví dụ–toán).**
- Câu dưới hình nói "chưa phải $q_\pi$", nhưng hàng nét đứt ghi $q_*(\text{Mát},\cdot)=(\tfrac{11}4;\tfrac72)$.
- Chính sách sinh lượt 2 là ε-tham lam tâm $\pi_1$, ε = ½. Hàng đúng để đối chiếu là $q_\pi(\text{Mát},\cdot)=(\tfrac{137}{67};\tfrac{141}{67})\approx(2{,}04;\,2{,}10)$, lấy từ L06-2-09. Nhãn: "$q_\pi$ của tâm $\pi_1$, tính từ mô hình: nhanh lớn hơn".
- Lợi ích kép:
  - khớp với câu dưới hình;
  - cho thấy hai ô thật chỉ cách nhau $\tfrac4{67}$, trong khi một lợi tức $-3$ kéo ô nhanh xuống $\tfrac{19}8$. Đó chính là "phương sai lớn" của L06-2-19, nay thấy được bằng số.

**4. L06-2-19, câu giới hạn (Ý đồ của mạch; Liên kết ví dụ–toán; Văn phong).**
- Viết thành câu, bỏ nhãn "Giới hạn:" vì không nằm trong danh sách được phép: "Mọi cập nhật phải chờ hết lượt: với tâm $\pi_1$, lượt từ Nóng dài trung bình $4/\varepsilon$ bước."
- Ô Vì sao của dòng Phương sai: "(Mát, nhanh): $\tfrac74$ rồi $-3$".
- Hai thay đổi thêm khoảng 6 âm tiết; cần đo lại. Nếu quá trần, bỏ tiếng "mọi".

### B. Mạch dẫn dắt

**5. Thứ tự phần đánh giá (lệch NT-RL-14 bước 9), không thêm trang.** Thứ tự đề xuất:
1. L06-2-15, Cài đặt.
2. L06-2-18, Hội tụ với ε cố định, sửa theo điểm 1–2. Trang trả lời câu hỏi tự nhiên sau khi cài: ε cố định thì dừng ở đâu.
3. L06-2-16, GLIE. Nay có lý do ngay trước: dừng dưới $v_*$, muốn tới $\pi_*$ thì ε phải về 0 mà vẫn thử.
4. L06-2-17, ba lịch.
5. L06-2-19, chệch và chi phí.

Không đổi thứ tự thì chỗ chuyển L06-2-15 → L06-2-16 vẫn thiếu lý do. Thêm câu dẫn vào L06-2-16 sẽ làm trang vượt trần 40, vì riêng tên tiếng Anh đã khoảng 13 âm tiết.

**6. L06-2-03 (Mạch dẫn dắt; Trực quan hóa).** Trang này lặp kết luận của L06-1-09 bằng chữ.
- Đổi "Giá trị 2" thành "Giá trị của $\pi_{\mathrm{ch}}$ ở Mát là $2<\tfrac72$".
- Thêm hình nhỏ: lấy khung cuối của L06-1-09 (ô nhanh mờ, "không thử"), thêm một mũi tên vàng "thăm dò: thử nhanh". Hình này nối thẳng sang định nghĩa ε-tham lam ở trang sau.

### C. Cân bằng và quan hệ tổng quát–riêng

**7. L06-2-08, thiếu quan hệ ε = 0 (yêu cầu tổng quát–riêng).** Trang "Ý tưởng chứng minh", không hình, trần 50, hiện khoảng 45 âm tiết.
- Bỏ cụm "Phần chọn đều giữ nguyên;" ở dòng 2, vì gạch dưới trong công thức đã cho thấy điều đó.
- Dòng 3 thành: "Định lý cải thiện chính sách cho $v_{\pi'}\ge v_\pi$; với ε = 0, mệnh đề chính là định lý đó."
- Lưu ý thành câu đủ: "$\pi_1$ cho $w(\mathrm{ch})=-\tfrac12<0$: không ε-mềm, chứng minh không áp dụng."
- Ước khoảng 50 âm tiết; cần đo lại.

**8. L06-2-07, mật độ và dòng thay số thứ hai.**
- Trang khoảng 48–50 âm tiết, trần 40. Sửa:
  - bỏ "với mọi $s$," ở Kết luận;
  - rút ví dụ thành "Ví dụ. $\pi'$ tâm $\pi_{\mathrm{ch}}$, ε = ½:".
- Trong khối `aligned` của ví dụ, thêm dòng thứ ba $v_{\pi'}(\mathrm M)=\tfrac{116}{57}\ge\tfrac{24}{17}$. Vẫn là hai công thức hiển thị, và bất đẳng thức thứ hai có số.

**9. L06-2-09.**
- Nhãn hàng "tối ưu" đổi thành "ε = 0". Đây là quan hệ tổng quát–riêng, gần như không tốn chữ.
- Dòng Ký hiệu thêm "số tính từ mô hình", cho khớp L06-2-01.

### D. Từ lý thuyết đến thuật toán

**10. L06-2-12.**
- Đổi thành SINH-LƯỢT(Q, ε, L), và chuyển chú thích "▷ mỗi bước gọi CHỌN-ε-THAM-LAM" xuống dòng đó. Số dòng không đổi.
- Dòng "ε ← ε_{N(s)}(s)" nên có chú thích "▷ điều kiện của lịch: phần đánh giá".
- Rút tiêu đề cho vừa một dòng, ví dụ "Điều khiển Monte Carlo (MC-ĐIỀU-KHIỂN)".

**11. L06-2-11.** Câu "Bảng $Q$ giữ nguyên trong lượt" đúng, nhưng chưa đủ. Với lịch theo $N(s)$, chính sách đổi ngay trong lượt dù bảng không đổi. Kỳ vọng $q_\pi$ cần cả chính sách cố định. Sửa thành: "Với ε cố định, bảng và chính sách giữ nguyên trong lượt, nên …"

### E. Liên kết ví dụ–toán, chi tiết

**12. L06-2-17.**
- Thẻ $1/n^2$ ghi theo cùng mẫu hai thẻ kia: "số lần thử kia: hữu hạn (kỳ vọng ≤ π²/12)".
- Dòng Giả thiết thêm "$\varepsilon_n/m=\tfrac1{2n}$", để thừa số trong tích có nghĩa. Có thể đổi chỗ cho "$m=2$" để giữ số ký hiệu nội dòng.

**13. L06-2-15** (trần 40). Ưu tiên gạch thứ ba, vì nó cấp lý do cho dòng chệch ở L06-2-19:
- "Bỏ lượt quá ngân sách thì chỉ giữ lượt rơi vào Quá nhiệt: $Q$ chệch xuống." Trên xe đua, chỉ Quá nhiệt kết thúc lượt, nên lượt dài là lượt an toàn bị bỏ.
- "Lần ghé đầu xét theo cặp: lượt 2 ghé Mát hai lần, cả hai cặp đều cập nhật."
- Gạch đầu nên nói hệ quả: lấy ô đầu thì lệch sẵn về chậm, đúng hướng bị kẹt.

Nếu vượt trần, giữ hai gạch sau.

**14. L06-2-02.**
- Định nghĩa thêm "…, ước lượng $q_\pi(s,a)$".
- Câu kết đổi thành câu có số: "Ở Nóng, $V$ chỉ có một số; $Q$ tách thành $-\tfrac12$ (chậm) và $-10$ (nhanh)."

### F. Khung khái niệm: liên hệ thực tế

**15. L06-2-17.** Thêm một dòng: "DQN trên Atari: ε giảm từ 1 về 0,1 rồi giữ nguyên, nên không GLIE."
- Dòng này vừa là phi ví dụ thực tế của GLIE (vi phạm đúng điều kiện "tham lam trong giới hạn"), vừa là liên hệ thực tế cho ε-tham lam.
- Nguồn đã có ở L06-1-10 và trang Tài liệu tham khảo (Mnih và cộng sự, 2015). Tác giả nên đối chiếu lại số liệu.
- Trang "So sánh …" có trần 80 nên còn chỗ.

### G. Câu hỏi nhanh

**16. L06-2-20.** Đáp án đã lộ ở hình L06-2-14, nơi ô chậm ghi "tâm". Đề xuất một câu kiểm thêm dòng $N(s)$ của listing và lịch thăm dò:
- Đề: "Lượt 3, lịch ε = 1/N(s); sau hai lượt Mát đã được chọn 4 lần, $Q(\mathrm M,\cdot)=(-\tfrac12;-\tfrac58)$. Xác suất lái nhanh?"
- Đáp án: $\tfrac1{10}$.
- Phương án nhiễu:
  - ¼: quên lịch;
  - $\tfrac15$: quên chia cho $m$;
  - $\tfrac9{10}$: giữ tâm cũ.

---

## Đề xuất trình bày trực quan hơn (bài đang ở trần 72 trang; mọi đề xuất thay tại chỗ)

Xếp theo mức có ích cho việc kể lại:

1. **L06-2-18, hình nhỏ "môi trường mới"** đặt cạnh elip (điểm 2). Nút Mát; mũi tên "tác tử chọn nhanh" vào hộp nét đứt "môi trường mới"; từ hộp ra hai nhánh "nhanh ¾" (đậm) và "chậm ¼" (mảnh). Chú thích: "ε-mềm ở môi trường cũ = mọi chính sách ở môi trường mới".
2. **L06-2-14, đổi hàng đối chiếu** từ $q_*$ sang $q_\pi$ của tâm $\pi_1$: $\tfrac{137}{67}$, $\tfrac{141}{67}$, kèm mũi tên nhỏ "cách nhau 4/67" (điểm 3).
3. **L06-2-03, hình kẹt và gỡ** (điểm 6).
4. **L06-2-08, thanh xếp chồng** cùng kiểu với L06-2-05. Ở Mát, so $\pi_{\mathrm{deu}}$ với $\pi'$: sàn ¼ như nhau; phần ½ còn lại chia đều ở $\pi_{\mathrm{deu}}$, dồn vào chậm ở $\pi'$. Chú thích số: $\tfrac{48}{34}\le\tfrac{53}{34}$.
5. **L06-2-13, dải lượt 1** cùng kiểu với L06-3-01, thay cho câu "lợi tức là (…)".
   - Bốn chuyển, phần thưởng 2, 1, 2, −10.
   - Mũi tên ngược từ phải sang trái tính lợi tức: −10 → −3 → −½ → $\tfrac74$.
   - Cặp (Mát, nhanh) ở $t=2$ viền đứt.
   - Thêm cột $\pi_\varepsilon=\tfrac12$ cho khớp L06-2-14.
6. **L06-2-17, đường DQN** trên đồ thị: giảm rồi nằm ngang ở 0,1, nhãn "không GLIE" (điểm 15).

---

## Ngoài phạm vi chấm (để tác giả sửa đồng bộ)

- L06-3-10 ghi "Chệch so với $q_\pi$: không: π cố định, giữ mọi lượt", nay mâu thuẫn với L06-2-19 ("có"). Nên ghi "có: trộn chính sách; bỏ lượt cắt", hoặc nói rõ đó là trường hợp π cố định.
- Cụm "không nêu định lý" còn ở L06-3-10, L06-4-12, L06-5-03. Nên đổi thành "chưa có định lý tổng quát".

---

## Câu hỏi cho tác giả

*Không tính vào điểm, vì muốn sửa trọn thì phải đụng luật cố định.*

1. Khung khái niệm đòi "liên hệ thực tế" cho từng khái niệm mới: thăm dò và khai thác, bảng $Q$, ε-tham lam, ε-mềm, GLIE. Với trần 40 âm tiết mỗi trang và bài đã ở trần 72 trang, không thể đặt một dòng liên hệ ở mỗi trang định nghĩa. Tác giả có chấp nhận một dòng DQN chung ở L06-2-17 cho cả ε-tham lam và GLIE (điểm 15) không?
2. Trang listing L06-2-12 đưa vào cùng lúc $N(s)$, $\mathcal V$ và lịch ε, vượt "≤ 1 phần tử mới mỗi trang". Trang "Thuật toán." có được miễn luật này không? Câu này đã hỏi ở vòng trước, chưa thấy trả lời.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được vấn đề, lý do và điểm đến, nay có câu giới hạn ở L06-2-19; còn phải đoán chính sách ứng với $4/\varepsilon$ và giá trị "2" ở L06-2-03. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước và chỗ tâm lùi ở L06-2-14 đã kể được bằng lời; lý do của điểm dừng ở L06-2-18 và mối nối SINH-LƯỢT–CHỌN-ε-THAM-LAM ở L06-2-12 chưa rút ra được từ trang. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước; phần đánh giá vẫn đặt GLIE trước điểm dừng với ε cố định (lệch NT-RL-14), nên chỗ chuyển L06-2-15 → L06-2-16 thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: ba hình mới ở L06-2-14, -17, -18 mang ý chính; L06-2-03, L06-2-08 và ý tưởng chứng minh ở L06-2-18 vẫn chỉ là chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số xe đua; hàng $q_*$ lệch với câu "$q_\pi$" ở L06-2-14, thẻ $1/n^2$ và hệ số $\tfrac1{2n}$ ở L06-2-17 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mệnh đề ε-mềm có ví dụ và ý tưởng chứng minh, dòng chệch đã đúng; điểm dừng với ε cố định có trực giác bằng hình nhưng ý tưởng chứng minh còn cụt, và câu về GLIE lệch ghi chú. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: bảng theo cặp, chọn ε-tham lam và trung bình lần ghé đầu đều gắn với tính chất đã nêu; dòng lịch ε ở L06-2-12 vẫn trỏ tới phần đánh giá chưa học, và SINH-LƯỢT chưa cho thấy nó dùng ε-tham lam. |
