# Nhận xét của Claude CLI (thay Codex): mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 13 trang (L06-3-00, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-05, L06-3-06, L06-3-07, L06-3-08, L06-3-09, L06-3-10, L06-3-11, L06-3-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sarsa: mục tiêu một bước theo chính sách" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/3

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
# Nhận xét bản sửa: Mạch 3 «Sarsa: mục tiêu một bước theo chính sách» (L06-3-00 … L06-3-12)

## Kể lại như sinh viên

*Chỉ dựa vào 13 ảnh trang và những gì mạch 1–2 đã dạy.*

### 1. Ý đồ của phần này

Điều khiển Monte Carlo ở mạch 2 chỉ sửa bảng $Q$ khi lượt kết thúc. Trên xe đua, xe theo $\pi_{\mathrm{ch}}$ hay $\pi_*$ thì không bao giờ vào Quá nhiệt, nên lượt không kết thúc. Với ε-tham lam tâm $\pi_1$, xe ở Nóng phải đi trung bình $4/\varepsilon$ bước, tức 8 bước khi ε = ½, rồi bảng mới được sửa một lần (L06-3-01). Sarsa sửa một ô ngay sau mỗi chuyển. Mục tiêu của nó là thưởng thật cộng γ nhân giá trị bảng đang ghi cho cặp kế tiếp. Mạch đi theo thứ tự: giới hạn → ý tưởng một bước → định nghĩa mục tiêu → listing → chạy tay lượt 1 → cài đặt → điều kiện bước học → định lý hội tụ → điểm dừng khi ε cố định → so sánh với Monte Carlo → câu hỏi → bài tập.

**Không rút ra được từ trang chiếu:**
- **L06-3-01.** Trang không nói vì sao con số $4/\varepsilon$ là vấn đề nghiêm trọng. Lý do là GLIE bắt ε giảm dần, nên lượt dài ra không giới hạn. Sinh viên phải tự nhớ điều này từ mạch 2. Dòng «1 + ½ + ¼ + ⋯ = 2» trong hình không có chú thích: sinh viên không biết số 2 này đo gì.
- **L06-3-00.** Không trang nào trong mạch giải thích cụm «theo chính sách» ở tên mạch.

### 2. Các phương pháp xuất hiện

**Sarsa dạng bảng**
- **Ý tưởng.** Đi một bước thật. Phần tương lai thì thay bằng giá trị bảng đang ghi cho cặp (trạng thái kế tiếp, hành động kế tiếp đã chọn).
- **Các bước bằng lời:**
  1. Đầu lượt, quan sát trạng thái và chọn hành động theo ε-tham lam trên bảng.
  2. Thực hiện hành động đó, nhận phần thưởng và trạng thái mới.
  3. Nếu trạng thái mới chưa kết thúc, chọn luôn hành động kế tiếp theo ε-tham lam.
  4. Lập mục tiêu: phần thưởng cộng γ nhân ô của cặp kế tiếp. Nếu đã kết thúc thì mục tiêu chỉ là phần thưởng.
  5. Kéo ô của cặp vừa làm về phía mục tiêu, một phần bằng bước học.
  6. Thực hiện đúng hành động đã chọn ở bước 3. Dừng khi lượt kết thúc hoặc khi chạm ngân sách $L$. Ở điểm cắt, mục tiêu vẫn đọc ô.
- **Vì sao giải được vấn đề.** Mỗi chuyển đã đủ cho một cập nhật, nên lượt không kết thúc vẫn học được. Dãy $Q(\mathrm M,\mathrm{ch})$: $0\to\tfrac12\to\tfrac78\to\dots\to2$ ở L06-3-06 cho thấy điều đó. Bảng ghi theo cặp nên chọn hành động không cần $p$.
- **Khác Monte Carlo ở đâu.** Mục tiêu là $R+\gamma Q$ thay cho $G_t$. Bảng được sửa sau mỗi chuyển, chỉ cần nhớ một chuyển, và lượt bị cắt vẫn dùng được. Có định lý hội tụ về $q_*$ (L06-3-10).

