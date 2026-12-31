# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 07", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 10 trang (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-08, L07-1-09, L07-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 07" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L07-1-01, L07-1-02, L07-1-03, L07-1-04, L07-1-05, L07-1-06, L07-1-07, L07-1-08, L07-1-09, L07-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Báo cáo góp ý: Bài 07 · Mạch 1 (Mở đầu), L07-1-01 đến L07-1-10

---

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 10 trang, cùng những gì các bài trước đã dạy.)*

### 1. Ý đồ của phần này

Các phương pháp của Bài 05–06 (Monte Carlo, TD, Sarsa, Q-learning) ghi giá trị vào từng ô, mỗi ô ứng với một trạng thái hay một cặp (L07-1-02). Lunar Lander có trạng thái liên tục. Chia nó thành ô thì được 9 216 ô, và sau 1 958 lượt mới có 20,6 % số ô được ghé. Sửa một ô không làm ô kề đổi, nên phần lớn bảng không học được gì (L07-1-05). Vì vậy phần này đổi bảng tra lấy một hàm có tham số $w$ mà các trạng thái dùng chung. Từ đó nó đặt ra hai bài toán: dự đoán $v_\pi$ bằng $\hat v(s,w)$, và điều khiển bằng cách chọn tham lam theo $\hat q(s,a,w)$ (L07-1-06). Ví dụ là xe đua với một tham số, nơi không có $w$ nào khớp được cả hai giá trị thật (L07-1-07). Một cập nhật ở Mát làm đổi cả dự đoán ở Nóng (L07-1-08). Sau đó là các ứng dụng (L07-1-09) và câu hỏi trung tâm (L07-1-10).

Những chỗ không kể lại được:
- Số 9 216 được tạo ra thế nào (có những biến nào, mỗi biến chia mấy mức): **không rút ra được từ trang chiếu (L07-1-05)**.
- "Lượt kết thúc thật" khác lượt thường ở đâu: **không rút ra được từ trang chiếu (L07-1-05)**.
- Bảng tra có phải là một dạng xấp xỉ hàm không. Trang định nghĩa xấp xỉ hàm là "các trạng thái dùng chung tham số", mà bảng tra thì không dùng chung. Sinh viên không biết bảng tra là phản ví dụ hay là trường hợp riêng: **không rút ra được từ trang chiếu (L07-1-05)**.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại được | Không rút ra được |
|---|---|---|
| **Monte Carlo / TD(0) dạng bảng** (nhắc lại, L07-1-02) | Ý tưởng: dời giá trị cũ của ô một phần (đúng bằng bước học) về phía một mục tiêu. Các bước: đến trạng thái s, lập mục tiêu, lấy mục tiêu trừ giá trị cũ, nhân với bước học rồi cộng vào ô. Hai phương pháp khác nhau ở mục tiêu: Monte Carlo dùng $G_t$, TD dùng thưởng cộng giá trị ô kế. | Vì sao Monte Carlo phải chờ hết lượt còn TD thì không: trang không ghi $G_t$ là lợi tức của phần lượt còn lại (L07-1-02). |
| **Sarsa, Q-learning dạng bảng** (L07-1-02) | Chỉ biết rằng chúng "sửa ô cặp". | Mục tiêu của hai phương pháp và chỗ khác nhau giữa chúng (L07-1-02). Sinh viên phải nhớ lại từ Bài 06. |
| **Xấp xỉ hàm** (L07-1-05, 1-07, 1-08) | Ý tưởng: các trạng thái dùng chung tham số $w$, dự đoán bằng $w$ nhân đặc trưng. Các bước: chọn trước đặc trưng (ở xe đua là mức nóng), học $w$ từ các lượt. Một cập nhật ở Mát đổi $w$, nên dự đoán ở Nóng đổi gấp đôi. Nó giải được vấn đề vì trạng thái chưa ghé vẫn có dự đoán. Khác bảng tra ở chỗ ô kề cũng đổi. | $w$ được sửa theo quy tắc nào để tăng $\tfrac7{16}$ (L07-1-08). "Gần $v_\pi$ nơi hay ghé" được đo bằng gì (L07-1-06). |
| **Bốn thuật toán trên sơ đồ** (L07-1-04) | Biết tên, biết mục tiêu (lợi tức, mục tiêu TD), biết thuật toán nào học theo chính sách và thuật toán nào học khác chính sách. | "Bán gradient" và "cân theo lần ghé" nghĩa là gì. Vì sao mỗi khối dẫn sang khối sau (L07-1-04). |
| **Bài toán điều khiển** (L07-1-06) | Học $w$ để chính sách tham lam theo $\hat q$ có giá trị cao. | $\hat q$ là gì, và vì sao điều khiển cần $\hat q$ mà không dùng $\hat v$. Trang có nêu "không biết xác suất chuyển" nhưng không nối ý đó với $\hat q$ (L07-1-06). |

