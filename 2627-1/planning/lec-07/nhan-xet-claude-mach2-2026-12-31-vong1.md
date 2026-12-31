# Nhận xét của Claude CLI (thay Codex): mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 17 trang (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Hàm giá trị tuyến tính và Monte Carlo gradient" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/2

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
Ảnh đính kèm là 17 trang của phần này, đúng thứ tự trình chiếu (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của L07-2-00 … L07-2-16, cộng những gì các mạch trước đã dạy.)*

### 1. Ý đồ của phần này

Mạch mở đầu đã cho thấy bảng tra không dùng được khi trạng thái nhiều (L07-1-05). Ở xe đua, với một tham số chung thì không $w$ nào cho Mát và Nóng hai dự đoán trái dấu (L07-1-07). Phần này định nghĩa hàm giá trị tuyến tính theo đặc trưng và chỉ ra rằng một cập nhật ở một trạng thái lan sang trạng thái khác. Vì không $w$ nào đúng ở mọi trạng thái, phần này chọn thước đo là sai số giá trị, cân theo tần suất ghé $\mu$, rồi tìm $w$ làm thước đo này nhỏ nhất. Sau đó phần này dựng Monte Carlo gradient, chạy tay trên hai lượt, chứng minh thuật toán tới đúng cực tiểu ấy và nêu giới hạn: lợi tức phải chờ hết lượt và có phương sai lớn.

Chỗ phải tự nối: trang không nói câu "không $w$ nào đúng ở cả hai trạng thái nên cần một thước đo cân giữa các trạng thái". Bước chuyển từ L07-2-03 sang L07-2-04 phải tự đoán: **không rút ra được từ trang chiếu (L07-2-03→L07-2-04)**.

### 2. Phương pháp và thuật toán

**Hàm tuyến tính và các trường hợp riêng (L07-2-01, L07-2-02)**
- Ý tưởng: mỗi trạng thái được mô tả bằng một vector đặc trưng cố định, và giá trị dự đoán là tổng có trọng số của các đặc trưng đó.
- Bảng tra là trường hợp đặc trưng chỉ thị (mỗi trạng thái có một hệ số riêng). Gộp trạng thái là trường hợp nhiều trạng thái dùng chung một hệ số. Cả hai đều là trường hợp riêng của hàm tuyến tính. Hình ba cột cho thấy rõ điều này.
- Phi ví dụ thứ nhất, "Mô tả đổi theo $w$ vi phạm điều kiện cố định", không cho biết "mô tả" là gì và không có ví dụ cụ thể: **không rút ra được từ trang chiếu (L07-2-01)**. Phi ví dụ $\max(0;wx)$ ở L07-2-02 thì rõ.

**Khái quát hóa (L07-2-03)**
- Sửa $w$ ở Mát thì dự đoán ở Nóng cũng đổi, theo tích vô hướng hai vector đặc trưng. Với đặc trưng mức nóng, Nóng tăng gấp đôi Mát và đi xa giá trị thật. Với đặc trưng chỉ thị, Nóng đứng yên.
- Con số $\tfrac7{16}$ lấy từ đâu thì trang này chưa cho. Phải tới L07-2-08 mới thấy đó là $\tfrac14\cdot\tfrac74$: **không rút ra được từ trang chiếu (L07-2-03)**. Trang cũng không có dòng thay số $\tfrac14\cdot\tfrac74\cdot1\cdot2=\tfrac78$. Mũi tên đứt cạnh các thanh không có chú thích, nên phải đoán rằng nó chỉ hướng tới giá trị thật.

**Monte Carlo gradient (L07-2-08 → L07-2-14)**
- Ý tưởng trong một câu: giá trị thật chưa biết, nên dùng lợi tức quan sát được làm mục tiêu và đẩy hệ số chung theo hướng làm sai số của mẫu đó nhỏ đi.
- Các bước:
  1. Khởi tạo hệ số bằng 0.
  2. Với mỗi lượt, sinh trọn lượt theo chính sách và bỏ lượt bị cắt.
  3. Đi ngược từ cuối lượt để tính lợi tức của từng bước.
  4. Đi xuôi từng bước: lấy lợi tức trừ dự đoán hiện tại để được sai số, rồi cộng vào hệ số một phần sai số nhân với đặc trưng của trạng thái vừa ghé.
