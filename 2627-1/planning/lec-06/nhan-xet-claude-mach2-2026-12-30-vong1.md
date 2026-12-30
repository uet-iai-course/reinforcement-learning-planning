# Nhận xét của Claude CLI (thay Codex): mạch 2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 22 trang (L06-2-00, L06-2-01, L06-2-02, L06-2-03, L06-2-04, L06-2-05, L06-2-06, L06-2-07, L06-2-08, L06-2-09, L06-2-10, L06-2-11, L06-2-12, L06-2-13, L06-2-14, L06-2-15, L06-2-16, L06-2-17, L06-2-18, L06-2-19, L06-2-20, L06-2-21).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Điều khiển bằng Monte Carlo với chính sách ε-tham lam" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/2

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
# Báo cáo mạch 2: Điều khiển bằng Monte Carlo với chính sách ε-tham lam (L06-2-00 … L06-2-21)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 22 trang, cùng những gì đã học ở mạch mở đầu.)*

### 1. Ý đồ của phần này

Bài 05 đánh giá được một chính sách cố định mà không cần $p$. Còn ở mạch mở đầu, muốn cải thiện tham lam theo bảng $V$ thì phải biết $p$, và tham lam thuần thì kẹt ở $\pi_{\mathrm{ch}}$. Phần này đổi sang bảng theo cặp $Q$ để chọn hành động không cần mô hình, rồi thêm thăm dò bằng chính sách ε-tham lam. Phần này cũng chứng minh rằng cải thiện ε-tham lam không làm giảm giá trị trong lớp ε-mềm. Ba ý đó ghép lại thành điều khiển Monte Carlo: trung bình lợi tức theo từng cặp, và chính sách đổi sau mỗi lượt. Mạch kết thúc bằng phần đánh giá: với ε cố định, thuật toán dừng ở chính sách ε-mềm tốt nhất, vẫn dưới $v_*$; muốn tiến tới $\pi_*$ thì phải giảm ε theo GLIE; sau đó là chệch, phương sai và chi phí.

Chỗ chưa kể được: trang cuối phần đánh giá không nêu giới hạn nào của thuật toán để mở sang bước tiếp theo, nên "đi tới đâu" dừng ở bảng chi phí (L06-2-19). Phần "phải thăm dò" (L06-2-03) chỉ hiểu được nếu nhớ câu hỏi "tham lam kẹt" của mạch mở đầu; mặt trang chỉ có cụm "chậm, ô bằng 1", **không rút ra được từ trang chiếu** (L06-2-03).

### 2. Các phương pháp, thuật toán

**a) Cải thiện tham lam theo $q_\pi$ (L06-2-01)**
- *Ý tưởng:* ở mỗi trạng thái, đọc hàng $q_\pi(s,\cdot)$ rồi chọn ô lớn nhất; không cần $p$.
- *Làm gì:* tính giá trị hành động của chính sách hiện tại, rồi ở mỗi trạng thái chọn hành động có giá trị lớn nhất.
- *Vì sao giải được:* ô lớn nhất không nhỏ hơn trung bình theo chính sách cũ, mà trung bình đó chính là $v_\pi$.
- *Khác trước:* bảng $V$ cần $p$ để tính giá trị từng hành động; bảng $q$ thì đọc thẳng.
- *Chỗ hụt:* bảng ví dụ ghi $v_{\pi_{\mathrm{ch}}}=2$, nhưng không nói đây vẫn là chính sách kẹt ở mạch mở đầu, dưới $\tfrac72$.

**b) Chính sách ε-tham lam (L06-2-04, L06-2-05)**
- *Ý tưởng:* chia xác suất làm hai phần: phần ε rải đều cho mọi hành động, phần $1-\varepsilon$ dồn vào các ô lớn nhất.
- *Làm gì:* tìm tập ô lớn nhất của hàng $Q$, chia đều phần khai thác trên tập đó, rồi cộng sàn $\varepsilon/m$ cho mọi hành động.
- *Vì sao giải được:* mọi hành động có xác suất dương, nên ô nào cũng còn cơ hội được sửa.
- *Khác trước:* tham lam là trường hợp ε = 0; chọn đều $\pi_{\mathrm{deu}}$ là trường hợp ε = 1.

