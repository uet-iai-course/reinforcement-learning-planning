# Nhận xét của Claude CLI (thay Codex): mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `7504d19` cộng thay đổi chưa commit; 12 trang (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/4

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa: Mạch 4 «Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính» (L07-4-00 → L07-4-11)

Tôi đã đọc 12 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước (`nhan-xet-truoc.md`), rồi tính lại mọi con số trên trang:

- **Chạy tay (L07-4-07):** cả bảy hàng đúng. Nhãn «hòa / tham lam / thăm dò» cũng đúng: hàng 2 chọn nhanh vì ½ > 0; hàng 3 chọn nhanh trong khi 5/4 > 1; hàng 5 chọn nhanh trong khi 5/8 > −5; hàng 6 chọn nhanh trong khi 3/16 > −10.
- **Điểm cố định với giả sử π_ch, ε = ½ (L07-4-09):**
  - Phân bố cặp (M,ch), (M,nh), (N,ch), (N,nh) là (15, 5, 3, 1)/24.
  - Hàng chậm của 𝐀w = 𝐜 là ¾·w_ch − ⅛·w_nh = ⅞. Hàng nhanh là −15/128·w_ch + 43/128·w_nh = −5/12. Hai hàng cho w ≈ (1,019; −0,885).
- **Điểm cố định với hành vi chọn đều (L07-4-09):** 11/16·w_ch − 3/16·w_nh = 5/8 và −9/64·w_ch + 47/64·w_nh = −7/4, cho (67/245; −571/245). Đúng.
- **Câu hỏi L07-4-10:** (−0,323; −3,082) khớp với số đã kiểm lần trước.

Không có lỗi số học.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 2–3 học $\hat v(s,w)$ cho một chính sách cố định. Hình ở L07-4-01 cho thấy: khi không biết mô hình, $\hat v$ không so được «chậm» với «nhanh» ở Mát, vì nhánh nhanh có thể sang Mát hay Nóng với xác suất bị che. Ngược lại, hai ô $\hat q$ thì so trực tiếp được. Vì vậy mạch này học giá trị hành động tuyến tính $\hat q(s,a,w)$ trên đặc trưng của cặp. Mạch đi qua các bước:
1. Dựng đặc trưng cặp.
2. Ứng dụng.
3. Giới hạn mà đặc trưng đặt lên lớp chính sách tham lam: chỉ có π_ch, π_nh, π_deu, còn π₁ tối ưu nằm ngoài.
4. Sarsa bán gradient: ý tưởng, thuật toán, chạy tay, cài đặt.
5. Điểm dừng «nhất quán» và giới hạn «điểm dừng đo chính sách ε-tham lam, gồm cả thăm dò» (L07-4-10).

Chỗ còn hụt: trang nói giá trị là «của chính sách ε-tham lam», nhưng không nói vì sao đó là điều xấu (chính sách đem dùng là tham lam, nên giá trị học được lệch khỏi giá trị của nó). Ý này **không rút ra được từ trang chiếu** (L07-4-10). Sinh viên sẽ không thấy giới hạn này mở ra cải tiến kế tiếp.

### 2. Các phương pháp

**Sarsa bán gradient** (L07-4-05 → L07-4-08)
- *Ý tưởng trong một câu:* giữ mục tiêu của Sarsa dạng bảng (thưởng cộng giá trị chiết khấu của cặp kế đã chọn), nhưng ghi vào vector tham số dùng chung, nên một cập nhật đổi cả cột của hành động vừa làm.
- *Làm gì, kể bằng lời:*
  1. Đặt tham số bằng 0.
  2. Đầu lượt: quan sát trạng thái, chọn hành động theo ε-tham lam: với xác suất ε chọn đều, còn lại chọn hành động có giá trị lớn nhất; hòa thì chọn đều.
  3. Thực hiện hành động, nhận thưởng và trạng thái kế.
  4. Nếu trạng thái kế chưa kết thúc, chọn luôn hành động kế, *trước khi* cập nhật.
  5. Mục tiêu bằng thưởng cộng γ nhân giá trị của cặp kế. Ở trạng thái kết thúc, mục tiêu chỉ là thưởng.
  6. Sai số bằng mục tiêu trừ giá trị của cặp hiện tại.
  7. Dịch tham số theo đặc trưng của cặp hiện tại, nên chỉ khối của hành động vừa làm đổi.
  8. Sang bước sau và thực hiện đúng hành động kế đã chọn.