- Vì sao giải được bài toán: trung bình lợi tức bằng giá trị thật, và cập nhật ở mọi lần ghé khiến mỗi trạng thái góp mặt theo đúng tỉ lệ $\mu$ (thanh tám ô ở L07-2-08). Vì vậy hướng trung bình chỉ về đáy của sai số giá trị.
  - Chỗ chưa rõ: trang không nói biểu thức $[G_t-\hat v]\,x(S_t)$ là gradient của cái gì, nên tên "gradient" không có lý do trên mặt trang. Câu "hướng trung bình của cập nhật chính là $-\tfrac12\nabla\overline{\mathrm{VE}}$" chỉ hiện ra ở L07-2-13 dưới dạng $8\cdot\tfrac74(w_{\mathrm{MC}}-w)$, và số 8 không được giải thích: **không rút ra được từ trang chiếu (L07-2-08, L07-2-13)**.
- Khác phương pháp trước (Monte Carlo dạng bảng): thuật toán sửa một hệ số dùng chung thay cho một ô. Với đặc trưng chỉ thị, nó trở lại thành Monte Carlo dạng bảng (L07-2-09).
- Lượt chạy tay (L07-2-10) khớp listing: mỗi hàng là một lời gọi CẬP-NHẬT-GRADIENT, cột $e$ đúng là biến $e$ của listing. Ở Nóng, $\alpha x^2=1$ nên bước cuối sửa hết sai số và $w=-5$ ở cuối cả hai lượt. Trang không nói vì sao phải duyệt xuôi, cũng không so $-5$ với đáy $\approx-0{,}81$ (L07-2-14 mới làm việc này).
- Cài đặt (L07-2-11): trang không cho biết vì sao "phần sai số sửa mỗi bước" bằng $\alpha\lVert x\rVert^2$, cũng không cho biết $\mathbb E_\mu\lVert x\rVert^2=\tfrac74$ lấy từ đâu (đó là $\Sigma_\mu$ ở L07-2-07): **không rút ra được từ trang chiếu (L07-2-11)**. Dòng "Đặc trưng ở trạng thái kết thúc bằng 0" không cho biết Monte Carlo cần điều này để làm gì.

### 3. Các công thức chính

