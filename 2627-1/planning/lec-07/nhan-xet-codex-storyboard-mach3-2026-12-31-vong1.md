# Nhận xét của Codex: storyboard mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 15 trang (L07-3-00, L07-3-12, L07-3-01, L07-3-02, L07-3-03, L07-3-06, L07-3-07, L07-3-08, L07-3-10, L07-3-05, L07-2-04, L07-3-04, L07-3-09, L07-3-11, L07-2-09).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-3-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo thẩm định storyboard Bài 07 — Mạch 3

**TD(0) bán gradient và điểm cố định TD**
Phạm vi chấm điểm gồm 13 trang `L07-3-00`–`L07-3-12`, thời lượng dự kiến 26 phút. Phần kiểm tra NT-RL-14 đối chiếu thêm với `storyboard-chung.md` và `ghi-chu.md`.

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng mục **Mặt trang** và mô tả hình dự kiến của mạch 3. Tôi giữ nguyên những chỗ sinh viên phải đoán, chưa dùng ghi chú bài giảng để bổ sung lời kể.

### 1.1. Ý đồ của phần này

Monte Carlo gradient phải chờ hết cả lượt mới có mục tiêu để học. TD(0) bán gradient cho phép em cập nhật ngay sau mỗi chuyển, bằng cách dùng giá trị đang ước lượng ở trạng thái kế tiếp.

Đổi lại, TD hướng tới một điểm cố định khác với điểm làm sai số giá trị nhỏ nhất. Phần này tìm điểm đó, giải thích điều kiện hội tụ và so sánh sai số của hai phương pháp.

Em kể được ý đồ chung từ `L07-3-00`, `L07-3-01`, `L07-3-10`. Tuy nhiên, vì sao thay mục tiêu lại làm thay đổi điểm hội tụ thì **không rút ra được từ trang chiếu** `L07-3-02`–`L07-3-03` một cách trọn vẹn.

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo gradient — `L07-3-01`, `L07-3-04`, `L07-3-05`, `L07-3-10`

**Ý tưởng.** Dùng lợi tức thực sự nhận được sau khi ghé một trạng thái để sửa dự đoán tại trạng thái đó.

Em hiểu cách làm như sau.

1. Chạy một lượt theo chính sách đang đánh giá.
2. Chờ lượt kết thúc để biết lợi tức của từng lần ghé.
3. So sánh lợi tức với giá trị đang dự đoán.
4. Sửa tham số theo độ lệch và đặc trưng của trạng thái được ghé.
5. Lặp lại trên các lượt tiếp theo.

Phương pháp này có mục tiêu không chệch và hướng tới cực tiểu sai số giá trị. Hạn chế là ở lượt đầu của xe đua, phải chờ bốn chuyển mới bắt đầu học được.

Lý do mục tiêu không chệch dẫn tới cực tiểu sai số giá trị **không rút ra được từ trang chiếu** `L07-3-10` nếu chỉ đọc mạch này. Đây là kết quả được kế thừa từ mạch 2.

#### TD(0) bán gradient — `L07-3-01`–`L07-3-05`

**Ý tưởng.** Dùng phần thưởng vừa nhận và dự đoán hiện có về tương lai để sửa dự đoán hiện tại, ngay khi vừa quan sát một chuyển.

Em có thể chạy thuật toán bằng lời.

1. Khởi tạo các tham số bằng không.
2. Bắt đầu một lượt, quan sát trạng thái hiện tại.
3. Chọn hành động theo chính sách đang đánh giá.
4. Quan sát phần thưởng và trạng thái kế tiếp.
5. Nếu lượt kết thúc thật, dùng phần thưởng làm mục tiêu. Nếu còn tiếp tục, cộng thêm giá trị chiết khấu của trạng thái kế tiếp.
6. So sánh mục tiêu với dự đoán tại trạng thái vừa rời khỏi.
7. Giữ nguyên mục tiêu trong lúc tính hướng sửa tham số.
8. Sửa tham số theo độ lệch, bước học và đặc trưng của trạng thái vừa rời khỏi.
9. Dùng ngay tham số mới cho chuyển tiếp theo. Khi hết lượt hoặc đạt giới hạn bước, bắt đầu lượt mới.

Thuật toán giải quyết được việc phải chờ hết lượt vì mọi dữ liệu cần cho một lần cập nhật đều có ngay sau một chuyển.

Hai điểm khác Monte Carlo gradient là thời điểm cập nhật và cách lập mục tiêu. Thủ tục sửa tham số vẫn dùng lại được.

Em còn vướng ba chỗ.

- Vì sao dự đoán ở trạng thái kế tiếp có thể thay cho phần lợi tức chưa quan sát được — **không rút ra được từ trang chiếu** `L07-3-01`–`L07-3-02` ngoài việc đây là công thức đã học.
- Vì sao bỏ đạo hàm qua mục tiêu khiến lập luận cực tiểu sai số của Monte Carlo không còn dùng được — **không rút ra được từ trang chiếu** `L07-3-03`.
- Vì sao cả hai lượt đều kết thúc ở tham số âm năm, trong khi điểm hội tụ được giới thiệu sau đó lại gần âm một — **không rút ra được từ trang chiếu** `L07-3-05`–`L07-3-06`.

#### Hướng gradient đầy đủ — `L07-3-03`

**Ý tưởng.** Khi tham số thay đổi, tính đến cả sự thay đổi của dự đoán hiện tại lẫn sự thay đổi của mục tiêu.

Em thấy hai mũi tên cùng chiều. Hướng bán gradient dài hơn vì bỏ đi một phần có dấu âm. Em có thể lấy độ dài của hướng bán gradient rồi trừ phần chênh lệch để được hướng còn lại.

Tuy nhiên, đại lượng mà hướng gradient đầy đủ đang làm giảm, cách tính hướng đó từ hai đặc trưng và lý do không dùng nó trong thuật toán vừa học đều **không rút ra được từ trang chiếu** `L07-3-03`.

Em cũng chưa biết mũi tên biểu diễn hướng trước khi nhân bước học hay lượng thay đổi thực sự của tham số.

#### TD(0) dạng bảng — `L07-3-00`, `L07-3-03`

**Ý tưởng.** Nếu mỗi trạng thái có một đặc trưng chỉ thị riêng, cập nhật chỉ thay đổi ô của trạng thái vừa ghé.

Em hiểu đây là trường hợp riêng của TD(0) bán gradient. Với chuyển từ Nóng về Mát, chỉ ô Nóng đổi.

Tuy nhiên, vì sao cùng chuyển ấy lại cho độ lệch bằng năm phần tư khi dùng đặc trưng chỉ thị, trong khi trước đó bằng một phần tư, thì **không rút ra được từ trang chiếu** `L07-3-03`. Em không thấy hai giá trị đang lưu trong bảng trước chuyển này.

