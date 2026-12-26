# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a05aea1` cộng thay đổi chưa commit; 47 trang (L01-1-07, L01-2-01, L01-2-07, L01-2-11, L01-2-12, L01-6-12, L01-6-13, L01-2-08, L01-2-10, L01-3-01, L01-3-03, L01-2-13, L01-3-04, L01-3-08, L01-3-09, L01-3-10, L01-4-01, L01-4-04, L01-4-15, L01-4-05, L01-4-08, L01-4-14, L01-7-03, L01-4-09, L01-4-13, L01-5-01, L01-5-02, L01-5-03, L01-6-01, L01-6-06, L01-6-04, L01-6-10, L01-6-07, L01-6-09, L01-6-11, L01-7-01, L01-1-06, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-2-05, L01-2-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 01, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét storyboard Bài 01 – Giới thiệu Học tăng cường

## 1. Kể lại như sinh viên

Phần này chỉ dựa trên mục **Mặt trang** và đặc tả hình dự kiến trong `storyboard-cac-mach.md`, kể cả các lớp hình hiện dần.

### 1.1. Ý đồ của bài

Em phải chọn một hành động khi chưa biết kết quả cuối cùng, trong khi hành động hiện tại còn làm thay đổi những lựa chọn về sau. Bài bắt đầu từ một thế cờ Tic-tac-toe để giải thích ai ra quyết định, người đó nhận được thông tin gì, rồi tìm cách đo hậu quả và đánh giá quy tắc ra quyết định. Cuối cùng, bài đặt vấn đề liệu con số dùng để học có thực sự biểu diễn mục tiêu mong muốn hay không và từ đó giới thiệu những bài toán của học phần.

### 1.2. Em hiểu từng khái niệm như thế nào?

#### Mạch 1 – Bài toán quyết định tuần tự

Ở thế cờ \(p\), X có thể đánh vào ô 1, 4, 6 hoặc 9. O đang đe dọa thắng bằng đường 7–8–9. Nếu X đánh ô 9, X vừa chặn được O vừa tạo ra hai đường có thể thắng tại ô 1 và ô 6. O chỉ chặn được một ô, nên X có thể thắng ở lượt tiếp theo.

Như vậy, một nước chưa đem lại chiến thắng ngay vẫn có thể quyết định kết quả về sau. Em cần một cách mô tả những bài toán có tính chất này (`L01-1-06`–`L01-1-07`).

#### Mạch 2 – Tác tử, môi trường và tín hiệu học

- **Tác tử** nhận quan sát và chọn hành động. Trong ván cờ, tác tử là người chơi X. O không thuộc tác tử của bài toán đang xét vì X không điều khiển được nước đi của O (`L01-2-01`–`L01-2-03`).
- **Môi trường** gồm phần nằm ngoài tác tử, trả phản hồi theo luật. Bàn cờ, luật chơi và O thuộc môi trường. Sổ ghi của X không phải môi trường vì nó thuộc phần X sử dụng để quyết định (`L01-2-04`–`L01-2-07`).
- **Trạng thái và quan sát** có thể khác nhau. Trạng thái là cấu hình mà luật môi trường sử dụng, quan sát là phần tác tử nhận được. Robot đứng ở ba vị trí khác nhau đều có thể thấy “sạch”, nên riêng thông tin “sạch” chưa xác định được vị trí (`L01-2-06`).
- **Tín hiệu học** cho biết người học nhận được thông tin gì về đầu ra hoặc hành động của mình. Phần thưởng đánh giá nước vừa đánh. Câu “ô 9 đúng” là nhãn vì nó chỉ ra đáp án. Những ván của kiện tướng cũng không phải phần thưởng cho những nước do X tự chọn (`L01-2-08`–`L01-2-10`).

Em hiểu vì sao hai nước cùng nhận điểm 0 vẫn chưa thể được coi là tốt như nhau. Nếu không ai chỉ nước đúng, em phải tìm thêm thông tin về những nước chưa thử.

Tuy nhiên, ký hiệu \(\sigma\) xuất hiện ở `L01-2-07` mà chưa nói cụ thể nó quy định cách O chọn nước ra sao. Ý nghĩa đầy đủ của ký hiệu này **không rút ra được từ trang chiếu** tại `L01-2-07`.

#### Mạch 3 – Phần thưởng và lợi tức

- **Phần thưởng** là một số thực môi trường trả cho mỗi chuyển, do bài toán quy định. X thắng thì nhận 1, các trường hợp khác nhận 0. Chi phí di chuyển của robot cũng có thể là phần thưởng âm. Một điểm không gắn với chuyển nào không thỏa định nghĩa (`L01-3-01`–`L01-3-03`).
- **Lợi tức** là tổng tất cả phần thưởng còn nhận được sau thời điểm đang xét. Trong ván X 4, O 1, X 6, lợi tức ban đầu bằng 1 dù phần thưởng đầu tiên bằng 0. Chỉ lấy phần thưởng đầu tiên sẽ bỏ sót phần thưởng thắng ván. Cộng các phần thưởng đã nhận trước thời điểm đang xét cũng không cho lợi tức cần tìm (`L01-3-04`–`L01-3-06`).

Em còn hiểu rằng cùng đánh ô 4, X có thể thắng hoặc không thắng tùy O. Lợi tức của một ván đã chơi chưa đủ để quyết định nên chọn nước nào trước khi chơi.

#### Mạch 4 – Chính sách, hàm giá trị và mô hình

- **Chính sách** quy định xác suất chọn từng hành động hợp lệ ở mọi trạng thái chưa kết thúc. Ở \(q\), chọn đều ô 6 và ô 9 là một trường hợp hợp lệ. Chọn ô 5 đã có quân hoặc gán xác suất 0,6 cho mỗi ô đều sai, lần lượt vì chọn hành động không hợp lệ và tổng xác suất vượt 1 (`L01-4-01`–`L01-4-03`).
- **Chính sách tất định** chọn chắc chắn một hành động ở mỗi trạng thái. Em có thể viết nó bằng một phân phối có một ô bằng 1 và những ô còn lại bằng 0. Hai chính sách cùng chọn chắc chắn ô 6 tại \(q\) vẫn có thể khác loại, vì tại \(p\), một chính sách chọn đều bốn ô còn chính sách kia chắc chắn chọn ô 9 (`L01-4-04`).
- **Hàm giá trị** cho biết lợi tức kỳ vọng khi xuất phát từ một trạng thái và tiếp tục theo một chính sách. Cùng \(q\), chọn đều cho giá trị \(1/2\), còn chọn nước thắng ngay cho giá trị 1. Nói riêng “giá trị của \(q\) là \(1/2\)” thiếu chính sách. Phần thưởng của một chuyển cũng chưa phải giá trị của trạng thái (`L01-4-05`–`L01-4-08`).
- **Mô hình** dự báo trạng thái và phần thưởng tiếp theo khi biết trạng thái hiện tại và hành động. Luật chơi cùng cách O trả lời là một mô hình. Thống kê robot sang phải thành công 9 trong 10 lần cũng cho một dự báo học từ dữ liệu. Chính sách và hàm giá trị không thay được mô hình vì chúng không dự báo phản hồi một bước (`L01-4-09`–`L01-4-12`).

Em hiểu sự khác nhau giữa chọn hành động, đánh giá hậu quả và dự báo phản hồi. Em cũng thấy có thể sử dụng mô hình để xét trước các diễn biến hoặc học mà không sử dụng mô hình (`L01-4-13`).

Có ba chi tiết em chưa tự kể lại được đầy đủ.