**Sarsa với ε cố định (L06-3-09).** Với ε = ⅔, bảng ổn định là $q$ của chính sách ε-tham lam tâm $\pi_{\mathrm{ch}}$. Ở Mát bảng chọn chậm ($\tfrac{33}{17}>\tfrac{30}{17}$), khác $\pi_*$. Hình giải thích lý do: ở Nóng, xe vẫn lái nhanh vào Quá nhiệt với xác suất ⅓. Ngưỡng đổi lựa chọn là ε = 6/11.

**Không rút ra được từ trang chiếu:**
- **L06-3-04.** Trang nói phải chọn $A_{t+1}$ một lần, mục tiêu đọc nó, rồi thực hiện nó. Trang không nói *vì sao*: để mục tiêu là một mẫu của phương trình Bellman cho $q_\pi$ ở L06-3-02, nơi $A_{t+1}$ được rút theo π.
- **L06-3-04, L06-3-05.** Phần *cải thiện* của Sarsa nằm ở đâu? Không câu nào nói chính sách đổi sau mỗi chuyển vì CHỌN-ε-THAM-LAM đọc bảng vừa sửa. Bảng nhỏ «t = 2» ở L06-3-05 cho thấy điều này: tham lam ở Nóng đã thành chậm ngay trong lượt 1. Nhưng trang không nói thành lời.
- **L06-3-05.** Số 1 đóng khung ở hàng t = 1 không có chú giải. Bản trước có câu «Ở t = 1…»; câu này đã bị bỏ mà không thay bằng chú giải.
- **L06-3-09.** Trang không nói vì sao bảng ổn định lại là $q$ của chính chính sách ε-tham lam theo nó. Trang cũng không có bước kiểm «tham lam theo $q$ này ở Mát là chậm, đúng tâm đã giả sử». Sinh viên không biết vì sao chọn tâm $\pi_{\mathrm{ch}}$ để tính. Ngoài ra, trang dùng $p=\tfrac12$ mà không nói tác tử không biết các số này, chúng chỉ để đối chiếu.
- **L06-3-08.** Trang không nói vì sao «mục tiêu dần đọc ô lớn nhất» lại dẫn tới đúng $q_*$: thiếu nhắc lại phương trình Bellman tối ưu. «Giả thiết nền» không được giải thích. Cụm «Lịch $1/n$» đứng ngay sau trang về lịch *bước học*, nên sinh viên dễ hiểu là $\alpha_n=1/n$, trong khi ở đây là lịch thăm dò $\varepsilon_n$.

### 3. Các công thức chính

