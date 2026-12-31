# Nhận xét của Codex: storyboard mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `dd21883` cộng thay đổi chưa commit; 22 trang (L07-2-00, L07-2-16, L07-1-06, L07-2-01, L07-2-02, L07-2-03, L07-1-09, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-11, L07-3-07, L07-1-07, L07-1-08, L07-2-08, L07-2-09, L07-2-10, L07-2-12, L07-2-13, L07-2-14, L07-2-15).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-1-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 07 — Mạch 2. Hàm giá trị tuyến tính và Monte Carlo gradient

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến của `L07-2-00`–`L07-2-16`. Tôi chưa dùng lời giải thích dành cho người viết storyboard hoặc ghi chú bài giảng để bổ sung những chỗ thiếu.*

### 1.1. Ý đồ của phần này

Em hiểu rằng có thể dùng chung một số tham số để dự đoán giá trị của nhiều trạng thái, nhờ đó một lần học ở Mát có thể thay đổi cả dự đoán ở Nóng. Khi không thể dự đoán đúng mọi trạng thái, em sẽ chọn tham số sao cho sai số ở những trạng thái thường gặp được coi trọng hơn, rồi học tham số đó bằng Monte Carlo gradient.

Vì sao đặc trưng mức nóng khiến hai trạng thái không thể đồng thời được dự đoán đúng, **không rút ra được từ trang chiếu** `L07-2-00`–`L07-2-04` nếu chỉ đọc riêng mạch này. Đến `L07-2-15`, em mới thấy lời giải nhắc rằng không có tham số nào khớp giá trị thật.

### 1.2. Em hiểu các phương pháp như thế nào

#### Dự đoán bằng hàm giá trị tuyến tính — `L07-2-01`–`L07-2-03`

**Ý tưởng.** Mỗi trạng thái được mô tả bằng một số đặc trưng cố định, còn những hệ số nhân với các đặc trưng ấy được học từ dữ liệu.

Em thực hiện như sau.

1. Chọn các đặc trưng mô tả trạng thái.
2. Gán một hệ số cần học cho mỗi đặc trưng.
3. Nhân từng đặc trưng với hệ số tương ứng rồi cộng lại để có giá trị dự đoán.
4. Khi học được hệ số mới, dùng chúng để tính lại giá trị ở các trạng thái khác.

Cách này cho phép một kinh nghiệm ảnh hưởng đến nhiều trạng thái. Với mức nóng, khi dự đoán ở Mát tăng một lượng thì dự đoán ở Nóng tăng gấp đôi lượng ấy.

Em thấy ba cách tổ chức đặc trưng ở `L07-2-02`.

- **Mức nóng.** Hai trạng thái dùng chung một hệ số, nhưng Nóng có mức nóng gấp đôi Mát.
- **Đặc trưng chỉ thị.** Bảng tra là một trường hợp riêng. Khi cập nhật ở Mát, dự đoán ở Nóng giữ nguyên.
- **Gộp trạng thái.** Đây cũng là một trường hợp riêng. Em có thể nhận biết cách gộp trên hình nếu hai trạng thái được ghi cùng đặc trưng.

Quy tắc tổng quát để xây dựng đặc trưng khi có nhiều nhóm trạng thái, **không rút ra được từ trang chiếu** `L07-2-02`. Em cũng chưa biết khi nào sự lan truyền làm dự đoán tốt hơn hoặc xấu đi ở `L07-2-03`.

#### Chọn tham số bằng cách cực tiểu hóa sai số giá trị — `L07-2-04`–`L07-2-07`

**Ý tưởng.** Khi phải chấp nhận dự đoán sai, hãy giảm bình phương sai số trung bình trên những bước mà chính sách thực sự trải qua.

Em thực hiện như sau.

1. Xác định trung bình một lượt ghé mỗi trạng thái bao nhiêu lần.
2. Chia số lần ghé từng trạng thái cho tổng số bước trung bình.
3. Tại mỗi trạng thái, lấy giá trị thật trừ dự đoán rồi bình phương.
4. Nhân từng bình phương sai số với tỉ lệ bước tương ứng và cộng lại.
5. Tìm tham số làm tổng này nhỏ nhất.

Trên xe đua, em thấy nếu bắt đầu với tham số bằng không thì sai số khoảng 7,60. Chọn tham số khoảng âm 0,807 đưa sai số xuống 6,46.

Cách này khác với việc chỉ quan tâm trạng thái có sai số lớn nhất. Nóng chiếm ít bước hơn nhưng vẫn là trạng thái có sai số tuyệt đối lớn nhất tại nghiệm vừa tìm.

Có ba điều em chưa tự giải thích được.

- Vì sao từ các xác suất trên hình lại tính được sáu lần ghé Mát và hai lần ghé Nóng, **không rút ra được từ trang chiếu** `L07-2-04` nếu chưa hiểu phương trình đếm lượt ghé.
- Vì sao nghiệm tốt nhất lại dự đoán giá trị âm ở Mát, **không rút ra được từ trang chiếu** `L07-2-06` bằng trực giác.
- Đã có công thức tính nghiệm trực tiếp thì vì sao còn phải học từ các lượt, **không rút ra được từ trang chiếu** `L07-2-06`–`L07-2-08` một cách đầy đủ. Em chỉ thấy giá trị thật chưa biết.

#### Monte Carlo gradient — `L07-2-08`–`L07-2-14`

**Ý tưởng.** Dùng lợi tức quan sát được làm mục tiêu, rồi điều chỉnh những tham số dùng chung theo độ lệch giữa mục tiêu và dự đoán.

Em có thể kể lại thuật toán như sau.

1. Khởi tạo các tham số bằng không.
2. Chạy chính sách để thu được một lượt. Bỏ lượt bị cắt trước khi kết thúc.
3. Đi ngược từ cuối lượt để tính lợi tức tại từng thời điểm.
4. Quay về đầu lượt và lần lượt xét từng trạng thái đã ghé.
5. Dùng các tham số hiện tại để dự đoán giá trị ở trạng thái ấy.
6. Lấy lợi tức trừ dự đoán để biết cần tăng hay giảm.
7. Dùng đặc trưng để xác định mỗi tham số cần thay đổi bao nhiêu.
8. Dùng ngay tham số vừa cập nhật cho lần ghé tiếp theo.
9. Lặp lại với các lượt khác và trả về tham số đã học.

So với Monte Carlo dạng bảng, phần tính lợi tức vẫn giữ nguyên. Phần ghi kết quả chuyển từ một ô của bảng sang các tham số dùng chung.

Em hiểu rằng lợi tức là mục tiêu không chệch nên có thể dùng nó thay cho giá trị thật. Khi bước học giảm theo điều kiện đã nêu, thuật toán tiến tới tham số làm sai số giá trị nhỏ nhất.

Tuy nhiên, em còn thiếu ba mắt xích.

- Vì sao phải cập nhật **mọi lần ghé** để tối ưu đúng thước đo đã chọn, **không rút ra được từ trang chiếu** `L07-2-08`–`L07-2-09`.
- Vì sao lần cập nhật đầu tiên làm tham số tăng trong khi nghiệm cần tìm lại âm, **không rút ra được từ trang chiếu** `L07-2-08` và `L07-2-13` nếu chỉ nhìn từng phép tính.
- Vì sao chứng minh giữ nguyên tham số trong cả lượt, trong khi thuật toán vừa học thay đổi tham số sau từng lần ghé, **không rút ra được từ trang chiếu** `L07-2-09`, `L07-2-10`, `L07-2-13`.

#### Monte Carlo gradient lần ghé đầu tiên — `L07-2-16`

Em hiểu rằng đây là biến thể chỉ cập nhật ở lần xuất hiện đầu tiên của mỗi trạng thái trong một lượt. So với thuật toán vừa học, nó bỏ qua những lần ghé lặp lại.

