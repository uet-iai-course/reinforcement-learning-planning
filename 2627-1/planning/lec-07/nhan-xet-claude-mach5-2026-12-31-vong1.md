# Nhận xét của Claude CLI (thay Codex): mạch 5 "Q-learning bán gradient và bộ ba bất ổn", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 12 trang (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Q-learning bán gradient và bộ ba bất ổn" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/5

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L07-5-00, L07-5-01, L07-5-02, L07-5-03, L07-5-04, L07-5-05, L07-5-06, L07-5-07, L07-5-08, L07-5-09, L07-5-10, L07-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo rà soát mạch 5: Q-learning bán gradient và bộ ba bất ổn (L07-5-00 … L07-5-11)

Tôi đã đọc lần lượt 12 ảnh trong `trang/`, đối chiếu công thức với `mach.md` và kiểm lại các mạch trước bằng `cac-mach-khac.md`. Các số trên trang đều được tính lại. Bảng chạy tay L07-5-03 đúng ở cả bảy hàng. Nghiệm $(7/5;\,-19/36)$ (hành vi $\varepsilon=\tfrac12$) và $(5/4;\,-179/112)$ (hành vi chọn đều) ở L07-5-04 đúng. Các hệ số $9/8$, $6/5$, $9/16$, $(9/8)^{40}\approx111{,}2$ cũng đúng. Không có lỗi tính.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 4 cho thấy Sarsa bán gradient với $\varepsilon=\tfrac12$ dừng ở $\hat q(\mathrm M,\mathrm{ch})=743/729$. Đó là giá trị của chính sách thăm dò, chứ không phải của chính sách tham lam mà tác tử sẽ dùng. Mạch này thay mục tiêu Sarsa bằng mục tiêu cực đại để học giá trị tham lam từ dữ liệu thăm dò. Sau đó mạch hỏi thuật toán mới có hội tụ không. Câu trả lời là không có bảo đảm chung. Một mảnh hai trạng thái cho thấy TD(0) khác chính sách có thể phân kỳ. Từ đó mạch rút ra ba yếu tố gây bất ổn và so các thuật toán theo ba yếu tố này.

Chỗ phải đoán:
- Vì sao "giá trị của chính sách thăm dò" là một giới hạn. Trang không nói giá trị đó thấp hơn giá trị của chính sách tham lam, cũng không nói mình muốn con số nào thay cho nó: **không rút ra được từ trang chiếu (L07-5-01)**.
- Ý "mỗi cách tránh bộ ba có giới hạn riêng" ở dòng khóa không có trang nào dạy: **không rút ra được từ trang chiếu (L07-5-00, L07-5-08)**.

### 2. Các phương pháp

**Q-learning bán gradient (L07-5-01 → L07-5-04)**
- *Ý tưởng:* như Sarsa bán gradient, nhưng mục tiêu lấy giá trị của hành động tốt nhất (theo $\hat q$ hiện tại) ở trạng thái kế, thay cho hành động kế đã chọn.
- *Các bước bằng lời:*
  1. Quan sát trạng thái đầu.
  2. Chọn hành động ε-tham lam theo tham số hiện tại, thực hiện nó, nhận phần thưởng và trạng thái kế.
  3. Tính mục tiêu: nếu trạng thái kế là kết thúc thì mục tiêu chỉ là phần thưởng. Ngược lại, mục tiêu là phần thưởng cộng chiết khấu nhân giá trị lớn nhất trong các hành động ở trạng thái kế.
  4. Sửa tham số theo đặc trưng của cặp vừa đi, một lượng tỉ lệ với mục tiêu trừ ước lượng. Chỉ khối của hành động vừa làm thay đổi.
  5. Quay lại bước 2. Hành động kế được chọn sau khi đã sửa tham số.
