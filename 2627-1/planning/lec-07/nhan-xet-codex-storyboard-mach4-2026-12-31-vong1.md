# Nhận xét của Codex: storyboard mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 15 trang (L07-4-00, L07-4-11, L04-4-01, L04-4-03, L07-4-01, L07-4-02, L07-4-04, L07-4-03, L07-4-06, L07-4-07, L07-4-05, L07-3-02, L07-4-08, L07-4-09, L07-4-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-4-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 07 – Mạch 4

**Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính**
Phạm vi `L07-4-00`–`L07-4-11` · 12 trang · 22 phút

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và mô tả hình dự kiến của mạch 4. Tôi tách những gì sinh viên có thể tự suy ra khỏi những gì phải nhờ người giảng giải thích.

### 1.1. Ý đồ của phần này

Em muốn học cách chọn hành động tốt từ những lượt đã trải qua mà không cần biết xác suất chuyển trạng thái. Em sẽ thay bảng giá trị hành động bằng một hàm có tham số, xem cách chọn đặc trưng giới hạn những chính sách nào có thể học được, rồi dùng Sarsa để điều chỉnh tham số. Cuối cùng, em kiểm tra xem kết quả học có phù hợp với chính sách đã sinh ra nó hay không.

**Điều em còn thiếu:** Vì sao kết quả học của Sarsa lại là giá trị của chính sách đang thăm dò, và vì sao đó là một giới hạn cần cải tiến — **không rút ra được từ trang chiếu** `L07-4-09`–`L07-4-11`.

### 1.2. Các phương pháp và thuật toán

#### Biểu diễn giá trị hành động tuyến tính — `L07-4-01`–`L07-4-04`

**Ý tưởng:** Mỗi hành động có một nhóm tham số riêng, còn các trạng thái dùng chung nhóm tham số của hành động đó.

Em hiểu cách thực hiện như sau.

1. Quan sát mức nóng của xe.
2. Xét lần lượt hai hành động chậm và nhanh.
3. Dùng mức nóng cùng tham số của từng hành động để tính giá trị tương ứng.
4. So sánh hai giá trị và chọn hành động có giá trị lớn hơn.

Nhờ vậy, em có thể so sánh các hành động mà không cần tính trước xe sẽ chuyển sang trạng thái nào.

So với bảng của Bài 06, ở đây hai trạng thái dùng chung tham số cho mỗi hành động. Vì mức nóng luôn dương, hành động tốt hơn ở Mát cũng tốt hơn ở Nóng. Em hiểu tại sao cách biểu diễn này không thể ưu tiên nhanh ở Mát và chậm ở Nóng.

Tuy nhiên, em chưa biết phải kết luận thế nào khi hai tham số bằng nhau. Trang `L07-4-04` chỉ cho hai khả năng, trong khi `L07-4-08` lại yêu cầu chia đều khi đồng hạng.

#### Chọn hành động ε-tham lam — `L07-4-06`, `L07-4-08`

**Ý tưởng:** Vừa khai thác hành động đang được đánh giá cao, vừa dành một phần cơ hội để thử các hành động khác.

Em đọc giá trị của mọi hành động, quyết định thăm dò hay tham lam, rồi chọn đều trong nhóm tương ứng. Nếu nhiều hành động cùng tốt nhất, em chia đều phần tham lam giữa chúng.

Cách này cho phép tiếp tục thử những hành động mà kết quả học hiện tại đánh giá thấp.

Trong bảng chạy tay, các hành động đã được ghi sẵn. Vì sao vẫn cần thông số thăm dò và nó có liên quan gì tới hai lượt này — **không rút ra được từ trang chiếu** `L07-4-07`.

#### Sarsa bán gradient — `L07-4-05`–`L07-4-09`

**Ý tưởng:** Dùng phần thưởng vừa nhận và giá trị của hành động thực sự được chọn tiếp theo để sửa ước lượng của hành động vừa thực hiện.

Em có thể kể lại thuật toán như sau.

1. Khởi tạo các tham số bằng không.
2. Bắt đầu lượt, quan sát trạng thái và chọn hành động có thăm dò.
3. Thực hiện hành động, nhận thưởng và quan sát trạng thái mới.
4. Nếu lượt chưa kết thúc, chọn trước hành động tiếp theo bằng các tham số hiện có.
5. Tính mục tiêu từ phần thưởng và giá trị của hành động vừa chọn trước. Nếu đã kết thúc thì chỉ dùng phần thưởng.
6. So sánh mục tiêu với giá trị đang ước lượng cho hành động vừa thực hiện.
7. Dùng sai số để điều chỉnh nhóm tham số của hành động vừa thực hiện.
8. Nếu tiếp tục lượt, thực hiện đúng hành động đã chọn trước. Lặp lại quá trình cho tới khi hết số lượt và trả về các tham số.

Em hiểu rằng sau nhiều lần sửa các ước lượng, tác tử có thể dùng chúng để lựa chọn hành động. So với Sarsa dạng bảng, mục tiêu vẫn như cũ nhưng nơi ghi kết quả đã thay đổi. So với TD(0) vừa học, em phải xét cả hành động kế tiếp.

Sau hai lượt, em tính được rằng tham số chậm lớn hơn tham số nhanh, nên chính sách tham lam chọn chậm ở cả hai trạng thái.

Những điều em chưa tự giải thích được:

- Vì sao gọi cập nhật này là **bán gradient** khi mục tiêu cũng phụ thuộc vào tham số — **không rút ra được từ trang chiếu** `L07-4-05`.
- Việc sửa một tham số làm hai giá trị hành động ở hai trạng thái thay đổi cụ thể thế nào — phải tự ghép `L07-4-02` với `L07-4-05`.
- Vì sao từ kết quả sau hai lượt lại chuyển sang một bộ tham số hoàn toàn khác ở trang hội tụ — **không rút ra được từ trang chiếu** `L07-4-09`.
- Vì sao chính sách cố định cho phép áp dụng kết quả TD(0), còn chính sách đang thay đổi có thể dao động — **không rút ra được từ trang chiếu** `L07-4-09`.

#### Các phương pháp được nhắc tới

- **Sarsa dạng bảng**, `L07-4-00`, `L07-4-05`, `L07-4-06`: em nhận ra đây là trường hợp riêng khi dùng đặc trưng chỉ thị của cặp. Cơ chế một lần cập nhật chỉ đổi đúng một ô chưa được minh họa trực tiếp.
- **Q-learning**, `L07-4-03`: em biết kết quả thử nghiệm trên Flappy Bird. Cách chạy thuật toán và sự khác biệt về mục tiêu so với Sarsa — **không rút ra được từ trang chiếu** `L07-4-03`.
- **Monte Carlo cho điều khiển**, `L07-4-11`: em biết đây là bài tập yêu cầu vận dụng. Cách thực hiện cụ thể — **không rút ra được từ trang chiếu** `L07-4-11`.

