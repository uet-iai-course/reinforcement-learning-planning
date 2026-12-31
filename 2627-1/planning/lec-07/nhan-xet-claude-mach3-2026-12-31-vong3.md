# Nhận xét của Claude CLI (thay Codex): mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 13 trang (L07-3-00, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-05, L07-3-06, L07-3-07, L07-3-08, L07-3-09, L07-3-10, L07-3-11, L07-3-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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

*(Chỉ dựa vào ảnh và chữ trên 13 trang, cộng những gì mạch 1–2 đã dạy.)*

### 1. Ý đồ của phần này

Monte Carlo gradient ở mạch trước chỉ sửa $w$ khi lượt kết thúc. Lượt xe đua dài trung bình 8 bước, nên suốt thời gian đó $w$ đứng ở 0; lượt bị cắt thì bị bỏ hẳn (hình L07-3-01 ghi "$w=0$" dưới từng chuyển). Mạch này thay lợi tức bằng mục tiêu TD: phần thưởng vừa nhận cộng một nửa dự đoán ở trạng thái kế. Nhờ vậy $w$ được sửa ngay sau mỗi chuyển ($\tfrac12,\tfrac58,\tfrac98,-5$). Khi lấy đạo hàm, mục tiêu được coi như số cho trước, nên cập nhật gọi là bán gradient. Phần này đi từ ý tưởng, qua listing và chạy tay, tới câu hỏi "$w$ tiến về đâu". Câu trả lời là điểm cố định TD $w_{\mathrm{TD}}=-\tfrac{36}{35}$. Điểm này không trùng đáy $w_{\mathrm{MC}}$ của sai số giá trị và có sai số cao hơn khoảng 1,3 %. TD tới được điểm này khi dữ liệu sinh từ chính sách đang đánh giá.

**Không rút ra được từ trang chiếu:**
- L07-3-01, L07-3-05: sửa sớm thì *được gì*. Bảng chạy tay cho thấy cả hai thuật toán đều về $-5$ ở cuối mỗi lượt. Lợi ích "phương sai nhỏ" chỉ có một ô chữ "một chuyển" ở L07-3-10, không có con số hay hình nào. Sinh viên kể được "TD sửa sớm hơn" nhưng không kể được vì sao sửa sớm lại tốt hơn.
- L07-3-03: vì sao chọn bán gradient thay cho hướng giảm đầy đủ. Trang chỉ ghi "giữ dạng TD(0) của Bài 05", không nói hướng đầy đủ dẫn tới đâu.

### 2. Các phương pháp

**TD(0) bán gradient (L07-3-01 → L07-3-05)**
- *Ý tưởng:* thay lợi tức chưa biết bằng phần thưởng một bước cộng dự đoán đã chiết khấu ở trạng thái kế, rồi sửa $w$ ngay, coi mục tiêu như một số cố định.
- *Các bước bằng lời:*
  - Đặt hệ số bằng 0.
  - Đầu mỗi lượt, quan sát trạng thái đầu.
  - Ở mỗi bước, chọn hành động theo chính sách đang đánh giá, rồi nhận phần thưởng và trạng thái kế.
  - Lập mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu chỉ là phần thưởng. Nếu không, cộng thêm $\gamma$ lần dự đoán ở trạng thái kế; lượt bị cắt cũng làm như vậy nên vẫn có mục tiêu.
  - Lấy mục tiêu trừ dự đoán hiện tại để có sai số. Dịch hệ số theo đặc trưng của trạng thái hiện tại, một đoạn bằng bước học nhân sai số (giống Monte Carlo gradient).
  - Dừng lượt khi gặp trạng thái kết thúc hoặc đủ $L$ bước.
- *Vì sao giải được vấn đề:* mục tiêu có ngay sau một chuyển (L07-3-01). Lượt bị cắt vẫn dùng được (chú thích ở L07-3-04). Bảng L07-3-05 cho thấy mục tiêu ở hàng sau đã dùng $w$ vừa sửa: số $(2\cdot\tfrac58)$ được tô xanh.
- *Khác Monte Carlo gradient ở đâu:* các dòng tô ở L07-3-04. Không sinh cả lượt trước, mục tiêu là mục tiêu TD, và lượt dừng ở kết thúc hoặc ở bước $L$. Dòng cập nhật giữ nguyên.
- **Không rút ra được từ trang chiếu (L07-3-05):**
  - Cột "$w$ Monte Carlo, sửa khi hết lượt" ghi $\tfrac7{16},-\tfrac14,-\tfrac{15}{16}$ ngay hàng của từng chuyển. Đọc theo hàng, sinh viên dễ hiểu là Monte Carlo cũng đổi $w$ trong lượt, trái với hình L07-3-01 ("$w=0$" suốt lượt).
  - Cột $\delta_t$ không ghi dự đoán $\hat v(S_t)$ bị trừ. Sinh viên phải tự tính $\tfrac72=-\tfrac32-(-5)$, trong khi bảng của mạch 4–5 có ghi phép trừ.

