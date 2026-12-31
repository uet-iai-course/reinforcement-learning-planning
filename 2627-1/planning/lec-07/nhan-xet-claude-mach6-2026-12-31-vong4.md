# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `295d350`; 8 trang (L07-6-00, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06, L07-6-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-07-xap-xi-ham.html#/6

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
# Báo cáo góp ý (bản sau chỉnh sửa, vòng 4): Bài 07, mạch 6 "Tổng kết" (L07-6-00 … L07-6-07)

## Kể lại như sinh viên

Tôi đóng vai một sinh viên đã học mạch 1–5 và chỉ dựa vào 8 ảnh cùng chữ trên mặt trang.

### 1. Ý đồ của phần này

Bài đặt câu hỏi: khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào (hộp câu hỏi ở L07-6-04). Mạch này gom bốn thuật toán về một công thức cập nhật chung, trong đó chỉ mục tiêu $Y_t$ thay đổi. Sau đó mạch so dữ liệu dùng, bảo đảm và giới hạn của từng thuật toán, nêu kết quả kèm giả thiết, rồi trả lời câu hỏi trung tâm bằng một parabol sai số. Trình tự: sơ đồ và công thức chung (L07-6-01) → bảng bốn phương pháp (L07-6-02) → kết quả và giả thiết (L07-6-03) → trả lời (L07-6-04) → câu hỏi tự kiểm tra (L07-6-05).

### 2. Từng phương pháp

**Bảng tra và gộp trạng thái là trường hợp riêng (L07-6-03, hàng 1).**
- Đặc trưng chỉ thị riêng cho mỗi trạng thái một hệ số, nên hàm tuyến tính trở lại đúng là bảng.
- Đặc trưng chỉ thị theo nhóm cho mỗi nhóm một hệ số.
- Lần trước ý này thiếu, nay kể lại được.
- **Phải đoán (L07-6-03):** $g(s)$ trong $w_{g(s)}$ chưa được gọi tên. Phải tự suy ra đó là nhóm chứa $s$, nhờ chữ "theo nhóm" ở cột bên.

**Monte Carlo gradient.**
- Ý tưởng: lấy lợi tức cả lượt làm mục tiêu, rồi sửa tham số chung theo sai lệch nhân đặc trưng.
- Cách chạy: chạy hết một lượt và tính lợi tức tại mỗi bước. Với mỗi trạng thái đã ghé, lấy lợi tức trừ dự đoán, nhân với bước học và đặc trưng của trạng thái đó, rồi cộng vào tham số. Đọc từ L07-6-01 và cột "Dữ liệu: cả lượt" ở L07-6-02.
- Vì sao giải được vấn đề:
  - Tham số dùng chung (ô cờ thứ nhất được tô), nên một cập nhật lan sang trạng thái khác.
  - Lợi tức không chệch, nên thuật toán tới đáy của sai số giá trị.
  - Sai số giá trị cân theo lần ghé. Nay có trên trang: L07-6-03 ghi "sai số theo lần ghé", trục đứng ở L07-6-04 ghi "sai số theo μ".
- Khác dạng bảng ở chỗ sửa hệ số chung chứ không sửa một ô.

**TD(0) bán gradient.**
- Ý tưởng: thay lợi tức bằng thưởng cộng chiết khấu nhân dự đoán ở trạng thái kế. Nhờ vậy không phải "chờ hết lượt" (nhãn trên cạnh Monte Carlo → TD(0)).
- Cách chạy: sau mỗi chuyển, tạo mục tiêu từ thưởng và dự đoán kế. Mục tiêu chứa $w$ nhưng được coi là hằng (bán gradient). Lấy mục tiêu trừ dự đoán, nhân với đặc trưng, rồi sửa tham số.
- Kết quả:
  - Với dữ liệu từ $\pi$, $\gamma<1$ và Robbins–Monro, TD(0) tới điểm cố định, nơi trung bình của sai số TD nhân đặc trưng bằng 0 (L07-6-03).
  - Trên hình ở L07-6-04, chấm rỗng nằm trên sườn trái, khác đáy.
  - Lý do lệch: mục tiêu "chệch" (L07-6-02).
