# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 16 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, hàm giá trị và mô hình" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/4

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Mạch 4 «Chính sách, hàm giá trị và mô hình»: nhận xét từ góc nhìn sinh viên

## Kể lại như sinh viên

**1. Ý đồ của mạch.** X phải chọn nước trước khi biết lợi tức, vì lợi tức chỉ biết khi hết ván. Vì vậy X cần một quy tắc chọn ở mọi thế cờ, gọi là chính sách (L01-4-01). Cùng một thế cờ q, các chính sách khác nhau cho xác suất thắng khác nhau, nên cần một con số đo thế cờ tốt đến đâu dưới một chính sách: đó là giá trị (L01-4-05). Muốn tính trước kỳ vọng của từng nước ở p, X phải biết luật một bước và cách O chọn: đó là mô hình (L01-4-09). Mô hình sai có thể làm X chọn kém hơn. Hệ thống thật khác nhau ở chỗ có mô hình hay không.

Có hai chỗ tôi không rút ra được từ trang chiếu:
- Ba thành phần cùng nằm trong tác tử, nhưng mặt trang chỉ vẽ dở. Khối tác tử có ô π ở L01-4-01, thêm ô v ở L01-4-05, còn ô mô hình không bao giờ được vẽ vào khối tác tử ở L01-4-10.
- Mục đích cuối là so chính sách bằng giá trị để chọn nước tốt hơn. Ý này không có câu nào trên mặt trang (L01-4-07, L01-4-09).

**2. Các "phương pháp" của mạch.** Bài không có thuật toán. Có ba thủ tục tính:

- **Tính giá trị bằng liệt kê cây (L01-4-07).** Ý tưởng: giá trị là trung bình lợi tức các nhánh, mỗi nhánh nhân với xác suất chính sách đi vào nhánh đó. Từ q có hai nhánh. X đánh ô 6 thì thắng, G = 1. X đánh ô 9 thì O buộc đánh ô 6, hòa, G = 0. Với π_u, mỗi nhánh có xác suất ½, nên giá trị là ½. Với π_w và π_d, nhánh thắng có xác suất 1, nên giá trị là 1. Thủ tục này trả lời được câu "q tốt đến đâu", vì nó gộp mọi diễn biến thành một số. Giới hạn: cây lớn thì phải ước lượng.
- **Tính kỳ vọng sau từng nước (L01-4-09).** Ý tưởng: cố định nước đầu của X, lấy trung bình theo cách O đáp. Ở p, mỗi nước X có ba cách O đáp, mỗi cách xác suất ⅓, sau đó X chơi tiếp theo π_w. Kết quả là ⅓, ⅔, ⅔, 1. Khác L01-4-07 ở chỗ nguồn ngẫu nhiên là O chứ không phải π.
  - Không rút ra được từ trang chiếu (L01-4-09): tính bốn số này để làm gì. Trang không nói X sẽ chọn ô 9 vì có kỳ vọng lớn nhất.
- **Lập kế hoạch với mô hình (L01-4-12).** Với mỗi nước của X, dùng mô hình đoán O đáp thế nào, đi tiếp đến hết ván, rồi so các kỳ vọng. Mô hình sai cho rằng O luôn đánh ô nhỏ nhất, nên cả bốn nước đều có kỳ vọng 1. Khi hòa, X chọn ô 1, nhưng giá trị thật của ô 1 chỉ là ⅔, trong khi ô 9 là 1.
  - Không rút ra được từ trang chiếu (L01-4-12): quy tắc "chọn nước có kỳ vọng lớn nhất, bằng nhau thì lấy ô nhỏ". Tôi chỉ đoán ra từ hai nhãn "bằng nhau: chọn ô 1" và "tốt nhất trước O thật".
  - Tiêu đề cột "theo ô" khó hiểu; ý định có lẽ là "mô hình sai".

**3. Các công thức chính.**

- **Ràng buộc của chính sách (L01-4-02).**
  - Vế π(a|s) ≥ 0 với mọi a ∈ 𝒜(s): xác suất chọn mỗi nước hợp lệ không âm.
  - Vế tổng bằng 1: các xác suất này cộng lại đủ một.
  - L01-4-03 thử lại trên ví dụ: 0,6 + 0,6 = 1,2 vi phạm vế tổng; "đánh ô 5" vi phạm 𝒜(s).
  - Không rút ra được từ trang chiếu (L01-4-02): 𝒜(s) chưa được gọi tên là "tập nước hợp lệ ở s". Tôi chỉ đoán được qua gạch đầu dòng thứ hai.
