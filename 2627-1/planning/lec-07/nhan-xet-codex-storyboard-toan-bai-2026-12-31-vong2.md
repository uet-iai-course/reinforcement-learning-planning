# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 71 trang (L07-2-16, L07-3-12, L07-4-11, L07-5-10, L07-5-11, L07-1-10, L07-6-04, L07-1-03, L07-1-07, L07-1-08, L07-2-01, L07-2-03, L07-4-02, L07-4-04, L07-2-04, L07-2-07, L07-2-08, L07-2-11, L07-3-02, L07-3-05, L07-4-05, L07-4-08, L07-5-01, L07-5-03, L07-2-12, L07-2-15, L07-3-06, L07-4-09, L07-5-04, L07-5-05, L07-2-05, L07-2-06, L07-2-10, L07-4-07, L07-3-11, L07-3-10, L07-5-08, L07-5-09, L07-3-08, L07-1-05, L07-1-06, L07-4-01, L07-1-09, L07-4-03, L07-3-01, L07-3-03, L07-2-09, L07-3-04, L07-4-06, L07-5-02, L07-2-14, L07-4-10, L07-2-02, L07-6-02, L07-2-13, L07-3-09, L07-5-06, L07-3-07, L07-5-07, L07-1-02, L04-4-01, L04-4-03, L07-6-01, L07-1-01, L07-1-04, L07-2-00, L07-3-00, L07-4-00, L07-5-00, L07-6-00, L07-6-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 07, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-4-11). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét storyboard Bài 07 — Xấp xỉ hàm, bản sau chỉnh sửa

## Kể lại như sinh viên

*Phần này chỉ dựa trên nội dung được ghi ở mục “Mặt trang” và hình dự kiến của từng trang trong `storyboard-cac-mach.md`. Tôi chưa dùng ghi chú bài giảng hoặc lời giải thích dành cho người dựng trang để bổ sung vào lời kể.*

### 1. Ý đồ của cả bài

Các phương pháp ở Bài 05–06 phải lưu riêng giá trị của từng trạng thái hoặc từng cặp trạng thái–hành động. Khi có quá nhiều trạng thái, phần lớn các ô không được học, nên em cần một cách dùng kinh nghiệm ở trạng thái này để dự đoán ở trạng thái khác.

Bài này thay bảng bằng hàm có tham số, tìm cách học hàm đó để đánh giá một chính sách rồi để lựa chọn hành động. Cuối bài, em cần hiểu vì sao việc dùng chung tham số vừa giúp khái quát hóa, vừa giới hạn độ chính xác và có thể làm thuật toán mất ổn định.

### 2. Các phương pháp và thuật toán

#### 2.1. Bảng tra và hàm giá trị tuyến tính

`L07-1-02`–`L07-1-08`, `L07-2-01`–`L07-2-03`.

**Ý tưởng.** Thay vì học riêng từng ô, em mô tả trạng thái bằng những đặc trưng đã chọn trước và học các hệ số dùng chung.

Em hiểu cách làm như sau.

1. Chọn những đặc điểm của trạng thái mà em muốn dùng để dự đoán.
2. Gán cho mỗi đặc điểm một hệ số có thể học.
3. Nhân từng đặc điểm với hệ số tương ứng rồi cộng lại để được dự đoán.
4. Khi có dữ liệu mới, sửa các hệ số. Những trạng thái dùng chung các hệ số ấy có thể đổi dự đoán theo.

Trên xe đua, mức nóng ở Nóng gấp đôi mức nóng ở Mát. Bởi vậy, khi sửa tham số ở Mát, dự đoán ở Nóng cũng dịch chuyển, thậm chí dịch chuyển nhiều hơn.

Cách này giúp học được ở những nơi chưa trực tiếp có mẫu. Nhưng việc sửa một dự đoán theo hướng tốt hơn có thể làm dự đoán khác sai hơn. Hai giá trị thật của xe đua trái dấu, trong khi hai dự đoán bị buộc cùng dấu.

Hình ba cột ở `L07-2-02` cho em thấy ba cách lưu thông tin khác nhau.

- Mức nóng buộc hai dự đoán có một tỉ lệ cố định.
- Chỉ thị từng trạng thái cho phép hai dự đoán độc lập như bảng tra.
- Gộp hai trạng thái vào một nhóm buộc chúng có cùng dự đoán.

Điều kiện tổng quát để một cách gộp trạng thái hợp lệ, đặc biệt việc mỗi trạng thái phải thuộc đúng một nhóm, **không rút ra được từ trang chiếu** `L07-2-02`.

#### 2.2. Monte Carlo gradient

`L07-2-04`–`L07-2-16`.

**Ý tưởng.** Dùng lợi tức thực tế của mỗi lần ghé làm mục tiêu để sửa các hệ số của hàm dự đoán.

Em sẽ làm như sau.

1. Khởi tạo các hệ số bằng không.
2. Cho xe chạy theo chính sách đang đánh giá đến khi lượt kết thúc.
3. Đi ngược từ cuối lượt để tính lợi tức của từng thời điểm.
4. Trở lại đầu lượt, duyệt theo chiều thời gian.
5. Ở mỗi lần ghé, tính dự đoán bằng các hệ số mới nhất.
6. So sánh lợi tức với dự đoán rồi sửa hệ số theo mức độ ảnh hưởng của từng đặc trưng.
7. Lặp lại trên các lượt tiếp theo.

Phương pháp này giải quyết được hai khó khăn. Em chưa biết giá trị thật nên dùng lợi tức. Em cũng chưa biết tần suất ghé dài hạn, nhưng nếu cập nhật ở mọi lần ghé thì trạng thái xuất hiện nhiều sẽ tự đóng góp nhiều lần.

Khác với Monte Carlo dạng bảng, một lần sửa có thể làm nhiều dự đoán cùng thay đổi.

Em thấy thuật toán có thể tiến tới mức sai số thấp nhất mà cách chọn đặc trưng cho phép. Nó vẫn phải chờ hết lượt và chịu nhiễu từ toàn bộ phần còn lại của lượt.

Có hai điều em chưa tự giải thích trọn vẹn được.

- Vì sao hướng cập nhật lấy từ lợi tức đúng là hướng giảm trung bình của thước đo sai số vừa định nghĩa, **không rút ra được từ trang chiếu** `L07-2-07`, `L07-2-08`.
- Vì sao ở xe đua, nếu chỉ cập nhật lần ghé đầu tiên thì hai trạng thái được cân đều, **không rút ra được từ trang chiếu** `L07-2-15` nếu chưa quay lại phân tích sơ đồ chuyển. `L07-2-16` giao chính việc đó làm bài tập.

#### 2.3. TD(0) bán gradient

`L07-3-01`–`L07-3-12`.

**Ý tưởng.** Sau mỗi chuyển, dùng phần thưởng vừa nhận và dự đoán ở trạng thái kế để tạo ngay mục tiêu cập nhật.

Em thực hiện theo trình tự sau.

1. Bắt đầu một lượt với chính sách cần đánh giá.
2. Chọn hành động theo chính sách ấy, quan sát phần thưởng và trạng thái kế.
3. Nếu lượt kết thúc thật, lấy phần thưởng làm mục tiêu.
4. Nếu chưa kết thúc, cộng thêm phần giá trị tương lai do hàm hiện tại dự đoán, có chiết khấu.
5. Giữ mục tiêu vừa tính cố định trong lúc sửa dự đoán ở trạng thái hiện tại.
6. Dùng lại thủ tục sửa hệ số của Monte Carlo gradient.
7. Sang chuyển tiếp theo với hệ số mới.

Ở lượt đầu, em có thể cập nhật ngay sau chuyển thứ nhất thay vì đợi đủ bốn chuyển.

Điểm mới là mục tiêu cũng phụ thuộc vào các hệ số đang học. Hình hai nhánh tại `L07-3-03` cho thấy thuật toán chặn đường lấy đạo hàm qua mục tiêu. Vì vậy mới gọi là bán gradient.

TD có thể giảm thời gian chờ và lượng dữ liệu phải giữ, nhưng dự đoán kế tiếp có thể sai. Điểm mà cập nhật trung bình bằng không có thể khác điểm có sai số giá trị nhỏ nhất.

Em vẫn gặp hai chỗ khó.

- Hướng giảm đầy đủ trong hình đang làm giảm chính xác đại lượng nào, **không rút ra được từ trang chiếu** `L07-3-03`.
- Tại sao bước cuối đưa cả hai phương pháp về cùng một số mà về lâu dài chúng lại có hai điểm tới khác nhau, em có thể suy luận bằng cách ghép `L07-3-05`, `L07-3-06`, `L07-3-08`, nhưng câu phân biệt hai tình huống này chưa được nói thẳng.

#### 2.4. TD bình phương tối thiểu

`L07-3-10`.

**Ý tưởng em đọc được.** Có thể dùng dữ liệu đã thu thập để ước lượng hai thành phần của hệ phương trình xác định điểm cố định TD.

Em đoán rằng cách này cho phép tìm trực tiếp nghiệm từ dữ liệu. Tuy nhiên, cách thu các đóng góp của từng chuyển, lấy trung bình và giải hệ **không rút ra được từ trang chiếu** `L07-3-10`.

Đây mới là một liên hệ ứng dụng ngắn. Em chưa thể kể lại nó như một thuật toán độc lập.

#### 2.5. Sarsa bán gradient

`L07-4-01`–`L07-4-11`.

**Ý tưởng.** Học riêng giá trị của từng hành động bằng các hệ số dùng chung giữa các trạng thái, rồi dùng hành động thực sự được chọn tiếp theo để lập mục tiêu.

Em hiểu vì sao cần đổi bài toán. Chỉ biết một trạng thái tốt đến mức nào chưa đủ để so sánh hai hành động nếu em không biết mô hình chuyển. Nếu có dự đoán riêng cho chậm và nhanh thì em có thể so sánh trực tiếp.

Em sẽ làm như sau.

1. Dành một khối hệ số cho mỗi hành động.
2. Chọn hành động đầu tiên bằng chính sách còn thăm dò.
3. Thực hiện hành động, nhận phần thưởng và quan sát trạng thái kế.
4. Nếu chưa kết thúc, chọn trước hành động tiếp theo bằng chính sách đang dùng.
5. Dùng giá trị của hành động vừa chọn để lập mục tiêu.
6. Sửa khối hệ số của hành động vừa thực hiện.
7. Thực hiện đúng hành động đã chọn trước đó, kể cả khi việc sửa hệ số vừa rồi làm thứ tự hai hành động thay đổi.

Hình `L07-4-05` giúp em thấy một cập nhật ở ô Mát–nhanh làm cả ô Nóng–nhanh thay đổi. Hai ô chậm được giữ nguyên.

Khác TD dự đoán, em đang đánh giá các cặp và dùng kết quả để lựa chọn hành động. Khác Sarsa dạng bảng, em chỉ có hai hệ số cho bốn cặp trên xe đua.

Cách biểu diễn đó có giới hạn. Nếu nhanh thắng ở Mát thì cũng thắng ở Nóng. Chính sách tối ưu lại cần nhanh ở Mát và chậm ở Nóng, nên học lâu hơn cũng không giải quyết được giới hạn này.

Em hiểu cách **kiểm tra** một điểm dừng. Giả sử một chính sách tham lam, xét hành vi thăm dò quanh chính sách ấy, rồi xem nghiệm thu được có cho lại chính sách ban đầu hay không.

Nhưng cách **tìm** nghiệm từ phân bố các cặp, và vì sao được phép dùng kết quả TD của mạch trước, **không rút ra được từ trang chiếu** `L07-4-09`.

#### 2.6. Q-learning bán gradient

`L07-5-01`–`L07-5-04`.

**Ý tưởng.** Vẫn cho tác tử thăm dò khi thu dữ liệu, nhưng lập mục tiêu bằng hành động có giá trị dự đoán lớn nhất ở trạng thái kế.

Em thực hiện như sau.

1. Chọn một hành động bằng chính sách hành vi.
2. Thực hiện hành động và quan sát kết quả.
3. Nếu chưa kết thúc, so sánh tất cả các hành động ở trạng thái kế.
4. Dùng giá trị lớn nhất để lập mục tiêu.
5. Sửa hệ số của cặp vừa gặp.
6. Sau khi cập nhật mới chọn hành động thực hiện tiếp theo.

Điểm khác Sarsa nhìn thấy rất rõ trên hình `L07-5-01`. Tại Nóng, Sarsa dùng giá trị của hành động nhanh đã được chọn. Q-learning dùng giá trị của hành động chậm vì lúc đó nó lớn hơn.

Nhờ vậy Q-learning có thể hướng đến chính sách tham lam trong khi dữ liệu vẫn chứa hành động thăm dò.

Sau hai lượt, hai phương pháp chọn cùng một chính sách tham lam nhưng các tham số khác nhau. Q-learning bán gradient không có bảo đảm hội tụ tổng quát.

Số ở câu mở đầu `L07-5-01` từ đâu đến, và vì sao đổi quy tắc chọn hành động kế tiếp lại cho hai nghiệm ở `L07-5-04`, **không rút ra được từ trang chiếu**.

#### 2.7. Phản ví dụ phân kỳ và bộ ba bất ổn

