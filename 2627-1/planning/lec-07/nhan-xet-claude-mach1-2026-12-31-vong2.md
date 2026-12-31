# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 07", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 10 trang (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-09, L07-1-08, L07-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
Tôi đã đọc đủ 10 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Báo cáo ở dưới.

# Báo cáo góp ý (lần 2): Bài 07 · Mạch 1 (Mở đầu), L07-1-01 đến L07-1-10

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 10 trang, cùng những gì các bài trước đã dạy.)*

### 1. Ý đồ của phần này

Ở Bài 05–06, Monte Carlo và TD sửa từng ô $V(s)$, còn Sarsa và Q-learning sửa từng ô $Q(s,a)$. Mỗi lần cập nhật chỉ đổi một ô (L07-1-02). Với Lunar Lander, bảng có 9 216 ô. Sau 1 958 lượt mới có 20,6 % số ô được ghé, 7 320 ô còn lại chưa ghé lần nào. Sửa một ô thì ô kề vẫn giữ nguyên, nên phần lớn bảng không học được gì (L07-1-05). Vì vậy bài thay bảng tra bằng xấp xỉ hàm, trong đó mọi trạng thái dùng chung tham số $w$. Từ đó có hai bài toán. Bài toán dự đoán: làm cho $\hat v(s,w)$ gần $v_\pi$ ở những trạng thái hay ghé. Bài toán điều khiển: chọn hành động theo $\hat q(s,a,w)$ mà không cần biết xác suất chuyển (L07-1-06). Phần này đi từ giới hạn của bảng, qua hai bài toán, ví dụ xe đua một tham số (L07-1-07), các ứng dụng (L07-1-09) và việc một cập nhật lan sang trạng thái khác (L07-1-08), rồi dừng ở câu hỏi trung tâm (L07-1-10).

Những chỗ không kể lại được:
- Số 9 216 ô do những biến nào, mỗi biến chia mấy mức mà ra: **không rút ra được từ trang chiếu (L07-1-05)**.
- Trạng thái của Lunar Lander là liên tục, và bảng có được là nhờ chia lưới. Trang không nói ý này, nên sinh viên không thấy giới hạn "không gian liên tục": **không rút ra được từ trang chiếu (L07-1-05)**.
- "1 958 lượt thật" khác lượt thường ở đâu: **không rút ra được từ trang chiếu (L07-1-05)**.
- Trang định nghĩa xấp xỉ hàm là "mọi trạng thái dùng chung tham số", ngay sau lại nói bảng tra là "trường hợp mỗi trạng thái một tham số". Hai câu này mâu thuẫn: không dùng chung thì sao là một trường hợp của dùng chung. Sinh viên không biết bảng tra là phi ví dụ hay là trường hợp riêng: **không rút ra được từ trang chiếu (L07-1-05)**.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại được | Không rút ra được |
|---|---|---|
| **Monte Carlo / TD(0) dạng bảng** (nhắc lại, L07-1-02) | Ý tưởng: dời giá trị cũ của ô một phần về phía mục tiêu. Các bước: lập mục tiêu, lấy mục tiêu trừ giá trị cũ, nhân với một hệ số rồi cộng vào ô. Monte Carlo dùng lợi tức $G_t$ làm mục tiêu; TD dùng công thức thứ hai. Mỗi cập nhật chỉ đổi một ô. | $\alpha$ là gì; $R_{t+1}$, $\gamma$, $V(S_{t+1})$ đo gì; vì sao TD không phải chờ hết lượt (L07-1-02). |
| **Sarsa, Q-learning dạng bảng** (L07-1-02) | Hai phương pháp này sửa ô $Q(s,a)$. | Mục tiêu của mỗi phương pháp. Sinh viên phải nhớ lại từ Bài 06 mới hiểu nhãn "đích tham lam" ở L07-1-04. Chỉ nhắc lại như vậy là đúng ranh giới; đây chỉ là chỗ nối. |
| **Xấp xỉ hàm với một đặc trưng** (L07-1-05, 1-07, 1-08) | Ý tưởng: dự đoán bằng $w$ nhân mức nóng. Cách làm: chọn đặc trưng từ trước, học $w$ từ các lượt. Giả sử một cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$; khi đó dự đoán ở Nóng tăng gấp đôi, tức $\tfrac78$. Cách này giải được vấn đề vì trạng thái chưa ghé vẫn được cập nhật theo. Khác bảng tra ở chỗ ô kề cũng đổi. Mặt trái là $w$ và $2w$ luôn cùng dấu, nên không khớp được cả hai giá trị thật. | Mức tăng $\tfrac78$ đẩy Nóng ra xa giá trị thật $-\tfrac{84}{17}$. Cả hai số có trên trang nhưng hệ quả không được nói ra (L07-1-08). |
| **Bài toán điều khiển** (L07-1-04, 1-06) | Học $w$ rồi chọn hành động theo $\hat q$. Hình nhỏ ở L07-1-04 cho thấy ở Mát có hai ô "$\hat q$ chậm" và "$\hat q$ nhanh" để so sánh. | $\hat q$ là gì: trang không gọi nó là giá trị hành động có tham số. Vì sao so hai ô $\hat q$ thì không cần xác suất chuyển: trang không nối hai ý này (L07-1-06). |
| **Bốn thuật toán trên sơ đồ** (L07-1-04) | Biết thứ tự các thuật toán và lý do trên từng mũi tên: học sau mỗi chuyển, chọn hành động, đích tham lam. Biết thuật toán nào học theo chính sách, thuật toán nào học khác chính sách. | "Bán gradient", "cân theo lần ghé" nghĩa là gì (L07-1-04). |

