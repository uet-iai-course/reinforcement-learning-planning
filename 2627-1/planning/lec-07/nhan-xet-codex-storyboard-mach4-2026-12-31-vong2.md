# Nhận xét của Codex: storyboard mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 15 trang (L07-4-00, L07-4-11, L04-4-01, L04-4-03, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-09, L07-5-04, L07-4-06, L07-4-07, L07-4-05, L07-4-08, L07-4-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard Bài 07 – Mạch 4 sau chỉnh sửa

**Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính**
Phạm vi `L07-4-00`–`L07-4-11` · 12 trang · 22 phút

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và mô tả hình dự kiến của mạch 4. Những kiến thức đã học ở Bài 05–06 được xem là kiến thức tiên quyết.

### 1.1. Ý đồ của phần này

Em đã biết học giá trị của một trạng thái, nhưng khi không biết mô hình môi trường, giá trị ấy chưa cho em biết nên chọn hành động nào. Em cần học giá trị của từng hành động và dùng các giá trị đó để ra quyết định.

Phần này đi từ cách biểu diễn giá trị hành động bằng tham số dùng chung, qua giới hạn của cách biểu diễn ấy, tới cách học bằng Sarsa bán gradient và kiểm tra xem chính sách thu được có nhất quán với kết quả học hay không.

### 1.2. Các phương pháp và thuật toán

#### Biểu diễn giá trị hành động tuyến tính — `L07-4-01`–`L07-4-04`

**Ý tưởng.** Mỗi hành động có một nhóm tham số riêng, còn các trạng thái dùng chung nhóm tham số của hành động đó.

Em thực hiện như sau.

1. Quan sát trạng thái của xe và lấy mức nóng của trạng thái ấy.
2. Xét lần lượt hành động chậm và hành động nhanh.
3. Đặt mức nóng vào vị trí dành cho hành động đang xét, điền số không vào vị trí còn lại.
4. Nhân với các tham số tương ứng rồi cộng lại để có giá trị hành động.
5. So sánh hai giá trị để chọn hành động tốt hơn. Nếu bằng nhau thì chọn đều.

Ví dụ, khi hệ số chậm bằng 1 và hệ số nhanh bằng −1, ở Mát em được hai giá trị 1 và −1. Ở Nóng em được 2 và −2. Cả hai trạng thái đều ưu tiên đi chậm.

Cách này giải quyết được việc chọn hành động khi không biết mô hình vì em có thể so sánh trực tiếp hai giá trị.

So với bảng của Bài 06, hai trạng thái dùng chung tham số nên học ở một trạng thái cũng làm thay đổi giá trị ở trạng thái kia.

Em còn nhận ra một giới hạn. Với đặc trưng này, em không thể vừa chọn nhanh ở Mát vừa chọn chậm ở Nóng, dù đó là chính sách tối ưu.

**Điều chưa kể lại được.** Vì sao đặc trưng chỉ thị của cặp biến chính xác cập nhật Sarsa bán gradient thành cập nhật một ô của bảng — không rút ra được từ trang chiếu `L07-4-02`, `L07-4-05`.

#### Chọn hành động ε-tham lam — `L07-4-06`–`L07-4-08`

**Ý tưởng.** Tác tử thường chọn hành động có giá trị cao nhất và dành một phần cơ hội để thăm dò.

Em tính giá trị của mọi hành động. Khi đến lượt thăm dò, em chọn đều giữa các hành động. Trong phần còn lại, em chọn hành động có giá trị cao nhất và chia đều nếu có nhiều hành động đồng hạng.

Với xác suất thăm dò bằng một nửa và hai hành động, nếu chậm đang tốt hơn thì chậm được chọn ba phần tư số lần, nhanh được chọn một phần tư số lần.

Nhờ vậy, hai lượt xe đua đã ghi vẫn có thể xảy ra trong quá trình học, kể cả khi một hành động đang được đánh giá thấp hơn.

Quy tắc chọn hành động vẫn là quy tắc của Bài 06. Điểm thay đổi nằm ở cách tính các giá trị đem ra so sánh.

#### Sarsa bán gradient — `L07-4-05`–`L07-4-08`

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị của hành động thực sự được chọn tiếp theo để sửa ước lượng của hành động vừa thực hiện.

Em chạy thuật toán như sau.

1. Khởi tạo các tham số bằng không.
2. Bắt đầu một lượt, quan sát trạng thái đầu và chọn hành động có thăm dò.
3. Thực hiện hành động, nhận phần thưởng và quan sát trạng thái kế tiếp.
4. Nếu lượt chưa kết thúc, chọn trước hành động tiếp theo bằng các tham số hiện tại.
5. Tính mục tiêu từ phần thưởng vừa nhận và giá trị đã chiết khấu của hành động vừa chọn. Nếu lượt kết thúc, chỉ dùng phần thưởng.
6. So sánh mục tiêu với giá trị ước lượng của hành động vừa thực hiện.
7. Giữ mục tiêu cố định, điều chỉnh tham số theo sai số, bước học và đặc trưng của cặp vừa trải qua.
8. Nếu lượt tiếp tục, thực hiện đúng hành động đã chọn trước khi cập nhật. Nếu sang lượt mới, giữ lại tham số đã học.
9. Sau số lượt quy định, trả về các tham số.

Ở lần cập nhật đầu tiên, xe đi nhanh tại Mát, được thưởng 2 và đến Nóng. Hành động tiếp theo là chậm. Giá trị ước lượng ban đầu đều bằng không nên mục tiêu và sai số đều bằng 2.

Hệ số nhanh tăng lên một nửa. Giá trị đi nhanh ở Mát tăng lên một nửa, còn ở Nóng tăng lên 1. Hai giá trị đi chậm giữ nguyên.

Điều này có ích vì một lần quan sát giúp sửa nhiều ước lượng có liên quan.

Em cũng hiểu tại sao phải chọn trước rồi dùng lại hành động. Ở lượt thứ nhất, xe đã chọn nhanh tại Mát trước khi cập nhật hệ số chậm. Sau cập nhật, chậm trở thành hành động tốt hơn, nhưng xe vẫn phải thực hiện hành động nhanh đã chọn.

Khác với Sarsa dạng bảng, lần cập nhật này có thể làm thay đổi cả một cột giá trị. So với TD(0) bán gradient đã học, đối tượng được cập nhật bây giờ là cặp trạng thái–hành động.

Sau hai lượt, hệ số chậm bằng \(3/32\), hệ số nhanh bằng \(-5\). Chính sách tham lam chọn chậm ở cả hai trạng thái.

**Điều chưa kể lại được.** Vì sao cùng một bước học lại khiến giá trị ở Nóng được sửa hết sai số trong một lần cập nhật, còn ở Mát chỉ được sửa một phần — không rút ra được từ trang chiếu `L07-4-08`.

#### Kiểm tra điểm dừng nhất quán — `L07-4-09`–`L07-4-10`

**Ý tưởng.** Giả sử một chính sách tham lam, tìm điểm cố định TD tương ứng với hành vi có thăm dò, rồi kiểm tra chính sách tham lam thu được từ điểm ấy.

Em làm như sau.

