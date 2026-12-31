# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `dd21883` cộng thay đổi chưa commit; 16 trang (L07-1-05, L07-1-06, L07-1-07, L07-1-09, L07-1-01, L07-1-02, L07-2-02, L07-3-07, L07-2-12, L07-4-01, L07-1-03, L07-1-04, L07-2-03, L07-2-05, L07-1-08, L07-1-10).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-1-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý storyboard Bài 07 — Mạch 1. Mở đầu

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung dự kiến xuất hiện trên mặt trang và hình, kể cả năm dòng mục tiêu được dẫn chiếu ở `L07-1-03`. Tôi chưa dùng lời giải thích trong ghi chú diễn giả để bổ sung những chỗ thiếu.

### 1.1. Ý đồ của phần này

Ở các bài trước, mỗi trạng thái hoặc mỗi cặp trạng thái–hành động có một ô để lưu giá trị. Khi có quá nhiều trạng thái, sau hàng nghìn lượt vẫn còn rất nhiều ô chưa được ghé, nên bài này chuyển sang học một hàm có ít tham số dùng chung.

Ví dụ xe đua cho thấy một cập nhật có thể thay đổi dự đoán ở cả trạng thái khác, nhưng dùng chung tham số cũng khiến ta không thể khớp mọi giá trị thật. Bài học sẽ tìm cách học các tham số ấy từ các lượt tương tác.

Tôi còn ba điều chưa kể lại được trọn vẹn.

- Vì sao không thể lập bảng cho không gian trạng thái liên tục và ô chưa ghé giữ giá trị gì — **không rút ra được từ trang chiếu** (`L07-1-05`).
- Bài toán điều khiển cần tìm gì, khác bài toán dự đoán ở đầu ra nào — **không rút ra được từ trang chiếu** (`L07-1-04`, `L07-1-07`).
- Vì sao việc không khớp được hai giá trị thật dẫn tới nhu cầu đo và cân sai số — **không rút ra được từ trang chiếu** (`L07-1-06`–`L07-1-10`).

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo dạng bảng — `L07-1-02`

**Ý tưởng.** Dùng lợi tức làm mục tiêu để sửa giá trị đang lưu tại trạng thái đã ghé.

Tôi đọc được cách làm như sau.

1. Lấy giá trị hiện đang lưu ở ô của trạng thái.
2. So sánh lợi tức với giá trị đó.
3. Lấy một phần chênh lệch để sửa ô hiện tại.

Cách này kéo giá trị đang lưu về phía kết quả quan sát được. Tuy nhiên, cập nhật một ô không giúp ô khác học theo.

Thời điểm có đủ lợi tức để cập nhật — **không rút ra được từ trang chiếu** (`L07-1-02`). Đây là kiến thức đã học, có thể nhắc lại rất ngắn.

#### TD(0) dạng bảng — `L07-1-02`

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị ước lượng của trạng thái kế tiếp để tạo mục tiêu.

Tôi lấy phần thưởng, cộng phần giá trị kế tiếp đã chiết khấu, so với giá trị hiện tại rồi sửa ô tương ứng.

Điểm khác Monte Carlo nằm ở cách tạo mục tiêu. Lợi ích của việc thay đổi mục tiêu đối với thời điểm cập nhật chưa được nói thành lời.

#### Sarsa và Q-learning dạng bảng — `L07-1-02`

Tôi biết cả hai cập nhật ô của từng cặp, thay vì chỉ cập nhật ô của trạng thái.

Cặp gồm những gì, hai thuật toán chọn mục tiêu khác nhau như thế nào, và vì sao cần giá trị của cặp để điều khiển — **không rút ra được từ trang chiếu** (`L07-1-02`).

#### Xấp xỉ hàm tuyến tính — `L07-1-05`–`L07-1-08`

**Ý tưởng.** Dùng một số ít hệ số chung để tính giá trị của nhiều trạng thái.

Tôi hiểu cách sử dụng hàm trên xe đua như sau.

1. Quan sát xe đang Mát hay Nóng.
2. Đổi trạng thái thành mức nóng tương ứng, bằng một hoặc hai.
3. Nhân mức nóng với hệ số đang học để có dự đoán.
4. Khi hệ số thay đổi, tính lại dự đoán của cả hai trạng thái.

Cách này tiết kiệm số giá trị cần lưu. Học ở Mát cũng làm dự đoán ở Nóng thay đổi.

Đổi lại, dự đoán ở Nóng bị buộc phải gấp đôi dự đoán ở Mát. Hai giá trị thật có dấu trái ngược nhau nên không thể cùng được dự đoán đúng.

Cách chọn mức thay đổi của hệ số, chẳng hạn vì sao lại tăng đúng bảy phần mười sáu — **không rút ra được từ trang chiếu** (`L07-1-08`).

#### Bốn thuật toán sẽ học — `L07-1-03`, `L07-1-04`

Từ sơ đồ nội dung, tôi nhận ra hai nhánh.

- **Monte Carlo gradient** dùng cho dự đoán. Cách biến lợi tức thành cập nhật tham số — **không rút ra được từ trang chiếu** (`L07-1-04`).
- **TD(0) bán gradient** là cải tiến sau Monte Carlo gradient. Lý do gọi là bán gradient và phần cập nhật thay đổi — **không rút ra được từ trang chiếu** (`L07-1-04`).
- **Sarsa bán gradient** dùng cho điều khiển với giá trị hành động tuyến tính. Cách chọn hành động và học hệ số — **không rút ra được từ trang chiếu** (`L07-1-04`).
- **Q-learning bán gradient** là cải tiến sau Sarsa. Cách thay đổi mục tiêu và quan hệ với bộ ba bất ổn — **không rút ra được từ trang chiếu** (`L07-1-04`).

Đây là những nội dung được báo trước trong mục lục. Tôi chưa cần biết toàn bộ thuật toán ở mạch mở đầu, nhưng cần biết từng nhánh sẽ giải quyết vấn đề nào.

DQN ở `L07-1-09` được giải thích tên đầy đủ. Vai trò của nó trong việc so sánh các cách biểu diễn giá trị chưa rõ từ hình dự kiến.