- **Phải đoán (L07-6-04):** gạch 2 chỉ nói "TD(0) có thể lệch". Trang trả lời không nói TD(0) hội tụ, cũng không nói nó tới đâu. Phải lấy từ L07-6-03.

**Sarsa bán gradient.**
- Ý tưởng: học giá trị có tham số của cặp trạng thái–hành động để chọn được hành động, vì hàm giá trị trạng thái "chưa chọn hành động".
- Cách chạy: thực hiện hành động, nhận thưởng và trạng thái kế, chọn trước hành động kế, tạo mục tiêu từ giá trị cặp kế, rồi sửa tham số theo đặc trưng của cặp (nhãn "$x(S_t)$ hay $x(S_t,A_t)$" ở L07-6-01).
- Bảo đảm: khi $\pi$ cố định thì hội tụ; khi $\pi$ đổi theo $w$ thì có thể dao động.
- Giới hạn: Sarsa học giá trị ε-tham lam. Chữ này nay khớp giữa sơ đồ và bảng.
- **Phải đoán (L07-6-01):** khối "Đặc trưng cặp / lớp tham lam" chỉ là cụm danh từ. Phải nhớ L07-4-04 mới hiểu rằng đặc trưng cặp quyết định những chính sách tham lam đạt được. Câu 4 ở L07-6-05 lại cần đúng ý này.

**Q-learning bán gradient.**
- Ý tưởng: mục tiêu dùng giá trị cực đại ở trạng thái kế để nhắm chính sách tham lam, trong khi dữ liệu đến từ một hành vi khác.
- Khác Sarsa: thêm yếu tố khác chính sách, nên đủ ba ô cờ của bộ ba bất ổn. Hệ quả là không có bảo đảm chung và có thể phân kỳ (khung đỏ). Phần này kể lại được hoàn toàn.

**Phản ví dụ phân kỳ (L07-6-03, hàng 4).**
- TD(0) khác chính sách trên hai trạng thái phân kỳ, vì mỗi cập nhật nhân $w$ với $1+\alpha(2\gamma-1)$. Hệ số này lớn hơn 1 khi $\gamma>\tfrac12$. Lần trước còn thiếu, nay đã có dòng lý do.
- **Không rút ra được từ trang chiếu (L07-6-03):** vì sao "chỉ chuyển đầu" lại là "khác chính sách". Trang không nói chính sách đích bỏ chuyển kéo $w$ về 0, mà đó chính là cơ chế gây phân kỳ.

### 3. Công thức chính

**L07-6-01, $w\leftarrow w+\alpha[Y_t-w^\top x]\,x$:**
- $Y_t$ là mục tiêu (1).
- Ngoặc vuông là "sai lệch với mục tiêu".
- $x$ là đặc trưng vừa ghé (2).
- $\alpha$ là bước học (Bài 05).
- $w^\top x$ là dự đoán: không có nhãn, nhưng suy ra được.
- Câu "mục tiêu chứa $w$ coi là hằng" giải thích hai tên bán gradient và gradient thật.

**L07-6-02, bốn mục tiêu:**
- $G_t$ là lợi tức; $R_{t+1}$ là thưởng; $\gamma$ là chiết khấu.
- $\hat v(S_{t+1},w)$ là dự đoán kế; $\hat q(S_{t+1},A_{t+1},w)$ là giá trị cặp kế đã chọn; $\max_a$ lấy hành động tốt nhất.
- Màu thống nhất với cả bài. Kể lại được đầy đủ.

**L07-6-03:**
- $\hat v(s,w)=w_s$: mỗi trạng thái một hệ số. $w_{g(s)}$: phải đoán $g(s)$.
- $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$: tại điểm Monte Carlo tới, gradient của sai số theo lần ghé bằng 0, tức đó là cực tiểu. Kể lại được.
- $\mathbb E[\delta_t\,x(S_t)]=0$: cập nhật TD trung bình bằng 0. **Phải đoán:** $\delta_t$ không xuất hiện ở đâu khác trong mạch 6. Trang không nói $\delta_t$ chính là ngoặc vuông "sai lệch với mục tiêu" của L07-6-01.
- $w\leftarrow(1+\alpha(2\gamma-1))w$: kể được "nhân $w$ với một hệ số". Muốn biết vì sao có $2\gamma$ (mục tiêu bằng $\gamma\cdot2w$, dự đoán bằng $w$) thì phải nhớ mạch 5.

