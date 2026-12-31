# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-07/storyboard.md` tại `87ff9ad` cộng thay đổi chưa commit; 13 trang (L07-6-00, L07-6-07, L07-1-04, L06-5-01, L06-5-07, L07-6-01, L07-6-03, L07-6-02, L07-2-12, L07-2-15, L07-6-04, L07-6-05, L07-6-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 07: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-1-04). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard, nhận xét lần trước, phần chung và các mục liên quan của ghi chú. Báo cáo ở dưới.

# Nhận xét bản sửa storyboard mạch 6 "Tổng kết", Bài 07 (Xấp xỉ hàm)

## Kể lại như sinh viên

*(Chỉ đọc mục "Mặt trang" và hình dự kiến của `L07-6-00`–`L07-6-07`.)*

### 1. Ý đồ của phần này

Khi có quá nhiều trạng thái thì không lập được bảng (`L07-6-04`). Bài thay bảng bằng một hàm tuyến tính dùng chung tham số, nhờ đó một cập nhật lan sang các trạng thái khác (`L07-6-02` hàng 2, `L07-6-04` mục 1). Mạch này xếp bốn thuật toán của bài lên một sơ đồ hai hàng, dự đoán và điều khiển. Sau đó nó nêu mục tiêu, bộ ba bất ổn và giới hạn của từng thuật toán, ghi mỗi kết quả cùng giả thiết của nó, rồi trả lời câu hỏi trung tâm.

So với bản trước, lần này tôi kể được vì sao hàm tuyến tính giúp được: dòng "Cập nhật lan sang trạng thái khác" cho lý do đó.

### 2. Từng phương pháp

**Monte Carlo gradient**
- **Ý tưởng:** lấy lợi tức làm mục tiêu và dời $w$ về phía mục tiêu đó (`L07-6-01`, lớp 1).
- **Các bước:** chờ hết lượt. Ở mỗi trạng thái đã ghé, so lợi tức với giá trị đang ước lượng, rồi dời $w$ một bước theo đặc trưng của trạng thái đó.
- **Vì sao giải được vấn đề:** với dữ liệu theo chính sách và cập nhật ở mọi lần ghé, nó tới cực tiểu của sai số (`L07-6-02`).
- **Phải tự suy:** vì sao đây là gradient thật. Trang chỉ nói "mục tiêu chứa $w$ … : bán gradient". Tôi phải tự biết rằng lợi tức không chứa $w$ (`L07-6-01`).
- **Không rút ra được từ trang chiếu (`L07-6-02`):** "sai số" cân các trạng thái theo gì. $\Sigma_\mu$ và $\mu$ chỉ có trong ô giả thiết, không có nghĩa trên trang.

**TD(0) bán gradient**
- **Ý tưởng:** thay lợi tức bằng phần thưởng một bước cộng $\gamma$ nhân giá trị ước lượng ở trạng thái kế.
- **Các bước:** sau mỗi chuyển, tính mục tiêu, so với ước lượng hiện tại, rồi dời $w$. Mục tiêu chứa $w$ nhưng không lấy đạo hàm qua nó, nên gọi là bán gradient (`L07-6-01`).
- **Khác Monte Carlo:** không phải chờ hết lượt.
- **Không rút ra được từ trang chiếu:**
  - Điểm cố định TD so với cực tiểu thì tốt hơn hay kém hơn, và đổi lại được gì (`L07-6-02`, `L07-6-03`, `L07-6-04`). Không trang nào của mạch nói điểm cố định TD thường có sai số lớn hơn cực tiểu.
  - $\delta_t$ và kỳ vọng $\mathbb E$ trong $\mathbb E[\delta_t x(S_t)]=0$ đo gì (`L07-6-02`).
  - Đặt hai điều kiện dừng cạnh nhau không đủ để tôi kết luận "hướng TD không là gradient của sai số giá trị". Câu đó không có trên trang, chỉ có ở dạng câu hỏi (`L07-6-05` câu 2).
