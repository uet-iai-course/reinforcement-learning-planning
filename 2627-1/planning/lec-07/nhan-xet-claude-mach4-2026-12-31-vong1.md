# Nhận xét của Claude CLI (thay Codex): mạch 4 "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 12 trang (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/4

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L07-4-00, L07-4-01, L07-4-02, L07-4-03, L07-4-04, L07-4-05, L07-4-06, L07-4-07, L07-4-08, L07-4-09, L07-4-10, L07-4-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 4 «Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính» (L07-4-00 → L07-4-11)

Tôi đã đọc 12 ảnh trang, `mach.md` và `cac-mach-khac.md`. Tôi tính lại mọi con số trên trang. Kết quả khớp:
- Lượt chạy tay ở L07-4-07 đúng từng hàng.
- Điểm cố định ở L07-4-09 đúng: với giả sử π_ch, phân bố cặp là (15, 5, 3, 1)/24, A = [[3/4, −1/8], [−15/128, 43/128]], c = (7/8; −5/12), cho w ≈ (1,019; −0,885), tức w_ch = 743/729. Với hành vi chọn đều, w = (67/245; −571/245).
- Câu hỏi ở L07-4-10 đúng: với giả sử π_nh, w = (−1283/3971; −12239/3971) ≈ (−0,323; −3,082).

Không có lỗi số học. Các góp ý dưới đây nói về chỗ sinh viên phải đoán.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Các mạch trước học $\hat v(s,w)$ cho một chính sách cố định. L07-4-01 chỉ ra rằng khi không biết mô hình, $\hat v$ không chọn được hành động, vì muốn so «chậm» với «nhanh» thì phải biết xác suất sang trạng thái kế. Vì vậy mạch này chuyển sang giá trị hành động tuyến tính $\hat q(s,a,w)$ trên đặc trưng của cặp. Mạch đi theo thứ tự: cách dựng đặc trưng cặp, rồi giới hạn mà đặc trưng đặt lên các chính sách tham lam (π₁ tối ưu nằm ngoài lớp này), rồi Sarsa bán gradient (ý tưởng, thuật toán, chạy tay), cuối cùng là điểm dừng «nhất quán» và bảo đảm hội tụ.

Chỗ còn thiếu: trang không nói rõ điểm dừng ở L07-4-09 là giá trị của chính sách *vẫn còn thăm dò* chứ không phải giá trị của π_ch. Đây lại là giới hạn mở sang mạch sau (L07-6-01 ghi «giá trị thăm dò từ Sarsa sang Q-learning»). Phần này **không rút ra được từ trang chiếu** (L07-4-09).

### 2. Các phương pháp

**Sarsa bán gradient** (L07-4-05 → L07-4-07)
- *Ý tưởng trong một câu:* giữ mục tiêu của Sarsa dạng bảng (thưởng cộng giá trị chiết khấu của cặp kế đã chọn), nhưng ghi vào vector tham số dùng chung thay vì vào một ô.
- *Làm gì, kể bằng lời:*
  1. Đặt tham số bằng 0.
  2. Đầu mỗi lượt: quan sát trạng thái đầu, chọn hành động theo kiểu ε-tham lam trên $\hat q$.
  3. Thực hiện hành động, nhận thưởng và trạng thái kế.
  4. Nếu trạng thái kế chưa kết thúc, chọn luôn hành động kế, *trước khi* cập nhật.
  5. Mục tiêu bằng thưởng cộng γ nhân giá trị của cặp kế. Nếu trạng thái kế là trạng thái kết thúc, mục tiêu chỉ là thưởng.
  6. Sai số bằng mục tiêu trừ giá trị của cặp hiện tại.
  7. Dịch tham số theo đặc trưng của cặp hiện tại, độ dài bằng bước học nhân sai số.
  8. Sang bước sau và thực hiện đúng hành động kế đã chọn.
