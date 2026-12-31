# Nhận xét của Claude CLI (thay Codex): mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 12 trang (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét bản sửa lần này: Mạch 4 «Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính» (L07-4-00 → L07-4-11)

Tôi đã đọc 12 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước, rồi tính lại mọi con số trên trang.

- **Chạy tay (L07-4-07):**
  - Bảy hàng đều đúng, kể cả hệ số 2 ở Nóng. Ví dụ hàng 2: $\tfrac14\cdot\tfrac54\cdot2=\tfrac58$.
  - Nhãn ở cột «chọn $A_{t+1}$» đúng. Hàng 3 là «thăm dò» vì ở Nóng chậm được $\tfrac54$, lớn hơn nhanh được $1$. Hàng 5 và hàng 6 cũng là «thăm dò», vì $\tfrac58>-5$ và $\tfrac3{16}>-10$.
- **Giả sử π_ch, ε = ½ (L07-4-09):**
  - Phân bố trạng thái là $(\tfrac56;\tfrac16)$. Lưới phân bố cặp $(\tfrac58,\tfrac5{24};\tfrac18,\tfrac1{24})$ đúng.
  - Hàng chậm: $\mathbf A_{11}=\tfrac34$, $\mathbf A_{12}=-\tfrac18$, $\mathbf c_1=\tfrac78$. Hàng nhanh: $(-\tfrac{15}{128},\tfrac{43}{128})$ và $-\tfrac5{12}$.
  - Nghiệm là $w=(\tfrac{743}{729};-\tfrac{645}{729})\approx(1{,}019;-0{,}885)$.
- **Giả sử π_deu:** hệ là $11w_{\mathrm{ch}}-3w_{\mathrm{nh}}=10$ và $-9w_{\mathrm{ch}}+47w_{\mathrm{nh}}=-112$, cho $(\tfrac{67}{245};-\tfrac{571}{245})$. Đúng.
- **Giả sử π_nh (L07-4-10):** phân bố trạng thái $(\tfrac7{10};\tfrac3{10})$, nghiệm $(-0{,}323;-3{,}082)$. Đáp án b đúng.

Không có lỗi số học.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 2–3 học $\hat v(s,w)$ để đánh giá một chính sách cố định. Hình ở L07-4-01 cho thấy: không biết xác suất chuyển (các dấu «?») thì $\hat v$ không chọn được hành động. Ngược lại, hai ô $\hat q$ chậm và $\hat q$ nhanh thì so trực tiếp được. Vì vậy mạch này học $\hat q(s,a,w)$ tuyến tính trên đặc trưng của cặp, và đi qua các bước:

1. Dựng đặc trưng cặp và xem ứng dụng (L07-4-02, 4-03).
2. Thấy đặc trưng mức nóng chỉ cho ba chính sách tham lam; chính sách tối ưu π₁ nằm ngoài (L07-4-04).
3. Học Sarsa bán gradient: ý tưởng, thuật toán, chạy tay, cài đặt (L07-4-05 → 4-08).
4. Xét điểm dừng: trong ba giả sử, chỉ giả sử π_ch là nhất quán (L07-4-09, 4-10).
5. Kết thúc ở giới hạn: giá trị học được thuộc chính sách ε-tham lam (L07-4-10).

**Hai chỗ hụt:**

- **Hậu quả của giới hạn cuối mạch: không rút ra được từ trang chiếu (L07-4-10).** Câu «$\hat q$ học được thuộc chính sách ε-tham lam, không thuộc tham lam» đã trỏ về số hạng (1). Nhưng câu không nói vì sao đó là vấn đề: chính sách đem dùng khi thôi thăm dò là chính sách tham lam, nên giá trị học được lệch khỏi giá trị của chính sách đó. Phải sang L07-5-01 và L07-5-04 mới thấy con số «giá trị thật 2».
- **Sarsa thật, khi hành vi đổi theo $w$, có hội tụ không: không rút ra được từ trang chiếu (L07-4-09).** Câu «có thể dao động» của bản trước đã bị bỏ. Trang hiện chỉ có «Hành vi cố định … nên hội tụ» và «Sarsa chỉ dừng ở …». Sinh viên đọc vội dễ hiểu là «Sarsa hội tụ». Ý «chưa phải bảo đảm hội tụ» chỉ còn ở dòng khóa L07-4-00, trong khi bảng tổng kết L07-6-02 lại dùng «π theo w: có thể dao động».

