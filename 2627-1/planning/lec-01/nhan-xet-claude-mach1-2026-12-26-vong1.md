# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 01", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 7 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/1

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
# Báo cáo góp ý — Bài 01, Mạch 1 (L01-1-01 … L01-1-07)

## Kể lại như sinh viên

**1. Ý đồ của phần này.**
Phần mở đầu đặt ra tình huống chung của cả bài. Ở thế cờ *p*, đến phiên X. X phải chọn nước nhiều lần, nước đi trước làm thay đổi lựa chọn về sau, thắng thua chỉ được ghi khi hết ván, và X không biết trước O sẽ đáp thế nào. Từ đó bài hỏi: muốn mô tả loại bài toán này thì cần những thành phần nào (L01-1-07). Phần này đi theo thứ tự: nhắc lại kỳ vọng và nhãn (L01-1-02), mục tiêu học tập (L01-1-03, L01-1-04), sơ đồ sáu mạch (L01-1-05), ví dụ thế cờ *p* (L01-1-06), rồi câu hỏi trung tâm (L01-1-07).

Những chỗ không rút ra được từ trang chiếu:
- **L01-1-02:** trang không nói kỳ vọng sẽ dùng để làm gì trong bài. Sinh viên thấy công thức nhưng không thấy nó gắn với thế cờ *p* ở đâu.
- **L01-1-06 → L01-1-07:** trang 06 đặt tiêu đề "bài toán quyết định tuần tự", còn trang 07 hỏi về "bài toán của Học tăng cường". Không trang nào nói điểm khác giữa hai thứ là X **chỉ** biết O qua các ván đã chơi. Câu "X biết O qua các ván đã chơi" đứng ngay sau "X chưa biết O sẽ đáp thế nào", nên đọc lên giống như hai câu mâu thuẫn nhau.
- **L01-1-06, L01-1-07:** không trang nào nói X muốn gì. Luật "ba quân thẳng hàng thắng" có trên hình, nhưng mục tiêu của X ("chơi tốt", "thắng") thì không. Sơ đồ L01-1-05 có khối 6 "biểu diễn mục tiêu", nhưng ở mạch này nó không có chỗ móc vào.

**2. Phương pháp hay khái niệm.** Mạch không có thuật toán. Khái niệm duy nhất được đưa ra là *bài toán quyết định tuần tự* (L01-1-06). Kể lại theo khung GC-RL-23:
- **Định nghĩa:** không có câu "Định nghĩa.". Sinh viên chỉ ghép được định nghĩa từ ba gạch đầu dòng: chọn nhiều lần, mỗi nước đổi lựa chọn sau, kết quả chỉ có khi hết ván. Thêm một ý: phản hồi của O chưa biết trước.
- **Ví dụ:** X đánh ô 4 rồi rẽ hai nhánh. O đáp ô 9 thì thắng ngay theo đường 7–8–9. O đáp ô 1 thì X đi ô 6 và thắng theo đường 4–5–6. Ví dụ này đọc được. Tuy vậy, ở nhánh dưới, nước O 1 và nước X 6 được vẽ gộp trên một bàn nhỏ, chỉ phân biệt bằng vòng nét chấm và vòng nét liền. Thứ tự hai nước phải tự đoán.
- **Phi ví dụ:** **không rút ra được từ trang chiếu (L01-1-06).** Phi ví dụ "đếm bốn ô trống, không cần chọn nước" chỉ hiện ở một lượt bấm giữa chừng, rồi bị thay mất ở trạng thái cuối. Kể cả lúc còn hiện, nó cũng chỉ đối lập với ý "phải chọn". Nó không đối lập với "đổi lựa chọn sau" hay "kết quả trễ".
- **Tính chất:** ba gạch đầu dòng, có hình làm chỗ dựa. Riêng ý "Mỗi nước đổi lựa chọn sau" thì hình cuối không cho thấy rõ. Chuỗi hình nước đôi ở ô 9, vốn minh họa ý này, đã biến mất ở trạng thái cuối.
- **Phân loại:** không có. Mạch mở đầu không cần thiết phải có.
- **Từ khái niệm đến bài toán con:** **không rút ra được từ trang chiếu (L01-1-05/L01-1-06).** Không có chỗ nào nói tính chất nào của trang 06 dẫn tới mạch nào của trang 05. Sinh viên phải tự ghép, ví dụ "thắng thua chỉ ghi khi hết ván" với "đánh giá cả lượt".