- *Vì sao giải được vấn đề:* $\hat q$ cho phép so hai hành động trực tiếp mà không cần mô hình (L07-4-01). Tham số dùng chung làm «cả cột đổi», nên cặp chưa ghé cũng được cập nhật (L07-4-05, Nóng–nhanh đổi từ 0 thành 1).
- *Khác phương pháp trước:* so với TD(0) bán gradient, đặc trưng gắn với cặp, mục tiêu dùng cặp kế, và hành động do ε-tham lam theo $\hat q$ chọn chứ không theo π cố định. So với Sarsa dạng bảng, cập nhật ghi vào $w$ thay vì vào ô. Hai quan hệ này có trên trang (L07-4-05, L07-4-06).
- *Chỗ phải đoán:*
  - Trong lượt chạy tay, hành động kế nào là tham lam, hành động nào là thăm dò: **không rút ra được từ trang chiếu** (L07-4-07). Ví dụ, ở lượt 1, t = 2, $\hat q(\mathrm N,\mathrm{ch})=\tfrac54>\hat q(\mathrm N,\mathrm{nh})=1$ mà xe vẫn chọn nhanh. Trang không nói đây là hai lượt của Bài 05 được phát lại.
  - Giá trị $\hat q(S_t,A_t)$ bị trừ trong sai số không hiện trên trang. Chẳng hạn $\delta=-\tfrac{17}8$ ở hàng 5 cần $\hat q(\mathrm M,\mathrm{ch})=\tfrac58$, và $\delta=-1$ ở hàng 7 cần $\hat q(\mathrm N,\mathrm{nh})=-9$ (L07-4-07).
  - Khi các $\hat q$ bằng nhau (ở $w=0$) thì chọn thế nào: **không rút ra được từ trang chiếu** (L07-4-06, dòng «Nhắc lại» dừng ở «chọn đều với xác suất ε»).

**Kiểm điểm dừng nhất quán** (L07-4-09, L07-4-10)
- *Ý tưởng:* giả sử một chính sách tham lam, cố định hành vi ε-tham lam theo nó, tìm điểm cố định TD của chuỗi cặp, rồi xem tham lam theo điểm đó có trùng giả sử ban đầu không.
- *Kể bằng lời:* với giả sử π_ch, chọn chậm với xác suất 3/4, được điểm (1,019; −0,885). So hai hệ số thì vẫn là π_ch, nên nhất quán. Với hành vi chọn đều thì điểm dừng lại cho π_ch, nên không nhất quán.
- *Chỗ phải đoán:*
  - Định nghĩa «nhất quán» không có trên trang.
  - Hàng 2 của hình giả sử gì: chính sách π_deu, tức w_ch = w_nh? Ô đầu ghi «hành vi chọn đều», ô cuối ghi «cho π_ch», không đối xứng với hàng 1.
  - Các con số (1,019; −0,885) và (67/245; −571/245) tính từ đâu.
  - Vì sao «π đổi theo w thì có thể dao động».

  Cả bốn ý trên **không rút ra được từ trang chiếu** (L07-4-09).

### 3. Các công thức chính

