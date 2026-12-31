# Nhận xét của Codex: storyboard mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 17 trang (L07-5-00, L07-5-11, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-01, L07-5-04, L07-4-09, L07-4-05, L07-5-02, L07-4-06, L07-3-04, L07-5-03, L07-5-10, L07-6-03).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-5-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý storyboard Bài 07 – Mạch 5
## Q-learning bán gradient và bộ ba bất ổn

**Phạm vi đánh giá:** `L07-5-00`–`L07-5-11`, gồm 12 trang dự kiến trong 20 phút. Phần kiểm tra trình tự toàn bài dựa trên `storyboard-chung.md`. Phần kiểm tra kiến thức và phép tính đối chiếu với `ghi-chu.md`.

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung trong mục **Mặt trang** và hình dự kiến của mạch 5. Tôi giả định sinh viên đã học Bài 05–06 và các mạch trước của Bài 07, nhưng không sử dụng lời giải thích dành riêng cho người giảng.

### 1.1. Ý đồ của phần này

Sarsa học giá trị của chính sách còn thăm dò, trong khi em muốn sử dụng dữ liệu thăm dò để học giá trị của chính sách tham lam. Q-learning bán gradient thực hiện việc đó bằng cách lấy giá trị hành động tốt nhất ở trạng thái kế tiếp. Tuy nhiên, khi dùng chung tham số giữa các trạng thái, cách học này có thể gặp bất ổn, nên em cần nhận biết ba yếu tố liên quan đến nguy cơ phân kỳ.

Em thấy được điểm đầu và điểm cuối của mạch. Tuy nhiên, vì sao đang học Q-learning để điều khiển xe đua lại chuyển sang TD(0) để dự đoán trên hai trạng thái, và phản ví dụ ấy cho phép kết luận chính xác điều gì về Q-learning, **không rút ra được từ trang chiếu** `L07-5-04`–`L07-5-05`.

### 1.2. Các phương pháp và thuật toán

#### A. Sarsa bán gradient – phương pháp làm mốc so sánh

`L07-5-01`–`L07-5-03`

**Ý tưởng trong một câu:** Sarsa dùng giá trị của hành động thực sự được chọn tiếp theo để sửa giá trị của hành động vừa thực hiện.

Em kể lại cách chạy như sau.

1. Quan sát trạng thái và thực hiện hành động đã chọn.
2. Nhận phần thưởng, quan sát trạng thái mới.
3. Chọn hành động kế tiếp theo chính sách còn thăm dò.
4. Dùng giá trị của hành động đó cùng phần thưởng vừa nhận để lập mục tiêu.
5. Điều chỉnh tham số và tiếp tục với hành động đã chọn.

Cách này giúp em học giá trị gắn với chính sách đang sinh dữ liệu. Nếu chính sách đôi khi chọn một hành động kém hơn để thăm dò, mục tiêu cũng phản ánh lựa chọn ấy.

Ở lượt đầu, khi xe chuyển từ Mát sang Nóng, Sarsa dùng giá trị của hành động nhanh mà xe sẽ thực hiện. Em thấy mục tiêu của nó nhỏ hơn mục tiêu của Q-learning.

Điểm em chưa kể được là vì sao Sarsa lại dừng ở một giá trị cụ thể và trong điều kiện nào nó thực sự hội tụ. **Không rút ra được từ trang chiếu** `L07-5-01`. Câu mở đầu khiến em hiểu rằng Sarsa luôn hội tụ khi còn thăm dò.

#### B. Q-learning bán gradient

`L07-5-01`–`L07-5-04`

**Ý tưởng trong một câu:** Xe vẫn được phép thăm dò, nhưng khi tính mục tiêu, thuật toán sử dụng giá trị lớn nhất trong các hành động có thể chọn ở trạng thái kế tiếp.

Em kể lại cách chạy như sau.

1. Khởi tạo các tham số bằng không.
2. Bắt đầu một lượt và quan sát trạng thái đầu.
3. Chọn hành động theo chính sách ε-tham lam rồi thực hiện.
4. Nhận phần thưởng và quan sát trạng thái kế tiếp.
5. Nếu lượt kết thúc, dùng phần thưởng làm mục tiêu.
6. Nếu lượt chưa kết thúc, tính giá trị của từng hành động ở trạng thái mới, lấy giá trị lớn nhất, chiết khấu rồi cộng với phần thưởng.
7. Dùng độ chênh giữa mục tiêu và ước lượng hiện tại để sửa tham số.
8. Nếu còn được đi tiếp, chọn hành động mới bằng tham số vừa sửa.
9. Lặp lại qua các lượt và trả về tham số cuối cùng.

Em hiểu vì sao phương pháp này đáp ứng nhu cầu ban đầu. Dữ liệu vẫn đến từ việc thăm dò, còn mỗi mục tiêu được tính theo lựa chọn tốt nhất mà hàm giá trị hiện tại cho biết.

Điểm khác Sarsa nằm ở hai việc.

- Q-learning không cần biết trước hành động kế tiếp để tính mục tiêu.
- Hành động kế tiếp được chọn sau khi cập nhật tham số.

Trên xe đua, hai phương pháp bắt đầu cho tham số khác nhau ở lần cập nhật thứ ba. Sau hai lượt, cả hai đều cho chính sách tham lam chọn chậm, mặc dù tham số khác nhau.

Em còn ba chỗ chưa tự giải thích được.

- Vì sao lấy giá trị của hành động chậm ở trạng thái Nóng nhưng lại sửa tham số của hành động nhanh? **Không rút ra được từ trang chiếu** `L07-5-01`.
- Vì sao hai cột tham số vừa tách nhau lại bằng nhau ngay ở hàng tiếp theo? **Không rút ra được từ trang chiếu** `L07-5-03`.
- Làm thế nào từ bảy lần cập nhật đi đến hai điểm cố định trong bảng? **Không rút ra được từ trang chiếu** `L07-5-04`.

#### C. TD(0) bán gradient khi học khác chính sách

`L07-5-05`–`L07-5-06`, `L07-5-10`–`L07-5-11`

**Ý tưởng trong một câu:** Em dùng ước lượng ở trạng thái kế tiếp để sửa ước lượng ở trạng thái hiện tại, nhưng chỉ một loại chuyển được phép cập nhật.

Em kể lại thí nghiệm như sau.

1. Hai trạng thái dùng chung một tham số.
2. Giá trị trạng thái thứ hai luôn gấp đôi giá trị trạng thái thứ nhất.
3. Mỗi khi đi từ trạng thái thứ nhất sang trạng thái thứ hai, em nhận phần thưởng bằng không.
4. Em lấy giá trị đã chiết khấu của trạng thái thứ hai làm mục tiêu cho trạng thái thứ nhất.
5. Khi mục tiêu lớn hơn ước lượng hiện tại, em tăng tham số.
6. Việc tăng tham số đồng thời làm giá trị trạng thái thứ hai tăng gấp đôi lượng tăng ở trạng thái thứ nhất.
7. Chuyển đi ra từ trạng thái thứ hai không được cập nhật, nên thiếu một lần sửa có thể kéo tham số trở về.
8. Cứ lặp lại như vậy, độ lớn của tham số có thể tăng mãi.

Em hiểu được cơ chế khuếch đại sai số. Khi bổ sung chuyển từ trạng thái thứ hai tới kết thúc với phần thưởng bằng không, em có thêm một cập nhật kéo tham số về không.

Điểm khác với Q-learning ngay trước đó là thí nghiệm này dự đoán giá trị trạng thái, không còn lựa chọn giữa các hành động bằng phép lấy cực đại.

Tuy nhiên, vì sao dữ liệu có chuyển ra khỏi trạng thái thứ hai mà thuật toán lại bỏ chuyển ấy, **không rút ra được từ trang chiếu** `L07-5-05`–`L07-5-06`. Em cũng chưa biết trường hợp khởi tạo tham số bằng không có phân kỳ hay không.

#### D. Những phương pháp dùng để đối chiếu bộ ba bất ổn

`L07-5-07`–`L07-5-09`