1. Giả sử hành động tham lam là luôn chậm.
2. Tính xác suất lựa chọn hành động khi vẫn còn thăm dò.
3. Tìm điểm cố định TD của chính sách này.
4. So sánh hai hệ số tại điểm cố định.
5. Nếu kết quả vẫn ưu tiên chậm thì giả thiết ban đầu nhất quán.

Trường hợp chọn đều cho một điểm cố định lại ưu tiên chậm nên không nhất quán. Giả sử luôn nhanh cũng cho một điểm cố định ưu tiên chậm nên bị loại.

Em hiểu rằng tìm được một điểm nhất quán chưa đủ để khẳng định thuật toán sẽ hội tụ. Khi chính sách thay đổi theo tham số, thuật toán có thể dao động.

Tuy nhiên, em vẫn chưa giải thích được ba việc.

- Điểm cố định TD trong sơ đồ được tính từ những dữ liệu và phương trình nào — **không rút ra được từ trang chiếu `L07-4-09`**.
- Vì sao kết quả chạy hai lượt và điểm dừng có các hệ số rất khác nhau, dù đều cho chính sách tham lam luôn chậm — **không rút ra được từ trang chiếu `L07-4-07`, `L07-4-09`**.
- Sarsa đang ước lượng giá trị của chính sách luôn chậm hay chính sách vẫn có thăm dò, và vì sao cần học một mục tiêu khác ở mạch tiếp theo — **không rút ra được từ trang chiếu `L07-4-09`**.

#### Các phương pháp được nhắc tới

- `L07-4-03` cho em biết Sarsa và Q-learning được dùng để điều khiển Flappy Bird. Em đọc được kết quả thực nghiệm, nhưng chưa biết quy tắc cập nhật Q-learning bán gradient. Nội dung này được dành cho mạch sau.
- `L07-4-11` yêu cầu tự xây dựng Monte Carlo cho điều khiển. Cách thực hiện đầy đủ không rút ra được từ trang chiếu này. Đây là phần sinh viên phải tự vận dụng theo yêu cầu bài tập, nên không tính là thiếu sót.

### 1.3. Các công thức chính

#### `L07-4-01` — Giá trị hành động và gradient

\[
\hat q(s,a,w)=w^\top x(s,a),
\qquad
\nabla_w\hat q(s,a,w)=x(s,a).
\]

- \(s\) là trạng thái đang xét, \(a\) là hành động cần đánh giá.
- \(x(s,a)\) mô tả cặp đó bằng các con số.
- \(w\) chứa các hệ số cần học.
- Tích vô hướng cho giá trị ước lượng của hành động.
- Gradient bằng vector đặc trưng, cho biết những thành phần của tham số tham gia vào việc sửa giá trị.

Em dùng kết quả thứ nhất để chọn hành động và kết quả thứ hai để cập nhật tham số.

#### `L07-4-02` — Đặc trưng cặp

\[
x(s,a)=e_a\otimes x(s).
\]

Em đọc được thao tác qua hình. Với hành động nhanh ở Nóng, mức nóng bằng 2 được đặt vào vị trí thứ hai, tạo thành \((0;2)\). Nhân với \((1;-1)\) cho giá trị \(-2\).

Em hiểu mục đích của các số không là ngăn tham số của hành động kia tham gia tính giá trị.

Ý nghĩa riêng của \(e_a\) và phép toán \(\otimes\) — **không rút ra được từ trang chiếu `L07-4-02`**. Em làm được theo mẫu hình nhưng chưa tự đọc trọn công thức tổng quát.

#### `L07-4-04` — Hiệu giá trị hai hành động

\[
\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)
=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Vế trái đo mức chênh lệch giữa đi nhanh và đi chậm. Vế phải lấy chênh lệch hai hệ số nhân với mức nóng.

Chênh lệch dương thì nhanh tốt hơn, âm thì chậm tốt hơn, bằng không thì đồng hạng.

Ở ví dụ trên, hai hiệu lần lượt là \(-2\) và \(-4\). Mức nóng đều dương nên độ lớn thay đổi nhưng thứ tự hai hành động được giữ nguyên.

Em dùng kết quả này để giải thích vì sao chính sách tối ưu của xe đua nằm ngoài lớp chính sách đang biểu diễn.

#### `L07-4-05`–`L07-4-07` — Mục tiêu và cập nhật Sarsa

\[
Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w).
\]

- \(R_{t+1}\) là phần thưởng vừa nhận.
- \(\gamma\) giảm trọng số của phần giá trị tương lai.
- \(\hat q(S_{t+1},A_{t+1},w)\) là giá trị ước lượng của hành động đã chọn ở trạng thái kế tiếp.
- \(Y_t\) là mục tiêu dùng để sửa ước lượng hiện tại.

\[
w\leftarrow w+\alpha
\underbrace{[Y_t-\hat q(S_t,A_t,w)]}_{\delta_t}
x(S_t,A_t).
\]

Sai số TD cho biết mục tiêu cao hay thấp hơn giá trị đang dự đoán và chênh lệch bao nhiêu. Bước học điều chỉnh mức sửa. Vector đặc trưng xác định thành phần nào được sửa và độ lớn tương ứng.

Ở lần đầu, phép trừ \(2-0\) cho sai số 2. Nhân với bước học một phần tư và đặc trưng \((0;1)\) cho độ tăng \((0;\tfrac12)\).

Ở lần kế tiếp, đặc trưng của hành động chậm tại Nóng có thành phần bằng 2, nên hệ số chậm tăng đến

\[
\tfrac14\cdot\tfrac54\cdot2=\tfrac58.
\]

Đến khi xe quá nhiệt, mục tiêu chỉ còn \(-10\). Giá trị đang dự đoán là 2 nên sai số bằng \(-12\).

Đây là nhóm công thức em có thể kể lại đầy đủ nhất.

#### `L07-4-08` — Chi phí và bước học

\[
O(dm),\qquad
\alpha x(\mathrm M)^2=\tfrac14,\qquad
\alpha x(\mathrm N)^2=1.
\]

Em hiểu rằng phải tính giá trị của các hành động trước khi chọn và đặc trưng lớn thì nên dùng bước học nhỏ hơn.

Em có thể tính lại hai kết quả bằng mức nóng 1 và 2. Tuy nhiên, đại lượng đang được nhân với bình phương mức nóng đo phần nào của quá trình cập nhật, và vì sao kết quả bằng 1 lại đặc biệt — **không rút ra được từ trang chiếu `L07-4-08`**.

Ý nghĩa chính xác của \(m\) trong công thức chi phí cũng chưa được phát biểu trên trang.

#### `L07-4-09`–`L07-4-10` — Các nghiệm TD

Em đọc được ba trường hợp.

- Giả sử tham lam luôn chậm cho nghiệm xấp xỉ \((1{,}019;-0{,}885)\).
- Hành vi chọn đều cho nghiệm \((\tfrac{67}{245};-\tfrac{571}{245})\).
- Giả sử tham lam luôn nhanh cho nghiệm xấp xỉ \((-0{,}323;-3{,}082)\).

Cả ba đều có hệ số chậm lớn hơn hệ số nhanh. Vì vậy, chỉ giả thiết đầu tiên cho lại đúng chính sách tham lam ban đầu.

