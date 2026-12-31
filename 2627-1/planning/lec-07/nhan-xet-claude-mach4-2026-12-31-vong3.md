# Nhận xét của Claude CLI (thay Codex): mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 12 trang (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét bản sửa: Mạch 4 «Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính» (L07-4-00 → L07-4-11)

Tôi đã đọc 12 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Tôi tính lại mọi con số trên trang:

- **Chạy tay (L07-4-07):** bảy hàng đều đúng. Nhãn «hòa / tham lam / thăm dò» cho $A_{t+1}$ cũng đúng:
  - hàng 3: ở Nóng, chậm $\tfrac54$ lớn hơn nhanh $1$, nên chọn nhanh là thăm dò;
  - hàng 5: ở Mát, $\tfrac58>-5$;
  - hàng 6: ở Nóng, $\tfrac3{16}>-10$.
- **Giả sử π_ch, ε = ½ (L07-4-09):**
  - phân bố cặp (M,ch), (M,nh), (N,ch), (N,nh) là (15, 5, 3, 1)/24;
  - $\mathbf A_{11}=\tfrac58\cdot\tfrac58+\tfrac18\cdot\tfrac{23}8=\tfrac34$, $\mathbf A_{12}=-\tfrac18$, $\mathbf c_1=\tfrac78$;
  - hàng nhanh là $-\tfrac{15}{128}w_{\mathrm{ch}}+\tfrac{43}{128}w_{\mathrm{nh}}=-\tfrac5{12}$;
  - nghiệm $w=(\tfrac{1486}{1458};-\tfrac{215}{243})\approx(1{,}019;-0{,}885)$, khớp với $\tfrac{743}{729}$ ở L07-5-01.
- **Giả sử π_deu (L07-4-09):** $\tfrac{11}{16}w_{\mathrm{ch}}-\tfrac3{16}w_{\mathrm{nh}}=\tfrac58$. Đúng.
- **Giả sử π_nh (L07-4-10):**
  - μ trạng thái $(\tfrac7{10};\tfrac3{10})$;
  - hai hàng của hệ: $17w_{\mathrm{ch}}-6w_{\mathrm{nh}}=13$ và $-63w_{\mathrm{ch}}+723w_{\mathrm{nh}}=-2208$;
  - nghiệm $(-0{,}323;-3{,}082)$. Đáp án b đúng.

Không có lỗi số học.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 2–3 học $\hat v(s,w)$ để đánh giá một chính sách cố định. L07-4-01 cho thấy khi không biết mô hình thì $\hat v$ không chọn được hành động: nhánh «nhanh» ở Mát tới Mát hay Nóng với xác suất bị che. Còn hai ô $\hat q$ chậm và nhanh thì so trực tiếp được. Vì vậy mạch này học $\hat q(s,a,w)$ tuyến tính trên đặc trưng của cặp, và đi qua các bước sau:

1. Dựng đặc trưng cặp (L07-4-02) và xem ứng dụng (L07-4-03).
2. Thấy đặc trưng chỉ cho ba chính sách tham lam; chính sách tối ưu π₁ nằm ngoài (L07-4-04).
3. Học Sarsa bán gradient: ý tưởng, thuật toán, chạy tay, cài đặt (L07-4-05 → 4-08).
4. Xét điểm dừng: chỉ giả sử π_ch là nhất quán (L07-4-09, 4-10).
5. Giới hạn: giá trị học được thuộc chính sách ε-tham lam (L07-4-10).

**Chỗ hụt:** câu «không thuộc tham lam» ở L07-4-10 không nói hậu quả: chính sách đem dùng là chính sách tham lam, mà giá trị học được lại lẫn phần thăm dò. Trang cũng không trỏ về số hạng (1) ở L07-4-09, nơi phần thăm dò hiện ra bằng số. Hậu quả này **không rút ra được từ trang chiếu (L07-4-10)**. Phải sang L07-5-01 mới thấy «khai thác lại dùng tham lam».

### 2. Các phương pháp

**Sarsa bán gradient (L07-4-05 → L07-4-08)**