| Trang | Công thức | Kể lại các thành phần |
|---|---|---|
| L07-2-01 | $\hat v=w^\top x(s)$ | $w_i$ là hệ số học được, $x_i(s)$ là đặc trưng cố định; dự đoán là tổng các tích. Gradient theo $w$ là chính $x(s)$. Đọc được. |
| L07-2-03 | $\hat v(s',w')-\hat v(s',w)=\alpha e\,x(s)^\top x(s')$ | $\alpha$ là bước học, $e$ là sai số tại $s$; tích $x(s)^\top x(s')$ đo hai trạng thái giống nhau tới đâu, và tích càng lớn thì cập nhật lan càng mạnh. Thiếu dòng chứng minh một dòng ($=(w'-w)^\top x(s')$) và dòng thay số. |
| L07-2-04 | $\eta=h+P_\pi^\top\eta$, $\mu=\eta/\sum\eta$ | $h$ là số lần trạng thái là điểm xuất phát, $P_\pi^\top\eta$ là số lần đi vào trạng thái từ bước trước; tổng hai phần là số bước trung bình ở mỗi trạng thái. Trang chỉ kiểm $\eta(\mathrm N)$ bằng chính hai số 6 và 2, không có phương trình cho $\eta(\mathrm M)$. **Không rút ra được từ trang chiếu (L07-2-04)** vì sao $\eta(\mathrm M)=6$. |
| L07-2-05 | $\overline{\mathrm{VE}}$ | $\mu(s)$ là tỉ lệ bước ở $s$; số hạng còn lại là bình phương độ lệch giữa giá trị thật và dự đoán. Thay số tại $w=0$ được $7{,}60$. Đọc được. Câu "Trực quan." chỉ nhắc lại định nghĩa. |
| L07-2-07 | $z_\mu-\Sigma_\mu w=0$ | $z_\mu$ là tổng có trọng số $\mu$ của "giá trị thật × đặc trưng", tức lực kéo về phía giá trị thật. $\Sigma_\mu w$ là phần dự đoán hiện tại đã giải thích được. Đáy là nơi hai phần cân nhau. Hình có mũi tên Mát $+\tfrac{18}{17}$, Nóng $-\tfrac{42}{17}$ nên đọc được. Mức đáy $6{,}46$ không có đường tính. |
| L07-2-08 | $w\leftarrow w+\alpha[G_t-\hat v]x(S_t)$ | (1) lợi tức là mục tiêu, (2) dự đoán, hiệu của hai cái là sai số; (3) đặc trưng quyết định hệ số nào được sửa. Đọc được, trừ chữ "gradient" (xem mục 2). |
| L07-2-11 | $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2$ | $\kappa$ là phần sai số được sửa ở trạng thái điển hình; mẫu số chuẩn hóa theo độ lớn đặc trưng. Ví dụ lại tính ngược, từ $\alpha$ ra $\kappa$. **Không rút ra được từ trang chiếu (L07-2-11)** vì sao "phần sửa" bằng $\alpha\lVert x\rVert^2$. |
| L07-2-12 | Robbins–Monro | Tổng bước học vô hạn để đi đủ xa; tổng bình phương hữu hạn để nhiễu tắt dần (L07-2-13 có nói). Đọc được. |
| L07-2-13 | $\Delta w_k=\alpha_k[8\cdot\tfrac74(w_{\mathrm{MC}}-w)+\xi_k]$ | (1) là hướng trung bình chỉ về đáy, (2) là nhiễu có kỳ vọng 0. $\tfrac74$ là $\Sigma_\mu$. **Số 8 không rút ra được từ trang chiếu (L07-2-13)**: đó là $6+2$ bước mỗi lượt, nhưng trang không nói. Trang cũng không có dạng tổng quát. |
| L07-2-14 | $\overline{\mathrm{VE}}(w_k)=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+(\cdot)^\top\Sigma_\mu(\cdot)$ | (1) là sai số không tránh được do đặc trưng ($6{,}46$), (2) là phần do ước lượng còn xa đáy ($30{,}77$ tại $w=-5$). Trang không nói vì sao tách được như vậy (gradient bằng 0 ở đáy). |
| L07-2-15 | $w=-\tfrac{144}{85}$ | Giống công thức đáy nhưng trọng số $(\tfrac12;\tfrac12)$ thay cho $\mu$. Đọc được nếu nhớ "lần ghé đầu" từ Bài 05; trang không nhắc lại thuật ngữ này. |

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán (mạch 2 → mạch 3) | Điều khiển (mạch 4 → mạch 5) |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 (xe đua, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt) ✓ | L07-4-02 (đặc trưng cặp trên xe đua) ✓ |
| 3. Ứng dụng có nguồn | L07-1-09 (Samuel 1959, Lunar Lander) ✓ | L07-1-09, L07-4-03 ✓ |
| 4. Tính chất | L07-2-01…07 ✓ | L07-4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần, ngay sau listing | L07-2-10 ✓ | L07-4-07 ✓ |
| 8. Cài đặt, không mã | L07-2-11 ✓ (một dòng lạc chỗ) | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-12, 13, 14 ✓ | L07-4-09 ✓ |
| 10. Cải tiến, rồi bài tập | Câu hỏi L07-2-15, bài tập L07-2-16; cải tiến TD(0) ở mạch 3 ✓ | Q-learning ở mạch 5, phản ví dụ L07-5-05/06, bộ ba L07-5-07; lời giải bài tập tổng hợp L07-5-11 ✓ |

Khung lớn của mạch 2 khớp NT-RL-14. Những chỗ lệch bên trong mạch 2, tính vào "Mạch dẫn dắt":

1. **L07-2-03 dùng $\tfrac7{16}$ trước khi cập nhật tính tay sinh ra nó (L07-2-08).** Kết quả của bước 5 bị dùng trước ở bước 4.
2. **L07-2-03 → L07-2-04 thiếu lý do chuyển.** Trang không nêu "vì không $w$ nào đúng ở mọi trạng thái nên cần một thước đo cân sai số giữa các trạng thái".
3. **L07-2-07 đặt tên $w_{\mathrm{MC}}$ khi Monte Carlo gradient chưa xuất hiện**, mà không có câu nào giải thích chỉ số "MC".
4. **L07-2-11 có dòng "Đặc trưng ở trạng thái kết thúc bằng 0".** Dòng này chỉ cần cho thuật toán bootstrap, nên lạc trình tự trong trang cài đặt của Monte Carlo.
5. **L07-2-14, trang bàn giao sang cải tiến.** Con số duy nhất là $30{,}77$ (phần ước lượng sau hai lượt). Con số này không chỉ ra cái mà TD sửa: chạy tay TD ở L07-3-05 cũng kết thúc ở $w=-5$ sau đúng hai lượt. Hai giới hạn thực sự mở đường cho TD, "chờ hết lượt" và "phương sai lớn", không có số nào trên trang.

*Ghi chú ngoài phạm vi chấm:* L07-3-01 nêu giới hạn của Monte Carlo bằng chữ ("chờ hết lượt 1"), không bằng một con số như yêu cầu. Nếu L07-2-14 có con số (xem đề xuất ở dưới), L07-3-01 có thể dẫn lại. Các giả thiết của TD, Sarsa và Q-learning ở mạch 3–5 (theo chính sách với $\mu$ của chính sách đang đánh giá; hướng TD không là gradient; cận $\tfrac1{1-\gamma}$ chỉ cho nhiệm vụ tiếp diễn; Q-learning không có bảo đảm chung) đều đúng như yêu cầu.

---

## Kiểm các yêu cầu chung (mạch 2)

- **Trang tiêu đề (L07-2-00):** có năm cụm, đúng trần. Nhưng đây là tên chủ đề ("mức lan của một cập nhật", "nghiệm cực tiểu của sai số giá trị"), chưa phải kiến thức nắm được sau mạch. Dòng khóa của mạch 3–5 đã viết thành mệnh đề, nên mạch 2 lệch phong cách.
- **Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế):**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Hàm tuyến tính | L07-2-01 | ✓ | L07-2-01 mơ hồ; L07-2-02 ✓ | ✓ | chỉ ở mạch 1, trang không dẫn lại |
| Chỉ thị, gộp | L07-2-02 (bằng hình) | ✓ | — | ✓ "trường hợp riêng" | thiếu: chia ô của Lunar Lander (L07-1-05) chính là đặc trưng chỉ thị |
| Khái quát hóa | L07-2-03 | ✓ | panel chỉ thị ✓ | mệnh đề ✓ | thiếu |
| $\mu$ | L07-2-04 | ✓ | L07-2-06 ✓ | $\eta=h+P^\top\eta$ ✓ | thiếu |
| $\overline{\mathrm{VE}}$ | L07-2-05 | ✓ | L07-2-06 ✓ | L07-2-07 ✓ | L07-2-14, câu khó hiểu |

