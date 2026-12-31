# Nhận xét của Claude CLI (thay Codex): mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 12 trang (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét bản sau chỉnh sửa: mạch 5 "Q-learning bán gradient và bộ ba bất ổn" (L07-5-00 … L07-5-11)

Tôi đã đọc 12 ảnh trong `trang/` theo đúng thứ tự, đọc công thức trong `mach.md`, và dùng `cac-mach-khac.md` để biết sinh viên đã học những gì.

**Ảnh và `mach.md` lệch nhau ở một chỗ.** Hàng 2 của hình L07-5-04: ảnh ghi "Sarsa, đồng hạng: lệch", còn `mach.md` ghi "Sarsa: không nhất quán". Báo cáo này theo ảnh. Nếu bản nguồn đã sửa thành "không nhất quán" thì điểm trừ về nhãn này coi như xong; tác giả nên kiểm lại bản dựng.

**Các con số đều đúng.** Tôi đã tính lại:
- Cả bảy hàng chạy tay ở L07-5-03 ($\tfrac{21}8$, $\tfrac{33}{32}$, $-\tfrac{193}{16}$, $\tfrac{51}{64}$, $\tfrac{179}{64}$, $-\tfrac{781}{256}$, $-\tfrac{499}{128}$) và câu kết "cả hai cùng chọn chậm".
- Ở L07-5-04:
  - Từ $\eta_b=(20;4)$ ra $\mu_b=(\tfrac56;\tfrac16)$.
  - $\mathbf c_1=\tfrac78$, $\mathbf A_{11}=\tfrac58$, $w_{\mathrm{ch}}=\tfrac75$.
  - Hàng nhanh cho $w_{\mathrm{nh}}=-\tfrac{19}{36}$ với hành vi ε = ½, và $(\tfrac54;-\tfrac{179}{112})$ với hành vi chọn đều.
  - Giá trị $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$.
- $\tfrac98$, $-4\alpha w$, $-\alpha(5-2\gamma)w$ ở L07-5-05 và L07-5-06.
- $(\tfrac98)^{19}\approx9{,}37$, $(\tfrac98)^{20}\approx10{,}55$, $\mathbf A=\tfrac74$, $\tfrac9{16}$ ở L07-5-11.

**Trần trang.** Cả bài vẫn đúng 72 trang, nên mọi đề xuất dưới đây đều sửa trong các trang hiện có.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, Sarsa bán gradient với ε = ½ dừng ở $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}\approx1{,}019$. Đó là giá trị của chính sách còn thăm dò, trong khi lúc khai thác xe chạy tham lam (L07-5-01). Mạch này đổi mục tiêu thành "phần thưởng cộng giá trị lớn nhất ở trạng thái kế" để học giá trị tham lam ngay từ dữ liệu thăm dò. Mạch chạy tay thuật toán, tìm điểm dừng, thấy điểm dừng gần giá trị thật 2 hơn Sarsa nhưng không có bảo đảm hội tụ. Sau đó mạch tách nguyên nhân trên hai trạng thái, chỉ ra phân kỳ khi γ > ½, rồi gọi tên bộ ba bất ổn và xếp các thuật toán theo ba yếu tố.

Chỗ còn phải đoán:
- "Giá trị thật $1+\tfrac12+\tfrac14+\dots=2$" là giá trị của cái gì, và vì sao chuỗi có dạng đó (chậm ở Mát được +1 và ở lại Mát). Vì sao Q-learning dừng ở $\tfrac75$ chứ không tới 2 cũng không được nói. **Không rút ra được từ trang chiếu (L07-5-04).**
- Chữ "mảnh" không còn ở L07-5-05 (trang này ghi "hai trạng thái trong MDP lớn") nhưng xuất hiện lần đầu, không giải thích, ở L07-5-08, rồi ở L07-5-10 và L07-5-11.

### 2. Các phương pháp

**Q-learning bán gradient (L07-5-01 → L07-5-04)**

*Ý tưởng:* như Sarsa bán gradient, nhưng mục tiêu lấy giá trị của hành động tốt nhất ở trạng thái kế, thay cho hành động kế đã chọn.

*Các bước bằng lời:*
1. Quan sát trạng thái đầu.
2. Chọn hành động ε-tham lam theo tham số hiện tại, thực hiện nó, nhận phần thưởng và trạng thái kế.
3. Tính mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu là phần thưởng. Nếu không, mục tiêu là phần thưởng cộng chiết khấu nhân ước lượng lớn nhất ở trạng thái kế.
4. Kéo khối tham số của hành động vừa làm về phía mục tiêu, một lượng tỉ lệ với sai lệch.
5. Lặp lại. Hành động kế được chọn bằng tham số vừa sửa: hình hai chuỗi khối ở L07-5-02 cho thứ tự "mục tiêu → cập nhật → chọn kế".

