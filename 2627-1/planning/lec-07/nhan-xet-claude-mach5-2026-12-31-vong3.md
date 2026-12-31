# Nhận xét của Claude CLI (thay Codex): mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 12 trang (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Q-learning bán gradient và bộ ba bất ổn" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/5

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với hai bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 05–06 để lại: các phương pháp dạng bảng lưu một số cho mỗi trạng thái hay mỗi cặp, nên không dùng được khi không gian trạng thái lớn hay liên tục, và không khái quát sang trạng thái chưa gặp;
- hai bài toán: dự đoán $v_\pi$ bằng hàm có tham số $\hat v(s,\mathbf w)$, và điều khiển với $\hat q(s,a,\mathbf w)$;
- ví dụ chung là xe đua dưới chính sách chọn đều, $\gamma=\tfrac12$, một đặc trưng $x=(1;2)$, hai lượt của Bài 05;
- ứng dụng thực tế có nguồn.

Phần lõi:
- **Bài toán dự đoán:** Monte Carlo gradient đi vòng đủ các bước 4–8 (mục tiêu $\overline{\mathrm{VE}}$ với $\mu$ → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá: điểm tới là cực tiểu của $\overline{\mathrm{VE}}$). TD(0) bán gradient là cải tiến đi vòng rút gọn: giới hạn của Monte Carlo nêu bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng lượt → kết quả (điểm cố định TD, $\mathbf A\mathbf w=\mathbf c$, tỉ số $\overline{\mathrm{VE}}$) và đánh giá.
- **Bài toán điều khiển:** Sarsa bán gradient đi vòng đủ; Q-learning bán gradient là cải tiến đi vòng rút gọn, kèm phản ví dụ phân kỳ và bộ ba bất ổn.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": dạng bảng là xấp xỉ tuyến tính với đặc trưng chỉ thị; gộp trạng thái là trường hợp riêng của đặc trưng tuyến tính;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới với Bài 05–06:
- Chỉ nhắc lại $v_\pi$, $q_\pi$, Monte Carlo, TD(0), Sarsa, Q-learning dạng bảng, bước học; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: TD bán gradient tuyến tính hội tụ khi học theo chính sách với $\mu$ là phân phối của chính sách đang đánh giá; hướng TD không là gradient của $\overline{\mathrm{VE}}$; cận sai số (9.14) chỉ cho bài toán liên tục; Q-learning bán gradient không có bảo đảm hội tụ tổng quát.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc đủ 12 trang và tính lại mọi con số. Báo cáo đầy đủ ở dưới.

# Nhận xét bản sau chỉnh sửa: mạch 5 "Q-learning bán gradient và bộ ba bất ổn" (L07-5-00 … L07-5-11)

Tôi đọc 12 ảnh trong `trang/` theo thứ tự, dùng `mach.md` để đọc công thức và `cac-mach-khac.md` để biết sinh viên đã học gì. Khi ảnh và `mach.md` khác nhau, tôi theo ảnh. Ví dụ: nhãn trên hàng 2 của hình L07-5-04 trong ảnh là "Sarsa, đồng hạng: lệch", còn `mach.md` ghi "Sarsa: không nhất quán".

**Các con số đều đúng.** Tôi đã tính lại:
- Bảy hàng chạy tay ở L07-5-03, gồm $-\tfrac{193}{16}$, $\tfrac{51}{64}$, $-\tfrac{781}{256}$, $-\tfrac{499}{128}$.
- Ở L07-5-04:
  - $\mu_b=(\tfrac56;\tfrac16)$ đúng, vì giải phương trình số lần ghé với hành vi $b$ cho $\eta_b=(20;4)$.
  - $\mathbf c_1=\tfrac78$, $\mathbf A_{11}=\tfrac58$, $w_{\mathrm{ch}}=\tfrac75$.
  - $w_{\mathrm{nh}}=-\tfrac{19}{36}$ với hành vi $\varepsilon=\tfrac12$; $(\tfrac54;-\tfrac{179}{112})$ với hành vi chọn đều.
- $\tfrac98$, $-4\alpha w$, $5-2\gamma$ ở L07-5-05 và L07-5-06.
- $(\tfrac98)^{19}\approx9{,}37$, $(\tfrac98)^{20}\approx10{,}55$, $\mathbf A=\tfrac74$, $\tfrac9{16}$ ở L07-5-11.

**Trần trang.** Cả bài vẫn là 10 + 17 + 13 + 12 + 12 + 8 = 72 trang, đúng trần. Mọi đề xuất dưới đây sửa trong các trang hiện có.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, Sarsa bán gradient với $\varepsilon=\tfrac12$ dừng ở $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$. Đó là giá trị của chính sách còn thăm dò, trong khi lúc khai thác tác tử chạy chính sách tham lam. Mạch này đổi mục tiêu Sarsa thành mục tiêu cực đại, gọi là Q-learning bán gradient, để học giá trị tham lam ngay từ dữ liệu thăm dò. Mạch chạy tay thuật toán, tìm điểm dừng $w_{\mathrm{ch}}=\tfrac75$ và nói rằng không có bảo đảm hội tụ chung. Sau đó mạch tách nguyên nhân: bỏ cực đại, giữ chính sách đích cố định và xét một mảnh hai trạng thái. Trên mảnh này TD(0) khác chính sách phân kỳ khi $\gamma>\tfrac12$. Từ đó mạch gọi tên bộ ba bất ổn và xếp các thuật toán theo ba yếu tố.