### 3. Các công thức chính

- **Cập nhật dạng bảng (L07-1-02).** Kể lại được: (1) là "mục tiêu trừ giá trị cũ", $Y$ màu tím là mục tiêu, $G_t$ là lợi tức, và kết quả là giá trị cũ dịch về phía $Y$. Phần còn lại thì $\alpha$ không có nhãn; $R_{t+1}$ màu cam, $\gamma$ màu xanh dương, $V(S_{t+1})$ không có nhãn; nghĩa của mục tiêu TD (thưởng vừa nhận cộng giá trị trạng thái kế đã chiết khấu) không có trên trang: **không rút ra được từ trang chiếu (L07-1-02)**.
- **$\hat v(s,w)=w\,x(s)$ (L07-1-07).** Kể lại đủ: $w$ là tham số chung, $x$ là mức nóng (1, 2, 0), $w=0$ cho cả hai dự đoán bằng 0, còn giá trị thật lấy từ Bài 04. Câu "cùng dấu" giải thích vì sao không khớp được.
- **$\hat v(\mathrm N,w)=2w:\ 0\to\tfrac78$ (L07-1-08).** Kể lại được, vì $\tfrac7{16}$ giờ là giả thiết ("Giả sử"). Ý "đi xa giá trị thật" thì sinh viên phải tự suy ra.
- **"Lunar Lander thay 9 216 ô bằng 156 hệ số" (L07-1-09).** Số 156 không có đường tính: **không rút ra được từ trang chiếu (L07-1-09)**. Đây là chỗ nhỏ.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L07-1-02: sửa "sửa ô cặp" | ✓ Tốt | Giờ là "sửa ô $Q(s,a)$". |
| L07-1-02: thêm câu "các ô khác giữ nguyên" | ✓ Tốt | "Mỗi cập nhật chỉ đổi một ô." chuẩn bị đúng cho L07-1-05. |
| L07-1-02: chú giải màu, nhãn $G_t$ | △ Một phần | Có nhãn (1) tô màu và "$G_t$: lợi tức". Còn thiếu $\alpha$, $R_{t+1}$, $\gamma$, $V(S_{t+1})$, và màu cam, xanh dương chưa có chú giải. |
| L07-1-03: giải thích sai số giá trị, điểm cố định TD, bộ ba bất ổn | ✗ Chưa làm | Trang vẫn như cũ. |
| L07-1-04: thêm thẻ tính chất cho hàng điều khiển | ✓ Tốt | Thêm "tính chất: Đặc trưng cặp $x(s,a)$". |
| L07-1-04: ghi lý do trên mũi tên | ✓ Tốt | Có "học sau mỗi chuyển", "chọn hành động", "đích tham lam". Thêm hình nhỏ Mát → $\hat q$ chậm / $\hat q$ nhanh, "so sánh hành động"; hình này cho bài toán điều khiển một ví dụ sơ khởi. |
| L07-1-04: thêm nhãn cho "bán gradient" | ✗ Chưa làm | |
| L07-1-05: tiêu đề "Giới hạn của bảng tra" | ✓ Tốt | "Giới hạn của bảng tra ở Bài 05–06" nối đúng với bài trước. |
| L07-1-05: câu "một số cho mỗi trạng thái hay mỗi cặp" | △ | Có "lưu mỗi trạng thái một số", thiếu "hay mỗi cặp". |
| L07-1-05: phép nhân ra 9 216, nghĩa của "lượt kết thúc thật" | ✗ | Nhãn rút còn "1 958 lượt thật", nên còn khó hiểu hơn. |
| L07-1-05: tỉ lệ ô chưa học | ✓ | Có "7 320 ô chưa ghé". |
| L07-1-05: quan hệ trường hợp riêng, phi ví dụ | △ Chưa đạt | Có thêm câu về bảng tra nhưng dùng chữ "trường hợp" thay cho "trường hợp riêng", và vẫn mâu thuẫn với định nghĩa "dùng chung" ngay trên. |
| L07-1-05: hình đối chiếu bảng tra với dùng chung $w$ | ✗ | Hình phải chỉ vẽ phía bảng tra. |
| L07-1-06: giảm mật độ | ✓ Tốt | Còn 4 ký hiệu nội dòng, khoảng 37 âm tiết. |
| L07-1-06: thay bảng chữ bằng hình hai hàng, có ví dụ điều khiển | ✗ | Trang vẫn chỉ có chữ. |
| L07-1-06: giải thích $\hat q$, "đặc trưng"; nối "không cần xác suất chuyển" với $\hat q$ | ✗ | |
| L07-1-07: chú giải nh/ch, "hai lượt của Bài 05", nối với $\hat v$, câu lý do "cùng dấu" | ✓ Tốt | Đủ cả bốn ý; thêm "?: xác suất bị che" và "(Bài 04)" cho giá trị thật. |
| L07-1-07: hình mặt phẳng $(w;2w)$ | ✗ (chấp nhận được) | Câu lý do đã thay được vai trò của hình; hình mặt phẳng đã có ở L07-3-07. |
| L07-1-08: viết "Giả sử …" | ✓ Tốt | Số $\tfrac7{16}$ không còn trông như con số phải tự tính. |
| L07-1-08: đổi chỗ với L07-1-09 | ✓ Tốt | Thứ tự ứng dụng → tính chất đã đúng. |
| L07-1-08: hình hai cột, ý "xa giá trị thật" | △ | Đặt $v_{\pi_{\mathrm{deu}}}(\mathrm N)=-\tfrac{84}{17}$ cạnh $\tfrac78$ nhưng không nói ra hệ quả. |
| L07-1-09: nối với 9 216 ô | ✓ Tốt | Có "thay bảng 9 216 ô bằng 156 hệ số". |
| L07-1-09: giải thích Fourier bậc 3, mã hóa ô xếp; thêm cột kết quả | ✗ | |
| L07-3-01: nêu giới hạn của Monte Carlo bằng một con số (mạch khác) | ✓ | "Một lượt dài trung bình 8 bước." |
| L07-4-08: chuyển ý chệch, phương sai sang trang đánh giá (mạch khác) | ✓ | L07-4-08 giờ chỉ còn các điểm cài đặt. |