- **Không khớp:** giới hạn của TD(0) là "chính sách cho trước" ở `L07-6-03`, nhưng trên cạnh của hình `L07-6-01` lại là "chưa chọn hành động".

**Sarsa bán gradient**
- **Ý tưởng:** dùng cùng mục tiêu TD, nhưng trên cặp trạng thái–hành động, với hành động kế đã chọn.
- **Các bước:** đi một bước, chọn hành động kế, lấy giá trị cặp kế làm mục tiêu rồi cập nhật $w$.
- **Bảo đảm:** chính sách cố định thì như TD; chính sách đổi theo $w$ thì "dao động".
- **Không rút ra được từ trang chiếu (`L07-6-03`):**
  - cái gì dao động, $w$ hay chính sách, và nếu dừng thì dừng ở đâu;
  - hành động được chọn theo $\hat q$ ra sao ("thăm dò" chỉ là một chữ).

**Q-learning bán gradient**
- **Ý tưởng:** thay giá trị cặp kế bằng giá trị cực đại ở trạng thái kế.
- **Dữ liệu và bảo đảm:** chuyển do chính sách hành vi sinh ra; có đủ ba ô của bộ ba bất ổn; có thể phân kỳ; không có bảo đảm tổng quát (`L07-6-01`, `L07-6-03`).
- **Không rút ra được từ trang chiếu:**
  - Vì sao đủ ba yếu tố thì có thể phân kỳ. Hàng "Mảnh hai trạng thái phân kỳ" chỉ cho điều kiện $\gamma>\tfrac12$, không cho cơ chế (`L07-6-01`, `L07-6-02`).
  - **Mâu thuẫn dễ làm hiểu sai.** `L07-6-02` nói bảng tra là trường hợp riêng của hàm tuyến tính. Nếu vậy, Q-learning dạng bảng của Bài 06 cũng có ô "xấp xỉ hàm", tức đủ ba ô ở lớp 2 `L07-6-01`, nhưng Bài 06 cho nó hội tụ. Mặt trang không nói "xấp xỉ hàm" ở đây nghĩa là tham số dùng chung cho nhiều trạng thái.

### 3. Các công thức chính

**Quy tắc chung $w\leftarrow w+\alpha[Y_t-\hat v(S_t,w)]\,x(S_t)$ (`L07-6-01`)**
- (1) là mục tiêu, riêng cho mỗi thuật toán; lớp 1 của hình cho biết mục tiêu của từng thuật toán.
- (2) là sai số giữa mục tiêu và ước lượng.
- (3) là đặc trưng của trạng thái vừa ghé. Nó quyết định cập nhật lan đi đâu: tôi đọc ra điều này khi ghép với hàng 2 của `L07-6-02`.
- $\alpha$ là bước học, nhắc lại từ Bài 05.
- Khi điều khiển, thay bằng $\hat q$ và $x(S_t,A_t)$.
- Kể lại được đủ.

**$\Delta\hat v(s')=\alpha[Y_t-\hat v]\,x(S_t)^\top x(s')$ (`L07-6-02`)**
- Lượng đổi ở trạng thái khác bằng bước học nhân sai số nhân độ chồng đặc trưng.
- Đặc trưng chỉ thị thì độ chồng bằng 0, đúng như bảng tra.
- Kể lại được.

**$\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$**
- Gradient của sai số bằng 0 thì đó là cực tiểu: kể được.
- $\mu$ trong $\overline{\mathrm{VE}}$: không rút ra được (`L07-6-02`).

**$\mathbb E[\delta_t x(S_t)]=0$**
- Không rút ra được rằng đây là "cập nhật TD trung bình bằng 0", và $\delta_t$ chính là (2) khi mục tiêu là mục tiêu TD (`L07-6-02`).

**$\gamma>\tfrac12$ của mảnh hai trạng thái**
- Đọc được là điều kiện phân kỳ.
- "Chỉ chuyển đầu" là chuyển nào thì phải nhớ lại mạch 5 (`L07-6-02`).

