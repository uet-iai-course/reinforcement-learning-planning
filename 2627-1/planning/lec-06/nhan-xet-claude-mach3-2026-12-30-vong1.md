# Nhận xét của Claude CLI (thay Codex): mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 13 trang (L06-3-00, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-05, L06-3-06, L06-3-07, L06-3-08, L06-3-09, L06-3-10, L06-3-11, L06-3-12).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sarsa: mục tiêu một bước theo chính sách" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/3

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
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L06-3-00, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-05, L06-3-06, L06-3-07, L06-3-08, L06-3-09, L06-3-10, L06-3-11, L06-3-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 3 «Sarsa: mục tiêu một bước theo chính sách» (L06-3-00 … L06-3-12)

## Kể lại như sinh viên

*Phần này chỉ dựa vào ảnh và chữ trên 13 trang, cộng với những gì sinh viên đã học ở mạch 1–2.*

### 1. Ý đồ của phần này

Điều khiển Monte Carlo ở mạch trước chỉ sửa bảng $Q$ khi lượt kết thúc. Trên xe đua, nếu xe theo chính sách luôn chậm, hoặc theo $\pi_*$ (nhanh ở Mát, chậm ở Nóng), thì xe không bao giờ vào Quá nhiệt. Lượt không kết thúc, nên Monte Carlo không có mẫu nào (L06-3-01). Sarsa sửa từng ô ngay sau mỗi chuyển. Nó dùng một phần thưởng thật cộng giá trị mà bảng đang ghi cho cặp kế tiếp, nên không phải chờ hết lượt. Mạch đi theo thứ tự: giới hạn của Monte Carlo → ý tưởng một bước → định nghĩa mục tiêu → thuật toán → chạy tay lượt 1 → cài đặt → điều kiện bước học → định lý hội tụ → điều gì xảy ra khi ε cố định → so sánh với Monte Carlo → câu hỏi và bài tập.

**Không rút ra được từ trang chiếu:**
- **L06-3-01.** Monte Carlo của mạch trước sinh lượt bằng chính sách ε-tham lam với ε > 0, và khi đó lượt vẫn kết thúc. Trang không nói Monte Carlo phải chờ bao lâu khi ε nhỏ. Con số duy nhất trên trang là $1+\tfrac12+\tfrac14+\dots=2$, và nó không đo giới hạn này.
- **L06-3-00.** Tiêu đề mạch có cụm «theo chính sách», nhưng không trang nào trong mạch giải thích cụm này.

### 2. Các phương pháp xuất hiện

**Sarsa dạng bảng**
- **Ý tưởng.** Đi một bước thật, rồi lấy giá trị bảng đang ghi cho cặp (trạng thái kế tiếp, hành động kế tiếp đã chọn) thay cho phần tương lai.
- **Các bước:**
  1. Quan sát trạng thái đầu và chọn hành động theo ε-tham lam.
  2. Thực hiện hành động, nhận phần thưởng và trạng thái mới.
  3. Nếu trạng thái mới không kết thúc, chọn ngay hành động kế tiếp theo ε-tham lam trên bảng hiện tại, trước khi sửa bảng.
  4. Lập mục tiêu: phần thưởng cộng γ nhân ô của cặp kế tiếp. Nếu đã kết thúc thì mục tiêu chỉ là phần thưởng.
  5. Kéo ô của cặp vừa làm về phía mục tiêu, theo một tỉ lệ bằng bước học.
  6. Thực hiện đúng hành động đã chọn ở bước 3, rồi lặp lại cho đến khi lượt kết thúc hoặc chạm ngân sách $L$.