- *Vì sao giải được vấn đề:* $\hat q$ so hai hành động mà không cần xác suất chuyển (L07-4-01). Tham số dùng chung làm «cả cột đổi»: ở L07-4-05, cặp Nóng–nhanh chưa ghé mà vẫn đổi từ 0 thành 1.
- *Khác phương pháp trước:*
  - So với Sarsa dạng bảng: ghi vào $w$ (dòng tô ở L07-4-06).
  - So với TD(0) bán gradient: đặc trưng gắn với cặp, mục tiêu dùng cặp kế, hành động do ε-tham lam theo $\hat q$ chọn. Trang không đối chiếu tường minh với TD0-BÁN-GRADIENT, nhưng sinh viên tự so được.
- *Chỗ phải đoán:*
  - Câu «Nhanh ở Mát chọn trước cập nhật nên vẫn được thực hiện» (L07-4-07). Muốn hiểu, sinh viên phải tự tính: sau cập nhật hàng 2, $\hat q(\mathrm M,\mathrm{ch})=\tfrac58>\hat q(\mathrm M,\mathrm{nh})=\tfrac12$, tức nếu chọn *sau* cập nhật thì chậm thắng. Phép so này **không rút ra được từ trang chiếu** (L07-4-07).
  - Cột «w mới» không cho biết khối nào đổi, cũng không cho thấy cập nhật ở Nóng được nhân 2. Ví dụ hàng 2: $w_{\mathrm{ch}}$ tăng $\tfrac14\cdot\tfrac54\cdot2=\tfrac58$. Sinh viên tính lại được, nhưng phải tự tìm.

**Kiểm điểm dừng nhất quán** (L07-4-09, L07-4-10)
- *Ý tưởng:* giả sử một chính sách tham lam, cố định hành vi ε-tham lam theo nó. Khi đó Sarsa là TD(0) trên chuỗi cặp và có điểm cố định TD. Sau đó xem chính sách tham lam tại điểm đó có trùng giả sử không.
- *Kể bằng lời:* với giả sử π_ch, chậm được chọn với xác suất 3/4 (suy được: ½ + ¼), điểm dừng là (1,019; −0,885). So hai hệ số thì vẫn là π_ch, nên nhất quán. Với giả sử π_deu (chọn đều), điểm dừng cho π_ch, nên không nhất quán. Câu hỏi L07-4-10 làm nốt π_nh: cũng không nhất quán.
- *Chỗ phải đoán:*
  - Các hệ số ¾, −⅛, ⅞ lấy từ đâu, và vì sao một phương trình hai ẩn lại cho được w: **không rút ra được từ trang chiếu** (L07-4-09).
  - Vì sao $w_{\mathrm{ch}}$ phụ thuộc $w_{\mathrm{nh}}$, trong khi chính sách giả sử chỉ chọn chậm: **không rút ra được từ trang chiếu** (L07-4-09). Đây lại chính là dấu vết của «giá trị thăm dò» (xem đề xuất ở L07-4-09).
  - «Tham lam đổi theo w thì có thể dao động»: không có trực giác hay nguồn, **không rút ra được từ trang chiếu** (L07-4-09).
  - Vì sao kiểm đúng ba giả sử π_ch, π_deu, π_nh: sinh viên đoán được đó là ba hàng của bảng ở L07-4-04, nhưng trang không nói.

### 3. Các công thức chính

