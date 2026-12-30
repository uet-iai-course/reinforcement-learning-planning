# Nhận xét của Codex: mạch 5 "Tổng kết", Bài 06 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `1fede47`; 8 trang (L06-5-00, L06-5-01, L06-5-02, L06-5-03, L06-5-04, L06-5-05, L06-5-06, L06-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/5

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L06-5-00, L06-5-01, L06-5-02, L06-5-03, L06-5-04, L06-5-05, L06-5-06, L06-5-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
# Nhận xét sau chỉnh sửa — Bài 06, mạch 5 «Tổng kết»

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Khi không biết hàm động lực của môi trường, em cần học giá trị của từng hành động từ tương tác để tìm chính sách tốt, đồng thời phải thăm dò để tránh mắc kẹt ở hành động đã thử. Ba thuật toán Monte Carlo, Sarsa và Q-learning cùng cập nhật một bảng giá trị, nhưng sử dụng ba cách tính mục tiêu khác nhau. Phần Tổng kết giúp em phân biệt cách học, điều kiện hội tụ và sự khác nhau giữa chính sách được học với hành vi khi còn thăm dò.

Em kể được ý đồ này từ L06-5-00, L06-5-01 và L06-5-04. Tuy nhiên, một số bước dưới đây em phải nhớ lại từ các mạch trước.

### 1.2. Từng phương pháp và thuật toán

#### Cải thiện chính sách ε-tham lam

*L06-5-01, L06-5-03, L06-5-04.*

**Ý tưởng.** Vẫn dành một phần xác suất để thăm dò, đồng thời ưu tiên những hành động có giá trị lớn nhất.

Em thực hiện như sau:

1. Xem giá trị của các hành động tại từng trạng thái theo chính sách hiện tại.
2. Giữ nguyên phần xác suất dành cho việc chọn đều.
3. Dành phần xác suất còn lại cho những hành động có giá trị lớn nhất.
4. Dùng chính sách mới để tiếp tục tương tác.

Nếu biết đúng giá trị hành động của chính sách cũ và chính sách cũ thuộc lớp ε-mềm, cách cải thiện này không làm giảm giá trị. Lý do là phần chọn đều được giữ nguyên, còn phần có thể thay đổi được chuyển về phía hành động tốt nhất.

So với tham lam thuần túy, cách này vẫn cho phép thử hành động chưa được chọn.

**Chỗ chưa tự kể được:** cách chia xác suất và việc giữ nguyên phần chọn đều **không rút ra được từ trang chiếu** L06-5-03. Em nhớ điều đó từ L06-2-04 và L06-2-08. Cụm “cực đại ≥ trung bình” chưa đủ để giải thích tại sao vẫn đúng khi có thăm dò.

#### Điều khiển Monte Carlo

*L06-5-01, L06-5-02, L06-5-03.*

**Ý tưởng.** Dùng những phần thưởng thực sự thu được từ khi thực hiện một hành động đến cuối lượt để ước lượng giá trị của hành động ấy.

1. Chọn hành động theo bảng hiện tại, có thăm dò.
2. Chạy đến khi lượt kết thúc và giữ lại các phần thưởng.
3. Tính lợi tức từ lần ghé đầu của mỗi cặp trạng thái–hành động.
4. Dùng lợi tức đó để sửa ô tương ứng trong bảng.
5. Chọn hành động ở lượt sau theo bảng vừa sửa.

Cách này giải được bài toán vì tác tử có thể quan sát các phần thưởng mà không cần biết trước xác suất chuyển trạng thái. Khi các ô thay đổi, hành động được ưu tiên cũng có thể thay đổi.

So với dự đoán ở Bài 05, em học riêng giá trị từng hành động và dùng kết quả học được để cải thiện chính sách.

**Chỗ chưa tự kể được:**

- Việc chỉ cập nhật lần ghé đầu của mỗi cặp và cách lấy trung bình các lợi tức **không rút ra được từ trang chiếu** L06-5-01, L06-5-02. Em phải nhớ L06-2-11 – L06-2-14.
- Câu “sửa ô vừa đi” ở L06-5-01 khiến em phân vân Monte Carlo có sửa bảng ngay sau mỗi chuyển hay không. Cột giới hạn ở L06-5-02 mới giúp em nhận ra phải đợi hết lượt.

#### Sarsa

*L06-5-01, L06-5-02, L06-5-03.*

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị ước lượng của hành động sẽ thực hiện tiếp theo để cập nhật ngay.

1. Thực hiện hành động đã chọn.
2. Quan sát phần thưởng và trạng thái mới.
3. Chọn hành động tiếp theo theo chính sách đang dùng.
4. Đọc giá trị của hành động đó trong bảng.
5. Kết hợp phần thưởng với giá trị tương lai đã chiết khấu, rồi sửa ô của hành động vừa thực hiện.
6. Tiếp tục với hành động đã chọn.

Sarsa khắc phục việc phải chờ hết lượt của Monte Carlo. Bảng hiện tại cung cấp ước lượng cho phần tương lai chưa quan sát được.

Vì hành động kế tiếp vẫn có thể là hành động thăm dò, Sarsa học cả hậu quả của việc thăm dò. Với mức thăm dò cố định, điều này có thể khiến tác tử ưu tiên một hành động an toàn hơn.

**Chỗ chưa tự kể được:** việc hành động dùng để tính mục tiêu cũng là hành động được thực hiện tiếp nếu lượt còn tiếp tục **không rút ra được từ trang chiếu** L06-5-02. Khung quanh hành động kế tiếp mới cho biết ô nào được đọc. Em phải nhớ L06-3-04 và L06-3-06 để kể chính xác thứ tự.

#### Q-learning

*L06-5-01 – L06-5-04.*

**Ý tưởng.** Ước lượng phần tương lai bằng giá trị lớn nhất ở trạng thái kế tiếp, dù tác tử có thể thực hiện một hành động khác để thăm dò.

1. Chọn và thực hiện một hành động.
2. Quan sát phần thưởng và trạng thái mới.
3. Xem toàn bộ hàng giá trị của trạng thái mới.
4. Lấy giá trị lớn nhất để tính mục tiêu cùng với phần thưởng vừa nhận.
5. Sửa ô của hành động vừa thực hiện.
6. Chọn hành động tiếp theo và lặp lại.

Q-learning giải quyết giới hạn của Sarsa khi muốn học chính sách tối ưu mà vẫn duy trì thăm dò. Mục tiêu của nó không phụ thuộc vào hành động thăm dò kế tiếp.

Do đó, Q-learning cũng có thể sử dụng những chuyển đã thu thập bằng chính sách khác. Khi bảng đã hội tụ về giá trị tối ưu, chọn tham lam theo bảng cho chính sách tối ưu.

