# Nhận xét của Codex: mạch 7 "Tổng kết", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 6 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach7-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
# Nhận xét sau chỉnh sửa — Bài 01, mạch 7 “Tổng kết”

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Em cần biết một bài toán Học tăng cường gồm những thành phần nào và khi nào việc tối đa hóa lợi tức kỳ vọng thực sự giúp đạt mục tiêu. Hai ván cờ có thể nhận cùng phần thưởng đầu nhưng kết thúc khác nhau, nên đánh giá hành động chỉ bằng phần thưởng trước mắt là chưa đủ. Phần này đi từ vòng tương tác đến cách đánh giá cả lượt, lựa chọn chính sách, điều kiện áp dụng và những vấn đề còn phải giải quyết.

### 2. Các khái niệm và cách sử dụng

Bài này chưa giới thiệu thuật toán. Em kể lại các cách mô tả, tính toán và lựa chọn đã học, dựa trên sơ đồ L01-7-01 và bảng kết quả L01-7-02.

#### Vòng tương tác và tín hiệu học — L01-7-01, L01-7-03

Tác tử nhận quan sát, chọn hành động theo chính sách. Môi trường phản hồi bằng phần thưởng và quan sát mới. Tác tử tiếp tục lựa chọn cho tới khi hết lượt.

Trong ví dụ cờ, X là tác tử. Bàn cờ, luật chơi và O thuộc môi trường vì X không điều khiển được chúng.

Phần thưởng đánh giá hành động đã chọn. Lời chỉ dẫn robot “nên sang phải” là nhãn vì nó chỉ ra hành động cần chọn.

Em phân biệt được trạng thái với quan sát nhờ ví dụ robot ở L01-2-06. Riêng lý do vì sao cùng một quan sát có thể ứng với nhiều trạng thái **không rút ra được từ trang chiếu L01-7-01**.

#### Phần thưởng, lợi tức và cách tính ngược — L01-7-01, L01-7-02

Phần thưởng là số nhận được sau một chuyển. Lợi tức là tổng các phần thưởng còn nhận được từ thời điểm đang xét đến hết lượt.

Để tính lợi tức của một ván đã kết thúc, em bắt đầu tại cuối ván, khi không còn phần thưởng nào. Em lùi từng chuyển, cộng phần thưởng ngay sau chuyển đó vào phần lợi tức đã biết. Cứ thế em tìm được lợi tức tại mọi thời điểm.

Cách này dùng được vì phần còn lại của tổng chính là lợi tức em đã tính ở thời điểm kế tiếp.

Hai ván cờ có thể cùng phần thưởng đầu nhưng một ván thắng, một ván thua. Chỉ lấy phần thưởng đầu sẽ bỏ mất hậu quả về sau.

#### Cận của lợi tức — L01-7-01, L01-7-02, L01-7-05

Nếu biết một lượt có tối đa bao nhiêu chuyển và mỗi phần thưởng có độ lớn tối đa bao nhiêu, em giới hạn được độ lớn của cả tổng.

Hình dãy phần thưởng giúp em hiểu phép nhân trong công thức cận. Nếu lượt có thể kéo dài vô hạn, cách bảo đảm này không còn dùng được. Khi đó phải xem lại cách định nghĩa lợi tức.

#### Chính sách — L01-7-01, L01-7-02

Chính sách cho biết tác tử chọn hành động như thế nào tại mỗi trạng thái.

Em nhớ từ L01-4-04 rằng chính sách ngẫu nhiên cho một phân phối xác suất trên các hành động hợp lệ. Chính sách tất định là trường hợp đặc biệt, tại mỗi trạng thái có đúng một hành động được chọn chắc chắn.

Chẳng hạn, \(\pi_w\) chọn chắc chắn nước thắng ở \(q\), nhưng chọn đều các nước ở \(p\). Vì vậy, thấy một chính sách chọn chắc chắn tại một thế cờ chưa đủ để kết luận nó tất định.

Quan hệ bao hàm giữa hai loại chính sách và yêu cầu xét **mọi trạng thái** chưa được nhắc lại rõ ràng, **không rút ra được từ trang chiếu L01-7-02** nếu chỉ đọc hàng “một hành động”.

#### Hàm giá trị — L01-7-01, L01-7-02

Em chọn một trạng thái, giữ nguyên chính sách và luật môi trường, xét những diễn biến có thể xảy ra rồi lấy trung bình lợi tức theo xác suất của chúng.

Kết quả cho biết trạng thái ấy tốt đến đâu khi dùng chính sách đang xét. Một ván thắng riêng lẻ chưa đủ để kết luận rằng trạng thái có giá trị cao.

Em hiểu cách lấy trung bình nhờ L01-4-06 và L01-4-07. Nhưng cách đi từ hai nhánh thắng, thua trên hình tới ô “giá trị dưới \(\pi\)” **không rút ra được từ trang chiếu L01-7-01**. Hai phần này đang đứng tách nhau.

