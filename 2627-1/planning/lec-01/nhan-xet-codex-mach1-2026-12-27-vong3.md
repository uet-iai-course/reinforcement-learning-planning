# Nhận xét của Codex: mạch 1 "Học tăng cường và lập kế hoạch · Bài 01", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 7 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach1-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét sau chỉnh sửa — Bài 01, mạch 1

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở thế cờ \(p\), X muốn thắng nhưng chưa biết O sẽ chọn nước nào, trong khi mỗi quyết định có thể ảnh hưởng đến tình huống về sau. X có thể học từ những ván đã chơi, nhưng phải tìm cách đánh giá các lựa chọn khi chưa biết trước kết quả. Phần mở đầu đi từ kiến thức xác suất cần dùng, mục tiêu và nội dung bài học đến một tình huống quyết định tuần tự, rồi đặt câu hỏi cần những thành phần nào để mô tả bài toán Học tăng cường (L01-1-01 đến L01-1-07).

### 2. Các khái niệm và cách đặt bài toán

Mạch này chưa giới thiệu thuật toán. Em có thể kể lại cách đặt bài toán, diễn biến của ví dụ và những vấn đề cần giải quyết.

#### Quyết định tuần tự — L01-1-06

**Ý tưởng.** Người chơi đưa ra nhiều quyết định, trong đó lựa chọn trước ảnh hưởng đến tình huống mà người chơi sẽ gặp sau đó.

Em đọc hình như sau.

1. Đến phiên X. Muốn thắng thì phải có ba quân thẳng hàng.
2. X đánh vào ô bên trái hàng giữa. Lúc này X chưa biết O sẽ đáp thế nào.
3. Nếu O đánh ô 9, O có ba quân thẳng hàng ở hàng dưới và thắng. X không còn cơ hội chọn tiếp.
4. Nếu O đánh ô 1, X còn hai ô trống là 6 và 9.
5. X chọn ô 6 thì có ba quân thẳng hàng ở hàng giữa và thắng.

Cùng một nước đi ban đầu của X có thể dẫn đến hai kết quả khác nhau. Vì vậy, muốn đánh giá nước đi ấy, em phải quan tâm đến cả những gì xảy ra sau đó.

**Ví dụ.** X đi ô 4, O đi ô 1, X đi ô 6.

**Phi ví dụ.** Trong bài toán phân loại ảnh được nêu trên trang, việc dự đoán một ảnh không làm thay đổi ảnh tiếp theo. Dù phải dự đoán nhiều lần, em vẫn không gặp quan hệ giữa quyết định trước và tình huống sau như trong ván cờ.

So với việc chỉ nhìn một bàn cờ, cây diễn biến giúp em hiểu vì sao cần xét cả tương lai của một lựa chọn.

Em còn hai chỗ chưa chắc chắn.

- **L01-1-06:** Quân X được khoanh ở bàn đầu nằm tại ô số mấy, nếu chỉ nhìn trạng thái cuối của trang này — **không rút ra được từ trang chiếu** một cách trực tiếp. Em xác định được đó là ô 4 khi đối chiếu với cách đánh số trên L01-1-07.
- **L01-1-06:** Nếu kết quả được phản hồi ngay sau mỗi lần chọn thì bài toán có còn là quyết định tuần tự hay không — **không rút ra được từ trang chiếu** một cách chắc chắn. Dòng in đậm giúp em nhận ra đặc điểm quan trọng nhất, nhưng ba gạch đầu dòng vẫn đứng ngang hàng.

#### Học từ kinh nghiệm — L01-1-07

**Ý tưởng.** X có thể sử dụng những ván đã chơi để tìm hiểu cách O hành động và đưa ra quyết định ở thế cờ hiện tại.

Em thấy trên hình:

- X đang đứng trước bốn ô trống 1, 4, 6 và 9.
- X muốn thắng.
- X chưa biết cách O chọn nước.
- Ba ván cũ cho thấy hai lần X thắng và một lần X thua.
- Mũi tên từ các ván cũ về bàn cờ hiện tại cho thấy kinh nghiệm có ích cho quyết định sắp tới.

So với trang trước, em hiểu thêm mục tiêu của người chơi và nguồn thông tin mà người chơi có thể sử dụng.

Em cũng phân biệt được việc biết luật thắng của trò chơi với việc biết đối thủ sẽ hành động thế nào. Em biết ba quân thẳng hàng thì thắng, nhưng chưa biết O sẽ chọn ô nào trong số các ô còn trống.