**Hướng giảm đầy đủ của nửa bình phương sai số TD (phi ví dụ, L07-3-03)**
- Kể được nhờ hình đã có hệ số ×2, ×1, ×½ và dấu −, + trên cạnh. Bán gradient chỉ đi nhánh qua $\hat v(\mathrm{Nóng})$, cho $\tfrac14\cdot2=\tfrac12$. Hướng đầy đủ đi thêm nhánh qua mục tiêu, bớt $\tfrac14\cdot\tfrac12\cdot1=\tfrac18$, còn $\tfrac38$.
- **Không rút ra được từ trang chiếu:** nếu đi theo hướng đầy đủ ở mọi chuyển thì $w$ dừng ở đâu và có tốt hơn không.

**Điểm cố định TD (L07-3-06, L07-3-08)**
- Kể được: giữ $w$ cố định, lấy trung bình cập nhật theo tần suất ghé thì được $\mathbf c-\mathbf Aw$. Bảng hai trạng thái cho $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$. Nhờ L07-3-08, sinh viên hiểu $\mathbf c$ là hướng trung bình tại $w=0$ và $\mathbf A$ là độ dốc kéo về. Đây là chỗ cải thiện rõ so với lần trước.
- **Không rút ra được từ trang chiếu (L07-3-06):** câu "Tại $w_{\mathrm{MC}}$, $\mathbf Aw\ne\mathbf c$" không có con số. Sinh viên phải tự tính $-\tfrac98+\tfrac{35}{32}\cdot\tfrac{96}{119}\approx-0{,}24$.

**Toán tử Bellman chiếu (L07-3-07)**
- Kể được qua hình: mọi dự đoán nằm trên đường thẳng hướng $(1;2)$. Chiếu $v_\pi$ theo $\mu$ được điểm MC. Áp Bellman lên điểm TD thì ra khỏi đường, tới $(\tfrac67;-\tfrac{171}{35})$; chiếu lại thì về đúng điểm TD. Điểm MC thì "không trở lại". Dòng cuối trang nối điều kiện điểm cố định với $\mathbf c-\mathbf Aw=0$.
- **Không rút ra được từ trang chiếu:**
  - Vì sao "gần nhất theo $\mu$" tương đương với $\sum_s\mu(s)x(s)[u-\Phi w](s)=0$. Đây là bước giữa của dòng chứng minh, giống điều kiện đáy $z_\mu-\Sigma_\mu w=0$ ở L07-2-07, nhưng trang không nhắc.
  - Vì sao hai nét đứt "chiếu theo $\mu$" không vuông góc với đường thẳng.
  - Điểm cam trong ô phóng to có giá trị bao nhiêu.
  - $r_\pi$, $P_\pi$ của xe đua bằng bao nhiêu, và $(\tfrac67;-\tfrac{171}{35})$ được tính ra sao.
  - $\Phi$ là gì: chỉ đoán được qua cụm "dự đoán $\Phi w$".

**Hội tụ (L07-3-08, L07-3-09)**
- Kể được với một đặc trưng: $\mathbf A=\tfrac{35}{32}>0$, nên hướng trung bình kéo $w$ về $w_{\mathrm{TD}}$ từ hai phía ($+\tfrac{17}{16}$ tại $-2$, $-\tfrac98$ tại 0). Giả thiết "dữ liệu theo chính sách đang đánh giá" có trên trang.
- **Không rút ra được từ trang chiếu (L07-3-09):**
  - "Chéo trội" là gì, và vì sao chéo trội kéo theo xác định dương.
  - Không có số nào của xe đua để thấy các dấu và các tổng hàng, tổng cột.

