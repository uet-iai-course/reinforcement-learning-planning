# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `956e98f` cộng thay đổi chưa commit; 8 trang (L07-6-00, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06, L07-6-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/6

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L07-6-00, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06, L07-6-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo góp ý: Bài 07 · Mạch 6 "Tổng kết" (L07-6-00 … L07-6-07)

## Kể lại như sinh viên

Tôi đóng vai sinh viên đã học mạch 1–5 và chỉ dựa vào chữ và hình trên 8 trang của mạch này.

### 1. Ý đồ của phần này

Mạch này gom bốn thuật toán của bài (Monte Carlo gradient, TD(0) bán gradient, Sarsa bán gradient, Q-learning bán gradient) về cùng một công thức cập nhật tham số. Trong công thức đó, chỉ "mục tiêu" khác nhau giữa các thuật toán. Sau đó mạch nêu mỗi thuật toán tới đâu và cần giả thiết gì, rồi trả lời câu hỏi đặt ra ở đầu bài: khi không gian trạng thái quá lớn để lập bảng thì học hàm giá trị thế nào. Thứ tự đi là công thức chung và sơ đồ (L07-6-01) → kết quả và giả thiết (L07-6-02) → bảng bốn phương pháp (L07-6-03) → trả lời câu hỏi trung tâm (L07-6-04) → câu hỏi tự kiểm tra (L07-6-05) → bài tập và tài liệu.

Lý do cần làm việc này chỉ thấy gián tiếp. Hộp câu hỏi ở L07-6-04 nhắc lại rằng không gian trạng thái "quá lớn để lập bảng", và gạch đầu tiên nói tham số dùng chung làm cập nhật lan sang trạng thái khác. Ý "bảng không khái quát sang trạng thái chưa gặp" chỉ đọc ra được nếu nhớ mạch 1.

### 2. Từng phương pháp

**Bảng tra như một trường hợp riêng (L07-6-02, hàng 1).** Ý tưởng: khi mỗi trạng thái có một đặc trưng chỉ thị riêng, mỗi trạng thái nhận một hệ số riêng, nên hàm tuyến tính trở lại đúng là bảng. Trang không nêu gộp trạng thái là trường hợp riêng. Ý này chỉ hiện gián tiếp qua câu hỏi 1 ở L07-6-05.

**Monte Carlo gradient.**
- Ý tưởng: lấy lợi tức làm mục tiêu và sửa vector tham số theo sai số nhân với đặc trưng.
- Cách chạy, kể bằng lời: chạy hết một lượt, rồi với từng trạng thái đã ghé lấy lợi tức trừ dự đoán hiện tại, nhân với bước học và với đặc trưng của trạng thái đó, cộng vào tham số (L07-6-01, cột "Dữ liệu: cả lượt" ở L07-6-03).
- Vì sao giải được vấn đề: tham số dùng chung nên dự đoán lan sang trạng thái khác (L07-6-04). Lợi tức không chứa tham số, nên đây là gradient thật và điểm dừng là đáy sai số (L07-6-01, L07-6-02).
- **Không rút ra được từ trang chiếu (L07-6-01, L07-6-02):** "sai số" ở đây là sai số giá trị cân theo tỉ lệ ghé $\mu$. Ký hiệu $\mu$ không xuất hiện ở trang nào của mạch. Trang cũng không cho biết vì sao dùng lợi tức thì tới đúng đáy của sai số đó (lợi tức trung bình bằng giá trị thật; cập nhật mọi lần ghé tự cân theo $\mu$).

**TD(0) bán gradient.**
- Ý tưởng: thay lợi tức bằng thưởng cộng chiết khấu nhân dự đoán ở trạng thái kế, để cập nhật ngay sau mỗi chuyển.
- Cách chạy: sau mỗi chuyển, tạo mục tiêu từ thưởng vừa nhận và dự đoán ở trạng thái kế, trừ dự đoán hiện tại, nhân với đặc trưng rồi sửa tham số.
- Vì sao giải được vấn đề: bỏ được giới hạn "chờ hết lượt, phương sai lớn" của Monte Carlo (cạnh "chờ hết lượt" trên sơ đồ, cột Giới hạn).
- Khác Monte Carlo ở đâu: mục tiêu chứa tham số nên là bán gradient, và điểm tới là "nơi hướng trung bình bằng 0" chứ không phải đáy sai số.
- **Không rút ra được từ trang chiếu (L07-6-01):** câu "Chỉ lợi tức không chứa $w$, nên ba thuật toán sau là bán gradient" không nói rằng mục tiêu được *giữ như hằng khi lấy đạo hàm*. Sinh viên phải tự suy ra nghĩa của "bán".
- **Không rút ra được (L07-6-02, L07-6-04):** điểm cố định TD tốt hay kém so với đáy thế nào, và khi nào có cận.

