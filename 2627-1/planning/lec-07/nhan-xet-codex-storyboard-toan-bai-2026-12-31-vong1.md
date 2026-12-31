# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `dd21883` cộng thay đổi chưa commit; 69 trang (L07-2-16, L07-3-12, L07-4-11, L07-5-10, L07-5-11, L07-1-10, L07-6-04, L07-1-03, L07-1-06, L07-1-08, L07-2-01, L07-2-03, L07-4-02, L07-4-04, L07-2-04, L07-2-07, L07-2-08, L07-2-11, L07-3-02, L07-3-05, L07-4-05, L07-4-08, L07-5-01, L07-5-03, L07-2-12, L07-2-15, L07-3-06, L07-4-09, L07-5-04, L07-5-05, L07-2-05, L07-2-06, L07-2-10, L07-4-07, L07-3-11, L07-3-10, L07-5-08, L07-5-09, L07-3-08, L07-1-05, L07-1-07, L07-4-01, L07-1-09, L07-4-03, L07-3-01, L07-3-03, L07-2-09, L07-3-04, L07-4-06, L07-5-02, L07-2-14, L07-4-10, L07-2-02, L07-2-13, L07-3-09, L07-5-06, L07-3-07, L07-5-07, L07-1-02, L04-4-01, L04-4-03, L07-6-01, L07-1-01, L07-1-04, L07-2-00, L07-3-00, L07-4-00, L07-5-00, L07-6-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 07, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
# Nhận xét storyboard Bài 07 — Xấp xỉ hàm

## Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến trong `storyboard-cac-mach.md`. Tôi chưa dùng ghi chú bài giảng để bổ sung những điều sinh viên không nhìn thấy.*

### 1. Ý đồ của cả bài

Ở hai bài trước, mỗi trạng thái hoặc mỗi cặp trạng thái–hành động có một ô riêng để lưu giá trị. Khi số trạng thái quá lớn, rất nhiều ô không được ghé, nên bài này học một hàm có ít tham số dùng chung để một lần cập nhật có thể giúp dự đoán ở nhiều trạng thái.

Bài đi từ việc tìm hàm dự đoán tốt nhất cho một chính sách cho trước, sang học cách chọn hành động, rồi giải thích vì sao việc dùng chung tham số có thể khiến thuật toán mất bảo đảm hội tụ.

Tuy nhiên, nếu mới đọc hết mạch mở đầu, tôi chưa kể được đầy đủ ý thứ hai. Đầu ra cụ thể của bài toán điều khiển **không rút ra được từ trang chiếu** `L07-1-04`–`L07-1-10`. Tôi phải đợi đến `L07-4-01`.

### 2. Các phương pháp và thuật toán

#### 2.1. Bảng tra và hàm giá trị tuyến tính

`L07-1-02`–`L07-1-08`, `L07-2-01`–`L07-2-03`.

**Ý tưởng.** Dùng một số đặc điểm của trạng thái và học các hệ số dùng chung để tính giá trị.

Tôi hiểu cách làm như sau.

1. Chọn trước cách mô tả mỗi trạng thái.
2. Gán cho mỗi thành phần của mô tả một hệ số cần học.
3. Nhân từng đặc trưng với hệ số tương ứng rồi cộng lại để dự đoán giá trị.
4. Khi có thêm dữ liệu, sửa các hệ số. Những trạng thái có liên hệ qua đặc trưng cũng có thể đổi giá trị.

Trên xe đua, mức nóng của Nóng gấp đôi Mát. Vì thế, khi cập nhật ở Mát làm giá trị tăng, giá trị ở Nóng tăng gấp đôi lượng đó. Bảng tra không có hiệu ứng này.

Đổi lại, hàm chỉ có một tham số không thể đồng thời dự đoán đúng hai giá trị thật của xe đua. Tôi cần một cách quyết định sai ở đâu thì đáng ngại hơn.

Tôi cũng thấy bảng tra và gộp trạng thái là các trường hợp riêng của cách chọn đặc trưng. Tuy nhiên, cách xây dựng đặc trưng chỉ thị của **một nhóm trạng thái bất kỳ** chưa thật rõ từ `L07-2-02`.

#### 2.2. Monte Carlo gradient

`L07-2-04`–`L07-2-16`.

**Ý tưởng.** Dùng lợi tức quan sát được thay cho giá trị thật chưa biết, rồi sửa tham số theo hướng làm giảm sai số dự đoán.

Cách chạy bằng lời:

1. Khởi tạo các tham số bằng không.
2. Chạy một lượt theo chính sách cần đánh giá.
3. Khi lượt kết thúc, đi ngược từ cuối lượt để tính lợi tức tại từng thời điểm.
4. Quay về đầu lượt, lần lượt so sánh lợi tức với dự đoán hiện tại.
5. Dùng độ lệch vừa tính, bước học và đặc trưng của trạng thái đang xét để sửa tham số.
6. Tiếp tục với những lần ghé còn lại, rồi sang lượt mới. Lượt bị cắt thì bỏ.

Khác Monte Carlo dạng bảng ở chỗ mỗi lần ghé sửa hệ số chung. Vì lợi tức là mục tiêu không chệch, các cập nhật trung bình đi về phía giảm sai số giá trị. Với các điều kiện hội tụ đã nêu, thuật toán tìm được đáy của đường cong sai số mà cách chọn đặc trưng cho phép.

Tôi còn ba chỗ chưa tự giải thích được.

- Vì sao thuật toán không cần biết trước phân bố ghé mà vẫn tối ưu đúng sai số có trọng số **không rút ra được từ trang chiếu** `L07-2-04`, `L07-2-08`, `L07-2-09`.
- Trước khi xem bảng chạy tay, nguồn gốc của lợi tức đầu tiên dùng ở trang ý tưởng **không rút ra được từ trang chiếu** `L07-2-08`.
- Vì sao chứng minh giữ nguyên tham số trong cả lượt, trong khi thuật toán sửa nó sau từng lần ghé, **không rút ra được từ trang chiếu** `L07-2-09`, `L07-2-13`.

#### 2.3. TD(0) bán gradient

`L07-3-01`–`L07-3-12`.

**Ý tưởng.** Sau mỗi chuyển, dùng phần thưởng vừa nhận và dự đoán ở trạng thái kế tiếp để sửa dự đoán hiện tại.

Cách chạy bằng lời:

1. Khởi tạo tham số và bắt đầu một lượt.
2. Chọn hành động theo chính sách đang đánh giá.
3. Quan sát phần thưởng và trạng thái kế tiếp.
4. Nếu đã kết thúc thì dùng phần thưởng làm mục tiêu. Nếu còn tiếp tục thì cộng thêm giá trị dự đoán ở trạng thái kế tiếp sau chiết khấu.
5. Tạm coi mục tiêu vừa tính là một số cố định. Lấy nó trừ dự đoán hiện tại rồi sửa tham số theo đặc trưng của trạng thái hiện tại.
6. Sang trạng thái kế tiếp và lặp lại.

Cải tiến rõ nhất là có thể học ngay sau một chuyển. Ở lượt đầu của xe đua, Monte Carlo phải chờ bốn chuyển.

Tôi hiểu rằng mục tiêu TD cũng phụ thuộc vào tham số đang học. Bán gradient bỏ qua phần đạo hàm qua mục tiêu. Vì vậy điểm dừng của TD được tìm bằng cách xem lúc nào cập nhật trung bình triệt tiêu, và có thể khác đáy sai số của Monte Carlo.

Tôi chưa giải thích được đầy đủ ba điều.

- Vì sao hai cách đi đến điểm dừng lại cho đúng hai điểm khác nhau trên hình phép chiếu **không rút ra được từ trang chiếu** `L07-3-06`, `L07-3-07`.
- Vì sao đúng phân bố ghé của chính sách đang đánh giá lại quyết định tính ổn định **không rút ra được từ trang chiếu** `L07-3-08`, `L07-3-09` nếu chưa biết chứng minh ma trận.
- Cả hai thuật toán kết thúc hai lượt ở cùng một số, nhưng về lâu dài lại tới hai số khác nhau. Lý do của sự trùng nhau trong bảng TD **không rút ra được từ trang chiếu** `L07-3-05` nếu không quay lại `L07-2-10`.

**Phương pháp phụ LSTD.** Ở `L07-3-10`, tôi hiểu có thể gom dữ liệu để ước lượng hai đại lượng của hệ điểm cố định rồi giải hệ một lần. Cách mỗi chuyển đóng góp vào hai đại lượng đó có thể suy lại từ `L07-3-06`, nhưng cách ghép thành một quy trình tính theo lô chưa hiện rõ.

#### 2.4. Sarsa bán gradient

`L07-4-01`–`L07-4-11`.

**Ý tưởng.** Học giá trị của từng hành động tại một trạng thái bằng chính hành động mà chính sách đang thăm dò sẽ thực hiện tiếp theo.

Cách chạy bằng lời:

1. Khởi tạo các hệ số của từng hành động.
2. Quan sát trạng thái đầu và chọn hành động bằng chính sách có thăm dò.
3. Thực hiện hành động, nhận phần thưởng và quan sát trạng thái mới.
4. Nếu còn tiếp tục, chọn trước hành động tiếp theo.
5. Dùng phần thưởng và giá trị của hành động vừa chọn trước để lập mục tiêu.
6. So sánh mục tiêu với giá trị dự đoán của cặp vừa thực hiện, rồi sửa khối tham số tương ứng.
7. Thực hiện đúng hành động đã chọn trước và lặp lại.

So với TD dự đoán, tôi phải tính giá trị cho từng hành động để có thể lựa chọn. So với Sarsa dạng bảng, một cập nhật có thể ảnh hưởng tới cùng hành động ở trạng thái khác.

Trên xe đua, cách chọn đặc trưng khiến hành động được đánh giá cao hơn ở Mát cũng được đánh giá cao hơn ở Nóng. Vì vậy, ngay cả khi học rất lâu, tôi vẫn bị giới hạn bởi cách biểu diễn.

Tôi biết đọc bảng để kiểm một điểm dừng có nhất quán hay không. Tuy nhiên, cách tìm ra các cặp tham số trong bảng và lý do chính sách cố định đưa bài toán trở lại TD dự đoán **không rút ra được từ trang chiếu** `L07-4-09`.

#### 2.5. Q-learning bán gradient

`L07-5-01`–`L07-5-09`.

**Ý tưởng.** Vẫn dùng dữ liệu có thăm dò, nhưng khi lập mục tiêu thì dùng hành động có giá trị dự đoán lớn nhất ở trạng thái kế tiếp.

Cách chạy bằng lời:

1. Quan sát trạng thái và chọn hành động có thăm dò.
2. Thực hiện hành động và quan sát kết quả.
3. Nếu chưa kết thúc, tính giá trị của mọi hành động ở trạng thái mới rồi chọn giá trị lớn nhất để lập mục tiêu.
4. Tính sai số của cặp vừa thực hiện và sửa khối tham số tương ứng.
5. Đến lần thực hiện tiếp theo mới chọn hành động thực sự.