`L07-5-05`–`L07-5-11`.

**Ý tưởng.** Một dự đoán có thể liên tục đuổi theo một mục tiêu đang bị chính lần cập nhật ấy đẩy ra xa hơn.

Em hiểu phản ví dụ như sau.

1. Hai trạng thái dùng chung một tham số, trong đó dự đoán thứ hai gấp đôi dự đoán thứ nhất.
2. Thuật toán chỉ sửa dự đoán ở trạng thái đầu.
3. Mục tiêu của nó lấy từ dự đoán ở trạng thái thứ hai.
4. Khi tham số tăng, mục tiêu ấy tăng nhanh hơn dự đoán đang được sửa.
5. Không có cập nhật ở trạng thái thứ hai để sửa lại sai số.
6. Lặp lại quá trình có thể làm độ lớn tham số tăng mãi.

Ba yếu tố cùng xuất hiện là dùng chung tham số, dùng ước lượng để tạo mục tiêu và học với phân bố cập nhật khác chính sách đích.

Em thấy rằng khi thêm chuyển ra khỏi trạng thái thứ hai, xuất hiện một lực kéo tham số về không.

Tuy nhiên, vì sao dữ liệu khác chính sách lại bỏ chuyển ra khỏi trạng thái thứ hai, **không rút ra được từ trang chiếu** `L07-5-05`–`L07-5-07`. Trang cho em biết chuyển ấy bị bỏ, chưa cho em thấy cơ chế dẫn đến việc bỏ nó.

Em cũng chưa biết có thể dùng sự tồn tại của một điểm dừng để kết luận thuật toán chắc chắn không phân kỳ hay không. `L07-5-04` và `L07-5-09` khiến em phải tự phân biệt hai phát biểu này.

---

### 3. Các công thức chính nói gì?

#### 3.1. Từ cập nhật một ô đến cập nhật tham số

**`L07-1-02` — Quy tắc dạng bảng**

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

- \(V(s)\) là dự đoán trước khi sửa.
- \(Y\) là giá trị dùng làm mục tiêu.
- Hiệu trong ngoặc cho biết dự đoán đang thiếu hay thừa bao nhiêu.
- \(\alpha\) quyết định lấy bao nhiêu phần của sai số để sửa ô.

Monte Carlo dùng lợi tức. TD dùng thưởng vừa nhận cộng với giá trị tương lai đã chiết khấu.

**`L07-2-01` — Hàm giá trị tuyến tính**

\[
\hat v(s,w)=w^\top x(s)=\sum_iw_ix_i(s).
\]

Mỗi \(x_i(s)\) mô tả một đặc điểm cố định của trạng thái. Mỗi \(w_i\) cho biết đặc điểm đó đóng góp bao nhiêu vào dự đoán. Cộng các đóng góp lại được giá trị ước lượng.

Trên xe đua, Nóng có mức nóng bằng 2 nên dự đoán bằng \(2w\).

Đạo hàm theo hệ số bằng đặc trưng tương ứng. Đặc trưng có độ lớn càng lớn thì dự đoán càng nhạy với thay đổi của hệ số ấy.

**`L07-2-03` — Lượng thay đổi ở trạng thái khác**

\[
\Delta\hat v(s')=\alpha e\,x(s)^\top x(s').
\]

Bước học và sai số quyết định mức sửa. Tích vô hướng cho biết việc sửa ở trạng thái đang ghé ảnh hưởng tới trạng thái kia như thế nào.

Trên xe đua, sửa tham số thêm \(7/16\) ở Mát làm dự đoán ở Nóng tăng \(7/8\). Nếu dùng chỉ thị riêng thì Nóng không đổi.

Hình còn cho em thấy khái quát hóa có thể làm tăng sai số ở trạng thái khác.

#### 3.2. Từ tần suất ghé đến thước đo sai số

**`L07-2-04` — Phân bố ghé theo lượt**

\[
\eta=h+P_\pi^\top\eta,\qquad
\mu(s)=\frac{\eta(s)}{\sum_{s'}\eta(s')}.
\]

Em đếm số lần trung bình xe ở mỗi trạng thái. Một lần có thể đến từ lúc bắt đầu lượt hoặc từ một trạng thái trước đó.

Chuẩn hóa các số lần ghé thành tỉ lệ cho biết nếu lấy một bước trong rất nhiều lượt thì bước ấy thường rơi vào đâu.

Hình tám ô cho thấy trung bình có sáu bước ở Mát và hai bước ở Nóng. Vì thế hai trọng số là \(3/4\) và \(1/4\).

Cách từ các xác suất trên cạnh lập ra hai phương trình cụ thể để thu được 6 và 2 **không rút ra được trực tiếp từ trang chiếu** `L07-2-04`. Em phải tự khai triển phương trình ma trận.

**`L07-2-05`, `L07-2-06` — Sai số giá trị**

\[
\overline{\mathrm{VE}}(w)
=\sum_s\mu(s)[v_\pi(s)-\hat v(s,w)]^2.
\]

Ở mỗi trạng thái, em lấy chênh lệch giữa giá trị thật và dự đoán, bình phương để các sai số trái dấu không triệt tiêu nhau, rồi cân theo tỉ lệ ghé.

Tại tham số bằng không, cùng hai sai số cho kết quả khoảng \(7{,}60\) khi cân theo lần ghé và \(13{,}20\) khi cân đều.

Em hiểu cần chọn rõ cách cân trước khi hỏi tham số nào tốt nhất.

**`L07-2-07` — Nghiệm cực tiểu**

\[
\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top,\qquad
z_\mu=\sum_s\mu(s)v_\pi(s)x(s),
\qquad w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu.
\]

Trên xe đua, đại lượng thứ nhất cộng các bình phương mức nóng có trọng số. Đại lượng thứ hai cộng các tích giữa giá trị thật và mức nóng, cũng có trọng số.

Đóng góp âm của Nóng lớn hơn đóng góp dương của Mát, nên nghiệm nằm phía âm. Nghiệm khoảng \(-0{,}807\), tại đó sai số khoảng \(6{,}46\).

Vì sao nghiệm của hệ này chính là đáy của hàm sai số, **không rút ra được từ trang chiếu** `L07-2-07`. Em thấy đáy trên hình và kết quả tính, chưa thấy phép nối hai điều ấy.

#### 3.3. Monte Carlo gradient và hội tụ

**`L07-2-08`–`L07-2-10` — Cập nhật**

\[
w\leftarrow w+\alpha[G_t-\hat v(S_t,w)]x(S_t).
\]

Lợi tức là mục tiêu, dự đoán là giá trị hiện tại, hiệu của chúng là sai số. Đặc trưng cho biết cần sửa từng hệ số theo hướng nào và nhiều bao nhiêu.

Lần ghé đầu có lợi tức \(7/4\), dự đoán bằng không, đặc trưng bằng 1 và bước học bằng \(1/4\). Tham số thành \(7/16\). Ở hàng tiếp theo, dự đoán tại Nóng đã thành \(7/8\).

Em nhìn thấy kết quả của lần cập nhật trước đi vào phép tính sau.

**`L07-2-11` — Chọn bước học**

\[
\alpha=\frac{\kappa}{\mathbb E_\mu\|x\|^2}.
\]

Mẫu số đo độ lớn bình phương điển hình của đặc trưng. Đặc trưng lớn hơn thì nên dùng bước học nhỏ hơn.

Ý nghĩa cụ thể của \(\kappa\), tức nó kiểm soát phần nào của sai số được sửa ở một trạng thái điển hình, **không rút ra được từ trang chiếu** `L07-2-11`.

**`L07-2-12`, `L07-2-13` — Điều kiện bước học và hướng trung bình**

\[
\sum_k\alpha_k=\infty,\qquad
\sum_k\alpha_k^2<\infty.
\]

Điều kiện đầu giúp thuật toán có thể đi đủ xa. Điều kiện sau giúp ảnh hưởng tích lũy của nhiễu được kiểm soát.

Trong công thức thay đổi sau một lượt, em thấy hai phần. Một phần kéo tham số về nghiệm tốt nhất, phần còn lại là nhiễu có trung bình bằng không.

Số \(8\) liên hệ với số bước trung bình của lượt và \(7/4\) là đại lượng đã tính từ đặc trưng. Cách ghép hai số này thành hướng trung bình **không rút ra được từ trang chiếu** `L07-2-13` nếu chỉ dựa vào lời giải thích về cực tiểu ở `L07-2-07`.

**`L07-2-14` — Hai phần của sai số**

\[
\overline{\mathrm{VE}}(w_k)
=\overline{\mathrm{VE}}(w_{\mathrm{MC}})
+(w_k-w_{\mathrm{MC}})^\top
\Sigma_\mu(w_k-w_{\mathrm{MC}}).
\]

Phần đầu là sai số nhỏ nhất còn lại do cách chọn đặc trưng. Phần thứ hai đo phần sai thêm vì tham số đang học chưa ở nghiệm tốt nhất.

Trên hình, tại \(w=-5\), sai số là \(37{,}23\). Trong đó chỉ khoảng \(6{,}46\) là mức không thể giảm bằng cách học thêm với cùng đặc trưng.

#### 3.4. TD bán gradient và điểm cố định

**`L07-3-02`, `L07-3-03` — Mục tiêu và hai hướng cập nhật**

\[
Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w),
\qquad
\delta_t=Y_t-\hat v(S_t,w).
\]

Thưởng vừa nhận đóng góp ngay. Dự đoán ở trạng thái kế đóng góp phần tương lai sau chiết khấu. Sai số cho biết dự đoán hiện tại cần sửa bao nhiêu.

Ở chuyển đầu tiên, mục tiêu bằng 2, nên tham số từ không thành \(1/2\).

Đến chuyển Nóng về Mát, sai số bằng \(1/4\). Nếu chỉ xét độ nhạy của dự đoán hiện tại thì hướng cập nhật bằng \(1/2\). Nếu xét thêm tác động của hệ số lên mục tiêu thì hướng giảm còn \(3/8\).

**`L07-3-05` — Vì sao cùng kết thúc ở \(-5\)**

\[
w+\tfrac14(-10-2w)\cdot2=-5.
\]

Thưởng cuối bằng \(-10\), còn dự đoán ở Nóng bằng hai lần tham số. Với bước học đã chọn, toàn bộ ảnh hưởng của tham số cũ bị triệt tiêu.

Em hiểu rằng phép tính cuối không phụ thuộc tham số trước đó.

**`L07-3-06` — Hướng cập nhật trung bình**

\[
\mathbb E[\delta_tx_t]=\mathbf c-\mathbf Aw.
\]

Em hiểu \(\mathbf c\) cộng phần đóng góp từ thưởng và đặc trưng hiện tại. \(\mathbf A\) kết hợp đặc trưng hiện tại với phần chênh lệch giữa đặc trưng hiện tại và đặc trưng kế đã chiết khấu.

Bảng hai hàng cho biết mức đóng góp của Mát và Nóng. Sau khi cộng, em được \(\mathbf A=35/32\), \(\mathbf c=-9/8\). Khi hai phần cân bằng, tham số bằng \(-36/35\).

Em còn phải tự nối các ký hiệu \(x_t,x_{t+1},x,x'\) giữa công thức và bảng. Cách tính ngay trên trang các giá trị kỳ vọng \(3/2,-9/2,5/4,3/4\) **không rút ra được từ trang chiếu** `L07-3-06` nếu không trở lại hình chuyển ở các mạch trước.

**`L07-3-07` — Toán tử Bellman chiếu**

\[
\mathbf Aw=\mathbf c
\quad\Longleftrightarrow\quad
\Phi w=\Pi T_\pi(\Phi w).
\]

Em hiểu \(\Phi w\) là cả tập dự đoán mà các hệ số hiện tại tạo ra. Toán tử Bellman tạo một bộ giá trị mới từ thưởng và giá trị tương lai. Phép chiếu tìm bộ dự đoán tuyến tính gần nhất theo trọng số ghé.

Hình giúp em thấy hai quá trình khác nhau.

- Monte Carlo tìm điểm trên đường dự đoán gần giá trị thật nhất.
- TD tìm điểm mà sau khi biến đổi Bellman rồi chiếu, em quay lại đúng điểm xuất phát.

Tại nghiệm Monte Carlo, đường đi ấy không quay lại. Vì vậy hai nghiệm có thể khác nhau.

**`L07-3-08`, `L07-3-09` — Vì sao TD được kéo về nghiệm**

\[
\mathbf A=\Phi^\top B\Phi,\qquad
B=D(I-\gamma P_\pi).
\]

Ma trận \(D\) chứa trọng số ghé, còn \(P_\pi\) mô tả việc chuyển trạng thái theo chính sách. Em hiểu chúng phải đến từ cùng chính sách thì lập luận về dấu của tổng cột mới thực hiện được.

Hình trục số cho thấy đứng bên trái nghiệm thì hướng trung bình đẩy sang phải, đứng bên phải thì đẩy sang trái.

Bước từ tính chéo trội của ma trận đối xứng đến kết luận về \(\mathbf A\), đặc biệt vai trò của các cột độc lập của \(\Phi\), **không rút ra được từ trang chiếu** `L07-3-09`.

**`L07-3-10`, `L07-3-11` — Cận và kết quả trên xe đua**

Ở nhiệm vụ tiếp diễn với phân bố dừng, cận cho biết sai số tại nghiệm TD có thể lớn hơn cực tiểu trong một giới hạn phụ thuộc vào hệ số chiết khấu.

Trên xe đua, em tính riêng tỉ số giữa hai sai số được \(76/75\). TD cao hơn khoảng \(1{,}3\%\).

Em hiểu đây là kết quả tính trên ví dụ theo lượt. Điều kiện của cận đã được đặt ở một trang riêng.

#### 3.5. Từ trạng thái sang cặp trạng thái–hành động

**`L07-4-01`–`L07-4-04` — Đặc trưng và giá trị cặp**

\[
x(s,a)=e_a\otimes x(s),\qquad
\hat q(s,a,w)=w^\top x(s,a).
\]

Em đọc hình như sau. Hành động chậm đặt mức nóng vào vị trí thứ nhất, hành động nhanh đặt mức nóng vào vị trí thứ hai. Vị trí còn lại bằng không.

Vì vậy, ở Mát hai dự đoán bằng chính hai hệ số. Ở Nóng cả hai cùng được nhân đôi.

\[
\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)
=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Mức nóng dương nên không làm đảo dấu chênh lệch giữa hai hành động. Đó là lý do thứ tự hai hành động giống nhau ở cả hai trạng thái.

Hình đủ để em thực hiện phép ghép khối trên ví dụ. Ý nghĩa riêng của \(e_a\) và ký hiệu \(\otimes\) **không rút ra được từ trang chiếu** `L07-4-02` ở dạng tổng quát.

**`L07-4-05`–`L07-4-08` — Sarsa**

\[
Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w),
\qquad
w\leftarrow w+\alpha[Y_t-\hat q(S_t,A_t,w)]x(S_t,A_t).
\]

