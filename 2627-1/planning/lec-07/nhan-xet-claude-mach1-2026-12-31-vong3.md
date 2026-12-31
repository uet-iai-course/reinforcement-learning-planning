# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 07", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 10 trang (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-09, L07-1-08, L07-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 07" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-09, L07-1-08, L07-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc đủ 10 ảnh trong `trang/`, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Có ba trang mà hình trong ảnh mới hơn phần mô tả hình trong `mach.md`: L07-1-04 (nhãn mũi tên dọc), L07-1-05 (phép nhân 3·4⁵·3, ô "dùng chung w") và L07-1-06 (đã có hình). Báo cáo đọc theo ảnh.

# Báo cáo góp ý (lần 3): Bài 07 · Mạch 1 (Mở đầu), L07-1-01 đến L07-1-10

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 10 trang, cùng những gì các bài trước đã dạy.)*

### 1. Ý đồ của phần này

Ở Bài 05–06, Monte Carlo và TD mỗi lần chỉ sửa một ô $V(s)$; Sarsa và Q-learning mỗi lần chỉ sửa một ô $Q(s,a)$ (L07-1-02). Bảng tra lưu một số cho mỗi trạng thái hay mỗi cặp. Lunar Lander có biến liên tục, phải chia lưới thành 9 216 ô. Sau 1 958 lượt chỉ 20,6 % số ô được ghé, và sửa một ô thì ô kề vẫn giữ nguyên. Vì vậy bảng vừa quá lớn, vừa không suy ra được gì cho ô chưa gặp (L07-1-05). Xấp xỉ hàm dùng ít tham số, các trạng thái dùng chung tham số, nên một cập nhật lan sang trạng thái khác.

Phần này đi theo thứ tự sau:
- giới hạn của bảng tra;
- hai bài toán: dự đoán bằng $\hat v(s,w)$, điều khiển bằng $\hat q(s,a,w)$ để so hai hành động mà không cần mô hình (L07-1-06);
- ví dụ xe đua với một tham số $w$ (L07-1-07);
- ứng dụng (L07-1-09);
- tính chất "cập nhật lan" và mặt trái của nó: Nóng bị đẩy ra xa giá trị thật (L07-1-08);
- câu hỏi trung tâm (L07-1-10).