Cách lập phương trình, phân bố dùng để lấy trung bình và đường tính ra các nghiệm — **không rút ra được từ trang chiếu `L07-4-09`, `L07-4-10`**.

---

## 2. Nhận xét tổng thể về bản sau chỉnh sửa

**Bản sửa tiến bộ rõ nhất ở phần trực giác của thuật toán.** Hình đặc trưng cặp, hình trước–sau cập nhật và mũi tên dùng lại hành động đã chọn tạo thành một chuỗi giải thích có thể theo dõi được từ đầu đến cuối.

Bốn ưu tiên cao nhất của lần nhận xét trước được thực hiện ở các mức khác nhau.

- `L07-4-04` — Đã sửa đầy đủ trường hợp đồng hạng.
- `L07-4-05` — Đã thực hiện rất tốt đề xuất hiện phép trừ và minh họa sự lan truyền cập nhật.
- `L07-4-07` — Đã làm rõ việc chọn trước và thực hiện sau cập nhật. Còn có thể khai thác thêm một hàng quan trọng.
- `L07-4-09` — Đã cải thiện mạnh về hình, nhưng mới giải quyết phần kiểm tra tính nhất quán. Phần giải thích nguồn gốc và ý nghĩa của điểm dừng vẫn thiếu.

**Nút thắt hiện nay nằm ở đoạn chuyển từ chạy thuật toán sang đánh giá thuật toán.** Sinh viên đã có thể chạy đúng Sarsa, nhưng vẫn cần người giảng để giải thích Sarsa đang học giá trị của chính sách nào và tại sao có thể dùng kết quả TD của mạch 3.

So với lần chấm trước, nên giữ nguyên cấu trúc 12 trang và tập trung chỉnh nội dung tại chỗ. Deck đã đủ 72 trang.

## 3. Đối chiếu từng đề xuất của lần trước

### 3.1. Những đề xuất đã thực hiện tốt

**`L07-4-00`–`L07-4-01` — Ý đồ của mạch, Mạch dẫn dắt**

Bốn khóa kiến thức đã được rút gọn đúng hướng. Hình hai nhánh từ Mát diễn đạt được nhu cầu chuyển từ giá trị trạng thái sang giá trị hành động.

Việc che xác suất ở nhánh trên và đặt hai ô giá trị cạnh nhau ở nhánh dưới là lựa chọn tốt. Sinh viên nhìn thấy ngay thông tin nào còn thiếu khi chỉ có giá trị trạng thái.

Giữ nguyên trang tiêu đề mạch theo NT-RL-18.

**`L07-4-03` — Ý đồ của mạch, Trực quan hóa**

Đã thay các chi tiết đặc trưng kỹ thuật bằng hành động cụ thể của tác tử. Hình ba thanh ngang trực quan hơn một dòng số.

Các nhãn “100 lượt kiểm tra” và “một lần chạy” giúp giới hạn phạm vi kết luận thực nghiệm.

**`L07-4-04` — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh**

Đã bổ sung trường hợp đồng hạng và hàng đối chiếu với chính sách tối ưu. Hai hiệu \(-2,-4\) được lấy từ đúng bộ tham số của hình trước.

Đây là một trong những trang tốt nhất của bản sửa. Sinh viên có thể tự lập luận về giới hạn biểu diễn bằng một phép so sánh dấu.

**`L07-4-05` — Hiểu trực quan thuật toán, Trực quan hóa**

Đã thực hiện gần trọn đề xuất trước.

- Sai số TD hiện trực tiếp trong quy tắc cập nhật.
- Dòng thay số làm lộ phép trừ.
- Hình trước–sau cho thấy cả hai ô của cột nhanh thay đổi.
- Câu trực quan phân biệt hành động vừa thực hiện với hành động kế tiếp đã chọn.
- Chú giải nêu việc giữ mục tiêu cố định.

Việc dùng \(w=(1;-1)\) ở `L07-4-02` thay cho kết quả của lượt chạy tay là một điều chỉnh hợp lý. Hình biểu diễn đơn giản hơn và sinh viên vẫn phải tự tính kết quả ở `L07-4-07`.

**`L07-4-06` — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán**

Đã thêm đầy đủ những chỉnh sửa quan trọng về logic chương trình.

- Gán hành động rỗng khi kết thúc.
- Nêu số lượt, giới hạn số bước và lịch tham số.
- Nối hành động chọn trước với vị trí dùng lại.
- Chú thích quan hệ giữa \(e\) và \(\delta_t\).
- Chuyển chi phí sang trang cài đặt.

Cấu trúc hai cột với các hàm con có tên phù hợp để người học nhận ra phần được tái sử dụng từ Monte Carlo gradient.

**`L07-4-10`–`L07-4-11` — Mạch dẫn dắt**

Đã đổi câu hỏi sang kiểm tra tính nhất quán, tránh nhầm với việc chương trình dừng chạy. Bài tập xe leo núi có bối cảnh đủ nghĩa, giữ ba yêu cầu và không tiết lộ lời giải.

### 3.2. Những đề xuất mới thực hiện một phần

**`L07-4-02` — Đặc trưng cặp**

Đã có hình vector, thành phần hoạt động, nền nhạt cho số không và đường nối tham số dùng chung. Tuy nhiên, phần giải thích \(e_a\) vẫn nằm trong ghi chú diễn giả. Phi ví dụ được chọn chưa cô lập rõ một thuộc tính bị vi phạm.

**`L07-4-07` — Bảng chạy tay**

Đã có phép tính ở hàng \(t=1\), phép trừ ở hàng \(t=3\), chú thích chọn trước và các ô đổi được tô.

Hai cơ hội trực quan còn bỏ ngỏ là việc hành động được chọn có giá trị thấp hơn hành động tham lam ở hàng \(t=2\), và việc giữ tham số khi sang lượt thứ hai.

**`L07-4-08` — Bước học**

Đã dùng đúng phương án minh họa bằng hai giá trị \(\alpha x^2\) mà lần trước đề xuất. Tuy nhiên, trang vẫn thiếu câu giải thích đại lượng này có ý nghĩa gì đối với giá trị vừa cập nhật.

**`L07-4-09` — Điểm dừng**

Đã thay bảng bằng sơ đồ kiểm tra hai hàng, bổ sung phân biệt giữa tính nhất quán và hội tụ. Đây là cải thiện đáng kể.

Ba đề xuất quan trọng còn thiếu trên mặt trang gồm phương trình cập nhật trung bình, giả thiết theo chính sách trên chuỗi cặp và nhận xét chệch–phương sai. Ý nối sang Q-learning cũng chưa được diễn đạt trực tiếp.

### 3.3. Những đề xuất đã được xử lý ở storyboard chung

**`L07-1-06`–`L07-1-07` — Mạch dẫn dắt**

Hai thiếu sót được nêu ở lần trước đã được sửa ở cấp thiết kế.

- `L07-1-06` có hai hàng dự đoán và điều khiển.
- `L07-1-07` giới thiệu cả hai lượt bằng hai lớp hình.

Cách bố trí mới hợp lý hơn phương án đặt toàn bộ hai bài toán và dữ liệu xe đua lên cùng một trang.