**Cận sai số, LSTD (L07-3-10):** kể được. Cận $\tfrac1{1-\gamma}$ chỉ áp dụng cho nhiệm vụ tiếp diễn, không áp dụng cho xe đua. LSTD giải thẳng $\mathbf Aw=\mathbf c$ ước lượng từ dữ liệu.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| Cập nhật bán gradient (L07-3-02) | Mục tiêu (1) gồm thưởng cộng dự đoán kế đã chiết khấu; trừ dự đoán ở $S_t$ được sai số; nhân bước học và (2) $=x(S_t)$ để dịch $w$. Thay số: $Y_0=2$, $\delta_0=2$, $w=\tfrac12$. "Trực quan" nay đúng nghĩa ("được coi như"). | Không có. |
| $-\nabla\tfrac12\delta_1^2=\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38$ (L07-3-03) | Số hạng $-\gamma x(\mathrm M)$ là nhánh qua mục tiêu; hình ghi đủ hệ số. | Không có. Chỉ thiếu hệ quả (xem mục 2). |
| $w+\tfrac14(-10-2w)\cdot2=-5$ (L07-3-05) | Ở Nóng, bước học nhân bình phương đặc trưng bằng 1, nên sửa hết sai số. | Không có (đã học ở L07-2-10). |
| $\mathbb E[\delta_tx_t]=\mathbf c-\mathbf Aw$ (L07-3-06) | $\mathbf c$: trung bình thưởng nhân đặc trưng; $\mathbf A$: trung bình đặc trưng nhân (đặc trưng trừ $\gamma$ đặc trưng kế). Có bảng thay số. Nghĩa "giá trị tại 0" và "độ dốc" có ở L07-3-08. | Dòng "$\mathbf Aw\ne\mathbf c$ tại $w_{\mathrm{MC}}$" thiếu số. |
| $T_\pi v=r_\pi+\gamma P_\pi v$; $\Phi w=\Pi T_\pi(\Phi w)\iff\mathbf c-\mathbf Aw=0$ (L07-3-07) | $\Pi$ đưa một vector giá trị về đường thẳng các dự đoán; điểm cố định nghĩa là "Bellman rồi chiếu thì về chỗ cũ". | **Không rút ra được từ trang chiếu:** bước "gần nhất ⇔ vuông góc theo $\mu$"; $r_\pi=(\tfrac32;-\tfrac92)$ chính là cột $\mathbb E[R_{t+1}]$ ở L07-3-06 nhưng trang không nối; không có dòng thay số cho $T_\pi$. |
| $\mathbf c-\mathbf Aw=-\tfrac{35}{32}(w-w_{\mathrm{TD}})$ (L07-3-08) | Hướng trung bình tỉ lệ khoảng cách tới $w_{\mathrm{TD}}$ và ngược dấu; $\mathbf c$ đọc tại $w=0$, $\mathbf A$ là độ dốc. Hình khớp số. | Không có. |
| $\mathbf A=\Phi^\top B\Phi$; $\mathbf 1^\top B\ge0$ (L07-3-09) | $D$: đường chéo $\mu$; $\eta^\top-\eta^\top P_\pi=h^\top$ là cân bằng lần ghé ($h$ đã xuất hiện ở L07-2-04 dưới dạng $h(\mathrm M)$). | **Không rút ra được từ trang chiếu:** $B$ đo gì; "chéo trội ⇒ xác định dương"; không có số của xe đua. |
| Cận $\tfrac1{1-\gamma}$ (L07-3-10) | Hệ số nhân sai số nhỏ nhất, chỉ ở nhiệm vụ tiếp diễn. | Không thay $\gamma=\tfrac12$ (con số 2 chỉ xuất hiện ở phương án d của L07-3-11). |
| $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74(\dots)^2$ (L07-3-11) | Sai số tại TD bằng mức đáy cộng phần do lệch khỏi đáy (phân tích ở L07-2-14). | Không nói $\tfrac74=\Sigma_\mu$. |