- **Vì sao giải được vấn đề.** Mỗi chuyển đã đủ để cập nhật, nên lượt không kết thúc vẫn học được. L06-3-06 cho thấy ô (Mát, chậm) đi $0\to\tfrac12\to\tfrac78\to\dots\to2$. Bảng ghi giá trị theo cặp nên chọn hành động không cần $p$. ε-tham lam bảo đảm vẫn thăm dò.
- **Khác Monte Carlo ở đâu.** Mục tiêu là $R+\gamma Q$ thay cho $G_t$. Bảng được cập nhật sau mỗi chuyển, chỉ cần nhớ một chuyển. Có định lý hội tụ về $q_*$ (L06-3-10).

**Sarsa với ε cố định (L06-3-09).** Nếu bảng ổn định, nó là $q$ của chính chính sách ε-tham lam theo bảng đó, vì khi ấy mục tiêu có kỳ vọng bằng bảng. Với ε = ⅔, bảng ổn định chọn chậm ở Mát, còn $\pi_*$ chọn nhanh. Lý do nằm ở hình: ở Nóng, chính sách vẫn lái nhanh vào Quá nhiệt với xác suất ⅓.

**Không rút ra được từ trang chiếu:**
- **L06-3-08.** Vì sao «mục tiêu dần đọc ô lớn nhất» lại dẫn tới đúng $q_*$. Trang không nhắc phương trình Bellman tối ưu, và không có số nào trên ví dụ.
- **L06-3-04 và L06-3-06.** Vì sao phải chọn $A_{t+1}$ một lần rồi thực hiện đúng hành động đó. Trang nói *làm gì*, không nói *để làm gì*: để mục tiêu là mẫu của $q_\pi(S_{t+1},A_{t+1})$ với chính hành động xe sẽ làm.

### 3. Các công thức chính

| Công thức | Kể lại bằng lời | Còn thiếu |
|---|---|---|
| Phương trình Bellman cho $q_\pi$ (L06-3-02) | Giá trị một cặp bằng trung bình của thưởng một bước cộng γ nhân giá trị cặp kế tiếp, khi tác tử theo π. | Đủ. |
| $Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$, $\delta_t=Y_t-Q(S_t,A_t)$ (L06-3-03) | (1) là thưởng thật; (2) là giá trị bảng ghi cho cặp kế tiếp đã chọn, nhân chiết khấu; (3) là ước lượng cũ. δ dương thì ô bị kéo lên. Bước học α quyết định kéo bao nhiêu (L06-3-04, L06-3-10). | Đủ. |
| Điều kiện Robbins–Monro theo cặp (L06-3-07) | $\sum\alpha=\infty$: đủ sức quên giá trị đầu. $\sum\alpha^2<\infty$: nhiễu tắt dần. | Trang không nói $n$ là lần cập nhật thứ $n$ của cặp, tức $N(s,a)$; sinh viên phải đoán từ listing. Dòng «$1/(t+1)$, cặp ở $t=2^n$» không rút ra được: ai đếm $t$, cặp được ghé khi nào, vì sao tổng hữu hạn. |
| Phương trình Bellman cho $v$ với ε = ⅔ (L06-3-09) | ⅔ và ⅓ là xác suất của chính sách. ½ trong ngoặc là γ. | Không rút ra được: (i) ⅔ = 1 − ε + ε/2 lấy từ đâu; (ii) hệ số ½ trước $(v(\mathrm M)+v(\mathrm N))$ là xác suất chuyển. Riêng nhánh (Nóng, chậm) chưa trang nào trước đó cho số ½. (iii) $-\tfrac8{17}=\tfrac12(v(\mathrm M)+v(\mathrm N))$ không có dòng tính. Ngoài ra, hai dòng phương trình **chồng lên nhau** trên ảnh, phân số ⅔ và ½ đè nhau, không đọc được. |
| $Q_t\to q_*$ hầu chắc chắn (L06-3-08) | Đọc được kết luận và ba giả thiết. | Trang không nhắc GLIE gồm «mọi cặp được chọn vô hạn lần». |

**Các chỗ cần sửa trước:** L06-3-01 (độ lớn của giới hạn), L06-3-09 (công thức chồng chữ, xác suất chuyển, ⅔), L06-3-08 (cầu nối từ GLIE tới $q_*$), L06-3-07 (dòng $2^n$), L06-3-00 (cụm «theo chính sách»).

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

