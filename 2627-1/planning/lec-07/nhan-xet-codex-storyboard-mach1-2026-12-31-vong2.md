# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 18 trang (L07-1-05, L07-1-06, L07-1-07, L07-1-08, L07-2-03, L07-2-02, L07-1-01, L07-1-02, L07-3-07, L07-2-12, L07-4-06, L07-1-03, L07-1-04, L07-2-01, L07-4-01, L07-2-05, L07-1-09, L07-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,75).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard Bài 07 — Mạch 1. Mở đầu (sau chỉnh sửa)

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang**, hình dự kiến và năm dòng mục tiêu mà `L07-1-03` dẫn tới trong `storyboard-chung.md`, §1.3. Tôi chưa sử dụng phần “Câu chuyện”, “Lý do”, “Quyết định” hay ghi chú bài giảng để bổ sung cho lời kể.

### 1.1. Ý đồ của phần này

Ở các bài trước, em học giá trị bằng cách sửa từng ô trong bảng. Khi trạng thái liên tục, chia nhỏ không gian trạng thái tạo ra rất nhiều ô, trong khi phần lớn các ô có thể chưa được ghé và việc sửa một ô không làm thay đổi ô bên cạnh.

Bài này chuyển sang học các tham số dùng chung để dự đoán giá trị trạng thái và so sánh các hành động. Ví dụ xe đua cho thấy dùng chung một tham số giúp một cập nhật ảnh hưởng đến nhiều trạng thái, đồng thời có thể khiến hàm không khớp được tất cả giá trị thật.

Em còn thiếu hai ý để kể trọn vẹn mục đích của bài:

- `L07-1-06` — Vì sao bài toán dự đoán phải giữ nguyên chính sách, còn bài toán điều khiển cần tìm một chính sách có giá trị cao, **không rút ra được từ trang chiếu** một cách đầy đủ.
- `L07-1-07`–`L07-1-10` — Khi đã biết không thể khớp cả hai trạng thái, dựa vào đâu để quyết định hệ số nào tốt hơn, **không rút ra được từ trang chiếu**.

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo dạng bảng — `L07-1-02`

**Ý tưởng.** Dùng lợi tức thu được trong lượt làm mục tiêu để sửa giá trị của trạng thái.

Theo công thức trên trang, em thực hiện như sau:

1. Đọc giá trị đang lưu ở trạng thái cần cập nhật.
2. Lấy lợi tức làm mục tiêu.
3. Tính chênh lệch giữa mục tiêu và giá trị cũ.
4. Lấy một phần chênh lệch theo bước học rồi cộng vào giá trị cũ.
5. Ghi kết quả trở lại ô của trạng thái.

Cách này đưa giá trị đang lưu về phía kết quả quan sát được. Tuy nhiên, em vẫn chưa học được gì cho một ô chưa từng ghé.

Việc phải đợi hết lượt mới có lợi tức là kiến thức cần nhớ từ bài trước. **Không rút ra được từ trang chiếu** `L07-1-02` nếu chỉ nhìn hai dòng công thức.

#### TD(0) dạng bảng — `L07-1-02`

**Ý tưởng.** Dùng phần thưởng vừa nhận và giá trị đang ước lượng của trạng thái kế tiếp để sửa giá trị hiện tại.

Em đọc phần thưởng, tra giá trị ở trạng thái kế tiếp, chiết khấu giá trị đó rồi cộng với phần thưởng. Sau đó em tính sai số và sửa ô hiện tại giống Monte Carlo.

Điểm khác nhau nằm ở cách tạo mục tiêu. TD(0) đã có đủ thông tin để cập nhật sau một chuyển, còn Monte Carlo cần lợi tức của phần lượt còn lại.

Cả hai vẫn gặp giới hạn của cách lưu từng ô riêng biệt.

#### Sarsa và Q-learning dạng bảng — `L07-1-02`

Em biết hai thuật toán này sửa ô của một cặp trạng thái–hành động. Vì mỗi hành động có một giá trị riêng, em có thể so sánh các hành động tại cùng một trạng thái.

Cách Sarsa chọn hành động kế tiếp và cách Q-learning dùng hành động có giá trị lớn nhất **không rút ra được từ trang chiếu** `L07-1-02`.

Đây là phần ôn tập kiến thức Bài 06. Em có thể tiếp tục theo dõi mạch mở đầu mà chưa cần xem lại hai thuật toán chi tiết.

#### Xấp xỉ hàm bằng một tham số — `L07-1-05`–`L07-1-08`

**Ý tưởng.** Dùng cùng một hệ số để tính giá trị của nhiều trạng thái thông qua đặc trưng của chúng.

Với xe đua, em làm được các việc sau:

1. Nhìn trạng thái để xác định mức nóng.
2. Gán mức nóng bằng một cho Mát và bằng hai cho Nóng.
3. Nhân mức nóng với hệ số cần học để có dự đoán.
4. Khi hệ số thay đổi, tính lại dự đoán ở cả hai trạng thái.
5. So sánh hai dự đoán với giá trị thật.

Điểm khác bảng tra là một lần sửa hệ số có thể làm thay đổi nhiều dự đoán. Trên xe đua, mức thay đổi ở Nóng gấp đôi mức thay đổi ở Mát.

Em cũng nhìn thấy một giới hạn. Hai dự đoán không thể trái dấu, trong khi giá trị thật ở Mát dương và ở Nóng âm. Do đó, dù chọn hệ số nào, em cũng không thể dự đoán đúng cả hai trạng thái.

Tuy nhiên:

- `L07-1-06`–`L07-1-07` — Cách chuyển từ dữ liệu của một lượt sang việc sửa hệ số, **không rút ra được từ trang chiếu**.
- `L07-1-08` — Vì sao hệ số tăng đúng bảy phần mười sáu, **không rút ra được từ trang chiếu**. Em có thể dùng con số này như dữ kiện của câu hỏi.
- `L07-1-07`–`L07-1-08` — Việc dự đoán ở Nóng thay đổi có làm nó chính xác hơn hay không, **không rút ra được từ trang chiếu** nếu chưa biết dự đoán ban đầu.

#### Bốn thuật toán sẽ học — `L07-1-03`, `L07-1-04`

Từ sơ đồ hai hàng, em kể được hướng đi của bài:

- Monte Carlo gradient dùng cho dự đoán.
- TD(0) bán gradient là cải tiến tiếp theo của nhánh dự đoán.
- Sarsa bán gradient chuyển sang học giá trị hành động để điều khiển.
- Q-learning bán gradient là cải tiến tiếp theo của nhánh điều khiển.

Cách từng thuật toán cập nhật tham số, lý do dùng gradient hay bán gradient và giới hạn cụ thể dẫn đến từng cải tiến **không rút ra được từ trang chiếu** `L07-1-03`, `L07-1-04`.

Đây là những nội dung được báo trước để học ở các mạch sau. Sơ đồ hiện tại đã giúp em phân biệt được hai nhánh bài toán.

### 1.3. Các công thức chính

#### `L07-1-02` — Cập nhật dạng bảng

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em hiểu từng thành phần như sau:

- \(s\) là trạng thái đang được cập nhật.
- \(V(s)\) bên phải là giá trị cũ đang lưu.
- \(Y\) là giá trị mà lần cập nhật này hướng tới.
- \(Y-V(s)\) là sai số, cho biết cần sửa theo chiều nào và chênh lệch bao nhiêu.
- \(\alpha\) là bước học, quyết định lấy bao nhiêu phần của sai số.
- Vế trái là nơi ghi giá trị mới.

Hai cách chọn mục tiêu là

\[
Y=G_t,\qquad
Y=R_{t+1}+\gamma V(S_{t+1}).
\]