**Sarsa bán gradient.**
- Ý tưởng: học giá trị của cặp trạng thái–hành động có tham số, với mục tiêu là thưởng cộng chiết khấu nhân giá trị của cặp kế đã chọn.
- Cách chạy: thực hiện hành động, quan sát thưởng và trạng thái kế, chọn trước hành động kế, tạo mục tiêu từ giá trị của cặp kế đó, rồi sửa tham số.
- Vì sao giải được vấn đề: hàm giá trị trạng thái "chưa chọn hành động" (L07-6-03), còn giá trị của cặp thì so trực tiếp được (cạnh "từ trạng thái sang cặp").
- Giới hạn: học giá trị của chính sách thăm dò. Chính sách cố định thì hội tụ như TD; chính sách đổi theo tham số thì có thể dao động.
- **Không rút ra được từ trang chiếu (L07-6-01):** công thức chung ghi $\hat v(S_t,w)$ và $x(S_t)$. Ghép công thức này với cột "Mục tiêu" của L07-6-03 cho hàng Sarsa thì sinh viên sẽ sửa theo giá trị trạng thái thay vì $\hat q(S_t,A_t,w)$ và $x(S_t,A_t)$. Trang cũng không cho biết thăm dò làm thế nào (chọn ε-tham lam).

**Q-learning bán gradient.**
- Ý tưởng: mục tiêu dùng giá trị lớn nhất ở trạng thái kế, nên học giá trị của chính sách tham lam từ dữ liệu của một hành vi $b$ khác.
- Cách chạy: như Sarsa nhưng không cần chọn hành động kế trước khi tạo mục tiêu.
- Khác Sarsa ở đâu: có đủ ba yếu tố của bộ ba bất ổn (ba ô tô trên sơ đồ), không có bảo đảm chung và có thể phân kỳ.
- **Không rút ra được từ trang chiếu (L07-6-02, hàng 4; L07-6-04):** "mảnh hai trạng thái", "chỉ chuyển đầu", $w_0$ là gì. Trang cũng không có cơ chế gây phân kỳ: mục tiêu chạy xa hơn khi $|w|$ tăng, còn chuyển sửa sai bị bỏ qua.

### 3. Công thức chính

- **L07-6-01**, $w\leftarrow w+\alpha[Y_t-\hat v(S_t,w)]\,x(S_t)$:
  - $Y_t$ là mục tiêu, khác nhau giữa bốn thuật toán.
  - Ngoặc vuông là sai số, đo dự đoán hiện tại lệch mục tiêu bao nhiêu.
  - $x(S_t)$ là đặc trưng vừa ghé, chọn hệ số nào bị sửa và sửa nhiều hay ít.
  - $\alpha$ không có nhãn trên trang (biết từ Bài 05).
  - **Không rút ra được từ trang chiếu:** vì sao nhân với đặc trưng (gradient của hàm tuyến tính chính là đặc trưng), và dạng của công thức cho hai thuật toán điều khiển.
- **L07-6-02:**
  - $\hat v(s,w)=w_s$: mỗi trạng thái có hệ số riêng, tức bảng tra.
  - $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$: gradient sai số giá trị bằng 0 tại điểm Monte Carlo, tức là đáy.
  - $\mathbb E[\delta_t x(S_t)]=0$: cập nhật trung bình bằng 0. **Không rút ra được từ trang chiếu:** $\delta_t$ là sai số TD, và kỳ vọng lấy theo phân phối $\mu$ của chính sách đang đánh giá.
  - $\gamma>\tfrac12$: ngưỡng phân kỳ của một phản ví dụ. **Không rút ra được** vì sao ngưỡng là $\tfrac12$.
