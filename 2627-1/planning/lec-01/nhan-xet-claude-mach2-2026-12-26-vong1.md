# Nhận xét của Claude CLI (thay Codex): mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 14 trang (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tác tử, môi trường và tín hiệu học" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/2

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 2 "Tác tử, môi trường và tín hiệu học" (L01-2-00 → L01-2-13)

## Kể lại như sinh viên

**1. Ý đồ của mạch.**
Mạch 1 đặt câu hỏi: bài toán của Học tăng cường gồm những thành phần nào. Mạch này trả lời ba thành phần đầu. Tác tử là bên chọn (X). Môi trường là bên phản hồi (bàn cờ, luật, nước của O). Tín hiệu học là dạng của phản hồi: phần thưởng chấm nước đã chọn, chứ không chỉ ra nước đúng như nhãn. Mạch đi từ câu "ai chọn nước ở thế cờ $p$" (L01-2-01), qua vòng tương tác và dãy $O_0,A_0,R_1,\dots$ trên ván X 4, O 1, X 6, rồi phân biệt trạng thái với quan sát, phân loại môi trường. Cuối cùng là bảng so sánh Học tăng cường với học có giám sát và ba hệ thống thực.

Vì sao cần thì chỉ rút ra được một phần:
- Thấy được: phải biết phần nào điều khiển được (L01-2-02), và tín hiệu khác nhãn (L01-2-10).
- Không rút ra được từ trang chiếu (L01-2-08): đoạn mở "Cùng $R_1=0$, hai kết cục khác nhau" phục vụ ý gì cho "ba dạng tín hiệu học". Hai dải ván cho thấy phần thưởng đến trễ, mà đó là chủ đề của mạch 3 (L01-3-04 lặp lại đúng hình này).
- Mạch không có trang hay dòng chốt nói đã có gì và còn thiếu gì.

**2. Từng khái niệm** (bài không có thuật toán, nên kể theo khung: định nghĩa, ví dụ, phi ví dụ và vì sao).

| Khái niệm | Định nghĩa (trang) | Ví dụ | Phi ví dụ và vì sao | Chỗ không kể lại được |
|---|---|---|---|---|
| Tác tử | nhận quan sát, chọn hành động hợp lệ (L01-2-02) | X chọn ô trống | Nước của O: X không điều khiển được | **L01-2-03**: "chương trình chọn lệnh / bánh xe quay, cảm biến báo" nhắc tới một robot chưa từng được giới thiệu. Trang chỉ ghi "Ranh giới nằm trong thân robot", không nói vì sao bánh xe và cảm biến thuộc môi trường dù nằm trong thân robot. **Không rút ra được từ trang chiếu.** |
| Môi trường, vòng tương tác | nằm ngoài tác tử, trả $R_{t+1}$, $O_{t+1}$ theo luật (L01-2-04) | Nước O là "phản hồi" (L01-2-05) | "X tự sửa sổ ghi, sổ thuộc tác tử" (L01-2-05) | Đây là phi ví dụ của khái niệm nào (môi trường hay dãy tương tác)? "Sổ ghi" là gì? Phải đoán. Ký hiệu $S_t$ đã nằm trong hình L01-2-04 khi chưa định nghĩa. |
| Trạng thái và quan sát | $S_t$: cấu hình luật dùng; $O_t$: phần tác tử nhận (L01-2-06) | Cờ: X thấy cả bàn | Robot: ô 1–3 "cùng thấy sạch" nhưng "khác trạng thái" | **L01-2-06**: robot có những lệnh nào (chỉ sang phải hay còn hút) và mục tiêu là gì? Vì sao trạng thái phải gồm "số lệnh đã dùng"? Nhãn "tối đa 4 lệnh" đứng lẻ, không nối với dòng $S_t$. Hệ quả của việc trạng thái khác quan sát cũng không được nêu. **Không rút ra được từ trang chiếu.** |
| Phân loại môi trường | hai trục: luật ngẫu nhiên hay tất định, quan sát đầy đủ hay không (L01-2-07) | Tic-tac-toe: ngẫu nhiên, đầy đủ; robot: tất định, không đầy đủ | không có | Tên hai trục chỉ đọc được gián tiếp qua ô bảng. $\sigma$ xuất hiện lần đầu trong một ô bảng. Phân loại để làm gì thì **không rút ra được từ trang chiếu (L01-2-07)**. |
| Tín hiệu học, ba dạng | thông tin người học nhận về đầu ra hay hành động của mình (L01-2-08) | $R_1=0$ là phần thưởng; "ô 9 đúng" là nhãn (L01-2-09) | "điểm ván của kiện tướng: chấm người khác" | Định nghĩa không khớp hộp "Không giám sát": dữ liệu không nhãn không phải thông tin về đầu ra. Vì vậy câu (b) của bài tập L01-2-13 ("nêu tín hiệu học") không có đáp án rõ. |
| Học tăng cường so với học có giám sát | 4 hàng (L01-2-10) | cột "Ở thế cờ $p$" | — | Hàng "hành động khác / thử khi chưa biết luật" khó hiểu, vì "luật" ở đây trùng nghĩa với luật của môi trường. Ô "luôn ô 1: không gặp $q$" bắt sinh viên tự nhớ lại $q$ gồm những quân nào. |

