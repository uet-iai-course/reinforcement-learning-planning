# Nhận xét của Claude CLI (thay Codex): mạch 4 "Q-learning: học khác chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 18 trang (L06-4-00, L06-4-01, L06-4-02, L06-4-03, L06-4-04, L06-4-05, L06-4-06, L06-4-07, L06-4-08, L06-4-09, L06-4-10, L06-4-11, L06-4-12, L06-4-13, L06-4-14, L06-4-15, L06-4-16, L06-4-17).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Q-learning: học khác chính sách" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/4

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
# Báo cáo nhận xét mạch 4 «Q-learning: học khác chính sách» (L06-4-00 → L06-4-17)

## Kể lại như sinh viên

**1. Ý đồ của mạch.** Mạch trước cho thấy Sarsa với ε cố định học giá trị của chính chính sách đang thăm dò. Với ε = ⅔, điểm dừng của Sarsa có chậm 33/17 > nhanh 30/17 nên chọn chậm ở Mát, trong khi giá trị tối ưu có nhanh 7/2 > chậm 11/4 (L06-4-01). Mạch này đi tìm một mục tiêu đánh giá chính sách tham lam ngay cả khi hành vi vẫn thăm dò. Để làm vậy, mạch tách chính sách sinh dữ liệu $b$ khỏi chính sách được học $\pi$, thay ô của hành động kế tiếp bằng ô lớn nhất của hàng kế tiếp, rồi đi qua thuật toán, chạy tay cạnh Sarsa, hội tụ, cái giá phải trả khi học, dạng tổng quát của mục tiêu và bảng so sánh ba thuật toán.

- **Không rút ra được từ trang chiếu (L06-4-01):** Sarsa với GLIE đã hội tụ về $q_*$ (mạch 3), vậy vì sao lại phải giữ ε cố định? Trang không nói. Lợi ích thứ hai của học khác chính sách (học từ chuyển cũ, do chính sách khác sinh) cũng không có trong mạch; nó chỉ xuất hiện ở câu hỏi tự kiểm tra của mạch Tổng kết.

**2. Các phương pháp.**

- **Q-learning.**
  - *Ý tưởng:* kéo ô vừa thử về phía thưởng một bước, cộng với chiết khấu của ô lớn nhất ở trạng thái kế tiếp.
  - *Các bước:*
    1. Ở trạng thái hiện tại, chọn hành động ε-tham lam theo bảng. Đây là hành vi $b$.
    2. Thực hiện hành động, nhận thưởng và trạng thái kế tiếp.
    3. Nếu trạng thái kế tiếp là trạng thái kết thúc, mục tiêu chỉ là thưởng. Nếu không, mục tiêu là thưởng cộng γ lần ô lớn nhất của hàng kế tiếp.
    4. Kéo ô vừa thử về phía mục tiêu một đoạn bằng bước học.
    5. Chọn hành động kế tiếp theo bảng vừa sửa. Lặp lại đến khi lượt kết thúc hoặc hết ngân sách $L$.
  - *Vì sao giải được bài toán:* mục tiêu là một mẫu của vế phải phương trình Bellman tối ưu. Mẫu này không chứa hành động nào mà hành vi chọn sau bước đó, nên ε cố định không kéo điểm dừng khỏi $q_*$ (L06-4-04, L06-4-05, L06-4-09).
  - *Khác Sarsa:* đọc ô lớn nhất thay ô của $A_{t+1}$; dùng bộ bốn thay bộ năm; chọn hành động sau khi cập nhật; cần độ phủ thay cho GLIE.
  - Câu Trực quan của L06-4-05 («phân phối chuyển khi biết cặp không phụ thuộc hành vi») phải tự giải nén thành «$R_{t+1}, S_{t+1}$ do môi trường quyết định».
  - **Không rút ra được từ trang chiếu (L06-4-09):** vì sao «toán tử co» dẫn tới hội tụ. Trên xe đua cũng không có phép thử nào cho thấy $q_*$ là điểm bất động của Q-learning mà không phải của Sarsa.
