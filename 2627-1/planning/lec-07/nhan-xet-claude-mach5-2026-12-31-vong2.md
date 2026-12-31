# Nhận xét của Claude CLI (thay Codex): mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `7504d19` cộng thay đổi chưa commit; 12 trang (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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

Tôi đã đọc 12 ảnh trong `trang/` theo thứ tự, dùng `mach.md` để đọc chính xác công thức và dùng `cac-mach-khac.md` để biết sinh viên đã học gì trước mạch này.

Mọi con số trên trang đều được tính lại và đều đúng:
- Bảy hàng chạy tay ở L07-5-03 đúng, gồm cả $-\tfrac{193}{16}$, $-\tfrac{781}{256}$, $-\tfrac{499}{128}$.
- Các số ở L07-5-04 đúng:
  - $\mathbf A_{11}=\tfrac58$ và $c_1=\tfrac78$, với $\eta_b=(20;4)$, $\mu_b=(\tfrac56;\tfrac16)$ và xác suất chọn chậm $\tfrac34$;
  - nghiệm $(\tfrac75;-\tfrac{19}{36})$ khi hành vi có $\varepsilon=\tfrac12$;
  - nghiệm $(\tfrac54;-\tfrac{179}{112})$ khi hành vi chọn đều.
- Các số ở L07-5-05, 5-06 và 5-11 đúng: $\tfrac98$, $-4\alpha w$, $5-2\gamma$, $(\tfrac98)^{19}\approx9{,}37$, $(\tfrac98)^{20}\approx10{,}55$, $\mathbf A=\tfrac74$, $\tfrac9{16}$.

Cả bài đang có 10 + 17 + 13 + 12 + 12 + 8 = **72 trang**, đúng trần. Vì vậy mọi đề xuất dưới đây đều sửa trong các trang hiện có.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, Sarsa bán gradient với $\varepsilon=\tfrac12$ dừng ở $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$. Đó là giá trị của chính sách còn thăm dò, chưa phải giá trị của chính sách tham lam. Mạch này thay mục tiêu Sarsa bằng mục tiêu cực đại để học giá trị tham lam ngay từ dữ liệu thăm dò. Đó là Q-learning bán gradient. Mạch chạy tay nó trên hai lượt, tìm điểm dừng ($w_{\mathrm{ch}}=\tfrac75>\tfrac{743}{729}$), rồi nói rằng không có bảo đảm hội tụ chung.

Để thấy vì sao không có bảo đảm, mạch bỏ phần cực đại và xét một "mảnh hai trạng thái". Ở đó TD(0) khác chính sách phân kỳ khi $\gamma>\tfrac12$. Từ ví dụ này, mạch gọi tên ba yếu tố gây bất ổn và so các thuật toán theo ba yếu tố đó.

Chỗ phải đoán:
- Vì sao "giá trị thăm dò" là một giới hạn. Trang không nói khi khai thác thì tác tử chạy chính sách tham lam, nên cần giá trị của chính sách đó. Sinh viên phải tự nhớ L07-4-10 và Bài 06: **không rút ra được hoàn toàn từ trang chiếu (L07-5-01)**.
- Vì sao bỏ phần cực đại, tức là để tách riêng nguyên nhân thiếu bảo đảm. Trang chỉ có nửa câu "Bỏ cực đại, giữ đích cố định" (L07-5-05).
- Dòng khóa thứ tư nói "thiếu một yếu tố thì có định lý hội tụ". Câu này mâu thuẫn với điều sinh viên vừa học: Sarsa bán gradient có chính sách đổi theo $w$ chỉ thiếu yếu tố "khác chính sách", vậy mà vẫn "có thể dao động" (L07-4-09). Sinh viên không biết tin bên nào: **không rút ra được từ trang chiếu (L07-5-00, L07-5-08)**.

### 2. Các phương pháp

**Q-learning bán gradient (L07-5-01 → L07-5-04)**
- *Ý tưởng:* như Sarsa bán gradient, nhưng mục tiêu dùng giá trị của hành động tốt nhất ở trạng thái kế (theo $\hat q$ hiện tại), thay cho giá trị của hành động kế đã chọn.
- *Các bước bằng lời:*
  1. Quan sát trạng thái đầu.
  2. Chọn hành động ε-tham lam theo tham số hiện tại, thực hiện nó, nhận phần thưởng và trạng thái kế.
  3. Tính mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu là phần thưởng. Nếu không, mục tiêu là phần thưởng cộng chiết khấu nhân giá trị lớn nhất trong các hành động ở trạng thái kế.
  4. Sửa tham số theo đặc trưng của cặp vừa đi, một lượng tỉ lệ với hiệu "mục tiêu trừ ước lượng". Chỉ khối của hành động vừa làm thay đổi.
  5. Quay lại bước 2. Hành động kế được chọn bằng tham số vừa sửa (hình hai chuỗi khối ở L07-5-02 và câu "chạy thật thì…" ở L07-5-03).
