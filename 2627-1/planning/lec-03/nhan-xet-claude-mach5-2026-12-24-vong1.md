# Nhận xét của Claude CLI (thay Codex): mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 7 trang (L03-5-00, L03-5-01, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-5-06).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thứ tự giữa các chính sách và giá trị tối ưu" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/5

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L03-5-00, L03-5-01, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-5-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý mạch 5: Thứ tự giữa các chính sách và giá trị tối ưu (L03-5-00 … L03-5-06)

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Mạch 4 đã cho tính $v_\pi$ của bất kỳ chính sách nào, kể cả chọn đều. Bước tiếp theo là tìm chính sách tốt nhất. Giá trị là một vector, mỗi trạng thái một số, nên muốn so hai chính sách phải có quy ước trước: π tốt hơn hoặc bằng π′ khi không kém ở mọi trạng thái. Với quy ước này có những cặp không so được (L03-5-02, L03-5-03). Từ đó mạch định nghĩa giá trị tối ưu: ở từng trạng thái, lấy cận trên trên mọi chính sách, kể cả ngẫu nhiên. Chính sách tối ưu là chính sách đạt giá trị đó ở mọi trạng thái cùng lúc. Khi γ = 0, π1 là chính sách tối ưu (L03-5-04, L03-5-05). Mạch đi từ bảng bốn chính sách ở γ = ½ tới định nghĩa π\*, và dừng ở chỗ: ngoài γ = 0, chưa so được với vô số chính sách (L03-5-06).

Chỗ không kể lại được:
- **Vì sao so theo từng trạng thái mà không theo tổng hay theo trạng thái xuất phát:** không rút ra được từ trang chiếu (L03-5-03, L03-5-06). Phương án (b) ở L03-5-06 bị loại mà trang không nêu lý do.
- **Vì sao phải xét cả chính sách ngẫu nhiên, tức vì sao bài toán khó:** L03-5-01 tự trả lời ngay ("π1 lớn nhất"). Ý "còn vô số chính sách" chỉ xuất hiện ở L03-5-04 ("kể cả ngẫu nhiên") và ở dòng cuối L03-5-06. Trang bài toán không cho thấy vì sao cần cả mạch này.
- **Vì sao đổi sang γ = 0:** L03-5-02 ghi "Mọi cặp trên so sánh được". Câu này nằm ngay cạnh bốn dòng ở γ = 0, mà trong bốn dòng đó cặp luôn chậm (1; 1) và luôn nhanh (2; −10) lại không so được. Đọc theo bố cục, câu tự mâu thuẫn. Muốn hiểu phải nhớ rằng "trên" là bảng của trang trước.

### 2. Các phương pháp xuất hiện

Mạch này không có thuật toán mới. Có ba thao tác.

**(a) So hai chính sách qua đánh giá (L03-5-01, L03-5-02).**
- Ý tưởng: tính giá trị của từng chính sách, rồi so từng trạng thái.
- Các bước: chạy ĐÁNH-GIÁ-GIẢI-HỆ cho mỗi chính sách để có một cặp số (Mát; Nóng). Đặt các cặp cạnh nhau. Một chính sách hơn chính sách kia khi không kém ở cả Mát lẫn Nóng. Nếu mỗi bên hơn một trạng thái thì cặp đó không so được.
- Vì sao giải được vấn đề: giá trị của chính sách là kết quả đã tính được nhờ mạch 4.
- Khác mạch trước: mạch 4 dừng ở một chính sách; ở đây nhiều vector được đặt cạnh nhau.
- Giới hạn (trang có nêu ở L03-5-06): chỉ làm được với một danh sách hữu hạn.