- **Lượt chạy tay so sánh (L06-4-07).** Sinh viên kể được: cùng hai lượt, ε = ½, sau lượt 2 Q-learning tham lam chọn nhanh ở Mát, Sarsa chọn chậm.
  - **Không rút ra được từ trang chiếu (L06-4-07):** kết quả này chỉ tạm thời hay là điểm dừng. Thực ra với ε = ½, điểm dừng của Sarsa cũng chọn nhanh (đồ thị L06-3-09 có ε < 6/11). Sinh viên dễ kết luận nhầm rằng Sarsa luôn chọn chậm.
- **Sarsa kỳ vọng (Expected Sarsa, L06-4-11).**
  - *Ý tưởng:* thay ô của một hành động kế tiếp bằng trung bình có trọng số của cả hàng kế tiếp, trọng số là xác suất của chính sách đích. Với π tham lam, công thức cho lại Q-learning; Sarsa là một mẫu của tổng này.
  - **Không rút ra được từ trang chiếu (L06-4-11):** phương pháp này cải thiện điều gì (bỏ nhiễu do rút $A_{t+1}$), điểm dừng của nó, nó học theo hay khác chính sách, và dòng nào của listing thay đổi.
- **Thành tích khi học (L06-4-10).** Sinh viên kể được rằng hành vi của Q-learning lái nhanh ở Mát với xác suất 2/3 (Sarsa 1/3), nên tới Nóng thường hơn và chịu phạt −10 nhiều hơn.
  - **Không rút ra được từ trang chiếu (L06-4-10):** giá trị khi học, 32/17 so với 34/19. Hình chỉ ghi «tắt thăm dò: 2 / 7/2», tức là chiều có lợi cho Q-learning. Hai số kia chỉ xuất hiện ở lời giải L06-4-17.

**3. Các công thức chính.**

- **Phương trình Bellman tối ưu (L06-4-04).** Giá trị tối ưu của một cặp là kỳ vọng của thưởng cộng chiết khấu của ô tối ưu lớn nhất ở trạng thái kế tiếp. Hình có nhãn «mẫu thay kỳ vọng» và «bảng thay $q_*$» nên đọc được. ✓
- **Mục tiêu Q-learning (L06-4-05).** (1) là thưởng một bước vừa nhận; (2) là γ nhân giá trị kế tiếp nếu từ đó đi tham lam. Dòng thay số $Y_2 = 2 + \tfrac12\max(\tfrac34;0) = \tfrac{19}8$. ✓
  - Trong dòng cập nhật $1 + \tfrac12(\tfrac{19}{8}-1)$, ký hiệu ngoặc dưới «$t=0$» khó hiểu. Số 1 thực ra là «ô cũ, đã sửa ở $t=0$».
- **Bảng ba trường hợp cuối lượt (L06-4-08).** Đọc được.
- **Định lý hội tụ (L06-4-09).** Kể được độ phủ và Robbins–Monro. Nội dung của «giả thiết nền» không có trên trang, phải nhớ lại mạch 3.
- **Mục tiêu tổng quát (L06-4-11).** (1) là trọng số của chính sách đích; thay số ra 73/32. ✓ Câu «cùng kỳ vọng» không có dòng số đi kèm: $\tfrac34\cdot\tfrac{19}8+\tfrac14\cdot2=\tfrac{73}{32}$.
- **Phi ví dụ (L06-4-03).** **Không rút ra được từ trang chiếu:** 24/17 là $v_{\pi_{\mathrm{deu}}}(\text{Mát})$ và 7/2 là $v_{\pi_1}(\text{Mát})$. Trang không ghi hai số này là đại lượng nào.
- **Phương trình điểm dừng (L06-4-16).** Hệ số ⅔, ⅓ và ¼ = γ·½ được giải thích. ✓

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Vị trí trong bài | Nhận xét |
|---|---|---|
| 1. Bài toán (giới hạn Bài 05: dự đoán chỉ đánh giá chính sách cố định, cải thiện theo $v$ cần $p$) | L06-1-02, L06-1-05 | đủ |
| 2. Ví dụ chung (xe đua, γ = ½, hai lượt) | L06-1-06, L06-1-07 | đủ |
| 3. Ứng dụng có nguồn | L06-1-10 | tên tác giả chỉ có ở L06-5-07, không có trên mặt trang ứng dụng (ngoài mạch này, không chấm) |
| 4. Tính chất (cần $q$; phải thăm dò; cải thiện trong lớp ε-mềm) | L06-2-01 → L06-2-08 | đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | L06-2-10, L06-2-11 | đủ |
| 6. Listing | L06-2-12 | đủ |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | đủ |
| 8. Cài đặt | L06-2-15 | đủ |
| 9. Đánh giá (ε cố định, GLIE, chi phí) | L06-2-16 → L06-2-19 | đủ |
| 10. Cải tiến (Sarsa ở mạch 3, Q-learning ở mạch 4) → bài tập | mạch 3, mạch 4 | xem chi tiết mạch 4 dưới đây |