Khác Sarsa ở chỗ hành động dùng để lập mục tiêu có thể khác hành động được thực hiện. Vì thế thuật toán hướng đến chính sách tham lam dù dữ liệu vẫn có thăm dò.

Tôi thấy trên xe đua cả hai phương pháp chọn cùng chính sách sau hai lượt, nhưng tham số khác nhau. Tôi cũng biết Q-learning bán gradient không có bảo đảm hội tụ chung.

Điều còn khó kể là tại sao đang học Q-learning lại chuyển sang một ví dụ TD chỉ có hai trạng thái. Quan hệ chính xác giữa phản ví dụ đó với kết luận về Q-learning **không rút ra được từ trang chiếu** `L07-5-04`–`L07-5-06`.

#### 2.6. Bộ ba bất ổn và phản ví dụ

`L07-5-05`–`L07-5-11`.

**Ý tưởng.** Khi nhiều trạng thái dùng chung hệ số, mục tiêu lại dựa vào dự đoán hiện tại, và dữ liệu bỏ qua những chuyển cần sửa sai, một lần cập nhật có thể làm lần sau sai nhiều hơn.

Trong ví dụ hai trạng thái, mỗi lần sửa giá trị trạng thái đầu cũng làm giá trị trạng thái sau thay đổi mạnh hơn. Mục tiêu lần sau vì thế lại tăng. Nếu cứ cập nhật một chiều thì tham số có thể tăng mãi.

Khi thêm chuyển từ trạng thái thứ hai đến kết thúc, xuất hiện một cập nhật kéo tham số trở về không. Bài tập cuối cho tôi thấy điều này bằng số.

Tôi hiểu đủ ba yếu tố chỉ tạo ra **khả năng** phân kỳ. Tuy nhiên, điều kiện ban đầu để khẳng định tham số thực sự phân kỳ **không rút ra được từ trang chiếu** `L07-5-05`.

**Các phương pháp chỉ được nhắc đến.** Monte Carlo lần ghé đầu tiên ở `L07-2-16` và Monte Carlo điều khiển ở `L07-4-11` xuất hiện dưới dạng bài tập. Tôi hiểu nhiệm vụ cần vận dụng kiến thức cũ. Quy trình đầy đủ của hai biến thể này không có trên mặt trang; đây không phải thiếu sót của vòng giảng bốn thuật toán chính và cải tiến. DQN ở `L07-1-09` chỉ là tên được nhắc trong ứng dụng.

### 3. Tôi hiểu các công thức chính như thế nào?

#### 3.1. Từ một ô sang một hàm

**`L07-1-02`, `L07-2-01` — Giá trị và hướng cập nhật**

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)],
\qquad
\hat v(s,w)=w^\top x(s)=\sum_iw_ix_i(s).
\]

- Giá trị cũ là dự đoán trước khi học từ mẫu.
- Mục tiêu là số muốn kéo dự đoán về phía nó.
- Hiệu giữa hai số cho biết dự đoán đang thiếu hay thừa. Bước học quyết định sửa bao nhiêu.
- Trong hàm tuyến tính, \(x_i(s)\) mô tả trạng thái, còn \(w_i\) là hệ số phải học.
- Gradient bằng vector đặc trưng, nên biết đặc trưng cũng biết hướng sửa tham số.

Ở Nóng, đặc trưng bằng hai nên dự đoán bằng hai lần tham số.

**`L07-2-03` — Mức lan của một cập nhật**

\[
\hat v(s',w')-\hat v(s',w)
=\alpha e\,x(s)^\top x(s').
\]

Tích vô hướng cho biết hai trạng thái liên hệ với nhau qua đặc trưng đến mức nào. Với xe đua, tăng tham số \(7/16\) làm dự đoán ở Nóng tăng \(7/8\). Với đặc trưng chỉ thị, trạng thái khác không đổi.

Ký hiệu \(e\) ở lần xuất hiện đầu và vai trò của dấu tích vô hướng **không rút ra được từ trang chiếu** `L07-2-03`. Tôi chỉ hiểu rõ \(e\) khi đọc thủ tục ở `L07-2-09`.

#### 3.2. Chọn thước đo sai số

**`L07-2-04` — Phân bố ghé**

\[
\eta=h+P_\pi^\top\eta,\qquad
\mu=\frac{\eta}{\sum_s\eta(s)}.
\]

Tôi đọc được rằng một lượt trung bình ghé Mát sáu lần, Nóng hai lần. Chia cho tổng tám lần cho trọng số tương ứng \(3/4\) và \(1/4\).

Ý nghĩa riêng của \(h\), lý do phải chuyển vị ma trận và cách cộng các lượt ghé từ bước đầu với các lượt ghé do chuyển đến **không rút ra được từ trang chiếu** `L07-2-04`.

**`L07-2-05`–`L07-2-07` — Sai số giá trị và cực tiểu**

\[
\overline{\mathrm{VE}}(w)
=\sum_s\mu(s)[v_\pi(s)-\hat v(s,w)]^2.
\]

Mỗi trạng thái đóng góp bình phương độ lệch giữa giá trị thật và dự đoán. Trạng thái càng hay ghé thì đóng góp càng lớn. Khi tham số bằng không, sai số là \(7{,}60\).

\[
\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top,\quad
z_\mu=\sum_s\mu(s)v_\pi(s)x(s),\quad
w_{\rm MC}=\Sigma_\mu^{-1}z_\mu.
\]

Tôi thấy \(\Sigma_\mu\) tổng hợp các tích đặc trưng, còn \(z_\mu\) kết hợp đặc trưng với giá trị thật. Dùng hai đại lượng đó tìm được tham số \(-96/119\), ứng với sai số nhỏ nhất khoảng \(6{,}46\).

Tôi hiểu đáy parabol vẫn cao hơn không vì hàm không biểu diễn được giá trị thật. Nhưng vì sao hai tổng trên xuất hiện khi tìm đáy và vì sao thuật toán học được nghiệm này dù không biết giá trị thật **không rút ra được từ trang chiếu** `L07-2-06`–`L07-2-08`.

Sai số lớn nhất ở `L07-2-07` lấy độ lệch tuyệt đối lớn nhất trong các trạng thái. Dù Nóng chỉ xuất hiện một phần tư số bước, nó quyết định thước đo này.

#### 3.3. Học bằng Monte Carlo gradient

**`L07-2-08`–`L07-2-11` — Một cập nhật**

\[
w\leftarrow w+\alpha[G_t-\hat v(S_t,w)]x(S_t).
\]

Lợi tức thay giá trị thật. Hiệu với dự đoán cho biết sai bao nhiêu. Đặc trưng biến sai số dự đoán thành hướng thay đổi tham số. Bước học điều chỉnh độ lớn.

Ở lần đầu, lợi tức \(7/4\), dự đoán bằng không, đặc trưng bằng một, bước học \(1/4\), nên tham số mới bằng \(7/16\).

Công thức chọn bước học ở `L07-2-11` chia một hằng số cho độ lớn bình phương trung bình của đặc trưng. Lý do phải chia và nguồn gốc của \(c=7/16\) **không rút ra được từ trang chiếu** này.

**`L07-2-12`–`L07-2-14` — Hội tụ và hai loại sai số**

\[
\sum_k\alpha_k=\infty,\qquad \sum_k\alpha_k^2<\infty.
\]

Tôi hiểu điều kiện thứ nhất giúp các bước sửa có tổng độ dài đủ lớn, điều kiện thứ hai giúp hạn chế nhiễu tích lũy.

Trong công thức cập nhật theo lượt, phần trung bình quyết định hướng đi lâu dài, còn \(\xi_k\) biểu diễn nhiễu có trung bình bằng không. Hệ số \(8\) có vẻ liên quan tới độ dài trung bình của lượt, nhưng quan hệ đó **không rút ra được từ trang chiếu** `L07-2-13` một cách trực tiếp.

\[
\overline{\mathrm{VE}}(w_k)
=\overline{\mathrm{VE}}(w_{\rm MC})
+(w_k-w_{\rm MC})^\top\Sigma_\mu(w_k-w_{\rm MC}).
\]

Số hạng đầu là phần sai số do cách chọn đặc trưng. Số hạng sau đo phần sai thêm vì chưa học đúng tham số tốt nhất. Chạy thêm dữ liệu chỉ giúp giảm phần sau trong điều kiện hội tụ.

#### 3.4. Học bằng TD và tìm điểm cố định

**`L07-3-02`, `L07-3-03` — Mục tiêu và bán gradient**

\[
Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w),\qquad
\delta_t=Y_t-\hat v(S_t,w).
\]

Phần thưởng là thứ vừa quan sát. Giá trị kế tiếp là phần tương lai đang dự đoán. Hệ số chiết khấu quyết định mức đóng góp của tương lai. Sai số TD là độ lệch giữa mục tiêu đó và dự đoán hiện tại.

Tại chuyển đầu, mục tiêu bằng hai và tham số mới bằng một phần hai.

Ở chuyển tiếp theo, hướng bán gradient bằng \(1/2\), còn hướng giảm có tính cả đạo hàm qua mục tiêu bằng \(3/8\). Hình giải thích được phần chênh \(1/8\). Nhưng hàm nào đang được lấy gradient đầy đủ **không rút ra được từ trang chiếu** `L07-3-03`.

**`L07-3-06` — Hướng trung bình**

\[
\begin{aligned}
\mathbb E[\delta_t x(S_t)]&=\mathbf c-\mathbf Aw,\\
\mathbf c&=\mathbb E[R_{t+1}x(S_t)],\\
\mathbf A&=\mathbb E[x(S_t)(x(S_t)-\gamma x(S_{t+1}))^\top].
\end{aligned}
\]

Tôi hiểu \(\mathbf c\) tổng hợp phần thưởng theo đặc trưng hiện tại. Ma trận \(\mathbf A\) tổng hợp quan hệ giữa đặc trưng hiện tại với phần đặc trưng kế tiếp đã chiết khấu.

Khi hai phần cân bằng, cập nhật trung bình bằng không. Giải \(\mathbf Aw=\mathbf c\) được \(w_{\rm TD}=-36/35\).

Các số \(3/8,\ 13/8,\ 3/2,\ -9/2\) dùng trong dòng thay số đến từ đâu **không rút ra được từ trang chiếu** `L07-3-06` nếu chỉ nhìn trang đó.

**`L07-3-07` — Phép chiếu**

\[
\Phi w=\Pi T_\pi(\Phi w).
\]

Tôi thấy mọi dự đoán có thể tạo ra nằm trên một đường thẳng. Monte Carlo lấy điểm trên đường ứng với phép chiếu của nghiệm đúng. TD lấy điểm mà sau một lần biến đổi Bellman và chiếu trở lại, nó vẫn ở vị trí cũ.

Cách phép chiếu chọn điểm gần nhất theo trọng số ghé và vì sao điều đó tương đương hệ phương trình vừa học **không rút ra được từ trang chiếu** `L07-3-07`.

**`L07-3-08`, `L07-3-09` — Hội tụ và cận sai số**

\[
\overline{\mathrm{VE}}(w_{\rm TD})
\leq\frac{1}{1-\gamma}\min_w\overline{\mathrm{VE}}(w).
\]

Tôi hiểu đây là cận cho nhiệm vụ tiếp diễn. Xe đua là bài toán theo lượt, có tỉ số sai số thực tế bằng \(76/75\), tức TD sai nhiều hơn cực tiểu một lượng nhỏ.

Tôi đọc được ma trận \(B\) được dựng từ trọng số ghé và xác suất chuyển. Vai trò của việc chứng minh tổng hàng, tổng cột trong việc kéo tham số về điểm cố định **không rút ra được từ trang chiếu** `L07-3-09` nếu thiếu giải thích bằng trực giác.

#### 3.5. Từ trạng thái sang cặp trạng thái–hành động

**`L07-4-01`–`L07-4-04` — Giá trị hành động**

\[
\hat q(s,a,w)=w^\top x(s,a),\qquad
x(s,a)=e_a\otimes x(s).
\]

Mỗi hành động có một khối tham số. Khi tính giá trị của một hành động, đặc trưng trạng thái được đặt vào khối tương ứng. Vì thế mỗi hành động có thể có giá trị khác nhau ở cùng một trạng thái.

\[
\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)
=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Mức nóng luôn dương, nên thứ tự giữa hai hành động phụ thuộc vào thứ tự hai hệ số. Tôi hiểu vì sao không đạt được chính sách nhanh ở Mát và chậm ở Nóng với cách chọn đặc trưng này.

Ý nghĩa chính xác của phép \(\otimes\) và trường hợp hai hệ số bằng nhau chưa được giải thích ngay tại `L07-4-02`, `L07-4-04`.

**`L07-4-05`–`L07-4-07` — Sarsa**

\[
Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w),
\qquad
w\leftarrow w+\alpha\delta_t x(S_t,A_t).
\]