Hai trường hợp cuối phù hợp với vai trò giới thiệu ứng dụng và giao bài tập, nên tôi không tính việc thiếu lời giải thích thuật toán tại đây thành điểm trừ.

### 1.3. Các công thức chính

#### `L07-4-01` — Giá trị hành động tuyến tính

\[
\hat q(s,a,w)=w^\top x(s,a),
\qquad
\nabla_w\hat q(s,a,w)=x(s,a).
\]

Em hiểu rằng:

- \(s\) cho biết trạng thái đang xét, \(a\) là hành động đang cân nhắc.
- \(x(s,a)\) mô tả cặp trạng thái–hành động.
- \(w\) chứa các hệ số cần học.
- Tích vô hướng kết hợp đặc trưng với các hệ số để cho điểm hành động.
- Gradient cho biết giá trị dự đoán nhạy với từng tham số như thế nào. Đặc trưng của cặp cũng là hướng dùng khi cập nhật.

Kết quả được dùng để so sánh các hành động và tính sai số khi học.

#### `L07-4-02` — Đặc trưng của cặp

\[
x(s,a)=e_a\otimes x(s).
\]

Em hiểu từ bảng hình rằng mức nóng được đặt vào vị trí ứng với hành động đang xét.

Với hai tham số \((\tfrac58;-5)\), em có thể tính:

- Mát, chậm cho \(\tfrac58\).
- Mát, nhanh cho \(-5\).
- Nóng, chậm cho \(\tfrac54\).
- Nóng, nhanh cho \(-10\).

Mỗi cột ở hàng Nóng có giá trị gấp đôi hàng Mát.

Ý nghĩa tổng quát của phép \(\otimes\), cách xếp các khối khi một trạng thái có nhiều đặc trưng và vì sao các khối còn lại bằng không — **không rút ra được từ trang chiếu** `L07-4-02` nếu chỉ dựa vào định nghĩa bằng ký hiệu.

#### `L07-4-04` — Hiệu giá trị hai hành động

\[
\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)
=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Vế trái đo lợi thế của hành động nhanh so với chậm. Hiệu hai tham số quyết định dấu của lợi thế, còn mức nóng quyết định độ lớn.

Vì mức nóng ở cả hai trạng thái đều dương, thứ tự ưu tiên giữa hai hành động không thể đảo khi xe chuyển từ Mát sang Nóng.

Em có thể dùng kết quả đó để giải thích vì sao chính sách tối ưu đã nêu nằm ngoài lớp chính sách biểu diễn được. Trường hợp hiệu bằng không chưa được xử lý đầy đủ trên trang.

#### `L07-4-05`–`L07-4-07` — Mục tiêu và cập nhật Sarsa

\[
Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w),
\qquad
w\leftarrow w+\alpha\delta_t x(S_t,A_t).
\]

Em hiểu rằng:

- \(R_{t+1}\) là phần thưởng vừa nhận.
- \(\gamma\) giảm trọng số của phần giá trị tương lai.
- Giá trị của cặp kế tiếp ước lượng phần lợi ích còn lại nếu tiếp tục bằng hành động đã chọn.
- \(Y_t\) là giá trị dùng làm mục tiêu sửa dự đoán hiện tại.
- \(\delta_t\) là khoảng cách có dấu từ dự đoán hiện tại đến mục tiêu. Em suy ra điều này từ hàm cập nhật ở `L07-4-06`, nơi sai số lại được gọi là \(e\).
- \(\alpha\) điều khiển mức điều chỉnh.
- \(x(S_t,A_t)\) xác định tham số nào được điều chỉnh và điều chỉnh mạnh tới đâu.

Ở bước đầu, thưởng bằng 2, giá trị tiếp theo bằng 0 nên mục tiêu bằng 2. Tham số nhanh tăng lên \(\tfrac12\), tham số chậm giữ nguyên.

Ở dòng cuối lượt đầu, em phải tự tính thêm giá trị hiện tại bằng 2 mới hiểu vì sao mục tiêu \(-10\) lại cho sai số \(-12\). Phép trừ này không xuất hiện trong bảng.

#### `L07-4-06`, `L07-4-08` — Chi phí và bước học

\[
O(dm),\qquad
\lVert x(s,a)\rVert^2=\lVert x(s)\rVert^2.
\]

Em hiểu rằng phải tính điểm cho \(m\) hành động, mỗi điểm cần một tích vô hướng. Việc đặt đặc trưng vào một khối và điền không vào các khối khác giữ nguyên bình phương độ dài vector.

Từ đó nên tăng hay giảm bước học khi đặc trưng lớn hơn — **không rút ra được từ trang chiếu** `L07-4-08`.

#### `L07-4-09`, `L07-4-10` — Điểm cố định và tính nhất quán

Em biết cách kiểm tra các cặp số được cho. Nếu tham số chậm lớn hơn tham số nhanh thì chính sách tham lam luôn chọn chậm.

Vì vậy, nghiệm gần \((1{,}019;-0{,}885)\) phù hợp với giả thiết tham lam chọn chậm. Nghiệm gần \((-0{,}323;-3{,}082)\) không phù hợp với giả thiết tham lam chọn nhanh.

Tuy nhiên, cách lập phương trình cho các nghiệm, ý nghĩa của phân bố ghé cặp và mối liên hệ giữa nghiệm đó với cập nhật trung bình — **không rút ra được từ trang chiếu** `L07-4-09`–`L07-4-10`.

---

## 2. Nhận xét tổng thể

**Điểm mạnh nhất là ví dụ xe đua. Điểm yếu nhất là sự chuyển tiếp từ một lần cập nhật sang ý nghĩa dài hạn của thuật toán.**

Mạch này có một cơ hội sư phạm rất tốt. Chỉ với hai trạng thái và hai hành động, sinh viên có thể quan sát đồng thời ba điều:

- Một cập nhật có thể thay đổi giá trị của nhiều cặp.
- Đặc trưng dùng chung có thể khiến chính sách tối ưu không biểu diễn được.
- Một nghiệm của bài toán dự đoán trên cặp chưa chắc là điểm dừng của bài toán điều khiển.

Storyboard hiện đã có đủ dữ liệu để làm rõ cả ba điều. Tuy nhiên, sinh viên phải tự nối các bảng và công thức ở những trang cách nhau khá xa.