- *Vì sao giải được vấn đề:* mục tiêu không phụ thuộc vào lần thăm dò kế tiếp, nên nhắm tới giá trị tham lam. Hình nhánh ở L07-5-01 cho hai mục tiêu $\tfrac{21}8$ và $\tfrac52$, và L07-5-04 cho $\tfrac75>\tfrac{743}{729}$.
- *Khác Sarsa ở đâu:* không cần hành động kế để tính mục tiêu. Thứ tự là "mục tiêu → cập nhật → chọn kế". Dữ liệu sinh từ hành vi $b$, khác với chính sách đích.
- *Chỗ không kể lại được:*
  - Hai hệ số $\tfrac58$, $\tfrac18$ dưới $(\mathrm M,\mathrm{ch})$, $(\mathrm N,\mathrm{ch})$ là tỉ lệ ghé cặp dưới $b$. Trang không cho đường tính (cần $\mu_b=(\tfrac56;\tfrac16)$ nhân xác suất chậm $\tfrac34$). Số $\tfrac78$ ở vế phải không có đường tính nào. **Không rút ra được từ trang chiếu (L07-5-04).**
  - Vì sao chỉ cần hàng đầu để giải $w_{\mathrm{ch}}$: mục tiêu dùng chậm nên hàng chậm chỉ chứa $w_{\mathrm{ch}}$. Trang không nói điều này (L07-5-04).
  - Hàng thứ hai của hình (hành vi chọn đều) cho thấy gì. Trang không nhắc rằng Sarsa với cùng hành vi này *không nhất quán* (L07-4-09), nên ý "Q-learning học được giá trị tham lam từ dữ liệu chọn đều" bị mất. Trang cũng không nói "chọn đều" ứng với $\varepsilon=1$ trong lời gọi CHỌN-ε-THAM-LAM của listing (L07-5-02, 5-04).
  - Dòng 2.2, 2.3 và tên MỤC-TIÊU-CỰC-ĐẠI được tô màu, nhưng không có chú thích "dòng tô là chỗ khác Sarsa" như ở L07-3-04 (L07-5-02).

**Phản ví dụ: TD(0) khác chính sách trên mảnh hai trạng thái (L07-5-05, L07-5-06)**
- *Ý tưởng:* chỉ cập nhật chuyển $s_1\to s_2$. Mục tiêu $\gamma\cdot2w$ bằng $2\gamma$ lần dự đoán $w$. Khi $2\gamma>1$, mỗi lần kéo $w$ về mục tiêu lại đẩy mục tiêu đi xa hơn.
- *Các bước bằng lời:*
  - Mỗi lần ghé $s_1$, sai số bằng "mục tiêu lấy từ $s_2$ trừ dự đoán ở $s_1$". Tham số được cộng một phần sai số này, tức là nhân với $1+\alpha(2\gamma-1)$.
  - Chuyển ra khỏi $s_2$ do hành vi đi, nhưng chính sách đích không chọn, nên không được cập nhật. Sai số ở $s_2$ không bao giờ được sửa.
  - Nếu học theo chính sách, mỗi chuyển được cập nhật một lần. Phần kéo về $-4\alpha w$ thắng phần đẩy ra $\alpha(2\gamma-1)w$.
- *Vì sao trả lời được câu hỏi của mạch:* thiếu bảo đảm là thật, kể cả khi đã bỏ phần cực đại và chính sách đích cố định.
- *Chỗ không kể lại được:*
  - "Mảnh" là gì, mảnh này liên quan gì tới xe đua ($x=1$, $x=2$ trùng với Mát, Nóng), và mũi tên đứt ra khỏi $s_2$ đi đâu. **Không rút ra được từ trang chiếu (L07-5-05).**
  - Vì sao học khác chính sách lại "bỏ" một chuyển. Nhãn "hành vi đi, đích bỏ" nêu hiện tượng mà không nêu cơ chế: chỉ chuyển mà chính sách đích chọn mới được dùng để cập nhật (L07-5-05).