**Bốn mục tiêu ở `L07-6-03`**
- Đọc được nhờ màu và lớp 1 của hình.

**Cần sửa trước hết:**
- `L07-6-01`: nhãn "xấp xỉ hàm" gây mâu thuẫn với bảng tra; thiếu một câu "lợi tức không chứa $w$".
- `L07-6-02`: thiếu nghĩa của $\delta_t$, $\mu$, $\Sigma_\mu$; thiếu câu so sánh điểm cố định TD với cực tiểu.
- `L07-6-03` và `L07-6-01`: giới hạn của TD(0) ghi hai cách khác nhau.
- `L07-6-04`: xem góp ý bên dưới.

---

## Đối chiếu với nhận xét trước

| Trang | Đề xuất trước | Đã làm? | Đánh giá |
|---|---|---|---|
| `L07-6-00` | Khóa không gọi Monte Carlo gradient là bán gradient | Có | Đúng. Còn dùng tên tắt "TD", "sai số" (xem dưới). |
| `L07-6-01` | Cùng hình học với `L07-1-04` | Phần lớn | Có hàng mang tên bài toán, mũi tên dọc, khối "hàm tuyến tính". Khối gốc ở `L07-1-04` là "Hàm tuyến tính, sai số giá trị"; hình nhỏ đầu hàng không được nhắc. |
| `L07-6-01` | Nhãn (2), (3) và chú giải thành câu | Có | Nhãn (3) chưa nói "quyết định cập nhật lan đi đâu", nhưng `L07-6-02` hàng 2 bù được. |
| `L07-6-01` | Câu "bán gradient", câu chuyển sang cặp | Có | Câu "bán gradient" ngắn, chủ ngữ của "nó" mơ hồ. |
| `L07-6-01` | Lớp 1 "giá trị cặp kế", "cực đại cặp kế" | Có | Tốt. |
| `L07-6-01` | Lớp 2 là ô cờ của bộ ba | Có, thêm "$\pi$ cố định: như TD" | Ý tốt, nhưng nhãn "xấp xỉ hàm" gây mâu thuẫn với bảng tra (lỗi mới, quan trọng). |
| `L07-6-01` | Lớp 3 "chưa chọn hành động", dải "đặc trưng chọn tay" | Có | Bảng `L07-6-03` chưa sửa theo, nên hai chỗ lệch nhau. |
| `L07-6-02` | Thêm hàng lan cập nhật | Có | Tốt, sửa đúng lỗ hổng lớn nhất của bản trước. |
| `L07-6-02` | "Bảng tra là trường hợp riêng **của hàm tuyến tính**" | Một nửa | Vẫn cụt chữ "của gì". Gộp trạng thái chưa có. |
| `L07-6-02` | Gộp hàng Monte Carlo, thêm "mọi lần ghé", "cột độc lập" | Có | Giả thiết viết hai cách ($\Sigma_\mu$ khả nghịch; "cột độc lập trên $\mu>0$"), ký hiệu không có nghĩa trên trang. |
| `L07-6-02` | Hai điều kiện dừng thay $\Sigma_\mu^{-1}z_\mu$, $\mathbf A^{-1}\mathbf c$ | Có | Thiếu một câu đọc kết quả (TD không là gradient, không là cực tiểu). |
| `L07-6-02` | Nghĩa của "theo chính sách" trên mặt trang | Không | Chuyển sang ghi chú diễn giả, mà người chấm không đọc. Chấp nhận được, vì từ này đã học ở Bài 06. |
| `L07-6-02` | Hàng phân kỳ có bối cảnh | Một nửa | "chỉ chuyển đầu" vẫn là cụm cụt. |
| `L07-6-02` | Đầu cột "Công thức" | Có | Đúng. |
| mọi trang | Ghi số đếm đo được thay "đo" | **Không** | Vẫn chỉ ghi "đo". Theo ước lượng của tôi, `L07-6-02` và `L07-6-03` vượt 80 (xem dưới). |
| `L07-6-03` | Ô Sarsa: điều kiện là chính sách đổi theo $w$ | Có | "dao động" chưa đúng chữ của Nhận xét 07.25 ("vùng bị chặn"). |
| `L07-6-03` | Ô dữ liệu và ô bảo đảm của Q-learning | Có | Nên ghi "chính sách hành vi", không ghi tắt "hành vi". |
| `L07-6-03` | Giới hạn TD: "chưa chọn hành động" | **Không** | Còn "chính sách cho trước". |
| `L07-6-04` | Mục bộ ba không thiếu xấp xỉ hàm; nêu Q-learning; khái quát hóa; vai trò đặc trưng | Có | Các ý đều có. Nhưng giờ có **5 mục danh sách** (trần 4); thiếu điều kiện "số trạng thái hữu hạn"; câu hỏi lệch chữ với `L07-1-10`. |
| `L07-6-04` | Cây điều kiện | Bác, lý do "trùng lớp 2" | Hợp lý. |
| `L07-6-05` | Câu 1 vận dụng; câu 2 thêm giả thiết; câu tình huống mới | Câu 1, 3 có; câu 2 một nửa | Câu 2 hỏi "Nó tới đâu?" mà không hỏi "dưới giả thiết nào". |
| `L07-6-06` | Tên mạch nhất quán | Có | Đúng. |
| `L07-6-07` | Thêm Klein và Abbeel | Có | Đúng. |

