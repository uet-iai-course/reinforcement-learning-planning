# Nhận xét của Claude CLI (thay Codex): mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 13 trang (L07-3-00, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-05, L07-3-06, L07-3-07, L07-3-08, L07-3-09, L07-3-10, L07-3-11, L07-3-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "TD(0) bán gradient và điểm cố định TD" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/3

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L07-3-00, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-05, L07-3-06, L07-3-07, L07-3-08, L07-3-09, L07-3-10, L07-3-11, L07-3-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Mạch 3 "TD(0) bán gradient và điểm cố định TD" (L07-3-00 → L07-3-12)

## Kể lại như sinh viên

*Phần này chỉ dựa vào ảnh và chữ trên 13 trang, cộng những gì mạch 1–2 đã dạy.*

### 1. Ý đồ của phần này

Monte Carlo gradient ở mạch 2 chỉ có mục tiêu khi lượt kết thúc. Một lượt xe đua dài trung bình 8 bước, và suốt lượt $w$ đứng yên ở 0 (hình L07-3-01). Lượt bị cắt thì bị bỏ hẳn. Mạch này thay lợi tức bằng mục tiêu TD, là phần thưởng cộng một nửa dự đoán ở trạng thái kế. Nhờ vậy $w$ được sửa ngay sau mỗi chuyển: $\tfrac12,\tfrac58,\tfrac98,-5$. Khi lấy đạo hàm, mục tiêu được giữ cố định, nên cách cập nhật này gọi là "bán gradient". Phần này đi từ ý tưởng, qua listing và chạy tay, tới câu hỏi "$w$ dừng ở đâu". Câu trả lời là điểm cố định TD $w_{\mathrm{TD}}=-\tfrac{36}{35}$. Điểm này khác đáy $w_{\mathrm{MC}}$ của sai số giá trị, và sai số tại đó cao hơn khoảng 1,3 %. Thuật toán chỉ tới được điểm này khi dữ liệu sinh từ chính sách đang đánh giá.

**Không rút ra được từ trang chiếu:**
- **L07-3-01, L07-3-05, L07-3-10: sửa sớm thì được gì.** Bảng ở L07-3-05 cho thấy hai thuật toán cùng về $-5$ cuối mỗi lượt. Dòng cuối trang còn nhấn mạnh điều đó. Lợi ích "phương sai nhỏ" chỉ có ô chữ "một chuyển" ở L07-3-10, không có con số hay hình nào. Lợi ích với lượt bị cắt cũng không có số. Sinh viên kể được "TD sửa sớm hơn", nhưng không kể được vì sao sửa sớm lại tốt hơn.
- **L07-3-03: vì sao chọn bán gradient chứ không theo hướng giảm đầy đủ.** Trang nay có câu "với đặc trưng chỉ thị, bán gradient chỉ sửa ô $S_t$, như TD(0) dạng bảng". Câu này cho biết bán gradient khớp với TD(0) dạng bảng, nhưng không nói hướng đầy đủ khác ở đâu và dẫn tới kết quả gì.

### 2. Các phương pháp

**TD(0) bán gradient (L07-3-01 → L07-3-05)**
- *Ý tưởng:* thay lợi tức chưa biết bằng phần thưởng một bước cộng dự đoán đã chiết khấu ở trạng thái kế. Sau đó sửa $w$ ngay, coi mục tiêu như số cho trước.
- *Các bước bằng lời:*
  - Đặt hệ số bằng 0.
  - Đầu mỗi lượt, quan sát trạng thái đầu.
  - Ở mỗi bước, chọn hành động theo chính sách đang đánh giá, nhận phần thưởng và trạng thái kế.
  - Lập mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu chỉ là phần thưởng. Nếu không, mục tiêu là phần thưởng cộng $\gamma$ lần dự đoán ở trạng thái kế. Lượt bị cắt cũng tính như vậy nên vẫn có mục tiêu.
  - Lấy mục tiêu trừ dự đoán hiện tại để có sai số. Dịch hệ số theo đặc trưng của trạng thái hiện tại, một đoạn bằng bước học nhân sai số. Hàm con này giữ nguyên như ở Monte Carlo gradient.
  - Dừng lượt khi gặp trạng thái kết thúc hoặc khi đủ $L$ bước.
- *Vì sao giải được vấn đề:*
  - Mục tiêu có ngay sau một chuyển (L07-3-01).
  - Lượt bị cắt vẫn dùng được (chú thích ở L07-3-04).
  - Bảng L07-3-05 cho thấy hàng sau dùng $w$ vừa sửa ($2\cdot\tfrac58$ tô xanh). Cột Monte Carlo nay ghi $0,0,0$ trong lượt, khớp với hình L07-3-01. Cột $\delta_t$ ghi đủ phép trừ.
- *Khác Monte Carlo gradient ở đâu:* các dòng được tô ở L07-3-04. Thuật toán không sinh cả lượt trước, mục tiêu là mục tiêu TD, và lượt dừng ở kết thúc hoặc ở bước $L$. Dòng cập nhật giữ nguyên.
- Phần thuật toán nay **kể lại được trọn vẹn** từ mặt trang.