- **Q-learning dạng bảng.** Em vẫn lấy hành động tốt nhất để tính mục tiêu, nhưng chỉ sửa ô tương ứng với cặp vừa gặp. Việc sửa một ô không làm đổi giá trị của những ô khác.
- **TD(0) bán gradient theo chính sách.** Em vẫn dùng tham số chung và giá trị ước lượng kế tiếp, nhưng các chuyển được cập nhật đến từ chính chính sách đang đánh giá.
- **Monte Carlo gradient theo chính sách.** Em chờ hết lượt, tính lợi tức rồi dùng lợi tức để sửa tham số. Mục tiêu không cần đến giá trị ước lượng của trạng thái kế tiếp.

Đây là các phương pháp đã học. Trong mạch này, em hiểu chúng được nhắc lại để phân biệt yếu tố nào có mặt, yếu tố nào vắng mặt.

Em nhớ được rằng có đủ ba yếu tố thì có nguy cơ phân kỳ. Tuy nhiên, liệu cứ bỏ một yếu tố là thuật toán bất kỳ sẽ hội tụ hay còn cần giả thiết khác, **không rút ra được từ trang chiếu** `L07-5-00`, `L07-5-08`.

### 1.3. Kể lại các công thức chính

#### `L07-5-01` – Mục tiêu cực đại

\[
Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w).
\]

- \(R_{t+1}\) là phần thưởng vừa nhận.
- \(S_{t+1}\) là trạng thái xe vừa tới.
- \(\hat q(S_{t+1},a,w)\) là giá trị ước lượng nếu chọn hành động \(a\) tại đó.
- Phép lấy cực đại chọn giá trị lớn nhất trong các hành động.
- \(\gamma\) làm giảm trọng lượng của phần giá trị tương lai.
- \(Y_t\) là con số mà thuật toán dùng để sửa ước lượng hiện tại.

Trong ví dụ, xe nhận thưởng \(2\), hai giá trị kế tiếp là \(5/4\) và \(1\). Em chọn \(5/4\), lấy một nửa rồi cộng với \(2\), được \(21/8\).

Sarsa dùng hành động nhanh có giá trị \(1\), nên mục tiêu là \(5/2\).

Em biết cách tính hai mục tiêu. Cách sinh ra hai số \(5/4\) và \(1\) từ tham số trên chính trang này còn phải tự nhớ lại đặc trưng của xe đua.

#### `L07-5-01`–`L07-5-03` – Cập nhật tham số

\[
w\leftarrow w+\alpha\delta_t x(S_t,A_t).
\]

Em hiểu \(w\) là các tham số đang học, \(\alpha\) điều chỉnh mức thay đổi, \(\delta_t\) cho biết ước lượng lệch mục tiêu bao nhiêu và \(x(S_t,A_t)\) quyết định thành phần nào được sửa.

Trang chiếu cho em phép tính

\[
w_{\mathrm{nh}}
=\frac12+\frac14\cdot\frac{17}{8}
=\frac{33}{32}.
\]

Nhưng đường tính ra \(17/8\), vai trò của đặc trưng hiện tại và lý do giữ nguyên thành phần thứ nhất **không rút ra được từ trang chiếu** `L07-5-01` nếu em chưa tự phục dựng công thức sai số của mạch trước.

#### `L07-5-02` – Chi phí mỗi chuyển

\[
O(dm).
\]

Em biết đây là chi phí tính toán cho một lần chuyển trạng thái. Vì sao có tích của hai đại lượng và mỗi đại lượng ứng với thao tác nào trong listing, **không rút ra được từ trang chiếu** `L07-5-02`.

#### `L07-5-04` – Điểm dừng nhất quán

Em đọc được rằng khi hành vi ε-tham lam, điểm cố định là

\[
w=\left(\frac75;-\frac{19}{36}\right).
\]

Khi hành vi chọn đều, điểm cố định là

\[
w=\left(\frac54;-\frac{179}{112}\right).
\]

Cả hai đều cho chính sách tham lam chọn chậm.

Em có thể kiểm tra thành phần chậm lớn hơn thành phần nhanh. Tuy nhiên, hệ phương trình tạo ra hai vector, ý nghĩa chính xác của cột “Nhất quán” và sự khác nhau giữa có điểm cố định với hội tụ tới điểm đó **không rút ra được từ trang chiếu** `L07-5-04`.

#### `L07-5-05` – Sai số TD và hệ số nhân

\[
\delta=(2\gamma-1)w.
\]

Giá trị hiện tại là \(w\), giá trị kế tiếp là \(2w\). Phần thưởng bằng không nên lấy giá trị kế tiếp đã chiết khấu trừ giá trị hiện tại sẽ được sai số trên.

\[
w_{\text{mới}}=[1+\alpha(2\gamma-1)]w.
\]

Số trong ngoặc cho biết mỗi cập nhật làm tham số tăng hay giảm theo tỉ lệ nào.

Với bước học \(1/4\) và hệ số chiết khấu \(3/4\), mỗi lần tham số được nhân với \(9/8\). Em đọc được dãy

\[
1,\quad \frac98,\quad \frac{81}{64},\quad \frac{729}{512},\ldots
\]

và hiểu vì sao nó tăng mãi khi bắt đầu từ \(1\).

Em chưa thể kết luận tương tự cho mọi khởi tạo. Điều kiện này **không rút ra được từ trang chiếu** `L07-5-05`.

#### `L07-5-06` – Chuyển về trạng thái kết thúc

\[
\delta=-2w.
\]

Em hiểu trạng thái kết thúc có giá trị bằng không, nên mục tiêu bằng không. Ước lượng trước đó là \(2w\), do đó sai số hướng về không.

Tuy nhiên, độ lớn thực sự của lần sửa này và lý do nó có thể thắng lần cập nhật làm tham số tăng **không rút ra được từ trang chiếu** `L07-5-06`.

Câu “mỗi cặp góp vào \(\mathbf A\) một số dương” cũng chưa cho em biết đang xét giá trị trạng thái hay giá trị hành động.

#### `L07-5-10`–`L07-5-11` – Hệ số kỳ vọng khi cập nhật cả hai chuyển

\[
\mathbf A
=\frac12\left(1-\frac32\right)
+\frac12\cdot2\cdot2
=\frac74.
\]

Em hiểu mỗi chuyển có trọng lượng một nửa vì chúng xuất hiện cùng tần suất. Chuyển thứ nhất đóng góp số âm, chuyển thứ hai đóng góp số dương lớn hơn.

\[
1-\frac14\cdot\frac74=\frac9{16}.
\]

Em hiểu hệ số trung bình nhỏ hơn một nên cập nhật trung bình kéo tham số về không.

Nhưng quan hệ giữa \(\mathbf A\), hướng cập nhật trung bình và phép tính \(1-\alpha\mathbf A\) **không rút ra được từ trang chiếu** `L07-5-10`–`L07-5-11` nếu em chưa nhớ phương trình của TD ở mạch 3.

---

## 2. Nhận xét tổng quát sau khi đối chiếu nguồn

Mạch 5 có một cấu trúc sư phạm tốt. Sinh viên được học một thay đổi rất nhỏ trong thuật toán, chứng kiến tác động của thay đổi ấy trên dữ liệu quen thuộc, sau đó gặp một hiện tượng buộc phải xem xét lại điều kiện hội tụ.

Ba lựa chọn nên giữ nguyên:

- **`L07-5-01`–`L07-5-03`** dùng đúng hai lượt xe đua và đặt Sarsa cạnh Q-learning. Đây là cách so sánh có giá trị hơn việc cho mỗi thuật toán một bộ dữ liệu khác nhau.
- **`L07-5-05`–`L07-5-07`** cho sinh viên gặp hiện tượng phân kỳ trước khi gọi tên bộ ba bất ổn. Trình tự này tạo nhu cầu học khái niệm.
- **`L07-5-09`–`L07-5-11`** phân biệt nguy cơ phân kỳ với kết luận chắc chắn phân kỳ, rồi cho sinh viên thay đổi điều kiện của phản ví dụ.