- $x(s,a)=e_a\otimes x(s)$, $\hat q=w^\top x(s,a)$, $\nabla_w\hat q=x(s,a)$ (L07-4-02): khối của hành động $a$ chứa đặc trưng trạng thái, khối khác bằng 0. Giá trị cặp vì vậy là hệ số của hành động nhân mức nóng, và gradient chính là đặc trưng cặp. Hình với w = (1; −1) cho đủ bốn giá trị. Kể được đầy đủ.
- $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ (L07-4-04): mức nóng dương, nên dấu của hiệu chỉ phụ thuộc hiệu hai hệ số, và thứ tự hai hành động giống nhau ở mọi trạng thái. Có dòng thay số −2 và −4. Kể được đầy đủ.
- $Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w)$, $\delta_t=Y_t-\hat q(S_t,A_t,w)$, $w\leftarrow w+\alpha\delta_t x(S_t,A_t)$ (L07-4-05):
  - $Y_t$ là thưởng cộng giá trị chiết khấu của cặp kế đã chọn, giữ cố định khi lấy gradient.
  - $\delta_t$ đo mục tiêu lệch dự đoán bao nhiêu.
  - $x(S_t,A_t)$ chọn khối được sửa.

  Có dòng thay số $Y_0=2$, $w=(0;\tfrac12)$. Kể được đầy đủ.
- $\alpha\,x(s)^2$ (L07-4-08): phần của sai số được sửa ở cặp vừa ghé. Kể được nhờ L07-2-11. Trang không nối «bằng 1 ở Nóng» với việc hai hàng cuối ở L07-4-07 đều đưa $w_{\mathrm{nh}}$ về −5.
- $\mathbb E_\mu[\delta_t x(S_t,A_t)]=\mathbf c-\mathbf Aw=0$ (L07-4-09): nghĩa «cập nhật trung bình bằng 0» lấy được từ Mạch 3. Nhưng dòng $\tfrac34w_{\mathrm{ch}}-\tfrac18w_{\mathrm{nh}}=\tfrac78$ không cho biết đây là hàng nào của hệ, không cho biết mỗi hệ số đo gì, và không có hàng thứ hai: **không rút ra được từ trang chiếu** (L07-4-09).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-4-01: tách nhánh nhanh thành hai mũi tên «?» tới Mát và Nóng | Đã làm | Tốt. Hình giờ đúng với đồ thị L07-1-07 |
| L07-4-01: viết lại Đầu ra; chuyển $\hat q=w^\top x$, $\nabla\hat q$ sang L07-4-02 | Đã làm | Tốt. Hết lỗi dùng $x(s,a)$ trước khi định nghĩa |
| L07-4-02: rút câu phi ví dụ | Đã làm | Vừa trần, nhưng câu «Ô gạch đỏ sai: khối chậm khác 0.» cụt: sai so với cái gì |
| L07-4-03: thêm nguồn, cột đặc trưng, giải thích Flappy Bird | Phần lớn | Có cột Nguồn và Đặc trưng, có câu về Flappy Bird. Chưa làm: chú thích biểu đồ («100 lượt kiểm tra», «một lần huấn luyện» vẫn nằm như nhãn vạch dưới trục); «luật tay», «32 lưới» chưa giải thích; cột Đặc trưng ghi đặc trưng trạng thái, không ghi cách dựng đặc trưng cặp |
| L07-4-04: nhắc lại π₁ | Đã làm | Tốt (nhắc trong ngoặc). Chưa có câu nối sang ba giả sử ở L07-4-09 |
| L07-4-05: nối với chuyển đầu của TD(0) bán gradient | Chưa làm | Chỉ là tinh chỉnh |
| L07-4-06: chú thích phần tô, làm rõ dòng 2.3 | Đã làm | Tốt: có «Các dòng tô khác Sarsa dạng bảng», chú thích «▷ chọn trước cập nhật», «▷ thực hiện $A_{t+1}$» |
| L07-4-06: hoàn chỉnh «Nhắc lại» ε-tham lam | Đã làm | Tốt |
| L07-4-06: thêm $x$ vào chữ ký hàm | Làm sai hướng | Chữ ký ghi «▷ x, ε_k, α_k ở Đầu vào» nhưng trang **không có dòng Đầu vào**. L07-5-02 lại viết «Đầu vào: như Sarsa bán gradient», tức cũng trỏ vào chỗ không có |
| L07-4-07: ghi đủ phép trừ trong δ | Đã làm | Tốt: $\hat q(S_t,A_t)$ hiện bằng màu |
| L07-4-07: đánh dấu tham lam/thăm dò | Đã làm | Tốt, nhưng cột mang tên «$A_{t+1}$» trùng với thành phần cuối của bộ năm. Nên đổi thành «cách chọn $A_{t+1}$» |
| L07-4-07: lưới 2×2 các $\hat q$ sau hai lượt | Thay bằng một câu | Đủ ý, nhưng đó là 4 ký hiệu nội dòng; xem mật độ |
| L07-4-08: thay mục chệch/phương sai bằng điểm cài đặt thật | Đã làm | Bốn mục giờ đều là điểm cài đặt. Nhưng độ chệch–phương sai **bị bỏ hẳn**, không chuyển sang trang đánh giá (xem trình tự) |
| L07-4-08: nối $\alpha x(s)^2=1$ ở Nóng với $w_{\mathrm{nh}}=-5$ | Chưa làm | |
| L07-4-09: hàng 2 đối xứng («giả sử π_deu») | Đã làm | Tốt |
| L07-4-09: định nghĩa «nhất quán» | Đã làm | Có câu «Điểm dừng nhất quán khi tham lam tại đó trùng giả sử.» |
| L07-4-09: một hàng của $\mathbf Aw=\mathbf c$ | Đã làm một nửa | Có dòng ¾, −⅛, ⅞ nhưng không có đường tính, không ghi đây là hàng «chậm» |
| L07-4-09: lưới μ theo cặp, lưới $\hat q$ tại điểm dừng | Chưa làm | |
| L07-4-09: giả thiết chính xác (μ của chính hành vi) | Một phần | «Hành vi cố định … phân bố ghé μ» chưa nói μ là phân bố cặp *của chính hành vi đó* |
| L07-4-10: câu giới hạn «giá trị thăm dò» | Đã làm | Có câu, nhưng ngắn và dùng động từ «đo» không rõ nghĩa |
| L07-4-11: Gợi ý | Chưa làm | Chỉ là tinh chỉnh |