**Hướng giảm đầy đủ của nửa bình phương sai số TD (phi ví dụ, L07-3-03)**
- Kể được nhờ hệ số ×2, ×1, ×½ và dấu −, + ghi trên cạnh. Bán gradient chỉ đi nhánh qua $\hat v(\mathrm{Nóng})$, được $\tfrac14\cdot2=\tfrac12$. Hướng đầy đủ đi thêm nhánh qua mục tiêu, bớt $\tfrac18$, còn $\tfrac38$.
- **Không rút ra được từ trang chiếu (L07-3-03):** nếu đi theo hướng đầy đủ ở mọi chuyển thì $w$ dừng ở đâu, và kết quả có kém hơn không.

**Điểm cố định TD (L07-3-06, L07-3-08)**
- Kể được: giữ $w$ cố định, lấy trung bình cập nhật theo tần suất ghé thì được $\mathbf c-\mathbf Aw$. Bảng hai trạng thái cho $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$. L07-3-08 cho biết $\mathbf c$ là hướng trung bình tại $w=0$ và $\mathbf A$ là độ dốc kéo về. Dòng cuối L07-3-06 nay có số: tại $w_{\mathrm{MC}}$, $\mathbf Aw=-\tfrac{15}{17}$ khác $\mathbf c=-\tfrac98$.
- **Không rút ra được từ trang chiếu (L07-3-06):** vì sao "$\mathbf Aw\ne\mathbf c$ tại $w_{\mathrm{MC}}$" chứng tỏ hướng TD không là gradient của $\overline{\mathrm{VE}}$. Mắt xích còn thiếu là câu "tại đáy $w_{\mathrm{MC}}$, gradient của $\overline{\mathrm{VE}}$ bằng 0". Trang không nhắc câu này.

**Toán tử Bellman chiếu (L07-3-07)**
- Kể được qua hình:
  - Mọi dự đoán $\Phi w=(w;2w)$ nằm trên một đường thẳng. Chiếu $v_\pi$ theo $\mu$ thì được điểm MC.
  - Áp Bellman lên điểm TD thì ra ngoài đường, tới $(\tfrac67;-\tfrac{171}{35})$. Chiếu lại thì về đúng điểm TD.
  - Điểm MC thì "không trở lại".
  - Dòng cuối trang nối điều kiện điểm cố định với $\mathbf c-\mathbf Aw=0$.
- **Không rút ra được từ trang chiếu (L07-3-07):**
  - Vì sao "gần nhất theo $\mu$" tương đương với $\sum_s\mu(s)x(s)[u-\Phi w](s)=0$. Đây là bước giữa của dòng chứng minh. Nó chính là điều kiện đáy $z_\mu-\Sigma_\mu w=0$ ở L07-2-07, nhưng trang không nhắc.
  - "Mức chuẩn $\mu$" là gì. Cũng không rõ cung mức nào chạm đường thẳng tại điểm MC, và vì sao nét chiếu không vuông góc.
  - Điểm cam trong ô phóng to bằng bao nhiêu.
  - $r_\pi$, $P_\pi$ của xe đua bằng bao nhiêu, và $(\tfrac67;-\tfrac{171}{35})$ được tính ra sao.

**Hội tụ (L07-3-08, L07-3-09)**
- Kể được với một đặc trưng: $\mathbf A=\tfrac{35}{32}>0$, nên hướng trung bình kéo $w$ về $w_{\mathrm{TD}}$ từ hai phía. Giả thiết "dữ liệu theo chính sách đang đánh giá" có trên trang. L07-3-09 nay có ma trận $B$ của xe đua.
- **Không rút ra được từ trang chiếu (L07-3-09):**
  - "Chéo trội" nghĩa là gì, và vì sao chéo trội kéo theo xác định dương.
  - Mục 2 nói về tổng hàng của $B$, mục 3 nói về tổng cột. Trang không nói hai điều đó cộng lại thành tổng hàng của $B+B^\top$.
  - Các tổng hàng $(\tfrac{12}{32};\tfrac6{32})$, tổng cột $(\tfrac{14}{32};\tfrac4{32})$ và phép thử $\Phi^\top B\Phi=\tfrac{35}{32}$ không có trên trang.

