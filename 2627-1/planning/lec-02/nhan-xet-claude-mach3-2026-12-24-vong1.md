# Nhận xét của Claude CLI (thay Codex): mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 11 trang (L02-3-00, L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tính Markov và quá trình quyết định Markov hữu hạn" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/3

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L02-3-00, L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Mạch 3 (Tính Markov và MDP hữu hạn): góp ý trình bày, kiểm trình tự NT-RL-14 và chấm điểm

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở xe đua, tác tử chỉ thấy đèn báo, còn quỹ đạo thì dài dần. Vì vậy phải chọn giữ lại gì từ lịch sử để dự báo được phần thưởng và cái sẽ thấy ở bước sau. Phần này đi qua các bước sau:
- phản ví dụ "chỉ giữ đèn": cùng đèn tắt mà xác suất đèn sáng là 0 hoặc ½;
- định nghĩa tính Markov của một biểu diễn;
- mệnh đề: lịch sử và quan sát đầy đủ luôn đạt;
- phân loại quan sát đầy đủ và quan sát một phần;
- thử cửa sổ hữu hạn, vẫn không đạt;
- lấy mức nhiệt làm trạng thái để viết hàm động lực $p$, hai đại lượng suy ra từ $p$, rồi MDP hữu hạn.

**Vì sao cần "đủ để dự báo"?** Không rút ra được từ trang chiếu (L02-3-01 đến L02-3-10). Các trang chỉ nói "không đủ để dự báo". Không trang nào nói rằng cùng biểu diễn mà khác tương lai thì không gán được một giá trị cho biểu diễn đó. Sinh viên phải nhớ bảng "Cần: đủ để dự báo" ở L02-1-05.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán. Có bốn cách làm được dùng như phương pháp.

**(a) Kiểm tra tính Markov bằng hai lịch sử (L02-3-01, L02-3-02)**
- **Ý tưởng:** tìm hai lịch sử có cùng biểu diễn nhưng dự báo bước sau khác nhau.
- **Các bước:**
  1. Chọn biểu diễn, ở đây là "đèn".
  2. Lấy hai lịch sử cùng đèn tắt: một lịch sử lái chậm, một lịch sử lái nhanh ở bước đầu.
  3. Với mỗi lịch sử, suy ra xe đang ở đâu: chắc chắn ở Mát, hoặc Mát và Nóng mỗi nơi ½.
  4. Cho cùng một hành động (nhanh) và tính xác suất đèn sáng.
  5. Hai xác suất khác nhau thì biểu diễn không Markov.
