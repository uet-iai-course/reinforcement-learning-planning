# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 07", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 10 trang (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-09, L07-1-08, L07-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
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
Tôi đã đọc đủ 10 ảnh trong `trang/`, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Ở hai trang, ảnh mới hơn `mach.md`:
- **L07-1-04:** trong ảnh, ba nhãn mũi tên là "chờ hết lượt", "chưa chọn hành động", "giá trị ε-tham lam". `mach.md` vẫn ghi ba nhãn cũ.
- **L07-1-06:** trong ảnh, mỗi trạng thái kế có ô $\hat v$ riêng và có chú giải "?". `mach.md` vẫn tả hình cũ với một ô $\hat v$.

Báo cáo đọc theo ảnh.

# Báo cáo góp ý (lần 4): Bài 07 · Mạch 1 (Mở đầu), L07-1-01 đến L07-1-10

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 10 trang, cùng những gì các bài trước đã dạy.)*

### 1. Ý đồ của phần này

Ở Bài 05–06, Monte Carlo và TD mỗi lần sửa một ô $V(s)$; Sarsa và Q-learning mỗi lần sửa một ô $Q(s,a)$, dời giá trị cũ về phía mục tiêu với bước học $\alpha$ (L07-1-02). Bảng tra lưu một số cho mỗi ô. Lunar Lander có biến liên tục; chia lưới thì được 9 216 ô. Sau 1 958 lượt mới ghé 20,6 % số ô, và sửa một ô thì ô kề không đổi. Vì vậy phần lớn bảng không học được gì (L07-1-05). Xấp xỉ hàm cho các trạng thái dùng chung ít tham số, nên một cập nhật lan sang trạng thái khác.

Phần này đi theo thứ tự sau:
- nhắc lại cập nhật dạng bảng;
- giới hạn của bảng tra;
- hai bài toán: dự đoán bằng $\hat v(s,w)$ và điều khiển bằng $\hat q(s,a,w)$, vì muốn so hai hành động bằng $\hat v$ thì phải biết xác suất chuyển (L07-1-06);
- xe đua với một tham số (L07-1-07);
- ứng dụng (L07-1-09);
- tính chất "cập nhật lan", có lợi ở Mát nhưng đẩy Nóng ra xa giá trị thật (L07-1-08);
- câu hỏi trung tâm (L07-1-10).

Sơ đồ ở L07-1-04 cho thấy bốn thuật toán, và lý do chuyển từ thuật toán này sang thuật toán sau.