Từ hai lượt mẫu, em thấy mỗi lượt đều ghé cả Mát và Nóng. Tuy nhiên, vì sao điều này đúng cho mọi lượt kết thúc của xe đua và dẫn tới một thước đo khác, **không rút ra được từ trang chiếu** `L07-2-16` nếu không quay lại đồ thị chuyển.

Đây là phần em cần vận dụng để giải bài tập. Em không cần lời giải xuất hiện ngay trên trang đề.

### 1.3. Em đọc các công thức chính như thế nào

#### Hàm giá trị tuyến tính — `L07-2-01`

\[
\hat v(s,w)=w^\top x(s)=\sum_{i=1}^{d}w_ix_i(s)
\]

- \(s\) là trạng thái cần dự đoán.
- \(x_i(s)\) là đặc trưng thứ \(i\) của trạng thái, được chọn trước.
- \(w_i\) là tham số mà thuật toán phải học.
- \(d\) là số thành phần được đem nhân và cộng.
- Kết quả là giá trị dự đoán ở trạng thái đó.

Ở Nóng, đặc trưng bằng 2 nên dự đoán bằng hai lần tham số.

Với \(\nabla_w\hat v=x(s)\), em hiểu gradient bằng vector đặc trưng. Ý nghĩa trực tiếp của gradient là mức thay đổi dự đoán khi thay đổi từng tham số, **không rút ra được từ trang chiếu** `L07-2-01` bằng lời. Dòng “Trực quan.” hiện nhắc lại đẳng thức.

#### Mức lan của một cập nhật — `L07-2-03`

