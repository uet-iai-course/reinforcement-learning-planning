# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 06", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 11 trang (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-07, L06-1-08, L06-1-09, L06-1-10, L06-1-11).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 06" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/1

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-07, L06-1-08, L06-1-09, L06-1-10, L06-1-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 1 (Mở đầu), Bài 06: Điều khiển phi mô hình

Tôi đã đọc 11 ảnh trong `trang/`, tệp `mach.md` và tệp `cac-mach-khac.md`. Các số trên trang đã được tính lại và đều đúng: $G_0=\tfrac74$, dãy lợi tức của hai lượt, $V(\mathrm M)=\tfrac{93}{128}$ và $V(\mathrm N)=-\tfrac{117}{16}$ sau TD(0) hai lượt, $Q_V\approx1{,}36;\ 0{,}35;\ 2{,}36$, $v_{\pi_1}=(\tfrac72;\tfrac52)$, $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$. Cả bài hiện có đúng 72 trang (11 + 22 + 13 + 18 + 8), tức đã ở trần. Vì vậy mọi đề xuất dưới đây đều sửa ngay trên trang có sẵn hoặc đổi chỗ trang, không thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 05 cho em cách đánh giá một chính sách cố định từ các lượt chơi bằng Monte Carlo hoặc TD mà không cần $p$. Nhưng muốn đổi sang chính sách tốt hơn bằng cách chọn tham lam theo bảng $V$ thì phải tính một tổng có $p$. Thiếu mô hình thì em dừng ở bước cải thiện (L06-1-02).

Bài này đặt bài toán điều khiển phi mô hình: chỉ từ các lượt tác tử tự sinh, tìm một chính sách có giá trị gần $v_*$ (L06-1-05). Mạch đi theo thứ tự:
- nhắc lại Bài 05 (1-02) → định nghĩa bài toán (1-05) → xe đua bị che $p$ (1-06);
- hai trở ngại: bảng $V$ không chọn được hành động (1-07), còn bảng theo cặp mà chọn tham lam thì kẹt ở "luôn chậm" (1-08, 1-09);
- ứng dụng (1-10) → câu hỏi trung tâm (1-11).

### 2. Các phương pháp xuất hiện

**(a) Đánh giá bằng Monte Carlo hoặc TD(0) (nhắc lại, 1-02)**
- *Ý tưởng:* kéo ước lượng giá trị của trạng thái về phía một con số quan sát được.
- *Các bước:* chạy lượt theo chính sách cố định. Ở mỗi trạng thái đã ghé, lấy con số đích: với Monte Carlo là tổng thưởng chiết khấu tới hết lượt, với TD là thưởng một bước cộng giá trị hiện có của trạng thái kế đã chiết khấu. Rồi dịch ước lượng cũ đi một phần khoảng cách tới con số đó.
- *Vì sao hợp bối cảnh:* không cần $p$.
- *Giới hạn:* chỉ đo, không đổi chính sách.
- Trang không gọi $Y$ là "mục tiêu" và không gọi $\alpha$ là "bước học", nên em phải nhớ từ Bài 05. Chỗ này **không rút ra được từ trang chiếu (L06-1-02)**.

**(b) Cải thiện tham lam theo bảng $V$ (nhắc lại 1-02, minh họa 1-07)**
- *Ý tưởng:* với mỗi hành động, lấy thưởng cộng giá trị trung bình của trạng thái kế, rồi chọn hành động lớn nhất.
- *Vì sao không dùng được:* giá trị trung bình đó lấy theo xác suất chuyển. Ở 1-07, cùng một bảng $V$, với $p(\mathrm M\mid\mathrm M,\mathrm{nh})=\tfrac12$ thì chọn chậm, với $p=1$ thì chọn nhanh. Thiếu $p$ thì không chọn được.
- Theo bảng ở 1-07, khi biết đúng $p$ thì tham lam theo $V$ chọn **chậm**, trong khi 1-06 nói $\pi_1$ tối ưu chọn **nhanh**. Em không hiểu vì sao "mô hình thật" lại chọn sai. Trang không nói $V$ còn thô và điều cần thấy chỉ là lựa chọn phụ thuộc $p$: **không rút ra được từ trang chiếu (L06-1-07)**.