Nhìn chung, các sửa đổi về **trình tự** và **mật độ** đã làm tốt. Các sửa đổi về **giải thích tên mới** (L07-1-03, 1-04, 1-06, 1-09) và **trực quan hóa** (L07-1-05, 1-06) phần lớn chưa làm.

---

## Kiểm trình tự NT-RL-14 cho cả bài (hai bài toán, mười bước)

| Bước | Dự đoán | Điều khiển |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 ✓ | △ Chỉ có hình nhỏ ở L07-1-04, đứng *trước* trang bài toán. Ví dụ trên xe đua đến L07-4-02 mới có. |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09 ✓; L07-4-03 lặp lại DRAM và Flappy Bird (có thêm kết quả) |
| 4. Tính chất | L07-2-01…2-07 ✓ | L07-4-02, 4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Trang "Thuật toán." | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| 8. Cài đặt | L07-2-11 ✓ | L07-4-08 ✓ (đã sửa) |
| 9. Đánh giá | L07-2-12…2-14 ✓ (điểm tới là cực tiểu của $\overline{\mathrm{VE}}$) | L07-4-09 ✓ |
| 10. Cải tiến, vòng rút gọn | TD(0): giới hạn có con số (3-01, đã sửa), ý tưởng (3-02), chỗ đổi được tô (3-04), chạy tay cùng lượt (3-05), $\mathbf A\mathbf w=\mathbf c$ (3-06), tỉ số $\overline{\mathrm{VE}}$ 1,3 % (3-11). Giả thiết đúng ghi chú: dữ liệu theo chính sách (3-08), không là gradient (3-03, 3-06), cận chỉ cho nhiệm vụ tiếp diễn (3-10) ✓ | Q-learning: con số $\tfrac{743}{729}$ (5-01), phản ví dụ phân kỳ (5-05, 5-06), bộ ba bất ổn (5-07, 5-08), "không có bảo đảm hội tụ chung" (5-04) ✓ |
| Câu hỏi / Bài tập | 1-08; 2-15/2-16; 3-11/3-12 ✓ | 4-10/4-11; 5-09/5-10; lời giải bài tổng hợp ở 5-11, cuối mạch nội dung cuối ✓ |

