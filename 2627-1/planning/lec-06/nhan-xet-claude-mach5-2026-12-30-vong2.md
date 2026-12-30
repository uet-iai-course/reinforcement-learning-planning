# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 8 trang (L06-5-00, L06-5-01, L06-5-02, L06-5-03, L06-5-04, L06-5-05, L06-5-06, L06-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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
# Nhận xét bản đã sửa: Bài 06, mạch 5 "Tổng kết" (L06-5-00 … L06-5-07)

Tôi đã đọc 8 ảnh trong `trang/`, dùng `mach.md` để đọc chính xác công thức và đối chiếu với `nhan-xet-truoc.md`. Tệp `cac-mach-khac.md` chỉ dùng để biết sinh viên đã học gì. Chỉ mạch 5 được chấm.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Bài toán của bài: không biết hàm động lực $p$, chỉ có các lượt tương tác, thì tìm chính sách tốt thế nào. Khối đầu của L06-5-01 cho thấy hai hành động chậm, nhanh có giá trị "chưa biết". Mạch xếp ba thuật toán thành một chuỗi: Monte Carlo, rồi Sarsa (vì Monte Carlo "chờ hết lượt"), rồi Q-learning (vì Sarsa với ε cố định "học giá trị thăm dò"). Cả ba có chung giới hạn "một ô không học từ dữ liệu của ô khác". Tiếp theo, L06-5-02 cho thấy ba thuật toán dùng chung một khung cập nhật bảng $Q$ và chỉ khác mục tiêu. L06-5-03 nêu mỗi kết quả cần giả thiết gì, L06-5-04 trả lời câu hỏi trung tâm, L06-5-05 cho câu tự kiểm tra.

Chưa kể lại được:
- **Vì sao phải thăm dò** (chọn tham lam thì kẹt ở hành động đã thử): không rút ra được từ trang chiếu (L06-5-01, L06-5-04). Trang chỉ nói ε-tham lam "không làm giảm giá trị", không nói vì sao phải dùng nó.
- **Vòng điều khiển**: chọn hành động ε-tham lam theo bảng hiện tại → tương tác → sửa ô → chính sách đổi theo. Không rút ra được từ trang chiếu (L06-5-01 → L06-5-04). Không trang nào nói hay vẽ vòng này. Chỉ hàng 2 của L06-5-03 gợi ý qua cụm "ε-tham lam theo giá trị của chính nó".

### 1.2. Từng phương pháp

**Cải thiện ε-tham lam** (L06-5-03, hàng 1)
- **Ý tưởng:** chính sách mới ε-tham lam theo giá trị đúng của chính sách cũ thì không kém chính sách cũ, vì cực đại không nhỏ hơn trung bình. Với ε = 0, đây là cải thiện tham lam.
- **Từng bước:** phần chọn đều giữ nguyên, phần còn lại dồn vào hành động có giá trị lớn nhất. Không rút ra được từ trang chiếu (L06-5-03): trang không nhắc cách chia xác suất.
- **Vì sao cần:** để vừa cải thiện chính sách vừa giữ thăm dò. Phần "vừa giữ thăm dò" không rút ra được từ trang chiếu.

**Điều khiển Monte Carlo**
- **Ý tưởng:** ô của mỗi cặp được kéo về lợi tức của cả lượt, với bước học $1/N$, tức lấy trung bình.
- **Từng bước:** chạy hết lượt, lấy lợi tức sau mỗi cặp, sửa ô của cặp đó.
  - Chữ $G_t$ là "lợi tức": không rút ra được từ trang chiếu (L06-5-02). Trên trang chỉ có ký hiệu.
  - Hành động được chọn ε-tham lam theo bảng hiện tại: không rút ra được từ trang chiếu.