**(c) Chọn tham lam theo bảng thưởng trung bình của từng cặp (1-08, 1-09)**
- *Ý tưởng:* giữ một ô cho mỗi cặp (trạng thái, hành động), luôn chọn ô lớn nhất.
- *Các bước:* hai ô ở Mát đều bằng 0. Lần đầu rút được chậm, nhận +1, ô chậm thành 1. Từ đó ô chậm luôn lớn hơn, nên nhanh không bao giờ được thử và ô nhanh mãi bằng 0. Chính sách kẹt ở "luôn chậm", giá trị $2<\tfrac72$.
- *Khác (b):* số theo hành động nên không cần $p$, nhưng thiếu việc thử hành động chưa chọn.
- Hai chỗ trang chưa nói rõ:
  - Kết luận "phải thỉnh thoảng thử hành động khác" chưa được viết ra. Em chỉ suy ra từ tiêu đề "tham lam kẹt": **không rút ra được trọn vẹn từ trang chiếu (L06-1-09)**.
  - Câu "Ô theo cặp cần ghi lợi tức" không có lý do trên trang. Em không biết nó nối gì với câu hỏi về thưởng trung bình: **không rút ra được từ trang chiếu (L06-1-09)**.

**(d) Điều khiển Monte Carlo với ε-tham lam, Sarsa, Q-learning (chỉ có tên ở 1-03, 1-04, 1-10)**
- Em biết thứ tự (thuật toán → cải tiến → cải tiến) và giới hạn mở ra mỗi khối nhờ các ô nét đứt ở 1-04.
- Em không biết nghĩa của các cụm "ε-tham lam", "lớp ε-mềm", "học theo / khác chính sách" (1-03), cũng như "mục tiêu một bước", "mục tiêu cực đại", "học giá trị thăm dò" (1-04). Chữ "mục tiêu" khó nối vì 1-02 không đặt tên này cho $Y$: **không rút ra được từ trang chiếu (L06-1-03, L06-1-04)**.

### 3. Các công thức chính

- **$V(s)\leftarrow V(s)+\alpha[Y-V(s)]$ (1-02):**
  - $V(s)$ là ước lượng cũ; $Y$ là con số đích quan sát được; $Y-V(s)$ là độ lệch.
  - $\alpha$ là phần độ lệch được cộng vào, nên $V$ dịch về phía $Y$.
  - $G_t$ là tổng thưởng chiết khấu tới hết lượt. $R_{t+1}+\gamma V(S_{t+1})$ là thưởng một bước cộng giá trị đã chiết khấu của trạng thái kế.
  - Tên và vai trò của $\alpha$, $Y$ không có trên trang, và không có dòng thay số trong mạch: **không rút ra được từ trang chiếu (L06-1-02)**.
- **$Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$, $\pi'(s)\in\arg\max_a$ (1-02, thay số ở 1-07):**
  - $r$ là thưởng của hành động (1 cho chậm, 2 cho nhanh, đọc được nhờ 1-07).
  - $\gamma=\tfrac12$ làm nhẹ tương lai.
  - Tổng có $p$ là giá trị trung bình của nơi đến; đây đúng là chỗ cần mô hình.
  - $\arg\max$ chọn hành động; "$\Rightarrow v_{\pi'}\ge v_\pi$" nói chính sách mới không kém.
  - Phần này kể được đầy đủ. Riêng việc đổi từ $Q_V$ sang $Q_{v_\pi}$ ở dòng sau không được giải thích (1-02).
- **$G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$ (1-06):**
  - Mỗi thưởng được nhân $\gamma^k$ theo độ trễ; cột lợi tức là $G_t$ tại từng bước.
  - Hai khung vuông quanh đoạn $\mathrm M\xrightarrow{\mathrm{nh},2}$ và quanh $\tfrac74$, $-3$ không có chú giải: **không rút ra được từ trang chiếu (L06-1-06)**.