- *Vì sao giải được vấn đề:* mục tiêu không phụ thuộc hành động thăm dò kế tiếp, nên nhắm giá trị của chính sách tham lam. L07-5-04 cho $w_{\mathrm{ch}}=7/5>743/729$.
- *Khác Sarsa ở đâu:* không cần hành động kế; thứ tự là "mục tiêu → cập nhật → chọn kế" (hình L07-5-02); dữ liệu sinh từ hành vi $b$ khác chính sách đích.
- *Chỗ không kể lại được:*
  - $5/8$ và $7/8$ trong "hàng đầu của $\mathbf Aw=\mathbf c$" đến từ đâu: $\mathbf A,\mathbf c$ của Q-learning, phân bố ghé dưới $b$, xác suất chọn chậm $3/4$. **Không rút ra được từ trang chiếu (L07-5-04).**
  - Ý nghĩa của hàng thứ hai (hành vi chọn đều). Trang không nói rằng chính Sarsa với hành vi này không nhất quán (L07-4-09), nên điểm cải tiến bị mất. Trang cũng không nói "chọn đều" ứng với $\varepsilon_k=1$ trong listing (L07-5-04).
  - Ô tô vàng trong bảng L07-5-03 nghĩa là gì: không có chú thích (L07-5-03).

**Phản ví dụ: TD(0) khác chính sách trên mảnh hai trạng thái (L07-5-05, L07-5-06)**
- *Ý tưởng:* chỉ cập nhật chuyển $s_1\to s_2$. Mục tiêu $\gamma\cdot2w$ lớn hơn dự đoán $w$ khi $2\gamma>1$, nên mỗi lần kéo $w$ về mục tiêu lại đẩy mục tiêu đi xa hơn.
- *Các bước bằng lời:* mỗi lần ghé $s_1$, sai số là "mục tiêu ở $s_2$ trừ dự đoán ở $s_1$". Tham số được cộng một phần sai số đó, tức là nhân với $1+\alpha(2\gamma-1)$. Chuyển ra khỏi $s_2$ do hành vi đi nhưng chính sách đích không chọn, nên không bao giờ được cập nhật. Vì vậy sai số ở $s_2$ không được sửa.
- *Vì sao trả lời được câu hỏi của mạch:* phản ví dụ cho thấy thiếu bảo đảm hội tụ là thật, kể cả khi đã bỏ phần cực đại.
- *Khác bản theo chính sách:* nếu cũng cập nhật chuyển $s_2\to$ kết thúc, phần kéo về ($-4\alpha w$) thắng phần đẩy ra.
- *Chỗ không kể lại được:*
  - Chính sách đích làm gì ở $s_2$, và vì sao gọi là "mảnh". Tên "mảnh hai trạng thái" xuất hiện lần đầu ở L07-5-08 mà không có giải thích. **Không rút ra được từ trang chiếu (L07-5-05).**
  - Giá trị $w_0=1$ đứng sau "$(1;2)\to(9/8;9/4)$" (L07-5-05).
  - Giả thiết "hai chuyển được cập nhật với tần suất bằng nhau" đứng sau dòng $(1)+(2)$. Giả thiết này chỉ xuất hiện ở bài tập L07-5-10 (L07-5-06).