**Lệch trình tự thuộc mạch 1** (trừ vào "Mạch dẫn dắt"):
- **L07-1-06/1-07:** Bài toán điều khiển vẫn chưa có ví dụ trên xe đua đứng sau trang bài toán. Hình nhỏ ở L07-1-04 có giúp, nhưng nó nằm trước bài toán và không có số. Cách sửa: hình ở L07-1-06 (xem dưới).

**Ở các mạch khác** (chỉ ghi lại, không chấm): ứng dụng điều khiển ở L07-1-09 và L07-4-03 vẫn lặp nhau; bài 5-10/5-11 mang tên "tổng hợp" nhưng chỉ phủ mạch 5.

---

## Góp ý theo trang

Deck vẫn đúng 72 trang, ở trần. Mọi đề xuất dưới đây sửa trong trang đã có.

### L07-1-02 · Tiên quyết và quy ước
- **Vấn đề:** Trang đang ở khoảng 40 âm tiết. $\alpha$ và các thành phần của mục tiêu TD không có nhãn; màu cam và xanh dương không có chú giải.
- **Đề xuất:**
  - Thêm ngoặc dưới (2) cho $R_{t+1}+\gamma V(S_{t+1})$.
  - Viết dòng chú giải: "(1) mục tiêu trừ giá trị cũ · $\alpha$: bước học · (2) thưởng cộng giá trị kế, chiết khấu". Tô chữ "thưởng" màu cam và "chiết khấu" màu xanh dương, như vậy chú giải màu đủ luôn mà không thêm dòng.
  - Để bù số âm tiết, bỏ "(sai phân thời gian)": TD là tên giữ tiếng Anh và đã dạy ở Bài 05.

### L07-1-03 · Mục tiêu học tập
- **Vấn đề:** Trang vẫn như cũ. "Sai số giá trị", "điểm cố định TD", "bộ ba bất ổn" xuất hiện lần đầu mà không có giải thích (yêu cầu "mọi tên được giải thích ở lần dùng đầu").
- **Đề xuất** (trần 80, hiện khoảng 45 âm tiết):
  - "Đánh giá hàm xấp xỉ bằng sai số giá trị, bình phương sai số cân theo tần suất ghé."
  - "So sánh cực tiểu của sai số giá trị với điểm cố định TD, nơi cập nhật TD trung bình bằng 0."
  - "Nhận ra bộ ba bất ổn (xấp xỉ hàm, bootstrap, học khác chính sách) trong một thuật toán."