Chỗ phải đoán:
- Vì sao "$w_{\mathrm{ch}}$ lớn hơn của Sarsa" nghĩa là gần giá trị tham lam hơn. Trang không có giá trị tham chiếu nào để so. **Không rút ra được từ trang chiếu (L07-5-04).**
- Số $\tfrac{743}{729}$ không xuất hiện ở mạch 4, nơi chỉ ghi $1{,}019$. Sinh viên phải tự nhận ra hai số là một (L07-5-01).
- "Mảnh" là gì và nó liên quan gì đến xe đua. **Không rút ra được từ trang chiếu (L07-5-05).**

### 2. Các phương pháp

**Q-learning bán gradient (L07-5-01 → L07-5-04)**

*Ý tưởng:* như Sarsa bán gradient, nhưng mục tiêu dùng giá trị của hành động tốt nhất ở trạng thái kế, thay cho giá trị của hành động kế đã chọn.

*Các bước bằng lời:*
1. Quan sát trạng thái đầu.
2. Chọn hành động ε-tham lam theo tham số hiện tại, thực hiện nó, nhận phần thưởng và trạng thái kế.
3. Tính mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu là phần thưởng. Nếu không, mục tiêu là phần thưởng cộng chiết khấu nhân giá trị ước lượng lớn nhất ở trạng thái kế.
4. Sửa khối tham số của hành động vừa làm, một lượng tỉ lệ với hiệu "mục tiêu trừ ước lượng".
5. Quay lại bước 2. Hành động kế được chọn bằng tham số vừa sửa. Hình hai chuỗi khối ở L07-5-02 cho thấy thứ tự "mục tiêu → cập nhật → chọn kế", và L07-5-03 ghi "chạy thật thì hành động kế chọn theo $w$ vừa sửa".

*Vì sao giải được vấn đề:* mục tiêu không phụ thuộc lần thăm dò kế tiếp. Hình nhánh ở L07-5-01 cho thấy cùng một chuyển nhưng Q-learning có mục tiêu $\tfrac{21}8$ còn Sarsa có $\tfrac52$, vì Sarsa lấy nhánh "kế thăm dò". Nhãn nhánh và dấu "≠" làm ý này rõ.

*Khác Sarsa ở đâu:* không cần hành động kế để tính mục tiêu. Dữ liệu sinh từ hành vi ε-tham lam $b$, còn đích là tham lam, nên đây là học khác chính sách. Ý "học khác chính sách" chỉ lộ ra ở tiêu đề L07-5-04; L07-5-01 và L07-5-02 chưa nói.

*Điểm dừng (L07-5-04):*
- Cách tìm điểm dừng thì kể lại được, nhờ hình bốn khối giống L07-4-09: giả sử đích là $\pi_{\mathrm{ch}}$, tính tỉ lệ ghé của hành vi, giải $\mathbf A w=\mathbf c$ (hàng chậm chỉ chứa $w_{\mathrm{ch}}$), rồi kiểm tham lam của kết quả có trùng giả sử không.
- Chỗ không kể lại được:
  - $\mu_b=(\tfrac56;\tfrac16)$ không có đường tính, và số $\tfrac34$ (xác suất chọn chậm của $b$) không được gọi tên trên trang.
  - Hai thừa số $\tfrac12$ và $\tfrac52$ trong $\mathbf A_{11}$ không còn đường tính. Bản trước có dòng "mỗi cặp: $\mu\cdot x(s)[\dots]$"; bản này đã bỏ dòng đó. **Không rút ra được từ trang chiếu (L07-5-04).**
  - Nhãn "Sarsa, đồng hạng: lệch" trên hàng 2. "Đồng hạng" chưa từng xuất hiện, và "lệch" không nói lệch gì. **Không rút ra được từ trang chiếu (L07-5-04).**

**Phản ví dụ: TD(0) khác chính sách trên mảnh hai trạng thái (L07-5-05, L07-5-06)**

*Ý tưởng:* mục tiêu ở $s_1$ là $\gamma\cdot2w$, tức gấp $2\gamma$ lần dự đoán $w$. Khi $2\gamma>1$, mỗi lần kéo $w$ về mục tiêu thì mục tiêu lại bị đẩy xa hơn.

*Các bước bằng lời:*
- Mỗi lần cập nhật chuyển $s_1\to s_2$, $w$ được nhân với $1+\alpha(2\gamma-1)$, bằng $\tfrac98$ khi $\gamma=\tfrac34$.
- Chuyển ra khỏi $s_2$ không bao giờ được cập nhật, nên sai số ở $s_2$ còn nguyên.
- Nếu học theo chính sách, mỗi chuyển được cập nhật một lần. Phần kéo về $-4\alpha w$ của chuyển (2) thắng phần đẩy ra của chuyển (1). Hình hai trục "đẩy ra / kéo về 0", có đánh số (1), (2), kể được ý này.

