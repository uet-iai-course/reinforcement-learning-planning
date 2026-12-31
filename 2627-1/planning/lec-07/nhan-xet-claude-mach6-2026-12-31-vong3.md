# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `1516448`; 8 trang (L07-6-00, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06, L07-6-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
# Báo cáo góp ý (bản sau chỉnh sửa, vòng 3): Bài 07, mạch 6 "Tổng kết" (L07-6-00 … L07-6-07)

## Kể lại như sinh viên

Tôi đóng vai một sinh viên đã học mạch 1–5. Tôi chỉ dựa vào 8 ảnh và chữ trên mặt trang.

### 1. Ý đồ của phần này

Bài đặt câu hỏi: khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào (hộp câu hỏi ở L07-6-04). Mạch này gom bốn thuật toán của bài về một công thức cập nhật chung, $w\leftarrow w+\alpha[Y_t-w^\top x]\,x$, trong đó chỉ mục tiêu $Y_t$ thay đổi giữa các thuật toán. Sau đó mạch so sánh dữ liệu dùng, bảo đảm và giới hạn của từng thuật toán, nêu các kết quả kèm giả thiết, rồi trả lời câu hỏi trung tâm. Câu trả lời có một hình parabol sai số, trên đó điểm Monte Carlo nằm ở đáy, điểm TD nằm sát đáy, và có một "sàn do đặc trưng". Mạch đi theo thứ tự: sơ đồ và công thức chung (L07-6-01) → bảng bốn phương pháp (L07-6-02) → kết quả và giả thiết (L07-6-03) → trả lời (L07-6-04) → câu hỏi tự kiểm tra (L07-6-05).

### 2. Từng phương pháp

**Bảng tra là trường hợp riêng (L07-6-03, hàng 1).** Khi mỗi trạng thái có đặc trưng chỉ thị riêng, mỗi trạng thái có một hệ số riêng, nên hàm tuyến tính trở lại đúng là bảng. **Không rút ra được từ trang chiếu (L07-6-01, L07-6-03):** gộp trạng thái cũng là một trường hợp riêng. Ý này chỉ hiện gián tiếp qua chữ "cùng nhóm" ở câu 1 của L07-6-05.

**Monte Carlo gradient.**
- Ý tưởng: lấy lợi tức làm mục tiêu, rồi sửa tham số theo sai lệch nhân với đặc trưng.
- Cách chạy: chạy hết một lượt và tính lợi tức tại mỗi bước. Với mỗi trạng thái đã ghé, lấy lợi tức trừ dự đoán hiện tại, nhân với bước học và đặc trưng của trạng thái đó, rồi cộng vào tham số. Ý này đọc từ L07-6-01 và cột "Dữ liệu: cả lượt" ở L07-6-02.
- Vì sao giải được vấn đề: tham số dùng chung (ô cờ thứ nhất được tô), nên cập nhật lan sang trạng thái chưa gặp. Lợi tức không chệch nên thuật toán tới đáy, tức cực tiểu sai số giá trị (gạch 2 ở L07-6-04, mới ở vòng này). Lợi tức không chứa $w$ nên đây là gradient thật (L07-6-01).
- **Không rút ra được từ trang chiếu (L07-6-03, L07-6-04):** sai số giá trị được cân theo tần suất ghé, tức theo $\mu$. Trên cả mạch, $\overline{\mathrm{VE}}$ chỉ được gọi là "sai số giá trị", không có trọng số.