- **Chính sách tất định (L01-4-04).** Xác suất bằng 1 ở đúng một nước, 0 ở các nước còn lại. Bảng ở q và p cho thấy π_w chỉ tất định ở q.
  - Không rút ra được từ trang chiếu (L01-4-04): vì sao π_d tất định ở mọi thế cờ. Lý do là luật "ô nhỏ trước" luôn chỉ ra một ô, nhưng trang không nói.
- **Giá trị (L01-4-06).** v_π(s) = 𝔼_π[G_t | S_t = s].
  - Số hạng (1), 𝔼_π: trung bình theo xác suất.
  - Số hạng (2), G_t: lợi tức.
  - Số hạng (3), S_t = s: bắt đầu từ s.
  - Dòng thay số có ở L01-4-07: ½·1 + ½·0.
  - Không rút ra được trọn vẹn từ trang chiếu (L01-4-06, L01-4-07, L01-4-09): trung bình lấy theo xác suất của những ai. Có hai nguồn: π (ở q, vì O chỉ còn một ô) và σ của O (ở p). Hai nguồn này chưa được đặt cạnh nhau ở đâu.
- **Mô hình (L01-4-10).** Đầu vào (S_t, A_t), đầu ra (S_{t+1}, R_{t+1}). Hình thay số: S₀ = p, A₀ = ô 4, xác suất ⅓, R₁ = 0, S₁ = q.
  - Hình chỉ vẽ một nhánh ⅓, nên "phân phối" chưa hiện ra.
  - Không rút ra được từ trang chiếu (L01-4-11): "luật và σ" là mô hình và "thuộc tác tử". Điều này mâu thuẫn với L01-2-12, nơi đáp án nói luật thuộc môi trường.
  - Không rút ra được từ trang chiếu (L01-4-11): "robot trượt" mâu thuẫn với L01-2-07, nơi luật của robot là tất định.
- **Tính chất "thưởng (1,0,0) thì giá trị là xác suất thắng" (L01-4-08).** Không rút ra được lý do từ trang chiếu. Lý do là G chỉ nhận 0 hoặc 1, nên kỳ vọng của G là xác suất G = 1. Công thức 𝔼[Z] đã có ở L01-1-02 nhưng không được nhắc lại.

## Nhận xét và đề xuất theo trang

Theo `cac-mach-khac.md`, cả bài có 7 + 14 + 11 + 16 + 4 + 14 + 6 = 72 trang, đúng trần. Vì vậy mọi đề xuất dưới đây sửa trên trang có sẵn, không thêm trang.

### Ưu tiên 1: những chỗ sinh viên hiểu sai hoặc phải đoán

**L01-4-11 (Hiểu trực quan; Mạch dẫn dắt).** Có hai mâu thuẫn với mạch 2.

- *Vấn đề:*
  - "Luật và σ" được xếp là mô hình, trong khi L01-2-12 dạy rằng luật thuộc môi trường.
  - "Robot trượt" trái với robot tất định ở L01-2-07.
- *Sửa:*
  - Đổi ô thứ nhất thành "bản luật và σ mà X giữ". Như vậy mô hình là bản sao trong tác tử, còn luật thật vẫn thuộc môi trường.
  - Thay hàng robot bằng ví dụ chung: "σ đếm từ các ván đã chơi | xác suất O đáp ở p | học được". Dòng dưới bảng đổi thành "Ước lượng σ: đếm nước O trong các ván đã chơi." Câu này nối thẳng với L01-1-07 ("X biết O qua các ván đã chơi"). Việc dùng lại ví dụ chung được phép theo TB25.
  - Lợi thêm: nó mở đường cho L01-4-12. Đếm từ ít ván thì mô hình có thể sai, chẳng hạn ba ván thấy O đều đánh ô nhỏ nhất.

**L01-4-12 (Mạch dẫn dắt; Hiểu trực quan).**

- *Vấn đề:*
  - Trang mang hai phần tử mới: định nghĩa lập kế hoạch và hậu quả của mô hình sai.
  - Lập kế hoạch không có khung riêng.
  - Tiêu đề cột "theo ô" không đọc được.
  - "Kém hơn" chưa có số.
- *Sửa:*
  - Lấy lập kế hoạch làm phần tử mới duy nhất. Tiêu đề: "Lập kế hoạch với mô hình sai". Dòng định nghĩa giữ nhãn **Định nghĩa.**
  - Mô hình sai đóng vai ví dụ. Câu cuối đổi thành "Kết luận: X chọn ô 1, xác suất thắng ⅔ thay vì 1." Câu này có số đo cái giá của mô hình sai.
  - Tiêu đề hai cột đổi thành "mô hình sai" và "O thật (σ)". Cột phải chính là kết quả của L01-4-09; nên ghi nhãn "như tính trước ở p".
  - Ghi rõ quy tắc chọn trong nhãn hình, không quá 5 âm tiết: "chọn lớn nhất".
  - Trang đang sát trần 30 âm tiết của trang có hình. Câu "Mô hình sai: O luôn đánh ô nhỏ nhất" có thể chuyển thành nhãn cột.