Nhìn chung, các ưu tiên (1), (3), (4) của lần trước đã làm tốt. Ưu tiên (2) mới làm một nửa. Ưu tiên (5) và (6) làm phần lớn.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ | Nhận xét về mạch này |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | Đạt |
| 2. Ví dụ | L07-1-07 | L07-4-02 (xe đua, w = (1; −1)) | Đạt |
| 3. Ứng dụng có nguồn | L07-1-09 | L07-1-09, L07-4-03 | Đạt (có nguồn). Chú thích biểu đồ chưa đủ câu |
| 4. Tính chất | L07-2-01 → 2-07 | L07-4-04 | Đạt, rất tốt |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 | L07-4-05 | Đạt |
| 6. Listing, hàm con | L07-2-09 | L07-4-06 | Đạt, nhưng chữ ký trỏ tới «Đầu vào» không có |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 (7 lượt bấm + kết luận) | Đạt |
| 8. Cài đặt (không mã) | L07-2-11 | L07-4-08 | Đạt |
| 9. Đánh giá | L07-2-12 → 2-14 | L07-4-09 (chi phí $O(dm)$ ở L07-4-08) | Có điểm dừng và điều kiện, có chi phí. **Thiếu độ chệch–phương sai** |
| 10. Cải tiến (vòng rút gọn) | Mạch 3 | Mạch 5: Q-learning, phản ví dụ L07-5-05/06, bộ ba L07-5-07/08 | Lý do chuyển có ở L07-4-10, nhưng chưa đủ sức (xem dưới) |
| Câu hỏi, bài tập | L07-2-15/16, L07-3-11/12 | L07-4-10, L07-4-11; bài tổng hợp có lời giải L07-5-11 | Đạt |