Ở cách thứ nhất, mục tiêu là lợi tức. Ở cách thứ hai, mục tiêu gồm phần thưởng vừa nhận và giá trị ước lượng của trạng thái kế tiếp sau khi chiết khấu.

Ba ngoặc chú giải giúp em đọc được phép cập nhật. Tên gọi chung của \(Y\) và vai trò của \(G_t\) vẫn phải nhớ từ Bài 05.

#### `L07-1-06` — Hai hàm cần học

\[
\hat v(s,w)\approx v_\pi(s).
\]

Em hiểu rằng hàm bên trái cho một dự đoán tại trạng thái đang xét, còn bên phải là giá trị thật của chính sách. Hệ số cần được học sao cho dự đoán gần giá trị thật tại những trạng thái thường ghé.

\[
\hat q(s,a,w).
\]

Em đưa thêm hành động vào hàm để có thể so sánh các hành động ở cùng một trạng thái.

Cách xác định mức độ quan trọng của mỗi trạng thái và cách biến việc so sánh giá trị hành động thành mục tiêu tìm chính sách tốt **không rút ra được từ trang chiếu** `L07-1-06`.

#### `L07-1-07` — Hàm dự đoán trên xe đua

Từ tiêu đề cột và các hàng trong bảng, em đọc được

\[
\hat v(s,w)=w\,x(s).
\]

- \(x(s)\) là mức nóng của trạng thái, được chọn trước.
- \(w\) là hệ số cần học.
- Nhân hai đại lượng cho nhau cho ra giá trị dự đoán.

Thay mức nóng của hai trạng thái, em được

\[
\hat v(\mathrm M,w)=w,\qquad
\hat v(\mathrm N,w)=2w.
\]

Giá trị thật của Mát và Nóng lần lượt là

\[
\frac{24}{17},\qquad-\frac{84}{17}.
\]

Em có thể dùng dấu của hai phân số để kết luận không có hệ số phù hợp cho cả hai trạng thái.

Tuy nhiên:

- Nguồn của hai phân số và cách biết chúng là giá trị thật **không rút ra được từ trang chiếu** `L07-1-07`. Em chưa biết đây là kết quả đã tính ở bài trước hay kết quả suy ra từ hai lượt đang hiện trên hình.
- Vì sao Quá nhiệt có mức nóng bằng không **không rút ra được từ trang chiếu** `L07-1-07`. Theo nghĩa thông thường, Quá nhiệt phải nóng hơn Nóng.
- Hành động cụ thể tại từng chuyển của hai dải lượt chưa được ghi trực tiếp. Một số hành động phải suy ngược từ đồ thị và phần thưởng.

#### `L07-1-08` — Mức thay đổi ở Nóng

\[
2\cdot\frac7{16}=\frac78.
\]

Số hai là mức nóng tại Nóng. Phân số thứ nhất là mức tăng của hệ số dùng chung. Nhân chúng với nhau cho mức tăng của dự đoán ở Nóng.

Em phân biệt được mức tăng với giá trị mới. Em cũng hiểu vì sao đáp án bằng không tương ứng với cách suy nghĩ theo bảng tra.

Đây là phép tính em có thể tự giải thích đầy đủ nhất trong mạch.

---

## 2. Nhận định chung sau chỉnh sửa

**Bản mới đã giải quyết được điểm yếu lớn nhất của vòng trước về trình tự.** Sinh viên gặp hai bài toán trước khi xem ví dụ xe đua, thấy được giới hạn của bảng bằng số liệu cụ thể và có thể tự chứng minh rằng một hệ số không đủ để khớp hai giá trị thật.

Trong ba ưu tiên của lần nhận xét trước:

1. **Đặt rõ hai bài toán trước ví dụ — thực hiện khá tốt.** Cần hoàn thiện mục đích điều khiển và giả thiết chính sách cố định ở `L07-1-06`.
2. **Cho thấy cùng một cập nhật tác động khác nhau trên bảng và hàm có tham số — thực hiện một phần.** `L07-1-05` đã có hai ô độc lập, nhưng `L07-1-08` vẫn giải thích sự lan cập nhật chủ yếu bằng chữ và phép nhân.
3. **Nối việc không thể khớp giá trị thật với nhu cầu đo sai số — chưa hoàn thành trong mạch mở đầu.** Phần chung đã dự kiến câu nối tại `L07-2-04`. Sinh viên phải đi qua khá nhiều trang mới gặp lại vấn đề do `L07-1-07` đặt ra.

Điểm cần cải thiện nhất ở vòng này là giúp sinh viên nhận ra **một cập nhật có thể giúp một trạng thái và đồng thời làm trạng thái khác sai hơn**. Chính quan sát đó tạo động cơ tự nhiên cho sai số giá trị có trọng số.

Các đề xuất dưới đây giữ nguyên **10 trang, 14 phút của mạch 1 và 72 trang, 120 phút của toàn bài**.

## 3. Đối chiếu từng đề xuất của lần trước

### `L07-1-01` — Bìa

**Đã thực hiện đầy đủ.**

Bìa ngắn, không có câu luận điểm. Mạch mở đầu dùng bìa thay cho trang tiêu đề mạch riêng, phù hợp với cấu trúc đã duyệt.

Giữ nguyên.

### `L07-1-02` — Tiên quyết và quy ước

**Đã thực hiện tốt.**

Hai đề xuất quan trọng đều đã được tiếp thu:

- Ghi đủ “cặp trạng thái–hành động”.
- Đặt ngoặc dưới giá trị cũ, bước học và sai số.

Ba thành phần này tạo được khuôn đọc công thức có thể dùng lại ở các thuật toán sau. Việc giữ hai mục tiêu trên cùng một dòng cũng giúp so sánh Monte Carlo và TD(0).

**Điểm trừ nhẹ — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Phần chú giải chưa gọi \(Y\) là mục tiêu. Đây lại là đại lượng xuyên suốt bốn phương pháp của bài.

Đề xuất đổi dòng chú giải thành:

> (1) Giá trị cũ. (2) Bước học. (3) Sai số giữa mục tiêu và giá trị cũ.

Có thể dùng màu của \(Y\) để nối với hai biểu thức mục tiêu bên dưới. Giữ cả chú thích bằng chữ, tránh phụ thuộc riêng vào màu.

Không cần thêm định nghĩa về lợi tức, bước học, Sarsa hay Q-learning.

### `L07-1-03` — Mục tiêu học tập

**Chưa thực hiện đúng trong nội dung dùng để dựng trang.**

Phần “Quyết định” của `storyboard-mach.md` ghi rằng dòng thứ ba đã nêu cả dự đoán và điều khiển. Tuy nhiên, “Mặt trang” dẫn đến `storyboard-chung.md`, §1.3, nơi dòng thứ ba vẫn là:

> Chạy tay các thuật toán gradient, bán gradient.

**Điểm trừ — Ý đồ của mạch.**

Sinh viên vẫn có thể đọc đủ năm mục tiêu mà không nhận ra mình sẽ học cách điều khiển.

Đề xuất sửa trực tiếp dòng thứ ba trong §1.3:

> Chạy tay thuật toán dự đoán và điều khiển.

Dòng này nằm trong giới hạn 12 âm tiết. Tên thuật toán cụ thể đã có ở `L07-1-04`.

Cần đồng bộ nội dung nguồn của trang với phần “Quyết định”, tránh trường hợp người dựng làm đúng storyboard mà vẫn dựng ra phiên bản cũ.

### `L07-1-04` — Nội dung

**Đã thực hiện tốt phần lớn đề xuất.**

Hình đầu mỗi hàng đã phân biệt:

- Một trạng thái dẫn đến một giá trị để đánh giá chính sách.
- Một trạng thái với hai hành động dẫn đến các giá trị để so sánh hành động.

