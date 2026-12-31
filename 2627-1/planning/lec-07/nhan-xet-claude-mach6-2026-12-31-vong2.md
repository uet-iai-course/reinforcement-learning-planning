# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 07 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-07-xap-xi-ham.html` tại `7504d19` cộng thay đổi chưa commit; 8 trang (L07-6-00, L07-6-01, L07-6-02, L07-6-03, L07-6-04, L07-6-05, L07-6-06, L07-6-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 9,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Báo cáo góp ý (bản sau chỉnh sửa): Bài 07, mạch 6 "Tổng kết" (L07-6-00 … L07-6-07)

## Kể lại như sinh viên

Tôi đóng vai một sinh viên đã học mạch 1–5. Tôi chỉ dựa vào ảnh và chữ trên 8 trang của mạch này.

### 1. Ý đồ của phần này

Mạch này đưa bốn thuật toán của bài về một công thức cập nhật tham số chung, $w\leftarrow w+\alpha[Y_t-w^\top x]\,x$. Trong công thức đó, chỉ mục tiêu $Y_t$ thay đổi giữa các thuật toán. Sau đó mạch so sánh dữ liệu dùng, bảo đảm và giới hạn của từng thuật toán, nêu các kết quả kèm giả thiết, rồi trả lời câu hỏi đặt ra ở đầu bài. Lý do cần làm việc này đọc được từ hộp câu hỏi ở L07-6-04: không gian trạng thái quá lớn để lập bảng. Gạch đầu tiên bên dưới hộp nói thêm rằng cập nhật lan sang trạng thái chưa gặp. Mạch đi theo thứ tự: sơ đồ và công thức chung (L07-6-01) → bảng bốn phương pháp (L07-6-02) → kết quả và giả thiết (L07-6-03) → trả lời câu hỏi trung tâm (L07-6-04) → câu hỏi tự kiểm tra (L07-6-05).

### 2. Từng phương pháp

**Bảng tra như một trường hợp riêng (L07-6-03, hàng 1).** Khi mỗi trạng thái có một đặc trưng chỉ thị riêng, mỗi trạng thái nhận một hệ số riêng, và hàm tuyến tính trở lại đúng là bảng. **Không rút ra được từ trang chiếu (L07-6-01, L07-6-03):** gộp trạng thái cũng là một trường hợp riêng. Ý này chỉ hiện gián tiếp qua chữ "cùng nhóm" ở câu hỏi 1 của L07-6-05.

**Monte Carlo gradient.**
- Ý tưởng: lấy lợi tức làm mục tiêu và sửa tham số theo sai lệch nhân với đặc trưng.
- Cách chạy: chạy hết một lượt và tính lợi tức tại mỗi bước. Với mỗi trạng thái đã ghé, lấy lợi tức trừ dự đoán hiện tại, nhân với bước học và với đặc trưng của trạng thái đó, rồi cộng vào tham số. (Đọc từ L07-6-01 và từ cột "Dữ liệu: cả lượt" ở L07-6-02.)
- Vì sao giải được vấn đề: tham số dùng chung (ô cờ thứ nhất được tô), nên một cập nhật lan sang các trạng thái khác. Thuật toán dừng ở "cực tiểu sai số".
- **Không rút ra được từ trang chiếu (L07-6-02, L07-6-03):**
  - "Sai số" ở đây là sai số giá trị, cân theo tần suất ghé. Ký hiệu $\overline{\mathrm{VE}}$ xuất hiện ở L07-6-03 nhưng không được gọi tên. Phân bố $\mu$ không có ở trang nào của mạch.
  - Vì sao dùng lợi tức thì tới đúng cực tiểu (vì lợi tức trung bình bằng giá trị thật).

**TD(0) bán gradient.**
- Ý tưởng: thay lợi tức bằng thưởng cộng chiết khấu nhân dự đoán ở trạng thái kế, để cập nhật được ngay sau mỗi chuyển.
- Cách chạy: sau mỗi chuyển, tạo mục tiêu từ thưởng vừa nhận và dự đoán ở trạng thái kế. Mục tiêu được giữ như hằng khi lấy đạo hàm, nên đây là "bán gradient" (L07-6-01 nói thẳng ý này). Lấy mục tiêu trừ dự đoán hiện tại, nhân với đặc trưng, rồi sửa tham số.
- Khác Monte Carlo ở đâu: không phải chờ hết lượt. Đổi lại, mục tiêu bị chệch, và điểm tới là nơi trung bình của sai số TD nhân với đặc trưng bằng 0, chứ không phải cực tiểu.
- **Không rút ra được từ trang chiếu (L07-6-04):** "có thể lệch" là lệch khỏi cái gì, và lệch xa tới đâu.
- **Không rút ra được từ trang chiếu (L07-6-03):** vì sao TD cần dữ liệu sinh từ chính $\pi$.