**Điểm yếu lớn nhất là sinh viên nhìn thấy nhiều kết quả đúng nhưng chưa nhìn thấy đầy đủ quan hệ nhân quả giữa chúng.** Đặc biệt, mạch có ba lần chuyển đối tượng toán học mà sự thay đổi chưa được chỉ ra đủ rõ trên mặt trang.

1. Từ hành động được dùng để tính mục tiêu sang hành động được cập nhật.
2. Từ tham số sau hai lượt sang nghiệm của phương trình điểm cố định.
3. Từ điều khiển bằng Q-learning sang dự đoán bằng TD(0).

Đây là ba chỗ nên sửa trước khi dựng trang chiếu.

---

## 3. Các điểm trừ và đề xuất sửa theo trang

### 3.1. `L07-5-00` – Dòng khóa đang phát biểu mạnh hơn kết quả được chứng minh

**Tiêu chí bị trừ: Ý đồ của mạch; Cân bằng trực giác–chứng minh.**

Bốn cụm kiến thức phù hợp với khuôn trang tiêu đề mạch. Không cần thêm dòng dẫn.

Tuy nhiên, hai cụm hiện tại có thể gây hiểu sai:

- “phân bố cập nhật khác chính sách có thể làm tham số phân kỳ” chưa cho thấy sự phối hợp của ba yếu tố.
- “bỏ một trong ba yếu tố thì có định lý hội tụ” dễ được hiểu thành một định lý hội tụ chung cho mọi thuật toán thiếu một yếu tố.

Ví dụ 07.20 của ghi chú chỉ ra các thuật toán cụ thể có định lý hội tụ tương ứng. Các định lý ấy vẫn cần giả thiết riêng.

**Đề xuất thay bằng bốn cụm khóa:**

- mục tiêu cực đại và dữ liệu thăm dò
- điểm dừng nhất quán của Q-learning
- ba yếu tố có thể gây phân kỳ
- điều kiện hội tụ của từng phương pháp

Giữ đúng kết cấu trang tiêu đề, không thêm câu dẫn.

### 3.2. `L07-5-01` – Cập nhật quan trọng nhất còn thiếu đường tính

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán; Mạch dẫn dắt.**

Đây là trang cần ưu tiên sửa nhất trong nửa đầu mạch.

#### Vấn đề thứ nhất: giới hạn của Sarsa chưa có con số như storyboard chung cam kết

Mục 1.5 của `storyboard-chung.md` ghi rằng `L07-5-01` nêu điểm dừng Sarsa xấp xỉ \((1{,}019;-0{,}885)\). Mặt trang thực tế chỉ có câu:

> Sarsa dừng ở giá trị của chính sách thăm dò.

Câu này còn dễ khiến sinh viên suy ra một bảo đảm hội tụ tổng quát, trong khi Nhận xét 07.25 của ghi chú phân biệt chính sách cố định với chính sách thay đổi theo tham số.

**Đề xuất thay câu nối:**

> Với \(\varepsilon=\tfrac12\), điểm dừng Sarsa phản ánh chính sách còn thăm dò.

Có thể dùng ngay mục tiêu \(5/2\) ở phép tính bên dưới làm giới hạn định lượng cụ thể. Nếu cần bám sát hoàn toàn mục 1.5, chuyển cặp số điểm dừng từ ghi chú diễn giả lên câu nối và bỏ phần diễn giải trùng.

#### Vấn đề thứ hai: hai vai trò của hành động chưa được phân biệt trực quan

Ở cùng một cập nhật:

- Xe vừa thực hiện **nhanh** tại Mát.
- Q-learning dùng giá trị **chậm** tại Nóng để lập mục tiêu.
- Tham số được sửa lại là tham số của hành động **nhanh**.

Đây là chỗ sinh viên lần đầu học rất dễ sửa nhầm \(w_{\mathrm{ch}}\).

**Hình đề xuất thay cho phần trình bày phép thế dài:**

- Bên trái là nút **Mát**, ghi hành động vừa thực hiện là nhanh.
- Mũi tên sang **Nóng**, ghi thưởng \(2\).
- Từ Nóng tách hai nhánh:
  - Chậm, giá trị \(2\cdot5/8=5/4\).
  - Nhanh, giá trị \(2\cdot1/2=1\).
- Khoanh nhánh chậm bằng nét liền và ghi “Q-learning”.
- Đánh dấu nhánh nhanh bằng nét đứt và ghi “Sarsa”.
- Một mũi tên quay về cặp Mát–nhanh, ghi “Cập nhật cặp này”.

Hình phải cho thấy rõ hai nhánh đều được đánh giá bằng cùng tham số trước cập nhật.

#### Vấn đề thứ ba: số \(17/8\) xuất hiện đột ngột

Nên hiện trực tiếp đường tính sai số, tận dụng khối công thức thứ hai đang có.

\[
\begin{aligned}
Y_2^{Q}&=2+\tfrac12\max(\tfrac54,1)=\tfrac{21}8,\\
Y_2^{\mathrm{Sarsa}}&=2+\tfrac12\cdot1=\tfrac52,\\
\delta_2^{Q}&=\tfrac{21}8-\tfrac12=\tfrac{17}8,\\
w_{\mathrm{nh}}&\leftarrow\tfrac12+\tfrac14\cdot\tfrac{17}8
=\tfrac{33}{32}.
\end{aligned}
\]

Giữ công thức tổng quát ở khối hiển thị thứ nhất. Không cần thêm khối thứ ba.

Câu trực quan nên là một câu hoàn chỉnh:

> **Trực quan.** Hành động tốt nhất tạo mục tiêu cho cặp vừa gặp.

Câu về trường hợp riêng cũng cần viết lại:

> Q-learning dạng bảng là trường hợp riêng với đặc trưng chỉ thị cặp.

Nếu mật độ quá cao, đưa nguyên câu trường hợp riêng sang `L07-5-02`, thay phần câu nối dài đang lặp nội dung của listing.

### 3.3. `L07-5-02` – Listing đúng nhưng chưa giúp sinh viên nhận ra lý do đổi thứ tự

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Listing có đủ luồng thực hiện, có thủ tục con, có trường hợp kết thúc và kiểm tra giới hạn độ dài lượt. Hai cột 11 và 3 dòng đều nằm trong trần.

Điểm cần cải thiện là câu “khác ở hai dòng tô” dẫn sự chú ý vào vị trí dòng mã. Sinh viên cần biết vì sao có thể bỏ thao tác chọn trước hành động kế tiếp.

**Đề xuất câu nối:**

> Mục tiêu cực đại không cần chọn trước hành động kế tiếp.

Ngay trong cột phải, dưới thủ tục `MỤC-TIÊU-CỰC-ĐẠI`, có thể đặt một sơ đồ ngắn:

- Sarsa: chọn kế → tính mục tiêu → cập nhật.
- Q-learning: tính mục tiêu → cập nhật → chọn kế.

Hai chuỗi dùng cùng hình dạng khối cho thao tác giống nhau, chỉ thay vị trí khối “chọn kế”. Không cần in lại listing Sarsa.

Ngoài ra, nên liên hệ chi phí \(O(dm)\) với thao tác tìm cực đại. Nếu \(m\) chưa từng được giải thích trên mặt trang mạch 4, cần bổ sung ở lần dùng đầu.

> Mỗi chuyển xét \(m\) hành động, mỗi hành động có \(d\) đặc trưng.

Cách này giúp sinh viên hiểu nguồn gốc của chi phí thay vì phải ghi nhớ một biểu thức riêng lẻ.

### 3.4. `L07-5-03` – Bảng chạy tay nên làm nổi bật ba thời điểm có ý nghĩa

**Tiêu chí bị trừ: Trực quan hóa; Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Tôi đã tính lại độc lập cả bảy hàng của hai thuật toán. **Tất cả các số trong bảng chạy tay đều đúng.**

Bảng hiện có tám cột, nhiều phân số và bảy lần hiện dần. Nếu mọi hàng đều được trình bày giống nhau, sinh viên dễ tập trung vào việc chép số mà bỏ qua diễn biến quan trọng.