Những chỗ không kể lại được:
- **Lunar Lander là hệ gì:** không rút ra được từ trang chiếu (L07-1-05). Tên xuất hiện lần đầu mà không có một chữ giải thích.
- **Bảng tra có phải là xấp xỉ hàm không:** không rút ra được từ trang chiếu (L07-1-05). Trang định nghĩa xấp xỉ hàm là "các trạng thái dùng chung ít tham số", rồi nói bảng tra là "trường hợp riêng của hàm có tham số". Quan hệ giữa *xấp xỉ hàm* và *hàm có tham số* không được nói ra. Vì thế sinh viên không biết bảng tra nằm trong hay ngoài xấp xỉ hàm. Đến L07-2-02, bảng tra lại là "trường hợp riêng của hàm tuyến tính".
- **Biến nào chia 3 mức, biến nào chia 4 mức trong 3·4⁵·3:** không rút ra được từ trang chiếu (L07-1-05). Chỗ này nhỏ.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại được | Không rút ra được |
|---|---|---|
| **Cập nhật dạng bảng** (nhắc lại, L07-1-02) | Ý tưởng: dời giá trị cũ của một ô một phần về phía mục tiêu. Các bước: lập mục tiêu (Monte Carlo dùng lợi tức; TD dùng thưởng cộng giá trị kế đã chiết khấu), lấy mục tiêu trừ giá trị cũ, nhân với bước học, cộng vào ô. Chỉ ô đó đổi. | — (nhãn $\alpha$ đã có) |
| **Xấp xỉ hàm, dùng chung tham số** (L07-1-05, 1-07, 1-08) | Ý tưởng: mọi trạng thái lấy dự đoán từ cùng một $w$, ở đây là $w$ nhân mức nóng. Các bước: chọn đặc trưng trước, học $w$ từ các lượt. Khi $w$ đổi, mọi dự đoán đổi theo tỉ lệ đặc trưng: Mát tăng $\tfrac7{16}$ thì Nóng tăng $\tfrac78$. Phương pháp này giải được vấn đề vì trạng thái chưa ghé cũng được cập nhật. Nó khác bảng tra ở chỗ ô kề cũng đổi. Mặt trái có hai: Nóng bị đẩy ra xa $-\tfrac{84}{17}$, và $w$, $2w$ luôn cùng dấu nên không khớp được hai giá trị thật trái dấu. | Vị trí của bảng tra so với xấp xỉ hàm (xem ý 1). |
| **Điều khiển với $\hat q$** (L07-1-06) | Ý tưởng: lưu giá trị có tham số cho từng cặp để so trực tiếp hai hành động. Các bước: tính $\hat q$ chậm và $\hat q$ nhanh ở Mát, so hai số. Với $\hat v$, phải xét $\hat v$ ở các trạng thái kế (Mát, Mát, Nóng) theo xác suất chưa biết ("?"), nên cần mô hình. Hình mới đọc được mà không cần trang khác. | Đầu ra của bài toán (chọn hành động có $\hat q$ lớn hơn, tức một chính sách) chỉ hiểu được qua dấu ≷ và kiến thức Bài 06. Chỗ này nhỏ. |
| **Bốn thuật toán trên sơ đồ** (L07-1-04) | Thứ tự là Monte Carlo gradient → TD(0) bán gradient → Sarsa bán gradient → Q-learning bán gradient. Mỗi mũi tên nêu giới hạn của khối trước: Monte Carlo phải "chờ hết lượt"; TD(0) "chưa chọn hành động"; Sarsa học "giá trị ε-tham lam". Mục tiêu ghi dưới mỗi khối. "Bán gradient" đã có dòng nghĩa. | Vì sao học "giá trị ε-tham lam" là một giới hạn: chỉ hiểu nếu nhớ Sarsa và Q-learning ở Bài 06. Chỗ này nhỏ. |
| **Mục tiêu học tập** (L07-1-03) | Năm việc sinh viên sẽ làm được, viết bằng lời thường, không còn tên chưa giải thích. | Không nối được "điểm dừng của TD" với "điểm cố định TD", hay "ba yếu tố" với "bộ ba bất ổn" ở L07-1-04. |

### 3. Các công thức chính