**TD(0) bán gradient.**
- Ý tưởng: thay lợi tức bằng thưởng cộng chiết khấu nhân dự đoán ở trạng thái kế, để cập nhật được ngay sau mỗi chuyển.
- Cách chạy: sau mỗi chuyển, tạo mục tiêu từ thưởng và dự đoán kế. Mục tiêu chứa $w$ nhưng được coi là hằng, nên đây là bán gradient. Lấy mục tiêu trừ dự đoán, nhân với đặc trưng, rồi sửa tham số.
- Khác Monte Carlo: không chờ hết lượt, nhưng mục tiêu chệch, và điểm tới là nơi trung bình của sai số TD nhân đặc trưng bằng 0. Hình ở L07-6-04 cho thấy điểm này nằm trên sườn parabol, cao hơn đáy một chút. Nhờ hình, câu "có thể lệch" nay hiểu được.
- **Không rút ra được từ trang chiếu (L07-6-03, L07-6-04):** vì sao TD cần dữ liệu sinh từ chính $\pi$. Giả thiết này có trong bảng, nhưng gạch 2 ở L07-6-04 lại không nhắc điều kiện "theo chính sách".

**Sarsa bán gradient.**
- Ý tưởng: học giá trị có tham số của cặp trạng thái–hành động. Mục tiêu dùng giá trị của cặp kế đã chọn.
- Cách chạy: thực hiện hành động, quan sát thưởng và trạng thái kế, chọn trước hành động kế, tạo mục tiêu từ cặp kế, rồi sửa tham số theo đặc trưng của cặp. Nhãn "$x(S_t)$ hay $x(S_t,A_t)$" ở L07-6-01 nối được công thức chung với cột Mục tiêu.
- Vì sao cần: hàm giá trị trạng thái "chưa chọn hành động" (nhãn trên cạnh nối hai hàng).
- Bảo đảm và giới hạn: khi chính sách cố định thì hội tụ (nay ghi ngay dưới ô cờ của Sarsa); khi chính sách đổi theo $w$ thì có thể dao động. Sarsa học "giá trị ε-tham lam", nên từ đây tôi suy được chính sách đang dùng là ε-tham lam.
- **Không rút ra được từ trang chiếu (L07-6-01):** khối tính chất "Đặc trưng cặp" không nêu tính chất nào. Câu 4 ở L07-6-05 lại cần đúng tính chất này: đặc trưng cặp quyết định lớp chính sách tham lam đạt được.

**Q-learning bán gradient.**
- Ý tưởng: mục tiêu dùng giá trị lớn nhất ở trạng thái kế, nên nhắm tới chính sách tham lam trong khi học từ chuyển của một hành vi khác.
- Khác Sarsa: có thêm yếu tố khác chính sách, nên đủ ba ô cờ của bộ ba bất ổn. Hệ quả là không có bảo đảm chung, và khối có khung đỏ "có thể phân kỳ". Phần này kể lại được hoàn toàn nhờ chú giải ô cờ.

**Phản ví dụ phân kỳ (L07-6-03, hàng 4).** Nay đọc được: TD(0) khác chính sách trên hai trạng thái, chỉ cập nhật chuyển đầu, tham số đầu khác 0, bước học hằng, thì phân kỳ khi $\gamma>\tfrac12$.
- **Không rút ra được từ trang chiếu:** vì sao ngưỡng là $\tfrac12$. Lý do là mục tiêu bằng $2\gamma$ lần dự đoán, nên mỗi cập nhật nhân $w$ với một số lớn hơn 1.
- "chuyển đầu" là chuyển đầu của cái gì: phải nhớ hình mảnh hai trạng thái ở mạch 5.

### 3. Công thức chính

**L07-6-01, $w\leftarrow w+\alpha[Y_t-w^\top x]\,x$:**
- $Y_t$ là mục tiêu.
- Ngoặc vuông là "sai lệch so với mục tiêu". Nhãn này nay không còn trùng chữ với "sai số giá trị".
- $x$ là đặc trưng vừa ghé.
- $w^\top x$ là dự đoán: không có nhãn, nhưng đọc ra được.
- $\alpha$ là bước học, biết từ Bài 05.
- Câu "Mục tiêu chứa $w$ coi là hằng: bán gradient; lợi tức Monte Carlo: gradient thật" cho biết vì sao có hai tên.