### L07-1-04 · Nội dung
- **Đã tốt:** thẻ tính chất cho cả hai hàng, lý do trên mũi tên, hai hình nhỏ $\hat v$ / $\hat q$.
- **Đề xuất tinh chỉnh:**
  - Ba nhãn mũi tên đang dùng ba kiểu khác nhau: "học sau mỗi chuyển" nói về cải tiến, "chọn hành động" nói về nhu cầu, "đích tham lam" nói về mục tiêu. Nên viết cả ba theo kiểu *giới hạn mở khối sau*, đúng như Lớp 3 của sơ đồ neo L07-6-01: "chờ hết lượt", "chưa chọn hành động", "giá trị thăm dò". Như vậy trang Nội dung và trang Tổng kết soi gương nhau.
  - Dưới chữ "bán gradient" của ba khối, thêm nhãn "giữ mục tiêu cố định" (5 âm tiết).

### L07-1-05 · Giới hạn của bảng tra ở Bài 05–06 (sửa trước tiên)
- **Vấn đề:**
  1. Định nghĩa và câu "trường hợp" mâu thuẫn nhau (xem mục Kể lại). Trang chưa dùng chữ "trường hợp riêng", và khái niệm xấp xỉ hàm chưa có phi ví dụ rõ.
  2. Thiếu "hay mỗi cặp" và ý "trạng thái liên tục".
  3. 9 216 ô không có đường tính; "lượt thật" khó hiểu.
  4. Hình phải chỉ vẽ phía bảng tra, chưa có phía đối chiếu.
- **Đề xuất** (giữ khoảng 40 âm tiết):
  - Câu đầu: "Bảng tra (lookup table) lưu một số cho mỗi trạng thái hay cặp."
  - Hình trái: trên thanh, ghi phép nhân các mức chia của từng biến liên tục cho ra 9 216 (tác giả điền các thừa số). Mỗi nhãn ≤ 5 âm tiết, ví dụ "biến liên tục, chia lưới"; đổi "1 958 lượt thật" thành "sau 1 958 lượt".
  - Hình phải thành hai ô nhỏ cùng một trục trạng thái:
    - "bảng tra": một cột nhô lên ở điểm vừa sửa, cột kề viền đứt, ghi "không đổi";
    - "dùng chung $w$": một đường thẳng nghiêng lên, cả trạng thái kề cũng đổi.
  - Câu cuối, gỡ mâu thuẫn bằng hai tầng: "Xấp xỉ hàm (function approximation): ít tham số hơn trạng thái, nên các trạng thái dùng chung. Bảng tra là trường hợp riêng, mỗi trạng thái một tham số, nên không lan."
  - Với cách viết này, bảng tra vừa là trường hợp riêng của dạng có tham số, vừa là phi ví dụ vi phạm đúng một thuộc tính (dùng chung) của xấp xỉ hàm. Điều này khớp với L07-2-02.

### L07-1-06 · Hai bài toán với xấp xỉ hàm (sửa trước tiên)
- **Vấn đề:**
  - Trang chỉ có chữ.
  - $\hat q$ chưa được gọi tên. "Đặc trưng chọn trước" là cụm cụt.
  - Ý "không cần xác suất chuyển" không nối với lý do dùng $\hat q$.
  - Bài toán điều khiển chưa có ví dụ trên xe đua.