- **Vì sao giải được bài toán:** chỉ dùng thưởng quan sát được, không cần $p$.
- **Bảo đảm:** với ε cố định, nếu bảng ổn định thì được chính sách ε-mềm tốt nhất. Với GLIE thì "không nêu định lý".
  - **Vì sao chưa có định lý** (một ô gộp lợi tức của nhiều chính sách): không rút ra được từ trang chiếu (L06-5-03). Bản trước có câu này ở L06-5-01; bản này đã bỏ.

**Sarsa**
- **Ý tưởng:** thay lợi tức cả lượt bằng thưởng một bước cộng γ nhân ô của cặp kế tiếp.
- **Từng bước:** thực hiện hành động, thấy thưởng và trạng thái mới, lấy ô của hành động kế tiếp, tính mục tiêu, sửa ô của cặp vừa làm.
  - Khung quanh $A_{t+1}$ nghĩa là "hành động kế tiếp đã chọn, và sẽ được thực hiện": không rút ra được từ trang chiếu (L06-5-02). Khung không có chú giải.
- **Khác Monte Carlo:** cập nhật sau mỗi "bộ năm", không chờ hết lượt.
- **Bảo đảm:** với GLIE thì bảng về $q_*$. Với ε cố định thì bảng ổn định cho chính sách ε-mềm tốt nhất (L06-5-03).

**Q-learning**
- **Ý tưởng:** lấy ô lớn nhất của hàng kế tiếp, không lấy ô của hành động đã chọn.
- **Vì sao giải được giới hạn của Sarsa:** mục tiêu không phụ thuộc bước thăm dò, nên chỉ cần độ phủ là bảng về $q_*$, kể cả khi ε cố định (L06-5-02, L06-5-04).
- **Học khác chính sách** (L06-5-01): Q-learning là học khác chính sách, Monte Carlo và Sarsa là học theo chính sách.
  - $b$ là chính sách hành vi sinh dữ liệu, $\pi$ là chính sách đích được học: không rút ra được từ trang chiếu (L06-5-01). Câu "$b=\pi$" dùng hai ký hiệu chưa được nhắc nghĩa.
- **Giới hạn:** tại điểm dừng, hành vi khi học thu không hơn Sarsa (L06-5-02, L06-5-04).
  - **Vì sao** (hành vi ε-tham lam của Q-learning cũng là ε-mềm, nên không vượt chính sách ε-mềm tốt nhất): sinh viên phải tự ghép L06-5-03 với L06-5-04.
  - **Khi nào hai bên chọn như nhau, khi nào Sarsa chọn đường an toàn** (ε nhỏ hay lớn): không rút ra được từ trang chiếu (L06-5-04). Câu 2 ở L06-5-05 lại cần đúng ý này.

**Sarsa kỳ vọng** (đã học ở L06-4-11): không xuất hiện trong mạch 5.

### 1.3. Các công thức chính

**Khung cập nhật** $Q(S_t,A_t)\leftarrow Q+\alpha[Y_t-Q]$ (L06-5-02)
- Kể lại được: (1) ước lượng cũ, (2) bước học, (3) mục tiêu.
- Hiệu $[Y_t-Q]$ là sai số, và ô dịch một phần α về phía mục tiêu: không có tên trên trang (L06-5-02). Sinh viên chỉ đọc được từ dạng công thức.
- "Robbins–Monro ở định lý": tên chưa được diễn lại (L06-5-02).

