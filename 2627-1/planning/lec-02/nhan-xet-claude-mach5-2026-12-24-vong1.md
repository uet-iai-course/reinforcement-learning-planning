# Nhận xét của Claude CLI (thay Codex): mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 12 trang (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, giá trị trạng thái và giá trị hành động" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/5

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý mạch 5: Chính sách, giá trị trạng thái và giá trị hành động (L02-5-00 → L02-5-11)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch trước kết thúc bằng câu "Cùng cách lái, lợi tức là ngẫu nhiên". Ở L02-5-01 em thấy cách lái "nhanh ở Mát, chậm ở Nóng" cho lợi tức từ 3 tới 4, tùy may rủi. Vì vậy cần một con số duy nhất cho mỗi cách lái và mỗi trạng thái xuất phát, tức lợi tức trung bình, gọi là giá trị. Mạch đi theo thứ tự: định nghĩa chính sách, rồi xác suất của quỹ đạo, rồi trung bình lợi tức ($v_\pi$). Sau đó mạch ấn định hành động đầu để có $q_\pi$, và cuối cùng dùng các con số này để chọn hành động (dự đoán và điều khiển).

Hai chỗ em không tự kể được:
- Vì sao phải lấy trung bình mà không so luôn khoảng lợi tức: **không rút ra được từ trang chiếu (L02-5-01)**. Trên trang, mọi lần chạy của $\pi_1$ (3 tới 4) đều hơn luôn chậm (2), nên phép so đã xong mà chưa cần trung bình. Trang cũng không có câu "cần một số để so".
- Vì sao cách lái chỉ cần trạng thái hiện tại: **không rút ra được từ trang chiếu (L02-5-02)**. Trang nêu điều này như một sự thật, không nối với tính Markov của mạch 3.

### 2. Các phương pháp xuất hiện

**(a) Tính giá trị theo phân phối trạng thái từng bước (L02-5-03, L02-5-04, L02-5-06)**
- Ý tưởng: thay vì liệt kê vô số quỹ đạo, tính thưởng trung bình ở từng bước rồi cộng lại có trọng số.
- Các bước:
  - Vẽ cây: ở mỗi tầng, tác tử chọn theo chính sách rồi môi trường rẽ nhánh. Xác suất một nhánh là tích các xác suất trên đường đi.
  - Gom các lá cùng trạng thái để được xác suất xe ở Mát hay Nóng tại mỗi bước.
  - Từ xác suất đó, lấy thưởng trung bình của bước ấy.
  - Nhân với trọng số chiết khấu của bước rồi cộng tất cả.
- Vì sao giải được: kỳ vọng của tổng bằng tổng các kỳ vọng. Với $\pi_1$, từ Mát hay Nóng, bước sau đều ở Mát với xác suất ½, nên từ bước 1 thưởng trung bình luôn là 1,5 và chuỗi cộng gọn được.
- Khác mạch 4: mạch 4 tính lợi tức của **một** quỹ đạo bằng cách tính ngược từ cuối. Ở đây là trung bình trên **mọi** quỹ đạo, tính xuôi theo bước.
- Chỗ không kể được: "đổi được" ở L02-5-04 là đổi chỗ cái gì với cái gì (kỳ vọng với tổng vô hạn) thì **không rút ra được từ trang chiếu (L02-5-04)**. Trang cũng không nêu thành quy trình chung; em chỉ có một lần tính trên $\pi_1$.

**(b) Ấn định hành động đầu (L02-5-07 → L02-5-09)**
- Ý tưởng: muốn biết một hành động khác ở Mát có tốt hơn không thì cho làm hành động đó đúng một lần, sau đó quay lại theo $\pi_1$.
- Các bước: bước 0 lấy thưởng của hành động ấn định. Bước 1 xe ở Mát chắc chắn nên $\pi_1$ chọn nhanh, được 2. Từ bước 2 trở đi giống hệt $\pi_1$ (1,5). Đặt hai hàng "chậm trước" và "nhanh trước" cạnh nhau thì chỉ khác ở hai cột đầu.
- Vì sao giải được: chỉ một bước bị lệch nên phần sau dùng lại được kết quả cũ. Phép so 3,5 > 2,75 trả lời "ở Mát giữ nhanh".
- Khác (a): (a) cho mỗi trạng thái một số; (b) cho mỗi cặp trạng thái và hành động một số, nên so được các hành động.
- Chỗ dễ hiểu sai: câu dẫn L02-5-07 viết "Thử đổi $\pi_1$ ở Mát sang chậm". Đổi hẳn như vậy thì được luôn chậm, giá trị 2 (L02-5-05), không phải 2,75. Em chỉ gỡ được nhờ dòng cuối "lệch một bước".

