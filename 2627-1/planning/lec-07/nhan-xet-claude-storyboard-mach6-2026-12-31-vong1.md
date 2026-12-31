# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 10 trang (L07-6-00, L07-6-07, L06-5-01, L06-5-07, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06).
- Điểm: Ý đồ của mạch 7,5; Trả lời câu hỏi trung tâm 7,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L06-5-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo rà soát storyboard mạch 6 "Tổng kết", Bài 07 (Xấp xỉ hàm)

## Kể lại như sinh viên

*(Tôi chỉ đọc mục "Mặt trang" và hình dự kiến của `L07-6-00`–`L07-6-07`.)*

### 1. Ý đồ của phần này

Phần này gom lại bài học. Bảng tra không dùng được khi có quá nhiều trạng thái (`L07-6-04`), nên bài thay bảng bằng một hàm tuyến tính trên đặc trưng. Có bốn thuật toán, cùng một quy tắc cập nhật $w$ và khác nhau ở mục tiêu (`L07-6-01`). Phần này xếp bốn thuật toán thành hai hàng, dự đoán và điều khiển, rồi nói mỗi thuật toán tới đâu, cần giả thiết gì và vướng ở đâu.

- **Không rút ra được từ trang chiếu (`L07-6-04`, `L07-6-02`):** vì sao hàm tuyến tính giải được vấn đề của bảng. Không trang nào trong mạch nói rằng một cập nhật lan sang các trạng thái có chung đặc trưng (khái quát hóa). Tôi phải nhớ lại mạch 2 mới kể được.

### 2. Từng phương pháp

**Monte Carlo gradient**
- **Ý tưởng:** dùng lợi tức của lượt làm mục tiêu và dời $w$ về phía đó.
- **Các bước:** chờ hết lượt. Ở mỗi trạng thái đã ghé, so lợi tức với giá trị đang ước lượng. Dời $w$ một bước nhỏ, theo hướng đặc trưng của trạng thái đó.
- **Vì sao giải được vấn đề:** nó tới cực tiểu của sai số giá trị (`L07-6-02`, `L07-6-03`).
- **Không rút ra được:** sai số giá trị cân các trạng thái theo cách nào. Ký hiệu $\Sigma_\mu$, $z_\mu$, $\mu$ chỉ xuất hiện trong công thức (`L07-6-02`).

**TD(0) bán gradient**
- **Ý tưởng:** thay lợi tức bằng phần thưởng một bước cộng $\gamma$ lần giá trị ước lượng ở trạng thái kế.
- **Các bước:** sau mỗi chuyển, tính mục tiêu đó, so với ước lượng hiện tại, rồi dời $w$.
- **Khác Monte Carlo:** không phải chờ hết lượt (`L07-6-03`).
- **Không rút ra được:**
  - vì sao gọi là "bán" gradient, và vì sao nó không là bước gradient của sai số giá trị. Ý này chỉ hiện ra dưới dạng một câu hỏi ở `L07-6-05`;
  - "điểm cố định TD" là điểm gì: $\mathbf A$, $\mathbf c$ không có nghĩa trên trang (`L07-6-02`);
  - điểm cố định TD so với cực tiểu thế nào (`L07-6-02`, `L07-6-04`).

**Sarsa bán gradient**
- **Ý tưởng:** cùng mục tiêu TD, nhưng trên cặp trạng thái–hành động, và dùng hành động kế đã chọn.
- **Các bước:** chọn hành động. Đi một bước. Chọn hành động kế. Lấy giá trị ước lượng của cặp kế làm mục tiêu và cập nhật $w$.
- **Vì sao giải được bài toán điều khiển:** không rút ra được. Trang không nói hành động được chọn theo $\hat q$ (tham lam hay ε-tham lam), chỉ có "ε cố định" ở `L07-6-03`.
- **Không rút ra được:** Sarsa tới đâu. `L07-6-01` ghi điểm dừng là "nhất quán, thăm dò", `L07-6-03` lại ghi "dao động bị chặn". Hai nhãn nghe như mâu thuẫn: nó dừng hay dao động?