\[
\hat v(s',w')-\hat v(s',w)
=\alpha e\,x(s)^\top x(s')
\]

Vế trái đo dự đoán ở trạng thái khác thay đổi bao nhiêu. Bước học và sai số quyết định độ lớn của lần sửa. Tích vô hướng của hai vector đặc trưng quyết định lần sửa đó ảnh hưởng sang trạng thái kia thế nào.

Trên hình, lần sửa ở Mát làm Nóng tăng \(7/8\) với mức nóng và tăng 0 với đặc trưng chỉ thị.

Ký hiệu \(e\) đo đại lượng gì tại thời điểm công thức xuất hiện, **không rút ra được từ trang chiếu** `L07-2-03`. Đến listing `L07-2-09` em mới thấy nó là mục tiêu trừ dự đoán.

#### Phân bố ghé theo lượt — `L07-2-04`

\[
\eta=h+P_\pi^\top\eta,\qquad
\mu=\frac{\eta}{\sum_s\eta(s)}
\]

Em biết \(\eta\) đếm số bước trung bình và \(\mu\) cho biết tỉ lệ bước. Từ sáu lần ở Mát và hai lần ở Nóng, em tính được Mát chiếm ba phần tư, Nóng chiếm một phần tư.

Ý nghĩa chính xác của \(h\) và phép nhân \(P_\pi^\top\eta\), **không rút ra được từ trang chiếu** `L07-2-04` ngoài việc đoán từ mũi tên bắt đầu và các cạnh trên hình.

#### Sai số giá trị — `L07-2-05`

\[
\overline{\mathrm{VE}}(w)
=\sum_s\mu(s)[v_\pi(s)-\hat v(s,w)]^2
\]

Em lấy giá trị thật trừ dự đoán, bình phương để sai số âm và dương không triệt tiêu nhau, rồi nhân với tỉ lệ bước ở trạng thái ấy.

Cộng tất cả lại cho biết dự đoán sai trung bình bao nhiêu theo thước đo bình phương trên các bước. Em dùng kết quả này để so sánh các tham số.

Với dự đoán ban đầu bằng không, em thay được hai trọng số và hai giá trị vào công thức để thu được 7,60.

#### Nghiệm cực tiểu — `L07-2-06`

\[
\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top,\qquad
z_\mu=\sum_s\mu(s)v_\pi(s)x(s)
\]

\[
w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu
\]

Em tính được \(\Sigma_\mu\) bằng cách tổng hợp tích của các đặc trưng theo tỉ lệ ghé. Với một đặc trưng, đó là trung bình bình phương mức nóng.

Để tính \(z_\mu\), em nhân giá trị thật với đặc trưng rồi cân theo tỉ lệ ghé. Cuối cùng, dùng hai kết quả này để tìm tham số ở đáy parabol.

Em đọc được các số \(7/4\), \(-24/17\), \(-96/119\) và 6,46. Nhưng vì sao hai đại lượng đầu quyết định vị trí đáy, và tính khả nghịch giúp bảo đảm đáy duy nhất như thế nào, **không rút ra được từ trang chiếu** `L07-2-06` ngoài việc chấp nhận công thức gradient đã cho.

#### Sai số lớn nhất — `L07-2-07`

\[
\max_s|v_\pi(s)-\hat v(s,w)|
\]

Em tính độ lệch tuyệt đối ở từng trạng thái và giữ lại độ lệch lớn nhất. Tại nghiệm Monte Carlo, trang cho biết độ lệch này xấp xỉ 3,33 ở Nóng.

Em chưa thấy độ lệch ở Mát đặt cạnh đó để kiểm tra phép lấy lớn nhất. Hai số 6,46 và 3,33 cũng không thể dùng trực tiếp để kết luận thước đo nào cho kết quả tốt hơn.

#### Cập nhật Monte Carlo gradient — `L07-2-08`–`L07-2-10`

\[
w\leftarrow w+\alpha[G_t-\hat v(S_t,w)]x(S_t)
\]

- \(G_t\) là mục tiêu tính từ các phần thưởng còn lại của lượt.
- \(\hat v(S_t,w)\) là dự đoán trước khi cập nhật.
- Hiệu của hai số cho biết dự đoán đang thấp hay cao hơn mục tiêu.
- \(x(S_t)\) cho biết cần điều chỉnh những tham số nào và theo mức nào.
- \(\alpha\) điều chỉnh độ lớn của bước học.

Ở lần đầu, em lấy một phần tư của sai số \(7/4\), nhân với đặc trưng bằng 1, được tham số mới \(7/16\).

Nguồn của lợi tức \(7/4\) **không rút ra được từ trang chiếu** `L07-2-08` tại lần xuất hiện đầu. Em phải chờ đến `L07-2-10` để thấy dãy phần thưởng.

Trong listing, em hiểu phép tính ngược lợi tức là lấy phần thưởng ngay sau bước hiện tại cộng với lợi tức kế tiếp đã chiết khấu. Kết quả được lưu để dùng ở lượt duyệt xuôi.

Ở cuối hai lượt, em hiểu rằng hệ số điều chỉnh ở Nóng bằng 1 nên dự đoán được đặt đúng bằng mục tiêu cuối. Vì mục tiêu ấy bằng âm 10 và mức nóng bằng 2, tham số trở thành âm 5.

#### Chọn bước học — `L07-2-11`

\[
\alpha=\frac{c}{\mathbb E\lVert x\rVert^2}
\]

Em thấy bước học phụ thuộc độ lớn của đặc trưng. Ý nghĩa của \(c\), phân phối dùng để lấy trung bình và đường tính ra \(7/16\), **không rút ra được từ trang chiếu** `L07-2-11`.

#### Điều kiện hội tụ và hướng cập nhật trung bình — `L07-2-12`–`L07-2-13`

\[
\sum_k\alpha_k=\infty,\qquad
\sum_k\alpha_k^2<\infty
\]

Em hiểu điều kiện đầu giúp tổng độ dài các bước đủ lớn để đi tới nghiệm, còn điều kiện sau giúp kiểm soát ảnh hưởng tích lũy của nhiễu.

\[
\Delta w_k
=\alpha_k\left[8\left(-\frac{24}{17}-\frac74w\right)+\xi_k\right]
\]

Em nhận ra hai số đã xuất hiện khi tính cực tiểu. Phần trong ngoặc có một thành phần trung bình bằng không tại nghiệm và một phần ngẫu nhiên có kỳ vọng bằng không.

Số 8 lấy từ đâu và vì sao hướng trung bình luôn kéo tham số về nghiệm, **không rút ra được từ trang chiếu** `L07-2-13` nếu không tự nối lại nhiều trang trước.

#### Hai loại sai số — `L07-2-14`

\[
\overline{\mathrm{VE}}(w_k)
=\overline{\mathrm{VE}}(w_{\mathrm{MC}})
+(w_k-w_{\mathrm{MC}})^\top
\Sigma_\mu(w_k-w_{\mathrm{MC}})
\]

Em hiểu tổng sai số gồm phần còn lại do cách chọn đặc trưng và phần do chưa học được tham số tốt nhất.

Học thêm có thể làm phần thứ hai giảm. Với đặc trưng mức nóng, phần thứ nhất vẫn là 6,46.

Ý nghĩa hình học của phần thứ hai trên parabol đã xem và độ lớn của nó sau hai lượt chạy tay, **không rút ra được từ trang chiếu** `L07-2-14` một cách trực tiếp.

---

## 2. Nhận định chung sau khi đối chiếu nguồn

Mạch 2 có cấu trúc tốt, đặc biệt ở việc giữ nguyên ví dụ xe đua, đưa ra nghiệm chuẩn trước khi học từ mẫu, tách listing thành thủ tục con, rồi chạy tay đủ hai lượt.

**Điểm cần sửa nhất là quan hệ giữa thước đo sai số và cách lấy mẫu của thuật toán.** Sinh viên hiện có thể thực hiện đúng phép tính nhưng chưa chắc giải thích được vì sao các phép tính đó đưa tới nghiệm đã chọn.

Ba câu sau là những điều sinh viên nên có thể tự nói sau mạch.

1. Một tham số dùng chung giúp khái quát hóa nhưng cũng buộc các dự đoán phụ thuộc nhau.
2. Cập nhật mọi lần ghé tự tạo ra đúng tỉ lệ xuất hiện của từng trạng thái trong thước đo sai số.
3. Một lượt có thể đưa tham số đi xa nghiệm, mặc dù hướng cập nhật trung bình kéo nó về nghiệm.

Câu thứ nhất mới thể hiện một phần ở `L07-2-03`. Câu thứ hai còn thiếu ở `L07-2-08`. Câu thứ ba chưa được minh họa đủ ở `L07-2-10`–`L07-2-13`.

### Kiểm tra số liệu

Tôi đã đối chiếu `ghi-chu.md`, §2.1–§2.4 và tính lại bằng phân số chính xác.

- `L07-2-04` — \(\eta=(6;2)\), \(\mu=(3/4;1/4)\), độ dài trung bình 8 bước. Đúng.
- `L07-2-05` — \(\overline{\mathrm{VE}}(0)=2196/289\approx7{,}60\). Đúng.
- `L07-2-06` — \(\Sigma_\mu=7/4\), \(z_\mu=-24/17\), \(w_{\mathrm{MC}}=-96/119\), sai số cực tiểu \(13068/2023\approx6{,}46\). Đúng.
- `L07-2-07` — Sai số tuyệt đối lớn nhất bằng \(396/119\) ở Nóng. Đúng.
- `L07-2-08`–`L07-2-10` — Hai dãy lợi tức, cả bảy hàng cập nhật và hai kết quả cuối lượt đều đúng.
- `L07-2-11` — \(c=7/16\) ứng với bước học \(1/4\). Đúng.
- `L07-2-13` — Biểu thức hướng trung bình đúng với phép phân tích giữ cố định \(w\) trong lượt.
- `L07-2-16` — Đề bài phù hợp Bài tập 07.2 của ghi chú.

Không phát hiện lỗi số học trong mạch 2. Những vấn đề dưới đây chủ yếu thuộc về diễn giải, giả thiết và trình tự.

## 3. Kiểm tra NT-RL-14 theo mười bước và hai bài toán

Phần này dùng `storyboard-chung.md`, nhất là §1.5, §1.8–§1.11 và §2. Tệp chung kết thúc ở đầu mục “Mục từng trang”. Vì vậy, ngoài mạch 2, tôi kiểm được kế hoạch bố trí nhưng chưa thể xác nhận toàn bộ câu chữ thực tế trên mặt trang.

### 3.1. Kiểm tra mạch mở đầu

**`L07-1-01` — Đạt theo kế hoạch.** Bìa chỉ có thông tin học phần và tên bài, không có câu luận điểm.

**`L07-1-02`–`L07-1-04` — Đạt theo kế hoạch.** Có tiên quyết, mục tiêu và sơ đồ hai bài toán. Năm mục tiêu phù hợp giới hạn của học phần.

**`L07-1-05`–`L07-1-07` — Cần kiểm lại thứ tự và mức độ tường minh.**

*Tiêu chí bị trừ: Mạch dẫn dắt.*

Theo bản đồ chung, `L07-1-05` đặt giới hạn của bảng, `L07-1-06` đưa ví dụ, sau đó `L07-1-07` mới phát biểu chính thức bài toán dự đoán.

Đặt nhu cầu trước ví dụ là hợp lý. Tuy nhiên, nếu `L07-1-05` chỉ nói bảng quá lớn mà chưa giao nhiệm vụ tìm hàm dự đoán, sinh viên gặp ví dụ trước khi biết mình phải tìm gì.

Đề nghị giữ nguyên số trang và bố trí như sau.

- `L07-1-05` nêu cả giới hạn bộ nhớ, trạng thái liên tục, trạng thái chưa ghé và nhiệm vụ tìm hàm dự đoán.
- `L07-1-06` minh họa nhiệm vụ bằng xe đua.
- `L07-1-07` chuẩn hóa phát biểu và đặt cạnh bài toán điều khiển với giá trị của cặp.

Như vậy sinh viên gặp đúng thứ tự bài toán → ví dụ → phát biểu chính xác hơn.

**`L07-1-06`, `L07-2-08`, `L07-2-10` — Dữ liệu ví dụ xuất hiện muộn.**

*Tiêu chí bị trừ: Mạch dẫn dắt, Liên kết ví dụ–toán.*

Mục 1.8 của storyboard chung nói rõ hai lượt chỉ được giới thiệu ở `L07-2-10`. Trong khi đó, `L07-2-08` đã dùng lợi tức đầu lượt thứ nhất. Điều này cũng chưa đáp ứng yêu cầu mạch mở đầu giới thiệu hai lượt của Bài 05.

Đề nghị đưa hai dãy phần thưởng vào `L07-1-06` bằng hai hàng ngắn dưới đồ thị. Giữ bảng đầy đủ trạng thái, hành động và phần thưởng tại `L07-2-10`. Cùng trang mở đầu cần nhìn thấy chính sách chọn đều, hệ số chiết khấu \(1/2\) và mức nóng \((1;2)\).

**`L07-1-09`, `L07-4-03` — Có vị trí dành cho ứng dụng và nguồn.** Ghi chú §1.3 cung cấp các nguồn cụ thể như Samuel (1959), İpek và cộng sự (2008), Bellemare và cộng sự (2013). Nên để tên tác giả và năm ở sát ứng dụng tương ứng nếu mặt trang chưa có, nhằm giúp sinh viên phân biệt kết quả nghiên cứu với số liệu notebook.

**`L07-1-10` — Đạt.** Giữ nguyên một hộp câu hỏi trung tâm theo ngoại lệ NT11.

### 3.2. Đối chiếu mười bước

1. **Bài toán.** Dự đoán ở `L07-1-05`, `L07-1-07`. Điều khiển được giới thiệu ở mở đầu theo bản đồ mạch và được phát biểu cụ thể ở `L07-4-01`. Cần bảo đảm tên hai nhiệm vụ và hai hàm có tham số đều xuất hiện ngay trong mạch 1.

2. **Ví dụ.** Dự đoán ở `L07-1-06`, điều khiển ở `L07-4-02`. Hai bài toán dùng chung xe đua và mức nóng. Điểm trừ về hai lượt xuất hiện muộn đã ghi ở trên.

3. **Ứng dụng thực tế có nguồn.** `L07-1-09`, `L07-4-03` đúng vị trí theo kế hoạch. Không cần thêm một ví dụ tính tay khác.

4. **Tính chất.** `L07-2-01`–`L07-2-07` dựng hàm tuyến tính, mức lan, phân bố ghé, sai số và nghiệm cực tiểu. `L07-4-04` nêu giới hạn của lớp chính sách do đặc trưng quyết định. Cả hai đều có đủ vị trí. Riêng mạch 2 đặt phi ví dụ của sai số sau tính chất, cần sửa theo §4.3.

5. **Ý tưởng kèm một cập nhật tính tay.** `L07-2-08` và `L07-4-05` đều có phép cập nhật cụ thể. Mạch 2 còn thiếu giải thích vì sao số lần cập nhật tự tạo trọng số \(\mu\).

6. **Thuật toán và chạy tay ngay sau listing.** `L07-2-09` → `L07-2-10` và `L07-4-06` → `L07-4-07` đúng thứ tự. Listing mạch 2 có thủ tục con mang tên, hai cột và các hàng chạy tay hiện dần. Đây là phần đáp ứng tốt nhất NT-RL-14.

7. **Cài đặt.** `L07-2-11`, `L07-4-08` đúng vị trí. Mạch 2 không đưa mã chương trình lên mặt trang. Cần làm rõ cách chọn bước học ở `L07-2-11`.

8. **Đánh giá.** `L07-2-12`–`L07-2-14` có điểm tới, điều kiện, ý tưởng chứng minh và giới hạn. `L07-4-09` có điểm dừng nhất quán, bảo đảm và chi phí theo bản đồ chung. Phần đánh giá của mạch 2 hiện phân tán giữa trang ý tưởng, listing và trang giới hạn. Mạch 4 chưa thể xác nhận có nhận xét về độ chệch và phương sai.

9. **Cải tiến.** Mạch 3 và mạch 5 đều được bố trí đúng sau thuật toán chính. Hai vòng rút gọn được kiểm riêng bên dưới.

10. **Câu hỏi và bài tập.** Có câu hỏi nhanh ở `L07-1-08`, `L07-2-15`, `L07-3-11`, `L07-4-10`, `L07-5-09`. Các trang bài tập ở `L07-2-16`, `L07-3-12`, `L07-4-11` và `L07-5-10`–`L07-5-11` đúng vị trí. Bài tổng hợp 07.6 có trang lời giải sau đề và nằm cuối mạch nội dung cuối.

Việc đặt bài tập riêng ở cuối từng mạch thuật toán, trước mạch cải tiến tiếp theo, phù hợp quy định cụ thể của học phần.

### 3.3. Hai vòng cải tiến

#### TD(0) bán gradient — `L07-3-01`–`L07-3-12`

Trình tự dự kiến đúng.

- `L07-3-01` nêu giới hạn bằng bốn bước phải chờ của lượt thứ nhất.
- `L07-3-02`–`L07-3-03` đưa mục tiêu mới và một cập nhật tính tay.
- `L07-3-04` tô những dòng thay đổi.
- `L07-3-05` chạy lại cùng lượt, đặt kết quả Monte Carlo cạnh bên.
- `L07-3-06`–`L07-3-10` đánh giá điểm cố định và so sánh sai số.

Cần giữ chính xác bốn phân biệt sau khi dựng trang.

- `L07-3-06` — Hướng TD trung bình là \(\mathbf c-\mathbf Aw\), nhìn chung không phải hướng âm gradient của \(\overline{\mathrm{VE}}\).
- `L07-3-07`–`L07-3-09` — Bảo đảm hội tụ tuyến tính đòi dữ liệu theo chính sách, với \(\mu\) là phân bố tương ứng của chính sách đang đánh giá, cùng các giả thiết kỹ thuật trong Định lý 07.19.
- `L07-3-08` — Cận (9.14) chỉ phát biểu cho nhiệm vụ tiếp diễn, với phân bố dừng. Không áp cận ấy trực tiếp cho xe đua theo lượt.
- `L07-3-10` — Tỉ số \(76/75\) là kết quả tính trên xe đua. Tôi đã tính lại và xác nhận số này đúng.

Không cần bổ sung một vòng listing và cài đặt đầy đủ cho TD.

#### Q-learning bán gradient — `L07-5-01`–`L07-5-11`

Trình tự dự kiến cũng đúng. Có giới hạn của Sarsa, ý tưởng và phép cập nhật, dòng đổi, chạy tay, đánh giá, phản ví dụ, bộ ba bất ổn và bài tổng hợp.

Cần đặc biệt giữ ranh giới của phản ví dụ.

**`L07-5-05`–`L07-5-07` — Cảnh báo về phạm vi kết luận.**

Mệnh đề 07.28 trong ghi chú là phản ví dụ **TD(0) bán gradient dự đoán khi học khác chính sách**, với dữ liệu chỉ cập nhật một loại chuyển. Không nên gọi trực tiếp phép tính đó là chứng minh phân kỳ của Q-learning trên xe đua.

Hình nên ghi rõ thuật toán đang được xét và hệ số \(9/8\). Sau đó mới liên hệ với nguy cơ chung của xấp xỉ hàm, bootstrap và học khác chính sách.

`L07-5-08`–`L07-5-09` cần giữ kết luận rằng đủ ba yếu tố có thể dẫn tới phân kỳ. Q-learning bán gradient không có bảo đảm hội tụ tổng quát. Sự tồn tại của một điểm dừng nhất quán trên xe đua cũng chưa phải chứng minh thuật toán hội tụ về đó.

Đây là yêu cầu kiểm tra khi dựng mạch 5, chưa tính thành lỗi đã xác nhận của mạch 2.

---

## 4. Góp ý chi tiết cho mạch 2

### 4.1. Cho sinh viên thấy ngay cái giá của việc dùng chung tham số

**`L07-2-00`–`L07-2-03` — Ý đồ của mạch, Trực quan hóa.**

Trang tiêu đề có đúng năm cụm kiến thức, phù hợp NT-RL-18. Tuy nhiên, cả năm cụm tương đối dài và chưa cho thấy giới hạn của việc dùng chung tham số.

Có thể rút thành năm cụm sau.

- Hàm tuyến tính và các trường hợp riêng
- Sự lan truyền của một cập nhật
- Sai số giá trị theo tần suất ghé
- Nghiệm cực tiểu của sai số giá trị
- Monte Carlo gradient và điều kiện hội tụ

Giữ nguyên cấu trúc trang tiêu đề, không thêm dòng dẫn.

Trọng tâm cần sửa nằm ở `L07-2-03`. Câu “Mọi trạng thái dùng chung \(w\), nên một cập nhật lan đi” dễ khiến sinh viên hiểu sự lan truyền luôn xảy ra. Ngay hình bên dưới lại có trường hợp không lan.

**Đề nghị thay câu nối bằng**

> Một cập nhật có thể thay đổi dự đoán ở trạng thái khác.

**Đề nghị sửa hình `shared-parameter-effect.svg`.**

Giữ hai khung hiện có. Trong khung mức nóng, đặt hai hàng Mát và Nóng, mỗi hàng có vị trí dự đoán trước, mũi tên thay đổi và dấu mốc giá trị thật.

- Mát tăng từ 0 lên \(7/16\), hướng về \(24/17\).
- Nóng tăng từ 0 lên \(7/8\), đi xa \(-84/17\).
- Khung chỉ thị giữ nguyên dự đoán ở Nóng.

Dùng cùng thang số và cùng quy ước hình ở cả hai khung. Chú thích ngắn “gần hơn”, “xa hơn”, “không đổi”.

Dòng kết nên là một câu đủ nghĩa.

> Cùng một cập nhật giúp Mát nhưng làm dự đoán ở Nóng sai hơn.

Hình này trực tiếp tạo ra nhu cầu của `L07-2-04`. Khi hai trạng thái chịu ảnh hưởng trái với mong muốn, cần xác định trạng thái nào được coi trọng hơn.

### 4.2. Làm rõ khung định nghĩa, ví dụ và phi ví dụ của hàm tuyến tính

**`L07-2-01`, `L07-2-02` — Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Định nghĩa trên `L07-2-01` hiện nói vector đặc trưng được chọn trước nhưng chưa nói rõ mỗi thành phần mô tả gì và tính tuyến tính được xét theo biến nào.

Có thể thay bằng câu sau.

> **Định nghĩa.** Mỗi trạng thái có một vector đặc trưng cố định. Giá trị dự đoán tuyến tính theo các tham số được học.

Giữ công thức tổng và dòng thay số. Thay dòng “Trực quan.” bằng lời giải thích tác dụng của gradient.

> **Trực quan.** Đặc trưng càng lớn, dự đoán càng nhạy với tham số tương ứng.

Ở `L07-2-02`, hình ba cột rất phù hợp. Nên ghi đủ các kết quả để sinh viên tự đọc.

- Mức nóng cho hai dự đoán \(w,2w\).
- Chỉ thị cho hai dự đoán \(w_1,w_2\).
- Gộp cho hai dự đoán \(w,w\).

Dùng một đường nối từ trạng thái tới đúng tham số mà nó sử dụng. Đường nối giúp sinh viên nhìn ra số tham số độc lập trong từng cách chọn.

Câu kết có thể viết như sau.

> Bảng tra dùng chỉ thị từng trạng thái. Gộp trạng thái dùng chỉ thị từng nhóm. Cả hai là trường hợp riêng của hàm tuyến tính.

Phi ví dụ \(\max(0;wx(s))\) phù hợp với đặc trưng mức nóng. Tuy nhiên, câu hiện tại chưa chỉ rõ đối tượng đang dùng là mức nóng và nguyên nhân vi phạm tính tuyến tính.

Nên ghi trên hình nhỏ cùng trang hai đoạn của đồ thị theo \(w\), đoạn ngang khi tham số âm và đoạn xiên khi tham số dương. Một chú thích “độ dốc thay đổi” giúp sinh viên tự nhận ra sự vi phạm.

Để giữ mật độ, chuyển câu diễn giải dài thành nhãn hình và giữ một câu kết luận đủ nghĩa trên trang.

### 4.3. Đưa phi ví dụ của sai số giá trị về đúng vị trí

**`L07-2-05`–`L07-2-07` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là một điểm lệch trình tự rõ ràng.

Hiện tại, mạch đi theo thứ tự định nghĩa và ví dụ → tính chất cực tiểu → phi ví dụ. Khung tác giả yêu cầu phi ví dụ đứng trước tính chất.

Ngoài thứ tự, sai số lớn nhất ở `L07-2-07` thay đổi đồng thời nhiều đặc điểm của định nghĩa.

- Không dùng trọng số ghé.
- Dùng độ lệch tuyệt đối thay cho bình phương.
- Lấy cực đại thay cho tổng có trọng số.

Vì vậy, nó không đáp ứng yêu cầu phi ví dụ chỉ vi phạm một thuộc tính.

**Đề nghị hoán đổi vai trò hai trang `L07-2-06` và `L07-2-07`.**

- `L07-2-05` giữ định nghĩa và phép tính với dự đoán bằng không.
- `L07-2-06` mới so sánh hai cách cân cùng một bình phương sai số.
- `L07-2-07` mới trình bày nghiệm cực tiểu và parabol.

Trang so sánh dùng chính xe đua tại \(w=0\).

\[
\underbrace{\frac34\left(\frac{24}{17}\right)^2+
\frac14\left(\frac{84}{17}\right)^2}_{\text{cân theo lần ghé}}
\approx7{,}60
\]

\[
\underbrace{\frac12\left(\frac{24}{17}\right)^2+
\frac12\left(\frac{84}{17}\right)^2}_{\text{cân đều}}
\approx13{,}20
\]

Chỉ thay trọng số, giữ nguyên phép bình phương và phép cộng. Số 13,20 được tính từ dữ kiện đang có.

**Hình đề xuất.** Hai thanh ngang có tổng chiều dài bằng nhau. Thanh trên chia thành ba phần Mát và một phần Nóng. Thanh dưới chia đôi. Cùng hai ô sai số được nối tới hai thanh để thể hiện chỉ có trọng số thay đổi.

Dòng kết có thể viết như sau.

> Cân đều cho Nóng trọng số lớn hơn tỉ lệ bước thực tế.

Không đưa nghiệm cực tiểu của cách cân đều lên trang. Sinh viên vẫn phải tự tìm nghiệm đó trong Bài tập 07.2.

Nếu muốn giữ kiến thức về sai số lớn nhất, có thể dành một dòng nhận xét định tính trong phần so sánh. Không cần giữ phép tính \(396/119\) trong mạch chính.

### 4.4. Giải thích nguồn gốc của sáu lần ghé và hai lần ghé

**`L07-2-04` — Trực quan hóa, Liên kết ví dụ–toán.**

Hình đã có đúng thành phần cần thiết. Vấn đề là hình đang cho đồng thời dữ kiện và đáp án, thiếu thao tác nối chúng.

Sinh viên mới học dễ nhầm xác suất tự quay lại Mát bằng \(3/4\) với tỉ lệ thời gian ở Mát cũng bằng \(3/4\). Hai con số bằng nhau trong ví dụ này nhưng có ý nghĩa khác nhau.

Đề nghị làm hình hiện dần theo ba lớp.

1. Hiện đồ thị và mũi tên bắt đầu ở Mát. Chú thích \(h\) là phân bố trạng thái đầu.
2. Làm nổi hai cạnh đi vào Nóng. Hiện phép tính
   \[
   \eta(\mathrm N)=\tfrac14\eta(\mathrm M)+\tfrac14\eta(\mathrm N)
   \quad\Rightarrow\quad
   \eta(\mathrm M)=3\eta(\mathrm N).
   \]
3. Hiện kết quả sáu và hai, rồi thanh tám phần biểu diễn số bước trung bình.

Khối công thức còn lại có thể chứa phương trình tổng quát và kết quả chuẩn hóa như storyboard hiện nay.

Câu giải thích quan trọng nhất là

> Mỗi lần ghé hoặc bắt đầu lượt, hoặc đến từ một trạng thái trước đó.

Tên gọi “phân bố ghé theo lượt” cũng cần được giải thích bằng một câu rõ nghĩa.

> Tỉ lệ bước được tính trên nhiều lượt nối tiếp.

Điều này ngăn cách hiểu lấy trung bình các tỉ lệ riêng của từng lượt. Có thể dùng `L07-2-05` để phát biểu câu thứ hai nếu `L07-2-04` vượt trần chữ.

### 4.5. Giúp sinh viên hiểu vị trí đáy của parabol

**`L07-2-06` hiện tại — Cân bằng trực giác–chứng minh, Trực quan hóa.**

Đây là trang dày nhất về toán. Nhiều ký hiệu mới, hai phép tổng, một phép nghịch đảo, phép tính gradient và số liệu xe đua xuất hiện cùng lúc.

Hình parabol cho biết đáp án nhưng chưa giúp trả lời câu hỏi khó nhất. Mát được ghé nhiều hơn, giá trị thật ở Mát dương, vậy vì sao tham số tốt nhất lại âm?

Trong chính phép tính \(z_\mu\) đã có câu trả lời.

\[
z_\mu=
\underbrace{\frac{18}{17}}_{\mathrm M}
-\underbrace{\frac{42}{17}}_{\mathrm N}
=-\frac{24}{17}.
\]

**Đề nghị sửa hình `ve-curve-deck.svg`.**

- Đặt đáy parabol và điểm \(w=0\) như hiện tại.
- Phía dưới trục tham số, vẽ hai mũi tên ngược chiều biểu diễn đóng góp của Mát và Nóng tại điểm khởi tạo.
- Mũi tên Mát hướng dương, độ dài tương ứng \(18/17\).
- Mũi tên Nóng hướng âm, độ dài tương ứng \(42/17\).
- Mũi tên tổng hướng về phía âm, cùng phía với đáy.

Dòng trực quan có thể dùng

> Nóng ít được ghé hơn nhưng có sai số và mức nóng lớn hơn.

Đối với công thức, nên giữ điều kiện khả nghịch, công thức nghiệm và dòng thay số. Có thể bỏ phân số dài \(13068/2023\) khỏi phần chữ nếu hình đã ghi 6,46. Phần vừa tiết kiệm được dùng để giải thích hai đại lượng.

- \(\Sigma_\mu\) quyết định độ cong theo các hướng tham số.
- \(z_\mu\) tổng hợp đóng góp của giá trị thật theo đặc trưng.

Ở trường hợp một chiều, một dòng chứng minh ngắn là đủ.

\[
\nabla\overline{\mathrm{VE}}(w)=2(\Sigma_\mu w-z_\mu)=0
\quad\Longrightarrow\quad
w=w_{\mathrm{MC}}.
\]

Giữ phần giải thích về tính xác định dương trong phạm vi cần thiết của mệnh đề. Không cần thêm một trang chứng minh dài.

### 4.6. Nối trực tiếp hàm mục tiêu với Monte Carlo gradient

**`L07-2-08` — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Đây là ưu tiên sửa cao nhất.

Câu hiện tại chỉ nói thay giá trị chưa biết bằng lợi tức. Trong khi đó, bước chuyển từ nghiệm lý thuyết sang thuật toán cần giải quyết hai đại lượng chưa biết.

- Giá trị thật được thay bằng lợi tức quan sát được.
- Trọng số ghé được tạo ra bằng cách cập nhật mọi lần ghé.

Nếu không làm rõ ý thứ hai, sinh viên dễ cho rằng có thể tùy ý bỏ các lần ghé lặp lại mà vẫn tối ưu cùng một hàm mục tiêu.

Đề nghị giữ nguyên hai công thức hiển thị và thay phần chữ bằng nội dung tương đương sau.

> Tác tử chưa biết giá trị thật và phân bố ghé.
>
> Lợi tức thay giá trị thật. Mọi lần ghé đều được cập nhật.
>
> **Trực quan.** Trạng thái thường gặp được cập nhật nhiều hơn.

Trong công thức cập nhật, tiếp tục giữ chú giải mục tiêu, dự đoán và đặc trưng.

**Hình đề xuất.** Dùng lại thanh tám phần của `L07-2-04`. Sáu phần Mát và hai phần Nóng cùng nối tới một khối cập nhật chung. Nhãn ngắn “6 lần”, “2 lần”, “cùng quy tắc” đủ để diễn đạt cơ chế.

Nên bố trí phép tính \(G_0=7/4\) cùng dữ liệu lượt đầu đã được đưa về `L07-1-06`.

Một điểm cần giữ chính xác trong cách nói là lợi tức không chệch khi biết trạng thái. Kết luận hướng trung bình trùng hướng giảm sai số giá trị được suy ra từ việc tổng hợp mọi lần ghé, với tham số cố định khi xét kỳ vọng của lượt theo Mệnh đề 07.9.

### 4.7. Làm cho listing và bảng chạy tay đọc được như cùng một quá trình

**`L07-2-09`, `L07-2-10` — Hiểu trực quan thuật toán, Trực quan hóa.**

Nên giữ nguyên thứ tự hai trang. Listing hiện có ưu điểm rõ rệt là tách việc tính lợi tức khỏi việc ghi tham số.

Bốn chỉnh sửa nhỏ sẽ giúp bảng chạy tay phát huy tác dụng tốt hơn.

**Thứ nhất, bổ sung ngữ cảnh đầu vào.** Listing có \(K\), lịch bước học, đặc trưng và hệ số chiết khấu, trong khi dòng đầu vào chỉ nêu các lượt của chính sách. Nên giải thích \(K\) là số lượt và bước học được giữ nguyên trong mỗi lượt bằng chú thích ngắn trong listing.

**Thứ hai, làm rõ trường hợp riêng.** Thay câu cuối `L07-2-09` bằng

> Với đặc trưng chỉ thị, Monte Carlo mọi lần ghé dạng bảng là trường hợp riêng.

Điều này cũng tránh phải giới thiệu \(e_s\) mà chưa nói đó là vector đơn vị.

**Thứ ba, hiện phép tính lợi tức trước các cập nhật.** Trên `L07-2-10`, ở dãy phần thưởng lượt 1, cho hiện một mũi tên ngược với các kết quả

\[
-10\ \longrightarrow\ -3\ \longrightarrow\
-\tfrac12\ \longrightarrow\ \tfrac74.
\]

Sau đó mới cho hiện các hàng cập nhật xuôi. Có thể thay phần dãy dữ kiện bằng một dải hai hàng phần thưởng và lợi tức, giữ nguyên chiều cao dự kiến.

**Thứ tư, làm nổi sự phụ thuộc giữa hai hàng liên tiếp.** Chẳng hạn, khi hiện hàng thứ hai của lượt 1, dùng đường nối mảnh từ tham số mới \(7/16\) ở hàng đầu sang dự đoán \(7/8\) ở hàng sau. Trên đường nối ghi “nhân 2”.

Điểm sinh viên cần nhìn thấy là dự đoán ở Nóng đã thay đổi trước khi Nóng được cập nhật lần đầu.

Câu cuối nên ghi rõ phạm vi của kết quả.

> Với bước học này, lần cập nhật cuối đặt dự đoán ở Nóng bằng âm 10, nên cả hai lượt đều kết thúc ở \(w=-5\).

### 4.8. Cho sinh viên phân biệt bước học minh họa và bước học hội tụ

**`L07-2-10`–`L07-2-12` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Sau hai lượt, tham số đều bằng âm 5. Hai trang sau lại khẳng định thuật toán hội tụ về khoảng âm 0,807.

Đây là một cơ hội dạy học tốt. Nếu không nối hai kết quả, sinh viên có thể nghĩ rằng âm 5 là điểm tới thực nghiệm của thuật toán hoặc định lý mâu thuẫn với bảng chạy tay.

Ở `L07-2-11`, cần cho thấy nguồn của hệ số \(c\).

\[
\mathbb E_\mu\lVert x\rVert^2=\tfrac74,\qquad
c=\alpha\,\mathbb E_\mu\lVert x\rVert^2
=\tfrac14\cdot\tfrac74=\tfrac7{16}.
\]

Dòng chữ giải thích

> Hệ số \(c\) điều chỉnh mức sửa dự đoán so với sai số.

Có thể chuyển công thức bước học thành khối hiển thị để giảm số ký hiệu nội dòng. Giữ bốn lưu ý cài đặt, với mỗi dòng là một câu hoàn chỉnh.

Ở `L07-2-12`, nên thay câu mở đầu bằng

> Hai lượt vừa xét dùng bước học hằng. Định lý sau xét bước học giảm dần.

Câu này chính xác hơn phát biểu tuyệt đối “Bước học hằng không đủ”.

Cần lưu ý thêm rằng quy tắc bỏ lượt bị cắt ở `L07-2-11` không bảo đảm dữ liệu giữ nguyên phân phối. Ghi chú phần Đọc thêm đã chỉ rõ vấn đề. Có thể diễn đạt ngắn trong cùng mục cài đặt.

> Bỏ lượt bị cắt vì thiếu lợi tức đầy đủ. Việc bỏ lượt có thể làm lệch phân bố dữ liệu.

### 4.9. Làm cho chứng minh khớp thuật toán thực tế

**`L07-2-12`, `L07-2-13` — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Có hai vấn đề.

**Giả thiết hội tụ chưa đủ trên mặt trang.** Định lý 07.12 của ghi chú còn yêu cầu không gian trạng thái hữu hạn, các lượt cùng phân bố đầu, phần thưởng và đặc trưng bị chặn. Storyboard đưa một phần các giả thiết này xuống ghi chú diễn giả.

Có thể tổ chức lại `L07-2-12` theo hướng sau, sử dụng trần 50 âm tiết của trang hội tụ.

> **Giả thiết:** Trạng thái hữu hạn. Thưởng và đặc trưng bị chặn. Chính sách cố định sinh các lượt độc lập, cùng phân bố đầu, kết thúc gần chắc chắn. Ma trận \(\Sigma_\mu\) khả nghịch.
>
> **Kết luận:** \(w_k\) hội tụ gần chắc chắn về \(w_{\mathrm{MC}}\).

Đặt điều kiện Robbins–Monro và quy ước bước học hằng trong lượt vào cùng khối công thức hoặc câu mở đầu được rút gọn. Khi dựng cần đo lại toàn trang để giữ trần.

**Ý tưởng chứng minh đang xét một phiên bản trung gian.** `L07-2-13` giữ cố định tham số trong lượt, còn listing thay đổi tham số ở mỗi lần ghé. Ghi chú §Đọc thêm giải thích sai khác này có bậc hai theo bước học, với hệ số phụ thuộc độ dài lượt.

Nên thể hiện sự phân biệt đó ngay trên trang.

> Trước hết, xét một lượt với tham số giữ nguyên.
>
> Cập nhật sau từng lần ghé tạo sai khác bậc hai theo bước học.

Rút gọn chú giải của công thức hiện tại, đồng thời ghi rõ hệ số 8 là độ dài lượt trung bình.

Có thể viết phần trung bình theo dạng dễ đọc hướng hơn.

\[
8\left(-\frac{24}{17}-\frac74w\right)
=14(w_{\mathrm{MC}}-w).
\]

Dạng này cho thấy ngay tham số ở bên trái nghiệm thì được đẩy sang phải, ở bên phải nghiệm thì được kéo sang trái.

Đây là một phép biến đổi trực tiếp từ số liệu trong ghi chú. Có thể dùng nó thay phần triển khai số hiện tại, tránh đưa thêm một công thức dài ngoài hai khối cho phép.

### 4.10. Biến trang giới hạn thành trang trả lời cho hai lượt chạy tay

**`L07-2-14` — Ý đồ của mạch, Trực quan hóa, Mạch dẫn dắt.**

Trang hiện tại có hai loại sai số nhưng chỉ có số thay cho phần thứ nhất. Đồng thời, chi phí nằm ở listing, nhận xét không chệch nằm ở trang ý tưởng, phương sai nằm ở trang giới hạn.

Theo NT-RL-14, đây là điểm trừ về **Mạch dẫn dắt** vì phần đánh giá chưa tập hợp đủ các kết quả cần đối chiếu khi thuật toán kết thúc vòng đầy đủ.

Tôi đề nghị dùng lại hình parabol của trang cực tiểu và đánh dấu thêm kết quả sau hai lượt.

Tính từ các số đã có,

\[
\overline{\mathrm{VE}}(-5)
=\frac{43039}{1156}\approx37{,}23.
\]

Vì vậy,

\[
37{,}23\approx
\underbrace{6{,}46}_{\text{do đặc trưng}}
+\underbrace{30{,}77}_{\text{do ước lượng}}.
\]

**Hình đề xuất.** Vẽ đường cong với điểm thấp nhất ở \(-96/119\), điểm sau hai lượt ở \(-5\). Một đoạn đứng từ trục ngang tới mức 6,46 biểu diễn sai số do đặc trưng. Đoạn từ mức 6,46 lên mức 37,23 biểu diễn sai số ước lượng.

Số 37,23 giúp giải thích ngay vì sao hai lượt trùng nhau chưa cho biết thuật toán đã học tốt.

Phần chữ nên tập trung vào đánh đổi của phương pháp.

> Lợi tức không chệch nhưng có thể có phương sai lớn. Thuật toán giữ cả lượt và chờ lượt kết thúc mới cập nhật.

Giữ chi phí \(O(dT)\) mỗi lượt, bổ sung bộ nhớ \(O(d+T)\) nếu còn chỗ bằng cách chuyển dòng chi phí từ `L07-2-09` sang đây.

Dữ kiện Lunar Lander nên ghi “trung bình khoảng 270 bước”, đúng mức độ chính xác của Nhận xét 07.13.

Trang `L07-3-01` sẽ tiếp nhận câu chuyện bằng bốn bước chờ trên lượt thứ nhất, không cần giới thiệu thêm thuật toán ngay ở `L07-2-14`.

### 4.11. Sửa lời giải câu hỏi nhanh

**`L07-2-15` — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Câu hỏi tốt vì kiểm tra một hiểu nhầm quan trọng. Tuy nhiên, lời loại phương án A hiện chưa đủ chặt.

“Không \(w\) nào khớp \(v_\pi\)” chỉ cho biết không thể đúng đồng thời ở hai trạng thái. Riêng dự đoán ở Mát hoàn toàn có thể bằng \(24/17\) với một tham số thích hợp. Cần giải thích vì sao thuật toán không chọn tham số ấy.

Đề nghị rút lời giải thành

> **Lời giải:** B đúng. Ở Mát, dự đoán bằng tham số. Thuật toán cực tiểu hóa sai số chung của hai trạng thái.

Có thể giữ chú thích ngắn cho hai phương án C và D nếu còn dung lượng. Ưu tiên giải thích phương án A vì đây là hiểu nhầm có giá trị nhất.

Câu hỏi cũng nên xác định rõ xe đua dưới chính sách chọn đều, như phiên bản đầy đủ trong `storyboard-chung.md` §1.9.

### 4.12. Giữ bài tập cuối mạch nhưng làm rõ nhiệm vụ

**`L07-2-16` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Bốn ý phù hợp Bài tập 07.2 và tạo cơ hội vận dụng sự khác nhau giữa mọi lần ghé với lần ghé đầu tiên.

Nên sửa câu mở đầu thành một câu hoàn chỉnh.

> Xét xe đua dưới chính sách chọn đều. Mọi lượt bắt đầu ở Mát và dùng đặc trưng mức nóng.

Ý (d) nên gọi đủ tên “Monte Carlo gradient lần ghé đầu tiên” để tránh sinh viên quay về biến thể dạng bảng.

Giữ nguyên quy định không có lời giải trên trang này.

---

## 5. Rà soát mật độ, thuật ngữ và tính nhất quán

### 5.1. Những trang cần kiểm đếm trước khi dựng

Storyboard ghi “đo; trần 40” ở nhiều trang nhưng chưa cung cấp kết quả đo cụ thể. Chưa có HTML và SVG hoàn chỉnh để xác nhận mật độ cuối cùng.

Tuy nhiên, ngay trong phần văn bản đã có các vị trí cần chỉnh.

**`L07-2-03`, `L07-2-08`, `L07-2-09`, `L07-2-11`, `L07-2-15`, `L07-2-16` — Trực quan hóa.**

Nếu đếm các biểu thức nội dòng ngoài khối hiển thị, có những trang vượt giới hạn bốn biểu thức ngay cả khi chưa tính nhãn SVG. Chẳng hạn, `L07-2-09` có năm biểu thức trong lời dẫn, đầu vào, đầu ra, chi phí và câu trường hợp riêng. `L07-2-11` cũng có năm biểu thức nội dòng.

Đề nghị xử lý tại nguồn.

- `L07-2-03` chuyển giả thiết cập nhật vào khối công thức thứ hai.
- `L07-2-08` dùng tên đại lượng bằng lời trong câu nối, để ký hiệu ở công thức chính.
- `L07-2-09` chuyển chi phí về trang đánh giá và dùng chữ “đặc trưng chỉ thị”.
- `L07-2-11` đưa phép chọn bước học vào khối hiển thị.
- `L07-2-15` rút phần lời giải, tránh lặp công thức đã có trong phương án.
- `L07-2-16` gọi các đại lượng bằng tên đầy đủ trong đề bài và gom những dữ kiện cần thiết vào một khối công thức.

Không nên thu nhỏ chữ ở bảng chạy tay. `L07-2-10` có hai bảng cùng xuất hiện nên cần kiểm tra chiều cao thực tế ở trạng thái đã hiện đủ fragment.

### 5.2. Tên gọi và ký hiệu xuất hiện lần đầu

**`L07-2-01`–`L07-2-13` — Liên kết ví dụ–toán.**

Các mục cần sửa hoặc xác nhận gồm

- `L07-2-01` giải thích \(d\) là số đặc trưng, nói rõ tính tuyến tính theo tham số.
- `L07-2-02` dùng tên tiếng Anh đầy đủ *indicator feature* cho đặc trưng chỉ thị.
- `L07-2-03` giới thiệu \(e\) là sai số giữa mục tiêu và dự đoán.
- `L07-2-04` giải thích \(h\), vai trò của \(P_\pi\) và ý nghĩa của số bước trung bình.
- `L07-2-05` có thể dùng tên tiếng Anh *mean squared value error* như Định nghĩa 07.7 của ghi chú.
- `L07-2-08` đưa tên *gradient Monte Carlo* vào lần giới thiệu nội dung, đúng quy ước của storyboard chung.
- `L07-2-09` giải thích \(K\), \(T\) nếu quy ước tiên quyết chưa nêu.
- `L07-2-11` giải thích hệ số \(c\).
- `L07-2-13` ghi rõ 8 là độ dài trung bình của lượt.

Không cần định nghĩa lại Monte Carlo, lợi tức, giá trị trạng thái hay bước học của Bài 05–06.

### 5.3. Câu đủ nghĩa và ngôn ngữ mặt trang

**`L07-2-01`, `L07-2-03`, `L07-2-05`, `L07-2-11`, `L07-2-14` — Mạch dẫn dắt.**

Một số dòng đang có dạng cụm ghi nhớ hoặc câu phụ thuộc.

- `L07-2-01` — “gradient theo \(w\) là \(x(s)\)” cần diễn giải tác dụng của kết quả.
- `L07-2-03` — Dòng bắt đầu bằng “vì” sau hình nên nối với một mệnh đề chính.
- `L07-2-05` — “sai số bình phương trung bình tại một bước…” nên viết thành “Đại lượng này đo bình phương sai số trung bình trên các bước của nhiều lượt.”
- `L07-2-11` — “Khi viết thành chương trình:” có thể bỏ vì tiêu đề đã cung cấp bối cảnh.
- `L07-2-14` — “Hội tụ về …, nhưng:” nên thay bằng một câu đầy đủ nêu hạn chế của thuật toán.

Các số thứ tự chú giải công thức cần được trình bày như chỉ dẫn liên kết với dấu ngoặc dưới công thức, tránh dựng thành huy hiệu số.

### 5.4. Các điểm chưa nhất quán giữa hai tệp storyboard

**`storyboard-chung.md` §1.3, §1.5, §1.7–§1.9 — Mạch dẫn dắt.**

Có một số tham chiếu còn theo thứ tự của phiên bản trước.

- §1.3 ghi ba cách cân ở `L07-2-06`, cực tiểu ở `L07-2-07`. Storyboard mạch hiện đặt cực tiểu ở `L07-2-06` và so sánh ở `L07-2-07`.
- §1.5 ghi quan hệ trường hợp riêng của Monte Carlo ở `L07-2-08`. Câu này hiện ở `L07-2-09`.
- §1.7–§1.9 nhiều lần ghi nghiệm cực tiểu và các ký hiệu liên quan ở `L07-2-07`. Bản mạch hiện tại dùng `L07-2-06`.
- §1.5 mô tả chi phí nằm trong đánh giá, nhưng mặt trang thực tế đặt ở `L07-2-09`.
- §1.8 nói tên tiếng Anh của Monte Carlo gradient xuất hiện tại `L07-2-08`, trong khi mặt trang chưa có.

Nên cập nhật bản đồ chung đồng thời với quyết định hoán đổi hai trang so sánh và cực tiểu. Đây là lỗi đồng bộ tài liệu, chưa phải lỗi kiến thức của sinh viên.

## 6. Phương án chỉnh sửa trong quỹ 17 trang

Toàn bài đã đạt 72 trang, 120 phút, sáu mạch. Phương án dưới đây giữ nguyên số trang và thời lượng 30 phút của mạch 2.

- **`L07-2-00`–`L07-2-03`, 6 phút.** Giữ định nghĩa và ba cách chọn đặc trưng. Dùng hình cập nhật ở Mát làm dự đoán ở Nóng xấu đi để tạo nhu cầu đo sai số.
- **`L07-2-04`–`L07-2-07`, 8 phút.** Giải thích phép đếm lượt ghé, định nghĩa sai số, so sánh với trọng số đều rồi tìm cực tiểu. Đảo vai trò hai trang cuối của cụm.
- **`L07-2-08`–`L07-2-10`, 8 phút.** Nêu hai đại lượng chưa biết, giải thích hai cách thay thế bằng dữ liệu, giữ listing và bổ sung quá trình tính lợi tức ngược trước bảng cập nhật xuôi.
- **`L07-2-11`–`L07-2-14`, 6 phút.** Giải thích bước học, nêu đủ giả thiết, nối chứng minh với thuật toán, dùng lại parabol để giải thích kết quả sau hai lượt.
- **`L07-2-15`–`L07-2-16`, 2 phút.** Sửa lời loại phương án A, giữ bài tập hai cách cân và không đưa lời giải lên trang đề.

Nếu chỉ có thời gian chỉnh năm vị trí trước khi dựng, thứ tự ưu tiên của tôi là `L07-2-08`, `L07-2-03`, `L07-2-13`, `L07-2-06`–`L07-2-07`, rồi `L07-2-10`–`L07-2-14`.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần. Các đề xuất đều có thể thực hiện bằng thay câu, đổi vị trí nội dung, sửa hình hoặc tái sử dụng hình trong quỹ trang hiện có.

## 8. Bảng điểm

Điểm dưới đây dành cho storyboard mạch 2 hiện tại, trước khi áp dụng các đề xuất. Việc kiểm tra các mạch khác theo bản đồ chung chỉ được tính khi có ảnh hưởng trực tiếp đến đầu vào hoặc đầu ra của mạch 2.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Thấy mục tiêu chọn tham số tốt nhất, nhưng cần nối lại giới hạn của đặc trưng từ `L07-1-06` và `L07-2-03`. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8 — Kể được các bước và vai trò của lợi tức, còn thiếu lý do cập nhật mọi lần ghé ở `L07-2-08`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8 — Vòng thuật toán đầy đủ, nhưng dữ kiện hai lượt xuất hiện muộn và phi ví dụ ở `L07-2-07` đứng sau tính chất. |
| Trực quan hóa | 8 | Mốc 8 — Hình đặc trưng, đồ thị chuyển và parabol mang ý chính, còn thiếu hình diễn giải hướng học và hai loại sai số ở `L07-2-13`–`L07-2-14`. |
| Liên kết ví dụ–toán | 8 | Mốc 8 — Các phép thay số đúng và nhất quán, nhưng nguồn gốc của số lần ghé, hệ số bước học và hệ số 8 còn phải tự suy ra. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8 — Có nghiệm trực quan và ý tưởng chứng minh, còn thiếu giải thích sự khác nhau giữa giữ cố định tham số và cập nhật trong lượt ở `L07-2-13`. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8 — Thấy quan hệ giữa gradient và quy tắc cập nhật, nhưng chưa thấy rõ phân bố ghé sinh ra vòng duyệt mọi lần ghé ở `L07-2-08`–`L07-2-09`. |