## 4. Kiểm tra NT-RL-14 cho hai bài toán

Phần này đối chiếu `storyboard-chung.md`, `storyboard-mach.md` và `ghi-chu.md`. Ngoài mạch 4, tài liệu được cung cấp chủ yếu là bản đồ và ánh xạ trang, nên kết luận về các mạch khác giới hạn ở thiết kế dự kiến.

### 4.1. Mạch mở đầu

- `L07-1-01` có bìa không kèm câu luận điểm.
- `L07-1-02`–`L07-1-04` có tiên quyết, năm mục tiêu và sơ đồ hai bài toán.
- `L07-1-05` đặt giới hạn bảng tra và mốc thực tế Lunar Lander.
- `L07-1-06` giới thiệu hai bài toán.
- `L07-1-07` đặt ví dụ chung với mức nóng, chính sách chọn đều và hai lượt.
- `L07-1-08` có câu hỏi về sự lan truyền cập nhật.
- `L07-1-09` có ứng dụng và quy ước ghi nguồn.
- `L07-1-10` có câu hỏi trung tâm, đúng ngoại lệ NT11.

**Điểm cần kiểm khi dựng — `L07-1-05`–`L07-1-07`, Mạch dẫn dắt.** Bản đồ chung chưa cho phép xác nhận nguyên văn ba ý sau trên mặt trang.

- Bảng lưu riêng một số cho mỗi trạng thái hoặc mỗi cặp.
- Không gian trạng thái liên tục không thể được biểu diễn đầy đủ bằng bảng hữu hạn, và bảng không tự khái quát sang trạng thái chưa gặp.
- Ví dụ chung dùng \(\gamma=\tfrac12\).

Nên bảo đảm các ý này xuất hiện trực tiếp ở phần mở đầu. Tôi chưa tính đây là lỗi đã xác nhận vì thiếu bản chi tiết của mạch 1.

### 4.2. Kiểm tra lần lượt mười bước

#### 1. Bài toán

**Dự đoán** tại `L07-1-05`, `L07-1-06`.
**Điều khiển** tại `L07-1-06`, nhắc lại đầy đủ ở `L07-4-01`.

Đúng trình tự. Hình ở `L07-4-01` đã làm rõ nhu cầu chuyển bài toán.

#### 2. Ví dụ chung

**Dự đoán** tại `L07-1-07`.
**Điều khiển** tại `L07-4-02`.

Đúng TB25. Xe đua vẫn dùng mức nóng 1 và 2. Việc đặt đặc trưng trạng thái vào các khối hành động là sự mở rộng nhất quán của cùng biểu diễn.

#### 3. Ứng dụng thực tế có nguồn

**Dự đoán** tại `L07-1-09`.
**Điều khiển** tại `L07-4-03`.

Đúng vị trí. Ghi chú §1.3 và Tình huống 07.2 cung cấp căn cứ cho hai ứng dụng điều khiển.

#### 4. Tính chất của bài toán

**Dự đoán** tại `L07-2-01`–`L07-2-07`, đi qua đặc trưng tuyến tính, lan cập nhật, phân bố ghé, sai số giá trị và cực tiểu.

**Điều khiển** tại `L07-4-04`, chỉ ra giới hạn của lớp chính sách tham lam.

Đúng vai trò. Đặc biệt, việc đặt giới hạn biểu diễn trước thuật toán giúp tránh kỳ vọng rằng cứ học đủ lâu sẽ tìm được chính sách tối ưu.

#### 5. Ý tưởng kèm một cập nhật tính tay

- `L07-2-08` có \(G_0=\tfrac74\), \(w=\tfrac7{16}\).
- `L07-4-05` có \(Y_0=2\), \(w=(0;\tfrac12)\).

Đúng trình tự và đúng số. Hình ở mạch 4 đã làm rõ ý nghĩa của lần cập nhật đầu tiên.

#### 6. Thuật toán và chạy tay hiện dần

- `L07-2-09` → `L07-2-10`.
- `L07-4-06` → `L07-4-07`.

Đúng thứ tự liền nhau. Listing Sarsa có thủ tục con và số dòng nằm trong giới hạn quy định. Bảy hàng chạy tay hiện dần phù hợp với quá trình cập nhật.

#### 7. Cài đặt

- `L07-2-11`.
- `L07-4-08`.

Đúng vị trí, không có mã chương trình trên trang.

Phần Sarsa đã cải thiện chỉ dẫn về bước học. Còn thiếu ý nghĩa định lượng của hệ số tác động lên giá trị.

#### 8. Đánh giá

**Dự đoán** tại `L07-2-12`–`L07-2-14`, có kế hoạch trình bày điểm hội tụ, ý tưởng chứng minh, chi phí và sai số. Cần giữ rõ mục tiêu lợi tức không chệch và phương sai của phần lượt còn lại theo ghi chú §2.4.

**Điều khiển** tại `L07-4-08`–`L07-4-09`, có chi phí, điểm dừng, kiểm tra nhất quán và phân biệt chính sách cố định với chính sách thay đổi.

**Điểm trừ — `L07-4-08`–`L07-4-09`, Mạch dẫn dắt.** Vòng đầy đủ của Sarsa vẫn thiếu phần đánh giá chệch–phương sai trên mặt trang. Điều kiện để chuyển bảo đảm TD sang chuỗi cặp cũng chưa đủ rõ.

Nên phân phối lại nội dung giữa hai trang này như đề xuất ở mục 5.1 và 5.2 dưới đây.

#### 9. Cải tiến

**TD(0) bán gradient — `L07-3-01`–`L07-3-10`.**

Thiết kế đúng vòng rút gọn.

- Giới hạn có số của Monte Carlo là phải chờ hết bốn bước.
- Có mục tiêu TD và một cập nhật tính tay.
- Có dòng thay đổi, chạy lại cùng hai lượt.
- Có điểm cố định, phương trình \(\mathbf Aw=\mathbf c\), hội tụ và so sánh sai số.

Tôi tính lại được tỉ số

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}.
\]

Việc dành kết quả này cho lời giải `L07-3-11` phù hợp với yêu cầu không trả lời trước câu hỏi.

**Q-learning bán gradient — `L07-5-01`–`L07-5-08`.**

Thiết kế đúng vòng rút gọn, có giới hạn của Sarsa bằng số, mục tiêu cực đại, dòng đổi, chạy tay, đánh giá, phản ví dụ phân kỳ và bộ ba bất ổn.

**Điểm trừ — `L07-4-09` → `L07-5-01`, Mạch dẫn dắt.** Bản đồ chung ghi rõ lý do cải tiến, nhưng mặt trang kết thúc mạch Sarsa chưa nói rõ giá trị được học thuộc chính sách còn thăm dò.

Nên đưa kết luận này lên `L07-4-09`. Khi đó, việc dùng mục tiêu cực đại ở `L07-5-01` có động cơ trực tiếp.

#### 10. Câu hỏi và bài tập

- `L07-2-15`–`L07-2-16`.
- `L07-3-11`–`L07-3-12`.
- `L07-4-10`–`L07-4-11`.
- `L07-5-09`–`L07-5-11`.

Đúng trình tự. Mỗi mạch nội dung có câu hỏi riêng. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.