#### Mô hình và lập kế hoạch — L01-7-01, L01-7-02

Mô hình dự báo môi trường sẽ phản hồi thế nào sau một hành động. Để lập kế hoạch, em xét trước từng lựa chọn, dự báo các phản hồi, tính kết quả trung bình rồi so sánh các lựa chọn.

Nếu mô hình bỏ sót một cách O có thể thắng, em có thể đánh giá quá cao một nước và chọn sai. Nếu không có mô hình, em học từ tương tác thực tế.

Bảng cho biết tỉ lệ thắng từ từng thế cờ là ví dụ về ước lượng giá trị. Nó không phải mô hình vì không dự báo phản hồi ở chuyển kế tiếp.

Sự khác biệt giữa **dùng mô hình cho sẵn** và **học mô hình từ kinh nghiệm rồi lập kế hoạch** phải nhớ từ L01-4-11 và L01-6-09, **không rút ra được từ trang chiếu L01-7-01**.

#### Giả thuyết phần thưởng và lựa chọn chính sách — L01-7-01 đến L01-7-03

Em so sánh lợi tức kỳ vọng từ đầu lượt của các chính sách. Nếu cách cho thưởng khiến thứ tự các chính sách trùng với thứ tự mong muốn, em chọn chính sách có lợi tức kỳ vọng lớn nhất.

Nếu chỉ muốn thắng nhiều nhất mà lại phạt thua, em có thể chọn nước an toàn hơn nhưng ít thắng hơn.

Em phân biệt được hai trường hợp trên hình.

- **Đặt sai:** Có thể đổi phần thưởng để biểu diễn đúng mục tiêu.
- **Gặp khó:** Đổi phần thưởng vẫn chưa đủ.

Tuy nhiên, giới hạn “không thưởng nào đủ” áp dụng trong phạm vi biểu diễn nào, và khi nào có thể khắc phục bằng cách bổ sung thông tin vào trạng thái, **không rút ra được từ trang chiếu L01-7-01**. Em phải nhớ ví dụ phụ thuộc lịch sử ở L01-6-06.

### 3. Các công thức chính

#### L01-7-01 — Vòng tương tác và dãy phần thưởng

- \(S_t\) là trạng thái môi trường tại thời điểm đang xét.
- \(A_t\) là hành động tác tử chọn.
- \(O_{t+1}\) là quan sát mới sau hành động.
- \(R_{t+1}\) là phần thưởng nhận cùng phản hồi đó.

Các chỉ số giúp em biết hành động nào xảy ra trước và phản hồi nào đến sau.

Với dãy \(R_1,R_2,\ldots,R_T\), em hiểu \(T\) là số chuyển thực tế tới khi kết thúc, \(L\) là số chuyển tối đa và \(T\le L\). Ngoặc dưới cả dãy biểu diễn lợi tức \(G_0\).

Nhãn \(R_{\max}\) cho biết độ lớn tối đa của mỗi phần thưởng. Đây là thông tin mà bản trước còn thiếu.

#### L01-7-02 — Hệ thức truy hồi

\[
G_t=R_{t+1}+G_{t+1},\qquad G_T=0.
\]

- \(G_t\) là tổng phần thưởng từ thời điểm đang xét về sau.
- \(R_{t+1}\) là phần thưởng nhận ngay sau hành động hiện tại.
- \(G_{t+1}\) là tổng phần thưởng còn lại.
- \(G_T=0\) vì hết lượt thì không còn phần thưởng tương lai.

Em dùng kết quả ở thời điểm sau để tính kết quả ở thời điểm trước. Hai ngoặc chú thích đã giúp em hiểu vì sao chỉ cần một phép cộng.

#### L01-7-02 — Cận lợi tức

\[
|G_t|\le L R_{\max}.
\]

Vế trái là độ lớn của lợi tức. Vế phải lấy số chuyển tối đa nhân với độ lớn tối đa của từng phần thưởng.

Em dùng cận này để biết lợi tức không thể lớn tùy ý về độ lớn, kể cả khi có phần thưởng âm.

#### L01-7-02 — Chính sách tất định

\[
\pi(a\mid s)\in\{0,1\}.
\]

\(s\) là trạng thái, \(a\) là hành động và \(\pi(a\mid s)\) là xác suất chọn hành động ấy tại trạng thái đó.

Một hành động nhận xác suất 1, các hành động khác nhận xác suất 0. Em dùng điều kiện này để nhận diện chính sách tất định.

Việc các xác suất phải cộng thành 1 và điều kiện phải đúng tại mọi trạng thái chưa kết thúc **không rút ra được từ trang chiếu L01-7-02** nếu không nhớ định nghĩa ở L01-4-02.