Tôi ưu tiên sửa `L07-4-04`, `L07-4-05`, `L07-4-07` và `L07-4-09`. Có thể thực hiện toàn bộ trong **12 trang hiện tại**, giữ nguyên 22 phút và không vượt trần 72 trang của bài.

## 3. Kiểm tra trình tự NT-RL-14 trên hai bài toán

Phần này đối chiếu `storyboard-chung.md`, `storyboard-mach.md` và `ghi-chu.md`. Các mạch ngoài mạch 4 chỉ có bản đồ chung, nên kết luận về chúng giới hạn ở thiết kế dự kiến, chưa xác nhận được toàn bộ chữ mặt trang.

### 3.1. Mạch mở đầu

- `L07-1-01` — Bìa đúng quy định, không có câu luận điểm.
- `L07-1-03`–`L07-1-04` — Có năm mục tiêu và sơ đồ hai bài toán, phù hợp với cấu trúc bài.
- `L07-1-05`–`L07-1-07` — Có giới hạn bảng tra, xe đua, đặc trưng mức nóng và bài toán dự đoán.
- `L07-1-08` — Có câu hỏi về sự lan truyền cập nhật.
- `L07-1-09` — Có ứng dụng và quy ước ghi nguồn.
- `L07-1-10` — Câu hỏi trung tâm đúng vai trò NT11.

**Điểm trừ — Mạch dẫn dắt, `L07-1-05`–`L07-1-07`, `L07-4-01`.** Bản đồ chung nói mạch mở đầu đặt cả hai bài toán, nhưng ánh xạ chi tiết chỉ xác định rõ trang định nghĩa bài toán dự đoán. Bài toán điều khiển xuất hiện đầy đủ lần đầu ở mạch 4.

Nên dùng `L07-1-07` để đặt cạnh nhau hai đích học bằng hai câu ngắn:

- Dự đoán học giá trị trạng thái dưới một chính sách cố định.
- Điều khiển học giá trị từng hành động để chọn hành động tốt.

Giữ định nghĩa đầy đủ tại `L07-4-01`. Như vậy sinh viên biết trước vì sao bài học có hai nửa.

**Điểm trừ — Mạch dẫn dắt, `L07-1-06`, `L07-2-10`.** Theo mục 1.8 của storyboard chung, hai lượt chỉ được giới thiệu ở `L07-2-10`. Điều này chưa khớp yêu cầu mạch mở đầu đặt ví dụ chung gồm cả hai lượt.

Có thể đặt hai dải chuyển trạng thái ngắn dưới hình xe đua ở `L07-1-06`, giữ xác suất chọn đều, hệ số chiết khấu và mức nóng. Dùng lại chính hai dải này khi bắt đầu chạy tay. Chưa cần đưa lợi tức hay phép cập nhật lên trang mở đầu.

### 3.2. Kiểm tra lần lượt mười bước

**1. Bài toán**

- Dự đoán tại `L07-1-05`, `L07-1-07`.
- Điều khiển tại `L07-4-01`.

Đủ vị trí. Cần giới thiệu sớm hơn mục đích điều khiển như nhận xét trên.

**2. Ví dụ chung**

- Dự đoán tại `L07-1-06`.
- Điều khiển tại `L07-4-02`.

Đúng hướng dùng lại ví dụ xe đua. Từ một đặc trưng trạng thái chuyển sang hai khối hành động là sự mở rộng tự nhiên của cùng cách tham số hóa.

**3. Ứng dụng thực tế có nguồn**

- Dự đoán tại `L07-1-09`.
- Điều khiển tại `L07-4-03`.

Đúng thứ tự. Ghi chú §1.3 và Tình huống 07.2 có nguồn tương ứng. Không cần chuyển toàn bộ thông tin thư mục lên mặt trang.

**4. Tính chất của bài toán**

- `L07-2-01`–`L07-2-07` đặt hàm tuyến tính, sự lan truyền, phân bố ghé, sai số giá trị và cực tiểu.
- `L07-4-04` đặt giới hạn của lớp chính sách tham lam.

Đúng vai trò. Tính chất ở mạch 4 rất đáng giữ vì nó giải thích một giới hạn mà tăng số lượt học cũng không khắc phục được.

**5. Ý tưởng kèm một cập nhật tính tay**

- `L07-2-08` có lợi tức \(\tfrac74\) và tham số mới \(\tfrac7{16}\).
- `L07-4-05` có mục tiêu 2 và tham số mới \((0;\tfrac12)\).

Đúng vị trí, đúng số. Mạch 4 cần bổ sung ý nghĩa của bán gradient và kết quả lan cập nhật.

**6. Thuật toán và chạy tay hiện dần**

- `L07-2-09` → `L07-2-10`.
- `L07-4-06` → `L07-4-07`.

Đúng trình tự liền nhau, có thủ tục con và hiện dần. Listing Sarsa với hai cột nằm trong giới hạn dòng.

**7. Cài đặt**

- `L07-2-11` và `L07-4-08`.

Đúng vị trí, không đưa mã chương trình lên mặt trang. Cần biến dòng về bước học ở `L07-4-08` thành một chỉ dẫn có thể thực hiện.

**8. Đánh giá**

- `L07-2-12`–`L07-2-14` có điểm hội tụ, ý tưởng chứng minh, chi phí và giới hạn.
- `L07-4-09` có điểm dừng và bảo đảm.

**Điểm trừ — Mạch dẫn dắt, `L07-4-06`, `L07-4-08`, `L07-4-09`.** Phần đánh giá Sarsa chưa hoàn tất vòng đầy đủ. Chi phí xuất hiện ở listing, độ chệch và phương sai của mục tiêu chưa được đánh giá. Quan hệ giữa điểm cố định TD và chính sách đang đánh giá còn thiếu.

Nên giữ giải thích chi phí tại trang cài đặt, dành phần đánh giá cho tính nhất quán, điều kiện hội tụ và đặc điểm của mục tiêu một bước.

**9. Cải tiến**

Hai vòng rút gọn được thiết kế đúng về cấu trúc.

- `L07-3-01`–`L07-3-10` đi từ việc Monte Carlo phải chờ bốn bước tới mục tiêu TD, thay đổi thuật toán, chạy tay và điểm cố định. Nghiệm \(-\tfrac{36}{35}\) và tỉ số sai số \(\tfrac{76}{75}\) khớp ghi chú.
- `L07-5-01`–`L07-5-08` đổi mục tiêu Sarsa thành mục tiêu cực đại, chạy tay, xét điểm dừng, phản ví dụ phân kỳ và bộ ba bất ổn.