Những chỗ không kể lại được:
- Trong "3·4⁵·3 = 9 216 ô", biến nào chia 3 mức, biến nào chia 4 mức: **không rút ra được từ trang chiếu (L07-1-05)**. Chỗ này nhỏ: sinh viên vẫn hiểu đây là tích số mức chia của các biến.
- Bảng tra là "trường hợp riêng" của cái gì. Trang định nghĩa xấp xỉ hàm là "ít tham số hơn trạng thái", ngay sau lại nói bảng tra (số tham số *bằng* số trạng thái) là trường hợp riêng. Đọc theo nghĩa đen thì bảng tra vi phạm chính định nghĩa vừa nêu. Lớp tổng quát chứa cả hai, tức hàm có tham số, không được gọi tên: **không rút ra được từ trang chiếu (L07-1-05)**.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại được | Không rút ra được |
|---|---|---|
| **Cập nhật dạng bảng** (nhắc lại, L07-1-02) | Ý tưởng: dời giá trị cũ của một ô một phần về phía mục tiêu. Các bước: lập mục tiêu (Monte Carlo dùng lợi tức; TD dùng thưởng cộng giá trị kế đã chiết khấu), lấy mục tiêu trừ giá trị cũ, nhân với một hệ số, cộng vào ô. Mỗi lần chỉ ô đó đổi. | $\alpha$ là gì và vì sao chỉ dời "một phần": **không rút ra được từ trang chiếu (L07-1-02)**. "Bước học" thuộc danh sách được nhắc lại, nhưng trang chưa có nhãn. |
| **Xấp xỉ hàm dùng chung tham số** (L07-1-05, 1-07, 1-08) | Ý tưởng: dự đoán mọi trạng thái từ cùng một $w$, ở đây là $w$ nhân mức nóng. Các bước: chọn đặc trưng trước, học $w$ từ lượt. Khi $w$ đổi, mọi dự đoán đổi theo tỉ lệ đặc trưng: Mát tăng $\tfrac7{16}$ thì Nóng tăng $\tfrac78$. Giải được vấn đề vì trạng thái chưa ghé cũng được cập nhật. Khác bảng tra ở chỗ ô kề cũng đổi. Mặt trái có hai: ở Nóng, cập nhật đẩy dự đoán ra xa giá trị thật $-\tfrac{84}{17}$ (hình mới ở L07-1-08 cho thấy rõ); và $w$, $2w$ luôn cùng dấu nên không khớp được cả hai giá trị thật. | Khung phải của L07-1-08 ghi "chỉ thị" và "$w_1$". Sinh viên chưa biết "chỉ thị" là bảng tra (đến L07-2-02 mới định nghĩa), chỉ đoán được qua lời giải "a đúng với bảng tra": **không rút ra được từ trang chiếu (L07-1-08)**. |
| **Điều khiển với $\hat q$** (L07-1-06) | Ý tưởng: lưu giá trị có tham số cho từng cặp, nhờ đó so trực tiếp hai hành động ở Mát. Các bước: tính $\hat q$ chậm và $\hat q$ nhanh, so hai số rồi chọn hành động lớn hơn. Khác $\hat v$ ở chỗ $\hat v$ "cần mô hình". | Vì sao $\hat v$ cần mô hình. Hình đặt ô $\hat v$ ngay sau Mát, rồi tách nhánh tới trạng thái kế có dấu "?", nhưng trang này không chú giải "?" (chú giải có ở L07-1-07, trang sau). Hình cũng không cho thấy $\hat v$ được đánh giá ở *trạng thái kế* rồi lấy trung bình theo xác suất chuyển. Sinh viên phải tự đoán: **không rút ra được từ trang chiếu (L07-1-06)**. |
| **Bốn thuật toán trên sơ đồ** (L07-1-04) | Biết thứ tự (Monte Carlo gradient → TD(0) bán gradient → Sarsa bán gradient → Q-learning bán gradient), thuật toán nào theo chính sách, thuật toán nào khác chính sách, và mục tiêu dưới mỗi khối. | Nghĩa của "bán gradient", "cân theo lần ghé", "đích tham lam": **không rút ra được từ trang chiếu (L07-1-04)**. |
| **Mục tiêu học tập** (L07-1-03) | Năm việc sinh viên sẽ làm được. | Nghĩa của "sai số giá trị", "điểm cố định TD", "bộ ba bất ổn": **không rút ra được từ trang chiếu (L07-1-03)**. |

### 3. Các công thức chính