- **$v_{\pi_{\mathrm{ch}}}(\mathrm M)=1+\tfrac12+\tfrac14+\dots=2<\tfrac72$ (1-09):**
  - Đó là giá trị của "luôn chậm", tức chuỗi +1 chiết khấu mãi. So với $v_*(\mathrm M)$, hiệu số là cái giá của việc kẹt. Kể được.
- **Hai lá $V=\tfrac{93}{128}$, $V=-\tfrac{117}{16}$ (1-07):**
  - Trang chỉ ghi "lá ghi $V$ của TD(0) sau hai lượt, $\alpha=\tfrac12$". Không có đường tính, cũng không nói đó là kết quả chạy tay của Bài 05: **không rút ra được từ trang chiếu (L06-1-07)**.

**Tóm lại, những chỗ phải sửa trước:**
- 1-09: kết luận về thăm dò; câu về lợi tức.
- 1-04: nhãn giới hạn Sarsa thiếu điều kiện.
- 1-02: tên "mục tiêu" của $Y$.
- 1-07: nguồn của $V$; vì sao $p$ thật chọn chậm.
- 1-06: nghĩa của khung vuông.
- 1-03: nghĩa các tên mới.

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang trong bài | Nhận xét |
|---|---|---|
| 1. Bài toán | 1-05 | Đủ giả thiết, đầu vào, đầu ra. Đầu ra viết tắt "không phải $v_\pi$ cho trước" dễ đọc sai. |
| 2. Ví dụ | 1-06 (xe đua, $\gamma=\tfrac12$, hai lượt Bài 05) | Đúng ví dụ chung. Hình để lộ cấu trúc cạnh của $p$ (xem 1-06 ở dưới). |
| 3. Ứng dụng thực tế có nguồn | 1-10 | **Lệch:** đứng sau 1-07–1-09, tức sau các trang kết luận tính chất ("cần số theo hành động", "tham lam kẹt"). **Thiếu nguồn trên mặt trang:** Reddy 2016, Ipek 2008, Mnih 2015 chỉ có ở 5-07. |
| 4. Tính chất | Mầm ở 1-07, 1-09; chính thức ở 2-01–2-09 | Ba tính chất (cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm) đủ. Kết luận của 1-07 và 1-09 được nói lại ở 2-02, 2-03. |
| 5. Ý tưởng + một cập nhật tính tay | 2-10, 2-11 ($Q(\mathrm M,\mathrm{nh})\leftarrow\tfrac74$) | Đúng. |
| 6. Trang "Thuật toán." | 2-12 | Có hàm con có tên. |
| 7. Chạy tay hiện dần | 2-13, 2-14 | Ngay sau listing. |
| 8. Cài đặt | 2-15 | Không có mã. |
| 9. Đánh giá | 2-16–2-19 | Có điểm dừng với ε cố định, GLIE, "chưa có định lý" cho Monte Carlo dưới GLIE, chệch–phương sai, chi phí. |
| 10. Cải tiến | Mạch 3 (giới hạn 3-01), mạch 4 (giới hạn 4-01: $\tfrac{33}{17}>\tfrac{30}{17}$) | Vòng rút gọn đủ (thực tế gần đầy đủ). |
| Bài tập | 2-21, 3-12, 4-14; tổng hợp 4-15–4-17 có lời giải ở cuối mạch 4 | Đúng chỗ. |

Phần của mạch 1 bị trừ ở **bước 3**: thứ tự lệch và thiếu nguồn. Cách sửa trong luật là chuyển 1-10 lên ngay sau 1-06 và thêm cột nguồn (xem 1-10).

---