- **Cập nhật dạng bảng (L07-1-02).** Kể lại đủ: $V(s)$ là ô đang sửa; $Y$ là mục tiêu; (1) là mục tiêu trừ giá trị cũ; $\alpha$ là bước học; $G_t$ là lợi tức; (2) là thưởng cộng giá trị kế, chiết khấu bằng $\gamma$. Màu của chữ chú giải khớp màu ký hiệu.
- **$\hat v(s,w)=w\,x(s)$ (L07-1-07).** Kể lại đủ: $w$ là tham số chung; $x$ là mức nóng (1, 2, 0); tại $w=0$ cả hai dự đoán bằng 0; giá trị thật lấy từ Bài 04; câu "cùng dấu" giải thích vì sao không khớp được.
- **Cập nhật lan, $\tfrac7{16}\to\tfrac78$ (L07-1-08).** Kể lại đủ. Hai khung "mức nóng" và "bảng tra" giờ cùng một từ vựng với L07-1-05.
- **$3\cdot4^5\cdot3=9\,216$ (L07-1-05).** Kể được đây là tích số mức chia. Không kể được thừa số nào ứng với biến nào.
- **"154 hàm cos và 2 cờ chạm đất" (L07-1-09):**
  - số 154 không có đường tính: không rút ra được từ trang chiếu (L07-1-09);
  - nghĩa của "Fourier bậc 3" và "cờ chạm đất": không rút ra được từ trang chiếu (L07-1-09).

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-1-02: nhãn "$\alpha$: bước học" | ✓ Tốt | Nhãn có trên dòng chú giải, đúng vị trí. |
| L07-1-03: giải thích sai số giá trị, điểm cố định TD, bộ ba bất ổn | ✓ (theo cách khác) | Tác giả thay tên bằng lời mô tả: "sai số bình phương cân theo tần suất ghé", "điểm dừng của TD", "ba yếu tố có thể gây phân kỳ". Trang không còn tên chưa giải thích. Đổi lại, L07-1-04 dùng các tên này mà không nối với lời mô tả, và "điểm dừng" khác chữ "điểm cố định" (xem dưới). |
| L07-1-04: nhãn mũi tên theo kiểu "giới hạn mở khối sau", khớp L07-6-01 | ✓ Tốt | "chờ hết lượt", "chưa chọn hành động", "giá trị ε-tham lam" trùng lớp 3 của L07-6-01. Sơ đồ mở bài và sơ đồ tổng kết giờ soi gương nhau. |
| L07-1-04: nhãn cho "bán gradient" | ✓ Tốt | "Bán gradient: coi mục tiêu là hằng khi lấy đạo hàm theo tham số." Câu đủ nghĩa, khớp L07-3-02. |
| L07-1-05: đường tính 9 216 | △ | Thừa số nào ứng với biến nào vẫn chưa có (Câu hỏi cho tác giả). |
| L07-1-05: gỡ mâu thuẫn giữa định nghĩa và "trường hợp riêng" | △ Một nửa | Đã gọi tên lớp tổng quát "hàm có tham số", nên câu không còn tự mâu thuẫn. Còn thiếu câu nói quan hệ giữa xấp xỉ hàm và hàm có tham số, và cụm "nên không lan" để bảng tra hiện rõ là phi ví dụ. |
| L07-1-05: nhãn song song "ô kề: cũng đổi" | ✗ | Hàng "dùng chung w" vẫn chỉ có "một tham số, nhiều ô". |
| L07-1-05: "một số cho mỗi trạng thái hay cặp" | ↓ Thụt lùi | Vòng trước đã đạt. Câu nay ghi "lưu một số cho mỗi ô". Chữ "ô" chưa được nối với trạng thái hay cặp, và yêu cầu "mỗi trạng thái hay mỗi cặp" của tác giả không còn hiện chữ trên trang. |
| L07-1-06: ghi $\hat v$ trong các ô trạng thái kế, "?" trên mũi tên kèm chú giải | ✓ Tốt | Có ba ô $\hat v$(Mát), $\hat v$(Mát), $\hat v$(Nóng), dấu "?" trên mũi tên, chú giải "?: xác suất chưa biết". Lý do "cần mô hình" giờ đọc thẳng được từ hình. |
| L07-1-06: "chọn ô lớn hơn", số trong ô $\hat q$ | ✗ | Còn là "so trực tiếp", ô $\hat q$ chưa có số. Đây là tinh chỉnh. |
| L07-1-07: đưa $\hat v(s,w)=w\,x(s)$ lên câu đầu, cột chỉ còn "dự đoán" | ✓ Tốt | Bảng gọn, đúng 4 ký hiệu nội dòng. |
| L07-1-08: khung phải "bảng tra", bỏ "chỉ thị", $w_1$ | ✓ Tốt | "bảng tra / ô Mát tăng 7/16", khớp lời giải và L07-1-05. |
| L07-1-09: đường tính 156 | △ | Nay tách thành "154 hàm cos và 2 cờ chạm đất". Số 154 vẫn không có đường tính. |
| L07-1-09: cột "học gì" thống nhất; nghĩa của "bậc 3" | ✗ | Cột vẫn trộn đại lượng với tên thuật toán; "Fourier bậc 3" chưa có nghĩa. |