Mũi tên “từ trạng thái sang cặp” cũng đã thay cho cách diễn đạt trừu tượng trước đây.

**Điểm trừ nhẹ — Trực quan hóa; Liên kết ví dụ–toán.**

Mô tả “Mát → chậm, nhanh → \(\hat q\)” vẫn có khả năng được dựng thành hai nhánh nhập lại vào một giá trị duy nhất.

Đề xuất quy định rõ hình:

- Hàng dự đoán có một nút Mát và một đầu ra.
- Hàng điều khiển có hai nhánh tách biệt. Mỗi nhánh kết thúc tại một ô giá trị riêng.
- Đặt hai ô giá trị hành động thẳng hàng để người xem có thể so sánh.
- Chú thích hai đầu ra lần lượt là “Giá trị khi đi chậm” và “Giá trị khi đi nhanh”.

Nhờ vậy sinh viên hiểu lý do phải chuyển sang giá trị của cặp ngay từ hình.

Nếu hai cột không đủ rộng, nên sử dụng phương án đã dự kiến là danh sách phía trên, hình phía dưới.

### `L07-1-05` — Bảng tra khi trạng thái nhiều

**Đã thực hiện rất tốt đề xuất trực quan hóa.**

Đây là một trong hai trang cải thiện rõ nhất của bản mới.

Các số liệu đã đúng với Ví dụ 07.1 của `ghi-chu.md`:

- 9.216 ô.
- 1.896 ô đã ghé, chiếm khoảng 20,6%.
- 7.320 ô chưa ghé, chiếm khoảng 79,4%.
- 1.958 lượt kết thúc thật trong 2.000 lượt huấn luyện.

Việc bỏ tích vô hướng khỏi trang này cũng hợp lý. Sinh viên nhìn thấy nhu cầu thay bảng trước khi phải học cách biểu diễn hàm tuyến tính.

**Điểm trừ nhẹ — Ý đồ của mạch; Trực quan hóa.**

Hai nhãn “ô vừa sửa” và “ô kề: không đổi” chứng minh được tính độc lập của hai ô. Chúng chưa cho thấy rõ ô bên cạnh có thể chưa học được gì dù tương ứng với một trạng thái rất gần.

Đề xuất chỉnh hình hiện tại:

- Đổi nhãn dưới thanh thành “1.958 lượt kết thúc thật”.
- Vẽ hai vị trí của tàu chỉ khác nhau một chút về độ cao.
- Nối hai vị trí đến hai ô kề nhau trong bảng.
- Ô vừa ghé có mũi tên cập nhật.
- Ô chưa ghé ghi “Giữ giá trị khởi tạo”.

Như vậy hình truyền đạt được cả ba giới hạn của bảng trong cùng một bố cục: bảng lớn, ít ô có dữ liệu và không lan thông tin sang ô khác.

Không cần đưa thêm số liệu về 42 lượt bị cắt lên mặt trang.

### `L07-1-06` — Hai bài toán với xấp xỉ hàm

Đây là `L07-1-07` của bản trước.

**Đã thực hiện tốt về vị trí và hình thức, thực hiện một phần về nội dung.**

Đổi thứ tự hai trang là quyết định đúng. Bảng hai hàng đã đưa điều khiển lên ngang hàng với dự đoán, đồng thời loại bỏ các cụm “không đọc \(p\)” và “Xe đua: \(d=1\)” từng gây khó hiểu.

**Điểm trừ — Ý đồ của mạch; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Ba điều quan trọng vẫn chưa thật rõ trên mặt trang:

1. Chính sách được đánh giá trong bài toán dự đoán là cố định.
2. Bài toán điều khiển hướng đến một chính sách có giá trị cao. So sánh hành động mới là thao tác trung gian.
3. \(w\) là tham số học từ dữ liệu, còn đặc trưng được chọn trước.

Dòng mở hiện tại cũng gồm ba cụm rút gọn liên tiếp, chưa đáp ứng tốt yêu cầu câu đủ nghĩa.

**Đề xuất mặt trang**

> Tác tử học tham số \(w\) từ các lượt với đặc trưng chọn trước.

Hàng dự đoán:

> Với chính sách cố định, tìm dự đoán gần giá trị thật nơi thường ghé.

Hàng điều khiển:

> Dùng giá trị hành động để chọn chính sách có giá trị cao.

Đặt hai biểu thức toán hiện có vào cột đầu ra của bảng. Có thể dùng hai dòng công thức hiển thị trong hai hàng để dành chỗ cho lời giải thích.

Giữ hai giả thiết “không biết xác suất chuyển” và “lượt kết thúc hầu chắc chắn” bằng một dải hình đầu vào chung, chẳng hạn hình các lượt quan sát được và cột xác suất bị che. Cần đo lại tổng chữ sau khi chọn bố cục, ưu tiên giữ đủ nghĩa của hai bài toán trong trần 40.

**Về phi ví dụ — Mạch dẫn dắt.**

Phần “Cụm khái niệm” đã sửa đúng sai sót của lần trước. Bảng tra được xác nhận là trường hợp riêng của hàm tuyến tính. Tình huống cho phép tác tử đọc xác suất chuyển cũng là một phi ví dụ thích hợp đối với giả thiết không biết mô hình.

Tuy nhiên, phi ví dụ này vẫn chỉ nằm trong ghi chú diễn giả. Sinh viên chưa nhìn thấy sự khác nhau giữa hai tình huống.

Đề xuất dùng chính đồ thị tại `L07-1-07` để minh họa, như trình bày dưới đây.

### `L07-1-07` — Xe đua với một tham số

Đây là `L07-1-06` của bản trước.

**Đã thực hiện tốt nhất trong các trang được sửa.**

Bảng hai hàng đã giải quyết được ba vấn đề cũ:

- Phân biệt rõ dự đoán và giá trị thật.
- Xác định đúng thứ tự Mát, Nóng.
- Cho phép chứng minh sự bất khả khớp bằng dấu của hai giá trị.

Hai dải lượt hiện dần cũng đã có đúng trạng thái và phần thưởng của Ví dụ 07.2. Chính sách chọn đều, hệ số chiết khấu và đặc trưng mức nóng đều đúng.

**Điểm trừ — Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Trực quan hóa.**

Còn bốn chi tiết nên sửa trước khi dựng.

#### a. Giải thích nguồn của giá trị thật

Hai phân số xuất hiện bên cạnh hai lượt có thể khiến sinh viên tưởng rằng đây là các giá trị thu được bằng cách lấy trung bình hai lượt.

Trong khi đó, chúng là kết quả của Ví dụ 04.1. Các lượt là dữ liệu để học và giá trị thật là mốc để đánh giá.

Đề xuất đặt nhãn ngắn ngay trên cột:

> **Nhắc lại:** Giá trị thật từ Bài 04.

Không cần giải lại phương trình Bellman.

#### b. Làm rõ trạng thái kết thúc

Ghi “Quá nhiệt (Q, kết thúc)” trên nút cuối và dùng viền kép để phân biệt.

Nhãn \(x=0\) dưới nút này nên đi cùng chú thích “Kết thúc lượt”. Khi đó sinh viên hiểu số không là quy ước của hàm đặc trưng tại trạng thái kết thúc.

#### c. Ghi hành động trực tiếp trên hai dải lượt

Dải của lượt thứ nhất cần cho thấy lần lượt:

- Nhanh, nhận 2.
- Chậm, nhận 1.
- Nhanh, nhận 2.
- Nhanh, nhận −10.

Dải của lượt thứ hai lần lượt là chậm, nhanh, nhanh với phần thưởng 1, 2, −10.

Dùng nét liền cho chậm và nét đứt cho nhanh, kèm nhãn hành động đã thống nhất. Đây là dữ liệu rất quan trọng cho `L07-4-07` và `L07-5-03`.

