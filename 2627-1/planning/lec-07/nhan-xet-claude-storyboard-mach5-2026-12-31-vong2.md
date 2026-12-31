# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 15 trang (L07-5-00, L07-5-11, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-01, L07-4-09, L07-5-02, L07-4-06, L07-5-03, L07-3-05, L07-5-04, L07-5-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 5 (bản sau chỉnh sửa): "Q-learning bán gradient và bộ ba bất ổn", Bài 07

Phạm vi: `L07-5-00`–`L07-5-11` (12 trang, 20 phút), đối chiếu với `nhan-xet-truoc.md`, `storyboard-chung.md` và ghi chú §5.1–§5.3, Bài tập 07.5 và 07.6. Tôi đã tính lại toàn bộ số trên mặt trang. Bảng chạy tay `L07-5-03`, các nghiệm $(\tfrac75;-\tfrac{19}{36})$ và $(\tfrac54;-\tfrac{179}{112})$, hệ số $\tfrac98$ và $\tfrac65$, các lũy thừa $(\tfrac98)^{39}\approx98{,}8$ và $(\tfrac98)^{40}\approx111{,}2$, và $\mathbf A=-\tfrac14+2=\tfrac74$ đều đúng. Có một lỗi đề bài ở `L07-5-10`(c), nêu ở mục 3.8.

---

## 1. Kể lại như sinh viên

*(Em chỉ đọc mục "Mặt trang" và hình dự kiến; em đã học Bài 05–06 và mạch 1–4.)*

### 1.1. Ý đồ của mạch

Ở mạch 4, Sarsa học giá trị của chính sách còn thăm dò: với $\varepsilon=\tfrac12$ được $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$. Em muốn dùng dữ liệu thăm dò mà vẫn học giá trị của chính sách tham lam. Q-learning bán gradient làm việc đó bằng cách lấy hành động tốt nhất ở trạng thái kế khi lập mục tiêu. Trên xe đua, cách này có điểm dừng nhất quán nhưng không có bảo đảm hội tụ tổng quát. Sau đó, một bài toán dự đoán hai trạng thái cho thấy tham số có thể tăng mãi, và em được gọi tên ba yếu tố gây ra chuyện đó: bộ ba bất ổn.

Có hai chỗ em không kể được:
- Q-learning có thật sự giải được giới hạn của Sarsa không, tức là giá trị học được cao hơn $\tfrac{743}{729}$ ra sao: **không rút ra được từ trang chiếu** `L07-5-04`. Số $\tfrac75$ có trên hình, nhưng không trang nào đặt nó cạnh $\tfrac{743}{729}$ hay nói vì sao nó lớn hơn.
- Trong mảnh hai trạng thái, "khác chính sách" nằm ở đâu, tức là ai là chính sách hành vi, ai là chính sách đích, và vì sao chuyển ra khỏi $s_2$ bị bỏ: **không rút ra được từ trang chiếu** `L07-5-05`, `L07-5-06`. Em chỉ thấy mũi tên gạch chéo ghi "không cập nhật".

### 1.2. Các phương pháp

**Q-learning bán gradient** (`L07-5-01`–`L07-5-04`)
- *Ý tưởng:* vẫn thăm dò khi hành động, nhưng mục tiêu lấy giá trị lớn nhất trong các hành động ở trạng thái kế.
- *Các bước:*
  1. Đặt tham số bằng không.
  2. Mỗi lượt, quan sát trạng thái đầu.
  3. Chọn hành động ε-tham lam theo tham số hiện tại rồi thực hiện, nhận thưởng và trạng thái kế.
  4. Nếu trạng thái kế là kết thúc, mục tiêu là phần thưởng. Nếu không, tính giá trị mọi hành động ở đó, lấy cái lớn nhất, nhân chiết khấu rồi cộng phần thưởng.
  5. Sửa tham số của cặp vừa đi theo độ lệch giữa mục tiêu và ước lượng.
  6. Chọn hành động kế bằng tham số vừa sửa.
  7. Dừng lượt khi gặp kết thúc hay hết độ dài tối đa.