**Cận sai số, LSTD (L07-3-10):** kể được. Cận $\tfrac1{1-\gamma}$ chỉ áp dụng cho nhiệm vụ tiếp diễn, không áp dụng cho xe đua. LSTD giải thẳng $\mathbf Aw=\mathbf c$ ước lượng từ dữ liệu.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| Cập nhật bán gradient (L07-3-02) | Mục tiêu (1) là thưởng cộng dự đoán kế đã chiết khấu. Trừ dự đoán ở $S_t$ thì được sai số. Nhân với bước học và với (2) $=x(S_t)$ để dịch $w$. Thay số: $Y_0=2$, $\delta_0=2$, $w=\tfrac12$. | Không có. |
| $-\nabla\tfrac12\delta_1^2=\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38$ (L07-3-03) | Số hạng $-\gamma x(\mathrm M)$ là nhánh đi qua mục tiêu; hình ghi đủ hệ số. | Thiếu hệ quả (xem mục 2). |
| Hàng chạy tay và $w+\tfrac14(-10-2w)\cdot2=-5$ (L07-3-05) | Cột $Y_t$ ghi $x\cdot w$, cột $\delta_t$ ghi phép trừ. Ở Nóng, bước học nhân bình phương đặc trưng bằng 1, nên sửa hết sai số. | Không có. |
| $\mathbb E[\delta_tx_t]=\mathbf c-\mathbf Aw$ (L07-3-06) | $\mathbf c$: trung bình thưởng nhân đặc trưng. $\mathbf A$: trung bình đặc trưng nhân (đặc trưng trừ $\gamma$ lần đặc trưng kế). Có bảng thay số; nghĩa "giá trị tại 0" và "độ dốc" ở L07-3-08. | Dòng cuối thiếu mắt xích "gradient $\overline{\mathrm{VE}}$ bằng 0 tại $w_{\mathrm{MC}}$". |
| $T_\pi v=r_\pi+\gamma P_\pi v$; $\Phi w=\Pi T_\pi(\Phi w)\iff\mathbf c-\mathbf Aw=0$ (L07-3-07) | $\Pi$ đưa một vector giá trị về đường thẳng các dự đoán. "Điểm cố định" nghĩa là áp Bellman rồi chiếu thì về chỗ cũ. | **Không rút ra được từ trang chiếu:** bước "gần nhất ⇔ trực giao theo $\mu$"; $r_\pi=(\tfrac32;-\tfrac92)$ chính là cột $\mathbb E[R_{t+1}]$ ở L07-3-06 nhưng trang không nối; không có dòng thay số cho $T_\pi$. |
| $\mathbf c-\mathbf Aw=-\tfrac{35}{32}(w-w_{\mathrm{TD}})$ (L07-3-08) | Hướng trung bình tỉ lệ với khoảng cách tới $w_{\mathrm{TD}}$ và ngược dấu. Hình khớp số. | Không có. |
| $\mathbf A=\Phi^\top B\Phi$; $\mathbf 1^\top B\ge0$ (L07-3-09) | $D$ là đường chéo $\mu$. $\eta^\top-\eta^\top P_\pi=h^\top$ là cân bằng lần ghé ($h$ đã gặp ở L07-2-04). $B$ có số. | **Không rút ra được từ trang chiếu:** $B$ đo gì; vì sao "chéo trội ⇒ xác định dương". |
| Cận $\tfrac1{1-\gamma}$ (L07-3-10) | Hệ số nhân với sai số nhỏ nhất, chỉ ở nhiệm vụ tiếp diễn. | Chưa thay $\gamma=\tfrac12$ để được 2. |
| $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74(\dots)^2$ (L07-3-11) | Sai số tại TD bằng mức đáy cộng phần do lệch khỏi đáy, như phân tích ở L07-2-14. | Trang không nói $\tfrac74=\Sigma_\mu$. |

**Các chỗ cần sửa trước hết:**
1. Lợi ích của việc sửa sớm, nêu bằng số: lượt bị cắt và phương sai (L07-3-05, L07-3-10).
2. L07-3-03: hệ quả của hướng giảm đầy đủ.
3. L07-3-06: mắt xích "gradient bằng 0 tại đáy".
4. L07-3-07: bước "gần nhất ⇔ trực giao theo $\mu$", nghĩa của "mức chuẩn $\mu$", và $r_\pi$.
5. L07-3-11: hình làm lộ đáp án.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Bản này | Đánh giá |
|---|---|---|---|
| 3-01 | Nối hai câu thành một câu có hệ quả | Chưa làm | Nhẹ, vì hình đã mang số. |
| 3-03 | Cái giá của hướng đầy đủ ($-\tfrac73$, sai số ≈ 10,5) | Chưa làm | Vẫn là chỗ hổng lớn nhất của phi ví dụ. |
| 3-03 | Câu chỉ thị: "bán gradient sửa ô $S_t$; hướng đầy đủ sửa cả ô $S_{t+1}$" | Nay ghi "Với đặc trưng chỉ thị, bán gradient chỉ sửa ô $S_t$, như TD(0) dạng bảng." | **Một nửa:** có vế bán gradient, thiếu vế hướng đầy đủ nên chưa có đối chiếu. |
| 3-05 | Cột Monte Carlo đúng nghĩa "sửa khi hết lượt" | Làm theo cách (a): $0,0,0,\boxed{-5}$; lượt 2 ghi $-5$ | **Tốt.** Khớp hình 3-01, hết chỗ dễ hiểu sai. |
| 3-05 | Ghi phép trừ trong cột $\delta_t$ | Đã làm, dự đoán tô xanh | **Tốt** |
| 3-10 | Hình phương sai thay dòng LSTD | Chưa làm | Lợi ích của TD vẫn không có số. |
| 3-06 | Câu mở "Nếu hội tụ…" | Chưa làm | Câu mở vẫn khẳng định hội tụ trước định lý, và vẫn thiếu chủ ngữ. |
| 3-06 | Dòng nhận xét có số | Có $\mathbf Aw=-\tfrac{15}{17}$ so với $\mathbf c=-\tfrac98$ | **Một phần:** có số, thiếu "gradient bằng 0 tại đáy"; nhãn vẫn là "Trực quan." |
| 3-07 | Elip mức giải thích phép chiếu xiên | Đã thêm cung "mức chuẩn μ" và nhãn "nét đứt: chiếu theo μ" | **Một phần:** chưa nói cung mức đo gì, chưa thấy cung tiếp xúc đường tại MC. |
| 3-07 | Giải thích $\Phi$ | "$\Pi u$ là dự đoán $\Phi w=(w;2w)$ gần $u$ nhất" | **Tốt** |
| 3-07 | Tách hai trang; dòng nối với điều kiện đáy ở mạch 2; nối $r_\pi$ với cột $\mathbb E[R]$; ghi $-0{,}945$ | Chưa làm | Trang vẫn vượt trần ký hiệu nội dòng và phần tử mới. |
| 3-08 | Thống nhất "với xác suất 1" | Đã làm | **Tốt** |
| 3-08 | Vẽ hướng trung bình Monte Carlo; viết "với một đặc trưng" | Chưa làm | — |
| 3-09 | Thay số xe đua | Đã thêm $B$ | **Một phần:** chưa có tổng hàng, tổng cột, phép thử $\tfrac{35}{32}$. |
| 3-09 | Bước chéo trội; chuyển sang Phụ lục | Chưa làm | — |
| 3-10 | Thay $\gamma$ vào cận; dòng liên hệ thực tế | Chưa làm | — |
| 3-11 | Đặt hình vào ⟨bấm 1⟩; lời giải nói vì sao các phương án sai; gọi tên $\tfrac74$ | Chưa làm | Lỗi dễ sửa nhất vẫn còn. |
| 3-12 | Ghi số bài theo tệp bài tập | Chưa làm | L07-6-06 ghi bài 07.13 cho mạch 3. |