- **L07-6-03:** bốn mục tiêu $G_t$, $R_{t+1}+\gamma\hat v(S_{t+1},w)$, $R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w)$, $R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$. Màu thống nhất với cả bài (thưởng cam, chiết khấu xanh dương, ước lượng xanh lục). Kể lại được đầy đủ.

**Tóm lại, cần sửa trước:**
1. Công thức chung ở L07-6-01 không đúng cho hai thuật toán điều khiển.
2. $\mu$ và $\delta_t$ không có mặt hoặc không có nghĩa trên trang (L07-6-01, L07-6-02).
3. Nghĩa của "bán gradient" chưa nói thẳng (L07-6-01).
4. Phản ví dụ ở L07-6-02 chỉ có tên.
5. Quan hệ giữa điểm cố định TD và đáy sai số chưa nêu định tính (L07-6-02, L07-6-04).

---

## Kiểm trình tự NT-RL-14 cho cả bài (hai bài toán, mười bước)

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ |
|---|---|---|
| Bài toán | L07-1-06 ✓ | L07-1-06, nhắc lại ở L07-4-01 ✓ |
| Ví dụ | L07-1-07 (xe đua, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt) ✓ | L07-4-02 (đặc trưng của cặp trên xe đua) ✓ |
| Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, L07-4-03 ✓ |
| Tính chất | L07-2-01 … 2-07 ✓ | L07-4-04 ✓ |
| Ý tưởng + một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| Cài đặt | L07-2-11 ✓ | L07-4-08: trang có cả chệch, phương sai, chi phí, vốn là nội dung đánh giá ⚠ |
| Đánh giá | L07-2-12, 2-13, 2-14 ✓ | L07-4-09: chỉ có điểm dừng; chệch–phương sai và chi phí nằm ở trang Cài đặt ⚠ |
| Cải tiến, vòng rút gọn | TD(0): giới hạn L07-3-01 → ý tưởng 3-02, 3-03 → chỗ đổi 3-04 → chạy tay 3-05 → $\mathbf A w=\mathbf c$ 3-06, 3-07 → hội tụ 3-08, 3-09 → so sánh và cận 3-10 → tỉ số $\overline{\mathrm{VE}}$ 3-11 ✓. ⚠ Giới hạn của Monte Carlo ở 3-01 không nêu bằng một con số; con số 30,77 nằm ở 2-14. | Q-learning: giới hạn $\tfrac{743}{729}$ ở L07-5-01 → listing 5-02 → chạy tay 5-03 → đánh giá 5-04 → phản ví dụ 5-05, 5-06 → bộ ba 5-07, 5-08 ✓ |
| Câu hỏi / bài tập | 2-15, 2-16; 3-11, 3-12 ✓ | 4-10, 4-11; 5-09, 5-10 ✓ |
| Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | — | L07-5-10, 5-11 có "Lời giải:" nhưng chỉ dùng mảnh hai trạng thái của mạch 5. Bài này vừa là bài tập của mạch vừa đóng vai bài tổng hợp, không gom cả dự đoán lẫn điều khiển ⚠ |

Mạch mở đầu đủ khung: bìa không có câu luận điểm, tiên quyết, mục tiêu, nội dung, giới hạn của bảng (L07-1-05), hai bài toán, ví dụ, ứng dụng, vấn đề trung tâm.

Các chỗ lệch trình tự hiện lên trong mạch 6 như sau:
- **Sơ đồ neo ở L07-6-01 không theo chuỗi bài toán → thuật toán chính → cải tiến như trang Nội dung (L07-1-04).**
  - Hàng Dự đoán bắt đầu bằng khối "Hàm tuyến tính", là tính chất chứ không phải bài toán.
  - Hàng Điều khiển không có nút bài toán, cũng không có khối tính chất ("đặc trưng của cặp quyết định lớp chính sách tham lam").
  - Sơ đồ không còn thẻ "thuật toán / cải tiến" như ở L07-1-04.
- **Thứ tự trang trong mạch:** L07-6-02 (kết quả chính) đứng giữa sơ đồ và bảng phương pháp. Sơ đồ đã nêu mục tiêu và giới hạn của từng khối, nên trang tự nhiên tiếp theo là bảng bốn phương pháp (L07-6-03); bảng kết quả với giả thiết là phần chi tiết của cột "Bảo đảm".
- Các chỗ ⚠ ở mạch 3, 4, 5 tôi ghi để tác giả xử lý. Trong điểm "Mạch dẫn dắt" của mạch 6, tôi chỉ trừ phần lộ ra ở sơ đồ neo và thứ tự trang.

