# Nhận xét của Claude CLI (thay Codex): mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 13 trang (L07-3-00, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-05, L07-3-06, L07-3-07, L07-3-08, L07-3-09, L07-3-10, L07-3-11, L07-3-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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

Monte Carlo gradient ở mạch trước chỉ sửa $w$ khi lượt đã kết thúc. Một lượt xe đua dài trung bình 8 bước, suốt thời gian đó $w$ đứng yên, còn lượt bị cắt thì bị bỏ (L07-3-01). Mạch này thay lợi tức bằng mục tiêu TD, tức phần thưởng vừa nhận cộng nửa dự đoán ở trạng thái kế. Nhờ vậy $w$ được sửa ngay sau mỗi chuyển. Khi lấy đạo hàm, mục tiêu được coi như một số cho trước; đó là bán gradient. Mạch đi theo thứ tự: định nghĩa → chạy tay trên hai lượt cũ → câu hỏi $w$ tiến tới đâu. Câu trả lời là điểm cố định TD $w_{\mathrm{TD}}=-\tfrac{36}{35}$, nghiệm của $\mathbf Aw=\mathbf c$. Điểm này khác đáy $w_{\mathrm{MC}}$ của sai số giá trị, và sai số giá trị tại đó cao hơn 1,3 %. Sự hội tụ được bảo đảm khi dữ liệu sinh theo chính sách đang đánh giá.

**Không rút ra được từ trang chiếu (L07-3-02, L07-3-03):** vì sao chấp nhận bỏ phần đạo hàm qua mục tiêu. L07-3-03 tính được hướng giảm đầy đủ $\tfrac38$, nhưng không nói đi theo hướng ấy thì được gì, mất gì. Sinh viên kể được bán gradient *là gì*, nhưng không kể được *vì sao chọn nó* thay cho hướng đầy đủ.

### 2. Các phương pháp

**TD(0) bán gradient (L07-3-02 → L07-3-05)**
- *Ý tưởng:* thay lợi tức chưa biết bằng phần thưởng một bước cộng dự đoán chiết khấu ở trạng thái kế, rồi sửa $w$ ngay, như thể mục tiêu là số cố định.
- *Các bước bằng lời:*
  - Đặt hệ số bằng 0.
  - Ở mỗi lượt, quan sát trạng thái đầu.
  - Ở mỗi bước, chọn hành động theo chính sách đang đánh giá, rồi nhận phần thưởng và trạng thái kế.
  - Lập mục tiêu. Nếu trạng thái kế là kết thúc, mục tiêu chỉ là phần thưởng. Nếu không, cộng thêm $\gamma$ lần dự đoán ở trạng thái kế; lượt bị cắt ở bước $L$ cũng làm như vậy.
  - Lấy mục tiêu trừ dự đoán hiện tại được sai số. Dịch hệ số theo đặc trưng của trạng thái hiện tại, một đoạn bằng bước học nhân sai số.
  - Dừng lượt khi gặp trạng thái kết thúc hoặc đủ $L$ bước.
- *Vì sao giải được vấn đề:* mục tiêu có ngay sau một chuyển (hình L07-3-01). Bảng chạy tay cho thấy $w$ đổi ngay trong lượt 1: $\tfrac12\to\tfrac58\to\tfrac98$ (L07-3-05). Lượt bị cắt vẫn dùng được (chú thích ở L07-3-04).
- *Khác Monte Carlo gradient ở đâu:* lời gọi cập nhật nằm trong vòng lặp bước, và mục tiêu là mục tiêu TD. Các dòng được tô ở L07-3-04 cho thấy đúng hai chỗ này.
- **Không rút ra được từ trang chiếu (L07-3-05):** ở hàng thứ ba, mục tiêu đã dùng $w=\tfrac58$ vừa sửa. Con số $\tfrac54$ trong $2+\tfrac12\cdot\tfrac54$ chính là $\hat v(\mathrm N)=2\cdot\tfrac58$, nhưng trang không ghi; sinh viên phải tự nhận ra đây là điểm khác cốt lõi với cột Monte Carlo.

**Hướng giảm đầy đủ của nửa bình phương sai số TD (phi ví dụ, L07-3-03)**
- Kể được: hướng này lấy đạo hàm qua cả mục tiêu, nên có thêm số hạng $-\gamma x(\mathrm M)$, cho $\tfrac38$ thay vì $\tfrac12$. Hình hai nhánh cho thấy nhánh qua mục tiêu không còn bị chặn.
- **Không rút ra được từ trang chiếu:** đi theo hướng này thì $w$ tới đâu và có tốt hơn không. Các cạnh của hình cũng không ghi hệ số nhân, nên $-\tfrac18$ chỉ đọc được từ công thức, không đọc được từ hình.