- **Cập nhật dạng bảng (L07-1-02).** Kể lại được gần đủ: $V(s)$ là ô đang sửa; $Y$ màu tím là mục tiêu; (1) là mục tiêu trừ giá trị cũ; $G_t$ là lợi tức; (2) là thưởng $R_{t+1}$ (cam) cộng giá trị kế $V(S_{t+1})$ (xanh lục), chiết khấu bằng $\gamma$ (xanh dương). Chú giải màu đã khớp. Riêng $\alpha$: **không rút ra được từ trang chiếu (L07-1-02)**.
- **$\hat v(s,w)=w\,x(s)$ (L07-1-07).** Kể lại đủ: $w$ là tham số chung; $x$ là mức nóng (1, 2, 0); tại $w=0$ cả hai dự đoán bằng 0; giá trị thật $\tfrac{24}{17}$, $-\tfrac{84}{17}$ lấy từ Bài 04; câu "cùng dấu" cho biết vì sao không khớp được.
- **Cập nhật lan $2w:\ 0\to\tfrac78$ (L07-1-08).** Kể lại đủ ở khung trái: số $\tfrac7{16}$ là giả thiết, Nóng tăng gấp đôi; mũi tên đứt "hướng tới giá trị thật" cho thấy Mát được đẩy "về $\tfrac{24}{17}$", còn Nóng bị đẩy "xa $-\tfrac{84}{17}$". Khung phải vướng chữ "chỉ thị" và $w_1$ như đã nêu.
- **$3\cdot4^5\cdot3=9\,216$ (L07-1-05).** Kể được là tích số mức chia, không kể được của biến nào (nhỏ).
- **"9 216 ô bằng 156 hệ số" (L07-1-09).** Số 156 không có đường tính: **không rút ra được từ trang chiếu (L07-1-09)**.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-1-02: ngoặc dưới (2) cho mục tiêu TD, chú giải màu bằng chữ tô màu | ✓ Tốt | Có (2) và dòng "thưởng cộng giá trị kế đã chiết khấu", mỗi chữ tô đúng màu ký hiệu. Cách làm gọn, đúng ý. |
| L07-1-02: nhãn "$\alpha$: bước học"; bỏ "(sai phân thời gian)" để bù | ✗ | $\alpha$ vẫn chưa có nhãn. |
| L07-1-03: giải thích sai số giá trị, điểm cố định TD, bộ ba bất ổn | ✗ (lần thứ hai) | Trang không đổi. |
| L07-1-04: viết nhãn mũi tên theo kiểu "giới hạn mở khối sau", khớp L07-6-01 | ✗ | Vẫn là "học sau mỗi chuyển", "chọn hành động", "đích tham lam". Trang Tổng kết ghi "chờ hết lượt", "chưa chọn hành động", "giá trị thăm dò", nên hai sơ đồ chưa soi gương nhau. |
| L07-1-04: nhãn cho "bán gradient" | ✗ | |
| L07-1-05: "một số cho mỗi trạng thái hay cặp" | ✓ Tốt | Đúng nguyên văn. |
| L07-1-05: đường tính 9 216, sửa "lượt thật", nêu "liên tục" | ✓ Phần lớn | Có "biến liên tục, chia lưới", "3·4⁵·3 = 9 216 ô", "sau 1 958 lượt". Còn thiếu: thừa số nào ứng với biến nào. |
| L07-1-05: hình đối chiếu bảng tra với dùng chung $w$ | ✓ Tốt | Có hai ô "bảng tra: sửa / ô kề: không đổi" và "dùng chung w: một tham số, nhiều ô". Nên thêm nhãn song song "ô kề: cũng đổi" (xem dưới). |
| L07-1-05: chữ "trường hợp riêng", gỡ mâu thuẫn với định nghĩa | △ Một nửa | Đã có chữ "trường hợp riêng". Mâu thuẫn vẫn còn, vì định nghĩa vẫn gồm "ít tham số hơn trạng thái". |
| L07-1-06: thay chữ bằng hình hai nhánh $\hat v$ / $\hat q$ | ✓ Tốt | Có hình Mát → $\hat v$ ("cần mô hình") và Mát → $\hat q$ chậm / $\hat q$ nhanh ("so trực tiếp"). Bài toán điều khiển có ví dụ (định tính) trên xe đua ngay ở trang bài toán. |
| L07-1-06: gọi tên $\hat q$, nối "không cần mô hình" với $\hat q$ | ✓ Tốt | "giá trị hành động có tham số $\hat q(s,a,w)$ để so trực tiếp hai hành động". |
| L07-1-06: phía $\hat v$ đọc được không cần chữ ở chỗ khác | △ | Dấu "?" chưa được chú giải ở trang này; ô $\hat v$ đặt sai chỗ (xem dưới). |
| L07-1-07: bớt ký hiệu nội dòng, rút tiêu đề cột | ✓ Phần lớn | Câu cuối thành "Hai dự đoán luôn cùng dấu…", ngoài bảng còn 3 ký hiệu. Có cột "tại $w=0$" và "$v_{\pi_{\mathrm{deu}}}$ (Bài 04)". Tiêu đề cột "Dự đoán $\hat v(s,w)=w\,x(s)$" vẫn ngắt thành ba dòng. |
| L07-1-08: hình hai thanh "lại gần / ra xa" | ✓ Tốt | Hình hai khung, có mũi tên "hướng tới giá trị thật", "về 24/17", "xa −84/17". Khung đối chiếu mới lại kéo theo chữ "chỉ thị", $w_1$ chưa được định nghĩa. |
| L07-1-09: biểu tượng cho Fourier, ô xếp | ✓ Tốt | Có "sóng cos" và "lưới lệch" kèm hình nhỏ. |
| L07-1-09: đường tính 156 | ✗ | Vẫn chưa có (xem Câu hỏi cho tác giả). |