**L01-4-09 (Ý đồ; Từ khái niệm đến bài toán con).**

- *Vấn đề:* bốn kỳ vọng được tính nhưng không dùng để chọn nước. Cơ hội nối chính sách với giá trị bị bỏ qua.
- *Sửa:*
  - Viền vàng hàng X 9 và ghi nhãn "lớn nhất".
  - Thay câu "Ở p, cố định riêng từng nước đầu của X" bằng tiêu đề cột hình "nước đầu cố định".
  - Dùng chỗ trống thêm: "Kết luận: ô 9 tốt nhất; π_d chọn đúng ô này."
  - Một nhãn nhỏ cạnh cột kỳ vọng, "π_w: trung bình ⅔", cho sinh viên thấy v_{π_w}(p) = ⅔ < v_{π_d}(p) = 1.
  - Đây là bước từ khái niệm đến bài toán con: so chính sách bằng giá trị, rồi tìm chính sách tốt hơn. Nó cũng nối lại bảng ở p của L01-4-04.

**L01-4-07 (Liên kết ví dụ–toán; Trực quan hóa).**

- *Vấn đề:*
  - Ảnh trạng thái cuối chỉ còn nhãn của π_d. Sinh viên tự đọc bản in không thấy nhãn π_u và π_w.
  - Hai dòng "X 6: thắng…", "X 9: O đánh ô 6…" lặp lại đúng nhãn có sẵn trên cây.
- *Sửa:*
  - Trên mỗi nhánh giữ cả ba nhãn chồng nhau: "π_u ½ · π_w 1 · π_d 1" và "π_u ½ · π_w 0 · π_d 0". Lượt bấm chỉ tô sáng, không thay nhãn.
  - Thay hai dòng lặp bằng "O chỉ còn ô 6: chỉ π tạo ngẫu nhiên."
  - Câu này cùng với L01-4-09 ("O chọn đều") nói rõ 𝔼_π lấy trung bình theo π và theo σ.

**L01-4-08 (Cân bằng trực giác–chứng minh).**

- *Vấn đề:*
  - Tính chất về xác suất thắng thiếu lý do.
  - Phi ví dụ thứ hai ghi "đo lợi tức" quá cụt.
- *Sửa:*
  - "Thưởng (1,0,0): G chỉ 0 hay 1, nên giá trị là xác suất thắng." Có thể đặt nhãn **Nhắc lại:** trỏ về 𝔼[Z] ở mạch 1.
  - Phi ví dụ thứ nhất: "thiếu chính sách: ½ dưới π_u, 1 dưới π_w".
  - Phi ví dụ thứ hai: "thưởng ngay, không phải lợi tức kỳ vọng".

**L01-4-13 (Liên kết ví dụ–toán; Từ khái niệm đến bài toán con).**

- *Vấn đề:*
  - "Lợi tức từng lệnh" trái với định nghĩa giá trị là kỳ vọng.
  - "Lệnh theo mạng" che mất quan hệ chính sách lấy ra từ giá trị.
- *Sửa:*
  - Ghi "lợi tức kỳ vọng từng lệnh" và "lệnh có giá trị lớn nhất".
  - Hai gạch đầu dòng thêm vế giới hạn: "Có mô hình: lập kế hoạch; mô hình sai thì chọn sai." và "Phi mô hình: học từ tương tác; phải thử lệnh khác."
  - Vế "phải thử lệnh khác" mở đúng câu hỏi của L01-4-15. Đây là trang "So sánh", trần 60 âm tiết, nên còn chỗ.

### Ưu tiên 2: tinh chỉnh