**L07-6-02, bốn mục tiêu:** thưởng, chiết khấu, ước lượng kế, cực đại theo hành động. Màu thống nhất với cả bài. Kể lại được đầy đủ.

**L07-6-03:**
- $\hat v(s,w)=w_s$: kể lại được.
- $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$: tại điểm Monte Carlo tới, gradient của sai số giá trị bằng 0, tức là cực tiểu. Tên $\overline{\mathrm{VE}}$ nay có trên trang. **Không rút ra được từ trang chiếu:** $\overline{\mathrm{VE}}$ cân theo trọng số nào. $w_{\mathrm{MC}}$ không được gọi tên, phải suy từ hàng.
- $\mathbb E[\delta_t\,x(S_t)]=0$: cập nhật trung bình bằng 0. Kể lại được.
- $\gamma>\tfrac12$: kể được điều kiện, không kể được lý do (xem mục 2).

**L07-6-04, hình:**
- Trục đứng là sai số giá trị, trục ngang là $w$.
- Đáy là Monte Carlo. TD nằm sát đáy, trên sườn trái.
- Dải xám là "sàn do đặc trưng": không $w$ nào xuống dưới sàn này. Đây là trực giác tốt cho "đặc trưng đặt sàn sai số".
- **Phải đoán (L07-6-04):** "tỉ số 76/75" là tỉ số của hai đại lượng nào. Phải tự chia 6,55 cho 6,46.

### Cần sửa trước