**(b) Chặn trên khi γ = 0 (L03-5-04).**
- Ý tưởng: khi γ = 0, giá trị chỉ là thưởng một bước, lấy trung bình theo xác suất chọn hành động, nên không vượt thưởng lớn nhất ở trạng thái đó.
- Các bước: ở mỗi trạng thái, liệt kê thưởng của từng hành động. Chính sách nào cũng chỉ trộn các thưởng này, nên giá trị của nó không vượt thưởng lớn nhất. Chính sách chọn đúng hành động có thưởng lớn nhất ở mọi trạng thái (π1) thì đạt đúng cận, nên giá trị tối ưu là (2; 1).
- Vì sao giải được vấn đề: cận này đúng với mọi chính sách, kể cả vô số chính sách ngẫu nhiên, nên không cần liệt kê từng chính sách.
- Chỗ thiếu: lý do "trung bình có trọng số không vượt số lớn nhất" chỉ là dấu ≤, trang không có lời giải thích. Không rút ra được từ trang chiếu (L03-5-04). Bước "chặn được và có chính sách đạt cận, vậy cận chính là sup" phải tự suy.

**(c) Đọc chính sách tối ưu trên mặt phẳng giá trị (L03-5-05).**
- Ý tưởng: mỗi chính sách là một điểm. Giá trị tối ưu là góc trên–phải tạo bởi cực đại theo từng trục. Chính sách tối ưu phải nằm đúng ở góc đó.
- Đọc được trên hình: vạch dọc "cao nhất ở Mát", vạch ngang "cao nhất ở Nóng", ngôi sao v\*, và π1 trùng ngôi sao.
- Không rút ra được từ trang chiếu (L03-5-05):
  - Có luôn tồn tại chính sách nằm ở giao điểm không. Lưu ý chỉ nói "π\* phải ở giao điểm".
  - π1 có được từ đâu. Thực ra π1 ghép hành động của luôn nhanh ở Mát với hành động của luôn chậm ở Nóng, nhưng trang không nói.
  - Vì sao mọi chính sách nằm trong hình chữ nhật [1; 2] × [−10; 1].

### 3. Các công thức chính

- **$\pi\ge\pi'$ ⇔ $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi s (L03-5-03).** So từng tọa độ. "Thứ tự bộ phận" chỉ được hiểu qua ví dụ "luôn nhanh và luôn chậm không so sánh được". Lý do chọn tiêu chí này: không rút ra được từ trang chiếu.
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ (L03-5-04).**
  - Π: mọi chính sách trên trạng thái, kể cả ngẫu nhiên.
  - sup: "cận trên đúng, lấy riêng ở từng trạng thái", tức chính sách cho số lớn nhất ở Mát có thể khác chính sách cho số lớn nhất ở Nóng.
  - Vì sao dùng sup mà không dùng max (Π vô hạn, chưa biết cực đại có đạt được không): không rút ra được từ trang chiếu.
- **$q_*(s,a)=\sup_\pi q_\pi(s,a)$ (L03-5-04).** Hành động đầu ấn định, phần sau lấy cận trên. Trong mạch không có con số nào của $q_*$. Phải tự suy từ dấu ngoặc "= q_π = q\*" và các số ở L03-5-02 để ra $q_*(\mathrm M,\cdot)=(1;2)$, $q_*(\mathrm N,\cdot)=(1;-10)$.
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$, γ = 0 (L03-5-04).**
  - $\pi(a\mid s)$ là trọng số chọn hành động.
  - $r(s,a)$ là thưởng một bước, cũng là $q_\pi$ và $q_*$, vì khi γ = 0 sau bước đầu không còn gì phụ thuộc π. Ý này suy được từ L03-2-04.
  - Dấu ≤: lý do không có trên trang. Không có dòng thay số, ví dụ chọn đều ở Mát cho ½·1 + ½·2 = 1,5 ≤ 2.
- **$v_{\pi_*}=v_*$ ở mọi trạng thái (L03-5-05).** Giá trị của π\* trùng giá trị tối ưu ở mọi tọa độ cùng lúc. Hình cho thấy rõ.

## Kiểm trình tự NT-RL-14 của cả bài (chỉ chấm mạch 5)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 ("chuỗi hình học cần thưởng kỳ vọng không đổi") | Đạt |
| 2. Ví dụ chung | L03-1-06, xe đua, có nguồn CS188 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08, tồn kho (Szepesvári 2010), backgammon (Bertsekas 2020) | Đạt. Ngoài phạm vi chấm: "Vấn đề trung tâm" (L03-1-07) chen giữa ví dụ và ứng dụng |
| 4. Tính chất | Mạch 2 (Bellman kỳ vọng), mạch 3 (dạng ma trận, nghiệm duy nhất khi γ < 1) | Đạt |
| 5. Ý tưởng, kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … 4-06 | Đạt |
| 8. Cài đặt, không mã | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Bài tập; bài tổng hợp có lời giải ở cuối mạch nội dung cuối | L03-4-10; L03-6-12, 6-13 | Đạt |