Nên giữ đủ bảy hàng, nhưng cấp cho ba hàng sau những dấu hiệu trực quan khác nhau.

#### Lượt 1, \(t=2\) – Hai phương pháp bắt đầu khác nhau

- Đánh dấu \(5/4\) là giá trị được Q-learning sử dụng.
- Đánh dấu \(1\) là giá trị Sarsa sử dụng.
- Khoanh hai thành phần \(33/32\) và \(1\) ở hai cột cuối.

#### Lượt 1, \(t=3\) – Hai tham số trở lại bằng nhau

Hai phương pháp đều gặp chuyển Nóng–nhanh đến kết thúc, nhận thưởng \(-10\).

Có thể hiện một dòng giải thích bằng phép tính:

\[
w_{\mathrm{nh}}'
=w_{\mathrm{nh}}+\tfrac14(-10-2w_{\mathrm{nh}})\cdot2=-5.
\]

Đây là một phát hiện trực quan đáng giá. Với đặc trưng và bước học đã chọn, cập nhật này đưa thành phần nhanh về \(-5\) bất kể giá trị trước đó.

Hiện tượng bằng nhau trở lại vì thế có một nguyên nhân cụ thể.

#### Lượt 2, \(t=0\) – Hai phương pháp sửa theo hai hướng ngược nhau

Đây là hàng có sức giải thích lớn nhất về tác động của thăm dò.

- Giá trị hiện tại của hành động chậm là \(5/8\).
- Q-learning dùng mục tiêu \(21/16\), làm tham số chậm tăng lên \(51/64\).
- Sarsa dùng mục tiêu \(-3/2\), làm tham số chậm giảm xuống \(3/32\).

**Hình đề xuất:** dùng hai mũi tên nhỏ xuất phát từ cùng vị trí \(5/8\), một hướng tới \(51/64\), một hướng tới \(3/32\). Đặt chúng ngay dưới bảng, dùng khoảng trống của câu kết hiện tại.

Câu kết nên viết đủ nghĩa:

> Hai thuật toán cho tham số khác nhau nhưng cùng chọn chậm ở cả hai trạng thái.

Khi dựng, chỉ tô các ô thực sự khác nhau. `L07-5-03` có một hàng bằng nhau trở lại sau lần tách đầu tiên, nên không tô nguyên tất cả các hàng từ hàng thứ ba.

### 3.5. `L07-5-04` – Có điểm cố định chưa đủ để kết luận hội tụ

**Tiêu chí bị trừ: Mạch dẫn dắt; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Đây là chỗ nhảy toán học lớn nhất của mạch.

Trang trước vừa cho tham số sau hai lượt

\[
w=\left(\frac{51}{64};-5\right).
\]

Trang này chuyển ngay sang hai nghiệm khác hẳn. Sinh viên có thể tưởng rằng các nghiệm mới được tính bằng cách tiếp tục chạy hai lượt trên.

Cần phân biệt ba đối tượng:

- Tham số thu được sau một số hữu hạn cập nhật.
- Nghiệm làm hướng cập nhật trung bình bằng không.
- Giới hạn của dãy tham số khi thuật toán chạy lâu.

Ví dụ 07.18 của ghi chú cho đủ dữ liệu để giải quyết vấn đề ngay trên trang hiện có.

**Đề xuất bố cục:**

1. Giữ định nghĩa chính sách hành vi và chính sách đích.
2. Giữ hai hàng kết quả nhưng bỏ phần thập phân trùng với phân số.
3. Dùng một khối công thức cho trường hợp ε-tham lam:

\[
\begin{pmatrix}
5/8&0\\
-5/32&3/8
\end{pmatrix}w
=
\begin{pmatrix}
7/8\\-5/12
\end{pmatrix}
\Longrightarrow
w=\begin{pmatrix}7/5\\-19/36\end{pmatrix}.
\]

4. Thay cột “Nhất quán” chỉ ghi “có” bằng dấu kiểm tra thể hiện lý do, chẳng hạn \(w_{\mathrm{ch}}>w_{\mathrm{nh}}\).

Hai câu có ích nhất trên trang là:

> Giả sử đích chọn chậm. Nghiệm của \(\mathbf Aw=\mathbf c\) cũng cho hành động chậm.

> **Bảo đảm:** Q-learning bán gradient không có bảo đảm hội tụ tổng quát.

Câu thứ nhất làm rõ nghĩa của “nhất quán”. Câu thứ hai ngăn sinh viên đồng nhất nghiệm đại số với định lý hội tụ.

**Kiểm tra số liệu:** hai nghiệm \((7/5;-19/36)\) và \((5/4;-179/112)\) đều khớp với phương trình điểm cố định của ghi chú.

### 3.6. `L07-5-04` → `L07-5-05` – Thiếu câu nối từ điều khiển sang dự đoán

**Tiêu chí bị trừ: Ý đồ của mạch; Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

Mạch mang tên Q-learning bán gradient, nhưng phản ví dụ được trình bày là phản ví dụ của **TD(0) bán gradient trong bài toán dự đoán**.

Đây là lựa chọn hợp lý về sư phạm. Phản ví dụ đơn giản hóa bài toán để tách riêng cơ chế bất ổn.

Tuy nhiên, nếu không nói rõ, sinh viên rất dễ kể lại sai rằng vừa chứng minh Q-learning bán gradient phân kỳ trên chính xe đua hoặc trên mảnh hai trạng thái.

**Đề xuất đổi tiêu đề `L07-5-05`:**

> Phân kỳ khi dự đoán bằng TD(0) khác chính sách

Câu nối ngắn:

> Ngay cả khi chính sách đích cố định, tham số vẫn có thể phân kỳ.

Giữ kết quả không có bảo đảm hội tụ tổng quát của Q-learning ở `L07-5-04`. Phản ví dụ tiếp theo giải thích nguy cơ chung của xấp xỉ hàm, bootstrap và học khác chính sách.

Không cần thêm trang hoặc thêm một phản ví dụ tính tay khác.

### 3.7. `L07-5-05` – Mệnh đề phân kỳ thiếu giả thiết quan trọng

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

**Đây là lỗi phát biểu toán học cần sửa trước khi dựng.**

Mệnh đề 07.28 trong ghi chú có hai điều kiện:

- Bước học hằng \(\alpha>0\).
- Tham số khởi tạo \(w_0\ne0\).

Mặt trang hiện thiếu điều kiện thứ hai và chưa nói rõ bước học hằng.

Nếu \(w_0=0\), mọi cập nhật đều giữ \(w=0\), kể cả khi \(\gamma>1/2\). Trường hợp này đặc biệt dễ gây vướng vì listing `L07-5-02` vừa khởi tạo tham số bằng không.

**Đề xuất câu mệnh đề:**

> **Mệnh đề.** Với \(w_0\ne0\) và bước học hằng \(\alpha>0\), chỉ cập nhật chuyển đầu làm \(\lvert w_n\rvert\to\infty\) khi \(\gamma>\tfrac12\).

Đưa điều kiện “chỉ cập nhật chuyển đầu” vào hình nếu cần giảm mật độ chữ.

#### Cải thiện hình hai trạng thái

Hình hiện có đúng thành phần toán học, nhưng cần chú ý kích thước chữ. Với chiều rộng 760 px, viewBox 1100 và cỡ chữ 15 px, chữ thực tế chỉ khoảng 10,4 px khi hiển thị theo tỉ lệ dự kiến.

Nên vẽ lại theo ba lớp hiện dần:

- **Lớp đầu:** hai nút \(s_1\), \(s_2\), bên dưới ghi \(w\), \(2w\). Mũi tên giữa hai nút ghi thưởng \(0\).
- **Lớp tiếp:** một mũi tên cập nhật quay về \(s_1\), ghi mục tiêu \(\gamma\,2w\). Chuyển ra khỏi \(s_2\) có nét đứt và dấu gạch chéo, ghi “Không cập nhật”.
- **Lớp cuối:** dưới hai nút hiện cặp giá trị trước và sau một lần sửa, từ \((1;2)\) thành \((9/8;9/4)\).

