# Nhận xét của Claude CLI (thay Codex): mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 14 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Giả thuyết phần thưởng và các phần của học phần" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/6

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Đã đọc 14 ảnh trang, `mach.md` và `cac-mach-khac.md`. Báo cáo dưới đây chỉ nhận xét mạch 6.

---

# Mạch 6: Giả thuyết phần thưởng và các phần của học phần

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mục tiêu do con người nói bằng lời, nhưng tác tử chỉ nhận được các con số (L01-6-01). Mạch này hỏi khi nào có thể thay một mục tiêu bằng lời bằng việc "làm lớn nhất lợi tức kỳ vọng". Mạch đi qua bốn bước:
- cho thấy cách mã hóa kết quả là một phần của đề bài: ở thế cờ p′, đổi mã hóa thì nước tốt nhất đổi theo (L01-6-03, L01-6-04);
- phân biệt hai cách thất bại: thưởng đặt sai thì sửa được (L01-6-05), còn có mục tiêu mà không phần thưởng nào biểu diễn được (L01-6-06);
- rút ra các hệ quả H1–H7 khi chấp nhận giả thuyết;
- nối mỗi hệ quả với một phần I–VII của học phần (L01-6-07 → L01-6-09).

Lý do cần mạch này thì đọc được trên trang: cả học phần dựa trên tối đa lợi tức kỳ vọng. Còn một chỗ không tự kể lại được: **vì sao H2, H4, H6 là "hệ quả của giả thuyết"** chứ không chỉ là các tình huống được liệt kê. Chỗ này **không rút ra được từ trang chiếu (L01-6-07)**. Hình chỉ có cột "vì", không nối mỗi hàng với một thành phần của công thức ở L01-6-01.

### 2. Các khái niệm (bài không có thuật toán, nên kể theo định nghĩa, ví dụ, phi ví dụ, và câu hỏi mà khái niệm dẫn tới)

**a. Giả thuyết phần thưởng (L01-6-01, L01-6-02)**
- *Định nghĩa:* mọi mục tiêu đều có thể hiểu là làm lớn nhất kỳ vọng của tổng phần thưởng. Muốn biết nó đúng với một mục tiêu không thì tìm một phần thưởng xếp các chính sách theo đúng thứ tự mà mục tiêu xếp.
- *Ví dụ:* thoát mê cung nhanh nhất, thưởng −1 mỗi bước. Sinh viên phải **tự suy** rằng lợi tức bằng −(số bước), nên lợi tức lớn hơn thì số bước ít hơn. Trang không có cột lợi tức để thấy việc "xếp đúng" (L01-6-02).
- *Phi ví dụ:* "an toàn trước, nhanh sau" (L01-6-06), vì "đủ nhanh bù được phạt". Đọc thì nhắc lại được, nhưng chỉ hiểu được nếu tự nghĩ ra rằng mọi mức phạt hữu hạn đều bị bù được.
- *Dẫn tới:* cả sơ đồ hệ quả ở L01-6-07.

**b. Mã hóa kết quả (L01-6-03, L01-6-04)**
- *Định nghĩa:* chọn bộ số (thắng, hòa, thua) = (1, 0, r_l).
- *Ví dụ:* ở p′, với r_l = 0 thì chọn ô 6 (nước liều). Với r_l = −1 thì chọn ô 4 (nước chặn).
- *Phi ví dụ:* trang không có. Sinh viên tự ghép với L01-6-05.
- *Chỗ không kể được:*
  - **p′ là thế cờ nào, đến phiên ai, vì sao có đúng bốn nước: không rút ra được từ trang chiếu (L01-6-03).** Hình chỉ vẽ "p′ sau X 6". Phải tự xóa quân X ở ô 6 và đối chiếu với bảng ở L01-6-04 mới biết p′ có X ở ô 3, 5 và O ở ô 1, 2, 7.
  - Vì sao đổi sang π_u, trong khi ở L01-4-09 X chơi tiếp theo π_w: không có trên trang.
  - Bộ ba ở hàng 4, 8 và 9 **không có đường tính (L01-6-04)**. Chỉ hàng 6 được tính bằng cây.