## Kiểm yêu cầu chung của tác giả (phạm vi mạch 1)

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | Đạt (1-01). |
| Giới hạn Bài 05 để lại | Có ở 1-02, nhưng viết như hai "Nhắc lại", chưa nói thành giới hạn. |
| Khung khái niệm cho "bài toán điều khiển phi mô hình" | Có định nghĩa (1-05), ví dụ (1-06), tính chất (1-07, 1-09), liên hệ thực tế (1-10). **Thiếu phi ví dụ tách bạch.** Cụm "không phải $v_\pi$ cho trước" chỉ là phi ví dụ nén lại, không chỉ rõ thuộc tính bị vi phạm. |
| Quan hệ tổng quát–riêng | 1-03 mục 4 ghi "Phân biệt học theo chính sách và học khác chính sách", đặt hai khái niệm như hai loại rời nhau, trái với yêu cầu "trường hợp $b=\pi$". Mục 2 chưa nói tham lam là ε-tham lam với $\varepsilon=0$. |
| Câu đủ nghĩa, không cụm cụt | Chưa đạt ở: 1-03 "bảng giá trị trạng thái chưa đủ" (đủ cho việc gì?); 1-05 "không phải $v_\pi$ cho trước"; 1-07 "cần số theo hành động"; 1-09 "Ô theo cặp cần ghi lợi tức"; 1-04 "học giá trị thăm dò". |
| Tên giải thích ở lần dùng đầu | Chưa đạt: $p$ ở 1-02 chưa gọi là "hàm động lực"; ε-tham lam, ε-mềm, học theo/khác chính sách (1-03); DQN, "mã hóa ô xếp", "bảng 2 187 ô" (1-10); $Q(\cdot,\cdot)$ ở hình 1-09. |
| Ký hiệu nhất quán | Chữ $Q$ mang ba nghĩa trong năm trang: $Q_V$ là nhìn trước một bước qua $p$ (1-02, 1-07); $Q(\text{Mát},\cdot)$ là thưởng trung bình (1-09); $Q$ là trung bình lợi tức (2-02). |
| Không mã nội bộ | Đạt. Bộ đếm "1 . 4" ở góc dưới là của trình chiếu (xem câu hỏi cho tác giả). |
| Ranh giới Bài 02–05 | Đạt: chỉ nhắc lại cập nhật Monte Carlo/TD và cải thiện tham lam, không định nghĩa lại. |
| Không khẳng định Q-learning tốt hơn khi không kèm điều kiện | **Vi phạm ngầm ở 1-04.** Nhãn giới hạn giữa Sarsa và Q-learning là "học giá trị thăm dò", không kèm "ε cố định". Đọc theo mũi tên, Q-learning là cách vá giới hạn chung của Sarsa, trong khi Sarsa với GLIE cũng hội tụ về $q_*$ (3-08). |
| Mật độ (ước lượng) | 1-02 ≈ 39/40. 1-05 ≈ 37. 1-06 ≈ 38–42 (nhãn "nhãn: hành động · ? · phần thưởng" 6 âm tiết phải tính). 1-07 ≈ 38, có khoảng 5 ký hiệu nội dòng ($V$, $\alpha=\tfrac12$, $p(\mathrm M\mid\mathrm M,\mathrm{nh})$, $V$, $p$), sát hoặc vượt trần 4. 1-08 ≈ 40. 1-09 ≈ 35. Mọi đề xuất phải đổi chữ, không cộng chữ. |

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: những chỗ có thể làm hiểu sai

**L06-1-04, nhãn giới hạn Sarsa → Q-learning (Từ lý thuyết đến thuật toán; ranh giới khẳng định)**
- Đổi ô nét đứt "học giá trị thăm dò" thành **"ε cố định: Sarsa học giá trị khi còn thăm dò"**. Trang Nội dung có trần 80, nên nhãn dài vẫn vừa.
- Đổi tương ứng ở hình 5-01 ("phụ thuộc thăm dò") để hai trang khớp nhau; trang đó thuộc mạch khác, chỉ ghi để đồng bộ.

**L06-1-09, kết luận về thăm dò (Ý đồ; Cân bằng trực giác–chứng minh)**
- Bỏ câu "Ô theo cặp cần ghi lợi tức." Câu này không có lý do trên trang, và ý "ô ghi lợi tức" đã có ở 2-02 với đúng số $\tfrac74$.
- Thay bằng: **"Kết luận: ô nhanh không bao giờ được sửa; muốn thoát kẹt, tác tử phải thỉnh thoảng thử hành động chưa chọn."**
- Để vừa trần, rút gọn hai phương án: "a sai: ô chậm thành $1$"; "c sai: hai ô là $1$ và $0$". Tổng ≈ 38 âm tiết.
- Sắp lại lượt bấm cho theo thứ tự a, b, c. Hiện a và c hiện ở lượt 1, b ở lượt 2.
- Trong hình, đổi "Q(Mát, chậm) = 1" thành **"ô (Mát, chậm) = 1"** để $Q$ chưa mang nghĩa "thưởng trung bình" trước khi 2-02 định nghĩa $Q$ là trung bình lợi tức.

