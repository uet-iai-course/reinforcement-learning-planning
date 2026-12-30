# Nhận xét của Codex: mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `e62db46`; 18 trang (L06-4-00, L06-4-01, L06-4-02, L06-4-03, L06-4-04, L06-4-05, L06-4-06, L06-4-07, L06-4-08, L06-4-09, L06-4-10, L06-4-11, L06-4-12, L06-4-13, L06-4-14, L06-4-15, L06-4-16, L06-4-17).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét bản sau chỉnh sửa — Mạch 4. Q-learning: học khác chính sách

Phạm vi chấm là **18 trang L06-4-00 đến L06-4-17**. Tôi lấy ảnh đính kèm làm chuẩn, đối chiếu công thức và thứ tự hiện dần trong `mach.md`, dùng `cac-mach-khac.md` để xác định kiến thức sinh viên đã có. [Bản trên website](https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/4) hiện còn khác bản đính kèm về cấu trúc và ví dụ, nên không dùng để thay thế bản được chấm.

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, Sarsa học giá trị của chính sách đang thăm dò. Với xác suất thăm dò cố định bằng \(2/3\), sau khi học rồi tắt thăm dò, xe chọn chạy chậm ở Mát và chỉ thu được 2, trong khi có thể thu được \(7/2\).

Mạch này tìm cách học giá trị tối ưu ngay cả khi vẫn thăm dò hoặc khi dùng dữ liệu do chính sách khác sinh ra. Cách làm là tách chính sách sinh dữ liệu khỏi chính sách đích, thay cách đọc bảng ở trạng thái kế tiếp, rồi kiểm tra xem sự thay đổi đó ảnh hưởng thế nào đến kết quả khi học và sau khi học.

**Chỗ chưa kể trọn vẹn:** Vì sao dữ liệu của một chính sách khác vẫn cung cấp đúng thông tin mà Q-learning cần cho từng cặp trạng thái–hành động, **không rút ra được từ trang chiếu** (L06-4-01, L06-4-03, L06-4-05). Em mới thấy công thức không dùng hành động kế tiếp của chính sách ấy.

### 2. Các phương pháp và thuật toán

#### Điều khiển Monte Carlo

**Ý tưởng:** Dùng lợi tức thực sự thu được sau mỗi lần thử một hành động để ước lượng giá trị của hành động đó.

Theo kiến thức từ mạch 2 và bảng L06-4-12, em làm như sau.

1. Khởi tạo bảng giá trị và bộ đếm.
2. Chọn hành động có thăm dò theo bảng hiện tại, chạy đến hết lượt.
3. Tính lợi tức từ từng thời điểm đến cuối lượt.
4. Với lần ghé đầu tiên của mỗi cặp trạng thái–hành động, cập nhật giá trị bằng lợi tức tương ứng.
5. Dùng bảng đã sửa để chọn hành động trong lượt tiếp theo.

Mỗi cặp có một giá trị riêng nên em có thể so sánh các hành động mà không cần biết mô hình. Điểm hạn chế là phải chờ hết lượt và bảng thu thập lợi tức của chính sách đang thăm dò.

#### Sarsa

**Ý tưởng:** Sau mỗi chuyển, dùng giá trị của hành động thực sự được chọn tiếp theo để ước lượng phần lợi tức còn lại.

1. Chọn một hành động có thăm dò.
2. Thực hiện hành động, nhận thưởng và quan sát trạng thái mới.
3. Nếu chưa kết thúc, chọn trước hành động sẽ dùng ở trạng thái mới.
4. Lấy thưởng vừa nhận cộng với phần giá trị tương lai đã chiết khấu của hành động vừa chọn.
5. Kéo giá trị của cặp vừa thực hiện về phía kết quả đó.
6. Thực hiện hành động đã chọn trước và lặp lại.

Sarsa học được ngay sau từng chuyển, kể cả khi lượt rất dài. Vì phần tương lai được đọc theo hành động mà chính sách đang chạy chọn, nó tính đến cả những lần xe sẽ tiếp tục thăm dò và có thể bị phạt.

Ở Mát, khi thăm dò nhiều, chạy nhanh có thể dẫn tới Nóng rồi mắc lỗi chạy nhanh lần nữa. Vì vậy Sarsa có thể ưu tiên chạy chậm.

#### Q-learning

**Ý tưởng:** Vẫn thử các hành động để lấy dữ liệu, nhưng khi ước lượng phần tương lai thì đọc giá trị lớn nhất ở trạng thái kế tiếp.

Từ L06-4-04 đến L06-4-08, em có thể kể lại cách chạy như sau.

1. Khởi tạo bảng và bộ đếm, bắt đầu một lượt.
2. Chọn hành động theo chính sách có thăm dò.
3. Thực hiện hành động, nhận thưởng và trạng thái kế tiếp.
4. Nếu đã kết thúc, dùng chính phần thưởng làm mục tiêu.
5. Nếu chưa kết thúc, tìm ô lớn nhất trong hàng của trạng thái mới, chiết khấu giá trị đó rồi cộng với thưởng.
6. Sửa ô của cặp vừa thực hiện một phần khoảng cách tới mục tiêu.
7. Nếu đã hết ngân sách của lượt thì dừng lượt. Nếu còn tiếp tục thì chọn hành động theo bảng vừa sửa.
8. Học xong, tắt thăm dò và chọn hành động có giá trị lớn nhất.

Điểm khác Sarsa là em không cần biết xe sẽ thực sự chọn hành động nào ở bước tiếp theo để tính mục tiêu. Do đó, một mẫu gồm trạng thái, hành động, thưởng và trạng thái mới đã đủ cho một lần cập nhật.

Em hiểu lý do cách này hướng tới giá trị tối ưu. Phương trình Bellman tối ưu cũng lấy hành động có giá trị lớn nhất ở trạng thái tiếp theo. Khi bảng đã đúng, trung bình của mục tiêu sẽ trả lại giá trị đúng. Nếu mọi cặp đều được cập nhật đủ nhiều và bước học thỏa điều kiện đã học, bảng hội tụ về giá trị tối ưu.

Tuy nhiên, còn hai chỗ em phải nhờ giảng viên nối ý.

- Vì sao lấy cực đại thì **có thể** chọn hành động sau cập nhật, và liệu **bắt buộc** phải chọn sau cập nhật, **không rút ra được từ trang chiếu** (L06-4-06, L06-4-08).
- Vì sao việc thu hẹp khoảng cách giữa hai bảng trong phép biến đổi Bellman lại áp dụng được khi mỗi lần chỉ sửa một ô bằng một mẫu có nhiễu, **không rút ra được từ trang chiếu** (L06-4-09). Em biết hai điều kiện hội tụ, nhưng chưa thấy chúng tham gia thế nào vào lập luận này.

#### Sarsa kỳ vọng

**Ý tưởng:** Thay việc rút một hành động kế tiếp để đọc một ô bằng việc lấy trung bình các ô theo xác suất chọn của chính sách đích.

Theo L06-4-11, em làm như sau.

1. Nhận thưởng và quan sát trạng thái mới như Q-learning.
2. Xác định xác suất mà chính sách đích gán cho từng hành động ở trạng thái đó.
3. Nhân từng giá trị hành động với xác suất tương ứng rồi cộng lại.
4. Chiết khấu kết quả, cộng với thưởng và sửa ô vừa thực hiện.
5. Nếu trạng thái mới là trạng thái kết thúc thì vẫn chỉ dùng thưởng.

So với Sarsa, cách này bỏ được nhiễu do rút ngẫu nhiên một hành động kế tiếp. Nếu chính sách đích hoàn toàn tham lam thì kết quả trở thành mục tiêu Q-learning.

Còn hai điều **không rút ra được từ trang chiếu** (L06-4-11).