**3. Công thức chính.**
- $O_0, A_0, R_1, O_1, A_1, R_2,\dots$ (L01-2-04):
  - $O_t$ là cái tác tử thấy.
  - $A_t$ là nước tác tử chọn.
  - $R_{t+1}$ là số môi trường trả về sau nước đó, sau cả nước đáp của O.
- Chỉ số $t+1$ chỉ hiểu được nhờ quy ước ở L01-1-02 ("nước O thuộc phản hồi tại $t+1$"). Hình cuối của L01-2-04 chỉ còn nhãn $O_{t+1}$ nên mất $O_t$, và trên trang không có trục thời gian.
- Hai bộ ba $\underbrace{p,4,0}_{t=0}$ và $\underbrace{q,6,1}_{t=1}$ (L01-2-05) ghép được với dãy trên. Nhưng sinh viên phải tự đặt $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$. Trang không ghi ký hiệu dưới từng số, và chưa nói $O_0=p$ là vì X thấy cả bàn (ý này ở L01-2-06).

---

## Nhận xét theo trang

**Điểm mạnh**
- L01-2-01, L01-2-04: sơ đồ vòng tương tác hiện dần từng nhịp, cùng bố cục sẽ dùng lại ở 3-01, 5-01, 7-01. Đây là xương sống trực quan tốt.
- L01-2-05: nước của O được ngoặc chung với X 4 và gắn nhãn "phản hồi". Ý "nước O thuộc môi trường" thành ra nhìn thấy được.
- L01-2-06: hình dãy bốn ô với hai ngoặc "cùng thấy sạch" và "khác trạng thái" mang đúng ý chính của trang.
- L01-2-09: bảng có cột "Vì sao", và phi ví dụ "điểm ván của kiện tướng" sắc.
- L01-2-10: cột "Ở thế cờ $p$" neo mọi hàng vào ví dụ chung.

**Vấn đề**
1. **L01-2-03 (Hiểu trực quan, Mạch dẫn dắt).** Robot xuất hiện trước khi được giới thiệu (giới thiệu ở L01-2-06). Câu then chốt "Ranh giới nằm trong thân robot" trái trực giác nhưng không có lý do. Bảng thiếu cột "Vì sao", trong khi L01-2-09 có.
2. **L01-2-02, L01-2-04 (Mạch dẫn dắt).** $O_t$ được dùng ở L01-2-02 và $S_t$ được vẽ ở L01-2-04, nhưng cả hai đến L01-2-06 mới định nghĩa.
3. **L01-2-05 (Liên kết ví dụ–toán).**
   - Hai bộ ba không mang ký hiệu nên chưa nối với dãy ở L01-2-04.
   - Phi ví dụ "sổ ghi" không nói là phi ví dụ của khái niệm nào.
4. **L01-2-06 (Hiểu trực quan, Từ khái niệm đến bài toán con).**
   - Bài toán robot chưa được đặc tả: lệnh, cảm biến, giới hạn lệnh.
   - "Số lệnh đã dùng" không có lý do.
   - Không nêu hệ quả: chọn theo $O_t$ thì ở ô 1–3 robot phải chọn như nhau.
5. **L01-2-07 (Trực quan hóa, mật độ).**
   - Một cấu trúc hai trục mà viết thành bảng chữ.
   - Trang có hai phần tử mới (phép phân loại và ký hiệu $\sigma$), vượt luật ≤ 1 phần tử mới.
   - Không có phi ví dụ, không có hệ quả.
