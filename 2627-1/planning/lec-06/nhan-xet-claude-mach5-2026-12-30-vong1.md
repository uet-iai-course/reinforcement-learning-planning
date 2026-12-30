# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 8 trang (L06-5-00, L06-5-01, L06-5-02, L06-5-03, L06-5-04, L06-5-05, L06-5-06, L06-5-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/5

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
# Báo cáo góp ý: Bài 06, mạch 5 "Tổng kết" (L06-5-00 … L06-5-07)

Tôi đã đọc 8 ảnh trong `trang/`, đối chiếu với `mach.md`, và dùng `cac-mach-khac.md` để biết sinh viên đã học gì ở mạch 1–4. Chỉ mạch 5 được chấm điểm. Phần kiểm trình tự của cả bài nằm ở mục 2; lệch ở mạch khác chỉ được ghi nhận, không tính vào điểm.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Bài này giải bài toán: không biết hàm động lực $p$, chỉ có các lượt tương tác, thì tìm chính sách tốt thế nào. Phần tổng kết xếp ba thuật toán thành một chuỗi Monte Carlo → Sarsa → Q-learning (L06-5-01). Thuật toán sau ra đời vì giới hạn của thuật toán trước: Monte Carlo phải "chờ hết lượt", Sarsa "phụ thuộc thăm dò". Cả ba dùng chung một khung cập nhật bảng $Q$ và chỉ khác mục tiêu (L06-5-02). Sau đó mạch nêu mỗi thuật toán bảo đảm gì dưới giả thiết nào (L06-5-03), trả lời câu hỏi trung tâm (L06-5-04) và cho câu tự kiểm tra (L06-5-05).

Có hai lý do gốc mà sinh viên không tìm thấy trên trang:
- **Vì sao phải thăm dò** (tham lam bị kẹt ở chính sách luôn chậm): không rút ra được từ trang chiếu (L06-5-01 đến L06-5-04). Các trang chỉ ghi "ε cố định", "GLIE" mà không nói vì sao cần ε > 0.
- **Vì sao bảng $V$ không đủ**: L06-5-01 chỉ ghi "cần giá trị từng cặp", còn L06-5-04 ghi "không cần $p$". Sinh viên phải tự nối hai mảnh này.

### 1.2. Từng phương pháp

**Cải thiện ε-tham lam** (L06-5-03, hàng 1)
- **Ý tưởng:** chính sách mới ε-tham lam theo giá trị đúng của chính sách cũ thì không kém chính sách cũ, vì "cực đại ≥ trung bình". Với ε = 0 ta được cải thiện tham lam.
- **Từng bước:** giữ phần chọn đều, dồn phần còn lại vào hành động có giá trị lớn nhất. Không rút ra được từ trang chiếu (L06-5-03): trang không nhắc chính sách ε-tham lam chia xác suất thế nào.
- **Vì sao giải được vấn đề, khác cái trước ở đâu:** cải thiện được mà vẫn giữ thăm dò. Phần "vẫn giữ thăm dò" không nằm trên trang.

**Điều khiển Monte Carlo**
- **Ý tưởng:** mỗi ô $Q(s,a)$ là trung bình lợi tức nhận được sau cặp đó.
- **Từng bước:** chạy hết một lượt, tính lợi tức từng bước, rồi kéo ô của từng cặp về lợi tức đó (L06-5-02: "$G_t$, trung bình mẫu", "cả lượt").
  - Hành động được chọn ε-tham lam theo $Q$, và chính sách đổi sau mỗi lượt (vòng đánh giá → cải thiện): không rút ra được từ trang chiếu (L06-5-01, L06-5-02). Không trang nào vẽ hay nói vòng điều khiển.
  - "Lần ghé đầu": không rút ra được từ trang chiếu.
- **Vì sao giải được vấn đề:** chỉ dùng lợi tức quan sát được, nên không cần $p$.
- **Bảo đảm:** với ε cố định, nếu bảng ổn định thì cho chính sách ε-mềm tốt nhất. Với GLIE thì chưa có định lý, vì lợi tức của một ô đến từ nhiều chính sách (L06-5-01).