*Vì sao giải được vấn đề:* mục tiêu không phụ thuộc lần thăm dò kế tiếp. Hình nhánh ở L07-5-01 cho thấy trên cùng một chuyển, Q-learning có mục tiêu $\tfrac{21}8$ còn Sarsa có $\tfrac52$ vì đi nhánh "kế thăm dò". Ở L07-5-04, điểm dừng $\tfrac75$ gần 2 hơn $1{,}019$ của Sarsa.

*Khác Sarsa ở đâu:*
- Không cần hành động kế để tính mục tiêu.
- Dữ liệu đến từ hành vi $b$, còn mục tiêu tính cho chính sách tham lam. Trang chỉ nói điều này ngầm qua câu đầu L07-5-04 ("Hành vi $b$ chọn chậm với xác suất ¾; mục tiêu dùng chậm").
- Hệ quả quan trọng không được nói ra: vì mục tiêu không cần hành động kế, việc "phát lại hai lượt" cũ ở L07-5-03 là hợp lệ với Q-learning.

*Điểm dừng (L07-5-04):*
- Cách tìm thì kể lại được, nhờ vòng bốn khối giống L07-4-09: giả sử đích là $\pi_{\mathrm{ch}}$, tính tỉ lệ ghé dưới hành vi, giải hàng chậm (chỉ chứa $w_{\mathrm{ch}}$), rồi kiểm xem tham lam của kết quả có trùng giả sử không.
- Hai thừa số của $\mathbf A_{11}$ nay đã có đường tính, được ghi ngay dưới ngoặc.
- Còn thiếu:
  - $\mu_b=(\tfrac56;\tfrac16)$ không có nguồn. **Không rút ra được từ trang chiếu (L07-5-04).**
  - Số $\tfrac32$ trong $(\mathrm N,\mathrm{ch})$, tức đặc trưng trung bình của trạng thái kế sau "Nóng, chậm", không được giải thích.
  - Nhãn đỏ "Sarsa, đồng hạng: lệch": "đồng hạng" chưa từng xuất hiện, còn "lệch" không nói lệch cái gì. **Không rút ra được từ trang chiếu (L07-5-04).**
  - "Hành vi chọn đều" chưa được nối với ε = 1.

**Phản ví dụ: TD(0) khác chính sách trên hai trạng thái (L07-5-05, L07-5-06)**

*Ý tưởng:* ở $s_1$, mục tiêu là $\gamma\cdot2w$, tức gấp $2\gamma$ lần dự đoán $w$. Khi $2\gamma>1$, mỗi lần kéo $w$ về mục tiêu thì mục tiêu lại bị đẩy xa hơn.

*Các bước bằng lời:*
- Mỗi cập nhật ở $s_1\to s_2$ nhân $w$ với $1+\alpha(2\gamma-1)$, bằng $\tfrac98$ khi γ = ¾ và bằng 1 khi γ = ½ "như xe đua".
- Chuyển rời $s_2$ đi vào ô kết thúc nhưng bị gạch chéo, nên sai số ở $s_2$ không bao giờ được sửa.
- Nếu chuyển đó có trong dữ liệu, phần kéo về $-4\alpha w$ thắng phần đẩy ra, và $\mathbf A>0$ như định lý TD.
- Hình hai trục "đẩy ra / kéo về 0", có đánh số (1), (2), kể được ý này.

*Chỗ không kể lại được:*
- Vì sao "đích không chọn" thì cập nhật bị bỏ. Nhãn "hành vi đi, đích bỏ" chỉ nêu hiện tượng, không nêu cơ chế: với chính sách đích, chuyển này có trọng số 0.
- L07-5-06 vừa nói "Đích không chọn hành động rời $s_2$", vừa đặt hàng (2) dưới nhãn "theo chính sách". Sinh viên không biết "theo chính sách" ở đây là đánh giá chính sách nào. Thực ra đó là đánh giá chính hành vi, nhưng trang không nói. **Không rút ra được từ trang chiếu (L07-5-06).**