- *Ý tưởng trong một câu:* giữ mục tiêu của Sarsa dạng bảng (thưởng cộng giá trị chiết khấu của cặp kế đã chọn), nhưng ghi vào vector tham số dùng chung. Vì vậy một cập nhật đổi cả cột của hành động vừa làm: ở L07-4-05, Nóng–nhanh chưa ghé mà vẫn đổi từ 0 thành 1.
- *Kể bằng lời từng bước:*
  1. Đặt tham số bằng 0.
  2. Đầu lượt, quan sát trạng thái và chọn hành động theo ε-tham lam: với xác suất ε chọn đều; còn lại chọn đều trong các hành động có giá trị lớn nhất (L07-4-06, «Nhắc lại»).
  3. Thực hiện hành động, nhận thưởng và trạng thái kế.
  4. Nếu trạng thái kế chưa kết thúc, chọn ngay hành động kế, **trước** khi cập nhật.
  5. Mục tiêu bằng thưởng cộng γ nhân giá trị của cặp kế. Ở trạng thái kết thúc, mục tiêu chỉ là thưởng.
  6. Dịch tham số theo sai số nhân đặc trưng của cặp hiện tại, nên chỉ khối của hành động vừa làm đổi.
  7. Sang bước sau và thực hiện đúng hành động đã chọn, kể cả khi cập nhật vừa làm đổi chính sách tham lam. Hình ở L07-4-08 cho thấy: chọn nhanh lúc $w=(0;\tfrac12)$, sau cập nhật chậm ở Mát thắng ($\tfrac58>\tfrac12$), nhưng vẫn lái nhanh.
- *Vì sao giải được vấn đề:* $\hat q$ so hai hành động mà không cần xác suất chuyển (L07-4-01). Tham số dùng chung làm cập nhật lan sang trạng thái chưa ghé (L07-4-05).
- *Khác phương pháp trước:*
  - so với Sarsa dạng bảng: khác ở các dòng tô 2.4–2.5 (L07-4-06);
  - so với TD(0) bán gradient: đặc trưng gắn với cặp, mục tiêu dùng cặp kế, và có bước chọn ε-tham lam. Trang không đối chiếu tường minh, nhưng sinh viên tự so được.
- *Chỗ còn phải đoán:*
  - Cột «cách chọn» (L07-4-07) nói về $A_{t+1}$ hay $A_t$? Ở hàng 5, $A_t$ = chậm là tham lam, còn $A_{t+1}$ = nhanh là thăm dò. Đọc nhầm cột thì hiểu sai.
  - Cột «w mới» không cho thấy hệ số 2 ở Nóng. Ví dụ hàng 2: $\tfrac14\cdot\tfrac54\cdot2=\tfrac58$. Sinh viên tính lại được.
  - $m$ trong $O(dm)$ (L07-4-06) chưa được giải thích: **không rút ra được từ trang chiếu**.
  - CẬP-NHẬT-GRADIENT không có trên trang, cũng không có chú thích trỏ về MC-GRADIENT.

**Kiểm điểm dừng nhất quán (L07-4-09, L07-4-10)**

- *Ý tưởng:* giả sử một trong ba chính sách tham lam, rồi cố định hành vi ε-tham lam theo nó. Tìm điểm dừng, xem tham lam tại đó có trùng giả sử không.
- *Kể bằng lời:*
  - Giả sử π_ch: chậm được chọn với xác suất ¾ (bằng ½ + ¼). Điểm dừng $(1{,}019;-0{,}885)$, hệ số chậm lớn hơn, nên nhất quán.
  - Giả sử π_deu: điểm dừng cho π_ch, nên không nhất quán.
  - L07-4-10 làm nốt π_nh: không nhất quán.
  - Số hạng (1) cho thấy thăm dò (chọn nhanh, xác suất ¼) đi vào phương trình của hệ số chậm.