Tôi dùng giá trị của hành động đã chọn trước ở trạng thái mới để tính mục tiêu. Cặp hiện tại quyết định khối được sửa. Chuyển đầu thực hiện nhanh, nên chỉ hệ số nhanh tăng lên \(1/2\).

Tại thời điểm đọc trang ý tưởng, công thức xác định \(\delta_t\) trên cặp **không rút ra được từ trang chiếu** `L07-4-05` nếu chưa tự chuyển công thức TD trạng thái sang giá trị hành động.

**`L07-5-01`–`L07-5-03` — Q-learning**

\[
Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w).
\]

Phép cực đại chọn giá trị tốt nhất trong các hành động ở trạng thái kế tiếp. Tại chuyển thứ ba của lượt đầu, Q-learning lấy \(5/4\) còn Sarsa dùng \(1\). Vì thế hai mục tiêu lần lượt là \(21/8\) và \(5/2\).

Đây là chỗ tôi hiểu rõ nhất sự khác biệt giữa hai thuật toán điều khiển.

**`L07-4-09`, `L07-5-04` — Các điểm dừng.** Tôi biết so sánh hai thành phần của nghiệm với chính sách giả định để kiểm tính nhất quán. Cách dựng hệ phương trình cho từng phương pháp và nguyên nhân hai nghiệm khác nhau **không rút ra được từ trang chiếu**.

#### 3.6. Phân kỳ

**`L07-5-05`–`L07-5-11`**

\[
\delta=(2\gamma-1)w,\qquad
w_{\rm mới}=[1+\alpha(2\gamma-1)]w.
\]

Giá trị kế tiếp gấp đôi giá trị hiện tại. Sau khi chiết khấu và trừ dự đoán hiện tại, phần còn lại là sai số thúc đẩy cập nhật.

Khi hệ số nhân lớn hơn một, độ lớn tham số khác không tăng dần. Với số liệu của phản ví dụ, mỗi lần nhân \(9/8\), vượt mười sau hai mươi lần.

Khi thêm chuyển về kết thúc, bài giải tính được hệ số kỳ vọng \(9/16\). Tôi hiểu lúc này có lực kéo tham số trở về không.

---

## Nhận xét chung sau khi đối chiếu ghi chú

**Nên giữ cấu trúc sáu mạch và thứ tự bốn thuật toán.** Điểm mạnh nhất của storyboard là cho sinh viên quan sát bốn cách học trên cùng hai lượt xe đua, với hai lần thay mục tiêu và một lần chuyển từ trạng thái sang cặp.

Điểm yếu lớn nhất nằm ở khoảng cách giữa **chạy được thuật toán** và **giải thích được vì sao thuật toán đi tới kết quả ấy**. Khoảng cách này tăng từ mạch 2 sang mạch 3, rõ nhất ở mạch 4.

Tôi đã kiểm lại bằng số hữu tỉ cả 28 hàng cập nhật tại `L07-2-10`, `L07-3-05`, `L07-4-07`, `L07-5-03`, cùng các nghiệm tại `L07-4-09`, `L07-4-10`, `L07-5-04`. Các kết quả số khớp. Những vấn đề dưới đây chủ yếu thuộc cách dẫn dắt, phạm vi phát biểu và khả năng tự giải thích của sinh viên.

Storyboard hiện có đúng **72 trang, 6 mạch, 120 phút**. Các đề xuất dưới đây ưu tiên thay nội dung, đổi vị trí hoặc dùng lại hình trên trang hiện có.

## 1. Câu hỏi trung tâm và bản đồ mạch

### 1.1. Câu hỏi trung tâm

`storyboard-chung.md` §1.1, `L07-1-10`, `L07-6-04`.

Câu hỏi hiện tại phù hợp với ghi chú và đủ ngắn để sinh viên nhớ suốt bài:

> Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?

Tôi đề nghị giữ nguyên câu này, kể cả vị trí cuối mạch mở đầu và quy cách chỉ có một hộp câu hỏi.

**Điểm trừ — Ý đồ của mạch, `L07-1-04`, `L07-1-07`, `L07-6-04`.** Hai nhiệm vụ dự đoán và điều khiển hiện chưa được đặt ngang nhau trong phần mở đầu. Đến cuối bài, câu trả lời cũng chưa nói rõ Q-learning muốn học giá trị của chính sách nào.

Nên dùng sơ đồ `L07-1-04` để giới thiệu hai đầu ra ngay từ đầu, với hai hàng có ý nghĩa trọn vẹn:

- Dự đoán giá trị của chính sách đã cho bằng \(\hat v(s,w)\).
- Chọn hành động theo giá trị ước lượng \(\hat q(s,a,w)\).

Giữ định nghĩa chi tiết của điều khiển ở `L07-4-01`. Như vậy sinh viên có bản đồ của cả chuyến đi mà chưa phải học trước đặc trưng cặp.

### 1.2. Câu hỏi dẫn dắt và đầu ra từng mạch

Các câu hỏi sau là **câu hỏi tổ chức câu chuyện trong storyboard**. Chúng không cần trở thành câu dẫn trên trang tiêu đề mạch.

#### Mạch 1 — Mở đầu

`L07-1-01`–`L07-1-10`.

- **Câu hỏi dẫn dắt:** Vì sao cần thay bảng tra, và việc dùng chung tham số đánh đổi điều gì?
- **Đầu ra cần có:** Biết hai bài toán, dữ liệu chung, khả năng khái quát hóa và giới hạn biểu diễn.
- **Câu hỏi nhanh:** `L07-1-08` kiểm rất đúng trực giác lan cập nhật.

**Điểm trừ — Ý đồ của mạch, `L07-1-05`–`L07-1-07`.** Hình biểu diễn được việc cập nhật một ô, nhưng chưa nói đủ về trạng thái liên tục, ô chưa ghé và giới hạn của bảng cặp. Hai lượt của Bài 05 chưa xuất hiện trong mở đầu.

**Sửa.** Tại `L07-1-05`, thay câu mô tả bảng đã có trong hình bằng:

> Bảng lớn cần nhiều bộ nhớ. Trạng thái liên tục không thể liệt kê hết. Ô chưa ghé giữ giá trị ban đầu.

Trong hình, đặt nhãn ngắn “mỗi trạng thái hoặc cặp” bên khối bảng. Sửa bảng Lunar Lander để phân biệt 2.000 lượt huấn luyện với 1.958 lượt kết thúc thật dùng để đếm ô, đúng Ví dụ 07.1.

Tại `L07-1-06`, dùng hai dải đường đi ngắn của Bài 05 dưới hình xe đua, cùng hành động và thưởng. Chuyển bảng dãy hiện có ở `L07-2-10` thành hình dùng lại. Không mở thêm ví dụ.

#### Mạch 2 — Hàm tuyến tính và Monte Carlo gradient

`L07-2-00`–`L07-2-16`.

- **Câu hỏi dẫn dắt:** Khi không khớp được mọi trạng thái, chọn tham số tốt nhất thế nào và học nó từ dữ liệu ra sao?
- **Đầu ra:** Hiểu thước đo sai số có trọng số, cực tiểu, cập nhật Monte Carlo gradient, điều kiện hội tụ và phần sai số không thể loại bỏ.
- **Câu hỏi nhanh:** `L07-2-15` phân biệt giá trị thật với cực tiểu trong lớp hàm. Đây là một câu hỏi tốt.

**Điểm trừ — Mạch dẫn dắt, `L07-1-06` → `L07-2-01`–`L07-2-04`.** Mâu thuẫn “không có tham số nào khớp cả hai trạng thái” chỉ được tiếp nhận thực sự khi đến trang phân bố ghé. Ba trang trước đó dễ bị đọc như một đoạn đại số tuyến tính tương đối độc lập.

**Sửa.** Tại `L07-2-01`, thay câu mở đầu lặp lại số chiều bằng:

> Một tham số không khớp cả hai giá trị. Cách chọn đặc trưng quyết định những dự đoán có thể đạt được.

Sau đó `L07-2-02` trả lời bằng ba cách chọn, `L07-2-03` giải thích sự lan truyền, `L07-2-04` mới chuyển sang chọn thước đo. Chuỗi này có lý do rõ cho từng trang.

#### Mạch 3 — TD(0) bán gradient

`L07-3-00`–`L07-3-12`.

- **Câu hỏi dẫn dắt:** Có thể học ngay sau mỗi chuyển không? Nếu được thì phải đánh đổi điều gì?
- **Đầu ra:** Hiểu thời điểm cập nhật, bán gradient, nghiệm TD, điều kiện hội tụ và sai số so với Monte Carlo.
- **Câu hỏi nhanh:** `L07-3-11` đối xứng với `L07-2-15`, hữu ích cho việc phân biệt hai nghiệm.

Liên kết `L07-2-14` → `L07-3-01` là liên kết tốt nhất của bài. Con số bốn chuyển trên chính lượt xe đua thuyết phục hơn một nhận xét chung về tốc độ.

