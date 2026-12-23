# Nhận xét của Claude CLI (thay Codex): mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 12 trang (L02-3-00, L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-11, L02-3-09, L02-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tính Markov và quá trình quyết định Markov hữu hạn" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/3

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L02-3-00, L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-11, L02-3-09, L02-3-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Mạch 3 (Tính Markov và MDP hữu hạn), vòng sau chỉnh sửa: nhận xét, kiểm trình tự NT-RL-14 và chấm điểm

Bản này làm được hầu hết đề xuất lần trước. Mâu thuẫn $\mathrm Q\notin\mathcal S$ đã hết. Trang L02-3-08 đã tách thành hai trang, và chuỗi suy luận ở L02-3-04 đã thành hình. Còn bốn việc cần sửa trước:
- L02-3-04: hai dòng chữ "Phần (a)", "Phần (b)" đặt sai chỗ so với hình.
- Từ L02-3-06 sang L02-3-07 thiếu lý do chuyển.
- Thứ tự các trang L02-3-08, L02-3-11, L02-3-09, L02-3-10 chưa hợp lý.
- Giả thiết "các tập hữu hạn" chưa có lý do trên trang nào.

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở xe đua, nếu tác tử chỉ giữ đèn báo thì cùng "đèn tắt" vẫn có thể dẫn tới hai tương lai khác nhau. Lái nhanh tiếp, đèn sáng với xác suất 0 nếu trước đó lái chậm, và ½ nếu trước đó lái nhanh. Vì vậy "giá trị của đèn tắt" không xác định (L02-3-01). Do đó cần một tiêu chuẩn cho biết khi nào một cách tóm tắt lịch sử (một biểu diễn) đủ để dự báo. Tiêu chuẩn đó là tính Markov.

Mạch đi qua các bước sau:
1. Định nghĩa tính Markov.
2. Mệnh đề: lịch sử, và quan sát đầy đủ, có tính Markov.
3. Quan sát một phần rất phổ biến, còn cửa sổ cỡ cố định không cứu được đèn báo.
4. Mô tả môi trường theo trạng thái bằng hàm động lực $p$, suy ra xác suất chuyển và phần thưởng kỳ vọng.
5. Gom thành MDP hữu hạn, và từ đây tác tử thấy mức nhiệt.

Hai chỗ còn hở:
- Vì sao "dài mãi" thì phải có "cỡ cố định" (L02-3-06): **không rút ra được từ trang chiếu**. Trang chỉ nêu "lịch sử dài mãi", không nói dài mãi thì hỏng ở đâu.
- Vì sao sau khi cửa sổ thất bại, mạch chuyển sang mô tả bằng trạng thái (L02-3-07): **không rút ra được từ trang chiếu** tại L02-3-07. Phải đến "Lưu ý: từ đây tác tử thấy mức nhiệt" ở L02-3-09, sinh viên mới ghép lại được.

### 2. Các "phương pháp" xuất hiện

Mạch không có thuật toán. Có bốn cách làm đóng vai phương pháp.

**(a) Bác bỏ tính Markov bằng hai lịch sử (L02-3-01, L02-3-02)**
- **Ý tưởng:** tìm hai lịch sử có cùng biểu diễn nhưng dự báo bước sau khác nhau.
- **Các bước:**
  1. Chọn biểu diễn "đèn cuối", $X_1=f(H_1)$, là khung nét đứt quanh cột $O_1$.
  2. Lấy hai lịch sử cùng đèn tắt: một lịch sử lái chậm, một lịch sử lái nhanh.
  3. Suy ra xe đang ở đâu: chắc chắn ở Mát; hoặc Mát ½, Nóng ½.
  4. Cho cùng hành động "nhanh", rồi tính xác suất đèn sáng: 0 so với ½.
  5. Hai số khác nhau, nên biểu diễn không Markov.
- **Vì sao giải được vấn đề:** cùng biểu diễn mà dự báo khác nhau thì biểu diễn đã bỏ mất thông tin cần cho dự báo.
- Kể lại được đầy đủ từ trang. Dòng thay số đã ghi $X_2=O_2=1$.

