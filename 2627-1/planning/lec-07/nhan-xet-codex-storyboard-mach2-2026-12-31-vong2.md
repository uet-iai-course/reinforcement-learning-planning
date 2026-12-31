# Nhận xét của Codex: storyboard mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 22 trang (L07-2-00, L07-2-16, L07-2-06, L07-2-07, L07-1-07, L07-2-01, L07-2-02, L07-2-03, L07-1-09, L07-2-04, L07-2-05, L07-2-14, L07-2-08, L07-2-11, L07-2-13, L07-3-07, L07-2-15, L07-1-04, L07-2-09, L07-2-10, L07-2-12, L07-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-2-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 07 — Mạch 2. Hàm giá trị tuyến tính và Monte Carlo gradient

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và mô tả hình dự kiến trong `storyboard-mach.md`. Em đã học các phương pháp dạng bảng ở Bài 05–06.*

### 1.1. Ý đồ của phần này

Em học cách dùng chung một số tham số để dự đoán giá trị của nhiều trạng thái. Vì sửa dự đoán ở một trạng thái có thể làm dự đoán ở trạng thái khác sai hơn, em cần một thước đo để chọn tham số tốt nhất, trong đó những trạng thái thường gặp có trọng số lớn hơn.

Phần này đi từ cách biểu diễn giá trị bằng đặc trưng, tìm tham số làm sai số nhỏ nhất, đến cách học tham số ấy từ các lượt thực tế bằng Monte Carlo gradient.

Riêng lý do **vì sao phải chấp nhận sai số ngay cả khi có vô hạn dữ liệu**, em phải ghép hình ở `L07-2-02`, hai giá trị thật ở `L07-2-03` và đáy parabol ở `L07-2-07` mới hiểu được. Kết luận này chưa được phát biểu trực tiếp ở đầu mạch.

### 1.2. Em hiểu các phương pháp như thế nào

#### Dự đoán bằng hàm giá trị tuyến tính — `L07-2-01`–`L07-2-03`

**Ý tưởng.** Mô tả mỗi trạng thái bằng các đặc trưng cố định rồi học những hệ số nhân với các đặc trưng ấy.

Em thực hiện như sau.

1. Chọn các đặc trưng mô tả trạng thái.
2. Gắn mỗi đặc trưng với một hệ số có thể học được.
3. Nhân từng đặc trưng với hệ số tương ứng rồi cộng lại để dự đoán giá trị.
4. Khi dự đoán sai, sửa các hệ số. Những trạng thái khác dùng chung các hệ số ấy cũng có thể thay đổi dự đoán.

Hình ba cột giúp em phân biệt ba cách biểu diễn.

- **Mức nóng.** Nóng luôn được dự đoán gấp đôi Mát. Chỉ phải học một hệ số.
- **Chỉ thị.** Mỗi trạng thái dùng một hệ số riêng, giống bảng tra đã học.
- **Gộp trạng thái.** Mát và Nóng cùng nhóm nên luôn nhận cùng một dự đoán.

Em hiểu cách dùng ít tham số có thể giúp học ở nhiều trạng thái cùng lúc. Em cũng thấy cái giá phải trả. Trong hình ở `L07-2-03`, cập nhật đầu tiên đưa Mát gần giá trị thật hơn nhưng đẩy Nóng ra xa hơn.

Vì sao hàm lấy giá trị lớn hơn giữa số không và dự đoán tuyến tính lại vi phạm tính tuyến tính chỉ từ việc gradient bằng không ở phía âm, em chưa giải thích trọn vẹn được. **Không rút ra được từ trang chiếu** `L07-2-02` nếu không tự bổ sung kiến thức về độ dốc ở phía dương.

#### Chọn tham số bằng cách cực tiểu hóa sai số giá trị — `L07-2-04`–`L07-2-07`

**Ý tưởng.** Khi không thể dự đoán đúng đồng thời mọi trạng thái, hãy chọn tham số làm cho bình phương sai số trung bình trên các bước nhỏ nhất.

Em làm theo trình tự sau.

1. Tính số lần trung bình một lượt ghé từng trạng thái.
2. Chia các số đó cho tổng số bước trung bình để thu được trọng số.
3. Tại mỗi trạng thái, lấy giá trị thật trừ dự đoán rồi bình phương.
4. Nhân từng bình phương sai số với trọng số tương ứng và cộng lại.
5. Tìm tham số làm tổng đó nhỏ nhất.

Trong ví dụ, Mát chiếm ba phần tư số bước nên được cân nặng hơn Nóng. Nếu cân đều, em sẽ coi sai số ở Nóng quan trọng hơn mức nó xuất hiện trong dữ liệu.

Em hiểu vì sao tham số tốt nhất lại âm dù Mát được ghé nhiều hơn. Hình ở `L07-2-07` cho thấy đóng góp âm của Nóng lớn hơn đóng góp dương của Mát.

So với cách biểu diễn ở phần trước, bây giờ em có tiêu chuẩn để lựa chọn giữa các dự đoán mà đặc trưng cho phép.

Tuy nhiên, cách suy ra công thức nghiệm cực tiểu từ công thức sai số **không rút ra được từ trang chiếu** `L07-2-07`. Em biết công thức nào cần dùng và biết kết quả, nhưng chưa biết vì sao công thức đó tìm được đáy.

#### Monte Carlo gradient — `L07-2-08`–`L07-2-14`

**Ý tưởng.** Dùng lợi tức quan sát được làm mục tiêu và sửa tham số sau mọi lần ghé để trạng thái thường gặp được cập nhật nhiều hơn.

Em có thể kể lại thuật toán mà không nhìn công thức.

1. Khởi tạo các hệ số bằng không.
2. Chạy chính sách để thu được một lượt. Nếu lượt bị cắt trước khi kết thúc thì bỏ lượt đó.
3. Đi ngược từ cuối lượt để tính lợi tức tại từng thời điểm.
4. Quay về đầu lượt và duyệt xuôi.
5. Tại mỗi lần ghé, dùng các hệ số hiện tại để dự đoán giá trị.
6. Lấy lợi tức trừ dự đoán để biết cần sửa theo chiều nào và sửa bao nhiêu.
7. Dùng đặc trưng của trạng thái và bước học để điều chỉnh các hệ số.
8. Dùng ngay các hệ số vừa sửa ở lần ghé tiếp theo.
9. Lặp lại qua nhiều lượt rồi trả về các hệ số đã học.

Thuật toán giải quyết được hai khó khăn. Em có thể lấy lợi tức từ dữ liệu thay cho giá trị thật chưa biết. Em cũng không phải tính trước trọng số của từng trạng thái vì trạng thái nào được ghé nhiều sẽ được cập nhật nhiều.

So với Monte Carlo dạng bảng, cách tính lợi tức vẫn như cũ. Phần thay đổi là cách ghi kết quả học vào các tham số dùng chung.

Em hiểu được vai trò của mọi lần ghé nhờ thanh tám ô ở `L07-2-08`. Tuy nhiên, còn ba điều em chưa tự giải thích được.

- **`L07-2-08` — Không rút ra được từ trang chiếu** vì sao lợi tức là mục tiêu không chệch cho giá trị thật và vì sao cập nhật này có hướng trung bình làm giảm sai số giá trị.
- **`L07-2-10`–`L07-2-12` — Không rút ra được từ trang chiếu** lời giải thích trực tiếp cho việc cả hai lượt đều kết thúc ở âm 5 trong khi định lý nói điểm tới gần âm 0,807. Em có thể nghi ngờ nguyên nhân là bước học sau khi đọc hai điều kiện tổng, nhưng phải tự nối hai trường hợp.
- **`L07-2-13` — Không rút ra được từ trang chiếu** vì sao phân tích giữ nguyên tham số trong lượt lại cho biết điều gì xảy ra với thuật toán vừa sửa tham số sau từng lần ghé. Trang cho biết sai khác có bậc hai nhưng chưa giải thích vì sao sai khác đó có thể kiểm soát được.

#### Monte Carlo gradient lần ghé đầu tiên — `L07-2-15`–`L07-2-16`

**Ý tưởng.** Trong mỗi lượt, chỉ dùng lần đầu gặp mỗi trạng thái để cập nhật.

Em vẫn tính lợi tức như trước. Khi duyệt xuôi, em ghi nhớ các trạng thái đã gặp và bỏ qua những lần gặp lại trong cùng lượt.

Điểm khác biệt là Mát dù xuất hiện nhiều lần cũng chỉ được cập nhật một lần. Trên xe đua, nếu mỗi lượt đều ghé cả Mát lẫn Nóng thì hai trạng thái có số lần cập nhật bằng nhau, nên thuật toán tìm tham số tốt nhất theo cách cân đều.

Em có thể suy ra điều kiện này từ đồ thị `L07-2-04` nếu nhận ra phải qua Nóng mới đến được trạng thái kết thúc. Đây là một nội dung hợp lý để dành cho bài tập cuối mạch.

Tuy nhiên, `L07-2-15` chưa nói rõ kết luận cân đều chỉ dành cho ví dụ xe đua. Nếu đọc riêng câu hỏi, em dễ hiểu thành một tính chất chung của Monte Carlo lần ghé đầu tiên.