- *Chỗ không rút ra được từ trang chiếu (L07-4-09):*
  - Vì sao Sarsa với hành vi cố định lại tới nghiệm của $\mathbf Aw=\mathbf c$. Trang không nói ý then chốt: Sarsa với hành vi cố định chính là TD(0) bán gradient trên chuỗi cặp, nên dùng được kết quả hội tụ của Mạch 3.
  - Một phương trình hai ẩn mà ra được $w$: hàng thứ hai không có.
  - Trong $\tfrac58\cdot\tfrac58+\tfrac18\cdot\tfrac{23}8$, mỗi thừa số đo gì: $\tfrac58,\tfrac18$ là phân bố cặp; $\tfrac58,\tfrac{23}8$ là đặc trưng nhân hiệu đặc trưng hiện tại và đặc trưng kế chiết khấu. Trang không ghi.
  - «Tham lam đổi theo $w$ có thể dao động» không có trực giác, không có nguồn.
  - Vai trò của «nhất quán» chỉ có ở dòng khóa L07-4-00: đó là điều kiện cần để Sarsa dừng, không phải bảo đảm. Trang L07-4-09 chỉ định nghĩa nhất quán mà không nói vai trò này.

### 3. Các công thức chính

- **L07-4-02:** $x(s,a)=e_a\otimes x(s)$, $\hat q=w^\top x(s,a)$, $\nabla_w\hat q=x(s,a)$. Khối của $a$ chứa mức nóng, khối khác bằng 0. Giá trị cặp bằng hệ số của hành động nhân mức nóng, và gradient là đặc trưng cặp. Lưới với w = (1; −1) cho đủ bốn giá trị. *Kể được đầy đủ.*
- **L07-4-04:** $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$. Mức nóng dương, nên dấu của hiệu chỉ phụ thuộc hiệu hai hệ số. Thứ tự hai hành động vì vậy giống nhau ở mọi trạng thái; dòng thay số cho −2 và −4. *Kể được đầy đủ.*
- **L07-4-05:** $Y_t$, $\delta_t$, $w\leftarrow w+\alpha\delta_t x(S_t,A_t)$.
  - $Y_t$: thưởng cộng giá trị chiết khấu của cặp kế đã chọn, giữ cố định khi lấy gradient.
  - $\delta_t$: mục tiêu lệch dự đoán bao nhiêu.
  - $x(S_t,A_t)$: chọn khối được sửa.

  Có dòng thay số $Y_0=2$, $w=(0;\tfrac12)$. *Kể được đầy đủ.*
- **L07-4-08:** $\alpha x(s)^2$ là phần sai số được sửa ở cặp vừa ghé. Ở Nóng phần này bằng 1, nên chuyển cuối đưa $\hat q(\mathrm N,\mathrm{nh})$ về đúng −10, tức $w_{\mathrm{nh}}=-5$. *Kể được*, nhờ L07-2-11 và câu nối mới.
- **L07-4-09:** $(\mathbf Aw)_1=\tfrac34w_{\mathrm{ch}}-\tfrac18w_{\mathrm{nh}}=\tfrac78=\mathbf c_1$.
  - Kể được: số hạng (1) đến từ thăm dò.
  - Kể được một phần: $\mathbf A_{11}$ có đường tính bằng số, nhưng thừa số không có tên.
  - Ký hiệu chỉ số «1» (hàng chậm), nghĩa của $\mathbf c_1$, và cách lấy $w$ từ một hàng: **không rút ra được từ trang chiếu (L07-4-09)**.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-4-09: chú thích số hạng $-\tfrac18 w_{\mathrm{nh}}$ | Đã làm | Tốt: underbrace và «(1) thăm dò chọn nhanh, xác suất ¼». Chưa có đường tính của ⅛, chưa có vế «ε = 0 thì số hạng mất» |