### 1.3. Các công thức chính

#### `L07-1-02` — Quy tắc cập nhật dạng bảng

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

- \(V(s)\) là giá trị đang lưu ở ô của trạng thái.
- \(Y\) là mục tiêu mà ô đó cần tiến gần tới.
- \(Y-V(s)\) cho biết dự đoán hiện tại thiếu hay thừa bao nhiêu.
- \(\alpha\) quyết định lấy bao nhiêu phần chênh lệch để sửa.
- Kết quả được ghi trở lại ô vừa xét.

Tên gọi “bước học” của \(\alpha\) chưa được nhắc trên trang. Tôi hiểu vai trò của nó qua phép nhân và kiến thức cũ.

Hai mục tiêu là

\[
Y=G_t,\qquad Y=R_{t+1}+\gamma V(S_{t+1}).
\]

Tôi phân biệt được Monte Carlo dùng lợi tức, còn TD(0) dùng phần thưởng vừa nhận cộng giá trị kế tiếp đã chiết khấu.

Ý nghĩa từng ký hiệu \(G_t,R_{t+1},\gamma,S_{t+1}\) nếu không huy động kiến thức các bài trước — **không rút ra được từ trang chiếu** (`L07-1-02`).

#### `L07-1-05` — Từ đặc trưng tới giá trị

\[
\hat v=w^\top x.
\]

Hình cho biết trạng thái đi qua đặc trưng rồi thành giá trị ước lượng. Các trạng thái dùng chung tham số.

Ý nghĩa của phép chuyển vị, cách kết hợp từng hệ số với từng đặc trưng và việc đại lượng nào được học — **không rút ra được từ trang chiếu** (`L07-1-05`).

Với bảng Lunar Lander, tôi đọc được rằng 1.896 trong 9.216 ô đã được ghé, tương ứng khoảng 20,6%. Tôi chưa biết các ô được tạo ra từ đâu và 79,4% còn lại có dự đoán như thế nào.

#### `L07-1-06` — Xe đua với một tham số

\[
\hat v(s,w)=w\,x(s),\qquad
v_{\pi_{\mathrm{deu}}}
=\left(\frac{24}{17};-\frac{84}{17}\right).
\]

- \(s\) là trạng thái xe.
- \(x(s)\) là mức nóng của trạng thái đó.
- \(w\) là hệ số chung.
- \(\hat v(s,w)\) là giá trị mà hàm dự đoán.
- \(\pi_{\mathrm{deu}}\) là chính sách chọn đều hai hành động.
- \(\gamma=\tfrac12\) là hệ số chiết khấu được giữ cố định trong ví dụ.

Tôi suy ra dự đoán ở Mát bằng hệ số chung, còn dự đoán ở Nóng bằng hai lần hệ số ấy.

Số nào trong cặp giá trị thật thuộc về Mát, số nào thuộc về Nóng, và chúng được lấy từ kết quả nào — **không rút ra được từ trang chiếu** (`L07-1-06`).

Không thể tự tính hai giá trị thật từ hình vì xác suất chuyển đã được che.

#### `L07-1-07` — Đích của dự đoán

Tôi cần học tham số để giá trị dự đoán gần giá trị thật tại những trạng thái thường gặp, trong khi chính sách được giữ cố định.

Ý nghĩa của \(p\), của \(d=1\), và cách đo “gần” khi hai trạng thái có sai số khác nhau — **không rút ra được từ trang chiếu** (`L07-1-07`).

Công thức giá trị hành động có tham số của bài toán điều khiển cũng chưa xuất hiện.

#### `L07-1-08` — Độ lan của cập nhật

\[
\hat v(\mathrm N,w)=2w.
\]

Vì dự đoán ở Nóng gấp đôi hệ số, khi hệ số tăng bảy phần mười sáu thì dự đoán ở Nóng tăng bảy phần tám. Kết quả này cho thấy học ở một trạng thái có thể đổi dự đoán ở trạng thái khác.

Đây là phép tính tôi tự kể lại được rõ nhất trong mạch.

---

## 2. Nhận định chung

**Mạch mở đầu đã có một ví dụ rất tốt để giải thích cả lợi ích lẫn giới hạn của việc dùng chung tham số. Điểm yếu lớn nhất là mặt trang chưa chuyển tải đầy đủ câu chuyện mà storyboard đã viết cho người dựng.**

Ba việc cần sửa trước khi dựng slide, theo thứ tự ưu tiên:

1. Đặt rõ cả hai bài toán, đặc biệt là điều khiển, trước khi đi sâu vào ví dụ.
2. Làm cho sinh viên nhìn thấy tác động của cùng một cập nhật trên bảng tra và trên hàm có tham số.
3. Nối sự bất khả khớp trên xe đua với nhu cầu lựa chọn một thước đo sai số.

Bản đồ chung đã dùng đủ **72 trang, 120 phút, 6 mạch**. Các đề xuất dưới đây giữ nguyên 10 trang và 14 phút của mạch mở đầu.

## 3. Góp ý theo từng trang

### `L07-1-01` — Bìa

**Giữ nguyên.**

Tên bài ngắn, không có câu luận điểm. Không cần thêm câu dẫn hoặc câu hỏi lên bìa.

Theo bản đồ mạch, mạch mở đầu dùng bìa thay cho trang tiêu đề mạch riêng. Không trừ điểm vì thiếu dòng khóa ở đây.

### `L07-1-02` — Tiên quyết và quy ước

**Điểm trừ — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Công thức cập nhật đúng, nhưng trang đang để sinh viên tự nhận ra phần nào được giữ lại khi chuyển từ dạng bảng sang xấp xỉ hàm.

Cụm “ô của từng cặp” cũng thiếu hai thành phần của cặp.

**Đề xuất sửa mặt trang**

> **Nhắc lại:** Monte Carlo và TD(0) dùng bước học \(\alpha\) để sửa một ô theo mục tiêu \(Y\).
>
> **Nhắc lại:** Sarsa và Q-learning sửa ô của cặp trạng thái–hành động.