**c. Phần thưởng đặt sai, khai thác kẽ hở (L01-6-05)**
- *Định nghĩa:* mục tiêu đã rõ nhưng con số thưởng chọn sai. Điểm tăng mà kết quả thật kém. Giữ nguyên trạng thái, chỉ đổi thưởng là sửa được.
- *Ví dụ:* cờ vua thưởng ăn quân nên ăn quân mà thua ván. Cách sửa là thưởng theo kết quả.
- *CoastRunners:* **vì sao chạy vòng thì được điểm: không rút ra được từ trang chiếu (L01-6-05).** Ba biểu tượng tròn trên vòng không có nhãn. Phải biết trước rằng các mục tiêu tính điểm xuất hiện lại.
- *Phân biệt với b:* tự ghép được (b thì cả hai cách hợp lệ cho hai mục tiêu khác nhau, c thì sai so với mục tiêu đã cho). Nhưng trang không đặt hai ý cạnh nhau.

**d. Mục tiêu giả thuyết gặp khó (L01-6-06)**
- *Định nghĩa:* giữ nguyên trạng thái thì không phần thưởng nào đủ.
- *Hàng 2 và 4 (dao động, giữ hướng):* kể được nhờ hình hai lịch sử: cùng ô, cùng nước đi, nhưng hướng trước khác nhau. Cách vượt là ghi hướng trước vào trạng thái.
- *Hàng 3 ("trộn chính sách đảo thứ tự"):* **không rút ra được từ trang chiếu (L01-6-06).**
- *Ô tô vàng:* không có chú giải nói ô vàng là "sửa bằng cách mở rộng trạng thái", khác với hai hàng phải đổi mục tiêu hay thêm ràng buộc.

**e. Hệ quả H1–H7 (L01-6-07)**
- Đọc được từng hàng theo chuỗi vì → H → nên hỏi.
- "Gán công" xuất hiện mà **chưa được định nghĩa (L01-6-07)**. Phải đoán từ "thưởng trễ".
- Hai biểu tượng ●● và ✓ ở hàng H7 **không đọc được thành "nhiều tác tử" và "người chấm" (L01-6-07)**.
- Ô màu trắng (H1, H4, H5, H7) không có trong chú giải.

**f. Bài toán chọn lặp lại một bước, multi-armed bandit (L01-6-08)**
- *Kể lại đủ:*
  - Định nghĩa: mỗi lượt chọn một lần trong cùng tình huống; mỗi hành động có phân phối thưởng cố định nhưng chưa biết.
  - Ví dụ: ba quảng cáo, nhấp được 1, không nhấp được 0, giá trị là xác suất nhấp.
  - Phi ví dụ: InstructGPT, vì câu lệnh thay đổi nên không cùng tình huống.
  - Tính chất: thưởng đến ngay nên không cần gán công, nhưng vẫn phải thăm dò.
- *Khác bài toán cờ:* chỉ có một lần chọn và không có thưởng trễ.
- **Vì sao bandit xuất hiện ở đây, và nó thuộc phần nào trong I–VII: không rút ra được từ trang chiếu (L01-6-08, L01-6-09).**

**g. Bảy phần của học phần (L01-6-09)**
- Mỗi H mở một phần. Kể lại được.

### 3. Các công thức

**E_π[R_1 + ⋯ + R_T] (L01-6-01)**
- (3) R_t là số môi trường trả sau mỗi chuyển.
- (2) Cộng các R_t tới hết lượt T được lợi tức. Phải tự nhớ từ mạch 3 rằng đây là G_0; trang không ghi.
- (1) Lấy trung bình trên mọi ván có thể xảy ra khi X theo π. Trang chỉ ghi "dưới π", không nhắc O cũng ngẫu nhiên.
- Làm gì với kết quả: so sánh các chính sách. "Làm lớn nhất" là theo π, nhưng phải đoán vì không có max_π.

**P_w + r_l P_l (L01-6-03)**
- P_w là xác suất X thắng, P_l là xác suất thua. Trang không gọi tên hai ký hiệu này; chỉ đoán được qua cây và chữ w, l.
- **Vì sao kỳ vọng của lợi tức lại bằng 1·P_w + 0·P_hòa + r_l·P_l: không rút ra được từ trang chiếu (L01-6-03).** Thiếu đúng dòng nối với công thức ở L01-6-01.

**P_w = 1/3 + 1/3·1/2 = 1/2 (L01-6-03)**
- Mỗi số hạng là tích các xác suất dọc một đường dẫn tới "X thắng": nhánh O 8, và nhánh O 9 rồi X 4. Cộng các đường lại. Kể lại được từ cây.
- P_l tính tương tự.