Cách biến ba ván đã chơi thành một quy tắc chọn nước cụ thể chưa được trình bày. Em hiểu đây là vấn đề được đặt ra để học tiếp.

#### Nhãn trong học có giám sát — L01-1-02 và L01-1-06

Em hiểu nhãn là đầu ra đúng của một mẫu trong học có giám sát. Trong tình huống phân loại ảnh, nhãn cho biết ảnh thuộc loại nào.

Tuy nhiên, điểm thắng thua có phải là nhãn chỉ nước đi đúng hay không, và vì sao — **không rút ra được từ trang chiếu (L01-1-02, L01-1-06)**.

Em biết đây là điều mình cần phân biệt sau khi học bài nhờ mục tiêu số 2 ở L01-1-03.

#### Những bài toán con cần giải quyết — L01-1-03 đến L01-1-07

Từ sơ đồ nội dung và các huy hiệu trên hình, em có thể ghép những khó khăn của X với các phần sắp học.

- **Mạch 2.** X chọn nước, O đáp lại. Cần xác định ai ra quyết định, ai phản hồi và thông tin nào được dùng để học.
- **Mạch 3.** X chỉ biết thắng thua khi ván kết thúc. Cần tìm cách đánh giá cả ván.
- **Mạch 4.** X còn ô 6 và ô 9. Cần có cách chọn nước, đánh giá tình huống và dự báo diễn biến.
- **Mạch 5.** Cần tìm được bốn thành phần tương ứng trong một ứng dụng thực tế.
- **Mạch 6.** X muốn thắng. Cần tìm cách biểu diễn mục tiêu đó.
- **Mạch 7.** Cần biết điều kiện áp dụng của việc đánh giá bằng lợi tức kỳ vọng.

Em nhận ra quan hệ giữa việc muốn thắng và việc tính xác suất thắng. Tuy nhiên, vì sao phải kiểm tra xem cách cho điểm có thực sự biểu diễn đúng mục tiêu hay không — **không rút ra được từ trang chiếu (L01-1-05, L01-1-07)**.

Các thuật ngữ như chính sách tất định, hàm giá trị và mô hình mới được giới thiệu qua mục tiêu và sơ đồ nội dung. Em hiểu đây là những khái niệm sẽ được học ở các mạch tiếp theo.

### 3. Các công thức chính

#### Kỳ vọng — L01-1-02

\[
\mathbb E[Z]=\sum_z z\,\Pr(Z=z)
\]

Em hiểu từng thành phần như sau.

- \(Z\) là đại lượng ghi điểm kết quả ván cờ. Thắng nhận 1, các kết quả khác nhận 0.
- \(z\) là một giá trị điểm có thể nhận được.
- \(\Pr(Z=z)\) là xác suất nhận được mức điểm đó.
- \(z\,\Pr(Z=z)\) là phần đóng góp của mức điểm ấy vào điểm trung bình.
- Dấu tổng có nghĩa là cộng phần đóng góp của tất cả các mức điểm có thể xảy ra.
- \(\mathbb E[Z]\) là điểm trung bình theo xác suất.

Em dùng kết quả này để đánh giá kết quả của nhiều khả năng diễn biến, thay vì chỉ nhìn điểm của một ván cụ thể.

#### Kỳ vọng có điều kiện — L01-1-02

\[
\begin{aligned}
\mathbb E[Z\mid Y=y]
&=0\cdot\Pr(Z=0\mid Y=y)\\
&\quad+1\cdot\Pr(Z=1\mid Y=y)\\
&=\Pr(Z=1\mid Y=y).
\end{aligned}
\]

Em hiểu phép tính bằng lời như sau.

1. Chỉ xét những ván đi qua thế cờ đang quan tâm. Đó là ý nghĩa của điều kiện \(Y=y\).
2. Trong những ván ấy, xét hai khả năng là X không thắng và X thắng.
3. Nhân xác suất không thắng với điểm 0. Phần này không đóng góp vào điểm trung bình.
4. Nhân xác suất thắng với điểm 1. Phần này giữ nguyên xác suất thắng.
5. Cộng hai phần lại, em được xác suất thắng trong các ván đi qua thế cờ đang xét.

**Điều em rút ra được là với cách cho điểm đang dùng, điểm kỳ vọng chính là xác suất thắng.** Vì vậy, xác suất thắng có thể giúp em đánh giá triển vọng của X khi gặp một thế cờ.

