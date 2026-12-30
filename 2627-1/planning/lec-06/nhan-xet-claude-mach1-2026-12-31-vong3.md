# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 06", Bài 06 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` tại `92d36a1`; 11 trang (L06-1-01, L06-1-02, L06-1-03, L06-1-04, L06-1-05, L06-1-06, L06-1-10, L06-1-07, L06-1-08, L06-1-09, L06-1-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,25).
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
# Nhận xét mạch 1 (Mở đầu), Bài 06 "Điều khiển phi mô hình", vòng sau chỉnh sửa

Tôi đã đọc 11 ảnh trong `trang/` theo thứ tự trình chiếu, cùng các tệp `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi tính lại mọi con số trên trang và tất cả đều đúng:

- Lợi tức của hai lượt: $G_0=2+\tfrac12+\tfrac24-\tfrac{10}8=\tfrac74$. Lượt 1 cho $(\tfrac74,-\tfrac12,-3,-10)$, lượt 2 cho $(-\tfrac12,-3,-10)$.
- TD(0) với $\alpha=\gamma=\tfrac12$, bắt đầu từ 0, chạy qua hai lượt:
  - lượt 1: $V(\mathrm M)$ đi $1\to\tfrac{27}{16}$; $V(\mathrm N)$ đi $\tfrac34\to-\tfrac{37}8$;
  - lượt 2: $V(\mathrm M)$ đi $\tfrac{113}{64}\to\tfrac{93}{128}$; $V(\mathrm N)$ thành $-\tfrac{117}{16}$.
- Hai giá trị hành động theo $V$: $Q_V(\mathrm M,\mathrm{ch})=1+\tfrac{93}{256}\approx1{,}36$ và $Q_V(\mathrm M,\mathrm{nh})=2-\tfrac{843}{512}\approx0{,}35$. Khi xác suất ở lại Mát bằng 1 thì $Q_V(\mathrm M,\mathrm{nh})\approx2{,}36$.
- Chính sách $\pi_1$ cho $v(\mathrm M)-v(\mathrm N)=1$, nên $v_*(\mathrm M)=\tfrac72$. Chính sách luôn chậm cho $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$.

Cả bài có 72 trang (11 + 22 + 13 + 18 + 8), tức đang ở trần. Vì vậy mọi đề xuất dưới đây chỉ sửa trên các trang đã có.

---

## 1. Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| 1-07: bỏ bảng "$p$ / Chọn" vì trùng với hình | **Đã làm, tốt** | Trang gọn hơn; hình hai lớp mang đúng thông tin của bảng cũ. |
| 1-07: ghi lại $\alpha=\tfrac12$ ở câu nhắc lại | **Đã làm, tốt** | "Nhắc lại: lá ghi $V$ của TD(0), $\alpha=\tfrac12$, sau hai lượt." Hai số $\tfrac{93}{128}$, $-\tfrac{117}{16}$ đã có đường tính. |
| 1-07: gỡ mâu thuẫn "$p$ thật chọn chậm" với $\pi_1$ | **Đã làm, khá** | Đã có câu "$p$ thật: chọn chậm, khác $\pi_1$; $V$ mới học hai lượt." Quan hệ nhân quả ("vì") vẫn để ngầm, và câu chưa nói $V$ còn xa $v_*$. |
| 1-07: gắn nhãn "thật" và "môi trường khác" vào hai dòng $Q_V$ | **Làm một phần** | Hai dòng chỉ ghi "($p=\tfrac12$)" và "($p=1$)". Đây là cách viết tắt của $p(\mathrm M\mid\mathrm M,\mathrm{nh})$, và trang không nói dòng nào ứng với $p$ thật. |
| 1-07: kết luận đủ nghĩa | **Làm một phần** | "…cần số cho từng cặp". Tiêu đề 1-08 bây giờ nối thẳng vào cụm này, nên mối nối đã có. Cụm "cặp" vẫn chưa được gọi là cặp trạng thái–hành động. |
| 1-06: thứ tự trong $q_*(\mathrm M,\cdot)$ và nguồn của $\tfrac72$ | **Đã làm, theo cách khác và tốt hơn** | Trang ghi "$\pi_*=\pi_1$: nhanh ở Mát, chậm ở Nóng; $v_*(\mathrm M)=\tfrac72$". Như vậy 1-09 dùng đúng ký hiệu $v_*(\mathrm M)$ đã nêu. |
| 1-06: nói hai lượt là của Bài 05 | **Đã làm** | Dòng đầu bây giờ là "Hai lượt của Bài 05 từ Mát". Mới xuất hiện lỗi dàn trang: xem mục 5. |
| 1-08: tiêu đề nối với 1-07 | **Đã làm, tốt** | Tiêu đề mới: "Câu hỏi: chọn tham lam theo số của từng cặp". |
| 1-08: nói rõ ô ghi gì | **Đã làm** | Câu "Ô: thưởng trung bình của cặp." có điểm còn bàn: xem mục 5. |
| 1-08: câu hỏi đủ nghĩa | **Làm một phần** | Cụm "lần đầu được chậm" quá ngắn. Câu hỏi bỏ mất "ở Mát" và ý "hai ô bằng nhau". |
| 1-05: chú thích hình phải | **Đã làm** | Có câu "Chỉ thấy nhánh đã chọn." Câu này đang tính vào số âm tiết. |
| 1-05: phi ví dụ vi phạm đúng một thuộc tính | **Chưa làm** | Hình vẫn tô vàng hai chỗ: "cố định" và "bảng $V\approx v_\pi$". |
| 1-03: tên mới và quan hệ tổng quát–riêng | **Làm theo cách khác, còn lỗi** | Các tên chưa giải thích đã được bỏ (ε-tham lam, ε-mềm, học theo/khác chính sách). Nhưng mục 1 vẫn cụt. Mục 4 thành "Phân biệt dữ liệu tự sinh và dữ liệu cũ": cách nói này lệch nghĩa (mục 5), và mục 2 vẫn chưa nói tham lam là trường hợp ε = 0. |
| 1-02: hạ số ký hiệu nội dòng xuống 4; sửa bước nhảy $Q_V\to Q_{v_\pi}$ | **Chưa làm** | Trang vẫn có 6 ký hiệu khác nhau. |
| 1-04: nhãn "học giá trị thăm dò"; ô giới hạn đầu; danh sách một cột | **Chưa làm** | |
| 1-10: thay cột "Lưu giá trị"; giải thích DQN, "mã hóa ô xếp" | **Chưa làm** | |
| 1-09 | Không cần sửa | Vẫn tốt. |

**Tóm lại:** cả hai điểm trừ nặng của vòng trước ở 1-07 (mất $\alpha$; mâu thuẫn với $\pi_1$) đã được sửa, và 1-06 nối số với 1-09 rất gọn. Các việc còn lại:

- 1-02, 1-04, 1-10 chưa sửa;
- 1-03 sửa theo hướng bỏ tên, nhưng mục 4 mới lại nói lệch về học khác chính sách.

---

## 2. Kể lại như sinh viên

### 2.1. Ý đồ của phần này

Bài 05 cho em đánh giá một chính sách **cố định** từ các lượt chơi mà không cần hàm động lực $p$ (1-02, khung phi ví dụ ở 1-05). Muốn đổi sang chính sách tốt hơn bằng cách chọn tham lam theo bảng $V$ thì phải tính một tổng có $p$ (1-02). Ở xe đua, cùng một bảng $V$, đổi $p$ là đổi luôn hành động được chọn (1-07).

Bài toán của bài này là tìm một chính sách có giá trị gần $v_*$, chỉ từ các lượt tác tử tự sinh, không có $p$ (1-05). Mạch đi theo thứ tự sau:

1. nhắc lại (1-02);
2. bài toán (1-05);
3. ví dụ xe đua bị che xác suất (1-06);
4. ứng dụng có nguồn (1-10);
5. trở ngại thứ nhất: bảng $V$ không đủ, cần số cho từng cặp (1-07);
6. trở ngại thứ hai: có số theo cặp mà chỉ chọn tham lam thì kẹt ở luôn chậm (1-08, 1-09);
7. câu hỏi trung tâm (1-11).

### 2.2. Các phương pháp xuất hiện

**(a) Đánh giá chính sách bằng Monte Carlo hoặc TD(0)** (nhắc lại ở 1-02)
- *Ý tưởng:* dịch ước lượng giá trị của trạng thái một phần về phía một con số đích.
- *Các bước:*
  - chạy lượt theo chính sách đang có;
  - ở trạng thái vừa ghé, lấy mục tiêu: tổng thưởng chiết khấu tới hết lượt (Monte Carlo), hoặc thưởng một bước cộng giá trị hiện có của trạng thái kế đã nhân hệ số chiết khấu (TD(0));
  - cộng vào ước lượng cũ một phần (bước học) của độ lệch.
- *Vì sao hợp bài toán:* không dùng $p$.
- *Giới hạn:* chỉ đo một chính sách cố định (khung phi ví dụ ở 1-05).
- Kể được từ trang. Trong mạch không có dòng nào thay số vào công thức này; hai số trên lá ở 1-07 là kết quả của nó sau tám lần cập nhật.

**(b) Cải thiện tham lam theo bảng $V$** (1-02, minh họa ở 1-07)
- *Ý tưởng:* chấm mỗi hành động bằng thưởng của nó cộng giá trị trung bình của nơi đến, rồi chọn hành động có điểm lớn nhất.
- *Vì sao không dùng được:* "trung bình nơi đến" lấy theo $p$. Ở 1-07, với $p$ thật ($\tfrac12$, $\tfrac12$) thì chọn chậm ($1{,}36>0{,}35$); nếu nhánh nhanh luôn về Mát thì chọn nhanh ($2{,}36$).
- *Khác (a):* (a) chỉ đo, còn (b) đổi được chính sách nhưng cần mô hình.
- Kể được. Câu "khác $\pi_1$; $V$ mới học hai lượt" gỡ được thắc mắc vì sao tham lam lại chọn chậm. Em vẫn phải tự hiểu rằng "($p=\tfrac12$)" nghĩa là xác suất nhánh nhanh ở lại Mát.
- Ảnh trạng thái cuối chỉ còn lớp 2 (1 và 0, chọn nhanh), còn chú giải "?: xác suất bị che" không ứng với vòng nào trên hình. Nếu xem lại bản tĩnh thì **không rút ra được từ trang chiếu (L06-1-07)** lớp nào là $p$ thật.

**(c) Chọn tham lam theo ô của từng cặp** (1-08, 1-09)
- *Ý tưởng:* mỗi cặp (trạng thái, hành động) giữ một ô, luôn chọn ô lớn nhất.
- *Các bước:*
  - hai ô ở Mát bằng 0, lần đầu rút được chậm;
  - nhận +1, ô chậm thành 1;
  - từ đó ô chậm luôn lớn hơn, nhánh nhanh không được thử, ô nhanh mãi bằng 0;
  - xe kẹt ở luôn chậm, giá trị $2<\tfrac72$.
- *Vì sao nêu:* nó vá trở ngại của (b), vì số gắn với hành động nên không cần $p$. Nhưng nó cho thấy phải thử cả hành động chưa chọn.
- *Khác (b):* không cần $p$, nhưng không thăm dò.
- Kể được. Em hiểu "ô" là trung bình thưởng **một bước**. Em chưa biết đó có phải "số cho từng cặp" mà 1-07 đòi hay chỉ là bản rút gọn (xem 1-08 ở mục 5).

**(d) Monte Carlo với ε-tham lam, Sarsa, Q-learning** (chỉ có tên ở 1-03, 1-04, 1-10)
- Nhờ hình 1-04 em biết thứ tự và giới hạn mở ra từng khối:
  - tham lam bị kẹt → Monte Carlo;
  - chờ hết lượt → Sarsa;
  - ε cố định → Q-learning.
- 1-03 mục 2 cho em hiểu "thử đều với xác suất ε".
- Các tên và cụm sau thì em không hiểu: "ε-tham lam" (ô 1-04, ô DQN ở 1-10), "khác chính sách", "mục tiêu cực đại", "học giá trị thăm dò" (1-04), "DQN", "mã hóa ô xếp", "Sarsa một bước", "2 187 trạng thái" của một bài toán vốn liên tục (1-10). **Không rút ra được từ trang chiếu (L06-1-04, L06-1-10).**
- 1-03 mục 4 khiến em nghĩ "học khác chính sách" là "học từ dữ liệu cũ". Sang 4-03 em sẽ ngạc nhiên vì Q-learning trong bài vẫn học từ dữ liệu tự sinh. **Hiểu sai do L06-1-03.**

### 2.3. Các công thức chính

- **$V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (1-02)
  - $V(s)$ là ước lượng cũ; $Y$ là mục tiêu; $Y-V(s)$ là độ lệch; $\alpha$ là bước học.
  - $Y=G_t$: lợi tức tới hết lượt. $Y=R_{t+1}+\gamma V(S_{t+1})$: thưởng một bước cộng giá trị chiết khấu của trạng thái kế.
  - Kể được, nhưng thiếu một dòng thay số từ xe đua.
- **$Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$, rồi $\pi'(s)\in\arg\max_a$** (1-02, thay số ở 1-07)
  - $r$ là thưởng của hành động; $\gamma=\tfrac12$ làm nhẹ tương lai; tổng có $p$ là giá trị trung bình của nơi đến (đây là chỗ cần mô hình); $\arg\max$ chọn hành động.
  - Dòng thay số ở 1-07 đủ từng số hạng.
  - Dòng thứ hai ở 1-02 đổi sang $Q_{v_\pi}$ mà không nói $V=v_\pi$. **Phải đoán (L06-1-02).**
- **$G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$** (1-06)
  - Mỗi thưởng nhân $\gamma^k$ theo độ trễ.
  - Kể được.
- **$v_{\pi_{\mathrm{ch}}}(\mathrm M)=1+\tfrac12+\tfrac14+\dots=2<\tfrac72=v_*(\mathrm M)$** (1-09)
  - Giá trị của luôn chậm là +1 mãi, chiết khấu dần. Hiệu với $v_*(\mathrm M)$ là cái giá của việc kẹt.
  - $\tfrac72$ được trích ở 1-06 như một kết quả đã biết. Kể được.

**Những chỗ cần sửa trước:**
- 1-03 mục 4 (dễ hiểu sai);
- 1-04 và 1-10 (tên chưa giải thích);
- 1-07: trạng thái cuối của hình và nhãn "thật";
- 1-02: bước nhảy $Q_V\to Q_{v_\pi}$.

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | 1-05 | Có giả thiết, đầu vào, đầu ra, và phi ví dụ bằng hình. Đầu ra chưa nêu tên $\pi_*$. |
| 2. Ví dụ | 1-06 | Đúng ví dụ chung: xe đua, $\gamma=\tfrac12$, hai lượt của Bài 05. |
| 3. Ứng dụng có nguồn | 1-10 | Đúng chỗ, có nguồn. Cột "Lưu giá trị" không nối với định nghĩa ở 1-05. |
| 4. Tính chất | Mầm ở 1-07, 1-09; chính thức ở 2-01–2-09 | Đủ ba tính chất: cần $q$ thay $v$; phải thăm dò; cải thiện trong lớp ε-mềm. 2-02 và 2-03 lặp lại số liệu của 1-07 và 1-09 (Câu hỏi cho tác giả). |
| 5. Ý tưởng và một cập nhật tính tay | 2-10, 2-11 | Đạt. |
| 6. "Thuật toán." | 2-12 | Có hàm con có tên. |
| 7. Chạy tay hiện dần | 2-13, 2-14 | Đứng ngay sau listing. |
| 8. Cài đặt | 2-15 | Không có mã. |
| 9. Đánh giá | 2-16–2-19 | Có điểm dừng với ε cố định, GLIE, câu "Với GLIE, học phần không nêu định lý", chệch, phương sai, chi phí. |
| 10. Cải tiến | Mạch 3 (giới hạn $4/\varepsilon=8$ bước), mạch 4 (giới hạn $\tfrac{33}{17}>\tfrac{30}{17}$) | Vòng rút gọn đủ. Điều kiện hội tụ của Sarsa (GLIE, Robbins–Monro) và Q-learning (độ phủ, Robbins–Monro) đúng như yêu cầu. Q-learning không bị nói là hơn Sarsa khi không kèm điều kiện (4-10, 5-04). |
| Bài tập | 2-21, 3-12, 4-14; bài tập tổng hợp 4-15–4-17 có lời giải, ở cuối mạch 4 | Đúng chỗ. |

Thứ tự trang trong mạch 1 khớp NT-RL-14: bài toán → ví dụ → ứng dụng → mầm tính chất → câu hỏi trung tâm. Ở mạch 1, tôi không thấy chỗ nào lệch trình tự để trừ điểm "Mạch dẫn dắt".

---

## 4. Kiểm yêu cầu chung (phạm vi mạch 1)

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | Đạt (1-01). |
| Giới hạn Bài 05 để lại | Đạt: "chính sách cố định" ở khung phi ví dụ 1-05; "cải thiện cần $p$" ở 1-02 và 1-07. |
| Bài toán tìm $\pi_*$ | Gần đạt. 1-05 ghi "chính sách có giá trị gần $v_*$" mà không nêu $\pi_*$; $\pi_*$ chỉ xuất hiện ở câu Lưu ý của 1-06. |
| Khung khái niệm cho "điều khiển phi mô hình" | Có định nghĩa, phi ví dụ (1-05), ví dụ (1-06), liên hệ thực tế (1-10), tính chất (1-07, 1-09). Phi ví dụ còn tô vàng hai chỗ, nên chưa thấy rõ nó vi phạm đúng một thuộc tính. |
| Quan hệ tổng quát–riêng | **Chưa đạt ở 1-03.** Mục 4 đặt "dữ liệu tự sinh" và "dữ liệu cũ" thành hai loại rời nhau, và đổi trục phân biệt từ "chính sách nào" sang "dữ liệu mới hay cũ". Mạch 2 (2-05) và mạch 4 (4-02) nói đúng quan hệ, nên mục tiêu ở 1-03 đang lệch với chính bài. |
| Câu đủ nghĩa, không cụm cụt | Còn ở 1-03 mục 1 ("chưa đủ" để làm gì); 1-04 ("học giá trị thăm dò"); 1-08 ("lần đầu được chậm"). |
| Tên giải thích ở lần dùng đầu | Còn "ε-tham lam", "khác chính sách", "mục tiêu cực đại" (1-04); "DQN", "mã hóa ô xếp", "Sarsa một bước" (1-10). |
| Nhãn trong danh sách được phép | Ba nhãn giả: "Ô:" (1-08), "$p$ thật:" (1-07), "ch: … nh: …" (1-06). Nên viết thành câu, hoặc dùng "Ký hiệu:". |
| Không mã nội bộ hay huy hiệu số | Đạt. |
| Ranh giới với Bài 02–05 | Đạt: chỉ nhắc lại, không định nghĩa lại. |
| Mật độ | **1-02 có 6 ký hiệu nội dòng khác nhau** ($p$, $V$, $Y$, $\alpha$, $m(s)$, $v_*$), vượt trần 4; $m(s)$ chưa được dùng trong mạch 1. 1-05 khoảng 39–41 âm tiết, 1-07 khoảng 40, 1-10 khoảng 40: cả ba sát trần. |

---

## 5. Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: chỗ có thể làm hiểu sai

**L06-1-03: sửa mục 4 và mục 1, nêu quan hệ tổng quát–riêng** (Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán. Trang Mục tiêu có trần 80; hiện khoảng 52 âm tiết.)

- Mục 4 "Phân biệt dữ liệu tự sinh và dữ liệu cũ" làm sinh viên tưởng học khác chính sách là học từ dữ liệu cũ. Thực ra trục phân biệt là chính sách sinh dữ liệu khác chính sách được học: Q-learning ở 4-06, 4-07 vẫn chạy trên lượt tự sinh. Đổi thành: **"Phân biệt chính sách sinh dữ liệu với chính sách được học; trùng là trường hợp riêng."** (khoảng 17 âm tiết, vừa một dòng).
- Mục 1: **"Giải thích vì sao thiếu mô hình, bảng giá trị trạng thái không đủ để chọn."** (16 âm tiết).
- Mục 2: gọi đúng tên ngay ở lần đầu, để ô của 1-04 có điểm tựa: **"Tính xác suất chọn của chính sách ε-tham lam: thử đều với xác suất ε; ε = 0 là tham lam."** (khoảng 19 âm tiết).
- Mục 3: **"Chạy tay điều khiển Monte Carlo, Sarsa và Q-learning."** Chữ "điều khiển" tách thuật toán này khỏi Monte Carlo dự đoán của Bài 05.
- Tổng sau khi sửa khoảng 75 âm tiết, dưới trần 80, vẫn 5 mục, mỗi mục một dòng.

**L06-1-07: để trạng thái cuối mang cả hai lớp, gắn nhãn "thật"** (Trực quan hóa; Liên kết ví dụ–toán. Trang có khoảng 40 âm tiết, nên chỉ sửa trong công thức hiển thị và trong nhãn hình ≤ 5 âm tiết.)

- Trong công thức hiển thị (phần này không tính âm tiết):
  - đổi "($p=\tfrac12$)" thành $\bigl(p(\mathrm M\mid\mathrm M,\mathrm{nh})=\tfrac12,\ \text{thật}\bigr)$;
  - đổi "($p=1$)" thành $\bigl(\,\cdot=1,\ \text{môi trường khác}\bigr)$.
- Ở trạng thái cuối, hình đang mất lớp 1. Nên giữ cả hai thẻ quyết định trên cây:
  - trên nhánh chậm, thẻ mờ **"$p$ thật: chọn"**;
  - trên nhánh nhanh, thẻ tô vàng **"$p=1$: chọn"**;
  - cạnh hai vòng 1 và 0, giữ chữ nhỏ ½, ½ màu xám, gạch ngang.

  Như vậy bản tĩnh vẫn kể được đủ ý "đổi $p$ thì đổi lựa chọn".
- Đổi chú giải "?: xác suất bị che" thành **"vòng: xác suất bị che"**, vì ở trạng thái cuối không còn dấu hỏi nào.
- Câu giữa: **"Với $p$ thật vẫn chọn chậm, khác $\pi_1$, vì $V$ mới học hai lượt."** Câu này thêm khoảng 2 âm tiết. Bù bằng cách rút câu Kết luận thành **"Kết luận: thiếu $p$, cùng $V$ không chọn được; cần số cho từng cặp."**

### Ưu tiên 2: gọi đúng tên, nối số liệu

**L06-1-10: thay cột "Lưu giá trị" bằng cột ánh xạ vào bài toán** (Trực quan hóa; tên giải thích ở lần đầu)

- Đổi cột thành **"Trạng thái · hành động · thưởng"**, mỗi ô ≤ 5 âm tiết nên không tính âm tiết:
  - tàu lượn: "gió · nghiêng · lên cao";
  - bộ nhớ DRAM: "hàng đợi · lệnh · đọc ghi";
  - Atari: "khung hình · nút · điểm";
  - Lunar Lander: "tọa độ · lệnh · hạ cánh".
- Dòng Atari: viết **"Atari; DQN: Q-learning với mạng nơ-ron"**.
- Dòng Lunar Lander: ghi **"rời rạc hóa"** cạnh "bài thực hành", để con số 2 187 có nghĩa.
- Bỏ "một bước" sau Sarsa, và bỏ "mã hóa ô xếp".
- Bỏ cột cũ trả lại khoảng 14 âm tiết; các thêm mới tốn khoảng 9. Trang về khoảng 35.
- Lợi ích: mỗi hàng khớp với "Đầu vào" của 1-05 (lượt tự sinh, không có $p$), đúng câu dẫn đầu trang.

**L06-1-02: hạ ký hiệu nội dòng xuống 4; bỏ bước nhảy $Q_V\to Q_{v_\pi}$; thêm một dòng thay số** (Mật độ; Liên kết ví dụ–toán)

- Câu nhắc lại thứ hai: **"Nhắc lại: cải thiện tham lam lại cần hàm động lực:"** (bỏ "theo $V$" và "$p$").
- Bỏ "số hành động $m(s)$" khỏi dòng Ký hiệu; ký hiệu này dùng lần đầu ở 2-04. Trang còn 4 ký hiệu: $p$, $Y$, $\alpha$, $v_*$.
- Dòng thứ hai của khối công thức: $\pi'(s)\in\arg\max_a Q_V(s,a);\quad V=v_\pi\ \Rightarrow\ v_{\pi'}\ge v_\pi$.
- Thêm một dòng vào khối công thức thứ nhất, để số vẫn là 2 công thức hiển thị: $\text{lượt 1 của Bài 05, TD(0):}\ V(\mathrm M)\leftarrow0+\tfrac12\bigl[2+\tfrac12\cdot0-0\bigr]=1$.

  Dòng này cho phép kể lại từng số hạng của công thức cập nhật bằng số. Nó cũng là bước đầu của chuỗi dẫn tới $\tfrac{93}{128}$ ở 1-07.

**L06-1-05: phi ví dụ vi phạm đúng một thuộc tính; nêu $\pi_*$** (Trực quan hóa; khung khái niệm)

- Thuộc tính bị vi phạm là **đầu ra**. Vậy:
  - chỉ tô vàng "bảng $V\approx v_\pi$" ở khung phải và "chính sách tốt" ở khung trái;
  - thẻ "cố định" để nền trắng;
  - mũi tên tô vàng "đổi khi học" ở khung trái đã đủ để nói chính sách bên trái đổi được.
- Đầu ra: **"$\pi_*$, hay chính sách có giá trị gần $v_*$."** Trang có 4 ký hiệu nội dòng, vẫn trong trần.
- Chuyển "Chỉ thấy nhánh đã chọn." vào trong hình thành nhãn tiêu đề (5 âm tiết, không tính). Việc này bù cho phần thêm ở dòng Đầu ra và đưa trang về khoảng 36 âm tiết.

**L06-1-06: dàn trang cột phải** (Trực quan hóa)
- Trong ảnh, "$v_*(\mathrm M)=$" nằm cuối dòng, còn "$\tfrac72$." rơi xuống dòng riêng; "ch:" và "chậm" cũng bị tách dòng.
- Giữ $v_*(\mathrm M)=\tfrac72$ trong một khối KaTeX không ngắt dòng.
- Chuyển "ch: chậm, nh: nhanh" thành chú giải ngay dưới tiêu đề bảng lượt, hoặc thành nhãn hình: **"ch = chậm · nh = nhanh"** (4 âm tiết, không tính).

### Ưu tiên 3: tinh chỉnh

**L06-1-04** (Từ lý thuyết đến thuật toán)
- Đổi ô giới hạn thứ nhất thành **"cần số từng cặp; tham lam bị kẹt"**. Cách ghi này khớp hai trở ngại ở 1-07 và 1-09. Nên đồng bộ với "cần giá trị từng cặp" ở 5-01.
- Đổi ô thứ ba thành **"ε cố định: Sarsa học giá trị khi còn thăm dò"**. Trang Nội dung có trần 80.
- Trong khối Q-learning, đổi "khác chính sách" thành **"học tham lam, chạy thăm dò"**.
- Xếp danh sách năm mạch thành một cột: mục 4 đang gãy dòng.

**L06-1-08**
- Câu "Ô: thưởng trung bình của cặp." đang dùng nhãn giả. Đổi thành **"Mỗi ô ghi thưởng một bước trung bình của cặp."** Thêm chữ "một bước" để sinh viên không tưởng đó là $q$: ở 2-02, ô được ước lượng bằng lợi tức.
- Câu hỏi: **"Câu hỏi: ở Mát luôn chọn ô lớn nhất; lần đầu hai ô bằng nhau, rút được chậm. Khi nào lái nhanh?"**
- Trang hiện khoảng 25 âm tiết, sau khi sửa khoảng 33.

**L06-1-09:** không cần sửa. Hình ba lớp, ba dòng loại phương án và dòng $2<\tfrac72=v_*(\mathrm M)$ đã khớp với nhau.

---

## 6. Câu hỏi cho tác giả

1. **Lặp số liệu giữa mạch 1 và mạch 2.** 1-07 và 1-09 làm mầm tính chất. Sau đó 2-02 lặp lại $\tfrac{93}{128}$, $-\tfrac{117}{16}$, còn 2-03 lặp lại "ô chậm thành 1, ô nhanh mãi 0" và "$2<\tfrac72$". Deck đang ở trần 72 trang. Nếu gộp 2-03 vào 2-02, hoặc cho 2-03 chỉ dẫn ngược về 1-09, thì được thêm một trang trống, đủ để tách 1-07 (hiện đang sát trần âm tiết). Không trừ điểm.
2. **Ký hiệu nội dòng đếm theo ký hiệu khác nhau hay theo số lần xuất hiện?** 1-07 có 4 ký hiệu khác nhau nhưng 8 lần xuất hiện. Tôi đếm theo ký hiệu khác nhau. Không trừ điểm.
3. **Trang Mục tiêu và Nội dung có phải giải thích tên ở lần dùng đầu không?** Đề xuất ở 1-03 và 1-04 giả định là có. Nếu không, các điểm "không rút ra được" ở 1-04 chỉ còn là góp ý.
4. **Mạch mở đầu không có trang tiêu đề với dòng khóa.** Thêm trang này thì vượt trần 72. Không trừ điểm.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: từ 1-02, 1-05, 1-07, 1-09 sinh viên kể lại được giới hạn của Bài 05, bài toán và hai trở ngại, và mâu thuẫn ở 1-07 đã được gỡ. Mục Kể lại vẫn còn chỗ không rút ra được ở 1-04 và 1-10, và mục 4 của 1-03 nói lệch nghĩa. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả bài toán và hai cách làm thô (tham lam theo $V$, tham lam theo ô) đều kể được bằng lời kèm lý do. Các tên của khối sau (ε-tham lam ở 1-04, DQN, "mã hóa ô xếp" ở 1-10) chưa có nghĩa trên trang. |
| Mạch dẫn dắt | 9 | Mốc 9: thứ tự đúng NT-RL-14 (bài toán → ví dụ → ứng dụng → mầm tính chất → câu hỏi trung tâm); mỗi chỗ chuyển đều có câu nối, kể cả 1-07 → 1-08 nay đã nối bằng tiêu đề; phần còn lại chỉ là tinh chỉnh nhãn ở 1-04. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình 1-05, 1-07, 1-09 mang ý chính. Trạng thái cuối của 1-07 mất lớp "$p$ thật", hình 1-10 chưa cho thấy mỗi hệ khớp với bài toán, và cột phải 1-06 bị ngắt dòng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $Q_V$, $G_0$, $v_{\pi_{\mathrm{ch}}}$ có dòng thay số, $\alpha$ đã trở lại. Công thức cập nhật ở 1-02 chưa có dòng thay số, bước $Q_V\to Q_{v_\pi}$ phải đoán, và "($p=\tfrac12$)" chưa nói là xác suất nào. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: hai kết luận chính có trực giác trên hình và dòng tính (hai giá trị $p$ cho hai lựa chọn; $2<\tfrac72$); câu "$V$ mới học hai lượt" giải thích vì sao lựa chọn khác $\pi_1$. Chỉ còn tinh chỉnh chữ "vì". |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: 1-04 nối mỗi giới hạn với khối sau và có "ε cố định". Ô giới hạn đầu thiếu trở ngại "cần số từng cặp" của 1-07 (lệch với 5-01), còn "học giá trị thăm dò" là cụm cụt. |