Sinh viên sẽ thấy cả hai giá trị đều tăng do cùng dùng một tham số.

Chỉ cần một lần thay số trên hình. Dãy tăng dài hơn có thể rút gọn để tránh biến phản ví dụ thành một lượt chạy tay thứ hai ngoài ví dụ chung.

### 3.8. `L07-5-06` – Trang chứng minh cần làm rõ lực đẩy và lực kéo

**Tiêu chí bị trừ: Trực quan hóa; Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Ba câu đầu có trực giác đúng. Câu cuối về xe đua xuất hiện quá đột ngột.

Đề xuất thay danh sách bốn ý bằng hai hàng so sánh dùng chung hai nút của trang trước.

**Hàng trên – Chỉ cập nhật chuyển thứ nhất**

- Mũi tên từ \(s_1\) sang \(s_2\).
- Dưới mũi tên ghi:

\[
\Delta w=\alpha(2\gamma-1)w.
\]

- Khi \(\gamma>1/2\), cập nhật này làm độ lớn của tham số tăng.

**Hàng dưới – Có thêm chuyển kết thúc**

- Mũi tên từ \(s_2\) tới kết thúc, thưởng \(0\).
- Dưới mũi tên ghi:

\[
\Delta w=\alpha(-2w)\cdot2=-4\alpha w.
\]

- Chuyển này sửa cả sai số ở trạng thái thứ hai.

Hai mũi tên hướng ngược nhau giúp sinh viên hiểu tại sao việc bỏ một nguồn cập nhật có thể thay đổi tính ổn định.

Sửa câu về xe đua thành:

> Với TD(0) dự đoán trên xe đua, mỗi cặp đóng góp dương vào \(\mathbf A\) khi lấy trung bình theo chuyển thật.

Phần “khi lấy trung bình theo chuyển thật” cần thiết. Ghi chú §5.2 nêu riêng chuyển Mát–nhanh đến Nóng đóng góp bằng \(0\). Nếu nói mọi chuyển trên xe đua đều góp dương thì sai.

Nếu không giữ được câu này trong trần chữ sau khi chuyển sang hình, có thể bỏ câu về xe đua khỏi trang chứng minh và dùng `L07-5-09` để quay lại ví dụ chung. Điều đó còn giúp trang tập trung hơn vào một cơ chế toán học.

### 3.9. `L07-5-07` – Ba vòng tròn cần chứa thông tin phân biệt được các yếu tố

**Tiêu chí bị trừ: Trực quan hóa; Hiểu trực quan thuật toán; Ý đồ của mạch.**

Sơ đồ ba vòng có vùng giao là lựa chọn phù hợp. Nhãn “có thể phân kỳ” ở vùng giao cũng chính xác.

Điểm yếu nằm ở nhãn giải thích bên trong từng vòng.

- “Mục tiêu chứa \(w\)” chưa diễn đạt đầy đủ ý nghĩa của bootstrap.
- “Dữ liệu của hành vi” chưa phân biệt được học theo và khác chính sách. Học theo chính sách cũng có dữ liệu do chính sách hành vi sinh ra.

**Đề xuất thay nhãn bằng các chi tiết vừa thấy trên hình hai trạng thái:**

- Xấp xỉ hàm — “Chung tham số \(w\)”.
- Bootstrap — “Dùng ước lượng kế”.
- Học khác chính sách — “Bỏ chuyển từ \(s_2\)”.

Bên cạnh sơ đồ, viết định nghĩa tổng quát:

> **Định nghĩa.** Bộ ba bất ổn xuất hiện khi ba yếu tố trên cùng có mặt.

> Học khác chính sách có phân bố cập nhật khác phân bố do chính sách đích sinh ra.

Như vậy, hình nói bằng ví dụ và phần chữ cho nghĩa tổng quát.

Cũng cần tăng cỡ chữ gốc của SVG. Với tỉ lệ 680/1000, chữ 15 px trong viewBox hiện chỉ tương đương khoảng 10,2 px khi hiển thị.

### 3.10. `L07-5-08` – Phi ví dụ và bảo đảm hội tụ cần được phân loại chính xác

**Tiêu chí bị trừ: Mạch dẫn dắt; Cân bằng trực giác–chứng minh; Ý đồ của mạch.**

Có ba vấn đề.

#### Phi ví dụ Monte Carlo vi phạm hai thuộc tính

Theo chính bảng hiện tại, Monte Carlo gradient thiếu bootstrap và thiếu học khác chính sách.

Vì vậy, không nên gọi cả ba hàng cuối là phi ví dụ theo yêu cầu “vi phạm đúng một thuộc tính”.

Có thể giữ nguyên bốn hàng nhưng chia vai trò rõ ràng:

- TD(0) trên mảnh hai trạng thái là ví dụ có đủ bộ ba.
- Q-learning dạng bảng và TD(0) bán gradient theo chính sách là hai phi ví dụ, mỗi trường hợp thiếu đúng một yếu tố.
- Monte Carlo gradient theo chính sách là trường hợp đối chiếu bổ sung, thiếu hai yếu tố.

Nên dùng một đường phân cách mảnh trước hàng Monte Carlo. Không cần sáng tạo thêm một thuật toán mới để lấp đủ ba loại phi ví dụ.

#### Bảo đảm hội tụ đang thiếu điều kiện

Câu “Thiếu một yếu tố: có định lý hội tụ” quá rộng.

Đề xuất thay bằng:

> Các phương pháp dưới đây có bảo đảm hội tụ khi thỏa giả thiết tương ứng.

Ở cột kết quả:

- Q-learning dạng bảng ghi hội tụ về \(q_*\) theo giả thiết của Bài 06.
- TD(0) bán gradient ghi rõ **theo chính sách cố định**.
- Monte Carlo gradient ghi rõ **theo chính sách cố định**.

Với TD(0), cần giữ liên hệ với phân bố ghé \(\mu\) của chính sách đang đánh giá và các giả thiết của Định lý 07.19. Có thể dùng một dòng chung cho hai phương pháp dự đoán để tiết kiệm mật độ.

#### Liên hệ thực tế đang nằm ngoài mặt trang

Khung khái niệm trong storyboard dành liên hệ Flappy Bird cho ghi chú diễn giả. Sinh viên tự đọc vì thế chưa thấy hiện tượng này có ý nghĩa gì trong một hệ thống học thật.

Có thể đưa một dòng từ Tình huống 07.2 lên trang so sánh:

> Thử nghiệm sơ bộ Flappy Bird ghi nhận \(\lVert w\rVert\) lớn nhất là \(1\,895{,}1\) với Q-learning và \(15{,}1\) với Sarsa.

Đây là một dòng kết quả thực nghiệm, không tạo thêm ví dụ tính tay. Nguồn là notebook Flappy Bird được ghi trong Tình huống 07.2.

Cần giữ chữ “sơ bộ”. Một chuẩn tham số lớn trong vài lần thử chưa đủ để kết luận phân kỳ.

Nếu dòng này làm trang vượt 80 âm tiết, ưu tiên giữ hai phi ví dụ đúng nghĩa và rút hàng Monte Carlo về phần so sánh ở mạch Tổng kết.

### 3.11. `L07-5-09` – Câu hỏi đúng trọng tâm nhưng câu chữ chưa đủ nghĩa

**Tiêu chí bị trừ: Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

Câu hỏi hiện tại kiểm tra đúng hai hiểu nhầm quan trọng:

- Đủ ba yếu tố thì chắc chắn phân kỳ.
- Q-learning bán gradient được hưởng nguyên định lý hội tụ của dạng bảng.

Tuy nhiên, phần dẫn đang là một chuỗi cụm từ. Đáp án B cũng mới yêu cầu sinh viên nhớ lại bảng ở `L07-5-04`.

**Đề xuất mặt trang:**

> **Câu hỏi:** Với Q-learning bán gradient trên xe đua, kết luận nào đúng?
>
> A. Tham số chắc chắn phân kỳ.
> B. Có điểm dừng nhất quán.
> C. Định lý dạng bảng vẫn áp dụng.