Ba ván cũ trên L01-1-07 cho em thấy hai ván thắng trong ba ván minh họa. Xác suất thắng thực sự từ \(p\) có bằng \(2/3\) hay không — **không rút ra được từ trang chiếu (L01-1-02, L01-1-07)**. Em chưa biết cách chọn các ván minh họa và cách hai bên chơi trong những ván khác.

#### Quy ước thời gian — L01-1-02

Em hiểu \(t\) đếm những lần X ra quyết định, bắt đầu từ 0. O đáp sau khi X chọn và trước lần X chọn tiếp theo, nếu ván chưa kết thúc.

Ghép với nhánh dưới L01-1-06, em có thể kể lại:

- Tại \(t=0\), X chọn ô 4.
- O đáp ô 1.
- Tại \(t=1\), X chọn ô 6 và thắng.

Như vậy, một lần O đáp nằm giữa hai lần X ra quyết định.

---

## Đánh giá chung sau chỉnh sửa

**Bản này đã giải quyết được phần lớn những khó khăn quan trọng nhất của lần nhận xét trước.** Đặc biệt, sinh viên hiện có thể tự giải thích vì sao phân loại ảnh độc lập là phi ví dụ, vì sao điểm kỳ vọng bằng xác suất thắng và vì sao X vẫn cần học dù đã biết luật trò chơi.

Ba tiến bộ đáng ghi nhận nhất nằm ở L01-1-02, L01-1-06 và L01-1-07.

- Phép biến đổi xác suất đã có đầy đủ lý do toán học.
- Cây diễn biến đã phân biệt được tình huống trước và sau quyết định thứ hai của X.
- Các huy hiệu đã tạo được liên kết giữa bài toán minh họa và cấu trúc bài học.

Điểm yếu còn lại tập trung vào **khả năng đọc độc lập của hình L01-1-06 và việc nối mục tiêu thắng với câu hỏi về cách biểu diễn mục tiêu ở L01-1-07**.

Tôi chấm theo bảy ảnh đính kèm, dùng `mach.md` để kiểm tra công thức và lượt bấm, đối chiếu với `nhan-xet-truoc.md` và `cac-mach-khac.md`. Tôi không truy cập được trang web trong lần kiểm tra này. Các tài liệu đính kèm đủ để đánh giá bản hiện tại.

Toàn bài có 72 trang theo các tệp được cung cấp. Tất cả đề xuất dưới đây giữ nguyên số trang.

---

## Đối chiếu với bảy đề xuất của lần nhận xét trước

### 1. Làm rõ điều gì khiến bài toán có tính tuần tự

**L01-1-06 — Đã thực hiện tốt.**

Bản mới tiếp thu gần như nguyên vẹn đề xuất về bốn lượt bấm.

- X chọn nhiều lần.
- **Lựa chọn trước ảnh hưởng tình huống sau.**
- Hết ván mới biết thắng thua.
- Phi ví dụ về phân loại ảnh, trong đó dự đoán không làm thay đổi ảnh sau.

Việc in đậm dòng thứ hai rất có giá trị. Sinh viên có một câu ngắn để ghi nhớ đặc trưng của quyết định tuần tự.

Phi ví dụ cũng đã sửa đúng trọng tâm. Lần trước, thời điểm có nhãn dễ khiến sinh viên hiểu rằng mọi bài toán nhận phản hồi ngay đều nằm ngoài quyết định tuần tự. Bản mới đối chiếu trực tiếp tác động của quyết định lên tình huống tiếp theo.

**Phần còn lại:** Dòng về thời điểm biết thắng thua vẫn có cùng cấp trình bày với hai dòng phía trên. Có thể phân biệt rõ hơn tính chất chung và đặc điểm riêng của ván cờ bằng bố cục.

### 2. Tách hai thời điểm trên nhánh O đi ô 1

**L01-1-06 — Đã thực hiện đầy đủ về nội dung, hình còn có thể cải thiện.**

Bản mới đã có:

- Một bàn trung gian sau khi O đi ô 1.
- Hai ô 6 và 9 còn trống, được tô vàng.
- Mũi tên mang nhãn X 6.
- Một bàn kết thúc với ba quân X thẳng hàng.
- Nhãn “hai nhánh minh họa” tại điểm phân nhánh.

Đây là một trong những sửa đổi thành công nhất. Sinh viên không còn phải tự khôi phục thời điểm ô 6 chưa có quân X.