**L07-6-04, hình:**
- Trục đứng là sai số theo $\mu$, trục ngang là $w$.
- Chấm đặc ở đáy là Monte Carlo; chấm rỗng trên sườn là TD(0).
- Dải xám là sàn do đặc trưng: không $w$ nào xuống dưới mức này.
- Hình nay không còn số, đọc được mà không cần chữ ở chỗ khác.

### Cần sửa trước

1. **L07-6-04:**
   - Gạch 2 chỉ nói TD(0) "có thể lệch", không nói TD(0) tới điểm cố định.
   - Gạch 3 không nói điều gì xảy ra khi $\pi$ đổi theo $w$, tức trường hợp điều khiển thật.
   - Hình chưa có đường phân kỳ.
2. **L07-6-03:**
   - "chỉ chuyển đầu" không cho thấy cơ chế khác chính sách.
   - $g(s)$ chưa giải thích.
3. **L07-6-01:** chưa nói $\delta_t$ là ngoặc vuông; "lớp tham lam" chưa có động từ.
4. **L07-6-05:** câu 3 dùng "dữ liệu cũ", không phải thuật ngữ của bài. Câu 4 thiếu chủ ngữ và nói chưa chính xác "đặc trưng cặp là nhiệt độ".

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm? | Mức độ |
|---|---|---|
| 1. L07-6-04: hình định tính không số; viết lại bốn gạch | Phần lớn | **Hình:** làm tốt. Bỏ hết số và chú thích xe đua, nên hết vi phạm TB32. Nhãn trục "sai số theo μ" còn tốt hơn đề xuất vì mang luôn trọng số. Có chấm rỗng TD(0) và giữ dải sàn. Chưa có mũi tên "khác chính sách → có thể phân kỳ". **Gạch:** gạch 2 đã có "theo π" nhưng vẫn kết bằng "TD(0) có thể lệch", chưa nói "tới điểm cố định". Gạch 3 và gạch 4 đúng như đề xuất. |
| 2. L07-6-01: hoàn tất sơ đồ | Một phần | **Đã làm:** cạnh Sarsa → Q-learning ghi "giá trị ε-tham lam", khớp bảng; khối hàng dưới thêm "lớp tham lam"; cạnh TD(0) → hàng dưới ghi "chưa chọn hành động", khớp bảng. Ngoài mạch, L07-1-04 đã có thẻ "Đặc trưng cặp". **Chưa làm:** khối hàng trên vẫn là "Hàm tuyến tính, sai số", lệch chữ với L07-1-04 ("cân theo lần ghé"); câu bán gradient vẫn là hai cụm hai chấm; chưa có nhãn "$w^\top x$: dự đoán". Dải "trường hợp riêng" không cần nữa, vì L07-6-03 hàng 1 đã mang ý này. |
| 3. L07-6-03: dòng lý do phân kỳ; $\overline{\mathrm{VE}}$ cân theo lần ghé | Phần lớn | Ô Công thức hàng 4 đúng như đề xuất. Hàng 2 có "$\overline{\mathrm{VE}}$: sai số theo lần ghé". Gộp trạng thái đã vào hàng 1. Còn "chỉ chuyển đầu" cụt, và có thêm ký hiệu mới $g(s)$ chưa giải thích. |
| 4. L07-6-05: câu hỏi đủ nghĩa | Phần lớn | Tiền tố, câu 1, câu 2 ("Nó tới đâu, khi nào?") đã làm. Câu 3 bỏ được "Robot:" nhưng vẫn là chuỗi ba cụm, và "dữ liệu cũ" thay cho "chuyển từ hành vi khác". Câu 4 vẫn thiếu chủ ngữ. |
| 5. L07-6-02: tinh chỉnh chữ | Phần lớn | Đã có "cực tiểu sai số giá trị" và "không bảo đảm chung". Ô Giới hạn của TD vẫn ghi "chệch" đứng một mình. |
| 6. Ngoài mạch: L07-4-09; L07-5-10/11 | Chưa | Hai chỗ lệch NT-RL-14 giữ nguyên (xem bảng dưới). |

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ |
|---|---|---|
| Bài toán | L07-1-05, 1-06 ✓ (bảng tra; liên tục qua Lunar Lander) | L07-1-06, 4-01 ✓ |
| Ví dụ | L07-1-07 ✓ (xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt) | L07-4-02 ✓ |
| Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, 4-03 ✓ |
| Tính chất | L07-2-01 … 2-07 ✓ | L07-4-04 ✓ |
| Ý tưởng + một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| Cài đặt | L07-2-11 ✓ | L07-4-08 ✓ |
| Đánh giá | L07-2-12 … 2-14 ✓ | L07-4-09 chỉ có điểm dừng; chi phí $O(dm)$ ở 4-06, 4-08; không có chệch–phương sai ⚠ |
| Cải tiến, vòng rút gọn | TD(0): "8 bước" ở 3-01 → 3-02, 3-03 → 3-04 → 3-05 → $\mathbf Aw=\mathbf c$ 3-06, 3-07 → 3-08, 3-09 → cận chỉ cho nhiệm vụ tiếp diễn 3-10 → tỉ số $\overline{\mathrm{VE}}$ 3-11 ✓ | Q-learning: $\tfrac{743}{729}$ ở 5-01 → 5-02 → 5-03 → 5-04 → phản ví dụ 5-05, 5-06 → bộ ba 5-07, 5-08 ✓ |
| Câu hỏi / bài tập | 2-15, 2-16; 3-11, 3-12 ✓ | 4-10, 4-11; 5-09, 5-10 ✓ |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | — | L07-5-10, 5-11 có lời giải nhưng chỉ gom mảnh hai trạng thái của mạch 5 ⚠ |
| Tổng kết (TB32) | Sơ đồ neo 6-01 ✓, bảng phương pháp 6-02 ✓, câu hỏi khái niệm và vận dụng 6-05 ✓, không còn số của ví dụ ✓ | |