**Tóm lại:** vòng này sửa đúng chỗ ảnh hưởng nhiều nhất tới việc hiểu thuật toán, là bảng chạy tay L07-3-05. Phần thuật toán nay kể lại được trọn vẹn. Các trang 3-06, 3-07, 3-09 có thêm số hoặc hình, nhưng mỗi trang dừng ở nửa bước: có số mà thiếu mắt xích lập luận. Các sửa về cấu trúc vẫn chưa làm: tách 3-07, chuyển 3-09 sang Phụ lục, hình phương sai, ẩn hình ở 3-11.

---

## Kiểm trình tự (NT-RL-14)

### Hai bài toán theo mười bước (cả bài, để định vị mạch 3)

| Bước | Dự đoán | Điều khiển |
|---|---|---|
| Bài toán | L07-1-06 | L07-4-01 |
| Ví dụ | L07-1-07 | L07-4-02 |
| Ứng dụng có nguồn | L07-1-09 | L07-4-03 |
| Tính chất | L07-2-01 → 2-07 | L07-4-04 |
| Ý tưởng kèm một cập nhật tính tay | L07-2-08 | L07-4-05 |
| Thuật toán, chạy tay, cài đặt | L07-2-09 → 2-11 | L07-4-06 → 4-08 |
| Đánh giá | L07-2-12 → 2-14 | L07-4-09 |
| Cải tiến (vòng rút gọn) | **Mạch 3** | Mạch 5 |
| Câu hỏi, bài tập | L07-2-15, 2-16; **L07-3-11, 3-12** | L07-4-10, 4-11; L07-5-09, 5-10; lời giải bài tổng hợp ở L07-5-11 |

Mạch 3 nằm đúng vị trí "cải tiến" của bài toán dự đoán. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L07-5-11).

### Vòng rút gọn của mạch 3

| Yêu cầu của tác giả | Trang | Kết quả |
|---|---|---|
| Giới hạn của Monte Carlo nêu bằng một con số | 3-01 | Đạt ("trung bình 8 bước", hình mang số) |
| Ý tưởng kèm một cập nhật tính tay | 3-01, 3-02 | Đạt |
| Phi ví dụ của bán gradient | 3-03 | Đạt về định nghĩa; thiếu hệ quả |
| Chỗ thay đổi | 3-04 | Đạt (dòng tô, chú thích đủ nghĩa) |
| Chạy tay trên cùng lượt | 3-05 | **Đạt trọn**, hiện dần 8 lượt bấm, cột Monte Carlo đúng nghĩa |
| Điểm cố định TD, $\mathbf A\mathbf w=\mathbf c$ | 3-06, 3-07 | Đạt; dòng chứng minh ở 3-07 thiếu một bước |
| Tỉ số $\overline{\mathrm{VE}}$ | 3-11 | Chỉ có trong lời giải của "Câu hỏi:", và hình làm lộ đáp án |
| Đánh giá: hội tụ, chệch–phương sai, chi phí | 3-08 → 3-10 | Đạt về nội dung; phương sai không có số |
| Câu hỏi; bài tập không lời giải trên trang | 3-11, 3-12 | Đạt |