Mục tiêu dùng hành động đã chọn ở trạng thái kế. Sai số được tính cho cặp hiện tại. Đặc trưng cặp quyết định khối hệ số nào được sửa.

Chuyển đầu tiên tạo mục tiêu bằng 2 và làm hệ số nhanh thành \(1/2\). Bởi vậy, giá trị Nóng–nhanh thành 1 mặc dù lần cập nhật này diễn ra ở Mát.

Ở Mát, một cập nhật sửa một phần tư sai số. Ở Nóng, cùng bước học ấy sửa toàn bộ sai số của cặp đang cập nhật.

**`L07-4-09`, `L07-4-10` — Điểm dừng Sarsa**

Em hiểu xác suất chọn chậm \(3/4\) vì một nửa thời gian chọn tham lam và một nửa thời gian chọn đều giữa hai hành động.

Em thấy nghiệm \((1{,}019;-0{,}885)\) làm chậm thắng, đúng với giả sử ban đầu. Ngược lại, nghiệm khi giả sử luôn nhanh lại làm chậm thắng.

Phương trình tạo ra các nghiệm này **không rút ra được từ trang chiếu** `L07-4-09`.

**`L07-5-01`–`L07-5-04` — Q-learning**

\[
Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w).
\]

Phần lấy cực đại chọn giá trị dự đoán tốt nhất ở trạng thái kế. Những phần còn lại của cập nhật giữ như Sarsa.

Ở chuyển thứ ba của lượt đầu, hành động chậm có giá trị \(5/4\), nhanh có giá trị 1. Do đó Q-learning có mục tiêu \(21/8\), còn Sarsa có mục tiêu \(5/2\).

Em giải thích được vì sao hệ số nhanh sau cập nhật tương ứng bằng \(33/32\) và 1.

Cách từ việc thay hành động kế trong mục tiêu đến nghiệm \((7/5;-19/36)\) **không rút ra được từ trang chiếu** `L07-5-04`.

#### 3.6. Phân kỳ

`L07-5-05`, `L07-5-06`, `L07-5-10`, `L07-5-11`.

\[
\delta=(2\gamma-1)w,\qquad
w_{\mathrm{mới}}=[1+\alpha(2\gamma-1)]w.
\]

Số 2 xuất phát từ việc trạng thái kế có mức đặc trưng gấp đôi. Chiết khấu quyết định phần dự đoán kế còn lại trong mục tiêu. Trừ dự đoán hiện tại cho biết mục tiêu đang đẩy tham số ra xa hay kéo về.

Khi hệ số chiết khấu lớn hơn một nửa, hệ số nhân tham số lớn hơn 1. Nếu bắt đầu khác không thì độ lớn tham số tăng không giới hạn.

Với các số trên hình, mỗi lần cập nhật nhân tham số với \(9/8\).

Nếu bổ sung chuyển từ trạng thái thứ hai tới kết thúc, phần cập nhật ở đó kéo tham số về không. Trong bài tổng hợp, hai chuyển có tần suất bằng nhau nên em lấy trung bình hai đóng góp. Kết quả là hệ số kỳ vọng bằng \(9/16\).

#### 3.7. Công thức chung của cả bài

`L07-6-01`–`L07-6-04`.

Em có thể nhớ cả bài bằng một quy tắc. Tính mục tiêu, trừ dự đoán hiện tại, dùng sai số đó để sửa hệ số theo đặc trưng.

Bốn thuật toán khác nhau ở cách lập mục tiêu. Hai bài toán khác nhau ở đối tượng được dự đoán.

Điều em cần giữ lại sau cùng là đặc trưng quyết định những gì có thể học được, còn cách thu dữ liệu và lập mục tiêu quyết định có thể tin vào bảo đảm hội tụ nào.

---

## Nhận xét chung sau khi đối chiếu

**Bản sau chỉnh sửa tiến bộ rõ rệt. Nên giữ cấu trúc sáu mạch và thứ tự bốn thuật toán.** Bản này đã có một câu chuyện xuyên suốt mà sinh viên có thể tự kể lại tương đối đầy đủ trên cùng hai lượt xe đua.

Tiến bộ lớn nhất nằm ở ba chỗ.

- Hai bài toán được giới thiệu song song ngay từ đầu.
- Quan hệ giữa đặc trưng, sự lan cập nhật, tần suất ghé và thước đo sai số đã được thể hiện bằng hình.
- Hai lần thay mục tiêu và lần chuyển từ trạng thái sang cặp đã trở thành những thay đổi mà người học quan sát được trên dữ liệu cụ thể.

Khoảng trống lớn nhất còn lại nằm ở **việc giải thích điểm tới của thuật toán**, nhất là khi chuyển từ TD dự đoán sang Sarsa và Q-learning. Sinh viên làm được các phép cập nhật, có thể kiểm tra một nghiệm được cho sẵn, nhưng chưa đủ dữ kiện để giải thích cách tìm nghiệm đó.

Tôi đã kiểm tra độc lập bằng phân số cả 28 hàng cập nhật, các nghiệm điều khiển, các sai số giá trị và phép tính của bài tổng hợp. Các kết quả số được in trên những trang này khớp với dữ liệu và quy tắc cập nhật.

Có đúng **72 mã trang khác nhau, 6 mạch, 120 phút**. Các đề xuất dưới đây đều thực hiện được bằng cách thay nội dung trên trang hiện có, ngoại trừ phương án điều chỉnh bài tập có nêu rõ trang cần giải phóng.

## 1. Mức độ thực hiện các đề xuất lần trước

### 1.1. Những đề xuất đã thực hiện tốt

**Đặt hai bài toán trước ví dụ — `L07-1-04`, `L07-1-06`, `L07-1-07`.**

Đã thực hiện đúng. Sơ đồ hai hàng và bảng hai bài toán bổ sung cho nhau. Sinh viên biết ngay từ đầu vì sao nửa sau bài phải chuyển sang giá trị hành động.

**Đưa hai lượt chung vào mở đầu — `L07-1-07`.**

Đã thực hiện phần quan trọng nhất. Hai dải đường đi và phần thưởng giúp sinh viên nhận ra dữ liệu sẽ được dùng lại. Bảng dự đoán cạnh giá trị thật thể hiện giới hạn biểu diễn tốt hơn cách viết hai vector riêng.

**Đổi thứ tự thước đo, phi ví dụ và cực tiểu — `L07-2-05`–`L07-2-07`.**

Đã thực hiện rất tốt. Phi ví dụ mới chỉ thay trọng số, giữ nguyên dự đoán và cách bình phương sai số. Hai thanh cùng độ dài ở `L07-2-06` có tác dụng giải thích trực tiếp.

**Nối cập nhật mọi lần ghé với phân bố ghé — `L07-2-04`, `L07-2-08`.**

Đã thực hiện tốt. Việc dùng lại thanh tám ô là một trong những sửa đổi có giá trị nhất. Nó nối thước đo lý thuyết với cách lấy mẫu trong thuật toán.

**Phân biệt sửa tham số với sửa ô — `L07-2-03`, `L07-4-05`.**

Đã thực hiện rất tốt. Hai hình cùng diễn đạt một tính chất ở hai cấp độ. Hình đầu cho thấy lan giữa hai trạng thái, hình sau cho thấy lan trong một cột hành động.

**Giải thích kết quả \(-5\) — `L07-2-10`, `L07-3-05`.**

Phép tính ghi đè ở chuyển cuối đã được đưa lên mặt trang. Đây là sửa đổi đúng hướng. Chỉ còn một câu kết chưa chính xác, phân tích ở mục 4.2.

**Bổ sung bảng đóng góp và phép chiếu TD — `L07-3-06`, `L07-3-07`.**

Thực hiện tốt hơn đáng kể. Bảng đã có các thành phần cần dùng để tính \(\mathbf A,\mathbf c\). Hình phép chiếu có cả đường đi của nghiệm Monte Carlo, đường đi của nghiệm TD và ô phóng to. Việc không vẽ dấu vuông góc Euclid là đúng.

**Phân biệt đồng hạng và chính sách không biểu diễn được — `L07-4-04`.**

Đã sửa đầy đủ. Hình ba trường hợp và hàng đối chiếu chính sách tối ưu giúp người học nhận ra giới hạn đến từ cách biểu diễn, ngay cả khi giả sử đã học được tham số tốt.

**Cho thấy lần đầu hai thuật toán điều khiển khác nhau — `L07-5-01`–`L07-5-03`.**

Thực hiện rất tốt. Hình hai nhánh ở `L07-5-01`, hai thứ tự thao tác ở `L07-5-02` và hình tách hệ số chậm ở `L07-5-03` tạo thành một chuỗi giải thích có nguyên nhân và kết quả.

**Sửa giả thiết phản ví dụ — `L07-5-05`, `L07-6-02`.**

Đã có điều kiện khởi tạo khác không. Tiêu đề mới cũng xác định đúng đây là phản ví dụ dự đoán bằng TD học khác chính sách.

**Sửa ví dụ, phi ví dụ của bộ ba — `L07-5-07`, `L07-5-08`.**

Đã phân biệt đúng hai trường hợp thiếu một yếu tố với trường hợp Monte Carlo thiếu hai yếu tố. Cột “Dùng chung tham số” giải quyết được sự nhập nhằng với bảng tra là trường hợp riêng của hàm tuyến tính.

**Sửa tổng kết — `L07-6-00`–`L07-6-05`.**

Đã sửa phần lớn. Khóa mở mạch không còn gọi cả bốn phương pháp là bán gradient. Sơ đồ có mũi tên từ trạng thái sang cặp. Bảng có công thức chung và đủ bốn phương pháp. Câu robot là một câu vận dụng thực sự.

### 1.2. Những đề xuất đã thực hiện một phần

- `L07-1-05` đã có không gian liên tục, độ phủ và hai ô kề nhau, nhưng mục tiêu giải thích giới hạn của bảng trạng thái–hành động còn dựa vào trang tiên quyết.
- `L07-1-09`, `L07-4-03` đã có nguồn cho một số ứng dụng và phạm vi của kết quả Flappy Bird. Nguồn trực tiếp của các số liệu notebook vẫn thiếu trên mặt trang.
- `L07-2-07`, `L07-2-08` đã có trực giác về đáy và cách lấy mẫu, nhưng lập luận gradient được hứa ở kế hoạch chung chưa lên mặt trang.
- `L07-3-03` đã sửa đúng hai hướng và phát biểu về gradient của sai số giá trị. Đại lượng mà hướng đầy đủ đang làm giảm vẫn bị lược.
- `L07-4-09`, `L07-5-04` đã có vòng kiểm tra tính nhất quán. Khối giải hệ TD trên cặp chưa thực hiện được chức năng giải thích.
- `L07-4-06`, `L07-5-02` đã bổ sung lịch bước học và lịch thăm dò, nhưng đặc trưng vẫn chưa xuất hiện trong chữ ký thủ tục.
- `L07-5-01` đã có con số giới hạn của Sarsa, song cách diễn đạt bỏ mất điều kiện về điểm dừng.
- `L07-6-04` đã có câu trả lời định tính bao quát hơn, nhưng có năm mục và vẫn thiếu một số điều kiện phân biệt hai phương pháp điều khiển.

### 1.3. Những đề xuất còn bỏ ngỏ

Ba việc quan trọng vẫn gần như nguyên trạng so với lần trước.

