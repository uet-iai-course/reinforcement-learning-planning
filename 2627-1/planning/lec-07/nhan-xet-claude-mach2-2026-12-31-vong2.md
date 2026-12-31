# Nhận xét của Claude CLI (thay Codex): mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 17 trang (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Hàm giá trị tuyến tính và Monte Carlo gradient" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/2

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
Ảnh đính kèm là 17 trang của phần này, đúng thứ tự trình chiếu (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient" (Bài 07)

Tôi đã đọc 17 ảnh trong `trang/`, `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Mọi số trên trang tôi đều tính lại: $v_\pi$, $\eta$, $\overline{\mathrm{VE}}(0)$, $\Sigma_\mu$, $z_\mu$, $w_{\mathrm{MC}}$, mức đáy 6,46, các lợi tức, bảy hàng chạy tay, mức 37,23 / 30,77 và $-\tfrac{144}{85}$. Tất cả đều đúng.

---

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của L07-2-00 … L07-2-16, cộng những gì mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Bảng tra ở Bài 05–06 lưu mỗi trạng thái một số. Vì vậy nó không dùng được khi trạng thái quá nhiều, và sửa một ô không giúp gì cho ô bên cạnh (mạch 1).

Phần này thay bảng bằng một hàm tuyến tính theo đặc trưng và cho thấy một cập nhật lan sang trạng thái khác. Với một hệ số chung, không $w$ nào khớp cả Mát lẫn Nóng. Vì thế phần này chọn thước đo là sai số giá trị, cân theo tần suất ghé $\mu$, rồi tìm điểm cực tiểu $w_{\mathrm{MC}}\approx-0{,}81$ của thước đo đó.

Sau đó phần này dựng Monte Carlo gradient: lấy lợi tức thay cho giá trị thật chưa biết. Phần này chạy tay hai lượt, chứng minh thuật toán tới $w_{\mathrm{MC}}$ khi bước học thỏa Robbins–Monro, rồi nêu giới hạn: phải chờ hết lượt và lợi tức nhiễu.

*Kể được trọn từ mặt trang.* Câu mở đầu L07-2-04 ("Không $w$ nào khớp cả hai trạng thái…") đã lấp chỗ hổng L07-2-03→04 của lần trước.

### 2. Các phương pháp

**Hàm giá trị tuyến tính, bảng tra và gộp trạng thái (L07-2-01, L07-2-02)**
- Ý tưởng: mỗi trạng thái được mô tả bằng một vector đặc trưng cố định. Dự đoán là tổng các đặc trưng nhân với hệ số học được.
- Bảng tra là trường hợp mỗi trạng thái có một đặc trưng chỉ thị riêng. Gộp trạng thái là trường hợp nhiều trạng thái chung một hệ số. Cả hai là trường hợp riêng của hàm tuyến tính; hình ba cột cho thấy rõ.
- Hai phi ví dụ ($2+w$ và $\max(0;wx)$) đều cụ thể và kể lại được.

**Khái quát hóa (L07-2-03)**
- Sửa $w$ ở Mát thì dự đoán ở Nóng cũng đổi, tỉ lệ với tích hai vector đặc trưng. Với mức nóng, Nóng tăng gấp đôi Mát và đi *xa* giá trị thật (mũi tên đứt đã có chú thích). Với chỉ thị, Nóng đứng yên.
- Trong dòng $\tfrac14\cdot\tfrac74\cdot1\cdot2$, tôi đoán được $1\cdot2=x(\mathrm M)x(\mathrm N)$. Nhưng $\tfrac14$ là bước học và $\tfrac74$ là sai số (lợi tức đầu lượt 1 trừ dự đoán 0) thì trang chưa nói. Hai số này đến L07-2-08 mới có, mà ở đó $\tfrac74$ cũng chưa có đường tính: **không rút ra được từ trang chiếu (L07-2-03)**.

**Phân bố ghé và sai số giá trị (L07-2-04 → L07-2-06)**
- Mỗi bước của lượt hoặc là bước đầu ở Mát, hoặc đến từ bước trước. Từ đó có hai phương trình cho $\eta$, giải ra $(6;2)$, và $\mu=(\tfrac34;\tfrac14)$. Thanh tám ô cho thấy điều đó. Kể lại được.
- Sai số giá trị là trung bình bình phương độ lệch, cân theo $\mu$. Tại $w=0$ nó bằng 7,60, tức lệch điển hình 2,76 đơn vị lợi tức.
- L07-2-06 cho thấy cân đều thì ra một số khác (13,20). Tôi kể được *"cân theo $\mu$ vì các bước của lượt rơi vào trạng thái theo tỉ lệ $\mu$"*. Nhưng hai số 7,60 và 13,20 tính tại cùng $w=0$ với hai thước đo khác nhau, nên không so sánh được với nhau. Trang không nói cân sai thì *hỏng gì*: đáy dời đi đâu, hay trạng thái hiếm chiếm trọng số quá mức. Lý do còn yếu, chưa đến mức "không rút ra được".

**Nghiệm cực tiểu (L07-2-07)**
- Đáy là nơi "lực kéo về giá trị thật" $z_\mu$ cân với phần dự đoán $\Sigma_\mu w$. Tại $w=0$, Mát kéo $+\tfrac{18}{17}$, Nóng kéo $-\tfrac{42}{17}$, tổng âm, nên đáy nằm bên trái. Hình parabol cho đáy 6,46 tại $\approx-0{,}81$.
- $\tfrac{18}{17}$ và $\tfrac{42}{17}$ không có đường tính trên trang. Tôi phải tự thấy đó là $\tfrac34\cdot\tfrac{24}{17}\cdot1$ và $\tfrac14\cdot\tfrac{84}{17}\cdot2$.

**Monte Carlo gradient (L07-2-08 → L07-2-14)**
- Ý tưởng trong một câu: giá trị thật chưa biết, nên lấy lợi tức quan sát được làm mục tiêu (trung bình lợi tức bằng giá trị thật), rồi đẩy hệ số chung theo hướng giảm bình phương sai số của mẫu đó.
- Các bước:
  1. Đặt hệ số bằng 0.
  2. Mỗi lượt: sinh trọn lượt theo chính sách, bỏ lượt bị cắt.
  3. Đi ngược từ cuối lượt để tính lợi tức của từng bước.
  4. Đi xuôi từng bước: lấy lợi tức trừ dự đoán hiện tại để được sai số, rồi cộng vào hệ số bước học × sai số × đặc trưng của trạng thái vừa ghé.
- Vì sao giải được bài toán: mỗi cập nhật là một bước gradient của bình phương sai số trên một mẫu (L07-2-08 đã ghi đẳng thức này). Mọi lần ghé đều được cập nhật, nên trung bình Mát góp 6 lần, Nóng 2 lần, đúng tỉ lệ $\mu$. Hướng trung bình ở $w=0$ vì thế bằng $-\tfrac{24}{17}$, chính là mũi tên tổng ở L07-2-07. L07-2-13 nói tiếp: hướng trung bình mỗi lượt bằng $8\cdot\tfrac74\,(w_{\mathrm{MC}}-w)$, với $8=6+2$. Chuỗi lý do đã liền.
- Khác Monte Carlo dạng bảng: sửa một hệ số chung thay vì một ô. Dạng bảng là trường hợp riêng với đặc trưng chỉ thị.
- Lượt chạy tay (L07-2-10) khớp listing, mỗi hàng là một lời gọi CẬP-NHẬT-GRADIENT.
- Ba chỗ tôi không kể được hoặc sẽ hiểu sai:
  - L07-2-13 viết "Giữ $w$ cố định trong lượt". Listing (dòng 2.3) và bảng chạy tay lại sửa $w$ *sau mỗi bước* trong lượt. Tôi không biết đây là cách thuật toán chạy hay chỉ là một phép xấp xỉ của chứng minh: **không rút ra được từ trang chiếu (L07-2-13)**.
  - L07-2-10 nói bước cuối ở Nóng "sửa hết sai số, cho $w=-5$ ở cả hai lượt". Trang không nói rằng với $\alpha=\tfrac14$ cố định, *mọi* lượt sẽ kết thúc ở $-5$. Bước cuối luôn là Nóng → Quá nhiệt với lợi tức $-10$, nên $w=-10/2$. Hệ quả: phần "(2) do ước lượng" bằng 30,77 ở L07-2-14 không bao giờ giảm nếu bước học không giảm. Sinh viên dễ hiểu sai rằng chạy thêm lượt là đủ, và bỏ lỡ ví dụ trực quan nhất cho điều kiện Robbins–Monro.
  - Ở L07-2-12, "cùng $h$" không có nghĩa trên trang. Bản sửa đã bỏ $h$ khỏi L07-2-04, nên trong mạch không còn chỗ nào định nghĩa nó. "Hầu chắc chắn" cũng chưa được giải thích: **không rút ra được từ trang chiếu (L07-2-12)**.

**Chọn bước học theo $\kappa$ (L07-2-11)**
- Trang nói: một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ của sai số ở $s$, và $\kappa$ là trung bình phần đó. Trang *không* nói vì sao lại là $\alpha\lVert x\rVert^2$ (đó là mệnh đề lan ở L07-2-03 với $s'=s$).
- $\kappa=\tfrac7{16}$ cũng không có dòng tính ($\tfrac34\cdot\tfrac14+\tfrac14\cdot1$). Số $\tfrac7{16}$ lại trùng với bước đầu lượt 1 ở L07-2-03 và L07-2-08, nên tôi dễ tưởng $\kappa$ chính là cập nhật đầu. Thật ra hai số trùng nhau chỉ vì $G_0=\Sigma_\mu=\tfrac74$: **không rút ra được từ trang chiếu (L07-2-11)**.

**Lần ghé đầu (L07-2-15)**
- Thuật ngữ đã được gói ngay trong câu hỏi. Lời giải kể lại được: cùng công thức đáy, nhưng trọng số $(\tfrac12;\tfrac12)$ thay cho $\mu$.
- Lý do "tối đa một lần mỗi lượt, *nên* cân đều" chưa đủ. Cần thêm "mọi lượt đều ghé cả Mát và Nóng".

### 3. Các công thức chính

| Trang | Công thức | Kể lại các thành phần (chỉ từ mặt trang) |
|---|---|---|
| L07-2-01 | $\hat v=w^\top x(s)$, $\nabla_w\hat v=x(s)$ | $w_i$ là hệ số học, $x_i(s)$ là đặc trưng cố định; dự đoán là tổng các tích. Gradient là chính đặc trưng, nên đặc trưng lớn thì dự đoán nhạy. Đọc được. |
| L07-2-03 | $\hat v(s',w+\alpha e x(s))-\hat v(s',w)=\alpha e\,x(s)^\top x(s')$ | Bước học × sai số × độ giống nhau của hai trạng thái. Có dòng chứng minh trong công thức và dòng thay số $\tfrac78$. Nguồn của $\tfrac14$ và $\tfrac74$ chưa có (xem trên). |
| L07-2-04 | hai phương trình cho $\eta$ | Số "1" là bước đầu ở Mát; mỗi số hạng còn lại là số bước đến từ một trạng thái nhân xác suất chuyển (hai cạnh tô vàng). Giải được $(6;2)$. Đọc được. |
| L07-2-05 | $\overline{\mathrm{VE}}=\sum_s\mu(s)[v_\pi-\hat v]^2$ | (1) tỉ lệ bước ở $s$, (2) bình phương sai số. Thay số được 7,60, căn bậc hai là 2,76. Đọc được. |
| L07-2-07 | $-\tfrac12\nabla\overline{\mathrm{VE}}=z_\mu-\Sigma_\mu w=0$ | $z_\mu$: lực kéo về giá trị thật, cân theo $\mu$. $\Sigma_\mu w$: phần dự đoán đã giải thích được. Đáy là nơi hai phần cân nhau. Thiếu đường tính $\tfrac{18}{17}$, $\tfrac{42}{17}$; dòng $\min\overline{\mathrm{VE}}$ không ghi kết quả (6,46 chỉ có trong hình). |
| L07-2-08 | $w\leftarrow w+\alpha[G_t-\hat v]x(S_t)$ và $[G_t-\hat v]x=-\tfrac12\nabla_w[G_t-\hat v]^2$ | (1) lợi tức làm mục tiêu, (2) dự đoán, hiệu là sai số, (3) đặc trưng quyết định sửa hệ số nào và sửa bao nhiêu. Đẳng thức gradient giải thích tên gọi. Đọc được, trừ nguồn của $G_0=\tfrac74$. |
| L07-2-11 | $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2$ | Mẫu số là độ lớn trung bình của đặc trưng. $\kappa$ là phần sai số được sửa ở trạng thái điển hình. Thiếu lý do của $\alpha\lVert x\rVert^2$ và đường tính $\kappa$. |
| L07-2-12 | Robbins–Monro | Kể được nhờ L07-2-13: tổng bước học vô hạn để đi tới đáy, tổng bình phương hữu hạn để nhiễu tắt. $h$ không có nghĩa. |
| L07-2-13 | $\Delta w_k=\alpha_k[(1)+\xi_k]$, $(1)=8\cdot\tfrac74(w_{\mathrm{MC}}-w)$ | (1) hướng trung bình chỉ về đáy, mạnh tỉ lệ khoảng cách; (2) nhiễu kỳ vọng 0; $8=6+2$ bước mỗi lượt. Đọc được, trừ câu "giữ $w$ cố định". |
| L07-2-14 | $\overline{\mathrm{VE}}(w_k)=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+(w_k-w_{\mathrm{MC}})^\top\Sigma_\mu(\cdot)$ | (1) phần do đặc trưng, 6,46, không giảm được; (2) phần do ước lượng, 30,77 tại $w=-5$. Tách được vì gradient bằng 0 ở đáy. Đọc được. |
| L07-2-15 | $w=-\tfrac{144}{85}$ | Công thức đáy với trọng số đều. Đọc được. |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-2-13: giải thích số 8, dạng tổng quát, dòng lý do | **Đã làm tốt** | Có $\sum_s\eta(s)$ với ngoặc "$8=6+2$", có dạng tổng quát, câu "lợi tức trung bình bằng giá trị thật" đứng đầu trang. Hình "kéo về $w_{\mathrm{MC}}$ từ hai phía" **chưa làm** (mạch 3 có hình này ở L07-3-08, nên hai mạch chưa đồng bộ). Phát sinh mới: câu "Giữ $w$ cố định trong lượt" trái với listing. |
| L07-2-08: đẳng thức gradient, mũi tên trung bình $-\tfrac{24}{17}$ | **Đã làm tốt** | Có cả hai. Nhãn "tổng: −24/17" chưa nói rõ đó là $z_\mu$, tức mũi tên tổng ở L07-2-07. |
| L07-2-03: nguồn số, dòng thay số, dòng chứng minh, chú thích mũi tên, câu chốt | **Làm phần lớn** | Có dòng chứng minh trong mệnh đề, dòng thay số $\tfrac78$ và chú thích "hướng tới giá trị thật". Câu chốt chuyển sang đầu L07-2-04, đặt ở đó hợp lý. Nguồn của $\tfrac14$ và $\tfrac74$ vẫn chưa nêu. |
| L07-2-04: suy ra $\eta$, câu mở, bớt ký hiệu | **Đã làm tốt** | Hai phương trình, câu "Mỗi bước là bước đầu… hoặc đến từ bước trước", hai cạnh tô vàng. Hệ quả phụ: $h$ biến mất nhưng vẫn được dùng ở L07-2-12 (và L07-3-09). |
| L07-2-11: bỏ dòng lạc chỗ, bộ nhớ, cơ sở $\kappa$ từ mệnh đề lan, hình, đổi chiều ví dụ | **Làm một phần** | Đã bỏ dòng "đặc trưng kết thúc bằng 0" và thêm "Lưu cả lượt". Chưa có chi phí, chưa có cơ sở $\alpha\lVert x\rVert^2$, chưa có hình, chưa có dòng tính $\kappa$. |
| L07-2-14: trục số lợi tức, "chờ 4 bước", lý do tách, câu Lunar Lander | **Làm phần lớn** | Có "chờ 4 bước", bốn lợi tức ở Mát quanh 1,41, lý do "$\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$". Lợi tức nhiễu vẫn là chữ, chưa vẽ. Câu Lunar Lander gọn hơn nhưng vẫn thiếu tân ngữ ("đo" cái gì). |
| L07-2-10: hình quỹ đạo $w$, "vẫn xa đáy" | **Chưa làm** | Khoảng trống bên phải chỉ có một câu. |
| L07-2-01: phi ví dụ $2+w$, bớt ký hiệu | **Đã làm tốt** | Đúng như đề xuất; trang còn 4 ký hiệu nội dòng. |
| L07-2-02: liên hệ Lunar Lander | **Chưa làm** | Khung khái niệm của chỉ thị và gộp vẫn thiếu liên hệ thực tế. |
| L07-2-05: câu "Trực quan." | **Đã làm tốt** | $\sqrt{7{,}60}\approx2{,}76$, cùng đơn vị với lợi tức. |
| L07-2-06: lý do chọn $\mu$, liên hệ thực tế | **Làm một phần** | Có câu lý do, nhưng câu này nhắc lại định nghĩa hơn là nêu hệ quả. Chưa có liên hệ thực tế. |
| L07-2-07: hàng $\overline{\mathrm{VE}}(w_{\mathrm{MC}})$, giải thích tên $w_{\mathrm{MC}}$ | **Phần lớn** | Đã có "giới hạn của Monte Carlo gradient". Hàng $\min\overline{\mathrm{VE}}$ có công thức nhưng chưa có kết quả 6,46. |
| L07-2-09: "trường hợp riêng", chú thích "bị cắt" | **Một nửa** | Đã có chữ "Trường hợp riêng". Chú thích "▷ bỏ lượt bị cắt" vẫn dùng tên trước khi giải thích. |
| L07-2-15: nhắc lại lần ghé đầu | **Đã làm** | Gói trong câu hỏi, nhưng lý do chưa đủ (xem trên). |
| L07-2-00: dòng khóa thành kiến thức | **Đã làm tốt** | Năm mệnh đề, đúng trần. |

Bản sửa xử lý tốt cả ba chỗ "không rút ra được" quan trọng nhất của lần trước: số 8, nguồn gốc chữ "gradient" và $\eta(\mathrm M)$. Những chỗ còn lại tập trung ở L07-2-10 → L07-2-12: cài đặt, bước học, giả thiết.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán (mạch 2 → 3) | Điều khiển (mạch 4 → 5) |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 (xe đua, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt) ✓ | L07-4-02 ✓ |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, L07-4-03 ✓ |
| 4. Tính chất | L07-2-01 … 07 ✓ | L07-4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần, ngay sau listing | L07-2-10 ✓ (8 lượt bấm) | L07-4-07 ✓ |
| 8. Cài đặt, không mã | L07-2-11 ✓ | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-12, 13, 14: điểm tới ✓, điều kiện ✓, không chệch và phương sai ✓ (nêu bằng lời), **chi phí ✗** | L07-4-09 ✓ |
| 10. Cải tiến, rồi bài tập | Câu hỏi L07-2-15, bài tập L07-2-16; TD(0) ở mạch 3 (giới hạn "8 bước" L07-3-01, chỗ đổi tô L07-3-04, chạy tay cùng lượt L07-3-05, $\mathbf A w=\mathbf c$ L07-3-06, tỉ số 1,3 % L07-3-11) ✓ | Q-learning mạch 5, phản ví dụ L07-5-05/06, bộ ba L07-5-07; lời giải bài tổng hợp L07-5-11 ✓ |

Các chỗ lệch bên trong mạch 2, tính vào **Mạch dẫn dắt**:
1. **L07-2-03 vẫn dùng kết quả của bước 5.** Bước học $\tfrac14$ và sai số $\tfrac74$ (lợi tức đầu lượt 1) xuất hiện trước khi ý tưởng thuật toán sinh ra chúng. Đã nhẹ hơn lần trước, nhưng còn.
2. **Bước 9 thiếu chi phí.** Mạch 2 không có chỗ nào nói bộ nhớ tỉ lệ độ dài lượt hay mỗi cập nhật tốn $O(d)$. Thông tin này chỉ có ở bảng so sánh L07-3-10 của mạch sau. "Chờ 4 bước" là độ trễ, không phải chi phí.
3. **L07-2-10 → L07-2-12 thiếu lý do chuyển sang giả thiết bước học.** Lượt chạy tay cho thấy $\alpha=\tfrac14$ cố định khóa $w$ ở $-5$ cuối mọi lượt. Đó là lý do tự nhiên cho "$\alpha_k$ giảm, Robbins–Monro", nhưng không trang nào nối hai điều này.
4. **L07-2-09 dùng "lượt bị cắt" trước khi giải thích.** Đầu vào cũng không có giới hạn bước $L$ (L07-3-04 xác nhận MC-GRADIENT không có $L$), nên sinh viên không biết lượt bị cắt ở đâu ra.
5. **L07-2-15 → L07-2-16 chồng nhau.** Câu hỏi khẳng định "cân đều" và cho sẵn $-\tfrac{144}{85}$, mà bài tập (a) hỏi đúng điều đó còn (b) dùng đúng số đó. Lý do trong câu hỏi lại chưa đủ.

*Ghi chú ngoài phạm vi chấm:*
- L07-3-01 viết "Monte Carlo gradient giữ nguyên $w$ cả lượt", trái với listing L07-2-09 và bảng chạy tay L07-2-10: $w$ đổi sau mỗi bước, cả hai lượt đều có bốn hoặc ba giá trị $w$ khác nhau. Nên sửa thành "chỉ có mục tiêu khi hết lượt".
- L07-3-09 dùng $h$, mà sau bản sửa không còn chỗ nào định nghĩa $h$.
- Các giả thiết ở mạch 3–5 đúng như yêu cầu: theo chính sách với $\mu$ của chính sách đang đánh giá; hướng TD không là gradient; cận chỉ cho nhiệm vụ tiếp diễn; Q-learning không có bảo đảm chung.

---

## Kiểm các yêu cầu chung

**Trang tiêu đề (L07-2-00).** Năm cụm, đều là kiến thức thu được ✓.

**Khung khái niệm:**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Hàm tuyến tính | L07-2-01 ✓ | $d=1$ ✓ | $2+w$ ✓ | $\nabla=x$ ✓ | ✗ (chỉ ở mạch 1, không dẫn lại) |
| Chỉ thị, gộp | L07-2-02 ✓ | hình ✓ | $\max(0;wx)$ ✓ | "trường hợp riêng" ✓ | ✗ (9 216 ô của Lunar Lander chính là chỉ thị) |
| Khái quát hóa | L07-2-03 ✓ | ✓ | khung chỉ thị ✓ | mệnh đề ✓ | ✗ |
| $\mu$ | L07-2-04 ✓ | ✓ | cân đều, L07-2-06 ✓ | hai phương trình ✓ | ✗ |
| $\overline{\mathrm{VE}}$ | L07-2-05 ✓ | 7,60 ✓ | L07-2-06 ✓ | L07-2-07 ✓ | L07-2-14 (câu còn cụt) |

**"Trường hợp riêng".** L07-2-02 ✓ và L07-2-09 ✓. Câu ở L07-2-09 vẫn hơi tỉnh lược ("đặc trưng chỉ thị cho Monte Carlo dạng bảng").

**Câu cụt, thiếu bối cảnh:**
- "Lunar Lander chưa biết $v_\pi$, nên đo bằng lợi tức kiểm tra." (L07-2-14): thiếu tân ngữ của "đo".
- "▷ bỏ lượt bị cắt" (L07-2-09).
- "Đáy nằm ở phía $w<0$ vì đóng góp của Nóng lớn hơn của Mát." (L07-2-07): không nói đóng góp vào cái gì.

**Tên ở lần dùng đầu:**
- $h$ (L07-2-12): không có định nghĩa.
- "hầu chắc chắn" (L07-2-12, hai lần): chưa giải thích.
- "lượt bị cắt" (L07-2-09).
- $\kappa$ (L07-2-11): có định nghĩa, nhưng không có đường tính.

**Mã nội bộ, huy hiệu.** Không có ✓. **Ranh giới với Bài 05–06.** Chỉ nhắc lại ✓. **Giả thiết định lý** ✓.

**Mật độ:**
- L07-2-12 có 6 ký hiệu nội dòng ($\mathcal S$, $\pi$, $h$, $\Sigma_\mu$, $\alpha_k$, $w_k\to w_{\mathrm{MC}}$), trần là 4.
- L07-2-16 có 5.
- L07-2-04 đưa vào cùng lúc $\eta$ và $\mu$ (nit).
- L07-2-14 đang sát trần 40 âm tiết.
- Cả bài đúng **72 trang**, nên mọi đề xuất dưới đây sửa tại chỗ.

---

## Đề xuất theo trang (ưu tiên các chỗ "không rút ra được")

**L07-2-10: vẽ quỹ đạo $w$ và nói rõ hệ quả của $\alpha$ cố định.** Đây là chỗ có lợi nhất, vì nó nối chạy tay, cài đặt và định lý.
- Hình ở khoảng trống bên phải. Trục ngang là bảy lần cập nhật, có vạch ngăn giữa lượt 1 và lượt 2. Trục đứng là $w$ từ $-6$ tới $1$.
- Bảy điểm nối nét: $\tfrac7{16}$, $-\tfrac14$, $-\tfrac{15}{16}$, $-5$, $-\tfrac{31}8$, $-\tfrac{117}{32}$, $-5$.
- Đường ngang đứt tại $w_{\mathrm{MC}}\approx-0{,}81$, ghi "đáy".
- Ba điểm ở Nóng (cập nhật 2, 4, 7) tô vàng, ghi "$\alpha x^2=1$: nhảy tới $G/2$". Hai điểm cuối lượt ghi "$-10/2$".
- Thay câu ở lượt bấm 8 bằng: "Bước cuối mỗi lượt ở Nóng có $\tfrac14\cdot2^2=1$, nên mọi lượt kết thúc ở $w=-5$: bước học cố định $\tfrac14$ không đưa $w$ tới đáy."

**L07-2-13: gỡ mâu thuẫn với listing, thêm hình "kéo về".**
- Thay câu đầu bằng: "Bỏ qua thay đổi của $w$ trong một lượt (cỡ $\alpha_k$); lợi tức trung bình bằng giá trị thật:".
- Thêm hình cạnh hai dòng Robbins–Monro, đồng bộ với L07-3-08. Trục $w$, điểm $w_{\mathrm{MC}}\approx-0{,}81$ ghi "hướng trung bình = 0". Tại $w=0$, mũi tên sang trái ghi $14\cdot(-0{,}81)\approx-11{,}3$. Tại $w=-5$, mũi tên sang phải ghi $\approx+58{,}7$. Tiêu đề hình: "kéo về $w_{\mathrm{MC}}$ từ hai phía".

**L07-2-11: dựng lại quanh mệnh đề lan và lượt chạy tay.**
- Bullet 3 viết thành: "Theo mệnh đề lan với $s'=s$, một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ của sai số ở $s$."
- Đổi chiều khối tính: Mát $\tfrac14$, Nóng $1$, rồi $\kappa=\tfrac34\cdot\tfrac14+\tfrac14\cdot1=\tfrac7{16}$, rồi $\alpha=\kappa/\Sigma_\mu=\tfrac14$.
- Hình: hai cột có độ rộng theo $\mu$ ($\tfrac34$, $\tfrac14$) và độ cao $\tfrac14$, $1$. Vạch đứt tại $\kappa=\tfrac7{16}$. Vạch đỏ tại 1, ghi "sửa hết; vượt 1 thì sai số đổi dấu". Cột Nóng ghi "như lượt chạy tay".
- Thay "Lưu cả lượt: lợi tức tính ngược." bằng "Lưu cả lượt: bộ nhớ tỉ lệ độ dài lượt; mỗi cập nhật $O(d)$." Câu này lấp bước "chi phí".
- Chuyển "Bỏ lượt bị cắt…" vào chú thích listing để giữ trần.

**L07-2-12: định nghĩa $h$ và về trần ký hiệu.**
- Viết giả thiết bằng chữ: "tập trạng thái hữu hạn", "chính sách cố định", "các lượt độc lập, cùng phân bố trạng thái đầu $h$ (xe đua: luôn ở Mát), kết thúc với xác suất 1".
- Đưa "$w_k\to w_{\mathrm{MC}}$ hầu chắc chắn (với xác suất 1)" vào công thức hiển thị thứ hai. Trang còn $h$, $\Sigma_\mu$, $\alpha_k$, trong trần.

**L07-2-04: đặt tên cho số "1".** Thêm ngoặc dưới số 1 trong phương trình $\eta(\mathrm M)$: "$h(\mathrm M)=1$: bước đầu". Ngoặc nằm trong công thức hiển thị nên không tính vào trần nội dòng, và chuẩn bị $h$ cho L07-2-12 và L07-3-09.

**L07-2-03 và L07-2-08: nguồn của $\tfrac14$ và $\tfrac74$.**
- L07-2-03 viết: "Bước đầu lượt 1 ở Mát, bước học $\tfrac14$, sai số $\tfrac74$ (lợi tức đầu lượt): Nóng đổi $\tfrac14\cdot\tfrac74\cdot1\cdot2=\tfrac78$."
- Trong khối gathered ở L07-2-08 thêm dòng $G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$. Trang vẫn hai công thức hiển thị.
- Đổi nhãn "tổng: −24/17" thành "trung bình ở $w=0$: $z_\mu=-\tfrac{24}{17}$".

**L07-2-14: vẽ phương sai, nối số 8.**
- Thay dòng "Lợi tức nhiễu…" bằng một dải điểm. Trục ngang từ $-3{,}5$ tới $2$. Bốn chấm tím $\tfrac74$, $-\tfrac12$, $-3$, $-3$ (hai chấm chồng nhau ở $-3$). Vạch xanh tại $1{,}41$, ghi "$v_\pi(\mathrm{Mát})$". Nhãn: "cùng trạng thái, lợi tức trải từ $-3$ tới $1{,}75$".
- "Chờ hết lượt: trung bình 8 bước (= 6 + 2)". Câu này nối với L07-2-13 và L07-3-01.
- Câu Lunar Lander: "Lunar Lander chưa biết $v_\pi$, nên sai số đo so với lợi tức của lượt kiểm tra."
- Dải điểm thay được khoảng 8 âm tiết chữ, nên trang vẫn trong trần.

**L07-2-06: nêu hệ quả, không chỉ nhắc định nghĩa.** Thay câu cuối bằng: "Cân đều cho Nóng, chỉ 2 trong 8 bước, nửa trọng số; cân theo $\mu$ đo sai số trung bình trên đúng các bước tác tử gặp, và ước lượng được từ lượt mà không cần xác suất chuyển." Liên hệ thực tế, nếu còn chỗ: "Lunar Lander: 7 320 ô chưa ghé có $\mu=0$."

**L07-2-07:**
- Dòng $z_\mu$ viết đủ: $\tfrac34\cdot\tfrac{24}{17}\cdot1+\tfrac14\cdot(-\tfrac{84}{17})\cdot2$.
- Dòng cuối: $\approx7{,}60-1{,}14=6{,}46$.
- Câu dưới đổi thành: "Tại $w=0$, $-\tfrac12\nabla\overline{\mathrm{VE}}=z_\mu<0$: kéo của Nóng thắng kéo của Mát, nên đáy ở $w<0$."

**L07-2-02:** thêm "Bảng 9 216 ô của Lunar Lander là đặc trưng chỉ thị: 9 216 hệ số."

**L07-2-09:**
- Chú thích dòng 2.1: "▷ lượt dừng ở giới hạn bước trước khi tới Quá nhiệt: bỏ". Chữ trong `<pre>` không tính vào trần.
- Câu cuối: "Monte Carlo dạng bảng là trường hợp riêng với đặc trưng chỉ thị: dòng 2.3 chỉ sửa hệ số của $S_t$."

**L07-2-15 và L07-2-16:**
- Sửa lý do trong câu hỏi: "Lần ghé đầu cập nhật mỗi trạng thái một lần trong lượt có ghé nó; ở xe đua mọi lượt ghé cả hai (chỉ từ Nóng mới kết thúc), nên cân đều."
- Ở bài tập, bỏ $\pi_{\mathrm{deu}}$ hoặc $x=(1;2)$ khỏi dòng đầu, vì ví dụ chung đã biết. Trang về 4 ký hiệu nội dòng.

---

## Điểm trừ

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L07-2-13 | Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh | "Giữ $w$ cố định trong lượt" trái với listing và bảng chạy tay; không ghi là xấp xỉ | Viết thành "bỏ qua thay đổi cỡ $\alpha_k$ trong lượt"; thêm hình "kéo về" |
| L07-2-10, L07-2-14 | Hiểu trực quan thuật toán; Mạch dẫn dắt | Không nói $\alpha=\tfrac14$ cố định khóa $w=-5$ cuối mọi lượt; dễ hiểu sai rằng phần (2) giảm khi thêm lượt; lỡ lý do cho Robbins–Monro | Câu ở lượt bấm 8 và hình quỹ đạo $w$ |
| L07-2-11 | Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán; Trực quan hóa | $\kappa=\tfrac7{16}$ không có đường tính, trùng số với bước đầu; $\alpha\lVert x\rVert^2$ không gắn với mệnh đề lan; trang chỉ có chữ | Dòng tính $\kappa$, câu "theo mệnh đề lan với $s'=s$", hình hai cột |
| L07-2-11 / L07-2-14 | Mạch dẫn dắt | Bước đánh giá thiếu chi phí | "bộ nhớ tỉ lệ độ dài lượt; mỗi cập nhật $O(d)$" |
| L07-2-12 | Ý đồ của mạch (tên ở lần dùng đầu); mật độ | $h$ không có định nghĩa; "hầu chắc chắn" chưa giải thích; 6 ký hiệu nội dòng | Viết giả thiết bằng chữ; ngoặc $h(\mathrm M)=1$ ở L07-2-04 |
| L07-2-03 | Mạch dẫn dắt; Liên kết ví dụ–toán | $\tfrac14$ và $\tfrac74$ dùng trước khi được giới thiệu | Gọi tên hai số; dòng $G_0$ ở L07-2-08 |
| L07-2-06 | Ý đồ của mạch | Lý do chọn $\mu$ chỉ nhắc lại định nghĩa; hai số tại $w=0$ không so sánh được; thiếu liên hệ thực tế | Câu hệ quả và câu Lunar Lander |
| L07-2-14 | Trực quan hóa | Lợi tức nhiễu viết bằng chữ; câu Lunar Lander thiếu tân ngữ | Dải điểm; viết lại câu |
| L07-2-10 | Trực quan hóa | Quá trình $w$ dao động mới chỉ có bảng | Hình quỹ đạo |
| L07-2-15 → 16 | Mạch dẫn dắt | Lý do "tối đa một lần nên cân đều" chưa đủ; câu hỏi cho sẵn điều bài tập hỏi | Sửa lý do; bớt ký hiệu ở bài tập |
| L07-2-02, L07-2-03 | Ý đồ của mạch (khung khái niệm) | Thiếu liên hệ thực tế cho chỉ thị, gộp, khái quát hóa | Một dòng Lunar Lander |
| L07-2-07 | Liên kết ví dụ–toán | $\tfrac{18}{17}$, $\tfrac{42}{17}$, 6,46 không có đường tính trên dòng công thức | Viết đủ dòng $z_\mu$ và kết quả |
| L07-2-09 | Mạch dẫn dắt | "lượt bị cắt" dùng trước khi giải thích | Chú thích ở dòng 2.1 |

---

## Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ".** Danh sách nhãn được phép vẫn không có nhãn này, nên các phi ví dụ ở L07-2-01, L07-2-02 và L07-2-06 đứng không nhãn. Sinh viên khó nhận ra vai trò của chúng trong khung định nghĩa → ví dụ → phi ví dụ. Thầy muốn thêm "Phi ví dụ:" vào danh sách, hay dùng "Lưu ý:"? Điểm không bị trừ vì việc này.
2. **Trần 72 trang.** Mọi hình đề xuất ở trên đều đặt vào trang hiện có. Nếu thầy muốn hình quỹ đạo $w$ (L07-2-10) hoặc hình bước học (L07-2-11) thành trang riêng, cách hợp luật là gộp L07-2-05 với L07-2-06: giữ định nghĩa và dòng so sánh 7,60 / 13,20, bỏ dòng $\overline{\mathrm{VE}}(0)$ riêng. Thầy chọn cách nào?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ trang, chỗ nối L07-2-03→04 đã lấp; còn L07-2-06 nêu lý do chọn $\mu$ yếu, khung khái niệm thiếu liên hệ thực tế và $h$ không có nghĩa ở L07-2-12. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước, đẳng thức gradient và $8=6+2$ đã khớp listing và chạy tay; còn câu "giữ $w$ cố định" (L07-2-13) trái với listing, và trang không nói $\alpha$ cố định khóa $w=-5$. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự NT-RL-14 đúng, mỗi trang đẩy câu hỏi thêm một bước; còn bước đánh giá thiếu chi phí, chỗ chuyển từ chạy tay sang giả thiết bước học thiếu lý do, và L07-2-03 dùng số của bước 5. |
| Trực quan hóa | 8 | Mốc 8: các hình ở L07-2-02, 03, 04, 06, 07, 08, 14 mang ý chính; quá trình $w$ (L07-2-10), phần sai số được sửa (L07-2-11), hướng kéo (L07-2-13) và lợi tức nhiễu vẫn chỉ có bảng hoặc chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: hầu hết công thức có dòng thay số và số hạng có nghĩa (số 8, $\eta$, $\tfrac78$ đã sửa); còn $\kappa=\tfrac7{16}$ không có đường tính, cùng nguồn $\tfrac74$ ở L07-2-03 và đường tính $\tfrac{18}{17}$, $\tfrac{42}{17}$. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: nghiệm cực tiểu, phân tách sai số và hội tụ đều có dòng lý do kèm số; còn điều kiện Robbins–Monro chưa có trực giác trên ví dụ, và phép xấp xỉ "giữ $w$ cố định" chưa được nói rõ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng 2.3 gắn với gradient của bình phương sai số, với $\mu$ và với lợi tức không chệch; còn quy tắc chọn bước học ở L07-2-11 chưa gắn với mệnh đề lan, và "bỏ lượt bị cắt" chưa gắn với tính chất nào. |