#### TD bình phương tối thiểu (LSTD) — `L07-3-10`

**Ý tưởng.** Dùng một tập chuyển đã thu thập để ước lượng các thành phần của phương trình điểm cố định rồi giải trực tiếp.

Em hiểu cách làm ở mức khái quát là thu thập chuyển, ước lượng ma trận và vector, sau đó giải phương trình để tìm tham số. Cách này khác TD(0) bán gradient ở chỗ tìm nghiệm từ cả tập dữ liệu.

Cách một chuyển đóng góp vào hai đại lượng cần ước lượng và tình huống thực tế nên dùng phương pháp này **không rút ra được từ trang chiếu** `L07-3-10`.

### 1.3. Các công thức chính

#### Mục tiêu và sai số TD — `L07-3-01`, `L07-3-02`

\[
Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w),
\qquad
\delta_t=Y_t-\hat v(S_t,w).
\]

Em đọc được rằng phần thưởng là thứ vừa nhận, hệ số chiết khấu làm giảm trọng lượng của tương lai, còn dự đoán ở trạng thái kế đại diện cho phần tương lai chưa quan sát.

Lấy mục tiêu trừ dự đoán hiện tại cho biết dự đoán đang thấp hay cao so với mục tiêu.

Ở chuyển đầu tiên, phần thưởng bằng hai và dự đoán tương lai bằng không, nên mục tiêu và sai số đều bằng hai.

#### Cập nhật bán gradient — `L07-3-02`

\[
w\leftarrow w+\alpha\delta_t\nabla_w\hat v(S_t,w).
\]

Em hiểu bước học quyết định sửa nhiều hay ít. Sai số TD quyết định chiều sửa. Đạo hàm cho biết thay tham số nào thì dự đoán hiện tại thay đổi, và ở hàm tuyến tính nó bằng đặc trưng của trạng thái hiện tại.

Ở chuyển đầu, tham số tăng từ không lên một nửa.

Em hiểu thao tác giữ mục tiêu cố định khi lấy đạo hàm. Việc mục tiêu thay đổi thế nào nếu tham số thay đổi vẫn **không rút ra được từ trang chiếu** `L07-3-02`.

#### Hai hướng cập nhật — `L07-3-03`

\[
\delta_1=1+\tfrac12\cdot\tfrac12\cdot1
-\tfrac12\cdot2=\tfrac14.
\]

Em nhận ra phần thưởng bằng một, dự đoán tương lai bằng một nửa, dự đoán hiện tại bằng một. Sai số còn một phần tư.

Từ hình, hướng bán gradient bằng một nửa, hướng đầy đủ bằng ba phần tám, chênh nhau một phần tám.

Công thức tổng quát sinh ra hướng đầy đủ và ý nghĩa của dấu âm trong phần bị bỏ **không rút ra được từ trang chiếu** `L07-3-03`.

#### Hướng cập nhật trung bình và điểm cố định — `L07-3-06`

\[
\mathbb E[\delta_t x(S_t)]=\mathbf c-\mathbf Aw.
\]

Em hiểu đây là hướng sửa trung bình nếu tạm giữ nguyên tham số và quan sát nhiều chuyển.

- \(\mathbf c\) chứa phần thưởng có cân theo đặc trưng.
- \(\mathbf A\) chứa quan hệ giữa đặc trưng hiện tại và đặc trưng kế tiếp đã chiết khấu.
- Khi hai phần cân bằng, hướng sửa trung bình bằng không. Giải phương trình đó cho điểm cố định TD.

Em tính được nghiệm từ \(\mathbf A=35/32\) và \(\mathbf c=-9/8\).

Nhưng nguồn gốc của \(3/8,\ 13/8,\ 3/2,\ -9/2\), vai trò của hai trọng số \(3/4,\ 1/4\) và cách đi từ cập nhật từng chuyển tới phương trình trung bình **không rút ra được từ trang chiếu** `L07-3-06` nếu không quay lại các trang trước.

#### Toán tử Bellman chiếu — `L07-3-07`

\[
\Phi w=\Pi T_\pi(\Phi w).
\]

Em hiểu một điểm trên đường thẳng biểu diễn hai dự đoán mà cùng một tham số có thể tạo ra. Áp toán tử Bellman đưa điểm ấy tới một cặp giá trị khác. Chiếu trở lại đường thẳng mà về đúng chỗ cũ thì đó là điểm cố định TD.

Monte Carlo lại lấy nghiệm đúng rồi chiếu xuống đường thẳng.

Em nhìn thấy hai điểm khác nhau trên hình. Tuy nhiên, tiêu chuẩn chọn điểm chiếu, cách tính phép chiếu và lý do phương trình này tương đương với \(\mathbf Aw=\mathbf c\) **không rút ra được từ trang chiếu** `L07-3-07`.

#### Hội tụ và cận sai số — `L07-3-08`

\[
\overline{\mathrm{VE}}(w_{\mathrm{TD}})
\leq
\frac{1}{1-\gamma}\min_w\overline{\mathrm{VE}}(w).
\]

Em hiểu vế trái là sai số tại điểm TD hướng tới. Vế phải lấy sai số tốt nhất có thể đạt được rồi nhân một hệ số phụ thuộc vào chiết khấu. Cận này dành cho nhiệm vụ tiếp diễn.

Ở xe đua, sai số của TD bằng \(76/75\) lần sai số nhỏ nhất, tức lớn hơn khoảng \(1,3\%\).

Điều kiện cụ thể của phân bố dùng trong cận, cách tính con số \(6,546\) và lý do hướng trung bình kéo tham số về nghiệm **không rút ra được từ trang chiếu** `L07-3-08`.

#### Ma trận xác định dương — `L07-3-09`

\[
\mathbf A=\Phi^\top B\Phi,
\qquad B=D(I-\gamma P_\pi).
\]

Em hiểu tác giả tách một ma trận trung gian để kiểm tra dấu của các phần tử, tổng hàng và tổng cột. Dữ liệu theo chính sách được dùng ở bước kiểm tra tổng cột.

Em có thể cộng các số trong ma trận xe đua để kiểm tra kết quả.

Vì sao tính xác định dương bảo đảm hướng cập nhật kéo về nghiệm, và vì sao đổi phân bố dữ liệu có thể làm hỏng lập luận, **không rút ra được từ trang chiếu** `L07-3-09` một cách trực quan.

#### Hai nghiệm trong bảng so sánh — `L07-3-10`

\[
w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu,
\qquad
w_{\mathrm{TD}}=\mathbf A^{-1}\mathbf c.
\]