- *Vì sao giải được vấn đề:* mục tiêu đo theo lựa chọn tốt nhất, không theo hành động thăm dò. Hình hai nhánh ở `L07-5-01` cho em thấy rõ: ở Nóng, nhánh chậm cho mục tiêu $\tfrac{21}8$, nhánh nhanh (Sarsa) cho $\tfrac52$, còn cặp được sửa là Mát–nhanh.
- *Khác Sarsa:* khác mục tiêu (cực đại thay vì hành động đã chọn) và khác thứ tự (chọn kế sau khi cập nhật, theo hình hai chuỗi khối ở `L07-5-02`). Chi phí $O(dm)$ đến từ việc xét $m$ hành động.
- *Chạy tay:* hai thuật toán tách nhau ở lượt 1, $t=2$. Ở lượt 2, $t=0$, hình cho thấy $w_{\mathrm{ch}}$ của Q-learning tăng lên $\tfrac{51}{64}$ còn của Sarsa giảm xuống $\tfrac3{32}$. Cuối cùng cả hai đều chọn chậm.
- *Chỗ em kể không được:*
  - Vì sao ở lượt 1, $t=3$ hai cột bằng nhau trở lại ($-5$): **không rút ra được từ trang chiếu** `L07-5-03`.
  - Vì sao Sarsa kéo $w_{\mathrm{ch}}$ xuống ở lượt 2, $t=0$: hình chỉ có hai mũi tên, không ghi giá trị kế mà mỗi thuật toán dùng ($\tfrac58$ so với $-5$), `L07-5-03`.
  - Dòng "chọn kế sau cập nhật" được tô là dòng đổi, nhưng trong bảng chạy tay các hành động được phát lại từ Bài 05, nên em không thấy dòng này đổi được gì: **không rút ra được từ trang chiếu** `L07-5-02`, `L07-5-03`.
  - Hai vector ở `L07-5-04` sinh ra từ đâu: em đoán là "như vòng ở mạch 4, chỉ đổi khối 'kế tiếp: tham lam'", nhưng không có hệ phương trình nào trên trang. Em cũng không phân biệt được "điểm dừng" với "hội tụ" ngoài câu "không có bảo đảm".

**TD(0) bán gradient học khác chính sách trên mảnh hai trạng thái** (`L07-5-05`, `L07-5-06`, `L07-5-10`, `L07-5-11`)
- *Ý tưởng:* hai trạng thái dùng chung một tham số; chỉ chuyển từ $s_1$ sang $s_2$ được cập nhật.
- *Các bước:* giá trị ở $s_2$ gấp đôi ở $s_1$. Đi $s_1\to s_2$ được thưởng 0. Mục tiêu là $\gamma$ nhân giá trị ở $s_2$. Khi $\gamma>\tfrac12$, mục tiêu lớn hơn ước lượng nên tham số tăng, kéo giá trị ở $s_2$ tăng theo, và lần sau sai số còn lớn hơn. Chuyển ra khỏi $s_2$ không được cập nhật nên không có gì kéo lại.
- *Khác trước:* đây là bài toán dự đoán, không còn chọn hành động. Tiêu đề và câu nối nói rõ điều này.
- *Chỗ em kể không được:*
  - Vì sao chuyển ra khỏi $s_2$ bị bỏ, và điều đó là "khác chính sách" ở chỗ nào: **không rút ra được từ trang chiếu** `L07-5-05`.
  - Ở `L07-5-06`, hàng "kéo về 0" có $s_2\to$ kết thúc, nhưng `L07-5-05` không nói $s_2$ đi đâu. Em không biết đây là cùng ví dụ hay một giả định mới, và trang cũng không nói lực kéo mạnh hơn lực đẩy: **không rút ra được từ trang chiếu** `L07-5-06`.
  - Dòng "TD(0) dự đoán trên xe đua: theo chuyển thật, mỗi cặp góp dương vào $\mathbf A$" nói điều gì, cặp ở đây là cặp gì, và kết luận ra sao: **không rút ra được từ trang chiếu** `L07-5-06`.

**Các phương pháp đối chiếu** (`L07-5-07`–`L07-5-09`)
- Q-learning dạng bảng không dùng chung tham số.
- TD(0) bán gradient với $\pi$ cố định không học khác chính sách.
- Monte Carlo gradient không bootstrap và không học khác chính sách.
- Hàng đầu (mảnh hai trạng thái) có đủ ba yếu tố và phân kỳ.