**Chỗ chưa tự kể được:**

- Vì sao vẫn có thể học chính sách tối ưu nhưng thu được ít hơn Sarsa khi đang thăm dò **không rút ra được từ trang chiếu** L06-5-04. Trang cho hai kết quả số, chưa giải thích cơ chế.
- Vì sao một mức thăm dò khiến hai thuật toán chọn khác nhau, còn mức kia khiến chúng chọn giống nhau **không rút ra được từ trang chiếu** L06-5-04. Em phải nhớ đồ thị ở L06-3-09 và hình ở L06-4-10.

#### Sarsa kỳ vọng

Biến thể này đã xuất hiện ở L06-4-11 nhưng không xuất hiện trong tám trang Tổng kết.

Em nhớ rằng nó thay việc đọc một hành động được chọn ngẫu nhiên bằng việc lấy trung bình theo xác suất chọn các hành động kế tiếp. Nhờ vậy, mục tiêu có cùng kỳ vọng với Sarsa và bớt nhiễu do việc rút hành động.

Quan hệ giữa biến thể này và ba phương pháp chính **không rút ra được từ trang chiếu** L06-5-01, L06-5-02. Đây là một khoảng trống nhỏ nếu em muốn dùng phần Tổng kết để ôn toàn bài.

### 1.3. Các công thức chính

#### Khung cập nhật chung — L06-5-02

\[
Q(S_t,A_t)\leftarrow Q(S_t,A_t)
+\alpha\bigl[Y_t-Q(S_t,A_t)\bigr].
\]

Em hiểu công thức này như một thao tác sửa một ô trong bảng.

- \(S_t,A_t\) xác định trạng thái và hành động vừa thực hiện.
- \(Q(S_t,A_t)\) ở vế phải là ước lượng hiện có của ô ấy.
- \(Y_t\) là giá trị mới dùng làm mục tiêu học.
- Hiệu trong ngoặc vuông đo mục tiêu cao hơn hoặc thấp hơn ước lượng hiện có bao nhiêu.
- \(\alpha\) quyết định lấy bao nhiêu phần của khoảng chênh lệch đó.
- Vế trái là giá trị được ghi trở lại bảng.

Nếu mục tiêu cao hơn, ô tăng. Nếu mục tiêu thấp hơn, ô giảm.

Bản mới đã có tên cho sai số. Đây là một cải thiện rõ rệt. Tuy vậy, cách diễn giải “dịch ô một phần về phía mục tiêu” vẫn phải tự suy từ công thức.

#### Ba mục tiêu — L06-5-02

**Monte Carlo**

\[
Y_t=G_t.
\]

Em nhớ \(G_t\) là lợi tức, tức tổng các phần thưởng từ sau hành động đang xét đến cuối lượt, có chiết khấu.

Tên gọi và ý nghĩa chính xác của \(G_t\) **không rút ra được từ trang chiếu** L06-5-02. Cụm “cả lượt” cho biết cần dữ liệu gì, chưa cho biết làm gì với dữ liệu ấy.

**Sarsa**

\[
Y_t=R+\gamma Q(S',A').
\]