**Các chỗ cần sửa trước hết:**
1. L07-3-03: lý do chọn bán gradient, nêu bằng một con số.
2. L07-3-05: đọc cột Monte Carlo đúng nghĩa "sửa khi hết lượt".
3. Lợi ích phương sai của mục tiêu TD: chưa có số, chưa có hình.
4. L07-3-07: bước "gần nhất ⇔ vuông góc theo $\mu$" và phép chiếu xiên.
5. L07-3-11: hình làm lộ đáp án.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Bản này | Đánh giá |
|---|---|---|---|
| 3-01 | Ghi giá trị $w$ dưới mỗi hàng của hình | Đã làm: hàng Monte Carlo ghi "$w=0$" ba lần và dưới ô $G$; hàng TD ghi $\tfrac12,\tfrac58,\tfrac98,-5$ | **Tốt.** Giới hạn hiện thành số ngay trên hình. |
| 3-01 | Nối hai câu thành một câu có hệ quả | Chưa làm | "Một lượt dài trung bình 8 bước." vẫn thiếu vế "nên…". Nhẹ, vì hình đã bù. |
| 3-02 | Sửa dòng "Trực quan." cho đúng nghĩa | "Mục tiêu chứa $w$ nhưng được coi như số cho trước." | **Tốt** |
| 3-03 | Ghi hệ số ×2, ×1, ×½ và dấu ± lên cạnh | Đã làm | **Tốt:** $\tfrac12$ và $-\tfrac18$ đọc được ngay từ hình. |
| 3-03 | Rút câu đầu thành "Chuyển thứ hai, từ $w=\tfrac12$." | Đã làm | **Tốt** |
| 3-03 | Lý do chọn bán gradient bằng số ($-\tfrac73$, sai số ≈ 10,5) | Thay bằng "giữ dạng TD(0) của Bài 05" | **Một phần:** có lý do định tính, chưa có cái giá của hướng đầy đủ. |
| 3-04 | "Các dòng tô khác MC-GRADIENT."; "▷ lượt bị cắt vẫn có mục tiêu" | Đã làm đúng nguyên văn | **Tốt.** Hết cụm cụt; chú thích nối với giới hạn ở 3-01. |
| 3-05 | Câu "mục tiêu dùng $w$ vừa sửa" | Có ở dòng dẫn; cột $Y_t$ ghi rõ $(x\cdot w)$, tô xanh | **Tốt** |
| 3-05 | Tô xám cột Monte Carlo | Chưa làm | Nay thành chỗ dễ hiểu sai (xem L07-3-05 bên dưới). |
| 3-06 | Câu mở "Nếu hội tụ…"; mệnh đề bằng chữ; dòng căn cứ có số $-0{,}24$ | Chưa làm | Vẫn khoảng 7 ký hiệu nội dòng; câu mở khẳng định hội tụ trước định lý. |
| 3-07 | Dòng chứng minh | Đã thêm dòng hiển thị cuối trang | **Một phần:** thiếu bước "gần nhất ⇔ vuông góc theo $\mu$". |
| 3-07 | "Nhắc lại:" cho toán tử Bellman | Đã làm | **Tốt** |
| 3-07 | Tách hai trang, hình bậc thang, ghi $-0{,}945$, nối $r_\pi$ với cột $\mathbb E[R]$ | Chưa làm | Trang vẫn vượt trần ký hiệu nội dòng và phần tử mới. |
| 3-08 | Ghi nghĩa của $\mathbf c$ (giá trị tại 0) và $\mathbf A$ (độ dốc) | Đã làm, bằng ba dòng công thức bên phải | **Tốt:** trả lời được "$\mathbf A$, $\mathbf c$ đo gì". |
| 3-08 | Vẽ thêm hướng trung bình Monte Carlo; "với một đặc trưng" | Chưa làm | — |
| 3-09 | Chuyển sang Phụ lục; bước chéo trội; thay số | Chưa làm | Không đổi so với lần trước. |
| 3-10 | "Xe đua có kết thúc: cận không áp dụng" | Đã làm | **Tốt** |
| 3-10 | Dòng liên hệ thực tế (Samuel); bỏ dòng LSTD | Chưa làm | Còn hai phần tử mới; khung khái niệm vẫn thiếu liên hệ thực tế. |
| 3-11 | Đặt hình vào ⟨bấm 1⟩; lời giải nói vì sao các phương án sai | Chưa làm (theo `mach.md`, hình không có ⟨bấm⟩) | Lỗi dễ sửa nhất vẫn còn. |
| 3-12 | Ghi số bài theo tệp bài tập | Chưa làm | L07-6-06 ghi bài 07.13 cho mạch 3; nên ghi ở đây như L07-5-10 đã làm. |

**Tóm lại:** vòng này làm tốt các sửa về hình và chữ: số trên hình 3-01, hệ số trên cạnh ở 3-03, chú thích listing ở 3-04, nghĩa của $\mathbf A$ và $\mathbf c$ ở 3-08, dòng chứng minh ở 3-07. Các sửa về cấu trúc vẫn chưa làm: tách 3-07, chuyển 3-09 sang Phụ lục, mật độ 3-06, lỗi lộ đáp án ở 3-11, cái giá của hướng đầy đủ ở 3-03.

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

### Vòng rút gọn của mạch 3

| Yêu cầu của tác giả | Trang | Kết quả |
|---|---|---|
| Giới hạn của Monte Carlo nêu bằng một con số | 3-01 | **Đạt:** "trung bình 8 bước"; hình nay mang số. |
| Ý tưởng kèm một cập nhật tính tay | 3-01, 3-02 | Đạt |
| Phi ví dụ của bán gradient | 3-03 | Đạt về định nghĩa; thiếu hệ quả. |
| Chỗ thay đổi | 3-04 | Đạt (dòng tô, chú thích đủ nghĩa) |
| Chạy tay trên cùng lượt | 3-05 | Đạt, hiện dần 8 lượt bấm; cột Monte Carlo dễ hiểu sai. |
| Điểm cố định TD, $\mathbf A\mathbf w=\mathbf c$ | 3-06, 3-07 | Đạt; dòng chứng minh ở 3-07 còn thiếu một bước. |
| Tỉ số $\overline{\mathrm{VE}}$ | 3-11 | Chỉ có trong lời giải của "Câu hỏi:", và hình làm lộ đáp án. |
| Đánh giá: hội tụ, chệch–phương sai, chi phí | 3-08 → 3-10 | Đạt về nội dung; phương sai không có số. |
| Câu hỏi; bài tập không lời giải trên trang | 3-11, 3-12 | Đạt |