**Chỗ lệch trình tự, tính là điểm trừ «Mạch dẫn dắt»:**
1. **L07-4-08 → L07-4-09 (bước 9):** độ chệch–phương sai của Sarsa không còn ở đâu trong mạch. Lần trước nó nằm nhầm ở trang cài đặt. Bản này xóa đi mà không chuyển sang trang đánh giá.
2. **L07-4-04 → L07-4-09:** ba giả sử π_ch, π_deu, π_nh ở L07-4-09 và L07-4-10 chính là ba hàng của bảng ở L07-4-04, nhưng không trang nào nói điều đó. Sợi chỉ mạnh nhất của mạch («đặc trưng giới hạn lớp tham lam, nên chỉ cần kiểm ba ứng viên») vì vậy bị đứt.
3. **L07-4-03 → L07-4-04:** vẫn chuyển đột ngột, từ biểu đồ ứng dụng sang công thức hiệu hai giá trị. Không có câu nào nói biểu đồ cho thấy gì và vì sao tiếp theo phải xét đặc trưng.
4. **L07-4-09/10 → Mạch 5:** giới hạn «giá trị thăm dò» chỉ là một câu sau lượt bấm ở trang câu hỏi. Trên trang đánh giá không có chỗ nào cho thấy thăm dò đi vào điểm dừng (xem đề xuất về số hạng −⅛·w_nh).

---

## Kiểm các yêu cầu chung của tác giả

- **Trang tiêu đề (L07-4-00):** bốn cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Khung khái niệm:**
  - *Đặc trưng của cặp:*
    - định nghĩa (L07-4-02): có;
    - ví dụ (lưới w = (1; −1)): có;
    - phi ví dụ ((1; 2) ở Nóng–nhanh, vi phạm đúng «khối khác bằng 0»): có;
    - tính chất (L07-4-04): có;
    - liên hệ thực tế: chưa đủ. L07-4-03 ghi «Fourier bậc 3», «ô xếp, 32 lưới», tức đặc trưng trạng thái, mà không nói mỗi hành động có một khối riêng.
  - *Điểm dừng nhất quán:* định nghĩa (câu ở L07-4-09, không có nhãn), ví dụ (hàng 1), phi ví dụ (hàng 2, vi phạm đúng «tham lam trùng giả sử»), tính chất («có thể dao động», «chưa phải bảo đảm hội tụ» ở L07-4-00). **Thiếu liên hệ thực tế.**
- **Trường hợp riêng:** L07-4-00 và L07-4-02 dùng đúng chữ. Đạt.
- **Câu đủ nghĩa:**
  - L07-4-02: «Ô gạch đỏ sai: khối chậm khác 0.»
  - L07-4-10: «Điểm dừng đo chính sách ε-tham lam, gồm cả thăm dò.» Không rõ «đo» nghĩa là gì.
  - L07-4-06: chú thích «▷ … ở Đầu vào» trỏ tới dòng không có trên trang.
- **Tên giải thích ở lần dùng đầu:** «luật tay», «32 lưới» (L07-4-03). «hòa» (L07-4-07) chỉ được giải thích ở trang sau (L07-4-08). Thuật ngữ cũng lẫn: L07-4-09 gọi (1,019; −0,885) là «điểm dừng», L07-4-10 gọi (−0,323; −3,082) là «điểm cố định TD».
- **Mã nội bộ, huy hiệu số:** không có. Đạt.
- **Ranh giới với Bài 05–06:** Sarsa và ε-tham lam chỉ được nhắc lại. Đạt. Giả thiết hội tụ ở L07-4-09 cần thêm «μ là phân bố ghé cặp của chính hành vi đó» để đúng điều kiện «theo chính sách» của ghi chú.
- **Mật độ** (ước tính, nên chạy `deck_lint.py`):
  - L07-4-08 có khoảng 7 ký hiệu nội dòng ($\hat q$, $\hat q$, $m$, $O(dm)$, $\alpha x(s)^2$, $\tfrac14$, $1$), vượt trần 4.
  - L07-4-07 có khoảng 7 ($w$, $\alpha$, $\varepsilon$, $\hat q$, hai vector, $\pi_{\mathrm{ch}}$), vượt trần 4.
  - L07-4-10 có khoảng 6.
  - Các trang khác trong trần.

---

## Góp ý theo trang (còn cần sửa)