6. **L01-2-08 (Mạch dẫn dắt, Trực quan hóa, Hiểu trực quan).**
   - Đoạn mở về hai kết cục là ý "phần thưởng trễ" của mạch 3: chuyển thiếu lý do, và trùng với L01-3-04.
   - **Hình sai trình tự thời gian:** dải dưới đặt "X 4, O 1, X 6" trước ô "$R_1=0$", đọc như thể $R_1$ đến sau X 6. Ở L01-2-05, $R_1$ gắn với "X 4, O 1".
   - Định nghĩa tín hiệu học không bao được hộp "Không giám sát".
   - Phân loại (ba dạng) đứng trước ví dụ/phi ví dụ (L01-2-09). Đây là lệch khung GC-RL-23, nên là một điểm trừ của Mạch dẫn dắt.
7. **L01-2-10 (Từ khái niệm đến bài toán con, Trực quan hóa).**
   - Mỗi hàng là một tính chất sinh ra một bài toán con (gán công, thăm dò hay khai thác, dữ liệu đổi theo chính sách), nhưng trang không gọi tên bài toán con nào.
   - Hàng "ai sinh dữ liệu" là quá trình (chính sách quyết định thế cờ nào gặp được) mà chỉ có chữ.
8. **L01-2-12 (Hiểu trực quan).** Phương án (b) "Luật đã biết thuộc tác tử" có thể cãi là đúng. Ở L01-4-10 và L01-4-11, "luật và $\sigma$" là một mô hình, và mô hình "thuộc tác tử". Lời giải "không chọn số đo, luật" không tách *biết* luật với *điều khiển* luật, nên sinh viên học xong mạch 4 quay lại sẽ thấy mâu thuẫn.
9. **Toàn mạch (Ý đồ).** Không có dòng chốt cho biết ba thành phần đã đủ mô tả phản hồi từng bước, còn chấm cả ván thì cần thêm một đại lượng. L01-3-01 mở mạch sau bằng đúng ý này, nhưng mạch 2 không trao tay sang.
10. **Nhỏ.**
    - L01-2-01: biểu tượng bàn cờ trong khối môi trường có O ở ô giữa, trong khi ở $p$ ô giữa là X.
    - L01-2-11: "bộ chấm" thuộc môi trường là ý trái trực giác nhưng không có lý do (L01-5-01 mới giải thích).

---

## Đề xuất (không thêm trang; deck đang ở 71/72)

**Đ1. L01-2-03: biến bảng robot thành hình ranh giới, và giới thiệu robot ngay tại đây.**
- Hình: dùng lại dãy bốn ô của L01-2-06, thu nhỏ, robot ở ô 1.
  - Phóng to thân robot thành một khối. Bên trong, khung nét đứt tô vàng chỉ bao con chip, nhãn "tác tử · chọn lệnh".
  - Bánh xe, cảm biến và sàn nằm ngoài khung, nhãn "môi trường".
  - Mũi tên "phải" đi từ chip ra bánh xe. Mũi tên "sạch" đi từ cảm biến vào chip.
- Bảng thêm cột "Vì sao":
  - X chọn ô: điều khiển được.
  - O chọn nước: X không chọn được.
  - Chương trình chọn lệnh: lệnh do chương trình đặt.
  - Bánh xe, cảm biến: kết quả theo vật lý, có thể trượt.
- Dòng dưới: "Lệnh 'phải' chưa chắc tới ô kế: bánh xe có thể trượt." Dòng này nối với "robot trượt" ở L01-4-11.
- Tùy chọn, một dòng liên hệ: "Lưu ý: O cũng học thì O là một tác tử khác; với X, O vẫn thuộc môi trường." Dòng này mở câu hỏi "môi trường đổi dần" mà không nêu tên bài sau.

**Đ2. L01-2-02 và L01-2-04: dời ký hiệu về đúng chỗ.**
- L01-2-02 định nghĩa bằng lời: "nhận quan sát, chọn hành động hợp lệ".
- $O_t$, $A_t$, $R_{t+1}$ vào cùng lúc ở L01-2-04 như một phần tử "vòng tương tác".
- Bỏ $S_t$ khỏi khối môi trường ở L01-2-04; $S_t$ xuất hiện lần đầu ở L01-2-06.
- Dưới sơ đồ L01-2-04 thêm một trục thời gian mảnh: mốc $t$ dưới $O_t \to A_t$, mốc $t{+}1$ dưới $R_{t+1}, O_{t+1}$. Nhãn: "phản hồi đến sau hành động".