Nhãn “hai nhánh minh họa” cũng giải quyết được nguy cơ hiểu nhầm rằng O chỉ có hai cách đáp hoặc hai nhánh có xác suất bằng nhau. Điều này phù hợp với ba khả năng O đi ô 1, 6 hoặc 9 được trình bày sau ở L01-4-10.

Hạn chế hiện tại là hình chứa nhiều chi tiết trong diện tích khá nhỏ, đặc biệt ở bàn đầu và các huy hiệu.

### 3. Phân biệt luật chơi, cách O chọn nước và thông tin X có

**L01-1-07 — Đã thực hiện rất tốt.**

Thẻ mới ghi “chưa biết cách O chọn” chính xác và dễ hiểu hơn cách viết cũ “luật của O: không có”.

Sinh viên hiện có thể phân biệt ba điều:

- Luật thắng đã biết.
- Đối thủ có những nước đi hợp lệ.
- X chưa biết đối thủ sẽ lựa chọn như thế nào.

Cách trình bày này chuẩn bị tốt cho tình huống ở L01-2-05, khi người phân tích biết O chọn đều còn X chưa biết cách O chọn.

Mũi tên kinh nghiệm và cụm “ví dụ các ván cũ” cũng nên giữ nguyên. Chúng thể hiện đúng vai trò minh họa của ba ván đã chơi.

### 4. Cho sinh viên nhìn thấy phép thay điểm 0 và 1

**L01-1-02 — Đã thực hiện đầy đủ và hiệu quả.**

Dòng mới

\[
0\cdot\Pr(Z=0\mid Y=y)
+1\cdot\Pr(Z=1\mid Y=y)
\]

chính là mắt xích còn thiếu ở lần trước.

Sinh viên có thể nhìn thấy ngay vì sao những ván không thắng không đóng góp vào điểm kỳ vọng và vì sao xác suất thắng được giữ nguyên.

Trang này đã có đủ hai mặt:

- Trực giác về điểm trung bình của những ván đi qua một thế cờ.
- Phép biến đổi chứng minh kết quả bằng cách thay hai mức điểm cụ thể.

Không cần bổ sung một ví dụ tính xác suất khác. Hai mức điểm 0 và 1 đã là dòng thay số phù hợp với ví dụ chung tại thời điểm này.

### 5. Nối trực tiếp các khó khăn của trò chơi với sơ đồ nội dung

**L01-1-05, L01-1-06, L01-1-07 — Đã thực hiện phần lớn, hiệu quả tốt.**

Các huy hiệu tròn xanh đã xuất hiện đúng ở nhiều vị trí được đề xuất.

- ② cạnh X và điểm O đáp.
- ③ cạnh hai kết quả thắng thua.
- ④ cạnh hai ô còn lại.
- ⑥ cạnh mục tiêu X muốn thắng.

Khối 5 trên L01-1-05 cũng đổi thành “tìm bốn thành phần”, giúp sinh viên hiểu nhiệm vụ của phần ứng dụng.

Nhờ vậy, sơ đồ nội dung đã thực sự tham gia giải thích bài toán minh họa. Đây là tiến bộ rõ rệt của tiêu chí **Từ lý thuyết đến thuật toán** theo nghĩa khái niệm.

Còn hai điểm nhỏ:

- Huy hiệu ④ mới làm nổi bật nhu cầu chọn nước. Nhiệm vụ dự báo nước đáp chưa được nối rõ tương đương.
- Huy hiệu số mạch nằm sát các quân cờ dễ bị đọc thành số ô, nhất là ở bàn đầu của L01-1-06.

### 6. Điều chỉnh lời dẫn về mục tiêu ở khối 7 và câu hỏi trung tâm

**L01-1-05, L01-1-07 — Đã thực hiện một phần.**

Khối 7 hiện có đúng ba nội dung được đề xuất:

- Tổng kết.
- Lợi tức kỳ vọng.
- Điều kiện áp dụng.

Cách sửa này chính xác về mặt khái niệm và tạo liên hệ tốt hơn với trang ôn kỳ vọng L01-1-02.

Câu dẫn trên L01-1-07 cũng đã được rút gọn thành “X muốn thắng, chỉ biết O qua kinh nghiệm”.

Tuy nhiên, câu hỏi trung tâm vẫn giữ nguyên:

> **Câu hỏi:** Bài toán của Học tăng cường được mô tả bằng những thành phần nào?