Bài tập xe leo núi ở `L07-4-11` là bài vận dụng, không phát sinh thêm một ví dụ tính tay xuyên suốt.

### 4.3. Ranh giới kiến thức và các giả thiết

**`L07-2-02` — Quan hệ tổng quát–riêng.** Storyboard chung đã xác định đúng hai quan hệ với bảng tra và gộp trạng thái. Khi dựng, cần giữ nguyên cụm **“trường hợp riêng”** cho cả hai.

**`L07-3-02`–`L07-3-03` — Bán gradient.** Phải phân biệt việc giữ mục tiêu TD cố định khi lấy đạo hàm với việc tối ưu trực tiếp \(\overline{\mathrm{VE}}\). Hướng cập nhật TD không phải gradient của \(\overline{\mathrm{VE}}\).

**`L07-3-06`–`L07-3-10` — Hội tụ và sai số.** Giữ đúng điều kiện dữ liệu theo chính sách, \(\mu\) của chính sách đang đánh giá và các giả thiết của Định lý 07.19. Cận (9.14) chỉ phát biểu cho nhiệm vụ tiếp diễn với phân bố dừng. Xe đua theo lượt dùng tỉ số tính được.

**`L07-4-09` — Sarsa.** Có thể áp dụng kết quả TD tuyến tính trên chuỗi cặp khi giữ cố định chính sách sinh dữ liệu và thỏa các giả thiết tương ứng. Giữ cố định \(\varepsilon\) chưa đủ để suy ra chính sách cố định.

**`L07-5-04`–`L07-5-08` — Q-learning và phản ví dụ.** Storyboard chung đã xác định đúng rằng Q-learning bán gradient không có bảo đảm hội tụ tổng quát. Mệnh đề 07.28 trong ghi chú là phản ví dụ của **TD(0) bán gradient dự đoán khác chính sách**. Phải giữ đúng tên đối tượng này trên hình và khi trình bày hệ số \(9/8\).

Bộ ba bất ổn cho biết có nguy cơ phân kỳ. Sự hiện diện của cả ba yếu tố chưa đủ để kết luận mọi lần chạy đều phân kỳ.

Không thấy yêu cầu định nghĩa lại những kiến thức dạng bảng của Bài 05–06 trong phần mạch 4.

## 5. Những điểm cần sửa trước khi dựng trang

### 5.1. `L07-4-09` — Giải thích điểm dừng từ cập nhật trung bình

**Tiêu chí bị trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Đây vẫn là trang cần ưu tiên cao nhất.

Sơ đồ mới giúp sinh viên kiểm tra được một nghiệm đã cho. Tuy nhiên, khối “điểm cố định TD” đang thực hiện toàn bộ phần tính toán khó nhất mà chưa có lời giải thích.

Sinh viên vừa thấy

\[
w_{\text{sau hai lượt}}=(\tfrac3{32};-5),
\]

rồi gặp

\[
w_{\text{điểm cố định}}\approx(1{,}019;-0{,}885).
\]

Hai kết quả phục vụ hai câu hỏi khác nhau.

- Kết quả đầu thu được từ bảy lần cập nhật cụ thể với bước học hằng.
- Kết quả sau là nghiệm làm hướng cập nhật trung bình bằng không dưới một chính sách hành vi cố định giả định.

Sự phân biệt này nên xuất hiện trực tiếp trên hình.

#### Phương án bố trí trong chính trang hiện có

Giữ tiêu đề “Hội tụ: điểm dừng của Sarsa bán gradient”, giữ trần 40 âm tiết và sơ đồ hai hàng.

Thay câu mở hiện tại bằng:

> Khi chính sách cố định, Sarsa là TD(0) trên chuỗi cặp.

Đặt một công thức hiển thị dùng lại kiến thức mạch 3:

\[
\underbrace{\mathbb E_\mu[\delta_t x(S_t,A_t)]}
_{\text{hướng cập nhật trung bình}}
=\mathbf c-\mathbf Aw=0.
\]

Hình gồm hai hàng, mỗi hàng có bốn khối.

**Hàng trên**

- Giả sử tham lam luôn chậm.
- Hành vi chọn chậm \(3/4\), nhanh \(1/4\).
- Giải \(\mathbf Aw=\mathbf c\), được \((1{,}019;-0{,}885)\).
- So sánh \(1{,}019>-0{,}885\), cho lại luôn chậm.

Vẽ mũi tên khép kín và nhãn “nhất quán”.

**Hàng dưới**

- Giả sử đồng hạng.
- Hành vi chọn đều.
- Nghiệm xấp xỉ \((0{,}273;-2{,}331)\).
- So sánh hai hệ số, cho luôn chậm.

Vẽ mũi tên đứt và nhãn “không nhất quán”.

Nên sử dụng cùng cách biểu diễn thập phân ở hai hàng để giảm công sức so sánh. Phân số chính xác vẫn được giữ trong tài liệu nguồn.

Gắn nhãn ngắn “phân bố ghé cặp” cho \(\mu\). Đặt điều kiện \(\varepsilon=\tfrac12\) cạnh sơ đồ.

Hai câu kết có thể viết:

> Sarsa học chính sách còn thăm dò. Chính sách đổi có thể gây dao động.

Và giữ nhãn kết luận trên hình:

> Nhất quán chưa bảo đảm hội tụ.

Để bảo đảm đúng giả thiết, nhãn bên công thức có thể dẫn chiếu ngắn đến điều kiện TD theo chính sách đã nêu ở mạch 3. Khi dựng cần đếm cả nhãn dài theo NT-RL-20.

#### Vì sao cách này tốt hơn cho sinh viên?

Sinh viên có thể kể lại một lập luận ngắn.

> Khi giữ nguyên quy tắc chọn hành động, mỗi cặp trở thành một điểm trong chuỗi mà TD đang đánh giá. Vì thế có thể tìm nghiệm của hướng cập nhật trung bình. Sau đó phải kiểm tra nghiệm ấy có tạo ra đúng quy tắc chọn hành động ban đầu hay không.

Đây là ý tưởng chứng minh cần thiết cho kết quả chính, không cần đưa toàn bộ phép tính ma trận của Ví dụ 07.16 lên trang.

### 5.2. `L07-4-08` — Làm rõ tác động của bước học và hoàn tất phần đánh giá

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Hai số \(1/4\) và 1 đã được đưa lên trang, nhưng sinh viên chưa biết phải làm gì với chúng.

Từ quy tắc cập nhật tuyến tính, đối với chính cặp vừa trải qua:

\[
\hat q_{\mathrm{mới}}-\hat q_{\mathrm{cũ}}
=\alpha\lVert x(s,a)\rVert^2\delta_t.
\]

Vì vậy, hệ số \(\alpha\lVert x(s,a)\rVert^2\) cho biết phần sai số được sửa ở giá trị dự đoán hiện tại.

Đây là chỗ rất thích hợp để dùng hình thay cho lời giải thích dài.

**Hình đề xuất**

Hai thanh ngang có cùng chiều dài biểu thị toàn bộ sai số cần sửa.

- Mát — tô một phần tư thanh, ghi \(1/4\).
- Nóng — tô toàn bộ thanh, ghi \(1\).