**Đ3. L01-2-05: gắn ký hiệu vào số, và chuyển $\sigma$ về đây.**
- Viết hai công thức hiển thị thành $\underbrace{O_0{=}p,\ A_0{=}4,\ R_1{=}0}_{t=0}$ và $\underbrace{O_1{=}q,\ A_1{=}6,\ R_2{=}1}_{t=1}$. Vẫn là 2 công thức hiển thị.
- Dưới bàn $p$ ghi nhãn "X thấy cả bàn".
- Cạnh nhãn "phản hồi" trên đoạn O 1 ghi "O chọn đều ($\sigma$)". Trang ví dụ này chưa có phần tử mới nên nhận được $\sigma$, và L01-2-07 chỉ còn một phần tử mới.
- Sửa dòng cuối: "Phi ví dụ (môi trường): sổ ghi X tự sửa thuộc tác tử, không sinh $R$, $O$." Có thể vẽ thêm biểu tượng cuốn sổ trong khối tác tử ở L01-2-04.

**Đ4. L01-2-06: đặc tả robot bằng hình và gắn ký hiệu.**
- Thay ba nhãn "3, 2, 1 lần sang phải" bằng nhãn trạng thái theo thời điểm: dưới ô 1 ghi $S_0=(\text{ô }1,\,0\text{ lệnh})$, dưới ô 2 ghi $S_1=(\text{ô }2,\,1)$, dưới ô 3 ghi $S_2=(\text{ô }3,\,2)$. Ngoặc trên ghi "$O_0=O_1=O_2$: sạch".
- Nối "tối đa 4 lệnh" bằng mũi tên tới thành phần "số lệnh" và ghi "hết 4 lệnh: lượt dừng". Khi đó lý do có "số lệnh đã dùng" nằm ngay trên hình.
- Dòng "Robot: $S_t$ gồm…" chuyển thành một dòng hệ quả: "Lưu ý: chọn theo $O_t$, robot ở ô 1–3 phải chọn như nhau."
- Phần đặc tả robot (lệnh, cảm biến) đã đưa lên L01-2-03 ở Đ1 nên trang không tăng số âm tiết.

**Đ5. L01-2-07: thay bảng bằng lưới 2×2.**
- Trục ngang "luật: tất định | ngẫu nhiên". Trục dọc "quan sát: đầy đủ | một phần".
- Biểu tượng bàn cờ ở ô (ngẫu nhiên, đầy đủ), nhãn "O chọn đều". Biểu tượng robot ở ô (tất định, một phần), nhãn "chỉ thấy ô đang đứng".
- Mũi tên ra mép lưới ghi hệ quả:
  - ngẫu nhiên → "một ván chưa đủ, cần trung bình nhiều ván";
  - một phần → "dựng trạng thái từ lịch sử".
- Hai ô còn lại để trống hoặc ghi một dòng kết quả, không tính tay (TB25).

**Đ6. L01-2-08 và L01-2-09: sửa hình, sửa định nghĩa, đổi thứ tự.**
- Bỏ hai dải "cùng $R_1=0$". Ý này đã có đầy đủ ở L01-3-04, và dải dưới đang sai thứ tự thời gian.
- Thay bằng hình trên bàn $p$: ô 4 tô vàng (nước đã chọn).
  - Nhánh "nhãn": mũi tên chỉ vào ô 9, ghi "chỉ nước cần chọn".
  - Nhánh "phần thưởng": con dấu "$R_1=0$" đóng lên ô 4. Ô 1, 6, 9 ghi "?", nhãn "chưa thử".
  - Dòng trên hình: "Cùng thế cờ $p$: nhãn chỉ ô 9; phần thưởng chỉ chấm ô 4."
- Hộp "Không giám sát": đổi nhãn dưới thành "không phản hồi về đầu ra". Hoặc nới định nghĩa thành "thông tin người học dùng để điều chỉnh mình". Chọn một cách để câu (b) của L01-2-13 có đáp án rõ.
- Thứ tự theo khung: định nghĩa và hình ở $p$, rồi bảng ví dụ/phi ví dụ (L01-2-09), rồi ba khối phân loại. Có thể đặt ba khối thành một dải nhỏ đầu L01-2-10, vì trang "So sánh" có trần 60 khi có hình.
- L01-2-09: tô nhạt hàng "điểm ván của kiện tướng" để đánh dấu đó là phi ví dụ.