### Ranh giới với Bài 05–06 và giả thiết: đạt
- Mục tiêu TD dạng bảng và toán tử Bellman chỉ được nhắc lại, có nhãn "Nhắc lại:" (L07-3-01, L07-3-07).
- Hội tụ cần dữ liệu theo chính sách đang đánh giá (L07-3-08), và $\mu$ sinh từ chính $P_\pi$ (L07-3-09).
- Hướng TD không là gradient của $\overline{\mathrm{VE}}$ (L07-3-06).
- Cận $\tfrac1{1-\gamma}$ chỉ cho nhiệm vụ tiếp diễn, và trang ghi rõ xe đua không áp dụng (L07-3-10).
- Còn một chỗ: câu mở L07-3-06 "Khi bước học giảm dần, $w$ tới chỗ trung bình bằng 0" nói hội tụ như điều chắc chắn, trước khi có định lý ở L07-3-08. Mạch 5 lại cho thấy cùng dạng cập nhật có thể phân kỳ khi học khác chính sách.

### Các chỗ lệch trình tự (điểm trừ "Mạch dẫn dắt")
1. **3-03 → 3-04:** phi ví dụ chưa nêu hệ quả của hướng đầy đủ. Sinh viên sang listing mà chỉ biết bán gradient là lựa chọn quen thuộc, chưa thấy nó là lựa chọn tốt hơn.
2. **3-05 → 3-06:** bảng kết thúc bằng câu "chuyển cuối đưa cả hai về $-5$". Trang không nói TD được gì (lượt bị cắt, phương sai). Ngay sau đó, 3-06 mở bằng một khẳng định hội tụ chưa có điều kiện.
3. **3-06 → 3-07:** L07-3-07 mở thẳng bằng toán tử Bellman. Trang không nói nó trả lời câu gì: vì sao $w_{\mathrm{TD}}$ được gọi là "điểm cố định", và điểm ấy nằm đâu so với $v_\pi$.
4. **3-11:** tỉ số $\overline{\mathrm{VE}}$ là kết quả chính của cải tiến nhưng chỉ có trong lời giải. Hình parabol ghi "tăng 1,3 %" lại hiện cùng đề (theo `mach.md`, hình không nằm trong ⟨bấm⟩), nên lộ đáp án b.

---

## Khung khái niệm và yêu cầu chung

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Cập nhật bán gradient | 3-02 | 3-02 ($w=\tfrac12$) | 3-03 (hướng đầy đủ, vi phạm đúng thuộc tính "giữ mục tiêu") | 3-04 (dạng bảng là trường hợp riêng), 3-06, 3-08 | **Thiếu** |
| Điểm cố định TD | 3-06 (qua câu mở và mệnh đề, không có nhãn "Định nghĩa.") | $-\tfrac{36}{35}$ | $w_{\mathrm{MC}}$, nay có số | 3-08, 3-10, 3-11 | **Thiếu** (LSTD là phương pháp, không phải ứng dụng) |
| Toán tử Bellman chiếu | 3-07 (bằng lời) | Hình 3-07 | Điểm MC "không trở lại" | Mệnh đề kèm dòng chứng minh | **Thiếu** |

**Trường hợp riêng:**
- Câu "TD(0) dạng bảng là trường hợp riêng với đặc trưng chỉ thị" có ở L07-3-00, L07-3-03 và L07-3-04: đạt.
- Hệ quả đáng nói nhất vẫn chưa có. Với đặc trưng chỉ thị, $v_\pi$ nằm trong lớp hàm, phép chiếu không làm gì, nên điểm TD trùng điểm MC. Hệ quả này cũng cho biết khi nào phương án a ở L07-3-11 đúng.
- L07-3-12 dùng gộp trạng thái nhưng không nhắc rằng đó là trường hợp riêng của đặc trưng tuyến tính.

**Cụm cụt hoặc thiếu bối cảnh:**
- "Một lượt dài trung bình 8 bước." (L07-3-01) chưa nêu hệ quả.
- "$w$ tới chỗ trung bình bằng 0" (L07-3-06): cái gì có trung bình bằng 0?
- "Mệnh đề. $S_t$ theo $\mu$:" (L07-3-06) là cụm cụt.
- "Trên $\mu(s)>0$" (L07-3-09) nên là "Với mọi $s$ có $\mu(s)>0$".

**Nhãn:**
- "Trực quan." ở L07-3-06 mở đầu một lập luận có số; nhãn "Nhận xét." hợp hơn.
- "**Bảo đảm** chỉ ở nhiệm vụ tiếp diễn" (L07-3-10) in đậm như nhãn nhưng thiếu dấu hai chấm. Nên viết "Bảo đảm: chỉ ở nhiệm vụ tiếp diễn…" hoặc bỏ in đậm.

**Tên ở lần dùng đầu:**
- "Chéo trội" (L07-3-09) chưa được giải thích.
- "Mức chuẩn $\mu$" (hình L07-3-07) chưa được giải thích.
- "Lượt bị cắt" (L07-3-01) xuất hiện trước khi $L$ được giới thiệu ở L07-3-04. Mạch 2 gọi là "lượt chưa kết thúc".