### 2. Các phương pháp

**Sarsa bán gradient (L07-4-05 → L07-4-08)**

- *Ý tưởng trong một câu:* giữ mục tiêu của Sarsa dạng bảng (thưởng cộng giá trị chiết khấu của cặp kế đã chọn), nhưng ghi vào vector tham số dùng chung. Vì vậy một cập nhật đổi cả cột của hành động vừa làm: ở L07-4-05, ô Nóng–nhanh chưa ghé mà vẫn đổi từ 0 thành 1.
- *Kể bằng lời từng bước:*
  1. Đặt tham số bằng 0.
  2. Đầu lượt, chọn hành động theo ε-tham lam: với xác suất ε chọn đều; còn lại chọn đều trong các hành động có giá trị lớn nhất (L07-4-06, «Nhắc lại»).
  3. Thực hiện hành động, nhận thưởng và trạng thái kế.
  4. Nếu trạng thái kế chưa kết thúc, chọn ngay hành động kế, trước khi cập nhật.
  5. Mục tiêu bằng thưởng cộng γ nhân giá trị của cặp kế. Nếu trạng thái kế là kết thúc, mục tiêu chỉ là thưởng.
  6. Dịch tham số theo sai số nhân đặc trưng của cặp hiện tại, nên chỉ khối của hành động vừa làm đổi.
  7. Ở bước sau, thực hiện đúng hành động đã chọn, kể cả khi cập nhật vừa đổi chính sách tham lam. Hình ở L07-4-08 cho thấy: chọn nhanh lúc $w=(0;\tfrac12)$; sau cập nhật, chậm ở Mát thắng ($\tfrac58>\tfrac12$); xe vẫn lái nhanh.
- *Vì sao giải được vấn đề:* $\hat q$ so hai hành động mà không cần xác suất chuyển (L07-4-01). Tham số dùng chung làm cập nhật lan sang cặp chưa ghé (L07-4-05).
- *Khác phương pháp trước:* so với Sarsa dạng bảng, khác ở hai dòng tô 2.4–2.5 (L07-4-06). So với TD(0) bán gradient, khác ở ba điểm: đặc trưng gắn với cặp, mục tiêu dùng cặp kế, và có bước chọn ε-tham lam.
- *Chỗ còn phải đoán:*
  - **Vì sao phải giữ hành động đã chọn (L07-4-08): không rút ra được từ trang chiếu.** Trang nêu quy tắc «được giữ, dù cập nhật đổi tham lam» nhưng không nêu lý do: mục tiêu $Y_t$ vừa dùng $\hat q$ của đúng cặp đó. Sinh viên phải tự nối với chú thích «(1) cặp kế đã chọn» ở L07-4-05.
  - Hình L07-4-08 ghi «t = 1, chọn nhanh» dưới trục $\hat q(\text{Mát},\cdot)$, trong khi lúc $t=1$ xe đang ở Nóng và chọn $A_2$ cho trạng thái kế là Mát. Hình cũng không nói cập nhật ở ô giữa là của cặp (Nóng, chậm), và nó lan sang Mát qua $w_{\mathrm{ch}}$. Đây lại chính là chỗ đẹp nhất của ví dụ: cập nhật ở một trạng thái lật thứ tự hai hành động ở trạng thái khác.
  - CẬP-NHẬT-GRADIENT ở dòng 2.5 không có trên trang và cũng không có chú thích «như MC-GRADIENT».

**Kiểm điểm dừng nhất quán (L07-4-09, L07-4-10)**