Chú thích ngắn “Phần sai số được sửa”.

Ở hàng Nóng, gắn một ví dụ lấy từ chính lần cập nhật kết thúc lượt 1:

\[
\hat q(\mathrm N,\mathrm{nh})\colon
2\longrightarrow-10.
\]

Sinh viên sẽ thấy vì sao tham số nhanh trở thành \(-5\) và vì sao kết quả này lặp lại ở cuối lượt thứ hai.

#### Phân phối lại bốn mục trên trang

Hai quy tắc về đồng hạng và kết thúc đã có ở `L07-4-04`, `L07-4-06`. Có thể tận dụng phần trùng lặp để hoàn thiện đánh giá.

Đề xuất bốn mục:

- Với \(m\) hành động, chi phí mỗi chuyển là \(O(dm)\).
- Đặc trưng lớn cần bước học nhỏ hơn.
- Ước lượng kế tiếp sai có thể gây chệch.
- Phương sai đến từ một chuyển và hành động kế.

Giữ hình hai thanh bên dưới.

Cách này vẫn nằm trong bốn mục danh sách, không thêm mã và không khẳng định phương sai của Sarsa luôn nhỏ hơn mọi phương pháp khác. Khi dựng cần đo lại tổng âm tiết cùng nhãn hình.

### 5.3. `L07-4-02` — Hoàn thiện định nghĩa và phi ví dụ

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Hình hiện tại đã đủ tốt để dạy thao tác ghép khối. Vấn đề còn lại là quan hệ giữa định nghĩa tổng quát và trường hợp đang xét.

#### Giải thích ký hiệu ngay trên hình

Đặt hai nhãn nhỏ ở đầu hai cột:

- Chậm — \(e_{\mathrm{ch}}=(1;0)\).
- Nhanh — \(e_{\mathrm{nh}}=(0;1)\).

Có thể minh họa ngay dưới hàng Nóng:

\[
(0;1)\otimes2=(0;2).
\]

Một ví dụ này giúp sinh viên đọc được cả ký hiệu lẫn thao tác mà không cần học thêm một định nghĩa riêng về tích Kronecker.

#### Sửa phi ví dụ

Câu hiện tại cho rằng \(x(s,a)=x(s)\) không là đặc trưng cặp.

Cách viết này dễ dẫn đến hai vấn đề.

- Hàm đặc trưng bỏ qua hành động vẫn có thể được xem là một hàm đặc trưng trên miền các cặp trong nghĩa tổng quát.
- Trong ví dụ hiện tại, chuyển từ vector hai thành phần sang một số đồng thời làm thay đổi kích thước biểu diễn, nên chưa cô lập được thuộc tính “khối khác bằng không”.

Nên trở lại phương án đối chiếu trực tiếp đã đề xuất lần trước.

Cùng cặp **Nóng, nhanh**, đặt cạnh nhau:

- Đúng — \((0;2)\).
- Sai — \((1;2)\).

Giữ nguyên số 2 ở khối nhanh. Khoanh thành phần 1 thừa ở khối chậm.

Phi ví dụ này vi phạm đúng một thuộc tính của cách xếp khối.

#### Nêu rõ trường hợp riêng

Thay câu “Chỉ thị cặp cho lại bảng \(Q\)” bằng:

> Bảng \(Q\) là trường hợp riêng với đặc trưng chỉ thị của cặp.

Đây cũng là cách tuân thủ trực tiếp yêu cầu dùng chữ “trường hợp riêng”.

Có thể chuyển phi ví dụ hoàn toàn sang hình để dành mật độ cho câu này.

### 5.4. `L07-4-04` — Khép kín lập luận về dấu và đặt tên chính sách

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Bản sửa đã đưa ra đúng ba trường hợp. Tuy nhiên, câu giải thích hiện tại mới nói hai trạng thái cùng có một hành động thắng.

Điều kiện làm kết luận ấy đúng là đặc trưng mức nóng dương ở cả hai trạng thái.

Đề xuất thay phần diễn giải bằng:

> Mức nóng dương giữ nguyên thứ tự hai hành động. Khi đồng hạng, chính sách chọn đều.

Trên hình, đặt ký hiệu chính sách ngay cạnh từng hàng.

- \(\pi_{\mathrm{ch}}\) — chậm ở cả hai trạng thái.
- \(\pi_{\mathrm{nh}}\) — nhanh ở cả hai trạng thái.
- \(\pi_{\mathrm{đều}}\) — chọn đều.
- \(\pi_1\) — nhanh ở Mát, chậm ở Nóng.

Hiện mô tả hình chưa ghi rõ hai ký hiệu đầu, trong khi `storyboard-chung.md` §1.8 dự kiến chúng được giới thiệu tại đây.

Đặt tên ngay trên hình giúp sinh viên đọc được các trang `L07-4-07`, `L07-4-09` và `L07-4-10` mà không cần đoán từ chữ viết tắt.

### 5.5. `L07-4-05`–`L07-4-06` — Kết nối đặc trưng chỉ thị với Sarsa dạng bảng

**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Khóa mạch đã nói “Sarsa dạng bảng là trường hợp riêng”. `L07-4-02` cho biết quan hệ giữa đặc trưng chỉ thị và bảng giá trị. Tuy nhiên, kết luận về thuật toán vẫn nằm ở ghi chú diễn giả.

Sinh viên cần thấy thêm một mắt xích ngắn.

Khi đặc trưng chỉ thị của cặp chỉ có một thành phần khác không, phép cộng vector trong cập nhật chỉ sửa đúng một tham số.

Có thể thay câu nối “Hai dòng tô khác Bài 06” ở `L07-4-06` bằng:

> Với chỉ thị cặp, cập nhật chỉ đổi một ô như Sarsa dạng bảng.

Hai dòng thay đổi vẫn được tô trong listing nên không mất thông tin.

Ngoài ra, `storyboard-chung.md` §1.7 và `L07-4-05` đang mô tả khác nhau về hai nhãn dưới công thức trung tâm.

- Bản chung đánh dấu phần thưởng và giá trị kế tiếp.
- Bản chi tiết đánh dấu giá trị kế tiếp và sai số TD.

Nên thống nhất theo bản chi tiết của mạch 4. Cách này làm nổi bật đúng hai đại lượng người học dễ nhầm.

### 5.6. `L07-4-07` — Khai thác hàng chạy tay dẫn trực tiếp sang Q-learning

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Mạch dẫn dắt.**

Bảng hiện dần đã tốt hơn đáng kể. Tôi đề xuất giữ nguyên bảy hàng và tám lần bấm, bổ sung thông tin bằng cách thay nội dung trong ô.

#### Lượt 1, \(t=1\)

Ô tham số mới hiện chỉ ghi phép tính của hệ số chậm. Điều đó làm mất hình dạng vector trong đúng hàng mà sinh viên cần so sánh hai hệ số.

Nên hiển thị:

\[
(\underbrace{\tfrac14\cdot\tfrac54\cdot2}_{5/8};\tfrac12).
\]

Tô thành phần chậm. Dùng đường nối từ hành động nhanh đã chọn trong bộ năm đến hành động thực hiện ở hàng tiếp theo.