1. **`L07-2-02`** chưa viết trên mặt trang rằng gộp trạng thái là trường hợp riêng của xấp xỉ tuyến tính.
2. **`L07-4-09`** chưa hoàn tất đánh giá chệch–phương sai của Sarsa.
3. **`L07-2-16`, `L07-3-12`, `L07-5-10`** chưa giải quyết đầy đủ quan hệ giữa đề cuối mạch và tệp bài tập theo NT-RL-14.

Ngoài ra, một số đề xuất đã được ghi nhận trong phần mô tả của storyboard nhưng chưa trở thành chữ hoặc hình mà sinh viên thực sự nhìn thấy.

## 2. Câu hỏi trung tâm, đầu ra và liên kết giữa các mạch

### 2.1. Câu hỏi trung tâm

`storyboard-chung.md` §1.1, `L07-1-10`, `L07-6-04`.

Câu hỏi hiện tại phù hợp với cả nội dung ghi chú lẫn cấu trúc bài.

> Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?

Nên giữ nguyên câu hỏi và vị trí sau ứng dụng. Trang `L07-1-10` chỉ có hộp câu hỏi là đúng NT11.

**Điểm trừ — Ý đồ của mạch, `L07-6-04`.** Câu hỏi được nhắc lại ở cuối bài đã mất cụm “từ các lượt”. Đây lại là phần xác định nguồn thông tin mà cả bốn thuật toán sử dụng.

Nên dùng nguyên văn câu hỏi mở đầu. Có thể lấy lại chỗ bằng cách gộp hai ý về đặc trưng ở đầu và cuối danh sách của trang này.

### 2.2. Mạch 1 — Vì sao phải thay bảng tra?

`L07-1-01`–`L07-1-10`.

**Câu hỏi tổ chức mạch.** Khi không thể lưu và học riêng từng giá trị, dùng chung tham số giúp được gì và phải đánh đổi điều gì?

**Đầu ra thực tế.** Sinh viên đã thấy giới hạn của bảng, hai bài toán, hai lượt xe đua, một cập nhật lan sang trạng thái khác và sự bất khả thi của việc khớp cả hai giá trị thật.

`L07-1-08` là câu hỏi nhanh phù hợp. Nó kiểm tra đúng điều sinh viên có thể nhầm sau Bài 05.

**Điểm trừ — Ý đồ của mạch, `L07-1-05`–`L07-1-07`.** Vẫn còn một khoảng cách nhỏ giữa việc nhìn thấy bảng ít ô được ghé và nhận ra giới hạn chung của cả hai bài toán. Ngoài ra, hình chưa nói trực tiếp trường hợp khởi tạo bằng không sai ở cả hai trạng thái.

Đề nghị sửa bằng hình.

- `L07-1-05` đặt nhãn chung “mỗi trạng thái hoặc cặp” cạnh hai ô kề. Phần chưa được tô mang nhãn “giữ giá trị ban đầu”.
- `L07-1-07` ghi “khởi tạo 0” cạnh hai dự đoán. Ghi “chậm (ch)” và “nhanh (nh)” trên cạnh, đồng thời đánh dấu Quá nhiệt là trạng thái kết thúc.
- Hai dải lượt nên hiện cả hành động bằng cùng quy ước nét liền, nét đứt của hình chuyển. Như vậy người học có thể nhận diện dữ liệu dùng cho Sarsa ngay từ mạch 1.

Không cần đưa thêm một bảng số liệu điều khiển Lunar Lander.

### 2.3. Mạch 2 — Học tham số tốt nhất theo tiêu chuẩn nào?

`L07-2-00`–`L07-2-16`.

**Câu hỏi tổ chức mạch.** Khi không thể dự đoán đúng mọi trạng thái, nên ưu tiên giảm sai số ở đâu và học bằng cách nào?

**Đầu ra thực tế.** Sinh viên biết tính sai số có trọng số, tìm nghiệm cực tiểu, chạy Monte Carlo gradient, nhận ra giới hạn biểu diễn và giới hạn do chưa học đủ.

Đây là mạch có bước tiến rõ nhất sau chỉnh sửa. Đặc biệt, chuỗi `L07-2-04` → `L07-2-05` → `L07-2-06` → `L07-2-07` đã có lập luận hoàn chỉnh hơn trước.

**Điểm trừ — Mạch dẫn dắt, `L07-1-07` → `L07-2-01`–`L07-2-04`.** Kế hoạch chung §2 ghi rằng `L07-2-04` có câu nối từ việc không thể khớp hai giá trị tới nhu cầu cân sai số. Mặt trang thực tế đi thẳng vào định nghĩa số lần ghé.

Nên thay dòng cuối `L07-2-03` bằng một câu vừa kết luận hình vừa mở câu hỏi tiếp theo.

> Mát gần đúng hơn, Nóng sai hơn. Cần cân hai sai số theo số lần ghé.

Câu này có thể thay phần diễn giải đang trùng với hai mũi tên “về” và “xa” của hình.

### 2.4. Mạch 3 — Học ngay có phải trả giá bằng độ chính xác?

`L07-3-00`–`L07-3-12`.

**Câu hỏi tổ chức mạch.** Muốn cập nhật sau từng chuyển thì phải thay mục tiêu như thế nào, và điểm tới có còn là cực tiểu sai số giá trị không?

**Đầu ra thực tế.** Sinh viên có thể phân biệt thời điểm có mục tiêu, hai hướng cập nhật, nghiệm của hệ TD, phép chiếu và hai mức sai số.

Liên kết `L07-2-14` → `L07-3-01` vẫn là một trong những liên kết tốt nhất của bài. Bốn bước phải chờ là một giới hạn nhìn thấy được trên chính dữ liệu đang học.

**Điểm trừ — Mạch dẫn dắt, `L07-3-05` → `L07-3-06`.** Bản sửa đã thêm phép tính cuối và câu về bước học giảm, nhưng còn thiếu lời thông báo rằng câu hỏi nghiên cứu đang thay đổi.

Nên kết `L07-3-05` bằng câu sau.

> Hai lượt cùng về \(-5\) do cập nhật cuối. Kết quả này chưa cho biết điểm hội tụ.

Mở `L07-3-06` bằng câu sau.

> Xét hướng cập nhật trung bình trên nhiều lượt khi bước học giảm.

Bằng cách đó, sinh viên biết tại sao cần chuyển từ bảy hàng quan sát sang phép lấy kỳ vọng.

### 2.5. Mạch 4 — Từ đánh giá chính sách đến lựa chọn hành động

`L07-4-00`–`L07-4-11`.

**Câu hỏi tổ chức mạch.** Khi không biết mô hình chuyển, học đối tượng nào để tác tử tự chọn hành động?

**Đầu ra thực tế.** Sinh viên biết tạo đặc trưng cặp, xác định lớp chính sách tham lam đạt được, chạy Sarsa và kiểm tra tính nhất quán của một ứng viên điểm dừng.

`L07-4-01` là một trang chuyển mạch tốt. Hình một ô giá trị trạng thái đối chiếu với hai ô giá trị hành động giải thích trực tiếp nhu cầu đổi đối tượng học.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-4-07`–`L07-4-10`.** Mạch 4 chưa dùng hết kết quả của mạch 3. Câu “chính sách cố định: như TD(0)” là một kết luận quan trọng, nhưng người học chưa nhìn thấy phép thay thế khiến kết luận đó đúng.

Thay một phần của hình `L07-4-09` bằng mối liên hệ sau.

> Giữ chính sách hành vi cố định, Sarsa là TD(0) trên chuỗi các cặp trạng thái–hành động.

Trong khối tìm nghiệm, ghi lại \(\mathbf Aw=\mathbf c\) và chỉ ra đơn vị đang được đếm là cặp. Đây là phép nối cần thiết nhất giữa hai nửa của bài.

### 2.6. Mạch 5 — Học với mục tiêu tham lam và nguy cơ bất ổn

`L07-5-00`–`L07-5-11`.

**Câu hỏi tổ chức mạch.** Có thể học giá trị hướng tới lựa chọn tham lam từ dữ liệu còn thăm dò không? Khi làm vậy, bảo đảm nào không còn áp dụng?

**Đầu ra thực tế.** Sinh viên giải thích được mục tiêu cực đại, thứ tự chọn hành động, sự khác nhau của hai lần chạy và cơ chế phân kỳ của phản ví dụ.

Liên kết giữa hai thuật toán điều khiển đã trực quan hơn nhiều. Đặc biệt, việc cùng bắt đầu từ \((5/8;1/2)\) tại `L07-5-01` khiến người học thấy nguyên nhân khác biệt là mục tiêu.

**Điểm trừ — Mạch dẫn dắt, `L07-4-09` → `L07-5-01`.** Trang trước nói nhất quán chưa kéo theo hội tụ. Trang sau lại mở bằng phát biểu Sarsa học được đúng \(743/729\). Một sinh viên có thể hiểu đây là giá trị chắc chắn thu được khi chạy thuật toán.

Nên thay câu mở đầu bằng chính giới hạn có số trên chuyển đang xét.

> Sarsa dùng giá trị 1 của hành động đã chọn, dù giá trị lớn nhất là \(5/4\).

Đây là hai số đã nằm trên hình. Có thể bỏ phân số \(743/729\) khỏi trang này và giữ nghiệm Sarsa ở `L07-4-09`.

**Điểm trừ — Mạch dẫn dắt, `L07-5-04` → `L07-5-05`.** Tiêu đề phản ví dụ đã được sửa đúng. Câu chuyển hiện tại vẫn chưa giải thích vì sao đang học Q-learning lại quay về một bài toán dự đoán.

Thay câu nối bằng:

> TD dự đoán trên hai trạng thái cho thấy cơ chế bất ổn khi học khác chính sách.

Hình hai trạng thái nên được gắn nhãn rõ là phản ví dụ. Không cần dựng lượt chạy tay mới.

### 2.7. Mạch 6 — Chọn phương pháp dựa vào dữ liệu và bảo đảm nào?

`L07-6-00`–`L07-6-07`.

**Câu hỏi tổ chức mạch.** Với dữ liệu đang có, cần học giá trị nào, nên chọn mục tiêu nào và có thể tin vào kết quả đến đâu?

**Đầu ra thực tế.** Sơ đồ neo, bảng kết quả, bảng phương pháp và câu hỏi vận dụng đã bao quát đúng kiến thức của bài.

**Điểm trừ — Ý đồ của mạch, `L07-6-03`, `L07-6-04`.** Một số kết luận ở tổng kết mạnh hơn hoặc ít điều kiện hơn phần thân bài. Cụ thể, Sarsa với chính sách thay đổi theo tham số được ghi “dao động”, trong khi phần thân ghi “có thể dao động”. Câu về Sarsa cũng dễ làm người học nghĩ hành động kế luôn là hành động thăm dò.

Cần giữ phân biệt hành động **thực sự được chọn** với hành động **có giá trị lớn nhất**. Đây là điều mà hình `L07-5-01` đã thể hiện rất tốt.

---

## 3. Kiểm tra trình tự NT-RL-14 theo mười bước

Tôi dùng cách đánh số của `storyboard-chung.md` §1.5, trong đó listing và chạy tay thuộc cùng bước 6, cải tiến thuộc bước 9.

### Bước 1 — Bài toán

- Dự đoán tại `L07-1-05`, `L07-1-06`.
- Điều khiển được giới thiệu tại `L07-1-06` và đặt đầy đủ tại `L07-4-01`.

**Đạt về thứ tự.** Lỗi đặt định nghĩa dự đoán sau ví dụ của lần trước đã được sửa.

**Điểm trừ — Mạch dẫn dắt, `L07-1-06`.** Hàng dự đoán chưa nói rõ dữ liệu đến từ chính sách cố định. Hàng điều khiển mới nói so sánh hành động, chưa nói mục đích của việc so sánh.

Có thể sửa nội dung hai hàng bằng các cụm sau, giữ nguyên tiêu đề cột “Học \(w\) để”.

- Dự đoán — “xấp xỉ \(v_\pi\) từ các lượt của \(\pi\) cố định”.
- Điều khiển — “chọn hành động có giá trị \(\hat q\) cao”.

Hàm có tham số đầy đủ có thể giữ trong chính hai ô hoặc nhãn hình đầu hàng.

### Bước 2 — Ví dụ chung

- Dự đoán tại `L07-1-07`.
- Điều khiển tại `L07-4-02`.

**Đạt phần cốt lõi.** Cùng xe đua, chính sách chọn đều khi đánh giá, hệ số chiết khấu \(1/2\), mức nóng \((1;2)\), hai lượt chung và phép mở rộng đặc trưng theo hành động.

Đây là một cách tham số hóa nhất quán với TB25. Việc chuyển từ một hệ số sang hai khối hành động là hệ quả của việc đổi bài toán.

**Điểm trừ — Mạch dẫn dắt, `L07-1-07`, `L07-2-08`.** Mốc khởi tạo bằng không mà §1.5 tuyên bố ở bước ví dụ thực tế chưa có trên mặt trang mở đầu. Sửa bằng nhãn trên hình như đề xuất ở mục 2.2.

### Bước 3 — Ứng dụng thực tế có nguồn

- Dự đoán tại `L07-1-09`.
- Điều khiển tại `L07-4-03`.

**Đúng vị trí, chưa hoàn tất về nguồn hiển thị.**

**Điểm trừ — Mạch dẫn dắt, `L07-1-09`, `L07-4-03`, `L07-6-07`.** Cờ đam, bộ nhớ và Atari có tác giả và năm trên hình dự kiến của mạch 1. Hai notebook chưa được định danh như nguồn số liệu. Riêng `L07-4-03` không có nguồn trực tiếp cho bảng hoặc hình kết quả.

Đề nghị đặt nguồn ngay trong hình hoặc ô tên hệ thống.

- Cờ đam — Samuel (1959).
- Bộ nhớ — İpek và cộng sự (2008).
- Atari — Bellemare và cộng sự (2013).
- Lunar Lander — notebook Bài 07.
- Flappy Bird — notebook Bài 07.

Giữ các chú thích “100 lượt kiểm tra” và “một lần chạy” của `L07-4-03`. Nên đổi tên trục thành “số ống trung bình” để giải thích các giá trị thập phân.

### Bước 4 — Tính chất của bài toán

- Dự đoán tại `L07-2-01`–`L07-2-07`.
- Điều khiển tại `L07-4-04`.

**Đạt về trật tự tư duy.** Bản sửa đã đặt đúng phi ví dụ trước cực tiểu và cho thấy giới hạn lớp chính sách trước khi chạy Sarsa.

**Điểm trừ — Mạch dẫn dắt, `L07-2-01`–`L07-2-03`, `L07-4-02`.** Khung khái niệm còn thiếu vài quan hệ tổng quát–riêng và phi ví dụ hợp lệ. Phân tích cụ thể ở mục 5.

### Bước 5 — Ý tưởng và một cập nhật tính tay

Cả bốn trang đều đạt.

- `L07-2-08` cho cập nhật Monte Carlo đầu tiên đến \(7/16\).
- `L07-3-02` cho cập nhật TD đầu tiên đến \(1/2\).
- `L07-4-05` cho cập nhật Sarsa đến \((0;1/2)\).
- `L07-5-01` chọn đúng chuyển đầu tiên mà Q-learning khác Sarsa và cho hệ số nhanh \(33/32\).

Lần sửa này đã giải quyết được thiếu sót về sai số trên cặp ở `L07-4-05` và trọng số lấy mẫu ở `L07-2-08`.

Điểm còn thiếu của Monte Carlo là giải thích vì sao quy tắc đó là gradient của mục tiêu, được tính vào tiêu chí Từ lý thuyết đến thuật toán ở mục 4.1.

### Bước 6 — Listing và chạy tay hiện dần ngay sau đó

Bốn cặp trang đều đúng thứ tự.

- `L07-2-09` → `L07-2-10`.
- `L07-3-04` → `L07-3-05`.
- `L07-4-06` → `L07-4-07`.
- `L07-5-02` → `L07-5-03`.

Các thủ tục chính, hàm con, dòng thay đổi và fragment đều đã được đặc tả. Listing dài nhất có 12 dòng ở cột trái, nằm trong trần 14 dòng mỗi cột.

**Điểm trừ — Mạch dẫn dắt, `L07-2-09`, `L07-3-04`, `L07-4-06`, `L07-5-02`.** Trong đặc tả mặt trang chưa thấy nhãn học thuật “Thuật toán.” theo đúng yêu cầu của vòng thuật toán. Hiện tên trang đã có chữ “Thuật toán”, nên chỉ cần chuẩn hóa cách trình bày nhãn ở đầu listing khi dựng, không thêm trang.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-4-06`, `L07-5-02`.** Hai chữ ký đã thêm lịch bước học và thăm dò, nhưng vẫn dùng đặc trưng \(x\) mà không khai báo. Đề nghị bổ sung \(x\) ngay trong chữ ký, đồng thời quy định rõ số hành động được lấy từ tập hành động của môi trường.