---

## Nhận xét từng trang

**L07-6-00 (trang tiêu đề mạch).** Năm cụm từ khóa đúng là kiến thức nắm được sau mạch. Chữ "bốn mục tiêu" dễ hiểu nhầm thành mục tiêu học tập hay hàm mục tiêu $\overline{\mathrm{VE}}$. Nên viết "bốn mục tiêu cập nhật".

**L07-6-01 (sơ đồ neo).**
- Ý tốt: một công thức chung đánh số (1), (2); mục tiêu tô tím dưới từng khối; ô cờ của bộ ba bất ổn; giới hạn ghi trên cạnh; dải "đặc trưng chọn tay".
- Công thức chung sai dạng cho hai hàng điều khiển (đã nêu ở mục Kể lại).
- Câu "Chỉ lợi tức không chứa $w$, nên ba thuật toán sau là bán gradient" thiếu ý "giữ như hằng khi lấy đạo hàm", và "ba thuật toán sau" buộc người đọc tự xếp thứ tự.
- Chú thích ô cờ đặt ở lề trái, chữ "tham số dùng chung" chạy xuống dưới ô "lợi tức" của Monte Carlo. Nhãn "π cố định: như TD" nằm sát nhãn "Điều khiển", dễ đọc thành tính chất của cả hàng.

**L07-6-02 (kết quả chính).**
- Dòng "Giả thiết:" ghi Robbins–Monro là giả thiết chung, nhưng hàng 4 dùng "$\alpha$ hằng", nên hai chỗ mâu thuẫn.
- "Theo chính sách" chưa nói rõ $\mu$ là phân phối của chính sách đang đánh giá, mà đây là giả thiết then chốt của TD.
- Câu "TD nơi hướng trung bình bằng 0" thiếu động từ.
- Trang chỉ nêu bảng tra là trường hợp riêng; gộp trạng thái và bảng $Q$ (chỉ thị của cặp) không có.
- Trang có hơn 4 ký hiệu nội dòng ($\mathcal S$, $\gamma<1$, $w_0\ne0$, $\alpha$, cộng 4 công thức trong cột): vượt trần mật độ.

**L07-6-03 (bốn phương pháp).**
- Đủ bốn hàng và các cột mục tiêu, dữ liệu, bảo đảm, giới hạn. Mỗi giới hạn mở hàng kế tiếp.
- Hàng TD không nêu cái giá phải trả là mục tiêu chệch, nên cặp chệch–phương sai chỉ kể được một nửa (hàng Monte Carlo có "phương sai lớn").
- Ở hàng Q-learning, "Giới hạn: có thể phân kỳ" gần như lặp ô "Bảo đảm" bên cạnh.

**L07-6-04 (vấn đề trung tâm).**
- Câu trả lời định tính, không dùng số của ví dụ, có một phần điều kiện.
- Thiếu điều kiện của Sarsa (chính sách cố định hay đổi theo $w$).
- Thiếu quan hệ giữa điểm cố định TD và đáy.
- Gạch 1 không nói phương án thay bảng: hàm tuyến tính của đặc trưng chọn trước.
- Gạch 4 "Định lý cần trạng thái hữu hạn" đặt cạnh câu hỏi về không gian "quá lớn", sinh viên dễ hiểu là kết quả vô dụng với không gian liên tục. Cần một vế nói thuật toán vẫn chạy được, chỉ có bảo đảm là không suy ra trực tiếp.
- Cụm "Sarsa học giá trị thăm dò; Q-learning đủ bộ ba" quá nén.

**L07-6-05 (câu hỏi tự kiểm tra).**
- Câu 1 kiểm khái quát hóa và gộp trạng thái; câu 2 kiểm phân biệt bán gradient với gradient và giả thiết của TD; câu 3 vận dụng bộ ba sang robot. Mỗi câu kiểm một phân biệt.
- Không câu nào kiểm phần điều khiển: đặc trưng giới hạn lớp chính sách tham lam, Sarsa dao động khi chính sách đổi theo $w$.
- Câu 3 gần như đã lộ đáp án ("không"), chưa đòi lý giải sâu hơn.
- Câu 2 viết "TD(0) bán gradient không là gradient", nên viết "hướng cập nhật của TD(0) bán gradient".