Các yêu cầu khác:
- Mạch nội dung nào cũng có "Câu hỏi:". Mạch 5 có ở L03-5-06.
- Ranh giới với Bài 02 được giữ: mạch 5 chỉ dùng $v_\pi$, $q_\pi$ đã nhắc ở L03-1-02 và không định nghĩa lại.
- Giả thiết γ ∈ [0, 1), MDP hữu hạn: các giá trị γ = 0 và γ = ½ đều nằm trong giả thiết.
- Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-6-05, L03-7-03), không chứng minh. Đúng như ghi chú.

**Trình tự khái niệm của mạch 5** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):

| Bước | Trang | Đánh giá |
|---|---|---|
| Vấn đề | L03-5-01 | Lệch: trang tự trả lời ("π1 lớn nhất"), không nêu chỗ khó (giá trị là vector; vô số chính sách ngẫu nhiên) |
| Trực giác, ví dụ có số | L03-5-02 | Đạt cho khái niệm thứ tự. Câu chuyển sang γ = 0 tự mâu thuẫn |
| Phát biểu | L03-5-03 | Đạt, nhưng chỉ có chữ |
| Phát biểu v\*, q\* | L03-5-04 | **Lệch**: định nghĩa đứng trước trực giác γ = 0 |
| Phát biểu π\* | L03-5-05 | **Lệch**: định nghĩa đứng trước hình |
| Vận dụng | L03-5-04 (v\* = (2; 1)), L03-5-05 | Đạt |
| Kiểm tra | L03-5-06 | Đạt |

Ba trang định nghĩa liền nhau (5-03, 5-04, 5-05), hai trong ba đặt phát biểu trước trực giác. Đây là điểm trừ chính của "Mạch dẫn dắt".

## Nhận xét và đề xuất theo trang

Deck hiện có 69/72 trang và 7/8 mạch. Mọi đề xuất dưới đây sửa trong 7 trang hiện có, không thêm trang.

### L03-5-01: Bài toán

Vấn đề:
- Trang trả lời luôn câu hỏi ở tiêu đề, nên sinh viên không thấy vì sao cần ba định nghĩa tiếp theo.
- Hai dòng dẫn xuất dùng chuỗi hình học và một phương trình đơn, trong khi dòng đầu ghi "ĐÁNH-GIÁ-GIẢI-HỆ".
- Chính sách thứ năm của ví dụ (chọn đều) đã được tính ở L03-4-09, nhưng vắng mặt ở đây.

Đề xuất:
- Thêm hàng $\pi_{\mathrm{deu}}$: "đều | đều | 1,41 | −4,94" (số lấy từ L03-4-09).
- Giữ chữ đậm cho hàng π1. Tô cặp π2 – chọn đều bằng hai màu: π2 hơn ở Mát (2 > 1,41), chọn đều hơn ở Nóng (−4,94 > −10). Như vậy ngay ở γ = ½ đã có một cặp không so được, dùng số có sẵn.
- Bỏ hai dòng dẫn xuất. Chúng là công thức hiển thị nên bỏ đi không làm giảm số âm tiết, nhưng trang gọn hơn.
- Thay câu cuối bằng: "π1 hơn bốn chính sách tất định; còn vô số chính sách ngẫu nhiên." Ước khoảng 37 âm tiết, dưới trần 40.

### L03-5-02: Ví dụ không so sánh được, γ = 0

- Thay câu "Mọi cặp trên so sánh được; thử γ = 0…" bằng: "γ = 0: giá trị là thưởng một bước, tính tay cho mọi chính sách." Lý do đổi γ khi đó là tính được v\* bằng tay, đúng là việc mà L03-5-04 và 5-05 cần.
- Bỏ dòng $v_{\pi_2}$: hình không có π2 và trang không dùng tới.
- Trên hình, mũi tên "hơn" không rõ chiều. Thay bằng dấu ">" đặt giữa hai cột (Mát: "nh > ch"; Nóng: "ch > nh").
- Câu cuối: "π_nh hơn ở Mát, π_ch hơn ở Nóng; π1: hành động tốt hơn ở từng trạng thái." Câu này giải thích cột π1 tô đặc chạm vạch "cao nhất" ở cả hai nhóm. Ước khoảng 30 âm tiết, đúng trần trang có hình.