Em phân biệt được một bên tìm cực tiểu sai số giá trị, một bên tìm điểm cân bằng của cập nhật trung bình.

Ý nghĩa riêng của \(\Sigma_\mu,z_\mu\) **không rút ra được từ trang chiếu** `L07-3-10` nếu chỉ đọc mạch 3. Hai ký hiệu này được kế thừa từ mạch 2.

---

## 2. Nhận xét tổng quan sau khi đối chiếu nguồn

**Điểm mạnh nhất của mạch là việc giữ nguyên hai lượt xe đua để so sánh hai thuật toán. Điểm yếu nhất là đoạn chuyển từ kết quả chạy tay sang điểm cố định và bảo đảm hội tụ.**

Nửa đầu cho sinh viên thấy một cải tiến rất cụ thể. Sau một chuyển đã có thể học. Nửa sau chuyển khá nhanh sang kỳ vọng, phương trình ma trận, phép chiếu và tính xác định dương. Sinh viên dễ theo được phép tính nhưng khó giải thích vì sao cần từng công cụ.

Tôi đã tính lại độc lập bằng phân số chính xác. Cả bảy hàng chạy tay ở `L07-3-05` đều đúng. Các kết quả sau cũng khớp với Ví dụ 07.11–07.12 của `ghi-chu.md`:

\[
\mathbf A=\frac{35}{32},\qquad
\mathbf c=-\frac98,\qquad
w_{\mathrm{TD}}=-\frac{36}{35},\qquad
w_{\mathrm{MC}}=-\frac{96}{119}.
\]

\[
T_\pi(\Phi w_{\mathrm{TD}})
=\left(\frac67;-\frac{171}{35}\right),\qquad
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}.
\]

Vấn đề cần sửa chủ yếu là đường dẫn tới các số và cách sinh viên diễn giải kết quả.

## 3. Những điểm cần sửa trước khi dựng trang

### 3.1. Giải thích vì sao cùng kết thúc ở \(w=-5\) nhưng có hai điểm hội tụ

**Trang `L07-3-05`–`L07-3-06` · Mạch dẫn dắt; Liên kết ví dụ–toán; Hiểu trực quan thuật toán.**

Đây là điểm trừ lớn nhất.

Sinh viên vừa xem hai lượt, cả hai thuật toán đều cho cùng kết quả cuối lượt. Ngay sau đó, tác giả giới thiệu một phương trình cho nghiệm khác hẳn. Hai kết quả đều đúng nhưng đang trả lời hai câu hỏi khác nhau.

Ở bước cuối của cả hai lượt, hai phương pháp đều có mục tiêu \(-10\), đặc trưng tại Nóng bằng \(2\), bước học bằng \(1/4\). Vì vậy:

\[
w_{\mathrm{mới}}
=w+\tfrac14(-10-2w)\cdot2=-5.
\]

Giá trị trước cập nhật bị triệt tiêu hoàn toàn. Đây là lý do hai cột gặp nhau ở cuối lượt, được giải thích trong Ví dụ 07.10 và Bài tập 07.3 của ghi chú.

**Đề xuất sửa `L07-3-05`.**

Giữ nguyên bảng hiện dần. Thay câu kết bằng một lần hiện cuối gồm phép tính trên và câu:

> Với bước học này, chuyển cuối luôn đưa cả hai tham số về \(-5\).

Đánh dấu đồng thời hai ô cuối của từng lượt. Dùng đường viền chung để cho thấy đây là kết quả của cùng một chuyển kết thúc.

**Đề xuất sửa `L07-3-06`.**

Thay câu mở đầu bằng:

> Để tìm điểm tới khi bước học giảm dần, xét hướng cập nhật trung bình.

Sau đó mới nêu giả thiết giữ \(w\) cố định khi lấy kỳ vọng.

Như vậy sinh viên phân biệt được kết quả của một lần chạy với bước học hằng và giới hạn khi học qua nhiều lượt với bước học thỏa Robbins–Monro.

### 3.2. Cho thấy mục tiêu cũng phụ thuộc vào tham số

**Trang `L07-3-02`–`L07-3-03` · Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán; Trực quan hóa.**

Hiện tại, câu “coi mục tiêu như số đã biết” mô tả đúng thao tác nhưng chưa cho thấy tại sao thao tác ấy đáng chú ý.

Ở chuyển đầu, \(w=0\) khiến phần dự đoán tương lai bằng không. Đây là ví dụ tốt để tính tay, nhưng chưa làm lộ sự phụ thuộc của mục tiêu vào \(w\).

Chuyển thứ hai mới là nơi thích hợp để giải thích tên gọi bán gradient.

**Đề xuất hình thay cho phần trên của `L07-3-03`.**

Vẽ một nút tham số \(w=1/2\) với hai nhánh.

- Nhánh trái đi tới dự đoán tại Nóng, bằng \(1\).
- Nhánh phải đi tới dự đoán tại Mát, bằng \(1/2\), rồi tới mục tiêu bằng \(5/4\).
- Hai nhánh gặp nhau ở sai số TD bằng \(1/4\).
- Khi hiện hướng bán gradient, đánh dấu đường lấy đạo hàm qua dự đoán tại Nóng. Đặt một vạch chặn ở nhánh mục tiêu.
- Khi hiện hướng đầy đủ, mở lại nhánh thứ hai và hiện phần đóng góp \(-1/8\).

Dưới hình giữ hai mũi tên hiện có, nhưng ghi rõ đây là **hướng cập nhật trước khi nhân bước học**.

Có thể thay công thức hiện tại bằng một khối hiển thị:

\[
\begin{aligned}
\delta_1 x(\mathrm N)&=\tfrac14\cdot2=\tfrac12,\\
\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]
&=\tfrac14(2-\tfrac12)=\tfrac38.
\end{aligned}
\]

Câu kết đề xuất:

> Hướng giảm bình phương sai số TD lấy đạo hàm qua cả mục tiêu.

Cần phân biệt rõ ba đại lượng.

- Hướng bán gradient.
- Hướng giảm của \(\tfrac12\delta_t^2\).
- Hướng giảm của sai số giá trị \(\overline{\mathrm{VE}}\).

Hai hướng đầu khác nhau chưa tự chứng minh được kết luận về hướng thứ ba. Kết luận đó nên được kiểm chứng thêm bằng hai nghiệm ở `L07-3-06`–`L07-3-08`.

### 3.3. Tránh đổi cách biểu diễn ngay giữa lúc so sánh hai hướng

**Trang `L07-3-03` · Mạch dẫn dắt; Liên kết ví dụ–toán.**

Trang hiện tại cùng lúc yêu cầu sinh viên theo dõi hai phép so sánh.