Phần hiện sau khi trả lời:

> **Lời giải:** B. Đủ ba yếu tố chỉ cho thấy nguy cơ phân kỳ.

Có thể rút gọn câu dẫn hoặc phương án khi đo mật độ thực tế. Nên giữ cả hai ý trong lời giải nếu còn chỗ, gồm nguy cơ phân kỳ và phạm vi áp dụng của định lý dạng bảng.

### 3.12. `L07-5-10`–`L07-5-11` – Bài tập tốt, lời giải thiếu một mắt xích

**Tiêu chí bị trừ: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Bài tập 07.6 phù hợp để kết thúc mạch. Bốn ý lần lượt yêu cầu tìm hệ số, tính số lần cập nhật, thay đổi phân bố cập nhật rồi giải thích bằng bộ ba bất ổn.

Các kết quả đã kiểm tra lại đều đúng:

- Hệ số tăng \(9/8\).
- Sau 19 lần, tham số xấp xỉ \(9{,}37\).
- Sau 20 lần, tham số xấp xỉ \(10{,}55\).
- Khi thêm chuyển kết thúc với cùng tần suất, \(\mathbf A=7/4\).
- Hệ số của cập nhật trung bình là \(9/16\).

#### Sửa đề bài `L07-5-10`

Câu (a) và (d) cần động từ để sinh viên biết chính xác việc phải làm.

- (a) “Viết hệ số nhân tham số sau mỗi cập nhật theo \(\gamma\).”
- (d) “Chỉ ra ba yếu tố ở (b). Yếu tố nào mất ở (c)?”

Nên đưa công thức của phần gợi ý sang một khối hiển thị và bổ sung quan hệ còn thiếu:

\[
\mathbb E[\Delta w]=-\alpha\mathbf Aw.
\]

Mạch đã học hướng trung bình ở phần TD(0). Đây là nhắc lại quan hệ cần dùng ngay, không thêm một định nghĩa mới.

Cách chuyển công thức gợi ý sang dạng hiển thị cũng giúp giảm số ký hiệu nội dòng đang vượt mức dự kiến.

#### Sửa lời giải `L07-5-11`

Ở câu (c), nên cho sinh viên nhìn thấy rõ hai đóng góp trái dấu:

\[
\begin{aligned}
\mathbf A
&=\underbrace{-\tfrac14}_{\text{(1)}}
+\underbrace{2}_{\text{(2)}}=\tfrac74,\\
1-\alpha\mathbf A
&=1-\tfrac14\cdot\tfrac74=\tfrac9{16}.
\end{aligned}
\]

Chú giải ngoài công thức:

- (1) Chuyển đầu đẩy ra.
- (2) Chuyển cuối kéo về.

Nên ghi kết quả “Cập nhật trung bình kéo \(w\) về 0” để phân biệt hệ số kỳ vọng với hệ số của từng lần cập nhật.

Nếu muốn kết luận trực tiếp về dãy tham số trong chính bài tập này, có thể dùng nhận xét mạnh hơn và rất dễ hiểu: với bước học \(1/4\), cập nhật chuyển thứ hai đưa \(w\) về đúng \(0\) ngay khi chuyển ấy được thực hiện.

Ở câu (d), nên gắn tên mỗi yếu tố với một dấu hiệu của bài toán. Chẳng hạn, chung \(w\), mục tiêu chứa \(2w\), bỏ chuyển từ trạng thái thứ hai. Chỉ liệt kê lại ba thuật ngữ chưa kiểm tra được năng lực nhận diện trên ví dụ.

---

## 4. Kiểm tra trình tự NT-RL-14 của toàn Bài 07

Phần này dựa trên bảng ánh xạ mục 1.5, quy ước mục 1.10 và bản đồ mạch trong `storyboard-chung.md`. Tệp được cung cấp không có toàn bộ phần Mặt trang của các mạch 1–4 và 6, vì vậy có thể kiểm tra vị trí và nội dung dự kiến của chúng, chưa thể xác nhận đầy đủ cách viết từng trang.

### Bước 1. Đặt bài toán

**Bài toán dự đoán:** `L07-1-05`, `L07-1-07`.

**Bài toán điều khiển:** `L07-4-01`.

**Điểm trừ – Mạch dẫn dắt, mục 1.5 và 1.10 của `storyboard-chung.md`.**

Bản đồ mạch nói rằng mở đầu đặt cả hai bài toán, nhưng ánh xạ chi tiết chỉ đặt Định nghĩa 07.1 ở mạch mở đầu. Định nghĩa 07.2 xuất hiện tại mạch 4.

Cách tổ chức này chưa chứng minh được rằng sinh viên được giới thiệu đầy đủ cả hai bài toán ngay đầu bài như yêu cầu của tác giả.

Nên dùng `L07-1-07` để giới thiệu song song hai mục đích bằng hai dòng ngắn:

- Dự đoán dùng \(\hat v(s,w)\) để xấp xỉ \(v_\pi\).
- Điều khiển dùng \(\hat q(s,a,w)\) để chọn hành động.

Giữ phần đặc tả đầy đủ của bài toán điều khiển tại `L07-4-01`. Hai dòng ở mở đầu chỉ xác lập phạm vi bài học.

### Bước 2. Ví dụ chung và mốc ban đầu

**Dự đoán:** `L07-1-06`.

**Điều khiển:** `L07-4-02`.

Ví dụ xe đua, chính sách chọn đều, hệ số chiết khấu \(1/2\), mức nóng \(x=(1;2)\) và hai lượt của Bài 05 được duy trì nhất quán trong ghi chú và các bảng chạy tay.

**Điểm trừ – Mạch dẫn dắt, `L07-1-06`–`L07-1-07`, mục 1.8 của storyboard chung.**

Ví dụ xuất hiện trước trang đặc tả chính thức bài toán dự đoán. Điều này có thể chấp nhận nếu `L07-1-05` đã nêu đủ nhiệm vụ cần giải. Tuy nhiên, hai lượt lại chỉ được gọi tên lần đầu ở `L07-2-10`.

Nên bổ sung một câu ở `L07-1-06` cho biết bài học sẽ dùng lại hai lượt xe đua của Bài 05. Không cần đưa toàn bộ bảng lợi tức lên trang mở đầu.

### Bước 3. Ứng dụng thực tế có nguồn

- Dự đoán: `L07-1-09`.
- Điều khiển: `L07-4-03`.

**Đạt về vị trí.** Cả hai đều đứng trước phần tính chất tương ứng.

Ghi chú §1.3 có nguồn cụ thể cho các ứng dụng, trong đó có Samuel (1959), İpek và cộng sự (2008), Bellemare và cộng sự (2013).

Storyboard chung quy định năm và nguồn ở ghi chú diễn giả. Do chưa có mặt trang chi tiết của hai trang này, chưa thể xác nhận sinh viên tự đọc có nhận ra nguồn hay không. Nên bảo đảm trên hình hoặc trong câu mô tả có tên hệ thống và tác giả, năm tương ứng.

### Bước 4. Tính chất của bài toán

- Dự đoán: `L07-2-01`–`L07-2-07`.
- Điều khiển: `L07-4-04`.

**Đạt về cấu trúc.**

Phần dự đoán đi từ biểu diễn tuyến tính đến lan cập nhật, phân bố ghé, sai số có trọng số và cực tiểu. Phần điều khiển đưa giới hạn của lớp chính sách tham lam lên trước thuật toán.

Đây là thứ tự hợp lý. Sinh viên được biết trước cái giá phải trả khi dùng chung tham số.

### Bước 5. Ý tưởng và một cập nhật tính tay

- Monte Carlo gradient: `L07-2-08`.
- TD(0) bán gradient: `L07-3-02`–`L07-3-03`.
- Sarsa bán gradient: `L07-4-05`.
- Q-learning bán gradient: `L07-5-01`.

**Đạt về vị trí và có phép tính tay.**