**Điểm trừ — Mạch dẫn dắt, `L07-3-05` → `L07-3-06`.** Bảng vừa cho thấy hai phương pháp kết thúc ở cùng một số. Trang sau lập tức chuyển sang kỳ vọng và hệ tuyến tính. Sinh viên chưa được báo rằng câu hỏi đang đổi từ kết quả của hai lượt sang hành vi lâu dài.

**Sửa.** Thay câu kết `L07-3-05` bằng:

> Cùng kết thúc ở \(-5\) vì bước cuối ghi đè dự đoán ở Nóng. Hai lượt chưa xác định điểm hội tụ.

Mở `L07-3-06` bằng:

> Để tìm điểm dừng, xét hướng cập nhật trung bình trên nhiều lượt.

#### Mạch 4 — Sarsa bán gradient

`L07-4-00`–`L07-4-11`.

- **Câu hỏi dẫn dắt:** Khi không biết động lực môi trường, học giá trị nào để lựa chọn hành động?
- **Đầu ra:** Xây dựng đặc trưng cặp, hiểu giới hạn chính sách biểu diễn được, chạy Sarsa và kiểm tính nhất quán của điểm dừng.
- **Câu hỏi nhanh:** `L07-4-10` yêu cầu áp dụng điều kiện nhất quán lên một nghiệm chưa cho trước đó. Nên giữ.

Liên kết từ TD dự đoán sang Sarsa ở `L07-4-01` hợp lý. Hình bảng hai hàng, hai cột tại `L07-4-02` đặc biệt phù hợp với ví dụ chung.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-4-07`–`L07-4-10`.** Mạch thiếu đoạn nối quan trọng giữa việc học giá trị cặp với kết quả về điểm cố định TD đã học ở mạch 3. Bảng nghiệm hiện đứng gần như độc lập với thuật toán.

**Sửa.** Dùng lại phương trình \(\mathbf Aw=\mathbf c\) với chú thích “trạng thái bây giờ là cặp”. Nêu rõ khi giữ cố định chính sách hành vi, Sarsa là TD trên chuỗi các cặp. Đó là lý do có thể dùng lại kết quả trước.

#### Mạch 5 — Q-learning bán gradient và bộ ba bất ổn

`L07-5-00`–`L07-5-11`.

- **Câu hỏi dẫn dắt:** Có thể học theo mục tiêu tham lam từ hành động thăm dò không? Khi đó còn bảo đảm nào?
- **Đầu ra:** Phân biệt mục tiêu hành động thực hiện với mục tiêu cực đại, nhận diện bộ ba bất ổn và giải thích một cơ chế phân kỳ.
- **Câu hỏi nhanh:** `L07-5-09` kiểm đúng hiểu nhầm “đủ ba yếu tố thì chắc chắn phân kỳ”.

**Điểm trừ — Mạch dẫn dắt, `L07-4-09` → `L07-5-01`.** Câu “Sarsa dừng ở giá trị của chính sách thăm dò” mạnh hơn bảo đảm vừa nêu. Nó cũng khiến người học tưởng hai phương pháp khác nhau vì có một phương pháp đã hội tụ hoàn toàn.

**Sửa.** Dùng câu:

> Mục tiêu Sarsa tính cả hành động thăm dò. Mục tiêu cực đại dùng hành động tốt nhất đang ước lượng.

Giữ phép tính hai mục tiêu trên cùng chuyển tại `L07-5-01`. Đây đã là minh chứng có số cho nhu cầu cải tiến.

**Điểm trừ — Mạch dẫn dắt, `L07-5-04` → `L07-5-05`.** Đột ngột quay từ điều khiển về dự đoán, đồng thời đổi môi trường và hệ số chiết khấu. Đây là chỗ chuyển có nguy cơ gây hiểu sai lớn nhất của cả bài.

**Sửa.** Đổi tiêu đề `L07-5-05` thành:

> Phản ví dụ phân kỳ của TD(0) khi học khác chính sách

Dòng nối:

> Phản ví dụ dự đoán sau cô lập cơ chế bất ổn cũng có trong Q-learning.

Giữ hình hai trạng thái như phản ví dụ cho một hiện tượng mà hai lượt xe đua không biểu diễn được. Không dựng thêm một lượt chạy tay đầy đủ trên môi trường thứ hai.

#### Mạch 6 — Tổng kết

`L07-6-00`–`L07-6-07`.

- **Câu hỏi dẫn dắt:** Với dữ liệu đang có và giá trị cần học, chọn mục tiêu nào và có thể tin vào kết quả đến đâu?
- **Đầu ra:** Phân biệt bốn phương pháp theo mục tiêu, dữ liệu, điểm dừng, giả thiết và giới hạn.

Sơ đồ hai hàng ở `L07-6-01` là cách kết bài đúng. Bảng phương pháp và trang trả lời câu hỏi trung tâm cũng có chức năng khác nhau, nên giữ cả hai.

**Điểm trừ — Ý đồ của mạch, `L07-6-00`, `L07-6-04`.** Cụm “một khung cập nhật bán gradient, bốn mục tiêu” xóa mất phân biệt quan trọng vừa học giữa Monte Carlo gradient và ba phương pháp bán gradient.

Thay các khóa của `L07-6-00` bằng ba kiến thức:

- Một khung cập nhật tham số với bốn mục tiêu.
- Monte Carlo gradient cực tiểu sai số, TD tìm điểm cố định.
- Đặc trưng và phân bố dữ liệu giới hạn kết quả có thể đạt.

Không cần thêm câu dẫn hay thay đổi bố cục trang tiêu đề mạch.

---

## 2. Kiểm tra trình tự NT-RL-14 theo mười bước

Tôi kiểm theo nội dung sinh viên nhìn thấy. Một trang có `data-buoc` phù hợp chưa đủ nếu mặt trang chưa thực hiện được chức năng của bước đó.

### Bước 1 — Nêu bài toán

- **Dự đoán:** `L07-1-05`, `L07-1-07`. Có động cơ và đầu ra rõ, nhưng nằm hai phía của ví dụ.
- **Điều khiển:** `L07-4-01`. Đúng vị trí khi bắt đầu vòng điều khiển.

**Điểm trừ — Mạch dẫn dắt, `L07-1-04`–`L07-1-07`.** Mạch mở đầu chưa giới thiệu đầy đủ hai bài toán. Định nghĩa dự đoán thực tế nằm sau ví dụ.

Sửa bằng hai đầu ra trên sơ đồ `L07-1-04`, đưa nội dung định nghĩa hiện tại của `L07-1-07` lên trước xe đua và đặt ví dụ ngay sau đó. Định nghĩa chi tiết điều khiển vẫn ở mạch 4.

### Bước 2 — Ví dụ chung và mốc ban đầu

- **Dự đoán:** `L07-1-06` có đúng chính sách chọn đều, \(\gamma=1/2\), đặc trưng mức nóng và hai giá trị thật.
- **Điều khiển:** `L07-4-02` dùng lại mức nóng, mở rộng theo khối hành động. Đạt yêu cầu một ví dụ chung.

**Điểm trừ — Mạch dẫn dắt, `L07-1-06`, `L07-2-08`, `L07-2-10`.** Hai lượt và mốc \(w=0\) chưa được nhìn thấy trước lúc dùng chúng.

Bổ sung dải hai lượt như đề xuất ở mạch 1. Đặt ngay dưới hai nút của hình hai giá trị khởi tạo bằng không, cạnh giá trị thật. Như vậy sinh viên nhìn thấy sai số ban đầu mà không cần thêm câu văn.

### Bước 3 — Ứng dụng thực tế có nguồn

- **Dự đoán:** `L07-1-09`.
- **Điều khiển:** `L07-4-03`.

Hai vị trí đều đúng.

**Điểm trừ — Mạch dẫn dắt, `L07-1-09`, `L07-4-03`, `L07-6-07`.** Có ứng dụng và tài liệu tham khảo, nhưng mặt trang chưa gắn đủ nguồn với từng ứng dụng. Đặc biệt, số liệu Flappy Bird dễ được hiểu thành kết luận chung về hai thuật toán.

Nên ghi trực tiếp trong ô hoặc nhãn hình:

- Cờ đam — Samuel (1959).
- Bộ nhớ DRAM — İpek và cộng sự (2008).
- Atari — Bellemare và cộng sự (2013).
- Lunar Lander — notebook của bài.
- Flappy Bird — notebook của bài.

Tại `L07-4-03`, thay câu kết bằng:

> Một lần huấn luyện Flappy Bird cho trung bình 38,04 ống với Sarsa và 28,86 với Q-learning trên 100 lượt kiểm tra.

Có thể bỏ số của luật tay trên trang này để giữ mật độ. Kết quả dựa trên Tình huống 07.2 của ghi chú.

### Bước 4 — Tính chất của bài toán

- **Dự đoán:** `L07-2-01`–`L07-2-07`. Có đủ các thành phần cần để dẫn tới Monte Carlo gradient.
- **Điều khiển:** `L07-4-04`. Chỉ ra một giới hạn có giá trị sư phạm cao, vì chính sách tối ưu có thể nằm ngoài lớp biểu diễn.

**Điểm trừ — Mạch dẫn dắt, `L07-2-05`–`L07-2-07`.** Phi ví dụ được đưa ra sau tính chất cực tiểu. Hơn nữa, đổi từ sai số bình phương trung bình có trọng số sang sai số tuyệt đối lớn nhất làm thay đổi nhiều thuộc tính cùng lúc.

Nên đổi thứ tự và chức năng ba trang:

- `L07-2-05` định nghĩa sai số và thay số tại \(w=0\).
- `L07-2-07` so sánh cùng bình phương sai số khi cân theo tần suất ghé và khi cân đều.
- `L07-2-06` tìm cực tiểu của thước đo đúng.

Không cho trước nghiệm của phép cân đều vì đó là nội dung bài tập `L07-2-16`.

### Bước 5 — Ý tưởng kèm một cập nhật tính tay

Cả bốn thuật toán đều có trang phù hợp:

- Monte Carlo gradient — `L07-2-08`.
- TD(0) bán gradient — `L07-3-02`.
- Sarsa bán gradient — `L07-4-05`.
- Q-learning bán gradient — `L07-5-01`.

Các phép tính đều đúng. Cách chọn chuyển thứ ba cho Q-learning rất tốt vì đó là lúc mục tiêu bắt đầu khác Sarsa.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-2-08`, `L07-4-05`.** Một bên thiếu lời giải thích lấy mẫu thay cho trọng số, bên kia thiếu định nghĩa sai số trên cặp. Hai chỗ cần sửa được trình bày ở mục 3 dưới đây.

### Bước 6 — Listing và chạy tay hiện dần ngay sau đó

Bốn cặp trang đều đúng thứ tự:

- `L07-2-09` → `L07-2-10`.
- `L07-3-04` → `L07-3-05`.
- `L07-4-06` → `L07-4-07`.
- `L07-5-02` → `L07-5-03`.

