# Nhận xét của Claude CLI (thay Codex): mạch 3 "TD(0) bán gradient và điểm cố định TD", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 13 trang (L07-3-00, L07-3-01, L07-3-02, L07-3-03, L07-3-04, L07-3-05, L07-3-06, L07-3-07, L07-3-08, L07-3-09, L07-3-10, L07-3-11, L07-3-12).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "TD(0) bán gradient và điểm cố định TD" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/3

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
# Báo cáo góp ý: Mạch 3 "TD(0) bán gradient và điểm cố định TD" (L07-3-00 → L07-3-12)

## Kể lại như sinh viên

*(Phần này kể lại chỉ từ ảnh và chữ trên 13 trang, cộng với những gì các mạch trước đã dạy.)*

### 1. Ý đồ của mạch

Monte Carlo gradient ở mạch trước phải đợi hết lượt mới có lợi tức để sửa $w$ (L07-3-01). Mạch này thay lợi tức bằng mục tiêu TD, là con số có ngay sau mỗi chuyển. Cách sửa này chỉ lấy đạo hàm qua dự đoán ở trạng thái hiện tại, gọi là bán gradient. Mạch đi theo thứ tự: định nghĩa → thuật toán → chạy tay trên hai lượt cũ. Sau đó mạch hỏi $w$ tiến tới đâu: tới điểm cố định TD $w_{\mathrm{TD}}=-\tfrac{36}{35}$, khác cực tiểu $w_{\mathrm{MC}}$ của sai số giá trị. Mạch kết thúc bằng phép so sánh: tại điểm TD, sai số giá trị chỉ lớn hơn 1,3 % (L07-3-11).

**Không rút ra được từ trang chiếu (L07-3-01):** vì sao "chờ hết lượt" là điều xấu. Trang chỉ ghi "Monte Carlo gradient chờ hết lượt 1." mà không nêu hệ quả hay con số nào. Sinh viên phải tự nhớ lại trang giới hạn Monte Carlo của mạch trước (phương sai lớn, $O(dT)$, bỏ lượt bị cắt).

### 2. Các phương pháp

**TD(0) bán gradient**
- *Ý tưởng trong một câu:* thay lợi tức chưa biết bằng phần thưởng vừa nhận cộng giá trị dự đoán chiết khấu của trạng thái kế, rồi sửa $w$ ngay.
- *Các bước bằng lời (L07-3-04):* bắt đầu với hệ số bằng 0. Ở mỗi lượt, quan sát trạng thái đầu. Ở mỗi bước, chọn hành động theo chính sách đang đánh giá, nhận phần thưởng và trạng thái kế. Lập mục tiêu: nếu trạng thái kế là kết thúc thì mục tiêu chỉ là phần thưởng; nếu không thì cộng thêm nửa dự đoán ở trạng thái kế, kể cả khi lượt bị cắt. Lấy mục tiêu trừ dự đoán hiện tại được sai số. Dịch hệ số theo đặc trưng của trạng thái hiện tại, độ dài bằng bước học nhân sai số. Lượt dừng khi gặp trạng thái kết thúc hoặc đủ $L$ bước.
- *Vì sao giải được vấn đề:* mục tiêu có ngay sau một chuyển, nên không phải chờ hết lượt (L07-3-01). Bảng chạy tay cho thấy $w$ đổi ngay trong lượt 1: $\tfrac12,\tfrac58,\tfrac98$ (L07-3-05).
- *Khác Monte Carlo gradient ở đâu:* lời gọi cập nhật nằm trong vòng lặp bước, và mục tiêu là mục tiêu TD (hai chỗ được tô ở L07-3-04).
- **Không rút ra được từ trang chiếu (L07-3-02, L07-3-03):** vì sao phải "giữ mục tiêu như hằng số". Dòng "Trực quan. Mục tiêu TD đứng yên khi lấy đạo hàm" chỉ nhắc lại định nghĩa. L07-3-03 tính hướng giảm đầy đủ $\tfrac38$, nhưng không nói đi theo hướng ấy thì hỏng ở đâu. Sinh viên không trả lời được câu "sao không dùng hướng đầy đủ?".