- Bảng dùng ở hình là bảng chung được giữ cố định để so sánh ba mục tiêu hay bảng do chính Sarsa kỳ vọng học từ đầu lượt.
- Trong ví dụ này, chính sách đích của Sarsa kỳ vọng có trùng với chính sách hành vi hay không, và điều đó ảnh hưởng thế nào đến điểm dừng.

### 3. Các công thức chính

#### Giá trị của hành động và giá trị khi thực hiện chính sách — L06-4-01

Em đọc được hai cặp giá trị ở Mát.

- Với Sarsa tại điểm dừng, thử chậm rồi tiếp tục theo chính sách đang thăm dò cho \(33/17\), còn thử nhanh cho \(30/17\).
- Với giá trị tối ưu, thử chậm cho \(11/4\), thử nhanh cho \(7/2\).

Cặp đầu khiến xe ưu tiên chậm, cặp sau khiến xe ưu tiên nhanh. Khi tắt thăm dò và luôn chạy chậm từ Mát, giá trị là 2 như đã tính ở L06-1-09.

Em phân biệt được giá trị của **một hành động đầu tiên rồi tiếp tục thăm dò** với giá trị của **chính sách sau khi tắt thăm dò**, nhưng phải nhớ lại mạch trước để giải thích vì sao \(33/17\) trở thành 2.

#### Chính sách hành vi và chính sách đích — L06-4-02, L06-4-03

\(b\) quyết định hành động nào được thực hiện để sinh dữ liệu. \(\pi\) là chính sách mà việc tính mục tiêu hướng tới.

Nếu hai chính sách trùng nhau thì đây là học theo chính sách. Q-learning cho phép hành vi vẫn thăm dò trong khi đích tham lam.

Em nhớ từ L06-2-01 rằng chính sách chọn đều có giá trị ở Mát bằng \(24/17\), còn chính sách tối ưu có giá trị \(7/2\).

Tuy nhiên, phép tính cụ thể nào trên các lượt chọn đều đã cho \(24/17\), **không rút ra được từ trang chiếu** L06-4-03. Câu hiện tại khiến em chưa biết vấn đề nằm ở bản thân dữ liệu hay ở cách lấy trung bình lợi tức của dữ liệu đó.

#### Phương trình Bellman tối ưu — L06-4-04

\[
q_*(s,a)=
\mathbb E\!\left[
R_{t+1}+\gamma\max_{a'}q_*(S_{t+1},a')
\mid S_t=s,A_t=a
\right].
\]

Em hiểu các thành phần như sau.

- Cặp ở vế trái là tình huống và hành động đang được đánh giá.
- Phần thưởng là kết quả trực tiếp của hành động đó.
- Trạng thái kế tiếp có thể khác nhau giữa các lần thử.
- Phép cực đại chọn giá trị tốt nhất có thể đạt được từ trạng thái vừa tới.
- Hệ số chiết khấu giảm trọng số của phần tương lai.
- Kỳ vọng lấy trung bình trên các kết quả có thể xảy ra khi thử cùng cặp.

Vì không biết mô hình, em lấy một chuyển quan sát được thay cho phép tính kỳ vọng và dùng bảng hiện tại thay cho giá trị tối ưu chưa biết. Hai nhãn trên hình giúp em hiểu đúng hai sự thay thế này.

#### Mục tiêu và cập nhật Q-learning — L06-4-05

\[
Y_t=R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a').
\]

Ở lượt 1, thời điểm \(t=2\), xe nhận 2 và tới Nóng. Hàng Nóng có hai giá trị \(3/4\) và 0. Dù hành vi chọn nhanh, mục tiêu vẫn đọc \(3/4\).

\[
Y_2=2+\frac12\cdot\frac34=\frac{19}{8}.
\]

Ô đang sửa là ô Mát, nhanh. Giá trị cũ bằng 1. Hiệu giữa mục tiêu và giá trị cũ cho biết cần sửa bao nhiêu nếu đi hết khoảng cách. Bước học bằng một nửa nên chỉ đi nửa khoảng cách ấy.

\[
Q(\mathrm M,\mathrm{nh})
\leftarrow1+\frac12\left(\frac{19}{8}-1\right)
=\frac{27}{16}.
\]

Em phân biệt được hai số \(1/2\). Một số chiết khấu tương lai, số kia quy định mức thay đổi của ô hiện tại.

#### Hai lượt chạy tay — L06-4-07, L06-4-13

Em nhận ra ba tình huống khác nhau.

- **Lượt 1, \(t=2\).** Hai bảng còn giống nhau nhưng hai thuật toán đọc hai ô khác nhau. Sarsa được 2, Q-learning được \(19/8\).
- **Lượt 2, \(t=0\).** Hai thuật toán cùng hướng tới hành động nhanh ở Mát nhưng giá trị trong hai bảng đã khác nhau. Vì thế mục tiêu là \(7/4\) và \(59/32\).
- **Lượt 2, \(t=1\).** Sarsa đọc ô nhanh đã bị phạt nên mục tiêu là \(-1/2\). Q-learning vẫn đọc ô chậm và được \(19/8\).

Khi tới Quá nhiệt, cả hai cùng dùng \(-10\).

Sau hai lượt, Q-learning ưu tiên nhanh ở Mát, Sarsa ưu tiên chậm. Đây là kết quả trên một lượng dữ liệu nhỏ. Với mức thăm dò bằng \(1/2\), em đã biết từ L06-3-09 rằng Sarsa tại điểm dừng cũng ưu tiên nhanh.

#### Điểm bất động và hội tụ — L06-4-09

Em hiểu ba điều kiện quan trọng.

- Môi trường hữu hạn và có chiết khấu.
- Mọi cặp trạng thái–hành động phải được cập nhật vô hạn lần.
- Bước học của từng cặp phải vừa đủ để quên giá trị ban đầu, vừa giảm được ảnh hưởng của nhiễu, như L06-3-07 đã giải thích.

Trong phép kiểm trên xe đua,

\[
2+\frac12\left(\frac12\cdot\frac72+
                 \frac12\cdot\frac52\right)=\frac72,
\]

2 là thưởng khi chạy nhanh ở Mát. Số \(1/2\) ngoài ngoặc là chiết khấu. Hai số \(1/2\) trong ngoặc là xác suất sang Mát hoặc Nóng. Hai giá trị \(7/2\) và \(5/2\) là giá trị tối ưu của hai trạng thái đó.

Kết quả bằng đúng giá trị tối ưu của cặp vừa kiểm tra.

Với Sarsa, em thấy phải lấy trung bình các hành động mà chính sách còn thăm dò có thể chọn.

- Ở Mát, trung bình là \(13/4\).
- Ở Nóng, trung bình là \(-5/3\), do vẫn có khả năng chạy nhanh và mất 10.
- Thay hai số ấy vào, mục tiêu trung bình chỉ là \(115/48\), khác \(7/2\).

Vậy nếu đưa bảng tối ưu cho Sarsa với mức thăm dò này, trung bình cập nhật vẫn muốn thay đổi bảng.

Hai chi tiết **không rút ra được từ trang chiếu** L06-4-09 là cách tính ban đầu ra \(5/2\) và ý nghĩa chính xác của ký hiệu mới \(T_*^Q\). Em biết số \(5/2\) đại diện cho đại lượng nào nhờ ngoặc dưới, nhưng chưa thấy đường tính.

#### Giá trị của hành vi khi học — L06-4-10, L06-4-16, L06-4-17

Em hiểu hệ phương trình bằng cách đọc từng nhánh của xe đua.

- Tại Mát, chính sách hành vi của Q-learning chọn chậm với xác suất \(1/3\) và nhanh với xác suất \(2/3\).
- Nếu chậm, xe nhận 1 rồi ở lại Mát.
- Nếu nhanh, xe nhận 2 rồi có thể ở Mát hoặc Nóng.
- Tại Nóng, xe chọn chậm với xác suất \(2/3\), còn xác suất \(1/3\) là chạy nhanh và mất 10.
- Hệ số \(1/4\) xuất hiện khi vừa có chiết khấu một nửa vừa có xác suất chuyển một nửa.