Đây là phần hoàn chỉnh nhất về NT-RL-14. Có thủ tục con có tên, tô dòng thay đổi, chạy tay từng hàng, giữ cùng thứ tự hai lượt. Hai vòng cải tiến có cả listing, vượt mức tối thiểu cần thiết nhưng vẫn có ích.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-4-06`, `L07-5-02`.** Danh sách tham số đầu vào chỉ có \(\gamma,K,L\), trong khi thủ tục còn dùng đặc trưng, lịch thăm dò và bước học. Ghi chú có giải thích các đầu vào này, mặt trang chưa có.

Sửa trực tiếp chữ ký hai thủ tục để chứa các đầu vào thực dùng, không tăng số dòng. Dùng chú thích ngắn trong listing để giải thích \(K\) là số lượt, \(L\) là giới hạn bước của lượt.

Ở `L07-4-06`, nên thể hiện rõ nhánh kết thúc không cần chọn hoặc đọc hành động kế tiếp, tránh việc người cài đặt băn khoăn về biến chưa được gán.

### Bước 7 — Cài đặt

- `L07-2-11` và `L07-4-08` có trang riêng, không đưa mã chương trình lên mặt trang. Đạt.
- Không yêu cầu thêm trang cài đặt cho TD và Q-learning vì đây là hai vòng rút gọn.

**Điểm trừ — Hiểu trực quan thuật toán, `L07-2-11`, `L07-4-08`.** Hai trang đưa ra quy tắc chọn bước học nhưng thiếu mục đích của quy tắc.

Thay câu “Khi viết thành chương trình” và dòng chọn bước học bằng một diễn giải có nội dung:

> Đặc trưng lớn làm cùng một bước học dịch chuyển dự đoán nhiều hơn.

Có thể dùng ngay phép tính ở Nóng của `L07-2-10` để giải thích. Mạch 4 chỉ cần nhắc rằng việc đặt đặc trưng vào khối hành động không đổi độ lớn của nó.

### Bước 8 — Đánh giá

**Monte Carlo gradient, `L07-2-12`–`L07-2-14`.** Có điểm hội tụ, giả thiết, trực giác chứng minh, phương sai và phân tách sai số. Chi phí hiện nằm ở listing.

**TD, `L07-3-06`–`L07-3-10`.** Có hệ điểm cố định, phép chiếu, hội tụ, cận và so sánh. Đủ cho vòng rút gọn, cần chỉnh một số giả thiết.

**Sarsa, `L07-4-09`.** Có kiểm tính nhất quán và nêu giới hạn hội tụ.

**Q-learning, `L07-5-04`–`L07-5-08`.** Có nghiệm, giới hạn bảo đảm và phản ví dụ minh họa bất ổn.

**Điểm trừ — Mạch dẫn dắt, `L07-2-09`, `L07-2-14`, `L07-3-10`, `L07-4-06`, `L07-4-09`.** Bước đánh giá của hai vòng đủ chưa hoàn tất đúng chức năng. Chi phí xuất hiện sớm trong listing, còn độ chệch–phương sai của Sarsa hầu như vắng mặt.

Sửa trong số trang hiện có:

- Chuyển thông tin chi phí Monte Carlo từ `L07-2-09` xuống `L07-2-14`.
- Tại `L07-3-10`, thêm hàng chi phí với cùng đơn vị mỗi chuyển. Monte Carlo giữ cả lượt, TD không giữ.
- Tại `L07-4-09`, chuyển hàng chọn đều sang phần hình minh họa đồng hạng ở `L07-4-04` nếu cần chỗ. Dùng phần trống cho đánh giá ngắn về mục tiêu một bước có bootstrap, có thể chệch khi giá trị kế tiếp còn sai, cùng chi phí \(O(dm)\).

### Bước 9 — Cải tiến

- `L07-3-01` nêu đúng giới hạn có số, `L07-3-02`–`L07-3-10` hoàn thành vòng cải tiến TD.
- `L07-5-01`–`L07-5-08` hoàn thành vòng cải tiến Q-learning.

**Điểm trừ — Mạch dẫn dắt, `storyboard-chung.md` §1.5, `L07-5-01`.** Kế hoạch ghi rằng trang này mở bằng nghiệm số của Sarsa, nhưng mặt trang thực tế chỉ có câu kết luận chung.

Không cần chèn thêm nghiệm dài. Nên dùng chính chênh lệch \(5/2\) và \(21/8\) đã có làm giới hạn có số, rồi sửa §1.5 cho khớp. Ghi rõ Sarsa chọn hành động thăm dò có giá trị thấp hơn ở chuyển này.

### Bước 10 — Câu hỏi và bài tập

Các trang câu hỏi nhanh `L07-1-08`, `L07-2-15`, `L07-3-11`, `L07-4-10`, `L07-5-09` đều có đáp án hiện dần.

Các trang bài tập `L07-2-16`, `L07-3-12`, `L07-4-11` đặt cuối mạch. Bài tổng hợp `L07-5-10` và **“Lời giải:”** tại `L07-5-11` nằm đúng cuối mạch nội dung cuối. Không có lời giải của bài tập thường trên mặt trang.

**Điểm trừ — Mạch dẫn dắt, `storyboard-chung.md` phần nguồn bài tập và §1.5.** Theo phân loại của chính storyboard, bài ở mạch 2, 3 và bài tổng hợp ở mạch 5 lấy từ ghi chú, còn luật yêu cầu bài tập cuối mạch thuật toán lấy từ tệp bài tập. Tệp `exercises.md` không có trong bộ tài liệu được cung cấp nên chưa thể xác nhận các đề đối ứng.

Nên đồng bộ các đề cuối mạch với tệp bài tập trước khi dựng, giữ nguyên vị trí hiện có. Nếu cần tách bài thường của mạch 5 khỏi bài tổng hợp, có thể chuyển danh mục bài về nhà `L07-6-06` sang tài liệu bài tập và giữ liên kết tại `L07-6-07`, dành một trang vừa giải phóng cho đề bài thường trước `L07-5-10`. Tổng số trang vẫn là 72.

**Kết luận về NT-RL-14.** Khung hai vòng đầy đủ và hai vòng rút gọn đã đúng. Các lệch đáng sửa nằm ở bước 1–3 của mở đầu, thứ tự phi ví dụ ở bước 4, độ đầy đủ của bước 8 và nguồn bài tập ở bước 10. Không cần đảo thứ tự bốn thuật toán hoặc tổ chức lại thành nhiều mạch hơn.

---

## 3. Những chỗ cần sửa trước để sinh viên tự kể lại được

### 3.1. Nối thước đo sai số với thuật toán Monte Carlo

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-2-04`, `L07-2-06`, `L07-2-08`, `L07-2-09`.**

Đây là chỗ thiếu quan trọng nhất của mạch 2.

Công thức cực tiểu cần cả giá trị thật lẫn phân bố ghé. Thuật toán không nhận hai thứ này làm đầu vào. Mặt trang chỉ giải thích phép thay giá trị thật bằng lợi tức.

Ghi chú §2.3 đã có đủ lập luận. Nên đưa hai phép thay thế lên `L07-2-08` bằng hai câu ngắn:

> Lợi tức thay giá trị thật chưa biết. Cập nhật mọi lần ghé tự tạo trọng số theo tần suất ghé.

**Hình đề xuất cho `L07-2-04`.** Bên cạnh đồ thị chuyển, vẽ một thanh tám ô tượng trưng cho số bước trung bình. Sáu ô Mát, hai ô Nóng. Phía dưới có hai nhãn \(6/8\) và \(2/8\). Một mũi tên từ trạng thái đầu ghi “bắt đầu”, các mũi tên còn lại ghi “chuyển đến”.

Không vẽ thanh tám ô như một lượt cụ thể của xe đua. Chú thích rõ đây là số bước trung bình.

Dùng hình đó để sinh viên tự suy ra vì sao cập nhật mọi lần ghé và cập nhật lần ghé đầu tiên có thể đưa tới các nghiệm khác nhau.

### 3.2. Phân biệt kết quả chạy tay và kết quả hội tụ

**Điểm trừ — Liên kết ví dụ–toán, `L07-2-10`, `L07-2-12`, `L07-3-05`, `L07-3-08`.**

Hai thuật toán đều kết thúc ở \(-5\) vì đặc trưng của Nóng và bước học được chọn làm cho cập nhật cuối ghi đè dự đoán tại Nóng.

\[
\alpha x(\mathrm N)^2=\frac14\cdot 2^2=1.
\]

Đây là một cơ hội sư phạm rất tốt. Hiện chỉ trang Monte Carlo khai thác nó.

**Hình đề xuất cho `L07-3-05`.** Giữ bảng hiện dần. Ở hàng cuối mỗi lượt, khoanh cùng lúc hai ô \(-5\). Khi hiện phần kết luận, nối chúng với nhãn “cùng mục tiêu cuối”.

Tại `L07-3-08`, dùng lại đường parabol của `L07-2-06`, đánh dấu:

- Điểm Monte Carlo ở \(-96/119\), sai số \(6{,}46\).
- Điểm TD ở \(-36/35\), sai số \(6{,}546\).
- Chú thích “cao hơn khoảng 1,3%”.

Nếu đưa hình vào `L07-3-08`, cần giữ trần 40 âm tiết của trang hội tụ có hình. Có thể chuyển hình so sánh này sang `L07-3-10`, nơi trần là 80, thay cho dòng LSTD hiện tương đối rời mạch.

Như vậy người học phân biệt được ba đối tượng xuyên suốt bài gồm kết quả sau hai lượt, điểm dừng trung bình và sai số tốt nhất có thể đạt.

### 3.3. Giải thích hai mũi tên gradient một cách chính xác

**Điểm trừ — Hiểu trực quan thuật toán, `L07-3-02`, `L07-3-03`.**

Hình có hai mũi tên \(1/2\) và \(3/8\) rất hữu ích. Nhãn “gradient đầy đủ” chưa chỉ ra gradient của hàm nào và chưa phân biệt gradient với hướng giảm.

Theo `ghi-chu.md` §3.1, đại lượng \(3/8\) là hướng **giảm** của nửa bình phương sai số TD trên mẫu.

\[
-\nabla_w\frac12\delta_t^2
=\delta_t[x(S_t)-\gamma x(S_{t+1})].
\]

Nên đổi nhãn hình thành “hướng bán gradient” và “hướng giảm đầy đủ”, ghi tên hàm ngay trên trục.

Giữ phần chênh lệch \(1/8\) tô vàng. Bỏ hướng \((0;5/4)\) của trường hợp chỉ thị khỏi hình so sánh này vì nó đồng thời đổi đặc trưng, số chiều và sai số. Chuyển câu về trường hợp riêng TD dạng bảng sang cuối `L07-3-04`.

Tại `L07-3-03`, dùng chỗ vừa giải phóng để chốt:

> Hướng TD nói chung không phải hướng gradient của sai số giá trị.

### 3.4. Từ chuyển quan sát được đến hệ điểm cố định TD

**Điểm trừ — Liên kết ví dụ–toán, `L07-3-06`, `L07-3-07`.**