**Sarsa**
- **Ý tưởng:** thay lợi tức bằng thưởng một bước cộng giá trị chiết khấu của cặp kế tiếp.
- **Từng bước:** thực hiện hành động, thấy thưởng và trạng thái mới, đọc ô của hành động kế tiếp, tính mục tiêu, sửa ô của cặp vừa làm.
  - Hành động kế tiếp được chọn trước khi cập nhật, và chính hành động đó sẽ được thực hiện: không rút ra được từ trang chiếu (L06-5-02). Trang chỉ đóng khung $A_{t+1}$, không nói khung nghĩa là gì.
- **Vì sao giải được vấn đề, khác Monte Carlo:** cập nhật sau mỗi chuyển từ một "bộ năm", nên không chờ hết lượt.
- **Giới hạn:** "ε cố định: giá trị thăm dò" (L06-5-02). Ghép với L06-5-04 ý 3, sinh viên đoán được Sarsa học chính sách ε-mềm tốt nhất chứ không phải $\pi_*$. Hệ quả hành vi (chọn đường an toàn) không rút ra được từ trang chiếu.

**Q-learning**
- **Ý tưởng:** đọc ô lớn nhất của hàng kế tiếp thay vì ô của hành động đã chọn.
- **Vì sao giải được vấn đề:** mục tiêu không phụ thuộc bước thăm dò, nên bảng về $q_*$ chỉ cần độ phủ và Robbins–Monro (L06-5-04 ý 2).
- **Khác Sarsa:** dùng "bộ bốn".
- **Không rút ra được từ trang chiếu:**
  - Đây là **học khác chính sách**, với hành vi $b$ khác đích $\pi$, và học theo chính sách là trường hợp $b=\pi$. Không trang nào của mạch 5 nêu các tên "chính sách hành vi", "chính sách đích", "theo/khác chính sách", dù đây là mục tiêu học tập thứ 4 (L06-1-03).
  - Vòng tròn quanh ô "nhanh" trong khối Q-learning ở L06-5-01 không có nhãn. Sinh viên không biết đó là "ô được đọc vào mục tiêu".
- **Giới hạn:** "khi học thu không hơn Sarsa; mỗi cặp một ô" (L06-5-02). Điều kiện "tại điểm dừng" và trường hợp ε nhỏ (hai bên chọn như nhau) không rút ra được từ trang chiếu.

**Sarsa kỳ vọng** (đã học ở L06-4-11): không xuất hiện trong mạch 5.

### 1.3. Các công thức chính

**Khung cập nhật** $Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha[Y_t-Q(S_t,A_t)]$ (L06-5-02)
- $Q(S_t,A_t)$ là ước lượng cũ của cặp vừa thực hiện, $\alpha$ là bước học, $Y_t$ là mục tiêu.
- Hiệu $Y_t-Q$ (sai số) và việc "ô dịch một phần α về phía mục tiêu" không được gọi tên hay nói bằng lời: không rút ra được từ trang chiếu (L06-5-02). Sinh viên chỉ đọc được từ dạng công thức.