**Đ7. L01-2-10: thêm cột "Dẫn tới" và một hình nhỏ cho hàng cuối.**
- Cột "Dẫn tới" (cụm danh từ, không nêu tên bài):
  - tín hiệu → "tìm nước tốt khi không ai chỉ";
  - phản hồi → "gán công giữa nước 4 và nước 6";
  - hành động khác → "thử ô 9 hay dùng nước đã biết";
  - ai sinh dữ liệu → "dữ liệu đổi theo chính sách".
- Đổi tiêu đề hàng thành "nước chưa chọn". Ô Học tăng cường đổi thành "phải thử mới biết kết quả".
- Hình nhỏ cho hàng cuối: cây một mức từ $p$, chỉ nhánh X 1 sáng; nhánh X 4 → O 1 → $q$ tô mờ, nhãn "không bao giờ gặp".
- Dòng chốt: "Kết luận: phần thưởng chấm từng chuyển; chấm cả ván cần thêm một đại lượng." Dòng này lấp chỗ thiếu ở vấn đề 9 và nối thẳng sang L01-3-01.

**Đ8. L01-2-12: tách "biết" với "điều khiển".**
- Phương án (b) đổi thành: "Luật thuộc tác tử vì tác tử biết luật."
- Lời giải: "c: tác tử chỉ chọn lệnh; biết luật không cho quyền đổi luật."

**Đ9. Nhỏ.**
- L01-2-01: dùng bàn $p$ thật, hoặc bàn trống, trong khối môi trường.
- L01-2-11: ô "câu lệnh, bộ chấm" thêm "(không sửa được)".

---

## Câu hỏi cho tác giả

- Ở L01-2-10, gọi tên phần học phần ứng với từng tính chất sẽ cho "Từ khái niệm đến bài toán con" rõ nhất. Luật của học phần cấm nêu tên hay số hiệu bài sau, nên Đ7 chỉ dùng cụm danh từ ("gán công", "thử hay dùng"). Mục này không trừ điểm. Tác giả có muốn mạch 6 (L01-6-09) dẫn ngược về đúng các cụm này để vòng nối khép kín không?
- Hai dải "cùng $R_1=0$" ở L01-2-08 có cố ý làm "móc" sang mạch 3 không? Nếu có, nên giữ ở dạng một dòng chốt cuối mạch (Đ7) thay cho hình trùng với L01-3-04.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: từ L01-2-01, L01-2-02 và L01-2-10 thấy việc của mạch và vì sao cần, nhưng đoạn mở L01-2-08 không rút ra được và mạch không có dòng chốt trao tay sang mạch 3. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: phần lớn khái niệm đủ định nghĩa, ví dụ, phi ví dụ; nhưng robot ở L01-2-03 cần người giảng, lý do "số lệnh đã dùng" ở L01-2-06 và tín hiệu của học không giám sát (L01-2-08) không rút ra được. |
| Mạch dẫn dắt | 7 | 7: các trang đúng nhưng lệch trình tự ($O_t$, $S_t$, robot dùng trước khi định nghĩa; phân loại tín hiệu trước ví dụ/phi ví dụ), và L01-2-08 chuyển đột ngột sang ý phần thưởng trễ. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: sơ đồ vòng tương tác và dãy bốn ô mang ý chính, nhưng ranh giới robot (L01-2-03), phân loại hai trục (L01-2-07) và "ai sinh dữ liệu" (L01-2-10) vẫn là chữ, và hình L01-2-08 sai thứ tự $R_1$. |
| Liên kết ví dụ–toán | 8 | 8: L01-2-05 ghép được dãy tương tác với ván X 4, O 1, X 6, còn thiếu ký hiệu dưới từng số và lý do chỉ số $t+1$ trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: mỗi phân biệt có trực giác trên thế cờ $p$ kèm lý do "điều khiển được / chấm nước đã chọn", còn khẳng định "ranh giới nằm trong thân robot" thiếu lý do. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: chỉ L01-2-02 ("X còn cần quy tắc chọn ô") nối rõ sang bài toán con; các tính chất ở L01-2-06, L01-2-07, L01-2-10 chưa được gọi thành câu hỏi mà phần sau giải. |