**Điểm trừ — Mạch dẫn dắt, `L07-4-09` → `L07-5-01`.** Lý do chuyển sang Q-learning đã có trong bản đồ chung nhưng chưa xuất hiện rõ trên mặt trang mạch 4. Cặp số điểm dừng tự nó không cho sinh viên biết Sarsa đang học giá trị của chính sách nào.

Nên kết thúc phần đánh giá bằng câu:

> Sarsa ước lượng giá trị của chính sách đang thăm dò.

Đây là điểm xuất phát trực tiếp cho cải tiến ở mạch 5.

**10. Câu hỏi và bài tập**

- `L07-2-15`–`L07-2-16`.
- `L07-3-11`–`L07-3-12`.
- `L07-4-10`–`L07-4-11`.
- `L07-5-09`–`L07-5-11`.

Đúng vị trí. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối. `L07-4-11` không cần thêm lời giải.

Việc dùng xe leo núi làm đề bài vận dụng không phát sinh một ví dụ tính tay thứ hai.

### 3.3. Ranh giới kiến thức và giả thiết

Các điểm cần giữ chính xác khi dựng deck:

- `L07-2-02` — Giữ chữ **trường hợp riêng** cho cả dạng bảng và gộp trạng thái.
- `L07-3-02`–`L07-3-03` — Phân biệt bán gradient với gradient đầy đủ của sai số TD, đồng thời nói rõ hướng TD không phải gradient của \(\overline{\mathrm{VE}}\).
- `L07-3-06`–`L07-3-10` — Phân bố \(\mu\) phải thuộc về chính sách đang đánh giá khi phát biểu bảo đảm hội tụ.
- `L07-3-08` — Cận (9.14) dành cho nhiệm vụ tiếp diễn với phân bố dừng. Xe đua theo lượt chỉ dùng tỉ số đo được \(\tfrac{76}{75}\).
- `L07-4-09` — Chính sách cố định mới cho phép chuyển trực tiếp bảo đảm TD sang chuỗi các cặp, dưới các giả thiết tương ứng.
- `L07-5-04`–`L07-5-08` — Q-learning bán gradient không có bảo đảm hội tụ tổng quát. Phản ví dụ mảnh hai trạng thái trong Mệnh đề 07.28 là **TD(0) bán gradient học khác chính sách**. Cần ghi rõ đối tượng phản ví dụ để tránh sinh viên tưởng đang theo dõi một lần chạy Q-learning.
- `L07-5-07`–`L07-5-09` — Ba yếu tố cùng xuất hiện cho thấy khả năng phân kỳ. Chúng không đủ để kết luận mọi trường hợp đều phân kỳ.

Không cần định nghĩa lại các thuật toán dạng bảng hay khái niệm bước học đã có ở Bài 05–06.

---

## 4. Góp ý chi tiết cho mạch 4

### 4.1. `L07-4-00`–`L07-4-01` — Làm rõ việc chuyển từ dự đoán sang điều khiển

**Tiêu chí — Ý đồ của mạch, Mạch dẫn dắt.**

Trang tiêu đề đã đúng khuôn NT-RL-18, có bốn khóa kiến thức và không có dòng dẫn. Tuy nhiên, khóa thứ tư chứa nhiều tầng khái niệm chưa được nối với nhau.

Có thể rút thành bốn khóa:

- Giá trị hành động cho phép chọn mà không cần mô hình.
- Đặc trưng giới hạn chính sách tham lam.
- Sarsa dạng bảng là trường hợp riêng.
- Điểm dừng phải nhất quán với chính sách.

Tại `L07-4-01`, câu “Chọn theo \(\hat v\) cần xác suất chuyển \(p\)” đúng trong bối cảnh đang xét, nhưng sinh viên chưa nhìn thấy nguyên nhân.

**Hình đề xuất:** Hai nhánh từ cùng một trạng thái Mát.

- Nhánh trên chỉ có một giá trị trạng thái ở Mát. Hai mũi tên chậm và nhanh đi tới các trạng thái kế tiếp, xác suất trên cạnh bị che.
- Nhánh dưới có hai ô giá trị, một cho chậm và một cho nhanh. Dấu so sánh đặt giữa hai ô.
- Chú thích ngắn “Cần mô hình” và “So sánh trực tiếp”.

Chỉ cần hình cấu trúc, chưa cần số mới.

Câu nối có thể đổi thành:

> Giá trị trạng thái chưa cho biết hành động nào tốt hơn khi không biết mô hình.

Điều này giúp sinh viên tự giải thích nhu cầu về giá trị của cặp trước khi gặp công thức.

### 4.2. `L07-4-02` — Giải thích đặc trưng cặp bằng thao tác đặt vào khối

**Tiêu chí — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**

Đây là trang quan trọng nhất về biểu diễn. Ký hiệu tích Kronecker \(\otimes\) đang gánh phần giải thích mà hình có thể làm tốt hơn.

**Hình đề xuất:** Giữ bảng hai hàng, hai cột, bổ sung cấu trúc bên trong từng ô.

- Cột chậm có tiêu đề \(w_{\mathrm{ch}}=\tfrac58\), cột nhanh có tiêu đề \(w_{\mathrm{nh}}=-5\).
- Hàng Mát có hai vector \((1;0)\), \((0;1)\), bên dưới là kết quả \(\tfrac58\), \(-5\).
- Hàng Nóng có hai vector \((2;0)\), \((0;2)\), bên dưới là kết quả \(\tfrac54\), \(-10\).
- Viền đậm quanh thành phần đang hoạt động, thành phần bằng không dùng nền nhạt.
- Một đường nối dọc mỗi cột cho thấy hai ô dùng chung tham số.

Câu định nghĩa nên giải thích thao tác:

> Khối của hành động chứa đặc trưng trạng thái. Các khối khác bằng không.

Giữ công thức \(e_a\otimes x(s)\) cạnh hình và giải thích \(e_a\) tại lần dùng đầu.

**Điểm trừ về khung khái niệm — `L07-4-02`–`L07-4-04`.** Phi ví dụ \(\pi_1\) là phi ví dụ tốt cho lớp chính sách tham lam đạt được, nhưng nó không phải phi ví dụ của định nghĩa đặc trưng xếp theo khối.

Có thể bổ sung trong hình một cặp đối chiếu nhỏ cho cùng hành động nhanh ở Nóng:

- Đúng: \((0;2)\).
- Sai: \((1;2)\).

Vector sai chỉ vi phạm thuộc tính khối còn lại phải bằng không. Dùng dấu gạch ở thành phần thừa và giữ nguyên các yếu tố khác.

