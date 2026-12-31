# Nhận xét của Codex: storyboard mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 16 trang (L07-3-00, L07-3-12, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-10, L07-3-06, L07-3-07, L07-3-08, L07-3-05, L07-2-04, L07-2-07, L07-3-11, L07-2-12, L07-3-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard Bài 07 — Mạch 3
## TD(0) bán gradient và điểm cố định TD

Phạm vi chấm gồm 13 trang `L07-3-00`–`L07-3-12`, thời lượng dự kiến 26 phút. Phần kiểm tra trình tự đối chiếu thêm với `storyboard-chung.md` và `ghi-chu.md`.

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và hình dự kiến của mạch 3, với kiến thức đã học trước khi vào mạch. Những thông tin chỉ có trong phần giải thích quyết định thiết kế hoặc ghi chú diễn giả không được dùng để lấp chỗ thiếu.

### 1.1. Ý đồ của phần này

Monte Carlo gradient phải chờ cả bốn bước của lượt xe đua đầu tiên mới có thể cập nhật, trong khi TD đã có mục tiêu ngay sau mỗi chuyển. Phần này dạy em cách dùng mục tiêu ấy để cập nhật hàm giá trị có tham số, rồi tìm xem sau nhiều lượt tham số sẽ tiến về đâu. Cuối cùng, em so sánh sai số tại điểm đó với sai số nhỏ nhất mà Monte Carlo gradient đạt được.

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo gradient — `L07-3-01`, `L07-3-04`, `L07-3-05`, `L07-3-10`

**Ý tưởng.** Dùng lợi tức thực sự quan sát được từ mỗi lần ghé làm mục tiêu để sửa dự đoán.

Em thực hiện như sau.

1. Chạy hết một lượt theo chính sách cần đánh giá.
2. Tính lợi tức cho từng lần ghé.
3. So sánh lợi tức với dự đoán hiện tại tại trạng thái đã ghé.
4. Điều chỉnh tham số theo sai số và đặc trưng của trạng thái đó.
5. Tiếp tục với các lần ghé và các lượt sau.

Lợi tức là mục tiêu không chệch. Sau nhiều lượt, phương pháp hướng tới tham số làm sai số giá trị nhỏ nhất. Điểm bất tiện là phải giữ dữ liệu và chờ hết lượt.

#### TD(0) bán gradient — `L07-3-01`–`L07-3-05`

**Ý tưởng.** Dùng phần thưởng vừa nhận và dự đoán tại trạng thái kế để học ngay, đồng thời giữ mục tiêu vừa tính cố định trong lúc lấy đạo hàm.

Em thực hiện như sau.

1. Khởi tạo các tham số bằng không.
2. Bắt đầu một lượt, quan sát trạng thái hiện tại.
3. Chọn hành động theo chính sách đang đánh giá, nhận phần thưởng và quan sát trạng thái kế.
4. Nếu đã kết thúc thật, lấy phần thưởng làm mục tiêu. Nếu chưa kết thúc, cộng thêm dự đoán đã chiết khấu tại trạng thái kế, kể cả khi lượt bị cắt vì hết số bước cho phép.
5. Lấy mục tiêu trừ dự đoán tại trạng thái hiện tại.
6. Dùng sai số đó, bước học và đặc trưng hiện tại để điều chỉnh tham số.
7. Tiếp tục ngay với chuyển tiếp theo hoặc bắt đầu lượt mới. Sau các lượt, trả về tham số đã học.

Cách này giải quyết việc phải chờ hết lượt vì tất cả dữ liệu cần cho một lần cập nhật đều có ngay sau một chuyển. So với Monte Carlo gradient, hai chỗ đổi là mục tiêu và thời điểm cập nhật.

Từ hình ở `L07-3-03`, em thấy cùng một tham số quyết định cả dự đoán hiện tại lẫn mục tiêu. Phương pháp chỉ lấy đạo hàm qua dự đoán hiện tại. Vì vậy, nó được gọi là bán gradient.

Em cũng thấy thuật toán có thể tiến tới một điểm khác với cực tiểu sai số giá trị.

**Chỗ còn thiếu.** Vì sao có thể giữ nguyên mục tiêu khi lấy đạo hàm mà thuật toán vẫn tiến tới một điểm có ý nghĩa, xét từ các cập nhật riêng lẻ, **không rút ra được từ trang chiếu** `L07-3-03`–`L07-3-06` một cách trọn vẹn. Em thấy công thức kỳ vọng và kết quả, nhưng phải tự nối chúng với thao tác vừa thực hiện.

#### Hướng giảm đầy đủ — `L07-3-03`

**Ý tưởng.** Khi tính hướng điều chỉnh, tính cả sự thay đổi của mục tiêu do tham số thay đổi.

Em dùng cùng chuyển từ Nóng sang Mát, tính cùng một sai số, rồi xét cả hai đường đi từ tham số tới dự đoán và tới mục tiêu. Phần đóng góp qua mục tiêu làm hướng điều chỉnh ngắn đi.

Đây là cách đối chiếu để hiểu bán gradient. Trang không giới thiệu một thuật toán huấn luyện hoàn chỉnh bằng hướng này.

**Chỗ còn thiếu.** Đại lượng mà hướng giảm đầy đủ đang làm giảm là gì, và nó khác sai số giá trị như thế nào, **không rút ra được từ trang chiếu** `L07-3-03`. Tên hình và hai phép tính chưa gọi tên hàm cần lấy đạo hàm.

#### TD(0) dạng bảng — `L07-3-00`, `L07-3-04`

**Ý tưởng.** Nếu mỗi trạng thái có một đặc trưng chỉ thị riêng thì cập nhật tham số chỉ tác động đến giá trị của trạng thái vừa ghé.

Em vẫn tính mục tiêu từ phần thưởng và giá trị kế, rồi sửa dự đoán hiện tại. Khi dùng đặc trưng chỉ thị, thao tác đó trở thành cập nhật một ô trong bảng như ở Bài 05.

Điều này cho em thấy TD(0) dạng bảng là trường hợp riêng của phương pháp vừa học. Em cần nhớ tính chất của đặc trưng chỉ thị từ mạch trước để hiểu lý do.

#### TD bình phương tối thiểu (LSTD) — `L07-3-10`

**Ý tưởng em đọc được.** Dùng dữ liệu Lunar Lander để ước lượng hai đại lượng của phương trình điểm cố định TD.

Sau khi ước lượng hai đại lượng ấy, thuật toán thực hiện thao tác nào để tìm tham số, vì sao thao tác đó thay được việc cập nhật từng chuyển, **không rút ra được từ trang chiếu** `L07-3-10`.

### 1.3. Các công thức chính

#### Mục tiêu, sai số và cập nhật TD — `L07-3-01`, `L07-3-02`

\[
Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w),\qquad
\delta_t=Y_t-\hat v(S_t,w).
\]