Giữ phần giải thích tên TD ở lần dùng đầu và hai dòng công thức hiện có.

**Hình thức trình bày đề xuất**

Đặt ngoặc dưới ba thành phần của phép cập nhật, với các chú thích ngắn “giá trị cũ”, “bước học”, “sai số”. Hai mục tiêu được căn thẳng hàng dưới cùng một ký hiệu \(Y\).

Nhờ vậy, sinh viên nhìn thấy ngay khung cập nhật sẽ được dùng lại. Không cần định nghĩa lại bốn thuật toán của Bài 05–06.

### `L07-1-03` — Mục tiêu học tập

**Điểm trừ nhẹ — Ý đồ của mạch.**

Năm mục tiêu ở `storyboard-chung.md`, §1.3, phù hợp về số lượng và đều có trang phục vụ. Tuy nhiên, không dòng nào nói trực tiếp năng lực điều khiển. Sinh viên có thể hiểu đây là bài chỉ học dự đoán và các định lý hội tụ.

Đề xuất thay dòng thứ ba bằng:

> Chạy tay thuật toán dự đoán và điều khiển.

Tên các thuật toán cụ thể vẫn có ở trang nội dung ngay sau đó. Dòng này giúp hai bài toán xuất hiện ngang hàng từ đầu.

### `L07-1-04` — Nội dung

**Điểm trừ — Trực quan hóa; Ý đồ của mạch.**

Sơ đồ hai hàng là lựa chọn đúng. Tuy nhiên, nhãn “mục tiêu trên cặp” chưa giải thích vì sao phải chuyển từ trạng thái sang cặp. Hình còn có nguy cơ lặp lại danh sách tên thuật toán bên trái.

**Đề xuất hình**

Ở đầu mỗi hàng, đặt một hình nhỏ thể hiện đầu ra cần học.

- Hàng **Dự đoán** có một nút Mát nối tới một giá trị \(\hat v(s,w)\). Chú thích “Đánh giá chính sách”.
- Hàng **Điều khiển** có cùng nút Mát, tách thành hai nhánh chậm và nhanh, mỗi nhánh có một giá trị \(\hat q(s,a,w)\). Chú thích “So sánh hành động”.
- Giữ các mũi tên Monte Carlo gradient → TD(0) bán gradient và Sarsa bán gradient → Q-learning bán gradient.
- Thay “mục tiêu trên cặp” bằng “Từ trạng thái sang cặp”.

Hai hàng cần được căn cùng các cột tương ứng. Không dùng huy hiệu số cho hai bài toán.

Nếu bố cục hai cột khiến chữ hình chỉ còn khoảng 15,6 px như storyboard ước tính, nên dùng phương án danh sách trên, hình dưới đã dự kiến và tận dụng chiều rộng trang. Không thu nhỏ chữ tiếp.

### `L07-1-05` — Bảng tra khi trạng thái nhiều

**Điểm trừ — Ý đồ của mạch; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Đây là trang quyết định sinh viên có thực sự thấy nhu cầu học xấp xỉ hàm hay không.

Hiện có bốn vấn đề.

- Ba giới hạn quan trọng của bảng chủ yếu nằm trong ghi chú diễn giả.
- Chưa nói Lunar Lander có trạng thái liên tục và bảng được tạo bằng rời rạc hóa.
- Theo `ghi-chu.md`, Ví dụ 07.1, 1.896 ô là kết quả của **1.958 lượt kết thúc thật** trong 2.000 lượt huấn luyện. Có 42 lượt bị cắt. Nhãn hiện tại dễ khiến người đọc hiểu sai tập dữ liệu dùng để tính.
- Hình đưa tích vô hướng vào trước khi giải thích đặc trưng và tham số.

**Đề xuất thay bảng nhỏ bằng hình độ phủ**

Vẽ một thanh ngang chia hai phần theo đúng tỉ lệ:

- Phần đã ghé chiếm 20,6%, ghi “1.896 ô đã ghé”.
- Phần còn lại chiếm 79,4%, ghi “7.320 ô chưa ghé”.
- Trên thanh ghi “9.216 ô”.
- Phía dưới ghi “1.958 lượt kết thúc thật”.

Có thể giữ số 2.000 lượt và 42 lượt bị cắt trong chú thích dữ liệu nếu còn dung lượng.

Bên cạnh, vẽ hai ô gần nhau biểu diễn hai trạng thái chỉ khác chút ít về độ cao. Khi cập nhật ô thứ nhất, ô thứ hai vẫn giữ giá trị khởi tạo. Dùng nét viền và mũi tên để phân biệt hai ô, ngoài màu sắc.

**Lời mặt trang đề xuất**

> Lunar Lander có trạng thái liên tục. Chia nhỏ không gian trạng thái làm bảng lớn nhanh. Ô chưa ghé giữ nguyên giá trị khởi tạo.

> Xấp xỉ hàm (function approximation) dùng chung tham số giữa các trạng thái.

Giữ tên “bảng tra (lookup table)” trong tiêu đề hoặc phần hình. Đưa biểu thức \(w^\top x\) về `L07-2-01`, nơi nó được giải thích đầy đủ.

Điều quan trọng là sinh viên nhìn thấy được **một ô chưa học gì dù ô bên cạnh đã học**. Chỉ riêng tỷ lệ 20,6% chưa truyền đạt hết điều này.

### `L07-1-06` — Xe đua với một tham số

**Điểm trừ — Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt.**

Trang này có dữ liệu toán học tốt nhất để tạo trực giác, nhưng cách đặt hai phân số trong một vector chưa tận dụng được chúng.

Câu “Nóng luôn gấp đôi Mát” còn có thể bị hiểu thành giá trị thật ở Nóng gấp đôi Mát. Điều đó trái với chính hai giá trị thật trên trang.

**Đề xuất hình**

Giữ đồ thị xe đua bên trái. Ghi đủ Mát (M), Nóng (N), Quá nhiệt (Q, kết thúc). Dưới ba nút lần lượt đặt mức nóng \(1,2,0\).

Bên phải dùng hai hàng căn thẳng với hai nút Mát và Nóng:

- Hàng Mát đặt dự đoán \(w\) cạnh giá trị thật \(24/17\).
- Hàng Nóng đặt dự đoán \(2w\) cạnh giá trị thật \(-84/17\).

Đặt nhãn “Dự đoán” và “Giá trị thật” trên hai cột. Hai phân số thật có thể kèm dấu cộng, trừ nổi bật để sinh viên nhận ra ngay sự mâu thuẫn.

Không cần thêm phép chia hai phân số.

**Lời mặt trang đề xuất**

> Chính sách chọn đều hai hành động, \(\gamma=\tfrac12\). Mức nóng là đặc trưng \(x\), còn \(w\) là hệ số cần học.

\[
\hat v(s,w)=w\,x(s).
\]

> Hai dự đoán không thể trái dấu, trong khi hai giá trị thật trái dấu.

Dùng nhãn “Nhắc lại: Bài 04” cạnh cột giá trị thật. Điều này giải thích nguồn của các giá trị mà không phải mở lại xác suất chuyển hoặc giải phương trình Bellman.

**Bổ sung hai lượt của Bài 05 trong chính hình**

Tận dụng hai lần hiện dần để tô lần lượt các cạnh đã đi qua, đồng thời hiện hai dải quỹ đạo ngắn:

- Lượt 1 đi Mát → Nóng → Mát → Nóng → Quá nhiệt, với thưởng \(2,1,2,-10\).
- Lượt 2 đi Mát → Mát → Nóng → Quá nhiệt, với thưởng \(1,2,-10\).

Ghi hành động ngay trên mũi tên bằng tên đã có trong hình. Chưa cần tính lợi tức hay cập nhật.

Hai dải này giúp sinh viên nhận ra tất cả các bảng chạy tay về sau đều dùng lại cùng dữ liệu. Đây vẫn là một ví dụ chung theo TB25.

### `L07-1-07` — Bài toán dự đoán với xấp xỉ hàm

**Điểm trừ lớn nhất — Ý đồ của mạch; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Có sự không khớp giữa mô tả và mặt trang.

- Phần “Câu chuyện” hứa giới thiệu hai bài toán.
- Phần “Quyết định” nói đã thêm điều khiển và phi ví dụ.
- Mặt trang thực tế chỉ có định nghĩa dự đoán và dòng “Xe đua: \(d=1\)”.
- `storyboard-chung.md`, §1.8, nói \(d\) được giải thích ở `L07-1-06`, nhưng mặt trang đó chưa có ký hiệu này.

Ngoài ra, cụm “không đọc \(p\)” và dòng “Xe đua: \(d=1\)” chưa đủ nghĩa nếu đọc độc lập.

**Đề xuất đổi tên trang thành “Hai bài toán với xấp xỉ hàm”** và đặt trang này trước trang xe đua.

Có thể dùng một dòng chung và hai hàng đối chiếu trên mặt trang:

> Tác tử học từ các lượt, không biết mô hình chuyển trạng thái.

> **Dự đoán** giữ chính sách cố định, ước lượng giá trị tại trạng thái thường ghé.

\[
\hat v(s,w)\approx v_\pi(s)
\]

> **Điều khiển** so sánh giá trị hành động để chọn chính sách có giá trị cao.

\[
\hat q(s,a,w)
\]

Hai hàng dùng cùng cấu trúc hình đã giới thiệu ở `L07-1-04`. Giải thích trực tiếp trong hình rằng \(w\) là tham số cần học. Dùng các nhãn đầu vào, đầu ra ngắn để thể hiện đặc trưng được chọn trước.

Đây là hai bài toán đối chiếu trong cùng một khung. Định nghĩa chi tiết về đặc trưng cặp và chính sách ε-tham lam vẫn dành cho `L07-4-01`–`L07-4-02`.

**Về phi ví dụ**

Bảng hai ô của Bài 05 **không phải phi ví dụ của xấp xỉ hàm tuyến tính**. Nó là trường hợp riêng với đặc trưng chỉ thị. Phần mô tả “Cụm khái niệm” hiện đang gán sai vai trò cho bảng.

Một phi ví dụ đúng của bài toán dự đoán đã nêu là giữ nguyên môi trường, dữ liệu và đặc trưng, nhưng cho phép tác tử đọc xác suất chuyển. Trường hợp này chỉ vi phạm giả thiết không đọc mô hình.

Có thể minh họa bằng một lớp hiện dần trên đồ thị `L07-1-06`: hiện cột xác suất vốn bị che, nối cột đó tới tác tử và đánh dấu “Đã biết mô hình”. Không cần thêm trang hoặc thêm một bài toán tính tay.

### `L07-1-08` — Câu hỏi về lan cập nhật

**Điểm trừ nhẹ — Hiểu trực quan thuật toán; Trực quan hóa; Liên kết ví dụ–toán.**

Đây là trang nên giữ. Câu hỏi đánh trúng sự khác biệt giữa bảng tra và tham số dùng chung. Các phương án nhiễu cũng bám sát những nhầm lẫn dễ gặp.

Hai điểm cần sửa là nguồn gốc số \(7/16\) và cách trình bày lời giải.

Không cần dạy Monte Carlo gradient ngay tại đây. Hãy nói rõ mức tăng là dữ kiện được cho, sau đó dùng lại chính phép tính này ở `L07-2-08`.

**Đề xuất câu hỏi**

> **Câu hỏi:** Giả sử một cập nhật ở Mát làm \(w\) tăng \(\tfrac7{16}\). Dự đoán ở Nóng tăng bao nhiêu?

Giữ bốn phương án hiện có.

**Đề xuất hình hiện dần khi giải**

Vẽ hai hàng, cùng xuất phát từ một cập nhật ở Mát.

- Hàng bảng tra có hai ô độc lập. Ô Mát tăng \(7/16\), ô Nóng đổi \(0\).
- Hàng dùng chung tham số có một nút \(w\), từ đó tách hai mũi tên ghi “nhân 1” và “nhân 2” tới Mát và Nóng.

Khi hiện lời giải, làm sáng đường từ \(w\) qua nhánh nhân hai.