**Mật độ** (đếm tay; tác giả nên chạy `deck_lint.py`):
- L07-3-06: khoảng 7 ký hiệu nội dòng, trần là 4.
- L07-3-07: khoảng 8 ký hiệu nội dòng, và ba phần tử mới ($\Phi$, $\Pi$, $\Pi T_\pi$), trần là 1.
- L07-3-08: 5 ký hiệu nội dòng.
- L07-3-09: khoảng 7 ký hiệu nội dòng và 3 công thức hiển thị, trần là 2.
- L07-3-10: hai phần tử mới (cận và LSTD).

---

## Vấn đề và đề xuất theo trang

### L07-3-01
- Nối hai câu: "Một lượt dài trung bình 8 bước, nên Monte Carlo gradient chờ chừng ấy bước mới sửa $w$; lượt chưa kết thúc bị bỏ."
- Dưới ô $G$ của hình, thay "$w=0$" bằng "$w=0$, rồi bốn lần sửa tới $-5$". Hai hàng của hình khi đó cùng kết thúc ở $-5$, khớp câu cuối của L07-3-05.

### L07-3-03 (sửa trước hết)
- Thay câu "Hướng $\tfrac38$ lấy đạo hàm qua cả mục tiêu." bằng: "Hướng $\tfrac38$ lấy đạo hàm qua cả mục tiêu; theo nó ở mọi chuyển, $w$ dừng ở $-\tfrac73$, sai số giá trị ≈ 10,5, so với 6,55 của bán gradient."
  - Tôi đã tính lại. Điểm dừng thỏa $\mathbb E[R\,(x-\gamma x')]=w\,\mathbb E[(x-\gamma x')^2]$, kỳ vọng lấy theo từng chuyển với trọng số $\mu$. Thay số: $-\tfrac{63}{32}=w\cdot\tfrac{27}{32}$, nên $w=-\tfrac73$.
  - Sai số giá trị: $6{,}460+\tfrac74(-\tfrac73+\tfrac{96}{119})^2\approx10{,}54$.
- Hoàn chỉnh câu chỉ thị: "Với đặc trưng chỉ thị, bán gradient chỉ sửa ô $S_t$, như TD(0) dạng bảng; hướng đầy đủ sửa cả ô $S_{t+1}$." Câu này đặt phi ví dụ cạnh quan hệ "trường hợp riêng".
- Trang khi đó khoảng 35 âm tiết, dưới trần 40 của trang có hình.

### L07-3-05
- Lợi ích với lượt bị cắt, bằng số trên chính bảng. Đổi dòng dẫn thành: "Cùng hai lượt, $\alpha=\tfrac14$. Nếu lượt 1 bị cắt sau hai chuyển, TD đã có $w=\tfrac58$, Monte Carlo bỏ cả lượt." Tô viền hàng $t=1$ của lượt 1. Câu "mục tiêu dùng $w$ vừa sửa" chuyển thành nhãn trên cột $Y_t$.
- Phần còn lại của trang đã tốt.

### L07-3-06
- Câu mở: "Nếu $w$ hội tụ (điều kiện ở trang sau), cập nhật trung bình tại đó bằng 0."
- Mệnh đề: "Mệnh đề. Khi trạng thái lấy theo phân bố ghé:". Câu này bớt hai ký hiệu nội dòng.
- Dòng cuối: "Nhận xét. Tại đáy $w_{\mathrm{MC}}$, gradient của $\overline{\mathrm{VE}}$ bằng 0, nhưng $\mathbf c-\mathbf Aw=-\tfrac98+\tfrac{15}{17}\approx-0{,}24$: hướng TD trung bình không là gradient của $\overline{\mathrm{VE}}$." Vế "gradient bằng 0" là mắt xích còn thiếu.
- Sau các sửa này, trang còn khoảng 4 ký hiệu nội dòng.

### L07-3-07 (tách hai trang, xem phương án trang)
- **3-07a "Chiếu theo phân bố ghé":**
  - Câu: "$\Pi u$ là dự đoán $(w;2w)$ gần $u$ nhất theo sai số cân $\mu$; $\Pi v_\pi$ là điểm MC."
  - Hình: lớp 1 hiện có. Vẽ rõ một elip mức tiếp xúc đường thẳng tại điểm MC, các elip khác vẽ mờ.
  - Chú giải: "elip: các điểm cách $v_\pi$ cùng sai số cân $\mu$; Mát nặng gấp ba Nóng nên elip dài theo trục đứng, phép chiếu xiên."
  - Dòng nối với mạch 2: "Gần nhất ⇔ $\sum_s\mu(s)x(s)[u-\Phi w](s)=0$; với $u=v_\pi$ đây là $z_\mu-\Sigma_\mu w=0$ của mạch 2."
- **3-07b "Điểm cố định của $\Pi T_\pi$":**
  - "Nhắc lại:" $T_\pi$, kèm "$r_\pi=(\tfrac32;-\tfrac92)$ là cột $\mathbb E[R_{t+1}]$ của trang trước".
  - Dòng thay số: $T_\pi(\Phi w_{\mathrm{TD}})(\mathrm{Mát})=\tfrac32+\tfrac12\cdot\tfrac54\,w_{\mathrm{TD}}=\tfrac67$. Hệ số $\tfrac54$ chính là cột $\mathbb E[x_{t+1}]$.
  - Mệnh đề kèm dòng chứng minh hiện có.
  - Hình: lớp 2 hiện có. Ô phóng to đổi thành hình bậc thang: $-0{,}807\to-0{,}945\to-0{,}997\to\dots\to-1{,}029$. Chú thích "mỗi lần Bellman rồi chiếu, khoảng cách tới TD còn $\tfrac38$".
    - Tôi đã kiểm: một lần áp $\Pi T_\pi$ cho $w'=-\tfrac9{14}+\tfrac38w$. Điểm cố định của phép này là $-\tfrac{36}{35}$.
