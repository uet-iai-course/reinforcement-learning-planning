# Nhận xét của Codex: mạch 1 "Học tăng cường và lập kế hoạch · Bài 06", Bài 06 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `e62db46`; 11 trang (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-10, L06-1-07, L06-1-08, L06-1-09, L06-1-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,25).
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
# Nhận xét sau chỉnh sửa — Bài 06, mạch 1 · Điều khiển phi mô hình

Tôi lấy 11 ảnh đính kèm làm chuẩn, đọc công thức và thứ tự hiện dần từ `mach.md`, đối chiếu với `nhan-xet-truoc.md` và 61 trang trong `cac-mach-khac.md`. [Bản trên website](https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-06-dieu-khien-phi-mo-hinh.html#/1) có cấu trúc và ví dụ khác bản đính kèm nên không dùng để chấm điểm.

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở Bài 05, em đã biết đánh giá một chính sách cố định từ những lượt tương tác, kể cả khi không biết môi trường chuyển trạng thái như thế nào. Bây giờ em muốn tìm chính sách tốt hơn, nhưng cách cải thiện tham lam dựa trên giá trị trạng thái lại cần biết xác suất chuyển (L06-1-02, L06-1-05).

Qua ví dụ xe đua, em thấy cần phân biệt kết quả của từng hành động ở cùng một trạng thái và phải thử cả hành động chưa từng chọn. Bài này sẽ tìm cách học chính sách từ những gì tác tử thực sự quan sát được (L06-1-06 đến L06-1-11).

### 1.2. Các phương pháp và thuật toán xuất hiện

#### Đánh giá chính sách bằng Monte Carlo — L06-1-02, L06-1-06

**Ý tưởng.** Dùng lợi tức thực sự nhận được trong một lượt để sửa ước lượng giá trị trạng thái.

Em thực hiện như sau:

1. Chơi theo chính sách đang có.
2. Ghi lại các phần thưởng cho đến khi lượt kết thúc.
3. Từ một trạng thái đã ghé, cộng các phần thưởng còn lại, giảm dần trọng số của những phần thưởng đến muộn.
4. Dịch giá trị đang lưu về phía kết quả vừa tính.

Cách này dùng được khi không biết xác suất chuyển vì em đã quan sát được cả lượt. Tuy nhiên, em mới biết chính sách đang dùng tốt đến đâu.

#### Đánh giá chính sách bằng TD(0) — L06-1-02

**Ý tưởng.** Sau một lần chuyển, dùng phần thưởng vừa nhận và giá trị đang lưu của nơi đến để sửa giá trị nơi xuất phát.

Em thực hiện một hành động, quan sát phần thưởng và trạng thái tiếp theo, lấy giá trị của trạng thái đó sau khi chiết khấu, cộng với phần thưởng vừa nhận rồi sửa ước lượng cũ.

Khác với Monte Carlo, em có thể cập nhật ngay khi vừa chuyển trạng thái. Em vẫn đang đánh giá một chính sách cho trước.

#### Cải thiện tham lam theo bảng giá trị trạng thái — L06-1-02, L06-1-07

**Ý tưởng.** Tính xem mỗi hành động đem lại bao nhiêu nếu tính cả phần thưởng trước mắt và giá trị của những nơi có thể đến.

Em xét lần lượt từng hành động, lấy trung bình giá trị các nơi đến theo xác suất chuyển, chiết khấu kết quả đó rồi cộng phần thưởng trước mắt. Em chọn hành động có tổng lớn nhất.

Cách này cho em một chính sách mới. Nếu bảng giá trị của chính sách cũ chính xác thì chính sách mới không kém chính sách cũ.

Vấn đề là em cần biết xác suất chuyển. Ở Mát, cùng một bảng giá trị, em chọn chậm khi xác suất thật được dùng, nhưng lại chọn nhanh nếu hành động nhanh luôn đưa xe về Mát.

#### Chọn tham lam theo thưởng trung bình của từng cặp — L06-1-08, L06-1-09

**Ý tưởng.** Ghi riêng kết quả của từng hành động rồi luôn chọn hành động có ô lớn nhất.

1. Ở Mát, cả hai ô ban đầu bằng không.
2. Hai ô bằng nhau nên em rút ngẫu nhiên và được hành động chậm.
3. Xe vẫn ở Mát, nhận một đơn vị thưởng. Ô chậm thành một.
4. Lần tiếp theo em lại chọn chậm vì ô chậm lớn hơn.
5. Điều này lặp mãi. Ô nhanh vẫn bằng không vì chưa bao giờ được thử.

Cách này cho phép chọn hành động mà không cần xác suất chuyển, nhưng em có thể mắc kẹt ở một chính sách kém hơn chính sách tối ưu.

Em hiểu tại sao cần thăm dò. Tuy nhiên, vì sao ô dùng để điều khiển về sau phải ghi lợi tức thay cho thưởng một bước **không rút ra được từ trang chiếu (L06-1-07, L06-1-08)**.

#### Điều khiển Monte Carlo với chính sách ε-tham lam — L06-1-03, L06-1-04

Em biết phương pháp này sẽ học giá trị hành động và giải quyết tình trạng tham lam bị kẹt. Em cũng biết nó phải đợi hết lượt.

Cách chọn hành động với ε, cách tính giá trị từng cặp, cách đổi chính sách sau một lượt và quan hệ giữa tham lam với ε-tham lam **không rút ra được từ trang chiếu (L06-1-03, L06-1-04)**.

#### Sarsa — L06-1-03, L06-1-04, L06-1-10

Em biết Sarsa cập nhật sau mỗi lần chuyển, nhờ đó khắc phục việc phải chờ hết lượt của Monte Carlo.

Sarsa dùng thông tin nào của hành động kế tiếp, tên Sarsa có nghĩa gì và tại sao nó học giá trị của chính sách đang thăm dò **không rút ra được từ trang chiếu (L06-1-04)**.

#### Q-learning — L06-1-03, L06-1-04, L06-1-10

Em biết chính sách sinh dữ liệu và chính sách được học có thể đóng hai vai khác nhau. Q-learning dùng mục tiêu cực đại.

Cực đại của những số nào, việc lấy cực đại thay đổi cách học ra sao, vì sao có thể học một chính sách trong khi thực hiện chính sách khác **không rút ra được từ trang chiếu (L06-1-04)**.

#### DQN — L06-1-10

Em hiểu đây là cách dùng mạng nơ-ron với Q-learning cho trò chơi Atari. Hệ thống nhận khung hình, chọn lệnh và nhận điểm.

Mạng nơ-ron thay phần nào của cách học bằng bảng **không rút ra được từ trang chiếu (L06-1-10)**.

### 1.3. Các công thức chính

#### Khung cập nhật giá trị — L06-1-02

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

- \(V(s)\) là giá trị em đang ước lượng cho trạng thái đang xét.
- \(Y\) là mục tiêu mới lấy từ dữ liệu.
- \(Y-V(s)\) cho biết ước lượng hiện tại lệch bao nhiêu và cần tăng hay giảm.
- \(\alpha\) quyết định em sửa bao nhiêu phần của độ lệch đó.
- Kết quả được ghi trở lại ô của trạng thái vừa xét.

Với Monte Carlo, \(Y=G_t\) là lợi tức từ thời điểm đang xét đến hết lượt. Với TD(0), \(Y=R_{t+1}+\gamma V(S_{t+1})\) gồm thưởng vừa nhận và giá trị chiết khấu của nơi đến.

Ở chuyển đầu tiên của lượt 1:

\[
V(\mathrm M)\leftarrow
0+\tfrac12[2+\tfrac12\cdot0-0]=1.
\]

Em bắt đầu với giá trị bằng không, nhận thưởng hai, nơi đến cũng đang có giá trị bằng không. Em sửa một nửa sai lệch nên ô Mát thành một.

Hai số \(\tfrac12\) có vai trò khác nhau. Số ngoài ngoặc là bước học, số trong ngoặc là hệ số chiết khấu. Màu của công thức giúp em phân biệt.

#### Cải thiện tham lam — L06-1-02

\[
Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s').
\]

- \(s,a\) là trạng thái đang đứng và hành động đang cân nhắc.
- \(r(s,a)\) là thưởng một bước kỳ vọng.
- \(s'\) là một nơi có thể đến.
- \(p(s'\mid s,a)\) là xác suất đến nơi đó.
- \(V(s')\) là giá trị đang gán cho nơi đến.
- Tổng có trọng số cho em giá trị trung bình của phần tiếp theo.
- Em chiết khấu phần này, cộng thưởng trước mắt rồi so sánh các hành động.

\[
\pi'(s)\in\arg\max_a Q_V(s,a),\qquad
V=v_\pi\Rightarrow v_{\pi'}\ge v_\pi.
\]

Em chọn một hành động đạt điểm cao nhất. Nếu bảng ban đầu đúng bằng giá trị của chính sách cũ thì chính sách mới không làm giảm giá trị.

Điều kiện về độ chính xác của bảng đã được viết rõ ở bản này.

#### Lợi tức của xe đua — L06-1-06

\[
G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+
\tfrac18\cdot(-10)=\tfrac74.
\]

Em đọc bốn phần thưởng theo đúng thứ tự các mũi tên của lượt 1. Phần thưởng đầu được tính nguyên, mỗi phần thưởng tiếp theo có trọng số bằng một nửa trọng số trước đó.

Nếu bắt đầu tính từ những vị trí muộn hơn, em thu được các lợi tức còn lại trong bảng. Em có thể làm tương tự cho lượt 2.

Trang cũng cho biết chính sách tối ưu lái nhanh ở Mát, lái chậm ở Nóng, đạt giá trị \(\tfrac72\) khi xuất phát ở Mát. Em sử dụng con số này để đối chiếu. Cách tự tính \(\tfrac72\) khi các xác suất đều đang bị che **không rút ra được từ trang chiếu (L06-1-06)**.

#### Cùng bảng giá trị, hai cách chọn — L06-1-07

Em có hai giá trị sau khi học bằng TD(0):

\[
V(\mathrm M)=\tfrac{93}{128},\qquad
V(\mathrm N)=-\tfrac{117}{16}.
\]

Đi chậm được một đơn vị thưởng và quay lại Mát, nên điểm xấp xỉ \(1{,}36\).

Đi nhanh được hai đơn vị thưởng. Trong môi trường thật, xe có cơ hội bằng nhau ở lại Mát hoặc sang Nóng. Do Nóng đang có giá trị rất âm nên điểm của nhanh chỉ còn khoảng \(0{,}35\).

Nếu nhanh luôn đưa xe về Mát, em bỏ được phần giá trị âm của Nóng. Điểm của nhanh tăng lên khoảng \(2{,}36\), vượt điểm của chậm.

Em hiểu vì sao cần xác suất chuyển để so sánh bằng bảng \(V\).

Tuy nhiên, em phải tự suy ra rằng bước học ở L06-1-02 được giữ nguyên qua cả hai lượt. Việc tiếp tục dùng đúng bước học đó để tính hai giá trị trên lá **không rút ra được một cách chắc chắn từ trang chiếu (L06-1-07)**.

Em cũng chưa rõ tại sao môi trường luôn về Mát có thể đi cùng hai lượt vừa xem, vì cả hai lượt đều có chuyển từ Mát sang Nóng.

#### Giá trị của chính sách luôn chậm — L06-1-09

\[
v_{\pi_{\mathrm{ch}}}(\mathrm M)
=1+\tfrac12\cdot1+\tfrac14\cdot1+\cdots
=2<\tfrac72=v_*(\mathrm M).
\]

Xe cứ đi chậm, mỗi lần nhận một đơn vị thưởng và quay lại Mát. Tổng thưởng chiết khấu của chuỗi vô hạn bằng hai.

Kết quả nhỏ hơn giá trị tối ưu, nên việc không thử hành động nhanh đã khiến em mắc kẹt ở một chính sách kém hơn.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản này tiến bộ rõ nhất ở L06-1-02, L06-1-03, L06-1-05 và L06-1-10.** Bốn trang đã xử lý phần lớn những hạn chế mà vòng trước nêu ra.

Điểm mạnh nhất của mạch là sinh viên có thể tự trải qua hai thất bại liên tiếp:

- Biết giá trị trạng thái vẫn chưa đủ để chọn hành động khi thiếu mô hình.
- Có số riêng cho từng hành động vẫn có thể mắc kẹt nếu không thăm dò.

Hai thất bại đều được minh họa trên cùng chiếc xe đua, bằng hình và bằng số. Đây là nền tảng tốt để dẫn sang điều khiển Monte Carlo.

**Điểm yếu lớn nhất còn lại là sự chuyển nghĩa của “số cho từng cặp”.** Ở L06-1-07, sinh viên vừa so sánh các giá trị có tính đến tương lai. Sang L06-1-08, số trong ô lại là thưởng một bước trung bình. Hai đại lượng khác nhau, nhưng mạch chưa giải thích vì sao tạm thời đổi đại lượng.

Đây là chỗ tôi ưu tiên sửa trước cả việc tinh chỉnh hình thức.

## 3. Đối chiếu các đề xuất của lần trước

### Đã thực hiện tốt

- **L06-1-02 — Thêm cập nhật TD(0) bằng số.** Đã có dòng tính từ 0 thành 1, đặt đúng trong khối công thức đầu tiên. Sinh viên có thể đọc được vai trò khác nhau của bước học và hệ số chiết khấu.
- **L06-1-02 — Bỏ bước nhảy ký hiệu.** Đã giữ \(Q_V\) xuyên suốt và ghi điều kiện \(V=v_\pi\) trước kết luận cải thiện. Đây là sửa đổi tốt về toán học.
- **L06-1-03 — Sửa mục tiêu về hai chính sách.** Đã thay cách phân biệt dữ liệu tự sinh và dữ liệu cũ bằng phân biệt chính sách sinh dữ liệu và chính sách được học. Lỗi lệch nghĩa của vòng trước đã được khắc phục.
- **L06-1-03 — Phân biệt Monte Carlo điều khiển với dự đoán.** Mục tiêu thứ ba đã có chữ “điều khiển”.
- **L06-1-04 — Bổ sung giới hạn đầu tiên.** Ô nét đứt đã ghi cả nhu cầu có số từng cặp và nguy cơ tham lam bị kẹt.
- **L06-1-05 — Làm rõ phi ví dụ.** Thẻ “cố định” đã có nền trắng. Hai đầu ra được tô vàng, đầu ra khác biệt có viền đỏ và chú thích. Sinh viên nhìn thấy ngay phương diện cần so sánh.
- **L06-1-06 — Sửa ngắt dòng.** Cụm \(v_*(\mathrm M)=\tfrac72\) đã liền nhau. Hai chữ viết tắt được giải thích trong một câu đầy đủ.
- **L06-1-07 — Ghi đầy đủ xác suất có điều kiện.** Đã thay cách viết tắt \(p=\tfrac12\) bằng xác suất ở lại Mát khi lái nhanh.
- **L06-1-08 — Phân biệt thưởng một bước.** Câu giải thích nội dung ô đã rõ hơn, tình huống đồng hạng và rút được chậm đã được phục hồi.
- **L06-1-10 — Thay cột “Lưu giá trị”.** Ảnh hiện tại cho thấy cột trạng thái, hành động, thưởng. Đây là một trong những sửa đổi hữu ích nhất đối với người học lần đầu.
- **L06-1-10 — Giải thích DQN và bỏ các chi tiết chưa cần.** Đã bỏ “mã hóa ô xếp”, bỏ “Sarsa một bước”, giải thích DQN bằng quan hệ với Q-learning và mạng nơ-ron.

### Đã thực hiện một phần

- **L06-1-03 — Mục tiêu thứ nhất và thứ hai.** Đã khôi phục tên ε-tham lam, song chưa nói bảng \(V\) không đủ để làm gì, cũng chưa giải thích cách chọn với ε.
- **L06-1-05 — Đầu ra của điều khiển.** Đã có giá trị gần \(v_*\), nhưng mục tiêu tìm \(\pi_*\) vẫn chỉ xuất hiện ở ví dụ tiếp theo.
- **L06-1-07 — Giữ cả hai quyết định ở trạng thái cuối.** Đã thêm hai thẻ quyết định. Tuy nhiên, cây cuối chỉ còn hai xác suất 1 và 0. Muốn phục dựng trường hợp thật phải quay sang đọc cột chữ.
- **L06-1-07 — Giải thích vì sao khác \(\pi_1\).** Đã nhắc bảng mới học hai lượt, nhưng quan hệ giữa bảng ước lượng, phép cải thiện và chính sách tối ưu còn để người học tự nối.
- **L06-1-10 — Nguồn của 2 187 ô.** Đã ghi “rời rạc” và “bài thực hành”, nhưng chưa phân biệt rõ đây là cách biểu diễn do bài thực hành lựa chọn.

### Chưa thực hiện hoặc bị mất khi chỉnh sửa

- **L06-1-02 — Giảm ký hiệu nội dòng.** Vẫn còn sáu ký hiệu khác nhau.
- **L06-1-04 — Sửa “học giá trị thăm dò”, giải thích mục tiêu cực đại và dàn danh sách một dòng mỗi mạch.** Cả ba việc vẫn còn.
- **L06-1-07 — Nhắc bước học cố định.** Vòng trước đã có \(\alpha=\tfrac12\) ngay tại trang này. Bản hiện tại bỏ mất thông tin đó.
- **L06-1-03, L06-1-04 — Giải thích quan hệ tổng quát–riêng ngay khi dùng tên.** Các mạch sau đã làm, nhưng người đọc phần mở đầu vẫn chưa tự giải nghĩa được các tên mới.

L06-1-09 tiếp tục giữ được chất lượng tốt của vòng trước. L06-1-01 và L06-1-11 đúng chức năng, không cần bổ sung nội dung.

---

## 4. Kiểm tra trình tự NT-RL-14

Bản hiện tại có **72 trang, 5 mạch**, phân bố \(11+22+13+18+8\). Đã chạm trần số trang. Tất cả đề xuất dưới đây đều thực hiện được trên các trang hiện có.

Tôi kiểm tra theo mười bước của một bài toán, sau đó kiểm tra riêng vị trí bài tập.

1. **Bài toán — L06-1-05.** Đạt về vị trí. Có giả thiết, đầu vào, đầu ra và đối chiếu với dự đoán. Nên nêu rõ đích tối ưu.
2. **Ví dụ — L06-1-06.** Đạt. Xe đua, \(\gamma=\tfrac12\), hai lượt của Bài 05, đúng ví dụ xuyên suốt.
3. **Ứng dụng thực tế có nguồn — L06-1-10.** Đạt về vị trí và có nguồn. Đặt trang này trước L06-1-07 là đúng trình tự, dù mã trang lớn hơn.
4. **Tính chất — L06-1-07 đến L06-1-09, L06-2-01 đến L06-2-09.** Có đủ nhu cầu học giá trị hành động, thăm dò và cải thiện trong lớp ε-mềm. Mạch 1 tạo tình huống, mạch 2 phát biểu và giải thích. Chỗ nối giữa hai đại lượng ở L06-1-07 và L06-1-08 còn yếu.
5. **Ý tưởng kèm cập nhật tính tay — L06-2-10, L06-2-11.** Đạt. Có vòng đánh giá–cải thiện và cập nhật ô đầu tiên bằng lợi tức \(\tfrac74\).
6. **Thuật toán — L06-2-12.** Đạt về cấu trúc. Có thủ tục chính và các hàm con có tên.
7. **Chạy tay hiện dần — L06-2-13, L06-2-14.** Đạt. Đứng ngay sau listing, dùng lại cả hai lượt, hiện từng cập nhật và bảng kết quả.
8. **Cài đặt — L06-2-15.** Đạt. Nêu các điểm cần xử lý, không đưa mã vào trang cài đặt.
9. **Đánh giá — L06-2-16 đến L06-2-19.** Có GLIE, điểm dừng với ε cố định, giới hạn của kết luận hội tụ, chệch, phương sai và chi phí.
10. **Cải tiến — mạch 3 và mạch 4.** Đạt cấu trúc vòng rút gọn. L06-3-01 mở bằng giới hạn phải đợi trung bình 8 bước trong trường hợp đã nêu. L06-4-01 mở bằng chênh lệch \(\tfrac{33}{17}>\tfrac{30}{17}\) và hệ quả khi tắt thăm dò. Cả hai đều có ý tưởng, quy tắc thay đổi, chạy tay trên xe đua và đánh giá.

**Bài tập và câu hỏi.** L06-1-08 có câu hỏi nhanh và L06-1-09 có lời giải. Các mạch thuật toán có câu hỏi tại L06-2-20, L06-3-11, L06-4-13 và bài tập tại L06-2-21, L06-3-12, L06-4-14. Bài tập tổng hợp L06-4-15 đến L06-4-17 có lời giải, nằm cuối mạch nội dung cuối. Đúng yêu cầu.

**Các điều kiện toán học được đối chiếu với phần sau:**

- L06-2-16 và L06-3-08 kết hợp GLIE, việc thử mọi cặp vô hạn lần và Robbins–Monro theo cặp cho Sarsa.
- L06-4-09 nêu độ phủ và Robbins–Monro theo cặp cho Q-learning.
- L06-2-18 và L06-5-03 không khẳng định điều khiển Monte Carlo dưới GLIE có bảo đảm hội tụ tổng quát.
- L06-3-09 và L06-4-10 phân biệt đúng trường hợp ε lớn và ε nhỏ, cũng như thành tích trong khi học và sau khi tắt thăm dò.
- L06-2-05 nêu tham lam là trường hợp ε bằng 0. L06-4-02 nêu học theo chính sách là trường hợp hai chính sách trùng nhau.

Không lấy những nội dung này để bù điểm cho mạch 1.

**Kết luận về Mạch dẫn dắt.** Trình tự lớn đúng NT-RL-14. Điểm trừ nằm ở hai chuyển tiếp nhỏ trong mạch mở đầu, gồm cách giới thiệu phi ví dụ trước ví dụ đầy đủ ở L06-1-05 và việc chuyển từ giá trị dài hạn sang thưởng một bước ở L06-1-07 → L06-1-08.

---

## 5. Những chỗ cần sửa trước

### 5.1. L06-1-07 → L06-1-08 — Làm rõ hai loại số trong ô

**Tiêu chí bị trừ — Mạch dẫn dắt, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Ở L06-1-07, người học vừa thấy hai hành động nhận thưởng lần lượt là 1 và 2, nhưng hành động nhận thưởng 2 có thể bị đánh giá thấp hơn do hậu quả về sau.

Sang L06-1-08, bài lại yêu cầu chọn theo thưởng một bước trung bình.

Sinh viên có thể tự hỏi:

> Nếu vừa thấy thưởng trước mắt chưa đủ để chọn, tại sao bây giờ lại dùng thưởng trước mắt làm giá trị trong bảng?

Phản ví dụ về tham lam vẫn đúng. Vấn đề là trang đang thay đổi đồng thời đại lượng được lưu và cách thu thập dữ liệu. Điều đó khiến sinh viên khó nhận ra chính xác nguyên nhân thất bại.

**Đề xuất sửa L06-1-07**

Thay câu kết bằng:

> **Kết luận:** Để chọn khi thiếu mô hình, cần ước lượng giá trị từng cặp trạng thái–hành động.

**Đề xuất sửa L06-1-08**

Đổi tiêu đề thành:

> **Câu hỏi: Chỉ chọn theo thưởng đã thấy có thể bị kẹt không?**

Dòng trên bảng:

> Tạm xét thưởng một bước trung bình của mỗi cặp.

Hộp câu hỏi:

> **Câu hỏi:** Ở Mát, luôn chọn ô lớn nhất. Lần đầu đồng hạng, rút được chậm. Khi nào lái nhanh?

Giữ bốn phương án hiện có, rút gọn nếu cần để bảo đảm trần 40 âm tiết.

**Đề xuất sửa L06-1-09**

Giữ hình và phép tính. Thay câu kết bằng:

> **Kết luận:** Hành động không được thử sẽ không có dữ liệu để sửa ô.

Câu này giải thích trực tiếp cơ chế khiến tham lam bị kẹt và chuẩn bị cho nhu cầu thăm dò ở mạch 2.

### 5.2. L06-1-07 — Phân biệt điều đã quan sát với giả định dùng để đối chiếu

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Mạch dẫn dắt.**

Phép tính trên trang đúng. Tuy nhiên, môi trường đối chiếu có

\[
p(\mathrm M\mid\mathrm M,\mathrm{nh})=1.
\]

Trong cả hai lượt ở L06-1-06, xe đều từng đi nhanh từ Mát sang Nóng. Môi trường đối chiếu không thể sinh ra những lượt này.

Sinh viên đọc kỹ có thể tưởng rằng trang đang khẳng định hai môi trường đều giải thích được cùng bộ dữ liệu.

Có hai cách sửa hợp lệ.

**Cách nên dùng — Giữ nguyên các con số, nói rõ phép thử đang thực hiện.**

Đổi phần dẫn thành:

> Giữ nguyên bảng đã học, thử thay xác suất chuyển.

Trên hình, đặt hai nhãn:

- “Mô hình thật”.
- “Giả định đối chiếu”.

Khi đó sinh viên hiểu tác giả đang kiểm tra xem riêng bảng \(V\) có quyết định được hành động hay không.

**Cách khác — Dùng môi trường đối chiếu vẫn có thể sinh hai lượt.**

Đặt xác suất ở lại Mát khi đi nhanh bằng \(\tfrac45\), xác suất sang Nóng bằng \(\tfrac15\). Khi đó:

\[
Q_V(\mathrm M,\mathrm{nh})
=2+\tfrac12\left(
\tfrac45\cdot\tfrac{93}{128}
-\tfrac15\cdot\tfrac{117}{16}
\right)\approx1{,}56.
\]

Vẫn có \(1{,}56>1{,}36\), nên quyết định đảo chiều.

Tôi ưu tiên cách đầu. Nó giữ được phép tính ngắn, hình dễ đọc và không làm thay đổi tham số của ví dụ chung.

### 5.3. L06-1-07 — Khôi phục đường tính của hai giá trị trên lá

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Trực quan hóa.**

Tôi đã tính lại TD(0) từ bảng toàn số 0, giữ \(\alpha=\gamma=\tfrac12\).

- Lượt 1, ô Mát lần lượt thành \(1,\tfrac{27}{16}\), ô Nóng thành \(\tfrac34,-\tfrac{37}{8}\).
- Lượt 2, ô Mát thành \(\tfrac{113}{64},\tfrac{93}{128}\), ô Nóng thành \(-\tfrac{117}{16}\).

Tất cả đều đúng. Hai lượt có tổng cộng **bảy lần cập nhật**, gồm bốn lần ở lượt 1 và ba lần ở lượt 2.

Các giá trị dùng để so sánh cũng đúng:

\[
Q_V(\mathrm M,\mathrm{ch})=\tfrac{349}{256},\quad
Q_V(\mathrm M,\mathrm{nh})=\tfrac{181}{512}
\]

và trong giả định luôn về Mát, giá trị của nhanh là \(\tfrac{605}{256}\).

Không cần đưa cả bảy cập nhật lên trang. Chỉ cần thay câu “Lá ghi \(V\) của TD(0) sau hai lượt” bằng:

> **Nhắc lại:** TD(0) từ bảng 0, bước học \(\tfrac12\), sau hai lượt.

Để tránh vượt trần ký hiệu nội dòng, có thể đặt thông tin khởi tạo và bước học ở chú thích của dòng tính trên L06-1-02, rồi giữ chú thích lá ngắn ở L06-1-07.

### 5.4. L06-1-07 — Giữ được cả hai trường hợp trên hình cuối

**Tiêu chí bị trừ — Trực quan hóa.**

Bản hiện tại có tiến bộ vì đã giữ hai thẻ chỉ hành động được chọn. Tuy nhiên, câu “xác suất thật: chọn” ở nhánh chậm và “luôn về Mát: chọn” ở nhánh nhanh vẫn buộc người đọc nhìn sang cột phải để nhớ hai mô hình.

**Hình đề xuất, không cần thêm trang:**

- Giữ nguyên gốc Mát, nhánh chậm và hai lá của nhánh nhanh.
- Trên mỗi cạnh từ hành động nhanh đến trạng thái kế, đặt hai hàng xác suất cùng vị trí.
- Hàng trên màu xanh đậm, ghi “Thật”, với hai trọng số \(\tfrac12,\tfrac12\).
- Hàng dưới màu vàng, ghi “Đối chiếu”, với hai trọng số \(1,0\).
- Cạnh ô chậm ghi \(1{,}36\).
- Cạnh ô nhanh lần lượt hiện \(0{,}35\) và \(2{,}36\).
- Dùng cùng màu với hàng xác suất để đánh dấu hành động thắng trong từng trường hợp.

**Thứ tự hiện dần:**

1. Chưa bấm, chỉ thấy cây, giá trị trên lá và các xác suất bị che.
2. Bấm lần đầu, hiện mô hình thật, phép tính, quyết định chậm.
3. Bấm lần hai, giữ nguyên hàng cũ, hiện hàng đối chiếu và quyết định nhanh.
4. Bấm lần ba, hiện kết luận.

Hình cuối tự kể được toàn bộ phản ví dụ ngay cả khi sinh viên xem ảnh tĩnh.

### 5.5. L06-1-02, L06-1-07 — Phân biệt cải thiện với tối ưu

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.**

L06-1-02 đã sửa đúng điều kiện \(V=v_\pi\). Tuy vậy, câu “vẫn chậm, khác \(\pi_1\), \(V\) mới học hai lượt” ở L06-1-07 có thể khiến sinh viên hiểu rằng nếu có \(v_\pi\) chính xác thì một lần cải thiện tham lam nhất thiết cho ngay \(\pi_*\).

Định lý được nhắc lại chỉ bảo đảm không giảm giá trị.

Đề nghị thay phần giải thích bằng hai câu ngắn, kết hợp rút phần mô tả mô hình đã chuyển vào hình:

> Bảng sau hai lượt còn sai số. Một lần cải thiện chưa bảo đảm tối ưu.

Điểm này quan trọng vì chuẩn bị cho vòng lặp đánh giá–cải thiện của điều khiển Monte Carlo.

---

## 6. Góp ý về trang mở đầu và cách gọi tên

### L06-1-02 — Rút ký hiệu và gọi rõ giới hạn của Bài 05

**Tiêu chí bị trừ — Ý đồ của mạch, Liên kết ví dụ–toán.**

Trang có đúng hai khối công thức hiển thị, nhưng còn sáu ký hiệu nội dòng khác nhau:

\[
p,\quad V,\quad Y,\quad\alpha,\quad m(s),\quad v_*.
\]

Dù đếm theo số lần xuất hiện hay theo ký hiệu khác nhau, trang đều vượt trần bốn.

Có thể giữ nguyên cả hai khối công thức và thay phần văn bản bằng:

> Bài 05 đánh giá chính sách cố định mà không cần \(p\).

> Cải thiện tham lam theo giá trị trạng thái cần mô hình.

> **Ký hiệu:** \(Y\) là mục tiêu, \(\alpha\) là bước học, \(v_*\) là giá trị tối ưu.

Đưa \(m(s)\) đến nơi thực sự sử dụng ở L06-2-04. Gắn chú thích “TD(0), lượt 1” vào dòng thay số.

Cách sửa này giúp sinh viên thấy giới hạn của bài trước ngay trên trang tiên quyết, đồng thời giữ được trần ký hiệu.

### L06-1-03 — Mục tiêu phải đủ nghĩa và có thể kiểm tra

**Tiêu chí bị trừ — Ý đồ của mạch, Hiểu trực quan thuật toán.**

Mục 4 hiện đã đúng, nên giữ. Mục 1 còn thiếu phần “để chọn hành động”. Mục 2 đã có tên đầy đủ nhưng chưa có nghĩa trực quan.

Đề xuất năm dòng:

1. Giải thích vì sao thiếu mô hình, bảng giá trị trạng thái chưa đủ để chọn hành động.
2. Tính xác suất chọn khi ε-tham lam thử đều với xác suất ε.
3. Chạy tay điều khiển Monte Carlo, Sarsa và Q-learning.
4. Phân biệt chính sách sinh dữ liệu với chính sách được học.
5. Kiểm tra các giả thiết hội tụ của từng thuật toán.

Quan hệ ε bằng 0 có thể đặt trong ô Monte Carlo ở L06-1-04 nếu dòng mục tiêu thứ hai quá dài.

Không nên đưa thêm định nghĩa của các phương pháp vào trang mục tiêu. Chi tiết thuộc các mạch thuật toán.

### L06-1-04 — Biến sơ đồ thành bản đồ ba cách học

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Sơ đồ đã có một cấu trúc rất tốt. Ba mũi tên thể hiện giới hạn khiến phương pháp tiếp theo xuất hiện.

Vấn đề là sinh viên chưa có đủ kiến thức để giải thích những cụm như “mục tiêu cực đại”, “khác chính sách”, “học giá trị thăm dò”.

**Nên giữ bốn khối hiện tại, thay nội dung bên trong như sau:**

- **Điều khiển phi mô hình**
  Học cách chọn từ tương tác.
- **Monte Carlo**
  Ước lượng từng cặp bằng lợi tức cả lượt.
- **Sarsa**
  Sau mỗi chuyển, đọc ô của hành động kế tiếp đã chọn.
- **Q-learning**
  Sau mỗi chuyển, đọc ô lớn nhất của trạng thái kế tiếp.

Ba giới hạn đặt dưới mũi tên:

- Cần giá trị từng cặp và phải thăm dò.
- Phải chờ hết lượt.
- Với ε cố định, Sarsa đánh giá chính sách còn thăm dò.

Phần này có thể thay một số nhãn vai trò đang lặp lại trên hình. Giữ các tên học thuật trong danh sách mạch bên dưới.

**Về bố cục**, nên dùng năm dòng ngang, mỗi dòng gồm số mạch, tên mạch và một cụm kiến thức chính. Có thể tích hợp danh sách liên kết vào chính năm khối của sơ đồ để tránh lặp nội dung. Hiện mục 4 bị xuống dòng, chưa đạt yêu cầu một dòng mỗi mạch.

Đây là sửa đổi có khả năng nâng điểm trực quan thuật toán nhiều nhất mà không cần giảng trước listing.

### L06-1-05 — Nêu đúng đích tối ưu và sắp lại khung khái niệm

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt.**

Đầu ra “chính sách có giá trị gần \(v_*\)” hợp lý khi nói về kết quả học từ hữu hạn dữ liệu. Đề bài còn yêu cầu xác định đích lý tưởng là tìm chính sách tối ưu.

Đề nghị viết:

> **Đầu ra:** Chính sách tối ưu \(\pi_*\) hoặc chính sách có giá trị gần \(v_*\).

Đổi “không có \(p\)” thành “tác tử không biết \(p\)”. Đây là cách nói chính xác hơn vì môi trường vẫn có động lực.

Tận dụng hình phải để sắp xếp khung khái niệm theo thứ tự hiện dần:

1. Hiện định nghĩa và hình tác tử điều chỉnh chính sách.
2. Hiện ví dụ cụ thể ở Mát, chọn chậm và quan sát thưởng.
3. Hiện khung dự đoán của Bài 05, chỉ tô nổi phần đầu ra khác nhau.
4. Nhấn mạnh tính chất chỉ quan sát kết quả của hành động đã thực hiện.

L06-1-06 tiếp tục phát triển ví dụ và L06-1-10 cung cấp liên hệ thực tế.

Cách này giữ được thứ tự của NT-RL-14, đồng thời thực hiện tốt hơn khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế.

Hình phi ví dụ hiện tại đã đủ tốt để giữ lại. Không cần loại bỏ hoàn toàn mũi tên phản hồi, vì nó giúp giải thích tại sao điều khiển có đầu ra khác với dự đoán.

### L06-1-06 — Chỉ rõ thông tin nào dành cho người học đối chiếu

**Tiêu chí bị trừ — Liên kết ví dụ–toán.**

Trang xe đua có nhiều thông tin nhưng được tổ chức hợp lý. Màu thưởng, hệ số chiết khấu và lợi tức nhất quán với L06-1-02. Hai lượt đều đúng.

Chỉ còn một vướng mắc nhỏ. Tác tử không biết mô hình, nhưng trên trang lại có chính sách tối ưu và giá trị tối ưu.

Nên viết:

> **Nhắc lại:** Mốc đối chiếu từ Bài 05 là \(\pi_*=\pi_1\), nhanh ở Mát, chậm ở Nóng, \(v_*(\mathrm M)=\tfrac72\).

> Tác tử không biết mốc này.

Nếu phải rút chữ, dùng một khung nét đứt chứa mốc đối chiếu, ghi “Để đối chiếu” ở đầu khung.

Không cần giải lại phương trình Bellman tối ưu. Đây là kết quả đã học và việc tính lại sẽ làm nặng mạch mở đầu.

---

## 7. Kiểm tra ứng dụng và nguồn — L06-1-10

**Tiêu chí bị trừ — Trực quan hóa, Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Việc thay cột lưu trữ bằng cột trạng thái, hành động, thưởng là đúng hướng. Sinh viên đã có thể nhận ra cùng một bài toán điều khiển ở những hệ thống rất khác nhau.

Tuy nhiên, đối chiếu với các nguồn gốc cho thấy cột mới cần chỉnh về độ chính xác.

### Tàu lượn — Reddy và cộng sự, 2016

Ảnh ghi “gió · góc · lên cao”.

Nghiên cứu dùng Sarsa trong mô phỏng. Những tín hiệu quan trọng gồm gia tốc gió theo phương thẳng đứng và mômen làm nghiêng cánh. Tín hiệu thưởng hiệu quả là tổ hợp của vận tốc và gia tốc gió theo phương thẳng đứng. Độ cao tăng được dùng để đánh giá thành tích.

Vì vậy, “lên cao” diễn đạt mục đích, nhưng chưa chính xác nếu cột mang tên thưởng. Xem [Reddy và cộng sự, Learning to soar in turbulent environments](https://pmc.ncbi.nlm.nih.gov/articles/PMC4995969/).

### Bộ điều khiển bộ nhớ — Ipek và cộng sự, 2008

Ảnh ghi “hàng đợi · lệnh · đọc ghi”.

Cách rút gọn khá tốt. Có thể làm tín hiệu thưởng cụ thể hơn bằng cách ghi “đọc/ghi được +1”. Nghiên cứu dùng cập nhật Sarsa và cho thưởng 1 khi phát lệnh đọc hoặc ghi, các trường hợp khác nhận 0. Xem [Ipek và cộng sự, Self-Optimizing Memory Controllers](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R244_2018_2019/papers/ipek_isca_2008.pdf).

### Atari — Mnih và cộng sự, 2015

“Khung hình · lệnh · điểm” đủ trực quan cho mạch mở đầu. Việc giải thích DQN là Q-learning với mạng nơ-ron phù hợp với mức độ giới thiệu. Có thể làm rõ thêm bằng cụm “mạng ước lượng giá trị hành động” nếu còn chỗ. Xem [Mnih và cộng sự, Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236).

### Lunar Lander

Nguồn Gymnasium mô tả quan sát tám chiều, bốn hành động ở phiên bản hành động rời rạc và phần thưởng phụ thuộc nhiều yếu tố trong khi bay, ngoài thưởng hoặc phạt khi kết thúc.

Con số 2 187 ô là cách rời rạc hóa của bài thực hành. Trang tài liệu môi trường không trực tiếp xác nhận cách chia này. Xem [Gymnasium, Lunar Lander](https://gymnasium.farama.org/environments/box2d/lunar_lander/).

Nên ghi rõ:

> Bài thực hành chia thành 2 187 ô.

### Phương án trình bày nên dùng

Để không làm tăng mật độ, tôi đề nghị đổi tiêu đề cột thành **“Quan sát · hành động · mục đích”** và giữ các ô ngắn hiện tại, chỉnh “đọc ghi” thành “tăng thông lượng”.

Phương án này tránh đồng nhất mục đích thực tế với thưởng tức thời.

Nếu muốn giữ đúng cột “Trạng thái · hành động · thưởng”, nên giảm số chữ ở những cột khác để mô tả chính xác tín hiệu thưởng, đặc biệt ở hàng tàu lượn và Lunar Lander.

Câu dẫn cũng nên sửa thành:

> Tác tử không biết mô hình và chỉ quan sát kết quả của hành động đã chọn.

---

## 8. Kiểm tra các luật trình bày còn lại

- **L06-1-01 — Đạt.** Bìa không có câu luận điểm, tiêu đề chính gọn, một dòng.
- **L06-1-02 — Cần sửa.** Hai công thức hiển thị đúng trần, ký hiệu nội dòng vượt trần. Đã có phương án rút ở mục 6.
- **L06-1-03 — Đạt về cấu trúc.** Năm mục tiêu, hiện lần lượt, mỗi mục một dòng.
- **L06-1-04 — Cần sửa bố cục.** Mục Q-learning bị gãy dòng. Các cụm “học giá trị thăm dò”, “sau mỗi chuyển” chưa tự diễn đạt đầy đủ ý nghĩa.
- **L06-1-05 — Sát trần.** Khoảng 39 âm tiết ở phần văn bản chính. Nên thay chữ hoặc chuyển chú thích ngắn vào hình khi bổ sung \(\pi_*\).
- **L06-1-06 — Đạt về bố cục.** Không còn lỗi ngắt công thức của vòng trước.
- **L06-1-07 — Sát trần.** Khoảng 39 âm tiết phần văn bản ngoài hình, chưa kể những nhãn dài. Nên giảm cột chữ bằng cách chuyển thông tin xác suất sang hình.
- **L06-1-08 — Gần trần.** Khoảng 36 âm tiết tính cả phương án. Mọi sửa đổi cần giữ câu hỏi ngắn.
- **L06-1-09 — Đạt.** Hình quá trình, ba phương án sai, đáp án và lời giải bằng số phối hợp tốt.
- **L06-1-10 — Cần kiểm lại nhãn hình.** Hình bảng có nhiều nhãn dài hơn năm âm tiết. Khi chỉnh nguồn và tín hiệu thưởng nên kiểm bằng `deck_lint.py`.
- **L06-1-11 — Đạt đúng NT11.** Chỉ có một hộp câu hỏi trung tâm. Không cần thêm câu trả lời.

Không thấy mã nội bộ hay huy hiệu số dùng để đánh dấu kiến thức trên các trang. Số điều hướng của trình chiếu không được tính là huy hiệu nội dung.

Các khái niệm cũ được nhắc lại ở mức hợp lý. Chưa thấy việc định nghĩa lại \(q_\pi\), \(q_*\), Bellman tối ưu, GPI, Monte Carlo lần ghé đầu hoặc TD(0) trong mạch này.

Các số đếm âm tiết trên đây là ước lượng từ văn bản và ảnh. Thư mục được cung cấp không có mã nguồn trình chiếu và `deck_lint.py`, nên tôi không xác nhận được kết quả lint chính thức hay trung vị mật độ của toàn bài.

---

## 9. Thứ tự ưu tiên cho vòng chỉnh sửa tiếp theo

1. **L06-1-07 → L06-1-08:** giải thích vì sao tạm xét thưởng một bước và phân biệt nó với giá trị hành động dài hạn.
2. **L06-1-07:** làm rõ giả định đối chiếu, khôi phục bước học, giữ cả hai bộ xác suất ở hình cuối.
3. **L06-1-04:** thay những cụm khó hiểu bằng ba cách lấy dữ liệu để cập nhật, đồng thời sửa danh sách gãy dòng.
4. **L06-1-02, L06-1-03, L06-1-05:** nói rõ giới hạn của Bài 05, mục đích lựa chọn hành động và đích tối ưu, giảm ký hiệu nội dòng.
5. **L06-1-10:** phân biệt tín hiệu thưởng với mục đích thực tế và làm rõ nguồn của cách rời rạc hóa Lunar Lander.

Không cần thêm trang, thay ví dụ chung hay đưa phần chứng minh hội tụ vào mạch mở đầu.

## 10. Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.

1. **L06-1-01 và NT-RL-18:** Mạch mở đầu dùng bìa chung, không có trang tiêu đề mạch riêng. Có thể xác nhận bìa là ngoại lệ của quy định dòng khóa hay không? Tôi giữ nguyên bìa hiện tại vì thêm trang sẽ vượt trần 72, còn thêm luận điểm vào bìa trái yêu cầu đã chốt.
2. **L06-1-07 và NT-RL-20:** Khi một xác suất có điều kiện xuất hiện hai lần với hai giá trị khác nhau, bộ kiểm tra tính một ký hiệu hay hai công thức nội dòng? Tôi không trừ riêng phần chưa xác định này. L06-1-02 vẫn vượt trần theo cả hai cách đếm.
3. **L06-1-03, L06-1-04:** Quy định giải thích tên ở lần dùng đầu có cho phép tên thuật toán trên trang mục tiêu và nội dung được giải thích ở mức chức năng, sau đó mới định nghĩa đầy đủ trong mạch tương ứng hay không? Tôi chấm theo khả năng hiểu chức năng từ sơ đồ, không yêu cầu đưa listing hay định nghĩa đầy đủ lên trang mở đầu.

## 11. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8, gần 9. Sinh viên kể được lý do chuyển từ dự đoán sang điều khiển và hai trở ngại, nhưng đích tối ưu ở L06-1-05 và ý nghĩa của các phương pháp ở L06-1-04 chưa hoàn toàn tự giải thích. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, gần 9. Hai cách chọn và nguyên nhân thất bại đều kể được bằng lời, còn cách chuyển sang ε-tham lam và sự khác nhau giữa ba phương pháp ở L06-1-04 phải đoán. |
| Mạch dẫn dắt | 8,5 | Mốc 8, gần 9. Trình tự NT-RL-14 đúng, nhưng L06-1-07 sang L06-1-08 đổi từ giá trị dài hạn sang thưởng một bước mà chưa giải thích lý do. |
| Trực quan hóa | 8,5 | Mốc 8, gần 9. Hình phi ví dụ và bảng ứng dụng tiến bộ rõ, nhưng hình cuối L06-1-07 chưa tự thể hiện cả hai bộ xác suất và L06-1-04 còn gãy dòng. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, gần 9. Các phép tính đều đúng và cập nhật TD(0) đã có dòng thay số, nhưng L06-1-07 thiếu xác nhận bước học xuyên hai lượt và bối cảnh của mô hình đối chiếu. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, gần 9. Hai trở ngại có hình và phép tính thuyết phục, còn L06-1-07 cần phân biệt rõ bảo đảm cải thiện với việc đạt ngay chính sách tối ưu. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, gần 9. Sơ đồ L06-1-04 đã phản ánh cả hai trở ngại, nhưng chưa giải thích vì sao ô phải học lợi tức và vì sao thay cách đọc giá trị kế tiếp dẫn tới Sarsa, Q-learning. |