Nhìn chung, vòng này sửa dứt điểm năm chỗ: L07-1-02, 1-03, 1-04 (cả hai ý), 1-06 phía $\hat v$, và 1-08. Đây là hai nhóm "tên chưa giải thích" và "nhãn mũi tên" mà hai vòng trước còn treo. Chưa xong là L07-1-05 (một chỗ thụt lùi và quan hệ khái niệm chưa đủ) và L07-1-09.

---

## Kiểm trình tự NT-RL-14 cho cả bài (hai bài toán, mười bước)

| Bước | Dự đoán | Điều khiển |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 ✓ (có số, hai lượt của Bài 05) | L07-1-06 ✓ (hình Mát với $\hat q$ chậm và nhanh, định tính); có số ở L07-4-02 |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09 ✓; L07-4-03 lặp lại DRAM và Flappy Bird |
| 4. Tính chất | L07-1-08 (cập nhật lan); L07-2-01 đến 2-07 ($\mu$, $\overline{\mathrm{VE}}$, nghiệm cực tiểu) ✓ | L07-4-02, 4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Trang "Thuật toán." chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| 8. Cài đặt | L07-2-11 ✓ | L07-4-08 ✓ |
| 9. Đánh giá | L07-2-12 đến 2-14 ✓ (điểm tới là cực tiểu của $\overline{\mathrm{VE}}$; chệch–phương sai; chi phí ở 2-11) | L07-4-09 ✓ (điểm dừng nhất quán) |
| 10. Cải tiến, vòng rút gọn | TD(0): giới hạn có con số "8 bước" (3-01) → ý tưởng (3-02) → dòng đổi được tô (3-04) → chạy tay cùng lượt (3-05) → $\mathbf A\mathbf w=\mathbf c$ (3-06) → tỉ số 1,3 % (3-11). Giả thiết đúng như ghi chú: theo chính sách (3-08), không là gradient (3-06), cận chỉ cho nhiệm vụ tiếp diễn (3-10) ✓ | Q-learning: con số $\tfrac{743}{729}$ (5-01), dòng tô (5-02), chạy tay (5-03), "Bảo đảm: không có" (5-04), phản ví dụ phân kỳ (5-05, 5-06), bộ ba bất ổn (5-07, 5-08) ✓ |
| Câu hỏi / Bài tập | 1-08; 2-15/2-16; 3-11/3-12 ✓ | 4-10/4-11; 5-09/5-10; lời giải bài tổng hợp 5-11 ở cuối mạch nội dung cuối ✓ |

**Lệch trình tự thuộc mạch 1:** không còn. Ví dụ điều khiển ở L07-1-06 định tính nhưng dựng đúng trên xe đua, đủ cho bước 2. Đưa số vào thì kéo theo đặc trưng cặp, một phần tử mới, nên không trừ điểm (xem đề xuất tùy chọn ở L07-1-06).

**Ở các mạch khác** (chỉ ghi lại, không chấm):
- L07-4-01 vẫn được tả là hình cũ (một ô $\hat v$). Nếu đúng vậy, hình ở mạch 4 tụt lại so với L07-1-06; nên thay bằng hình mới.
- L07-4-09 chưa nói độ chệch–phương sai của Sarsa bán gradient.
- Ứng dụng điều khiển ở L07-1-09 và L07-4-03 vẫn lặp nhau.
- Deck đang ở trần 72 trang. Mọi đề xuất dưới đây sửa trong trang đã có.

---

## Góp ý theo trang

### L07-1-05 · Giới hạn của bảng tra ở Bài 05–06 (sửa trước tiên)

