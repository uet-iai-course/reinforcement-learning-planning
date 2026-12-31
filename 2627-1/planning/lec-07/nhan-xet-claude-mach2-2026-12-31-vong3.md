# Nhận xét của Claude CLI (thay Codex): mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 17 trang (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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

Tôi đã đọc 17 ảnh trong `trang/`, cùng `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Tôi tính lại các số trên trang và thấy đều đúng: $v_\pi$, các xác suất chuyển, $\eta=(6;2)$, $\overline{\mathrm{VE}}(0)$, 13,20, $\Sigma_\mu$, $z_\mu$, $w_{\mathrm{MC}}$, mức đáy 6,46, $G_0=\tfrac74$, bảy hàng chạy tay, $\kappa$, hai mũi tên $+\tfrac{284}{17}$ và $-\tfrac{192}{17}$, các mức 37,23 / 30,77, và $-\tfrac{144}{85}$.

Có một chỗ không sai về số nhưng mâu thuẫn về nghĩa. Nhãn "tổng: −24/17" ở L07-2-08 và mũi tên "w = 0: −192/17 mỗi lượt" ở L07-2-13 cho hai con số khác nhau, trong khi cả hai đều có vẻ đo cùng một đại lượng (xem mục 2).

---

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của L07-2-00 … L07-2-16, cộng những gì mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Bảng tra của Bài 05–06 lưu mỗi trạng thái một số. Vì thế nó không dùng được khi trạng thái quá nhiều, và sửa một ô không giúp ô bên cạnh (mạch 1, L07-1-05).

Phần này thay bảng bằng một hàm tuyến tính của đặc trưng. Một cập nhật ở trạng thái này lan sang trạng thái khác. Vì một hệ số chung không khớp được cả Mát lẫn Nóng, phần này chọn một thước đo là sai số giá trị, cân theo tỉ lệ bước ghé $\mu$, và tìm đáy $w_{\mathrm{MC}}\approx-0{,}81$ của thước đo đó.

Sau đó phần này dựng Monte Carlo gradient: lấy lợi tức thay cho giá trị thật chưa biết. Phần này chạy tay hai lượt và vẽ $w$ dao động khi bước học cố định. Tiếp theo là chứng minh $w$ tới đáy khi bước học giảm theo Robbins–Monro, rồi giới hạn: phải chờ hết lượt, và lợi tức dàn rộng.

*Tôi kể được trọn phần này từ mặt trang.*

### 2. Các phương pháp

**Hàm tuyến tính, bảng tra, gộp trạng thái (L07-2-01, L07-2-02).** Dự đoán là tổng các đặc trưng cố định nhân với hệ số học được. Bảng tra là trường hợp mỗi trạng thái có một đặc trưng chỉ thị riêng. Gộp trạng thái là trường hợp nhiều trạng thái chung một hệ số. Hình ba cột cho thấy cả hai là trường hợp riêng của hàm tuyến tính. Hai phi ví dụ ($2+w$ và $\max(0;wx)$) đều kể lại được. *Đủ.*

**Khái quát hóa (L07-2-03).** Sửa $w$ ở Mát thì dự đoán ở Nóng đổi gấp đôi và đi xa giá trị thật. Với đặc trưng chỉ thị, Nóng đứng yên. Trang đã gọi tên "bước học nhân sai số".
- Vì sao sai số là $\tfrac74$? Màu tím gợi ý đó là lợi tức, nhưng chữ không nói. Phải sang L07-2-08 mới thấy $G_0=\tfrac74$: **không rút ra được từ trang chiếu (L07-2-03)**, có ở L07-2-08.
- Hình này trùng hệt hình ở L07-1-08 (câu hỏi của mạch 1). Trang chưa nối hình với các thừa số của công thức: $\alpha e=\tfrac7{16}$, $x(\mathrm M)^\top x(\mathrm N)=2$, còn với chỉ thị thì $x(\mathrm M)^\top x(\mathrm N)=0$.

**Phân bố ghé và sai số giá trị (L07-2-04 → L07-2-06).**
- Mỗi bước của lượt hoặc là bước đầu, hoặc đến từ bước trước. Từ đó có hai phương trình, giải ra $\eta=(6;2)$ và $\mu=(\tfrac34;\tfrac14)$. Thanh tám ô minh họa kết quả.
- Sai số giá trị tại $w=0$ là 7,60, tức lệch điển hình 2,76 đơn vị lợi tức. Kể được.
- L07-2-06 vẫn chỉ nói "cân theo $\mu$ vì các bước rơi theo tỉ lệ $\mu$". Câu này nhắc lại định nghĩa. Hai số 7,60 và 13,20 đo bằng hai thước khác nhau nên không so được với nhau, và trang không nói cân sai thì hỏng gì. Lý do còn yếu.

**Nghiệm cực tiểu (L07-2-07).** Đáy là nơi phần kéo về giá trị thật $z_\mu$ cân với $\Sigma_\mu w$. Tại $w=0$, Mát kéo $+\tfrac{18}{17}$ và Nóng kéo $-\tfrac{42}{17}$, nên đáy nằm bên trái.
- $\tfrac{18}{17}=\tfrac34\cdot\tfrac{24}{17}\cdot1$ và $\tfrac{42}{17}=\tfrac14\cdot\tfrac{84}{17}\cdot2$ phải tự dựng lại.
- Dòng $\min\overline{\mathrm{VE}}$ chỉ có công thức; con số 6,46 chỉ nằm trong hình.

**Monte Carlo gradient (L07-2-08 → L07-2-14).**
- *Ý tưởng:* giá trị thật chưa biết, nên lấy lợi tức quan sát được làm mục tiêu (trung bình lợi tức bằng giá trị thật). Mỗi bước, đẩy hệ số chung theo hướng giảm bình phương sai số của mẫu đó.
- *Các bước:*
  1. Đặt hệ số bằng 0.
  2. Mỗi lượt, sinh trọn lượt theo chính sách và bỏ lượt chưa kết thúc.
  3. Đi ngược từ cuối lượt để tính lợi tức từng bước.
  4. Đi xuôi từng bước: lấy lợi tức trừ dự đoán hiện tại được sai số, rồi cộng vào hệ số tích bước học × sai số × đặc trưng của trạng thái vừa ghé.
- *Vì sao giải được bài toán:*
  - Mỗi cập nhật là một bước gradient của bình phương sai số trên một mẫu (đẳng thức ở L07-2-08).
  - Mọi lần ghé đều được cập nhật, nên trung bình Mát góp 6 lần, Nóng 2 lần, đúng tỉ lệ $\mu$.
  - L07-2-13 cho thấy hướng trung bình mỗi lượt là $14(w_{\mathrm{MC}}-w)$, kéo $w$ về đáy từ hai phía; hình trục số vẽ đúng điều đó.
  - L07-2-13 đã ghi rõ phép xấp xỉ ("bỏ qua thay đổi của $w$ trong lượt, cỡ $\alpha_k$"), nên không còn trái với listing.
- *Khác Monte Carlo dạng bảng:* sửa một hệ số chung thay vì một ô. Dạng bảng là trường hợp riêng với đặc trưng chỉ thị.
- *Lượt chạy tay (L07-2-10)* khớp listing; mỗi hàng là một lời gọi CẬP-NHẬT-GRADIENT. Hình quỹ đạo 90 cập nhật cho thấy $w$ dao động từ −5 tới khoảng 2,6 quanh $w_{\mathrm{MC}}$, và mọi lượt kết thúc ở −5.
- *Những chỗ tôi không kể được:*
  - **Mâu thuẫn −24/17 và −192/17 (L07-2-08, L07-2-13).** Ở L07-2-08, sáu lần Mát và hai lần Nóng đi vào "cùng quy tắc", ra "tổng: −24/17". Ở L07-2-13, hướng trung bình *mỗi lượt* tại $w=0$ là −192/17. Cùng là "6 lần Mát + 2 lần Nóng" mà ra hai số. Thật ra −24/17 là trung bình *mỗi bước*, còn −192/17 = 8 × (−24/17) là tổng cả lượt. Trang không nói điều này: **không rút ra được từ trang chiếu (L07-2-08)**.
  - **Vì sao cuối lượt luôn là −5 (L07-2-10).** Câu "Ở Nóng, $1/4\cdot2^2=1$: cuối lượt $w=-5$" dùng khái niệm "phần sai số được sửa", mà khái niệm này đến L07-2-11 mới có. Trang cũng không nói "phần sửa bằng 1 thì dự đoán $2w$ nhảy đúng tới lợi tức −10, nên $w=-5$". Tôi phải đoán vì sao "1" dẫn tới "−5": **không rút ra được từ trang chiếu (L07-2-10)**.
  - **Vì vậy cần bước học giảm (L07-2-10 → L07-2-12).** Hình cho thấy bước học cố định không dừng ở đáy. Nhưng không trang nào nói câu nối "nên định lý đòi $\alpha_k$ giảm". L07-2-14 lấy đúng $w=-5$ để minh họa phần (2) = 30,77, mà không nói đó là $w$ cuối mọi lượt khi bước học là $\tfrac14$. Tôi tự nối được, nhưng phải đoán.

**Chọn bước học theo $\kappa$ (L07-2-11).**
- Trang nói: một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ của sai số tại $s$. Ở Mát phần này là $\tfrac14$, ở Nóng là 1. $\kappa=\tfrac7{16}$ là trung bình của nó, và $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2=\tfrac14$.
- Nhưng $\kappa$ được tính *từ chính* $\alpha=\tfrac14$, rồi lại suy ra $\alpha=\tfrac14$. Phép tính đi vòng tròn. Gặp bài toán mới, tôi không biết $\kappa$ chọn theo gì, và quy tắc này giúp gì: **không rút ra được từ trang chiếu (L07-2-11)**.
- Trang cũng không nói phần sửa vượt 1 thì sai số đổi dấu. Nóng đang đúng ở ngưỡng 1, và đó là lý do của −5 ở L07-2-10.
- "Mệnh đề lan" không trùng tên với "Mệnh đề (khái quát hóa)" ở L07-2-03. Tôi phải đoán đó là cùng một mệnh đề.

**Hội tụ (L07-2-12).** Kết luận "với xác suất 1" đã rõ.
- $h$ giờ có nguồn: ngoặc "$h(\mathrm M)$" dưới số 1 ở L07-2-04. Nhưng không chỗ nào nói $h$ là phân bố trạng thái đầu; tôi đoán từ câu "bước đầu hoặc đến từ bước trước".
- Hai điều kiện bước học không được gọi tên "Robbins–Monro" trên trang này. Tên ấy chỉ có ở L07-2-00 và L07-2-15.

**Lần ghé đầu (L07-2-15, L07-2-16).** Câu hỏi nêu trọng số $(\tfrac12;\tfrac12)$ như một dữ kiện; bài tập (a) hỏi vì sao. Cách chia này hợp lý, và lời giải kể lại được: cùng công thức đáy, chỉ thay trọng số.

### 3. Các công thức chính

| Trang | Công thức | Kể lại các thành phần (chỉ từ mặt trang) |
|---|---|---|
| L07-2-01 | $\hat v=w^\top x(s)$, $\nabla_w\hat v=x(s)$ | $w_i$ là hệ số học, $x_i(s)$ là đặc trưng cố định, dự đoán là tổng các tích. Gradient chính là đặc trưng. Đọc được. |
| L07-2-03 | $\hat v(s',w+\alpha e x(s))-\hat v(s',w)=\alpha e\,x(s)^\top x(s')$ | Bước học × sai số × tích hai vector đặc trưng. Có dòng chứng minh ngay trong công thức. Thiếu nguồn của $\tfrac74$, và chưa có dòng thay số $\tfrac14\cdot\tfrac74\cdot(1\cdot2)=\tfrac78$ (kết quả chỉ có trong hình). |
| L07-2-04 | hai phương trình $\eta$ | "1" là bước đầu ở Mát ($h(\mathrm M)$). Mỗi số hạng còn lại là số bước ở một trạng thái nhân xác suất chuyển (hai cạnh tô vàng). Đọc được. |
| L07-2-05 | $\overline{\mathrm{VE}}=\sum_s\mu(s)[v_\pi-\hat v]^2$ | (1) tỉ lệ bước, (2) bình phương sai số; thay số ra 7,60, căn bậc hai ra 2,76. Đọc được. |
| L07-2-07 | $z_\mu-\Sigma_\mu w=0$ | $z_\mu$ là phần kéo về giá trị thật, $\Sigma_\mu w$ là phần dự đoán. Thiếu đường tính $\tfrac{18}{17}$, $\tfrac{42}{17}$ và kết quả 6,46 trên dòng công thức. |
| L07-2-08 | $w\leftarrow w+\alpha[G_t-\hat v]x(S_t)$ | (1) lợi tức làm mục tiêu, (2) dự đoán, hiệu là sai số, (3) đặc trưng quyết định sửa bao nhiêu. Có đẳng thức gradient và dòng $G_0$. Nhãn "tổng −24/17" lệch nghĩa so với L07-2-13. |
| L07-2-11 | $\kappa=\sum\mu\,\alpha\lVert x\rVert^2$, $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2$ | Kể được nghĩa của mỗi số hạng, nhưng không kể được *công thức dùng để làm gì*, vì phép tính đi vòng tròn. |
| L07-2-12 | $\sum\alpha_k=\infty$, $\sum\alpha_k^2<\infty$ | Hiểu được nhờ L07-2-13: tổng thứ nhất để đi tới đáy, tổng thứ hai để nhiễu tắt. $h$ chỉ có nghĩa qua ngoặc ở L07-2-04. |
| L07-2-13 | $\Delta w_k=\alpha_k[(1)+\xi_k]$, $(1)=8\cdot\tfrac74(w_{\mathrm{MC}}-w)$ | (1) là hướng trung bình chỉ về đáy, mạnh theo khoảng cách; (2) là nhiễu có trung bình 0; $8=6+2$. Hình vẽ đúng điều này. Bước $z_\mu-\Sigma_\mu w=\Sigma_\mu(w_{\mathrm{MC}}-w)$ không ghi ra. |
| L07-2-14 | $\overline{\mathrm{VE}}(w_k)=(1)+(2)$ | (1) do đặc trưng, bằng 6,46; (2) do ước lượng, bằng 30,77 tại $w=-5$. Tách được vì gradient bằng 0 ở đáy. Đọc được. |
| L07-2-15 | $w=-\tfrac{144}{85}$ | Công thức đáy với trọng số đều. Đọc được. |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-2-10: hình quỹ đạo $w$, câu hệ quả của $\alpha$ cố định | **Hình: làm tốt hơn đề xuất. Câu: một phần.** | 90 cập nhật trên 12 lượt, tô vùng hai lượt chạy tay, vẽ đường $w_{\mathrm{MC}}$, chấm cuối lượt ở −5. Hình này đáng giá hơn bảy điểm như đề xuất cũ. Câu dưới hình vẫn chưa nói "nhảy tới lợi tức −10, nên $w=-5$" và "bước học cố định không dừng ở đáy". Câu ấy còn dùng khái niệm của trang sau. |
| L07-2-13: gỡ "giữ $w$ cố định", thêm hình "kéo về" | **Đã làm tốt** | Câu xấp xỉ đúng như đề xuất; hình trục số có hai mũi tên đúng số và "hướng = 0" tại $w_{\mathrm{MC}}$; đồng bộ với L07-3-08. |
| L07-2-11: câu mệnh đề lan, dòng $\kappa$, hình, chi phí | **Phần lớn** | Có cả bốn. Còn: phép tính $\kappa\leftrightarrow\alpha$ đi vòng tròn; chưa nói chọn $\kappa$ thế nào; chưa cảnh báo phần sửa vượt 1; tên "mệnh đề lan" lệch tên ở L07-2-03; nhãn "1" của cột Nóng đè lên đường $\kappa$. |
| L07-2-12: định nghĩa $h$, về trần ký hiệu | **Một phần** | "Hầu chắc chắn" đã thành "với xác suất 1". $h$ có nguồn nhờ ngoặc ở L07-2-04 nhưng chưa có tên bằng chữ. Trang vẫn 5 ký hiệu nội dòng. |
| L07-2-04: ngoặc $h(\mathrm M)$ | **Đã làm** | Ngoặc chỉ ghi ký hiệu, chưa ghi nghĩa ("lượt bắt đầu ở Mát"). |
| L07-2-03 / L07-2-08: nguồn của $\tfrac14$, $\tfrac74$; nhãn "tổng" | **Một phần** | L07-2-08 có dòng $G_0$; L07-2-03 gọi được tên "bước học nhân sai số". $\tfrac74$ ở L07-2-03 vẫn chưa có nguồn. Nhãn "tổng: −24/17" chưa đổi, và giờ mâu thuẫn với −192/17 ở L07-2-13. |
| L07-2-14: vẽ phương sai, "8 bước", câu Lunar Lander | **Làm tốt hơn đề xuất** | Biểu đồ tần suất 20 000 lượt cộng bốn chấm chạy tay, vạch $v_\pi(\text{Mát})$, câu "chờ trung bình 8 bước". Câu Lunar Lander bị bỏ: hết câu cụt, nhưng khái niệm sai số giá trị mất liên hệ thực tế. |
| L07-2-06: nêu hệ quả, liên hệ thực tế | **Chưa làm** | Câu cuối và hình giữ nguyên. |
| L07-2-07: dòng $z_\mu$ đầy đủ, kết quả 6,46, câu "đóng góp" | **Chưa làm** | |
| L07-2-02: Lunar Lander là đặc trưng chỉ thị | **Chưa làm** | |
| L07-2-09: chú thích dòng 2.1, câu "trường hợp riêng" | **Một nửa** | "▷ bỏ lượt chưa kết thúc" đã rõ nghĩa. Câu cuối vẫn là cụm có nhãn "Trường hợp riêng:", mà nhãn này không có trong danh sách được phép. |
| L07-2-15 / L07-2-16: lý do lần ghé đầu, bớt ký hiệu bài tập | **Bài tập đã làm; câu hỏi không cần sửa** | Bài tập còn 3 ký hiệu. Câu hỏi chỉ nêu dữ kiện, còn bài tập (a) hỏi lý do. Cách chia này hợp lý, nên tôi rút lại điểm trừ của lần trước. |

Bản sửa xử lý tốt ba chỗ lớn: câu trái listing ở L07-2-13, chi phí, và trực quan hóa quỹ đạo cùng phương sai. Những gì còn lại tập trung ở L07-2-08 → L07-2-11: một nhãn lệch nghĩa, một câu thiếu lý do, và một quy tắc chọn bước học đi vòng tròn.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán (mạch 2 → 3) | Điều khiển (mạch 4 → 5) |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07: xe đua, chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt ✓ | L07-4-02 ✓ |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, L07-4-03 ✓ |
| 4. Tính chất | L07-2-01 … L07-2-07 ✓ | L07-4-04 ✓ |
| 5. Ý tưởng, một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần, ngay sau listing | L07-2-10, 8 lượt bấm ✓ | L07-4-07 ✓ |
| 8. Cài đặt, không mã | L07-2-11 ✓ | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-12 … 14: điểm tới ✓, điều kiện ✓, phương sai ✓, chi phí ✓ (L07-2-11). Chữ "không chệch" chưa được nói thẳng. | L07-4-09 ✓ |
| 10. Cải tiến, bài tập | Câu hỏi L07-2-15, bài tập L07-2-16. TD(0) ở mạch 3: giới hạn "8 bước" (L07-3-01), dòng đổi tô (L07-3-04), chạy tay cùng lượt (L07-3-05), $\mathbf Aw=\mathbf c$ (L07-3-06), tỉ số 1,3 % (L07-3-11) ✓ | Q-learning ở mạch 5; phản ví dụ L07-5-05/06; bộ ba L07-5-07; lời giải bài tổng hợp L07-5-11 ✓ |

Các giả thiết ở mạch 3–5 đúng như yêu cầu: học theo chính sách, với $\mu$ của chính sách đang đánh giá; hướng TD không là gradient; cận chỉ cho nhiệm vụ tiếp diễn; Q-learning không có bảo đảm chung.

**Các chỗ lệch trong mạch 2, tính vào Mạch dẫn dắt:**
1. **L07-2-10 dùng khái niệm của L07-2-11.** "$1/4\cdot2^2=1$" là "phần sai số được sửa", khái niệm của bước 8, được dùng ở bước 7 mà chưa gọi tên.
2. **L07-2-10 / L07-2-14 → L07-2-12 thiếu câu nối.** Hình cho thấy bước học cố định không dừng ở đáy, nhưng không trang nào nói "vì thế cần $\alpha_k$ giảm".
3. **L07-2-11 đảo chiều quy tắc.** $\kappa$ được tính từ $\alpha$ rồi suy ngược lại $\alpha$, nên trang cài đặt không cho một điểm lưu ý dùng được.
4. **L07-2-03 vẫn dùng số của bước 5** ($\tfrac74$). Lỗi đã nhẹ vì mạch 1 đã báo trước ở L07-1-08, nhưng nguồn của số vẫn ở sau.

---

## Kiểm các yêu cầu chung

**Trang tiêu đề (L07-2-00).** Năm cụm, đều là kiến thức thu được ✓.

**Khung khái niệm**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Hàm tuyến tính | L07-2-01 ✓ | $d=1$ ✓ | $2+w$ ✓ | $\nabla=x$ ✓ | có ở mạch 1 (L07-1-09) |
| Chỉ thị, gộp trạng thái | L07-2-02 ✓ | hình ✓ | $\max(0;wx)$ ✓ | "trường hợp riêng" ✓ | ✗ |
| Khái quát hóa | L07-2-03 ✓ | ✓ | khung chỉ thị ✓ | ✓ | ✗ |
| $\mu$ | L07-2-04 ✓ | ✓ | cân đều (L07-2-06) ✓ | ✓ | ✗ |
| $\overline{\mathrm{VE}}$ | L07-2-05 ✓ | 7,60 ✓ | L07-2-06 ✓ | L07-2-07 ✓ | ✗ (câu Lunar Lander đã bị bỏ) |

**"Trường hợp riêng".** Có ở L07-2-02 ✓. Ở L07-2-09 chữ này được dùng như một nhãn có dấu hai chấm, nằm ngoài danh sách nhãn, và đi kèm một cụm cụt.

**Tên ở lần dùng đầu.**
- $h$ (L07-2-04, L07-2-12): có ký hiệu, chưa có nghĩa bằng chữ.
- "Robbins–Monro": chưa gắn vào hai điều kiện ở L07-2-12.
- "Mệnh đề lan" (L07-2-11) lệch tên với "khái quát hóa" (L07-2-03).

**Văn phong.** Nit: tiêu đề L07-2-04 "Phân bố ghé theo lượt (on-policy distribution)" nên là "theo chính sách", để khớp với "học theo chính sách" ở mạch 3.

**Mật độ.**
- L07-2-12 có 5 ký hiệu nội dòng ($\mathcal S$, $\pi$, $h$, $\Sigma_\mu$, $w_k\to w_{\mathrm{MC}}$), trần là 4.
- L07-2-07 có ba ký hiệu mới cùng lúc ($z_\mu$, $\Sigma_\mu$, $w_{\mathrm{MC}}$); nit.
- L07-2-13 khoảng 38 âm tiết và L07-2-11 khoảng 35, đều sát trần 40.
- Cả bài đúng **72 trang**: 10 + 17 + 13 + 12 + 12 + 8. Mọi đề xuất dưới đây sửa tại chỗ.

**Mã nội bộ, huy hiệu:** không có ✓. **Ranh giới với Bài 05–06:** chỉ nhắc lại ✓.

---

## Đề xuất theo trang (ưu tiên các chỗ "không rút ra được")

**L07-2-10: câu dưới hình nói đủ cơ chế và hệ quả.**
- Thay câu ở lượt bấm 8 bằng: "Ở Nóng, bước học nhân $2^2$ bằng 1: dự đoán nhảy đúng tới lợi tức −10, nên mọi lượt kết thúc ở $w=-5$. Bước học cố định không dừng ở đáy."
- Trang được thêm khoảng 25 âm tiết, vẫn dưới trần. Câu này lấp chỗ tham chiếu tới trang sau, và cho sẵn lý do để L07-2-12 đòi $\alpha_k$ giảm.
- Trong hình, đổi nhãn "cuối lượt: −5" thành "cuối lượt: −10/2 = −5".

**L07-2-08 và L07-2-13: một đại lượng, một tên gọi.**
- L07-2-08: đổi nhãn hộp kết quả "tổng: −24/17" thành "trung bình mỗi bước ở w = 0: −24/17 (= z_μ)".
- L07-2-13: thêm nhãn phụ dưới mũi tên tại $w=0$: "= 8 · (−24/17): cả lượt".
- Trong công thức thứ hai của L07-2-13, viết $\bigl(\sum_s\eta(s)\bigr)(z_\mu-\Sigma_\mu w)=8\,\Sigma_\mu(w_{\mathrm{MC}}-w)$ để hiện bước $z_\mu=\Sigma_\mu w_{\mathrm{MC}}$. Trang vẫn hai công thức hiển thị.

**L07-2-11: đổi chiều quy tắc thành "chọn $\kappa$ trước, suy ra $\alpha$".**
- Bullet 2: "Mệnh đề khái quát hóa áp cho chính $s$: một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ sai số ở đó; vượt 1 thì sai số đổi dấu."
- Bullet 3: "Chọn trước $\kappa$, phần sửa trung bình mỗi bước; $\kappa=1/\tau$ nghĩa là sửa xong sau khoảng $\tau$ lần ghé."
- Hai dòng hiển thị:
  - $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2$; xe đua: $\mathbb E_\mu\lVert x\rVert^2=\tfrac74$.
  - $\kappa=\tfrac1{10}\Rightarrow\alpha=\tfrac2{35}$, Nóng sửa $\tfrac8{35}<1$; còn $\alpha=\tfrac14$ cho $\kappa=\tfrac7{16}$, Nóng sửa đúng 1 (như lượt chạy tay).
- Hình: giữ hai cột. Dời nhãn "1" lên đỉnh cột Nóng cho khỏi đè đường $\kappa$. Thêm vạch đỏ tại mức 1, ghi "trần: sửa hết". Thêm cột mờ thứ ba cho $\alpha=\tfrac2{35}$ (Mát $\tfrac2{35}$, Nóng $\tfrac8{35}$).
- Để giữ trần, rút bullet 1 thành "Mỗi lượt $O(dT)$ phép tính, bộ nhớ $O(T)$."

**L07-2-12: đặt tên Robbins–Monro, $h$ bằng chữ, về trần ký hiệu.**
- "tập trạng thái hữu hạn; thưởng, đặc trưng bị chặn" (bỏ $\mathcal S$).
- "lượt độc lập, cùng $\pi$ và cùng phân bố trạng thái đầu $h$, kết thúc với xác suất 1".
- "bước học hằng trong lượt, giảm theo điều kiện Robbins–Monro:".
- Trang còn 4 ký hiệu nội dòng.

**L07-2-04:** ghi nghĩa dưới ngoặc: "$h(\mathrm M)=1$: lượt bắt đầu ở Mát". Ngoặc nằm trong công thức hiển thị nên không tốn trần.

**L07-2-14: nối với lượt chạy tay và gọi đúng tên độ chệch.**
- Nhãn điểm trên parabol: "w = −5, cuối mọi lượt khi bước học 1/4: 37,23". Phần (2) = 30,77 khi đó đọc thành "không giảm nếu bước học không giảm".
- Câu thứ hai: "Lợi tức không chệch nhưng dàn rộng; chờ trung bình 8 bước:".

**L07-2-03: neo hình vào công thức thay vì lặp lại hình của L07-1-08.**
- Câu: "Bước đầu lượt 1 ở Mát: bước học $\tfrac14$ nhân sai số $\tfrac74-0$ (lợi tức trừ dự đoán); Nóng đổi gấp đôi."
- Trong hình, ghi dưới mỗi thanh thừa số tương ứng:
  - Mát: "7/16 × x(M)ᵀx(M) = 7/16 × 1".
  - Nóng (mức nóng): "7/16 × x(M)ᵀx(N) = 7/16 × 2".
  - Nóng (chỉ thị): "x(M)ᵀx(N) = 0".

**L07-2-06: nêu hệ quả, không nhắc lại định nghĩa.**
- Hình: chia mỗi thanh thành hai đoạn dài theo *đóng góp*. Thanh theo $\mu$: Mát 1,49, Nóng 6,10. Thanh đều: Mát 1,00, Nóng 12,21. Người xem thấy cân đều làm Nóng lấn át.
- Câu cuối: "Cân đều cho Nóng, chỉ 2 trong 8 bước, nửa trọng số: đáy dời về phía Nóng. Cân theo $\mu$ khớp với cách các cập nhật trên lượt tự rơi, không cần mô hình."
- Không nêu số đáy $-\tfrac{144}{85}$ ở đây, để giữ đáp án cho L07-2-15.

**L07-2-07:**
- Dòng $z_\mu$: $\tfrac34\cdot\tfrac{24}{17}\cdot1+\tfrac14\cdot\bigl(-\tfrac{84}{17}\bigr)\cdot2=-\tfrac{24}{17}$.
- Dòng cuối: $\approx7{,}60-1{,}14=6{,}46$.
- Câu dưới: "Tại $w=0$, phần kéo của Nóng thắng phần kéo của Mát, nên đáy ở $w<0$."

**L07-2-02:** trong cột "Chỉ thị trạng thái" thêm nhãn nhỏ "Lunar Lander: 9 216 hệ số" (5 âm tiết, không tính vào trần).

**L07-2-09:** câu cuối viết thành câu đầy đủ, như mạch 3 đã làm ở L07-3-04: "Monte Carlo dạng bảng là trường hợp riêng với đặc trưng chỉ thị."

---

## Điểm trừ

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L07-2-08, L07-2-13 | Liên kết ví dụ–toán; Hiểu trực quan thuật toán | "tổng −24/17" và "−192/17 mỗi lượt" cùng mô tả 6 Mát + 2 Nóng nhưng khác số, không ghi một bên là trung bình mỗi bước | Đổi nhãn thành "trung bình mỗi bước"; thêm "= 8 · (−24/17)" |
| L07-2-11 | Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán | $\kappa$ tính từ $\alpha$ rồi suy lại $\alpha$; không nói chọn $\kappa$ thế nào; không cảnh báo phần sửa vượt 1 | Chọn $\kappa=1/\tau$ trước; ví dụ $\kappa=\tfrac1{10}$; vạch trần 1 trong hình |
| L07-2-10 | Hiểu trực quan thuật toán; Mạch dẫn dắt | "$1/4\cdot2^2=1$" dùng khái niệm của trang sau; không nói vì sao ra −5 | Câu "nhảy đúng tới lợi tức −10 … không dừng ở đáy" |
| L07-2-10, L07-2-14 → L07-2-12 | Mạch dẫn dắt; Cân bằng trực giác–chứng minh | Không câu nào nối "bước học cố định không dừng" với điều kiện Robbins–Monro; $w=-5$ ở L07-2-14 không được gọi là $w$ cuối mọi lượt | Câu ở L07-2-10; nhãn điểm ở L07-2-14 |
| L07-2-06 | Ý đồ của mạch; Trực quan hóa | Lý do chọn $\mu$ chỉ nhắc lại định nghĩa; hình không cho thấy đóng góp; chưa có liên hệ thực tế | Thanh chia theo đóng góp; câu hệ quả |
| L07-2-07 | Liên kết ví dụ–toán | $\tfrac{18}{17}$, $\tfrac{42}{17}$ không có đường tính; 6,46 chỉ có trong hình | Viết đủ dòng $z_\mu$ và kết quả |
| L07-2-12 | Ý đồ của mạch (tên ở lần dùng đầu); mật độ | $h$ chưa có nghĩa bằng chữ; Robbins–Monro không được gọi tên; 5 ký hiệu nội dòng | Viết giả thiết bằng chữ; nhãn "Robbins–Monro" |
| L07-2-03 | Liên kết ví dụ–toán; Mạch dẫn dắt | $\tfrac74$ chưa có nguồn; hình lặp L07-1-08, chưa nối với các thừa số của mệnh đề | Gọi tên "lợi tức trừ dự đoán"; ghi thừa số dưới thanh |
| L07-2-02, L07-2-05/14 | Ý đồ của mạch (khung khái niệm) | Thiếu liên hệ thực tế cho chỉ thị và gộp, khái quát hóa, $\overline{\mathrm{VE}}$ | Nhãn Lunar Lander trong hình |
| L07-2-09 | Ý đồ của mạch (văn phong) | "Trường hợp riêng:" dùng như nhãn ngoài danh sách, kèm cụm cụt | Viết thành câu đầy đủ |

---

## Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ".** Danh sách nhãn được phép không có nhãn này, nên các phi ví dụ ở L07-2-01, L07-2-02 và L07-2-06 đứng không nhãn, và sinh viên khó nhận ra vai trò của chúng trong khung định nghĩa → ví dụ → phi ví dụ. Thầy muốn thêm "Phi ví dụ:" vào danh sách nhãn không? Điểm không bị trừ vì việc này.
2. **Hình lặp giữa L07-1-08 và L07-2-03.** Muốn bỏ hẳn chỗ lặp thì phải gộp câu hỏi của mạch 1 vào mạch 2, tức đổi khung mở đầu. Đề xuất ở trên giữ hình và chỉ thêm thừa số. Thầy muốn giữ cách lặp có chủ ý này không?
3. **Trần 72 trang.** Mọi đề xuất trên sửa tại chỗ. Nếu thầy muốn hình bước học ở L07-2-11 có chỗ rộng hơn, cách hợp luật là gộp L07-2-05 vào L07-2-06: giữ định nghĩa và dòng so sánh 7,60 / 13,20, bỏ dòng $\overline{\mathrm{VE}}(0)$ riêng.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được trọn từ trang; còn lý do chọn $\mu$ ở L07-2-06 yếu, thiếu liên hệ thực tế cho khung khái niệm, và $h$, Robbins–Monro chưa có tên bằng chữ ở L07-2-12. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước, quỹ đạo $w$ và hình "kéo về" khớp listing và chạy tay; còn ba chỗ không rút ra được: −24/17 và −192/17 (L07-2-08), vì sao ra −5 (L07-2-10), quy tắc $\kappa$ đi vòng tròn (L07-2-11). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đủ mười bước, đã có chi phí; còn L07-2-10 dùng khái niệm của trang sau, thiếu câu nối từ bước học cố định sang Robbins–Monro, và L07-2-11 đảo chiều quy tắc. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: đã vẽ quỹ đạo $w$, phần sai số được sửa, hướng kéo và phân bố lợi tức; còn hình L07-2-06 không thể hiện đóng góp và hình L07-2-11 có nhãn đè, chưa có vạch trần. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: hầu hết công thức có dòng thay số và số hạng có nghĩa; còn nhãn −24/17 lệch nghĩa với L07-2-13, $z_\mu$ thiếu đường tính, và $\tfrac74$ ở L07-2-03 thiếu nguồn. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: nghiệm cực tiểu, phân tách sai số và hội tụ đều có dòng lý do kèm hình trên ví dụ; còn điều kiện Robbins–Monro chưa được nối bằng lời với quỹ đạo bước học cố định, và quy tắc chọn bước học không có lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng 2.3 gắn với gradient bình phương sai số, với $\mu$ và với lợi tức không chệch; còn cách chọn $\alpha_k$ ở L07-2-11 chưa sinh ra từ mệnh đề khái quát hóa theo chiều dùng được. |