### Cả bài: một bài toán, điều khiển phi mô hình

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L06-1-05 | ✓ |
| 2. Ví dụ (xe đua, γ = ½, hai lượt) | L06-1-06, L06-1-07 | ✓ |
| 3. Ứng dụng có nguồn | L06-1-10; nguồn ở L06-5-07 | ✓. Tàu lượn và DRAM dùng Sarsa, mạch 3 có thể gọi lại. |
| 4. Tính chất (cần $q$; thăm dò; lớp ε-mềm) | L06-2-01 … L06-2-08 | ✓ |
| 5. Ý tưởng kèm cập nhật tính tay | L06-2-10, L06-2-11 | ✓ |
| 6. Listing | L06-2-12 | ✓ |
| 7. Chạy tay hiện dần | L06-2-13, L06-2-14 | ✓ |
| 8. Cài đặt | L06-2-15 | ✓ |
| 9. Đánh giá | L06-2-16 … L06-2-19 | ✓ |
| 10. Cải tiến, bài tập | **mạch 3 (Sarsa)**, mạch 4 (Q-learning); bài tập L06-2-21, L06-3-12, L06-4-14; tổng hợp L06-4-15 … 17 | Xem bảng dưới. |

### Bước 10 trong mạch 3 (vòng rút gọn của cải tiến)

| Bước con theo yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | L06-3-01 | **Lệch.** Có giới hạn, nhưng con số trên trang ($=2$) là giá trị của vòng chậm, không đo giới hạn. Câu «không có mẫu nào» chỉ đúng cho chính sách tất định. Monte Carlo của bài luôn có ε > 0. |
| Ý tưởng kèm một cập nhật tính tay | L06-3-02 | ✓ Ô (Mát, nhanh) đi 0 → 1. |
| Chỗ thay đổi | L06-3-03, L06-3-04 | ✓ Có dòng tô. Nhưng câu «dòng tô khác MC-ĐIỀU-KHIỂN» nói nhẹ quá: cấu trúc vòng lặp cũng khác (không SINH-LƯỢT, không TÍNH-LỢI-TỨC, không tập 𝒱). |
| Chạy tay trên cùng lượt | L06-3-05 | ✓ Lượt 1, hiện dần, ngay sau listing. |
| Cài đặt | L06-3-06 | ✓ Ba trường hợp cuối bước. Dòng dãy $Q(\mathrm M,\mathrm{ch})$ đặt lạc chỗ, không có bối cảnh. |
| Kết quả và đánh giá | L06-3-07 … L06-3-10 | Có điểm bất động (L06-3-06, L06-3-09) và hội tụ (L06-3-08). **Thiếu phương sai và chi phí thời gian** (L06-3-10). |
| Câu hỏi | L06-3-11 | ✓ |
| Bài tập | L06-3-12 | ✓ Không có lời giải trên mặt trang. |

Mạch đi vòng gần đủ, không chỉ vòng rút gọn. Luật cho phép điều đó. Nhưng deck đang ở đúng 72 trang (11 + 22 + 13 + 18 + 8), nên mọi đề xuất dưới đây đều sửa tại chỗ, không thêm trang.

---

## Đối chiếu các yêu cầu chung của tác giả

- **Dòng khóa L06-3-00:** ✓ năm cụm, đều là kiến thức thu được.
- **Khung khái niệm.**
  - *Mục tiêu Sarsa* (L06-3-03) có định nghĩa, ví dụ và tính chất, nhưng **thiếu phi ví dụ và liên hệ thực tế**.
  - *Robbins–Monro theo cặp* (L06-3-07) có đủ. Mỗi phi ví dụ vi phạm đúng một vế, có dòng thực hành.
  - *Điểm dừng khi ε cố định* (L06-3-09) có ví dụ, nhưng không có phi ví dụ (vd. tâm $\pi_1$ không dừng). Phi ví dụ đó đã nằm trong bài tập tổng hợp, chấp nhận được.