### 1.3. Em đọc các công thức chính như thế nào

#### Hàm giá trị và gradient — `L07-2-01`

\[
\hat v(s,w)=w^\top x(s)=\sum_{i=1}^{d}w_ix_i(s),
\qquad \nabla_w\hat v(s,w)=x(s).
\]

- \(x_i(s)\) là thành phần mô tả trạng thái đã chọn trước.
- \(w_i\) là hệ số được học cho thành phần đó.
- Tích của hai số cho biết phần đóng góp vào dự đoán. Cộng các đóng góp được giá trị ước lượng.
- Gradient cho biết dự đoán thay đổi thế nào khi sửa các hệ số.

Ở Nóng, đặc trưng bằng 2 nên dự đoán bằng hai lần hệ số. Khi tăng hệ số một lượng, dự đoán ở Nóng tăng gấp đôi lượng đó.

Tên gọi chính xác của \(d\) **không rút ra được từ trang chiếu** `L07-2-01` bằng lời. Em phải suy ra từ số phần tử trong tổng.

#### Mức lan của cập nhật — `L07-2-03`

\[
\hat v(s',w')-\hat v(s',w)
=\alpha e\,x(s)^\top x(s').
\]

Vế trái đo mức thay đổi dự đoán tại trạng thái đang xét. Bước học quyết định mức điều chỉnh, sai số cho biết chiều và độ lớn cần sửa, còn tích vô hướng của hai vector đặc trưng quyết định cập nhật lan sang trạng thái kia bao nhiêu.

Với mức nóng, Mát tăng \(7/16\) thì Nóng tăng \(7/8\). Với chỉ thị, hai trạng thái dùng hai thành phần tách biệt nên Nóng không đổi.

Em hiểu được hai trường hợp trên. Trường hợp tích vô hướng âm làm hai dự đoán đổi ngược chiều chưa được diễn giải trên trang.

#### Phân bố ghé — `L07-2-04`

\[
\eta=h+P_\pi^\top\eta,\qquad
\mu=\frac{\eta}{\sum_s\eta(s)}.
\]

- \(\eta\) đếm số bước trung bình tại từng trạng thái trong một lượt.
- \(h\) cho biết lượt bắt đầu ở đâu.
- \(P_\pi^\top\eta\) gom các lần đến từ những trạng thái trước đó.
- Chia cho tổng số bước trung bình cho ra tỉ lệ các bước thuộc từng trạng thái.

Thanh tám ô cho em thấy sáu bước ở Mát và hai bước ở Nóng tương ứng với trọng số \(3/4\) và \(1/4\).

Cách đi từ các xác suất trên cạnh đến hai số 6 và 2 **không rút ra được từ trang chiếu** `L07-2-04` nếu chỉ theo các lớp hiện dần đã mô tả. Phải tự lập và giải hệ phương trình.

#### Sai số giá trị — `L07-2-05`–`L07-2-06`

\[
\overline{\mathrm{VE}}(w)
=\sum_s\mu(s)[v_\pi(s)-\hat v(s,w)]^2.
\]

Em lấy khoảng cách giữa giá trị thật và dự đoán, bình phương để các sai số trái dấu không triệt tiêu nhau, rồi cân theo tỉ lệ xuất hiện của trạng thái.

Khi tham số bằng không, hai độ lệch có độ lớn \(24/17\) và \(84/17\). Cân theo lần ghé cho kết quả khoảng 7,60. Giữ nguyên hai bình phương sai số và cân đều cho kết quả khoảng 13,20.

Hai thanh ở `L07-2-06` giúp em thấy chính xác thành phần nào của công thức đã bị thay đổi.

#### Nghiệm cực tiểu — `L07-2-07`

\[
\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top,\qquad
z_\mu=\sum_s\mu(s)v_\pi(s)x(s),
\qquad
w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu.
\]

Em tính được rằng \(\Sigma_\mu\) tổng hợp các tích của đặc trưng theo tần suất ghé, còn \(z_\mu\) tổng hợp giá trị thật nhân với đặc trưng theo cùng trọng số.

Trên xe đua, đại lượng thứ nhất bằng \(7/4\). Hai đóng góp vào đại lượng thứ hai là \(18/17\) và \(-42/17\). Tổng của chúng âm nên nghiệm cuối cùng âm.

Em dùng nghiệm \(-96/119\) để đánh dấu dự đoán tốt nhất và đọc được sai số nhỏ nhất khoảng 6,46.

Ý nghĩa của \(\Sigma_\mu\) đối với độ cong của hàm sai số và lý do phải giải hệ tuyến tính này **không rút ra được từ trang chiếu** `L07-2-07`.

#### Cập nhật Monte Carlo gradient — `L07-2-08`–`L07-2-10`

\[
w\leftarrow w+\alpha[G_t-\hat v(S_t,w)]x(S_t).
\]

- \(G_t\) là mục tiêu lấy từ phần còn lại của lượt.
- \(\hat v(S_t,w)\) là dự đoán hiện tại.
- Hiệu của chúng cho biết dự đoán đang thấp hay cao hơn mục tiêu.
- \(x(S_t)\) cho biết cần sửa những hệ số nào.
- \(\alpha\) điều chỉnh lượng sửa.

Ở lần ghé đầu tiên, lợi tức bằng \(7/4\), dự đoán bằng không, đặc trưng bằng 1 và bước học bằng \(1/4\). Tham số mới bằng \(7/16\).

Sang Nóng, em dùng tham số vừa học để dự đoán \(7/8\), so với lợi tức \(-1/2\), thu được sai số \(-11/8\) và tham số mới \(-1/4\).

Trong thủ tục tính lợi tức,

\[
G\leftarrow R_{t+1}+\gamma G,
\]

em cộng phần thưởng vừa nhận với lợi tức đã chiết khấu của phần sau và lưu kết quả tại thời điểm hiện tại.

Em kiểm tra được các hàng của bảng. Riêng ý nghĩa gradient của **hàm sai số đang tối ưu** còn thiếu, như đã nêu tại `L07-2-08`.

#### Chọn bước học — `L07-2-11`

\[
\alpha=\frac{\kappa}{\mathbb E_\mu\lVert x\rVert^2},
\qquad
\kappa=\frac14\cdot\frac74=\frac7{16}.
\]

Em hiểu đặc trưng lớn làm dự đoán dịch chuyển nhiều nên cần giảm bước học tương ứng. Mẫu số đo độ lớn bình phương trung bình của đặc trưng.

Tuy nhiên, \(\kappa\) đại diện cho đại lượng gì, vì sao mẫu số bằng \(7/4\), và tại sao chọn \(7/16\) **không rút ra được từ trang chiếu** `L07-2-11` nếu không tự nối với `L07-2-07`.

#### Hội tụ và hướng trung bình — `L07-2-12`–`L07-2-13`

\[
\sum_k\alpha_k=\infty,\qquad
\sum_k\alpha_k^2<\infty.
\]

Điều kiện thứ nhất cho phép thuật toán tiếp tục điều chỉnh đủ lâu. Điều kiện thứ hai giúp kiểm soát ảnh hưởng tích lũy của nhiễu.

\[
\Delta w_k=\alpha_k
\left[8\cdot\frac74(w_{\mathrm{MC}}-w)+\xi_k\right].
\]

Em hiểu hiệu giữa tham số tốt nhất và tham số hiện tại chỉ về phía đáy. Hệ số dương nhân với hiệu đó quyết định độ lớn của hướng trung bình. Nhiễu làm từng lượt cụ thể có thể đi khác hướng.

Tuy nhiên, `L07-2-13` ghi “lượt 8 bước”, trong khi hai lượt vừa chạy có bốn và ba bước. Việc đây là **độ dài trung bình**, cùng nguồn gốc của tích \(8\cdot7/4\), **không rút ra được từ trang chiếu** này nếu đọc độc lập.

#### Hai loại sai số — `L07-2-14`

\[
\overline{\mathrm{VE}}(w_k)
=\overline{\mathrm{VE}}(w_{\mathrm{MC}})
+(w_k-w_{\mathrm{MC}})^\top
\Sigma_\mu(w_k-w_{\mathrm{MC}}).
\]

Số hạng đầu là mức sai số thấp nhất với đặc trưng đã chọn. Số hạng sau là phần sai số tăng thêm vì tham số hiện tại còn cách tham số tốt nhất.

Từ hình, sau hai lượt, sai số là 37,23. Trong đó 6,46 là phần do đặc trưng và khoảng 30,77 là phần do ước lượng.

Em hiểu việc chạy thêm lượt với điều kiện học phù hợp có thể giảm phần thứ hai. Muốn giảm phần thứ nhất thì phải thay đổi cách biểu diễn.

Dòng nói về Lunar Lander cho biết sai số đo bằng lợi tức còn chứa nhiễu. Sự khác nhau giữa sai số đo được ấy và sai số giá trị **không rút ra được từ trang chiếu** `L07-2-14` một cách đầy đủ.

#### Nghiệm khi chỉ dùng lần ghé đầu tiên — `L07-2-15`

Em nhận ra đây là công thức nghiệm cực tiểu của `L07-2-07` sau khi thay trọng số ghé bằng hai trọng số bằng nhau.

Tử số tổng hợp giá trị thật nhân đặc trưng, mẫu số tổng hợp bình phương đặc trưng. Kết quả là \(-144/85\). Em dùng kết quả này để làm bài tập so sánh hai cách cân ở trang sau.

---

## 2. Nhận định chung sau chỉnh sửa

**Bản sửa tiến bộ rõ rệt, đặc biệt ở phần trực quan hóa và trình tự hình thành thước đo sai số.** Ba hình đáng giữ nhất là hình cập nhật lan ở `L07-2-03`, hai cách cân ở `L07-2-06` và parabol tách sai số ở `L07-2-14`.

Sau khi đọc, sinh viên đã có thể tự chạy đúng Monte Carlo gradient và giải thích vì sao phải cập nhật mọi lần ghé. Đây là cải thiện quan trọng so với bản trước.

**Điểm yếu lớn nhất còn lại nằm ở quan hệ giữa cực tiểu lý thuyết và thuật toán học từ dữ liệu.** Storyboard đã đưa hai đầu của lập luận lên trang, nhưng vẫn để phần nối quan trọng trong ghi chú diễn giả.

Cụ thể, sinh viên cần tự trả lời được ba câu sau.

- Vì sao dùng lợi tức thay giá trị thật là hợp lệ?
- Vì sao tổng các cập nhật có xu hướng đưa tham số về đáy của hàm sai số?
- Vì sao thuật toán vừa chạy hai lượt lại kết thúc cách rất xa đáy đó?

Ba câu này nên quyết định thứ tự ưu tiên sửa tiếp.

### Kiểm tra số liệu

Tôi đã tính lại bằng phân số từ hai dãy phần thưởng, đối chiếu với `ghi-chu.md` §2.2–§2.4 và §3.4.

- `L07-2-04` có \(\eta=(6;2)\), \(\mu=(3/4;1/4)\), đúng.
- `L07-2-05` và `L07-2-06` có hai sai số tại \(w=0\) lần lượt là \(7{,}5986\) và \(13{,}2042\), đúng.
- `L07-2-07` có nghiệm \(-96/119\) và sai số \(6{,}4597\), đúng.
- `L07-2-10` có cả bảy hàng lợi tức, dự đoán, sai số và tham số mới đều đúng. Hai lượt đều kết thúc ở \(-5\).
- `L07-2-14` có \(\overline{\mathrm{VE}}(-5)=37{,}2310\), phần sai số ước lượng là \(30{,}7713\), đúng.
- `L07-2-15`–`L07-2-16` có nghiệm cân đều \(-144/85\) và sai số theo \(\mu\) tại nghiệm đó khoảng \(7{,}8378\), đúng.
- `L07-3-11` có tỉ số sai số \(76/75\), đúng.

Không phát hiện lỗi số học trong phần được kiểm tra.

## 3. Đối chiếu với nhận xét lần trước

### 3.1. Các đề xuất đã thực hiện tốt

**`L07-2-03` — Nhận xét cũ §4.1. Đã thực hiện tốt.**

Hình mới thể hiện cả hướng tới giá trị thật và hướng đi xa giá trị thật. Câu kết “Mát gần đúng hơn, Nóng sai hơn” ngắn và có tác dụng.

Sinh viên giờ nhìn thấy trực tiếp vì sao dùng chung tham số có thể gây bất lợi. Đây là cơ sở tốt để dẫn sang sai số giá trị.

**`L07-2-05`–`L07-2-07` — Nhận xét cũ §4.3. Đã thực hiện đầy đủ.**

Việc đưa phi ví dụ lên trước tính chất cực tiểu và thay sai số lớn nhất bằng trọng số đều rất đúng.

Hai công thức dùng cùng dự đoán, cùng phép trừ, cùng bình phương và cùng phép cộng. Chỉ trọng số thay đổi. Đây là phi ví dụ đáp ứng tốt yêu cầu vi phạm đúng một thuộc tính.

Hình hai thanh cũng diễn đạt được sự thay đổi đó mà không cần đọc lại toàn bộ công thức.

**`L07-2-07` — Nhận xét cũ §4.5. Đã thực hiện tốt phần trực quan.**

Hai mũi tên \(18/17\) và \(-42/17\) giải quyết đúng vướng mắc của sinh viên về dấu của nghiệm. Hình có giá trị giải thích cao hơn hình parabol chỉ đánh dấu đáp án.

**`L07-2-08` — Nhận xét cũ §4.6. Đã thực hiện tốt phần lấy mẫu.**

Hình thanh tám ô được sử dụng lại hợp lý. Câu “Cập nhật mọi lần ghé tự tạo trọng số theo tần suất ghé” là một trong những cải thiện quan trọng nhất của vòng sửa này.

**`L07-2-09` — Nhận xét cũ §4.7 và §5.1. Đã thực hiện tốt.**

Đầu vào đã nêu số lượt và bước học hằng trong lượt. Hai thủ tục con có tên rõ ràng. Chi phí được chuyển về phần đánh giá. Hai cột mã giả nằm trong giới hạn số dòng.

**`L07-2-12`–`L07-2-13` — Nhận xét cũ §4.9. Đã cải thiện đáng kể.**

Các giả thiết hữu hạn, bị chặn, độc lập, cùng phân bố đầu và khả nghịch đã được đưa lên mặt trang. Ý chứng minh đã nhìn nhận sự khác nhau giữa giữ nguyên tham số và cập nhật trong lượt.

**`L07-2-14` — Nhận xét cũ §4.10. Đã thực hiện tốt phần hình.**

Parabol mới trả lời được câu hỏi hai lượt chạy tay đã đạt kết quả tốt đến đâu. Việc dùng lại hình của `L07-2-07` giảm đáng kể công sức đọc hình lần thứ hai.

**`L07-1-05`–`L07-1-07` và `storyboard-chung.md` §1.3, §1.5 — Nhận xét cũ §3.1 và §5.4. Đã sửa theo kế hoạch.**

Hai bài toán hiện được đặt trước ví dụ. Hai lượt đã được chuyển về mở đầu. Tham chiếu đến trang so sánh cách cân, trang cực tiểu, listing và chi phí đã đồng bộ hơn.

### 3.2. Các đề xuất mới thực hiện một phần

**`L07-2-01`–`L07-2-02` — Nhận xét cũ §4.2.**

Đã bổ sung tên tiếng Anh, ba cách biểu diễn, phi ví dụ của đặc trưng và câu về độ nhạy. Tuy nhiên, định nghĩa chưa gọi rõ tên \(d\), chưa nhấn mạnh tính tuyến tính theo tham số bằng lời, và câu chứa “trường hợp riêng” về gộp trạng thái vẫn ở ghi chú diễn giả.

**`L07-2-04` — Nhận xét cũ §4.4.**

Đã có ba lớp hiện dần và hai cạnh vào Nóng được tô. Phép tính nối hai cạnh đó với tỉ lệ số lần ghé vẫn thiếu.

**`L07-2-07`–`L07-2-08` — Nhận xét cũ §4.5–§4.6.**

Đã cải thiện hình và lời dẫn. Hai lý do toán học quan trọng nhất vẫn bị chuyển xuống ghi chú diễn giả, gồm điều kiện gradient bằng không và tính không chệch của lợi tức.

**`L07-2-10` — Nhận xét cũ §4.7.**

Đã có dự kiến cho cột lợi tức hiện trước và đường nối giữa hai hàng, nhưng cả hai nằm trong mục “Số đếm”. Riêng đường nối còn có phương án bỏ xuống ghi chú diễn giả nếu gặp khó khăn khi dựng. Chưa thể tính là đã thực hiện đầy đủ trên mặt trang.

**`L07-2-11`–`L07-2-12` — Nhận xét cũ §4.8.**

Đã chuyển công thức bước học thành khối hiển thị, đổi tên hệ số và thêm cảnh báo về lượt bị cắt. Chưa bổ sung lời giải thích hệ số và chưa đối chiếu bước học chạy tay với bước học của định lý.

**`L07-2-15`–`L07-2-16` — Nhận xét cũ §4.11–§4.12.**

Câu hỏi mới tốt hơn câu hỏi cũ vì yêu cầu chuyển cách cân sang một nghiệm chưa được in trước đó. Bài tập cũng tập trung vào phần chưa được giải.

Tuy nhiên, lời giải hiện chỉ xác nhận đáp án đúng bằng phép tính. Hai hiểu nhầm của phương án sai chưa được xử lý. Tên biến thể Monte Carlo gradient lần ghé đầu tiên vẫn chưa được gọi đủ.

### 3.3. Đề xuất chưa được thực hiện

**`L07-2-00` — Nhận xét cũ §4.1.**

Năm cụm từ khóa vẫn dài. Cụm cuối “một khung cập nhật theo gradient của ước lượng” chưa nói rõ kết quả quan trọng nhất mà sinh viên thu được sau mạch.

**`L07-2-10`–`L07-2-12` — Nhận xét cũ §4.8.**

Vẫn thiếu câu phân biệt trực tiếp hai lượt dùng bước học hằng với điều kiện hội tụ của định lý.

**`L07-2-01`–`L07-2-16` — Nhận xét cũ §5.1.**

Storyboard tiếp tục ghi “đo; trần 40” mà chưa ghi kết quả đếm cụ thể. Một số trang vẫn vượt giới hạn bốn biểu thức nội dòng ngay ở bản Markdown.

## 4. Những điểm cần sửa trước khi dựng

### 4.1. Nối trực tiếp sai số giá trị với cập nhật Monte Carlo

**`L07-2-07`–`L07-2-08` — Trừ ở Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Đây là ưu tiên cao nhất.

`L07-2-07` cho nghiệm của bài toán khi biết giá trị thật và phân bố ghé. `L07-2-08` cho quy tắc cập nhật từ dữ liệu. Sinh viên có thể áp dụng cả hai mà vẫn chưa thấy quan hệ toán học giữa chúng.

Ghi chú §2.3, Mệnh đề 07.9 đã cung cấp đúng lập luận cần thiết. Nên giữ lập luận đó ở mức trực quan trên mặt trang.

**Sửa `L07-2-07`.** Giữ điều kiện khả nghịch và hai mũi tên đóng góp. Dùng hai khối hiển thị hiện có để trình bày gọn hơn.

\[
\begin{aligned}
\Sigma_\mu&=\sum_s\mu(s)x(s)x(s)^\top,\\
z_\mu&=\sum_s\mu(s)v_\pi(s)x(s).
\end{aligned}
\]

\[
\begin{aligned}
\nabla\overline{\mathrm{VE}}(w)&=2(\Sigma_\mu w-z_\mu),\\
w_{\mathrm{MC}}&=\Sigma_\mu^{-1}z_\mu
=\frac{-24/17}{7/4}=-\frac{96}{119}.
\end{aligned}
\]

Đưa các phép tính thành phần \(7/4\), \(18/17\), \(-42/17\) vào đúng vị trí trên hình. Giữ số 6,46 tại đáy parabol.

Phần chữ có thể viết như sau.

> **Mệnh đề.** Khi \(\Sigma_\mu\) khả nghịch, hàm bậc hai đạt cực tiểu duy nhất tại nơi gradient bằng không.
> Nóng đóng góp nhiều hơn nên đáy nằm phía âm.

Như vậy sinh viên nhìn thấy cả lý do tìm nghiệm lẫn nguyên nhân nghiệm mang dấu âm.

**Sửa `L07-2-08`.** Thay hai câu đầu bằng nội dung sau.

> **Trực quan.** Tại mỗi trạng thái, lợi tức trung bình bằng giá trị thật. Cập nhật mọi lần ghé tự tạo trọng số theo tần suất ghé.

Giữ nguyên công thức cập nhật và phép tính tay. Đổi chú giải thành “lợi tức”, “dự đoán”, “đặc trưng”, để sinh viên nhận ra ngay các đại lượng đã gặp.

Trong hình, ở đầu ra của khối “cùng quy tắc”, đặt một mũi tên hướng tới đáy parabol thu nhỏ, có nhãn “hướng trung bình”. Đây là cách nối hình phân bố ghé với hình cực tiểu mà không cần thêm trang.

**Điểm cần giữ chính xác.** Mệnh đề 07.9 nói về kỳ vọng của tổng các hướng trong một lượt khi giữ tham số cố định. Tránh diễn đạt thành mọi cập nhật riêng lẻ đều làm giảm sai số giá trị.

Thậm chí có thể khai thác ngay một kết quả khá đẹp của ví dụ chung. Cập nhật đầu tiên đưa tham số từ 0 lên \(7/16\), làm sai số giá trị tăng từ 7,60 lên khoảng 9,17. Trong khi đó hướng trung bình tại 0 lại hướng về phía âm. Hai kết quả hoàn toàn phù hợp với tính ngẫu nhiên của thuật toán.

Nếu dùng kết quả này, chỉ cần thêm một điểm và một mũi tên trên parabol có sẵn ở `L07-2-14`, không cần một ví dụ tính tay khác.

### 4.2. Đưa sự mâu thuẫn biểu kiến giữa chạy tay và hội tụ thành điểm nhấn

**`L07-2-10`–`L07-2-14` — Trừ ở Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là cơ hội trực quan tốt nhất của cả mạch.

Sinh viên vừa chứng kiến thuật toán cho cùng một kết quả sau hai lượt. Việc kết quả lặp lại rất dễ được hiểu là đã hội tụ. Ngay sau đó, định lý cho một nghiệm hoàn toàn khác.

Ở Nóng, đặc trưng bằng 2. Với bước học \(1/4\), mức dịch chuyển của dự đoán bằng toàn bộ sai số tại trạng thái đó.

\[
\alpha x(\mathrm N)^2=\frac14\cdot2^2=1.
\]

Vì mục tiêu cuối lượt luôn là \(-10\), dự đoán ở Nóng bị đặt đúng bằng \(-10\), bất kể tham số trước cập nhật. Do đó tham số sau bước này luôn bằng \(-5\).

**Sửa `L07-2-10`.** Khi hiện hai hàng cuối của từng lượt, tô cùng màu các ô mục tiêu \(-10\) và tham số mới \(-5\). Dùng một chú thích chung.

> Ở Nóng, bước học này sửa hết sai số. Vì vậy cả hai lượt đều kết thúc tại \(w=-5\).

Có thể đặt phép tính \(\frac14\cdot2^2=1\) ngay cạnh hai ô được tô.

**Sửa `L07-2-11`.** Giữ nguyên lưu ý trạng thái kết thúc và lượt bị cắt. Thay phần bước học bằng cách diễn đạt rõ vai trò của hệ số.

> Hệ số \(\kappa\) điều chỉnh phần sai số được sửa ở một trạng thái điển hình.

\[
\mathbb E_\mu\lVert x\rVert^2=\frac74,\qquad
\alpha=\frac{\kappa}{\mathbb E_\mu\lVert x\rVert^2}.
\]

\[
\alpha=\frac14\quad\Longrightarrow\quad
\kappa=\frac14\cdot\frac74=\frac7{16}.
\]

Cách viết này cũng làm rõ \(7/16\) là giá trị tương ứng với bước học đang minh họa. Sinh viên sẽ ít có khả năng hiểu nhầm đây là một hằng số được khuyến nghị dùng chung.

**Sửa `L07-2-12`.** Nên dành một câu để nối với bảng chạy tay.

> Bước học hằng trong hai lượt vừa xét không thỏa điều kiện hội tụ dưới đây.

Trang “Hội tụ” không có hình được phép dùng đến 50 âm tiết theo luật cố định của đề bài. Có thể tận dụng phần dung lượng này để giữ câu nối và các giả thiết, đồng thời chuyển điều kiện tổng và kết luận thành hai khối hiển thị.

Nêu rõ \(\pi\) cố định và \(w_k\) là tham số sau lượt thứ \(k\). Đây là hai điều được ghi rõ trong Định lý 07.12.

**Sửa `L07-2-14`.** Giữ hình hiện có và ghi trực tiếp “30,77” cạnh đoạn sai số ước lượng. Khi đó hình sẽ cho sinh viên thấy ngay rằng hai lần trở về cùng một tham số vẫn có thể cách rất xa nghiệm cần học.

### 4.3. Hoàn thiện ý tưởng chứng minh

**`L07-2-13` — Trừ ở Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Trực quan hóa.**

Bản sửa đã tiến bộ nhiều ở trang này. Tuy vậy, câu “lượt 8 bước” dễ tạo ra một hiểu nhầm thực sự.

Hai lượt chạy tay vừa có tổng cộng bảy bước. Sinh viên cần phân biệt ba đại lượng.

- Bốn và ba là độ dài của hai lượt đã quan sát.
- Tám là độ dài trung bình của một lượt dưới chính sách đang xét.
- Sáu và hai là số lần ghé trung bình, có được từ phân bố của môi trường.

Đề nghị thay chú giải bằng “8 là độ dài lượt trung bình” và “\(7/4\) là bình phương đặc trưng trung bình”.

Để thấy nguồn gốc của hướng trung bình, có thể trình bày hai khối sau trên chính trang này.

\[
8(z_\mu-\Sigma_\mu w)
=8\cdot\frac74(w_{\mathrm{MC}}-w).
\]

\[
\Delta w_k
=\alpha_k\left[
8\cdot\frac74(w_{\mathrm{MC}}-w)+\xi_k
\right].
\]

Đầu trang ghi rõ đang xét xe đua và tạm giữ tham số cố định trong lượt. Điều này còn ngăn sinh viên hiểu hệ số \(8\cdot7/4\) là công thức tổng quát cho mọi bài toán.

Dòng cuối nên thay bằng câu có quan hệ nhân quả.

> Cập nhật trong lượt gây sai khác bậc hai theo bước học, nên tổng sai khác được kiểm soát.

Kết luận này dựa trên các giả thiết kỹ thuật về độ dài lượt của phần Đọc thêm trong `ghi-chu.md`. Không cần đưa chứng minh dài lên trang.

Nếu ưu tiên trực quan, có thể dùng một trục tham số nhỏ thay cho việc viết lại hai điều kiện tổng đã có ở `L07-2-12`. Đặt đáy ở \(-0{,}807\), một điểm ở \(-5\), một điểm ở 0. Hai mũi tên từ hai phía cùng chỉ về đáy, ghi “hướng trung bình”. Tái sử dụng trục của hình parabol ở `L07-2-07`.

### 4.4. Làm cho nguồn gốc của phân bố ghé nhìn thấy được

**`L07-2-03`–`L07-2-05` — Trừ ở Mạch dẫn dắt, Trực quan hóa, Liên kết ví dụ–toán.**

Có hai chỗ cần nối.

Thứ nhất, sau khi Mát tốt hơn và Nóng xấu đi, `L07-2-04` bắt đầu ngay bằng định nghĩa phân bố ghé. Câu giải thích vì sao cần đếm bước đã được chuyển xuống ghi chú diễn giả, dù bản đồ chung §2 vẫn nói câu đó nằm trên mặt trang.

Nên mở trang bằng một câu ngắn.

> Sai ở trạng thái thường gặp ảnh hưởng đến nhiều bước hơn.

Thứ hai, hai cạnh được tô vào Nóng cần đi kèm một phép tính. Nếu chỉ tô cạnh rồi hiện thanh tám ô, người học vẫn phải tự tìm ra bước chuyển quan trọng nhất.

**Hình đề xuất cho `L07-2-04`.**

- Lớp đầu hiện đồ thị và mũi tên bắt đầu ở Mát. Đặt nhãn “phân bố đầu” cạnh \(h\) và “xác suất chuyển” cạnh các cạnh.
- Lớp tiếp theo tô hai cạnh cùng có xác suất \(1/4\) đi vào Nóng, đồng thời hiện phương trình cân bằng tại Nóng.
- Lớp cuối hiện số lần ghé trung bình trên hai nút, rồi thanh tám ô phía dưới.

\[
\eta(\mathrm N)
=\frac14\eta(\mathrm M)+\frac14\eta(\mathrm N)
\quad\Longrightarrow\quad
\eta(\mathrm M)=3\eta(\mathrm N).
\]

Giữ phương trình tổng quát và kết quả chuẩn hóa trong khối hiển thị còn lại. Cách này vẫn nằm trong giới hạn hai công thức hiển thị.

Đặc biệt, nên ghi trên thanh “trung bình nhiều lượt”. Cũng giữ nhãn này khi dùng lại thanh ở `L07-2-08`. Thanh tám ô hiện tại có thể bị đọc như một lượt mẫu cụ thể.

Một chi tiết đáng chú ý trong ví dụ là xác suất Mát quay lại Mát và tỉ lệ bước ở Mát tình cờ cùng bằng \(3/4\). Hình nên phân biệt chúng bằng vị trí và chú thích, tránh để sinh viên tưởng rằng có thể đọc phân bố ghé trực tiếp từ xác suất tự chuyển.

**`L07-2-05`.** Đổi câu trực quan thành

> **Trực quan.** Đại lượng này là trung bình của các bình phương sai số trên các bước của nhiều lượt.

Cụm “bình phương sai số trung bình” hiện tại có thể bị hiểu thành lấy trung bình sai số trước rồi mới bình phương.

### 4.5. Hoàn thiện khung khái niệm và các trường hợp riêng

**`L07-2-00`–`L07-2-03` — Trừ ở Ý đồ của mạch, Mạch dẫn dắt, Liên kết ví dụ–toán.**

#### Trang tiêu đề mạch `L07-2-00`

Trang đã tuân thủ cấu trúc NT-RL-18. Không cần thêm câu dẫn.

Nên thay năm cụm hiện tại bằng năm cụm ngắn hơn, tập trung vào kiến thức thu được.

- Hàm tuyến tính và các trường hợp riêng
- Mức lan của một cập nhật
- Sai số giá trị theo tần suất ghé
- Nghiệm cực tiểu của sai số giá trị
- Monte Carlo gradient và điều kiện hội tụ

Khóa hiện tại “một cập nhật lan sang mọi trạng thái có đặc trưng không trực giao” cũng cần điều kiện lượng cập nhật khác không. Cụm “Mức lan của một cập nhật” tránh khẳng định quá rộng và để `L07-2-03` đảm nhiệm phần điều kiện chính xác.

#### Định nghĩa `L07-2-01`

Nên viết thành câu đầy đủ.

> **Định nghĩa.** Mỗi trạng thái có \(d\) đặc trưng cố định. Giá trị dự đoán tuyến tính theo các hệ số được học.

Giữ chú giải hệ số và đặc trưng dưới công thức. Dòng trực quan nên dùng độ lớn của đặc trưng, vì đặc trưng tổng quát có thể mang dấu âm.

> **Trực quan.** Đặc trưng có độ lớn càng cao, dự đoán càng nhạy với hệ số tương ứng.

Phi ví dụ về đặc trưng thay đổi theo tham số nên giới hạn trong phạm vi định nghĩa của bài.

> Đặc trưng thay đổi khi học vi phạm điều kiện cố định.

Điều này tránh khiến sinh viên hiểu rằng mọi cách học đặc trưng đều không hợp lệ.

#### Ba cách chọn đặc trưng `L07-2-02`

Yêu cầu dùng chữ **“trường hợp riêng”** chưa được đáp ứng đầy đủ trên mặt trang.

Khóa của `L07-2-00` có nhắc bảng tra. Riêng gộp trạng thái chỉ được gọi là trường hợp riêng trong ghi chú diễn giả của `L07-2-02`.

Đề nghị dành một câu chung.

> Bảng tra và gộp trạng thái đều là trường hợp riêng của xấp xỉ tuyến tính.

Trên hình ba cột, đặt tên đầy đủ của hai cột tương ứng với “đặc trưng chỉ thị (indicator feature)” và “gộp trạng thái (state aggregation)”. Dùng hình nối từng trạng thái với hệ số được sử dụng.

- Mức nóng nối cả hai trạng thái tới một hệ số, với hệ số nhân 1 và 2.
- Chỉ thị nối mỗi trạng thái tới một hệ số riêng.
- Gộp nối hai trạng thái trong cùng khung nhóm tới một hệ số.

Dùng một hình nhỏ cho phi ví dụ \(\max(0,wx(s))\) với đặc trưng mức nóng. Trục ngang là tham số. Đồ thị nằm ngang ở phía âm và nghiêng ở phía dương.

> Hàm này không tuyến tính theo tham số vì độ dốc thay đổi.

Lý do này chặt hơn câu “gradient bằng 0 khi \(w<0\)”. Một hàm tuyến tính bằng không cũng có gradient bằng không. Tính thay đổi độ dốc mới là điều cần làm nổi bật.

#### Liên hệ thực tế `L07-2-03`

Khung khái niệm của storyboard hiện trỏ ngược về `L07-1-09` cho phần liên hệ thực tế của hàm tuyến tính.

Vị trí ứng dụng ở mở đầu là đúng NT-RL-14. Tuy vậy, chuỗi định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế của khái niệm hàm tuyến tính chưa khép lại sau `L07-2-03`.

Có thể hoàn thiện bằng một hình kết quả rất nhỏ, dùng lại dữ kiện Lunar Lander đã có trong ghi chú §2.1.

> Lunar Lander dùng 156 đặc trưng thay cho bảng 9 216 ô.

Đặt dưới hai khung lan cập nhật nếu còn dung lượng sau khi rút ngắn phần mở đầu trang. Đây chỉ là một dòng kết quả của ứng dụng đã giới thiệu, phù hợp TB25.

### 4.6. Làm cho listing và chạy tay thực sự khớp nhau

**`L07-2-09`–`L07-2-10` — Trừ ở Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Listing hiện đã tốt. Điểm cần hoàn thiện nằm ở cách trình bày hoạt động của nó.

**Thứ nhất, tách rõ hai chiều duyệt.**

Trong “Mặt trang” của `L07-2-10`, cần quy định rõ các lớp hiện dần.

- Trước khi cập nhật, hiện dãy phần thưởng của lượt 1.
- Một mũi tên chạy ngược qua các phần thưởng, hiện lần lượt \(-10,-3,-1/2,7/4\).
- Sau khi cột lợi tức đã đủ, hiện các ô cập nhật theo chiều xuôi.
- Lặp lại cho lượt 2, giữ nguyên tham số cuối lượt 1.

Điều này minh họa đúng thứ tự gọi hai thủ tục con ở `L07-2-09`.

Hiện storyboard ghi mỗi hàng là một `tr.trace-step.fragment`, đồng thời dự kiến hiện toàn bộ cột lợi tức ở lớp 0. Hai yêu cầu này cần được thống nhất ngay trong mô tả dựng. Có thể để cột dữ kiện và lợi tức hiện sẵn, chỉ cho các ô dự đoán, sai số và tham số mới hiện dần theo hàng.

**Thứ hai, giữ đường nối giữa hai hàng trên mặt trang.**

Đường nối từ \(7/16\) ở hàng đầu đến \(7/8\) ở hàng thứ hai, kèm “×2”, là chi tiết rất đáng giữ. Nó chứng minh bằng hình rằng tham số vừa sửa được dùng ngay ở lần ghé kế tiếp.

Nếu đường nối khó bố trí, có thể làm nổi đồng thời hai ô và ghi phép nhân trong chính ô dự đoán. Không cần phụ thuộc vào khả năng tạo đường nối bằng CSS.

**Thứ ba, sửa câu mở đầu.**

Câu hiện tại chứa mã `L07-1-07`. Theo quy ước chung, chuỗi trong ngoặc kép sẽ lên mặt trang đúng chữ. Vì thế cần xóa mã ngay ở storyboard.

Có thể viết

> Hai lượt xe đua dùng \(\alpha=1/4\), bắt đầu với \(w=0\).

**Thứ tư, diễn đạt chính xác quan hệ với Bài 05.**

Ở `L07-2-09`, câu “Chỉ dòng 2.3 khác Bài 05” phù hợp khi so sánh đúng biến thể Monte Carlo mọi lần ghé có cùng quy ước cập nhật. Nên đổi thành câu chỉ rõ thay đổi về bản chất.

> Dòng 2.3 thay cập nhật một ô bằng cập nhật các hệ số.

Đây là lời giải thích trực tiếp hơn cho sinh viên đang đọc listing.

### 4.7. Hoàn thiện đánh giá độ chệch, phương sai và chi phí

**`L07-2-14` — Trừ ở Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Vị trí đánh giá đã được sửa đúng. Tuy nhiên, phần chữ hiện chỉ nói “lợi tức nhiễu lớn”, chưa đủ cho yêu cầu đánh giá độ chệch–phương sai.

Nên thay câu đầu bằng hai câu.

> Lợi tức không chệch nhưng có thể có phương sai lớn. Thuật toán chờ hết lượt và tốn \(O(dT)\) phép tính.

Nếu còn chỗ, bổ sung bộ nhớ \(O(d+T)\) dưới dạng chú thích cạnh hình, đúng với Thuật toán 07.10 của ghi chú.

Câu về Lunar Lander nên chỉ rõ đại lượng đang được đo.

> Trên Lunar Lander, sai số đo bằng lợi tức còn chứa phương sai của lợi tức.

Có thể đặt chú giải hai loại sai số trực tiếp lên hai đoạn đứng của parabol để dành dung lượng cho phần đánh giá.

Giới hạn chờ hết lượt nên được lượng hóa ở `L07-3-01`, đúng như storyboard chung đã bố trí. Không bắt buộc lặp lại con số bốn bước trên `L07-2-14`.

### 4.8. Khép lại mạch bằng một câu hỏi có tác dụng chẩn đoán

**`L07-2-15`–`L07-2-16` — Trừ ở Hiểu trực quan thuật toán, Mạch dẫn dắt.**

Câu hỏi mới có chất lượng tốt. Nó kiểm tra việc sinh viên hiểu rằng thay cách lấy mẫu có thể thay đổi hàm mục tiêu.

Cần giới hạn rõ phạm vi của kết luận cân đều.

**Đề nghị cho `L07-2-15`.**

> **Câu hỏi:** Trên xe đua, Monte Carlo gradient lần ghé đầu cân đều hai trạng thái. Với bước học Robbins–Monro, tham số hội tụ về đâu?

Giữ ba lựa chọn và công thức đáp án hiện tại.

Khi hiện lời giải, bổ sung lý do loại hai đáp án sai bằng hai chú thích ngắn cạnh phương án.

- A — “nghiệm mọi lần ghé”.
- C — “giá trị riêng ở Mát”.

Nhờ vậy sinh viên hiểu vì sao một giá trị thật riêng lẻ chưa phải tham số cực tiểu của sai số chung.

**Đề nghị cho `L07-2-16`.**

> Xét xe đua dưới chính sách chọn đều, với đặc trưng mức nóng \(x=(1;2)\). Mọi lượt bắt đầu ở Mát.
>
> (a) Giải thích vì sao Monte Carlo gradient lần ghé đầu tiên cân đều hai trạng thái.
>
> (b) Tính sai số giá trị theo phân bố ghé tại nghiệm cân đều. So sánh với sai số nhỏ nhất khi cập nhật mọi lần ghé.

Đề này giữ đúng hai phần còn lại của Bài tập 07.2, đủ bối cảnh và không đưa lời giải lên mặt trang.

## 5. Kiểm tra NT-RL-14 theo mười bước và hai bài toán

Phần này đối chiếu `storyboard-chung.md` §1.3–§1.11, §2 với `ghi-chu.md` và storyboard chi tiết mạch 2.

Tệp chung kết thúc tại đầu §3 “Mục từng trang”. Vì vậy, ngoài mạch 2, có thể xác nhận trình tự dự kiến và một số công thức, chưa thể xác nhận toàn bộ câu chữ, hình và fragment thực tế. Các điểm chưa đủ bằng chứng ở mạch khác được ghi riêng, không tự động trừ vào điểm mạch 2.

### 5.1. Mạch mở đầu

**`L07-1-01` — Đạt theo kế hoạch.** Bìa không có câu luận điểm.

**`L07-1-02`–`L07-1-04` — Đạt theo kế hoạch.** Có tiên quyết, năm mục tiêu và sơ đồ hai bài toán.

**`L07-1-05`–`L07-1-07` — Đã sửa đúng trình tự.**

Giới hạn bảng tra xuất hiện trước phát biểu hai nhiệm vụ, sau đó mới đến xe đua. Hai lượt được giới thiệu từ `L07-1-07`, giải quyết vấn đề dữ kiện xuất hiện muộn của bản trước.

Khi dựng, cần bảo đảm mặt trang có đủ ba ý về bảng tra ở `L07-1-05`. Mỗi trạng thái hoặc cặp cần một ô, không thể lập bảng trực tiếp cho không gian quá lớn hay liên tục, và ô chưa ghé chưa được học từ những ô khác.

`L07-1-06` cần hiện rõ hai đầu ra \(\hat v(s,w)\) và \(\hat q(s,a,w)\).

`L07-1-07` cần giữ chính sách chọn đều, \(\gamma=1/2\), đặc trưng mức nóng và hai lượt của Bài 05. Bản đồ chung đã xác nhận phần lớn các dữ kiện này, nhưng chưa đủ để kiểm tra trực tiếp toàn bộ mặt trang.

**`L07-1-09`, `L07-4-03` — Đúng vị trí ứng dụng.**

Ghi chú §1.3 có các nguồn cụ thể, gồm Samuel (1959), İpek và cộng sự (2008), Bellemare và cộng sự (2013). Bản đồ chung xác nhận nguồn và năm ở ghi chú diễn giả.

Để sinh viên tự nhận biết căn cứ của ứng dụng, nên có tên tác giả và năm ngay cạnh kết quả tương ứng trong hình hoặc phần chữ nếu mặt trang chưa có. Không cần thêm trang ứng dụng.

**`L07-1-10` — Đạt.** Giữ nguyên một hộp câu hỏi trung tâm theo NT11.

### 5.2. Đối chiếu mười bước

1. **Bài toán.** Dự đoán ở `L07-1-05`–`L07-1-06`. Điều khiển được giới thiệu ở `L07-1-06` và phát biểu đầy đủ tại `L07-4-01`. Đúng thứ tự.

2. **Ví dụ.** Dự đoán ở `L07-1-07`, điều khiển ở `L07-4-02`. Cùng xe đua, cùng mức nóng, mở rộng từ trạng thái sang cặp. Đúng TB25.

3. **Ứng dụng thực tế có nguồn.** `L07-1-09`, `L07-4-03` nằm đúng vị trí. Cần kiểm tra nguồn hiển thị như đã nêu ở §5.1.

4. **Tính chất của bài toán.** Dự đoán ở `L07-2-01`–`L07-2-07`, điều khiển ở `L07-4-04`. Phi ví dụ của sai số đã đứng trước cực tiểu. Điểm trừ **Mạch dẫn dắt** còn lại nằm tại `L07-2-03`–`L07-2-04`, nơi nhu cầu cân sai số chưa được phát biểu trước khi giới thiệu phân bố ghé.

5. **Ý tưởng kèm cập nhật tính tay.** `L07-2-08` có \(G_0=7/4\), tham số mới \(7/16\). `L07-4-05` có mục tiêu 2, tham số mới \((0;1/2)\). Đúng vị trí. Mạch 2 còn thiếu lý do dùng lợi tức như đã phân tích ở §4.1.

6. **Thuật toán và chạy tay ngay sau listing.** `L07-2-09` → `L07-2-10` và `L07-4-06` → `L07-4-07` đúng trình tự. Thuật toán chính đã có các thủ tục con mang tên. Mạch 2 cần thống nhất cách hiện dần của cột lợi tức và phần cập nhật.

7. **Cài đặt.** `L07-2-11`, `L07-4-08` đúng vị trí. Mạch 2 không đưa mã chương trình lên mặt trang. Còn thiếu ý nghĩa của hệ số bước học.

8. **Đánh giá.** `L07-2-12`–`L07-2-14` có điểm tới, giả thiết, ý tưởng chứng minh, giới hạn và chi phí. Điểm trừ **Mạch dẫn dắt** tại `L07-2-14` là đánh giá độ chệch–phương sai chưa đầy đủ. `L07-4-09` đã có điểm dừng nhất quán và phạm vi bảo đảm theo bản đồ chung. Cần kiểm tra phần chi phí và độ chệch–phương sai trên mặt trang này.

9. **Cải tiến.** TD(0) bán gradient ở mạch 3 và Q-learning bán gradient ở mạch 5 đều đi sau thuật toán chính tương ứng. Hai vòng rút gọn đúng cấu trúc yêu cầu.

10. **Câu hỏi và bài tập.** Có câu hỏi tại `L07-1-08`, `L07-2-15`, `L07-3-11`, `L07-4-10`, `L07-5-09`. Bài tập ở `L07-2-16`, `L07-3-12`, `L07-4-11`. Bài tổng hợp có đề và lời giải tại `L07-5-10`–`L07-5-11`, đúng cuối mạch nội dung cuối.

Việc đặt bài tập riêng cuối mạch thuật toán chính, trước mạch cải tiến, phù hợp quy định cụ thể của học phần.

**Kết luận về trình tự.** Hai lỗi lớn của vòng trước, gồm ví dụ xuất hiện trước phát biểu nhiệm vụ và hai lượt xuất hiện sau khi đã dùng lợi tức, đã được sửa trong bản đồ chung. Không còn căn cứ yêu cầu đảo thứ tự các trang của mạch 2. Các điểm trừ hiện nay chủ yếu là những bước chuyển thiếu lý do và một phần đánh giá chưa hoàn chỉnh.

### 5.3. Vòng cải tiến TD(0) bán gradient

**`L07-3-01`–`L07-3-12` — Đúng trình tự theo kế hoạch.**

- `L07-3-01` nêu giới hạn bằng bốn bước phải chờ của lượt 1.
- `L07-3-02`–`L07-3-03` nêu mục tiêu mới, cập nhật đầu tiên và sự khác nhau giữa bán gradient với gradient đầy đủ.
- `L07-3-04` tô dòng đổi.
- `L07-3-05` chạy lại cùng lượt, đặt cột Monte Carlo cạnh bên.
- `L07-3-06`–`L07-3-10` trình bày hướng trung bình, điểm cố định, điều kiện hội tụ và so sánh.
- `L07-3-11`–`L07-3-12` có câu hỏi và bài tập.

Cách để tỉ số \(76/75\) đến lời giải câu hỏi `L07-3-11` mới xuất hiện là hợp lý, vì tránh cho sẵn đáp án.

Cần giữ chính xác các ranh giới sau khi dựng.

**`L07-3-06`.** Hướng trung bình là \(\mathbf c-\mathbf Aw\). Hướng TD nói chung không phải hướng âm gradient của \(\overline{\mathrm{VE}}\). Tránh khẳng định rộng hơn rằng nó không thể là gradient của bất kỳ hàm nào, vì trường hợp một chiều của chính ví dụ này có thể viết thành gradient của một hàm bậc hai khác.

**`L07-3-07`–`L07-3-09`.** Phải nêu dữ liệu do chính sách đang được đánh giá sinh ra, \(\mu\) là phân bố ghé tương ứng, đặc trưng đủ hạng trên các trạng thái có trọng số dương, cùng các giả thiết của Định lý 07.19. Nếu dẫn lại giả thiết chung của Monte Carlo, vẫn phải nói rõ điều kiện theo chính sách.

**`L07-3-06`, `L07-3-10`, `L07-3-11`.** Kết quả trên xe đua là

\[
\mathbf Aw=\mathbf c,\qquad
w_{\mathrm{TD}}=-\frac{36}{35},\qquad
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}.
\]

Cận (9.14) chỉ phát biểu ở đây cho nhiệm vụ tiếp diễn với phân bố dừng của chính sách. Xe đua là nhiệm vụ theo lượt, nên tỉ số trên được tính trực tiếp.

Không cần bổ sung vòng cài đặt và listing đầy đủ cho TD.

### 5.4. Vòng chính Sarsa bán gradient

**`L07-4-01`–`L07-4-11` — Đúng trình tự theo kế hoạch.**

Đặc trưng của cặp ở `L07-4-02` giữ được tính liên tục của ví dụ. Tính chất ở `L07-4-04` có vai trò quan trọng vì cho thấy cách biểu diễn giới hạn cả tập chính sách tham lam có thể đạt được.

Hai điểm cần giữ theo ghi chú là

- `L07-4-06`–`L07-4-07` phải thể hiện việc chọn trước hành động kế tiếp và dùng chính hành động đó ở bước sau. Hai lượt đã ghi có thể được sinh bởi chính sách ε-tham lam đang xét.
- `L07-4-09` cần phân biệt điểm dừng nhất quán với bảo đảm hội tụ. Khi chính sách cố định, có thể áp dụng kết quả TD trên chuỗi các cặp dưới các giả thiết tương ứng. Khi chính sách thay đổi theo tham số, bảo đảm đó không tự động chuyển sang bài toán điều khiển.

Chi phí mỗi chuyển \(O(dm)\) có trong Thuật toán 07.23 của ghi chú. Cần kiểm tra việc đưa chi phí và nhận xét về mục tiêu bootstrap vào phần đánh giá nếu chúng chưa có trên mặt trang.

### 5.5. Vòng cải tiến Q-learning bán gradient

**`L07-5-01`–`L07-5-11` — Đúng trình tự, đã cải thiện phạm vi phản ví dụ.**

Giới hạn của Sarsa được lượng hóa bằng \(743/729\) ở chính sách còn thăm dò. So sánh hai mục tiêu \(5/2\) và \(21/8\) trên cùng chuyển là lựa chọn tốt để giải thích thay đổi thuật toán.

`L07-5-02` cần cho thấy cả hai thay đổi có liên quan, gồm dùng cực đại để tạo mục tiêu và không cần chọn trước hành động kế tiếp như Sarsa.

`L07-5-03` chạy lại cùng lượt có cột Sarsa cạnh bên, đúng yêu cầu vòng rút gọn.

**`L07-5-05`–`L07-5-07`.** Bản đồ chung hiện đã ghi rõ phản ví dụ là TD(0) bán gradient trong bài toán dự đoán khi học khác chính sách. Đây là sửa đổi đúng so với cảnh báo lần trước.

Cần duy trì tên thuật toán này ngay trên hình phản ví dụ. Hệ số \(9/8\) trên mảnh hai trạng thái không phải phép chứng minh Q-learning phân kỳ trên xe đua.

**`L07-5-08`–`L07-5-09`.** Ba yếu tố gồm xấp xỉ hàm, bootstrap và học khác chính sách có thể gây phân kỳ. Có đủ ba yếu tố chưa đủ để kết luận mọi lần chạy đều phân kỳ. Q-learning bán gradient không có bảo đảm hội tụ tổng quát.

Việc có một điểm dừng nhất quán trên xe đua cũng chưa chứng minh thuật toán hội tụ đến điểm đó.

### 5.6. Tổng kết và ranh giới Bài 05–06

Theo `storyboard-chung.md` §1.11 và §2, mạch Tổng kết đã có sơ đồ neo hai bài toán, bảng kết quả, bảng phương pháp, câu trả lời có điều kiện và tự kiểm tra. Chưa có đủ mặt trang để xác nhận bảng phương pháp có đủ bốn cột và toàn bộ tổng kết đã bỏ số liệu xe đua.

Riêng mạch 2 không có dấu hiệu định nghĩa lại các thuật toán dạng bảng của Bài 05–06. Việc nhắc lại thủ tục tính lợi tức bên trong listing là phù hợp vì cần thiết để chạy tay thuật toán đầy đủ.

## 6. Rà soát mật độ, thuật ngữ và tính nhất quán

### 6.1. Giới hạn ký hiệu nội dòng

**`L07-2-01`, `L07-2-04`, `L07-2-12`, `L07-2-13`, `L07-2-15`, `L07-2-16` — Trừ ở Trực quan hóa.**

Đếm trực tiếp các biểu thức nội dòng trong phần chữ “Mặt trang”, bỏ công thức hiển thị, listing và nhãn hình, cho thấy các vị trí sau cần xử lý.

- `L07-2-01` có 6 biểu thức nội dòng. Dùng chữ “đặc trưng”, “dự đoán”, “hệ số” trong câu trực quan và phi ví dụ.
- `L07-2-04` có 5 biểu thức. Chuyển phép chuẩn hóa vào khối hiển thị cùng kết quả.
- `L07-2-12` có 6 biểu thức. Đưa kết luận hội tụ thành khối hiển thị thứ hai và dùng chữ “không gian trạng thái hữu hạn”.
- `L07-2-13` có 5 biểu thức. Dùng chữ “tham số” ở câu mở và câu cuối, tránh lặp cùng một ký hiệu.
- `L07-2-15` có 5 biểu thức nếu tính ba phương án. Dùng chữ “cân đều” trong câu hỏi.
- `L07-2-16` có 5 biểu thức. Dùng cách viết đề bài đã đề xuất ở §4.8.

`L07-2-09` và `L07-2-11` đã khắc phục được vấn đề này của vòng trước.

Chưa có HTML, SVG và kết quả `deck_lint.py` để xác nhận số âm tiết cuối cùng, chiều cao của bảng chạy tay hoặc trung vị toàn deck. Không nên coi ghi chú “đo; trần 40” là kết quả kiểm đếm đã đạt.

### 6.2. Mỗi trang một phần tử mới

**`L07-2-04`, `L07-2-07`, `L07-2-11` — Trừ ở Liên kết ví dụ–toán, Trực quan hóa.**

Ba trang này có nguy cơ quá tải vì đưa nhiều ký hiệu mới vào cùng một lần đọc.

- `L07-2-04` nên trình bày \(\eta\) như đại lượng đếm trung gian để định nghĩa \(\mu\). Tên \(h\) và \(P_\pi\) đặt cạnh các thành phần tương ứng của đồ thị.
- `L07-2-07` nên tổ chức toàn bộ trang quanh một mệnh đề duy nhất về nghiệm cực tiểu. Hai đại lượng \(\Sigma_\mu,z_\mu\) là thành phần của phép tính trong mệnh đề, cần có nhãn nghĩa rõ ràng.
- `L07-2-11` chỉ nên giới thiệu \(\kappa\) như hệ số điều chỉnh quy tắc chọn bước học, tránh mở thêm một vấn đề lựa chọn siêu tham số độc lập.

Không cần tách thêm trang. Luật đã cho phép một mệnh đề nhiều phần được xem là một phần tử mới. Điều cần tránh là để sinh viên phải tự đoán ý nghĩa của từng ký hiệu phụ.

### 6.3. Tên gọi, câu đủ nghĩa và mã nội bộ

**`L07-2-01`–`L07-2-16` — Trừ ở Mạch dẫn dắt, Liên kết ví dụ–toán.**

Các điểm đã làm tốt gồm tên *feature vector*, *indicator feature*, *state aggregation*, *generalization*, *mean squared value error* và lời giải thích \(e\).

Các vị trí còn cần sửa gồm

- `L07-2-01` gọi tên \(d\) ngay trong định nghĩa.
- `L07-2-04` gọi rõ \(h\) là phân bố đầu, \(P_\pi\) là ma trận chuyển dưới chính sách.
- `L07-2-08` đưa tên *gradient Monte Carlo* vào lần giới thiệu thuật toán bằng nội dung, đồng bộ với §1.8 của tệp chung. Có thể đặt trong tiêu đề trang ý tưởng.
- `L07-2-09` dùng nhãn **Thuật toán.** theo khuôn học phần. Giải thích \(T\) là độ dài lượt bằng chú thích ngắn trong listing nếu chưa có ở tiên quyết.
- `L07-2-10` xóa mã `L07-1-07` khỏi câu sẽ lên mặt trang.
- `L07-2-11` giải thích \(\kappa\) khi dùng lần đầu.
- `L07-2-12` gọi tên điều kiện Robbins–Monro ngay cạnh hai tổng, để câu hỏi ở `L07-2-15` có điểm tham chiếu bằng lời.
- `L07-2-15` thay “Lời giải: B, cực tiểu với trọng số đều” bằng câu đủ nghĩa, chẳng hạn “Lời giải: B đúng vì thuật toán cực tiểu hóa sai số với trọng số đều.”
- `L07-2-16` thay câu liệt kê dữ kiện đầu trang bằng câu “Xét xe đua…” có ngữ cảnh đầy đủ.

Các số (1), (2), (3) dưới công thức được dùng để liên kết với chú giải, nên giữ dưới dạng chỉ dẫn cục bộ, không dựng thành huy hiệu.

### 6.4. Những chỗ storyboard chung và storyboard mạch chưa khớp

**`storyboard-chung.md` §1.5, §1.7–§1.10, §2 — Trừ ở Mạch dẫn dắt khi nội dung thiếu trên mặt trang.**

Bản sửa đã đồng bộ được thứ tự trang, nhưng vẫn còn những khác biệt cụ thể.

- §1.5 nói rõ quan hệ trường hợp riêng ở `L07-2-02`. Mặt trang chưa có câu khẳng định chung cho bảng tra và gộp trạng thái.
- §1.7 nói `L07-2-03` có lời giải thích từ tính tuyến tính, `L07-2-07` có điều kiện gradient bằng không và `L07-2-08` có tính không chệch của lợi tức. Cả ba ý hiện nằm ngoài “Mặt trang”.
- §1.8 quy định tên tiếng Anh của Monte Carlo gradient ở `L07-2-08`. Bản mạch đặt ở `L07-2-09`.
- §1.9 quy định lời giải loại từng phương án sai. `L07-2-15` mới giải phương án đúng.
- §1.10 cấm mã trang trên mặt trang. `L07-2-10` vẫn chứa mã trang trong câu nối.
- §2 nói câu nối từ việc không thể khớp cả hai trạng thái sang nhu cầu cân sai số nằm ở `L07-2-04`. Bản mạch đã chuyển câu này xuống ghi chú diễn giả.

Một điểm chung của các thiếu sót là những lời giải thích quan trọng thường được chuyển xuống ghi chú diễn giả để tiết kiệm chữ. Với tiêu chí sinh viên tự đọc, nên ưu tiên giữ các quan hệ nhân quả trên mặt trang, dành ghi chú diễn giả cho khai triển và dẫn nguồn chi tiết.

## 7. Phương án hoàn thiện trong quỹ 17 trang

Toàn bài đã đạt 72 trang, 120 phút, sáu mạch. Giữ nguyên 17 trang và 30 phút của mạch 2.

- **`L07-2-00`–`L07-2-03`, 6 phút.** Rút gọn từ khóa, làm rõ trường hợp riêng, giữ hình cập nhật có lợi và có hại.
- **`L07-2-04`–`L07-2-07`, 8 phút.** Bổ sung phép cân bằng tại Nóng, giữ phi ví dụ trọng số đều, đưa điều kiện gradient bằng không trở lại mặt trang.
- **`L07-2-08`–`L07-2-10`, 8 phút.** Giữ hai phép thay thế bằng dữ liệu, thêm lý do không chệch, thể hiện đúng duyệt ngược và cập nhật xuôi.
- **`L07-2-11`–`L07-2-14`, 6 phút.** Giải thích vì sao bước cuối luôn về âm 5, phân biệt hai chế độ bước học, hoàn thiện ý tưởng chứng minh và đánh giá.
- **`L07-2-15`–`L07-2-16`, 2 phút.** Giữ câu hỏi mới và bài tập rút gọn, bổ sung lý do loại đáp án sai.

Nếu chỉ sửa được năm vị trí trước khi dựng, tôi đề nghị ưu tiên theo thứ tự sau.

1. `L07-2-07`–`L07-2-08` — Nối gradient của sai số với cập nhật bằng lợi tức.
2. `L07-2-10`–`L07-2-12` — Giải thích âm 5 và phân biệt bước học.
3. `L07-2-04` — Cho thấy cách suy ra sáu và hai lần ghé trung bình.
4. `L07-2-13` — Giải thích hệ số hướng trung bình và sai khác do cập nhật trong lượt.
5. `L07-2-02` — Phát biểu rõ cả hai trường hợp riêng và sửa lý do của phi ví dụ.

Những chỉnh sửa này giải quyết trực tiếp các chỗ sinh viên chưa tự kể lại được, đồng thời không làm tăng số trang.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể sửa bằng cách vi phạm luật cố định của học phần. Các đề xuất đều có thể thực hiện bằng thay câu, điều chỉnh công thức, sửa hình hoặc thay thứ tự hiện dần trong quỹ trang hiện có.

## 9. Bảng điểm

Điểm dành cho bản storyboard sau chỉnh sửa hiện tại. Các nội dung mới được đề xuất trong báo cáo chưa được tính là đã thực hiện.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Đã thấy rõ nhu cầu cân sai số và đích học, còn phải tự nối giới hạn của một tham số ở `L07-2-02`–`L07-2-04`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được các bước và lý do cập nhật mọi lần ghé, còn thiếu căn cứ dùng lợi tức và lời giải thích kết quả âm 5 ở `L07-2-08`–`L07-2-12`. |
| Mạch dẫn dắt | 8 | Mốc 8. Đã sửa đúng thứ tự bài toán, ví dụ và phi ví dụ, còn bước chuyển thiếu lý do ở `L07-2-03`–`L07-2-04` và từ chạy tay sang hội tụ. |
| Trực quan hóa | 8,5 | Mốc 8–9. Các hình lan cập nhật, hai cách cân và tách sai số đã mang ý chính, còn thiếu thao tác suy ra phân bố ghé và liên kết giữa các hàng chạy tay. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép thay số đều đúng, còn phải suy ra ý nghĩa của \(\Sigma_\mu\), \(\kappa\) và hệ số hướng trung bình ở `L07-2-07`, `L07-2-11`, `L07-2-13`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Đã có trực giác về đáy parabol và sai khác trong lượt, còn thiếu lập luận gradient bằng không và tính không chệch trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Đã nối phân bố ghé với vòng duyệt mọi lần ghé, nhưng chưa làm rõ vì sao quy tắc cập nhật ở `L07-2-08` thực hiện hướng giảm của hàm mục tiêu. |