Sinh viên nhìn thấy đồng thời việc chậm đã vượt nhanh và việc nhanh vẫn được thực hiện.

#### Lượt 1, \(t=2\)

Đây là hàng đáng khai thác nhất để chuẩn bị cho mạch 5.

Ở Nóng, trước cập nhật:

\[
\hat q(\mathrm N,\mathrm{ch})=\tfrac54,\qquad
\hat q(\mathrm N,\mathrm{nh})=1.
\]

Xe đã chọn nhanh, nên mục tiêu Sarsa dùng 1.

Có thể đặt trong ô mục tiêu một hình nhỏ gồm hai giá trị, viền đậm giá trị 1 và nối nó tới phép tính

\[
2+\tfrac12\cdot1=\tfrac52.
\]

Chưa cần đưa kết quả của Q-learning lên đây. Sang `L07-5-01`, chỉ cần chuyển viền sang \(5/4\), sinh viên sẽ hiểu ngay vì sao mục tiêu đổi thành \(21/8\).

#### Đầu lượt 2

Dùng đường nối nhẹ từ ô \(w\) cuối lượt 1 sang hàng đầu lượt 2 để thể hiện việc giữ tham số.

Cả ba điều chỉnh đều dùng lại bảng hiện có và không tạo thêm ví dụ.

### 5.7. `L07-4-03` — Làm chính xác đại lượng trên biểu đồ

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán.**

Ba thanh số liệu phù hợp với Tình huống 07.2 của ghi chú. Tuy nhiên, nhãn trục “số ống” chưa cho biết đây là giá trị trung bình.

Nên đổi thành:

> Số ống trung bình

Giữ hai nhãn “100 lượt kiểm tra” và “một lần chạy”. Nếu bố cục cho phép, đổi nhãn thứ hai thành “một lần huấn luyện”.

Nguồn tương ứng trong ghi chú là İpek và cộng sự (2008), dẫn theo Sutton và Barto (2018), §16.4, cùng notebook Flappy Bird của Tình huống 07.2.

Không cần đưa thông số Fourier hay kích thước vector trở lại trang này.

### 5.8. `L07-4-10` — Cho lời giải tự giải thích bằng hai con số

**Tiêu chí bị trừ — Liên kết ví dụ–toán.**

Câu hỏi đã đúng về nội dung. Phần lời giải hiện chuyển ngay sang bất đẳng thức ký hiệu.

Có thể thay bằng phép so sánh trực tiếp:

\[
-0{,}323>-3{,}082
\quad\Longrightarrow\quad
\pi_{\mathrm{ch}}\ne\pi_{\mathrm{nh}}.
\]

> **Lời giải:** B. Nghiệm ưu tiên chậm, trái với giả thiết luôn nhanh.

Chỉ cần hiện phép so sánh sau khi sinh viên đã chọn đáp án. Cách này giữ tính chất câu hỏi vận dụng và giúp sinh viên nhận ra hai số âm vẫn phải được so sánh theo đúng thứ tự.

## 6. Kiểm tra độc lập các kết quả tính toán

Tôi đã tính lại bằng số hữu tỉ từ dữ liệu xe đua trong `ghi-chu.md`, bao gồm cả ba chính sách hành vi dùng để kiểm tra tính nhất quán.

### 6.1. Đặc trưng và cập nhật

**`L07-4-02`, `L07-4-04`**

Với \(w=(1;-1)\), bốn giá trị theo thứ tự Mát–chậm, Mát–nhanh, Nóng–chậm, Nóng–nhanh là

\[
(1;-1;2;-2).
\]

Hai hiệu nhanh trừ chậm bằng \(-2\) và \(-4\). Đúng.

**`L07-4-05`, `L07-4-07`**

Cả bảy hàng đều đúng. Dãy mục tiêu là

\[
2,\quad \tfrac54,\quad \tfrac52,\quad -10,
\quad-\tfrac32,\quad-3,\quad-10.
\]

Dãy sai số TD tương ứng là

\[
2,\quad\tfrac54,\quad2,\quad-12,
\quad-\tfrac{17}8,\quad2,\quad-1.
\]

Các tham số sau từng cập nhật:

- Lượt 1 — \((0;\tfrac12)\), \((\tfrac58;\tfrac12)\), \((\tfrac58;1)\), \((\tfrac58;-5)\).
- Lượt 2 — \((\tfrac3{32};-5)\), \((\tfrac3{32};-\tfrac92)\), \((\tfrac3{32};-5)\).

Kết luận tham lam luôn chậm là chính xác.

### 6.2. Ba điểm cố định TD

**`L07-4-09` — Giả sử tham lam luôn chậm.**

Với xác suất chọn chậm bằng \(3/4\), phân bố ghé cặp là

\[
\mu=\left(\tfrac58;\tfrac5{24};\tfrac18;\tfrac1{24}\right).
\]

Tính từ chuyển trạng thái và phần thưởng của xe đua được

\[
\mathbf A=
\begin{pmatrix}
3/4&-1/8\\
-15/128&43/128
\end{pmatrix},
\qquad
\mathbf c=
\begin{pmatrix}7/8\\-5/12\end{pmatrix}.
\]

Nghiệm là

\[
w=\left(\tfrac{743}{729};-\tfrac{215}{243}\right)
\approx(1{,}019;-0{,}885).
\]

Nhất quán. Đúng với storyboard.

**`L07-4-09` — Hành vi chọn đều.**

Nghiệm là

\[
w=\left(\tfrac{67}{245};-\tfrac{571}{245}\right)
\approx(0{,}273;-2{,}331).
\]

Chính sách tham lam thu được là luôn chậm, nên không nhất quán với giả thiết đồng hạng. Đúng.

**`L07-4-10` — Giả sử tham lam luôn nhanh.**

Với xác suất chọn chậm bằng \(1/4\), nghiệm là

\[
w=\left(-\tfrac{1283}{3971};-\tfrac{12239}{3971}\right)
\approx(-0{,}323;-3{,}082).
\]

Chính sách tham lam thu được vẫn là luôn chậm. Đáp án B đúng.

### 6.3. Phép đối chiếu với mạch 5

**`L07-4-07` → `L07-5-01`**

Tại lượt 1, \(t=2\), hai mục tiêu là

\[
Y_{\mathrm{Sarsa}}=2+\tfrac12\cdot1=\tfrac52,
\]

\[
Y_{\mathrm{Q-learning}}
=2+\tfrac12\max(\tfrac54,1)=\tfrac{21}8.
\]

Cập nhật Q-learning tương ứng cho \(w=(\tfrac58;\tfrac{33}{32})\), đúng với storyboard chung.

**Kết luận kiểm toán số liệu:** Không phát hiện lỗi số học trong các trang của mạch 4. Vấn đề còn lại chủ yếu nằm ở khả năng giải thích nguồn gốc và ý nghĩa của các số.

## 7. Mật độ, văn phong và tính khả thi khi dựng

### 7.1. Những trang cần giảm số biểu thức nội dòng

**Tiêu chí bị trừ — Mạch dẫn dắt, Trực quan hóa.**

Theo cách đếm từng biểu thức KaTeX nội dòng độc lập trong phần chữ của bản thảo, có các trường hợp sau.