1. **L07-6-04:** hình dùng số của ví dụ (6,55; 6,46; 76/75; các vạch trục; chú thích "Xe đua"). Điều này trái TB32, vì Tổng kết phải định tính. Gạch 2 lại mất điều kiện "theo chính sách" của TD(0).
2. **L07-6-03, L07-6-04:** không trang nào nói sai số giá trị cân theo tần suất ghé.
3. **L07-6-03:** hàng phản ví dụ chưa có dòng lý do cho ngưỡng $\gamma>\tfrac12$.
4. **L07-6-01:** gộp trạng thái chưa được nêu là trường hợp riêng, và khối "Đặc trưng cặp" chưa nêu tính chất.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm? | Mức độ |
|---|---|---|
| 1. L07-6-04: viết lại bốn gạch, thêm hình định tính không số | Một phần | **Gạch:** gạch 1 và gạch 3 làm đúng. Gạch 2 thêm được lý do ("lợi tức không chệch"), đây là chỗ tốt nhất của vòng này. Nhưng gạch 2 bỏ mất "theo chính sách" và "điểm cố định", và vẫn dùng khẩu ngữ "đáy", cụm cụt "có thể lệch". Gạch 4 nối được với hình ("đặt sàn sai số"), nhưng nửa đầu vẫn dễ đọc thành "định lý vô dụng khi không gian lớn". **Hình:** có, và dải "sàn do đặc trưng" là ý hay. Nhưng hình mang số của ví dụ, trái với đề xuất "không có số" và trái TB32; cũng chưa có mũi tên khác chính sách → phân kỳ. |
| 2. L07-6-03: giả thiết chung; thống nhất hai hàng; hàng 4 bằng chữ; nêu $\overline{\mathrm{VE}}$ | Gần đủ | **Tốt.** Dòng giả thiết chung đúng. Hai hàng cùng ghi "dữ liệu từ π, Robbins–Monro". Hàng 4 viết bằng chữ, nêu tên thuật toán, và hết lỗi dấu phẩy đầu dòng. $\overline{\mathrm{VE}}$ được gọi tên, nhưng thiếu vế "cân theo tần suất ghé". |
| 3. L07-6-01: tiêu đề, nút bài toán, khối tính chất, nhãn π cố định, dải trường hợp riêng, chú thích, câu gradient thật | Phần lớn | **Đã làm:** tiêu đề, nút bài toán (Mát → $\hat v$; Mát → $\hat q$ chậm, $\hat q$ nhanh), "π cố định: hội tụ" đặt dưới ô cờ, chú thích "sai lệch so với mục tiêu", câu "gradient thật". **Chưa làm:** khối "Hàm tuyến tính, sai số" vẫn cụt; "Đặc trưng cặp" chưa nêu tính chất; dải dưới chưa có trường hợp riêng; nút bài toán thiếu nhãn "đánh giá chính sách", "so sánh hành động" như ở L07-1-04. |
| 4. L07-6-02: Sarsa, Q-learning, Monte Carlo | Phần lớn | **Tốt.** Có "giá trị ε-tham lam", "π cố định: hội tụ; π theo $w$: có thể dao động", "chuyển từ hành vi khác" (hết ký hiệu $b$). Hàng Monte Carlo vẫn ghi "cực tiểu sai số". |
| 5. L07-6-05: tiền tố, câu 2, câu 3, câu 4 | Một phần | Tiền tố có. Câu 4 bỏ được "dạng khối". Câu 2 chưa có vế "khi nào". Câu 3 vẫn mở bằng "Robot:" theo kiểu cụm, và "bảo đảm TD" mơ hồ. Câu 4 vẫn thiếu chủ ngữ ("Tham lam có bật lò…"). |
| 6. Ngoài mạch: L07-4-09; L07-5-10/11 | Chưa | Chi phí $O(dm)$ nay nằm ở trang listing L07-4-06, còn chệch–phương sai nằm ở trang cài đặt L07-4-08. Trang đánh giá L07-4-09 vẫn chỉ có điểm dừng. Bài tổng hợp L07-5-10/11 vẫn chỉ dùng mảnh hai trạng thái. |

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Dự đoán $v_\pi$ | Điều khiển $q$ |
|---|---|---|
| Bài toán | L07-1-06 ✓ | L07-1-06, L07-4-01 ✓ |
| Ví dụ | L07-1-07 (xe đua, $\gamma=\tfrac12$, $x=(1;2)$, hai lượt) ✓ | L07-4-02 ✓ |
| Ứng dụng có nguồn | L07-1-09 ✓ | L07-1-09, L07-4-03 ✓ |
| Tính chất | L07-2-01 … 2-07 ✓ | L07-4-04 ✓ |
| Ý tưởng + một cập nhật tính tay | L07-2-08 ✓ | L07-4-05 ✓ |
| Listing chia hàm con | L07-2-09 ✓ | L07-4-06 ✓ |
| Chạy tay hiện dần | L07-2-10 ✓ | L07-4-07 ✓ |
| Cài đặt | L07-2-11 ✓ | L07-4-08: có cả chệch–phương sai ⚠ |
| Đánh giá | L07-2-12 … 2-14 ✓ | L07-4-09: chỉ có điểm dừng; chi phí nằm ở 4-06, chệch–phương sai ở 4-08 ⚠ |
| Cải tiến, vòng rút gọn | TD(0): con số ở 3-01 → ý tưởng 3-02, 3-03 → dòng đổi 3-04 → chạy tay 3-05 → $\mathbf Aw=\mathbf c$ ở 3-06, 3-07 → hội tụ 3-08, 3-09 → cận chỉ cho nhiệm vụ tiếp diễn ở 3-10 → tỉ số $\overline{\mathrm{VE}}$ ở 3-11 ✓ | Q-learning: $\tfrac{743}{729}$ ở 5-01 → 5-02 → 5-03 → 5-04 → phản ví dụ 5-05, 5-06 → bộ ba 5-07, 5-08 ✓ |
| Câu hỏi / bài tập | 2-15, 2-16; 3-11, 3-12 ✓ | 4-10, 4-11; 5-09, 5-10 ✓ |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | — | L07-5-10, 5-11 chỉ gom nội dung mạch 5 ⚠ |