Đặt phi ví dụ này ngay trên hình `L07-4-02`, trước ứng dụng `L07-4-03`. Như vậy vừa phục vụ khung khái niệm vừa giữ nguyên thứ tự NT-RL-14.

Câu hệ quả hiện tại cũng cần viết đủ nghĩa:

> Bảng \(Q\) là trường hợp riêng khi dùng đặc trưng chỉ thị của cặp.

### 4.3. `L07-4-03` — Cho sinh viên biết ứng dụng đang quyết định điều gì

**Tiêu chí — Ý đồ của mạch, Trực quan hóa.**

Bảng hiện tại cho biết tên hệ thống, thuật toán và kích thước đặc trưng. Sinh viên vẫn chưa hình dung hành động của tác tử trong từng hệ thống.

Các cụm “DRAM”, “ô xếp”, “32 lưới”, “bốn khối” cùng xuất hiện khiến trang đưa vào nhiều thuật ngữ hơn mức cần thiết.

Nên thay cột đặc trưng kỹ thuật bằng cột hành động:

- Bộ điều khiển bộ nhớ chọn lệnh cần thực hiện.
- Trong Flappy Bird, tác tử quyết định vỗ cánh hay không.

Nếu giữ DRAM, cần giải thích đây là bộ nhớ truy cập ngẫu nhiên động ở lần dùng đầu. Có thể dùng trực tiếp “bộ điều khiển bộ nhớ” để tiết kiệm chữ.

**Hình đề xuất:** Ba thanh ngang so sánh số ống vượt qua, cùng gốc 0.

- Sarsa đạt \(38{,}04\).
- Luật viết tay đạt \(34{,}30\).
- Q-learning đạt \(28{,}86\).

Chú thích cần cho biết đây là **trung bình 100 lượt kiểm tra của một lần chạy**. Thông tin này quan trọng hơn \(d=771\) đối với sinh viên đang học ý tưởng điều khiển.

Nguồn trong ghi chú phù hợp với nội dung dự kiến:

- İpek và cộng sự (2008), dẫn theo Sutton và Barto (2018), §16.4.
- Notebook Flappy Bird, Tình huống 07.2 của ghi chú.

Cần tránh tạo ấn tượng rằng thí nghiệm này chứng minh Sarsa luôn tốt hơn Q-learning.

### 4.4. `L07-4-04` — Sửa trường hợp đồng hạng và biến công thức thành hình so sánh

**Tiêu chí — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Mạch dẫn dắt.**

Đây là chỗ cần sửa về nội dung trước khi dựng deck.

Mặt trang hiện kết luận rằng vì \(x(s)>0\), chính sách tham lam chỉ có thể luôn chậm hoặc luôn nhanh. Kết luận này thiếu trường hợp \(w_{\mathrm{ch}}=w_{\mathrm{nh}}\).

Theo quy tắc đồng hạng của `L07-4-08`, trường hợp này cho chính sách chọn đều. Nó xuất hiện ngay khi khởi tạo và trong bảng điểm cố định `L07-4-09`.

**Cách trình bày đề xuất:**

Giữ công thức hiệu hai giá trị. Dưới công thức, vẽ ba hàng ứng với ba quan hệ giữa hai tham số.

- Chậm lớn hơn nhanh → Mát chọn chậm, Nóng chọn chậm.
- Nhanh lớn hơn chậm → Mát chọn nhanh, Nóng chọn nhanh.
- Hai tham số bằng nhau → cả hai trạng thái chọn đều.

Hiện thêm hàng đối chiếu cuối:

- Chính sách tối ưu \(\pi_1\) → Mát chọn nhanh, Nóng chọn chậm.

Đánh dấu ở hàng cuối đúng chỗ thứ tự ưu tiên bị đảo.

Có thể dùng lại số từ `L07-4-02` để minh họa trên hình:

\[
-5-\tfrac58=-\tfrac{45}{8},
\qquad
-10-\tfrac54=-\tfrac{45}{4}.
\]

Hai hiệu cùng âm giúp sinh viên thấy ngay độ lớn thay đổi nhưng dấu giữ nguyên.

Câu kết nên là:

> Mức nóng dương giữ nguyên thứ tự hai hành động ở cả hai trạng thái.

Với hình này, sinh viên có thể tự chứng minh giới hạn biểu diễn mà không cần thêm một trang chứng minh.

### 4.5. `L07-4-05` — Cho thấy một lần cập nhật tác động tới những đâu

**Tiêu chí — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Đây là trang nên đầu tư nhiều nhất cho trực giác.

Cập nhật đầu tiên hiện đúng, nhưng trường hợp khởi tạo bằng không làm mục tiêu và sai số đều bằng 2. Sinh viên dễ tưởng hai đại lượng này giống nhau.

Nên viết rõ sai số trong công thức cập nhật bằng cách thay phần \(\delta_t\) đơn lẻ:

\[
Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w),
\quad
w\leftarrow w+\alpha
\underbrace{[Y_t-\hat q(S_t,A_t,w)]}_{\delta_t}x(S_t,A_t).
\]

Dòng thay số giữ một lần cập nhật như hiện tại, nhưng để lộ phép trừ:

\[
Y_0=2+\tfrac12\cdot0=2,\qquad
w=(0;0)+\tfrac14(2-0)(0;1)=(0;\tfrac12).
\]

**Hình đề xuất:** Dùng lại bảng hai hàng, hai cột ở `L07-4-02`, đặt các giá trị trước và sau ngay trong từng ô.

- Mát, nhanh từ \(0\) thành \(\tfrac12\).
- Nóng, nhanh từ \(0\) thành \(1\).
- Hai ô chậm giữ nguyên \(0\).

Đặt viền đậm quanh ô Mát, nhanh để chỉ cặp vừa được cập nhật. Nối dọc sang ô Nóng, nhanh bằng mũi tên ghi “Chung tham số”.

Sinh viên sẽ thấy một lần cập nhật ở Mát đã thay đổi cả giá trị ở Nóng, dù hành động kế tiếp được chọn tại Nóng là chậm.

Hai câu có thể thay phần dẫn và trực quan hiện tại:

> Giữ mục tiêu cố định khi lấy gradient.

> Một tham số đổi làm cả cột giá trị đổi.

Để giữ trần mật độ, dùng hình nhỏ với số và nhãn ngắn, bỏ những dòng giải thích trùng công thức.

**Điểm trừ bổ sung — `L07-4-05`.** Storyboard chung §1.5 dự kiến trang này nêu Sarsa dạng bảng là trường hợp riêng, nhưng mặt trang thực tế chưa có câu đó. Có thể đưa quan hệ này vào câu nối của listing `L07-4-06` hoặc hoàn thiện ở `L07-4-02` thay vì thêm chữ vào trang công thức.