Vòng rút gọn của mạch 4:
- Giới hạn có con số: L06-4-01 ✓.
- Khái niệm cần dùng: L06-4-02, L06-4-03.
- Ý tưởng: L06-4-04 ✓.
- Chỗ thay đổi: L06-4-05, L06-4-06 ✓.
- Chạy tay trên cùng lượt: L06-4-07 ✓.
- Đánh giá: L06-4-09, L06-4-10, L06-4-12.
- Câu hỏi: L06-4-13 ✓. Bài tập: L06-4-14 ✓. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối: L06-4-15 → L06-4-17 ✓.

**Chỗ lệch trình tự (trừ ở «Mạch dẫn dắt»):**
1. **L06-4-10 trước L06-4-16/17.** Trang kết luận «Sarsa thu không ít hơn» nhưng các số chứng minh điều đó (32/17, 34/19) chỉ được tính ở lời giải bài tập. Đánh giá đứng trước dữ liệu của nó.
2. **L06-4-11 chen giữa đánh giá (L06-4-10) và so sánh (L06-4-12).** Đây là một biến thể mới nhưng không có vòng rút gọn: không có giới hạn nào gọi nó ra, không có chỗ đổi trong listing, không có dòng đánh giá. Nó cũng không có mặt trong bảng L06-4-12.
3. **L06-4-08 gần như lặp lại «Cài đặt Sarsa».** Vòng rút gọn không đòi trang này, và trang không nêu điểm nào riêng của Q-learning. Hiện nó là trang ít đẩy mạch tiến lên nhất.
4. **L06-4-03 thiếu một phần khung khái niệm.** Không có ví dụ dương cho $b \ne \pi$, phi ví dụ không có nhãn, thiếu tính chất và thiếu liên hệ thực tế.

## Góp ý theo trang

**L06-4-01** (Ý đồ của mạch)
- Thiếu lý do phải giữ ε cố định. Sửa câu cuối, độ dài gần như cũ: «Muốn giữ ε cố định, hay học từ chuyển cũ do chính sách khác sinh, mà vẫn học được $q_*$, thì mục tiêu phải đánh giá chính sách tham lam.»

**L06-4-02 / L06-4-03** (Mạch dẫn dắt; Liên kết ví dụ–toán)
- Thêm ví dụ $b \ne \pi$ dựng trên ví dụ chung: «Ví dụ. $b \ne \pi$: ở Nóng, $b$ thực hiện nhanh, còn $\pi$ tham lam đọc ô chậm (trang sau).»
- Gắn nhãn cho phi ví dụ và nêu đúng một thuộc tính bị vi phạm: «Phi ví dụ. Với dữ liệu của $\pi_{\mathrm{deu}}$, trung bình lợi tức cho $v_{\pi_{\mathrm{deu}}}(\text{Mát}) = \tfrac{24}{17}$, không cho $v_{\pi_1}(\text{Mát}) = \tfrac72$: mục tiêu vẫn đánh giá $b$.»
- Để giữ trần âm tiết, bỏ hai nhãn rời «cùng chính sách: b = π / khác chính sách: b ≠ π» dưới hình, vì định nghĩa đã nói.
- Phần tính chất đặt ở L06-4-05: «mục tiêu không chứa hành động nào của $b$».
- Phần liên hệ thực tế đặt thành một dòng ở L06-4-12 (xem dưới).