**3. Công thức chính (L01-1-02).**
- $\mathbb E[Z]=\sum_z z\Pr(Z=z)$: $Z$ là điểm cuối ván (thắng 1, khác 0). Mỗi giá trị điểm được nhân với xác suất của nó rồi cộng lại, cho ra điểm trung bình. Kể được.
- $\mathbb E[Z\mid Y=y]$: phần "$\mid Y=y$" được gạch chân để cho thấy đây là chỗ khác duy nhất so với công thức trên. **Nghĩa của nó không rút ra được từ trang chiếu (L01-1-02):** không có dòng chữ nào nói "chỉ xét các ván đi qua thế cờ $y$". Trang cũng không nói kết quả có nghĩa gì: vì $Z$ chỉ nhận 0 hoặc 1 nên kỳ vọng này chính là xác suất thắng từ $y$. Trang không có dòng thay số nào.
- Dòng ký hiệu "nước O thuộc phản hồi tại $t+1$" dùng chữ "phản hồi" khi chưa định nghĩa. Sinh viên không hiểu vì sao nước của O lại "thuộc" bước sau. Đó là nội dung của mạch 2.

---

## Nhận xét và đề xuất theo trang

### L01-1-02 — Tiên quyết và quy ước
- **Vấn đề:** trang đã chạm trần (khoảng 40 âm tiết). Thiếu nghĩa của phép lấy điều kiện, thiếu dòng thay số, và dòng ký hiệu dùng một thuật ngữ chưa học.
- **Đề xuất (vẫn trong trần, khoảng 39 âm tiết, 4 ký hiệu nội dòng, 2 công thức hiển thị):**
  - Nối tiếp công thức hiển thị thứ hai: $\mathbb E[Z\mid Y=y]=\sum_z z\Pr(Z=z\mid Y=y)=\Pr(Z=1\mid Y=y)$. Dòng này chính là dòng thay số ($0\cdot\Pr+1\cdot\Pr$) và báo trước câu "giá trị là xác suất thắng" ở L01-4-08.
  - Sửa dòng $Z$ thành: "$Z$: điểm cuối ván, thắng 1, khác 0; $Y$: thế cờ đi qua." Hai chữ "đi qua" đủ cho sinh viên hiểu điều kiện nghĩa là chỉ xét các ván qua thế cờ đó.
  - Sửa dòng ký hiệu thành: "Ký hiệu: X chọn tại $t=0,1,\dots$; O đáp trước $t+1$." Bỏ chữ "phản hồi" vì chưa định nghĩa.
  - Giữ dòng "Nhãn (học có giám sát): đầu ra đúng." nhưng cho nó một việc cụ thể: dùng làm phi ví dụ ở L01-1-06 (xem dưới).

### L01-1-03, L01-1-04 — Mục tiêu học tập
- **Vấn đề:** có 9 mục tiêu trải trên hai trang. NT-RL-13 quy định 3–5 dòng. Một số chữ dùng khẩu ngữ ("Kiểm chính sách", "liệt kê diễn biến").
- **Đề xuất:** gộp thành 5 dòng, mỗi dòng ứng với một mạch từ 2 đến 6, và bỏ một trang. Ví dụ:
  1. Phân ranh giới tác tử–môi trường, phân biệt phần thưởng với nhãn.
  2. Tính lợi tức ngược trên một lượt.
  3. Viết chính sách dạng phân phối, tính giá trị bằng liệt kê.
  4. Mô tả một ứng dụng bằng bốn thành phần.
  5. Phát biểu giả thuyết phần thưởng, nối hệ quả với phần học phần.

  Nên kiểm lại bằng `deck_lint.py`. Nếu vượt trần 60, rút câu dẫn "Sau bài này, sinh viên có thể:". Ý "mô hình sai" có thể ghép vào dòng 3. Trang được bỏ có thể dùng cho đề xuất ở L01-1-06.

### L01-1-05 — Nội dung
- Hình sáu khối là điểm mạnh: thứ tự rõ, mỗi khối có một dòng phụ.
- **Tinh chỉnh:** dòng phụ của khối 7, "điều kiện áp dụng", không nói áp dụng cái gì. Có thể sửa thành "khi nào tối đa lợi tức" (6 âm tiết, vẫn đọc được).