- *Ý tưởng:* với hành vi cố định, Sarsa là TD(0) trên chuỗi cặp, nên tới điểm cố định TD. Giả sử một trong ba chính sách tham lam, tìm điểm cố định TD của hành vi ε-tham lam theo nó, rồi xem chính sách tham lam tại điểm đó có trùng giả sử không.
- *Kể bằng lời:*
  - Giả sử π_ch: lưới cho phân bố cặp. Giải hệ hai phương trình được $(1{,}019;-0{,}885)$. Hệ số chậm lớn hơn, nên tham lam là π_ch: nhất quán (mũi tên vòng liền).
  - Giả sử π_deu: điểm cố định cho tham lam π_ch, khác giả sử, nên không nhất quán (mũi tên vòng đứt).
  - Câu hỏi ở L07-4-10 làm nốt π_nh.
  - Số hạng (1) cho thấy thăm dò (chọn nhanh, xác suất ¼) đi vào phương trình của hệ số chậm.
- *Chỗ không rút ra được từ trang chiếu (L07-4-09):*
  - Lưới phân bố cặp không có đường tính. Nhãn «ε = ½, chậm ¾» của bản trước đã bị bỏ. Sinh viên tinh ý có thể thấy tỉ lệ 3 : 1 giữa hai cột, nhưng phân bố trạng thái $(\tfrac56;\tfrac16)$ không có trên trang.
  - Trong $\mathbf A_{11}=\tfrac58\cdot\tfrac58+\tfrac18\cdot\tfrac{23}8$, thừa số $\tfrac58,\tfrac18$ tô cam khớp với ô cam của lưới, nên đọc được đó là phân bố cặp. Còn thừa số thứ hai ($\tfrac58$, $\tfrac{23}8$) không có tên. Trong $\mathbf c_1=\tfrac58\cdot1+\tfrac18\cdot2$ cũng không rõ «1», «2» là thưởng hay đặc trưng.
  - Hàng thứ hai của $\mathbf A$ và $\mathbf c$ không có đường tính (xem Câu hỏi cho tác giả 1).
  - «Chuỗi cặp» là cụm mới, trang không giải thích: coi mỗi cặp $(S_t,A_t)$ như một trạng thái thì mục tiêu Sarsa chính là mục tiêu TD.

### 3. Các công thức chính

- **L07-4-02** ($x(s,a)=e_a\otimes x(s)$, $\hat q=w^\top x(s,a)$, $\nabla_w\hat q=x(s,a)$):
  - Khối của hành động $a$ chứa mức nóng, khối kia bằng 0.
  - Giá trị cặp bằng hệ số của hành động nhân mức nóng.
  - Gradient chính là đặc trưng cặp, nên cập nhật chỉ đổi khối của hành động đó.
  - Lưới với $w=(1;-1)$ cho đủ bốn giá trị. Kể được đầy đủ.
- **L07-4-04** ($\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$): mức nóng dương, nên dấu của hiệu chỉ do hiệu hai hệ số quyết định. Thứ tự hai hành động vì vậy giống nhau ở mọi trạng thái. Có dòng thay số −2 và −4. Kể được đầy đủ.
- **L07-4-05** ($Y_t$, $\delta_t$, $w\leftarrow w+\alpha\delta_t x(S_t,A_t)$):
  - $Y_t$ là thưởng cộng giá trị chiết khấu của cặp kế đã chọn, coi là hằng khi lấy gradient.
  - $\delta_t$ đo mục tiêu lệch dự đoán bao nhiêu.
  - $x(S_t,A_t)$ chọn khối được sửa.
  - Có dòng thay số $Y_0=2$, $w=(0;\tfrac12)$. Kể được đầy đủ.