**L06-4-04** (Mạch dẫn dắt)
- Câu «Lượt 1, $t=2$: hai cách chọn ở Nóng.» là cụm cụt. Viết lại: «Ở lượt 1, bước $t=2$, xe vừa tới Nóng và có hai cách đọc hàng $Q(\text{Nóng},\cdot)$.»

**L06-4-05** (Liên kết ví dụ–toán; Cân bằng)
- Đổi nhãn ngoặc dưới «$t=0$» thành «ô cũ», cho khớp hình L06-4-04.
- Viết rõ câu Trực quan: «Khi đã biết cặp, $R_{t+1}$ và $S_{t+1}$ do môi trường quyết định; mục tiêu không chứa hành động nào của $b$, nên khi $Q = q_*$ mục tiêu có kỳ vọng $q_*$ với mọi hành vi.»

**L06-4-06** (Từ lý thuyết đến thuật toán)
- Thiếu chú giải cho các dòng tô. Thêm như ở SARSA: «Dòng tô khác SARSA: mục tiêu đọc ô lớn nhất; hành động được chọn sau khi cập nhật.»
- Thêm «CHỌN-ε-THAM-LAM, CẬP-NHẬT-Q như SARSA» vào dòng «Đầu vào».

**L06-4-07** (Liên kết ví dụ–toán; Hiểu trực quan thuật toán)
- **Nguy cơ hiểu sai.** Dòng cuối «Tham lam ở M: Q-learning nh, Sarsa ch» ở ε = ½ dễ bị đọc như kết quả cuối cùng. Thêm: «Sau hai lượt, khác biệt này còn tạm thời: với ε = ½, điểm dừng của Sarsa cũng chọn nhanh.»
- Cột «Bộ bốn» giấu $A_{t+1}$ mà Sarsa đọc. Ghi thêm phần tử thứ năm bằng màu xám, ví dụ «(M, nh, 2, N) · nh».
- Ở hàng (2, 0), ghi chú bảng nào đọc giá trị nào: «Sarsa đọc 3/2, Q-learning đọc 27/16».
- Chữ «Q» dùng cho trạng thái Quá nhiệt trùng với bảng $Q$ ngay trên cùng trang. Viết «kết thúc» trong cột $S_{t+1}$.
- Viết lại cụm cụt «Vàng: đọc ô khác; khung: bảng đã khác.» thành: «Ô vàng: hai thuật toán đọc ô khác nhau. Ô có khung: hai bảng đã khác nhau trước bước này.»
- Thêm một câu nối với học khác chính sách: «Hai thuật toán học trên cùng hai lượt; Q-learning học được từ lượt do hành vi bất kỳ sinh ra.»

**L06-4-08** (Mạch dẫn dắt; Trực quan hóa)
- Thay nội dung bằng các điểm riêng của Q-learning:
  - ở điểm cắt $L$, không phải rút một hành động chỉ để tính mục tiêu (khác SARSA);
  - hành động được chọn sau khi cập nhật, nên dùng bảng mới nhất;
  - giữ câu «tắt thăm dò sau khi học».
- Dùng lại hình ba trường hợp của «Cài đặt Sarsa» và bỏ ô «chỉ để tính mục tiêu».