### Ranh giới với Bài 05–06 và giả thiết: đạt
- Mục tiêu TD dạng bảng chỉ được nhắc lại (L07-3-01, "Nhắc lại:"). Toán tử Bellman cũng có nhãn "Nhắc lại:" (L07-3-07).
- Hội tụ cần dữ liệu theo chính sách đang đánh giá (L07-3-08), và $\mu$ sinh từ chính $P_\pi$ (L07-3-09).
- Hướng TD không là gradient của $\overline{\mathrm{VE}}$ (L07-3-06).
- Cận $\tfrac1{1-\gamma}$ chỉ ở nhiệm vụ tiếp diễn; trang ghi rõ xe đua không áp dụng (L07-3-10).
- Chỗ nhỏ còn lại: câu mở L07-3-06 "Khi bước học giảm dần, $w$ tới chỗ trung bình bằng 0" khẳng định hội tụ trước định lý ở L07-3-08. Mạch 5 lại cho thấy cùng dạng cập nhật có thể phân kỳ.

### Các chỗ lệch trình tự (điểm trừ "Mạch dẫn dắt")
1. **3-03 → 3-04:** phi ví dụ nay có một lý do ("giữ dạng TD(0) của Bài 05"), nhưng không nói cái giá của hướng đầy đủ. Sinh viên sang listing mà vẫn chưa thấy bán gradient là lựa chọn tốt hơn, chứ không chỉ là lựa chọn quen thuộc.
2. **3-06 → 3-07:** L07-3-07 mở thẳng bằng toán tử Bellman. Trang không nói nó trả lời câu gì (vì sao $w_{\mathrm{TD}}$ được gọi là "điểm cố định", và điểm ấy nằm đâu so với $v_\pi$).
3. **3-11:** tỉ số $\overline{\mathrm{VE}}$ là kết quả chính của cải tiến nhưng chỉ có trong lời giải. Hình parabol với nhãn "tăng 1,3 %" hiện cùng đề (theo `mach.md`), nên lộ đáp án b.

---

## Khung khái niệm và yêu cầu chung

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Cập nhật bán gradient | 3-02 | 3-02 ($w=\tfrac12$) | 3-03 (hướng đầy đủ, vi phạm đúng thuộc tính "giữ mục tiêu") | 3-04 (dạng bảng là trường hợp riêng), 3-06, 3-08 | **Thiếu** |
| Điểm cố định TD | 3-06 (qua mệnh đề, không có nhãn "Định nghĩa.") | $-\tfrac{36}{35}$ | $w_{\mathrm{MC}}$ | 3-08, 3-10, 3-11 | **Thiếu** (LSTD là phương pháp, không phải ứng dụng) |
| Toán tử Bellman chiếu | 3-07 (bằng lời) | Hình 3-07 | Điểm MC "không trở lại" | Mệnh đề kèm dòng chứng minh | **Thiếu** |

Yêu cầu chung:
- **Trường hợp riêng:** "TD(0) dạng bảng là trường hợp riêng với đặc trưng chỉ thị" có ở L07-3-00 và L07-3-04, đạt. Còn thiếu hệ quả đáng nói nhất của quan hệ này. Với đặc trưng chỉ thị, $v_\pi$ nằm trong lớp hàm, phép chiếu không làm gì, nên điểm TD trùng điểm MC. Hệ quả này cũng cho biết khi nào phương án a ở L07-3-11 đúng.
- **Cụm cụt hoặc thiếu bối cảnh:**
  - "Một lượt dài trung bình 8 bước." (L07-3-01) chưa nói hệ quả.
  - "$w$ tới chỗ trung bình bằng 0" (L07-3-06) thiếu chủ ngữ "cập nhật trung bình".
- **Nhãn:** "Trực quan." ở L07-3-06 thực ra mở đầu một lập luận. Nhãn "Nhận xét." hợp hơn.
- **Tên ở lần dùng đầu:**
  - "Chéo trội" (L07-3-09) chưa giải thích.
  - $\Phi$ (L07-3-07) chưa định nghĩa.
  - "Hầu chắc chắn" (L07-3-08) khác cách nói "với xác suất 1" ở L07-2-12; nên thống nhất một cách.