**Q-learning bán gradient**
- **Ý tưởng:** thay giá trị của cặp kế đã chọn bằng giá trị lớn nhất ở trạng thái kế, để học giá trị của chính sách tham lam.
- **Các bước:** như Sarsa, chỉ khác mục tiêu.
- **Không rút ra được:**
  - dữ liệu đến từ chính sách nào. Cột "Dữ liệu dùng" chỉ ghi "một chuyển" (`L07-6-03`), không nói chuyển đó do chính sách hành vi sinh ra;
  - vì sao nó có thể phân kỳ. Ba yếu tố của bộ ba bất ổn không được liệt kê trên trang nào, chỉ được hỏi ở `L07-6-05`. Câu ở `L07-6-04` chỉ nêu hai yếu tố;
  - "mảnh hai trạng thái" là gì (`L07-6-02`).

### 3. Các công thức chính

**Quy tắc chung $w\leftarrow w+\alpha[Y_t-\hat v(S_t,w)]x(S_t)$ (`L07-6-01`)**
- $Y_t$ là mục tiêu, khác nhau giữa bốn thuật toán (có chú giải).
- $\hat v(S_t,w)$ là ước lượng hiện tại; $\alpha$ là bước học (tôi nhớ từ Bài 05).
- **Không rút ra được:** $x(S_t)$ làm gì. Đây là số hạng quyết định cập nhật lan sang trạng thái nào, nhưng nó không có nhãn. Chú giải nói "thay $\hat v$ bằng $\hat q$" mà quên $x(S_t)\to x(S_t,A_t)$.

**Kết quả $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$ và $w_{\mathrm{TD}}=\mathbf A^{-1}\mathbf c$ (`L07-6-02`)**
- Tôi đọc được rằng đây là hai điểm khác nhau.
- **Không rút ra được:** từng ký hiệu đo gì, và vì sao điểm thứ hai không là cực tiểu.

**Hệ số $1+\alpha(2\gamma-1)$ (`L07-6-02`)**
- Đây là hệ số nhân $w$ sau mỗi cập nhật; lớn hơn 1 thì $w$ phình ra.
- **Không rút ra được:** cập nhật nào trên chuyển nào được nhân hệ số này.

**Bốn mục tiêu (`L07-6-03`)**
- Đọc được nhờ màu và ký hiệu đã học: lợi tức; thưởng cộng giá trị trạng thái kế; thưởng cộng giá trị cặp kế; thưởng cộng giá trị lớn nhất ở trạng thái kế.

**Những chỗ cần sửa trước hết:** `L07-6-04` (lý do hàm tuyến tính giúp được, bộ ba đủ ba yếu tố), `L07-6-01` (nhãn của $x(S_t)$ và nghĩa của "bán"), `L07-6-02` (ký hiệu không có nghĩa trên trang), `L07-6-03` (ô Sarsa và ô dữ liệu của Q-learning).

---

## Góp ý theo trang

### `L07-6-00` (trang tiêu đề mạch)

**Vấn đề:** khóa "một khung cập nhật bán gradient, bốn mục tiêu" sai với Monte Carlo gradient.
- Monte Carlo gradient là gradient thật (Mệnh đề 07.9), và câu 2 của `L07-6-05` hỏi đúng sự khác biệt này.
- Ghi chú tự viết "một khung cập nhật tham số theo mục tiêu" (đoạn dẫn, dòng 7).

**Đề xuất bộ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch):**
- "một quy tắc cập nhật theo mục tiêu, bốn mục tiêu"
- "bảo đảm hội tụ cần dữ liệu theo chính sách". Viết "cần" thay cho "chỉ cho", vì Sarsa học theo chính sách mà vẫn không hội tụ theo nghĩa thông thường.
- "bộ ba bất ổn: khi nào tham số có thể phân kỳ"
- "đặc trưng quyết định sai số nhỏ nhất và chính sách đạt được"

### `L07-6-01` (sơ đồ neo có lớp)

**1. Hình gốc khác hình mở đầu.** `anchor-two-rows-summary-base.svg` bỏ khối "Hàm tuyến tính, sai số giá trị" của `L07-1-04`, nên sinh viên không thấy sơ đồ của bài được khép lại.