**L06-4-09** (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)
- Ghi rõ «giả thiết nền như Sarsa: MDP hữu hạn, thưởng bị chặn».
- Thêm phần trực giác trên ví dụ chung. Trang chưa có hình nên trần 50, còn chỗ:
  «Trên xe đua, ε = ⅔, thay $q_*$ vào mục tiêu ở (Mát, nhanh):
  Q-learning: $2+\tfrac12(\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52)=\tfrac72=q_*(\text{M},\text{nh})$, không phụ thuộc ε;
  Sarsa: $2+\tfrac12(\tfrac12\cdot\tfrac{13}4+\tfrac12\cdot(-\tfrac53))=\tfrac{115}{48}\ne\tfrac72$.»
  Đây là dòng chứng minh điểm bất động mà định lý đang thiếu.

**L06-4-10** (Trực quan hóa; Liên kết ví dụ–toán; Ranh giới)
- Hình chưa mang kết luận của trang. Dưới mỗi cột, đổi ô hiện có thành hai dòng: «khi học: 32/17» và «tắt thăm dò: 2» cho Sarsa; «khi học: 34/19» và «tắt thăm dò: 7/2» cho Q-learning.
- Thêm điều kiện còn thiếu: «Với ε = ½, hai điểm dừng cùng tâm $\pi_1$: hai thuật toán chọn như nhau và thu như nhau, $\tfrac{140}{67}$.»
- Viết lại câu đầu: «Với ε = ⅔ cố định, hành vi ở điểm dừng của Sarsa là chính sách ε-mềm tốt nhất.»
- Nhãn cạnh «nhanh: 1/3» dễ bị đọc như xác suất chuyển sang Nóng. Ghi «chọn nhanh: 1/3».

**L06-4-11** (Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán)
- Hình chỉ vẽ một trong ba cách đọc, dù tiêu đề là «ba cách» (xem đề xuất hình).
- Thêm một dòng đánh giá: «Với π bằng hành vi, Sarsa kỳ vọng có cùng điểm dừng với Sarsa và bỏ nhiễu do rút $A_{t+1}$; mỗi bước đọc cả hàng.»
- Ghi «tham lam (ε = 0)» ở chú thích (1), để thấy rõ quan hệ tổng quát–riêng.

**L06-4-12** (Mạch dẫn dắt)
- Thêm dòng «Điểm dừng khi ε cố định»: $q$ của chính sách ε-mềm tốt nhất cho Monte Carlo và Sarsa; $q_*$ cho Q-learning.
- Thêm dòng «Dùng chuyển do chính sách khác sinh»: không / không / có, như DQN trên Atari (Mnih và cộng sự, 2015). Dòng này là phần liên hệ thực tế cho khái niệm học khác chính sách.

**L06-4-13**
- Lời giải nên thêm: «Khi hành vi chọn đúng hành động tham lam, hai mục tiêu trùng nhau.» Câu này dẫn sang ý «ε nhỏ thì hai thuật toán cùng chọn».

**L06-4-17**
- Viết lại cụm cụt «(d) Giá trị ở Mát:» thành «(d) Bảng dưới so giá trị ở Mát của hai thuật toán.»

## Đề xuất hình

1. **L06-4-11, «ba cách đọc hàng Nóng».** Ba khung cạnh nhau, khung nào cũng có hàng Nóng (chậm 3/4, nhanh 0):
   - *Sarsa:* một mũi tên tới ô mà hành vi rút (nhanh), cho $Y = 2$.
   - *Sarsa kỳ vọng:* hai đường tô vàng có trọng số 3/4 và 1/4, cho $Y = 73/32$.
   - *Q-learning:* trọng số 1 trên ô lớn nhất, cho $Y = 19/8$.
   - Dưới ba khung là một trục số có ba điểm 2 ≤ 73/32 ≤ 19/8 và chú thích «kỳ vọng của Sarsa: ¾·19/8 + ¼·2 = 73/32».
2. **L06-4-10, nếu còn chỗ thay cho hình hai cột.** Biểu đồ cột nhóm, hai nhóm ε = ½ và ε = ⅔:
   - mỗi nhóm có hai cặp cột «khi học» và «tắt thăm dò», mỗi cặp gồm Sarsa và Q-learning;
   - ε = ½: 140/67 và 140/67; 7/2 và 7/2;
   - ε = ⅔: 32/17 và 34/19; 2 và 7/2;
   - chú thích: «chỉ khi ε lớn, hai thuật toán mới khác nhau».