**Bộ ba bất ổn (L07-5-07, L07-5-08)** là một khái niệm, không phải thuật toán.
- Định nghĩa giờ tự đủ nghĩa: kể đủ ba yếu tố.
- Hình Venn ghi mỗi yếu tố bằng một chi tiết của mảnh: "w chung", "dùng ước lượng kế", "bỏ chuyển từ $s_2$".
- Bảng so sánh có hai ví dụ đủ ba yếu tố: một phân kỳ, một có điểm dừng. Bảng cũng có hai phi ví dụ, mỗi cái thiếu đúng một yếu tố.
- Chưa có phi ví dụ nào chỉ thiếu bootstrap.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (L07-5-01) | Phần thưởng vừa nhận cộng chiết khấu nhân giá trị ước lượng của hành động tốt nhất ở trạng thái kế. Đó là cái đích để kéo ước lượng của cặp vừa đi | — |
| $w\leftarrow w+\alpha\delta_tx(S_t,A_t)$ (L07-5-01) | Sửa tham số theo đặc trưng của cặp vừa đi, tỉ lệ với sai số | $\delta_t$ chỉ được hiểu qua dòng thay số $\delta_2=\tfrac{21}8-\hat q(\mathrm M,\mathrm{nh})$; chấp nhận được vì đã định nghĩa ở L07-4-05 |
| $Y_2=2+\tfrac12\max(\tfrac54;1)$, $\delta_2$, $w_{\mathrm{nh}}$ (L07-5-01) | Hình cho thấy $\tfrac54=2\cdot\tfrac58$ (chậm ở Nóng) và $1=2\cdot\tfrac12$ (nhanh ở Nóng); số $\tfrac12$ trong $\delta_2$ có nhãn $\hat q(\mathrm M,\mathrm{nh})$ | Vì sao Sarsa lấy nhánh nhanh (đó là lần thăm dò trong dữ liệu) thì hình không ghi |
| $\mathbf A_{11}=\tfrac58\cdot\tfrac12+\tfrac18\cdot\tfrac52$, $\tfrac58w_{\mathrm{ch}}=\tfrac78$ (L07-5-04) | Mỗi cặp góp "tỉ lệ ghé × đặc trưng × (đặc trưng − γ·đặc trưng kế)"; $\tfrac12=1\cdot(1-\tfrac12)$, $\tfrac52=2\cdot(2-\tfrac12\cdot\tfrac32)$ | **Không rút ra được từ trang chiếu:** $\tfrac58$, $\tfrac18$ là gì về số, và $\tfrac78$ đến từ đâu |
| $w_n=(1+\alpha(2\gamma-1))^nw_0$ (L07-5-05) | Mỗi cập nhật nhân $w$ với một hệ số. Số $2\gamma$ đo mục tiêu đổi theo $w$, số 1 đo dự đoán đổi theo $w$. Hệ số lớn hơn 1 khi $\gamma>\tfrac12$. Có dòng thay số $w_0=1$, $\alpha=\tfrac14$, $\gamma=\tfrac34\Rightarrow\tfrac98$ và ô $(1;2)\to(\tfrac98;\tfrac94)$ | — |
| (1), (2), (1)+(2) (L07-5-06) | Ở $s_2$, mục tiêu là 0 (kết thúc), dự đoán $2w$, nhân đặc trưng 2. Cộng hai chuyển thì hệ số âm vì $5-2\gamma>0$ | Hình không đánh số (1), (2), nên chữ phải trỏ ngược xuống công thức bên dưới |
| $\mathbf A=\sum\tfrac12x(s)[x(s)-\gamma x(s')]$, $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (L07-5-10) | Ma trận $\mathbf A$ của mạch 3 viết theo từng chuyển. $\mathbf A>0$ thì kỳ vọng kéo $w$ về 0 | Số $\tfrac12$ là tỉ lệ của mỗi chuyển; chỉ đoán được qua chữ "cùng tần suất" |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-5-01: nối $\tfrac{743}{729}$ với Sarsa, nói vì sao là giới hạn | Làm một phần | Đã có "Sarsa, ε=½, dừng ở … : giá trị thăm dò, chưa phải tham lam". Còn thiếu ý "khi khai thác thì chạy chính sách tham lam" |
| L07-5-01: ghi nhãn số $\tfrac12$ trong $\delta_2$ | Đã làm, tốt | Có nhãn $\hat q(\mathrm M,\mathrm{nh})$ |
| L07-5-01: nhãn hai nhánh "Sarsa: hành động kế do thăm dò" / "Q-learning: tốt nhất theo $\hat q$" | Chưa làm | Nhánh chỉ ghi "Sarsa", "Q-learning" |
| L07-5-02: thêm "Đầu vào:", thống nhất chữ ký hàm con với mạch 4 | Đã làm, tốt | "Đầu vào: như Sarsa bán gradient"; CHỌN-ε-THAM-LAM cùng chữ ký với L07-4-06 |
| L07-5-02/5-04: nối hành vi $b$, $\varepsilon_k=1$ với listing | Chưa làm | — |
| L07-5-03: chú thích ô tô | Đã làm, nhưng cách viết dễ hiểu sai | "Ô tô: khác cột Sarsa." Trong bài về xe đua, "ô tô" dễ đọc thành chiếc xe. Ô $Y_t$ được tô nhưng trang không có cột $Y$ của Sarsa để so, còn ô $\delta_t$ khác Sarsa lại không được tô |
| L07-5-03: đường tính $\delta=-\tfrac{193}{16}$ | Chưa làm | Nhỏ |
| L07-5-04: đường tính $\tfrac58$, $\tfrac78$ | Làm một phần | $\mathbf A_{11}$ đã tách thành hai số hạng có nhãn cặp, kèm số hạng tổng quát "mỗi cặp". Còn thiếu $\mu_b$ và $c_1=\tfrac78$ |
| L07-5-04: nói nghĩa của $\tfrac75>\tfrac{743}{729}$ | Đã làm | "$w_{\mathrm{ch}}$ lớn hơn của Sarsa: mục tiêu nhắm giá trị tham lam" |
| L07-5-04: đối chiếu hàng "chọn đều" với Sarsa không nhất quán | Chưa làm | Hàng hai vẫn chưa có thông điệp |
| Chuyển L07-5-04 → 5-05 | Làm một phần | "Bỏ cực đại, giữ đích cố định: dự đoán trên mảnh hai trạng thái." Đủ để biết làm gì, chưa nói vì sao làm |
| L07-5-05: giải thích "mảnh", đích làm gì ở $s_2$, ghi $w_0=1$ | Làm một phần | Đã có $w_0=1$ ở dòng thay số và nhãn "hành vi đi, đích bỏ / không cập nhật". "Mảnh" vẫn chưa được giải thích |
| L07-5-05: hình bậc thang $w_n$ | Chưa làm | — |
| L07-5-06: câu trực giác có số, nêu giả thiết tần suất, sửa "$4>2\gamma-1$" | Đã làm, tốt | "Mục tiêu bằng $2\gamma>1$ lần dự đoán…", "mỗi chuyển một lần", "$5-2\gamma>0$" |
| L07-5-06: bỏ dòng "∅" để về dưới trần 40 | Chưa làm | Trang vẫn khoảng 46 âm tiết (xem dưới) |
| L07-5-07: định nghĩa tự đủ nghĩa, dùng "Nhắc lại:" | Đã làm, tốt | — |
| L07-5-08: thêm hàng Q-learning, phi ví dụ thiếu đúng một yếu tố, đưa tính chất lên trang | Đã làm, tốt | Hàng Monte Carlo (thiếu hai yếu tố) đã bỏ. Có dòng "Đủ ba yếu tố: có thể phân kỳ, không buộc phân kỳ." Flappy Bird đặt sau tính chất |
| L07-5-08: phi ví dụ thiếu bootstrap, vẽ Flappy Bird, giải thích "thử sơ bộ" | Chưa làm | — |
| Dòng khóa "mỗi cách tránh bộ ba có giới hạn riêng" | Đã sửa dòng khóa | Dòng mới "thiếu một yếu tố thì có định lý hội tụ" lại nói quá (xem dưới) |
| L07-5-09: bỏ chữ "ổn định", đáp án khớp nghĩa "bảo đảm" | Làm một phần | Đã bỏ "ổn định", phương án b đúng nghĩa. Phương án a "Hội tụ." mơ hồ: lời giải phân biệt "có điểm dừng" với "được bảo đảm hội tụ", nhưng phương án a không nói "được bảo đảm" |
| L07-5-10/11: bài tập tổng hợp thật sự | Chưa làm | Vẫn chỉ quanh mảnh. Câu (a) đọc thẳng từ mệnh đề ở L07-5-05; câu (c) trùng dòng (1)+(2) ở L07-5-06 |

Tóm lại, các sửa về **khung khái niệm, định nghĩa, câu trực giác và bảng so sánh** đã được làm tốt. Các sửa về **đường tính ở L07-5-04, chú thích hình và bài tập tổng hợp** mới làm một phần hoặc chưa làm.

---

## Kiểm trình tự (NT-RL-14): cả bài, mười bước, hai bài toán

| Bước | Dự đoán | Điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | Đủ |
| 2. Ví dụ | L07-1-07 (xe đua, $x=(1;2)$, hai lượt) | L07-4-02 (đặc trưng cặp trên xe đua) | Một ví dụ chung |
| 3. Ứng dụng có nguồn | L07-1-09 | L07-1-09, L07-4-03 | Đủ. Flappy Bird ở L07-5-08 không ghi nguồn |
| 4. Tính chất | L07-2-01 → 2-07 | L07-4-04 | Đủ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 | L07-4-05 | Đủ |
| 6. Listing | L07-2-09 | L07-4-06 | Đủ |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 | Đủ |
| 8. Cài đặt | L07-2-11 | L07-4-08 | Đủ |
| 9. Đánh giá | L07-2-12 → 2-14 | L07-4-09 | Đủ |
| 10. Cải tiến, vòng rút gọn | TD(0): L07-3-01 → 3-11 (giới hạn: "lượt dài trung bình 8 bước") | **Q-learning: L07-5-01 → 5-08** | Xem dưới |
| Bài tập | L07-2-16, L07-3-12 | L07-4-11, L07-5-10/11 | L07-5-10/11 vừa là bài cuối mạch vừa là bài tổng hợp |

**Vòng rút gọn của mạch 5:**
- Giới hạn của Sarsa bằng một con số ($\tfrac{743}{729}$), ý tưởng và một cập nhật tính tay: L07-5-01 ✓
- Listing có dòng đổi được tô: L07-5-02 ✓ (thiếu chú thích dòng tô)
- Chạy tay hiện dần: L07-5-03 ✓
- Đánh giá: điểm dừng và "không có bảo đảm hội tụ chung" ở L07-5-04, chi phí $O(dm)$ ở L07-5-02 ✓
- Phản ví dụ phân kỳ: L07-5-05, 5-06 ✓
- Bộ ba bất ổn: L07-5-07, 5-08 ✓
- Câu hỏi: L07-5-09 ✓; bài tập và lời giải: L07-5-10, 5-11 ✓

**Chỗ lệch (tính vào "Mạch dẫn dắt"):**
1. **Khung khái niệm của bộ ba còn hai lỗ.**
   - Ví dụ (mảnh, L07-5-05/06) đứng trước định nghĩa (L07-5-07). Hình Venn có gắn lại ví dụ vào định nghĩa, nên lỗi này nhẹ.
   - Không có phi ví dụ nào chỉ thiếu bootstrap.
2. **Dòng khóa thứ tư nói quá.** "Thiếu một yếu tố thì có định lý hội tụ" sai với Sarsa bán gradient khi chính sách đổi theo $w$: Sarsa chỉ thiếu "khác chính sách", nhưng L07-4-09 và L07-6-02 ghi "có thể dao động". Bảng L07-5-08 thì viết cẩn thận ("π cố định"), nên dòng khóa và bảng lệch nhau.
3. **Bài tập tổng hợp không tổng hợp** (L07-5-10/11). Bài không chạm tới Monte Carlo, Sarsa hay xe đua. Tiêu đề cũng không báo đây là bài tổng hợp.
4. **Chuyển L07-5-04 → 5-05** đổi cùng lúc từ điều khiển sang dự đoán và từ xe đua sang mảnh. Câu dẫn mới nói làm gì, chưa nói để làm gì.

---

## Kiểm các yêu cầu chung

- **Trường hợp riêng:** L07-5-02 có câu "Với đặc trưng chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng" ✓.
- **Giả thiết đúng như ghi chú:**
  - "Không có bảo đảm hội tụ chung" ở L07-5-04 ✓.
  - Hàng "TD(0) bán gradient, π cố định → về $w_{\mathrm{TD}}$" ở L07-5-08 khớp điều kiện học theo chính sách ✓.
  - Dòng khóa thứ tư ở L07-5-00 thì nói quá, như đã nêu.
- **Ranh giới với Bài 05–06:** học khác chính sách chỉ được nhắc lại bằng "Nhắc lại:" ✓; Q-learning dạng bảng chỉ có một dòng kết quả ✓.
- **Câu chưa đủ nghĩa hoặc là cụm cụt:**
  - L07-5-05: nhãn "hành vi đi, đích bỏ".
  - L07-5-04: "mỗi cặp: $\mu\cdot x(s)[\dots]$" chưa nói đây là phần mỗi cặp góp vào $\mathbf A_{11}$.
  - L07-5-03: "Ô tô: khác cột Sarsa."
  - L07-5-09: phương án "Hội tụ.", "Phân kỳ." quá ngắn nên mơ hồ.
- **Tên chưa giải thích ở lần dùng đầu:**
  - "mảnh hai trạng thái" (L07-5-05);
  - "thử sơ bộ" (L07-5-08);
  - $\mathbf A_{11}$: chỉ số 11 chưa giải thích là hàng chậm, cột chậm (L07-5-04).
- **Mật độ:** L07-5-06 là trang "Ý tưởng chứng minh" có hình, nên trần 40 âm tiết. Trang đếm được khoảng 46:
  - ba gạch đầu dòng: 14 + 11 + 10;
  - dòng "∅: trạng thái kết thúc": 5;
  - nhãn "nếu học theo chính sách": 6 (dài hơn 5 âm tiết nên tính đủ).

  Các trang khác đều dưới trần: L07-5-01 khoảng 34, L07-5-03 khoảng 37, L07-5-04 khoảng 36.
- **Ví dụ chung (TB25):** mảnh dùng $x=1$, $x=2$ như Mát, Nóng, nhưng có $\gamma=\tfrac34$ và có tính tay đầy đủ. Xem mục Câu hỏi cho tác giả.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|
| L07-5-00, L07-5-08 | Ý đồ; Cân bằng trực giác–chứng minh | Dòng khóa "thiếu một yếu tố thì có định lý hội tụ" sai với Sarsa có chính sách đổi theo $w$ | Sửa thành "chính sách cố định, thiếu một yếu tố: có định lý hội tụ". Trong bảng L07-5-08 giữ chữ "π cố định" |
| L07-5-04 | Liên kết ví dụ–toán; Hiểu trực quan | $\tfrac58$, $\tfrac18$ không có đường tính; $\tfrac78$ không có đường tính nào; không nói vì sao chỉ cần hàng chậm | Thay dòng "mỗi cặp: …" bằng công thức hiển thị thứ hai: $\eta_b=(20;4),\ \mu_b=(\tfrac56;\tfrac16);\ \ \mu_b\cdot\tfrac34=(\tfrac58;\tfrac18);\ \ c_1=\tfrac58\cdot1\cdot1+\tfrac18\cdot1\cdot2=\tfrac78$. Đổi câu đầu thành "Hành vi $b$ với $\varepsilon=\tfrac12$; mục tiêu dùng chậm ở trạng thái kế, nên hàng chậm chỉ chứa $w_{\mathrm{ch}}$." |
| L07-5-04 | Ý đồ; Mạch dẫn dắt | Hàng "hành vi chọn đều" không có thông điệp | Thêm nhãn ngắn cạnh hàng 2: "Sarsa: không nhất quán" (5 âm tiết, không tính). Đổi nhãn khối thành "hành vi chọn đều, $\varepsilon=1$" để nối với lời gọi CHỌN-ε-THAM-LAM ở dòng 2.2 của listing |
| L07-5-06 | Mật độ (trần 40); Trực quan hóa | Khoảng 46 âm tiết; hình không đánh số (1), (2) | Bỏ dòng "∅: trạng thái kết thúc", ghi "kết thúc ∅" ngay trong ô của hình. Rút nhãn thành "theo chính sách". Gắn nhãn "(1)", "(2)" vào hai hàng của hình. Trang còn khoảng 35 âm tiết |
| L07-5-05 | Hiểu trực quan; tên ở lần dùng đầu | "Mảnh" chưa giải thích; không nói vì sao chuyển ra khỏi $s_2$ bị bỏ; mũi tên đứt không có đích | Cho mũi tên đứt đi vào một đám mây xám ghi "MDP còn lại" (4 âm tiết, không tính). Đổi nhãn thành "đích không chọn: không cập nhật". Trong hai nút ghi "như Mát", "như Nóng" để thấy mảnh dựng trên xe đua |
| L07-5-08 | Mạch dẫn dắt (khung khái niệm) | Thiếu phi ví dụ chỉ thiếu bootstrap | Thêm hàng "Mảnh, mục tiêu lợi tức: có / không / có → hệ số $1-\alpha=\tfrac34$, bị chặn". Nếu bảng chỉ được 4 hàng, chuyển hàng Q-learning xe đua vào dòng tính chất: "Đủ ba yếu tố: có thể phân kỳ, không buộc phân kỳ; Q-learning trên xe đua có điểm dừng nhất quán." |
| L07-5-08 | Trực quan hóa; ứng dụng có nguồn | Flappy Bird chỉ là chữ; "thử sơ bộ" chưa giải thích; không ghi nguồn | Ghi "Flappy Bird (bài thực hành, Fourier bậc 3): $\lVert w\rVert$ lớn nhất khi huấn luyện". Vẽ hai thanh ngang trên trục logarit: 1 895,1 (Q-learning) và 15,1 (Sarsa). Trang "So sánh …" được trần 80 âm tiết |
| L07-5-09 | Mạch dẫn dắt | Phương án a "Hội tụ." mơ hồ: thực tế có thể hội tụ, chỉ là không có bảo đảm | a. "Có định lý bảo đảm tới $(\tfrac75;-\tfrac{19}{36})$." c. "Đủ bộ ba nên chắc chắn phân kỳ." Lời giải: "b; a sai vì có điểm dừng chưa kéo theo hội tụ tới nó; c sai vì bộ ba chỉ là điều kiện có thể phân kỳ." |
| L07-5-10/11 | Mạch dẫn dắt | Bài tổng hợp hẹp và trùng L07-5-05/06 | Xem đề xuất 6 |
| L07-5-01 | Ý đồ; Trực quan hóa | Chưa nói vì sao giá trị thăm dò là giới hạn; nhánh Sarsa không ghi lý do chọn nhanh | Câu đầu: "…: giá trị khi còn thăm dò; khai thác thì chạy chính sách tham lam." (thêm khoảng 5 âm tiết, trang lên khoảng 39). Nhãn nhánh: "Sarsa: kế thăm dò", "Q-learning: tốt nhất" (≤ 5 âm tiết, không tính) |
| L07-5-02 | Từ lý thuyết đến thuật toán | Dòng tô không có chú thích | Thêm "Dòng tô: khác Sarsa bán gradient." (khoảng 7 âm tiết, trang lên khoảng 38) |
| L07-5-03 | Liên kết ví dụ–toán; câu đủ nghĩa | "Ô tô" dễ đọc thành chiếc xe; ô $Y_t$ được tô mà không có $Y$ của Sarsa để so | Đổi thành "Ô tô vàng: khác Sarsa". Trong mỗi ô $Y_t$ được tô, thêm số xám nhỏ "(Sarsa: $\tfrac52$)", "(Sarsa: $-\tfrac32$)", "(Sarsa: $-3$)", lấy từ L07-4-07 |

---

## Đề xuất trình bày (theo trang, không thêm trang)

**1. L07-5-01: cho hình nhánh tự kể lý do.**
- Nhánh đứt ghi "Sarsa: kế thăm dò, mục tiêu $\tfrac52$". Nhánh liền ghi "Q-learning: tốt nhất, mục tiêu $\tfrac{21}8$".
- Thêm một dấu "≠" nhỏ giữa hai ô mục tiêu.
- Sinh viên sẽ thấy hai mục tiêu khác nhau chỉ vì một lần thăm dò. Đó chính là lý do đổi sang mục tiêu cực đại.

**2. L07-5-04: một dòng tính cho mỗi số.**
- Công thức hiển thị thứ hai như ở bảng trên: $\eta_b$, $\mu_b$, tỉ lệ ghé cặp, $c_1$.
- Hình giữ hai hàng. Hàng 1 thêm nhãn "Sarsa: $(1{,}019;-0{,}885)$". Hàng 2 thêm nhãn "Sarsa: không nhất quán", vẽ mũi tên vòng đứt mờ bên dưới để đối chiếu với mũi tên vòng liền của Q-learning.
- Hình sẽ đọc được mà không cần lật lại L07-4-09.

**3. L07-5-05: biến ô vàng thành hình quá trình.**
- Thay ô "$(1;2)\to(\tfrac98;\tfrac94)$" bằng biểu đồ bậc thang $w_n$ với $n=0,\dots,4$.
- Dãy đỏ đi lên (khác chính sách, hệ số $\tfrac98$): $1;\ 1{,}13;\ 1{,}27;\ 1{,}42;\ 1{,}60$.
- Dãy xanh đi xuống (thêm chuyển ra khỏi $s_2$, hệ số kỳ vọng $\tfrac9{16}$): $1;\ 0{,}56;\ 0{,}32;\ 0{,}18;\ 0{,}10$.
- Chú thích: "$w_0=1$, $\alpha=\tfrac14$, $\gamma=\tfrac34$".
- Dãy xanh chuẩn bị luôn cho câu (c) của bài tập.

**4. L07-5-06: hình tự mang lời chứng minh.**
- Ngoài các sửa về mật độ, ghi độ dài trên hai mũi tên: "đẩy ra $\alpha(2\gamma-1)w$" và "kéo về $4\alpha w$".
- Cho mũi tên xanh dài hơn mũi tên đỏ đúng theo tỉ lệ khi $\gamma=\tfrac34$: $4$ so với $\tfrac12$.

**5. L07-5-08: bảng đọc thành "đủ ba yếu tố ↔ bỏ đúng một yếu tố".**
- Xếp hàng theo thứ tự: đủ ba yếu tố (mảnh, phân kỳ) → bỏ dùng chung tham số (Q-learning dạng bảng) → bỏ bootstrap (mảnh, mục tiêu lợi tức) → bỏ khác chính sách (TD(0), π cố định).
- Tô đỏ ô "không" ở mỗi hàng phi ví dụ.
- Ngay dưới bảng là dòng tính chất có ví dụ Q-learning xe đua, rồi đến hai thanh Flappy Bird.

**6. L07-5-10/11: bài tập tổng hợp thật sự.** Đổi tiêu đề thành "Bài tập tổng hợp: bộ ba bất ổn trên mảnh hai trạng thái". Giữ bốn câu:
- (a) Với $\gamma=\tfrac9{10}$, $\alpha=\tfrac14$: hệ số nhân và số cập nhật để $w>10$. Đáp án $\tfrac65$; $(\tfrac65)^{12}\approx8{,}92$, $(\tfrac65)^{13}\approx10{,}70$, nên cập nhật thứ 13.
- (b) Thêm chuyển $s_2\to$ kết thúc: tính $\mathbf A$ và hệ số kỳ vọng. Đáp án $\mathbf A=\tfrac85$, hệ số $\tfrac35$.
- (c) Thay mục tiêu TD bằng lợi tức (Monte Carlo gradient, mạch 2), mọi thưởng bằng 0: hệ số $\tfrac34$.
- (d) Xếp (a), (b), (c), Sarsa và Q-learning bán gradient trên xe đua theo ba yếu tố, và nêu bảo đảm của từng trường hợp.

Câu cuối ở L07-5-11 nên ghi "$\gamma=\tfrac12$ của xe đua cho hệ số 1: đúng ngưỡng" để nối mảnh với ví dụ chung.

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.

1. **Mảnh hai trạng thái và TB25.** Mảnh dùng $\gamma=\tfrac34$ và có tính tay đầy đủ (mệnh đề, chứng minh, bài tập). Luật chỉ cho ví dụ phụ là một hình kết quả, không tính tay. Còn ví dụ phản chứng thì được tính là dùng lại ví dụ chung khi "dựng trên chính ví dụ chung". Với $\gamma=\tfrac12$ của xe đua, hệ số nhân bằng đúng 1 nên không thể hiện được phân kỳ. Đề bài lại đòi có phản ví dụ phân kỳ. Tác giả có coi mảnh (đặc trưng của Mát, Nóng, đổi $\gamma$) là "dựng trên ví dụ chung" không?
2. **Một bài tập cho hai vai.** L07-5-10 vừa là trang "Bài tập: …" cuối mạch vừa là bài tổng hợp có lời giải. Trang này còn dẫn "Bài tập 07.6 của ghi chú bài giảng", trong khi luật nói trang cuối mạch nêu một bài *của tệp bài tập* (L07-6-06 ghi 07.14, 07.15 cho mạch 5). Tách thành hai bài sẽ vượt trần 72 trang. Cách gộp hiện nay có được chấp nhận không?
3. **Bảng có tính là danh sách không?** Có bị giới hạn 4 hàng theo luật "≤ 4 mục danh sách" không? Nếu không, L07-5-08 có thể giữ cả hàng Q-learning xe đua lẫn hàng phi ví dụ thiếu bootstrap.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: trang mở mạch nêu giới hạn bằng con số $\tfrac{743}{729}$, và có câu dẫn sang mảnh; còn phải đoán vì sao giá trị thăm dò là giới hạn khi khai thác (L07-5-01), và dòng khóa thứ tư mâu thuẫn với Sarsa (L07-5-00) |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: kể được ý tưởng, các bước, thứ tự "mục tiêu → cập nhật → chọn kế" và cơ chế phân kỳ; còn tỉ lệ ghé dưới $b$ và $\tfrac78$ không có đường tính (L07-5-04), và cơ chế "đích bỏ" chưa nói (L07-5-05) |
| Mạch dẫn dắt | 8 | Mốc 8: vòng rút gọn đủ bước, bảng đã có hàng Q-learning và phi ví dụ đúng một yếu tố; còn thiếu phi ví dụ bootstrap, bài tổng hợp chưa tổng hợp (L07-5-10/11), và chuyển L07-5-04 → 5-05 chưa nêu lý do |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình nhánh, hai chuỗi khối, vòng nhất quán, trục đẩy/kéo và Venn đều mang ý chính; còn quá trình $w_n$ (L07-5-05) và so sánh Flappy Bird (L07-5-08) viết bằng chữ, hình L07-5-06 thiếu nhãn (1), (2) |
| Liên kết ví dụ–toán | 8 | Mốc 8: phần lớn số hạng đã có nghĩa ($\hat q(\mathrm M,\mathrm{nh})$, $w_0=1$, nhãn cặp của $\mathbf A_{11}$); còn $\tfrac58$, $\tfrac18$, $\tfrac78$ (L07-5-04) và số $\tfrac12$ trong gợi ý (L07-5-10) chưa có nghĩa trên trang |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mệnh đề phân kỳ có trực giác có số và dòng chứng minh; tính chất "không buộc phân kỳ" có bằng chứng trên xe đua; điểm dừng của Q-learning thiếu một dòng tính, và câu "thiếu một yếu tố thì có định lý" nói quá |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng mục tiêu cực đại và việc chọn sau cập nhật đều gắn với ý tưởng ở L07-5-01; còn hành vi $b$ ($\varepsilon=\tfrac12$, chọn đều là $\varepsilon=1$) chưa gắn với dòng 2.2, và dòng tô thiếu chú thích (L07-5-02) |