- Giữ đặc trưng mức nóng, thay cách lấy đạo hàm.
- Giữ cách cập nhật bán gradient, thay đặc trưng mức nóng bằng đặc trưng chỉ thị.

Đây là hai nguyên nhân khác nhau dẫn tới hai thay đổi số học. Đặc biệt, con số \(5/4\) vừa xuất hiện với vai trò mục tiêu, lại xuất hiện trong vector hướng của trường hợp dạng bảng.

**Đề xuất.** Chuyển hệ quả dạng bảng sang cuối `L07-3-04`, thay cho phần diễn giải dư quanh listing.

> Với đặc trưng chỉ thị, TD(0) dạng bảng là trường hợp riêng của TD(0) bán gradient.

Không cần giữ vector \((0;5/4)\) ở mặt trang nếu chưa đủ chỗ giải thích trạng thái bảng trước cập nhật. Quan hệ tổng quát–riêng vẫn được nêu bằng đúng thuật ngữ tác giả yêu cầu.

### 3.4. Làm rõ nguồn gốc của \(\mathbf A,\mathbf c\)

**Trang `L07-3-06` · Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán; Trực quan hóa.**

Đây là trang có bước nhảy toán học lớn nhất mạch.

Câu “đặc trưng, trừ phần kế chiết khấu” chưa diễn đạt đầy đủ vai trò của \(\mathbf A\). Ma trận còn có nhân với đặc trưng hiện tại và lấy trung bình theo phân bố ghé.

**Đề xuất trình bày theo hai lần hiện.**

Lần đầu, xuất phát từ hướng vừa dùng trong bảng chạy tay và tách thành phần chứa thưởng với phần chứa tham số.

\[
\delta_t x_t
=R_{t+1}x_t
-x_t(x_t-\gamma x_{t+1})^\top w,
\qquad
\mathbb E[\delta_t x_t]=\mathbf c-\mathbf Aw.
\]

Dùng dấu ngoặc dưới hai phần của biểu thức đầu, chú thích bằng lời rằng lấy trung bình lần lượt cho \(\mathbf c\) và \(\mathbf A\). Giải thích ngay trên hình rằng \(x_t\) là đặc trưng hiện tại.

Lần tiếp theo, thay dòng số dài bằng một hình tính toán hai hàng, mỗi hàng ứng với một trạng thái.

- **Mát** có trọng số \(3/4\), đặc trưng \(1\), thưởng trung bình \(3/2\), đặc trưng kế trung bình \(5/4\). Phần chênh sau chiết khấu là \(1-\tfrac12\cdot\tfrac54=3/8\).
- **Nóng** có trọng số \(1/4\), đặc trưng \(2\), thưởng trung bình \(-9/2\), đặc trưng kế trung bình \(3/4\). Phần chênh sau chiết khấu là \(2-\tfrac12\cdot\tfrac34=13/8\).

Dùng hai đường nối từ các cột tương ứng tới kết quả:

\[
\mathbf A=\tfrac{35}{32},\qquad
\mathbf c=-\tfrac98,\qquad
w_{\mathrm{TD}}=-\tfrac{36}{35}.
\]

Các số trung bình lấy từ các cạnh đã có ở `L07-2-04`. Nên sử dụng lại đúng màu và bố cục Mát–Nóng của hình đó.

Sinh viên cần nhận ra rằng thuật toán thực tế chỉ quan sát từng chuyển. Phân bố chuyển và kỳ vọng xuất hiện khi phân tích điểm tới của thuật toán.

### 3.5. Làm cho phép chiếu trở thành một thao tác nhìn thấy được

**Trang `L07-3-07` · Trực quan hóa; Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Hình dự kiến là một lựa chọn tốt. Nó có đủ các đối tượng cần thiết, nhưng đang yêu cầu sinh viên nhìn bốn điểm và nhiều ký hiệu cùng lúc.

Đề xuất dùng chính hình đó với ba lần hiện.

1. **Các dự đoán biểu diễn được.** Hiện đường thẳng qua gốc có hướng \((1;2)\). Chú thích ngắn rằng Nóng luôn bằng hai lần Mát.
2. **Điểm Monte Carlo.** Hiện nghiệm đúng ở ngoài đường, rồi đường chiếu tới điểm \(w_{\mathrm{MC}}\approx-0,807\).
3. **Điểm TD.** Hiện điểm \(w_{\mathrm{TD}}\approx-1,029\), mũi tên Bellman tới \((6/7;-171/35)\), sau đó mũi tên chiếu quay về đúng điểm TD.

Hai điểm trên đường khá gần nhau. Nên thêm một đoạn phóng đại dọc theo đường thẳng, giữ nguyên thứ tự và ghi hai giá trị tham số. Không dịch điểm khỏi vị trí toán học để tránh chồng nhãn.

Cần có một câu giải thích phép chiếu:

> Phép chiếu chọn dự đoán có sai số bình phương nhỏ nhất theo phân bố ghé.

Đặc biệt, phép chiếu có trọng số theo \(\mu\) không nhất thiết vuông góc trong hệ trục thông thường. Hình không nên dùng dấu góc vuông nếu chưa đổi hệ tọa độ phù hợp.

**Phi ví dụ nên có phép kiểm thực sự.** Hiện thêm tại điểm Monte Carlo:

\[
\mathbf Aw_{\mathrm{MC}}
=-\tfrac{15}{17}\ne-\tfrac98=\mathbf c.
\]

Đây là một phi ví dụ tốt vì điểm Monte Carlo nằm trong tập hàm biểu diễn được và chỉ vi phạm điều kiện điểm cố định TD. Dùng phép kiểm này thay cho câu khẳng định hiện tại.

### 3.6. Nối tính xác định dương với chuyển động của tham số

**Trang `L07-3-08`–`L07-3-09` · Cân bằng trực giác–chứng minh; Trực quan hóa; Từ lý thuyết đến thuật toán.**

`L07-3-09` đưa ra một ý tưởng chứng minh có nội dung thực chất. Điểm thiếu nằm ở lý do sinh viên cần chứng minh tính xác định dương.

Với chính ví dụ xe đua, hướng trung bình có dạng:

\[
\mathbf c-\mathbf Aw
=-\tfrac{35}{32}\left(w+\tfrac{36}{35}\right).
\]

Chỉ cần một trục số đã giải thích được ý nghĩa của kết quả này.

**Hình đề xuất cho `L07-3-08`.**

- Đánh dấu \(w_{\mathrm{TD}}=-36/35\) ở giữa.
- Bên trái, tại \(w=-2\), vẽ mũi tên hướng sang phải.
- Bên phải, tại \(w=0\), vẽ mũi tên hướng sang trái.
- Tại điểm cố định, đánh dấu hướng trung bình bằng không.