**Kết luận đối chiếu:** phần lớn đề xuất đã được làm, và làm đúng hướng. Còn bốn chỗ sót:
- số đếm vẫn không ghi số đo;
- giới hạn của TD(0) lệch giữa hình và bảng;
- "trường hợp riêng" chưa đủ chữ;
- câu 2 của `L07-6-05` chưa hỏi giả thiết.

Bản sửa cũng sinh ra hai lỗi mới:
- nhãn "xấp xỉ hàm" ở lớp 2 `L07-6-01`;
- năm mục danh sách ở `L07-6-04`.

---

## Góp ý theo trang

### `L07-6-00` (trang tiêu đề mạch)
- **Tên thuật ngữ.** "Monte Carlo gradient cực tiểu sai số, TD tìm điểm cố định" dùng "sai số" thay cho "sai số giá trị" và "TD" thay cho "TD(0) bán gradient". Ở Bài 05, "TD" là TD dạng bảng. Đề xuất: "theo chính sách: cực tiểu sai số giá trị hay điểm cố định TD".
- **Thiếu bài toán điều khiển.** Không khóa nào nói về Sarsa và Q-learning, trong khi một nửa bài là điều khiển. Còn chỗ cho cụm thứ năm. Đề xuất: "Sarsa học giá trị chính sách thăm dò, Q-learning nhắm chính sách tham lam".

### `L07-6-01` (sơ đồ neo có lớp)
1. **Sửa trước hết: nhãn ô thứ nhất của bộ ba.** Đổi "xấp xỉ hàm" thành "tham số dùng chung" (5 âm tiết, không bị đếm), đúng nghĩa của Định nghĩa 07.29: khác đặc trưng chỉ thị. Khi đó bảng tra không có ô này, nên Q-learning dạng bảng chỉ có hai trong ba yếu tố và không còn mâu thuẫn với `L07-6-02` hàng 1. Giữ tên "bộ ba bất ổn" ở chú thích lề.
2. **Câu "bán gradient" viết thành hai câu đủ nghĩa:**
   - "Mục tiêu TD, Sarsa và Q-learning chứa $w$; cập nhật không lấy đạo hàm qua mục tiêu, nên gọi là bán gradient."
   - "Lợi tức không chứa $w$, nên Monte Carlo gradient là gradient thật."

   Hai câu này trả lời trước câu 2 của `L07-6-05` một nửa. Như vậy được: câu 2 kiểm ý "tới đâu, dưới giả thiết nào".