**Điểm trừ – Mạch dẫn dắt, `L07-5-01`.** Phần giới hạn định lượng của Sarsa chưa xuất hiện như mục 1.5 cam kết. Cần đưa số liệu phù hợp vào câu nối hoặc làm nổi bật hạn chế qua hai mục tiêu khác nhau trong cùng cập nhật.

### Bước 6. Listing và chạy tay hiện dần ngay sau đó

- Monte Carlo gradient: `L07-2-09` → `L07-2-10`.
- TD(0) bán gradient: `L07-3-04` → `L07-3-05`.
- Sarsa bán gradient: `L07-4-06` → `L07-4-07`.
- Q-learning bán gradient: `L07-5-02` → `L07-5-03`.

**Đạt.** Cả bốn cặp đều đặt đúng thứ tự. Hai cải tiến có kế hoạch tô dòng thay đổi và đặt phương pháp trước cạnh bên khi chạy tay.

Riêng `L07-5-02`–`L07-5-03`, listing và bảng tính khớp nhau về quy tắc lấy cực đại, xử lý kết thúc và thứ tự cập nhật.

### Bước 7. Cài đặt

- Monte Carlo gradient: `L07-2-11`.
- Sarsa bán gradient: `L07-4-08`.

**Đạt về cấu trúc vòng đầy đủ.**

TD(0) và Q-learning là các cải tiến đi vòng rút gọn. Không trừ điểm vì `L07-3-04` và `L07-5-02` không có trang cài đặt riêng.

Tuy nhiên, ý nghĩa của việc chọn hành động sau cập nhật trong Q-learning cần được thấy ngay ở listing, vì đó là khác biệt thuật toán quan trọng.

### Bước 8. Đánh giá

- Monte Carlo gradient: `L07-2-12`–`L07-2-14`.
- TD(0) bán gradient: `L07-3-06`–`L07-3-10`.
- Sarsa bán gradient: `L07-4-09`.
- Q-learning bán gradient: `L07-5-04`–`L07-5-08`.

Vòng dự đoán có cấu trúc đánh giá tốt. Storyboard chung ghi đúng hai kết quả quan trọng:

\[
w_{\mathrm{MC}}=-\frac{96}{119},
\qquad
w_{\mathrm{TD}}=-\frac{36}{35}.
\]

Tỉ số sai số trên xe đua là \(76/75\).

**Điểm trừ – Mạch dẫn dắt, `L07-4-09`, `L07-5-04`–`L07-5-08`.**

- Mô tả `L07-4-09` trong bản chung chưa cho thấy đánh giá chệch–phương sai của Sarsa. Cần kiểm tra khi dựng vòng đầy đủ.
- `L07-5-04` thiếu quan hệ từ phương trình điểm cố định đến nghiệm.
- `L07-5-05` đổi từ bài toán điều khiển sang dự đoán mà thiếu cầu nối.
- `L07-5-08` chưa thể hiện đủ các điều kiện đi kèm bảo đảm.

Các điểm này đều sửa được trong số trang hiện có.

### Bước 9. Giới hạn và cải tiến

**Dự đoán:** `L07-2-14` → `L07-3-01` → `L07-3-02`.

Monte Carlo phải đợi hết bốn bước của lượt đầu, trong khi TD(0) cập nhật ngay sau một chuyển. Đây là cách dẫn sang cải tiến rất rõ và có con số.

**Điều khiển:** `L07-4-09` → `L07-5-01`.

Cải tiến hợp lý về nội dung. Cần làm rõ ngay trên mặt trang rằng mục tiêu Sarsa phụ thuộc hành động thăm dò nào đã được chọn, còn mục tiêu Q-learning dùng hành động có giá trị lớn nhất.

**Điểm trừ – Mạch dẫn dắt, `L07-5-01`.** Câu nối hiện tại chưa thực hiện đầy đủ phần giới hạn định lượng đã quy định trong chính storyboard.

### Bước 10. Câu hỏi và bài tập

- Mạch mở đầu có câu hỏi tại `L07-1-08`.
- Mạch 2 có `L07-2-15` và `L07-2-16`.
- Mạch 3 có `L07-3-11` và `L07-3-12`.
- Mạch 4 có `L07-4-10` và `L07-4-11`.
- Mạch 5 có `L07-5-09`, `L07-5-10`, `L07-5-11`.

**Đạt.** Bài tập tổng hợp nằm cuối mạch nội dung cuối, có trang lời giải riêng và hiện dần. Không cần thêm bài tập 07.5 lên một trang khác chỉ để tăng số lượng bài.

---

## 5. Kiểm tra khung khái niệm và ranh giới kiến thức

### 5.1. Khái niệm bộ ba bất ổn

Trình tự dự kiến tại `L07-5-05`–`L07-5-09` đã có hiện tượng tạo nhu cầu, phần giải thích, định nghĩa, ví dụ, đối chiếu và câu hỏi.

Để hoàn chỉnh khung của tác giả, nên tổ chức lại nội dung ngay trên các trang này như sau.

1. **Định nghĩa – `L07-5-07`.** Ba yếu tố cùng xuất hiện. Giải thích bootstrap bằng việc dùng ước lượng kế tiếp và học khác chính sách bằng sự khác nhau của phân bố cập nhật.
2. **Ví dụ – `L07-5-08`.** Hàng đầu của bảng chỉ ra đủ ba yếu tố trên mảnh hai trạng thái.
3. **Phi ví dụ – `L07-5-08`.** Q-learning dạng bảng và TD(0) theo chính sách, mỗi trường hợp thiếu đúng một yếu tố.
4. **Tính chất – `L07-5-08`–`L07-5-09`.** Có đủ ba yếu tố thì có thể phân kỳ. Chưa đủ căn cứ kết luận một thuật toán cụ thể sẽ phân kỳ.
5. **Liên hệ thực tế – `L07-5-08`.** Một dòng kết quả Flappy Bird có nguồn và giới hạn diễn giải.

**Điểm trừ – Mạch dẫn dắt; Trực quan hóa, `L07-5-07`–`L07-5-08`.** Phân loại phi ví dụ hiện chưa chính xác và liên hệ thực tế còn nằm hoàn toàn ngoài mặt trang.

### 5.2. Quan hệ tổng quát–riêng

Mục 1.5 của storyboard chung đã bố trí đúng các quan hệ:

- `L07-2-02` dành cho dạng bảng và gộp trạng thái như các trường hợp riêng của biểu diễn tuyến tính.
- `L07-2-08`, `L07-3-03`, `L07-4-05`, `L07-5-01` dành cho các thuật toán dạng bảng với đặc trưng chỉ thị.

**Điểm trừ – Hiểu trực quan thuật toán, `L07-5-01`.** Câu “Chỉ thị cặp: trường hợp riêng, Q-learning dạng bảng” cần thay bằng câu hoàn chỉnh.

Cũng cần nhất quán với `L07-5-08`. Trong khi bảng là một trường hợp riêng của biểu diễn tuyến tính, yếu tố “xấp xỉ hàm” trong bộ ba đang được dùng theo nghĩa có tham số chung giữa nhiều trạng thái hoặc nhiều cặp. Nên ghi rõ nghĩa này tại `L07-5-07` để sinh viên không thấy hai trang mâu thuẫn nhau.

### 5.3. Giả thiết hội tụ và phạm vi của các kết quả

Có bốn ranh giới kiến thức cần được giữ nguyên khi dựng.

**`L07-3-06`–`L07-3-09` – TD(0) bán gradient tuyến tính.** Phải dùng dữ liệu theo chính sách cố định đang được đánh giá, với \(\mu\) tương ứng, cùng các điều kiện kỹ thuật của Định lý 07.19. Không chuyển bảo đảm này sang học khác chính sách.

**`L07-3-02`–`L07-3-03` – Hướng TD.** Cần phân biệt việc giữ mục tiêu như hằng số khi lấy đạo hàm với khẳng định TD là gradient của \(\overline{\mathrm{VE}}\). Khẳng định sau không đúng trong trường hợp tổng quát.