#### d. Đưa mốc ban đầu lên hình

Bản đồ chung §1.5 xác định \(w=0\) là mốc thô ở bước ví dụ. Mặt trang hiện tại để mốc này trong ghi chú diễn giả.

Đề xuất cho bảng dự đoán hiện lần đầu với hai ô đều bằng 0. Sau đó mới hiện dạng tổng quát \(w,2w\) và hai giá trị thật.

Hai con số 0 giúp sinh viên có điểm xuất phát cụ thể trước câu hỏi tiếp theo.

Câu kết nên đổi thành:

> Hai dự đoán không thể trái dấu, trong khi hai giá trị thật trái dấu.

Cách viết này bao quát cả trường hợp \(w=0\), đồng thời giữ được lập luận ngắn gọn.

#### e. Hoàn thiện phi ví dụ bằng một lớp hình

Giữ nguyên xe đua, chính sách, đặc trưng và hai lượt. Cho hiện một lớp riêng mở cột xác suất chuyển, kèm nhãn “Tác tử biết xác suất chuyển”.

Lớp này chỉ thay đổi một giả thiết của bài toán tại `L07-1-06`. Không cần tính thêm bất kỳ giá trị nào.

Để tránh hình quá tải, có thể đưa lớp đối chiếu này vào hình đầu vào của `L07-1-06`, trước khi hiện các dải lượt tại `L07-1-07`.

### `L07-1-08` — Câu hỏi về lan cập nhật

**Đã thực hiện một phần. Đây là trang đáng ưu tiên chỉnh tiếp nhất.**

Bản mới đã:

- Nêu rõ mức tăng của \(w\) trong đề bài.
- Giữ ba phương án ứng với ba cách suy nghĩ khác nhau.
- Giải thích cả hai phương án sai.
- Hiển thị phép nhân dẫn đến kết quả.
- Đặt lời giải ở lớp hiện dần.

Bỏ phương án thứ tư là hợp lý vì nó trùng phần lớn hiểu nhầm của phương án A.

**Điểm trừ — Hiểu trực quan thuật toán; Trực quan hóa; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.**

Đề xuất quan trọng nhất của vòng trước về hình hai nhánh chưa được thực hiện. Câu “vì Nóng nhân \(w\) với 2” cũng chưa thật tự nhiên vì chủ thể thực hiện phép nhân là hàm dự đoán.

#### Đề xuất hình khi hiện lời giải

Giữ nguyên câu hỏi và ba phương án. Sau khi sinh viên chọn, hiện hình hai hàng.

**Hàng trên — Bảng tra**

- Hai ô Mát và Nóng đứng độc lập.
- Ô Mát tăng \(7/16\).
- Ô Nóng có mức thay đổi bằng 0.
- Không có đường truyền giữa hai ô.

**Hàng dưới — Tham số dùng chung**

- Một nút ở giữa ghi mức tăng của \(w\) là \(7/16\).
- Nhánh thứ nhất ghi “nhân 1”, kết thúc tại Mát với mức tăng \(7/16\).
- Nhánh thứ hai ghi “nhân 2”, kết thúc tại Nóng với mức tăng \(7/8\).
- Làm sáng nhánh thứ hai khi hiện phép tính.

Lời giải có thể rút thành:

> **Lời giải:** C đúng vì hai trạng thái dùng chung hệ số. A ứng với bảng tra. B bỏ qua mức nóng của Nóng.

Hình đảm nhiệm phần thay số. Không cần lặp lại toàn bộ số liệu trong lời giải.

#### Nên bổ sung một quan sát quan trọng hơn

Nếu bắt đầu từ \(w=0\) như đề xuất ở `L07-1-07`, có thể dùng hai trục số nhỏ:

- Trục Mát có mốc 0, mũi tên tới \(7/16\), giá trị thật \(24/17\) nằm phía trước.
- Trục Nóng có mốc 0, mũi tên tới \(7/8\), giá trị thật \(-84/17\) nằm phía ngược lại.

Dòng kết trên hình:

> Dự đoán ở Mát gần đúng hơn, còn ở Nóng sai hơn.

Đây là một kết quả mạnh về trực giác. Sinh viên vừa thấy được khả năng khái quát hóa, vừa thấy rằng một cập nhật lan sang trạng thái khác chưa chắc có lợi.

Nếu bố cục không chứa được đồng thời hai dạng hình, ưu tiên hình hai nhánh tại `L07-1-08` và dùng hai trục số làm hình mở đầu của `L07-2-04`. Không thêm trang.

### `L07-1-09` — Ứng dụng

**Đã thực hiện khá tốt phương án giữ năm ứng dụng, nhưng chưa xử lý hết các vấn đề về nguồn và tên gọi.**

Việc chia hai nhóm dự đoán và điều khiển đã giúp hình liên hệ với hai bài toán. Ba ứng dụng nghiên cứu đã có tác giả và năm.

**Điểm trừ — Trực quan hóa; Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Có ba điểm cần xử lý.

#### a. Hai ứng dụng thực hành chưa có nguồn trên hình

Lunar Lander và Flappy Bird chưa được gắn nguồn trực tiếp như ba hàng còn lại.

Đề xuất ghi dưới hai tên tương ứng:

- “Bài thực hành Lunar Lander”.
- “Bài thực hành Flappy Bird”.

Nguồn đối chiếu là Tình huống 07.1 và 07.2 trong `ghi-chu.md`.

#### b. Có sự không thống nhất giữa các tệp

- `L07-1-09`, phần “Quyết định”, nói đã giải nghĩa DRAM. Mặt trang vẫn chỉ ghi “bộ nhớ DRAM”.
- `storyboard-chung.md`, §1.8, vẫn mô tả hình có “Atari trước DQN” và câu nối giải thích DQN.
- `storyboard-mach.md` lại chủ động bỏ DQN.

Nên thống nhất theo bản mới, giữ tên Atari 2600 và bỏ các mô tả cũ về DQN khỏi §1.8.

Với ứng dụng bộ nhớ, chỉ cần dùng tên “Bộ điều khiển bộ nhớ” nếu không cần phân biệt loại bộ nhớ. Nếu giữ DRAM, phải giải thích ở lần đầu.

#### c. Hình năm hàng vẫn có nguy cơ trở thành danh sách để nhớ tên

Phương án ưu tiên của lần trước vẫn có giá trị. Có thể làm nổi bật hai ứng dụng đại diện:

- **Dự đoán.** Lunar Lander từ 9.216 ô của `L07-1-05` chuyển sang 156 đặc trưng và một giá trị dự đoán.
- **Điều khiển.** Bộ điều khiển bộ nhớ của İpek và cộng sự (2008) dùng giá trị hành động để chọn lệnh.

Hai hàng này giúp sinh viên tự chỉ ra đặc trưng, hệ số được học và quyết định cuối cùng của hệ thống.

Nếu giữ hàng cờ đam Samuel (1959), nên ghi rõ việc chấm điểm thế cờ. Ghi chú mô tả việc điều chỉnh hệ số theo kết quả tìm kiếm minimax, nên tránh tạo ấn tượng đây chính là bài toán đánh giá một chính sách cố định bằng Monte Carlo gradient.

### `L07-1-10` — Vấn đề trung tâm

**Đã thực hiện đầy đủ. Giữ nguyên.**

> **Câu hỏi:** Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?

Câu hỏi khớp với ghi chú và phần chung.

Theo NT11, không bổ sung câu trả lời, hình hoặc hộp thứ hai. Phần cần cải thiện là động cơ dẫn đến câu hỏi này ở `L07-1-07`–`L07-1-09`.

---

## 4. Kiểm tra trình tự NT-RL-14