- **Quan hệ tổng quát–riêng.**
  - «Sarsa như TD(0) nhưng đọc ô cặp» ✓.
  - Bỏ lỡ cơ hội nêu «tham lam là ε-tham lam với ε = 0». Dãy $0\to\tfrac12\to\dots\to2$ ở L06-3-06 chính là Sarsa với ε = 0 bị kẹt ở $\pi_{\mathrm{ch}}$, nhưng trang gọi nó là «chính sách luôn chậm».
- **Câu đủ nghĩa, không cụm cụt.**
  - L06-3-07: «$1/(t+1)$, cặp ở $t=2^n$» và «…, thực hành» là cụm cụt.
  - L06-3-09: nhãn hình «điểm dừng, giá trị đúng» là cụm cụt.
  - L06-3-04: «Đầu vào: thêm lịch…» không rõ thêm so với gì.
  - L06-3-05: «Ở t = 1, chọn nhanh theo ô vừa sửa» thiếu chủ thể và chỗ chọn.
- **Tên giải thích ở lần dùng đầu.**
  - «theo chính sách» (L06-3-00) chưa giải thích trong mạch.
  - Gốc tên Sarsa chỉ ngầm qua năm chữ S, A, R, S, A trên hình L06-3-02.
  - «bộ năm» được mạch 4 và mạch 5 dùng như đã biết, nhưng mạch 3 chưa gọi tên.
- **Ranh giới với Bài 02–05.**
  - L06-3-03 gắn nhãn «Định nghĩa» cho *sai số TD*; L06-3-07 gắn «Định nghĩa» cho *điều kiện Robbins–Monro*. Nếu Bài 05 đã định nghĩa hai thứ này khi học TD(0) và bước học, đây là định nghĩa lại. Phần mới thật sự chỉ là «mục tiêu Sarsa» và «đếm theo cặp».
  - Giả thiết hội tụ đúng với Singh và cộng sự (2000), nhưng nên ghi rõ trên trang rằng GLIE chứa «mọi cặp được thử vô hạn lần».
  - Monte Carlo với GLIE được ghi «chưa có định lý» ✓.
  - Không có khẳng định «Q-learning tốt hơn» ✓.
  - L06-3-09 nêu đúng điều kiện ε lớn qua hình (ngưỡng 6/11), nhưng chữ trên trang chỉ nói «Bảng chọn chậm ở Mát; π_* chọn nhanh», không kèm điều kiện ε.

---

## Góp ý theo trang (sửa tại chỗ, giữ trần)

**L06-3-01. Nêu giới hạn bằng con số đo đúng giới hạn.**
- Thay dòng «$1+\tfrac12+\tfrac14+\cdots=2$» bằng một dải ba cột nhỏ: *Độ dài trung bình của một lượt từ Mát, chính sách ε-tham lam tâm $\pi_1$*.
  - ε = ½: ≈ 11 bước (32/3).
  - ε = 0,1: ≈ 42 bước.
  - ε = 0,01: ≈ 400 bước.
  - Chú thích: «Monte Carlo cập nhật một lần sau chừng ấy bước; Sarsa cập nhật sau từng bước. ε → 0 thì lượt dài vô hạn.» (Công thức $2/(e(1-e))$ với $e=\varepsilon/2$, tính bằng mô hình, chỉ để đối chiếu.)
- Hàng Monte Carlo của hình: ghi giá trị đã biết từ L06-2-13 (7/4, −½, −10).
- Hàng Sarsa: thay bốn số chưa có đường tính (1, ¾, 3/2, −5) bằng dấu «sửa ngay ở t = 0, 1, 2, 3». Các số sẽ hiện ở L06-3-05.
- Có thể thay câu dài bên phải bằng: «Bộ điều khiển DRAM chạy liên tục, không có lượt kết thúc (Ipek và cộng sự, 2008).» Câu này vừa là liên hệ thực tế, vừa giữ trần 40.