#### L01-7-02 — Hàm giá trị

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) giới hạn việc xem xét vào những diễn biến đang ở trạng thái \(s\).
- \(G_t\) là lợi tức từ đó tới cuối lượt.
- \(\mathbb E_\pi\) lấy trung bình theo xác suất của các diễn biến khi dùng chính sách \(\pi\), với luật môi trường cố định.
- \(v_\pi(s)\) là kết quả dùng để đánh giá trạng thái dưới chính sách ấy.

Em nhớ từ L01-4-06 rằng xác suất của các diễn biến phụ thuộc cả cách X chọn lẫn cách O đáp. Trên sơ đồ L01-7-01, việc lấy trung bình theo hai nguồn ngẫu nhiên ấy **không rút ra được từ trang chiếu**.

#### L01-7-02 — Mục tiêu tối ưu

\[
\max_\pi\mathbb E_\pi[G_0].
\]

Em tính lợi tức kỳ vọng từ đầu lượt cho từng chính sách, rồi tìm mức kỳ vọng lớn nhất. Em chọn chính sách đạt mức đó nếu phần thưởng đã biểu diễn đúng mục tiêu.

Phép lấy lớn nhất cho biết mức đạt được. Chính sách được chọn là chính sách đạt mức lớn nhất ấy.

#### L01-7-03 — Giá trị khi O đổi cách chơi

\(v_{\pi_w}(p)\) cho biết giá trị của thế cờ \(p\) khi X giữ chính sách \(\pi_w\).

Nếu O ưu tiên thắng ngay, X chỉ còn thắng khi chọn nước chặn. Giá trị giảm vì trước đây O có thể bỏ qua cơ hội thắng.

Mốc so sánh là O chọn đều, và lý do nước chặn tạo ra hai đường đe dọa, **không rút ra được từ trang chiếu L01-7-03**. Em phải nhớ L01-1-06 và L01-4-09.

---

## Đánh giá chung sau chỉnh sửa

**Bản này đã xử lý tốt phần lớn những vấn đề quan trọng của vòng nhận xét trước.** Tiến bộ rõ nhất nằm ở L01-7-01, L01-7-02 và L01-7-03.

Ba thay đổi có giá trị nhất đối với sinh viên là:

1. Câu kết luận đã trả lời đủ bốn thành phần của bài toán và nêu việc tối đa hóa lợi tức kỳ vọng.
2. Cận lợi tức đã có đủ hai giả thiết, kèm hình giải thích ý nghĩa của \(R_{\max}\).
3. Câu hỏi tự kiểm tra đã chuyển sang suy luận định tính và có lời giải giải thích nguyên nhân.

Điểm còn yếu lớn nhất là **bước chuyển từ lợi tức của một lượt sang kỳ vọng trên nhiều diễn biến**. Đây cũng là chỗ đáng đầu tư chỉnh sửa nhất vì nó nối trực tiếp mạch 3, mạch 4 và mạch 6.

Tôi chấm theo sáu ảnh hiện tại, đối chiếu với `mach.md`, `cac-mach-khac.md` và nhận xét trước. Trang web không truy cập được trong phiên này. Thứ tự hiện chữ và công thức được xác định theo `mach.md`, còn hiệu ứng chuyển động thực tế của hình chưa kiểm chứng được.

Bài có 66 trang trước Tổng kết và 6 trang Tổng kết, vừa đủ **72 trang**. Toàn bộ đề xuất dưới đây đều sửa trên các trang hiện có.

## Đối chiếu với nhận xét lần trước

### L01-7-00 — Trang tiêu đề mạch

**Đã thực hiện tốt, nên giữ nguyên.**

Bốn cụm từ khóa bao quát đúng những kiến thức cần mang ra khỏi bài. Cụm cuối về điều kiện biểu diễn mục tiêu đặc biệt hữu ích vì giúp sinh viên biết rằng bài còn có nội dung vượt ra ngoài việc ghi nhớ định nghĩa.

Không cần thêm dòng dẫn hay câu hỏi vào trang này.

### L01-7-01 — Các thành phần mô tả bài toán

#### Những đề xuất đã được thực hiện tốt

- **Câu kết luận đã đủ bốn thành phần.** Tác tử, môi trường, hành động và phần thưởng khớp với cách phân tích ứng dụng ở L01-5-01.
- **Đã nêu việc tối đa hóa lợi tức kỳ vọng.** Sinh viên biết cần làm gì với đại lượng đã học.
- **Đã sửa thời điểm quan sát.** Theo `mach.md`, \(O_t\) được thay bằng \(O_{t+1}\) khi xuất hiện \(R_{t+1}\). Ảnh cuối thể hiện đúng hai phản hồi cùng thời điểm.
- **Đã thay H1 bằng việc cần làm.** Dòng “lượt có thể vô hạn → định lại lợi tức” giúp sinh viên hiểu trực tiếp vấn đề phát sinh.
- **Đã thêm hai hướng có mô hình và phi mô hình**, cùng hậu quả “bỏ sót nhánh: có thể chọn sai”.
- **Đã bổ sung \(R_{\max}\)** trên chính một ô phần thưởng, rất phù hợp với trực giác của phép xác lập cận.
- Hai thẻ “đặt sai” và “gặp khó” đã được chuyển thành hai nhánh có nội dung phân biệt.