### 4.1. Trình tự riêng của mạch mở đầu

Thứ tự bản mới là:

> Bìa → tiên quyết → mục tiêu → nội dung → giới hạn bảng → hai bài toán → ví dụ xe đua → câu hỏi → ứng dụng → vấn đề trung tâm.

**Đã sửa đúng lỗi trình tự lớn của vòng trước.**

`L07-1-06` hiện đứng trước `L07-1-07`. Sinh viên biết hai bài toán cần giải trước khi gặp ví dụ cụ thể.

Câu hỏi ở `L07-1-08` kiểm tra một hệ quả trực tiếp của ví dụ. Tính chất tổng quát về lan cập nhật vẫn được đặt ở `L07-2-03`, sau ứng dụng, phù hợp với NT-RL-14.

**Điểm trừ còn lại — Mạch dẫn dắt, `L07-1-06`–`L07-1-09`, `L07-2-04`.**

- Đặc tả hai bài toán còn thiếu sự đối chiếu giữa đánh giá chính sách cố định và tìm chính sách có giá trị cao.
- Mốc thô của bước ví dụ chưa hiện trên mặt trang.
- Phi ví dụ của giả thiết không biết mô hình vẫn nằm ngoài phần sinh viên đọc được.
- Sau khi chứng minh không thể khớp đồng thời hai giá trị thật, mạch chuyển sang câu hỏi về mức tăng, rồi ứng dụng, nhưng chưa chỉ ra vì sao cần một tiêu chuẩn cân sai số.

Các điều chỉnh tại `L07-1-06`–`L07-1-08` ở mục 3 giải quyết được cả bốn vấn đề mà không cần đổi thứ tự lần nữa.

### 4.2. Bài toán dự đoán — Monte Carlo gradient và TD(0) bán gradient

Đối chiếu theo mười bước với `storyboard-chung.md`, §1.5–§1.10 và `ghi-chu.md`.

1. **Bài toán — `L07-1-05`, `L07-1-06`.** Đúng vị trí. Trừ nhẹ **Mạch dẫn dắt** vì cần hiện rõ chính sách cố định, dữ liệu từ các lượt và vai trò của tham số học được.

2. **Ví dụ — `L07-1-07`.** Đã có chính sách chọn đều, \(\gamma=1/2\), đặc trưng mức nóng và hai lượt Bài 05. Trừ nhẹ **Mạch dẫn dắt** vì \(w=0\) mới là mốc thô trong phần mô tả cho người viết. Đưa hai dự đoán ban đầu bằng 0 lên hình.

3. **Ứng dụng có nguồn — `L07-1-09`.** Đúng vị trí. Đã có nguồn nghiên cứu. Cần bổ sung nhãn nguồn cho ứng dụng Lunar Lander để khép lại ví dụ bảng tra ban đầu.

4. **Tính chất — `L07-2-01`–`L07-2-07`.** Đúng kế hoạch. Có hàm tuyến tính, lan cập nhật, phân bố ghé \(\mu\), sai số giá trị và cực tiểu. `L07-2-04` nên dùng lại trực tiếp hình Mát gần đúng hơn, Nóng sai hơn để dẫn đến nhu cầu cân sai số.

5. **Ý tưởng và một cập nhật tính tay — `L07-2-08`.** Đúng. Lượt thứ nhất cho \(G_0=7/4\), bước học \(1/4\), đặc trưng tại Mát bằng 1 và hệ số ban đầu bằng 0. Kết quả là \(7/16\), chính là dữ kiện ở `L07-1-08`.

6. **Thuật toán và chạy tay — `L07-2-09`, `L07-2-10`.** Đúng thứ tự dự kiến. Có hai thủ tục con tính lợi tức và cập nhật gradient. Trang chạy tay ngay sau listing, mỗi lần hiện thêm một hàng trên cùng hai lượt. Cần giữ thứ tự tính lợi tức ngược rồi cập nhật tham số xuôi theo các lần ghé.

7. **Cài đặt — `L07-2-11`.** Đúng vị trí. Nên tập trung vào việc lưu lượt, xử lý lượt bị cắt, tính lợi tức và dùng tham số mới sau mỗi lần cập nhật. Không cần mã thực thi trên trang.

8. **Đánh giá — `L07-2-12`–`L07-2-14`.** Có cực tiểu, điều kiện hội tụ, ý tưởng chứng minh, chi phí và hai loại sai số. Bản đồ chưa xác nhận đầy đủ cách trình bày độ chệch–phương sai trên mặt trang. Cần phân biệt lợi tức không chệch với sai số biểu diễn vẫn tồn tại khi đã hội tụ.

9. **Cải tiến — `L07-3-01`–`L07-3-10`.** Đúng vòng rút gọn. Giới hạn có số là phải chờ bốn chuyển ở lượt thứ nhất. TD(0) cập nhật ngay sau chuyển đầu, cho \(w=1/2\). Có ý tưởng, giải thích bán gradient, dòng thay đổi, chạy tay cạnh Monte Carlo và đánh giá điểm cố định. Việc không dành trang cài đặt riêng cho vòng này phù hợp với luật.

10. **Câu hỏi và bài tập — `L07-2-15`, `L07-2-16`, `L07-3-11`, `L07-3-12`.** Đúng bố trí cuối từng mạch. Câu hỏi về lần ghé đầu và câu hỏi về tỉ số sai số đều kiểm tra được hiểu nhầm thực chất. Cần bảo đảm `L07-3-11` cung cấp đủ dữ kiện để tính hoặc suy ra tỉ số trước khi hiện lời giải.

**Kết luận.** Nhánh dự đoán đạt trình tự một vòng đủ và một vòng rút gọn theo kế hoạch. Các chỗ chưa hoàn chỉnh tập trung ở mức độ thể hiện bước bài toán, ví dụ và liên kết sang tính chất.

### 4.3. Bài toán điều khiển — Sarsa và Q-learning bán gradient

1. **Bài toán — `L07-1-06`, `L07-4-01`.** Đã có đầu ra \(\hat q(s,a,w)\) ngay trong mở đầu. Đây là cải thiện lớn. Trừ nhẹ **Mạch dẫn dắt** vì mục đích tìm chính sách có giá trị cao vẫn cần được nêu ở `L07-1-06`. Định nghĩa đầy đủ tiếp tục đặt ở `L07-4-01`.

2. **Ví dụ — `L07-4-02`.** Đúng kế hoạch sử dụng lại xe đua. Cần cho thấy mức nóng vẫn giữ nguyên, còn hệ số được đặt theo hành động. Đây là sự mở rộng của cách biểu diễn đã học.

3. **Ứng dụng có nguồn — `L07-4-03`.** Đúng vị trí trước tính chất. Nên khai thác sâu một ứng dụng điều khiển đã giới thiệu ở `L07-1-09`, chẳng hạn cách bộ điều khiển bộ nhớ so sánh giá trị các lệnh. Chưa đủ dữ liệu để xác nhận nguồn cụ thể trên mặt trang.

4. **Tính chất — `L07-4-04`.** Đúng. Mức nóng dương ở cả Mát và Nóng làm thứ tự hai hành động giống nhau tại hai trạng thái. Đây là nguyên nhân lớp chính sách tham lam bị giới hạn. Hình nên cho thấy hai hàng cùng ưu tiên một cột hành động.

5. **Ý tưởng và một cập nhật tính tay — `L07-4-05`.** Đúng. Mục tiêu đầu bằng 2, tham số mới bằng \((0;1/2)\). Nên làm sáng riêng thành phần của hành động nhanh để sinh viên nhìn thấy vì sao thành phần chậm không đổi.