\[
\Delta\hat v(\mathrm N)
=2\cdot\frac7{16}
=\frac78.
\]

Có thể tránh đưa ký hiệu mới \(\Delta\) bằng cách chỉ hiển thị phép nhân \(2\cdot\tfrac7{16}=\tfrac78\) ngay trên nhánh.

> **Lời giải:** C đúng vì hai trạng thái dùng chung hệ số. Với bảng tra, giá trị ở Nóng không đổi.

Phương án D cần được bác bỏ bằng việc chỉ ra rằng biết mức thay đổi của \(w\) đã đủ để tính kết quả. Không nên chỉ viết “A, D nghĩ như bảng tra”.

### `L07-1-09` — Ứng dụng

**Điểm trừ — Trực quan hóa; Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Năm ứng dụng cho thấy độ rộng của phương pháp, nhưng hình dự kiến phải chứa nhiều tên riêng và kỹ thuật chưa được giải thích. Nguy cơ là sinh viên nhớ danh sách trò chơi mà không nhận ra đặc trưng và tham số trong từng hệ thống.

Nguồn có trong ghi chú bài giảng và dự kiến có trong ghi chú diễn giả. Mặt trang chưa cho người tự đọc thấy nguồn của từng trường hợp.

**Đề xuất ưu tiên hai ứng dụng đại diện**

- **Dự đoán — Lunar Lander.** Vẽ tàu hạ cánh, mũi tên tới 156 đặc trưng, rồi tới một giá trị dự đoán. Đặt cạnh hình 9.216 ô ở `L07-1-05` để khép lại vấn đề ban đầu. Nguồn là bài thực hành Lunar Lander, Bài 07, Tình huống 07.1.
- **Điều khiển — bộ điều khiển bộ nhớ.** Vẽ các lệnh có thể chọn, mỗi lệnh có giá trị hành động ước lượng, một lệnh được chọn. Tác giả và năm đặt dưới hình, “İpek và cộng sự (2008)”, theo `ghi-chu.md`, §1.3.

Dòng kết nối chung có thể giữ:

> Các hệ thống chọn trước đặc trưng và học hệ số từ dữ liệu.

Nếu giữ đủ năm hàng, cần phân nhóm dự đoán và điều khiển, giải thích DRAM ở lần đầu, kiểm lại mật độ của nhãn hình, đồng thời gắn nguồn ngắn cho từng hàng.

Không cần đưa DQN vào mặt trang nếu bỏ hàng Atari. Đây là cách giảm số tên mới mà vẫn giữ đủ hai ứng dụng có nguồn.

### `L07-1-10` — Vấn đề trung tâm

**Giữ nguyên.**

> **Câu hỏi:** Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?

Câu hỏi khớp với phần chung và ghi chú. Không thêm câu trả lời, hình minh họa hoặc hộp thứ hai theo NT11.

Điểm cần cải thiện nằm ở các trang dẫn tới câu hỏi này. Khi sinh viên đã thấy cả khả năng lan cập nhật và giới hạn biểu diễn, câu hỏi trung tâm sẽ có sức nặng hơn.

## 4. Kiểm tra trình tự NT-RL-14

### 4.1. Trình tự riêng của mạch mở đầu

**Điểm trừ — Mạch dẫn dắt, `L07-1-05`–`L07-1-09`.**

Thứ tự hiện tại là:

> Giới hạn bảng → ví dụ xe đua → định nghĩa dự đoán → câu hỏi → ứng dụng.

`L07-1-05` được gắn vai trò bài toán, nhưng nội dung thực chất mới nêu nhu cầu thay bảng. Đầu vào, đầu ra của bài toán dự đoán xuất hiện sau ví dụ. Bài toán điều khiển chưa được đặt rõ.

Như vậy, thứ tự có thể qua kiểm tra bằng thuộc tính trang mà vẫn khiến sinh viên gặp ví dụ trước khi biết mình cần giải bài toán gì.

**Đề xuất thứ tự dựng lại, giữ nguyên số trang**

1. `L07-1-01`–`L07-1-04` giữ khung mở đầu.
2. `L07-1-05` cho thấy giới hạn của bảng.
3. `L07-1-07` đặt hai bài toán và đầu ra tương ứng.
4. `L07-1-06` minh họa trên xe đua và hai lượt quen thuộc.
5. `L07-1-08` kiểm tra trực giác về lan cập nhật.
6. `L07-1-09` nối hai bài toán với ứng dụng có nguồn.
7. `L07-1-10` đặt câu hỏi trung tâm.

Các mã trên là mã hiện tại để tác giả đối chiếu. Khi dựng, có thể đánh lại mã theo thứ tự mới.

Câu hỏi ở `L07-1-08` kiểm tra một quan sát trên ví dụ. Tính chất tổng quát của lan cập nhật vẫn được phát biểu ở `L07-2-03`, sau ứng dụng.

### 4.2. Bài toán dự đoán — Monte Carlo gradient và TD(0) bán gradient

Dưới đây là kiểm tra theo mười bước của học phần, dựa trên ánh xạ `storyboard-chung.md`, §1.5, và đối chiếu với `ghi-chu.md`.

1. **Bài toán — `L07-1-05`, `L07-1-07`.** Có nhu cầu và định nghĩa dự đoán. Trừ điểm **Mạch dẫn dắt** vì định nghĩa đặt sau ví dụ. Sửa theo thứ tự đề xuất ở trên.

2. **Ví dụ — `L07-1-06`.** Đúng xe đua, chính sách chọn đều, hệ số chiết khấu và đặc trưng mức nóng. Trừ điểm **Mạch dẫn dắt; Liên kết ví dụ–toán** vì hai lượt và mốc dự đoán ban đầu \(w=0\) chưa hiện trên mặt trang. Có thể hiện mốc \(0,0\) trong hình trước khi hiện hai giá trị thật.

3. **Ứng dụng — `L07-1-09`.** Đúng vị trí trước mạch tính chất. Nên làm rõ ứng dụng dự đoán và nguồn ngay trong hình.