**(c) Dự đoán và điều khiển (L02-5-10)** là cặp khái niệm, không phải thuật toán: dự đoán là tính số cho chính sách cho trước, điều khiển là so các số đó để tìm chính sách có giá trị lớn nhất ở mọi trạng thái. Kể lại được. Tuy vậy thẻ "3,5 > 2: $\pi_1$ hơn" chỉ so ở Mát, trong khi mũi tên ghi "ở mọi trạng thái". Thiếu số ở Nóng.

### 3. Các công thức chính

- **$\pi(a\mid s)\ge0,\ \sum_a\pi(a\mid s)=1$ (L02-5-02):** ở mỗi trạng thái, chính sách là một bảng xác suất chọn từng hành động, các xác suất cộng lại bằng 1. Kể lại được. Ký hiệu $\mathcal A(s)$ ("hợp lệ") là ký hiệu mới, không dùng lại ở đâu trong mạch. Hàng "$\pi$ ngẫu nhiên" chỉ có dòng Mát, nên em không thấy một chính sách đầy đủ, và hàng này cũng không được dùng về sau.
- **$\Pr_\pi(\text{đoạn quỹ đạo}\mid S_0)=\prod\pi\cdot p$ (L02-5-03):** (1) xác suất tác tử chọn hành động ở trạng thái hiện tại; (2) xác suất môi trường trả thưởng và trạng thái kế. Nhân dọc nhánh được xác suất nhánh, ví dụ $1\cdot\frac12\cdot1\cdot\frac12=\frac14$. Kể lại được. Trang không nói kết luận rút ra từ công thức: biết $\pi$ và $p$ là biết phân phối của lợi tức, nên trung bình xác định.
- **$\mathbb E_{\pi_1}[G_0\mid S_0=\mathrm M]=\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ (L02-5-04):** (1) trọng số chiết khấu của bước $k$; (2) thưởng trung bình ở bước $k$, lấy từ xác suất ở Mát hay Nóng. Thay số được $2+1{,}5\cdot1=3{,}5$. Kể lại được, trừ chữ "đổi được".
- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (L02-5-05):** (1) trung bình theo chính sách; (2) lợi tức; (3) điều kiện xuất phát ở $s$. Chú thích "(3) xuất phát, mọi bước" nghĩa là $v$ không phụ thuộc $t$, nhưng vì sao như vậy thì **không rút ra được từ trang chiếu (L02-5-05)**. Mối nối giữa "(1) theo chính sách" và tích $\pi\cdot p$ ở L02-5-03 cũng không được ghi.
- **$q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (L02-5-09):** giống $v$ nhưng hành động đầu bị ấn định. Thay số $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$. Kể lại được. Vì sao $q_{\pi_1}(\mathrm M,\mathrm{nh})$ bằng $v_{\pi_1}(\mathrm M)$ thì em phải tự suy từ bảng L02-5-02 ($\pi_1$ chọn nhanh ở Mát với xác suất 1).
- **Diễn giải $(1-2)+\frac12(2-1{,}5)=-0{,}75$ (L02-5-08):** chênh lệch giữa hai nhánh chỉ nằm ở hai bước đầu. Kể lại được.

### Những chỗ cần sửa trước hết
1. L02-5-01: lý do phải lấy trung bình.
2. L02-5-02: lý do chính sách chỉ dùng trạng thái.
3. L02-5-05: vì sao $v$ không phụ thuộc $t$, và vì sao $v$ xác định và hữu hạn.
4. L02-5-07: câu dẫn dễ hiểu thành "đổi hẳn".
5. L02-5-11: câu chuyển mạch không suy ra được từ câu hỏi.

---

## Đối chiếu trình tự NT-RL-14