### L03-5-03: Định nghĩa thứ tự

Trang hiện chỉ có chữ, trong khi thứ tự bộ phận là một cấu trúc có hình học tự nhiên.

Hình đề xuất: mặt phẳng giá trị γ = 0, cùng trục và cùng ký hiệu điểm với L03-5-05.
- Hai điểm π_ch (1; 1) hình tròn và π_nh (2; −10) hình vuông.
- Góc phần tư trên–phải của π_ch tô nhạt, nhãn "≥ π_ch". Làm tương tự cho π_nh bằng màu khác.
- Mỗi điểm nằm ngoài góc phần tư của điểm kia; nhãn "không so sánh được".
- π1 (2; 1) hình thoi nằm trong cả hai góc phần tư.

Chữ trên trang:
- Định nghĩa: bỏ ngoặc "(tốt hơn hoặc bằng)".
- "≥ là thứ tự bộ phận (partial order)."
- Thêm "Ý nghĩa: hơn với mọi trạng thái xuất phát." Dòng này lấp chỗ trống "vì sao không so theo tổng".

Ước khoảng 28 âm tiết. Các nhãn hình đều ngắn hơn 5 âm tiết nên không tính.

### L03-5-04: Giá trị tối ưu

- Đổi thứ tự hiện:
  - Bấm 0: phần trực quan γ = 0.
  - Bấm 1: định nghĩa.
  - Bấm 2: "π1 đạt cận".
- Trực quan: viết thành một khối hai dòng. Dòng chung giữ nguyên. Dòng thay số ở Mát: $\pi(\mathrm{ch}\mid\mathrm M)\cdot1+\pi(\mathrm{nh}\mid\mathrm M)\cdot2\le2$, ví dụ chọn đều cho 1,5. Đặt nhãn dưới dấu ≤: "trung bình ≤ lớn nhất".
- Sửa khoảng trắng: hiện $\pi(a\mid s)$ và $r(s,a)$ cách xa nhau, trông như hai số hạng riêng.
- Chú thích (1): "sup: Π vô hạn, chưa chắc đạt; lấy riêng từng trạng thái".
- Thêm bảng 2×2 cho $q_*$ ở γ = 0: hàng Mát, Nóng; cột chậm, nhanh; các ô 1 | 2 và 1 | −10. Bảng cho (2) một nghĩa bằng số, dùng cùng mẫu với bảng $q_*$ ở L03-6-08 để sinh viên nhận ra khi gặp lại. Số trong ô bảng không tính âm tiết.

### L03-5-05: Chính sách tối ưu

- Hiện hình trước, định nghĩa sau. Thứ tự lớp: bốn điểm và hình chữ nhật, rồi hai vạch cực đại và ngôi sao, rồi π1 trùng ngôi sao, cuối cùng là dòng định nghĩa.
- Hình đang có hai vùng tô (vùng xanh dưới–trái ngôi sao và hình chữ nhật xám) nhưng chỉ một nhãn "π1 tối ưu", nên khó biết vùng nào nghĩa là gì. Đề xuất giữ một vùng: hình chữ nhật "mọi chính sách". Hình chữ nhật nằm trọn trong góc dưới–trái của ngôi sao, tức π1 ≥ mọi chính sách.
- Thêm vào hình chữ nhật một nhãn ngắn cho lý do: "mỗi tọa độ: trung bình hai thưởng".
- Thêm hai mũi tên tới ngôi sao:
  - Từ π_ch, ngang, nhãn "Mát → nhanh".
  - Từ π_nh, dọc, nhãn "Nóng → chậm".

  Hai mũi tên cho thấy π1 ghép hành động tốt nhất ở từng trạng thái, và báo trước chính sách tham lam ở mạch 6.