Đề xuất: dùng đúng hình học của `anchor-two-rows-deck.svg`:
- giữ khối tính chất và mũi tên dọc "mục tiêu trên cặp";
- nhãn hàng ghi bài toán: "Dự đoán $v_\pi$", "Điều khiển".

Như vậy chuỗi bài toán → thuật toán chính → cải tiến của TB32 hiện ra rõ.

**2. Công thức hiển thị chỉ có một nhãn.** Đề xuất thêm hai nhãn:
- $\underbrace{[\,Y_t-\hat v(S_t,w)\,]}_{(2)}$, $\underbrace{x(S_t)}_{(3)}$.
- Chú giải viết thành câu đủ nghĩa:
  - "(2) sai số giữa mục tiêu và ước lượng hiện tại;"
  - "(3) đặc trưng của trạng thái được ghé, quyết định cập nhật lan sang trạng thái nào;"
  - "mục tiêu chứa $w$ thì không lấy đạo hàm qua mục tiêu: đó là bán gradient;"
  - "với cặp, thay $\hat v$ bằng $\hat q$ và $x(S_t)$ bằng $x(S_t,A_t)$."
- Trang dùng đúng 4 ký hiệu nội dòng ($\hat v$, $\hat q$, $x(S_t)$, $x(S_t,A_t)$), nằm trong trần.

**3. Lớp 1, nhãn mục tiêu.** "cặp kế đã chọn" là cụm cụt, không phải tên một mục tiêu. Đề xuất:
- "giá trị cặp kế" (4 âm tiết);
- "cực đại cặp kế" thay cho "cực đại ở trạng thái kế" (7 âm tiết, vượt ngưỡng 5 nên bị đếm).
- Tô nhãn đúng màu `\tC` của $Y_t$.

**4. Lớp 2 lặp cột "Bảo đảm" của `L07-6-03`, và nhãn "nhất quán, thăm dò" không đọc được.** Đề xuất thay lớp 2 bằng ba ô cờ của bộ ba bất ổn dưới mỗi khối:
- chú thích ba ô một lần ở lề trái: "xấp xỉ hàm", "bootstrap", "khác chính sách";
- ô tô đậm là có, ô rỗng là không;
- Monte Carlo ■□□, TD(0) ■■□, Sarsa ■■□, Q-learning ■■■;
- khối Q-learning viền đỏ, ghi "có thể phân kỳ".

Lớp này nói bằng hình vì sao chỉ Q-learning mất bảo đảm, và trả lời trước câu 3 của `L07-6-05`. Điểm dừng chuyển hẳn sang bảng `L07-6-03` và trang `L07-6-04`.

**5. Lớp 3, giới hạn trên cạnh.**
- "chính sách cố định" đọc như một giả thiết hơn là một giới hạn. Đề xuất "chưa chọn hành động" cho mũi tên TD → Sarsa.
- Thêm một dải dưới cả hình: "đặc trưng chọn tay" (4 âm tiết, không bị đếm). Đây là giới hạn chung của bài, hiện chưa có trên trang nào của mạch.

### `L07-6-02` (kết quả chính)

**1. Thiếu kết quả trả lời trực tiếp vấn đề mở đầu: lan cập nhật (Mệnh đề 07.5).**
- Mục tiêu 1 của trang "Mục tiêu" ("vì sao một cập nhật lan qua đặc trưng") không còn dấu vết trong tổng kết.
- Thêm hàng: "Một cập nhật đổi giá trị ở trạng thái khác | hàm tuyến tính | $\Delta\hat v(s')=\alpha\,[Y_t-\hat v]\,x(S_t)^\top x(s')$".

**2. "Dạng bảng là trường hợp riêng" là cụm cụt.** Viết "Bảng tra là trường hợp riêng của hàm tuyến tính".

**3. Gộp hai hàng Monte Carlo (cực tiểu và hội tụ) làm một, và bổ sung giả thiết "mọi lần ghé".**
- Lần ghé đầu tiên tới điểm khác ($-\tfrac{144}{85}$ trên xe đua, Nhận xét 07.13), nên đây là giả thiết không được bỏ.
- Hàng Monte Carlo cũng thiếu "cột độc lập" ($\Sigma_\mu$ khả nghịch là giả thiết của Định lý 07.12), trong khi hàng TD có.