**L06-3-02.** Thêm dưới hình một nhãn: «bộ năm (S, A, R, S, A) cho tên Sarsa».

**L06-3-03. Khung khái niệm.**
- Đổi ví dụ sang $t=2$, nơi Sarsa đọc ô của bước thăm dò:
  - $Y_2=2+\tfrac12\cdot Q(\mathrm N,\mathrm{nh})=2$.
  - **Phi ví dụ** (vi phạm đúng một thuộc tính: «ô của hành động đã chọn»): đọc ô lớn nhất, $2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$, không phải mục tiêu Sarsa.
- Thêm một tính chất: «Mục tiêu đọc ô của hành động do chính chính sách đang chạy chọn, kể cả khi thăm dò: Sarsa học *theo chính sách*.» Câu này lấp chỗ trống của tiêu đề mạch và chuẩn bị cho trường hợp $b=\pi$ ở mạch 4.
- Nếu Bài 05 đã có δ thì đổi thành «Nhắc lại: sai số TD». Bỏ dòng $\delta_1$ (đã có ở L06-3-05) để giữ trần.

**L06-3-04.**
- Đổi chữ ký thành SARSA(γ, ε, K, L), cho khớp MC-ĐIỀU-KHIỂN(γ, ε, K, L).
- «Đầu vào: như MC-ĐIỀU-KHIỂN, thêm lịch $\alpha_n(s,a)$; CHỌN-ε-THAM-LAM như ở đó.»
- Gắn lý do vào dòng tô bằng chú thích ▷:
  - dòng 2.3: «▷ cần $A_{t+1}$ để lập mục tiêu, và sẽ thực hiện đúng nó»;
  - dòng 2.4: «▷ sửa ngay, không chờ hết lượt».
- Thay câu «Dòng tô khác MC-ĐIỀU-KHIỂN…» bằng: «Khác MC-ĐIỀU-KHIỂN: không sinh cả lượt; mỗi chuyển chọn $A_{t+1}$ (2.3) rồi cập nhật ngay (2.4).»

**L06-3-05.**
- Thêm cột $\pi_\varepsilon(A_{t+1}\mid S_{t+1})$, lần lượt ½ (đồng hạng ở Nóng), ¾ (tham lam ở Mát), ¼ (thăm dò ở Nóng), «—». Bỏ bảng nhỏ «t = 2» và câu «Ở t = 1…»; cột mới mang cả hai ý.
- Tô nền các ô tham lam của bảng cuối thay cho in đậm (in đậm trên ảnh khó thấy).

**L06-3-06.**
- Giữ hình ba trường hợp; hình này tốt.
- Viết lại dòng cuối có bối cảnh: «Lượt không kết thúc vẫn học được. Sarsa với ε = 0 (tham lam), lần đầu chọn chậm, kẹt ở $\pi_{\mathrm{ch}}$; ô (Mát, chậm) tiến về $2=v_{\pi_{\mathrm{ch}}}(\mathrm M)<\tfrac72$.» Câu này nối giới hạn ở L06-3-01, chỗ «tham lam bị kẹt» ở L06-1-09, và quan hệ ε = 0.
- Nhắc trong ghi chú bài giảng một chi tiết: gọi CHỌN-ε-THAM-LAM ở điểm cắt cũng tăng $N(s)$ dù hành động không được thực hiện.

**L06-3-07.**
- Nếu Bài 05 đã có điều kiện Robbins–Monro thì đổi «Định nghĩa.» thành «Nhắc lại:», và nêu phần mới: «$n$ là số lần cập nhật cặp $(s,a)$, tức $N(s,a)$».
- Viết lại dòng thứ ba thành câu: «bước $1/(t+1)$ đếm theo đồng hồ chung, cặp chỉ được ghé ở $t=2^n$: tổng $\sum 1/(2^n+1)$ hữu hạn».