**L07-6-06, L07-6-07.** Đúng chức năng. "Bài tiếp theo" chỉ là liên kết, không nêu tên bài sau, nên đúng luật.

---

## Đề xuất trình bày (xếp theo mức ưu tiên; không thêm trang vì deck đang ở trần 72)

### 1. Sửa công thức chung và câu "bán gradient" (L07-6-01)

- Giữ dòng hiển thị thứ nhất. Thêm dòng hiển thị thứ hai (trang vẫn trong trần 2 công thức hiển thị): "điều khiển: $\hat v(S_t,w),\ x(S_t)\ \to\ \hat q(S_t,A_t,w),\ x(S_t,A_t)$".
- Thay câu cũ bằng: "Mục tiêu của TD(0), Sarsa và Q-learning chứa $w$ nhưng được giữ như hằng khi lấy đạo hàm, nên ba thuật toán này là bán gradient; lợi tức không chứa $w$, nên Monte Carlo là gradient thật."

### 2. Vẽ lại sơ đồ neo cùng hình học với L07-1-04 (L07-6-01)

- **Hàng Dự đoán:** nút bài toán (hình nhỏ ô Mát, nhãn "đánh giá chính sách") → khối tính chất "hàm tuyến tính, sai số giá trị cân theo μ" (thẻ tính chất) → Monte Carlo gradient (thẻ thuật toán) → TD(0) bán gradient (thẻ cải tiến).
- **Hàng Điều khiển:** nút bài toán (hai ô $\hat q$ chậm và nhanh, nhãn "so sánh hành động") → khối "đặc trưng của cặp quyết định lớp tham lam" → Sarsa (thẻ thuật toán) → Q-learning (thẻ cải tiến).
- Đặt chú thích ô cờ thành ba nhãn cột ngay trên nhóm ô cờ của khối đầu tiên, không để ở lề.
- Chuyển nhãn "π cố định: như TD" vào trong ô cờ của Sarsa.
- Dải dưới hình ghi: "đặc trưng chọn tay; chỉ thị: bảng tra (trường hợp riêng)".

### 3. Đổi chỗ L07-6-02 và L07-6-03

Thứ tự mới là sơ đồ → bảng bốn phương pháp → kết quả có giả thiết → trả lời câu hỏi trung tâm. Câu dẫn của trang kết quả khi đó nối tự nhiên với cột "Bảo đảm" vừa xem.

### 4. Trang kết quả chính (L07-6-02 hiện tại): sửa giả thiết, thêm một hình định tính

- **Dòng giả thiết chung:** "$\mathcal S$ hữu hạn; thưởng, đặc trưng bị chặn; cột đặc trưng độc lập." Chuyển Robbins–Monro vào hai hàng Monte Carlo và TD.
- **Hàng TD, cột giả thiết riêng:** "dữ liệu và trọng số μ sinh từ chính π, $\gamma<1$". Cột công thức thêm ở dưới: "$\delta_t$: sai số TD".
- **Hàng 1:** "Bảng tra, gộp trạng thái: trường hợp riêng | đặc trưng chỉ thị của trạng thái hay của nhóm". Nếu còn chỗ, thêm "(của cặp: bảng $Q$)".
- **Hàng 4** viết bằng chữ để giảm ký hiệu: "TD(0) khác chính sách trên hai trạng thái, chỉ cập nhật chuyển $s_1\to s_2$ | hệ số đầu khác 0, bước học hằng | $\gamma>\tfrac12$".
- **Hình định tính, không có số (đúng TB32):**
  - Một parabol sai số giá trị theo $w$.
  - Đáy ghi "Monte Carlo gradient: gradient bằng 0".
  - Một điểm lệch bên sườn ghi "TD(0): cập nhật trung bình bằng 0", có mũi tên hai phía kéo về điểm này.
  - Một mũi tên đứt xoáy ra khỏi khung ghi "khác chính sách: có thể phân kỳ".