6. **Thuật toán và chạy tay — `L07-4-06`, `L07-4-07`.** Đúng thứ tự. Có thủ tục chọn hành động và thủ tục tính mục tiêu Sarsa. Hai lượt của `L07-1-07` cần được giữ nguyên cả trạng thái, hành động và phần thưởng.

7. **Cài đặt — `L07-4-08`.** Đúng vị trí. Điểm quan trọng nhất là hành động kế tiếp được dùng để tính mục tiêu cũng là hành động được thực hiện ở chuyển sau.

8. **Đánh giá — `L07-4-09`.** Có điểm dừng nhất quán và phân biệt trường hợp chính sách cố định với chính sách thay đổi. Bản đồ vẫn chưa xác nhận rõ phần độ chệch–phương sai và chi phí. Nên giữ một dòng về sai lệch có thể đến từ ước lượng kế tiếp, nhiễu do lấy mẫu hành động và chi phí so sánh các hành động.

9. **Cải tiến — `L07-5-01`–`L07-5-08`.** Đúng vòng rút gọn. Hạn chế được định lượng bằng giá trị \(743/729\) khi Sarsa còn thăm dò. So sánh mục tiêu \(21/8\) với \(5/2\) trên cùng một chuyển là lựa chọn tốt. Trang `L07-5-02` cần thể hiện cả sự thay đổi mục tiêu và thời điểm chọn hành động kế tiếp.

10. **Câu hỏi và bài tập — `L07-4-10`, `L07-4-11`, `L07-5-09`–`L07-5-11`.** Đúng bố trí dự kiến. Bài 07.8 kết thúc mạch Sarsa. Bài tổng hợp 07.6 đổi số đặt cuối mạch nội dung cuối, có trang lời giải riêng. Cần giữ nhãn “Lời giải:” trên `L07-5-11`.

**Kết luận.** Nhánh điều khiển đã có vị trí rõ trong mạch mở đầu và cấu trúc đúng ở mạch 4–5. Bản mới khắc phục được tình trạng chỉ nhắc tên điều khiển mà chưa cho biết đối tượng cần học.

### 4.4. Phạm vi có thể xác nhận

`storyboard-chung.md` kết thúc tại tiêu đề mục 3 “Mục từng trang”. Bộ tệp được cung cấp chưa có mặt trang chi tiết của mạch 2–6, SVG thực tế, listing và `exercises.md`.

Do đó, phần kiểm tra trên xác nhận được **thứ tự, nội dung dự kiến và sự phù hợp với ghi chú**. Chưa thể xác nhận đầy đủ số dòng mã giả, fragment thực tế, nội dung từng dòng khóa tiêu đề mạch, mật độ sau khi dựng và sự khớp nguyên văn của bài tập 07.8.

Tôi không trừ điểm mạch 1 cho những nội dung chưa đủ dữ liệu kiểm tra ở các mạch sau.

---

## 5. Kiểm tra tính chính xác và ranh giới kiến thức

### 5.1. Quan hệ tổng quát–riêng

**Đề xuất vòng trước đã được tiếp thu đúng về bản chất.**

Phần “Cụm khái niệm” của mạch 1 đã nhận diện đúng bảng tra là trường hợp riêng của hàm tuyến tính.

Tại `L07-2-02`, cần bảo đảm mặt trang sử dụng đúng hai câu:

- Dạng bảng là **trường hợp riêng** của xấp xỉ tuyến tính với đặc trưng chỉ thị của từng trạng thái.
- Gộp trạng thái là **trường hợp riêng** của xấp xỉ tuyến tính với đặc trưng chỉ thị của từng nhóm.

`storyboard-chung.md`, §1.5, vẫn cho phép cách viết “cho lại”. Với hai quan hệ tác giả yêu cầu đích danh, nên thống nhất dùng cụm “trường hợp riêng”.

Hình ba cột trên cùng xe đua vẫn là phương án trực quan phù hợp:

- Mức nóng cho hai dự đoán \(w,2w\).
- Chỉ thị từng trạng thái cho hai dự đoán \(w_1,w_2\).
- Gộp hai trạng thái cho hai dự đoán \(w,w\).

Cả ba đều tuyến tính theo tham số.

### 5.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Điểm trừ — Mạch dẫn dắt; Cân bằng trực giác–chứng minh, `L07-1-06`–`L07-1-09`.**

Bản mới đã sửa thứ tự định nghĩa và ví dụ. Quan hệ giữa các khái niệm cũng được phân biệt tốt hơn. Phần phi ví dụ còn thiếu trong nội dung người học trực tiếp nhìn thấy.

Nên phân biệt ba trường hợp để tránh tiếp tục nhầm vai trò:

- **Bài toán dự đoán với giả thiết không biết mô hình**, `L07-1-06`–`L07-1-07`. Phi ví dụ phù hợp là giữ nguyên mọi dữ kiện, chỉ cho phép tác tử đọc xác suất chuyển.
- **Hàm tuyến tính theo tham số**, `L07-2-01`–`L07-2-02`. Phi ví dụ có sẵn ở Ví dụ 07.3 là \(\max(0,w x(s))\), giữ nguyên đặc trưng và thay đổi tính tuyến tính theo tham số.
- **Khái quát hóa**, `L07-1-08`, `L07-2-03`. Hai đặc trưng chỉ thị độc lập cho thấy cập nhật ở Mát không lan sang Nóng. Đây là đối chiếu thích hợp với hiện tượng lan cập nhật.

Trong mỗi trường hợp, có thể dùng lại hình xe đua và thay đúng một thuộc tính. Không cần tạo một ví dụ tính tay thứ hai.

### 5.3. Kiểm tra các con số của ví dụ chung

Tôi đã tính lại các cập nhật trên hai lượt bằng phân số, với bước học \(1/4\) và hệ số chiết khấu \(1/2\).

**Dự đoán — `L07-1-08`, `L07-2-08`, `L07-3-02`.**

Lượt thứ nhất có lợi tức đầu:

\[
G_0
=2+\frac12\left(1+\frac12\left(2-\frac{10}{2}\right)\right)
=\frac74.
\]

Cập nhật Monte Carlo gradient đầu tiên:

\[
w=0+\frac14\left(\frac74-0\right)\cdot1
=\frac7{16}.
\]

Dự đoán ở Nóng tăng đúng \(7/8\).

TD(0) bán gradient có mục tiêu đầu bằng 2 và cho \(w=1/2\).

Sau cả hai lượt, hai thuật toán dự đoán đều cho \(w=-5\) với bước học hằng đã chọn. Đây là kết quả chạy tay hữu hạn. Không dùng kết quả này để kết luận hai thuật toán có cùng điểm hội tụ.

**Điều khiển — `L07-4-07`, `L07-5-01`, `L07-5-03`.**

Ở chuyển thứ ba của lượt đầu, hai thuật toán có cùng tham số trước cập nhật là \((5/8;1/2)\).

- Sarsa dùng hành động nhanh đã chọn, có mục tiêu \(5/2\).
- Q-learning dùng giá trị lớn nhất ở Nóng, có mục tiêu \(21/8\).

Sau hai lượt, kết quả đúng là:

\[
w_{\text{Sarsa}}=\left(\frac3{32};-5\right),
\qquad
w_{\text{Q-learning}}=\left(\frac{51}{64};-5\right).
\]

Các số trong bản đồ chung khớp với ghi chú.

### 5.4. Monte Carlo gradient, TD bán gradient và cận sai số

**Các trang cần giữ chính xác — `L07-2-12`–`L07-2-14`, `L07-3-03`, `L07-3-06`–`L07-3-11`.**

Với phân bố ghé của chính sách chọn đều

\[
\mu=\left(\frac34;\frac14\right),
\]

hai nghiệm được kiểm lại là