Hiện sinh viên phải tự tái dựng gần như toàn bộ Ví dụ 07.11 của ghi chú để hiểu dòng thay số.

Nên giữ công thức tổng quát đầu trang `L07-3-06`, thay cách trình bày dòng số bên dưới bằng một bảng đóng góp hai hàng.

**Hình đề xuất.** Hai hàng Mát, Nóng. Các cột lần lượt thể hiện:

- Tần suất ghé \(3/4,\ 1/4\).
- Đặc trưng hiện tại \(1,\ 2\).
- Thưởng trung bình \(3/2,\ -9/2\).
- Đặc trưng kế tiếp trung bình \(5/4,\ 3/4\).
- Đặc trưng hiện tại trừ phần kế tiếp đã chiết khấu \(3/8,\ 13/8\).

Dùng màu hoặc đường nối từ các cột thích hợp xuống hai tổng \(\mathbf A=35/32\) và \(\mathbf c=-9/8\). Cuối cùng giải hệ một chiều.

Điểm cần nhấn là các con số này dùng để **phân tích** trên xe đua. Thuật toán TD khi chạy vẫn chỉ cần chuyển quan sát được.

Tại `L07-3-07`, thay chú giải “chiếu theo \(\mu\)” bằng một câu đầy đủ:

> Phép chiếu chọn dự đoán tuyến tính gần nhất theo trọng số ghé.

Hiện dần hai đường đi trên cùng hình:

1. Từ nghiệm thật đến điểm Monte Carlo.
2. Từ điểm TD đến ảnh Bellman rồi quay về đúng điểm TD.

Giữ nhãn “chiếu theo \(\mu\)” trên nét đứt. Không ngầm biểu diễn phép chiếu này thành phép chiếu vuông góc Euclid trên hai trục chưa đổi tỉ lệ.

### 3.5. Cho sinh viên thấy cách tìm điểm dừng của Sarsa

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-4-09`, `L07-4-10`, `L07-5-04`.**

Điểm cố định TD trên cặp là kết quả lý thuyết quan trọng nhất của mạch 4, nhưng hiện mới trình bày kết quả cuối.

Nên thay bảng hai nghiệm ở `L07-4-09` bằng một sơ đồ vòng bốn khối:

- Giả sử tham lam luôn chậm.
- Với mức thăm dò một nửa, xác suất chậm là \(3/4\).
- Giải hệ TD trên cặp, thu được \((1{,}019;-0{,}885)\).
- So sánh hai hệ số, thu lại chính sách luôn chậm.

Mũi tên cuối quay về khối đầu, ghi “nhất quán”. Chỉ cần một vòng như vậy. Câu hỏi `L07-4-10` sẽ yêu cầu sinh viên tự làm bước kiểm tra cuối cho chính sách luôn nhanh.

Tại `L07-5-04`, dùng lại bố cục đó, tô đúng khối thay đổi:

> Khi lập mục tiêu, hành động kế tiếp luôn là hành động tham lam.

Giữ nghiệm \((7/5;-19/36)\) để so với Sarsa. Có thể bỏ hàng hành vi chọn đều nếu cần chỗ. Sự khác biệt giữa hai nghiệm bây giờ có nguyên nhân nhìn thấy được.

### 3.6. Làm nổi bật lần đầu Sarsa và Q-learning đi khác nhau

**Điểm trừ — Trực quan hóa, `L07-4-07`, `L07-5-01`, `L07-5-03`.**

Bảng Q-learning có tám cột. Trong khi đọc nhiều phân số, sinh viên rất dễ bỏ qua quyết định quan trọng nhất.

**Hình đề xuất tại `L07-5-01`.** Dùng lại đúng một hàng Nóng của hình `L07-4-02`. Hai ô ghi “chậm \(5/4\)” và “nhanh \(1\)”.

- Mũi tên nét đứt từ hành động thực hiện dẫn đến mục tiêu Sarsa \(5/2\).
- Mũi tên nét liền từ ô có giá trị lớn nhất dẫn đến mục tiêu Q-learning \(21/8\).
- Hai mũi tên xuất phát từ cùng trạng thái kế tiếp, cùng bộ tham số.

Tại `L07-5-03`, tô hàng lượt 1, \(t=2\), rồi tô riêng hai thành phần \(1\) và \(33/32\) trong kết quả cập nhật. Giữ cột cực đại vì đây là dữ kiện giải thích sự khác biệt.

Có thể gộp cột lượt và thời điểm thành một cột định vị, rút ngắn các hàng không đổi bằng cách ghi lại cùng giá trị số. Không cần giảm cỡ chữ.

---

## 4. Độ chính xác của giả thiết và kết luận

Đây là các điểm cần sửa trước khi dựng trang chiếu vì chúng ảnh hưởng trực tiếp tới kiến thức sinh viên mang đi.

### 4.1. Phạm vi của định lý hội tụ

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-2-12`, `L07-3-08`, `L07-6-02`.**

Đối chiếu Định lý 07.12 và 07.19 của ghi chú, mặt trang lược mất một số giả thiết chung. Đáng chú ý nhất là:

- Không gian trạng thái hữu hạn trong các kết quả ma trận được phát biểu.
- Phần thưởng và đặc trưng bị chặn.
- Các lượt độc lập, cùng phân bố đầu và kết thúc với xác suất một.
- Đối với TD, các cột đặc trưng độc lập trên những trạng thái có trọng số ghé dương.
- Phân bố ghé phải do chính chính sách đang được đánh giá sinh ra.

Nên dùng `L07-2-12` để phát biểu các giả thiết chung một lần, rút câu dẫn đang lặp lại điều kiện bước học. Tại `L07-3-08`, nhắc điều kiện chung và dành chỗ cho điều kiện đặc thù:

> Dữ liệu do chính sách đang đánh giá sinh ra. Các cột đặc trưng độc lập trên những trạng thái có trọng số ghé dương.

Tại `L07-6-02`, cột giả thiết cần ghi rõ cùng phạm vi này, tránh biến “theo chính sách” thành điều kiện duy nhất.

### 4.2. Chứng minh Monte Carlo và thuật toán thực chạy

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-2-09`, `L07-2-13`.**

Đây là khác biệt giữa cách phân tích và thuật toán thật đã được ghi chú giải thích trong mục Đọc thêm, phần “Giả thiết kỹ thuật của các định lý hội tụ”.

Thêm vào cuối `L07-2-13` một câu thay cho viện dẫn số hiệu định lý cũ:

> Khi bước học giảm, việc cập nhật ngay trong lượt chỉ tạo thêm sai khác bậc hai theo bước học.

Đồng thời giải thích \(8\) là độ dài lượt trung bình. Có thể gộp thông tin đó vào chú giải phần trung bình, thay vì bổ sung một công thức thứ ba.

### 4.3. Cận sai số của TD

**Điểm trừ — Liên kết ví dụ–toán, `L07-3-08`.**

Storyboard đã phân biệt nhiệm vụ tiếp diễn với xe đua theo lượt. Đây là điểm đúng cần giữ.

Còn thiếu điều kiện \(\mu\) là phân bố dừng của chính sách đang đánh giá trong phát biểu cận (9.14). Nên tách hai dòng về mặt thị giác:

- **Bảo đảm:** Nhiệm vụ tiếp diễn với phân bố dừng của chính sách đang đánh giá.
- **Ví dụ.** Xe đua theo lượt có tỉ số sai số \(76/75\).

Không áp dụng cận (9.14) trực tiếp lên xe đua. Cũng nên nhất quán dùng “nhiệm vụ tiếp diễn” để sinh viên không nhầm với “không gian trạng thái liên tục”.

### 4.4. Chính sách tham lam khi đồng hạng

**Điểm trừ — Hiểu trực quan thuật toán, `L07-4-04`, `L07-4-08`, `L07-4-09`.**

Câu “tham lam chỉ là luôn chậm hay luôn nhanh” thiếu trường hợp hai hệ số bằng nhau. Chính `L07-4-08` và hàng chọn đều của `L07-4-09` cho thấy trường hợp đó có vai trò.

Thay bằng:

> Khi hai hệ số khác nhau, cùng một hành động thắng ở cả hai trạng thái. Khi đồng hạng, chính sách chọn đều.

Giữ kết luận không biểu diễn được chính sách tối ưu với quy tắc phá đồng hạng đã chọn.

### 4.5. Điểm cố định và hội tụ là hai khẳng định khác nhau

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-4-09`, `L07-5-01`, `L07-5-04`, `L07-6-03`.**

Điểm dừng nhất quán là một ứng viên thỏa phương trình và điều kiện chọn hành động. Việc tìm được ứng viên đó chưa chứng minh dãy tham số của thuật toán sẽ hội tụ về đó.

Sửa câu nối `L07-4-09` thành:

> Nếu Sarsa có điểm dừng với mức thăm dò cố định, điểm ấy phải nhất quán.

Ở `L07-5-04`, nên giữ kết luận rõ ràng:

> Q-learning bán gradient không có bảo đảm hội tụ tổng quát, kể cả với hàm tuyến tính.

Trong bảng `L07-6-03`, thay “chưa có chung” bằng “không có bảo đảm chung”. Với Sarsa, phân biệt chính sách cố định với chính sách thay đổi theo tham số.

### 4.6. Phản ví dụ phân kỳ đang thiếu một giả thiết thiết yếu

**Điểm trừ — Cân bằng trực giác–chứng minh, `L07-5-05`, `L07-6-02`.**

Mệnh đề 07.28 trong ghi chú yêu cầu \(w_0\ne0\). Mặt trang chưa có giả thiết này.

Nếu khởi tạo bằng không, mọi lần cập nhật của phản ví dụ vẫn cho không, dù \(\gamma>1/2\). Đây là một phản bác sinh viên có thể đưa ra ngay sau khi đọc các listing đều khởi tạo bằng không.

Nên phát biểu:

> Với \(w_0\ne0\), bước học hằng dương và \(\gamma>1/2\), chỉ cập nhật chuyển từ trạng thái đầu sang trạng thái sau làm độ lớn tham số tăng vô hạn.

Bổ sung cùng điều kiện vào hàng phân kỳ ở `L07-6-02`.

Tại `L07-5-06`, dòng cuối phải ghi rõ đang nói về **TD dự đoán trên xe đua** và kỳ vọng theo các chuyển thật của từng cặp. Câu hiện tại “mỗi cặp góp vào \(\mathbf A\) một số dương” đặt trong mạch Q-learning có thể làm sinh viên lẫn với ma trận của bài toán điều khiển.

### 4.7. Giới hạn của phát biểu về bộ ba bất ổn

**Điểm trừ — Ý đồ của mạch, `L07-5-00`, `L07-5-08`, `L07-6-00`.**

Khóa “bỏ một trong ba yếu tố thì có định lý hội tụ” và câu “thiếu một yếu tố: có định lý hội tụ” dễ bị đọc thành một định lý tổng quát áp dụng với mọi thuật toán và mọi bước học.