Có thể coi các đề xuất 1, 3, 4 và phần lớn đề xuất 2, 5, 7 trong nhận xét trước đã được thực hiện.

#### Những đề xuất mới thực hiện một phần hoặc chưa thực hiện

- Chưa nối cây thắng, thua với ô giá trị bằng phép lấy trung bình theo xác suất.
- Chưa thể hiện quan hệ bao hàm giữa chính sách tất định và ngẫu nhiên.
- Nhánh “gặp khó” vẫn thiếu phạm vi của kết luận “không thưởng nào đủ”.
- Các thành phần của hình đã nhiều hơn, nhưng thứ tự đọc bằng mắt chưa thuận lợi tương ứng.

#### 1. Ưu tiên nối hai phép tổng hợp trên cùng một hình

*L01-7-01 — Ý đồ của mạch; Mạch dẫn dắt; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.*

Đây là đề xuất quan trọng nhất của lần trước vẫn chưa được thực hiện.

Hiện tại, em nhìn thấy ba thành phần riêng biệt:

- Ô “giá trị dưới \(\pi\)” ở phía trên trái.
- Cây hai nhánh thắng, thua ở phía dưới phải.
- Dãy phần thưởng có ngoặc \(G_0\) ở phía dưới trái.

Em hiểu từng thành phần, nhưng phải tự nối chúng bằng kiến thức đã học.

**Đề nghị chỉnh hình như sau.**

- Giữ bàn cờ làm gốc chung, ghi \(p\) bên cạnh.
- Từ bàn cờ, vẽ hai diễn biến minh họa với ô phần thưởng đầu cùng màu, cùng kích thước.
- Nhánh thắng kết thúc bằng nhãn xanh “\(G_0\) cao”, nhánh thua bằng “\(G_0\) thấp”, theo cách cho thưởng chỉ tính thắng.
- Mỗi nhánh có ngoặc gom các phần thưởng trong lượt, ghi “cộng theo thời gian”.
- Đặt một ngoặc chung bên phải các kết quả, ghi “trung bình theo xác suất”, nối về ô giá trị dưới \(\pi\).
- Dùng nét đứt hoặc dấu ba chấm để cho biết đây là các diễn biến minh họa, tránh ngụ ý rằng chỉ có hai diễn biến và chúng đồng xác suất.

Điều sinh viên cần nhìn ra là hai thao tác khác nhau.

**Trong một lượt:** cộng phần thưởng để được lợi tức.
**Giữa các diễn biến:** lấy trung bình lợi tức để được giá trị.

Có thể tận dụng lượt bấm thứ hai hiện tại để hiện quan hệ này, không cần thêm phép tính tay.

#### 2. Làm rõ phạm vi của “không thưởng nào đủ”

*L01-7-01 — Trả lời câu hỏi trung tâm; Bảng phương pháp và giới hạn; Cân bằng trực giác–chứng minh.*

Hai nhánh mới tốt hơn bản trước đáng kể. Tuy nhiên, câu “không thưởng nào đủ” đứng riêng dễ khiến sinh viên hiểu rằng một mục tiêu đã gặp khó thì hoàn toàn không thể được biểu diễn bằng phần thưởng.

L01-6-06 đã chỉ ra trường hợp phụ thuộc lịch sử có thể khắc phục bằng cách bổ sung thông tin vào trạng thái.

**Đề nghị sửa phần hình** bằng cách đặt một nhãn chung phía trên hai nhánh, “giữ nguyên trạng thái”, rồi tách thành:

- Đặt sai → đổi thưởng là đủ.
- Gặp khó → đổi thưởng chưa đủ.

Cách này giữ được sự phân biệt quan trọng và tránh khẳng định quá rộng. Có thể dùng viền liền cho nhánh thứ nhất, viền đứt cho nhánh thứ hai.

#### 3. Sắp xếp lại đường đọc của sơ đồ

*L01-7-01 — Mạch dẫn dắt.*

Các số ①–④ hỗ trợ tìm hình, nhưng trên ảnh cuối, mắt phải đi từ trên trái xuống dưới phải, sang dưới trái, rồi quay lên phía trên của cụm dưới trái.

Ngoài ra, theo thứ tự mô tả trong `mach.md`, nội dung mô hình xuất hiện khá sớm, trước khi hình hoàn chỉnh phần thưởng và giá trị. Nếu đây cũng là thứ tự hiệu ứng thực tế, sinh viên gặp lại lập kế hoạch trước khi có đủ đại lượng cần đánh giá.