**Sarsa bán gradient.**
- Ý tưởng: học giá trị của cặp trạng thái–hành động có tham số, với mục tiêu dùng giá trị của cặp kế đã chọn.
- Cách chạy: thực hiện hành động, quan sát thưởng và trạng thái kế, chọn trước hành động kế, tạo mục tiêu từ giá trị của cặp kế đó, rồi sửa tham số theo đặc trưng của cặp. Công thức chung ở L07-6-01 nay ghi rõ "$x(S_t)$ hay $x(S_t,A_t)$", nên ghép công thức chung với cột Mục tiêu cho ra đúng quy tắc.
- Vì sao giải được vấn đề: hàm giá trị trạng thái "chưa chọn hành động" (nhãn trên cạnh nối hai hàng), còn giá trị của cặp thì so trực tiếp được.
- Giới hạn: học giá trị thăm dò. Khi chính sách cố định thì hội tụ như TD; khi chính sách đổi theo $w$ thì có thể dao động.
- **Không rút ra được từ trang chiếu (L07-6-02):** $\pi$ ở đây là chính sách ε-tham lam theo $\hat q$. Trang không nói cách thăm dò, nên phải đoán nghĩa của "$\pi$ theo $w$".
- **Không rút ra được từ trang chiếu (L07-6-01):** khối "Đặc trưng cặp" có thẻ "tính chất" nhưng không nêu tính chất nào. Câu hỏi 4 ở L07-6-05 lại cần đúng tính chất này (đặc trưng cặp quyết định lớp chính sách tham lam).

**Q-learning bán gradient.**
- Ý tưởng: mục tiêu dùng giá trị lớn nhất của cặp kế, nên nhắm tới giá trị của chính sách tham lam trong khi học từ dữ liệu của một hành vi khác.
- Khác Sarsa ở đâu: thêm yếu tố khác chính sách nên có đủ ba ô cờ của bộ ba bất ổn. Kết quả là không có bảo đảm chung và có thể phân kỳ (khung đỏ trên sơ đồ). Phần này kể lại được nhờ chú giải ô cờ.

**Phản ví dụ phân kỳ (L07-6-03, hàng 4).** **Không rút ra được từ trang chiếu:**
- thuật toán nào phân kỳ (TD(0) dự đoán khác chính sách hay Q-learning), vì hàng chỉ ghi "Hai trạng thái, khác chính sách";
- $s_1$, $s_2$, $w_0$ là gì;
- vì sao ngưỡng là $\gamma>\tfrac12$.

### 3. Công thức chính

- **L07-6-01, $w\leftarrow w+\alpha[Y_t-w^\top x]\,x$:**
  - $Y_t$ là mục tiêu, khác nhau giữa bốn thuật toán.
  - $w^\top x$ là dự đoán hiện tại. Trang không ghi nhãn "dự đoán", nhưng đọc ra được.
  - Ngoặc vuông là sai lệch so với mục tiêu.
  - $x$ là đặc trưng vừa ghé. Nó chọn hệ số nào bị sửa và sửa nhiều hay ít.
  - $\alpha$ không có nhãn (biết từ Bài 05).
  - Chỗ dễ nhầm: ngoặc vuông được gọi là "sai số", trùng chữ với "cực tiểu sai số" ở L07-6-02, L07-6-03 và "đáy sai số" ở L07-6-04. Hai chữ đó chỉ hai đại lượng khác nhau.
- **L07-6-02, bốn mục tiêu:** $\color{orange}R_{t+1}$ là thưởng, $\gamma$ là chiết khấu, $\hat v$ hay $\hat q$ ở bước kế là ước lượng dùng lại, $\max_a$ chọn hành động tốt nhất. Màu thống nhất với cả bài. Kể lại được đầy đủ.
- **L07-6-03:**
  - $\hat v(s,w)=w_s$: kể lại được.
  - $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$: gradient bằng 0 tại điểm Monte Carlo tới. **Không rút ra được từ trang chiếu:** $\overline{\mathrm{VE}}$ là gì và cân theo trọng số nào.
  - $\mathbb E[\delta_t x(S_t)]=0$ với $\delta_t$ là sai số TD: cập nhật trung bình bằng 0. Kể lại được, và cột giả thiết cho biết dữ liệu sinh từ $\pi$.
  - $\gamma>\tfrac12$: **không rút ra được từ trang chiếu** (xem phần phản ví dụ ở trên).