- Câu mở 3-07b, để nối với 3-06: "Tên 'điểm cố định': áp Bellman rồi chiếu, $\Phi w_{\mathrm{TD}}$ về đúng chỗ cũ."

### L07-3-08
- Hình: đổi trục số thành đồ thị nhỏ "hướng trung bình theo $w$", có hai đường thẳng.
  - Đường TD: $-\tfrac{35}{32}(w-w_{\mathrm{TD}})$, cắt 0 tại $-1{,}029$, bằng $-\tfrac98$ tại $w=0$.
  - Đường Monte Carlo, nét đứt: $\tfrac74(w_{\mathrm{MC}}-w)$, cắt 0 tại $-0{,}807$, bằng $-\tfrac{24}{17}$ tại $w=0$.
  - Ghi $-0{,}24$ cho đường TD tại $w_{\mathrm{MC}}$.
  - Chú thích: "hai hướng trung bình bằng 0 ở hai điểm khác nhau".
  - Hình này vẽ ra câu "không là gradient" của 3-06 và giữ hai mũi tên $+\tfrac{17}{16}$, $-\tfrac98$.
- "với $d=1$ là $\mathbf A>0$" → "với một đặc trưng, $\mathbf A$ là số dương". Trang còn 4 ký hiệu nội dòng.

### L07-3-09 (chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo")
Ở Phụ lục, bổ sung:
- Mắt xích giữa các mục 2, 3 và 4: "Tổng hàng của $B+B^\top$ bằng tổng hàng cộng tổng cột của $B$, nên dương. Ngoài chéo không dương, nên mỗi phần tử chéo lớn hơn tổng trị tuyệt đối ngoài chéo (chéo trội). Ma trận đối xứng chéo trội với chéo dương thì xác định dương."
- Dòng thay số: $B+B^\top=\tfrac1{32}\bigl(\begin{smallmatrix}30&-4\\-4&14\end{smallmatrix}\bigr)$, với $30>4$ và $14>4$. Tổng hàng của $B$ là $(\tfrac{12}{32};\tfrac6{32})$, tổng cột là $(\tfrac{14}{32};\tfrac4{32})$. Phép thử $\Phi^\top B\Phi=\tfrac{15-6-2+28}{32}=\tfrac{35}{32}$ trùng với $\mathbf A$ ở L07-3-06.
- Gộp hai công thức hiển thị dưới cùng hoặc bỏ dòng đầu để trang còn 2 công thức hiển thị.
- Ở L07-3-08, thay bằng một dòng: "Ý tưởng chứng minh: $\mathbf A=\Phi^\top D(I-\gamma P_\pi)\Phi$; ma trận giữa chéo trội vì $\mu$ sinh từ $P_\pi$ (Phụ lục)." Như vậy định lý vẫn có dòng chứng minh ngay trong mạch.

### L07-3-10
- Bỏ dòng LSTD (đưa vào ghi chú bài giảng) để trang còn một phần tử mới. Chỗ trống dùng cho hình phương sai.
  - Hai dải điểm tại Mát trên cùng một trục.
  - Dải trên: lợi tức Monte Carlo trải từ $-3$ đến gần 4, lấy từ histogram ở L07-2-14.
  - Dải dưới: mục tiêu TD tại $w_{\mathrm{TD}}$ chỉ có ba giá trị:
    - $0{,}49$, xác suất ½ (chậm, về Mát);
    - $0{,}97$, xác suất ¼ (nhanh, sang Nóng);
    - $1{,}49$, xác suất ¼ (nhanh, về Mát).
  - Hai vạch dọc: trung bình mục tiêu TD bằng $\tfrac67$, và $v_\pi(\mathrm{Mát})\approx1{,}41$.
  - Chú thích: "TD: hẹp nhưng lệch; Monte Carlo: đúng tâm nhưng rộng."
  - Con số $\tfrac67$ trùng tọa độ Mát của điểm Bellman ở L07-3-07, nên hình này nối luôn hai trang. Hàng "độ chệch / nguồn phương sai" của bảng khi đó có hình mang số.
- Thay số vào cận: "$\tfrac1{1-\gamma}=2$ khi $\gamma=\tfrac12$". Phương án d ở L07-3-11 khi đó có căn cứ.
- Một dòng liên hệ thực tế: "Samuel (1959), cờ đam: giá trị một thế cờ được kéo về dự đoán ở thế cờ sau, một dạng mục tiêu TD." Nguồn đã có ở L07-1-09.
- Trang này là "So sánh …", trần 80 âm tiết, nên chứa được cả hình.