Câu hỏi này phù hợp với phần nhận diện các thành phần, nhưng chưa gợi rõ vấn đề kiểm tra sự phù hợp giữa điểm số và mục tiêu. Đây là nội dung quan trọng ở mạch 6 và trong kết luận L01-7-01.

### 7. Làm rõ cấu trúc hai trang mục tiêu

**L01-1-03, L01-1-04 — Chưa thực hiện.**

Hai trang vẫn là danh sách chín mục tiêu đánh số liên tục, chưa có dấu hiệu phân nhóm theo sáu khối nội dung.

Cách viết từng mục tiêu đã tốt, cụ thể và có thể kiểm tra được. Việc giữ năm mục tiêu ở trang đầu và bốn mục tiêu ở trang sau phù hợp NT-RL-13.

Điểm còn hạn chế là mục tiêu số 6 về hậu quả của mô hình sai bị tách khỏi mục tiêu 4 và 5 về chính sách và giá trị. Người học chưa nhìn ra ngay ba mục tiêu ấy cùng thuộc một nhóm kiến thức.

Đây là đề xuất có mức ưu tiên thấp hơn những chỉnh sửa ở L01-1-06 và L01-1-07.

---

## Những điểm cần sửa, theo thứ tự ưu tiên

### 1. Làm cho thế cờ ban đầu và nước X đi ô 4 tự đọc được

**L01-1-06 — Trực quan hóa, Mạch dẫn dắt, Hiểu trực quan thuật toán**

Đây là vấn đề đáng sửa nhất của bản hiện tại.

Trong ảnh cuối L01-1-06, bàn cờ đầu tiên đã có quân X được khoanh ở hàng giữa. Ngay bên trái quân đó lại có huy hiệu ②. Các ô trống không còn mang số và không có nhãn trực tiếp cho biết X vừa chọn ô 4.

Một sinh viên lần đầu nhìn hình có thể đọc nhầm rằng:

- X vừa chọn ô 2.
- Số 2 là thứ tự nước đi.
- Số 2 là số thứ tự của một bước trong hình.

Phải tới L01-1-07, khi thấy bàn \(p\) với các ô 1, 4, 6, 9 được đánh số, sinh viên mới dễ dàng xác nhận nước đi trên trang trước.

Mô tả trong `mach.md` có lớp nền của bàn \(p\). Điều đó có thể hỗ trợ khi trình chiếu trực tiếp, nhưng ảnh cuối vẫn cần đọc được độc lập.

**Đề xuất hình thay thế trên cùng trang**

Sử dụng thêm khoảng trắng giữa hình và khối chữ để mở rộng cây diễn biến, giữ nguyên cỡ chữ.

- Bàn bên trái giữ các số 1, 6, 9 ở những ô còn trống.
- Quân X ở ô 4 vẫn được khoanh. Ngay phía trên bàn ghi **“X đi ô 4”**.
- Chuyển huy hiệu ② lên cạnh dòng “đến phiên X”, cách xa vị trí quân cờ.
- Giữ điểm phân nhánh với nhãn “hai nhánh minh họa”.
- Nhánh trên giữ O đi ô 9 và hàng thắng 7–8–9.
- Nhánh dưới giữ bàn có hai ô vàng, mũi tên X 6 và bàn thắng 4–5–6.

Phần nhãn bổ sung ngắn, không cần thêm đoạn giải thích hoặc trang mới.

Nếu có thể bố trí lại, nên dành khoảng 40–45% chiều rộng vùng nội dung cho hình. Hiện hình chỉ chiếm khoảng một phần tư chiều rộng trang, trong khi phải truyền đạt bốn bàn cờ và nhiều chú thích.

**Kết quả mong muốn:** Chỉ nhìn ảnh cuối L01-1-06, sinh viên kể được trọn vẹn hai diễn biến từ cùng một nước X đi ô 4.

### 2. Phân biệt đặc trưng của quyết định tuần tự với đặc điểm riêng của ván cờ

**L01-1-06 — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh**

Dòng in đậm và phi ví dụ mới đã giải quyết phần lớn vấn đề của vòng trước.

Tuy nhiên, một sinh viên vẫn có thể chép lại ba gạch đầu dòng như ba điều kiện đồng thời của quyết định tuần tự, trong đó có điều kiện phải đợi đến cuối lượt mới biết kết quả.