**Điểm cố định TD (L07-3-06)**
- Kể được: giữ $w$, lấy trung bình cập nhật theo tần suất ghé; trung bình đó có dạng $\mathbf c-\mathbf Aw$. Bảng hai trạng thái cho $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$.
- **Không rút ra được từ trang chiếu:**
  - $\mathbf c$ và $\mathbf A$ đo gì. Sinh viên chỉ suy ra gián tiếp từ hình L07-3-08: mũi tên tại $w=0$ là $-\tfrac98=\mathbf c$, độ dốc là $\tfrac{35}{32}=\mathbf A$. Không chỗ nào nối hai cặp này với $z_\mu$, $\Sigma_\mu$ của mạch trước.
  - Câu "không tại $w_{\mathrm{MC}}$" đứng trước căn cứ: con số $\mathbf Aw_{\mathrm{MC}}\ne\mathbf c$ chỉ có ở trang sau.

**Toán tử Bellman chiếu (L07-3-07)**
- Kể được qua hình: mọi dự đoán nằm trên một đường thẳng hướng $(1;2)$. Chiếu $v_\pi$ theo $\mu$ thì được điểm MC. Áp toán tử Bellman lên điểm TD thì ra khỏi đường, tới $(\tfrac67;-\tfrac{171}{35})$, chiếu lại thì về đúng điểm TD. Điểm MC thì "không trở lại".
- **Không rút ra được từ trang chiếu:**
  - Vì sao $\mathbf Aw=\mathbf c$ khi và chỉ khi $\Phi w=\Pi T_\pi(\Phi w)$: không có dòng chứng minh.
  - "Chiếu cân theo $\mu$" là chọn điểm gần nhất theo khoảng cách nào.
  - Trên xe đua, $r_\pi$ và $P_\pi$ bằng bao nhiêu.
  - Điểm cam trong ô phóng to rơi vào giá trị nào.

**Hội tụ (L07-3-08, L07-3-09)**
- Kể được với $d=1$: $\mathbf A=\tfrac{35}{32}>0$, nên hướng trung bình kéo $w$ về $w_{\mathrm{TD}}$ từ hai phía ($+\tfrac{17}{16}$ tại $-2$, $-\tfrac98$ tại $0$). Giả thiết "dữ liệu theo chính sách đang đánh giá" có trên trang.
- **Không rút ra được từ trang chiếu (L07-3-09):**
  - Vì sao "$B+B^\top$ chéo trội" kéo theo xác định dương.
  - Vì sao $B$ xác định dương thì $\mathbf A=\Phi^\top B\Phi$ cũng vậy (cần đặc trưng độc lập).
  - $h$ là gì.