- **`L07-4-02`** có ít nhất năm biểu thức nội dòng nếu giữ nguyên công thức định nghĩa, hai ký hiệu trong câu giải thích, công thức phi ví dụ và \(Q\). Chuyển công thức định nghĩa sang hiển thị và đưa phi ví dụ vào hình.
- **`L07-4-06`** có sáu biểu thức ở phần đầu vào, đầu ra và câu nhắc lại. Có thể viết số lượt, giới hạn bước bằng lời và để ký hiệu tương ứng trong chữ ký thủ tục. Gom lịch bước học và thăm dò vào một biểu thức.
- **`L07-4-07`** có ba biểu thức trong dòng dữ kiện và hai biểu thức trong kết luận. Chuyển dữ kiện thành một dòng công thức hiển thị.
- **`L07-4-10`** có sáu biểu thức nếu tính cả phương án nhiễu và lời giải. Đưa phép so sánh hai nghiệm sang công thức hiển thị như đề xuất ở mục 5.8.

Các sửa đổi trên không cần thu nhỏ chữ hoặc tăng số trang.

### 7.2. Văn phong và tên gọi

**Tiêu chí bị trừ — Ý đồ của mạch, Liên kết ví dụ–toán.**

- `L07-4-00` — Khóa “giá trị hành động chọn được hành động không cần mô hình” hơi khó đọc. Có thể sửa thành “giá trị hành động cho phép chọn mà không cần mô hình”.
- `L07-4-02` — Giải thích \(e_a\) bằng hình ngay khi xuất hiện.
- `L07-4-04` — Gắn tên \(\pi_{\mathrm{ch}},\pi_{\mathrm{nh}}\) vào hai hàng tương ứng.
- `L07-4-08` — Nêu \(m\) là số hành động ngay trong câu chi phí. Viết rõ “Mỗi bước chuyển” thay cho “Mỗi chuyển”.
- `L07-4-09` — Cụm “\(\pi\) cố định: như TD(0)” quá ngắn để người học biết điều kiện nào của TD được kế thừa. Thay bằng câu đủ nghĩa về TD trên chuỗi cặp.

Không phát hiện mã trang hoặc huy hiệu số được yêu cầu đưa lên mặt trang. Các số dòng trong listing phục vụ việc theo dõi thuật toán và phù hợp với quy ước.

### 7.3. Những giới hạn chưa thể kiểm chứng

Storyboard chung xác định sáu mạch, 72 trang và 120 phút. Mạch 4 có 12 trang trong 22 phút.

Chưa có HTML, SVG hoàn chỉnh hoặc kết quả chạy `deck_lint.py` trong bộ tài liệu được cung cấp. Vì vậy, tôi chưa thể xác nhận số âm tiết cuối cùng sau khi cộng nhãn hình, trung vị toàn deck, độ rộng thực tế của listing hay khả năng đọc bảng khi trình chiếu.

Ngoài các biểu thức nội dòng có thể đếm trực tiếp ở trên, tôi không tính các rủi ro bố cục chưa được kiểm chứng thành lỗi đã xảy ra.

## 8. Thứ tự ưu tiên chỉnh sửa

**Ưu tiên cao nhất**

1. `L07-4-09` — Nối điểm cố định với phương trình cập nhật trung bình, phân bố ghé cặp và chính sách còn thăm dò.
2. `L07-4-08` — Giải thích phần sai số được sửa bằng hai thanh trực quan, bổ sung chệch–phương sai.
3. `L07-4-02` — Hoàn thiện phi ví dụ vi phạm đúng một thuộc tính, giải thích vector đơn vị và nói rõ trường hợp riêng.
4. `L07-4-07` — Cho thấy vì sao Sarsa chọn giá trị 1 dù giá trị \(5/4\) đang lớn hơn.

**Ưu tiên tiếp theo**

5. `L07-4-04` — Đưa tính dương của mức nóng và tên các chính sách vào hình.
6. `L07-4-06` — Nối đặc trưng chỉ thị với cập nhật đúng một ô.
7. `L07-4-03`, `L07-4-10` — Chỉnh nhãn trung bình và lời giải bằng số.
8. `L07-4-02`, `L07-4-06`, `L07-4-07`, `L07-4-10` — Giảm số biểu thức nội dòng.

Sau các sửa đổi này, mục tiêu nên hướng tới là sinh viên tự kể được đoạn kết sau:

> Sarsa chọn hành động có thăm dò và dùng chính hành động đã chọn để tính mục tiêu. Vì vậy, khi cố định hành vi, Sarsa đánh giá hành vi ấy bằng TD trên các cặp. Khi hành vi phụ thuộc vào tham số, nghiệm TD còn phải cho lại chính sách đã giả sử. Tính nhất quán chưa bảo đảm hội tụ. Muốn học giá trị của chính sách tham lam trong khi vẫn thăm dò, cần thay cách tính mục tiêu.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo cần phá vỡ luật cố định của học phần mới sửa được.

Các đề xuất đều thực hiện được trong 12 trang hiện có của mạch 4. Tôi giữ nguyên quy định về trang tiêu đề mạch, trần 40 âm tiết của trang hội tụ có hình, việc không đưa lời giải bài tập thông thường lên mặt trang và vòng rút gọn của hai thuật toán cải tiến.

## 10. Bảng điểm

Điểm dành cho storyboard **sau lần chỉnh sửa hiện tại**, trước khi áp dụng các đề xuất mới. Bản sửa đã tiến bộ đáng kể về trực quan hóa và trình tự thuật toán. Các thiếu sót ở `L07-4-08`, `L07-4-09` vẫn khiến ba tiêu chí phụ thuộc trực tiếp vào phần kể lại của sinh viên chưa đạt mốc 9.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. `L07-4-01` đã làm rõ nhu cầu điều khiển, nhưng `L07-4-09` chưa giúp tự kể đầy đủ lý do cần đổi mục tiêu ở mạch sau. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. `L07-4-05`–`L07-4-07` cho phép tự chạy và giải thích Sarsa, còn ý nghĩa của bước học và điểm dừng cần người giảng nối thêm. |
| Mạch dẫn dắt | 8 | Mốc 8. Hai bài toán đã được giới thiệu đúng thứ tự, vòng Sarsa còn thiếu đánh giá chệch–phương sai và đoạn nối `L07-4-09` → `L07-5-01`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình hai nhánh, bảng trước–sau và vòng nhất quán đều mang ý chính, còn tác động của bước học tại `L07-4-08` chỉ được trình bày bằng công thức. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Bảy hàng chạy tay đúng và bám sát công thức, nhưng \(e_a\), hệ số \(\alpha x^2\) và nguồn gốc nghiệm TD tại `L07-4-09` chưa được giải thích đầy đủ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. `L07-4-04` đã có lập luận trực quan đủ ba trường hợp, còn `L07-4-09` thiếu lập luận chuyển từ TD theo chính sách sang chuỗi cặp. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Listing và lượt chạy đã khớp cả thứ tự chọn hành động lẫn cập nhật, còn thiếu liên hệ trực tiếp giữa đặc trưng chỉ thị và cập nhật một ô tại `L07-4-02`–`L07-4-06`. |
