# Nhận xét của Claude CLI (thay Codex): mạch 3 "Sarsa: mục tiêu một bước theo chính sách", Bài 06 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `92d36a1`; 13 trang (L06-3-00, L06-3-01, L06-3-02, L06-3-03, L06-3-04, L06-3-05, L06-3-06, L06-3-07, L06-3-08, L06-3-09, L06-3-10, L06-3-11, L06-3-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét bản sửa lần 3: Mạch 3 «Sarsa: mục tiêu một bước theo chính sách» (L06-3-00 … L06-3-12)

## Kể lại như sinh viên

*Chỉ dựa vào 13 ảnh trang và những gì mạch 1–2 đã dạy.*

### 1. Ý đồ của phần này

Điều khiển Monte Carlo ở mạch 2 chỉ sửa bảng $Q$ khi lượt kết thúc. Trên xe đua, nếu xe theo chính sách luôn chậm $\pi_{\mathrm{ch}}$ hay theo chính sách tối ưu $\pi_*$ thì lượt không bao giờ kết thúc. Khi đó Monte Carlo không học được gì từ đúng những lượt cần học. Với ε-tham lam tâm $\pi_1$, lượt từ Nóng dài trung bình $4/\varepsilon$ bước (L06-3-01). Theo dòng khóa ở L06-3-00, Sarsa sửa một ô ngay sau mỗi chuyển. Mục tiêu của nó đọc hành động mà chính sách đang chạy đã chọn, nên Sarsa là học theo chính sách. Mạch đi theo thứ tự: giới hạn → ý tưởng một bước → định nghĩa mục tiêu → listing → chạy tay lượt 1 → cài đặt → điều kiện bước học → định lý hội tụ về $q_*$ → điểm dừng khi ε cố định → so sánh với Monte Carlo → câu hỏi → bài tập.

**Không rút ra được từ trang chiếu:**
- **L06-3-01.** Trang không nói vì sao $4/\varepsilon$ là vấn đề. Lý do là GLIE bắt ε giảm về 0, nên lượt dài ra không giới hạn. Sinh viên phải tự nhớ lịch $1/n$ ở mạch 2. Dòng «1 + ½ + ¼ + ⋯ = 2» trong hình vẫn không có nhãn. Sinh viên không biết số 2 đo gì và vì sao nó chứng tỏ Monte Carlo không có lợi tức.

### 2. Các phương pháp xuất hiện

**Sarsa dạng bảng**
- **Ý tưởng.** Đi một bước thật. Phần tương lai thì lấy giá trị bảng đang ghi cho cặp kế tiếp: trạng thái mới và hành động đã chọn ở đó.
- **Các bước bằng lời:**
  1. Đầu lượt, quan sát trạng thái và chọn hành động ε-tham lam theo bảng.
  2. Thực hiện hành động, nhận phần thưởng và trạng thái mới.
  3. Nếu trạng thái mới chưa kết thúc, chọn ngay hành động kế tiếp ε-tham lam theo bảng. Bảng lúc này đã được sửa ở chuyển trước.
  4. Lập mục tiêu: phần thưởng cộng γ nhân ô của cặp kế tiếp. Nếu đã kết thúc thì mục tiêu chỉ là phần thưởng.
  5. Kéo ô của cặp vừa làm về phía mục tiêu một đoạn bằng bước học. Bước học có thể lấy theo số lần cập nhật cặp.
  6. Thực hiện đúng hành động đã chọn ở bước 3. Dừng khi lượt kết thúc hoặc chạm ngân sách $L$. Ở điểm cắt, hành động vẫn được chọn nhưng chỉ để đọc ô.
- **Vì sao giải được vấn đề.** Mỗi chuyển đã đủ cho một cập nhật, nên lượt không kết thúc vẫn học được. Dãy $Q(\mathrm M,\mathrm{ch})$: $0\to\tfrac12\to\tfrac78\to\dots\to2$ ở L06-3-06 cho thấy điều này.
- **Vì sao chọn trước rồi thực hiện đúng hành động đó.** L06-3-04 nói: để mục tiêu là một mẫu của phương trình Bellman cho $q_\pi$ ✓.
- **Khác Monte Carlo ở đâu.** Mục tiêu là $R+\gamma Q$ thay cho $G_t$. Bảng sửa sau mỗi chuyển và không cần nhớ cả lượt. Sarsa có định lý hội tụ về $q_*$ (L06-3-10).