**c) Lặp chính sách ε-mềm (L06-2-09)**
- *Ý tưởng:* lặp chính sách như cũ, nhưng bước cải thiện lấy ε-tham lam.
- *Làm gì:* bắt đầu từ $\pi_{\mathrm{deu}}$, tính $q$, lấy tâm là hành động tham lam, tính lại $q$; dừng khi tâm không đổi.
- *Vì sao:* mệnh đề ở L06-2-07 bảo đảm giá trị không giảm.
- *Chỗ hụt:* trang không ghi ε bằng bao nhiêu, cũng không nói các số tính từ mô hình. Phải đoán ε = ½ từ các trang trước: **không rút ra được từ trang chiếu** (L06-2-09). Trang chỉ có bảng, các bước lặp phải tự suy ra từ cột "Chính sách".

**d) Điều khiển Monte Carlo (L06-2-10 … L06-2-14)**
- *Ý tưởng:* thay $q_\pi$ đúng bằng trung bình lợi tức của từng cặp, rồi cải thiện ε-tham lam ngay sau mỗi lượt.
- *Các bước bằng lời:*
  1. Khởi tạo bảng $Q$ và các bộ đếm về 0.
  2. Mỗi lượt, cho xe chạy; ở mỗi bước chọn hành động ε-tham lam theo bảng hiện tại.
  3. Nếu lượt bị cắt ở ngân sách $L$ thì bỏ lượt đó.
  4. Tính lợi tức tại mọi bước.
  5. Đi từ đầu lượt; gặp cặp nào lần đầu trong lượt thì tăng bộ đếm của cặp đó và kéo ô về phía lợi tức một đoạn bằng nghịch đảo bộ đếm, tức là lấy trung bình.
  6. Lượt sau dùng bảng mới, nên chính sách cũng mới.
- *Vì sao giải được:* chọn hành động chỉ đọc bảng $Q$, nên không cần $p$; phần chọn đều bảo đảm có thăm dò; mệnh đề ε-mềm bảo đảm cải thiện không giảm giá trị, nếu bảng đúng.
- *Khác trước:* Monte Carlo của Bài 05 ước lượng theo trạng thái, với chính sách cố định. Tham lam thuần ở mạch mở đầu thì không có phần chọn đều.
- *Chỗ hụt:* mệnh đề cần $q_\pi$ đúng, còn bảng sau một hay hai lượt thì không đúng. Trang không nói điều gì xảy ra khi đó. Lượt 2 (L06-2-14) thực ra cho thấy tâm ở Mát đổi từ nhanh sang chậm, tức chính sách xấu đi, nhưng trang không nói ra. Vì sao thuật toán vẫn tiến bộ dù bảng còn nhiễu: **không rút ra được từ trang chiếu** (L06-2-10, L06-2-14).
- *Lịch ε và GLIE (L06-2-12, L06-2-16, L06-2-17):* listing có dòng "nếu dùng lịch: ε ← ε_{N(s)}(s)", nhưng lý do có dòng này chỉ xuất hiện bốn trang sau.
- *Kết quả với ε cố định (L06-2-18):* lý do "coi chọn đều là môi trường" là một cụm cụt. Vì sao bảng ổn định lại cho chính sách ε-mềm tốt nhất: **không rút ra được từ trang chiếu** (L06-2-18).

### 3. Các công thức chính