- **L07-4-08** ($\alpha x(s)^2$): đây là phần sai số được sửa tại cặp vừa ghé. Ở Nóng phần này bằng 1, nên chuyển cuối đưa $\hat q(\mathrm N,\mathrm{nh})$ về đúng −10, tức $w_{\mathrm{nh}}=-5$. Kể được nhờ L07-2-11.
- **L07-4-09** ($\mathbf Aw=\mathbf c$, đủ hai hàng):
  - Kể được: có hai phương trình cho hai ẩn; hàng một là hàng chậm (khớp với nhãn $\mathbf A_{11}$); số hạng (1) đến từ thăm dò; thừa số cam là phân bố cặp.
  - Không rút ra được từ trang chiếu (L07-4-09): mỗi hàng nói gì. Theo Mạch 3, mỗi hàng là «trung bình của $\delta\cdot x$ trên khối đó bằng 0», nhưng trang không nhắc. Thừa số thứ hai trong $\mathbf A_{11}$ và hàng nhanh cũng không có nghĩa trên trang.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L07-4-09: câu «Sarsa là TD(0) trên chuỗi cặp» | Đã làm | Tốt. Đây vừa là ý chứng minh vừa là giả thiết. Phân bố μ của chính hành vi chỉ ngầm qua lưới |
| L07-4-09: viết đủ hai hàng của $\mathbf A$ | Đã làm | Tốt, nhưng ma trận dựng chật: «3/4» gần dính «−15/128». Nhãn «(1)» đặt dạng chỉ số trên, dễ đọc thành lũy thừa |
| L07-4-09: đặt tên thừa số trong $\mathbf A_{11}$ | Một phần | Thừa số phân bố đã tô cam khớp lưới. Thừa số thứ hai và các thừa số của $\mathbf c_1$ chưa có tên |
| L07-4-09: lưới phân bố cặp | Đã làm | Lưới rõ, nhưng nhãn «chậm ¾» bị bỏ và lưới chưa có biên. Lưới hiện là con số không có đường tính |
| L07-4-09: ô thứ tư ghi kết quả so | Đã làm, tốt | «1,019 > −0,885 → π_ch», «→ π_ch ≠ π_deu» |
| L07-4-09: câu cuối nói điều kiện cần, nối với ba hàng | Một phần | «chỉ dừng» nói đúng điều kiện cần, nhưng câu không dùng chữ «nhất quán» và không nối với ba hàng ở L07-4-04 |
| L07-4-09: nguồn cho «có thể dao động» | **Lùi** | Câu bị bỏ hẳn. Mặt trang Mạch 4 không còn câu nào nói Sarsa với hành vi đổi theo $w$ không có bảo đảm |
| L07-4-10: thống nhất «điểm cố định TD» / «điểm dừng» | Đã làm | Tốt |
| L07-4-10: câu giới hạn trỏ về (1), nói hậu quả | Một phần | Đã trỏ về (1). Hậu quả chưa nói; «không thuộc tham lam» còn cụt |
| L07-4-10: lời giải bằng chữ | Chưa làm | Vẫn là «vì $w_{\mathrm{ch}}>w_{\mathrm{nh}}$», trang có khoảng 5 ký hiệu nội dòng |
| L07-4-07: cột «chọn $A_{t+1}$» | Đã làm, tốt | Hết nhập nhằng ở hàng 5 |
| L07-4-07: lưới 2×2 các $\hat q$ thay câu cuối | Chưa làm | Trang vẫn có khoảng 7 ký hiệu nội dòng, vượt trần 4 |
| L07-4-08: điểm cài đặt thật, định nghĩa $m$ | Đã làm | Câu chệch–phương sai được thay bằng chi phí chọn ε-tham lam; $m$ định nghĩa ở L07-4-06. Nhưng chệch–phương sai giờ không còn ở trang nào |
| L07-4-06: «▷ như MC-GRADIENT» | Chưa làm | Mạch 3 có chú thích này ở L07-3-04, nên không nhất quán |
| L07-4-03: gộp chú thích, «luật viết tay» | Đã làm | Mất nhãn «một lần huấn luyện» (thông tin về độ tin cậy) |
| L07-4-03: câu nối sang L07-4-04 | Một phần | Câu mới «trong giới hạn của đặc trưng» còn mơ hồ: giới hạn gì |
| L07-4-03: «Fourier bậc 3, một khối mỗi hành động» | Chưa làm | |
| L07-4-04: «nằm ngoài ba hàng trên» | Đã làm | Tốt |
| L07-4-02: câu phi ví dụ | Đã làm | «không là $x(\mathrm N,\mathrm{nh})$», lý do thấy qua vòng đỏ |
| L07-4-01: Đầu vào nêu đặc trưng bằng nội dung | Đã làm | |
| L07-4-05 nhãn so với TD(0); L07-4-11 Gợi ý, số bài | Chưa làm | Chỉ là tinh chỉnh |