**1/2 + 0·1/2 = 1/2 và 1/2 − 1/2 = 0 (L01-6-04)**
- Thay số cho nước 6 ở hai cách mã hóa. Kể lại được.
- Các hàng 4, 8, 9 không có đường tính, như đã nói ở 2b.

**E_π[G_0] đổi theo π (L01-6-07, hàng H5)**
- Kỳ vọng phụ thuộc π, nên có thể chỉnh thẳng π để tăng kỳ vọng. Kể lại được.

**R_{t+1} = 1, giá trị bằng 0 (L01-6-13)**
- Kể lại được: G_T = 0 đã học ở mạch 3.

*Đã kiểm lại bằng tay:* cả bốn bộ (thắng, hòa, thua) ở L01-6-04 với X theo π_u và O chọn đều đều đúng: 4 → (1/3, 2/3, 0); 6 → (1/2, 0, 1/2); 8 → (0, 1/3, 2/3); 9 → (1/6, 1/3, 1/2). Cột r_l = −1 cũng đúng. Thế cờ p″ hợp lệ, và A(p″) = {2, 6, 8}.

---

## Điểm mạnh

- **L01-6-03 và L01-6-04 là phần hay nhất của mạch.** Cùng một thế cờ, cùng các xác suất, chỉ đổi r_l thì nước tốt nhất đổi từ ô 6 sang ô 4. Sinh viên thấy tận mắt rằng phần thưởng là một phần của đề bài. Cây tô hai màu đường thắng và đường thua giúp cộng xác suất mà không cần chữ.
- **Hai dạng thất bại có câu khóa đối xứng:** "Đặt sai: giữ trạng thái, đổi thưởng là sửa được" (L01-6-05) và "Giữ trạng thái: không thưởng nào đủ" (L01-6-06). Câu hỏi ở L01-6-10 kiểm đúng sự phân biệt này.
- **L01-6-09 làm tốt tiêu chí "từ khái niệm đến bài toán con":** mỗi hệ quả có một câu hỏi và một phần của học phần.
- **L01-6-08 có đủ khung GC-RL-23:** định nghĩa, ví dụ, phi ví dụ có lý do, và hai tính chất suy ra từ định nghĩa.

---

## Vấn đề và đề xuất (xếp theo mức ưu tiên)

> **Ràng buộc trang:** đếm trong hai tệp, deck hiện có 7 + 14 + 11 + 16 + 4 + 14 + 6 = **72 trang, đúng trần**. Mọi đề xuất dưới đây hoặc sửa tại chỗ, hoặc đi kèm trang được gộp.

### 1. L01-6-03: p′ không được giới thiệu, và thiếu dòng nối E_π[G_0] với P_w + r_l P_l
*Tiêu chí: Liên kết ví dụ–toán, Hiểu trực quan.*
- **Hình:** thêm một bàn p′ nhỏ ở bên trái: X ở ô 3, 5; O ở ô 1, 2, 7; bốn ô 4, 6, 8, 9 trống và mang số; nhãn "đến phiên X"; đường 1–4–7 nét đứt màu xanh nhạt với nhãn "O dọa". Một mũi tên "X 6" dẫn tới bàn hiện có. Bây giờ đường 1–4–7 vẽ thành vạch mảnh xuyên qua quân O, trông giống ký tự Φ. Nên vẽ nó lệch khỏi tâm quân cờ.
- **Công thức:** gộp P_w và P_l vào một dòng hiển thị, như cách L01-6-04 đã làm. Dòng hiển thị còn trống thì viết:
  E_π[G_0] = 1·P_w + 0·P_hòa + r_l·P_l,
  với ngoặc dưới ghi (thắng), (hòa), (thua). Trang vẫn chỉ có 2 dòng hiển thị, và dòng hiển thị không tính âm tiết.
- **Chữ:** "“Chơi tốt” có hai cách hiểu." đổi thành "“Chơi tốt”: chỉ tính thắng, hay còn tránh thua." Hai cách hiểu được nói ra ngay trên trang, số âm tiết gần như không đổi.

### 2. L01-6-06: hàng "trộn chính sách đảo thứ tự" không tự hiểu được; hai hàng 2 và 4 trùng ý; ô vàng không có chú giải
*Tiêu chí: Cân bằng trực giác–chứng minh, Hiểu trực quan, Trực quan hóa.*