- $\hat q(s,a,w)=w^\top x(s,a)$, $\nabla_w\hat q=x(s,a)$ (L07-4-01): giá trị của cặp là tổng có trọng số của đặc trưng cặp, và gradient chính là đặc trưng, nên cập nhật đi theo hướng đặc trưng. Kể được, nhưng $x(s,a)$ dùng trước khi được định nghĩa ở L07-4-02.
- $x(s,a)=e_a\otimes x(s)$ (L07-4-02): khối của hành động $a$ chứa đặc trưng trạng thái, khối khác bằng 0. Hình với w = (1; −1) cho thấy mỗi hành động có một hệ số riêng, dùng chung cho mọi trạng thái. Kể được đầy đủ.
- $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ (L07-4-04): vì mức nóng dương, dấu của hiệu chỉ phụ thuộc hiệu hai hệ số, nên thứ tự hai hành động giống nhau ở mọi trạng thái. Kể được đầy đủ.
- $Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w)$, $\delta_t=Y_t-\hat q(S_t,A_t,w)$, $w\leftarrow w+\alpha\delta_t x(S_t,A_t)$ (L07-4-05): thưởng tức thời cộng giá trị chiết khấu của cặp kế đã chọn làm mục tiêu (giữ cố định khi lấy gradient), sai số đo mục tiêu lệch dự đoán bao nhiêu, cập nhật chỉ chạm khối của hành động vừa làm. Kể được đầy đủ, có dòng thay số $Y_0=2$, $w=(0;\tfrac12)$.
- $\alpha\,x(s)^2$ (L07-4-08): «phần sai số được sửa». Trang không có dòng nào cho thấy $\hat q(s,a)$ đổi đúng $\alpha\delta\,x(s)^2$, và không nối «bằng 1 ở Nóng» với việc hàng cuối mỗi lượt ở L07-4-07 đưa $w_{\mathrm{nh}}$ về −5. Sinh viên chỉ kể được nếu nhớ L07-2-10 và L07-2-11.
- $\mathbb E_\mu[\delta_t x(S_t,A_t)]=\mathbf c-\mathbf Aw=0$ (L07-4-09): biết từ Mạch 3 rằng đây là chỗ cập nhật trung bình bằng 0. Nhưng có ba điều **không rút ra được từ trang chiếu** (L07-4-09): μ ở đây là phân bố trên *cặp* (μ của Mạch 2 là phân bố trên trạng thái), $\mathbf A,\mathbf c$ là ma trận 2×2 dựng thế nào, và không có dòng thay số nào.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán $v_\pi$ (Mạch 1–3) | Điều khiển $q$ (Mạch 1, 4, 5) | Nhận xét về phần này |
|---|---|---|---|
| 1. Bài toán | L07-1-06 | L07-1-06, L07-4-01 | Đạt. L07-4-01 dùng $x(s,a)$ trước khi định nghĩa |
| 2. Ví dụ | L07-1-07, L07-1-08 | L07-4-02 | Đạt. Trang này vừa là ví dụ vừa là định nghĩa đặc trưng cặp |
| 3. Ứng dụng có nguồn | L07-1-09 (có nguồn) | L07-4-03 | **Thiếu nguồn trên trang**; nội dung trùng L07-1-09 |
| 4. Tính chất | L07-2-01 → L07-2-07 | L07-4-04 | Đạt, và rất tốt: lớp chính sách tham lam, π₁ nằm ngoài |
| 5. Ý tưởng + một cập nhật tính tay | L07-2-08 | L07-4-05 | Đạt |
| 6. «Thuật toán.» có listing và hàm con | L07-2-09 | L07-4-06 | Đạt. Chỗ tô không có chú thích; dòng then chốt 2.3 không được tô |
| 7. Chạy tay hiện dần | L07-2-10 | L07-4-07 | Đạt về hình thức; thiếu $\hat q(S_t,A_t)$, thiếu dấu tham lam/thăm dò |
| 8. Cài đặt (không mã) | L07-2-11 | L07-4-08 | **Lẫn nội dung đánh giá** (độ chệch, phương sai); thiếu điểm cài đặt thật |
| 9. Đánh giá | L07-2-12 → L07-2-14 | L07-4-09 (+ chi phí, chệch–phương sai ở L07-4-08) | Có điểm dừng và điều kiện. **Thiếu câu giới hạn «giá trị thăm dò»** |
| 10. Cải tiến (vòng rút gọn) | Mạch 3: TD(0), từ L07-3-01 đến kết quả L07-3-06 → L07-3-11 | Mạch 5: Q-learning, phản ví dụ L07-5-05/06, bộ ba L07-5-07/08 | Giới hạn đo bằng số (743/729) xuất hiện lần đầu ở L07-5-01, không ở mạch này |
| Câu hỏi, bài tập | L07-2-15/16, L07-3-11/12 | L07-4-10, L07-4-11; bài tổng hợp có lời giải L07-5-11 | Đạt |

**Các chỗ lệch trình tự, tính là điểm trừ «Mạch dẫn dắt»:**
1. **L07-4-08 và L07-4-09:** bước 8 (cài đặt) chứa hai mục của bước 9 (độ chệch, phương sai), còn trang đánh giá thì không có chúng. Ranh giới «cài đặt → đánh giá» bị nhòe.
2. **L07-4-09 sang Mạch 5:** đánh giá của Sarsa không nêu giới hạn mở cải tiến (điểm dừng là giá trị của chính sách ε-tham lam). Lý do chuyển sang Q-learning chỉ xuất hiện ở đầu mạch sau.
3. **L07-4-01 sang L07-4-02:** bước 1 dùng khái niệm ($x(s,a)$, $\nabla\hat q$) mà bước 2 mới định nghĩa.
4. **L07-4-03:** bước 3 thiếu nguồn, và biểu đồ so Sarsa với Q-learning trước khi mạch này có lý do nào để so. Từ L07-4-03 sang L07-4-04 là một bước chuyển đột ngột, từ biểu đồ ứng dụng quay lại một công thức.

---

## Kiểm các yêu cầu chung của tác giả (trong phạm vi mạch này)