**Ba mục tiêu** (L06-5-02)
- $G_t$: lợi tức. Chữ "trung bình mẫu" nằm ở cột mục tiêu, nên sinh viên dễ hiểu nhầm đó là một loại mục tiêu. Thực ra nó nói về bước học $1/N$: không rút ra được từ trang chiếu.
- $R_{t+1}+\gamma Q(S_{t+1},\boxed{A_{t+1}})$: thưởng một bước cộng chiết khấu nhân giá trị ô của hành động kế tiếp. Ý nghĩa khung không ghi.
- $R_{t+1}+\gamma\boxed{\max_{a'}}Q(S_{t+1},a')$: ô lớn nhất của hàng kế tiếp. Việc "max" ứng với chính sách đích tham lam: không rút ra được từ trang chiếu.

**$v_{\pi'}\ge v_\pi$** (L06-5-03): giá trị chính sách mới không nhỏ hơn chính sách cũ ở mọi trạng thái. Sinh viên kể lại được.

**$Q_t\to q_*$** (L06-5-03): bảng hội tụ về giá trị tối ưu. Ba giả thiết "giả thiết nền", "GLIE", "Robbins–Monro theo cặp" không được diễn lại bằng lời, nên sinh viên phải nhớ L06-3-07, L06-3-08, L06-2-16. Chỉ "độ phủ" được diễn lại (L06-5-01).

**"ε-mềm tốt nhất: tham lam theo giá trị của chính nó"** (L06-5-03): sinh viên sẽ kể lại thành "chính sách tham lam". Điều này **sai**: L06-3-09 viết "ε-tham lam theo nó".

---

## 2. Kiểm trình tự NT-RL-14 cho Bài 06 (một bài toán, mười bước)

| Bước | Yêu cầu | Trang | Kết quả |
|---|---|---|---|
| 1. Bài toán | giới hạn Bài 05 (dự đoán đánh giá chính sách cố định; cải thiện theo $v$ cần $p$); bài toán điều khiển phi mô hình | L06-1-02, L06-1-05 | đạt |
| 2. Ví dụ | xe đua, $\gamma=\tfrac12$, hai lượt | L06-1-06 | đạt |
| 3. Ứng dụng có nguồn | | L06-1-10 | có. Theo chữ trên trang, nguồn chỉ nằm ở L06-5-07. Trang đứng **sau** L06-1-07–1-09 (tính chất): lệch thứ tự ứng dụng → tính chất |
| 4. Tính chất | cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm | L06-1-07–1-09; L06-2-01–2-09 | đạt, nhưng tách làm hai nơi (mạch 1 và mạch 2) |
| 5. Ý tưởng kèm cập nhật tính tay | | L06-2-10, L06-2-11 | đạt |
| 6. Listing chia hàm con | | L06-2-12 | đạt |
| 7. Chạy tay hiện dần | | L06-2-13, L06-2-14 | đạt |
| 8. Cài đặt | | L06-2-15 | đạt |
| 9. Đánh giá | điểm dừng với ε cố định, GLIE, chệch–phương sai, chi phí | L06-2-16–2-19 (và L06-2-09) | đạt |
| 10. Cải tiến, vòng rút gọn | Sarsa: giới hạn có số (lượt không kết thúc, $1+\tfrac12+\dots=2$) → ý tưởng → dòng tô → chạy tay cùng lượt → hội tụ, ε cố định. Q-learning: giới hạn có số ($\tfrac{33}{17}>\tfrac{30}{17}$ chọn chậm, $\pi_*$ chọn nhanh) → ý tưởng → listing → chạy tay cùng hai lượt → hội tụ, thành tích | L06-3-01–3-10, L06-4-01–4-12 | đạt |
| Bài tập | mỗi mạch có Câu hỏi và Bài tập; bài tổng hợp có Lời giải cuối mạch nội dung cuối | L06-2-20–21, L06-3-11–12, L06-4-13–17 | đạt |
| Tổng kết (TB32) | sơ đồ neo → bảng phương pháp → kết luận → tự kiểm tra | L06-5-01, 5-02, 5-04, 5-05 | thứ tự đạt. Xem các điểm trừ dưới đây |

**Lệch trình tự thuộc mạch 5** (tính vào "Mạch dẫn dắt"):

- **L06-5-01, nhãn giới hạn không khớp sơ đồ Nội dung L06-1-04.**
  - Giới hạn đầu: L06-1-04 ghi "tham lam bị kẹt", L06-5-01 ghi "cần giá trị từng cặp".
  - Giới hạn thứ ba: L06-1-04 ghi "học giá trị thăm dò", L06-5-01 ghi "phụ thuộc thăm dò".
  - Hệ quả: tính chất "phải thăm dò" (bước 4) biến mất khỏi sơ đồ neo, và sinh viên thấy hai cách gọi cho cùng một chỗ chuyển.
- **L06-5-01, L06-5-02, L06-5-03, L06-5-04 lặp cùng một nội dung bốn lần.** Bảo đảm "ε cố định → ε-mềm tốt nhất", "thêm GLIE", "thêm độ phủ" xuất hiện ở lớp 1–3 của L06-5-01, ở cột Bảo đảm của L06-5-02, ở các hàng 2–4 của L06-5-03 và ở ý 2–3 của L06-5-04. L06-5-03 gần như không đẩy câu hỏi thêm bước nào.

**Lệch ở mạch khác** (chỉ ghi nhận, không chấm):
- L06-1-10 đứng sau L06-1-07–1-09.
- Nguồn của ứng dụng không nằm trên trang L06-1-10.

---

## 3. Nhận xét theo trang

### L06-5-00: trang tiêu đề mạch

- "ba mục tiêu" dễ hiểu nhầm với "Mục tiêu học tập". Nên ghi "ba cách tính mục tiêu cập nhật".
- Dòng khóa chưa nêu kiến thức về học theo/khác chính sách.

**Đề xuất** (4 cụm):
- một khung cập nhật bảng Q, ba cách tính mục tiêu
- học theo chính sách là trường hợp b = π của học khác chính sách
- điều kiện để bảng về q*: GLIE hay độ phủ
- điểm dừng khi ε cố định và cái giá của thăm dò

### L06-5-01: sơ đồ neo

1. **Khối "Điều khiển phi mô hình" không vẽ vòng điều khiển.** Khối chỉ có "chậm, nhanh, chưa biết". Vòng chung của cả ba thuật toán (chọn ε-tham lam theo $Q$ → tương tác → cập nhật ô → chính sách đổi) không có trên trang nào của mạch. Đây là chỗ khiến sinh viên không kể lại được "điều khiển khác dự đoán ở đâu".
2. **Khối Monte Carlo và khối Sarsa rỗng, khối Q-learning có hai ô nhưng vòng tròn không nhãn.** Theo `mach.md`, ô "chậm" có "khung nét đứt", nhưng ảnh cho thấy viền liền tô vàng. Nếu đúng là nét đứt thì lại trùng với chú giải "nét đứt là giới hạn". Sơ đồ không cho thấy mỗi thuật toán **đọc gì** để tính mục tiêu, trong khi đó chính là chỗ khác nhau duy nhất của ba thuật toán.
3. **Ô dưới khối là cụm cụt.** "ε cố định / bảng ổn định / ε-mềm tốt nhất", "thêm GLIE", "hành vi thu không hơn" không cho biết hơn ai, và trong điều kiện nào.
4. **Câu "Cùng ε cố định, hành vi Q-learning thu không hơn Sarsa" thiếu điều kiện.**
   - Thiếu "tại điểm dừng": khi đang học, kết luận không được bảo đảm.
   - Thiếu vế "ε đủ nhỏ thì hai thuật toán chọn như nhau; ε đủ lớn thì Sarsa chọn đường an toàn".
   - Thiếu lý do một dòng: "hành vi của Q-learning cũng ε-mềm, nên không vượt chính sách ε-mềm tốt nhất".
5. **Hai tên cho một giới hạn.** "dữ liệu riêng từng cặp" (L06-5-01) và "mỗi cặp một ô" (L06-5-02) nên thống nhất làm một.

**Hình đề xuất, thay hình hiện tại, không thêm trang:**

- **Khối trái "Điều khiển phi mô hình":** một vòng nhỏ ba nút: bảng $Q$ → (chọn ε-tham lam) → lượt tương tác → (cập nhật ô) → bảng $Q$. Nhãn dưới khối: "chung cho cả ba thuật toán".
- **Ba khối thuật toán**, mỗi khối có một hình nhỏ "mục tiêu đọc gì":
  - **Monte Carlo:** dải thưởng $R_{t+1}, R_{t+2},\dots$ kéo tới ô vuông "kết thúc", nhãn "cả lượt".
  - **Sarsa:** hàng hai ô của trạng thái kế tiếp. Ô hành vi chọn có viền đứt, và mũi tên "đọc" chỉ vào **chính ô đó**. Nhãn "đọc ô hành vi chọn: theo chính sách".
  - **Q-learning:** cùng hàng hai ô. Ô hành vi chọn có viền đứt, ô lớn nhất được khoanh liền, mũi tên "đọc" chỉ vào ô khoanh. Nhãn "đọc ô lớn nhất: khác chính sách".
- **Nhãn giới hạn trên các mũi tên** (nét đứt):
  - từ bài toán sang Monte Carlo: "cần Q và thăm dò" (khớp L06-1-04: bảng V cần $p$, tham lam bị kẹt);
  - từ Monte Carlo sang Sarsa: "chờ hết lượt";
  - từ Sarsa sang Q-learning: "học giá trị của chính sách đang thăm dò".
- **Dải đáy:** "mỗi cặp một ô, không khái quát".
- **Hiện dần:** bấm 1 hiện Monte Carlo, bấm 2 hiện Sarsa, bấm 3 hiện Q-learning.
- **Chữ dưới hình:**
  - "Theo chính sách là trường hợp b = π của khác chính sách."
  - "Với ε cố định, tại điểm dừng: ε nhỏ thì hai bên chọn như nhau; ε lớn thì Sarsa chọn đường an toàn, khi học thu nhiều hơn."
  - Giữ câu "Monte Carlo với GLIE chưa có định lý: lợi tức của một ô đến từ nhiều chính sách."
- **Lớp điều kiện hội tụ** (lớp 2–3 hiện tại) chuyển hẳn sang L06-5-03 để hết lặp.
- **Ước lượng số âm tiết:** khoảng 75–80 (nhãn dài hơn 5 âm tiết tính đủ), trong trần 80. Cần đếm lại bằng `deck_lint.py`.

### L06-5-02: bảng ba phương pháp

1. **Cột "Bảo đảm" làm sinh viên hiểu sai.**
   - Monte Carlo "ε cố định: ε-mềm tốt nhất" thiếu "nếu bảng ổn định", nên thành khẳng định quá mức.
   - "thêm GLIE" và "thêm độ phủ" không nói thêm vào cái gì. Trang không có Robbins–Monro, cũng không có giả thiết nền.
   - Đọc theo hàng, sinh viên dễ hiểu Q-learning cần cả GLIE lẫn độ phủ. Trang cũng không nói ưu điểm chính: **với ε cố định, bảng của Q-learning vẫn về $q_*$**.
2. **Q-learning có "Bảo đảm: tối ưu" nhưng "Giới hạn: khi học thu không hơn".** Hai ô này trông như mâu thuẫn. Cần tách "bảng về $q_*$, chính sách tham lam tối ưu" với "hành vi ε-tham lam khi học".
3. **"trung bình mẫu" nằm sai cột.** Đây là bước học $1/N$, thuộc (2), không thuộc mục tiêu (3).
4. **Hiệu $[Y_t-Q]$ không có tên.** Khung quanh $A_{t+1}$ và $\max$ cũng không có chú thích.
5. **Không có cột hay chữ nào về theo/khác chính sách.** Bảng L06-4-12 có hàng này, nhưng L06-5-02 bỏ đi.
6. **Giới hạn của Sarsa "ε cố định: giá trị thăm dò" là cụm cụt.**

**Bảng đề xuất** (thay nội dung, giữ trang):
- Thêm ngoặc dưới (4) cho $[Y_t-Q]$ trong công thức hiển thị (không tính âm tiết).
- Chú giải: "(1) ước lượng cũ · (2) bước học; Monte Carlo dùng $1/N$ · (3) mục tiêu · (4) sai số: ô dịch một phần α về phía mục tiêu. Khung: chỗ hai mục tiêu một bước khác nhau."

| Phương pháp | Mục tiêu (3) | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| Monte Carlo | $G_t$ | cả lượt, theo chính sách | nếu bảng ổn định: ε-mềm tốt nhất | chờ hết lượt |
| Sarsa | $R_{t+1}+\gamma Q(S_{t+1},\boxed{A_{t+1}})$ | bộ năm, theo chính sách | ε theo GLIE: bảng và chính sách tối ưu | ε cố định: học giá trị của chính sách đang thăm dò |
| Q-learning | $R_{t+1}+\gamma\boxed{\max_{a'}}Q(S_{t+1},a')$ | bộ bốn, khác chính sách | độ phủ, cả khi ε cố định: bảng tối ưu | hành vi khi học thu không hơn Sarsa; mỗi cặp một ô |

- Giữ đúng 4 ký hiệu nội dòng: $G_t$, hai mục tiêu và $1/N$. Phần "bảng về $q_*$" viết bằng chữ ("bảng tối ưu") để không vượt trần ký hiệu.
- **Sarsa kỳ vọng:** có thể thêm vào chú giải (3) một cụm "tổng theo π: Sarsa kỳ vọng", nếu còn chỗ dưới trần 80.

### L06-5-03: kết quả chính và điều kiện hội tụ

1. **Lỗi nội dung:** "ε-mềm tốt nhất: **tham lam** theo giá trị của chính nó" phải là "**ε-tham lam** theo $q$ của chính nó" (khớp Nhận xét ở L06-3-09). Phải sửa trước hết.
2. **Hàng 1 thiếu giả thiết.** Hàng 1 thiếu "MDP hữu hạn, $\gamma<1$, ε < 1" của Mệnh đề L06-2-07. "π′ theo giá trị đúng" nên viết rõ "π′ ε-tham lam theo $q_\pi$ đúng".
3. **Cột "Giả thiết không được bỏ" chỉ ghi tên giả thiết.** "giả thiết nền", "Robbins–Monro theo cặp", "GLIE" không có nửa dòng diễn lại nào. Đúng ở trang này sinh viên cần thấy giả thiết bằng lời. Q-learning thiếu "kể cả ε cố định", có trên L06-4-09.
4. **Có thể vượt trần ký hiệu nội dòng.** Trang có 5 công thức nội dòng: $\varepsilon=0$, $\pi$, $\pi'$, $v_{\pi'}\ge v_\pi$, $Q_t\to q_*$. Cần kiểm bằng `deck_lint.py`.

**Đề xuất** (biến trang thành một lưới trực quan, không thêm trang):
- **Dòng trên:** "Cải thiện ε-tham lam (ε = 0: tham lam): π ε-mềm, π′ ε-tham lam theo $q_\pi$ đúng ⇒ $v_{\pi'}\ge v_\pi$, vì cực đại ≥ trung bình."
- **Lưới 2 × 3:** hai hàng là lịch thăm dò, ba cột là Monte Carlo, Sarsa, Q-learning. Ô màu xanh là về $q_*$, ô màu xám là chưa có định lý.

| Lịch thăm dò | Monte Carlo | Sarsa | Q-learning |
|---|---|---|---|
| ε cố định | ε-mềm tốt nhất, nếu bảng ổn định | ε-mềm tốt nhất, nếu bảng ổn định | về $q_*$; hành vi vẫn thăm dò |
| ε theo GLIE | chưa có định lý | về $q_*$ | về $q_*$ |

- **Chân lưới:** "Sarsa, Q-learning cần MDP hữu hạn, thưởng bị chặn, bước học Robbins–Monro theo cặp (tổng bước vô hạn, tổng bình phương hữu hạn). Q-learning cần độ phủ: mọi cặp được cập nhật vô hạn lần."
- **Lợi ích:** sinh viên nhìn một lần là thấy câu trả lời có điều kiện. Với ε cố định chỉ Q-learning tới $q_*$. Với GLIE thì Sarsa và Q-learning cùng tới $q_*$, còn Monte Carlo chưa có định lý.
- Nếu vượt trần 80, bỏ phần diễn lại Robbins–Monro trong ngoặc trước tiên.

### L06-5-04: trả lời câu hỏi trung tâm

1. Câu hỏi khớp nguyên văn với L06-1-11, câu trả lời định tính, không dùng số của ví dụ.
2. **Thiếu vế "phải thăm dò".** Câu hỏi là "tìm … thế nào", mà ý 1 chỉ nói học $Q$ rồi tham lam. Lý do cốt lõi của bài (tham lam bị kẹt, nên cần ε-tham lam, và cải thiện trong lớp ε-mềm không giảm giá trị) vắng mặt.
3. **Ý 4 "Cùng ε: khi học, Sarsa thu không ít hơn; tắt thăm dò, Q-learning không kém" thiếu điều kiện.** Thiếu "ε cố định" và "tại điểm dừng". Chữ "không kém" không nói kém ai. Trường hợp ε nhỏ (cùng chọn) và ε lớn (Sarsa chọn đường an toàn) không có.

**Đề xuất** (4 ý, khoảng 76 âm tiết kể cả câu hỏi; cần đếm lại):
- Học Q theo cặp, không cần p; giữ thăm dò bằng ε-tham lam, cải thiện không làm giảm giá trị.
- Tới $q_*$, cùng Robbins–Monro theo cặp: Sarsa cần ε giảm theo GLIE; Q-learning chỉ cần độ phủ.
- ε cố định, tại điểm dừng: hành vi Sarsa là ε-mềm tốt nhất, khi học thu không ít hơn; tắt thăm dò, Q-learning tối ưu.
- Monte Carlo với GLIE chưa có định lý.

Nếu vượt trần, bỏ ý cuối, vì đã có ở L06-5-01.

### L06-5-05: câu hỏi tự kiểm tra

Ba câu đều tốt và mỗi câu kiểm một giả thiết hay một phân biệt:
- Câu 1 kiểm GLIE so với ε cố định.
- Câu 2 kiểm giả thiết "giá trị đúng" so với ước lượng nhiễu.
- Câu 3 kiểm theo/khác chính sách trong tình huống mới (chuyển cũ).

Còn thiếu một câu vận dụng cho **so sánh có điều kiện Sarsa–Q-learning**, là kết quả định tính chính của mạch 4.

**Đề xuất câu 4** (định tính, không tính tay, không phải ví dụ thứ hai): "Lối đi sát vực, rơi xuống bị phạt nặng, ε cố định lớn: Sarsa và Q-learning học đường nào?"

Để giữ trần 80, rút gọn câu 1 thành "Sarsa, ε dương cố định, bước $1/N(s,a)$: bảng có chắc về $q_*$ không? Nếu ổn định, đó là $q$ của chính sách nào?" và câu 3 thành "Chuyển cũ do chính sách khác sinh: thuật toán nào dùng được mà không sửa mục tiêu?".

### L06-5-06, L06-5-07

Đạt. "Bài tiếp theo" chỉ là liên kết, không nêu tên bài sau, nên đúng luật.

---

## 4. Danh sách điểm trừ

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa (trong luật) |
|---|---|---|---|
| L06-5-03 | Cân bằng trực giác–chứng minh | "ε-mềm tốt nhất: tham lam theo giá trị của chính nó" sai, phải là ε-tham lam | sửa một chữ (mục 3) |
| L06-5-01, L06-5-04 | Trả lời câu hỏi trung tâm | so sánh hành vi thiếu "tại điểm dừng", trường hợp ε nhỏ/lớn; thiếu vế "phải thăm dò" | câu mới ở mục 3 |
| L06-5-02 | Bảng phương pháp và giới hạn | Bảo đảm thiếu "nếu bảng ổn định", Robbins–Monro; "thêm" mơ hồ; Q-learning không nói "cả khi ε cố định"; thiếu theo/khác chính sách; giới hạn Sarsa là cụm cụt | bảng đề xuất |
| L06-5-01 | Mạch dẫn dắt | nhãn giới hạn khác L06-1-04; mất tính chất "phải thăm dò" khỏi sơ đồ neo | thống nhất nhãn |
| L06-5-01 → L06-5-04 | Mạch dẫn dắt | cùng một bộ bảo đảm lặp bốn lần, L06-5-03 không đẩy câu hỏi thêm | mỗi trang một vai: chuỗi, bảng, lưới điều kiện, trả lời |
| L06-5-01 | Ý đồ của mạch | không có vòng điều khiển chung; khối Monte Carlo, Sarsa rỗng; vòng tròn ở Q-learning không nhãn | hình đề xuất |
| L06-5-02 | Liên kết ví dụ–toán | $[Y-Q]$ không có tên; khung không có chú thích; "trung bình mẫu" sai cột | ngoặc dưới (4), chú giải |
| L06-5-03 | Liên kết ví dụ–toán | giả thiết nền, GLIE, Robbins–Monro không được diễn lại; có thể có 5 ký hiệu nội dòng | lưới 2 × 3 với chân lưới bằng lời |
| L06-5-01, L06-5-03 | Cân bằng trực giác–chứng minh | so sánh hành vi không có lý do; hội tụ của Q-learning không có ý tưởng một dòng (toán tử co, L06-4-09) | "hành vi Q-learning cũng ε-mềm"; "mục tiêu lấy mẫu toán tử Bellman tối ưu" |
| L06-5-05 | Câu hỏi tự kiểm tra | chưa có câu kiểm so sánh có điều kiện Sarsa–Q-learning | câu 4 |
| L06-5-00 | Ý đồ của mạch | "ba mục tiêu" dễ nhầm; không có dòng về theo/khác chính sách | dòng khóa đề xuất |

---

## 5. Câu hỏi cho tác giả

1. **Sarsa kỳ vọng có tính là một phương pháp của bài không?** Nếu có, bảng L06-5-02 phải có một hàng nữa (hiện là mốc 7: "thiếu một phương pháp"). Trang đã sát trần 80, nên thêm hàng chỉ làm được nếu vượt trần. Đề nghị tác giả chốt: biến thể (một cụm trong chú giải) hay phương pháp (một hàng).
2. **Lưới điều kiện ở L06-5-03.** Nếu diễn lại cả GLIE lẫn Robbins–Monro bằng lời mà vượt trần 80, tác giả chọn bỏ phần nào, hay chấp nhận để sinh viên tự nhớ L06-2-16, L06-3-07?
3. **Số hiệu bài tập** (06.7, 06.10, …) ở L06-5-06 có được coi là mã sinh viên dùng, không phải "mã nội bộ" không?
4. **Cấu trúc mạch** (ngoài phạm vi chấm): NT-RL-14 ghi "một mạch cải tiến", còn bài này có hai mạch cải tiến (Sarsa, Q-learning). Tác giả xác nhận đây là ngoại lệ đã duyệt?

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao có chuỗi ba thuật toán qua các giới hạn, nhưng vòng điều khiển, lý do phải thăm dò và theo/khác chính sách phải lấy từ mạch trước (L06-5-01). |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: định tính, có điều kiện hội tụ, nhưng câu so sánh Sarsa–Q-learning thiếu "tại điểm dừng", thiếu trường hợp ε nhỏ/lớn, và thiếu vế thăm dò (L06-5-04). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự đúng, nhưng một bộ bảo đảm lặp bốn trang và nhãn giới hạn ở L06-5-01 lệch sơ đồ L06-1-04. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ cột và giới hạn mở cải tiến kế tiếp, nhưng cột Bảo đảm thiếu giả thiết, "thêm" dễ đọc sai, giới hạn Sarsa là cụm cụt (L06-5-02). |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức khung có chú giải (1)–(3), nhưng hiệu $[Y-Q]$, các khung, "trung bình mẫu" và tên giả thiết chưa có nghĩa trên trang (L06-5-02, L06-5-03). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: có lý do "cực đại ≥ trung bình" và "lợi tức từ nhiều chính sách", nhưng một kết quả chính phát biểu sai ("tham lam" thay "ε-tham lam", L06-5-03), và so sánh hành vi không có lý do. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một giả thiết, nhưng chưa có câu kiểm so sánh có điều kiện Sarsa–Q-learning (L06-5-05). |