**Vấn đề 1 (Cân bằng trực giác–chứng minh; khung khái niệm; yêu cầu "trường hợp riêng"):** quan hệ giữa xấp xỉ hàm, hàm có tham số và bảng tra chưa có câu nối. Tác giả muốn "dạng bảng là xấp xỉ tuyến tính với đặc trưng chỉ thị", như L07-2-02 viết. Khi đó định nghĩa ở trang này không được loại bảng tra ra khỏi xấp xỉ hàm. Phải tách hai lớp: xấp xỉ hàm là lớp tổng quát, còn "dùng chung tham số" là thuộc tính mà bảng tra vi phạm.

Đề xuất viết ba câu, giữ khoảng 40 âm tiết:
- "Bảng tra (lookup table) lưu một số cho mỗi ô, tức mỗi trạng thái hay cặp." Câu này sửa luôn chỗ thụt lùi.
- "Xấp xỉ hàm (function approximation): dự đoán bằng hàm có tham số; nhiều trạng thái dùng chung một tham số."
- "Bảng tra là trường hợp riêng, mỗi ô một tham số: không dùng chung, nên không lan."

Bảng tra khi đó vừa là trường hợp riêng, vừa là phi ví dụ của thuộc tính "dùng chung", và khớp L07-2-02, 2-09, 3-04. Nếu vượt trần, bỏ "(lookup table)" nếu tên tiếng Anh đã có ở Bài 05; kiểm lại bằng `deck_lint.py`.

**Vấn đề 2 (Trực quan hóa):** hai hàng bên phải chưa song song. Đề xuất:
- ở hàng "dùng chung w", thêm nhãn "ô kề: cũng đổi" đúng vị trí nhãn "ô kề: không đổi" phía trên;
- để ba ô vàng tô cao thấp khác nhau, cho thấy đây là đổi theo tỉ lệ đặc trưng, không phải ba ô bằng nhau như gộp trạng thái.

**Vấn đề 3 (tên giải thích ở lần đầu):** "Lunar Lander" chưa được giải thích. Đề xuất đổi nhãn đầu hình thành "Lunar Lander (tàu đáp)". Thừa số của 3·4⁵·3: xem Câu hỏi cho tác giả.

### L07-1-09 · Ứng dụng: hàm giá trị tuyến tính (sửa trước tiên)

**Vấn đề (Liên kết ví dụ–toán; tên giải thích ở lần đầu):**
- số 154 không có đường tính;
- "Fourier bậc 3" và "cờ chạm đất" chưa có nghĩa;
- cột "học gì" trộn đại lượng ("giá trị thế cờ", "$\hat v$ của π") với tên thuật toán ("Sarsa, Q-learning");
- trang dùng "hệ số", trong khi các trang trước dùng "tham số".

**Đề xuất:**
- Câu đầu: "Các hệ thống dưới đây chọn trước đặc trưng, rồi học một hệ số cho mỗi đặc trưng, như $w$ trong $w\,x(s)$." Câu này nối với ví dụ chung và cho chữ "tuyến tính" ở tiêu đề một nghĩa.
- Câu hai: "Lunar Lander thay 9 216 số của bảng bằng 156 hệ số: 154 hàm cos và 2 cờ chân chạm đất." Thêm phép tính ra 154 khi tác giả xác nhận cấu hình.
- Đổi nhãn "sóng cos" thành "cos tần số ≤ 3".
- Viết cột "học gì" theo một mẫu: "$\hat v$ thế cờ", "$\hat v$ của π", "$\hat q$ bằng Sarsa", "$\hat q$ tuyến tính", "$\hat q$ bằng Sarsa, Q-learning".

### L07-1-03 · Mục tiêu học tập

- **Đã tốt:** không còn tên chưa giải thích.
- **Vấn đề (Mạch dẫn dắt, tinh chỉnh):** ba mục tiêu dùng chữ khác với tên mạch ở L07-1-04, nên sinh viên không nối được mục tiêu với mạch. Mục 2 còn thiếu tân ngữ ("sai số bình phương" của cái gì).
- **Đề xuất** (trang trần 80, mỗi mục vẫn một dòng):
  - "Đo sai số bình phương của dự đoán, cân theo tần suất ghé."
  - "So sánh nghiệm Monte Carlo với điểm cố định TD, nơi cập nhật TD trung bình bằng 0."
  - "Nhận ra ba yếu tố có thể gây phân kỳ (bộ ba bất ổn)."