Giữ nhánh hành động kế bằng rỗng khi kết thúc ở Sarsa. Sửa này đã xử lý tốt một vấn đề của lần trước.

### Bước 7 — Cài đặt

- Monte Carlo tại `L07-2-11`.
- Sarsa tại `L07-4-08`.

**Đạt.** Hai trang không chứa mã chương trình và đã giải thích tốt hơn vì sao cần quan tâm tới độ lớn đặc trưng. Hai vòng rút gọn không cần thêm trang cài đặt.

**Điểm trừ — Hiểu trực quan thuật toán, `L07-2-11`, `L07-4-08`.** Hệ số chuẩn hóa bước học mới được dùng trong công thức, chưa được gắn với lượng thay đổi của dự đoán.

Thay câu cuối `L07-2-11` bằng:

> Chọn bước học để dự đoán điển hình dịch một phần \(\kappa\) của sai số.

Ở `L07-4-08`, đặt hai phép tính hiện có cạnh hai thanh, Mát tô một phần tư và Nóng tô toàn bộ. Nhãn chung là “phần sai số được sửa”. Hình này cũng giải thích ngược lại kết quả \(-5\).

### Bước 8 — Đánh giá

**Monte Carlo, `L07-2-12`–`L07-2-14`.** Đã có điểm tới, điều kiện hội tụ, ý tưởng chứng minh, độ nhiễu, chi phí và phân tách sai số. Độ không chệch được nói rõ hơn ở `L07-3-10`.

**TD, `L07-3-06`–`L07-3-11`.** Đã có hướng trung bình, hệ điểm cố định, phép chiếu, hội tụ, so sánh, cận và tỉ số sai số. Đủ cho vòng rút gọn.

**Sarsa, `L07-4-08`, `L07-4-09`.** Có chi phí và giới hạn hội tụ, thiếu đánh giá chệch–phương sai.

**Q-learning, `L07-5-04`–`L07-5-08`.** Có nghiệm ứng viên, cảnh báo về hội tụ, phản ví dụ và bộ ba bất ổn. Đủ về cấu trúc vòng rút gọn.

**Điểm trừ — Mạch dẫn dắt, `L07-4-08`, `L07-4-09`.** Bước đánh giá của vòng Sarsa vẫn chưa đủ theo NT-RL-14.

Sửa bằng cách bỏ hàng thứ hai của hình `L07-4-09`, vì việc kiểm một giả sử không nhất quán đã được giao cho `L07-4-10`. Dùng chỗ đó cho sơ đồ một vòng có hệ TD và một nhận xét ngắn.

> Mục tiêu một bước có thể chệch do ước lượng kế và chịu nhiễu từ chuyển cùng hành động kế.

Giữ chi phí \(O(dm)\) của `L07-4-08` hoặc chuyển nó vào nhãn của phần đánh giá nếu còn đủ mật độ.

### Bước 9 — Cải tiến

**TD tại `L07-3-01`–`L07-3-10` đạt tốt.** Một giới hạn có số, ý tưởng, cập nhật tay, dòng đổi, chạy lại cùng lượt, đánh giá.

**Q-learning tại `L07-5-01`–`L07-5-08` đạt về cấu trúc.** Điểm cần sửa là cách phát biểu giới hạn Sarsa bằng số, như đã nêu tại mục 2.6.

Không cần rút ngắn cưỡng bức các listing của hai vòng cải tiến. Chúng vẫn có giá trị vì thể hiện sự thay đổi thời điểm tính mục tiêu và chọn hành động.

### Bước 10 — Câu hỏi nhanh và bài tập

Các câu hỏi nhanh tại `L07-1-08`, `L07-2-15`, `L07-3-11`, `L07-4-10`, `L07-5-09` đều có đáp án hiện dần.

Bài tập cuối các mạch tại `L07-2-16`, `L07-3-12`, `L07-4-11` đặt đúng vị trí và không in lời giải. Bài tổng hợp `L07-5-10`, `L07-5-11` có **“Lời giải:”**, đặt đúng cuối mạch nội dung cuối.

**Điểm trừ — Mạch dẫn dắt, `storyboard-chung.md` phần nguồn, §1.5, `L07-2-16`, `L07-3-12`, `L07-5-10`.** Vấn đề nguồn bài tập được nêu ở lần trước chưa được giải quyết. Kế hoạch vẫn xác nhận hai đề đầu lấy từ ghi chú, còn mạch 5 chỉ có bài tổng hợp 07.6 đổi số.

Theo luật đã cung cấp, cần đề bài từ tệp bài tập cho mỗi mạch thuật toán. Trong bộ tài liệu lần này không có `exercises.md`, nên tôi chưa thể xác nhận có đề tương ứng hay không.

Đề nghị xử lý như sau.

- `L07-2-16`, `L07-3-12` giữ mục tiêu kiểm tra hiện tại, đối chiếu hoặc đồng bộ đề với tệp bài tập.
- `L07-4-11` giữ bài 07.8 nếu đúng nội dung tệp bài tập như kế hoạch ghi.
- Mạch 5 dành một trang đề bài thường trước `L07-5-10` nếu chưa có đề phù hợp. Có thể chuyển danh mục chi tiết của `L07-6-06` về tài liệu bài tập, giữ hai liên kết tài liệu ở `L07-6-07`, rồi dùng trang vừa giải phóng cho đề bài thường.

Phương án này giữ nguyên 72 trang và vẫn đặt bài tổng hợp có lời giải ở cuối mạch 5.

**Kết luận về NT-RL-14.** Hai vòng đầy đủ và hai vòng rút gọn đã được tổ chức đúng. Những điểm lệch còn đáng trừ ở Mạch dẫn dắt tập trung vào chức năng của bước 2, nguồn bước 3, khung khái niệm bước 4, đánh giá Sarsa ở bước 8 và nguồn đề ở bước 10.

---

## 4. Những chỗ cần sửa trước để sinh viên tự giải thích được

### 4.1. Từ cực tiểu sai số đến Monte Carlo gradient

**Điểm trừ — Từ lý thuyết đến thuật toán, Cân bằng trực giác–chứng minh, `L07-2-07`, `L07-2-08`, `L07-2-13`.**

Đây là thiếu sót quan trọng nhất còn lại của mạch 2.

Kế hoạch chung §1.7 ghi rằng `L07-2-07` có lập luận gradient bằng không và `L07-2-08` có lý do dùng lợi tức qua kỳ vọng có điều kiện. Hai ý này chưa xuất hiện trong nội dung mặt trang.

Định lý hội tụ ở cuối mạch vì thế giải thích rằng thuật toán đi về đâu, nhưng chưa giải thích đủ vì sao quy tắc cập nhật được chọn ngay từ đầu.

Có thể khắc phục mà không thêm công thức hiển thị thứ ba.

**Tại `L07-2-07`**, thay công thức nghiệm đơn thuần bằng chuỗi sau trong cùng một khối.

\[
-\tfrac12\nabla\overline{\mathrm{VE}}(w)
=z_\mu-\Sigma_\mu w=0
\quad\Longrightarrow\quad
w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu.
\]

Hai định nghĩa \(\Sigma_\mu,z_\mu\) có thể đặt trong khối thay số đang có, theo hai dòng tương ứng.

**Tại `L07-2-08`**, thay câu đầu bằng:

> Lợi tức có kỳ vọng bằng giá trị thật tại trạng thái đang ghé.

Giữ câu giải thích mọi lần ghé tự tạo trọng số.

**Hình đề xuất.** Tái sử dụng hai mũi tên Mát và Nóng đã có ở `L07-2-07`. Dưới mỗi mũi tên của `L07-2-08` đặt một nhãn nhỏ “lợi tức quan sát”, rồi nối hai nhóm sáu ô và hai ô vào cùng thủ tục cập nhật.

Sinh viên sẽ tự kể được ba phép chuyển liên tiếp. Giá trị thật được thay bằng lợi tức, trọng số được tạo bằng tần suất lấy mẫu, gradient được tạo bằng đặc trưng.

**Tại `L07-2-13`**, sửa chú giải “lượt 8 bước” thành “trung bình 8 bước/lượt”. Lượt chạy tay thực tế chỉ có bốn và ba bước. Hai con số này không được khiến người học tưởng mỗi lượt có độ dài cố định.

### 4.2. Một câu sai khi so sánh hai bảng chạy tay

**Điểm trừ — Liên kết ví dụ–toán, `L07-3-05`.**

Câu hiện tại viết:

> Trước chuyển cuối, hai phương pháp cho tham số trái dấu.

Điều này chỉ đúng ở lượt 1.

- Lượt 1, trước chuyển cuối, TD cho \(9/8\), Monte Carlo cho \(-15/16\).
- Lượt 2, trước chuyển cuối, TD cho \(-29/8\), Monte Carlo cho \(-117/32\). Cả hai đều âm.

Bản sửa lần này đã bỏ mất phạm vi “lượt 1” khi thực hiện đề xuất về câu đủ nghĩa của lần trước.

Nên viết:

> Ở lượt 1, trước chuyển cuối, hai tham số trái dấu.

Hoặc tốt hơn, dùng câu kết phân biệt hai lượt với hội tụ ở mục 2.4, đồng thời để phần trái dấu được thể hiện trực tiếp bằng việc tô hai ô của lượt 1.

**Hình đề xuất.** Khoanh cùng lúc hai ô \(9/8,-15/16\) khi hiện hàng thứ ba, sau đó khoanh hai ô \(-5\) khi hiện hàng thứ tư. Kết hợp với phép tính ghi đè đang có, sinh viên sẽ thấy sự trùng nhau ở hàng cuối không đủ để suy ra hai thuật toán tương đương.