Nhìn chung, ưu tiên 1 của lần trước (L07-4-09) đã làm khoảng ba phần tư; hai chỗ tốt nhất là câu quy về TD(0) và ô kết quả. Ưu tiên 2 (L07-4-10) làm được thuật ngữ, chưa làm hậu quả. Ưu tiên 3 làm một nửa. Có một chỗ **lùi**: bỏ câu «có thể dao động» mà không có câu thay thế.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | Đạt |
| 2. Ví dụ | L07-1-07 | L07-4-02 (xe đua, $w=(1;-1)$) | Đạt, cùng cách tham số hóa |
| 3. Ứng dụng có nguồn | L07-1-09 | L07-1-09, L07-4-03 | Đạt |
| 4. Tính chất | L07-2-01 → 2-07 | L07-4-04 | Đạt, rất tốt |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 | L07-4-05 | Đạt |
| 6. Listing, hàm con | L07-2-09 | L07-4-06 | Đạt |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 (8 lượt bấm) | Đạt |
| 8. Cài đặt, không mã | L07-2-11 | L07-4-08 | Đạt, có hình quá trình |
| 9. Đánh giá | L07-2-12 → 2-14 | L07-4-09; chi phí ở L07-4-06, 4-08 | Điểm dừng, điều kiện và ý chứng minh đã có. **Chệch–phương sai không còn trên mặt trang.** Giới hạn khi hành vi đổi theo $w$ cũng mất |
| 10. Cải tiến, vòng rút gọn | Mạch 3 | Mạch 5: Q-learning, phản ví dụ L07-5-05/06, bộ ba bất ổn L07-5-07/08 | Lý do chuyển ở L07-4-10 chưa nói hậu quả |
| Câu hỏi, bài tập | L07-2-15/16, L07-3-11/12 | L07-4-10, L07-4-11; bài tổng hợp có lời giải ở L07-5-11 | Đạt |

**Chỗ lệch trình tự, tính là điểm trừ «Mạch dẫn dắt»:**

1. **L07-4-09, bước 9 thiếu chệch–phương sai.** Câu cũ ở L07-4-08 đã bỏ, L07-4-09 không thêm. Câu «Sarsa là TD(0) trên chuỗi cặp» chỉ cho kế thừa ngầm bảng L07-3-10.
2. **L07-4-03 → L07-4-04:** cụm «trong giới hạn của đặc trưng» báo trước nhưng không nói giới hạn là gì, nên chỗ chuyển từ biểu đồ sang công thức hiệu vẫn thiếu lý do.
3. **L07-4-10 → Mạch 5:** giới hạn «giá trị ε-tham lam» không nói hậu quả, nên chưa thành lý do cho cải tiến.

---

## Kiểm các yêu cầu chung của tác giả

- **Dòng khóa (L07-4-00):** bốn cụm, đều là kiến thức thu được sau mạch, có chữ «trường hợp riêng». Đạt.
- **Khung khái niệm:**
  - *Đặc trưng của cặp:* có định nghĩa, ví dụ, phi ví dụ (vi phạm đúng «khối khác bằng 0»), tính chất. Liên hệ thực tế yếu: L07-4-03 không nói mỗi hành động có một khối riêng.
  - *Điểm dừng nhất quán:* có định nghĩa (hình và câu cuối L07-4-09), ví dụ (π_ch), phi ví dụ (π_deu), tính chất «chỉ dừng» là điều kiện cần. Vế «chưa phải bảo đảm» chỉ còn ở L07-4-00. **Thiếu liên hệ thực tế.** Có thể dùng một dòng: «Flappy Bird: chuẩn $\lVert w\rVert$ của Sarsa giữ ở 15,1», số đã có ở L07-5-08.