- **Đề xuất:** Thay bảng bằng hình hai hàng, phóng to hai hình nhỏ đã có ở L07-1-04 để sinh viên nhận ra ngay.
  - **Hàng dự đoán:** dải lượt nhỏ "lượt của $\pi$" → khối $w$ → hai cột $\hat v(\mathrm M)=w$ và $\hat v(\mathrm N)=2w$, mỗi cột có vạch $v_\pi$. Nhãn: "gần $v_\pi$ nơi hay ghé".
  - **Hàng điều khiển:** nút Mát, hai mũi tên chậm/nhanh → hai ô $\hat q(\mathrm M,\text{chậm})$ và $\hat q(\mathrm M,\text{nhanh})$ nối bằng dấu so sánh, nhãn "chọn ô lớn hơn". Đặt một nhánh mờ "$\hat v$ + xác suất ?" bị gạch, nhãn "cần mô hình".
  - Câu đầu: "Tác tử học $w$ từ các lượt; đặc trưng do người thiết kế chọn trước."
  - Dưới hàng điều khiển: "$\hat q$: giá trị hành động có tham số."
  - Hình này vừa sửa trang chỉ có chữ, vừa cho bài toán điều khiển một ví dụ trên xe đua ngay sau bài toán, sửa lệch trình tự. Nhãn trong hình ≤ 5 âm tiết nên số âm tiết giảm.

### L07-1-07 · Xe đua với một tham số
- **Đã tốt:** chú giải đủ, nguồn của giá trị thật, câu lý do "cùng dấu".
- **Vấn đề:**
  - Ngoài bảng có năm ký hiệu nội dòng ($\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, $x$, $w$, $2w$), vượt trần 4.
  - Tiêu đề cột bị ngắt dòng xấu: "$w=$ / $0$", "Giá trị thật (Bài / 04)".
  - Trang ở khoảng 40 âm tiết.
- **Đề xuất:**
  - Viết câu cuối là "Dự đoán ở Mát và Nóng luôn cùng dấu, nên không khớp hai giá trị thật trái dấu." Như vậy bớt được hai ký hiệu nội dòng, vì $w$ và $2w$ đã có trong bảng.
  - Rút tiêu đề cột thành "tại $w=0$" và "$v_\pi$ (Bài 04)", để bảng không phải ngắt dòng.

### L07-1-09 · Ứng dụng: hàm giá trị tuyến tính
- **Vấn đề:**
  - "Fourier bậc 3" và "mã hóa ô xếp" vẫn là tên mới chưa được giải thích.
  - Số 156 không có đường tính.
  - "Tuyến tính" xuất hiện lần đầu ở tiêu đề.
- **Đề xuất** (trang có khoảng 25 âm tiết):
  - Thêm biểu tượng cạnh mỗi loại đặc trưng, nhãn ≤ 5 âm tiết: ba sóng cos chồng nhau ghi "sóng cos của biến"; hai lưới lệch nhau, mỗi lưới tô một ô, ghi "lưới lệch nhau".
  - Câu thứ hai: "Lunar Lander thay bảng 9 216 ô bằng 156 hệ số Fourier." Thêm phép tính ra 156 dưới dạng nhãn ngắn (tác giả điền).

### L07-1-08 · Câu hỏi: một cập nhật ở Mát đổi gì ở Nóng
- **Đã tốt:** có "Giả sử", lời giải giải thích cả hai phương án sai, vị trí đã đúng trình tự.
- **Vấn đề:** Trang không nói ra hệ quả "Nóng đi xa giá trị thật". Hệ quả này là mầm cho sai số giá trị cân theo lần ghé ở mạch 2.
- **Đề xuất:**
  - Xếp ba phương án trên một hàng.
  - Ở khoảng trống bên phải, hiện cùng lời giải một hình hai thanh: Mát từ 0 lên $\tfrac7{16}$, vạch đích $\tfrac{24}{17}$ phía trên, nhãn "lại gần"; Nóng từ 0 lên $\tfrac78$, vạch đích $-\tfrac{84}{17}$ phía dưới, nhãn "ra xa". Nhãn ≤ 5 âm tiết nên không tăng số âm tiết.

### L07-1-10 · Vấn đề trung tâm
Trang đúng ngoại lệ NT11, không trừ điểm.