### 3. Các công thức chính

- **Cập nhật dạng bảng (L07-1-02).** (1) là giá trị cũ, (2) là bước học, (3) là mục tiêu trừ giá trị cũ. Kết quả: giá trị cũ dịch về phía $Y$. Sinh viên tự suy ra được ý này, nhưng trang không viết thành lời. $G_t$, $R_{t+1}$, $\gamma$, $V(S_{t+1})$ không có nhãn, còn màu tím, xanh lục, cam, xanh dương không được giải thích: **không rút ra được từ trang chiếu (L07-1-02)**, sinh viên chỉ dựa được vào trí nhớ.
- **$\hat v(s,w)=w\,x(s)$ (L07-1-07).** $w$ là tham số chung, $x$ là mức nóng (1, 2, 0). Khi $w=0$ cả hai dự đoán bằng 0, còn giá trị thật là $\tfrac{24}{17}$ và $-\tfrac{84}{17}$, trái dấu nhau. Kể lại được. Lý do "$w$ và $2w$ luôn cùng dấu" thì sinh viên phải tự nghĩ ra.
- **$\hat v(\mathrm N,w)=2w$, $2\cdot\tfrac7{16}=\tfrac78$ (L07-1-08).** Kể lại được. Số $\tfrac7{16}$ ở đâu ra thì **không rút ra được từ trang chiếu (L07-1-08)**. Trang cũng không cho biết mức tăng $\tfrac78$ đẩy Nóng ra xa giá trị thật $-\tfrac{84}{17}$, tức là ở đây khái quát hóa có hại.
- **"$\hat v(s,w)$ gần $v_\pi(s)$ nơi hay ghé" (L07-1-06).** Thước đo "gần" và trọng số "hay ghé" chưa được định nghĩa. Mạch mở đầu chưa định nghĩa là hợp lý, nhưng trang nên nói rõ đây là chỗ sẽ được đo.

---

## Nhận xét chung

**Điểm mạnh**
- Mạch mở đầu gọn: một trang động cơ có số liệu thật (L07-1-05), một trang hai bài toán, một ví dụ một tham số tính tay được, một câu hỏi kiểm đúng ý cốt lõi (lan cập nhật), ứng dụng có nguồn, và câu hỏi trung tâm.
- Câu "Không $w$ nào cho hai dự đoán trái dấu như giá trị thật" (L07-1-07) gieo sẵn mâu thuẫn mà sai số giá trị sẽ giải quyết ở mạch sau.
- Sơ đồ Nội dung (L07-1-04) có cùng hình dạng với sơ đồ neo ở Tổng kết (L07-6-01).
- Câu hỏi L07-1-08 có lời giải giải thích cả hai phương án sai.

**Các vấn đề chính**
1. Ngay ở trang định nghĩa xấp xỉ hàm, quan hệ giữa bảng tra và xấp xỉ hàm đã mập mờ (L07-1-05).
2. Bài toán điều khiển không có ví dụ trên xe đua trong mạch này.
3. Trang hai bài toán chỉ có chữ, và vượt trần mật độ (L07-1-06).
4. Có vài tên được dùng mà chưa giải thích: Fourier bậc 3, mã hóa ô xếp, bán gradient, $\hat q$.