- **Câu dưới hình:** "Điểm cố định TD thường lệch khỏi đáy; cận theo $\gamma$ chỉ có cho nhiệm vụ tiếp diễn."

Hình này thay câu "Monte Carlo dừng ở đáy…, TD nơi…" và cho sinh viên thấy ngay khác biệt giữa ba điểm tới.

### 5. Bảng bốn phương pháp (L07-6-03)

- Hàng TD, cột Giới hạn: "mục tiêu chệch khi $\hat v$ kế sai; chưa chọn hành động".
- Hàng Q-learning, cột Giới hạn: "đủ ba yếu tố bộ ba bất ổn; đặc trưng có thể không biểu diễn chính sách tốt nhất".
- Thêm mũi tên mảnh từ ô Giới hạn của mỗi hàng chỉ xuống tên thuật toán của hàng kế, lặp lại cạnh của sơ đồ neo. Cách này cho thấy bằng hình rằng giới hạn mở cải tiến kế tiếp.

### 6. Trả lời câu hỏi trung tâm (L07-6-04), giữ dưới trần 80 âm tiết

Câu hỏi giữ nguyên. Bốn lượt bấm:
1. "Hàm tuyến tính của đặc trưng chọn trước thay bảng; tham số dùng chung lan cập nhật sang trạng thái chưa gặp."
2. "Học theo chính sách: Monte Carlo gradient tới cực tiểu sai số giá trị, TD(0) tới điểm cố định TD, thường lệch đáy."
3. "Sarsa hội tụ như TD khi chính sách cố định; Q-learning đủ bộ ba bất ổn, không có bảo đảm chung."
4. "Định lý giả thiết số trạng thái hữu hạn; đặc trưng quyết định sai số nhỏ nhất và chính sách đạt được."

Nếu vượt trần, rút gạch 4 về "Giới hạn: định lý cần số trạng thái hữu hạn; đặc trưng giới hạn kết quả." Robbins–Monro đã nằm ở trang kết quả.

### 7. Câu hỏi tự kiểm tra (L07-6-05), thêm một câu vận dụng phần điều khiển, rút gọn các câu cũ để giữ dưới 80

1. "Hai trạng thái cùng nhóm gộp: một cập nhật đổi hai dự đoán giống hay khác?"
2. "Vì sao hướng cập nhật của TD(0) bán gradient không là gradient của sai số giá trị? Nó tới đâu, khi nào?"
3. "Một robot học từ dữ liệu chính sách cũ, dùng chung tham số, lấy cực đại làm mục tiêu. Bỏ yếu tố nào thì lấy lại bảo đảm của TD?"
4. (mới) "Đặc trưng duy nhất là nhiệt độ, luôn dương. Sarsa với đặc trưng của cặp dạng khối học được chính sách 'bật lò khi lạnh, tắt khi nóng' không?"

Câu 4 kiểm tính chất "đặc trưng quyết định lớp chính sách tham lam" của L07-4-04 trên một tình huống mới.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L07-6-01 | Liên kết ví dụ–toán; Bảng phương pháp | Công thức chung dùng $\hat v(S_t,w)$, $x(S_t)$, nên ghép ra sai quy tắc cập nhật của Sarsa và Q-learning | Đề xuất 1 |
| L07-6-01 | Ý đồ; Cân bằng trực giác–chứng minh | "Bán gradient" chỉ được suy ra, không nói "giữ như hằng" | Đề xuất 1 |
| L07-6-01 | Mạch dẫn dắt | Sơ đồ neo thiếu nút bài toán và khối tính chất ở hàng Điều khiển, lệch hình học với L07-1-04 | Đề xuất 2 |
| L07-6-02 ↔ 6-03 | Mạch dẫn dắt | Kết quả chính chen giữa sơ đồ và bảng phương pháp | Đề xuất 3 |
| Cả bài (L07-3-01, 4-08, 4-09, 5-10/5-11) | Mạch dẫn dắt | Lệch NT-RL-14 như ở bảng trình tự | Xử lý ở các mạch đó |
| L07-6-02 | Liên kết ví dụ–toán | $\delta_t$ và $\mu$ không có nghĩa trên trang; "mảnh hai trạng thái", $w_0$ chỉ có tên | Đề xuất 4 |
| L07-6-02 | Trả lời câu hỏi trung tâm | Robbins–Monro ghi chung nhưng hàng phản ví dụ dùng bước học hằng; "theo chính sách" chưa nêu μ của π | Đề xuất 4 |
| L07-6-02 | Cân bằng trực giác–chứng minh | Hội tụ của TD (vì sao cần μ của π) và phân kỳ (cơ chế) không có một dòng lý do | Hình định tính + câu dưới hình ở đề xuất 4 |
| L07-6-02 | Mật độ (ký hiệu nội dòng) | Hơn 4 ký hiệu nội dòng | Hàng 4 viết bằng chữ (đề xuất 4) |
| L07-6-02, 6-04 | Yêu cầu "trường hợp riêng" | Không nêu gộp trạng thái là trường hợp riêng | Đề xuất 4 |
| L07-6-03 | Bảng phương pháp | Hàng TD thiếu cái giá phải trả là chệch; giới hạn của Q-learning lặp ô bảo đảm | Đề xuất 5 |
| L07-6-04 | Trả lời câu hỏi trung tâm | Thiếu điều kiện của Sarsa, thiếu quan hệ điểm TD với đáy, gạch 4 gây hiểu nhầm về không gian liên tục | Đề xuất 6 |
| L07-6-05 | Câu hỏi tự kiểm tra | Không câu nào cho phần điều khiển; câu 3 lộ đáp án | Đề xuất 7 |