3. **L06-4-09 (tùy chọn, hình kết quả trên ví dụ chung).** Đồ thị $Q(\text{Mát},\cdot)$ theo số lượt, ε = ⅔, $\alpha = 1/N$. Đường Q-learning tiến về 11/4 và 7/2, đường Sarsa tiến về 33/17 và 30/17; các giá trị đích vẽ bằng đường ngang nét đứt. Nếu dùng hình này, trần của trang hạ xuống 40.

## Ranh giới với Bài 02–05 và các yêu cầu chung

- Phương trình Bellman tối ưu chỉ được nhắc lại (L06-4-04), không định nghĩa lại. ✓
- Điều kiện hội tụ của Q-learning đúng: độ phủ và Robbins–Monro theo cặp. Bảng L06-4-12 ghi đúng điều kiện của Sarsa và ghi «chưa có định lý» cho Monte Carlo với GLIE. ✓
- Thiếu vế «với ε nhỏ thì hai bên cùng chọn» (L06-4-07, L06-4-10). Không trang nào khẳng định Q-learning tốt hơn, nhưng dòng kết thúc của lượt chạy tay ngầm gợi ý như vậy.
- Quan hệ tổng quát–riêng:
  - học theo chính sách là trường hợp $b = \pi$: có (L06-4-02) ✓;
  - tham lam là ε-tham lam với ε = 0: chưa ghi trong mạch, nên thêm ở L06-4-11.
- Câu chưa đủ nghĩa: L06-4-04, L06-4-07, L06-4-09 («giả thiết nền;»), L06-4-11 («Lượt 1, $t=2$:»), L06-4-17.
- Tên chưa giải thích ở lần dùng đầu: «bộ bốn» (L06-4-07), nên ghi $(S_t, A_t, R_{t+1}, S_{t+1})$; «toán tử co» (L06-4-09).

## Câu hỏi cho tác giả

- L06-4-02 định nghĩa hai cặp: hành vi/đích và học theo/khác chính sách. Nếu tính là hai phần tử mới thì trang vượt luật ≤ 1 phần tử mới mỗi trang. Tách trang thì phải thêm trang, có thể vượt trần 72 trang. Tác giả có coi cặp «học theo/khác chính sách» là hệ quả của cặp $b$/$\pi$, tức chỉ một phần tử, không? Điểm này không tính vào bảng điểm.

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L06-4-01 nêu rõ giới hạn bằng số, nhưng vì sao phải giữ ε cố định (hay học từ dữ liệu khác) khi Sarsa với GLIE đã về $q_*$ thì phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: Q-learning kể lại được từng bước và lý do; nhưng không biết kết quả chạy tay ở L06-4-07 là tạm thời hay điểm dừng, và L06-4-11 không nói Sarsa kỳ vọng giải quyết điều gì. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: L06-4-10 kết luận trước khi có số (số ở L06-4-17), L06-4-11 chen vào mà không có vòng rút gọn, L06-4-08 gần như lặp lại trang của Sarsa. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình ở L06-4-01 và L06-4-04 mang ý chính, nhưng hình L06-4-10 thiếu số khi học cho chính kết luận của nó, hình L06-4-11 chỉ vẽ một trong ba cách, còn L06-4-08 và L06-4-09 toàn chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: các mục tiêu đều có dòng thay số, nhưng các số ở phi ví dụ L06-4-03 không có tên đại lượng và định lý L06-4-09 chưa có dòng thay $q_*$ của xe đua. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: có trực giác (L06-4-05) và một dòng ý tưởng chứng minh, nhưng kết quả hội tụ chính chưa được kiểm điểm bất động trên ví dụ chung. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng hành vi $b$ gắn với độ phủ, dòng đích tham lam gắn với Bellman tối ưu, việc chọn sau cập nhật có lý do; còn thiếu chú giải cho dòng tô và chỗ đổi trong listing của Sarsa kỳ vọng. |