**Cần sửa trước:**
1. $\overline{\mathrm{VE}}$ và "cân theo tần suất ghé" chưa có nghĩa trên trang, và chữ "sai số" đang chỉ hai đại lượng.
2. Hàng phản ví dụ chỉ có tên.
3. Không kết quả nào có một dòng lý do: vì sao Monte Carlo tới cực tiểu, vì sao TD cần dữ liệu của $\pi$, vì sao có phân kỳ.
4. Gộp trạng thái chưa được nêu là trường hợp riêng.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Đã làm? | Mức độ |
|---|---|---|
| 1. Công thức chung đúng cho cả điều khiển; nói thẳng "bán gradient" (L07-6-01) | Có | **Tốt.** Viết $w^\top x$ kèm nhãn "$x(S_t)$ hay $x(S_t,A_t)$" gọn hơn thêm một dòng hiển thị. Câu "giữ mục tiêu chứa $w$ như hằng khi lấy đạo hàm" đúng ý. Còn thiếu vế "Monte Carlo: mục tiêu không chứa $w$, gradient thật". |
| 2. Sơ đồ cùng hình học với L07-1-04 | Một phần | **Khá.** Đã thêm thẻ tính chất / thuật toán / cải tiến, khối tính chất ở hàng Điều khiển, và chú giải ô cờ ở góc trái dưới (đọc được). Chưa có nút bài toán (chỉ là nhãn chữ "Dự đoán $v_\pi$", "Điều khiển"). Nhãn "π cố định: như TD" bị chuyển lên cạnh nối, nên lẫn với các cạnh ghi giới hạn. Dải dưới chưa ghi trường hợp riêng. Khối "Hàm tuyến tính, sai số" bị cắt cụt. |
| 3. Đổi chỗ trang kết quả và trang bảng | Có | **Tốt.** Thứ tự mới là sơ đồ → bảng → kết quả → trả lời, nối tự nhiên. |
| 4. Trang kết quả: giả thiết, $\delta_t$, $\mu$, gộp trạng thái, hàng 4 bằng chữ, hình định tính | Một phần | Đã chuyển Robbins–Monro vào từng hàng (hết mâu thuẫn với "bước học hằng") và chú thích $\delta_t$. $\mu$ mới chỉ có gián tiếp qua "dữ liệu từ π". Chưa làm: gộp trạng thái, hàng 4 bằng chữ, hình định tính. |
| 5. Bảng bốn phương pháp: chệch ở hàng TD; giới hạn của Q-learning không lặp ô bảo đảm | Có | **Tốt.** Hàng TD có "mục tiêu chệch; chưa chọn hành động". Hàng Q-learning có "đủ bộ ba bất ổn". Mũi tên giới hạn → hàng kế chưa vẽ (tùy chọn). |
| 6. Trả lời câu hỏi trung tâm | Một phần | Đã thêm điều kiện của Sarsa. Câu "có thể lệch" còn cụt. Gạch 4 vẫn dễ đọc thành "định lý vô dụng với không gian lớn". |
| 7. Câu hỏi tự kiểm tra: thêm câu điều khiển | Có | Câu 4 kiểm đúng tính chất của L07-4-04. Câu 3 viết lại nhưng vẫn ở dạng cụm cụt, và dễ dẫn tới đáp án thiếu (xem L07-6-05). |
| L07-6-00: "bốn mục tiêu cập nhật" | Có | Tốt. |
| Ngoài mạch: L07-3-01 nêu giới hạn bằng một con số | Có | "Một lượt dài trung bình 8 bước." |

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
| Cài đặt | L07-2-11 ✓ | L07-4-08: chi phí $O(dm)$ vẫn ở đây ⚠ |
| Đánh giá | L07-2-12 … 2-14 ✓ | L07-4-09: chỉ có điểm dừng; chi phí và chệch–phương sai của Sarsa không nằm ở trang đánh giá ⚠ |
| Cải tiến, vòng rút gọn | TD(0): giới hạn có số ở 3-01 → ý tưởng 3-02, 3-03 → chỗ đổi 3-04 → chạy tay 3-05 → $\mathbf A w=\mathbf c$ ở 3-06, 3-07 → hội tụ 3-08, 3-09 → so sánh và cận 3-10 → tỉ số $\overline{\mathrm{VE}}$ ở 3-11 ✓ | Q-learning: giới hạn $\tfrac{743}{729}$ ở 5-01 → 5-02 → 5-03 → 5-04 → phản ví dụ 5-05, 5-06 → bộ ba 5-07, 5-08 ✓ |
| Câu hỏi / bài tập | 2-15, 2-16; 3-11, 3-12 ✓ | 4-10, 4-11; 5-09, 5-10 ✓ |
| Bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | — | L07-5-10, 5-11 chỉ dùng mảnh hai trạng thái, không gom cả dự đoán lẫn điều khiển ⚠ |