**Ràng buộc trần:** deck hiện có 10 + 17 + 13 + 12 + 12 + 8 = **72 trang, đúng trần**. Mọi đề xuất dưới đây đều sửa trong trang đã có hoặc đổi chỗ trang, không thêm trang.

---

## Kiểm trình tự NT-RL-14 cho cả bài (hai bài toán, mười bước)

| Bước | Dự đoán | Điều khiển |
|---|---|---|
| 1. Bài toán | L07-1-06 ✓ | L07-1-06 (một dòng), L07-4-01 ✓ |
| 2. Ví dụ | L07-1-07 ✓ | **L07-4-02, không có trong mạch 1** ✗ |
| 3. Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, lặp lại ở L07-4-03 (△ lặp) |
| 4. Tính chất | L07-2-01…2-07 ✓ | L07-4-04 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| 6. Listing "Thuật toán." | L07-2-09 ✓ | L07-4-06 ✓ |
| 7. Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| 8. Cài đặt | L07-2-11 ✓ | L07-4-08 △ (lẫn ý đánh giá: chệch, phương sai) |
| 9. Đánh giá | L07-2-12…2-14 ✓ (điểm tới là cực tiểu của $\overline{\mathrm{VE}}$) | L07-4-09 ✓ |
| 10. Cải tiến, vòng rút gọn | TD(0): L07-3-01…3-11. Có $\mathbf A w=\mathbf c$, tỉ số $\overline{\mathrm{VE}}$ (3-11), cận chỉ cho nhiệm vụ tiếp diễn (3-10), giả thiết $\mu$ theo chính sách (3-08), hướng TD không là gradient (3-03) ✓. **Giới hạn của Monte Carlo chưa nêu bằng một con số** (3-01 chỉ ghi "chờ hết lượt 1") △ | Q-learning: L07-5-01…5-09. Có con số giới hạn của Sarsa $\tfrac{743}{729}$, phản ví dụ phân kỳ, bộ ba bất ổn, "không có bảo đảm hội tụ chung" ✓ |
| Câu hỏi / Bài tập | 2-15/2-16, 3-11/3-12 ✓ | 4-10/4-11, 5-09/5-10. Lời giải bài tổng hợp ở 5-11 ✓ (nhưng chỉ phủ mạch 5) |

**Lệch trình tự thuộc mạch 1** (trừ vào "Mạch dẫn dắt"):
- **L07-1-06/1-07:** Bài toán điều khiển đi thẳng từ bài toán sang ứng dụng (L07-1-09). Ví dụ của nó tới tận L07-4-02 mới có, nên thứ tự bài toán → ví dụ → ứng dụng bị đảo.
- **L07-1-08:** Câu hỏi này kiểm một tính chất (cập nhật lan sang trạng thái khác) nhưng đứng trước ứng dụng L07-1-09, nên thứ tự ứng dụng → tính chất bị đảo.
- **L07-1-04:** Sơ đồ có thẻ "tính chất" cho hàng dự đoán nhưng hàng điều khiển thì không, dù mạch 4 có trang tính chất (4-02, 4-04).

**Lệch ở các mạch khác** (chỉ ghi lại, không chấm):
- L07-3-01: thêm con số giới hạn, ví dụ "ở lượt 1, cập nhật đầu tiên tại Mát phải chờ 4 chuyển".
- L07-4-08: chuyển hai dòng chệch và phương sai sang trang đánh giá.
- L07-1-09 và L07-4-03 lặp ứng dụng điều khiển.
- Bài tổng hợp 5-10/5-11 chỉ dùng mảnh hai trạng thái.

---

## Góp ý theo trang