**Cận sai số và LSTD (L07-3-10):** kể được. Ở nhiệm vụ tiếp diễn, sai số tại điểm TD không quá $\tfrac1{1-\gamma}$ lần sai số nhỏ nhất. LSTD giải thẳng $\mathbf Aw=\mathbf c$ ước lượng từ dữ liệu.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| Cập nhật bán gradient (L07-3-02) | $R_{t+1}+\gamma\hat v(S_{t+1},w)$ là mục tiêu; trừ dự đoán ở $S_t$ được sai số; nhân bước học và $x(S_t)$ để dịch $w$. Thay số: $Y_0=2$, $\delta_0=2$, $w=\tfrac12$. | Câu "Như lợi tức, mục tiêu là số cho trước" chưa chính xác: mục tiêu chứa $w$, nó chỉ được *coi như* số cho trước. |
| $-\nabla\tfrac12\delta_1^2=\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]$ (L07-3-03) | Số hạng thứ hai đến từ đạo hàm qua mục tiêu. Thay số: $\tfrac14(2-\tfrac12)=\tfrac38$. | Không có. |
| $w+\tfrac14(-10-2w)\cdot2=-5$ (L07-3-05) | Ở Nóng, bước học nhân bình phương đặc trưng bằng 1, nên chuyển cuối sửa hết sai số. | Không có (đã học ở L07-2-10). |
| $\mathbb E[\delta_tx_t]=\mathbf c-\mathbf Aw$ (L07-3-06) | $\mathbf c$ là trung bình phần thưởng nhân đặc trưng; $\mathbf A$ là trung bình đặc trưng nhân (đặc trưng trừ $\gamma$ đặc trưng kế). Có bảng thay số. | **Không rút ra được từ trang chiếu:** vai trò của $\mathbf c$ (hướng trung bình tại $w=0$) và $\mathbf A$ (độ dốc kéo về), cùng quan hệ $\mathbf A=\Sigma_\mu-\gamma\,\mathbb E[x_tx_{t+1}]$. |
| $T_\pi v=r_\pi+\gamma P_\pi v$; $\Phi w=\Pi T_\pi(\Phi w)$ (L07-3-07) | $\Phi w$ là các dự đoán; $\Pi$ đưa một vector giá trị về đường thẳng. | $r_\pi=(\tfrac32;-\tfrac92)$ chính là cột $\mathbb E[R_{t+1}]$ của L07-3-06 nhưng không được nối. $\Pi$ không có dòng thay số. Mệnh đề không có dòng chứng minh. |
| $\mathbf c-\mathbf Aw=-\tfrac{35}{32}(w-w_{\mathrm{TD}})$ (L07-3-08) | Hướng trung bình tỉ lệ với khoảng cách tới $w_{\mathrm{TD}}$ và ngược dấu, nên kéo về. Hình khớp số. | Không có. |
| $\mathbf A=\Phi^\top B\Phi$, $\mathbf 1^\top B\ge0$ (L07-3-09) | $D$ là đường chéo $\mu$; dòng $\eta^\top-\eta^\top P_\pi=h^\top$ là cân bằng lần ghé. | $B$ đo gì; $h$; không có dòng thay số trên xe đua; bước "chéo trội ⇒ xác định dương". |
| Cận $\tfrac1{1-\gamma}$ (L07-3-10) | Hệ số nhân sai số nhỏ nhất, chỉ ở nhiệm vụ tiếp diễn. | Không thay $\gamma=\tfrac12$ ngay tại trang; con số 2 chỉ hiện ở phương án d của L07-3-11. |
| $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74(\dots)^2$ (L07-3-11) | Sai số tại TD bằng đáy cộng phần do lệch khỏi đáy. | Trang không nhắc rằng $\tfrac74$ là $\Sigma_\mu$ trong phân tích ở L07-2-14. |