### L01-1-06 — Bài toán quyết định tuần tự: thế cờ *p*
Đây là trang then chốt, và cũng là trang cần sửa nhất.
- **Vấn đề 1 (mất nội dung ở trạng thái cuối):** phi ví dụ và chuỗi nước đôi ở ô 9 (O dọa đường 7–8–9; X đi ô 9 chặn và mở hai đường 1–5–9, 3–6–9) chỉ là những lượt bấm thay nhau. Ở trạng thái cuối chỉ còn hình nhánh X 4. Sinh viên ôn từ trang tĩnh sẽ không có phi ví dụ, và không thấy hình cho ý "mỗi nước đổi lựa chọn sau".
- **Vấn đề 2:** chuỗi nước đôi ở ô 9 làm lộ trước rằng X 9 là nước tốt nhất. Đó lại là kết quả L01-4-09 và L01-4-12 tính ra (kỳ vọng 1).
- **Đề xuất cho hình cuối (không thêm âm tiết, nhãn đều ≤ 5 âm tiết):**
  - Bỏ chuỗi nước đôi ở ô 9, giữ hình nhánh X 4 làm hình duy nhất. Hình này khớp với dãy X 4, O 1, X 6 dùng xuyên suốt các mạch 2–4.
  - Thêm nhãn trên cạnh nhánh: nhánh trên "O 9", nhánh dưới "O 1 → X 6", để thứ tự đọc được ngay trên hình.
  - Ở bàn nhánh dưới, sau O 1, đánh dấu hai ô còn trống và ghi "còn ô 6, 9". Ý "nước trước đổi lựa chọn sau" khi đó được vẽ ra, không chỉ được nói.
  - Đặt một khung nhỏ cố định ở góc, tiêu đề "Phi ví dụ", ba nhãn "đoán một ảnh", "một lần chọn", "nhãn có ngay". Phi ví dụ này trái với cả ba tính chất và nối lại với dòng "Nhãn" ở L01-1-02.
  - Gắn huy hiệu số mạch, cùng kiểu với L01-1-05, cạnh từng gạch đầu dòng: "X phải chọn nhiều lần" ④ (chính sách); "Mỗi nước đổi lựa chọn sau" ④ (giá trị); "Thắng thua chỉ được ghi khi hết ván" ③ (lợi tức); "X chưa biết O sẽ đáp thế nào" ② và ④ (môi trường, mô hình). Huy hiệu không tốn âm tiết, mà cho sinh viên thấy mỗi tính chất mở ra mạch nào.