| Điểm kiểm | Kết quả trong mạch 5 |
|---|---|
| Bài không có thuật toán chính | Đạt. Mạch chỉ có khái niệm và phép tính tay. |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt ở mạch 1 (L02-1-05 → 1-08: Szepesvári 2010, Gymnasium 1.4.0). Mạch 5 dùng lại đúng xe đua (TB25). |
| Vấn đề → trực giác → ví dụ số → phát biểu → vận dụng → kiểm tra | Với $v$: 5-01 → 5-03 → 5-04 → 5-05 → 5-06, đủ. Với $q$: 5-07 → hình 5-07 → 5-08 → 5-09 → 5-10 → 5-11, đủ. **Lệch** ở chính sách (5-02): vào thẳng bảng và định nghĩa, không có vấn đề hay trực giác; hàng ngẫu nhiên không được vận dụng. **Lệch** ở 5-01: vấn đề nêu chưa sắc. |
| Mỗi mạch một "Câu hỏi:" | Đạt (L02-5-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Không áp cho mạch 5. Mạch 6 đã có 02.21 kèm lời giải. |
| $v_\pi$, $q_\pi$ tính không qua Bellman | Đạt. L02-5-04, 5-06, 5-08 đều cộng chuỗi theo bước. Không có dạng $v=r+\gamma v'$; Diễn giải ở 5-08 là hiệu trực tiếp. |

Các chỗ lệch trên được tính là điểm trừ của "Mạch dẫn dắt" (mục D1–D4 bên dưới).

---

## Góp ý theo trang

Deck hiện có 71/72 trang (mạch 1: 10, mạch 2: 8, mạch 3: 11, mạch 4: 9, mạch 5: 12, mạch 6: 14, mạch 7: 7). Vì vậy mọi đề xuất dưới đây sửa ngay trên trang cũ, không thêm trang.

### L02-5-01. Mạch dẫn dắt (D1), Ý đồ, Trực quan hóa
- **Vấn đề:** ví dụ chưa cho thấy vì sao phải lấy trung bình, vì mọi lần chạy của $\pi_1$ đều hơn luôn chậm. Câu "cần một số để so" chưa có trên trang. Nhãn "rồi Nóng" có thể đọc thành "sang Nóng một lần", trong khi dãy 2, 1, 1, … là ở Nóng mãi. Ô "khác: giữa 3 và 4" không có lý do.
- **Đề xuất:** thay bảng bằng một hình trục số.
  - Trục ngang ghi "lợi tức $G_0$, $\gamma=\frac12$", từ −4 tới 4. Mỗi cách lái một hàng.
  - Hàng **luôn chậm**: một chấm tại 2.
  - Hàng **$\pi_1$**: một đoạn [3, 4]. Đầu trái ghi "Nóng mãi: 2, 1, 1, …", đầu phải ghi "Mát mãi: 2, 2, …". Dưới đoạn ghi "mỗi bước sau: 1 hoặc 2".
  - Hàng **luôn nhanh** (cùng ví dụ chung): chấm tại −3 ghi "sang Nóng ngay: 2, −10", chấm tại 4 ghi "Mát mãi", ngoặc "từ −3 tới 4".
  - Một dải tô mờ phủ phần chồng nhau giữa $\pi_1$ và luôn nhanh, ghi "so từng lần chạy: không quyết được".
  - Câu dẫn: "Lợi tức đổi theo lần chạy; so cách lái cần một số."
  - Hàng luôn nhanh còn chuẩn bị sẵn cho Lưu ý ở L02-5-06.

### L02-5-02. Mạch dẫn dắt (D2), Ý đồ
- **Vấn đề:** không nêu vì sao chỉ cần trạng thái hiện tại. Hàng "$\pi$ ngẫu nhiên" chỉ có dòng Mát, nên không thành một chính sách đầy đủ, và không được dùng về sau. $\mathcal A(s)$ là ký hiệu mới thứ hai trên trang, không dùng lại. Thuật ngữ "chính sách cố định" ở bảng tổng kết L02-7-03 không xuất hiện ở đây, nên sinh viên khó nối hai chỗ.
- **Đề xuất:**
  - Câu dẫn: "Trạng thái đủ để dự báo, nên đủ để chọn hành động." Câu này nối với mạch 3.
  - Thêm dòng "$\pi$ ngẫu nhiên, Nóng: 1 | 0" để có một chính sách trọn vẹn.
  - Viết $\sum_{a}$ thay vì $\sum_{a\in\mathcal A(s)}$.
  - Trong định nghĩa ghi "(cố định: không đổi theo $t$)".

### L02-5-03. Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán
- **Điểm tốt:** cây hai bước có cạnh tác tử màu tím và nút môi trường màu đen; nhánh tô đậm khớp dòng thay số; ngoặc "$S_2=\mathrm M$: ¼ + ¼" nối sang L02-5-04. Đây là hình mạnh nhất của mạch.
- **Vấn đề:** trang không rút kết luận từ công thức.
- **Đề xuất:** đổi câu dẫn thành "$\pi$ và $p$ cho xác suất mọi nhánh, ở bước xuất phát nào cũng vậy." Câu này dài tương đương câu cũ. Nó cho lý do vì sao trung bình xác định và vì sao $v$ không phụ thuộc $t$, chuẩn bị cho chú thích (3) ở L02-5-05.

### L02-5-04. Từ lý thuyết đến thuật toán, Trực quan hóa
- **Vấn đề:** "đổi được" không nói đổi cái gì. Quy trình tính không được nêu thành lời chung.
- **Đề xuất:**
  - Gộp hai dòng đầu thành câu quy trình: "Mỗi bước: phân phối trạng thái → thưởng trung bình → nhân $\gamma^k$."
  - Viết lại Lưu ý: "Lưu ý: đổi chỗ kỳ vọng và tổng vô hạn được vì thưởng bị chặn, $\gamma<1$." Câu này đồng thời giữ ý "kỳ vọng của tổng".
  - Hình: thay hàng $\Pr(S_k=\mathrm M)$ bằng các cột chồng nhỏ cho từng $k$ (Mát màu lạnh, Nóng màu ấm). Cột $k=0$ đầy Mát. Cột $k=1,2,3$ chia nửa–nửa, cột $k=2$ ghi "¼ + ¼" màu xanh lá như ở cây. Dưới mỗi cột ghi thưởng trung bình (2; 1,5; 1,5; 1,5). Sinh viên sẽ thấy phân phối đứng yên từ bước 1, tức lý do chuỗi cộng gọn.

### L02-5-05. Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh
- **Vấn đề:**
  - "(3) xuất phát, mọi bước" khó hiểu.
  - "(1) theo chính sách" không nối với tích $\pi\cdot p$.
  - Kết quả "$v_\pi$, $q_\pi$ xác định và hữu hạn" có trong bảng tổng kết L02-7-03 nhưng không có trong mạch, cả trực giác lẫn lý do.
- **Đề xuất:**
  - Sửa chú thích thành "(1) quỹ đạo theo $\pi$ và $p$ · (3) bắt đầu ở $s$, mọi $t$".
  - Nối thêm vào dòng cuối: "…; mọi $|v_\pi|\le 20$, do chặn của lợi tức."
  - Trang đang sát trần 40 âm tiết, nên bớt "Trực quan." xuống còn "Lợi tức trung bình từ $s$." để bù.

### L02-5-06. Trực quan hóa, Từ lý thuyết đến thuật toán
- **Vấn đề:** hình chưa chỉ ra lý do "chỉ thưởng đầu khác". Lưu ý "luôn nhanh thì không" dễ đọc thành "luôn nhanh không tính được". Thực ra cách tính theo bước vẫn dùng được, chỉ cách cộng gọn là hỏng.
- **Đề xuất:**
  - Thêm nhãn ngắn cạnh cả hai nút Mát và Nóng: "bước sau: ½ Mát, ½ Nóng".
  - Viết lại Lưu ý: "Lưu ý: cộng gọn được vì thưởng trung bình không đổi từ bước 1; luôn nhanh phải cộng từng bước." Tổng vẫn dưới trần 30 cho trang có hình.

### L02-5-07. Mạch dẫn dắt (D3)
- **Vấn đề:** "Thử đổi $\pi_1$ ở Mát sang chậm" mô tả đúng chính sách luôn chậm (giá trị 2), dễ làm sinh viên hiểu sai $q$. Trang cũng không nói vì sao muốn thử.
- **Đề xuất:** câu dẫn "Kiểm tra nhanh ở Mát: chậm một lần, rồi theo $\pi_1$." Thêm một dòng ở cuối: "Đổi hẳn ở Mát là luôn chậm, giá trị 2."

### L02-5-09. Trực quan hóa
- **Vấn đề:** trang định nghĩa chỉ có chữ. Dấu "?" ở L02-5-07 không được lấp bằng hình. "bằng $v_{\pi_1}(\mathrm M)$" không có lý do.
- **Đề xuất:** dùng lại hình hai nhánh của L02-5-07 thu nhỏ, đã điền số. Nhánh trên ghi "$q(\mathrm M,\mathrm{nh})=3{,}5=v(\mathrm M)$, $\pi_1$ chọn chắc". Nhánh dưới ghi "$q(\mathrm M,\mathrm{ch})=2{,}75$". Bỏ dòng chữ cuối vì hình đã mang số.

### L02-5-10. Liên kết ví dụ–toán, độ chính xác
- **Vấn đề:** thẻ "3,5 > 2: $\pi_1$ hơn" chỉ so ở Mát, trong khi mũi tên ghi "ở mọi trạng thái".
- **Đề xuất:** đổi thẻ thành "Mát 3,5 > 2 · Nóng 2,5 > 2: $\pi_1$ hơn". Luôn chậm từ Nóng có giá trị 2, tính được ngay vì mỗi bước được 1.

### L02-5-11. Mạch dẫn dắt (D4)
- **Điểm tốt:** câu hỏi tốt. Phương án nhiễu (A) là $v_{\pi_1}(\mathrm N)$, (C) là giá trị trạng thái kết thúc; lời giải chỉ rõ cả hai.
- **Vấn đề:** câu chuyển "Thưởng có thể lệch khỏi điều cần đạt." không suy ra được từ câu hỏi.
- **Đề xuất:** thay bằng "Giá trị chỉ đo phần thưởng đã đặt." Câu này khớp câu mở đầu L02-6-01.

### Điểm trừ "Mạch dẫn dắt" do lệch trình tự
- **D1 (L02-5-01):** vấn đề chưa cho thấy vì sao phải lấy trung bình.
- **D2 (L02-5-02):** khái niệm chính sách thiếu vấn đề và trực giác; hàng ngẫu nhiên không được vận dụng.
- **D3 (L02-5-07):** câu dẫn của vấn đề $q$ dễ hiểu thành "đổi hẳn".
- **D4 (L02-5-11):** câu chuyển sang mạch 6 thiếu lý do.

### Ghi nhận điểm tốt
- Mọi số đều có đường tính.
- Bảng hai hàng "chậm trước" và "nhanh trước" ở L02-5-08, với hai cột đầu tô vàng, cho thấy rõ chỗ khác nhau.
- Không dùng Bellman.
- Giới hạn của cách tính tay được nêu đúng luật, không nhắc tên bài sau.
- Ví dụ chung xuyên suốt.

---

## Câu hỏi cho tác giả

1. Đẳng thức $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$ không phải phương trình Bellman. Nó sẽ giải thích "$q_{\pi_1}(\mathrm M,\mathrm{nh})=v_{\pi_1}(\mathrm M)$" và cho hàng chính sách ngẫu nhiên ở L02-5-02 một chỗ dùng. Tác giả xếp đẳng thức này vào Bài 02 hay Bài 03?
2. Có muốn nêu (không chứng minh) rằng xét chính sách chỉ dùng trạng thái là đủ khi trạng thái có tính Markov không? Nếu không, câu dẫn đề xuất cho L02-5-02 chỉ nên giữ ở mức trực giác "đủ để dự báo nên đủ để chọn".
3. Deck đang ở 71/72 trang. Nếu muốn một trang tính $v$ của luôn nhanh (−⅔, tính được bằng cách cộng từng bước) để làm rõ Lưu ý ở L02-5-06, thì trang nào được gộp? Đề xuất hiện tại không thêm trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy cần một số vì lợi tức ngẫu nhiên, nhưng lý do phải lấy trung bình (L02-5-01) và lý do chính sách chỉ dùng trạng thái (L02-5-02) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được cách tính theo bước và lý do nó cộng gọn, nhưng quy trình không được nêu thành lời chung và "đổi được" ở L02-5-04 chỉ có ký hiệu. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự cho $v$ và $q$ đúng khuôn, nhưng có bốn chỗ lệch hoặc chuyển thiếu lý do (D1 L02-5-01, D2 L02-5-02, D3 L02-5-07, D4 L02-5-11). |
| Trực quan hóa | 8 | Mốc 8: cây quỹ đạo, đồ thị có giá trị và sơ đồ dự đoán–điều khiển mang ý chính, nhưng L02-5-01, L02-5-04 (quá trình theo bước) và L02-5-09 vẫn chỉ là bảng hay chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức đều có dòng thay số, chỉ còn chú thích "(3) mọi bước" và "(1) theo chính sách" ở L02-5-05 chưa có nghĩa rõ trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: tích xác suất và việc đổi chỗ kỳ vọng với tổng đều có trực giác và lý do, nhưng kết quả "$v_\pi$, $q_\pi$ xác định và hữu hạn" (có trong bảng tổng kết) không có trang nào trong mạch nêu hay giải thích. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mỗi bước tính gắn với một tính chất (tích $\pi\cdot p$, tính tuyến tính, chuỗi hình học) và giới hạn được nêu ở L02-5-06, nhưng việc $v$ không phụ thuộc $t$ (L02-5-05) chưa gắn với tính chất nào. |