### 4.6. `L07-4-06` — Làm nổi bật thứ tự chọn trước, cập nhật sau

**Tiêu chí — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Listing đã có cấu trúc tốt. Việc tách `MỤC-TIÊU-SARSA` và `CẬP-NHẬT-GRADIENT` cho thấy phần nào được tái sử dụng.

Điều cần sửa là sự chú ý của người học đang tập trung vào hai dòng đổi, trong khi thao tác dễ làm sai nhất nằm ở dòng 2.3.

**Đề xuất:**

- Giữ nền vàng cho dòng 2.4 và 2.5.
- Dùng một đường nối có mũi tên từ hành động được chọn ở dòng 2.3 tới vị trí thực hiện ở vòng kế tiếp.
- Gạch chân cùng một \(A_{t+1}\) ở hai vị trí.
- Dùng chú thích “Dùng lại hành động đã chọn”.

Cách này giải thích được vì sao không được chọn lại sau khi cập nhật.

Ba chỉnh sửa nhỏ khác:

1. Thống nhất \(e\) và \(\delta_t\) bằng chú thích trong hàm cập nhật.
2. Giải thích \(K\) là số lượt, \(L\) là giới hạn số bước mỗi lượt, đồng thời làm rõ lịch bước học và thăm dò là đầu vào.
3. Khi trạng thái kế tiếp kết thúc, gán giá trị rỗng cho hành động kế tiếp trước khi truyền vào hàm mục tiêu. Hiện tại dòng 2.4 có thể được đọc như đang dùng một biến chưa được gán.

Có thể thực hiện bằng chú thích và một dòng mã giả bổ sung, vẫn trong trần 14 dòng mỗi cột.

### 4.7. `L07-4-07` — Biến bảng số thành quá trình có thể theo dõi

**Tiêu chí — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**

Tôi đã tính lại cả bảy dòng bằng phân số. **Toàn bộ mục tiêu, sai số và tham số mới trong storyboard đều đúng.**

Vấn đề là bảng hiện tại cho sinh viên thấy kết quả của nhiều phép biến đổi nhưng chưa giúp họ nhận ra phép biến đổi quan trọng nhất ở mỗi hàng.

Nên giữ bảy hàng hiện dần và tám lần bấm như thiết kế. Không cần thêm cột rộng. Chỉ cần thay nội dung một số ô bằng phép tính ngắn.

**Các thời điểm nên nhấn mạnh:**

- **Lượt 1, \(t=0\).** Tô thành phần nhanh của tham số mới, đồng bộ với hình `L07-4-05`.
- **Lượt 1, \(t=1\).** Hiện trực tiếp \(\tfrac14\cdot\tfrac54\cdot2=\tfrac58\) trong ô cập nhật chậm. Đây là lần đầu đặc trưng có giá trị 2 tác động tới độ lớn cập nhật.
- **Lượt 1, \(t=2\).** Cho thấy tại Nóng, hành động chậm có giá trị \(\tfrac54\), hành động nhanh có giá trị \(1\), nhưng mục tiêu vẫn dùng \(1\) vì hành động nhanh đã được chọn. Đây là dữ kiện mở đường tốt nhất cho mạch 5.
- **Lượt 1, \(t=3\).** Hiện \(-10-2=-12\) trong cột sai số, rồi cho thấy tham số nhanh trở thành \(-5\).
- **Lượt 2, \(t=0\).** Nhấn rằng tham số đầu lượt được giữ từ lượt trước.

Một chi tiết rất đáng khai thác ở lượt 1, \(t=1\) là hành động nhanh tại Mát đã được chọn trước khi tham số chậm tăng từ 0 lên \(\tfrac58\). Sau cập nhật, thứ tự hai hành động đã đảo. Thuật toán vẫn phải thực hiện hành động nhanh đã chọn.

Đó là minh họa trực tiếp nhất cho dòng 2.3 của listing.

Câu dẫn nên nói rõ vai trò của dữ liệu đã ghi:

> Hai lượt đã ghi đều có thể xảy ra khi tác tử thăm dò.

Với \(\varepsilon=\tfrac12\), mỗi hành động có xác suất ít nhất \(\tfrac14\). Có thể thể hiện xác suất này bằng một hình thanh nhỏ cạnh dòng dẫn thay cho phần giải thích dài.

### 4.8. `L07-4-08` — Biến các lưu ý thành quyết định cài đặt

**Tiêu chí — Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán.**

Dòng “Bước học theo \(\lVert x(s,a)\rVert^2=\lVert x(s)\rVert^2\)” mới nêu một đẳng thức. Sinh viên chưa biết chọn bước học thế nào.

Theo Nhận xét 07.11 và 07.24, nguyên tắc thực hành là điều chỉnh bước học theo nghịch đảo của bình phương chuẩn trung bình.

Có thể viết lại bốn ý:

- Tính một tích vô hướng cho mỗi hành động.
- Chia đều phần tham lam khi đồng hạng.
- Khi kết thúc thật, mục tiêu chỉ gồm phần thưởng.
- Đặc trưng càng lớn, nên chọn bước học càng nhỏ.

Đặt công thức hướng dẫn bên dưới mục cuối nếu còn chỗ:

\[
\alpha=\frac{c}{\mathbb E\lVert x(S,A)\rVert^2},
\qquad c>0\text{ nhỏ}.
\]

Đây là chỉ dẫn thực hành về thang bước học, cần phân biệt với lịch bước học dùng trong định lý hội tụ.

Nếu muốn giữ liên hệ trực tiếp với ví dụ, có thể thay công thức hướng dẫn bằng hình hai mức tác động của cùng bước học:

\[
\alpha x(\mathrm M)^2=\tfrac14,
\qquad
\alpha x(\mathrm N)^2=1.
\]

Tôi ưu tiên phương án thứ hai cho mạch này. Nó giải thích ngay vì sao lần cập nhật cuối ở Nóng đưa giá trị dự đoán đến đúng \(-10\), đồng thời giúp sinh viên hiểu kết quả \(-5\) lặp lại ở cuối hai lượt.

### 4.9. `L07-4-09` — Giải thích điểm dừng bằng vòng kiểm tra nhất quán

**Tiêu chí — Ý đồ của mạch, Hiểu trực quan thuật toán, Mạch dẫn dắt, Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Đây là trang yếu nhất của mạch.

Sinh viên vừa thấy kết quả sau hai lượt là

\[
w=(\tfrac3{32};-5).
\]

