# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 06", Bài 06 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `4b3ca7c` cộng thay đổi chưa commit; 11 trang (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-10, L06-1-07, L06-1-08, L06-1-09, L06-1-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,38).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 06" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/1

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-10, L06-1-07, L06-1-08, L06-1-09, L06-1-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét mạch 1 (Mở đầu), Bài 06 "Điều khiển phi mô hình", bản sau chỉnh sửa

Tôi đã đọc 11 ảnh trong `trang/` theo thứ tự trình chiếu, cùng các tệp `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi đã tính lại mọi con số trên trang và tất cả đều đúng:
- $G_0=\tfrac74$; lợi tức lượt 1 là $(\tfrac74,-\tfrac12,-3,-10)$, lượt 2 là $(-\tfrac12,-3,-10)$.
- TD(0) với $\alpha=\tfrac12$ sau hai lượt cho $V(\mathrm M)=\tfrac{93}{128}$, $V(\mathrm N)=-\tfrac{117}{16}$.
- $Q_V(\mathrm M,\cdot)\approx1{,}36;\ 0{,}35$; khi $p=1$ thì $Q_V(\mathrm M,\mathrm{nh})\approx2{,}36$.
- $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$ và $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$.

Cả bài vẫn có 72 trang (11 + 22 + 13 + 18 + 8), tức đang ở trần. Vì vậy mọi đề xuất dưới đây chỉ sửa trên trang có sẵn.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| Chuyển trang ứng dụng lên ngay sau ví dụ (1-10 đứng sau 1-06) | **Đã làm, tốt** | Thứ tự bây giờ đúng NT-RL-14: bài toán → ví dụ → ứng dụng → mầm tính chất. |
| Thêm cột "Nguồn" ở 1-10 | **Đã làm, tốt** | Reddy 2016, Ipek 2008, Mnih 2015, Gymnasium. |
| Câu đầu 1-10 nói vì sao các hệ không có $p$ | **Đã làm, tốt** | Câu này giữ đúng như đề xuất. |
| Ghi rõ "2 187" ở 1-10 | **Đã làm** | Bây giờ ghi "2 187 trạng thái, 4 hành động". |
| Đổi cột "Lưu giá trị" thành "Trạng thái · hành động · thưởng"; giải thích DQN | **Chưa làm** | Các cụm "mã hóa ô xếp", "mạng nơ-ron", "Sarsa một bước", "DQN" vẫn chưa được giải thích. |
| 1-04: thêm "ε cố định" vào nhãn giới hạn Sarsa → Q-learning | **Làm một phần** | Đã có điều kiện "ε cố định", và 5-01 đã đồng bộ. Cụm "học giá trị thăm dò" vẫn cụt, thiếu chủ ngữ. |
| 1-04: xếp danh sách năm mạch thành một cột | **Chưa làm** | Mục 4 vẫn gãy dòng. |
| 1-09: bỏ câu "Ô theo cặp cần ghi lợi tức" | **Đã làm, tốt** | |
| 1-09: viết kết luận về thăm dò | **Đã làm, tốt** | "Kết luận: cần thử cả hành động chưa chọn." Lý do đã do hình mang ("nhanh: không thử", ô nhanh mờ bằng 0). |
| 1-09: đổi "Q(Mát, ·)" thành "ô (Mát, ·)"; sắp lại lượt bấm | **Đã làm, tốt** | |
| 1-07: đưa thông tin của bảng vào hình bằng lớp | **Đã làm, nhưng giữ cả bảng** | Hình có hai lớp (½, ½ rồi 1, 0), nhãn "chọn" chuyển nhánh. Bảng "$p(\mathrm M\mid\mathrm M,\mathrm{nh})$ / Chọn" bây giờ lặp lại hình và tốn chữ. |
| 1-07: kết luận đủ nghĩa | **Làm một phần** | "…thiếu $p$, cần số cho mỗi cặp": cụm "cặp" chưa nói là cặp gì. |
| 1-07: thêm câu "$V$ còn thô" để gỡ mâu thuẫn với $\pi_1$ | **Chưa làm** | Mâu thuẫn vẫn còn, xem mục Góp ý. |
| 1-07: ghi nguồn của $V$ kèm $\alpha=\tfrac12$ | **Chưa làm, và thụt lùi** | Bản trước có $\alpha=\tfrac12$, bản này bỏ mất. Không còn cách tính lại $\tfrac{93}{128}$. |
| 1-02: gọi $p$ là "hàm động lực", $Y$ là "mục tiêu", $\alpha$ là "bước học" | **Đã làm** | Tên của $Y$ và $\alpha$ nằm ở dòng "Ký hiệu:". Tuy vậy dòng này đẩy số ký hiệu nội dòng lên 6, quá trần 4. |
| 1-02: hình "đánh giá ✓ không cần $p$ / cải thiện ✗ cần $p$" | **Chưa làm** | Một phần ý đã nằm ở hình phi ví dụ của 1-05. |
| 1-05: sửa dòng Đầu ra | **Đã làm, tốt** | "một chính sách có giá trị gần $v_*$". |
| 1-05: thêm phi ví dụ bằng hình | **Đã làm, theo cách khác và tốt hơn đề xuất** | Phi ví dụ là "dự đoán (Bài 05)", có chân hình "cả hai: không có $p$". Hình này còn mang luôn giới hạn thứ nhất của Bài 05: chỉ đánh giá một chính sách cố định. |
| 1-03: tên mới và quan hệ tổng quát–riêng | **Chưa làm** | Trang giữ nguyên chữ cũ. |
| 1-06: bỏ khung vuông, rút nhãn chú thích, sửa câu Lưu ý | **Đã làm** | Câu Lưu ý bây giờ dùng $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$ nhưng không nói thứ tự (chậm; nhanh). |
| 1-06: nhãn "tác tử không thấy cạnh" | **Chưa làm** | Đây chỉ là chuyện nhỏ. |
| 1-08: nói rõ ô ghi gì | **Làm một phần** | Có "chọn ô thưởng trung bình lớn nhất". Chưa có "của cặp", chưa có "ở Mát". |

**Tóm lại:** các điểm trừ nặng của lần trước (thứ tự ứng dụng, nguồn, câu lạc mạch ở 1-09, điều kiện "ε cố định") đã được sửa. Còn ba nhóm:
- 1-03 chưa động tới;
- 1-07 vẫn còn mâu thuẫn với $\pi_1$ và mất $\alpha$;
- 1-02 vượt trần ký hiệu nội dòng.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 05 cho em đánh giá một chính sách **cố định** từ các lượt chơi mà không cần hàm động lực $p$ (1-02; hình phi ví dụ ở 1-05). Muốn đổi sang chính sách tốt hơn bằng cách chọn tham lam theo bảng $V$ thì lại phải tính một tổng có $p$ (1-02), và ở xe đua, đổi $p$ thì đổi luôn hành động được chọn (1-07). Bài toán của bài này là tìm một chính sách có giá trị gần $v_*$ chỉ từ các lượt tác tử tự sinh, không có $p$ (1-05). Mạch đi theo đường sau:
- 1-02 nhắc lại → 1-05 đặt bài toán → 1-06 ví dụ xe đua bị che $p$ → 1-10 ứng dụng có nguồn;
- 1-07 trở ngại thứ nhất: bảng $V$ không chọn được hành động khi thiếu $p$, nên cần số cho từng cặp;
- 1-08/1-09 trở ngại thứ hai: có số theo cặp mà chỉ chọn tham lam thì kẹt ở "luôn chậm";
- 1-11 câu hỏi trung tâm.

### 2. Các phương pháp xuất hiện

**(a) Đánh giá chính sách bằng Monte Carlo hoặc TD(0)** (nhắc lại, 1-02)
- *Ý tưởng:* dịch ước lượng giá trị của trạng thái một phần về phía một con số đích quan sát được.
- *Các bước:* chạy lượt theo chính sách đang có. Ở trạng thái vừa ghé, lấy mục tiêu: với Monte Carlo là tổng thưởng chiết khấu tới hết lượt; với TD(0) là thưởng một bước cộng giá trị hiện có của trạng thái kế, nhân hệ số chiết khấu. Rồi cộng vào ước lượng cũ một phần (bước học) của độ lệch.
- *Vì sao hợp bài toán:* không dùng $p$.
- *Giới hạn:* chính sách cố định, chỉ đo chứ không đổi chính sách (hình phi ví dụ 1-05).
- Kể được từ trang.

**(b) Cải thiện tham lam theo bảng $V$** (1-02, minh họa 1-07)
- *Ý tưởng:* mỗi hành động được chấm bằng thưởng của nó cộng giá trị trung bình của nơi đến; chọn hành động có điểm lớn nhất.
- *Vì sao không dùng được:* "trung bình nơi đến" lấy theo $p$. Ở 1-07, cùng bảng $V$, khi $p(\mathrm M\mid\mathrm M,\mathrm{nh})=\tfrac12$ thì chọn chậm, khi bằng 1 thì chọn nhanh.
- *Khác (a):* (a) chỉ đo, còn (b) đổi chính sách nhưng cần mô hình.
- Hai chỗ em không kể trọn được:
  - Hai con số $\tfrac{93}{128}$, $-\tfrac{117}{16}$ trên lá: trang chỉ ghi "TD(0) sau hai lượt", không có $\alpha$ nên em không tính lại được. **Không rút ra được từ trang chiếu (L06-1-07).**
  - Với $p$ **thật**, tham lam theo $V$ chọn **chậm**, trong khi 1-06 nói $\pi_*=\pi_1$ lái **nhanh** ở Mát. Trang không nói vì sao ("$V$ mới học hai lượt, chưa phải $v_*$"). Em dễ hiểu nhầm rằng cải thiện tham lam cho kết quả sai ngay cả khi biết mô hình. **Không rút ra được từ trang chiếu (L06-1-07).**

**(c) Chọn tham lam theo ô thưởng trung bình của từng cặp** (1-08, 1-09)
- *Ý tưởng:* mỗi cặp (trạng thái, hành động) giữ một ô, luôn chọn ô lớn nhất.
- *Các bước:* hai ô ở Mát bằng 0; lần đầu đồng hạng rút được chậm, nhận +1, ô chậm thành 1. Từ đó ô chậm luôn lớn hơn, nhánh nhanh không bao giờ được thử, ô nhanh mãi bằng 0. Xe kẹt ở "luôn chậm", giá trị $2<\tfrac72$.
- *Vì sao nêu:* nó vá được trở ngại của (b), vì số gắn với hành động nên không cần $p$. Nhưng nó cho thấy phải thử cả hành động chưa chọn.
- *Khác (b):* không cần $p$, nhưng thiếu thăm dò.
- Kể được. Riêng mối nối "1-07 kết luận cần số cho mỗi cặp → 1-08 dùng đúng một bảng số theo cặp" chỉ hiểu ngầm qua bảng; không có câu nào trên trang nói ra.

**(d) Điều khiển Monte Carlo với ε-tham lam, Sarsa, Q-learning** (chỉ có tên ở 1-03, 1-04, 1-10)
- Nhờ hình 1-04 em biết thứ tự và giới hạn mở ra từng khối: tham lam bị kẹt → Monte Carlo; chờ hết lượt → Sarsa; ε cố định → Q-learning.
- Chữ "mục tiêu" ở "mục tiêu một bước", "mục tiêu cực đại" bây giờ có điểm tựa, vì 1-02 gọi $Y$ là mục tiêu.
- Em vẫn không biết nghĩa của "ε-tham lam", "lớp ε-mềm", "học theo / khác chính sách" (1-03); "học giá trị thăm dò" (1-04); "mã hóa ô xếp", "DQN", "Sarsa một bước" (1-10). **Không rút ra được từ trang chiếu (L06-1-03, L06-1-04, L06-1-10).**

### 3. Các công thức chính

- **$V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (1-02)
  - $V(s)$ là ước lượng cũ; $Y$ là mục tiêu; $Y-V(s)$ là độ lệch; $\alpha$ là bước học, tức phần độ lệch được cộng vào.
  - $Y=G_t$ là lợi tức tới hết lượt; $Y=R_{t+1}+\gamma V(S_{t+1})$ là thưởng một bước cộng giá trị đã chiết khấu của trạng thái kế.
  - Kể được. Trong mạch không có dòng thay số nào cho công thức này: hai lá $\tfrac{93}{128}$, $-\tfrac{117}{16}$ ở 1-07 là kết quả của nó, nhưng thiếu $\alpha$ (L06-1-07).
- **$Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$ và $\pi'(s)\in\arg\max_a$** (1-02, thay số ở 1-07)
  - $r$ là thưởng của hành động (1 cho chậm, 2 cho nhanh); $\gamma=\tfrac12$ làm nhẹ tương lai.
  - Tổng có $p$ là giá trị trung bình của nơi đến; đây chính là chỗ cần mô hình. $\arg\max$ chọn hành động.
  - Dòng thay số ở 1-07 đủ từng số hạng. Chỉ có việc đổi từ $Q_V$ sang $Q_{v_\pi}$ ở dòng thứ hai của 1-02 là không được giải thích.
- **$G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$** (1-06)
  - Mỗi thưởng nhân $\gamma^k$ theo độ trễ; cột lợi tức ghi $G_t$ tại từng bước.
  - Kể được.
- **$q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$** (1-06)
  - Trang không nói thứ tự là (chậm; nhanh). Em phải đoán theo bảng của 1-08.
  - $\tfrac72$ ở 1-09 được gọi là $v_*(\mathrm M)$ mà không có dòng nối "$v_*=\max_a q_*$". **Phải đoán (L06-1-06, L06-1-09).**
- **$v_{\pi_{\mathrm{ch}}}(\mathrm M)=1+\tfrac12+\tfrac14+\dots=2<\tfrac72$** (1-09)
  - Đây là giá trị của "luôn chậm": +1 mãi, chiết khấu dần. Hiệu với $v_*(\mathrm M)$ là cái giá của việc kẹt.
  - Kể được.

**Những chỗ cần sửa trước:**
- 1-07: mất $\alpha$; mâu thuẫn "$p$ thật chọn chậm" với $\pi_1$.
- 1-03: tên mới chưa giải thích; quan hệ tổng quát–riêng.
- 1-06: thứ tự trong $q_*(\mathrm M,\cdot)$, và nối $\tfrac72$ với $v_*(\mathrm M)$.
- 1-10: các tên chưa giải thích.

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | 1-05 | Đủ giả thiết, đầu vào, đầu ra; có phi ví dụ bằng hình. |
| 2. Ví dụ | 1-06 (xe đua, $\gamma=\tfrac12$, hai lượt) | Đúng ví dụ chung. Trang chưa nói hai lượt này là hai lượt của Bài 05. |
| 3. Ứng dụng có nguồn | 1-10 | **Đã đúng chỗ và có nguồn.** Cột "Lưu giá trị" lệch khỏi phạm vi dạng bảng của bài. |
| 4. Tính chất | Mầm ở 1-07, 1-09; chính thức ở 2-01–2-09 | Đủ ba tính chất: cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm. 2-02 và 2-03 nói lại kết luận của 1-07, 1-09 với cùng số liệu (xem Câu hỏi cho tác giả). |
| 5. Ý tưởng + một cập nhật tính tay | 2-10, 2-11 | Đúng. |
| 6. "Thuật toán." | 2-12 | Có hàm con có tên. |
| 7. Chạy tay hiện dần | 2-13, 2-14 | Đứng ngay sau listing. |
| 8. Cài đặt | 2-15 | Không có mã. |
| 9. Đánh giá | 2-16–2-19 | Có điểm dừng với ε cố định; GLIE; Monte Carlo dưới GLIE ghi "không nêu định lý"; chệch, phương sai, chi phí. |
| 10. Cải tiến | Mạch 3 (giới hạn: lượt dài $4/\varepsilon=8$), mạch 4 (giới hạn: $\tfrac{33}{17}>\tfrac{30}{17}$) | Vòng rút gọn đủ. Điều kiện hội tụ của Sarsa và Q-learning đúng như yêu cầu. Bài không khẳng định Q-learning hơn Sarsa khi không kèm điều kiện (4-10, 5-04). |
| Bài tập | 2-21, 3-12, 4-14; bài tập tổng hợp 4-15–4-17 có lời giải ở cuối mạch 4 | Đúng chỗ. |

Phần của mạch 1 không còn lệch trình tự NT-RL-14. Chỉ còn một chỗ lệch nhỏ so với khung khái niệm của tác giả (định nghĩa → ví dụ → phi ví dụ): ở 1-05, phi ví dụ đứng trước ví dụ cụ thể ở 1-06. Lý do là hai khung trình tự trái nhau, nên tôi không trừ điểm.

---

## Kiểm yêu cầu chung (phạm vi mạch 1)

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | Đạt (1-01). |
| Giới hạn Bài 05 để lại | Đạt: "chính sách cố định" ở hình phi ví dụ 1-05; "cải thiện cần $p$" ở 1-02 và 1-07. |
| Khung khái niệm cho "điều khiển phi mô hình" | Có đủ định nghĩa, phi ví dụ (1-05), ví dụ (1-06), liên hệ thực tế (1-10), tính chất (1-07, 1-09). Hình phi ví dụ tô vàng **hai** chỗ khác nhau ("cố định" và "bảng $V\approx v_\pi$"), nên chưa thấy rõ là vi phạm đúng một thuộc tính. |
| Quan hệ tổng quát–riêng | **Chưa đạt ở 1-03.** Mục 4 "Phân biệt học theo chính sách và học khác chính sách" đặt hai khái niệm như hai loại rời nhau. Mục 2 chưa nói tham lam là ε-tham lam với $\varepsilon=0$. |
| Câu đủ nghĩa, không cụm cụt | Còn ở 1-03 "bảng giá trị trạng thái chưa đủ"; 1-04 "học giá trị thăm dò"; 1-07 "cần số cho mỗi cặp". |
| Tên giải thích ở lần dùng đầu | Còn ε-tham lam, ε-mềm, học theo/khác chính sách (1-03); DQN, "mã hóa ô xếp", "Sarsa một bước" (1-10). |
| Không mã nội bộ, huy hiệu số | Đạt. Bộ đếm "1 . 4" là của trình chiếu (xem Câu hỏi cho tác giả). |
| Ranh giới Bài 02–05 | Đạt: chỉ nhắc lại, không định nghĩa lại. |
| Q-learning không được nói là hơn Sarsa khi không kèm điều kiện | Đạt: 1-04 đã có "ε cố định". |
| Mật độ | **1-02 có 6 ký hiệu nội dòng** ($p$, $V$, $Y$, $\alpha$, $m(s)$, $v_*$), quá trần 4. 1-05 ≈ 41 âm tiết, sát hoặc vượt trần 40. 1-10 ≈ 40, sát trần. Các trang khác dưới trần. |

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: chỗ có thể làm hiểu sai

**L06-1-07: lấy lại $\alpha$, gỡ mâu thuẫn với $\pi_1$, bỏ bảng trùng hình** (Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh)
- **Bỏ bảng** "$p(\mathrm M\mid\mathrm M,\mathrm{nh})$ | Chọn". Hai lớp của hình đã mang đúng thông tin này (½, ½ → chậm; 1, 0 → nhanh). Việc bỏ bảng trả lại khoảng 8 âm tiết và 1 ký hiệu nội dòng.
- Gắn nhãn cho từng dòng $Q_V$ ngay trong công thức hiển thị (phần này không tính âm tiết):
  - cuối dòng thứ hai: $\ (p=\tfrac12,\ \text{thật})$;
  - cuối dòng thứ ba: $\ (p=1,\ \text{môi trường khác})$.
- Sửa câu nhắc lại thành: **"Nhắc lại: lá ghi $V$ của TD(0), $\alpha=\tfrac12$, sau hai lượt ở trang ví dụ."** Câu này lấy lại đường tính của $\tfrac{93}{128}$.
- Gỡ mâu thuẫn bằng một nhãn hình ≤ 5 âm tiết, đặt cạnh thẻ "chọn" của lớp 1: **"chậm: khác $\pi_1$"**. Thêm vào câu Kết luận: **"$V$ mới học hai lượt, chưa phải $v_*$."**
- Kết luận đủ nghĩa: **"Kết luận: cùng bảng $V$, đổi $p$ thì đổi hành động được chọn; thiếu mô hình, cần một số cho mỗi cặp trạng thái–hành động."**
- Tiêu đề nên nói đúng điều trang chứng minh: **"Ví dụ: thiếu $p$, bảng $V$ không chọn được hành động"**. Với $p$ thật, bảng $V$ vẫn chọn được.
- Ước lượng sau khi sửa: khoảng 36 âm tiết, 4 ký hiệu nội dòng ($V$, $\alpha$, $V$, $p$).

**L06-1-03: tên mới và quan hệ tổng quát–riêng** (trang Mục tiêu, trần 80, hiện khoảng 54 âm tiết)
- Mục 1: **"Giải thích vì sao thiếu $p$ thì bảng giá trị trạng thái không chọn được hành động."**
- Mục 2: **"Tính phân phối ε-tham lam (ε-greedy; tham lam là trường hợp ε = 0), kiểm lớp ε-mềm (mọi hành động giữ một xác suất sàn)."**
- Mục 3: **"Chạy tay điều khiển Monte Carlo, Sarsa và Q-learning."** Chữ "điều khiển" tách khỏi Monte Carlo dự đoán của Bài 05.
- Mục 4: **"Xem học theo chính sách (on-policy) là trường hợp riêng của học khác chính sách (off-policy): chính sách sinh dữ liệu trùng chính sách được học."**

### Ưu tiên 2: gọi đúng tên, nối số liệu

**L06-1-06: thứ tự của $q_*$ và nguồn của hai lượt** (Liên kết ví dụ–toán)
- Viết thành một công thức nội dòng: $q_*(\mathrm M,\mathrm{ch})=\tfrac{11}4,\ q_*(\mathrm M,\mathrm{nh})=\tfrac72=v_*(\mathrm M)$. Công thức này vẫn chỉ tính 1 ký hiệu, cho thấy thứ tự, và nối thẳng tới số $\tfrac72$ ở 1-09.
- Sửa dòng đầu: **"Hai lượt của Bài 05, từ Mát, $\gamma=\tfrac12$; ch là chậm, nh là nhanh."** Như vậy cụm "TD(0) sau hai lượt" ở 1-07 có điểm tựa.

**L06-1-02: hạ số ký hiệu nội dòng xuống 4** (Mật độ; luật cố định)
- Bỏ $p$ khỏi câu nhắc lại thứ nhất: "Nhắc lại: đánh giá chính sách không cần hàm động lực:".
- Câu nhắc lại thứ hai đổi thành: "Nhắc lại: cải thiện tham lam lại cần hàm động lực $p$:". Bỏ chữ "theo $V$", vì $V$ đã có trong công thức.
- Chuyển "số hành động $m(s)$" sang 2-04, nơi $m(s)$ được dùng lần đầu. Đây là thay đổi ngoài mạch, chỉ ghi lại để đồng bộ.
- Kết quả: còn 4 ký hiệu ($p$, $Y$, $\alpha$, $v_*$), khoảng 36 âm tiết.
- Ở dòng thứ hai của công thức, viết $\pi'(s)\in\arg\max_a Q_V(s,a)$, rồi thêm "khi $V=v_\pi$: $v_{\pi'}\ge v_\pi$". Cách viết này tránh bước nhảy $Q_V\to Q_{v_\pi}$, và nằm trong công thức hiển thị nên không tính.

**L06-1-10: thay cột "Lưu giá trị" bằng cột ánh xạ vào bài toán** (Trực quan hóa; tên giải thích ở lần đầu)
- Cột "Lưu giá trị" nói về xấp xỉ hàm (mã hóa ô xếp, mạng nơ-ron), không thuộc phạm vi dạng bảng của bài, và các tên trong đó chưa được giải thích.
- Thay bằng cột **"Trạng thái · hành động · thưởng"**. Mỗi ô ≤ 5 âm tiết để không vượt trần:
  - Tàu lượn: "gió · nghiêng · lên cao";
  - Bộ nhớ DRAM: "hàng đợi · lệnh · đọc ghi";
  - DQN (mạng Q sâu), Atari: "khung hình · nút · điểm";
  - Lunar Lander: "tọa độ · lệnh · hạ cánh".
- Rút tên hệ ("Tàu lượn", "Bộ nhớ DRAM") và bỏ "một bước" sau Sarsa, để bù chỗ cho cột mới.
- Lợi ích: sinh viên thấy mỗi hệ khớp với đầu vào của định nghĩa ở 1-05, gồm lượt tự sinh và không có $p$.

**L06-1-05: chú thích cho hình phải; phi ví dụ vi phạm đúng một thuộc tính** (Trực quan hóa; khung khái niệm)
- Hình phải (Mát: chậm "đã chọn", nhanh "?") chưa có tiêu đề trên mặt trang. Thêm nhãn **"chỉ thấy nhánh đã chọn"** (5 âm tiết, không tính). Đây là tính chất dẫn tới thăm dò ở 1-09.
- Ở khung phi ví dụ, chỉ tô vàng ô đầu ra "bảng $V\approx v_\pi$" và bỏ tô ở "cố định". Hoặc đổi tiêu đề khung thành "phi ví dụ: đầu ra không là chính sách". Như vậy phi ví dụ khác đúng một thuộc tính.

### Ưu tiên 3: tinh chỉnh

**L06-1-04**
- Đổi nhãn thành **"ε cố định: Sarsa học giá trị của chính sách còn thăm dò"**. Trang Nội dung có trần 80, nên nhãn dài vẫn vừa.
- Ô giới hạn đầu tiên nên là **"cần giá trị từng cặp; tham lam bị kẹt"**, đúng hai trở ngại của 1-07 và 1-09. Sau đó đồng bộ với 5-01, nơi hiện ghi "cần giá trị từng cặp" (không cùng nhãn với 1-04).
- Xếp danh sách năm mạch thành một cột.

**L06-1-08**
- Đổi tiêu đề thành **"Câu hỏi: chọn tham lam theo số của từng cặp"** (tiêu đề không tính âm tiết). Tiêu đề này nối thẳng với kết luận của 1-07.
- Câu hỏi: **"Câu hỏi: mỗi ô ghi thưởng trung bình của cặp; chọn ô lớn nhất, lần đầu đồng hạng rút được chậm. Khi nào lái nhanh ở Mát?"** Cụm "đồng hạng chọn đều" thừa, vì đồng hạng chỉ xảy ra một lần ở lần đầu; bỏ nó thì số âm tiết giữ khoảng 38.

**L06-1-09:** trang đã tốt. Nếu 1-06 đã ghi "$=v_*(\mathrm M)$" thì số $\tfrac72$ ở đây có nguồn, không cần sửa thêm.

---

## Câu hỏi cho tác giả

1. **Mạch 1 có nên chứa mầm tính chất không?** Luật nói mạch 1 là khung mở đầu, còn tính chất thuộc mạch "tính chất + thuật toán chính". Hiện 1-07 và 1-09 đóng vai minh họa giới hạn của Bài 05 và làm "Câu hỏi:" của mạch. Nhưng 2-02 và 2-03 lại nói lại cùng kết luận với cùng số ($\tfrac{93}{128}$; "chậm, ô bằng 1"). Nếu giữ 1-07, 1-09 thì 2-02, 2-03 có thể dẫn ngược về đó thay vì lặp. Tôi không trừ điểm.
2. **Hai khung trình tự trái nhau.** Khung khái niệm đặt ví dụ trước phi ví dụ và liên hệ thực tế ở cuối; NT-RL-14 đặt ứng dụng trước tính chất. Bản hiện tại theo NT-RL-14 và đặt phi ví dụ ngay ở trang định nghĩa. Xin tác giả xác nhận cách này. Tôi không trừ điểm.
3. **Trang Mục tiêu và Nội dung có phải giải thích tên ở lần dùng đầu không?** Hai trang này chỉ là trang xem trước, mỗi mục một dòng. Đề xuất ở 1-03 giả định là có.
4. **Mạch mở đầu có cần trang tiêu đề với dòng khóa không?** Thêm trang thì vượt trần 72. Tôi không trừ điểm.
5. **Bộ đếm "1 . 4" ở góc dưới phải** do trình chiếu sinh ra. Nó có thuộc loại "huy hiệu số" phải bỏ không? Tôi không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: giới hạn của Bài 05 (1-02, phi ví dụ 1-05), bài toán (1-05) và hai trở ngại (1-07, 1-09) kể lại được từ trang. Còn mâu thuẫn "$p$ thật chọn chậm" với $\pi_1$ ở 1-07 chưa được gỡ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả bài toán và lý do mỗi trở ngại rõ, có hình và số. Các tên của thuật toán phía sau (ε-tham lam, ε-mềm, học theo/khác chính sách) xuất hiện ở 1-03 và 1-04 mà không được giải thích. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đã đúng NT-RL-14 (ứng dụng 1-10 sau ví dụ 1-06). Còn bước 1-07 → 1-08 không nói ra rằng bảng "số cho mỗi cặp" là cái vừa được đòi, và 1-03 vẫn trình bày hai khái niệm như hai loại rời nhau. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình phi ví dụ 1-05, hình hai lớp 1-07 và hình ba lớp 1-09 mang ý chính. Hình phải của 1-05 chưa có chú thích, 1-10 chưa vẽ cách mỗi hệ khớp với bài toán, và 1-02 vẫn chỉ có chữ và công thức. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $Q_V$, $G_0$, $v_{\pi_{\mathrm{ch}}}$ đều có dòng thay số, và $Y$, $\alpha$ đã có tên. Nhưng $\tfrac{93}{128}$ mất đường tính vì thiếu $\alpha$, còn thứ tự trong $q_*(\mathrm M,\cdot)$ và nguồn của $v_*(\mathrm M)=\tfrac72$ phải đoán. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: hai kết luận chính đều có hình và dòng tính ($Q_V$ theo hai giá trị $p$; $2<\tfrac72$), và câu thiếu lý do ở 1-09 đã bỏ. Chỉ còn 1-07 không giải thích vì sao với mô hình thật bảng $V$ vẫn chọn sai so với $\pi_1$. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: 1-04 nối mỗi giới hạn với khối sau và đã kèm "ε cố định". Ô giới hạn đầu chỉ nêu "tham lam bị kẹt", thiếu "cần giá trị từng cặp" của 1-07, và lệch với nhãn tương ứng ở 5-01. |