Giải hai phương trình cho giá trị ở Mát bằng \(34/19\). Đổi chỗ hai xác suất chọn hành động ở Mát thì được hành vi của Sarsa, có giá trị \(32/17\).

Như vậy, với mức thăm dò \(2/3\), Sarsa có hành vi tốt hơn khi còn thăm dò. Khi tắt thăm dò, Q-learning lại cho chính sách có giá trị cao hơn. Với mức thăm dò \(1/2\), hai hành vi cùng tâm và cùng thu \(140/67\).

#### Sarsa kỳ vọng — L06-4-11

\[
Y_t=R_{t+1}+
\gamma\sum_{a'}\pi(a'\mid S_{t+1})Q(S_{t+1},a').
\]

Mỗi xác suất là trọng số của một ô trong hàng kế tiếp. Nhân rồi cộng các ô cho giá trị trung bình theo chính sách đích.

Ở Nóng, với mức thăm dò \(1/2\), ô chậm có trọng số \(3/4\), ô nhanh có trọng số \(1/4\). Do đó,

\[
\frac34\cdot\frac34+\frac14\cdot0=\frac9{16}.
\]

Mục tiêu là \(73/32\), và ô Mát, nhanh từ 1 được sửa thành \(105/64\).

Em thấy ba cách đọc cùng một hàng cho ba kết quả. Sarsa đọc một ô được rút ra, Sarsa kỳ vọng đọc trung bình có trọng số, Q-learning đọc ô lớn nhất.

#### Phép kiểm điểm dừng của Sarsa — L06-4-16

Em tính giá trị của chính sách trước, sau đó tính giá trị của từng hành động và kiểm tra xem hành động tham lam có đúng với tâm chính sách đã giả sử không.

Với tâm chậm, \(33/17>30/17\), nên kết quả giữ nguyên tâm chậm. Với tâm nhanh, \(36/19>33/19\), nên kết quả lại yêu cầu đổi sang chậm.

Em hiểu vì sao chính sách thứ hai không cho điểm dừng của Sarsa. Việc kiểm tra hàng Nóng có thể suy ra từ bảng, vì ô chậm đều lớn hơn \(-10\).

---

## Nhận định chung sau chỉnh sửa

**Bản này tiến bộ rõ nhất ở phần giải thích vì sao Q-learning có điểm bất động khác Sarsa.** Ba trang L06-4-01, L06-4-09 và L06-4-10 hiện đã tạo thành một lập luận có số liệu tương đối hoàn chỉnh.

1. Giữ thăm dò có thể làm thay đổi hành động mà Sarsa ưu tiên.
2. Mục tiêu cực đại giữ nguyên bảng tối ưu trong kỳ vọng, còn mục tiêu Sarsa với mức thăm dò đang xét thì không.
3. Học được bảng tối ưu và đạt thành tích tốt khi đang thăm dò là hai mục tiêu cần phân biệt.

Đây chính là phần đáng giữ nhất của bản sửa.

Tôi đã tính lại độc lập bảy cập nhật của hai lượt, hai hệ phương trình với \(\varepsilon=2/3\), trường hợp \(\varepsilon=1/2\) và phép kiểm \(115/48\). **Các kết quả số đều đúng với cách tính tương ứng.**

Ba việc cần ưu tiên tiếp theo là làm rõ giá trị của dữ liệu do chính sách khác sinh, xác định bảng xuất phát khi so sánh Sarsa kỳ vọng, và sửa hình so sánh rủi ro để sinh viên phân biệt xác suất chọn hành động với xác suất chuyển trạng thái.

## Đối chiếu các đề xuất của lần trước

### Đã thực hiện tốt

- **L06-4-01 — Nêu cái giá của giới hạn Sarsa.** Đã đưa trực tiếp \(2<7/2\) lên đầu trang. Đây là cải thiện lớn. Sinh viên thấy hậu quả của việc học giá trị chính sách còn thăm dò trước khi gặp thuật toán mới.
- **L06-4-01 — Giải nghĩa nguồn dữ liệu cũ.** Đã thay cách gọi mơ hồ bằng dữ liệu do chính sách khác sinh. Ý đã đúng, còn cần sửa ngữ pháp.
- **L06-4-05 — Vai trò còn lại của \(b\).** Đã phân biệt cặp được sửa với hành động dùng trong mục tiêu và nhắc đến độ phủ. Cầu nối sang định lý hội tụ đã hình thành.
- **L06-4-07 — Bổ sung hành động kế tiếp.** Cột dữ liệu đã có \(A_{t+1}\). Sinh viên không phải dò xuống hàng dưới để biết Sarsa đang đọc ô nào.
- **L06-4-07 — Giới hạn của kết quả sau hai lượt.** Đã nhắc điểm dừng với \(\varepsilon=1/2\) ưu tiên nhanh. Nội dung đúng, dù cách viết vẫn quá nén.
- **L06-4-09 — Giải thích tính co.** Đã diễn đạt bằng mức thu hẹp khoảng cách lớn nhất giữa các bảng. Đây là tiến bộ thực chất so với chỉ viết «\(T\) co».
- **L06-4-09 — Gắn nghĩa cho xác suất và giá trị trạng thái.** Các ngoặc dưới \(p\), \(v_*(\mathrm M)\), \(v_*(\mathrm N)\) đã làm đúng việc được đề xuất.
- **L06-4-09 — Thêm phép đối chiếu Sarsa.** Đã thực hiện đầy đủ, kể cả cách tính \(13/4\) và \(-5/3\). Đây là sửa đổi có giá trị sư phạm cao nhất.
- **L06-4-10 — Đường tính \(34/19\).** Đã bổ sung cả hệ phương trình. Nhận xét cũ về việc phải đợi lời giải cuối mạch mới biết nguồn con số này đã được giải quyết.
- **L06-4-10 — Lý do so sánh trong lớp ε-mềm.** Đã có ý hành vi Q-learning cũng ε-mềm. Vì vậy kết luận có cơ sở tổng quát hơn.
- **L06-4-10 — Trường hợp cùng tâm.** Đã có cả \(\varepsilon=1/2\) và \(140/67\), khớp L06-2-09.
- **L06-4-11 — Quan hệ tổng quát–riêng.** Đã trả lại trường hợp \(\varepsilon=0\) của chính sách đích.
- **L06-4-12 — Thống nhất đối tượng ở dòng điểm dừng.** Đã ghi cả ba cột theo bảng giá trị hành động. Cách so sánh này chính xác hơn bản trước.

### Đã thực hiện một phần

- **L06-4-03 — Phi ví dụ.** Đã có hai con số đối chiếu, nhưng vẫn chưa chỉ ra thao tác nào đánh giá nhầm chính sách. Giá trị \(7/2\) còn thiếu tên ngay tại chỗ đối chiếu.
- **L06-4-07 — Chú giải bảng.** Đã nói không cần dùng xác suất thăm dò khi chạy trên dữ liệu sẵn có. Tuy nhiên, «Vàng: mục tiêu khác» chưa phân biệt đúng nguyên nhân, vì hai ô đóng khung ở lượt 2 cũng có mục tiêu khác nhau.
- **L06-4-09 — Ký hiệu toán tử.** Ký hiệu đã cụ thể hơn nhưng chưa được giới thiệu. Phần giải thích phép co tốt hơn, phần nối từ phép co đến cập nhật ngẫu nhiên còn thiếu.
- **L06-4-11 — Ba cách đọc hàng.** Hình và phép cập nhật đều tốt. Quan hệ giữa chính sách hành vi với chính sách đích của Sarsa kỳ vọng vẫn chưa được nói rõ.

### Chưa thực hiện

- **L06-4-03:** Hai nhãn cùng/khác chính sách dưới hình vẫn lặp ý của dòng ví dụ.
- **L06-4-04:** Chưa gắn trực tiếp \(b\) và \(\pi\) vào hai nhánh của hình.
- **L06-4-07:** Chưa làm mờ hành động chỉ Sarsa sử dụng, chưa có chú giải cho gạch chân, vẫn dùng chữ Q vừa chỉ trạng thái kết thúc vừa chỉ bảng.
- **L06-4-08:** Chưa có hình minh họa điểm cắt.
- **L06-4-10:** Chưa có phần hình thể hiện hai hành vi trùng nhau khi \(\varepsilon=1/2\).
- **L06-4-12:** Chưa nối lại ứng dụng DQN từ mạch mở đầu, chưa có chi phí mỗi chuyển.
- **L06-4-13:** Chưa tận dụng kết quả hai mục tiêu cùng bằng \(19/8\) để dẫn sang bài tập tham lam.
- **L06-4-15, L06-4-17:** Câu (d) và lời giải vẫn lặp kết quả đã cho ở L06-4-10.

Không cần thực hiện nguyên xi mọi đề xuất cũ. Chẳng hạn, cây tính điểm bất động ở L06-4-09 có thể bỏ qua vì hai dòng công thức mới đã thực hiện phần lớn chức năng của cây. Tương tự, không cần thêm một cột Sarsa kỳ vọng vào bảng L06-4-12 nếu L06-4-11 tự kết luận được vị trí của biến thể này.

## Kiểm trình tự NT-RL-14 theo mười bước

Bản đính kèm có 11 trang mạch 1, 22 trang mạch 2, 13 trang mạch 3, 18 trang mạch 4 và 8 trang mạch 5. Tổng cộng **72 trang, 5 mạch**. Bài đã ở trần số trang.

Tôi kiểm cả bài để xác định vai trò của mạch 4, chỉ tính điểm những vấn đề thuộc mạch 4.

1. **Bài toán — L06-1-02, L06-1-05, L06-1-11.** Đạt. Có giới hạn của dự đoán chính sách cố định, sự phụ thuộc vào mô hình khi cải thiện theo \(V\), và bài toán điều khiển từ tương tác. Đích tối ưu được cụ thể hóa ở ví dụ tiếp theo. Bìa không có câu luận điểm.
2. **Ví dụ — L06-1-06.** Đạt. Xe đua, hai lượt của Bài 05, chiết khấu \(1/2\), có giá trị tối ưu để đối chiếu.
3. **Ứng dụng thực tế — L06-1-10.** Đạt. Có các ứng dụng và nguồn Reddy và cộng sự, Ipek và cộng sự, Mnih và cộng sự. DQN là ví dụ có thể nối lại ở mạch 4.
4. **Tính chất — L06-1-07 đến L06-1-09, L06-2-01 đến L06-2-09.** Đạt. Đã có lý do cần giá trị hành động, thăm dò, lớp ε-mềm và cải thiện chính sách.
5. **Ý tưởng thuật toán chính — L06-2-10, L06-2-11.** Đạt. Có vòng đánh giá–cải thiện và một cập nhật Monte Carlo tính tay.
6. **Listing — L06-2-12.** Đạt. Có thủ tục chính và các hàm con có tên.
7. **Chạy tay hiện dần — L06-2-13, L06-2-14.** Đạt. Đặt ngay sau listing, dùng đúng hai lượt chung.
8. **Cài đặt — L06-2-15.** Đạt. Có các lưu ý về phá hòa, lần ghé đầu và lượt bị cắt.
9. **Đánh giá — L06-2-16 đến L06-2-19.** Đạt. Có GLIE, điểm dừng khi thăm dò cố định, giới hạn của bảo đảm hội tụ Monte Carlo, chệch–phương sai và chi phí.
10. **Cải tiến và bài tập — mạch 3 và mạch 4.** Đúng cấu trúc vòng rút gọn. Sarsa giải quyết việc phải chờ hết lượt. Q-learning giải quyết việc mục tiêu tiếp tục đánh giá chính sách đang thăm dò.

### Kiểm riêng vòng rút gọn của Q-learning

- L06-4-01 nêu giới hạn bằng số.
- L06-4-02 và L06-4-03 chuẩn bị hai vai của chính sách.
- L06-4-04 và L06-4-05 đưa ra ý tưởng và một cập nhật tính tay.
- L06-4-06 có listing, tô phần thay đổi.
- L06-4-07 chạy tay ngay sau listing, bảy lần bấm cho bảy chuyển, lần bấm thứ tám cho kết quả.
- L06-4-08 nêu điểm cài đặt.
- L06-4-09 và L06-4-10 đánh giá hội tụ và thành tích.
- L06-4-11 đưa ra biến thể Sarsa kỳ vọng, có công thức, chỗ đổi và phép cập nhật.
- L06-4-12 tổng hợp ba thuật toán.
- L06-4-13 có câu hỏi nhanh và lời giải hiện sau khi bấm.
- L06-4-14 có bài tập riêng, không hiện lời giải.
- L06-4-15 đến L06-4-17 có bài tập tổng hợp và lời giải ở cuối mạch nội dung cuối.

**Không có lỗi đảo thứ tự lớn.** Việc có trang cài đặt riêng và định lý hội tụ là có ích. Không cần yêu cầu Q-learning đi lại vòng đầy đủ của Monte Carlo.

### Những chỗ còn trừ ở tiêu chí Mạch dẫn dắt

**L06-4-03 → L06-4-04 — Mạch dẫn dắt.** Phi ví dụ chỉ ra dữ liệu chọn đều cho một kết quả khác, nhưng chưa nêu được lý do giải pháp kế tiếp có thể dùng chính dữ liệu đó. Hai trang đang thiếu một câu chuyển từ sai chính sách trong lợi tức sang đúng phân phối chuyển của từng cặp.

**L06-4-10 → L06-4-11 → L06-4-12 — Mạch dẫn dắt.** Sau khi đã so sánh thành tích, mạch quay lại mở thêm một phương pháp rồi bỏ phương pháp ấy khỏi bảng. Có thể giữ nguyên thứ tự nếu L06-4-11 được trình bày như một cách thống nhất hai mục tiêu vừa học, có một câu kết về đích và hành vi.

**L06-4-15 → L06-4-17 — Mạch dẫn dắt.** Bài tập tổng hợp ngày càng có nhiều đáp án được cho sẵn. Câu (a) đã được tính ở L06-3-09, hệ phương trình quan trọng của câu (b) đã có ở L06-4-10, câu (d) lặp lại cả bốn giá trị ở trang đó. Nên dùng ít nhất một câu để kiểm tra khả năng vận dụng giả thiết hoặc giải thích kết quả.

## Góp ý ưu tiên theo trang

### 1. Làm rõ vì sao học được từ dữ liệu khác chính sách

**L06-4-01, L06-4-03, L06-4-05 — Ý đồ của mạch; Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Đây là khoảng trống quan trọng nhất còn lại.

Sinh viên thấy hai nhận định.

- Lượt của chính sách chọn đều không đánh giá được chính sách tối ưu.
- Q-learning dùng được chuyển do chính sách khác sinh ra.

Hai nhận định này cần một lời giải thích chung. Nếu không, sinh viên rất dễ hiểu rằng chỉ cần đổi thuật toán là mọi dữ liệu cũ đều tự động trở nên thích hợp.

Ở cùng một cặp trạng thái–hành động, môi trường cố định vẫn sinh thưởng và trạng thái tiếp theo theo cùng một phân phối. Chính sách hành vi ảnh hưởng đến việc cặp nào được thử và được thử bao nhiêu lần. Phần hành động tiếp theo trong lợi tức Monte Carlo lại phụ thuộc vào chính sách đã sinh lượt.

**Đề xuất sửa L06-4-01.** Thay câu cuối hiện tại bằng câu ngắn hơn và tự nhiên hơn.

> Q-learning dùng mục tiêu tham lam để học \(q_*\) ngay cả khi hành vi còn thăm dò.

Dòng mở đầu đã đủ số liệu, không cần nhắc lại giá trị.

**Đề xuất sửa L06-4-03.** Thay câu phi ví dụ bằng nội dung chỉ rõ thao tác sai.

> Trung bình lợi tức của các lượt chọn đều ước lượng \(v_{\pi_{\mathrm{đều}}}(\mathrm M)=24/17\), dù cần \(v_{\pi_1}(\mathrm M)=7/2\).

Rút bớt dòng ví dụ bằng cách chuyển tên thuật toán vào hình. Bỏ hai nhãn cuối hình đang lặp lại điều kiện bằng và khác nhau.

**Đề xuất sửa L06-4-05.** Dùng phần trực quan để hoàn tất lập luận.

> **Trực quan.** Với cùng một cặp, phân phối thưởng và trạng thái kế tiếp không phụ thuộc vào \(b\). Hành vi quyết định những cặp được thử.

Phần kiểm kỳ vọng tại \(q_*\) đã được thực hiện rất tốt ở L06-4-09, không cần nói lại quá dài ở đây.

### 2. Sửa phi ví dụ và thống nhất quan hệ tổng quát–riêng

**L06-4-02, L06-4-03 — Mạch dẫn dắt; Liên kết ví dụ–toán.**

L06-4-02 đã tuân thủ quy ước của học phần, xem học theo chính sách là trường hợp \(b=\pi\).

Tuy nhiên, L06-4-03 và L06-4-12 dễ khiến người học hiểu rằng cứ dùng Q-learning thì bắt buộc hai chính sách phải khác nhau. Khi hành vi cũng tham lam theo bảng, hai chính sách có thể trùng nhau. Bài tập L06-4-14 còn khai thác chính trường hợp này.

Nên diễn đạt ví dụ cụ thể hơn.

> Trong ví dụ Q-learning, hành vi còn thăm dò, còn chính sách đích tham lam.

Phi ví dụ nên kiểm đúng một thuộc tính. Giữ nguyên dữ liệu, môi trường và chính sách cần đánh giá. Chỉ thay cách tính mục tiêu bằng việc lấy nguyên lợi tức dưới chính sách chọn đều. Khi đó sinh viên thấy vì sao đích đánh giá đã bị thay đổi.

Để giảm số khái niệm mới tại L06-4-02, có thể dùng trang này cho hai vai \(b,\pi\), đưa quan hệ học theo và khác chính sách sang hình L06-4-03. Hai trang hiện có đủ khoảng trống để bố trí lại mà không cần thêm trang.

### 3. Nối trực tiếp hình Bellman với thuật toán

**L06-4-04, L06-4-05 — Trực quan hóa; Liên kết ví dụ–toán.**

Hình hiện tại đã khá tốt. Nó vừa chỉ ra mô hình được thay bằng một mẫu chuyển, vừa chỉ ra bảng thay cho giá trị tối ưu chưa biết, vừa cho thấy Sarsa và Q-learning đọc hai ô khác nhau.

Còn một cải tiến nhỏ nhưng rất có ích.

- Đổi nhãn nhánh trên thành «\(b\) chọn nhanh».
- Đổi nhãn nhánh dưới thành «\(\pi\) chọn chậm».
- Nối ô cũ Mát, nhanh bằng 1 với kết quả cập nhật \(27/16\) ở lần bấm cuối hoặc giữ cùng vị trí, cùng màu khi chuyển sang L06-4-05.

Hiện ô «Mát, nhanh: 1» ở góc dưới hình L06-4-04 đứng khá rời. Nếu dùng nó làm điểm kết thúc của mũi tên cập nhật, sinh viên sẽ nhìn thấy đủ ba việc liên tiếp.

**Nhận một chuyển → đọc hàng kế tiếp → sửa đúng ô đã thử.**

Tiêu đề L06-4-04 cũng nên rút thành «Ý tưởng từ phương trình Bellman tối ưu». Từ «ƯU» hiện rơi riêng xuống một dòng.

### 4. Phân biệt quyền chọn sau cập nhật với yêu cầu bắt buộc

**L06-4-06, L06-4-08, L06-4-14 — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

L06-4-06 viết «mục tiêu đọc ô lớn nhất, nên chọn hành động sau cập nhật».

Câu này dễ được hiểu thành một điều bắt buộc về mặt toán học. Điều quan trọng của Q-learning là việc tính mục tiêu không cần lấy mẫu hành động kế tiếp. Listing của học phần tận dụng điều đó để chọn hành động sau khi cập nhật.

Nên sửa thành:

> Q-learning không cần chọn trước hành động kế tiếp. Listing này chọn theo bảng vừa cập nhật.

Đây cũng là cách chuẩn bị tốt hơn cho L06-4-14. Hai thuật toán có thể có cùng giá trị mục tiêu khi hành động kế tiếp tham lam, nhưng thời điểm quyết định hành động vẫn có thể khác nhau, đặc biệt khi xe quay về chính trạng thái vừa được sửa.

Ở L06-4-08, câu «sau khi học: tham lam theo \(Q\), tắt thăm dò» không nên nằm dưới một nhãn chung «Khác SARSA». L06-4-01 và L06-4-10 đã xét việc tắt thăm dò của cả hai thuật toán.

Có thể sửa bố cục thành hai phần bằng các nhãn được phép.

- **Lưu ý:** Khi lượt tiếp tục, Q-learning chọn hành động theo bảng vừa sửa.
- **Đầu ra:** Chính sách tham lam theo bảng đã học.

### 5. Làm cho bảng chạy tay giải thích nguyên nhân khác biệt

**L06-4-07 — Hiểu trực quan thuật toán; Trực quan hóa; Liên kết ví dụ–toán.**

Trang này có giá trị lớn vì sử dụng được cùng hai lượt để phân biệt ba nguyên nhân thường bị sinh viên trộn lẫn.

Chú giải hiện tại «Vàng: mục tiêu khác; khung: bảng khác» chưa đủ chính xác. Ở lượt 2, \(t=0\), hai mục tiêu cũng khác nhau.

Nên thay bằng ba mẫu chú giải ngắn.

- Nền vàng — «Đọc hai ô khác».
- Khung mảnh — «Bảng đã khác».
- Gạch chân — «Ô tham lam».

Trong cột thứ hai, giữ bộ bốn màu đậm và dùng màu xám cho hành động kế tiếp. Như vậy hình thức bảng đã tự giải thích vì sao Q-learning cần ít hơn Sarsa một dữ kiện.

Ở các dòng kết thúc, có thể dùng «Quá nhiệt» hoặc một ô xám nhỏ ghi «Q, kết thúc» để phân biệt với bảng giá trị.

Câu kết nên viết thành lời đầy đủ.

> Sau hai lượt, Q-learning ưu tiên nhanh, Sarsa ưu tiên chậm. Với ε bằng ½, tại điểm dừng cả hai đều ưu tiên nhanh.

Phần còn lại có thể rút thành:

> Hai lượt đã cho sẵn hành động nên phép cập nhật không cần ε.

Không nên suy từ việc tính được một cập nhật trên dữ liệu sẵn có sang kết luận rằng hai lượt cố định đủ để học được \(q_*\).

### 6. Hoàn thiện phần hội tụ mà vẫn giữ được trực giác

**L06-4-09 — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Đây là trang tiến bộ nhiều nhất, nhưng cũng là trang có nội dung toán học nặng nhất.

Phần định lý đúng theo yêu cầu của học phần. Hai phép thế số cho thấy sự khác nhau về điểm bất động rất tốt.

Tôi đề nghị chỉnh ba chỗ.

**Thứ nhất, bỏ ký hiệu chưa được giới thiệu \(T_*^Q\)** nếu không dùng tiếp. Có thể viết phần ý tưởng chứng minh bằng lời.

> **Ý tưởng chứng minh.** Phép Bellman tối ưu thu hẹp khoảng cách hai bảng theo hệ số \(\gamma\). Độ phủ cho mọi ô dữ liệu. Robbins–Monro làm nhiễu giảm dần.

Đây là bản phác thảo ở mức phù hợp với vòng rút gọn. Không cần chứng minh đầy đủ định lý cập nhật ngẫu nhiên.

**Thứ hai, làm rõ cả hai dòng đều đang thử cùng một bảng \(q_*\).**

Đặt một dòng chung trước hai phép tính.

> Cùng thử bảng tối ưu tại cặp Mát, nhanh.

Điều này ngăn sinh viên đọc \(115/48\) thành giá trị tại điểm dừng của Sarsa. Giá trị đó là kỳ vọng mục tiêu Sarsa **khi bảng đầu vào đang bằng \(q_*\)**.

**Thứ ba, cho đường tính của \(5/2\).**

Có thể thay phần nhắc lại dài ở một trang lân cận bằng dòng tính ngắn trên công thức hiển thị, hoặc dùng ngoặc dưới tại số \(5/2\).

\[
v_*(\mathrm N)
=1+\frac14\left(\frac72+v_*(\mathrm N)\right)
=\frac52.
\]

Không cần thêm một ví dụ. Đây chính là nhánh chậm ở Nóng của xe đua.

Nên cho hai dòng Q-learning và Sarsa hiện ở hai lượt bấm khác nhau. `mach.md` hiện không đánh dấu lượt bấm cho hai dòng này. Sinh viên cần có thời gian nhận ra vì sao dòng đầu trả lại \(7/2\) trước khi nhìn sang dòng đối chiếu.

### 7. Sửa hình so sánh thành tích để tránh nhầm hai loại xác suất

**L06-4-10 — Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Đây là điểm hình ảnh cần sửa trước tiên.

Hình hiện vẽ một cạnh từ Mát xuống Nóng với nhãn «chọn nhanh: 1/3» hoặc «chọn nhanh: 2/3». Nếu sinh viên đọc mũi tên như đồ thị chuyển trạng thái đã quen, họ có thể hiểu rằng xác suất đi từ Mát tới Nóng bằng \(1/3\) và \(2/3\).

Trong mô hình xe đua, sau khi chọn nhanh vẫn chỉ có xác suất \(1/2\) sang Nóng. Xác suất thực sự đi từ Mát sang Nóng trong một bước là

\[
\Pr_{\mathrm{Sarsa}}(\mathrm N\mid\mathrm M)
=\frac13\cdot\frac12=\frac16,
\qquad
\Pr_{\mathrm{Q}}(\mathrm N\mid\mathrm M)
=\frac23\cdot\frac12=\frac13.
\]

**Hình đề xuất thay thế**

Giữ hai cột Sarsa và Q-learning, cùng bố cục.

- Nút trên ghi Mát.
- Từ Mát đi qua một nút hành động «nhanh», cạnh ghi xác suất chọn \(1/3\) hoặc \(2/3\).
- Sau nút nhanh, vẽ hai nhánh có xác suất \(1/2\), một nhánh quay về Mát, một nhánh sang Nóng.
- Bên cạnh nhánh sang Nóng, ghi xác suất gộp \(1/6\) hoặc \(1/3\).
- Từ Nóng đến Quá nhiệt, giữ nguyên nhánh đỏ với xác suất chọn nhanh \(1/3\) và thưởng \(-10\).
- Dưới hai cột giữ các giá trị khi học và sau khi tắt thăm dò.
- Phía dưới cùng có một dải chung cho \(\varepsilon=1/2\), ghi «Cùng tâm \(\pi_1\), cùng thu \(140/67\)».

Có thể lấy diện tích cho hình bằng cách thay hệ phương trình đầy đủ bằng lời hướng dẫn «Đổi chỗ hai xác suất ở Mát trong hệ của Sarsa» rồi cho hiện dần hệ phương trình khi cần, hoặc bố trí lại hai vùng chữ và hình. Không nên thu nhỏ chữ hiện tại.

**Điểm cần nói rõ về mặt toán học:** «cũng ε-mềm» suy ra giá trị không lớn hơn giá trị tối ưu trong lớp ε-mềm. Bất đẳng thức nghiêm ở \(\varepsilon=2/3\) đến từ hai giá trị tính được. Cách viết «thu không hơn» hiện tại đã đúng hơn đề xuất dùng «thu ít hơn» ở bản nhận xét cũ.

### 8. Xác định đúng điểm xuất phát của Sarsa kỳ vọng

**L06-4-11 — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Mạch dẫn dắt.**

Đây là phát hiện mới đáng lưu ý của vòng chấm này.

Các số \(73/32\) và \(105/64\) đều đúng nếu giữ nguyên bảng đầu vào có hàng Nóng bằng \((3/4,0)\).

Nhưng nếu sinh viên thử chạy Sarsa kỳ vọng ngay từ đầu lượt 1 với bảng khởi tạo bằng 0, \(\alpha=\gamma=\varepsilon=1/2\), họ sẽ không thu được chính bảng đầu vào này.

Tại \(t=1\), khi quay về Mát, hàng Mát đã là \((0,1)\). Sarsa kỳ vọng sẽ tính

\[
Y_1=1+\frac12\left(\frac14\cdot0+\frac34\cdot1\right)
=\frac{11}{8}.
\]

Do đó,

\[
Q(\mathrm N,\mathrm{ch})=\frac12\cdot\frac{11}{8}
=\frac{11}{16},
\]

thay cho \(3/4\) của lần chạy Sarsa và Q-learning.

Khi chạy tiếp đến \(t=2\), kết quả Sarsa kỳ vọng sẽ là \(Y_2=289/128\) và \(Q(\mathrm M,\mathrm{nh})=417/256\).

Không cần đưa phép tính kiểm tra này lên trang chiếu. **Chỉ cần xác định rõ đây là thí nghiệm giữ nguyên bảng để so sánh quy tắc cập nhật.**

Đề xuất câu mở đầu:

> Giữ nguyên bảng ở lượt 1, \(t=2\). Ba cách đọc hàng Nóng cho ba mục tiêu.

Sau đó giữ hình ba khung hiện có. Dùng nhãn trong khung giữa và khung phải để thể hiện chính sách đích.

- Sarsa kỳ vọng — «Đích ε-tham lam, ε = ½».
- Q-learning — «Đích tham lam, ε = 0».

Câu kết nên nêu rõ điều kiện của phát biểu cùng kỳ vọng.

> Khi đích trùng hành vi, Sarsa kỳ vọng giữ nguyên kỳ vọng mục tiêu Sarsa và bỏ nhiễu do chọn hành động kế tiếp.

Có thể rút gọn phần «dòng 2 của MỤC-TIÊU-Q-LEARNING» bằng một đoạn mã giả một dòng được tô, cho thấy chỗ thay cực đại bằng tổng có trọng số.

Như vậy biến thể này hoàn thành vòng rút gọn và giúp sinh viên hiểu rằng cùng một công thức kỳ vọng có thể biểu diễn nhiều chính sách đích.

### 9. Làm cho bảng so sánh có giá trị tra cứu cao hơn

**L06-4-12 — Từ lý thuyết đến thuật toán; Mạch dẫn dắt; Trực quan hóa.**

Bảng hiện tại có ba dòng rất tốt nên giữ nguyên ý.

- Dữ liệu cần có.
- Chính sách được đánh giá.
- Điểm dừng khi ε cố định.

Có ba thay đổi nhỏ nên thực hiện.

- Đổi tiêu đề thành «So sánh Monte Carlo, Sarsa và Q-learning» để tránh chữ Q-learning bị tách làm hai dòng.
- Đổi ô «khác: dùng được chuyển cũ» thành «cho phép khác chính sách» và nối lại ứng dụng DQN bằng một dòng ngắn có nguồn. Ví dụ, «DQN dùng mục tiêu Q-learning trên các chuyển đã lưu (Mnih và cộng sự, 2015).»
- Nếu cần diện tích cho chi phí, gộp dòng «Chính sách được đánh giá» với dòng «Theo hay khác chính sách». Dành dòng còn lại cho chi phí mỗi chuyển. Với cách duyệt hàng trực tiếp, cả ba có chi phí \(O(m)\) mỗi chuyển, Monte Carlo cần thêm \(O(T)\) bộ nhớ lưu lượt.

Kết luận về Monte Carlo dưới GLIE nên được giữ ở mức «không có bảo đảm tổng quát trong phạm vi đang xét». Không suy từ đó rằng phương pháp chắc chắn không hội tụ.

### 10. Tăng giá trị kiểm tra của câu hỏi và bài tập

**L06-4-13, L06-4-14 — Mạch dẫn dắt; Hiểu trực quan thuật toán.**

Câu hỏi L06-4-13 tốt. Nó thay đúng một yếu tố của dữ liệu, giữ nguyên các yếu tố cần thiết khác.

Nên thay câu giải thích cuối bằng một câu có thêm tác dụng nối sang bài tập sau.

> Đổi sang chậm làm mục tiêu Sarsa bằng \(19/8\), trùng mục tiêu Q-learning. Chỉ mục tiêu Sarsa thay đổi.

L06-4-14 là bài tập có chiều sâu vì phân biệt sự trùng nhau của một quy tắc cập nhật với sự trùng nhau của cả quá trình sinh hành động.

Nên bổ sung điều kiện so sánh trên cùng kết quả ngẫu nhiên của môi trường khi hai bên thực hiện cùng hành động, để sinh viên không trả lời câu (b) chỉ bằng lý do hai lần mô phỏng ngẫu nhiên có thể cho kết quả khác nhau. Có thể rút ngắn hai câu hỏi để lấy chỗ.

> a. Khi hành động kế tiếp tham lam theo cùng bảng, hai mục tiêu có bằng nhau không?
> b. Với cùng diễn biến ngẫu nhiên của môi trường, hai thuật toán có luôn chọn cùng hành động không?

Không đưa lời giải lên trang bài tập này.

**L06-4-15, L06-4-17 — Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

Nên thay câu (d) hiện tại bằng câu hỏi vận dụng kết luận tổng quát.

> d. Với cùng ε cố định, giải thích vì sao hành vi Sarsa tại điểm dừng không kém hành vi Q-learning ε-tham lam. Khi nào hai giá trị bằng nhau?

Lời giải có thể dùng chính bảng hiện tại làm bằng chứng số, thay cụm «(d) Tại hai điểm dừng» bằng hai câu.

> Hành vi Sarsa tối ưu trong lớp ε-mềm. Hành vi Q-learning cũng thuộc lớp này. Hai giá trị bằng nhau nếu cùng tâm, như khi ε bằng ½.

Điều kiện cùng tâm là một điều kiện đủ cho hai hành vi trùng nhau trong ví dụ. Không cần phát biểu thành điều kiện cần cho mọi MDP.

**L06-4-17 — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Câu (c) đang suy khá nhanh từ «ε dương, Nóng tới được từ Mát» sang «có độ phủ».

Với listing đã có ngân sách lượt \(L\), cần lưu ý rằng nếu mọi lượt đều bị cắt sau một chuyển thì dù Nóng có thể tới được, các hành động ở Nóng vẫn không được thực hiện. Đây là phản ví dụ ngay trên xe đua, phù hợp TB25.

Trong phạm vi bài tập, nên ghi rõ giả thiết có vô hạn lượt từ Mát, mỗi lượt cho phép ít nhất hai chuyển nếu chưa kết thúc. Chẳng hạn:

> Với vô hạn lượt từ Mát và \(L\ge2\), mỗi cặp có xác suất được thử dương, bị chặn dưới qua các lượt. Do đó có độ phủ.

Sau đó mới kết luận hội tụ nhờ các giả thiết còn lại của đề bài. Có thể đưa điều kiện về ngân sách vào L06-4-15 để giữ L06-4-17 gọn.

## Hai hình nên ưu tiên thực hiện

Ngoài hình xác suất ở L06-4-10 đã mô tả ở trên, tôi khuyến nghị ưu tiên hai chỉnh sửa sau.

### Hình điểm cắt — L06-4-08

**Tiêu chí Trực quan hóa; Hiểu trực quan thuật toán.**

Dùng lại đúng trục thời gian ở L06-3-06.

- Xe đi từ Mát tới Nóng, về Mát rồi tới Nóng.
- Vạch đứng tại \(L=3\), ngay trước hành động cuối cùng dẫn tới Quá nhiệt.
- Tại Nóng, hiện chung hai ô chậm \(3/4\), nhanh 0.
- Nhánh Sarsa có mũi tên đứt tới ô nhanh 0, ghi «rút để tính», kết quả \(Y=2\).
- Nhánh Q-learning có mũi tên liền tới ô chậm \(3/4\), ghi «đọc cực đại», kết quả \(Y=19/8\).
- Sau vạch cắt, làm mờ phần quỹ đạo chưa thực hiện.

Bên cạnh, giữ một trường hợp kết thúc thật với thưởng \(-10\), mục tiêu \(-10\).

Sinh viên sẽ nhận ra ngay rằng hết ngân sách không làm giá trị tương lai biến mất. Đây cũng là chỗ phân biệt rõ nhất nhu cầu rút hành động của hai thuật toán.

### Hình hai chính sách trên cùng một chuyển — L06-4-03, L06-4-04

**Tiêu chí Trực quan hóa; Ý đồ của mạch.**

Thay một phần sơ đồ hộp chữ ở L06-4-03 bằng chính mẫu chuyển của L06-4-04.

- Hàng trên ghi hành vi \(b\), từ Mát chọn nhanh, nhận \(+2\), tới Nóng, rồi dự định chọn nhanh.
- Dùng một khung bao bốn thành phần đầu và chú thích «dữ liệu đã có».
- Hàng dưới ghi đích \(\pi\), từ Nóng đọc hàng có hai ô \(3/4\) và 0, chọn ô chậm.
- Tô sáng mẫu chuyển được cả hai cách học dùng chung.
- Tại hành động kế tiếp, vẽ hai nhánh tách nhau, một nhánh về ô nhanh và một nhánh về ô chậm.

Khi sang L06-4-04, giữ vị trí và màu của các ô. Trang sau chỉ cần thêm công thức và các mục tiêu.

Hai hình này có thể thực hiện bằng cách thay hình hoặc thay bảng hiện có. Không cần tăng số trang.

## Ranh giới kiến thức và yêu cầu chung

### Những yêu cầu đã đáp ứng

- **L06-4-00:** Có năm cụm kiến thức thu được sau mạch, đúng vai trò trang tiêu đề. Không cần thêm câu luận điểm.
- **L06-4-02:** Có tên tiếng Anh của chính sách hành vi, chính sách đích, học theo và khác chính sách.
- **L06-4-04:** Phương trình Bellman tối ưu được nhắc lại đúng vai trò kiến thức cũ.
- **L06-4-09, L06-4-12:** Phân biệt đúng GLIE của Sarsa và độ phủ của Q-learning. Robbins–Monro được xét theo từng cặp. Điều kiện thử vô hạn lần đã nằm trong định nghĩa GLIE tại L06-2-16.
- **L06-4-10:** Có cả trường hợp thăm dò lớn khiến Sarsa an toàn hơn và trường hợp hai thuật toán cùng tâm. Không đưa ra kết luận Q-learning luôn tốt hơn.
- **L06-4-11:** Đã thể hiện tham lam là trường hợp mức thăm dò bằng 0 của chính sách đích.
- **L06-4-13 đến L06-4-17:** Đúng vị trí câu hỏi, bài tập không lời giải trên mặt trang và bài tập tổng hợp có lời giải.
- Không thấy mã trang nội bộ được đưa vào nội dung bài giảng hay huy hiệu số trang trí. Số điều hướng của trình chiếu không được tính là mã nội bộ.

### Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**L06-4-02 đến L06-4-05 — Mạch dẫn dắt; Ý đồ của mạch.**

Khái niệm hành vi–đích đã có định nghĩa, ví dụ và tính chất. Phi ví dụ còn mơ hồ về thao tác đánh giá. Liên hệ thực tế đã xuất hiện ở L06-1-10 nhưng mạch 4 chưa gọi lại.

**L06-4-04 đến L06-4-09 — Từ lý thuyết đến thuật toán.**

Mục tiêu cực đại đã có công thức, ví dụ, phép đối chiếu với Sarsa và tính chất điểm bất động. Để có phi ví dụ rõ ràng, có thể dùng chính nhánh đọc ô nhanh bằng 0 ở L06-4-04, ghi ngắn «không cực đại». Mẫu chuyển và các thành phần còn lại đều giữ nguyên.

**L06-4-11 — Hiểu trực quan thuật toán.**

Sarsa kỳ vọng đã có định nghĩa bằng công thức và ví dụ. Dùng ba khung hiện có để nêu đúng sự khác nhau về trọng số. Chẳng hạn trọng số \((0,1)\) là một mẫu Sarsa nhưng không phải phân phối đích \((3/4,1/4)\) đang xét. Không cần thêm ví dụ khác.

### Mật độ, câu chữ và ký hiệu

Tôi kiểm trực tiếp văn bản và TeX được cung cấp, không có kết quả chạy `deck_lint.py`. Vì vậy không coi các ước lượng âm tiết là kết quả kiểm chuẩn tự động.

**L06-4-02, L06-4-03, L06-4-05, L06-4-09, L06-4-10, L06-4-11, L06-4-15 — Trực quan hóa; Liên kết ví dụ–toán.** Trong phần văn xuôi của `mach.md`, số cụm toán nội dòng lần lượt là 5, 7, 5, 6, 7, 5 và 6, vượt mức 4 nếu đếm từng cụm công thức nội dòng. Cần ưu tiên giảm sự lặp tên và ký hiệu trong lời văn. Những đề xuất bổ sung ở trên nên thực hiện bằng thay thế nội dung hiện hành.

**L06-4-00 — Ý đồ của mạch.** Cụm khóa thứ tư dài hơn rõ rệt so với bốn cụm còn lại, gần chiếm hết chiều ngang. Có thể rút thành «thành tích khi còn và khi tắt thăm dò». Kết luận định lượng vẫn giữ ở L06-4-10.

**L06-4-01 — Ý đồ của mạch.** Cụm «hay từ chuyển chính sách khác sinh» thiếu quan hệ từ. Nên viết «từ các chuyển do chính sách khác sinh ra» nếu giữ câu này.

**L06-4-07 — Hiểu trực quan thuật toán.** Các cụm «không ô dùng ε», «lượt sẵn dùng được», «Sarsa chậm», «ε = ½: nhanh» đều phải tự bổ sung thành phần mới thành câu. Đây là trang cần biên tập lời văn trước nhất.

**L06-4-09 — Cân bằng trực giác–chứng minh.** «Mục tiêu lấy mẫu \(T_*^QQ\)» và «chỉ \(q_*\) đứng yên» có thể thay bằng lời giải thích về kỳ vọng mục tiêu và điểm bất động. Giữ đúng thuật ngữ học thuật đã học.

**L06-4-10 — Mạch dẫn dắt.** Câu mở «ε = ⅔: hành vi Sarsa ε-mềm tốt nhất» thiếu động từ và điều kiện điểm dừng. Nên viết «Với ε bằng ⅔, tại điểm dừng, hành vi Sarsa tối ưu trong lớp ε-mềm.»

**L06-4-11 — Liên kết ví dụ–toán.** Cụm «dòng 2 của MỤC-TIÊU-Q-LEARNING: max thành tổng» có thể chuyển thành một dòng mã giả được tô. Phần văn xuôi được dành cho điều kiện cùng bảng và cùng chính sách đích.

**L06-4-12 — Trực quan hóa.** Bảng đã dùng gần hết chiều ngang và chiều cao. Không nên thêm cột mới hoặc thu nhỏ chữ. Nên gộp hai dòng nói về chính sách nếu cần dành chỗ cho chi phí.

**L06-4-17 — Mạch dẫn dắt.** Cụm «(d) Tại hai điểm dừng» chưa có kết luận. Có thể thay bằng lời giải thích về lớp ε-mềm ở đề xuất câu (d).

## Thứ tự ưu tiên cho vòng sửa tiếp theo

1. **L06-4-03, L06-4-05:** Giải thích vì sao mẫu chuyển vẫn dùng được khi đổi chính sách đích và sửa phi ví dụ về lượt chọn đều.
2. **L06-4-11:** Ghi rõ giữ nguyên bảng khi so sánh ba mục tiêu. Đây là chỗ sinh viên có thể tính đúng nhưng thu được đáp án khác trang chiếu.
3. **L06-4-10, L06-4-17:** Phân biệt xác suất chọn hành động với xác suất chuyển trạng thái, đồng thời làm đủ lập luận về độ phủ.
4. **L06-4-06 đến L06-4-08:** Sửa cách giải thích thứ tự chọn hành động, chú giải bảng chạy tay và hình điểm cắt.
5. **L06-4-09:** Hoàn thiện ý tưởng chứng minh, bỏ ký hiệu không cần thiết, giải thích bảng đầu vào dùng trong phép kiểm.
6. **L06-4-13 đến L06-4-17:** Tăng mức vận dụng của bài tập và rút các câu lặp kết quả.

Toàn bộ phương án trên giữ nguyên 18 trang của mạch 4 và 72 trang của bài.

## Câu hỏi cho tác giả

Không có vấn đề nào bắt buộc phải thay đổi luật cố định mới sửa được.

Hai vấn đề từng được để riêng ở bản nhận xét trước đều có thể giải quyết trong khuôn khổ hiện hành. L06-4-02 và L06-4-03 có thể phân bố lại hai nhóm khái niệm trên hai trang đang có. Phi ví dụ có thể trình bày bằng một câu đầy đủ mà không cần thêm nhãn ngoài danh sách được phép.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. L06-4-01 và L06-4-10 đã làm rõ lý do cần Q-learning bằng giá trị cụ thể, còn thiếu lập luận vì sao dùng được dữ liệu khác chính sách ở L06-4-03. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Có thể kể lại và chạy Q-learning từ mặt trang, còn phải suy đoán về thời điểm chọn hành động và bảng đầu vào của Sarsa kỳ vọng ở L06-4-06, L06-4-11. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Vòng cải tiến đúng trình tự, đường tính \(34/19\) đã được đưa về đúng chỗ, còn đoạn chuyển sang Sarsa kỳ vọng và câu (d) lặp đáp án. |
| Trực quan hóa | 8,5 | Mốc 8–9. Các hình L06-4-01, L06-4-04 và L06-4-11 mang ý chính, còn thiếu quá trình tại điểm cắt và hình L06-4-10 dễ gây nhầm xác suất. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Các mục tiêu và cập nhật đều có số minh họa đúng, còn thiếu đường tính \(5/2\), điều kiện cùng bảng ở L06-4-11 và lập luận độ phủ ở L06-4-17. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Phép đối chiếu \(7/2\) với \(115/48\) và hệ phương trình thành tích rất tốt, còn thiếu cầu nối từ tính co tới cập nhật từng ô có nhiễu và điều kiện bảo đảm độ phủ. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9. Phương trình Bellman tối ưu, mục tiêu cực đại, listing có dòng tô, lượt chạy tay và điều kiện hội tụ đã nối được với nhau, chỉ cần tinh chỉnh cách diễn đạt về thứ tự chọn hành động. |