**L06-1-07, vì sao $p$ thật chọn chậm (Liên kết ví dụ–toán)**
- Bỏ bảng "$p(\mathrm M\mid\mathrm M,\mathrm{nh})$ | Chọn". Bỏ được khoảng 8 âm tiết và 1 ký hiệu nội dòng.
- Đưa thông tin của bảng vào hình bằng lượt bấm:
  - Lượt 1: hai vòng vàng "?" trên nhánh nhanh hiện **½** và **½**. Nhánh chậm tô đậm, gắn nhãn "chọn". Cạnh mỗi lá hiện giá trị $Q_V$.
  - Lượt 2: hai vòng đổi thành **1** và **0**, lá Nóng mờ đi, nhánh nhanh tô đậm "chọn".
- Dùng chỗ trống cho kết luận đủ nghĩa: **"Kết luận: cùng bảng $V$, đổi $p$ thì đổi hành động được chọn; thiếu $p$, cần một giá trị cho mỗi cặp (trạng thái, hành động)."**
- Thêm một câu ngắn: **"$V$ còn thô, nên lựa chọn này chưa chắc tối ưu."** Câu này giải tỏa mâu thuẫn với $\pi_1$ ở 1-06.
- Sửa "Nhắc lại" thành **"Nhắc lại: lá ghi $V$ mà TD(0) học được từ hai lượt ở trang trước, $\alpha=\tfrac12$ (Bài 05)."** Như vậy hai con số có nguồn rõ ràng.

### Ưu tiên 2: trình tự và nguồn

**L06-1-10, chuyển lên ngay sau 1-06 (Mạch dẫn dắt, NT-RL-14 bước 3)**
- Thứ tự mới: 1-05 bài toán → 1-06 ví dụ → **1-10 ứng dụng** → 1-07, 1-08/09 (mầm tính chất) → 1-11.
- Đổi cột "Lưu giá trị" (mã hóa ô xếp, mạng nơ-ron là chuyện xấp xỉ hàm, ngoài bài) thành cột **"Trạng thái · hành động · thưởng"**, và thêm cột **"Nguồn"**. Nội dung các hàng:
  - **Tàu lượn bay theo cột khí nóng:** gia tốc gió, mô-men lăn · đổi góc nghiêng · tốc độ lên. Sarsa. *Reddy và cộng sự (2016)*.
  - **Bộ điều khiển bộ nhớ DRAM:** hàng đợi lệnh · lệnh kế tiếp · +1 khi đọc/ghi. Sarsa. *Ipek và cộng sự (2008)*.
  - **DQN (deep Q-network, mạng Q sâu) trên Atari:** khung hình · nút điều khiển · điểm số. Mục tiêu Q-learning. *Mnih và cộng sự (2015)*.
  - **Lunar Lander (mô phỏng hạ cánh, bài thực hành):** vị trí, vận tốc rời rạc · 4 lệnh động cơ · thưởng hạ cánh. Sarsa, Q-learning.
- Ghi rõ "2 187" là số trạng thái hay số ô; hiện sinh viên không biết.
- Câu đầu trang nên nói rõ hơn vì sao các hệ này không có $p$: **"Như xe đua, mỗi hệ không có $p$; tác tử chỉ thấy kết quả của hành động đã chọn."**

### Ưu tiên 3: đủ khung khái niệm, gọi đúng tên