- **Trang tiêu đề (L07-4-00):** bốn cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Khung khái niệm:**
  - *Đặc trưng của cặp:* có định nghĩa (L07-4-02), ví dụ (bảng w = (1; −1)), phi ví dụ ((1; 2) chỉ vi phạm «khối khác bằng 0», tốt) và tính chất (L07-4-04). **Thiếu liên hệ thực tế:** L07-4-03 không nói hệ thống nào dùng đặc trưng cặp gì, dù L07-1-09 đã có «mã hóa ô xếp» cho DRAM.
  - *Điểm dừng nhất quán:* hàng 1 của hình ở L07-4-09 là ví dụ, hàng 2 là phi ví dụ, «chưa kéo theo hội tụ» là tính chất. **Thiếu định nghĩa và liên hệ thực tế.**
- **Trường hợp riêng:** L07-4-00 và L07-4-02 dùng đúng chữ «trường hợp riêng». L07-4-06 viết cụt: «Chỉ thị cặp: đổi một ô như Sarsa dạng bảng.» Quan hệ «chính sách cố định thì Sarsa là TD(0) trên chuỗi cặp» (L07-4-09) có, nhưng không nói μ là phân bố cặp.
- **Câu đủ nghĩa, không cụm cụt:**
  - L07-4-02: «Nóng, nhanh: (0;2); (1;2) sai vì…»
  - L07-4-06: «Chỉ thị cặp: đổi một ô như Sarsa dạng bảng.» và «Nhắc lại: CHỌN-ε-THAM-LAM chọn đều với xác suất ε.», câu thiếu vế «ngược lại chọn hành động có $\hat q$ lớn nhất».
  - L07-4-01: «Đầu ra: $w$ để tham lam theo $\hat q$ có giá trị cao.» Câu này đọc được hai cách: $\hat q$ cao hay chính sách cao?
- **Tên giải thích ở lần dùng đầu:**
  - «Flappy Bird», «số ống», «luật tay», «bộ điều khiển bộ nhớ» (L07-4-03);
  - π₁ tối ưu: cần «Nhắc lại: Bài 04» (L07-4-04);
  - $m$ (L07-4-08);
  - μ trên cặp và «nhất quán» (L07-4-09).
- **Mã nội bộ, huy hiệu số:** không có. Đạt.
- **Ranh giới với Bài 05–06:**
  - Sarsa chỉ được nhắc lại, không định nghĩa lại («Như Sarsa của Bài 06»). Đạt.
  - Giả thiết hội tụ cần viết chính xác hơn: «dữ liệu sinh từ chính chính sách ε-tham lam cố định, μ là phân bố cặp của nó». Ký hiệu «π cố định» ở L07-4-09 nhập nhằng giữa chính sách tham lam và chính sách ε-tham lam.
  - Không dùng cận (9.14) và không nói về Q-learning ở mạch này. Đạt.
- **Mật độ** (ước tính, nên chạy `deck_lint.py`):
  - L07-4-02 có 6 ký hiệu nội dòng, vượt trần 4, và khoảng 42 âm tiết, sát hoặc vượt trần 40.
  - L07-4-06 có khoảng 6 ký hiệu nội dòng ($K, L, \alpha_k, \varepsilon_k, w, \varepsilon$), vượt trần 4.
  - L07-4-09 có khoảng 44 âm tiết trong khi có hình (trần 40), và hơn một phần tử mới: μ cặp, «nhất quán», dao động.

---

## Góp ý theo trang

**L07-4-01 (bài toán).**
- Nhánh $\hat v$ trong hình vẽ «nhanh → ? → Nóng». Theo L07-1-07, «nhanh» từ Mát có thể sang Mát *hoặc* Nóng. Nên tách nhánh nhanh thành hai mũi tên đứt có dấu «?» tới Mát và Nóng, và ghi cạnh nhánh trên «cần xác suất ? để tính thưởng + γ·v̂(kế)», để sinh viên thấy chính xác cái gì bị thiếu.
- Viết lại đầu ra: «Đầu ra: $w$ sao cho chính sách tham lam theo $\hat q$ đạt giá trị cao.»
- Chuyển dòng công thức $\hat q=w^\top x(s,a)$, $\nabla\hat q=x(s,a)$ xuống L07-4-02, ngay sau định nghĩa đặc trưng cặp. Ở L07-4-01, đầu vào ghi «đặc trưng của cặp (trang sau)».