Các chỗ lệch trình tự lộ ra ngay trong mạch 6:
- **L07-6-01:** sơ đồ đã có thẻ tính chất → thuật toán → cải tiến, nhưng chưa có nút bài toán ở hai hàng.
- **L07-6-01 và L07-1-04 lệch nhau:** hàng Điều khiển ở L07-6-01 có khối tính chất "Đặc trưng cặp", còn sơ đồ ở trang Nội dung (L07-1-04) không có. Sinh viên so hai sơ đồ sẽ thấy hình khác nhau.
- **L07-6-01:** tiêu đề dùng "sơ đồ neo", một tên nội bộ chưa được giải thích. L07-1-04 gọi là "sơ đồ của bài".

Các chỗ ⚠ ở mạch 4 và 5 tôi ghi để tác giả xử lý ở các mạch đó, và chỉ trừ nhẹ trong "Mạch dẫn dắt".

---

## Nhận xét từng trang

**L07-6-00.**
- Năm cụm từ khóa đúng là kiến thức nắm được sau mạch, và "bốn mục tiêu cập nhật" đã hết nhập nhằng.
- Không có vấn đề.

**L07-6-01.**
- Công thức chung và câu "bán gradient" nay đúng và gọn.
- Chú giải ô cờ ở góc trái dưới dễ đọc.
- Khung đỏ "có thể phân kỳ" ở Q-learning rõ.
- Còn bốn chỗ cần sửa:
  - Tiêu đề "sơ đồ neo" chưa được giải thích.
  - Khối "Hàm tuyến tính, sai số" cụt. L07-1-04 ghi "sai số giá trị, cân theo lần ghé".
  - Nhãn "π cố định: như TD" đặt trên cạnh từ "Đặc trưng cặp" sang Sarsa. Mọi cạnh khác ghi một giới hạn mở khối sau ("chờ hết lượt", "chưa chọn hành động", "giá trị thăm dò"). Nhãn này lại là một bảo đảm, nên đọc thành "giới hạn của đặc trưng cặp".
  - Chú thích "[·]: sai số" trùng chữ với "cực tiểu sai số" ở hai trang sau.

**L07-6-02.**
- Đủ bốn hàng và bốn cột. Giới hạn của ba hàng đầu mở đúng hàng kế. Cặp chệch–phương sai nay kể được.
- Còn ba chỗ cần sửa:
  - "giá trị thăm dò" và "như TD" là cụm cụt.
  - Ký hiệu $b$ ở hàng Q-learning không có nghĩa trên trang.
  - Cột Dữ liệu chưa cho thấy cặp đối lập theo chính sách / khác chính sách giữa Sarsa và Q-learning.
- Theo cách đếm của tôi, trang có khoảng 85 âm tiết, có thể vượt trần 80. Cần kiểm bằng `deck_lint.py`. Các sửa ở đề xuất 4 không làm tăng số đếm.

**L07-6-03.**
- Tốt: hết mâu thuẫn Robbins–Monro, và $\delta_t$ đã có nhãn.
- Còn các chỗ cần sửa:
  - $\overline{\mathrm{VE}}$ không được gọi tên.
  - Hàng 2 ghi "theo chính sách", hàng 3 ghi "dữ liệu từ π": hai cách viết cho cùng một giả thiết.
  - "cột đặc trưng độc lập": cột của ma trận nào? Trên trang không có $\Phi$.
  - Hàng 4 không nêu tên thuật toán, và $s_1$, $s_2$, $w_0$ không có nghĩa.
  - Lỗi dàn trang: dòng thứ hai của ô hàng 4 bắt đầu bằng dấu phẩy (", bước học hằng").
  - Gộp trạng thái vẫn vắng mặt.
  - Không kết quả nào có lý do.