**Các chỗ cần sửa trước hết:**
- L07-3-03: lý do chọn bán gradient, bằng một con số.
- L07-3-07: dòng chứng minh của mệnh đề và nghĩa của $\Pi$.
- L07-3-06: nghĩa của $\mathbf A$ và $\mathbf c$.
- L07-3-09: bước chéo trội.
- L07-3-11: hình làm lộ đáp án.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Bản này | Đánh giá |
|---|---|---|---|
| 3-00 | Thêm cụm "điểm cố định TD, khác cực tiểu sai số giá trị" | Đã thêm | **Tốt** |
| 3-01 | Câu có số 8 bước, giữ $w$, bỏ lượt bị cắt | Đã thêm, nhưng thành hai câu rời | **Khá:** giới hạn đã có con số. Câu "Một lượt dài trung bình 8 bước." chưa nói hệ quả ("nên lần sửa đầu tiên đến sau trung bình 8 bước"). |
| 3-01 | Ghi giá trị $w$ dưới mỗi hàng của hình | Chưa làm | Hình vẫn chỉ có ô $Y_0..Y_3$, $G_0..G_3$, không có số |
| 3-02 | Sửa cụm cụt ở chú thích (2) | Đã sửa: "(2) đạo hàm chỉ qua dự đoán ở $S_t$, bằng $x(S_t)$" | **Tốt** |
| 3-02 | Dòng "Trực quan." nêu lý do | Đã đổi thành "Như lợi tức, mục tiêu là số cho trước." | **Một phần:** bỏ mất nửa "$w$ chỉ kéo dự đoán ở $S_t$"; chữ "là số cho trước" lại không chính xác |
| 3-03 | Ghi hệ số nhân (×2, ×1, ×γ) lên các cạnh của hình | Chưa làm | — |
| 3-03 | Lý do chọn bán gradient: hướng đầy đủ dẫn tới $-\tfrac73$, sai số ≈ 10,5 | Chưa làm | Vẫn là chỗ hổng lớn nhất |
| 3-03 | Đưa câu "không là gradient của sai số giá trị" ra khỏi trang, gọi tên "nửa bình phương sai số TD" | Đã làm; câu kia chuyển sang 3-06 kèm căn cứ $w_{\mathrm{TD}}\ne w_{\mathrm{MC}}$ | **Tốt.** Câu hỏi cho tác giả lần trước về chữ "nói chung" đã được giải quyết. |
| 3-04 | Ghi chú lượt bị cắt đủ nghĩa; rút "Hai chỗ đổi" | "▷ lượt bị cắt ở L vẫn dùng"; "Dòng tô: chỗ đổi." | **Một phần:** ghi chú vẫn chưa nói *vì sao* dùng được; "Dòng tô: chỗ đổi." là cụm cụt |
| 3-04 | "▷ dữ liệu theo chính sách" ở dòng 2.2 | Chưa làm | Nhẹ, vì "$A_t\sim\pi(\cdot\mid S_t)$" đã ngầm nói điều này |
| 3-05 | Đổi tiêu đề cột Monte Carlo, tô xám | Đổi thành "$w$ Monte Carlo, sửa khi hết lượt"; chưa tô xám | **Khá** |
| 3-05 | Câu "ở hàng thứ ba, mục tiêu đã dùng $w$ vừa sửa" | Chưa làm | — |
| 3-05→3-06 | Câu nối: vì sao $-5$ chưa phải điểm tới | 3-05 giải thích $-5$; 3-06 mở bằng "Khi bước học giảm dần, $w$ tới chỗ trung bình bằng 0." | **Tốt:** chỗ chuyển đã có lý do |
| 3-06 | Nghĩa của $\mathbf A$, $\mathbf c$ qua $\Sigma_\mu$, $z_\mu$; giảm ký hiệu nội dòng | Chưa làm; nay có 7 ký hiệu nội dòng | Chưa đạt |
| 3-07 | Tách hai trang, dòng chứng minh, hình bậc thang, ghi số $-0{,}945$, nối $r_\pi$ | Chưa làm | Chưa đạt; trang vẫn vượt trần phần tử mới và ký hiệu nội dòng |
| 3-08 | Hình so sánh hướng trung bình MC và TD; giải thích "xác định dương"; giảm ký hiệu | Đã giải thích cho $d=1$ ("với $d=1$ là $\mathbf A>0$"), đã viết giả thiết bằng chữ; chưa thêm hình MC | **Một phần;** còn 5 ký hiệu nội dòng |
| 3-09 | Chuyển sang Phụ lục, bổ sung bước chéo trội và thay số | Vẫn ở phần giảng; bước 4 nay ghi "$B+B^\top$ chéo trội" | **Một phần:** đã nêu phần đối xứng, chưa nói vì sao chéo trội ⇒ xác định dương, chưa có số |
| 3-10 | Hàng "giả thiết", thay số vào cận, dòng liên hệ thực tế (Samuel) | Chưa làm | — |
| 3-11 | Hình vào ⟨bấm 1⟩; lời giải nói vì sao các phương án sai | Chưa làm: theo `mach.md`, hình không có ⟨bấm⟩, nhãn "tăng 1,3 %" hiện cùng đề | Chưa đạt; lỗi dễ sửa nhất |
| 3-12 | Giảm ký hiệu nội dòng | Còn 4 | **Tốt** |

Tóm lại: các sửa nhỏ về chữ đã làm hầu hết và làm tốt (3-00, 3-01, 3-02, 3-05, 3-12, phần lớn 3-03). Các sửa về cấu trúc và lý do thì gần như chưa làm: lý do bán gradient ở 3-03, nghĩa $\mathbf A$, $\mathbf c$ ở 3-06, tách 3-07, chuyển 3-09, sửa 3-11.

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
| Câu hỏi, bài tập | L07-3-11, 3-12 | L07-5-09, 5-10; lời giải bài tổng hợp ở L07-5-11 (cuối mạch nội dung cuối) |

### Vòng rút gọn của mạch 3

| Yêu cầu của tác giả | Trang | Kết quả |
|---|---|---|
| Giới hạn Monte Carlo bằng một con số | 3-01 | **Đạt** ("trung bình 8 bước"), nhưng hình chưa mang số |
| Ý tưởng kèm một cập nhật tính tay | 3-01, 3-02 | Đạt |
| Chỗ thay đổi | 3-04 | Đạt (dòng tô) |
| Chạy tay trên cùng lượt | 3-05 | Đạt, hiện dần 8 lượt bấm |
| Điểm cố định TD, $\mathbf Aw=\mathbf c$ | 3-06, 3-07 | Đạt về nội dung; mệnh đề ở 3-07 thiếu dòng chứng minh |
| Tỉ số $\overline{\mathrm{VE}}$ | 3-11 | Chỉ có trong lời giải của "Câu hỏi:", và hình làm lộ đáp án |
| Đánh giá: điểm tới, hội tụ, chệch–phương sai, chi phí | 3-08, 3-10 | Đạt |
| Câu hỏi, bài tập (không lời giải trên trang) | 3-11, 3-12 | Đạt |