- **Mật độ** (đếm tay; tác giả nên chạy `deck_lint.py`):
  - L07-3-06: khoảng 7 ký hiệu nội dòng.
  - L07-3-07: khoảng 8 ký hiệu nội dòng, ít nhất hai phần tử mới ($\Pi$ và toán tử $\Pi T_\pi$ cùng mệnh đề).
  - L07-3-08: 5 ký hiệu nội dòng.
  - L07-3-09: khoảng 6 ký hiệu nội dòng.
  - L07-3-10: hai phần tử mới (cận và LSTD).

---

## Vấn đề và đề xuất theo trang

### L07-3-01
Nối hai câu: "Một lượt dài trung bình 8 bước, nên Monte Carlo gradient chờ chừng ấy bước mới sửa $w$, và bỏ lượt bị cắt." Hình giữ nguyên, đã tốt.

### L07-3-03 (sửa trước hết)
- Thay câu "Hướng $\tfrac38$ lấy đạo hàm qua cả mục tiêu." bằng câu nêu cái giá của hướng này: "Theo hướng này ở mọi chuyển, $w$ dừng ở $-\tfrac73$, sai số giá trị ≈ 10,5; bán gradient: 6,55."
  - Tôi đã tính lại. Điểm dừng là $\mathbb E[R(x-\gamma x')]/\mathbb E[(x-\gamma x')^2]=-\tfrac{63}{32}\big/\tfrac{27}{32}=-\tfrac73$, kỳ vọng lấy theo từng chuyển với trọng số $\mu$.
  - Sai số giá trị: $6{,}460+\tfrac74(-\tfrac73+\tfrac{96}{119})^2\approx10{,}54$.
- Làm rõ câu "giữ dạng TD(0) của Bài 05": "Với đặc trưng chỉ thị, bán gradient chỉ sửa ô $S_t$, đúng TD(0) dạng bảng; hướng đầy đủ sửa cả ô $S_{t+1}$." Câu này gắn phi ví dụ với quan hệ "trường hợp riêng".

### L07-3-05
- Chỗ dễ hiểu sai: cột Monte Carlo ghi $\tfrac7{16},-\tfrac14,-\tfrac{15}{16}$ trên hàng của từng chuyển, trong khi hình 3-01 ghi "$w=0$" suốt lượt. Có hai cách sửa:
  - (a) Ghi $w$ Monte Carlo *trong lượt* là $0,0,0$ ở lượt 1 và $-5,-5$ ở lượt 2, ô cuối lượt ghi $-5$. Chuyển chuỗi $\tfrac7{16}\to-\tfrac14\to-\tfrac{15}{16}\to-5$ thành chú thích nhỏ "bốn lần sửa sau khi hết lượt". Cách này khớp hình 3-01 và làm nổi bật đúng ý "TD đổi $w$ trong lượt".
  - (b) Giữ số, tô xám chữ nghiêng ba hàng đầu mỗi lượt, đổi tiêu đề thành "$w$ Monte Carlo, các lần sửa sau khi hết lượt".
- Ghi phép trừ trong cột $\delta_t$, như bảng của mạch 4–5: "$2-0$", "$\tfrac54-1$", "$\tfrac{21}8-\tfrac58$", … Phần dự đoán tô xanh như trong cột $Y_t$.

### Lợi ích phương sai (đề xuất hình, đặt ở L07-3-10, thay dòng LSTD)
- Hình hai dải điểm trên cùng một trục, tại Mát:
  - Dải trên: lợi tức Monte Carlo trải từ $-3$ đến gần 4, lấy lại từ histogram ở L07-2-14.
  - Dải dưới: mục tiêu TD tại $w_{\mathrm{TD}}$ chỉ có ba giá trị: $0{,}49$ (xác suất ½, chậm về Mát), $0{,}97$ (¼, nhanh sang Nóng), $1{,}49$ (¼, nhanh về Mát).
  - Hai vạch dọc: trung bình mục tiêu TD $\tfrac67$ và $v_\pi(\mathrm{Mát})=\tfrac{24}{17}\approx1{,}41$.
  - Chú thích: "TD: hẹp nhưng lệch; Monte Carlo: đúng tâm nhưng rộng."
- Con số $\tfrac67$ trùng tọa độ Mát của điểm Bellman ở hình L07-3-07, nên hình này nối luôn hai trang.
- Kết quả: hàng "độ chệch / nguồn phương sai" của bảng có hình mang số, và sinh viên kể được sửa sớm thì được gì.