| Công thức | Kể lại bằng lời | Còn thiếu |
|---|---|---|
| Bellman cho $q_\pi$ (L06-3-02) | Giá trị một cặp bằng trung bình của thưởng một bước cộng γ nhân giá trị cặp kế tiếp, khi xe theo π. | Đủ. |
| $Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$, $\delta_t=Y_t-Q(S_t,A_t)$ (L06-3-03) | (1) là thưởng thật. (2) là ô của cặp kế tiếp đã chọn, nhân chiết khấu. (3) là ước lượng cũ. δ dương thì ô bị kéo lên. | Ví dụ $Y_1$ không ghi chuyển của bước t = 1, tức $(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$. Sinh viên phải ghép từ hình L06-3-01 và số 1 ở L06-3-02. Chú thích (2) bỏ sót γ. |
| $Q\leftarrow Q+\alpha[y-Q]$ (L06-3-04, L06-3-10) | α là tỉ lệ kéo ô về mục tiêu. | Đủ. |
| Robbins–Monro theo cặp (L06-3-07) | $\sum\alpha=\infty$: đủ sức quên giá trị đầu. $\sum\alpha^2<\infty$: nhiễu tắt dần. | Trang không nói $n$ là số lần cập nhật cặp, tức $N(s,a)$. Dòng «$1/(t+1)$, cặp ở $t=2^n$» **không rút ra được từ trang chiếu**. |
| Hệ cho $v$ với ε = ⅔ (L06-3-09) | ⅔ và ⅓ là xác suất của chính sách; ⅔ có dòng $1-\varepsilon+\varepsilon/2$. ½ màu xanh là γ; ½ đen là xác suất chuyển. $-\tfrac8{17}$ có dòng tính. | Kể được. Hàng thứ ba của bảng viết ngược (giá trị ở cột tên, biểu thức ở cột số). |
| Dãy $Q(\mathrm M,\mathrm{ch})$ (L06-3-06) | Mỗi bước kéo ô về $1+\tfrac12 Q$; điểm dừng là $2=1+\tfrac12\cdot2$. | Trang không nói 2 là $v_{\pi_{\mathrm{ch}}}(\mathrm M)<\tfrac72$, tức tham lam bị kẹt. |
| $Q_t\to q_*$ (L06-3-08) | Đọc được ba giả thiết và kết luận. | Xem các điểm ở mục 2. |

**Cần sửa trước:** L06-3-00 (cụm «theo chính sách»), L06-3-04 (lý do của dòng 2.3 và chỗ cải thiện), L06-3-08 (cầu nối tới $q_*$, «Lịch 1/n»), L06-3-07 (dòng $2^n$), L06-3-09 (lý do của điểm dừng, «mô hình chỉ để đối chiếu»).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Kết quả | Đánh giá |
|---|---|---|---|
| Nêu giới hạn bằng con số đo đúng giới hạn | L06-3-01 | **Làm một phần** | Có $4/\varepsilon$, 8 khi ε = ½. Số đúng và khớp L06-2-19. Còn thiếu: chưa nối với GLIE (ε → 0); hình vẫn giữ «= 2» không chú thích; hàng Monte Carlo không có số, hàng Sarsa có bốn số chưa có đường tính. |
| Liên hệ DRAM, một hệ chạy liên tục | L06-3-01 | Chưa làm | Mạch 3 không gọi lại ứng dụng nào của L06-1-10. |
| Gọi tên «bộ năm», nguồn gốc tên Sarsa | L06-3-02 | Chưa làm | Tên chỉ hiện ngầm qua S A R S A trên hình. Mạch 4 (L06-4-12) dùng «bộ năm» như đã biết. |
| Phi ví dụ, tính chất «theo chính sách», «Nhắc lại» cho δ | L06-3-03 | **Chưa làm** | Ví dụ chuyển sang t = 1, nối tiếp t = 0 ở L06-3-02. Cách này khác đề xuất nhưng tốt: hai trang thành một chuỗi. Tuy vậy trang không ghi chuyển của t = 1. |
| Chữ ký SARSA(γ, ε, K, L) | L06-3-04 | Làm tốt | Khớp MC-ĐIỀU-KHIỂN và Q-LEARNING. |
| Gắn lý do vào dòng 2.3–2.4 | L06-3-04 | **Làm một phần** | Có «▷ sửa ngay», «▷ thực hiện $A_{t+1}$» và câu «Khác MC-ĐIỀU-KHIỂN: …». Các chú thích nói *làm gì*, chưa nói *vì sao*. |
| Cột $\pi_\varepsilon(A_{t+1}\mid S_{t+1})$; tô nền thay in đậm | L06-3-05 | Chưa làm | Câu «Ở t = 1» đã bỏ, nhưng khung quanh số 1 mất chú giải. In đậm trên ảnh vẫn gần như không thấy. |
| Câu cuối có bối cảnh, nối ε = 0 và «kẹt» | L06-3-06 | **Làm một phần** | Có «Lượt không kết thúc vẫn học được; chính sách luôn chậm». Chưa nối với ε = 0 hay với $2<\tfrac72$. |
| «Nhắc lại», $n=N(s,a)$, viết lại dòng $2^n$ | L06-3-07 | Chưa làm | Trang giữ nguyên. |
| Tách GLIE; trực giác trên ví dụ; ý tưởng chứng minh đầy hơn | L06-3-08 | **Làm một phần** | Có thêm dòng «Trực quan» $1-\tfrac1{2n}$, nhưng chữ «Lịch» gây nhầm. Ý tưởng chứng minh vẫn một dòng. |
| Sửa chồng chữ; nguồn của ⅔ và ½; dòng $-\tfrac8{17}$; nhãn hình; câu có điều kiện | L06-3-09 | **Làm tốt phần lớn** | Hết chồng chữ, ⅔ và $p$ có nguồn, $-\tfrac8{17}$ có dòng, tiêu đề hình đúng. Câu chữ chưa có điều kiện ε > 6/11 (hình thì có), chưa ghi «mô hình chỉ để đối chiếu». |
| Hàng phương sai, số cho hàng chệch, hàng chi phí | L06-3-10 | **Làm một phần** | Bỏ hàng trùng, thêm chi phí. **Chưa có phương sai**, hàng chệch chưa có số. |
| Nguồn của 7/8; đặt tên lỗi bằng lời | L06-3-11 | Chưa làm | Có công thức của từng phương án sai, nhưng chưa có tên lỗi. |
| Gộp hai quy ước trùng | L06-3-12 | Chưa làm | — |
| Giải thích «theo chính sách» | L06-3-00 | Chưa làm | — |

**Tóm lại:** hai lỗi nặng nhất của bản trước đã được sửa tốt: L06-3-09 chồng chữ và L06-3-01 thiếu con số. Các đề xuất về lý do của thuật toán (L06-3-04, L06-3-08) mới làm nửa chừng. Năm trang chưa được động tới: L06-3-03, L06-3-07, L06-3-11, L06-3-12 và L06-3-00.

**Lỗi mới do bản sửa tạo ra:**
- L06-3-08: chữ «Lịch $1/n$» làm nhầm lịch thăm dò với lịch bước học.
- L06-3-05: khung quanh số 1 mất chú giải.

---

## Kiểm trình tự NT-RL-14

### Cả bài: một bài toán, điều khiển phi mô hình

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1–3. Bài toán, ví dụ xe đua (γ = ½, hai lượt), ứng dụng có nguồn | L06-1-05, L06-1-06, L06-1-10 | ✓ |
| 4–9. Vòng đầy đủ của điều khiển Monte Carlo | L06-2-01 … L06-2-19 | ✓ |
| 10. Cải tiến | mạch 3 (Sarsa), mạch 4 (Q-learning) | Chi tiết mạch 3 ở bảng dưới. |
| Bài tập; bài tập tổng hợp có lời giải | L06-3-12; L06-4-15 … L06-4-17 | ✓ Bài tổng hợp ở cuối mạch nội dung cuối. |

### Vòng rút gọn trong mạch 3

| Bước con | Trang | Kết quả |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | L06-3-01 | ✓ $4/\varepsilon$. Còn thiếu nối với GLIE (ε → 0). |
| Ý tưởng kèm một cập nhật tính tay | L06-3-02 | ✓ Ô (Mát, nhanh) đi 0 → 1. |
| Chỗ thay đổi | L06-3-03, L06-3-04 | ✓ Có dòng tô và câu nêu khác biệt. |
| Chạy tay trên cùng lượt, ngay sau listing | L06-3-05 | ✓ Hiện dần bốn hàng. |
| Cài đặt | L06-3-06 | ✓ Hình ba trường hợp tốt. |
| Đánh giá: điểm bất động, hội tụ, chệch–phương sai, chi phí | L06-3-07 … L06-3-10 | **Lệch:** thiếu phương sai. Định nghĩa Robbins–Monro đến *sau* listing, trong khi listing đã dùng $\alpha_{N(s,a)}$. |
| Câu hỏi, bài tập | L06-3-11, L06-3-12 | ✓ |

---

## Đối chiếu yêu cầu chung của tác giả

- **Dòng khóa L06-3-00.** Năm cụm, đều là kiến thức thu được ✓. Cụm 3 và cụm 4 trùng ý («Robbins–Monro theo cặp» là «điều kiện bước học»). Có thể gộp hai cụm này, lấy chỗ cho cụm «Sarsa học theo chính sách: mục tiêu đọc hành động của chính sách đang chạy».
- **Khung khái niệm.**
  - *Mục tiêu Sarsa* (L06-3-03): có định nghĩa, ví dụ, tính chất (một dòng mỏng). **Thiếu phi ví dụ và liên hệ thực tế.**
  - *Robbins–Monro theo cặp* (L06-3-07): có phi ví dụ cho từng vế, nhưng không có ví dụ trên xe đua.
  - *Điểm dừng khi ε cố định* (L06-3-09): có ví dụ, có hình. Phi ví dụ (tâm $\pi_1$ không dừng) nằm ở bài tập tổng hợp L06-4-16, chấp nhận được.
- **Quan hệ tổng quát–riêng.** «Như TD(0), nhưng đọc ô cặp» ✓. Chỗ tự nhiên nhất để nêu «tham lam là ε-tham lam với ε = 0» là dãy «chính sách luôn chậm» ở L06-3-06, nhưng trang vẫn chưa nói.
- **Câu đủ nghĩa.** Còn hai cụm cụt ở L06-3-07: «$1/(t+1)$, cặp ở $t=2^n$» và «…, thực hành». Câu «Định nghĩa. Định lý cần lịch bước học thỏa:» không nêu tên khái niệm được định nghĩa, lại trỏ tới một định lý chưa xuất hiện.
- **Tên giải thích ở lần dùng đầu.** Còn ba tên chưa giải thích: «theo chính sách» (L06-3-00), «giả thiết nền» (L06-3-08), «bộ năm» (mạch 3 không gọi tên, mạch 4 dùng như đã biết).
- **Ranh giới với Bài 02–05.**
  - L06-3-02 nhắc lại phương trình Bellman cho $q_\pi$ ✓.
  - L06-3-03 gắn «Định nghĩa.» cho *sai số TD*, L06-3-07 gắn «Định nghĩa.» cho *Robbins–Monro*. Nếu Bài 05 đã có hai khái niệm này, đây là định nghĩa lại. Riêng L06-3-03 còn có hai phần tử mới trên một trang.
  - Giả thiết hội tụ của Sarsa đúng: GLIE đã chứa «mọi cặp được chọn vô hạn lần» (L06-2-16).
  - Monte Carlo với GLIE được ghi «học phần không nêu định lý» ✓.
  - Mạch không khẳng định «Q-learning tốt hơn» ✓.

---

## Góp ý theo trang (sửa tại chỗ, không thêm trang)

**L06-3-00.** Gộp cụm 3 và cụm 4 thành «GLIE và bước học Robbins–Monro theo cặp để Sarsa hội tụ». Thêm cụm «Sarsa học theo chính sách: mục tiêu đọc hành động do chính chính sách đang chạy chọn».

**L06-3-01** (hiện khoảng 37 âm tiết).
- Bỏ câu «Monte Carlo chỉ đổi bảng khi lượt kết thúc.»: câu này lặp tiêu đề.
- Thay bằng: «GLIE đòi ε giảm về 0, nên lượt dài ra không giới hạn: ε = 0,01 cho 400 bước.» Kết quả vẫn dưới 40 âm tiết.
- Trong hình:
  - Ghi cạnh «= 2» nhãn ngắn «$v_{\pi_{\mathrm{ch}}}(\mathrm M)$: không có lợi tức nào».
  - Hàng Monte Carlo ghi số đã biết từ L06-2-13 (7/4, −½, −10). Như vậy hai hàng cân xứng: Monte Carlo có số *sau* dải chờ, Sarsa có số *dưới từng chuyển*.

**L06-3-02.** Đặt nhãn ngắn «tên Sarsa» (dưới 5 âm tiết, không tính) cạnh hàng chữ S A R S A. Chú thích hình gọi hàng đó là «bộ năm». Mạch 4 dùng từ này nên mạch 3 phải giới thiệu trước.

**L06-3-03** (hiện khoảng 38 âm tiết).
- Đổi tiêu đề và nhãn: «Định nghĩa. Mục tiêu Sarsa (Sarsa target)». Đặt «Nhắc lại: sai số TD $\delta_t=Y_t-Q(S_t,A_t)$» nếu Bài 05 đã có. Trang khi đó còn một phần tử mới.
- Khối ví dụ ghi rõ chuyển: «t = 1 của lượt 1: $(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$, $Q(\mathrm M,\mathrm{nh})=1$ từ trang trước». Bỏ dòng $\delta_1$ (đã có ở L06-3-05).
- Thay «Trực quan. Sai số dương kéo ô lên.» bằng phi ví dụ vi phạm đúng thuộc tính «ô của hành động đã chọn»: «Đọc ô chưa chọn $Q(\mathrm M,\mathrm{ch})=0$ cho $1+\tfrac12\cdot0=1$: không là mục tiêu Sarsa.»
- Sửa chú thích (2) thành «γ nhân ô của cặp kế tiếp đã chọn».

**L06-3-04.**
- Thay «Đầu vào: thêm lịch…» bằng câu lý do: «Chọn $A_{t+1}$ theo π rồi thực hiện đúng nó, nên mục tiêu là một mẫu của phương trình Bellman cho $q_\pi$.»
- Đưa «lịch $\alpha_n(s,a)$» vào chú thích ▷ trong `<pre>`. Chữ trong `<pre>` không tính, và cột phải còn chỗ (7 dòng).
- Dòng 2.3 thêm «▷ đọc bảng vừa sửa: chính sách đổi sau mỗi chuyn». Câu này nói rõ chỗ *cải thiện* của lặp chính sách tổng quát.
- Dòng 3 thêm «▷ cùng chính sách ε-tham lam theo Q» như MC-ĐIỀU-KHIỂN. Listing của Sarsa hiện không nêu đầu ra.

**L06-3-05.**
- Thêm chú giải một dòng: «Khung: ô vừa sửa ở hàng trên (t = 1), ô thăm dò (t = 2).»
- Đổi «In đậm» thành gạch dưới, như L06-4-07 ở mạch 4, để hai mạch dùng chung một quy ước. Không dùng nền vàng, vì nền vàng đã đánh dấu ô vừa sửa.
- Dưới bảng nhỏ «t = 2» thêm một dòng: «Tham lam ở Nóng đã đổi sang chậm ngay trong lượt.»

**L06-3-06** (hiện khoảng 28 âm tiết, còn chỗ).
- Thay «chính sách luôn chậm» bằng: «Sarsa với ε = 0, tức tham lam, lần đầu chọn chậm thì kẹt ở $\pi_{\mathrm{ch}}$:».
- Nối dãy tới «$2=v_{\pi_{\mathrm{ch}}}(\mathrm M)<\tfrac72$».
- Thêm một dòng: «Khác Monte Carlo: lượt bị cắt không bị bỏ.»
- Trong hình, ghi «t = 2, nếu L = 3» ở khung «bị cắt» và «t = 3, nếu không cắt» ở khung «quá nhiệt». Hiện tại sinh viên dễ tưởng cả ba khung thuộc một lần chạy.

**L06-3-07.**
- Viết lại hộp: «Định nghĩa. Lịch bước học thỏa điều kiện Robbins–Monro theo cặp khi, với $n=N(s,a)$ là số lần cập nhật cặp:». Nếu Bài 05 đã có Robbins–Monro, dùng «Nhắc lại:» và chỉ giữ phần mới «đếm theo cặp».
- Thay dòng «$1/(t+1)$, cặp ở $t=2^n$» bằng dòng «$1/n^2$ | không | có». Dòng này cùng kiểu với bảng lịch ε ở L06-2-17, và có số trên xe đua: dùng $1/n^2$ cho dãy ở L06-3-06, ô (Mát, chậm) dừng ở khoảng 1,28 thay vì tới 2. Đây là ví dụ cho vế «quên giá trị đầu».
- Đổi «…, thực hành» thành «…, hay dùng khi chạy thật».

**L06-3-08** (trang không hình, trần 50, hiện khoảng 42).
- Giả thiết: «giả thiết nền (MDP hữu hạn, γ < 1, thưởng bị chặn)».
- Trực quan: «Lịch thăm dò $\varepsilon_n(s)=1/n$: …».
- Ý tưởng chứng minh: thêm một công thức hiển thị (không tính âm tiết):
  $$Y_t=\underbrace{R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')}_{\text{mẫu Bellman tối ưu}}+\underbrace{\gamma\bigl[Q(S_{t+1},A_{t+1})-\max_{a'}Q(S_{t+1},a')\bigr]}_{\to0\ \text{nhờ GLIE}}$$
  Kèm câu: «Phần đầu lấy mẫu phương trình Bellman tối ưu, có nghiệm duy nhất $q_*$; Robbins–Monro làm nhiễu tắt dần.»

**L06-3-09** (sát trần 40).
- Rút tiêu đề hình xuống còn «Điểm dừng theo ε». Nhãn dưới 5 âm tiết không tính, và trục đứng đã nói rõ đại lượng.
- Đổi dòng đầu: «Lưu ý: số tính từ mô hình (mỗi nhánh $p=\tfrac12$), chỉ để đối chiếu.»
- Hàng ba của bảng: «$\tfrac12(v(\mathrm M)+v(\mathrm N))$ | $\tfrac12(\tfrac{32}{17}-\tfrac{48}{17})=-\tfrac8{17}$».
- Thêm hàng tư «tham lam ở Mát | chậm = tâm: dừng».
- Nhận xét có lý do và điều kiện: «Kỳ vọng δ bằng 0, nên bảng ổn định là $q$ của chính sách ε-tham lam theo nó; ε > 6/11 thì ở Mát chọn chậm, khác $\pi_*$.» Câu này dùng lại phương trình Bellman cho $q_\pi$ ở L06-3-02 làm ý tưởng chứng minh.

**L06-3-10** (trang «So sánh», trần 80, còn rộng).
- Thêm hàng **«Phương sai mục tiêu»**. Ô (Mát, nhanh) nhận:
  - với Monte Carlo: 7/4 rồi −3 (độ rộng 4,75);
  - với Sarsa: 2, 2, rồi −½ (độ rộng 2,5).
  Có thể vẽ hàng này thành biểu đồ chấm, trục từ −3 tới 2.
- Hàng «Chệch» thêm số: Sarsa ghi (Nóng, chậm) = ¾ vì đọc $Q(\mathrm M,\mathrm{nh})=1$ khi chưa thấy cú phạt −10.
- Sửa câu dẫn «và chỉ khác mục tiêu» thành «khác ở mục tiêu, kéo theo khác thời điểm cập nhật».

**L06-3-11.**
- Thêm nguồn của 7/8: «(Mát, chậm) = 7/8 sau t = 0 của lượt 2: $0+\tfrac12(1+\tfrac12\cdot\tfrac32)$.»
- Bảng phương án thêm cột «Lỗi»: a «đọc ô lớn nhất», c «trung bình theo $\pi_\varepsilon$», d «lợi tức Monte Carlo». Ba lỗi này cũng giới thiệu trước Q-learning và Sarsa kỳ vọng của mạch 4.

**L06-3-12.** Gộp «$Q(S_T,\cdot)=0$» với «quy ước $Q(S_T,A_T)=0$» thành một quy ước.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L06-3-01: giới hạn chưa nối với GLIE (ε → 0).
  - L06-3-00: «theo chính sách» không được giải thích.
- **Hiểu trực quan thuật toán:**
  - L06-3-04: thiếu lý do của bước «chọn một lần rồi thực hiện», và không nói chỗ cải thiện.
  - L06-3-08: thiếu cầu nối từ GLIE tới $q_*$.
  - L06-3-05: khung quanh số 1 không có chú giải.
- **Mạch dẫn dắt:**
  - L06-3-10: bước đánh giá thiếu phương sai (lệch NT-RL-14).
  - L06-3-07: định nghĩa đến sau listing đã dùng nó.
- **Trực quan hóa:**
  - L06-3-08: quá trình GLIE viết hoàn toàn bằng chữ.
  - L06-3-10: so sánh chỉ là bảng chữ.
  - L06-3-05: in đậm khó thấy.
  - L06-3-06: ba khung trong hình không ghi khung nào thuộc lần chạy nào.
- **Liên kết ví dụ–toán:**
  - L06-3-03: ví dụ $Y_1$ không ghi chuyển của nó.
  - L06-3-07: điều kiện không có ví dụ trên xe đua; dòng $2^n$ không rút ra được.
  - L06-3-11: số 7/8 không có nguồn.
- **Cân bằng trực giác–chứng minh:**
  - L06-3-09: kết quả điểm dừng thiếu lý do.
  - L06-3-08: ý tưởng chứng minh chỉ có một dòng.
- **Từ lý thuyết đến thuật toán:**
  - L06-3-04: dòng 2.3 không gắn với phương trình Bellman cho $q_\pi$ ($A_{t+1}$ rút theo π).
  - L06-3-04: bước chọn ε-tham lam không gắn với cải thiện trong lớp ε-mềm.

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng ở trang «Bài tập: …».** L06-3-12 có khoảng 10 ký hiệu nội dòng, vượt trần ≤ 4. Đề một bài chứng minh cần các ký hiệu đó; muốn về trần thì phải cắt đề, làm đề sai lệch. Trang «Bài tập» có được miễn trần này không? Điểm này không tính vào bảng điểm.
2. **Dữ kiện về Bài 05.** Bài 05 đã định nghĩa *sai số TD* và *điều kiện Robbins–Monro* chưa? Nếu đã có, nhãn «Định nghĩa.» ở L06-3-03 và L06-3-07 cần đổi thành «Nhắc lại:» để giữ ranh giới, và L06-3-03 khi đó còn một phần tử mới.
3. **Dữ kiện về «giả thiết nền».** Cụm này đã được định nghĩa ở bài nào trước? Nếu chưa, L06-3-08 và L06-4-09 cần ghi rõ nội dung trong ngoặc.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L06-3-01 đã có con số $4/\varepsilon$ đo giới hạn, nhưng việc GLIE bắt ε → 0 và cụm «theo chính sách» (L06-3-00) vẫn phải lấy ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: listing, chạy tay và hình cài đặt khớp nhau, nhưng lý do «chọn $A_{t+1}$ rồi thực hiện», chỗ cải thiện và cầu nối GLIE → $q_*$ chưa có trên trang (L06-3-04, L06-3-08). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: giới hạn đã có con số, nhưng bước đánh giá còn thiếu phương sai (L06-3-10) và định nghĩa Robbins–Monro đến sau listing (L06-3-07). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: L06-3-09 hết chồng chữ, hình điểm dừng theo ε mang đúng ý chính, nhưng quá trình hội tụ (L06-3-08) và phép so sánh (L06-3-10) vẫn chỉ có chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: L06-3-09 đã có đường tính cho ⅔, $p$ và $-\tfrac8{17}$, nhưng ví dụ ở L06-3-03 thiếu chuyển của nó và điều kiện ở L06-3-07 chưa có số trên xe đua. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: hội tụ có thêm một dòng trực giác, nhưng điểm dừng khi ε cố định (L06-3-09) chưa có lý do và ý tưởng chứng minh hội tụ vẫn một dòng. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mục tiêu sinh từ phương trình Bellman cho $q_\pi$ và dòng 2.4 gắn với «sửa ngay», nhưng dòng 2.3 của listing chưa gắn với tính chất nào đã nêu (L06-3-04). |