- \(R_{t+1}\) là phần thưởng đã nhận ở chuyển vừa thực hiện.
- \(\hat v(S_{t+1},w)\) là dự đoán cho phần tương lai, dùng tham số hiện tại.
- \(\gamma\) làm giảm trọng số của phần tương lai.
- \(Y_t\) là mục tiêu dùng để sửa dự đoán hiện tại.
- \(\delta_t\) cho biết dự đoán hiện tại thấp hay cao hơn mục tiêu và lệch bao nhiêu.

\[
w\leftarrow w+\alpha\delta_t\nabla_w\hat v(S_t,w).
\]

Đạo hàm cho biết cần điều chỉnh các thành phần tham số theo hướng nào. Với hàm tuyến tính, hướng ấy là đặc trưng của trạng thái hiện tại. Bước học điều chỉnh độ lớn của thay đổi.

Ở chuyển đầu, mục tiêu bằng \(2\), dự đoán bằng \(0\), sai số bằng \(2\). Với bước học \(1/4\) và đặc trưng bằng \(1\), tham số mới bằng \(1/2\).

Ký hiệu \(\delta_t\) có thể hiểu từ phép tính số và kiến thức Bài 05, nhưng trang chưa gắn trực tiếp ký hiệu này vào phần hiệu trong công thức tổng quát.

#### Hai hướng cập nhật — `L07-3-03`

\[
\delta_1x(\mathrm N)=\tfrac12,\qquad
\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38.
\]

Ở Nóng, dự đoán bằng \(1\). Mục tiêu dùng dự đoán tại Mát, bằng \(5/4\), nên sai số bằng \(1/4\).

Hướng thứ nhất chỉ dùng độ nhạy của dự đoán tại Nóng. Hướng thứ hai trừ thêm độ nhạy của mục tiêu. Phần bị bỏ đi là \(-1/8\).

Em nhìn thấy hai hướng khác nhau do lấy đạo hàm khác nhau. Việc hai số này còn phải nhân với bước học mới thành lượng thay đổi tham số có thể suy từ trang trước, nhưng hình chưa ghi trực tiếp.

#### Kết quả cuối lượt — `L07-3-05`

\[
w+\tfrac14(-10-2w)\cdot2=-5.
\]

Chuyển kết thúc cho phần thưởng \(-10\), dự đoán hiện tại ở Nóng bằng hai lần tham số, đặc trưng bằng \(2\). Với bước học đang dùng, phần phụ thuộc vào tham số cũ bị triệt tiêu.

Vì vậy, cả hai phương pháp có thể đi theo những đường khác nhau mà cuối lượt vẫn cùng về \(-5\).

Tuy nhiên, câu nói hai phương pháp cho tham số trái dấu trước chuyển cuối chỉ khớp với lượt thứ nhất. Ở lượt thứ hai, em đọc được cả hai tham số đều âm.

#### Hướng trung bình và điểm cố định — `L07-3-06`

\[
\mathbb E[\delta_tx_t]
=\underbrace{\mathbb E[R_{t+1}x_t]}_{\mathbf c}
-\underbrace{\mathbb E[x_t(x_t-\gamma x_{t+1})^\top]}_{\mathbf A}w.
\]

- Vế trái là hướng điều chỉnh trung bình nếu giữ tham số cố định.
- \(\mathbf c\) là phần đóng góp của phần thưởng, có nhân với đặc trưng hiện tại.
- \(\mathbf A\) cho biết phần phụ thuộc vào tham số trong hướng trung bình. Nó dùng đặc trưng hiện tại, phần chênh với đặc trưng kế đã chiết khấu và trọng số ghé.
- \(\mu\) cho biết mỗi trạng thái đóng góp bao nhiêu vào trung bình.

Em đọc được hai hàng Mát và Nóng, rồi cộng các đóng góp để tìm \(\mathbf A=35/32\) và \(\mathbf c=-9/8\). Muốn hướng trung bình bằng không, em giải phương trình \(\mathbf Aw=\mathbf c\), được \(w_{\mathrm{TD}}=-36/35\).

**Chỗ còn thiếu.**

- Vì sao từ sai số của một chuyển lại tách được đúng hai phần trên, **không rút ra được từ trang chiếu** `L07-3-06` nếu không tự khai triển.
- Cách tính hai số đặc trưng kế trung bình \(5/4\) và \(3/4\) **không rút ra được từ trang chiếu** `L07-3-06` nếu không quay lại hình xác suất chuyển của mạch 2.

#### Toán tử Bellman chiếu — `L07-3-07`

\[
T_\pi v=r_\pi+\gamma P_\pi v,\qquad
\mathbf Aw=\mathbf c
\iff \Phi w=\Pi T_\pi(\Phi w).
\]

Em hiểu \(r_\pi\) là phần thưởng trung bình, \(P_\pi\) mô tả việc chuyển trạng thái theo chính sách và \(T_\pi\) tạo ra một bộ giá trị mới từ bộ giá trị đang có.

Mỗi hàng của \(\Phi\) chứa đặc trưng của một trạng thái. Vì vậy, \(\Phi w\) cho tất cả dự đoán mà tham số hiện tại tạo ra. Trên xe đua, mọi dự đoán biểu diễn được nằm trên cùng một đường thẳng.

Phép chiếu đưa một điểm về dự đoán gần nhất trên đường theo trọng số ghé. Monte Carlo chiếu giá trị thật lên đường. TD tìm điểm mà sau khi áp Bellman rồi chiếu, em quay lại đúng điểm xuất phát.

Phép kiểm \(\mathbf Aw_{\mathrm{MC}}=-15/17\ne-9/8\) cho thấy nghiệm Monte Carlo không có tính chất ấy.

**Chỗ còn thiếu.** Cách xác định chính xác thế nào là gần nhất theo trọng số ghé, và cách từ điểm \((6/7;-171/35)\) tính ra điểm chiếu có tham số \(-36/35\), **không rút ra được từ trang chiếu** `L07-3-07`.

#### Hội tụ và tính xác định dương — `L07-3-08`, `L07-3-09`

\[
\mathbf c-\mathbf Aw
=-\tfrac{35}{32}(w-w_{\mathrm{TD}}).
\]

Nếu tham số thấp hơn nghiệm, hướng trung bình dương. Nếu tham số cao hơn nghiệm, hướng trung bình âm. Ở nghiệm, hướng trung bình bằng không.

Trục số giúp em hiểu vì sao nghiệm này có xu hướng hút tham số về phía nó.

\[
\mathbf A=\Phi^\top B\Phi,\qquad
B=D(I-\gamma P_\pi),\qquad D=\operatorname{diag}(\mu).
\]

Em hiểu \(D\) đặt trọng số ghé lên từng trạng thái. Ma trận \(B\) kết hợp trọng số ấy với quan hệ giữa trạng thái hiện tại và trạng thái kế. Hai ma trận đặc trưng ở hai phía đưa kết quả về không gian tham số.

\[
\eta^\top-\eta^\top P_\pi=h^\top\ge0.
\]

Số lần ghé trung bình trừ phần ghé do chuyển từ trạng thái trước còn lại phần bắt đầu lượt. Trang cho biết quan hệ này cần cùng chính sách sinh ra phân bố ghé và xác suất chuyển.