Chú thích:

> Ở hai phía của điểm cố định, hướng trung bình đều kéo tham số về nghiệm.

Có thể chuyển phần cận sai số và tỉ số thực nghiệm sang `L07-3-10`, nơi có trần 80 âm tiết. Khi ấy `L07-3-08` tập trung vào hội tụ và trực giác của điều kiện xác định dương.

Ở `L07-3-09`, giữ bốn ý chứng minh nhưng làm nổi bật quan hệ:

\[
\eta^\top-\eta^\top P_\pi=h^\top.
\]

Câu giải thích nên cho biết chính sách sinh ra tần suất ghé cũng phải là chính sách tạo ra ma trận chuyển. Nhờ đó, sinh viên hiểu chính xác nơi chứng minh có thể hỏng khi học khác chính sách.

Đây cũng là sự chuẩn bị trực tiếp cho phản ví dụ ở mạch 5.

## 4. Kiểm tra trình tự NT-RL-14 theo mười bước

Phần này đối chiếu sơ đồ ở mục 1.5, 1.10 và bản đồ mạch của `storyboard-chung.md`. Các mạch ngoài mạch 3 chỉ có thông tin quy hoạch chung trong bộ tệp được cung cấp, nên có thể kiểm tra thứ tự và phạm vi dự kiến, chưa thể xác nhận toàn bộ chữ mặt trang của chúng.

### Bước 1. Bài toán

**Dự đoán — `L07-1-05`, `L07-1-07`.** Có giới hạn của bảng tra và bài toán dự đoán có tham số. Mạch 1 đã dự kiến số liệu Lunar Lander với 1.896 trong 9.216 ô có ước lượng.

**Điều khiển — `L07-1-04`, `L07-4-01`.** Sơ đồ neo có bài toán điều khiển, nhưng ánh xạ chi tiết đặt định nghĩa bài toán điều khiển ở `L07-4-01`.

**Điểm trừ về Mạch dẫn dắt của toàn bài.** Mục 1.5 và 1.10 chưa xác nhận rõ nơi mặt trang mở đầu nêu cả hai bài toán với hai hàm \(\hat v\) và \(\hat q\), như tác giả yêu cầu.

Đề xuất `L07-1-07` giới thiệu ngắn hai việc cần làm ngay cạnh nhau, giữ phần đặc tả điều khiển đầy đủ ở `L07-4-01`. `L07-1-05` cần nói rõ cả ba giới hạn của bảng tra gồm kích thước, trạng thái liên tục và khả năng khái quát.

### Bước 2. Ví dụ chung

**Dự đoán — `L07-1-06`, `L07-2-10`, `L07-3-05`.** Đúng ví dụ xe đua, đặc trưng mức nóng và hai lượt của Bài 05. Mạch 3 giữ nguyên dữ liệu khi đổi thuật toán.

**Điều khiển — `L07-4-02`.** Mở rộng đặc trưng mức nóng sang cặp trạng thái–hành động, phù hợp với bài toán điều khiển.

**Lưu ý về Mạch dẫn dắt.** Mục 1.8 của storyboard chung cho biết hai lượt chỉ được giới thiệu ở `L07-2-10`. Để khớp yêu cầu mở đầu, `L07-1-06` nên nhận diện ngay hai lượt bằng một dải chuyển ngắn hoặc câu chỉ rõ hai lượt được dùng lại từ Bài 05. Phần tính tay vẫn để ở mạch thuật toán.

### Bước 3. Ứng dụng thực tế có nguồn

`L07-1-09` và `L07-4-03` đã có vị trí trước phần tính chất của mỗi bài toán. Ghi chú có các nguồn cụ thể về cờ đam của Samuel, điều khiển bộ nhớ DRAM và Atari.

Tuy nhiên, mục 1.10 của storyboard chung chỉ xác nhận năm và nguồn ở ghi chú diễn giả.

**Điểm trừ về Mạch dẫn dắt nếu nguồn không xuất hiện trên mặt trang.** Sinh viên đọc độc lập cần nhận ra ứng dụng xuất phát từ đâu. Có thể ghi tác giả và năm ngay trong hàng tương ứng của hình, chẳng hạn “Samuel (1959)” và “İpek và cộng sự (2008)”, đồng thời giữ thông tin thư mục đầy đủ ở trang tài liệu.

### Bước 4. Tính chất của bài toán

- `L07-2-01`–`L07-2-07` đi từ hàm tuyến tính, đặc trưng, sự lan truyền cập nhật tới phân bố ghé và sai số giá trị.
- `L07-4-04` nêu giới hạn của tập chính sách tham lam biểu diễn được.

Trình tự phù hợp. `L07-2-02` đã được giao nhiệm vụ phát biểu cả dạng bảng và gộp trạng thái là trường hợp riêng của đặc trưng tuyến tính.

### Bước 5. Ý tưởng kèm cập nhật tính tay

- Monte Carlo gradient ở `L07-2-08`.
- TD(0) bán gradient ở `L07-3-02`, `L07-3-03`.
- Sarsa bán gradient ở `L07-4-05`.
- Q-learning bán gradient ở `L07-5-01`.

Đủ vị trí và có số cụ thể. Riêng `L07-3-03` cần tách rõ lý do xuất hiện bán gradient như góp ý ở mục 3.2.

### Bước 6. Listing và chạy tay ngay sau đó

Bốn cặp trang đều được bố trí đúng thứ tự:

- `L07-2-09` → `L07-2-10`.
- `L07-3-04` → `L07-3-05`.
- `L07-4-06` → `L07-4-07`.
- `L07-5-02` → `L07-5-03`.

`L07-3-04` chia thủ tục có tên, hai cột nằm trong giới hạn dòng. `L07-3-05` hiện dần từng hàng và có cột Monte Carlo để đối chiếu.

**Điểm trừ nhỏ về Mạch dẫn dắt — `L07-3-05`.** Cột Monte Carlo có thể khiến sinh viên tưởng thuật toán cũng cập nhật ngay sau từng chuyển. Nên đổi tiêu đề cột thành “Monte Carlo sau lượt” hoặc đặt một dấu ngoặc bao quanh cột với chú thích “Tính khi hết lượt”.

### Bước 7. Cài đặt

`L07-2-11` và `L07-4-08` được đặt đúng sau chạy tay của hai thuật toán chính.

Hai cải tiến không cần trang cài đặt riêng. Vì vậy, **không trừ điểm** `L07-3-04` và `L07-5-02` vì thiếu trang này.

Riêng `L07-3-04` có thể tận dụng một dòng lưu ý ngắn để giải thích sự khác biệt giữa kết thúc thật và cắt lượt:

> Khi đạt giới hạn bước, mục tiêu vẫn dùng giá trị trạng thái kế nếu lượt chưa kết thúc thật.

Điểm này có ngay trong listing nhưng dễ bị bỏ qua khi sinh viên tự đọc.

### Bước 8. Đánh giá

**Monte Carlo gradient — `L07-2-12`–`L07-2-14`.** Có định lý, ý tưởng chứng minh, giới hạn chờ hết lượt, chi phí và các loại sai số theo storyboard chung.

**TD(0) bán gradient — `L07-3-06`–`L07-3-10`.** Đủ các chủ đề cần thiết, gồm điểm cố định, điều kiện hội tụ, sai số, độ chệch–phương sai và chi phí. Cần cải thiện đường dẫn từ bảng chạy tay tới các kết quả này.

**Sarsa bán gradient — `L07-4-09`.** Kế hoạch đã có điểm dừng nhất quán, bảo đảm và chi phí. Cần kiểm tra mặt trang có phân biệt trường hợp chính sách cố định với chính sách thay đổi theo tham số hay không, theo Nhận xét 07.25. Phần đánh giá độ chệch–phương sai chưa được thể hiện rõ trong bản đồ chung.

**Q-learning bán gradient — `L07-5-04`–`L07-5-08`.** Có điểm dừng, phản ví dụ và bộ ba bất ổn. Cần nói rõ Mệnh đề 07.28 là phản ví dụ của TD(0) bán gradient khi học khác chính sách trên mảnh hai trạng thái. Không nên giới thiệu nó như một phép chạy trực tiếp Q-learning bán gradient trên xe đua.

### Bước 9. Cải tiến

**Dự đoán — `L07-3-01`.** Mở vòng cải tiến tốt. Con số bốn chuyển khiến giới hạn của Monte Carlo trở nên cụ thể.

**Điều khiển — `L07-5-01`.** Có điểm dừng của Sarsa và sự khác biệt giữa mục tiêu dùng hành động đã chọn với mục tiêu cực đại.

Cả hai vòng rút gọn đều đúng cấu trúc. Không cần bổ sung vòng thuật toán đầy đủ.

Nên giữ câu nối từ dự đoán sang điều khiển ở `L07-4-01` như storyboard đã dự kiến. Đây là chỗ thích hợp để chuyển từ đánh giá một chính sách sang chọn hành động.

### Bước 10. Câu hỏi và bài tập

- Mạch 1 có `L07-1-08`.
- Monte Carlo gradient có `L07-2-15`, `L07-2-16`.
- TD(0) bán gradient có `L07-3-11`, `L07-3-12`.
- Sarsa bán gradient có `L07-4-10`, `L07-4-11`.
- Q-learning bán gradient có `L07-5-09`, bài tổng hợp `L07-5-10` và lời giải `L07-5-11`.

Đúng quy hoạch. `L07-3-12` khớp cả ba ý của Bài tập 07.4 trong ghi chú và không đưa lời giải lên mặt trang.

Bài tập tổng hợp được đặt đúng cuối mạch nội dung cuối. Cần giữ nhãn “Lời giải:” trên `L07-5-11`.

**Kết luận về trình tự.** Mạch 3 tuân thủ thứ tự của một vòng cải tiến. Điểm trừ về dẫn dắt nằm chủ yếu ở các đoạn chuyển ý bên trong vòng, đặc biệt `L07-3-05` → `L07-3-06`, và một số nội dung mở đầu chưa được xác nhận rõ trong storyboard chung. Không có lý do yêu cầu tăng số trang.

## 5. Kiểm tra khung khái niệm và độ chính xác

### 5.1. Cập nhật bán gradient

**Trang `L07-3-01`–`L07-3-04`, `L07-3-10` · Hiểu trực quan thuật toán; Mạch dẫn dắt.**

Khung hiện tại đã có nhu cầu, định nghĩa, ví dụ và phi ví dụ.

Phi ví dụ ở `L07-3-03` được chọn đúng về mặt sư phạm. Hướng đầy đủ dùng cùng chuyển, cùng tham số, cùng mục tiêu, chỉ vi phạm thuộc tính giữ mục tiêu cố định khi lấy đạo hàm.

Phần còn thiếu là phát biểu thuộc tính bị vi phạm ngay trên mặt trang và liên hệ thực tế cụ thể.

Có thể dùng dòng cuối `L07-3-10` để liên hệ với Tình huống 07.1 của ghi chú:

> Trong thực hành Lunar Lander, TD(0) cập nhật sau từng chuyển của lượt bay.

Đây là một liên hệ thực tế ngắn, không tạo thêm ví dụ tính tay.

### 5.2. Điểm cố định TD

**Trang `L07-3-06`–`L07-3-10` · Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

Định nghĩa bằng hướng trung bình bằng không và ví dụ xe đua đều đã có. Phi ví dụ \(\Pi v_\pi\) phù hợp nhưng chưa cho thấy phép kiểm thất bại.

Nên sắp xếp nội dung theo thứ tự sau trong các trang đang có:

1. `L07-3-06` xác định điểm cố định từ cập nhật trung bình và tính nghiệm.
2. `L07-3-07` kiểm tra nghiệm TD bằng hình, sau đó kiểm tra nghiệm Monte Carlo không thỏa điều kiện.
3. `L07-3-08`, `L07-3-09` giải thích điều kiện hội tụ.
4. `L07-3-10` liên hệ với cách tìm nghiệm từ dữ liệu đã thu thập.

Câu LSTD hiện tại chưa nêu tên tiếng Việt và chưa gắn với ứng dụng. Đề xuất thay bằng:

> TD bình phương tối thiểu (least-squares TD, LSTD) giải hệ ước lượng từ các chuyển đã thu thập trong Lunar Lander.

Không cần mở thêm một vòng thuật toán cho LSTD.

### 5.3. Phép chiếu có trọng số và toán tử Bellman chiếu

**Trang `L07-3-07` · Liên kết ví dụ–toán; Mạch dẫn dắt.**

Đây là khái niệm mới đang được giới thiệu bằng tên và hình trước khi sinh viên có tiêu chuẩn xác định phép chiếu.

Giải pháp tiết kiệm nhất là chuẩn bị khái niệm phép chiếu ở `L07-2-07`, ngay lúc tìm cực tiểu sai số có trọng số. Sang `L07-3-07`, sinh viên chỉ còn học phép hợp thành giữa toán tử Bellman đã biết và phép chiếu đã gặp.

Điều này cũng giúp tuân thủ giới hạn một phần tử mới trên mỗi trang.

### 5.4. Điều kiện hội tụ