3. **Một dòng vì sao bộ ba có thể gây phân kỳ**, đặt dưới lớp 2: "Đủ ba yếu tố: mục tiêu dựa vào giá trị trạng thái kế, mà dữ liệu có thể không bao giờ sửa giá trị đó." Câu này theo đoạn "Trực quan" sau Định nghĩa 07.29. Bù chữ bằng cách rút chú giải (1) còn "mục tiêu, riêng mỗi thuật toán".
4. **Hai nhãn trên cùng mũi tên TD → Sarsa.** Mũi tên đã có "từ trạng thái sang cặp", lớp 3 thêm "chưa chọn hành động". Ghi rõ cho người vẽ: giới hạn (vì sao chuyển) ở bên trái, cái đổi ở bên phải, và lớp 3 chỉ tô nhãn giới hạn.
5. **Nhãn Sarsa.** "$\pi$ cố định: như TD" dài 6 âm tiết, nên bị đếm. Đổi thành "$\pi$ cố định: như TD(0)" (vẫn bị đếm), hoặc rút ngắn thành "$\pi$ cố định" kèm một mũi tên nét đứt sang khối TD(0).

### `L07-6-02` (kết quả chính)
1. **Nhãn không có trong danh sách được phép.** "Định lý hội tụ: …" không phải nhãn hợp lệ. Viết: "**Giả thiết:** hai định lý hội tụ cần số trạng thái hữu hạn, thưởng bị chặn, các cột đặc trưng độc lập, bước học Robbins–Monro."
   - Gom "cột độc lập" lên dòng này thì bỏ được $\Sigma_\mu$ khả nghịch và "cột độc lập trên $\mu>0$" khỏi hai hàng: bớt ký hiệu và âm tiết, và hai hàng dùng một cách nói.
   - "Đặc trưng bị chặn" tự đúng khi số trạng thái hữu hạn, có thể bỏ.
2. **"Bảng tra là trường hợp riêng"** viết thành "Bảng tra, gộp trạng thái là trường hợp riêng của hàm tuyến tính | đặc trưng chỉ thị của trạng thái, của nhóm". Câu này đúng yêu cầu "trường hợp riêng" của tác giả.
3. **Gọi đúng tên:** "Monte Carlo gradient tới cực tiểu của sai số giá trị", "TD(0) bán gradient tới điểm cố định TD".
4. **Câu đọc kết quả (cân bằng trực giác–chứng minh).** Ô "Kết quả" của hàng TD thêm "thường không là cực tiểu", hoặc thêm dưới bảng: "**Diễn giải:** Monte Carlo gradient dừng nơi gradient của sai số giá trị bằng 0; TD(0) bán gradient dừng nơi cập nhật TD trung bình bằng 0, nên hướng TD không là gradient của sai số giá trị." Câu này cho $\delta_t$ và $\mathbb E$ nghĩa trên trang, và nêu đúng ranh giới mà ghi chú đòi.
5. **Hàng phân kỳ.** "chỉ chuyển đầu" → "chỉ cập nhật chuyển vào trạng thái sau".
6. **Số đếm.** Ước lượng của tôi:

   | Phần | Âm tiết |
   |---|---|
   | dòng đầu | khoảng 16 |
   | năm hàng | khoảng 76 |
   | đầu bảng | khoảng 10 |
   | **Tổng** | **khoảng 90–100**, trên trần 80 |

   Thêm câu ở mục 4 thì phải bù bằng mục 1 (bớt khoảng 9) và bằng cách gộp hai hàng đầu thành một hàng "lan cập nhật; bảng tra là trường hợp riêng". Người dựng phải đo bằng `deck_lint.py` và ghi số vào storyboard.