**L07-4-09 (hội tụ). Ưu tiên 1.** Đây là chỗ còn nhiều mục «không rút ra được» nhất.
- Gắn nhãn và chú thích dòng công thức thứ hai. Thay «π_ch :» bằng «hàng chậm, giả sử π_ch:», rồi đặt underbrace dưới số hạng $-\tfrac18 w_{\mathrm{nh}}$ với chú thích «(1) hành động kế là nhanh, xác suất ¼ (thăm dò)». Dòng ghi giải: «(1) bằng $-\gamma\cdot\tfrac14\cdot\bigl(\tfrac58\cdot1+\tfrac18\cdot2\cdot\tfrac32\bigr)$; với ε = 0 số hạng này mất.» Chú thích này làm được ba việc:
  - trả lời «vì sao $w_{\mathrm{ch}}$ phụ thuộc $w_{\mathrm{nh}}$»;
  - cho thấy thăm dò đi thẳng vào điểm dừng, tức giới hạn «giá trị thăm dò» hiện ra ngay trên trang đánh giá;
  - nối sang mục tiêu cực đại ở mạch sau mà không phải nêu tên mạch.
- Để hệ số ¾ có đường tính, viết theo đúng mẫu mà L07-5-04 sẽ dùng: $\mathbf A_{11}=\underbrace{\tfrac58\cdot\tfrac58}_{(\mathrm M,\mathrm{ch})}+\underbrace{\tfrac18\cdot\tfrac{23}8}_{(\mathrm N,\mathrm{ch})}=\tfrac34$ và $\mathbf c_1=\tfrac58+\tfrac18\cdot2=\tfrac78$. Hai mạch khi đó dùng cùng một khung, và sinh viên so được 1,019 với 7/5 ở mạch sau. Trang đã có hai công thức hiển thị, nên dòng này thay hẳn dòng $\mathbb E_\mu[\cdot]=\mathbf c-\mathbf Aw$ (nghĩa của dòng đó đã có ở Mạch 3). Cách khác là để dòng này ở ô thứ ba của hình.
- Trong hình, ô thứ tư ghi kết quả so: hàng 1 «1,019 > −0,885 → π_ch», hàng 2 «67/245 > −571/245 → π_ch ≠ π_deu». Như vậy hình đọc được mà không cần chữ ở chỗ khác.
- Chữ (giữ ≤ 40 âm tiết):
  - «Hành vi ε-tham lam cố định, dữ liệu sinh từ chính nó: Sarsa là TD(0) trên chuỗi cặp, tới điểm cố định TD.»
  - «Nhất quán: tham lam tại điểm cố định trùng giả sử, trong ba chính sách mà đặc trưng cho phép.» Câu này vá chỗ đứt với L07-4-04.
  - «Tham lam đổi theo $w$ thì có thể dao động (Gordon 1996).» Đây là một dòng kết quả có nguồn; nguồn đã có ở L07-6-07.
- Độ chệch–phương sai: thêm một vế «mục tiêu chệch như TD(0)», hoặc đưa vào L07-4-08 như đề xuất dưới. Phải chọn một chỗ, để bước 9 đủ.

**L07-4-07 (chạy tay). Ưu tiên 2.**
- Viết lại câu «Nhanh ở Mát chọn trước cập nhật nên vẫn được thực hiện» cho đủ ý: «Hàng 2 chọn nhanh ở Mát lúc $w=(0;\tfrac12)$; sau cập nhật, chậm ở Mát lớn hơn ($\tfrac58>\tfrac12$), nhưng hàng 3 vẫn thực hiện nhanh.» Một cách tốt hơn là chuyển ý này thành hình ở L07-4-08 (xem dưới) rồi bỏ khỏi trang này.
- Đổi tên cột «$A_{t+1}$» thành «cách chọn».
- Trong cột «w mới», tô đậm thành phần vừa đổi (khối chậm hay khối nhanh), cùng màu với ô viền đậm ở hình L07-4-05. Sinh viên khi đó thấy ngay quy tắc «khối của hành động vừa làm».
- Ở lượt bấm 8, thay câu bằng một lưới 2×2 các $\hat q$ (Mát/Nóng × chậm/nhanh: 3/32, −5; 3/16, −10), tô cột chậm, kèm chú thích «tham lam: π_ch». Như vậy trang bớt 4 ký hiệu nội dòng và về trong trần.
- Thêm vào dòng đầu: «Cùng hai lượt của các mạch trước». Sinh viên sẽ hiểu vì sao các bước thăm dò trùng với hai lượt đã biết.