| L07-4-09: đường tính của ¾ và ⅞ | Một nửa | Có nhãn «A₁₁ = 5/8·5/8 + 1/8·23/8», nhưng thừa số không có tên, $\mathbf c_1$ không có đường tính, chỉ số «1» không được nói là hàng chậm |
| L07-4-09: ô thứ tư ghi kết quả so | Chưa làm | Ô vẫn chỉ ghi «so hai hệ số» |
| L07-4-09: câu «Sarsa là TD(0) trên chuỗi cặp», giả thiết μ của chính hành vi | Chưa làm | Vẫn là «Hành vi cố định thì hội tụ» |
| L07-4-09: nguồn cho «có thể dao động» | Chưa làm | |
| L07-4-04: nối sang ba giả sử | Đã làm | «tham lam của Sarsa là một trong ba hàng». Tốt; L07-4-09 chưa nói ngược lại rằng đó là ba ứng viên |
| L07-4-07: bỏ câu cụt «chọn trước cập nhật» và chuyển thành hình ở L07-4-08 | Đã làm, tốt | Hình ba khối trên trục thời gian, có cột ĉ/nh, mũi tên «lái». Đây là cải thiện lớn nhất |
| L07-4-07: đổi tên cột | Đã làm một phần | «cách chọn» chưa chỉ rõ là chọn $A_{t+1}$ |
| L07-4-07: tô thành phần $w$ vừa đổi | Đã làm | In đậm đúng khối. Tốt |
| L07-4-07: lưới 2×2 các $\hat q$ thay câu cuối | Chưa làm | Trang vẫn có khoảng 7 ký hiệu nội dòng |
| L07-4-07: «hai lượt của các mạch trước» | Đã làm | |
| L07-4-08: nối $\alpha x(s)^2=1$ với $w_{\mathrm{nh}}=-5$ | Đã làm | |
| L07-4-08: «hòa thì chọn đều» | Đã làm | Chuyển lên «Nhắc lại» ở L07-4-06, nên đứng trước chữ «hòa» ở L07-4-07. Tốt |
| Bổ sung độ chệch–phương sai | Đã làm | Ở L07-4-08; câu còn cụt, xem dưới |
| L07-4-06: chữ ký hàm | Đổi cách khác | «▷ x, ε_k, α_k cho trước»: hết trỏ tới dòng không có. Chấp nhận được. Chưa có «▷ như MC-GRADIENT» |
| L07-4-03: chú thích biểu đồ, «luật viết tay», câu nối | Một phần | Câu dưới đã dùng «luật viết tay», nhưng biểu đồ vẫn ghi «luật tay». «100 lượt kiểm tra», «một lần huấn luyện» vẫn là nhãn rời dưới trục. Chưa có câu nối sang L07-4-04 |
| L07-4-02: câu phi ví dụ | Một phần | «không hợp lệ» rõ hơn «sai», nhưng chưa nói không hợp lệ với tư cách gì |
| L07-4-10: lời giải bằng chữ, câu giới hạn | Một phần | Bỏ được chữ «đo». Câu vẫn chưa nói hậu quả, chưa trỏ về (1) |
| L07-4-10: thống nhất «điểm cố định» / «điểm dừng» | Chưa làm | L07-4-09 gọi «điểm dừng», tiêu đề và câu hỏi L07-4-10 gọi «điểm cố định» |
| L07-4-05: nhãn so với TD(0); L07-4-11: Gợi ý | Chưa làm | Chỉ là tinh chỉnh |