- Trang khoảng 79 âm tiết, ở sát trần.

**L07-6-04.**
- Đã thêm điều kiện của Sarsa. Câu trả lời định tính và không dùng số của ví dụ.
- Còn các chỗ cần sửa:
  - "đáy sai số" là khẩu ngữ cho "cực tiểu sai số giá trị".
  - "có thể lệch" cụt: lệch khỏi cực tiểu.
  - "Sarsa như TD": như TD về điều gì?
  - Gạch 4 vẫn dễ đọc thành "định lý vô dụng khi không gian lớn".
  - "đặc trưng quyết định sai số nhỏ nhất" bỏ mất ý "và lớp chính sách tham lam", mà trang tiêu đề (L07-6-00) có nhắc.
- Trang khoảng 79–80 âm tiết, nên mọi sửa phải giữ nguyên số đếm.
- Hai phần ba dưới của trang còn trống, đủ chỗ cho một hình.

**L07-6-05.**
- Bốn câu kiểm bốn phân biệt: khái quát hóa, bán gradient với gradient, bộ ba, lớp chính sách của đặc trưng.
- Câu 3 có hai vấn đề:
  - Viết dạng cụm cụt ("Robot: tham số chung, mục tiêu cực đại, dữ liệu cũ.").
  - Dễ dẫn tới đáp án thiếu. Sinh viên có thể ghép "mục tiêu cực đại" với bootstrap rồi trả lời "bỏ dữ liệu cũ". Thực ra mục tiêu cực đại cũng là khác chính sách: Q-learning trên dữ liệu ε-tham lam hiện tại vẫn không có bảo đảm (L07-5-04). Muốn có bảo đảm của TD thì cả dữ liệu lẫn mục tiêu phải theo cùng một chính sách cố định.
- Câu 4 thiếu chủ ngữ ("Tham lam bật lò…"), và "dạng khối" chưa từng được dùng làm tên (L07-4-02 viết "khối $a$ chứa $x(s)$").
- Câu 2 thiếu vế "khi nào".

**L07-6-06, L07-6-07.** Đúng chức năng. "Bài tiếp theo" chỉ là liên kết, đúng luật.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang, giữ trần âm tiết)

### 1. L07-6-04: viết lại câu trả lời, giữ khoảng 80 âm tiết, và thêm một hình định tính mang trực giác

Giữ nguyên hộp câu hỏi. Bốn lượt bấm:
1. "Hàm tuyến tính dùng chung tham số; cập nhật lan sang trạng thái chưa gặp."
2. "Theo chính sách: Monte Carlo tới cực tiểu, TD(0) tới điểm cố định lệch cực tiểu."
3. "Sarsa hội tụ khi chính sách cố định; Q-learning không có bảo đảm."
4. "Định lý cần $\mathcal S$ hữu hạn, thuật toán vẫn chạy; đặc trưng giới hạn kết quả."

Hình ở phần trống dưới danh sách, không có số (đúng TB32). Mọi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
- Một parabol có nhãn trục "sai số giá trị".
- Chấm ở đáy ghi "Monte Carlo", mũi tên đi vào ghi "lợi tức không chệch".
- Chấm trên sườn ghi "TD(0)", có đoạn đứng tới đáy ghi "mục tiêu chứa $w$".
- Một mũi tên đứt xoáy ra khỏi khung ghi "khác chính sách", đầu mũi tên ghi "có thể phân kỳ".

Hình này trả lời "vì sao" cho cả ba kết quả mà không tốn âm tiết.

### 2. L07-6-03: dành chỗ cho $\overline{\mathrm{VE}}$ và cho phản ví dụ

- **Chuyển hàng 1 sang dải dưới sơ đồ ở L07-6-01** (đề xuất 3). Phần âm tiết giải phóng được (khoảng 10) dùng cho các sửa dưới đây.
- **Dòng giả thiết chung:** "$\mathcal S$ hữu hạn; thưởng, đặc trưng bị chặn; đặc trưng độc lập tuyến tính."
- **Hàng Monte Carlo và hàng TD:** cùng ghi "dữ liệu từ π, Robbins–Monro". Hàng TD thêm "$\gamma<1$".
- **Hàng 4:** "TD(0) khác chính sách, hai trạng thái: phân kỳ | chỉ cập nhật chuyển đầu, hệ số đầu khác 0, bước học hằng | $\gamma>\tfrac12$". Viết bằng chữ bớt được hai ký hiệu nội dòng và hết lỗi dấu phẩy đầu dòng.
- **Dưới bảng:** "Ký hiệu: $\overline{\mathrm{VE}}$ là sai số giá trị, cân theo tần suất ghé của π."