### L07-1-02 · Tiên quyết và quy ước
- **Vấn đề:**
  - Trang có tên "quy ước" nhưng không nêu quy ước nào. Bộ màu tím (mục tiêu), xanh lục (ước lượng), cam (thưởng), xanh dương ($\gamma$) được dùng suốt bài mà không có chú giải.
  - "Sửa ô cặp" là cụm cụt.
  - Trang chưa nêu ý cần cho L07-1-05: sửa một ô thì ô khác không đổi.
- **Đề xuất:**
  - Viết lại câu nhắc: "Nhắc lại: Monte Carlo và TD sửa ô $V(s)$; Sarsa và Q-learning sửa ô $Q(s,a)$ của cặp trạng thái–hành động."
  - Thêm "Diễn giải: giá trị cũ dịch một phần $\alpha$ về phía mục tiêu $Y$; các ô khác giữ nguyên."
  - Đặt chú giải màu thành bốn ô màu nhỏ, mỗi nhãn ≤ 5 âm tiết (mục tiêu, ước lượng, phần thưởng, hệ số chiết khấu), để không tăng số âm tiết.
  - Ghi chữ "lợi tức" dưới $G_t$.
  - Nếu Bài 01 đã đặt quy ước màu thì chỉ cần nhắc lại một dòng.

### L07-1-03 · Mục tiêu học tập
- **Vấn đề:** Lần đầu dùng các tên "sai số giá trị", "điểm cố định TD", "bộ ba bất ổn" không có giải thích. "Cực tiểu sai số" chưa đúng tên thuật ngữ. Mục 3 "thuật toán dự đoán và điều khiển" quá chung.
- **Đề xuất** (trang này trần 80, hiện khoảng 45 âm tiết):
  - "So sánh cực tiểu của sai số giá trị với điểm cố định TD, nơi cập nhật TD trung bình bằng 0."
  - "Nhận ra bộ ba bất ổn (xấp xỉ hàm, bootstrap, học khác chính sách) trong một thuật toán."
  - "Chạy tay Monte Carlo gradient, TD(0), Sarsa và Q-learning bán gradient."

### L07-1-04 · Nội dung
- **Vấn đề:**
  - Hàng điều khiển thiếu thẻ "tính chất".
  - Các mũi tên giữa khối không có lý do.
  - Tên "bán gradient" và "cân theo lần ghé" xuất hiện lần đầu ở đây mà không có giải thích.
- **Đề xuất:**
  - Thêm khối "tính chất: đặc trưng cặp" trước Sarsa.
  - Ghi lý do lên mũi tên, mỗi nhãn ≤ 5 âm tiết: Monte Carlo → TD: "học sau mỗi chuyển"; mũi tên dọc: "chọn hành động"; Sarsa → Q-learning: "học chính sách tham lam".
  - Dưới chữ "bán gradient" thêm nhãn "mục tiêu giữ cố định" (5 âm tiết).
  - Trang ở trần 80, vẫn còn chỗ.

### L07-1-05 · Bảng tra khi trạng thái nhiều (sửa trước tiên)
- **Vấn đề:**
  1. Trang không nói rằng đây là giới hạn của các phương pháp dạng bảng ở Bài 05–06, và không có câu "một số cho mỗi trạng thái hay mỗi cặp".
  2. Số 9 216 không có đường tính. "Lượt kết thúc thật" không rõ nghĩa.
  3. Kết luận "79 % ô chưa học được gì" chỉ nằm ngầm trong hình.
  4. Định nghĩa "xấp xỉ hàm là các trạng thái dùng chung tham số" làm bảng tra trông như một phản ví dụ, trong khi mạch 2 (L07-2-02) gọi bảng tra là trường hợp riêng. Khung định nghĩa → phi ví dụ của khái niệm vì thế không rõ.
  5. Theo ước lượng, trang có khoảng 42 âm tiết vì nhãn "1 958 lượt kết thúc thật" được tính, chạm trần 40.