**Bộ ba bất ổn (L07-5-07, L07-5-08), một khái niệm**
- Định nghĩa đủ nghĩa. Câu "Dùng chung: nhiều trạng thái cùng một thành phần của $w$; bảng tra thì không" đã gỡ được chỗ va với câu "trường hợp riêng" ở L07-5-02.
- Hình Venn vẫn gọi yếu tố thứ nhất là "xấp xỉ hàm", trong khi định nghĩa và bảng gọi là "tham số dùng chung". Như vậy có ba cách gọi cho một yếu tố.
- Bảng có hai trường hợp đủ ba yếu tố và hai phi ví dụ: thiếu dùng chung, và thiếu khác chính sách. **Chưa có phi ví dụ chỉ thiếu bootstrap.**
- Ở hàng Q-learning xe đua, cột "Kết quả" ghi "điểm dừng nhất quán", trong khi các hàng khác ghi kết quả khi chạy ("phân kỳ", "về $q_*$", "về $w_{\mathrm{TD}}$"). Sinh viên dễ đọc thành "hội tụ về điểm dừng".
- Dòng Flappy Bird: "thử nghiệm sơ bộ" là gì, và "$\lVert w\rVert$ lớn nhất 1 895,1" nói lên điều gì, đều không được giải thích; dòng này cũng không có nguồn.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (L07-5-01) | Phần thưởng vừa nhận cộng chiết khấu nhân ước lượng của hành động tốt nhất ở trạng thái kế; đây là đích để kéo ước lượng của cặp vừa đi | — |
| $w\leftarrow w+\alpha\delta_tx(S_t,A_t)$ (L07-5-01) | Chỉ khối của hành động vừa làm đổi, tỉ lệ với sai lệch $\delta_t$ (đã có ở mạch 4) | — |
| $Y_2$, $\delta_2$, $w_{\mathrm{nh}}$ (L07-5-01) | Hình ghi $\tfrac54=2\cdot\tfrac58$ và $1=2\cdot\tfrac12$; số $\tfrac12$ trong $\delta_2$ có nhãn $\hat q(\mathrm M,\mathrm{nh})$ | — |
| $\mu_b\cdot\tfrac34=(\tfrac58;\tfrac18)$ (L07-5-04) | Tỉ lệ bước ghé dưới $b$ nhân xác suất chọn chậm, ra tỉ lệ của cặp $(s,\mathrm{ch})$ | **Không rút ra được từ trang chiếu:** nguồn của $(\tfrac56;\tfrac16)$ |
| $\mathbf c_1=\tfrac58\cdot1\cdot1+\tfrac18\cdot1\cdot2$ (L07-5-04) | Tỉ lệ cặp nhân thưởng chậm (+1) nhân đặc trưng; đọc được nhờ $\mathbf c=\mathbb E[R\,x]$ ở L07-3-06 | Hai thừa số "thưởng · đặc trưng" không có nhãn |
| $\mathbf A_{11}=\tfrac58\cdot1(1-\tfrac12\cdot1)+\tfrac18\cdot2(2-\tfrac12\cdot\tfrac32)$ (L07-5-04) | Mỗi cặp góp tỉ lệ × đặc trưng × (đặc trưng − chiết khấu × đặc trưng kế) | $\tfrac32=\tfrac12\cdot1+\tfrac12\cdot2$ không có đường tính |
| $w_n=(1+\alpha(2\gamma-1))^nw_0$ (L07-5-05) | $2\gamma$ đo mục tiêu đổi theo $w$, 1 đo dự đoán đổi theo $w$; dòng thay số cho $\tfrac98$ | — |
| (1), (2), (1)+(2) (L07-5-06) | Ở $s_2$, mục tiêu 0 trừ dự đoán $2w$, nhân đặc trưng 2; cộng hai chuyển được hệ số âm, tức $\mathbf A>0$ | Chưa nói (1)+(2) là trường hợp mỗi chuyển xảy ra một lần |
| $\mathbf A=\sum\tfrac12x(s)[x(s)-\gamma x(s')]$, $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (L07-5-10) | Mỗi chuyển chiếm tỉ lệ ½; $\mathbf A>0$ thì $w$ bị kéo về 0 | — |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-5-01: ghi "$\tfrac{743}{729}\approx1{,}019$", viết lại cụm nén, bỏ dòng $\max_a\hat q$ | Đã làm, tốt | "(1,019), giá trị thăm dò; khai thác thì chạy tham lam" nối được ngay với L07-4-09 |
| L07-5-02: "Đầu vào: như Sarsa bán gradient", giải thích $m$ | Chưa làm | Vẫn 5 ký hiệu nội dòng ($x$, $\varepsilon_k$, $\alpha_k$, $w$, $O(dm)$), vượt trần 4. Riêng $m$ đã được định nghĩa ở L07-4-06, nên phần này nhẹ |
| L07-5-03: thêm $Y$ của Sarsa vào các ô $Y_t$ được tô | Chưa làm | Ô $Y_t$ vẫn tô vàng mà không có gì để so; các ô $\delta_t$ khác Sarsa ở hàng 3–7 lại không tô |
| L07-5-04: đường tính $\tfrac12$, $\tfrac52$ dưới ngoặc | Đã làm, tốt | Chỗ lùi của bản trước đã được gỡ |
| L07-5-04: gọi tên $\tfrac34$ | Đã làm, tốt | "Hành vi $b$ chọn chậm với xác suất ¾" |
| L07-5-04: nguồn của $\mu_b$ ($\eta_b=(20;4)$) | Chưa làm | — |
| L07-5-04: nhãn "Sarsa, đồng hạng: lệch"; "chọn đều" là ε = 1 | Ảnh: chưa làm; `mach.md`: đã đổi nhãn | Cần kiểm bản dựng; chỗ ε = 1 chưa có ở cả hai |
| L07-5-04: mốc so cho "lớn hơn Sarsa" | Đã làm một phần | Có dòng chữ "Giá trị thật: … = 2; Q-learning gần hơn Sarsa". Chưa nói giá trị của cái gì, chưa thành hình, chưa nói phần hụt do đặc trưng |
| L07-5-07/08: thống nhất tên yếu tố thứ nhất | Đã làm phần lớn | Định nghĩa và bảng dùng "tham số dùng chung", có câu "bảng tra thì không"; hình Venn còn ghi "xấp xỉ hàm" |
| L07-5-08: phi ví dụ chỉ thiếu bootstrap | Chưa làm | — |
| L07-5-05: giải thích "mảnh", đích của mũi tên đứt, nối với γ của xe đua | Đã làm phần lớn | Mũi tên nay đi vào "kết thúc ∅"; có câu "Với γ = ½ như xe đua, hệ số bằng 1"; "mảnh" được thay bằng "hai trạng thái trong MDP lớn". Nhưng "mảnh" vẫn dùng ở L07-5-08, 5-10, 5-11, và nhãn "hành vi đi, đích bỏ" giữ nguyên |
| L07-5-05: biểu đồ $w_n$ theo số cập nhật | Chưa làm | Vẫn chỉ có một bước $(1;2)\to(\tfrac98;\tfrac94)$ |
| L07-5-06: nối với điều kiện $\mathbf A>0$ của định lý TD | Đã làm, tốt | "Theo chính sách: (2) thắng (1), $\mathbf A>0$ như định lý TD" |
| L07-5-06: độ dài mũi tên theo tỉ lệ | Chưa làm | Tinh chỉnh |
| L07-5-08: Flappy Bird thành hình, có nguồn | Chưa làm | — |
| L07-5-09: câu hỏi vận dụng, lời giải nói vì sao a, c sai | Chưa làm | Lời giải vẫn là cụm nén "Bộ ba: không bảo đảm, không buộc phân kỳ" |
| L07-5-10/11: bài tập tổng hợp thật sự | Chưa làm | Vẫn chỉ quanh hai trạng thái của mạch này |

**Tóm lại:**
- Các sửa ở **L07-5-01, L07-5-04 (đường tính $\mathbf A_{11}$, gọi tên ¾), L07-5-05 (mũi tên, γ của xe đua), L07-5-06 (nối định lý TD) và L07-5-07 (câu "bảng tra thì không")** đều đã làm tốt.
- Còn treo: nguồn $\mu_b$, nhãn hàng 2 ở L07-5-04, phi ví dụ bootstrap, Flappy Bird, câu hỏi và bài tập tổng hợp.
- Mới phát sinh một chỗ nhỏ: tên "mảnh" bị bỏ ở trang giới thiệu (L07-5-05) nhưng vẫn dùng ở các trang sau.

---

## Kiểm trình tự (NT-RL-14): cả bài, mười bước, hai bài toán

| Bước | Dự đoán | Điều khiển | Nhận xét |
|---|---|---|---|
| Mở đầu | L07-1-05 → 1-10 | L07-1-06 | Giới hạn bảng tra (1-05), hai bài toán (1-06), xe đua $x=(1;2)$, γ = ½, hai lượt (1-07), ứng dụng có nguồn (1-09). Bìa không có câu luận điểm |
| 1. Bài toán | 1-06 | 4-01 | Đủ |
| 2. Ví dụ | 1-07 | 4-02 | Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-09 | 4-03 | Đủ; riêng dòng Flappy Bird ở L07-5-08 không ghi nguồn |
| 4. Tính chất | 2-01 → 2-07 | 4-04 | Đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | 2-08 | 4-05 | Đủ |
| 6. Listing | 2-09 | 4-06 | Đủ |
| 7. Chạy tay hiện dần | 2-10 | 4-07 | Đủ |
| 8. Cài đặt | 2-11 | 4-08 | Đủ |
| 9. Đánh giá | 2-12 → 2-14 | 4-09 | Đủ |
| 10. Cải tiến, vòng rút gọn | TD(0), mạch 3: giới hạn "8 bước" (3-01) → điểm cố định, $\mathbf A\mathbf w=\mathbf c$ (3-06), tỉ số 1,3 % (3-11) | **Q-learning, L07-5-01 → 5-08** | Xem dưới |
| Câu hỏi, bài tập | 2-15, 2-16; 3-11, 3-12 | 4-10, 4-11; **5-09, 5-10/11** | L07-5-10/11 vừa là bài cuối mạch vừa là bài tổng hợp |

**Vòng rút gọn của mạch 5:**

| Bước | Trang | Đạt |
|---|---|---|
| Giới hạn của Sarsa nêu bằng một con số, ý tưởng, một cập nhật tính tay | L07-5-01 | ✓ |
| Listing có dòng đổi được tô, chú thích "khác Sarsa" | L07-5-02 | ✓ |
| Chạy tay hiện dần | L07-5-03 | ✓ |
| Đánh giá: điểm dừng, "Bảo đảm: không có", chi phí $O(dm)$ | L07-5-04, L07-5-02 | ✓ |
| Phản ví dụ phân kỳ, có mệnh đề và ý tưởng chứng minh | L07-5-05, L07-5-06 | ✓ |
| Bộ ba bất ổn: định nghĩa và bảng so sánh | L07-5-07, L07-5-08 | ✓ (khung chưa đủ, xem dưới) |
| Câu hỏi; bài tập có lời giải | L07-5-09; L07-5-10, L07-5-11 | ✓ |

**Chỗ lệch (tính vào "Mạch dẫn dắt"):**
1. **Khung khái niệm của bộ ba chưa đủ** (L07-5-07, L07-5-08):
   - Thiếu phi ví dụ chỉ thiếu bootstrap.
   - Phần liên hệ thực tế (Flappy Bird) chỉ là một câu chữ, không có nguồn.
   - Ví dụ (hai trạng thái) đứng trước định nghĩa. Lỗi này nhẹ, vì phản ví dụ là động cơ của định nghĩa.
2. **Bài tập tổng hợp không tổng hợp** (L07-5-10/11). Bài không chạm Monte Carlo gradient, điểm cố định TD hay Sarsa, và tiêu đề không báo đây là bài tổng hợp.
3. **"Câu hỏi:" ở L07-5-09 chỉ kiểm nhắc lại.** Phương án b chép gần nguyên hàng 2 của bảng L07-5-08 và dòng khóa thứ hai của L07-5-00.
4. **Tên "mảnh" được dùng mà không giới thiệu** (L07-5-08, 5-10, 5-11). L07-5-05 nói "hai trạng thái trong MDP lớn" mà không gọi tên.

---

## Kiểm các yêu cầu chung

- **Trường hợp riêng:** L07-5-02 có câu "Với đặc trưng chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng" ✓. L07-5-07 bổ sung "bảng tra thì không dùng chung" ✓, khớp với L07-1-05.
- **Giả thiết đúng như ghi chú:**
  - Bảo đảm của Q-learning bán gradient: L07-5-04 ghi "Bảo đảm: không có". Ý đúng, nhưng câu ngắn quá dễ bị đọc thành "không bao giờ hội tụ"; nên viết "không có định lý hội tụ chung".
  - Hàng "TD(0) bán gradient, π cố định → về $w_{\mathrm{TD}}$" ở L07-5-08 ✓.
  - "$\mathbf A>0$ như định lý TD" ở L07-5-06 khớp điều kiện μ là phân phối của chính sách đang đánh giá ✓, nhưng trang chưa nói chính sách đó là hành vi (xem trên).
- **Ranh giới với Bài 05–06:** Q-learning dạng bảng chỉ có một dòng kết quả ✓. Học khác chính sách không bị định nghĩa lại ✓.
- **Câu chưa đủ nghĩa hoặc cụm cụt:**
  - L07-5-04: "Sarsa, đồng hạng: lệch" (theo ảnh); "Bảo đảm: không có".
  - L07-5-05: "hành vi đi, đích bỏ".
  - L07-5-09: "Bộ ba: không bảo đảm, không buộc phân kỳ".
  - L07-5-08: "Flappy Bird, thử nghiệm sơ bộ".
- **Tên chưa giải thích ở lần dùng đầu:** "mảnh" (L07-5-08), "đồng hạng" (L07-5-04), "thử nghiệm sơ bộ" (L07-5-08).
- **Mật độ:**
  - L07-5-02 có 5 ký hiệu nội dòng.
  - L07-5-05 có 5 ký hiệu nội dòng: γ = ½, $w_0\ne0$, $\alpha$, $s_1\to s_2$, $n$. Trang này cũng sát trần 40 âm tiết (khoảng 38).
  - L07-5-10 có khoảng 10 ký hiệu nội dòng ($\alpha=\tfrac14$, $w$, γ, γ = ¾, $w_0=1$, $w>10$, $s_2\to$, $s_1\to s_2$, $\mathbf A$, $s\to s'$, ½). Các trang "Bài tập: …" khác của bài (L07-2-16, 3-12, 4-11) đều giữ ≤ 4.
  - L07-5-06 khoảng 38 âm tiết, L07-5-04 khoảng 30, L07-5-01 khoảng 34.
- **Ví dụ chung (TB25):** phần hai trạng thái có tính tay đầy đủ với γ = ¾, nhưng dùng đúng đặc trưng (1; 2) của xe đua. Xem mục Câu hỏi cho tác giả.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|
| L07-5-04 | Liên kết ví dụ–toán; Hiểu trực quan | $\mu_b$ và $\tfrac32$ không có đường tính | Dòng đầu công thức hiển thị: $\mu_b=\tfrac{(20;\,4)}{24}=(\tfrac56;\tfrac16)$, ngoặc dưới $(20;4)$ ghi "$\eta_b$". Ngoặc dưới $\tfrac32$ ghi "kế M hay N" (nhãn ≤ 5 âm tiết) |
| L07-5-04 | Ý đồ; Cân bằng trực giác–chứng minh | "Giá trị thật … = 2" không nói giá trị của gì; không nói vì sao Q-learning dừng ở $\tfrac75$ | Đề xuất 1 (trục số kèm câu "đặc trưng không khớp cả hai") |
| L07-5-04 | Hiểu trực quan; Trực quan hóa | Nhãn "Sarsa, đồng hạng: lệch"; "chọn đều" chưa nối với ε | Nhãn "Sarsa, cùng hành vi: không nhất quán"; khối "hành vi chọn đều (ε = 1)" |
| L07-5-05, L07-5-06 | Hiểu trực quan; Cân bằng trực giác–chứng minh | Cơ chế "bỏ" chuyển (2) chỉ nêu hiện tượng; "theo chính sách" không nói đánh giá chính sách nào | Đề xuất 3 và 4 |
| L07-5-05, 5-08, 5-10, 5-11 | Mạch dẫn dắt; tên ở lần dùng đầu | "Mảnh" dùng mà không giới thiệu | Câu đầu L07-5-05: "…, xét mảnh hai trạng thái của một MDP lớn, đặc trưng (1; 2) như xe đua." |
| L07-5-07, L07-5-08 | Mạch dẫn dắt (khung khái niệm) | Thiếu phi ví dụ chỉ thiếu bootstrap; hình Venn ghi "xấp xỉ hàm", khác định nghĩa | Đề xuất 5 |
| L07-5-08 | Cân bằng; Hiểu trực quan | Hàng Q-learning xe đua ghi "điểm dừng nhất quán", dễ đọc thành hội tụ | Ghi "có điểm dừng nhất quán, chưa có định lý" |
| L07-5-08 | Trực quan hóa; ứng dụng có nguồn | Flappy Bird chỉ là chữ, không nguồn, không nói con số nghĩa là gì | Đề xuất 5 |
| L07-5-05 | Trực quan hóa | Quá trình $w_n$ chỉ có một bước | Đề xuất 3 (biểu đồ bậc thang) |
| L07-5-09 | Mạch dẫn dắt | Câu hỏi chỉ kiểm nhắc lại; lời giải là cụm nén | Đề xuất 6 |
| L07-5-10/11 | Mạch dẫn dắt; mật độ | Bài tổng hợp hẹp, (c) trùng (1)+(2) ở L07-5-06; L07-5-10 vượt trần ký hiệu nội dòng | Đề xuất 7 |
| L07-5-03 | Liên kết ví dụ–toán | Ô $Y_t$ tô vàng nhưng không có $Y$ của Sarsa để so; ô $\delta_t$ khác Sarsa lại không tô | Đề xuất 2 |
| L07-5-02, L07-5-05 | Mật độ | 5 ký hiệu nội dòng | L07-5-02: "Đầu vào: như Sarsa bán gradient." L07-5-05: chuyển "γ = ½: hệ số 1" thành dòng thứ tư của khối công thức hiển thị bên phải |

---

## Đề xuất trình bày (theo trang, không thêm trang)

**1. L07-5-04: cho thấy "gần hơn" là đúng hướng, và phần còn hụt do đâu.**
- Bỏ dòng chữ "Giá trị thật: … ; Q-learning gần hơn Sarsa." Thay bằng một trục số ngang cho $\hat q(\mathrm{Mát},\mathrm{chậm})$, có ba vạch:
  - 1,02, nhãn "Sarsa, ε = ½";
  - 1,4, nhãn "Q-learning";
  - 2, nhãn "giá trị của $\pi_{\mathrm{ch}}$".
- Dưới vạch 2 ghi chú thích "chậm mãi ở Mát: 1 + ½ + ¼ + ⋯".
- Thêm một câu ngắn: "Giá trị của $\pi_{\mathrm{ch}}$ ở Mát và Nóng đều là 2; đặc trưng cho $(w;2w)$ nên không khớp cả hai." Đúng như vậy: $q_{\pi_{\mathrm{ch}}}(\mathrm N,\mathrm{ch})=1+\tfrac12(\tfrac12\cdot2+\tfrac12 q)$ cho $q=2$. Câu này nối lại câu "Hai dự đoán luôn cùng dấu, nên không khớp…" ở L07-1-07.
- "Bảo đảm: không có định lý hội tụ chung."
- Kèm các sửa $\mu_b$, $\tfrac32$ và nhãn hàng 2 trong bảng điểm trừ. Số âm tiết gần như không đổi, vì nhãn ≤ 5 âm tiết không tính.

**2. L07-5-03: tô vàng nhất quán và nói vì sao phát lại được.**
- Trong ba ô $Y_t$ đang tô, thêm số xám nhỏ lấy từ L07-4-07: "(Sarsa $\tfrac52$)", "(Sarsa $-\tfrac32$)", "(Sarsa $-3$)". Số trong ô bảng không tính âm tiết.
- Nếu không thêm số xám thì bỏ tô ở cột $Y_t$, chỉ tô cột $w$ mới.
- Câu dưới bảng: "Phát lại hai lượt, $\alpha=\tfrac14$: mục tiêu không cần hành động kế, nên dữ liệu cũ dùng được." Câu này là lần đầu trên mặt trang lộ ra ý "khác chính sách", và chuẩn bị cho câu tự kiểm tra "dữ liệu cũ" ở L07-6-05.

**3. L07-5-05: gọi tên mảnh, nêu cơ chế, vẽ quá trình.**
- Câu đầu như trong bảng điểm trừ. Thêm "(như Mát)" dưới $s_1$ và "(như Nóng)" dưới $s_2$.
- Nhãn trên mũi tên gạch chéo: "đích không chọn: trọng số 0". Giữ "không cập nhật".
- Thay ô vàng $(1;2)\to(\tfrac98;\tfrac94)$ bằng biểu đồ $w_n$ với $n=0,\dots,4$, hai đường:
  - đỏ, γ = ¾: 1; 1,13; 1,27; 1,42; 1,60;
  - xám nằm ngang, "γ = ½ của xe đua": 1; 1; 1; 1; 1.
- Đường xám vừa nói vì sao phải đổi γ, vừa nối mảnh với ví dụ chung. Dòng chữ "Với γ = ½ như xe đua…" chuyển vào khối công thức hiển thị, nên số ký hiệu nội dòng về 4.

**4. L07-5-06: nói rõ "theo chính sách" là đánh giá chính sách nào.**
- Nhãn dưới hàng (2) của hình: "đích là chính hành vi".
- Gạch 3: "Đánh giá chính hành vi: (2) có mặt, thắng (1); $\mathbf A>0$ như định lý TD."
- Để giữ dưới trần 40 âm tiết, rút gạch 2 thành "Đích không rời $s_2$ theo (2): khác chính sách bỏ (2)."
- Tinh chỉnh thêm: mũi tên "kéo về 0" dài gấp 8 lần mũi tên "đẩy ra", vì với γ = ¾ thì $4\alpha w$ gấp 8 lần $\tfrac12\alpha w$.

**5. L07-5-07 và L07-5-08: khung khái niệm đủ, so sánh vẽ được.**
- Hình Venn: đổi nhãn "xấp xỉ hàm" thành "tham số dùng chung", giữ dòng phụ "w chung".
- Bảng L07-5-08 xếp thành "đủ ba ↔ thiếu đúng một", tô đỏ ô "không":
  - mảnh, TD(0): có / có / có → phân kỳ khi γ > ½;
  - Q-learning bán gradient, xe đua: có / có / có → có điểm dừng nhất quán, chưa có định lý;
  - Q-learning dạng bảng: **không** / có / có → về $q_*$;
  - mảnh, mục tiêu lợi tức (Monte Carlo gradient), mọi thưởng 0: có / **không** / có → về 0;
  - TD(0) bán gradient, π cố định: có / có / **không** → về $w_{\mathrm{TD}}$.
- Flappy Bird vẽ thành hai thanh ngang trên trục logarit, 1 895,1 (Q-learning) và 15,1 (Sarsa). Chú thích: "bài thực hành, Fourier bậc 3; chuẩn lớn nhất của $w$ khi huấn luyện; hai thuật toán chỉ khác yếu tố khác chính sách". Có thể thêm một dòng nối với điểm số ở L07-4-03: Q-learning 28,86 ống so với Sarsa 38,04.
- Trang "So sánh …" được trần 80 âm tiết.

**6. L07-5-09: một câu hỏi vận dụng.**
- Đề: "Câu hỏi: Dữ liệu xe đua sinh từ hành vi chọn đều. Thuật toán nào có điểm dừng nhất quán với $\pi_{\mathrm{ch}}$?" Phương án: a. Cả Sarsa và Q-learning. b. Chỉ Q-learning. c. Chỉ Sarsa.
- "Lời giải: b. Q-learning nhắm tham lam, điểm dừng $(\tfrac54;-\tfrac{179}{112})$ cho chậm lớn hơn. Sarsa học giá trị của chính hành vi chọn đều nên không nhất quán. Điểm dừng nhất quán vẫn chưa là bảo đảm hội tụ."
- Câu này kiểm đúng điều phân biệt hai thuật toán và buộc sinh viên đọc hàng 2 của hình L07-5-04. Nó không trùng câu 3 ở L07-6-05.

**7. L07-5-10/11: bài tập tổng hợp thật sự.**
- Đổi tiêu đề thành "Bài tập tổng hợp: bộ ba bất ổn trên mảnh hai trạng thái".
- Gom tham số vào một dòng công thức hiển thị: $w_0=1,\ \alpha=\tfrac14$. Đây là công thức hiển thị thứ hai, nằm trong trần 2.
- Bốn câu:
  - (a) Hệ số nhân sau mỗi cập nhật theo chiết khấu. Với chiết khấu ¾, sau bao nhiêu cập nhật thì $w>10$?
  - (b) Thêm chuyển từ $s_2$ vào kết thúc, cùng tần suất: tính $\mathbf A$ và hệ số kỳ vọng, so với giả thiết của định lý TD.
  - (c) Thay mục tiêu TD bằng lợi tức như Monte Carlo gradient, mọi thưởng bằng 0: hệ số nhân bằng bao nhiêu?
  - (d) Xếp (a), (b), (c) và Q-learning bán gradient trên xe đua theo ba yếu tố, nêu kết quả từng trường hợp.
- Lời giải:
  - (a) $1+\tfrac14(2\gamma-1)=\tfrac98$; cập nhật thứ 20.
  - (b) $\mathbf A=\tfrac74>0$; hệ số $\tfrac9{16}$.
  - (c) $1-\alpha=\tfrac34$.
  - (d) Đủ ba yếu tố thì phân kỳ; mất khác chính sách thì về 0; mất bootstrap thì về 0; xe đua có điểm dừng nhất quán, không bảo đảm.
- Bài chạm cả mạch 2, mạch 3 và mạch 5 mà vẫn tính tay trên một hình.

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.

1. **Mảnh hai trạng thái và TB25.** Mảnh dùng đúng đặc trưng (1; 2) của xe đua nhưng đổi γ thành ¾ và có tính tay đầy đủ. Nếu ghi "như Mát", "như Nóng" và "đặc trưng như xe đua" (đề xuất 3), tác giả có coi đây là "ví dụ phản chứng dựng trên ví dụ chung" không?
2. **Một bài tập cho hai vai.** L07-5-10 dẫn "Bài tập 07.6 của ghi chú bài giảng", trong khi luật nói trang "Bài tập: …" cuối mạch nêu một bài của *tệp bài tập* (L07-6-06 ghi 07.14, 07.15 cho mạch 5). Trang này đồng thời là bài tổng hợp có lời giải, và tách hai vai thì vượt trần 72 trang. Cách gộp hiện nay có được chấp nhận không?
3. **Bảng có tính là danh sách (≤ 4 mục) không?** Nếu có, bảng năm hàng ở đề xuất 5 phải chuyển hàng "Q-learning bán gradient, xe đua" xuống dòng chữ dưới bảng.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: giới hạn của Sarsa (1,019, giá trị thăm dò), lý do tách nguyên nhân và nối với γ của xe đua đã lên trang, nhưng "giá trị thật 2" chưa nói là giá trị của gì và vì sao Q-learning còn hụt (L07-5-04) |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: kể được ý tưởng, các bước, thứ tự "mục tiêu → cập nhật → chọn kế" và cơ chế đẩy/kéo, nhưng $\mu_b$ và nhãn "đồng hạng" ở L07-5-04 cùng cơ chế "đích bỏ" và câu "theo chính sách" ở L07-5-05, 5-06 vẫn phải đoán |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: vòng rút gọn đủ bước và chỗ chuyển sang phản ví dụ có lý do, nhưng khung khái niệm thiếu phi ví dụ bootstrap, tên "mảnh" dùng mà không giới thiệu, câu hỏi chỉ nhắc lại và bài tổng hợp chưa tổng hợp |
| Trực quan hóa | 8,5 | Mốc 8, cộng 0,5: hình nhánh, hai chuỗi khối, vòng nhất quán, đẩy–kéo và Venn mang ý chính, nhưng quá trình $w_n$ (L07-5-05), so sánh với giá trị thật (L07-5-04) và Flappy Bird (L07-5-08) vẫn viết bằng chữ |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: hai thừa số của $\mathbf A_{11}$ nay có đường tính và ¾ đã được gọi tên, nhưng $\mu_b=(\tfrac56;\tfrac16)$ và $\tfrac32$ chưa có nguồn trên trang (L07-5-04) |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: phân kỳ có trực giác bằng số, ý tưởng chứng minh và nối với $\mathbf A>0$, điểm dừng có mốc 2, nhưng tiền đề "khác chính sách bỏ chuyển (2)" chỉ được khẳng định và phần hụt so với 2 không được giải thích |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với ý tưởng ở L07-5-01 và hình hai chuỗi khối, chi phí $O(dm)$ đi kèm; chỉ còn tinh chỉnh (dòng Đầu vào vượt trần ký hiệu) |