- \(R\) là phần thưởng vừa nhận.
- \(S'\) là trạng thái vừa đi tới.
- \(A'\) là hành động kế tiếp được chọn.
- \(Q(S',A')\) là ước lượng cho phần tương lai nếu tiếp tục theo lựa chọn đó.
- \(\gamma\) làm giảm trọng số của phần tương lai.

Em cộng phần thưởng vừa nhận với phần tương lai đã chiết khấu, rồi dùng kết quả sửa ô hiện tại.

**Q-learning**

\[
Y_t=R+\gamma\max_{a'}Q(S',a').
\]

Em vẫn dùng phần thưởng vừa nhận và hệ số chiết khấu, nhưng xét tất cả hành động hợp lệ ở trạng thái kế tiếp và lấy giá trị lớn nhất. Vì vậy em không cần biết hành động kế tiếp thực sự được chọn là gì.

Khung quanh \(A'\) và \(\max_{a'}\) giúp em nhận ra điểm khác nhau.

**Chỗ còn thiếu:** nghĩa của \(R,\gamma,S',A'\), cũng như việc chuyển từ ký hiệu có chỉ số thời gian sang ký hiệu có dấu phẩy trên, **không rút ra được từ trang chiếu** L06-5-02 nếu em chỉ đọc riêng bảng này. Các mạch trước đã dạy đầy đủ.

#### Quan hệ giữa hai chính sách — L06-5-00, L06-5-01

Em hiểu \(b\) là chính sách sinh dữ liệu, còn \(\pi\) là chính sách được đánh giá hoặc được học.

Khi hai chính sách trùng nhau, tác tử học về chính sách mình đang sử dụng. Khi chúng khác nhau, dữ liệu có thể đến từ một chính sách trong khi mục tiêu học hướng tới chính sách khác.

Tuy nhiên, đọc câu “Q-learning có \(b\ne\pi\)” ở L06-5-01, em dễ hiểu rằng hai chính sách bắt buộc phải khác nhau. Điều kiện để chúng có thể trùng nhau **không rút ra được từ trang chiếu** này.

#### Cải thiện chính sách — L06-5-03

\[
v_{\pi'}\ge v_\pi.
\]

Em hiểu rằng giá trị của chính sách mới không thấp hơn giá trị của chính sách cũ tại mỗi trạng thái, nếu chính sách cũ là ε-mềm và chính sách mới là ε-tham lam theo giá trị hành động đúng của chính sách cũ.

Điều em chưa thấy ngay là tại sao phải giữ cùng mức thăm dò và tại sao có thể áp dụng lập luận cực đại không nhỏ hơn trung bình cho phần xác suất còn lại.

#### Hội tụ — L06-5-03

\[
Q_t\longrightarrow q_*.
\]

Em hiểu rằng khi số lần học tăng lên, các ô trong bảng tiến tới giá trị hành động tối ưu.

- Sarsa cần tiếp tục thử mọi cặp vô hạn lần và ngày càng ưu tiên hành động tham lam.
- Q-learning cần mọi cặp được cập nhật vô hạn lần.
- Cả hai cần lịch bước học theo từng cặp để ảnh hưởng của giá trị ban đầu và nhiễu mẫu giảm dần.

Ý thứ hai đã có bằng lời trên L06-5-03. Hai thành phần của GLIE và ý nghĩa của điều kiện Robbins–Monro **không rút ra được từ trang chiếu** L06-5-02, L06-5-03 nếu em quên các trang L06-2-16 và L06-3-07.

#### Bước học trong câu tự kiểm tra — L06-5-05

\[
\alpha=\frac1{N(s,a)}.
\]

Em hiểu là ô nào đã được cập nhật nhiều lần thì mỗi mẫu mới làm thay đổi ô đó ít hơn. Lịch này thỏa điều kiện Robbins–Monro theo từng cặp khi cặp ấy được cập nhật vô hạn lần.

Nhưng lịch bước học này không tự làm cho chính sách trở thành tham lam trong giới hạn. Đây là điểm em cần nhận ra để trả lời câu thứ nhất.

---

## 2. Nhận định chung sau chỉnh sửa

Tôi chấm theo tám ảnh đính kèm, dùng `mach.md` để kiểm công thức và thứ tự hiện dần, `cac-mach-khac.md` để xác định kiến thức đã học và `nhan-xet-truoc.md` để đối chiếu các đề xuất. [Bản trên website](https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/5) có cấu trúc khác, trong đó phần Tổng kết mang số 7. Tôi ưu tiên bản đính kèm theo yêu cầu.

**Bản này tiến bộ rõ nhất ở L06-5-01 – L06-5-03.** Sinh viên đã có thể nhận ra ba thuật toán dùng chung một khung cập nhật, phân biệt dữ liệu của từng phương pháp và tìm được lý do ngắn cho các kết quả chính.

Tuy nhiên, L06-5-04 có một bước lùi đáng kể. Trang đã bổ sung trường hợp hai hành vi khác nhau và giống nhau, nhưng lại dùng trực tiếp số của ví dụ, đồng thời bỏ điều kiện “tại điểm dừng” đã có ở phiên bản trước.

Ba việc cần ưu tiên nhất là:

1. **L06-5-04:** khôi phục câu trả lời định tính, đầy đủ điều kiện, giải thích tại sao thăm dò làm thay đổi lựa chọn.
2. **L06-5-01, L06-5-02:** biến nội dung “đọc gì, sửa gì” thành hình có thể tự kể lại, đồng thời làm rõ thời điểm cập nhật của Monte Carlo.
3. **L06-5-05:** sửa câu vách đá để sinh viên có thể suy luận từ giả thiết đã cho.

## 3. Đối chiếu từng đề xuất của lần trước

### 3.1. Những đề xuất đã thực hiện tốt

- **L06-5-00 — Ý đồ của mạch.** Bốn dòng khóa vẫn được giữ đúng vai trò. Dòng về quan hệ \(b=\pi\) nêu rõ quan hệ tổng quát–riêng. Không cần thêm câu dẫn.
- **L06-5-01 — Liên kết ví dụ–toán.** Đã bổ sung nghĩa của \(b\) và \(\pi\). Sinh viên có thể đọc quan hệ giữa hai chính sách ngay tại trang này.
- **L06-5-02 — Liên kết ví dụ–toán.** Đã thêm chú giải cho sai số và hai khung trong các mục tiêu một bước. Đây là sửa đổi trực tiếp, có ích.
- **L06-5-02 — Bảng phương pháp và giới hạn.** Đã đưa giới hạn của biểu diễn dạng bảng vào hàng Q-learning, thống nhất với sơ đồ neo. Hai giới hạn trước tiếp tục dẫn được tới hai cải tiến.
- **L06-5-03 — Cân bằng trực giác–chứng minh.** Đã bổ sung lý do cho cả ba hàng từng thiếu. Trang hiện có nhiệm vụ riêng rõ hơn so với bảng phương pháp.
- **L06-5-03 — Liên kết ví dụ–toán.** Đã diễn giải độ phủ bằng việc mọi cặp được cập nhật vô hạn lần.
- **L06-5-04 — Trả lời câu hỏi trung tâm.** Đã thêm lý do phải thăm dò qua cụm “tham lam bị kẹt”.
- **L06-5-06, L06-5-07.** Giữ bố cục bài tập về nhà và tài liệu tham khảo hợp lý. Không có mã nội bộ hoặc tên bài sau trên mặt trang.

### 3.2. Những đề xuất mới thực hiện một phần

**L06-5-01 — Vòng điều khiển chung.**

Đã có câu mô tả vòng chung. Sinh viên nhận ra các thao tác chọn hành động, tương tác và cập nhật. Tuy nhiên, chưa có mũi tên quay từ bảng vừa sửa về chính sách, và cách viết hiện tại dễ làm người đọc hiểu cả ba phương pháp đều cập nhật ngay sau mỗi chuyển.

**L06-5-01 — Hình minh họa mục tiêu đọc gì.**

Đã thêm bảng nhỏ phân biệt “cả lượt”, “ô đã chọn”, “ô lớn nhất”. Ý tưởng đã có, nhưng phần hình vẫn gồm ba khối thuật toán gần như rỗng. Người học phải di chuyển mắt giữa sơ đồ và bảng chữ để ghép thông tin.

**L06-5-02 — Chú giải công thức.**

Đã thêm tên sai số nhưng chưa diễn giải tác dụng của bước học. \(G_t\) chưa được gọi là lợi tức. Chú giải về bước học lấy trung bình của Monte Carlo ở bản trước cũng đã bị bỏ.

**L06-5-03 — Diễn giải các giả thiết.**

Độ phủ đã được diễn giải. GLIE và Robbins–Monro vẫn chỉ xuất hiện dưới dạng tên. Hàng Monte Carlo với GLIE đã có lý do, nhưng cách viết “ô trộn nhiều chính sách” chưa chỉ rõ đối tượng được trộn là các **lợi tức** thu được qua những chính sách khác nhau.

**L06-5-05 — Câu hỏi vách đá.**

Đã bổ sung thông tin lối sát vách ngắn hơn và lối xa dài hơn, đúng theo đề xuất trước. Tuy nhiên, bản thân đề xuất trước còn thiếu một giả thiết quan trọng. Phần 6 dưới đây phân tích cụ thể.

### 3.3. Những đề xuất chưa thực hiện hoặc bị lùi

- **L06-5-01 — Mạch dẫn dắt.** Cạnh đầu vẫn ghi “cần giá trị từng cặp”, chưa kết nối với giới hạn “tham lam bị kẹt” ở sơ đồ mở đầu L06-1-04.
- **L06-5-01 — Ý đồ của mạch.** Chưa thể hiện trực quan vai trò bài toán, thuật toán chính và hai cải tiến.
- **L06-5-03 — Mạch dẫn dắt.** Hai hàng đầu của bảng vẫn thiếu đường phân cách trên ảnh.
- **L06-5-04 — Trả lời câu hỏi trung tâm.** Đã bỏ cụm “tại điểm dừng”. Cặp trường hợp thăm dò nhiều và ít được thể hiện bằng hai phân số cụ thể, trái yêu cầu tổng kết định tính TB32.
- **L06-5-02, L06-5-03 — Liên kết ví dụ–toán.** Chưa giải quyết triệt để mật độ ký hiệu nội dòng và cách giải thích ký hiệu trong bảng.

Nhìn chung, nhiều nhận xét cũ đã được tiếp thu chính xác. Phần chưa đạt tập trung vào **cách sinh viên nhìn thấy cơ chế hoạt động và điều kiện của kết luận**, hơn là sự thiếu hụt nội dung thuật toán.

---

## 4. Kiểm trình tự NT-RL-14 theo một bài toán, mười bước

Tệp `cac-mach-khac.md` có 64 trang thuộc bốn mạch đầu. Cộng tám trang Tổng kết thành **72 trang, năm mạch**. Bài đã chạm trần số trang. Toàn bộ đề xuất dưới đây đều thực hiện được bằng cách thay nội dung hoặc bố trí lại trong tám trang hiện có.

### 4.1. Đối chiếu mười bước

1. **Bài toán — đạt.** L06-1-02, L06-1-05 và L06-1-11 xác định giới hạn của dự đoán, sự phụ thuộc vào hàm động lực khi cải thiện theo giá trị trạng thái và mục tiêu điều khiển phi mô hình. Bìa L06-1-01 không có câu luận điểm. Trang vấn đề trung tâm tuân thủ ngoại lệ NT11.

2. **Ví dụ — đạt.** L06-1-06 dùng đúng xe đua, hai lượt của Bài 05 và cùng hệ số chiết khấu. Các lượt được sử dụng lại xuyên suốt phần lõi.

3. **Ứng dụng có nguồn — đạt.** L06-1-10 đứng sau ví dụ và trước phần phân tích tính chất, dù mã trang không tăng tuần tự. Có tên hệ thống, cách điều khiển và nguồn tương ứng.

4. **Tính chất — đạt.** L06-1-07 – L06-1-09 và L06-2-01 – L06-2-09 lần lượt cho thấy vì sao cần giá trị hành động, vì sao phải thăm dò, quan hệ giữa ε-tham lam và ε-mềm, cùng tính chất cải thiện chính sách.

5. **Ý tưởng và một cập nhật tính tay — đạt.** L06-2-10, L06-2-11 chuyển từ đánh giá chính sách sang điều khiển bằng lợi tức từng cặp, có một phép cập nhật cụ thể.

6. **Listing thuật toán chính — đạt về trình tự.** L06-2-12 có thủ tục điều khiển và các thủ tục con được gọi tên. Sinh viên có thể theo dõi việc chọn hành động, sinh lượt, tính lợi tức và cập nhật.

7. **Chạy tay hiện dần — đạt.** L06-2-13, L06-2-14 đặt ngay sau listing. Từng lần ghé hiện dần, có cặp lặp lại và có sự thay đổi hành động được ưu tiên sau lượt thứ hai.

8. **Cài đặt — đạt.** L06-2-15 nêu các điểm dễ sai khi xử lý đồng hạng, lần ghé đầu và lượt bị cắt.

9. **Đánh giá — đạt.** L06-2-16 – L06-2-19 có GLIE, điểm dừng với ε cố định, phạm vi của kết luận hội tụ, độ chệch, phương sai và chi phí.

10. **Các cải tiến — đạt về vòng rút gọn.**
   - Sarsa, L06-3-01 – L06-3-10, bắt đầu bằng thời gian chờ cụ thể và trường hợp lượt không kết thúc, sau đó có ý tưởng, listing, chạy tay và đánh giá.
   - Q-learning, L06-4-01 – L06-4-12, bắt đầu bằng chênh lệch giữa lựa chọn của Sarsa và lựa chọn tối ưu, rồi đổi mục tiêu, chạy lại hai lượt và so sánh kết quả.

Các câu hỏi nhanh ở L06-1-08, L06-2-20, L06-3-11 và L06-4-13 đều có mặt. Các bài tập cuối mạch thuật toán nằm ở L06-2-21, L06-3-12 và L06-4-14. Bài tập tổng hợp L06-4-15 có hai trang lời giải L06-4-16, L06-4-17, đúng vị trí cuối mạch nội dung cuối.

### 4.2. Điểm trừ về trình tự thuộc mạch 5

**L06-5-01 — Mạch dẫn dắt.** Sơ đồ đã tái hiện đúng thứ tự thuật toán nhưng chưa tái hiện đầy đủ bước tính chất. Từ việc cần giá trị từng cặp, sinh viên chưa thấy vì sao phải dùng chính sách có thăm dò. Nên đưa cả hai yêu cầu vào phần đầu của sơ đồ.

**L06-5-02 → L06-5-03 → L06-5-04 — Mạch dẫn dắt.** L06-5-03 đã có thêm lý do, vì vậy mức lặp giảm so với lần trước. Tuy nhiên, ba trang vẫn lần lượt nhắc cùng bộ điều kiện mà chưa phân công thật rõ:

- L06-5-02 nên giúp chọn quy tắc cập nhật.
- L06-5-03 nên giúp kiểm giả thiết và giải thích kết quả.
- L06-5-04 nên giúp quyết định chọn thuật toán và chính sách trong từng tình huống.

**L06-5-04 → L06-5-05 — Mạch dẫn dắt.** Trang kết luận còn dựa vào số của xe đua, sau đó chuyển sang bài toán vách đá. Thiếu một kết luận định tính làm cầu nối cho việc vận dụng sang tình huống mới.

Đây là ba điểm trừ về dẫn dắt của phần được chấm. Tôi không trừ điểm mạch 5 cho các vấn đề thuộc phạm vi biên soạn riêng của những mạch khác.

---

## 5. Nhận xét và đề xuất theo trang

### L06-5-00 — Trang tiêu đề mạch

**Đạt yêu cầu NT-RL-18.**

Bốn cụm đều nêu kiến thức có thể nắm được sau mạch. Dòng thứ hai nhắc đúng quan hệ tổng quát–riêng, dòng cuối định hướng sinh viên phân biệt chính sách được học với hành vi thăm dò.

Không cần thêm dòng dẫn hay câu hỏi.

### L06-5-01 — Chuỗi ba thuật toán

**Tiêu chí bị trừ: Ý đồ của mạch, Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là trang có tiềm năng cải thiện trực quan lớn nhất.

#### a. Đưa bảng nhỏ vào chính sơ đồ

Trong ảnh hiện tại, ba khối thuật toán có nhiều khoảng trống, trong khi phía dưới phải đặt thêm một bảng so sánh. Có thể bỏ bảng nhỏ và dùng khoảng trống trong từng khối.

**Hình đề xuất:**

- **Khối điều khiển phi mô hình:** hai ô chậm, nhanh ở trạng thái Mát. Cả hai chưa có giá trị đáng tin cậy. Ghi rõ “Chưa biết giá trị hành động”.
- **Khối Monte Carlo:** dải các phần thưởng nối tới nút kết thúc. Một đường gom từ dải thưởng về ô cần cập nhật. Chú thích “Dùng lợi tức cuối lượt”.
- **Khối Sarsa:** hàng Nóng gồm hai ô chậm và nhanh. Ô nhanh có viền đứt vì hành vi đã chọn nhanh. Mũi tên đọc giá trị trỏ vào ô nhanh.
- **Khối Q-learning:** dùng lại chính hàng Nóng trên. Ô nhanh vẫn có viền đứt, ô chậm cao hơn được tô vàng. Mũi tên đọc giá trị trỏ vào ô chậm.

Chú giải chung của hai khối cuối ghi rõ viền đứt biểu thị hành động được chọn, nền vàng biểu thị giá trị lớn nhất.

Hình này dùng lại tình huống đã học ở L06-4-04 mà không đưa số của ví dụ vào Tổng kết. Sinh viên có thể chỉ tay vào hình và giải thích vì sao hai thuật toán đọc hai ô khác nhau.

#### b. Vẽ khép kín vòng điều khiển

Thay câu “Vòng chung: chọn ε-tham lam theo Q, tương tác, sửa ô vừa đi” bằng một vòng mũi tên có các nút:

- Chọn theo bảng hiện tại.
- Tương tác có thăm dò.
- Tính mục tiêu.
- Cập nhật bảng.

Mũi tên cuối quay về nút chọn hành động.

Trong khối Monte Carlo ghi “sau lượt”, trong hai khối còn lại ghi “sau mỗi chuyển”. Như vậy hình vừa thể hiện điểm chung, vừa tránh gây hiểu sai thời điểm cập nhật.

#### c. Sửa cạnh đầu và phân biệt hai chính sách

Cạnh đầu nên nối lại hai tính chất đã dạy:

> Cần giá trị từng cặp và phải thăm dò.

Có thể dùng các nhãn ngắn “Bài toán”, “Thuật toán chính”, “Cải tiến” để phân biệt vai trò của bốn khối.

Câu về chính sách nên sửa thành:

> Chính sách hành vi sinh dữ liệu. Monte Carlo và Sarsa học chính sách đang dùng. Q-learning có thể học chính sách đích khác chính sách hành vi.

Cách diễn đạt này tránh ngụ ý Q-learning bắt buộc có \(b\ne\pi\). Quan hệ \(b=\pi\) đã được nêu trên L06-5-00.

#### d. Làm chính xác giới hạn chung

Câu “một ô không học từ dữ liệu của ô khác” có thể khiến sinh viên thắc mắc ngay khi nhìn mục tiêu Sarsa và Q-learning, bởi hai mục tiêu này đều đọc giá trị của ô khác.

Giới hạn cần nhấn mạnh là **không có khả năng khái quát hóa trực tiếp giữa các cặp trong biểu diễn dạng bảng**.

Nên thay bằng câu dễ kiểm chứng hơn:

> Mỗi lần cập nhật chỉ sửa ô của cặp đã thực hiện.

Hoặc, nếu muốn nhấn mạnh nhu cầu dữ liệu:

> Mỗi cặp cần được thử để có ước lượng riêng.

### L06-5-02 — Bảng ba phương pháp

**Tiêu chí bị trừ: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.**

Bảng hiện có đủ năm cột cần thiết. Công thức chung phía trên giúp tránh viết lại ba lần quy tắc cập nhật. Ba lượt bấm tương ứng với ba phương pháp cũng hợp lý.

Cần sửa bốn điểm.

#### a. Cho người học thấy ô được sửa và ô được đọc

Trong công thức chung, đặt chú thích ngay dưới các thành phần tương ứng:

\[
\underbrace{Q(S_t,A_t)}_{\text{ô được sửa}}
\leftarrow
\underbrace{Q(S_t,A_t)}_{\text{ước lượng cũ}}
+\alpha
\underbrace{\bigl[Y_t-Q(S_t,A_t)\bigr]}_{\text{sai số}}.
\]

Dòng giải thích có thể rút còn:

> Bước học quyết định phần sai số dùng để sửa ô.

Giữ hai khung trong bảng và đổi chú giải thành:

> Khung đánh dấu cách chọn giá trị kế tiếp.

Cách viết này chính xác hơn “khung: ô kế tiếp được đọc”, bởi \(\max_{a'}\) là phép chọn giá trị lớn nhất.

#### b. Bổ sung nghĩa của mục tiêu Monte Carlo

Thay ô chỉ chứa \(G_t\) bằng “Lợi tức \(G_t\)”.

Đổi dữ liệu dùng từ “cả lượt” thành “lượt đã kết thúc”. Nếu còn chỗ, thêm “lần ghé đầu” để phân biệt đúng biến thể Monte Carlo của bài.

Ở cột bảo đảm, cần giữ điều kiện **ε cố định** cùng với điều kiện bảng ổn định. Hiện sinh viên phải đọc sang L06-5-03 mới thấy đủ hai điều kiện này.

#### c. Làm cho hai hàng một bước tự giải thích được

Có thể thay hai bộ ký hiệu ở cột dữ liệu bằng lời:

- Sarsa dùng một chuyển và hành động kế tiếp.
- Q-learning dùng một chuyển.

Giữ công thức ở cột mục tiêu. Phần chữ ở cột dữ liệu sẽ trực tiếp giải thích tại sao Sarsa cần thêm một hành động. Đồng thời giảm mật độ công thức nội dòng.

#### d. Thống nhất ý nghĩa của cột giới hạn

Đề nghị ba cách diễn đạt:

- Monte Carlo phải chờ lượt kết thúc.
- Sarsa với ε cố định học cả ảnh hưởng của thăm dò.
- Q-learning dạng bảng cần dữ liệu cho từng cặp.

Hai hàng đầu cho thấy động lực sinh ra cải tiến kế tiếp. Hàng cuối nêu giới hạn chung còn lại của phương pháp dạng bảng.

**Về hình thức:** hàng Q-learning hiện bị ngắt tên thành hai dòng, phần giới hạn xuống ba dòng và sát chân trang. Nên tận dụng việc rút gọn cột dữ liệu để mở rộng cột thuật toán và giới hạn, giữ nguyên cỡ chữ.

### L06-5-03 — Kết quả chính và điều kiện hội tụ

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Mạch dẫn dắt.**

Đây là trang tiến bộ nhiều nhất so với phiên bản trước. Tuy nhiên, lý do ngắn phải đủ chính xác để sinh viên có thể dùng khi giải bài.

#### a. Cải thiện ε-tham lam

Điều kiện đúng đã gần đầy đủ. Nên nhấn mạnh chính sách cũ và chính sách mới dùng cùng mức ε trong phạm vi của mệnh đề L06-2-07.

Thay lý do “cực đại ≥ trung bình” bằng:

> Giữ phần chọn đều, dành phần còn lại cho cực đại.

Sinh viên nhờ đó nhớ lại đúng thao tác chứng minh ở L06-2-08 và hiểu vì sao giả thiết ε-mềm quan trọng.

#### b. Điểm dừng khi ε cố định

Cụm “chọn đều thuộc môi trường” còn khó hiểu. Người học có thể tự hỏi môi trường đã thay đổi khi nào.

Nên viết:

> Coi phần chọn đều là ngẫu nhiên của môi trường.

Kết luận nên nói rõ đối tượng tối ưu là **chính sách ε-mềm**, tránh nhầm với chính sách tối ưu không bị ràng buộc.

#### c. Điều khiển Monte Carlo dưới GLIE

Đã khôi phục lý do về việc trộn chính sách. Nên đổi thành:

> Chưa có bảo đảm tổng quát. Một ô gộp lợi tức từ nhiều chính sách.

Cách viết này phân biệt được ba việc thường bị sinh viên nhầm lẫn:

- Học phần không sử dụng một định lý hội tụ tổng quát.
- Trung bình lợi tức được thu thập dưới các chính sách thay đổi.
- Điều đó chưa đủ để kết luận thuật toán không hội tụ.

Cột giả thiết của hàng này đang ghi dấu gạch ngang. Nên đưa GLIE từ tên hàng sang cột giả thiết, để người đọc thấy rõ trường hợp đang xét.

#### d. Hội tụ Sarsa và Q-learning

Cần ưu tiên giữ các điều kiện sau, vốn đã có ở L06-3-08 và L06-4-09:

- MDP hữu hạn, động lực cố định và hệ số chiết khấu nhỏ hơn một theo giả thiết chung của bài.
- Robbins–Monro theo từng cặp.
- Sarsa có GLIE, bao gồm thăm dò vô hạn mọi cặp và tham lam trong giới hạn.
- Q-learning có mọi cặp được cập nhật vô hạn lần.

Với Sarsa, cụm “mục tiêu về ô lớn nhất” dễ khiến sinh viên hiểu rằng sau một thời điểm thuật toán sẽ luôn chọn ô lớn nhất. Điều này không phù hợp với việc tiếp tục thăm dò vô hạn.

Nên diễn đạt:

> Sarsa ngày càng có khả năng chọn hành động tham lam.

Với Q-learning, nên dùng:

> Mục tiêu lấy mẫu toán tử Bellman tối ưu có tính co.

Hai câu cho thấy vì sao mỗi thuật toán tiến về cùng giá trị tối ưu bằng hai cơ chế khác nhau.

#### e. Bố trí lại bảng thay vì thêm chữ

Tôi đề nghị giữ ba cột hiện tại nhưng chia thành hai nhóm bằng đường kẻ ngang rõ ràng:

- Nhóm cải thiện chính sách và điểm dừng.
- Nhóm hội tụ khi quá trình học tiếp diễn.

Cho hàng cải thiện hiện trước, hàng ε cố định hiện tiếp, sau đó mới hiện hai trường hợp GLIE và hội tụ tối ưu. Hiện tại chỉ có hai lượt bấm, lượt thứ hai làm xuất hiện đồng thời ba hàng chứa nhiều kết luận khác nhau.

Việc chia lại các lượt bấm không làm tăng số trang hoặc số phần tử mới.

### L06-5-04 — Vấn đề trung tâm

**Tiêu chí bị trừ: Trả lời câu hỏi trung tâm, Mạch dẫn dắt, Cân bằng trực giác–chứng minh.**

Đây là trang cần sửa trước tiên.

Câu hỏi khớp nguyên văn L06-1-11. Tuy nhiên, câu trả lời hiện có bốn vấn đề.

1. **Vi phạm TB32.** Hai mức \(\tfrac23\) và \(\tfrac12\) được lấy trực tiếp từ xe đua. Chúng nên nằm ở L06-3-09, L06-4-10 và bài tập tổng hợp, nơi sinh viên có đủ dữ liệu để hiểu kết quả.

2. **Thiếu điều kiện tại điểm dừng.** Thành tích của hai chính sách tại điểm dừng khác với thành tích ở một bước bất kỳ trong quá trình học. Phiên bản trước đã có điều kiện này.

3. **Chưa giải thích sự khác biệt về hành vi.** Sarsa tính cả hậu quả của hành động thăm dò trong tương lai. Q-learning dùng giả định tiếp tục tham lam trong mục tiêu. Đây là nguyên nhân sinh viên cần mang sang câu vách đá.

4. **Câu cuối dễ gây hiểu lầm về tính riêng của Q-learning.** Bất kỳ bảng nào đã đạt \(q_*\) đều cho một chính sách tối ưu khi chọn tham lam. Điểm đặc biệt của Q-learning là có thể học \(q_*\) trong khi chính sách hành vi vẫn duy trì thăm dò, với các giả thiết hội tụ thích hợp.

#### Đề xuất thay toàn bộ bốn ý trả lời

Giữ nguyên hộp câu hỏi và bốn lượt bấm.

> **Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?
>
> - Học giá trị từng cặp và thăm dò để tránh mắc kẹt.
> - Với Robbins–Monro theo cặp, Sarsa (GLIE) và Q-learning (độ phủ) hội tụ về \(q_*\).
> - Tham lam theo \(q_*\) cho \(\pi_*\).
> - Ở điểm dừng trên xe đua, thăm dò nhiều có thể khiến Sarsa ưu tiên chậm và thu hơn. Thăm dò ít, cả hai ưu tiên nhanh.

Bản đề xuất xấp xỉ 79 đơn vị theo cách đếm mỗi công thức nội dòng là một, còn cần kiểm bằng bộ đếm chính thức. Các giả thiết chung về MDP được giữ ở trang trước.

Nếu chọn cách trình bày này, L06-5-03 phải giữ kết quả riêng về Monte Carlo với ε cố định và phạm vi của kết luận dưới GLIE.

#### Phương án trực quan nên ưu tiên

Có thể thay hai ý cuối bằng hình hai nhánh, sử dụng lại xe đua:

- Phần trên là một hàng Mát với hai hành động chậm và nhanh.
- Nhánh trái mang nhãn “Còn thăm dò”. Vẽ đường từ Mát qua Nóng đến Quá nhiệt, tô đậm đoạn có nguy cơ chọn nhanh khi đang Nóng. Đặt cạnh đó kết luận Sarsa có thể ưu tiên chậm để giảm rủi ro.
- Nhánh phải mang nhãn “Đã học giá trị tối ưu”. Vẽ lựa chọn nhanh ở Mát và chậm ở Nóng, với chú thích chọn tham lam khi tắt thăm dò.
- Chân hình ghi “Khi thăm dò ít, hai chính sách có thể cùng lựa chọn”.

Không cần số, xác suất hay phép tính mới. Hình này giải thích được sự khác biệt giữa đánh giá thành tích khi học và sử dụng chính sách sau khi học.

### L06-5-05 — Câu hỏi tự kiểm tra

**Tiêu chí bị trừ: Câu hỏi tự kiểm tra.**

Ba câu đã phủ được ba mục tiêu học tập khác nhau. Phần này có cả câu khái niệm lẫn vận dụng, rất đáng giữ.

#### Câu 1 — Tốt

Sinh viên cần nhận ra bước học theo số lần cập nhật đáp ứng điều kiện Robbins–Monro theo cặp, nhưng ε dương cố định không bảo đảm tham lam trong giới hạn.

Đáp án sinh viên phải có khả năng nêu:

- Không có bảo đảm chung rằng bảng Sarsa sẽ hội tụ về \(q_*\) trong trường hợp này.
- Nếu đạt điểm dừng phù hợp, bảng đánh giá chính sách ε-tham lam theo chính bảng đó.
- Theo kết quả đã học trong bài, đây là chính sách tốt nhất trong lớp ε-mềm đang xét.

Câu này kiểm tra đúng một nhầm lẫn phổ biến. Giữ nguyên ý.

#### Câu 2 — Đã rõ tình huống hơn nhưng vẫn thiếu giả thiết

Việc bổ sung “lối sát vách đá ngắn nhất, lối xa vách dài hơn” là đúng hướng.

Tuy nhiên, biết mức thăm dò cố định là \(0{,}1\) và ngã xuống bị phạt nặng vẫn chưa đủ để xác định chắc chắn Sarsa sẽ chọn lối xa.

Sinh viên còn thiếu thông tin về:

- Xác suất thăm dò dẫn tới ngã ở từng lối.
- Chi phí đi thêm khi chọn lối xa.
- Mức phạt tương đối so với lợi ích của việc đi đường ngắn.

Một lối xa rất dài vẫn có thể kém hơn về lợi tức kỳ vọng, dù lối sát vách có rủi ro. Mức ε làm thay đổi lựa chọn trong xe đua cũng không thể áp dụng nguyên xi cho môi trường khác.

**Đề xuất sửa câu hỏi:**

> Lối sát vách tối ưu khi không thăm dò. Khi còn thăm dò, lối xa cho lợi tức kỳ vọng cao hơn. Ở điểm dừng, Sarsa và Q-learning ưu tiên lối nào?

Đáp án dự kiến là Sarsa ưu tiên lối xa, Q-learning học chính sách tham lam ưu tiên lối sát vách, với điều kiện hội tụ của bài. Hành vi Q-learning khi còn thăm dò vẫn có thể chịu phạt.

Câu sửa bảo đảm sinh viên phải vận dụng sự khác nhau giữa hai mục tiêu, không cần tính tay một ví dụ thứ hai.

Một phương án khác có giá trị phân loại cao hơn là giữ dữ kiện ban đầu và đổi câu cuối thành:

> Đã đủ dữ kiện để kết luận Sarsa chọn lối xa chưa? Vì sao?

Phương án này đặc biệt phù hợp với mục tiêu kiểm tra khả năng nhận ra giả thiết bị thiếu.

#### Câu 3 — Tốt, nên chỉ rõ loại dữ liệu

Cụm “Có chuyển cũ do chính sách khác sinh” vẫn hơi cụt. Có thể sửa thành:

> Chỉ có bộ bốn từ chính sách khác. Thuật toán nào dùng được ngay?

Trong ba thuật toán chính, Q-learning dùng được mẫu chuyển này vì mục tiêu không cần hành động tiếp theo do chính sách sinh dữ liệu lựa chọn.

Nếu muốn kiểm tra sâu hơn, yêu cầu sinh viên giải thích vì sao việc sử dụng được một mẫu chuyển cũ chưa bảo đảm hội tụ. Không cần thêm câu thứ tư.

#### Bản đề xuất gọn cho toàn trang

> **Câu hỏi:** Hãy nêu căn cứ cho mỗi câu trả lời.
>
> 1. Sarsa giữ ε dương, dùng bước học \(1/N(s,a)\). Có bảo đảm đạt \(q_*\) không? Nếu ổn định, bảng đánh giá chính sách nào?
> 2. Lối sát vách tối ưu khi không thăm dò. Khi còn thăm dò, lối xa cho lợi tức kỳ vọng cao hơn. Ở điểm dừng, mỗi thuật toán ưu tiên lối nào?
> 3. Chỉ có bộ bốn từ chính sách khác. Thuật toán nào dùng được ngay?

Bản này xấp xỉ trần 80, giữ ba lượt bấm. Có thể rút thêm phần hướng dẫn nếu bộ đếm chính thức báo vượt.

### L06-5-06 — Bài tập về nhà

**Đạt.**

Bảng tổ chức theo mạch và theo nguồn bài tập dễ sử dụng. Sinh viên tra được bài cần làm mà không phải tìm lại từng trang thuật toán.

Các số hiệu bài tập là thông tin cần thiết để tra cứu, không phải mã nội bộ bị cấm trên mặt trang.

Không cần thêm lời giải. Bài tập tổng hợp và lời giải đã đặt đúng vị trí ở cuối mạch 4.

### L06-5-07 — Tài liệu tham khảo

**Đạt.**

Các nguồn được phân biệt theo giáo trình, kết quả hội tụ và ứng dụng. Sinh viên có thể lần ngược từ tên thuật toán hoặc ứng dụng về nguồn tương ứng.

Liên kết “Bài tiếp theo” không nêu tên hay số hiệu bài sau. Giữ nguyên.

---

## 6. Kiểm các yêu cầu chung và ranh giới kiến thức

### 6.1. Khái niệm mới và kiến thức đã học

Mạch Tổng kết chủ yếu tổ chức lại kiến thức đã có. Không cần định nghĩa lại \(q_\pi\), \(q_*\), phương trình Bellman, Monte Carlo lần ghé đầu, TD(0) hoặc bước học.

Các chỗ tôi đề nghị bổ sung ở L06-5-02 và L06-5-03 là **nhắc nghĩa để đọc được bảng**, không yêu cầu mở lại một vòng định nghĩa, ví dụ và phi ví dụ.

Quan hệ tham lam là trường hợp ε bằng không đã được nêu ở L06-2-05. Quan hệ học theo chính sách là trường hợp hai chính sách trùng nhau đã có ở L06-4-02 và được nhắc lại đúng ở L06-5-00.

Điểm cần sửa còn lại là tránh biến trường hợp thường gặp của Q-learning thành điều kiện bắt buộc \(b\ne\pi\) trên L06-5-01.

### 6.2. Điều kiện hội tụ và so sánh thuật toán

Ba phân biệt cần giữ rõ trong bản cuối:

- **L06-5-02, L06-5-03 — Bảng phương pháp và giới hạn.** Điểm dừng của Monte Carlo với ε cố định là kết luận có điều kiện. Không diễn đạt thành định lý hội tụ tổng quát khi dùng GLIE.
- **L06-5-03 — Cân bằng trực giác–chứng minh.** Sarsa cần cả hai thành phần của GLIE và Robbins–Monro theo cặp. Q-learning cần độ phủ và Robbins–Monro theo cặp trong phạm vi giả thiết chung của bài.
- **L06-5-04 — Trả lời câu hỏi trung tâm.** Phải phân biệt giá trị tối ưu của chính sách đích với lợi tức của hành vi đang thăm dò. Không đưa ra thứ hạng tuyệt đối giữa Sarsa và Q-learning.

### 6.3. Mật độ chữ, công thức và lượt bấm

Từ `mach.md`, có thể kiểm sơ bộ số khối TeX nội dòng như sau:

- L06-5-01 có 5 khối.
- L06-5-02 có 11 khối nếu tính cả các ô bảng.
- L06-5-03 có 5 khối.
- L06-5-04 có 7 khối.
- L06-5-05 có 2 khối.

Đây là số khối TeX trong tệp, chưa phải kết quả chính thức của `deck_lint.py`. Thư mục được cung cấp không có công cụ kiểm đó.

**L06-5-03 — Liên kết ví dụ–toán.** Ngay theo cách đếm sơ bộ, trang này có khoảng 84 đơn vị chữ và công thức, sát hoặc vượt trần 80. Hình chụp cũng cho thấy cột giả thiết và cột lý do khá dày.

**L06-5-04 — Liên kết ví dụ–toán.** Hai phân số của ví dụ và các lần lặp lại \(q_*\) làm tăng mật độ ký hiệu. Bản thay thế ở mục 5 giải quyết đồng thời vấn đề này và yêu cầu TB32.

**L06-5-02 — Bảng phương pháp và giới hạn.** Nên giữ các công thức mục tiêu, rút gọn cột dữ liệu bằng lời và chuyển các chú giải cần thiết vào công thức hiển thị chung. Không thu nhỏ chữ.

Các trang còn lại không có vấn đề rõ ràng về số mục danh sách hay số công thức hiển thị. L06-5-02, L06-5-04 và L06-5-05 đã tổ chức hiện dần hợp lý. L06-5-03 cần chia nhỏ lượt bấm thứ hai.

## 7. Thứ tự ưu tiên chỉnh sửa

**Ưu tiên 1 — L06-5-04, Trả lời câu hỏi trung tâm.** Bỏ số của ví dụ, khôi phục điều kiện tại điểm dừng, nêu quan hệ giữa mức thăm dò và lựa chọn của hai thuật toán.

**Ưu tiên 2 — L06-5-05, Câu hỏi tự kiểm tra.** Cho đủ giả thiết để suy ra đáp án câu vách đá hoặc chuyển chính sự thiếu giả thiết thành nội dung cần kiểm tra.

**Ưu tiên 3 — L06-5-01, Ý đồ của mạch và Mạch dẫn dắt.** Tích hợp bảng “đọc gì” vào ba khối thuật toán, khép kín vòng điều khiển và phân biệt thời điểm cập nhật.

**Ưu tiên 4 — L06-5-02, Bảng phương pháp và giới hạn và Liên kết ví dụ–toán.** Gọi tên lợi tức, diễn giải bước học, phân biệt ô được đọc với ô được sửa, làm chính xác giới hạn của biểu diễn dạng bảng.

**Ưu tiên 5 — L06-5-03, Cân bằng trực giác–chứng minh.** Giữ các lý do vừa bổ sung nhưng diễn đạt rõ cơ chế, khôi phục giả thiết cần thiết và phân nhóm kết quả bằng đường kẻ cùng lượt bấm.

Tất cả đều thực hiện được trong tám trang hiện tại.

## 8. Câu hỏi cho tác giả

Hai điểm dưới đây chưa được dùng để trừ điểm.

1. **L06-4-11, L06-5-02 — Phạm vi của Sarsa kỳ vọng.** Trong quy ước của học phần, Sarsa kỳ vọng có được xem là biến thể minh họa cho cách đọc hàng kế tiếp hay là một phương pháp phải có hàng riêng trong bảng Tổng kết? Tôi đang coi đây là biến thể, do bài xác định ba thuật toán chính và bảng hiện đã dày.

2. **L06-5-01 – L06-5-04 — Cách tính trần ký hiệu nội dòng.** Bộ đếm chính thức có tính các công thức toán trong ô bảng như các công thức nội dòng của đoạn văn không? Nếu tính, L06-5-02 cần bố trí lại đáng kể để đồng thời giữ đủ ba mục tiêu và các cột bắt buộc. Tôi chỉ chấm những khó khăn đọc hiểu quan sát được, chưa trừ thêm điểm vì vi phạm số lượng công thức trong ô bảng.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. Đã thấy mục đích, vòng chung và ba cách tính mục tiêu, nhưng còn phải dựa vào mạch trước để kể chính xác thời điểm cập nhật và cơ chế đổi chính sách ở L06-5-01. |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8. Đã có điều kiện hội tụ và lý do thăm dò, nhưng L06-5-04 lặp số của ví dụ, bỏ điều kiện tại điểm dừng và chưa giải thích sự khác nhau giữa hai hành vi. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Trình tự bài toán và hai vòng cải tiến đúng, L06-5-03 đã có vai trò giải thích riêng, còn thiếu liên kết từ tính chất tới sơ đồ neo và từ L06-5-04 sang câu vận dụng. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9. L06-5-02 đủ ba phương pháp và các cột bắt buộc, hai giới hạn đầu dẫn đúng tới cải tiến, nhưng giới hạn dạng bảng và điều kiện của Monte Carlo cần diễn đạt chính xác hơn. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Đã giải thích hai chính sách, sai số, khung và độ phủ, còn phải nhớ từ mạch trước nghĩa của lợi tức, các số hạng mục tiêu và một số điều kiện ở L06-5-02, L06-5-03. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L06-5-03 đã có lý do cho từng nhóm kết quả, nhưng phép giữ phần chọn đều và cơ chế hội tụ của Sarsa còn bị nén, L06-5-04 chưa giải thích trực giác về rủi ro thăm dò. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9. Có cả câu khái niệm và vận dụng, ba câu kiểm ba phân biệt hữu ích, nhưng câu vách đá ở L06-5-05 vẫn chưa đủ giả thiết để xác định chắc chắn lựa chọn của Sarsa. |