- **Trường hợp riêng:** L07-4-00 và L07-4-02 dùng đúng chữ. Đạt.
- **Câu đủ nghĩa, không cụt:**
  - L07-4-03: «trong giới hạn của đặc trưng»: giới hạn gì.
  - L07-4-10: «không thuộc tham lam» thiếu «chính sách … đem dùng».
  - L07-4-09: «chuỗi cặp» chưa giải thích.
- **Tên giải thích ở lần dùng đầu:** «π₁ tối ưu» (L07-4-04) dùng lần đầu trong bài. Hàng của bảng cho thấy hành động của nó nên tạm đọc được; nên ghi «(Bài 04)».
- **Mã nội bộ, huy hiệu số:** không có. Đạt.
- **Ranh giới với Bài 05–06:** Sarsa và ε-tham lam chỉ được nhắc lại. Đạt. Giả thiết hội tụ «hành vi cố định, dữ liệu từ chính hành vi đó» đúng ý ghi chú, nhưng vế «μ của chính hành vi» chỉ ngầm qua lưới.
- **Mật độ** (ước tính; nên chạy `deck_lint.py`):

  | Trang | Ký hiệu nội dòng | Âm tiết | Ghi chú |
  |---|---|---|---|
  | L07-4-07 | khoảng 7 | | vượt trần 4 |
  | L07-4-08 | 5 ($m$, $d$, $\alpha x(s)^2$, $w_{\mathrm{nh}}$, $-5$) | khoảng 40 | âm tiết sát trần |
  | L07-4-10 | 5 ($\varepsilon$, $w$, $\alpha$, $w_{\mathrm{ch}}>w_{\mathrm{nh}}$, $\hat q$) | khoảng 35 | |
  | L07-4-02 | 5 (ba trong định nghĩa, $x(\mathrm N,\mathrm{nh})$, $Q$) | | |
  | L07-4-09 | | khoảng 36 / trần 40 | trang «Hội tụ» có hình |

---

## Góp ý theo trang (còn cần sửa)

**L07-4-09 (hội tụ). Ưu tiên 1.**

- **Khôi phục giới hạn, gắn với «nhất quán».** Thay câu cuối bằng: «Hành vi đổi theo $w$: Sarsa chỉ có thể dừng ở điểm nhất quán, không bảo đảm tới đó.» Câu dài hơn khoảng 3 âm tiết. Nó sửa chỗ lùi, đặt chữ «nhất quán» vào câu, và khớp bảng L07-6-02.
- **Chệch–phương sai trong một vế.** Câu đầu: «Hành vi cố định: Sarsa là TD(0) trên chuỗi cặp $(S_t,A_t)$, nên hội tụ, mục tiêu chệch như TD(0).» Để bù âm tiết, rút chú thích thành «(1) thăm dò, xác suất ¼».
- **Thay nhãn $\mathbf A_{11}$ trên hình bằng công thức hiển thị thứ hai,** đúng khung L07-5-04 đang dùng, để sinh viên đặt hai trang cạnh nhau mà so:
  $$\mathbf A_{11}=\tfrac58\cdot\underbrace{1\cdot\bigl(1-\tfrac12\cdot\tfrac34\bigr)}_{(\mathrm M,\mathrm{ch})}+\tfrac18\cdot\underbrace{2\cdot\bigl(2-\tfrac12\cdot\tfrac34\cdot\tfrac32\bigr)}_{(\mathrm N,\mathrm{ch})}=\tfrac34,\qquad \mathbf c_1=\tfrac58\cdot1\cdot1+\tfrac18\cdot1\cdot2=\tfrac78$$
  Công thức hiển thị không tính âm tiết. Trang vẫn ở mức 2 công thức hiển thị.
- **Thêm biên cho lưới phân bố cặp,** vì số trong ô không tính âm tiết:
  - cột trái ghi phân bố trạng thái «5/6», «1/6»;
  - đầu hai cột ghi «×3/4», «×1/4».

  Lưới khi đó tự mang đường tính, và khớp dòng $\mu_b\cdot\tfrac34=(\tfrac56;\tfrac16)\cdot\tfrac34$ ở L07-5-04.