**Giả thiết trong mạch 6 so với ghi chú:**
- TD cần dữ liệu từ $\pi$ và $\gamma<1$ (L07-6-03) ✓.
- Hướng TD không là gradient (câu 2 ở L07-6-05) ✓.
- Q-learning không có bảo đảm chung (L07-6-02) ✓.
- Cận (9.14) không xuất hiện, nên không có chỗ dùng sai ✓.

**Chỗ lệch trong mạch 6 (điểm trừ "Mạch dẫn dắt"):**
- Khối tính chất hàng trên ở L07-6-01 ghi "Hàm tuyến tính, sai số", còn L07-1-04 ghi thêm "cân theo lần ghé". Hai sơ đồ neo nên dùng cùng chữ.
- Các nhãn cạnh hai sơ đồ bổ sung nhau và nên giữ: L07-1-04 ghi cải tiến làm gì ("học sau mỗi chuyển"), L07-6-01 ghi giới hạn đã mở cải tiến ("chờ hết lượt").

---

## Nhận xét từng trang

**L07-6-00.** Năm cụm đều là kiến thức nắm được sau mạch. Không có vấn đề.

**L07-6-01.**
- Tốt:
  - Công thức chung đúng cho cả hai bài toán.
  - Ba lớp hình (mục tiêu tô tím, ô cờ bộ ba, giới hạn trên cạnh) đọc được không cần chữ.
  - Chữ trên cạnh nay khớp bảng L07-6-02.
- Còn sửa:
  1. Chưa nói $\delta_t$ (dùng ở L07-6-03) là ngoặc vuông.
  2. "lớp tham lam" chưa có động từ.
  3. Khối hàng trên lệch chữ với L07-1-04.
  4. Ô cờ TD(0) không có nhãn bảo đảm, trong khi Sarsa có "π cố định: hội tụ". Sinh viên dễ hiểu là TD(0) không hội tụ.