### 4.3. Gọi đúng tên hai hướng ở trang bán gradient

**Điểm trừ — Hiểu trực quan thuật toán, `L07-3-02`, `L07-3-03`.**

Bản sửa đã có hai nhánh phụ thuộc tham số, vạch chặn và hai hướng \(1/2,3/8\). Đây là hình tốt, nên giữ.

Điều còn thiếu là trả lời \(3/8\) đang làm giảm đại lượng nào. Ghi chú §3.1 xác định đó là hướng giảm của nửa bình phương sai số TD trên mẫu.

Nên thay vế trái của dòng thứ hai bằng tên đại lượng tương ứng.

\[
-\nabla_w\tfrac12\delta_1^2
=\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]
=\tfrac38.
\]

Giữ nguyên dòng kết rằng hướng TD nói chung không là gradient của sai số giá trị.

Sửa nhỏ này tránh một hiểu nhầm quan trọng. Người học có thể tưởng chỉ cần lấy đạo hàm qua mục tiêu là sẽ thu được gradient của \(\overline{\mathrm{VE}}\).

### 4.4. Phân biệt dữ liệu dùng khi học với dữ liệu dùng khi phân tích

**Điểm trừ — Liên kết ví dụ–toán, `L07-1-07`, `L07-2-04`, `L07-3-06`.**

Ở đầu bài, xác suất chuyển bị che vì tác tử không biết mô hình. Đến `L07-2-04`, xác suất xuất hiện đầy đủ. Đến `L07-3-06`, cả kỳ vọng phần thưởng và kỳ vọng đặc trưng kế đều đã được cho.

Nếu không giải thích, sinh viên có thể hỏi tại sao một thuật toán phi mô hình lại cần mọi xác suất ấy.

Đề nghị dùng hai nhãn nhất quán.

- `L07-1-07` — “Tác tử quan sát”.
- `L07-2-04`, `L07-3-06` — “Dùng để phân tích”.

Tại `L07-2-04`, khi tô hai mũi tên vào Nóng, hiện ngay cạnh nút một dòng đóng góp.

\[
2=6\cdot\tfrac14+2\cdot\tfrac14.
\]

Dòng này làm rõ nghĩa của phương trình cân bằng mà không cần trình bày đầy đủ phép nghịch đảo ma trận.

Tại `L07-3-06`, nên thống nhất tiêu đề các cột của bảng với công thức.

- Đặc trưng hiện tại dùng \(x_t\).
- Đặc trưng kế dùng \(x_{t+1}\).
- Kỳ vọng trong từng hàng được hiểu khi đã biết trạng thái hiện tại.

**Hình đề xuất.** Tô hàng Mát, dùng đường nối từ hai nhánh chuyển có xác suất \(3/4,1/4\) tới ô \(5/4\). Từ ô này đi tiếp tới \(3/8\), rồi nối xuống phần đóng góp của Mát trong \(\mathbf A\). Làm tương tự với Nóng ở fragment kế tiếp.

Chỉ cần minh họa phép tính trung gian cho một hàng. Hàng còn lại cho sinh viên tự kiểm tra.

### 4.5. Khối giải hệ TD trên cặp phải có nội dung

**Điểm trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, `L07-4-09`, `L07-5-04`.**

Đây là điểm cần ưu tiên số một của nửa sau bài.

Bản sửa đã làm đúng phần hình thức của đề xuất trước. Có vòng giả sử chính sách, tính hành vi, tìm nghiệm và kiểm tra lại chính sách.

Tuy nhiên, khối thứ ba vẫn đưa ra một cặp số mà chưa có cách hình thành.

Ghi chú §4.3 và Ví dụ 07.16, 07.18 có một cách so sánh rất thích hợp. Hai phương pháp giữ nguyên phân bố hành vi và phần thưởng, chỉ đổi cách chọn hành động trong phần giá trị kế tiếp.

**Đề xuất cho `L07-4-09`.**

Giữ một vòng giả sử luôn chậm, bỏ hàng chọn đều và cho hiện dần bằng bốn khối.

1. Giả sử chính sách tham lam luôn chậm.
2. Với \(\varepsilon=1/2\), hành vi chọn chậm với xác suất \(3/4\).
3. Giải hệ TD trên các cặp, thu được \((1{,}019;-0{,}885)\).
4. So sánh hai hệ số, thu lại chính sách luôn chậm.

Dưới khối thứ ba, hiện một dòng của hệ, lấy trực tiếp từ ghi chú.

\[
\tfrac34w_{\mathrm{ch}}-\tfrac18w_{\mathrm{nh}}=\tfrac78.
\]

**Đề xuất cho `L07-5-04`.**

Giữ nguyên vị trí các khối, màu và số liệu hành vi. Chỉ tô phần thay đổi trong cách tính giá trị kế tiếp.

Dưới khối giải hệ hiện dòng tương ứng.

\[
\tfrac58w_{\mathrm{ch}}=\tfrac78
\quad\Longrightarrow\quad
w_{\mathrm{ch}}=\tfrac75.
\]

Hai dòng này có giá trị trực quan lớn. Ở Sarsa, hệ số nhanh vẫn ảnh hưởng tới mục tiêu vì chính sách còn có thể chọn nhanh. Ở Q-learning, khi giả sử hành động tham lam là chậm, hệ số nhanh biến mất khỏi hàng phương trình đang xét.

Không cần đưa cả hai ma trận đầy đủ lên mặt trang. Người học chỉ cần nhìn thấy một hàng thay đổi vì nguyên nhân nào.

### 4.6. Phản ví dụ cần giải thích được việc bỏ chuyển

**Điểm trừ — Hiểu trực quan thuật toán, `L07-5-05`–`L07-5-07`.**

Bản sửa đã tách được mảnh hai trạng thái khỏi ví dụ xe đua và đã có hình đẩy ra, kéo về. Nhưng hình chỉ gạch bỏ chuyển từ trạng thái hai.

Theo ghi chú §5.2, ở trạng thái thứ hai, hành vi chọn hành động mà chính sách đích không chọn. Bởi vậy chuyển ấy không đóng góp vào cập nhật khi hiệu chỉnh khác chính sách.

Có thể diễn đạt bằng một nhãn hai dòng bên cạnh mũi tên gạch chéo.

> Hành vi chọn hành động mà chính sách đích không chọn.

Không cần định nghĩa lại lấy mẫu quan trọng của Bài 06.

Tại `L07-5-06`, nên thay câu “Mục tiêu tăng cùng \(w\)” bằng câu chỉ rõ cơ chế.

> Khi độ lớn tham số tăng, mục tiêu dịch xa hơn dự đoán đang được sửa.

Câu này đúng cả khi tham số khởi tạo âm.

### 4.7. Tồn tại điểm dừng chưa đủ để bác bỏ phân kỳ

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-5-04`, `L07-5-09`, `storyboard-chung.md` §1.9.**

Đây là vấn đề logic quan trọng nhất còn lại.

Kế hoạch §1.9 giải thích rằng phương án “Đủ bộ ba nên \(w\) phân kỳ” sai vì `L07-5-04` đã có điểm dừng nhất quán.

Hai mệnh đề ấy không phủ định nhau. Một hệ cập nhật có thể có điểm cố định và vẫn đẩy các điểm khởi tạo khác ra xa. Chính phản ví dụ ở `L07-5-05` đã minh họa điều này. Tham số bằng không là điểm cố định, nhưng mọi khởi tạo khác không đều phân kỳ khi thỏa điều kiện của mệnh đề.

Đề nghị thay câu hỏi ở `L07-5-09` bằng:

> **Câu hỏi:** Với Q-learning bán gradient trên xe đua, kết luận nào được bảo đảm?

Các phương án:

- A. Thuật toán hội tụ vì có điểm dừng.
- B. Có điểm dừng nhất quán, chưa suy ra hội tụ.
- C. Thuật toán phân kỳ vì đủ bộ ba.

Lời giải hiện dần:

> **Lời giải:** B. Tồn tại điểm dừng chưa xác định tính ổn định của nó.

Nếu cần giảm âm tiết, rút câu hỏi thành “Có thể kết luận gì về điểm dừng trên xe đua?” và dựa vào tiêu đề trang để định danh thuật toán.

Câu mới kiểm đúng phân biệt giữa nghiệm của phương trình và diễn biến của dãy tham số. Nó cũng tránh việc hỏi lại nguyên văn kết quả đã in ở `L07-5-04`.

---

## 5. Khung khái niệm và quan hệ tổng quát–riêng

### 5.1. Hàm tuyến tính, đặc trưng và gộp trạng thái

**Điểm trừ — Mạch dẫn dắt, `L07-2-01`, `L07-2-02`, `storyboard-cac-mach.md` §9.**

Bản sửa đã có ba cách chọn đặc trưng, phi ví dụ hàm phi tuyến và đối chiếu sự lan cập nhật. Tuy nhiên, câu “bảng tra và gộp trạng thái là trường hợp riêng” vẫn chỉ xuất hiện đầy đủ trong phần giải thích dành cho người viết.

Yêu cầu của tác giả đòi dùng rõ chữ **“trường hợp riêng”**.

Tại `L07-2-02`, đề nghị dùng hai câu sau.

> Bảng tra là trường hợp riêng của xấp xỉ tuyến tính với chỉ thị trạng thái.
> Gộp trạng thái là trường hợp riêng với chỉ thị nhóm.

Để giữ mật độ, đưa tên tiếng Anh cạnh tiêu đề hai cột tương ứng của hình. Đưa phi ví dụ hàm phi tuyến thành một đồ thị nhỏ trong phần hình nếu cần thay câu giải thích dài.

Với khung gộp trạng thái, có thể vẽ thêm hai đường bao nhóm nhỏ cạnh cột gộp, trong đó Mát nằm đồng thời ở hai nhóm. Gạch chéo phần chồng lấn và ghi “một trạng thái, hai nhóm”. Nó chỉ vi phạm điều kiện phân hoạch.

Ngoài ra, `storyboard-cac-mach.md` §7, điểm 3 vẫn gọi bảng \(V\) là phi ví dụ trong khi phần mô tả mạch 1 đã sửa đúng. Cần đồng bộ cách gọi.

### 5.2. Khái quát hóa

`L07-1-08`, `L07-2-03`.

**Đã thực hiện tốt.** Có định nghĩa, ví dụ tăng \(7/8\), phi ví dụ không lan khi dùng chỉ thị, công thức lượng lan, hậu quả tốt và xấu.

**Điểm trừ — Ý đồ của mạch, `L07-2-00`.** Khóa “một cập nhật lan sang mọi trạng thái có đặc trưng không trực giao” cần điều kiện cập nhật thực sự khác không.

Có thể rút gọn thành:

> Mức lan cập nhật phụ thuộc tích vô hướng giữa các đặc trưng.

Câu này bao quát cả mức độ, chiều và khả năng không lan.

### 5.3. Phân bố ghé và sai số giá trị

`L07-2-04`–`L07-2-07`, `L07-2-14`.

**Đã thực hiện tốt phần ví dụ và phi ví dụ.** Trọng số đều là một thước đo hợp lệ khác, chỉ không phải cách cân theo phân bố ghé đang xét.

**Điểm trừ — Hiểu trực quan thuật toán, `L07-2-05`.** Câu “bình phương sai số trung bình” có thể được hiểu là lấy trung bình sai số rồi bình phương.

Nên viết:

> Sai số giá trị là trung bình có trọng số của các bình phương sai số.

Giữ liên hệ Lunar Lander ở `L07-2-14`. Đây là liên hệ thực tế đúng vị trí vì xuất hiện sau khi người học đã biết phân biệt sai số biểu diễn với sai số ước lượng.

### 5.4. Bán gradient và điểm cố định TD

`L07-3-02`, `L07-3-03`, `L07-3-06`, `L07-3-07`.

Hai cụm này đã có ví dụ và phi ví dụ hợp lý.

- Hướng giảm đầy đủ vi phạm đúng việc giữ mục tiêu cố định khi lấy đạo hàm.
- Nghiệm Monte Carlo nằm trong lớp dự đoán nhưng không bất động dưới phép Bellman chiếu.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-3-10`.** Tên LSTD đã được giới thiệu bằng tiếng Việt và tiếng Anh, nhưng câu trên trang dừng ở việc ước lượng ma trận và vector.

Thay câu hiện tại bằng:

> TD bình phương tối thiểu (least-squares TD, LSTD) giải hệ ước lượng từ dữ liệu Lunar Lander.

Đây là mức giới thiệu thích hợp cho một phương pháp phụ ở trang so sánh.

### 5.5. Đặc trưng của cặp

**Điểm trừ — Mạch dẫn dắt, Liên kết ví dụ–toán, `L07-4-02`, `storyboard-cac-mach.md` §9.**

Bản sửa đã đưa chính sách \(\pi_1\) về đúng vai trò minh họa giới hạn lớp chính sách. Tuy nhiên, phi ví dụ mới vẫn chưa chính xác.

Câu hiện tại cho rằng \(x(s,a)=x(s)\) không phải đặc trưng cặp. Tổng quát, một hàm nhận cặp làm đối số hoàn toàn có thể bỏ qua hành động. Nó là cách chọn đặc trưng không phân biệt được hành động và không thỏa cách ghép khối vừa định nghĩa.