\[
w_{\mathrm{MC}}=-\frac{96}{119},
\qquad
w_{\mathrm{TD}}=-\frac{36}{35}.
\]

Đối với TD trên ví dụ này,

\[
\mathbf A=\frac{35}{32},\qquad
\mathbf c=-\frac98,
\]

nên nghiệm của \(\mathbf Aw=\mathbf c\) đúng bằng \(-36/35\).

Các sai số giá trị tương ứng là

\[
\overline{\mathrm{VE}}(w_{\mathrm{MC}})
=\frac{13068}{2023}\approx6{,}460,
\]

\[
\overline{\mathrm{VE}}(w_{\mathrm{TD}})
=\frac{331056}{50575}\approx6{,}546.
\]

Tỉ số là

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}\approx1{,}0133.
\]

Bản đồ chung đã định hướng đúng. Khi dựng, cần giữ rõ các phân biệt sau:

- `L07-2-12` — Monte Carlo gradient tuyến tính với mọi lần ghé hội tụ về cực tiểu của sai số giá trị dưới các giả thiết của Định lý 07.12. Cực tiểu này vẫn có thể khác 0.
- `L07-3-03`, `L07-3-06` — Hướng TD bán gradient nói chung không phải gradient của \(\overline{\mathrm{VE}}\).
- `L07-3-08` — Định lý hội tụ TD tuyến tính yêu cầu dữ liệu theo chính sách đang đánh giá, \(\mu\) là phân bố ghé của chính sách đó, đặc trưng đủ hạng trên các trạng thái có trọng số dương, phần thưởng và đặc trưng bị chặn cùng điều kiện bước học Robbins–Monro. Giữ các giả thiết về lượt và không gian hữu hạn như Định lý 07.19.
- `L07-3-10` — Cận (9.14) được phát biểu cho **nhiệm vụ tiếp diễn**, với \(\mu\) là phân bố dừng của chính sách. Cần dùng thuật ngữ này để tránh nhầm với không gian trạng thái liên tục ở `L07-1-05`.
- `L07-3-11` — Tỉ số \(76/75\) là kết quả tính trực tiếp trên xe đua theo lượt.

Có một điểm sư phạm nên nhấn mạnh tại `L07-2-04`: hai lượt mẫu có tổng cộng bốn lần ghé Mát và ba lần ghé Nóng trước khi kết thúc. Tần suất mẫu đó khác \((3/4;1/4)\). Sinh viên cần biết \(\mu\) được tính từ phân bố ghé kỳ vọng của chính sách, tránh suy thẳng từ hai dải lượt mở đầu.

### 5.5. Sarsa, Q-learning và phản ví dụ phân kỳ

**Các trang cần kiểm — `L07-4-09`, `L07-5-01`–`L07-5-09`.**

Bản đồ chung đã giữ được điều chỉnh quan trọng từ lần trước, đó là gọi đúng phản ví dụ hai trạng thái là **TD(0) bán gradient trong bài toán dự đoán khác chính sách**.

Cần tiếp tục giữ bốn phân biệt:

1. `L07-4-09` — Điểm dừng nhất quán của Sarsa không tự động bảo đảm thuật toán hội tụ khi chính sách thay đổi theo tham số.
2. `L07-5-02` — Q-learning thay mục tiêu bằng giá trị cực đại và không còn cần chọn hành động kế tiếp trước khi cập nhật. Vì vậy mô tả trong §1.5 rằng vòng rút gọn “chỉ khác hàm mục tiêu” cần được sửa cho chính xác.
3. `L07-5-04` — Q-learning bán gradient không có bảo đảm hội tụ tổng quát.
4. `L07-5-05`–`L07-5-08` — Phản ví dụ với hệ số nhân \(9/8\) minh họa cơ chế bất ổn khi dùng chung tham số, bootstrap và học khác chính sách. Đây là mảnh phản chứng riêng theo ghi chú. Không trình bày nó như một lượt chạy Q-learning.

Riêng `L07-5-09`, §1.9 của phần chung giải thích phương án C sai vì xe đua có điểm dừng nhất quán. Lập luận này cần chặt hơn. Sự tồn tại của điểm dừng không chứng minh quỹ đạo cập nhật hội tụ.

Nên giải thích:

> Có đủ bộ ba bất ổn thì thuật toán có thể phân kỳ. Ba yếu tố này chưa đủ để kết luận mọi lần chạy đều phân kỳ.

Đây cũng là cách giữ nhất quán với kết luận về Sarsa ở mạch trước.

---

## 6. Phương án trực quan xuyên suốt nên ưu tiên

Thay đổi có giá trị nhất ở vòng tiếp theo là dùng lại **cùng một hình biểu diễn quan hệ giữa tham số và hai trạng thái** qua các trang sau.

### `L07-1-05` — Hai ô độc lập

Hai vị trí gần nhau của tàu dẫn đến hai ô riêng. Một ô nhận dữ liệu, ô kia vẫn giữ giá trị khởi tạo.

Sinh viên nhìn thấy giới hạn của bảng.

### `L07-1-07` — Một hệ số chi phối hai dự đoán

Một nút \(w\) tách thành hai nhánh nhân 1 và nhân 2. Mỗi nhánh kết thúc tại một hàng trong bảng dự đoán và giá trị thật.

Sinh viên nhìn thấy lý do không thể điều chỉnh độc lập hai trạng thái.

### `L07-1-08` — Một cập nhật lan sang trạng thái khác

Dùng lại đúng hai nhánh. Hiện lần lượt mức tăng ở hệ số, mức tăng ở Mát và mức tăng ở Nóng.

Sinh viên tự giải thích được phép nhân \(2\cdot7/16\).

### `L07-2-04` — Vì sao cần cân sai số

Đưa hai dự đoán sau cập nhật lên hai trục số, cùng các mốc giá trị thật.

Quan sát trên xe đua cho thấy ở Mát khoảng cách đến giá trị thật giảm, còn ở Nóng khoảng cách tăng.

Câu nối đề xuất:

> Một cập nhật giúp Mát nhưng làm Nóng sai hơn. Cần cân sai số theo mức độ thường ghé.

Đến đây việc giới thiệu \(\mu\) đã có động cơ cụ thể.

### `L07-2-08` — Nguồn gốc của mức tăng

Hiện phép tính Monte Carlo gradient trước nút \(w\):

\[
0+\frac14\left(\frac74-0\right)\cdot1
=\frac7{16}.
\]

Sau đó dùng lại nhánh đến Nóng.

Sinh viên nhận ra con số đã gặp ở câu hỏi mở đầu chính là kết quả của lần cập nhật đầu tiên trong thuật toán.

Chuỗi hình này nối được năm nội dung bằng một ví dụ duy nhất: giới hạn bảng, chia sẻ tham số, sai số biểu diễn, mục tiêu có trọng số và quy tắc cập nhật.

---

## 7. Kiểm tra luật trình bày và mật độ

### 7.1. Những yêu cầu đã đạt

- **Bìa — `L07-1-01`.** Không có câu luận điểm.
- **Mục tiêu — `L07-1-03`.** Có năm dòng, đúng giới hạn số mục.
- **Nội dung — `L07-1-04`.** Sáu dòng tương ứng sáu mạch, được phép vượt bốn mục theo ngoại lệ.
- **Câu hỏi nhanh — `L07-1-08`.** Có đề, phương án và lời giải hiện dần.
- **Vấn đề trung tâm — `L07-1-10`.** Đúng một hộp câu hỏi.
- **Giới hạn toàn bài — `storyboard-chung.md`, §2.** Sáu mạch, 72 trang, 120 phút. Không có đề xuất tăng số trang.
- **Mã nội bộ.** Chưa thấy mã trang hay mã dàn ý được đưa lên mặt trang. Các số trong ngoặc của chú giải công thức tại `L07-1-02` có chức năng đối chiếu toán học, phù hợp nếu được trình bày như nhãn công thức thông thường.