**Chỗ còn thiếu.** Cách dùng đẳng thức trên để suy ra dấu của tổng cột \(B\), rồi dùng tính độc lập của các cột đặc trưng để kết luận \(\mathbf A\) xác định dương, **không rút ra được từ trang chiếu** `L07-3-09` nếu chỉ đọc bốn dòng hiện dần.

#### Cận sai số và tỉ số trên xe đua — `L07-3-10`, `L07-3-11`

\[
\overline{\mathrm{VE}}(w_{\mathrm{TD}})
\le \frac1{1-\gamma}\min_w\overline{\mathrm{VE}}(w).
\]

Trong nhiệm vụ tiếp diễn, khi phân bố ghé là phân bố dừng của chính sách, sai số của nghiệm TD có một giới hạn trên tính từ sai số nhỏ nhất. Hệ số chiết khấu càng gần một thì giới hạn này càng rộng.

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{331056/50575}{13068/2023}
=\frac{76}{75}.
\]

Tử số là sai số tại điểm TD, mẫu số là sai số nhỏ nhất. Sai số của TD cao hơn khoảng \(1,3\%\). Hai điểm trên parabol cho em thấy một điểm ở đáy và một điểm cao hơn.

Cách tính phân số \(331056/50575\) từ hai dự đoán trên xe đua **không rút ra được từ trang chiếu** `L07-3-11` nếu không tự dựng lại phép tính từ mạch trước.

---

## 2. Nhận xét chung sau chỉnh sửa

**Bản này tiến bộ rõ rệt, đặc biệt về trực quan hóa và đoạn chuyển từ chạy tay sang phân tích hội tụ.** Các đề xuất quan trọng nhất của lần trước đều đã được xử lý ở mức đáng kể.

Ba hình nên được ưu tiên giữ nguyên ý tưởng khi dựng là hình hai nhánh ở `L07-3-03`, hình Bellman chiếu ở `L07-3-07` và trục số ở `L07-3-08`. Chúng thực sự giúp sinh viên suy luận.

Điểm còn yếu nhất chuyển sang một vấn đề cụ thể hơn. Sinh viên nhìn thấy gần như đầy đủ **kết quả của từng phép toán**, nhưng ở vài chỗ vẫn phải tự tìm **phép toán nối hai kết quả**.

Tôi đã tính lại độc lập bằng phân số chính xác. Cả bảy hàng chạy tay, các nghiệm, tọa độ ảnh Bellman, hai giá trị trên trục số và tỉ số sai số đều đúng. Sai sót ở `L07-3-05` nằm trong câu diễn giải bảng.

Không cần thêm trang. Toàn bài đã ở trần 72 trang.

## 3. Đối chiếu từng đề xuất của lần nhận xét trước

### 3.1. Những đề xuất đã thực hiện tốt

- **`L07-3-00` — Ý đồ của mạch.** Đã rút gọn thành năm cụm kiến thức, bỏ khẳng định hội tụ thiếu điều kiện. Đúng NT-RL-18. Không cần thêm câu dẫn.
- **`L07-3-01` — Ý đồ của mạch, Trực quan hóa.** Dải bốn chuyển cho thấy thời điểm có mục tiêu của hai phương pháp. Không in các giá trị trước khi sinh viên tính. Đây là một mở đầu rất tốt cho vòng cải tiến.
- **`L07-3-03` — Hiểu trực quan thuật toán.** Đã thực hiện gần như đầy đủ đề xuất hình hai nhánh, có vạch chặn, mở lại nhánh mục tiêu và chỉ ra phần chênh \(-1/8\). Phi ví dụ vi phạm đúng thuộc tính cần phân biệt.
- **`L07-3-03`–`L07-3-04` — Mạch dẫn dắt.** Đã chuyển trường hợp đặc trưng chỉ thị sang trang thuật toán, tránh thay cả cách biểu diễn lẫn cách lấy đạo hàm trong cùng một phép so sánh.
- **`L07-3-04` — Từ lý thuyết đến thuật toán.** Đã thêm đầu vào, giữ thủ tục cập nhật dùng chung, tô các dòng đổi và chú thích trường hợp lượt bị cắt. Listing hai cột nằm trong giới hạn dòng.
- **`L07-3-05` — Liên kết ví dụ–toán.** Đã đưa phép tính giải thích \(-5\) lên mặt trang và dự kiến khoanh bốn ô kết thúc. Đây là sửa đổi quan trọng nhất của đoạn chạy tay.
- **`L07-3-07` — Trực quan hóa.** Đã có ba lớp hình, ô phóng to, phép kiểm nghiệm Monte Carlo và tránh dấu góc vuông sai trong hệ tọa độ thường.
- **`L07-3-08` — Cân bằng trực giác–chứng minh.** Đã có trục số với hai hướng kéo về nghiệm. Các số \(17/16\) và \(-9/8\) đều đúng.
- **`L07-3-10`–`L07-3-11` — Mạch dẫn dắt.** Đã tách cận của nhiệm vụ tiếp diễn khỏi tỉ số của xe đua theo lượt. Câu hỏi mới kiểm tra một kết quả chưa được in trước.
- **`L07-3-12` — Mạch dẫn dắt.** Đề bài đã có bối cảnh, bỏ nhãn “Câu hỏi:” thừa, giữ đúng cấu trúc Bài tập 07.4 và không đưa lời giải lên mặt trang.

### 3.2. Những đề xuất mới thực hiện một phần

- **`L07-3-03` — Cân bằng trực giác–chứng minh.** Đã phân biệt hai đường đạo hàm, nhưng tên hàm \(\tfrac12\delta_t^2\) và ý nghĩa hai mũi tên trước khi nhân bước học vẫn nằm ngoài mặt trang.
- **`L07-3-05` — Hiểu trực quan thuật toán.** Đã đổi tên cột Monte Carlo, nhưng cách hiện từng hàng vẫn có thể tạo cảm giác hai thuật toán cập nhật đồng thời.
- **`L07-3-06` — Liên kết ví dụ–toán.** Đã có bảng đóng góp và câu nối về bước học giảm dần. Chưa có phép khai triển từ hướng của một chuyển, chưa hiện rõ nguồn của các kỳ vọng có điều kiện.
- **`L07-3-07` — Mạch dẫn dắt.** Đã giải thích \(\Phi\) và \(\Pi\), nhưng chưa chuẩn bị phép chiếu từ mạch 2 như đề xuất trước. Trang vẫn giới thiệu đồng thời nhiều ký hiệu và thao tác mới.
- **`L07-3-08`–`L07-3-09` — Cân bằng trực giác–chứng minh.** Đã làm nổi bật giả thiết theo chính sách và quan hệ cân bằng số lần ghé. Hai mắt xích cuối của ý tưởng chứng minh vẫn cần người giảng.
- **`L07-3-10` — Hiểu trực quan thuật toán.** Bảng so sánh đã bỏ hàng bảo đảm không đồng loại và sửa cách nói về độ chệch. Hàng phương sai vẫn chỉ kể nguồn ngẫu nhiên. LSTD đã có tên tiếng Việt nhưng thiếu thao tác giải hệ.
- **`L07-3-07`–`L07-3-09` — Mạch dẫn dắt.** Việc giảm ký hiệu nội dòng đã có tiến triển, song ba trang này vẫn vượt giới hạn khi đếm trực tiếp trên phần chữ.