Em kể được "đủ ba yếu tố thì có thể phân kỳ, không buộc phân kỳ". Nhưng câu nối "Các phương pháp dưới đây hội tụ với giả thiết riêng" làm em bối rối vì hàng đầu phân kỳ (`L07-5-08`).

### 1.3. Các công thức chính

- **Mục tiêu cực đại** $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (`L07-5-01`):
  - $R_{t+1}$ là thưởng vừa nhận.
  - $\max_a\hat q$ là giá trị kế theo tham lam (có chú giải (1)).
  - $\gamma$ giảm trọng số tương lai.
  - Thay số: $2+\tfrac12\max(\tfrac54;1)=\tfrac{21}8$.

  Hai số $\tfrac54$ và $1$ trên hình không có đường tính $2\cdot\tfrac58$ và $2\cdot\tfrac12$. Em phải tự nhớ $x(\mathrm N)=2$.
- **Cập nhật** $w\leftarrow w+\alpha\delta_tx(S_t,A_t)$:
  - $\delta_2=\tfrac{21}8-\tfrac12$, trong đó $\tfrac12$ là $\hat q(\mathrm M,\mathrm{nh})$. Em suy được từ "$w=(5/8;1/2)$" và $x(\mathrm M)=1$.
  - $x(S_t,A_t)$ chọn thành phần được sửa, nên chỉ $w_{\mathrm{nh}}$ đổi.

  Em kể được.