Nhìn chung, ưu tiên 2 của lần trước (quá trình «chọn trước cập nhật») đã làm rất tốt. Ưu tiên 1 (L07-4-09) mới làm khoảng một nửa. Ưu tiên 3 và 4 đã làm theo cách khác, chấp nhận được. Ưu tiên 5 và 6 mới làm một phần.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | Đạt |
| 2. Ví dụ | L07-1-07 | L07-4-02 (xe đua, w = (1; −1)) | Đạt, cùng cách tham số hóa |
| 3. Ứng dụng có nguồn | L07-1-09 | L07-1-09, L07-4-03 | Đạt. Chú thích biểu đồ chưa thành câu |
| 4. Tính chất | L07-2-01 → 2-07 | L07-4-04 | Đạt, rất tốt |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 | L07-4-05 | Đạt |
| 6. Listing, hàm con | L07-2-09 | L07-4-06 | Đạt. $m$ chưa giải thích |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 (8 lượt bấm) | Đạt |
| 8. Cài đặt (không mã) | L07-2-11 | L07-4-08 | Đạt, có hình quá trình |
| 9. Đánh giá | L07-2-12 → 2-14 | L07-4-09, cộng chệch–phương sai ở L07-4-08 và chi phí ở L07-4-06 | Điểm dừng và điều kiện có, nhưng thiếu ý chứng minh (quy về TD(0)). Chệch–phương sai nằm ở trang cài đặt |
| 10. Cải tiến (vòng rút gọn) | Mạch 3 | Mạch 5: Q-learning, phản ví dụ L07-5-05/06, bộ ba L07-5-07/08 | Lý do chuyển có ở L07-4-10 nhưng yếu; L07-5-01 nói rõ hơn |
| Câu hỏi, bài tập | L07-2-15/16, L07-3-11/12 | L07-4-10, L07-4-11; bài tổng hợp có lời giải L07-5-11 | Đạt |

**Chỗ lệch trình tự, tính là điểm trừ «Mạch dẫn dắt»:**

1. **L07-4-03 → L07-4-04:** vẫn chuyển đột ngột, từ biểu đồ Flappy Bird sang công thức hiệu hai giá trị, không có câu nói vì sao tiếp theo phải xét đặc trưng.
2. **Bước 9 bị tách ra ba trang:**
   - câu «Mục tiêu bootstrap chệch, ít phương sai» ở trang cài đặt L07-4-08, không phải trang đánh giá;
   - chi phí $O(dm)$ ở L07-4-06;
   - trang đánh giá L07-4-09 lại thiếu câu quy Sarsa về TD(0), mà câu đó vừa là ý chứng minh vừa gánh được độ chệch–phương sai.
3. **L07-4-09 → L07-4-10 → Mạch 5:**
   - hai trang dùng hai tên khác nhau cho cùng một nghiệm;
   - giới hạn «giá trị ε-tham lam» không trỏ về số hạng (1), nên số liệu ở trang đánh giá không thành lý do cho cải tiến.

---

## Kiểm các yêu cầu chung của tác giả

- **Trang tiêu đề (L07-4-00):** bốn cụm, đều là kiến thức thu được sau mạch, có chữ «trường hợp riêng». Đạt.
- **Khung khái niệm:**
  - *Đặc trưng của cặp:* đủ định nghĩa, ví dụ, phi ví dụ (vi phạm đúng «khối khác bằng 0»), tính chất. Liên hệ thực tế còn yếu: cột «Đặc trưng» ở L07-4-03 ghi đặc trưng trạng thái, không nói mỗi hành động có một khối riêng.
  - *Điểm dừng nhất quán:* có định nghĩa (câu cuối L07-4-09), ví dụ (hàng π_ch), phi ví dụ (hàng π_deu), tính chất («chưa phải bảo đảm hội tụ», chỉ ở L07-4-00). **Thiếu liên hệ thực tế.**
- **Trường hợp riêng:** L07-4-00 và L07-4-02 dùng đúng chữ. Đạt.
- **Câu đủ nghĩa:**
  - L07-4-02: «Ô gạch đỏ không hợp lệ» thiếu vế «với tư cách đặc trưng của (Nóng, nhanh)».
  - L07-4-08: «Mục tiêu bootstrap chệch, ít phương sai» không nói chệch so với gì, ít hơn cái gì.
  - L07-4-09: «Nhất quán khi tham lam ở đó trùng giả sử» thiếu chủ ngữ (điểm dừng nào).
  - L07-4-04: «nằm ngoài lớp»: lớp nào?
  - L07-4-10: «Giá trị ở đây…»: giá trị ở đâu?
- **Tên giải thích ở lần dùng đầu:**
  - «đặc trưng cặp» dùng ở L07-4-01 trước khi định nghĩa ở L07-4-02;
  - $m$ (L07-4-06);
  - «luật tay» trên biểu đồ L07-4-03;
  - $(\mathbf Aw)_1$, $\mathbf c_1$ (L07-4-09): chỉ số 1 là hàng chậm, trang không nói.