- **Hiển thị ma trận:**
  - Giãn khoảng cách hàng (ví dụ `\\[6pt]`), để «3/4» không dính vào «−15/128».
  - Đổi nhãn «(1)» từ chỉ số trên thành `\underbrace{-\tfrac18}_{(1)}`, hoặc tô màu ô đó cùng màu với chú thích, để khỏi đọc nhầm thành lũy thừa.

**L07-4-10 (câu hỏi). Ưu tiên 2.**

- Câu giới hạn nói rõ hậu quả: «Do số hạng (1), $\hat q$ học được là giá trị của chính sách ε-tham lam, không phải của chính sách tham lam đem dùng khi thôi thăm dò.»
- Để bù âm tiết và về trần 4 ký hiệu, đổi lời giải thành chữ: «Lời giải: b; hệ số chậm lớn hơn, nên tham lam là π_ch.»

**L07-4-07 (chạy tay). Ưu tiên 3.** Ở lượt bấm 8, thay câu cuối bằng một lưới 2×2 các $\hat q$:

- hàng Mát, Nóng; cột chậm, nhanh; ô: $\tfrac3{32}$, $-5$; $\tfrac3{16}$, $-10$;
- tô cột chậm, chú thích «tham lam: π_ch».

Trang bớt 4 ký hiệu nội dòng, và lưới cùng dạng với lưới ở L07-4-05.

**L07-4-08 (cài đặt). Ưu tiên 4.**

- Câu đầu nêu lý do, giữ độ dài: «Hành động kế đã chọn được giữ, vì $Y_t$ đã dùng $\hat q$ của nó.» Hình đã cho thấy vế «dù cập nhật đổi tham lam».
- Sửa nhãn hình, mỗi nhãn ≤ 5 âm tiết để không tốn âm tiết:
  - ô 1: «ở Nóng, chọn $A_2$»;
  - ô 2: «cập nhật (N, ch)», thêm một mũi tên nhỏ ghi «lan sang Mát» từ ô cập nhật tới cột chậm của biểu đồ giữa.

  Sinh viên khi đó thấy được: cập nhật ở Nóng lật thứ tự ở Mát qua $w_{\mathrm{ch}}$ dùng chung.
- Viết «−5» bằng chữ thường để về trần 4 ký hiệu.

**L07-4-03 (ứng dụng).**

- Câu nối nói rõ giới hạn: «Sarsa vượt luật viết tay; thứ tự hai hành động vẫn do đặc trưng chọn trước quyết định.»
- Trả lại nhãn «một lần huấn luyện» vào chú thích trục: «số ống trung bình qua 100 lượt kiểm tra, một lần huấn luyện».
- Nếu bài thực hành dùng một khối Fourier cho mỗi hành động, ghi «Fourier bậc 3, mỗi hành động một khối». Dòng này làm vai liên hệ thực tế cho đặc trưng cặp.

**L07-4-06.** Thêm «▷ như MC-GRADIENT» cạnh dòng 2.5, như L07-3-04 đã làm. Chữ trong mã giả không tính âm tiết.

**L07-4-02.** «Sarsa dạng bảng là trường hợp riêng với chỉ thị cặp» thay cho «Bảng $Q$ …». Câu khớp dòng khóa L07-4-00 và bớt một ký hiệu.

**L07-4-04.** «π₁ tối ưu (Bài 04)» ở hàng đối chiếu.

**Tinh chỉnh:**

- L07-4-05: thêm một nhãn hình, «TD(0) bán gradient: cùng δ = 2, đổi một hệ số chung».
- L07-4-11: ghi «Bài tập 07.8 của tệp bài tập» như L07-5-10 ghi số bài, và thêm «Gợi ý: so mục tiêu của MC-GRADIENT với MỤC-TIÊU-SARSA» (trang bài tập có trần 80).

**Thứ tự ưu tiên:**

1. L07-4-09: câu giới hạn khi hành vi đổi theo $w$, vế chệch–phương sai, dòng $\mathbf A_{11}$ theo khung L07-5-04, biên của lưới, giãn ma trận.
2. L07-4-10: hậu quả của giới hạn.
3. L07-4-07: lưới $\hat q$.
4. L07-4-08: lý do giữ hành động, nhãn hình.
5. Câu nối L07-4-03, các tinh chỉnh.