### `L07-6-03` (bốn phương pháp)
- **Giới hạn của TD(0):** "chính sách cho trước" → "chưa chọn hành động", khớp lớp 3 của `L07-6-01`.
- **Giới hạn của Sarsa:** "học cả thăm dò" → "giá trị chính sách thăm dò", khớp nhãn cạnh "giá trị thăm dò".
- **Bảo đảm của Sarsa:** "$\pi$ theo $w$: dao động" → "$\pi$ theo $w$: vùng bị chặn, nếu dừng thì nhất quán" (Nhận xét 07.25).
- **Dữ liệu của Q-learning:** "chuyển do hành vi sinh" → "chuyển do chính sách hành vi sinh".
- **Thiếu so sánh chệch–phương sai:**
  - giới hạn của Monte Carlo gradient: "chờ hết lượt, phương sai lớn";
  - bảo đảm của TD(0): "điểm cố định TD, sai số giá trị không nhỏ hơn cực tiểu".

  Đây là kết quả của mục tiêu 4 ("So sánh cực tiểu sai số với điểm cố định TD"), hiện vắng khỏi cả mạch.
- **Số đếm:** khoảng 90 âm tiết nếu đếm đầu bảng. Giữ mỗi ô ≤ 6 âm tiết, và đo lại.

### `L07-6-04` (vấn đề trung tâm)
1. **Câu hỏi lệch chữ với mở đầu.** Câu ở trang này thiếu "từ các lượt" so với `L07-1-10` (storyboard chung §1.1). Chép đúng nguyên văn.
2. **Năm mục danh sách** vượt trần 4. Trang này không thuộc ngoại lệ "Mục tiêu", "Nội dung". Đề xuất bốn mục, mỗi mục kèm điều kiện:
   - "Tham số dùng chung làm cập nhật lan sang trạng thái khác."
   - "Theo chính sách: Monte Carlo gradient tới cực tiểu, TD(0) bán gradient tới điểm cố định TD."
   - "Sarsa bán gradient học giá trị thăm dò; Q-learning bán gradient đủ bộ ba, có thể phân kỳ."
   - "Các định lý cần số trạng thái hữu hạn; đặc trưng chọn trước giới hạn sai số và chính sách đạt được."

   Mục 4 thêm đúng điều kiện còn thiếu cho câu hỏi về không gian lớn hay liên tục, và gộp mục "bộ ba" vào mục 3.
3. **Hình nhỏ định tính** (không số, đúng TB32), cạnh mục 2:
   - một đường cong hình chén của sai số giá trị theo $w$;
   - chấm ở đáy ghi "cực tiểu";
   - chấm lệch ra một bên ghi "điểm cố định TD", kèm một mũi tên ngắn ghi "gradient ≠ 0".

   Nhãn ≤ 5 âm tiết. Hình nói bằng hình chỗ mà bảng chỉ nói bằng ký hiệu.
4. **Số đếm:** hộp câu hỏi khoảng 19 âm tiết, bốn mục khoảng 65, nên sát trần 80. Đo lại.

### `L07-6-05` (câu hỏi tự kiểm tra)
- **Câu 1.** "Hai trạng thái cùng nhóm gộp." chưa đủ nghĩa. Viết: "Hai trạng thái thuộc cùng một nhóm khi gộp trạng thái."
- **Câu 2.** "Nó tới đâu?" → "Nó tới điểm nào, dưới giả thiết nào?"
- **Câu 3** liệt kê sẵn cả ba yếu tố, nên sinh viên chỉ cần dò lớp 2. Đề xuất đổi phần hỏi thành: "… Bỏ yếu tố nào thì có bảo đảm trở lại, và phải trả giá gì?" (Nhận xét 07.30). Câu hỏi khi đó kiểm một phân biệt, không chỉ nhận diện.
- **Số đếm:** khoảng 85 âm tiết, có thể vượt 80. Rút câu 3 khi sửa.

### `L07-6-06`, `L07-6-07`
Đúng luật. Không còn góp ý đáng kể.

---

## Kiểm trình tự NT-RL-14 cho cả bài (theo bảng 1.5 của storyboard chung)