Nên dùng phi ví dụ được đề xuất lần trước.

- Cặp Nóng–nhanh hợp lệ có vector \((0;2)\).
- Vector \((2;2)\) có cùng số chiều, giữ nguyên khối nhanh nhưng vi phạm điều kiện khối chậm bằng không.

Đưa hai vector lên cùng hàng hình, khoanh thành phần thừa duy nhất. Như vậy phi ví dụ vi phạm đúng một thuộc tính.

### 5.6. Điểm dừng nhất quán

`L07-4-09`, `L07-4-10`, `L07-5-04`.

Đã có ví dụ và phi ví dụ. Tuy nhiên, trang hiện dùng thuật ngữ “nhất quán” trước khi định nghĩa đủ nghĩa bằng lời.

**Điểm trừ — Hiểu trực quan thuật toán, `L07-4-09`.**

Thay câu mở bằng:

> Điểm dừng nhất quán khi tham lam theo nghiệm cho lại chính sách đã giả sử.

Giữ câu “Nhất quán chưa kéo theo hội tụ” ở cuối.

Hai câu này trả lời được hai câu hỏi khác nhau. Thế nào là nhất quán và tính nhất quán cho phép suy ra điều gì.

### 5.7. Bộ ba bất ổn

`L07-5-05`–`L07-5-09`.

Ví dụ và phi ví dụ đã được sửa đúng phần lớn. Liên hệ Flappy Bird là phù hợp với ghi chú.

**Điểm trừ — Ý đồ của mạch, `L07-5-00`, `L07-5-08`.**

Khóa “bỏ một yếu tố thì tránh được bất ổn” có căn cứ ở Nhận xét 07.30 của ghi chú, nhưng đứng riêng có thể bị hiểu thành bảo đảm ổn định trước mọi nguyên nhân.

Câu mở `L07-5-08` hiện viết “Các phương pháp dưới đây hội tụ với giả thiết riêng”, trong khi ngay hàng đầu tiên lại là một trường hợp phân kỳ.

Nên sửa khóa mạch thành:

> Mỗi cách tránh bộ ba có giới hạn riêng.

Và sửa câu mở bảng thành:

> Ba phương pháp đối chiếu có bảo đảm hội tụ với giả thiết riêng.

Dòng Flappy Bird nên giữ chữ “thử sơ bộ”. Hình hoặc chú thích cần tránh biến một chuẩn tham số lớn ở vài lần thử thành bằng chứng toán học của phân kỳ.

### 5.8. Liên hệ thực tế sau khi học khái niệm

**Điểm trừ — Mạch dẫn dắt, `storyboard-cac-mach.md` §9, `L07-1-09`, `L07-4-03`, `L07-4-09`.**

Khung §9 vẫn có chỗ ghi liên hệ thực tế bằng nội dung chưa xuất hiện trên mặt trang. Chẳng hạn, `L07-4-03` được dùng làm nơi liên hệ đặc trưng mã hóa bốn khối nhưng thực tế bảng chỉ nêu thuật toán và hành động.

Nên giữ các trang ứng dụng đúng vị trí bước 3 của NT-RL-14, sau đó nhắc lại một chi tiết ứng dụng khi khép cụm khái niệm.

- `L07-2-14` dùng Lunar Lander để phân biệt sai số trên dữ liệu với sai số giá trị, như bản hiện tại.
- `L07-3-10` dùng LSTD để liên hệ hệ điểm cố định với dữ liệu thực.
- `L07-4-09` hoặc `L07-5-04` dùng một dòng ngắn về việc chính sách Flappy Bird thay đổi trong lúc học nên không được áp dụng trực tiếp bảo đảm TD của chính sách cố định.
- `L07-5-08` dùng kết quả sơ bộ để minh họa dấu hiệu cần theo dõi.

Không cần thêm một ví dụ tính tay nào.

---

## 6. Kiểm tra ranh giới kiến thức và giả thiết

### 6.1. Kiến thức của Bài 05–06

`L07-1-02`, `L07-3-01`, `L07-4-05`, `L07-4-06`, `L07-5-01`.

**Đạt.** Các thuật toán dạng bảng được dùng làm kiến thức đã biết. Việc nhắc lại quy tắc sửa ô và chính sách ε-tham lam có mục đích xác định phần thay đổi khi chuyển sang hàm có tham số.

Không cần thêm trang định nghĩa lại \(v_\pi,q_\pi\), lợi tức, bước học hoặc bốn thuật toán dạng bảng.

### 6.2. Giả thiết Monte Carlo gradient

`L07-2-12`, `L07-2-13`.

Đã bổ sung các điều kiện quan trọng của Định lý 07.12, gồm trạng thái hữu hạn, thưởng và đặc trưng bị chặn, lượt độc lập, cùng phân bố đầu, kết thúc hầu chắc chắn, ma trận khả nghịch và điều kiện bước học.

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-2-12`, `L07-2-13`.**

Cần nói rõ \(\pi\) cố định và gắn tên Robbins–Monro với hai tổng ngay tại `L07-2-12`. Hiện tên này xuất hiện sau các công thức mà chưa có câu nối trực tiếp.

Ở `L07-2-13`, câu về sai khác bậc hai là một cải tiến đáng giữ. Ghi chú kỹ thuật còn chỉ ra ảnh hưởng của bình phương độ dài lượt. Có thể diễn đạt chính xác hơn bằng cách thay câu cuối bằng:

> Với độ dài lượt cố định, cập nhật trong lượt chỉ thêm sai khác bậc hai theo bước học.

Không cần đưa chứng minh đầy đủ lên mặt trang.

### 6.3. Hội tụ của TD bán gradient tuyến tính

`L07-3-06`, `L07-3-08`, `L07-3-09`, `L07-6-02`.

Đã sửa đúng ý chính của Định lý 07.19. Đặc biệt, `L07-3-08` đã nêu chính sách sinh dữ liệu và điều kiện cột độc lập trên miền có trọng số dương.

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-3-08`, `L07-3-09`, `L07-6-02`.**

Cần nói rõ hơn quan hệ giữa phân bố \(\mu\) và chính sách được đánh giá. Đây là điều kiện được sử dụng thực sự trong chứng minh tổng cột.

Đề nghị thay cụm “chung như Monte Carlo gradient” và một phần câu sau bằng:

> Các lượt độc lập do chính \(\pi\) đang đánh giá sinh ra. \(\mu\) là phân bố ghé của \(\pi\).

Các giả thiết chung còn lại có thể được quy chiếu theo định lý vừa nêu, không cần chép lại toàn bộ.

Ở cuối `L07-3-09`, thay dòng suy luận cuối bằng một khối công thức nối vai trò của \(\Phi\) với tính xác định dương, nếu tổ chức lại hai khối hiển thị hiện có.

\[
u^\top\mathbf Au
=\tfrac12(\Phi u)^\top(B+B^\top)(\Phi u)>0
\quad (u\ne0).
\]

Nếu không đủ chỗ, một câu bằng lời cũng đủ cho trang ý tưởng chứng minh.

> Các cột độc lập bảo đảm \(\Phi u\ne0\) khi \(u\ne0\).

Tại `L07-6-02`, có thể rút hàng lan cập nhật vì công thức này đã được giải thích ở `L07-6-01`, lấy chỗ cho giả thiết chung về các lượt của hai định lý.

### 6.4. Hướng TD và cận sai số

`L07-3-03`, `L07-3-10`, `L07-3-11`.

**Đạt về phạm vi phát biểu.** Bản sửa đã nói rõ hướng TD nói chung không là gradient của sai số giá trị.

Cận (9.14) được đặt ở nhiệm vụ tiếp diễn với phân bố dừng của chính sách. Tỉ số \(76/75\) của xe đua được tính riêng.

Nên tiếp tục dùng thuật ngữ của ghi chú là **“nhiệm vụ tiếp diễn”**, tránh nhầm với không gian trạng thái liên tục. Không áp trực tiếp cận (9.14) cho hai lượt xe đua.

### 6.5. Sarsa và Q-learning bán gradient

`L07-4-09`, `L07-5-04`, `L07-6-03`.

Đã phân biệt trường hợp chính sách cố định với trường hợp chính sách thay đổi theo tham số. Câu bảo đảm của Q-learning tại `L07-5-04` đúng và đủ rõ.

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-6-03`.** Ô Sarsa nên ghi “có thể dao động” thay cho “dao động”. Ô Q-learning nên ghi “không bảo đảm hội tụ chung”.

Ở `L07-5-05`, giữ giới hạn phát biểu hiện tại về TD dự đoán khác chính sách. Không được dùng phản ví dụ này như một chứng minh trực tiếp rằng Q-learning trên chính xe đua phân kỳ.

---

## 7. Tổng kết, sơ đồ neo và câu hỏi tự kiểm tra

### 7.1. Sơ đồ neo

`L07-1-04`, `L07-6-01`.

Đây là một cặp hình mở–đóng tốt. Ba lớp hiện dần của hình tổng kết có chức năng rõ ràng.

1. Nhắc lại mục tiêu của từng phương pháp.
2. Nhận diện bộ ba bất ổn.
3. Nhắc lý do chuyển sang phương pháp tiếp theo.

Đề nghị giữ cách tổ chức này.

**Điểm trừ — Trực quan hóa, `L07-6-01`, `storyboard-chung.md` §2.** Bản đồ mạch vẫn mô tả sơ đồ neo có điểm dừng, trong khi đặc tả hình H1 đã chuyển lớp này thành ba ô của bộ ba.

Có thể giữ H1 hiện tại và sửa mô tả §2 cho đúng. Điểm dừng đã được phân công cho `L07-6-02`, không cần chất thêm vào sơ đồ neo.

Đồng thời nên dùng “chung tham số” thay cho “xấp xỉ hàm” ở chú thích ba ô để đồng nhất với cách phân biệt đã làm ở `L07-5-08`.

### 7.2. Bảng phương pháp

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-6-03`.**

Bảng đã có đủ bốn phương pháp, quy tắc chung, mục tiêu, dữ liệu, bảo đảm và giới hạn. Đây là tiến bộ rõ ràng.

Tuy nhiên, công thức chung trên bảng vẫn viết \(\hat v\) cho cả bốn phương pháp. Người học phải tự nhớ rằng hai hàng cuối dùng \(\hat q\) và đặc trưng cặp.

Cách sửa gọn nhất là dùng chính phép tính đã xuất hiện trong thủ tục con dùng chung.

\[
w\leftarrow w+\alpha(Y_t-w^\top x)x.
\]

Ngay dưới công thức, ghi:

> \(x\) mô tả trạng thái khi dự đoán và cặp khi điều khiển.

Có thể rút các ô dữ liệu và bảo đảm để lấy chỗ cho câu này. Mục tiêu của bốn hàng giữ nguyên.

### 7.3. Câu trả lời trung tâm

**Điểm trừ — Ý đồ của mạch, Mạch dẫn dắt, `L07-6-04`, `storyboard-cac-mach.md` §4.**

Trang này dùng năm mục danh sách. Theo luật được giao chấm, ngoại lệ bốn mục chỉ áp dụng cho trang Mục tiêu và Nội dung. Trang Tổng kết vẫn cần tối đa bốn mục.

Đề nghị dùng lại nguyên văn câu hỏi mở đầu và bốn ý sau.

> - Đặc trưng dùng chung giúp khái quát hóa và giới hạn độ chính xác.
> - Theo chính sách, đủ giả thiết, Monte Carlo gradient cực tiểu sai số, TD tới điểm cố định.
> - Sarsa dùng hành động đã chọn, Q-learning dùng giá trị cực đại.
> - Bộ ba bất ổn có thể gây phân kỳ.

Các điều kiện riêng đã có ở `L07-6-02`, `L07-6-03`. Nếu cần rút thêm âm tiết, ưu tiên giữ phân biệt hai mục tiêu điều khiển và phạm vi của bảo đảm hội tụ.

### 7.4. Câu hỏi tự kiểm tra

`L07-6-05`.

Đã sửa tốt. Ba câu có ba chức năng khác nhau.

- Câu gộp trạng thái kiểm khả năng vận dụng công thức lan cập nhật.
- Câu TD kiểm phân biệt gradient của sai số giá trị với điểm cố định.
- Câu robot kiểm khả năng nhận ra giả thiết học theo chính sách bị vi phạm trong tình huống mới.

**Tinh chỉnh — Hiểu trực quan thuật toán, `L07-6-05`.** Câu đầu nên hỏi rõ quan hệ giữa hai lượng thay đổi để sinh viên không tìm một con số khi đề không cho bước học hoặc sai số.

> Hai trạng thái cùng nhóm gộp. Dự đoán của chúng thay đổi giống hay khác nhau sau một cập nhật?

Câu robot nên giữ nguyên tinh thần hiện tại.

---

## 8. Kiểm kế hoạch chung, văn phong và khả năng dựng

### 8.1. Những chỗ kế hoạch chung còn chưa khớp mặt trang

**Điểm trừ — Mạch dẫn dắt, `storyboard-chung.md` §1.3, §1.5, §1.7–§1.9, §2.**