Nhìn chung, vòng này đã sửa đúng ba chỗ được đánh dấu "sửa trước tiên" (L07-1-05, 1-06, 1-08), cùng chú giải ở L07-1-02. Còn lại hai nhóm chưa làm, đều đã nêu từ vòng trước: tên chưa giải thích ở L07-1-03, 1-04, và mâu thuẫn định nghĩa ở L07-1-05.

---

## Kiểm trình tự NT-RL-14 cho cả bài (hai bài toán, mười bước)

| Bước | Dự đoán | Điều khiển |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 ✓ (có số) | L07-1-06 ✓, hình Mát với $\hat q$ chậm/nhanh, chưa có số; có số ở L07-4-02 |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09 ✓; L07-4-03 lặp lại DRAM và Flappy Bird |
| 4. Tính chất | L07-1-08 (cập nhật lan); L07-2-01…2-07 ✓ | L07-4-02, 4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Trang "Thuật toán." | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| 8. Cài đặt | L07-2-11 ✓ | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-12…2-14 ✓ (điểm tới là cực tiểu của $\overline{\mathrm{VE}}$) | L07-4-09 ✓ |
| 10. Cải tiến, vòng rút gọn | TD(0): giới hạn có con số "8 bước" (3-01) → ý tưởng (3-02) → dòng đổi được tô (3-04) → chạy tay cùng lượt (3-05) → $\mathbf A\mathbf w=\mathbf c$ (3-06) → tỉ số 1,3 % (3-11). Giả thiết đúng ghi chú: theo chính sách (3-08), không là gradient (3-06), cận chỉ cho nhiệm vụ tiếp diễn (3-10) ✓ | Q-learning: con số $\tfrac{743}{729}$ (5-01), phản ví dụ phân kỳ (5-05, 5-06), bộ ba bất ổn (5-07, 5-08), "không có bảo đảm hội tụ chung" (5-04) ✓ |
| Câu hỏi / Bài tập | 1-08; 2-15/2-16; 3-11/3-12 ✓ | 4-10/4-11; 5-09/5-10; lời giải bài tổng hợp 5-11 ở cuối mạch nội dung cuối ✓ |

**Lệch trình tự thuộc mạch 1** (trừ vào "Mạch dẫn dắt"):
- **L07-1-06/1-07:** Ví dụ của bài toán điều khiển giờ đã có, ngay trên trang bài toán. Nhưng ví dụ chỉ định tính: hai ô $\hat q$ không có số, còn bảng thay số ở L07-1-07 chỉ phục vụ dự đoán. Lệch này đã nhỏ hơn nhiều so với vòng trước. Cách sửa trong trang có sẵn: xem đề xuất ở L07-1-06.
- **L07-1-04:** Nhãn mũi tên không cùng kiểu với sơ đồ neo L07-6-01, nên lý do chuyển từ khối này sang khối sau đọc không thống nhất (chi tiết ở dưới).

**Ở các mạch khác** (chỉ ghi lại, không chấm):
- Hình ở L07-1-06 giống hệt hình ở L07-4-01. Hình ở L07-1-08 giống hệt hình ở L07-2-03.
- Ứng dụng điều khiển ở L07-1-09 và L07-4-03 vẫn lặp nhau.
- Bài 5-10/5-11 mang tên "tổng hợp" nhưng chỉ phủ mạch 5.
- Deck đang ở trần 72 trang. Bỏ các chỗ trùng là cách lấy lại chỗ nếu cần thêm trang ở nơi khác.

---

## Góp ý theo trang

Mọi đề xuất dưới đây sửa trong trang đã có, không thêm trang.

### L07-1-02 · Tiên quyết và quy ước
- **Đã tốt:** ngoặc (2), chú giải tô màu khớp ký hiệu.
- **Còn lại:** $\alpha$ chưa có nhãn (tiêu chí Liên kết ví dụ–toán).
- **Đề xuất:** thêm "· $\alpha$: bước học" vào dòng chú giải. Nếu sát trần 40 âm tiết, bỏ "(sai phân thời gian)": TD là tên giữ tiếng Anh và đã dạy ở Bài 05.