**Sarsa với ε cố định (L06-3-09).** Bảng ổn định là $q$ của chính sách ε-tham lam theo chính bảng đó, vì tại đó kỳ vọng sai số TD bằng 0. Với ε = ⅔ và tâm $\pi_{\mathrm{ch}}$, ở Mát chậm được $\tfrac{33}{17}$, nhanh được $\tfrac{30}{17}$, nên bảng chọn chậm, khác $\pi_*$. Hình cho lý do: ở Nóng, xe vẫn lái nhanh vào Quá nhiệt với xác suất ⅓. Ngưỡng đổi lựa chọn là ε = 6/11.

**Không rút ra được từ trang chiếu:**
- **L06-3-04.** Câu «2.3 chọn $A_{t+1}$ theo bảng sửa ở chuyển trước» nói *làm gì*. Nó chưa nói đây là bước *cải thiện* của lặp chính sách tổng quát: chính sách đổi sau mỗi chuyển, không đợi hết lượt.
- **L06-3-05.** Hai ô đóng khung có hai nghĩa khác nhau mà không có chú giải. Số $\boxed1$ ở hàng t = 1 là ô vừa sửa ở hàng trên. Số $\boxed0$ ở hàng t = 2 là ô của hành động thăm dò. Nghĩa thứ hai có bảng nhỏ «t = 2» giải thích, nghĩa thứ nhất thì không. Chữ in đậm trên ảnh vẫn gần như không thấy.
- **L06-3-06.** «Chính sách luôn chậm» trong một thuật toán dùng ε-tham lam tức là ε bằng bao nhiêu? Trang không nói đây là ε = 0, tức tham lam, và không nói số 2 là $v_{\pi_{\mathrm{ch}}}(\mathrm M)<\tfrac72$, tức vẫn bị kẹt. Khung «bị cắt» không ghi t = 2, nên sinh viên dễ tưởng ba khung thuộc cùng một lần chạy.
- **L06-3-08.** Ký hiệu $T^*$ trong «Q = T*Q» chưa được nhắc lại. Trang không nói điểm bất động của $T^*$ là duy nhất và bằng $q_*$ (nhờ γ < 1). Nhãn «xe đua: 1 − 1/(2n) → 1» không nói đây là xác suất chọn tham lam khi $\varepsilon_n=1/n$ và $m=2$. Câu «Mục tiêu Sarsa dần thành mục tiêu Q-learning» dùng tên một thuật toán chưa được dạy (mạch 4).
- **L06-3-09.** Trang không nói vì sao chọn tâm $\pi_{\mathrm{ch}}$. Bước kiểm «tham lam theo $q$ này ở Mát là chậm, trùng tâm đã giả sử, nên đây là điểm dừng» vẫn chưa có. Trang cũng không nói các xác suất $p=\tfrac12$ là của mô hình, tác tử không biết, chỉ dùng để đối chiếu.

### 3. Các công thức chính