### L07-1-06 · Hai bài toán với xấp xỉ hàm

- **Đã tốt:** hình đọc được mà không cần trang khác; lý do "cần mô hình" thấy ngay.
- **Tinh chỉnh:**
  - Ghi thưởng lên hai nhánh $\hat v$ ("chậm · ? · +1", "nhanh · ? · +2", như L07-1-07). Muốn so hai hành động bằng $\hat v$ thì cần cả thưởng lẫn xác suất.
  - Đổi "so trực tiếp" thành "chọn ô lớn hơn", để bài toán điều khiển có đầu ra là một hành động.
  - Câu thứ hai có thể viết: "Điều khiển học giá trị hành động có tham số $\hat q(s,a,w)$, rồi chọn hành động có $\hat q$ lớn hơn." Trang vẫn giữ 4 ký hiệu nội dòng.
- **Tùy chọn:** nếu muốn ví dụ điều khiển có số mà không thêm phần tử mới, ghi đích dưới hai ô $\hat q$: $q_{\pi}(\text{Mát, chậm})=\tfrac{29}{17}$ và $q_{\pi}(\text{Mát, nhanh})=\tfrac{19}{17}$. Trung bình hai số này đúng bằng $\tfrac{24}{17}$ ở L07-1-07. Chỉ nên làm nếu Bài 04–06 đã tính $q_\pi$ trên xe đua.

### L07-1-04 · Nội dung

- **Đã tốt:** ba nhãn giới hạn trùng L07-6-01; có dòng nghĩa của "bán gradient".
- **Tinh chỉnh (Từ lý thuyết đến thuật toán):** "giá trị ε-tham lam" là nhãn khó đọc nhất ở mạch mở đầu. Đề xuất đổi thành "giá trị chính sách thăm dò" ở cả L07-1-04 và L07-6-01. Chữ này khớp dòng khóa của L07-6-00 ("Sarsa học giá trị chính sách thăm dò") và chữ "giá trị thăm dò" ở L07-5-01.

### L07-1-08 · Câu hỏi: một cập nhật ở Mát đổi gì ở Nóng

- **Đã tốt:** hai khung đối chiếu dùng đúng từ vựng; hình "về / xa" mang tính chất của bài toán.
- **Tinh chỉnh:** lời giải hiện chỉ giải thích vì sao hai phương án sai. Đề xuất viết "Lời giải: c, vì dự đoán ở Nóng là $2w$; a ứng với bảng tra." Độ dài gần như cũ, và câu nêu lý do đúng trước.

### L07-1-02, L07-1-07, L07-1-10

Không còn góp ý cần sửa. L07-1-10 đúng ngoại lệ NT11.