### L07-3-06
- Câu mở: "Nếu hội tụ, tham số dừng ở chỗ cập nhật trung bình bằng 0."
- Mệnh đề: "Trạng thái theo $\mu$:". Đưa $x_t=x(s)$ vào tiêu đề cột của bảng.
- Dòng cuối: "Nhận xét. Tại $w_{\mathrm{MC}}$, $\mathbf c-\mathbf Aw\approx-0{,}24\ne0$: hướng TD trung bình không là gradient của $\overline{\mathrm{VE}}$." Số chính xác là $-\tfrac{33}{136}$.
- Sau các sửa này, trang còn khoảng 4 ký hiệu nội dòng.

### L07-3-07 (tách hai trang, xem phương án trang)
- **3-07a "Chiếu theo phân bố ghé":**
  - Câu: "$\Phi w$ là vector dự đoán $(w;2w)$. $\Pi u$ là điểm trên đường gần $u$ nhất theo sai số cân $\mu$; $\Pi v_\pi=\Phi w_{\mathrm{MC}}$."
  - Hình: lớp 1 hiện có. Vẽ thêm elip mức của khoảng cách cân $\mu$ quanh $v_\pi$, tiếp xúc đường thẳng tại điểm MC. Chú thích: "Mát nặng gấp ba Nóng, nên phép chiếu xiên, không vuông góc theo thước." Elip giải thích ngay vì sao nét đứt không vuông góc.
  - Một dòng nối với mạch 2: "Gần nhất ⇔ $\sum_s\mu(s)x(s)[u-\Phi w](s)=0$, như đáy của sai số giá trị ở mạch 2."
- **3-07b "Điểm cố định của $\Pi T_\pi$":**
  - "Nhắc lại:" $T_\pi$, kèm "$r_\pi=(\tfrac32;-\tfrac92)$: cột $\mathbb E[R_{t+1}]$ của trang trước".
  - Dòng thay số: $T_\pi(\Phi w_{\mathrm{TD}})(\mathrm{Mát})=\tfrac32+\tfrac12(\tfrac34\cdot w_{\mathrm{TD}}+\tfrac14\cdot2w_{\mathrm{TD}})=\tfrac67$.
  - Mệnh đề kèm dòng chứng minh hiện có.
  - Hình: lớp 2 hiện có. Ghi $-0{,}945$ cho điểm cam trong ô phóng to, hoặc thay ô phóng to bằng hình bậc thang: $-0{,}807\to-0{,}945\to-0{,}997\to\dots\to-1{,}029$, mỗi lần áp, khoảng cách còn $\tfrac38$.
- Câu mở 3-07b, để nối với 3-06: "Tên 'điểm cố định': áp Bellman rồi chiếu, $\Phi w_{\mathrm{TD}}$ về đúng chỗ cũ."

### L07-3-08
- Hình: thêm nét đứt màu khác cho hướng trung bình Monte Carlo $z_\mu-\Sigma_\mu w=\tfrac74(w_{\mathrm{MC}}-w)$. Đường này qua 0 tại $-0{,}807$ và bằng $-\tfrac{24}{17}$ tại $w=0$, đặt cạnh mũi tên $-\tfrac98$ của TD. Ghi "$-0{,}24$" cho hướng TD tại $w_{\mathrm{MC}}$. Chú thích: "Hai hướng trung bình qua 0 ở hai điểm khác nhau." Đây là hình cho câu "không là gradient của $\overline{\mathrm{VE}}$".
- "với $d=1$ là $\mathbf A>0$" → "với một đặc trưng, $\mathbf A$ là số dương". Trang còn 4 ký hiệu nội dòng.
- Thống nhất "hầu chắc chắn" với "với xác suất 1" của L07-2-12.

### L07-3-09 (chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo")
Ở Phụ lục, bổ sung:
- Bước còn thiếu: "Ma trận đối xứng có chéo dương, ngoài chéo không dương và mỗi tổng hàng dương thì xác định dương (chéo trội). Đặc trưng độc lập nên $\Phi w\ne0$ khi $w\ne0$."
- Dòng thay số, nối với bảng ở L07-3-06:
  - $B=\begin{pmatrix}\tfrac{15}{32}&-\tfrac3{32}\\-\tfrac1{32}&\tfrac7{32}\end{pmatrix}$;
  - tổng hàng $(\tfrac{12}{32};\tfrac6{32})$, tổng cột $(\tfrac{14}{32};\tfrac4{32})$;
  - $\Phi^\top B\Phi=\tfrac{15-6-2+28}{32}=\tfrac{35}{32}$.