**L07-4-02 (đặc trưng cặp).** Hình tốt. Để vừa trần, đổi câu phi ví dụ thành: «Ô gạch đỏ không phải đặc trưng của cặp (Nóng, nhanh), vì khối chậm khác 0.» Hình đã có (1; 2) bị gạch, nên câu này bỏ được hai công thức nội dòng mà vẫn đủ nghĩa. Thay «khối của $a$ chứa $x(s)$» bằng «khối của hành động chứa đặc trưng trạng thái».

**L07-4-03 (ứng dụng).**
- Thêm nguồn ngay trên trang: «İpek và cộng sự (2008)» cho bộ điều khiển DRAM; «bài thực hành của học phần» cho Flappy Bird.
- Đổi cột thứ ba thành «Đặc trưng của cặp» (DRAM: mã hóa ô xếp, như L07-1-09; Flappy Bird: đặc trưng đã dùng ở bài thực hành). Như vậy trang trở thành bước «liên hệ thực tế» của khái niệm đặc trưng cặp.
- Giải thích trong chú thích biểu đồ: «Flappy Bird: chim bay qua các ống; trục ngang là số ống vượt qua trung bình trong 100 lượt kiểm tra.» Hiện chú thích «100 lượt kiểm tra», «một lần huấn luyện» nằm dưới trục như nhãn vạch. Nên đưa lên thành một dòng chú thích đủ câu, kèm cảnh báo «một lần huấn luyện, chưa đủ để kết luận».
- Rút tiêu đề cho vừa một dòng.

**L07-4-04 (tính chất).** Trang mạnh nhất của mạch. Nên thêm «Nhắc lại: π₁ (Bài 04) chọn nhanh ở Mát, chậm ở Nóng» để π₁ có bối cảnh. Có thể đổi câu cuối thành «Chính sách tối ưu π₁ nằm ngoài lớp này, nên Sarsa với đặc trưng này chỉ có thể dừng ở π_ch, π_nh hoặc π_deu.» Câu này đặt sẵn câu hỏi mà L07-4-09 sẽ trả lời.

**L07-4-05 (ý tưởng).** Tốt. Có thể thêm vào hình một nhãn ngắn nối với Mạch 3: chuyển đầu của TD(0) bán gradient (L07-3-02) cũng cho δ = 2 và tăng 1/2, nhưng ở đây chỉ khối nhanh nhận 1/2. Sinh viên sẽ thấy Sarsa là TD(0) «tách tham số theo hành động».

**L07-4-06 (thuật toán).**
- Thêm chú thích cho phần tô, ví dụ «Tô: chỗ khác TD0-BÁN-GRADIENT», và tô cả dòng 2.3 (chọn hành động kế *trước* cập nhật). Đây là thay đổi then chốt nhưng hiện chỉ có gạch chân, và gạch chân trông như lỗi hiển thị chỉ số dưới.
- Thêm $x$ vào chữ ký hàm cho nhất quán với TD0-BÁN-GRADIENT(π, x, …).
- Viết lại ô bên phải bằng chữ để giảm ký hiệu nội dòng:
  - «Đầu vào: số lượt, số bước tối đa, lịch bước học và lịch ε; Đầu ra: $w$.»
  - «Nhắc lại: CHỌN-ε-THAM-LAM chọn đều với xác suất ε, ngược lại chọn hành động có $\hat q$ lớn nhất, hòa thì chọn đều.»
  - «Với đặc trưng chỉ thị của cặp, mỗi cập nhật đổi đúng một ô: Sarsa dạng bảng là trường hợp riêng.»

**L07-4-07 (chạy tay).** Đây là chỗ cần sửa trước để sinh viên kể lại được cách thuật toán chạy.
- Ghi đủ phép trừ trong ô δ, giữ nguyên số cột, theo dạng «$Y_t-\hat q(S_t,A_t)$»:
  - hàng 1: 2 − 0
  - hàng 2: 5/4 − 2·0
  - hàng 3: 5/2 − 1/2
  - hàng 4: −10 − 2·1
  - hàng 5: −3/2 − 5/8
  - hàng 6: −3 − (−5)
  - hàng 7: −10 − 2·(−9/2)