- **Mã nội bộ, huy hiệu số:** không có. Đạt.
- **Ranh giới với Bài 05–06:** Sarsa và ε-tham lam chỉ được nhắc lại. Đạt. Giả thiết hội tụ ở L07-4-09 («Hành vi cố định thì hội tụ») chưa nêu điều kiện như ghi chú: học theo chính sách, với μ là phân bố cặp của chính hành vi đó.
- **Mật độ** (ước tính; nên chạy `deck_lint.py`):
  - L07-4-07: khoảng 7 ký hiệu nội dòng ($w$, $\alpha$, $\varepsilon$, $\hat q$, hai vector, $\pi_{\mathrm{ch}}$), vượt trần 4.
  - L07-4-09 và L07-4-10: khoảng 40 âm tiết, sát trần. Mọi chữ thêm vào hai trang này phải đổi lấy chữ bỏ đi.

---

## Góp ý theo trang (còn cần sửa)

**L07-4-09 (hội tụ). Ưu tiên 1.**

- **Câu đầu, ý chứng minh.** Thay «Hành vi cố định thì hội tụ; …» bằng: «Hành vi cố định: Sarsa là TD(0) bán gradient trên chuỗi cặp, μ là phân bố cặp của chính hành vi đó.» Câu này làm ba việc:
  - nêu lý do hội tụ;
  - đặt đúng giả thiết của ghi chú;
  - cho sinh viên biết độ chệch–phương sai giống TD(0), là điều đã có ở bảng L07-3-10.
- **Công thức hiển thị 1: viết đủ hai hàng.**
  $$\underbrace{\begin{pmatrix}\tfrac34&\underbrace{-\tfrac18}_{(1)}\\ -\tfrac{15}{128}&\tfrac{43}{128}\end{pmatrix}}_{\mathbf A}w=\underbrace{\begin{pmatrix}\tfrac78\\ -\tfrac5{12}\end{pmatrix}}_{\mathbf c}\ \Rightarrow\ w\approx(1{,}019;-0{,}885)$$
  Sinh viên thấy hai phương trình cho hai ẩn. Hàng một là hàng chậm, nên bỏ được ký hiệu $(\mathbf Aw)_1$. Có thể ghi hàng nhanh «tính tương tự».
- **Công thức hiển thị 2: thay nhãn «A₁₁ = …» trên hình bằng dòng có tên thừa số.**
  $$\mathbf A_{11}=\underbrace{\tfrac58}_{\mu(\mathrm M,\mathrm{ch})}\cdot1\cdot\bigl(1-\tfrac12\cdot\tfrac34\bigr)+\underbrace{\tfrac18}_{\mu(\mathrm N,\mathrm{ch})}\cdot2\cdot\bigl(2-\tfrac12\cdot\tfrac34\cdot\tfrac32\bigr)=\tfrac34$$
  Dòng ghi giải: «$\tfrac34$: kế là chậm; $\tfrac32$: mức nóng trung bình sau Nóng». Chú thích (1) đổi thành «(1) kế là nhanh nhờ thăm dò, xác suất ¼; ε = 0 thì mất». Như vậy mọi số ở L07-4-09 có nghĩa, và khung này trùng với khung L07-5-04 sẽ dùng.
- **Trong hình:**
  - Ô thứ hai hàng 1: thay «ε = ½, chậm ¾» bằng lưới 2×2 phân bố cặp (Mát/Nóng × chậm/nhanh: 15/24, 5/24, 3/24, 1/24). Số trong ô không tính âm tiết.
  - Ô thứ tư: ghi kết quả, hàng 1 «1,019 > −0,885 → π_ch», hàng 2 «67/245 > −571/245 → π_ch ≠ π_deu».
  - Rút nhãn «chọn đều, mỗi bên ½» thành «chọn đều» để bù âm tiết.