**Bộ ba bất ổn (L07-5-07, L07-5-08)** là khái niệm, không phải thuật toán. Câu định nghĩa "ba yếu tố cùng có mặt" không nêu ba yếu tố nào; phải đọc nhãn hình Venn mới biết (L07-5-07).

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (L07-5-01) | phần thưởng vừa nhận cộng chiết khấu nhân giá trị ước lượng của hành động tốt nhất ở trạng thái kế; đó là cái đích để kéo ước lượng của cặp vừa đi | — |
| $w\leftarrow w+\alpha\delta_t x(S_t,A_t)$ (L07-5-01) | sửa tham số theo hướng đặc trưng của cặp vừa đi, tỉ lệ với sai số | $\delta_t$ không được nhắc lại trên trang (đã định nghĩa ở L07-4-05) |
| $Y_2=2+\tfrac12\max(5/4;1)$, $\delta_2=21/8-1/2$ (L07-5-01) | hình cho biết $5/4=2\cdot5/8$ (chậm ở Nóng), $1=2\cdot\tfrac12$ (nhanh ở Nóng) | số $1/2$ trong $\delta_2$ là $\hat q(\mathrm M,\mathrm{nh})=w_{\mathrm{nh}}$, không ghi nhãn |
| $\tfrac58 w_{\mathrm{ch}}=\tfrac78$ (L07-5-04) | phương trình cân bằng của hệ số chậm | **không rút ra được từ trang chiếu**: không biết $5/8$ và $7/8$ đo gì |
| $w_n=(1+\alpha(2\gamma-1))^n w_0$ (L07-5-05) | mỗi lần cập nhật nhân $w$ với một hệ số. Trong $2\gamma-1$, số $2\gamma$ là mức mục tiêu đổi theo $w$, số $1$ là mức dự đoán đổi theo $w$. Hệ số lớn hơn 1 khi $\gamma>\tfrac12$ | — (có dòng thay số $\alpha=\tfrac14,\gamma=\tfrac34\Rightarrow9/8$) |
| $(2)\ \Delta w=\alpha(0-2w)\cdot2$; $(1)+(2)$ (L07-5-06) | ở $s_2$, mục tiêu là 0 (kết thúc), dự đoán là $2w$, nhân với đặc trưng 2 | "$4>2\gamma-1$" không có lời. Sinh viên phải tự hiểu "phần kéo về luôn lớn hơn phần đẩy ra vì $\gamma<1$" |
| $\mathbf A=\sum\tfrac12x(s)[x(s)-\gamma x(s')]$, $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (L07-5-10) | ma trận $\mathbf A$ của TD (mạch 3) viết theo từng chuyển. Nếu $\mathbf A$ dương thì kỳ vọng kéo $w$ về 0 | số $\tfrac12$ là tỉ lệ cập nhật của mỗi chuyển; chỉ hiểu được qua chữ "tần suất như" |

---

## Kiểm trình tự (NT-RL-14) cho cả bài, theo mười bước và hai bài toán

| Bước | Dự đoán | Điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | đủ |
| 2. Ví dụ | L07-1-07 (xe đua, $x=(1;2)$, hai lượt) | L07-4-02 (đặc trưng cặp trên xe đua) | một ví dụ chung, đúng TB25 |
| 3. Ứng dụng có nguồn | L07-1-09 | L07-1-09, L07-4-03 | đủ; Flappy Bird ở L07-5-08 không ghi nguồn |
| 4. Tính chất | L07-2-01 → 2-07 | L07-4-04 | đủ |
| 5. Ý tưởng + một cập nhật tính tay | L07-2-08 | L07-4-05 | đủ |
| 6. Thuật toán (listing) | L07-2-09 | L07-4-06 | đủ |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 | đủ |
| 8. Cài đặt | L07-2-11 | L07-4-08 | đủ |
| 9. Đánh giá | L07-2-12 → 2-14 | L07-4-09 | đủ |
| 10. Cải tiến (vòng rút gọn) | TD(0): L07-3-01 → 3-11 | **Q-learning: L07-5-01 → 5-08** | xem dưới |
| Bài tập | L07-2-16, L07-3-12 | L07-4-11, L07-5-10/11 | L07-5-10/11 kiêm bài tổng hợp, xem dưới |

**Vòng rút gọn của mạch 5:**
- Giới hạn của Sarsa bằng một con số ($743/729$), ý tưởng và một cập nhật tính tay: L07-5-01 ✓
- Listing có dòng đổi được tô: L07-5-02 ✓
- Chạy tay: L07-5-03 ✓
- Đánh giá (điểm dừng, "không có bảo đảm hội tụ chung", chi phí $O(dm)$ ở L07-5-02): L07-5-04 ✓
- Phản ví dụ phân kỳ: L07-5-05, 5-06 ✓
- Bộ ba bất ổn: L07-5-07, 5-08 ✓
- Câu hỏi: L07-5-09 ✓
- Bài tập và lời giải: L07-5-10, 5-11 ✓

**Chỗ lệch** (tính vào "Mạch dẫn dắt"):
1. **Khung khái niệm của bộ ba bất ổn bị đảo và thiếu.** Khung yêu cầu định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế. Trên trang thứ tự là:
   - ví dụ (L07-5-05, 5-06) đứng trước định nghĩa (L07-5-07);
   - phi ví dụ (L07-5-08): hàng Monte Carlo gradient thiếu **hai** yếu tố, vi phạm "đúng một thuộc tính". Không có phi ví dụ nào chỉ thiếu bootstrap;
   - tính chất "đủ ba yếu tố không buộc phân kỳ" chỉ xuất hiện trong lời giải câu hỏi L07-5-09;
   - liên hệ thực tế (Flappy Bird) đứng trước tính chất.
2. **Dòng khóa hứa nhưng không giao:** "mỗi cách tránh bộ ba có giới hạn riêng" (L07-5-00) không có trang nào nêu.
3. **Thuật toán chính của mạch vắng khỏi bảng so sánh.** Q-learning bán gradient không có hàng trong L07-5-08, nên câu "Q-learning đủ bộ ba" chỉ được suy ra qua câu hỏi.
4. **"Bài tập tổng hợp" không tổng hợp.** L07-5-10 chỉ lặp lại mệnh đề L07-5-05 với số khác. Câu (c) trùng dòng $(1)+(2)$ của L07-5-06. Bài không chạm tới Monte Carlo, Sarsa hay xe đua. Tiêu đề cũng không báo đây là bài tổng hợp.
5. **Chuyển L07-5-04 → L07-5-05:** đổi cùng lúc từ điều khiển sang dự đoán và từ xe đua sang mảnh hai trạng thái. Lý do chỉ có nửa câu ("Ngay cả khi chính sách đích cố định…").

## Kiểm các yêu cầu chung

- **Trường hợp riêng:** L07-5-02 có câu "Với đặc trưng chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng" ✓.
- **Giả thiết đúng như ghi chú:** "không có bảo đảm hội tụ chung" (L07-5-04) ✓. Hàng "TD(0) bán gradient, π cố định … về $w_{\mathrm{TD}}$" (L07-5-08) khớp điều kiện theo chính sách ✓.
- **Câu không đủ nghĩa:**
  - L07-5-07: "Bộ ba bất ổn: ba yếu tố cùng có mặt trong một thuật toán" không nêu ba yếu tố nào.
  - L07-5-01: "Nếu dừng với ε=½" chưa nói ai dừng, dừng ở đâu.
  - L07-5-06: "$4>2\gamma-1$" không có lời đi kèm.
  - L07-5-09: "điểm dừng chưa chắc ổn định" dùng chữ "ổn định" chưa định nghĩa.
- **Tên chưa giải thích ở lần dùng đầu:**
  - "mảnh hai trạng thái" (L07-5-08);
  - "độ phủ" (L07-5-08);
  - "thử sơ bộ" và $\lVert w\rVert$ (L07-5-08);
  - $\mathbf A,\mathbf c$ của Q-learning (L07-5-04).
- **"Khác chính sách:" ở L07-5-07** là khái niệm của Bài 06, nên dùng nhãn "Nhắc lại:" thay cho một dòng tựa định nghĩa thứ hai.
- **Mật độ chữ:** L07-5-06 (trang "Ý tưởng chứng minh" có hình, trần 40) đếm được khoảng 42–44 âm tiết, tính cả nhãn "nếu học theo chính sách". Trang này sát hoặc vượt trần.
- **Trần số trang:** cả bài hiện có 10 + 17 + 13 + 12 + 12 + 8 = **72 trang**, đúng trần. Mọi đề xuất dưới đây sửa trong trang hiện có, không thêm trang.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|
| L07-5-04 | Liên kết ví dụ–toán; Hiểu trực quan | $5/8$, $7/8$ không có đường tính; $\mathbf A,\mathbf c$ của Q-learning chưa nêu | thay "Hàng đầu của $\mathbf Aw=\mathbf c$" bằng một công thức hiển thị: $\mathbf A_{11}=\tfrac56\cdot\tfrac34\cdot1\cdot\tfrac12+\tfrac16\cdot\tfrac34\cdot2\cdot\tfrac54=\tfrac58$. Thêm một dòng chữ: "dưới $b$ ($\varepsilon=\tfrac12$, chậm $\tfrac34$), $\mu_b=(\tfrac56;\tfrac16)$; mục tiêu dùng chậm ở trạng thái kế" |
| L07-5-04 | Ý đồ; Mạch dẫn dắt | không nói $7/5>743/729$ nghĩa là gì; không đối chiếu hàng "chọn đều" với kết quả không nhất quán của Sarsa | thêm câu "Q-learning nhắm giá trị của $\pi_{\mathrm{ch}}$, nên lớn hơn giá trị thăm dò của Sarsa". Trong hình, cạnh hàng 2 ghi nhãn "Sarsa: không nhất quán; mục tiêu cực đại không dùng hành động kế của $b$" |
| L07-5-01 | Ý đồ | $743/729$ không được nối với điểm dừng $(1{,}019;\,-0{,}885)$ của Sarsa; không nói vì sao con số đó là giới hạn | sửa thành: "Sarsa với $\varepsilon=\tfrac12$ dừng ở $\hat q(\mathrm M,\mathrm{ch})=743/729\approx1{,}019$: giá trị của chính sách thăm dò, không phải của chính sách tham lam sẽ dùng khi khai thác" |
| L07-5-07, 5-08 | Mạch dẫn dắt (khung khái niệm) | định nghĩa không tự đủ nghĩa; phi ví dụ thiếu hai yếu tố; tính chất chỉ có trong lời giải | xem đề xuất 2 dưới đây |
| L07-5-00, 5-08 | Ý đồ; Mạch dẫn dắt | dòng khóa "mỗi cách tránh bộ ba có giới hạn riêng" không được giao | thêm cột "Giá phải trả" vào L07-5-08 (bảng nhiều nhất 4 hàng), hoặc sửa dòng khóa cho khớp nội dung |
| L07-5-08 | Mạch dẫn dắt | thiếu hàng Q-learning bán gradient (xe đua) | thay hàng Monte Carlo (thiếu hai yếu tố) bằng hàng "Q-learning bán gradient, xe đua: có/có/có, điểm dừng nhất quán, không bảo đảm" |
| L07-5-05 | Hiểu trực quan; yêu cầu chung (tên) | "mảnh" chưa được gọi tên và giải thích; không nói đích làm gì ở $s_2$; $w_0=1$ ẩn | đổi câu mở thành: "Mảnh hai trạng thái: một phần của MDP lớn hơn, dùng đặc trưng mức nóng của Mát và Nóng ($x=1$, $x=2$); chính sách đích không đi chuyển ra khỏi $s_2$". Ghi "$w_0=1$" trong ô vàng |
| L07-5-04 → 5-05 | Mạch dẫn dắt | chuyển từ điều khiển sang dự đoán thiếu lý do | câu mở L07-5-05: "Để tách nguyên nhân thiếu bảo đảm, bỏ phần cực đại: dự đoán với chính sách đích cố định." |
| L07-5-06 | Cân bằng trực giác–chứng minh; mật độ | "$4>2\gamma-1$" không lời; giả thiết tần suất bằng nhau ẩn; khoảng 42–44 âm tiết | thay bằng "kéo về ($4$) luôn lớn hơn đẩy ra ($2\gamma-1<1$)". Ghi "mỗi chuyển một lần" cạnh dòng $(1)+(2)$. Bỏ dòng "$\varnothing$: trạng thái kết thúc" (hình đã có ô "kết thúc") để về dưới 40 |
| L07-5-03 | Trực quan hóa; Liên kết ví dụ–toán | ô tô vàng không có chú thích; $\delta=-193/16$ ở hàng 4 không có đường tính | thêm chú thích "ô tô: khác cột Sarsa". Ghi nhỏ dưới $\delta$ hàng 4: "$-10-2\cdot\tfrac{33}{32}$" |
| L07-5-01 | Liên kết ví dụ–toán | số $1/2$ trong $\delta_2$ không ghi nhãn; $\delta_t$ chưa nhắc lại | ghi $\delta_2=\tfrac{21}8-\underbrace{\tfrac12}_{\hat q(\mathrm M,\mathrm{nh})}$; thêm "Nhắc lại: $\delta_t=Y_t-\hat q(S_t,A_t,w)$" |
| L07-5-09 | Mạch dẫn dắt | hỏi "được bảo đảm gì" nhưng đáp án b chỉ là một sự kiện đã tính, không phải bảo đảm; dùng chữ "ổn định" chưa định nghĩa | xem đề xuất 6 dưới đây |
| L07-5-10/11 | Mạch dẫn dắt | bài tổng hợp hẹp và trùng L07-5-06 | xem đề xuất 5 dưới đây |
| L07-5-02 | Từ lý thuyết đến thuật toán | listing không nói hành vi $b$ ở L07-5-04 ứng với $\varepsilon_k$ nào; thiếu "Đầu vào:"; chữ ký CHỌN-ε-THAM-LAM khác với mạch 4 | thêm "Đầu vào: như SARSA-BÁN-GRADIENT; $\varepsilon_k=1$ là hành vi chọn đều"; thống nhất chữ ký hàm con với L07-4-06 |

---

## Đề xuất trình bày (theo trang, không thêm trang)

**1. L07-5-01: làm rõ giới hạn và "vì sao cực đại".**
- Dòng mở đổi như bảng trên.
- Trong hình nhánh, thêm nhãn dưới nhánh nét đứt: "Sarsa: hành động kế trong dữ liệu (nhanh, do thăm dò)". Thêm nhãn trên nhánh nét liền: "Q-learning: tốt nhất theo $\hat q$ hiện tại".
- Như vậy sinh viên thấy hai mục tiêu $21/8$ và $5/2$ khác nhau chỉ vì một lần thăm dò.

**2. L07-5-07 và L07-5-08: dựng lại đúng khung khái niệm.**
- **L07-5-07:**
  - Định nghĩa đủ nghĩa: "Định nghĩa. Bộ ba bất ổn (deadly triad): xấp xỉ hàm với tham số dùng chung, bootstrap và học khác chính sách cùng có mặt trong một thuật toán."
  - "Ví dụ.": mảnh hai trạng thái có đủ ba yếu tố. Hình Venn giữ nguyên; ba nhãn đã chỉ đúng chỗ trong mảnh.
  - "Nhắc lại: học khác chính sách cập nhật theo dữ liệu của hành vi $b$, không theo phân bố của chính sách đích."
- **L07-5-08:** chuyển tiêu đề phần đầu thành hình ba ô **"bỏ đúng một yếu tố"** trên chính mảnh hai trạng thái, với $\alpha=\tfrac14$, $\gamma=\tfrac34$, $w_0=1$:
  - Ô 1, *bỏ dùng chung tham số* (bảng tra $w_1,w_2$): $w_1$ kéo về $\gamma w_2$, $w_2$ đứng yên. Kết quả: bị chặn.
  - Ô 2, *bỏ bootstrap* (mục tiêu là lợi tức, bằng 0 vì mọi thưởng bằng 0): $w\leftarrow\tfrac34w$. Kết quả: về 0.
  - Ô 3, *bỏ khác chính sách* (cập nhật cả $s_2\to$ kết thúc): hệ số kỳ vọng $\tfrac9{16}$. Kết quả: về 0.

  Mỗi ô vi phạm đúng một thuộc tính, nên ba ô này là ba phi ví dụ đúng nghĩa.
- **Bảng dưới hình** giữ 4 hàng, theo thứ tự: Q-learning bán gradient (xe đua) | Q-learning dạng bảng | TD(0) bán gradient, π cố định | Monte Carlo gradient, π cố định. Thêm cột **"Giá phải trả"**:
  - Q-learning bán gradient: không có bảo đảm;
  - Q-learning dạng bảng: không khái quát sang trạng thái chưa gặp;
  - TD(0) theo chính sách: chỉ học giá trị của chính sách đang chạy, tức giá trị thăm dò $743/729$;
  - Monte Carlo gradient: chờ hết lượt, phương sai lớn.

  Hàng phân kỳ của mảnh đã có ở L07-5-05, nên không cần lặp lại.
- **Dòng tính chất:** "Tính chất: đủ ba yếu tố chỉ là điều kiện *có thể* phân kỳ. Q-learning trên xe đua đủ ba yếu tố mà vẫn có điểm dừng nhất quán." Dòng này cũng giao ý thứ ba của dòng khóa.
- **Liên hệ thực tế** để cuối trang: "Flappy Bird (bài thực hành, cùng đặc trưng và bước học): $\lVert w\rVert$ lớn nhất 1 895,1 với Q-learning, 15,1 với Sarsa." Kèm hai thanh ngang trên trục logarit, nhãn "Q-learning" và "Sarsa".
- Trang có tiêu đề "So sánh …", được trần 80 âm tiết, nên chứa được nội dung trên.

**3. L07-5-05: biến ô vàng thành hình quá trình.**
- Thay ô "$(1;2)\to(9/8;9/4)$" bằng biểu đồ bậc thang $w_n$ theo $n=0,\dots,4$.
- Hai dãy:
  - khác chính sách, hệ số $9/8$: $1;\ 1{,}13;\ 1{,}27;\ 1{,}42;\ 1{,}60$, nét đỏ đi lên;
  - theo chính sách, hệ số $9/16$: $1;\ 0{,}56;\ 0{,}32;\ 0{,}18;\ 0{,}10$, nét xanh đi xuống.
- Chú thích: "$w_0=1$, $\alpha=\tfrac14$, $\gamma=\tfrac34$".
- Hình này cho thấy ngay con số $9/8$ trong dòng thay số có nghĩa gì. Nó cũng chuẩn bị cho câu (c) của bài tập.

**4. L07-5-06: một câu trực giác có số.**
- Thay "Khi $|w|$ tăng, mục tiêu chạy xa hơn" bằng: "Mục tiêu $\gamma\cdot2w$ bằng $2\gamma>1$ lần dự đoán $w$: kéo $w$ về mục tiêu lại đẩy mục tiêu đi xa hơn."
- Trên hai trục $w$ của hình, ghi độ dài mũi tên: "đẩy ra $\alpha(2\gamma-1)w$" và "kéo về $4\alpha w$".

**5. L07-5-10 và 5-11: bài tập tổng hợp thật sự.**
- Đổi tiêu đề thành "Bài tập tổng hợp: bộ ba bất ổn trên mảnh hai trạng thái". Giữ 4 câu:
  - (a) Với $\gamma=\tfrac9{10}$, tìm hệ số nhân (giữ nguyên).
  - (b) Thêm chuyển $s_2\to$ kết thúc: tính $\mathbf A$ và hệ số. Câu này dùng $\mathbf A$ của mạch 3.
  - (c) Thay mục tiêu TD bằng lợi tức (Monte Carlo gradient, mạch 2): tính hệ số.
  - (d) Xếp (a), (b), (c) và Q-learning bán gradient trên xe đua vào ba yếu tố, nêu bảo đảm của từng trường hợp.
- Bỏ câu "sau bao nhiêu cập nhật thì $w>100$" vì chỉ là tính lũy thừa.
- Lời giải ở L07-5-11 giữ dạng bảng hiện dần.

**6. L07-5-09: sửa câu hỏi cho đúng nghĩa "bảo đảm".**
- Câu hỏi: "Q-learning bán gradient trên xe đua, hành vi $\varepsilon=\tfrac12$: điều nào đúng?"
- Phương án:
  - a. $w_k$ chắc chắn tới $(7/5;-19/36)$.
  - b. Có điểm dừng nhất quán, nhưng không có định lý bảo đảm tới đó.
  - c. Đủ bộ ba yếu tố nên chắc chắn phân kỳ.
- Lời giải: "b. a sai: có điểm dừng chưa kéo theo hội tụ tới nó. c sai: bộ ba chỉ là điều kiện có thể phân kỳ."

**7. L07-5-02: nối listing với L07-5-04.**
- Dưới listing thêm: "Hành vi $b$ là CHỌN-ε-THAM-LAM; $\varepsilon_k=1$ cho hành vi chọn đều."
- Trong hình hai chuỗi khối, thêm nhãn dưới khối "chọn kế" của Q-learning: "dùng $w$ vừa sửa".

---

## Câu hỏi cho tác giả

1. **Trần 72 trang:** cả bài đang đúng 72 trang. Muốn có chỗ cho phần "phi ví dụ" (ba ô) mà không làm L07-5-08 quá dày, có thể phải gộp L07-5-10 với L07-5-11 thành một trang có lời giải hiện dần. Việc đó trái với dạng "trang Bài tập: … không có lời giải trên mặt trang". Tác giả có cho phép gộp ở bài tổng hợp của mạch cuối không? (Điểm này không tính vào điểm.)
2. **Hai loại bài tập ở mạch cuối:** luật đòi mỗi mạch thuật toán có một trang "Bài tập: …" không có lời giải, và bài tổng hợp có lời giải ở cuối mạch nội dung cuối. Mạch 5 hiện dùng một bài cho cả hai vai. Cách này có được chấp nhận, hay cần hai bài riêng (sẽ vượt trần trang)?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | mốc 8: thấy được việc của mạch (thay mục tiêu Sarsa bằng cực đại, rồi hỏi về hội tụ), nhưng phải tự suy ra vì sao "giá trị chính sách thăm dò $743/729$" là giới hạn (L07-5-01), và dòng khóa thứ tư không được giao (L07-5-00) |
| Hiểu trực quan thuật toán | 8 | mốc 8: kể được ý tưởng, các bước và lý do của Q-learning bán gradient và của phản ví dụ, nhưng điểm dừng $\tfrac58w_{\mathrm{ch}}=\tfrac78$ chỉ có công thức, không có đường tính (L07-5-04) |
| Mạch dẫn dắt | 7,5 | giữa mốc 7 và 8: vòng rút gọn đủ bước, nhưng khung khái niệm của bộ ba bị đảo, phi ví dụ thiếu hai yếu tố, bảng thiếu hàng Q-learning, bài tổng hợp hẹp, và chuyển L07-5-04 → 5-05 thiếu lý do |
| Trực quan hóa | 8,5 | giữa mốc 8 và 9: hình nhánh, hai chuỗi khối, vòng nhất quán và Venn đều mang ý chính; còn quá trình $w_n$ lớn dần (L07-5-05), so sánh Flappy Bird (L07-5-08) và chú thích ô tô (L07-5-03) chưa được vẽ hoặc ghi |
| Liên kết ví dụ–toán | 7,5 | giữa mốc 7 và 8: hầu hết số đều thay từ xe đua, nhưng $5/8$, $7/8$ (L07-5-04), $-193/16$ (L07-5-03) và $\tfrac12$ trong $\delta_2$ (L07-5-01) chưa có nghĩa trên trang |
| Cân bằng trực giác–chứng minh | 8 | mốc 8: mệnh đề phân kỳ có cả trực giác lẫn dòng chứng minh; điểm dừng của Q-learning và tính chất "không buộc phân kỳ" thiếu ý tưởng chứng minh hoặc bằng chứng trên trang |
| Từ lý thuyết đến thuật toán | 8,5 | giữa mốc 8 và 9: dòng mục tiêu cực đại và thứ tự chọn sau cập nhật đều gắn với ý tưởng đã nêu; riêng hành vi $b$ (và trường hợp $\varepsilon_k=1$) ở L07-5-04 chưa gắn với dòng 2.2 của listing |