## 4. Những điểm nên sửa trước khi dựng trang

### 4.1. Sửa ngay câu kết luận sai phạm vi của bảng chạy tay

**`L07-3-05` — Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán.**

Câu hiện tại là:

> Trước chuyển cuối, hai phương pháp cho tham số trái dấu.

Đối chiếu hai lượt:

- Lượt 1, trước chuyển cuối, TD cho \(9/8\), Monte Carlo cho \(-15/16\). Hai số trái dấu.
- Lượt 2, trước chuyển cuối, TD cho \(-29/8\), Monte Carlo cho \(-117/32\). Hai số cùng âm.

Sinh viên kiểm bảng cẩn thận sẽ nhận ra mâu thuẫn.

**Đề xuất thay hai câu kết bằng:**

> Trong lượt 1, hai tham số trái dấu trước chuyển cuối.
> Với bước học này, chuyển cuối đưa cả hai về \(-5\).

Giữ nguyên phép tính triệt tiêu tham số cũ.

**Cách hiện bảng tốt hơn.** Ở từng lượt, cho các ô TD xuất hiện theo từng chuyển. Khi hiện hàng kết thúc, hiện các ô Monte Carlo của cả lượt theo thứ tự cập nhật, bằng một nhóm fragment riêng. Dùng tiêu đề cột “Monte Carlo tính khi hết lượt”.

Như vậy, cách hiện bảng cũng kể đúng câu chuyện về thời điểm học ở `L07-3-01`. Sinh viên sẽ phân biệt được thứ tự cập nhật trên dữ liệu với thời điểm dữ liệu có sẵn.

### 4.2. Gắn tên hàm mục tiêu vào hình hai nhánh

**`L07-3-02`–`L07-3-03` — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**

Hình mới đã giải thích rất tốt chữ “bán”. Điều còn thiếu là phân biệt ba đại lượng:

1. Hướng bán gradient của cập nhật TD.
2. Hướng giảm đầy đủ của nửa bình phương sai số TD trên một chuyển.
3. Hướng giảm sai số giá trị trung bình theo phân bố ghé.

Hai phép tính \(1/2\) và \(3/8\) phân biệt được hai đại lượng đầu. Chúng chưa chứng minh được kết luận về đại lượng thứ ba.

**Đề xuất `L07-3-02`.** Đặt ngoặc dưới toàn bộ hiệu mục tiêu trừ dự đoán, ghi \(\delta_t\). Dùng chú giải hiện có để gọi tên sai số TD. Nhờ vậy ký hiệu được giải thích ngay tại nơi xuất hiện.

**Đề xuất `L07-3-03`.**

- Ghi trên hình “trước khi nhân bước học”.
- Thay nhãn nhánh thứ hai bằng “hướng giảm của \(\tfrac12\delta_1^2\)”.
- Giữ câu giải thích phi ví dụ, rút gọn thành:

> Hướng \(\tfrac38\) lấy đạo hàm qua cả mục tiêu nên không là bán gradient.

Giữ kết luận về sai số giá trị và kiểm chứng nó bằng hai nghiệm ở `L07-3-07` hoặc `L07-3-11`.

### 4.3. Làm cho phương trình điểm cố định xuất hiện từ chính dòng cập nhật

**`L07-3-05`–`L07-3-06` — Mạch dẫn dắt, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Đây là chỗ nên đầu tư chỉnh sửa nhiều nhất.

Câu mới ở `L07-3-06` đã báo trước việc đổi sang bước học giảm dần. Tuy nhiên, từ góc nhìn sinh viên, chuỗi suy luận vẫn còn một khoảng trống:

- Em vừa cập nhật bằng sai số nhân đặc trưng.
- Bây giờ xuất hiện hai kỳ vọng, một ma trận và một vector.
- Em cần thấy chúng được tạo ra từ chính phép nhân vừa dùng.

**Đề xuất thay khối hiển thị thứ nhất bằng một khối `aligned` hiện dần:**

\[
\begin{aligned}
\delta_tx_t
&=R_{t+1}x_t-x_t(x_t-\gamma x_{t+1})^\top w,\\
\mathbb E[\delta_tx_t]
&=\mathbf c-\mathbf Aw.
\end{aligned}
\]

Đặt ngoặc dưới hai phần tương ứng ở dòng đầu để chỉ ra phần lấy trung bình thành \(\mathbf c\) và phần lấy trung bình thành \(\mathbf A\).

Câu nối có thể sửa thành:

> Để tìm điểm tới, xét hướng trung bình khi giữ \(w\) cố định.

Phân biệt bước học hằng của bảng chạy tay với bước học giảm dần bằng câu kết `L07-3-05` và giả thiết hội tụ ở `L07-3-08`.

**Bảng đóng góp nên giữ**, vì đây là cải tiến hữu ích của bản mới. Nhưng nên cho sinh viên thấy cách tạo ít nhất một ô khó, chẳng hạn ở hàng Mát:

\[
\mathbb E[x'\mid\mathrm M]
=\tfrac34\cdot1+\tfrac14\cdot2=\tfrac54.
\]

Có thể đặt phép tính này trong chính ô của bảng thay cho số \(5/4\), rồi làm tương tự với Nóng nếu đủ chiều ngang. Ở Nóng, cần nhớ trạng thái kết thúc đóng góp đặc trưng bằng không.

Dùng đường nối hoặc nền nhấn cùng lượt hiện để chỉ ra:

- Cột trọng số ghé, đặc trưng hiện tại và thưởng trung bình tạo \(\mathbf c\).
- Cột trọng số ghé, đặc trưng hiện tại và chênh đặc trưng tạo \(\mathbf A\).

Khối hiển thị thứ hai nên chốt bằng một phương trình có quan hệ nhân quả rõ hơn:

\[
\mathbf A=\tfrac{35}{32},\quad
\mathbf c=-\tfrac98,\qquad
\mathbf Aw_{\mathrm{TD}}=\mathbf c
\ \Longrightarrow\
w_{\mathrm{TD}}=-\tfrac{36}{35}.
\]

Các tích chi tiết có thể chuyển vào bảng đóng góp. Cách này giữ giới hạn hai khối hiển thị.

Điểm sinh viên cần mang đi là thuật toán chỉ cần quan sát từng chuyển, còn kỳ vọng và phương trình ma trận được dùng để phân tích nơi thuật toán hướng tới.

### 4.4. Biến phép chiếu thành một khái niệm đã có chỗ dựa

**`L07-2-07`, `L07-3-07` — Mạch dẫn dắt, Trực quan hóa, Liên kết ví dụ–toán.**

Hình ở bản mới đã rất gần mức tốt. Điểm yếu còn lại nằm ở câu:

> \(\Pi\): dự đoán tuyến tính gần nhất theo trọng số ghé.

Cách viết này chưa phân biệt phép chiếu với kết quả của phép chiếu. Từ “gần nhất” cũng chưa chỉ rõ đại lượng đo khoảng cách.

**Đề xuất chuẩn bị ngay tại `L07-2-07`.** Khi xác định cực tiểu sai số giá trị, đặt tên cho chính phép tìm dự đoán tuyến tính gần nhất đã thực hiện:

> Phép chiếu chọn dự đoán có sai số bình phương có trọng số nhỏ nhất.

Sang `L07-3-07`, chỉ cần nhắc lại phép chiếu và giới thiệu thao tác mới là áp Bellman rồi chiếu.

**Điều chỉnh hình dự kiến `L07-3-07`:**

- Lớp đầu ghi quan hệ “Nóng bằng hai lần Mát” cạnh đường biểu diễn được.
- Lớp thứ hai ghi đầy đủ “Monte Carlo” tại điểm chiếu của giá trị thật.
- Lớp thứ ba giữ mũi tên Bellman tới \((6/7;-171/35)\), ghi “chiếu về TD” trên đường trở lại.
- Ô phóng to ghi rõ hai giá trị là \(w\), tránh nhầm với hai tọa độ giá trị trạng thái.
- Giữ phép kiểm \(-15/17\ne-9/8\). Đây là phi ví dụ chính xác và đủ sức thuyết phục.

Nếu muốn cho phép chiếu có một dòng thay số mà vẫn giữ hai khối hiển thị, có thể dùng khối thứ hai cho phép kiểm:

\[
w_{\mathrm{chiếu}}=\frac{-9/5}{7/4}=-\frac{36}{35}.
\]

Nên dùng ký hiệu thống nhất với ghi chú khi dựng và chỉ đưa phép tính này lên nếu hình hoặc trang trước đã giải thích tử số, mẫu số. Một phân số mới không có nguồn tính sẽ làm giảm hiệu quả của hình.

### 4.5. Hoàn thiện phần hội tụ và ý tưởng chứng minh

**`L07-3-08`–`L07-3-09` — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

#### Điều kiện hội tụ

Bản sửa đã nêu lượt do chính chính sách đang đánh giá sinh ra và điều kiện độc lập của đặc trưng trên tập có trọng số dương. Đây là tiến bộ đúng hướng.

Tuy vậy, cần nói trực tiếp rằng phân bố dùng trong kỳ vọng là phân bố ghé của chính sách ấy. Việc thuật toán vẫn cập nhật được các chuyển bị cắt ở `L07-3-04` không tự bảo đảm phân bố cập nhật vẫn đúng với phân bố của định lý.

Có thể thay dòng giả thiết ở `L07-3-08` bằng:

> **Giả thiết:** Giữ các giả thiết chung. Dữ liệu và phân bố ghé do chính sách đang đánh giá sinh ra. Các cột đặc trưng độc lập trên những trạng thái được ghé.

Điều kiện \(\gamma<1\) phải được giữ trong giả thiết chung hoặc khối định lý. `L07-2-12` cần thực sự nêu các giả thiết chung, nhất là bước học Robbins–Monro.

Cách viết này giảm số ký hiệu nội dòng và vẫn giữ được quyết định dùng chung giả thiết với Monte Carlo.

#### Từ tính xác định dương tới hội tụ

Hình trục số `L07-3-08` giải thích tốt trường hợp một tham số. Nên ghi rõ “hướng trung bình” thay cho “hướng” trong hình, vì từng cập nhật riêng vẫn có thể đẩy tham số ra xa nghiệm.

#### Chỗ dùng giả thiết theo chính sách

`L07-3-09` đã làm nổi bật đúng đẳng thức về \(\eta\), nhưng sinh viên chưa nhìn thấy tổng cột ở đâu trong đẳng thức ấy.

Đề xuất thay khối hiển thị thứ hai bằng dòng suy luận của `ghi-chu.md`, §3.4:

\[
\begin{aligned}
\eta^\top-\eta^\top P_\pi&=h^\top,\\
\mathbf1^\top B
&=(1-\gamma)\mu^\top+
\frac{\gamma h^\top}{\sum_s\eta(s)}\ge0.
\end{aligned}
\]

Khi hiện dòng thứ hai, tô cùng màu phần \(\mu\) và \(P_\pi\) có nguồn từ cùng chính sách.

Dòng kết cần nhắc vai trò của tính độc lập của các cột đặc trưng. Có thể viết:

> Tính chéo trội và các cột đặc trưng độc lập bảo đảm \(\mathbf A\) xác định dương.

Đây là trang ý tưởng chứng minh. Không cần đưa toàn bộ chứng minh của Mệnh đề 07.31 lên trang. Cần giữ rõ phạm vi chứng minh là tính xác định dương, còn kết luận hội tụ xác suất một sử dụng kết quả hội tụ của TD tuyến tính.

### 4.6. Làm rõ sự đánh đổi và hoàn thành liên hệ thực tế

**`L07-3-10` — Hiểu trực quan thuật toán, Ý đồ của mạch, Từ lý thuyết đến thuật toán.**

Bảng mới đã gọn hơn bản trước. Hai hàng vẫn cần chỉnh:

- Hàng “chệch” nên ghi “độ chệch của mục tiêu”. Cột Monte Carlo cần cho biết không chệch đối với giá trị thật, cột TD giữ cách nói “có thể chệch”.
- Hàng “phương sai” nên ghi “nguồn gây phương sai”. Hai ô hiện tại mô tả phạm vi ngẫu nhiên mà mục tiêu phụ thuộc vào. Cách đổi tên này tránh tạo ra một khẳng định tổng quát rằng phương sai TD luôn nhỏ hơn.

Vấn đề đáng chú ý hơn là câu liên hệ thực tế.

Phần mô tả khung khái niệm đầu `storyboard-mach.md` hứa liên hệ việc cập nhật TD sau từng chuyển trong Lunar Lander. Mặt trang `L07-3-10` lại chỉ nói LSTD ước lượng \(\mathbf A,\mathbf c\).

Đề xuất thay câu cuối bằng hai câu ngắn, đồng thời rút gọn các ô bảng để giữ trần 80 âm tiết:

> Với Lunar Lander, TD cập nhật sau từng chuyển.
> TD bình phương tối thiểu (least-squares TD, LSTD) giải hệ ước lượng từ dữ liệu.

Nếu không đủ mật độ, ưu tiên câu thứ nhất và đưa LSTD về ghi chú diễn giả. LSTD là nội dung bổ sung, không cần mở thêm một vòng thuật toán.

### 4.7. Để sinh viên tự suy ra đáp án của câu hỏi nhanh

**`L07-3-11` — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Câu hỏi mới tốt hơn câu hỏi của bản trước vì buộc sinh viên phân biệt hai điểm tới. Tuy nhiên, lời giải hiện tại giải thích được vì sao sai số lớn hơn, chưa giải thích tại sao lớn hơn đúng khoảng \(1,3\%\).

Việc hai nghiệm khác nhau và đáy duy nhất chỉ chứng minh bất đẳng thức nghiêm. Con số cụ thể cần phép tính riêng.

Cách sửa tiết kiệm nhất là tận dụng phân rã sai số đã học ở `L07-2-14`. Trên xe đua, hệ số bậc hai bằng \(7/4\). Sau khi sinh viên chọn đáp án, hiện hai khối:

\[
\overline{\mathrm{VE}}(w_{\mathrm{TD}})
=\overline{\mathrm{VE}}(w_{\mathrm{MC}})
+\tfrac74\left(-\tfrac{36}{35}+\tfrac{96}{119}\right)^2
\approx6{,}546.
\]

\[
\frac{\overline{\mathrm{VE}}(w_{\mathrm{TD}})}
{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}
=\frac{76}{75}\approx1{,}013.
\]

Hình parabol giữ nguyên, nhưng nên thể hiện khoảng chênh bằng một đoạn thẳng đứng giữa hai mức sai số, ghi “tăng khoảng 1,3 %”.

Một phương án nhẹ hơn cho sinh viên lần đầu học là đặt câu hỏi định tính về việc sai số bằng, nhỏ hơn hay lớn hơn cực tiểu. Con số \(1,3\%\) vẫn xuất hiện trong lời giải hiện dần. Cách này giúp sinh viên trả lời bằng kiến thức vừa học mà không phải đoán một tỉ lệ chưa có đủ dữ kiện trên trang.

Dù chọn phương án nào, cần nhắc ngắn rằng xe đua có kết thúc lượt nên không dùng cận vừa nêu ở `L07-3-10` để suy ra đáp án D.

## 5. Kiểm tra trình tự NT-RL-14 theo mười bước

Phần này kiểm cả hai bài toán theo ánh xạ ở mục 1.5, 1.10 và bản đồ mạch của `storyboard-chung.md`. Ngoài mạch 3, bộ tệp chỉ cung cấp quy hoạch chung, nên có thể xác nhận vị trí và nội dung dự kiến nhưng chưa thể chấm đầy đủ từng mặt trang.

### Bước 1. Bài toán

**Dự đoán — `L07-1-05`, `L07-1-06`.** Đã có giới hạn của bảng tra và bài toán tìm hàm có tham số để dự đoán giá trị của chính sách.

**Điều khiển — `L07-1-06`, `L07-4-01`.** Đã sửa điểm yếu của lần trước. Bản chung xác nhận hai bài toán được đặt cạnh nhau trong mở đầu, sau đó đặc tả đầy đủ bài toán điều khiển ở mạch 4.

**Cần kiểm khi dựng — Mạch dẫn dắt.** `L07-1-05` phải nói đủ ba giới hạn gồm số ô quá lớn, trạng thái liên tục và không khái quát sang trạng thái chưa gặp. Bản đồ chung mới xác nhận chắc chắn một phần cách diễn đạt này.

### Bước 2. Ví dụ chung

**`L07-1-07`, `L07-2-10`, `L07-3-05`, `L07-4-02`, `L07-4-07`, `L07-5-03`.**

Đúng định hướng một ví dụ xuyên suốt. Bản mới đã chuyển việc nhận diện hai lượt lên hình mở đầu, khắc phục góp ý lần trước.

Bài toán dự đoán dùng mức nóng \(x=(1;2)\), chính sách chọn đều, \(\gamma=1/2\). Điều khiển mở rộng đặc trưng sang cặp trạng thái–hành động. Đây là sự mở rộng cần thiết của cùng cách biểu diễn.

### Bước 3. Ứng dụng thực tế có nguồn

**`L07-1-09`, `L07-4-03`.** Đúng vị trí trước tính chất của từng bài toán.

`ghi-chu.md` §1.3 có nguồn cụ thể cho cờ đam Samuel, điều khiển bộ nhớ DRAM và Atari.

**Điểm cần hoàn thiện — Mạch dẫn dắt.** Mục 1.10 của storyboard chung vẫn chỉ xác nhận năm và nguồn ở ghi chú diễn giả. Chưa có bằng chứng rằng người học nhìn thấy nguồn trên hình.

Nên ghi tác giả và năm ngay cạnh ứng dụng tương ứng, chẳng hạn “Samuel (1959)” và “İpek và cộng sự (2008)”. Thông tin thư mục đầy đủ để ở tài liệu tham khảo. Không cần thêm trang.

### Bước 4. Tính chất của bài toán

- **Dự đoán — `L07-2-01`–`L07-2-07`.** Hàm tuyến tính, lan cập nhật, phân bố ghé, mục tiêu sai số giá trị và cực tiểu được đặt trước thuật toán. Đúng.
- **Điều khiển — `L07-4-04`.** Tập chính sách tham lam có thể biểu diễn được được xác định trước khi học Sarsa. Đúng.

Nên thực hiện đề xuất chuẩn bị phép chiếu ở `L07-2-07` để giảm tải cho `L07-3-07`.

### Bước 5. Ý tưởng và một cập nhật tính tay

Bốn phương pháp đều có vị trí phù hợp.

- `L07-2-08` cho Monte Carlo gradient, từ lợi tức \(7/4\) đến tham số \(7/16\).
- `L07-3-02` cho TD(0) bán gradient, từ mục tiêu \(2\) đến tham số \(1/2\).
- `L07-4-05` cho Sarsa bán gradient, thu được \((0;1/2)\).
- `L07-5-01` cho Q-learning bán gradient, so mục tiêu \(21/8\) với \(5/2\) của Sarsa.

**Đạt.** Riêng `L07-3-03` bổ sung một chuyển để giải thích bản chất bán gradient là hợp lý, vẫn dùng đúng dữ liệu chung.

### Bước 6. Listing và chạy tay hiện dần ngay sau đó

Bốn cặp đều đúng vị trí:

- `L07-2-09` → `L07-2-10`.
- `L07-3-04` → `L07-3-05`.
- `L07-4-06` → `L07-4-07`.
- `L07-5-02` → `L07-5-03`.

`L07-3-04` có thủ tục con có tên, dùng lại đúng hàm cập nhật và phân biệt kết thúc thật với cắt lượt. `L07-3-05` có bảy hàng hiện dần.

**Điểm trừ nhỏ về Mạch dẫn dắt — `L07-3-05`.** Cần đồng bộ thời điểm hiện cột Monte Carlo với thời điểm có lợi tức như đã nêu ở mục 4.1.

### Bước 7. Cài đặt

- `L07-2-11` đặt sau chạy tay Monte Carlo.
- `L07-4-08` đặt sau chạy tay Sarsa.

Hai thuật toán chính có đúng vị trí cài đặt. Hai cải tiến đi vòng rút gọn nên không cần trang cài đặt riêng.

`L07-3-04` đã đưa lưu ý cắt lượt vào listing, phù hợp với sự khác biệt thực tế giữa hai phương pháp dự đoán.

### Bước 8. Đánh giá

**Monte Carlo gradient — `L07-2-12`–`L07-2-14`.** Có kết quả cực tiểu, điều kiện hội tụ, ý tưởng chứng minh, chi phí và giới hạn.

**TD(0) bán gradient — `L07-3-06`–`L07-3-11`.** Đầy đủ các thành phần chính. Trình tự từ kỳ vọng, điểm cố định, hình học, hội tụ đến so sánh là hợp lý. Tỉ số sai số được chốt trong lời giải câu hỏi nhanh vẫn đáp ứng mục đích đánh giá.

**Sarsa bán gradient — `L07-4-08`, `L07-4-09`.** Bản chung đã phân biệt điểm dừng nhất quán với bảo đảm hội tụ khi chính sách cố định. Đây là điểm tiến bộ so với lần rà trước.

**Điểm cần hoàn thiện về Mạch dẫn dắt — `L07-4-09`.** Phần quy hoạch chưa chỉ rõ đánh giá độ chệch–phương sai. Nên tận dụng liên hệ Sarsa với TD trên các cặp để chỉ ra nguồn ngẫu nhiên từ chuyển và hành động kế, đồng thời giữ phân biệt chính sách cố định với chính sách thay đổi theo tham số. Chi phí xét các hành động có thể chốt ở `L07-4-08`.

**Q-learning bán gradient — `L07-5-04`–`L07-5-08`.** Đúng quy hoạch về điểm dừng, thiếu bảo đảm hội tụ tổng quát, phản ví dụ phân kỳ và bộ ba bất ổn. Bản chung đã ghi rõ phản ví dụ là TD(0) dự đoán khác chính sách trên mảnh hai trạng thái. Cách gọi này đúng với Mệnh đề 07.28.

### Bước 9. Cải tiến

**Dự đoán — `L07-3-01`.** Giới hạn bốn bước của Monte Carlo được nêu bằng số, đi thẳng vào nhu cầu cập nhật sớm.

**Điều khiển — `L07-5-01`.** Giá trị \(743/729\) dưới chính sách còn thăm dò được dùng để mở nhu cầu học theo mục tiêu tham lam.

Cả hai vòng cải tiến đều có ý tưởng, phần đổi trong listing, chạy tay và đánh giá. **Không phát hiện đảo thứ tự NT-RL-14 trong mạch 3.**

### Bước 10. Câu hỏi và bài tập

- Mạch mở đầu có `L07-1-08`.
- Mạch Monte Carlo có `L07-2-15`, `L07-2-16`.
- Mạch TD có `L07-3-11`, `L07-3-12`.
- Mạch Sarsa có `L07-4-10`, `L07-4-11`.
- Mạch Q-learning có `L07-5-09`, bài tập tổng hợp `L07-5-10` và lời giải `L07-5-11`.

Đúng trình tự. Bài tập tổng hợp ở cuối mạch nội dung cuối. Khi dựng cần giữ nguyên nhãn “Lời giải:” trên `L07-5-11`.

**Riêng `L07-3-12` — Liên kết ví dụ–toán.** Nội dung gần khớp Bài tập 07.4, nhưng câu (a) hiện yêu cầu tính “cực tiểu sai số giá trị”, có thể được hiểu là tính giá trị nhỏ nhất thay vì tìm tham số đạt cực tiểu. Câu (b) cũng chưa ghi rõ thứ tự tử và mẫu.

Nên thay bằng:

> (a) Tính ma trận, vector và hai tham số \(w_{\mathrm{TD}},w_{\mathrm{MC}}\).
> (b) Tính tỉ số sai số tại điểm TD so với cực tiểu.
> (c) Kiểm tra điều kiện điểm cố định Bellman chiếu.

Giữ công thức kiểm tra hiện có ở câu (c). Không đưa kết quả lên mặt trang.

## 6. Kiểm tra khung khái niệm, thuật ngữ và mật độ

### 6.1. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế

**Cập nhật bán gradient — `L07-3-02`–`L07-3-04`, `L07-3-10`.**

Đã có định nghĩa, ví dụ, phi ví dụ đúng một thuộc tính và tính chất. Thiếu liên hệ thực tế đúng với thao tác vừa học. Sửa như mục 4.6.

**Điểm cố định TD — `L07-3-06`–`L07-3-10`.**

Ví dụ xe đua và phi ví dụ Monte Carlo nay đã đủ sức phân biệt. Bảo đảm hội tụ được đặt đúng sau phi ví dụ. Liên hệ LSTD hoàn thành được khung nếu bổ sung thao tác giải hệ.

**Phép chiếu và toán tử Bellman chiếu — `L07-3-07`.**

Cần phân biệt hai khái niệm. Nghiệm Monte Carlo là ví dụ đúng của phép chiếu giá trị thật và đồng thời là phi ví dụ của điểm cố định Bellman chiếu. Đây là một đối chiếu sư phạm rất hay. Nên ghi rõ hai vai trò ấy trên hình.

### 6.2. Quan hệ tổng quát–riêng

**`L07-2-02`, `L07-3-00`, `L07-3-04` — Mạch dẫn dắt.**

Khóa mạch đã dùng đúng chữ “trường hợp riêng”. Câu cuối listing vẫn viết:

> Đặc trưng chỉ thị cho lại TD(0) dạng bảng.

Nên thay bằng:

> TD(0) dạng bảng là trường hợp riêng với đặc trưng chỉ thị.

Ở `L07-2-02`, cần giữ nguyên cách phát biểu rõ ràng cho cả bảng tra và gộp trạng thái là hai trường hợp riêng của xấp xỉ tuyến tính. Mục 1.5 của storyboard chung cho phép dùng cách viết “cho lại”, nhưng yêu cầu trực tiếp của tác giả ưu tiên cụm “trường hợp riêng”.

### 6.3. Câu đủ nghĩa và tên gọi lần đầu

**`L07-3-03`, `L07-3-04`, `L07-3-07`, `L07-3-10` — Mạch dẫn dắt, Hiểu trực quan thuật toán.**

Một số câu vẫn mang dạng ghi chú thiết kế. Có thể thay trực tiếp:

- `L07-3-03` — “Chuyển Nóng → Mát, \(w=1/2\).” thành “Xe chuyển từ Nóng sang Mát khi \(w=1/2\).”
- `L07-3-04` — “Hai chỗ đổi: cập nhật trong vòng bước, mục tiêu TD.” thành “Thuật toán dùng mục tiêu TD và cập nhật sau mỗi chuyển.”
- `L07-3-07` — “\(\Phi w\): dự đoán” thành “\(\Phi w\) chứa dự đoán của mọi trạng thái.”
- `L07-3-10` — “Bảo đảm: nhiệm vụ tiếp diễn, \(\mu\) dừng của \(\pi\)” thành “**Bảo đảm:** Cận sau áp dụng cho nhiệm vụ tiếp diễn với phân bố dừng của chính sách.”

Ngoài ra, cần thống nhất bốn chi tiết:

- `L07-3-02` cần gọi tên sai số TD \(\delta_t\) ngay trong công thức.
- `L07-3-06` cần cho biết \(x_t=x(S_t)\) và \(x'\) là đặc trưng kế, vì trang chuyển giữa hai cách ghi.
- `L07-3-07`, `L07-3-11` đang dự kiến nhãn “MC”, trái với quy ước ở mục 1.8 của storyboard chung. Nên dùng “Monte Carlo” trên hình.
- `L07-3-08` dùng thuật ngữ “xác định dương” trước khi tên tiếng Anh xuất hiện ở `L07-3-09`. Có thể giới thiệu thuật ngữ này ở phần tiên quyết `L07-1-02`, vì ghi chú xếp nó vào kiến thức đại số tuyến tính đã biết.

### 6.4. Mật độ và số phần tử mới

**`L07-3-07`–`L07-3-09` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đếm trực tiếp các cụm KaTeX nội dòng trong phần chữ, chưa tính công thức trong hình và ô bảng, cho kết quả:

- `L07-3-07` có 6 cụm.
- `L07-3-08` có 6 cụm.
- `L07-3-09` có 7 cụm nếu tính cả điều kiện mở đầu danh sách.

Cả ba đều vượt mốc 4. Việc chuyển công thức thay số ở `L07-3-02` và định nghĩa \(B\) ở `L07-3-09` sang khối hiển thị đã có tác dụng, nhưng chưa giải quyết hết.

**Cách sửa trong giới hạn hiện có:**

- `L07-3-07` chuyển mệnh đề tương đương thành một khối hiển thị. Dùng phép kiểm phi ví dụ làm khối thứ hai. Chuẩn bị phép chiếu ở mạch 2.
- `L07-3-08` viết giả thiết theo chính sách bằng lời, giảm việc lặp ký hiệu, giữ khối hiển thị cho hướng trung bình.
- `L07-3-09` diễn đạt các tính chất về dấu bằng lời, giữ ký hiệu cho hai khối chứng minh chính.
- `L07-3-06` giới thiệu \(\mathbf A,\mathbf c\) như hai thành phần của cùng một mệnh đề về hướng trung bình. Tránh đưa thêm một định nghĩa độc lập ngoài mệnh đề đó.

Về âm tiết, các trang có nguy cơ cao là `L07-3-03`, `L07-3-08`, `L07-3-09`, `L07-3-10`, `L07-3-11`. Storyboard mới ghi “đo” nhưng không cho số đo cụ thể của từng trang. Chưa có deck dựng và kết quả `deck_lint.py` để xác nhận trần âm tiết, nhãn hình và trung vị toàn bài.

### 6.5. Những yêu cầu chung đã được đáp ứng

- `L07-1-01` được quy hoạch đúng bìa không có câu luận điểm.
- `L07-3-00` đúng cấu trúc tiêu đề mạch và năm cụm kiến thức.
- `L07-3-01` chỉ nhắc mục tiêu TD của Bài 05.
- `L07-3-04` dùng lại thủ tục cập nhật, không định nghĩa lại bước học và TD dạng bảng.
- `L07-3-03` đã nêu hướng TD nói chung không là gradient của sai số giá trị.
- `L07-3-10` giới hạn đúng phạm vi cận (9.14) cho nhiệm vụ tiếp diễn với phân bố dừng.
- `L07-5-04`–`L07-5-08` được quy hoạch đúng về việc Q-learning bán gradient không có bảo đảm hội tụ tổng quát.
- Mã trang, mã dàn ý và thông tin điều phối nằm ngoài phần mặt trang. Các số dưới ngoặc công thức là tham chiếu chú giải, không cần biến thành huy hiệu.

## 7. Thứ tự ưu tiên chỉnh sửa

Giữ nguyên 13 trang và 26 phút. Nên thực hiện theo ba mức ưu tiên.

**Ưu tiên 1 — Sửa trước khi dựng.**

1. `L07-3-05` sửa phạm vi câu trái dấu và thời điểm hiện cột Monte Carlo.
2. `L07-3-03` gọi tên hàm có hướng giảm đầy đủ.
3. `L07-3-06` nối hướng từng chuyển với hướng trung bình và phương trình điểm cố định.
4. `L07-3-07`–`L07-3-09` xử lý giới hạn ký hiệu nội dòng.

**Ưu tiên 2 — Giúp sinh viên tự đọc hiểu phần kết quả.**

5. `L07-2-07`, `L07-3-07` chuẩn bị phép chiếu và làm rõ tiêu chuẩn gần nhất.
6. `L07-3-08`, `L07-3-09` nêu đúng phân bố ghé và nối quan hệ của \(\eta\) với tổng cột.
7. `L07-3-11` thêm đường tính sai số TD và giải thích phạm vi của cận.

**Ưu tiên 3 — Hoàn thiện diễn đạt và liên hệ thực tế.**

8. `L07-3-04` dùng cụm “trường hợp riêng” ngay cạnh listing.
9. `L07-3-10` hoàn thiện liên hệ Lunar Lander, LSTD và cách gọi hàng phương sai.
10. `L07-3-12` phân biệt tham số đạt cực tiểu với giá trị cực tiểu.

Nếu cần điều chỉnh thời lượng trong mạch, nên dành thêm khoảng một phút cho `L07-3-06`–`L07-3-07`, lấy từ phần đọc listing và nhắc lại kiến thức dạng bảng. Đây là đoạn đòi hỏi thay đổi cách suy nghĩ nhiều nhất.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải giải quyết bằng cách vi phạm luật cố định của học phần.

Có một vấn đề kỹ thuật chưa tính vào điểm, tương tự lần nhận xét trước. Với `L07-3-05` và `L07-3-10`, công cụ kiểm tra mật độ có tính các công thức nằm trong ô bảng vào giới hạn bốn ký hiệu nội dòng hay không? Quy ước miễn số trong ô bảng khỏi số đếm âm tiết chưa đủ để xác nhận cách tính giới hạn ký hiệu.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8. Nhu cầu học ngay và sự đánh đổi về sai số đã rõ, còn thiếu một mắt xích giải thích việc đổi mục tiêu dẫn tới đổi điểm tới ở `L07-3-06`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8. Hình hai nhánh và listing giúp kể lại gần trọn thuật toán, nhưng đại lượng được lấy đạo hàm đầy đủ và thao tác cuối của LSTD chưa rõ ở `L07-3-03`, `L07-3-10`. |
| Mạch dẫn dắt | 8 | Mốc 8. Vòng cải tiến đúng trình tự và đoạn chuyển từ chạy tay sang hội tụ đã tốt hơn, còn câu trái dấu sai phạm vi và bước nhảy sang kỳ vọng ở `L07-3-05`–`L07-3-06`. |
| Trực quan hóa | 8,5 | Mốc 8. Hình hai nhánh, hình Bellman chiếu và trục số đều mang ý chính, còn quá trình lập kỳ vọng và suy ra tổng cột chưa tự đọc được trên hình. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các số chính xác và bảng đóng góp đã hữu ích, nhưng nguồn của một số kỳ vọng, phép chiếu và tử số của tỉ số sai số vẫn phải tự dựng lại ở `L07-3-06`, `L07-3-07`, `L07-3-11`. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8. Trục số đã giải thích ý nghĩa của tính xác định dương, còn thiếu suy luận từ cân bằng số lần ghé tới tổng cột và vai trò của hạng đặc trưng ở `L07-3-09`. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8. Listing thể hiện đúng hai thay đổi từ Monte Carlo và xử lý đúng lượt bị cắt, còn cần nối trực tiếp dòng cập nhật với phương trình điểm cố định ở `L07-3-06`. |