Các giả thiết trong mạch 6 đều đúng như ghi chú:
- TD cần dữ liệu từ π (L07-6-03).
- Hướng TD không là gradient (câu 2 ở L07-6-05).
- Q-learning không có bảo đảm chung (L07-6-02).
- Cận (9.14) không xuất hiện, nên không có chỗ dùng sai.

Chỗ lệch trình tự trong mạch 6 (điểm trừ "Mạch dẫn dắt"):
- **L07-6-01 lệch hình với L07-1-04:** hàng Điều khiển ở L07-6-01 có khối tính chất "Đặc trưng cặp", còn L07-1-04 không có. Ngược lại, L07-1-04 có nhãn "đánh giá chính sách", "so sánh hành động" ở nút bài toán, còn L07-6-01 không có.
- **Hai tên cho một giới hạn:** cạnh Sarsa → Q-learning ở L07-6-01 ghi "giá trị thăm dò", còn ô Giới hạn ở L07-6-02 ghi "giá trị ε-tham lam".

Các chỗ ⚠ ở mạch 4 và 5 nên xử lý tại chỗ; tôi chỉ trừ nhẹ.

---

## Nhận xét từng trang

**L07-6-00.** Năm cụm từ khóa đều là kiến thức nắm được sau mạch. Không có vấn đề.

**L07-6-01.**
- Tốt:
  - Công thức chung đúng cho cả hai bài toán.
  - Chú thích ngoặc vuông hết trùng chữ.
  - Câu gradient thật / bán gradient cho lý do.
  - Nút bài toán đã có.
  - Ô cờ và khung đỏ đọc được không cần chữ.
- Còn bốn chỗ cần sửa:
  - Khối "Hàm tuyến tính, sai số" cụt.
  - Khối "Đặc trưng cặp" không nêu tính chất.
  - Dải "đặc trưng chọn tay" chưa mang quan hệ "trường hợp riêng".
  - Cạnh "giá trị thăm dò" lệch chữ với bảng.
- Câu bán gradient gồm hai cụm hai chấm nối nhau. Viết thành hai câu đủ nghĩa sẽ dễ đọc hơn.
- Trang còn nhiều chỗ dưới trần 80, khoảng 40 âm tiết.

**L07-6-02.**
- Đủ bốn hàng và bốn cột; ba giới hạn đầu mở đúng hàng kế.
- Còn hai chỗ cần sửa:
  - "cực tiểu sai số" ở hàng Monte Carlo nên là "cực tiểu sai số giá trị".
  - "chệch" ở hàng TD là một chữ đứng một mình, nên viết "mục tiêu chệch".
- Trang ở sát trần: theo cách đếm của tôi, khoảng 77 âm tiết không kể tiêu đề cột.

**L07-6-03.**
- Tốt: giả thiết chung đúng, hai hàng thống nhất cách ghi, hàng 4 đọc được.
- Còn ba chỗ cần sửa:
  - $\overline{\mathrm{VE}}$ thiếu trọng số.
  - "chỉ chuyển đầu" là cụm cụt, nên viết "chỉ cập nhật chuyển đầu".
  - Ô Công thức của hàng 4 chỉ ghi ngưỡng, không ghi lý do.
- Gộp trạng thái vẫn vắng mặt.
- Theo cách đếm của tôi, trang khoảng 80–90 âm tiết, có thể đã vượt trần 80. Cần kiểm bằng `deck_lint.py` trước khi thêm chữ.

**L07-6-04.**
- Hình là bước tiến lớn về trực quan: một hình cho thấy cùng lúc Monte Carlo ở đáy, TD lệch nhẹ, và sàn do đặc trưng.
- Hình vi phạm TB32 qua các số 6,55, 6,46, 76/75, các vạch trục và chú thích "Xe đua: TD(0) sát đáy.".
- Hộp "tỉ số 76/75" không nói là tỉ số của hai đại lượng nào.
- Gạch 2 thiếu điều kiện "theo chính sách"; "đáy" là khẩu ngữ, "có thể lệch" là cụm cụt.
- Gạch 3: "Q-learning không bảo đảm" thiếu tân ngữ và lý do, dù chỉ cần "đủ bộ ba".
- Gạch 4: "Định lý cần $\mathcal S$ hữu hạn" vẫn dễ hiểu sai.
- Theo cách đếm của tôi, trang khoảng 80 âm tiết, đúng trần.