### L07-1-03 · Mục tiêu học tập (sửa trước tiên)
- **Vấn đề:** ba tên mới chưa giải thích ở lần dùng đầu (yêu cầu của tác giả; tiêu chí Ý đồ của mạch). Trang này trần 80, mỗi mục tiêu vẫn giữ được trên một dòng.
- **Đề xuất:**
  - "Đánh giá hàm xấp xỉ bằng sai số giá trị: bình phương sai số cân theo tần suất ghé."
  - "So sánh cực tiểu sai số giá trị với điểm cố định TD, nơi cập nhật TD trung bình bằng 0." (Dòng hiện tại viết "cực tiểu sai số", thiếu chữ "giá trị".)
  - "Nhận ra bộ ba bất ổn (xấp xỉ hàm, bootstrap, khác chính sách) trong một thuật toán."

### L07-1-04 · Nội dung
- **Vấn đề 1 (Mạch dẫn dắt, Từ lý thuyết đến thuật toán):** ba nhãn mũi tên dùng ba kiểu khác nhau. "Học sau mỗi chuyển" là lợi ích của TD, "chọn hành động" là nhu cầu, "đích tham lam" là đặc điểm của Q-learning. Không nhãn nào nói giới hạn của khối trước. Trong khi đó L07-6-01 (lớp 3) ghi "chờ hết lượt", "chưa chọn hành động", "giá trị thăm dò".
- **Đề xuất:** đổi ba nhãn cho trùng với L07-6-01, để sơ đồ mở bài và sơ đồ tổng kết soi gương nhau và mỗi mũi tên là một lý do.
- **Vấn đề 2:** "bán gradient" xuất hiện trong ba khối mà chưa có nghĩa.
- **Đề xuất:** thêm một dòng chú thích dưới sơ đồ, "bán gradient: coi mục tiêu là hằng khi lấy đạo hàm". Trang Nội dung trần 80, nên còn chỗ.

### L07-1-05 · Giới hạn của bảng tra ở Bài 05–06 (sửa trước tiên)
- **Vấn đề 1 (Cân bằng trực giác–chứng minh, khung khái niệm):** "ít tham số hơn trạng thái" nằm trong định nghĩa, nên bảng tra (số tham số bằng số trạng thái) không thể là trường hợp riêng của định nghĩa đó. Lớp tổng quát chưa được gọi tên.
- **Đề xuất:** viết hai câu cuối theo hai tầng, tổng quát trước, riêng sau:
  - "Xấp xỉ hàm (function approximation): các trạng thái dùng chung ít tham số, nên một cập nhật lan."
  - "Bảng tra là trường hợp riêng của hàm có tham số, mỗi trạng thái một tham số, nên không lan."

  Khi đó bảng tra vừa là trường hợp riêng của *hàm có tham số*, vừa là phi ví dụ của *xấp xỉ hàm*, vi phạm đúng một thuộc tính là dùng chung. Cách viết này khớp với L07-2-02, nơi bảng tra là trường hợp riêng của hàm tuyến tính.
- **Vấn đề 2 (Trực quan hóa):** hai ô bên phải chưa song song. Ô trên có "ô kề: không đổi", ô dưới chỉ có "một tham số, nhiều ô".
- **Đề xuất:** ở ô "dùng chung w", tô cả ba ô vàng và thêm nhãn "ô kề: cũng đổi" ở đúng vị trí của "ô kề: không đổi" phía trên. Sinh viên so được hai hàng mà không cần đọc chữ dưới.
- **Vấn đề 3 (nhỏ):** dưới "3·4⁵·3" chưa ghi thừa số nào ứng với biến nào. Đề xuất ghi nhãn ngắn dưới từng thừa số; tác giả điền tên biến.
- **Mật độ:** trang có khoảng 40 âm tiết, tùy cách đếm hai cụm tiếng Anh. Hai câu đề xuất dài tương đương hai câu cũ; nên kiểm lại bằng `deck_lint.py`.

### L07-1-06 · Hai bài toán với xấp xỉ hàm
- **Đã tốt:** hình hai nhánh, $\hat q$ có tên, "so trực tiếp" nối với lý do dùng $\hat q$.
- **Vấn đề (Hiểu trực quan thuật toán, Trực quan hóa):**
  - Dấu "?" chưa có chú giải trên trang này.
  - Ô $\hat v$ đặt ngay sau Mát, nên đọc như "giá trị của Mát". Thực ra để chọn hành động, $\hat v$ phải được tính ở *các trạng thái kế*, rồi cân theo xác suất chuyển chưa biết. Lý do "cần mô hình" vì thế chưa thấy được từ hình.