**(b) Mệnh đề và ý tưởng chứng minh (L02-3-03, L02-3-04)**
- Vế (a): khi biểu diễn chính là lịch sử, cùng biểu diễn tức là cùng lịch sử, nên hai dự báo trùng nhau.
- Vế (b): cùng quan sát thì cùng nút. Nhãn cạnh chỉ phụ thuộc nút và hành động, nên cạnh ra giống nhau và dự báo trùng nhau. Hình bên trái vẽ đúng ý này.
- Đối chứng: "đèn tắt" trỏ tới hai nút M và N, nên đèn báo trái giả thiết của vế (b).
- Chỗ dễ đọc sai (L02-3-04):
  - Dòng "Phần (a): cùng biểu diễn thì cùng lịch sử" nằm ngay trên hình hai lịch sử **khác nhau** hội tụ về N. Hình này là lập luận của vế (b), nên đọc theo vị trí sẽ thấy trái với vế (a).
  - Dòng "Phần (b)" lại nằm trên hình đối chứng của đèn báo.
- **Không rút ra được từ trang chiếu (L02-3-02, L02-3-03):**
  - Vì sao cần giả thiết "các tập hữu hạn".
  - "Lịch sử khả hữu" nghĩa là gì.
  - Bảng tổng kết L02-7-03 lại xếp "tập hữu hạn" vào cột "Giả thiết không được bỏ".

**(c) Cửa sổ quan sát (L02-3-06)**
- **Ý tưởng:** chỉ giữ $m$ quan sát cuối, kèm lái và thưởng xen giữa, để biểu diễn có cỡ cố định.
- **Các bước:**
  1. Đặt khung $m=2$ lên hai hàng. Hai hàng chỉ khác nhau ở bước "nhanh, 2" nằm ngoài khung.
  2. Hàng dưới: sau bước nhanh, xe ở Nóng với xác suất ½. Thêm một lần chậm thì còn ¼, vì "Nóng–chậm: ½ ở lại".
  3. Dự báo đèn sáng là 0 so với ¼, nên không Markov.
  4. $m$ lớn hơn thì xác suất ở Nóng là $(\tfrac12)^m>0$, vẫn khác 0.
- **So với "đèn":** cửa sổ nhớ nhiều hơn. **So với lịch sử:** cửa sổ có cỡ cố định.
- Kể lại được, trừ lý do cần cỡ cố định (xem mục 1).