**L07-6-05.**
- Bốn câu kiểm bốn phân biệt đúng chỗ: khái quát hóa, bán gradient với gradient, bộ ba, lớp chính sách của đặc trưng.
- Câu 3 có hai vấn đề:
  - Vẫn là chuỗi cụm sau "Robot:".
  - "bảo đảm TD" mơ hồ, và vẫn dễ dẫn tới đáp án thiếu. Đáp án đúng là: cả dữ liệu lẫn mục tiêu phải theo cùng một chính sách cố định.
- Câu 4 thiếu chủ ngữ. Bối cảnh "lò" chưa có một chữ giải thích.
- Câu 2 thiếu "khi nào".
- Trang khoảng 81 âm tiết, sát trần.

**L07-6-06, L07-6-07.** Đúng chức năng. Có nguồn của ví dụ (CS188). "Bài tiếp theo" chỉ là liên kết.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### 1. L07-6-04: bỏ số khỏi hình, đưa điều kiện vào câu trả lời, giữ khoảng 80 âm tiết

**Hình định tính**, cùng bố cục với hình hiện tại. Mọi nhãn ≤ 5 âm tiết nên không tính vào số đếm.
- Parabol có trục đứng "sai số giá trị", trục ngang "$w$", không có vạch số.
- Chấm đặc ở đáy, nhãn "Monte Carlo: cực tiểu".
- Chấm rỗng trên sườn trái, cao hơn đáy một chút, nhãn "điểm cố định TD".
- Giữ dải xám "sàn do đặc trưng".
- Thêm một mũi tên đỏ chạy dọc nhánh phải ra khỏi khung, chân mũi tên ghi "khác chính sách", đầu mũi tên ghi "có thể phân kỳ".
- Bỏ hộp "tỉ số 76/75" và chú thích "Xe đua: TD(0) sát đáy." (bớt 5 âm tiết).

**Bốn gạch:**
1. "Tham số chung: cập nhật lan sang trạng thái chưa gặp." (11)
2. "Theo π: Monte Carlo tới cực tiểu nhờ lợi tức không chệch; TD(0) tới điểm cố định." (17)
3. "Sarsa hội tụ khi chính sách cố định; Q-learning đủ bộ ba, không bảo đảm." (15)
4. "$\mathcal S$ hữu hạn dù lớn: định lý vẫn áp dụng; đặc trưng đặt sàn sai số." (16)

Cộng với hộp câu hỏi (21 âm tiết), tổng khoảng 80. Như vậy câu trả lời định tính, có điều kiện cho cả bốn thuật toán, có lý do cho Monte Carlo, và hình mang lý do cho TD và cho phân kỳ.

### 2. L07-6-01: hoàn tất sơ đồ (trang còn khoảng 40 âm tiết trống)

- **Khối tính chất hàng trên:** "Hàm tuyến tính, sai số giá trị cân theo lần ghé", cùng chữ với L07-1-04. Nhờ đó trọng số $\mu$ có mặt trong mạch mà không tốn chỗ ở L07-6-03.
- **Khối tính chất hàng dưới:** "Đặc trưng cặp: quyết định lớp tham lam".
- **Nút bài toán:** thêm nhãn "đánh giá chính sách" dưới $\hat v$ và "so sánh hành động" dưới $\hat q$, như L07-1-04.
- **Dải dưới:** "đặc trưng chọn tay". Bên trong dải vẽ hai ô nhỏ: "chỉ thị → bảng tra" và "chỉ thị nhóm → gộp trạng thái", có chung chú thích "trường hợp riêng".
- **Cạnh Sarsa → Q-learning:** "giá trị ε-tham lam", cùng chữ với L07-6-02.
- **Câu dưới công thức:** "Mục tiêu TD chứa $w$ nhưng được coi là hằng: bán gradient. Lợi tức không chứa $w$: gradient thật." Thêm "$w^\top x$: dự đoán" vào dòng chú thích.
- **Ngoài mạch:** thêm khối "Đặc trưng cặp" vào L07-1-04 để hai sơ đồ cùng hình.