**L06-3-08. Thêm trực giác trên ví dụ, trong trần 50.**
- Giả thiết: «$(\pi_t)$ là GLIE: mọi cặp được chọn vô hạn lần, tham lam trong giới hạn».
- Trực quan: «Với $\varepsilon_n=1/n$ ở Nóng, mục tiêu của (Mát, nhanh) đọc ô tham lam (Nóng, chậm) với xác suất $1-\tfrac1{2n}$: ½, ¾, 0,95 khi $n$ = 1, 2, 10.»
- Ý tưởng chứng minh: «mục tiêu Sarsa = mục tiêu đọc ô lớn nhất + phần lệch; GLIE đưa phần lệch về 0; phần chính là mẫu của phương trình Bellman tối ưu (nhắc lại), có nghiệm duy nhất $q_*$; Robbins–Monro làm nhiễu tắt dần.»

**L06-3-09. Sửa lỗi hiển thị trước tiên.**
- Bỏ khoảng âm `\\[-6pt]` trong khối aligned; hai dòng đang chồng chữ.
- Thêm «Lưu ý: số đúng, tính bằng mô hình ($p=\tfrac12$ ở các nhánh), chỉ để đối chiếu; ε = ⅔, $m=2$: hành động tâm $1-\varepsilon+\varepsilon/2=\tfrac23$.»
- Ghi $-\tfrac8{17}=\tfrac12\bigl(\tfrac{32}{17}-\tfrac{48}{17}\bigr)$ trong ô bảng.
- Thay câu cuối bằng câu có điều kiện: «ε > 6/11: bảng ổn định chọn chậm ở Mát, khác $\pi_*$; ε < 6/11: cùng chọn nhanh.»
- Đổi nhãn hình «điểm dừng, giá trị đúng» thành «Chênh lệch tại điểm dừng của Sarsa theo ε».
- Trang đang sát trần 40, nên rút gọn Nhận xét: «Bảng ổn định là $q$ của chính chính sách ε-tham lam theo nó.»

**L06-3-10. Bổ sung đánh giá.**
- Thay hàng «Cần lượt kết thúc» (trùng ý «Cập nhật lúc nào») bằng hàng **«Phương sai mục tiêu»**: ô (Mát, nhanh) qua hai lượt nhận 7/4 rồi −3 với Monte Carlo, nhận 2, 2, −½ với Sarsa.
- Hàng «Chệch» thêm số: «(Nóng, chậm) sau lượt 1: Monte Carlo −½, chứa cú phạt −10 về sau; Sarsa ¾, đọc $Q(\mathrm M,\mathrm{nh})=1$ khi chưa thấy phạt.»
- Thêm hàng «Thời gian mỗi bước: $O(m)$», ở cả hai cột.
- Có thể vẽ hàng phương sai thành biểu đồ chấm: trục giá trị từ −3 đến 2, hai dãy chấm Monte Carlo và Sarsa.

**L06-3-11.**
- Thêm dòng nguồn của 7/8: «sau $t=0$ của lượt 2: (Mát, chậm) nhận $1+\tfrac12\cdot\tfrac32=\tfrac74$».
- Trong bảng sai lầm, đặt tên lỗi bằng lời: a «đọc ô lớn nhất», c «trung bình theo $\pi_\varepsilon$», d «lợi tức Monte Carlo».

**L06-3-12.** Gộp hai quy ước trùng nhau ($Q(S_T,\cdot)=0$ và $Q(S_T,A_T)=0$) để giảm số ký hiệu nội dòng; trang đang vượt ≤ 4.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L06-3-01: giới hạn không có con số đo nó; với ε > 0, sinh viên không thấy Monte Carlo «kém» tới đâu.
  - L06-3-00: «theo chính sách» không được giải thích trong mạch.