Một chi tiết khác là chính nhánh O đi ô 9 cho thấy X có thể chỉ chọn một lần trong một diễn biến cụ thể.

**Đề xuất giữ bốn lượt bấm, thay đổi nhẹ cách nhóm nội dung.**

- ⟨Bấm 1⟩ X có thể chọn nhiều lần.
- ⟨Bấm 2⟩ **Lựa chọn trước ảnh hưởng tình huống sau.**
- ⟨Bấm 3⟩ Cuối ván rõ thắng thua.
- ⟨Bấm 4⟩ Phi ví dụ: Đoán nhãn ảnh không làm đổi ảnh sau.

Hai dòng đầu đặt cùng một nhóm. Dòng thứ ba đặt sát hai kết quả trên cây hoặc căn thành một dòng chú thích riêng dưới nhóm.

Ở lượt bấm thứ hai, làm nổi bật hai ô vàng 6 và 9. Ở lượt thứ ba, làm nổi bật hai đường thắng.

Cách này giúp sinh viên nhận ra:

- Quyết định hiện tại có thể thay đổi tình huống tương lai.
- Trong ví dụ đang xét, kết quả cuối ván còn tạo thêm khó khăn khi đánh giá quyết định trước.
- Việc lặp lại nhiều lần một nhiệm vụ độc lập chưa đủ tạo nên quyết định tuần tự.

Đây cũng là sự chuẩn bị tốt cho phần thưởng trễ ở L01-3-04 và bài toán chọn lặp lại một bước ở L01-6-08.

### 3. Nối trực tiếp ý nghĩa của kỳ vọng với kết quả trên cây diễn biến

**L01-1-02, L01-1-06 — Mạch dẫn dắt, Trực quan hóa**

Phép thay số trên L01-1-02 đã đủ rõ để đạt mốc 9 về liên kết giữa ví dụ và công thức.

Điều còn có thể làm tốt hơn là giúp sinh viên nhớ lại chính phép thay đó khi gặp ván cờ sau ba trang mục tiêu và nội dung.

Hiện tại, L01-1-06 chỉ ghi “O thắng” và “X thắng”. Sinh viên phải tự nhớ rằng đại lượng \(Z\) đã được mã hóa thế nào.

**Đề xuất điều chỉnh hai nhãn kết quả trên hình L01-1-06:**

- Nhánh trên ghi **“O thắng, X được 0”**.
- Nhánh dưới ghi **“X thắng, được 1”**.

Đặt mức điểm ngay cạnh kết quả tương ứng, tách khỏi huy hiệu ③.

Không cần ghi thêm công thức. Không cần bổ sung xác suất cho từng nhánh.

Hình sau sửa sẽ giúp sinh viên nối được ba ý liên tiếp:

- Một nước đầu có thể dẫn đến những kết quả khác nhau.
- Những kết quả ấy được ghi bằng điểm 0 hoặc 1.
- Muốn đánh giá triển vọng thắng thì cần xét trung bình theo xác suất của các kết quả.

Đây là một chỉnh sửa nhỏ nhưng tạo được liên kết xuyên suốt từ L01-1-02 đến L01-1-06, rồi tới phần thưởng và hàm giá trị ở các mạch tiếp theo.

### 4. Làm rõ ba nhiệm vụ chọn, đánh giá và dự báo

**L01-1-05, L01-1-06 — Từ lý thuyết đến thuật toán**

Khối 4 ở sơ đồ nội dung đã ghi rất tốt ba động từ “chọn, đánh giá, dự báo”.

Trong cây diễn biến hiện tại, huy hiệu ④ nằm cạnh “còn ô 6, 9”. Sinh viên dễ nhận ra nhiệm vụ chọn nước, nhưng hai nhiệm vụ còn lại chưa có điểm tựa trực quan tương đương.

Đặc biệt, nhãn “chưa biết nước đáp” là một cơ hội rất tốt để dẫn tới nhu cầu có mô hình.

**Đề xuất hình:**

- Giữ huy hiệu ④ ở bàn trung gian có hai ô vàng.
- Đặt thêm một huy hiệu ④ cạnh dòng “chưa biết nước đáp”, nằm ngoài bàn cờ.
- Khi giới thiệu các khả năng diễn biến, dùng một đường bao mảnh gom hai kết quả 0 và 1 để gợi nhu cầu đánh giá nước đi ban đầu.

Có thể dùng lại ba từ đã xuất hiện trên L01-1-05 làm chú thích ngắn trong hình, nếu bố cục cho phép.