### 3. L07-6-03: thêm dòng lý do cho phân kỳ, không tăng số đếm

- **Hàng 4, cột Công thức:** thay "$\gamma>\tfrac12$" bằng "$w\leftarrow\bigl(1+\alpha(2\gamma-1)\bigr)w$, hệ số $>1$ khi $\gamma>\tfrac12$". Đây là một dòng chứng minh, không dùng số của ví dụ.
- **Hàng 4, cột Kết quả:** "TD(0) khác chính sách: phân kỳ".
- **Hàng 4, cột Giả thiết riêng:** "hai trạng thái, chỉ cập nhật chuyển đầu, tham số đầu khác 0, bước học hằng".
- Nếu đề xuất 2 đã đưa "cân theo lần ghé" lên sơ đồ, giữ nguyên "$\overline{\mathrm{VE}}$: sai số giá trị" ở hàng 2. Nếu không, đổi thành "sai số giá trị cân theo lần ghé" và bớt chữ ở chỗ khác.
- Kiểm số đếm bằng `deck_lint.py`.

### 4. L07-6-05: câu hỏi đủ nghĩa, khoảng 80 âm tiết

- "Câu hỏi: nêu kết quả đã dùng."
- **Câu 1:** "Gộp trạng thái: cập nhật một trạng thái đổi trạng thái cùng nhóm thế nào?" Câu này đồng thời gọi đúng tên trường hợp riêng.
- **Câu 2:** "Vì sao hướng TD(0) không là gradient sai số giá trị? Nó tới đâu, khi nào?"
- **Câu 3:** "Học $\hat q$ tuyến tính bằng mục tiêu cực đại trên dữ liệu cũ: đổi gì để có bảo đảm hội tụ?" Đáp án cần nêu: cả dữ liệu lẫn mục tiêu theo cùng một chính sách cố định.
- **Câu 4:** "Lò sưởi có đặc trưng nhiệt độ luôn dương: tham lam theo $\hat q$ có bật khi lạnh, tắt khi nóng không?"

### 5. L07-6-02: tinh chỉnh chữ

- Hàng Monte Carlo, cột Bảo đảm: "cực tiểu sai số giá trị".
- Hàng TD, cột Giới hạn: "mục tiêu chệch; chưa chọn hành động".
- Để giữ số đếm, bỏ chữ "có" trong ô "không có bảo đảm chung".

### 6. Ngoài mạch 6