4. **Tính chất — `L07-2-01`–`L07-2-07`.** Đúng kế hoạch. Có hàm tuyến tính, lan cập nhật, phân bố ghé \(\mu\), sai số giá trị và cực tiểu. Cần giữ rõ quan hệ giữa việc không khớp được ở `L07-1-06` với nhu cầu cân sai số ở `L07-2-04`.

5. **Ý tưởng và một cập nhật — `L07-2-08`.** Đúng. Với lượt đầu, lợi tức \(7/4\), bước học \(1/4\), mức nóng bằng 1 và hệ số ban đầu bằng 0 cho cập nhật \(7/16\). Đây chính là con số ở `L07-1-08`. Nên nhắc lại hình hai nhánh để sinh viên nhận ra nguồn gốc con số đã dùng.

6. **Thuật toán và chạy tay — `L07-2-09`–`L07-2-10`.** Đúng thứ tự dự kiến. Có thủ tục con tính lợi tức và cập nhật gradient, ngay sau là bảng chạy tay hiện dần trên hai lượt.

7. **Cài đặt — `L07-2-11`.** Đúng vị trí. Cần giữ trọng tâm ở cách lưu lượt, tính lợi tức và thứ tự cập nhật, không đưa mã thực thi lên trang.

8. **Đánh giá — `L07-2-12`–`L07-2-14`.** Đúng hướng. Phải phân biệt cực tiểu của sai số giá trị với giá trị thật từng trạng thái. Giữ đủ điều kiện hội tụ, độ chệch của mục tiêu, phương sai và chi phí. Hai lượt với bước học hằng kết thúc ở \(w=-5\) không phải bằng chứng hội tụ về cực tiểu.

9. **Cải tiến — `L07-3-01`–`L07-3-10`.** Đúng vòng rút gọn. Giới hạn định lượng là Monte Carlo phải chờ bốn bước ở lượt đầu. TD(0) cập nhật ngay sau chuyển đầu, cho \(w=1/2\). Có giải thích bán gradient, dòng thay đổi, chạy tay so sánh và đánh giá điểm cố định.

10. **Câu hỏi và bài tập — `L07-2-15`–`L07-2-16`, `L07-3-11`–`L07-3-12`.** Đúng bố trí cuối từng mạch. Các bài 07.2 và 07.4 phù hợp với nội dung sai số giá trị và điểm cố định.

**Kết luận cho nhánh dự đoán:** Vòng đầy đủ và vòng rút gọn được thiết kế đúng trong bản đồ chung. Chỗ lệch rõ nhất nằm ở ba bước đầu thuộc mạch mở đầu.

### 4.3. Bài toán điều khiển — Sarsa và Q-learning bán gradient

1. **Bài toán — `L07-1-04`, `L07-1-07`, `L07-4-01`.** Trừ điểm **Mạch dẫn dắt; Ý đồ của mạch**. Mạch mở đầu chỉ gọi tên điều khiển. Cần nêu sơ bộ đầu ra \(\hat q(s,a,w)\) và mục đích chọn hành động. `L07-4-01` vẫn là nơi đặt định nghĩa đầy đủ.

2. **Ví dụ — `L07-4-02`.** Đúng kế hoạch sử dụng lại xe đua. Đặc trưng mức nóng được đặt vào khối tương ứng với hành động. Cần làm rõ đây là sự mở rộng của cùng cách biểu diễn, từ một hệ số dự đoán sang một hệ số cho mỗi hành động.

3. **Ứng dụng — `L07-4-03`.** Có vị trí riêng và đúng thứ tự trước tính chất. Mặt trang mạch này chưa được cung cấp nên chưa xác nhận được nội dung nguồn cụ thể và mức độ trùng với `L07-1-09`.

4. **Tính chất — `L07-4-04`.** Đúng. Trên xe đua, đặc trưng mức nóng dương khiến thứ tự giá trị hai hành động giống nhau ở Mát và Nóng. Đây là lý do lớp chính sách tham lam bị giới hạn.

5. **Ý tưởng và một cập nhật — `L07-4-05`.** Đúng. Mục tiêu đầu bằng 2 cho \(w=(0;1/2)\). Hình nên làm sáng riêng khối của hành động nhanh để cho thấy vì sao hệ số còn lại giữ nguyên.

6. **Thuật toán và chạy tay — `L07-4-06`–`L07-4-07`.** Đúng thứ tự dự kiến. Giữ hai thủ tục chọn hành động và tính mục tiêu Sarsa, sau đó chạy tay trên chính hai lượt đã dùng cho dự đoán.

7. **Cài đặt — `L07-4-08`.** Đúng vị trí. Điểm cần nhấn mạnh là hành động kế tiếp đã chọn để tính mục tiêu cũng là hành động sẽ được thực hiện.

8. **Đánh giá — `L07-4-09`.** Có điểm dừng nhất quán, bảo đảm và chi phí. Bản đồ chưa ghi rõ phần chệch–phương sai. Cần kiểm khi dựng, đặc biệt khả năng mục tiêu bị chệch do dùng ước lượng hiện tại và nhiễu do lấy mẫu hành động kế tiếp. Không đồng nhất điểm dừng nhất quán với bảo đảm hội tụ khi chính sách thay đổi.

9. **Cải tiến — `L07-5-01`–`L07-5-08`.** Đúng vòng rút gọn. Mục tiêu cực đại \(21/8\) khác mục tiêu Sarsa \(5/2\) ngay tại cùng một chuyển. Đây là so sánh trực quan hơn việc chỉ đưa hai vector điểm dừng. Cần phân biệt phản ví dụ TD khác chính sách với kết luận về Q-learning, như phân tích ở mục 5 dưới đây.

10. **Câu hỏi và bài tập — `L07-4-10`–`L07-4-11`, `L07-5-09`–`L07-5-11`.** Đúng bố trí dự kiến. Bài 07.8 kết thúc mạch Sarsa. Bài tổng hợp 07.6 nằm cuối mạch nội dung cuối với đề và trang “Lời giải:” riêng.