**4. Đổi cột công thức sang dạng có nghĩa trên trang.**
- Dùng $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$ cho Monte Carlo và $\mathbb E[\delta_t\,x(S_t)]=0$ cho TD, thay cho $\Sigma_\mu^{-1}z_\mu$ và $\mathbf A^{-1}\mathbf c$.
- Đặt cạnh nhau, hai điều kiện dừng cho thấy ngay hướng TD không là gradient của $\overline{\mathrm{VE}}$. Ranh giới trong ghi chú đòi nói rõ điều này, mà hiện chỉ có ở dạng câu hỏi.
- Ghi "theo chính sách" đúng nghĩa: "dữ liệu do chính sách đang đánh giá sinh ra".

**5. Hàng phân kỳ.** Ghi "Mảnh hai trạng thái, chỉ cập nhật chuyển vào trạng thái sau, phân kỳ" để hệ số $1+\alpha(2\gamma-1)$ có bối cảnh.

**6. Đầu cột.** "Công thức hoặc thuật toán" lệch khuôn ba cột `Kết quả | Giả thiết không được bỏ | Công thức` của `CLAUDE.md`. Sửa về "Công thức" cũng bớt được 4 âm tiết.

**7. Số đếm.** Storyboard ghi "đo" mà không ghi số. Theo cách đếm của tôi, bản hiện tại khoảng 75 âm tiết nếu không đếm đầu bảng và khoảng 88 nếu đếm. Người dựng phải đo bằng `deck_lint.py` trước khi thêm hàng.

### `L07-6-03` (bốn phương pháp)

- **Sarsa, cột "Bảo đảm":** "ε cố định: dao động bị chặn" là cụm cụt, và đặt điều kiện sai chỗ. Theo Nhận xét 07.25, điều kiện là chính sách đổi theo $w$, không phải ε cố định. Đề xuất: "vào vùng bị chặn; nếu dừng thì nhất quán". Câu chuyện của storyboard ("dừng ở giá trị của chính sách đang thăm dò") cũng nên thêm chữ "nếu dừng".
- **Sarsa, cột "Dữ liệu dùng":** "chuyển và $A_{t+1}$" → "chuyển kèm hành động kế" (bớt một ký hiệu).
- **Q-learning, cột "Dữ liệu dùng":** "một chuyển" → "chuyển do hành vi sinh". Đây là chỗ duy nhất cho thấy thuật toán học khác chính sách.
- **Q-learning, cột "Bảo đảm":** "chưa có chung" → "không có bảo đảm tổng quát", đúng như ghi chú.
- **TD, cột "Giới hạn":** "chính sách cố định" → "chưa chọn hành động", khớp nhãn cạnh ở `L07-6-01`.
- **Cột "Bảo đảm" của Monte Carlo và TD:** điều kiện "theo chính sách" hiện chỉ nằm ở ghi chú người viết. Hoặc thêm vào ô, hoặc để thanh "theo chính sách" của sơ đồ neo phủ đúng hai khối dự đoán. Không nên phủ cả Sarsa như lớp 2 hiện tại.
- **Số đếm:** khoảng 87 âm tiết nếu đếm đầu bảng. Giữ các ô đề xuất trong khoảng 5 âm tiết.

### `L07-6-04` (vấn đề trung tâm)

**Mục 4 dễ làm hiểu sai.** "Khác chính sách cùng bootstrap có thể làm tham số phân kỳ" bỏ mất yếu tố xấp xỉ hàm. Sinh viên vừa học ở Bài 06 rằng Q-learning dạng bảng (khác chính sách, có bootstrap) hội tụ, nên câu này mâu thuẫn với điều đã biết.

**Còn thiếu:**
- Q-learning bán gradient không được nêu tên;
- vì sao hàm tuyến tính giải được vấn đề (khái quát hóa);
- đặc trưng quyết định sai số nhỏ nhất và chính sách đạt được (khóa 3 của trang tiêu đề không có trang nào đỡ);
- giả thiết "số trạng thái hữu hạn" của mọi định lý. Câu hỏi trung tâm hỏi đúng về không gian lớn hay liên tục.