---

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | ✓ L07-1-01 |
| Giới hạn của Bài 05–06 | △ Có tiêu đề và "mỗi cập nhật chỉ đổi một ô". Thiếu "hay mỗi cặp" và "liên tục". Ý "không khái quát" chỉ nằm ở hình ("ô kề: không đổi"). |
| Hai bài toán $\hat v$, $\hat q$ | ✓ L07-1-06; $\hat q$ chưa được gọi tên |
| Ví dụ chung ($\pi$ chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt của Bài 05) | ✓ L07-1-07 (đã ghi "hai lượt của Bài 05") |
| Ứng dụng có nguồn | ✓ L07-1-09 (còn tên chưa giải thích) |
| "Câu hỏi:" | ✓ L07-1-08 |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế cho "xấp xỉ hàm" | △ Có định nghĩa (1-05), ví dụ (1-07), tính chất (1-08), thực tế (1-09). Phi ví dụ còn mâu thuẫn với câu "trường hợp". |
| Chữ "trường hợp riêng" | △ L07-1-05 viết "trường hợp", thiếu chữ "riêng" (L07-2-02 đã viết đúng) |
| Câu đủ nghĩa | △ "đặc trưng chọn trước" (1-06); "lượt thật" (1-05) |
| Không mã nội bộ, không huy hiệu số | ✓ |
| Tên được giải thích ở lần dùng đầu | ✗ sai số giá trị, điểm cố định TD, bộ ba bất ổn (1-03); bán gradient (1-04); $\hat q$ (1-06); Fourier bậc 3, mã hóa ô xếp (1-09) |
| Ranh giới với Bài 05–06 | ✓ chỉ nhắc lại |
| Mật độ | △ 1-07: năm ký hiệu nội dòng; 1-02, 1-05, 1-07 sát trần 40 âm tiết (ước lượng) |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Các câu dưới đây không ảnh hưởng điểm:
1. (Hỏi lại) Hình hai thanh $\tfrac7{16}$ / $\tfrac78$ hiện chỉ có ở L07-2-03. Nếu đưa một bản rút gọn lên L07-1-08 thì L07-2-03 có nên chỉ giữ mệnh đề và chỗ so với đặc trưng chỉ thị không?
2. (Hỏi lại) "Bài thực hành" (Lunar Lander, Flappy Bird) có được tính là "ứng dụng thực tế có nguồn" không?
3. Số 156 hệ số của Lunar Lander lấy từ cấu hình nào (số biến, bậc Fourier, cách ghép)? Cần thông tin này để ghi phép tính lên L07-1-09.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: tiêu đề "Giới hạn của bảng tra ở Bài 05–06" và câu "mỗi cập nhật chỉ đổi một ô" cho thấy vì sao cần xấp xỉ hàm, nhưng nguồn gốc 9 216 ô, ý "liên tục" và quan hệ bảng tra với xấp xỉ hàm (L07-1-05) vẫn không kể lại được từ trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: cơ chế dùng chung $w$ và cập nhật lan sang Nóng kể lại được bằng lời, nhưng mục tiêu TD ở L07-1-02 chỉ có công thức, và lý do $\hat q$ cho phép chọn hành động không cần mô hình chưa nằm trên L07-1-06. |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: thứ tự bài toán → ví dụ → ứng dụng → tính chất đã đúng, sơ đồ L07-1-04 có lý do trên mũi tên; còn một lệch là bài toán điều khiển chưa có ví dụ trên xe đua sau L07-1-06. |
| Trực quan hóa | 8 | Mốc 8: hình ở 1-04, 1-05, 1-07 mang ý chính, nhưng hai bài toán (1-06) vẫn chỉ có chữ, L07-1-05 chưa vẽ phía dùng chung để đối chiếu, và hệ quả ở L07-1-08 chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: $\hat v=w\,x(s)$ được thay số đủ trên xe đua và ở câu hỏi, mục tiêu và $G_t$ ở L07-1-02 đã có nhãn; còn $\alpha$, $R_{t+1}$, $\gamma$, $V(S_{t+1})$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: "không $w$ nào khớp" đã có dòng lý do "cùng dấu", cập nhật lan có dòng tính; riêng kết luận "bảng tra là trường hợp" (L07-1-05) không có lý do và đọc thành mâu thuẫn. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, cộng 0,5: sơ đồ L07-1-04 giờ có thẻ tính chất cho cả hai hàng và giới hạn dẫn sang khối sau; còn ý "không cần xác suất chuyển" (L07-1-06) chưa được nối với lý do dùng $\hat q$. |