Có thể giải thích hàng này bằng chính các số của p′. Đây là một lần dùng lại ví dụ chung, được phép theo TB25.
- Lấy mục tiêu "thắng nhiều nhất, với xác suất thua ≤ 1/4".
  - Trong bốn nước thuần, chỉ ô 4 thỏa ràng buộc, với P_w = 1/3.
  - Trộn ô 4 và ô 6, mỗi nước xác suất 1/2: P_l = 1/4 (vẫn thỏa), P_w = 1/6 + 1/4 = 5/12, lớn hơn 1/3.
  - Vậy mục tiêu xếp chính sách trộn **cao hơn hẳn** cả hai nước thuần.
- Với mọi mã hóa (r_w, r_d, r_l), lợi tức kỳ vọng của chính sách trộn bằng trung bình của hai nước thuần. Nên nó không bao giờ cao hơn hẳn cả hai. Do đó không phần thưởng nào xếp đúng như mục tiêu.
- **Hình đề xuất:** mặt phẳng có trục ngang P_l, trục dọc P_w; bốn chấm 4 (0; 1/3), 6 (1/2; 1/2), 8 (2/3; 0), 9 (1/2; 1/6); vạch đứng nét đứt tại P_l = 1/4, nhãn "ngưỡng"; đoạn thẳng nối 4 với 6, trung điểm (1/4; 5/12) tô vàng, nhãn "trộn ½–½: tốt nhất". Một đường đồng mức xiên mảnh, nhãn "P_w + r_l P_l: đỉnh luôn ở đầu đoạn".
- **Chỗ đặt hình** (chọn một):
  - (i) thay hình "hướng trước", rồi gộp hàng 2 và 4 thành một hàng: "phụ thuộc lịch sử (dao động, giữ hướng) | thưởng chỉ thấy chuyển hiện tại | ghi vào trạng thái";
  - (ii) dùng trang được giải phóng ở đề xuất 3 làm trang "Ví dụ: ràng buộc thua ở p′ cần chính sách trộn".

  Cách (ii) còn nối lại với ý của mạch 4 rằng chính sách tất định là trường hợp con của chính sách ngẫu nhiên.
- **Chú giải màu:** ô vàng nghĩa là "mở rộng trạng thái thì giả thuyết lại dùng được"; ô nghiêng nghĩa là "phải đổi mục tiêu hay thêm ràng buộc".

### 3. L01-6-07, L01-6-08, L01-6-09: hai trang gần trùng nhau, bandit chen giữa không có lý do, hệ quả chưa neo vào công thức
*Tiêu chí: Mạch dẫn dắt, Từ lý thuyết đến thuật toán, Trực quan hóa.*
- **Gộp L01-6-07 và L01-6-09** thành một trang: cột "phần" hiện ở lượt bấm cuối. Gộp xong tiết kiệm một trang (dùng cho đề xuất 2 (ii)).
- **Neo vào công thức:** đặt công thức E_π[R_1 + ⋯ + R_T] lên đầu sơ đồ, với ba ngoặc màu.
  - Ngoặc "tổng tới T" nối với H1.
  - Ngoặc "E, phản hồi của môi trường" nối với H2, H3, H6 (biết, không biết hay học được phản hồi).
  - Ngoặc "π, chọn trong rất nhiều chính sách" nối với H4, H5.
  - Riêng H7 tách ra, nhãn "khi tiền đề vỡ: môi trường đổi, thưởng không cho sẵn".

  Viền mỗi hàng H theo màu ngoặc tương ứng. Như vậy "hệ quả của giả thuyết" có nghĩa thấy được, không cần thêm chữ.
- **Chú giải màu:** thêm mục "trắng: cả hai cách" cho các ô trắng. Ở hàng H7, thay ●● và ✓ bằng nhãn chữ ngắn "đối thủ học", "người chấm".
- **Đặt L01-6-08 ngay sau trang đã gộp**, như một cú phóng to vào H3/III:
  - Trên trang bandit, vẽ lại ô H3 với hai ô con "gán công (credit assignment)" và "thăm dò–khai thác (exploration–exploitation)". Ô "gán công" mờ đi, nhãn "thưởng ngay: không cần". Ô "thăm dò" giữ nguyên.
  - Hai thuật ngữ được định nghĩa ở đây bằng chính sự có hay vắng của chúng. Trên sơ đồ hệ quả có thể bỏ hai ô con, giảm tải cho trang có trần 30.
  - Ghi tên tiếng Anh ở lần đầu theo luật văn phong.