**Số đếm:** bốn mục cộng hộp câu hỏi đã khoảng 85–88 âm tiết theo cách đếm của tôi, nên không thể thêm chữ.

**Đề xuất: chuyển câu trả lời sang hình.** Giữ hộp "Câu hỏi:". Dưới hộp là hình `central-answer-tree.svg`, cây điều kiện đọc từ trái sang phải, nhãn ≤ 5 âm tiết:
- gốc "hàm tuyến tính" → nhánh "bảng: trường hợp riêng";
- nút "theo chính sách?" (5 âm tiết):
  - nhánh "có", dự đoán: lá "Monte Carlo: cực tiểu" và "TD: điểm cố định";
  - nhánh "có", điều khiển: lá "Sarsa: vùng bị chặn";
  - nhánh "không" (kèm hai ô "bootstrap", "xấp xỉ hàm"): lá đỏ "Q-learning: có thể phân kỳ".

Dưới hình, hai câu đủ nghĩa:
- "Đặc trưng chọn trước quyết định sai số nhỏ nhất và chính sách tham lam đạt được."
- "Các định lý giả thiết số trạng thái hữu hạn; trên không gian liên tục chúng không áp dụng nguyên văn."

Ước lượng khoảng 65 âm tiết, dưới trần 80.

### `L07-6-05` (câu hỏi tự kiểm tra)

- **Câu 1 chỉ là nhắc lại:** đáp án in ngay ở hàng 1 của `L07-6-02`. Thay bằng câu vận dụng về lan cập nhật: "Với đặc trưng gộp hai trạng thái vào một nhóm, một cập nhật ở trạng thái này đổi giá trị ở trạng thái kia bao nhiêu?"
- **Câu 2:** thêm "… và nó tiến tới điểm nào, dưới giả thiết nào?" để câu kiểm cả giả thiết theo chính sách.
- **Câu 3:** giữ.
- **Thêm câu 4, vận dụng sang tình huống mới** (Câu hỏi ôn cuối chương, câu 3 của ghi chú): "Một tác tử học Q-learning bán gradient trên các chuyển cũ do chính sách khác sinh ra. Định lý nào của bài bảo đảm $w$ hội tụ?" Câu này kiểm đúng một giả thiết. Rút gọn chữ các câu khác để giữ dưới 80.

### `L07-6-06` (bài tập về nhà)

Đúng luật. Chỉ một lưu ý: cột "Mạch" nên dùng đúng tên mạch như trên trang tiêu đề mạch, rút gọn nhất quán.

### `L07-6-07` (tài liệu tham khảo)

Thiếu nguồn của ví dụ chung: Klein và Abbeel, CS188 (xe đua). Có thể ghép vào dòng 4. Bertsekas và Tsitsiklis (1996) chỉ cần nếu mặt trang nêu cận cho bài toán theo lượt.

---

## Kiểm trình tự NT-RL-14 cho cả bài (theo bảng 1.5 của storyboard chung)