### Ranh giới với Bài 05–06 và giả thiết: đạt
- Mục tiêu TD dạng bảng chỉ được nhắc lại ("Nhắc lại:", 3-01).
- Hội tụ cần dữ liệu theo chính sách đang đánh giá (3-08), và $\mu$ sinh từ chính $P_\pi$ (3-09).
- "Không là gradient của $\overline{\mathrm{VE}}$" (3-06) có căn cứ số ở 3-07.
- Cận chỉ "ở nhiệm vụ tiếp diễn, với $\mu$ là phân bố dừng" (3-10, 3-11).
- Một chỗ nhỏ: câu mở 3-06 "Khi bước học giảm dần, $w$ tới chỗ…" khẳng định hội tụ trước định lý. Nên viết "Nếu $w$ hội tụ…", vì ở mạch 5 cùng dạng cập nhật này không có bảo đảm.

### Các chỗ lệch trình tự (điểm trừ "Mạch dẫn dắt")
1. **3-03 → 3-04:** phi ví dụ dừng ở "nên không là bán gradient" rồi sang listing, không nói vì sao chọn bán gradient. Đây là chỗ chuyển thiếu lý do.
2. **3-06 → 3-07:** 3-06 kết luận "không tại $w_{\mathrm{MC}}$" nhưng căn cứ $\mathbf Aw_{\mathrm{MC}}\ne\mathbf c$ nằm ở 3-07. 3-07 lại mở toán tử Bellman chiếu mà không nói nó trả lời câu gì (vì sao gọi là "điểm cố định", điểm TD nằm đâu so với $v_\pi$).
3. **3-11:** tỉ số $\overline{\mathrm{VE}}$ là kết quả của cải tiến, nhưng chỉ có trong lời giải; hình parabol hiện ngay cùng đề (không ⟨bấm⟩) nên lộ đáp án b.

Chỗ lệch "−5 → $w_{\mathrm{TD}}$" và "giới hạn thiếu con số" của lần trước đã sửa xong.

---

## Khung khái niệm và yêu cầu chung

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Cập nhật bán gradient | 3-02 | 3-02 ($w=\tfrac12$) | 3-03 (hướng đầy đủ, vi phạm đúng "giữ mục tiêu") | 3-04 (dạng bảng là trường hợp riêng), 3-06 (không là gradient của $\overline{\mathrm{VE}}$) | **Thiếu** |
| Điểm cố định TD | 3-06 (ngầm, không có nhãn "Định nghĩa.") | $-\tfrac{36}{35}$ | $w_{\mathrm{MC}}$ (3-07) | 3-08, 3-10, 3-11 | **Thiếu** (LSTD là phương pháp, không phải ứng dụng) |
| Toán tử Bellman chiếu | 3-07, bằng lời | Hình 3-07 | Điểm MC "không trở lại" | Mệnh đề, chưa có chứng minh | **Thiếu** |

Yêu cầu chung:
- **Trường hợp riêng:** "TD(0) dạng bảng là trường hợp riêng với đặc trưng chỉ thị" có ở 3-00 và 3-04, đạt. Gộp trạng thái dùng ở bài tập 3-12, đạt. Còn thiếu hệ quả hay nhất của quan hệ này: khi $v_\pi$ biểu diễn được (đặc trưng chỉ thị), $\Pi$ không làm gì nên điểm TD trùng điểm MC. Hệ quả này cũng giải thích phương án a của câu hỏi 3-11.
- **Cụm cụt:**
  - "Dòng tô: chỗ đổi." (3-04).
  - "…: không là gradient của $\overline{\mathrm{VE}}$" (3-06) thiếu chủ ngữ ("hướng cập nhật trung bình của TD").
  - "Một lượt dài trung bình 8 bước." (3-01) chưa nói hệ quả.
- **Tên ở lần dùng đầu:**
  - "Toán tử Bellman" ở 3-07 không có nhãn "Nhắc lại:", nên sinh viên không biết đây là kiến thức cũ hay mới.
  - $h$ (3-09) và "chéo trội" (3-09) chưa được giải thích.
  - "Phân bố dừng" (3-10) dùng lần đầu, không giải thích.