Đã đồng bộ được phần lớn mã trang, thứ tự phi ví dụ–cực tiểu và phép tính tăng từ 70 lên 72 trang. Tuy nhiên, còn các điểm sau.

- **§1.3, `L07-1-03`.** Mặt trang đang tham chiếu tới năm dòng của mục 1.3 thay vì chép rõ các dòng. Dòng mục tiêu thứ ba trong kế hoạch chỉ nói chạy tay các thuật toán gradient và bán gradient, trong khi phần quyết định của trang nói đã nêu cả dự đoán lẫn điều khiển. Nên thống nhất thành “Chạy tay thuật toán dự đoán và điều khiển”.
- **§1.5, `L07-1-07`.** Mốc \(w=0\) được ghi như thông tin đã lên trang, nhưng thực tế còn ở ghi chú diễn giả.
- **§1.5, `L07-2-02`.** Kế hoạch tuyên bố nói rõ quan hệ trường hợp riêng trên mặt trang, trong khi gộp trạng thái chưa được gọi đúng bằng cụm từ này.
- **§1.7, `L07-2-07`, `L07-2-08`.** Lý do gradient bằng không và kỳ vọng lợi tức chưa xuất hiện trên mặt trang.
- **§1.7, `L07-3-06`.** Mô tả \(\mathbf A\) trong bảng kế hoạch bỏ mất thừa số đặc trưng hiện tại ở bên trái tích ngoài. Nên ghi đầy đủ để tránh người dựng giải thích sai.
- **§1.8, `L07-1-09`.** Kế hoạch còn mô tả dòng giải thích DQN mà mặt trang mới đã bỏ. Nên xóa mô tả cũ.
- **§1.8, `L07-3-07`, `L07-3-11`.** Kế hoạch nói không dùng chữ viết tắt MC trên mặt trang, trong khi hình H15 và H13c có dùng. Có thể ghi “Monte Carlo” ở hình đầu tiên rồi dùng MC ở những hình sau nếu đã giới thiệu.
- **§1.9, `L07-5-09`.** Cần sửa lập luận bác phương án phân kỳ như mục 4.7.
- **§2, `L07-2-04`, `L07-6-01`.** Câu nối và nội dung sơ đồ neo không hoàn toàn đúng với những gì bản đồ mạch mô tả.

Nên lấy nội dung mặt trang và đặc tả hình làm chuẩn cuối cùng trước khi giao dựng.

### 8.2. Bìa và khóa trang tiêu đề mạch

`L07-1-01`, `L07-2-00`, `L07-3-00`, `L07-4-00`, `L07-5-00`, `L07-6-00`.

Bìa đạt yêu cầu, không có câu luận điểm.

Năm trang tiêu đề mạch đều có số, tên và không quá năm cụm khóa. Không cần thêm câu dẫn hoặc sơ đồ thu nhỏ.

Ngoài các khóa đã phân tích ở mục 5, nên chỉnh hai cụm để tăng tính chính xác.

- `L07-3-00` thay “bán gradient giữ mục tiêu cố định” bằng “bán gradient giữ mục tiêu khi lấy đạo hàm”. Mục tiêu vẫn được tính lại ở bước sau.
- `L07-4-00` có thể ghi “Sarsa dạng bảng là trường hợp riêng với chỉ thị cặp”. Như vậy câu khóa tự chứa điều kiện của quan hệ tổng quát–riêng.

### 8.3. Tên gọi và câu đủ nghĩa

**Điểm trừ — Hiểu trực quan thuật toán, `L07-1-07`, `L07-2-01`, `L07-2-11`, `L07-2-12`, `L07-3-06`, `L07-4-02`, `L07-4-04`, `L07-5-07`.**

Các ký hiệu sau cần được giải thích ở lần dùng đầu trên mặt trang.

- `L07-1-07` ghi đầy đủ tên hai hành động kèm ch, nh và trạng thái kết thúc.
- `L07-2-01` gọi \(d\) là số đặc trưng.
- `L07-2-11` giải nghĩa \(\kappa\) bằng phần sai số điển hình cần sửa.
- `L07-2-12` gắn tên Robbins–Monro với hai điều kiện tổng.
- `L07-3-06` giải thích \(x_t=x(S_t)\), dùng nhất quán với bảng.
- `L07-4-02` nêu \(e_a\) là vector chỉ thị hành động và giải nghĩa phép ghép khối.
- `L07-4-04` gắn tên \(\pi_{\mathrm{ch}},\pi_{\mathrm{nh}}\) với hai hàng luôn chậm, luôn nhanh ngay trên hình.
- `L07-5-07` sửa “phân bố cập nhật khác của chính sách đích” thành “phân bố cập nhật khác phân bố do chính sách đích sinh ra”.

**Điểm trừ — Mạch dẫn dắt, `L07-2-10`.** Câu nối đang ghi nguyên mã `L07-1-07` trong chuỗi dự kiến đưa lên trang. Phần giải thích bên dưới chỉ dự định thay nếu công cụ kiểm báo lỗi.

Nên thay ngay trong storyboard.

> Dùng lại hai lượt xe đua, khởi tạo bằng không, bước học \(1/4\).

Mã trang chỉ nằm trong thuộc tính liên kết. Không cần đợi kiểm tra kỹ thuật.

Các chỉ số dòng trong mã giả và số chú giải gắn với thành phần công thức có chức năng tham chiếu nội dung. Không coi chúng là huy hiệu số.

### 8.4. Mật độ và khả năng dựng hình

**Điểm trừ — Trực quan hóa, `storyboard-cac-mach.md` §4, §8, `L07-3-06`, `L07-3-07`, `L07-5-03`, `L07-6-01`.**

Mức độ chuẩn bị đã tốt hơn lần trước. Báo cáo mật độ của storyboard ghi trung vị 32,5 âm tiết trên 66 trang được đếm, thấp hơn trần 35. Số trang loại trừ đã được sửa thành một bìa và năm tiêu đề mạch.

Dù vậy, con số này chưa tính đầy đủ nhãn hình và chưa xác nhận bố cục thực tế.

Một số trang cần ưu tiên xem khi dựng.

- **`L07-3-06`.** Hai công thức dài, bảng sáu cột, hai đại lượng mới và một nghiệm. Nên cho hiện lần lượt phần thưởng, phần đặc trưng kế và hai tổng. Tránh yêu cầu sinh viên đọc tất cả cùng lúc.
- **`L07-3-07`.** Hình chiếu cần giữ được ô phóng to hai nghiệm và hai hướng đi khác nhau. Nên kiểm thử riêng ở đúng kích thước chiếu.
- **`L07-5-03`.** Bảng đã giảm từ tám xuống bảy cột. Nên tô hai lần khác nhau quan trọng nhất, tại \(t=2\) của lượt 1 và \(t=0\) của lượt 2. Dòng đầu giải thích vì sao hai hệ số nhanh khác nhau, dòng sau giải thích phần chênh lệch còn lại sau khi kết thúc.
- **`L07-6-01`.** Công thức, chú giải, sơ đồ hai hàng và ba lớp hiện dần có thể làm phần cuối hình quá dày. Không cần thêm điểm dừng vào sơ đồ này.

Giới hạn ký hiệu nội dòng vẫn chưa được giải quyết xong ở các trang chữ. Chẳng hạn `L07-2-15` có năm biểu thức nội dòng, `L07-3-09` có bảy, `L07-5-10` có chín theo cách tách các đoạn toán nội dòng trong nội dung dự kiến.

Nên xử lý bằng cách:

- Chuyển dữ kiện chung của `L07-5-10` vào một khối hiển thị, giữ các ý hỏi bằng lời.
- Tại `L07-2-15`, gom các giá trị lựa chọn thành một hàng toán có nhãn đáp án.
- Tại `L07-3-09`, dùng lại tên ma trận bằng lời ở các câu đã rõ đối tượng và nhóm các điều kiện đại số liên quan trong khối hiển thị.
- Tại `L07-6-04`, gộp năm ý thành bốn như đã đề xuất.

Không nên chuyển các câu giải thích còn thiếu vào ghi chú diễn giả để đạt mật độ. Chính các câu ấy là phần sinh viên cần để tự nối công thức với thuật toán.

Tôi không có HTML, SVG đã dựng hoặc kết quả chạy `deck_lint.py`, nên chưa thể xác nhận kích thước hiển thị và toàn bộ số đếm kỹ thuật.

---

## 9. Thứ tự ưu tiên chỉnh sửa trước khi dựng

### Ưu tiên cao nhất — Sửa những chỗ có thể gây hiểu sai

1. **`L07-5-09`, §1.9** — Phân biệt tồn tại điểm dừng với hội tụ hoặc phân kỳ.
2. **`L07-3-05`** — Giới hạn nhận xét trái dấu vào đúng lượt 1.
3. **`L07-5-01`, `L07-6-03`** — Giữ điều kiện trong phát biểu về nghiệm và khả năng dao động của Sarsa.
4. **`L07-4-02`** — Thay phi ví dụ đặc trưng cặp bằng một vector chỉ vi phạm điều kiện khối khác bằng không.

### Ưu tiên tiếp theo — Giúp sinh viên giải thích được vì sao

5. **`L07-4-09`, `L07-5-04`** — Cho thấy hệ TD trên cặp và một hàng phương trình thay đổi khi chuyển từ Sarsa sang Q-learning.
6. **`L07-2-07`, `L07-2-08`, `L07-2-13`** — Nối gradient của sai số giá trị với lợi tức và trọng số lấy mẫu.
7. **`L07-3-03`, `L07-3-06`, `L07-3-09`** — Gọi đúng đại lượng được lấy đạo hàm, giải nghĩa một hàng kỳ vọng và vai trò cột độc lập.
8. **`L07-5-05`, `L07-5-06`** — Giải thích nguyên nhân chuyển ra khỏi trạng thái hai không được cập nhật.

### Ưu tiên cuối — Hoàn tất quy cách học phần

9. **`L07-2-02`, `L07-4-00`** — Ghi đủ quan hệ “trường hợp riêng”.
10. **`L07-1-09`, `L07-4-03`, `L07-4-09`** — Hoàn tất nguồn ứng dụng và đánh giá Sarsa.
11. **`L07-2-16`, `L07-3-12`, `L07-5-10`** — Đồng bộ nguồn bài tập.
12. **`L07-2-10`, `L07-6-04`, `storyboard-chung.md` §1–2** — Loại mã nội bộ, sửa số mục danh sách, đồng bộ kế hoạch với mặt trang.

Sau các sửa đổi này, bài có thể giữ nguyên kiến trúc hiện tại. Giá trị lớn nhất của storyboard là người học có thể theo dõi **cùng hai lượt dữ liệu, thay từng thành phần của mục tiêu và quan sát hậu quả**. Nên tiếp tục dùng nguyên tắc đó cho cả phần giải thích điểm cố định.

## Câu hỏi cho tác giả

Các nội dung dưới đây không tính vào điểm trừ.

- **`L07-5-10`, `L07-5-11` — TB25.** Tôi hiểu mảnh hai trạng thái là phản ví dụ bắt buộc của phần phân kỳ và bài tổng hợp được phép khai thác chính phản ví dụ ấy. Nếu giới hạn một ví dụ tính tay áp dụng cả cho lời giải bài tổng hợp bắt buộc, phạm vi của hai yêu cầu này cần được làm rõ. Tôi giữ nguyên cấu trúc phản ví dụ và lời giải hiện tại.
- **`L07-2-10`, `L07-3-05`, `L07-4-07`, `L07-5-03`, `L07-6-02`, `L07-6-03` — TB11.** Storyboard đã ghi nhận quyết định điều phối cho phép ngoại lệ đối với các bảng chạy tay và bảng tổng kết. Tôi áp dụng quyết định đó, không trừ điểm về số ký hiệu trong các ô bảng và không đề nghị thay đổi quyết định.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Hai bài toán và lý do thay bảng đã rõ từ mở đầu, nhưng kết luận có điều kiện ở `L07-5-01`, `L07-6-04` vẫn cần tự bổ sung. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Kể lại được bốn thuật toán và lý do thay mục tiêu, còn thiếu cách hình thành nghiệm trên cặp ở `L07-4-09`, `L07-5-04`. |
| Mạch dẫn dắt | 8 | Mốc 8. Thứ tự hai vòng đầy đủ và hai vòng cải tiến đã đúng, còn thiếu một số đoạn nối, đánh giá Sarsa và việc đồng bộ đề bài tập. |
| Trực quan hóa | 8,5 | Mốc 8–9. Các hình mới giải thích được sự lan cập nhật, phép chiếu và chỗ hai thuật toán khác nhau, nhưng khối tìm nghiệm điều khiển vẫn chỉ cho kết quả. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép chạy tay và dòng thay số chính xác, còn phải tự dựng một số kỳ vọng ở `L07-3-06` và hệ phương trình của hai thuật toán điều khiển. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Đã có trực giác và ý tưởng chứng minh cho phần lớn kết quả, còn thiếu lập luận gradient ở `L07-2-07`–`L07-2-08` và cần sửa suy luận ở `L07-5-09`. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Listing và chạy tay khớp, cách lấy mẫu theo mọi lần ghé đã được giải thích, còn thiếu phép nối trực tiếp từ TD trên trạng thái sang TD trên cặp. |