- **L01-4-01 (Liên kết ví dụ–toán).** Đổi tiêu đề hai cột "ô 6, ô 9" thành "𝒜(q) = {6, 9}". Như vậy 𝒜(s) có một thể hiện trước khi xuất hiện trong định nghĩa ở L01-4-02, mà không thêm phần tử mới vào L01-4-02.
- **L01-4-03 (Hiểu trực quan).** Đổi cột "Vi phạm" thành "Thuộc tính thiếu", giống L01-3-03: "hợp lệ (ô 5 có quân)", "tổng bằng 1 (1,2)", "xác định từ trạng thái (ý định O)". Mỗi phi ví dụ khi đó khớp một gạch đầu dòng của L01-4-02.
- **L01-4-04 (Trực quan hóa).** Thêm nhãn cạnh chấm π_d: "luôn một ô". Cạnh chấm π_w: "ở p: bốn ô".
- **L01-4-05 (Trực quan hóa).** Câu "các chính sách cho xác suất thắng khác nhau" chưa hiện trên hình. Thêm trên hai mũi tên "π_u: ½" / "π_w: 1" và "π_u: ½" / "π_w: 0". Lời hứa của trang khi đó thấy được ngay; số liệu vẫn để L01-4-07 tính.
- **L01-4-10 (Trực quan hóa).**
  - Vẽ đủ ba nhánh ra khỏi khối mô hình: O 1, O 6, O 9, mỗi nhánh ⅓. Tô đậm nhánh O 1 dẫn tới q. Khi đó "hay phân phối của chúng" có hình.
  - Đặt khối mô hình trong một khung nhạt có nhãn "tác tử", cùng kiểu với L01-4-01 và L01-4-05. Như vậy chuỗi "khối tác tử lớn dần" hoàn tất: π, rồi v, rồi mô hình. Gạch đầu dòng "thuộc tác tử" lúc này có hình đi kèm.
- **L01-4-14 (Hiểu trực quan).** Lời giải nên có lý do loại trừ: "b: tỉ lệ từ ván đã chơi ước lượng xác suất thắng, tức v_{π_w}; không dự báo bước tới (không phải a), không cho xác suất chọn (không phải c)."

### Hình đề xuất cho L01-4-11 (tùy chọn, có thể thay bảng)

Ba "hộp chữ ký" xếp dọc, mỗi hộp có mũi tên vào và ra, đều thay số từ ví dụ chung:
- π_w: vào q, ra (ô 6: 1, ô 9: 0).
- v_{π_w}: vào q, ra 1.
- Mô hình: vào (p, ô 4), ra {q: ⅓, …}.

Nhãn bên phải ba hộp lần lượt là "chọn", "đánh giá", "dự báo", đúng dòng mô tả mạch 4 ở L01-1-05. Hình này thay cột "Trả về" bằng chữ và giúp phân biệt ba khái niệm chỉ bằng mắt.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một điều cần tác giả xác nhận: bài đang ở trần 72 trang, nên mọi đề xuất trên giữ nguyên số trang. Nếu tác giả muốn lập kế hoạch có một trang khung riêng, gồm định nghĩa, ví dụ, phi ví dụ, thì trang nào nên gộp? Ứng viên tôi thấy là gộp hook L01-4-05 vào L01-4-06.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do cần π, v, mô hình kể lại được từ L01-4-01, 4-05, 4-09, nhưng đích "so chính sách bằng giá trị để chọn nước tốt hơn" và việc ba thành phần cùng nằm trong tác tử chưa hiện trên trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: π và v đủ định nghĩa, ví dụ, phi ví dụ, lý do; nhưng mô hình vướng hai mâu thuẫn với mạch 2 (L01-4-11), và quy tắc chọn khi lập kế hoạch phải đoán (L01-4-12). |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự hook, định nghĩa, ví dụ, phân loại đúng cho cả ba khái niệm; còn L01-4-12 mang hai phần tử mới, L01-4-09 không nói tính kỳ vọng để làm gì, và bước sang bài tập thăm dò thiếu cầu nối. |
| Trực quan hóa | 8 | Mốc 8: hình cây, bảng kỳ vọng, sơ đồ Venn mang ý chính; nhưng so sánh có/phi mô hình và phân biệt ba khái niệm vẫn là bảng chữ, hình mô hình chỉ có một nhánh, và L01-4-07 mất nhãn π_u, π_w ở trạng thái cuối. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: ràng buộc chính sách, công thức giá trị, định nghĩa mô hình đều có dòng thay số; còn số hạng 𝔼_π chưa nói rõ trung bình theo π hay σ, và DQN ghi "lợi tức" thay cho lợi tức kỳ vọng. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: "tất định là trường hợp con" và "mô hình sai gây chọn sai" có cả trực giác lẫn lý do trên ví dụ; riêng "giá trị là xác suất thắng" thiếu dòng lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: giá trị dẫn tới ước lượng khi cây lớn, mô hình dẫn tới lập kế hoạch và phân loại có/phi mô hình; nhưng chính sách chưa dẫn tới câu hỏi "tìm chính sách có giá trị lớn nhất", và nhu cầu thăm dò chưa nối từ trang nào. |