- **Đề xuất:**
  - Bỏ ô $\hat v$ ở giữa. Ghi $\hat v$ ngay trong ba ô trạng thái kế: "$\hat v$(Mát)", "$\hat v$(Mát)", "$\hat v$(Nóng)".
  - Đặt "?" trên mũi tên, kèm chú giải "?: xác suất chưa biết" (5 âm tiết).
  - Ở nhánh $\hat q$, đổi "so trực tiếp" thành "chọn ô lớn hơn". Như vậy bài toán điều khiển có đủ đầu ra là một hành động.
  - Nếu còn chỗ, ghi trong hai ô $\hat q$ giá trị tại $w=(1;-1)$ của L07-4-02 (chậm 1, nhanh −1). Ví dụ điều khiển khi đó có số, sửa nốt lệch trình tự đã nêu.

### L07-1-07 · Xe đua với một tham số
- **Đã tốt:** chú giải đủ, nguồn của giá trị thật, câu "cùng dấu", còn 3 ký hiệu nội dòng ngoài bảng.
- **Vấn đề (nhỏ):** tiêu đề cột "Dự đoán $\hat v(s,w)=w\,x(s)$" ngắt thành ba dòng, làm bảng cao và khó đọc.
- **Đề xuất:** đưa "$\hat v(s,w)=w\,x(s)$" lên câu đầu ("…; đặc trưng $x$ là mức nóng, $\hat v(s,w)=w\,x(s)$"), lúc đó có 4 ký hiệu, vẫn trong trần. Cột bảng chỉ còn chữ "dự đoán".

### L07-1-09 · Ứng dụng: hàm giá trị tuyến tính
- **Đã tốt:** biểu tượng "sóng cos" và "lưới lệch".
- **Vấn đề:**
  - Số 156 không có đường tính.
  - Cột "học gì" không thống nhất: có hàng ghi đại lượng ("giá trị thế cờ", "$\hat v$ của π"), có hàng ghi thuật toán ("Sarsa, Q-learning").
  - "Bậc 3" chưa có nghĩa.
- **Đề xuất:**
  - Viết mọi hàng theo cùng một mẫu, "đại lượng bằng thuật toán": "$\hat q$ bằng Sarsa", "$\hat q$ bằng Sarsa và Q-learning".
  - Đổi nhãn "sóng cos" thành "cos tần số ≤ 3" (5 âm tiết).
  - Ghi phép tính ra 156 cạnh câu thứ hai (xem Câu hỏi cho tác giả).

### L07-1-08 · Câu hỏi: một cập nhật ở Mát đổi gì ở Nóng
- **Đã tốt:** hình "về / xa" làm rõ mặt trái của cập nhật lan, và là mầm cho sai số giá trị cân theo lần ghé ở mạch 2.
- **Vấn đề (Liên kết ví dụ–toán; luật ≤ 1 phần tử mới):** khung phải đưa vào "chỉ thị" và $w_1$. Hai thứ này là phần tử mới thứ hai trên trang, và chưa được định nghĩa (định nghĩa ở L07-2-02).
- **Đề xuất:** đổi tiêu đề khung phải thành "bảng tra", và dòng dưới thành "ở Mát: ô Mát tăng 7/16". Khung này khi đó khớp với lời giải "a đúng với bảng tra" và với hình ở L07-1-05. Tên "chỉ thị" để dành cho L07-2-02.

### L07-1-10 · Vấn đề trung tâm
Trang đúng ngoại lệ NT11, không trừ điểm.