- **Đề xuất** (đổi tiêu đề thành "Giới hạn của bảng tra"):
  - Câu đầu: "Phương pháp dạng bảng lưu một số cho mỗi trạng thái hay mỗi cặp."
  - Hình trái: phác thân tàu đổ bộ với các biến trạng thái, mỗi biến kèm số mức chia, rồi phép nhân bằng 9 216 ô (tác giả điền các thừa số). Dưới thanh ghi "sau 1 958 lượt" (≤ 5 âm tiết) và "79,4 % ô giữ giá trị khởi tạo".
  - Hình phải, hai ô nhỏ cạnh nhau trên một trục trạng thái:
    - "bảng tra": chỉ cột tại điểm vừa sửa nhô lên, các cột kề đứng yên;
    - "dùng chung $w$": một đường cong trơn uốn lên quanh điểm vừa sửa, vùng lân cận đổi theo.
  - Câu cuối: "Xấp xỉ hàm (function approximation): ít tham số hơn trạng thái, nên các trạng thái dùng chung tham số; bảng tra là trường hợp riêng mỗi trạng thái một tham số."
  - Với cách viết này, phi ví dụ của "dùng chung tham số" (bảng tra) vi phạm đúng một thuộc tính, và quan hệ trường hợp riêng được nói ngay từ đầu.

### L07-1-06 · Hai bài toán với xấp xỉ hàm (sửa trước tiên)
- **Vấn đề:**
  - Trang chỉ có chữ.
  - Theo ước lượng, trang có khoảng 44 âm tiết và 6 ký hiệu nội dòng, vượt trần 40 âm tiết và trần 4 ký hiệu.
  - Ô bảng ghép với tiêu đề cột thành câu không đủ nghĩa: "Học $w$ để $\pi$ cố định: …".
  - $\hat q$ và "đặc trưng" chưa được giải thích.
  - Bài toán điều khiển không có ví dụ.
  - Ý "không biết xác suất chuyển" không được nối với lý do cần $\hat q$.
- **Đề xuất:** Giữ câu đầu, thay bảng bằng một hình hai hàng dùng lại biểu tượng Mát của L07-1-04.
  - **Hàng dự đoán:** khối "lượt của $\pi$" → khối "$w$" → hai cột $\hat v(\mathrm M)=w$, $\hat v(\mathrm N)=2w$ đặt cạnh vạch $v_\pi$. Nhãn: "gần $v_\pi$ nơi hay ghé".
  - **Hàng điều khiển:** khối "lượt tương tác" → khối "$w$" → ô Mát tách hai ô $\hat q(\mathrm M,\text{chậm})$ và $\hat q(\mathrm M,\text{nhanh})$, nối bằng dấu so sánh, nhãn "chọn ô lớn hơn". Thêm nhãn phụ "không cần xác suất chuyển".
  - Hình này cho bài toán điều khiển một ví dụ ngay trong mạch 1 và sửa lệch trình tự.
  - Nếu giữ chữ, viết thành câu đủ: "Dự đoán: với $\pi$ cố định, học $w$ để $\hat v(s,w)$ gần $v_\pi(s)$ ở các trạng thái hay ghé." / "Điều khiển: học $w$ để chính sách tham lam theo giá trị hành động có tham số $\hat q(s,a,w)$ có giá trị cao."
  - Thêm chú thích "đặc trưng: các số mô tả trạng thái".

### L07-1-07 · Xe đua với một tham số
- **Vấn đề:**
  - Câu "không $w$ nào" được nói bằng chữ mà không vẽ, lý do "cùng dấu" không có trên trang.
  - Hai lượt không ghi là hai lượt đã chạy tay ở Bài 05.
  - "nh, ch" không có chú giải.
  - Tiêu đề cột "Dự đoán $w\,x(s)$" không nối với ký hiệu $\hat v$ của L07-1-06.
  - Theo ước lượng, trang có khoảng 43–45 âm tiết.