*Vì sao trả lời được câu hỏi của mạch:* thiếu bảo đảm là thật, kể cả khi đã bỏ cực đại và giữ đích cố định.

*Chỗ không kể lại được:*
- Vì sao học khác chính sách lại "bỏ" một chuyển. Nhãn "hành vi đi, đích bỏ" chỉ nêu hiện tượng.
- Mũi tên đứt ra khỏi $s_2$ ở L07-5-05 không có đích, trong khi L07-5-06 lại cho nó đi vào "kết thúc ∅".
- Vì sao $\gamma$ đổi từ $\tfrac12$ của xe đua sang $\tfrac34$. Lý do (với $\gamma=\tfrac12$ hệ số bằng đúng 1) chỉ xuất hiện ở dòng cuối của L07-5-11 và không nhắc xe đua. **Không rút ra được từ trang chiếu (L07-5-05).**

**Bộ ba bất ổn (L07-5-07, L07-5-08), một khái niệm**
- Định nghĩa đủ nghĩa. Hình Venn gắn mỗi yếu tố với một chi tiết của mảnh. Bảng có hai ví dụ đủ ba yếu tố (một phân kỳ, một có điểm dừng) và hai phi ví dụ, mỗi phi ví dụ thiếu đúng một yếu tố.
- Chỗ vướng: định nghĩa gọi yếu tố thứ nhất là "xấp xỉ hàm", còn bảng gọi là "Dùng chung tham số" và ghi Q-learning dạng bảng là "không". L07-5-02 lại vừa nói "Q-learning dạng bảng là trường hợp riêng", tức bảng cũng là một xấp xỉ hàm. Sinh viên không biết bảng có "xấp xỉ hàm" hay không. Nhãn nhỏ "w chung" trong hình Venn là gợi ý duy nhất. **Không rút ra được trọn vẹn từ trang chiếu (L07-5-07, L07-5-08).**
- Chưa có phi ví dụ nào chỉ thiếu bootstrap.
- Dòng Flappy Bird: "$\lVert w\rVert$ lớn nhất 1 895,1" nói lên điều gì, và "thử nghiệm sơ bộ" là gì, đều không được giải thích (L07-5-08).

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (L07-5-01) | Phần thưởng vừa nhận cộng chiết khấu nhân ước lượng của hành động tốt nhất ở trạng thái kế. Đó là đích để kéo ước lượng của cặp vừa đi | — |
| $w\leftarrow w+\alpha\delta_tx(S_t,A_t)$ (L07-5-01) | Chỉ khối của hành động vừa làm thay đổi, tỉ lệ với sai số | $\delta_t$ chỉ hiểu qua dòng thay số; chấp nhận được vì đã định nghĩa ở mạch 4 |
| $Y_2=2+\tfrac12\max(\tfrac54;1)$, $\delta_2$, $w_{\mathrm{nh}}$ (L07-5-01) | Hình ghi $\tfrac54=2\cdot\tfrac58$ (chậm ở Nóng) và $1=2\cdot\tfrac12$ (nhanh ở Nóng). Số $\tfrac12$ trong $\delta_2$ có nhãn $\hat q(\mathrm M,\mathrm{nh})$ | — |
| $\mu_b\cdot\tfrac34=(\tfrac58;\tfrac18)$, $\mathbf c_1=\tfrac58\cdot1\cdot1+\tfrac18\cdot1\cdot2$ (L07-5-04) | Tỉ lệ ghé cặp chậm nhân phần thưởng (+1) nhân đặc trưng | $\mu_b$ và $\tfrac34$ không có đường tính; hai thừa số "1·1", "1·2" không có nhãn |
| $\mathbf A_{11}=\tfrac58\cdot\tfrac12+\tfrac18\cdot\tfrac52$ (L07-5-04) | Tổng có nhãn cặp $(\mathrm M,\mathrm{ch})$, $(\mathrm N,\mathrm{ch})$ | **Không rút ra được từ trang chiếu:** $\tfrac12=1\cdot(1-\tfrac12\cdot1)$ và $\tfrac52=2\cdot(2-\tfrac12\cdot\tfrac32)$; chỉ số "11" |
| $w_n=(1+\alpha(2\gamma-1))^nw_0$ (L07-5-05) | Mỗi cập nhật nhân $w$ với một hệ số: $2\gamma$ đo mục tiêu đổi theo $w$, 1 đo dự đoán đổi theo $w$. Có dòng thay số $\Rightarrow\tfrac98$ | — |
| (1), (2), (1)+(2) (L07-5-06) | Ở $s_2$, mục tiêu 0 trừ dự đoán $2w$, nhân đặc trưng 2. Cộng hai chuyển được hệ số âm | Không nối với điều kiện $\mathbf A>0$ của định lý TD ở mạch 3 |
| $\mathbf A=\sum\tfrac12x(s)[x(s)-\gamma x(s')]$, $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (L07-5-10) | Mỗi chuyển chiếm tỉ lệ $\tfrac12$ (đã có trong "Gợi ý:"). $\mathbf A>0$ thì kéo $w$ về 0 | — |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-5-00: sửa dòng khóa "thiếu một yếu tố: có định lý" | Đã làm, tốt | "chính sách cố định, thiếu một yếu tố: có định lý hội tụ" khớp với "π cố định" trong bảng L07-5-08 |
| L07-5-01: nói vì sao giá trị thăm dò là giới hạn | Đã làm, cách viết còn nén | "giá trị thăm dò; khai thác lại dùng tham lam" đã đủ ý, nhưng "khai thác lại dùng tham lam" là cụm nén |
| L07-5-01: nhãn hai nhánh, dấu "≠" | Đã làm, tốt | "Q-learning: tốt nhất", "Sarsa: kế thăm dò", có "≠" |
| L07-5-02: chú thích dòng tô | Đã làm, tốt | "▷ dòng tô: khác Sarsa", thêm hình hai chuỗi khối có khối "chọn kế" được tô |
| L07-5-02/5-04: nối hành vi $b$ với $\varepsilon_k$, "chọn đều" là $\varepsilon=1$ | Chưa làm | — |
| L07-5-03: sửa "Ô tô" | Đã làm một phần | Đổi thành "Ô nền vàng: khác cột Sarsa." Ô $Y_t$ vẫn được tô mà không có $Y$ của Sarsa để so; ô $\delta_t$ khác Sarsa thì không tô |
| L07-5-04: đường tính $\tfrac58$, $\tfrac18$, $\tfrac78$ | Đã làm phần lớn, kèm một chỗ lùi | Có $\mu_b\cdot\tfrac34$ và $\mathbf c_1$, và câu "hàng chậm chỉ chứa $w_{\mathrm{ch}}$". Còn thiếu nguồn của $\mu_b$ ($\eta_b=(20;4)$) và của $\tfrac34$. Dòng "mỗi cặp: …" bị bỏ nên $\tfrac12$, $\tfrac52$ mất đường tính |
| L07-5-04: thông điệp cho hàng "chọn đều" | Đã làm một phần | Có nhãn đỏ, nhưng "Sarsa, đồng hạng: lệch" khó hiểu |
| Chuyển L07-5-04 → 5-05 | Đã làm, tốt | "Tách nguyên nhân: bỏ cực đại, giữ đích cố định, xét mảnh hai trạng thái" nêu được lý do |
| L07-5-05: giải thích "mảnh", đích của mũi tên đứt, nhãn cơ chế, "như Mát/Nóng" | Chưa làm | — |
| L07-5-05: biểu đồ bậc thang $w_n$ | Chưa làm | Vẫn chỉ có một bước $(1;2)\to(\tfrac98;\tfrac94)$ |
| L07-5-06: về dưới trần, đánh số (1), (2), đưa ∅ vào hình | Đã làm, tốt | Khoảng 33 âm tiết; hình tự đủ |
| L07-5-06: độ dài mũi tên theo tỉ lệ | Chưa làm | Tinh chỉnh |
| L07-5-08: phi ví dụ chỉ thiếu bootstrap | Chưa làm | — |
| L07-5-08: Flappy Bird thành hình, có nguồn, giải thích "sơ bộ" | Chưa làm | — |
| L07-5-09: làm rõ phương án a, lời giải giải thích phương án sai | Đã làm một phần | a, c đã rõ. Lời giải "Bộ ba: không bảo đảm, không buộc phân kỳ" vẫn là cụm nén, không nói vì sao a, c sai |
| L07-5-10/11: bài tập tổng hợp thật sự | Chưa làm | Vẫn chỉ quanh mảnh; (b) đọc thẳng mệnh đề, (c) trùng (1)+(2) ở L07-5-06 |
| L07-5-11: "$\gamma=\tfrac12$ của xe đua" | Chưa làm | Chỉ ghi "$\gamma=\tfrac12$" |

Tóm lại, các sửa về **dòng khóa, mật độ L07-5-06, nhãn hình L07-5-01 và L07-5-02, và câu chuyển sang mảnh** đã làm tốt. Các sửa ở **L07-5-05 (mảnh), L07-5-08 (phi ví dụ, Flappy Bird) và bài tập tổng hợp** chưa làm. Có một chỗ **lùi** ở L07-5-04: thừa số $\tfrac12$, $\tfrac52$ mất đường tính. Có một chỗ **mới phát sinh**: nhãn "đồng hạng".

---

## Kiểm trình tự (NT-RL-14): cả bài, mười bước, hai bài toán

| Bước | Dự đoán | Điều khiển | Nhận xét |
|---|---|---|---|
| Mở đầu | L07-1-01 → 1-10 | L07-1-06 | Bìa không có câu luận điểm; giới hạn bảng tra ở 1-05; hai bài toán ở 1-06; xe đua $x=(1;2)$, $\gamma=\tfrac12$, hai lượt ở 1-07; ứng dụng có nguồn ở 1-09 |
| 1. Bài toán | 1-06 | 4-01 | Đủ |
| 2. Ví dụ | 1-07 | 4-02 | Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-09 | 4-03 | Đủ; Flappy Bird ở L07-5-08 không ghi nguồn |
| 4. Tính chất | 2-01 → 2-07 | 4-04 | Đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | 2-08 | 4-05 | Đủ |
| 6. Listing | 2-09 | 4-06 | Đủ |
| 7. Chạy tay hiện dần | 2-10 | 4-07 | Đủ |
| 8. Cài đặt | 2-11 | 4-08 | Đủ |
| 9. Đánh giá | 2-12 → 2-14 | 4-09 | Đủ |
| 10. Cải tiến, vòng rút gọn | TD(0), mạch 3 (giới hạn "8 bước") | **Q-learning, L07-5-01 → 5-08** | Xem dưới |
| Câu hỏi / bài tập | 2-15, 2-16; 3-11, 3-12 | 4-10, 4-11; **5-09, 5-10/11** | L07-5-10/11 vừa là bài cuối mạch vừa là bài tổng hợp |

**Vòng rút gọn của mạch 5:**
- Giới hạn của Sarsa nêu bằng một con số ($\tfrac{743}{729}$), ý tưởng và một cập nhật tính tay: L07-5-01 ✓
- Listing có dòng đổi được tô và chú thích: L07-5-02 ✓
- Chạy tay hiện dần: L07-5-03 ✓
- Đánh giá: điểm dừng và "không có bảo đảm hội tụ chung" ở L07-5-04; chi phí $O(dm)$ ở L07-5-02 ✓
- Phản ví dụ phân kỳ: L07-5-05, 5-06 ✓
- Bộ ba bất ổn: L07-5-07, 5-08 ✓
- "Câu hỏi:" ở L07-5-09 ✓; bài tập và lời giải ở L07-5-10, 5-11 ✓

**Chỗ lệch (tính vào "Mạch dẫn dắt"):**
1. **Khung khái niệm của bộ ba chưa đủ.**
   - Thiếu phi ví dụ chỉ thiếu bootstrap.
   - Ví dụ (mảnh) đứng trước định nghĩa. Lỗi này nhẹ, vì phản ví dụ là động cơ của định nghĩa và hình Venn gắn lại hai thứ.
   - Định nghĩa và bảng gọi yếu tố thứ nhất bằng hai tên khác nhau ("xấp xỉ hàm" và "Dùng chung tham số"). Điều này va với câu "trường hợp riêng" ở L07-5-02.
2. **Bài tập tổng hợp không tổng hợp** (L07-5-10/11). Bài không chạm tới Monte Carlo gradient, điểm cố định TD, Sarsa hay xe đua, và tiêu đề không báo đây là bài tổng hợp.
3. **"Câu hỏi:" ở L07-5-09 chỉ kiểm nhắc lại.** Phương án b chép gần nguyên hàng 2 của bảng L07-5-08.

---

## Kiểm các yêu cầu chung

- **Trường hợp riêng:** L07-5-02 có câu "Với đặc trưng chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng" ✓. Câu này lại va với cách định nghĩa ở L07-5-07, như đã nêu.
- **Giả thiết đúng như ghi chú:**
  - "không có bảo đảm hội tụ chung" ở L07-5-04 ✓;
  - "TD(0) bán gradient, π cố định → về $w_{\mathrm{TD}}$" ở L07-5-08 ✓;
  - "Theo chính sách, mỗi chuyển một lần" ở L07-5-06 khớp với điều kiện $\mu$ là phân phối của chính sách đang đánh giá ✓;
  - dòng khóa thứ tư ở L07-5-00 ✓.
- **Ranh giới với Bài 05–06:** học khác chính sách chỉ được nhắc lại bằng "Nhắc lại:"; Q-learning dạng bảng chỉ có một dòng kết quả ✓.
- **Câu chưa đủ nghĩa hoặc cụm cụt:**
  - L07-5-04: "Sarsa, đồng hạng: lệch".
  - L07-5-05: "hành vi đi, đích bỏ".
  - L07-5-09: "Bộ ba: không bảo đảm, không buộc phân kỳ".
  - L07-5-07: "học khác chính sách cập nhật theo phân bố khác với chính sách đích" không nói phân bố của cái gì.
  - L07-5-01: "khai thác lại dùng tham lam".
- **Tên chưa giải thích ở lần dùng đầu:**
  - "mảnh" (L07-5-05);
  - "đồng hạng" (L07-5-04);
  - "thử nghiệm sơ bộ" (L07-5-08);
  - $m$ trong $O(dm)$ (L07-5-02; đã thiếu từ L07-4-06);
  - chỉ số "11" của $\mathbf A_{11}$ (L07-5-04).
- **Mật độ:**
  - L07-5-01 khoảng 39 âm tiết, sát trần 40, nên mọi chữ thêm vào phải kèm chữ bỏ đi.
  - L07-5-06 khoảng 33, L07-5-04 khoảng 34, L07-5-05 khoảng 31.
  - L07-5-02 có 5 ký hiệu nội dòng ($x$, $\varepsilon_k$, $\alpha_k$, $w$, $O(dm)$), vượt trần 4. Bản trước ghi "Đầu vào: như Sarsa bán gradient" thì không vượt.
- **Ví dụ chung (TB25):** mảnh có tính tay đầy đủ với $\gamma=\tfrac34$. Xem mục Câu hỏi cho tác giả.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|
| L07-5-04 | Liên kết ví dụ–toán; Hiểu trực quan | $\mu_b$, $\tfrac34$, $\tfrac12$, $\tfrac52$ không có đường tính | Ghi đường tính vào chính các ngoặc dưới, không thêm công thức hiển thị. Dưới $(\mathrm M,\mathrm{ch})$: "$1\cdot(1-\tfrac12\cdot1)$". Dưới $(\mathrm N,\mathrm{ch})$: "$2\cdot(2-\tfrac12\cdot\tfrac32)$". Khối thứ hai của hình đổi thành "hành vi ε = ½, chậm ¾", nhãn ≤ 5 âm tiết. Sau $\mu_b$ ghi "$=\eta_b/24$, $\eta_b=(20;4)$" |
| L07-5-04 | Ý đồ; Trực quan hóa | "Sarsa, đồng hạng: lệch" khó hiểu; "$w_{\mathrm{ch}}$ lớn hơn" không có mốc so | Đổi nhãn thành "Sarsa, cùng hành vi: không nhất quán" và khối thành "hành vi chọn đều, ε = 1". Thay câu "Mục tiêu nhắm tham lam…" bằng trục số (đề xuất 2) |
| L07-5-07, L07-5-08 | Mạch dẫn dắt (khung khái niệm) | Định nghĩa nói "xấp xỉ hàm", bảng nói "Dùng chung tham số", trong khi bảng tra là trường hợp riêng của xấp xỉ hàm | Định nghĩa: "xấp xỉ hàm có tham số dùng chung giữa các trạng thái". Thêm câu "Đặc trưng chỉ thị không dùng chung, nên bảng tra thiếu yếu tố này." Cột bảng giữ "Dùng chung tham số" |
| L07-5-08 | Mạch dẫn dắt (khung khái niệm) | Thiếu phi ví dụ chỉ thiếu bootstrap | Đề xuất 5 |
| L07-5-05 | Hiểu trực quan; tên ở lần dùng đầu | "Mảnh" chưa giải thích; mũi tên đứt không có đích; nhãn "đích bỏ" không nêu cơ chế; không nói vì sao $\gamma=\tfrac34$ | Đề xuất 3 |
| L07-5-08 | Trực quan hóa; ứng dụng có nguồn | Flappy Bird chỉ là chữ, không nguồn, không nói "$\lVert w\rVert$ lớn" nghĩa là gì | Đề xuất 5 |
| L07-5-10/11 | Mạch dẫn dắt | Bài tổng hợp hẹp, trùng L07-5-05/06 | Đề xuất 7 |
| L07-5-09 | Mạch dẫn dắt | Câu hỏi chỉ kiểm nhắc lại; lời giải là cụm nén | Đề xuất 6 |
| L07-5-06, L07-5-11 | Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán | Phân kỳ không được nối với điều kiện "$\mathbf A$ xác định dương" của định lý TD ở mạch 3 | Ô (c) của L07-5-11 thêm "chỉ (1): $\mathbf A=-\tfrac14<0$, trái giả thiết của định lý TD". Gạch thứ ba ở L07-5-06: "Theo chính sách, mỗi chuyển một lần: (2) thắng (1), $\mathbf A>0$." |
| L07-5-01 | Ý đồ | $\tfrac{743}{729}$ không khớp chữ số $1{,}019$ của mạch 4; "khai thác lại dùng tham lam" nén | Ghi "$\tfrac{743}{729}\approx1{,}019$". Câu đầu: "…: giá trị khi còn thăm dò, nhưng khai thác thì chạy tham lam." Bỏ dòng "$\max_a\hat q$: giá trị kế theo tham lam", vì "Trực quan." đã nói ý đó, để giữ dưới trần 40 |
| L07-5-02 | Mật độ; tên ở lần dùng đầu | 5 ký hiệu nội dòng; $m$ chưa giải thích | "Đầu vào: như Sarsa bán gradient." "Đầu ra: $w$; $O(dm)$ mỗi chuyển, $m$ là số hành động." |
| L07-5-03 | Liên kết ví dụ–toán | Ô $Y_t$ được tô nhưng không có $Y$ của Sarsa để so | Trong ba ô $Y_t$ được tô, thêm số xám nhỏ lấy từ L07-4-07: "(Sarsa $\tfrac52$)", "(Sarsa $-\tfrac32$)", "(Sarsa $-3$)" |

---

## Đề xuất trình bày (theo trang, không thêm trang)

**1. L07-5-01: nối số với mạch 4.** Ghi "$\tfrac{743}{729}\approx1{,}019$" để sinh viên nhận ra ngay điểm dừng của L07-4-09. Hình nhánh đã tốt, giữ nguyên.

**2. L07-5-04: cho sinh viên thấy "lớn hơn" là "đúng hướng".**
- Thay câu "Mục tiêu nhắm tham lam: $w_{\mathrm{ch}}$ lớn hơn của Sarsa" bằng một trục số ngang cho $\hat q(\mathrm M,\mathrm{ch})$, có ba vạch:
  - $1{,}02$, nhãn "Sarsa, ε = ½";
  - $1{,}4$, nhãn "Q-learning";
  - $2$, nhãn "giá trị thật của $\pi_{\mathrm{ch}}$".
- Dưới vạch 2 ghi dòng kết quả "chậm mãi ở Mát: $1+\tfrac12+\tfrac14+\dots=2$". Sinh viên tự kiểm được, vì ở Mát hành động chậm cho +1 và giữ nguyên ở Mát.
- Hình cho thấy Q-learning nhắm về giá trị tham lam, còn Sarsa bị kéo xuống vì tính cả rủi ro thăm dò.
- Kèm các sửa đường tính trong bảng điểm trừ ($\tfrac12$, $\tfrac52$, $\tfrac34$, $\eta_b$) và nhãn hàng 2 "Sarsa, cùng hành vi: không nhất quán".

**3. L07-5-05: biến mảnh thành một phần của xe đua và vẽ quá trình.**
- Hai nút ghi "$s_1$ (như Mát)", "$s_2$ (như Nóng)". Bao hai nút bằng khung nét đứt, nhãn "một mảnh của MDP lớn".
- Mũi tên đứt ra khỏi $s_2$ đi vào ô "∅" như ở L07-5-06. Nhãn đổi thành "đích không chọn: không cập nhật".
- Thay ô vàng $(1;2)\to(\tfrac98;\tfrac94)$ bằng biểu đồ $w_n$ với $n=0,\dots,4$, ba đường:
  - đỏ đi lên, khác chính sách, $\gamma=\tfrac34$: $1;\ 1{,}13;\ 1{,}27;\ 1{,}42;\ 1{,}60$;
  - xám nằm ngang, "$\gamma=\tfrac12$ của xe đua": $1;1;1;1;1$;
  - xanh đi xuống, theo chính sách, hệ số kỳ vọng $\tfrac9{16}$: $1;\ 0{,}56;\ 0{,}32;\ 0{,}18;\ 0{,}10$.
- Đường xám vừa giải thích vì sao phải đổi $\gamma$, vừa nối mảnh với ví dụ chung. Đường xanh chuẩn bị cho câu (c) của bài tập.

**4. L07-5-06: cho hình tự mang lời chứng minh.** Ghi độ lớn trên hai mũi tên: "đẩy ra $\alpha(2\gamma-1)w$" và "kéo về $4\alpha w$". Vẽ mũi tên xanh dài gấp tám lần mũi tên đỏ, đúng tỉ lệ khi $\gamma=\tfrac34$.

**5. L07-5-08: bảng đọc thành "đủ ba yếu tố ↔ bỏ đúng một yếu tố".**
- Giữ bốn hàng, xếp lại:
  - mảnh, TD(0): có / có / có → phân kỳ;
  - Q-learning dạng bảng: **không** / có / có → về $q_*$;
  - mảnh, mục tiêu lợi tức: có / **không** / có → hệ số $1-\alpha=\tfrac34$, mục tiêu không chứa $w$ nên không tự đẩy $w$ ra;
  - TD(0), π cố định: có / có / **không** → về $w_{\mathrm{TD}}$.
- Tô đỏ ô "không" ở mỗi hàng phi ví dụ.
- Hàng Q-learning xe đua chuyển xuống dòng tính chất: "Đủ ba yếu tố: có thể phân kỳ, không buộc phân kỳ; Q-learning trên xe đua có điểm dừng nhất quán."
- Flappy Bird vẽ thành hai thanh ngang trên trục logarit: 1 895,1 (Q-learning) và 15,1 (Sarsa). Chú thích: "bài thực hành, Fourier bậc 3: chuẩn lớn nhất của $w$ khi huấn luyện; hai thuật toán cùng xấp xỉ và bootstrap, chỉ khác học khác chính sách." Trang "So sánh …" được trần 80 âm tiết.

**6. L07-5-09: một câu hỏi vận dụng thay cho câu nhắc lại.**
- Đề: "Câu hỏi: Dữ liệu sinh từ hành vi chọn đều trên xe đua. Thuật toán nào có điểm dừng nhất quán với $\pi_{\mathrm{ch}}$?" Phương án: a. Cả hai. b. Chỉ Q-learning. c. Chỉ Sarsa.
- "Lời giải: b. Q-learning nhắm tham lam nên điểm dừng $(\tfrac54;-\tfrac{179}{112})$ cho chậm lớn hơn. Sarsa học giá trị của chính hành vi chọn đều nên không nhất quán. Điểm dừng nhất quán vẫn chưa là bảo đảm hội tụ."
- Câu này kiểm đúng điều phân biệt Q-learning với Sarsa, và buộc sinh viên đọc hàng 2 của hình L07-5-04.

**7. L07-5-10/11: bài tập tổng hợp thật sự.** Đổi tiêu đề thành "Bài tập tổng hợp: bộ ba bất ổn trên mảnh hai trạng thái". Giữ bốn câu:
- (a) Hệ số nhân theo $\gamma$. Với $\gamma=\tfrac34$, $w_0=1$: sau bao nhiêu cập nhật thì $w>10$? Với $\gamma=\tfrac12$ của xe đua thì sao? Đáp án: $\tfrac98$; cập nhật thứ 20; hệ số 1.
- (b) Thêm chuyển $s_2\to$ kết thúc: tính $\mathbf A$, hệ số kỳ vọng, và so với điều kiện của định lý TD. Đáp án: $\mathbf A=\tfrac74>0$, hệ số $\tfrac9{16}$.
- (c) Thay mục tiêu TD bằng lợi tức (Monte Carlo gradient), mọi thưởng bằng 0. Đáp án: hệ số $\tfrac34$.
- (d) Xếp (a), (b), (c), Sarsa và Q-learning bán gradient trên xe đua theo ba yếu tố, và nêu kết quả của từng trường hợp.

Bài chạm cả bốn mạch thuật toán mà vẫn tính tay được trên một hình.

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.

1. **Mảnh hai trạng thái và TB25.** Mảnh có tính tay đầy đủ với $\gamma=\tfrac34$, trong khi ví dụ chung dùng $\gamma=\tfrac12$, và với $\gamma=\tfrac12$ thì hệ số bằng đúng 1 nên không thấy phân kỳ. Nếu ghi "như Mát", "như Nóng" trên hai nút (đề xuất 3), tác giả có coi mảnh là "ví dụ phản chứng dựng trên ví dụ chung" dù đã đổi $\gamma$ không?
2. **Một bài tập cho hai vai.** L07-5-10 dẫn "Bài tập 07.6 của ghi chú bài giảng", trong khi luật nói trang "Bài tập: …" cuối mạch nêu một bài *của tệp bài tập* (L07-6-06 ghi 07.14, 07.15 cho mạch 5). Trang này đồng thời là bài tổng hợp có lời giải, và tách hai vai thì vượt trần 72 trang. Cách gộp hiện nay có được chấp nhận không?
3. **Bảng có tính là danh sách (≤ 4 mục) không?** Nếu không, L07-5-08 có thể giữ cả hàng Q-learning xe đua lẫn hàng phi ví dụ thiếu bootstrap, không cần chuyển hàng nào xuống dòng tính chất.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: giới hạn của Sarsa, lý do "khai thác thì chạy tham lam" và lý do tách nguyên nhân sang mảnh đều đã lên trang, nhưng "lớn hơn Sarsa" chưa có mốc so (L07-5-04) và "mảnh" chưa được giải thích (L07-5-05) |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: kể được ý tưởng, các bước, thứ tự "mục tiêu → cập nhật → chọn kế" và cơ chế đẩy/kéo, nhưng $\mu_b$, $\tfrac12$, $\tfrac52$ và nhãn "đồng hạng" ở L07-5-04 cùng cơ chế "đích bỏ" ở L07-5-05 vẫn phải đoán |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: chỗ chuyển L07-5-04 → 5-05 đã có lý do và vòng rút gọn đủ bước, nhưng khung khái niệm thiếu phi ví dụ bootstrap và lệch tên yếu tố, còn bài tổng hợp chưa tổng hợp (L07-5-10/11) |
| Trực quan hóa | 8,5 | Mốc 8, cộng 0,5: hình nhánh, hai chuỗi khối, vòng nhất quán, hình (1)/(2) đẩy–kéo và Venn đều mang ý chính, nhưng quá trình $w_n$ (L07-5-05) và so sánh Flappy Bird (L07-5-08) vẫn viết bằng chữ |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: $\mathbf c_1$, tỉ lệ $\tfrac12$ trong gợi ý và nhãn $\hat q(\mathrm M,\mathrm{nh})$ đã có nghĩa, nhưng $\mu_b$, $\tfrac34$ và hai thừa số $\tfrac12$, $\tfrac52$ của $\mathbf A_{11}$ (L07-5-04) chưa có đường tính |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: mệnh đề phân kỳ có trực giác bằng số và dòng chứng minh, nhưng điểm dừng của Q-learning thiếu trực giác "vì sao lớn hơn là đúng", và phân kỳ chưa được nối với điều kiện $\mathbf A>0$ của định lý TD |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với ý tưởng ở L07-5-01 và hình hai chuỗi khối; chỉ còn tinh chỉnh (nối hành vi $b$ với $\varepsilon_k$, giải thích $m$ trong $O(dm)$) |