- **Gắn bandit vào ví dụ chung:** thêm một dòng "Ví dụ. Ở p′, X chỉ chọn nước đầu: bốn nước là bốn tay; trung bình thưởng là cột r_l của bảng, X chưa biết." Dòng này thay nhãn "không dùng hồ sơ" và "các lượt độc lập". Ví dụ quảng cáo vẫn giữ một hình kết quả.
- **Từ ngữ:** thống nhất "mẫu" thành "quảng cáo" (hiện đang dùng lẫn "mẫu", "hành động", "quảng cáo").

### 4. L01-6-05: ví dụ đặt sai không dùng ví dụ chung; CoastRunners thiếu nguồn và thiếu lý do
*Tiêu chí: Liên kết ví dụ–toán, Mạch dẫn dắt.*
- **Thay hàng cờ vua bằng hàng p′**, dùng lại số đã có:
  "p′, mục tiêu tránh thua → thưởng (1, 0, 0) → chọn ô 6, thua 1/2".
  Nhánh sửa: "(1, 0, −1) → ô 4, thua 0".
  Hàng này cho thấy ngay rằng (1, 0, 0) hợp lệ với mục tiêu này nhưng là đặt sai với mục tiêu kia. Nó nối thẳng L01-6-04 với khái niệm đặt sai. Cờ vua vẫn còn ở L01-6-10(a), và khi đó trở thành câu vận dụng sang tình huống mới.
- **CoastRunners:**
  - thêm nhãn cạnh vòng tròn: "mục tiêu điểm hiện lại";
  - thêm dòng nguồn (Clark và Amodei, 2016), theo yêu cầu ứng dụng thực tế phải có nguồn.

### 5. L01-6-04: hàng quyết định (ô 4) không có đường tính
*Tiêu chí: Liên kết ví dụ–toán.*
- Trang mới có 1 dòng hiển thị. Thêm dòng thứ hai cho nước 4, với ngoặc dưới như ở L01-6-03:
  P_w(4) = ⅓·½ (O 8) + ⅓·½ (O 9) = ⅓, và P_l(4) = 0 vì ô 4 đã chặn đường 1–4–7.
- Ghi rõ thứ tự trong tiêu đề cột: "(thắng, hòa, thua)".
- Hàng 8 và 9 có thể để ghi chú, không trừ điểm.

### 6. L01-6-01, L01-6-02: chưa thấy việc "xếp chính sách"
*Tiêu chí: Hiểu trực quan, Liên kết ví dụ–toán.*
- **L01-6-01:** đổi dòng hiển thị thành max_π E_π[R_1 + ⋯ + R_T] = max_π E_π[G_0]. Không tốn âm tiết. Câu "Kiểm riêng từng mục tiêu." đổi thành "Giả thuyết không tự đúng: kiểm cho từng mục tiêu." Trang đang sát trần 40, nên đây là đổi chứ không thêm.
- **L01-6-02:**
  - Bỏ hàng "robot đi xa nhất" (trùng kiểu với hàng nhặt lon), thay bằng cột "Lợi tức": "−số bước", "số lon", "P_w".
  - Mục tiêu và lợi tức nằm cạnh nhau, nên thấy ngay "xếp đúng".
  - Nhãn "Kiểm:" không có trong danh sách nhãn được phép. Đổi thành một câu thường: "Giả thuyết đúng khi lợi tức kỳ vọng xếp chính sách như mục tiêu."
- *Tùy chọn (hình chung cho cả ba trang):* hai thang đứng, "thang mục tiêu" và "thang E_π[G_0]", có các chấm π nối bằng đường thẳng.
  - L01-6-02: các đường song song (áp dụng được).
  - L01-6-05: các đường cắt nhau, đổi thưởng thì gỡ được.
  - L01-6-06: các đường cắt nhau với mọi thưởng.

  Nếu dùng, cần cắt chữ ở L01-6-05 vì trang có hình có trần 30.

### 7. L01-6-11: tiêu đề "các cải tiến khác" không nói khác so với cái gì
*Tiêu chí: Mạch dẫn dắt.*
- Đổi tên thành "Bài tập: cải tiến người chơi X học bảng".
- Thêm "Nhắc lại: bảng xác suất thắng là ước lượng giá trị".
- Nối "hòa xấu như thua" với mã hóa (1, 0, 0) để bài tập dùng lại khái niệm của mạch.