- **"Trường hợp riêng":** L07-2-02 dùng đúng chữ cho cả bảng tra lẫn gộp trạng thái ✓. L07-2-09 viết "Đặc trưng chỉ thị cho lại Monte Carlo dạng bảng", không dùng chữ "trường hợp riêng" ✗.
- **Câu cụt, thiếu bối cảnh:**
  - "Mô tả đổi theo $w$ vi phạm điều kiện cố định." (L07-2-01)
  - "Sai ở trạng thái hay ghé lặp lại ở nhiều bước." (L07-2-04; "sai" là khẩu ngữ của "sai số")
  - "▷ bị cắt: bỏ" (L07-2-09)
  - "Đặc trưng ở trạng thái kết thúc bằng 0." (L07-2-11)
  - "Lunar Lander đo sai bằng lợi tức kiểm tra, nên chứa cả phương sai." (L07-2-14)
- **Tên ở lần dùng đầu:**
  - "bị cắt" (L07-2-09) đến L07-2-11 vẫn chưa được định nghĩa.
  - "lần ghé đầu" (L07-2-15) không có "Nhắc lại:".
  - $w_{\mathrm{MC}}$ (L07-2-07) có chỉ số mà chưa có lý do.
  - "hầu chắc chắn" (L07-2-12) không được giải thích.
