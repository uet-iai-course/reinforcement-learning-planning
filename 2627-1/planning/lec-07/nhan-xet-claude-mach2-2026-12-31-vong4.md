# Nhận xét của Claude CLI (thay Codex): mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 17 trang (L07-2-00, L07-2-01, L07-2-02, L07-2-03, L07-2-04, L07-2-05, L07-2-06, L07-2-07, L07-2-08, L07-2-09, L07-2-10, L07-2-11, L07-2-12, L07-2-13, L07-2-14, L07-2-15, L07-2-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Hàm giá trị tuyến tính và Monte Carlo gradient" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/2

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
# Nhận xét bản sửa: mạch 2 "Hàm giá trị tuyến tính và Monte Carlo gradient" (Bài 07)

Tôi đã đọc 17 ảnh trong `trang/`, cùng `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Tôi tính lại các số trên trang và thấy đều đúng:
- các xác suất chuyển, $\eta=(6;2)$, $\mu=(\tfrac34;\tfrac14)$;
- $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}$, 13,20, $\Sigma_\mu=\tfrac74$, $z_\mu=-\tfrac{24}{17}$, $w_{\mathrm{MC}}=-\tfrac{96}{119}$, mức đáy 6,46;
- $G_0=\tfrac74$ và bảy hàng chạy tay;
- $\kappa=\tfrac7{16}$, hai mũi tên $+\tfrac{284}{17}$ và $-\tfrac{192}{17}$, các mức 37,23 / 30,77, và $-\tfrac{144}{85}$.

Có đúng một chỗ sai: nhãn ở hình L07-2-08 ghi "6 lần Mát, 2 lần Nóng → tổng: −24/17". Tổng của 6 lần Mát và 2 lần Nóng tại $w=0$ là $6\cdot\tfrac{24}{17}+2\cdot(-\tfrac{84}{17})\cdot2=-\tfrac{192}{17}$. Con số $-\tfrac{24}{17}$ là trung bình mỗi bước, nên nhãn lệch một thừa số 8. L07-2-13 giờ ghi đúng "hướng cả lượt, 8 lần mỗi bước", nên hai trang mâu thuẫn với nhau trên mặt chữ.

---

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ của L07-2-00 … L07-2-16, cộng những gì mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Bảng tra của Bài 05–06 lưu một số cho mỗi ô. Vì vậy nó không dùng được khi có quá nhiều ô (Lunar Lander có 9 216 ô, sau 1 958 lượt mới ghé 20,6 %), và sửa ô này không giúp ô khác (L07-1-05).

Phần này thay bảng bằng hàm tuyến tính của đặc trưng, để một cập nhật lan sang trạng thái khác. Một hệ số chung không khớp được cả Mát lẫn Nóng, nên phần này chọn một thước đo: sai số giá trị, cân theo tỉ lệ bước ghé $\mu$. Phần này tìm đáy của thước đo đó ($w_{\mathrm{MC}}\approx-0{,}81$).

Tiếp theo là Monte Carlo gradient, lấy lợi tức thay cho giá trị chưa biết. Phần này chạy tay hai lượt, chứng minh $w$ tới đáy khi bước học thỏa Robbins–Monro, rồi kết thúc bằng giới hạn: phải chờ hết lượt (trung bình 8 bước), và lợi tức dàn rộng.

*Tôi kể được trọn phần này từ mặt trang.*

### 2. Các phương pháp và thuật toán

**Hàm tuyến tính, bảng tra, gộp trạng thái (L07-2-01, L07-2-02).**
- *Ý tưởng:* dự đoán là tổng của các đặc trưng cố định, mỗi đặc trưng nhân với một hệ số học được.
- Bảng tra là trường hợp mỗi trạng thái có một đặc trưng chỉ thị riêng. Gộp trạng thái là trường hợp nhiều trạng thái chung một hệ số. Hình ba cột cho thấy rõ cả hai là trường hợp riêng.
- Hai phi ví dụ ($2+w$ vi phạm "cố định khi học"; $\max(0;wx)$ không tuyến tính) kể lại được. *Đủ.*

**Khái quát hóa (L07-2-03).** Sửa $w$ ở Mát thì dự đoán ở Nóng đổi gấp đôi và đi xa giá trị thật. Với đặc trưng chỉ thị thì Nóng đứng yên.
- Giờ trang đã gọi $\tfrac74$ là "lợi tức trừ dự đoán". Muốn biết vì sao lợi tức là $\tfrac74$, tôi phải tự cộng thưởng của lượt 1 (in ở L07-1-07), hoặc chờ L07-2-08. Việc này làm được.
- Hình không ghi thừa số $x(\mathrm M)^\top x(\mathrm N)=2$ (và bằng 0 với chỉ thị). Tôi tự nối được hình với công thức, nhưng phải tự tính.

**Phân bố ghé và sai số giá trị (L07-2-04 → L07-2-06).**
- Mỗi bước hoặc là bước đầu, hoặc đến từ bước trước. Từ đó có hai phương trình, giải ra $\eta=(6;2)$ và $\mu=(\tfrac34;\tfrac14)$. Kể được.
- Số "1" mang ngoặc $h(\mathrm M)$, nhưng không chỗ nào nói $h$ là phân bố trạng thái đầu. Tôi đoán nghĩa này từ câu "bước đầu hoặc đến từ bước trước": **nghĩa của $h$ không rút ra được từ trang chiếu (L07-2-04, L07-2-12)**.
- Sai số giá trị tại $w=0$ là 7,60, tức lệch điển hình 2,76 đơn vị lợi tức. Kể được.
- L07-2-06 vẫn chỉ nói "cập nhật rơi theo $\mu$". Hai số 7,60 và 13,20 là giá trị của hai thước đo khác nhau, nên đặt cạnh nhau không kết luận được gì. Trang không nói cân sai thì hỏng gì. Tôi kể được *cái gì* được cân, nhưng *vì sao cân như vậy là đúng* thì phải lấy từ câu "gần $v_\pi$ nơi hay ghé" ở L07-1-06.

**Nghiệm cực tiểu (L07-2-07).** Đáy là nơi phần kéo về giá trị thật $z_\mu$ cân với $\Sigma_\mu w$. Tại $w=0$, Mát kéo $+\tfrac{18}{17}$ và Nóng kéo $-\tfrac{42}{17}$, nên đáy nằm bên trái.
- Dòng $z_\mu=\tfrac{3\cdot24-84\cdot2}{4\cdot17}$ cho phép tôi dựng lại $\tfrac{18}{17}$ và $\tfrac{42}{17}$.
- Hình không nói các mũi tên đo đại lượng gì.
- Dòng $\min\overline{\mathrm{VE}}$ chỉ có công thức. Số 6,46 có ở câu dưới và trong hình, nhưng không có dòng thay số.

**Monte Carlo gradient (L07-2-08 → L07-2-14).**
- *Ý tưởng:* giá trị thật chưa biết, nên lấy lợi tức quan sát được làm mục tiêu (lợi tức trung bình bằng giá trị thật). Mỗi bước đẩy hệ số chung theo hướng giảm bình phương sai số của mẫu đó.
- *Các bước bằng lời:*
  1. Đặt hệ số bằng 0.
  2. Mỗi lượt, sinh trọn lượt theo chính sách và bỏ lượt chưa kết thúc.
  3. Đi ngược từ cuối lượt để tính lợi tức của từng bước.
  4. Đi xuôi từng bước. Lấy lợi tức trừ dự đoán hiện tại để được sai số, rồi cộng vào hệ số tích "bước học × sai số × đặc trưng của trạng thái vừa ghé".
- *Vì sao giải được bài toán:*
  - Mỗi cập nhật là một bước gradient của bình phương sai số trên một mẫu (đẳng thức ở L07-2-08).
  - Mọi lần ghé đều được cập nhật, nên trung bình Mát góp 6 lần và Nóng 2 lần, đúng tỉ lệ $\mu$.
  - L07-2-13 cho thấy hướng trung bình mỗi lượt là $14(w_{\mathrm{MC}}-w)$, kéo $w$ về đáy từ hai phía.
- *Khác Monte Carlo dạng bảng:* sửa một hệ số chung thay vì một ô. Dạng bảng là trường hợp riêng với đặc trưng chỉ thị (L07-2-09, giờ là câu đầy đủ).
- *Lượt chạy tay (L07-2-10)* khớp listing. Câu mới "dự đoán nhảy tới đúng lợi tức" giúp tôi tự suy ra: dự đoán ở Nóng là $2w=-10$, nên $w=-5$. Hình quỹ đạo cho thấy $w$ dao động quanh $w_{\mathrm{MC}}$ chứ không dừng. L07-2-14 nối lại bằng câu "Bước học 1/4: hệ số cuối mọi lượt là −5".
- *Những chỗ tôi không kể được:*
  - **"tổng: −24/17" (L07-2-08).** Hình ghi "6 lần" và "2 lần" đi vào "cùng quy tắc", ra "tổng −24/17". Nhưng L07-2-13 nói hướng cả lượt (cũng 6 Mát, 2 Nóng) tại $w=0$ là $-\tfrac{192}{17}$, "8 lần mỗi bước". Tôi phải tự đoán −24/17 là trung bình mỗi bước. Tôi cũng phải tự nhận ra đó chính là mũi tên "tổng" ở L07-2-07, tức $-\tfrac12\nabla\overline{\mathrm{VE}}(0)$. Đây là câu nối then chốt: *trung bình các cập nhật mẫu bằng gradient của sai số giá trị*. **Câu này không rút ra được từ trang chiếu (L07-2-08).**
  - **Bước học nào thì dùng được (L07-2-11 → L07-2-12).** L07-2-11 dạy chọn một bước học *hằng*. Ngay sau đó, L07-2-12 đòi bước học *giảm* theo Robbins–Monro. Không trang nào nói hai việc này khớp với nhau thế nào (ví dụ cho $\kappa$ giảm theo lượt): **không rút ra được từ trang chiếu (L07-2-11)**.

**Chọn bước học theo $\kappa$ (L07-2-11).**
- Trang giờ đi đúng chiều "chọn trước $\kappa$, suy ra $\alpha$", và tên mệnh đề đã khớp với L07-2-03.
- Ví dụ duy nhất là $\kappa=\tfrac7{16}\Rightarrow\alpha=\tfrac14$. Nhưng $\tfrac7{16}$ chính là con số tính từ $\alpha=\tfrac14$ (đường $\kappa$ trong hình), nên tôi vẫn không biết gặp bài mới thì chọn $\kappa$ theo gì: **không rút ra được từ trang chiếu (L07-2-11)**.
- Câu "Vượt 1 thì sai số đổi dấu" thiếu chủ ngữ. Tôi đoán chủ ngữ là "phần sửa". Trang không nói Nóng đang đúng ở ngưỡng 1.

**Hội tụ (L07-2-12, L07-2-13).** Giả thiết đọc được, tên Robbins–Monro đã gắn với hai điều kiện. L07-2-13 giải thích từng điều kiện: tổng thứ nhất vô hạn để đi tới đáy, tổng thứ hai hữu hạn để nhiễu tắt. Hình trục số kể được.

**Lần ghé đầu (L07-2-15, L07-2-16).** Cùng công thức đáy, chỉ thay trọng số thành $(\tfrac12;\tfrac12)$. Kể được.

### 3. Các công thức chính

| Trang | Công thức | Kể lại các thành phần (chỉ từ mặt trang) |
|---|---|---|
| L07-2-01 | $\hat v=w^\top x(s)$, $\nabla_w\hat v=x(s)$ | $w_i$ là hệ số học, $x_i(s)$ là đặc trưng cố định, dự đoán là tổng các tích; gradient chính là đặc trưng. Đọc được. |
| L07-2-03 | $\alpha e\,x(s)^\top x(s')$ | Bước học × sai số × tích hai vector đặc trưng; có dòng chứng minh. Thiếu dòng thay số $\tfrac14\cdot\tfrac74\cdot(1\cdot2)=\tfrac78$; kết quả chỉ có trong hình. |
| L07-2-04 | hai phương trình $\eta$ | "1" là bước đầu ở Mát; mỗi số hạng còn lại là số bước ở một trạng thái nhân xác suất chuyển (cạnh tô vàng). $h$ chỉ có ký hiệu, chưa có nghĩa. |
| L07-2-05 | $\overline{\mathrm{VE}}=\sum_s\mu(s)[v_\pi-\hat v]^2$ | (1) tỉ lệ bước, (2) bình phương sai số; thay số ra 7,60, lấy căn ra 2,76. Đọc được. |
| L07-2-07 | $z_\mu-\Sigma_\mu w=0$ | $z_\mu$ là phần kéo về giá trị thật, $\Sigma_\mu w$ là phần dự đoán; có đường tính $z_\mu$. Các mũi tên trong hình không có tên đại lượng; dòng $\min$ không có thay số. |
| L07-2-08 | $w\leftarrow w+\alpha[G_t-\hat v]x(S_t)$ | (1) lợi tức làm mục tiêu, (2) dự đoán, hiệu của chúng là sai số, (3) đặc trưng quyết định sửa bao nhiêu; có đẳng thức gradient và dòng $G_0$. Nhãn "tổng −24/17" sai thừa số 8 so với "6 lần, 2 lần". |
| L07-2-11 | $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2$ | Mỗi số hạng có nghĩa. Ví dụ duy nhất lại cho đúng $\alpha$ đã dùng, nên không thấy quy tắc giúp chọn gì. |
| L07-2-12 | $\sum\alpha_k=\infty$, $\sum\alpha_k^2<\infty$ | Hiểu được nhờ L07-2-13. |
| L07-2-13 | $\Delta w_k=\alpha_k[(1)+\xi_k]$, $(1)=8\cdot\tfrac74(w_{\mathrm{MC}}-w)$ | (1) là hướng cả lượt, gấp 8 lần mỗi bước, chỉ về đáy; (2) là nhiễu trung bình 0; hình vẽ đúng hai mũi tên. Đọc được. |
| L07-2-14 | $\overline{\mathrm{VE}}(w_k)=(1)+(2)$ | (1) do đặc trưng, bằng 6,46; (2) do ước lượng, bằng 30,77 tại $w=-5$, mà $-5$ giờ được nói là hệ số cuối mọi lượt khi bước học $\tfrac14$. Đọc được. |
| L07-2-15 | $w=-\tfrac{144}{85}$ | Công thức đáy với trọng số đều. Đọc được. |

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-2-10: câu nói đủ cơ chế "nhảy tới −10, nên $w=-5$; bước học cố định không dừng" | **Một phần, tốt** | Câu "dự đoán nhảy tới đúng lợi tức" đủ để tự suy ra $w=-5$. Còn thiếu "$2w=-10$" và câu hệ quả "không dừng ở đáy". Cụm "bước cuối là −10" mơ hồ: nên ghi "lợi tức bước cuối". |
| L07-2-08 / L07-2-13: một đại lượng, một tên | **Một nửa** | L07-2-13 có "hướng cả lượt, 8 lần mỗi bước" và "mỗi lượt: 14(w_MC − w)", rất tốt. L07-2-08 vẫn ghi "tổng: −24/17" cạnh "6 lần, 2 lần", nên giờ sai rõ hơn. |
| L07-2-11: đổi chiều "chọn $\kappa$ trước", cảnh báo vượt 1, sửa hình | **Một phần** | Chiều câu đúng; tên mệnh đề khớp; có câu "vượt 1". Còn thiếu nghĩa của $\kappa$ ($1/\tau$) và một ví dụ khác $\tfrac7{16}$. Câu "vượt 1" thiếu chủ ngữ. Nhãn "1" vẫn đè lên đường $\kappa$, chưa có vạch trần. |
| L07-2-12: tên Robbins–Monro, $h$ bằng chữ, về trần ký hiệu | **Phần lớn** | Robbins–Monro có tên; bỏ $\mathcal S$, còn 4 ký hiệu nội dòng. $h$ vẫn chưa có nghĩa bằng chữ. |
| L07-2-04: nghĩa dưới ngoặc $h(\mathrm M)$ | **Chưa làm** | |
| L07-2-14: nhãn $w=-5$ là $w$ cuối mọi lượt; chữ "không chệch" | **Một phần, tốt** | Có câu "Bước học 1/4: hệ số cuối mọi lượt là −5". Chữ "không chệch" chưa có. |
| L07-2-03: gọi tên $\tfrac74$, ghi thừa số dưới thanh | **Một nửa** | "lợi tức trừ dự đoán" đã có. Hình vẫn trùng L07-1-08, chưa có thừa số. |
| L07-2-06: thanh theo đóng góp, câu hệ quả | **Chưa làm** | |
| L07-2-07: dòng $\min$ thay số, câu "phần kéo" | **Chưa làm** | Câu "đóng góp của Nóng" vẫn không nói đóng góp vào đại lượng nào. |
| L07-2-02: liên hệ Lunar Lander | **Chưa làm** | |
| L07-2-09: câu "trường hợp riêng" đầy đủ | **Đã làm** | |

Bản sửa xử lý gọn các câu nối ở L07-2-10, L07-2-12, L07-2-13 và L07-2-14. Những gì còn lại tập trung ở ba chỗ:
- nhãn L07-2-08;
- quy tắc chọn bước học ở L07-2-11 và cách nó khớp với Robbins–Monro;
- ba trang tính chất chưa đụng tới (L07-2-02, L07-2-06, L07-2-07).

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Dự đoán (mạch 2 → 3) | Điều khiển (mạch 4 → 5) |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07: xe đua, chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt ✓ | L07-4-02 ✓ |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, L07-4-03 ✓ |
| 4. Tính chất | L07-2-01 … 07 ✓ | L07-4-04 ✓ |
| 5. Ý tưởng, một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần, ngay sau listing | L07-2-10, 8 lượt bấm ✓ | L07-4-07 ✓ |
| 8. Cài đặt, không mã | L07-2-11 ✓ | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-07/12/13: điểm tới, điều kiện ✓; L07-2-14: phương sai ✓; chi phí L07-2-11 ✓. Chữ "chệch" chưa xuất hiện, chỉ có "lợi tức trung bình bằng giá trị thật". | L07-4-09 ✓ |
| 10. Cải tiến, bài tập | Câu hỏi L07-2-15, bài tập L07-2-16. TD(0): giới hạn "8 bước" (L07-3-01), dòng tô (L07-3-04), chạy tay cùng lượt (L07-3-05), $\mathbf Aw=\mathbf c$ (L07-3-06), tỉ số 1,3 % (L07-3-11) ✓ | Q-learning mạch 5, phản ví dụ L07-5-05/06, bộ ba L07-5-07, lời giải bài tổng hợp L07-5-11 ✓ |

Các giả thiết ở mạch 3–5 đúng như ghi chú yêu cầu:
- TD bán gradient hội tụ khi học theo chính sách, với $\mu$ của chính sách đang đánh giá;
- hướng TD không là gradient của $\overline{\mathrm{VE}}$;
- cận sai số chỉ cho bài toán liên tục;
- Q-learning bán gradient không có bảo đảm hội tụ chung.

**Các chỗ lệch trình tự trong mạch 2, tính vào Mạch dẫn dắt:**
1. **Bước 8 → bước 9 (L07-2-11 → L07-2-12).** Trang cài đặt dạy chọn bước học hằng, còn trang hội tụ đòi bước học giảm. Không có câu nào nối hai việc.
2. **Bước 4 dùng số của bước 5 (L07-2-03).** Cập nhật $\tfrac7{16}$ xuất hiện trước trang ý tưởng. Lỗi nhẹ, vì L07-1-08 đã báo trước và trang đã gọi được tên "lợi tức trừ dự đoán".
3. Chỗ lệch cũ "L07-2-10 dùng khái niệm của L07-2-11" đã nhẹ đi nhiều. Câu mới nói hệ quả ("dự đoán nhảy tới đúng lợi tức") thay cho khái niệm "phần sửa", nên tôi không tính nữa.

---

## Kiểm các yêu cầu chung

**Trang tiêu đề (L07-2-00).** Năm cụm, đều là kiến thức thu được ✓.

**Khung khái niệm**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Hàm tuyến tính | L07-2-01 ✓ | $d=1$ ✓ | $2+w$ ✓ | $\nabla=x$ ✓ | qua L07-1-09 |
| Chỉ thị, gộp | L07-2-02 ✓ | hình ✓ | $\max(0;wx)$ ✓ | "trường hợp riêng" ✓ | ✗ |
| Khái quát hóa | L07-2-03 ✓ | ✓ | khung chỉ thị ✓ | ✓ | ✗ |
| $\mu$ | L07-2-04 ✓ | ✓ | cân đều (L07-2-06) ✓ | ✓ | ✗ |
| $\overline{\mathrm{VE}}$ | L07-2-05 ✓ | 7,60 ✓ | L07-2-06 ✓ | L07-2-07, L07-2-14 ✓ | ✗ |

**"Trường hợp riêng".** Có ở L07-2-02 và L07-2-09, đều là câu đầy đủ ✓.

**Câu đủ nghĩa.**
- L07-2-11: "Vượt 1 thì sai số đổi dấu" thiếu chủ ngữ.
- L07-2-10: "bước cuối là −10" mơ hồ (cái gì là −10?).
- L07-2-07: "đóng góp của Nóng" không nói đóng góp vào đại lượng nào.

**Tên ở lần dùng đầu.**
- $h$ (L07-2-04, L07-2-12) chưa có nghĩa bằng chữ.
- "Monte Carlo gradient" được dùng trong mệnh đề ở L07-2-07, trước khi được giải thích ở L07-2-08/09. Tạm chấp nhận được, vì tên đã có ở tiêu đề mạch.
- Nit: tiêu đề L07-2-04 "Phân bố ghé theo lượt (on-policy distribution)" nên là "theo chính sách", để khớp với "học theo chính sách" ở mạch 3.

**Mật độ.**
- L07-2-11 khoảng 39 âm tiết, sát trần 40. Mọi thêm bớt ở trang này phải đổi chỗ.
- L07-2-13 khoảng 37 (trang có hình, trần 40).
- L07-2-12 về 4 ký hiệu nội dòng ✓.
- Cả bài đúng 72 trang (10 + 17 + 13 + 12 + 12 + 8), nên mọi đề xuất dưới đây sửa tại chỗ.

**Mã nội bộ, huy hiệu:** không có ✓. **Ranh giới với Bài 05–06:** chỉ nhắc lại ✓.

---

## Đề xuất theo trang (ưu tiên các chỗ "không rút ra được")

**1. L07-2-08: sửa nhãn và nói câu nối then chốt.**
- Trong hình, thay "6 lần / 2 lần" bằng "6/8 bước / 2/8 bước".
- Đổi hộp "tổng: −24/17" thành "trung bình mỗi bước ở w = 0: −24/17 = mũi tên tổng ở trang nghiệm cực tiểu". Nhãn trong hình dài hơn 5 âm tiết nên được tính; trang hiện khoảng 25 âm tiết, vẫn dưới trần.
- Có thể thêm dưới hộp một dòng KaTeX: $\mathbb E_\mu\bigl[(v_\pi-\hat v)\,x\bigr]=-\tfrac12\nabla\overline{\mathrm{VE}}$. Dòng này nằm trong hình nên không thêm công thức hiển thị. Sinh viên khi đó thấy ngay vì sao cập nhật trên mẫu, lấy trung bình, đi theo gradient của sai số giá trị. Đó cũng là lý do L07-2-13 nhân thêm 8.

**2. L07-2-11: cho $\kappa$ một nghĩa và một ví dụ không vòng tròn, rồi nối sang Robbins–Monro.** Viết lại phần chữ (khoảng 38 âm tiết):
- "Mỗi lượt $O(dT)$ phép tính, bộ nhớ $O(T)$."
- "Khái quát hóa với $s'=s$: một cập nhật sửa phần $\alpha\lVert x(s)\rVert^2$ sai số ở $s$; phần này quá 1 thì sai số đổi dấu."
- "Chọn $\kappa=1/\tau$: sửa xong sau khoảng $\tau$ lần ghé."
- "$\kappa$ giảm dần theo lượt thì bước học thỏa Robbins–Monro."

Hai dòng hiển thị:
- $\alpha=\kappa/\mathbb E_\mu\lVert x\rVert^2=\tfrac47\kappa$.
- $\kappa=\tfrac14\Rightarrow\alpha=\tfrac17$, Nóng sửa $\tfrac47$. Còn chạy tay: $\alpha=\tfrac14$ ứng với $\kappa=\tfrac7{16}$, Nóng sửa đúng 1.

Hình:
- Thêm vạch đỏ ngang ở mức 1, ghi "trần: sửa hết".
- Dời nhãn "1" lên đỉnh cột Nóng cho khỏi đè đường $\kappa$.
- Thêm cặp cột mờ cho $\alpha=\tfrac17$: Mát $\tfrac17$, Nóng $\tfrac47$, đều dưới trần.

**3. L07-2-10: hoàn chỉnh câu dưới hình.** "Nóng: $1/4\cdot2^2=1$, dự đoán $2w$ nhảy đúng tới lợi tức −10, nên $w=-5$ cuối mọi lượt. Bước học cố định không dừng ở đáy." Câu này khoảng 28 âm tiết; trang vẫn dưới 40. Nó cũng cho sẵn lý do để L07-2-12 đòi bước học giảm.

**4. L07-2-04 và L07-2-12: cho $h$ một cái tên.**
- L07-2-04: dưới ngoặc ghi "$h(\mathrm M)=1$: lượt bắt đầu ở Mát". Chữ nằm trong công thức hiển thị nên không tính âm tiết.
- L07-2-12: "lượt độc lập, cùng $\pi$ và cùng phân bố trạng thái đầu $h$, kết thúc với xác suất 1". Trang này không có hình, trần 50, hiện khoảng 30.

**5. L07-2-06: nêu hệ quả và một liên hệ thực tế.**
- Hình: chia mỗi thanh thành hai đoạn dài theo *đóng góp vào sai số*.
  - Thanh theo $\mu$: Mát 1,49, Nóng 6,10, tổng 7,60.
  - Thanh đều: Mát 1,00, Nóng 12,21, tổng 13,20.
  - Thấy ngay khi cân đều thì Nóng lấn át.
- Câu cuối: "Cân đều cho Nóng, chỉ 2 trong 8 bước, nửa trọng số: thước đo lệch khỏi nơi cập nhật thật sự rơi. Lunar Lander: 79,4 % ô chưa ghé; cân theo $\mu$ không tính sai số ở đó." Khoảng 35 âm tiết, cần rút câu đầu trang.
- Không nêu $-\tfrac{144}{85}$ ở đây, để giữ đáp án cho L07-2-15.

**6. L07-2-07: gọi tên mũi tên và thay số dòng cuối.**
- Trong hình, thêm nhãn trục mũi tên: "kéo của từng trạng thái, $\mu(s)\,v_\pi(s)\,x(s)$ tại w = 0".
- Dòng cuối của khối hiển thị: $\min\overline{\mathrm{VE}}=7{,}60-\bigl(\tfrac{24}{17}\bigr)^2\big/\tfrac74\approx7{,}60-1{,}14=6{,}46$.
- Câu dưới: "Tại $w=0$, kéo của Nóng thắng kéo của Mát, nên đáy ở $w<0$."

**7. L07-2-14: gọi đúng tên độ chệch.** "Lợi tức không chệch nhưng dàn rộng; chờ trung bình 8 bước:". Câu này cũng khớp với cột "độ chệch của mục tiêu" ở L07-3-10.

**8. L07-2-03: neo hình vào các thừa số của mệnh đề.** Dưới mỗi thanh ghi:
- Mát: "7/16 × x(M)ᵀx(M) = 7/16 × 1";
- Nóng, mức nóng: "7/16 × x(M)ᵀx(N) = 7/16 × 2";
- Nóng, chỉ thị: "x(M)ᵀx(N) = 0".

Hình khi đó khác hình câu hỏi ở L07-1-08 và đọc đúng công thức của trang.

**9. L07-2-02:** trong cột "Chỉ thị trạng thái", thêm nhãn "lưới Lunar Lander: 9 216 hệ số". Đây là liên hệ thực tế cho bảng tra, nối về L07-1-05.

**10. L07-2-09 (tinh chỉnh):** dòng 2.3 được tô mà không có chú giải. Đổi câu đầu thành "Dòng tô sửa hệ số chung $w$, thay cho một ô $V(S_t)$ của bảng." Như vậy cách tô giống quy ước "dòng tô khác …" của mạch 3–5.

---

## Điểm trừ

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L07-2-08 (đối chiếu L07-2-13) | Liên kết ví dụ–toán; Hiểu trực quan thuật toán | "6 lần, 2 lần → tổng −24/17" sai thừa số 8; câu nối "trung bình cập nhật = $-\tfrac12\nabla\overline{\mathrm{VE}}$" không có trên trang | Nhãn "6/8, 2/8 → trung bình mỗi bước"; dòng KaTeX trong hình |
| L07-2-11 | Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán | Ví dụ $\kappa=\tfrac7{16}$ lấy từ chính $\alpha=\tfrac14$; $\kappa$ không có nghĩa dùng được; câu "vượt 1" thiếu chủ ngữ; nhãn đè, chưa có vạch trần | $\kappa=1/\tau$, ví dụ $\kappa=\tfrac14\Rightarrow\alpha=\tfrac17$; vạch trần trong hình |
| L07-2-11 → L07-2-12 | Mạch dẫn dắt | Bước học hằng ở trang cài đặt, bước học giảm ở trang hội tụ, không có câu nối | "$\kappa$ giảm dần theo lượt thì thỏa Robbins–Monro"; câu hệ quả ở L07-2-10 |
| L07-2-06 | Ý đồ của mạch; Trực quan hóa | Lý do cân theo $\mu$ chỉ nhắc lại định nghĩa; hình không cho thấy đóng góp; không có liên hệ thực tế | Thanh chia theo đóng góp; câu hệ quả; Lunar Lander 79,4 % ô chưa ghé |
| L07-2-04, L07-2-12 | Ý đồ của mạch (tên ở lần dùng đầu) | $h$ chỉ có ký hiệu | Nghĩa dưới ngoặc; "phân bố trạng thái đầu $h$" |
| L07-2-07 | Liên kết ví dụ–toán | Mũi tên không có tên đại lượng; dòng $\min$ không thay số | Nhãn "kéo của từng trạng thái"; dòng $7{,}60-1{,}14$ |
| L07-2-10 | Hiểu trực quan thuật toán (tinh chỉnh) | Thiếu "$2w=-10$" và câu "không dừng ở đáy"; "bước cuối là −10" mơ hồ | Câu đề xuất 3 |
| L07-2-03 | Liên kết ví dụ–toán; Mạch dẫn dắt | Hình trùng L07-1-08, không có thừa số $x^\top x$; số $\tfrac74$ đến trước trang ý tưởng | Ghi thừa số dưới thanh |
| L07-2-02, L07-2-05 | Ý đồ của mạch (khung khái niệm) | Thiếu liên hệ thực tế cho chỉ thị/gộp và cho $\overline{\mathrm{VE}}$ | Nhãn Lunar Lander (đề xuất 5 và 9) |

---

## Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ".** Danh sách nhãn được phép không có nhãn này. Vì vậy các phi ví dụ ở L07-2-01, L07-2-02, L07-2-06 đứng không nhãn, và sinh viên khó nhận ra vai trò của chúng trong khung định nghĩa → ví dụ → phi ví dụ. Thầy có muốn thêm "Phi ví dụ:" vào danh sách không? Tôi không trừ điểm vì việc này.
2. **Hình lặp giữa L07-1-08 và L07-2-03.** Đề xuất 8 làm hai hình khác nhau ngay tại chỗ. Muốn bỏ hẳn chỗ lặp thì phải gộp câu hỏi của mạch 1 vào mạch 2, tức đổi khung mở đầu. Thầy muốn giữ chỗ lặp có chủ ý này không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và giới hạn kể lại được từ trang, nhưng lý do cân theo $\mu$ ở L07-2-06 vẫn yếu, $h$ chưa có nghĩa bằng chữ, và khung khái niệm thiếu liên hệ thực tế. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước và lượt chạy tay khớp nhau, câu −5 ở L07-2-10 đã tự suy được; còn hai chỗ không rút ra được là nhãn −24/17 (L07-2-08) và cách chọn $\kappa$ (L07-2-11). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đủ mười bước theo đúng thứ tự, các câu nối mới ở L07-2-13/14 tốt; còn chỗ chuyển từ bước học hằng (L07-2-11) sang bước học giảm (L07-2-12) thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: quỹ đạo $w$, hướng kéo, phân bố lợi tức và phân tách sai số đều được vẽ tốt; còn hình L07-2-06 chưa cho thấy đóng góp và hình L07-2-11 có nhãn đè, chưa có vạch trần. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: hầu hết công thức có dòng thay số và số hạng có nghĩa; còn nhãn L07-2-08 sai thừa số 8, mũi tên L07-2-07 không có tên đại lượng, và $\kappa$ chưa có nghĩa dùng được. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính (khái quát hóa, $\mu$, $w_{\mathrm{MC}}$, hội tụ, phân tách sai số, lần ghé đầu) đều có dòng chứng minh hoặc ý tưởng chứng minh kèm hình trên xe đua; các góp ý còn lại chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng 2.2–2.3 gắn với lợi tức không chệch, gradient bình phương sai số và trọng số $\mu$; còn cách chọn $\alpha_k$ ở L07-2-11 chưa gắn với điều kiện Robbins–Monro mà định lý đòi. |