- Tô màu thành phần $A_{t+1}$ trong bộ năm (xanh là tham lam, cam là thăm dò) và thêm một dòng chú thích: «Phát lại hai lượt của Bài 05; mỗi hành động có xác suất ít nhất ε/2 = 1/4.» Các giá trị: hàng 1 hòa (w = 0); hàng 2 tham lam (lúc chọn, w = (0; ½)); hàng 3 thăm dò (5/4 > 1); hàng 5: A₀ tham lam, A₁ thăm dò; hàng 6 thăm dò (3/16 > −10).
- Ô «w mới» hàng 2: ghi «$w_{\mathrm{ch}}$: 0 + ¼·(5/4)·2 = 5/8», hoặc chỉ ghi kết quả như các hàng khác.
- Ở lượt bấm 8, thay câu cuối bằng một lưới 2×2 các $\hat q$ (Mát/Nóng × chậm/nhanh) sau mỗi lượt, tô ô lớn hơn ở mỗi hàng:
  - sau lượt 1: 5/8, −5; 5/4, −10
  - sau lượt 2: 3/32, −5; 3/16, −10

  Hai lưới, cùng dạng hình ở L07-4-05, cho thấy tham lam là π_ch mà không cần chữ. Có thể bỏ cột «Lượt» bằng cách dùng hàng tiêu đề «Lượt 1» và «Lượt 2» để lấy chỗ.

**L07-4-08 (cài đặt).** Thay hai mục «Bootstrap… chệch» và «Phương sai…» (là nội dung đánh giá) bằng hai điểm cài đặt mà lượt chạy tay thực sự dùng:
- «Chọn hành động kế trước khi cập nhật, rồi thực hiện đúng hành động đó ở bước sau.»
- «Khi các $\hat q$ bằng nhau, như ở $w=0$, chọn đều.»

Giữ mục $O(dm)$ (thêm «$m$ là số hành động»). Viết mục cuối thành «Phần sai số được sửa ở mỗi trạng thái là $\alpha x(s)^2$; ở Nóng bằng 1, nên chuyển cuối mỗi lượt đưa $w_{\mathrm{nh}}$ về −5.» Câu này nối thẳng với hai hàng cuối của L07-4-07.

**L07-4-09 (hội tụ).** Giữ khung hai vòng, nhưng để hình tự mang số liệu:
- *Hàng 1:* ô 2 là lưới 2×2 «μ theo cặp» 15/24, 5/24; 3/24, 1/24. Ô 3 là lưới $\hat q$ tại điểm dừng 1,02, −0,88; 2,04, −1,77, tô cột chậm. Ô 4 ghi «tham lam: π_ch = giả sử».
- *Hàng 2:* ô 1 ghi «giả sử π_deu ($w_{\mathrm{ch}}=w_{\mathrm{nh}}$)». Ô 2 là lưới μ 3/8, 3/8; 1/8, 1/8. Ô 3 là lưới $\hat q$ 0,27, −2,33; 0,55, −4,66. Ô 4 ghi «tham lam: π_ch ≠ π_deu».
- *Công thức hiển thị thứ hai* (trang hiện có một), cùng kiểu L07-5-04: «π_ch, hàng đầu của $\mathbf Aw=\mathbf c$: $\tfrac34w_{\mathrm{ch}}-\tfrac18w_{\mathrm{nh}}=\tfrac78$». Sinh viên kiểm được: 0,764 + 0,111 = 0,875.
- *Chữ, gọn để về dưới 40 âm tiết:*
  - «Chính sách cố định: Sarsa là TD(0) trên chuỗi cặp.»
  - «Bảo đảm: hội tụ khi chính sách ε-tham lam cố định và dữ liệu sinh từ chính nó; khi tham lam đổi theo $w$, điểm nhất quán vẫn có thể dao động.»
  - Đưa câu giới hạn vào lời giải của L07-4-10 (xem dưới).

**L07-4-10 (câu hỏi).** Câu hỏi đúng và kiểm đúng một phân biệt. Nên nối dài lời giải: «b: −0,323 > −3,082, nên tham lam là π_ch. Trong ba giả sử, chỉ π_ch nhất quán. Điểm 1,019 là giá trị của cặp (Mát, chậm) khi vẫn thăm dò với ε = ½, chưa phải giá trị của π_ch.» Như vậy giới hạn «giá trị thăm dò» nằm trong mạch, và chỗ chuyển sang Mạch 5 có lý do.

**L07-4-11 (bài tập).** Đạt. Có thể thêm «Gợi ý: so mục tiêu của MC-GRADIENT với SARSA-BÁN-GRADIENT.» để câu (b) có điểm tựa. Lý do giá trị khởi tạo 0 khi mọi thưởng bằng −1 nên để cho lời giải.