- **Câu cuối:** «Sarsa chỉ có thể dừng ở điểm nhất quán: tham lam tại đó trùng giả sử, một trong ba hàng ở trang tính chất.» Câu này nói rõ vai trò điều kiện cần và nối với L07-4-04.
- **«Có thể dao động»:** thêm nguồn đã có ở L07-6-07, «(Gordon 1996)», nếu còn chỗ. Nếu không, xem Câu hỏi cho tác giả 2.

**L07-4-10 (câu hỏi). Ưu tiên 2.**

- Thống nhất thuật ngữ: «điểm cố định TD» cho nghiệm của $\mathbf Aw=\mathbf c$, «điểm dừng nhất quán» cho nghiệm đã qua phép kiểm. Sửa theo đó tiêu đề và câu hỏi ở L07-4-10, nhãn ô ở L07-4-09.
- Câu giới hạn, giữ độ dài, nói rõ hậu quả: «Số hạng (1) do thăm dò: giá trị học được thuộc chính sách ε-tham lam, không thuộc chính sách tham lam đem dùng.» Để bù âm tiết, rút lời giải thành «b: hệ số chậm lớn hơn».

**L07-4-07 (chạy tay). Ưu tiên 3.**

- Đổi tiêu đề cột thành «cách chọn $A_{t+1}$», để hàng 5 (chậm là tham lam, nhanh là thăm dò) không bị đọc nhầm.
- Ở lượt bấm 8, thay câu bằng lưới 2×2 các $\hat q$ (Mát: 3/32, −5; Nóng: 3/16, −10), tô cột chậm, chú thích «tham lam: π_ch». Trang bớt 4 ký hiệu nội dòng và về trong trần.

**L07-4-08 (cài đặt).** Hình mới rất tốt; giữ nguyên.

- Nếu câu quy về TD(0) đã lên L07-4-09, thay mục «Mục tiêu bootstrap chệch, ít phương sai» bằng một điểm cài đặt thật, đồng thời định nghĩa $m$: «Chọn ε-tham lam cần $\hat q$ của mọi hành động: $m$ tích vô hướng độ dài $d$ mỗi chuyển.»
- Nếu giữ mục chệch–phương sai ở trang này, viết đủ: «Mục tiêu dùng $\hat q$ của cặp kế: chệch khi $\hat q$ sai, nhưng phương sai nhỏ hơn lợi tức.»

**L07-4-06 (thuật toán).**

- Ghi «$m$: số hành động» cạnh $O(dm)$, hoặc chuyển chi phí sang L07-4-08 như trên.
- Thêm «▷ như MC-GRADIENT» cạnh CẬP-NHẬT-GRADIENT ở dòng 2.5. Không tốn âm tiết vì chữ trong mã giả không tính.

**L07-4-03 (ứng dụng).**

- Gộp hai nhãn rời thành một câu chú thích trên biểu đồ: «Số ống trung bình qua 100 lượt kiểm tra, sau một lần huấn luyện.»
- Đổi «luật tay» trên biểu đồ thành «luật viết tay».
- Câu nối sang L07-4-04: «Sarsa vượt luật viết tay; thứ tự hai hành động vẫn do đặc trưng quyết định.»
- Nếu bài thực hành dùng một khối Fourier cho mỗi hành động, ghi «Fourier bậc 3, một khối mỗi hành động». Dòng này làm vai liên hệ thực tế cho đặc trưng cặp.

**L07-4-04.** Thay «nằm ngoài lớp» bằng «nằm ngoài ba hàng trên».

**L07-4-02.** «Ô gạch đỏ không là đặc trưng của (Nóng, nhanh): khối chậm khác 0.»

**L07-4-01.** «Đầu vào: lượt tương tác, đặc trưng cho mỗi cặp trạng thái–hành động.» Như vậy tên được nêu bằng nội dung trước khi định nghĩa ở trang sau.

**Tinh chỉnh:**

- L07-4-05: thêm một nhãn trong hình, «TD(0) bán gradient: cùng δ = 2, đổi một hệ số chung».
- L07-4-11: ghi số bài như L07-5-10 (bài 07.8 theo L07-6-06). Thêm «Gợi ý: so mục tiêu của MC-GRADIENT với MỤC-TIÊU-SARSA».