- **Mật độ** (đếm tay, tác giả nên chạy `deck_lint.py`):
  - 3-06: 7 ký hiệu nội dòng.
  - 3-07: khoảng 7 ký hiệu nội dòng; ít nhất hai phần tử mới ($\Phi$ và $\Pi$; toán tử $\Pi T_\pi$ cùng mệnh đề).
  - 3-08: 5 ký hiệu nội dòng.
  - 3-09: từ 7 ký hiệu nội dòng trở lên.
  - 3-10: hai phần tử mới (cận và LSTD), số âm tiết ước chừng sát hoặc vượt trần 80.

---

## Vấn đề và đề xuất theo trang

### L07-3-01
- Nối hai câu thành một: "Một lượt dài trung bình 8 bước, nên Monte Carlo gradient chờ trung bình 8 bước mới sửa $w$ lần đầu, và bỏ lượt bị cắt."
- **Hình:** thêm giá trị dưới mỗi hàng để giới hạn hiện thành số.
  - Hàng TD: $w$ sau từng chuyển $\tfrac12,\ \tfrac58,\ \tfrac98,\ -5$.
  - Hàng Monte Carlo: bốn ô "$w=0$" dọc mũi tên đứt, rồi ô $G$ ghi $(\tfrac74,-\tfrac12,-3,-10)$.
  - Nhãn ngắn ở hàng Monte Carlo: "4 chuyển, $w=0$".

### L07-3-02
Sửa dòng trực quan để khỏi sai nghĩa: "Trực quan. Mục tiêu chứa $w$ nhưng được coi như số cho trước, giống lợi tức; chỉ dự đoán ở $S_t$ bị kéo về nó."

### L07-3-03 (sửa trước hết)
- **Lý do chọn bán gradient:** thay câu "Nó lấy đạo hàm qua cả mục tiêu, nên không là bán gradient." bằng:
  > "Hướng này lấy đạo hàm qua cả mục tiêu. Theo nó ở mọi chuyển, $w$ tới $-\tfrac73$, sai số giá trị ≈ 10,5; TD bán gradient: 6,55."

  Tôi đã tính lại độc lập:
  - Điểm dừng của hướng đầy đủ là $\mathbb E[R(x-\gamma x')]/\mathbb E[(x-\gamma x')^2]=-1{,}96875/0{,}84375=-\tfrac73$, với kỳ vọng lấy theo từng chuyển, có trọng số $\mu$.
  - Sai số giá trị: $6{,}460+\tfrac74(-\tfrac73+\tfrac{96}{119})^2\approx10{,}54$.

  Câu này thuộc ý "phi ví dụ vi phạm đúng một thuộc tính" và cho sinh viên lý do bằng số. Để giữ trần 40, rút câu đầu thành "Chuyển thứ hai, từ $w=\tfrac12$."
- **Hình:** ghi hệ số lên cạnh: $w\to\hat v(\mathrm N)$ "×2", $w\to\hat v(\mathrm M)$ "×1", $\hat v(\mathrm M)\to$ mục tiêu "×½", hai cạnh vào $\delta$ ghi "−" và "+". Khi đó $\tfrac12$ và $-\tfrac18=-\tfrac14\cdot\tfrac12\cdot1$ đọc được ngay trên hình.

### L07-3-04
- "Dòng tô: chỗ đổi." → "Các dòng tô khác MC-GRADIENT."
- "▷ lượt bị cắt ở L vẫn dùng" → "▷ lượt bị cắt vẫn có mục tiêu". Cụm mới gắn dòng 2 của MỤC-TIÊU-TD với giới hạn đã nêu ở 3-01.

### L07-3-05
- Thêm một câu, chỉ thêm một ký hiệu nội dòng: "Mục tiêu ở hàng thứ ba đã dùng $w$ vừa sửa ở hàng thứ hai." Có thể gạch dưới số $\tfrac54$ trong cột $Y_t$ kèm nhãn nhỏ "$\hat v(\mathrm N)$ tại $\tfrac58$".
- Tô xám ba hàng đầu của mỗi lượt trong cột Monte Carlo, để khớp với tiêu đề "sửa khi hết lượt".

### L07-3-06
- Câu mở: "Nếu hội tụ khi bước học giảm dần, tham số dừng ở chỗ cập nhật trung bình bằng 0." Câu này bớt một ký hiệu và đúng giả thiết.
- Mệnh đề: "$S_t$ theo $\mu$, $x_t=x(S_t)$" → "Trạng thái theo $\mu$, $x_t$ là đặc trưng ở bước $t$".
- Dòng trực quan đổi thành căn cứ ngay trên trang (đồng thời bỏ được dòng $\mathbf Aw_{\mathrm{MC}}$ khỏi 3-07):
  > "Diễn giải: tại $w_{\mathrm{MC}}$, $\mathbf c-\mathbf Aw\approx-0{,}24\ne0$: hướng TD trung bình không là gradient của $\overline{\mathrm{VE}}$."

  Số: $-\tfrac98+\tfrac{15}{17}=-\tfrac{33}{136}$.

  Sau ba sửa này, trang còn khoảng 4 ký hiệu nội dòng.