- Cách \(\pi_w\) chọn khi có nhiều nước thắng ngay và cách \(\pi_d\) xử lý nhiều nước cùng mức ưu tiên **không rút ra được từ trang chiếu** ở `L01-4-01`.
- Quy tắc cụ thể của \(\pi_r\) và nguyên nhân robot có các giá trị từ 0,7 đến 1 **không rút ra được từ trang chiếu** ở `L01-3-07`, `L01-4-08`.
- Cách robot thực hiện một chính sách được định nghĩa trên trạng thái khi nó chỉ nhìn thấy một phần trạng thái **không rút ra được từ trang chiếu** ở `L01-2-06`, `L01-4-02`, `L01-4-08`.

#### Mạch 5 – Ứng dụng

Trong InstructGPT, mô hình ngôn ngữ là tác tử, câu trả lời là hành động, câu lệnh và bộ chấm thuộc môi trường, điểm chấm là phần thưởng. Bộ chấm này khác mô hình dùng để lập kế hoạch ở mạch trước.

Em thấy cùng một khung mô tả được nhiều hệ thống, nhưng nguồn phần thưởng có thể là kết quả ván chơi, thay đổi điểm số, hành vi người dùng hoặc sở thích con người.

Nếu mọi mức tăng điểm dương đều được đổi thành 1, tác tử không còn phân biệt được tăng 10 điểm với tăng 200 điểm. Vậy việc chọn con số để học có thể làm mất thông tin về điều thực sự muốn đạt (`L01-5-01`–`L01-5-03`).

#### Mạch 6 – Giả thuyết phần thưởng và các phần của học phần

Em hiểu giả thuyết phần thưởng cho rằng mục tiêu có thể được biểu diễn bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng. Muốn kiểm tra một cách đặt thưởng, em xem nó có xếp các chính sách theo đúng thứ tự mong muốn hay không.