**(d) Đặc tả môi trường thành MDP hữu hạn (L02-3-07 → L02-3-09)**
- **Các bước:**
  1. Mỗi cạnh của đồ thị mang một giá trị $p(s',r\mid s,a)$. Ví dụ cạnh nhanh từ Mát sang Nóng mang $p=\tfrac12$.
  2. Bỏ qua thưởng, gộp $p$ theo $r$ để được xác suất chuyển.
  3. Lấy trung bình thưởng theo xác suất để được phần thưởng kỳ vọng.
  4. Gom tập trạng thái, tập hành động và $p$ thành bộ $(\mathcal S,\mathcal A,p)$. Q chỉ xuất hiện làm trạng thái kế, $s'\in\mathcal S\cup\{\mathrm Q\}$.
- **Vì sao được:** "$p$ ghi nhãn cạnh, dù tác tử thấy gì", tức $p$ thuộc về môi trường.
- **Còn phải đoán (L02-3-09):** vì sao "trạng thái, hành động, $p$ **đủ** mô tả môi trường". Lý do là trạng thái có tính Markov theo vế (b), nhưng trang không trỏ về đó. Sinh viên tự nối được nếu nhớ L02-3-04.

### 3. Các công thức chính

**Định nghĩa tính Markov (L02-3-02)**
- (1) là xác suất để thưởng kế bằng $r$ và biểu diễn kế bằng $x'$, khi biết lịch sử $h$ và hành động $a$.
- (2) là cùng xác suất đó với lịch sử $h'$.
- Điều kiện $f(h)=f(h')$ đòi (1) = (2), tức biểu diễn thay được cả lịch sử khi dự báo.
- Thay số: (1) bằng 0 với $H_1=(0,\mathrm{ch},1,0)$, (2) bằng ½ với $H_1=(0,\mathrm{nh},2,0)$. Hai lịch sử cùng kết thúc bằng 0, và 3-01 đã ghi "$X_1=f(H_1)$: đèn cuối", nên đọc được $f(h)=f(h')$.

**Hàm động lực (L02-3-07)**
- (3) $s$ là đang ở đâu, (4) $a$ là làm gì, (1) $s'$ là tới đâu, (2) $r$ là nhận bao nhiêu.
- $p$ là nhãn của cạnh tương ứng. Hình có số: Mát, nhanh, 2, Nóng cho $p=\tfrac12$.
- Vì $p$ là nhãn cố định của cạnh nên nó không đổi theo $t$. Đó là nghĩa của "$\forall t$".

**Xác suất chuyển (L02-3-08)**
- (1) cộng mọi mức thưởng đi cùng một $s'$.
- Bảng cho đủ 12 số. "Mỗi $s'$ một mức thưởng" giải thích vì sao mỗi ô chỉ là một nhãn cạnh.

**Phần thưởng kỳ vọng (L02-3-11)**
- (2) nhân mỗi mức thưởng với xác suất của nó rồi cộng lại, cho thưởng trung bình một bước.
- Thay số: $2\cdot\tfrac12+2\cdot\tfrac12=2$. Câu hỏi L02-3-10 có thêm $3\cdot\tfrac12+2\cdot\tfrac12=2{,}5$, phân biệt được với cách "lấy một mức".
- Mục đích của đại lượng này nêu ở dòng dẫn: giá trị cộng các thưởng trung bình qua các bước.

**MDP hữu hạn (L02-3-09)**
- Ba thành phần: tập trạng thái, tập hành động, $p$.
- Có bộ thay số $(\{\mathrm M,\mathrm N\},\{\mathrm{ch},\mathrm{nh}\},p)$. Miền của $s'$ đã ghi rõ.

Ý 3 kể lại được đầy đủ từ mặt trang.

---

## Đề xuất lần trước: đã thực hiện đến đâu

| Trang | Đề xuất trước | Tình trạng | Đánh giá |
|---|---|---|---|
| L02-3-01 | Ghi "Mát ½ · Nóng ½" | **Đã làm** | Tốt. |
| L02-3-01 | Vẽ hai cạnh chậm từ Nóng | **Đã làm** | Nét liền xám, không nhãn. Đủ dùng, vì "½ ở lại" được ghi tại L02-3-06. |
| L02-3-01 | "$X_1=f(H_1)$: đèn cuối" đặt ngang | **Đã làm** | Tốt. Khung nét đứt quanh cột $O_1$ cho thấy $f$ lấy gì. |
| L02-3-02 | Đưa "Trực quan." lên trên Định nghĩa | **Đã làm** | Đúng NT-RL-14. |
| L02-3-02 | Ghi $X_2=O_2=1$ | **Đã làm** | Lấp được chỗ phải đoán. |
| L02-3-02 | Dòng $f(\cdot)=f(\cdot)=0$ | Chưa làm (tùy chọn) | Không còn cần nhờ ngoặc ở 3-01. |
| L02-3-03 | Trực quan đủ hai vế | **Đã làm** | Đúng câu đề xuất. |
| L02-3-03 | Rút giả thiết thành "các tập hữu hạn" | **Đã làm** | |
| L02-3-04 | Hình hai nửa (cùng nút, cùng cạnh ra / một quan sát, hai nút) | **Đã làm, tốt** | Hình gần đúng mô tả. Còn đặt sai chỗ so với dòng "Phần (a)", "Phần (b)" (mục sau). |
| L02-3-04 | Dòng lý do giả thiết hữu hạn, "khả hữu" | **Chưa làm** | |
| L02-3-05 | Lớp đầu xếp lẫn thẻ, gắn nhãn "Câu hỏi:" | **Làm một phần** | Có nhãn "Câu hỏi:", tên nhóm hiện sau. Nhưng ở lớp đầu thẻ vẫn nằm sẵn trong hai khung, đánh số 1–3 và 4–6, nên vẫn lộ đáp án. |
| L02-3-06 | Nhãn "m lớn hơn: Nóng $(\tfrac12)^m>0$" | **Đã làm** | Bỏ được chữ "hỏng" và có lý do. |
| L02-3-06 | Dòng dẫn nối với (a) và nêu lý do cỡ cố định | **Làm một phần** | "Lịch sử Markov nhưng dài mãi" nối được với (a). Thiếu lý do vì sao dài mãi thì không dùng được. |
| L02-3-06 | Dòng cuối "Mọi $m$: cùng cửa sổ, khác dự báo" | **Đã làm** | |
| L02-3-06 | Dòng định nghĩa kèm hành động, thưởng | Không làm | Chấp nhận được, nhãn hình đã ghi "kèm lái, thưởng". |
| L02-3-07 | Bỏ chú thích "p là nhãn cạnh" | **Đã làm** | |
| L02-3-08 | Tách hai trang, mỗi trang một dòng vấn đề | **Đã làm, tốt** | Hai dòng dẫn rõ mục đích. Dòng dẫn của 3-11 nối thẳng với L02-5-04. |
| L02-3-09 | $s'\in\mathcal S\cup\{\mathrm Q\}$, nhãn "kết thúc: chỉ là $s'$" | **Đã làm** | Hết mâu thuẫn với bảng. |
| L02-3-09 | Lưu ý "từ đây tác tử thấy mức nhiệt" | **Đã làm** | Mạch có điểm đến rõ. |
| L02-3-09 | Vẽ bóng đèn thay vòng tròn rỗng | **Chưa làm** | Vòng tròn rỗng dưới M, N và trên mũi tên vẫn không có chú giải. |
| L02-3-10 | Câu chuyển có chủ ngữ | **Đã làm** | "Luôn chậm: $r(\mathrm M,\mathrm{ch})=1$ mỗi bước, tổng vô hạn." |

Tóm lại: 14 đề xuất đã làm, 3 làm một phần, 2 chưa làm, 2 không làm (một tùy chọn, một chấp nhận được). Mọi chỗ "cần sửa trước" của vòng trước đã xử lý, trừ lý do cỡ cố định ở 3-06.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Mạch 3 không có trang "Thuật toán.". |
| Mạch mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt (không chấm ở đây) | L02-1-05, L02-1-06; Szepesvári (2010) ở L02-1-07; Gymnasium 1.4.0 ở L02-1-08. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch ở 3 chỗ** | Xem danh sách dưới bảng. |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt | L02-3-04, L02-3-05, L02-3-10. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (không chấm ở đây) | L02-6-12, L02-6-13. |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt | Mạch 3 cấp $p(s'\mid s,a)$ và $r(s,a)$. L02-5-04 cộng thưởng trung bình từng bước. |

Theo từng khái niệm:
- **Tính Markov:** vấn đề có số (3-01), trực quan, phát biểu, thay số (3-02). Đúng thứ tự.
- **Mệnh đề:** trực quan (3-03), ý tưởng chứng minh và kiểm tra (3-04). Đúng thứ tự.
- **Hàm động lực (3-07):** có trực quan, phát biểu và hình có số, **thiếu vấn đề**. Không có dòng nào nói vì sao sau cửa sổ quan sát thì chuyển sang mô tả theo trạng thái.
- **Xác suất chuyển (3-08), phần thưởng kỳ vọng (3-11):** vấn đề → phát biểu → số → "Trực quan." ở cuối trang. **Trực quan đứng sau phát biểu**, đúng lỗi 3-02 vừa sửa. Ở 3-08, câu "Trực quan." thật ra là nhận xét về bảng số.
- **Thứ tự 3-11 → 3-09 → 3-10:**
  - Câu hỏi kiểm tra $r(s,a)$ bị trang MDP chen giữa, nên "vận dụng → kiểm tra" không liền nhau.
  - Bảng 3-08 có hàng $p(\mathrm Q\mid s,a)$ trước khi 3-09 nói Q chỉ là $s'$.

Ba chỗ lệch này tính vào "Mạch dẫn dắt".

---

## Nhận xét và đề xuất theo trang

### Cần sửa trước

**L02-3-04: chữ và hình đặt lệch nhau**
- Hiện tại:
  - Dòng "Phần (a): cùng biểu diễn thì cùng lịch sử" nằm trên hình hai lịch sử **khác nhau** (M, nh, 2, N và N, ch, 1, N) cùng trỏ về N. Hình này là lập luận của vế (b).
  - Dòng "Phần (b)" nằm trên hình đối chứng của đèn báo.
- Hệ quả: sinh viên đọc theo vị trí sẽ hiểu vế (a) sai, hoặc thấy hình trái với chữ.
- Đề xuất bố cục (không đổi số âm tiết):
  - Dòng "Phần (a): cùng biểu diễn thì cùng lịch sử." chạy hết bề ngang, đặt ngay dưới "Nhắc lại". Vế (a) không cần hình.
  - Dòng "Phần (b): cùng quan sát, cùng nút." đặt ngay trên **hình trái**. Có thể thêm nhãn ngắn "thấy mức nhiệt" (≤ 5 âm tiết) trên hai dải lịch sử.
  - **Hình phải** ("đèn tắt" trỏ tới hai nút M, N; nhãn "một quan sát, hai nút") đưa vào lượt bấm của "Lời giải:". Hiện hình này hiện sẵn nên trả lời luôn Câu hỏi "đèn báo trái giả thiết phần nào?". Để hình hiện cùng lời giải thì câu hỏi mới có tác dụng, và hình thành dòng lý do của lời giải.

**L02-3-06 → L02-3-07: thiếu lý do chuyển sang trạng thái**
- Sửa câu Trực quan ở 3-07 thành: "Trực quan. Mức nhiệt có tính Markov; $p$ ghi nhãn cạnh, dù tác tử thấy gì."
- Câu này thêm khoảng 6 âm tiết, trang lên khoảng 24, dưới trần 30 của trang có hình. Nó nối vế (b) với $p$, và cho biết vì sao bỏ cửa sổ quan sát để quay về trạng thái.

**L02-3-08, L02-3-11, L02-3-09, L02-3-10: sắp lại thứ tự, không thêm trang**
- Thứ tự đề xuất: 3-07 (hàm động lực) → **3-09 (MDP hữu hạn)** → 3-08 (xác suất chuyển) → 3-11 (phần thưởng kỳ vọng) → 3-10 (Câu hỏi).
- Ba lợi ích:
  - (i) Dòng dẫn "Trạng thái, hành động, $p$ đủ mô tả môi trường" đi ngay sau định nghĩa $p$.
  - (ii) $s'\in\mathcal S\cup\{\mathrm Q\}$ được nêu trước bảng có hàng $p(\mathrm Q\mid s,a)$.
  - (iii) Câu hỏi về $r(s,a)$ đứng liền trang định nghĩa $r(s,a)$. Câu chuyển "Luôn chậm … tổng vô hạn" vẫn ở cuối mạch, dẫn sang mạch Lợi tức.
- Dòng dẫn của 3-08 ("gộp $p$ theo $r$") và 3-11 dùng được nguyên.
- Thêm "Nhờ (b)," vào đầu dòng dẫn 3-09: "Nhờ (b), trạng thái, hành động, $p$ đủ mô tả môi trường." Câu này cho lý do của chữ "đủ". Bảng tổng kết L02-7-03 cũng ghi "$O_t=S_t$: dự báo theo $p(s',r\mid s,a)$", nên mạch 3 cần nêu điều này trên trang.

**L02-3-06: lý do cần cỡ cố định**
- Đổi dòng dẫn thành: "Lịch sử Markov nhưng dài mãi, vô số lịch sử: cần cỡ cố định."
- Câu này thêm khoảng 3 âm tiết. Trang có thể chạm trần 30, nên kiểm bằng `deck_lint.py`. Nếu vượt, bỏ chữ "nhưng".
- Như vậy sinh viên thấy được vì sao lịch sử, dù Markov, vẫn không dùng được trong một MDP *hữu hạn*. Câu này cũng đặt sẵn chữ "hữu hạn" cho L02-3-09.

### Nên sửa

**L02-3-08, L02-3-11: vị trí "Trực quan."**
- 3-11: đưa "Trực quan. Thưởng trung bình của một bước từ $(s,a)$." lên trên dòng Định nghĩa, như cách đã sửa ở 3-02.
- 3-08: câu "Ở xe đua, mỗi $s'$ một mức thưởng: tổng một số hạng" là nhận xét về bảng, nên đổi nhãn thành "Nhận xét.". Nếu muốn giữ nhãn "Trực quan." thì đặt một câu trực quan trước Định nghĩa, ví dụ "Trực quan. Bỏ nhãn thưởng, chỉ giữ cạnh tới đâu." Khi đó câu về bảng giữ nhãn "Nhận xét.".

**L02-3-02 hoặc L02-3-03: lý do của giả thiết hữu hạn**
- Thêm vào định nghĩa ở 3-02: "mọi lịch sử khả hữu (xác suất dương)". Khoảng +4 âm tiết, trang không có hình, trần 40; kiểm bằng `deck_lint.py`.
- Hoặc ở 3-03 ghi: "Giả thiết: các tập hữu hạn, nên mỗi lịch sử khả hữu có xác suất dương." Lấy chỗ bằng cách rút câu Trực quan nếu cần.
- Một trong hai cách đủ để giải chữ "khả hữu" và trả lời câu "vì sao không bỏ được giả thiết này", mà L02-7-03 sẽ đòi.

**L02-3-05: hoạt động xếp thẻ vẫn lộ đáp án**
- Lớp đầu: sáu thẻ trong một lưới 3×2 không có khung, cùng một màu, xếp lẫn. Thứ tự đề xuất: Mê cung, Xe đua chỉ đèn, Tic-tac-toe, Dota 2/CS:GO, Xe đua thấy mức nhiệt, Robot hút bụi.
- Lớp sau: chuyển sang bố cục hai khung như hiện nay, kèm tên nhóm và các nhãn vàng.
- Bỏ số 1–6 trên thẻ, hoặc đánh số theo vị trí trong lưới lẫn.

**L02-3-09: biểu tượng đèn**
- Vòng tròn rỗng dưới M, N và trên mũi tên "chỉ thấy đèn" chưa có chú giải.
- Đề xuất: vẽ bóng đèn xám (tắt) dưới M và N, bóng vàng (sáng) ở Q như đang có. Trên mũi tên dưới đặt cùng hình bóng đèn. Như vậy hình đọc được mà không cần nhớ chú giải "M, N: đèn tắt" ở 3-01.

### Tinh chỉnh

- **L02-3-02:** trang có thể vượt "≤ 4 ký hiệu nội dòng": $X_t=f(H_t)$, $f(h)=f(h')$, $t,a,r,x'$, $h$, $h'$. Kiểm bằng `deck_lint.py`. Nếu vượt, đổi chú giải thành "(1), (2): dự báo theo hai lịch sử". Hai dòng thay số đánh nhãn (1), (2) đã cho đủ nghĩa.
- **L02-3-08, L02-3-11:** cùng chữ $p$ cho hai hàm khác số đối số; cùng chữ $r$ vừa là tên hàm vừa là biến chạy trong tổng. Quy ước này theo Sutton–Barto. Nếu còn chỗ, một dòng "Ký hiệu: $r(s,a)$ là hàm, $r$ trong tổng là mức thưởng" sẽ đỡ cho sinh viên đọc chậm. Không bắt buộc, vì trang đã có một phần tử mới.
- **L02-3-10:** câu hỏi kiểm $r(s,a)$ rất tốt, với mồi nhử 2 và 5 đúng lỗi thường gặp. Bộ $(\mathcal S,\mathcal A,p)$ chưa được kiểm. Có thể nối thêm một câu vào lời giải, không thêm hộp hỏi mới, để kiểm "MDP là của môi trường". Ví dụ: "Tác tử chỉ thấy đèn: bộ $(\mathcal S,\mathcal A,p)$ không đổi."

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L02-3-06: vì sao lịch sử "dài mãi" thì không dùng được chưa có trên trang.
- L02-3-07: lý do chuyển từ biểu diễn của tác tử sang trạng thái của môi trường chỉ ghép được khi đọc tới L02-3-09.

**Hiểu trực quan thuật toán** (chấm theo cách đặc tả bài toán)
- L02-3-04: vị trí dòng "Phần (a)" trên hình của vế (b) làm vế (a) dễ hiểu sai.
- L02-3-09: "đủ mô tả môi trường" chưa trỏ về vế (b).

**Mạch dẫn dắt**
- L02-3-07: thiếu vấn đề, chuyển từ 3-06 đột ngột.
- L02-3-08, L02-3-11: "Trực quan." đứng sau phát biểu, lệch NT-RL-14.
- L02-3-11 → L02-3-09 → L02-3-10: câu hỏi tách khỏi khái niệm nó kiểm, và bảng có Q trước khi miền của $s'$ được nêu.

**Trực quan hóa**
- L02-3-05: lớp đầu vẫn lộ cách xếp nhóm.
- L02-3-04: hình đối chứng hiện sẵn, trả lời trước Câu hỏi.
- L02-3-09: biểu tượng đèn không có chú giải.

**Liên kết ví dụ–toán**
- Không còn điểm trừ đáng kể. Mọi công thức chính có nghĩa từng thành phần và có dòng thay số.
- Còn tinh chỉnh: chồng ký hiệu $p$ và $r$ ở 3-08, 3-11.

**Cân bằng trực giác–chứng minh**
- L02-3-02, L02-3-03: giả thiết "các tập hữu hạn" và chữ "khả hữu" không có lý do. Bảng tổng kết lại xếp giả thiết này vào cột "không được bỏ".

**Từ lý thuyết đến thuật toán**
- L02-3-07, L02-3-09: mối nối "vế (b) ⇒ dự báo chỉ cần $p(s',r\mid s,a)$" chưa nằm trên trang, dù L02-7-03 dùng nó như một kết quả.

## Câu hỏi cho tác giả

1. Sau khi tách L02-3-08, deck có lẽ đã ở trần 72 trang. L02-7-02 kết luận "giá trị xác định khi biểu diễn có tính Markov", nhưng mạch 3 chỉ nêu chiều ngược ("đèn tắt" không có giá trị xác định, L02-3-01). Chiều "Markov ⇒ giá trị là hàm của biểu diễn" chưa có trang nào. Thêm một trang cho ý này phải bỏ hoặc gộp một trang khác. Gộp 3-10 vào 3-11 có lẽ vượt trần 40 âm tiết; gộp 3-03 vào 3-04 thì vượt trần 40 của trang có hình. Tác giả có muốn dành chỗ cho ý này không, và lấy chỗ từ đâu? Nếu không, có thể ghi một vế "nên giá trị theo biểu diễn xác định" vào dòng dẫn của 3-09, nếu còn âm tiết.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được vấn đề, lộ trình và điểm đến (L02-3-01, L02-3-09), còn lý do cần cỡ cố định (L02-3-06) và lý do chuyển sang trạng thái (L02-3-07) phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bốn cách làm kể lại được bằng lời, nhưng vị trí chữ–hình ở L02-3-04 dễ làm hiểu sai vế (a), và chữ "đủ" ở L02-3-09 chưa có lý do. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, còn L02-3-07 chuyển thiếu lý do, "Trực quan." đứng sau phát biểu ở L02-3-08 và L02-3-11, và trang MDP chen giữa L02-3-11 với câu hỏi L02-3-10. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: chuỗi suy luận ở L02-3-04 đã thành hình và $p$ là nhãn cạnh nhìn thấy được, còn lớp đầu L02-3-05 lộ cách xếp nhóm, hình đối chứng L02-3-04 hiện trước Câu hỏi, biểu tượng đèn L02-3-09 thiếu chú giải. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi thành phần của định nghĩa Markov, $p(s',r\mid s,a)$, $p(s'\mid s,a)$, $r(s,a)$ và bộ MDP đều có nghĩa trên trang kèm dòng thay số từ xe đua; chỉ còn tinh chỉnh ký hiệu. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định nghĩa, mệnh đề và cửa sổ quan sát đều có trực quan và lý do (kể cả $(\tfrac12)^m>0$), còn giả thiết hữu hạn ở L02-3-03 thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: chuỗi tính Markov → $p$ → $p(s'\mid s,a)$, $r(s,a)$ → MDP có mục tiêu ở từng bước, còn mối nối vế (b) ⇒ "$p$ đủ để dự báo" chưa nêu ở L02-3-07, L02-3-09. |