| Bước | Bài toán 1: Monte Carlo (đủ), TD(0) (rút gọn) | Bài toán 2: Sarsa (đủ), Q-learning (rút gọn) | Nhận xét |
|---|---|---|---|
| 1 bài toán | `L07-1-05`, `L07-1-07` | `L07-4-01` | **Lệch:** yêu cầu là mạch mở đầu nêu cả hai bài toán. Bài toán điều khiển với $\hat q$ chỉ được phát biểu ở mạch 4; mạch 1 chỉ có hàng "Điều khiển" trên sơ đồ neo `L07-1-04`. Cần kiểm `L07-1-07` có nêu bài toán 2 hay không. |
| 2 ví dụ | `L07-1-06` | `L07-4-02` | **Lệch nhẹ:** ví dụ `L07-1-06` đứng trước định nghĩa bài toán `L07-1-07`. |
| 3 ứng dụng | `L07-1-09` | `L07-4-03` | Đúng. Ở bài toán 1, ứng dụng đứng sau câu hỏi `L07-1-08`. |
| 4 tính chất | `L07-2-01`–`L07-2-07` | `L07-4-04` | Đúng. |
| 5 ý tưởng + tính tay | `L07-2-08`; `L07-3-02`–`L07-3-03` | `L07-4-05`; `L07-5-01` | **Lệch nhẹ:** `L07-5-01` gánh cả giới hạn có số của Sarsa lẫn ý tưởng kèm cập nhật tính tay, hai bước trên một trang có trần 40. |
| 6 listing + chạy tay | `L07-2-09`/`-10`; `L07-3-04`/`-05` | `L07-4-06`/`-07`; `L07-5-02`/`-03` | Đúng: chạy tay ngay sau listing, cùng lượt, có cột thuật toán trước. |
| 7 cài đặt | `L07-2-11`; ghi chú diễn giả | `L07-4-08`; ghi chú diễn giả | Đúng với vòng rút gọn. |
| 8 đánh giá | `L07-2-12`–`-14`; `L07-3-06`–`-10` | `L07-4-09`; `L07-5-04`–`-08` | Đúng theo yêu cầu của tác giả. Đánh giá của TD dài 5 trang, nặng hơn "một dòng" của vòng rút gọn. Không trừ, vì yêu cầu có nêu riêng. |
| 9 cải tiến (giới hạn có số) | `L07-3-01` (bốn bước) | `L07-5-01` | Đúng. |
| 10 câu hỏi, bài tập | `L07-2-15`/`-16`; `L07-3-11`/`-12` | `L07-4-10`/`-11`; `L07-5-09`–`-11` | Mạch 5 không có trang "Bài tập: …" riêng; bài tổng hợp có lời giải đóng cả hai vai. Xem câu hỏi cho tác giả. |
| Tổng kết | `L07-6-00`–`-07` | | Thứ tự đúng TB32. **Lệch:** lớp 1–2 của `L07-6-01` và các cột "Mục tiêu", "Bảo đảm", "Giới hạn" của `L07-6-03` lặp gần nguyên chữ. |

**Ranh giới và giả thiết trong mạch 6:**
- TD bán gradient hội tụ khi học theo chính sách: có, nhưng thiếu "μ của chính sách đang đánh giá".
- Hướng TD không là gradient của $\overline{\mathrm{VE}}$: chỉ có ở dạng câu hỏi.
- Q-learning bán gradient không có bảo đảm tổng quát: có, nhưng là cụm cụt.
- Cận (9.14): không xuất hiện, chấp nhận được. Nếu thêm thì ghi "nhiệm vụ tiếp diễn" (xem câu hỏi cho tác giả).
- Không định nghĩa lại khái niệm của Bài 05–06: đạt.

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - `L07-6-00`: khóa gọi Monte Carlo gradient là bán gradient;
  - `L07-6-04`, `L07-6-02`: thiếu lý do hàm tuyến tính giải được vấn đề (khái quát hóa, lan cập nhật).
- **Trả lời câu hỏi trung tâm:**
  - `L07-6-04` mục 4 thiếu yếu tố xấp xỉ hàm, mâu thuẫn với Q-learning dạng bảng;
  - Q-learning không được nêu tên;
  - thiếu điều kiện "số trạng thái hữu hạn";
  - thiếu vai trò của đặc trưng.
- **Mạch dẫn dắt:**
  - `L07-6-01` (lớp 1–2) và `L07-6-03` lặp nhau;
  - sơ đồ tổng kết khác hình học của `L07-1-04`;
  - trình tự cả bài: bài toán 2 không có ở mạch mở đầu, `L07-1-06` đứng trước `L07-1-07`, `L07-5-01` gộp hai bước.
- **Bảng phương pháp và giới hạn:**
  - `L07-6-03`: ô Sarsa sai điều kiện và mâu thuẫn với `L07-6-01`;
  - ô dữ liệu của Q-learning không cho thấy học khác chính sách;
  - "chưa có chung" là cụm cụt;
  - thiếu giới hạn chung "đặc trưng chọn trước".
- **Liên kết ví dụ–toán:**
  - `L07-6-02`: $\Sigma_\mu$, $z_\mu$, $\mathbf A$, $\mathbf c$, "mảnh hai trạng thái" không có nghĩa trên trang;
  - `L07-6-01`: $x(S_t)$ không có nhãn, chú giải thiếu $x(S_t,A_t)$.