Ghi chú §5.3 đưa ra các phương pháp cụ thể có định lý dưới những giả thiết tương ứng. Mặt trang nên giữ phạm vi đó.

Thay bằng:

> Các phương pháp đối chiếu dưới đây có bảo đảm hội tụ với giả thiết riêng.

Khóa mạch 5 có thể viết:

> Đủ ba yếu tố có thể gây phân kỳ, nhưng không buộc phân kỳ.

Đây cũng là kết luận cần thiết để trả lời câu hỏi `L07-5-09`.

---

## 5. Kiểm khung khái niệm và quan hệ tổng quát–riêng

### 5.1. Hàm tuyến tính, đặc trưng và khái quát hóa

**Điểm trừ — Mạch dẫn dắt, `L07-2-01`–`L07-2-03`, `storyboard-cac-mach.md` §9.**

Phi ví dụ \(\max(0;wx(s))\) dùng được vì vi phạm tính tuyến tính theo tham số trong ví dụ mức nóng. Tương phản với đặc trưng chỉ thị cũng giúp giải thích khái quát hóa.

Tuy nhiên, ba khái niệm đang được giới thiệu đan xen, và liên hệ thực tế phần lớn đặt từ trước khi khái niệm được giải thích.

Nên tổ chức lại phần chú giải:

- `L07-2-01` gọi rõ \(d\) là số đặc trưng, nêu đặc trưng được chọn trước, hệ số được học.
- `L07-2-02` giải thích gộp trạng thái dùng chung chỉ thị của nhóm. Một trạng thái được đặt vào một nhóm duy nhất. Minh họa một cách gán không hợp lệ bằng việc cùng trạng thái thuộc hai nhóm trong phép phân hoạch này.
- `L07-2-03` mở bằng định nghĩa khái quát hóa, rồi mới đưa hình lan và không lan.

Phát biểu tổng quát–riêng nên viết thành hai câu đủ nghĩa tại `L07-2-02`:

> Bảng tra là trường hợp riêng của xấp xỉ tuyến tính với đặc trưng chỉ thị trạng thái. Gộp trạng thái là trường hợp riêng với đặc trưng chỉ thị nhóm.

Có thể bỏ câu nối đã được hình thể hiện để giữ trần.

**Lưu ý quan trọng.** Phần mô tả cụm khái niệm đầu mạch 1 gọi bảng hai ô là phi ví dụ của dự đoán với xấp xỉ hàm. Cách gọi này sai về quan hệ tập hợp. Bảng hai ô là trường hợp riêng của hàm tuyến tính và là phi ví dụ phù hợp của **sự lan cập nhật giữa hai trạng thái khác nhau**.

### 5.2. Phân bố ghé và sai số giá trị

**Điểm trừ — Mạch dẫn dắt, `L07-2-04`–`L07-2-07`.**

Nên dùng đúng một thay đổi để tạo phi ví dụ:

- Giữ nguyên hai trạng thái, cùng dự đoán và cùng bình phương sai số.
- Thay trọng số ghé \(3/4,1/4\) bằng trọng số đều \(1/2,1/2\).

Như vậy đặc điểm bị vi phạm duy nhất là cân theo phân bố ghé của chính sách đang xét. Trọng số đều vẫn tạo ra một hàm sai số hợp lệ khác.

Để có liên hệ thực tế sau phần tính chất, dùng một dòng tại `L07-2-14`:

> Trên Lunar Lander, sai số kiểm tra theo lợi tức còn chứa nhiễu của lợi tức.

Câu này cũng giúp phân biệt thước đo thực nghiệm của Tình huống 07.1 với sai số giá trị lý thuyết.

### 5.3. Bán gradient và điểm cố định

`L07-3-02`, `L07-3-03`, `L07-3-06`, `L07-3-07`.

Đây là hai cụm có phi ví dụ tốt nhất:

- Hướng giảm đầy đủ lấy thêm đạo hàm qua mục tiêu.
- Điểm Monte Carlo nằm trong lớp dự đoán nhưng không bất động qua toán tử Bellman chiếu trên xe đua.

**Điểm trừ — Trực quan hóa, `L07-3-07`.** Hình dự kiến chưa cho thấy chính điểm Monte Carlo bị đưa đi đâu sau phép Bellman rồi chiếu. Chỉ cần thêm một mũi tên ngắn từ điểm Monte Carlo đến vị trí sau biến đổi, với chú thích “không trở lại”. Không cần thêm một phép tính số đầy đủ.

Tại `L07-3-10`, nếu giữ LSTD, nên giới thiệu tên tiếng Việt trước và gắn ngay với ứng dụng:

> TD bình phương tối thiểu (least-squares TD, LSTD) giải hệ ước lượng từ dữ liệu Lunar Lander.

### 5.4. Đặc trưng của cặp

**Điểm trừ — Mạch dẫn dắt, `L07-4-02`–`L07-4-04`, §9.**

Chính sách \(\pi_1\) là phi ví dụ của **chính sách biểu diễn được với đặc trưng mức nóng**. Nó không phải một vector đặc trưng cặp, nên không thể làm phi ví dụ trực tiếp cho định nghĩa đặc trưng theo khối.

Tại `L07-4-02`, minh họa thêm một ô nhỏ cạnh bảng:

- Đặc trưng đúng của cặp Nóng, nhanh là \((0;2)\).
- Vector \((2;2)\) vi phạm yêu cầu các khối hành động khác bằng không.

Giữ \(\pi_1\) tại `L07-4-04` để minh họa giới hạn lớp chính sách.

Tại `L07-4-05` hoặc khóa `L07-4-00`, nêu nguyên câu:

> Sarsa dạng bảng là trường hợp riêng của Sarsa bán gradient với đặc trưng chỉ thị cặp.

### 5.5. Bộ ba bất ổn

**Điểm trừ — Mạch dẫn dắt, `L07-5-07`, `L07-5-08`, §9.**

Hàng Monte Carlo gradient thiếu cả bootstrap lẫn học khác chính sách. Nó không đáp ứng điều kiện phi ví dụ chỉ vi phạm một thuộc tính.

Nên giữ hàng này để so sánh, nhưng phân loại rõ:

- Q-learning dạng bảng thiếu chia sẻ tham số.
- TD bán gradient theo chính sách thiếu học khác chính sách.
- Monte Carlo gradient theo chính sách thiếu hai yếu tố, là trường hợp đối chiếu bổ sung.

Đổi tên cột “Xấp xỉ hàm” thành “Dùng chung tham số” hoặc giải thích ngay trong tiêu đề cột. Điều này tránh mâu thuẫn với kết luận đầu bài rằng bảng cũng thuộc lớp hàm tuyến tính.

Liên hệ thực tế có thể đặt sau bảng bằng một dòng về Flappy Bird, lấy từ Tình huống 07.2:

> Trong thử nghiệm sơ bộ Flappy Bird, độ lớn tham số Q-learning từng đạt \(1\,895{,}1\).

Đây là dấu hiệu cần theo dõi. Một giá trị lớn trong một thử nghiệm chưa chứng minh phân kỳ.

---

## 6. Tổng kết, câu hỏi tự kiểm tra và giới hạn phương pháp

### 6.1. Sơ đồ neo

**Điểm trừ — Trực quan hóa, `L07-6-01`, mục H1.**

Giữ ba lớp hiện dần. Sửa hai chi tiết:

- Trên mũi tên dọc từ TD sang Sarsa, ghi “từ trạng thái sang cặp”.
- Thay thanh chung dưới ba khối đầu đang ghi “theo chính sách” bằng chú thích riêng cho Sarsa rằng bảo đảm TD được kế thừa khi giữ chính sách cố định.

Trong công thức chung, cần nói rõ khi chuyển sang điều khiển thì cả giá trị dự đoán **và đặc trưng** đều chuyển sang cặp. Chú giải hiện chỉ nói thay \(\hat v\) bằng \(\hat q\).

### 6.2. Bảng phương pháp

**Điểm trừ — Từ lý thuyết đến thuật toán, `L07-6-03`.**

Bảng đã đủ bốn phương pháp và năm cột có ích, nhưng cột “Mục tiêu” chưa tự thể hiện quy tắc cập nhật. Sinh viên phải nhớ công thức ở `L07-6-01`.

Nên đặt một dòng chung ngay trên bảng:

\[
w\leftarrow w+\alpha(Y-\text{ước lượng})x.
\]

Khi dựng KaTeX, dùng ký hiệu đã giải thích cho ước lượng và chú giải bằng chữ bên ngoài công thức theo quy ước của học phần.

Giữ cột mục tiêu để cho biết mỗi phương pháp điền gì vào quy tắc ấy. Sửa các ô giới hạn thành các lý do trực tiếp dẫn sang phương pháp sau:

- Monte Carlo phải chờ hết lượt.
- TD dự đoán đánh giá chính sách cho trước.
- Sarsa học cả ảnh hưởng của hành động thăm dò.
- Q-learning sử dụng mục tiêu khác chính sách và có thể phân kỳ.

### 6.3. Trang trả lời câu hỏi trung tâm

**Điểm trừ — Ý đồ của mạch, `L07-6-04`.**

Câu trả lời hiện khá sát mục tiêu nhưng thiếu điều kiện của Sarsa, chưa gọi tên mục tiêu Q-learning và lược mất một yếu tố của bộ ba trong câu kết.

Có thể thay bốn ý bằng phiên bản gọn sau, giữ nguyên hộp câu hỏi:

> - Hàm tuyến tính dùng chung tham số để khái quát hóa.
> - Theo chính sách, đủ giả thiết, Monte Carlo gradient cực tiểu sai số và TD tìm điểm cố định.
> - Sarsa dùng hành động thăm dò, Q-learning dùng giá trị cực đại.
> - Bộ ba bất ổn có thể gây phân kỳ.

Phần điều kiện chi tiết đã được phát biểu ở `L07-6-02`, `L07-6-03`. Trang này giữ định tính, không đưa số xe đua trở lại.

### 6.4. Câu hỏi tự kiểm tra

**Điểm trừ — Mạch dẫn dắt, `L07-6-05`.**

Cả ba câu hiện có chủ yếu yêu cầu nhận biết hoặc giải thích khái niệm. Câu cuối cho phép dùng lại nguyên một hàng của `L07-5-08`.

Thay câu thứ ba bằng một tình huống vận dụng mới:

> Một robot học từ dữ liệu của chính sách cũ, dùng chung tham số và lấy cực đại để lập mục tiêu. Có thể áp dụng bảo đảm hội tụ của TD theo chính sách không? Vì sao?

Câu này kiểm đồng thời khả năng nhận ra giả thiết bị vi phạm và khả năng tránh kết luận quá mức. Không cần ví dụ tính tay thứ hai.

---

## 7. Kiểm tra kế hoạch chung, văn phong và mật độ

### 7.1. Những chỗ kế hoạch chưa khớp mặt trang

**Điểm trừ — Mạch dẫn dắt, `storyboard-chung.md` §1.3, §1.5, §1.7, §1.8, §2.**