---

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | ✓ L07-1-01 |
| Giới hạn của Bài 05–06 (một số mỗi trạng thái hay cặp; lớn, liên tục; không khái quát) | ✓ L07-1-05: đủ ba ý, ý "không khái quát" thể hiện bằng "7 320 ô chưa ghé" và "ô kề: không đổi" |
| Hai bài toán $\hat v$, $\hat q$ | ✓ L07-1-06 |
| Ví dụ chung ($\pi$ chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt của Bài 05) | ✓ L07-1-07 |
| Ứng dụng có nguồn | ✓ L07-1-09 (hai hàng "bài thực hành", xem Câu hỏi cho tác giả) |
| "Câu hỏi:" | ✓ L07-1-08 |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế cho "xấp xỉ hàm" | △ Có đủ năm phần (1-05, 1-07, 1-05 hình phải, 1-08, 1-09). Phi ví dụ còn vướng mâu thuẫn với định nghĩa. |
| Chữ "trường hợp riêng" | ✓ có chữ ở L07-1-05; △ quan hệ chưa đúng logic (xem trên) |
| Câu đủ nghĩa | ✓ "trạng thái dùng chung" (1-05) hơi cụt, nên thêm "tham số" |
| Không mã nội bộ, không huy hiệu số | ✓ |
| Tên được giải thích ở lần dùng đầu | ✗ sai số giá trị, điểm cố định TD, bộ ba bất ổn (1-03); bán gradient (1-04); chỉ thị, $w_1$ (1-08); bậc 3 (1-09) |
| Ranh giới với Bài 05–06 | ✓ chỉ nhắc lại |
| Mật độ | △ L07-1-05, 1-07 sát trần 40 âm tiết (ước lượng); các trang khác trong trần |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Các câu dưới đây không ảnh hưởng điểm:
1. Số 156 hệ số của Lunar Lander lấy từ cấu hình nào? Nếu 156 = 4 × 39, tức có nhân với số hành động, thì đó là số hệ số của $\hat q$, không khớp với nhãn "$\hat v$ của π" ở L07-1-09. Cần biết cấu hình để ghi phép tính lên trang.
2. Trong 3·4⁵·3, thừa số nào ứng với biến nào của Lunar Lander?
3. (Hỏi lại) "Bài thực hành" (Lunar Lander, Flappy Bird) có được tính là "ứng dụng thực tế có nguồn" không?
4. Hình ở L07-1-06 trùng hệt L07-4-01, hình ở L07-1-08 trùng hệt L07-2-03. Tác giả muốn giữ cả hai (nhắc lại có chủ đích), hay đổi hình ở mạch sau sang bản có số để mạch sau thêm thông tin mới?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: L07-1-05 giờ cho thấy đủ vì sao cần xấp xỉ hàm (liên tục, 9 216 ô, 79 % chưa ghé, ô kề không đổi), nhưng ba tên ở L07-1-03 và quan hệ bảng tra với xấp xỉ hàm ở L07-1-05 vẫn không kể lại được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: cơ chế dùng chung $w$, cập nhật lan và cách chọn hành động bằng $\hat q$ kể được bằng lời; còn lý do $\hat v$ cần mô hình ở L07-1-06 phải đoán (dấu "?" chưa chú giải, ô $\hat v$ đặt sai chỗ) và $\alpha$ ở L07-1-02 chưa có nghĩa. |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: thứ tự giới hạn → bài toán → ví dụ → ứng dụng → tính chất → câu hỏi trung tâm đã đúng, ví dụ điều khiển đã có ở trang bài toán; còn nhãn mũi tên L07-1-04 không nêu giới hạn và lệch với L07-6-01. |
| Trực quan hóa | 8,5 | Mốc 8, cộng 0,5: L07-1-05, 1-06, 1-08 đều có hình mang ý chính; còn phía $\hat v$ ở L07-1-06 phải đọc kèm chú giải ở L07-1-07, và hai ô đối chiếu ở L07-1-05 chưa song song. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: $\hat v=w\,x(s)$ và cập nhật lan được thay số đủ, mục tiêu TD đã có nhãn từng thành phần; còn $\alpha$ (1-02), "chỉ thị" và $w_1$ (1-08), số 156 (1-09) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: "không $w$ nào khớp" có dòng lý do "cùng dấu", cập nhật lan có dòng tính và hình "về / xa"; riêng kết luận "bảng tra là trường hợp riêng" (L07-1-05) mâu thuẫn với định nghĩa ngay trên. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, cộng 0,5: sơ đồ L07-1-04 có thẻ tính chất cho cả hai hàng và L07-1-06 đã nối "cần mô hình" với lý do dùng $\hat q$; còn hai mũi tên ở L07-1-04 không nêu giới hạn nào của khối trước sinh ra khối sau. |