| Trang | Công thức | Kể lại bằng lời | Thiếu gì trên trang |
|---|---|---|---|
| L06-2-01 | $\max_a q_\pi \ge \sum_a\pi q_\pi = v_\pi \Rightarrow v_{\pi'}\ge v_\pi$ | $q_\pi(s,a)$ là lợi tức kỳ vọng khi làm $a$ rồi theo $\pi$. Trung bình theo $\pi$ chính là $v_\pi$. Ô lớn nhất không nhỏ hơn trung bình. | Bước "⇒" dùng định lý cải thiện chính sách, nhưng không có nhãn "Nhắc lại:". |
| L06-2-04 | $\pi_\varepsilon=\frac{\varepsilon}{m}+(1-\varepsilon)\frac{\mathbf 1\{a\in\mathcal G\}}{\lvert\mathcal G\rvert}$ | (1) sàn chia đều, tổng ε. (2) phần khai thác chia đều trên tập tham lam. Ví dụ ¼ và ¾ khớp. | Đủ. |
| L06-2-06 | $\pi(a\mid s)\ge\varepsilon/m(s)$ | Mỗi hành động giữ ít nhất phần sàn. | Đủ. |
| L06-2-07 | $\sum_a\pi'(a\mid s)q_\pi(s,a)\ge v_\pi(s)$ | Vế phải là giá trị của chính sách cũ. | Vế trái đo gì (bước đầu theo $\pi'$, sau đó theo $\pi$): **không rút ra được từ trang chiếu**. Ví dụ chỉ thay số vế này, không kiểm $v_{\pi'}\ge v_\pi$. |
| L06-2-08 | $w(a)=\frac{\pi-\varepsilon/m}{1-\varepsilon}$; $v_\pi\le\ldots=\sum\pi' q_\pi$ | $w$ là phần của $\pi$ trên sàn, chia lại cho tổng bằng 1. Phần sàn giữ nguyên. Trung bình theo $w$ không vượt cực đại. | Đủ. Lưu ý về $\pi_1$ cho thấy vì sao cần ε-mềm. |
| L06-2-11 | $Q\leftarrow Q+\frac1N[G_t-Q]$ | (1) ước lượng cũ, (2) nghịch đảo số lần, nên ô là trung bình, (3) lợi tức. Màu tách thưởng và chiết khấu. | Hiệu $G_t-Q$ chưa được gọi tên. |
| L06-2-16 | $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ | Xác suất chọn tập tham lam tiến tới 1. | Chỉ số $t$ ở đây là lượt hay bước? Trên L06-2-13, $t$ là bước. |
| L06-2-17 | $\prod_{n\ge n_0}(1-\frac1{2n})\le e^{-\sum 1/(2n)}=0$ | Mỗi thừa số là xác suất không thử hành động ở lần ghé $n$; tích là xác suất không bao giờ thử. | Phải tự tính $\frac1{2n}=\varepsilon_n/m$; không có dòng thay số. |
| L06-2-19 | $O(Tm)$, $O(\lvert\mathcal S\rvert m)$ | Mỗi bước đọc một hàng; bảng có một ô mỗi cặp. | $T$ lớn cỡ nào trên xe đua: không có số. |

**Tóm tắt chỗ cần sửa trước hết:** L06-2-03, L06-2-07 (vế trái), L06-2-09 (ε và nguồn số), L06-2-10 và L06-2-14 (ước lượng nhiễu so với giả thiết của mệnh đề), L06-2-18 ("coi chọn đều là môi trường"), cùng trạm dừng còn thiếu cuối mạch.

---

## Kiểm trình tự mười bước (NT-RL-14)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L06-1-05 | Ở mạch mở đầu, đúng chỗ. |
| 2. Ví dụ (xe đua, γ = ½, hai lượt) | L06-1-06 | Mạch 2 dùng lại xuyên suốt. Đúng TB25. |
| 3. Ứng dụng có nguồn | L06-1-10 | Mạch 2 không nối lại lần nào, kể cả khi định nghĩa ε-tham lam và GLIE. |
| 4. Tính chất | L06-2-01 … L06-2-09 | Đủ ba ý: cần $q$, phải thăm dò, cải thiện trong lớp ε-mềm. **Lệch 1:** L06-2-01 dẫn lại định lý cải thiện như nội dung mới, không có nhãn "Nhắc lại:". **Lệch 2:** L06-2-09 là điểm dừng với ε cố định, tức nội dung đánh giá, nhưng nằm trước ý tưởng, và L06-2-18 nhắc lại kết quả này mà không trỏ về số của nó. |
| 5. Ý tưởng kèm cập nhật tính tay | L06-2-10, L06-2-11 | Có. Cập nhật tính tay nằm ở trang thứ hai của ý tưởng, chấp nhận được. |
| 6. Listing | L06-2-12 | **Lệch 3:** listing dùng lịch $\varepsilon_{N(s)}(s)$ và bộ đếm $N(s)$, trong khi GLIE đến L06-2-16 mới có. Nội dung bước 9 lọt vào bước 6. |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | Có fragment, số đúng. L06-2-13 thiếu cột $\pi_\varepsilon$ dù L06-2-14 có. |
| 8. Cài đặt | L06-2-15 | Ba gạch đầu dòng đúng loại; gạch thứ nhất thiếu bối cảnh. |
| 9. Đánh giá | L06-2-16 … L06-2-19 | Đủ GLIE, hội tụ, chệch–phương sai, chi phí. **Lệch 4:** dòng "Chệch: không chệch" mâu thuẫn với chính thuật toán. **Lệch 5:** không kết bằng một giới hạn nêu bằng số để mở vòng cải tiến. |
| Câu hỏi, bài tập | L06-2-20, L06-2-21 | Đúng luật. Lời giải không trên mặt trang. |

Các lệch 1–5 được tính là điểm trừ của tiêu chí **Mạch dẫn dắt** ở dưới.

---

## Điểm trừ và cách sửa, theo trang

### Lỗi nội dung (cần sửa trước)

1. **L06-2-02 (Liên kết ví dụ–toán, Mạch dẫn dắt).** Cột $V$ ghi "sau lượt 1", nhưng $\tfrac{93}{128}$ và $-\tfrac{117}{16}$ là bảng $V$ của TD(0) sau **hai** lượt (L06-1-07). Tôi đã tính lại: TD(0) sau lượt 1 cho $(\tfrac{27}{16};-\tfrac{37}{8})$. Cột $Q$ thì là Monte Carlo sau lượt 1. Như vậy một bảng trộn hai thuật toán và hai mốc thời gian.
   *Sửa:* dùng $V$ của Monte Carlo lần ghé đầu sau lượt 1, tức $V(\text{Mát})=\tfrac74$ và $V(\text{Nóng})=-\tfrac12$. Câu kết đổi thành: "$V(\text{Nóng})=-\tfrac12$ trùng ô lái chậm và giấu ô lái nhanh $-10$." Cách này cho thấy rõ vì sao $V$ không phân biệt hai hành động, trên cùng một lượt và cùng một thuật toán.
   Định nghĩa cũng thiếu nghĩa của $Q$. Nên viết: "… một số $Q(s,a)$ mỗi cặp, ước lượng $q_\pi$ của chính sách đang dùng."

2. **L06-2-19 (Cân bằng trực giác–chứng minh).** Dòng "Chệch: không chệch — chính sách cố định, không bỏ lượt" nêu hai điều kiện mà điều khiển Monte Carlo đều vi phạm: chính sách đổi sau mỗi lượt (L06-2-10), và lượt bị cắt bị bỏ (L06-2-12, L06-2-15). Sinh viên dễ hiểu sai rằng điều khiển Monte Carlo không chệch.
   *Sửa:* "Chệch: không chệch với $q_\pi$ khi $\pi$ cố định; trong điều khiển, trung bình trộn lợi tức của nhiều chính sách." Câu này cũng nối thẳng sang lý do "chưa có định lý" ở L06-2-18.

3. **Tiêu đề L06-2-04 … L06-2-09 (Trực quan hóa, Văn phong).** Kiểu chữ in hoa biến ε thành Ε, trông như chữ E Latin, nên ảnh hiện "CHÍNH SÁCH E-THAM LAM (E-GREEDY)" và "LỚP E-MỀM". Sinh viên sẽ đọc thành "E-tham lam".
   *Sửa:* bọc ε trong tiêu đề bằng một span có `text-transform: none`.

### Mạch dẫn dắt

4. **L06-2-01.** Thêm nhãn "Nhắc lại:" trước khối công thức cải thiện, vì đây là ranh giới với Bài 04. Đổi "số đúng, chỉ để đối chiếu" thành câu đủ nghĩa: "giá trị đúng tính từ mô hình; tác tử không biết, chỉ dùng để đối chiếu."

5. **L06-2-03.** Các ô "chậm, ô bằng 1" và "nhanh: ô đang 0 được sửa" là cụm cụt, lại trỏ ngầm về câu hỏi ở mạch mở đầu. Cách sửa (dạng hình) ở mục đề xuất 1.

6. **L06-2-12.** Đầu vào ghi "bước học", nhưng chữ ký MC-ĐIỀU-KHIỂN(γ, ε, K, L) không có α. SINH-LƯỢT chưa được giải thích; chỉ có chú thích ở dòng "lặp K lần".
   *Sửa:* thêm chú thích ngay dòng SINH-LƯỢT: "▷ mỗi bước gọi CHỌN-ε-THAM-LAM; dừng khi kết thúc hay đủ L bước". Để listing chạy với ε cố định, và tô dòng "nếu dùng lịch" kèm chú thích "▷ lịch giảm ε: xem phần đánh giá". Trang GLIE (L06-2-16) thì chỉ lại đúng dòng tô này. Như vậy dòng lịch gắn với tính chất ngay ở trang nêu nó.

7. **L06-2-14 (thiếu một bài học có sẵn trong số liệu).** Sau lượt 2, tâm ở Mát đổi từ nhanh (đúng như $\pi_1$) sang chậm, vì một bước thăm dò ở Nóng nhận $-10$.
   *Sửa:* thêm một fragment cuối: "Tâm ở Mát đổi từ nhanh sang chậm: $Q$ mới là trung bình của một hai lợi tức, chưa phải $q_\pi$, nên mệnh đề cải thiện chưa áp dụng." Fragment này lấp chỗ hụt "vì sao vẫn tiến bộ" ở mục Kể lại, và chuẩn bị cho dòng "chưa có định lý" ở L06-2-18.

8. **L06-2-16.** Trang thiếu lý do chuyển từ L06-2-15 sang. Thêm một dòng trỏ về L06-2-09: "Với ε = ½ cố định, lặp dừng ở $v(\text{Mát})=\tfrac{140}{67}<\tfrac72$." Tiêu đề dài ba dòng; rút thành "Giảm thăm dò dần: GLIE", còn tên tiếng Anh đầy đủ đưa vào hộp định nghĩa. Chỉ số $t$ trong "Dãy $(\pi_t)$" trùng với $t$ là bước trên L06-2-13; nên đổi thành $(\pi_k)$, $k$ là số lượt.

9. **Cuối mạch (L06-2-19): thiếu trạm dừng nêu giới hạn bằng số.** Số liệu xe đua cho sẵn con số này. Với tâm $\pi_1$, lượt chỉ kết thúc khi ở Nóng lái nhanh, với xác suất ε/2. Tôi đã tính độ dài lượt trung bình từ Mát:

   $$T_{\text{Mát}}=\frac{4}{\varepsilon(1-\varepsilon/2)}$$

   Với ε = ½ được $\tfrac{32}{3}\approx 11$ bước; ε = 0,1 khoảng 42 bước; ε → 0 thì tăng như 4/ε, nghĩa là GLIE làm lượt dài ra mãi. Đưa số này vào dòng "Thời gian": "$O(Tm)$ mỗi lượt; tâm $\pi_1$, ε = ½: $T\approx 11$ từ Mát; ε nhỏ: $T\approx 4/\varepsilon$, bảng phải chờ hết lượt." Rút cột "Vì sao" để giữ trần 40. Trang không nêu tên bài sau.

### Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh

10. **L06-2-07.** Đặt nhãn dưới vế trái: "(1) bước đầu theo $\pi'$, sau đó theo $\pi$". Nối với định lý cải thiện như một quan hệ tổng quát–riêng: "ε = 0: mọi chính sách là 0-mềm, mệnh đề thành định lý cải thiện chính sách." Có thể đặt câu này ở dòng 3 của L06-2-08 (trần 50), bỏ chữ thừa ở dòng 1 để vừa trần.

11. **L06-2-18.** Cụm "coi chọn đều là môi trường" cần thành câu: "Gộp phần chọn đều vào môi trường: mỗi bước, với xác suất ε, môi trường thay hành động bằng một hành động đều. Chính sách ε-mềm tốt nhất là chính sách tối ưu của môi trường mới." Thêm một cột "Trên xe đua, ε = ½": tâm $\pi_1$, $v(\text{Mát})=\tfrac{140}{67}$. Dòng "Điều kiện: bảng $Q$ ổn định" nên ghi rõ là **điểm bất động**, không phải bảo đảm hội tụ. "Sutton và Barto (2018) không nêu định lý này" nên viết thành "Sutton và Barto (2018) không nêu định lý hội tụ cho dạng có GLIE."

12. **L06-2-17.** Câu "lái nhanh ở Nóng có thể không được thử lại" chọn một hành động vốn tệ ($-10$), nên bỏ sót nó chẳng hại gì. Ví dụ mạnh hơn lấy ngay từ lượt chạy tay: "Với lịch $1/n^2$, lái nhanh ở Mát có thể không được thử lại: sau lượt 2, ô của nó là $-\tfrac58<-\tfrac12$, tham lam kẹt ở chậm như $\pi_{\mathrm{ch}}$." Trang cũng có 5 ký hiệu nội dòng ngoài bảng (trần 4); chuyển "$m=2$" vào tiêu đề cột.

### Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế)

13. **L06-2-04, L06-2-05: ε-tham lam thiếu liên hệ thực tế.** Thêm một câu nối về L06-1-10: "DQN trên Atari (Mnih và cộng sự, 2015) chọn hành động ε-tham lam."

14. **L06-2-16, L06-2-17: GLIE thiếu liên hệ thực tế.** DQN giảm ε từ 1 xuống 0,1 trong một triệu khung hình đầu rồi giữ 0,1, nên lịch này **không** là GLIE. Đây là một phi ví dụ thực tế, vi phạm đúng tính chất "tham lam trong giới hạn". Tác giả nên đối chiếu lại con số với Mnih và cộng sự (2015).

15. **L06-2-03.** Cặp thăm dò–khai thác không có định nghĩa thành câu. Xem đề xuất 1.

### Văn phong và chi tiết

16. **L06-2-15.** "Đồng hạng thì chia đều; lấy ô đầu thì chậm được ¾" thiếu bối cảnh. Sửa thành: "Với $Q(\text{Mát},\cdot)=(0;0)$, ε = ½: …" Có thể thêm một điểm cài đặt gắn với chạy tay: "tính lợi tức ngược từ cuối lượt, $G_t=R_{t+1}+\gamma G_{t+1}$".

17. **L06-2-20.** Phương án ghi a–d, nhưng lời giải ghi "A; … B … C … D". Thống nhất một kiểu.

18. **L06-2-00.** Cụm thứ năm "tham lam trong giới hạn với thăm dò vô hạn" là một tên gọi, chưa phải kiến thức thu được. Đề xuất: "ε cố định dừng dưới $v_*$; giảm ε theo GLIE để tiến tới $\pi_*$."

19. **L06-2-10.** Tiêu đề dài ba dòng; GPI là khái niệm nhắc lại. Rút thành "Ý tưởng: trung bình lợi tức theo cặp trong lặp chính sách tổng quát" và bỏ phần tiếng Anh, vì tên tiếng Anh đã có ở bài trước.

---

## Đề xuất trình bày trực quan hơn (không thêm trang; bài đang đúng trần 72)

Tổng số trang của bài là 11 + 22 + 13 + 18 + 8 = 72, nên mọi đề xuất dưới đây thay nội dung ngay tại chỗ.

1. **L06-2-03, hình "tham lam kẹt, thăm dò gỡ".**
   - *Khung trái "Chỉ khai thác":* hàng $Q(\text{Mát},\cdot)$ có hai ô, ô chậm 1 tô vàng, ô nhanh 0 mờ, nét đứt. Nhãn: "nhanh không bao giờ được thử; $v(\text{Mát})=2<\tfrac72$".
   - *Khung phải "Có thăm dò":* cùng hàng, mũi tên "thử nhanh với xác suất ¼" tới ô nhanh, ô được sửa.
   - *Hai câu đủ nghĩa:* "Khai thác (exploitation): chọn ô lớn nhất. Thăm dò (exploration): thử hành động khác để sửa ô của nó."

   Trang L06-2-04 tiếp ngay với $Q(\text{Mát},\cdot)=(0;\tfrac74)$ và cho số ¼.

2. **L06-2-08, chứng minh bằng thanh xếp chồng**, cùng kiểu với hình ở L06-2-05.
   - Hai cụm thanh ở Mát, ε = ½: $\pi_{\mathrm{deu}}$ và $\pi'$. Mỗi thanh gồm sàn ¼ (gạch chéo) và phần $(1-\varepsilon)w$ (xanh).
   - $\pi_{\mathrm{deu}}$: $w=(\tfrac12;\tfrac12)$. $\pi'$: toàn bộ ½ đặt lên ô chậm, vì $q=\tfrac{29}{17}>\tfrac{19}{17}$.
   - Chú thích số: phần sàn bằng nhau, $\tfrac{12}{17}$. Phần trên sàn: $\tfrac12\cdot\tfrac{24}{17}$ so với $\tfrac12\cdot\tfrac{29}{17}$. Tổng: $\tfrac{24}{17}\le\tfrac{53}{34}$, khớp đúng số ở L06-2-07.

   Hình này cũng cho phép bỏ ví dụ $w(\text{ch})$ khỏi khối công thức.

3. **L06-2-09, đồ thị bậc thang.**
   - Trục ngang là vòng 0, 1, 2. Trục đứng là $v(\text{Mát})$: 1,41; 2,04; 2,09.
   - Đường ngang nét đứt ở $\tfrac72$, ghi $v_*$. Khoảng trống giữa hai mức ghi "giá của thăm dò cố định".
   - Dưới mỗi điểm ghi tâm ở Mát: (vòng 0: đều; vòng 1: chậm; vòng 2: nhanh, dừng).
   - Dòng chữ: "ε = ½; $q$ tính đúng từ mô hình, chỉ để đối chiếu."

4. **L06-2-13, dải lượt 1 phía trên bảng.**
   - Dải bốn chuyển với phần thưởng 2, 1, 2, −10.
   - Mũi tên đi ngược từ phải sang trái tính lợi tức: −10 → −3 → −½ → 7/4.
   - Cặp ghé lần đầu viền liền; cặp (Mát, nhanh) ở $t=2$ viền đứt, ghi "đã ghé".

   Có dải này thì bỏ được cột "Lần ghé đầu?" và thêm cột $\pi_\varepsilon(A_t\mid S_t)=\tfrac12$ cho khớp với L06-2-14.

5. **L06-2-17, hình ba lịch.**
   - Trục ngang là lần ghé $n$ từ 1 đến 10. Trục đứng là xác suất thử hành động kia, $\varepsilon_n/2$.
   - Ba đường: ½ ngang (ghi "không tham lam dần"), $1/(2n)$ (ghi "tổng vô hạn: GLIE"), $1/(2n^2)$ (ghi "tổng hữu hạn: có thể ngừng thử").
   - Bảng hiện có rút thành ba nhãn trên hình.

6. **L06-2-18, hình "gộp chọn đều vào môi trường".**
   - Nút Mát. Tác tử chọn "nhanh", rồi một ô tròn "môi trường mới".
   - Hai nhánh ra: "giữ nhanh, ¾" và "đổi thành chậm, ¼".
   - Chú thích: "chính sách tối ưu của môi trường mới là chính sách ε-mềm tốt nhất; xe đua, ε = ½: tâm $\pi_1$, $v(\text{Mát})=\tfrac{140}{67}$."

7. **L06-2-19, hình phương sai.**
   - Một trục số cho ô (Mát, nhanh): chấm $\tfrac74$ (lượt 1), chấm $-3$ (lượt 2).
   - Vạch trung bình $-\tfrac58$; vạch nét đứt $q_*=\tfrac72$ để đối chiếu.

   Hình thay cho ô chữ "(Mát, nhanh) nhận 7/4 rồi −3".

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm, vì muốn sửa trọn vẹn thì phải đụng đến luật cố định.

1. Bài đang đúng trần 72 trang. Một trang riêng làm trạm dừng "giới hạn của điều khiển Monte Carlo" (dải lượt dài dần khi ε giảm) sẽ rõ hơn việc nhét con số vào L06-2-19, nhưng phải gộp một trang khác, ví dụ L06-2-16 với L06-2-17 thành "GLIE: định nghĩa và ba lịch". Tác giả có chấp nhận gộp như vậy không?
2. Theo NT-RL-14, điều kiện hội tụ nằm ở bước đánh giá, sau listing. Vì vậy dòng lịch $\varepsilon_{N(s)}(s)$ trong listing luôn đi trước GLIE. Đề xuất 6 (để listing chạy với ε cố định, tô dòng lịch, nhắc lại ở trang GLIE) có được coi là đủ không, hay tác giả muốn tách GLIE thành một "cải tiến" vòng rút gọn với dòng đổi được tô?
3. Trang listing (L06-2-12) đưa vào cùng lúc $N(s)$, $\mathcal V$ và lịch ε, vượt "≤ 1 phần tử mới mỗi trang". Trang listing có được miễn luật này không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần $q$ và cần thăm dò (L06-2-01 … L06-2-03), nhưng L06-2-03 phải dựa vào câu hỏi ở mạch mở đầu, và mạch không có trạm dừng nêu giới hạn để kể "đi tới đâu". |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước của điều khiển Monte Carlo và lý do ε-mềm, nhưng vế trái của mệnh đề (L06-2-07) chỉ có công thức, và lý do ở L06-2-18 cùng vai trò của ước lượng nhiễu (L06-2-14) không kể được từ trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự mười bước đúng phần lớn, nhưng lịch ε lọt vào listing trước GLIE, L06-2-02 trộn $V$ của TD(0) sau hai lượt với $Q$ sau lượt 1, và L06-2-15 sang L06-2-16 cùng phần cuối mạch thiếu lý do chuyển. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: các hình ở L06-2-05, L06-2-06, L06-2-10 mang ý chính, nhưng chứng minh, lặp chính sách ε-mềm, lượt chạy tay, ba lịch và hội tụ đều chỉ là chữ hoặc bảng, và tiêu đề hiện ε thành "E". |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có dòng thay số xe đua và các số đều đúng, nhưng vế trái của mệnh đề chưa có nghĩa trên trang, L06-2-09 thiếu ε, và nhãn "sau lượt 1" ở L06-2-02 sai. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mệnh đề ε-mềm có ví dụ và ý tưởng chứng minh, GLIE có dòng chứng minh, nhưng kết quả "ε cố định cho chính sách ε-mềm tốt nhất" (L06-2-18) thiếu cả trực giác lẫn ý chứng minh, và dòng "không chệch" ở L06-2-19 gây hiểu sai. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: chọn ε-tham lam, bảng theo cặp và trung bình lần ghé đầu đều gắn với tính chất đã nêu, nhưng dòng lịch ε và bộ đếm $N(s)$ trong listing chưa gắn với tính chất nào tại thời điểm xuất hiện. |