- Theo cách đếm của tôi, trang khoảng 45–50 âm tiết, còn chỗ dưới trần 80.

**L07-6-02.**
- Đủ bốn hàng, bốn cột. Ba giới hạn đầu mở đúng hàng kế.
- Còn "chệch" đứng một mình ở ô Giới hạn của TD.
- Theo cách đếm của tôi, trang khoảng 80 âm tiết nếu tính tiêu đề cột. Cần kiểm bằng `deck_lint.py`.

**L07-6-03.**
- Tốt: giả thiết chung; hàng trường hợp riêng; $\overline{\mathrm{VE}}$ có trọng số; hàng 4 có dòng chứng minh.
- Còn sửa:
  1. "chỉ chuyển đầu" cụt và không nối với "khác chính sách".
  2. $g(s)$ là ký hiệu mới chưa giải thích.
- **Nguy cơ vượt trần:** theo cách đếm của tôi, trang khoảng 95–105 âm tiết (Robbins–Monro lặp hai lần, thêm "sai số theo lần ghé", "hệ số > 1 khi"). Trần là 80. Cần kiểm bằng `deck_lint.py`; đề xuất 3 có cách bớt chữ.

**L07-6-04.**
- Hình định tính là bước tiến rõ nhất của vòng này.
- Câu trả lời đã có điều kiện "theo π" cho phần dự đoán. Còn ba chỗ:
  1. TD(0) chỉ được mô tả là "có thể lệch".
  2. Phần điều khiển không nói khi $\pi$ đổi theo $w$ thì sao. Trong khi đó, L07-6-02 ghi "có thể dao động" và L07-6-00 ghi "đặc trưng … giới hạn kết quả".
  3. Bài nêu cả trường hợp liên tục ở L07-1-05 và L07-1-09, nhưng trang chỉ trả lời cho $\mathcal S$ hữu hạn.
- Theo cách đếm của tôi, trang khoảng 80–85 âm tiết, đúng trần. Mọi thay đổi phải giữ nguyên độ dài.

**L07-6-05.**
- Bốn câu kiểm bốn phân biệt: khái quát hóa, bán gradient với gradient, bộ ba, lớp chính sách của đặc trưng.
- Câu 3: "dữ liệu cũ" không phải tên đã dạy; bài dùng "chuyển từ hành vi khác".
- Câu 4:
  - Thiếu chủ ngữ ("tham lam bật…").
  - "đặc trưng cặp là nhiệt độ" sai so với định nghĩa ở L07-4-02. Đúng ra, nhiệt độ là đặc trưng trạng thái, được đặt vào khối của hành động.

**L07-6-06, L07-6-07.** Đúng chức năng. Có nguồn của ví dụ (CS188). "Bài tiếp theo" chỉ là liên kết.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### 1. L07-6-04: câu trả lời khẳng định cho TD và cho điều khiển, độ dài gần như giữ nguyên

- **Gạch 2:** "Dự đoán theo $\pi$: Monte Carlo tới đáy nhờ lợi tức không chệch; TD(0) tới điểm cố định, sát đáy." Thêm khoảng 2 âm tiết. Câu này thay cụm cụt "có thể lệch" bằng kết luận có điều kiện.
- **Gạch 3:** "Điều khiển: Sarsa chỉ hội tụ khi $\pi$ cố định; Q-learning đủ bộ ba, không bảo đảm." Thêm 1 âm tiết. Chữ "chỉ" báo rằng khi $\pi$ đổi theo $w$ thì không có bảo đảm.
- **Hình:**
  - Đổi nhãn chấm rỗng thành "TD(0): điểm cố định" (≤ 5 âm tiết, không tính).
  - Thêm một mũi tên đỏ chạy dọc nhánh phải lên khỏi khung. Chân mũi tên ghi "khác chính sách", đầu mũi tên ghi "có thể phân kỳ" (mỗi nhãn ≤ 5 âm tiết, không tính).
  - Nhờ vậy, ý của gạch 3 có hình ngay trên trang trả lời.