**Ưu tiên sửa:** (1) L07-4-07: ghi đủ phép trừ trong δ, đánh dấu tham lam/thăm dò, thêm lưới $\hat q$. (2) L07-4-09: thêm lưới μ và $\hat q$, một hàng của $\mathbf Aw=\mathbf c$, nêu rõ giả thiết. (3) L07-4-10: thêm câu giới hạn «giá trị thăm dò». (4) L07-4-08: dùng điểm cài đặt thật. (5) L07-4-03: thêm nguồn và cột đặc trưng. (6) Sửa cụm cụt và mật độ ở L07-4-02 và L07-4-06.

---

## Câu hỏi cho tác giả

1. Deck đang đúng trần 72 trang (10 + 17 + 13 + 12 + 12 + 8). Cách rõ nhất để có ý tưởng chứng minh cho điểm dừng của Sarsa là thêm một trang đầy đủ: bảng μ theo cặp, $\mathbf A$ 2×2, $\mathbf c=(\tfrac78;-\tfrac5{12})$. Cách này phải bỏ một trang. Tác giả có chấp nhận gộp L07-4-03 vào L07-1-09 (vốn đã có DRAM và Flappy Bird kèm nguồn), coi đó là bước «ứng dụng» của bài toán điều khiển? Hay đưa phần dựng $\mathbf A$, $\mathbf c$ cho cặp vào mạch «Phụ lục» sau Tài liệu tham khảo?
2. Muốn minh họa «chính sách đổi theo $w$ thì có thể dao động» cần một lượt chạy mà tham lam lật qua lại. Trên xe đua với một tham số mỗi hành động, π_ch là điểm nhất quán duy nhất trong ba giả sử, nên không dựng được dao động mà không thêm ví dụ thứ hai (trái TB25). Tác giả có chấp nhận để ý này chỉ là một dòng kết quả có trích dẫn (Gordon 1996, 2001) không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | mốc 8: L07-4-01 cho thấy vì sao cần $\hat q$, nhưng điểm kết của mạch (điểm dừng là giá trị của chính sách còn thăm dò, mở sang cải tiến) không có trên trang, sinh viên phải mượn L07-5-01 hoặc L07-6-01 |
| Hiểu trực quan thuật toán | 8 | mốc 8: kể được các bước và lý do, nhưng bước then chốt «chọn hành động kế trước cập nhật» chỉ được gạch chân ở L07-4-06, còn L07-4-07 không cho biết hành động nào là thăm dò và thiếu $\hat q(S_t,A_t)$ |
| Mạch dẫn dắt | 7,5 | giữa mốc 7 và 8: thứ tự mười bước được giữ, nhưng có bốn chỗ lệch (cài đặt lẫn đánh giá ở L07-4-08, thiếu giới hạn mở Mạch 5 ở L07-4-09, $x(s,a)$ dùng trước khi định nghĩa ở L07-4-01, bước chuyển đột ngột L07-4-03 → L07-4-04) |
| Trực quan hóa | 8 | mốc 8: hình ở L07-4-01, -02, -04, -05 mang ý chính, nhưng lượt chạy tay L07-4-07 và trang cài đặt L07-4-08 chỉ có chữ và số, hình L07-4-09 phải đọc kèm chữ mới hiểu hàng 2 |
| Liên kết ví dụ–toán | 8 | mốc 8: công thức cập nhật và tính chất có dòng thay số từ xe đua, nhưng ở $\mathbb E_\mu[\delta x(S_t,A_t)]=\mathbf c-\mathbf Aw$ (L07-4-09), μ trên cặp, $\mathbf A$ và $\mathbf c$ chưa có nghĩa và không có dòng thay số |
| Cân bằng trực giác–chứng minh | 7,5 | giữa mốc 7 và 8: tính chất lớp tham lam có cả trực giác và dòng chứng minh, nhưng điểm dừng và «có thể dao động» ở L07-4-09 chỉ có kết quả, không có dòng tính hay trực giác |
| Từ lý thuyết đến thuật toán | 8 | mốc 8: mục tiêu Sarsa và gradient $x(s,a)$ gắn rõ với L07-4-01 và L07-4-05, nhưng việc chọn hành động kế trước cập nhật và quy tắc hòa của ε-tham lam không gắn với tính chất hay mục tiêu con nào trên trang |