- **Chi phí** $O(dm)$ (`L07-5-02`): $m$ hành động, mỗi hành động một tích độ dài $d$. Em kể được.
- **Điểm dừng** $(\tfrac75;-\tfrac{19}{36})$ (`L07-5-04`): em biết đọc "so hai hệ số" ($w_{\mathrm{ch}}>w_{\mathrm{nh}}$ nên tham lam là chậm, trùng giả sử, tức là nhất quán). Phương trình nào cho ra hai số này: **không rút ra được từ trang chiếu** `L07-5-04`.
- **Sai số TD trên mảnh hai trạng thái** $\delta=\gamma\cdot2w-w=(2\gamma-1)w$ và hệ số $1+\tfrac14\cdot\tfrac12=\tfrac98$ (`L07-5-05`): em kể được từng số hạng.
- **Đẩy và kéo** $\Delta w=\alpha(2\gamma-1)w$ và $\Delta w=\alpha(0-2w)\cdot2=-4\alpha w$ (`L07-5-06`): em kể được từng số hạng. Kết luận "kéo thắng đẩy" thì em phải tự so.
- **Gợi ý** $\mathbf A=\sum\tfrac12x(s)[x(s)-\gamma x(s')]$ và $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (`L07-5-10`): em kể được, và hiểu hệ số kỳ vọng là $1-\alpha\mathbf A$. Câu (c) không cho $\gamma$ nên em không biết dùng $\tfrac9{10}$ hay $\tfrac34$: **không rút ra được từ trang chiếu** `L07-5-10`. Lời giải ngầm dùng $\tfrac34$.

---

## 2. Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Dòng khóa không nói "có định lý hội tụ" | `L07-5-00` | Đã làm | Bốn khóa đúng nguồn (Nhận xét 07.30); khóa 3 đã có "không buộc phân kỳ". |
| Giới hạn của Sarsa bằng số | `L07-5-01` | Đã làm | Có $\tfrac{743}{729}$. Câu chưa nói "nếu dừng" (mục 3.1). |
| Hình hai nhánh, ba vai của hành động | `L07-5-01` | Làm tốt | Hình mang ý chính. Còn thiếu đường tính $2\cdot\tfrac58$. |
| Đường tính của $\tfrac{17}8$ | `L07-5-01` | Đã làm | $\delta_2=\tfrac{21}8-\tfrac12$ nằm trong khối `aligned`. |
| "Trực quan." thành câu đủ | `L07-5-01` | Đã làm | |
| Câu "trường hợp riêng" viết lại | `L07-5-02` | Làm một nửa | Đã chuyển trang, nhưng "Chỉ thị của cặp cho lại …" vẫn là cụm thiếu chủ ngữ và không có chữ "trường hợp riêng". |
| Câu nối nêu lý do đổi thứ tự, hình hai chuỗi | `L07-5-02` | Làm tốt | |
| Nguồn của $m$ trong chi phí | `L07-5-02` | Đã làm | |
| Ba thời điểm của bảng chạy tay | `L07-5-03` | Làm một nửa | Hình tách $w_{\mathrm{ch}}$ và việc chỉ tô ô khác nhau đã làm. Lý do hàng 4 bằng nhau vẫn chỉ ở ghi chú diễn giả. |
| Hệ $\mathbf Aw=\mathbf c$ cho nghiệm | `L07-5-04` | Chưa làm | Hệ chuyển xuống ghi chú diễn giả "vì trần". Công thức hiển thị không tính âm tiết, nên lý do này không đứng được (mục 3.3). |
| Phân biệt điểm cố định với hội tụ | `L07-5-04` | Làm một nửa | Có câu "Bảo đảm:", chưa có câu nói nghĩa của điểm dừng. |
| Câu nối từ điều khiển sang dự đoán | `L07-5-05` | Làm tốt | Tiêu đề và câu nối đúng phạm vi. |
| Giả thiết $w_0\ne0$, bước học hằng | `L07-5-05` | Đã làm | Mệnh đề giờ có 5 ký hiệu nội dòng, vượt trần 4 (mục 3.4). |
| Ba lớp hình, chữ SVG ≥ 22 px | `L07-5-05`, `L07-5-07` | Đã làm | |
| Hình đẩy–kéo | `L07-5-06` | Làm một nửa | Có hình và hai công thức. Hàng "kéo" là giả định mới chưa được giới thiệu; dòng xe đua thiếu kết luận. |
| Nhãn vòng theo ví dụ, định nghĩa thành câu | `L07-5-07` | Làm tốt | Câu nghĩa của "khác chính sách" còn sai ngữ pháp (mục 3.5). |
| Phân loại phi ví dụ, hàng Monte Carlo đối chiếu thêm | `L07-5-08` | Đã làm | Vai của từng hàng chưa hiện trên mặt trang. |
| Câu nối có giả thiết | `L07-5-08` | Làm sai | Câu mới nói mọi hàng hội tụ, kể cả hàng đầu phân kỳ (mục 3.6). |
| Liên hệ Flappy Bird lên mặt trang | `L07-5-08` | Đã làm | Câu còn là cụm, chưa nối với bộ ba. |
| Câu hỏi có thân câu đủ | `L07-5-09` | Làm một nửa | Thân câu đã đủ. Lời giải không loại phương án A; đáp án B vẫn là nhắc lại `L07-5-04`. |
| Bài tập có động từ, gợi ý hiển thị | `L07-5-10` | Đã làm | Có lỗi mới: (c) thiếu $\gamma$, và trang có 7 ký hiệu nội dòng. |
| Hai phần góp trái dấu của $\mathbf A$ | `L07-5-11` | Làm tốt | |
| Câu 5 → 6 của storyboard chung quá rộng | mục 2 chung | Đã làm | |
| Hai lượt được gọi tên ở mở đầu | `L07-1-07` | Đã làm | Theo mục 1.8 của storyboard chung. |

Ba điểm yếu lớn của lần trước giờ ở mức sau:
1. **Vai của hành động khi lập mục tiêu và khi cập nhật** đã giải quyết.
2. **Từ tham số hữu hạn bước sang điểm cố định** mới giải quyết một nửa.
3. **Từ điều khiển sang dự đoán** đã giải quyết về phạm vi, nhưng lộ ra một lỗ mới: cơ chế "khác chính sách" của phản ví dụ không có trên trang.

---

## 3. Điểm trừ còn lại và cách sửa

### 3.1. `L07-5-01`: câu nối hàm ý Sarsa hội tụ, hình thiếu đường tính
**Tiêu chí: Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**
- "Sarsa học $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$" làm sinh viên hiểu Sarsa chắc chắn tới số đó. Storyboard chung (đoạn 4 → 5) viết "nếu … dừng", và Nhận xét 07.25 nói Sarsa với chính sách ε-tham lam chỉ vào một vùng bị chặn. Sửa câu nối thành: "Nếu dừng với $\varepsilon=\tfrac12$, Sarsa cho $\tfrac{743}{729}$, giá trị của chính sách còn thăm dò."
- Trong hình `max-vs-sarsa-deck.svg`, đổi nhãn nhánh thành "chậm $2\cdot\tfrac58=\tfrac54$" và "nhanh $2\cdot\tfrac12=1$". Nhãn chỉ có số nên không tốn âm tiết.

### 3.2. `L07-5-02` và `L07-5-03`: dòng đổi 2.2 không có hệ quả nhìn thấy được; lý do hàng 4 vắng
**Tiêu chí: Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán.**
- Hai lượt được phát lại nên hành động cố định, và việc "chọn kế sau cập nhật" không đổi gì trong bảng. Thêm vào câu nối của `L07-5-03`: "Hành động phát lại như Bài 05; khi chạy thật, hành động kế chọn theo $w$ vừa sửa." Câu thứ hai này có thể thay bằng một hàng chú trong hình nhỏ.
- Hàng 4 (lượt 1, $t=3$): thêm một fragment chú dưới bảng: "Ở Nóng, $\tfrac14\cdot x(\mathrm N)^2=1$: cập nhật đặt $\hat q(\mathrm N,\mathrm{nh})$ bằng $-10$, bất kể $w$ trước." Câu này khoảng 15 âm tiết; nếu sát trần thì bỏ câu kết, vì hình đã nói "cùng chọn chậm".
- Hình `wch-split-deck.svg`: ghi lý do trên từng mũi tên. Mũi tên lên ghi "Q: dùng $\tfrac58$ (chậm)", mũi tên xuống ghi "Sarsa: dùng $-5$ (nhanh)". Hai nhãn đều ≤ 5 âm tiết. Hình khi đó tự giải thích vì sao hai thuật toán đi ngược nhau.

### 3.3. `L07-5-04`: nghiệm không có phương trình; giới hạn của Sarsa chưa được khép lại
**Tiêu chí: Liên kết ví dụ–toán; Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**
- Đưa hệ lên mặt trang dưới dạng công thức hiển thị (không tính âm tiết; trang mới có 0 khối hiển thị):
  $$\underbrace{\begin{pmatrix}5/8&0\\-5/32&3/8\end{pmatrix}}_{\mathbf A}w=\underbrace{\begin{pmatrix}7/8\\-5/12\end{pmatrix}}_{\mathbf c}\ \Rightarrow\ w=\bigl(\tfrac75;-\tfrac{19}{36}\bigr)$$
  Có thể thêm một khối $\mathbb E[\delta_t\,x(S_t,A_t)]=\mathbf c-\mathbf Aw=0$ để nói nghĩa "điểm dừng là chỗ cập nhật trung bình bằng 0" mà không tốn chữ. Nếu hình 900 px chiếm hết chỗ, thu hình còn một hàng ($\varepsilon=\tfrac12$) và đưa hàng "chọn đều" thành một dòng kết quả.
- Khép giới hạn đã nêu ở `L07-5-01`: trong hình, cạnh ô $(\tfrac75;\dots)$ thêm nhãn "Sarsa: $\tfrac{743}{729}$". Thêm một câu: "Q-learning cho $w_{\mathrm{ch}}$ lớn hơn: mục tiêu không lấy nhánh nhanh âm." (khoảng 13 âm tiết). Đây là chỗ cải tiến chứng minh được rằng nó giải được vấn đề.
- Câu "đích tham lam theo $\hat q$" là cụm cụt. Sửa thành "chính sách đích là chính sách tham lam theo $\hat q$".

### 3.4. `L07-5-05`: không thấy chỗ "khác chính sách"; mệnh đề quá trần ký hiệu
**Tiêu chí: Ý đồ của mạch; Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh.**
- Đây là chỗ cần sửa trước nhất. Trên mũi tên nét đứt ra khỏi $s_2$, thay "không cập nhật" bằng hai dòng nhãn: "hành vi đi" / "đích không chọn" (mỗi dòng ≤ 5 âm tiết). Theo ghi chú §5.2, tỉ số lấy mẫu quan trọng ở chuyển này bằng 0, nên chuyển không được cập nhật. Khi đó ba nhãn vòng ở `L07-5-07` có nguồn trực tiếp trên hình.
- Mệnh đề có 5 ký hiệu nội dòng ($w_0\ne0$, $\alpha>0$, $s_1\to s_2$, $\gamma>\tfrac12$, $\lvert w_n\rvert\to\infty$), vượt trần 4, và là chuỗi cụm nối bằng dấu phẩy. Viết lại: "**Mệnh đề.** Giả sử $w_0\ne0$, bước học hằng, chỉ chuyển $s_1\to s_2$ được cập nhật. Sau $n$ cập nhật:". Đặt kết luận $\gamma>\tfrac12\Rightarrow\lvert w_n\rvert\to\infty$ vào khối hiển thị thứ hai, nối sau dòng thay số. Cách viết này cũng giải thích $n$.

### 3.5. `L07-5-06` và `L07-5-07`: hàng "kéo" chưa được giới thiệu; dòng xe đua thiếu kết luận; câu sai ngữ pháp
**Tiêu chí: Cân bằng trực giác–chứng minh; Trực quan hóa; Mạch dẫn dắt.**
- Hàng dưới của `two-state-push-pull.svg` cần nhãn đầu hàng "nếu học theo chính sách". Nút kết thúc ghi "$\varnothing$ kết thúc" để giải thích ký hiệu $\varnothing$ ở lần dùng đầu ($\varnothing$ dùng lại ở `L07-5-11`). Trong công thức, viết $s_2\to\varnothing$ thay cho `\text{kết thúc}`, tránh lỗi NT26.
- Thêm so sánh vào khối hiển thị (không tốn âm tiết): dòng hai thành $\Delta w=-4\alpha w,\quad 4>2\gamma-1$. Như vậy "kéo thắng đẩy" nằm trên trang.
- Dòng 3 viết lại có kết luận: "Trên xe đua, mỗi cặp cùng mọi chuyển thật của nó góp dương vào $\mathbf A$, nên không phân bố cặp nào làm TD(0) phân kỳ." Nếu vượt trần thì bỏ hẳn dòng này, đúng như đề xuất dự phòng lần trước.
- Tiêu đề "Ý tưởng chứng minh: mảnh hai trạng thái phân kỳ" không khớp nội dung, vì chứng minh một dòng đã nằm ở `L07-5-05`. Đổi thành "Ý tưởng chứng minh: vì sao bỏ chuyển ra khỏi $s_2$ gây phân kỳ".
- `L07-5-07`: câu "phân bố cập nhật khác của chính sách đích" thiếu tân ngữ. Sửa thành: "Học khác chính sách: các chuyển được cập nhật có phân bố khác phân bố do chính sách đích sinh ra."

### 3.6. `L07-5-08`: câu nối sai với hàng đầu; vai từng hàng chưa hiện trên trang
**Tiêu chí: Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**
- "Các phương pháp dưới đây hội tụ với giả thiết riêng" sai với hàng TD(0) trên mảnh hai trạng thái. Sửa thành: "Hàng đầu đủ ba yếu tố và phân kỳ; ba hàng sau hội tụ với giả thiết riêng."
- Thêm cột đầu "Vai" với các ô "ví dụ", "thiếu một", "thiếu một", "thiếu hai". Chữ trong ô bảng tính âm tiết, nhưng trang có trần 80 nên còn chỗ. Khung định nghĩa → ví dụ → phi ví dụ khi đó hiện ra trên trang.
- Nối với yêu cầu "trường hợp riêng": ô "không" của hàng Q-learning dạng bảng ghi "không (chỉ thị)". Thêm một câu: "Bảng là trường hợp riêng của hàm tuyến tính, nhưng đặc trưng chỉ thị không dùng chung tham số." Câu này gỡ được mâu thuẫn bề ngoài với `L07-2-02`.
- Viết dòng Flappy Bird thành câu đủ, có nghĩa với bộ ba: "Trên Flappy Bird với 48 đặc trưng, thử sơ bộ ba hạt giống: $\lVert w\rVert$ của Q-learning lên tới $1\,895{,}1$, của Sarsa (theo chính sách) $15{,}1$."

### 3.7. `L07-5-09`: lời giải chưa loại hết phương án sai; câu hỏi chưa kiểm mục tiêu 5
**Tiêu chí: Mạch dẫn dắt.**
- Theo quy ước 1.9, lời giải phải loại từng phương án sai bằng một lý do. Hiện lời giải không đụng tới A. Đáp án B ("Có điểm dừng nhất quán") đọc được nguyên văn từ hình `L07-5-04`, nên câu hỏi không đòi nhận ra ba yếu tố, dù mục tiêu 5 là "Nhận ra bộ ba bất ổn trong một thuật toán".
- Đề xuất ba phương án:
  - A. "Thiếu bootstrap nên được bảo đảm hội tụ."
  - B. "Đủ ba yếu tố, nhưng có điểm dừng nhất quán."
  - C. "Đủ ba yếu tố nên $w$ phân kỳ."
- Lời giải: "**Lời giải:** B. A sai: mục tiêu cực đại dùng $\hat q$ kế, tức là bootstrap. C sai: đủ ba yếu tố chỉ là nguy cơ."

### 3.8. `L07-5-10` và `L07-5-11`: câu (c) thiếu $\gamma$; trang đề vượt trần ký hiệu
**Tiêu chí: Liên kết ví dụ–toán.**
- Câu (c) không cho $\gamma$, trong khi (a) dùng $\tfrac9{10}$ và (b) dùng $\tfrac34$. Lời giải ngầm dùng $\tfrac34$. Nếu dùng $\tfrac9{10}$ thì $\mathbf A=\tfrac85$ và hệ số là $\tfrac35$, sinh viên sẽ ra đáp số khác lời giải.
- Trang đề có 7 ký hiệu nội dòng, vượt trần 4. Một cách sửa giải quyết cả hai: đặt tham số vào một bảng nhỏ `Câu | γ | yêu cầu` với các hàng (a) $\tfrac9{10}$, (b) $\tfrac34$, (c) $\tfrac34$ (số trong ô bảng không tính), và giữ đề bằng chữ.
- Gợi ý dùng `\text{chuyển}`, có lỗi NT26. Viết chữ "tổng theo các chuyển" bên ngoài công thức, như storyboard đã dự liệu.

### 3.9. `L07-5-02`: câu trường hợp riêng
**Tiêu chí: Hiểu trực quan thuật toán.**
Sửa "Chỉ thị của cặp cho lại Q-learning dạng bảng." thành: "Với đặc trưng chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng."

---

## 4. Kiểm trình tự NT-RL-14 (hai bài toán, mười bước)

Kiểm theo bảng 1.5 và 1.10 của `storyboard-chung.md`; các mạch 1–4 chỉ kiểm được vị trí trang.

| Bước | Dự đoán (Monte Carlo gradient → TD(0)) | Điều khiển (Sarsa → Q-learning) | Kết quả |
|---|---|---|---|
| 1 bài toán | `L07-1-05`, `L07-1-06` (hai hàng) | `L07-1-06`, `L07-4-01` | Đạt; hai bài toán đã cùng có mặt ở mở đầu. |
| 2 ví dụ | `L07-1-07` (hai lượt đã gọi tên) | `L07-4-02` | Đạt. |
| 3 ứng dụng có nguồn | `L07-1-09` | `L07-4-03` | Đạt về vị trí; nguồn chỉ ở ghi chú diễn giả, chưa kiểm được mặt trang. |
| 4 tính chất | `L07-2-01`–`L07-2-07` | `L07-4-04` | Đạt. |
| 9 giới hạn có số | `L07-3-01` | `L07-5-01` ($\tfrac{743}{729}$) | Đạt; mạch 5 chưa khép giới hạn bằng số (mục 3.3). |
| 5 ý tưởng và tính tay | `L07-2-08`; `L07-3-02` | `L07-4-05`; `L07-5-01` | Đạt. |
| 6 listing → chạy tay | `L07-2-09`→`L07-2-10`; `L07-3-04`→`L07-3-05` | `L07-4-06`→`L07-4-07`; `L07-5-02`→`L07-5-03` | Đạt. |
| 7 cài đặt | `L07-2-11`; ghi chú diễn giả `L07-3-04` | `L07-4-08`; ghi chú diễn giả `L07-5-02` | Đạt (vòng rút gọn). |
| 8 đánh giá | `L07-2-12`–`L07-2-14`; `L07-3-06`–`L07-3-10` | `L07-4-09`; `L07-5-04`–`L07-5-08` | Đạt về vị trí; xem mục 3.3–3.6. |
| 10 câu hỏi, bài tập | `L07-2-15`, `L07-2-16`; `L07-3-11`, `L07-3-12` | `L07-4-10`, `L07-4-11`; `L07-5-09`–`L07-5-11` | Đạt; bài tổng hợp có lời giải ở cuối mạch nội dung cuối. |

Điểm trừ "Mạch dẫn dắt" về trình tự trong mạch 5:
- Trong cụm khái niệm bộ ba bất ổn, tính chất "không buộc phân kỳ" chỉ hiện ở `L07-5-09`, sau liên hệ thực tế ở `L07-5-08`. Khung của tác giả đặt tính chất trước liên hệ thực tế. Sửa nhẹ: câu nối mới của `L07-5-08` (mục 3.6) nêu luôn tính chất này, và dòng Flappy Bird đặt cuối trang.
- Vòng rút gọn đi đúng thứ tự: giới hạn → ý tưởng → listing → chạy tay → đánh giá. Bước 9 chưa khép: giới hạn có số ở đầu vòng không có con số đối ứng ở trang đánh giá (`L07-5-04`).

Ranh giới với Bài 05–06 và các giả thiết: đúng.
- Mạch 5 chỉ nhắc lại Q-learning dạng bảng.
- Q-learning bán gradient "không có bảo đảm hội tụ tổng quát, kể cả với hàm tuyến tính" (`L07-5-04`).
- TD(0) bán gradient hội tụ được ghi kèm "$\pi$ cố định, không khác chính sách" (`L07-5-08`).
- Mạch này không đụng tới cận (9.14).

---

## 5. Câu hỏi cho tác giả

1. **Trang "Bài tập: …" không lời giải của mạch 5.** Luật đòi mỗi mạch thuật toán có một trang "Bài tập: …" không lời giải, và một bài tổng hợp có lời giải ở cuối mạch nội dung cuối. Mạch 5 dùng `L07-5-10`–`L07-5-11` cho cả hai vai. Tách thành hai bài thì phải thêm một trang khi deck đã ở trần 72/72. Tác giả có chấp nhận một bài làm cả hai vai không? Tôi không tính điểm trừ cho điểm này.
2. **Bài 07.6 có đủ là "bài tổng hợp" không?** Bài này dùng $\mathbf A$ của mạch 3 và bộ ba của mạch 5, nhưng không đụng tới Monte Carlo gradient hay Sarsa. Nếu cần một bài tổng hợp cả hai bài toán thì phải đổi bài, không cần trái luật. Tôi chỉ hỏi, không trừ điểm.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích và lối chuyển sang dự đoán, nhưng chỗ "khác chính sách" của phản ví dụ (`L07-5-05`) và việc Q-learning khép giới hạn $\tfrac{743}{729}$ (`L07-5-04`) chưa có trên trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, thứ tự và vai của hành động đã rõ nhờ hai hình mới; còn phải đoán vì sao hàng 4 bằng nhau và vì sao Sarsa kéo $w_{\mathrm{ch}}$ xuống (`L07-5-03`). |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng câu nối `L07-5-08` sai với hàng đầu, `L07-5-04` chưa khép giới hạn có số, và lời giải `L07-5-09` chưa loại phương án A. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình hai nhánh, hình thứ tự, hình tách $w_{\mathrm{ch}}$ và hình đẩy–kéo đều mang ý chính; còn thiếu nhãn "đích không chọn" (`L07-5-05`) và nhãn lý do trên hình tách (`L07-5-03`). |
| Liên kết ví dụ–toán | 8 | Mốc 8: dòng thay số đầy đủ ở `L07-5-01`, `L07-5-05`, `L07-5-11`, nhưng nghiệm ở `L07-5-04` không có phương trình và câu (c) ở `L07-5-10` thiếu $\gamma$. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mệnh đề phân kỳ đủ giả thiết và có dòng chứng minh; điểm dừng của Q-learning chưa có dòng chứng minh, và dòng xe đua ở `L07-5-06` chưa có kết luận. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi dòng đổi của listing gắn với mục tiêu cực đại và hình thứ tự; riêng dòng 2.2 chưa có hệ quả nhìn thấy được trong lượt phát lại (`L07-5-02`, `L07-5-03`). |