Sinh viên khi ấy có thể tự diễn đạt được ba bài toán con:

- **Chọn:** Ở tình huống hiện tại, X nên chọn ô nào?
- **Đánh giá:** Nếu tiếp tục chơi theo một cách nhất định, triển vọng thắng của X ra sao?
- **Dự báo:** Sau khi X chọn một ô, O có thể đáp thế nào?

Các câu hỏi trên là cách kiểm tra khả năng kể lại của sinh viên, không cần đưa thành ba hộp câu hỏi mới trên trang.

### 5. Gợi được vấn đề biểu diễn mục tiêu ngay trong câu hỏi trung tâm

**L01-1-05, L01-1-07 — Ý đồ của mạch, Từ lý thuyết đến thuật toán**

Huy hiệu ⑥ cạnh “X muốn thắng” đã tạo được liên kết với khối “biểu diễn mục tiêu”. Đây là một cải thiện đáng kể.

Tuy nhiên, sinh viên có thể vẫn nghĩ rằng cứ có một điểm số là đã mô tả được mục tiêu mong muốn. Câu hỏi hiện tại chủ yếu hướng người học tới việc liệt kê thành phần.

Đối chiếu với L01-6-01, L01-6-02 và L01-7-01, bài còn muốn sinh viên nhận ra một vấn đề quan trọng hơn về lựa chọn phần thưởng và điều kiện để lợi tức kỳ vọng phản ánh mục tiêu.

**Đề xuất giữ nguyên hình và một hộp câu hỏi duy nhất theo NT11.**

Câu dẫn có thể giữ như hiện tại:

> X muốn thắng, chỉ biết O qua kinh nghiệm.

Hộp câu hỏi có thể viết:

> **Câu hỏi:** Bài toán Học tăng cường gồm những gì và khi nào điểm phản ánh đúng mục tiêu?

Phần chữ chính vẫn nằm trong trần 30 âm tiết của trang có hình.

Cách viết này đặt ra được hai nhiệm vụ của bài mở đầu:

- Nhận diện những thành phần cần thiết để mô tả bài toán.
- Kiểm tra quan hệ giữa cách cho điểm và mục tiêu muốn đạt.

Không cần đưa đáp án, điều kiện áp dụng hoặc công thức tối ưu hóa lên L01-1-07.

### 6. Phân nhóm chín mục tiêu bằng chính hệ thống huy hiệu đang dùng

**L01-1-03, L01-1-04 — Mạch dẫn dắt, Trực quan hóa**

Đề xuất này của vòng trước vẫn có ích, nhất là khi hệ thống huy hiệu đã được sử dụng ở L01-1-05 đến L01-1-07.

Có thể đặt huy hiệu ở lề phải của từng nhóm mục tiêu, tránh đặt sát số thứ tự ở lề trái.

- **L01-1-03:** ② cho mục tiêu 1–2, ③ cho mục tiêu 3, ④ cho mục tiêu 4–5.
- **L01-1-04:** ④ cho mục tiêu 6, ⑤ cho mục tiêu 7, ⑥ cho mục tiêu 8–9.

Nên dùng một huy hiệu cho mỗi nhóm, kèm nét gom mảnh nếu cần. Không nhất thiết lặp một huy hiệu ở từng dòng.

Điều này giúp sinh viên nhận ra rằng việc viết chính sách thành phân phối, tính giá trị và giải thích hậu quả của mô hình sai cùng thuộc một nhóm nội dung, dù chúng trải trên hai trang.

Giữ nguyên cả chín mục tiêu và hai trang hiện tại.

---

## Đánh giá trình tự và khả năng tự học

### Trình tự của mạch

Trình tự hiện tại phù hợp với NT-RL-14:

**Bìa → Tiên quyết và quy ước → Mục tiêu → Nội dung → Bài toán minh họa → Vấn đề trung tâm.**

Không phát hiện sự đảo thứ tự lớn.

Các chỗ chuyển có chất lượng khác nhau.