### L07-3-11
- Đặt hình parabol vào ⟨bấm 1⟩ cùng lời giải.
- Lời giải: "b. c không thể, vì $w_{\mathrm{MC}}$ là đáy; a chỉ đúng khi $v_\pi$ nằm trong lớp hàm, ví dụ đặc trưng chỉ thị; d sai, vì cận chỉ cho nhiệm vụ tiếp diễn."
- Dưới công thức ghi: "$\tfrac74=\Sigma_\mu$, như trang giới hạn của Monte Carlo gradient".

### L07-3-12
- Ghi "Bài tập 07.13 của tệp bài tập", như L07-5-10 đã làm.
- Thêm vế "(trường hợp riêng của đặc trưng tuyến tính)" sau "Gộp Mát và Nóng vào một nhóm".

---

## Phương án trang

Đếm theo `cac-mach-khac.md` và mạch này: 10 + 17 + 13 + 12 + 12 + 8 = 72 trang, đúng trần.

| Thay đổi | Số trang phần giảng |
|---|---|
| L07-3-09 chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo" (không tính trần) | −1 |
| L07-3-07 tách thành 3-07a và 3-07b | +1 |

Tổng vẫn là 72 trang, 6 mạch, cộng Phụ lục. Hình phương sai thay dòng LSTD trong L07-3-10. Mọi đề xuất khác chỉ sửa trong trang hiện có.

**Nếu tác giả muốn giữ 3-09 trong phần giảng:** 3-07 vẫn gọn được trong một trang. Đưa định nghĩa $\Pi$ vào chú giải hình ("chiếu theo $\mu$: điểm trên đường gần nhất, cân $\mu$"), giữ trên phần chữ chỉ "Nhắc lại:" và mệnh đề. Trang còn khoảng 4 ký hiệu nội dòng. Dòng "gần nhất ⇔ trực giao theo $\mu$" khi đó đặt ngay trên công thức cuối trang.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba câu hỏi làm rõ, không ảnh hưởng điểm:
1. Con số $-\tfrac73$ (sai số ≈ 10,5) của hướng giảm đầy đủ, đề xuất cho L07-3-03, có lẽ chưa có trong ghi chú bài giảng. Nếu đưa lên mặt trang, tác giả có muốn thêm một đoạn vào ghi chú cho khớp không? Đoạn đó có thể theo Sutton–Barto §11.5, gradient phần dư ngây thơ.
2. Hình phương sai ở L07-3-10 nên tính mục tiêu TD tại $w_{\mathrm{TD}}$ hay tại $w=0$?
   - Tại $w_{\mathrm{TD}}$: ba giá trị $0{,}49$; $0{,}97$; $1{,}49$, nối được với điểm Bellman $\tfrac67$ ở L07-3-07.
   - Tại $w=0$: chỉ có hai giá trị, 1 và 2, đơn giản hơn.
3. Chuyển L07-3-09 sang Phụ lục khiến định lý hội tụ trong phần giảng chỉ còn một dòng ý tưởng chứng minh. Tác giả chọn cách này để tách 3-07, hay giữ 3-09 và gọn 3-07 trong một trang như phương án phụ ở trên?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: giới hạn của Monte Carlo có số ngay trên hình 3-01 và điểm kết (1,3 %) rõ, nhưng "sửa sớm được gì" (lượt bị cắt, phương sai) và vì sao không theo hướng đầy đủ vẫn không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: nay kể lại được trọn TD(0) bán gradient (bảng 3-05 đã sửa cột Monte Carlo và cột $\delta_t$), nhưng mục Kể lại còn chỗ hổng ở 3-03 và bước chiếu ở 3-07 chỉ có công thức. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng 3-03 → 3-04 thiếu hệ quả của hướng đầy đủ, 3-06 mở bằng khẳng định hội tụ chưa có điều kiện, 3-07 mở mà không nói trả lời câu gì, và hình 3-11 lộ đáp án. |
| Trực quan hóa | 8 | Mốc 8: hình 3-01, 3-03, mặt phẳng chiếu (nay có cung mức) và trục kéo về mang ý chính; còn 3-09 toàn chữ, cung "mức chuẩn μ" chưa có nghĩa, chưa vẽ so sánh hai hướng trung bình và so sánh phương sai. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: bảng chạy tay, $\mathbf A$, $\mathbf c$, $B$ và dòng $\mathbf Aw\ne\mathbf c$ nay đều có số; còn $r_\pi$, $T_\pi$ thiếu dòng thay số, $\tfrac74$ chưa gọi tên, tọa độ $(\tfrac67;-\tfrac{171}{35})$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mệnh đề Bellman chiếu có dòng chứng minh và hình, định lý có ý tưởng chứng minh kèm số; còn thiếu bước "gần nhất ⇔ trực giao theo $\mu$", bước chéo trội và mắt xích "gradient bằng 0 tại đáy" ở 3-06. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với một ý đã nêu (mục tiêu TD và lượt bị cắt ở 3-01, giữ mục tiêu ở 3-02, dữ liệu theo chính sách ở 3-08), LSTD dẫn thẳng từ $\mathbf Aw=\mathbf c$; góp ý còn lại chỉ là tinh chỉnh. |