- Thay Lưu ý: "Lưu ý: γ = 0 có π\* nhờ ghép từng trạng thái; γ > 0 cần phương trình tối ưu." Số âm tiết tương đương câu cũ, và trả lời câu hỏi "π\* có tồn tại không" mà không chứng minh.

### L03-5-06: Câu hỏi

- Thống nhất nhãn phương án: (A), (B), (C), khớp với "Lời giải: (C)".
- Viết phương án theo ký hiệu vừa định nghĩa: "(A) π ≥ π′", "(B) π′ ≥ π, vì tổng lớn hơn". Cách viết này kiểm đúng định nghĩa và bớt âm tiết.
- Lời giải: "(C): mỗi bên hơn một trạng thái; v\* lấy cực đại từng trạng thái." Như vậy vế "v\* ≥ (3; 2)" có lý do.
- Dòng cuối: "γ > 0: chưa có cách so π1 với vô số chính sách." Dòng này nối thẳng vào L03-6-01.

## Điểm trừ của "Mạch dẫn dắt"

1. **L03-5-04, L03-5-05:** phát biểu đứng trước trực giác và ví dụ, lệch trình tự khái niệm. Sửa bằng cách đổi thứ tự hiện như đã đề xuất.
2. **L03-5-01:** trang vấn đề tự trả lời và không nêu chỗ khó (vector; vô số chính sách ngẫu nhiên).
3. **L03-5-01 → L03-5-02:** câu chuyển "Mọi cặp trên so sánh được" đặt cạnh bốn vector ở γ = 0, trong đó có cặp không so được. Lý do đổi γ bị hiểu sai.
4. **L03-5-03 → L03-5-04:** chuyển từ so hai chính sách sang "sup trên mọi chính sách, kể cả ngẫu nhiên" mà không có câu dẫn vì sao.

## Câu hỏi cho tác giả

1. **TB25, "một cách tham số hóa":** mạch 5 dùng γ = 0 cho bốn trang (5-02 … 5-05), cùng với γ = 1 ở L03-3-07 và γ = 0,9 ở L03-6-08. Đổi γ trên cùng ví dụ có được coi là vẫn "một cách tham số hóa" không? Nếu không, mạch 5 phải dựng lại hoàn toàn ở γ = ½ và mất v\* tính tay được. Báo cáo không trừ điểm vì việc này.
2. **Π hạn chế trong chính sách dừng trên trạng thái**, theo giả thiết chung ở L03-1-02. Định nghĩa chuẩn của v\* lấy sup trên mọi chính sách, kể cả chính sách phụ thuộc lịch sử. Tác giả có muốn thêm một dòng dẫn nguồn (Szepesvári, 2010, đã có trong danh mục) rằng hạn chế này không làm mất tính tổng quát không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy cần một quy ước so sánh (5-02), nhưng L03-5-01 tự trả lời; lý do so theo từng trạng thái và lý do phải xét vô số chính sách ngẫu nhiên không có trên trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: so qua đánh giá và chặn trên ở γ = 0 kể lại được, nhưng bước then chốt "trung bình ≤ cực đại" ở L03-5-04 chỉ là dấu ≤, không có lời. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng 5-04 và 5-05 đặt phát biểu trước trực giác, câu chuyển ở 5-02 tự mâu thuẫn, và bước sang sup trên Π ở 5-04 không có lý do. |
| Trực quan hóa | 8 | Mốc 8: biểu đồ cột (5-02) và mặt phẳng giá trị (5-05) mang ý chính, nhưng thứ tự bộ phận (5-03) và phép chặn (5-04) chỉ có chữ; chú giải vùng tô ở 5-05 không rõ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: 5-02 thay số đủ từng số hạng, nhưng công thức chặn ở 5-04 không có dòng thay số và $q_*$ không có con số nào. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: v\* = (2; 1) có cả trực giác lẫn lập luận chặn và đạt, nhưng sự tồn tại của π\* không được nhắc trong mạch (kể cả dẫn nguồn), bước "đạt cận thì bằng sup" phải tự suy. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: mạch nối với ĐÁNH-GIÁ-GIẢI-HỆ (5-01) và có câu móc sang mạch 6, nhưng không chỉ ra phép chặn "trung bình ≤ cực đại" chính là mầm của chứng nhận tối ưu. |