**Kết luận cho nhánh điều khiển:** Trình tự ở mạch 4–5 hợp lý theo kế hoạch. Mạch mở đầu cần đặt rõ bài toán để sinh viên hiểu vì sao nửa sau bài học chuyển sang giá trị hành động.

### 4.4. Phạm vi xác nhận

Tệp `storyboard-chung.md` được cung cấp kết thúc ngay tại tiêu đề mục 3 “Mục từng trang”. Chưa có mặt trang chi tiết của mạch 2–6, các tệp SVG thực tế và tệp `exercises.md`.

Vì vậy, phần kiểm tra trên xác nhận **trình tự và nội dung dự kiến**, chưa xác nhận được đầy đủ listing, số dòng mã giả, fragment, mật độ chữ thực tế, dòng khóa tiêu đề các mạch sau và sự khớp nguyên văn của bài tập 07.8. Tôi không trừ điểm mạch 1 cho những nội dung chưa có đủ dữ liệu kiểm tra.

## 5. Kiểm tra các điểm toán học và ranh giới với Bài 05–06

### 5.1. Quan hệ tổng quát–riêng

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-1-07`, phần “Cụm khái niệm”.**

Cần sửa quan niệm bảng tra là phi ví dụ. Hai câu sau nên được giữ rõ ở `L07-2-02`, đúng như bản đồ chung đã dự kiến.

- Dạng bảng là **trường hợp riêng** của xấp xỉ tuyến tính với đặc trưng chỉ thị của từng trạng thái.
- Gộp trạng thái là **trường hợp riêng** của xấp xỉ tuyến tính với đặc trưng chỉ thị của từng nhóm.

Một hình ba hàng trên cùng xe đua có thể cho thấy ngay sự khác nhau:

- Đặc trưng mức nóng cho hai dự đoán \(w,2w\).
- Đặc trưng chỉ thị cho hai dự đoán \(w_1,w_2\).
- Gộp hai trạng thái cho hai dự đoán \(w,w\).

Với khái niệm hàm tuyến tính theo tham số, phi ví dụ phù hợp là hàm \(\max(0,wx(s))\) trong Ví dụ 07.3 của ghi chú. Giữ nguyên đặc trưng và chỉ thay tính tuyến tính theo tham số.

### 5.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Điểm trừ — Mạch dẫn dắt, `L07-1-05`–`L07-1-09`.**

Khung hiện tại có ví dụ trước định nghĩa, phi ví dụ chỉ tồn tại trong phần mô tả cho người viết và tính chất chưa được phân biệt rõ với nhận xét từ ví dụ.

Sau khi đổi thứ tự, có thể tổ chức cụm khái niệm dự đoán như sau.

- `L07-1-07` đặt bài toán và giả thiết.
- `L07-1-06` hiện ví dụ xe đua.
- `L07-1-06` hiện thêm lớp phi ví dụ cho phép đọc mô hình.
- `L07-1-08` cho thấy hệ quả của việc dùng chung tham số trên ví dụ.
- `L07-1-09` nối sang ứng dụng.

Tính chất tổng quát cùng chứng minh vẫn thuộc mạch 2.

### 5.3. Monte Carlo gradient và TD(0) bán gradient

**Các vị trí cần giữ chính xác — `L07-2-12`, `L07-3-03`, `L07-3-06`–`L07-3-10`.**

Đối chiếu với ghi chú và kiểm lại các số trên xe đua cho kết quả:

\[
w_{\mathrm{MC}}=-\frac{96}{119},
\qquad
w_{\mathrm{TD}}=-\frac{36}{35}.
\]

Với \(\mu=(3/4;1/4)\), tỉ số sai số giá trị đúng bằng

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}\approx1{,}0133.
\]

Cần giữ bốn phân biệt quan trọng.

- Monte Carlo gradient tuyến tính hội tụ về cực tiểu của sai số giá trị dưới các giả thiết của Định lý 07.12. Mục tiêu không chệch không đồng nghĩa hàm xấp xỉ khớp giá trị thật.
- Hướng TD bán gradient không phải gradient của \(\overline{\mathrm{VE}}\).
- TD(0) bán gradient tuyến tính hội tụ về nghiệm \(\mathbf Aw=\mathbf c\) dưới các giả thiết của Định lý 07.19, trong đó dữ liệu do chính sách đang đánh giá sinh ra, \(\mu\) là phân bố ghé của chính sách đó, đặc trưng đủ hạng trên các trạng thái có trọng số dương và bước học thỏa Robbins–Monro.
- Cận (9.14) được ghi chú phát biểu cho nhiệm vụ tiếp diễn, với \(\mu\) là phân bố dừng. Xe đua là bài toán theo lượt nên \(76/75\) là tỉ số tính trực tiếp trên ví dụ. Cần tránh nhầm “nhiệm vụ tiếp diễn” với “không gian trạng thái liên tục”.

Đây là những yêu cầu kiểm khi dựng các mạch sau, chưa có căn cứ để trừ điểm mạch mở đầu về các định lý này.

### 5.4. Q-learning và phản ví dụ phân kỳ

**Vị trí cần làm rõ — `L07-5-04`–`L07-5-08`.**

Có một phân biệt rất dễ bị mất khi dựng từ bản đồ chung.

Theo Mệnh đề 07.28 trong `ghi-chu.md`, phản ví dụ hai trạng thái với hệ số nhân \(9/8\) là **TD(0) bán gradient trong bài toán dự đoán khác chính sách**.

Nó minh họa cơ chế phân kỳ do vừa dùng chung tham số, vừa bootstrap, vừa học khác chính sách. Nó không trực tiếp là một lượt chạy Q-learning bán gradient.

Đề xuất ghi rõ ở `L07-5-05` đây là phản ví dụ TD khác chính sách. Tại `L07-5-04`, nêu riêng kết luận Q-learning bán gradient không có bảo đảm hội tụ tổng quát, kèm nguồn đã có trong ghi chú, Sutton và Barto (2018), trang 263.

Khi trình bày bộ ba bất ổn ở `L07-5-07`–`L07-5-08`, cần giữ cách diễn đạt “có thể phân kỳ”. Chính xe đua cho một trường hợp có đủ ba yếu tố mà vẫn có điểm dừng nhất quán.

## 6. Phương án trực quan xuyên suốt mạch

Tôi đề xuất dùng một hình nhất quán qua bốn trang, để sinh viên thấy được quan hệ giữa bài toán, biểu diễn và cách học.

### `L07-1-05` — Một cập nhật trong bảng

Hai ô độc lập được đặt cạnh nhau. Cập nhật ô thứ nhất. Ô thứ hai giữ nguyên giá trị khởi tạo.

Sinh viên thấy được giới hạn của cách lưu bảng.

### `L07-1-06` — Một hệ số nối hai trạng thái

Một nút \(w\) ở giữa, hai nhánh nhân một và nhân hai đi tới Mát và Nóng. Bên cạnh mỗi đầu ra đặt giá trị thật tương ứng.

Sinh viên thấy được cả sự chia sẻ lẫn ràng buộc biểu diễn.

### `L07-1-08` — Một cập nhật lan sang Nóng

Dùng lại hai nhánh trên. Hiện lần lượt mức tăng \(7/16\) ở hệ số, \(7/16\) ở Mát và \(7/8\) ở Nóng.

Sinh viên thấy được phép tính bằng chuyển động của cùng một lượng qua hai nhánh.

### `L07-2-08` — Nguồn gốc của cập nhật

Dùng lại hình, bổ sung phía trước nút \(w\) ba dữ kiện của Monte Carlo gradient:

\[
0+\frac14\left(\frac74-0\right)\cdot1
=\frac7{16}.
\]

Tới đây, sinh viên nhận ra câu hỏi ở mạch mở đầu chính là kết quả của lần cập nhật đầu tiên trong thuật toán sắp chạy.

Đây là cải tiến có giá trị nhất về **Liên kết ví dụ–toán** và **Từ lý thuyết đến thuật toán**, vì không tốn thêm trang, không cần ví dụ mới và không đòi sinh viên học trước công thức gradient.

## 7. Kiểm tra các luật trình bày

- **Bìa và vấn đề trung tâm — `L07-1-01`, `L07-1-10`.** Đạt. Giữ nguyên bố cục.
- **Mục tiêu và nội dung — `L07-1-03`, `L07-1-04`.** Đạt về số mục. Cần làm rõ mục tiêu điều khiển như đã nêu.
- **Tên và ký hiệu — `L07-1-02`, `L07-1-05`–`L07-1-09`.** Trừ điểm **Liên kết ví dụ–toán** vì \(p,d,\mathrm N\), thứ tự vector và tích vô hướng chưa được giải thích đầy đủ ở lần đầu. DQN đã được viết đủ tên, DRAM còn thiếu giải thích.
- **Câu đủ nghĩa — `L07-1-06`–`L07-1-08`.** Trừ điểm **Hiểu trực quan thuật toán** đối với “Nóng luôn gấp đôi Mát”, “Xe đua: \(d=1\)” và phần giải thích phương án sai quá vắn tắt. Các câu thay thế đã nêu ở mục 3.
- **Số ký hiệu nội dòng — `L07-1-07`, `L07-1-08`.** Trừ điểm **Trực quan hóa** vì bản hiện tại vượt trần bốn công thức nội dòng khi đếm toàn bộ nội dung kể cả đáp án hiện dần. Nên chuyển những biểu thức thực sự cần so sánh sang hình hoặc dòng công thức hiển thị có ý nghĩa, đồng thời bỏ các ký hiệu chưa cần dùng.
- **Hình và mật độ — `L07-1-04`, `L07-1-09`.** Cần đo lại sau khi dựng. Bản storyboard chung cho biết số đếm hiện tại chưa cộng đầy đủ nhãn hình. Đặc biệt cần kiểm chữ trong bảng năm ứng dụng. Chưa trừ điểm cho kết quả lint chưa có.
- **Câu hỏi — `L07-1-08`.** Đạt yêu cầu có câu hỏi nhanh và lời giải hiện dần. Câu hỏi trung tâm riêng ở `L07-1-10` đúng ngoại lệ NT11.
- **Mã nội bộ và huy hiệu số.** Chưa thấy mã trang được đưa lên mặt trang. Giữ mã và thuộc tính điều hướng trong phần triển khai.

## 8. Câu hỏi cho tác giả

Không có điểm nào trong mạch mở đầu bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi không tính điểm trừ cho việc trang bìa thiếu luận điểm, trang vấn đề trung tâm thiếu câu trả lời, mạch mở đầu không có listing thuật toán mới hoặc không có trang bài tập riêng. Những nội dung này phù hợp với vai trò của mạch.

## 9. Bảng điểm

Điểm dưới đây chấm storyboard hiện tại của mạch 1. Phần kiểm tra các mạch sau được dùng để đánh giá khả năng dẫn vào bài học, không thay cho việc chấm mặt trang của từng mạch đó.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 7,5 | Mốc 7–8. Thấy nhu cầu thay bảng nhưng chưa tự kể đầy đủ bài toán điều khiển và giới hạn với trạng thái liên tục. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. Hiểu cơ chế dùng chung tham số, còn cần người giảng nối cập nhật dạng bảng với cập nhật hệ số. |
| Mạch dẫn dắt | 7 | Mốc 7. Ví dụ đi trước đặc tả dự đoán, điều khiển chưa được đặt rõ trong mở đầu và phi ví dụ còn thiếu. |
| Trực quan hóa | 8 | Mốc 8. Hình bảng tra và xe đua mang ý chính, nhưng quá trình lan cập nhật và sự bất khả khớp còn phải suy từ chữ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Phép tính ở Nóng rõ, còn thiếu thứ tự giá trị thật, nguồn của mức tăng và ý nghĩa một số ký hiệu. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Có trực giác và lập luận bất khả khớp, nhưng dấu của hai giá trị thật chưa được khai thác và phi ví dụ đang bị nhầm với trường hợp riêng. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Đã thấy lý do dùng chung tham số, còn thiếu cầu nối từ giới hạn biểu diễn tới mục tiêu sai số và từ giá trị trạng thái tới chọn hành động. |