Sang trang đánh giá, họ gặp ngay

\[
w\approx(1{,}019;-0{,}885).
\]

Hai cặp tham số đều dẫn đến chính sách tham lam luôn chậm, nhưng xuất phát từ hai việc khác nhau. Một bên là kết quả chạy hữu hạn với bước học hằng, bên kia là nghiệm của phương trình cập nhật trung bình dưới một chính sách giả định.

Storyboard chưa cho sinh viên chiếc cầu nối giữa chúng.

#### Hình đề xuất

Thay bảng bốn cột hiện tại bằng sơ đồ kiểm tra từ trái sang phải, gồm hai hàng.

**Hàng thứ nhất**

- Giả sử tham lam luôn chậm.
- Chính sách thăm dò chọn chậm với xác suất \(\tfrac34\), nhanh với xác suất \(\tfrac14\).
- Điểm cố định TD trên cặp là \((1{,}019;-0{,}885)\).
- So sánh hai tham số cho lại tham lam luôn chậm.

Nối kết quả về giả thiết ban đầu bằng mũi tên vòng và ghi “Nhất quán”.

**Hàng thứ hai**

- Giả sử hai hành động đồng hạng.
- Chính sách chọn đều.
- Điểm cố định TD là \((\tfrac{67}{245};-\tfrac{571}{245})\).
- So sánh hai tham số cho tham lam luôn chậm.

Mũi tên vòng bị ngắt, ghi “Không nhất quán”.

Giữ trường hợp tham lam luôn nhanh cho câu hỏi ở `L07-4-10`.

#### Dòng toán cần có trên trang

\[
\mathbb E_{\mu}[\delta_t x(S_t,A_t)]
=\mathbf c-\mathbf Aw=0
\quad\Longleftrightarrow\quad
\mathbf Aw=\mathbf c.
\]

Đây là kết quả đã học ở mạch 3 được dùng lại cho cặp trạng thái–hành động. Phải nói rõ \(\mu\) là phân bố ghé cặp của chính sách cố định đang được đánh giá.

Không cần đưa toàn bộ phép tính ma trận của Ví dụ 07.16 lên trang. Có thể lấy một hệ cụ thể làm dữ kiện thay số nếu chọn phương án trang so sánh dưới đây.

#### Bảo đảm cần phân biệt

- Khi chính sách cố định và dữ liệu theo chính sách, áp dụng kết quả TD tuyến tính trên chuỗi các cặp với các giả thiết hội tụ tương ứng.
- Khi chính sách đổi theo tham số, có thể xảy ra dao động. Việc tìm được nghiệm nhất quán chưa chứng minh dãy tham số hội tụ đến nghiệm đó.

Cần tránh để người học hiểu rằng giữ \(\varepsilon\) cố định đồng nghĩa với giữ chính sách cố định.

#### Cách bố trí để không vượt mật độ

Có thể đổi tiêu đề thành **“So sánh các điểm cố định TD trên cặp”**, giữ vai trò trang đánh giá, dùng trần 80 âm tiết của trang so sánh.

Dành diện tích cho sơ đồ hai hàng, một phương trình trung bình và các câu ngắn về bảo đảm. Chuyển giải thích chi phí sang `L07-4-08`.

Phần chệch–phương sai có thể gói trong một nhận xét ngắn:

> Mục tiêu một bước có thể chệch do ước lượng tiếp theo, nhưng chỉ lấy mẫu một chuyển.

Câu này liên hệ được với phân tích mục tiêu TD đã học mà không khẳng định phương sai luôn nhỏ hơn trong mọi bài toán.

Câu cuối nên nêu đích học của Sarsa để chuẩn bị cho mạch 5.

### 4.10. `L07-4-10` — Giữ câu hỏi, chỉnh cách hỏi về điểm dừng

**Tiêu chí — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Câu hỏi hiện tại tốt vì đưa ra một nghiệm mới và buộc sinh viên vận dụng điều kiện nhất quán. Các phương án nhiễu có ý nghĩa.

Cụm “Sarsa dừng ở đó?” có thể khiến người học lẫn giữa điểm dừng của hướng cập nhật trung bình và việc chương trình dừng chạy.

Đề xuất:

> **Câu hỏi:** Với \(\varepsilon=\tfrac12\), nghiệm TD quanh chính sách luôn nhanh là \((-0{,}323;-3{,}082)\). Đây có phải điểm dừng nhất quán?

Giữ ba phương án.

Phần hiện lời giải nên cho thấy phép so sánh trực tiếp:

\[
-0{,}323>-3{,}082
\quad\Longrightarrow\quad
\pi_{\mathrm{ch}}\ne\pi_{\mathrm{nh}}.
\]

> **Lời giải:** B. Nghiệm cho chính sách luôn chậm, trái với giả thiết luôn nhanh.

Nếu còn chỗ, giữ giải thích rằng bước học không làm thay đổi nghiệm của hệ phương trình.

### 4.11. `L07-4-11` — Giữ nguyên vai trò bài tập vận dụng

Bài tập phù hợp vì buộc người học suy nghĩ về phần nào của Sarsa có thể tái sử dụng cho Monte Carlo.

Không nên đưa lời giải lên mặt trang. Có thể chỉnh câu mở đầu thành câu đủ nghĩa và giới thiệu rõ bài toán:

> Trong bài toán xe leo núi (mountain car), xe phải lùi lấy đà để lên đỉnh. Mỗi bước nhận thưởng \(-1\).

Giữ ba yêu cầu của đề bài và thông tin ba mức ga. Không cần dựng thêm bảng tính tay cho ví dụ này.

---

## 5. Kiểm tra số liệu và tính nhất quán với ghi chú

### Các kết quả đã kiểm tra lại

- `L07-4-02` — Bốn giá trị hành động đúng với đặc trưng mức nóng và hai tham số đã cho.
- `L07-4-05` — Cập nhật đầu tiên đúng.
- `L07-4-07` — Cả bảy hàng chạy tay đúng, kết quả cuối là \((\tfrac3{32};-5)\).
- `L07-4-09` — Nghiệm quanh chính sách luôn chậm đúng với hệ của Ví dụ 07.16:

\[
\begin{pmatrix}
3/4&-1/8\\
-15/128&43/128
\end{pmatrix}w
=
\begin{pmatrix}
7/8\\-5/12
\end{pmatrix}.
\]

Nghiệm chính xác là

\[
w=\left(\frac{743}{729};-\frac{215}{243}\right)
\approx(1{,}019;-0{,}885).
\]