Ở \(p'\), nếu chỉ quan tâm đến xác suất thắng thì ô 6 tốt nhất. Nếu thua bị phạt, ô 4 trở thành lựa chọn tốt nhất. Hai cách đặt thưởng có thể diễn đạt hai mục tiêu khác nhau (`L01-6-01`–`L01-6-04`).

Em phân biệt được hai dạng thất bại ở mức ban đầu.

- **Đặt sai phần thưởng.** Muốn thắng nhưng lại thưởng việc ăn quân. Người chơi có thể ăn được nhiều quân mà vẫn thua.
- **Giới hạn biểu diễn.** Với trạng thái và cách đặt thưởng đang xét, có mục tiêu cần thông tin bổ sung hoặc ràng buộc riêng. Chẳng hạn muốn luôn đi cùng hướng thì phải nhớ hướng đã đi (`L01-6-05`–`L01-6-06`).

Tuy nhiên, vì sao “phạt nào cũng đổi được”, vì sao “trộn đảo thứ tự”, và trộn những đối tượng nào **không rút ra được từ trang chiếu** ở `L01-6-06`, `L01-6-10`.

Từ hình bảy hệ quả, em kể lại được các hướng sau (`L01-6-07`–`L01-6-09`).

1. Khi lượt không còn giới hạn độ dài, phải xem lại cách định nghĩa lợi tức.
2. Khi biết luật, có thể tính trước mà chưa cần thử.
3. Khi chỉ nhận thưởng cho hành động đã chọn và thưởng có thể đến trễ, phải tìm cách gán công và thăm dò.
4. Khi có quá nhiều trạng thái, phải đánh giá được cả trạng thái chưa gặp.
5. Có thể điều chỉnh trực tiếp chính sách.
6. Có thể học luật từ dữ liệu rồi dùng luật đó để tính trước.
7. Có thể phải xét nhiều tác tử hoặc học phần thưởng từ sở thích.

Em nhận ra bài toán chọn lặp lại một bước thuộc hướng thứ ba. Mỗi lượt chỉ chọn một lần nên không cần tìm hành động nào trước đó có công, nhưng vẫn cần thử các lựa chọn.

Tuy nhiên, mẫu quảng cáo có thực sự luôn cho cùng một phần thưởng hay chỉ có xác suất được nhấp không đổi **không rút ra được từ trang chiếu** ở `L01-6-08`. Em cũng chưa giải thích được đầy đủ vì sao H5 và H7 xuất phát từ các giả thiết trước đó nếu chỉ đọc các nhãn ở `L01-6-07`.

#### Mạch 7 – Tổng kết

Một bài toán Học tăng cường có tác tử nhận quan sát, chọn hành động theo chính sách và nhận phản hồi từ môi trường. Phần thưởng của các chuyển được cộng thành lợi tức, còn giá trị giúp đánh giá lợi tức kỳ vọng dưới một chính sách.

Khi phần thưởng biểu diễn đúng mục tiêu, ta tìm cách làm lớn nhất lợi tức kỳ vọng. Mô hình giúp lập kế hoạch nếu có. Bài này mới xét các lượt hữu hạn (`L01-7-01`–`L01-7-02`).

### 1.3. Các cách làm em có thể kể lại bằng lời

Bài không giới thiệu thuật toán học. Em nhận ra bốn cách sử dụng các khái niệm vừa học để giải quyết những câu hỏi cụ thể.

#### Tính lợi tức ngược – `L01-3-05`–`L01-3-07`

**Ý tưởng.** Kết quả còn lại từ một thời điểm gồm phần thưởng sắp nhận và tất cả những gì còn lại sau đó.

- Đến cuối ván thì không còn phần thưởng nào.
- Lùi về nước cuối, cộng phần thưởng của nước đó vào kết quả vừa biết.
- Tiếp tục lùi về đầu ván, mỗi lần chỉ cần cộng thêm một phần thưởng.

Cách này đúng vì mỗi lần lùi chỉ bổ sung phần thưởng đứng ngay trước đoạn đã cộng. Em có thể tính lợi tức tại mọi thời điểm mà không phải cộng lại cả dãy.

#### Tính giá trị bằng liệt kê – `L01-4-05`–`L01-4-07`

**Ý tưởng.** Trước khi biết ván nào xảy ra, đánh giá một thế cờ bằng cách xét các diễn biến có thể xảy ra cùng khả năng xảy ra của chúng.

- Chọn một chính sách và giữ nguyên cách chơi đó.
- Liệt kê những nước có thể đánh và kết quả tương ứng.
- Xác định lợi tức của từng diễn biến.
- Nhân mỗi lợi tức với xác suất diễn biến rồi cộng lại.

Ở \(q\), chọn đều có thể bỏ lỡ nước thắng, còn quy tắc ưu tiên thắng ngay thì không. Cách tính trước đánh giá cả những ván có thể xảy ra, trong khi tính lợi tức ngược chỉ xử lý một ván đã ghi.

#### Lập kế hoạch bằng mô hình – `L01-4-09`–`L01-4-12`

**Ý tưởng.** Dự báo phản hồi của môi trường để so sánh các hành động trước khi thực hiện.

- Lần lượt giả sử X chọn từng ô còn trống.
- Xét các nước O có thể trả lời và khả năng của mỗi nước.
- Xem X sẽ chơi tiếp ra sao và tính kết quả trung bình sau mỗi lựa chọn đầu tiên.
- Chọn nước có kết quả trung bình tốt nhất. Nếu bằng nhau thì áp dụng quy tắc chọn ô nhỏ nhất của ví dụ.

Nếu dự báo O luôn đánh ô nhỏ nhất, X bỏ sót khả năng O đánh ô 9 để thắng và có thể chọn sai ô 1. Cách làm này dùng kết quả đánh giá để lựa chọn giữa các hành động.

#### Kiểm tra cách mã hóa mục tiêu – `L01-6-02`–`L01-6-04`

**Ý tưởng.** Giữ nguyên diễn biến và xác suất, thay đổi giá trị gán cho các kết quả rồi xem thứ tự ưu tiên có thay đổi hay không.

Em xét khả năng thắng, hòa, thua của mỗi nước, tính điểm trung bình theo từng cách thưởng rồi đối chiếu nước đứng đầu. Qua đó em thấy lựa chọn phần thưởng quyết định bài toán đang được giải.

### 1.4. Các công thức chính em đọc được

#### Kỳ vọng và kỳ vọng có điều kiện – `L01-1-02`

\[
\mathbb E[X]=\sum_x x\Pr(X=x),\qquad
\mathbb E[X\mid Y=y]=\sum_x x\Pr(X=x\mid Y=y).
\]

\(x\) là một kết quả có thể xảy ra. Xác suất cho biết trọng số của kết quả đó khi lấy trung bình. Nếu đã biết \(Y=y\), em dùng xác suất trong điều kiện ấy. Đây là phép tính sẽ dùng khi biết thế cờ xuất phát.

#### Dãy tương tác – `L01-2-04`–`L01-2-06`

\[
O_0,A_0,R_1,O_1,A_1,R_2,\ldots
\]

\(O_t\) là thông tin X nhận được, \(A_t\) là hành động X chọn, \(R_{t+1}\) là điểm đến sau hành động ấy.

Trong ván mẫu, em đọc được dãy \(p,4,0,q,6,1\). Nước O 1 nằm trong phản hồi tạo ra \(q\). Vì vậy, ba nước cờ chỉ tương ứng với hai lần X ra quyết định.

#### Lợi tức và hệ thức truy hồi – `L01-3-05`–`L01-3-07`

\[
G_t=R_{t+1}+\cdots+R_T,\qquad
G_t=R_{t+1}+G_{t+1},\qquad G_T=0.
\]

\(T\) là thời điểm lượt dừng. \(R_{t+1}\) là phần thưởng ngay sau hành động, \(G_{t+1}\) chứa toàn bộ phần còn lại. Tại cuối lượt, tổng còn lại rỗng.

Ván thắng cho \(G_2=0\), \(G_1=1+0=1\), \(G_0=0+1=1\).

\[
|G_t|\le (T-t)R_{\max}\le LR_{\max}.
\]

\(T-t\) là số chuyển còn lại, \(L\) là số chuyển tối đa, \(R_{\max}\) chặn độ lớn của mỗi phần thưởng. Nhân số chuyển với giới hạn mỗi phần thưởng cho giới hạn độ lớn của tổng.

Riêng con số \(G_0=0{,}7\) của robot **không rút ra được từ trang chiếu** ở `L01-3-07`, vì chưa thấy đầy đủ số lần di chuyển và phần thưởng khi hút rác.

#### Chính sách – `L01-4-01`–`L01-4-04`

\[
\pi(a\mid s)\geq 0,\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

\(s\) là trạng thái, \(\mathcal A(s)\) là các hành động hợp lệ, \(\pi(a\mid s)\) là khả năng chọn hành động \(a\). Các xác suất phải không âm và dùng hết tổng xác suất 1.

Tại \(q\), hai xác suất \(1/2\) cộng lại bằng 1. Hai xác suất 0,6 cộng thành 1,2 nên không hợp lệ.

\[
\pi(a\mid s)=
\begin{cases}
1,&a=\pi(s),\\
0,&a\ne\pi(s).
\end{cases}
\]

\(\pi(s)\) chỉ hành động được chọn chắc chắn. Mọi hành động khác nhận xác suất 0. Đây là lý do chính sách tất định thuộc lớp chính sách ngẫu nhiên.

#### Hàm giá trị – `L01-4-06`–`L01-4-08`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

Em bắt đầu tại trạng thái \(s\), giữ cách chơi \(\pi\), lấy trung bình lợi tức của những diễn biến có thể xảy ra. Kết quả dùng để đánh giá trạng thái dưới cách chơi đó.

Tại \(q\), chọn đều cho \(1/2\cdot1+1/2\cdot0=1/2\). Chọn chắc chắn ô 6 cho \(1\cdot1+0\cdot0=1\).

Với mã hóa thắng 1, còn lại 0, trung bình lợi tức chính là xác suất thắng.

#### Mô hình và bốn kỳ vọng – `L01-4-09`–`L01-4-12`

Mô hình nhận trạng thái và hành động hiện tại, trả dự báo về trạng thái và phần thưởng tiếp theo hoặc phân phối của chúng.

Sau X 4, ba phản hồi O 1, O 6, O 9 có khả năng như nhau và cho lợi tức 1, 0, 0. Kỳ vọng bằng \(1/3\). Làm tương tự cho bốn nước theo thứ tự 1, 4, 6, 9 cho \(2/3,1/3,2/3,1\).

Em hiểu vì sao chọn ô 9. Tuy nhiên, quan hệ chính xác giữa bốn kỳ vọng đã cố định nước đầu và \(v_{\pi_w}(p)\) **không rút ra được từ trang chiếu** ở `L01-4-06`, `L01-4-09`.

#### Kỳ vọng khi đổi mã hóa – `L01-6-03`–`L01-6-04`

\[
P_w+r_lP_l.
\]

\(P_w\) là xác suất thắng, \(P_l\) là xác suất thua, \(r_l\) là điểm khi thua. Thắng được 1 nên phần đóng góp bằng xác suất thắng. Hòa được 0 nên không đóng góp vào tổng.

Sau X 6, O 8 dẫn đến thắng. O 9 dẫn đến một nhánh thắng và một nhánh thua có xác suất bằng nhau. Vì thế

\[
P_w=\frac13+\frac13\cdot\frac12=\frac12,\qquad
P_l=\frac13+\frac13\cdot\frac12=\frac12.
\]

Nếu thua nhận 0, kỳ vọng bằng \(1/2\). Nếu thua nhận \(-1\), kỳ vọng bằng 0. Ô 4 giữ kỳ vọng \(1/3\) nên vượt ô 6.

#### Mục tiêu chung – `L01-5-01`, `L01-6-01`, `L01-7-02`

\[
\mathbb E_\pi[G_0]
=\mathbb E_\pi[R_1+\cdots+R_T].
\]

Mỗi phần thưởng chấm một chuyển. Tổng của chúng đo kết quả cả lượt. Kỳ vọng gộp những lượt có thể xảy ra khi theo một chính sách. Em tìm cách chọn chính sách để đại lượng này lớn nhất khi phần thưởng diễn đạt đúng mục tiêu.

Với một lượt chỉ có một hành động như ví dụ InstructGPT, \(G_0=R_1\), vì không còn phần thưởng nào khác.

---

## 2. Nhận xét chung về bản sau chỉnh sửa

**Nên giữ nguyên thứ tự bảy mạch.** Bản sửa đã giải quyết đúng phần lớn vấn đề quan trọng của vòng trước. Cải thiện rõ nhất nằm ở việc sinh viên có thể nhìn thấy nguyên nhân của kết quả trước khi đọc kết luận.

Đường dẫn hiện nay khá tự nhiên.

> Phải chọn trước khi biết kết quả → xác định ai chọn và nhận gì → đo hậu quả của cả lượt → đánh giá cách chọn và dự báo phản hồi → áp dụng vào hệ thống thật → kiểm tra mục tiêu được biểu diễn → xác định các bài toán còn phải giải.

Điểm mạnh nhất vẫn là **mạch 2 → 3 → 4**. Bản sửa đã làm cho đoạn này thuyết phục hơn bằng việc dùng lại cùng ván cờ, cùng quy ước phần thưởng và cùng các thế cờ \(p,q\).

Điểm cần đầu tư tiếp là **mạch 6**. Sinh viên đã có thể đọc bản đồ học phần, nhưng chưa thật sự tự giải thích được mọi nguyên nhân dẫn đến từng phần. Ngoài ra, việc rút ngắn định nghĩa bài toán chọn lặp lại một bước đã làm sai một thuộc tính quan trọng.

Tôi đã kiểm tra độc lập bằng liệt kê các diễn biến của \(p\) và \(p'\). Các kỳ vọng ở `L01-4-09`, `L01-4-12`, `L01-6-03`, `L01-6-04` đều đúng với giả thiết của nguồn.

Danh sách trang có **72 mã trang riêng biệt, 7 mạch, 120 phút**, khớp bảng mạch. Cả năm mạch nội dung đều có câu hỏi nhanh và bài tập. Mọi đề xuất dưới đây sử dụng lại trang hiện có.

Việc đánh giá hình dựa trên đặc tả storyboard. Chưa thể đánh giá độ dễ đọc thực tế của các SVG mới sau khi dựng.

## 3. Đối chiếu với nhận xét lần trước

### 3.1. Mười điều chỉnh ưu tiên

1. **Bốn kỳ vọng và mô hình sai – `L01-4-09`, `L01-4-12`. Đã thực hiện tốt.** Hình có đủ phản hồi của O, xác suất trên cạnh, kết quả ở lá, hàng X 4 làm mẫu và quy tắc xử lý đồng điểm. Đây là một cải thiện lớn. Còn thiếu phân biệt rõ kỳ vọng sau một hành động với giá trị trạng thái.

2. **Giới hạn biểu diễn mục tiêu – `L01-6-06`, `L01-6-10`. Đã thực hiện một phần.** Việc bỏ tên tiên đề khỏi mặt trang là phù hợp. Các cụm thay thế vẫn bị rút quá ngắn, đặc biệt “trộn đảo thứ tự”.

3. **Bảy hệ quả và vị trí bài toán chọn một bước – `L01-6-07`–`L01-6-09`. Đã thực hiện khá tốt về cấu trúc.** Hình đã có đủ bảy hàng và phân biệt hai nhánh sử dụng mô hình với nhánh học từ kinh nghiệm. H3 được minh họa đúng vị trí. Định nghĩa ở `L01-6-08` cần sửa lại.

4. **Trạng thái và quan sát – `L01-2-04`, `L01-7-01`. Đã thực hiện tốt.** \(S_t\) nằm trong môi trường và \(O_t\) nằm trên mũi tên về tác tử. Trang tổng kết đã nhất quán với sơ đồ. Phần áp dụng vào chính sách của robot còn thiếu.

5. **Chính sách tất định là trường hợp con – `L01-4-01`, `L01-4-04`. Đã thực hiện tốt phần hình.** Hai trạng thái \(p,q\) giải thích được vì sao phải kiểm mọi trạng thái. Mô tả quy tắc chọn khi có nhiều nước cùng ưu tiên chưa đầy đủ.

6. **Hai đe dọa sau nước 9 – `L01-1-06`. Đã thực hiện rất tốt.** Ba lớp hình đúng với đề xuất. Câu kết đã giữ điều kiện X tận dụng nước thắng.

7. **Tính lợi tức ngược và giải thích cận – `L01-3-02`, `L01-3-04`, `L01-3-07`. Đã thực hiện tốt.** Trọng tâm trở về ván cờ chung, cận có đủ đại lượng và lý do. Còn một lỗi nhỏ về thứ tự hiện bảng và một kết quả robot thiếu dữ kiện.

8. **Thứ tự định nghĩa và ví dụ của hàm giá trị – `L01-4-05`–`L01-4-08`. Đã thực hiện đầy đủ.** Mặt trang, bảng khái niệm và quyết định về trình tự đã thống nhất.

9. **Cầu nối ứng dụng với giả thuyết – `L01-5-01`–`L01-6-01`. Đã thực hiện rất tốt.** Bộ chấm được đặt đúng trong môi trường. Câu hỏi cắt thưởng đã chuyển sang kiểm tra thông tin bị mất, tạo động cơ trực tiếp cho giả thuyết.

10. **Cây xác suất và đổi thứ tự hai nước – `L01-6-03`–`L01-6-04`. Đã thực hiện rất tốt.** Hình giải thích được hệ số \(1/2\), bảng làm nổi hai nước đổi thứ tự. Chỉ cần tinh chỉnh chú thích nhánh O 8.

### 3.2. Những đề xuất khác

Các sửa đổi sau đã hoàn thành và nên giữ.

- `L01-1-03`–`L01-1-04` đã khôi phục các động từ tính, kiểm, giải thích.
- `L01-2-10` đã thêm hệ quả phải thử hành động khác và dùng “có thể trễ”.
- `L01-3-03` đã thay phi ví dụ gây tranh cãi bằng “điểm không gắn với chuyển nào”.
- `L01-4-11` đã diễn giải xác suất robot bằng tần suất thành công.
- `L01-6-12` đã bổ sung dữ kiện X đi trước.
- `L01-7-01` đã trả lời trực tiếp câu hỏi trung tâm và nêu phạm vi lượt hữu hạn.
- `L01-7-02` đã có điều kiện cuối \(G_T=0\) và thu hẹp kết luận về tính đúng của kỳ vọng.

Có ba đề xuất chưa được thực hiện đầy đủ.

- `L01-2-05` chưa đưa hai bàn \(p,q\) lên mặt trang.
- `L01-4-08` đã thêm tên \(\pi_r\), nhưng chưa thêm quy tắc của chính sách.
- `L01-7-02` chưa ghi đủ điều kiện về chính sách trong hàng tính đúng kỳ vọng.

Việc giữ `L01-6-10` sau bản đồ học phần là điều chỉnh hợp lý so với đề xuất cũ. Câu hỏi mới đã kiểm thêm H4, nên vị trí hiện tại có lý do sư phạm rõ ràng.

---

## 4. Nhận xét câu hỏi, đầu ra và liên kết từng mạch

### 4.1. Mạch 1 – Mở đầu

**Câu hỏi dẫn dắt.** Khi phải chọn trước khi biết kết quả, cần mô tả bài toán bằng những thành phần nào?

**Đầu ra.** Sinh viên thấy hành động hiện tại thay đổi lựa chọn tương lai và kết quả còn phụ thuộc phản hồi của môi trường.

`L01-1-06` hiện là một mở đầu tốt. Hình cho sinh viên tự phát hiện nước 9 trước khi nghe giải thích. `L01-1-07` đặt đúng câu hỏi của ghi chú và nên giữ nguyên.

**Điểm trừ – Ý đồ của mạch (`storyboard-chung.md`, mục 1.1 và mục 2).**

Câu chuyện chung vẫn viết “mọi phép tính đó dựa vào giả thuyết phần thưởng”. Điều này dễ làm lẫn hai việc mà bài cần tách rõ. Ta hoàn toàn có thể tính lợi tức và giá trị cho một phần thưởng đặt sai. Giả thuyết liên quan đến khả năng biểu diễn mục tiêu mong muốn bằng đại lượng ấy.

Nên sửa câu cuối của câu chuyện chung thành:

> Các phép tính trên đánh giá chính sách theo phần thưởng đã chọn. Giả thuyết phần thưởng đặt vấn đề liệu có thể chọn phần thưởng để thứ tự ấy trùng với mục tiêu mong muốn hay không.

Điều chỉnh tương ứng đầu vào mạch 6 trong bảng mạch. Mạch 3–4 đã cung cấp **đại lượng có thể tính**, mạch 5 cung cấp **lý do phải kiểm tra đại lượng ấy**, mạch 6 mới xét **điều kiện để dùng nó làm mục tiêu**.

Sửa ở kế hoạch chung là đủ, không cần thêm chữ lên `L01-1-07`.

### 4.2. Mạch 2 – Tác tử, môi trường và tín hiệu học

**Câu hỏi dẫn dắt.** X điều khiển được điều gì, và phản hồi cho X biết điều gì?

**Đầu ra.** Sinh viên phân ranh giới tác tử–môi trường, đọc được một chuyển, phân biệt quan sát với trạng thái và phần thưởng với nhãn.

Trạm dừng `L01-2-12`–`L01-2-13` kiểm hai mục tiêu khác nhau và bổ sung tốt cho nhau. Câu hỏi về cảm biến kiểm ranh giới quyền điều khiển. Bài tập sau đó kiểm dạng tín hiệu.

#### Làm cho một chuyển trở thành hình ảnh có thể nhớ

**Điểm trừ – Trực quan hóa, Liên kết ví dụ–toán (`L01-2-05`, `L01-4-01`).**

Đây vẫn là nơi sinh viên phải nhớ nhiều nhất. Thế cờ \(q\) được sinh ra tại `L01-2-05`, nhưng đến `L01-4-01` mới trở thành đối tượng chính để so sánh chính sách. Trong khoảng giữa hai trang, sinh viên phải tự dựng lại \(q\) từ chữ.

Nên thay bảng chữ ở `L01-2-05` bằng sơ đồ cùng lượng thông tin.

- Bên trái là bàn \(p\), bốn ô trống 1, 4, 6, 9.
- Mũi tên thứ nhất có X 4 rồi O 1, dùng một ngoặc chung cho cả hai nước, gắn \(R_1=0\).
- Ở giữa là bàn \(q\), còn trống ô 6 và 9.
- Mũi tên thứ hai có X 6, gắn \(R_2=1\), kết thúc bằng bàn tô hàng 4–5–6.

Giữ một dòng kết luận ngắn về hai chuyển. Khi thay bảng bằng hình, rút phần chữ còn trong trần 30 âm tiết.

Ở `L01-4-01`, có thể dùng lại bàn \(q\) thu gọn ngay cạnh bảng xác suất, thay một phần diện tích sơ đồ neo. Sinh viên sẽ nhìn thấy trực tiếp vì sao ô 6 thắng và ô 9 chỉ chặn.

#### Đặt nghĩa cho luật của O ngay khi xuất hiện

**Điểm trừ – Mạch dẫn dắt, Liên kết ví dụ–toán (`L01-2-07`, `L01-4-09`, `storyboard-chung.md`, mục 2).**

Bảng mạch coi \(\sigma\) là đầu vào đã có của mạch 4. Trên mặt trang, sinh viên mới thấy “ngẫu nhiên \((\sigma)\)”. Ngẫu nhiên chưa có nghĩa là chọn đều.

Tại `L01-2-07`, thay ô này bằng:

> O chọn đều ô trống theo \(\sigma\).

Cách sửa vừa giới thiệu quy tắc của môi trường, vừa chuẩn bị ba nhánh xác suất bằng nhau ở `L01-4-09`.

### 4.3. Mạch 3 – Phần thưởng và lợi tức

**Câu hỏi dẫn dắt.** Hai hành động cùng nhận 0 ngay sau khi chọn có thể dẫn tới kết quả khác nhau như thế nào?

**Đầu ra.** Sinh viên tính được lợi tức trên một lượt, giải thích được hệ thức truy hồi và nhận ra giới hạn của việc đánh giá bằng một ván.

Đây là mạch có động cơ rõ nhất. `L01-3-04` đặt hai ván cạnh nhau, `L01-3-05` đáp lại bằng định nghĩa, `L01-3-06` kiểm hai cách cộng sai, `L01-3-07` cho cách tính hiệu quả trên dãy đã ghi.

#### Sửa thứ tự hiện bảng tính ngược

**Điểm trừ – Mạch dẫn dắt, Trực quan hóa (`L01-3-07`).**

Storyboard ghi các hàng hiện “từ dưới lên”, trong khi bảng lại đặt \(t=1\) ở trên và \(t=0\) ở dưới. Nếu dựng đúng mô tả, sinh viên sẽ thấy phép tính cần \(G_1\) trước khi biết \(G_1\).

Nên giữ thứ tự hàng hiện có và cho hiện từ trên xuống.

- Hiện điều kiện cuối \(G_2=0\).
- Hiện hàng \(t=1\), tính \(1+0=1\).
- Hiện hàng \(t=0\), tính \(0+1=1\).

Tô cùng màu kết quả của hàng trước và số hạng được dùng lại ở hàng sau. Như vậy sinh viên nhìn thấy chính ý nghĩa của truy hồi.

#### Giữ robot ở đúng mức một dòng kết quả

**Điểm trừ – Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh (`L01-3-07`, `L01-4-08`).**

Việc bỏ bảng tính tay robot là đúng. Tuy nhiên, con số 0,7 còn lại thiếu nguồn sinh ra nó.

Có thể thay dòng robot ở `L01-3-07` bằng:

> Robot đi ba lần rồi hút, \(G_0=1-3\cdot0{,}1=0{,}7\).

Đây vẫn là một dòng kết quả của ví dụ phụ, giữ đúng TB25.

Đồng thời rút chú thích cận thành:

> Mỗi số hạng có độ lớn không quá \(R_{\max}\).

Số lượng số hạng đã thể hiện trong công thức cận. Cụm “độ lớn” cần giữ vì bài đã cho phép phần thưởng âm.

### 4.4. Mạch 4 – Chính sách, hàm giá trị và mô hình

**Câu hỏi dẫn dắt.** Khi lợi tức chỉ biết sau ván, X dùng gì để chọn, đánh giá và tính trước?

**Đầu ra.** Sinh viên phân biệt ba chức năng và biết dùng chúng trên cùng bài toán.

Câu mở `L01-4-01` là câu nối tốt nhất toàn bài. Cấu trúc ba cụm hiện tại cũng hợp lý. Mỗi cụm giải quyết một nhu cầu phát sinh từ cụm trước.

#### Chính sách cần đủ thông tin để hành động ở mọi trạng thái

**Điểm trừ – Hiểu trực quan thuật toán (`L01-4-01`, `L01-4-04`).**

Hình hai trạng thái đã sửa đúng vấn đề của vòng trước. Tuy nhiên, bảng “thắng ngay, không thì đều” vẫn chưa mô tả đầy đủ \(\pi_w\). Chính sách cần quy định cả trường hợp có hai nước thắng ngay. Trường hợp này thực sự xuất hiện trong các nhánh của `L01-4-09`.

Đề nghị rút bảng thành các mô tả sau, giữ hai cột xác suất.

- \(\pi_u\) — đều mọi ô trống.
- \(\pi_w\) — đều nước thắng, nếu không thì đều.
- \(\pi_d\) — thắng, chặn, còn lại chọn nhỏ nhất.

Với \(\pi_d\), thể hiện quy tắc chọn ô nhỏ nhất khi đồng hạng bằng một chú thích ngắn trong hình `L01-4-04`, thay cho phần chữ lặp kết luận.

Cũng nên thay câu “\(\pi_w\) chỉ tất định ở \(q\)” bằng:

> Ở \(q\) chọn chắc chắn, ở \(p\) chọn đều.

Câu cũ dễ được hiểu là \(q\) là trạng thái duy nhất mà chính sách này chọn chắc chắn.

#### Nối lại quan sát của robot với chính sách

**Điểm trừ – Hiểu trực quan thuật toán, Mạch dẫn dắt (`L01-2-06`, `L01-4-02`, `L01-4-08`).**

Đây là khoảng trống quan trọng hơn việc thiếu một ký hiệu. Sinh viên vừa được dạy rằng robot không biết đầy đủ trạng thái. Sau đó, chính sách lại được định nghĩa bằng trạng thái. Người học có thể thắc mắc robot lấy thông tin ở đâu để thực hiện chính sách ấy.

Nên thay hàng robot ở `L01-4-08` bằng mô tả có quy tắc:

> Robot \(\pi_r\) — sạch thì sang phải, bẩn thì hút.

Giữ kết quả 0,7 đến 1 trong cùng hàng. Có thể rút dòng cuối thành “Thưởng khi thắng nên giá trị là xác suất thắng”, với điều kiện mã hóa vẫn được giữ rõ.

Hình của `L01-2-06` đã đủ để sinh viên suy ra ba trạng thái cùng quan sát “sạch” đều dẫn tới cùng hành động. Không cần mở rộng sang lý thuyết chính sách trên lịch sử.

#### Phân biệt giá trị trạng thái với kỳ vọng sau một nước

**Điểm trừ – Liên kết ví dụ–toán, Mạch dẫn dắt (`L01-4-06`–`L01-4-09`).**

Ở `L01-4-07`, chính sách quyết định ngay nước đầu tiên. Ở `L01-4-09`, người tính đã cố định nước đầu tiên để so sánh, rồi mới cho X tiếp tục theo \(\pi_w\).

Đây là hai câu hỏi khác nhau.

- Nếu X chơi theo \(\pi_w\) từ \(p\), kết quả trung bình là bao nhiêu?
- Nếu X đánh ô 4 trước rồi mới chơi theo \(\pi_w\), kết quả trung bình là bao nhiêu?

Bốn hàng trên hình trả lời câu hỏi thứ hai. Sinh viên dễ gọi cả bốn số là “giá trị của \(p\)”.

Tại `L01-4-09`, thay hai câu đầu bằng:

> Cố định nước đầu ở \(p\). O chọn đều, X chơi tiếp theo \(\pi_w\).

Đặt nhãn ngắn “Nước đã chọn” và “Kỳ vọng sau nước” trên hai đầu của hình. Hàng X 4 nên hiện số \(1/3\) sau khi ba lá đã hiện đủ.

Không cần đưa thêm ký hiệu giá trị hành động vào Bài 01.

#### Làm rõ kết luận của câu hỏi cuối mạch

**Điểm trừ – Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L01-4-14`, `L01-4-15`, `storyboard-chung.md`, mục 1.3).**

Lời giải “B: không dự báo phản hồi” chỉ loại được mô hình. Chính sách cũng không dự báo phản hồi. Câu hỏi chưa cho biết bảng xác suất thắng được lập theo chính sách nào.

Đề nghị thay nội dung hộp hỏi và lời giải tại `L01-4-14` bằng:

> **Câu hỏi:** Bảng xác suất thắng từ mỗi thế cờ dưới một chính sách cố định là gì?
>
> **Lời giải:** B. Nó ước lượng lợi tức kỳ vọng.

Giữ ba phương án hiện có.

Ở `L01-4-15`, câu hỏi học tốt hơn hay kém hơn chưa có đủ giả thiết để kết luận theo một chiều. Nên hướng bài tập vào nguy cơ cụ thể:

> Nếu một nước tốt bị đánh giá thấp ban đầu, X có cơ hội phát hiện sai lầm ấy không?

Câu này nối trực tiếp với trường hợp luôn đánh ô 1 thì không gặp \(q\) ở `L01-2-10`, đồng thời chuẩn bị H3.

Trong bảng mục tiêu, nên bổ sung `L01-4-04` vào chỗ kiểm M4 và ghi rõ bài tập 01.5 kiểm việc viết chính sách tất định dưới dạng phân phối. `L01-4-15` một mình chưa kiểm được thao tác này.

#### Tách hai khái niệm trên trang mô hình

**Điểm trừ – Mạch dẫn dắt (`L01-4-10`, `storyboard-cac-mach.md`, mục 7.15).**

Storyboard đã tự nhận diện việc giới thiệu đồng thời mô hình và lập kế hoạch. Có thể xử lý ngay trong ba trang hiện có.

- `L01-4-10` giữ định nghĩa mô hình và hai thuộc tính thiết yếu.
- `L01-4-11` giữ bảng ví dụ, phi ví dụ. Dùng phần dung lượng còn lại để kết luận “Lập kế hoạch (planning) dùng mô hình để xét trước các lựa chọn.”
- `L01-4-12` cho thấy hậu quả của một dự báo sai.

Trình tự này còn giúp sinh viên phân biệt được đối tượng vừa định nghĩa với việc sử dụng đối tượng ấy.

### 4.5. Mạch 5 – Ứng dụng của Học tăng cường

**Câu hỏi dẫn dắt.** Khung đã học mô tả được một hệ thống thật như thế nào, và con số giúp tác tử học do ai chọn?

**Đầu ra.** Sinh viên mô tả một hệ thống bằng tác tử, môi trường, hành động, phần thưởng và nhận ra phần thưởng là một lựa chọn thiết kế.

Đây là mạch ngắn nhất nhưng hiện đã có vai trò riêng rõ ràng. Các bảng ở mạch 2–4 dùng ứng dụng để minh họa từng khái niệm. Mạch 5 yêu cầu sinh viên ghép các khái niệm lại thành một hệ thống.

`L01-5-01` đặc biệt hiệu quả vì vừa kiểm lại ranh giới tác tử–môi trường vừa cho trường hợp lợi tức trùng phần thưởng. `L01-5-02` tạo được vấn đề cần giải quyết ở mạch 6.

**Tinh chỉnh – Trực quan hóa (`L01-5-01`, `L01-5-02`).**

Khi hiện lớp cuối của hình InstructGPT, nên giữ màu phần thưởng giống với \(R\) trên các trang trước, sau đó hiện \(G_0=R_1\) sát mũi tên điểm trở về. Sinh viên sẽ thấy bằng hình vì sao bài toán này chỉ cần một chuyển.

Ở `L01-5-02`, nên đặt tên cột “Nguồn phần thưởng” để tránh hiểu “Nguồn” là tài liệu tham khảo.

Không cần tăng số trang hay tách riêng năm ứng dụng.

### 4.6. Mạch 6 – Giả thuyết phần thưởng và các phần của học phần

**Câu hỏi dẫn dắt.** Khi nào làm lớn nhất lợi tức kỳ vọng đạt mục tiêu mong muốn, và cách đặt bài toán ấy còn để lại những câu hỏi nào?

**Đầu ra.** Sinh viên phân biệt đổi mục tiêu, đặt sai phần thưởng và giới hạn biểu diễn. Từ đó giải thích được động cơ của bảy phần học phần.

Đây là mạch cần ưu tiên sửa nhất trước khi dựng deck.

#### Phân biệt đại lượng tính được với giả thuyết mô hình hóa

**Điểm trừ – Ý đồ của mạch, Cân bằng trực giác–chứng minh (`L01-6-01`, `L01-6-02`).**

Công thức có ba nhãn là lựa chọn tốt hơn bảng cũ. Tuy nhiên, dòng chú giải “kỳ vọng: giá trị” dễ khiến sinh viên đồng nhất mọi kỳ vọng của tổng phần thưởng với giá trị của một trạng thái cụ thể. Hơn nữa, người học có thể nghĩ giả thuyết vừa được suy ra từ việc cộng và lấy trung bình.

Nên thay phần chữ mở đầu bằng câu ngắn:

> Người thiết kế chọn thưởng để biểu diễn mục tiêu.

Giữ phát biểu giả thuyết và công thức. Rút chú giải thành ba cụm “kỳ vọng”, “lợi tức”, “phần thưởng”, dành phần chữ còn lại cho ý:

> Phải kiểm riêng từng mục tiêu.

Trang `L01-6-02` sau đó đưa ra phép kiểm bằng thứ tự ưu tiên giữa các chính sách. Cặp trang sẽ phân biệt rõ phát biểu giả thuyết và cách kiểm tra một trường hợp cụ thể.

#### Cây đổi mã hóa đã tốt, cần làm rõ một lá

**Tinh chỉnh – Trực quan hóa, Liên kết ví dụ–toán (`L01-6-03`–`L01-6-04`).**

Nhánh O 8 hiện ghi thẳng “X thắng”. Sinh viên có thể thắc mắc tại sao X theo \(\pi_u\) mà nhánh này lại không chia đôi như nhánh O 9.

Đề nghị đổi nhãn lá thành “X 4, 9 đều thắng”. Nhánh O 9 vẫn giữ hai cạnh xác suất \(1/2\).

Ở `L01-6-04`, có thể đổi tiêu đề cột \((P_w,P_d,P_l)\) thành “Thắng, hòa, thua” hoặc kèm nghĩa của \(P_d\) trong tiêu đề cột. Hiện \(P_d\) xuất hiện lần đầu mà chưa được giới thiệu bằng lời.

Giữ nguyên hiệu ứng chuyển dấu nhấn từ ô 6 sang ô 4. Hình và bảng này đã đủ sức giải thích vì sao cách mã hóa là một phần của bài toán.

#### Hai loại thất bại vẫn cần lý do có thể kể bằng lời

**Điểm trừ – Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh (`L01-6-05`, `L01-6-06`, `L01-6-10`).**

Điểm yếu còn lại của `L01-6-06` là sinh viên đọc được tên nguyên nhân nhưng chưa chắc hình dung ra một tình huống khiến nguyên nhân ấy xuất hiện.

Cụm “phạt nào cũng đổi được” chưa nói đánh đổi điều gì. “Theo thưởng đã nhận” chưa nói vì sao thông tin đó đang thiếu. “Trộn đảo thứ tự” khó hiểu nhất vì không có đối tượng của phép trộn.

Nên viết lại các hàng theo hướng sau, đồng thời rút các tiêu đề và ô lặp để giữ trần 60.

- **An toàn trước, nhanh sau** — Phạt hữu hạn vẫn cho đánh đổi. Hướng xử lý là đổi khung.
- **Nhạy rủi ro** — Cần nhớ thưởng đã nhận. Hướng xử lý là thêm trạng thái.
- **Ngưỡng va chạm** — Trộn chính sách có thể đảo ưu tiên. Hướng xử lý là đặt ràng buộc.
- **Giữ hướng** — Vị trí thiếu hướng trước. Hướng xử lý là thêm trạng thái.

Nên dùng hai kiểu đánh dấu hàng. Một kiểu cho các trường hợp có thể bổ sung thông tin vào trạng thái, kiểu còn lại cho các trường hợp cần đổi cách đặt mục tiêu. Đặt tên hai nhóm ngay trong cột cuối, không cần thêm một hình độc lập.

Tại `L01-6-10`, câu (a) cần nói rõ mục tiêu là thắng ván. Chỉ nhìn việc thưởng chiếu tướng, sinh viên chưa thể kết luận đó là đặt sai nếu mục tiêu thực sự là tạo nhiều lần chiếu tướng.

Có thể rút toàn bộ câu hỏi thành ba tình huống sau:

- Muốn thắng cờ, thưởng chiếu tướng.
- Về nhanh, giới hạn xác suất va chạm.
- DQN thay bảng bằng mạng.

Phần lời giải hiện dần nên cho biết trường hợp đầu có thể thưởng kết quả thắng, trường hợp thứ hai cần ràng buộc riêng, trường hợp cuối thuộc H4 và phần IV.

#### Bản đồ hệ quả cần chỉ rõ những giả thiết được thay đổi

**Điểm trừ – Từ lý thuyết đến thuật toán, Trực quan hóa (`L01-6-07`, `L01-6-09`, `storyboard-chung.md`, mục 2).**

Hình đã tiến bộ đáng kể so với vòng trước. Tuy nhiên, các nhãn hiện tại vẫn chưa đủ để tự giải thích đồng đều cả bảy hàng.

Đặc biệt, H5 “số theo chính sách” không nói mục tiêu thay đổi thế nào khi đổi chính sách. H7 “một tác tử, một thưởng” chưa gợi ra trường hợp đối thủ cũng học hoặc trường hợp không có sẵn phần thưởng.

Nên giữ bố cục hiện tại và thay nhãn ngắn trên hình. Những cặp sau đều có thể trình bày thành các cụm tối đa năm âm tiết.

1. **H1** — “Lượt có giới hạn” → “Lượt dài vô hạn”.
2. **H2** — “Biết luật phản hồi” → “Tính chính sách tốt nhất”.
3. **H3** — “Chỉ thưởng nước chọn” → “Gán công, thăm dò”.
4. **H4** — “Quá nhiều trạng thái” → “Đánh giá chỗ mới”.
5. **H5** — “Đổi chính sách, đổi đích” → “Tăng lợi tức kỳ vọng”.
6. **H6** — “Chưa biết luật” → “Học luật rồi tính”.
7. **H7** — “Một tác tử, thưởng sẵn” → “Đối thủ học, sở thích”.

Riêng H5, nên ưu tiên diễn đạt chính xác hơn nếu bố cục cho phép, chẳng hạn “Mục tiêu phụ thuộc chính sách”, rồi “Chỉnh trực tiếp chính sách”. Có thể rút chữ ngoài hình để bù nhãn dài. Tránh để sinh viên hiểu đổi chính sách là đổi mục tiêu của bài toán.

**Cách hiện hình đề xuất.**

- Hiện H1 gắn với cận vừa học.
- Hiện H2 và H3 cạnh nhau để phân biệt biết luật và chỉ có trải nghiệm.
- Hiện H4–H5, làm nổi hai cách xử lý khi việc lưu bảng hoặc tìm chính sách trở nên khó.
- Hiện H6 cùng màu với H2, nhưng dùng nhãn “học được” đối chiếu với “cho sẵn”.
- Hiện H7 cuối cùng, nhắc lại O và bộ chấm của InstructGPT bằng biểu tượng đã dùng.

Tại `L01-6-09`, giữ nguyên tọa độ các hàng khi thêm tên phần học phần. Khi đó sinh viên chỉ cần đọc thêm một lớp thông tin.

#### Sửa định nghĩa bài toán chọn lặp lại một bước

**Điểm trừ – Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L01-6-08`). Ưu tiên cao nhất.**

Mặt trang hiện viết:

> thưởng cố định, chưa biết.

Theo Định nghĩa 01.19 trong `ghi-chu.md`, mỗi hành động có **phân phối phần thưởng cố định chưa biết**. Với quảng cáo, cùng một mẫu có thể được người này nhấp và người khác bỏ qua.

Nếu hiểu phần thưởng là một giá trị cố định của mỗi hành động, sinh viên có thể suy ra chỉ cần thử mỗi mẫu một lần là biết kết quả. Điều này làm mất chính động cơ thăm dò mà trang đang muốn giải thích.

Đề nghị thay nội dung hiện tại bằng bản ngắn sau:

> **Định nghĩa.** Mỗi lượt cùng tình huống, chọn một lần.
> Phân phối thưởng từng lựa chọn cố định, chưa biết.
> **Ví dụ.** Ba mẫu quảng cáo, nhấp được một.
> InstructGPT đổi câu lệnh.
> Không gán công, vẫn thăm dò.

Giữ phần “InstructGPT đổi câu lệnh” ở vị trí phi ví dụ và tô thuộc tính bị vi phạm như thiết kế hiện tại. Bản thay thế vừa đủ trần 40 âm tiết theo cách đếm sơ bộ.

Vị trí của trang hiện nay là đúng. Sinh viên vừa thấy H3, được xem một trường hợp loại bỏ khó khăn gán công, sau đó quay lại bản đồ chung.

#### Bài tập tổng hợp

`L01-6-12`–`L01-6-13` đã sửa tốt giả thiết về người đi trước. Câu (c) đặc biệt đáng giữ vì kiểm được cùng lúc ba phân biệt quan trọng.

- Phần thưởng của chuyển cuối.
- Thời điểm kết thúc.
- Giá trị của trạng thái khi không còn phần thưởng tương lai.

Nên đồng bộ dữ kiện X đi trước vào đề bài 01.10 trong `ghi-chu.md` ở lượt cập nhật nguồn tiếp theo. Đây là điểm cần sửa ở nguồn, không tính trừ thêm cho storyboard đã sửa đúng.

### 4.7. Mạch 7 – Tổng kết

**Câu hỏi dẫn dắt.** Sinh viên đã có thể tự mô tả một bài toán Học tăng cường và nêu điều kiện để mô tả ấy phục vụ đúng mục tiêu chưa?

**Đầu ra.** Câu trả lời định tính cho vấn đề trung tâm, bảng kết quả kèm giả thiết và khả năng vận dụng vào tình huống mới.

Trang `L01-7-01` đã khép câu hỏi mở đầu tốt. Bốn dòng kết luận hiện tại nên được giữ. Mô hình được đặt đúng vai trò hỗ trợ lập kế hoạch, phạm vi lượt hữu hạn được nói rõ.

#### Bổ sung điều kiện cần thiết cho bảng kết quả

**Điểm trừ – Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán (`L01-7-02`).**

Hàng “tính đúng kỳ vọng” hiện ghi giả thiết “mô hình đúng luật” và cột cuối “luật và \(\sigma\)”. Điều này chưa nhắc lại cách X tiếp tục chơi, trong khi kết quả ở `L01-4-09` phụ thuộc trực tiếp vào chính sách tiếp theo.

Đề nghị sửa ba ô của hàng thành:

- Kết quả — “Kỳ vọng sau một nước”.
- Giả thiết — “Đúng mô hình và chính sách”.
- Công thức hoặc định nghĩa — “Trung bình theo diễn biến”.

Giữ nguyên cấu trúc ba cột. Có thể rút hàng “tất định là trường hợp con” thành “Chính sách tất định” để cân đối mật độ.

#### Làm cho câu hỏi tự kiểm tra hoàn toàn định tính

**Điểm trừ – Mạch dẫn dắt (`L01-7-03`).**

Hai câu cuối vẫn dùng số của ví dụ và mã hóa cụ thể, trong khi TB32 yêu cầu tổng kết định tính. Câu đầu cũng chưa nói rõ giữ nguyên chính sách của X, nên có thể khiến sinh viên nghĩ rằng môi trường đổi thì chính sách hiện tại bắt buộc phải đổi.

Đề nghị thay cả ba câu bằng:

1. Giữ cách chơi của X, O đổi cách chọn nước. Dự báo và giá trị có thể đổi thế nào?
2. Vì sao vừa thắng mà giá trị ở thế kết thúc bằng không?
3. Đổi từ chỉ tính thắng sang phạt cả thua có nhất thiết là đặt sai phần thưởng?

Ba câu vẫn kiểm đúng các phân biệt của bài và nằm trong trần 60 âm tiết với dòng yêu cầu ngắn.

---

## 5. Những việc nên sửa trước khi dựng trang chiếu

### Ưu tiên 1 – Ngăn sinh viên hiểu sai

1. `L01-6-08` — Sửa “thưởng cố định” thành phân phối phần thưởng cố định chưa biết.
2. `L01-6-06`, `L01-6-10` — Làm rõ lý do của giới hạn biểu diễn và mục tiêu của ví dụ thưởng chiếu tướng.
3. `L01-4-08` — Viết quy tắc thực hiện được từ quan sát của robot.
4. `L01-4-09`, `L01-7-02` — Phân biệt kỳ vọng sau nước đầu với giá trị trạng thái, giữ đủ điều kiện về chính sách.
5. `L01-3-07` — Sửa thứ tự hiện các hàng tính ngược.

### Ưu tiên 2 – Khép các chỗ chuyển còn phải đoán

6. `L01-2-05`, `L01-4-01` — Dùng lại hình \(p,q\) để sinh viên thấy một chuyển và hai hành động hợp lệ.
7. `L01-2-07` — Giới thiệu cụ thể \(\sigma\) của O.
8. `L01-4-10`–`L01-4-11` — Tách định nghĩa mô hình khỏi việc dùng mô hình để lập kế hoạch.
9. `L01-6-07`–`L01-6-09` — Làm rõ động cơ của H5, H7 và sự khác nhau giữa H2, H3, H6.
10. `L01-7-03` — Chuyển các câu tự kiểm tra sang dạng định tính.

### Ưu tiên 3 – Hoàn thiện kế hoạch chung

- **`storyboard-chung.md`, mục 1.1 và mục 2.** Tách khả năng tính giá trị khỏi điều kiện biểu diễn đúng mục tiêu.
- **Mục 1.3.** Chỉnh ánh xạ kiểm tra M4 và M5 để phân biệt câu hỏi nhận dạng khái niệm với bài tập thực sự yêu cầu tính.
- **Mục 1.6.** Đồng bộ các mô tả ví dụ, phi ví dụ với nội dung thật trên mặt trang, nhất là quy tắc robot và các phân phối không hợp lệ.
- **`storyboard-cac-mach.md`, mục 4 và mục 5.** Đo lại mật độ sau khi hoàn thiện hình. Hiện nhiều trang đã sát trần và năm hình mới chưa có kết quả đo nhãn thực tế.

Tôi không đề nghị tăng thời lượng mạch 4 hoặc mạch 6. Phần lớn cải thiện cần thiết có thể đạt được bằng thay câu, đổi thứ tự hiện dần và thay hình minh họa bằng hình trực tiếp mang dữ kiện.

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Tôi giữ nguyên phạm vi bài khái niệm, bảy mạch, trần 72 trang, cách tổ chức bài tập tổng hợp và các quyết định đã chốt của điều phối viên. Việc không có thuật toán, không có dòng luận điểm trên bìa, không có câu dẫn ở trang tiêu đề mạch và không trả lời ngay trên trang vấn đề trung tâm đều không bị tính điểm trừ.

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể lại được mục đích và động cơ toàn bài, còn phải suy diễn quan hệ giữa đại lượng tính được, giả thuyết và một số hệ quả ở `L01-6-01`, `L01-6-07`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Tám khái niệm chính đã có ví dụ và phi ví dụ tốt hơn, nhưng quy tắc robot còn thiếu và định nghĩa phần thưởng cố định ở `L01-6-08` có thể gây hiểu sai. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Trật tự bảy mạch và cụm hàm giá trị đã hợp lý, còn vướng thứ tự hiện bảng ở `L01-3-07` và một số chỗ chuyển ở `L01-4-08`–`L01-4-11`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình hai đe dọa, chính sách ở hai trạng thái và các cây xác suất đã mang ý chính, còn thiếu hình một chuyển tại `L01-2-05` và trực giác cho bảng `L01-6-06`. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Các kỳ vọng chính đã có đường tính, còn thiếu dữ kiện robot và sự phân biệt kỳ vọng sau hành động với giá trị trạng thái tại `L01-3-07`, `L01-4-08`, `L01-4-09`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Truy hồi, cận và hậu quả của mô hình sai đã có lý do rõ, nhưng giới hạn biểu diễn tại `L01-6-06` và điều kiện của `L01-7-02` chưa đủ để tự giải thích. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Bảy hệ quả đã có đường dẫn tới các phần học phần, nhưng động cơ thăm dò và một số quan hệ nguyên nhân–bài toán con ở `L01-6-07`–`L01-6-09` vẫn cần người giảng bổ sung. |