### L07-3-07 (tách thành hai trang, xem phương án trang)
- **3-07a "Chiếu theo phân bố ghé":**
  - Hình: lớp 1 hiện có (đường thẳng, $v_\pi$, nét đứt tới MC).
  - Ký hiệu: "$\Phi$ xếp các $x(s)$ thành hàng; xe đua: $\Phi=(1;2)$."
  - Câu: "$\Pi v$ là điểm trên đường gần $v$ nhất theo sai số cân $\mu$; $\Pi v_\pi=\Phi w_{\mathrm{MC}}$." Phần tử mới duy nhất là $\Pi$, và câu này nối thẳng với $\overline{\mathrm{VE}}$ của mạch 2.
- **3-07b "Điểm cố định của $\Pi T_\pi$":**
  - "Nhắc lại:" $T_\pi v=r_\pi+\gamma P_\pi v$, với $r_\pi=(\tfrac32;-\tfrac92)$ là cột $\mathbb E[R_{t+1}]$ ở 3-06, và $P_\pi$ là đồ thị ở L07-2-04.
  - **Dòng chứng minh:** $\Pi T_\pi(\Phi w)=\Phi\,\Sigma_\mu^{-1}(\mathbf c+\gamma\,\mathbb E[x_tx_{t+1}^\top]w)$. Biểu thức này bằng $\Phi w$ khi và chỉ khi $(\Sigma_\mu-\gamma\,\mathbb E[x_tx_{t+1}^\top])w=\mathbf c$, tức $\mathbf Aw=\mathbf c$. Xe đua: $\tfrac{56}{32}-\tfrac{21}{32}=\tfrac{35}{32}$. Dòng này cũng trả lời "$\mathbf A$ đo gì".
  - **Hình bậc thang** thay ô phóng to:
    - trục ngang $w$, trục đứng "$w$ sau một lần $\Pi T_\pi$";
    - đường $y=-\tfrac9{14}+\tfrac38w$ và đường chéo $y=w$;
    - bậc thang từ $w_{\mathrm{MC}}=-0{,}807$ qua $-0{,}945$, $-0{,}997$, $-1{,}017$ tới giao điểm $-1{,}029$;
    - chú thích: "MC không là điểm cố định; mỗi lần áp, khoảng cách tới điểm TD còn $\tfrac38$."
  - Nếu giữ ô phóng to thì ghi $-0{,}945$ cho điểm cam.
  - Một dòng tính chất: "$v_\pi$ nằm trên đường (vd. đặc trưng chỉ thị) thì điểm TD trùng điểm MC."

### L07-3-08
- **Hình:**
  - Ghi "$=\mathbf c$" cạnh mũi tên $-\tfrac98$ tại $w=0$, và "độ dốc $-\mathbf A$" trên đường hướng trung bình.
  - Thêm nét đứt màu khác cho hướng trung bình Monte Carlo $z_\mu-\Sigma_\mu w=\tfrac74(w_{\mathrm{MC}}-w)$: điểm không ở $-0{,}807$, giá trị $-\tfrac{24}{17}$ tại $w=0$, đặt cạnh $-\tfrac98$.
  - Chú thích: "Hai hướng trung bình có điểm không khác nhau." Đây là hình cho câu "không là gradient của $\overline{\mathrm{VE}}$".
- "với $d=1$ là $\mathbf A>0$" → "với một đặc trưng là $\mathbf A>0$" để còn 4 ký hiệu nội dòng.
- Nếu chuyển 3-09 sang Phụ lục, thêm "(Phụ lục)" sau "xác định dương".

### L07-3-09 (chuyển sang Phụ lục sau "Tài liệu tham khảo")
Ở Phụ lục, bổ sung:
- Bước còn thiếu: "Ma trận đối xứng có chéo dương và mỗi tổng hàng dương thì xác định dương. Đặc trưng độc lập nên $\Phi w\ne0$ khi $w\ne0$, do đó $w^\top\mathbf Aw=\tfrac12(\Phi w)^\top(B+B^\top)\Phi w>0$."
- "$h$: phân bố trạng thái đầu (xe đua: luôn Mát)."
- Dòng thay số, nối với bảng 3-06:
  - $B=\begin{pmatrix}\tfrac{15}{32}&-\tfrac3{32}\\-\tfrac1{32}&\tfrac7{32}\end{pmatrix}$;
  - tổng hàng $(\tfrac{12}{32};\tfrac6{32})$, tổng cột $(\tfrac{14}{32};\tfrac4{32})=(1-\gamma)\mu^\top+\tfrac{\gamma}{8}h^\top$;
  - $B\Phi=(\tfrac9{32};\tfrac{13}{32})$, đúng cột $\mu\cdot(x_t-\gamma\,\mathbb E[x_{t+1}])$ của 3-06, nên $\mathbf A=\tfrac9{32}+2\cdot\tfrac{13}{32}=\tfrac{35}{32}$.