| Công thức | Kể lại bằng lời | Còn thiếu |
|---|---|---|
| Bellman cho $q_\pi$ (L06-3-02) | Giá trị một cặp bằng trung bình của thưởng một bước cộng γ nhân giá trị cặp kế tiếp khi theo π. | Đủ. |
| $Y_t$, $\delta_t$ (L06-3-03) | (1) là thưởng thật. (2) là ô của cặp kế tiếp đã chọn. (3) là ước lượng cũ. δ dương kéo ô lên. Ví dụ ghi rõ chuyển $(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$ và đọc $Q(\mathrm M,\mathrm{nh})=1$. | Chú thích (2) bỏ sót γ. Màu xanh và nhãn «chiết khấu» ở L06-3-02 bù được phần nào. |
| $Q\leftarrow Q+\alpha[y-Q]$ (L06-3-04, L06-3-10) | α là tỉ lệ kéo ô về mục tiêu. | Đủ. |
| Robbins–Monro theo cặp (L06-3-07) | $n$ là số lần cập nhật cặp ✓. Tổng bước học vô hạn thì quên được giá trị đầu. Tổng bình phương hữu hạn thì nhiễu tắt dần. | Dòng «$1/(t+1)$, cặp ở $t=2^n$» **không rút ra được từ trang chiếu**. Điều kiện không có ví dụ trên xe đua, dù chạy tay dùng α = ½ là lịch vi phạm điều kiện. |
| Hệ cho $v$ khi ε = ⅔ (L06-3-09) | ⅔ và ⅓ là xác suất của chính sách. ½ màu xanh là γ, ½ màu đen là xác suất chuyển. $-\tfrac8{17}$ có dòng tính. | Hàng ba của bảng vẫn viết ngược: giá trị nằm ở cột tên, biểu thức ở cột số. |
| Dãy $Q(\mathrm M,\mathrm{ch})$ (L06-3-06) | Mỗi bước kéo ô về $1+\tfrac12Q$. Điểm dừng 2 thỏa $2=1+\tfrac12\cdot2$. | Ý nghĩa của số 2 (xem mục 2). |
| $Q_t\to q_*$ và hình bốn khối (L06-3-08) | Đọc được: tham lam trong giới hạn biến mục tiêu Sarsa thành mục tiêu tối ưu; Robbins–Monro làm nhiễu tắt; thăm dò vô hạn cho mọi ô có dữ liệu. | $T^*$, tính duy nhất, nguồn của $1-\tfrac1{2n}$. |
| Hàng «Mục tiêu của (Mát, nhanh)» (L06-3-10) | Monte Carlo nhận $\tfrac74$ rồi $-3$. Sarsa nhận 2, 2, $-\tfrac12$. | Số $-\tfrac12$ chỉ được tính ở trang *sau* (L06-3-11), và đó lại là đáp án của câu hỏi ở trang ấy. Hàng này không có kết luận «phương sai». |

**Cần sửa trước:** L06-3-08 ($T^*$, tính duy nhất, tên Q-learning), L06-3-10 ($-\tfrac12$ đến trước câu hỏi), L06-3-05 (chú giải khung), L06-3-06 (ε = 0, nhãn t), L06-3-09 (bước kiểm tâm, «chỉ để đối chiếu»), L06-3-01 (nối giới hạn với GLIE, nhãn «= 2»).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Kết quả | Đánh giá |
|---|---|---|---|
| Gộp cụm 3–4, thêm cụm «học theo chính sách» | L06-3-00 | **Làm tốt** | Có cụm đầu giải thích «học theo chính sách». GLIE và Robbins–Monro gộp thành một cụm. Cụm «theo chính sách» ở tên mạch đã có nghĩa. |
| Bỏ câu lặp tiêu đề; nối $4/\varepsilon$ với GLIE; nhãn «= 2»; số cho hàng Monte Carlo | L06-3-01 | Chưa làm | Trang giữ nguyên. |
| Nhãn «bộ năm», nguồn gốc tên Sarsa | L06-3-02 | Chưa làm | Mạch 4 (L06-4-12) vẫn dùng «bộ năm» như đã biết. |
| Ghi rõ chuyển của ví dụ | L06-3-03 | **Làm tốt** | Có dòng $(S_1,A_1,R_2,S_2,A_2)=(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$, nối liền với L06-3-02. |
| Phi ví dụ; tách «Nhắc lại» cho δ; thêm γ vào chú thích (2) | L06-3-03 | Chưa làm | Vẫn hai khái niệm trong một hộp «Định nghĩa.», vẫn «Trực quan. Sai số dương kéo ô lên.» |
| Câu lý do cho dòng 2.3; đưa lịch α vào `<pre>` | L06-3-04 | **Làm tốt** | Có «Mục tiêu đọc đúng $A_{t+1}$ mà 2.5 thực hiện: mẫu Bellman cho $q_\pi$». Có «α ← α_N(s,a)(s,a) khi dùng lịch». |
| Nói rõ chỗ cải thiện ở 2.3; ghi đầu ra ở dòng 3 | L06-3-04 | **Làm một phần** | Có «2.3 chọn $A_{t+1}$ theo bảng sửa ở chuyển trước», nhưng chưa gọi đó là cải thiện sau mỗi chuyển. Dòng 3 chưa có «▷ cùng chính sách ε-tham lam theo Q». |
| Chú giải khung; gạch dưới thay in đậm | L06-3-05 | Chưa làm | — |
| ε = 0 và «kẹt»; nhãn t cho ba khung | L06-3-06 | Chưa làm | — |
| $n=N(s,a)$; viết lại dòng $2^n$; ví dụ trên xe đua | L06-3-07 | **Làm một phần** | Có «Lịch theo lần cập nhật $n=N(s,a)$ của cặp». Dòng $2^n$ và cụm «thực hành» vẫn còn. |
| Tách GLIE; bỏ «giả thiết nền»; ý tưởng chứng minh đầy hơn | L06-3-08 | **Làm một phần, có cải tiến lớn** | Có hình bốn khối, mỗi mũi tên một giả thiết, GLIE tách thành hai vế ✓. Định lý ghi rõ MDP hữu hạn, γ < 1 ✓. Lỗi mới: $T^*$ chưa nhắc lại; ý tưởng chứng minh dùng tên Q-learning. |
| Nhận xét có lý do; điều kiện ε > 6/11; «chỉ để đối chiếu»; sửa hàng ba; bước kiểm tâm | L06-3-09 | **Làm một phần** | Có câu lý do «Kỳ vọng sai số TD bằng 0 nên…» ✓. Bốn ý còn lại chưa làm. |
| Câu dẫn «khác ở mục tiêu, kéo theo…»; hàng phương sai; số cho hàng chệch | L06-3-10 | **Làm một phần** | Câu dẫn ✓. Hàng «Mục tiêu của (Mát, nhanh)» mang dữ liệu phương sai nhưng không kết luận. Lỗi mới: $-\tfrac12$ lấy từ đáp án của trang sau. |
| Nguồn của 7/8; tên lỗi cho từng phương án | L06-3-11 | Chưa làm | — |
| Gộp hai quy ước trùng | L06-3-12 | Chưa làm | — |

**Tóm lại:** vòng này sửa đúng ba chỗ nặng nhất: L06-3-00, lý do của dòng 2.3 ở L06-3-04, và hình hội tụ ở L06-3-08. Còn bảy trang chưa động tới: L06-3-01, L06-3-02, L06-3-05, L06-3-06, L06-3-07 (phần dòng $2^n$), L06-3-11, L06-3-12.

**Lỗi mới do bản sửa tạo ra:**
- L06-3-08: $T^*$ chưa nhắc lại, và tên Q-learning được dùng trước khi dạy.
- L06-3-10: số $-\tfrac12$ đến trước đường tính của nó và làm lộ đáp án câu hỏi ở L06-3-11.

---

## Kiểm trình tự NT-RL-14

### Cả bài (một bài toán: điều khiển phi mô hình)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| Bài toán, ví dụ xe đua (γ = ½, hai lượt), ứng dụng có nguồn | L06-1-05, L06-1-06, L06-1-10 | ✓ |
| Vòng đầy đủ của điều khiển Monte Carlo | L06-2-01 … L06-2-19 | ✓ |
| Cải tiến | mạch 3 (Sarsa), mạch 4 (Q-learning) | Mạch 3 chi tiết ở bảng dưới. |
| Bài tập; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | L06-3-12; L06-4-15 … L06-4-17 | ✓ |

### Vòng rút gọn trong mạch 3

| Bước con | Trang | Kết quả |
|---|---|---|
| Giới hạn của thuật toán trước, nêu bằng một con số | L06-3-01 | ✓ Có $4/\varepsilon$, 8 khi ε = ½. Còn thiếu nối với GLIE (ε → 0). |
| Ý tưởng kèm một cập nhật tính tay | L06-3-02 | ✓ Ô (Mát, nhanh) đi 0 → 1. Hình dùng viền liền/đứt cho «ô sửa/ô đọc», khớp gạch chân liền/đứt ở hàng S A R S A. |
| Chỗ thay đổi | L06-3-03, L06-3-04 | ✓ Dòng 2.3–2.4 và MỤC-TIÊU-SARSA được tô. |
| Chạy tay trên cùng lượt, hiện dần, ngay sau listing | L06-3-05 | ✓ |
| Cài đặt | L06-3-06 | ✓ |
| Đánh giá: điểm bất động, hội tụ, chệch–phương sai, chi phí | L06-3-07 … L06-3-10 | **Lệch, hai chỗ:** (1) định nghĩa Robbins–Monro đến *sau* listing đã gọi «khi dùng lịch»; (2) phương sai chỉ có dữ liệu, không có kết luận, và dữ liệu dùng số của trang sau. |
| Câu hỏi, bài tập | L06-3-11, L06-3-12 | ✓ |

---

## Đối chiếu yêu cầu chung của tác giả

- **Dòng khóa L06-3-00.** Năm cụm, đều là kiến thức thu được ✓.
- **Khung khái niệm cho «mục tiêu Sarsa» (L06-3-03).**
  - Có định nghĩa, ví dụ và tính chất (một dòng mỏng).
  - **Thiếu phi ví dụ và liên hệ thực tế.** Phi ví dụ thật ra đã có sẵn ở ba phương án sai của L06-3-11, chỉ chưa được gọi tên thuộc tính bị vi phạm.
  - Liên hệ thực tế cũng có sẵn: tàu lượn và bộ điều khiển DRAM ở L06-1-10 đều chạy Sarsa, mà DRAM là hệ chạy liên tục, không có lượt. Mạch 3 chưa gọi lại.
- **Quan hệ tổng quát–riêng.**
  - «Như TD(0), nhưng đọc ô cặp» ✓.
  - «Tham lam là ε-tham lam với ε = 0» chưa xuất hiện ở chỗ cần nhất: dãy «chính sách luôn chậm» ở L06-3-06.
- **Câu đủ nghĩa.**
  - L06-3-07 còn hai cụm cụt: «$1/(t+1)$, cặp ở $t=2^n$» và «…, thực hành».
  - Hộp «Định nghĩa.» ở L06-3-07 định nghĩa «lịch theo lần cập nhật» chứ không nói tên khái niệm là «điều kiện Robbins–Monro theo cặp».
- **Tên giải thích ở lần dùng đầu.**
  - «$T^*$» (L06-3-08) chưa giải thích.
  - «Q-learning» (L06-3-08) chưa được dạy.
  - «bộ năm» chưa được gọi tên trong mạch 3.
- **Ranh giới với Bài 02–05.**
  - Bellman cho $q_\pi$ dùng nhãn «Nhắc lại» ✓.
  - Giả thiết hội tụ đúng: GLIE đã chứa «mọi cặp chọn vô hạn lần» (L06-2-16), và hình L06-3-08 tách đúng hai vế này ✓.
  - Monte Carlo dưới GLIE ghi «học phần không nêu định lý» ✓.
  - Mạch không khẳng định «Q-learning tốt hơn» ✓. Ngưỡng 6/11 ở L06-3-09 đúng với «ε cố định đủ lớn thì Sarsa chọn đường an toàn». Tôi đã kiểm: khi ở Mát hai hành động bằng giá trị thì $v(\mathrm M)=2$, $v(\mathrm N)=-2$, và $1-\tfrac{11}{2}\varepsilon=-2$ cho $\varepsilon=\tfrac6{11}$.
- **Mật độ.**
  - L06-3-09 có khoảng 6 ký hiệu nội dòng ($\varepsilon=\tfrac23$, $\pi_{\mathrm{ch}}$, $1-\varepsilon+\tfrac\varepsilon2=\tfrac23$, $p=\tfrac12$, $q$, $\pi_*$), vượt trần 4.
  - Theo tôi đếm tay, L06-3-09 có khoảng 45 âm tiết, nhãn hình 9 âm tiết tính đủ, nên có thể vượt trần 40.
  - Sửa được trong luật: đưa dòng đầu thành công thức hiển thị thứ hai (trang mới có một), và rút tiêu đề hình xuống ≤ 5 âm tiết.

---

## Góp ý theo trang (sửa tại chỗ, không thêm trang)

**L06-3-01** (khoảng 37 âm tiết).
- Thay câu lặp tiêu đề «Monte Carlo chỉ đổi bảng khi lượt kết thúc.» bằng: «GLIE đưa ε về 0, nên lượt dài ra không giới hạn.» Trang vẫn dưới 40 âm tiết.
- Trong hình, ghi cạnh «= 2» nhãn «lợi tức cần vô hạn bước» (5 âm tiết).
- Ghi dưới ba ô kết quả của Monte Carlo các số đã biết từ L06-2-13: $\tfrac74$, $-\tfrac12$, $-10$. Khi đó hai hàng cân xứng: Monte Carlo có số *sau* dải chờ, Sarsa có số *dưới từng chuyển*.

**L06-3-02.** Đặt nhãn ngắn «bộ năm: tên Sarsa» (4 âm tiết) cạnh hàng chữ S A R S A. Mạch 4 dùng từ «bộ năm», nên mạch 3 phải giới thiệu trước.

**L06-3-03** (khoảng 38 âm tiết).
- Chú thích (2) đổi thành «γ nhân ô cặp kế tiếp đã chọn».
- Thay «Trực quan. Sai số dương kéo ô lên.» bằng một phi ví dụ vi phạm đúng thuộc tính «ô của hành động đã chọn»: «Đọc ô chưa chọn $Q(\mathrm M,\mathrm{ch})=0$ cho 1: không là mục tiêu Sarsa.»
- Nếu Bài 05 đã định nghĩa sai số TD, xem mục «Câu hỏi cho tác giả».

**L06-3-04** (khoảng 23 âm tiết, còn chỗ).
- Câu đầu đổi thành: «2.3 chọn $A_{t+1}$ theo bảng vừa sửa: chính sách cải thiện sau mỗi chuyển, không đợi hết lượt.» Câu này gắn dòng 2.3 với lặp chính sách tổng quát và với cải thiện trong lớp ε-mềm của mạch 2.
- Dòng 3 trong `<pre>` thêm «▷ cùng chính sách ε-tham lam theo Q», như MC-ĐIỀU-KHIỂN.
- Chú thích «khi dùng lịch» đổi thành «▷ lịch thỏa Robbins–Monro, trang sau». Cách này báo trước định nghĩa và gỡ chỗ lệch trình tự mà không phải dời trang.

**L06-3-05** (khoảng 21 âm tiết).
- Thêm chú giải một dòng: «Khung: ô đọc từ bảng; $\boxed1$ vừa sửa ở hàng trên, $\boxed0$ là ô thăm dò.» Tốt hơn nữa: vẽ một mũi tên mảnh từ ô vàng $Q(\mathrm M,\mathrm{nh})=1$ ở hàng 0 xuống $\boxed1$ ở hàng 1.
- Đổi «In đậm» thành gạch dưới, như L06-4-07, để hai mạch dùng chung một quy ước.

**L06-3-06** (khoảng 27 âm tiết).
- Thay «chính sách luôn chậm» bằng «tham lam (ε = 0) lần đầu chọn chậm thì kẹt ở $\pi_{\mathrm{ch}}$».
- Nối cuối dãy: «$\to 2 = v_{\pi_{\mathrm{ch}}}(\mathrm M)<\tfrac72$».
- Trong hình, khung «bị cắt» ghi «t = 2, khi L = 3», khung «quá nhiệt» ghi «t = 3, khi không cắt».

**L06-3-07.**
- Hộp định nghĩa đổi thành: «Định nghĩa. Lịch $\alpha_n(s,a)$, với $n=N(s,a)$ là lần cập nhật cặp, thỏa Robbins–Monro theo cặp khi:».
- Thay dòng «$1/(t+1)$, cặp ở $t=2^n$» bằng dòng «$1/n^2$ | không | có» kèm số trên xe đua. Với lịch này, dãy $Q(\mathrm M,\mathrm{ch})$ của L06-3-06 dừng ở khoảng 1,28 thay vì tới 2: đây là ví dụ cho vế «quên giá trị đầu».
- Ở hàng «½ hằng», thêm số đã có: «ô (Mát, nhanh) nhảy 1 → 3/2 rồi lùi: nhiễu không tắt».
- Đổi «…, thực hành» thành «…, hay dùng khi chạy thật».

**L06-3-08** («Hội tụ: …» có hình, trần 40; hiện khoảng 25).
- Khối 3 đổi thành «điểm bất động duy nhất: $q_*$ (Bellman tối ưu, γ < 1)», bỏ $T^*$. Trang khi đó không thêm phần tử mới.
- Nhãn trên mũi tên 1 đổi thành «xe đua, $\varepsilon_n=1/n$: chọn tham lam $1-\tfrac1{2n}\to1$».
- Ý tưởng chứng minh đổi thành: «Mục tiêu Sarsa = mẫu Bellman tối ưu + γ·[ô đã chọn − ô lớn nhất]; phần sau về 0 nhờ GLIE.» Có thể đặt phần này thành công thức hiển thị (trang chưa có công thức hiển thị nào), không dùng tên Q-learning.

**L06-3-09.**
- Dòng đầu chuyển thành công thức hiển thị: $\pi_\varepsilon(\mathrm{ch}\mid\mathrm M)=1-\varepsilon+\tfrac\varepsilon2=\tfrac23$. Phần chữ còn lại: «Lưu ý: $p=\tfrac12$ của mô hình, chỉ để đối chiếu.»
- Rút tiêu đề hình thành «Chênh lệch theo ε». Trục đứng đã nói rõ đại lượng.
- Hàng ba của bảng: «$\tfrac12(v(\mathrm M)+v(\mathrm N))$ | $=-\tfrac8{17}$».
- Thêm hàng «tham lam ở Mát | chậm = tâm: dừng».
- Câu cuối có điều kiện: «ε > 6/11: ở Mát chọn chậm, khác $\pi_*$.»

**L06-3-10** («So sánh», trần 80).
- Đổi tên hàng «Mục tiêu của (Mát, nhanh)» thành «Phương sai mục tiêu». Monte Carlo ghi «lớn: $\tfrac74$; $-3$». Sarsa chỉ giữ số đã tính: «nhỏ hơn: 2; 2 (lượt 1)». Bỏ $-\tfrac12$ để không lộ đáp án L06-3-11. Có thể vẽ hàng này thành biểu đồ chấm trên một trục từ −3 tới 2.
- Hàng chệch:
  - Monte Carlo ghi «không, khi π cố định và giữ mọi lượt; khi điều khiển: có». Như vậy trang không mâu thuẫn với L06-2-19 («Chệch: có»).
  - Sarsa thêm số: «(Nóng, chậm) nhận 3/2 vì đọc $Q(\mathrm M,\mathrm{nh})=1$ khi chưa thấy −10; Monte Carlo nhận $-\tfrac12$».

**L06-3-11.**
- Thêm nguồn của 7/8: «(Mát, chậm) = $0+\tfrac12(1+\tfrac12\cdot\tfrac32)=\tfrac78$ sau t = 0 của lượt 2».
- Bảng phương án thêm cột «Vi phạm»: a «đọc ô lớn nhất, không ô đã chọn»; c «lấy trung bình, không ô đã chọn»; d «chờ hết lượt, không một bước». Trang khi đó làm luôn vai phi ví dụ cho khái niệm mục tiêu Sarsa.

**L06-3-12.** Gộp «$Q(S_T,\cdot)=0$» với «quy ước $Q(S_T,A_T)=0$» thành một quy ước.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L06-3-01: giới hạn chưa nối với GLIE (ε → 0); «= 2» không có nhãn.
- **Hiểu trực quan thuật toán**
  - L06-3-05: hai khung hai nghĩa, không có chú giải.
  - L06-3-06: «luôn chậm» không gắn với ε = 0.
  - L06-3-08: thiếu bước «điểm bất động duy nhất là $q_*$».
- **Mạch dẫn dắt**
  - L06-3-10: $-\tfrac12$ đến trước đường tính của nó và làm lộ đáp án L06-3-11.
  - L06-3-07: định nghĩa đến sau listing đã dùng nó.
  - L06-3-10: phương sai không có kết luận (lệch NT-RL-14).
- **Trực quan hóa**
  - L06-3-10: phép so sánh vẫn là bảng chữ.
  - L06-3-05: chữ in đậm khó thấy.
  - L06-3-06: ba khung không ghi t.
- **Liên kết ví dụ–toán**
  - L06-3-07: dòng $2^n$ không rút ra được; điều kiện không có số trên xe đua.
  - L06-3-08: $1-\tfrac1{2n}$ không có nguồn; $T^*$ chưa nhắc lại.
  - L06-3-11: 7/8 không có nguồn.
- **Cân bằng trực giác–chứng minh**
  - L06-3-08: ý tưởng chứng minh vẫn một dòng và dựa vào tên chưa dạy.
  - L06-3-09: thiếu bước kiểm «tham lam trùng tâm».
- **Từ lý thuyết đến thuật toán**
  - L06-3-04: dòng chọn ε-tham lam chưa gắn với «cải thiện trong lớp ε-mềm» và lặp chính sách tổng quát.
  - L06-3-04: dòng 3 không nêu chính sách đầu ra.

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng ở trang «Bài tập: …».** L06-3-12 có khoảng 10 ký hiệu nội dòng. Đề một bài chứng minh cần các ký hiệu đó; muốn về trần thì phải cắt đề. Trang «Bài tập» có được miễn trần ≤ 4 không? Điểm này không tính vào bảng điểm.
2. **Dữ kiện về Bài 05.** Bài 05 đã định nghĩa *sai số TD* và *điều kiện Robbins–Monro* chưa?
   - Nếu đã có, nhãn «Định nghĩa.» ở L06-3-03 và L06-3-07 phải đổi thành «Nhắc lại:» (ranh giới Bài 02–05), và L06-3-03 khi đó chỉ còn một phần tử mới.
   - Nếu chưa, L06-3-03 đang có hai phần tử mới trên một trang.
   - Không tính vào điểm cho tới khi có dữ kiện.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: L06-3-00 đã giải thích «học theo chính sách» và L06-3-01 có con số đo giới hạn, nhưng lý do $4/\varepsilon$ là vấn đề (GLIE đưa ε → 0) và nghĩa của «= 2» vẫn phải lấy ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: listing đã có lý do «chọn rồi thực hiện đúng $A_{t+1}$», nhưng khung ở L06-3-05, «luôn chậm» ở L06-3-06 và bước «điểm bất động duy nhất là $q_*$» ở L06-3-08 còn phải đoán. |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: các trang nối nhau theo đúng vòng rút gọn, nhưng L06-3-10 dùng số của trang sau và Robbins–Monro đến sau listing. |
| Trực quan hóa | 8,5 | Mốc 8, cộng 0,5: hình hội tụ mới ở L06-3-08 và hình điểm dừng theo ε mang ý chính, nhưng phép so sánh ở L06-3-10 vẫn chỉ là bảng chữ và hình L06-3-08 dùng $T^*$ chưa giải thích. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: L06-3-03 đã ghi rõ chuyển của ví dụ, nhưng dòng $2^n$ ở L06-3-07, nhãn $1-\tfrac1{2n}$ ở L06-3-08 và số 7/8 ở L06-3-11 chưa có đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: điểm dừng ở L06-3-09 đã có lý do và hội tụ có hình trực giác, nhưng ý tưởng chứng minh ở L06-3-08 vẫn một dòng và thiếu bước kiểm tâm ở L06-3-09. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, cộng 0,5: dòng 2.3–2.4 đã gắn với phương trình Bellman cho $q_\pi$, nhưng bước chọn ε-tham lam chưa gắn với cải thiện trong lớp ε-mềm (L06-3-04). |