---

## Câu hỏi cho tác giả

1. Muốn sinh viên tự tính được hàng nhanh của $\mathbf A$ và $\mathbf c$ ($-\tfrac{15}{128}$, $\tfrac{43}{128}$, $-\tfrac5{12}$) thì cần thêm một trang dựng. Deck đang đúng trần 72 trang (10 + 17 + 13 + 12 + 12 + 8). Tác giả có muốn đặt phần dựng này, cùng hệ của π_deu và π_nh, trong mạch «Phụ lục» sau Tài liệu tham khảo không?
2. Muốn *thấy* «hành vi đổi theo $w$ thì có thể dao động» cần một lượt chạy mà chính sách lật qua lại. Trên xe đua, π_ch là ứng viên nhất quán duy nhất, nên phải có ví dụ thứ hai tính tay, trái TB25. Tác giả có chấp nhận để ý này là một vế câu có trích dẫn (Gordon 1996, đã có ở L07-6-07), không kèm hình không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | giữa mốc 8 và 9: L07-4-01 và L07-4-04 cho thấy vì sao cần $\hat q$ và đặc trưng giới hạn gì; nhưng hậu quả của giới hạn «giá trị ε-tham lam» (L07-4-10), và việc Sarsa với hành vi đổi theo $w$ không có bảo đảm (L07-4-09), không rút ra được từ trang |
| Hiểu trực quan thuật toán | 8,5 | giữa mốc 8 và 9: Sarsa kể lại được từng bước, khớp listing, chạy tay và hình «chọn trước cập nhật», phép kiểm điểm dừng nay có ý quy về TD(0); còn thiếu lý do giữ hành động đã chọn (L07-4-08) và đường tính của lưới phân bố cặp (L07-4-09) |
| Mạch dẫn dắt | 8 | mốc 8: mười bước đúng thứ tự và thuật ngữ đã thống nhất, nhưng bước đánh giá thiếu chệch–phương sai (L07-4-09), câu nối L07-4-03 → 4-04 còn mơ hồ, và L07-4-10 chưa thành lý do cho cải tiến |
| Trực quan hóa | 8,5 | giữa mốc 8 và 9: lưới phân bố cặp, ô kết quả và vòng nhất quán ở L07-4-09 cùng hình quá trình ở L07-4-08 mang ý chính; kết quả sau hai lượt ở L07-4-07 vẫn viết bằng chữ, ma trận L07-4-09 dựng chật, hình L07-4-08 chưa cho thấy cập nhật ở Nóng lan sang Mát |
| Liên kết ví dụ–toán | 8,5 | giữa mốc 8 và 9: công thức đặc trưng cặp, tính chất và cập nhật đều có dòng thay số; hệ $\mathbf A w=\mathbf c$ có đủ hai hàng và thừa số phân bố khớp màu lưới; nhưng thừa số thứ hai của $\mathbf A_{11}$, các thừa số của $\mathbf c_1$ và hàng nhanh chưa có nghĩa trên trang |
| Cân bằng trực giác–chứng minh | 8,5 | giữa mốc 8 và 9: tính chất lớp tham lam có trực giác và dòng chứng minh; hội tụ với hành vi cố định có ý chứng minh (TD(0) trên chuỗi cặp) và ví dụ π_ch, π_deu; còn kết quả «không bảo đảm khi hành vi đổi theo $w$» bị bỏ khỏi mặt trang |
| Từ lý thuyết đến thuật toán | 8,5 | giữa mốc 8 và 9: mỗi dòng listing gắn với một ý đã nêu (ε-tham lam với L07-4-01, cặp kế với L07-4-05, gradient $x(s,a)$ với L07-4-02, chi phí với $m$ ở L07-4-06); dòng 2.3 «chọn trước cập nhật» chưa có lý do trên trang, dòng 2.5 thiếu chú thích trỏ về MC-GRADIENT |