### 3. L07-6-01: sơ đồ

- **Tiêu đề:** "Tổng kết: bốn thuật toán trên sơ đồ của bài".
- **Nút bài toán:** biến nhãn chữ đầu hàng thành nút như ở L07-1-04: hình nhỏ ô Mát với $\hat v$ ghi "đánh giá chính sách", và hai ô $\hat q$ chậm, $\hat q$ nhanh ghi "so sánh hành động". Đồng thời thêm khối "Đặc trưng cặp" vào L07-1-04 để hai sơ đồ cùng hình.
- **Khối tính chất hàng trên:** "Hàm tuyến tính, sai số giá trị".
- **Khối tính chất hàng dưới:** "Đặc trưng cặp: lớp tham lam".
- **Nhãn "π cố định: như TD":** bỏ khỏi cạnh nối, vì bảng L07-6-02 đã có ý này. Cách khác là đặt dưới ô cờ của Sarsa, ghi "π cố định: hội tụ". Các cạnh chỉ ghi giới hạn.
- **Dải dưới:** "đặc trưng chọn tay", kèm hai biểu tượng nhỏ "chỉ thị: bảng tra" và "gộp: một nhóm", chung một chú thích "trường hợp riêng". Cách này đáp ứng yêu cầu nêu quan hệ tổng quát–riêng.
- **Chú thích công thức:** "[·]: sai lệch so với mục tiêu".
- **Câu bán gradient:** thêm vế "Monte Carlo: lợi tức không chứa $w$, gradient thật." Trang đang khoảng 27 âm tiết nên còn chỗ.

### 4. L07-6-02: bảng bốn phương pháp, không tăng số đếm

- **Sarsa, cột Giới hạn:** "giá trị ε-tham lam".
- **Sarsa, cột Bảo đảm:** "π cố định: hội tụ như TD(0); π theo $w$: có thể dao động".
- **Q-learning, cột Dữ liệu:** "chuyển của hành vi khác đích" (bỏ ký hiệu $b$).
- **Monte Carlo, cột Bảo đảm:** "cực tiểu $\overline{\mathrm{VE}}$" (ngắn hơn "cực tiểu sai số").
- **Tùy chọn:** một mũi tên mảnh từ ô Giới hạn của mỗi hàng chỉ xuống tên thuật toán của hàng kế, lặp lại cạnh của sơ đồ.

### 5. L07-6-05: câu hỏi tự kiểm tra, giữ khoảng 78 âm tiết

- Mở đầu: "Câu hỏi: nêu kết quả đã dùng."
- Câu 2: "Vì sao hướng TD(0) bán gradient không là gradient sai số giá trị? Nó tới đâu, khi nào?"
- Câu 3: "Robot học $\hat q$ tuyến tính, mục tiêu cực đại, từ dữ liệu chính sách cũ. Đổi gì để có bảo đảm TD?"
  - Đáp án cần: dữ liệu và mục tiêu cùng theo một chính sách cố định, vì cả hai đều thuộc yếu tố khác chính sách.
- Câu 4: "Đặc trưng cặp chỉ chứa nhiệt độ, luôn dương: tham lam theo $\hat q$ có bật lò khi lạnh, tắt khi nóng không?"

### 6. Ngoài mạch 6 (để xử lý ở mạch tương ứng)