- **Đề xuất:**
  - Thay bảng bằng mặt phẳng: trục ngang $v(\text{Mát})$, trục đứng $v(\text{Nóng})$, một đường thẳng qua gốc ghi "mọi $(w;\,2w)$". Đánh dấu điểm $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$ ở góc phần tư IV và tô vùng góc I, III mà đường đi qua. Nhãn ≤ 5 âm tiết: "đường dự đoán", "giá trị thật".
  - Hình này nói đúng câu "không $w$ nào…" mà không cần chữ, giảm số âm tiết, và chính là hình nền được dùng lại ở L07-3-07. Đó là một lần dùng lại ví dụ chung, không phải ví dụ thứ hai.
  - Câu dưới hình: "$\hat v(s,w)=w\,x(s)$: $w$ và $2w$ luôn cùng dấu, nên không khớp được cả hai giá trị thật."
  - Ghi trong chú giải: "lượt 1, 2: hai lượt của Bài 05; nh: nhanh, ch: chậm".

### L07-1-08 · Câu hỏi: một cập nhật ở Mát đổi gì ở Nóng
- **Vấn đề:**
  - Số $\tfrac7{16}$ không có nguồn, sinh viên sẽ đi tìm cách tính.
  - Lời giải bỏ lỡ hệ quả quan trọng: Nóng bị đẩy ra xa giá trị thật.
  - Trang lệch trình tự (đứng trước ứng dụng).
- **Đề xuất:**
  - Đổi chỗ L07-1-08 với L07-1-09, để câu hỏi thành cầu nối sang Vấn đề trung tâm.
  - Viết "Giả sử một cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$."
  - Sau lời giải, thêm hình hai cột: Mát từ 0 lên $\tfrac7{16}$, có vạch đích $\tfrac{24}{17}$; Nóng từ 0 lên $\tfrac78$, có vạch đích $-\tfrac{84}{17}$ phía dưới. Nhãn ≤ 5 âm tiết: "gần đích", "xa giá trị thật".
  - Như vậy câu hỏi nối thẳng với mâu thuẫn ở L07-1-07 và báo trước nhu cầu cân theo tần suất ghé.

### L07-1-09 · Ứng dụng: hàm giá trị tuyến tính
- **Vấn đề:**
  - "Fourier bậc 3" và "mã hóa ô xếp" là tên mới, không có giải thích ở đây hay ở mạch nào khác.
  - Bảng không có kết quả. "Bài thực hành" không phải nguồn ngoài.
  - Dòng Lunar Lander không nối lại với 9 216 ô ở L07-1-05.
- **Đề xuất** (trang hiện có khoảng 15 âm tiết, còn nhiều chỗ):
  - Thêm biểu tượng nhỏ cho từng loại đặc trưng: vài sóng cos cho Fourier ("các hàm cos của biến trạng thái"), hai lưới lệch nhau mỗi lưới bật một ô cho ô xếp, và giữ "thiết kế tay".
  - Thêm cột "kết quả" với một số liệu lấy từ từng nguồn.
  - Ở dòng Lunar Lander ghi "thay bảng 9 216 ô bằng … hệ số" (tác giả điền số).

### L07-1-10 · Vấn đề trung tâm
Trang đúng ngoại lệ NT11, không trừ điểm. Có thể tinh chỉnh câu hỏi để nhắc cả hai bài toán: "… học hàm giá trị trạng thái và giá trị hành động từ các lượt thế nào?"