- **Vì sao giải được vấn đề:** nếu mọi lịch sử cùng biểu diễn đều cho cùng dự báo, thì phần lịch sử bị bỏ đi không cần cho việc dự báo.
- **Khác cách trước ở đâu:** không nhìn riêng tín hiệu hiện tại mà so qua các lịch sử.
- **Không rút ra được từ trang chiếu (L02-3-02):**
  - $H_t$ gồm những thành phần nào và theo thứ tự nào;
  - ký hiệu $O_t$ là gì (xuất hiện lần đầu ở dòng ví dụ $O_2=1$);
  - $f$ cụ thể là "đèn cuối".

  Sinh viên phải ghép từ ngoặc "biểu diễn: đèn" và tiêu đề cột "đèn, lái, thưởng, đèn" ở hình L02-3-01. Điều kiện $f(h)=f(h')$ cũng không được thay số trên ví dụ.

**(b) Lịch sử đầy đủ và quan sát đầy đủ (mệnh đề L02-3-03, L02-3-04)**
- Giữ toàn bộ lịch sử: cùng biểu diễn tức là cùng lịch sử, nên hai dự báo trùng nhau.
- Thấy được trạng thái: cùng quan sát thì cùng trạng thái. Trạng thái cùng hành động quyết định bước sau, nên dự báo trùng nhau.
- Kể lại được từ trang.
- Vì sao cần giả thiết "tập quan sát, tập phần thưởng hữu hạn": không rút ra được từ trang chiếu (L02-3-03).

**(c) Cửa sổ quan sát (L02-3-06)**
- **Ý tưởng:** giữ một khung kích thước cố định, gồm hai quan sát cuối và lái, thưởng xen giữa, thay cho lịch sử dài dần.
- **Các bước:**
  1. Đặt khung lên hai lịch sử chỉ khác nhau ở đoạn nằm ngoài khung.
  2. Hàng dưới: Nóng ½; sau một lần chậm còn ¼.
  3. Dự báo là 0 so với ¼, nên không Markov.
- **Khác cách trước ở đâu:** so với "đèn", khung nhớ nhiều hơn; so với lịch sử, khung có kích thước cố định.
- **Không rút ra được từ trang chiếu (L02-3-06):**
  - Vì sao cần kích thước cố định: trang chỉ ghi "lịch sử dài dần".
  - Vì sao "m lớn hơn vẫn hỏng": chỉ đoán được từ mũi tên ½ → ¼.
  - Định nghĩa bằng chữ "m quan sát cuối" lệch với khung trong hình, vì khung có cả lái và thưởng.

**(d) Đặc tả môi trường thành MDP (L02-3-07 đến L02-3-09)**
- **Các bước:**
  1. Lấy mức nhiệt làm trạng thái.
  2. Ghi mỗi cạnh của đồ thị thành một giá trị $p(s',r\mid s,a)$.
  3. Gộp theo thưởng để có xác suất chuyển.
  4. Lấy trung bình thưởng để có phần thưởng kỳ vọng.
  5. Gom tập trạng thái, tập hành động và $p$ thành bộ $(\mathcal S,\mathcal A,p)$.
- **Vì sao được:** mức nhiệt Markov, nên một bảng theo $(s,a)$ dùng được cho mọi $t$ ("luôn ½").
- **Không rút ra được từ trang chiếu:**
  - (L02-3-08, L02-3-09) $\mathrm Q\notin\mathcal S$, nhưng bảng lại có $p(\mathrm Q\mid\mathrm N,\mathrm{nh})=1$. Vậy $s'$ chạy trên tập nào?
  - (L02-3-09) "Bảng động lực" là bảng nào?
  - (L02-3-08) $r(s,a)$ dùng để làm gì?

### 3. Các công thức chính

**Định nghĩa tính Markov (L02-3-02)**
- (1) là xác suất để thưởng kế bằng $r$ và biểu diễn kế bằng $x'$, khi biết cả lịch sử $h$ và hành động $a$.
- (2) là cùng xác suất đó, nhưng với lịch sử $h'$.
- Đòi (1) = (2) với mọi $t, a, r, x'$, tức biểu diễn thay được lịch sử khi dự báo.
- Thay số: (1) = 0, (2) = ½, nên đèn không Markov.
- Chỗ phải đoán:
  - $X_{t+1}$ ở đây chính là $O_2$;
  - hai lịch sử cùng cho $f=0$;
  - $H_1$ có bốn thành phần theo thứ tự (đèn, lái, thưởng, đèn).

**Hàm động lực (L02-3-07)**
- $p(s',r\mid s,a)$ là xác suất cùng lúc sang $s'$ và nhận $r$, khi đang ở $s$ và làm $a$.
- "$\forall t$" nghĩa là xác suất này không đổi theo thời gian.
- $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ chính là nhãn cạnh Mát → Nóng. Sinh viên phải tự nối với đồ thị, vì trang không vẽ.

**Xác suất chuyển (L02-3-08)**
- Cộng các xác suất có cùng $s'$ nhưng khác $r$.
- Ở xe đua mỗi $s'$ chỉ có một mức thưởng, nên tổng chỉ có một số hạng. Bảng cho đủ số.

**Phần thưởng kỳ vọng (L02-3-08)**
- Là thưởng trung bình của một bước: mỗi mức thưởng nhân với xác suất của nó.
- Thay số: $2\cdot\tfrac12+2\cdot\tfrac12=2$.
- Nó phục vụ việc gì: không rút ra được từ trang chiếu (L02-3-08).

**MDP hữu hạn (L02-3-09)**
- Ba thành phần: các trạng thái, các hành động, và $p$.
- $\mathrm Q$ nằm ngoài $\mathcal S$ nhưng vẫn làm trạng thái kế: không rút ra được từ trang chiếu (L02-3-08, L02-3-09).

**Những chỗ cần sửa trước, theo thứ tự ưu tiên**
1. L02-3-02: $H_t$, $O_t$, $f$ và điều kiện $f(h)=f(h')$.
2. L02-3-08, L02-3-09: $\mathrm Q\notin\mathcal S$ nhưng có $p(\mathrm Q\mid\cdot)$.
3. Liên hệ "đủ để dự báo" với "có một giá trị" (thiếu ở L02-3-01 đến L02-3-10).
4. L02-3-06: lý do của "m lớn hơn" và lý do cần kích thước cố định.
5. L02-3-08: mục đích của $r(s,a)$.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Không có trang "Thuật toán." nào trong bài. Mạch 3 là mạch khái niệm. |
| Mạch mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt (không chấm ở đây) | Bài toán ở L02-1-05; xe đua ở L02-1-06; Szepesvári (2010) ở L02-1-07; Gymnasium 1.4.0 ở L02-1-08. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch ở 3 chỗ** | L02-3-02: phát biểu trước trực giác. L02-3-03: mệnh đề không có trực giác hay ví dụ số đi trước. L02-3-08: không nêu vấn đề, phát biểu ngay. Các chỗ còn lại đúng thứ tự: L02-3-01 là vấn đề kèm số, L02-3-06 đi ví dụ rồi mới phát biểu, L02-3-07 có trực giác kèm số trước định nghĩa. |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt | L02-3-04 kiểm tính Markov; L02-3-10 kiểm $r(s,a)$. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (không chấm ở đây) | L02-6-12 và L02-6-13. Mạch 3 không có trang "Bài tập:", đúng luật vì không phải mạch thuật toán; các bài 02.9, 02.10, 02.19 ghi ở L02-7-05. |
| $v_\pi$, $q_\pi$ tính không qua Bellman | Đạt | Mạch 3 chuẩn bị $p(s'\mid s,a)$ và $r(s,a)$. L02-5-04 dùng chúng theo cách cộng kỳ vọng từng bước. |

Các chỗ lệch được tính vào "Mạch dẫn dắt" ở dưới.

---

## Nhận xét và đề xuất theo trang

**L02-3-01, ví dụ đèn báo**
- Điểm mạnh:
  - Hai lịch sử đặt cạnh nhau, hai xác suất 0 và ½ có đường suy ("xe ở").
  - Có hàng đối chứng "thấy mức nhiệt".
- Đề xuất:
  - Đổi tiêu đề cột "đèn, lái, thưởng, đèn" thành $O_0, A_0, R_1, O_1$, giống L02-3-06, và ghi trên ngoặc lớn "lịch sử $H_1$".
  - Đổi ngoặc trái thành "$X_1=f(H_1)$: đèn cuối".
  - Bỏ hai nhãn "4 thành phần".
  - Thay dòng "Đèn tắt ở Mát, Nóng, sáng ở Quá nhiệt.", vốn trùng chú giải "M, N: đèn tắt; Q: đèn sáng" trong hình, bằng: "Cùng đèn tắt, tương lai khác: một giá trị cho 'đèn tắt' không xác định." Số âm tiết vẫn dưới trần 30.

**L02-3-02, định nghĩa tính Markov**
- Đưa dòng "Trực quan. Cùng biểu diễn thì cùng dự báo." lên trên Định nghĩa, giống L02-3-07.
- Thêm dòng (0) vào đầu khối aligned: $f(0,\mathrm{ch},1,0)=f(0,\mathrm{nh},2,0)=0$. Khối vẫn là một công thức hiển thị.
- Sau khi sửa, sinh viên thấy đủ ba vế: cùng biểu diễn, cùng hành động, khác dự báo.

**L02-3-03, mệnh đề**
- Thay "Hai biểu diễn luôn đạt." bằng một dòng trực giác bám ví dụ: "Trực quan. Giữ cả lịch sử thì không mất gì; thấy mức nhiệt thì như hàng đối chứng ở ví dụ đèn."
- Giả thiết hữu hạn: thêm vế "để mọi xác suất là tổng hữu hạn", hoặc giải thích ở ghi chú.

**L02-3-04, ý tưởng chứng minh**
- Viết "Nhắc lại" cho cụ thể: "Nhắc lại: nhãn cạnh trên đồ thị chỉ phụ thuộc nút và hành động."
- Sửa ý (b) thành một chuỗi: "cùng quan sát ⇒ cùng nút ⇒ cùng cạnh ra ⇒ cùng dự báo".
- Câu hỏi: đổi "hỏng" thành "trái giả thiết của phần nào".

**L02-3-05, so sánh quan sát đầy đủ và một phần**
- Thẻ "Cờ vua, kèm quyền nhập thành" vẫn chưa quan sát đầy đủ theo đúng nghĩa: còn quyền bắt tốt qua đường, luật 50 nước và luật hòa lặp ba lần đều cần lịch sử.
- Thay bằng Tic-tac-toe "thấy cả bàn". Thẻ này đã có ở L02-1-05 và không có ngoại lệ.

**L02-3-06, cửa sổ quan sát**
- Sửa định nghĩa: "$m$ quan sát cuối, kèm lái và thưởng xen giữa", cho khớp khung hình.
- Câu dẫn: "Lịch sử dài dần, số lịch sử khác nhau tăng mãi; cần kích thước cố định". Câu này nối sang "các tập hữu hạn" ở L02-3-09.
- Thay nhãn "m lớn hơn vẫn hỏng" bằng "thêm một lần chậm: Nóng ×½, không về 0".
- Thay dòng cuối, vì hai số 0 và ¼ đã có trong hình, bằng: "Mọi $m$: có hai lịch sử cùng cửa sổ, khác dự báo."

**L02-3-07, hàm động lực**
- Đây là chỗ cần thêm hình nhất. Vẽ đồ thị xe đua thu nhỏ, tô cạnh Mát → Nóng.
- Gắn màu (1) đến (4) lên chính đồ thị:
  - nút Nóng là (1) $s'$;
  - "+2" là (2) $r$;
  - nút Mát là (3) $s$;
  - "nh" là (4) $a$;
  - "½" là giá trị của $p$.
- Chú thích: "$p$ là nhãn cạnh". Hình thay cho dòng "(1) trạng thái kế · …", nên số âm tiết vẫn dưới trần 30.
- Viết Trực quan thành: "Từ đây tác tử thấy mức nhiệt: Mát–nhanh sang Nóng luôn ½, thưởng 2." Câu này nêu rõ giả thiết quan sát đầy đủ cho phần sau.

**L02-3-08, xác suất chuyển và phần thưởng kỳ vọng**
- Trang có hai ký hiệu mới, vượt trần "≤ 1 phần tử mới", và không nêu vấn đề.
- Đề xuất tách thành hai trang:
  - "Xác suất chuyển": câu dẫn "Đoán trạng thái kế, bỏ qua thưởng". Tô hai ô $p(\mathrm M\mid\mathrm M,\mathrm{nh})=p(\mathrm M\mid\mathrm N,\mathrm{ch})=\tfrac12$ và ghi "dùng khi tính giá trị". Đây là điều làm L02-5-04 tính được.
  - "Phần thưởng kỳ vọng": câu dẫn "Thưởng trung bình một bước", kèm hàng $r$ có dòng thay số.
- Deck hiện có 71 trang. Tách trang sẽ đưa deck lên 72, đúng trần.

**L02-3-09, MDP hữu hạn**
- Thay "Bảng động lực mô tả môi trường." bằng "Trạng thái, hành động và $p$ đủ mô tả môi trường."
- Thêm nhãn hình dưới Q: "chỉ làm trạng thái kế". Hoặc thêm dòng "Ký hiệu: $s'$ có thể là trạng thái kết thúc $\mathrm Q$".
- Ghi rõ tập phần thưởng cũng hữu hạn, cho khớp giả thiết ở L02-3-03.
- Hình "môi trường → hai kiểu quan sát" rất tốt, nên giữ nguyên.

**L02-3-10, câu hỏi**
- Câu hỏi có các phương án nhiễu hợp lý: 2 là giá trị cũ, 5 là cộng không trọng số.
- Câu chuyển mạch nên nối với MDP vừa học: "Lái chậm mãi: $r(\mathrm M,\mathrm{ch})=1$ mỗi bước, tổng vô hạn."

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L02-3-01 đến L02-3-10: không trang nào nối "đủ để dự báo" với "mỗi biểu diễn có một giá trị", nên lý do của mạch nằm ở L02-1-05. Sửa bằng dòng cuối mới ở L02-3-01.

**Hiểu trực quan thuật toán** (chấm theo cách đặc tả bài toán)
- L02-3-02: $H_t$, $O_t$, $f$ không được nêu trên trang. Sửa bằng tiêu đề cột ở hình L02-3-01 và dòng (0) trong khối aligned.
- L02-3-08, L02-3-09: $\mathrm Q\notin\mathcal S$ mâu thuẫn bề ngoài với $p(\mathrm Q\mid\mathrm N,\mathrm{nh})=1$.
- L02-3-06: định nghĩa bằng chữ lệch với khung hình.

**Mạch dẫn dắt**
- L02-3-02: định nghĩa đi trước trực giác, lệch NT-RL-14.
- L02-3-03: mệnh đề không có trực giác hay ví dụ đi trước, lệch NT-RL-14.
- L02-3-08: không nêu vấn đề, lệch NT-RL-14. Trang còn có hai phần tử mới.
- L02-3-06 sang L02-3-07: chuyển sang mức nhiệt mà không nêu giả thiết; "cần kích thước cố định" thiếu lý do.
- L02-3-09: "bảng động lực" chưa được định nghĩa.
- Văn phong: "hỏng" ở L02-3-04 và L02-3-06 thay cho thuật ngữ "không có tính Markov" hay "trái giả thiết".

**Trực quan hóa**
- L02-3-07: hàm động lực chỉ có công thức, không nối với đồ thị mà sinh viên đã biết.
- L02-3-04: chuỗi suy luận viết bằng chữ.

**Liên kết ví dụ–toán**
- L02-3-02: điều kiện $f(h)=f(h')$ không được thay số.
- L02-3-08: $r(s,a)$ có số nhưng không có nghĩa sử dụng.
- L02-3-05: thẻ cờ vua đặt ở nhóm quan sát đầy đủ nhưng chưa đúng hẳn.

**Cân bằng trực giác–chứng minh**
- L02-3-06: "m lớn hơn vẫn hỏng" không có lý do.
- L02-3-03: giả thiết hữu hạn không có lý do (nhỏ).

**Từ lý thuyết đến thuật toán**
- L02-3-08: $p(s'\mid s,a)$ và $r(s,a)$ không gắn với mục tiêu con là tính giá trị ở mạch 5 (cùng bài, được phép dẫn).

## Câu hỏi cho tác giả

1. Mạch chỉ phát biểu tính Markov cho một bước. Lý do để "biểu diễn Markov thì giá trị là hàm của biểu diễn" được dùng ở L02-7-02 nhưng không có trên mặt trang. Thêm một trang "Ý tưởng chứng minh" cho ý này cần thêm một trang. Nếu đã dùng chỗ trống cuối để tách L02-3-08 thì deck lên 73, vượt trần 72. Tác giả muốn dùng chỗ trống đó cho việc tách L02-3-08, hay cho trang ý tưởng chứng minh này?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy được việc cần một biểu diễn đủ để dự báo, nhưng lý do "để có một giá trị" phải lấy từ L02-1-05, ngoài mạch. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể lại được cách kiểm Markov và cách đặc tả MDP, nhưng $H_t$, $O_t$, $f$ (L02-3-02) và $\mathrm Q\notin\mathcal S$ (L02-3-08, L02-3-09) phải đoán. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng, nhưng lệch trình tự NT-RL-14 ở L02-3-02, L02-3-03, L02-3-08 và chuyển L02-3-06 → L02-3-07 thiếu giả thiết. |
| Trực quan hóa | 8 | Mốc 8: hình ở L02-3-01, L02-3-06, L02-3-09 mang ý chính, còn hàm động lực L02-3-07 chỉ có công thức. |
| Liên kết ví dụ–toán | 8 | Mốc 8: có dòng thay số cho định nghĩa, $p$ và $r$, còn $f(h)=f(h')$ chưa thay số và $r(s,a)$ chưa có nghĩa sử dụng. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định nghĩa và mệnh đề có cả trực giác lẫn ý tưởng chứng minh, còn "m lớn hơn vẫn hỏng" (L02-3-06) thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: thấy tính Markov sinh ra hàm động lực, còn $p(s'\mid s,a)$ và $r(s,a)$ ở L02-3-08 không gắn với mục tiêu tính giá trị. |