Đề nghị giữ năm lượt bấm, tổ chức lại các lớp hình theo trật tự:

1. Vòng tương tác, hành động, quan sát và phần thưởng.
2. Hai diễn biến, lợi tức và phép lấy trung bình dẫn tới giá trị.
3. Chính sách, mô hình, lựa chọn theo mục tiêu và hai dạng thất bại.
4. Cận lợi tức và giới hạn của lượt hữu hạn.
5. Câu kết luận.

Khi một cụm được nhấn mạnh, các cụm đã đọc có thể giảm độ nổi bật. Không cần thu nhỏ chữ.

#### 4. Giữ câu kết luận, rút phần chữ lặp

*L01-7-01 — Mạch dẫn dắt.*

Câu kết hiện tại đã đủ nội dung. Nên dùng đầy đủ động từ “tối đa hóa” và tận dụng hình để giảm chữ ở phần liệt kê.

Một bản chữ có thể dùng:

> 1. Tác tử chọn hành động. Môi trường trả quan sát và phần thưởng.
> 2. Cùng thưởng đầu, lợi tức có thể khác.
> 3. Lợi tức kỳ vọng phải xếp chính sách đúng mục tiêu.
> 4. Chặn độ dài và độ lớn thưởng để chặn lợi tức.
>
> **Kết luận:** Khi ấy, chọn chính sách tối đa hóa lợi tức kỳ vọng.

Bốn thành phần đã hiện ngay trong dòng đầu. Ở lượt bấm cuối, có thể cùng lúc tô lại bốn thành phần ấy trên hình để câu kết vẫn trả lời trọn vẹn câu hỏi trung tâm.

Phần chữ hiện tại đã khoảng 60 âm tiết trước khi tính các nhãn hình dài. Vì vậy, nên thay thế và tổ chức lại chữ hiện có khi chỉnh hình.

### L01-7-02 — Bảng kết quả

#### Những đề xuất đã được thực hiện tốt

- Hàng cận lợi tức đã có đủ điều kiện về độ dài lượt và độ lớn phần thưởng.
- Hàng “tính ngược” đã nêu được cách sử dụng hệ thức truy hồi.
- Hai ngoặc dưới \(R_{t+1}\) và \(G_{t+1}\) đã có chú thích “ngay sau” và “còn lại”.
- “Lập kế hoạch đúng” đã phân biệt tốt hơn giữa việc sử dụng mô hình và khả năng tính đúng theo môi trường thực.
- Hậu quả của mô hình sai đã được chuyển sang sơ đồ L01-7-01.
- Sáu kết quả vẫn xuất hiện theo sáu lượt bấm. Hai công thức hiển thị xuất hiện cùng hàng cần chúng.

Đây là trang có tiến bộ rõ nhất về **Cân bằng trực giác–chứng minh**.

#### Những điểm còn cần sửa

##### 5. Khôi phục điều kiện tại mỗi trạng thái của chính sách tất định

*L01-7-02 — Bảng phương pháp và giới hạn; Liên kết ví dụ–toán.*

Hàng hiện tại ghi “một hành động”. So với bản trước có cụm “một hành động mỗi trạng thái”, đây là một bước lùi nhỏ về độ chính xác.

Một sinh viên có thể suy luận nhầm rằng \(\pi_w\) tất định vì ở \(q\) nó luôn chọn đúng một hành động. Ví dụ L01-4-04 được xây dựng chính để bác bỏ suy luận ấy.

**Đề nghị sửa hàng thành:**

- Cột kết quả ghi “tất định”.
- Cột giả thiết ghi “mỗi trạng thái chọn một hành động”.
- Cột công thức giữ \(\pi(a\mid s)\in\{0,1\}\).

Trong ô chính sách của L01-7-01, dùng lại hai đường bao lồng nhau từ L01-4-04. Đường ngoài ghi “ngẫu nhiên”, đường trong ghi “tất định”.

Chỉ cần hai đường bao đã có thể khôi phục một mục tiêu học tập quan trọng của Bài 01.

##### 6. Đưa chú thích trực tiếp vào công thức truy hồi

*L01-7-02 — Cân bằng trực giác–chứng minh; Mạch dẫn dắt.*

Hai ngoặc hiện tại rất hữu ích, nhưng sinh viên phải nhìn từ \((a)\), \((b)\) xuống dòng chú giải rồi quay lên công thức.

Có thể rút ngắn đường đọc bằng chính cách trình bày đã đề xuất lần trước:

\[
G_t=
\underbrace{R_{t+1}}_{\text{ngay sau}}
+
\underbrace{G_{t+1}}_{\text{còn lại}},
\qquad
\underbrace{G_T=0}_{\text{hết lượt}}.
\]

