# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 6 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach7-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/7

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 6 trang của phần này, đúng thứ tự trình chiếu (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa: Bài 01, mạch 7 "Tổng kết"

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Các mạch trước đã dựng từng mảnh: ai chọn, ai phản hồi; phần thưởng từng bước và lợi tức cả lượt; chính sách, giá trị, mô hình; rồi giả thuyết phần thưởng. Phần này gom các mảnh để trả lời câu hỏi ở L01-1-07: bài toán Học tăng cường được mô tả bằng tác tử, môi trường, hành động, quan sát và phần thưởng. Phần này cũng nêu khi nào việc "chọn chính sách tối đa hóa lợi tức kỳ vọng" là đúng: phần thưởng phải xếp các chính sách đúng mục tiêu, độ dài lượt và độ lớn thưởng phải bị chặn. Mạch đi từ sơ đồ vòng tương tác có kết luận (L01-7-01), qua bảng kết quả kèm giả thiết (L01-7-02) và câu hỏi tự kiểm tra (L01-7-03), tới bài tập và tài liệu (L01-7-04, L01-7-05).

### 2. Các khái niệm (bài không có thuật toán)

**Vòng tương tác** (L01-7-01, cụm ①). Tác tử chọn hành động $A_t$. Môi trường giữ trạng thái $S_t$ và trả về quan sát $O_{t+1}$ cùng phần thưởng $R_{t+1}$. Phần thưởng "đánh giá hành động" đã chọn. Nhãn thì chỉ ra hành động cần chọn, nên câu 2 ở L01-7-03 là phi ví dụ của phần thưởng. Kể lại được.

**Lợi tức và cách tính ngược** (L01-7-01 cụm ②, L01-7-02 hàng 1). Lợi tức là phần thưởng cộng theo thời gian tới hết lượt. Em tính ngược: cuối lượt lợi tức bằng 0, mỗi lần lùi một chuyển thì cộng phần thưởng ngay sau vào phần còn lại. Lý do cần lợi tức hiện ngay trên hình: hai nhánh từ $p$ có ô thưởng đầu cùng màu, cùng cỡ, nhưng một nhánh ra $G_0=1$, nhánh kia ra $G_0=0$. Lợi tức khác phần thưởng ở chỗ phần thưởng chấm một chuyển, còn lợi tức tính cả lượt. Kể lại được.

**Giá trị** (L01-7-01 cụm ②, L01-7-02 hàng 4). Ngoặc đứng màu lục lam gom các lợi tức của những diễn biến từ $p$. Dấu "…" cho biết còn nhiều diễn biến khác. Ngoặc ghi "trung bình theo xác suất" và nối lên ô "giá trị dưới π". Giả thiết "chính sách, luật cố định" cho em biết khi O đổi cách chơi (câu 1 ở L01-7-03) thì giá trị đổi. Giá trị khác lợi tức ở chỗ lợi tức thuộc một ván, còn giá trị là trung bình trên nhiều ván. Chỗ yếu sót lại từ vòng trước đã được nối. Chỉ còn phải đoán nhẹ: hình không nói xác suất đến từ cả cách X chọn lẫn cách O đáp, phải ghép với hàng "chính sách, luật cố định" ở L01-7-02 mới thấy.

**Chính sách** (L01-7-01 cụm ③, L01-7-02 hàng 3). Chính sách chọn hành động. Hai vòng lồng nhau cho thấy tập chính sách tất định nằm trong tập chính sách ngẫu nhiên. Hàng bảng ghi "mỗi trạng thái một hành động", nên em không còn nhầm rằng $\pi_w$ là tất định chỉ vì nó chọn chắc chắn ở $q$. Kể lại được.

**Mô hình và lập kế hoạch** (L01-7-01, L01-7-02 hàng 5). Mô hình dự báo bước tới. Có mô hình thì lập kế hoạch, và có mũi tên từ ô mô hình lên ô chính sách. Mô hình bỏ sót nhánh thì có thể chọn sai. Không có mô hình thì học từ tương tác. Bảng ghi "lập kế hoạch đúng" cần "mô hình đúng". Kể lại được. "Kỳ vọng theo mô hình" chưa nói kỳ vọng của đại lượng nào, nhưng em đoán được là lợi tức.

**Cận lợi tức** (L01-7-01 cụm ④, L01-7-02 hàng 2). Mỗi ô thưởng có độ lớn tối đa $R_{\max}$, số chuyển $T\le L$, nên tổng bị chặn. Nếu lượt có thể vô hạn thì không còn $L$, khi đó phải định nghĩa lại lợi tức. Kể lại được.

**Giả thuyết phần thưởng, đặt sai và gặp khó** (L01-7-01 mục 3 và kết luận, L01-7-02 hàng 6, L01-7-03 câu 3). Em so sánh lợi tức kỳ vọng từ đầu lượt của các chính sách và chọn chính sách lớn nhất, với điều kiện phần thưởng xếp chính sách đúng mục tiêu. Trong phạm vi "giữ nguyên trạng thái", có hai dạng thất bại. Đặt sai thì đổi thưởng là đủ. Gặp khó thì đổi thưởng chưa đủ. Kể lại được. Chỗ phải đoán nhẹ: số ③ xuất hiện hai lần (ô chính sách ở trên, cụm "giữ nguyên trạng thái" ở dưới). Cụm dưới không ghi đây là hai cách thưởng *xếp sai* chính sách, nên em phải tự ghép với mục 3 ở cột chữ.

### 3. Các công thức chính

- **(1)** $G_t=R_{t+1}+G_{t+1},\ G_T=0$ (L01-7-02). $G_t$ là tổng thưởng từ $t$ tới hết lượt. (a) $R_{t+1}$ là thưởng ngay sau, (b) $G_{t+1}$ là phần còn lại, đã tính ở bước sau. $G_T=0$ vì hết lượt không còn thưởng; ý này phải đọc từ giả thiết "lượt kết thúc" và dãy dừng ở $R_T$ trên L01-7-01, vì công thức không chú thích. Kết quả được dùng để tính lùi bằng một phép cộng mỗi bước.
- **Cận** $|G_t|\le L\,R_{\max}$. $L$ là số chuyển tối đa, $R_{\max}$ là độ lớn tối đa của mỗi thưởng; cả hai có nhãn trên hình ④. Cận cho biết lợi tức không lớn tùy ý, kể cả khi có thưởng âm.
- **Tất định** $\pi(a\mid s)\in\{0,1\}$. Đây là xác suất chọn $a$ ở $s$. Mỗi trạng thái có một hành động mang xác suất 1. Kết quả dùng để nhận diện chính sách tất định như một phân phối đặc biệt.
- **(2)** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$. $S_t=s$ là xuất phát từ trạng thái đang xét. $G_t$ là lợi tức một diễn biến. $\mathbb E_\pi$ là "trung bình theo xác suất" trên hình, với chính sách và luật cố định. $v_\pi(s)$ là ô "giá trị dưới π". Kết quả dùng để đánh giá trạng thái dưới một chính sách. Hình dùng $G_0$ từ $p$, công thức dùng $G_t$ từ $s$; em ghép được với $t=0$, $s=p$.
- **Mục tiêu** $\max_\pi\mathbb E_\pi[G_0]$. Đây là lợi tức kỳ vọng từ đầu lượt, lấy lớn nhất theo chính sách. Câu kết luận nói rõ: chọn chính sách đạt mức lớn nhất ấy.
- **$v_{\pi_w}(p)$** ở câu 1 (L01-7-03). Đây là giá trị của $p$ khi X theo $\pi_w$. Ý nghĩa của $\pi_w$ (ở $p$ chọn đều bốn ô) phải nhớ từ L01-4-01 và L01-4-04, vì trang chiếu không nhắc lại. Với một trang tự kiểm tra, việc này chấp nhận được.

Không có chỗ nào mà mặt trang hoàn toàn không đủ để kể lại. Các chỗ "phải đoán nhẹ" đã ghi ở trên đều là tinh chỉnh.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | L01-7-01: nối các diễn biến với ô giá trị bằng ngoặc "trung bình theo xác suất" | **Đã làm, tốt** | Có cây từ $p$, ô thưởng đầu cùng màu, cùng cỡ, nhánh nét đứt có "…", ngoặc "cộng theo thời gian", ngoặc lục lam nối lên ô giá trị. Đây là thay đổi có tác động lớn nhất: bước nhảy từ lợi tức sang giá trị đã biến mất. |
| 2 | Phạm vi của "không thưởng nào đủ" | **Đã làm, tốt** | Nhãn chung "giữ nguyên trạng thái", đặt sai viền liền, gặp khó viền đứt, đúng như đề xuất. |
| 3 | Đường đọc và thứ tự lớp hình | **Đã làm phần lớn** | Thứ tự hiện theo `mach.md` nay là vòng tương tác → diễn biến và giá trị → chính sách, mô hình, thất bại → cận, đúng đề xuất. Còn số ③ dùng hai lần và cụm thất bại tách xa ô chính sách. |
| 4 | Câu kết luận đủ động từ, rút chữ | **Đã làm** | Cột chữ trùng bản đề nghị. Không kiểm chứng được việc tô lại bốn thành phần ở lượt bấm cuối. |
| 5 | Chính sách tất định: "mỗi trạng thái", hai vòng lồng nhau | **Đã làm, tốt** | Cả hàng bảng và hình đều đạt. |
| 6 | Đưa chú thích vào ngoặc dưới của (1), chú thích $G_T=0$ | **Chưa làm** | Vẫn còn (a), (b) và dòng giải mã riêng. |
| 7 | "Kỳ vọng lợi tức theo mô hình"; nối màu hàng cuối với L01-7-01 | **Một phần** | Đã đổi thành "kỳ vọng theo mô hình" nhưng chưa có "lợi tức". Vạch cam ở hàng cuối vẫn chưa có đối ứng ở L01-7-01. |
| 8 | Mật độ L01-7-02 | **Chưa giảm** | Theo đếm sơ bộ vẫn khoảng 60–63 âm tiết (chưa có `deck_lint.py` để xác nhận). |
| 9 | Câu 1: nêu mốc "O đang chọn đều" | **Đã làm** | Lời giải "giảm: không chặn, O thắng" đúng: $v_{\pi_w}(p)$ giảm từ $\tfrac23$ xuống $\tfrac14$, vì chỉ X 9 còn thắng. |
| 10 | Câu 2 giữ nguyên | Giữ | Đạt. |
| 11 | Câu 3: dùng "thắng trừ thua", lời giải "đặt sai" | **Đã làm** | Đúng theo L01-6-04: $(1,0,-1)$ chọn ô 4 với $P_w=\tfrac13$ thay vì ô 6 với $P_w=\tfrac12$. |
| — | L01-7-04: thứ tự liên kết khớp cột; dấu gạch ở ô trống | **Một phần** | Liên kết nay theo thứ tự "Bài tập · Ghi chú bài giảng", khớp hai cột. Ô trống vẫn để trống. |
| — | L01-7-05: thêm Clark và Amodei (2016); tên công trình của Abel và cộng sự (2021) | **Một phần** | Đã thêm Clark và Amodei. Abel và cộng sự vẫn chưa có tên công trình. |
| — | Gợi lại bài toán con trên hình: "cây lớn phải ước lượng" ở ngoặc giá trị, học mô hình, phần thưởng trễ | **Chưa làm** | Đây là phần còn thiếu chính của tiêu chí "Bảng phương pháp và giới hạn". |

**Tóm lại:** các đề xuất ưu tiên 1, 3 và 4 của lần trước đã được thực hiện tốt, ưu tiên 2 mới làm một nửa (phần chính sách tất định xong, chú thích công thức chưa). Phần còn lại chủ yếu là tinh chỉnh, cộng với một giới hạn còn thiếu ở hàng giá trị.

---

## Những điểm còn cần sửa

### L01-7-01: Các thành phần mô tả bài toán

**A. Thêm giới hạn của phép lấy trung bình** (Bảng phương pháp và giới hạn; Cân bằng trực giác–chứng minh). Mặt trang đã nêu giới hạn cho các hàng cận ("lượt có thể vô hạn → định lại lợi tức"), lập kế hoạch ("bỏ sót nhánh") và xếp chính sách ("đặt sai / gặp khó"). Riêng hàng giá trị chưa có giới hạn nào. Đề nghị thêm dưới nhãn "trung bình theo xác suất" một dòng phụ **"cây lớn: ước lượng"** (4 âm tiết, không tính vào số đếm). Dòng này gợi lại kết luận của L01-4-07 ("cây lớn phải ước lượng"). Nó cũng nối với nhánh "không → học từ tương tác" ở ô mô hình: sinh viên thấy vì sao cần học từ kinh nghiệm thay vì liệt kê.

**B. Cho cụm thất bại biết nó là thất bại của cái gì** (Mạch dẫn dắt). Số ③ đang dùng hai lần. Đề nghị đổi nhãn "giữ nguyên trạng thái" thành **"xếp sai, giữ trạng thái"** (5 âm tiết, không tính). Khi đó hai thẻ đặt sai và gặp khó đọc ngay là hai cách lợi tức kỳ vọng xếp chính sách sai mục tiêu, khớp mục 3 của cột chữ.

**C. Nối ô hình với ký hiệu của L01-7-02** (Liên kết ví dụ–toán, tinh chỉnh). Đổi "giá trị dưới π" thành **"giá trị $v_\pi$"**. Số ký hiệu không đổi vì thay $\pi$ bằng $v_\pi$. Cách ghi này cũng giống các sơ đồ neo ở L01-4-05 và L01-4-11. Sinh viên sẽ thấy ngay ô này chính là vế trái của (2).

**D. Bỏ số của ví dụ khỏi cây** (Trả lời câu hỏi trung tâm, theo TB32). Các ô "0", "1" và nhãn "$G_0=1$", "$G_0=0$" là số của ván X 4, O 1, X 6 và X 1, O 9. Đề nghị: để hai ô thưởng đầu trống, cùng màu, có một đường bao nét đứt chung ghi "cùng thưởng", giống đường bao ở L01-3-04. Hai nhãn cuối nhánh đổi thành **"$G_0$ cao"** và **"$G_0$ thấp"**. Ý "cùng thưởng đầu, lợi tức khác" vẫn giữ nguyên mà trang trở về định tính.

**E. Mật độ.** Theo đếm sơ bộ, cột chữ khoảng 55 âm tiết, nhãn "bỏ sót nhánh: có thể chọn sai" thêm 7, tổng khoảng 62, sát hoặc vượt trần 60 của trang "Tổng kết: …". Đề nghị rút nhãn đó thành **"bỏ sót: có thể sai"** (5 âm tiết, không tính).

**F. (Tùy chọn) Đổi mục 2 của cột chữ.** Hình đã mang ý "cùng thưởng đầu". Cột chữ hiện chưa có chữ "giá trị" nào. Có thể đổi mục 2 thành **"Cộng thưởng thành lợi tức, trung bình thành giá trị."** (+3 âm tiết). Sửa E bù được phần tăng này. Cột chữ khi đó nêu đúng hai thao tác mà hình vẽ.

### L01-7-02: Bảng kết quả

**G. Một gói sửa không làm tăng số âm tiết** (Cân bằng trực giác–chứng minh; Bảng phương pháp và giới hạn).
- Đưa chú thích vào ngoặc dưới: $G_t=\underbrace{R_{t+1}}_{\text{ngay sau}}+\underbrace{G_{t+1}}_{\text{còn lại}},\quad \underbrace{G_T=0}_{\text{hết lượt}}$. Bỏ dòng "(a) ngay sau · (b) còn lại", tiết kiệm khoảng 6 âm tiết vì chữ trong công thức hiển thị không tính. Mắt sinh viên không còn phải đi lên đi xuống, và điểm bắt đầu của phép tính ngược được chú thích.
- Dùng phần tiết kiệm đó để đổi tên cột thành **"Giả thiết không được bỏ"**, đúng như quyết định đã chốt (+3). Tên cột này nói với sinh viên rằng bỏ giả thiết thì kết quả hỏng. Ví dụ: lượt chưa kết thúc thì không tính ngược được.
- Đổi "kỳ vọng theo mô hình" thành **"kỳ vọng lợi tức theo mô hình"** (+2).

**H. Vạch cam ở hàng "xếp chính sách"** (tinh chỉnh). Hoặc tô mục 3 của L01-7-01 cùng màu cam để nối hai trang, hoặc bỏ vạch.

### L01-7-03: Câu hỏi tự kiểm tra

Đạt. Ba câu kiểm ba thứ khác nhau: giả thiết "luật cố định" của giá trị, phân biệt thưởng với nhãn, và đặt sai. Câu 1 và câu 3 là vận dụng sang điều kiện mới. Trang đã khoảng 57 âm tiết, nên không đề nghị thêm câu. Nếu còn chỗ, có thể thêm "(X theo $\pi_w$: chọn đều ở $p$)" vào câu 1 để người tự ôn không phải lật lại mạch 4. Đây chỉ là tùy chọn.

### L01-7-04: Bài tập về nhà

- Ô trống ở cột "Tệp bài tập" nên ghi "—" để phân biệt với ô bị bỏ sót.
- Bài "thế cờ $p''$" là bài tổng hợp ở cuối mạch 6 (L01-6-12) nhưng đang nằm ở hàng 4. Nên chuyển sang hàng 6 hoặc tách thành dòng "Tổng hợp".
- Xem câu hỏi về cột ở mục **Câu hỏi cho tác giả**.

### L01-7-05: Tài liệu tham khảo

- Thêm tên công trình cho Abel và cộng sự (2021), *On the Expressivity of Markov Reward*, và cho Skalse và cộng sự (2022), giống cách đã ghi cho Bowling.
- Dòng cam "Lượt có thể vô hạn: cần định nghĩa lại lợi tức." lặp lại ④ của L01-7-01. Có thể giữ làm câu chuyển sang bài sau, vì luật cho phép nêu giới hạn cụ thể của công cụ vừa học. Nên đặt nó thành câu cuối của L01-7-01 hoặc ghi nhãn "Lưu ý:" để không lẫn với danh mục tài liệu.

---

## Thứ tự ưu tiên

1. **L01-7-01 (A, B):** thêm "cây lớn: ước lượng" dưới ngoặc trung bình; đổi nhãn cụm thất bại thành "xếp sai, giữ trạng thái".
2. **L01-7-02 (G):** chú thích (1) bằng ngoặc dưới; đổi tên cột thành "Giả thiết không được bỏ"; ghi "kỳ vọng lợi tức theo mô hình".
3. **L01-7-01 (C, D, E):** ghi "$v_\pi$" trong ô giá trị; bỏ số của ví dụ khỏi cây; rút nhãn mô hình.
4. **L01-7-04, L01-7-05:** dấu gạch, chuyển dòng $p''$, tên công trình.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong lần chấm này chỉ sửa được bằng cách trái luật cố định.

Có một câu hỏi về dữ kiện, không tính vào điểm. Ở L01-7-04, các trang "Bài tập: …" của mạch 2, 3 và 5 (nhận dạng tín hiệu, dãy có ghế, Atari) nằm ở cột "Ghi chú bài giảng", còn cột "Tệp bài tập" của ba hàng đó trống. Theo NT-RL-14, trang "Bài tập: …" nêu đề một bài của tệp bài tập. Tệp bài tập thật sự chưa có ba bài này, hay bảng đang xếp nhầm cột?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L01-7-00 và L01-7-01, sinh viên kể lại được mạch gom những gì và vì sao cần lợi tức kỳ vọng; chỗ yếu từ lợi tức sang giá trị đã được vẽ, chỉ còn số ③ dùng hai lần. |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: L01-7-01 nêu đủ các thành phần, câu kết luận định tính kèm hai điều kiện (xếp đúng mục tiêu, lượt và thưởng bị chặn); số của ví dụ trên cây là tinh chỉnh nên bỏ. |
| Mạch dẫn dắt | 9 | Mốc 9: thứ tự lớp hình đã theo vòng tương tác → giá trị → chính sách, mô hình → cận, sáu trang không thừa; còn tinh chỉnh ở chú thích (1) và số ③ trùng. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: bảng đủ sáu hàng và giả thiết đúng, nhưng hàng giá trị chưa có giới hạn ("cây lớn: ước lượng") mở sang bài toán con, tên cột chưa là "Giả thiết không được bỏ". |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi ký hiệu của L01-7-02 ($L$, $R_{\max}$, $T$, $S_t$, $\mathbb E_\pi$, $G_t$) đều có nghĩa trên hình L01-7-01; ghi $v_\pi$ trong ô giá trị chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: tính ngược, cận, tất định ⊂ ngẫu nhiên, giá trị, lập kế hoạch và xếp chính sách đều có trực giác trên hình và lý do trên bảng hoặc câu hỏi. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: L01-7-03 có câu phân biệt (thưởng hay nhãn) và hai câu vận dụng sang điều kiện mới, mỗi câu kiểm một giả thiết; ba đáp án đúng. |