**Thứ tự ưu tiên:**

1. L07-4-09: câu quy về TD(0), đủ hai hàng của $\mathbf A$, thừa số có tên, lưới μ, kết quả so.
2. L07-4-10: thuật ngữ và câu giới hạn trỏ về (1).
3. L07-4-07: cột $A_{t+1}$, lưới $\hat q$.
4. L07-4-08 và L07-4-06: $m$, điểm cài đặt thật.
5. Câu nối L07-4-03 → L07-4-04 và các câu cụt.

---

## Câu hỏi cho tác giả

1. Muốn sinh viên tự tính được hàng nhanh của $\mathbf A$ ($-\tfrac{15}{128}$, $\tfrac{43}{128}$, $-\tfrac5{12}$) thì cần thêm một trang dựng, mà deck đang ở trần 72 trang. Tác giả có muốn đặt phần dựng này trong mạch «Phụ lục» sau Tài liệu tham khảo không? Trang chính khi đó giữ hệ đủ hai hàng và dòng phân rã $\mathbf A_{11}$.
2. Muốn *thấy* «tham lam đổi theo $w$ thì có thể dao động» thì phải có một lượt chạy mà chính sách lật qua lại. Trên xe đua, π_ch là ứng viên nhất quán duy nhất, nên cần ví dụ thứ hai có tính tay, trái TB25. Tác giả có chấp nhận để ý này là một dòng kết quả có trích dẫn (Gordon 1996) không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | giữa mốc 8 và 9: L07-4-01 và L07-4-04 cho thấy vì sao cần $\hat q$ và đặc trưng giới hạn gì, nhưng hậu quả của giới hạn «giá trị ε-tham lam» ở L07-4-10 không rút ra được từ trang |
| Hiểu trực quan thuật toán | 8,5 | giữa mốc 8 và 9: Sarsa giờ kể lại được từng bước, khớp listing, chạy tay và hình «chọn trước cập nhật», nhưng phép kiểm điểm dừng ở L07-4-09 còn chỗ không rút ra được (vì sao tới $\mathbf Aw=\mathbf c$, một hàng hai ẩn) |
| Mạch dẫn dắt | 8 | mốc 8: mười bước đúng thứ tự và đã nối được L07-4-04 với ba giả sử, nhưng L07-4-03 → L07-4-04 còn chuyển thiếu lý do và độ chệch–phương sai nằm ở trang cài đặt thay vì trang đánh giá |
| Trực quan hóa | 8,5 | giữa mốc 8 và 9: hình quá trình mới ở L07-4-08 mang đúng ý then chốt, nhưng phân bố cặp ở L07-4-09 chưa được vẽ, ô «so hai hệ số» không ghi kết quả, và kết quả sau hai lượt ở L07-4-07 vẫn viết bằng chữ |
| Liên kết ví dụ–toán | 8,5 | giữa mốc 8 và 9: các công thức đặc trưng cặp, tính chất và cập nhật đều có dòng thay số và nghĩa từng số hạng, số hạng (1) đã có nghĩa, nhưng thừa số trong $\mathbf A_{11}$ chưa có tên và thiếu hàng thứ hai của hệ |
| Cân bằng trực giác–chứng minh | 8 | mốc 8: tính chất lớp tham lam có trực giác và dòng chứng minh, điểm dừng có ví dụ và phi ví dụ, nhưng kết quả hội tụ thiếu ý chứng minh (quy về TD(0) trên cặp) và «có thể dao động» thiếu cả trực giác lẫn nguồn |
| Từ lý thuyết đến thuật toán | 8,5 | giữa mốc 8 và 9: mỗi dòng listing gắn với một ý đã nêu (ε-tham lam với L07-4-01, cặp kế với L07-4-05, gradient $x(s,a)$ với L07-4-02, chọn trước cập nhật với L07-4-08), còn $m$ trong $O(dm)$ chưa giải thích và CẬP-NHẬT-GRADIENT không có chú thích trỏ về |