- **Nếu còn chỗ** sau khi kiểm `deck_lint.py`, sửa gạch 4 thành: "$\mathcal S$ hữu hạn dù lớn: định lý áp dụng; liên tục: ngoài giả thiết; đặc trưng đặt sàn sai số." Đây là một giới hạn cụ thể của công cụ vừa học, không nêu bài sau.

### 2. L07-6-01: nối ký hiệu và nhãn bảo đảm (trang còn khoảng 30 âm tiết trống)

- **Dòng chú thích:** "(1) mục tiêu · $[\,\cdot\,]=\delta_t$: sai lệch với mục tiêu · $w^\top x$: dự đoán · (2) đặc trưng vừa ghé". Từ đó $\delta_t$ ở L07-6-03 có nghĩa trên trang.
- **Câu dưới công thức:** viết thành hai câu: "Mục tiêu TD chứa $w$ nhưng được coi là hằng: bán gradient. Lợi tức không chứa $w$: gradient thật."
- **Khối tính chất:** hàng trên "Hàm tuyến tính, sai số theo lần ghé", cùng chữ với L07-1-04. Hàng dưới "Đặc trưng cặp quyết định lớp tham lam".
- **Nhãn dưới ô cờ:** cả bốn khối cùng có nhãn ≤ 5 âm tiết. Monte Carlo: "tới cực tiểu". TD(0): "theo π: hội tụ". Giữ "π cố định: hội tụ" và "có thể phân kỳ". Khi đó sơ đồ tự mang cột Bảo đảm.

### 3. L07-6-03: nêu cơ chế phân kỳ, bỏ ký hiệu chưa định nghĩa, bớt chữ

- **Hàng 4, Giả thiết riêng:** "hai trạng thái, đích bỏ chuyển $s_2\to\varnothing$, $w_0\ne0$, bước học hằng". Độ dài gần như cũ. Cụm "đích bỏ chuyển" cho thấy vì sao đây là khác chính sách, và nối với hình "kéo về 0" ở L07-5-06.
- **Hàng 1, Công thức:** "$\hat v(s,w)=w_s$; khi gộp, hệ số chung của nhóm". Câu này thay $w_{g(s)}$, bỏ một ký hiệu mới.
- **Bớt chữ:** đưa "bước học Robbins–Monro" lên dòng giả thiết chung, đổi tên dòng thành "Giả thiết của định lý:". Hàng 4 là phản ví dụ nên giữ "bước học hằng". Cách này bớt khoảng 5 âm tiết. Sau đó kiểm `deck_lint.py`.

### 4. L07-6-05: câu đủ nghĩa, dùng đúng thuật ngữ, khoảng 80 âm tiết

- **Câu 3:** "Học $\hat q$ tuyến tính bằng mục tiêu cực đại trên chuyển từ hành vi khác: đổi gì để có bảo đảm hội tụ?"
- **Câu 4:** "Lò sưởi có đặc trưng trạng thái là nhiệt độ, luôn dương: chính sách tham lam theo $\hat q$ có bật khi lạnh, tắt khi nóng không?"
- Để giữ số đếm, bỏ "và" trong tiền tố: "Câu hỏi: trả lời, nêu kết quả đã dùng."

### 5. L07-6-02: tinh chỉnh chữ

- Ô Giới hạn của TD: "mục tiêu chệch; chưa chọn hành động".

### 6. Ngoài mạch 6 (giữ từ lần trước)