- **L01-1-01 → L01-1-02:** Đúng khung mở đầu. Việc ôn kỳ vọng có mục đích rõ khi xét toàn bài.
- **L01-1-02 → L01-1-03:** Phép thay điểm 0 và 1 đã giúp trang tiên quyết có ý nghĩa hơn. Khoảng cách tới ví dụ cờ có thể được xử lý bằng cách nhắc lại hai mức điểm trên L01-1-06.
- **L01-1-03 → L01-1-04 → L01-1-05:** Đúng trình tự, còn thiếu dấu hiệu phân nhóm chín mục tiêu.
- **L01-1-05 → L01-1-06:** Cải thiện rõ nhờ các huy hiệu. Điểm còn vướng là cách nhận biết số ô và số mạch.
- **L01-1-06 → L01-1-07:** Chuyển ý rất tốt từ việc chưa biết nước đáp sang nhu cầu học từ kinh nghiệm.
- **L01-1-07 → mạch 2:** Câu hỏi về thành phần dẫn tự nhiên tới việc xác định ai chọn nước ở thế cờ \(p\).

Một chi tiết nên đồng bộ khi bảo trì tài liệu là mô tả lớp nền của L01-1-06 trong `mach.md` vẫn nhắc tới việc X đánh ô 9 tạo hai đe dọa. Ảnh cuối đang minh họa nước X đi ô 4. Tôi không tính đây là lỗi nội dung trên mặt trang.

### Khả năng tự kể lại sau khi học

So với vòng trước, sinh viên hiện đã có thể tự trả lời khá đầy đủ những câu sau:

1. Vì sao chơi cờ là một bài toán quyết định tuần tự?
2. Vì sao phân loại các ảnh độc lập là phi ví dụ?
3. Vì sao cùng một nước đi có thể dẫn tới thắng hoặc thua?
4. X biết gì và chưa biết gì về O?
5. X có thể sử dụng nguồn kinh nghiệm nào?
6. Vì sao kỳ vọng của điểm thắng 1, khác 0 bằng xác suất thắng?
7. Những khó khăn trong trò chơi sẽ được giải quyết ở những phần nào của bài?

Ba câu còn dễ khiến sinh viên phải nhờ người giảng nối ý là:

1. **L01-1-06:** Nếu mỗi quyết định đều nhận phản hồi ngay, điều gì quyết định bài toán còn có tính tuần tự hay không?
2. **L01-1-05, L01-1-06:** Vì sao cùng một cây diễn biến lại dẫn tới ba nhu cầu khác nhau là chọn, đánh giá và dự báo?
3. **L01-1-05, L01-1-07:** Vì sao đã biết X muốn thắng mà vẫn phải kiểm tra cách biểu diễn mục tiêu bằng điểm số?

Việc phân biệt phần thưởng với nhãn được triển khai trực tiếp tại L01-2-08 và L01-2-09. Đây là khoảng trống có chủ đích của phần mở đầu, tôi không yêu cầu đưa toàn bộ định nghĩa, ví dụ và phi ví dụ của tín hiệu học về mạch 1.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định của học phần.

Tôi không trừ điểm vì bìa thiếu dòng luận điểm, vì giữ hai trang mục tiêu, vì L01-1-07 chưa trả lời câu hỏi trung tâm hoặc vì bài không có thuật toán.

Tôi cũng không yêu cầu tính xác suất thắng từ ba ván minh họa. Việc giữ chúng ở vai trò kinh nghiệm minh họa là phù hợp với thông tin đã được giới thiệu.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 9 | Mốc 9. Sinh viên kể lại được mục tiêu, khó khăn, nguồn kinh nghiệm và đích đến của phần mở đầu từ L01-1-06, L01-1-07. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Phi ví dụ đã đúng và hai diễn biến đã rõ, còn chút mơ hồ về vai trò của phản hồi trễ và nước đầu trên L01-1-06. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Đúng trình tự, các huy hiệu đã nối sơ đồ với ví dụ, còn phải đối chiếu L01-1-07 để xác nhận nước đầu của L01-1-06. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Cây đã tách đúng hai thời điểm, nhưng hình L01-1-06 còn nhỏ và huy hiệu số mạch dễ bị nhầm với số ô. |
| Liên kết ví dụ–toán | 9 | Mốc 9. L01-1-02 đã cho thấy ý nghĩa từng số hạng, điều kiện xét ván và phép thay đầy đủ hai mức điểm 0, 1. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9. Phép rút gọn xác suất ở L01-1-02 và đối chiếu với phi ví dụ ở L01-1-06 đã cung cấp cả trực giác lẫn lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. Huy hiệu đã nối phần lớn khó khăn với bài toán con, còn thiếu liên kết rõ giữa dự báo, đánh giá và việc kiểm tra mục tiêu ở L01-1-05 đến L01-1-07. |