**L07-4-08 (cài đặt).** Trang còn nhiều chỗ trống, nên dùng chỗ đó cho một hình quá trình:
- Dải thời gian ba khối, dùng số của hàng 2–3: «chọn $A_2$ = nhanh, $w=(0;\tfrac12)$, ở Mát: 0 < ½» → «cập nhật: $w=(\tfrac58;\tfrac12)$, giờ ở Mát: ⅝ > ½» → «thực hiện nhanh (đã chọn)». Chú thích hình: «hành động kế được giữ, dù sau cập nhật tham lam đã đổi». Mục 1 khi đó có hình, và câu cụt ở L07-4-07 được giải thích.
- Giảm ký hiệu nội dòng:
  - «Khi hai giá trị hành động bằng nhau, chọn đều.»
  - «Phần sai số được sửa là $\alpha x(s)^2$: một phần tư ở Mát, toàn bộ ở Nóng, nên chuyển cuối mỗi lượt đưa $w_{\mathrm{nh}}$ về −5.» Câu này nối với hàng 4 và hàng 7 ở L07-4-07.

**L07-4-06 (thuật toán).** Đưa tham số vào chữ ký như TD0-BÁN-GRADIENT: «SARSA-BÁN-GRADIENT(x, γ, K, L, (α_k), (ε_k))», rồi bỏ chú thích «▷ … ở Đầu vào». Cách này không tốn âm tiết, và «Đầu vào: như Sarsa bán gradient» ở L07-5-02 có chỗ để trỏ tới. Có thể thêm «▷ như MC-GRADIENT» cạnh CẬP-NHẬT-GRADIENT.

**L07-4-03 (ứng dụng).**
- Đưa «100 lượt kiểm tra, một lần huấn luyện» lên thành một câu chú thích dưới tiêu đề hình: «Số ống trung bình qua 100 lượt kiểm tra, một lần huấn luyện; chưa đủ để kết luận.»
- Thay «luật tay» bằng «luật viết tay». Thay «ô xếp, 32 lưới» bằng «ô xếp (32 lưới chồng lệch)».
- Thêm một câu nối sang trang sau: «Sarsa vượt luật viết tay; chất lượng chính sách vẫn bị đặc trưng giới hạn.» Câu này xóa chỗ chuyển đột ngột sang L07-4-04, đồng thời làm vai «liên hệ thực tế» cho đặc trưng cặp. Nếu bài thực hành dùng một khối Fourier cho mỗi hành động, ghi «Fourier bậc 3, một khối mỗi hành động» ở cột Đặc trưng.

**L07-4-02.** Viết «Ô gạch đỏ không là đặc trưng của (Nóng, nhanh): khối chậm khác 0.»

**L07-4-04.** Thêm vào câu cuối: «… nằm ngoài lớp này; Sarsa với đặc trưng này chỉ có thể dừng ở π_ch, π_nh hoặc π_deu.» Câu này đặt câu hỏi mà L07-4-09 và L07-4-10 trả lời.

**L07-4-10.**
- Viết lời giải bằng chữ để bớt ký hiệu: «Lời giải: b; hệ số chậm lớn hơn hệ số nhanh, nên tham lam là π_ch.»
- Viết lại câu giới hạn: «Giá trị tại điểm dừng là giá trị của chính sách ε-tham lam, gồm cả bước thăm dò, chưa phải giá trị của chính sách tham lam đem dùng.»
- Thống nhất gọi «điểm cố định TD» cho nghiệm, và «điểm dừng nhất quán» cho nghiệm đã qua phép kiểm.

**L07-4-05, L07-4-11 (tinh chỉnh).**
- L07-4-05: một nhãn trong hình «TD(0) bán gradient: cùng δ = 2, nhưng đổi một hệ số chung».
- L07-4-11: «Gợi ý: so mục tiêu của MC-GRADIENT với MỤC-TIÊU-SARSA.»

