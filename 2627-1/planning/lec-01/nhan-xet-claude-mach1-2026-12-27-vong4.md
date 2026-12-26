# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 01", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 7 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach1-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/1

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa: Bài 01, mạch 1 (L01-1-01 đến L01-1-07)

Tôi đã đọc 7 ảnh trong `trang/`, đối chiếu với `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Cả bài có 72 trang (mạch 1 có 7, các mạch 2–7 có 65), tức là đang ở trần, nên không đề xuất nào dưới đây thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở thế cờ *p*, đến phiên X. X muốn thắng nhưng không biết O sẽ đáp thế nào, chỉ có vài ván cũ làm kinh nghiệm. Nước X chọn bây giờ quyết định X sẽ gặp tình huống nào sau đó, và phải hết ván mới biết thắng hay thua. Vì vậy không thể nhìn riêng một nước mà biết nó tốt hay xấu; trước khi tìm cách giải phải mô tả được bài toán cho chính xác. Phần này đi từ phần ôn kỳ vọng (cho điểm "thắng 1, khác 0" thì điểm trung bình chính là xác suất thắng), qua mục tiêu và bản đồ sáu mạch, tới ví dụ thế cờ *p*, rồi dừng ở câu hỏi: bài toán Học tăng cường được mô tả bằng những thành phần nào (L01-1-02 → L01-1-07).

### 2. Các khái niệm (bài không có thuật toán)

**Bài toán quyết định tuần tự (L01-1-06)**

- **Ý tưởng:** người chơi chọn nhiều lần, và mỗi lần chọn làm thay đổi tình huống ở lần chọn sau.
- **Kể theo hình:**
  - Đến phiên X, luật là ba quân thẳng hàng thì thắng.
  - X đi ô 4 (quân được khoanh; các ô trống còn lại 1, 6, 9 có ghi số).
  - X chưa biết O đáp thế nào, nên cây có hai nhánh "minh họa", tức là chưa phải mọi khả năng.
  - Nếu O đi ô 9 thì O thắng hàng dưới, X được 0.
  - Nếu O đi ô 1 thì X còn hai ô 6 và 9 (tô vàng). X đi ô 6, thắng hàng giữa, được 1.
- **Vì sao gọi là tuần tự:** X chỉ gặp được tình huống "còn ô 6, 9" vì trước đó X đã đi ô 4 và O đã đáp ô 1. Lựa chọn trước tạo ra tình huống sau.
- **Ví dụ:** X 4, O 1, X 6.
- **Phi ví dụ:** phân loại ảnh. Đoán nhãn ảnh này không làm đổi ảnh sau, nên dù đoán nhiều lần vẫn không có quan hệ "lựa chọn trước, tình huống sau". Em nối được với dòng "Nhãn (học có giám sát): đầu ra đúng" ở L01-1-02: phân loại ảnh là học có giám sát.
- **Chỗ chưa rõ:** "Hết ván mới biết thắng thua" có phải điều kiện để một bài toán là tuần tự hay không, **không rút ra được từ trang chiếu (L01-1-06)**. Ba gạch đầu dòng đứng ngang hàng, mà phi ví dụ chỉ bác dòng thứ hai. Em có thể chép cả ba dòng thành ba điều kiện.

**Các huy hiệu nối ví dụ với bản đồ nội dung (L01-1-05, L01-1-06, L01-1-07)**

- ② cạnh "đến phiên X" và ở điểm phân nhánh: ai chọn, ai phản hồi (mạch 2).
- ③ cạnh "O thắng: 0", "X thắng: 1": đánh giá cả lượt (mạch 3).
- ④ cạnh "chưa biết nước đáp" và "còn ô 6, 9": em đoán lần lượt là *dự báo* và *chọn* (mạch 4). Động từ thứ ba của khối 4 là *đánh giá*, nhưng trên hình không có chỗ nào gắn với nó.
- ⑥ cạnh "X muốn thắng": biểu diễn mục tiêu (mạch 6).
- Khối 7 ghi "lợi tức kỳ vọng · điều kiện áp dụng". Đây là điều kiện để làm gì, gắn với khó khăn nào trong ván cờ: **không rút ra được từ trang chiếu (L01-1-05, L01-1-07)**.

**Vấn đề trung tâm (L01-1-07)**

- **Kể theo hình:** bàn *p* với bốn ô trống 1, 4, 6, 9; X muốn thắng; thẻ ghi "chưa biết cách O chọn"; khung "ví dụ các ván cũ" có ba bàn đã kết thúc (thắng, thua, thắng), mũi tên "kinh nghiệm" chỉ về bàn *p*.
- **Điều em phân biệt được:** biết luật thắng không có nghĩa là biết O sẽ chọn gì. Thông tin về O chỉ đến từ kinh nghiệm.
- **Trả lời thử câu hỏi:** em liệt kê được các ứng viên (bên chọn là X; bên phản hồi là O cùng bàn cờ; kết quả 0/1; kinh nghiệm) nhưng chưa biết gọi tên. Đó đúng là việc của các mạch sau.
- **Chỗ phải đoán:** thẻ "chưa biết cách O chọn" không có huy hiệu. Em phải tự nối nó với "chưa biết nước đáp ④" ở L01-1-06.

### 3. Các công thức chính (L01-1-02)

**Công thức E[Z] = Σ z·Pr(Z = z)**

- *Z* là điểm của ván: thắng 1, khác 0.
- *z* là một mức điểm có thể nhận; Pr(Z = z) là xác suất nhận mức đó.
- Tích z·Pr(Z = z) là phần mức điểm ấy góp vào điểm trung bình; dấu tổng cộng các phần lại.
- Kết quả là điểm trung bình theo xác suất.

**Công thức E[Z | Y = y]**

- Phần gạch chân "| Y = y" nghĩa là chỉ xét những ván đi qua thế đang xét.
- Ván không thắng nhân với 0 nên mất đi; ván thắng nhân với 1 nên giữ nguyên.
- Cộng lại được xác suất thắng trong các ván qua thế đó. Từ trang này em kể lại được: với cách cho điểm 0/1, điểm kỳ vọng bằng xác suất thắng.
- Đến L01-1-06, hai nhãn "O thắng: 0" và "X thắng: 1" cho em thấy lại đúng hai mức điểm của *Z* trên cây.
- **Chỗ phải đoán:**
  - "Thắng" là X thắng hay ai thắng, L01-1-02 không nói. Phải đến khi thấy "O thắng: 0" ở L01-1-06 em mới chắc *Z* đo việc X thắng.
  - "Thế đang xét", "ván", X, O xuất hiện trước khi trò chơi được giới thiệu (L01-1-02).

**Quy ước thời gian: X chọn tại t = 0, 1, …; O đáp trước t + 1**

- Ghép với nhánh dưới của L01-1-06: t = 0, X đi ô 4; O đáp ô 1; t = 1, X đi ô 6 và thắng.
- L01-1-06 không ghi *t*, nên em tự gán. Gán được, không phải đoán.

**Ba ván cũ (L01-1-07):** hai thắng một thua, nhưng trang ghi rõ "ví dụ", nên em không coi 2/3 là xác suất thắng từ *p*. Điều này đúng ý trang.

---

## Đánh giá chung

Lần chỉnh sửa này xử lý tốt điểm yếu nặng nhất của vòng trước: hình L01-1-06 nay đọc được một mình. Có nhãn "X đi ô 4", các ô trống đã mang số, huy hiệu ② đã rời khỏi quân cờ, và hai nhãn kết quả mang điểm 0/1 nối thẳng về *Z* ở L01-1-02. Nhờ đó sinh viên kể lại được trọn hai diễn biến và thấy vì sao cần kỳ vọng.

Còn bốn chỗ phải đoán, xếp theo mức ảnh hưởng:
1. Dòng "hết ván mới biết thắng thua" có phải điều kiện của bài toán tuần tự hay không (L01-1-06).
2. Hình L01-1-06 vẫn nhỏ. Chữ trong hình chỉ khoảng một nửa cỡ chữ thân trang.
3. *Z* đo việc *ai* thắng chưa nói ở L01-1-02.
4. Ba ý "đánh giá", "dự báo trên L01-1-07" và "điều kiện áp dụng" (khối 7) chưa có chỗ neo trên ví dụ.

---

## Đối chiếu với sáu đề xuất ưu tiên lần trước

| # | Đề xuất | Trang | Mức thực hiện | Nhận xét |
|---|---|---|---|---|
| 1 | Bàn đầu tự đọc được: nhãn "X đi ô 4", số ở ô trống, dời ② | L01-1-06 | **Đã làm tốt** (phần nội dung) | Có "X đi ô 4", số 1, 6, 9, ② cạnh "đến phiên X". **Chưa làm:** phóng to hình (vẫn khoảng 23% bề ngang trang). Huy hiệu ② ở điểm phân nhánh vẫn sát mép phải bàn, cạnh ô 6. |
| 2 | Tách điều kiện tuần tự khỏi đặc điểm riêng của ván cờ | L01-1-06 | **Chưa làm** | Ba gạch đầu dòng vẫn ngang hàng; chỉ dòng 2 in đậm. |
| 3 | Ghi điểm 0/1 cạnh kết quả | L01-1-06 | **Đã làm** | "O thắng: 0", "X thắng: 1" gọn, tách riêng khỏi ③. Chỉ còn chưa rõ đó là điểm của X (sửa ở L01-1-02, xem mục 3 bên dưới). |
| 4 | Neo ba việc chọn, đánh giá, dự báo | L01-1-06 | **Làm một phần** | Đã thêm ④ cạnh "chưa biết nước đáp". Chưa có chỗ neo cho *đánh giá*; L01-1-07 chưa nối "chưa biết cách O chọn" với ④. |
| 5 | Câu hỏi trung tâm gợi việc kiểm tra mục tiêu | L01-1-07 | **Chưa làm** | Câu hỏi giữ nguyên. Câu này khớp với tiêu đề L01-7-01, nhưng kết luận L01-7-01 lại có điều kiện ("khi ấy…") mà câu hỏi không gợi tới. |
| 6 | Nhóm chín mục tiêu theo khối nội dung | L01-1-03, L01-1-04 | **Chưa làm** | Vẫn là hai danh sách đánh số liên tục. |

---

## Những điểm còn cần sửa, theo thứ tự ưu tiên

### 1. Tách hai điều kiện tuần tự khỏi đặc điểm "hết ván mới biết"

**L01-1-06, tiêu chí: Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh**

Trang đang đúng 30/30 âm tiết (bốn dòng chữ: 6 + 8 + 6 + 10; nhãn hình đều không quá 5 âm tiết). Vì vậy nên sửa bằng bố cục, không thêm chữ:

- **Ngoặc cho hai dòng đầu.** Đặt một ngoặc mảnh bên phải dòng 1 ("X có thể chọn nhiều lần") và dòng 2 (in đậm), nhãn **"điều kiện tuần tự"**. Nhãn 4 âm tiết nên không tính vào số đếm.
- **Tách dòng 3.** Đặt "Hết ván mới biết thắng thua" thấp hơn, nằm ngoài ngoặc, cuối dòng thêm huy hiệu **③**. Sinh viên sẽ đọc được đây là chuyện của mạch 3 (phần thưởng trễ, L01-3-04), không phải điều kiện của bài toán tuần tự.
- **Giữ phi ví dụ ngay dưới ngoặc.** Khi đó phi ví dụ đối chiếu đúng vào điều kiện nằm trong ngoặc.

Sau khi sửa, sinh viên kể lại được định nghĩa gồm hai ý, một ví dụ, một phi ví dụ bác ý thứ hai, và một đặc điểm của ván cờ để dành cho mạch sau. Điều này cũng khớp với L01-6-08: bài toán chọn lặp lại một bước có thưởng ngay nhưng các lượt độc lập.

### 2. Phóng to hình cây diễn biến

**L01-1-06, tiêu chí: Trực quan hóa**

- **Phóng hình.** Phóng khoảng 1,4 lần: hình chiếm khoảng 35% bề ngang, cao từ dưới tiêu đề tới trên chân trang. Chữ trong hình khi đó gần bằng cỡ chữ thân trang.
- **Dời cột chữ.** Cột chữ bên phải lùi sang, bắt đầu khoảng 40% bề ngang. Dòng dài nhất (dòng in đậm) vẫn vừa trong lề phải. Không đổi chữ, không đổi số âm tiết.
- **Dời ② ở điểm phân nhánh.** Đặt nó xuống dưới, bên phải chấm phân nhánh, cách mép bàn ít nhất một bề rộng ô, để không bị đọc thành nhãn của ô 6.

### 3. Nói rõ *Z* đo việc X thắng, và nói rõ "thế" là thế cờ

**L01-1-02, tiêu chí: Liên kết ví dụ–toán, Mạch dẫn dắt**

- Sửa "Z: thắng 1, khác 0" thành **"Z: X thắng 1, khác 0"**. Trang đang 38 âm tiết, sau khi sửa là 39, dưới trần 40.
- Có thể sửa thêm "các ván qua thế đang xét" thành "các ván qua **thế cờ** đang xét" (thành 40, đúng trần). Sinh viên sẽ biết ngay đang nói về một trò chơi trên bàn cờ trước khi gặp L01-1-06.
- Với ý chính, sửa này khép vòng: L01-1-02 ghi "X thắng 1", L01-1-06 ghi "X thắng: 1 / O thắng: 0", sinh viên không phải đoán điểm đó của ai.

### 4. Nối "chưa biết cách O chọn" với việc dự báo

**L01-1-07, tiêu chí: Từ lý thuyết đến thuật toán**

- Thêm huy hiệu **④** ở cuối thẻ viền đứt "chưa biết cách O chọn". Không tốn âm tiết.
- Như vậy thẻ này gắn với cùng nhu cầu như "chưa biết nước đáp ④" ở L01-1-06. Nó cũng chuẩn bị sẵn cho L01-4-09 ("Tính trước cần luật và cách O chọn") và L01-4-11 ("Mô hình cho sẵn, hoặc học từ kinh nghiệm"): mũi tên "kinh nghiệm" trên chính trang này là nguồn để học mô hình đó.

### 5. Cho câu hỏi trung tâm và khối 7 có chỗ neo

**L01-1-07, L01-1-05, tiêu chí: Từ lý thuyết đến thuật toán (ảnh hưởng nhẹ tới Ý đồ của mạch)**

- Hiện trang có 25 âm tiết, còn chỗ cho 5.
- Có thể viết: **"Câu hỏi: Bài toán Học tăng cường gồm những thành phần nào, khi nào điểm phản ánh đúng mục tiêu?"** Tổng cộng 30 âm tiết, đúng trần. Trang vẫn chỉ có một hộp câu hỏi theo NT11.
- Vế sau gắn với ⑥ ("X muốn thắng"), với khối 7 ("điều kiện áp dụng") và với dòng "Lợi tức kỳ vọng phải xếp chính sách đúng mục tiêu" ở L01-7-01.
- Nếu tác giả muốn giữ câu hỏi khớp đúng tiêu đề L01-7-01 thì nên đổi dòng phụ khối 7 ở L01-1-05 thành một cụm nói rõ điều kiện cho việc gì, ví dụ "khi nào đúng mục tiêu".

### 6. Chỉnh hai trang mục tiêu

**L01-1-03, L01-1-04, tiêu chí: Mạch dẫn dắt**

- **Mục tiêu 8.** "phân biệt hai dạng thất bại" chưa gọi đúng tên thuật ngữ mà bài sẽ dùng. Nên viết: **"Phát biểu giả thuyết phần thưởng; phân biệt thưởng đặt sai với mục tiêu gặp khó."** Cách viết này khớp với L01-6-05, L01-6-06 và L01-7-01. Trang mục tiêu có trần 60 âm tiết, đủ chỗ.
- **Gắn huy hiệu theo nhóm.** Đặt huy hiệu ở lề phải theo từng nhóm, như đề xuất lần trước: ② cho mục tiêu 1–2, ③ cho 3, ④ cho 4–6, ⑤ cho 7, ⑥ cho 8–9. Sinh viên sẽ thấy mục tiêu 6 (mô hình sai) cùng nhóm với 4–5, dù nằm ở trang sau.

### 7. Tinh chỉnh (không bắt buộc)

- **Vẽ phi ví dụ (L01-1-06, Trực quan hóa).** Nếu hình đã được phóng to, dưới dòng phi ví dụ có thể thêm một dải ba ảnh ô sàn nhỏ, dùng lại hình ở L01-2-08. Mỗi ảnh có một thẻ đoán riêng ("sạch", "bẩn"), giữa các ảnh không có mũi tên. Đặt đối diện với cây diễn biến có mũi tên nối các bàn. Như vậy phép so sánh cũng được vẽ, không chỉ nói bằng lời.
- **Neo việc *đánh giá* (L01-1-06, Từ lý thuyết đến thuật toán).** Một ngoặc mảnh, không chữ, gom hai kết quả 0 và 1 về nước "X đi ô 4", kèm ④. Nó gợi rằng muốn biết nước 4 tốt đến đâu thì phải gộp các kết quả, tức là lấy "trung bình theo xác suất" ở L01-1-02. Chỉ nên làm khi hình đã phóng to, để khỏi rối.
- **Tên tiếng Anh ở lần đầu.** "Bài toán quyết định tuần tự" (L01-1-06) và "Học tăng cường" chưa có tên tiếng Anh trên mặt trang mạch 1. Xem câu hỏi 2 cho tác giả.
- **Mô tả hình trong `mach.md`.** Mô tả lớp nền L01-1-06 vẫn ghi "X đánh ô 9 tạo hai đe dọa ở ô 1 và ô 6", lệch với hình hiện tại (X đi ô 4). Đây là lỗi bảo trì, không tính điểm, nhưng sẽ làm sai lệch với người đọc bằng trình đọc màn hình.

---

## Trình tự của mạch

Trình tự là bìa → tiên quyết và quy ước → mục tiêu (hai trang) → nội dung → bài toán (L01-1-06) → vấn đề trung tâm, đúng khung mở đầu của NT-RL-14. Không có chỗ đảo thứ tự. Các chỗ chuyển:

- **L01-1-02 → L01-1-03:** điểm yếu duy nhất. Trang tiên quyết dùng "thế", "ván", X, O trước khi trò chơi xuất hiện, và chưa nói *Z* đo việc X thắng. Sửa theo mục 3.
- **L01-1-05 → L01-1-06 → L01-1-07:** liền mạch nhờ huy hiệu và nhờ chuyển từ "chưa biết nước đáp" sang "chưa biết cách O chọn" cùng nguồn "kinh nghiệm".

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai câu hỏi cần tác giả làm rõ, không tính vào điểm:

1. **NT-RL-13 ("Mục tiêu" 3–5 dòng):** áp cho từng trang hay cho cả bài? Bài đang có 9 mục tiêu trên hai trang. Nếu luật áp cho cả bài, có thể gộp còn 5 mục tiêu, mỗi mục ứng với một khối 2–6 của L01-1-05. Cách này giải phóng được một trang trong khi bài đang ở trần 72, và tự nó giải quyết luôn việc nhóm mục tiêu.
2. **Tên tiếng Anh ở lần đầu khi lần đầu là tiêu đề:** tiêu đề không tính âm tiết, nhưng thêm "(sequential decision problem)" sẽ làm tiêu đề L01-1-06 xuống dòng. Tác giả muốn đặt tên tiếng Anh của "bài toán quyết định tuần tự" và "Học tăng cường" ở đâu trên mặt trang?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L01-1-06 và L01-1-07, sinh viên kể lại được vấn đề (X muốn thắng, không biết O, chỉ có kinh nghiệm), lý do cần mô tả bài toán và đích đến của phần mở đầu. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: khái niệm quyết định tuần tự có ví dụ, phi ví dụ và lý do, nhưng ở L01-1-06 vẫn phải đoán "hết ván mới biết thắng thua" có phải điều kiện hay không. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đúng trình tự và chỗ chuyển 05→06→07 liền mạch, nhưng L01-1-02 dùng "thế", "ván", X/O trước khi có trò chơi, và mục tiêu ở L01-1-03/04 chưa gắn với các khối nội dung. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L01-1-06 nay đọc được một mình, nhưng còn nhỏ (chữ trong hình khoảng một nửa cỡ chữ thân trang) và phi ví dụ chỉ nói bằng lời. |
| Liên kết ví dụ–toán | 9 | Mốc 9: ở L01-1-02 mỗi số hạng có nghĩa, có dòng thay 0 và 1, và L01-1-06 ghi lại đúng hai mức điểm đó trên cây; việc *Z* đo X thắng chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: kết quả "điểm kỳ vọng bằng xác suất thắng" có trực giác (trung bình trên các ván qua một thế) và dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: huy hiệu ②③④⑥ nối phần lớn khó khăn của ván cờ với các mạch, nhưng còn thiếu chỗ neo cho *đánh giá*, cho thẻ "chưa biết cách O chọn" (L01-1-07) và cho khối 7 "điều kiện áp dụng". |