| Bước | Bài toán 1: Monte Carlo gradient (đủ), TD(0) bán gradient (rút gọn) | Bài toán 2: Sarsa (đủ), Q-learning (rút gọn) | Nhận xét |
|---|---|---|---|
| 1 bài toán | `L07-1-05`, `L07-1-06` | `L07-1-06` (hàng "Điều khiển"), `L07-4-01` | **Đã sửa:** mở đầu nêu cả hai bài toán. |
| 2 ví dụ | `L07-1-07` | `L07-4-02` | **Đã sửa:** ví dụ đứng sau định nghĩa. |
| 3 ứng dụng | `L07-1-09` | `L07-4-03` | Câu hỏi `L07-1-08` chen giữa ví dụ và ứng dụng: lệch nhẹ. |
| 4 tính chất | `L07-2-01`–`-07` | `L07-4-04` | Đúng. |
| 5 ý tưởng + tính tay | `L07-2-08`; `L07-3-02`–`-03` | `L07-4-05`; `L07-5-01` | **Còn lệch:** `L07-5-01` gánh cả giới hạn có số lẫn ý tưởng kèm tính tay. Cách sửa trong luật: gộp hai trong năm trang đánh giá `L07-5-04`–`-08` để lấy một trang tách `L07-5-01`. |
| 6 listing + chạy tay | `L07-2-09`/`-10`; `L07-3-04`/`-05` | `L07-4-06`/`-07`; `L07-5-02`/`-03` | Đúng. |
| 7 cài đặt | `L07-2-11`; ghi chú diễn giả | `L07-4-08`; ghi chú diễn giả | Đúng với vòng rút gọn. |
| 8 đánh giá | `L07-2-12`–`-14`; `L07-3-06`–`-10` | `L07-4-09`; `L07-5-04`–`-08` | Đúng. Riêng đánh giá của Sarsa (vòng đủ) chỉ có một trang, mỏng hơn các vòng khác. |
| 9 cải tiến | `L07-3-01` | `L07-5-01` | Đúng. |
| 10 câu hỏi, bài tập | `L07-2-15`/`-16`; `L07-3-11`/`-12` | `L07-4-10`/`-11`; `L07-5-09`–`-11` | Mạch 5 không có trang "Bài tập: …" không lời giải (xem câu hỏi cho tác giả). |
| Tổng kết | `L07-6-00`–`-07` | | Thứ tự đúng TB32. Lớp 3 `L07-6-01` và cột "Giới hạn" `L07-6-03` lặp chữ mà lại không khớp nhau. |

**Ranh giới và giả thiết trong mạch 6:**

| Yêu cầu | Trạng thái |
|---|---|
| TD hội tụ khi học theo chính sách | Có ("theo chính sách"). |
| Hướng TD không là gradient của $\overline{\mathrm{VE}}$ | Chỉ ngầm qua hai điều kiện dừng; cần một câu (`L07-6-02` mục 4). |
| Cận (9.14) | Không xuất hiện: chấp nhận được. |
| Q-learning bán gradient không có bảo đảm tổng quát | Có. |
| Không định nghĩa lại khái niệm của Bài 05–06 | Đạt. |

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - `L07-6-01`: nhãn "xấp xỉ hàm" làm bảng tra và bộ ba mâu thuẫn nhau;
  - `L07-6-02`, `L07-6-03`, `L07-6-04`: thiếu so sánh điểm cố định TD với cực tiểu;
  - `L07-6-00`: thiếu khóa về điều khiển.
- **Trả lời câu hỏi trung tâm:**
  - `L07-6-04`: câu hỏi lệch chữ với `L07-1-10`;
  - năm mục danh sách;
  - "đủ giả thiết" mơ hồ;
  - thiếu điều kiện số trạng thái hữu hạn;
  - mục Sarsa/Q-learning không có điều kiện.
- **Mạch dẫn dắt:**
  - `L07-6-01` lớp 3 và `L07-6-03` cột "Giới hạn" lặp mà lệch chữ;
  - trình tự cả bài: `L07-5-01` gộp hai bước, `L07-1-08` đứng trước ứng dụng.