**L06-1-02, biến hai "Nhắc lại" thành giới hạn có hình (Trực quan hóa; Ý đồ)**
- *Hình đề xuất "vòng đánh giá–cải thiện"* (nhắc lại GPI):
  - Hai nút, $\pi$ bên trái và $V$ bên phải.
  - Mũi tên trên $\pi\to V$ ghi "đánh giá: MC, TD" với dấu ✓ xanh, nhãn "không cần $p$".
  - Mũi tên dưới $V\to\pi$ ghi "cải thiện tham lam" với ô **$p$ viền đỏ**, dấu ✗, nhãn "cần $p$".
  - Mỗi nhãn tối đa 5 âm tiết.
- Hình này thay dòng thứ hai của công thức 2 ($\pi'\in\arg\max\Rightarrow v_{\pi'}\ge v_\pi$); giữ dòng $Q_V$ và tô đỏ thừa số $p(s'\mid s,a)$.
- Chữ đề xuất (≈ 37 âm tiết):
  - "Nhắc lại: Bài 05 đánh giá chính sách cố định, không cần **hàm động lực $p$**; **$Y$ là mục tiêu**."
  - "Kết luận: cải thiện tham lam theo $V$ còn cần $p$."
  - "Ký hiệu: $m(s)$ là số hành động."
- Thêm nhãn dưới $Y$ trong công thức ($\underbrace{Y}_{\text{mục tiêu}}$, không tính âm tiết). Từ đó "mục tiêu một bước", "mục tiêu cực đại" ở 1-04 và khung "một khung cập nhật, ba mục tiêu" ở 5-02 có điểm tựa từ trang đầu.

**L06-1-05, phi ví dụ bằng hình (Khung khái niệm; Trực quan hóa)**
- Đổi dòng đầu ra thành **"Đầu ra: một chính sách có giá trị gần $v_*$."** Bỏ cụm "không phải $v_\pi$ cho trước"; ý đó đã có ở 1-02.
- Hình hai ô cạnh nhau:
  - *Trái (giữ nguyên):* "phi mô hình". Nhánh chậm đậm "đã chọn", nhánh nhanh nét đứt "?" "chưa có dữ liệu".
  - *Phải (mới, nhỏ):* "phi ví dụ: có $p$". Cây một bước từ Mát, cả hai nhánh nét liền; nhánh nhanh tách hai lá có xác suất **½, ½**. Chú thích: "Bài 04: lập kế hoạch".
- Phi ví dụ này vi phạm đúng một thuộc tính (có $p$) và giữ nguyên đầu ra (một chính sách).
- Ước lượng ≈ 39 âm tiết sau khi bỏ 5 âm tiết ở dòng đầu ra.

**L06-1-03, tên mới và quan hệ tổng quát–riêng (trang Mục tiêu, trần 80)**
- Mục 1: "…vì sao bảng giá trị trạng thái **không đủ để chọn hành động khi thiếu $p$**."
- Mục 2: "Tính phân phối ε-tham lam (ε-greedy: chọn đều với xác suất ε, còn lại chọn tham lam; **tham lam là ε = 0**); kiểm một chính sách có thuộc lớp ε-mềm (ε-soft) không."
- Mục 4: **"Nhận ra học theo chính sách (on-policy) là trường hợp riêng của học khác chính sách (off-policy): chính sách sinh dữ liệu trùng chính sách được học."**

**L06-1-06, chú giải và tránh hiểu lầm (Liên kết ví dụ–toán)**
- Thêm chú giải ngắn cho khung vuông: **"khung: hai lần ghé (Mát, nhanh)"** (5 âm tiết, không tính). Hoặc bỏ khung ở trang này, vì 2-13 mới cần nó.
- Thay nhãn chú thích 6 âm tiết "nhãn: hành động · ? · phần thưởng" bằng "hành động · ? · thưởng" để không vượt trần.
- Thêm nhãn **"tác tử không thấy cạnh"** (5 âm tiết) dưới đồ thị. Hiện đồ thị để lộ tập đích của $p$: cạnh chậm ở Mát chỉ có một đích, nên "?" ở đó thực chất bằng 1. Đây cũng là lý do 1-07 vẽ nhánh chậm không có "?", điều sinh viên dễ thắc mắc.
- Sửa câu lưu ý cho đủ nghĩa: **"Lưu ý: tác tử không biết nghiệm của Bài 04: $\pi_1$ nhanh ở Mát, chậm ở Nóng; $v_*=(\tfrac72;\tfrac52)$."**

**L06-1-08, nối với 1-07**
- Đổi câu hỏi để nói rõ ô ghi gì: **"Câu hỏi: mỗi ô ghi thưởng trung bình của cặp; tác tử chọn ô lớn nhất, đồng hạng chọn đều, lần đầu rút được chậm. Khi nào lái nhanh ở Mát?"** Độ dài gần như cũ.
- Như vậy câu hỏi nối thẳng với kết luận "cần một giá trị cho mỗi cặp" của 1-07: đã có số theo cặp, nhưng chỉ chọn tham lam thì chưa đủ.

**L06-1-04, phần còn lại:** danh sách năm mạch nên xếp một cột để mục 4 không bị gãy dòng. Ngoài ra hình đã tốt: mỗi giới hạn nằm đúng dưới mũi tên mà nó mở ra.

---

## Câu hỏi cho tác giả

1. **Hai khung trình tự trái nhau.** Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế) đặt liên hệ thực tế **cuối**, còn NT-RL-14 đặt ứng dụng **trước** tính chất. Tôi chấm theo NT-RL-14, đúng như yêu cầu, và đề xuất chuyển 1-10 lên sau 1-06. Nếu tác giả muốn với khái niệm "bài toán" thì giữ liên hệ thực tế ở cuối, điểm trừ này bỏ.
2. **Mạch 1 không có trang tiêu đề mạch** (các mạch khác có trang x-00 với dòng khóa). Mạch mở đầu có cần một dòng khóa "kiến thức thu được sau mạch" không, hay bìa đã đủ? Thêm trang thì vượt trần 72. Tôi không trừ điểm.
3. **Có phải nhắc lại chú thích tên ở mỗi bài không**, ví dụ "TD (sai phân thời gian)" đã giải thích ở Bài 05? Nếu chỉ cần ở lần dùng đầu trong học phần, 1-02 có thêm khoảng 5 âm tiết cho tên "hàm động lực $p$" và "$Y$ là mục tiêu".
4. **Bộ đếm "1 . 4" ở góc dưới phải** do trình chiếu sinh ra. Nó có thuộc "huy hiệu số" cần bỏ không? Tôi không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: 1-02, 1-05, 1-07, 1-09 cho thấy vì sao cần điều khiển phi mô hình, nhưng kết luận "phải thăm dò" ở 1-09 chưa viết ra và nguồn của $V$ ở 1-07 phải nhớ từ Bài 05, nên lời kể chưa trọn từ mặt trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được vì sao tham lam theo $V$ cần $p$ và vì sao tham lam theo bảng cặp bị kẹt; các khối Monte Carlo, Sarsa, Q-learning ở 1-04 chỉ có nhãn ("mục tiêu một bước", "mục tiêu cực đại") vì 1-02 chưa gọi $Y$ là mục tiêu. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: ứng dụng 1-10 đứng sau các trang tính chất (lệch NT-RL-14 bước 3), chuyển 1-09 → 1-10 thiếu lý do, và câu cuối 1-09 đưa thêm một ý lạc mạch. |
| Trực quan hóa | 8 | Mốc 8: hình 1-05, 1-07, 1-09 mang ý chính; giới hạn của Bài 05 ở 1-02 vẫn chỉ bằng chữ và công thức, và 1-10 chưa vẽ cách mỗi hệ ánh xạ vào trạng thái–hành động–thưởng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $Q_V$ có dòng thay số đủ từng số hạng; $V=\tfrac{93}{128}$ không có đường tính, khung vuông ở 1-06 chưa có nghĩa, và $Y$, $\alpha$ ở 1-02 chưa được gọi tên. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: hai kết luận chính đều có phản ví dụ tính bằng số ($Q_V$ theo hai $p$; $2<\tfrac72$), nhưng câu "ô theo cặp cần ghi lợi tức" không có lý do trên trang. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: 1-04 nối từng giới hạn với khối sau, nhưng nhãn "học giá trị thăm dò" thiếu điều kiện ε cố định, nên đọc như Q-learning luôn hơn Sarsa. |