- **Mã nội bộ, huy hiệu:** không có ✓.
- **Ranh giới với Bài 05–06:** chỉ nhắc lại, không định nghĩa lại ✓. Giả thiết của định lý Monte Carlo (L07-2-12) đúng ✓.
- **Mật độ:**
  - L07-2-01 và L07-2-04 mỗi trang có 5 ký hiệu nội dòng, vượt trần 4.
  - L07-2-04 đưa vào cùng lúc $\eta$, $h$, $\mu$.
  - Cả bài đang ở **đúng 72 trang** (10+17+13+12+12+8). Vì vậy mọi đề xuất dưới đây đều sửa tại chỗ. Muốn thêm trang thì gộp L07-2-05 với L07-2-06: giữ công thức định nghĩa và hiển thị so sánh $7{,}60$ / $13{,}20$, bỏ hiển thị $\overline{\mathrm{VE}}(0)$, vẫn trong trần hai công thức hiển thị.

---

## Đề xuất theo trang (ưu tiên những chỗ "không rút ra được")

**L07-2-13: giải thích số 8 và đưa ra dạng tổng quát.** Đây là chỗ then chốt cho "vì sao thuật toán đúng".
- Viết công thức hiển thị: $\Delta w_k=\alpha_k\bigl[\underbrace{\textstyle\sum_s\eta(s)}_{8=6+2}\,\Sigma_\mu\,(w_{\mathrm{MC}}-w)+\xi_k\bigr]$.
- Thêm một dòng lý do: "Kỳ vọng tổng cập nhật của một lượt bằng $\sum_s\eta(s)\,[v_\pi(s)-w^\top x(s)]\,x(s)$, vì lợi tức trung bình bằng giá trị thật."
- Thêm hình nhỏ giống L07-3-08 cho đồng bộ: trục $w$, điểm $w_{\mathrm{MC}}\approx-0{,}81$ ghi "hướng trung bình = 0". Tại $w=0$ mũi tên sang trái ghi $14\cdot(-0{,}81)\approx-11{,}3$; tại $w=-5$ mũi tên sang phải ghi $\approx+58{,}7$. Tiêu đề hình: "kéo về $w_{\mathrm{MC}}$ từ hai phía".

**L07-2-08: nói vì sao gọi là "gradient" và nối với L07-2-07.**
- Thay câu "Trực quan." bằng: "$[G_t-\hat v]\,x(S_t)=-\tfrac12\nabla_w\bigl(G_t-\hat v(S_t,w)\bigr)^2$: một bước giảm theo gradient của bình phương sai số trên một mẫu; lợi tức trung bình bằng giá trị thật."
- Hình thanh tám ô: dưới khối "cùng quy tắc", thêm một mũi tên tới ô "trung bình mỗi bước ở $w=0$: $\tfrac34\cdot\tfrac{24}{17}\cdot1+\tfrac14\cdot(-\tfrac{84}{17})\cdot2=-\tfrac{24}{17}$ = mũi tên tổng ở trang nghiệm cực tiểu". Khi đó sinh viên tự thấy thanh $\mu$ và hướng của đáy là cùng một thứ.
- Lợi ích phụ: dòng này chuẩn bị luôn cho chữ "bán gradient" ở mạch 3.

**L07-2-03: cho biết nguồn của con số và thêm dòng thay số.**
- Thêm dòng: "Mục tiêu $\tfrac74$ là lợi tức đầu lượt 1, $\alpha=\tfrac14$: Nóng đổi $\tfrac14\cdot\tfrac74\cdot1\cdot2=\tfrac78$; với chỉ thị, $x(\mathrm M)^\top x(\mathrm N)=0$."
- Thêm dòng chứng minh trong hộp mệnh đề: "vì $\hat v(s',w')-\hat v(s',w)=(w'-w)^\top x(s')$". Trang vẫn trong trần hai công thức hiển thị.
- Chú thích mũi tên đứt: "hướng tới giá trị thật".
- Câu chốt cuối trang: "Không $w$ nào đúng ở cả hai trạng thái, nên cần một thước đo cân sai số giữa các trạng thái."