### L01-1-07 — Vấn đề trung tâm
- **Vấn đề:** hình chỉ lặp lại thế cờ *p*, nên chỉ có tính minh họa. Câu "X biết O qua các ván đã chơi" nghe như trái với câu cuối của trang 06. Câu hỏi chỉ phủ mạch 2–4, không mở được mạch 6.
- **Đề xuất (giữ một hộp "Câu hỏi:" theo NT11, tổng khoảng 30 âm tiết):**
  - Sửa câu thành: "X **chỉ** biết O qua các ván đã chơi." Chữ "chỉ" biến câu thành một ràng buộc, nối liền với "chưa biết" ở trang trước.
  - Thay hình: bên trái là bàn *p* có nhãn "X muốn thắng" (3 âm tiết). Bên phải là một dải ba bàn nhỏ đã kết thúc, ghi "thắng", "thua", "thắng", với một mũi tên vào X ghi "kinh nghiệm". Phía trên dải đặt một thẻ mờ ghi "luật của O" kèm dấu gạch, nhãn "không có". Hình này cho thấy tiền đề của Học tăng cường (học từ tương tác, không có luật của O), và câu hỏi về mục tiêu mà mạch 6 trả lời.
  - Nới câu hỏi để móc tới mạch 6: "Câu hỏi: Bài toán của Học tăng cường gồm những thành phần nào, và mục tiêu viết thành số khi nào?"

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa trong luật |
|---|---|---|---|
| L01-1-06 | Hiểu trực quan thuật toán (khái niệm) | Không có phi ví dụ ở trạng thái cuối. Định nghĩa chỉ suy ra được từ các tính chất. | Đặt khung phi ví dụ cố định "đoán một ảnh / một lần chọn / nhãn có ngay". |
| L01-1-06, 07 | Ý đồ của mạch | Không nói mục tiêu của X. Không thấy chỗ nối từ "quyết định tuần tự" sang "Học tăng cường". | Thêm "chỉ" và nhãn "X muốn thắng" ở L01-1-07. |
| L01-1-03/04 | Mạch dẫn dắt | 9 mục tiêu trên hai trang, trái NT-RL-13 (3–5 dòng). Có một trang thừa. | Gộp thành 5 dòng, mỗi dòng một mạch, bỏ một trang. |
| L01-1-06 → 07 | Mạch dẫn dắt | Chỗ chuyển "chưa biết O" → "biết O" đọc như mâu thuẫn. | Sửa thành "X chỉ biết O qua các ván đã chơi". |
| L01-1-02 | Mạch dẫn dắt | Dòng ký hiệu dùng "phản hồi" trước khi định nghĩa. | Sửa thành "O đáp trước $t+1$". |
| L01-1-06 | Trực quan hóa | Thứ tự hai nước ở nhánh dưới phải đoán. Ý "đổi lựa chọn sau" không có hình ở trạng thái cuối. | Thêm nhãn cạnh "O 1 → X 6" và "còn ô 6, 9". |
| L01-1-07 | Trực quan hóa | Hình chỉ lặp lại bàn cờ, không mang ý của trang. | Vẽ dải "các ván đã chơi" và thẻ "luật của O: không có". |
| L01-1-02 | Liên kết ví dụ–toán | Nghĩa của "$\mid Y=y$" và nghĩa của kết quả không có trên trang. Không có dòng thay số. | Nối "$=\Pr(Z=1\mid Y=y)$" vào công thức; viết "thế cờ đi qua". |
| L01-1-06 | Cân bằng trực giác–chứng minh | Tính chất "Mỗi nước đổi lựa chọn sau" không còn hình làm chỗ dựa ở trạng thái cuối. | Như ô Trực quan hóa ở L01-1-06. |
| L01-1-05/06 | Từ lý thuyết đến thuật toán | Không thấy tính chất nào mở mạch nào. Khối 6 (mục tiêu) và khối 5 không có chỗ móc. | Gắn huy hiệu ②③④ cạnh các gạch đầu dòng; nới câu hỏi trung tâm tới mục tiêu. |

## Câu hỏi cho tác giả

1. **L01-1-06:** sinh viên có được phát bản tĩnh (PDF, trạng thái cuối) để ôn không? Nếu có, mọi nội dung chỉ nằm ở lượt bấm giữa chừng (phi ví dụ, nước đôi ở ô 9) sẽ mất. Phần chấm ở trên giả định là có bản tĩnh.
2. **L01-1-07:** NT11 viết rằng trang này "chỉ có một hộp Câu hỏi:". Câu dẫn đứng trước hộp và hình bàn cờ có được tính là nằm trong ngoại lệ không? Đề xuất của tôi giữ cả hai, vì chúng mang tiền đề "chỉ biết O qua các ván đã chơi".

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần nhờ ba tính chất và "chưa biết O", nhưng chỗ nối sang Học tăng cường và mục tiêu của X phải dựa vào kiến thức ngoài trang (L01-1-06, L01-1-07). |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: ví dụ và tính chất đọc được, nhưng định nghĩa chỉ suy ra được và phi ví dụ không có ở trạng thái cuối (L01-1-06). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: có trang mục tiêu thừa trái NT-RL-13 (L01-1-04), cộng chỗ chuyển nghe như mâu thuẫn "chưa biết" / "biết" (L01-1-06 → L01-1-07). |
| Trực quan hóa | 8 | Mốc 8: sơ đồ L01-1-05 và cây nhánh X 4 mang ý chính, nhưng L01-1-07 chỉ minh họa và thứ tự nước ở nhánh dưới phải đoán. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $Z$ và $Y$ được gắn với ván cờ, nhưng "$\mid Y=y$" chưa có nghĩa trên trang và không có dòng thay số (L01-1-02). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: các tính chất có hình làm chỗ dựa, còn "Mỗi nước đổi lựa chọn sau" mất hình ở trạng thái cuối (L01-1-06). |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: muốn nối tính chất ở L01-1-06 với mạch ở L01-1-05 phải tự đoán, và mạch 5–6 không có chỗ móc. |