### L07-3-10
- Bỏ dòng LSTD (chuyển vào ghi chú) để trang còn một phần tử mới và có chỗ cho dòng **liên hệ thực tế**: "Samuel (1959), cờ đam: giá trị một thế cờ được sửa theo dự đoán ở thế cờ sau, một dạng mục tiêu TD." Nguồn đã có ở L07-1-09 và trong "Tài liệu tham khảo".
- Sau cận, thêm nửa dòng: "Xe đua có kết thúc: cận không áp dụng." Nhờ đó phương án d ở 3-11 có căn cứ đã thấy trước.

### L07-3-11
- Đặt hình parabol vào ⟨bấm 1⟩ cùng lời giải.
- Lời giải: "b. c không thể vì $w_{\mathrm{MC}}$ là đáy; d: cận chỉ cho nhiệm vụ tiếp diễn." Dưới công thức ghi "$\tfrac74=\Sigma_\mu$, như ở trang giới hạn Monte Carlo".

### L07-3-12
Đạt. Có thể ghi số bài theo tệp bài tập (như L07-5-10 ghi "Bài tập 07.6") để sinh viên tìm lời giải.

---

## Phương án trang

Đếm theo `cac-mach-khac.md`: 10 + 17 + 13 + 12 + 12 + 8 = 72 trang, đúng trần.

| Thay đổi | Số trang phần giảng |
|---|---|
| L07-3-09 chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo" (không tính trần) | −1 |
| L07-3-07 tách thành 3-07a và 3-07b | +1 |

Tổng vẫn 72 trang và 6 mạch, cộng thêm Phụ lục. Mọi đề xuất khác chỉ sửa trong trang hiện có.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Một câu hỏi làm rõ, không ảnh hưởng điểm: con số $-\tfrac73$, sai số ≈ 10,54 của hướng giảm đầy đủ (đề xuất ở L07-3-03) có lẽ chưa có trong ghi chú bài giảng. Nếu đưa lên mặt trang, tác giả có muốn thêm một đoạn ngắn vào ghi chú (Sutton–Barto §11.5, gradient phần dư ngây thơ) cho khớp không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: giới hạn đã có con số (8 bước, bỏ lượt bị cắt) và điểm kết (1,3 %) rõ, nhưng vì sao chọn bán gradient thay hướng đầy đủ vẫn không rút ra được ở 3-03. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước và lý do "có mục tiêu ngay sau mỗi chuyển" kể được, khớp listing và bảng chạy tay; bước then chốt $\mathbf Aw=\mathbf c$ ⇔ điểm cố định của $\Pi T_\pi$ (3-07) chỉ có công thức. |
| Mạch dẫn dắt | 8 | Mốc 8: chỗ chuyển $-5\to w_{\mathrm{TD}}$ đã có lý do, nhưng 3-03 → 3-04 thiếu kết luận, căn cứ của 3-06 nằm ở 3-07, và hình 3-11 lộ đáp án. |
| Trực quan hóa | 8 | Mốc 8: hình hai nhánh, mặt phẳng chiếu, trục kéo về mang ý chính; hình 3-01 chưa có số, phép lặp $\Pi T_\pi$ và so sánh hai hướng trung bình chưa được vẽ, 3-09 toàn chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có dòng thay số, còn $\mathbf A$, $\mathbf c$, $r_\pi$, $\Pi$, $B$ và hệ số $\tfrac74$ chưa có nghĩa hoặc chưa có số trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: điểm cố định, hội tụ, "không là gradient" đều có trực giác trên ví dụ; mệnh đề Bellman chiếu thiếu dòng chứng minh và 3-09 còn hổng bước chéo trội. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mục tiêu TD, cập nhật bán gradient, lượt bị cắt và dữ liệu theo chính sách đều gắn với ý tưởng hoặc định lý; chú thích lượt bị cắt chưa nói lý do bootstrap. |