- `L07-4-09` — Nghiệm dưới chính sách chọn đều \((\tfrac{67}{245};-\tfrac{571}{245})\) đúng.
- `L07-4-10` — Nghiệm quanh chính sách luôn nhanh xấp xỉ \((-0{,}323;-3{,}082)\) đúng. Đáp án B đúng.
- `L07-5-01` — Phép đối chiếu dự kiến giữa mục tiêu Sarsa \(\tfrac52\) và mục tiêu Q-learning \(\tfrac{21}8\) đúng.

Như vậy, vấn đề chính nằm ở đường giải thích các con số, đặc biệt tại `L07-4-09`, cùng với trường hợp đồng hạng bị bỏ sót tại `L07-4-04`.

## 6. Mật độ, văn phong và khả năng dựng trang

**Tiêu chí — Mạch dẫn dắt, Trực quan hóa.**

Storyboard chung đã chạm trần 72 trang. Không cần thêm trang cho các sửa đổi trên.

Một số điểm cần xử lý khi chuyển từ storyboard sang deck:

- `L07-4-01` — Mặt trang hiện có nhiều hơn bốn biểu thức nội dòng nếu đếm riêng từng lần xuất hiện. Có thể bỏ ký hiệu \(p\) khỏi câu dẫn khi hình đã thể hiện mô hình bị che.
- `L07-4-02` — “Mỗi hành động một khối tham số” và câu hệ quả đang ở dạng cụm rút gọn. Nên viết thành câu đầy đủ.
- `L07-4-04` — “Mỗi cột của bảng \(\hat q\) một tham số” nên sửa thành “Mỗi cột dùng chung một tham số.”
- `L07-4-05` — Dòng “chỉ khối của hành động đã chọn đổi” nên nói rõ hành động vừa thực hiện, vì trang đồng thời có hành động kế tiếp đã chọn.
- `L07-4-06` — Việc chuyển chi phí sang trang cài đặt giúp giảm số ký hiệu nội dòng, đồng thời dành chỗ giải thích đầu vào.
- `L07-4-07` — Nên giữ bảng làm hình chính, không chèn thêm một bảng lớn bên cạnh. Dùng phép thay số trong chính các ô hiện có.
- `L07-4-08` — Dùng các câu chỉ dẫn đủ nghĩa, tránh dòng mở đầu “Khi viết thành chương trình” đứng riêng.
- `L07-4-09` — Đổi sang bố cục so sánh để đủ chỗ cho điều kiện hội tụ và ý nghĩa của nghiệm.

Chưa có deck HTML và các SVG thực tế trong bộ tệp được cung cấp, nên chưa thể xác nhận số âm tiết sau khi dựng, chiều rộng bảng, mức độ đọc được của từng nhãn hình hay trung vị toàn deck. Tôi không tính các rủi ro trình bày chưa kiểm chứng ấy thành lỗi đã xảy ra.

## 7. Thứ tự ưu tiên chỉnh sửa

**Ưu tiên cao nhất**

1. `L07-4-04` — Bổ sung trường hợp đồng hạng.
2. `L07-4-09` — Nối điểm cố định TD trên cặp với chính sách sinh dữ liệu, giải thích tính nhất quán và giới hạn bảo đảm.
3. `L07-4-05` — Hiện phép trừ tạo sai số và sự thay đổi đồng thời của hai ô cùng cột.
4. `L07-4-07` — Làm rõ hành động được chọn trước khi cập nhật và được dùng lại sau cập nhật.

**Ưu tiên tiếp theo**

5. `L07-4-02` — Diễn giải phép ghép khối và thêm phi ví dụ đúng đối tượng.
6. `L07-4-08` — Cho sinh viên biết cách điều chỉnh bước học.
7. `L07-4-03` — Thay chi tiết kỹ thuật ít được sử dụng bằng quyết định thực tế và bối cảnh của số liệu.
8. `L07-1-06`–`L07-1-07` — Giới thiệu sớm hai lượt và hai đích học.

Sau các chỉnh sửa này, câu chuyện mà sinh viên có thể tự kể sẽ đầy đủ hơn:

> Muốn chọn hành động khi chưa biết mô hình, tác tử học giá trị của từng cặp. Đặc trưng dùng chung giúp một lần học tác động tới nhiều cặp, đồng thời giới hạn chính sách biểu diễn được. Sarsa sửa các giá trị theo hành động thực sự được chọn. Vì chính sách chọn hành động cũng phụ thuộc vào các giá trị đang học, điểm dừng phải tái tạo đúng chính sách đã sinh ra nó.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào cần phá vỡ luật cố định của học phần mới sửa được.

Tôi không trừ điểm vì trang tiêu đề mạch thiếu câu dẫn, vì bài tập `L07-4-11` không có lời giải trên mặt trang, vì vòng cải tiến không có trang cài đặt riêng, hay vì `L07-1-10` chỉ chứa câu hỏi trung tâm. Đây đều là các lựa chọn đúng quy định.

## 9. Bảng điểm

Điểm dưới đây dành cho **storyboard mạch 4 hiện tại**, trước khi áp dụng các đề xuất. Tiêu chí Mạch dẫn dắt có tính đến các chỗ nối với trình tự chung của hai bài toán.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Thấy nhu cầu dùng giá trị hành động, nhưng `L07-4-09` chưa giúp tự kể vì sao Sarsa cần được cải tiến. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 — Kể được các bước và mục đích cập nhật, nhưng `L07-4-05` chưa làm rõ việc giữ mục tiêu cố định và tác động lên cả cột. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8 — Vòng Sarsa đúng thứ tự chính, còn thiếu phần đánh giá và bước nối từ chạy tay tới điểm dừng ở `L07-4-07`–`L07-4-09`. |
| Trực quan hóa | 7,5 | Mốc 7–8 — Hình đặc trưng và bảng hiện dần mang ý chính, nhưng quá trình lan cập nhật và kiểm tra nhất quán tại `L07-4-05`, `L07-4-09` vẫn phải hình dung từ chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8 — Các phép tính tay đúng và dùng chung ví dụ, nhưng nguồn gốc các nghiệm tại `L07-4-09` và vai trò của chuẩn đặc trưng tại `L07-4-08` chưa được nối đầy đủ. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7 — Công thức hiệu ở `L07-4-04` cho lý do rõ nhưng thiếu đồng hạng, còn kết quả hội tụ ở `L07-4-09` thiếu lập luận chuyển từ TD sang chuỗi cặp. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 — Thấy đặc trưng sinh ra cập nhật theo khối và mục tiêu sinh ra listing, nhưng lý do chọn trước rồi dùng lại hành động ở `L07-4-06` chưa được minh họa bằng lượt chạy. |