**Ba mục tiêu** (L06-5-02)
- $G_t$, $R_{t+1}$, $\gamma$ không có chú giải. Màu có tác dụng phân nhóm, nhưng không có chú thích màu.
- Hai khung (quanh $A_{t+1}$ và quanh $\max_{a'}$) là chỗ hai mục tiêu một bước khác nhau. Trang không nói điều đó.

**Hai kết quả ở L06-5-03**
- $v_{\pi'}\ge v_\pi$: kể lại được.
- $Q_t\to q_*$: kể lại được kết luận, nhưng các giả thiết chỉ có tên:
  - "giả thiết nền": không rút ra được từ trang chiếu. Cả bài không có trang nào diễn nghĩa tên này.
  - "GLIE", "Robbins–Monro theo cặp": chỉ có tên.
  - "độ phủ": bản trước có diễn lại ở L06-5-01, bản này không còn.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Dòng khóa: "ba cách tính mục tiêu", thêm $b=\pi$ | 5-00 | **Đã làm** | Tốt: 4 cụm, đều là kiến thức thu được sau mạch. |
| Sửa "tham lam" thành "ε-tham lam" (lỗi nội dung) | 5-03 | **Đã làm** | Đúng, khớp L06-3-09. |
| Bảo đảm: thêm "bảng ổn định", bỏ "thêm" mơ hồ, Q-learning "cả ε cố định" | 5-02 | **Đã làm** | Tốt: đọc theo hàng không còn hiểu sai. |
| "trung bình mẫu" sai cột | 5-02 | **Đã làm** | Đã chuyển vào chú giải (2): "$1/N$ ở Monte Carlo". |
| Hàng 1: "π′ ε-tham lam theo $q_\pi$ đúng" | 5-03 | **Đã làm** | Tốt. |
| Chuyển lớp bảo đảm khỏi L06-5-01 | 5-01 | **Đã làm** | Bớt lặp: từ bốn lần còn ba lần. |
| Thêm câu theo/khác chính sách ($b=\pi$) | 5-01 | **Đã làm, còn thiếu** | Chưa nhắc nghĩa của $b$ và $\pi$. "Monte Carlo, Sarsa theo; Q-learning khác" là cụm cụt. |
| Thống nhất tên giới hạn chung | 5-01 | **Đã làm** | Dải "dữ liệu riêng từng cặp" và câu "một ô không học từ dữ liệu của ô khác" khớp nhau. Nhưng hàng Q-learning ở L06-5-02 mất giới hạn này (xem mục 4). |
| Câu so sánh có "tại điểm dừng" | 5-04 | **Đã làm** | Đúng điều kiện. |
| Trường hợp ε nhỏ (cùng chọn) / ε lớn (Sarsa an toàn) | 5-04 | **Chưa làm** | Câu 2 ở L06-5-05 cần đúng ý này. |
| Thêm vế "phải thăm dò" vào câu trả lời | 5-04 | **Làm một nửa** | Có "ε-tham lam", chưa có lý do "tham lam bị kẹt". |
| Nhãn cạnh đầu khớp L06-1-04 ("tham lam bị kẹt") | 5-01 | **Chưa làm** | Cạnh thứ ba đã khớp. Cạnh đầu vẫn là "cần giá trị từng cặp". |
| Vẽ vòng điều khiển chung | 5-01 | **Chưa làm** | |
| Mỗi khối thuật toán có hình "mục tiêu đọc gì" | 5-01 | **Chưa làm** | Khối Q-learning bỏ hai ô và vòng tròn không nhãn: hết lỗi nhưng cũng mất thông tin. Ba khối nay rỗng. |
| Ngoặc (4) "sai số" cho $[Y-Q]$; chú giải hai khung | 5-02 | **Chưa làm** | |
| Diễn lại giả thiết bằng lời; lưới lịch thăm dò × thuật toán | 5-03 | **Chưa làm** | |
| Lý do một dòng cho hội tụ, cho Monte Carlo với GLIE | 5-03 | **Chưa làm, lùi lại** | Câu "lợi tức của một ô đến từ nhiều chính sách" đã bị bỏ khỏi mạch. |
| Câu tự kiểm tra về so sánh Sarsa–Q-learning | 5-05 | **Đã làm** | Tốt (câu 2). Câu này còn thiếu dữ kiện (xem mục 4). |
| Rút gọn câu 1, câu 3 | 5-05 | **Đã làm** | Tốt. |

Tóm lại: các lỗi làm hiểu sai (từ "tham lam", cột Bảo đảm, cụm "thêm") đã sửa hết. Các đề xuất về **trực quan** (vòng điều khiển, hình "đọc gì", chú giải khung và sai số, diễn lại giả thiết) đều chưa làm. Phần lớn điểm còn trừ nằm ở đây.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán: giới hạn của Bài 05; điều khiển phi mô hình | L06-1-02, L06-1-05 | đạt |
| 2. Ví dụ: xe đua, $\gamma=\tfrac12$, hai lượt | L06-1-06 | đạt |
| 3. Ứng dụng có nguồn | L06-1-10 | **đạt; đã sửa**: trang nay đứng trước phần tính chất, và nguồn nằm ngay trong bảng |
| 4. Tính chất: cần $q$; phải thăm dò; cải thiện trong lớp ε-mềm | L06-1-07 – L06-1-09; L06-2-01 – L06-2-09 | đạt |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | đạt |
| 6. Listing chia hàm con | L06-2-12 | đạt |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | đạt |
| 8. Cài đặt | L06-2-15 | đạt |
| 9. Đánh giá: GLIE, điểm dừng với ε cố định, chệch–phương sai, chi phí | L06-2-16 – L06-2-19 | đạt |
| 10. Cải tiến, vòng rút gọn: Sarsa (giới hạn có số $1+\tfrac12+\dots=2$), Q-learning (giới hạn có số $\tfrac{33}{17}>\tfrac{30}{17}$) | L06-3-01 – L06-3-12, L06-4-01 – L06-4-14 | đạt |
| Bài tập tổng hợp có lời giải, cuối mạch nội dung cuối | L06-4-15 – L06-4-17 | đạt |
| Tổng kết (TB32): sơ đồ neo → bảng phương pháp → kết luận → tự kiểm tra | L06-5-01, L06-5-02, L06-5-04, L06-5-05 | thứ tự đạt; điểm trừ ở dưới |

**Lệch thuộc mạch 5** (tính vào "Mạch dẫn dắt"):
1. **L06-5-01, cạnh đầu.** Nhãn "cần giá trị từng cặp" khác sơ đồ Nội dung L06-1-04 ("tham lam bị kẹt"). Tính chất "phải thăm dò" (bước 4) vắng mặt trong sơ đồ neo. Sơ đồ cũng thiếu thẻ vai trò (bài toán / thuật toán chính / cải tiến) mà L06-1-04 có, nên chuỗi "bài toán → thuật toán chính → cải tiến" của TB32 không được gọi tên.
2. **L06-5-02 → L06-5-03 → L06-5-04 vẫn lặp một bộ điều kiện hội tụ ba lần:** ở cột Bảo đảm, ở hàng 2–4 và ở ý 2. L06-5-03 chỉ thêm hàng "cải thiện ε-tham lam" và hàng "Monte Carlo với GLIE", chưa thêm *lý do*. Vì thế trang này chưa đẩy câu hỏi thêm một bước.

---

## 4. Nhận xét theo trang và đề xuất

### L06-5-00: trang tiêu đề mạch
Đạt. Không góp ý.

### L06-5-01: sơ đồ neo

Ước tính trang đang ở khoảng 40/80 âm tiết, còn chỗ để thêm hình.

1. **Ba khối thuật toán rỗng.** Đây là chỗ sinh viên cần thấy nhất: ba thuật toán chỉ khác ở chỗ *mục tiêu đọc gì*. Đề xuất vẽ trong mỗi khối một hình nhỏ, không dùng số của ví dụ:
   - **Monte Carlo:** dải bốn ô thưởng kết thúc bằng ô vuông xám "kết thúc", mũi tên gộp về một ô $Q$. Nhãn: "đọc cả lượt".
   - **Sarsa:** một hàng hai ô (chậm, nhanh) của trạng thái kế tiếp. Ô hành động đã chọn có viền đứt, mũi tên "đọc" chỉ vào chính ô đó. Nhãn: "đọc ô đã chọn".
   - **Q-learning:** cùng hàng hai ô. Ô đã chọn có viền đứt, ô lớn hơn tô vàng viền liền, mũi tên "đọc" chỉ vào ô vàng. Nhãn: "đọc ô lớn nhất".
2. **Thiếu vòng điều khiển chung.** Thêm một mũi tên vòng mảnh dưới ba khối, đi qua bốn nút: "chọn ε-tham lam theo Q" → "tương tác" → "sửa một ô" → quay về. Nhãn: "chung cho cả ba". Vòng này cho sinh viên kể được điều khiển khác dự đoán ở đâu: chính sách đổi theo bảng.
3. **Cạnh đầu:** đổi nhãn thành hai dòng "tham lam bị kẹt; cần giá trị từng cặp", để khớp L06-1-04 và giữ đủ hai tính chất. Thêm thẻ vai trò trên các khối: "bài toán", "thuật toán chính", "cải tiến", "cải tiến". Nhãn ≤ 5 âm tiết nên không tính vào số đếm.
4. **Khối bài toán:** "chưa biết" không nói rõ cái gì chưa biết. Đề nghị "p bị che; chưa biết ô nào lớn".
5. **Câu 1:** nhắc nghĩa ký hiệu và bỏ cụm cụt. Đề nghị: "Học theo chính sách là trường hợp $b=\pi$ (chính sách hành vi sinh dữ liệu trùng chính sách đích được học) của học khác chính sách. Monte Carlo, Sarsa học theo chính sách; Q-learning học khác chính sách."

### L06-5-02: bảng ba phương pháp

1. **$[Y_t-Q]$ không có tên.** Thêm ngoặc dưới (4) trong công thức hiển thị (không tính âm tiết). Chú giải: "(4) sai số: ô dịch một phần (2) về phía (3)".
2. **Hai khung không có chú giải.** Thêm vào chú giải (3): "khung: ô kế tiếp được đọc". Ở ô mục tiêu của Monte Carlo, ghi "lợi tức $G_t$" để $G_t$ có tên.
3. **Giới hạn của Q-learning không mở bước kế tiếp.** "điểm dừng: hành vi thu không hơn Sarsa" là một đánh đổi, không phải giới hạn dẫn tới cải tiến; ý này đã có ở L06-5-04, ý 3. Đề nghị đổi thành "một ô không học từ ô khác", khớp dải đáy ở L06-5-01. Đây là giới hạn cụ thể của công cụ vừa học, được phép nêu theo quyết định đã chốt. Ô này còn ngắn hơn ô cũ, nên bù được phần âm tiết của mục 1 và 2.
4. **Nhỏ:** "Robbins–Monro ở định lý" nên ghi "Robbins–Monro ở định lý hội tụ". Trang đang sát trần 80, cần đếm lại bằng `deck_lint.py` sau khi sửa.

### L06-5-03: kết quả chính và điều kiện hội tụ

1. **Ký hiệu nội dòng có thể vượt trần 4.** Trang có 6: $\varepsilon=0$, $\pi$, $\pi'$, $q_\pi$, $v_{\pi'}\ge v_\pi$, $Q_t\to q_*$. Sửa:
   - hàng 1, cột 2 viết bằng lời: "chính sách cũ ε-mềm; chính sách mới ε-tham lam theo $q_\pi$ đúng";
   - "ε = 0" viết như chữ thường, giống cách viết ở cột "Giả thiết".
2. **Hàng 2–4 chỉ có kết luận, không có lý do.** Thay chữ chứ không thêm, ở cột 3:
   - **hàng 2:** "…, vì phần chọn đều coi như thuộc môi trường" (L06-2-18);
   - **hàng 3:** "chưa có định lý tổng quát: một ô gộp lợi tức của nhiều chính sách". Câu này lấy lại lý do đã bị bỏ, và "chưa có định lý tổng quát" đúng ý ghi chú hơn "không nêu định lý";
   - **hàng 4:** "$Q_t\to q_*$: GLIE đưa mục tiêu Sarsa về ô lớn nhất; mục tiêu Q-learning lấy mẫu toán tử Bellman tối ưu, là toán tử co".
3. **Giả thiết chỉ có tên.** Ít nhất diễn lại "độ phủ: mọi cặp được cập nhật vô hạn lần". Bỏ hai chữ "thêm" để lấy chỗ: "Sarsa: GLIE; Q-learning: độ phủ, kể cả ε cố định".
4. **Nhỏ:** hàng 1 và hàng 2 không có vạch ngăn trên ảnh, nên trông như một ô gộp. Thêm vạch.

### L06-5-04: trả lời câu hỏi trung tâm

Câu hỏi khớp nguyên văn L06-1-11. Câu trả lời định tính, ý 3 đã có "tại điểm dừng". Còn thiếu hai điều kiện. Đề xuất (ước tính khoảng 80 âm tiết, cần đếm lại):

- Ý 1: "Học giá trị từng cặp, không cần $p$; tham lam bị kẹt nên dùng ε-tham lam, theo $q_\pi$ đúng không làm giảm giá trị."
- Ý 3: "ε cố định, tại điểm dừng: hành vi Sarsa là ε-mềm tốt nhất, thu không ít hơn Q-learning; ε đủ lớn thì Sarsa chọn đường an toàn, ε nhỏ thì hai bên chọn như nhau."
- Ý 4: "Bảng đã về $q_*$, tắt thăm dò: Q-learning cho $\pi_*$."

Nếu vượt trần, rút ý 3 thành "…; ε lớn: Sarsa an toàn hơn; ε nhỏ: như nhau".

**Hình thay thế, nếu muốn trực quan hơn** (trang "Tổng kết: …" có hình vẫn trần 80): một cây quyết định hai nhánh "lịch thăm dò".
- **Nhánh GLIE:** Sarsa và Q-learning về $q_*$; Monte Carlo chưa có định lý.
- **Nhánh ε cố định:** Q-learning có bảng về $q_*$ nhưng hành vi vẫn thăm dò; Sarsa và Monte Carlo cho ε-mềm tốt nhất, hành vi thu không ít hơn.

Cây này thay ý 2–4 bằng hình.

### L06-5-05: câu hỏi tự kiểm tra

Ba câu kiểm ba chỗ khác nhau:
- câu 1: GLIE so với ε cố định, và bảng ổn định là của chính sách nào;
- câu 2: so sánh có điều kiện, vận dụng sang tình huống mới;
- câu 3: theo hay khác chính sách khi dữ liệu là chuyển cũ.

**Câu 2 thiếu dữ kiện.** Sinh viên không biết lối sát vách là lối ngắn hơn, nên không biết "đường nào" là những đường nào. Đề nghị: "Lối sát vách đá ngắn nhất, lối xa vách dài hơn; rơi xuống bị phạt nặng; ε = 0,1 cố định. Sarsa và Q-learning học lối nào? Khi học, hành vi bên nào thu nhiều hơn?"

Câu này chỉ trả lời được khi L06-5-04 đã có vế "ε đủ lớn thì Sarsa chọn đường an toàn", như đề xuất ở trên.

### L06-5-06, L06-5-07
Đạt. "Bài tiếp theo" chỉ là liên kết, không nêu tên bài sau.

---

## 5. Danh sách điểm trừ

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L06-5-01 | Ý đồ của mạch | Khối thuật toán rỗng; không có vòng điều khiển; không thấy vì sao phải thăm dò | Hình "đọc gì" trong mỗi khối, vòng chung, nhãn cạnh đầu (mục 4) |
| L06-5-01 | Mạch dẫn dắt | Nhãn cạnh đầu lệch L06-1-04; thiếu thẻ vai trò | Hai dòng nhãn, thẻ vai trò |
| L06-5-02 → L06-5-04 | Mạch dẫn dắt | Một bộ điều kiện hội tụ xuất hiện ba lần; L06-5-03 chưa thêm lý do | Cột 3 của L06-5-03 mang lý do (mục 4) |
| L06-5-02 | Bảng phương pháp và giới hạn | Giới hạn của Q-learning là một đánh đổi, không mở bước kế tiếp | "một ô không học từ ô khác" |
| L06-5-04 | Trả lời câu hỏi trung tâm | Thiếu lý do phải thăm dò; thiếu trường hợp ε nhỏ / ε lớn | Ý 1 và ý 3 đề xuất |
| L06-5-01, L06-5-02, L06-5-03 | Liên kết ví dụ–toán | $b$, $\pi$, $G_t$, $[Y-Q]$, hai khung, "giả thiết nền", "độ phủ" chưa có nghĩa trên trang | Chú giải (4), chú giải khung, nhắc nghĩa $b$/$\pi$, diễn lại độ phủ |
| L06-5-03 | Cân bằng trực giác–chứng minh | Hàng 2–4 không có lý do; lý do của Monte Carlo với GLIE bị bỏ | Ba cụm lý do ở cột 3 |
| L06-5-03 | (mật độ) | Có thể 6 ký hiệu nội dòng, trần là 4 | Viết $\pi$, $\pi'$, ε = 0 bằng chữ |
| L06-5-05 | Câu hỏi tự kiểm tra | Câu 2 thiếu dữ kiện về hai lối đi | Câu 2 đề xuất |

---

## 6. Câu hỏi cho tác giả

1. **Sarsa kỳ vọng:** tính là biến thể (một cụm trong chú giải (3) ở L06-5-02) hay là một phương pháp (thêm một hàng)? Trang đã sát trần 80, nên thêm hàng thì phải vượt trần. Câu này lần trước đã hỏi và vẫn chưa có trả lời.
2. **"Giả thiết nền"** xuất hiện ở L06-3-08, L06-4-09 và L06-5-03 nhưng không có trang nào của bài diễn nghĩa. Đây là quy ước đã định nghĩa ở Bài 05 (MDP hữu hạn, thưởng bị chặn, $\gamma<1$)? Nếu không, cần một dòng "Nhắc lại:" ở lần dùng đầu.
3. **Trần "≤ 4 ký hiệu nội dòng"** có áp cho công thức trong ô bảng không? L06-5-02 có 6 công thức trong ô ($G_t$, hai mục tiêu, $1/N$, hai lần $q_*$). Nếu có áp, chỉ sửa được bằng cách viết mục tiêu thành chữ. Cách đó trái luật "không thay chữ bằng ký hiệu để vừa trần" theo chiều ngược lại, và làm mất cột mục tiêu, nên tôi không tính vào điểm.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy chuỗi ba thuật toán và giới hạn chung, nhưng vòng điều khiển, lý do phải thăm dò và "mỗi thuật toán đọc gì" phải lấy từ mạch trước (L06-5-01). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: định tính, có điều kiện hội tụ và "tại điểm dừng", còn thiếu vế "tham lam bị kẹt" và trường hợp ε nhỏ / ε lớn (L06-5-04). |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự TB32 đúng và bớt lặp, còn nhãn cạnh đầu lệch L06-1-04 và L06-5-03 chưa thêm bước mới so với L06-5-02. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ cột, cột Bảo đảm đã đúng, nhưng giới hạn của Q-learning là một đánh đổi, không mở bước kế tiếp (L06-5-02). |
| Liên kết ví dụ–toán | 8 | Mốc 8: chú giải (1)–(3) có nghĩa, còn $[Y-Q]$, hai khung, $b$/$\pi$ và tên giả thiết chưa có nghĩa trên trang (L06-5-01 – L06-5-03). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: lỗi "tham lam" đã sửa và hàng 1 có lý do, nhưng ba kết quả còn lại thiếu lý do, và lý do của Monte Carlo với GLIE đã bị bỏ (L06-5-03). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt; câu 2 thiếu dữ kiện về hai lối đi (L06-5-05). |