**Trang `L07-3-00`, `L07-3-08`, `L07-3-09`, `L07-3-11` · Cân bằng trực giác–chứng minh; Ý đồ của mạch.**

Cụm khóa “dữ liệu theo chính sách bảo đảm hội tụ về điểm cố định đó” ở `L07-3-00` quá mạnh khi đứng độc lập. Định lý 07.19 còn có giả thiết về hàm tuyến tính, hạng của đặc trưng, bước học và điều kiện dữ liệu.

Nên rút gọn thành cụm kiến thức:

> điều kiện hội tụ khi học theo chính sách

Ở `L07-3-08`, cần ghi rõ \(\mu\) là phân bố ghé sinh bởi chính sách đang đánh giá và các cột đặc trưng độc lập trên tập trạng thái có trọng số dương.

Một cách viết gọn:

> **Giả thiết:** Các lượt do chính sách được đánh giá sinh ra. Đặc trưng tuyến tính độc lập trên các trạng thái được ghé. Bước học thỏa Robbins–Monro.

Các giả thiết kỹ thuật chung còn lại cần được xác nhận ở trang quy ước của bài.

Ở `L07-3-09`, cụm “tổng hàng dương” cần giới hạn trên các trạng thái có \(\mu(s)>0\), đúng như ghi chú.

Ở `L07-3-11`, lời giải “\(\mathbf A\) xác định dương thì hội tụ” cần đặt trong giả thiết của câu hỏi. Tính xác định dương riêng lẻ chưa đủ cho mọi lịch bước học và mọi phân bố lấy mẫu.

### 5.5. Cận sai số và tỉ số thực nghiệm

**Trang `L07-3-08` · Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Storyboard đã sửa đúng một điểm quan trọng khi không thay số xe đua trực tiếp vào cận (9.14).

Tuy nhiên, hai công thức đang đặt liên tiếp dưới nhãn “Bảo đảm: nhiệm vụ tiếp diễn”. Sinh viên có thể đọc nhầm dòng xe đua thành một trường hợp áp dụng định lý.

Nên tách bằng hai nhãn hợp lệ:

- **Bảo đảm:** Chỉ xét nhiệm vụ tiếp diễn với \(\mu\) là phân bố dừng của chính sách.
- **Ví dụ.** Với xe đua theo lượt, sai số tại điểm TD lớn hơn cực tiểu khoảng \(1,3\%\).

Nếu chuyển sang `L07-3-10`, có thể trình bày phép so sánh bằng hai dòng số đã tính:

\[
\overline{\mathrm{VE}}(w_{\mathrm{MC}})\approx6,460,\qquad
\overline{\mathrm{VE}}(w_{\mathrm{TD}})\approx6,546.
\]

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}.
\]

Trong trường hợp này giữ công thức cận ở `L07-3-08` để mỗi trang không vượt hai công thức hiển thị.

### 5.6. Bảng so sánh

**Trang `L07-3-10` · Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Bảng hiện có sáu hàng, nhưng một số ô chưa trả lời trực tiếp tiêu chí ở đầu hàng.

- “Phương sai” đi với “cả phần còn lại” và “một bước” mới chỉ mô tả nguồn ngẫu nhiên.
- “Bảo đảm” đi với “gradient thật” và “chỉ theo chính sách” đang so sánh hai loại thuộc tính khác nhau.
- “Chệch khi \(\hat v\ne v_\pi\)” dễ được hiểu là mọi sai số xấp xỉ đều bắt buộc gây chệch tại mọi trạng thái. Sai số ở các trạng thái kế có thể triệt tiêu khi lấy kỳ vọng.

Nên sửa phần chữ trong các hàng theo hướng sau.

- **Độ chệch của mục tiêu.** Monte Carlo không chệch cho giá trị thật. TD có thể chệch do dùng dự đoán kế tiếp.
- **Phương sai của mục tiêu.** Monte Carlo chịu ngẫu nhiên của cả phần lượt còn lại. TD chịu ngẫu nhiên của một chuyển khi giữ tham số cố định.
- **Điểm tới.** Monte Carlo đạt cực tiểu sai số giá trị. TD đạt điểm cố định Bellman chiếu.
- **Chi phí.** Cả hai có chi phí tính toán tuyến tính theo số đặc trưng mỗi bước. Monte Carlo phải giữ lượt, TD không cần giữ lượt.

Có thể thay hàng “bảo đảm” hiện tại bằng một câu chung dưới bảng về các giả thiết hội tụ đã nêu. Cách này tránh làm sinh viên hiểu rằng chỉ TD mới cần điều kiện về phân bố dữ liệu.

## 6. Rà soát trình bày và mật độ

### Trang tiêu đề mạch

**`L07-3-00` · Ý đồ của mạch.**

Đúng cấu trúc số mạch, tên mạch và năm cụm khóa. Không cần thêm câu dẫn.

Năm cụm hiện tại hơi dài và có một khẳng định hội tụ thiếu điều kiện. Có thể dùng:

- cập nhật ngay sau mỗi chuyển
- bán gradient giữ mục tiêu cố định
- TD(0) dạng bảng là trường hợp riêng
- điểm cố định Bellman chiếu
- điều kiện hội tụ theo chính sách

Đây đều là kiến thức sinh viên thu được sau mạch.

### Câu chữ trên mặt trang

**`L07-3-02`, `L07-3-03`, `L07-3-06`, `L07-3-11`, `L07-3-12` · Mạch dẫn dắt.**

Một số cụm phù hợp với ghi chú thiết kế nhưng khi đưa nguyên lên trang sẽ thiếu chủ thể hoặc bối cảnh.

Đề xuất thay trực tiếp:

- `L07-3-02` — “Coi mục tiêu như số đã biết” thành “Khi lấy đạo hàm, thuật toán giữ nguyên mục tiêu TD.”
- `L07-3-03` — “Cùng chuyển, hai hướng cập nhật” thành “Trên cùng chuyển, hai cách lấy đạo hàm cho hai hướng cập nhật.”
- `L07-3-06` — “Giữ \(w\) cố định, \(S_t\sim\mu\)” thành “Xét hướng trung bình khi giữ tham số cố định và lấy mẫu theo phân bố ghé.”
- `L07-3-11` — “Theo chính sách, Robbins–Monro” thành “Trên xe đua chọn đều, với bước học Robbins–Monro, TD(0) bán gradient hội tụ về đâu?”
- `L07-3-12` — “Xe đua, \(\pi_{\mathrm{deu}}\), gộp trạng thái” thành “Xe đua dùng chính sách chọn đều. Gộp Mát và Nóng vào cùng một nhóm.”

### Giới hạn ký hiệu và phần tử mới