**L07-2-04: suy ra $\eta$ thay vì chỉ kiểm.**
- Thay dòng $\eta(\mathrm N)=\tfrac14\cdot6+\tfrac14\cdot2$ bằng hai phương trình: $\eta(\mathrm M)=1+\tfrac34\eta(\mathrm M)+\tfrac14\eta(\mathrm N)$ và $\eta(\mathrm N)=\tfrac14\eta(\mathrm M)+\tfrac14\eta(\mathrm N)$, suy ra $\eta(\mathrm M)=3\eta(\mathrm N)$ và $\eta=(6;2)$. Gói tất cả trong một khối căn hàng.
- Thay câu mở đầu bằng câu chuyển ở L07-2-03, hoặc bằng "Sai số ở trạng thái hay ghé lặp lại ở nhiều bước của mỗi lượt."
- Bớt một ký hiệu nội dòng: gộp $h$ vào công thức hiển thị.

**L07-2-11: dựng lại trang cài đặt quanh lượt chạy tay.**
- Bỏ dòng "đặc trưng kết thúc bằng 0", chuyển nó sang mạch 3. Thay bằng: "Phải lưu cả lượt (bộ nhớ $O(T)$) rồi mới cập nhật; lợi tức tính ngược nên mỗi bước $O(1)$."
- Thêm cơ sở cho $\kappa$: "Theo mệnh đề lan với $s'=s$, một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ của sai số ở $s$."
- Hình: hai thanh "phần sai số được sửa", Mát $\tfrac14$ và Nóng $1$ (ghi "sửa hết, như lượt chạy tay"), rộng theo $\mu$. Một vạch trung bình $\tfrac7{16}=\kappa$, một vạch đỏ ở mức 1 ghi "vượt 1 thì đổi dấu sai số".
- Đổi chiều ví dụ cho khớp công thức: "$\kappa=\tfrac7{16}$, $\mathbb E_\mu\lVert x\rVert^2=\Sigma_\mu=\tfrac74$, nên $\alpha=\tfrac14$."

**L07-2-14: con số cho giới hạn mở đường sang TD.**
- Thêm hình phụ là một trục số các lợi tức quan sát ở Mát trong hai lượt: $\tfrac74$, $-3$, $-\tfrac12$, $-3$, quanh vạch $v_\pi(\mathrm M)=\tfrac{24}{17}\approx1{,}41$. Chú thích: "cùng trạng thái, lợi tức trải từ $-3$ tới $1{,}75$". Số liệu lấy ngay từ L07-2-10, không cần tính mới.
  - Nếu muốn một con số phương sai: theo tính của người góp ý, $\operatorname{Var}(G\mid\mathrm M)\approx3{,}9$ và $\operatorname{Var}(G\mid\mathrm N)\approx28{,}9$. Tác giả nên kiểm lại trước khi dùng.
- Thêm số cho "chờ hết lượt": "lượt 1: cập nhật đầu tiên phải chờ 4 bước".
- Thêm lý do tách được: "gradient bằng 0 tại $w_{\mathrm{MC}}$, nên sai số giá trị là bậc hai quanh đáy". Nối (1) với mạch 1: "(1) $6{,}46$: không $w$ nào cho Mát dương, Nóng âm".
- Viết lại dòng Lunar Lander: "Ở Lunar Lander, $v_\pi$ chưa biết, nên sai số được đo so với lợi tức của lượt kiểm tra; số đo này cộng thêm phương sai của lợi tức."

**L07-2-10:** ở khoảng trống bên phải, thêm hình quỹ đạo $w$ qua bảy cập nhật ($\tfrac7{16}$, $-\tfrac14$, $-\tfrac{15}{16}$, $-5$, $-\tfrac{31}8$, $-\tfrac{117}{32}$, $-5$), có đường ngang đứt $w_{\mathrm{MC}}\approx-0{,}81$. Hai bước ở Nóng tô vàng, ghi "nhảy tới $G/2$". Thêm vào ghi chú ở lượt bấm 8: "vẫn xa đáy $\approx-0{,}81$".