### L07-3-10
- Bỏ dòng LSTD (đưa vào ghi chú bài giảng) để trang còn một phần tử mới. Chỗ trống dùng cho hình phương sai ở trên và một dòng liên hệ thực tế: "Samuel (1959), cờ đam: giá trị một thế cờ được kéo về dự đoán ở thế cờ sau, một dạng mục tiêu TD." Nguồn đã có ở L07-1-09 và "Tài liệu tham khảo".
- Thay số vào cận: "$\tfrac1{1-\gamma}=2$ khi $\gamma=\tfrac12$."

### L07-3-11
- Đặt hình parabol vào ⟨bấm 1⟩ cùng lời giải.
- Lời giải: "b. c không thể vì $w_{\mathrm{MC}}$ là đáy; a chỉ đúng khi $v_\pi$ nằm trong lớp hàm, vd. đặc trưng chỉ thị; d: cận chỉ cho nhiệm vụ tiếp diễn."
- Dưới công thức ghi "$\tfrac74=\Sigma_\mu$, như trang giới hạn Monte Carlo".

### L07-3-12
Ghi "Bài tập 07.13 của tệp bài tập", như L07-5-10 đã làm. Nội dung đề đạt.

---

## Phương án trang

Đếm theo `cac-mach-khac.md` và mạch này: 10 + 17 + 13 + 12 + 12 + 8 = 72 trang, đúng trần.

| Thay đổi | Số trang phần giảng |
|---|---|
| L07-3-09 chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo" (không tính trần) | −1 |
| L07-3-07 tách thành 3-07a và 3-07b | +1 |

Tổng vẫn 72 trang, 6 mạch, cộng Phụ lục. Hình phương sai thay dòng LSTD trong L07-3-10; mọi đề xuất khác chỉ sửa trong trang hiện có.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Hai câu hỏi làm rõ, không ảnh hưởng điểm:
1. Con số $-\tfrac73$ (sai số ≈ 10,5) của hướng giảm đầy đủ, đề xuất cho L07-3-03, có lẽ chưa có trong ghi chú bài giảng. Nếu đưa lên mặt trang, tác giả có muốn thêm một đoạn ngắn vào ghi chú (Sutton–Barto §11.5, gradient phần dư ngây thơ) cho khớp không?
2. Ba giá trị mục tiêu TD tại Mát ($0{,}49$; $0{,}97$; $1{,}49$, trung bình $\tfrac67$), đề xuất cho hình phương sai, tính tại $w_{\mathrm{TD}}$. Tác giả muốn tính tại $w_{\mathrm{TD}}$ (để nối với hình Bellman ở 3-07) hay tại $w=0$ (đơn giản hơn: $1;\,2;\,2$)?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: giới hạn của Monte Carlo nay có số ngay trên hình 3-01 và điểm kết (1,3 %) rõ; nhưng sửa sớm được gì (phương sai) và vì sao chọn bán gradient chứ không theo hướng đầy đủ vẫn không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước bằng lời khớp listing và bảng chạy tay, chú thích lượt bị cắt đủ nghĩa; còn cột Monte Carlo ở 3-05 dễ hiểu sai và bước "gần nhất ⇔ vuông góc theo $\mu$" ở 3-07 chỉ có công thức. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng 3-03 → 3-04 chưa nêu cái giá của hướng đầy đủ, 3-07 mở mà không nói trả lời câu gì, và hình 3-11 lộ đáp án. |
| Trực quan hóa | 8 | Mốc 8: hình 3-01 có số, hình hai nhánh ở 3-03 có hệ số, mặt phẳng chiếu và trục kéo về mang ý chính; còn 3-09 toàn chữ, phép chiếu xiên không giải thích, chưa vẽ so sánh hai hướng trung bình và so sánh phương sai. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $\mathbf A$, $\mathbf c$ nay có nghĩa bằng số (giá trị tại 0, độ dốc), cột $Y_t$ ghi rõ $x\cdot w$; còn $r_\pi$, $T_\pi$ thiếu dòng thay số, $B$ không có số, $\tfrac74$ chưa gọi tên. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mệnh đề Bellman chiếu nay có dòng chứng minh và hình; còn thiếu bước đặc trưng hóa $\Pi$, bước chéo trội ở 3-09, và hệ quả bằng số của phi ví dụ ở 3-03. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với một ý đã nêu (mục tiêu TD ở 3-01, giữ mục tiêu ở 3-02, lượt bị cắt ở 3-01, dữ liệu theo chính sách ở 3-08), và LSTD được dẫn thẳng từ $\mathbf Aw=\mathbf c$; góp ý còn lại chỉ là tinh chỉnh. |