**Thứ tự ưu tiên:**
1. L07-4-09: chú thích số hạng −⅛·w_nh, đường tính của ¾ và ⅞, kết quả so trong hình, giả thiết chính xác.
2. L07-4-07 và L07-4-08: hình «chọn trước cập nhật», tô khối đổi, lưới $\hat q$.
3. Bổ sung độ chệch–phương sai.
4. L07-4-06: chữ ký hàm.
5. Câu nối L07-4-03 → L07-4-04 → L07-4-09.
6. Mật độ ký hiệu ở L07-4-07, L07-4-08, L07-4-10.

---

## Câu hỏi cho tác giả

1. Muốn sinh viên *thấy* «tham lam đổi theo $w$ thì có thể dao động», cần một lượt chạy mà chính sách tham lam lật qua lại. Trên xe đua với một hệ số mỗi hành động, π_ch là ứng viên nhất quán duy nhất, nên không dựng được dao động nếu không thêm ví dụ thứ hai có tính tay (trái TB25). Tác giả có chấp nhận để ý này chỉ là một dòng kết quả có trích dẫn (Gordon 1996), như tôi đề xuất ở trên, không?
2. Lời giải đủ hai hàng của $\mathbf A$ 2×2 cho cặp ($\mathbf A_{21}=-\tfrac{15}{128}$, $\mathbf A_{22}=\tfrac{43}{128}$, $\mathbf c_2=-\tfrac5{12}$) không vừa trang L07-4-09, và deck đang ở trần 72 trang. Tác giả có muốn đưa phần dựng này vào mạch «Phụ lục» sau Tài liệu tham khảo không? Trang chính khi đó chỉ giữ hàng chậm có chú thích.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | giữa mốc 8 và 9: L07-4-01 cho thấy vì sao cần $\hat q$, và giới hạn «giá trị thăm dò» đã lên L07-4-10, nhưng trang không nói vì sao giới hạn đó là điều xấu, và mục Kể lại còn chỗ không rút ra được ở L07-4-09 |
| Hiểu trực quan thuật toán | 8,5 | giữa mốc 8 và 9: các bước Sarsa kể được bằng lời, khớp listing và lượt chạy có nhãn tham lam/thăm dò, nhưng bước then chốt «chọn trước cập nhật» chỉ có một câu cụt ở L07-4-07, và phép kiểm điểm dừng ở L07-4-09 còn chỗ phải đoán |
| Mạch dẫn dắt | 8 | mốc 8: mười bước giữ đúng thứ tự, nhưng còn thiếu độ chệch–phương sai ở bước 9, chưa nối ba giả sử ở L07-4-09 với ba hàng ở L07-4-04, và L07-4-03 → L07-4-04 chuyển thiếu lý do |
| Trực quan hóa | 8 | mốc 8: hình ở L07-4-01, -02, -04, -05, -09 mang ý chính, nhưng quá trình «chọn trước cập nhật» (L07-4-07, L07-4-08) chỉ có chữ, và hình L07-4-09 không ghi kết quả so hệ số |
| Liên kết ví dụ–toán | 8 | mốc 8: công thức cập nhật và tính chất lớp tham lam có dòng thay số từ xe đua, nhưng các hệ số ¾, −⅛, ⅞ của $\mathbf Aw=\mathbf c$ ở L07-4-09 chưa có nghĩa và chưa có đường tính trên trang |
| Cân bằng trực giác–chứng minh | 8 | mốc 8: tính chất lớp tham lam có trực giác và dòng chứng minh, điểm dừng có ví dụ và phi ví dụ, nhưng điểm cố định thiếu dòng dựng $\mathbf A$, $\mathbf c$ theo cặp, và «có thể dao động» thiếu trực giác hay nguồn |
| Từ lý thuyết đến thuật toán | 8,5 | giữa mốc 8 và 9: mỗi dòng listing gắn với một ý đã nêu (ε-tham lam với L07-4-01, mục tiêu cặp kế với L07-4-05, gradient $x(s,a)$ với L07-4-02, quy tắc hòa với L07-4-08), nhưng chữ ký hàm trỏ tới «Đầu vào» không có trên trang |