- **L07-4-09:** thêm một dòng chi phí và chệch–phương sai của Sarsa. Chuyển $O(dm)$ từ L07-4-08 sang đây.
- **L07-5-10, 5-11:** mở rộng thành bài tổng hợp có ít nhất một câu dự đoán (Monte Carlo với TD) và một câu điều khiển, giữ đúng hai trang.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L07-6-03 | Liên kết ví dụ–toán; Ý đồ | $\overline{\mathrm{VE}}$, $w_{\mathrm{MC}}$ chưa có nghĩa trên trang; "sai số" chỉ hai đại lượng (L07-6-01 và 6-02 … 6-04) | Đề xuất 2, 3 |
| L07-6-03 | Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh | Hàng phản ví dụ không nêu thuật toán; $s_1$, $s_2$, $w_0$ chỉ có tên | Đề xuất 2 |
| L07-6-03, 6-04 | Cân bằng trực giác–chứng minh | Không có lý do hay trực giác cho: Monte Carlo tới cực tiểu, TD cần dữ liệu của π, phân kỳ | Hình định tính ở đề xuất 1 |
| L07-6-01, 6-03 | Yêu cầu "trường hợp riêng" | Gộp trạng thái không được nêu là trường hợp riêng | Đề xuất 3 |
| L07-6-01 | Mạch dẫn dắt | Thiếu nút bài toán; nhãn bảo đảm đặt trên cạnh vốn dành cho giới hạn; tên "sơ đồ neo" chưa giải thích; lệch hình với L07-1-04 | Đề xuất 3 |
| L07-4-08/4-09, L07-5-10/5-11 | Mạch dẫn dắt | Lệch NT-RL-14 (đánh giá của Sarsa, bài tổng hợp) | Đề xuất 6 |
| L07-6-04 | Trả lời câu hỏi trung tâm | "có thể lệch", "Sarsa như TD" cụt; "đáy sai số" là khẩu ngữ; gạch 4 dễ hiểu sai | Đề xuất 1 |
| L07-6-02 | Bảng phương pháp; văn phong | "giá trị thăm dò", "như TD" cụt; $b$ chưa có nghĩa | Đề xuất 4 |
| L07-6-05 | Câu hỏi tự kiểm tra | Câu 3 cụt và dễ dẫn tới đáp án thiếu; câu 4 thiếu chủ ngữ | Đề xuất 5 |
| L07-6-03 | Mật độ | Phần chữ có $s_1\to s_2$, $w_0\ne0$, $\mathcal S$, $\pi$, $\gamma<1$; dấu phẩy đầu dòng | Đề xuất 2 |

---

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng và bảng phương pháp.** TB32 đòi bảng phương pháp có cột quy tắc cập nhật, nên L07-6-02 có ít nhất bốn mục tiêu dạng công thức cộng $Y_t$, $\pi$, $w$. Trang không thể vừa đủ cột đó vừa ≤ 4 ký hiệu nội dòng. Trần 4 ký hiệu có áp cho cột công thức của bảng tổng kết không? Tôi không trừ điểm L07-6-02 vì chỗ này. Ở L07-6-03 tôi chỉ trừ phần chữ ngoài cột công thức.
2. **Giới hạn của hàng Q-learning.** "đủ bộ ba bất ổn" không chỉ tới một cải tiến cụ thể, vì luật cấm nêu tên bài sau. Tôi không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích, lý do và cách chạy của cả bốn thuật toán, nhưng $\overline{\mathrm{VE}}$ và tần suất ghé, phản ví dụ, cách thăm dò của Sarsa phải lấy từ các mạch trước (L07-6-02, L07-6-03). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: định tính và đủ điều kiện cho cả bốn thuật toán, nhưng "có thể lệch", "Sarsa như TD" còn cụt và gạch 4 ở L07-6-04 dễ đọc sai với không gian lớn. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự trang nay hợp lý, nhưng sơ đồ L07-6-01 thiếu nút bài toán, đặt nhãn bảo đảm trên cạnh giới hạn, và cả bài còn lệch NT-RL-14 ở L07-4-09 và L07-5-10/11. |
| Bảng phương pháp và giới hạn | 9 | Mốc 9: đủ bốn hàng với mục tiêu, dữ liệu, bảo đảm, giới hạn, và ba giới hạn đầu mở đúng hàng kế; còn lại chỉ là tinh chỉnh chữ ("giá trị thăm dò", ký hiệu $b$). |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức chung và bốn mục tiêu có nghĩa đầy đủ, nhưng $\overline{\mathrm{VE}}$, $w_{\mathrm{MC}}$, $s_1$, $s_2$, $w_0$ ở L07-6-03 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: chỉ có lý do cho "bán gradient"; ba kết quả chính (Monte Carlo tới cực tiểu, điều kiện của TD, phân kỳ) chưa có trực giác hay dòng lý do nào. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng cho cả dự đoán lẫn điều khiển, nhưng câu 3 ở L07-6-05 viết cụt và dễ dẫn tới đáp án thiếu. |