**Hướng giảm đầy đủ của nửa bình phương sai số TD (phi ví dụ, L07-3-03)**
- Hướng này lấy đạo hàm qua cả mục tiêu, nên có thêm số hạng $-\gamma x(\mathrm M)$ và cho $\tfrac38$ thay vì $\tfrac12$. Kể được nhờ hình hai nhánh.
- **Không rút ra được từ trang chiếu:** câu "Hướng TD nói chung không là gradient của sai số giá trị" không có lý do hay con số nào trên trang.

**Điểm cố định TD và toán tử Bellman chiếu (khái niệm, L07-3-06, L07-3-07)**
- *Bằng lời:* giữ $w$ cố định rồi lấy trung bình cập nhật theo tần suất ghé. Điểm mà trung bình đó bằng 0 là $w_{\mathrm{TD}}$. Về hình học, lấy dự đoán $\Phi w$, áp toán tử Bellman thì ra khỏi đường thẳng, chiếu theo $\mu$ lại về đường. Điểm TD quay về đúng chỗ, còn điểm MC thì không (ô phóng to "không trở lại").
- **Không rút ra được từ trang chiếu (L07-3-07):**
  - Vì sao "$\mathbf Aw=\mathbf c$ khi và chỉ khi $\Phi w=\Pi T_\pi(\Phi w)$": không có dòng chứng minh.
  - "Chiếu cân theo $\mu$" nghĩa là gì: chỉ đoán được nhờ nhãn "chiếu theo μ đưa $v_\pi$ tới MC".
  - Điểm cam trong ô phóng to rơi vào giá trị nào: không ghi số.

**Bảo đảm hội tụ (L07-3-08, L07-3-09)**
- Kể được: khi dữ liệu và $\mu$ sinh từ chính $\pi$, $\mathbf A$ dương nên hướng trung bình kéo $w$ về $w_{\mathrm{TD}}$ từ hai phía (hình +17/16 và −9/8).
- **Không rút ra được từ trang chiếu (L07-3-09):** bước "Chéo trội, cột độc lập: $\mathbf A$ xác định dương". Trang không nói tổng hàng cộng tổng cột là để xét phần đối xứng $B+B^\top$, không nói "chéo trội" là gì, cũng không nói vì sao chéo trội kéo theo xác định dương. "Xác định dương" xuất hiện lần đầu ở L07-3-08 mà không có nghĩa.