- **Cân bằng trực giác–chứng minh:**
  - `L07-6-02`: không kết quả nào có lý do một dòng. Hai điều kiện dừng ($\nabla\overline{\mathrm{VE}}=0$ so với $\mathbb E[\delta_t x]=0$) sẽ cho lý do đó gần như miễn phí;
  - vì sao bộ ba gây phân kỳ không có trên trang.
- **Câu hỏi tự kiểm tra:**
  - `L07-6-05`: câu 1 là nhắc lại một dòng của `L07-6-02`;
  - thiếu câu vận dụng sang tình huống mới.

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng ở bảng tổng kết.** Luật cho tối đa 4 ký hiệu nội dòng mỗi trang. `L07-6-02` có khoảng 7, `L07-6-03` có 5, nhưng `CLAUDE.md` bắt buộc cột "Công thức". Nếu trần 4 áp cho ô bảng thì chỉ sửa được bằng cách trái một trong hai luật. Xin xác nhận bảng tổng kết được miễn. Tôi không trừ điểm vì chỗ này.
2. **Đầu bảng có tính vào số âm tiết không?** Câu trả lời quyết định `L07-6-02`, `L07-6-03`, `L07-6-04` có vượt trần 80 hay không (ước lượng của tôi khoảng 85–89 nếu tính). Deck đã ở trần 72 trang, nên không tách trang được. Nếu đầu bảng được tính, cần quyết bỏ nội dung nào.
3. **Tên gọi cho điều kiện của cận (9.14).** Yêu cầu ghi "bài toán liên tục", ghi chú viết "nhiệm vụ tiếp diễn". Trong bài này, "liên tục" dễ bị hiểu là không gian trạng thái liên tục. Đề nghị dùng "tiếp diễn" trên mặt trang.
4. **Bài tập của mạch 5.** Mạch 5 chỉ có bài tổng hợp 07.6 với lời giải trên mặt trang, không có trang "Bài tập: …" không lời giải. Bài tổng hợp có được tính là bài tập của mạch không? Thêm trang thì vượt trần 72.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | 7: thấy được việc của mạch và câu hỏi trung tâm, nhưng lý do hàm tuyến tính giải được vấn đề không có trên trang (`L07-6-04`) và khóa ở `L07-6-00` gọi sai Monte Carlo gradient; cộng 0,5 vì phần còn lại kể lại được. |
| Trả lời câu hỏi trung tâm | 7 | 7: có câu trả lời và điều kiện "theo chính sách", nhưng câu bộ ba ở `L07-6-04` thiếu xấp xỉ hàm, thiếu Q-learning và giả thiết số trạng thái hữu hạn. |
| Mạch dẫn dắt | 7,5 | 7: thứ tự đúng TB32, nhưng `L07-6-01` và `L07-6-03` lặp nhau, sơ đồ khác hình mở đầu, và trình tự cả bài lệch ở bài toán 2 và `L07-1-06`/`L07-1-07`; cộng 0,5 vì mỗi trang vẫn đẩy câu trả lời thêm một bước. |
| Bảng phương pháp và giới hạn | 7,5 | 8 chưa đạt: đủ bốn hàng và cột, giới hạn mở cải tiến kế tiếp, nhưng ô Sarsa sai điều kiện, ô dữ liệu của Q-learning không cho thấy học khác chính sách, và thiếu giới hạn chung về đặc trưng. |
| Liên kết ví dụ–toán | 7,5 | 8 chưa đạt: phần lớn ký hiệu có nghĩa nhờ màu và chú giải, nhưng $\Sigma_\mu$, $z_\mu$, $\mathbf A$, $\mathbf c$, $x(S_t)$ không có nghĩa trên trang (`L07-6-01`, `L07-6-02`). |
| Cân bằng trực giác–chứng minh | 7,5 | 7: các kết quả có giả thiết nhưng không có lý do một dòng, kể cả chỗ TD không là gradient và chỗ bộ ba gây phân kỳ; cộng 0,5 vì sơ đồ neo giữ được trực giác về khung chung. |
| Câu hỏi tự kiểm tra | 8 | 8: có câu khái niệm kiểm đúng một phân biệt (câu 2, câu 3), nhưng câu 1 là nhắc lại và thiếu câu vận dụng sang tình huống mới. |