### 8. L01-6-12, L01-6-13: bài tập tổng hợp không kiểm nội dung của mạch 6
*Tiêu chí: Từ lý thuyết đến thuật toán (nhẹ).*
- Gộp hai gạch đầu dòng của câu (c) làm một để vẫn ≤ 4 mục.
- Thêm câu (d): "Đổi sang (1, 0, −1): nước tốt nhất ở p″ có đổi không?"
  Lời giải: không đổi. X 6 thắng ngay nên P_l = 0, mọi mã hóa đều chọn ô 6. Đối lập với p′, chỉ ở đó mã hóa mới quyết định nước đi, vì các nước đánh đổi giữa thắng và nguy cơ thua.

### 9. Văn phong và luật
- **L01-6-02:** nhãn "Kiểm:" ngoài danh sách được phép (xem đề xuất 6).
- **L01-6-07:** "gán công" và "thăm dò, khai thác" thiếu tên tiếng Anh ở lần đầu (xem đề xuất 3).
- **L01-6-07, L01-6-09:** cột "nên hỏi" lại ghi các mệnh lệnh ("định lại lợi tức", "tính cách chơi"). Nên đổi tên cột thành "việc cần làm" cho khớp nội dung.
- **L01-6-07:** trang mang khoảng 7 phần tử mới (H1–H7, gán công, thăm dò). Theo luật mới nhất mỗi trang ≤ 1 phần tử mới; nếu không coi cả sơ đồ là một phần tử thì trang này vượt. Đề xuất 3 chuyển hai thuật ngữ sang trang bandit và giảm được tải.

---

## Về trình tự (Mạch dẫn dắt)

Trình tự khung GC-RL-23 nhìn chung được giữ: định nghĩa (6-01) → ví dụ (6-02 đến 6-04) → liên hệ thực tế và dạng thất bại (6-05) → phi ví dụ (6-06) → hệ quả (6-07) → phân loại theo phần (6-09) → Câu hỏi → Bài tập. Có ba điểm trừ:
- **L01-6-08 chen giữa hai trang sơ đồ** mà không có câu chuyển nêu lý do.
- **L01-6-09 lặp gần nguyên L01-6-07.**
- **Không có trang nào đặt "phân loại" ba trường hợp cạnh nhau** (áp dụng được, đặt sai, gặp khó), dù mục tiêu L01-1-04 yêu cầu "phân biệt hai dạng thất bại".

---

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Các đề xuất trên giữ deck ở trần 72: gộp 6-07 với 6-09 giải phóng một trang, có thể dùng cho trang chính sách trộn ở p′.
- Đường tính của hàng 8 và 9 ở L01-6-04 sẽ cần thêm cây, tức thêm trang hoặc vượt trần âm tiết, nên đề xuất để ở ghi chú bài giảng. Không trừ điểm vì chỗ này. Tác giả có muốn đặt nó thành bài tập nhỏ trong tệp bài tập không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: lý do có ngay ở L01-6-01 ("mục tiêu bằng lời; tác tử nhận số"), nhưng muốn kể vì sao H1–H7 là hệ quả của giả thuyết thì cần kiến thức ngoài trang (L01-6-07). |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: phần lớn khái niệm có định nghĩa, ví dụ và phi ví dụ (bandit rất tốt), nhưng hàng "trộn chính sách" ở 6-06 cần người giảng, còn p′, "gán công" và biểu tượng H7 phải đoán. |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: từ 6-01 đến 6-06 mỗi trang đẩy câu hỏi thêm một bước, nhưng bandit ở 6-08 chuyển vào thiếu lý do và 6-09 lặp gần nguyên 6-07. |
| Trực quan hóa | 8 | Mốc 8: cây ở 6-03 và sơ đồ ở 6-05 mang ý chính, nhưng việc "xếp chính sách" (6-02) và lý do thất bại ở 6-06 vẫn chỉ viết bằng chữ, còn hình ở 6-06 minh họa hàng ít quan trọng nhất. |
| Liên kết ví dụ–toán | 8 | Mốc 8: các số ở p′ nối với cây và bảng, nhưng thiếu dòng E_π[G_0] = 1·P_w + 0·P_hòa + r_l·P_l, P_w và P_l chưa được gọi tên, và hàng quyết định (ô 4) không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa 7 và 8: kết quả "đổi mã hóa thì đổi nước" có cả trực giác lẫn phép tính, nhưng kết quả "có mục tiêu không phần thưởng nào biểu diễn được" chỉ có cụm từ, không có lý do dựng trên ví dụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mỗi hệ quả dẫn tới một câu hỏi và một phần (6-09), nhưng chưa thấy H nào sinh ra từ thành phần nào của công thức, và bandit chưa có chỗ trên sơ đồ các phần. |