**`L07-3-08`–`L07-3-10` – Cận (9.14).** Chỉ phát biểu cho nhiệm vụ tiếp diễn có phân bố dừng thích hợp. Xe đua là bài toán theo lượt, nên \(76/75\) là tỉ số tính được trên ví dụ. Cần tránh để sinh viên hiểu rằng đây là một lần áp dụng trực tiếp cận (9.14). Nội dung ghi chú và khung chung hiện đã phân biệt đúng.

**`L07-5-04`–`L07-5-09` – Q-learning bán gradient.** Phải giữ rõ hai kết luận đồng thời: xe đua có điểm dừng nhất quán và Q-learning bán gradient không có bảo đảm hội tụ tổng quát.

Ngoài ra, mục “Liên kết giữa các mạch”, đoạn 5 → 6 của `storyboard-chung.md`, đang có câu “bảo đảm của mọi định lý đòi dữ liệu theo chính sách”. Câu này quá rộng nếu bao gồm định lý Q-learning dạng bảng của Bài 06.

**Điểm trừ – Mạch dẫn dắt; Cân bằng trực giác–chứng minh, mục 2 của storyboard chung, đoạn 5 → 6.** Nên giới hạn phát biểu vào các định lý hội tụ của phương pháp dự đoán tuyến tính được chứng minh trong Bài 07.

---

## 6. Kiểm tra mật độ và khả năng dựng trang

Toàn bài đã dùng **72/72 trang, 6 mạch, 120 phút**. Vì vậy, tất cả đề xuất trên đều theo hướng thay nội dung, sắp xếp lại hoặc sử dụng phần diện tích đang có.

### Các trang có rủi ro cao

- **`L07-5-01` – Liên kết ví dụ–toán.** Hai khối công thức đúng giới hạn về số khối, nhưng khối thay số hiện quá dài theo chiều ngang. Nên chia thành các dòng theo thứ tự mục tiêu → sai số → tham số.
- **`L07-5-03` – Trực quan hóa.** Bảng tám cột cần được kiểm tra trên khung trình chiếu thật. Ưu tiên rút tiêu đề cột và bỏ phần lặp trong ô trước khi cân nhắc cuộn ngang trên màn hình nhỏ.
- **`L07-5-05`, `L07-5-07` – Trực quan hóa.** Kích thước chữ SVG sau thu tỉ lệ quá nhỏ. Cần thay đổi bố cục và cỡ chữ bên trong hình.
- **`L07-5-06` – Mạch dẫn dắt.** Nếu đổi từ bốn dòng chữ sang hình so sánh thì trần áp dụng trở về 40 âm tiết. Nên bỏ câu xe đua nếu không còn đủ chỗ.
- **`L07-5-08` – Cân bằng trực giác–chứng minh.** Có thể tận dụng trần 80 âm tiết của trang so sánh để ghi giả thiết và một dòng liên hệ thực tế.
- **`L07-5-10`, `L07-5-11` – Liên kết ví dụ–toán.** Nhiều biểu thức đang viết dưới dạng nội dòng. Cần chuyển những phép tính chính sang tối đa hai khối hiển thị và kiểm tra lại trần bốn ký hiệu nội dòng.

Storyboard còn để chữ “đo” thay cho số đếm thực tế ở nhiều trang. Vì vậy, chưa thể khẳng định toàn bộ các trang đạt trần âm tiết và trung vị của deck trước khi có kết quả kiểm tra trên bản dựng.

### Phân bổ lại 20 phút

Có thể giữ tổng thời lượng và điều chỉnh trọng tâm:

- `L07-5-00`–`L07-5-03`: 7 phút cho sự khác nhau giữa hai mục tiêu và chạy tay.
- `L07-5-04`: 3 phút cho điểm cố định và phép kiểm tra nhất quán.
- `L07-5-05`–`L07-5-06`: 4 phút cho cơ chế phân kỳ.
- `L07-5-07`–`L07-5-08`: 2 phút cho định nghĩa và phi ví dụ.
- `L07-5-09`: 1 phút cho câu hỏi.
- `L07-5-10`–`L07-5-11`: 3 phút cho bài tập tổng hợp.

So với phương án hiện tại, chuyển một phút từ phần so sánh bộ ba sang trang điểm dừng. Đây là nơi sinh viên phải nối nhiều kiến thức cũ nhất.

---

## 7. Thứ tự ưu tiên sửa trước khi dựng

### Ưu tiên 1 – Sửa những chỗ có thể khiến sinh viên hiểu sai

1. `L07-5-05` bổ sung \(w_0\ne0\) và bước học hằng.
2. `L07-5-04`–`L07-5-05` nói rõ phản ví dụ thuộc bài toán dự đoán bằng TD(0).
3. `L07-5-00`, `L07-5-08` thu hẹp phát biểu về hội tụ khi thiếu một yếu tố.
4. `L07-5-04` phân biệt điểm cố định với hội tụ của thuật toán.
5. `L07-5-01` tránh phát biểu Sarsa luôn dừng ở giá trị của chính sách thăm dò.

### Ưu tiên 2 – Giúp sinh viên tự chạy lại thuật toán

6. `L07-5-01` vẽ hai hành động kế tiếp và chỉ rõ cặp được cập nhật.
7. `L07-5-03` đánh dấu thời điểm hai phương pháp tách nhau, bằng nhau trở lại và cập nhật ngược hướng.
8. `L07-5-04` cho thấy ít nhất một hệ phương trình tạo ra nghiệm.
9. `L07-5-06`, `L07-5-11` nối hệ số đẩy ra, kéo về với hướng cập nhật trung bình.

### Ưu tiên 3 – Hoàn thiện khung trình bày

10. `L07-5-07`–`L07-5-08` sửa nhãn hình, phân loại phi ví dụ và đưa liên hệ Flappy Bird lên mặt trang.
11. `L07-5-09`–`L07-5-10` sửa các cụm từ thành câu hỏi đủ nghĩa.
12. `L07-5-01`, `L07-5-03`, `L07-5-05`, `L07-5-07`, `L07-5-10`, `L07-5-11` kiểm tra kích thước, mật độ và số biểu thức sau khi dựng.

---

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định của học phần.

Tôi không tính điểm trừ cho việc trang tiêu đề mạch không có câu dẫn, hai cải tiến không có trang cài đặt riêng, phản ví dụ không triển khai thành một ví dụ tính tay đầy đủ thứ hai, hoặc bài tập tổng hợp có lời giải ở trang cuối mạch 5. Các lựa chọn này phù hợp với những quyết định đã chốt.

## 9. Bảng điểm

Điểm dưới đây dành cho **storyboard mạch 5 ở phiên bản hiện tại**, trước khi thực hiện các đề xuất sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 – Thấy nhu cầu học từ dữ liệu thăm dò và nguy cơ bất ổn, nhưng phải tự nối mục đích của phản ví dụ TD(0) ở `L07-5-05` với Q-learning. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 – Kể được cách chạy và lý do lấy cực đại, nhưng còn phải tự suy ra vì sao cập nhật hành động nhanh khi dùng giá trị hành động chậm ở `L07-5-01`. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8 – Vòng cải tiến đúng cấu trúc, còn bước chuyển thiếu lý do ở `L07-5-04`–`L07-5-05` và giới hạn định lượng chưa khớp `L07-5-01`. |
| Trực quan hóa | 8 | Mốc 8 – Bảng chạy tay và hình hai trạng thái mang ý chính, nhưng quá trình chọn mục tiêu và cơ chế kéo về ở `L07-5-01`, `L07-5-06` còn thiên về công thức và chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8 – Các số đúng và ví dụ nhất quán, nhưng đường tính sai số, nghiệm cố định và hệ số kỳ vọng còn thiếu ở `L07-5-01`, `L07-5-04`, `L07-5-11`. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7 – Có trực giác phân kỳ và phép tính minh họa, nhưng mệnh đề ở `L07-5-05` thiếu giả thiết và bảo đảm ở `L07-5-08` đang được phát biểu quá rộng. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 – Phép lấy cực đại dẫn đúng tới listing, còn thiếu quan hệ trực tiếp giữa việc bỏ chọn trước hành động, hướng cập nhật và điểm dừng ở `L07-5-02`, `L07-5-04`. |