Cần đồng bộ trước khi giao dựng, vì một số câu mô tả hiện hứa nhiều hơn những gì người học nhìn thấy.

- **§1.3 và §1.7:** Trang cực tiểu là `L07-2-06`, trang so sánh thước đo là `L07-2-07`. Một số dòng đang tham chiếu ngược.
- **§1.5:** Trường hợp riêng Monte Carlo dạng bảng xuất hiện ở `L07-2-09`, không nằm ở `L07-2-08`.
- **§1.5:** `L07-4-05` chưa có câu trường hợp riêng Sarsa như kế hoạch tuyên bố.
- **§1.8:** \(d=1\) được dùng ở `L07-1-07`, nhưng chưa được giải nghĩa tại đó. Thứ tự vector xuất hiện ở `L07-1-06` trước lời giải thích tại `L07-2-02`.
- **§1.8:** \(D\) xuất hiện ở `L07-3-09`, không phải `L07-3-07`.
- **§2:** Mạch 1 được giao nhiệm vụ đặt cả hai bài toán, nhưng nội dung thực tế của `L07-1-07` chỉ còn dự đoán.
- **§2 và `storyboard-cac-mach.md` §7:** Hai danh sách giải thích mức tăng từ 70 lên 72 trang chưa thống nhất về trang nào được thêm. Dùng danh sách 72 mã trang thực tế làm chuẩn.

Các sai lệch này không đòi hỏi sửa cấu trúc lớn.

### 7.2. Bìa, khóa mạch và ranh giới với Bài 05–06

`L07-1-01` đạt yêu cầu bìa không có luận điểm. Các trang `L07-2-00`, `L07-3-00`, `L07-4-00`, `L07-5-00`, `L07-6-00` đều dùng khóa kiến thức và không vượt năm cụm.

Không cần thêm câu dẫn vào những trang này.

`L07-1-02`, `L07-3-01`, `L07-4-06` nhìn chung giữ đúng ranh giới với kiến thức cũ. Quy tắc cập nhật dạng bảng chỉ được nhắc lại để xác định chỗ thay đổi.

**Điểm trừ — Ý đồ của mạch, `L07-3-00`, `L07-5-00`, `L07-6-00`.** Một vài dòng khóa phát biểu bảo đảm quá rộng. Nên sửa như các mục 4 và 6, tránh việc sinh viên ghi nhớ chính câu khái quát sai trước khi đọc định lý.

### 7.3. Tên gọi, ký hiệu và câu đủ nghĩa

**Điểm trừ — Hiểu trực quan thuật toán, `L07-1-06`, `L07-1-07`, `L07-2-03`, `L07-2-04`, `L07-3-07`, `L07-4-02`.**

Các ký hiệu cần được giải thích ngay khi người học cần sử dụng:

- `L07-1-06` ghi M, N, Q và ch, nh cạnh tên đầy đủ trên hình. Đặt nhãn thứ tự “Mát, Nóng” cạnh vector giá trị.
- `L07-1-07` thay “Xe đua: \(d=1\)” bằng “Xe đua dùng một đặc trưng.”
- `L07-2-03` giải nghĩa \(e\) là mục tiêu trừ dự đoán.
- `L07-2-04` giải nghĩa \(h\) là phân bố trạng thái đầu.
- `L07-3-07` ghi rõ mỗi hàng của \(\Phi\) chứa đặc trưng của một trạng thái.
- `L07-4-02` giải thích bằng lời cách đặt đặc trưng vào đúng khối hành động.

Một số câu có thể sửa trực tiếp mà không tăng đáng kể mật độ:

- `L07-2-11`: “Lượt bị cắt: bỏ, vì \(G_t\) sai” → “Bỏ lượt bị cắt vì chưa biết đủ lợi tức.”
- `L07-3-05`: “Lượt 1: TD(0) đưa \(w\) lên dương, Monte Carlo xuống âm” → “Trước chuyển cuối, hai phương pháp cho tham số trái dấu.”
- `L07-4-04`: “Mỗi cột của bảng một tham số” → “Mỗi cột dùng chung một tham số.”
- `L07-5-09`: thay thân câu hỏi cụt bằng “Trên xe đua, kết luận nào đúng về Q-learning bán gradient?”
- `L07-6-03`: thay “chưa có chung” bằng kết luận đủ nghĩa đã nêu.

Không thấy yêu cầu đưa mã `L07-…`, mã dàn ý hay huy hiệu số lên mặt trang. Các chỉ số dòng listing và số chú giải công thức có chức năng tham chiếu nội dung, cần giữ phân biệt với mã nội bộ.

### 7.4. Mật độ và khả năng dựng

**Điểm trừ — Trực quan hóa, `storyboard-cac-mach.md` §4, §8, `L07-3-06`, `L07-5-03`.**

Tổng số trang và mạch đạt trần cho phép. Tuy nhiên, chưa thể kết luận mọi trang đạt mật độ vì:

- §4 tự ghi nhận trung vị bằng 35 trước khi tính đầy đủ nhãn hình dài.
- §4 và §8 thừa nhận vượt giới hạn ký hiệu nội dòng ở các trang `L07-2-15`, `L07-2-16`, `L07-3-07`, `L07-3-09`, `L07-3-12`, `L07-5-06`, `L07-5-10` và một số bảng.
- §4 ghi loại trừ bìa và sáu trang tiêu đề mạch. Danh sách thực tế có năm trang tiêu đề mạch ngoài bìa, nên 66 trang có đếm là đúng nhưng lời mô tả cần sửa.
- `L07-3-06` có nhiều đại lượng mới và phép biến đổi trong cùng một khối hiển thị. Đạt số khối công thức chưa bảo đảm đọc được khi chiếu.
- `L07-5-03` có tám cột và nhiều phân số dài, cần xem đây là trang ưu tiên kiểm bố cục.

Có thể sửa mà không thu nhỏ chữ:

1. Rút các nhãn hình như mục H2–H5 đã dự kiến.
2. Đưa dữ kiện chung của bài tập vào một dòng hiển thị, dùng câu hỏi bằng lời cho từng ý.
3. Gộp các biểu thức cùng lựa chọn trắc nghiệm vào một khối hiển thị khi phù hợp.
4. Thay một số chuỗi ký hiệu trong câu giải thích bằng tên đại lượng đã định nghĩa.
5. Giảm các cột lặp thông tin trong bảng chạy tay, giữ các cột giải thích nguyên nhân cập nhật.

Không nên chuyển các lập luận nối thuật toán với lý thuyết vào ghi chú diễn giả để giải quyết mật độ.

Tôi chưa có bản HTML, SVG thực tế và kết quả chạy `deck_lint.py`. Vì vậy, các nhận xét về bố cục là đánh giá ở mức storyboard, chưa phải xác nhận kỹ thuật rằng bản dựng đạt toàn bộ trần.

---

## 8. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ có một lượt sửa storyboard trước khi dựng, tôi đề nghị ưu tiên theo thứ tự sau.

1. **`L07-5-05`, `L07-3-08`, `L07-4-04`, `L07-5-00`, `L07-6-00`** — Sửa phạm vi phát biểu, giả thiết còn thiếu và sự phân biệt gradient với bán gradient.
2. **`L07-1-04`–`L07-1-07`** — Cho sinh viên nhìn thấy ngay từ đầu hai bài toán, hai lượt chung và lý do cần đánh giá sai số.
3. **`L07-2-04`, `L07-2-08`, `L07-2-13`** — Nối phân bố ghé với cập nhật mọi lần ghé và nối chứng minh với listing.
4. **`L07-3-05`–`L07-3-09`** — Phân biệt chạy tay với hội tụ, giải nghĩa từng số trong hệ TD và cho thấy hai đường đi trên hình phép chiếu.
5. **`L07-4-09`, `L07-5-01`, `L07-5-04`** — Dùng lại kết quả TD trên cặp để giải thích điểm dừng của hai thuật toán điều khiển.
6. **`L07-5-05`–`L07-5-09`, `L07-6-04`, `L07-6-05`** — Làm rõ vai trò phản ví dụ, chốt câu trả lời có điều kiện và thêm câu vận dụng.
7. **`storyboard-chung.md` §1–2, `storyboard-cac-mach.md` §4–9** — Đồng bộ mã trang, nguồn bài tập, khung khái niệm và mật độ.

Điểm đáng giữ nhất là **cùng một dữ liệu, thay mục tiêu, quan sát sự khác nhau**. Sau khi sửa các đoạn nối trên, sinh viên có thể dùng chính cách so sánh đó để kể lại toàn bộ bài.

## Câu hỏi cho tác giả

Các câu hỏi dưới đây **không tính vào điểm trừ** vì liên quan đến giới hạn cố định hoặc cách áp dụng những giới hạn này.

- **`L07-2-10`, `L07-3-05`, `L07-4-07`, `L07-5-03`, `L07-6-02`, `L07-6-03` — TB11.** Với bảng chạy tay và bảng tổng kết, các biểu thức toán trong ô dữ liệu có được tính vào trần bốn ký hiệu nội dòng theo đúng cách tính đối với câu văn hay không? Nếu tính toàn bộ, rất khó giữ bảng chạy tay đủ dữ kiện và đúng chức năng trong một trang. Tôi không trừ điểm riêng đối với phần xung đột này ở các bảng.
- **`L07-5-10`, `L07-5-11` — TB25.** Tôi đang hiểu mảnh hai trạng thái là phản ví dụ bắt buộc của bài và bài tổng hợp khai thác chính phản ví dụ ấy được phép tính tay. Nếu quy tắc một ví dụ tính tay còn áp dụng cả với lời giải bài tổng hợp bắt buộc, hai yêu cầu này cần được xác định phạm vi chung. Tôi không trừ điểm vì giữ phản ví dụ và lời giải.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy rõ vấn đề chung nhưng phải tới `L07-4-01` mới hiểu đầy đủ đầu ra của bài toán điều khiển. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được bốn thuật toán và lý do thay mục tiêu, còn phải tự nối cách học trên cặp với điểm dừng ở `L07-4-09`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Hai vòng chính và cải tiến đúng khung, còn lệch trình tự ở mở đầu, phi ví dụ, đánh giá và đoạn chuyển `L07-5-04` sang `L07-5-05`. |
| Trực quan hóa | 8 | Mốc 8. Hình lan cập nhật, thời điểm có mục tiêu và phép chiếu mang ý chính, nhưng quá trình tìm điểm dừng điều khiển vẫn chủ yếu là bảng kết quả. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Các lượt chạy tay đúng và nhất quán, còn thiếu đường tính các thành phần của hệ TD tại `L07-3-06` và các nghiệm điều khiển. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7. Có ý tưởng chứng minh cho các kết quả lớn nhưng thiếu cầu nối với thuật toán thực chạy và còn sót giả thiết thiết yếu tại `L07-5-05`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Các listing và lượt chạy khớp khá chặt, còn thiếu giải thích vì sao cập nhật mọi lần ghé thực hiện đúng trọng số của mục tiêu ở `L07-2-08`. |