- **L07-4-09:** thêm một dòng "chi phí $O(dm)$ mỗi chuyển; mục tiêu chệch, ít phương sai".
- **L07-5-10, 5-11:** mở rộng thành bài tổng hợp có một câu dự đoán (Monte Carlo so với TD) và một câu điều khiển, vẫn trong hai trang.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L07-6-04 | Trả lời câu hỏi trung tâm | TD(0) chỉ được mô tả là "có thể lệch", không nói tới điểm cố định; điều khiển không nói trường hợp $\pi$ đổi theo $w$; hình chưa có phân kỳ | Đề xuất 1 |
| L07-6-03 | Cân bằng trực giác–chứng minh | "chỉ chuyển đầu" không cho thấy cơ chế khác chính sách gây phân kỳ | Đề xuất 3 |
| L07-6-01, 6-03 | Liên kết ví dụ–toán; Ý đồ | $\delta_t$ và $g(s)$ chưa có nghĩa trên mạch; "lớp tham lam" phải đoán | Đề xuất 2, 3 |
| L07-6-01 | Mạch dẫn dắt | Khối tính chất lệch chữ với L07-1-04; ô cờ TD(0) thiếu nhãn bảo đảm | Đề xuất 2 |
| L07-4-09, L07-5-10/11 | Mạch dẫn dắt | Lệch NT-RL-14 (đánh giá của Sarsa, bài tổng hợp); trừ nhẹ | Đề xuất 6 |
| L07-6-05 | Câu hỏi tự kiểm tra | Câu 3 dùng "dữ liệu cũ"; câu 4 thiếu chủ ngữ và nói sai "đặc trưng cặp là nhiệt độ" | Đề xuất 4 |
| L07-6-02 | Bảng phương pháp và giới hạn | "chệch" đứng một mình | Đề xuất 5 |
| L07-6-03 (và 6-02, 6-04) | Mật độ | Theo cách đếm của tôi, có nguy cơ vượt trần 80 âm tiết | Kiểm `deck_lint.py`; đề xuất 3 |

---

## Câu hỏi cho tác giả

1. **Trần 4 ký hiệu nội dòng trong bảng tổng kết.** L07-6-02 và L07-6-03 cần cột công thức (theo TB32), nên không thể vừa đủ cột đó vừa giữ ≤ 4 ký hiệu nội dòng. Trần này có áp cho cột công thức của bảng tổng kết không? Tôi không trừ điểm vì chỗ này.
2. **Giới hạn của hàng Q-learning (L07-6-02).** Ô "đủ bộ ba bất ổn" không chỉ tới một cải tiến cụ thể, vì luật cấm nêu tên hay số hiệu bài sau. Tôi không trừ điểm.
3. **Hộp câu hỏi lặp lại ở L07-6-04.** Hộp này dài khoảng 21 âm tiết và chép nguyên từ L07-1-10. Nó có tính vào trần 80 không? Nếu có, phần trả lời gần như không còn chỗ cho điều kiện của trường hợp liên tục.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích, lý do và cách chạy của cả bốn thuật toán, kể cả trọng số theo lần ghé và gộp trạng thái; còn phải đoán $g(s)$, "lớp tham lam" và cơ chế "chỉ chuyển đầu" (L07-6-01, L07-6-03). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: câu trả lời đã định tính, không còn số của ví dụ, có điều kiện "theo π"; còn câu TD(0) "có thể lệch" chưa khẳng định điểm tới, và thiếu trường hợp π đổi theo $w$ (L07-6-04). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự trang hợp lý và chữ trên sơ đồ khớp bảng; còn lệch chữ khối tính chất với L07-1-04, và lệch NT-RL-14 ở L07-4-09, L07-5-10/11. |
| Bảng phương pháp và giới hạn | 9 | Mốc 9: bốn hàng đủ mục tiêu, dữ liệu, bảo đảm, giới hạn, ba giới hạn đầu mở đúng hàng kế; chỉ còn tinh chỉnh chữ "chệch" (L07-6-02). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số hạng của công thức chung và bốn mục tiêu có nghĩa trên trang; còn $\delta_t$ và $g(s)$ ở L07-6-03 chưa được nhắc nghĩa trong mạch. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: đã có lý do cho bán gradient, cho Monte Carlo tới cực tiểu, hình sàn sai số và dòng chứng minh phân kỳ; còn thiếu trực giác vì sao học khác chính sách bỏ mất chuyển kéo $w$ về 0 (L07-6-03). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt; câu 3 dùng "dữ liệu cũ" lạ thuật ngữ, câu 4 thiếu chủ ngữ và nói sai đặc trưng cặp (L07-6-05). |