---

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | ✓ L07-1-01 |
| Giới hạn của Bài 05–06 (một số mỗi trạng thái hay cặp; lớn, liên tục; không khái quát) | △ L07-1-05: có "lớn, liên tục" và "không khái quát" (7 320 ô chưa ghé, ô kề không đổi). "Mỗi trạng thái hay cặp" bị đổi thành "mỗi ô" (thụt lùi). |
| Hai bài toán $\hat v$, $\hat q$ | ✓ L07-1-06 |
| Ví dụ chung ($\pi$ chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt của Bài 05) | ✓ L07-1-07 |
| Ứng dụng có nguồn | ✓ L07-1-09 (hai hàng "bài thực hành": xem Câu hỏi cho tác giả) |
| "Câu hỏi:" | ✓ L07-1-08 |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế cho "xấp xỉ hàm" | △ Đủ năm phần (1-05, 1-07, 1-05 và 1-08 khung phải, 1-08, 1-09). Phi ví dụ chưa được nói ra là vi phạm đúng thuộc tính "dùng chung". |
| Chữ "trường hợp riêng" | ✓ có chữ ở L07-1-05; △ thiếu câu nối giữa xấp xỉ hàm và hàm có tham số |
| Câu đủ nghĩa | △ "lưu một số cho mỗi ô" (1-05, chữ "ô" chưa có nghĩa); "Đo sai số bình phương…" (1-03, thiếu tân ngữ) |
| Không mã nội bộ, không huy hiệu số | ✓ |
| Tên được giải thích ở lần dùng đầu | △ Lunar Lander (1-05); Fourier bậc 3, cờ chạm đất (1-09). Các tên ở 1-03, 1-04 đã xong. |
| Ranh giới với Bài 05–06 | ✓ chỉ nhắc lại |
| Mật độ | ✓ ước lượng trong trần; L07-1-05 sát 40 âm tiết, cần kiểm lại khi viết lại ba câu |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Các câu dưới đây không ảnh hưởng điểm:
1. Số 154 hàm cos của Lunar Lander lấy từ cấu hình nào: Fourier bậc 3 trên những biến nào, có giới hạn số biến tương tác hay không? Cần biết để ghi phép tính lên L07-1-09. Nếu đếm cả bốn hành động thì đó là số hệ số của $\hat q$, không khớp nhãn "$\hat v$ của π".
2. Trong 3·4⁵·3, thừa số nào ứng với biến nào? Thừa số 3 có phải là số chân chạm đất (0, 1, 2), và có liên quan tới "2 cờ chạm đất" ở L07-1-09 không?
3. Đổi "mỗi trạng thái hay cặp" thành "mỗi ô" ở L07-1-05 là có chủ đích, hay chỉ để vừa trần?
4. (Hỏi lại) "Bài thực hành" (Lunar Lander, Flappy Bird) có được tính là "ứng dụng thực tế có nguồn" không?
5. Hình ở L07-4-01 có được cập nhật theo hình mới của L07-1-06 không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: vấn đề, lý do và lộ trình đều kể lại được từ L07-1-02, 1-04, 1-05; còn tên Lunar Lander và quan hệ giữa bảng tra với xấp xỉ hàm ở L07-1-05 không rút ra được, nên mục Kể lại chưa đầy đủ. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: cơ chế dùng chung $w$, lý do $\hat v$ cần mô hình (L07-1-06 mới) và chuỗi bốn thuật toán kèm giới hạn (L07-1-04) đều kể được bằng lời; điều kiện "Kể lại đầy đủ" vẫn vướng các chỗ ở L07-1-05 và 1-09. |
| Mạch dẫn dắt | 9 | Mốc 9: thứ tự giới hạn → bài toán → ví dụ → ứng dụng → tính chất → câu hỏi trung tâm đúng NT-RL-14, mỗi mũi tên ở L07-1-04 nêu lý do và soi gương L07-6-01; còn lại chỉ là tinh chỉnh chữ ở L07-1-03. |
| Trực quan hóa | 9 | Mốc 9: L07-1-04, 1-05, 1-06, 1-07, 1-08 đều có hình mang ý chính và đọc được tại chỗ; nhãn "ô kề: cũng đổi" ở L07-1-05 là tinh chỉnh. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: cập nhật dạng bảng, $\hat v=w\,x(s)$ và cập nhật lan đều có nghĩa từng số hạng và dòng thay số; còn số 154 và các thừa số của 3·4⁵·3 chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: "không $w$ nào khớp" có lý do "cùng dấu", cập nhật lan có dòng tính và hình; riêng "bảng tra là trường hợp riêng" (L07-1-05) chưa có dòng lý do nối với định nghĩa xấp xỉ hàm. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: sơ đồ L07-1-04 có thẻ tính chất cho cả hai hàng, mỗi cạnh là giới hạn sinh ra khối sau, và L07-1-06 nối "cần mô hình" với lý do dùng $\hat q$; chỉ còn nhãn "giá trị ε-tham lam" nên đổi cho dễ đọc. |