Đặt kết quả cuối lượt nổi bật trước, sau đó hiện phần tính ngược. Như vậy sinh viên vừa thấy cách tách tổng, vừa thấy điểm bắt đầu của phép tính.

Việc bỏ dòng chú thích riêng cũng giải phóng khoảng trống cho phần dưới trang.

##### 7. Làm rõ ý nghĩa của hàng lập kế hoạch và hàng xếp chính sách

*L01-7-02 — Bảng phương pháp và giới hạn.*

“Trung bình theo mô hình” đã nhắc đúng thao tác nhưng chưa nói rõ đại lượng được lấy trung bình. Có thể thay bằng **“kỳ vọng lợi tức theo mô hình”** nếu bố cục cho phép.

Hàng cuối ghi “thưởng đúng mục tiêu”. Đây là cách viết gọn hợp lý khi đọc cùng L01-7-01. Nên dùng cùng màu nhấn cho cụm “xếp chính sách đúng mục tiêu” ở trang trước và hàng cuối ở trang này.

Vạch cam hiện tại chưa có liên hệ thị giác rõ ràng với câu kết trang trước. Có thể dùng nó cho mục đích ấy hoặc bỏ đi.

##### 8. Kiểm tra lại mật độ

*L01-7-02 — Mạch dẫn dắt.*

Theo cách đếm sơ bộ từ `mach.md`, trang có khoảng 61–63 âm tiết ngoài công thức hiển thị, tùy cách xử lý hai ký tự chú thích. Trang cũng có hai công thức hiển thị và ba biểu thức toán nội dòng.

Tôi chưa có `deck_lint.py` để xác nhận số đếm chính thức, nên không kết luận trang vi phạm trần.

Cách sửa 5–6 ở trên có thể thực hiện đồng thời bằng cách rút tên hàng, đưa chú thích vào ngoặc công thức và bỏ dòng giải mã \((a)\), \((b)\).

**Nên giữ nguyên bảng ba cột.** Giới hạn và bài toán con đã có nơi trình bày phù hợp tại L01-7-01. Không cần thêm cột thứ tư.

### L01-7-03 — Câu hỏi tự kiểm tra

**Đã thực hiện tốt gần như toàn bộ đề xuất lần trước.**

- Câu 1 đã chuyển từ yêu cầu đưa ra kết quả số sang so sánh định tính.
- Câu 2 giữ được tình huống robot, kiểm tra đúng phân biệt giữa phần thưởng và nhãn.
- Câu 3 đã xác định mức phạt, loại bỏ sự mơ hồ của phiên bản trước.
- Ba lời giải hiện riêng ở ba lượt bấm, cho phép sinh viên suy nghĩ trước khi đọc đáp án.

Tôi đã kiểm tra lại các nhánh cờ theo đúng giả thiết ở những mạch trước. **Cả ba đáp án hiện tại đều đúng.**

#### 9. Câu 1 nên nói rõ mốc so sánh

*L01-7-03 — Câu hỏi tự kiểm tra; Liên kết ví dụ–toán.*

Câu “tăng hay giảm?” cần một mốc so sánh. Sinh viên theo sát từ L01-4-09 sẽ nhớ O ban đầu chọn đều, nhưng một sinh viên đang tự ôn riêng phần Tổng kết phải tự khôi phục giả thiết đó.

Lời giải “chỉ nước chặn thắng” đã tốt hơn bản trước, song vẫn thiếu nguyên nhân vì sao các nước khác mất cơ hội thắng.

Đề nghị viết:

> O đang chọn đều, nay ưu tiên thắng ngay. \(v_{\pi_w}(p)\) tăng hay giảm?
>
> **Lời giải:** Giảm. Không chặn, O thắng ngay.

Nếu dùng hình, có thể đặt một bàn \(p\) nhỏ bên cạnh câu hỏi. Tô đường đe dọa của O bằng nét đứt và khoanh ô chặn khi hiện lời giải. Không cần ghi xác suất hay tính lại cây.

#### 10. Câu 2 đã đạt mục đích

*L01-7-03 — Câu hỏi tự kiểm tra.*

“Nên sang phải” là một tình huống dễ hình dung. Lời giải “nhãn: chỉ hành động” đủ ngắn và đúng trọng tâm.

Có thể giữ nguyên.

#### 11. Câu 3 nên chuyển từ mức phạt sang tên mục tiêu

*L01-7-03 — Câu hỏi tự kiểm tra; Cân bằng trực giác–chứng minh.*

Việc ghi rõ \(-1\) đã giải quyết được vấn đề toán học của bản trước. Tuy nhiên, TB32 yêu cầu Tổng kết định tính, và L01-6-04 đã cung cấp sẵn cách gọi tương đương là “thắng trừ thua”.

Đề nghị thay bằng:

> Ở \(p'\), muốn thắng nhiều nhất. Dùng thắng trừ thua có phù hợp?
>
> **Lời giải:** Đặt sai. Nước chặn ít thắng hơn.

Lời giải này đồng thời kiểm tra được hai kiến thức: thứ tự các nước đi và phân biệt đặt sai với gặp khó.

Điểm đáng nhấn mạnh là cùng một cách cho thưởng có thể phù hợp với mục tiêu này nhưng không phù hợp với mục tiêu khác.

#### Bản chữ đề nghị cho cả trang

> **Câu hỏi:** Nêu lý do.
>
> 1. O đang chọn đều, nay ưu tiên thắng ngay. \(v_{\pi_w}(p)\) tăng hay giảm?
> 2. Robot nghe “nên sang phải”. Thưởng hay nhãn?
> 3. Ở \(p'\), muốn thắng nhiều nhất. Dùng thắng trừ thua có hợp?
>
> **Lời giải:**
> (1) Giảm. Không chặn, O thắng ngay.
> (2) Nhãn. Chỉ hành động.
> (3) Đặt sai. Nước chặn ít thắng hơn.

Bản này giữ ba lượt hiện đáp án, nằm trong khoảng 60 âm tiết theo cách đếm sơ bộ và không cần đưa số của ví dụ trở lại trang.

### L01-7-04 — Bài tập về nhà

**Phần chính đã làm tốt từ vòng trước và được giữ nguyên.**

Bảng phân biệt rõ bài thuộc tệp bài tập với bài thuộc ghi chú bài giảng. Sinh viên có thể lần từ nội dung đã học tới đúng bài nhận dạng tín hiệu, dãy có ghế, tham lam, Atari, cải tiến X và thế cờ \(p''\).

**Đề xuất nhỏ của lần trước vẫn chưa được thực hiện.**

*L01-7-04 — Mạch dẫn dắt.*

Hai liên kết dưới bảng đang theo thứ tự “Ghi chú bài giảng · Bài tập”, trong khi hai cột tài liệu có thứ tự ngược lại.

Nên đặt từng liên kết ngay dưới cột tương ứng. Những ô không có bài riêng trong tệp có thể dùng dấu gạch ngang để phân biệt với ô bị bỏ sót.

Đây là chỉnh sửa về khả năng tra cứu, mức ưu tiên thấp.

### L01-7-05 — Tài liệu tham khảo

#### Đã thực hiện tốt

Dòng cuối đã chuyển thành “Lượt có thể vô hạn: cần định nghĩa lại lợi tức”.

Cách diễn đạt này chính xác hơn bản trước vì phân biệt được lượt có thể kéo dài vô hạn với những lượt luôn kết thúc nhưng không có một cận chung cho độ dài.

Dòng cuối cũng khớp với L01-7-01 và dẫn về đúng vấn đề ở L01-6-09.

#### Chưa thực hiện

*L01-7-05 — Mạch dẫn dắt, mức độ nhỏ.*

Hai đề xuất về nguồn tài liệu vẫn còn nguyên:

- Abel và cộng sự (2021) chưa có tên công trình [*On the Expressivity of Markov Reward*](https://proceedings.neurips.cc/paper/2021/hash/4079016d940210b4ae9ae7d41c4a2065-Abstract.html).
- Clark và Amodei (2016), nguồn của ví dụ CoastRunners ở L01-6-05, chưa xuất hiện trong danh sách. Công trình tương ứng là [*Faulty Reward Functions in the Wild*](https://openai.com/index/faulty-reward-functions/).

Với giới hạn mật độ hiện hành, có thể gắn liên kết trực tiếp vào tên tác giả, bổ sung Clark và Amodei vào dòng các ứng dụng và giữ bốn mục danh sách.

Không cần thêm trang tài liệu tham khảo.

## Nhìn lại từ góc độ sinh viên lần đầu học

### Mạch kiến thức đã tự kể lại được đến đâu?

**Từ tương tác đến lợi tức — tốt.** L01-7-01 đã làm rõ ai chọn, ai phản hồi và vì sao một phần thưởng trước mắt chưa đủ. L01-7-02 tiếp nối bằng cách tính ngược có chú thích.

**Từ lợi tức đến giá trị — còn một bước nhảy.** Sinh viên hiểu tổng trong một ván nhưng vẫn phải nhớ mạch 4 để biết vì sao cần lấy trung bình trên nhiều diễn biến. Đây là khoảng trống trực quan lớn nhất.

**Từ giá trị đến lựa chọn chính sách — tốt.** Câu kết luận và hàng cuối bảng đã liên kết được mục tiêu với phép lấy lớn nhất. Câu hỏi thay đổi cách chơi của O kiểm tra được việc giá trị phụ thuộc luật môi trường.

**Từ mục tiêu đến cách thiết kế phần thưởng — khá tốt.** Hai nhánh thất bại và câu hỏi ở \(p'\) đã cho phép sinh viên nhận diện một trường hợp đặt sai. Phạm vi của trường hợp gặp khó vẫn cần chỉnh.

### Từ khái niệm đến bài toán con

L01-6-09 đã trình bày đầy đủ bảy hệ quả. Mạch Tổng kết không cần tái hiện toàn bộ sơ đồ đó. Điều quan trọng là sinh viên nhìn vào những khái niệm vừa tổng kết và nhớ được vấn đề tiếp theo cần giải quyết.

Các liên hệ đã hiện rõ ở L01-7-01 và L01-7-05 gồm:

- Lượt có thể vô hạn → xác định lại lợi tức.
- Có mô hình → lập kế hoạch.
- Không có mô hình → học từ tương tác.
- Mô hình bỏ sót diễn biến → có thể chọn sai.

Ba liên hệ có thể gợi lại tốt hơn bằng chính các thành phần đang có trên hình:

- **Phần thưởng trễ — L01-7-01:** thêm mũi tên nét đứt từ kết quả cuối về hành động trước, gợi lại bài toán gán công.
- **Giá trị — L01-7-01:** tại ngoặc gom các diễn biến, gợi lại việc phải ước lượng khi không thể liệt kê hết.
- **Mô hình — L01-7-01:** dùng một mũi tên nét đứt từ kinh nghiệm tới ô mô hình, gợi lại khả năng học mô hình rồi lập kế hoạch.

Nếu không đủ diện tích, ưu tiên liên hệ thứ hai. Đây là chỗ nối trực tiếp giữa công thức kỳ vọng và nhu cầu học từ kinh nghiệm.

### Đánh giá trình tự

Trình tự sáu trang hiện tại phù hợp với vai trò Tổng kết của một bài khái niệm:

**Từ khóa → sơ đồ trả lời vấn đề trung tâm → bảng kết quả → tự kiểm tra → bài tập về nhà → tài liệu tham khảo.**

Không có trang thừa hay sự đảo thứ tự lớn giữa các trang. Điểm trừ của **Mạch dẫn dắt** nằm chủ yếu trong L01-7-01, nơi thứ tự đọc các cụm hình và bước chuyển sang kỳ vọng còn chưa liền mạch.

Không có cơ sở để trừ điểm vì thiếu thuật toán, trang cài đặt, cập nhật tính tay hay nội dung cải tiến thuật toán.

## Thứ tự ưu tiên chỉnh sửa tiếp theo

1. **L01-7-01:** Nối hai diễn biến với giá trị bằng ngoặc lấy trung bình theo xác suất. Đây là sửa đổi có tác động lớn nhất đến khả năng tự kể lại bài.
2. **L01-7-02:** Khôi phục điều kiện tại mỗi trạng thái của chính sách tất định và đưa trực tiếp chú thích vào công thức truy hồi.
3. **L01-7-01:** Bổ sung phạm vi “giữ nguyên trạng thái” cho hai dạng thất bại, sắp xếp lại đường đọc của hình.
4. **L01-7-03:** Nêu mốc so sánh của câu 1, dùng “thắng trừ thua” và “đặt sai” ở câu 3.
5. **L01-7-04, L01-7-05:** Căn lại liên kết và hoàn thiện nguồn tài liệu.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong lần chấm này chỉ sửa được bằng cách thay đổi luật cố định của học phần.

Bảng ba cột, tổng kết định tính, trang tiêu đề chỉ có từ khóa và việc không đưa tên bài sau lên mặt trang đều được giữ theo quyết định hiện hành.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L01-7-00 và L01-7-01 đã cho thấy mục đích và lý do cần lợi tức, nhưng cách đi từ các diễn biến tới kỳ vọng vẫn phải nhớ từ mạch trước. |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9. L01-7-01 đã trả lời đủ bốn thành phần, nêu mục tiêu tối đa hóa lợi tức kỳ vọng và điều kiện xếp chính sách đúng mục tiêu. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Sáu trang có trình tự hợp lý, nhưng L01-7-01 còn thiếu liên kết trực quan từ lợi tức tới giá trị và thứ tự đọc hình chưa thật liền mạch. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9. L01-7-02 đã đủ sáu kết quả và sửa đúng giả thiết của cận, còn điều kiện của chính sách tất định bị rút gọn quá mức. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. L01-7-01 đã giải thích được các đại lượng trong cận lợi tức, nhưng phép lấy trung bình trên các diễn biến và mốc so sánh ở L01-7-03 chưa tự giải thích đầy đủ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L01-7-01 và L01-7-02 đã bổ sung trực giác tốt cho truy hồi và cận lợi tức, còn công thức giá trị thiếu hình thể hiện cách lấy kỳ vọng. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9. L01-7-03 có cả phân biệt khái niệm và vận dụng sang điều kiện mới, ba đáp án đều đúng theo kiến thức đã học, chỉ còn tinh chỉnh cách diễn đạt. |