- **L07-4-09:** thêm một dòng "chi phí $O(dm)$ mỗi chuyển; mục tiêu chệch, ít phương sai", chuyển từ L07-4-06 và L07-4-08 về đây.
- **L07-5-10, 5-11:** mở rộng thành bài tổng hợp có ít nhất một câu dự đoán (Monte Carlo với TD) và một câu điều khiển, vẫn trong hai trang.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L07-6-04 | Trả lời câu hỏi trung tâm | Hình dùng số của ví dụ (trái TB32); gạch 2 thiếu điều kiện "theo chính sách" của TD; "đáy", "có thể lệch", "không bảo đảm" cụt; gạch 4 dễ hiểu sai | Đề xuất 1 |
| L07-6-03 | Cân bằng trực giác–chứng minh | Ngưỡng phân kỳ $\gamma>\tfrac12$ không có dòng lý do; không có trực giác vì sao TD cần dữ liệu từ π | Đề xuất 3; mũi tên đỏ ở đề xuất 1 |
| L07-6-03, 6-04 | Liên kết ví dụ–toán; Ý đồ | $\overline{\mathrm{VE}}$ thiếu trọng số theo lần ghé; "tỉ số 76/75" không rõ là tỉ số gì | Đề xuất 1, 2 |
| L07-6-01, 6-03 | Yêu cầu "trường hợp riêng"; Ý đồ | Gộp trạng thái không được nêu là trường hợp riêng | Đề xuất 2, câu 1 ở đề xuất 4 |
| L07-6-01 | Mạch dẫn dắt; Ý đồ | Khối "Đặc trưng cặp" không nêu tính chất; khối "sai số" cụt; lệch hình với L07-1-04; "giá trị thăm dò" và "giá trị ε-tham lam" là hai tên cho một giới hạn | Đề xuất 2 |
| L07-4-08/4-09, L07-5-10/5-11 | Mạch dẫn dắt | Lệch NT-RL-14 (đánh giá của Sarsa, bài tổng hợp) | Đề xuất 6 |
| L07-6-05 | Câu hỏi tự kiểm tra | Câu 3 cụt và "bảo đảm TD" mơ hồ; câu 4 thiếu chủ ngữ; câu 2 thiếu "khi nào" | Đề xuất 4 |
| L07-6-02 | Bảng phương pháp | "cực tiểu sai số", "chệch" cụt | Đề xuất 5 |

---

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng trong bảng tổng kết.** L07-6-02 và L07-6-03 có cột công thức (theo TB32), nên không thể vừa đủ cột đó vừa giữ ≤ 4 ký hiệu nội dòng. Trần 4 ký hiệu có áp cho cột công thức của bảng tổng kết không? Tôi không trừ điểm vì chỗ này.
2. **Giới hạn của hàng Q-learning (L07-6-02).** Ô "đủ bộ ba bất ổn" không chỉ tới một cải tiến cụ thể, vì luật cấm nêu tên hay số hiệu bài sau. Tôi không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích, lý do và cách chạy cả bốn thuật toán, kể cả lý do Monte Carlo tới cực tiểu; còn phải lấy từ mạch trước trọng số của $\overline{\mathrm{VE}}$, gộp trạng thái, tính chất của đặc trưng cặp (L07-6-01, L07-6-03). |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: có điều kiện cho Sarsa và Q-learning, nhưng hình ở L07-6-04 lặp số của ví dụ và gạch 2 thiếu điều kiện "theo chính sách" của TD(0). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự trang hợp lý và sơ đồ đã có nút bài toán; còn lệch hình với L07-1-04, hai tên cho một giới hạn, và lệch NT-RL-14 ở L07-4-09, L07-5-10/11. |
| Bảng phương pháp và giới hạn | 9 | Mốc 9: bốn hàng đủ mục tiêu, dữ liệu, bảo đảm, giới hạn, và ba giới hạn đầu mở đúng hàng kế; phần còn lại chỉ là tinh chỉnh chữ ("cực tiểu sai số", "chệch"). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi ký hiệu của công thức chung, bốn mục tiêu và L07-6-03 đều có nghĩa trên trang; còn thiếu trọng số của $\overline{\mathrm{VE}}$ và nghĩa của "tỉ số 76/75" ở L07-6-04. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: đã có lý do cho bán gradient, cho Monte Carlo tới cực tiểu, và hình sàn sai số; ngưỡng phân kỳ $\gamma>\tfrac12$ và điều kiện dữ liệu của TD ở L07-6-03 vẫn chưa có dòng lý do hay trực giác. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng cho cả dự đoán lẫn điều khiển, nhưng câu 3 ở L07-6-05 còn cụt, mơ hồ ("bảo đảm TD") và câu 4 thiếu chủ ngữ. |