### 7.2. Số công thức nội dòng

**Điểm trừ — Trực quan hóa, `L07-1-07`, `L07-1-08`.**

Vấn đề này đã được nêu ở lần trước và vẫn còn trong bản mới.

- `L07-1-06` có bốn biểu thức nội dòng trong tiêu đề bảng và hai hàng. Đã ở sát trần.
- `L07-1-07` có chín biểu thức nội dòng nếu đếm phần câu và bảng theo ký hiệu Markdown, chưa kể ba nhãn đặc trưng trong hình.
- `L07-1-08` có sáu biểu thức nội dòng khi tính cả ba phương án và lời giải hiện dần. Chuyển riêng phép nhân sang công thức hiển thị chưa giải quyết hết vấn đề.

Đề xuất:

- `L07-1-07` chuyển quan hệ giữa hệ số và hai dự đoán thành một khối công thức hiển thị có hai hàng, đặt cạnh cột giá trị thật. Giữ nhãn mức nóng trong hình. Bỏ \(w\) khỏi câu kết bằng cách dùng câu về hai dự đoán không thể trái dấu.
- `L07-1-08` đưa mức tăng được cho vào nút tham số của hình. Trong lời giải dùng “hệ số” thay cho việc lặp lại ký hiệu. Giữ ba phương án và một phép tính hiển thị.

Các thay đổi này phục vụ việc đọc phép toán, không cần thu nhỏ chữ hoặc thay câu giải thích bằng ký hiệu.

### 7.3. Âm tiết và tải thông tin

`L07-1-07` là trang có nguy cơ quá tải cao nhất. Trong hai phút, sinh viên phải đọc đồ thị, hai lượt, ba giá trị đặc trưng, hai dự đoán, hai giá trị thật và một kết luận.

Nên quy định thứ tự hiện dần:

1. Đồ thị và đặc trưng.
2. Hai lượt.
3. Bảng dự đoán và giá trị thật.
4. Kết luận về dấu.

`L07-1-09` cần kiểm tra thêm độ dài nhãn của hình năm hàng. Phần chung cho biết phép đếm hiện tại chưa cộng đầy đủ nhãn hình.

Chưa trừ điểm vì kết quả đo âm tiết cuối cùng chưa có. Tuy nhiên, số công thức nội dòng ghi trực tiếp trong storyboard đã cho phép xác định các vị trí cần sửa ở mục 7.2.

### 7.4. Thuật ngữ và dòng khóa mạch

**Điểm trừ nhẹ — Liên kết ví dụ–toán, `L07-1-03`, `L07-1-04`, `L07-1-06`, `L07-1-09`.**

Một số tên xuất hiện ở mục tiêu và sơ đồ trước khi được giải thích, gồm bán gradient, điểm cố định TD và bộ ba bất ổn.

Trong trang định hướng, có thể giữ tên để giới thiệu cấu trúc học tập. Để người đọc có điểm tựa, nên đặt chú thích chức năng ngắn trong sơ đồ, chẳng hạn “Cập nhật sau mỗi chuyển” hoặc “Nguy cơ phân kỳ”. Chưa cần đưa định nghĩa kỹ thuật lên trang nội dung.

Riêng \(w\) ở `L07-1-06` và DRAM ở `L07-1-09` cần giải nghĩa ngay khi dùng trong phần trình bày nội dung.

Các dòng khóa `L07-2-00` đến `L07-6-00` chưa có trong bộ tệp được cung cấp nên chưa thể xác nhận. Khi dựng, giữ đúng cấu trúc tên mạch và các cụm kiến thức thu được, không thêm câu dẫn.

---

## 8. Thứ tự ưu tiên sửa trước khi dựng trang chiếu

**Ưu tiên 1 — `L07-1-07`, `L07-1-08`.** Hiện mốc dự đoán ban đầu, nguồn giá trị thật và hình lan cập nhật. Cho sinh viên thấy một lần sửa có thể giúp Mát nhưng làm Nóng sai hơn.

**Ưu tiên 2 — `L07-1-06`.** Hoàn thiện sự phân biệt giữa đánh giá chính sách cố định và tìm chính sách có giá trị cao. Gọi rõ \(w\) là tham số cần học.

**Ưu tiên 3 — `L07-1-03`, `L07-1-09`, `storyboard-chung.md`, §1.3, §1.8.** Đồng bộ những quyết định đã ghi nhận với nội dung thực tế dùng để dựng trang. Bổ sung nguồn của hai ứng dụng thực hành và xử lý tên viết tắt.

**Ưu tiên 4 — `L07-1-06`–`L07-1-09`.** Hoàn thiện phi ví dụ trên cùng đồ thị, giảm số công thức nội dòng và kiểm tra mật độ sau khi dựng hình.

**Ưu tiên 5 — `L07-2-04`, `L07-2-08`.** Dùng lại hình và con số của mạch mở đầu để sinh viên thấy mục tiêu sai số và quy tắc cập nhật xuất phát từ vấn đề vừa quan sát.

## 9. Câu hỏi cho tác giả

Không có điểm nào bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi không tính điểm trừ cho việc:

- Bìa không có câu luận điểm hay dòng khóa riêng.
- Trang vấn đề trung tâm chưa có câu trả lời.
- Mạch mở đầu chưa trình bày listing và quy tắc cập nhật đầy đủ của bốn thuật toán.
- Mạch mở đầu không định nghĩa lại kiến thức Bài 05–06.
- Các cải tiến không có trang cài đặt riêng.
- Mạch mở đầu không có trang bài tập cuối mạch như các mạch thuật toán.

Những điểm này phù hợp với vai trò của mạch và các quyết định đã chốt.

## 10. Bảng điểm

Bản mới tiến bộ rõ nhất ở **Ý đồ của mạch** và **Mạch dẫn dắt**. Trực quan hóa đã tốt hơn ở trang bảng tra và xe đua, nhưng quá trình lan cập nhật vẫn chưa được vẽ. Các tiêu chí phụ thuộc vào khả năng tự kể lại chưa đạt mốc 9.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Đã thấy nhu cầu thay bảng và hai bài toán, còn phải tự bổ sung mục đích điều khiển và nhu cầu cân sai số ở `L07-1-06`–`L07-1-08`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên giải thích được cập nhật dạng bảng và mức lan của hệ số, nhưng cơ chế chuyển từ sửa một ô sang sửa tham số vẫn cần được nối rõ hơn ở `L07-1-02`, `L07-1-08`. |
| Mạch dẫn dắt | 8 | Mốc 8. Đã sửa thứ tự bài toán trước ví dụ, còn thiếu phi ví dụ trên mặt trang và động cơ trực tiếp dẫn từ bất khả khớp đến sai số có trọng số. |
| Trực quan hóa | 8,5 | Mốc 8–9. Thanh độ phủ, sơ đồ hai nhánh bài toán và bảng xe đua đều mang ý chính, còn thiếu hình diễn tả quá trình lan cập nhật ở `L07-1-08`. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Hai lượt và quan hệ giữa mức nóng với dự đoán đã rõ, nhưng nguồn giá trị thật, mốc ban đầu và quy ước tại Quá nhiệt ở `L07-1-07` chưa được giải thích đầy đủ. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Lập luận bằng dấu trên xe đua ngắn và thuyết phục, còn thiếu đối chiếu trực quan giữa cập nhật có lợi và cập nhật làm tăng sai số. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Đã có khung cập nhật dùng lại và lý do chia sẻ tham số, còn thiếu liên kết trực tiếp giữa giới hạn biểu diễn, mục tiêu sai số và cách chọn hệ số học được. |