- **Hiểu trực quan thuật toán**
  - L06-3-04 và L06-3-06: thiếu lý do của «chọn một lần rồi thực hiện».
  - L06-3-08: không có cầu nối từ GLIE tới $q_*$.
- **Mạch dẫn dắt**
  - L06-3-01: lệch bước «giới hạn nêu bằng một con số».
  - L06-3-06: kết quả điểm bất động đặt ở trang cài đặt, không có bối cảnh.
  - L06-3-10: bước «đánh giá» thiếu phương sai và chi phí.
  - L06-3-03: ví dụ dùng trước bước $t=1$ của lượt chạy tay.
- **Trực quan hóa**
  - L06-3-09: công thức chồng chữ.
  - L06-3-08: quá trình (GLIE làm mục tiêu tiến về ô lớn nhất) chỉ viết bằng chữ.
  - L06-3-10: so sánh chỉ là bảng chữ.
  - L06-3-05: in đậm khó thấy.
- **Liên kết ví dụ–toán**
  - L06-3-09: xác suất chuyển ½, hệ số ⅔ và −8/17 không có đường tính.
  - L06-3-01: bốn số Sarsa xuất hiện trước khi có quy tắc.
  - L06-3-11: số 7/8 không có nguồn.
- **Cân bằng trực giác–chứng minh**
  - L06-3-08: định lý hội tụ không có trực giác trên ví dụ, ý tưởng chứng minh chỉ một dòng.
- **Từ lý thuyết đến thuật toán**
  - L06-3-04: dòng 2.3 và 2.4 không gắn với tính chất (mẫu của $q_\pi$ theo cặp; không cần lượt kết thúc).
  - L06-3-07: lịch $\alpha_n(s,a)$ đi sau listing mà listing không trỏ tới.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên đều sửa tại chỗ, trong trần âm tiết và trần 72 trang. Còn hai câu hỏi về dữ kiện:

1. Bài 05 đã định nghĩa *sai số TD* và *điều kiện Robbins–Monro* chưa? Nếu đã có, nhãn «Định nghĩa.» ở L06-3-03 và L06-3-07 nên đổi thành «Nhắc lại:» để giữ ranh giới với Bài 05.
2. Xác suất chuyển ½ của nhánh (Nóng, chậm) có được nêu ở trang nào trước L06-3-09 không, hay chỉ có ở L06-4-15? Nếu chỉ có ở L06-4-15 thì L06-3-09 cần một dòng «Lưu ý» về mô hình đối chiếu.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần Sarsa qua lượt không kết thúc, nhưng giới hạn với ε > 0 và cụm «theo chính sách» phải dựa vào kiến thức ngoài trang (L06-3-01, L06-3-00). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước, listing và lượt chạy tay khớp nhau, nhưng lý do «chọn một lần rồi thực hiện» và cầu nối GLIE → $q_*$ chưa rút ra được từ trang (L06-3-04, L06-3-08). |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy mạch thêm một bước, còn lệch ở giới hạn chưa có con số đo, kết quả đặt lạc trang cài đặt và đánh giá thiếu phương sai, chi phí (L06-3-01, L06-3-06, L06-3-10). |
| Trực quan hóa | 8 | Mốc 8: hình ở L06-3-01, L06-3-02, L06-3-06, L06-3-09 mang ý chính, nhưng L06-3-09 chồng chữ, còn L06-3-08 và L06-3-10 là quá trình và so sánh viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mục tiêu, sai số và cập nhật đều có dòng thay số, nhưng ở L06-3-09 hệ số ⅔, xác suất ½ và −8/17 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: điểm dừng khi ε cố định có cả trực giác lẫn lý do, nhưng định lý hội tụ (L06-3-08) thiếu trực giác trên ví dụ và ý tưởng chứng minh còn mỏng. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mục tiêu sinh ra từ phương trình Bellman cho $q_\pi$, nhưng dòng 2.3 và 2.4 của listing chưa gắn với tính chất đã nêu (L06-3-04). |