---

## Câu hỏi cho tác giả

1. Ở hàng Q-learning (L07-6-03), giới hạn "có thể phân kỳ" mở ra cải tiến của bài sau, nhưng luật cấm nêu tên hay số hiệu bài sau. Tôi không trừ điểm vì hàng cuối không chỉ tới cải tiến cụ thể. Tác giả có muốn ghi một dòng định tính kiểu "cần cách tránh bộ ba" không?
2. Mã bài tập "07.2", "07.7"… ở L07-6-06 là số trong tệp bài tập mà sinh viên có, hay thuộc diện "mã nội bộ"? Tôi chưa trừ điểm.
3. Deck đang đúng 72 trang (10 + 17 + 13 + 12 + 12 + 8). Nếu muốn tách câu hỏi tự kiểm tra thành hai trang (khái niệm và vận dụng), cần gộp một trang ở chỗ khác. Theo tôi, nên gộp L07-4-08 và L07-4-09, vì chệch–phương sai và chi phí đằng nào cũng nên về trang đánh giá.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: mục đích và lý do kể lại được, nhưng $\mu$, $\delta_t$, nghĩa của "bán gradient" và quy tắc cập nhật của điều khiển phải lấy từ các mạch trước (L07-6-01, L07-6-02). |
| Trả lời câu hỏi trung tâm | 8 | 8: định tính và có điều kiện theo chính sách, hữu hạn, nhưng thiếu điều kiện của Sarsa và quan hệ điểm TD với đáy; gạch 4 ở L07-6-04 dễ hiểu sai với không gian liên tục. |
| Mạch dẫn dắt | 7,5 | 7: các trang đúng, nhưng sơ đồ neo lệch chuỗi bài toán → thuật toán chính → cải tiến, L07-6-02 chen giữa sơ đồ và bảng, cùng các chỗ lệch NT-RL-14 ở mạch 3–5. |
| Bảng phương pháp và giới hạn | 8,5 | 8: đủ bốn hàng, cột và giới hạn mở hàng kế, nhưng quy tắc cập nhật cho điều khiển ghép sai từ L07-6-01 và hàng TD thiếu cái giá phải trả là chệch. |
| Liên kết ví dụ–toán | 7,5 | 7: các mục tiêu ở L07-6-03 có nghĩa đầy đủ, nhưng $\delta_t$, $\mu$, $\alpha$, "mảnh hai trạng thái" chưa có nghĩa trên trang và công thức chung sai dạng cho điều khiển. |
| Cân bằng trực giác–chứng minh | 7,5 | 7: bốn kết quả có mặt, nhưng điều kiện hội tụ của TD và cơ chế phân kỳ không có một dòng lý do hay hình trực giác. |
| Câu hỏi tự kiểm tra | 8,5 | 8: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt, nhưng không câu nào cho phần điều khiển và câu 3 lộ đáp án. |