**L07-2-01:** thay phi ví dụ bằng: "Nếu đặc trưng của Nóng là $2+w$ thì $\hat v(\mathrm N,w)=2w+w^2$, không tuyến tính theo $w$: đặc trưng không cố định." Bỏ $\lvert x_i(s)\rvert$ trong câu "Trực quan." để về trần 4 ký hiệu nội dòng.

**L07-2-02:** thêm dòng liên hệ thực tế: "Chia 9 216 ô ở Lunar Lander là đặc trưng chỉ thị." Có thể thêm chuỗi "chỉ thị ⊂ gộp (mỗi nhóm một trạng thái) ⊂ tuyến tính".

**L07-2-05:** thay câu "Trực quan." bằng: "$\sqrt{7{,}60}\approx2{,}76$: tại $w=0$, dự đoán lệch trung bình khoảng 2,8 đơn vị lợi tức."

**L07-2-06:** trang mới cho thấy *khác* ở đâu, chưa cho thấy *vì sao* chọn $\mu$. Thêm: "Các lượt tự sinh trạng thái theo $\mu$, nên sai số theo $\mu$ ước lượng được từ mẫu mà không cần xác suất chuyển." Liên hệ thực tế: "Ở Lunar Lander, các ô chưa ghé có $\mu=0$, nên không góp vào sai số."

**L07-2-07:** thêm hàng thứ tư vào khối căn hàng: $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=7{,}60-z_\mu^2/\Sigma_\mu\approx6{,}46$. Thêm câu "$w_{\mathrm{MC}}$: điểm mà Monte Carlo gradient sẽ tới."

**L07-2-09:** đổi câu cuối thành "Monte Carlo dạng bảng (mọi lần ghé) là trường hợp riêng với đặc trưng chỉ thị: dòng 2.3 chỉ sửa $w_{S_t}$." Đổi chú thích "▷ bị cắt: bỏ" thành "▷ lượt chưa tới trạng thái kết thúc: bỏ".

**L07-2-15:** thêm "Nhắc lại: lần ghé đầu chỉ cập nhật lần đầu mỗi trạng thái xuất hiện trong lượt."

**L07-2-00:** viết dòng khóa thành kiến thức:
- bảng tra, gộp trạng thái là trường hợp riêng của hàm tuyến tính
- cập nhật lan theo tích hai vector đặc trưng
- sai số giá trị cân theo tần suất ghé
- Monte Carlo gradient tới cực tiểu sai số giá trị
- hội tụ cần bước học Robbins–Monro

---

## Điểm trừ

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L07-2-13 | Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh | Số 8 không có nghĩa trên trang; không có dạng tổng quát; bước "kỳ vọng cập nhật = $-\tfrac12\nabla\overline{\mathrm{VE}}$" chỉ có công thức | Dạng $\sum_s\eta(s)\,\Sigma_\mu(w_{\mathrm{MC}}-w)$, ghi $8=6+2$, thêm một dòng lý do, thêm hình "kéo về" |
| L07-2-08 | Từ lý thuyết đến thuật toán | Không nối cập nhật với gradient của bình phương sai số, cũng không nối với hướng $z_\mu-\Sigma_\mu w$ ở L07-2-07 | Thêm đẳng thức gradient và mũi tên trung bình $-\tfrac{24}{17}$ vào hình |
| L07-2-03 | Mạch dẫn dắt; Liên kết ví dụ–toán | $\tfrac7{16}$ xuất hiện trước khi được tính; không có dòng thay số; thiếu câu chuyển sang L07-2-04 | Ghi nguồn $\tfrac14\cdot\tfrac74$, thay số $\tfrac78$, thêm câu chốt |
| L07-2-04 | Liên kết ví dụ–toán | $\eta(\mathrm M)=6$ không có đường tính; trang chỉ kiểm $\eta(\mathrm N)$ bằng đáp số | Hai phương trình và lời giải |
| L07-2-14 | Mạch dẫn dắt | Giới hạn bàn giao cho cải tiến không có con số đặc trưng; $30{,}77$ không phân biệt Monte Carlo với TD | Trục số lợi tức ở Mát; "chờ 4 bước" |
| L07-2-11 | Trực quan hóa; Từ lý thuyết đến thuật toán | Trang chỉ có chữ; $\kappa$ không gắn với mệnh đề lan hay lượt chạy tay; một dòng lạc chỗ | Hình "phần sai số được sửa", sửa chiều ví dụ, bỏ dòng thừa |
| L07-2-07 | Mạch dẫn dắt | $w_{\mathrm{MC}}$ được đặt tên trước khi có thuật toán; mức $6{,}46$ không có đường tính | Một câu giải thích tên, thêm một hàng tính |
| L07-2-01 | Ý đồ của mạch (khung khái niệm) | Phi ví dụ là câu cụt, không có ví dụ cụ thể | Phi ví dụ $2+w$ |
| L07-2-09 | Ý đồ của mạch (quan hệ tổng quát–riêng) | Viết "cho lại" thay cho "trường hợp riêng"; chú thích "bị cắt" là cụm cụt | Viết lại như đề xuất |
| L07-2-14 | Cân bằng trực giác–chứng minh | Phân tách $\overline{\mathrm{VE}}$ không có lý do; câu Lunar Lander thiếu bối cảnh | Một dòng lý do, viết lại câu |
| L07-2-10 | Trực quan hóa | Quá trình $w$ dao động mới chỉ có bảng, chưa được vẽ | Hình quỹ đạo $w$ so với $w_{\mathrm{MC}}$ |
| L07-2-00 | Ý đồ của mạch | Dòng khóa là tên chủ đề, chưa là kiến thức | Viết lại thành năm mệnh đề |