- **Bảng phương pháp và giới hạn:**
  - `L07-6-03`: giới hạn TD(0) lệch hình;
  - ô Sarsa "dao động" chưa đúng chữ;
  - thiếu chệch–phương sai;
  - có thể vượt trần 80.
- **Liên kết ví dụ–toán:** `L07-6-02`: $\delta_t$, $\mathbb E$, $\mu$, $\Sigma_\mu$ không có nghĩa trên trang.
- **Cân bằng trực giác–chứng minh:**
  - `L07-6-02`: không câu đọc kết quả của hai điều kiện dừng;
  - `L07-6-01`: không lý do một dòng cho bộ ba.
- **Câu hỏi tự kiểm tra:**
  - `L07-6-05`: câu 2 không hỏi giả thiết;
  - câu 3 lộ sẵn ba yếu tố;
  - không câu nào kiểm vai trò của đặc trưng hay điểm dừng của Sarsa.

## Câu hỏi cho tác giả

1. **Ký hiệu nội dòng trong bảng tổng kết.** Storyboard dẫn "quyết định điều phối 4" để miễn trần 4 ký hiệu nội dòng cho `L07-6-02`, `L07-6-03`. Quyết định này không có trong danh sách luật tôi được đưa. Sau khi gom giả thiết lên dòng đầu, vẫn còn khoảng 6–8 ký hiệu, vì `CLAUDE.md` bắt buộc cột "Công thức". Xin xác nhận bảng tổng kết được miễn. Tôi không trừ điểm vì chỗ này.
2. **Đầu bảng có tính vào số âm tiết không?** Câu trả lời quyết định `L07-6-02`, `L07-6-03` có vượt 80 hay không. Deck đã ở trần 72 trang, nên không tách trang được.
3. **Bài tập của mạch 5.** Bài tổng hợp có lời giải có thay được trang "Bài tập: …" không lời giải của mạch 5 không? Thêm trang thì vượt 72; gộp hai trang đánh giá `L07-5-04`–`-08` thì giải phóng được một trang, nhưng trang đó tôi đã đề xuất dùng để tách `L07-5-01`.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: kể lại được mục đích và lý do (lan cập nhật đã lên trang), nhưng còn phải đoán ở nhãn "xấp xỉ hàm" mâu thuẫn với bảng tra (`L07-6-01`) và ở so sánh điểm cố định TD với cực tiểu. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa 7 và 8: có điều kiện "theo chính sách" cho dự đoán, nhưng câu hỏi lệch chữ với mở đầu, thiếu điều kiện số trạng thái hữu hạn, mục điều khiển không có điều kiện, và trang có năm mục (`L07-6-04`). |
| Mạch dẫn dắt | 8 | 8: mỗi trang đẩy câu trả lời thêm một bước và hai lệch của mở đầu đã sửa; còn lớp 3 `L07-6-01` lặp mà lệch chữ với cột "Giới hạn" `L07-6-03`, và `L07-5-01` gộp hai bước. |
| Bảng phương pháp và giới hạn | 8 | 8: đủ bốn hàng và các cột, mỗi giới hạn mở cải tiến kế tiếp; còn giới hạn TD(0) lệch hình, ô Sarsa chưa đúng chữ, thiếu chệch–phương sai. |
| Liên kết ví dụ–toán | 8 | 8: quy tắc chung và công thức lan cập nhật kể lại được từng số hạng; còn $\delta_t$, $\mathbb E$, $\mu$, $\Sigma_\mu$ ở `L07-6-02` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa 7 và 8: kết quả đều có giả thiết và lan cập nhật có lý do, nhưng điểm cố định TD và bộ ba bất ổn không có lý do một dòng trên trang (`L07-6-01`, `L07-6-02`). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa 8 và 9: có câu khái niệm (câu 2) và hai câu vận dụng (câu 1, câu 3 tình huống mới); câu 2 chưa hỏi giả thiết và câu 3 lộ sẵn ba yếu tố (`L07-6-05`). |