**LSTD (L07-3-10):** giải thẳng $\mathbf Aw=\mathbf c$ ước lượng từ dữ liệu. Chỉ có một câu, đủ để biết tên.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Chỗ hổng |
|---|---|---|
| Cập nhật bán gradient (L07-3-02) | $R_{t+1}+\gamma\hat v(S_{t+1},w)$ là mục tiêu TD; trừ dự đoán $\hat v(S_t,w)$ được sai số $\delta$; nhân $\alpha$ và $\nabla\hat v=x(S_t)$ để dịch $w$. Thay số: $Y_0=2$, $\delta_0=2$, $w=\tfrac12$. | Cụm "(2) chỉ qua ước lượng" cụt. Lý do giữ mục tiêu cố định không có. |
| $-\nabla\tfrac12\delta_1^2=\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]$ (L07-3-03) | Số hạng thứ hai đến từ việc lấy đạo hàm qua mục tiêu. Thay số: $\tfrac14(2-\tfrac12)=\tfrac38$. | Không có dạng tổng quát $x(S_t)-\gamma x(S_{t+1})$. Các cạnh của hình không ghi đạo hàm, nên không thấy $-\tfrac18=-\delta_1\gamma x(\mathrm M)$ từ đâu ra. |
| $\mathbb E[\delta_t x_t]=\mathbf c-\mathbf Aw$ (L07-3-06) | Tính được $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$ từ bảng. | **Không rút ra được từ trang chiếu:** $\mathbf c$ đo gì (phần thưởng kéo $w$ theo hướng đặc trưng) và $\mathbf A$ đo gì (độ dốc kéo về; khác $\Sigma_\mu$ của mạch trước ở phần $-\gamma\,\mathbb E[x\,x'^\top]$). |
| $T_\pi v=r_\pi+\gamma P_\pi v$ và $\Phi w=\Pi T_\pi(\Phi w)$ (L07-3-07) | $\Phi w$ là các dự đoán; $\Pi$ chiếu về đường thẳng. | $r_\pi$ không được nối với cột $\mathbb E[R_{t+1}]=(\tfrac32;-\tfrac92)$ của trang trước. Không nói $\Phi=(1;2)$ trên xe đua. $\Pi$ không có dòng thay số. |
| $\mathbf c-\mathbf Aw=-\tfrac{35}{32}(w-w_{\mathrm{TD}})$ (L07-3-08) | Hướng trung bình tỉ lệ với khoảng cách tới $w_{\mathrm{TD}}$ và ngược dấu, nên kéo về. Hình khớp số. | Không có. |
| $\mathbf A=\Phi^\top B\Phi$, $\mathbf 1^\top B\ge0$ (L07-3-09) | $D$ là đường chéo $\mu$. | Không biết $B$ đo gì. Không có dòng thay số trên xe đua. Bước "chéo trội" như đã nêu ở trên. |
| Cận $\overline{\mathrm{VE}}(w_{\mathrm{TD}})\le\frac1{1-\gamma}\min\overline{\mathrm{VE}}$ (L07-3-10) | Sai số tại điểm TD không quá $\frac1{1-\gamma}$ lần sai số tốt nhất, chỉ ở nhiệm vụ tiếp diễn. | Không thay $\gamma=\tfrac12$ (hệ số 2) ngay tại trang; con số này chỉ hiện trong phương án d của L07-3-11. |
| $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74(\dots)^2$ (L07-3-11) | Sai số tại TD bằng đáy cộng phần do lệch khỏi đáy. | Số $\tfrac74$ là $\Sigma_\mu$ trong phân tích ở trang giới hạn Monte Carlo, nhưng trang không nhắc. |

**Các chỗ cần sửa trước hết:**
- L07-3-01: hệ quả của việc chờ, có số.
- L07-3-02 và L07-3-03: lý do giữ mục tiêu cố định.
- L07-3-03: căn cứ cho câu "không là gradient của sai số giá trị".
- L07-3-06: nghĩa của $\mathbf A$ và $\mathbf c$.
- L07-3-07: dòng chứng minh của mệnh đề và nghĩa của $\Pi$.
- L07-3-09: bước chéo trội.

---

## Kiểm trình tự (NT-RL-14 và yêu cầu của tác giả)

### Bài toán dự đoán theo mười bước

| Bước | Vị trí | Nhận xét |
|---|---|---|
| Bài toán | L07-1-06 | Đạt (mạch 1) |
| Ví dụ | L07-1-07 | Đạt |
| Ứng dụng có nguồn | L07-1-09 | Đạt; chưa có dòng nào cho TD bán gradient |
| Tính chất của bài toán | Mạch 2 | Đạt |
| Ý tưởng (thuật toán chính) | L07-2-08 | Đạt |
| Thuật toán, chạy tay, cài đặt, đánh giá | L07-2-09 → 2-14 | Đạt (Monte Carlo gradient, vòng đủ) |
| Cải tiến (vòng rút gọn) | Mạch 3 | Xem bảng dưới |
| Câu hỏi | L07-3-11 | Đạt |
| Bài tập | L07-3-12 | Đạt (gộp trạng thái được dùng làm trường hợp riêng) |

### Vòng rút gọn của mạch 3 so với yêu cầu tác giả

| Yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn của Monte Carlo nêu bằng **một con số** | L07-3-01 | **Thiếu con số** → trừ điểm "Mạch dẫn dắt" |
| Ý tưởng kèm một cập nhật tính tay | L07-3-01, 3-02 | Đạt |
| Chỗ thay đổi (dòng được tô) | L07-3-04 | Đạt |
| Chạy tay trên cùng lượt | L07-3-05 | Đạt; cột Monte Carlo dễ hiểu sai (xem dưới) |
| Kết quả: điểm cố định TD, $\mathbf Aw=\mathbf c$ | L07-3-06, 3-07 | Đạt nội dung; mệnh đề thiếu dòng chứng minh |
| Kết quả: tỉ số $\overline{\mathrm{VE}}$ | L07-3-11 | Chỉ có trong lời giải của "Câu hỏi:", và hình làm lộ đáp án |
| Đánh giá: điểm tới, hội tụ, chệch–phương sai, chi phí | L07-3-08, 3-10 | Đạt |

**Ranh giới với Bài 05–06 và giả thiết theo ghi chú: đạt.**
- Mục tiêu TD và toán tử Bellman chỉ được nhắc lại ("Nhắc lại:").
- Giả thiết hội tụ ghi "dữ liệu và $\mu$ sinh từ chính $\pi$" (L07-3-08).
- "Hướng TD nói chung không là gradient của sai số giá trị" có trên trang (L07-3-03).
- Cận được giới hạn "ở nhiệm vụ tiếp diễn" (L07-3-10, L07-3-11).

### Các chỗ lệch trình tự (trừ điểm "Mạch dẫn dắt")

1. **L07-3-01:** giới hạn của Monte Carlo không có con số.
2. **L07-3-05 → L07-3-06:** chạy tay dừng ở $w=-5$ (L07-3-05), trang sau lại tìm $w_{\mathrm{TD}}\approx-1{,}03$. Không câu nào nói vì sao $-5$ còn xa điểm tới (bước học hằng $\tfrac14$ với $\alpha x(\mathrm N)^2=1$ làm chuyển cuối sửa hết sai số), nên chưa thấy lý do phải chuyển sang hướng trung bình.
3. **L07-3-03:** câu kết luận về sai số giá trị đứng trước mọi căn cứ. Căn cứ, nếu có, phải là hai điểm không khác nhau của hai hướng trung bình, mà điều này thuộc trang hội tụ.
4. **L07-3-11:** tỉ số $\overline{\mathrm{VE}}$ là kết quả của cải tiến nhưng chỉ nằm trong lời giải câu hỏi. Theo `mach.md`, hình parabol không gắn ⟨bấm⟩, nên nhãn "tăng 1,3 %" hiện ngay cùng câu hỏi và làm lộ đáp án b.

---

## Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế)

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ (vi phạm đúng một thuộc tính) | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Cập nhật bán gradient | L07-3-02 | L07-3-02 ($w=\tfrac12$) | L07-3-03: hướng đầy đủ $\tfrac38$, vi phạm đúng "giữ mục tiêu" | L07-3-04 (dạng bảng là trường hợp riêng) | **Thiếu** |
| Điểm cố định TD | L07-3-06 | $-\tfrac{36}{35}$ | L07-3-07: $\mathbf Aw_{\mathrm{MC}}\ne\mathbf c$ | L07-3-08, 3-10, 3-11 | **Thiếu** |
| Toán tử Bellman chiếu | L07-3-07, chỉ bằng lời | Hình L07-3-07 | Điểm MC "không trở lại" | Mệnh đề, không có chứng minh | **Thiếu** |

**Đề xuất liên hệ thực tế:** thêm một dòng ở L07-3-10, ví dụ: "Chương trình cờ đam của Samuel (1959) sửa giá trị một thế cờ theo giá trị dự đoán của thế cờ về sau: một dạng mục tiêu bootstrap." Nguồn đã có trong "Tài liệu tham khảo"; Sutton–Barto §16.2 nói đây là tiền thân của TD.

**Quan hệ tổng quát–riêng:**
- "TD(0) dạng bảng là trường hợp riêng với đặc trưng chỉ thị" có ở L07-3-04: đạt. Có thể thêm nửa dòng thay số: với $x(\mathrm M)=(1;0)$, chỉ $w_1$ đổi, đúng như cập nhật dạng bảng.
- Gộp trạng thái được dùng làm trường hợp riêng ở bài tập L07-3-12: đạt.

---

## Vấn đề và đề xuất theo trang

### L07-3-00 (trang tiêu đề mạch)
Năm cụm từ khóa nêu đúng kiến thức thu được. Tùy chọn: đổi "điểm cố định của toán tử Bellman chiếu" thành "điểm cố định TD, khác cực tiểu sai số giá trị", vì đó là kết luận định lượng của mạch.

### L07-3-01 (giới hạn Monte Carlo cần con số)
- **Sửa chữ:** thay câu đầu bằng: "Một lượt dài trung bình 8 bước; Monte Carlo gradient giữ $w$ đứng yên suốt cả lượt và bỏ lượt bị cắt." Số 8 lấy từ $\eta=(6;2)$ ở mạch trước. Trang vẫn khoảng 31 âm tiết.
- **Sửa hình:** thêm dưới mỗi hàng giá trị $w$ đang dùng sau từng chuyển:
  - hàng Monte Carlo: 0, 0, 0, 0, rồi một mũi tên tới −5 sau Q;
  - hàng TD: ½, ⅝, 9/8, −5.
  - Nhãn ngắn ở hàng Monte Carlo: "4 chuyển, w = 0".

### L07-3-02 (định nghĩa và một cập nhật tính tay)
- Sửa cụm cụt "(2) chỉ qua ước lượng, bằng $x(S_t)$" thành "(2) đạo hàm chỉ lấy qua dự đoán ở $S_t$, bằng $x(S_t)$".
- Thay dòng "Trực quan." bằng một lý do: "Trực quan. Mục tiêu đóng vai lợi tức của Monte Carlo: một con số cho trước, $w$ chỉ được kéo để dự đoán ở $S_t$ tới gần nó."

### L07-3-03 (phi ví dụ: hướng giảm đầy đủ)
- **Hình:** ghi đạo hàm lên từng cạnh để $\tfrac12$ và $-\tfrac18$ đọc được ngay trên hình:
  - $w\to\hat v(\mathrm N)$: "×2";
  - $w\to\hat v(\mathrm M)$: "×1";
  - $\hat v(\mathrm M)\to$ mục tiêu: "×γ = ½";
  - hai cạnh vào $\delta$: dấu "−" và "+".
- **Lý do chọn bán gradient:** thay câu "Hướng TD nói chung không là gradient…" (chuyển sang L07-3-08) bằng câu kết quả trên cùng ví dụ: "Đi theo hướng đầy đủ trên từng chuyển, $w$ tới $-\tfrac73$ với sai số giá trị khoảng 10,5; TD bán gradient tới sai số 6,55."
  - Cách tính: điểm dừng là $w=\mathbb E[R(x-\gamma x')]/\mathbb E[(x-\gamma x')^2]=-1{,}96875/0{,}84375=-\tfrac73$.
  - Sai số giá trị: $6{,}460+\tfrac74(-\tfrac73+\tfrac{96}{119})^2\approx10{,}54$.
  - Tôi đã tính tay hai lần; tác giả nên kiểm lại trước khi đưa lên trang.
- Gọi tên đại lượng ở lần dùng đầu: "nửa bình phương sai số TD của một chuyển".

### L07-3-04 (listing)
- Ghi chú "▷ cả khi bị cắt" cụt. Thêm câu ở cột phải: "Lượt bị cắt ở bước $L$ vẫn dùng được, vì mục tiêu bootstrap từ $s'$; Monte Carlo phải bỏ lượt đó."
- Câu này cũng gắn dòng 2 của MỤC-TIÊU-TD với một tính chất. Trang đang ở 40 âm tiết, nên để có chỗ, rút "Hai chỗ đổi: …" thành "Đổi so với MC-GRADIENT: các dòng tô."
- Thêm "▷ dữ liệu theo chính sách" vào dòng 2.2, để nối với giả thiết của L07-3-08.

### L07-3-05 (chạy tay)
- **Tiêu đề cột "Monte Carlo sau lượt" dễ hiểu sai:** có số ở mọi hàng, nên trông như Monte Carlo cũng sửa ngay. Đổi thành "$w$ Monte Carlo (sửa khi lượt đã kết thúc)" và tô xám ba hàng đầu của mỗi lượt.
- Thêm một câu đẩy ý: "Ở $t=2$, mục tiêu TD đã dùng $w=\tfrac58$ vừa sửa; Monte Carlo lúc đó vẫn $w=0$."
- **Câu nối sang trang sau** (sửa chỗ chuyển thiếu lý do): "Với bước học hằng, $w$ nhảy theo chuyển cuối; điểm tới khi bước học giảm dần là chỗ hướng trung bình bằng 0."

### L07-3-06 (điểm cố định TD)
- **Nghĩa của $\mathbf A$, $\mathbf c$ qua song song với Monte Carlo:**
  - $\mathbf A=\Sigma_\mu-\gamma\,\mathbb E[x\,x'^\top]=\tfrac{56}{32}-\tfrac{21}{32}=\tfrac{35}{32}$;
  - $\mathbf c=\mathbb E[R\,x]=-\tfrac98$ thay cho $z_\mu=-\tfrac{24}{17}$.
  - Câu kèm: "$\mathbf c$ dùng phần thưởng thay $v_\pi$ chưa biết; $\mathbf A$ bớt phần $\gamma\,\mathbb E[x\,x'^\top]$ do mục tiêu chứa dự đoán ở trạng thái kế."
  - Có thể thay dòng $\mathbf A$ hiện có, nên vẫn giữ ≤ 2 công thức hiển thị.
- Nhắc mẫu đã quen ở mạch trước: "Như Monte Carlo gradient: mỗi cập nhật bằng hướng trung bình cộng nhiễu."
- Trang có 5 ký hiệu nội dòng, vượt trần 4. Viết "$x_t$ là đặc trưng của $S_t$" để bớt một ký hiệu.

### L07-3-07 (toán tử Bellman chiếu): tách thành hai trang
Trang hiện có ít nhất hai phần tử mới ($\Phi$ với $\Pi$, và mệnh đề về $\Pi T_\pi$) và 7 ký hiệu nội dòng, vượt cả hai trần. Tách như sau (chỗ trống lấy từ L07-3-09, xem phương án trang ở dưới):

- **3-07a "Chiếu theo phân bố ghé":**
  - Hình: lớp 1 hiện có ($v_\pi$, đường $(1;2)$, nét đứt tới MC).
  - Câu: "$\Pi v$ chọn điểm trên đường có sai số cân theo $\mu$ nhỏ nhất; $\Pi v_\pi=\Phi w_{\mathrm{MC}}$, chính là cực tiểu của sai số giá trị." Phần tử mới duy nhất là $\Pi$.
  - Câu này nối thẳng với mạch trước.
- **3-07b "Điểm cố định của $\Pi T_\pi$":**
  - **Dòng chứng minh** của mệnh đề: $\Pi T_\pi(\Phi w)=\Phi\,\Sigma_\mu^{-1}\bigl(\mathbf c+\gamma\,\mathbb E[x\,x'^\top]\,w\bigr)$; bằng $\Phi w$ khi và chỉ khi $(\Sigma_\mu-\gamma\,\mathbb E[x\,x'^\top])w=\mathbf c$, tức $\mathbf Aw=\mathbf c$.
  - Thay số trên xe đua: $w\mapsto-\tfrac9{14}+\tfrac38w$.
  - **Hình bậc thang mới:** trục ngang $w$, trục đứng "$w$ sau một lần $\Pi T_\pi$". Vẽ đường $y=-\tfrac9{14}+\tfrac38w$, đường chéo $y=w$, và bậc thang từ $w_{\mathrm{MC}}=-0{,}807$ qua $-0{,}945$, $-0{,}997$, $-1{,}017$ tới giao điểm $-\tfrac{36}{35}\approx-1{,}029$. Chú thích: "MC không là điểm cố định; lặp $\Pi T_\pi$ hội tụ về điểm TD."
  - Giữ hình mặt phẳng (lớp 2), ghi số $-0{,}945$ cho điểm cam trong ô phóng to.
  - Nối $r_\pi=(\tfrac32;-\tfrac92)$ với cột $\mathbb E[R_{t+1}]$ của trang trước.

### L07-3-08 (hội tụ)
- **Hình:** trên cùng trục số, thêm hướng trung bình của Monte Carlo $\tfrac74(w_{\mathrm{MC}}-w)$, nét đứt, điểm không ở $-0{,}807$; tại $w=0$ là $-\tfrac{24}{17}$, đặt cạnh $-\tfrac98$ của TD. Chú thích: "Hai hướng trung bình có điểm không khác nhau: hướng TD không là gradient của sai số giá trị." Đây là căn cứ còn thiếu của câu ở L07-3-03.
- Giảm từ 6 xuống ≤ 4 ký hiệu nội dòng bằng chữ: "đặc trưng độc lập tuyến tính", "dữ liệu sinh bởi chính sách đang đánh giá".
- Giải thích "xác định dương (positive definite)" ở lần dùng đầu: "với $d=1$: $\mathbf A>0$".
- Thêm một dòng ý tưởng chứng minh: "$\mathbf A$ dương nhờ $\mu$ sinh từ chính $P_\pi$ (chứng minh ở Phụ lục); bỏ giả thiết này thì $\mathbf A$ có thể âm."

### L07-3-09 (ý tưởng chứng minh $\mathbf A$ xác định dương): chuyển sang Phụ lục
Ở Phụ lục, bổ sung hai thứ:
- Bước còn thiếu: "Tổng hàng cộng tổng cột là tổng hàng của $B+B^\top$; ma trận đối xứng có chéo dương, ngoài chéo không dương, và tổng hàng dương (chéo trội) thì xác định dương."
- Dòng thay số trên xe đua:
  - $B=\begin{pmatrix}\tfrac{15}{32}&-\tfrac3{32}\\-\tfrac1{32}&\tfrac7{32}\end{pmatrix}$;
  - tổng hàng $(\tfrac{12}{32};\tfrac6{32})$, tổng cột $(\tfrac{14}{32};\tfrac4{32})$;
  - $\Phi^\top B\Phi=\tfrac{35}{32}$.

### L07-3-10 (so sánh)
- Thêm một hàng "giả thiết" vào bảng: "theo chính sách, mọi lần ghé" | "theo chính sách".
- Thay số vào cận ngay tại trang: "xe đua: $\gamma=\tfrac12$ cho hệ số 2, nhưng xe đua có kết thúc nên cận không áp dụng".
- Thêm dòng liên hệ thực tế (Samuel) đã đề xuất ở trên. Dòng LSTD có thể giữ; trang được trần 80.

### L07-3-11 (câu hỏi)
- Đặt hình parabol vào ⟨bấm 1⟩ cùng lời giải.
- Lời giải giải thích cả các phương án sai, như các câu hỏi của mạch 1–2: "c không thể, vì $w_{\mathrm{MC}}$ là cực tiểu; a chỉ xảy ra khi $v_\pi$ nằm trên đường; $\tfrac74$ là $\Sigma_\mu$ trong phân tích sai số ở trang giới hạn Monte Carlo."

### L07-3-12 (bài tập)
Có 6 ký hiệu nội dòng. Có thể viết (a) thành "Tính $\mathbf A$, $\mathbf c$ và hai điểm tới" để còn ≤ 4.

---

## Phương án trang (deck đang đúng trần 72)

Đếm theo `cac-mach-khac.md`: 10 + 17 + 13 + 12 + 12 + 8 = 72 trang. Phương án giữ nguyên số trang:

| Thay đổi | Số trang của phần giảng |
|---|---|
| L07-3-09 chuyển sang mạch "Phụ lục" sau "Tài liệu tham khảo" (không tính trần) | −1 |
| L07-3-07 tách thành 3-07a và 3-07b | +1 |

Tổng vẫn 72 trang và 6 mạch, cộng thêm Phụ lục.

---

## Câu hỏi cho tác giả

1. **Câu "Hướng TD nói chung không là gradient của sai số giá trị" (L07-3-03).** Với $d=1$, $\mathbf A$ là một số, nên hướng TD luôn là gradient của một hàm bậc hai nào đó, chỉ không phải của $\overline{\mathrm{VE}}$; trên ví dụ chung chỉ chỉ ra được hai điểm không khác nhau. Muốn minh họa rằng hướng TD không là gradient của *bất kỳ* hàm nào (vì $\mathbf A$ không đối xứng khi $d\ge2$) thì phải có một tham số hóa thứ hai, trái TB25 (một ví dụ chung, một cách tham số hóa). Tác giả có chấp nhận chữ "nói chung" chỉ với căn cứ hai điểm không khác nhau không, hay muốn ghi rõ "không là gradient của sai số giá trị" mà bỏ chữ "nói chung"?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vấn đề "chờ hết lượt", nhưng hệ quả của việc chờ phải nhớ từ trang giới hạn Monte Carlo của mạch trước; L07-3-01 không có con số. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: các bước và lý do "có mục tiêu ngay" kể được; hai bước then chốt chỉ có công thức (giữ mục tiêu cố định ở L07-3-02/03, mệnh đề $\mathbf Aw=\mathbf c$ ⇔ điểm cố định ở L07-3-07). |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: trình tự rút gọn đúng, nhưng giới hạn thiếu con số (3-01), chỗ chuyển $-5$ → $w_{\mathrm{TD}}$ thiếu lý do (3-05 → 3-06), kết luận về $\overline{\mathrm{VE}}$ đứng trước căn cứ (3-03), và hình làm lộ đáp án (3-11). |
| Trực quan hóa | 8 | Mốc 8: hình mặt phẳng chiếu và trục kéo về mang ý chính; quá trình lặp $\Pi T_\pi$, nghĩa của $\mathbf A$, và phép so sánh hai hướng trung bình vẫn chỉ có chữ hoặc chưa có. |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có dòng thay số, nhưng $\mathbf A$, $\mathbf c$, $r_\pi$, $\Pi$ và hệ số $\tfrac74$ ở L07-3-11 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa 7 và 8: hội tụ có trực giác và ý tưởng chứng minh (còn hổng bước chéo trội); mệnh đề Bellman chiếu và câu "không là gradient của sai số giá trị" thiếu cả dòng chứng minh lẫn căn cứ số. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mục tiêu TD và cập nhật bán gradient gắn với ý tưởng; dòng bootstrap "cả khi bị cắt" và dòng 2.2 (dữ liệu theo chính sách) chưa gắn với tính chất nào trên trang. |