---

## Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ".** Danh sách nhãn được phép không có nhãn này, nên ba phi ví dụ của mạch (L07-2-01, L07-2-02, L07-2-06) đứng không nhãn, và sinh viên khó nhận ra vai trò của chúng trong khung "định nghĩa → ví dụ → phi ví dụ". Thầy có muốn thêm "Phi ví dụ:" vào danh sách nhãn, hay chấp nhận dùng "Lưu ý:" cho vai trò này? Điểm không bị trừ vì việc này.
2. **Trần 72 trang.** Bài đang ở đúng trần. Nếu thầy muốn hình hội tụ ở L07-2-13 hoặc trục số phương sai ở L07-2-14 thành trang riêng thay vì chen vào trang hiện có, cách hợp luật là gộp L07-2-05 với L07-2-06 (như đã mô tả ở mục kiểm mật độ). Thầy chọn gộp hay giữ nguyên?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần sai số giá trị cân theo $\mu$, nhưng lý do "không $w$ nào đúng ở mọi trạng thái" phải tự lấy từ mạch 1 (chỗ nối L07-2-03→04), và dòng khóa L07-2-00 chưa nêu kiến thức. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước khớp listing và lượt chạy tay, nhưng bước then chốt "hướng trung bình là gradient của $\overline{\mathrm{VE}}$" chỉ có công thức với số 8 chưa giải thích (L07-2-08, L07-2-13). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: trình tự NT-RL-14 đúng, nhưng có hai chỗ chuyển thiếu lý do (L07-2-03→04, L07-2-14 sang cải tiến), một số dùng trước khi tính ($\tfrac7{16}$) và một dòng lạc chỗ ở L07-2-11. |
| Trực quan hóa | 8 | Mốc 8: các hình ở L07-2-02, 03, 04, 06, 07, 14 mang ý chính, nhưng L07-2-11, L07-2-13 và quỹ đạo $w$ ở L07-2-10 vẫn chỉ có chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có dòng thay số từ xe đua, còn số 8 (L07-2-13), $\eta(\mathrm M)=6$ (L07-2-04) và lượng lan $\tfrac78$ (L07-2-03) chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: nghiệm cực tiểu có cả trực giác lẫn dòng đạo hàm, nhưng ý tưởng chứng minh hội tụ thiếu bước tính hướng trung bình, và phân tách ở L07-2-14 thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng 2.3 gắn với $\mu$ và với lợi tức không chệch, nhưng chưa gắn với gradient của bình phương sai số, và $\kappa$ ở L07-2-11 chưa gắn với mệnh đề lan. |