---

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Bìa không có câu luận điểm | ✓ L07-1-01 |
| Giới hạn của Bài 05–06 | △ Ý có ở L07-1-02 và 1-05 nhưng tách rời. Thiếu câu "một số cho mỗi trạng thái hay mỗi cặp". Ý "không khái quát" chỉ có ở nhãn hình. |
| Hai bài toán $\hat v$, $\hat q$ | ✓ L07-1-06 (chưa có ví dụ cho điều khiển) |
| Ví dụ chung: $\pi$ chọn đều, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt | ✓ L07-1-07 (không ghi "của Bài 05") |
| Ứng dụng có nguồn | ✓ L07-1-09 (thiếu kết quả, có tên chưa giải thích) |
| "Câu hỏi:" | ✓ L07-1-08 |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế cho "xấp xỉ hàm" | △ Có định nghĩa (1-05), ví dụ (1-07), tính chất (1-08), thực tế (1-09). Phi ví dụ mập mờ (bảng tra vừa là đối chứng vừa là trường hợp riêng). |
| "Trường hợp riêng": dạng bảng, gộp trạng thái | Chưa có trong mạch 1 (có ở L07-2-02). Đề xuất báo trước một dòng ở L07-1-05. |
| Câu đủ nghĩa | △ "sửa ô cặp" (1-02), ô bảng ở 1-06 |
| Không mã nội bộ, không huy hiệu số | ✓ |
| Tên được giải thích ở lần dùng đầu | ✗ sai số giá trị, điểm cố định TD, bộ ba bất ổn (1-03); bán gradient (1-04); $\hat q$ (1-06); Fourier bậc 3, mã hóa ô xếp (1-09) |
| Ranh giới với Bài 05–06 | ✓ chỉ nhắc lại, không định nghĩa lại |
| Mật độ | △ 1-06 (khoảng 44 âm tiết, 6 ký hiệu nội dòng), 1-07 (khoảng 43–45), 1-05 (khoảng 42) theo ước lượng |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định: mọi đề xuất đều sửa trong trang đã có hoặc đổi chỗ trang, deck vẫn 72 trang. Các câu dưới đây không ảnh hưởng điểm:
1. L07-1-08 và L07-2-03 dùng cùng cặp số $\tfrac7{16}$ / $\tfrac78$. Có nên chuyển hình hai cột của 2-03 lên 1-08, để 2-03 chỉ giữ mệnh đề và chỗ so với đặc trưng chỉ thị không?
2. "Bài thực hành" (Lunar Lander, Flappy Bird) có được tính là "ứng dụng thực tế có nguồn" không, hay chỉ ba dòng Samuel, İpek, Bellemare mới tính?
3. Quy ước màu đã được đặt ở Bài 01 chưa? Nếu rồi, L07-1-02 chỉ cần nhắc lại một dòng.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (20,6 % ô được ghé, ô kề không đổi), nhưng muốn kể lại phải dựa vào kiến thức ngoài trang ở các chỗ: nguồn gốc 9 216 ô, quan hệ bảng tra với xấp xỉ hàm (L07-1-05), nghĩa của $\hat q$ (L07-1-06). |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7, cộng 0,5: nói được vì sao dùng chung $w$ giúp khái quát (L07-1-08), nhưng $w$ được sửa thế nào (nguồn của $\tfrac7{16}$) và mục tiêu của Sarsa, Q-learning không có trên trang. |
| Mạch dẫn dắt | 7,5 | Mốc 7, cộng 0,5: các trang đều đẩy câu hỏi đi tiếp, nhưng có ba chỗ lệch trình tự hay chuyển thiếu lý do: điều khiển thiếu ví dụ trước ứng dụng, câu hỏi tính chất đứng trước ứng dụng (L07-1-08), sơ đồ L07-1-04 thiếu thẻ tính chất và lý do trên mũi tên. |
| Trực quan hóa | 8 | Mốc 8: hình ở 1-04, 1-05, 1-07 mang ý chính, nhưng hai bài toán (1-06) chỉ có chữ và câu "không $w$ nào" (1-07) chưa được vẽ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $\hat v=w\,x(s)$ được thay số trên xe đua và ở câu hỏi, còn $G_t$, $R_{t+1}$, $\gamma$ ở L07-1-02 và thước đo "gần" ở L07-1-06 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: các kết luận của mạch mở đầu đều có số liệu hay một dòng tính, chỉ thiếu dòng lý do "$w$ và $2w$ luôn cùng dấu" ở L07-1-07. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: sơ đồ L07-1-04 cho thấy tính chất dẫn tới Monte Carlo gradient, nhưng ý "không biết xác suất chuyển" (L07-1-06) chưa được nối với lý do bài toán điều khiển cần $\hat q$. |