**`L07-3-02`, `L07-3-06`–`L07-3-09`, `L07-3-11`, `L07-3-12` · Mạch dẫn dắt; Liên kết ví dụ–toán.**

Đếm trực tiếp các cụm KaTeX nội dòng trong phần chữ cho thấy một số trang đã vượt ngưỡng bốn ngay ở storyboard. Chẳng hạn, `L07-3-02` có năm cụm, `L07-3-08` có sáu, `L07-3-09` có chín. Đây là kiểm tra trên văn bản nguồn, chưa phải kết quả của `deck_lint.py` trên trang đã dựng.

Các trang cần ưu tiên xử lý:

- `L07-3-02` bỏ ký hiệu thời điểm riêng nếu câu đã ghi “chuyển đầu của lượt 1”.
- `L07-3-06` coi \(\mathbf A,\mathbf c\) là hai thành phần của cùng mệnh đề hướng trung bình, giải thích bằng hình tính toán.
- `L07-3-07` giới thiệu trước phép chiếu tại `L07-2-07`, đưa quan hệ toán học chính vào khối hiển thị.
- `L07-3-08` giảm lặp ký hiệu trong phần giả thiết bằng câu tiếng Việt đầy đủ.
- `L07-3-09` chuyển định nghĩa của ma trận trung gian thành một công thức hiển thị, giữ công thức số xe đua làm khối hiển thị thứ hai.
- `L07-3-12` viết câu (a) bằng lời, yêu cầu tính ma trận, vector và hai nghiệm đã học.

Không nên thu nhỏ chữ hoặc kéo nhiều biểu thức độc lập vào cùng một cụm nội dòng chỉ để giảm số đếm.

### Kiểm tra các yêu cầu chung khác

- `L07-1-01` được quy hoạch đúng yêu cầu bìa không có câu luận điểm.
- `L07-2-02` đã có kế hoạch nêu rõ quan hệ trường hợp riêng của bảng tra và gộp trạng thái.
- `L07-3-04` dùng lại thủ tục cập nhật, không định nghĩa lại bước học hoặc toàn bộ TD dạng bảng.
- `L07-3-01` chỉ nhắc lại mục tiêu TD của Bài 05, đúng ranh giới học phần.
- Các ký hiệu mã trang và mã dàn ý đang nằm trong phần dữ liệu thiết kế. Khi dựng cần tiếp tục giữ chúng ngoài mặt trang.
- Các dấu `(1)`, `(2)` dưới công thức là tham chiếu tới chú giải công thức. Không cần biến chúng thành huy hiệu số.
- `L07-3-09` nên giải thích thuật ngữ “xác định dương” ngay khi xuất hiện ở `L07-3-08`, ít nhất bằng ý nghĩa hướng trung bình kéo về nghiệm.

## 7. Phương án chỉnh sửa trong nguyên 13 trang

Toàn bài đã đủ 72 trang, 6 mạch và 120 phút. Không đề xuất thêm trang.

Có thể giữ nguyên toàn bộ mã trang và phân bổ lại trọng tâm như sau.

1. **`L07-3-00`–`L07-3-01`, khoảng 3 phút.** Giữ năm cụm khóa và dải thời gian bốn chuyển. Dùng bản hình chưa hiện số mục tiêu trước khi chúng được tính.
2. **`L07-3-02`–`L07-3-03`, khoảng 4 phút.** Tính tay chuyển đầu, sau đó dùng chuyển thứ hai để minh họa hai đường phụ thuộc vào tham số.
3. **`L07-3-04`–`L07-3-05`, khoảng 6 phút.** Tô đúng phần thay đổi trong listing, chạy tay bảy hàng, giải thích kết quả \(-5\) ở chuyển cuối.
4. **`L07-3-06`–`L07-3-07`, khoảng 6 phút.** Từ hướng từng chuyển tới hướng trung bình, tìm nghiệm, nhìn hai phép chiếu và kiểm phi ví dụ Monte Carlo.
5. **`L07-3-08`–`L07-3-09`, khoảng 4 phút.** Minh họa hướng kéo về nghiệm, phát biểu hội tụ và chỉ ra nơi dùng giả thiết theo chính sách.
6. **`L07-3-10`–`L07-3-12`, khoảng 3 phút.** So sánh hai đích học, diễn giải mức tăng sai số \(1,3\%\), kiểm tra nhanh rồi giao bài tập gộp trạng thái.

Tổng thời lượng vẫn là 26 phút. Phần cần ưu tiên thời gian là `L07-3-06`–`L07-3-07`, vì đây là nơi sinh viên phải chuyển từ thao tác tính tay sang cách hiểu điểm tới của thuật toán.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải giải quyết bằng cách vi phạm luật cố định của học phần.

Có một vấn đề kỹ thuật cần xác nhận khi dựng trang, không tính vào điểm nội dung:

- `L07-3-05`, `L07-3-10`, `L07-3-12` — Công cụ kiểm tra mật độ xử lý các biểu thức toán trong ô bảng và phương án trắc nghiệm như thế nào khi kiểm giới hạn bốn ký hiệu nội dòng? Storyboard đã xác định số trong ô bảng không tính vào âm tiết, nhưng chưa thể xác nhận cách đếm riêng đối với giới hạn ký hiệu từ ba tệp hiện có.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8. Thấy rõ nhu cầu học ngay sau mỗi chuyển, còn phải tự nối việc thay mục tiêu với việc đổi điểm hội tụ ở `L07-3-03`–`L07-3-06`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được cách chạy và lợi ích của TD, nhưng lý do giữ mục tiêu cố định và ý nghĩa hai hướng ở `L07-3-03` chưa hiện rõ. |
| Mạch dẫn dắt | 7,5 | Mốc 7. Vòng cải tiến đúng thứ tự nhưng bước chuyển từ hai lượt cùng kết thúc ở \(-5\) sang phương trình kỳ vọng ở `L07-3-06` còn đột ngột. |
| Trực quan hóa | 8 | Mốc 8. Dải thời gian, hai mũi tên và hình Bellman chiếu mang ý chính, còn quá trình hình thành hướng trung bình và lực kéo về nghiệm chủ yếu bằng chữ và công thức. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7. Số liệu chính xác, nhưng các số hạng của ma trận, phép chiếu và tỉ số sai số ở `L07-3-06`–`L07-3-08` chưa có đủ đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Có ý tưởng chứng minh xác định dương và hình giải thích điểm cố định, còn thiếu trực giác nối tính xác định dương với hội tụ ở `L07-3-08`–`L07-3-09`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Listing và chạy tay khớp quy tắc cập nhật, nhưng quan hệ giữa hướng cập nhật từng chuyển, kỳ vọng và điểm cố định ở `L07-3-06` cần được làm rõ. |
